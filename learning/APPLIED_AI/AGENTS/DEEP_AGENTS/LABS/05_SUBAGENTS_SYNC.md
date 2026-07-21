# Lab 05 — Synchronous Subagents: Context Isolation + Orchestrator-Worker

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[04_CONTEXT_ENGINEERING]] | Next: [[06_ASYNC_SUBAGENTS]]

---

## What You'll Build

A market intelligence orchestrator that delegates each company's deep research to a dedicated researcher subagent, then synthesizes across all results — with a clean main context window throughout.

---

## Why This Matters

In Lab 04 we saw that context saturation is the key failure mode. Summarization and offloading help, but the most powerful solution is **subagent isolation**.

When a subagent runs:
- It gets its own fresh context window
- It runs its 30 tool calls there
- It returns ONE final result to the main agent
- The main agent's context only grows by the size of that final result

```
Without subagents:
  Main agent: 5 companies × 30 tool calls × 500 tokens = 75,000 tokens
  
With subagents:
  Main agent: 5 subagent results × 2,000 tokens = 10,000 tokens
  Each subagent: 30 tool calls × 500 tokens = 15,000 tokens (isolated)
```

This is the **Orchestrator-Worker pattern** — the most common production architecture.

---

## Mental Model: Subagents Are Independent Workers

```
Main Agent (Orchestrator)
  - Has its own context window
  - Delegates tasks using spawn_task() (built-in tool)
  - Receives ONLY the final result of each subagent
  - Synthesizes across all results
  
  ├── Subagent: "researcher"
  │     - Gets fresh context window
  │     - Runs web searches, saves to files
  │     - Returns final research summary
  │
  ├── Subagent: "analyst"  
  │     - Gets fresh context window
  │     - Analyzes financials, computes ratios
  │     - Returns structured analysis
  │
  └── Subagent: "writer"
        - Gets fresh context window
        - Writes formatted report
        - Returns final markdown
```

The main agent never sees the raw tool calls of each subagent — only the clean final output.

---

## Basic Subagent Configuration

```python
from deepagents import create_deep_agent
from deepagents.subagents import SubAgent

# Define specialized subagents
researcher = SubAgent(
    name="researcher",
    description="""Research a specific company using web search.
    Use me when you need current information about a company's
    business model, financials, recent news, or competitive position.
    I will return a structured research brief.""",
    system_prompt="""You are a research analyst specializing in B2B companies.
    For each company you research:
    1. Find their business model and revenue streams
    2. Identify their top 3 competitors
    3. Find their most recent funding or valuation data
    4. Identify 3 key risks
    Return a structured brief using EXACTLY this format:
    
    BUSINESS MODEL: [one paragraph]
    COMPETITORS: [bulleted list]
    FINANCIALS: [key metrics]
    RISKS: [bulleted list]""",
    tools=[web_search],  # subagent gets its own tool set
    model="anthropic:claude-haiku-4-5-20251001",  # cheaper model for research
)

# Main orchestrator
agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",  # stronger model for synthesis
    tools=[web_search],         # orchestrator's direct tools
    subagents=[researcher],     # available workers
    system_prompt="""You are a market intelligence director.
    For multi-company research:
    1. Use the researcher subagent for each company in parallel when possible
    2. Synthesize all briefs into a comparative report
    3. Highlight cross-cutting themes and opportunities""",
)

result = agent.invoke({
    "messages": [{
        "role": "user",
        "content": "Research Stripe, Adyen, and Square — compare their market positions"
    }]
})
```

---

## The Default General-Purpose Subagent

Deep Agents automatically includes a **default general-purpose subagent** that mirrors the main agent's configuration. You don't need to configure it — it exists so the main agent can always delegate if needed.

Override it by including a subagent named `"general-purpose"` in your list:

```python
custom_general_purpose = SubAgent(
    name="general-purpose",  # overrides the default
    description="General assistant for miscellaneous tasks",
    system_prompt="You are a careful, methodical assistant...",
    tools=[web_search, calculator],
)

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    subagents=[custom_general_purpose, researcher, analyst],
)
```

---

## Subagent Selection: The Description Is Everything

The main agent reads **only the description** to decide which subagent to call. Write descriptions that are:
- Action-oriented: "Use me when you need to..."
- Clear about what kind of work goes here
- Explicit about what you return

```python
# Bad description — model doesn't know when to use this
description="A research agent"

# Good description — model can make the routing decision
description="""Research current market data about a company.
Use me for: finding revenue figures, funding history, competitor lists, market share.
I search the web systematically and return a structured brief.
Do NOT use me for: writing reports, analyzing numbers, making recommendations."""
```

---

## Subagent with CompiledSubAgent (Custom LangGraph Graphs)

For when you need full LangGraph control inside a subagent:

```python
from deepagents.subagents import CompiledSubAgent
import my_langgraph_agent  # your custom LangGraph graph

specialized_subagent = CompiledSubAgent(
    name="specialized-analyzer",
    description="Deep financial analysis using custom models",
    runnable=my_langgraph_agent.compile(),  # any LangGraph graph
)

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    subagents=[specialized_subagent],
)
```

---

## Context Propagation to Subagents

Runtime context flows automatically to subagents:

```python
# Main agent invoked with runtime context
result = agent.invoke(
    {"messages": [...]},
    config={
        "configurable": {
            "runtime_context": MyContext(
                user_id="user-123",
                slack_token="xoxb-...",
            )
        }
    }
)

# Subagent automatically receives the same runtime context
# → subagent's tools can access user_id and slack_token
```

For subagent-specific config, use namespaced keys:

```python
config = {
    "configurable": {
        "runtime_context": MyContext(user_id="user-123"),
        "researcher_timeout": 60,  # subagent-specific config
    }
}
```

---

## Skills Inheritance

General-purpose subagents inherit skills from the main agent automatically.
Custom subagents need skills explicitly:

```python
researcher = SubAgent(
    name="researcher",
    description="...",
    system_prompt="...",
    tools=[web_search],
    skills=["/path/to/skills/research/"],  # explicit for custom subagents
)
```

---

## Structured Output in Subagents

Subagents can validate their output with Pydantic:

```python
from pydantic import BaseModel
from typing import List

class ResearchBrief(BaseModel):
    company_name: str
    business_model: str
    top_competitors: List[str]
    key_risks: List[str]
    moat_score: int  # 1-10

researcher = SubAgent(
    name="researcher",
    description="Research a company and return a structured brief.",
    system_prompt="...",
    tools=[web_search],
    response_format=ResearchBrief,  # validated output
)

# Note: validated output is captured in subagent state but NOT
# returned directly to the main agent. The subagent must also
# include the data in its text response for the main agent to use.
```

---

## Tracing: Which Agent Produced What

Each agent's events include `lc_agent_name` in their metadata:

```python
for chunk in agent.stream({"messages": [...]}, stream_mode="updates"):
    # Identify which agent produced this event
    agent_name = chunk.get("metadata", {}).get("lc_agent_name", "main")
    print(f"[{agent_name}] {chunk}")
```

---

## Best Practices

### Do's
- Write action-oriented subagent descriptions (model makes routing decisions based on this)
- Give subagents minimal tool sets (improves focus, reduces errors)
- Use cheaper models for research/extraction subagents
- Have subagents return concise summaries, not raw data
- Specify permissions per subagent to restrict scope

### Don'ts
- Don't create subagents for simple tasks (delegation overhead isn't worth it)
- Don't expect subagents to share context with each other (each is isolated)
- Don't have subagents call each other (use the main agent as coordinator)

---

## Exercise

Build a 3-subagent market intelligence system:

1. `researcher` — searches and returns company facts (cheap model, `web_search` only)
2. `analyst` — analyzes risks and competitive position (mid model, custom `calculate_growth_rate` tool)
3. `writer` — produces the final formatted report (strong model, no external tools)

The main orchestrator should:
1. Delegate research for 3 companies to `researcher` subagents
2. Pass all briefs to `analyst` for cross-company analysis
3. Have `writer` produce the final comparative report

**You know you got it right when**: the main agent's message history has 3 subagent results and a synthesis — not 90+ raw tool calls.

---

## Next

→ [[06_ASYNC_SUBAGENTS]] — When you need subagents to run in the background while the main agent continues working
