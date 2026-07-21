# Test 02 — Components Deep Dive

## Instructions
Some questions ask you to write/complete code or config. Use your memory — avoid looking at notes until you've attempted each question.

---

## Section A — Loki

**Q1.** You have this Loki config. What is wrong with it?

```yaml
schema_config:
  configs:
    - from: 2024-01-01
      store: boltdb-shipper
      object_store: filesystem
      schema: v11
      index:
        prefix: index_
        period: 24h
```

---

**Q2.** Fill in the blanks — Loki's write path:

```
HTTP push request
  → _____________ (validates, hashes to ingester)
  → _____________ (buffers in WAL + memory)
  → _____________ (object storage)
```

---

**Q3.** An application pushes logs to Loki at 50 MB/s but you configured `ingestion_rate_mb: 10`. What happens?

```
A) Logs are silently dropped without notification
B) Logs are buffered in the ingester until rate drops
C) Loki returns HTTP 429 Too Many Requests; the client (Alloy) retries or drops
D) Loki crashes
```

---

**Q4.** Why does Loki NOT index log content (unlike Elasticsearch)?

Write a 2-3 sentence explanation.

---

**Q5.** You want to collect Docker container logs with Alloy. Write the River config block to achieve this (hint: use `discovery.docker` and `loki.source.docker`):

```river
// your answer here
```

---

## Section B — Grafana

**Q6.** A dashboard variable has `Query: label_values(http_requests_total, service)` against the Mimir data source. What does this variable do?

---

**Q7.** What is the difference between a **contact point** and a **notification policy** in Grafana Alerting?

---

**Q8.** An alert is in **Pending** state. What does this mean and how is it different from **Firing**?

---

**Q9.** You want to link a log line's traceID field to automatically open the corresponding trace in Tempo. In which Grafana feature do you configure this?

```
A) Dashboard variable
B) Alert rule annotation
C) Loki data source "Derived Fields"
D) Tempo data source "Traces to Logs"
```

---

**Q10.** Match the Grafana panel type to its best use case:

```
Panel types: Time Series, Heatmap, Stat, Node Graph, Logs, Geomap

Use cases:
  A) Show current CPU percentage as a single large number
  B) Show HTTP request latency distribution over time
  C) Show service dependency map from Tempo
  D) Show error log lines in real time
  E) Show request rate over the past hour with multiple services
  F) Show geographic origin of API requests
```

---

## Section C — Tempo

**Q11.** What is the difference between a **span** and a **trace**?

---

**Q12.** You're running a service with 10,000 requests/second. You cannot afford to store all traces. Name three sampling strategies and briefly describe when to use each.

---

**Q13.** Tempo's **metrics generator** can produce two types of derived metrics from traces. Name them and describe what each provides:

```
1. _______________
2. _______________
```

---

**Q14.** A trace has this structure:
```
Span A: frontend (duration=800ms)
  └── Span B: api-service (duration=750ms)
        ├── Span C: auth-service (duration=50ms)
        └── Span D: db-query (duration=650ms)
```

What is the total trace duration, which span is the root span, and which span is the performance bottleneck?

---

**Q15.** Tempo uses **tail-based sampling** in the OTel Collector. Why must the collector buffer spans before making a sampling decision?

---

## Section D — Mimir

**Q16.** Prometheus has been running for 6 months with 15-day retention. Your company now requires 2 years of metrics history. Describe the migration steps to Mimir (high level):

---

**Q17.** What are the four Prometheus metric types? Give a real-world example of each.

```
1. _______________  Example: _______________
2. _______________  Example: _______________
3. _______________  Example: _______________
4. _______________  Example: _______________
```

---

**Q18.** Your Mimir ingester is consuming 48 GB of memory and growing. The most likely cause is:

```
A) Too many recording rules
B) High cardinality — too many unique label value combinations
C) Too many tenants sending data
D) The compactor is not running
```

---

**Q19.** What is the purpose of Mimir's **Compactor** component?

---

**Q20.** Complete this prometheus.yml remote_write config to send metrics to Mimir with tenant ID "team-ops":

```yaml
remote_write:
  - url: http://mimir:9009/api/v1/push
    headers:
      _______________: _______________
```

---

## Section E — OpenTelemetry

**Q21.** What does "auto-instrumentation" mean in OpenTelemetry?

---

**Q22.** List three OTel semantic convention attributes for an HTTP span:

```
1. _______________
2. _______________
3. _______________
```

---

**Q23.** What is the difference between OTLP/gRPC (port 4317) and OTLP/HTTP (port 4318)?

---

**Q24.** TRUE or FALSE: You must rewrite your application's logging code to use structlog/OTel — standard `print()` statements cannot be collected by Loki.

---

## Answers

<details>
<summary>Click to reveal answers</summary>

**A1.** Two issues: (1) `schema: v11` is outdated — should use `v13` for TSDB store. (2) `store: boltdb-shipper` is legacy — should use `store: tsdb`. Both reduce performance and miss improvements in newer schema versions.

**A2.** Distributor → Ingester → Object Storage (S3/GCS/filesystem)

**A3.** C — Loki returns 429; the sending agent (Alloy/Promtail) will retry with backoff or, if the queue fills, begin dropping. Logs are NOT buffered indefinitely.

**A4.** Indexing content (like Elasticsearch) requires maintaining a large inverted index that grows proportionally to the unique words in logs. Loki trades search flexibility for cost: by only indexing labels, storage cost is 10-100× lower. You query log content at read time via LogQL filters, which is slower than indexed search but fast enough for most use cases.

**A5.**
```river
discovery.docker "containers" {
  host = "unix:///var/run/docker.sock"
}

loki.source.docker "containers" {
  host       = "unix:///var/run/docker.sock"
  targets    = discovery.docker.containers.targets
  forward_to = [loki.write.default.receiver]
}
```

**A6.** It dynamically populates a dropdown of unique `service` label values from the `http_requests_total` metric. Users can select a service from the dropdown and all panels referencing `$service` will filter to that service.

**A7.** A **contact point** is *where* alerts are sent (Slack webhook, PagerDuty key, email address). A **notification policy** is the *routing logic* that decides *which* contact point receives each alert based on label matchers.

**A8.** **Pending** means the alert condition is currently true but has not yet been true for the full `for` duration. **Firing** means the condition has been true continuously for the `for` duration — notifications are sent. This prevents false alarms from transient spikes.

**A9.** C — Loki data source "Derived Fields"

**A10.**
- A → Stat
- B → Heatmap
- C → Node Graph
- D → Logs
- E → Time Series
- F → Geomap

**A11.** A **span** is a single unit of work within one service (has start time, duration, attributes, parent span ID). A **trace** is the complete collection of spans representing an entire request's journey across all services, linked by a shared `trace_id`.

**A12.** Three strategies:
1. **Probabilistic (head-based)**: Decision at trace start — always sample X%. Simple, low overhead. Use for baseline coverage.
2. **Tail-based**: Decision after trace completes — can guarantee errors/slow traces are always captured. Use to ensure no failures are missed.
3. **Rate-limiting**: Sample N traces/second regardless of total volume. Use to cap storage costs at high traffic.

**A13.**
1. **Service Graph metrics** (`service_graph_request_total`, etc.): Captures call rate, errors, and latency between each pair of services. Powers the service map in Grafana.
2. **Span metrics** (`traces_spanmetrics_calls_total`, `traces_spanmetrics_duration_seconds`): RED metrics (rate, errors, duration) per service + operation, without needing Prometheus instrumentation in the app.

**A14.** Total trace duration = Span A = 800ms (root span defines total). Root span = Span A (frontend, no parent). Bottleneck = Span D (db-query, 650ms out of 750ms in api-service).

**A15.** Tail-based sampling requires seeing the *complete* trace (including the final status — success or error, total duration) before deciding whether to keep it. A span may arrive from service A long before the final span from service D. The collector must buffer all spans for a trace until it's considered complete (configurable `decision_wait`).

**A16.** Steps: (1) Configure Prometheus `remote_write` to Mimir endpoint. (2) Allow Mimir to backfill historical data using `mimirtool backfill` or by copying existing Prometheus TSDB blocks. (3) Verify PromQL queries return same results in Mimir. (4) Extend retention in Mimir to 2 years. (5) Once confirmed, reduce Prometheus retention and optionally remove Prometheus.

**A17.**
1. **Counter** — `http_requests_total` (total HTTP requests served)
2. **Gauge** — `memory_usage_bytes` (current memory in use)
3. **Histogram** — `http_request_duration_seconds` (latency in configurable buckets)
4. **Summary** — `rpc_duration_seconds` (pre-computed quantiles like p50, p99)

**A18.** B — High cardinality. Each unique label combination creates a separate time-series, and ingesters hold active series in memory. This is the #1 Mimir/Prometheus production incident.

**A19.** The Compactor merges small TSDB blocks (created every 2 hours by ingesters) into larger blocks (24h, 48h, etc.) for more efficient storage and querying. It also enforces retention by deleting blocks older than the configured period.

**A20.**
```yaml
headers:
  X-Scope-OrgID: team-ops
```

**A21.** Auto-instrumentation means the OTel SDK automatically adds tracing/metrics to common libraries (FastAPI, SQLAlchemy, requests, httpx, Redis, etc.) without any code changes to the application — just installing the instrumentation package and running with `opentelemetry-instrument`.

**A22.** Any three of: `http.method`, `http.url`, `http.status_code`, `http.request_content_length`, `http.response_content_length`, `http.route`

**A23.** Both carry OTLP data (same protocol). gRPC uses HTTP/2 with binary protobuf (lower overhead, better streaming). HTTP uses HTTP/1.1 or HTTP/2 with binary protobuf or JSON (easier to debug, works when gRPC is blocked by proxies). For production, prefer gRPC; use HTTP when gRPC is unavailable.

**A24.** FALSE — Loki collects logs from any source (stdout, files, Docker logs). Your app doesn't need structured logging for Loki to collect it. However, structured JSON/logfmt logs *dramatically* improve Loki's ability to filter and query the content.

</details>

---

## Score

```
20-24 correct → Ready for Test 03 (Query Languages)
14-19 correct → Review individual component files (02-06)
< 14 correct  → Re-read all component files; redo practicals P01-P02
```
