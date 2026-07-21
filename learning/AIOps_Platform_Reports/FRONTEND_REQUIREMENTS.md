# AIOps Platform — Frontend Requirements

**Framework:** Next.js 15 (App Router) + React 19  
**Language:** TypeScript  
**Styling:** Tailwind CSS + shadcn/ui  
**State:** Zustand (client) + TanStack Query (server)  
**Real-time:** WebSocket via socket.io-client  

---

## 1. Application Layout

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  TOPBAR                                                                      │
│  [Logo] [Search incidents...] [🔔 3 pending approvals] [● Live] [Avatar]    │
├─────────────────┬────────────────────────────────────────────────────────────┤
│                 │                                                            │
│  SIDEBAR        │   MAIN CONTENT AREA                                       │
│  (collapsible)  │                                                            │
│                 │                                                            │
│  ◉ Command Ctr  │                                                            │
│  ○ Incidents    │                                                            │
│  ○ Topology     │                                                            │
│  ○ Runbooks     │                                                            │
│  ○ Integrations │                                                            │
│  ○ Analytics    │                                                            │
│  ─────────────  │                                                            │
│  ○ Agents       │                                                            │
│  ○ LLM Config   │                                                            │
│  ─────────────  │                                                            │
│  ○ Settings     │                                                            │
│  ○ Users/Teams  │                                                            │
└─────────────────┴────────────────────────────────────────────────────────────┘

Routes:
  /                         → Command Center (default home)
  /incidents                → Incident List
  /incidents/[id]           → Incident Detail + Investigation
  /topology                 → Service Topology Explorer
  /topology/[service]       → Service Detail
  /runbooks                 → Runbook Library
  /runbooks/[id]            → Runbook Editor
  /integrations             → Integration Management
  /analytics                → Analytics + Metrics
  /agents                   → Agent Management + Logs
  /settings/llm             → LLM Provider Configuration
  /settings/teams           → Teams + On-call Setup
  /settings/general         → Platform Settings
```

---

## 2. Page-by-Page Requirements

---

### 2.1 Command Center (`/`)

**Purpose**: The primary war room — real-time view of active incidents and agent status.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  COMMAND CENTER                              ● Live  [Last updated: 0s ago]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  HEALTH SUMMARY BAR                                                          │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────────┐  │
│  │ CRITICAL │ │   HIGH   │ │ MEDIUM   │ │  TOTAL   │ │   ALERT NOISE   │  │
│  │    3     │ │    7     │ │   12     │ │    22    │ │  4,821 → 22     │  │
│  │ incidents│ │ incidents│ │ incidents│ │ incidents│ │  99.5% filtered │  │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────────────┘  │
│                                                                              │
├────────────────────────────────────┬─────────────────────────────────────────┤
│  ACTIVE INCIDENTS                  │  AGENT ACTIVITY                        │
│  (real-time WebSocket stream)      │  (live investigation statuses)         │
│                                    │                                        │
│  🔴 checkout-service           [2m] │  🤖 SRE Agent → INC-1042              │
│     Payment gateway timeout         │    ● Querying Datadog metrics...      │
│     SRE Agent investigating ●       │    3 hypotheses | iteration 4/10      │
│     [View] [Approve Action]         │                                        │
│                                    │  🤖 SRE Agent → INC-1039              │
│  🔴 auth-service               [8m] │    ✓ RCA complete: DB timeout         │
│     Redis connection refused        │    ⏳ Awaiting runbook approval        │
│     ⏳ Approval pending             │    [Approve] [Reject] [Modify]         │
│     [Approve] [View]               │                                        │
│                                    │  🤖 Dev Agent → INC-1035              │
│  🟠 payment-api               [15m] │    ✓ PR #284 opened                   │
│     Elevated error rate 4.1%        │    NullPointerException fix + tests   │
│     ✓ RCA: v2.3.1 deployment        │    [View PR] [View Incident]           │
│     [View] [Postmortem]            │                                        │
│                                    │  🔵 Security Agent → INC-1031         │
│  [+ 19 more incidents →]           │    ✓ Resolved: false positive          │
│                                    │                                        │
├────────────────────────────────────┴─────────────────────────────────────────┤
│  MINI TOPOLOGY HEATMAP                                                       │
│  Services colored by health (green/yellow/orange/red)                        │
│  Click any service → jump to topology detail                                 │
│  [Expand full topology →]                                                    │
└──────────────────────────────────────────────────────────────────────────────┘
```

**Components required:**
- `HealthSummaryBar` — live counters updating via WebSocket
- `IncidentFeed` — scrollable, real-time incident list; sorted by severity + age
- `AgentActivityPanel` — live agent investigation status cards
- `MiniTopologyHeatmap` — service health heatmap (recharts treemap or simple grid)
- `ApprovalBadge` — persistent badge in topbar showing count of pending approvals

**Data feeds:**
- `WS /ws/incidents` → incident create/update/resolve events
- `WS /ws/investigation/{id}` → per-agent investigation stream
- `GET /api/v1/analytics/noise-reduction` → noise reduction summary

---

### 2.2 Incident List (`/incidents`)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  INCIDENTS                                       [+ Create Manual Incident]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FILTER BAR                                                                  │
│  [Status ▾] [Severity ▾] [Service ▾] [Team ▾] [Agent ▾] [Date range ▾]    │
│  Search: [___________________________]                  [Export CSV]         │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│  STATUS │ SEVERITY │ TITLE                  │ SERVICE       │ AGE │ AGENT   │
├─────────┼──────────┼────────────────────────┼───────────────┼─────┼─────────┤
│  OPEN   │ 🔴 CRIT  │ Payment gateway timeout│ checkout-svc  │ 2m  │ SRE ●  │
│  OPEN   │ 🔴 CRIT  │ Redis conn refused     │ auth-service  │ 8m  │ ⏳ Appr│
│  OPEN   │ 🟠 HIGH  │ Elevated error rate    │ payment-api   │ 15m │ ✓ Done │
│  OPEN   │ 🟠 HIGH  │ Slow query detected    │ user-service  │ 42m │ Dev ●  │
│  ACK    │ 🟡 MED   │ Disk usage at 87%      │ data-service  │ 1h  │ None   │
│  RESOL  │ 🟢 LOW   │ Memory spike resolved  │ api-gateway   │ 3h  │ SRE ✓  │
├──────────────────────────────────────────────────────────────────────────────┤
│  Showing 1-20 of 142 incidents        [< Prev] [1] [2] [3] ... [8] [Next >] │
└──────────────────────────────────────────────────────────────────────────────┘
```

**Components required:**
- `IncidentTable` — sortable, filterable table with virtual scrolling
- `FilterBar` — multi-select filters using command palette (cmdk)
- `StatusBadge`, `SeverityBadge`, `AgentStatusBadge` — color-coded pill badges
- Clicking row → navigate to `/incidents/[id]`

---

### 2.3 Incident Detail + Investigation (`/incidents/[id]`)

**This is the most complex and critical screen.**

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  ← Back  │  🔴 CRITICAL  INC-1042: Payment gateway timeout                  │
│           │  checkout-service  │  prod  │  opened 2m ago  │  Unassigned ▾   │
│                                                                              │
│  [Acknowledge] [Assign to me] [🤖 Trigger SRE Agent] [Resolve] [⋯ More]    │
├──────────────────────────────────────┬───────────────────────────────────────┤
│  INCIDENT CONTEXT  (left, 40%)       │  AGENT INVESTIGATION (right, 60%)    │
│                                      │                                      │
│  Overview                            │  ┌────────────────────────────────┐  │
│  ┌────────────────────────────────┐  │  │  SRE AGENT  ●  Investigating   │  │
│  │  Service:  checkout-service    │  │  │  Iteration 4/10 | Conf: 0.42   │  │
│  │  Env:      production          │  │  │  [Stop Agent]  [Force Approve] │  │
│  │  Team:     Platform Team       │  │  └────────────────────────────────┘  │
│  │  On-call:  Jane Smith          │  │                                      │
│  │  SLA Tier: Tier 1              │  │  INVESTIGATION TIMELINE              │
│  │  Alerts:   47 correlated       │  │  (scrollable, real-time stream)      │
│  └────────────────────────────────┘  │                                      │
│                                      │  ▶ 14:22:01  Context Gathering       │
│  Root Cause Analysis                 │    Got topology for checkout-service  │
│  ┌────────────────────────────────┐  │    → 3 upstream deps, 5 downstream   │
│  │  AI generated                  │  │    Found change: v2.3.1 deployed 7m  │
│  │                                │  │                                      │
│  │  Probable cause: payment-gw    │  │  ▶ 14:22:08  Hypothesis #1          │
│  │  service timeout due to        │  │    "Deployment v2.3.1 caused timeout"│
│  │  connection pool exhaustion    │  │    Confidence: 0.65                  │
│  │  following v2.3.1 deploy.      │  │                                      │
│  │                                │  │  ▼ 14:22:12  Tool: query_metrics    │
│  │  Confidence: ████░░░  72%      │  │    ▸ Querying Datadog: checkout-svc  │
│  │                                │  │      error_rate (last 30min)         │
│  │  [Regenerate] [Copy] [Share]   │  │    ✓ Found: spike at 14:15 UTC      │
│  └────────────────────────────────┘  │      correlates with deployment time │
│                                      │                                      │
│  Contributing Alerts (47)            │  ▼ 14:22:19  Tool: query_logs       │
│  [Show all alerts ▾]                 │    ▸ Querying Splunk: checkout-svc   │
│  • checkout: connection timeout 22x  │      pattern "connection refused"    │
│  • payment-gw: pool exhausted 18x    │    ✓ 847 occurrences since 14:15    │
│  • load-balancer: 502 errors 7x      │                                      │
│                                      │  ▶ 14:22:31  Hypothesis refined      │
│  Similar Past Incidents (3)          │    "Connection pool in payment-gw    │
│  ┌────────────────────────────────┐  │     exhausted after deploy"          │
│  │  INC-0891 · 3 weeks ago        │  │    Confidence: 0.79                  │
│  │  Same RCA: pool exhaustion     │  │                                      │
│  │  Resolution: config rollback   │  │  ⏳ 14:22:45  ACTION PROPOSED        │
│  │  MTTR: 12 minutes              │  │  ┌────────────────────────────────┐  │
│  │  [View incident]               │  │  │  Restart payment-gateway with  │  │
│  └────────────────────────────────┘  │  │  increased pool size (50→200)  │  │
│                                      │  │                                  │  │
│  Recent Changes                      │  │  Risk: MEDIUM  |  Reversible: ✓  │  │
│  ┌────────────────────────────────┐  │  │                                  │  │
│  │  ⚡ Deploy v2.3.1  (7m ago)    │  │  │  [✓ Approve]  [✗ Reject]        │  │
│  │    by: Sarah Johnson            │  │  │  [✏ Modify before executing]   │  │
│  │    checkout-service             │  │  └────────────────────────────────┘  │
│  │    [View diff]                 │  │                                      │
│  └────────────────────────────────┘  │  ▶ 14:23:01  Approved by: Jane S.   │
│                                      │    Executing: kubectl rollout...     │
│  Runbooks Suggested (2)              │    ✓ Success: rollout complete       │
│  ┌────────────────────────────────┐  │    Verifying recovery...             │
│  │  • Connection Pool Recovery    │  │    ✓ Error rate normalized (0.1%)   │
│  │    [Execute] [View]            │  │                                      │
│  │  • Service Rollback Procedure  │  │  ✓ 14:23:45  Investigation Complete  │
│  │    [Execute] [View]            │  │    RCA confirmed | Actions executed  │
│  └────────────────────────────────┘  │    [View Full Report] [Postmortem →] │
└──────────────────────────────────────┴───────────────────────────────────────┘
│  CORRELATED ALERTS PANEL (expandable bottom section)                         │
│  ──────────────────────────────────────────────────────────────────────────  │
│  Raw alerts grouped by: source | service | time | [Group by ▾]               │
│  [Alert table with source icon, title, severity, timestamp, status]          │
└──────────────────────────────────────────────────────────────────────────────┘
```

**Components required:**

`IncidentHeader` — title, severity badge, status, quick actions toolbar

`IncidentContext` (left panel):
- `ServiceMetaCard` — service, env, team, on-call, SLA tier
- `RCAPanel` — AI-generated RCA text with confidence progress bar; Regenerate/Copy/Share buttons
- `AlertsAccordion` — contributing alerts list, grouped, collapsible
- `SimilarIncidents` — cards linking to past incidents with resolution summaries
- `RecentChanges` — timeline of change events (deploys, config, feature flags)
- `RunbookSuggestions` — RAG-ranked runbooks with Execute button

`AgentInvestigationPanel` (right panel):
- `AgentStatusHeader` — agent type, live status indicator, iteration counter, confidence bar, Stop button
- `InvestigationTimeline` — chronological, streaming event log:
  - `TimelineEvent` variants:
    - `ContextEvent` — information gathered
    - `HypothesisEvent` — hypothesis formed/updated (expandable, shows reasoning)
    - `ToolCallEvent` — collapsible, shows tool name, params, result
    - `ActionProposalCard` — **most important** — highlighted card with risk badge, action description, [Approve] [Reject] [Modify] buttons
    - `ActionExecutedEvent` — shows execution result (success/failure/output)
    - `ValidationEvent` — recovery confirmation
    - `CompletionEvent` — summary + link to postmortem
- Timeline auto-scrolls to latest event
- Events stream in via `WS /ws/investigation/{incident_id}`

`ActionModifyModal` — when "Modify before executing" is clicked:
- Shows proposed action command / parameters
- Editable fields (e.g., pool size value, timeout duration)
- [Submit Modified] [Cancel]

---

### 2.4 Topology Explorer (`/topology`)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  TOPOLOGY EXPLORER              [Search service...]  [Legend ▾] [Layout ▾]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                    INTERACTIVE GRAPH CANVAS                          │   │
│  │                    (React Flow / @xyflow/react)                      │   │
│  │                                                                      │   │
│  │   ┌──────────┐     ┌──────────┐     ┌──────────┐                   │   │
│  │   │  web-app │────►│ api-gw   │────►│ checkout │                   │   │
│  │   │  ● OK    │     │ ● OK     │  ┌─►│ 🔴 CRIT  │                   │   │
│  │   └──────────┘     └──────────┘  │  └────┬─────┘                   │   │
│  │                                  │       │                          │   │
│  │                    ┌──────────┐  │  ┌────▼─────┐   ┌──────────┐   │   │
│  │                    │ payment  │──┘  │ payment  │──►│  redis   │   │   │
│  │                    │ 🟠 HIGH  │     │ gateway  │   │ 🔴 CRIT  │   │   │
│  │                    └──────────┘     │ 🔴 CRIT  │   └──────────┘   │   │
│  │                                     └──────────┘                   │   │
│  │  Node colors: 🟢 Healthy │ 🟡 Degraded │ 🟠 High │ 🔴 Critical     │   │
│  │  Edge thickness = traffic volume                                    │   │
│  │  Edge color = error rate (green → red gradient)                     │   │
│  │  [Zoom in] [Zoom out] [Fit] [Filter: prod ▾]                       │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  SERVICE DETAIL (slide-in panel on node click):                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  payment-gateway  │  🔴 CRITICAL                        [Full Page →] │  │
│  │  Team: Platform   │  On-call: Jane Smith                              │  │
│  │                                                                      │  │
│  │  Metrics (last 30min):                                               │  │
│  │  Error Rate: ████████████░░ 4.1%  (↑ from 0.2%)                    │  │
│  │  Latency P99: 847ms  (↑ from 120ms)                                 │  │
│  │  Throughput: 1,240 rps (→ normal)                                    │  │
│  │                                                                      │  │
│  │  Active Incidents (2)   │   Recent Changes (1)                       │  │
│  │  • INC-1042 · 2m       │   • Deploy v2.3.1 · 7m ago                │  │
│  │  • INC-1039 · 8m       │                                            │  │
│  │                                                                      │  │
│  │  [View Incidents] [View Runbooks] [Open in New Tab]                  │  │
│  └─────────────────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────────────┘
```

**Components required:**
- `TopologyGraph` — React Flow canvas with custom node and edge components:
  - `ServiceNode` — service name, health icon, incident count badge
  - `DependencyEdge` — thickness = traffic volume, color = error rate, animated on active incidents
- `ServiceDetailPanel` — slide-in side panel (Radix UI Sheet):
  - Mini sparklines for error rate, latency, throughput
  - Active incident links
  - Recent change event list
  - Navigation to full service page
- `TopologyFilterBar` — filter by environment, team, SLA tier, health status
- `LayoutSelector` — Dagre (hierarchical), force-directed, elk.js options

**Data:**
- `GET /api/v1/topology/services` → all services with current health
- `WS /ws/incidents` → update node colors in real-time

---

### 2.5 Runbook Library (`/runbooks`)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  RUNBOOKS                  [Semantic search...]                [+ New Runbook]│
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FILTER: [Service ▾] [Type: all/script/yaml/markdown ▾] [Source ▾]          │
│                                                                              │
│  TITLE                      │ SERVICE      │ SUCCESS RATE │ LAST USED       │
│  ──────────────────────────────────────────────────────────────────────────  │
│  Connection Pool Recovery    │ payment-gw   │ ████░  82%   │ 2h ago         │
│  Redis Flush + Restart       │ auth-service │ █████  95%   │ 1d ago         │
│  Kubernetes Pod Restart      │ (all)        │ ████░  88%   │ 3h ago         │
│  Service Rollback Procedure  │ checkout-svc │ ███░░  71%   │ 5d ago         │
│  Database Vacuum + Analyze   │ data-service │ █████ 100%   │ 12d ago        │
│  [+ 47 more]                                                                │
└──────────────────────────────────────────────────────────────────────────────┘

Runbook Editor (/runbooks/[id]):
┌──────────────────────────────────────────────────────────────────────────────┐
│  ← Runbooks  │  Connection Pool Recovery  │  [Save] [Test Run] [⋯]          │
├──────────────────────────────────────────────────────────────────────────────┤
│  METADATA (left)             │  CONTENT EDITOR (right, Monaco)              │
│  Service: payment-gateway    │                                               │
│  Tags: [connection] [pool]   │  # Connection Pool Recovery                  │
│  Type: ○ Script ● YAML ○ MD  │                                               │
│  Trigger patterns:           │  ## When to use                              │
│  • "pool exhausted"          │  When payment-gateway shows connection pool   │
│  • "connection refused"      │  exhaustion errors (ORA-12519 or similar)    │
│                              │                                               │
│  Exec history (last 10):     │  ## Steps                                    │
│  ✓ 2h ago - Jane (auto)      │  ```bash                                     │
│  ✓ 3d ago - Bob (manual)     │  kubectl rollout restart deploy/payment-gw   │
│  ✗ 5d ago - auto (failed)    │  kubectl set env deploy/payment-gw           │
│                              │    DB_POOL_SIZE=200                           │
│  Success rate: 82%           │  ```                                         │
│                              │                                               │
│  Approval required: ○ Yes    │  ## Validation                               │
│  Allowed roles: responder+   │  Check error rate drops below 0.5%           │
└──────────────────────────────┴───────────────────────────────────────────────┘
```

**Components required:**
- `RunbookTable` — searchable (semantic search via `/api/v1/runbooks/search?q=`)
- `RunbookEditor` — Monaco editor (code) + form for metadata
- `ExecutionHistoryList` — past runs with status, executor, timestamp
- `TestRunModal` — dry-run a runbook with custom params, shows preview output

---

### 2.6 Integration Management (`/integrations`)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  INTEGRATIONS                                          [+ Add Integration]   │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CONNECTED (6)                                                               │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  [Datadog]   ● Connected  12,482 events/hr  [Configure] [Test] [✕] │    │
│  │  [Splunk]    ● Connected  3,291 events/hr   [Configure] [Test] [✕] │    │
│  │  [Prometheus]● Connected  89,441 events/hr  [Configure] [Test] [✕] │    │
│  │  [GitHub]    ● Connected  Change tracking   [Configure] [Test] [✕] │    │
│  │  [Slack]     ● Connected  #incidents-prod   [Configure] [Test] [✕] │    │
│  │  [ServiceNow]● Connected  Ticket sync       [Configure] [Test] [✕] │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  AVAILABLE INTEGRATIONS                                                      │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐              │
│  │  New Relic │ │  Dynatrace │ │  PagerDuty │ │  Grafana   │              │
│  │  [Connect] │ │  [Connect] │ │  [Connect] │ │  [Connect] │              │
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘              │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐              │
│  │   Jira     │ │   Teams    │ │  ArgoCD    │ │  GitLab    │              │
│  │  [Connect] │ │  [Connect] │ │  [Connect] │ │  [Connect] │              │
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘              │
│                                                                              │
│  WEBHOOK RECEIVER URL (for custom tools):                                   │
│  https://aiops.internal/api/v1/events/webhook                               │
│  API Key: [••••••••••••••] [Copy] [Regenerate]                             │
└──────────────────────────────────────────────────────────────────────────────┘

Integration Config Modal (e.g., Datadog):
┌──────────────────────────────────────────────────────────────────────────────┐
│  Configure Datadog Integration                                    [✕ Close]  │
├──────────────────────────────────────────────────────────────────────────────┤
│  API Key: [•••••••••••••••••••••••••••••]                                   │
│  App Key: [•••••••••••••••••••••••••••••]                                   │
│  Site:    [datadoghq.com          ▾]  (US1/US3/EU/AP1)                     │
│                                                                              │
│  Pull metrics for agent investigations: ● Yes  ○ No                        │
│  Inbound webhooks (receive alerts):     ● Yes  ○ No                        │
│  Webhook secret: [••••••••••••••]   [Webhook URL: Copy]                    │
│                                                                              │
│  Severity mapping:                                                           │
│  Datadog P1 → Critical  │  P2 → High  │  P3 → Medium  │  P4/5 → Low       │
│                                                                              │
│  [Test Connection]  →  ✓ Connected — found 3 monitors                       │
│                                                                              │
│  [Save]  [Cancel]                                                            │
└──────────────────────────────────────────────────────────────────────────────┘
```

**Components required:**
- `IntegrationGrid` — connected + available sections
- `IntegrationCard` — logo, connection status LED, event rate badge, actions
- `IntegrationConfigModal` — per-integration form (each integration has different fields)
- `WebhookEndpointDisplay` — URL copy + API key management

---

### 2.7 Analytics (`/analytics`)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  ANALYTICS                                [Date range: Last 30 days ▾]      │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ROW 1: KEY METRICS (KPI cards)                                              │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌────────────────────┐ │
│  │   MTTR       │ │  MTTA        │ │  Noise       │ │  Agent Accuracy    │ │
│  │   14.2 min   │ │  2.1 min     │ │  Reduction   │ │  (RCA confirmed)   │ │
│  │   ▼ -32%     │ │  ▼ -61%      │ │   99.5%      │ │   87%              │ │
│  │   vs 30d ago │ │  vs 30d ago  │ │              │ │                    │ │
│  └──────────────┘ └──────────────┘ └──────────────┘ └────────────────────┘ │
│                                                                              │
│  ROW 2: CHARTS (2-column)                                                    │
│  ┌─────────────────────────────────┐  ┌──────────────────────────────────┐  │
│  │  INCIDENT VOLUME OVER TIME      │  │  ALERT NOISE FUNNEL              │  │
│  │  (Line chart, incidents vs      │  │  (Sankey or bar)                 │  │
│  │   raw alerts — shows reduction) │  │  Raw alerts: 4.2M/mo             │  │
│  │                                 │  │  After dedup:    892K            │  │
│  │  [30d trend]                    │  │  After seasonal: 48K             │  │
│  └─────────────────────────────────┘  │  After correlation: 2.1K         │  │
│                                       │  Incidents created: 142          │  │
│  ┌─────────────────────────────────┐  └──────────────────────────────────┘  │
│  │  MTTR BY SERVICE (horizontal    │  ┌──────────────────────────────────┐  │
│  │  bar chart, top 10 worst)       │  │  LLM COST BREAKDOWN              │  │
│  │                                 │  │  (Donut: Claude vs GPT vs local) │  │
│  │  payment-gateway   │████ 28min  │  │  Total this month: $247.32       │  │
│  │  checkout-service  │███  21min  │  │  Per incident avg: $1.74         │  │
│  │  auth-service      │██   14min  │  │  Claude Sonnet: 68%              │  │
│  │  ...               │            │  │  GPT-4o: 21%  │ Local: 11%       │  │
│  └─────────────────────────────────┘  └──────────────────────────────────┘  │
│                                                                              │
│  ROW 3: AGENT PERFORMANCE TABLE                                              │
│  AGENT     │ INVESTIGATIONS │ RCA ACCURACY │ ACTIONS TAKEN │ SUCCESS RATE   │
│  SRE Agent │     234        │    87%        │     189       │    91%         │
│  Dev Agent │      47        │    81%        │      38       │    87%         │
│  Security  │      12        │    92%        │       8       │    88%         │
└──────────────────────────────────────────────────────────────────────────────┘
```

**Components required:**
- `KPICard` — metric, trend arrow, comparison period
- `IncidentVolumeChart` — dual-line recharts (raw alerts vs incidents)
- `NoiseFunnelChart` — bar or Sankey showing noise reduction stages
- `MTTRByServiceChart` — horizontal bar chart, sortable
- `LLMCostPieChart` — donut with cost breakdown per provider
- `AgentPerformanceTable` — tabular with accuracy and success rate bars

---

### 2.8 Agent Management (`/agents`)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  AGENT MANAGEMENT                                                            │
├─────────────────────────────┬────────────────────────────────────────────────┤
│  AGENT CONFIG               │  ACTIVE INVESTIGATIONS                        │
│                             │                                               │
│  SRE Agent          ● ON    │  INC-1042  SRE Agent  ● Running  iter 4/10   │
│  Trigger: all P1/P2         │  INC-1039  SRE Agent  ⏳ Approval pending     │
│  Auto-approve: LOW risk     │  INC-1035  Dev Agent  ✓ Complete              │
│  Max iterations: 10         │  INC-1031  Sec Agent  ✓ Complete              │
│  Timeout: 10min             │                                               │
│  [Configure]                │  RECENT COMPLETED (last 24h)                  │
│                             │  34 completed │ 31 resolved │ 3 failed        │
│  Dev Agent          ○ OFF   │                                               │
│  Trigger: error_tracking    │  APPROVAL QUEUE (3 pending)                   │
│  Repos: [org/repo ▾]        │  ┌──────────────────────────────────────────┐ │
│  [Configure] [Enable]       │  │  INC-1042 · Restart payment-gw           │ │
│                             │  │  Risk: MEDIUM | Reversible: ✓            │ │
│  Security Agent     ● ON    │  │  [Approve] [Reject] [View Investigation]  │ │
│  Trigger: SIEM alerts       │  ├──────────────────────────────────────────┤ │
│  [Configure]                │  │  INC-1039 · kubectl rollout restart      │ │
│                             │  │  Risk: LOW | Reversible: ✓               │ │
│  RISK THRESHOLDS            │  │  [Approve] [Reject] [View Investigation]  │ │
│  AUTO < 0.3                 │  └──────────────────────────────────────────┘ │
│  NOTIFY 0.3–0.7             │                                               │
│  BLOCK ≥ 0.7                │                                               │
└─────────────────────────────┴────────────────────────────────────────────────┘
```

---

### 2.9 LLM Configuration (`/settings/llm`)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  LLM PROVIDER CONFIGURATION                                                  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  PROVIDERS                                                                   │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │  Anthropic (Claude)          ● Active    [Test] [Configure]          │   │
│  │  API Key: [••••••••••••••••••]                                       │   │
│  │  Models: claude-sonnet-4-6, claude-haiku-4-5                         │   │
│  │  Monthly spend: $178.40   Requests: 8,421                            │   │
│  ├──────────────────────────────────────────────────────────────────────┤   │
│  │  OpenAI                      ● Active    [Test] [Configure]          │   │
│  │  API Key: [••••••••••••••••••]                                       │   │
│  │  Models: gpt-4o, gpt-4o-mini                                         │   │
│  │  Monthly spend: $52.18    Requests: 1,834                            │   │
│  ├──────────────────────────────────────────────────────────────────────┤   │
│  │  Ollama (Local)              ● Running   [Configure]                 │   │
│  │  Endpoint: http://ollama:11434                                        │   │
│  │  Models loaded: llama3.1:8b, llama3.2:70b, nomic-embed-text         │   │
│  │  GPU: NVIDIA A100 (40GB)  │  VRAM used: 28.4GB / 40GB               │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  ROUTING RULES                                                               │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │  Task Type              Primary              Fallback 1   Fallback 2 │   │
│  │  Agent reasoning   [claude-sonnet-4-6 ▾]   [gpt-4o ▾]  [llama70b▾] │   │
│  │  Summarization     [claude-haiku-4-5  ▾]   [gpt-4o-mini▾][llama8b▾] │   │
│  │  Code generation   [claude-sonnet-4-6 ▾]   [gpt-4o ▾]  [codellama▾]│   │
│  │  Classification    [llama3.1:8b       ▾]   [haiku ▾]   [gpt-mini ▾] │   │
│  │  Embeddings        [nomic-embed-text  ▾]   [text-3-sm▾] [—]         │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  BUDGET CONTROLS                                                             │
│  Monthly budget cap: [$500 ___]   Alert at: [80%]  Block at: [95%]         │
│  Per-incident max:   [$10 ___]    Auto-switch to local if exceeded: ● Yes   │
│                                                                              │
│  [Save Configuration]                                                        │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Global UI Components

### 3.1 Real-time Notification System

```
Toast/Banner behavior:
  New CRITICAL incident    → full-width banner (red) + sound alert (optional)
  New HIGH incident        → slide-in toast (orange, top-right, 10s)
  Agent action requires approval → persistent notification badge + toast
  Agent completes RCA      → toast (green, top-right, 5s)
  Integration disconnected → persistent warning bar (yellow)
  Action executed success  → toast (green)
  Action executed failed   → toast (red) + link to incident

Approval notifications (highest priority):
  • Desktop browser notification (if permission granted)
  • In-app banner at top of page
  • Badge count in topbar
```

### 3.2 Global Search (Command Palette)

```
Trigger: Cmd/Ctrl + K

Results:
  Incidents:   INC-1042  Payment gateway timeout  [🔴 Critical]
  Services:    checkout-service                   [🔴 Health: Critical]
  Runbooks:    Connection Pool Recovery            [82% success]
  Integrations: Datadog                           [● Connected]
  
Actions:
  > trigger sre agent for INC-1042
  > create incident "Redis memory spike"
  > view topology for payment-gateway
```

### 3.3 Postmortem Generator (Modal / Drawer)

```
Triggered from resolved incidents:

┌──────────────────────────────────────────────────────────────┐
│  POSTMORTEM GENERATOR                     [Export PDF] [Copy] │
├──────────────────────────────────────────────────────────────┤
│  Auto-generated from incident INC-1042 + agent investigation │
│                                                              │
│  Title: [Connection Pool Exhaustion in Payment Gateway   ]   │
│                                                              │
│  [Markdown editor — Monaco — pre-filled by AI]              │
│                                                              │
│  ## Summary                                                  │
│  On April 19 at 14:15 UTC, the payment-gateway service...   │
│                                                              │
│  ## Timeline                                                 │
│  14:15 — Deployment v2.3.1 to checkout-service              │
│  14:17 — First connection timeout alerts fire               │
│  ...                                                         │
│                                                              │
│  ## Root Cause                                               │
│  v2.3.1 reduced the default DB_POOL_SIZE from 200 to 50...  │
│                                                              │
│  ## Action Items                                             │
│  - [ ] Add pool size to pre-deploy checklist                │
│  - [ ] Add alert for pool usage > 80%                       │
│                                                              │
│  [Regenerate Section] [Edit in full editor]                  │
│  [Save to ServiceNow] [Save to Confluence] [Save locally]   │
└──────────────────────────────────────────────────────────────┘
```

---

## 4. Frontend Technical Specifications

### State Management

```typescript
// Zustand stores
useIncidentStore     → active incidents, filters, selected incident
useAgentStore        → agent statuses, pending approvals, investigation states
useTopologyStore     → service graph data, health states
useNotificationStore → toast queue, approval queue
useAuthStore         → user session, RBAC permissions

// TanStack Query
useIncidents()          → GET /api/v1/incidents (cached, refetch 30s)
useIncident(id)         → GET /api/v1/incidents/{id} (cached, refetch 5s when open)
useTopology()           → GET /api/v1/topology/services (cached, refetch 60s)
useRunbooks(search?)    → GET /api/v1/runbooks[?q=]
useAnalytics(range)     → GET /api/v1/analytics/* (cached, refetch 5min)
```

### WebSocket Connection Manager

```typescript
// Singleton WebSocket manager
class WSManager {
  subscribeToIncidents(cb: (event: IncidentEvent) => void): Unsubscribe
  subscribeToInvestigation(id: string, cb: (event: AgentEvent) => void): Unsubscribe
  subscribeToNotifications(userId: string, cb: (n: Notification) => void): Unsubscribe
  
  // Auto-reconnect with exponential backoff
  // Heartbeat every 30s
  // Re-subscribe on reconnect
}
```

### Permission-Based UI Rendering

```typescript
// RBAC hooks
const { can } = usePermissions()
can('approve_action')    → show Approve button
can('trigger_agent')     → show "Trigger SRE Agent" button
can('edit_runbook')      → show Edit button in RunbookEditor
can('manage_integration')→ show Configure/Delete buttons
```

### Responsive Breakpoints

```
Mobile (≤768px):  Incident list only; detail view stack; sidebar hidden
Tablet (≤1280px): Sidebar collapsed to icons; single-column layouts
Desktop (>1280px): Full two-column layouts; all panels visible
```

---

## 5. Screen Inventory Summary

| Route | Screen | Priority | Complexity |
|---|---|---|---|
| `/` | Command Center | P0 | High |
| `/incidents` | Incident List | P0 | Medium |
| `/incidents/[id]` | Incident Detail + Investigation | P0 | Very High |
| `/topology` | Topology Explorer | P1 | High |
| `/runbooks` | Runbook Library | P1 | Medium |
| `/runbooks/[id]` | Runbook Editor | P1 | Medium |
| `/integrations` | Integration Management | P1 | Medium |
| `/analytics` | Analytics Dashboard | P2 | Medium |
| `/agents` | Agent Management + Approvals | P1 | Medium |
| `/settings/llm` | LLM Provider Config | P2 | Low |
| `/settings/teams` | Teams + On-call Setup | P2 | Low |
| Login/Auth | Authentication | P0 | Low |
