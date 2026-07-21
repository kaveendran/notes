# AgentPlane — Frontend Architecture

> Companion to [[AGENTPLANE_REFERENCE_ARCHITECTURE]]
> This document covers everything the user sees and touches — organized by surface, protocol, component, and rendering pattern.

---

## The Two Frontend Surfaces

AgentPlane exposes two completely separate frontend surfaces with different users, different purposes, and different technical patterns:

```
┌─────────────────────────────────────────────────────────────────────┐
│  SURFACE A: PLATFORM DASHBOARD                                       │
│  Who: Engineers + Ops users (your team)                              │
│  What: Configure agents, view runs, approve HITL, manage fleet       │
│  Tech: Next.js app, internal API, React Flow topology               │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│  SURFACE B: EMBEDDABLE SDK                                           │
│  Who: Developers building their own apps on top of AgentPlane        │
│  What: Drop-in components + hooks to surface agent UX inside any app │
│  Tech: Component library, hook layer, AG-UI protocol, SSE/WS        │
└─────────────────────────────────────────────────────────────────────┘
```

They share a **component library** but serve different needs. A developer building a customer-facing research tool uses Surface B. The team managing that tool uses Surface A.

---

## Protocol Layer: How Frontend Talks to Agents

Before components — the communication protocols. Every UI element is downstream of one of these.

### Protocol Stack (2026 Standard)

```
┌──────────────────────────────────────────────────────────────┐
│                     FRONTEND PROTOCOL STACK                   │
│                                                               │
│  AG-UI (Agent-User Interaction Protocol)                     │
│  → 16 standardized event types                               │
│  → Transport: HTTP SSE or WebSocket                          │
│  → Adopted: AWS Bedrock, CopilotKit, AG2, PydanticAI, MSFT  │
│  → What it carries: token stream, tool calls, state patches, │
│    lifecycle signals, custom events                          │
│                                                               │
│  useStream (@langchain/langgraph-sdk/react)                  │
│  → React hook wrapping LangGraph streaming                   │
│  → Handles: thread management, interrupt state,              │
│    message accumulation, subgraph events                     │
│  → Primary hook for LangGraph/Deep Agents backends           │
│                                                               │
│  Native SSE / WebSocket                                      │
│  → Transport layer for AG-UI events                          │
│  → SSE: primary (unidirectional streaming from agent)        │
│  → WebSocket: HITL resume, bidirectional control signals     │
└──────────────────────────────────────────────────────────────┘
```

### AG-UI Event Types (The Full 16)

AG-UI is the protocol that all embeddable components speak. The platform acts as an AG-UI server, framework adapters translate internal events to this format:

```typescript
// Lifecycle
RUN_STARTED            // agent run begins
RUN_FINISHED           // agent run complete
RUN_ERROR              // agent run failed

// Model streaming
TEXT_MESSAGE_START     // begin a new model response
TEXT_MESSAGE_CONTENT   // token chunk arriving
TEXT_MESSAGE_END       // model response complete

// Tool execution
TOOL_CALL_START        // agent calling a tool
TOOL_CALL_ARGS         // tool argument streaming
TOOL_CALL_END          // tool call complete
TOOL_CALL_RESULT       // tool returned a result

// State
STATE_SNAPSHOT         // full state at a point in time
STATE_DELTA            // partial state patch (JSON Patch)

// Agent handoff / subagents
AGENT_HANDOFF          // main → subagent delegation

// Custom / generative
CUSTOM                 // application-defined event (progress, UI spec, etc.)

// HITL
INTERRUPT              // agent paused, awaiting human decision
```

### How the Platform Normalizes Frameworks to AG-UI

```
LangGraph/Deep Agents stream events
         ↓
AgentPlane framework adapter (per framework)
         ↓
Normalized AG-UI event stream
         ↓
Frontend components (both Surface A and B speak AG-UI)
```

This means: a component built for Surface B works identically whether the backend is a Deep Agents agent or a LangGraph graph — because both are normalized to AG-UI at the platform layer.

---

## Surface A: Platform Dashboard

### Screen Map

```
/dashboard                   Fleet Overview
/agents                      Agent List
/agents/{id}                 Agent Config (tabbed)
/agents/{id}/runs            Run History for this Agent
/runs/{run_id}               Run Detail + Trace Viewer
/topology                    Agent Mesh Visualization
/hitl                        HITL Inbox (Unified Approvals)
/inputs                      Input Router Builder
/outputs                     Output Trigger Builder
/secrets                     Secret Vault
/marketplace                 Blueprint + Skill Browser
/test/{agent_id}             Test Harness
/observability               Metrics + Alerts Dashboard
/audit                       Audit Log
/settings                    Workspace + Team Settings
```

---

### Screen 1: Fleet Overview `/dashboard`

The landing page. Answers: "What is my fleet doing right now?"

```
┌──────────────────────────────────────────────────────────────┐
│  FLEET OVERVIEW                          [+ New Agent]        │
├──────────────────┬───────────────────────────────────────────┤
│  ACTIVE NOW      │  FLEET HEALTH (last 24h)                  │
│  ● 4 running     │  Success rate: 94.2%  ▲ 2.1%             │
│  ⏸ 2 interrupted │  p95 latency: 4m12s   ▼ 18s              │
│  ✓ 48 completed  │  Total cost: $12.40   ▲ $1.20             │
│  ✗ 3 failed      │  HITL queue: 2 pending ⚠️                 │
├──────────────────┴───────────────────────────────────────────┤
│  AGENT CARDS                                                   │
│                                                               │
│  [research-agent]  ●  3 running  ✓ 22/day  $4.20/day  95% ✓ │
│  [analyst-agent]   ●  1 running  ✓ 12/day  $3.10/day  91% ✓ │
│  [writer-agent]    ○  idle       ✓ 8/day   $1.80/day  100%✓ │
│  [data-agent]      ✗  2 failed   ✓ 6/day   $2.30/day  67% ✗ │
│                    └─── [View error details]                  │
├───────────────────────────────────────────────────────────────┤
│  LIVE ACTIVITY FEED                                           │
│  14:32  research-agent  Run started (user: john@)            │
│  14:31  analyst-agent   HITL interrupt: post_to_slack        │
│  14:28  data-agent      Run failed: timeout after 600s       │
│  14:22  research-agent  Run completed  $0.091  4m23s         │
└───────────────────────────────────────────────────────────────┘
```

**Components**:
- `<FleetHealthSummary>` — aggregate metrics strip
- `<AgentCard>` — per-agent status, cost, run rate, health indicator
- `<LiveActivityFeed>` — real-time event stream, auto-scrolling
- `<QuickActions>` — "+ New Agent", "Open HITL Inbox" shortcuts

---

### Screen 2: Agent Config `/agents/{id}`

The main configuration screen. Tabbed layout. The most complex screen in the platform.

```
┌──────────────────────────────────────────────────────────────┐
│  research-agent  v1.3  [prod ▾]  [Edit] [Deploy] [Test]     │
├──────┬─────────┬────────┬─────────┬──────┬──────┬──────────┤
│Model │ Prompt  │ Tools  │ Subagents│Memory│ Mesh │ I/O     │
│      │         │        │          │      │      │Triggers │
├──────┴─────────┴────────┴─────────┴──────┴──────┴──────────┤
│                                                               │
│  [Tab content renders below the tab bar]                     │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

**Tab: Model**
```
Provider:      [Anthropic ▾]
Model:         [claude-sonnet-4-6 ▾]
Temperature:   [──●─────] 0.0
Max retries:   [6        ]
Timeout (s):   [120      ]
Max input tokens: [90000 ]
Cost per run cap: [$2.00 ]   ← stops run if would exceed

[View suggested models table]
```

**Tab: Prompt**
```
┌─ System Prompt (Monaco editor) ─────────────────────────────┐
│  You are a senior equity research analyst...                 │
│                                                               │
│  [+ Insert variable: {{user_name}}]                          │
│  [+ Insert memory block]                                     │
└──────────────────────────────────────────────────────────────┘
AGENTS.md Memory:
  [+ Add file]  [+ Add StoreBackend path]
  ● /memories/user-prefs.md  [scope: user ▾]  [read-write ▾]

Skills:
  [+ Add skill directory]
  ● /skills/dcf-valuation/     [enabled ✓]
  ● /skills/swot-analysis/     [enabled ✓]
```

**Tab: Tools**
```
BUILT-IN TOOLS          CUSTOM TOOLS
──────────────          ─────────────
✓ write_todos           + web_search         [configure ▸]
✓ read_file             + get_financial_data [configure ▸]
✓ write_file            + post_to_slack      [configure ▸]
✓ edit_file                                  [+ Add Tool]
✓ glob
✓ grep
✓ ls

[Each tool expandable: description override, parameter defaults]
```

**Tab: Subagents**
```
[+ Add Subagent]

● researcher
  Model: claude-haiku-4-5  Tools: [web_search]
  Description: [Research a focused question...]
  [Edit ▸]  [View Agent Card ▸]

● analyst
  Model: claude-sonnet-4-6  Tools: [calculate_metrics]
  [Edit ▸]  [View Agent Card ▸]
```

**Tab: Memory**
```
Backend:
  ● StateBackend (ephemeral)
  ○ StoreBackend (persistent)
  ○ FilesystemBackend (local disk)
  ○ Composite (configure paths)

[if Composite selected]
Route /memories/**  → StoreBackend  namespace: [user_scoped ▾]
Route /research/**  → StoreBackend  namespace: [agent_scoped ▾]
Route /**           → StateBackend

Permissions:
[+ Add Rule]
  [write] [/memories/shared/**] → [deny]    [↕ drag to reorder]
  [read,write] [/**]            → [allow]
```

**Tab: Mesh**
```
Can call agents:
  ✓ analyst-agent    [A2A ▾]   [configure ▸]
  ✓ writer-agent     [A2A ▾]   [configure ▸]
  [+ Add agent]

MCP Servers available to this agent:
  ✓ database-tools   http://mcp-server:8000  [test ▸]
  ✓ search-tools     stdio: uvx mcp-tavily   [test ▸]
  [+ Add MCP server]

Agent Card (A2A):
  ID: research-agent-v1.3
  Endpoint: https://platform.io/a2a/research-agent
  [View full card ▸]  [Copy endpoint]
```

**Tab: I/O Triggers**
```
INPUTS                              OUTPUTS
──────                              ───────
[+ Add Input]                       [+ Add Output]

● Webhook: "GitHub PR events"       ● Slack: on success → #research
  URL: /webhooks/abc123             ● Database: on success + deep
  Filter: action == 'opened'        ● Email: on failure → oncall@
  [edit ▸]  [test ▸]               [edit ▸]  [test ▸]

● Schedule: "Daily digest"
  Cron: 0 9 * * MON-FRI
  [edit ▸]  [pause ⏸]

● Form: "Research request"
  URL: /forms/research-request
  [Open form ↗]  [edit ▸]
```

---

### Screen 3: Agent Topology `/topology`

The mesh visualization. Built on React Flow.

```
┌─────────────────────────────────────────────────────────────────┐
│  AGENT MESH                     [Filter ▾] [Live ●] [Fullscreen]│
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│         ┌─────────────────┐                                      │
│         │  research-agent │ ●●● 3 active                        │
│         │  $4.20/day      │                                      │
│         └────────┬────────┘                                      │
│          A2A ↙       ↘ A2A                                       │
│  ┌──────────────┐  ┌──────────────┐                             │
│  │ analyst-agent│  │ writer-agent │                             │
│  │ 1 active     │  │ idle         │                             │
│  └──────┬───────┘  └──────┬───────┘                             │
│         │ MCP              │ MCP                                  │
│  ┌──────▼───────┐  ┌──────▼───────┐                             │
│  │ database MCP │  │ search MCP   │                             │
│  └──────────────┘  └──────────────┘                             │
│                                                                   │
│  [Click any node → config drawer]                                │
│  [Click any edge → message log]                                  │
├─────────────────────────────────────────────────────────────────┤
│  LEGEND:  ● active  ○ idle  ✗ error  ── A2A  ·· MCP            │
│  OVERLAYS: [Cost] [Latency] [Errors] [Active only]              │
└─────────────────────────────────────────────────────────────────┘
```

**Node types**:
- Agent node (Deep Agents / LangGraph)
- MCP Server node
- Input Router node (sources feeding into agents)
- Output Trigger node (destinations from agents)
- External agent node (A2A connections outside platform)

**Edge types**:
- A2A delegation edge (solid)
- MCP tool call edge (dashed)
- Input trigger edge (dotted, inbound)
- Output trigger edge (dotted, outbound)
- Active run edge (animated, pulsing)

**Overlays** (toggle in toolbar):
- **Cost overlay**: node size scales with daily cost
- **Latency overlay**: edges color-coded (green < 30s, yellow < 2min, red > 2min)
- **Error overlay**: nodes with error rate > threshold shown red
- **Active only**: hide idle agents and dormant connections

**Interaction patterns**:
- **Click node** → side drawer with agent summary, last 5 runs, quick actions
- **Click edge** → log of messages passed over that connection
- **Drag** → rearrange layout (cosmetic only, doesn't change routing)
- **Right-click node** → context menu: "View runs", "Configure", "Test", "Disable"
- **Zoom** → at low zoom, nodes show only status badge; at high zoom, full metrics

---

### Screen 4: Run Detail / Trace Viewer `/runs/{run_id}`

A single run, fully expanded. The debugging screen.

```
┌──────────────────────────────────────────────────────────────┐
│  Run a3f8d2  research-agent  john@  4m23s  $0.091  ✓        │
├──────────────────────────────────────────────────────────────┤
│  TIMELINE                              METADATA              │
│                                        ──────────            │
│  ●──────────────────────────────●      Thread: thread-123    │
│  14:32:11               14:36:34       Input: webhook#abc    │
│                                        Model: claude-s-4-6   │
│  STEPS                                 Tokens: 28,420 in     │
│  ─────                                          2,104 out    │
│                                        Tool calls: 14        │
│  ▶ model_request:1  300ms  1,203 tok   Subagents: 1          │
│    └── write_todos([...])              Cost: $0.091          │
│                                                              │
│  ▶ model_request:2  8.2s   1,892 tok   OUTPUTS               │
│    ├── web_search("Stripe 2026")       ──────────            │
│    └── web_search("Stripe market...")  ✓ Slack: #research    │
│                                        ✓ DB: research_reports│
│  ▼ subagent:researcher [EXPAND]                             │
│  │  ▶ model_request:1  1.2s  803 tok                        │
│  │    └── web_search("Adyen vs...")                         │
│  │  ▶ model_request:2  4.1s  1,204 tok                      │
│  └──── result: 2,104 tokens returned                        │
│                                                              │
│  ⚠ context_compressed  [85% threshold hit → summarized]     │
│                                                              │
│  ▶ model_request:4  12.3s  8,901 tok                        │
│    └── [final response generated]                           │
├──────────────────────────────────────────────────────────────┤
│  INPUT  |  OUTPUT  |  FILES  |  STATE  |  RAW EVENTS        │
└──────────────────────────────────────────────────────────────┘
```

**Components**:
- `<RunHeader>` — summary bar (status, duration, cost, model)
- `<ExecutionTimeline>` — horizontal time bar with event markers
- `<StepTree>` — collapsible tree of model requests, tool calls, subagent spans
- `<SubagentSpan>` — indented sub-tree for nested agent execution
- `<ContextCompressionBadge>` — marks when summarization fired
- `<OutputTriggerResult>` — shows what outputs were dispatched and their status
- `<TabPanel>` — Input / Output / Files / State / Raw Events tabs

**Tab: Files** — shows the virtual filesystem state at run end
**Tab: State** — LangGraph state object as formatted JSON
**Tab: Raw Events** — every AG-UI event in sequence, filterable
**Tab: Langfuse Trace** — embedded iframe to the Langfuse trace for this run (deep dive: model calls, token counts, latencies, cost breakdown per span)

---

### Screen 5: HITL Inbox `/hitl`

Centralized approvals across all agents.

```
┌──────────────────────────────────────────────────────────────┐
│  HITL INBOX  (4 pending)              [My approvals ▾] [All] │
├────────────────────────────────────────────────────────────── │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  ⚠️  research-agent  →  post_to_slack                 │   │
│  │  Requested by: john@company.com  •  3 min ago         │   │
│  │                                                        │   │
│  │  Channel: #research-updates                            │   │
│  │  Message preview:                                      │   │
│  │  ┌──────────────────────────────────────────────┐    │   │
│  │  │ *Stripe Research — April 13, 2026*            │    │   │
│  │  │ Executive Summary: Stripe continues to lead  │    │   │
│  │  │ B2B payments with $3.7B ARR (est), 30% YoY...│    │   │
│  │  └──────────────────────────────────────────────┘    │   │
│  │                                                        │   │
│  │  [View full run ▸]  [Edit args]                        │   │
│  │                                                        │   │
│  │  [ ✓ Approve ]  [ ✏ Edit ]  [ ✗ Reject ]  [ → Escalate]│  │
│  └──────────────────────────────────────────────────────┘   │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  ⚠️  writer-agent  →  send_email              12m ago │   │
│  │  ...                                                   │   │
│  └──────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

**Components**:
- `<HITLCard>` — single approval request with full context
- `<ToolCallPreview>` — shows what the tool call will do (with impact assessment)
- `<EditArgsPanel>` — editable JSON form for modifying tool arguments before approval
- `<ApprovalActions>` — Approve / Edit / Reject / Escalate buttons
- `<EscalationModal>` — route to a different reviewer with note
- `<BatchApprove>` — select multiple similar pending actions, approve all

---

### Screen 6: Input Router Builder `/inputs`

Visual builder for input configurations. Drag-and-drop.

```
┌──────────────────────────────────────────────────────────────┐
│  INPUT ROUTER                            [+ Add Source]       │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  SOURCES                  ROUTING RULES              AGENTS   │
│  ───────                  ─────────────              ──────   │
│                                                               │
│  📨 Webhook               type=='research'    ──────► research│
│  (github-pr-events) ──►   type=='financial'   ──────► analyst │
│                           priority=='urgent'  ──────► fast    │
│  📅 Schedule              default             ──────► general │
│  (daily 9am) ──────────►                                     │
│                                                               │
│  📋 Form                                                      │
│  (research req) ───────►                                      │
│                                                               │
│  📧 Email inbox ────────►                                     │
│                                                               │
├──────────────────────────────────────────────────────────────┤
│  [Click any source → configure filters, auth, transform]      │
│  [Click any rule → edit condition expression]                 │
│  [Drag edge → reroute to different agent]                     │
└──────────────────────────────────────────────────────────────┘
```

**Right panel (when source selected)**:
```
WEBHOOK: github-pr-events
─────────────────────────
URL:        /webhooks/abc123      [Copy]
Auth:       [HMAC SHA-256 ▾]     Secret: [github-webhook-secret ▾]
Filter:     payload.action == 'opened'
Transform:  [+ Add step]
  Step 1: extract  payload.pull_request.body → content
  Step 2: prepend  "Review this PR:\n" → content
Rate limit: [10 per minute]
[Test with sample payload]
```

---

### Screen 7: Output Trigger Builder `/outputs`

Mirror of the input builder. Shows what happens AFTER a run.

```
RUN RESULT
    ↓
CONDITION EVALUATOR
    ├── status == 'success'
    │       ├──► Slack: #research  [template: ...]
    │       └──► Database: research_reports [mapping: ...]
    │
    └── status == 'failed'
            └──► Email: oncall@    [template: ...]
```

Each output configured with:
- Condition expression
- Destination type + credentials (from secret vault)
- Template / field mapping
- Retry policy (attempts, backoff)
- Test button (send sample output)

---

### Screen 8: Test Harness `/test/{agent_id}`

```
┌──────────────────────────────────────────────────────────────┐
│  TEST HARNESS — research-agent                                │
├───────────────────────────────────┬──────────────────────────┤
│  INPUT                            │  SETTINGS                │
│  ──────                           │  ────────                │
│  Type: [Form ▾]                   │  Environment: [dev ▾]    │
│                                   │  Tools: [Real / Mock ▾]  │
│  Company: [Stripe        ]        │  Compare to: [v1.2 ▾]    │
│  Depth:   [standard ▾]            │  Runs: [1 / 5 / 20 ▾]   │
│  Format:  [executive ▾]           │                          │
│                                   │  Eval criteria:          │
│                                   │  ✓ Schema valid          │
│  [▶ Run Test]  [▶ Batch Run]      │  ✓ Citations present     │
│                                   │  ✓ Cost < $0.15          │
├───────────────────────────────────┴──────────────────────────┤
│  RESULTS (last run)                                           │
│                                                               │
│  ✅ Schema valid (CompanyReport)                              │
│  ✅ Citations present: 4 sources found                        │
│  ⚠️  Tool calls: 23 (baseline v1.2: 18)  +28% — investigate  │
│  ✅ Cost: $0.091  (baseline: $0.087)  +4% — acceptable       │
│  ✅ Latency: 4m12s  (baseline: 4m31s)  improved ▼            │
│                                                               │
│  OUTPUT DIFF (v1.3 vs v1.2):                                 │
│  [Side-by-side diff viewer]                                   │
└──────────────────────────────────────────────────────────────┘
```

**Mock Tools**:
- Define static response fixtures per tool name
- Agent thinks it's calling real web_search but gets your fixture
- Eliminates network calls + API costs during testing
- Enables deterministic regression testing

---

### Screen 9: Observability Dashboard `/observability`

```
┌─────────────────────────────────────────────────────────────┐
│  OBSERVABILITY     [Last 24h ▾]  [All agents ▾]            │
├─────────────────────────────────────────────────────────────┤
│  METRICS ROW                                                 │
│  Runs: 94  Success: 88 (93.6%)  Avg cost: $0.089  p95: 4m31s│
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────┐  ┌──────────────────────────┐  │
│  │  Run volume over time   │  │  Cost by agent           │  │
│  │  [line chart]           │  │  [stacked bar]           │  │
│  └─────────────────────────┘  └──────────────────────────┘  │
│  ┌─────────────────────────┐  ┌──────────────────────────┐  │
│  │  p50/p95 latency        │  │  Error rate by agent     │  │
│  │  [dual line chart]      │  │  [area chart]            │  │
│  └─────────────────────────┘  └──────────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│  ACTIVE ALERTS                                              │
│  ⚠️  data-agent: error rate 33% (threshold: 10%)  [view ▸] │
│  ✅ All other agents within thresholds                       │
├─────────────────────────────────────────────────────────────┤
│  TOP RUNS BY COST  /  SLOWEST RUNS  /  MOST ERRORS (tabs)   │
└─────────────────────────────────────────────────────────────┘
```

---

## Surface B: Embeddable SDK

For developers building their own applications on top of AgentPlane. Every component speaks AG-UI and works with any agent framework adapter.

### Installation

```bash
npm install @agentplane/react @agentplane/sdk
```

---

### Hook Layer

The hooks are the foundation. Components are built on top of these.

#### `useAgentRun`

The primary hook. Wraps AG-UI + useStream into a single interface:

```typescript
import { useAgentRun } from "@agentplane/react";

function MyApp() {
  const {
    // Run control
    start,              // (input: AgentInput) => void
    cancel,             // () => void
    resume,             // (decision: HITLDecision) => void

    // State
    status,             // 'idle' | 'running' | 'interrupted' | 'completed' | 'failed'
    messages,           // Message[] — accumulated conversation
    streamingText,      // string — current token being streamed
    files,              // Record<string, string> — virtual filesystem
    todos,              // Todo[] — agent's planning list
    subagents,          // SubagentStatus[] — active subagents

    // HITL
    interrupt,          // InterruptData | null — pending approval
    
    // Cost & usage
    tokenCount,         // {input: number, output: number}
    estimatedCost,      // number — running $ estimate
    
    // Error
    error,              // Error | null

    // Thread persistence
    threadId,           // string — persist this to resume later
  } = useAgentRun({
    agentId: "research-agent",
    apiUrl: "https://platform.example.com",
    threadId: savedThreadId,        // optional: resume existing thread
    reconnectOnMount: true,         // resume if agent was mid-run
    onComplete: (result) => {},     // callback on run complete
    onError: (error) => {},
    onInterrupt: (interrupt) => {}, // callback on HITL interrupt
  });
  
  return (
    <AgentChat
      messages={messages}
      onSend={(text) => start({ message: text })}
      isRunning={status === 'running'}
      interrupt={interrupt}
      onApprove={() => resume({ type: 'approve' })}
      onEdit={(args) => resume({ type: 'edit', args })}
      onReject={() => resume({ type: 'reject' })}
    />
  );
}
```

#### `useAgentStream` (lower level)

Direct access to the AG-UI event stream for custom rendering:

```typescript
const { events, isConnected } = useAgentStream({
  agentId: "research-agent",
  runId: "run-abc123",
});

// events: AG-UI event[] — filter and render as needed
events.filter(e => e.type === 'TEXT_MESSAGE_CONTENT')
      .forEach(e => console.log(e.data.text));
```

#### `useHITLQueue`

Subscribe to pending approvals for a workspace (for building your own approval UI):

```typescript
const { pending, approve, edit, reject, escalate } = useHITLQueue({
  apiUrl: "https://platform.example.com",
  filter: { agentId: "research-agent" },  // optional
});
```

#### `useAgentTopology`

Live subscription to the agent mesh state:

```typescript
const { nodes, edges, activeRuns } = useAgentTopology({
  apiUrl: "https://platform.example.com",
});
// Use with React Flow to render your own topology view
```

---

### Component Library

Drop-in components that compose the hooks above.

#### `<AgentChat>` — Full Chat Interface

The most complete component. Handles everything:

```tsx
<AgentChat
  agentId="research-agent"
  apiUrl="https://platform.example.com"
  // Optional customization
  placeholder="Research a company..."
  theme="dark"                      // 'light' | 'dark' | custom
  showSubagentProgress={true}       // show subagent panel
  showTodoList={true}               // show planning panel
  showFileBrowser={true}            // show filesystem panel
  showCostMeter={false}             // hide cost (default: false)
  // HITL
  hitlMode="inline"                 // 'inline' | 'modal' | 'sidebar'
  // Callbacks
  onRunComplete={(result) => console.log(result)}
  onFileGenerated={(path, content) => downloadFile(path, content)}
/>
```

Renders:
```
┌─────────────────────────────────────────────────────┐
│  [Subagent progress]    [Todo list]                  │
├─────────────────────────────────────────────────────┤
│  [Message thread with streaming tokens]              │
│  [Tool call indicators inline]                       │
├─────────────────────────────────────────────────────┤
│  [HITL approval card if interrupt pending]           │
├─────────────────────────────────────────────────────┤
│  [Input field]                      [Send] [Cancel]  │
└─────────────────────────────────────────────────────┘
```

---

#### `<StreamingMessage>` — Token-by-Token Text

Renders a message with streaming tokens. Handles accumulation from AG-UI events:

```tsx
<StreamingMessage
  content={message.content}
  isStreaming={message.id === currentStreamingId}
  source="main"              // 'main' | 'subagent:{name}'
  showSourceBadge={true}     // [RESEARCHER] prefix
  renderMarkdown={true}      // parse markdown in output
  highlightCode={true}       // syntax highlight code blocks
/>
```

**Rendering states**:
1. Empty (not started) → cursor blink
2. Streaming → text appears token by token, cursor at end
3. Complete → final text, no cursor, copy button appears
4. Error → red border, error message

---

#### `<SubagentProgressPanel>` — Live Subagent Tracker

Shows which subagents are running, what they're doing, and their completion status:

```tsx
<SubagentProgressPanel
  subagents={subagents}     // from useAgentRun
  style="compact"           // 'compact' | 'detailed' | 'minimal'
/>
```

**Renders** (detailed mode):
```
ACTIVE WORKERS
──────────────
🔄 researcher     "Research Stripe revenue model..."      45s
🔄 researcher-2   "Research Adyen competitive position..."  12s
✅ analyst        "Analyzed financial ratios"             DONE (1m23s)
```

**Compact mode**: just the count badge — `● 2 workers running`

---

#### `<TodoListPanel>` — Agent Planning Progress

Syncs to the agent's `write_todos` state in real time:

```tsx
<TodoListPanel
  todos={todos}              // from useAgentRun
  style="checklist"         // 'checklist' | 'kanban' | 'minimal'
  showTimings={true}         // show when each item started/ended
/>
```

**Renders**:
```
RESEARCH PLAN
─────────────
○  Research Stripe revenue model        [pending]
●  Research Adyen competitive position  [in progress — 45s]
✓  Analyze comparative financials       [done — 1m23s]
✓  Write executive summary              [done — 38s]
○  Review citations                     [pending]
```

---

#### `<HITLApprovalCard>` — Interrupt Approval Widget

Shows a pending HITL interrupt and collects the decision:

```tsx
<HITLApprovalCard
  interrupt={interrupt}          // from useAgentRun
  onApprove={() => resume({ type: 'approve' })}
  onEdit={(args) => resume({ type: 'edit', args })}
  onReject={() => resume({ type: 'reject' })}
  // Display options
  showToolArgs={true}            // show the tool arguments
  allowEdit={true}               // allow argument editing
  style="card"                   // 'card' | 'modal' | 'banner'
/>
```

**Card style** (inline in chat):
```
┌──────────────────────────────────────────────────────┐
│  ⚠️  Approval Required                                │
│  Action: post_to_slack                               │
│  Channel: #research-updates                          │
│                                                      │
│  Message preview: [collapsed, click to expand]       │
│                                                      │
│  [ ✓ Approve ]  [ ✏ Edit ]  [ ✗ Reject ]           │
└──────────────────────────────────────────────────────┘
```

**Modal style**: same content in a blocking modal (for high-stakes actions)

**Banner style**: minimal bar with just action name and buttons

---

#### `<FileBrowserPanel>` — Virtual Filesystem Explorer

Browse files the agent created (research notes, charts, reports):

```tsx
<FileBrowserPanel
  files={files}              // from useAgentRun
  onFileSelect={(path, content) => setSelectedFile({ path, content })}
  showPreview={true}         // side-by-side preview
  allowDownload={true}       // download button per file
  filter="**/*.md"           // optional: only show markdown
/>
```

**Renders**:
```
FILES
─────
📁 research/
  📄 stripe_overview.md     ← click to preview
  📄 stripe_competitors.md
  📄 final_report.md        ← [Download]
📁 charts/
  🖼 dashboard.png          ← rendered as image preview
  🖼 revenue_trend.png
```

Image files render inline. Markdown files render as formatted HTML. Code files get syntax highlighting.

---

#### `<CostMeter>` — Live Cost Counter

Real-time cost display for a run:

```tsx
<CostMeter
  tokenCount={tokenCount}
  estimatedCost={estimatedCost}
  budget={0.50}              // optional: show progress bar to cap
  style="compact"            // 'compact' | 'detailed'
/>
```

**Compact**: `$0.034` (updating live)
**Detailed**:
```
Cost: $0.034
Input:  12,430 tokens ($0.019)
Output:  1,203 tokens ($0.015)
Budget:  ████████░░░░░░  $0.034 / $0.50
```

---

#### `<AgentTopologyEmbed>` — Mesh View in Your App

Embed the full topology visualization:

```tsx
<AgentTopologyEmbed
  apiUrl="https://platform.example.com"
  // Filter to specific agents
  agentIds={["research-agent", "analyst-agent"]}
  // Display options
  showLabels={true}
  showMetrics="cost"         // 'cost' | 'latency' | 'errors' | null
  interactive={true}         // allow click-through to agent config
  height={400}
/>
```

---

#### `<RunHistory>` — Past Runs for a Thread/Agent

```tsx
<RunHistory
  agentId="research-agent"
  threadId={threadId}
  limit={10}
  onRunSelect={(runId) => openRun(runId)}
  showCost={true}
  showStatus={true}
/>
```

---

### Generative UI: Agents Rendering Their Own Components

The most advanced pattern. Instead of returning plain text, agents emit structured UI specs in AG-UI CUSTOM events. The platform renders them dynamically.

#### How It Works

```python
# Inside an agent tool (Python)
from langgraph.config import get_stream_writer

def analyze_financials(company: str) -> str:
    writer = get_stream_writer()
    
    # Emit a structured UI spec alongside the analysis
    writer({
        "type": "ui_component",
        "component": "DataTable",
        "props": {
            "columns": ["Metric", "Value", "YoY"],
            "rows": [
                ["ARR", "$3.7B", "+28%"],
                ["NRR", "112%", "+3pp"],
                ["Gross Margin", "74%", "+2pp"],
            ],
            "title": f"{company} Key Metrics",
        }
    })
    
    return "Analysis complete. See the metrics table above."
```

```typescript
// Frontend: render CUSTOM events as dynamic components
const { events } = useAgentStream({ agentId, runId });

const uiComponents = events
  .filter(e => e.type === 'CUSTOM' && e.data.type === 'ui_component')
  .map(e => e.data);

// Dynamic component registry
const COMPONENT_MAP = {
  DataTable: DataTableComponent,
  BarChart: BarChartComponent,
  ComparisonCard: ComparisonCardComponent,
  MarkdownReport: MarkdownReportComponent,
};

function DynamicComponent({ spec }) {
  const Component = COMPONENT_MAP[spec.component];
  return Component ? <Component {...spec.props} /> : null;
}
```

#### Supported Generative Component Types

| Type | What It Renders | When Agents Use It |
|---|---|---|
| `DataTable` | Formatted table with sorting | Financial metrics, comparison matrices |
| `BarChart` | Bar chart (Recharts) | Revenue comparisons, rankings |
| `LineChart` | Time series chart | Trend analysis, historical data |
| `ComparisonCard` | Side-by-side comparison | A vs B analysis |
| `ScoreCard` | Metric with trend indicator | Single KPI summary |
| `MarkdownReport` | Formatted markdown with ToC | Long-form research output |
| `FileCard` | Downloadable file link | Generated PDFs, CSVs, charts |
| `FormRequest` | Dynamic form | Agent asks user for input mid-run |
| `ApprovalCard` | HITL decision UI | Overrides default HITL card |
| `ProgressRing` | Circular progress indicator | Long-running task status |
| `CodeBlock` | Syntax-highlighted code | Generated scripts, configs |
| `Citation` | Numbered source reference | Research citations |
| `Timeline` | Chronological event list | Process execution history |

---

## Real-Time State Model

How state flows from agent execution to every piece of UI:

```
Agent execution (server)
         ↓
AG-UI event stream (SSE or WebSocket)
         ↓
useAgentRun hook (client)
  → accumulates messages[]
  → patches files{} via STATE_DELTA events
  → updates todos[] via STATE_DELTA events
  → sets interrupt when INTERRUPT event arrives
  → updates subagents[] tracking via AGENT_HANDOFF events
         ↓
Components read from hook state
  → <StreamingMessage> reads messages
  → <TodoListPanel> reads todos
  → <SubagentProgressPanel> reads subagents
  → <FileBrowserPanel> reads files
  → <HITLApprovalCard> reads interrupt
  → <CostMeter> reads tokenCount, estimatedCost
```

### State Persistence (Thread Resumption)

```typescript
// Persist thread ID in localStorage
const [threadId, setThreadId] = useLocalStorage('agent-thread-id', null);

const { start, messages } = useAgentRun({
  agentId: "research-agent",
  threadId,                    // pass persisted ID on mount
  reconnectOnMount: true,      // reconnect if mid-run when tab closed
  fetchStateHistory: true,     // load previous messages on first mount
  onThreadCreated: (id) => setThreadId(id),  // save new thread IDs
});
```

On return visit:
1. `threadId` loaded from localStorage
2. `fetchStateHistory: true` loads all previous messages
3. `reconnectOnMount: true` reconnects to any still-running execution
4. User sees conversation continue as if they never left

---

## Frontend Component Architecture

How everything layers together:

```
┌─────────────────────────────────────────────────────────────┐
│  APPLICATION LAYER (user's app or AgentPlane dashboard)      │
│  <AgentChat>  <RunHistory>  <TopologyEmbed>  custom screens  │
└───────────────────────────────┬─────────────────────────────┘
                                 │ uses
┌───────────────────────────────▼─────────────────────────────┐
│  COMPONENT LAYER (@agentplane/react)                         │
│  <StreamingMessage>  <SubagentProgressPanel>  <HITLCard>     │
│  <TodoListPanel>  <FileBrowserPanel>  <CostMeter>           │
│  <DynamicComponent>  [all generative UI components]          │
└───────────────────────────────┬─────────────────────────────┘
                                 │ reads from
┌───────────────────────────────▼─────────────────────────────┐
│  HOOK LAYER (@agentplane/react)                              │
│  useAgentRun  useAgentStream  useHITLQueue  useTopology      │
└───────────────────────────────┬─────────────────────────────┘
                                 │ speaks
┌───────────────────────────────▼─────────────────────────────┐
│  PROTOCOL LAYER                                              │
│  AG-UI events (SSE / WebSocket)                             │
│  16 event types: RUN_*, TEXT_*, TOOL_*, STATE_*, INTERRUPT   │
└───────────────────────────────┬─────────────────────────────┘
                                 │ from
┌───────────────────────────────▼─────────────────────────────┐
│  PLATFORM API                                                │
│  AgentPlane backend (normalizes all frameworks to AG-UI)     │
└─────────────────────────────────────────────────────────────┘
```

---

## Reference Frontend Stack

```
Next.js 15 (App Router)         → Platform dashboard framework (OSS)
React 19                        → Component rendering (OSS)
@agentplane/react               → Hook + component library (custom)
@langchain/langgraph-sdk/react  → useStream hook for LangGraph/Deep Agents (OSS)
React Flow 12                   → Agent topology visualization (OSS)
Recharts                        → Generative charts (DataTable, BarChart, etc.) (OSS)
Monaco Editor                   → YAML/JSON config editor (VS Code engine, OSS)
shadcn/ui                       → Base component system (headless, OSS)
TailwindCSS 4                   → Styling (OSS)
Zustand                         → Client state (non-streaming state) (OSS)
AG-UI SDK                       → Protocol implementation (OSS)
SSE / EventSource               → Primary streaming transport
WebSocket                       → HITL resume + bidirectional control signals
React Query (TanStack)          → Server state, caching, background refetch (OSS)
Radix UI                        → Accessible primitives (modals, tooltips, etc.) (OSS)
```

> All libraries are open source. No proprietary SDKs (no Vercel AI SDK, no LangSmith client). Tracing goes to Langfuse via its OSS Python SDK on the backend; the Run Detail screen embeds Langfuse trace URLs directly.

---

## The Two-Tier UX Implemented in Components

Every screen and component supports two modes, set at the workspace level:

```typescript
// Workspace-level setting
const mode = "engineer" | "operations";

// Components adapt:
// AgentConfig in engineer mode → shows YAML toggle, all fields
// AgentConfig in operations mode → shows simplified wizard, no YAML

// Topology in engineer mode → full graph with all edges, metrics overlay
// Topology in operations mode → simplified status board, no edge details

// RunDetail in engineer mode → raw state, all tool calls, full trace
// RunDetail in operations mode → summary card, output only, no internals
```

---

## Summary: Complete Feature Inventory

### Surface A — Platform Dashboard

| Screen | Key Components | Purpose |
|---|---|---|
| Fleet Overview | AgentCard, LiveFeed, HealthSummary | "What's happening now?" |
| Agent Config | 8 tabbed sections, Monaco editor | Configure any agent, any framework |
| Topology View | React Flow mesh, overlays, drill-down | "How do my agents connect?" |
| Run Detail | StepTree, SubagentSpan, Tabs | Debug any run |
| HITL Inbox | HITLCard, EditArgs, BatchApprove | Approve actions across all agents |
| Input Router | Visual builder, drag-and-drop routing | Configure what triggers agents |
| Output Triggers | Conditional builder, templates | Configure where results go |
| Test Harness | Mock tools, diff viewer, batch eval | Test before promoting to prod |
| Observability | Charts, alerts, cost breakdown | Monitor fleet health |
| Marketplace | Blueprint browser, Skill library | Discover and install templates |

### Surface B — Embeddable SDK

| Component/Hook | What It Does |
|---|---|
| `useAgentRun` | Primary hook: streaming, state, HITL, cost |
| `useAgentStream` | Low-level AG-UI event stream access |
| `useHITLQueue` | Subscribe to pending approvals |
| `useAgentTopology` | Live mesh state subscription |
| `<AgentChat>` | Full chat UI, drop-in, configurable |
| `<StreamingMessage>` | Token-by-token text with source badge |
| `<SubagentProgressPanel>` | Live worker tracker |
| `<TodoListPanel>` | Agent planning progress |
| `<HITLApprovalCard>` | Approve/Edit/Reject widget |
| `<FileBrowserPanel>` | Browse agent-generated files |
| `<CostMeter>` | Live cost counter |
| `<AgentTopologyEmbed>` | Embed mesh view in your app |
| `<RunHistory>` | Past runs list |
| Generative UI registry | Dynamic component rendering from CUSTOM events |
