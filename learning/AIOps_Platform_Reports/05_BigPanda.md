# BigPanda — Agentic IT Operations Platform Report

**Vendor:** BigPanda  
**Category:** AIOps + Agentic IT Operations  
**AI Brand:** Open Box Machine Learning (OBML) + Biggy AI + IT Knowledge Graph  
**Agent Maturity:** ADR Agent + Incident Assistant — GA May 2025

---

## Overview

BigPanda is a purpose-built AIOps and (as of 2025) **"Agentic IT Operations"** platform designed for enterprise ITOps and ITSM teams. Its evolution:

- **Phase 1**: Alert correlation and noise reduction via Open Box Machine Learning (OBML)
- **Phase 2 (2023–2024)**: Generative AI — natural language incident summaries, root cause narration, AI-assisted ticket creation
- **Phase 3 (2025)**: Categorical shift — **Agentic IT Operations Platform** — IT Knowledge Graph + two discrete AI agents (ADR + Incident Assistant)

**November 2025**: Acquired **Velocity** (AI-powered SRE company) to accelerate L1 automation and reasoning-based incident response.

**Typical customer outcomes**: 85–99% alert noise reduction, 50%+ reduction in incident tickets, 30–50% MTTR improvement alongside ServiceNow.

BigPanda was recognized in **10 Gartner Hype Cycles** in 2025.

---

## AI Agent Architecture

### The IT Knowledge Graph

The foundational architectural element introduced in 2025 — a real-time intelligence engine built to enable an AI-first ITOps data strategy. Continuously updated, interconnected knowledge layer ingesting:

- Machine telemetry from observability + monitoring tools
- Change data from CI/CD pipelines, change management systems
- CMDB and topology data (real-time topology mesh)
- ITSM records and service desk tickets
- Historical incident records
- **Unstructured knowledge**: Slack/Teams chat transcripts from incident bridges, runbooks, bridge call transcripts, informal team documentation
- External observability signals

**Key differentiator**: Treatment of unstructured, informal organizational knowledge — Slack threads, call recordings — things no CMDB or monitoring tool captures. AI agents parse these informal sources and normalize them into actionable context.

### AI Detection and Response (ADR) Agent — GA May 2025

BigPanda's autonomous L1 operator agent:

1. Continuously monitors the IT Knowledge Graph for correlated incident signals
2. Aggregates context from: ongoing incidents, service desk tickets, external observability feeds, change correlation data, historical patterns
3. Generates AI-produced incident summary with suggested triage actions
4. Routes incidents with full context to L2/L3 teams OR triggers automated remediation
5. Learns from each interaction, improving routing accuracy over time

**Purpose**: Fully replace L1 monitoring functions — high-volume, repetitive incidents handled autonomously; edge cases escalated with complete context pre-attached.

### AI Incident Assistant

"Real-time decision and automation partner" for L2/L3 teams during active incident investigation:
- Natural language interaction: "What changed in the last 2 hours?", "What happened last time this alert fired?"
- Answers synthesized from IT Knowledge Graph
- Auto-spins up Slack/Teams collaboration channels
- Loops in relevant SMEs based on incident context
- Automates investigation workflows via no-code drag-and-drop interface
- Learns from every resolved incident, accumulating institutional knowledge

**Biggy AI** (announced November 2024) is the conversational front-end — a context-aware chatbot within the incident response UI.

---

## Key Features

### 1. Open Box Machine Learning (OBML)

BigPanda's proprietary ML philosophy and alert correlation engine. "Open Box" = transparency and controllability vs. black-box alternatives.

**Technical implementation:**
- Unsupervised learning + cluster analysis + domain heuristics + topic modeling
- **Correlation logic exposed in plain English** — users can examine patterns, edit them, preview against historical data, then deploy
- Human-in-the-loop refinement cycle vs. opaque automated system
- **Under 100ms per correlation decision** — real-time incident grouping as alerts stream in
- Users can visualize which ML logic drove a given grouping decision

### 2. Alert Correlation Engine

**Configurable pattern-based logic enriched by ML:**
- Four predefined default correlation patterns:
  - Host with 60-minute window
  - Application+Check with 30-minute window
  - Application with 29-minute window
  - Service with 25-minute window
- Users define additional custom patterns

**Dynamic re-evaluation throughout incident lifecycle:**
- Not just at initial ingestion — as new alerts arrive, the engine re-evaluates whether they belong to existing incidents or warrant new ones
- Pattern matches regenerated in real time; incident titles updated dynamically
- Technical limits: 300 alerts max per incident, 2,000 tags per alert

### 3. Alert Intelligence Pipeline (6 Stages)

```
Filtering → Normalization → Deduplication → Aggregation → Enrichment → Correlation
```

- **Filtering**: Remove false positives and benign events
- **Normalization**: Standardize diverse monitoring formats into key-value pair tags
- **Deduplication**: Eliminate cross-platform and recurring alert duplicates
- **Aggregation**: Combine related alerts into coherent incident data
- **Enrichment**: Inject CMDB data, topology, service ownership (from Open Integration Hub)
- **Correlation**: ML-driven grouping into actionable incidents

### 4. Root Cause Analysis (RCA) and Root Cause Changes (RCC)

**Topology-informed correlation:**
- Real-time Topology Mesh ingests from cloud/virtualization mgmt systems, service discovery, APMs, CMDBs
- Continuously updated full-stack topology model
- Maps alerts against topology to identify upstream root nodes

**Root Cause Changes (RCC):**
- Cross-references live alerts against change data
- **29 unique vector dimensions** to identify high-confidence alert-to-change matches
- Pre-integrated with: ServiceNow, JIRA, Jenkins, AWS CloudTrail
- RCC data available by default in Automated Incident Analysis for new customers post-April 2024

### 5. Automated Incident Analysis (AIA) — Generative AI

Launched 2023, expanded 2024; uses LLMs to generate:
- Plain-language incident titles (replacing raw alert text)
- Detailed natural language descriptions
- Potential root cause analyses from enriched incident data
- Suggested remediation actions linked to runbooks + knowledge base articles
- Incident impact estimation

**Beta results**: 95% accuracy in automated analysis; ~7 minutes reduction in ticket resolution time per ticket.

### 6. Change Risk Management (May 2025)

AI-driven risk scoring for proposed changes **before** they are approved:
- Evaluates change against topology + historical change outcomes
- Produces risk score + surfaced risks for change advisory board (CAB) decisions

### 7. Integration Ecosystem

**Open Integration Hub (OIM)**: 200+ integrations across:
- Monitoring: Nagios, SolarWinds, AppDynamics, Datadog, Dynatrace, New Relic
- ITSM: ServiceNow, JIRA
- Change management: Jenkins, CloudTrail, Puppet
- Collaboration: Slack, Teams

**Bidirectional ServiceNow integration**: Synchronizes incidents, reports, changes, maintenance plans, CMDB data — incidents in ServiceNow automatically enriched with topology, RCA, and change correlation.

**CMDB writeback**: Identifies configuration items in alerts not yet cataloged in CMDB → writes them back, improving CMDB accuracy over time.

---

## Strategies Used

### 1. Transparency-as-Trust
OBML's "open box" philosophy targets ITOps teams burned by black-box AIOps tools. Exposing correlation logic builds operator confidence and enables iterative refinement — critical where a wrong correlation can mask actual root cause.

### 2. Data Unification Before Intelligence
Architecture prioritizes getting high-quality, enriched data into the unified graph before applying intelligence. IT Knowledge Graph's ingestion of informal knowledge (chat, calls) bets that operational institutional knowledge is the missing data layer in most AIOps deployments.

### 3. Agentic Replacement of L1 Outsourcing
2025 positioning directly targets enterprises that offshore/outsource Level 1 operations. ADR agent can replace or dramatically reduce L1 headcount — attacking a cost center highly visible to CFOs.

### 4. Compounding Intelligence Flywheel
IT Knowledge Graph compounds intelligence over time — the more incidents processed, the better routing, correlation, and prediction become. Creates switching costs and moat as customers accumulate incident history in the graph.

---

## How It Works (Technical Flow)

```
Monitoring tools push raw events → REST API / OIM integrations
        ↓
OIM normalization: JSON payloads → key-value pair tags
Enrichment mappings pull: CMDB + topology + change feed context
        ↓
OBML Correlation Engine (under 100ms):
  Evaluates each alert against active correlation patterns
  Checks tag matches and time windows
  Matches → clustered into incidents
  Dynamic re-evaluation as incident evolves
        ↓
RCC Engine (parallel):
  Cross-references alert tags vs. recent change data (29 vector dimensions)
  High-confidence matches surfaced as probable root cause candidates
  Topology data (Real-time Topology Mesh) adds infrastructure relationship context
        ↓
LLM Synthesis (AIA):
  Ingests structured incident data
  Produces NL summaries, root cause hypotheses, remediation recommendations
        ↓
ADR Agent (continuous monitoring of Knowledge Graph):
  New incident created → agent kicks off investigation workflow
  Queries other data sources, synthesizes context, assesses priority
  → triggers automated remediation OR routes to team with pre-populated summary
        ↓
Feedback loop:
  Resolution actions + engineer annotations + outcomes → Knowledge Graph
  → improves future correlation + agent recommendations
```

---

## Recent Developments (Chronology)

| Date | Development |
|---|---|
| 2023 | Generative AI features launched; Automated Incident Analysis beta |
| Apr 2024 | RCC data integrated by default into AIA for all new customers |
| Apr 2024 | Formal GenAI feature launch (TechCrunch coverage); LLM summaries, suggested remediation |
| Nov 2024 | Biggy AI assistant launched (conversational incident investigation); enhanced Slack/Teams integration |
| May 2025 | Major relaunch as "Agentic IT Operations Platform"; IT Knowledge Graph as central architecture |
| May 2025 | GA: AI Detection and Response (ADR) agent + AI Incident Assistant |
| May 2025 | Change Risk Management feature launched (AI risk scoring for proposed changes) |
| May 2025 | Service Desk Observability — connects NOC telemetry with end-user service desk reports |
| Sep 2025 | Recognized in 10 Gartner Hype Cycles in 2025 |
| Nov 2025 | Acquired Velocity (AI-powered SRE company) for L1 automation + reasoning-based response |
| Apr 2026 | Expanded ServiceNow partnership — advanced event intelligence + incident automation integration |

---

## Key Differentiators

- **OBML "Open Box"** — only major AIOps platform making ML correlation logic fully transparent and user-editable
- **IT Knowledge Graph** — unique ingestion of unstructured informal knowledge (Slack, call transcripts)
- **29-vector RCC** — change-to-alert correlation with unusual analytical depth
- **ADR Agent** — purpose-built L1 replacement agent targeting outsourcing cost centers
- **Real-time correlation** — under 100ms per decision, dynamic re-evaluation throughout incident lifecycle
- **Compounding flywheel** — every incident makes the graph smarter, creating durable switching costs
