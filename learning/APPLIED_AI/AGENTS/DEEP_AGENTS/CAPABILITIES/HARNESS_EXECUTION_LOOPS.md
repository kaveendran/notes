# Agent Execution Loop Patterns

Parent: [[AGENT HARNESS]]

---

## Quick Reference

| Pattern           | Key Idea                                  | Best For                          | Cost    |
| ----------------- | ----------------------------------------- | --------------------------------- | ------- |
| ReAct             | Thought → Action → Observation loop       | Exploratory, uncertain paths      | Medium  |
| Plan-and-Execute  | Separate planning from execution          | Predictable multi-step workflows  | Lower   |
| ReWOO             | Plan all tool calls upfront, run parallel | Max parallelism                   | Lower   |
| Reflexion         | Verbal self-critique → episodic memory    | Iterative improvement tasks       | Higher  |
| Tree of Thoughts  | Explore multiple branches simultaneously  | Combinatorial / creative tasks    | Highest |
| LLM Compiler      | DAG with parallel independent subtasks    | Structured many-subtask problems  | Medium  |

---

## ReAct (Reasoning and Acting)

**Paper**: Yao et al., 2023 — `arxiv.org/abs/2210.03629`

The foundational agent loop. Model alternates between explicit reasoning and tool calls.

```
Thought: [model writes out its reasoning]
Action: tool_name({"param": "value"})
Observation: [tool result injected here]
Thought: [model reflects on observation]
Action: ...
```

**How the harness supports it:**
- Maintains the T-A-O history in context window
- Injects tool results as Observations
- Enforces max iteration count (loop detection)
- Catches and formats tool errors as Observations

**Key failure modes:**
- **Doom loops**: Agent repeats same action without progress → harness must detect and interrupt
- **Context explosion**: Each T-A-O triple grows context → harness applies compaction at thresholds
- **Premature termination**: Agent decides "done" before task is actually complete → output verification

**Mitigation patterns:**
- After N failed iterations, inject a "reconsideration prompt"
- Maintain a "visited actions" log; if duplicated, force alternative reasoning
- Run verification post-completion before declaring success

---

## Plan-and-Execute

**Also known as**: Two-stage agent, Planner-Executor

```
Stage 1 (Planner):
  Input: task description
  Output: structured plan [step1, step2, step3, ...]

Stage 2 (Executor — runs per step):
  Input: plan[i], prior step outputs
  Output: step result

Stage 3 (Synthesizer):
  Input: all step results
  Output: final answer
```

**LLMCompiler variant**: Streams a DAG where independent steps run in parallel. Reports **3.6x speedup** over sequential ReAct.

Paper: Kim et al., 2023 — `arxiv.org/abs/2312.04511`

**Harness responsibilities:**
- Serialize/deserialize the plan
- Dependency tracking for parallel execution
- Fault handling per-step (one step failing shouldn't kill the whole plan)
- Re-planning if environment state changes significantly mid-execution

**Re-planning pattern:**
```
After each step execution:
  if (step_output.signals_plan_change):
      invoke_planner_again(current_state, remaining_plan)
  else:
      continue_with_existing_plan
```

---

## ReWOO (Reasoning Without Observation)

**Paper**: Xu et al., 2023 — `arxiv.org/abs/2305.18323`

Extension of Plan-and-Execute. Planner generates ALL tool calls at once with `#E[n]` placeholders for results.

```
Plan:
  Step 1: search("climate change impact")         #E1
  Step 2: extract_claims(#E1)                     #E2
  Step 3: verify_claim(#E2, source="academic")    #E3

Execution:
  Run Step 1 → fill #E1
  Run Step 2 with #E1 filled → fill #E2
  Run Step 3 with #E2 filled → fill #E3

Solve:
  Final answer using all #E results
```

**Key trade-off**: Planner must correctly anticipate all needed calls before seeing any results. Works well for well-defined information retrieval tasks. Struggles with tasks requiring adaptation.

---

## Reflexion

**Paper**: Shinn et al., 2023 — `arxiv.org/abs/2303.11366`

After task completion, agent reflects on its trajectory and stores verbal feedback as episodic memory.

```
Attempt 1 → [evaluate: failed]
Reflection: "I failed because I searched too broadly. Next time, use more specific search terms."
[Store reflection to memory]

Attempt 2 → [retrieve reflection] → [apply strategy]
```

**Three memory types used:**
1. **Short-term**: Recent trajectory in context window
2. **Episodic**: Stored reflections from prior attempts
3. **Semantic**: General knowledge base (optional)

**Harness responsibilities:**
- Trigger reflection step after task completion/failure
- Persist reflection to episodic store with task metadata
- Retrieve relevant reflections at start of each new attempt (RAG over episodic store)
- Manage reflection store size (prune old/irrelevant reflections)

**Particularly effective for**: Coding tasks, math problems, QA with verifiable answers — anywhere clear success/failure signal exists.

---

## Tree of Thoughts (ToT)

**Paper**: Yao et al., 2023 — `arxiv.org/abs/2305.10601`

Model explores multiple reasoning branches simultaneously. Combines tree search with LLM generation and evaluation.

```
                    [Problem]
                   /    |    \
             [Branch A] [B]  [C]   ← Generate 3 thoughts
                |       |
           [eval: 8] [eval: 3]     ← Score each (BFS/DFS/beam)
                |
          [A1] [A2] [A3]           ← Expand promising branches
```

**Search strategies:**
- **BFS**: Explore all branches level by level
- **DFS**: Dive deep into most promising branch first
- **Beam search**: Keep top-K branches at each level

**Cost**: N branches × M depth levels × 2 (generate + evaluate) = many LLM calls per task

**When it's worth it**: Problems that require systematic exploration where a greedy approach would get stuck (logic puzzles, creative writing, planning with constraints).

**Harness must manage:**
- Branching factor and max depth limits (cost control)
- Evaluation/scoring of partial thoughts
- Backtracking and pruning logic
- Final branch selection and path reconstruction

---

## Choosing the Right Loop

```
Task type?
├── Exploratory / uncertain path → ReAct
├── Well-defined multi-step workflow → Plan-and-Execute
│   └── Many independent parallel subtasks → LLM Compiler (DAG)
│   └── All retrieval steps known upfront → ReWOO
├── Iterative improvement (has success signal) → Reflexion
└── Systematic search needed → Tree of Thoughts (if cost justified)
```

**Hybrid pattern** (common in production):
```
[Plan-and-Execute outer loop]
  → Each step uses [ReAct inner loop] for adaptation
  → Failed steps trigger [Reflexion] for next attempt
```
