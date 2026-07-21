# Observability Stack Alternatives

## Overview

| Stack | Type | Signals | License | Best For |
|-------|------|---------|---------|----------|
| **LGTM** (Loki+Grafana+Tempo+Mimir) | OSS | Logs, Traces, Metrics | Apache 2.0 | Cost-conscious, OSS-first teams |
| **ELK/EFK** | OSS + Commercial | Logs (primary), Metrics, Traces | Elastic/Apache | Log-heavy workloads, existing ES users |
| **Datadog** | SaaS | Logs, Traces, Metrics, Profiles | Proprietary | Turnkey, large enterprise |
| **New Relic** | SaaS | Logs, Traces, Metrics, Profiles | Proprietary | Full-stack observability, NRQL |
| **Dynatrace** | SaaS/Self-hosted | Logs, Traces, Metrics, AI | Proprietary | AI-powered, auto-discovery |
| **OTel + Jaeger + Prometheus** | OSS | Traces, Metrics (no logs) | Apache 2.0 | Modular OSS, existing Jaeger users |
| **Splunk** | Commercial | Logs, Traces, Metrics | Proprietary | Enterprise compliance, log analytics |
| **AWS CloudWatch** | SaaS (AWS-only) | Logs, Traces, Metrics | Proprietary | AWS-native workloads |
| **Honeycomb** | SaaS | Events/Traces | Proprietary | High cardinality, developer-centric |
| **SigNoz** | OSS | Logs, Traces, Metrics | Apache 2.0/EE | LGTM alternative, unified OSS UI |
| **VictoriaMetrics** | OSS | Metrics + Logs | Apache 2.0 | Ultra-high-performance metrics |
| **Uptrace** | OSS | Logs, Traces, Metrics | BSL | ClickHouse-based, fast queries |

---

## ELK / EFK Stack

**Components:** Elasticsearch + Logstash (or Fluentd/Fluent Bit) + Kibana

```
App → Fluentd/Logstash → Elasticsearch ← Kibana
```

### Strengths
- Mature, battle-tested ecosystem (20+ years)
- Powerful full-text search (inverted index — content is indexed)
- Kibana is excellent for log exploration and discovery
- Huge community and plugins ecosystem
- Elastic APM adds traces + metrics on top

### Weaknesses
- **Expensive storage:** Elasticsearch indexes everything — 2-4× raw log size
- Complex JVM tuning, shard management, and capacity planning
- No native tracing (requires Elastic APM as separate product)
- License change: Elasticsearch/Kibana moved to SSPL (2021) — not truly OSS

### When to Choose ELK
- You need full-text search across log content (compliance audits, SIEM)
- Your team already runs Elasticsearch (e.g., for search features)
- You need Elastic APM's language agents

### vs LGTM
```
ELK: logs indexed → fast ad-hoc search, expensive storage
LGTM: logs NOT indexed → cheap storage, requires label filtering
```

---

## Elastic Observability (Full Stack)

Adds APM (traces + metrics + profiling) on top of ELK:

- **Elastic APM** → distributed tracing (OpenTelemetry-compatible from v8.6)
- **Elastic Metrics** → infrastructure metrics
- **Elastic Logs** → traditional ELK
- **Machine Learning** → anomaly detection built-in

**Pricing:** Very expensive at scale. Elastic Cloud starts cheap but explodes with data volume.

---

## Datadog

### What it is
SaaS-only, all-in-one observability platform. No infrastructure to manage.

### Key Differentiators
- **Turnkey:** agents auto-discover services, databases, cloud resources
- **360-degree correlation:** click from metric spike → related trace → log line seamlessly
- **APM with code profiling:** see which function is causing the latency spike
- **Watchdog:** AI-powered automatic anomaly detection
- **Synthetic monitoring:** uptime checks, browser tests, API tests
- **Security monitoring:** cloud SIEM built-in

### Pricing Model
```
Hosts: $15-23/host/month (infrastructure)
APM: $31/host/month
Logs: $0.10/GB ingested + $0.05/GB/month stored
Custom metrics: $0.05/metric/month
```

### Weakness
- **Cost explodes** at scale — $50-100k+/year common for mid-size companies
- Vendor lock-in (proprietary agents, DQL query language)
- Data stays on Datadog's infrastructure

### When to Choose Datadog
- Small to mid team, fast-moving, willing to pay for zero ops
- Need out-of-the-box integrations (500+ integrations)
- Need synthetic monitoring + RUM + security in one platform

### vs LGTM
```
Datadog: zero setup, premium UX, expensive
LGTM: free (OSS), requires ops expertise, object storage costs only
```

---

## New Relic

### What it is
SaaS observability with a generous free tier and unique pricing model.

### Key Differentiators
- **100 GB/month free** — unusually generous free tier
- **NRQL** — New Relic Query Language, SQL-like, easy for developers
- **New Relic AI** — Grok AI assistant for incident analysis
- **Full-stack in one agent** — one APM agent covers traces, metrics, logs, profiles
- **Distributed tracing with Infinite Tracing** — tail-based, stores all traces

### Pricing
```
Free: 100 GB/month, 1 user
Pro: $0.35/GB after free tier, $99/user/month for full features
```

### When to Choose New Relic
- Developer-led observability (devs writing queries themselves)
- Price-conscious teams that stay under 100 GB/month
- Need easy onboarding without deep Grafana/PromQL knowledge

---

## Dynatrace

### What it is
AI-powered full-stack observability with automatic topology discovery.

### Key Differentiators
- **Davis AI:** automatically finds root cause without human query-writing
- **Smartscape:** real-time topology map of all services, processes, hosts
- **OneAgent:** single agent auto-instruments everything (no code changes)
- **Business analytics:** user behavior, conversion funnels alongside technical metrics

### Pricing
```
Full-stack monitoring: $0.08/hour/host (8-core host ≈ $58/month)
Infrastructure monitoring: $0.02/hour/host
Custom metrics: $0.002/metric/month
```

### When to Choose Dynatrace
- Enterprise with complex, heterogeneous infrastructure
- Teams that want AI-driven root cause rather than manual investigation
- Need auto-discovery of new services without any configuration

---

## OpenTelemetry Collector + Jaeger + Prometheus + Grafana

### What it is
Pure OSS stack where you assemble components yourself.

```
App (OTel SDK)
  → OTel Collector
      → Jaeger (traces)
      → Prometheus (metrics)
      → Elasticsearch/Loki (logs)
  → Grafana (visualization)
```

### Strengths
- Maximum flexibility and vendor neutrality
- No single vendor dependency
- Can swap any component independently

### Weaknesses
- No native log correlation across components
- Jaeger has no built-in metrics; Prometheus has no built-in traces
- 3+ systems to operate and correlate manually

### When to Choose
- You already have Jaeger + Prometheus and want to add Grafana on top
- You need maximum vendor neutrality
- You're migrating from legacy systems piece by piece

---

## Splunk

### What it is
Enterprise log management and SIEM platform with observability add-ons.

### Key Differentiators
- **SPL (Search Processing Language)** — extremely powerful log analytics
- **Splunk ITSI** — IT Service Intelligence, ML-powered
- **Compliance-ready** — used in defense, healthcare, finance
- **Federated search** — query across multiple data stores

### Pricing
```
Workload-based: ~$150/GB/day ingest
Infrastructure-based: ~$60-80/vCPU/year
```

### When to Choose Splunk
- Regulated industries (PCI-DSS, HIPAA, FedRAMP compliance)
- Security operations / SIEM use case
- Very large enterprises with budget for it

---

## AWS CloudWatch + X-Ray + Managed Service for Prometheus

### What it is
AWS-native observability — no external infrastructure needed if already on AWS.

```
CloudWatch Logs → log groups, log insights queries
CloudWatch Metrics → metrics from all AWS services automatically
X-Ray → distributed traces for AWS services
AMP (Managed Prometheus) → Prometheus-compatible metrics
AMG (Managed Grafana) → hosted Grafana
```

### Strengths
- **Zero setup for AWS services** — Lambda, ECS, RDS auto-report metrics
- IAM-integrated access control
- No separate cluster to manage

### Weaknesses
- AWS lock-in
- CloudWatch Logs Insights query language is not standard (not LogQL/KQL)
- X-Ray agent is AWS-specific (limited OTel support)
- Expensive at scale (CloudWatch charges per metric, per log GB, per request)

### When to Choose
- AWS-native workloads where simplicity > cost optimization
- Small teams that want zero infrastructure management
- When AWS compliance (GovCloud, etc.) is required

---

## Google Cloud Operations Suite (formerly Stackdriver)

Similar to CloudWatch but for GCP. Auto-instruments GKE, Cloud Run, Cloud SQL, etc.

- **Cloud Logging** — log management (basic querying)
- **Cloud Monitoring** — metrics and dashboards
- **Cloud Trace** — distributed tracing
- **Cloud Profiler** — continuous profiling

Best for GCP-native workloads.

---

## Honeycomb

### What it is
Developer-centric observability focused on high-cardinality event data.

### Key Differentiators
- **No pre-aggregation** — stores raw events, queries at read time
- **BubbleUp** — visually find which attribute correlates with slow/failing requests
- **High cardinality is a feature** — can filter by user ID, request ID, cart ID
- Built for microservices and distributed systems

### Pricing
```
Free: 20M events/month
Team: $130/month for 1B events
Enterprise: custom
```

### When to Choose Honeycomb
- You need to debug "which 0.1% of users are experiencing this issue?"
- You have very high-cardinality dimensions you want to slice by
- Developer experience is the priority

### vs LGTM
```
Honeycomb: raw events, no pre-aggregation, high cardinality → expensive
LGTM: pre-aggregated metrics + label-indexed logs → cheap but less flexible
```

---

## SigNoz (Open Source)

### What it is
Open-source observability platform built on ClickHouse, offering a unified UI for logs, traces, and metrics. The most direct LGTM alternative.

```
App (OTel SDK)
  → OTel Collector
  → ClickHouse (storage)
  → SigNoz UI (web)
```

### Strengths
- **Unified UI** without Grafana complexity (simpler for beginners)
- **ClickHouse backend** — extremely fast queries even on large datasets
- **True OpenTelemetry-native** — designed from the start for OTel
- Self-hosted + SigNoz Cloud managed option

### Weaknesses
- Smaller ecosystem than Grafana
- Fewer dashboard templates and integrations
- Less mature than LGTM

### When to Choose SigNoz
- You want a simpler unified UI (not Grafana complexity)
- You're starting fresh with OpenTelemetry and want one tool

---

## VictoriaMetrics

### What it is
High-performance time-series database as drop-in Prometheus replacement.

### Key Differentiators
- **10× better compression** than Prometheus TSDB
- **VictoriaLogs** — fast, cost-efficient log storage (Loki alternative)
- **MetricsQL** — PromQL-compatible with extensions
- **Cluster mode** — horizontally scalable

### When to Choose VictoriaMetrics
- Need to handle extremely high metrics ingestion rates (billions of samples/sec)
- Storage cost is the primary concern
- Already using Prometheus and need to scale without Mimir complexity

---

## Uptrace

### What it is
Open-source APM and observability tool backed by ClickHouse.

### Strengths
- Fast, ClickHouse-based storage for all three signals
- Simple setup, OpenTelemetry-native
- BSL license (free for most use cases)

### When to Choose Uptrace
- Small teams wanting a simple, fast, all-in-one OSS option
- You already operate ClickHouse

---

## Decision Matrix

```
┌─────────────────────────────────────────────────────────────────┐
│                     CHOOSE YOUR STACK                           │
│                                                                 │
│ Team Size: Small  ──────────────────────────── Large           │
│ Budget:    $0      ────────────────────────── $$$              │
│ Ops Skill: Low     ────────────────────────── High             │
│                                                                 │
│  $0 + OSS + Skilled:    LGTM or VictoriaMetrics + Grafana      │
│  $0 + OSS + Simple:     SigNoz or Uptrace                      │
│  AWS-native + simple:   CloudWatch + X-Ray + AMG               │
│  SaaS + fast onboard:   Datadog or New Relic                   │
│  SaaS + dev-centric:    Honeycomb + Grafana Cloud              │
│  Enterprise + AI:       Dynatrace                              │
│  Enterprise + SIEM:     Splunk                                 │
│  Compliance (regs):     Splunk or Elastic                      │
└─────────────────────────────────────────────────────────────────┘
```

---

## Signal Coverage by Stack

| Stack | Metrics | Logs | Traces | Profiles | AI/ML |
|-------|---------|------|--------|----------|-------|
| LGTM | Mimir | Loki | Tempo | Pyroscope | No |
| ELK | Metricbeat | Elasticsearch | Elastic APM | No | Anomaly (ML) |
| Datadog | Yes | Yes | Yes | Yes | Watchdog AI |
| New Relic | Yes | Yes | Yes | Yes | New Relic AI |
| Dynatrace | Yes | Yes | Yes | Yes | Davis AI |
| SigNoz | Yes | Yes | Yes | No | No |
| VictoriaMetrics | Yes | VictoriaLogs | No (need Jaeger) | No | No |
| Honeycomb | No | No | Events (unified) | No | BubbleUp |
| AWS CW | Yes | Yes | X-Ray | No | Anomaly |
