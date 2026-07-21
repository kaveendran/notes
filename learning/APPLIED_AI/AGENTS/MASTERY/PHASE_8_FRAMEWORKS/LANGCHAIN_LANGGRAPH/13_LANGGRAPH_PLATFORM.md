# 13 — LangGraph Platform: Deployment, Studio, REST API, Assistants

> **LangGraph Platform** (formerly LangGraph Cloud) is the hosted deployment layer for LangGraph graphs. It wraps your compiled graph in a production-ready API with persistence, streaming, HITL queues, and a visual debugger — all without writing server code.

---

## 13.1 Platform Architecture

```
Your Code                  LangGraph Platform
┌─────────────┐            ┌──────────────────────────────────┐
│ langgraph.  │   deploy   │                                  │
│ json        │──────────► │  REST API  (HTTPS)               │
│             │            │  ├── /threads/{id}/runs          │
│ Your graph  │            │  ├── /threads/{id}/state         │
│ code        │            │  ├── /assistants                 │
└─────────────┘            │  └── /store (memory)            │
                           │                                  │
                           │  LangGraph Studio  (UI)          │
                           │  ├── Visual graph debugger       │
                           │  ├── State inspection            │
                           │  └── Time travel                 │
                           │                                  │
                           │  Persistence                     │
                           │  ├── PostgreSQL checkpoints      │
                           │  └── In-memory store             │
                           └──────────────────────────────────┘
```

---

## 13.2 langgraph.json — Configuration File

Every deployed LangGraph app needs `langgraph.json` at the project root:

```json
{
  "dependencies": ["."],
  "graphs": {
    "agent": "./agent.py:graph",
    "research": "./research.py:research_graph"
  },
  "env": ".env",
  "python_version": "3.11",
  "pip_config_file": "pyproject.toml"
}
```

```
Field explanation:
  dependencies  — Python packages to install (list or path to local package)
  graphs        — Map of graph names → Python module:variable
  env           — Path to .env file for secrets
  python_version — Python version for the container
```

---

## 13.3 Project Structure for Deployment

```
my_agent/
├── langgraph.json          ← Platform config
├── pyproject.toml          ← Dependencies
├── .env                    ← ANTHROPIC_API_KEY, etc.
├── agent.py                ← Your graph definitions
└── tools.py                ← Tool implementations

# agent.py
from langgraph.graph import StateGraph, MessagesState, END
from langgraph.prebuilt import ToolNode
from langchain_anthropic import ChatAnthropic
from langchain_core.tools import tool

@tool
def search(query: str) -> str:
    """Search the web for information."""
    return f"Results for {query}"

llm = ChatAnthropic(model="claude-sonnet-4-6").bind_tools([search])
tool_node = ToolNode([search])

def agent(state: MessagesState) -> dict:
    return {"messages": [llm.invoke(state["messages"])]}

def should_continue(state):
    return "tools" if state["messages"][-1].tool_calls else END

builder = StateGraph(MessagesState)
builder.add_node("agent", agent)
builder.add_node("tools", tool_node)
builder.set_entry_point("agent")
builder.add_conditional_edges("agent", should_continue)
builder.add_edge("tools", "agent")

graph = builder.compile()  # ← This is what langgraph.json points to
```

---

## 13.4 REST API — Key Endpoints

Once deployed, your graph is accessible via a REST API:

### Threads (Conversations)

```bash
# Create a thread (conversation)
POST /threads
{} 
→ {"thread_id": "thread_abc123", "created_at": "..."}

# Run the graph on a thread (async — starts and returns run_id)
POST /threads/{thread_id}/runs
{
  "assistant_id": "agent",
  "input": {"messages": [{"role": "user", "content": "Hello"}]},
  "config": {"configurable": {"user_id": "user_42"}}
}
→ {"run_id": "run_xyz789", "status": "pending"}

# Wait for run to complete (blocking)
POST /threads/{thread_id}/runs/wait
{
  "assistant_id": "agent",
  "input": {"messages": [{"role": "user", "content": "Hello"}]}
}
→ Final state dict

# Stream run results
POST /threads/{thread_id}/runs/stream
→ Server-Sent Events stream

# Get thread state
GET /threads/{thread_id}/state
→ Current state values

# Get state history
GET /threads/{thread_id}/history
→ List of checkpoints
```

### Python SDK

```python
from langgraph_sdk import get_client

# Connect to deployed platform
client = get_client(url="https://your-deployment.langgraph.app")
# Or self-hosted:
# client = get_client(url="http://localhost:8123")

async def main():
    # Create a thread
    thread = await client.threads.create()
    thread_id = thread["thread_id"]
    
    # Run the agent (streaming)
    async for chunk in client.runs.stream(
        thread_id,
        "agent",          # assistant_id (graph name from langgraph.json)
        input={"messages": [{"role": "user", "content": "Hello"}]},
        stream_mode="events",  # "events", "values", "updates"
    ):
        if chunk.event == "on_chat_model_stream":
            print(chunk.data["chunk"]["content"], end="", flush=True)
    
    # Get final state
    state = await client.threads.get_state(thread_id)
    print(state["values"]["messages"][-1]["content"])
```

---

## 13.5 Assistants API (Graph Configuration Variants)

Assistants let you create multiple configurations of the same graph (e.g., different system prompts for different use cases):

```python
# Create an assistant (configured version of your graph)
assistant = await client.assistants.create(
    graph_id="agent",
    config={
        "configurable": {
            "system_prompt": "You are a customer service agent for Acme Corp.",
            "model": "claude-sonnet-4-6",
            "max_iterations": 10,
        }
    },
    name="acme_support",
    metadata={"version": "1.0", "team": "support"}
)

# Use the assistant
async for chunk in client.runs.stream(
    thread_id,
    assistant["assistant_id"],  # Use assistant_id instead of graph name
    input={"messages": [{"role": "user", "content": "I need help"}]},
    stream_mode="events",
):
    pass
```

---

## 13.6 LangGraph Studio (Local Development)

LangGraph Studio is a visual IDE for developing and debugging graphs locally:

```bash
# Install LangGraph CLI
pip install langgraph-cli

# Start Studio (opens browser UI)
langgraph dev
# → Opens http://localhost:8123 with Studio UI
```

Studio features:
- **Visual graph viewer** — see your graph as a diagram, updated live
- **State inspector** — see state values at each node
- **Time travel** — click any past checkpoint and replay from there
- **Thread history** — browse all past conversations
- **HITL queue** — approve/reject interrupts visually
- **Real-time streaming** — watch tokens arrive in the UI

---

## 13.7 Human-in-the-Loop via REST API

```python
# Thread paused at an interrupt — poll for pending interrupts
state = await client.threads.get_state(thread_id)

if state["next"]:  # If there are pending nodes
    interrupt_data = state["tasks"][0]["interrupts"][0]["value"]
    print("Interrupt payload:", interrupt_data)
    
    # Approve: resume with human's decision
    await client.runs.resume(
        thread_id,
        run_id,
        input={"type": "approve"},  # Passed to interrupt() as its return value
    )
    
    # Reject: resume with rejection
    await client.runs.resume(
        thread_id,
        run_id,
        input={"type": "reject", "reason": "Not appropriate"},
    )
```

---

## 13.8 In-Memory Store (Cross-Thread Memory)

The Platform provides a key-value store that persists across threads — for user memories, preferences, etc:

```python
from langgraph.store.memory import InMemoryStore
from langgraph.graph import StateGraph

# In development
store = InMemoryStore()

# Nodes can access the store via the LangGraph context
def personalized_agent(state: MessagesState, *, store) -> dict:
    user_id = state.get("user_id", "default")
    
    # Read user preferences from store
    namespace = ("user_prefs", user_id)
    prefs = store.get(namespace, "preferences")
    
    # Use preferences in the response
    system = f"User preferences: {prefs.value if prefs else 'none'}"
    response = llm.invoke([SystemMessage(content=system)] + state["messages"])
    
    # Store any learned preferences
    if "remember" in state["messages"][-1].content.lower():
        store.put(namespace, "preferences", {"extracted": "..."})
    
    return {"messages": [response]}

graph = StateGraph(MessagesState)
graph.add_node("agent", personalized_agent)
# ...

app = graph.compile(store=store)
```

---

## 13.9 Self-Hosted Deployment

```bash
# Docker Compose deployment
# docker-compose.yml

version: '3.8'
services:
  langgraph-api:
    image: langchain/langgraph-api:latest
    ports:
      - "8123:8000"
    environment:
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - LANGSMITH_API_KEY=${LANGSMITH_API_KEY}
      - DATABASE_URI=postgresql://user:pass@db:5432/langgraph
    volumes:
      - ./my_agent:/deps/my_agent
    command: ["langgraph", "up", "/deps/my_agent"]
  
  db:
    image: postgres:15
    environment:
      - POSTGRES_DB=langgraph
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
```

---

## Key Insights

1. **`langgraph.json` is the deployment manifest** — the `graphs` key maps graph names (used as `assistant_id` in API calls) to Python module:variable paths.
2. **Threads = conversations** — create one per user session. The platform manages all checkpoint storage automatically.
3. **`/runs/wait` vs `/runs/stream`** — use `wait` for short synchronous requests, `stream` for real-time UI updates. Both return the same final state.
4. **Assistants = graph + config** — the same graph code can power many assistants with different system prompts, models, or parameters. One codebase, many personas.
5. **LangGraph Studio runs locally** — `langgraph dev` spins up a local server and Studio UI. No cloud account needed for development. Use it for all your graph debugging.

---

*Prev: [[12_MULTI_AGENT_PATTERNS]] | Next: [[LAB_END_TO_END_AGENT]]*
