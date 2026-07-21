# Agent Harness Engineering

## What is it?

Agent Harness Engineering is the discipline of designing the **infrastructure layer** that wraps around an AI model to make it reliable, capable, and production-grade.

The model generates responses. The harness handles **everything else**.

```
Agent = Model + Harness
```

The harness does NOT change model weights or training. It's purely an architectural layer.
The same model can dramatically improve through harness design alone — no retraining needed.

---

## The OS Analogy

| Component         | Software Equivalent             | Agent Equivalent     |
| ----------------- | ------------------------------- | -------------------- |
| CPU               | Processing unit                 | Model (LLM)          |
| RAM               | Volatile working memory         | Context Window       |
| Operating System  | Resource & lifecycle manager    | Agent Harness        |
| Application       | User-specific logic             | Agent Task / Skill   |

The harness = the OS. Manages context curation, boot sequences, tool drivers, and ensures the agent can run reliably across different tasks.

---

## Why It Matters (Industry Signal)

- **2025**: Year of agents — chased stronger frontier models
- **2026**: Year of agent harnesses — model quality converges, harness quality is the moat

Evidence:
- Manus rewrote its harness **5 times in 6 months** without changing models, improving reliability each iteration
- LangChain re-architected Deep Research **4 times in 1 year** while models stayed constant
- Vercel removed **80% of its agent tools** → better results. Fewer tools = fewer steps = fewer tokens = faster responses

> "The model is commodity. The harness is moat."

---

## What the Harness Manages

1. **Human approval management** — pausing at critical decision points
2. **Filesystem access** — defining accessible directories, allowed operations
3. **Tool call orchestration** — which tools, in what order, with error handling
4. **Sub-agent coordination** — managing child agents, merging outputs
5. **Prompt preset management** — adapting instructions for different task types
6. **Lifecycle hooks** — init, failure handling, retries, structured logging
7. **Context window management** — compaction and summarization to prevent overflow
8. **State persistence** — work continues across sessions without losing progress

---

## Key Components

### 1. Tool Integration Layer

Connects the model to external systems:
- External APIs / HTTP endpoints
- Code executors & shell environments
- Web search & browser automation
- Databases & vector stores
- File system operations
- MCP servers

Tool descriptions inject into the system prompt — **excessive tools degrade performance** by consuming context budget. Only expose tools needed for the current task.

### 2. Memory and State Management

| Memory Layer     | Scope               | Storage              |
| ---------------- | ------------------- | -------------------- |
| Working context  | Current context window | In-memory         |
| Session state    | Current run         | Checkpoint store     |
| Episodic memory  | Past interactions   | Persistent DB        |
| Semantic memory  | Factual knowledge   | Vector store / KB    |
| Procedural memory| How-to knowledge    | Files, KB            |

**State externalization principle**: Write state to path-addressable artifacts, not just transient context. State then survives context truncation, restarts, and sub-agent delegation.

### 3. Context Engineering

The harness manages what the model sees at each step. This is the full input pipeline: system prompts, retrieved docs, history, tool results, and environment state.

**Context reduction techniques (in order of preference):**
1. **Tool offloading**: Large outputs → filesystem; give agent a path reference
2. **Compaction (reversible)**: Strip redundant info that exists in environment
3. **Summarization (lossy)**: Replace old exchanges with LLM-generated summaries

**Tiered pressure model (BATS framework):**

| Context Used | Action                         |
| ------------ | ------------------------------ |
| 70%          | WARNING — begin monitoring     |
| 80%          | Observation masking            |
| 85%          | Fast pruning — drop low-relevance items |
| 90%          | Aggressive masking             |
| 99%          | Full LLM-based compaction      |

### 4. Planning and Decomposition

- **Feature list files**: JSON-structured task lists (models less likely to inappropriately modify JSON vs Markdown)
- **Incremental work**: One feature at a time — prevents agents from doing too much
- **Progress files**: State documents agents read at session start

### 5. Verification and Guardrails

- **Permission boundaries**: Which files, APIs, commands are accessible
- **Pre-execution validation**: Check tool params before running
- **Output verification**: Tests, linters, structural checks on generated artifacts
- **Safety filters**: Rate limiting, action blocking, audit logging
- **Loop detection**: Detect when agent repeats same action without progress

The verification loop is one of the **highest-leverage** harness components — moving completion rates from 83% to 96% without changing model or prompt has been documented.

### 6. Lifecycle and Orchestration

- **Initialization protocols**: Read prior state, run setup scripts, verify tooling
- **Hooks (deterministic control)**: Commands that execute at lifecycle events (pre-tool, post-tool, pre-session, post-session)
- **Back-pressure mechanisms**: Success stays silent; only failures produce verbose output
- **Handoff mechanisms**: Clean task transfer between sessions or agents

---

## Execution Loop Patterns
See also: [[HARNESS_EXECUTION_LOOPS]] for deep dive with code patterns and failure modes.

### ReAct (Reasoning and Acting)

Origin: Yao et al., 2023. The foundational agent loop.

```
Thought → Action → Observation → [repeat until done]
```

- Model writes reasoning in `Thought` step
- Selects and parameters a tool in `Action` step
- Receives result in `Observation` step
- Loop continues until task is complete

**Strengths**: Adapts plans on the fly, works when solution path is unclear upfront
**Weaknesses**: LLM call at every step (expensive), context grows with every T-A-O triple, can doom-loop without guards
**Use when**: Exploratory tasks, research, debugging

### Plan-and-Execute

Separates plan generation from execution. Strong planner generates multi-step plan upfront; lighter executor carries out each step.

```
[Planner: Generate full plan] → [Executor: Step 1] → [Executor: Step 2] → [Synthesize]
```

**Strengths**: Faster for multi-step workflows, executor can be cheaper model, LLMCompiler variant reports 3.6x speedup over ReAct
**Weaknesses**: Brittle if environment changes mid-execution, bad plans cascade
**Use when**: Multi-step processes with predictable workflows, batch processing

### ReWOO (Reasoning Without Observation)

Extension of Plan-and-Execute — planner generates complete plan with ALL tool calls defined upfront, inserting placeholders. Executor runs all tool calls in parallel.

**Advantage**: Maximum parallelism
**Tradeoff**: Planner must anticipate all needed calls before any observation is available

### Reflexion

After completing a task, agent reflects on its trajectory, generates feedback, persists this as episodic memory. On next attempt, uses reflection to do better.

**Key mechanism**: Verbal reinforcement — agent writes reflection in natural language, stores for later retrieval
**Use for**: Tasks with clear success/failure criteria where iterative improvement is possible (coding, math, QA)

### Tree of Thoughts (ToT)

Model explores multiple reasoning branches simultaneously, evaluating intermediate thoughts before committing to a path.

**Strengths**: Best for systematic exploration, combinatorial reasoning, creative generation
**Cost**: Significantly more expensive — many LLM calls per task

### LLM Compiler / Parallel DAG Execution

Streams a DAG of tasks with explicit dependency tracking. Tasks without dependencies execute in parallel.

**Performance**: 3.6x speedup over sequential ReAct (original paper benchmark)
**Use when**: Tasks with clear structure and many independent subtasks

---

## Agent Communication Patterns

### Single Agent
Simplest topology. One agent, fixed tool set. Good for atomic/bounded tasks and prototyping.
**Limitation**: Single context window bottleneck

### Orchestrator-Worker (Hierarchical)
Most common production pattern. Orchestrator decomposes tasks, routes to specialized workers, aggregates results.

```
[Orchestrator]
    ├── [Worker: Web Research]
    ├── [Worker: Code Generation]
    └── [Worker: Data Analysis]
```

Workers return outputs (not full traces) to orchestrator — prevents context saturation
**Use when**: Complex tasks requiring specialized skills, parallel independent subtasks

### Handoff Pattern
Agents pass control to each other. Current agent determines when its scope is exhausted, hands off with a summary (not full history).
Used by: OpenAI Swarm, CrewAI

### Router Pattern
Classification step directs input to specialized agents based on intent/type.

```
[Input] → [Router: classify] → [Specialist A] or [Specialist B] → [Synthesize]
```

### Swarm (Decentralized)
Agents coordinate through shared state without a central coordinator. Coordination is emergent.
**Weakness**: Difficult to debug, less predictable

### Pipeline
Strictly sequential — each agent's output becomes next agent's input.

```
[Stage 1] → [Stage 2] → [Stage 3] → [Output]
```

**Note**: Most production systems use composites of these patterns.

---

## Memory Systems
See also: [[HARNESS_MEMORY_SYSTEMS]] for deep dive with architecture patterns and failure modes.

See [[Memory Types in Agents]] for deep dive.

| Type       | Definition                              | Storage                        | Retrieval         |
| ---------- | --------------------------------------- | ------------------------------ | ----------------- |
| Working    | Active context window contents          | In-memory                      | Direct access     |
| Episodic   | Past events, interactions, trajectories | Persistent DB, vector store    | Similarity / recency |
| Semantic   | General factual/domain knowledge        | Vector stores, KGs, structured DB | RAG            |
| Procedural | How-to patterns, skills, workflows      | Files (CLAUDE.md, skills)      | On-demand loading |

**Architecture summary:**
```
[Agent Execution Loop]
    ├── Working Memory ──── Context Window (volatile)
    ├── Episodic Memory ─── Past interactions (persistent, retrievable)
    ├── Semantic Memory ─── Knowledge bases (persistent, RAG-retrieved)
    └── Procedural Memory ── Skills, AGENTS.md (persistent, demand-loaded)
```

---

## Tool Integration Patterns

### Tool Call Lifecycle
1. **Define**: Declare with structured schema (name, description, params, types)
2. **Select**: LLM chooses tool and provides structured arguments (JSON)
3. **Execute**: Harness invokes tool, handles errors and timeouts
4. **Integrate**: Result returned to model's context as observation

### Minimal Tool Surface Principle
Excessive tools degrade performance:
- Consume context window budget with descriptions
- Increase cognitive load (more choices = more selection errors)
- More surface area for hallucinated tool calls

**Pattern**: Start with atomic tools. Compose complex ops in harness layer. Add tools only when agents demonstrably fail without them.

### Code-as-Action Pattern
Agent generates executable code (Python/bash) that harness runs in sandbox instead of JSON tool calls.

**Advantages**:
- Enables control flow within a single "tool call" (loops, conditionals)
- LLM fluency with real code > synthetic JSON formats
- Up to 20% higher success rates vs traditional tool calling (benchmarks)

**Requirement**: Strict sandboxing is mandatory.

### Tool Error Handling
- **Retry with exponential backoff + jitter**: For transient failures
- **Max retry count**: Prevent infinite retry loops
- **Idempotency classification**: Safe to retry / requires idempotency key / unsafe
- **Fallback tools**: Alternative tools when primary is unavailable
- **Surface failures to model**: Let model adapt its plan

---

## Popular Frameworks

### LangGraph
**Core**: Graph-based state machine. Nodes = functions, edges = transitions, state is checkpointed after every step.

Key features: TypedDict state, conditional edges, built-in checkpointing (Sqlite/Postgres), interrupt/resume for HITL, LangSmith integration

**Strengths**: Most production battle-tested, fine-grained control, excellent for complex stateful workflows
**Weaknesses**: Steep learning curve, verbose boilerplate
**Best for**: Complex stateful workflows, production deployments requiring reliability

### CrewAI
**Core**: Role-based agent teams. Agents = roles + goals + backstories. Two layers: Crews (dynamic) + Flows (deterministic, event-driven).

**Strengths**: Most beginner-friendly, intuitive agent-team metaphor
**Best for**: Sequential multi-agent workflows, domain-expert teams, newcomers

### AutoGen (now Microsoft Agent Framework)
**Core**: Async conversation among specialized agents. Everything = agents exchanging messages.

In Oct 2025, Microsoft merged AutoGen with Semantic Kernel into Microsoft Agent Framework (GA Q1 2026).

**Strengths**: Great for brainstorming, research, iterative refinement
**Best for**: Conversational tasks, research automation, collaborative reasoning

### LlamaIndex Agents
**Core**: RAG-first agent architecture. 100+ data connectors, advanced indexing.

**Strengths**: Best-in-class for RAG and document-heavy tasks
**Best for**: Document intelligence, knowledge base Q&A, data analysis agents

### OpenAI Agents SDK
**Core**: Simple primitives — Agents, Handoffs, Guardrails, Sessions.

**Strengths**: Tightest integration with OpenAI models, simplest path to production
**Best for**: OpenAI-committed teams, simple to moderate agent workflows

### Claude (CLAUDE.md / Skills / Hooks)
**Core**: Harness configuration through structured files. Skills = portable instruction bundles loaded on demand.

Key features:
- **CLAUDE.md**: Repo-level config injected every session
- **Skills**: On-demand instruction bundles for domain-specific tasks
- **Hooks**: Pre/post-tool lifecycle event handlers
- Back-pressure built-in (verbose output only on failure)

**Best for**: Long-running coding tasks, repo-wide work

### Framework Selection

| Need                             | Framework                    |
| -------------------------------- | ---------------------------- |
| Complex stateful workflows       | LangGraph                    |
| Role-based agent teams           | CrewAI                       |
| Document/RAG-heavy agents        | LlamaIndex Agents            |
| Conversational multi-agent       | AutoGen / MS Agent Framework |
| OpenAI-first, simple agents      | OpenAI Agents SDK            |
| Enterprise Azure integration     | Semantic Kernel / MS Agent Framework |
| Long-running coding tasks        | Claude (CLAUDE.md + Skills)  |
| Learning/experimentation         | CrewAI or SmolAgents         |

---

## Evaluation and Testing

### Why It's Hard
- **Stochasticity**: Same task may succeed 70% of the time
- **Long trajectories**: Failures compound over many steps — model scoring 1% higher on benchmarks may "drift after 50 steps"
- **Partial credit**: Task may be 80% complete but not satisfy success criteria
- Traditional benchmarks rarely test beyond 50-100 tool calls; production = 100-500+ steps

### Evaluation Framework
```
[Task Definition] → [Agent Execution] → [Trace Capture] → [Scoring] → [Analysis]
```

### Testing Strategies
- **Unit testing**: Sanity tests with strict gates on every model/prompt change
- **Integration testing**: Multi-step scenarios crossing multiple tools/agents; include random tool failures
- **Trajectory testing**: Compare execution traces against golden trajectories
- **Adversarial testing**: Misleading tool results, malformed inputs, edge cases
- **Consistency testing**: Same task multiple times → measure outcome distribution (not just single-run success)

### Key Metrics

| Metric                  | Definition                                          |
| ----------------------- | --------------------------------------------------- |
| Task completion rate    | % of tasks completed successfully                   |
| Step efficiency         | Avg tool calls per completed task                   |
| Error recovery rate     | % of tool errors recovered from gracefully          |
| Trajectory consistency  | Variance in execution path across multiple runs     |
| Context utilization     | Avg % of context window used per task               |
| Latency p50/p95         | Time to task completion at percentile               |
| Cost per task           | Token cost averaged over task distribution          |
| Safety violation rate   | Rate of guardrail triggers or unauthorized actions  |

### LLM-as-Judge Pattern
Use a separate LLM to evaluate agent outputs when deterministic scoring is impossible.
- Use **different model** as judge (avoid self-serving bias)
- Validate judge quality against human labels
- Use structured output (scores + explanations) for reproducibility

### The Verification Loop Effect
A verification loop — running automated checks and reinjecting failures to model for retry — can move completion rates from **83% → 96%** without changing model or prompt. One of the highest-leverage harness interventions.

---

## Production Considerations
See also: [[HARNESS_PRODUCTION]] for deep dive with checklists, code examples, and failure patterns.

### Observability Stack
4 telemetry types:
1. **Traces**: Full execution traces — every thought, tool call, observation, decision
2. **Metrics**: Completion rate, latency, cost, error rate, context utilization
3. **Logs**: Structured events with correlation IDs linking to traces
4. **Trajectories**: Complete agent paths stored for replay, debugging, training data

Tools: LangSmith, LangFuse (OSS), Datadog, Arize Phoenix, W&B Weave

89% of orgs have implemented agent observability. Only 52% have formal evaluation pipelines.

### Reliability Engineering
- **Circuit breakers**: Stop hammering failing services
- **Retry budgets**: Total budget per agent run, not just per-tool limits
- **Exponential backoff + jitter**: Standard pattern for transient failures
- **Idempotency classification**: safe-to-retry / needs-idempotency-key / unsafe
- **Checkpoint and resume**: Long-running tasks checkpoint after every significant step
- **Max execution limits**: Cap tool calls, tokens, and wall-clock time per task

### The 50-Step Cliff
Model performance often degrades significantly after 50-100 tool calls in a single context window. This is a **harness engineering problem, not a model problem**.

Mitigations:
- Sub-agent delegation to fresh context windows before the cliff
- Aggressive compaction at defined utilization thresholds
- Ralph loops (reinject into fresh context windows) for very long tasks

### Security
- **Least privilege**: Agents get only the access they need for the current task
- **Sandboxing**: Code execution in isolated environments (Docker, VMs, cloud sandboxes)
- **MCP security**: Treat MCP servers like untrusted dependencies — tool descriptions inject into system prompts
- **Audit logging**: Append-only logs of all agent actions
- **HITL gates**: Irreversible actions require explicit human approval

### Human-in-the-Loop (HITL)

Interrupt-and-resume pattern:
1. Agent reaches high-stakes decision point
2. Harness serializes current state to persistent storage
3. Human receives notification with context and options
4. Human approves / rejects / redirects
5. Harness resumes agent from persisted state

**Progressive trust model**:
- Start with strict HITL on all consequential actions
- Track behavior over time
- Expand autonomy as trust is established
- Always maintain override capability

---

## Best Practices

### Core Design Principles

1. **Minimal necessary intervention**: Let model self-correct. Intervene only for irreversible actions, security violations, or demonstrable inability to recover.

2. **Progressive disclosure**: Start restrictive — limited tools, limited permissions, limited context. Expand as tasks require.

3. **Fail-fast with recovery**: Detect failures quickly. Structured recovery paths. Never let agent silently fail.

4. **Lightweight and declarative harness**: "Every new model release has a different optimal way to structure agents." Build modular harnesses that absorb model improvements without complete rewrites.

5. **Start simple**: Add configuration only when agents demonstrably fail specific tasks.

6. **Separation of concerns**:
   - Model → reasoning
   - Harness → execution, state, reliability
   - Domain logic → tools and skills, NOT embedded in model prompts

### The Engineering Mindset (Mitchell Hashimoto)
> "Anytime you find an agent makes a mistake, you take the time to engineer a solution such that the agent never makes that mistake again."

Every failure = a harness engineering opportunity, not just a prompt engineering problem.

### Context Engineering Principles
- Machine-readable artifacts (JSON > Markdown) for state files — models less likely to inappropriately modify JSON
- Provide agents explicit knowledge about their environment upfront, not reactively
- Structure retrieved context as architectural constraints, API contracts, design decisions — not raw code dumps

---

## Key Papers and Resources

### Papers
- **ReAct** (Yao et al., 2023) — foundational T-A-O loop: `arxiv.org/abs/2210.03629`
- **Reflexion** (Shinn et al., 2023) — verbal reinforcement learning: `arxiv.org/abs/2303.11366`
- **Tree of Thoughts** (Yao et al., 2023) — systematic reasoning exploration: `arxiv.org/abs/2305.10601`
- **LLMCompiler** (Kim et al., 2023) — parallel DAG execution, 3.6x speedup: `arxiv.org/abs/2312.04511`
- **ReWOO** (Xu et al., 2023) — reasoning without observation: `arxiv.org/abs/2305.18323`

### Practitioner Writings
- Philipp Schmid (HuggingFace): "The Agent Harness" — introduces the OS analogy
- LangChain blog: "How We Architect Production Agents" — details harness rewrites
- Mitchell Hashimoto: Software engineering approach to agent reliability

### Framework Docs
- LangGraph: `langchain-ai.github.io/langgraph`
- CrewAI: `docs.crewai.com`
- AutoGen: `microsoft.github.io/autogen`
- LlamaIndex: `docs.llamaindex.ai/agents`
- OpenAI Agents SDK: `platform.openai.com/docs/agents`
- Anthropic Claude Code: `docs.anthropic.com/claude-code`

### Related Notes
- [[Multi agents]] — agent communication patterns overview
- [[INTERRUPT (HITL) Workflow IN lang graph]] — LangGraph interrupt/resume implementation
- [[Supervisor pattern]] — orchestrator-worker deep dive
- [[MCP]] — Model Context Protocol for tool extension
