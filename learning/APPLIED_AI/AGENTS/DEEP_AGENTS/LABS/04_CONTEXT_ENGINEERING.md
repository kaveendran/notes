# Lab 04 — Context Engineering: Compression, Offloading, Runtime Context

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[03_BACKENDS]] | Next: [[05_SUBAGENTS_SYNC]]

---

## What You'll Build

A long-running research agent that can handle 100+ tool calls without hitting context limits, plus a pattern for passing per-request configuration (user IDs, API keys) safely without leaking them into prompts.

---

## Why This Matters

The biggest failure mode in production agents is context saturation — the agent runs out of context window halfway through a task and either crashes, hallucinates, or produces garbage.

Deep Agents has 4 built-in mechanisms to handle this. Understanding when each triggers (and how to tune them) is the difference between an agent that works on toy tasks and one that handles real workloads.

---

## The 5 Types of Context

```
1. Input Context      → What you give the agent at start (system prompt, memory, skills)
2. Runtime Context    → Per-run data passed at invoke time (user ID, API keys, preferences)
3. Working Context    → Accumulated tool calls, results, model reasoning (grows over time)
4. Compression        → What the harness does when working context gets too large
5. Long-term Memory   → Persisted across sessions via StoreBackend
```

Labs 01-03 covered types 1 and 5. This lab covers 2, 3, and 4.

---

## Type 2: Runtime Context — Per-Run Configuration

**Problem**: You want to pass user-specific data (user ID, Slack token, database URL) to tools at runtime — but you DON'T want this in the system prompt where the model can see it.

**Solution**: Runtime context — a typed schema that lives outside the model prompt.

```python
from deepagents import create_deep_agent
from deepagents.runtime import RuntimeContext
from pydantic import BaseModel

# 1. Define what runtime context your agent needs
class MyContext(BaseModel):
    user_id: str
    slack_token: str           # API key — never goes in the prompt
    preferred_report_format: str = "executive_summary"

# 2. Register with agent
agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[web_search],
    context_schema=MyContext,
)

# 3. Tools access runtime context through their config parameter
def post_to_slack(message: str, config: dict = None) -> str:
    """Post a message to Slack."""
    # runtime context accessible here
    runtime = config.get("configurable", {}).get("runtime_context")
    token = runtime.slack_token  # retrieved from runtime, not from model prompt
    # ... post to Slack with token
    return "Posted"

# 4. Pass at invoke time — NOT in the message
result = agent.invoke(
    {"messages": [{"role": "user", "content": "Research Stripe and post to Slack"}]},
    config={
        "configurable": {
            "runtime_context": MyContext(
                user_id="user-123",
                slack_token="xoxb-...",     # never seen by the model
                preferred_report_format="bullet_points",
            )
        }
    }
)
```

**Why this matters for security**: API keys in system prompts = model can echo them back, log them, or expose them via prompt injection. Runtime context keeps secrets in the infrastructure layer.

---

## Type 3: Working Context — How It Grows

```
Start:
[System Prompt: 2,000 tokens]
[AGENTS.md memory: 500 tokens]

After 10 tool calls:
[System Prompt: 2,000 tokens]
[AGENTS.md memory: 500 tokens]
[Tool call 1: 200 tokens]
[Tool result 1: 800 tokens]    ← web search results are BIG
[Tool call 2: 100 tokens]
[Tool result 2: 2,400 tokens]  ← a long webpage
...

After 30 tool calls on a 200K model:
Context might be 80%+ full — agent starts degrading
```

This is the **50-step cliff** from [[AGENT HARNESS]] — performance degrades not because the model is bad, but because there's too much noise in the context.

---

## Type 4: Compression — 3 Built-In Mechanisms

### Mechanism 1: Offloading (Automatic, Zero Information Loss)

When a tool result exceeds **20,000 tokens**, Deep Agents automatically:
1. Writes the content to the virtual filesystem (`/offloaded/result_abc123.txt`)
2. Replaces the tool result in context with: `"Result saved to /offloaded/result_abc123.txt"`
3. Agent reads the file back when it needs the content

**You don't configure this** — it's always on. But you can trigger it intentionally:

```python
# In your tool: return large content, let harness decide
def fetch_full_webpage(url: str) -> str:
    """Fetch full webpage content."""
    content = requests.get(url).text
    # If > 20K tokens, harness offloads automatically
    return convert_to_markdown(content)
```

### Mechanism 2: Summarization (Automatic, Lossy)

When working context reaches **85% of `max_input_tokens`**, the harness:
1. Takes all message history (not the system prompt)
2. Asks the LLM to produce a compressed summary
3. Replaces message history with the summary
4. Preserves the original messages to the filesystem

**Tune the threshold**:

```python
from deepagents.middleware import SummarizationMiddleware

# Default: triggers at 85% context utilization
# Lower this if you want more aggressive compression
agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    middleware=[
        SummarizationMiddleware(
            compress_threshold=0.75,   # trigger at 75% instead of 85%
            max_input_tokens=100000,   # model's actual context window
        )
    ]
)
```

### Mechanism 3: Subagent Isolation (Lab 05)

The most powerful mechanism — delegate heavy context work to a subagent. Main agent gets only the final result, not the 50 tool calls that produced it.

This is so important it gets its own lab.

---

## Input Context: System Prompt, Memory, Skills

### System Prompt (Always Injected)

Your custom system prompt + harness built-in prompt. Loaded once at the start of every run. Keep it under ~2000 tokens.

### Memory (AGENTS.md — Always Loaded)

Project/user-level persistent context. Always injected at startup. Cover this in Lab 07.

```python
agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    memory=["/path/to/AGENTS.md"],  # always injected at start
)
```

### Skills (Progressive Disclosure — On Demand)

Unlike AGENTS.md, skills are NOT always injected. The agent reads skill **descriptions** and decides when to load the full content. Cover this in Lab 08.

```python
agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    skills=["/path/to/skills/"],  # metadata only until needed
)
```

---

## Best Practices for Long-Running Tasks

### 1. Start with Focus, Not Breadth

```python
# Bad: every tool available upfront inflates context from the start
tools = [search1, search2, search3, analyze1, analyze2, visualize, export, ...]

# Good: only tools for this specific task
tools = [web_search, get_company_data]  # specialist agent
```

### 2. Use the Filesystem Aggressively

The harness filesystem is free context offloading. Teach your agent to use it:

```python
system_prompt = """
After completing each research step, write your findings to a file before continuing.
This prevents losing work if context compression occurs.
Use paths like: /research/{company}/{topic}.md
"""
```

### 3. Explicit Checkpointing in System Prompt

```python
system_prompt = """
For multi-part tasks:
1. Write a plan to /plan.md before starting
2. After each completed step, update /plan.md with [DONE] status
3. If you need to reference earlier work, read the relevant files
4. Never keep large content in memory when you can read it from a file
"""
```

### 4. Set max_input_tokens Explicitly

The harness uses this to calculate compression thresholds:

```python
from langchain_anthropic import ChatAnthropic

model = ChatAnthropic(
    model="claude-sonnet-4-6",
    max_tokens=8096,        # output limit
    max_input_tokens=90000, # for context pressure calculation (must set explicitly)
)
```

---

## Debugging Context Usage

```python
# Stream mode lets you see when compression triggers
for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "Research 20 companies"}]},
    stream_mode="updates",
):
    # Look for summarization events
    if "summarization" in str(chunk).lower():
        print("[CONTEXT COMPRESSED]", chunk)
    print(chunk)
```

---

## Exercise

Build an agent that researches 5 companies in sequence:

1. Use a `SummarizationMiddleware` with `compress_threshold=0.5` (aggressive)
2. Add a system prompt that tells the agent to save findings to files after each company
3. Stream the execution and print whenever a compression event occurs
4. At the end, verify all 5 company files exist in the virtual filesystem

**You know you got it right when**: all 5 companies are researched in a single `invoke()` without running out of context, and the files contain the findings.

---

## Mental Model: Context Budget = Project Budget

```
Context window = $1,000 project budget

System prompt:         $200 fixed cost
AGENTS.md memory:       $50 fixed cost  
Working budget:        $750 available

Each web search result: $30-50
Each tool call overhead: $5

Without offloading:    ~15 searches before budget exhaustion
With offloading:       unlimited searches (results stored to FS)
With subagents:        each subagent gets its own $1,000 budget
```

**The harness is a budget manager for your context window.**

---

## Next

→ [[05_SUBAGENTS_SYNC]] — The most powerful context management tool: delegate heavy work to child agents with isolated context windows
