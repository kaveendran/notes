# Lab 12 — Streaming: Real-Time Agent Visibility

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[11_SANDBOXES]] | Next: [[13_DEEP_RESEARCH_AGENT]]

---

## What You'll Build

A streaming UI for the market intelligence agent that shows:
- Which subagent is currently running
- Token-by-token output from each agent
- Tool calls as they happen
- Custom progress signals from inside tools

---

## Why This Matters

Without streaming, you stare at a blank screen for 2 minutes while a complex agent runs. With streaming, users see progress at every step — which subagent is researching what, tokens arriving in real time, tool calls as they execute.

This is the difference between a product and a prototype.

---

## The 4 Stream Modes

```python
# Choose one, two, or all three modes simultaneously

agent.stream(
    {"messages": [...]},
    stream_mode="updates",          # Step-level: what changed after each step
    # stream_mode="messages",       # Token-level: individual LLM tokens
    # stream_mode=["updates", "messages", "custom"],  # All at once
    subgraphs=True,                 # REQUIRED to see subagent events
    version="v2",                   # Use v2 format (cleaner)
)
```

### Mode 1: updates — Step-Level Progress

```python
for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "Research Stripe and Adyen"}]},
    stream_mode="updates",
    subgraphs=True,
    version="v2",
):
    event_type = chunk["type"]    # "updates"
    namespace = chunk["ns"]       # () = main, ("tools:abc",) = subagent
    data = chunk["data"]          # what changed in state
    
    agent_name = "main" if not namespace else f"subagent({namespace[-1][:8]})"
    print(f"[{agent_name}] step completed")
```

### Mode 2: messages — Token Streaming

```python
for chunk in agent.stream(
    {"messages": [...]},
    stream_mode="messages",
    subgraphs=True,
    version="v2",
):
    data = chunk["data"]
    namespace = chunk["ns"]
    
    # LLM tokens streaming in
    if hasattr(data, 'content') and isinstance(data.content, str):
        agent_label = "MAIN" if not namespace else "SUB"
        print(f"[{agent_label}] {data.content}", end="", flush=True)
```

### Mode 3: custom — Signals from Inside Tools

```python
from langgraph.config import get_stream_writer

def analyze_financials(company: str) -> str:
    """Analyze financial metrics for a company."""
    write = get_stream_writer()  # get writer inside tool
    
    write({"status": "gathering", "company": company, "step": "revenue"})
    revenue = fetch_revenue(company)
    
    write({"status": "calculating", "company": company, "step": "margins"})
    margins = calculate_margins(revenue)
    
    write({"status": "complete", "company": company})
    return format_analysis(revenue, margins)

# Receiving custom events:
for chunk in agent.stream({"messages": [...]}, stream_mode="custom", subgraphs=True, version="v2"):
    if chunk["type"] == "custom":
        progress = chunk["data"]
        print(f"Analysis progress: {progress['step']} for {progress['company']}")
```

---

## The Namespace System

Every streaming event tells you which agent produced it:

```
()                                    → Main agent
("tools:abc123",)                     → Subagent spawned by main agent
("tools:abc123", "model_request:xyz") → Model call inside that subagent
```

Use this for attribution and routing:

```python
for chunk in agent.stream({"messages": [...]}, stream_mode="updates", subgraphs=True, version="v2"):
    ns = chunk["ns"]
    
    if not ns:
        source = "COORDINATOR"
    elif len(ns) == 1:
        # Top-level subagent — get short ID
        source = f"WORKER-{ns[0].split(':')[-1][:6]}"
    else:
        source = f"  ↳ {ns[-1].split(':')[0]}"  # nested node
    
    print(f"[{source}]", chunk["data"])
```

---

## Combined Mode: Everything at Once

```python
active_subagents = set()
current_tokens = {}

for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "Research top 3 payment companies"}]},
    stream_mode=["updates", "messages", "custom"],
    subgraphs=True,
    version="v2",
):
    event_type = chunk["type"]
    ns = chunk["ns"]
    data = chunk["data"]
    
    # Track subagent lifecycle (from updates events)
    if event_type == "updates":
        if ns and len(ns) == 1:
            if "model_response" in str(data):
                active_subagents.add(ns[0])
                print(f"\n[SUBAGENT STARTED] {ns[0][:20]}")
            if "tool_response" in str(data) and ns[0] in active_subagents:
                active_subagents.discard(ns[0])
                print(f"\n[SUBAGENT DONE] {ns[0][:20]}")
    
    # Stream tokens (from messages events)
    elif event_type == "messages":
        if hasattr(data, 'content') and isinstance(data.content, str):
            label = "MAIN" if not ns else f"  SUB"
            print(f"[{label}] {data.content}", end="", flush=True)
    
    # Custom tool progress (from custom events)
    elif event_type == "custom":
        print(f"\n[PROGRESS] {data}")
```

---

## Track Subagent Lifecycle

```python
subagent_status = {}

for chunk in agent.stream({"messages": [...]}, stream_mode="updates", subgraphs=True, version="v2"):
    ns = chunk["ns"]
    
    if len(ns) == 1:
        subagent_id = ns[0]
        
        # Subagent started
        if subagent_id not in subagent_status:
            subagent_status[subagent_id] = {"status": "running", "steps": 0}
            print(f"🔄 Subagent {subagent_id[:16]} started")
        
        # Count steps
        subagent_status[subagent_id]["steps"] += 1
        
    elif not ns:
        # Main agent completed — check if any subagents just finished
        for sid, info in list(subagent_status.items()):
            if info["status"] == "running":
                info["status"] = "completed"
                print(f"✅ Subagent {sid[:16]} finished ({info['steps']} steps)")
```

---

## v2 vs Legacy Format

Always use v2:

```python
# v2 (use this — cleaner, unified format)
for chunk in agent.stream(..., version="v2"):
    print(chunk["type"])   # "updates", "messages", "custom"
    print(chunk["ns"])     # () or ("tools:abc",)
    print(chunk["data"])   # payload

# Legacy v1 (avoid — nested tuples, harder to parse)
for update in agent.stream(...):
    # Could be: (namespace, event_type, data)
    # or: just event_data
    # Format inconsistent across modes
    pass
```

Requires: `langgraph >= 1.1`

---

## Async Streaming

For async applications (FastAPI, web backends):

```python
import asyncio

async def stream_agent_response(user_message: str):
    async for chunk in agent.astream(
        {"messages": [{"role": "user", "content": user_message}]},
        stream_mode="messages",
        subgraphs=True,
        version="v2",
    ):
        if chunk["type"] == "messages":
            data = chunk["data"]
            if hasattr(data, 'content'):
                yield data.content  # stream to client
```

---

## Frontend: useStream Hook

For React frontends (covered more in Lab 18):

```typescript
import { useStream } from "@langchain/react";

function ResearchUI() {
    const { stream, messages, isRunning } = useStream({
        apiUrl: "https://your-agent.langsmith.com",
        assistantId: "market-intelligence",
        streamSubgraphs: true,
    });
    
    // Messages include both main agent and subagent outputs
    // isRunning: true while any agent is executing
    return (
        <div>
            {messages.map(msg => <ChatMessage key={msg.id} message={msg} />)}
            {isRunning && <ProgressIndicator />}
        </div>
    );
}
```

---

## Exercise

Add streaming to your market intelligence agent:

1. Implement combined mode streaming (`["updates", "messages", "custom"]`)
2. Track and print when each subagent starts and completes
3. Stream tokens with agent source prefix (`[MAIN]` vs `[SUB]`)
4. Add a `get_stream_writer()` call inside your `web_search` tool to emit progress signals

**You know you got it right when**: you can see which subagent is working on which company in real time, tokens stream character by character, and tool progress signals appear between LLM tokens.

---

## Next

→ [[13_DEEP_RESEARCH_AGENT]] — Apply everything to build a complete multi-step research pipeline
