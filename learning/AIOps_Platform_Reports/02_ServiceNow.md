# ServiceNow AIOps (Now Intelligence / Now Assist) — Platform Report

**Vendor:** ServiceNow  
**Category:** ITSM + ITOM unified workflow platform  
**AI Brand:** Now Assist / AI Agents  
**Agent Maturity:** AI Agent Studio + Orchestrator + AI Agents for AIOps — GA (Yokohama 2025)

---

## Overview

ServiceNow's AIOps capabilities live within the **Now Platform** under the **ITOM (IT Operations Management)** umbrella, combining Event Management, Metric Intelligence, and Health Log Analytics. On top sits **Now Assist** (generative AI) and a full **AI Agents** framework introduced in the Xanadu release (Sept 2024) and matured in Yokohama (early 2025).

ServiceNow's four-phase AI evolution:
1. Scripted Workflows (2012–2017)
2. Predictive Workflows (2018–2022)
3. Generative AI (2023–2024)
4. **Agentic Workflows (2025–present)**

**Structural advantage**: ServiceNow owns the ITSM ticket system, CMDB, workflow engine, and monitoring aggregation layer simultaneously. AI agents natively access asset topology, change history, SLA commitments, and business service mappings — all in one data platform.

---

## AI Agent Architecture

### Platform Foundation: Unified Data Graph

Two foundational data assets:

1. **CMDB** — Graph of all IT assets, services, dependencies, and relationships. AI understands not just "server is down" but "this server is a dependency of 14 business services serving 3,200 customers."
2. **Service Operations Workspace** — Consolidated UI merging ITOM and ITSM; single pane over alerts, incidents, topology, and remediation.

### AIOps Signal Processing Pipeline

**1. Event Management (Alert Intelligence)**
- ML deduplication, correlation, grouping
- **Express List** interface for alert correlation with real-time ML-based auto-grouping
- Feedback-based supervised learning loop (operators train the model)
- **Alert Automation** (GA August 2024) — no-code UI for configuring automated alert processing

**2. Metric Intelligence (MI)**
- Dynamic adaptive thresholds (seasonality-aware, reducing false positives from static thresholds)
- Multivariate analysis across multiple metrics simultaneously
- ML anomaly detection against learned baseline patterns
- Seasonality and trend accounting for daily/weekly/monthly cycles

**3. Health Log Analytics (HLA)**
- Real-time log ingestion and anomaly detection
- **Glide Sys Log Retriever** (August 2024) — streams logs directly from ServiceNow internal syslog without MID Server
- Guided wizard for log source integration setup (Yokohama 2025)

### Now Assist for ITOM: Generative AI Layer

Delivered via `sn_itom_gen_ai` plugin; separately licensed on ITOM Professional or ITOM AIOps Enterprise:

| Feature | Description |
|---|---|
| Alert Assist | Plain-language summaries of complex alert groups with probable cause, business impact, suggested next steps |
| Historical Incident Linking | Auto-identifies similar historical incidents and surfaces their resolution steps |
| Suggested Remediation | AI-generated recommended actions based on current alert context + historical resolution patterns |
| Now Assist ITOM Summary (Link View) | Topology link view with AI-generated summary overlay in Express List |

### AI Agents Framework

**AI Agent Studio**
Low-code / no-code agent builder defining:
- **Goals** — what the agent is trying to achieve
- **Skills** — generative AI capabilities (summarization, classification, extraction)
- **Tools** — concrete actions (run scripts, trigger Flow Designer flows, call APIs, update records, create tickets)
- **Guardrails** — boundaries on what agent can do without human approval

**AI Agent Orchestrator**
Multi-agent workflow coordination layer:
- Decomposes complex objectives into sub-tasks
- Assigns sub-tasks to appropriate specialized agents
- Manages handoffs and information passing between agents
- Resolves conflicts/dependencies between concurrent agent actions
- Consolidates progress and outcomes

**AI Control Tower** (Knowledge 2025)
Centralized governance command center:
- Visibility into which agents are running, what they're doing, outcomes
- Performance monitoring and ROI tracking
- Governance controls: audit trails, approval workflows, rollback
- ITSM Success Dashboard for predefined AI agent success metrics

**AI Agent Fabric**
Interoperability layer implementing two open protocols:
- **MCP (Model Context Protocol)** — ServiceNow as MCP client OR MCP server
- **A2A (Agent2Agent) Protocol** — cross-vendor agent interoperability (Zurich Patch 4 / Yokohama Patch 11, Jan 2025); partners: Adobe, Box, Cisco, Google Cloud, IBM, Microsoft, UKG, Zoom

### LLM Infrastructure: Multi-Model Strategy

**Proprietary: Apriel Nemotron 15B**
- Co-developed with NVIDIA; open-source, enterprise-grade LLM
- 15B parameters — compact for low latency, low inference cost
- Post-trained on enterprise workflow data
- Specializes in: evaluating CMDB entity relationships, applying business/IT governance logic, weighing competing goals
- Available to customers Q2 2025; can run on NVIDIA infrastructure in enterprise data centers

**Third-Party via GenAI Controller**
- OpenAI, Azure OpenAI, Google Cloud (Vertex AI, Gemini), IBM WatsonX, Aleph Alpha
- **Bring-Your-Own GenAI Model** — customers register and use their own proprietary LLMs

---

## Key Features

| Feature | Description |
|---|---|
| Event Management / Alert Intelligence | ML alert correlation, deduplication, grouping; feedback-driven learning loop |
| Alert Automation | No-code automated alert enrichment, grouping, response actions (GA August 2024) |
| Metric Intelligence | Dynamic adaptive thresholds, multivariate anomaly detection, seasonality-aware time-series analysis |
| Health Log Analytics | Real-time log anomaly detection; Glide Sys Log Retriever (no MID required) |
| Now Assist for ITOM | GenAI alert summaries, historical incident linking, remediation suggestions |
| AI Agents for AIOps | Autonomous alert triage, impact analysis, root cause investigation, remediation coordination |
| AI Agent Studio | Low-code agent builder with goals, skills, tools, guardrails |
| AI Agent Orchestrator | Multi-agent coordination for cross-domain workflows |
| AI Control Tower | Centralized governance, performance monitoring, ROI tracking |
| AI Agent Fabric | MCP + A2A protocol interoperability layer |
| Apriel Nemotron 15B | Proprietary LLM (with NVIDIA); compact, low-latency for agentic tasks |
| GenAI Controller | Multi-provider LLM integration (OpenAI, Azure, Google, IBM, Aleph Alpha) |
| Bring-Your-Own GenAI Model | Customer-defined LLM attachment |
| Federated Teams (Yokohama) | Distributed team-based AIOps; teams manage own integrations independently |
| CMDB-Driven Impact Analysis | Service topology-aware blast radius assessment |
| Flow Designer Remediation | Automated remediation via Flow Designer + IntegrationHub |
| Service Operations Workspace | Unified ITOM + ITSM operator UI |

---

## Strategies Used

### 1. Platform Ownership as AI Advantage
Owning the ticket, topology, workflow, AND monitoring aggregation simultaneously means AI agents don't need external API calls to understand service ownership, SLAs at risk, or recent changes. Structural integration difficult for point-solution competitors to replicate.

### 2. Proprietary LLM for Cost/Latency at Scale
Apriel Nemotron 15B reduces inference costs in high-volume agentic scenarios. At enterprise scale, running billions of tokens/month through GPT-4 is prohibitively expensive. A 15B parameter model running on NVIDIA hardware makes always-on autonomous agents economically viable.

### 3. Open Interoperability via AI Agent Fabric
Adopting MCP and A2A as open standards (not proprietary APIs) positions ServiceNow as "connective tissue" of the enterprise AI ecosystem. Third-party agents (Microsoft Copilot, Google Cloud, IBM watsonx) can interoperate with ServiceNow, increasing platform stickiness.

### 4. Governance-First with AI Control Tower
AI Control Tower addresses enterprise concerns about agent governance, audit trails, and accountability with centralized monitoring, approval, and rollback — accelerating procurement in regulated industries.

### 5. Bring-Your-Own Model Flexibility
Supporting customer-owned LLMs removes a major blocker for enterprises with existing AI investments, data sovereignty requirements, or model governance mandates. Positions ServiceNow as model-agnostic infrastructure.

---

## How It Works (Technical Flow)

```
Monitoring Tool → REST API / MID Server Connector → Event Management
        ↓
Alert Intelligence ML (deduplication + correlation)
Express List updates in real-time
        ↓
Metric Intelligence: evaluates metric baselines simultaneously
        ↓
Health Log Analytics: checks log streams for concurrent anomalies
        ↓
Now Assist for ITOM: generates plain-language alert group summary
  → pulls similar historical incidents
  → suggests remediation steps
  → surfaced in Express List Link View topology overlay
        ↓
AI Agents for AIOps (Yokohama+):
  Triage Agent → technical impact assessment via CMDB topology
  RCA Agent → queries observability systems + internal logs
  Impact Agent → calculates business/customer impact
        ↓
AI Agent Orchestrator coordinates across agents
  → synthesizes unified incident narrative + remediation plan
        ↓
Actions within guardrails → Flow Designer / IntegrationHub (automated)
Actions outside guardrails → human approval gate
        ↓
ServiceNow incident ticket auto-created/updated
        ↓
Resolution → AI Control Tower audit trail → ML model feedback loop
```

---

## Recent Developments (Chronology)

| Date | Development |
|---|---|
| Jun 2024 | ITOM AIOps June Innovations — Alert Intelligence ML enhancements, new monitoring connectors |
| Aug 2024 | Alert Automation GA (no-code); Glide Sys Log Retriever; Dynatrace Metrics OOTB Connector |
| Sep 2024 (Xanadu) | AI Agents introduced; RaptorDB Pro backend; Bring-Your-Own GenAI Model |
| Nov 2024 | First ServiceNow AI Agents (CSM + ITSM) go GA |
| Early 2025 (Yokohama) | AI Agent Studio GA; AI Agent Orchestrator GA; AI Agents for AIOps; Federated Teams |
| Jan 2025 | A2A protocol support ships (cross-vendor agent-to-agent interoperability) |
| Q2 2025 | Apriel Nemotron 15B available to customers |
| Knowledge 2025 | AI Control Tower announced; AI Agent Fabric formally named; Microsoft integration announced |

---

## Key Differentiators vs. PagerDuty

| Dimension | ServiceNow | PagerDuty |
|---|---|---|
| Core Strength | Unified ITSM/ITOM with native CMDB | On-call management + AIOps signal processing |
| AI Model | Apriel Nemotron 15B + multi-provider GenAI Controller | AWS Bedrock (multi-model) |
| Structural Advantage | CMDB topology + native ITSM/ITOM vertical integration | Operational data flywheel + 700+ integrations |
| Governance | AI Control Tower command center | Human-in-loop approval gates |
| Interoperability | AI Agent Fabric (MCP + A2A) | MCP Server + cloud provider collaborations |
