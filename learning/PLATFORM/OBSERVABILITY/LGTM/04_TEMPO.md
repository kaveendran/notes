# 04 — Tempo: Distributed Tracing

## What is Tempo?

Tempo is a **high-volume, minimal-dependency distributed tracing backend**. It stores traces in object storage (S3/GCS/filesystem) and retrieves them by trace ID. Its design philosophy: traces are cheap to store but expensive to query — so Tempo focuses on direct lookup by trace ID rather than full-text search.

> Think of it as: a filing cabinet for distributed traces. You look up a specific trace by ID — you don't search the entire cabinet.

---

## Distributed Tracing Concepts

### Trace vs Span

```
TRACE (one full request journey)
├── Span: API Gateway                 [0ms ──────────────── 250ms]
│   ├── Span: Auth Service            [5ms ──── 45ms]
│   ├── Span: Payment Service         [50ms ──────────── 200ms]
│   │   ├── Span: DB Query            [55ms ── 80ms]
│   │   └── Span: Stripe API Call     [85ms ──────── 190ms]
│   └── Span: Notification Service    [205ms ── 240ms]
```

| Term | Definition |
|------|-----------|
| **Trace** | Complete request journey across all services; identified by `trace_id` |
| **Span** | Single unit of work within a service; has `span_id`, `parent_span_id`, start, duration |
| **Root Span** | First span — no parent; represents the entire operation |
| **Context Propagation** | Passing `trace_id` + `span_id` in HTTP headers across service boundaries |
| **Baggage** | Key-value data carried with a trace (use sparingly — added to every request) |

### Context Propagation Headers
```
# W3C TraceContext (standard)
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
#              version-traceId(128bit)              -spanId(64bit)  -flags

# B3 (Zipkin legacy, still common)
X-B3-TraceId: 4bf92f3577b34da6a3ce929d0e0e4736
X-B3-SpanId: 00f067aa0ba902b7
X-B3-Sampled: 1
```

---

## Tempo Architecture

```
┌────────────────────────────────────────────┐
│                   TEMPO                    │
│                                            │
│  ┌─────────────┐    ┌──────────────────┐  │
│  │  Distributor│───▶│    Ingester      │  │
│  │ (OTLP/Jaeger│    │ (WAL + in-memory)│  │
│  │ /Zipkin in) │    └────────┬─────────┘  │
│  └─────────────┘             │ flush      │
│                       ┌──────▼────────┐   │
│                       │ Object Storage│   │
│                       │  (Parquet     │   │
│                       │   blocks)     │   │
│                       └──────┬────────┘   │
│                              │            │
│  ┌─────────────┐    ┌────────▼─────────┐  │
│  │Query Frontend│◀──│     Querier      │  │
│  │(TraceQL     │    │ (reads blocks,   │  │
│  │ parsing)    │    │  evaluates query)│  │
│  └──────┬──────┘    └──────────────────┘  │
│         │                                 │
│  ┌──────▼──────┐                          │
│  │  Metrics    │  ← generates RED metrics │
│  │  Generator  │    from traces           │
│  └─────────────┘                          │
└────────────────────────────────────────────┘
```

### Components

| Component | Role |
|-----------|------|
| **Distributor** | Receives traces via OTLP, Jaeger, Zipkin; validates and routes to ingesters |
| **Ingester** | Buffers traces in WAL + memory, flushes to object storage |
| **Querier** | Reads from object storage, evaluates TraceQL queries |
| **Query Frontend** | Shards large queries, caches, handles API |
| **Compactor** | Merges small blocks into larger ones, applies retention |
| **Metrics Generator** | Creates Prometheus metrics from trace data (RED metrics, service graphs) |

---

## Supported Ingestion Formats

| Protocol | Port | Use Case |
|----------|------|----------|
| **OTLP gRPC** | 4317 | Preferred — OpenTelemetry native |
| **OTLP HTTP** | 4318 | When gRPC is blocked; also OTel native |
| **Jaeger gRPC** | 14250 | Legacy Jaeger instrumentation |
| **Jaeger Thrift HTTP** | 14268 | Older Jaeger SDKs |
| **Zipkin** | 9411 | Zipkin-instrumented services |

---

## Configuration

```yaml
# tempo-config.yaml
server:
  http_listen_port: 3200

distributor:
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: 0.0.0.0:4317
        http:
          endpoint: 0.0.0.0:4318
    jaeger:
      protocols:
        thrift_http:
          endpoint: 0.0.0.0:14268

ingester:
  trace_idle_period: 10s
  flush_check_period: 10s
  max_block_duration: 5m

compactor:
  compaction:
    block_retention: 336h  # 14 days

storage:
  trace:
    backend: local          # use s3 in production
    local:
      path: /var/tempo/traces
    wal:
      path: /var/tempo/wal

metrics_generator:
  registry:
    external_labels:
      source: tempo
  storage:
    path: /var/tempo/generator/wal
  traces_storage:
    path: /var/tempo/generator/traces

overrides:
  metrics_generator_processors: [service-graphs, span-metrics]
```

---

## Sampling Strategies

Sampling controls what fraction of traces you actually store. High-traffic systems cannot store every trace.

| Strategy | How it works | Pros | Cons |
|----------|-------------|------|------|
| **Head-based (probabilistic)** | Decision made at trace start | Simple, low overhead | May miss rare errors |
| **Tail-based** | Decision made after trace completes | Can guarantee error traces are kept | Requires buffering all spans |
| **Rate-limiting** | Fixed N traces/second regardless of volume | Predictable cost | Even sampling across services |
| **Always-on** | 100% sampling | No missed data | Expensive at scale |

### Recommended Production Strategy
```
- Always sample errors (tail-based)
- Always sample slow traces (>2s)
- Sample 1% of successful fast traces
```

### OpenTelemetry Tail Sampling (Collector)
```yaml
# otel-collector-config.yaml
processors:
  tail_sampling:
    decision_wait: 10s
    policies:
      - name: errors-policy
        type: status_code
        status_code: {status_codes: [ERROR]}
      - name: slow-traces-policy
        type: latency
        latency: {threshold_ms: 2000}
      - name: probabilistic-policy
        type: probabilistic
        probabilistic: {sampling_percentage: 1}
```

---

## Service Graph (Metrics Generator)

Tempo's metrics generator can produce a **service dependency graph** and **RED metrics** (Rate, Errors, Duration) from trace data:

```
service_graph_request_total{client="frontend", server="api"}
service_graph_request_failed_total{...}
service_graph_request_server_seconds_bucket{...}

# Span metrics (per-operation RED)
traces_spanmetrics_calls_total{service="api", operation="POST /checkout"}
traces_spanmetrics_duration_seconds_bucket{...}
```

This allows you to see service dependencies in Grafana without needing to manually define them.

---

## Linking Traces ↔ Logs

Set up trace-to-log correlation by:

1. **App emits trace ID in log lines** (via OpenTelemetry SDK)
2. **Loki derived fields** extract the trace ID and link to Tempo
3. **Tempo traces-to-logs** links Tempo spans back to Loki

```python
# Python: inject trace ID into logs automatically
import logging
from opentelemetry import trace

class TraceIDFilter(logging.Filter):
    def filter(self, record):
        span = trace.get_current_span()
        ctx = span.get_span_context()
        record.trace_id = format(ctx.trace_id, '032x') if ctx.is_valid else ''
        record.span_id = format(ctx.span_id, '016x') if ctx.is_valid else ''
        return True

# Now every log line contains traceId and spanId fields
```

---

## TraceQL Quick Preview

```traceql
# Find slow traces in the payment service
{resource.service.name="payment-service"} | duration > 2s

# Find traces with errors
{status=error}

# Find traces with a specific attribute
{.http.status_code=500}

# Structural query — span A followed by span B
{span.name="auth"} >> {span.name="db-query" && duration > 500ms}
```

→ Full TraceQL reference: `09_TRACEQL.md`

---

## Next Steps

→ `05_MIMIR.md` — Scalable metrics storage
→ `09_TRACEQL.md` — Full TraceQL query language
