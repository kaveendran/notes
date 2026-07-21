# 02 — Loki: Log Aggregation

## What is Loki?

Loki is a **horizontally scalable, highly available, multi-tenant log aggregation system** inspired by Prometheus. Its core design decision: **index labels only, not log content**. This makes it dramatically cheaper to operate than Elasticsearch.

> "Like Prometheus, but for logs."

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                    LOKI COMPONENTS                  │
│                                                     │
│  ┌─────────────┐    ┌──────────────┐               │
│  │  Distributor│    │   Ingester   │               │
│  │ (receives   │───▶│ (writes to   │               │
│  │  HTTP/gRPC) │    │  WAL+memory) │               │
│  └─────────────┘    └──────┬───────┘               │
│                            │ flush                 │
│                     ┌──────▼───────┐               │
│                     │ Object Store │               │
│                     │  (S3 / GCS   │               │
│                     │  / local)    │               │
│                     └──────┬───────┘               │
│                            │                       │
│  ┌─────────────┐    ┌──────▼───────┐               │
│  │   Querier   │◀───│    Index     │               │
│  │ (executes   │    │  (BoltDB /   │               │
│  │  LogQL)     │    │   TSDB)      │               │
│  └──────┬──────┘    └──────────────┘               │
│         │                                          │
│  ┌──────▼──────┐                                   │
│  │Query Frontend│                                  │
│  │(query split/ │                                  │
│  │ caching)    │                                   │
│  └─────────────┘                                   │
└─────────────────────────────────────────────────────┘
```

### Components Explained

| Component | Role |
|-----------|------|
| **Distributor** | Receives push requests (HTTP/gRPC), validates, hashes stream to ingesters |
| **Ingester** | Buffers log entries in memory + WAL, flushes chunks to object storage |
| **Querier** | Executes LogQL queries against ingesters and storage |
| **Query Frontend** | Splits large queries, caches results, parallelizes sub-queries |
| **Compactor** | Merges index files, applies retention, runs in background |
| **Ruler** | Evaluates LogQL alerting/recording rules on a schedule |

---

## Labels: The Core Concept

Labels are **key-value metadata** attached to every log stream. They are the *only* thing indexed.

```yaml
# Good labels — low cardinality, meaningful for filtering
{app="payment-service", env="production", region="us-east-1"}

# Bad labels — high cardinality, creates index explosion
{user_id="12345678"}      # ❌ millions of unique values
{request_id="abc-def"}    # ❌ every request is unique
{timestamp="2024-01-01"}  # ❌ use the actual log timestamp
```

### Label Cardinality Rule
Keep cardinality under **10,000 unique label value combinations** per tenant. Exceeding this degrades query performance drastically.

---

## Log Storage Format

Logs are stored in **compressed chunks**:
```
Stream (labels) → [chunk1][chunk2][chunk3]...
  {app="api"} → [2024-01 logs gz][2024-02 logs gz]...
```

Each chunk is a time-compressed block of log lines. Only the stream labels + index are kept in metadata; the actual content lives in object storage as `.gz` files.

---

## Ingestion Methods

### 1. Grafana Alloy (recommended)
```river
// alloy config — collect Docker container logs
loki.source.docker "containers" {
  host = "unix:///var/run/docker.sock"
  targets = discovery.docker.all.targets
  forward_to = [loki.write.default.receiver]
}

loki.write "default" {
  endpoint {
    url = "http://loki:3100/loki/api/v1/push"
  }
}
```

### 2. Promtail (legacy agent)
```yaml
# promtail-config.yaml
clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: system
    static_configs:
      - targets: [localhost]
        labels:
          job: varlogs
          __path__: /var/log/*.log
```

### 3. Docker Logging Driver
```yaml
# docker-compose.yml
services:
  myapp:
    image: myapp:latest
    logging:
      driver: loki
      options:
        loki-url: "http://localhost:3100/loki/api/v1/push"
        loki-external-labels: "app=myapp,env=production"
```

### 4. Direct HTTP Push (applications)
```python
import requests, json, time

def push_log(message: str, labels: dict):
    payload = {
        "streams": [{
            "stream": labels,
            "values": [[str(int(time.time() * 1e9)), message]]
        }]
    }
    requests.post(
        "http://loki:3100/loki/api/v1/push",
        json=payload,
        headers={"Content-Type": "application/json"}
    )
```

---

## Deployment Modes

| Mode | Use Case | Components |
|------|----------|-----------|
| **Monolithic** | Development, small teams | Single binary, all-in-one |
| **Simple Scalable** | Most production use | Read + Write + Backend paths |
| **Microservices** | Large scale, fine-grained control | Each component separate |

### Monolithic (Docker Compose)
```yaml
services:
  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"
    command: -config.file=/etc/loki/config.yaml
    volumes:
      - ./loki-config.yaml:/etc/loki/config.yaml
```

### Minimal Loki Config
```yaml
# loki-config.yaml
auth_enabled: false

server:
  http_listen_port: 3100

common:
  path_prefix: /loki
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory

schema_config:
  configs:
    - from: 2024-01-01
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h

limits_config:
  retention_period: 30d
```

---

## Key Loki APIs

```bash
# Health check
curl http://loki:3100/ready

# Push logs
POST /loki/api/v1/push

# Query logs (GET or POST)
GET /loki/api/v1/query?query={app="myapp"}&limit=100

# Query range
GET /loki/api/v1/query_range?query={app="myapp"}&start=...&end=...

# List label names
GET /loki/api/v1/labels

# List label values
GET /loki/api/v1/label/{name}/values
```

---

## Structured Logging Best Practices

Emit JSON logs — Loki's pipeline can parse and filter them:

```python
import structlog

log = structlog.get_logger()
log.info("payment_processed",
    user_id=user.id,
    amount=99.99,
    currency="USD",
    duration_ms=42
)
# outputs: {"event": "payment_processed", "user_id": "...", "amount": 99.99, ...}
```

Then in LogQL you can filter on the parsed JSON fields:
```logql
{app="payment-service"} | json | amount > 1000 | line_format "{{.user_id}} paid {{.amount}}"
```

---

## Common Pitfalls

| Pitfall | Problem | Fix |
|---------|---------|-----|
| High-cardinality labels | Index explosion, slow queries | Keep labels to ~5-10 low-cardinality fields |
| Dynamic labels | New streams per request | Use log content for dynamic data, not labels |
| No structured logging | Can't filter by fields | Use JSON or logfmt format |
| Missing timestamps | Logs arrive out of order | Ensure app emits RFC3339/Unix timestamps |
| Too many log lines | Storage costs, noise | Sample debug logs; use log levels properly |

---

## Next Steps

→ `03_GRAFANA.md` — Visualizing Loki logs in Grafana
→ `07_LOGQL.md` — Full LogQL query language reference
