# 12 — Production Patterns & Hardening

## Production Readiness Checklist

```
Storage & Retention
  [ ] Object storage backend (S3/GCS) configured
  [ ] Retention policies set (logs, traces, metrics)
  [ ] Backup strategy for Grafana database

Security
  [ ] Authentication enabled (Grafana, Loki, Mimir multi-tenancy)
  [ ] TLS/HTTPS on all endpoints
  [ ] Secrets managed via Vault/Kubernetes secrets (not plain env vars)
  [ ] Network policies restricting access between components

Performance
  [ ] Label cardinality controlled (<10k unique combinations)
  [ ] Query caching enabled (Loki/Mimir query frontend)
  [ ] Recording rules for expensive queries
  [ ] Alloy batch processing configured

High Availability
  [ ] Replication factor ≥ 3 for ingesters
  [ ] Multiple Grafana replicas behind load balancer
  [ ] Consistent hashing ring for ingester HA

Operations
  [ ] Alerts on the observability stack itself (meta-monitoring)
  [ ] Runbooks documented
  [ ] SLOs defined
  [ ] Capacity planning in place
```

---

## Object Storage in Production

### S3 Backend (Loki, Tempo, Mimir)
```yaml
# loki-production.yaml
storage_config:
  aws:
    s3: s3://us-east-1/my-loki-chunks
    s3forcepathstyle: false

  boltdb_shipper:
    shared_store: s3

schema_config:
  configs:
    - from: 2024-01-01
      store: tsdb
      object_store: s3
      schema: v13
      index:
        prefix: loki_index_
        period: 24h
```

### IAM Policy for S3
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject", "s3:PutObject", "s3:DeleteObject",
        "s3:ListBucket", "s3:GetBucketLocation"
      ],
      "Resource": [
        "arn:aws:s3:::my-loki-bucket",
        "arn:aws:s3:::my-loki-bucket/*"
      ]
    }
  ]
}
```

---

## Retention Policies

### Loki Retention
```yaml
# loki-config.yaml
limits_config:
  retention_period: 30d   # global default

# Per-tenant retention via provisioning:
# tenant "frontend-team" keeps 7 days
# tenant "compliance" keeps 1 year
runtime_config:
  file: /etc/loki/runtime-config.yaml

# runtime-config.yaml
overrides:
  frontend-team:
    retention_period: 168h    # 7 days
  compliance:
    retention_period: 8760h   # 1 year
```

### Mimir Retention
```yaml
limits:
  compactor_blocks_retention_period: 1y  # global default

# Per-tenant:
overrides:
  staging:
    compactor_blocks_retention_period: 7d
  production:
    compactor_blocks_retention_period: 90d
```

### Tempo Retention
```yaml
compactor:
  compaction:
    block_retention: 336h  # 14 days (cost driver — traces are large)
```

---

## High Availability

### Ingester Ring (Loki/Mimir/Tempo)
```yaml
# replication_factor: 3 means 3 ingesters hold each chunk
# Quorum writes: need 2/3 to succeed (tolerates 1 failure)
# Quorum reads: read from 2/3 and merge

ingester:
  ring:
    kvstore:
      store: consul      # or etcd, memberlist for K8s
    replication_factor: 3
    heartbeat_period: 5s
    heartbeat_timeout: 1m
```

### Loki in Simple Scalable Mode (K8s)
```
loki-write-0, loki-write-1, loki-write-2    (3 write replicas)
loki-read-0, loki-read-1                    (2 read replicas)
loki-backend-0                              (1 compactor/ruler)
```

---

## Cardinality Management

High cardinality is the most common production performance issue.

### Detection
```promql
# Top metrics by series count (in Mimir)
topk(10, count({__name__=~".+"}) by (__name__))

# Find label with most unique values
count by (label_name) (
  count({__name__="http_requests_total"}) by (label_name)
)
```

### Prevention Rules
```yaml
# Alloy: drop high-cardinality labels before ingestion
prometheus.relabel "drop_high_cardinality" {
  forward_to = [prometheus.remote_write.mimir.receiver]

  rule {
    source_labels = ["__name__"]
    action        = "drop"
    regex         = "go_memstats.*"   # drop noisy internal metrics
  }
  rule {
    regex  = "request_id|user_id|session_id"
    action = "labeldrop"              # drop high-cardinality labels
  }
}
```

---

## Authentication & Multi-Tenancy

### Grafana Authentication (OIDC)
```ini
# grafana.ini
[auth.generic_oauth]
enabled = true
name = Okta
client_id = ${GRAFANA_CLIENT_ID}
client_secret = ${GRAFANA_CLIENT_SECRET}
scopes = openid profile email groups
auth_url = https://company.okta.com/oauth2/v1/authorize
token_url = https://company.okta.com/oauth2/v1/token
api_url = https://company.okta.com/oauth2/v1/userinfo
role_attribute_path = contains(groups[*], 'grafana-admin') && 'Admin' || 'Viewer'
```

### Loki Multi-Tenancy
```yaml
# loki-config.yaml
auth_enabled: true

# Each tenant sends logs with header:
# X-Scope-OrgID: team-payments

# Alloy per-tenant routing:
loki.write "payments_team" {
  endpoint {
    url = "http://loki:3100/loki/api/v1/push"
    tenant_id = "team-payments"
  }
}
```

---

## TLS Configuration

```yaml
# Grafana behind TLS termination (nginx)
server {
  listen 443 ssl;
  ssl_certificate /etc/ssl/grafana.crt;
  ssl_certificate_key /etc/ssl/grafana.key;
  ssl_protocols TLSv1.2 TLSv1.3;

  location / {
    proxy_pass http://grafana:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
  }
}
```

---

## Meta-Monitoring (Monitoring Your Observability Stack)

Monitor Loki, Tempo, and Mimir themselves:

```yaml
# Alloy scrapes the LGTM components
prometheus.scrape "loki_metrics" {
  targets = [{"__address__" = "loki:3100"}]
  metrics_path = "/metrics"
  forward_to = [prometheus.remote_write.mimir.receiver]
}

prometheus.scrape "tempo_metrics" {
  targets = [{"__address__" = "tempo:3200"}]
  forward_to = [prometheus.remote_write.mimir.receiver]
}
```

### Key Alerts for the Stack Itself
```promql
# Loki ingestion errors
increase(loki_ingester_ingestion_rate_bytes_total[5m]) == 0 and up{job="loki"} == 1

# Mimir ingester behind
cortex_ingester_inflight_push_requests > 1000

# Tempo receiver errors
increase(tempo_distributor_push_duration_seconds_count{status="error"}[5m]) > 0

# Alloy dropping data
increase(otelcol_exporter_send_failed_spans_ratio_total[5m]) > 0
```

---

## Query Performance Optimization

### Loki Query Tips
```logql
# Bad: full scan of all streams
{job=~".*"} |= "error"

# Good: narrow stream selector first
{app="payment-service", env="production"} | json | level="error"

# Use chunk cache (reduces object storage reads)
# chunk_store_config:
#   chunk_cache_config:
#     memcached:
#       expiration: 1h
```

### Mimir Recording Rules
```yaml
# Pre-compute expensive aggregations
groups:
  - name: precomputed
    interval: 1m
    rules:
      - record: :http_request_duration_seconds:p99_5m
        expr: |
          histogram_quantile(0.99,
            sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service)
          )
```

---

## Cost Optimization

| Lever | Savings | Risk |
|-------|---------|------|
| Reduce log verbosity (no DEBUG in prod) | 30-70% log storage | Missing debug info |
| Increase scrape interval (30s vs 15s) | 50% metric storage | Lower resolution |
| Aggressive trace sampling (1% vs 10%) | 90% trace storage | Miss rare errors |
| Shorter retention for non-critical data | Proportional to days cut | Compliance issues |
| Drop unused metrics at collection time | 10-40% depending on stack | Dashboards break |
| Use Grafana Cloud free tier for dev/staging | 100% (if within limits) | Vendor lock-in |

---

## Next Steps

→ `PRACTICALS/P05_PRODUCTION_HARDENING.md` — Hands-on production setup
→ `ALTERNATIVES.md` — How LGTM compares to other stacks in production scenarios
