# Phase 1 — Reasoning Architecture: LATS & Monte Carlo Tree Search

> **The core question**: ToT explores via evaluation scores. Can we do better by using a formal search algorithm — one proven in game-playing AI? LATS applies Monte Carlo Tree Search (MCTS) to agent reasoning, unifying planning, reasoning, and acting.

---

## 4.1 Why MCTS for Agents?

Monte Carlo Tree Search was the algorithm that made AlphaGo world-champion level. The insight was:
- The game tree (chess, Go) is too large to search exhaustively
- Random rollouts (play random moves to end) give a signal about which positions are "good"
- Combine tree search (exploit good moves) with random exploration (explore unknown moves)

**The connection to agents**: An agent's action space is also too large to exhaustively explore. An agent needs to:
1. Explore promising action sequences
2. Evaluate how good a partially-executed plan is
3. Backpropagate information about what worked

This is exactly what MCTS does.

---

## 4.2 MCTS Fundamentals

### The four phases

```
                    SELECT
                    (UCT formula)
                    ↓
Root → Node A → Node A.1 → [EXPAND new child nodes]
                              ↓
                         SIMULATE (rollout)
                         Run to terminal state
                              ↓
                         BACKPROPAGATE
                         Update all parent scores
```

**1. SELECT**: Starting from root, select child nodes using UCT (Upper Confidence Trees) formula until you hit a node that hasn't been fully expanded.

UCT formula:
```
score(node) = wins/visits + C * sqrt(ln(parent_visits) / visits)
              ─────────────   ────────────────────────────────────
              exploitation          exploration
```
C is the exploration constant. Higher C = more exploration.

**2. EXPAND**: Add one or more new child nodes to the selected node.

**3. SIMULATE**: From the new node, run a rollout (random or heuristic play) to a terminal state and get a reward.

**4. BACKPROPAGATE**: Update the win/visit counts of all nodes on the path from the selected node back to root.

---

## 4.3 LATS: Language Agent Tree Search

**Paper**: "Language Agent Tree Search Unifies Reasoning, Acting, and Planning in Language Models" — Liu et al., 2023

### What LATS changes

| Component | Standard MCTS | LATS |
|-----------|---------------|------|
| Nodes | Game positions | Agent reasoning states |
| Expansion | Legal moves | LLM-generated thoughts/actions |
| Simulation | Random rollout | LLM generates trajectory to completion |
| Evaluation | Win/loss | LLM evaluator or environment reward |
| Backprop | Standard | Same, but with verbal feedback |

### LATS node structure

```python
@dataclass
class LATSNode:
    state: str          # Current reasoning state (observations so far)
    action: str         # Action that led to this state
    depth: int
    visits: int = 0
    value: float = 0.0  # Accumulated reward
    children: list = field(default_factory=list)
    parent: 'LATSNode' = None
    is_terminal: bool = False
    feedback: str = ""  # Verbal feedback from reflection
    
    def ucb_score(self, c: float = 1.41) -> float:
        if self.visits == 0:
            return float('inf')
        parent_visits = self.parent.visits if self.parent else self.visits
        exploitation = self.value / self.visits
        exploration = c * (math.log(parent_visits) / self.visits) ** 0.5
        return exploitation + exploration
```

### Full LATS implementation

```python
import math
import random
from anthropic import Anthropic

client = Anthropic()

class LATS:
    def __init__(self, breadth: int = 3, depth: int = 4, 
                 simulations: int = 10, c: float = 1.41):
        self.breadth = breadth        # Actions per expansion
        self.depth = depth            # Max tree depth
        self.simulations = simulations  # MCTS simulations to run
        self.c = c                    # Exploration constant
    
    def select(self, node: LATSNode) -> LATSNode:
        """Select the most promising unexplored node using UCB."""
        while node.children:
            unexplored = [c for c in node.children if c.visits == 0]
            if unexplored:
                return random.choice(unexplored)
            node = max(node.children, key=lambda n: n.ucb_score(self.c))
        return node
    
    def expand(self, node: LATSNode, task: str) -> list[LATSNode]:
        """Generate new child nodes by asking LLM for possible actions."""
        
        path_context = self._get_path(node)
        
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=1024,
            messages=[{
                "role": "user",
                "content": f"""Task: {task}

Current progress:
{path_context}

{f"Previous reflection: {node.feedback}" if node.feedback else ""}

Generate {self.breadth} distinct possible next actions/thoughts.
Each should represent a meaningfully different approach.
Format each on its own line as: ACTION: [action description]"""
            }]
        )
        
        text = response.content[0].text
        actions = [line.replace("ACTION:", "").strip() 
                  for line in text.split('\n') 
                  if line.startswith("ACTION:")][:self.breadth]
        
        children = []
        for action in actions:
            child = LATSNode(
                state=node.state + f"\n{action}",
                action=action,
                depth=node.depth + 1,
                parent=node
            )
            node.children.append(child)
            children.append(child)
        
        return children
    
    def simulate(self, node: LATSNode, task: str) -> float:
        """Simulate a rollout from this node to completion. Return reward."""
        
        path_context = self._get_path(node)
        
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=2048,
            messages=[{
                "role": "user",
                "content": f"""Task: {task}

Starting from this point:
{path_context}

Complete the task from here. Think step by step and provide a final answer.

Then rate the quality of your solution:
QUALITY: [1-10] 
REASON: [why this score]
ANSWER: [the actual answer]"""
            }]
        )
        
        text = response.content[0].text
        
        # Extract quality score
        import re
        quality_match = re.search(r'QUALITY:\s*(\d+)', text)
        score = float(quality_match.group(1)) / 10.0 if quality_match else 0.5
        
        # Store the simulation's answer in the node for later retrieval
        answer_match = re.search(r'ANSWER:\s*(.+)', text, re.DOTALL)
        if answer_match:
            node.state += f"\n\nSimulated conclusion: {answer_match.group(1).strip()[:200]}"
        
        return score
    
    def reflect(self, node: LATSNode, task: str, score: float) -> str:
        """Generate verbal reflection if score was low."""
        if score > 0.6:
            return ""  # Don't reflect on good outcomes
        
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=256,
            messages=[{
                "role": "user",
                "content": f"""Task: {task}
                
Path taken:
{self._get_path(node)}

Quality score: {score:.1f}/1.0

In 1-2 sentences, what went wrong and what would make a better approach?
Start with: "The issue was..."
"""
            }]
        )
        
        return response.content[0].text.strip()
    
    def backpropagate(self, node: LATSNode, reward: float):
        """Propagate reward up the tree."""
        while node:
            node.visits += 1
            node.value += reward
            node = node.parent
    
    def solve(self, task: str) -> str:
        # Create root node
        root = LATSNode(state="Start", action="", depth=0)
        
        best_answer = ""
        best_score = 0.0
        
        for sim in range(self.simulations):
            print(f"Simulation {sim+1}/{self.simulations}")
            
            # 1. Select
            node = self.select(root)
            
            # 2. Expand (if not at max depth and not terminal)
            if node.depth < self.depth and not node.is_terminal:
                if not node.children:
                    children = self.expand(node, task)
                    if children:
                        node = children[0]  # Start with first child
            
            # 3. Simulate
            reward = self.simulate(node, task)
            
            # Track best
            if reward > best_score:
                best_score = reward
                best_answer = node.state.split("Simulated conclusion:")[-1].strip() if "Simulated conclusion:" in node.state else node.state
            
            # 4. Reflect on poor outcomes
            if reward < 0.5:
                node.feedback = self.reflect(node, task, reward)
            
            # 5. Backpropagate
            self.backpropagate(node, reward)
        
        # Return the answer from the most visited node
        return f"Best answer (score: {best_score:.2f}):\n{best_answer}"
    
    def _get_path(self, node: LATSNode) -> str:
        """Get the full path from root to this node."""
        path = []
        current = node
        while current and current.action:
            path.append(current.action)
            current = current.parent
        return "\n".join(reversed(path)) if path else "No steps yet"


# Usage
lats = LATS(breadth=3, depth=4, simulations=8)
result = lats.solve("""
Design a system for a smart home that:
1. Monitors 10 rooms for temperature and humidity
2. Automatically adjusts heating/cooling
3. Alerts the owner if any reading is anomalous
4. Learns optimal settings based on time of day

Describe the architecture, data flow, and key components.
""")
print(result)
```

---

## 4.4 LATS vs ToT vs ReAct: Choosing the Right Algorithm

```
Complexity of task ──────────────────────────────────────►
Low                                                    High

[ReAct]          [Self-Consistency]    [ToT]         [LATS]
Linear chain     N independent paths  Beam search   Full MCTS
1x token cost    Nx token cost         2-3x cost     5-10x cost
Works for most   Good for amb. tasks  Complex plans  Expert-level
```

### Decision framework

```python
def choose_algorithm(task_properties: dict) -> str:
    if task_properties["has_clear_path"]:
        return "ReAct"
    elif task_properties["needs_diversity"] and not task_properties["needs_exploration"]:
        return "Self-Consistency"
    elif task_properties["depth"] < 4 and task_properties["breadth"] < 5:
        return "ToT"
    elif task_properties["high_stakes"] or task_properties["needs_optimization"]:
        return "LATS"
    else:
        return "Reflexion"  # Budget-conscious alternative
```

---

## 4.5 Reasoning Algorithm Comparison Table

| Algorithm | Year | Core Idea | Token Cost | Best For |
|-----------|------|-----------|-----------|---------|
| CoT | 2022 | Intermediate steps | 1.5x | Multi-step reasoning |
| Zero-shot CoT | 2022 | "Think step by step" | 1.2x | Quick improvement |
| Self-Consistency | 2022 | Majority vote | Nx | Ambiguous tasks |
| ReAct | 2022 | Thought-Action-Observation | 2x | Tool use, retrieval |
| Reflexion | 2023 | Verbal RL across attempts | 2x per retry | Tasks with clear eval |
| ToT | 2023 | Tree exploration | 4-10x | Planning, writing |
| LATS | 2023 | MCTS + verbal reflection | 5-15x | Expert-level tasks |

---

## Key Insights

1. **Most production agents don't need LATS** — it's computationally expensive. Use it for high-value offline tasks where quality matters more than cost.
2. **The evaluator (reward function) is everything** — in game MCTS, the reward is clear (win/loss). In LATS, you need to design a good reward signal. This is the hardest part.
3. **Reflexion is LATS's cheap cousin** — for most tasks, Reflexion gives 80% of LATS quality at 20% of the cost
4. **All four algorithms can be combined** — run ReAct for each LATS simulation step, use Reflexion within MCTS nodes, run ToT for expansion. The algorithms compose.

---

*Prev: [[03_REFLEXION_AND_SELF_CRITIQUE]] | Next: [[LAB_REASONING_ENGINE]]*
