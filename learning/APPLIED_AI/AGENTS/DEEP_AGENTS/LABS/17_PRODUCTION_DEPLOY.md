# Lab 17 — Production Deployment

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[16_CLI_AND_MCP]] | Next: [[18_ACP_AND_FRONTEND]]

---

## What You'll Build

A production deployment of the market intelligence agent with:
- Multi-tenant user isolation
- Rate limiting to prevent budget exhaustion
- Persistent user memory scoped to identity
- LangSmith observability
- Error handling and retry middleware

---

## Why Deployment Is Different from Development

In development: you're the only user, errors are educational, no cost pressure.

In production:
- Multiple users must not see each other's data (identity + namespace isolation)
- A single bad user prompt can exhaust your budget (rate limiting)
- Network errors happen (retry middleware)
- You need to know what went wrong (observability)
- Security matters (PII handling, audit logs)

---

## Deployment Path: `deepagents deploy`

The fastest path to production is LangSmith Deployments:

```bash
# Install CLI
uv tool install deepagents-cli

# Initialize project
deepagents deploy init

# Creates:
# deepagents.toml       — agent configuration
# AGENTS.md             — system memory
# .env                  — API keys
# mcp.json              — MCP server config
# skills/               — Agent Skills directory
```

---

## Project Configuration: `deepagents.toml`

```toml
# deepagents.toml

[agent]
name = "market-intelligence"
# Optional: models, sandbox, etc.

[sandbox]
# Code execution environment
provider = "modal"          # or "daytona", "runloop", "langsmith"
image = "python:3.11-slim"

# Environment variables injected into sandbox (NOT secrets)
[sandbox.env]
PYTHONPATH = "/workspace"
```

---

## Deployed Endpoints (Auto-Provisioned)

`deepagents deploy` provisions these API endpoints automatically:

```
POST /runs              — Start an agent run
GET  /runs/{id}         — Check run status
POST /runs/stream       — Start run with streaming
POST /threads           — Create a conversation thread
GET  /threads/{id}      — Get thread history
POST /interrupts/{id}   — Respond to HITL interrupt
GET  /mcp               — MCP endpoint (agent as tool)
POST /a2a               — Agent-to-Agent protocol
```

---

## Multi-Tenancy: The 3-Layer Pattern

### Layer 1: Authentication

```python
from langsmith import Client

# Verify user identity on every request
# (example using JWT validation)
def authenticate_request(request) -> str:
    token = request.headers.get("Authorization", "").removeprefix("Bearer ")
    payload = verify_jwt(token)          # your JWT library
    return payload["sub"]               # user ID
```

### Layer 2: Authorization (Tag + Filter)

```python
# LangSmith authorization handlers
# (configured in deepagents.toml or Python config)

def on_thread_create(user_id: str, thread_id: str):
    """Tag new threads with owner."""
    return {"metadata": {"owner_id": user_id}}

def on_thread_list(user_id: str):
    """Users can only see their own threads."""
    return {"metadata": {"owner_id": user_id}}  # filter criteria
```

### Layer 3: Data Isolation (Namespace)

```python
# backend.py
from deepagents.backends import CompositeBackend, StoreBackend, StateBackend
from langgraph.store.postgres import PostgresStore

store = PostgresStore(conn_string=os.environ["POSTGRES_URL"])

def get_backend():
    return CompositeBackend(
        routes={
            "/memories/**": StoreBackend(
                store=store,
                namespace=lambda rt: (rt.server_info.user.identity,),  # isolated per user
            ),
            "/research/**": StoreBackend(
                store=store,
                namespace=("shared",),  # shared read, but write-protected by permissions
            ),
            "/**": StateBackend(),
        }
    )
```

---

## Rate Limiting: Prevent Budget Exhaustion

Without rate limits, one misbehaving prompt can run 500 tool calls and exhaust your monthly budget.

```python
from deepagents.middleware import wrap_tool_call, wrap_model_call

# Per-run tool call limit
MAX_TOOL_CALLS_PER_RUN = 200
tool_call_count = {}  # per-thread counter

@wrap_tool_call
def rate_limit_tools(call_tool, tool_name, tool_args, config):
    thread_id = config.get("configurable", {}).get("thread_id", "default")
    
    count = tool_call_count.get(thread_id, 0)
    if count >= MAX_TOOL_CALLS_PER_RUN:
        raise Exception(
            f"Tool call limit ({MAX_TOOL_CALLS_PER_RUN}) reached for this run. "
            "Please start a new conversation."
        )
    
    tool_call_count[thread_id] = count + 1
    return call_tool(tool_name=tool_name, tool_args=tool_args, config=config)

# Per-run model call limit (more aggressive cost guard)
MAX_MODEL_CALLS_PER_RUN = 50
model_call_count = {}

@wrap_model_call
def rate_limit_models(call_model, messages, tools, config):
    thread_id = config.get("configurable", {}).get("thread_id", "default")
    
    count = model_call_count.get(thread_id, 0)
    if count >= MAX_MODEL_CALLS_PER_RUN:
        raise Exception("Model call limit reached. Please start a new conversation.")
    
    model_call_count[thread_id] = count + 1
    return call_model(messages=messages, tools=tools, config=config)

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[web_search],
    middleware=[rate_limit_tools, rate_limit_models],
)
```

---

## Error Handling Middleware

### Retry for Transient Failures

```python
import time
from deepagents.middleware import wrap_tool_call

@wrap_tool_call
def retry_middleware(call_tool, tool_name, tool_args, config):
    """Retry transient failures with exponential backoff."""
    max_retries = 3
    base_delay = 1.0
    
    for attempt in range(max_retries + 1):
        try:
            return call_tool(tool_name=tool_name, tool_args=tool_args, config=config)
        except Exception as e:
            error_msg = str(e)
            
            # Don't retry on permanent failures
            if any(phrase in error_msg for phrase in ["permission denied", "not found", "invalid"]):
                raise
            
            if attempt == max_retries:
                raise
            
            delay = base_delay * (2 ** attempt)
            time.sleep(delay)
```

### Fallback Model on Provider Outage

```python
@wrap_model_call
def fallback_model_middleware(call_model, messages, tools, config):
    """Fall back to OpenAI if Anthropic is down."""
    try:
        return call_model(messages=messages, tools=tools, config=config)
    except Exception as e:
        if "anthropic" in str(e).lower() or "503" in str(e):
            # Switch to OpenAI as fallback
            from langchain_openai import ChatOpenAI
            fallback = ChatOpenAI(model="gpt-5.4")
            return call_model(fallback, messages, tools, config)
        raise
```

---

## PII Handling

```python
import re
from deepagents.middleware import wrap_tool_call, wrap_model_call

PII_PATTERNS = [
    (r'\b\d{3}-\d{2}-\d{4}\b', '[SSN]'),          # Social Security
    (r'\b\d{4}[- ]?\d{4}[- ]?\d{4}[- ]?\d{4}\b', '[CARD]'),  # Credit card
    (r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b', '[EMAIL]'),
]

def redact_pii(text: str) -> str:
    for pattern, replacement in PII_PATTERNS:
        text = re.sub(pattern, replacement, text)
    return text

@wrap_model_call
def pii_middleware(call_model, messages, tools, config):
    """Redact PII from messages before sending to LLM."""
    clean_messages = []
    for msg in messages:
        if hasattr(msg, 'content') and isinstance(msg.content, str):
            msg = msg.copy(update={"content": redact_pii(msg.content)})
        clean_messages.append(msg)
    return call_model(messages=clean_messages, tools=tools, config=config)
```

---

## Observability: LangSmith Integration

```bash
# .env
LANGSMITH_API_KEY=ls__...
LANGSMITH_TRACING=true
LANGSMITH_PROJECT=market-intelligence-prod
```

LangSmith traces capture:
- Every model call (input/output, token counts, latency)
- Every tool call (args, results, duration)
- Subagent spans (nested under parent run)
- Error traces with full context

**Key metrics to monitor**:

| Metric | Alert Threshold | Why |
|--------|----------------|-----|
| p95 latency | >30 seconds | User experience |
| Tool calls per run | >150 | Runaway agent |
| Context utilization | >90% | Approaching cliff |
| Error rate | >5% | Reliability issue |
| Cost per run | 3× baseline | Inefficient prompting |

---

## Production Checklist

```
Before first user:
  [ ] Checkpointer configured (Postgres or Redis, not MemorySaver)
  [ ] Rate limits set (tool calls and model calls per run)
  [ ] Authentication middleware registered
  [ ] Thread ownership tagging configured
  [ ] User namespace isolation in StoreBackend
  [ ] Retry middleware on all external tool calls
  [ ] LangSmith tracing enabled
  [ ] PII middleware if handling personal data
  [ ] Sandbox configured (not LocalShellBackend) if code execution needed

Operational:
  [ ] Alerts on p95 latency, error rate, cost
  [ ] Weekly review of LangSmith traces for anomalies
  [ ] Rate limit thresholds tuned based on actual usage
  [ ] Memory cleanup job for stale user namespaces
```

---

## Exercise

Take your market intelligence agent and make it production-ready:

1. Add `rate_limit_tools` and `rate_limit_models` middleware
2. Add `retry_middleware` with exponential backoff
3. Configure user-scoped memory with `StoreBackend`
4. Enable LangSmith tracing
5. Run 3 parallel sessions with different thread IDs — verify they don't share data

---

## Next

→ [[18_ACP_AND_FRONTEND]] — Integrate with editors via ACP, and build React streaming UIs
