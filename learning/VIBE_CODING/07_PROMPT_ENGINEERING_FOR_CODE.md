# 07 — Prompt Engineering for Code: Precision Over Verbosity

Parent: [[00_OVERVIEW]]

> **Core Insight**: Vague prompts produce vague code. Precise prompts produce precise code. The discipline is learning to specify WHAT you want, the CONSTRAINTS it must satisfy, and HOW you'll verify it — before asking Claude to write a line.

---

## The Core Principle

Every prompt implicitly answers three questions:
1. **What?** — the behavior to implement
2. **Within what?** — the constraints and boundaries
3. **How proven?** — the verification criterion

If any of these is missing, Claude fills in the gap with its best guess. Sometimes the guess is right. Often it's slightly off, and you spend time correcting it.

```
Bad (missing all three):
  "Add search to the users endpoint"

Good (all three present):
  "Add case-insensitive partial-match search to GET /users.
   Query param: ?search=<string>, filters on name and email fields.
   Use existing User.query pattern. Return same UserResponse schema.
   New Alembic migration for full-text index on (name, email).
   Tests: empty search returns all, partial match returns subset, 
          no match returns []. Run with pytest tests/test_users.py."
```

---

## The 8 Core Patterns

### Pattern 1: The Specification Pattern

Convert intent into a numbered requirements list. Each requirement should be independently verifiable.

```markdown
**Intent:** "Add rate limiting to login"

**Specification prompt:**
"Add rate limiting to POST /auth/login with these requirements:
 1. Max 5 attempts per IP per 15 minutes
 2. On 6th attempt: return 429 with Retry-After header = seconds until window resets
 3. Counter stored in Redis with key 'ratelimit:login:{ip}'
 4. Reset counter on successful login
 5. Window is sliding (not fixed) 
 Tests: attempt 5 times → succeeds. Attempt 6th → 429 with Retry-After.
 After 15 minutes → counter resets, new attempt succeeds."
```

Why it works: Claude can check each numbered item as a box to tick. Vague intent leaves Claude making architectural decisions you might not want.

---

### Pattern 2: The Constraint Pattern

Explicitly name what must NOT change alongside what should.

```markdown
"Refactor the PaymentService class to use dependency injection.

MUST NOT change:
- Public method signatures (other services call these)
- Database schema
- Existing test coverage (all existing tests must still pass)
- Error types raised (callers depend on these)

MAY change:
- Internal implementation details
- Constructor signature
- Private method names
- Import structure

Success: pytest passes, mypy --strict passes, no public API changes."
```

Why it works: Without explicit constraints, Claude "improves" things you didn't ask it to improve. The refactor touches your public API. Existing callers break.

---

### Pattern 3: The TDD Pattern

Write tests before code. Forces specification thinking before implementation.

```markdown
"Implement the UserNotificationService using TDD:

Phase 1 — TESTS ONLY (do not write implementation yet):
  Write failing tests for:
  - send_welcome_email(user_id) — sends to correct address, uses template 'welcome'
  - send_password_reset(user_id, token) — link contains token, expires in 1h
  - batch_send(user_ids, template) — sends N emails, returns {sent: N, failed: [ids]}
  - send_welcome_email(nonexistent_id) — raises UserNotFoundError
  Commit with message 'test: failing tests for UserNotificationService'

Phase 2 — IMPLEMENTATION:
  Now implement UserNotificationService to make all tests pass.
  Use existing EmailClient from app/infrastructure/email.py.
  Commit with message 'feat: implement UserNotificationService'

Output <promise>COMPLETE</promise> when all tests are green."
```

Why it works: Claude can't shortcut. Tests exist before code, so the implementation is driven by the tests, not the other way around.

---

### Pattern 4: The Role Pattern

Frame Claude as a domain expert reviewing with a specific lens.

```markdown
"Act as a senior security engineer conducting a code review.
 Review app/auth/ with this specific lens:

 ONLY report findings in these categories:
 1. Injection vulnerabilities (SQL, command, LDAP)
 2. Authentication bypass risks
 3. Token/session security issues
 4. Missing input validation at trust boundaries
 5. Secrets or credentials in code

 For each finding:
 - Severity: critical / high / medium / low
 - File and line number
 - What can go wrong (attack scenario)
 - Remediation (specific code change)

 Do NOT comment on code style, architecture, or performance.
 Do NOT suggest improvements outside the security scope."
```

Why it works: Unbounded review prompts produce generic output. The role pattern focuses the lens and filters the output format.

---

### Pattern 5: The Output Format Pattern

Specify exactly what format the response should take. Especially important for long responses.

```markdown
"Audit the API for missing authentication checks.

Return ONLY a markdown table with columns:
| Endpoint | Method | Requires Auth | Currently Protected | Risk |
|----------|--------|--------------|--------------------|----|

If every endpoint is properly protected, return exactly:
'AUDIT COMPLETE: all endpoints protected.'

Do not include explanations, recommendations, or any text outside the table."
```

Why it works: Structured output is directly usable. Narrative output must be parsed.

---

### Pattern 6: The Phased Delivery Pattern

Break complex work into phases with commits between each phase. Prevents long silent work sessions.

```markdown
"Build the inventory management module in phases:

Phase 1: Database layer
  - Write models/inventory.py with Item, Stock, Transaction models
  - Write Alembic migration
  - Write repository/inventory_repository.py with CRUD methods
  - Tests: all repository methods tested with in-memory DB
  → Commit after Phase 1 passes: 'feat: inventory database layer'

Phase 2: Service layer  
  - Write services/inventory_service.py
  - Business logic: reorder point calculation, stock reservation
  - Tests: unit tests mocking repository
  → Commit: 'feat: inventory service layer'

Phase 3: HTTP endpoints
  - Write routers/inventory.py with CRUD endpoints
  - Input validation schemas
  - Integration tests with test client
  → Commit: 'feat: inventory API endpoints'

Output <promise>COMPLETE</promise> after Phase 3 integration tests pass."
```

Why it works: You can inspect progress at each phase boundary. If Phase 1 is wrong, you catch it before Phase 2 is built on top of it.

---

### Pattern 7: The Examples Pattern

Show the behavior you want with concrete input/output examples. Eliminates ambiguity better than descriptions.

```markdown
"Write a function `parse_log_line(line: str) -> LogEntry | None`.

Examples:
  Input:  '2025-01-15 14:23:07 [ERROR] auth.service: Invalid token for user_id=42'
  Output: LogEntry(timestamp=datetime(2025,1,15,14,23,7), level='ERROR', 
                   module='auth.service', message='Invalid token for user_id=42')

  Input:  '2025-01-15 14:23:07 [INFO] scheduler: Task completed in 0.23s'
  Output: LogEntry(timestamp=datetime(2025,1,15,14,23,7), level='INFO',
                   module='scheduler', message='Task completed in 0.23s')

  Input:  'This is not a log line'
  Output: None

  Input:  '[WARN] missing timestamp prefix'
  Output: None

Use regex for parsing. LogEntry is a dataclass.
All 4 examples must pass as doctests."
```

Why it works: No ambiguity about edge cases. The examples ARE the spec.

---

### Pattern 8: The Debug Pattern

For bug fixes, force root-cause investigation before solutions.

```markdown
"The /users/{id} endpoint intermittently returns 500 errors.
 Error log: 'sqlalchemy.exc.DetachedInstanceError: Instance <User at 0x...> 
             is not bound to a Session'

 Before writing any fix:
 1. Read routers/users.py, services/user_service.py, repositories/user_repository.py
 2. Explain exactly WHY the DetachedInstanceError occurs in this codebase
 3. Show the specific code path that triggers it
 4. List 3 possible fixes with tradeoffs

 Then implement the fix you recommend.
 Verify: write a test that would have caught this bug (and now passes)."
```

Why it works: Claude's first instinct is to add `expire_on_commit=False` everywhere. The debug pattern forces it to understand the specific cause before guessing at solutions.

---

## Prompt Anatomy Cheatsheet

```
┌─────────────────────────────────────┐
│           COMPLETE PROMPT           │
├─────────────────────────────────────┤
│ 1. TASK (1 sentence)                │
│    "Add full-text search to..."     │
├─────────────────────────────────────┤
│ 2. REQUIREMENTS (numbered list)     │
│    1. Behavior A                    │
│    2. Behavior B                    │
│    3. Edge case C                   │
├─────────────────────────────────────┤
│ 3. CONSTRAINTS (what NOT to touch)  │
│    - Do not change X                │
│    - Do not add dependency Y        │
│    - Public API must stay the same  │
├─────────────────────────────────────┤
│ 4. CONTEXT (only what's needed)     │
│    - Use existing X in path/to/file │
│    - Follow pattern Y in this repo  │
├─────────────────────────────────────┤
│ 5. VERIFICATION (how you'll check)  │
│    - pytest tests/test_X.py         │
│    - mypy --strict passes           │
│    - Manual check: do A, expect B   │
└─────────────────────────────────────┘
```

---

## Anti-Patterns to Avoid

### "Figure it out"
```
❌ "Make the auth system better"
✅ "Add refresh token rotation: each use of a refresh token 
    invalidates it and returns a new one"
```

### Vague success criteria
```
❌ "Write good tests for the auth module"
✅ "Write tests for auth module achieving ≥90% branch coverage. 
    pytest --cov=app/auth --cov-fail-under=90"
```

### Unbounded scope
```
❌ "Refactor the database layer"
✅ "Extract raw SQL queries in user_repository.py (lines 45–89) 
    into parameterized queries. Change ONLY that file."
```

### Asking for opinions instead of implementations
```
❌ "What do you think is the best approach for caching?"
✅ "Implement Redis caching for GET /products with 5-minute TTL.
    Use cache-aside pattern. Key: 'products:{page}:{page_size}'"
```

### Over-constraining the solution space
```
❌ "Use exactly this algorithm: [500-word description of algorithm]"
✅ "Implement product search with sub-200ms response time.
    Current solution (full-table scan) takes 800ms on 100K products.
    Use whatever indexing or caching approach achieves the target."
```

---

## Prompting for Different Task Types

### New feature
```
Template:
  "Build [feature]. Requirements: [numbered list].
   Technical context: [relevant existing code/patterns].
   Must not: [list constraints].
   Tests: [exact test criteria].
   Done when: [verification command]."
```

### Bug fix
```
Template:
  "Fix [bug description]. 
   Reproduce: [exact steps].
   Expected: [correct behavior].
   Actual: [current behavior + error].
   
   First: identify root cause (read [relevant files]).
   Then: implement fix.
   Then: write regression test."
```

### Refactor
```
Template:
  "Refactor [scope] to [goal].
   Preserve: [what must not change].
   Target quality: [what success looks like].
   Verify: [all existing tests still pass]."
```

### Performance optimization
```
Template:
  "Optimize [endpoint/function].
   Current: [benchmark — e.g., p95 = 800ms on 1K records].
   Target: [p95 < 100ms].
   Constraint: do not change the response schema or semantics.
   Profile first: [how to benchmark] before proposing changes."
```

---

## The Mental Checklist

Before sending any non-trivial prompt, ask:

- [ ] Could someone else read this prompt and build the SAME thing I have in mind?
- [ ] Is "done" observable? (Can I verify it without reading the code?)
- [ ] Did I specify what must NOT change?
- [ ] Did I point to the relevant existing code/patterns?
- [ ] Is the scope bounded? (Could Claude interpret this as "rewrite everything"?)

If any box is unchecked: add that information before sending.

---

## Gotchas / Traps

- **Long prompts ≠ better prompts.** A 500-word prompt with contradictions is worse than a 100-word precise one. Clarity beats length.
- **"Write tests" without specifying what to test** = Claude writes happy-path tests only. Always specify edge cases you care about.
- **Ambiguous pronouns.** "Refactor it to use the new pattern" — what's "it"? What's "the new pattern"? Be explicit.
- **Asking for "best practices" without context** = generic advice, not project-specific implementation.
- **Single-turn debugging** rarely works for complex bugs. Use the debug pattern to force investigation before solution.

## Resources

- [Anthropic Prompt Engineering Guide](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [Simon Willison — My LLM codegen workflow](https://simonwillison.net/2025/Mar/11/using-llms-for-code/)
- [Harper Reed — Effective prompting patterns](https://harper.blog/2025/02/16/my-llm-codegen-workflow-atm/)

→ Next: [[08_VERIFICATION_AND_TRUST]]
