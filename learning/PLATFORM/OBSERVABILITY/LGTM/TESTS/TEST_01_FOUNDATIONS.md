# Test 01 — Foundations & Concepts

## Instructions
Answer all questions before checking the answers at the bottom. For multiple choice, pick the best answer.

---

## Section A — Observability Basics

**Q1.** What is the key difference between *monitoring* and *observability*?

```
A) Monitoring uses dashboards; observability uses logs
B) Monitoring detects known failure modes; observability lets you explore unknown failures
C) Monitoring is real-time; observability is historical
D) They are the same thing with different names
```

---

**Q2.** Name the three traditional pillars of observability.

```
1. _______________
2. _______________
3. _______________
```

---

**Q3.** In the LGTM acronym, what does each letter stand for?

```
L = _______________
G = _______________
T = _______________
M = _______________
```

---

**Q4.** Match each signal type to the question it best answers:

```
Metrics    → "Which function call is consuming all the CPU?"
Logs       → "Is the error rate above 5%?"
Traces     → "What was the exact error message at 14:32:01?"
Profiles   → "Which microservice caused the checkout to take 3 seconds?"
```

**Rearrange the correct matches:**

---

**Q5.** Which of the following is a HIGH cardinality label? (choose all that apply)

```
A) env="production"
B) request_id="abc-123-def-456"
C) app="payment-service"
D) user_id="user_98765"
E) region="us-east-1"
F) http_method="POST"
```

---

**Q6.** Grafana is described as a "visualization layer." This means:

```
A) Grafana stores all metric, log, and trace data
B) Grafana only renders data from connected data sources; it stores nothing
C) Grafana replaces Loki and Mimir for storage
D) Grafana must be co-located with every data source
```

---

## Section B — LGTM Component Roles

**Q7.** You need to store 500 GB of logs per day for 90 days with low cost. Which storage approach does Loki use that makes this affordable?

---

**Q8.** An engineer says: "We should use a user_id label in Loki so we can filter logs by user." What is the problem with this approach and what should they do instead?

---

**Q9.** Your team runs Prometheus today and wants long-term retention (1 year) without a single-node limitation. Which LGTM component do you add?

```
A) Loki
B) Tempo
C) Mimir
D) Grafana Alloy
```

---

**Q10.** What is a **trace** in the context of distributed systems?

---

**Q11.** You observe that a Tempo query takes 30 seconds to execute. The most likely root cause is:

```
A) Tempo is indexing all span attributes — too much data
B) Tempo relies on object storage and direct lookup by trace ID; complex search queries scan many blocks
C) TraceQL is slower than LogQL
D) The Tempo ingester is out of memory
```

---

**Q12.** The Grafana Alloy configuration language is called:

```
A) HCL
B) River
C) YAML
D) Jsonnet
```

---

## Section C — Architecture & Data Flow

**Q13.** Trace the correct data flow for a Python application sending traces to Tempo. Number the steps 1-4:

```
[ ] Tempo stores spans in object storage
[ ] FastAPI span is exported via OTLP gRPC
[ ] Grafana Alloy receives the OTLP span
[ ] Alloy forwards to Tempo's distributor
```

---

**Q14.** What is **context propagation** in distributed tracing?

---

**Q15.** An alert fires in Grafana. You click the trace ID in the alert's linked log line. What must be configured for this cross-signal navigation to work?

---

**Q16.** Which component evaluates PromQL alerting rules on a schedule and fires alerts via Alertmanager in the Mimir stack?

```
A) Mimir Querier
B) Mimir Ruler
C) Mimir Compactor
D) Grafana Alert Engine
```

---

**Q17.** TRUE or FALSE: Mimir is 100% PromQL-compatible.

---

**Q18.** What is an **exemplar** in the context of metrics?

---

## Section D — Quick Fire

**Q19.** What HTTP port does Loki use by default?

**Q20.** What is the default OTLP gRPC port?

**Q21.** OTLP stands for: _______________

**Q22.** The Prometheus agent for log collection (legacy) is called: _______________

**Q23.** The Grafana Labs component replacing Promtail and Prometheus Agent is: _______________

---

## Answers

<details>
<summary>Click to reveal answers</summary>

**A1.** B — Monitoring detects known failure modes; observability lets you explore unknown failures.

**A2.** Metrics, Logs, Traces (Profiles is a 4th signal, increasingly considered a pillar).

**A3.** L=Loki, G=Grafana, T=Tempo, M=Mimir

**A4.** Correct mapping:
- Metrics → "Is the error rate above 5%?"
- Logs → "What was the exact error message at 14:32:01?"
- Traces → "Which microservice caused the checkout to take 3 seconds?"
- Profiles → "Which function call is consuming all the CPU?"

**A5.** B and D — request_id and user_id are high cardinality (millions of unique values).

**A6.** B — Grafana only renders data; it does not store it.

**A7.** Loki only indexes *labels*, not log content. Log data is stored as compressed chunks in object storage (S3/GCS). No full-text index means dramatically lower storage costs vs Elasticsearch.

**A8.** Problem: user_id has millions of unique values → cardinality explosion → index grows unboundedly → slow queries and high memory usage. Solution: keep user_id in the log *content* (as a JSON field), then use LogQL parser to filter: `{app="api"} | json | user_id="user_98765"`.

**A9.** C — Mimir is the horizontally scalable, long-term Prometheus-compatible metrics store.

**A10.** A trace is the complete end-to-end journey of a single request across all services in a distributed system, composed of multiple *spans*. Each span represents one unit of work in one service, linked by a shared trace_id.

**A11.** B — Tempo is designed for direct lookup by trace ID, not full-text search. Complex queries that must scan many storage blocks are slow by design. This is a trade-off for low cost.

**A12.** B — River

**A13.** Correct order: 2, 1, 3, 4 →
1. FastAPI span is exported via OTLP gRPC
2. Grafana Alloy receives the OTLP span
3. Alloy forwards to Tempo's distributor
4. Tempo stores spans in object storage

**A14.** Context propagation is passing the trace_id and span_id in HTTP headers (e.g., `traceparent`) when one service calls another, so all spans can be linked into a single trace even across different services and languages.

**A15.** Loki "derived fields" must be configured to extract trace IDs from log content and link to Tempo data source. Also: apps must inject trace IDs into log lines (via OTel SDK).

**A16.** B — Mimir Ruler evaluates PromQL rules and forwards alerts.

**A17.** TRUE — Mimir is a drop-in replacement for Prometheus remote_write and query endpoints. Any PromQL query that works in Prometheus works in Mimir.

**A18.** An exemplar is a metric data point that carries an embedded trace ID. It allows you to jump from a metric spike (e.g., high latency histogram bucket) directly to the specific trace that caused it.

**A19.** 3100

**A20.** 4317

**A21.** OpenTelemetry Protocol

**A22.** Promtail

**A23.** Grafana Alloy

</details>

---

## Score

```
18-23 correct → Ready for Test 02
12-17 correct → Review 01_INTRO.md, 02_LOKI.md, 05_MIMIR.md
< 12 correct  → Re-read 01_INTRO.md thoroughly
```
