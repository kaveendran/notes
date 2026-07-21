# AgentPlane — Reference Architecture

> Working name. The core idea: a control plane for agent fleets where agents are the primary unit of composition, not workflow nodes.

Related: [[AGENT HARNESS]] | [[00_CURRICULUM_INDEX]] | [[17_PRODUCTION_DEPLOY]]

---

## The Problem This Exists to Solve

As of 2026, the agent tooling market has split into two camps that don't overlap:

**Camp A — Workflow tools that added agents** (n8n, Dify, Zapier)
- Great input/output routing
- Visual workflow builders
- Agents are just nodes inside a workflow
- You configure the workflow, the agent adapts
- Pain: agent logic and routing logic are entangled. Change one, risk breaking the other.

**Camp B — Agent tools that added management** (LangSmith Fleet, AgentOps, Langfuse)
- Great observability and tracing
- Permission controls, HITL inbox
- Agents are the primary unit
- Pain: no input routing, no output triggers, no cross-agent topology, locked to one framework

**The gap nobody has filled:**

> A platform where agents are the primary unit AND there is a full production layer wrapping each agent — configurable inputs, configurable outputs, cross-agent communication, unified dashboard — without forcing you into one framework or one workflow paradigm.

The specific capabilities that don't exist in any single tool today:
- Visual agent mesh topology (see ALL your agents and their communication flows)
- Native A2A + MCP protocol support in a UI
- Input router that can feed any trigger type to any agent
- Output trigger engine configurable per agent, per condition
- Framework-agnostic (bring your LangGraph agent, your CrewAI agent, your plain FastAPI agent)
- Two-tier UX: code-first for engineers, form-first for non-technical users
- Multi-environment per agent (dev/staging/prod configs as first-class)

---

## The Architectural Thesis

**Separate the concerns that every production agent system has, but no one tool manages:**

```
┌─────────────────────────────────────────────────────────────────────┐
│                       CONCERN SEPARATION                             │
│                                                                       │
│  INPUT CONCERNS        AGENT CONCERNS       OUTPUT CONCERNS          │
│  ─────────────         ──────────────       ───────────────          │
│  What triggers it      What it knows        Where results go         │
│  What format           What tools it has    What conditions          │
│  Which agent           How it reasons       What format              │
│  Auth/rate limit       What memory          Retry policy             │
│                                                                       │
│                    MESH CONCERNS                                      │
│                    ─────────────                                      │
│                    Which agents it can call                           │
│                    What protocols it speaks (A2A, MCP, ACP)          │
│                    Delegation topology                                │
│                    Discovery & routing                                │
└─────────────────────────────────────────────────────────────────────┘
```

**The fundamental rule**: changing an agent's routing should not require changing its logic. Changing an agent's logic should not break its routing. These are separate layers.

---

## Platform Architecture: 9 Layers

```
                        ┌────────────────────────────────┐
                        │         CONTROL PLANE          │
                        │  Auth · Registry · Secrets     │
                        │  Versioning · Environments     │
                        └────────────────────────────────┘
                                        │
              ┌─────────────────────────┼──────────────────────────┐
              ▼                         ▼                          ▼
   ┌──────────────────┐    ┌────────────────────────┐   ┌──────────────────┐
   │  LAYER 2         │    │  LAYER 4               │   │  LAYER 5         │
   │  INPUT ROUTER    │───►│  AGENT MESH            │──►│  OUTPUT TRIGGER  │
   │  (Ingress)       │    │  (A2A + MCP + ACP)     │   │  ENGINE (Egress) │
   └──────────────────┘    └────────────┬───────────┘   └──────────────────┘
                                        │
                           ┌────────────▼───────────┐
                           │  LAYER 3               │
                           │  AGENT REGISTRY        │
                           │  (Config per agent)    │
                           └────────────┬───────────┘
                                        │
                           ┌────────────▼───────────┐
                           │  LAYER 6               │
                           │  EXECUTION ENGINE      │
                           │  (Runtime + State)     │
                           └────────────┬───────────┘
                                        │
              ┌─────────────────────────┼──────────────────────────┐
              ▼                         ▼                          ▼
   ┌──────────────────┐    ┌────────────────────────┐   ┌──────────────────┐
   │  LAYER 7         │    │  LAYER 8               │   │  LAYER 9         │
   │  OBSERVABILITY   │    │  HITL CONTROL CENTER   │   │  MARKETPLACE     │
   │  & COST          │    │  (Approvals + Audit)   │   │  & TEST HARNESS  │
   └──────────────────┘    └────────────────────────┘   └──────────────────┘
```

---

## Layer 1: Control Plane

The invisible foundation. Everything else depends on this.

### Identity & Auth
```
Users       → email/SSO login, API keys
Workspaces  → team-level namespace (all agents, secrets, configs)
Agents      → their own identity (used in A2A Agent Cards)
Runs        → attributed to a user + thread + agent
```

### Secret Vault
Centralized credential store. Agents reference secrets by name, never by value in config.

```yaml
# Agent config references secret by name
secrets:
  - ANTHROPIC_API_KEY        # resolved at runtime from vault
  - SLACK_BOT_TOKEN          # injected into tool, never into prompt
  - POSTGRES_URL
```

Secret types:
- API keys (Anthropic, OpenAI, Tavily, etc.)
- OAuth tokens (per-user, per-team)
- Database connection strings
- Webhook signing secrets

### Environment Management
Every agent has three config snapshots: `dev`, `staging`, `prod`. Promote by copying config with override points.

```
dev   → LocalShellBackend, MemorySaver, low rate limits, all tools allowed
staging → StoreBackend, PostgresSaver, medium limits, HITL on destructive tools  
prod  → StoreBackend, PostgresSaver, strict limits, HITL on ALL side-effect tools
```

Promotion: `dev → staging → prod` with diff view showing what changes.

### Agent Versioning
Every save of an agent config creates a snapshot. Roll back to any prior version. Compare versions side-by-side.

```
v1.0  →  initial research agent
v1.1  →  added analyst subagent
v1.2  →  tightened permissions
v1.3  →  current
```

---

## Layer 2: Input Router (Ingress)

The ingress layer. Accepts any trigger type, normalizes it, routes it to the right agent.

### Input Types

| Input Type | Trigger | Use Case |
|---|---|---|
| **REST API** | `POST /run/{agent-id}` | Programmatic calls from your app |
| **Webhook** | Unique URL per agent | GitHub push, Stripe event, Jira update |
| **Form** | Generated UI from schema | Non-technical users submit structured tasks |
| **Schedule / Cron** | Time expression | Daily reports, weekly digests, monitoring |
| **File Upload** | Multipart POST | CSV, PDF, images for analysis |
| **Email** | Inbound email address | Forward email → agent processes it |
| **Slack** | Slash command or message | `/research Stripe` in Slack |
| **Teams/Discord** | Bot command | Same pattern as Slack |
| **Database Change** | CDC trigger (Debezium) | Row inserted → agent reacts |
| **Message Queue** | Kafka / SQS / RabbitMQ consumer | Event-driven agent triggers |
| **Frontend Chat** | Embedded chat widget | End-user chat interface for any agent |
| **Streaming** | SSE / WebSocket | Real-time bidirectional input |
| **Manual / Dashboard** | "Run" button in UI | Human-triggered from control plane |

### Input Configuration Per Agent

Each agent has an **Inputs** tab in its config. Add any number of input sources:

```yaml
# Logical representation of input config
inputs:
  - type: webhook
    name: "GitHub PR events"
    url: https://platform.example.com/webhooks/abc123  # auto-generated
    auth: hmac_sha256                                   # verify signature
    filter: "payload.action == 'opened'"               # only new PRs
    transform:
      - extract: payload.pull_request.body             # map to agent input
      - prepend: "Review this PR: "
    
  - type: schedule
    name: "Daily market digest"
    cron: "0 9 * * MON-FRI"                            # 9am weekdays
    timezone: "America/New_York"
    input_template: "Generate today's market digest for {{date}}"
    
  - type: form
    name: "Research request form"
    schema:
      fields:
        - name: company_name
          type: text
          label: "Company to research"
          required: true
        - name: research_depth
          type: select
          options: ["quick", "standard", "deep"]
          default: "standard"
        - name: output_format
          type: select
          options: ["executive_summary", "detailed_report", "bullet_points"]
    form_url: https://platform.example.com/forms/research-request  # shareable

  - type: email
    name: "Email inbox trigger"
    address: research-agent@workspace.agentplane.io   # auto-assigned
    filter: "subject contains 'Research Request'"
    transform:
      - extract: body
      - prepend: "Research request via email: "
```

### Input Router Logic

```
Incoming trigger
       ↓
Auth / signature verification
       ↓
Filter conditions evaluated (pass/drop)
       ↓
Transform applied (map to agent input format)
       ↓
Rate limit check (per-input source, per-agent)
       ↓
Enqueue to agent run queue
       ↓
Return: {run_id, thread_id, status: "queued"}
```

### Routing Rules (Multi-Agent Dispatch)

One input can route to different agents based on payload content:

```yaml
routing_rules:
  - condition: "payload.type == 'financial_analysis'"
    agent: analyst-agent
  - condition: "payload.type == 'research'"
    agent: research-agent
  - condition: "payload.priority == 'urgent'"
    agent: fast-agent          # cheaper/faster model
  - default:
    agent: general-agent
```

---

## Layer 3: Agent Registry

The catalog of all agents in the workspace. This is the central config store.

### Agent Config Schema

```yaml
# Full agent config (simplified)
id: research-agent-v2
name: "Market Intelligence Researcher"
description: "Researches companies and produces structured briefs"
framework: deepagents           # deepagents | langgraph
version: "1.3"
environment: prod               # which env is active

# Model
model:
  provider: anthropic
  name: claude-sonnet-4-6
  temperature: 0
  max_retries: 6
  max_input_tokens: 90000

# Prompt
system_prompt: |
  You are a senior equity research analyst...

# Memory
memory:
  - path: /memories/user-prefs.md
    scope: user                 # user | agent | org
    access: readwrite

# Tools
tools:
  - name: web_search
    enabled: true
    description_override: null  # use default docstring
  - name: get_financial_data
    enabled: true

# Subagents
subagents:
  - name: researcher
    model: anthropic:claude-haiku-4-5-20251001
    tools: [web_search]
    description: "Research a focused question..."

# Permissions
permissions:
  - operations: [read, write]
    paths: ["/workspace/**"]
    mode: allow
  - operations: [read, write]
    paths: ["/**"]
    mode: deny

# HITL
hitl:
  checkpointer: postgres
  rules:
    - tool: post_to_slack
      interrupt: true
    - tool: send_email
      allowed_decisions: [edit, reject]

# Rate limits
limits:
  max_tool_calls_per_run: 200
  max_model_calls_per_run: 50
  timeout_seconds: 600

# Backend
backend:
  type: composite
  routes:
    /memories/**: {type: store, namespace: user_scoped}
    /research/**:  {type: store, namespace: agent_scoped}
    /**:           {type: state}

# Skills
skills:
  - path: /skills/dcf-valuation/
  - path: /skills/swot-analysis/

# Mesh (which agents this agent can call)
mesh:
  can_call: [analyst-agent, writer-agent]
  protocol: a2a
```

### Framework Adapters

The registry abstracts over framework differences. Each adapter translates the canonical config into framework-specific calls:

| Framework | Adapter | What It Does |
|---|---|---|
| Deep Agents | `DeepAgentsAdapter` | Calls `create_deep_agent()` with mapped config; uses LangGraph runtime under the hood |
| LangGraph | `LangGraphAdapter` | Compiles a `StateGraph` from the canonical agent config; wraps with `create_react_agent` or custom graph |

Both adapters share the same config schema — the dashboard config UI is identical for both. Deep Agents is the recommended default (higher-level API, built-in subagents/skills/HITL); LangGraph is used when you need direct graph control (custom state, branching, parallel nodes).

---

## Layer 4: Agent Mesh (Cross-Agent Communication)

The layer that doesn't exist anywhere today in a usable form.

### Protocol Stack

```
┌─────────────────────────────────────────┐
│           AGENT MESH LAYER              │
│                                         │
│  A2A (Agent-to-Agent)                   │
│  → Peer-to-peer coordination            │
│  → Agent Cards (capability advertisement) │
│  → Task delegation between agents       │
│  → Governed by Linux Foundation / AAIF  │
│                                         │
│  MCP (Model Context Protocol)           │
│  → Agent-to-tool communication          │
│  → Tool servers shared across agents    │
│  → Governed by Linux Foundation / AAIF  │
│                                         │
│  ACP (Agent Communication Protocol)     │
│  → Agent-to-editor integration          │
│  → IDE integrations (VS Code, Zed)      │
│                                         │
│  Internal Message Bus (platform-native) │
│  → Real-time event routing              │
│  → Subagent result passing              │
│  → Status broadcasts                    │
└─────────────────────────────────────────┘
```

### Agent Cards (A2A)

Every agent registered in the platform automatically gets an Agent Card — its public capability advertisement:

```json
{
  "id": "research-agent-v2",
  "name": "Market Intelligence Researcher",
  "description": "Researches companies and produces structured briefs with citations",
  "capabilities": ["research", "competitive-analysis", "financial-summary"],
  "input_schema": {
    "type": "object",
    "properties": {
      "company_name": {"type": "string"},
      "research_depth": {"type": "string", "enum": ["quick", "standard", "deep"]}
    }
  },
  "output_schema": {...},
  "protocols": ["a2a", "acp"],
  "endpoint": "https://platform.example.com/a2a/research-agent-v2"
}
```

### Mesh Topology Configuration

In the dashboard, the **Mesh** tab per agent defines:

```yaml
mesh:
  # Which agents this agent can call (A2A)
  can_call:
    - analyst-agent       # can delegate analysis tasks
    - writer-agent        # can delegate report writing
    - general-purpose     # fallback

  # Communication pattern for subagent delegation
  delegation_pattern: orchestrator_worker   # or pipeline | fan_out | conditional

  # MCP servers available to this agent
  mcp_servers:
    - name: database-tools
      url: http://mcp-server:8000
      type: http
    - name: filesystem-tools
      command: uvx mcp-server-filesystem
      type: stdio

  # Whether this agent accepts A2A calls from external agents
  accepts_external: false
  
  # Rate limit for incoming A2A requests
  incoming_rate_limit: 10_per_minute
```

### Visual Mesh Topology View (Dashboard Feature)

A live graph visualization of your entire agent fleet:

```
[Research Agent] ──────── A2A ──────► [Analyst Agent]
       │                                      │
       │ A2A                                  │ A2A
       ▼                                      ▼
[Writer Agent] ◄──────── A2A ──────── [Fact Checker]
       │
       │ MCP
       ▼
[Database MCP Server]     [Search MCP Server]
```

Features of the topology view:
- **Live overlay**: active runs pulsing on edges, idle agents greyed
- **Click a node**: see agent config, current run status, recent traces
- **Click an edge**: see messages passing between those agents in real time
- **Filter**: show only active, show only errored, show by user, show by cost
- **Latency heatmap**: edges color-coded by average communication latency
- **Cost overlay**: node size proportional to cost in the last 24h

---

## Layer 5: Output Trigger Engine (Egress)

Every agent run produces a result. The output trigger engine defines what happens with it.

### Output Types

| Output Type | When to Use |
|---|---|
| **Webhook** | POST result to any URL — your app, another service |
| **Slack message** | Post to channel, DM, thread reply |
| **Email** | Send via SMTP / SendGrid / SES |
| **Database write** | INSERT/UPSERT to Postgres, MySQL, Mongo, Supabase |
| **File save** | Write to S3, GCS, local path, Dropbox |
| **Jira** | Create or update issue with result |
| **GitHub** | Create PR, open issue, post comment |
| **Notion** | Create or update page |
| **Calendar** | Create event (Google/Outlook) |
| **Trigger another agent** | Chain: result of Agent A becomes input of Agent B |
| **Return API response** | Synchronous: original caller gets the result |
| **SSE / WebSocket stream** | Stream result tokens to frontend in real time |
| **Dashboard notification** | Push to platform UI notification center |

### Output Trigger Configuration

Each trigger is conditional and has a transformation step:

```yaml
outputs:
  # Always: stream to the calling frontend
  - type: stream
    condition: always
    
  # On success: post summary to Slack
  - type: slack
    condition: "run.status == 'success'"
    channel: "#research-updates"
    template: |
      *Research complete: {{input.company_name}}*
      {{output.executive_summary}}
      Full report: {{output.file_url}}
    
  # On success + deep research: write to database
  - type: database
    condition: "run.status == 'success' AND input.research_depth == 'deep'"
    connection_secret: POSTGRES_URL
    table: research_reports
    mapping:
      company_name: input.company_name
      summary: output.executive_summary
      full_text: output.full_report
      run_id: run.id
      created_at: run.completed_at
      
  # On failure: notify on-call via email
  - type: email
    condition: "run.status == 'failed'"
    to: oncall@company.com
    subject: "Agent run failed: {{run.id}}"
    body: "{{run.error_message}}\n\nTrace: {{run.trace_url}}"
    
  # Chain: trigger downstream agent
  - type: trigger_agent
    condition: "run.status == 'success' AND output.requires_analysis == true"
    agent: analyst-agent
    input_mapping:
      company_name: input.company_name
      research_brief: output.full_report
```

### Conditional Logic

Conditions use a simple expression language evaluated against the run context:

```
run.status                      → 'success' | 'failed' | 'cancelled' | 'interrupted'
run.duration_seconds            → numeric
run.cost_usd                    → numeric
run.tool_calls                  → numeric
input.{field}                   → any field from the original input
output.{field}                  → any field from agent's structured output response
output.text                     → full text response
run.error_message               → set if status == failed
run.agent_name                  → name of the agent
run.user_id                     → who triggered this run
```

---

## Layer 6: Execution Engine

The runtime that actually runs agents. Abstracted from the dashboard layer.

### Components

```
┌─────────────────────────────────────────────────┐
│              EXECUTION ENGINE                    │
│                                                   │
│  Run Queue (Redis / BullMQ)                      │
│  → Receives run requests from Input Router        │
│  → Dispatches to framework adapters               │
│  → Handles concurrency limits per agent           │
│                                                   │
│  State Store (LangGraph runtime / Postgres)       │
│  → Checkpoints every agent step                   │
│  → Enables interrupt/resume for HITL              │
│  → Long-running task support                      │
│                                                   │
│  Context Manager                                  │
│  → Token counting per run                         │
│  → Compression event detection                    │
│  → Subagent spawning coordination                 │
│                                                   │
│  Execution Limits Enforcer                        │
│  → Max tool calls per run                         │
│  → Max model calls per run                        │
│  → Timeout enforcement                            │
│  → Budget cap ($ per run)                         │
└─────────────────────────────────────────────────┘
```

### Run Lifecycle

```
Input received
     ↓
Auth + rate limit check
     ↓
Config loaded (for active environment)
     ↓
Secrets injected (from vault)
     ↓
Run queued
     ↓
Framework adapter invoked
     ↓
Agent executes (streaming events emitted)
     ↓
     ├── [HITL interrupt?] → pause, notify approver, wait
     │                       resume on decision
     │
     └── [Complete] → structured output captured
                    → output triggers evaluated
                    → output triggers dispatched
                    → run record written to observability store
```

---

## Layer 7: Observability & Cost Dashboard

### Tracing: Langfuse Integration

The platform uses **Langfuse** (OSS, self-hostable at `langfuse.yourdomain.com`) as its tracing backend. LangGraph and Deep Agents are instrumented via the `langfuse-langchain` callback handler — no LangSmith API key required:

```python
from langfuse.callback import CallbackHandler

langfuse_handler = CallbackHandler(
    public_key=os.environ["LANGFUSE_PUBLIC_KEY"],
    secret_key=os.environ["LANGFUSE_SECRET_KEY"],
    host=os.environ["LANGFUSE_HOST"],              # your self-hosted instance
)

# Injected by the platform execution engine per run
result = agent.invoke(
    {"messages": [...]},
    config={"callbacks": [langfuse_handler], "run_name": run_id},
)
```

Langfuse captures automatically:
- Every model call (tokens in/out, latency, cost estimate)
- Every tool call (input args, output, duration)
- Subagent spans (nested traces)
- Context compression events
- Run-level aggregates (total cost, total tokens, success/fail)

Traces are accessible in the Langfuse UI and linked from the AgentPlane Run Detail screen via the trace URL.

---

### Trace Viewer

Per run, per agent, per user. Shows the full execution:

```
Run #a3f8d2 — research-agent — user:john@company.com — 4m23s — $0.087
├── model_request:1  (1,203 tokens in, 89 out)
│     └── tool_call: write_todos(["Research Stripe", "Analyze competitors", ...])
├── model_request:2  (1,892 tokens in, 203 out)
│     └── tool_call: web_search("Stripe revenue model 2026")
│     └── tool_call: web_search("Stripe market share payments")
├── subagent:abc123 [researcher]  ← expandable
│     ├── model_request:1  (803 tokens in, 156 out)
│     │     └── tool_call: web_search("Stripe vs Adyen comparison")
│     └── model_request:2  → final result returned
├── model_request:3  (12,431 tokens in, 1,203 out)  ← summarization fired
│     └── [context compressed: 18 messages → summary]
└── model_request:4  (8,901 tokens in, 2,104 out)  → final report
```

### Agent Fleet Dashboard

Overview across ALL agents:

| Metric | Per Agent | Fleet Total |
|---|---|---|
| Runs today | ✓ | ✓ |
| Success rate | ✓ | ✓ |
| p50 / p95 latency | ✓ | ✓ |
| Avg tool calls per run | ✓ | ✓ |
| Avg cost per run | ✓ | ✓ |
| HITL queue depth | ✓ | ✓ |
| Active runs right now | ✓ | ✓ |
| Context utilization (avg) | ✓ | — |

### Cost Controls

- **Budget cap per run** — agent stops if run would exceed $X
- **Budget cap per user per day** — user's total agent spend capped
- **Budget cap per agent per month** — agent deactivates if monthly budget hit
- **Cost anomaly alerts** — notify if run costs 3× the baseline average

### Alerts

```yaml
alerts:
  - name: "High failure rate"
    condition: "error_rate > 0.10 over 30min"
    channels: [slack:#alerts, email:oncall@]
    
  - name: "HITL queue backing up"
    condition: "hitl_queue_depth > 20"
    channels: [slack:#agent-ops]
    
  - name: "Cost spike"
    condition: "run_cost > baseline * 3"
    channels: [email:billing@]
    
  - name: "Agent offline"
    condition: "no_successful_run in 1h AND expected_runs > 0"
    channels: [pagerduty]
```

---

## Layer 8: HITL Control Center

Centralized approvals across ALL agents in the fleet.

### The Unified Inbox

One place where every pending human approval appears, regardless of which agent triggered it:

```
┌─────────────────────────────────────────────────────────────┐
│  HITL INBOX  (4 pending)                                     │
├────────┬───────────────┬───────────────────┬────────────────┤
│ Agent  │ Action        │ Requested by      │ Waiting        │
├────────┼───────────────┼───────────────────┼────────────────┤
│ resrch │ post_to_slack │ john@company.com  │ 3 min          │
│ writer │ send_email    │ sarah@company.com │ 12 min         │
│ data   │ delete_files  │ auto-trigger      │ 28 min         │
│ resrch │ post_to_slack │ mike@company.com  │ 1h 4m ⚠️       │
└────────┴───────────────┴───────────────────┴────────────────┘
```

### Approval Flow

Click any pending item to see:
- Full agent context (what was it doing, what's in the run)
- The specific tool call (arguments, preview of what will happen)
- Impact assessment (what will change, what can't be undone)
- Decision buttons: **Approve** | **Edit Args** | **Reject** | **Escalate**

### Approval Routing

Configure who sees which approvals:

```yaml
hitl_routing:
  # Slack posts: route to communications team
  - tool: post_to_slack
    reviewers: [slack-group:comms-team]
    
  # Destructive operations: route to senior engineer
  - tool: delete_*
    reviewers: [user:senior-eng@company.com]
    escalation_after: 30min
    escalate_to: [user:cto@company.com]
    
  # Email: route to sender's manager
  - tool: send_email
    reviewers: [manager_of:run.user_id]
    
  # Default: route to agent owner
  - default:
    reviewers: [agent.owner]
```

### Audit Log

Immutable, append-only record of every action:

```
2026-04-13 14:32:11  research-agent     tool_call:web_search    user:john@    run:a3f8d2
2026-04-13 14:32:44  research-agent     hitl_interrupt          tool:post_to_slack
2026-04-13 14:35:01  hitl-inbox         decision:approved       reviewer:sarah@  run:a3f8d2
2026-04-13 14:35:02  research-agent     tool_call:post_to_slack                 run:a3f8d2
2026-04-13 14:35:04  research-agent     run_completed           cost:$0.091     run:a3f8d2
```

---

## Layer 9: Marketplace & Test Harness

### Agent Marketplace

Pre-built, versioned, one-click-deploy agent blueprints:

```
┌─────────────────┬─────────────────┬────────────────────────────┐
│ CATEGORY        │ BLUEPRINT NAME  │ WHAT IT DOES               │
├─────────────────┼─────────────────┼────────────────────────────┤
│ Research        │ Deep Research   │ Multi-source web research  │
│ Research        │ Competitor Intel│ Market positioning analysis│
│ Data            │ CSV Analyst     │ EDA + charts + Slack post  │
│ Data            │ DB Monitor      │ Query + alert on anomalies │
│ Content         │ Blog Writer     │ Research + write + images  │
│ Content         │ Social Scheduler│ Multi-platform posting     │
│ Engineering     │ PR Reviewer     │ Code review + suggestions  │
│ Engineering     │ Issue Triage    │ Classify + route issues    │
│ Support         │ Ticket Router   │ Classify + assign tickets  │
│ Finance         │ Invoice Parser  │ Extract + reconcile        │
└─────────────────┴─────────────────┴────────────────────────────┘
```

Blueprints include:
- Full agent config (model, tools, prompt, subagents, memory)
- Pre-wired input triggers (webhook config, form schema)
- Pre-wired output triggers (Slack template, DB mapping)
- SKILL.md files for the domain
- AGENTS.md starter file
- README with setup steps and expected behavior

### Skill Library

Share and discover SKILL.md bundles:
- **Browse**: search by domain (finance, legal, marketing, engineering)
- **Install**: one click adds to your agent's skills directory
- **Publish**: share your own skills (private to workspace or public)
- **Version**: skills are versioned, pin to a specific version

### Test Harness

Test an agent before promoting to production:

```
┌────────────────────────────────────────────────────────┐
│  TEST HARNESS — research-agent v1.3                     │
├────────────────────────────────────────────────────────┤
│  Input:  [form / JSON / file upload]                    │
│  Tools:  [real / mock]  ← mock = predefined responses  │
│  Run in: [dev / staging]                               │
│  Compare to: [baseline: v1.2]                          │
├────────────────────────────────────────────────────────┤
│  Run ▶  |  Batch Run (10 inputs) ▶                     │
├────────────────────────────────────────────────────────┤
│  RESULTS                                               │
│  ✅ Output schema valid                                 │
│  ✅ Citations present (4 sources)                       │
│  ✅ Report format matches expected structure            │
│  ⚠️  Tool calls: 23 (baseline: 18) — +28%              │
│  ✅ Cost: $0.091 (baseline: $0.087) — acceptable       │
│  ✅ Latency: 4m12s (baseline: 4m31s) — improved        │
└────────────────────────────────────────────────────────┘
```

**Mock tools**: swap real tools for mocked responses to test agent logic without network calls or costs.

**Batch regression**: upload 20 real input examples, run against two versions, compare outputs.

**Eval criteria** (configurable per agent):
- Output contains required fields (check Pydantic schema)
- Citations present (regex / structural check)
- No hallucination markers (LLM-as-judge)
- Tool call count within expected range
- Cost within expected range

---

## Dashboard UX: Two Tiers

### Tier 1: Engineer View (Code-First)

For engineers who want full control. Shows raw config YAML/TOML with a form layer on top. Can toggle between form view and raw config at any point.

```
Agent Config → [Form View] ↔ [YAML View] toggle
Topology → React Flow graph editor with drag-and-drop connections
Input Router → JSON/YAML trigger definitions with syntax highlighting
Output Triggers → Structured form + condition expression editor
Test Harness → Full trace viewer, raw state access
```

### Tier 2: Operations View (Form-First)

For non-technical users. Only shows the fields that matter operationally. No YAML exposure.

```
"Run Agent" button              → manually trigger any input type
"Approval Inbox"                → review and approve pending HITL actions
"Agent Status Board"            → which agents are running, recent completions
"Configure my agent" wizard     → guided form: name, description, which tools, what system prompt
"Connect an input"              → pick from dropdown: Slack, email, form, schedule
"Connect an output"             → pick from dropdown: Slack, email, Notion, Jira
```

The same platform, but the complexity is hidden behind appropriate defaults for non-technical users. Engineers can always "lift the hood."

---

## Cross-Agent Communication: The Hard Part

This is the white space in the current market. Here's how the platform makes it work.

### Agent Discovery

Agents find each other through the platform's internal registry:

```python
# From inside any agent (injected as a tool)
def find_agent(capability: str) -> str:
    """Discover an agent in the fleet by capability.
    Returns the agent's A2A endpoint URL.
    """
    # Platform's registry answers: who can do 'research'?
    return registry.find_by_capability(capability)

# Agent can now call find_agent("research") → endpoint URL
# Then use A2A protocol to delegate
```

### Delegation Topology Patterns

The platform enforces one of these explicitly per agent-pair:

```
1. SUPERVISOR → WORKER
   Orchestrator delegates tasks, workers return summaries.
   Pattern: one coordinator, many specialists.
   A2A pattern: coordinator initiates, worker processes independently.

2. PIPELINE
   A → B → C (result of A feeds B, result of B feeds C)
   Each agent is a transformation stage.
   Platform handles passing output of A as input to B.

3. FAN-OUT / FAN-IN
   A delegates to B, C, D in parallel.
   Platform aggregates results before returning to A.
   A only sees the aggregated result.

4. CONDITIONAL ROUTING
   A's output determines which agent handles next step.
   If output.type == 'financial' → B.
   If output.type == 'legal' → C.
   Platform evaluates condition, routes accordingly.

5. BROADCAST
   A publishes a result to all subscribed agents.
   Multiple agents can independently react.
   No coordination required.
```

### Cross-Agent Context Isolation

Each agent in a delegation chain has its own context window. The platform enforces:

```
Main agent context:     only sees final results from subagents
Subagent A context:     only sees its own task + its own tools
Subagent B context:     completely isolated from Subagent A
```

The platform's message bus handles the passing of results, ensuring the main agent's context never accumulates the subagent's raw tool calls.

---

## Reference Implementation Stack

Since this is a reference architecture, here is a concrete tech stack to build it on:

### Backend (Control Plane + API)
```
FastAPI            → REST API for all platform operations (OSS)
PostgreSQL         → Agent configs, run records, audit logs, secret metadata (OSS)
Valkey             → Run queue (BullMQ), real-time state, pub/sub for mesh events (OSS Redis fork, Linux Foundation)
Celery             → Output trigger dispatching (async, retryable) (OSS)
langgraph-cli      → Self-hosted LangGraph server for agent execution (OSS)
Infisical          → Secret storage, self-hostable (OSS) — or OpenBao (OSS HashiCorp Vault fork)
```

### Agent Execution
```
Deep Agents SDK    → Primary execution framework (LangGraph-based, OSS)
LangGraph          → State machine execution, checkpointing (langgraph, OSS)
langgraph-cli      → Self-hosted LangGraph server (OSS, replaces LangGraph Platform)
Sandbox providers  → E2B (OSS) / Daytona (OSS) — for code execution sandboxes
```

### Frontend
```
Next.js 15         → App Router, Server Components
React Flow         → Agent mesh topology visualization
@langchain/react   → useStream hook for real-time agent output
Zustand            → Client state management
TailwindCSS        → Styling
shadcn/ui          → Component library
Monaco Editor      → YAML/JSON config editor (same as VS Code)
```

### Observability
```
Langfuse           → Trace storage, run viewer, cost tracking, evals (OSS, self-hostable)
Prometheus         → Metrics collection (OSS)
Grafana            → Dashboards + alerting (OSS)
OpenTelemetry      → Instrumentation standard (OSS)
```

### Input Router
```
FastAPI webhooks   → HTTP/webhook inputs
node-cron / APScheduler → Scheduled triggers
imaplib + SMTP     → Email inbound/outbound
Kafka consumer     → Message queue inputs
```

### Agent Mesh
```
A2A Python SDK     → Agent-to-agent protocol
MCP Python SDK     → Tool server integration
Internal Redis pub/sub → Platform-native message bus
```

---

## Scalability Architecture

### Why the Design Is Already Positioned for Scale

Three decisions in the core architecture make horizontal scaling natural:

**1. Queue-decoupled execution**

The API layer and the execution layer are separated by a queue. An incoming trigger never waits for an agent to finish — it gets enqueued and returns immediately.

```
User trigger (webhook / form / schedule)
        ↓
FastAPI receives → pushes run_request to Valkey queue
        ↓          returns {run_id, status: "queued"} immediately
Worker pool pulls from queue → executes agent
```

API instances and worker instances scale independently. A traffic spike in incoming triggers builds a queue — it doesn't crash agents.

**2. Stateless workers**

LangGraph's `PostgresSaver` checkpoints every agent step to PostgreSQL. Workers hold zero in-process state. If a worker dies mid-run, the next worker picks up from the last checkpoint and continues. This is what makes horizontal worker scaling safe — you can add or remove workers at any time without losing run state.

**3. Per-agent concurrency limits**

`max_concurrent_runs` per agent is enforced at the queue layer. One agent with a traffic spike cannot consume the entire worker pool and starve every other agent in the fleet.

---

### SSE Streaming at Scale (The Critical Problem)

Each running agent streams AG-UI events to the frontend over an open SSE connection. That connection lives on a specific API instance. But the worker executing the agent may be on a different machine. Without a fan-out layer, horizontal scaling of the API breaks streaming.

**Solution: Valkey pub/sub as the event bus between workers and API instances**

```
Worker (machine B)
  → emits AG-UI event
  → publishes to Valkey channel keyed by run_id

API instance (machine A) — user's SSE connection lives here
  → subscribed to Valkey channel for this run_id
  → receives event from pub/sub
  → forwards to the open SSE connection
```

```python
# Worker side — publish event after each agent step
async def publish_event(run_id: str, event: dict):
    await valkey.publish(f"run:{run_id}:events", json.dumps(event))

# API side — subscribe and forward to SSE response
async def stream_run(run_id: str):
    async with valkey.subscribe(f"run:{run_id}:events") as channel:
        async for message in channel:
            yield f"data: {message}\n\n"
```

With this pattern any API instance can serve any run's stream. The SSE connection and the executing worker no longer need to be on the same machine.

---

### Multi-Tenant Isolation

Every layer must enforce workspace-level isolation explicitly. A bug in one tenant's agent must not be able to read another tenant's state.

```
Layer                   Isolation mechanism
────────────────────────────────────────────────────────────
FastAPI                 JWT contains workspace_id claim — validated on every request
PostgreSQL              Row-level security policy on workspace_id column
Valkey queues           Queue names prefixed: run:{workspace_id}:{agent_id}
Valkey pub/sub          Channel names prefixed: run:{workspace_id}:{run_id}:events
LangGraph state         thread_id prefixed: {workspace_id}:{thread_id}
Langfuse traces         One Langfuse project per workspace — no cross-project leakage
Secret vault            Secrets namespaced per workspace — agents cannot reference other workspaces' secrets
```

This is not optional at scale. It must be enforced at the data layer (RLS + namespacing), not just the application layer.

---

### Per-Workspace Resource Quotas

The current architecture has per-agent limits. Multi-user scale requires per-workspace limits — otherwise one workspace can monopolize the entire worker pool.

```yaml
# Stored in workspace config, enforced by the queue layer
workspace_quotas:
  max_concurrent_runs: 10          # across all agents in this workspace
  max_queue_depth: 50              # reject new runs if workspace queue is full
  max_runs_per_day: 500            # hard daily cap
  max_cost_per_month_usd: 200      # deactivate workspace if exceeded
  max_agent_count: 25              # agents registered in this workspace
```

Enforcement:
- `max_concurrent_runs` and `max_queue_depth`: checked at queue push time by the Input Router
- `max_cost_per_month_usd`: tracked in real time via Langfuse cost data, workspace deactivated via a background Celery task when threshold is crossed
- `max_runs_per_day`: counter in Valkey, reset at midnight UTC per workspace

---

### HITL Worker Release Pattern

The most common deadlock risk at scale: agents paused waiting for human approval while holding worker slots.

**Wrong approach** — worker blocks waiting for approval decision:
```
Worker slot occupied → agent paused → waiting for human → slot wasted
(50 agents waiting for approval = 50 dead worker slots)
```

**Correct approach** — release worker on interrupt, re-queue on resume:
```
Agent hits interrupt()
        ↓
Worker serializes checkpoint to PostgreSQL
        ↓
Worker releases its slot back to the pool ← critical
        ↓
HITL event published → approver notified
        ↓
[time passes — could be hours]
        ↓
Approver submits decision
        ↓
API pushes resume_request to queue (with checkpoint_id + decision)
        ↓
Worker picks up → restores checkpoint → continues from interrupt point
```

This way 500 paused HITL agents consume zero worker slots. Workers are only occupied during active execution.

---

### Scaling Topology

```
                          [Load Balancer]
                         /               \
                 [API-1]               [API-2]        ← stateless, scale horizontally
                    |                     |
                    └──────────┬──────────┘
                               │
                      [Valkey Cluster]               ← queue + pub/sub + counters
                      /        |        \
          [Worker-1] [Worker-2] ... [Worker-N]       ← autoscale on queue depth
                      \        |        /
                       [PgBouncer]                   ← connection pooling
                           │
                    [PostgreSQL primary]              ← run state + configs + audit log
                           │
                    [PostgreSQL read replica]         ← observability queries (read-only)
                           │
                    [Langfuse server]                 ← trace storage (ClickHouse backend at scale)
                           │
                    [Celery workers]                  ← output trigger dispatch (async, retryable)
```

**Scaling rules of thumb:**
| Load signal | Action |
|---|---|
| Valkey queue depth > 20 per workspace | Add worker instances |
| API p95 latency > 200ms | Add API instances |
| PostgreSQL connection count > 80% of max | Scale up PgBouncer |
| Langfuse ingestion lag > 30s | Scale Langfuse worker replicas |

---

### Database Scaling

**PostgreSQL access patterns split into two categories:**

Write-heavy (use primary):
- Agent step checkpoints (high frequency during active runs)
- Run record creation / status updates
- HITL queue writes
- Audit log appends

Read-heavy (use read replica):
- Observability dashboard queries (aggregations, time-series)
- Run history fetching
- Fleet status overview
- Cost calculations

**PgBouncer** sits in front of both. Agent workers use transaction-mode pooling (short checkout per step). API instances use session-mode for HITL/SSE operations that need a persistent connection.

---

### Autoscaling Strategy

Workers should scale based on queue depth, not CPU. An agent waiting for a long web search is idle CPU but occupying a worker slot — CPU-based autoscaling won't see it.

```
Autoscaler logic (runs every 30s):
  queue_depth = valkey.llen("run:global:queue")
  active_workers = worker_registry.count()
  
  target_workers = ceil(queue_depth / TARGET_QUEUE_DEPTH_PER_WORKER)  # e.g. 5
  target_workers = clamp(target_workers, MIN_WORKERS, MAX_WORKERS)
  
  if target_workers > active_workers:
      scale_up(target_workers - active_workers)
  elif target_workers < active_workers - SCALE_DOWN_BUFFER:
      scale_down(active_workers - target_workers)
```

In Kubernetes: use KEDA (Kubernetes Event-Driven Autoscaler) with a Valkey scaler — it does exactly this natively.

---

## What's Still Unsolved (The Hard Problems)

Honest inventory of what the reference architecture doesn't solve cleanly:

### 1. State Schema Versioning Between Agent Types
Both Deep Agents and LangGraph share the same runtime but can define incompatible state schemas. When a Deep Agents orchestrator delegates via A2A to a raw LangGraph agent, A2A defines the message envelope but not how to map between state types. Solution: enforce a shared Pydantic output schema on all delegating agents — the caller's output schema must be compatible with the callee's input schema, validated at config save time.

### 2. Agent Trust Hierarchy
When Agent A calls Agent B via A2A, what permissions does Agent B inherit? Does Agent A's credentials propagate? This is a security question with no clean industry answer yet. Current approach: Agent B always runs with its OWN credentials. Caller identity is passed as metadata only.

### 3. Distributed HITL
If an agent is mid-execution waiting for human approval, and the process restarts — how is the checkpoint restored? Requires LangGraph checkpointer + process-external interrupt queue. Solvable but not trivial.

### 4. Cost Attribution in Multi-Agent Chains
If Agent A delegates to Agent B which delegates to Agent C — whose budget gets charged? Logical answer: propagate the original run's user/budget context through the chain. Requires A2A task metadata to carry budget attribution.

### 5. Agent Mesh Loops
Agent A calls Agent B calls Agent A → infinite loop. Need a call depth limit (already in LangGraph recursion limit) plus platform-level loop detection across A2A hops.

### 6. Real-Time Mesh Visualization at Scale
A React Flow graph with 100 active agents and 500 edges is not performant. Requires either server-side rendering of the graph state or aggressive client-side virtualization. Consider a "fleet view" (aggregate stats) as default with drill-down to topology for debugging.

---

## The Differentiator Summary

| What makes this different | vs LangSmith Fleet | vs n8n/Dify | vs Kore.ai/IBM |
|---|---|---|---|
| Input router with any trigger type | ❌ | ✅ but workflow-centric | Limited |
| Output trigger engine with conditions | Slack only | ✅ but workflow-centric | Limited |
| Visual agent mesh (A2A native) | ❌ | ❌ | ❌ |
| LangGraph-native with full production layer | LangGraph only (no routing/triggers) | Agents as workflow nodes | Limited |
| Code-first + Form-first dual UX | Code-first only | Form-first only | Form-first only |
| Per-agent environments (dev/staging/prod) | ❌ | ❌ | Enterprise only |
| Skill library + agent marketplace | ❌ | Templates only | ❌ |
| Test harness with mock tools | ❌ | Basic | ❌ |
| Agent budget controls | ❌ | ❌ | ❌ |
| OSS reference architecture | No | Partial (Dify) | No |

---

## Build Sequence (If Implementing)

Build in this order — each phase is independently useful:

```
Phase 1: Agent Registry + Config UI
  → Store agent configs, display in dashboard, edit and save
  → Deploy a single Deep Agents agent from the dashboard
  
Phase 2: Input Router
  → Webhook + Manual trigger → route to agent
  → Scheduled trigger
  → Form trigger with generated URL

Phase 3: Output Triggers
  → Webhook output on completion
  → Slack output on success
  → Conditional logic evaluation

Phase 4: Observability
  → Trace viewer per run
  → Fleet status dashboard
  → Cost tracking

Phase 5: HITL Control Center
  → Centralized inbox
  → Approve/edit/reject flow
  → Approval routing rules

Phase 6: Agent Mesh
  → A2A Agent Cards per agent
  → Delegation topology config
  → Topology visualization (read-only first)
  → Live activity overlay

Phase 7: Multi-Environment + Versioning
  → dev/staging/prod per agent
  → Config snapshot + rollback
  → Promote flow

Phase 8: Test Harness + Marketplace
  → Mock tool support
  → Batch regression
  → Blueprint library
```

---

## One-Line Thesis

> **AgentPlane is the missing control plane between your agent code and the real world — routing any input to any agent through a protocol-native mesh, and delivering results to any output, all configurable from a single dashboard without coupling routing to logic.**
