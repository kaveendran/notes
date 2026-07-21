# 08 — Verification and Trust: Owning AI-Generated Code

Parent: [[00_OVERVIEW]]

> **Core Insight**: AI writes the code; you own it. The diff review is non-negotiable. "It passed the tests" is not the same as "it's correct." Verification is the discipline that separates vibe coding that ships to production from vibe coding that ships bugs.

---

## The Trust Hierarchy

Not all AI output deserves the same scrutiny:

```
Trust Level 1 (low scrutiny):
  - Read-only operations (search, analysis, explanation)
  - Tests added for new behavior (tests describe intent)
  - Documentation updates

Trust Level 2 (normal scrutiny):
  - New files in clearly bounded modules
  - Code that matches a pattern you specified exactly

Trust Level 3 (high scrutiny):
  - Modifications to existing logic
  - Security-sensitive code (auth, encryption, input handling)
  - Database migrations (irreversible)
  - Infrastructure changes (affects prod environment)
  - Code that touches money, privacy, access control

Trust Level 4 (verify manually):
  - Any code you don't understand after reading
  - Code in modules you don't own
  - "Clever" solutions to problems you thought were simple
```

The scrutiny level is about risk and reversibility, not about Claude's capability.

---

## The Diff Review Protocol

Every time Claude writes or modifies code, read the full diff before accepting it.

```bash
# See everything that changed
git diff HEAD

# See only staged changes
git diff --staged

# Per-file view
git diff HEAD -- path/to/file.py

# Visual diff (if you use VS Code)
# Source Control panel → click any changed file
```

### What to check in the diff

**For new code:**
- [ ] Does it implement exactly what I asked for? (Not more, not less)
- [ ] Are there any hardcoded values that should be configurable?
- [ ] Are there any `# TODO` or `# FIXME` left in?
- [ ] Are error cases handled?
- [ ] Is there any code I wouldn't have written this way — and if so, do I understand why Claude's approach differs?

**For modified existing code:**
- [ ] Did it change anything I told it not to change?
- [ ] Did it change anything I didn't mention (side effects)?
- [ ] Is the git diff minimal? (A 200-line diff for a "2-line fix" is a red flag)
- [ ] Do all existing tests still pass? (`git stash` the change, run tests, apply change, run tests again)

**For migrations:**
- [ ] Does it do what you intended in both directions (up and down)?
- [ ] Are column types correct for the data they'll hold?
- [ ] Could this migration fail on a real table (data type conflict, constraint violation)?
- [ ] Is there an index for every foreign key?

---

## Red Flags in AI-Generated Code

These patterns appear frequently in AI code. Each is worth explicit attention:

### 1. Silent Failure
```python
# AI loves this pattern — swallows exceptions silently
try:
    result = risky_operation()
except Exception:
    pass  # ← This hides bugs forever

# Better:
try:
    result = risky_operation()
except SpecificException as e:
    logger.warning("Expected failure: %s", e)
    return None  # Explicit about what happens
```

### 2. Optimistic Assumption
```python
# AI assumes the happy path
user = get_user(user_id)
name = user.name  # ← What if user is None?

# Better:
user = get_user(user_id)
if user is None:
    raise UserNotFoundError(user_id)
name = user.name
```

### 3. N+1 Query
```python
# AI writes readable code that's a database massacre
users = db.query(User).all()
for user in users:
    posts = db.query(Post).filter(Post.user_id == user.id).all()
    # ← 1 query for users + N queries for posts

# Better:
users = db.query(User).options(joinedload(User.posts)).all()
# ← 1 query with JOIN
```

### 4. Placeholder That Ships
```python
# "Implement later" that becomes permanent
def calculate_discount(user, cart):
    # TODO: implement actual discount logic
    return 0  # ← Returns to prod, stays forever
```

### 5. Test That Always Passes
```python
def test_user_creation():
    user = create_user("test@example.com")
    assert user is not None  # ← This test proves nothing
    
# Better:
def test_user_creation():
    user = create_user("test@example.com")
    assert user.email == "test@example.com"
    assert user.id is not None
    assert user.created_at is not None
    # Verify in DB too
    fetched = get_user(user.id)
    assert fetched.email == user.email
```

### 6. Security Shortcuts
```python
# AI sometimes takes the "works" path instead of the "secure" path
password_hash = hashlib.md5(password.encode()).hexdigest()  # ← MD5 is broken for passwords

# Or:
query = f"SELECT * FROM users WHERE email = '{email}'"  # ← SQL injection

# Or:
token = str(uuid.uuid4())  # ← UUIDs are fine for IDs, not for auth tokens
```

---

## Testing AI-Generated Code

Tests from Claude prove intent, not correctness. You must also:

### Run tests, don't just check that they were written
```bash
pytest tests/ -v --tb=short

# Full coverage check
pytest tests/ --cov=app --cov-report=term-missing

# Run only the tests for the new code
pytest tests/test_feature_x.py -v
```

### Add an adversarial test

For every feature, write one test case that should FAIL if the implementation is wrong:
```python
# Claude wrote tests for the happy path
# You add:
def test_rate_limit_enforced():
    """If rate limiting is missing, this test passes 6 requests — it should fail on 6th."""
    client = TestClient(app)
    for i in range(5):
        r = client.post("/auth/login", json=valid_credentials)
        assert r.status_code == 200
    
    # 6th request MUST be rate-limited
    r = client.post("/auth/login", json=valid_credentials)
    assert r.status_code == 429
    assert "Retry-After" in r.headers
```

### Manual golden-path test

For HTTP endpoints, always do at least one manual curl:
```bash
# Test the actual endpoint, not just the test client
curl -X POST http://localhost:8000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "test@example.com", "password": "correctpass"}'
  
# Verify the response is what you expect
# Verify error cases work too
curl -X POST http://localhost:8000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "test@example.com", "password": "wrongpass"}'
```

---

## The Static Analysis Layer

Before committing, run static analysis:

```bash
# Python
mypy app/ --strict          # Type errors Claude may have introduced
ruff check . --fix          # Style + common bugs
bandit -r app/              # Security-specific issues

# TypeScript
npx tsc --noEmit            # Type errors
npx eslint src/             # Style + common bugs

# Go
go vet ./...                # Suspicious constructs
staticcheck ./...           # More advanced analysis
```

These catch categories of issues that look "fine" in a diff but are wrong:
- Unused variables/imports
- Type mismatches that only appear at runtime
- Missing error handling
- Hardcoded credentials (bandit catches these)

---

## When to Push Back on Claude's Solution

Don't just accept the first solution. Push back when:

**The solution is more complex than the problem:**
```
"The implementation you wrote is 200 lines. 
 I expected ~20 lines for this feature.
 Walk me through why this complexity is necessary."
```

**The solution introduces new dependencies:**
```
"You added 3 new packages. 
 Can we achieve the same thing with libraries already in requirements.txt?"
```

**The solution changes things you didn't ask about:**
```
"You refactored the UserRepository while fixing the bug.
 Revert to only fixing the bug described.
 Refactoring is a separate task."
```

**You don't understand the solution:**
```
"Explain line 47. What is this doing and why is it necessary?
 If you can't explain it simply, we need a different approach."
```

**The solution feels overly "clever":**
```
"This works but it's hard to follow.
 Rewrite it to be more explicit, even if slightly longer.
 Future maintainers need to understand it."
```

---

## Code Review Checklist (AI-Assisted Work)

Use before merging any Claude-written code:

**Correctness**
- [ ] Does it implement the requirements exactly?
- [ ] Have I tested the happy path manually?
- [ ] Have I tested at least 2 error cases manually?
- [ ] Do all existing tests still pass?

**Safety**
- [ ] No SQL injection / input handling issues
- [ ] No credentials or secrets in code
- [ ] No `try/except: pass` patterns
- [ ] No hardcoded environment-specific values

**Completeness**
- [ ] No `# TODO` left in
- [ ] No `raise NotImplementedError`
- [ ] Error paths return appropriate codes/messages
- [ ] New code has tests

**Side Effects**
- [ ] Only the files I expected were changed
- [ ] No unrelated refactoring snuck in
- [ ] Database migrations are reversible

**Ownership**
- [ ] I understand every non-trivial line
- [ ] I could explain the implementation to a colleague
- [ ] I would write this code myself if I had to maintain it

---

## The Ownership Principle

This is the most important rule in this entire curriculum:

> **You own every line of code in your repository, regardless of who wrote it.**

When a bug is found in AI-generated code, "Claude wrote it" is not a defense. You reviewed and merged it. The code is yours.

This doesn't mean vibe coding is bad — it means:
- Review every diff as if you wrote it
- Understand the logic before merging
- Add your own tests for your own confidence
- If you can't understand it: ask Claude to explain it, then simplify it

The engineers who get the most out of AI coding tools are the ones who maintain high review standards, not the ones who skip review to ship faster.

---

## Practical Workflow Integration

```bash
# 1. Prompt Claude for the change
# 2. Claude writes code
# 3. Review the diff:
git diff HEAD

# 4. Run tests:
pytest tests/ -v

# 5. Run static analysis:
mypy app/ && ruff check .

# 6. Test manually (at least the happy path):
curl ...

# 7. If anything is wrong, push back before committing:
# (don't commit broken code "to fix later")

# 8. Commit only when satisfied:
git add -p   # add interactively — review each hunk
git commit -m "feat: [description of what you actually verified]"
```

---

## Gotchas / Traps

- **"Tests pass" is not "code is correct."** Tests only verify what was tested. Look at what wasn't tested.
- **Accepting large diffs without reading them** is how security vulnerabilities get merged.
- **Ralph Loop output especially.** 20 iterations of autonomous work = 20x more to review. The value of the loop is autonomous implementation; the cost is more careful review at the end.
- **Type checkers don't run in Claude's head.** AI-generated Python often has subtle type errors that only `mypy --strict` catches.
- **AI is overconfident.** If Claude says "this is correct," it still needs verification. Claude is not running your tests. You are.

## Resources

- [The Code Review That Saved Us (Martin Fowler)](https://martinfowler.com/articles/ship-smarts-code-review.html)
- [OWASP Top 10 — common security mistakes to check for](https://owasp.org/Top10/)
- [bandit — Python security linter](https://bandit.readthedocs.io/)

→ Next: [[09_COMPLETE_WORKFLOWS]]
