# 01 — Observability Foundations & the LGTM Stack

## What is Observability?

Observability is the ability to understand the ==**internal state**== of a system ==solely by examining its **external outputs**.== It differs from monitoring: monitoring tells you *something is broken*; observability helps you understand *why* — even for failures you never anticipated.

> Think of it as: monitoring = knowing your car's check engine light is on. Observability = reading the engine diagnostics to know exactly which sensor failed and why.

---

## The Three Pillars (+ Profiles)

| Pillar       | Question it answers                     | Format                                | Tool in LGTM      |
| ------------ | --------------------------------------- | ------------------------------------- | ----------------- |
| **Metrics**  | Is something wrong? How bad? How often? | Numeric time-series (aggregated)      | Mimir             |
| **Logs**     | What exactly happened at that moment?   | Timestamped event records (text/JSON) | Loki              |
| **Traces**   | Where in the request path did it break? | Spans linked by trace/span ID         | Tempo             |
| **Profiles** | Which code is consuming resources?      | Flamegraphs, CPU/memory samples       | Grafana Pyroscope |

### Operational Flow

```
Alert fires (Mimir/Alertmanager)
  │
  ▼
Check dashboard — which service? (Grafana)
  │
  ▼
Drill into traces — which operation? (Tempo)
  │
  ▼
Jump to correlated logs — what error? (Loki)
  │
  ▼
(Optional) Check flame graph — hot code path? (Pyroscope)
```

---

## What is LGTM?

LGTM = **L**oki + **G**rafana + **T**empo + **M**imir

It is Grafana Labs' open-source full-stack observability platform covering all three pillars with a single unified UI (Grafana). All four components are:
- Apache 2.0 licensed
- Horizontally scalable
- Designed for object storage backends (S3, GCS, Azure Blob)
- Queryable through Grafana's explore interface

```
┌──────────────────────────────────────────────────────────────────┐
│                         YOUR APPLICATIONS                        │
│          (instrumented via OpenTelemetry SDK or Prometheus)      │
└──────────┬──────────────┬──────────────┬────────────────────────┘
           │ logs         │ traces       │ metrics
           ▼              ▼              ▼
    ┌─────────────────────────────────────────────────────┐
    │              GRAFANA ALLOY (collector)              │
    │    (or Prometheus scraper + OTel Collector)         │
    └───────┬──────────────┬──────────────┬──────────────┘
            │              │              │
            ▼              ▼              ▼
         ┌─────┐       ┌───────┐      ┌───────┐
         │LOKI │       │TEMPO  │      │MIMIR  │
         │logs │       │traces │      │metrics│
         └──┬──┘       └───┬───┘      └───┬───┘
            │              │              │
            └──────────────┼──────────────┘
                           │
                    ┌──────▼──────┐
                    │   GRAFANA   │
                    │  (unified   │
                    │    UI/API)  │
                    └─────────────┘
```

---

## Component Responsibilities

### Loki — The Log Aggregator
- **Role:** Collects, stores, and queries logs
- **Key insight:** Does NOT index log content (unlike Elasticsearch) — indexes only *labels*
- **Storage:** Object store (S3/GCS/local) for compressed log chunks
- **Query language:** LogQL
- **Analogy:** Like Prometheus, but for logs — pull model, label-based

### Grafana — The Visualization Layer
- **Role:** Unified dashboards, alerting, explore UI, data source abstraction
- **Key insight:** Grafana is just a UI — it does not store data itself
- **Data sources:** Loki, Tempo, Mimir, Prometheus, PostgreSQL, and 100+ more
- **Alert routing:** Grafana Alerting → Alertmanager → PagerDuty/Slack/email

### Tempo — The Trace Store
- **Role:** Receives, stores, and queries distributed traces
- **Key insight:** Extremely low cost — stores traces in object storage with no indexing overhead
- **Query language:** TraceQL
- **Integration:** Auto-correlates traces with Loki logs via trace ID

### Mimir — The Metrics Store
- **Role:** Long-term, horizontally scalable Prometheus-compatible metrics storage
- **Key insight:** Drop-in replacement for Prometheus remote_write — fully PromQL compatible
- **Components:** Ingester, querier, compactor, ruler (for recording rules + alerts)
- **vs Prometheus:** Mimir scales to billions of active series; Prometheus is single-node

---

## Why LGTM over Competitors?

| Criteria | LGTM | ELK | Datadog | Jaeger+Prometheus |
|----------|------|-----|---------|-------------------|
| Cost | OSS + cheap storage | High (ES index storage) | Expensive SaaS | OSS but no UI unity |
| Scalability | Object storage, scales horizontally | Complex ES clustering | SaaS-managed | Moderate |
| Unified UI | Yes (Grafana) | Kibana (logs only) | Yes | No unified UI |
| Query power | LogQL + PromQL + TraceQL | KQL/Lucene | DQL | PromQL + Jaeger |
| Self-hosted | Yes | Yes | No | Yes |
| Managed option | Grafana Cloud | Elastic Cloud | Yes (only) | No |

---

## Key Terms to Know

| Term | Definition |
|------|-----------|
| **Label** | Key-value pair used to identify and filter log streams or metric series |
| **Log stream** | Unique combination of labels (like a time-series for logs) |
| **Span** | Single unit of work in a distributed trace (has start time, duration, metadata) |
| **Trace** | End-to-end journey of a request, composed of multiple spans |
| **Cardinality** | Number of unique label value combinations — high cardinality = performance problems |
| **Scrape interval** | How often Prometheus/Alloy collects metrics from a target |
| **Recording rule** | Pre-computed PromQL expression stored as a new metric for query performance |
| **OTLP** | OpenTelemetry Protocol — the standard wire format for telemetry data |
| **Exemplar** | A metric data point that carries a trace ID — links metrics directly to a trace |

---

## Next Steps

→ `02_LOKI.md` — Deep dive into Loki architecture and log ingestion
→ `06_OPENTELEMETRY.md` — How to instrument your applications
