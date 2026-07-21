# Agent Memory Systems

Parent: [[AGENT HARNESS]]

---

## Overview

Cognitive science provides the taxonomy. LLM agents implement it architecturally.

```
[Agent Execution Loop]
        |
        ├── Working Memory ──── Context Window (volatile, ephemeral)
        |
        ├── Episodic Memory ─── Past interactions, trajectories (persistent, retrievable)
        |
        ├── Semantic Memory ─── Knowledge bases, documentation (persistent, RAG-retrieved)
        |
        └── Procedural Memory ── Skills, AGENTS.md, workflows (persistent, demand-loaded)
```

---

## Working Memory (In-Context)

**What**: Active contents of the current context window.

**Properties:**
- Volatile — doesn't persist beyond current session by default
- Limited by context window size (16K to 1M+ tokens depending on model)
- Directly accessible by model without retrieval

**Harness management:**
- Context compaction and summarization when approaching limits
- Tool offloading for large results
- Progressive disclosure to control what enters the context

**Think of it as:** RAM — fast, directly usable, but finite and ephemeral.

---

## Episodic Memory

**What**: Records of specific past events, interactions, and experiences.

**Examples:**
- Conversation histories
- Agent execution traces
- Prior attempts at a task and their outcomes
- Reflexion-style verbal reflections

**Storage:** Persistent databases, vector stores with temporal metadata

**Retrieval:** Similarity search, recency-based retrieval, structured querying

**Consolidation pattern:** Recent research shows episodic memories can be consolidated into semantic memories over time — similar to human sleep consolidation.
- Periodic compression of episodic records → general facts
- Reduces storage costs and retrieval latency over time

**Harness engineering:**
```
On task start:
  → Query episodic store for relevant past attempts
  → Inject top-K results into context

On task end:
  → Store trajectory + outcome to episodic store
  → Tag with task type, success/failure, key entities
  → Trigger consolidation job if episodic store exceeds threshold
```

---

## Semantic Memory

**What**: General factual knowledge about the world, domain, or task.

**Examples:**
- Documentation and knowledge bases
- API specifications
- Domain knowledge (medical, legal, financial)
- Learned facts from past task execution

**Storage:** Vector stores (similarity retrieval), knowledge graphs, structured databases

**Retrieval:** RAG — query the vector store at relevant points in the agent loop and inject retrieved context

**RAG integration pattern:**
```
At each reasoning step:
  query = extract_key_concepts(current_thought)
  chunks = vector_store.search(query, top_k=5)
  inject_into_context(chunks)
```

**Think of it as:** Long-term memory / textbook knowledge — not tied to specific events.

---

## Procedural Memory

**What**: Knowledge about HOW to accomplish tasks — patterns, strategies, reusable workflows.

**Examples:**
- AGENTS.md / CLAUDE.md files with task-specific instructions
- Skills (portable bundles of instructions and tool configurations)
- Standard operating procedures for recurring task types
- Learned strategies from Reflexion-style feedback

**Storage:** Files (for skill bundles), structured knowledge bases

**Loading pattern (Progressive Disclosure):**
```
On task detection:
  skill_match = classify_task(task_description)
  if skill_match:
      load_skill(skill_match)  # injects instructions into context
  else:
      use_default_instructions
```

Skills implement progressive disclosure — loaded on-demand when a task matching the skill's domain is detected. Preserves context budget for other information.

**AGENTS.md / CLAUDE.md:**
- Repo/project-level procedural knowledge
- Injected automatically at session start
- Covers: code conventions, forbidden patterns, testing requirements, environment setup
- Think of it as: the onboarding doc that makes the agent productive from session 1

---

## Memory Architecture Patterns

### Pattern 1: Simple (single-agent)
```
Task start → retrieve episodic + semantic memories → execute with working memory → store episode
```

### Pattern 2: Progressive Complexity
```
Phase 1 (working memory only):
  Small tasks, fits in context window

Phase 2 (+ episodic):
  Add past trajectory retrieval when task type repeats

Phase 3 (+ semantic):
  Add RAG when domain knowledge is needed

Phase 4 (+ procedural):
  Add skills/AGENTS.md when specialization needed
```

### Pattern 3: Multi-Agent Memory Sharing
```
Orchestrator: reads/writes to shared semantic memory (knowledge base)
Workers: read from shared semantic, write to own episodic store
Consolidation job: merges worker episodic → shared semantic
```

---

## Memory Failure Modes and Fixes

| Failure | Symptom | Fix |
|---|---|---|
| Stale episodic memory | Agent follows outdated strategies | Add TTL to episodic records; decay relevance score by age |
| Semantic memory drift | Contradictory facts retrieved | Implement conflict detection; prefer recent over old |
| Context saturation from memory | No room left for task content | Limit retrieval to top-3; compress retrieved chunks |
| No memory retrieval | Agent repeats solved problems | Add task-type tagging; improve retrieval query construction |
| Memory poisoning | Bad outcomes stored; agent learns wrong strategy | Add outcome quality gate before storing episodic records |

---

## Key Concepts

**Compaction-stability**: State survives context truncation if written to external artifacts.

**Memory consolidation**: Episodic → Semantic compression over time (like human sleep).

**Progressive disclosure**: Load memory into context only when relevant, not all at once.

**Back-pressure**: Memory retrieval should be silent when not needed; verbose only on failures.
