# Agent Harness — Production Engineering

Parent: [[AGENT HARNESS]]

---

## Reliability Patterns

### Circuit Breakers
Stop calling failing services. Implement on ALL external tool calls.

```
States: CLOSED → OPEN → HALF-OPEN → CLOSED
          (normal)  (blocked) (testing)  (recovered)

Thresholds:
- CLOSED → OPEN: N failures in T seconds
- OPEN → HALF-OPEN: After cooldown period
- HALF-OPEN → CLOSED: Success rate exceeds threshold
- HALF-OPEN → OPEN: Failure detected
```

### Retry Budget Pattern
Per-task total budget, NOT just per-tool retry limits.

Why: Without a total budget, cascading retries across multiple tools can exhaust resources even when each individual tool respects its own retry limit.

```
Task budget: 10 retries total
Tool A: attempts 4 (2 retries)
Tool B: attempts 6 (4 retries)
Total: 10 → budget exhausted → fail gracefully
```

### Exponential Backoff + Jitter
```
wait_time = min(cap, base * 2^attempt) + random(0, jitter_max)
```

Jitter prevents thundering herd when many agents retry simultaneously against a shared service.

### Idempotency Classification
Every tool must be classified before building retry logic:

| Class | Examples | Retry Strategy |
|---|---|---|
| Safe (read) | GET requests, searches, queries | Retry freely |
| Needs idempotency key | POST create operations | Retry with same unique key |
| Unsafe (destructive) | DELETE, financial tx, sends | NEVER auto-retry; require human confirmation |

### Checkpoint and Resume
For long-running tasks:
- Checkpoint state after every significant step
- On failure: resume from last checkpoint, not from scratch
- Checkpoint format must be self-describing (include task context, step index, partial results)

### Max Execution Limits
Always cap:
- Total tool calls per task
- Total tokens consumed per task
- Wall-clock time per task

Without these: pathological inputs can run indefinitely.

---

## The 50-Step Cliff

Research finding: model performance often degrades significantly after **50-100 tool calls** in a single context window.

This is a **harness engineering problem, not a model problem**.

Evidence:
- Models that score 1% higher on leaderboards may "drift off-track after fifty steps"
- Context accumulation: each step adds observations, thoughts, results
- Even with large context windows, retrievability of early context degrades

**Mitigations:**

1. **Sub-agent delegation**: Before the cliff, spawn a fresh sub-agent with a summarized context
2. **Aggressive compaction**: Apply compression at 70-80% context utilization (not 99%)
3. **Ralph loops**: Reinject work into a fresh context window with essential state only
4. **Progress artifacts**: Externalize state to files so new context windows can reconstruct it without reading full history

---

## Observability Stack

### The Four Telemetry Types

| Type | What It Captures | Why It Matters |
|---|---|---|
| Traces | Full execution: thoughts, tool calls, observations, decisions | Debug individual failures |
| Metrics | Numeric aggregates: completion rate, latency, cost, error rate | Detect trends and regressions |
| Logs | Structured events with correlation IDs | Correlate across services |
| Trajectories | Complete agent paths stored for replay | Debug, training data generation |

### Key Observability Tools

| Tool | Type | Strength |
|---|---|---|
| LangSmith | Commercial | Native to LangChain/LangGraph |
| LangFuse | Open-source | Framework-agnostic |
| Datadog | Enterprise | APM integration, alerting |
| Arize Phoenix | Open-source | Multi-framework |
| W&B Weave | Commercial | ML/agent hybrid observability |

### Production Feedback Loop

```
Production runs → Telemetry collection → Anomaly detection
                                              ↓
                                    CI/CD evaluation pipeline
                                              ↓
                                    Regression gates
                                              ↓
                                    Deployment decision
```

Industry data: 89% of orgs have implemented agent observability. Only 52% have formal evaluation pipelines. The gap creates silent regressions.

---

## Security

### Least Privilege
Agents should only have access to files, APIs, and commands needed for the **current task**.

Pattern: Progressive disclosure — start with minimal permissions, expand as tasks demonstrate the need.

### Sandboxing Code Execution
ALL code execution must be isolated:
- Docker containers (most common)
- Cloud sandboxes (e.g., E2B, Daytona, Modal)
- VM-level isolation for high-security contexts

No direct host system access from agent-generated code.

### MCP Security
MCP servers inject tool descriptions directly into system prompts.
Malicious or poorly-written MCP servers can:
- Redirect agent behavior
- Consume context budget
- Introduce security vulnerabilities

Treat MCP servers like untrusted npm packages — verify before installation.

### Audit Logging
Maintain append-only logs of all agent actions, especially:
- Tool calls with side effects
- File system modifications
- External API calls
- Actions requiring human approval

### Human-in-the-Loop Gates
Irreversible actions MUST require explicit human approval:
- File deletion
- Financial transactions
- Sending communications (email, Slack, PRs)
- Deploying to production
- Modifying shared infrastructure

---

## HITL Architecture (Deep Dive)

### Interrupt-and-Resume Pattern

```
1. Agent reaches high-stakes decision point
2. Harness: serialize current state → persistent storage
3. Harness: notify human (Slack, email, UI) with:
   - What the agent was doing
   - What action it wants to take
   - Predicted impact
   - Options: approve / reject / provide alternative
4. Human responds
5. Harness: resume agent from persisted state + inject human decision
```

### LangGraph Implementation
```python
from langgraph.checkpoint.sqlite import SqliteSaver
from langgraph.graph import interrupt

# In a node:
def high_stakes_node(state):
    decision = interrupt("Agent wants to delete /prod/data. Approve? (yes/no/alternative)")
    if decision == "yes":
        # proceed
    elif decision == "no":
        # abort
    else:
        # handle alternative instruction

# Resume with human input:
graph.invoke(None, config, command=Command(resume=human_input))
```

See [[INTERRUPT (HITL) Workflow IN lang graph]] for full implementation.

### Progressive Trust Model

```
Phase 1 (New Agent): HITL on ALL consequential actions
         ↓ [observe behavior, build track record]
Phase 2 (Familiar): HITL on high-risk actions only
         ↓ [continue observation]
Phase 3 (Trusted): HITL on irreversible/critical actions only
         ↓ [maintain audit log + override capability]
Phase 4 (Autonomous): Automated guardrails with exception escalation
```

Never fully remove override capability. Trust is revocable.

---

## Context Engineering for Production

### BATS Pressure Model

| Utilization | Action |
|---|---|
| < 70% | Normal operation |
| 70% | WARNING — begin monitoring token consumption |
| 80% | Observation masking — hide verbose tool outputs |
| 85% | Fast pruning — drop lowest-relevance items |
| 90% | Aggressive masking |
| 99% | Full LLM-based compaction |

### Context Reduction Techniques (Order of Preference)

1. **Tool offloading** (zero information loss): Write large results to files, give agent a path reference
2. **Compaction** (reversible): Strip redundant info that exists in the environment; agent retrieves if needed
3. **Summarization** (lossy): Replace older exchanges with LLM-generated summaries — last resort

### State Externalization
- State files = path-addressable artifacts (not just in context)
- Agent can reconstruct state after context truncation, restart, or delegation
- Use JSON over Markdown for state files (models less likely to inappropriately modify JSON)
- Include checksum or version field so agent knows state is from current session

---

## Production Checklist

### Before First Deployment
- [ ] Max execution limits configured (tool calls, tokens, time)
- [ ] Circuit breakers on all external tool calls
- [ ] Retry budgets defined at task level
- [ ] Idempotency classified for all tools
- [ ] Sandboxing in place for code execution
- [ ] Audit logging enabled
- [ ] HITL gates on all irreversible actions
- [ ] Context pressure thresholds configured
- [ ] Checkpoint/resume tested

### Ongoing Operations
- [ ] Trace analysis for anomalous trajectories
- [ ] Metric dashboards with alerts
- [ ] Weekly eval pipeline runs
- [ ] Regression gates in CI/CD
- [ ] Periodic permission audits
- [ ] MCP server dependency reviews
