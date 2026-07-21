# LGTM Observability Stack — Curriculum

## Stack Covered
- **Loki** — log aggregation and querying (LogQL)
- **Grafana** — unified visualization, dashboards, alerting
- **Tempo** — distributed tracing (TraceQL)
- **Mimir** — horizontally scalable metrics (PromQL)
- **OpenTelemetry / Alloy** — instrumentation and collection layer
- **Prometheus** — metrics scraping (feeds Mimir)

---

## Learning Path

```
Phase 1 — Observability Foundations        (1 week)
Phase 2 — LGTM Components Deep Dive        (2–3 weeks)
Phase 3 — Query Languages                  (1–2 weeks)
Phase 4 — Deployment & Integration         (1–2 weeks)
Phase 5 — Production Patterns              (ongoing)
Phase 6 — Labs & Projects                  (ongoing)
```

---

## Curriculum Map

### Core Lessons

| #   | Topic                              | File                          |
| --- | ---------------------------------- | ----------------------------- |
| 01  | Observability Foundations & LGTM   | `01_INTRO.md`                 |
| 02  | Loki — Log Aggregation             | `02_LOKI.md`                  |
| 03  | Grafana — Visualization & Alerting | `03_GRAFANA.md`               |
| 04  | Tempo — Distributed Tracing        | `04_TEMPO.md`                 |
| 05  | Mimir — Scalable Metrics           | `05_MIMIR.md`                 |
| 06  | OpenTelemetry & Alloy              | `06_OPENTELEMETRY.md`         |
| 07  | LogQL — Loki Query Language        | `07_LOGQL.md`                 |
| 08  | PromQL — Prometheus Query Language | `08_PROMQL.md`                |
| 09  | TraceQL — Tempo Query Language     | `09_TRACEQL.md`               |
| 10  | Alerting & Grafana OnCall          | `10_ALERTING.md`              |
| 11  | Deployment (Docker + Kubernetes)   | `11_DEPLOYMENT.md`            |
| 12  | Production Patterns & Hardening    | `12_PRODUCTION.md`            |

### Reference

| Topic                                  | File                  |
| -------------------------------------- | --------------------- |
| Alternative Observability Stacks       | `ALTERNATIVES.md`     |

### Practicals / Labs

| #   | Lab                                     | File                                       |
| --- | --------------------------------------- | ------------------------------------------ |
| P01 | Spin Up a Full Local LGTM Stack         | `PRACTICALS/P01_LOCAL_STACK_SETUP.md`      |
| P02 | Instrument a Python/Go App with OTel    | `PRACTICALS/P02_APP_INSTRUMENTATION.md`    |
| P03 | Build Dashboards & Alerting Rules       | `PRACTICALS/P03_DASHBOARDS_AND_ALERTS.md`  |
| P04 | Kubernetes Observability with LGTM      | `PRACTICALS/P04_KUBERNETES_OBSERVABILITY.md` |
| P05 | Production Hardening & Scaling          | `PRACTICALS/P05_PRODUCTION_HARDENING.md`   |

### Tests / Knowledge Checks

| #   | Test                        | File                               |
| --- | --------------------------- | ---------------------------------- |
| T01 | Foundations & Concepts      | `TESTS/TEST_01_FOUNDATIONS.md`     |
| T02 | Components Deep Dive        | `TESTS/TEST_02_COMPONENTS.md`      |
| T03 | Query Languages             | `TESTS/TEST_03_QUERY_LANGUAGES.md` |
| T04 | Production & Architecture   | `TESTS/TEST_04_PRODUCTION.md`      |

---

## Quick Start

```bash
# Clone the Grafana LGTM docker-compose reference
git clone https://github.com/grafana/docker-otel-lgtm.git
cd docker-otel-lgtm
docker compose up -d

# Grafana UI:  http://localhost:3000  (admin/admin)
# OTLP gRPC:   localhost:4317
# OTLP HTTP:   localhost:4318
```

---

## Progress Tracker

### Phase 1 — Foundations
- [ ] `01_INTRO.md` — Observability concepts, three pillars, LGTM overview

### Phase 2 — Components
- [ ] `02_LOKI.md` — Loki architecture, labels, log ingestion
- [ ] `03_GRAFANA.md` — Dashboards, data sources, panels
- [ ] `04_TEMPO.md` — Traces, spans, sampling strategies
- [ ] `05_MIMIR.md` — Mimir vs Prometheus, ruler, compactor
- [ ] `06_OPENTELEMETRY.md` — SDK, Collector, Alloy pipeline

### Phase 3 — Query Languages
- [ ] `07_LOGQL.md` — LogQL filters, metrics, pipeline
- [ ] `08_PROMQL.md` — PromQL selectors, functions, recording rules
- [ ] `09_TRACEQL.md` — TraceQL structural and pipeline queries

### Phase 4 — Alerting & Deployment
- [ ] `10_ALERTING.md` — Alertmanager, Grafana alerting, OnCall
- [ ] `11_DEPLOYMENT.md` — Docker Compose, Helm, Operator

### Phase 5 — Production
- [ ] `12_PRODUCTION.md` — Retention, cardinality, multi-tenancy

### Labs
- [ ] P01 — Local stack setup
- [ ] P02 — App instrumentation
- [ ] P03 — Dashboards & alerts
- [ ] P04 — Kubernetes observability
- [ ] P05 — Production hardening

### Tests
- [ ] T01, T02, T03, T04
