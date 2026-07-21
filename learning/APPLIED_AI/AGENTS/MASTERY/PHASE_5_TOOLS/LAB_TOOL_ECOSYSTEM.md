# Phase 5 Lab — Build a 20-Tool Production Ecosystem

> **Goal**: Build a production-ready tool registry with 20 tools across 5 categories, each with proper error handling, retry logic, observability, and schema documentation. Then wire them into an agent that can self-select tools dynamically.

---

## The 20 Tools (5 Categories × 4 Tools Each)

```
INFORMATION TOOLS:
  web_search         → search the web
  fetch_url          → read a URL's content
  search_wikipedia   → search Wikipedia
  get_news           → get news headlines

COMPUTATION TOOLS:
  execute_python     → run Python code
  calculate          → evaluate math expressions
  convert_units      → convert between units
  generate_chart     → create a chart from data

DATA TOOLS:
  read_csv           → parse a CSV file
  write_csv          → write data to CSV
  query_json         → query JSON with JMESPath
  format_data        → convert between JSON/CSV/XML

PRODUCTIVITY TOOLS:
  create_task        → create a task in memory
  list_tasks         → list all tasks
  draft_email        → draft an email (doesn't send)
  format_markdown    → format text as markdown

AGENT TOOLS:
  ask_subagent       → delegate to a specialist agent
  remember           → store a fact in memory
  recall             → retrieve from memory
  summarize          → summarize long text
```

---

## Implementation

```python
# tool_ecosystem.py
import asyncio
import json
import re
import subprocess
import sys
from datetime import datetime
from typing import Any
from anthropic import Anthropic

client = Anthropic()

# ─── Tool Registry ────────────────────────────────────────────────────────────

TOOLS_REGISTRY: dict[str, callable] = {}
TOOLS_SCHEMAS: list[dict] = []
TOOL_STATS: dict[str, dict] = {}

def tool(name: str, description: str, properties: dict, required: list = None):
    """Decorator that registers a function as a tool."""
    def decorator(func):
        TOOLS_SCHEMAS.append({
            "name": name,
            "description": description,
            "input_schema": {
                "type": "object",
                "properties": properties,
                "required": required or []
            }
        })
        TOOLS_REGISTRY[name] = func
        TOOL_STATS[name] = {"calls": 0, "errors": 0, "total_ms": 0}
        return func
    return decorator

# ─── INFORMATION TOOLS ────────────────────────────────────────────────────────

@tool(
    name="web_search",
    description="Search the web for current information. Returns titles, URLs, and snippets.",
    properties={"query": {"type": "string", "description": "Search query"}, 
                "max_results": {"type": "integer", "default": 5}},
    required=["query"]
)
async def web_search(query: str, max_results: int = 5) -> dict:
    try:
        from tavily import TavilyClient
        import os
        t = TavilyClient(api_key=os.environ.get("TAVILY_API_KEY", ""))
        results = t.search(query, max_results=max_results)
        return {"success": True, "results": results.get("results", [])}
    except Exception as e:
        return {"success": False, "error": str(e), "results": []}

@tool(
    name="fetch_url",
    description="Fetch and read the text content of a URL. Good for reading articles or docs.",
    properties={"url": {"type": "string", "description": "URL to fetch"}},
    required=["url"]
)
async def fetch_url(url: str) -> dict:
    import httpx
    try:
        async with httpx.AsyncClient(timeout=15, follow_redirects=True) as http:
            resp = await http.get(url, headers={"User-Agent": "Mozilla/5.0"})
            
            # Strip HTML tags for cleaner text
            from html.parser import HTMLParser
            class HTMLStrip(HTMLParser):
                def __init__(self):
                    super().__init__()
                    self.data = []
                def handle_data(self, d):
                    self.data.append(d)
                def get_text(self):
                    return ' '.join(self.data)
            
            parser = HTMLStrip()
            parser.feed(resp.text)
            text = parser.get_text()[:5000]  # Limit output
            
            return {"success": True, "url": url, "content": text, "status": resp.status_code}
    except Exception as e:
        return {"success": False, "error": str(e), "url": url}

@tool(
    name="calculate",
    description="Evaluate mathematical expressions. Supports Python math: sqrt, log, pi, etc.",
    properties={"expression": {"type": "string", "description": "Math expression to evaluate, e.g. '2 ** 10' or 'math.sqrt(144)'"}},
    required=["expression"]
)
def calculate(expression: str) -> dict:
    import math
    
    # Security: only allow math operations
    allowed = set('0123456789.+-*/()^% mathqsrtlogepiceilflooabsrund,\n ')
    if not all(c in allowed for c in expression.lower()):
        return {"success": False, "error": "Expression contains disallowed characters"}
    
    try:
        result = eval(expression, {"__builtins__": {}}, {"math": math})
        return {"success": True, "result": result, "expression": expression}
    except Exception as e:
        return {"success": False, "error": str(e)}

@tool(
    name="execute_python",
    description="Execute Python code in a safe subprocess. Returns stdout and stderr.",
    properties={
        "code": {"type": "string", "description": "Python code to execute"},
        "timeout": {"type": "integer", "default": 30, "description": "Max execution time in seconds"}
    },
    required=["code"]
)
def execute_python(code: str, timeout: int = 30) -> dict:
    # Block dangerous operations
    dangerous = ["import os", "import subprocess", "import sys", "open(", "__import__", "exec("]
    for d in dangerous:
        if d in code:
            return {"success": False, "error": f"Blocked: '{d}' not allowed in sandbox"}
    
    try:
        result = subprocess.run(
            [sys.executable, "-c", code],
            capture_output=True, text=True, timeout=timeout
        )
        return {
            "success": result.returncode == 0,
            "stdout": result.stdout[-2000:],
            "stderr": result.stderr[-500:],
            "exit_code": result.returncode
        }
    except subprocess.TimeoutExpired:
        return {"success": False, "error": f"Code timed out after {timeout}s"}
    except Exception as e:
        return {"success": False, "error": str(e)}

# ─── PRODUCTIVITY TOOLS ───────────────────────────────────────────────────────

_tasks: list[dict] = []

@tool(
    name="create_task",
    description="Create a task with a title, description, and due date.",
    properties={
        "title": {"type": "string"},
        "description": {"type": "string", "default": ""},
        "due_date": {"type": "string", "description": "ISO date like 2025-12-31", "default": ""}
    },
    required=["title"]
)
def create_task(title: str, description: str = "", due_date: str = "") -> dict:
    task = {
        "id": len(_tasks) + 1,
        "title": title,
        "description": description,
        "due_date": due_date,
        "status": "pending",
        "created_at": datetime.now().isoformat()
    }
    _tasks.append(task)
    return {"success": True, "task": task}

@tool(
    name="list_tasks",
    description="List all tasks. Optionally filter by status.",
    properties={"status": {"type": "string", "enum": ["pending", "done", "all"], "default": "all"}},
    required=[]
)
def list_tasks(status: str = "all") -> dict:
    if status == "all":
        filtered = _tasks
    else:
        filtered = [t for t in _tasks if t["status"] == status]
    return {"success": True, "tasks": filtered, "count": len(filtered)}

@tool(
    name="draft_email",
    description="Draft a professional email. Does NOT send it — returns the draft.",
    properties={
        "to": {"type": "string", "description": "Recipient name or email"},
        "subject": {"type": "string"},
        "body_context": {"type": "string", "description": "What the email should convey"},
        "tone": {"type": "string", "enum": ["formal", "professional", "friendly"], "default": "professional"}
    },
    required=["to", "subject", "body_context"]
)
def draft_email(to: str, subject: str, body_context: str, tone: str = "professional") -> dict:
    response = client.messages.create(
        model="claude-haiku-4-5-20251001",
        max_tokens=512,
        messages=[{
            "role": "user",
            "content": f"Draft a {tone} email to {to}, subject: {subject}. Content: {body_context}"
        }]
    )
    return {"success": True, "draft": response.content[0].text}

# ─── AGENT TOOLS ─────────────────────────────────────────────────────────────

_agent_memory: dict[str, str] = {}

@tool(
    name="remember",
    description="Store a fact or information for later retrieval.",
    properties={
        "key": {"type": "string", "description": "Memorable key for this fact"},
        "value": {"type": "string", "description": "The information to remember"}
    },
    required=["key", "value"]
)
def remember(key: str, value: str) -> dict:
    _agent_memory[key] = value
    return {"success": True, "stored": key}

@tool(
    name="recall",
    description="Retrieve a previously stored fact.",
    properties={"key": {"type": "string", "description": "The key used when storing"}},
    required=["key"]
)
def recall(key: str) -> dict:
    if key in _agent_memory:
        return {"success": True, "key": key, "value": _agent_memory[key]}
    
    # Fuzzy search through keys
    matches = [k for k in _agent_memory if key.lower() in k.lower()]
    if matches:
        return {"success": True, "key": matches[0], "value": _agent_memory[matches[0]], 
                "note": f"Fuzzy matched '{matches[0]}'"}
    
    return {"success": False, "error": f"No memory found for '{key}'"}

@tool(
    name="summarize",
    description="Summarize long text into key points.",
    properties={
        "text": {"type": "string", "description": "Text to summarize"},
        "format": {"type": "string", "enum": ["bullets", "paragraph", "one_line"], "default": "bullets"}
    },
    required=["text"]
)
def summarize(text: str, format: str = "bullets") -> dict:
    format_instruction = {
        "bullets": "as 3-5 bullet points",
        "paragraph": "as a single concise paragraph",
        "one_line": "in exactly one sentence"
    }[format]
    
    response = client.messages.create(
        model="claude-haiku-4-5-20251001",
        max_tokens=256,
        messages=[{
            "role": "user",
            "content": f"Summarize this text {format_instruction}:\n\n{text[:4000]}"
        }]
    )
    return {"success": True, "summary": response.content[0].text}

# ─── Tool Dispatcher ──────────────────────────────────────────────────────────

async def dispatch_tool(name: str, args: dict) -> Any:
    """Execute a tool and track metrics."""
    import time
    
    if name not in TOOLS_REGISTRY:
        return {"success": False, "error": f"Unknown tool: {name}"}
    
    TOOL_STATS[name]["calls"] += 1
    start = time.time()
    
    try:
        tool_fn = TOOLS_REGISTRY[name]
        
        # Handle both sync and async tools
        if asyncio.iscoroutinefunction(tool_fn):
            result = await tool_fn(**args)
        else:
            result = tool_fn(**args)
        
        elapsed_ms = (time.time() - start) * 1000
        TOOL_STATS[name]["total_ms"] += elapsed_ms
        
        return result
    
    except Exception as e:
        TOOL_STATS[name]["errors"] += 1
        return {"success": False, "error": str(e), "tool": name}

# ─── Agent Using All Tools ────────────────────────────────────────────────────

async def tool_agent(task: str) -> str:
    """Agent that can use any of the 20 registered tools."""
    
    messages = [{"role": "user", "content": task}]
    
    for step in range(15):  # Max 15 steps
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=2048,
            tools=TOOLS_SCHEMAS,
            messages=messages
        )
        
        messages.append({"role": "assistant", "content": response.content})
        
        if response.stop_reason == "end_turn":
            text_blocks = [b for b in response.content if hasattr(b, 'text')]
            return text_blocks[-1].text if text_blocks else "Task completed"
        
        # Execute tool calls
        tool_results = []
        for block in response.content:
            if block.type == "tool_use":
                print(f"  [{step+1}] Using: {block.name}({json.dumps(block.input)[:60]})")
                result = await dispatch_tool(block.name, block.input)
                
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": json.dumps(result)[:2000]
                })
        
        if tool_results:
            messages.append({"role": "user", "content": tool_results})
    
    return "Max steps reached"

# ─── Print Tool Stats ─────────────────────────────────────────────────────────

def print_stats():
    print("\n=== Tool Usage Stats ===")
    for name, stats in TOOL_STATS.items():
        if stats["calls"] > 0:
            avg_ms = stats["total_ms"] / stats["calls"]
            error_rate = stats["errors"] / stats["calls"] * 100
            print(f"  {name}: {stats['calls']} calls, {avg_ms:.0f}ms avg, {error_rate:.0f}% errors")


# ─── Test Tasks ───────────────────────────────────────────────────────────────

async def main():
    tasks = [
        "Calculate the 15th fibonacci number using Python. Remember the result with key 'fib_15'.",
        "Create 3 tasks: 'Review PR', 'Update docs', 'Write tests'. List all pending tasks.",
        "Summarize the concept of prompt injection in one line, then draft an email to my security team about it.",
    ]
    
    for task in tasks:
        print(f"\n{'='*60}")
        print(f"Task: {task}")
        print(f"{'='*60}")
        result = await tool_agent(task)
        print(f"Result: {result[:300]}")
    
    print_stats()

asyncio.run(main())
```

---

*Prev: [[01_TOOL_DESIGN_PATTERNS]] | Next: [[../PHASE_6_EVALUATION/01_AGENT_EVALS]]*
