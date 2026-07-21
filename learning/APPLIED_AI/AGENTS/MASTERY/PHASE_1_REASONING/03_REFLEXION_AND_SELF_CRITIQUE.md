# Phase 1 — Reasoning Architecture: Reflexion & Self-Critique

> **The core question**: What if an agent could learn from its own failures within a single session — without any parameter updates? Reflexion is verbal reinforcement learning: the agent writes a critique of what went wrong and uses it to try again.

---

## 3.1 The Problem with Single-Pass Agents

Standard ReAct agents have a fundamental flaw: they have no mechanism for learning from failure within a task. If step 4 fails, the agent either:
- Retries the same thing (loops)
- Gives up
- Continues blindly (compounding errors)

What a good human expert does is different: they **stop, reflect, understand why they failed, and formulate a better strategy before retrying**.

Reflexion makes this explicit and automatic.

---

## 3.2 Reflexion Architecture

**Paper**: "Reflexion: Language Agents with Verbal Reinforcement Learning" — Shinn, Labash, Gopalan, Arora, Kambhampati, 2023

### The three-component loop

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│   ┌──────────┐    trajectory     ┌──────────────────┐   │
│   │  ACTOR   │──────────────────►│   EVALUATOR      │   │
│   │          │                   │                  │   │
│   │ (ReAct   │◄──────────────────│  Did we succeed? │   │
│   │  agent)  │   next task       └──────────┬───────┘   │
│   └──────────┘                             │           │
│        ▲                                   │ failure    │
│        │ verbal feedback                   ▼           │
│   ┌────┴──────────────────────────────────────────┐    │
│   │              SELF-REFLECTOR                   │    │
│   │                                               │    │
│   │  "What went wrong? What should I do          │    │
│   │   differently next time?"                    │    │
│   │                                               │    │
│   │  Stores reflection in episodic memory        │    │
│   └───────────────────────────────────────────────┘    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**Actor**: Standard ReAct agent that executes the task
**Evaluator**: Scores the trajectory (did the agent succeed?)
**Self-Reflector**: Given the failed trajectory + evaluator signal, generates a verbal critique that is stored in memory

On the next attempt, the Actor reads the prior reflection from memory and uses it to avoid the same mistakes.

---

## 3.3 Implementation

```python
from anthropic import Anthropic
from dataclasses import dataclass
from typing import Optional

client = Anthropic()

@dataclass
class ReflexionMemory:
    task: str
    trajectory: list[str]
    outcome: str  # "success" or "failure"
    reflection: str

class ReflexionAgent:
    def __init__(self, max_attempts: int = 4):
        self.max_attempts = max_attempts
        self.memory: list[ReflexionMemory] = []
    
    def run_attempt(self, task: str, prior_reflections: list[str]) -> tuple[list[str], str]:
        """Run one attempt of the task. Returns (trajectory, final_answer)."""
        
        # Build context from prior reflections
        reflection_context = ""
        if prior_reflections:
            reflection_context = "\n\nLearnings from previous attempts:\n" + \
                "\n".join([f"- {r}" for r in prior_reflections])
        
        system = f"""You are an agent solving problems step by step.
Use Thought/Action/Observation format.
{reflection_context}

Available actions:
- calculate(expr): evaluate math expression
- search(query): search for information
- finish(answer): submit final answer"""
        
        messages = [{"role": "user", "content": f"Task: {task}"}]
        trajectory = []
        
        for step in range(10):
            response = client.messages.create(
                model="claude-sonnet-4-6",
                max_tokens=1024,
                system=system,
                messages=messages,
            )
            
            output = response.content[0].text
            trajectory.append(output)
            messages.append({"role": "assistant", "content": output})
            
            if "finish(" in output.lower():
                # Extract answer
                import re
                match = re.search(r'finish\((.+?)\)', output, re.IGNORECASE)
                final_answer = match.group(1).strip('"\'') if match else output
                return trajectory, final_answer
            
            # Execute action and add observation
            observation = self._execute_action(output)
            observation_msg = f"Observation: {observation}"
            trajectory.append(observation_msg)
            messages.append({"role": "user", "content": observation_msg})
        
        return trajectory, "No answer reached"
    
    def evaluate(self, task: str, trajectory: list[str], answer: str) -> tuple[bool, str]:
        """Evaluate whether the attempt succeeded. Returns (success, reason)."""
        
        traj_text = "\n".join(trajectory[-6:])  # Last 6 steps
        
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=256,
            messages=[{
                "role": "user",
                "content": f"""Task: {task}

Final answer given: {answer}

Last steps taken:
{traj_text}

Did the agent successfully complete the task?
Respond with:
SUCCESS: [reason]
or
FAILURE: [reason why it failed]"""
            }]
        )
        
        eval_text = response.content[0].text
        success = eval_text.startswith("SUCCESS")
        return success, eval_text
    
    def reflect(self, task: str, trajectory: list[str], failure_reason: str) -> str:
        """Generate a verbal reflection on what went wrong."""
        
        traj_text = "\n".join(trajectory)
        
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=512,
            messages=[{
                "role": "user",
                "content": f"""You attempted this task and failed:

Task: {task}

Your trajectory:
{traj_text}

Why you failed: {failure_reason}

Write a concise reflection (2-3 sentences) on:
1. What specific mistake led to failure
2. What you should do differently next attempt

Start with "In my next attempt, I will..."
"""
            }]
        )
        
        return response.content[0].text
    
    def solve(self, task: str) -> str:
        """Main solve loop with reflection."""
        
        prior_reflections = []
        
        for attempt in range(self.max_attempts):
            print(f"\n{'='*50}")
            print(f"Attempt {attempt + 1}/{self.max_attempts}")
            
            # Load relevant prior reflections from memory
            relevant_reflections = [
                m.reflection for m in self.memory 
                if m.outcome == "failure"
            ][-3:]  # Last 3 failures
            
            # Run the attempt
            trajectory, answer = self.run_attempt(task, relevant_reflections)
            print(f"Answer: {answer}")
            
            # Evaluate
            success, reason = self.evaluate(task, trajectory, answer)
            print(f"Evaluation: {'SUCCESS' if success else 'FAILURE'}")
            
            if success:
                self.memory.append(ReflexionMemory(
                    task=task,
                    trajectory=trajectory,
                    outcome="success",
                    reflection=""
                ))
                return answer
            
            # Reflect on failure
            reflection = self.reflect(task, trajectory, reason)
            print(f"Reflection: {reflection}")
            
            self.memory.append(ReflexionMemory(
                task=task,
                trajectory=trajectory,
                outcome="failure",
                reflection=reflection
            ))
            prior_reflections.append(reflection)
        
        return f"Failed after {self.max_attempts} attempts. Last answer: {answer}"
    
    def _execute_action(self, thought_text: str) -> str:
        """Execute an action from the agent's thought text."""
        import re
        # Parse action from thought
        calc_match = re.search(r'calculate\((.+?)\)', thought_text)
        if calc_match:
            try:
                return str(eval(calc_match.group(1)))
            except:
                return "Error evaluating expression"
        
        search_match = re.search(r'search\((.+?)\)', thought_text)
        if search_match:
            return f"[Search result for: {search_match.group(1)}]"
        
        return "No action recognized"


# Usage
agent = ReflexionAgent(max_attempts=4)
result = agent.solve("""
Calculate the compound annual growth rate (CAGR) for an investment 
that grew from $10,000 to $18,000 over 6 years. 
Round to 2 decimal places.
""")
print(f"\nFinal Result: {result}")
```

---

## 3.4 Self-Critique Without External Evaluator

A lighter-weight version: the agent critiques its own output directly.

```python
def self_critique_agent(task: str) -> str:
    """Agent that generates answer, critiques it, and refines."""
    
    # Phase 1: Generate initial answer
    initial = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        messages=[{"role": "user", "content": task}]
    ).content[0].text
    
    # Phase 2: Critique
    critique = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=512,
        messages=[{
            "role": "user",
            "content": f"""Task: {task}

Initial attempt:
{initial}

Critique this answer:
1. What is correct?
2. What is wrong or missing?
3. What specific improvements are needed?

Be harsh and specific."""
        }]
    ).content[0].text
    
    # Phase 3: Refine
    refined = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        messages=[{
            "role": "user",
            "content": f"""Task: {task}

Initial attempt:
{initial}

Critique:
{critique}

Now write an improved answer that addresses all the critique points."""
        }]
    ).content[0].text
    
    return refined
```

This is a common pattern in production agents: **generate → critique → refine**. It can be applied to any agent output (code, reports, plans, emails).

---

## 3.5 Constitutional Self-Critique

Anthropic's approach: the agent evaluates its own outputs against a set of principles ("the constitution") and revises accordingly.

```python
CONSTITUTION = """
1. Be factually accurate — only state things you know to be true
2. Be concise — do not include filler or unnecessary repetition
3. Be complete — address all aspects of the task
4. Be honest about uncertainty — say when you don't know
"""

def constitutional_agent(task: str) -> str:
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        messages=[{
            "role": "user",
            "content": f"""Task: {task}

First provide your initial response.
Then evaluate your response against these principles:
{CONSTITUTION}

Then provide a revised response that better follows the principles.

Format:
INITIAL: [your first response]
EVALUATION: [how well it follows each principle]
REVISED: [your improved response]"""
        }]
    ).content[0].text
    
    # Extract the revised section
    if "REVISED:" in response:
        return response.split("REVISED:", 1)[1].strip()
    return response
```

---

## 3.6 When Reflexion Works Best

**Good fit**:
- Tasks with clear success/failure signal (code runs or doesn't, math answer correct or wrong)
- Tasks where common mistakes are predictable
- Iterative writing or planning tasks

**Poor fit**:
- Real-time tasks (reflection takes extra LLM calls)
- Tasks where every attempt is equally novel
- Tasks without a clear evaluator (how do you know the reflection worked?)

**Key insight**: The quality of Reflexion depends entirely on the quality of the evaluator. A bad evaluator generates useless reflections. Invest in your evaluation signal first.

---

## Key Insights

1. **Reflexion is cheap RL** — you get improvement without gradient descent, just by storing verbal memories
2. **The reflection prompt is critical** — "what went wrong" without structure produces vague reflections. Force the agent to be specific: "the specific step that failed was X because Y"
3. **Memory management matters** — don't dump all reflections into context. Retrieve only the relevant ones (same task type, similar failure mode)
4. **Combine with ToT** — use Reflexion at the task level (retry failed tasks) and ToT at the step level (explore multiple approaches within an attempt)

---

*Prev: [[02_TREE_OF_THOUGHTS]] | Next: [[04_LATS_AND_MCTS]]*
