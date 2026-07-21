# Month 10 (Part 1) — Observability: Prometheus + Grafana + OpenTelemetry

**Why:** You cannot operate a production ML platform you cannot see. Observability is not optional. Engineers who can build full observability stacks are paid more because they prevent outages.

---

## The Three Pillars of Observability

| Pillar | What It Tells You | Tools |
|--------|------------------|-------|
| **Metrics** | Numbers over time (latency, throughput, error rate, CPU) | Prometheus, Grafana |
| **Logs** | Timestamped text records of events | Loki, Elasticsearch |
| **Traces** | Request journeys across services | Jaeger, Tempo, Zipkin |

**OpenTelemetry** is the unified standard for instrumenting all three. Learn this first.

---

## Week 9, Part 1 — Prometheus

### What Prometheus Does
- Scrapes metrics from HTTP endpoints (`/metrics`) on a pull model
- Stores time-series data locally (not long-term — use Thanos or Cortex for that)
- Evaluates alerting rules, fires alerts to Alertmanager
- Query language: PromQL

### PromQL Essentials
```promql
# Instant vector: current value
http_requests_total

# Range vector: value over a time window
http_requests_total[5m]

# Rate: per-second rate of increase over 5 minutes
rate(http_requests_total[5m])

# Filter by label
rate(http_requests_total{job="ml-api", status="500"}[5m])

# Aggregation
sum(rate(http_requests_total[5m])) by (service)

# P95 latency histogram
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))
```

### The Four Golden Signals (Monitor These for Every Service)
1. **Latency:** How long requests take. Track P50, P95, P99 — not just average.
2. **Traffic:** How many requests per second
3. **Errors:** Rate of failed requests (5xx, exceptions)
4. **Saturation:** How "full" the service is (CPU %, memory %, queue depth)

### Instrumenting Python Services
```python
from prometheus_client import Counter, Histogram, start_http_server

REQUEST_COUNT = Counter('http_requests_total', 'Total requests', ['method', 'endpoint', 'status'])
REQUEST_LATENCY = Histogram('http_request_duration_seconds', 'Request latency', ['endpoint'])

@app.middleware("http")
async def prometheus_middleware(request, call_next):
    start = time.time()
    response = await call_next(request)
    REQUEST_LATENCY.labels(endpoint=request.url.path).observe(time.time() - start)
    REQUEST_COUNT.labels(method=request.method, endpoint=request.url.path, status=response.status_code).inc()
    return response
```

### Alerting Rules
```yaml
groups:
- name: ml-api-alerts
  rules:
  - alert: HighErrorRate
    expr: rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) > 0.05
    for: 2m
    labels:
      severity: critical
    annotations:
      summary: "Error rate above 5% for {{ $labels.service }}"

  - alert: ModelDriftDetected
    expr: ml_feature_drift_score > 0.25
    for: 5m
    labels:
      severity: warning
```

### Practice Tasks
- [ ] Set up Prometheus + Alertmanager with Docker Compose
- [ ] Instrument your FastAPI ML service with the four golden signals
- [ ] Write PromQL queries: P95 latency, error rate, throughput
- [ ] Set up an alert: fire when error rate > 5% for 2 minutes
- [ ] Expose your model's drift score as a Prometheus metric (from Evidently)

---

## Week 9, Part 2 — Grafana Dashboards

### What to Learn
- Data sources: Prometheus, Loki, Jaeger/Tempo — connecting them to Grafana
- Dashboard fundamentals: panels, rows, variables, time ranges
- Panel types: time series, stat, gauge, table, heatmap, logs
- **Dashboard variables:** `$service`, `$namespace` — makes dashboards reusable
- Alerting in Grafana: alert rules, notification channels (Slack, PagerDuty)
- Dashboard-as-code: provisioning dashboards via JSON files mounted as ConfigMaps

### The ML Platform Dashboard to Build
Panels to include:
- Request rate (req/s) per service
- P50/P95/P99 latency per endpoint
- Error rate per service
- GPU utilization (from NVIDIA DCGM exporter)
- Model inference latency (vLLM metrics)
- Feature drift score per feature group
- Kafka consumer lag per consumer group
- Kafka throughput (messages/sec)
- Spark job status (pending/running/failed)

### Practice Tasks
- [ ] Connect Grafana to your Prometheus instance
- [ ] Build the ML platform dashboard (all panels above)
- [ ] Add dashboard variables for `$namespace` and `$service`
- [ ] Set up a Grafana alert for high model latency → sends to Slack webhook
- [ ] Export the dashboard as JSON. Version control it.

---

## Week 10, Part 1 — Distributed Tracing with OpenTelemetry

### Why Traces
Metrics tell you something is slow. Logs tell you what happened. Traces tell you WHERE time was spent across services.

### OpenTelemetry (OTel) Concepts
- **Span:** A single operation (one HTTP request, one database call). Has start time, end time, attributes.
- **Trace:** A collection of spans forming a request's journey across services. Connected by trace ID.
- **Context propagation:** How trace context passes between services (via HTTP headers: `traceparent`)
- **OTel Collector:** A proxy that receives, processes, and exports telemetry to backends
- **Backends:** Jaeger (open source), Tempo (Grafana), Honeycomb, Datadog

### Instrumenting Python with OTel
```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor
from opentelemetry.instrumentation.httpx import HTTPXClientInstrumentor

# Auto-instrument FastAPI (captures all requests automatically)
FastAPIInstrumentor.instrument_app(app)
HTTPXClientInstrumentor().instrument()

# Manual span for custom operations
tracer = trace.get_tracer(__name__)
with tracer.start_as_current_span("model-inference") as span:
    span.set_attribute("model.name", "llama-3.2-fine-tuned")
    span.set_attribute("prompt.tokens", token_count)
    result = model.generate(prompt)
```

### Practice Tasks
- [ ] Instrument all your services with OTel auto-instrumentation
- [ ] Add manual spans for model inference calls
- [ ] Set up OTel Collector → Tempo → Grafana
- [ ] Trace a single request through: Gateway → FastAPI → Feature Store → Model Inference
- [ ] Find a slow span. Identify whether it's the model, the feature lookup, or the network.

---

## Loki (Log Aggregation)

A quick addition since you'll need it:
- Loki is "Prometheus for logs" — uses the same label-based query model
- `promtail` (or OTel collector) scrapes logs from pods and pushes to Loki
- Query with LogQL: `{namespace="ml-platform", app="ml-api"} |= "ERROR"`
- Correlate: from a Grafana spike in errors → click through to logs at the same timestamp

### Practice Tasks
- [ ] Deploy Loki + Promtail in your cluster
- [ ] Query: show all ERROR logs from the ML API in the last hour
- [ ] Correlate: use Grafana Explore to jump from a metric spike to the correlated logs

---

## Month 10 (Observability) Milestone

**Full observability stack running:**
- Prometheus scraping all services with four golden signals
- Custom ML metrics: inference latency, drift score, feature freshness
- Grafana dashboards with variables, covering the full ML platform
- Grafana alerts → Slack for critical issues
- OTel distributed traces: every request traceable end-to-end
- Loki aggregating all pod logs
- Dashboards version-controlled as JSON in your repo

If your system has a problem, you will know about it before your users do.
