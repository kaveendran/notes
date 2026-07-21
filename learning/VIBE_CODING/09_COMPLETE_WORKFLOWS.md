# 09 — Complete Workflows: Putting It All Together

Parent: [[00_OVERVIEW]]

> **Core Insight**: The techniques in this curriculum are not used in isolation. Real AI-supported engineering means knowing which tool fits the job and composing them fluidly. This module shows three complete end-to-end workflows.

---

## Workflow 1: Greenfield Feature (Conversational + TDD)

**Situation**: You need to add a new feature to an existing service. Scope is clear, tests are your success criterion.

### Step 0 — Prepare context (2 min)
```bash
# Ensure CLAUDE.md is up-to-date
cat CLAUDE.md   # Read it yourself to make sure it reflects current state

# Start a clean session
claude
```

### Step 1 — Specify, don't ideate
Don't ask Claude "how should we implement X?" — that produces conversation. Specify directly:

```
"Add a user export feature to the UserService:

 POST /users/{user_id}/export
 - Accepts: Content-Type preference header (application/json or text/csv)
 - Returns: user profile + all their orders in requested format
 - Auth: only the user themselves or admin role
 - Rate limit: 1 export per user per hour (Redis counter)
 - Async: for >100 orders, return 202 Accepted + poll URL; 
          for ≤100 orders, return 200 with data inline

 Use existing User, Order models in app/models/.
 Use existing Redis client in app/infrastructure/redis.py.
 Follow existing async patterns in routers/users.py.

 Phase 1: Write tests first (all failing). Commit: 'test: user export tests'
 Phase 2: Implement. Commit: 'feat: user export endpoint'
 Output <promise>COMPLETE</promise> when all tests pass."
```

### Step 2 — Review Phase 1 (tests)
```bash
git diff HEAD   # Read every test Claude wrote
pytest tests/test_export.py   # Confirm they fail for the right reasons
```

Look for: Are these the tests YOU would write? Are edge cases covered (no orders, >100 orders, wrong Content-Type, expired rate limit, other user's ID)?

Add any missing tests yourself before proceeding.

### Step 3 — Let Claude implement (Phase 2)
Continue conversation: "Tests look good. Proceed with Phase 2."

### Step 4 — Verify
```bash
git diff HEAD              # Read full implementation diff
pytest tests/ -v           # All tests, including existing
mypy app/ --strict         # Type check
ruff check .               # Style check

# Manual test:
curl -X POST http://localhost:8000/users/1/export \
  -H "Authorization: Bearer <token>" \
  -H "Accept: text/csv"
```

### Step 5 — Ship
```bash
git add -p   # Review each hunk interactively
git commit -m "feat: async user export endpoint with rate limiting"
```

---

## Workflow 2: Overnight Ralph Loop (Autonomous + Iterative)

**Situation**: A well-defined feature that requires many implementation cycles. You want it done by morning.

### Prerequisites
- You know what "done" looks like (specific, verifiable)
- The feature is self-contained (not blocking other work)
- A test suite or linter provides ground truth
- Git is clean (stash or commit current work)

### Step 0 — Prepare the PROMPT.md
This is the highest-leverage part. Bad prompts = bad loops.

```bash
cat > PROMPT.md << 'EOF'
# Task: Build the Product Search Service

## Context
FastAPI service at /app. Existing models: Product, Category in app/models.py.
Existing DB session: app/database.py. Existing test patterns: see tests/test_products.py.

## Requirements
1. GET /search?q=<string>&category=<id>&min_price=<float>&max_price=<float>&page=<int>&page_size=<int>
2. Full-text search on Product.name and Product.description using PostgreSQL tsvector
3. Filter by category_id (optional)
4. Filter by price range (optional)
5. Paginated response: {items: [...], total: int, page: int, page_size: int, pages: int}
6. Response time: p95 < 200ms on 10K products (verify with pytest-benchmark)
7. Alembic migration: add tsvector column + GIN index to products table

## Definition of Done
- [ ] GET /search endpoint exists and returns correct schema
- [ ] Full-text search works (test: "laptop" returns products with "laptop" in name/desc)
- [ ] Category filter works
- [ ] Price filter works
- [ ] Pagination works (test: page 1 + page 2 don't overlap)
- [ ] Migration runs: alembic upgrade head succeeds
- [ ] pytest tests/ -v → 0 failures
- [ ] pytest tests/test_search.py --benchmark-only → p95 < 200ms

## Technical Constraints
- Use PostgreSQL tsvector/tsquery (not ILIKE — too slow)
- Use existing SQLAlchemy Session pattern (not raw SQL)
- Use existing Pydantic response schema pattern
- Do NOT modify existing endpoints

## Self-Correction Instructions
- If a test fails: read the full error, trace to root cause, fix
- If migration fails: check existing migration chain in alembic/versions/
- If benchmark fails: run EXPLAIN ANALYZE on the query, add appropriate index
- If stuck 3+ iterations on same error: try a completely different approach

## If Not Achievable
If after 25 iterations you cannot complete:
1. Create BLOCKED.md: what was attempted, what failed, what's needed
2. Output <promise>BLOCKED</promise>

## Completion Signal
When ALL items in Definition of Done are checked, output:
<promise>COMPLETE</promise>
EOF
```

### Step 1 — Launch the loop
```bash
/ralph-loop "$(cat PROMPT.md)" --max-iterations 30 --completion-promise "COMPLETE"
```

### Step 2 — Monitor (optional)
```bash
# Watch git commits accumulate
watch -n 30 git log --oneline -10

# Check state file
cat .claude/.ralph-loop.local.md
```

### Step 3 — Morning review
```bash
# See everything that changed
git log main..HEAD --oneline      # All commits in the loop
git diff main                      # Full diff vs before

# Verify for yourself
pytest tests/ -v                  # Does it actually pass?
alembic upgrade head               # Does the migration work?
curl http://localhost:8000/search?q=test   # Does it actually work?

# Review for issues (see Module 08 checklist)
```

---

## Workflow 3: Parallel Audit + Fix (Multi-Agent)

**Situation**: You need to assess and remediate issues across an entire codebase. Work decomposes by file or concern.

### Step 1 — Parallel audit (3 agents simultaneously)
Send one message with all three agent invocations:

```
Agent 1 — Security audit (Explore):
"Read every file in app/auth/ and app/routers/. 
 Find: SQL injection risks, missing authentication checks, 
 hardcoded secrets, unvalidated input from request body.
 Return: {file, line, issue_type, severity, description} for each finding."

Agent 2 — Performance audit (Explore):  
"Read app/routers/, app/services/, app/repositories/.
 Find: N+1 query patterns, missing database indexes (by reading models.py),
 synchronous operations in async context.
 Return: {file, line, issue_type, estimated_impact, description} for each finding."

Agent 3 — Test coverage audit (Explore):
"Read all files in tests/. Read all files in app/routers/.
 For each route in app/routers/, identify: is there a test for the success path? 
 For error paths (400, 401, 404, 500)?
 Return: {endpoint, tested_cases, missing_cases} for each endpoint."
```

### Step 2 — Synthesize findings
All three agents complete. You read their outputs and create a prioritized fix list:

```
"Based on these audit results:
 [paste Agent 1 output]
 [paste Agent 2 output]
 [paste Agent 3 output]

 Create AUDIT_FINDINGS.md with:
 - Critical (fix before next deploy): [list]
 - High (fix this sprint): [list]
 - Medium (fix next sprint): [list]
 - Low (add to backlog): [list]

 For each finding include: file, line, issue, one-line fix description."
```

### Step 3 — Fix in parallel batches
Group non-overlapping fixes and run in parallel:

```
Batch 1 (different files, safe to parallelize):
  Agent A: "Fix all security findings in app/auth/routes.py [from AUDIT_FINDINGS.md]"
  Agent B: "Fix all N+1 queries in app/repositories/product_repository.py"
  Agent C: "Write missing tests for GET /products and GET /products/{id}"

→ Review each agent's diff separately
→ Merge when satisfied
```

### Step 4 — Verify
```bash
pytest tests/ -v              # All tests pass
mypy app/ --strict            # No new type errors
bandit -r app/ -ll            # No new security issues
git diff main | wc -l         # Sanity check: change size is expected
```

---

## Workflow 4: Debugging Production Issue (Targeted + Methodical)

**Situation**: Something broke in production. You need root cause and fix quickly.

```
"Production issue: POST /payments returns 500 intermittently (2–5% of requests).
 Error from logs:
   stripe.error.IdempotencyError: Keys must be unique for each request...
 
 Stack trace:
   File "app/services/payment_service.py", line 143, in create_payment
     response = stripe.PaymentIntent.create(**params)

 Before proposing any fix:
 1. Read app/services/payment_service.py (focus on create_payment method)
 2. Read app/routers/payments.py (how create_payment is called)
 3. Explain: when would IdempotencyError occur? 
             What in the current code could cause it intermittently?
 4. Show the specific code path that creates this condition

 Then: propose 3 possible fixes with tradeoffs
 Then: implement the one you recommend
 Then: write a test that would have caught this (verify it passes)"
```

---

## Choosing the Right Workflow

```
                         Is the task well-defined?
                        /                          \
                      Yes                           No
                       |                             |
           Does it need iteration?           Start conversational
          /                       \          to define it first
        Yes                        No
         |                          |
     Use Ralph Loop           Use conversational
     (autonomous)             (single session)
         |
Does it decompose into parallel subtasks?
         |
        Yes → Use multi-agent within the loop
         |
        No → Single-agent Ralph Loop
```

---

## The 30-Minute Starter Workflow

For engineers just starting with AI-assisted coding:

**Week 1 — Conversational only:**
- Use Claude for one task per day that you'd spend >30 minutes on
- Spec it out, let Claude implement, verify the diff
- Build intuition for what Claude does well/poorly

**Week 2 — Add context engineering:**
- Write CLAUDE.md for your main project
- Add 5 items to your allow list (remove friction for common operations)
- Notice how much less repeating yourself you do

**Week 3 — First Ralph Loop:**
- Pick a bounded, testable task (one feature, clear acceptance criteria)
- Write a PROMPT.md with all 5 required sections
- Run with `--max-iterations 15` as a safety net
- Review the output carefully

**Week 4 — Multi-agent:**
- Next code review: spawn 3 parallel agents for security/performance/test-coverage
- Notice how much ground you cover in parallel

---

## The Compounding Effect

Each technique multiplies the others:

```
Base (no AI): 1× productivity

+ Conversational: 2–3× (faster implementation, better autocomplete)

+ Context Engineering: 3–4× (no repeated explaining, consistent patterns)

+ Ralph Loop: 5–10× (overnight autonomous work on bounded problems)

+ Multi-Agent: 10–20× (parallel workstreams, parallel review)

+ Good verification habits: multiplier preserved
  (bugs don't eat the gains; trust is maintained)
```

The ceiling isn't tool capability — it's prompt quality and verification discipline.

---

## Reference Card

```
SITUATION → TOOL

"One feature, interactive"    → Conversational (spec → implement → verify)
"Complex/iterative feature"   → Ralph Loop (PROMPT.md → /ralph-loop → review)
"Parallel audit/remediation"  → Multi-Agent (spawn 3+ agents in one message)
"Production bug"              → Debug pattern (root cause first, then fix)
"Project onboarding"          → CLAUDE.md (write once, use every session)
"Repeated configuration"      → /update-config (hooks + permissions)
"External system access"      → MCP server (database, GitHub, web search)
"Consistent behavior"         → Memory system (feedback + project facts)

SHORTCUT COMMANDS
  /ralph-loop "..."  --max-iterations N --completion-promise "TEXT"
  /cancel-ralph
  /plan             → review before execute
  /compact          → save context window
  /clear            → fresh session (CLAUDE.md + memory survive)
  /fast             → Opus with faster output
  /config           → edit settings live
```

---

## What This Curriculum Has Built

After completing this vault:

```
01 Setup          → Zero-friction environment, precise permissions
02 Context Eng.   → Claude always knows your project
03 Ralph Loop     → Autonomous overnight development
04 MCP Servers    → Claude with database, GitHub, web access  
05 Hooks          → Automated behaviors, custom enforcement
06 Multi-Agent    → Parallel workstreams, 5–20× throughput
07 Prompt Eng.    → Precise specs = precise code
08 Verification   → Own what AI ships, catch what AI misses
09 This module    → Combine all techniques by situation
```

The transformation isn't "Claude writes my code." It's:
**You design precisely. Claude executes reliably. You verify rigorously. The loop compounds.**

→ Return to: [[00_OVERVIEW]]
