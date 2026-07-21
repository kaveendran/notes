# Lab 07 — Persistent Memory: AGENTS.md + StoreBackend

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[06_ASYNC_SUBAGENTS]] | Next: [[08_SKILLS]]

---

## What You'll Build

A market intelligence agent that:
- Remembers what industries and companies you care about (persists across sessions)
- Knows your preferred report format (user-scoped memory)
- Can be updated through conversation ("remember that I'm focused on fintech")
- Uses background consolidation to learn from past research

---

## Why This Matters

Without memory, every conversation starts from zero. The agent doesn't know:
- What you researched last week
- That you prefer bullet points over paragraphs
- That "Series A" in your context means <$20M not >$50M
- Which companies you already covered

**Memory makes agents useful for recurring workflows, not just one-off tasks.**

---

## Two Types of Memory in Deep Agents

| Memory Type | What It Is | Always Loaded? | Scoped To |
|-------------|-----------|----------------|-----------|
| AGENTS.md | Persistent context file | Yes, at every startup | File location |
| StoreBackend files | Agent-written persistent files | No, on demand | Namespace (user/agent/org) |

---

## Type 1: AGENTS.md — Always-On Memory

AGENTS.md is injected into the **system prompt** at the start of every run. Think of it as the agent's standing brief — things it should ALWAYS know.

**Content of a good AGENTS.md**:
- User preferences and communication style
- Domain knowledge specific to the user
- Ongoing projects and their status
- Non-obvious conventions that matter for every task

```markdown
# AGENTS.md — Market Intelligence Analyst Configuration

## User Profile
- Focus: B2B SaaS and fintech infrastructure
- Region: North America and Europe (UK, Germany, Netherlands)
- Stage focus: Series B through pre-IPO
- Preferred valuation data source: PitchBook > Crunchbase > CB Insights

## Report Preferences
- Format: Executive briefing style, 300-500 words
- Always include: moat analysis, key risk, 1-year outlook
- Avoid: speculative valuations, unverified claims
- Terminology: Use ARR (not revenue), NRR (not retention), GMV for payments

## Active Research Areas
- Payment infrastructure (Stripe, Adyen, Checkout.com, Worldline)
- Developer tooling (Vercel, Render, Fly.io, Railway)
- AI infrastructure (Anthropic, OpenAI, Cohere, Mistral)

## Companies Covered (Do Not Re-Research)
- Stripe: researched 2026-03-15
- Shopify: researched 2026-02-20
- Plaid: researched 2026-01-10
```

### Configuring AGENTS.md

```python
agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[web_search],
    memory=["/path/to/AGENTS.md"],  # or multiple files
)

# With StoreBackend — memory is fetched from persistent store
from deepagents.backends import StoreBackend
from langgraph.store.memory import InMemoryStore

store = InMemoryStore()

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    memory=StoreBackend(
        store=store,
        namespace=("user-123", "memory"),  # user-scoped
    ),
)
```

---

## Type 2: Agent-Written Memory (StoreBackend Pattern)

The agent reads and writes memory files during execution. This is dynamic, evolving memory — the agent builds it over time.

### The Core Pattern: CompositeBackend with Memory Route

```python
from deepagents.backends import CompositeBackend, StoreBackend, StateBackend
from langgraph.store.memory import InMemoryStore

store = InMemoryStore()

# Memory architecture:
# /memories/ → persistent per-user storage
# everything else → ephemeral scratch

def user_namespace(runtime):
    return (runtime.server_info.user.identity, "memories")

backend = CompositeBackend(
    routes={
        "/memories/**": StoreBackend(
            store=store,
            namespace=user_namespace,
        ),
        "/**": StateBackend(),
    }
)

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[web_search],
    backend=backend,
    system_prompt="""
    When users share preferences, facts about their work, or instructions
    that should persist, save them to /memories/user-prefs.md.
    When starting a new session, read /memories/user-prefs.md to recall
    user preferences.
    """,
)
```

---

## Memory Scoping Strategies

### User-Scoped Memory (Default Choice)
Each user has private memory. Most important for multi-user systems.

```python
namespace=lambda rt: (rt.server_info.user.identity,)
# User A: namespace = ("user-a",)
# User B: namespace = ("user-b",)
```

### Agent-Scoped Memory (Shared Knowledge Base)
All users of this agent share the same memory. Good for evolving SOPs, shared research.

```python
namespace=lambda rt: (rt.server_info.assistant_id,)
# All users share: namespace = ("assistant-research-bot",)
```

### Organization-Scoped Memory
Shared across an entire organization, read-only for agents:

```python
namespace=("org", "acme-corp", "policies")
# Populated by application code; agent reads but doesn't write
```

---

## Security: Concurrent Write Conflicts

**Problem**: If two conversations write to the same memory file simultaneously, the last write wins and one write is lost.

**Solutions**:
1. **Default to user-scope** — prevents most conflicts (each user has their own namespace)
2. **Append-only logs** instead of single files for high-write scenarios:
   ```
   # Instead of overwriting user-prefs.md:
   # Write to /memories/log/2026-04-13T14:30:00Z.md
   # Consolidation job merges logs periodically
   ```
3. **Read-only memory for shared data** — use permissions (Lab 09) to prevent agent writes

---

## Background Memory Consolidation

The most sophisticated pattern: a **separate consolidation agent** runs periodically to review recent conversations and extract learnable facts into long-term memory.

```python
from deepagents import create_deep_agent
from langchain_core.tools import tool

# 1. Consolidation agent that reviews conversations and updates memory
memory_consolidator = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[],
    backend=StoreBackend(
        store=store,
        namespace=("memories",)
    ),
    system_prompt="""You review recent conversation logs and extract key facts
    to save as persistent memory. 
    
    Look for:
    - User preferences expressed in conversation
    - Facts about companies or domains the user shared
    - Corrections the user made to previous outputs
    - New scope or focus areas mentioned
    
    Write extracted facts to /memories/extracted-{date}.md
    Merge with /memories/long-term.md, deduplicating and updating stale entries.
    """,
)

# 2. Run consolidation periodically (e.g., via cron or after each session)
async def run_consolidation(recent_conversation_logs):
    await memory_consolidator.ainvoke({
        "messages": [{
            "role": "user",
            "content": f"Consolidate these recent conversations:\n{recent_conversation_logs}"
        }]
    })
```

**Why background consolidation?** The consolidation agent runs AFTER the user session ends, so it doesn't add latency. The user always gets fast responses; memory improves asynchronously.

---

## Skills vs Memory: The Distinction

| | Memory (AGENTS.md / StoreBackend) | Skills |
|---|---|---|
| Loaded | Always (at startup) | On demand (when relevant) |
| Content | User prefs, facts, ongoing context | Workflows, instructions, templates |
| Updated by | Agent during execution | Developer/admin |
| Purpose | "Remember who I am" | "Know how to do X" |

Example: "User prefers bullet points" → Memory. "How to write a DCF analysis" → Skill.

---

## Exercise

Build an agent with evolving memory:

1. First conversation: user tells agent "I'm focused on fintech companies, specifically payments infrastructure. I prefer executive-style reports."
2. Verify agent saved this to `/memories/user-prefs.md` via StoreBackend
3. Start a new thread (new thread ID)
4. Ask the agent to research a company without restating preferences
5. Verify the agent reads from `/memories/user-prefs.md` and applies preferences

**You know you got it right when**: conversation 2 applies the preferences from conversation 1 without being told.

---

## Next

→ [[08_SKILLS]] — Bundle reusable expertise into on-demand capabilities that don't waste context when not needed
