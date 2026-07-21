# New Relic AI (NRAI) — Platform Report

**Vendor:** New Relic  
**Category:** Unified observability platform — "single platform" strategy  
**AI Brand:** New Relic AI (NRAI) / SRE Agent / Compound AI  
**Agent Maturity:** SRE Agent + Compound AI System — GA February 2026

---

## Overview

New Relic AI (NRAI) is New Relic's comprehensive strategy to embed intelligence across every layer of its observability platform. Formerly branded in part as "Grok" (natural language AI assistant), NRAI is now officially described as a **"compound AI system"** — a deliberate architectural choice combining causal AI, predictive AI, deterministic AI, probabilistic AI, and agentic AI into a single intelligence layer running atop New Relic's telemetry data platform.

NRAI reached **General Availability on June 4, 2025**, available to all New Relic accounts under **Advanced Compute pricing** (usage-based billing, not seat licensing). This pricing model is central to New Relic's platform consolidation strategy — replacing fragmented "tool sprawl" common in enterprise environments.

**Key research findings:**
- 52% of organizations plan to consolidate onto unified observability platforms within 2 years
- Use of AI monitoring capabilities grew from 42% (2024) to 54% (2025) of organizations
- Users of AI-strengthened observability experienced **25% faster incident resolution** (2026 AI Impact Report)

---

## AI Agent Architecture

NRAI operates as a "compound AI" system — not a single LLM or single ML technique. Orchestrates multiple AI subsystems depending on task type:

### 1. Causal AI Layer

Used for root cause analysis:
- Traverses New Relic's entity topology graphs (internal knowledge graph of all monitored services, infrastructure, relationships)
- Scores topology nodes using probabilistic causal models
- Surfaces the most likely origin of an issue in seconds
- Named "**Intelligent Root Cause Analysis (iRCA)**" in the February 2026 product release

### 2. Predictive AI Layer (Holt-Winters)

**NRQL Predictions** — GA July 22, 2025:
- Uses **Holt-Winters exponential smoothing algorithm** for metric trend forecasting
- Supports both seasonal AND non-seasonal time series modeling
- **Seasonal pattern auto-detection**: hourly, daily, weekly seasonality
  - Requires at least 3x the seasonal window of historical data (e.g., 3 weeks for weekly seasonality)
  - System auto-selects seasonal length — no manual override
- Integrated directly into **NRQL as a `predict` clause** — forecasting as a first-class query operation

### 3. Agentic AI Layer (SRE Agent)

"Always-on" incident management teammate. Three analytical pillars:
- **Context Gathering** — maps architecture, identifies entities, surfaces recent change events
- **Telemetry Investigation** — analyzes metrics, logs, traces, alert history, security vulnerabilities
- **Root Cause Analysis** — correlates performance issues with transaction patterns, infrastructure bottlenecks, end-user impact

Capabilities:
- Translates natural language into NRQL queries internally
- Bidirectional integration with Slack and Zoom — captures triage context during incidents
- Automatically generates post-incident reports with unified event timelines
- Integrates with: ServiceNow, Atlassian (Jira/Confluence), PagerDuty

### 4. Probabilistic / Deterministic Layers

Underpin alert noise reduction:
- Groups alerts by time proximity, shared entity attributes (service name, environment, deployment markers), and relationship data
- Reduces redundant alert volume by **up to 80%**
- Dynamic baselines automatically set from historical signal patterns (not manually configured static thresholds)

### 5. RAG (Retrieval-Augmented Generation) Layer

**Response Intelligence** feature using RAG through a "Context Connector":
- Customers connect their own documentation sources (Atlassian Confluence runbooks, internal wikis, third-party documentation)
- When incident occurs: system retrieves relevant runbook content + matches with current symptoms
- AI-powered remediation recommendations grounded in the organization's own institutional knowledge
- Not generic best practices — grounded in the customer's actual runbooks

### 6. MCP Server Layer (Ecosystem Integration)

**New Relic AI Model Context Protocol (MCP) Server** — public preview November 4, 2025:
- Implements open MCP standard
- Creates standardized bi-directional channel between external LLMs and New Relic's data platform
- Allows: GitHub Copilot, ChatGPT, Claude, Cursor, and other AI assistants to query New Relic metrics, traces, logs without custom integrations
- Operates with: fine-grained permissions, RBAC, full audit logging on every agent action

---

## Key Features

### NRQL AI Query Assistant
- Users query observability data through natural language
- System translates conversational queries → precise NRQL
- Democratizes telemetry access: product managers, QA teams, business executives
- Example: "Show all critical errors across applications in the last 24 hours" → NRQL

### NRQL Predictions and Predictive Alerting — GA July 22, 2025
- **Predictive alerting**: fires alerts when predicted future metric values are expected to breach a static threshold — **before the breach occurs**
- Distinct from anomaly detection (which reacts to current deviations) — genuine proactive AIOps
- Supports seasonal patterns + non-seasonal linear forecasts

### Anomaly Detection
- Real-time monitoring against golden signals (throughput, response time, error rate)
- Applies learned hourly, daily, weekly baseline patterns per signal per condition
- **Auto-recovery**: when metric returns to normal → automatic recovery message sent (closes loop without human intervention)
- "Configure Seasonality" feature for anomaly alerts (April 2025)

### Applied Intelligence / Alert Correlation
- AIOps noise reduction engine
- Correlates incidents sharing: time windows, entity metadata (service name, environment, deployment markers), topological relationships
- Reduces redundant/distracting alerts by **up to 80%**
- Groups into unified "issues" rather than flooding on-call engineers

### Change Tracking and AI Correlation
- Captures: deployments, configuration changes, other system modifications
- AI automatically correlates: throughput changes, error rate spikes, latency increases with specific change events
- Net impact calculations: compares equal time periods before/after change
- Surfaces regression data across errors inbox, log monitoring, AIOps issues, anomaly feeds
- SRE Agent incorporates "Change Intelligence" — specifically looks for performance regressions post-deployment

### Response Intelligence
- Causal analysis + AI-generated remediation recommendations within alert/incident UI
- **Blast radius visualization** — shows downstream systems and users affected by ongoing incident
- Context Connector RAG integration grounds recommendations in actual org runbooks

### Performance Risks Inbox
- Proactive feature surfacing potential issues before outages
- Includes: coding anti-patterns like slow SQL queries, N+1 query patterns, excessive database call counts detected in real time

### Transaction 360
- Introduced at New Relic NOW 2025
- Intelligent correlation across distributed services for end-to-end transaction monitoring
- Reduces MTTR by **up to 5x** through unified troubleshooting views
- Dynamic flow maps highlighting anomalous dependencies between services

### Agentic AI Monitoring (Observability for AI Agents)
- **Agents Service Map** — visualizes inter-agent interactions
- Traces every tool call in multi-agent workflows: which agents called which tools, in what sequence, with latency and error data per step
- New Relic's response to growing enterprise need to observe agentic AI systems

### LLM Observability
- Monitors LLM application performance: token usage, prompt + completion latency, cost per API call
- Supports: OpenAI, AWS Bedrock (ConverseAPI), Anthropic, LangChain, Pinecone, others
- Via OpenLIT and OpenLLMetry integrations

### eAPM (eBPF-based APM)
- No-code instrumentation for Kubernetes workloads using eBPF
- Automatic language-agnostic application discovery without code-level agents

### Security Rx (formerly Vulnerability Management)
- AI-powered runtime vulnerability verification
- Reduces false-positive noise by **97%** by confirming which vulnerabilities are actually reachable at runtime vs. just present in dependencies

### Smart Alerts
- Automated alerting using AI-strengthened anomaly detection + dynamic baselines
- Replaces need for manually configured static thresholds in many scenarios

---

## Strategies Used

### 1. Single Platform Consolidation
Core go-to-market and product strategy: replace multiple monitoring tools (APM, infrastructure, log management, browser, security, AI monitoring) with a single platform. Reinforced by usage-based pricing removing per-seat economics that drive tool sprawl.

### 2. Partnership-Led Agentic AI
Rather than attempting to build agentic autonomy entirely in-house, New Relic pursues explicit partnership strategy for agentic integration:
- MCP Server → any external AI system consumes New Relic data
- Named integrations: GitHub Copilot, ServiceNow, Amazon Q Business, Google Gemini Code Assist, Atlassian
- Extends New Relic intelligence into tools engineers already use

### 3. Observability 3.0 Positioning
New Relic frames itself as leading "Observability 3.0":
- 1.0: Reactive monitoring
- 2.0: Proactive AI-assisted monitoring
- 3.0: Fully agentic, self-driving observability — AI systems investigate and remediate without human initiation

### 4. AI as Observer of AI
Aggressive investment in "AI observability" category:
- NRAI uses AI to monitor traditional software
- New Relic monitors customers' AI systems
- Self-reinforcing narrative: New Relic = essential infrastructure for enterprises adopting AI

---

## How It Works (Technical Flow)

```
Alert fires → Applied Intelligence engine groups with correlated alerts (80% noise reduction)

Response Intelligence triggers:
  RAG query against customer's connected documentation (Context Connector)
  + New Relic's prior incident data
  → causal analysis + remediation suggestions generated

SRE Agent (if configured) receives incident context:
  iRCA probabilistic scoring on entity topology graph
  traverses distributed traces for transaction-level failure patterns
  analyzes log patterns for correlated errors

Change Tracking data overlay:
  checks whether recent deployment/config change/infra event correlates with incident onset

SRE Agent generates remediation proposals:
  (e.g., rollback deployment, resize EC2, roll back Lambda)
  → human approval or autonomous execution within pre-configured guardrails

Via MCP Server:
  same incident context surfaced in GitHub Copilot, ServiceNow, or other connected tools
  → no engineer context switching required

Post-incident report auto-generated + saved:
  enriches future RAG retrievals → system gets smarter over time

For Predictive Alerting:
  NRQL `predict` clause applies Holt-Winters to historical metric data
  → time-series forecast with confidence bounds generated
  → alert fires when forecast value projected to breach threshold (before actual breach)
  → engineering team has lead time to act proactively
```

---

## Named Partner Integrations (Agentic)

| Partner | Integration |
|---|---|
| GitHub Copilot | GA July 2025 — operational context surfaced in developer IDE |
| ServiceNow | GA July 2025 — bidirectional incident lifecycle management |
| Amazon Q Business | Announced — operational querying via Amazon Q |
| Google Gemini Code Assist | Integration for code-level operational insights |
| Atlassian (Jira/Confluence) | Context Connector for runbook retrieval + ticket management |
| Microsoft Azure | Agentic AI integrations announced at Microsoft Ignite 2025 |
| AWS DevOps Agent | PagerDuty announced New Relic highlighted as partner for AWS DevOps Agent |

---

## Recent Developments (Chronology)

| Date | Development |
|---|---|
| Aug 2023 | AI-recommended alerts announced (industry first in AIOps) |
| Jun 4, 2025 | **NRAI General Availability** — included in Advanced Compute pricing |
| Jul 15, 2025 | Agentic Integrations for GitHub Copilot + ServiceNow GA |
| Jul 22, 2025 | **NRQL Predictions + Predictive Alerting GA** (Holt-Winters algorithm) |
| Apr 2025 | Configurable seasonality for anomaly alerts |
| Nov 4, 2025 | **Agentic AI Monitoring** + **New Relic AI MCP Server** public preview (alongside AWS re:Invent) |
| Nov 2025 (Ignite) | Azure agentic AI integrations announced |
| Feb 24, 2026 | **New Relic Agentic Platform** launched — no-code platform for enterprise AI agents deployment |
| Feb 24, 2026 | SRE Agent formally launches with **iRCA** (probabilistic causal model scoring on topology graphs) |
| Feb 24, 2026 | APM agents gain OpenTelemetry capabilities — OTel data managed alongside native New Relic data |
| 2025 | Named Leader in **2025 IDC MarketScape for Asia/Pacific AIOps Software** |

---

## Key Differentiators

- **Compound AI architecture** — not a single model; causal + predictive + probabilistic + agentic + RAG orchestrated per task type
- **NRQL `predict` clause** — Holt-Winters forecasting natively in query language (proactive alerting before breaches)
- **Context Connector RAG** — runbook recommendations grounded in customer's own institutional knowledge
- **Partnership-led agentic strategy** — MCP Server enabling any AI system to consume New Relic data
- **eAPM via eBPF** — language-agnostic Kubernetes instrumentation with zero code changes
- **Security Rx** — runtime vulnerability verification reducing false positives by 97%
- **Usage-based pricing** — removes per-seat economics driving tool sprawl; single consolidated platform incentive
