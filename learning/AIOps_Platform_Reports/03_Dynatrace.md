# Dynatrace Davis AI — AIOps & Agent Platform Report

**Vendor:** Dynatrace (NYSE: DT)  
**Category:** Observability + Application Performance Monitoring  
**AI Brand:** Davis AI / Dynatrace Intelligence  
**Agent Maturity:** Full agentic layer launched at Perform 2026 — January 2026

---

## Overview

Dynatrace markets **Davis** as the industry's first "hypermodal AI" — a single AI engine converging three distinct AI paradigms: **predictive AI**, **causal AI**, and **generative AI** — under one unified platform. At Perform 2026 (January 2026), Dynatrace unveiled **Dynatrace Intelligence**, described as an agentic operations system fusing deterministic AI with agentic AI for autonomous operations at scale.

The platform rests on four interdependent pillars:
1. **Grail** — the data lakehouse
2. **Smartscape** — real-time topology map
3. **OneAgent** — auto-instrumentation layer
4. **Davis AI** — the intelligence engine

Dynatrace's core strategic argument: **determinism first, generative AI second**. Causal AI handles precision and root cause tracing; generative AI handles accessibility, explanation, and workflow authoring.

---

## AI Agent Architecture

### The Hypermodal AI Foundation

Davis AI operates through three model types in sequence and in concert:

**1. Predictive AI**
- Statistical ML + time series modeling
- Forecasts future system behavior: load patterns, seasonal trends
- Triggers preemptive scaling before resource exhaustion
- "Looking forward" layer

**2. Causal AI**
- Dynatrace's flagship differentiator
- Traces dependency chains through Smartscape topology
- Deterministic fault-tree analysis (methodology used by NASA, FAA)
- Does not correlate statistically — traces actual causation through real dependency graphs
- Identifies the precise entity responsible for a fault

**3. Generative AI (Davis CoPilot / Dynatrace Assist)**
- Introduced 2023, GA 2024; evolving to "Dynatrace Assist" in 2026
- Grounded by predictive and causal context (reduces hallucination risk)
- Natural language interaction: query data, generate DQL, create dashboards, author workflows

### The Agentic Layer (Perform 2026)

**Dynatrace Intelligence** — formal agentic AI architecture announced January 2026:

- **Operator Agent** — planning and orchestration across the incident lifecycle
- **Domain-specific specialized agents** — targeting SRE, development security, and business operations
- **Dynatrace MCP Server** — "governed bridge" between third-party AI systems and Dynatrace's production-grade insights from Grail and Smartscape
- **dtctl CLI** — tool for both AI agents and human operators to interface with observability data programmatically
- **External ecosystem integrations**: Amazon Bedrock AgentCore, Amazon Bedrock Strands, LangChain Agents, Google ADK, OpenAI Agents SDK

Phased autonomy model: start with AI-driven insights + human review → supervised automation → fully autonomous operations within policy guardrails.

---

## Key Technical Components

### Grail Data Lakehouse

**Architecture:**
- Schema-free, indexless, lossless — data stored as immutable records in time-ordered 1 GB packets in cloud object storage (S3, Azure Blob, GCS)
- **Massively Parallel Processing (MPP)** engine — up to 100x query performance over traditional approaches
- **Patented "Datawarping"** — eliminates manual schema management, removes indexing overhead (90–99% reduction in storage/compute overhead)
- Ingests up to **1,000 TB of data per day** through OpenPipeline without sampling
- Queried via **DQL (Dynatrace Query Language)** — proprietary query syntax for Notebooks, Workflows, dashboards

**OpenPipeline:**
- Data ingestion + normalization layer
- Processes logs, metrics, events, traces in real time
- Enriches with semantic context using the **Semantic Dictionary**
- Maps entity relationships via Smartscape

### Smartscape Topology

- Continuously updated, real-time dependency graph
- Covers: processes, hosts, services, applications, infrastructure, and their interdependencies
- Fed by OneAgent auto-discovery (zero configuration)
- Enables: causal AI traversal from symptom to root cause entity

### Davis Problem Cards

When Davis detects an issue:
- Correlates all related Davis AI events sharing the same root cause into one "Problem" (single trackable entity)
- Provides: automatically identified root cause entity, impacted services, impacted users, timeline
- Updates in real time as new data arrives
- Integrates with ITSM and AutomationEngine for automated remediation
- **Problems vs. raw alerts**: one Problem replaces a storm of individual alerts

### AutomationEngine and Workflows

- Event-triggered workflows (Davis Problem detections, anomalies, deployment events)
- Scheduled execution
- DQL query actions embedded in workflow steps
- External system connectors (AWS, Azure, GCP, ServiceNow, PagerDuty)
- **Agentic workflow creation** via natural language through Davis CoPilot / Dynatrace Assist
- Supports self-directing execution across multiple tool calls

### Davis CoPilot / Dynatrace Assist

Features:
- **Natural language to DQL** translation (environment-aware; knows the user's actual environment structure)
- Conversational data exploration in Notebooks
- Workflow and dashboard generation from natural language
- Code-level fix suggestions in Problem card diagnostics
- Integration with Dynatrace MCP Server to power third-party AI assistants with live production context

### AppEngine

- Low-code/no-code application development runtime within the platform
- Build custom observability apps integrating natively with Grail, Smartscape, Davis AI
- Apps can be embedded in Notebooks, executed in AutomationEngine, or deployed standalone
- Extensibility via the Dynatrace Hub (sharing apps and extensions)

### Site Reliability Guardian (SRG)

AIOps capability for DevOps/SRE change impact analysis:
- Define SLOs, security scores, business event thresholds as quality gate criteria
- Integrates with CI/CD pipelines (Jenkins, GitHub Actions) via business event triggers
- Issues automated pass/fail verdicts blocking failing deployments
- Works with AutomationEngine for validation workflow triggering
- Validated SLIs compared against historical baselines, including previous build comparisons

---

## Key Features Summary

| Feature | Description |
|---|---|
| Davis Predictive AI | Time series forecasting, seasonal pattern recognition, preemptive scaling triggers |
| Davis Causal AI | Deterministic fault-tree analysis via Smartscape; identifies precise root cause entity |
| Davis CoPilot / Assist | Generative AI layer: NL-to-DQL, workflow authoring, code fix suggestions |
| Dynatrace Intelligence | Full agentic layer: Operator Agent + domain agents + MCP Server + dtctl CLI |
| Grail Data Lakehouse | Indexless, schemaless, MPP storage; 1 TB/day+ ingest; DQL queried |
| OpenPipeline | Real-time data normalization + semantic enrichment |
| Smartscape | Continuously updated full-stack topology dependency graph |
| OneAgent | Zero-config auto-instrumentation (all telemetry types) |
| Davis Problem Cards | Single correlated incident object replacing alert storms |
| AutomationEngine | Event-triggered + scheduled workflow automation |
| Site Reliability Guardian | AI-driven quality gates in CI/CD pipelines |
| AI Observability App | Monitor third-party AI agents + LLM token consumption |
| Dynatrace MCP Server | Governed bridge for third-party AI agents to access Grail/Smartscape insights |

---

## Strategies Used

### 1. Determinism as Competitive Differentiator
Causal AI produces reproducible, auditable results vs. probabilistic LLMs. "Determinism first, generative AI second" is a deliberate positioning against pure LLM-based AIOps approaches that lack verifiable root cause tracing.

### 2. Topology-First AI
Smartscape topology is the backbone for ALL AI analysis. Every anomaly is evaluated in dependency context. Avoids the common AIOps failure mode: large volumes of correlated alerts with no clear causal chain.

### 3. Hypermodal Composition
Three AI models are explicitly designed to be composable:
- Causal AI enriches prompts fed to generative AI
- Predictive AI provides forward-looking triggers for workflows
- Generative AI makes all of this accessible to non-expert operators

### 4. Agentic Guardrails and Phased Autonomy
Policy guardrails built into agentic layer. Agents operate within defined boundaries; supervised autonomy before full autonomous operations. Positioned as enterprise-safe for regulated industries.

### 5. Platform Engineering Alignment
Positioned as platform engineering enabler — internal developer portals and observability platforms with AI-native tooling. AppEngine, custom apps, Dynatrace Hub support this strategy beyond just ops monitoring.

---

## How It Works (Technical Flow)

```
OneAgent deployed → auto-discovery of all processes, services, dependencies, traces
        ↓
All telemetry → OpenPipeline
  → normalizes via Semantic Dictionary
  → maps entities to Smartscape topology graph (real-time)
        ↓
Data persists immutably in Grail (time-ordered packets, cloud object storage)
        ↓
Davis Causal AI continuously monitors:
  → multidimensional automatic baselining (respects seasonality + load patterns)
  → metric crosses statistically significant threshold → anomaly event generated
  → immediately traverses Smartscape to identify causally responsible upstream entity
        ↓
Related anomalies (same root cause) → single Problem card
  → root cause entity, affected services, impacted users, timeline, confidence score
        ↓
Problem card triggers AutomationEngine workflows:
  → notifies on-call, opens ITSM tickets, executes remediation scripts, invokes agentic workflows
        ↓
Davis CoPilot / Dynatrace Assist surfaces in Problem card + Notebooks
  → natural language Q&A grounded in actual Grail data + causal context
        ↓
Dynatrace Intelligence (agentic):
  Operator Agent → plans + orchestrates incident lifecycle
  Domain Agents → SRE, security, dev actions
  dtctl → programmatic interface for agent + human operators
```

---

## AI Observability for AI Workloads

A purpose-built **AI Observability App** monitors:
- AI agent calls and orchestration behavior
- LLM token consumption per call
- Tool invocation sequences and latency
- End-to-end tracing of AI agent workflows

This positions Dynatrace as the observability layer for enterprises building and running their own AI agents.

---

## Recent Developments (Chronology)

| Date | Development |
|---|---|
| Jul 2023 | Hypermodal AI framework announced (predictive + causal + generative convergence) |
| 2024 | Davis CoPilot GA; AutomationEngine expanded with CoPilot-driven workflow authoring; SRG broader rollout |
| Jan 2026 (Perform 2026) | Dynatrace Intelligence unveiled: Operator Agent, domain agents, Dynatrace MCP Server, Dynatrace Assist, dtctl CLI, AI Observability App |
| 2025–2026 | MCP Server published; external AI platform integrations (AWS Bedrock, LangChain, OpenAI SDK, Google ADK) |

---

## Key Differentiators

- **Deterministic causal AI** — not probabilistic correlation; traceable, auditable root cause
- **Grail lakehouse** — indexless, schemaless, 1TB+/day without sampling
- **Smartscape topology** — continuously updated real-time dependency graph powering all AI decisions
- **Site Reliability Guardian** — AI quality gates natively in CI/CD pipelines
- **Hypermodal composition** — three AI paradigms working in concert, not in silos
