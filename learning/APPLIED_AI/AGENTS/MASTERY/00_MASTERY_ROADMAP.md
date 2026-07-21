# Agent Mastery Curriculum — Master Roadmap

> **Mission**: Move from practitioner to architect. You already understand agent harnesses, LangGraph, and the Deep Agents SDK. This curriculum builds the intellectual layer above that — every breakthrough in agent reasoning, every production pattern, every evaluation technique, and three complex capstone systems that force synthesis.

---

## Where You Are Now

You have completed:
- [[DEEP_AGENTS/LABS/00_CURRICULUM_INDEX|18-Lab Deep Agents SDK curriculum]] — first agent through production deployment
- [[DEEP_AGENTS/CAPABILITIES/AGENT HARNESS|Agent harness internals]] — ReAct loop, memory types, execution patterns
- [[DEEP_AGENTS/AGENTPLANE_REFERENCE_ARCHITECTURE|AgentPlane architecture]] — your own reference design for agent fleet control
- Docker, Graph DB, Math problem generation research

**Your gap is not practice — it is the conceptual stack beneath the practice.** You have used tools. You need to understand why those tools work, when they break, and how to build better ones.

---

## What Mastery Looks Like

A master of agentic AI can do all of the following without looking anything up:

1. **Explain any agent failure** — given a broken agent, diagnose whether it is a reasoning problem, a memory problem, a tool problem, or an orchestration problem
2. **Design any agent architecture** — given a business problem, sketch the agent topology, protocol choices, memory design, and evaluation strategy in under 10 minutes
3. **Evaluate agent quality** — build an eval suite that catches regressions before they reach production
4. **Optimize agent cost** — reduce token spend by 60%+ through caching, parallelization, and right-sizing
5. **Deploy with confidence** — observability, reliability patterns, HITL, and rollback built in from day one
6. **Follow the research frontier** — read a new agent paper and immediately understand what it improves over prior work and whether it matters for your systems

---

## The 5 Pillars

```
┌─────────────────────────────────────────────────────────────────┐
│                     AGENT MASTERY                               │
├──────────────┬──────────────┬──────────────┬──────────────┬─────┤
│  REASONING   │   SYSTEMS    │  EXECUTION   │  QUALITY     │PROD │
│              │              │              │              │     │
│ How agents   │ How agents   │ Tools, mem,  │ Evals, bench │ Ops │
│ think        │ coordinate   │ protocols    │ LLM-as-judge │     │
└──────────────┴──────────────┴──────────────┴──────────────┴─────┘
```

Most developers have only the middle two. Mastery requires all five.

---

## Curriculum Map

### Phase 0 — Synthesis (you are here)
*Review what you've built. Identify gaps. Set up your development environment.*

### [[PHASE_1_REASONING/01_COT_REACT_FOUNDATIONS|Phase 1 — Reasoning Architecture]] `~2 weeks`
Every agent runs a reasoning loop. This phase covers every breakthrough in how that loop works.
- Chain-of-Thought + Zero-shot CoT
- ReAct: the standard loop
- Reflexion: verbal reinforcement learning
- Tree of Thoughts: deliberate exploration
- LATS: Monte Carlo tree search for agents
- **Lab**: Build a reasoning engine that uses all five strategies

### [[PHASE_2_PROTOCOLS/01_MCP_MASTERY|Phase 2 — Protocol Mastery]] `~1.5 weeks`
Agents communicate through protocols. Master all three major ones.
- MCP (Model Context Protocol) — deep implementation
- A2A (Agent-to-Agent) — inter-agent communication
- ACP (Agent Communication Protocol) — IBM's take
- **Lab**: Build a protocol gateway that unifies all three

### [[PHASE_3_ORCHESTRATION/01_HIERARCHICAL_PATTERNS|Phase 3 — Orchestration Patterns]] `~2 weeks`
Beyond supervisor/worker. Every topology pattern, when to use each.
- Hierarchical multi-agent trees
- Mixture of Agents (MoA)
- Debate and adversarial patterns
- Dynamic routing and emergent coordination
- **Lab**: Build a 12-agent fleet with dynamic routing

### [[PHASE_4_MEMORY/01_MEMORY_SYSTEMS_DEEP|Phase 4 — Memory Architecture]] `~1.5 weeks`
Memory is where most agents fail in production. Master it completely.
- Cognitive architecture: episodic, semantic, procedural, working
- MemGPT: virtual context management
- Memory consolidation and forgetting
- Production memory stores: Qdrant, Zep, Mem0
- **Lab**: Build a personal AI memory system

### [[PHASE_5_TOOLS/01_TOOL_DESIGN_PATTERNS|Phase 5 — Tool Engineering]] `~1.5 weeks`
Tools are the hands of agents. Most developers use pre-built tools. Masters build reliable ones.
- Tool schema design
- Error recovery and retry logic
- Tool composition and chaining
- Self-extending tool ecosystems
- **Lab**: Build a 20-tool production ecosystem

### [[PHASE_6_EVALUATION/01_AGENT_EVALS|Phase 6 — Agent Evaluation]] `~1 week`
The most neglected skill. If you can't measure your agent, you can't improve it.
- Trajectory evaluation
- LLM-as-judge architecture
- AgentBench, SWE-bench, GAIA
- Building domain-specific evals
- **Lab**: Build an eval framework that catches regressions

### [[PHASE_7_PRODUCTION/01_OBSERVABILITY|Phase 7 — Production Systems]] `~1.5 weeks`
The gap between demos and production. Every pattern that matters at scale.
- Observability: traces, spans, costs
- Reliability: retry, circuit breaker, fallback
- Cost optimization: caching, batching, right-sizing
- Security: prompt injection, jailbreak defense
- **Lab**: Deploy a production agent with full observability

### [[PHASE_8_FRAMEWORKS/01_LANGGRAPH_DEEP|Phase 8 — Framework Mastery]] `~2 weeks`
Know every major framework deeply enough to choose and migrate between them.
- LangGraph: state machines, persistence, subgraphs
- CrewAI: role-based agent teams
- AutoGen: conversational multi-agent
- Semantic Kernel: Microsoft's approach
- **Lab**: Build the same system in 3 frameworks, compare

### [[PHASE_9_FRONTIER/01_SELF_IMPROVING_AGENTS|Phase 9 — Frontier Concepts]] `~2 weeks`
The cutting edge. Where the field is going.
- Self-improving agents (agents that optimize themselves)
- Computer use and browser agents
- Multimodal agents (vision + code + tools)
- Long-horizon task execution
- **Lab**: Build an agent that improves its own prompts

### [[CAPSTONES/CAP_01_AUTONOMOUS_RESEARCH_PLATFORM|Capstone 1 — Autonomous Research Platform]] `~2 weeks`
Multi-agent research system with memory, web search, paper reading, synthesis, and self-evaluation.

### [[CAPSTONES/CAP_02_ENTERPRISE_AGENT_MESH|Capstone 2 — Enterprise Agent Mesh]] `~2 weeks`
Production-grade fleet: input router, specialist agents, HITL, observability, Docker deployment.

### [[CAPSTONES/CAP_03_SELF_HEALING_CODEBASE_AGENT|Capstone 3 — Self-Healing Codebase Agent]] `~3 weeks`
Agent that monitors a repo, reads bug reports, writes fixes, creates PRs, and merges them.

---

## Timeline

| Phase | Topic | Weeks | Cumulative |
|-------|-------|-------|-----------|
| 1 | Reasoning Architecture | 2 | 2 |
| 2 | Protocol Mastery | 1.5 | 3.5 |
| 3 | Orchestration Patterns | 2 | 5.5 |
| 4 | Memory Architecture | 1.5 | 7 |
| 5 | Tool Engineering | 1.5 | 8.5 |
| 6 | Agent Evaluation | 1 | 9.5 |
| 7 | Production Systems | 1.5 | 11 |
| 8 | Framework Mastery | 2 | 13 |
| 9 | Frontier Concepts | 2 | 15 |
| Cap 1 | Research Platform | 2 | 17 |
| Cap 2 | Enterprise Mesh | 2 | 19 |
| Cap 3 | Self-Healing Agent | 3 | 22 |

**22 weeks = 5.5 months at ~10 hours/week. You will be an expert.**

---

## Recommended Dev Environment

```bash
# Core
python 3.11+
uv (fast Python package manager)

# Agent frameworks
pip install langgraph langchain-core anthropic openai

# Memory
pip install qdrant-client mem0ai zep-cloud

# Evaluation  
pip install langsmith pytest deepeval

# Observability
pip install langsmith arize-phoenix opentelemetry-sdk

# Tools
pip install playwright beautifulsoup4 httpx pypdf2

# Dev
pip install jupyter rich typer
```

---

## How to Use This Curriculum

1. Read the concept file first (understand the why)
2. Work through the lab (build it yourself)
3. Break it intentionally (edge cases reveal understanding)
4. Connect it back to your AgentPlane architecture (how does this fit?)

Every concept maps to a real decision you'll make when building the capstones.

---

## Success Metrics

After completing this curriculum you will be able to:
- [ ] Explain the difference between ReAct, ToT, and LATS without notes
- [ ] Build a working MCP server and A2A agent from scratch
- [ ] Architect a 10-agent system with proper memory and routing
- [ ] Write an eval suite that detects agent quality regression
- [ ] Deploy a production agent with traces, cost tracking, and alerts
- [ ] Build one of the three capstone systems end-to-end

---

*Next: [[PHASE_1_REASONING/01_COT_REACT_FOUNDATIONS]]*
