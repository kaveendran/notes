# Phase 1 — Reasoning Architecture: Tree of Thoughts

> **The core question**: ReAct commits to one path. What if the first path is wrong? Tree of Thoughts lets an agent explore multiple reasoning paths simultaneously and pick the best one — like a chess engine exploring move trees.

---

## 2.1 The Limitation of Linear Reasoning

Imagine you're debugging a complex bug. ReAct would:
1. Hypothesize cause A → test → wrong
2. Hypothesize cause B → test → wrong
3. Hypothesize cause C → test → right

Each wrong hypothesis costs tokens and time. Worse: hypothesis B's result might have changed some state, making hypothesis C harder to test.

Human experts don't work this way. A senior engineer thinks "This could be a race condition, a null pointer, or a configuration issue" simultaneously — then picks the most likely candidate to investigate first based on evidence weighting.

**Tree of Thoughts (ToT)** gives agents this superpower.

---

## 2.2 Tree of Thoughts — The Architecture

**Paper**: "Tree of Thoughts: Deliberate Problem Solving with Large Language Models" — Yao, Yu et al., Princeton/Google DeepMind, 2023

### Core idea

Replace the linear Thought → Action chain with a **tree** where:
- Each node is a **thought state** (partial solution or reasoning step)
- Each edge is a **thought expansion** (generating next possible steps)
- **Evaluation** scores each node
- **Search** determines which nodes to expand next

```
                    [Problem]
                   /    |    \
              [A]       [B]       [C]       ← Step 1 thoughts
             / \        |        / \
           [A1][A2]    [B1]    [C1][C2]    ← Step 2 thoughts
                |                |
              [A2a]            [C1a]       ← Best paths
                ↓                ↓
          [SOLUTION?]      [SOLUTION?]    ← Evaluate both
```

### The four components

**1. Thought Decomposition**
Break the problem into steps that are "big enough to be meaningful but small enough for the LLM to evaluate."

**2. Thought Generation**
At each node, generate k candidate next thoughts:
```python
def generate_thoughts(state: str, k: int = 3) -> list[str]:
    prompt = f"""
    Current state: {state}
    
    Generate {k} different possible next steps to solve this problem.
    Each step should be on its own line, starting with "Step: "
    """
    # Call LLM and parse k thoughts
```

**3. State Evaluation**
Score each thought state (is this a promising path?):
```python
def evaluate_state(problem: str, state: str) -> float:
    prompt = f"""
    Problem: {problem}
    Current progress: {state}
    
    Rate how promising this path is on a scale of 1-10.
    Consider: Are we making progress? Is this approach viable?
    Rating: """
    # Extract numeric score from LLM response
```

**4. Search Algorithm**
Two strategies:
- **BFS** (Breadth-First Search): explore all nodes at depth k before going deeper
- **DFS** (Depth-First Search): go deep on the most promising path first

---

## 2.3 Implementation

```python
from dataclasses import dataclass, field
from typing import Optional
import heapq

@dataclass
class ThoughtNode:
    thought: str
    depth: int
    score: float = 0.0
    children: list['ThoughtNode'] = field(default_factory=list)
    parent: Optional['ThoughtNode'] = None
    
    def path(self) -> list[str]:
        """Return full path from root to this node."""
        nodes = []
        current = self
        while current:
            nodes.append(current.thought)
            current = current.parent
        return list(reversed(nodes))

class TreeOfThoughts:
    def __init__(self, llm_client, breadth: int = 3, depth: int = 4, 
                 beam_width: int = 2):
        self.client = llm_client
        self.breadth = breadth      # k thoughts per node
        self.depth = depth          # max tree depth
        self.beam_width = beam_width  # keep top-k nodes at each level
    
    def generate_thoughts(self, problem: str, path: list[str]) -> list[str]:
        context = "\n".join([f"Step {i+1}: {t}" for i, t in enumerate(path)])
        
        response = self.client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=1024,
            messages=[{
                "role": "user",
                "content": f"""Problem: {problem}

Progress so far:
{context if context else "No steps taken yet."}

Generate {self.breadth} different possible next steps.
Each step should be concrete and move toward solving the problem.
Format each as: STEP: [your step here]"""
            }]
        )
        
        text = response.content[0].text
        steps = [line.replace("STEP:", "").strip() 
                 for line in text.split('\n') 
                 if line.startswith("STEP:")]
        return steps[:self.breadth]
    
    def evaluate_state(self, problem: str, path: list[str]) -> float:
        context = "\n".join([f"Step {i+1}: {t}" for i, t in enumerate(path)])
        
        response = self.client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=256,
            messages=[{
                "role": "user",
                "content": f"""Problem: {problem}

Reasoning path taken:
{context}

Rate how likely this path leads to a correct solution.
Consider: logical consistency, progress made, viability.
Respond with ONLY a number from 1 to 10. No explanation."""
            }]
        )
        
        try:
            return float(response.content[0].text.strip())
        except ValueError:
            return 5.0  # default mid-score if parsing fails
    
    def is_solution(self, problem: str, path: list[str]) -> tuple[bool, str]:
        context = "\n".join([f"Step {i+1}: {t}" for i, t in enumerate(path)])
        
        response = self.client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=512,
            messages=[{
                "role": "user",
                "content": f"""Problem: {problem}

Reasoning path:
{context}

Has this path reached a complete solution?
If YES, provide the final answer after "ANSWER: "
If NO, respond with just "INCOMPLETE"."""
            }]
        )
        
        text = response.content[0].text
        if "ANSWER:" in text:
            answer = text.split("ANSWER:", 1)[1].strip()
            return True, answer
        return False, ""
    
    def solve(self, problem: str) -> str:
        # Beam search: maintain top beam_width candidates at each depth
        
        # Initialize with root thoughts
        root_thoughts = self.generate_thoughts(problem, [])
        
        # Score all root thoughts
        candidates = []
        for thought in root_thoughts:
            score = self.evaluate_state(problem, [thought])
            candidates.append((score, [thought]))
        
        # Sort by score descending, keep top beam_width
        candidates.sort(key=lambda x: x[0], reverse=True)
        candidates = candidates[:self.beam_width]
        
        for depth in range(1, self.depth):
            # Check if any current candidate is a solution
            for score, path in candidates:
                is_sol, answer = self.is_solution(problem, path)
                if is_sol:
                    print(f"Solution found at depth {depth}!")
                    print(f"Path: {' → '.join(path)}")
                    return answer
            
            # Expand all candidates
            next_candidates = []
            for score, path in candidates:
                new_thoughts = self.generate_thoughts(problem, path)
                for thought in new_thoughts:
                    new_path = path + [thought]
                    new_score = self.evaluate_state(problem, new_path)
                    next_candidates.append((new_score, new_path))
            
            # Beam: keep only top beam_width
            next_candidates.sort(key=lambda x: x[0], reverse=True)
            candidates = next_candidates[:self.beam_width]
            
            print(f"Depth {depth+1}: Best score = {candidates[0][0]:.1f}")
        
        # Return best available answer even if not fully solved
        if candidates:
            _, best_path = candidates[0]
            return f"Best attempt: {' → '.join(best_path)}"
        return "No solution found."


# Usage
from anthropic import Anthropic
client = Anthropic()

tot = TreeOfThoughts(client, breadth=3, depth=4, beam_width=2)

problem = """
A farmer has chickens and rabbits. 
Total animals: 20. Total legs: 56. 
How many of each animal are there?
"""

answer = tot.solve(problem)
print(f"\nFinal Answer: {answer}")
```

---

## 2.4 When to Use ToT vs ReAct

| Situation | Use | Why |
|-----------|-----|-----|
| Single clear path to answer | ReAct | ToT overhead not worth it |
| Writing/creative tasks | ToT | Multiple drafts, pick best |
| Complex debugging | ToT | Multiple hypotheses |
| Real-time user interaction | ReAct | ToT is too slow for chat |
| Strategic planning | ToT | Need to explore trade-offs |
| Math problems with backtracking | ToT | Need to try multiple approaches |
| API calls in production | ReAct | ToT doubles/triples LLM calls |

**Rule of thumb**: If a problem has a single obvious next step, use ReAct. If the problem requires exploration or has multiple valid approaches, use ToT.

---

## 2.5 ToT Variants and Extensions

### Self-Consistency
Instead of evaluating paths explicitly, generate N independent CoT paths and take the majority vote answer. Cheaper than full ToT, surprisingly effective.

```python
def self_consistency(question: str, n: int = 5) -> str:
    answers = []
    for _ in range(n):
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=512,
            messages=[{
                "role": "user",
                "content": f"{question}\n\nThink step by step, then give your final answer."
            }],
            temperature=0.8  # Higher temp for diversity
        )
        # Extract final answer from response
        answers.append(extract_answer(response.content[0].text))
    
    # Majority vote
    from collections import Counter
    return Counter(answers).most_common(1)[0][0]
```

### Graph of Thoughts (GoT)
Extension that allows thoughts to merge (not just branch). Two separate reasoning paths can combine their insights into a single merged node. Used for summarization and analysis tasks.

### Algorithm of Thoughts (AoT)
Rather than letting the LLM choose the tree structure, AoT injects a specific algorithmic structure (e.g., DFS, dynamic programming steps) into the prompt.

---

## Key Insights

1. **ToT is expensive** — each node requires LLM calls for generation AND evaluation. A depth-4, breadth-3 tree requires up to 12 generation calls + 12 evaluation calls. Budget accordingly.
2. **The evaluator is the weak link** — if your state evaluator gives wrong scores, the search goes in the wrong direction. Spend time on evaluation quality.
3. **Most production agents don't need full ToT** — self-consistency is often good enough and much cheaper
4. **ToT shines for offline tasks** — if the agent isn't real-time (e.g., overnight report generation), ToT quality gains are worth the cost

---

*Prev: [[01_COT_REACT_FOUNDATIONS]] | Next: [[03_REFLEXION_AND_SELF_CRITIQUE]]*
