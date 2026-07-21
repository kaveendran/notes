# Lab 03 — Backends: Where Agent Data Lives

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[02_MODELS_TOOLS_PROMPTS]] | Next: [[04_CONTEXT_ENGINEERING]]

---

## What You'll Build

A market intelligence agent with a real storage architecture:
- Scratch work lives in ephemeral memory (per-thread)
- Research findings persist across conversations
- Company memory routes to a dedicated persistent namespace

---

## Why This Matters

In Lab 01 your agent's virtual filesystem vanished when the process ended. That's the default `StateBackend` — thread-specific RAM.

Real systems need:
- **Scratch space** for intermediate work (cheap, throwaway)
- **Persistent storage** for research that shouldn't be repeated
- **Shared memory** for facts that multiple users or threads should see
- **Different rules** for different paths (memories vs workspace)

The Backend system is how you architect this. **Choosing the wrong backend is the most common mistake in Deep Agents.**

---

## The Backend Mental Model

```
Agent's Virtual Filesystem
        ↓
    Backend (pluggable)
        ↓
Actual Storage
  ├── StateBackend     → LangGraph graph state (RAM, per-thread)
  ├── FilesystemBackend → Local disk (real OS paths)
  ├── LocalShellBackend → Local disk + shell execution
  ├── StoreBackend     → LangGraph store (persistent DB)
  ├── Sandbox          → Isolated container (Modal/Daytona/Runloop)
  └── CompositeBackend → Route paths to different backends
```

All backends expose the same agent tools (`ls`, `read_file`, `write_file`, `edit_file`, `glob`, `grep`). The agent doesn't know which backend it's using — it just writes to paths.

---

## Backend 1: StateBackend (Default)

**When to use**: Scratch work, intermediate outputs within one conversation.

**What it is**: Files live in the LangGraph graph state — a Python dict that travels with the agent's execution. When the thread ends, files disappear.

```python
from deepagents import create_deep_agent
# StateBackend is the default — no import needed

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[web_search],
    # backend= not specified → defaults to StateBackend
)

# Files created by agent during invoke() live here:
result = agent.invoke({"messages": [...]})
print(result.get("files"))  # {'research/stripe.md': '...'}
# Next invoke() with different thread_id → files gone
```

**Tradeoff**: Zero setup, zero cost. But data doesn't survive past the thread.

---

## Backend 2: FilesystemBackend

**When to use**: You want the agent to read/write real files on your machine. CI pipelines, local dev, agents that generate code files.

```python
from deepagents import create_deep_agent
from deepagents.backends import FilesystemBackend

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[web_search],
    backend=FilesystemBackend(root_dir="/Users/me/research_workspace/"),
)

# Agent's write_file("/companies/stripe.md", content)
# → actually writes to /Users/me/research_workspace/companies/stripe.md
```

**Security warnings**:
- Agent can read ANY file under `root_dir` including `.env` files, secrets, configs
- Recommended: enable HITL for write operations, use `virtual_mode=True` to sandbox

```python
# Safer: virtual_mode prevents actual OS writes
backend=FilesystemBackend(
    root_dir="/Users/me/research_workspace/",
    virtual_mode=True,  # reads are real, writes go to state
)
```

---

## Backend 3: LocalShellBackend

**When to use**: Development only. Gives agent shell execution PLUS filesystem.

```python
from deepagents.backends import LocalShellBackend

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    backend=LocalShellBackend(root_dir="/workspace/"),
)

# Agent now has an execute() tool:
# execute("pip install pandas && python analyze.py")
```

**Warning**: This grants unrestricted shell access with your user permissions. Commands can delete files, make network requests, consume unlimited resources. **Never use in production. Development only.**

---

## Backend 4: StoreBackend

**When to use**: Cross-thread persistence. Research that should survive across conversations. User-scoped or agent-scoped long-term memory.

```python
from deepagents import create_deep_agent
from deepagents.backends import StoreBackend
from langgraph.store.memory import InMemoryStore

# For production: use PostgresStore or RedisStore
store = InMemoryStore()

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[web_search],
    backend=StoreBackend(
        store=store,
        namespace=("research",),  # all threads share this namespace
    ),
)

# Thread 1: agent writes /companies/stripe.md
result1 = agent.invoke(
    {"messages": [{"role": "user", "content": "Research Stripe"}]},
    config={"configurable": {"thread_id": "thread-1"}}
)

# Thread 2: agent can read /companies/stripe.md from thread 1
result2 = agent.invoke(
    {"messages": [{"role": "user", "content": "What do you know about Stripe?"}]},
    config={"configurable": {"thread_id": "thread-2"}}  # different thread!
)
# → Agent finds and reads the file from thread 1
```

### Namespace Factories (Data Isolation Pattern)

Real use case: isolate each user's data.

```python
from deepagents.backends import StoreBackend

def user_namespace(runtime):
    """Each user gets their own storage namespace."""
    user_id = runtime.server_info.user.identity
    return (user_id,)

backend = StoreBackend(
    store=store,
    namespace=user_namespace,  # factory called at runtime
)

# User A's research stays in namespace ("user-a",)
# User B's research stays in namespace ("user-b",)
# They cannot see each other's files
```

**Namespace factory patterns:**

```python
# Per-user isolation
namespace=lambda rt: (rt.server_info.user.identity,)

# Per-assistant (shared across all users of this agent)
namespace=lambda rt: (rt.server_info.assistant_id,)

# Per-thread (same as StateBackend but persisted)
namespace=lambda rt: (rt.execution_info.thread_id,)
```

---

## Backend 5: CompositeBackend (The Production Pattern)

**When to use**: Different paths need different storage. This is the most useful backend for production.

**Real use case**: Research notes should persist, scratch work should not, memories should be user-scoped.

```python
from deepagents.backends import CompositeBackend, StoreBackend, StateBackend
from langgraph.store.memory import InMemoryStore

store = InMemoryStore()

backend = CompositeBackend(
    routes={
        # Permanent research — survives across sessions
        "/research/**": StoreBackend(
            store=store,
            namespace=("research",)
        ),
        # User-scoped memories — private per user
        "/memories/**": StoreBackend(
            store=store,
            namespace=lambda rt: (rt.server_info.user.identity, "memories")
        ),
        # Scratch work — ephemeral, per-thread
        "/**": StateBackend(),   # catch-all default
    }
)

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[web_search],
    backend=backend,
)
```

**How it works**: First-match routing. Most specific paths come first. The `/**` catch-all always goes last.

```
Agent writes:  /research/stripe.md  → StoreBackend (persisted)
Agent writes:  /memories/user-prefs → StoreBackend (user-scoped)
Agent writes:  /tmp/scratch.txt     → StateBackend (ephemeral)
```

---

## Multimodal File Support

`read_file` supports images — the model sees them as image content:

```python
# Agent can read images directly
# read_file("/charts/revenue.png") → model sees the image

# Supported: .png, .jpg, .jpeg, .gif, .webp
```

This is used in the Data Analysis agent (Lab 14) — agent generates charts, reads them back, includes them in reports.

---

## Backend Comparison Summary

| Backend | Persists? | Across Threads? | Shell? | Use Case |
|---------|-----------|-----------------|--------|----------|
| StateBackend | No | No | No | Default scratch space |
| FilesystemBackend | Yes (disk) | Yes (same FS) | No | Local dev, CI pipelines |
| LocalShellBackend | Yes (disk) | Yes (same FS) | Yes | Dev tools only |
| StoreBackend | Yes (DB) | Yes (via namespace) | No | Production memory |
| Sandbox | Yes (container) | Configurable | Yes | Production code execution |
| CompositeBackend | Depends | Depends | Depends | Production routing |

---

## Exercise

Build a market intelligence agent with this storage architecture:

1. `/research/**` → StoreBackend (persistent, shared research)
2. `/companies/{name}/private/**` → StoreBackend with user namespace
3. `/**` → StateBackend (scratch)

Then:
1. Run the agent twice with different thread IDs — verify `/research/` files persist
2. Run with two different user IDs — verify `/companies/.../private/` is isolated

**You know you got it right when**: Thread 2 can access files written by Thread 1 only under `/research/`, not under `/companies/.../private/`.

---

## Next

→ [[04_CONTEXT_ENGINEERING]] — How the harness controls what the agent sees, and how to prevent context window overflow on long tasks
