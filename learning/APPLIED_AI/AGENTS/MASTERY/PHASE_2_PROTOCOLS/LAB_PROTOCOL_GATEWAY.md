# Phase 2 Lab — Build a Protocol Gateway

> **Goal**: Build a working protocol gateway that connects Claude (as orchestrator) to three different services — one via MCP, one via A2A, and one via ACP — through a single unified interface. You will wire real agents together for the first time.

---

## Project: "Unified Research Desk"

A system where Claude can delegate work to three specialist agents:
1. **File Agent** (MCP) — reads files from your local filesystem
2. **Web Research Agent** (A2A) — searches the web and synthesizes findings
3. **Summarizer Agent** (ACP) — takes long text and produces structured summaries

Claude orchestrates them: "Research X, save the relevant files I reference, then summarize the findings."

---

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                   ORCHESTRATOR (Claude)                   │
│                                                          │
│   Tool: ask_agent(agent_name, task)                      │
│   Tool: read_file(path)                                  │
│   Tool: save_file(path, content)                         │
└─────────────────────────────┬────────────────────────────┘
                              │
                              ▼ Protocol Gateway
              ┌───────────────┴───────────────┐
              │                               │
        ┌─────▼──────┐                 ┌──────▼─────┐
        │ MCP SERVER │                 │ A2A SERVER │
        │ (files)    │                 │ (research) │
        └────────────┘                 └────────────┘
                                             │
                                      ┌──────▼──────┐
                                      │ ACP SERVER  │
                                      │ (summarize) │
                                      └─────────────┘
```

---

## Step 1: Run the Three Servers

```bash
# Terminal 1: MCP File Server (already built — use reference implementation)
pip install mcp
python file_mcp_server.py

# Terminal 2: A2A Research Server
pip install fastapi uvicorn anthropic httpx
uvicorn research_a2a_server:app --port 8001

# Terminal 3: ACP Summarizer Server  
uvicorn summarizer_acp_server:app --port 8002
```

### file_mcp_server.py
```python
import asyncio
from mcp.server import Server
from mcp.server.stdio import stdio_server
from mcp import types
import os

app = Server("file-service")
WORKSPACE = "./workspace"
os.makedirs(WORKSPACE, exist_ok=True)

@app.list_tools()
async def list_tools() -> list[types.Tool]:
    return [
        types.Tool(
            name="read_file",
            description="Read contents of a file",
            inputSchema={"type": "object", "properties": {
                "path": {"type": "string", "description": "Relative path in workspace"}
            }, "required": ["path"]}
        ),
        types.Tool(
            name="write_file",
            description="Write content to a file",
            inputSchema={"type": "object", "properties": {
                "path": {"type": "string"},
                "content": {"type": "string"}
            }, "required": ["path", "content"]}
        ),
        types.Tool(
            name="list_files",
            description="List files in workspace",
            inputSchema={"type": "object", "properties": {}}
        )
    ]

@app.call_tool()
async def call_tool(name: str, arguments: dict) -> list[types.TextContent]:
    if name == "read_file":
        path = os.path.join(WORKSPACE, arguments["path"])
        if not os.path.exists(path):
            return [types.TextContent(type="text", text=f"File not found: {path}")]
        with open(path) as f:
            return [types.TextContent(type="text", text=f.read())]
    
    elif name == "write_file":
        path = os.path.join(WORKSPACE, arguments["path"])
        with open(path, 'w') as f:
            f.write(arguments["content"])
        return [types.TextContent(type="text", text=f"Written to {path}")]
    
    elif name == "list_files":
        files = os.listdir(WORKSPACE)
        return [types.TextContent(type="text", text="\n".join(files) or "Empty workspace")]

async def main():
    async with stdio_server() as (read_stream, write_stream):
        await app.run(read_stream, write_stream, app.create_initialization_options())

asyncio.run(main())
```

### research_a2a_server.py
```python
# Minimal A2A research agent (expand from Phase 2 notes)
from fastapi import FastAPI, BackgroundTasks
from pydantic import BaseModel
import uuid, asyncio
from datetime import datetime
from anthropic import Anthropic

app = FastAPI()
tasks = {}
client = Anthropic()

@app.get("/.well-known/agent.json")
async def agent_card():
    return {"name": "Web Research Agent", "url": "http://localhost:8001",
            "capabilities": {"streaming": False}, "version": "1.0"}

@app.post("/tasks/send")
async def tasks_send(request: dict, background_tasks: BackgroundTasks):
    task_id = str(uuid.uuid4())
    message = request["message"]["parts"][0]["text"]
    tasks[task_id] = {"id": task_id, "status": {"state": "submitted"}, 
                      "answer": None}
    background_tasks.add_task(do_research, task_id, message)
    return {"id": task_id, "status": {"state": "submitted"}}

@app.post("/tasks/get")
async def tasks_get(request: dict):
    tid = request["id"]
    return tasks.get(tid, {"error": "Not found"})

async def do_research(task_id: str, query: str):
    tasks[task_id]["status"]["state"] = "working"
    resp = client.messages.create(
        model="claude-sonnet-4-6", max_tokens=1024,
        system="You are a research agent. Provide thorough, well-sourced research findings.",
        messages=[{"role": "user", "content": f"Research: {query}"}]
    )
    tasks[task_id]["answer"] = resp.content[0].text
    tasks[task_id]["status"]["state"] = "completed"
    tasks[task_id]["history"] = [
        {"role": "agent", "parts": [{"type": "text", "text": tasks[task_id]["answer"]}]}
    ]
```

### summarizer_acp_server.py
```python
from fastapi import FastAPI
from anthropic import Anthropic
import uuid
from datetime import datetime

app = FastAPI()
client = Anthropic()

@app.post("/runs/sync")
async def run_sync(request: dict):
    messages = request["messages"]
    text = messages[-1]["content"][0]["text"]
    
    resp = client.messages.create(
        model="claude-sonnet-4-6", max_tokens=512,
        system="You are a summarizer. Return a structured summary with: Key Points (3-5 bullets), Main Conclusion, Action Items.",
        messages=[{"role": "user", "content": text}]
    )
    
    return {
        "run_id": str(uuid.uuid4()),
        "status": "completed",
        "created_at": datetime.now().isoformat(),
        "output": {"messages": [{
            "role": "assistant",
            "content": [{"type": "text", "text": resp.content[0].text}]
        }]}
    }
```

---

## Step 2: The Orchestrator

```python
# orchestrator.py
import asyncio
from anthropic import Anthropic
import httpx

client = Anthropic()

# ─── Tool implementations ───────────────────────────────────────────────────

async def ask_research_agent(query: str) -> str:
    """Call A2A research agent and wait for result."""
    async with httpx.AsyncClient(timeout=60) as http:
        # Submit task
        resp = await http.post("http://localhost:8001/tasks/send", json={
            "message": {"role": "user", "parts": [{"type": "text", "text": query}]}
        })
        task_id = resp.json()["id"]
        
        # Poll for completion
        for _ in range(30):
            await asyncio.sleep(1)
            status_resp = await http.post("http://localhost:8001/tasks/get", 
                                          json={"id": task_id})
            task = status_resp.json()
            if task["status"]["state"] == "completed":
                return task["history"][-1]["parts"][0]["text"]
        
        return "Research timed out"

async def ask_summarizer(text: str) -> str:
    """Call ACP summarizer agent."""
    async with httpx.AsyncClient(timeout=60) as http:
        resp = await http.post("http://localhost:8002/runs/sync", json={
            "messages": [{"role": "user", "content": [{"type": "text", "text": text}]}]
        })
        return resp.json()["output"]["messages"][-1]["content"][0]["text"]

def read_file_via_mcp(path: str) -> str:
    """Read a file from workspace (MCP tool — simplified direct call for demo)."""
    try:
        with open(f"./workspace/{path}") as f:
            return f.read()
    except FileNotFoundError:
        return f"File not found: {path}"

def write_file_via_mcp(path: str, content: str) -> str:
    """Write a file to workspace (MCP tool)."""
    import os
    os.makedirs("./workspace", exist_ok=True)
    with open(f"./workspace/{path}", 'w') as f:
        f.write(content)
    return f"Saved to workspace/{path}"

# ─── Tool definitions for Claude ─────────────────────────────────────────────

TOOLS = [
    {
        "name": "research_topic",
        "description": "Research a topic using the web research agent. Returns detailed findings.",
        "input_schema": {
            "type": "object",
            "properties": {
                "query": {"type": "string", "description": "What to research"}
            },
            "required": ["query"]
        }
    },
    {
        "name": "summarize_text",
        "description": "Produce a structured summary of long text.",
        "input_schema": {
            "type": "object",
            "properties": {
                "text": {"type": "string", "description": "Text to summarize"}
            },
            "required": ["text"]
        }
    },
    {
        "name": "read_file",
        "description": "Read a file from the workspace",
        "input_schema": {
            "type": "object",
            "properties": {
                "path": {"type": "string", "description": "Filename in workspace"}
            },
            "required": ["path"]
        }
    },
    {
        "name": "write_file",
        "description": "Write content to a file in the workspace",
        "input_schema": {
            "type": "object",
            "properties": {
                "path": {"type": "string"},
                "content": {"type": "string"}
            },
            "required": ["path", "content"]
        }
    }
]

# ─── Orchestrator Loop ────────────────────────────────────────────────────────

async def orchestrate(user_request: str) -> str:
    messages = [{"role": "user", "content": user_request}]
    
    while True:
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=4096,
            tools=TOOLS,
            messages=messages
        )
        
        if response.stop_reason == "end_turn":
            return next((b.text for b in response.content if hasattr(b, 'text')), "Done")
        
        messages.append({"role": "assistant", "content": response.content})
        
        # Execute tool calls
        tool_results = []
        for block in response.content:
            if block.type == "tool_use":
                print(f"[Orchestrator] Calling {block.name}...")
                
                if block.name == "research_topic":
                    result = await ask_research_agent(block.input["query"])
                elif block.name == "summarize_text":
                    result = await ask_summarizer(block.input["text"])
                elif block.name == "read_file":
                    result = read_file_via_mcp(block.input["path"])
                elif block.name == "write_file":
                    result = write_file_via_mcp(block.input["path"], block.input["content"])
                else:
                    result = f"Unknown tool: {block.name}"
                
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": result
                })
        
        messages.append({"role": "user", "content": tool_results})

# ─── Run it ───────────────────────────────────────────────────────────────────

async def main():
    result = await orchestrate(
        "Research the latest developments in AI agent protocols (MCP, A2A, ACP). "
        "Save your research to 'agent_protocols_research.txt' in the workspace. "
        "Then produce a structured summary and save it to 'agent_protocols_summary.txt'."
    )
    print("\n" + "="*60)
    print("Final result:", result)
    
    # Verify files were created
    import os
    workspace_files = os.listdir("./workspace")
    print(f"\nFiles in workspace: {workspace_files}")

asyncio.run(main())
```

---

## Testing It

```bash
# Start all servers (three terminals)
python file_mcp_server.py     # Terminal 1
uvicorn research_a2a_server:app --port 8001  # Terminal 2
uvicorn summarizer_acp_server:app --port 8002  # Terminal 3

# Run orchestrator
python orchestrator.py
```

---

## What You Should See

```
[Orchestrator] Calling research_topic...
[Orchestrator] Calling write_file...
[Orchestrator] Calling summarize_text...
[Orchestrator] Calling write_file...

============================================================
Final result: I've completed the task. Research and summary have been saved.

Files in workspace: ['agent_protocols_research.txt', 'agent_protocols_summary.txt']
```

---

## Extension Challenges

1. **Add authentication**: Protect the A2A and ACP servers with Bearer tokens
2. **Add parallel execution**: Research multiple topics simultaneously using asyncio.gather
3. **Add HITL**: Before writing any file, ask the user to confirm the content
4. **Add error recovery**: If the research agent fails, retry with exponential backoff
5. **Add a protocol registry**: Store agent URLs and protocols in a config file, load dynamically

---

*Prev: [[03_ACP_AND_PROTOCOL_COMPARISON]] | Next: [[../PHASE_3_ORCHESTRATION/01_HIERARCHICAL_PATTERNS]]*
