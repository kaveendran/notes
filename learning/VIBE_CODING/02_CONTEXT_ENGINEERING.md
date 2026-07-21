# 02 — Context Engineering: Teaching Claude About Your Project

Parent: [[00_OVERVIEW]]

> **Core Insight**: A good CLAUDE.md is worth 10 hours of repeated explanation. Claude Code reads CLAUDE.md at the start of every session and uses it to understand your project, conventions, and preferences. This file is your highest-leverage investment in AI-supported engineering.

---

## What Is Context Engineering?

Context engineering = designing the information environment Claude operates in.

This includes:
1. **CLAUDE.md** — static project context loaded at session start
2. **Memory system** — `~/.claude/projects/<project>/memory/` — facts remembered across sessions
3. **Conversation context** — what you've said in the current session
4. **Tool results** — what Claude reads and observes during work

Most people only think about conversation context. The first two are far more important and durable.

---

## The CLAUDE.md File

`CLAUDE.md` lives at the project root. Claude reads it automatically at session start.

**What to put in it:**

```markdown
# Project: MyApp

## What This Is
[2-3 sentences: purpose, who uses it, tech stack]

## Architecture
[How the system is structured: layers, services, data flow]

## Tech Stack
[Language versions, frameworks, key dependencies + WHY each was chosen]

## Development Commands
[Exact commands to: run, test, build, lint, format]

## Code Conventions
[Naming patterns, file organization, what patterns are preferred/banned]

## Critical Rules
[Things Claude must NEVER do in this codebase]

## Known Issues / Technical Debt
[Current state Claude should be aware of]
```

**Anti-patterns in CLAUDE.md:**
- Putting information that changes often (sprint goals, current bugs)
- Vague instructions ("write good code")
- Information Claude can read from the code itself
- Extremely long files — Claude still has a context window

---

## CLAUDE.md Template for a Backend Service

```markdown
# Project: UserService

## What This Is
Authentication and user management microservice for the Acme platform.
Handles: registration, login, JWT issuance, profile management.
Owned by: Platform Team. Other services consume this via REST API.

## Architecture
```
HTTP Request → FastAPI Router → Service Layer → Repository → PostgreSQL
                    ↓
              JWT Middleware (auth check before reaching most routes)
```
- `routers/` — HTTP endpoints (thin, no business logic)
- `services/` — business logic, validation, orchestration  
- `repositories/` — database access only (no business logic)
- `models/` — SQLAlchemy ORM models
- `schemas/` — Pydantic input/output schemas (separate from ORM models)

## Tech Stack
- Python 3.12, FastAPI 0.111, SQLAlchemy 2.0, Alembic
- PostgreSQL 16 (prod), SQLite (tests only)
- JWT via `python-jose`, passwords via `passlib[bcrypt]`
- Tests via pytest + httpx (async test client)

## Commands
```bash
# Run dev server
uvicorn app.main:app --reload

# Run all tests
pytest tests/ -v

# Run tests with coverage
pytest tests/ --cov=app --cov-report=term-missing

# Database migrations
alembic upgrade head
alembic revision --autogenerate -m "description"

# Lint + format
ruff check . --fix && ruff format .
```

## Code Conventions
- All database access MUST go through Repository classes — never raw SQL in services
- Pydantic schemas for all request/response bodies — never expose ORM models directly
- Use `async`/`await` throughout — no synchronous database calls
- Repository methods return None (not raise) for "not found" — callers decide to raise or not
- Service layer raises `HTTPException` — routers just call services
- Test file mirrors source: `tests/services/test_user_service.py` for `app/services/user_service.py`

## Critical Rules
- NEVER store plaintext passwords — always hash with bcrypt
- NEVER commit secrets — all config via environment variables in `config.py`
- NEVER skip Alembic migrations — no manual schema changes to production DB
- Refresh tokens have 30-day TTL; access tokens have 15-minute TTL — do not change these

## Current Technical Debt
- Password reset flow is sync (should be async) — tracked in issue #247
- No rate limiting yet on auth endpoints — TODO before public launch
- Legacy `/api/v1/` routes still active alongside `/api/v2/` — v1 to be removed in Q3
```

---

## Nested CLAUDE.md Files

You can have CLAUDE.md files in subdirectories — Claude reads all of them:

```
project/
├── CLAUDE.md                    ← project-level context
├── frontend/
│   └── CLAUDE.md                ← frontend-specific context
│       (React conventions, component patterns, state management)
└── backend/
    └── CLAUDE.md                ← backend-specific context
        (API design, DB patterns, service architecture)
```

This is powerful for monorepos — each sub-project can have its own context.

---

## The Memory System

Claude Code maintains persistent memory across sessions at:
`~/.claude/projects/<encoded-path>/memory/`

Memory is automatically managed by Claude Code. You can also explicitly ask Claude to remember things:

**Asking Claude to remember:**
```
"Remember that we use Conventional Commits for this project"
"Remember: never use @Injectable() without a corresponding provider"
"Remember that the staging environment is at staging.myapp.com"
```

**Memory types** (automatically classified):
| Type | Example |
|------|---------|
| `user` | Your role, expertise level, preferences |
| `feedback` | Corrections, things not to repeat |
| `project` | Current work, decisions, deadlines |
| `reference` | Where to find things (Linear, Grafana, etc.) |

**What to save to memory vs. CLAUDE.md:**
- CLAUDE.md: stable architectural facts, conventions, commands
- Memory: session-specific context, recent decisions, your preferences, feedback you've given

---

## Prompting Patterns Within Sessions

### The Specification Pattern
```
Bad:  "Add a search feature"
Good: "Add full-text search to the /users endpoint.
       - Search fields: name, email
       - Case-insensitive, partial match
       - Return same UserResponse schema as GET /users
       - Add SQL index for search fields in a new Alembic migration
       - Tests: test empty query, test partial match, test no results"
```

### The Constraint Pattern
```
"Refactor the payment processor — BUT:
 - Do not change the public API (other services call this)
 - Do not modify the database schema
 - Do not add new dependencies
 - Keep all existing tests passing"
```

### The Role Pattern
```
"Act as a security reviewer. Audit the auth module for:
 - SQL injection vulnerabilities
 - Missing input validation
 - Token security issues
 - Report each finding with: severity, location, impact, fix"
```

### The TDD Pattern (works especially well with Ralph Loop)
```
"Implement feature X using TDD:
 1. Write failing tests first (based on these requirements: ...)
 2. Then implement just enough code to pass them
 3. Then refactor
 4. Do NOT write implementation before tests are written and failing"
```

### The Output Format Pattern
```
"After completing this task:
 - Run the full test suite
 - Report: tests passed, tests failed (with names), coverage %
 - If any tests fail: fix them before reporting complete
 - Output: <promise>COMPLETE</promise> only when all tests are green"
```

---

## Context Window Management

The context window is finite. When it fills up:
- `/compact` — manually compact (Claude summarizes conversation so far)
- Auto-compact — happens automatically when needed
- `/clear` — start fresh (loses conversation context, CLAUDE.md still loaded)

**Signs your context is polluted:**
- Claude forgets instructions from early in the conversation
- Claude starts making mistakes it wasn't making before
- Claude references stale information

**Strategy**: Use `/clear` between logically separate tasks. Your CLAUDE.md and memory survive — only the conversation is cleared.

---

## Gotchas / Traps

- **CLAUDE.md is read once per session.** Changes during a session are not picked up until the next session. Use `/clear` to reload.
- **Too much context = slower, more expensive.** A 50KB CLAUDE.md is not better than a 5KB one. Precision beats comprehensiveness.
- **Memory can go stale.** If you give feedback in one session but the behavior recurs in another, the memory may not have been saved or may conflict with CLAUDE.md.
- **Nested CLAUDE.md files are all read.** If sub-directory CLAUDE.md contradicts project-level CLAUDE.md, Claude tries to reconcile — which may not be what you want. Keep them consistent.
- **Claude does not read source code by default.** CLAUDE.md tells Claude what to look for; Claude then uses Glob/Read/Grep to actually read it. Architecture descriptions should point Claude to the right files.

## Resources

- [Anthropic — Claude Code CLAUDE.md Guide](https://docs.anthropic.com/en/docs/claude-code/memory)
- [Simon Willison — CLAUDE.md patterns](https://simonwillison.net/2025/Mar/11/using-llms-for-code/)
- [Harper Reed's CLAUDE.md template](https://harper.blog/2025/02/16/my-llm-codegen-workflow-atm/)

→ Next: [[03_RALPH_LOOP_MASTERY]] — autonomous iteration
