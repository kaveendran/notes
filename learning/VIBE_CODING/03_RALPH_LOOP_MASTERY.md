# 03 — Ralph Loop Mastery: Autonomous Iterative Development

Parent: [[00_OVERVIEW]]

> **Core Insight**: Ralph Loop = the same prompt, fed back to Claude each time it tries to exit. Claude sees its own previous work (in files and git history) and incrementally improves. The loop does not stop until your completion promise is fulfilled or max iterations is reached. This converts a "one-shot" request into a "keep trying until done" agent.

---

## The Ralph Wiggum Technique

Named after Ralph Wiggum from The Simpsons — the character who keeps trying despite setbacks. Pioneered by **Geoffrey Huntley** ([ghuntley.com/ralph](https://ghuntley.com/ralph)).

### The Core Bash Loop (conceptual)
```bash
while :; do
  cat PROMPT.md | claude-code --continue
done
```

### The Claude Code Plugin Implementation
Instead of an external loop, the plugin uses a **Stop Hook** that intercepts Claude's exit attempt and re-injects the same prompt. This all happens inside your current session.

```
Iteration 1:
  → Claude receives prompt
  → Works on task, modifies files
  → Tries to exit
  → Stop hook intercepts!
  → Same prompt fed back
  
Iteration 2:
  → Claude receives SAME prompt
  → Sees files modified in iteration 1
  → Sees git history of iteration 1's commits
  → Continues/refines/fixes
  → Tries to exit
  → Stop hook intercepts again!

Iteration N:
  → Claude outputs <promise>COMPLETE</promise>
  → Stop hook detects completion phrase
  → Loop terminates
  → You review the result
```

**Key insight**: Claude is NOT talking to itself. The loop re-injects an external prompt. What makes it "self-referential" is that Claude can see its own previous work in the filesystem.

---

## Quick Start

```bash
# Start a Ralph Loop in your current Claude Code session
/ralph-loop "Build a REST API for todos with CRUD, validation, and tests. Output <promise>COMPLETE</promise> when all tests pass." --completion-promise "COMPLETE" --max-iterations 20
```

```bash
# Cancel an active loop
/cancel-ralph
```

---

## Command Reference

### `/ralph-loop`

```
/ralph-loop "<prompt>" [--max-iterations N] [--completion-promise TEXT]
```

| Option | Description | Default |
|--------|-------------|---------|
| `--max-iterations N` | Stop after N iterations | Unlimited |
| `--completion-promise TEXT` | Stop when Claude outputs this text | None |

**Always set `--max-iterations` as a safety net.** Without it, a stuck loop runs forever.

### `/cancel-ralph`

Removes the `.claude/.ralph-loop.local.md` state file. Use when a loop gets stuck or you need to stop mid-run.

---

## How to Write a Ralph-Effective Prompt

This is the highest-leverage skill. A bad Ralph prompt will produce bad code in circles. A good one will produce a complete feature while you sleep.

### Structure of a Great Ralph Prompt

```markdown
# Task: [Clear one-line description]

## Requirements
[Numbered list of specific, testable requirements]

## Technical Constraints
[Things that must not be changed, libraries to use/avoid, etc.]

## Definition of Done
[Exact criteria for when the task is complete]
- [ ] All requirements implemented
- [ ] Tests written and passing
- [ ] Specific files created/modified
- [ ] [Any other verifiable criteria]

## Self-Correction Instructions
- If tests fail: read the error, fix the root cause, run tests again
- If you're stuck after 3 attempts at something: try a different approach
- If a dependency is missing: install it and continue

## Completion Signal
When ALL items in Definition of Done are true, output:
<promise>COMPLETE</promise>
```

### Real Example: Add Authentication to FastAPI App

```markdown
# Task: Add JWT authentication to the FastAPI user service

## Requirements
1. POST /auth/register — accepts {email, password}, creates user, returns {access_token, user_id}
2. POST /auth/login — accepts {email, password}, returns {access_token, refresh_token}
3. POST /auth/refresh — accepts {refresh_token}, returns new {access_token}
4. GET /users/me — requires Bearer token, returns current user profile
5. Passwords stored as bcrypt hashes (never plaintext)
6. Access tokens: 15 min TTL. Refresh tokens: 30 days TTL.

## Technical Constraints
- Use python-jose for JWT
- Use passlib[bcrypt] for password hashing
- Use existing User SQLAlchemy model in app/models/user.py
- Do NOT change existing endpoints
- Add Alembic migration if schema changes needed

## Definition of Done
- [ ] All 4 endpoints work (tested with httpx test client)
- [ ] Passwords are hashed in database (verify in test)
- [ ] Expired tokens return 401
- [ ] Missing/invalid tokens return 401
- [ ] pytest tests/ runs with 0 failures
- [ ] coverage is >= 80% for new code

## Self-Correction Instructions
- If a test fails: read the full error message, trace back to root cause, fix it
- If import fails: install the missing package with pip
- Run `pytest tests/test_auth.py -v` after each significant change to get fast feedback

## Completion Signal
After ALL tests pass with zero failures, output:
<promise>COMPLETE</promise>
```

---

## The 4 Prompt Principles

### 1. Clear Completion Criteria (Measurable)
The loop CANNOT self-terminate without knowing when it's done. Criteria must be objectively testable.

```
❌ "Make the API robust"
✅ "All 23 pytest tests pass with 0 failures"

❌ "Improve performance"  
✅ "Response time for /search is < 200ms (verified with locust)"

❌ "Write good documentation"
✅ "Every public function has a docstring; mkdocs build runs without errors"
```

### 2. Incremental Goals (Phases)
Large tasks should be broken into phases so Claude can make progress and verify each step:

```markdown
## Phases
Phase 1: Database schema + migrations (complete when: alembic upgrade head succeeds)
Phase 2: CRUD repository layer (complete when: unit tests for repos pass)
Phase 3: Service layer + validation (complete when: service tests pass)
Phase 4: HTTP endpoints (complete when: integration tests pass)
Phase 5: Documentation (complete when: API docs auto-generate)
Output <promise>COMPLETE</promise> when ALL phases are done.
```

### 3. Self-Correction Instructions
Tell Claude what to do when things go wrong. Without this, it may spiral:

```markdown
## When Stuck
- If same error appears 3+ times: try a different approach
- If a test is impossible to pass with current design: redesign
- If a dependency conflict: check pyproject.toml, resolve systematically
- If >10 iterations without progress: document what you tried and why it failed
```

### 4. Escape Hatches
For tasks that might be impossible:

```markdown
## If Not Achievable
If after 15 iterations you cannot complete the task:
1. Create BLOCKED.md documenting: what was attempted, what failed, what you'd need to continue
2. Output <promise>BLOCKED</promise>
```

Then use `--completion-promise "COMPLETE"` OR `--max-iterations 20` (whichever fires first).

---

## Using PROMPT.md Files

For complex or reusable tasks, store prompts in files:

```bash
# Create the prompt file
cat > PROMPT.md << 'EOF'
# Task: Add pagination to all list endpoints
[... full prompt ...]
EOF

# Start Ralph loop from file
/ralph-loop "$(cat PROMPT.md)" --max-iterations 30 --completion-promise "COMPLETE"
```

For repeated tasks (e.g., "add endpoint"), maintain a prompt template library:

```
project/
├── .claude/
│   └── prompts/
│       ├── add-endpoint.md
│       ├── add-migration.md
│       └── security-audit.md
```

---

## Windows Setup (Critical)

Ralph Loop uses a Bash stop hook. On Windows, this requires Git Bash to be configured correctly.

**Symptom of misconfiguration:**
```
wsl: Unknown key 'automount.crossDistro'
Error: execvpe(/bin/bash) failed
```

**Fix**: Edit the hooks.json to use Git Bash explicitly:

```bash
# Find the hooks file
ls "$env:USERPROFILE\.claude\plugins\cache\claude-plugins-official\ralph-loop\"
# Navigate into the version folder, find hooks/hooks.json
```

Edit `hooks/hooks.json`:
```json
{
  "hooks": {
    "Stop": [{
      "command": "\"C:/Program Files/Git/bin/bash.exe\" ${CLAUDE_PLUGIN_ROOT}/hooks/stop-hook.sh"
    }]
  }
}
```

**Important**: Use `Git/bin/bash.exe` (the PATH-aware wrapper), NOT `Git/usr/bin/bash.exe` (raw MinGW bash without utilities).

**Verify Git Bash works:**
```powershell
& "C:\Program Files\Git\bin\bash.exe" -c "echo 'Git Bash works'"
```

---

## Real-World Results (Geoffrey Huntley's reports)

- 6 repositories generated overnight at Y Combinator hackathon
- One $50,000 contract completed for $297 in API costs
- Entire programming language ("cursed") built over 3 months
- Pattern: overnight Ralph loop on greenfield project → working prototype by morning

**The economics**: Claude Sonnet at ~$3/MTok. A 20-iteration loop of 10K tokens/iteration = 200K tokens ≈ $0.60. For a feature that would take a senior engineer 4 hours — that's transformative leverage.

---

## Monitoring a Running Loop

While a Ralph Loop runs, you can:
1. Watch files change in your editor (git status, git diff)
2. See Claude's output in the terminal
3. Check `.claude/.ralph-loop.local.md` for loop state
4. Cancel at any time with `/cancel-ralph`

**Good signs:**
- Test count growing (adding tests)
- Git commits being made
- Error messages changing (different error = making progress)

**Bad signs (intervention needed):**
- Same error appearing in every iteration
- No file changes between iterations
- Test count decreasing

---

## After the Loop Completes

1. **Review the diff carefully.** `git diff main` — read every changed file.
2. **Run tests manually.** Don't trust the loop's own test reports.
3. **Check for assumptions.** Claude may have made design choices that need review.
4. **Look for shortcuts.** Especially: hardcoded values, skipped edge cases, `# TODO` comments.
5. **Commit only what you'd own.** Delete or fix anything you wouldn't write yourself.

---

## Gotchas / Traps

- **`--completion-promise` uses exact string matching.** `COMPLETE` ≠ `complete`. Be precise.
- **Don't use Ralph for exploratory work.** If you don't know what success looks like, Ralph will loop forever.
- **Set max-iterations ALWAYS.** Even if you set a completion promise, network issues or model strangeness can cause the promise to never fire.
- **Ralph is not magic.** A task that requires 3 days of human senior engineer work won't finish in 20 iterations. Use phases. Break it down.
- **Files changed in loop are yours.** The output is your codebase. Review it.

## Resources

- [Geoffrey Huntley — Ralph Wiggum Technique (original)](https://ghuntley.com/ralph/)
- [Ralph Orchestrator (for managing multiple Ralph loops)](https://github.com/mikeyobrien/ralph-orchestrator)
- [Geoffrey Huntley's Claude Code config](https://ghuntley.com/specs/)

→ Next: [[04_MCP_SERVERS]] — extending Claude's toolset
