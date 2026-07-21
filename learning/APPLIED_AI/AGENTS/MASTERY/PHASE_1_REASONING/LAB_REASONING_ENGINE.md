# Phase 1 Lab — Build a Unified Reasoning Engine

> **Goal**: Build a single reasoning engine that can use CoT, ReAct, Reflexion, ToT, and LATS interchangeably based on task complexity. This is the kind of system a production agent platform would use.

---

## Project Description

You will build `ReasoningEngine` — a Python class that:
1. Analyzes an incoming task and automatically selects the best reasoning algorithm
2. Executes the task using that algorithm
3. Returns the answer, the reasoning trace, the cost, and which algorithm was used
4. Stores learnings for future task routing

This is not a toy. This is the reasoning layer of a real production agent.

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    ReasoningEngine                       │
│                                                         │
│  ┌──────────────┐                                       │
│  │ Task Analyzer│ ← Determines: complexity, has_tools,  │
│  │              │   needs_exploration, time_budget       │
│  └──────┬───────┘                                       │
│         │ routing decision                              │
│         ▼                                               │
│  ┌──────────────────────────────────────────────────┐   │
│  │               Algorithm Router                   │   │
│  │                                                  │   │
│  │  CoT  │ ReAct │ Reflexion │  ToT  │  LATS        │   │
│  └──────────────────────────────────────────────────┘   │
│         │ trajectory + answer                           │
│         ▼                                               │
│  ┌──────────────┐                                       │
│  │  Cost Tracker│ ← Tokens in/out, time, LLM calls      │
│  └──────────────┘                                       │
│         │                                               │
│  ┌──────────────┐                                       │
│  │  Memory Store│ ← What worked for what kind of task   │
│  └──────────────┘                                       │
└─────────────────────────────────────────────────────────┘
```

---

## Step 1: Task Analyzer

```python
# reasoning_engine/task_analyzer.py
from dataclasses import dataclass
from anthropic import Anthropic

@dataclass
class TaskProfile:
    needs_tools: bool          # Does it require web search, calculator, etc.?
    has_clear_steps: bool      # Is there one obvious path to solution?
    needs_exploration: bool    # Are there multiple valid approaches?
    is_time_sensitive: bool    # Must return fast?
    has_clear_eval: bool       # Can we know if the answer is right?
    estimated_complexity: int  # 1-5 scale
    
    def recommended_algorithm(self) -> str:
        if self.is_time_sensitive or self.estimated_complexity <= 2:
            if self.needs_tools:
                return "react"
            return "cot"
        
        if self.has_clear_eval and estimated_complexity >= 3:
            return "reflexion"
        
        if self.needs_exploration and not self.is_time_sensitive:
            if self.estimated_complexity >= 4:
                return "lats"
            return "tot"
        
        if self.needs_tools:
            return "react"
        
        return "cot"

class TaskAnalyzer:
    def __init__(self, client: Anthropic):
        self.client = client
    
    def analyze(self, task: str, time_budget_seconds: int = 30) -> TaskProfile:
        response = self.client.messages.create(
            model="claude-haiku-4-5-20251001",  # Fast + cheap for analysis
            max_tokens=256,
            messages=[{
                "role": "user",
                "content": f"""Analyze this task and answer each question with yes/no and a 1-sentence reason:

Task: {task}

1. NEEDS_TOOLS: Does solving this require looking up current info, doing calculations, or accessing external data?
2. HAS_CLEAR_STEPS: Is there one obvious step-by-step path to the solution?
3. NEEDS_EXPLORATION: Are there multiple valid approaches worth exploring?
4. HAS_CLEAR_EVAL: Could we objectively verify if the answer is correct?
5. COMPLEXITY: Rate 1-5 (1=trivial, 5=expert-level multi-step)

Format:
NEEDS_TOOLS: yes/no
HAS_CLEAR_STEPS: yes/no
NEEDS_EXPLORATION: yes/no
HAS_CLEAR_EVAL: yes/no
COMPLEXITY: [1-5]"""
            }]
        )
        
        text = response.content[0].text
        lines = {line.split(":")[0].strip(): line.split(":", 1)[1].strip().lower()
                 for line in text.split('\n') if ':' in line}
        
        return TaskProfile(
            needs_tools="yes" in lines.get("NEEDS_TOOLS", "no"),
            has_clear_steps="yes" in lines.get("HAS_CLEAR_STEPS", "yes"),
            needs_exploration="yes" in lines.get("NEEDS_EXPLORATION", "no"),
            is_time_sensitive=time_budget_seconds < 20,
            has_clear_eval="yes" in lines.get("HAS_CLEAR_EVAL", "yes"),
            estimated_complexity=int(lines.get("COMPLEXITY", "2")[:1] or "2")
        )
```

## Step 2: Cost Tracker

```python
# reasoning_engine/cost_tracker.py
from dataclasses import dataclass, field
from datetime import datetime

# Claude pricing (per million tokens)
PRICING = {
    "claude-sonnet-4-6": {"input": 3.0, "output": 15.0},
    "claude-haiku-4-5-20251001": {"input": 0.25, "output": 1.25},
    "claude-opus-4-7": {"input": 15.0, "output": 75.0},
}

@dataclass
class CostTracker:
    model: str
    start_time: datetime = field(default_factory=datetime.now)
    total_input_tokens: int = 0
    total_output_tokens: int = 0
    llm_calls: int = 0
    
    def record_call(self, input_tokens: int, output_tokens: int):
        self.total_input_tokens += input_tokens
        self.total_output_tokens += output_tokens
        self.llm_calls += 1
    
    @property
    def total_cost_usd(self) -> float:
        pricing = PRICING.get(self.model, PRICING["claude-sonnet-4-6"])
        input_cost = (self.total_input_tokens / 1_000_000) * pricing["input"]
        output_cost = (self.total_output_tokens / 1_000_000) * pricing["output"]
        return input_cost + output_cost
    
    @property
    def elapsed_seconds(self) -> float:
        return (datetime.now() - self.start_time).total_seconds()
    
    def summary(self) -> dict:
        return {
            "llm_calls": self.llm_calls,
            "input_tokens": self.total_input_tokens,
            "output_tokens": self.total_output_tokens,
            "cost_usd": f"${self.total_cost_usd:.4f}",
            "elapsed_seconds": f"{self.elapsed_seconds:.1f}s"
        }
```

## Step 3: Main Reasoning Engine

```python
# reasoning_engine/engine.py
from anthropic import Anthropic
from .task_analyzer import TaskAnalyzer, TaskProfile
from .cost_tracker import CostTracker
from dataclasses import dataclass
from typing import Any
import json, time

@dataclass
class ReasoningResult:
    answer: str
    algorithm_used: str
    task_profile: TaskProfile
    reasoning_trace: list[str]
    cost: dict
    
    def display(self):
        print(f"\n{'='*60}")
        print(f"Algorithm: {self.algorithm_used.upper()}")
        print(f"Answer: {self.answer}")
        print(f"Cost: {self.cost}")
        print(f"Reasoning ({len(self.reasoning_trace)} steps):")
        for i, step in enumerate(self.reasoning_trace[:5]):  # Show first 5
            print(f"  {i+1}. {step[:100]}...")

class ReasoningEngine:
    def __init__(self, model: str = "claude-sonnet-4-6"):
        self.client = Anthropic()
        self.model = model
        self.analyzer = TaskAnalyzer(self.client)
        self.task_history: list[dict] = []  # Track what worked
    
    def solve(self, task: str, 
              force_algorithm: str = None,
              time_budget_seconds: int = 60) -> ReasoningResult:
        
        # Analyze task
        profile = self.analyzer.analyze(task, time_budget_seconds)
        algorithm = force_algorithm or profile.recommended_algorithm()
        
        print(f"Task complexity: {profile.estimated_complexity}/5")
        print(f"Selected algorithm: {algorithm.upper()}")
        
        # Track costs
        tracker = CostTracker(model=self.model)
        
        # Execute
        if algorithm == "cot":
            answer, trace = self._run_cot(task, tracker)
        elif algorithm == "react":
            answer, trace = self._run_react(task, tracker)
        elif algorithm == "reflexion":
            answer, trace = self._run_reflexion(task, tracker)
        elif algorithm == "tot":
            answer, trace = self._run_tot(task, tracker, breadth=3, depth=3)
        elif algorithm == "lats":
            answer, trace = self._run_lats(task, tracker, simulations=6)
        else:
            raise ValueError(f"Unknown algorithm: {algorithm}")
        
        result = ReasoningResult(
            answer=answer,
            algorithm_used=algorithm,
            task_profile=profile,
            reasoning_trace=trace,
            cost=tracker.summary()
        )
        
        # Store for learning
        self.task_history.append({
            "task_type": f"complexity_{profile.estimated_complexity}",
            "algorithm": algorithm,
            "cost": tracker.total_cost_usd,
            "success": True  # In production, verify this
        })
        
        return result
    
    def _call_llm(self, messages: list, tracker: CostTracker, 
                  system: str = None, max_tokens: int = 1024) -> str:
        kwargs = {
            "model": self.model,
            "max_tokens": max_tokens,
            "messages": messages,
        }
        if system:
            kwargs["system"] = system
        
        response = self.client.messages.create(**kwargs)
        
        # Track cost
        tracker.record_call(
            response.usage.input_tokens,
            response.usage.output_tokens
        )
        
        return response.content[0].text
    
    def _run_cot(self, task: str, tracker: CostTracker) -> tuple[str, list[str]]:
        response = self._call_llm(
            messages=[{
                "role": "user",
                "content": f"{task}\n\nThink through this step by step, then give your final answer."
            }],
            tracker=tracker
        )
        
        # Extract answer (last paragraph usually)
        lines = [l for l in response.split('\n') if l.strip()]
        answer = lines[-1] if lines else response
        trace = [response]
        return answer, trace
    
    def _run_react(self, task: str, tracker: CostTracker) -> tuple[str, list[str]]:
        """Simplified ReAct — full implementation in Phase 1 notes."""
        messages = [{"role": "user", "content": task}]
        trace = []
        
        system = """Solve the task step by step.
Format: 
Thought: [reasoning]
Action: [tool_name(args)] or Answer: [final answer]"""
        
        for _ in range(8):
            response = self._call_llm(messages, tracker, system=system)
            trace.append(response)
            messages.append({"role": "assistant", "content": response})
            
            if "Answer:" in response:
                answer = response.split("Answer:", 1)[1].strip().split('\n')[0]
                return answer, trace
            
            # Simulate tool execution
            observation = "[Tool result would go here]"
            messages.append({"role": "user", "content": f"Observation: {observation}"})
        
        return "Max steps reached", trace
    
    def _run_reflexion(self, task: str, tracker: CostTracker) -> tuple[str, list[str]]:
        """Simplified Reflexion — full implementation in Phase 1 notes."""
        trace = []
        reflections = []
        
        for attempt in range(3):
            context = f"\nPrevious reflections:\n{chr(10).join(reflections)}" if reflections else ""
            response = self._call_llm(
                messages=[{
                    "role": "user",
                    "content": f"{task}{context}\n\nProvide your best answer, then critique it, then give your final answer.\nFINAL ANSWER: [your answer here]"
                }],
                tracker=tracker,
                max_tokens=1024
            )
            trace.append(response)
            
            if "FINAL ANSWER:" in response:
                answer = response.split("FINAL ANSWER:", 1)[1].strip().split('\n')[0]
                return answer, trace
            
            reflections.append(f"Attempt {attempt+1}: Could be improved")
        
        return response, trace
    
    def _run_tot(self, task: str, tracker: CostTracker, 
                 breadth: int = 3, depth: int = 3) -> tuple[str, list[str]]:
        """Simplified ToT — full implementation in Phase 1 notes."""
        trace = []
        candidates = ["Start"]
        
        for d in range(depth):
            scored = []
            for candidate in candidates:
                # Generate next thoughts
                response = self._call_llm(
                    messages=[{
                        "role": "user",
                        "content": f"Task: {task}\nProgress: {candidate}\nGenerate {breadth} next steps, one per line starting with STEP:"
                    }],
                    tracker=tracker
                )
                trace.append(f"Depth {d}: {response[:100]}")
                
                steps = [l.replace("STEP:", "").strip() for l in response.split('\n') if l.startswith("STEP:")]
                
                for step in steps[:breadth]:
                    new_state = f"{candidate}\n{step}"
                    # Score it
                    score_resp = self._call_llm(
                        messages=[{"role": "user", "content": f"Rate 1-10: Task: {task}\nPath: {new_state}\nRating:"}],
                        tracker=tracker,
                        max_tokens=16
                    )
                    try:
                        score = float(score_resp.strip()[:2])
                    except:
                        score = 5.0
                    scored.append((score, new_state))
            
            # Beam: keep top 2
            scored.sort(key=lambda x: x[0], reverse=True)
            candidates = [s[1] for s in scored[:2]]
        
        # Get final answer from best path
        best_path = candidates[0] if candidates else "No path found"
        answer_resp = self._call_llm(
            messages=[{"role": "user", "content": f"Task: {task}\nReasoning path: {best_path}\nFinal answer:"}],
            tracker=tracker
        )
        return answer_resp, trace
    
    def _run_lats(self, task: str, tracker: CostTracker, 
                  simulations: int = 6) -> tuple[str, list[str]]:
        """Simplified LATS — full implementation in Phase 1 notes."""
        trace = []
        best_score = 0.0
        best_answer = ""
        
        for sim in range(simulations):
            response = self._call_llm(
                messages=[{
                    "role": "user",
                    "content": f"Task: {task}\nSimulation {sim+1}: Solve this completely, then rate quality 1-10.\nQUALITY: [n]\nANSWER: [answer]"
                }],
                tracker=tracker,
                max_tokens=1024
            )
            trace.append(f"Sim {sim+1}: {response[:100]}")
            
            import re
            quality_match = re.search(r'QUALITY:\s*(\d+)', response)
            answer_match = re.search(r'ANSWER:\s*(.+)', response, re.DOTALL)
            
            if quality_match and answer_match:
                score = float(quality_match.group(1))
                if score > best_score:
                    best_score = score
                    best_answer = answer_match.group(1).strip()[:500]
        
        return best_answer, trace
```

## Step 4: Test It

```python
# test_reasoning_engine.py
from reasoning_engine.engine import ReasoningEngine

engine = ReasoningEngine()

# Test 1: Simple (should use CoT)
result1 = engine.solve(
    "What is the sum of all prime numbers below 50?",
    time_budget_seconds=10
)
result1.display()

# Test 2: Tool-using (should use ReAct)
result2 = engine.solve(
    "What is 15% of Apple's current stock price?",
    time_budget_seconds=30
)
result2.display()

# Test 3: Creative/exploratory (should use ToT)
result3 = engine.solve(
    "Design three different approaches to reduce customer churn for a SaaS product. "
    "Each approach should be fundamentally different in strategy.",
    time_budget_seconds=120
)
result3.display()

# Test 4: Force a specific algorithm for comparison
result4a = engine.solve("Explain quantum entanglement", force_algorithm="cot")
result4b = engine.solve("Explain quantum entanglement", force_algorithm="tot")

print(f"\nCoT cost: {result4a.cost}")
print(f"ToT cost: {result4b.cost}")
print(f"Quality tradeoff visible in reasoning trace")
```

---

## Extension Challenges

1. **Add real tools**: Wire in `tavily-python` for web search and `wolframalpha` for calculations
2. **Add caching**: If you've solved a similar task before (cosine similarity > 0.9), return cached answer
3. **Add meta-learning**: Track which algorithm works best for which task types and auto-improve routing
4. **Add streaming**: Use the Anthropic streaming API to show reasoning steps in real-time
5. **Add budget enforcement**: Hard-stop at $0.10 cost limit, degrade to cheaper algorithm

---

## What You Learned

After completing this lab you can:
- Explain why each algorithm exists and what gap it fills
- Choose the right algorithm for a given task without thinking
- Build a production reasoning engine, not just use one
- Measure and optimize the cost/quality tradeoff

---

*Prev: [[04_LATS_AND_MCTS]] | Next: [[../PHASE_2_PROTOCOLS/01_MCP_MASTERY]]*
