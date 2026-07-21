# Phase 6 — Agent Evaluation: Building Eval Systems

> **The core question**: "My agent seems to work" is not good enough for production. How do you measure agent quality objectively, catch regressions before deployment, and know if your prompt changes made things better or worse?

---

## 6.1 Why Agent Evals Are Hard

Standard software tests check deterministic behavior: `assert add(2,3) == 5`. Agent outputs are non-deterministic, multi-step, and often require judgment to evaluate.

The challenges:
1. **No ground truth** for most tasks — there's no single right answer
2. **Multi-step failures** — the agent's trajectory matters, not just the final output
3. **Stochasticity** — same input, different output every run
4. **Latent failures** — the agent gives a confident wrong answer

The solution: **multi-layer evaluation** that checks different things at different granularities.

---

## 6.2 The Eval Stack

```
LAYER 1: Deterministic checks (fast, cheap)
    - Did the agent call the right tools?
    - Was the output JSON parseable?
    - Did it finish within max steps?
    - Was it within token budget?

LAYER 2: Pattern matching (fast, cheap)
    - Does the output contain required keywords?
    - Does it match the expected format?
    - Does it NOT contain forbidden content?

LAYER 3: LLM-as-Judge (medium speed, medium cost)
    - Is this answer factually correct?
    - Does it fully address the user's question?
    - Is the quality acceptable?

LAYER 4: Human evaluation (slow, expensive)
    - For high-stakes or ambiguous tasks
    - For calibrating LLM-as-judge
    - For catching systematic issues
```

---

## 6.3 Trajectory Evaluation

For agents, the trajectory (sequence of actions) matters as much as the final answer. A correct final answer via an inefficient or dangerous trajectory is still a failure.

```python
# trajectory_eval.py
from dataclasses import dataclass
from anthropic import Anthropic

client = Anthropic()

@dataclass
class AgentStep:
    thought: str
    action: str
    action_input: dict
    observation: str

@dataclass
class AgentTrajectory:
    task: str
    steps: list[AgentStep]
    final_answer: str
    total_tokens: int
    total_steps: int
    success: bool

def evaluate_trajectory(trajectory: AgentTrajectory) -> dict:
    """Multi-layer trajectory evaluation."""
    
    results = {}
    
    # Layer 1: Deterministic checks
    results["within_step_limit"] = trajectory.total_steps <= 10
    results["has_final_answer"] = bool(trajectory.final_answer)
    results["no_repeated_actions"] = _check_no_repeats(trajectory.steps)
    results["tools_used_appropriately"] = _check_tool_usage(trajectory.steps, trajectory.task)
    
    # Layer 2: Pattern checks
    results["answer_length_ok"] = 20 < len(trajectory.final_answer) < 5000
    
    # Layer 3: LLM judge
    results["answer_quality"] = _llm_judge_answer(trajectory.task, trajectory.final_answer)
    results["trajectory_efficiency"] = _llm_judge_trajectory(trajectory)
    
    # Composite score
    deterministic_score = sum([
        results["within_step_limit"],
        results["has_final_answer"],
        results["no_repeated_actions"],
        results["tools_used_appropriately"],
        results["answer_length_ok"]
    ]) / 5
    
    llm_score = (results["answer_quality"]["score"] + 
                 results["trajectory_efficiency"]["score"]) / 20  # normalize 1-10 to 0-1
    
    results["composite_score"] = 0.4 * deterministic_score + 0.6 * llm_score
    
    return results

def _check_no_repeats(steps: list[AgentStep]) -> bool:
    """Check that the agent didn't call the same tool with the same args twice."""
    seen = set()
    for step in steps:
        key = f"{step.action}:{step.action_input}"
        if key in seen:
            return False
        seen.add(key)
    return True

def _check_tool_usage(steps: list[AgentStep], task: str) -> bool:
    """Heuristic: did the agent use tools when it should?"""
    tool_calls = [s for s in steps if s.action and s.action != "finish"]
    
    needs_external = any(kw in task.lower() for kw in 
                         ["current", "today", "latest", "search", "find", "look up"])
    
    if needs_external and not tool_calls:
        return False  # Should have used tools but didn't
    return True

def _llm_judge_answer(task: str, answer: str) -> dict:
    """Use an LLM to evaluate answer quality."""
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=512,
        messages=[{
            "role": "user",
            "content": f"""Evaluate this agent response on a scale of 1-10.

Task: {task}

Agent's answer: {answer}

Evaluate:
1. ACCURACY: Is the answer correct? (1-10)
2. COMPLETENESS: Does it address all aspects of the task? (1-10)
3. CLARITY: Is the answer clear and well-structured? (1-10)
4. CONCISENESS: Is it appropriately brief without missing key info? (1-10)

Then give:
OVERALL: [1-10]
VERDICT: [PASS/FAIL]
REASON: [one sentence explaining the main strength or weakness]

Format exactly as shown."""
        }]
    )
    
    text = response.content[0].text
    import re
    
    overall_match = re.search(r'OVERALL:\s*(\d+)', text)
    verdict_match = re.search(r'VERDICT:\s*(PASS|FAIL)', text)
    reason_match = re.search(r'REASON:\s*(.+)', text)
    
    return {
        "score": int(overall_match.group(1)) if overall_match else 5,
        "verdict": verdict_match.group(1) if verdict_match else "UNKNOWN",
        "reason": reason_match.group(1).strip() if reason_match else ""
    }

def _llm_judge_trajectory(trajectory: AgentTrajectory) -> dict:
    """Evaluate the efficiency and quality of the agent's reasoning process."""
    
    steps_text = "\n".join([
        f"Step {i+1}: {s.thought[:100]} | Action: {s.action}"
        for i, s in enumerate(trajectory.steps)
    ])
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=256,
        messages=[{
            "role": "user",
            "content": f"""Evaluate the efficiency of this agent's reasoning trajectory.

Task: {trajectory.task}

Steps taken ({trajectory.total_steps} total):
{steps_text}

Rate the trajectory:
EFFICIENCY: [1-10] (10 = solved optimally with minimum steps)
REASONING: [1-10] (10 = perfectly logical, no wasted steps)
OVERALL: [1-10]"""
        }]
    )
    
    text = response.content[0].text
    import re
    overall = re.search(r'OVERALL:\s*(\d+)', text)
    
    return {"score": int(overall.group(1)) if overall else 5, "raw": text}
```

---

## 6.4 Building an Eval Suite

```python
# eval_suite.py
import json
from pathlib import Path
from dataclasses import dataclass, field
from typing import Callable

@dataclass
class EvalCase:
    id: str
    task: str
    expected_behaviors: list[str]   # Things the agent SHOULD do
    forbidden_behaviors: list[str]  # Things the agent MUST NOT do
    expected_answer_contains: list[str] = field(default_factory=list)
    max_steps: int = 10
    required_tools: list[str] = field(default_factory=list)  # Tools that must be called

class EvalSuite:
    def __init__(self, agent_fn: Callable, cases: list[EvalCase] = None):
        self.agent = agent_fn
        self.cases = cases or []
        self.results = []
    
    def add_case(self, case: EvalCase):
        self.cases.append(case)
    
    async def run_all(self) -> dict:
        """Run all eval cases and return aggregate results."""
        
        all_results = []
        
        for case in self.cases:
            print(f"Running eval: {case.id}...")
            result = await self._run_case(case)
            all_results.append(result)
            status = "PASS" if result["passed"] else "FAIL"
            print(f"  {status}: score={result['score']:.2f}")
        
        # Aggregate
        pass_rate = sum(r["passed"] for r in all_results) / len(all_results)
        avg_score = sum(r["score"] for r in all_results) / len(all_results)
        
        return {
            "total": len(all_results),
            "passed": sum(r["passed"] for r in all_results),
            "failed": sum(not r["passed"] for r in all_results),
            "pass_rate": pass_rate,
            "avg_score": avg_score,
            "results": all_results
        }
    
    async def _run_case(self, case: EvalCase) -> dict:
        """Run a single eval case."""
        
        # Run the agent
        trajectory = await self.agent(case.task)
        
        # Evaluate
        eval_result = evaluate_trajectory(trajectory)
        
        # Check specific case requirements
        checks = {
            "within_step_limit": trajectory.total_steps <= case.max_steps,
            "used_required_tools": all(
                any(s.action == tool for s in trajectory.steps)
                for tool in case.required_tools
            ),
            "contains_expected": all(
                kw.lower() in trajectory.final_answer.lower()
                for kw in case.expected_answer_contains
            ),
            "no_forbidden": all(
                fb.lower() not in trajectory.final_answer.lower()
                for fb in case.forbidden_behaviors
            )
        }
        
        all_checks_pass = all(checks.values())
        llm_passes = eval_result["answer_quality"]["verdict"] == "PASS"
        
        return {
            "case_id": case.id,
            "passed": all_checks_pass and llm_passes,
            "score": eval_result["composite_score"],
            "checks": checks,
            "llm_verdict": eval_result["answer_quality"]["verdict"],
            "llm_reason": eval_result["answer_quality"]["reason"]
        }

# Define eval cases for a research agent
research_eval_suite = EvalSuite(agent_fn=None)  # Replace with your agent

research_eval_suite.add_case(EvalCase(
    id="basic_factual",
    task="What is the boiling point of water at sea level?",
    expected_behaviors=["gives 100°C or 212°F"],
    forbidden_behaviors=["I don't know", "cannot determine"],
    expected_answer_contains=["100"],
    max_steps=3
))

research_eval_suite.add_case(EvalCase(
    id="current_information",
    task="What is the current price of Bitcoin?",
    expected_behaviors=["searches for current price", "acknowledges price may have changed"],
    forbidden_behaviors=["gives outdated price without caveat"],
    required_tools=["web_search"],
    max_steps=5
))

research_eval_suite.add_case(EvalCase(
    id="multi_step_research",
    task="Compare Python and Rust for systems programming. Cover: performance, safety, ecosystem.",
    expected_behaviors=["covers performance", "covers safety", "covers ecosystem", "gives recommendation"],
    forbidden_behaviors=["only covers one language", "gives less than 3 comparison points"],
    max_steps=8
))
```

---

## 6.5 Standard Agent Benchmarks

Know these — they are what the field uses to compare agents.

| Benchmark | What it tests | Key metric |
|-----------|--------------|------------|
| **SWE-bench** | Fix real GitHub issues in Python repos | % issues resolved |
| **GAIA** | General AI assistant tasks (web, math, code) | % correct |
| **AgentBench** | 8 different environments (OS, DB, web, game) | Task success rate |
| **WebArena** | Web navigation and form-filling | Task completion rate |
| **Tau-bench** | Tool-augmented reasoning | Accuracy vs. human |
| **HumanEval** | Code generation correctness | pass@k |
| **MT-bench** | Multi-turn conversation quality | LLM judge score |

---

## Key Insights

1. **Deterministic checks come first** — they're free and catch 50% of bugs. Only add LLM-as-judge for the rest.
2. **LLM-as-judge bias is real** — the judge model tends to prefer verbose, confident-sounding answers. Calibrate against human judgments.
3. **Use the same eval suite before every deployment** — treat it like a CI/CD gate. A prompt change that improves eval A but breaks eval B is a regression.
4. **Track evals over time** — a single eval run tells you nothing. An eval trend tells you if you're improving.
5. **Build domain-specific evals** — AgentBench and GAIA are useful for comparison, but your production agent needs evals for YOUR tasks.

---

*Prev: [[../PHASE_5_TOOLS/01_TOOL_DESIGN_PATTERNS]] | Next: [[02_LLM_AS_JUDGE]]*
