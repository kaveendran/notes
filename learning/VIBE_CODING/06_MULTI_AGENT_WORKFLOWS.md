# 06 — Multi-Agent Workflows: Parallelism and Orchestration

Parent: [[00_OVERVIEW]]

> **Core Insight**: A single Claude session is sequential. Multi-agent workflows break tasks into parallel streams — each subagent has its own context, tools, and focus. The orchestrator delegates and synthesizes; subagents execute. The result is 5x–20x throughput on tasks that decompose naturally.

---

## The Mental Model

```
Single session:
  Task A → Task B → Task C → Task D  (sequential, one context window)

Multi-agent:
  Task A ──┐
  Task B ──┼── Orchestrator ── Synthesize ── Result
  Task C ──┘
  (parallel, independent context windows)
```

**When it's worth it:**
- Tasks are independent (no task needs output of another before starting)
- Tasks are large enough that parallel savings justify coordination overhead
- You need multiple expert "modes" simultaneously (e.g., security review + performance review + code review)

**When it's NOT worth it:**
- Tasks are sequential by nature (design → implement → test)
- Tasks are small (coordination overhead > task time)
- Tasks need shared context (fighting the split)

---

## The Agent Tool

The `Agent` tool spawns a subagent with its own context window. Available agent types are specialized:

```
Orchestrator (you) spawns subagents:
  → Explore     — fast codebase search and navigation
  → Plan        — architecture and implementation planning
  → claude      — general-purpose catch-all
  → voltagent-lang:*    — language-specific specialists
  → voltagent-infra:*   — infrastructure/DevOps specialists
  → voltagent-data-ai:* — data/AI specialists
```

**Basic pattern:**
```
"Research X" → spawn Explore or research agent
"Implement X in Python" → spawn voltagent-lang:python-pro
"Design the architecture" → spawn Plan agent
"Set up CI/CD" → spawn voltagent-infra:deployment-engineer
```

---

## Parallel Agent Invocation

The highest-leverage pattern: spawn multiple independent subagents in a single message turn.

### Example: Comprehensive Code Review

Instead of doing a linear review:
```
# Sequential (slow)
"Review auth.py for security issues"
[wait]
"Review auth.py for performance issues"
[wait]
"Review auth.py for test coverage"
```

Spawn all three simultaneously:
```
# Parallel (fast — all run concurrently)
Agent 1: "Security audit of auth.py — find injection vulnerabilities, 
          missing input validation, token exposure. Return findings with
          severity (critical/high/medium), line numbers, remediation."

Agent 2: "Performance audit of auth.py — find N+1 queries, 
          inefficient loops, blocking I/O. Return findings with
          estimated impact and fix."

Agent 3: "Coverage audit of auth.py — which branches, edge cases, 
          error paths are untested? Return a test backlog with 
          priority order."
```

All three run while you wait for one response. You synthesize their outputs.

---

## Decomposition Patterns

### Pattern 1: Divide by File/Module

```markdown
Orchestrator prompt:
"Audit the entire authentication system for security vulnerabilities.
 The system spans 4 files: 
 - auth/routes.py (HTTP endpoints)
 - auth/services.py (business logic)  
 - auth/models.py (database models)
 - auth/middleware.py (JWT verification)
 
 Spawn 4 parallel Explore agents, one per file.
 Synthesize all findings into a prioritized remediation list."
```

### Pattern 2: Divide by Concern

```markdown
Orchestrator prompt:
"Prepare this FastAPI service for production. Spawn 3 parallel agents:
 1. Infrastructure agent: write Dockerfile + docker-compose.yml + k8s manifests
 2. CI/CD agent: write GitHub Actions workflow with test + lint + build + deploy
 3. Observability agent: add structured logging, Prometheus metrics endpoints, 
    and health check endpoints to the service
 
 Each agent should work independently. I'll review and integrate."
```

### Pattern 3: Research + Implement

```markdown
# Step 1 — parallel research
Spawn 2 agents simultaneously:
  Agent A: "Research the current best practices for rate limiting in FastAPI (2025). 
            Find: recommended libraries, comparison of token bucket vs sliding window, 
            example implementations. Return structured findings."
  
  Agent B: "Read the current auth/routes.py and describe every endpoint: 
            path, method, auth required, current rate limiting (if any). 
            Return as a table."

# Step 2 — implement (after both complete)
"Based on these research findings [A] and this endpoint inventory [B], 
 implement rate limiting on all auth endpoints using [library]. 
 Apply per-IP limits to /register, per-user limits to /login."
```

---

## Worktree Isolation

For changes that could conflict, use `isolation: "worktree"`. This gives each agent its own git worktree (separate branch, separate working directory).

```
Agent 1: "Implement the new user schema migration"  [isolation: worktree]
Agent 2: "Refactor the auth service to use the new token format"  [isolation: worktree]

→ Each agent gets its own branch
→ No file conflicts between parallel agents
→ You merge the branches after review
```

**When to use worktrees:**
- Agents will write to the same files
- You want to review each change independently before merging
- Exploratory work where you might discard some branches

**When NOT to use worktrees:**
- Read-only research agents (no writes = no conflict)
- Agents writing to different parts of the codebase

---

## Orchestrator Instructions That Work

The orchestrator prompt is the highest-leverage document. Key elements:

```markdown
# Orchestrator prompt structure

## Goal
[What the final output should be — specific and measurable]

## Decomposition
[Exactly which subtasks go to which agents]

## Agent Briefings
For each agent:
  - What they need to know (no more)
  - What they should NOT do (to avoid overlap)
  - What format to return results in

## Synthesis Instructions
[How you'll combine the outputs]
[What to do if agents return conflicting information]

## Completion Criteria
[How you know you're done]
```

### Real Example: API Documentation Generation

```markdown
## Goal
Generate complete OpenAPI documentation for the payments service.

## Decomposition
Spawn 3 agents in parallel:

Agent 1 — Route Scanner (Explore):
  Task: Find every @router.get/post/put/delete in payments/
  Return: Table of {method, path, function_name, file:line}

Agent 2 — Schema Scanner (Explore):
  Task: Find every Pydantic model in payments/schemas.py
  Return: Table of {model_name, fields, field_types, validators}

Agent 3 — Docstring Auditor (Explore):
  Task: Find every route handler that has NO docstring in payments/
  Return: List of {function_name, file:line, http_method, path}

## Synthesis
After all 3 return:
  - Cross-reference routes with schemas (which route uses which schema)
  - For routes missing docstrings: generate docstring from function signature + schema
  - Write complete openapi.yaml

## Completion
openapi.yaml passes `swagger-cli validate openapi.yaml` with zero errors.
```

---

## Subagent Specialization Reference

Choose the right agent for the job:

| Task | Best Agent |
|------|-----------|
| Find files, symbols, patterns | `Explore` |
| Design architecture, plan approach | `Plan` |
| Python API / service code | `voltagent-lang:python-pro` |
| TypeScript / Next.js | `voltagent-lang:typescript-pro` or `voltagent-lang:nextjs-developer` |
| React components | `voltagent-lang:react-specialist` |
| SQL optimization | `voltagent-data-ai:database-optimizer` |
| Docker / containers | `voltagent-infra:docker-expert` |
| Kubernetes | `voltagent-infra:kubernetes-specialist` |
| CI/CD pipelines | `voltagent-infra:deployment-engineer` |
| Security review | `voltagent-infra:security-engineer` |
| LLM / AI systems | `voltagent-data-ai:llm-architect` |
| Data pipelines | `voltagent-data-ai:data-engineer` |
| REST API design | `voltagent-core-dev:api-designer` |
| Full feature (DB + API + UI) | `voltagent-core-dev:fullstack-developer` |
| Web research | `voltagent-research:research-analyst` |

---

## Multi-Agent + Ralph Loop

Combine them: Ralph Loop for iteration, subagents for parallelism within each iteration.

```
Ralph Iteration 1:
  Orchestrator receives prompt
  → Spawns: test-writer agent + implementation agent (parallel)
  → Test writer: writes failing tests for all requirements
  → Implementation agent: writes code that passes the tests
  → Both complete → integration check → commit
  
Ralph Iteration 2 (if tests fail):
  Orchestrator sees failures
  → Spawns: root-cause agent + fix-attempt agent (parallel)
  → Continues until <promise>COMPLETE</promise>
```

This pattern is most effective when tasks have a clear TDD structure: tests are the success criterion, and implementation + testing can be parallelized.

---

## Context Isolation Principle

**Each subagent starts with zero context from the parent conversation.**

This is a feature, not a bug:
- Subagent isn't distracted by conversation history
- Smaller, focused context = faster, cheaper responses
- Independent judgment, not anchored to your framing

**Implication**: Prompts to subagents must be self-contained. Include:
- What the goal is (not "continue the work from above")
- What files/paths are relevant
- What format to return results in
- What NOT to do (scope limits)

**Common mistake:**
```
❌ "Based on what we discussed earlier, implement the auth module"
   → Agent has no idea what you discussed

✅ "Implement JWT auth for FastAPI. Requirements:
   - POST /auth/login returns {access_token, refresh_token}
   - POST /auth/refresh accepts refresh_token, returns new access_token
   - Middleware validates Bearer token on protected routes
   - Use python-jose for JWT, passlib[bcrypt] for passwords
   - Write pytest tests for all endpoints
   Return: list of files created/modified"
```

---

## Reporting Results Back

Subagent results return to you (the orchestrator). You synthesize and decide next steps.

```
Good synthesis patterns:

1. Consolidate findings:
   "Agent 1 found X, Agent 2 found Y. Combined: [merged list]"

2. Resolve conflicts:
   "Both agents found the same file but different issues. 
    Investigating the overlap before implementing fixes."

3. Sequential next step:
   "Research complete. Now implementing based on findings from Agents 1+2."
```

---

## Gotchas / Traps

- **Subagents can't communicate with each other.** All coordination goes through you. If Agent A's output needs to inform Agent B, sequence them, don't parallelize.
- **Subagent results can be wrong.** Especially for research agents. Verify key claims before implementing based on them.
- **Worktree branches pile up.** After a worktree session, clean up: `git branch -d <branch>` for any branches you didn't merge.
- **Token costs multiply.** 10 parallel agents × 50K tokens each = 500K tokens. Valuable, but watch costs on long research tasks.
- **Rate limits on the API.** Many parallel subagents can hit Anthropic API rate limits. If you're spawning 10+ agents simultaneously, you may see delays.

## Resources

- [Claude Code Agent Tool Reference](https://docs.anthropic.com/en/docs/claude-code/sub-agents)
- [Anthropic Multi-Agent Patterns](https://docs.anthropic.com/en/docs/build-with-claude/agents)
- [VoltAgent Subagent Ecosystem](https://github.com/voltagent/voltagent)

→ Next: [[07_PROMPT_ENGINEERING_FOR_CODE]]
