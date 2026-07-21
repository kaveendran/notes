# AIOps AI Agent Orchestration Platform — System Architecture

**Type:** AI Agent Orchestration Layer (sits on top of existing monitoring tools)  
**Backend:** Python + FastAPI microservices  
**LLM Strategy:** Multi-provider routing (Claude → GPT-4 → Open-source)  
**Deployment:** On-premises / self-hosted (Docker + Kubernetes, air-gap capable)

---

## 1. Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        MONITORING TOOLS (External)                          │
│  Datadog │ Splunk │ PagerDuty │ New Relic │ Prometheus │ Grafana │ Dynatrace│
└────────────────────────┬────────────────────────────────────────────────────┘
                         │ Webhooks / REST / gRPC / SNMP
                         ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          INGESTION LAYER                                    │
│  ┌──────────────┐  ┌──────────────────┐  ┌──────────────────────────────┐  │
│  │ Webhook      │  │ Polling Collectors│  │  Event Normalizer            │  │
│  │ Receiver API │  │ (Prometheus,      │  │  (JSON → Standard Schema)    │  │
│  │ (FastAPI)    │  │  SNMP, Syslog)   │  │                              │  │
│  └──────┬───────┘  └────────┬─────────┘  └──────────────┬───────────────┘  │
│         └──────────────────►│◄──────────────────────────┘                  │
│                             ▼                                               │
│                    ┌────────────────┐                                       │
│                    │  Kafka Topics  │                                       │
│                    │ raw-events     │                                       │
│                    │ normalized     │                                       │
│                    │ enriched       │                                       │
│                    └───────┬────────┘                                       │
└───────────────────────────┼─────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CORRELATION + ENRICHMENT ENGINE                          │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────────────┐  │
│  │  Alert Deduper   │  │  ML Correlator   │  │  Context Enricher        │  │
│  │  (Redis bloom    │  │  (topology-aware │  │  (CMDB, Topology Graph,  │  │
│  │   filter)        │  │   + textual      │  │   Change Events,         │  │
│  │                  │  │   similarity)    │  │   Service Ownership)     │  │
│  └──────────────────┘  └──────────────────┘  └──────────────────────────┘  │
│  ┌──────────────────┐  ┌──────────────────┐                                 │
│  │  Change          │  │  Noise Suppressor│                                 │
│  │  Correlator      │  │  (seasonality    │                                 │
│  │  (CI/CD, GitOps) │  │   ML patterns)  │                                 │
│  └──────────────────┘  └──────────────────┘                                 │
└─────────────────────────────┬───────────────────────────────────────────────┘
                              │ Incident Created / Updated
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                      MCP SERVER LAYER                                       │
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                    Platform MCP Server (FastAPI)                      │  │
│  │   Exposes tools to AI Agents via Model Context Protocol               │  │
│  │                                                                       │  │
│  │  Tools:                                                               │  │
│  │  • query_metrics(source, service, time_range)                         │  │
│  │  • query_logs(source, service, pattern, time_range)                   │  │
│  │  • query_traces(service, trace_id)                                    │  │
│  │  • get_topology(service) → dependency graph                           │  │
│  │  • get_recent_changes(service, hours)                                 │  │
│  │  • get_similar_incidents(incident_id, top_k)                          │  │
│  │  • get_runbooks(service, error_type)                                  │  │
│  │  • execute_runbook(runbook_id, params) → requires approval            │  │
│  │  • create_ticket(system, title, body, priority)                       │  │
│  │  • send_notification(channel, message)                                │  │
│  │  • get_on_call(service) → team/person                                 │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│  External MCP Client Connections (inbound):                                 │
│  Claude Desktop │ GitHub Copilot │ Custom AI Agents │ IDE Extensions        │
└──────────────────────────────┬──────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    AI AGENT ORCHESTRATOR                                    │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    Agent Coordinator (LangGraph)                     │   │
│  │   Routes incidents to appropriate agents based on:                   │   │
│  │   • Incident type (infra / code / security)                          │   │
│  │   • Confidence score from correlator                                 │   │
│  │   • Current agent load / queue depth                                 │   │
│  └──────────┬──────────────────┬──────────────────┬────────────────────┘   │
│             │                  │                  │                         │
│             ▼                  ▼                  ▼                         │
│  ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────────────┐   │
│  │   SRE Agent      │ │   Dev Agent      │ │   Security Agent         │   │
│  │                  │ │                  │ │                          │   │
│  │ • Hypothesis     │ │ • Error trace    │ │ • Signal triage          │   │
│  │   generation     │ │   analysis       │ │ • Threat correlation     │   │
│  │ • Metric queries │ │ • Code diff      │ │ • CVE context lookup     │   │
│  │ • Log analysis   │ │   analysis       │ │ • SOP-grounded response  │   │
│  │ • Topology walk  │ │ • Fix suggestion │ │ • Escalation decision    │   │
│  │ • RCA synthesis  │ │ • PR generation  │ │                          │   │
│  │ • Runbook match  │ │ • Test writing   │ │                          │   │
│  │ • Remediation    │ │ • CI re-trigger  │ │                          │   │
│  └──────────────────┘ └──────────────────┘ └──────────────────────────┘   │
│             │                  │                  │                         │
│             └──────────────────┴──────────────────┘                        │
│                                │                                            │
│                                ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │              Human-in-the-Loop Approval Gate                         │   │
│  │                                                                      │   │
│  │   LOW RISK actions → auto-execute                                    │   │
│  │   MEDIUM RISK actions → notify + 30s timeout auto-approve            │   │
│  │   HIGH RISK actions → block until explicit human approval            │   │
│  │                                                                      │   │
│  │   Risk scoring: action type × blast radius × reversibility           │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                      LLM ROUTER LAYER                                       │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    LiteLLM Proxy + Custom Router                     │   │
│  │                                                                      │   │
│  │   Task → Model Routing Logic:                                        │   │
│  │                                                                      │   │
│  │   complex_reasoning (agent loops, RCA)  → Claude Sonnet/Opus        │   │
│  │   summarization (postmortem, status)    → GPT-4o-mini / Claude Haiku│   │
│  │   embeddings (RAG, similarity search)   → local model (nomic-embed) │   │
│  │   code_generation (fixes, runbooks)     → Claude Sonnet             │   │
│  │   classification (alert type, severity) → Llama 3.2 (Ollama local)  │   │
│  │   low_cost_tasks (dedup, tagging)       → Llama 3.1 8B (Ollama)     │   │
│  │                                                                      │   │
│  │   Fallback chain: primary → secondary → local (always available)    │   │
│  │   Rate limit management + cost tracking per provider                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  Providers:                                                                 │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────────────┐   │
│  │ Anthropic  │  │  OpenAI    │  │  Ollama    │  │  Azure OpenAI      │   │
│  │ Claude     │  │  GPT-4o    │  │  (local)   │  │  (optional)        │   │
│  │ (primary)  │  │  (fallback)│  │  Llama 3.x │  │                    │   │
│  └────────────┘  └────────────┘  └────────────┘  └────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ACTION EXECUTION + INTEGRATION LAYER                     │
│                                                                             │
│  ┌─────────────────┐ ┌──────────────────┐ ┌───────────────────────────┐   │
│  │  ITSM Connector │ │  ChatOps         │ │  CI/CD Connector          │   │
│  │                 │ │  Connector       │ │                           │   │
│  │  • ServiceNow   │ │  • Slack         │ │  • GitHub API             │   │
│  │  • Jira         │ │  • Teams         │ │  • GitLab API             │   │
│  │  • Linear       │ │  • PagerDuty     │ │  • Jenkins                │   │
│  └─────────────────┘ │  (notify/ack)   │ │  • ArgoCD                 │   │
│                      └──────────────────┘ └───────────────────────────┘   │
│  ┌─────────────────┐ ┌──────────────────┐ ┌───────────────────────────┐   │
│  │  Cloud Executor │ │  Runbook Engine  │ │  Monitoring Write-back    │   │
│  │                 │ │                  │ │                           │   │
│  │  • kubectl CLI  │ │  • Script runner │ │  • Suppress alerts        │   │
│  │  • AWS CLI      │ │  • Ansible       │ │  • Create silences        │   │
│  │  • Azure CLI    │ │  • SSH executor  │ │  • Set maintenance windows│   │
│  │  • Terraform    │ │  • API calls     │ │                           │   │
│  └─────────────────┘ └──────────────────┘ └───────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         DATA STORES                                         │
│                                                                             │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │  PostgreSQL + TimescaleDB                                             │  │
│  │  • incidents, alerts, correlations (relational)                       │  │
│  │  • time-series metrics snapshots (TimescaleDB hypertables)            │  │
│  │  • audit log, agent action history                                    │  │
│  │  • user/team/integration config                                       │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│  ┌─────────────────────────────┐  ┌───────────────────────────────────────┐ │
│  │  Apache AGE (PostgreSQL     │  │  pgvector (PostgreSQL extension)      │ │
│  │  graph extension)           │  │                                       │ │
│  │  • Service topology graph   │  │  • Runbook embeddings (RAG)           │ │
│  │  • Dependency relationships │  │  • Historical incident embeddings     │ │
│  │  • Impact blast radius      │  │  • Log pattern embeddings             │ │
│  │  • Resource ownership       │  │  • Similarity search for             │ │
│  │    (teams, services, SLAs)  │  │    "similar incidents"               │ │
│  └─────────────────────────────┘  └───────────────────────────────────────┘ │
│  ┌─────────────────────────────┐  ┌───────────────────────────────────────┐ │
│  │  Redis                      │  │  MinIO (S3-compatible)                │ │
│  │  • Event deduplication      │  │  • Raw event archive                  │ │
│  │  • Bloom filter (alerts)    │  │  • Agent investigation artifacts      │ │
│  │  • Pub/Sub (real-time UI)   │  │  • Postmortem documents               │ │
│  │  • Celery broker            │  │  • Runbook files                      │ │
│  │  • Rate limit state         │  │  • LLM response cache                 │ │
│  │  • Agent context cache      │  │                                       │ │
│  └─────────────────────────────┘  └───────────────────────────────────────┘ │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │  Apache Kafka (or Redpanda for smaller deployments)                   │  │
│  │  Topics: raw-events │ normalized-alerts │ enriched-incidents │         │  │
│  │          agent-actions │ audit-log │ notification-queue               │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Microservices Breakdown

### 2.1 `ingestion-service` (FastAPI)
**Purpose**: Receive alerts/events from external monitoring tools

```
Endpoints:
  POST /api/v1/events/webhook          → generic webhook receiver
  POST /api/v1/events/datadog          → Datadog-specific format
  POST /api/v1/events/pagerduty        → PagerDuty webhook
  POST /api/v1/events/prometheus       → Alertmanager webhook
  POST /api/v1/events/splunk           → Splunk HTTP Event Collector format
  POST /api/v1/events/generic          → OpenTelemetry-aligned JSON

Processing:
  1. Validate HMAC signature (per integration)
  2. Parse to standard AlertEvent schema
  3. Publish to Kafka: topic=raw-events
  4. Return 202 Accepted (async processing)

Standard AlertEvent Schema:
  {
    "id": "uuid",
    "source": "datadog|prometheus|splunk|...",
    "source_id": "original-alert-id",
    "title": "string",
    "description": "string",
    "severity": "critical|high|medium|low|info",
    "status": "firing|resolved|acknowledged",
    "service": "string",
    "environment": "prod|staging|dev",
    "tags": {"key": "value"},
    "timestamp": "ISO8601",
    "raw_payload": "original JSON"
  }
```

### 2.2 `correlation-service` (FastAPI + Celery workers)
**Purpose**: ML-based alert deduplication, grouping, enrichment

```
Components:
  DeduplicationFilter:
    - Redis Bloom filter on (source_id + service + title hash)
    - Exact duplicate → suppressed (update count)
    - Near-duplicate → merge into existing alert

  SeasonalityFilter:
    - Checks alert fingerprint against known recurring pattern store
    - Pattern store: Redis sorted sets of (fingerprint, cron_pattern, suppression_count)
    - Auto-learns patterns after 5+ occurrences at similar times
    - Suppresses matching alerts; logs suppression for audit

  CorrelationEngine:
    - TextSimilarity: sentence-transformer embeddings (local model)
      cosine similarity > 0.82 threshold → candidate for grouping
    - TopologyCorrelation: Apache AGE graph traversal
      MATCH (a)-[:DEPENDS_ON*1..3]-(b) WHERE a.name = alert.service
      → alerts from topologically adjacent services scored higher
    - TemporalCorrelation: sliding window (default 15min)
      alerts within window from same service cluster → strong candidate
    - ChangeCorrelation: compares alert timestamp vs change event log
      change within 30min prior to alert onset → flag as candidate root cause

  Incident Grouper:
    - Combines correlation scores (weighted: topology 40%, text 35%, temporal 25%)
    - Score > threshold → merge into existing incident OR create new incident
    - Incident = correlated group of alerts with unified context

  Enrichment:
    - Topology graph lookup: service owner, team, SLA tier, dependencies
    - Change event lookup: recent deployments, config changes (from Git, CI/CD)
    - RAG lookup: retrieve similar past incidents from pgvector
    - On-call lookup: current on-call person for affected service

Workers: Celery with Redis broker, 4-8 parallel workers
Throughput target: 10,000 events/minute sustained
```

### 2.3 `mcp-server` (FastAPI + MCP Python SDK)
**Purpose**: Expose platform tools and context to AI agents via Model Context Protocol

```
Protocol: MCP over SSE (Server-Sent Events) or stdio transport
Auth: API key per agent session + RBAC on tools

Tool Definitions:
  query_metrics(source, service, metric_name, start, end, step)
    → calls Datadog/Prometheus/etc API → returns time series JSON

  query_logs(source, service, query, start, end, limit=100)
    → calls Splunk/Elastic/Loki API → returns log lines

  query_traces(service, trace_id=None, start=None, end=None)
    → calls Jaeger/Datadog APM → returns trace spans

  get_topology(service, depth=2)
    → Apache AGE graph query → returns nodes + edges JSON

  get_recent_changes(service, hours=2)
    → queries change_events table → deployments, config changes, feature flags

  get_similar_incidents(incident_id=None, description=None, top_k=5)
    → pgvector similarity search on incident embeddings → returns ranked incidents

  get_runbooks(service=None, error_type=None, top_k=3)
    → pgvector similarity search on runbook embeddings → returns ranked runbooks

  execute_runbook(runbook_id, params, dry_run=True)
    → requires approval gate check → executes via RunbookEngine

  create_ticket(system, title, description, priority, labels)
    → calls ServiceNow/Jira/Linear API

  send_notification(target, message, urgency)
    → calls Slack/Teams webhook

  approve_action(action_id)
    → marks agent-proposed action as approved in ActionQueue

  get_on_call(service)
    → queries on-call schedule → returns current on-call contact

Resources (MCP Resources, read-only):
  incident://{incident_id}   → full incident context
  topology://{service}       → service dependency graph
  runbook://{runbook_id}     → runbook content
```

### 2.4 `agent-orchestrator` (FastAPI + LangGraph)
**Purpose**: Route incidents to agents, manage agent lifecycle, enforce approval gates

```
Framework: LangGraph (state machine for agent loops)
Agent State:
  {
    "incident_id": str,
    "agent_type": "sre|dev|security",
    "hypothesis_stack": [str],     # current hypotheses being tested
    "evidence": [{signal, value, assessment}],
    "tool_calls": [history],
    "rca_draft": str,
    "proposed_actions": [Action],
    "status": "investigating|awaiting_approval|executing|resolved",
    "iteration": int,              # max 10 to prevent runaway loops
    "confidence": float            # 0.0-1.0 RCA confidence score
  }

SRE Agent Loop (LangGraph):
  START
    → context_gathering_node (get topology, service info, on-call, recent changes)
    → hypothesis_generation_node (LLM: Claude Sonnet → generate 3 hypotheses ranked by likelihood)
    → investigation_loop:
        while confidence < 0.85 and iterations < 10:
          → select_tool_for_hypothesis (LLM decides next tool call)
          → execute_tool_via_mcp
          → evaluate_evidence (LLM: does evidence support/refute hypothesis?)
          → if refuted → try next hypothesis
          → if supported → dig deeper OR converge on RCA
    → rca_synthesis_node (LLM: Claude Sonnet → generate structured RCA)
    → action_planning_node (LLM: propose remediation steps)
    → approval_gate_node (check risk scores, route to human if needed)
    → execution_node (execute approved actions via MCP tools)
    → validation_node (verify recovery via metrics)
    → postmortem_generation_node (LLM: Claude → generate postmortem draft)
  END

Dev Agent Loop:
  START
    → error_trace_analysis (get Error Tracking / APM traces)
    → code_diff_analysis (get recent commits affecting failing code paths)
    → fix_generation (LLM: Claude Sonnet → generate code fix)
    → test_generation (LLM: Claude Sonnet → write unit tests for fix)
    → pr_creation (GitHub/GitLab API → open PR with fix + tests + context)
  END

Security Agent Loop:
  START
    → signal_triage (classify threat type, severity, affected scope)
    → behavior_correlation (correlate with user behavior, network events)
    → threat_context_lookup (CVE databases, threat intel feeds)
    → sop_retrieval (RAG search for matching SOPs from knowledge base)
    → recommendation_synthesis (LLM: structured response with evidence)
    → escalation_decision (auto-escalate or notify SOC)
  END

Approval Gate:
  risk_score = action_risk_matrix[action_type] × blast_radius_score × (1 - reversibility_score)
  risk_score < 0.3  → auto_execute (log only)
  0.3 ≤ risk < 0.7  → notify_and_timeout (30s auto-approve if no response)
  risk_score ≥ 0.7  → block_until_human_approval (via UI or Slack)
```

### 2.5 `llm-router` (FastAPI + LiteLLM)
**Purpose**: Multi-provider LLM routing with fallback, cost tracking, rate limits

```
Routing Table:
  task_type           | primary_model              | fallback_1          | fallback_2
  ─────────────────── | ────────────────────────── | ─────────────────── | ──────────────
  agent_reasoning     | claude-sonnet-4-6          | gpt-4o              | llama3.2:70b
  summarization       | claude-haiku-4-5           | gpt-4o-mini         | llama3.1:8b
  code_generation     | claude-sonnet-4-6          | gpt-4o              | codellama:34b
  classification      | llama3.1:8b (local)        | claude-haiku-4-5    | gpt-4o-mini
  embeddings          | nomic-embed-text (local)   | text-embed-3-small  | -
  postmortem          | claude-opus-4-6            | gpt-4o              | llama3.2:70b
  runbook_gen         | claude-sonnet-4-6          | gpt-4o              | codellama:34b

Local models via Ollama (air-gap capable):
  - llama3.1:8b     (classification, low-cost tasks)
  - llama3.2:70b    (complex reasoning fallback)
  - codellama:34b   (code generation fallback)
  - nomic-embed-text (embeddings, always local)

LiteLLM Config:
  - Cost tracking per request (stored in PostgreSQL)
  - Rate limit per provider (config-driven)
  - Request timeout: 30s primary, 45s fallback
  - Response caching: Redis (TTL 5min for identical prompts)
  - Prompt compression for large contexts (LLMLingua or similar)

Endpoints:
  POST /llm/chat          → route and execute chat completion
  POST /llm/embed         → route and execute embedding
  GET  /llm/usage         → cost and usage stats
  GET  /llm/models        → available models and health
```

### 2.6 `api-gateway` (FastAPI)
**Purpose**: Unified REST + WebSocket API for frontend and external consumers

```
Authentication:
  - JWT tokens (access: 15min, refresh: 7 days)
  - API keys (for integrations, long-lived)
  - RBAC: admin | analyst | responder | viewer | integration

REST Endpoints:
  Incidents:
    GET    /api/v1/incidents                    → list (filter, sort, paginate)
    GET    /api/v1/incidents/{id}               → detail with full context
    PATCH  /api/v1/incidents/{id}               → acknowledge, resolve, assign
    POST   /api/v1/incidents/{id}/investigate   → trigger agent investigation
    GET    /api/v1/incidents/{id}/investigation → get investigation state/timeline
    GET    /api/v1/incidents/{id}/similar       → similar past incidents
    POST   /api/v1/incidents/{id}/approve-action → approve pending agent action

  Alerts:
    GET    /api/v1/alerts                       → raw alert feed
    GET    /api/v1/alerts/{id}                  → alert detail
    PATCH  /api/v1/alerts/{id}/suppress         → manual suppression

  Topology:
    GET    /api/v1/topology/services            → all services + health
    GET    /api/v1/topology/services/{name}     → service + dependency graph
    GET    /api/v1/topology/impact/{service}    → blast radius calculation

  Runbooks:
    GET    /api/v1/runbooks                     → list runbooks
    POST   /api/v1/runbooks                     → create runbook
    PUT    /api/v1/runbooks/{id}                → update runbook
    GET    /api/v1/runbooks/search?q=           → semantic search

  Integrations:
    GET    /api/v1/integrations                 → list configured integrations
    POST   /api/v1/integrations                 → add integration
    PUT    /api/v1/integrations/{id}            → update
    DELETE /api/v1/integrations/{id}            → remove
    POST   /api/v1/integrations/{id}/test       → send test event

  Analytics:
    GET    /api/v1/analytics/mttr               → MTTR trend by service/team
    GET    /api/v1/analytics/noise-reduction    → alert volume vs incidents
    GET    /api/v1/analytics/agent-performance  → agent RCA accuracy, actions taken
    GET    /api/v1/analytics/llm-cost           → LLM usage and cost breakdown

WebSocket Endpoints:
  WS /ws/incidents        → real-time incident feed (create/update/resolve)
  WS /ws/alerts           → real-time raw alert feed
  WS /ws/investigation/{incident_id} → live agent investigation stream
  WS /ws/notifications    → user-specific notifications (approvals, mentions)

Transport: Redis Pub/Sub → WebSocket broadcast via FastAPI WebSocket manager
```

### 2.7 `knowledge-service` (FastAPI + Celery)
**Purpose**: RAG pipeline for runbooks, past incidents, SOPs

```
Ingestion:
  - Runbooks: Markdown/YAML files → chunked → embedded → stored in pgvector
  - Past incidents: resolved incidents → embedded → stored in pgvector
  - SOPs: PDF/Markdown → parsed → chunked → embedded → stored in pgvector
  - Source sync: Git repo polling, Confluence API, ServiceNow KB API

Retrieval (for agents via MCP):
  1. Query embedding (nomic-embed-text local model)
  2. pgvector ANN search (cosine similarity, top-k=10)
  3. Re-ranking (cross-encoder or BM25 hybrid)
  4. Return top-3 with relevance scores

RAG Prompt Assembly:
  System: "You are an SRE. Use these runbooks as context..."
  Context: [retrieved chunks with source citations]
  Query: [agent's current question]
```

---

## 3. Data Models (PostgreSQL)

```sql
-- Core incident model
CREATE TABLE incidents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title TEXT NOT NULL,
    description TEXT,
    severity VARCHAR(20) NOT NULL,  -- critical/high/medium/low
    status VARCHAR(20) NOT NULL,    -- open/acknowledged/investigating/resolved
    service VARCHAR(255),
    environment VARCHAR(50),
    source_alerts JSONB,            -- array of contributing alert IDs
    rca TEXT,                       -- AI-generated root cause analysis
    rca_confidence FLOAT,           -- 0.0-1.0
    change_correlation JSONB,       -- correlated change events
    similar_incidents JSONB,        -- top-k similar incident references
    assigned_to VARCHAR(255),
    team VARCHAR(255),
    agent_type VARCHAR(20),         -- sre/dev/security/none
    investigation_state JSONB,      -- current agent state
    postmortem TEXT,
    tags JSONB,
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now(),
    resolved_at TIMESTAMPTZ,
    acknowledged_at TIMESTAMPTZ
);

-- Individual alerts (raw)
CREATE TABLE alerts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    incident_id UUID REFERENCES incidents(id),
    source VARCHAR(50) NOT NULL,
    source_id VARCHAR(255),
    title TEXT NOT NULL,
    description TEXT,
    severity VARCHAR(20),
    status VARCHAR(20),
    service VARCHAR(255),
    environment VARCHAR(50),
    tags JSONB,
    raw_payload JSONB,
    deduplicated_count INT DEFAULT 1,
    suppressed BOOLEAN DEFAULT FALSE,
    suppression_reason VARCHAR(50),
    created_at TIMESTAMPTZ DEFAULT now(),
    resolved_at TIMESTAMPTZ
);

-- Agent investigation timeline
CREATE TABLE agent_actions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    incident_id UUID REFERENCES incidents(id),
    agent_type VARCHAR(20),
    action_type VARCHAR(50),        -- tool_call/hypothesis/rca/action_proposed/action_executed
    tool_name VARCHAR(100),
    tool_params JSONB,
    tool_result JSONB,
    llm_prompt TEXT,
    llm_response TEXT,
    llm_model VARCHAR(100),
    llm_cost_usd FLOAT,
    risk_score FLOAT,
    approval_required BOOLEAN DEFAULT FALSE,
    approved_by VARCHAR(255),
    approved_at TIMESTAMPTZ,
    auto_approved BOOLEAN DEFAULT FALSE,
    execution_status VARCHAR(20),   -- pending/approved/rejected/executed/failed
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Service topology (supplementary to Apache AGE graph)
CREATE TABLE services (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) UNIQUE NOT NULL,
    display_name VARCHAR(255),
    team VARCHAR(255),
    owner_email VARCHAR(255),
    sla_tier VARCHAR(20),           -- tier1/tier2/tier3
    runbook_url TEXT,
    tags JSONB,
    metadata JSONB,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Change events (from CI/CD, GitOps, feature flags)
CREATE TABLE change_events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    type VARCHAR(50),               -- deployment/config/feature_flag/schema
    service VARCHAR(255),
    environment VARCHAR(50),
    description TEXT,
    author VARCHAR(255),
    source VARCHAR(50),             -- github/gitlab/argocd/launchdarkly
    source_id VARCHAR(255),
    metadata JSONB,
    timestamp TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Runbooks
CREATE TABLE runbooks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title TEXT NOT NULL,
    service VARCHAR(255),
    error_patterns TEXT[],
    content TEXT NOT NULL,
    content_type VARCHAR(20),       -- markdown/yaml/script
    embedding VECTOR(768),          -- pgvector for similarity search
    source VARCHAR(50),             -- manual/git/confluence/servicenow
    source_url TEXT,
    execution_count INT DEFAULT 0,
    success_rate FLOAT,
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);

-- Historical incidents for RAG
CREATE TABLE incident_embeddings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    incident_id UUID REFERENCES incidents(id),
    embedding VECTOR(768),
    summary TEXT,                   -- condensed version for display
    created_at TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX ON incident_embeddings USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);
```

---

## 4. Integration Connector Architecture

Each external tool integration follows a **standard Connector interface**:

```python
# Base connector (all integrations implement this)
class BaseConnector(ABC):
    @abstractmethod
    async def fetch_metrics(self, service: str, metric: str,
                           start: datetime, end: datetime) -> MetricSeries: ...
    @abstractmethod
    async def fetch_logs(self, service: str, query: str,
                        start: datetime, end: datetime) -> list[LogEntry]: ...
    @abstractmethod
    async def fetch_traces(self, service: str,
                          trace_id: str = None) -> list[Trace]: ...
    @abstractmethod
    async def test_connection(self) -> ConnectionStatus: ...

# Integration registry
CONNECTORS = {
    "datadog":    DatadogConnector,
    "splunk":     SplunkConnector,
    "newrelic":   NewRelicConnector,
    "prometheus": PrometheusConnector,
    "grafana":    GrafanaConnector,
    "dynatrace":  DynatraceConnector,
    "elastic":    ElasticConnector,
}

# ITSM connectors
ITSM_CONNECTORS = {
    "servicenow": ServiceNowConnector,
    "jira":       JiraConnector,
    "linear":     LinearConnector,
    "pagerduty":  PagerDutyConnector,  # for write-back (ack, resolve)
}

# ChatOps connectors
CHAT_CONNECTORS = {
    "slack":  SlackConnector,
    "teams":  TeamsConnector,
}
```

---

## 5. Deployment Architecture (Kubernetes / Docker Compose)

### Docker Compose (Single Node, Development / Small Deployments)

```yaml
services:
  # Core platform services
  ingestion-service:       image: aiops/ingestion:latest
  correlation-service:     image: aiops/correlation:latest
  mcp-server:              image: aiops/mcp-server:latest
  agent-orchestrator:      image: aiops/agent-orchestrator:latest
  llm-router:              image: aiops/llm-router:latest
  api-gateway:             image: aiops/api-gateway:latest
  knowledge-service:       image: aiops/knowledge-service:latest
  frontend:                image: aiops/frontend:latest

  # Data infrastructure
  postgres:                image: timescale/timescaledb-ha:pg16
  redis:                   image: redis:7-alpine
  kafka:                   image: confluentinc/cp-kafka:7.6
  minio:                   image: minio/minio:latest
  ollama:                  image: ollama/ollama:latest  # local LLMs

  # Observability (optional, for the platform itself)
  prometheus:              image: prom/prometheus:latest
  grafana:                 image: grafana/grafana:latest
```

### Kubernetes (Production)

```yaml
Namespaces:
  aiops-core       # all platform microservices
  aiops-data       # PostgreSQL, Redis, Kafka, MinIO
  aiops-llm        # Ollama local LLM server (GPU node)
  aiops-ingress    # NGINX ingress controller

Resource Sizing (minimum production):
  ingestion-service:    2 replicas, 0.5 CPU, 512Mi RAM
  correlation-service:  3 replicas, 2 CPU, 2Gi RAM (ML workload)
  mcp-server:           2 replicas, 0.5 CPU, 512Mi RAM
  agent-orchestrator:   2 replicas, 1 CPU, 1Gi RAM
  llm-router:           2 replicas, 0.5 CPU, 512Mi RAM
  api-gateway:          3 replicas, 0.5 CPU, 512Mi RAM
  ollama (GPU):         1 pod, 4 CPU, 32Gi RAM, 1x GPU (A100 or L40S)
  postgres:             StatefulSet, 4 CPU, 16Gi RAM, 500Gi SSD PVC
  redis:                StatefulSet, 1 CPU, 4Gi RAM
  kafka:                StatefulSet (3 brokers), 2 CPU, 4Gi RAM each

HPA (Horizontal Pod Autoscaler):
  ingestion-service:   scale 2→10 on CPU > 70%
  correlation-service: scale 3→15 on queue depth > 1000
  api-gateway:         scale 3→20 on RPS > 500 per pod
```

---

## 6. Security Architecture

```
Authentication:
  - JWT (HS256) for UI sessions
  - API keys (SHA-256 hashed in DB) for integrations
  - Optional: OIDC/SAML SSO (Keycloak or Dex)

Authorization (RBAC):
  admin:       full access including integration config, user management
  analyst:     read-all, trigger investigations, view LLM prompts/responses
  responder:   acknowledge/resolve incidents, approve agent actions
  viewer:      read-only on incidents and dashboards
  integration: inbound-only, write to ingestion API

Secrets Management:
  - Kubernetes Secrets (encrypted at rest via etcd encryption)
  - Optional: HashiCorp Vault sidecar injection
  - Never store LLM API keys in database — environment variable injection only

Network:
  - Internal service-to-service: Kubernetes network policies (deny-all default)
  - Ingress: TLS termination at NGINX ingress (Let's Encrypt or internal CA)
  - Outbound: egress policy per namespace (only allow known external endpoints)

Air-gap Mode:
  - Ollama local models replace cloud LLMs (degrade gracefully)
  - MinIO replaces S3
  - All connector calls via internal network only (no internet required for core ops)
  - Model weights pre-downloaded and baked into Ollama container image
```

---

## 7. Key Libraries and Versions

```
Backend (Python 3.12):
  fastapi==0.115.x          API framework
  uvicorn[standard]         ASGI server
  celery[redis]==5.4.x      Async task queue
  langgraph==0.2.x          Agent state machine orchestration
  langchain-core==0.3.x     LLM abstractions
  langchain-anthropic        Claude integration
  langchain-openai           OpenAI integration
  langchain-ollama           Ollama integration
  litellm==1.50.x           Multi-provider LLM router
  sentence-transformers      Local embedding model
  sqlalchemy[asyncio]==2.0   ORM
  asyncpg                   PostgreSQL async driver
  redis[hiredis]==5.x       Redis client
  aiokafka                  Kafka async client
  pgvector                  pgvector Python client
  apache-age-python          Apache AGE graph client
  mcp==1.0.x                MCP Python SDK (server + client)
  httpx                     Async HTTP client for connectors
  pydantic==2.x             Data validation
  alembic                   DB migrations
  prometheus-fastapi         Metrics exposure

Frontend (Next.js 15 / React 19):
  next==15.x
  react==19.x
  typescript==5.x
  tailwindcss==3.x
  shadcn/ui                 Component library
  @xyflow/react             Topology graph visualization (React Flow)
  recharts or tremor         Charts and metrics visualization
  socket.io-client          WebSocket real-time updates
  zustand                   Client state management
  react-query (TanStack)    Server state + data fetching
  @monaco-editor/react      Runbook code editor
  react-markdown            Markdown rendering (postmortems, RCA)
```
