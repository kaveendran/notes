# 08 — Persistence & Checkpoints: MemorySaver, SQLite, Thread IDs, Time Travel

> **Checkpoints** make LangGraph stateful across invocations. Every node execution is saved. You get multi-turn memory, resumable workflows, time travel, and fault tolerance — for free, once configured.

---

## 8.1 Why Checkpoints?

Without checkpoints:
- Each `app.invoke()` is a fresh start — no memory of prior turns
- A failure mid-execution loses all progress
- No way to inspect intermediate states

With checkpoints:
- Same `thread_id` = same conversation memory
- Interrupt mid-graph, inspect state, resume
- Replay any historical state ("time travel")
- Horizontal scaling: state lives in DB, not memory

---

## 8.2 MemorySaver (In-Memory, Development Only)

```python
from langgraph.checkpoint.memory import MemorySaver
from langgraph.graph import StateGraph, MessagesState, END
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage

llm = ChatAnthropic(model="claude-sonnet-4-6")

def chat_node(state: MessagesState) -> dict:
    response = llm.invoke(state["messages"])
    return {"messages": [response]}

graph = StateGraph(MessagesState)
graph.add_node("chat", chat_node)
graph.set_entry_point("chat")
graph.add_edge("chat", END)

# Attach the checkpointer
checkpointer = MemorySaver()
app = graph.compile(checkpointer=checkpointer)

# thread_id identifies the conversation
config = {"configurable": {"thread_id": "user_42_session_1"}}

# Turn 1
result = app.invoke(
    {"messages": [HumanMessage(content="My name is Alice")]},
    config=config
)
print(result["messages"][-1].content)

# Turn 2 — graph AUTOMATICALLY loads prior history from the checkpoint
result = app.invoke(
    {"messages": [HumanMessage(content="What's my name?")]},
    config=config
)
print(result["messages"][-1].content)  # "Your name is Alice"
```

---

## 8.3 SqliteSaver (Persistent, Single-Process)

```python
from langgraph.checkpoint.sqlite import SqliteSaver

# File-based SQLite — survives process restarts
with SqliteSaver.from_conn_string("checkpoints.db") as checkpointer:
    app = graph.compile(checkpointer=checkpointer)
    
    result = app.invoke(
        {"messages": [HumanMessage(content="Hello")]},
        config={"configurable": {"thread_id": "thread_1"}}
    )

# Async variant
from langgraph.checkpoint.sqlite.aio import AsyncSqliteSaver

async def run():
    async with AsyncSqliteSaver.from_conn_string("checkpoints.db") as checkpointer:
        app = graph.compile(checkpointer=checkpointer)
        result = await app.ainvoke(
            {"messages": [HumanMessage(content="Hello")]},
            config={"configurable": {"thread_id": "thread_1"}}
        )
```

---

## 8.4 PostgresSaver (Production, Multi-Process)

```python
from langgraph.checkpoint.postgres import PostgresSaver

# Works across multiple processes/servers
DB_URI = "postgresql://user:pass@localhost:5432/agents"

with PostgresSaver.from_conn_string(DB_URI) as checkpointer:
    # One-time setup — creates checkpoint tables
    checkpointer.setup()
    
    app = graph.compile(checkpointer=checkpointer)
    result = app.invoke(
        {"messages": [HumanMessage(content="Hello")]},
        config={"configurable": {"thread_id": "thread_1"}}
    )

# Async PostgresSaver
from langgraph.checkpoint.postgres.aio import AsyncPostgresSaver
import asyncpg

async def run():
    conn = await asyncpg.connect(DB_URI)
    checkpointer = AsyncPostgresSaver(conn)
    await checkpointer.setup()
    
    app = graph.compile(checkpointer=checkpointer)
    result = await app.ainvoke(input, config=config)
```

---

## 8.5 Inspecting State (get_state / get_state_history)

```python
config = {"configurable": {"thread_id": "thread_1"}}

# Get current state of a thread
state = app.get_state(config)

print(state.values)          # The current state dict
print(state.next)            # Which node(s) will execute next
print(state.config)          # Config including checkpoint ID
print(state.metadata)        # Step number, source, etc.
print(state.created_at)      # Timestamp

# Get full history (all checkpoints for this thread)
history = list(app.get_state_history(config))

for checkpoint in history:
    print(checkpoint.metadata["step"])      # Step number
    print(checkpoint.metadata["source"])    # "loop", "input", etc.
    print(list(checkpoint.values.keys()))   # State fields at that point
```

---

## 8.6 Time Travel — Replay from Any Checkpoint

```python
# Get the full history
history = list(app.get_state_history(config))

# Each checkpoint has its own config with a checkpoint_id
for checkpoint_state in history:
    print(checkpoint_state.config)
    # {"configurable": {"thread_id": "thread_1", "checkpoint_id": "abc123..."}}

# Rewind to a specific point by using an old checkpoint config
old_config = history[2].config  # 3rd step from history

# Invoke from that checkpoint — replays from that point forward
result = app.invoke(
    None,         # Pass None to resume (don't add new input)
    config=old_config
)

# Or: fork from a checkpoint by using a new thread_id
fork_config = {
    "configurable": {
        "thread_id": "thread_1_fork",
        "checkpoint_id": history[2].config["configurable"]["checkpoint_id"]
    }
}
result = app.invoke(
    {"messages": [HumanMessage(content="Different direction")]},
    config=fork_config
)
```

---

## 8.7 Updating State (Manually Patching)

Between turns, you can inject state updates — useful for corrections, test setups, or HITL approvals.

```python
# Get current state
state = app.get_state(config)

# Update state manually (before next invocation)
app.update_state(
    config,
    {"final_answer": "Manually corrected answer"},  # What to update
    as_node="agent"  # Pretend this update came from the "agent" node
)

# Now invoking will continue from the updated state
result = app.invoke(None, config=config)
```

---

## 8.8 Checkpoint Metadata and Namespaces

```python
# thread_id + checkpoint_ns allows hierarchical checkpointing (subgraphs)
config = {
    "configurable": {
        "thread_id": "user_123",
        "checkpoint_ns": "main_graph",  # Default is ""
    }
}

# Multiple concurrent "threads" within one session
user_a_config = {"configurable": {"thread_id": "user_a"}}
user_b_config = {"configurable": {"thread_id": "user_b"}}

# These are completely isolated — different state, different history
app.invoke({"messages": [HumanMessage("Hello")]}, config=user_a_config)
app.invoke({"messages": [HumanMessage("Bonjour")]}, config=user_b_config)
```

---

## 8.9 Full Multi-Turn Chat with Persistence

```python
import asyncio
from langgraph.checkpoint.sqlite.aio import AsyncSqliteSaver
from langgraph.graph import StateGraph, MessagesState, END
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage, SystemMessage

llm = ChatAnthropic(model="claude-sonnet-4-6")

def agent(state: MessagesState) -> dict:
    messages = [SystemMessage(content="You are a helpful assistant with memory.")] + state["messages"]
    response = llm.invoke(messages)
    return {"messages": [response]}

graph = StateGraph(MessagesState)
graph.add_node("agent", agent)
graph.set_entry_point("agent")
graph.add_edge("agent", END)

async def main():
    async with AsyncSqliteSaver.from_conn_string("chat_history.db") as checkpointer:
        app = graph.compile(checkpointer=checkpointer)
        
        thread_id = "user_42"
        config = {"configurable": {"thread_id": thread_id}}
        
        print("Chat (type 'quit' to exit, 'history' to see checkpoints)")
        
        while True:
            user_input = input("You: ")
            
            if user_input.lower() == "quit":
                break
            
            if user_input.lower() == "history":
                history = list(app.get_state_history(config))
                for h in history[-5:]:
                    print(f"  Step {h.metadata['step']}: {h.metadata['source']}")
                continue
            
            result = await app.ainvoke(
                {"messages": [HumanMessage(content=user_input)]},
                config=config
            )
            print(f"AI: {result['messages'][-1].content}\n")

asyncio.run(main())
```

---

## Key Insights

1. **`thread_id` IS the conversation ID** — same thread_id = same history loaded automatically. Different thread_id = fresh start. This is all you need for multi-user systems.
2. **`MemorySaver` is process-local** — if your process restarts, all memory is lost. Use `SqliteSaver` or `PostgresSaver` for anything that needs to survive restarts.
3. **`get_state_history` returns newest-first** — `history[0]` is the most recent checkpoint.
4. **Time travel forks, not mutates** — when you replay from an old checkpoint with a new thread_id, you create a branch. The original thread is untouched.
5. **Checkpoints are per-superstep** — LangGraph saves state after every superstep (a round of parallel node executions), not after every individual node. So each element in `get_state_history` represents a full parallel batch.

---

*Prev: [[07_ROUTING_AND_CONTROL_FLOW]] | Next: [[09_HUMAN_IN_THE_LOOP]]*
