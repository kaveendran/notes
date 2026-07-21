# Lab 08 — Skills: Reusable On-Demand Capabilities

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[07_MEMORY]] | Next: [[09_PERMISSIONS]]

---

## What You'll Build

A skills library for the market intelligence agent with:
- A DCF valuation skill (detailed instructions + formula templates)
- A SWOT analysis skill (structured output format + examples)
- An earnings analysis skill (loaded only for public companies)

These skills sit in directories. The agent reads their descriptions but only loads full content when a relevant task appears.

---

## Why This Matters

If you put all your agent instructions in the system prompt, you have two problems:
1. Long system prompt = expensive (every run pays the full token cost)
2. Generic instructions = agent ignores specifics

Skills solve both: the agent only reads the full instructions for a skill when the current task matches it. For a fintech research request, the agent loads the DCF valuation skill. For a general overview request, it doesn't.

This is **progressive disclosure** — load domain expertise on demand, not all at once.

---

## Mental Model: Skills Are Indexed Capabilities

```
Agent starts:
  → Reads skill metadata (name, description) for all skills  [~50 tokens each]
  → Loads nothing yet

User asks: "Do a DCF analysis for Stripe"
  → Agent matches task → "dcf-valuation" skill description matches
  → Loads full SKILL.md content  [500-10,000 tokens]
  → Executes with full DCF instructions, formulas, templates

User asks: "What's Stripe's market position?"
  → Agent matches task → no skill is specifically relevant
  → Executes with base system prompt + general instructions only
```

Cost comparison:
- Without skills: EVERY run loads ALL instructions (10,000 tokens × every call)
- With skills: only matching skills loaded per call (usually 500-2,000 tokens)

---

## Skill Directory Structure

```
skills/
├── dcf-valuation/
│   ├── SKILL.md          ← required: instructions + metadata
│   └── dcf_template.py   ← optional: supporting code
├── swot-analysis/
│   ├── SKILL.md
│   └── swot_examples.md
└── earnings-analysis/
    ├── SKILL.md
    ├── earnings_parser.py
    └── metrics_reference.md
```

---

## The SKILL.md File

```markdown
---
name: DCF Valuation Analysis
description: >
  Perform a discounted cash flow valuation for a company.
  Use this skill when the user asks for intrinsic value analysis,
  company valuation, or "what is X worth?" questions.
  Produces a full DCF model with assumptions documented.
license: MIT
compatibility:
  deepagents: ">=0.1.0"
---

# DCF Valuation Skill

## When to Apply
Use this skill when:
- User explicitly asks for DCF or intrinsic value analysis
- User asks "what is [company] worth?"
- Research requires fundamental valuation (not relative/comps)

## Process
1. **Gather Inputs**
   - Revenue CAGR (last 3-5 years): use get_financial_data tool
   - Operating margin: current and expansion trajectory
   - Capital structure: debt/equity ratio, WACC components
   - Terminal growth rate: typically 2-3% for mature companies

2. **Build FCF Projections** (5-year model)
   ```
   Revenue[t] = Revenue[t-1] × (1 + growth_rate)
   EBIT[t] = Revenue[t] × operating_margin
   NOPAT[t] = EBIT[t] × (1 - tax_rate)
   FCF[t] = NOPAT[t] - ΔWorking_Capital - Capex
   ```

3. **Calculate Terminal Value**
   ```
   Terminal_Value = FCF[5] × (1 + g) / (WACC - g)
   ```

4. **Discount and Sum**
   ```
   Enterprise_Value = Σ(FCF[t] / (1+WACC)^t) + Terminal_Value / (1+WACC)^5
   Equity_Value = Enterprise_Value - Net_Debt
   Implied_Price = Equity_Value / Shares_Outstanding
   ```

## Output Format
Always document:
- Base case, bear case, bull case scenarios
- Key assumptions and their sources
- Sensitivity table (WACC vs terminal growth rate)
- Comparison to current market price if public

## Important Caveats
- Flag all assumptions that are estimates
- Private company valuations have wide ranges — show them
- DCF is highly sensitive to terminal growth rate assumptions
```

---

## Registering Skills with the Agent

### Option 1: FilesystemBackend (Read from Disk)

```python
from deepagents import create_deep_agent
from deepagents.backends import FilesystemBackend

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[web_search, get_financial_data],
    skills=["/path/to/skills/"],  # directory containing skill subdirs
)
```

### Option 2: StateBackend (Load via invoke)

Pass skill content at runtime for dynamic skills:

```python
agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[web_search],
    # no skills= parameter
)

# Load skill content at invoke time
result = agent.invoke({
    "messages": [{"role": "user", "content": "DCF for Stripe"}],
    "files": {
        "skills/dcf-valuation/SKILL.md": dcf_skill_content,  # string content
    }
})
```

### Option 3: StoreBackend (Skills in Persistent Store)

```python
from deepagents.backends import StoreBackend
from langgraph.store.memory import InMemoryStore

store = InMemoryStore()

# Pre-load skills into store
# (your application code populates this)

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[web_search],
    skills=StoreBackend(
        store=store,
        namespace=("skills",),
    ),
)
```

---

## Conflict Resolution: Last Skill Wins

If multiple skill sources define a skill with the same name, the last one wins:

```python
skills=[
    "/global/skills/",           # global skills
    "/team/finance-skills/",     # team-level overrides
    "/user/custom-skills/",      # user-level overrides (wins)
]
```

---

## Skills vs System Prompt vs AGENTS.md

```
System Prompt:    Fixed. Always loaded. Short. Defines agent identity.
AGENTS.md:        Dynamic. Always loaded. User/project-specific context.
Skills:           On-demand. Loaded when relevant. Domain expertise + workflows.
```

The mental model: system prompt = who you are, AGENTS.md = what you know about me, skills = specialized playbooks for specific task types.

---

## Writing High-Signal Skill Descriptions

The agent makes the decision to load a skill based ONLY on its description frontmatter. Bad descriptions = skill never loaded.

```markdown
# Bad description
description: "Analysis skill for companies"

# Good description
description: >
  Perform discounted cash flow (DCF) intrinsic value analysis.
  Load this skill when the user asks for: valuation, intrinsic value,
  "what is X worth?", DCF model, fundamental analysis.
  Returns a 5-year FCF projection with 3 scenarios and sensitivity table.
```

**Rule**: Include the exact phrases users might say. The agent does keyword/semantic matching on this description.

---

## Skill File Size Limits

Keep SKILL.md files under **10 MB**. Supporting files can be larger — the agent loads them on demand using `read_file`.

For large reference documents (like a 100-page regulatory guide), don't put the whole thing in SKILL.md. Instead:

```markdown
# SKILL.md for Regulatory Compliance Analysis
...
## Reference Documents
For specific regulations, read the relevant file:
- SEC regulations: read_file("skills/compliance/sec_regulations.md")
- GDPR requirements: read_file("skills/compliance/gdpr.md")
- PSD2 framework: read_file("skills/compliance/psd2.md")
```

The agent reads only what it needs.

---

## Exercise

Create a 3-skill library for your market intelligence agent:

1. `swot-analysis/SKILL.md` — structured SWOT with output template
2. `dcf-valuation/SKILL.md` — DCF instructions with Python formulas
3. `market-sizing/SKILL.md` — TAM/SAM/SOM framework

Then test:
1. Ask for a SWOT analysis → verify SWOT skill loaded (appears in message history)
2. Ask for a general company overview → verify NO skill loaded
3. Ask for DCF → verify DCF skill loaded, NOT SWOT

**You know you got it right when**: streaming shows skill loading events only when the relevant task is requested.

---

## Next

→ [[09_PERMISSIONS]] — Control what files the agent can read and write using declarative permission rules
