# Lab 01 — First Agent + Harness Orientation

Parent: [[00_CURRICULUM_INDEX]]
Next: [[02_MODELS_TOOLS_PROMPTS]]

---

## What You'll Build

A research agent that, given a company name, automatically:
1. Plans what to research (writes a todo list)
2. Searches the web for information
3. Saves intermediate findings to an internal filesystem
4. Synthesizes a summary report

You write ~20 lines. The harness handles everything else.

---

## Why This Matters (Before Code)

Most agent tutorials show you a chatbot. This is different. Deep Agents gives you an **agent harness** — the infrastructure layer that makes agents reliable:

```
Your code:        create_deep_agent(model, tools, system_prompt)
                              ↓
What you get:     Harness with:
                  - Planning (write_todos tool, built-in)
                  - Virtual filesystem (read/write files, built-in)
                  - Context compression (built-in, triggers at 85%)
                  - Subagent spawning (built-in)
                  - Summarization when context fills up (built-in)
```

**The key insight**: you're not writing an agent loop. You're configuring a production-grade harness and plugging in your domain-specific tools.

---

## Mental Model: What Happens On Each `invoke()`

```
user message
     ↓
[System Prompt: built-in harness instructions + your custom prompt]
     ↓
[Model reasoning loop]
     ├── write_todos(["Research X", "Analyze Y", "Write report Z"])   ← built-in
     ├── web_search("X company overview")                              ← your tool
     ├── write_file("/research/X_notes.md", content)                  ← built-in
     ├── web_search("X recent news")                                   ← your tool
     ├── read_file("/research/X_notes.md")                             ← built-in
     └── [synthesize final answer from files]
     ↓
Final response
```

The model uses your tools for domain knowledge, and the harness tools for organization and state.

---

## Setup

```bash
# Install
pip install deepagents tavily-python

# Create a .env file
ANTHROPIC_API_KEY=sk-...
TAVILY_API_KEY=tvly-...
```

---

## The Code

```python
import os
from dotenv import load_dotenv
from tavily import TavilyClient
from deepagents import create_deep_agent

load_dotenv()

# 1. Define your domain tool
tavily = TavilyClient(api_key=os.environ["TAVILY_API_KEY"])

def web_search(query: str, max_results: int = 5) -> str:
    """Search the web for current information about a topic."""
    results = tavily.search(
        query=query,
        max_results=max_results,
        include_raw_content=True,
    )
    return str(results)

# 2. Create the agent
agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",        # provider:model-name
    tools=[web_search],                          # your domain tools
    system_prompt="""You are a market intelligence analyst.
    When researching companies:
    1. First write a research plan as todos
    2. Search for each item systematically
    3. Save findings to files as you go
    4. Write a final structured report""",
)

# 3. Run it
result = agent.invoke({
    "messages": [{"role": "user", "content": "Research Stripe as a company"}]
})

print(result["messages"][-1].content)
```

---

## What the Agent Does Automatically (You Wrote None of This)

| Action                                                        | Harness Component       | Why It Exists                                                |
| ------------------------------------------------------------- | ----------------------- | ------------------------------------------------------------ |
| `write_todos(["search overview", "search news", ...])`        | TodoListMiddleware      | Prevents losing track in long tasks                          |
| `write_file("/research/stripe_overview.md", ...)`             | FilesystemMiddleware    | Prevents context window from filling with raw search results |
| `read_file("/research/stripe_overview.md")` when synthesizing | FilesystemMiddleware    | Retrieves offloaded content on-demand                        |
| Spawns a subagent for deep-dive sections                      | SubAgentMiddleware      | Isolates heavy context work                                  |
| Compresses history when context hits 85%                      | SummarizationMiddleware | Prevents the 50-step cliff                                   |

**The harness is doing the hard work.** Your job is to configure what kind of harness you need.

---

## Inspect What Happened

```python
# See the full execution trace
for msg in result["messages"]:
    print(f"[{msg.type}] {str(msg.content)[:200]}")

# Check what files the agent created
print(result.get("files", {}))
```

---

## Exercise

Build the research agent above. After it runs:

1. Print all messages and identify which ones are tool calls vs results
2. Change the system prompt to make the agent produce a SWOT analysis format
3. Run it on two companies and compare the file structures it creates

**You know you got it right when**: the agent creates files in its virtual filesystem, reads them back during synthesis, and returns a structured report.

---

## Key API Surface (All You Need for Now)

```python
# Core function
agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",  # required
    tools=[...],                           # optional
    system_prompt="...",                   # optional
)

# Invoke
result = agent.invoke({
    "messages": [{"role": "user", "content": "..."}]
})

# Result structure
result["messages"]      # conversation + tool call history
result["files"]         # virtual filesystem state
result["todos"]         # todo list state
```

---

## What's Built Into the Harness (Free Capabilities)

```
Built-in tools:
  write_todos(items)              - Task planning with status tracking
  ls(path)                        - List virtual filesystem directory
  read_file(path)                 - Read from virtual FS
  write_file(path, content)       - Write to virtual FS
  edit_file(path, old, new)       - Edit file with string replacement
  glob(pattern)                   - Pattern match files
  grep(pattern, path)             - Search file contents
  spawn_subagent(name, task)      - Delegate to child agent [if configured]

Built-in middleware (active by default):
  TodoListMiddleware              - Manages write_todos tool
  FilesystemMiddleware            - Manages FS tools
  SubAgentMiddleware              - Manages subagent delegation
  SummarizationMiddleware         - Compresses context at 85% threshold
  AnthropicPromptCachingMiddleware - Caches repeated system prompts (cost)
  PatchToolCallsMiddleware        - Error recovery for malformed tool calls
```

---

what is middleware in deep agents :: 

Middleware in deep agents is a **layer that sits between each step of the agent's execution**, letting you intercept, modify, or control what happens before and after every action. Think of it like a filter or a checkpoint.

Without Middleware:
User → Agent → Tool → Agent → Response

With Middleware:
User → [Middleware] → Agent → [Middleware] → Tool → [Middleware] → Agent → [Middleware] → Response
         ↑                      ↑                      ↑
      validate input       log tool call         check output
## Next

→ [[02_MODELS_TOOLS_PROMPTS]] — Model providers, custom tools, system prompt strategy, middleware
