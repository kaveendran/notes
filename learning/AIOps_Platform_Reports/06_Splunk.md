# Splunk ITSI / Splunk AI (Cisco Splunk) — Platform Report

**Vendor:** Cisco Splunk (Cisco completed acquisition March 18, 2024 for ~$28B)  
**Category:** Log analytics + IT Service Intelligence + AI operations  
**AI Brand:** Splunk AI / Event iQ / AgenticOps  
**Agent Maturity:** Event iQ + AI Troubleshooting Agents — Preview/GA (.conf25 Sept 2025)

---

## Overview

Splunk IT Service Intelligence (ITSI) is Splunk's premium AIOps and IT monitoring product layered on Splunk's core data platform. Unlike purpose-built AIOps tools, Splunk ITSI grew from Splunk's position as the dominant log aggregation and search platform — AIOps capabilities sit atop an already-massive data collection and indexing foundation.

**ITSI's fundamental concept**: Service-centric monitoring through **KPIs (Key Performance Indicators)** — each a Splunk search that evaluates system health. Service health scores = weighted averages of KPIs. Service hierarchies cascade to parent services.

Post-Cisco acquisition, Splunk is the data and analytics backbone of Cisco's **"AgenticOps"** vision. The Splunk platform is evolving into the **Cisco Data Fabric** — enterprise architecture for managing machine-generated data at scale and training AI models on proprietary operational data.

Key conferences: **.conf24 (2024)** and **.conf25 (September 2025)** introduced substantial AI enhancements.

---

## AI Agent Architecture

### Cisco Data Fabric (Announced .conf25)

Three major components:

**1. Splunk Platform (core indexing + search)**
- Traditional Splunk ingest, index, SPL/SPL2 search layer
- Augmented with federated search across external data stores without centralizing data

**2. Machine Data Lake (Alpha, February 2026)**
- Schema-less, scalable infrastructure for landing and enriching telemetry before indexing
- Optimized for **RAG (Retrieval-Augmented Generation) pipelines** and model fine-tuning
- AI training substrate for the enterprise

**3. Federated Search Layer**
- Cross-system queries spanning Splunk indexes, Amazon S3, Snowflake, Azure
- Splunk Federated Search for Snowflake: preview .conf25, GA target July 2026

### AgenticOps Framework

Cisco's "AgenticOps" framework positions AI agents as the execution layer for autonomous IT operations across security and observability:

| Agent Type | Role |
|---|---|
| Data agents | Collect telemetry and populate the Data Fabric |
| Analysis agents | Run correlation, anomaly detection, and root cause analysis |
| Action agents | Execute remediation workflows or escalation actions |

**Coordination**: Agents connected via the **Splunk MCP Server** (Model Context Protocol, GA February 2026) — standardized bridge allowing third-party and custom AI agents to access Splunk data securely.

### Splunk-Hosted Models (February 2026)

Hosted generative AI models trained specifically on **machine data** (not general internet text):
- **Foundation-sec-1.1-8b-instruct** — 8B parameter model for security summarization and SPL generation
- **GPT OSS variants** — 20B and 120B parameter models
- Hosted within Splunk infrastructure — enterprises use GenAI without sending proprietary machine data to external LLM providers

---

## Key Features

### 1. KPI Monitoring and Service Health Scoring

Every monitored service decomposes into KPIs, each a scheduled SPL search:
- **Threshold policies**: Static, dynamic (ML-recommended), or adaptive ML-driven
- **Severity levels**: Critical, High, Medium, Low, Normal → numeric threshold ranges
- **Importance values**: 1–11; KPI with importance 11 = minimum health indicator (if Critical → entire service goes Critical regardless of other KPIs)
- **Alert lag**: Configurable delay before breach triggers alert; reduces transient false positives

Service health scores: weighted averages of KPI severity scores, 0–100 scale (0 = most critical, 100 = fully healthy). Dependency cascades: parent service health influenced by dependent services based on configured dependency weights.

### 2. Glass Tables

ITSI's custom visualization canvas:
- Freeform SVG-based dashboards superimposing KPI health scores onto architectural diagrams, network topology maps, business process flows
- Supports uploaded background images, dynamic KPI widgets, threshold-colored indicators, real-time refresh
- Primary "war room view" during incidents — single canvas showing entire business service tier with infrastructure context

### 3. Machine Learning Toolkit (MLTK / Splunk AI Toolkit)

Rebranded Splunk AI Toolkit at .conf25. Technical foundation:
- Built on Python for Scientific Computing: scikit-learn, NumPy, Statsmodels
- **300+ algorithms** via SPL's `fit`, `apply`, `score` commands
- Algorithm categories: anomaly detection, classification, clustering, cross-validation, feature extraction, preprocessing, regression, time series analysis
- Extensibility API for custom Python-based algorithms
- Guided Modeling Assistants (dashboards) for no-ML-expertise users

**ITSI-specific MLTK use:**
- Predictive Analytics: Service health score forecasting 30 minutes ahead
- Adaptive Thresholding: ML-driven dynamic threshold recommendations
- Three packaged algorithms: Adaptive Thresholding, Trending, Cohesive (behavior-similarity grouping)

### 4. Adaptive Thresholding (Technical Deep Dive)

ML-Assisted Thresholding — three-phase process:

**Phase 1 — Seasonality Detection:**
- Partitions KPI time series into subsequences → applies clustering analysis
- Cluster quality measured via **silhouette score** (0–1.0; near 1.0 = strong seasonal structure)
- Detects complex patterns including weekly cycles with embedded daily anomalies
- Segments longer subsequences into variable-length segments for precise boundary detection

**Phase 2 — Baseline Establishment:**
- For each detected temporal cluster (e.g., Monday morning, Friday evening), computes mean + standard deviation

**Phase 3 — Threshold Generation:**
- Boundaries computed using z-scores (max z-value where behavior transitions from normal to abnormal)
- Current primary method: standard deviation-based
- Roadmap: range, percentage, and quantile methods

Performance: 100,000 events processed within 10 seconds.  
ITSI 4.21: extended to **entity-level granularity** — individual hosts or app instances have independently computed baselines.  
Note: Legacy Anomaly Detection deprecated in ITSI 4.20; replaced by Adaptive Thresholding.

Custom SPL command: `recommendthresholdtemplate`

### 5. Predictive Analytics

Projects service health scores **30 minutes into the future**:
1. Configure service for predictive modeling
2. ITSI trains time series model on historical health score + KPI data
3. Trained model runs on schedule → forward-looking predictions with confidence bands
4. Predictive Analytics dashboard with configurable alerts on predicted health score violations

Requires MLTK installed; guided no-code UI for model training.

### 6. Episode Review and Event iQ

**Episodes** = ITSI's concept of correlated event groups (analogous to BigPanda's incidents).

**Traditional**: ITSI Rules Engine runs continuously as indexed real-time search, processing notable events through user-defined correlation rules → episodes.

**Event iQ** (announced .conf25, Sept 2025) — replaces manual rule authoring with ML-driven automated correlation:

1. Analyzes historical notable event data over configurable time window
2. ML algorithms identify which fields are most predictive of event relatedness
3. Ranks fields by grouping importance
4. Generates recommended grouping policies with explanations
5. Applies policies to create episode groupings dynamically
6. Generates automated episode titles + plain-language explanations for why alerts were grouped
7. Supports rule-based automation on ML groupings (auto-close, escalation, remediation)

**ITSI Episode Summarization**: LLM-produced narrative summary of each episode — what happened, when it started, key contributing events, initial root cause hypothesis.

### 7. Splunk AI Assistant for SPL

GA on Splunk Cloud (AWS) June 2024. Bidirectional NL ↔ SPL translation:
- Translates natural language queries into SPL searches
- Explains complex existing SPL queries in plain English (step-by-step)
- Searches Splunk documentation for how-to guidance
- v1.1.0 (April 2025): Personalization using environment-specific metadata (index names, source types, field names) for contextually appropriate SPL

**SPL2** (GA January 2026): Next-generation query language combining SQL syntax with full SPL compatibility. Included in Splunk Cloud Platform 10.2 and Splunk Enterprise 10.2.

### 8. AI Infrastructure and AI Agent Monitoring (.conf25)

New capability categories for monitoring AI systems themselves:
- **AI Agent Monitoring**: Tracks quality, cost, and security of LLMs/AI agents deployed by the enterprise — assessing performance, cost parameters, security anomalies
- **AI Infrastructure Monitoring**: Proactively monitors GPU/CPU utilization, memory, service bottlenecks in AI training/inference infrastructure; alerts on spikes and cost anomalies

### 9. ThousandEyes Integration

Announced .conf25, Alpha: Splunk Observability Cloud RUM integration with Cisco ThousandEyes:
- Correlates end-user browser/mobile session experience data with ThousandEyes network path performance
- Covers performance across third-party domains (CDNs, SaaS, ISPs) the enterprise doesn't directly control
- When a user session degrades: immediately shows whether issue is in application tier (Splunk), network path (ThousandEyes), or third-party dependency
- Available at no additional cost to joint Observability Cloud + ThousandEyes customers

### 10. Splunk Mission Control

Unified incident response workbench integrating Splunk SIEM, SOAR, and UEBA. In AgenticOps vision, evolving into the agentic orchestration surface where AI-generated investigation findings and automated playbooks are reviewed/approved by operators.

---

## Strategies Used

### 1. Platform Breadth Over Purpose-Built
Splunk's strategy: be the universal data layer for the enterprise, with ITSI as the IT operations application layer. Any data in Splunk is potentially a KPI signal — breadth advantage over purpose-built AIOps tools.

### 2. Cisco Infrastructure Integration as Moat
Post-acquisition: fusing Splunk data with Cisco network telemetry (ThousandEyes, Catalyst, Meraki) creates correlations between application-layer and network-layer data that no pure-play AIOps vendor can replicate without deep Cisco partnerships.

### 3. Proprietary Model Training on Machine Data
Machine Data Lake + Time Series Foundation Model strategy: enterprises will want AI models trained on their own operational telemetry, not generic LLMs. "Machine Data GPT" concept — domain-specific models trained on enterprise machine data → significant platform lock-in.

### 4. Federated Analytics as Data Gravity
Federated search across Snowflake, S3, Azure without forcing data centralization reduces barrier for enterprises to bring business data (in Snowflake) into operational analytics (in Splunk), increasing data gravity and replaceability costs.

### 5. Open Standards Adoption
MCP Server implementation + OpenTelemetry support signals move toward open standards — positioning Splunk as integration hub for heterogeneous enterprise AI agent ecosystems rather than closed proprietary system.

---

## How It Works (Technical Flow)

```
Data collection:
  Splunk Universal Forwarders / HEC (HTTP Event Collector) / direct API → Splunk indexers
  ITSI works on already-indexed data — KPIs are scheduled SPL searches against indexed data

KPI computation:
  Each KPI runs SPL search on schedule → numeric value compared against threshold policies
  Results written to `itsi_summary` index (core time series store for ITSI ML + reporting)

Threshold evaluation:
  itsi_summary → Rules Engine → evaluates each KPI result against threshold policy
  Threshold breaches → notable events

Adaptive thresholding update cycle:
  ML system runs periodically → reanalyzes recent KPI data → adjusts threshold boundaries
  Entity-level adaptive thresholds (ITSI 4.21): separate baselines per host/app instance

Episode correlation:
  Notable events → Rules Engine (traditional) or Event iQ ML policies (new)
  Matching notable events → aggregated into episodes
  Episode metadata enriched by Episode Summarization using hosted LLMs

Predictive analytics pipeline:
  MLTK models trained on `itsi_summary` → run on scheduled SPL `fit` + `apply` commands
  Predicted health score values → stored for dashboard display + alert evaluation

AI agent integration:
  Via MCP Server: external AI agents query Splunk data via standardized protocols
  AI Troubleshooting Agents: ingest telemetry, identify anomalies, generate root cause hypotheses

SPL/NL layer:
  AI Assistant intercepts NL queries → passes to hosted LLMs (with env metadata personalization)
  → returns generated SPL for user execution/modification
```

---

## Recent Developments (Chronology)

| Date | Development |
|---|---|
| Mar 2024 | Cisco acquisition of Splunk completed ($28 billion) |
| Jun 2024 (.conf24) | ITSI Configuration Assistant (GA); entity-level Adaptive Thresholds (preview); SPL AI Assistant GA on Splunk Cloud AWS; Observability Cloud AI Assistant |
| Apr 2025 | SPL AI Assistant v1.1.0 — environment-specific personalization (index names, source types) |
| Sep 2025 (.conf25) | Cisco Data Fabric architecture; **Event iQ** (AI-driven alert correlation); **Episode Summarization**; AI Troubleshooting Agents; AI Agent Monitoring; AI Infrastructure Monitoring; Snowflake Federated Search (Alpha); ThousandEyes + RUM integration (Alpha); Enterprise Security 8.2 with Triage Agent; Machine Data Lake (Alpha); Time Series Foundation Model announced |
| Jan 2026 | Splunk Cloud Platform 10.2 + Enterprise 10.2 released; SPL2 GA; S3 historical data ingestion |
| Feb 2026 | Splunk MCP Server GA; Splunk-hosted models GA (Foundation-sec-1.1-8b-instruct, GPT OSS 20B/120B); Machine Data Lake alpha |
| Jul 2026 (planned) | Splunk Federated Search for Snowflake GA (Splunk Cloud AWS commercial) |

---

## Key Differentiators

- **KPI/Service/Episode model** — only AIOps platform built on a KPI-weighted service health scoring architecture
- **Glass Tables** — freeform SVG war-room visualization canvas unique to ITSI
- **Cisco ThousandEyes integration** — network-layer + application-layer correlation unique in the market
- **Machine Data GPT vision** — enterprises training AI models on their own machine data via Machine Data Lake
- **SPL/SPL2** — 300+ ML algorithms accessible via query language; SQL compatibility via SPL2
- **Platform breadth** — any data in Splunk is a potential KPI signal; universal data gravity strategy
