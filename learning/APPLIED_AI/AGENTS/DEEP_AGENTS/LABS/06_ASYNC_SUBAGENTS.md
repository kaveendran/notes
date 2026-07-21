# Lab 06 — Async Subagents: Background Tasks

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[05_SUBAGENTS_SYNC]] | Next: [[07_MEMORY]]

---

## What You'll Build

A supervisor agent that starts a deep background research task when a user asks for it, allows the user to ask follow-up questions while it runs, and delivers results when ready — without blocking.

---

## Why This Matters

Sync subagents (Lab 05) block the main agent until complete. That's fine for 5-second tasks, but for tasks that take 2-5 minutes (deep research, data processing, report generation), blocking the user is a bad experience.

**Async subagents solve this**:
- User asks for a deep analysis → agent starts the task, returns immediately with a task ID
- User can ask other questions, check status, or update the running task
- When done, user retrieves results

This is the difference between a chatbot and a real async work management system.

---

## Sync vs Async: When to Use Which

| Sync Subagent | Async Subagent |
|---------------|----------------|
| Task takes < 30 seconds | Task takes > 30 seconds |
| User needs to wait for result before continuing | User can continue conversation while task runs |
| Task is part of a sequential pipeline | Task runs independently |
| Simple delegation | Complex, multi-step background work |

---

## How It Works (Architecture)

```
User: "Research Stripe deeply — competitors, tech stack, financials"
  ↓
Main Agent: start_async_task("deep-researcher", "Research Stripe...")
  → returns immediately with task_id = "task-abc123"
  
Main Agent: "I've started a deep research task for Stripe (task-abc123).
             This will take 3-5 minutes. What else would you like to discuss?"

User: "Actually also research Square"
  ↓
Main Agent: start_async_task("deep-researcher", "Research Square...")
  → returns immediately with task_id = "task-def456"

User: "How's the Stripe research going?"
  ↓
Main Agent: check_async_task("task-abc123")
  → returns: {status: "running", progress: "Found business model, researching competitors..."}

User: "Focus more on the B2B angle for Stripe"
  ↓
Main Agent: update_async_task("task-abc123", "Focus on B2B angle and enterprise customers")
  → task receives new instructions mid-execution

[5 minutes later]
Main Agent: check_async_task("task-abc123")
  → returns: {status: "completed", result: "Full Stripe research..."}
```

---

## Setup Requirements

Async subagents require a Protocol server (LangSmith or self-hosted LangGraph Platform). They communicate via HTTP or ASGI.

```bash
pip install deepagents langgraph-sdk
```

---

## Configuration

```python
from deepagents import create_deep_agent
from deepagents.subagents import AsyncSubAgent

# Define async subagent pointing to a deployed agent
deep_researcher = AsyncSubAgent(
    name="deep-researcher",
    description="""Performs deep, multi-step research on a company or topic.
    Use me for tasks that require 30+ minutes of research.
    I run in the background — you can check my status with check_async_task.
    I research business models, competitors, financials, and recent news.""",
    graph_id="deep-researcher",      # matches deployed agent name
    # url="http://localhost:8000"    # for self-hosted; omit if co-deployed
)

# Supervisor agent
supervisor = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    subagents=[deep_researcher],
    system_prompt="""You are a research manager.
    
    For deep research tasks (multiple companies, comprehensive analysis):
    - Use start_async_task to kick off background research
    - Give the user the task ID so they can reference it later
    - Continue the conversation normally
    - Use check_async_task when user asks for status
    - Use update_async_task if user wants to change direction
    
    For quick lookups or simple questions:
    - Answer directly without starting async tasks""",
)
```

---

## The 5 Async Task Tools (Auto-Injected by Middleware)

When you add an `AsyncSubAgent`, the harness automatically gives the main agent these tools:

```python
start_async_task(
    agent_name="deep-researcher",
    task_description="Research Stripe including B2B segment analysis",
)
# → returns: task_id = "task-abc123"

check_async_task(task_id="task-abc123")
# → returns: {
#     "status": "running",  # or "completed", "failed", "cancelled"
#     "progress": "Currently researching competitors...",
#     "result": None,        # populated when completed
# }

update_async_task(
    task_id="task-abc123",
    update="Please focus specifically on enterprise segment, not SMB"
)
# → task receives updated instructions mid-execution

cancel_async_task(task_id="task-abc123")
# → stops the task

list_async_tasks()
# → returns all active and recent tasks with their statuses
```

---

## Deployment Topologies

### Option 1: Single Deployment (Co-Located)
Both supervisor and deep-researcher in one deployment. Uses ASGI transport (zero network latency).

```python
# deepagents.toml for single deployment
[agent]
name = "supervisor"

[async_subagents.deep-researcher]
graph_id = "deep-researcher"
# no url = ASGI transport (same process)
```

### Option 2: Split Deployment (Separate Services)
Supervisor and workers on independent servers. Scales independently.

```python
deep_researcher = AsyncSubAgent(
    name="deep-researcher",
    graph_id="deep-researcher",
    url="https://deep-researcher.mycompany.com",  # HTTP transport
)
```

### Option 3: Hybrid
Some workers co-located, some remote.

---

## Task State Lives in `async_tasks` Channel

Unlike sync subagents, async task state is tracked in a dedicated state channel — NOT in message history. This is important because:

1. Tasks survive context compaction (when message history is summarized, task IDs are preserved)
2. You can have many long-running tasks without polluting the conversation
3. Task metadata (status, progress) is queryable independently of conversation flow

---

## Pattern: Parallel Background Research

This is the key use case for async subagents — running multiple deep research tasks in parallel:

```python
# User: "Research these 5 companies for our investment committee"
# Supervisor starts 5 background tasks simultaneously

# Each async subagent runs in parallel on the Protocol server
# Main agent's context stays clean
# User can check status of any/all tasks

# When all complete:
# list_async_tasks() → all 5 show "completed"
# Supervisor synthesizes all 5 results into final report
```

---

## Exercise

Build a research supervisor:

1. Define a `deep-researcher` AsyncSubAgent (can point to a mock/local server for exercise)
2. Test the conversation flow: start task → ask follow-up question → check status → update direction
3. Simulate two parallel tasks running simultaneously
4. Show that `list_async_tasks()` correctly tracks both

**If you don't have a Protocol server**: mock the async tools using LangGraph's built-in checkpointing and a background thread for the exercise.

---

## Key Differences from Sync Subagents

| | Sync | Async |
|---|---|---|
| Returns | Final result | Task ID immediately |
| User flow | Waits | Continues conversation |
| Mid-task control | Impossible | Via `update_async_task` |
| State storage | Message history | `async_tasks` channel |
| Infrastructure | None needed | Protocol server required |
| Use case | Quick tasks | Long-running background work |

---

## Next

→ [[07_MEMORY]] — Persistent memory across conversations: AGENTS.md files, StoreBackend scoping, background consolidation
