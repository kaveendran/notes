# 10 — Streaming: astream_events, Token Streaming, UI Integration

> **Streaming** is not optional for production agents. Users expect to see output as it's generated. LangGraph's `astream_events` gives you fine-grained control over every token, tool call, and node transition in real time.

---

## 10.1 Three Streaming Levels

```
Level 1: app.stream()          — yields state updates after each node completes
Level 2: app.astream()         — async version of stream()
Level 3: app.astream_events()  — yields individual events (tokens, tool calls, node transitions)
```

For UIs and real-time applications, always use `astream_events`.

---

## 10.2 app.stream() — Node-Level Updates

```python
from langgraph.graph import StateGraph, MessagesState, END

# Synchronous streaming — yields {node_name: state_update} after each node
for chunk in app.stream(
    {"messages": [HumanMessage(content="Hello")]},
    config={"configurable": {"thread_id": "t1"}},
    stream_mode="updates"  # Default: yields {node_name: delta}
):
    for node_name, state_delta in chunk.items():
        print(f"[{node_name}] returned: {list(state_delta.keys())}")

# stream_mode="values" — yields full state after each node
for state in app.stream(input, config=config, stream_mode="values"):
    print("Current messages count:", len(state["messages"]))

# stream_mode="debug" — verbose, every internal event
```

---

## 10.3 astream_events() v2 — Token-Level Streaming

`astream_events` is the production API. It yields every event: tokens as they're generated, tool calls starting and finishing, nodes entering and exiting.

```python
import asyncio
from langgraph.graph import StateGraph, MessagesState, END
from langchain_core.messages import HumanMessage

async def stream_agent_response(user_message: str, thread_id: str):
    config = {"configurable": {"thread_id": thread_id}}
    
    async for event in app.astream_events(
        {"messages": [HumanMessage(content=user_message)]},
        config=config,
        version="v2"  # Always specify v2
    ):
        event_type = event["event"]
        
        # Token streaming — the main event for UI updates
        if event_type == "on_chat_model_stream":
            chunk = event["data"]["chunk"]
            if chunk.content:
                print(chunk.content, end="", flush=True)
        
        # Node started
        elif event_type == "on_chain_start":
            name = event["name"]
            if name in ["agent", "tools"]:
                print(f"\n[Starting: {name}]")
        
        # Node finished
        elif event_type == "on_chain_end":
            pass
        
        # Tool call started
        elif event_type == "on_tool_start":
            print(f"\n[Calling tool: {event['name']}({event['data'].get('input', {})})]")
        
        # Tool call finished
        elif event_type == "on_tool_end":
            print(f"\n[Tool result: {str(event['data'].get('output', ''))[:100]}]")

asyncio.run(stream_agent_response("What is the weather in London?", "stream_test"))
```

---

## 10.4 Event Types Reference

```python
# All event types in astream_events v2:

"on_chain_start"           # A node or chain started executing
"on_chain_stream"          # Streaming output from a chain/node
"on_chain_end"             # A node or chain finished

"on_chat_model_start"      # LLM call started
"on_chat_model_stream"     # LLM token generated  ← most important for UI
"on_chat_model_end"        # LLM call finished

"on_tool_start"            # Tool started executing
"on_tool_end"              # Tool finished executing

"on_retriever_start"       # Retriever query started
"on_retriever_end"         # Retriever returned results

# Event structure:
{
    "event": "on_chat_model_stream",
    "name": "ChatAnthropic",           # Component name
    "run_id": "abc123",                # Unique run ID for correlation
    "parent_ids": ["xyz789"],          # Parent run IDs (chain hierarchy)
    "tags": ["agent"],                 # Tags from RunnableConfig
    "metadata": {...},                 # Metadata from config
    "data": {
        "chunk": AIMessageChunk(content="Hello")  # The actual token
    }
}
```

---

## 10.5 Filtering Events

```python
async for event in app.astream_events(input, config=config, version="v2"):
    
    # Filter by event type
    if event["event"] != "on_chat_model_stream":
        continue
    
    # Filter by node name (which node generated this event)
    if event["name"] not in ["ChatAnthropic"]:
        continue
    
    # Filter by tags (set in node config)
    if "agent" not in event.get("tags", []):
        continue
    
    chunk = event["data"]["chunk"]
    print(chunk.content, end="", flush=True)
```

### Tagging for filtering

```python
# Add tags to specific chains so you can filter events by source
from langchain_core.runnables import RunnableConfig

def agent_node(state: MessagesState) -> dict:
    # Add tags to the LLM call
    response = llm.invoke(
        state["messages"],
        config=RunnableConfig(tags=["main_agent"])
    )
    return {"messages": [response]}

# Now filter in streaming:
# event["tags"] will contain "main_agent" for this LLM's events
```

---

## 10.6 Token Accumulation Pattern

Useful for showing a "typing" effect while accumulating the full response:

```python
async def stream_with_accumulation(user_message: str) -> str:
    config = {"configurable": {"thread_id": "acc_test"}}
    full_response = ""
    
    async for event in app.astream_events(
        {"messages": [HumanMessage(content=user_message)]},
        config=config,
        version="v2"
    ):
        if (event["event"] == "on_chat_model_stream" and
                event["data"]["chunk"].content):
            token = event["data"]["chunk"].content
            full_response += token
            
            # Update UI (e.g., call a callback, write to a queue)
            yield token  # Generator pattern for FastAPI SSE
    
    return full_response
```

---

## 10.7 FastAPI SSE Streaming Endpoint

```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
from pydantic import BaseModel

app_api = FastAPI()

class ChatRequest(BaseModel):
    message: str
    thread_id: str

@app_api.post("/chat/stream")
async def chat_stream(request: ChatRequest):
    async def event_generator():
        config = {"configurable": {"thread_id": request.thread_id}}
        
        async for event in app.astream_events(
            {"messages": [HumanMessage(content=request.message)]},
            config=config,
            version="v2"
        ):
            if event["event"] == "on_chat_model_stream":
                chunk = event["data"]["chunk"]
                if chunk.content:
                    # Server-Sent Events format
                    yield f"data: {chunk.content}\n\n"
            
            elif event["event"] == "on_tool_start":
                yield f"data: [TOOL:{event['name']}]\n\n"
            
            elif event["event"] == "on_chain_end" and event["name"] == "agent":
                yield "data: [DONE]\n\n"
    
    return StreamingResponse(
        event_generator(),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"}
    )
```

---

## 10.8 WebSocket Streaming

```python
from fastapi import WebSocket

@app_api.websocket("/chat/ws/{thread_id}")
async def websocket_chat(websocket: WebSocket, thread_id: str):
    await websocket.accept()
    
    try:
        while True:
            user_message = await websocket.receive_text()
            config = {"configurable": {"thread_id": thread_id}}
            
            async for event in app.astream_events(
                {"messages": [HumanMessage(content=user_message)]},
                config=config,
                version="v2"
            ):
                if event["event"] == "on_chat_model_stream":
                    chunk = event["data"]["chunk"]
                    if chunk.content:
                        await websocket.send_json({
                            "type": "token",
                            "content": chunk.content
                        })
                
                elif event["event"] == "on_tool_start":
                    await websocket.send_json({
                        "type": "tool_call",
                        "name": event["name"],
                        "input": event["data"].get("input", {})
                    })
            
            await websocket.send_json({"type": "done"})
    
    except Exception:
        await websocket.close()
```

---

## 10.9 Streaming with LangSmith Tracing

```python
import os
os.environ["LANGCHAIN_TRACING_V2"] = "true"
os.environ["LANGCHAIN_API_KEY"] = "your-key"
os.environ["LANGCHAIN_PROJECT"] = "streaming-demo"

# astream_events automatically sends traces to LangSmith
# Every event has a run_id you can use to link to the LangSmith trace

async for event in app.astream_events(input, config=config, version="v2"):
    if event["event"] == "on_chain_start" and event["name"] == "agent":
        run_id = event["run_id"]
        print(f"LangSmith trace: https://smith.langchain.com/runs/{run_id}")
```

---

## Key Insights

1. **`astream_events` v2 is always the right choice for production UI** — it gives you token-level granularity, node transitions, and tool calls in a single stream.
2. **Always specify `version="v2"`** — v1 is deprecated and has different event names. Never omit this parameter.
3. **`on_chat_model_stream` events may have empty content** — always check `if chunk.content:` before processing. Tool calls and metadata appear as empty-content chunks.
4. **Token streaming requires async** — `astream_events` is async-only. If you need sync, use `stream()` which yields node-level updates.
5. **Filter aggressively in production** — without filtering, a single agent run generates hundreds of events. Only yield what your UI needs.

---

*Prev: [[09_HUMAN_IN_THE_LOOP]] | Next: [[11_SUBGRAPHS_AND_COMPOSITION]]*
