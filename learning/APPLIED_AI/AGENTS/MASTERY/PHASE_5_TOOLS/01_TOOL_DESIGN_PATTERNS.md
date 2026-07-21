# Phase 5 — Tool Engineering: Design Patterns & Reliability

> **The core question**: Most developers define tools as afterthoughts. Masters design tools as APIs — with schema design, error contracts, idempotency, and observability built in. Bad tool design is the number one cause of agent failures in production.

---

## 5.1 Why Tool Design Matters More Than You Think

The LLM decides which tools to call and how to call them based entirely on:
1. The tool's **name**
2. The tool's **description**
3. The tool's **input schema**

A badly named, vaguely described tool with a sloppy schema gets called wrong 40% of the time. A well-designed tool gets called correctly 95%+ of the time.

```
Bad tool:                    Good tool:
─────────────────────────    ─────────────────────────────────────────
name: "search"               name: "web_search"
description: "Search"        description: "Search the web for current
schema: {query: string}       information. Returns top 5 results with
                              titles, URLs, and snippets. Use for:
                              current events, recent data, facts about
                              specific URLs, or anything that may have
                              changed since 2024."
                             schema: {
                               query: {
                                 type: "string",
                                 description: "Search query. Be specific.
                                   Include relevant context."
                               },
                               max_results: {
                                 type: "integer",
                                 default: 5,
                                 minimum: 1,
                                 maximum: 10
                               }
                             }
```

---

## 5.2 The 7 Laws of Tool Design

### Law 1: Name it like a function, not a feature
Good: `search_web`, `create_task`, `send_email`
Bad: `search`, `task`, `email`
The name should be a verb + noun. The LLM reads names.

### Law 2: Write the description for an LLM, not a human
Include:
- What it does (1 line)
- When to use it (explicit conditions)
- What it returns
- Limitations and failure modes

```python
{
    "name": "execute_python",
    "description": """Execute Python code in a sandboxed environment. 
    Returns stdout, stderr, and any exceptions.
    
    Use when: user asks to run code, perform calculations, process data.
    Do NOT use for: network requests (blocked), file system access (restricted).
    
    Returns: {stdout: str, stderr: str, error: str | null, exit_code: int}
    Timeout: 30 seconds maximum."""
}
```

### Law 3: Make inputs unambiguous
Every parameter should have a type, description, and example. Use enums for fixed sets.

```python
# Bad
{"date": {"type": "string"}}

# Good
{"date": {
    "type": "string",
    "description": "Date in ISO 8601 format",
    "pattern": "^\\d{4}-\\d{2}-\\d{2}$",
    "examples": ["2024-01-15", "2025-03-20"]
}}
```

### Law 4: Return structured data, not prose
```python
# Bad return
return "The temperature in London is 18 degrees Celsius and it's cloudy."

# Good return
return json.dumps({
    "city": "London",
    "temperature": 18,
    "unit": "celsius",
    "conditions": "cloudy",
    "humidity_pct": 75,
    "timestamp": "2025-05-12T14:30:00Z"
})
```

### Law 5: Every tool must handle errors gracefully
```python
def safe_tool_wrapper(tool_fn):
    """Wrap any tool to never raise exceptions — return errors instead."""
    async def wrapped(**kwargs):
        try:
            result = await tool_fn(**kwargs)
            return {"success": True, "data": result}
        except ValueError as e:
            return {"success": False, "error": f"Invalid input: {e}", "retryable": True}
        except TimeoutError:
            return {"success": False, "error": "Tool timed out", "retryable": True}
        except PermissionError as e:
            return {"success": False, "error": f"Permission denied: {e}", "retryable": False}
        except Exception as e:
            return {"success": False, "error": f"Unexpected error: {e}", "retryable": False}
    return wrapped
```

### Law 6: Make tools idempotent when possible
The agent may call a tool twice (retry after error). If the tool has side effects, idempotency prevents duplication.

```python
def send_email(to: str, subject: str, body: str, idempotency_key: str = None):
    """Send an email. Pass idempotency_key to prevent duplicate sends."""
    
    if idempotency_key:
        # Check if we've sent this before
        if _is_duplicate(idempotency_key):
            return {"success": True, "message": "Email already sent (idempotent)"}
        _record_send(idempotency_key)
    
    # Actually send the email
    _do_send(to, subject, body)
    return {"success": True, "message_id": generate_id()}
```

### Law 7: Add observability
Every tool call should be logged with: who called it, what args, what result, how long it took.

```python
import time, logging

logger = logging.getLogger("tools")

def observable_tool(name: str):
    def decorator(func):
        async def wrapper(**kwargs):
            start = time.time()
            logger.info(f"TOOL_CALL: {name} args={kwargs}")
            
            try:
                result = await func(**kwargs)
                elapsed = time.time() - start
                logger.info(f"TOOL_SUCCESS: {name} elapsed={elapsed:.2f}s")
                return result
            except Exception as e:
                elapsed = time.time() - start
                logger.error(f"TOOL_FAIL: {name} error={e} elapsed={elapsed:.2f}s")
                raise
        
        return wrapper
    return decorator

@observable_tool("web_search")
async def web_search(query: str, max_results: int = 5) -> dict:
    # implementation
    pass
```

---

## 5.3 Tool Reliability Patterns

### Retry with exponential backoff
```python
import asyncio

async def retry_tool(tool_fn, args: dict, max_retries: int = 3, base_delay: float = 1.0):
    """Retry a tool call with exponential backoff."""
    
    last_error = None
    for attempt in range(max_retries):
        try:
            result = await tool_fn(**args)
            if result.get("success", True):
                return result
            
            # Check if error is retryable
            if not result.get("retryable", True):
                return result  # Don't retry non-retryable errors
            
            last_error = result.get("error", "Unknown error")
        except Exception as e:
            last_error = str(e)
        
        if attempt < max_retries - 1:
            delay = base_delay * (2 ** attempt)
            await asyncio.sleep(delay)
    
    return {"success": False, "error": f"Failed after {max_retries} attempts: {last_error}"}
```

### Circuit breaker
```python
from datetime import datetime, timedelta

class CircuitBreaker:
    """Prevent cascading failures by stopping calls to a failing service."""
    
    def __init__(self, failure_threshold: int = 5, recovery_timeout_seconds: int = 60):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout_seconds
        self.failure_count = 0
        self.last_failure_time: datetime | None = None
        self.state = "closed"  # closed=normal, open=blocking, half-open=testing
    
    async def call(self, tool_fn, **kwargs):
        if self.state == "open":
            if datetime.now() - self.last_failure_time > timedelta(seconds=self.recovery_timeout):
                self.state = "half-open"
            else:
                raise Exception("Circuit breaker is OPEN — service unavailable")
        
        try:
            result = await tool_fn(**kwargs)
            
            if self.state == "half-open":
                self._reset()
            
            return result
        
        except Exception as e:
            self._record_failure()
            raise
    
    def _record_failure(self):
        self.failure_count += 1
        self.last_failure_time = datetime.now()
        
        if self.failure_count >= self.failure_threshold:
            self.state = "open"
    
    def _reset(self):
        self.failure_count = 0
        self.state = "closed"
        self.last_failure_time = None
```

---

## 5.4 Tool Composition Patterns

### Pipeline tools
```python
class ToolPipeline:
    """Chain tools so output of one becomes input of next."""
    
    def __init__(self, tools: list[tuple[str, dict]]):
        """
        tools: list of (tool_name, static_args) tuples
        Dynamic args come from previous tool output
        """
        self.tools = tools
    
    async def execute(self, initial_input: dict) -> dict:
        current = initial_input
        
        for tool_name, static_args in self.tools:
            merged_args = {**static_args, **current}
            result = await self._call_tool(tool_name, merged_args)
            
            if not result.get("success", True):
                return result  # Fail fast
            
            current = result.get("data", result)
        
        return current

# Usage: search → read → summarize pipeline
pipeline = ToolPipeline([
    ("web_search", {"max_results": 3}),
    ("read_url", {}),
    ("summarize", {"max_length": 200})
])
result = await pipeline.execute({"query": "latest AI breakthroughs"})
```

### Fan-out/fan-in (parallel tools)
```python
async def parallel_search(queries: list[str]) -> list[dict]:
    """Run multiple searches simultaneously."""
    tasks = [web_search(q) for q in queries]
    results = await asyncio.gather(*tasks, return_exceptions=True)
    
    # Filter out errors
    return [r for r in results if not isinstance(r, Exception)]
```

---

## 5.5 Building a Production Tool Registry

```python
from functools import wraps
from typing import Callable, Any

class ToolRegistry:
    def __init__(self):
        self._tools: dict[str, dict] = {}
    
    def register(self, name: str, description: str, input_schema: dict):
        """Decorator to register a function as a tool."""
        def decorator(func: Callable) -> Callable:
            circuit_breaker = CircuitBreaker()
            
            @wraps(func)
            async def wrapper(**kwargs):
                return await circuit_breaker.call(
                    retry_tool, func, kwargs
                )
            
            self._tools[name] = {
                "function": wrapper,
                "schema": {
                    "name": name,
                    "description": description,
                    "input_schema": {"type": "object", **input_schema}
                }
            }
            
            return wrapper
        return decorator
    
    def get_anthropic_tools(self) -> list[dict]:
        """Return tools in Anthropic API format."""
        return [t["schema"] for t in self._tools.values()]
    
    async def dispatch(self, name: str, args: dict) -> Any:
        """Execute a tool by name."""
        if name not in self._tools:
            return {"success": False, "error": f"Unknown tool: {name}"}
        
        return await self._tools[name]["function"](**args)

# Usage
registry = ToolRegistry()

@registry.register(
    name="web_search",
    description="Search the web for current information. Returns top 5 results.",
    input_schema={
        "properties": {
            "query": {"type": "string", "description": "Search query"},
            "max_results": {"type": "integer", "default": 5}
        },
        "required": ["query"]
    }
)
async def web_search(query: str, max_results: int = 5) -> dict:
    # Real implementation using Tavily or SerpAPI
    return {"results": [{"title": "Result", "url": "https://...", "snippet": "..."}]}

@registry.register(
    name="execute_code",
    description="Execute Python code. Returns stdout and stderr.",
    input_schema={
        "properties": {
            "code": {"type": "string", "description": "Python code to execute"}
        },
        "required": ["code"]
    }
)
async def execute_code(code: str) -> dict:
    import subprocess, sys
    result = subprocess.run(
        [sys.executable, "-c", code],
        capture_output=True, text=True, timeout=30
    )
    return {
        "stdout": result.stdout,
        "stderr": result.stderr,
        "exit_code": result.returncode
    }
```

---

## Key Insights

1. **Most agent failures are tool failures, not LLM failures** — invest 50% of your engineering time on tools
2. **Schema documentation is code** — the LLM reads it at runtime. Write it with the same care as inline docs in an API
3. **Test tools independently from the agent** — unit test every tool. An agent test that fails could be an LLM reasoning problem OR a tool problem. Separate them.
4. **Tools should never crash the agent loop** — always return errors as data, not exceptions
5. **The best tool is the one the LLM calls correctly the first time** — invest in clarity before investing in features

---

*Prev: [[../PHASE_4_MEMORY/01_MEMORY_SYSTEMS_DEEP]] | Next: [[../PHASE_6_EVALUATION/01_AGENT_EVALS]]*
