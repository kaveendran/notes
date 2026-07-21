# Lab 02 — Models, Tools, System Prompts, Middleware

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[01_FIRST_AGENT]] | Next: [[03_BACKENDS]]

---

## What You'll Build

Extend the market intelligence agent with:
- Dynamic model selection (different models for different tasks)
- Structured tool output (not raw JSON strings)
- A system prompt that actually shapes agent behavior
- Custom middleware that logs every tool call

---

## Why This Matters

In Lab 01 you took the defaults. Real systems need:
- **Different models** for different cost/quality tradeoffs (Claude for synthesis, Haiku for data extraction)
- **Tools that return rich types** not just strings, so the model can reason about structure
- **System prompts that actually constrain behavior** — a generic prompt produces generic agents
- **Middleware** to intercept tool calls for logging, validation, rate limiting

The customization layer is where you build the moat.

---

## Model Configuration

### Format: `provider:model-name`

```python
# Anthropic
agent = create_deep_agent(model="anthropic:claude-sonnet-4-6")

# OpenAI
agent = create_deep_agent(model="openai:gpt-5.4")

# Google
agent = create_deep_agent(model="google_genai:gemini-2.5-pro")

# Default if omitted
# "anthropic:claude-sonnet-4-6"
```

### Using Initialized Model Instances (For Custom Params)

Use this when you need model-level config like `thinking_budget`, `temperature`, `max_retries`:

```python
from langchain_anthropic import ChatAnthropic

model = ChatAnthropic(
    model="claude-sonnet-4-6",
    temperature=0,
    max_retries=6,          # auto-retries on rate limits/errors
    timeout=120,            # seconds
)

agent = create_deep_agent(model=model)
```

### Runtime Model Switching via Middleware

Real use case: use an expensive model for synthesis, cheap model for extraction.

```python
from deepagents import create_deep_agent
from deepagents.middleware import wrap_model_call

@wrap_model_call
def model_selector_middleware(call_model, messages, tools, config):
    """Use fast model for extraction tasks, full model for synthesis."""
    # Check last user message for task type hint
    last_msg = messages[-1].content if messages else ""
    
    if "extract" in last_msg.lower() or "parse" in last_msg.lower():
        # Swap to cheaper model at runtime
        from langchain_anthropic import ChatAnthropic
        cheap_model = ChatAnthropic(model="claude-haiku-4-5-20251001")
        return call_model(cheap_model, messages, tools, config)
    
    return call_model(messages=messages, tools=tools, config=config)

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    middleware=[model_selector_middleware],
)
```

**Key insight**: `@wrap_model_call` lets you inject logic before/after every LLM call without rebuilding the agent.

---

## Tools — Design Patterns

### Pattern 1: Rich Return Types (Preferred)

Return structured data the model can reason about:

```python
from typing import TypedDict, List

class CompanyProfile(TypedDict):
    name: str
    founded: int
    valuation_usd_billions: float
    key_products: List[str]
    recent_news: List[str]

def get_company_profile(company_name: str) -> CompanyProfile:
    """Retrieve structured company profile data.
    
    Returns a structured profile with founding year, valuation,
    key products, and recent news items.
    """
    # ... actual implementation
    return CompanyProfile(
        name=company_name,
        founded=2010,
        valuation_usd_billions=95.0,
        key_products=["Stripe Payments", "Stripe Billing", "Stripe Connect"],
        recent_news=["Raised Series I at $65B valuation", "Launched Stripe Tax globally"],
    )
```

### Pattern 2: Tool Docstrings Are the Model's Only Documentation

The model reads **only** the docstring and type hints to understand a tool. Write them carefully:

```python
# Bad — model doesn't know when or how to use this
def search(q):
    ...

# Good — model understands purpose, parameters, and expected output
def search_competitors(
    company_name: str,
    market_segment: str = "all",
    max_results: int = 5
) -> str:
    """Find competitors of a company in a specific market segment.
    
    Use this when you need to understand competitive landscape.
    Returns a list of competitor names with brief descriptions.
    
    Args:
        company_name: The company to find competitors for
        market_segment: Filter by segment ('payments', 'billing', 'all')
        max_results: Maximum number of competitors to return
    """
    ...
```

### Pattern 3: Minimal Tool Surface

**Every extra tool you add costs you context budget and increases selection errors.**

```python
# Bad: 10 granular tools
tools = [
    search_google, search_bing, search_tavily,
    get_linkedin, get_crunchbase, get_twitter,
    parse_html, extract_text, clean_content,
    format_markdown
]

# Good: 3 composites that the agent actually needs
tools = [
    web_search,         # searches + returns clean content
    get_company_data,   # crunchbase + linkedin combined
    analyze_sentiment,  # specialized NLP tool
]
```

**Rule**: Start with the fewest tools that could work. Add only when agent demonstrably fails.

---

## System Prompt — What Actually Works

### Built-in System Prompt (Always Present)

Deep Agents injects its own system prompt with instructions for:
- How to use the planning tool
- How to use the virtual filesystem
- When to spawn subagents
- How to manage context

**Your custom prompt is PREPENDED to this built-in prompt.**

### High-Signal vs Low-Signal Prompts

```python
# Low signal — vague, model fills in gaps with generic behavior
system_prompt = "You are a helpful research assistant."

# High signal — defines persona, domain, output format, constraints
system_prompt = """
You are a senior equity research analyst at a hedge fund.

DOMAIN: B2B SaaS and fintech companies.

RESEARCH STANDARDS:
- Always cite your sources inline with [source: URL]  
- Flag anything you cannot verify as [UNVERIFIED]
- Use financial terminology precisely (ARR not "revenue", NRR not "retention")

OUTPUT FORMAT:
Every research report must include:
1. Company Overview (2-3 sentences)
2. Business Model (how they make money)
3. Competitive Position (moat analysis)
4. Key Risks (3-5 bullet points)
5. Recent Developments (last 90 days only)

CONSTRAINTS:
- Never speculate about private valuations without data
- Do not include information older than 2 years
"""
```

**The system prompt defines what KIND of agent this is. Invest in it.**

---

## Middleware — Intercepting Tool Calls

### When to Use Middleware vs Tools

| Use middleware when... | Use a tool when... |
|------------------------|-------------------|
| You want to modify ALL tool calls | You want to add a specific capability |
| You're adding cross-cutting concerns (logging, validation) | The agent should decide when to call it |
| You need to modify tool arguments before execution | |
| You need to post-process all tool results | |

### Custom Middleware Pattern

```python
from deepagents.middleware import wrap_tool_call
import time
import logging

logger = logging.getLogger("agent.tools")

@wrap_tool_call
def audit_middleware(call_tool, tool_name, tool_args, config):
    """Log all tool calls with timing for observability."""
    start = time.time()
    logger.info(f"TOOL_START | {tool_name} | args={tool_args}")
    
    try:
        result = call_tool(tool_name=tool_name, tool_args=tool_args, config=config)
        elapsed = time.time() - start
        logger.info(f"TOOL_END | {tool_name} | elapsed={elapsed:.2f}s | success=True")
        return result
    except Exception as e:
        elapsed = time.time() - start
        logger.error(f"TOOL_ERROR | {tool_name} | elapsed={elapsed:.2f}s | error={e}")
        raise

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[web_search],
    middleware=[audit_middleware],
)
```

### Critical: No Mutable State in Middleware

```python
# WRONG — mutable state causes race conditions with concurrent agents
call_count = 0  # ← shared mutable state

@wrap_tool_call
def bad_middleware(call_tool, tool_name, tool_args, config):
    global call_count
    call_count += 1  # ← RACE CONDITION
    return call_tool(...)

# RIGHT — store state in graph state via config
@wrap_tool_call
def safe_middleware(call_tool, tool_name, tool_args, config):
    # Read from config.configurable or don't maintain state at all
    thread_id = config.get("configurable", {}).get("thread_id")
    # Log per-thread state to external system if needed
    return call_tool(...)
```

---

## Structured Output

For use cases where you need a validated schema back:

```python
from pydantic import BaseModel
from typing import List

class CompanyReport(BaseModel):
    company_name: str
    executive_summary: str
    moat_score: int  # 1-10
    key_risks: List[str]
    recommendation: str  # "buy", "hold", "sell"

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[web_search],
    response_format=CompanyReport,  # validated Pydantic output
)

result = agent.invoke({"messages": [...]})

# Access validated structured output
report: CompanyReport = result["structured_response"]
print(report.moat_score)
print(report.recommendation)
```

---

## Connection Resilience (Built-In)

LangChain models auto-retry with exponential backoff. Default: 6 retries for:
- Network errors
- Rate limits (429)
- Server errors (5xx)

Customize if you're hitting rate limits frequently:

```python
from langchain_anthropic import ChatAnthropic

model = ChatAnthropic(
    model="claude-sonnet-4-6",
    max_retries=10,    # more retries for flaky networks
    timeout=60,        # shorter timeout to fail fast
)
```

---

## Exercise

Extend your Lab 01 agent:

1. Add a `get_financial_data` tool that returns a TypedDict with revenue, growth_rate, funding
2. Write a system prompt that produces a strict 5-section report format
3. Add an audit middleware that prints `[TOOL_CALL] tool_name(args)` before every call
4. Add `response_format=CompanyReport` (define the Pydantic model) and verify the structured output

**You know you got it right when**: audit logs print before every tool, structured output validates correctly against your Pydantic schema.

---

## Next

→ [[03_BACKENDS]] — Where agent data actually lives: ephemeral vs persistent vs composite storage
