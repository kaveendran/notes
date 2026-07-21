# Lab 09 — Permissions: Filesystem Access Control

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[08_SKILLS]] | Next: [[10_HUMAN_IN_THE_LOOP]]

---

## What You'll Build

A market intelligence agent locked down for production:
- Can only read/write within `/workspace/`
- Cannot read `.env` or any credential files
- Can read memories but cannot overwrite them (read-only)
- Subagent researcher has even tighter restrictions

---

## Why This Matters

By default, agents can read and write anything in their virtual filesystem. In production:
- You might have secrets or configs the agent shouldn't see
- Shared memory should be read-only (only your app writes it)
- Subagents with less trust should have tighter restrictions
- Audit requirements may need you to prove the agent couldn't access certain paths

Permissions let you declare access rules upfront rather than hoping the agent won't wander somewhere it shouldn't.

---

## What Permissions Control

**Covered**: built-in filesystem tools: `ls`, `read_file`, `glob`, `grep`, `write_file`, `edit_file`

**NOT covered**: 
- Custom tools you write
- MCP server tools
- Sandbox `execute` commands (sandbox providers handle their own isolation)

**Rule**: Permissions are the last line of defense against filesystem overreach — not a complete security solution. For code execution, use sandboxes (Lab 11).

---

## Rule Structure

```python
from deepagents.permissions import FilesystemPermission

FilesystemPermission(
    operations=["read"],           # or ["write"] or ["read", "write"]
    paths=["/workspace/**"],       # glob patterns
    mode="allow",                  # or "deny"
)
```

**First-match-wins**: Rules are evaluated in order. The first rule whose path matches determines the outcome. If no rule matches, the operation is **permitted** (allow by default).

---

## Common Permission Patterns

### Pattern 1: Workspace Isolation
Agent can only operate within `/workspace/`:

```python
from deepagents.permissions import FilesystemPermission
from deepagents import create_deep_agent

permissions = [
    # Allow everything under /workspace/
    FilesystemPermission(
        operations=["read", "write"],
        paths=["/workspace/**"],
        mode="allow",
    ),
    # Deny everything else
    FilesystemPermission(
        operations=["read", "write"],
        paths=["/**"],
        mode="deny",
    ),
]

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    permissions=permissions,
)
```

### Pattern 2: Block Sensitive Files
Protect credentials while allowing general workspace access:

```python
permissions = [
    # Block credential files — checked first (most specific)
    FilesystemPermission(
        operations=["read"],
        paths=["/**/.env", "/**/*.key", "/**/secrets/**"],
        mode="deny",
    ),
    # Allow workspace reads — checked second
    FilesystemPermission(
        operations=["read", "write"],
        paths=["/workspace/**"],
        mode="allow",
    ),
    # Deny everything else
    FilesystemPermission(
        operations=["read", "write"],
        paths=["/**"],
        mode="deny",
    ),
]
```

### Pattern 3: Read-Only Shared Memory
Agent can read shared policies/memories but can't overwrite them:

```python
permissions = [
    # Shared memory: read-only
    FilesystemPermission(
        operations=["write"],          # block writes only
        paths=["/memories/shared/**"],
        mode="deny",
    ),
    # User memory: read-write
    FilesystemPermission(
        operations=["read", "write"],
        paths=["/memories/user/**"],
        mode="allow",
    ),
    # General workspace
    FilesystemPermission(
        operations=["read", "write"],
        paths=["/workspace/**"],
        mode="allow",
    ),
    # Default deny
    FilesystemPermission(
        operations=["read", "write"],
        paths=["/**"],
        mode="deny",
    ),
]
```

### Pattern 4: Default Deny (Allowlist Model)

```python
# Most restrictive: nothing allowed unless explicitly listed
permissions = [
    # Only these specific paths
    FilesystemPermission(
        operations=["read", "write"],
        paths=["/workspace/research/**"],
        mode="allow",
    ),
    FilesystemPermission(
        operations=["read"],
        paths=["/skills/**", "/memories/**"],
        mode="allow",
    ),
    # Block everything
    FilesystemPermission(
        operations=["read", "write"],
        paths=["/**"],
        mode="deny",
    ),
]
```

---

## Subagent Permissions: Tighter Restrictions for Workers

Child agents inherit parent permissions by default. Override for tighter control:

```python
from deepagents.subagents import SubAgent

researcher = SubAgent(
    name="researcher",
    description="Research companies using web search",
    system_prompt="...",
    tools=[web_search],
    permissions=[
        # Researcher can only write to its own directory
        FilesystemPermission(
            operations=["write"],
            paths=["/research/**"],
            mode="allow",
        ),
        # Researcher can read from workspace and skills
        FilesystemPermission(
            operations=["read"],
            paths=["/workspace/**", "/skills/**"],
            mode="allow",
        ),
        # Deny everything else
        FilesystemPermission(
            operations=["read", "write"],
            paths=["/**"],
            mode="deny",
        ),
    ],
)
```

---

## Glob Pattern Reference

| Pattern | Matches |
|---------|---------|
| `/workspace/*.md` | All .md files directly in /workspace/ |
| `/workspace/**` | Everything under /workspace/ (recursive) |
| `/workspace/**/*.md` | All .md files anywhere under /workspace/ |
| `/**/.env` | Any .env file at any depth |
| `/memories/{shared,policies}/**` | Both /memories/shared/ and /memories/policies/ |

---

## Ordering Matters: Common Mistake

```python
# WRONG: broad pattern before specific pattern
permissions = [
    # This matches /workspace/.env — broad rule fires first
    FilesystemPermission(operations=["read"], paths=["/workspace/**"], mode="allow"),
    # This never fires because above catches /workspace/.env first
    FilesystemPermission(operations=["read"], paths=["/workspace/.env"], mode="deny"),
]

# CORRECT: specific before broad
permissions = [
    # This matches /workspace/.env specifically — checked first
    FilesystemPermission(operations=["read"], paths=["/workspace/.env"], mode="deny"),
    # This catches everything else under /workspace/
    FilesystemPermission(operations=["read"], paths=["/workspace/**"], mode="allow"),
]
```

**Rule**: More specific paths first, catch-alls last.

---

## CompositeBackend + Permissions: Full Production Pattern

When using CompositeBackend (Lab 03), permissions must align with your route prefixes:

```python
from deepagents.backends import CompositeBackend, StoreBackend, StateBackend

backend = CompositeBackend(
    routes={
        "/memories/**": StoreBackend(store=store, namespace=("memories",)),
        "/**": StateBackend(),
    }
)

# Permissions must use the same path prefixes
permissions = [
    FilesystemPermission(operations=["write"], paths=["/memories/**"], mode="deny"),
    FilesystemPermission(operations=["read", "write"], paths=["/**"], mode="allow"),
]

# If using sandbox backend, permissions won't restrict execute()
# Sandbox isolation handles that separately (Lab 11)
```

---

## Exercise

Lock down the market intelligence agent:

1. Agent can only read/write under `/workspace/research/`
2. Agent can read skills and memories but not write to them
3. `.env` files anywhere are blocked from reading
4. Apply tighter permissions to the researcher subagent (write-only to `/workspace/research/{name}/`)

Test it:
- Ask the agent to read `/workspace/research/stripe.md` → should work
- Ask the agent to read `/skills/dcf.md` → should work (read-only)
- Ask the agent to write to `/memories/shared/` → should fail
- Try to read `/.env` → should fail

**You know you got it right when**: denied operations return a permission error, not data.

---

## Next

→ [[10_HUMAN_IN_THE_LOOP]] — Pause agent execution at critical decision points for human review and approval
