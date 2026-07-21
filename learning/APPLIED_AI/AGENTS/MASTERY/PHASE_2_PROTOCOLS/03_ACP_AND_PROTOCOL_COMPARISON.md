# Phase 2 — Protocols: ACP & Protocol Comparison

> **The core question**: There are now three major agent protocols (MCP, A2A, ACP). Which one should you use? When? This note explains ACP and gives you a decision framework for all three.

---

## 3.1 ACP — Agent Communication Protocol

**Origin**: IBM Research, 2025. Now under Linux Foundation alongside A2A.

ACP is designed around **multi-modal, asynchronous agent communication** with a focus on enterprise integration patterns. Where A2A is Google's protocol, ACP is IBM's answer.

### Core difference from A2A

| Feature | A2A | ACP |
|---------|-----|-----|
| Primary focus | Agent task delegation | Agent workflow integration |
| Communication style | Request-response + streaming | Message bus / event-driven |
| State management | Task-centric | Session-centric |
| Schema | JSON with fixed structure | JSON with open extensions |
| Multimodal | Limited | First-class |
| Enterprise integration | Basic auth | OAuth, SAML, LDAP ready |

### ACP Agent Manifest

```json
{
  "name": "data-analysis-agent",
  "version": "2.0.0",
  "description": "Statistical analysis and visualization agent",
  "protocol": "acp/1.0",
  "endpoints": {
    "runs": "/runs",
    "runs_sync": "/runs/sync",
    "runs_stream": "/runs/stream"
  },
  "input": {
    "type": "object",
    "properties": {
      "messages": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "role": {"type": "string", "enum": ["user", "assistant"]},
            "content": {
              "type": "array",
              "items": {
                "oneOf": [
                  {"type": "object", "properties": {"type": {"const": "text"}, "text": {"type": "string"}}},
                  {"type": "object", "properties": {"type": {"const": "image_url"}, "url": {"type": "string"}}},
                  {"type": "object", "properties": {"type": {"const": "file"}, "file_id": {"type": "string"}}}
                ]
              }
            }
          }
        }
      }
    }
  }
}
```

### Building an ACP-compatible agent

```python
# acp_agent.py
from fastapi import FastAPI, BackgroundTasks
from pydantic import BaseModel
from typing import Optional, Literal
import uuid, asyncio, json
from datetime import datetime

app = FastAPI()

runs: dict[str, dict] = {}

# ACP Message types
class ContentPart(BaseModel):
    type: Literal["text", "image_url", "file"]
    text: Optional[str] = None
    url: Optional[str] = None
    file_id: Optional[str] = None

class Message(BaseModel):
    role: Literal["user", "assistant"]
    content: list[ContentPart]

class RunRequest(BaseModel):
    messages: list[Message]
    session_id: Optional[str] = None

class RunStatus(BaseModel):
    run_id: str
    status: Literal["created", "running", "completed", "failed", "interrupted"]
    created_at: str
    completed_at: Optional[str] = None

# ACP Endpoints
@app.post("/runs")
async def create_run(request: RunRequest, background_tasks: BackgroundTasks):
    """Create an async run (ACP standard endpoint)."""
    run_id = str(uuid.uuid4())
    
    runs[run_id] = {
        "run_id": run_id,
        "status": "created",
        "created_at": datetime.now().isoformat(),
        "messages": [m.dict() for m in request.messages],
        "output": None
    }
    
    background_tasks.add_task(_process_run, run_id, request.messages)
    
    return {"run_id": run_id, "status": "created", "created_at": runs[run_id]["created_at"]}

@app.post("/runs/sync")
async def create_run_sync(request: RunRequest):
    """Create a run and wait for completion (ACP sync endpoint)."""
    run_id = str(uuid.uuid4())
    runs[run_id] = {
        "run_id": run_id,
        "status": "running",
        "created_at": datetime.now().isoformat(),
        "messages": [m.dict() for m in request.messages],
    }
    
    output = await _process_run_logic(request.messages)
    runs[run_id]["status"] = "completed"
    runs[run_id]["output"] = output
    
    return {
        "run_id": run_id,
        "status": "completed",
        "output": {
            "messages": [{
                "role": "assistant",
                "content": [{"type": "text", "text": output}]
            }]
        }
    }

@app.get("/runs/{run_id}")
async def get_run(run_id: str):
    """Get run status."""
    if run_id not in runs:
        return {"error": "Run not found"}, 404
    return runs[run_id]

async def _process_run(run_id: str, messages: list[Message]):
    runs[run_id]["status"] = "running"
    output = await _process_run_logic(messages)
    runs[run_id]["status"] = "completed"
    runs[run_id]["output"] = output
    runs[run_id]["completed_at"] = datetime.now().isoformat()

async def _process_run_logic(messages: list) -> str:
    from anthropic import Anthropic
    client = Anthropic()
    
    # Convert ACP messages to Anthropic format
    anthropic_messages = []
    for msg in messages:
        content = []
        for part in msg.content if hasattr(msg, 'content') else msg.get('content', []):
            part_type = part.type if hasattr(part, 'type') else part.get('type')
            if part_type == "text":
                text = part.text if hasattr(part, 'text') else part.get('text', '')
                content.append({"type": "text", "text": text})
            elif part_type == "image_url":
                url = part.url if hasattr(part, 'url') else part.get('url', '')
                content.append({
                    "type": "image",
                    "source": {"type": "url", "url": url}
                })
        
        role = msg.role if hasattr(msg, 'role') else msg.get('role', 'user')
        anthropic_messages.append({"role": role, "content": content})
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=2048,
        messages=anthropic_messages
    )
    
    return response.content[0].text
```

---

## 3.2 Protocol Comparison: When to Use What

```
┌─────────────────────────────────────────────────────────────────┐
│                    PROTOCOL DECISION TREE                        │
│                                                                  │
│  What are you connecting?                                        │
│                                                                  │
│  LLM → Tool/Data          ─────► MCP                            │
│  (filesystem, API, DB)                                           │
│                                                                  │
│  Agent → Agent            ──────────────┐                        │
│  (delegating tasks)                     │                        │
│                                         ▼                        │
│                           Google/Vertex ecosystem? → A2A         │
│                           IBM/enterprise system? → ACP           │
│                           Mixed/open? → Either (or build)        │
│                                                                  │
│  Agent ↔ Agent            ─────► A2A (bidirectional push)       │
│  (real-time collaboration)                                       │
│                                                                  │
│  Multi-step workflow      ─────► ACP (session-centric)          │
│  with state across turns                                         │
└─────────────────────────────────────────────────────────────────┘
```

### Comparison table

| Dimension | MCP | A2A | ACP |
|-----------|-----|-----|-----|
| **Purpose** | Agent↔Tool | Agent↔Agent | Agent workflow |
| **Transport** | stdio or SSE | HTTP/SSE | HTTP (sync/async) |
| **State** | Stateless | Task-stateful | Session-stateful |
| **Multimodal** | Tools only | Text first | Full multimodal |
| **Auth** | None built in | Bearer token | Enterprise (OAuth/SAML) |
| **Streaming** | Via SSE | Yes | Yes |
| **HITL** | No | Via input_required | Via interruption |
| **Discovery** | Tools list | Agent card | Manifest |
| **Backing** | Anthropic/Linux Fdn | Google/Linux Fdn | IBM/Linux Fdn |
| **Maturity** | GA | RC | RC |

---

## 3.3 Building a Protocol-Agnostic Gateway

In production, you don't want to lock your system to one protocol. Build a gateway that normalizes all three.

```python
# protocol_gateway.py
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import AsyncGenerator

@dataclass
class NormalizedMessage:
    """Internal representation that works for any protocol."""
    content: str
    role: str = "user"
    session_id: str = None
    metadata: dict = None

@dataclass
class NormalizedResponse:
    content: str
    task_id: str = None
    status: str = "completed"
    streaming: bool = False

class ProtocolAdapter(ABC):
    @abstractmethod
    async def send(self, message: NormalizedMessage) -> NormalizedResponse: ...
    
    @abstractmethod
    async def stream(self, message: NormalizedMessage) -> AsyncGenerator[str, None]: ...
    
    @abstractmethod
    async def get_capabilities(self) -> dict: ...

class MCPAdapter(ProtocolAdapter):
    def __init__(self, server_path: str):
        self.server_path = server_path
    
    async def send(self, message: NormalizedMessage) -> NormalizedResponse:
        # Use MCP client to call tool
        # (MCP doesn't have tasks — each call is immediate)
        result = await self._call_mcp_tool("process", {"input": message.content})
        return NormalizedResponse(content=result)
    
    async def stream(self, message: NormalizedMessage) -> AsyncGenerator[str, None]:
        # MCP doesn't natively stream — simulate it
        result = await self.send(message)
        yield result.content
    
    async def get_capabilities(self) -> dict:
        return {"type": "mcp", "stateless": True}
    
    async def _call_mcp_tool(self, tool: str, args: dict) -> str:
        # Implementation uses mcp library
        return f"MCP result for: {args['input']}"

class A2AAdapter(ProtocolAdapter):
    def __init__(self, agent_url: str, auth_token: str = None):
        self.client = A2AClient(agent_url, auth_token)
    
    async def send(self, message: NormalizedMessage) -> NormalizedResponse:
        task = await self.client.send_task(message.content)
        result = await self.client.wait_for_completion(task["id"])
        return NormalizedResponse(content=result, task_id=task["id"])
    
    async def stream(self, message: NormalizedMessage) -> AsyncGenerator[str, None]:
        async for chunk in self.client.stream_task(message.content):
            yield chunk
    
    async def get_capabilities(self) -> dict:
        return await self.client.get_agent_card()

class ACPAdapter(ProtocolAdapter):
    def __init__(self, agent_url: str):
        self.base_url = agent_url.rstrip('/')
    
    async def send(self, message: NormalizedMessage) -> NormalizedResponse:
        import httpx
        async with httpx.AsyncClient(timeout=120) as client:
            resp = await client.post(
                f"{self.base_url}/runs/sync",
                json={
                    "messages": [{
                        "role": "user",
                        "content": [{"type": "text", "text": message.content}]
                    }]
                }
            )
            data = resp.json()
            content = data["output"]["messages"][-1]["content"][0]["text"]
            return NormalizedResponse(content=content, task_id=data["run_id"])
    
    async def stream(self, message: NormalizedMessage) -> AsyncGenerator[str, None]:
        # ACP stream endpoint implementation
        yield "ACP streaming not implemented in this example"
    
    async def get_capabilities(self) -> dict:
        import httpx
        async with httpx.AsyncClient() as client:
            resp = await client.get(f"{self.base_url}/manifest")
            return resp.json()

class ProtocolGateway:
    """Routes requests to the right agent using the right protocol."""
    
    def __init__(self):
        self.adapters: dict[str, ProtocolAdapter] = {}
    
    def register(self, name: str, adapter: ProtocolAdapter):
        self.adapters[name] = adapter
    
    async def route(self, agent_name: str, message: str, stream: bool = False):
        if agent_name not in self.adapters:
            raise ValueError(f"No adapter for agent: {agent_name}")
        
        adapter = self.adapters[agent_name]
        normalized = NormalizedMessage(content=message)
        
        if stream:
            return adapter.stream(normalized)
        else:
            return await adapter.send(normalized)

# Usage
async def main():
    gateway = ProtocolGateway()
    
    # Register different agents with their protocols
    gateway.register("file-tools", MCPAdapter("./file_server.py"))
    gateway.register("research", A2AAdapter("http://research-agent:8000"))
    gateway.register("analysis", ACPAdapter("http://analysis-agent:8001"))
    
    # Use them through a unified interface
    result = await gateway.route("research", "What is quantum computing?")
    print(result.content)
```

---

## Key Insights

1. **The protocol wars aren't over** — MCP, A2A, and ACP may converge or one may win. Build adapters, not tight couplings.
2. **MCP wins for tools, A2A wins for agents** — in practice, most systems need both. Your orchestrator uses A2A to call specialist agents, each of which uses MCP to call tools.
3. **Enterprise means ACP** — if you're building for Fortune 500 clients, they will ask about SAML/OAuth/enterprise auth. ACP has this built in.
4. **Implement the gateway pattern** — never let your business logic depend on a specific protocol version. Always proxy through an adapter.

---

*Prev: [[02_A2A_MASTERY]] | Next: [[LAB_PROTOCOL_GATEWAY]]*
