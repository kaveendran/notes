# 05 — Mimir: Scalable Metrics

## What is Mimir?

Mimir is **Grafana Labs' horizontally scalable, highly available, multi-tenant Prometheus-compatible metrics storage**. It accepts Prometheus `remote_write`, stores metrics in object storage, and serves PromQL queries. It is designed to replace a single Prometheus instance at any scale.

> Think of it as: Prometheus with infinite horizontal scaling, multi-tenancy, and object storage instead of local disk.

---

## Mimir vs Prometheus

| Feature | Prometheus | Mimir |
|---------|------------|-------|
| Scale | Single node, ~10M active series | Billions of active series |
| Storage | Local TSDB | Object storage (S3/GCS) |
| HA | Manual (federation/Thanos) | Built-in replication |
| Multi-tenancy | No | Yes (X-Scope-OrgID header) |
| Query | PromQL | PromQL (100% compatible) |
| Remote write | Sends to Mimir | Receives from Prometheus |
| Long-term retention | 15d default, limited | Years (object storage) |
| Operational complexity | Simple | Higher (distributed system) |

**When to use Prometheus directly:** Small to medium deployments, single team, ≤30M active series.
**When to use Mimir:** Large scale, multi-team, long-term retention, HA requirements.

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                         MIMIR                           │
│                                                         │
│  Write Path:                                            │
│  ┌───────────┐    ┌───────────┐    ┌─────────────────┐  │
│  │Distributor│───▶│ Ingester  │───▶│ Object Storage  │  │
│  │(validates │    │(WAL+memory│    │  (blocks, index)│  │
│  │ + shards) │    │→ chunks)  │    └─────────────────┘  │
│  └───────────┘    └───────────┘                         │
│                                                         │
│  Read Path:                                             │
│  ┌──────────────┐  ┌──────────┐  ┌──────────────────┐  │
│  │Query Frontend│─▶│  Querier │─▶│  Store Gateway   │  │
│  │(split+cache) │  │(in-mem + │  │  (object storage │  │
│  └──────────────┘  │ storage) │  │   index cache)   │  │
│                    └──────────┘  └──────────────────┘  │
│                                                         │
│  Background:                                            │
│  ┌──────────┐    ┌──────────────┐                       │
│  │Compactor │    │    Ruler     │                       │
│  │(merges   │    │(recording   │                       │
│  │ blocks)  │    │ rules+alerts│                       │
│  └──────────┘    └──────────────┘                       │
└─────────────────────────────────────────────────────────┘
```

### Components

| Component | Role |
|-----------|------|
| **Distributor** | Receives remote_write, validates, hashes series to ingesters |
| **Ingester** | Buffers data in WAL + memory, periodically flushes blocks to object storage |
| **Querier** | Executes PromQL by fetching from ingesters + store gateway |
| **Query Frontend** | Splits long-range queries, caches, parallelizes |
| **Store Gateway** | Serves data from object storage blocks with index caching |
| **Compactor** | Merges 2h blocks into larger ones (24h, 48h); applies retention |
| **Ruler** | Evaluates recording rules and alerting rules on schedule |

---

## Configuring Prometheus to Write to Mimir

```yaml
# prometheus.yml
global:
  scrape_interval: 15s

remote_write:
  - url: http://mimir:9009/api/v1/push
    # For multi-tenant: add X-Scope-OrgID header
    headers:
      X-Scope-OrgID: team-platform
    queue_config:
      max_samples_per_send: 10000
      batch_send_deadline: 5s
```

### Alloy Writing to Mimir
```river
prometheus.remote_write "mimir" {
  endpoint {
    url = "http://mimir:9009/api/v1/push"
    headers = {
      "X-Scope-OrgID" = "default",
    }
  }
}
```

---

## Mimir Configuration (Monolithic)

```yaml
# mimir-config.yaml
multitenancy_enabled: false   # set true for multi-tenant

server:
  http_listen_port: 9009
  grpc_listen_port: 9095

common:
  storage:
    backend: filesystem        # use s3 in production
    filesystem:
      dir: /data/mimir

blocks_storage:
  backend: filesystem
  filesystem:
    dir: /data/mimir/blocks
  tsdb:
    dir: /data/mimir/tsdb
    retention_period: 13w      # ~3 months

ingester:
  ring:
    kvstore:
      store: inmemory
    replication_factor: 1      # set 3 in production

distributor:
  ring:
    kvstore:
      store: inmemory

limits:
  ingestion_rate: 30000        # samples/sec per tenant
  max_global_series_per_user: 1500000
  compactor_blocks_retention_period: 1y
```

---

## Prometheus Metrics Types

| Type | Description | Example |
|------|-------------|---------|
| **Counter** | Always increases (resets on restart) | `http_requests_total` |
| **Gauge** | Can go up or down | `memory_usage_bytes` |
| **Histogram** | Samples in configurable buckets + sum + count | `request_duration_seconds_bucket` |
| **Summary** | Pre-computed quantiles + sum + count | `rpc_duration_seconds{quantile="0.99"}` |

### Naming Convention
```
# Pattern: namespace_subsystem_name_unit
http_request_duration_seconds_bucket
process_cpu_seconds_total
node_memory_MemAvailable_bytes

# Suffixes:
_total     → counters
_seconds   → time durations
_bytes     → sizes
_ratio     → 0.0-1.0 values
_info      → metadata gauge (always 1)
```

---

## Exposing Metrics (Python Example)

```python
from prometheus_client import Counter, Histogram, Gauge, start_http_server
import time

# Define metrics
REQUEST_COUNT = Counter(
    'http_requests_total',
    'Total HTTP requests',
    ['method', 'endpoint', 'status_code']
)

REQUEST_LATENCY = Histogram(
    'http_request_duration_seconds',
    'HTTP request latency',
    ['method', 'endpoint'],
    buckets=[0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5]
)

ACTIVE_CONNECTIONS = Gauge(
    'http_active_connections',
    'Currently active HTTP connections'
)

# Use in FastAPI middleware
@app.middleware("http")
async def metrics_middleware(request, call_next):
    start = time.time()
    ACTIVE_CONNECTIONS.inc()
    try:
        response = await call_next(request)
        REQUEST_COUNT.labels(
            method=request.method,
            endpoint=request.url.path,
            status_code=response.status_code
        ).inc()
        return response
    finally:
        REQUEST_LATENCY.labels(
            method=request.method,
            endpoint=request.url.path
        ).observe(time.time() - start)
        ACTIVE_CONNECTIONS.dec()

# Expose /metrics endpoint
start_http_server(8000)
```

---

## Recording Rules

Pre-compute expensive queries to improve dashboard performance:

```yaml
# recording-rules.yaml
groups:
  - name: api_metrics
    interval: 1m
    rules:
      # Pre-compute error rate per service
      - record: job:http_error_rate:rate5m
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m])) by (job)
          /
          sum(rate(http_requests_total[5m])) by (job)

      # Pre-compute P99 latency per service
      - record: job:http_request_duration_p99:rate5m
        expr: |
          histogram_quantile(0.99,
            sum(rate(http_request_duration_seconds_bucket[5m])) by (job, le)
          )
```

---

## Cardinality Management

High cardinality is the #1 production issue with Prometheus/Mimir:

```bash
# Find high cardinality metrics
GET /api/v1/cardinality/label_names
GET /api/v1/cardinality/label_values?label_name=user_id

# Signs of cardinality problems:
# - Ingester memory growing unboundedly
# - Query timeouts on dashboards
# - "too many active series" errors
```

**Solutions:**
- Never use user IDs, request IDs, or timestamps as labels
- Use histograms instead of per-request metrics
- Apply `metric_relabel_configs` to drop high-cardinality labels before ingestion

---

## Multi-Tenancy

```yaml
# Enable in config
multitenancy_enabled: true

# Tenant header on every write/read request
curl -H "X-Scope-OrgID: team-payments" http://mimir:9009/api/v1/push
curl -H "X-Scope-OrgID: team-payments" http://mimir:9009/prometheus/api/v1/query
```

Each tenant gets isolated storage, separate limits, and independent query execution.

---

## Next Steps

→ `06_OPENTELEMETRY.md` — Instrumenting applications with OpenTelemetry
→ `08_PROMQL.md` — Full PromQL query language reference
