# Phase 2 — Protocol Mastery: A2A (Agent-to-Agent Protocol)

> **The core question**: MCP lets agents use tools. But what if one of those "tools" is another agent? A2A defines how agents communicate with each other — authentication, task delegation, streaming results, and handling long-running work.

---

## 2.1 MCP vs A2A: What's the Difference?

```
MCP:  LLM  ────────────────►  TOOL (filesystem, database, API)
             structured call    stateless, synchronous response

A2A:  AGENT ──────────────►  AGENT (another AI agent)
              agent protocol    stateful, async, streaming, HITL
```

MCP is for connecting agents to tools (dumb services).
A2A is for connecting agents to agents (intelligent services).

**Why does A2A need to be different?**
- Agents have long-running tasks (not instant responses)
- Agents produce streaming output
- Agents need authentication (not all agent calls should be allowed)
- Agents can request clarification (HITL within agent-to-agent communication)
- Agents can push updates back (not just respond to requests)

---

## 2.2 A2A Core Concepts

**Paper/Spec**: Google A2A Protocol v0.2, released 2025, now under Linux Foundation

### Agent Card

Every A2A-compatible agent publishes an "agent card" at a well-known URL (`/.well-known/agent.json`). This is the agent's identity and capability advertisement.

```json
{
  "name": "Research Agent",
  "description": "Specialized agent for web research and synthesis",
  "url": "https://research-agent.example.com",
  "version": "1.0.0",
  "capabilities": {
    "streaming": true,
    "pushNotifications": true,
    "stateTransitionHistory": true
  },
  "skills": [
    {
      "id": "web-research",
      "name": "Web Research",
      "description": "Research a topic using multiple web sources",
      "tags": ["research", "web", "synthesis"],
      "inputModes": ["text"],
      "outputModes": ["text", "data"],
      "examples": [
        "Research the latest breakthroughs in protein folding",
        "Find all public data on AAPL's Q4 2024 earnings"
      ]
    }
  ],
  "authentication": {
    "schemes": ["Bearer"]
  }
}
```

### Task Lifecycle

```
SUBMITTED → WORKING → (INPUT_REQUIRED) → WORKING → COMPLETED
                                                  ↘ FAILED
                                                  ↘ CANCELED
```

A2A tasks are not ephemeral. They have IDs, states, and history. You can:
- Submit a task and come back later for the result
- Stream progress in real-time
- Cancel a running task
- Get clarification when the agent needs input

---

## 2.3 Building an A2A Server

```python
# research_agent_a2a.py
from fastapi import FastAPI, HTTPException, BackgroundTasks
from fastapi.responses import StreamingResponse
from pydantic import BaseModel
from typing import Optional
import asyncio
import uuid
import json
from datetime import datetime

app = FastAPI()

# In-memory task store (use Redis in production)
tasks: dict[str, dict] = {}

# ─────────────────────────────────────────────────
# A2A Data Models
# ─────────────────────────────────────────────────

class TaskRequest(BaseModel):
    id: Optional[str] = None
    message: dict  # A2A Message format
    sessionId: Optional[str] = None
    metadata: Optional[dict] = None

class TaskStatusRequest(BaseModel):
    id: str
    historyLength: Optional[int] = 10

# ─────────────────────────────────────────────────
# Agent Card
# ─────────────────────────────────────────────────

@app.get("/.well-known/agent.json")
async def agent_card():
    return {
        "name": "Deep Research Agent",
        "description": "Multi-source research and synthesis agent",
        "url": "http://localhost:8000",
        "version": "1.0.0",
        "capabilities": {
            "streaming": True,
            "pushNotifications": False,
            "stateTransitionHistory": True
        },
        "skills": [{
            "id": "research",
            "name": "Research Topic",
            "description": "Research any topic using web sources and synthesize findings",
            "tags": ["research", "synthesis", "web"],
            "inputModes": ["text"],
            "outputModes": ["text"]
        }],
        "authentication": {"schemes": ["Bearer"]}
    }

# ─────────────────────────────────────────────────
# Core A2A Endpoints
# ─────────────────────────────────────────────────

@app.post("/tasks/send")
async def tasks_send(request: TaskRequest, background_tasks: BackgroundTasks):
    """Submit a new task to the agent."""
    task_id = request.id or str(uuid.uuid4())
    
    # Extract user message from A2A format
    user_message = _extract_text(request.message)
    
    # Create task record
    tasks[task_id] = {
        "id": task_id,
        "status": {"state": "submitted", "timestamp": datetime.now().isoformat()},
        "history": [{"role": "user", "parts": [{"type": "text", "text": user_message}]}],
        "metadata": request.metadata or {}
    }
    
    # Start async task execution
    background_tasks.add_task(_execute_task, task_id, user_message)
    
    return {
        "id": task_id,
        "status": tasks[task_id]["status"]
    }

@app.post("/tasks/sendSubscribe")
async def tasks_send_subscribe(request: TaskRequest, background_tasks: BackgroundTasks):
    """Submit a task and stream updates via SSE."""
    task_id = request.id or str(uuid.uuid4())
    user_message = _extract_text(request.message)
    
    tasks[task_id] = {
        "id": task_id,
        "status": {"state": "submitted"},
        "history": [{"role": "user", "parts": [{"type": "text", "text": user_message}]}],
        "stream_queue": asyncio.Queue()
    }
    
    background_tasks.add_task(_execute_task_streaming, task_id, user_message)
    
    async def event_stream():
        queue = tasks[task_id]["stream_queue"]
        while True:
            event = await queue.get()
            yield f"data: {json.dumps(event)}\n\n"
            if event.get("final", False):
                break
    
    return StreamingResponse(event_stream(), media_type="text/event-stream")

@app.post("/tasks/get")
async def tasks_get(request: TaskStatusRequest):
    """Get current status of a task."""
    if request.id not in tasks:
        raise HTTPException(status_code=404, detail="Task not found")
    
    task = tasks[request.id]
    history_len = request.historyLength or len(task.get("history", []))
    
    return {
        "id": task["id"],
        "status": task["status"],
        "history": task.get("history", [])[-history_len:],
        "metadata": task.get("metadata", {})
    }

@app.post("/tasks/cancel")
async def tasks_cancel(request: dict):
    task_id = request.get("id")
    if task_id not in tasks:
        raise HTTPException(status_code=404, detail="Task not found")
    
    tasks[task_id]["status"]["state"] = "canceled"
    tasks[task_id]["_cancel"] = True
    
    return {"id": task_id, "status": tasks[task_id]["status"]}

# ─────────────────────────────────────────────────
# Task Execution (your actual agent logic)
# ─────────────────────────────────────────────────

async def _execute_task(task_id: str, user_message: str):
    """Run the actual agent work."""
    from anthropic import Anthropic
    client = Anthropic()
    
    tasks[task_id]["status"]["state"] = "working"
    
    try:
        # Your agent logic here
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=2048,
            system="You are a research agent. Research the given topic thoroughly.",
            messages=[{"role": "user", "content": user_message}]
        )
        
        result = response.content[0].text
        
        # Update task with result
        tasks[task_id]["history"].append({
            "role": "agent",
            "parts": [{"type": "text", "text": result}]
        })
        tasks[task_id]["status"]["state"] = "completed"
        
    except Exception as e:
        tasks[task_id]["status"]["state"] = "failed"
        tasks[task_id]["status"]["message"] = {"error": str(e)}

async def _execute_task_streaming(task_id: str, user_message: str):
    """Run agent with streaming updates."""
    from anthropic import Anthropic
    client = Anthropic()
    queue = tasks[task_id]["stream_queue"]
    
    # Notify: working
    await queue.put({
        "id": task_id,
        "status": {"state": "working"},
        "final": False
    })
    
    tasks[task_id]["status"]["state"] = "working"
    
    # Stream from Claude
    with client.messages.stream(
        model="claude-sonnet-4-6",
        max_tokens=2048,
        messages=[{"role": "user", "content": user_message}]
    ) as stream:
        full_text = ""
        for text in stream.text_stream:
            full_text += text
            # Send partial update
            await queue.put({
                "id": task_id,
                "artifact": {
                    "parts": [{"type": "text", "text": text}],
                    "append": True
                },
                "final": False
            })
    
    tasks[task_id]["status"]["state"] = "completed"
    await queue.put({
        "id": task_id,
        "status": {"state": "completed"},
        "final": True
    })

def _extract_text(message: dict) -> str:
    """Extract text from A2A message format."""
    parts = message.get("parts", [])
    for part in parts:
        if part.get("type") == "text":
            return part.get("text", "")
    return str(message)

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

---

## 2.4 Building an A2A Client

```python
# a2a_client.py
import httpx
import asyncio
import json
from typing import AsyncGenerator

class A2AClient:
    def __init__(self, agent_url: str, auth_token: str = None):
        self.base_url = agent_url.rstrip('/')
        self.headers = {}
        if auth_token:
            self.headers["Authorization"] = f"Bearer {auth_token}"
    
    async def get_agent_card(self) -> dict:
        """Fetch the agent's capability card."""
        async with httpx.AsyncClient() as client:
            resp = await client.get(
                f"{self.base_url}/.well-known/agent.json",
                headers=self.headers
            )
            return resp.json()
    
    async def send_task(self, message: str, task_id: str = None) -> dict:
        """Send a task and get its ID for polling."""
        payload = {
            "message": {
                "role": "user",
                "parts": [{"type": "text", "text": message}]
            }
        }
        if task_id:
            payload["id"] = task_id
        
        async with httpx.AsyncClient() as client:
            resp = await client.post(
                f"{self.base_url}/tasks/send",
                json=payload,
                headers=self.headers
            )
            return resp.json()
    
    async def wait_for_completion(self, task_id: str, 
                                   poll_interval: float = 1.0) -> str:
        """Poll until task is done, return final answer."""
        async with httpx.AsyncClient() as client:
            while True:
                resp = await client.post(
                    f"{self.base_url}/tasks/get",
                    json={"id": task_id},
                    headers=self.headers
                )
                task = resp.json()
                state = task["status"]["state"]
                
                if state == "completed":
                    # Get last agent message
                    for msg in reversed(task.get("history", [])):
                        if msg["role"] == "agent":
                            return msg["parts"][0]["text"]
                    return "Completed but no response"
                
                elif state == "failed":
                    raise Exception(f"Task failed: {task['status'].get('message', 'Unknown error')}")
                
                elif state in ["submitted", "working"]:
                    await asyncio.sleep(poll_interval)
                
                else:
                    raise Exception(f"Unexpected state: {state}")
    
    async def stream_task(self, message: str) -> AsyncGenerator[str, None]:
        """Submit task with streaming. Yields text chunks."""
        payload = {
            "message": {
                "role": "user",
                "parts": [{"type": "text", "text": message}]
            }
        }
        
        async with httpx.AsyncClient(timeout=120) as client:
            async with client.stream(
                "POST",
                f"{self.base_url}/tasks/sendSubscribe",
                json=payload,
                headers={**self.headers, "Accept": "text/event-stream"}
            ) as response:
                async for line in response.aiter_lines():
                    if line.startswith("data: "):
                        try:
                            event = json.loads(line[6:])
                            if "artifact" in event:
                                parts = event["artifact"].get("parts", [])
                                for part in parts:
                                    if part.get("type") == "text":
                                        yield part["text"]
                            if event.get("final"):
                                return
                        except json.JSONDecodeError:
                            pass


# Usage
async def main():
    client = A2AClient("http://localhost:8000")
    
    # Check what the agent can do
    card = await client.get_agent_card()
    print(f"Agent: {card['name']}")
    print(f"Skills: {[s['name'] for s in card['skills']]}")
    
    # Option 1: Fire and wait
    task = await client.send_task("Research the latest developments in quantum computing")
    result = await client.wait_for_completion(task["id"])
    print(f"\nResult: {result}")
    
    # Option 2: Stream the response
    print("\nStreaming response:")
    async for chunk in client.stream_task("Summarize the key principles of A2A protocol"):
        print(chunk, end="", flush=True)

asyncio.run(main())
```

---

## 2.5 Orchestrating Multiple A2A Agents

```python
# orchestrator.py — coordinator that delegates to specialist agents

class AgentOrchestrator:
    def __init__(self):
        self.agents = {
            "research": A2AClient("http://research-agent:8000"),
            "analysis": A2AClient("http://analysis-agent:8001"),
            "writer": A2AClient("http://writer-agent:8002"),
        }
    
    async def produce_report(self, topic: str) -> str:
        """Coordinate multiple agents to produce a research report."""
        
        # Step 1: Research (delegated to specialist)
        print("Delegating research...")
        research_task = await self.agents["research"].send_task(
            f"Research: {topic}. Provide key facts, recent developments, and sources."
        )
        research = await self.agents["research"].wait_for_completion(
            research_task["id"]
        )
        
        # Step 2: Analysis (parallel to research if possible)
        print("Delegating analysis...")
        analysis_task = await self.agents["analysis"].send_task(
            f"Analyze this research and identify key insights:\n{research}"
        )
        analysis = await self.agents["analysis"].wait_for_completion(
            analysis_task["id"]
        )
        
        # Step 3: Write report (uses both)
        print("Delegating writing...")
        write_task = await self.agents["writer"].send_task(
            f"Write a professional report on '{topic}' using:\n"
            f"Research:\n{research}\n\nAnalysis:\n{analysis}"
        )
        report = await self.agents["writer"].wait_for_completion(
            write_task["id"]
        )
        
        return report

async def main():
    orchestrator = AgentOrchestrator()
    report = await orchestrator.produce_report("Impact of AI on software development jobs")
    print(report)

asyncio.run(main())
```

---

## Key Insights

1. **A2A is about capability discovery** — the agent card lets you dynamically discover what an agent can do, rather than hard-coding integrations
2. **Task IDs are critical** — they enable async workflows, recovery from failures, and auditability
3. **Streaming is default expectation** — any A2A server worth using must support streaming; research agents take minutes, not seconds
4. **Authentication is your responsibility** — A2A defines the scheme but not the implementation. Use JWT or API keys.
5. **A2A + MCP are complementary** — A2A for agent-to-agent, MCP for agent-to-tool. Your agent will use both.

---

*Prev: [[01_MCP_MASTERY]] | Next: [[03_ACP_AND_PROTOCOL_COMPARISON]]*
