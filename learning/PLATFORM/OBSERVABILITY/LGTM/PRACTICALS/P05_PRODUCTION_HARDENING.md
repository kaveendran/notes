# P05 — Production Hardening & Scaling

## Objective
Harden a local or Kubernetes LGTM deployment with: S3 object storage, retention policies, multi-tenancy, TLS, cardinality controls, and meta-monitoring.

## Prerequisites
- P01 or P04 LGTM stack running
- AWS account (or MinIO for local S3 emulation)
- Basic understanding of Kubernetes/Docker Compose

## Estimated Time: 2–3 hours

---

## Part 1: S3 Object Storage (Replace Filesystem)

### Option A: AWS S3

Create three buckets:
```bash
aws s3 mb s3://company-loki-chunks --region us-east-1
aws s3 mb s3://company-tempo-traces --region us-east-1
aws s3 mb s3://company-mimir-blocks --region us-east-1

# Apply lifecycle policy (auto-expire old data)
cat > lifecycle.json <<'EOF'
{
  "Rules": [{
    "ID": "expire-old-data",
    "Status": "Enabled",
    "Filter": {},
    "Expiration": {"Days": 365}
  }]
}
EOF
aws s3api put-bucket-lifecycle-configuration \
  --bucket company-loki-chunks \
  --lifecycle-configuration file://lifecycle.json
```

### Option B: MinIO (local S3 emulation)

```yaml
# Add to docker-compose.yml
minio:
  image: minio/minio:latest
  container_name: minio
  ports:
    - "9000:9000"
    - "9001:9001"   # MinIO console
  environment:
    MINIO_ROOT_USER: minioadmin
    MINIO_ROOT_PASSWORD: minioadmin
  command: server /data --console-address ":9001"
  volumes:
    - minio_data:/data
  networks: [lgtm]

# Create buckets (after starting minio)
mc alias set local http://localhost:9000 minioadmin minioadmin
mc mb local/loki-chunks local/tempo-traces local/mimir-blocks
```

---

### Update Loki Config for S3
```yaml
# loki-production.yaml
auth_enabled: true  # enable multi-tenancy

common:
  storage:
    s3:
      endpoint: s3.amazonaws.com        # or minio:9000 for MinIO
      region: us-east-1
      bucketnames: company-loki-chunks
      access_key_id: ${AWS_ACCESS_KEY_ID}
      secret_access_key: ${AWS_SECRET_ACCESS_KEY}
      insecure: false                   # true for MinIO
      s3forcepathstyle: false           # true for MinIO

schema_config:
  configs:
    - from: 2024-01-01
      store: tsdb
      object_store: s3
      schema: v13
      index:
        prefix: loki_index_
        period: 24h

compactor:
  working_directory: /loki/compactor
  compaction_interval: 10m
  delete_request_store: s3
  retention_enabled: true

limits_config:
  retention_period: 30d
```

### Update Mimir Config for S3
```yaml
# mimir-production.yaml
multitenancy_enabled: true

common:
  storage:
    backend: s3
    s3:
      endpoint: s3.amazonaws.com
      region: us-east-1
      bucket_name: company-mimir-blocks
      access_key_id: ${AWS_ACCESS_KEY_ID}
      secret_access_key: ${AWS_SECRET_ACCESS_KEY}

blocks_storage:
  s3:
    bucket_name: company-mimir-blocks

limits:
  compactor_blocks_retention_period: 1y
```

---

## Part 2: Retention Policies

### Loki Per-Tenant Retention
```yaml
# runtime-config.yaml
overrides:
  # Development team: 7 days
  team-dev:
    retention_period: 168h
    ingestion_rate_mb: 10

  # Production team: 90 days
  team-prod:
    retention_period: 2160h
    ingestion_rate_mb: 100

  # Compliance team: 1 year
  team-compliance:
    retention_period: 8760h
    ingestion_rate_mb: 50
```

```yaml
# loki.yaml - reference runtime config
runtime_config:
  file: /etc/loki/runtime-config.yaml
  period: 10s  # reload interval
```

---

## Part 3: TLS / HTTPS

### Nginx Reverse Proxy with TLS (Docker Compose)

```nginx
# config/nginx/nginx.conf
events {}
http {
  upstream grafana   { server grafana:3000; }
  upstream loki      { server loki:3100; }
  upstream mimir     { server mimir:9009; }

  server {
    listen 443 ssl;
    server_name grafana.company.internal;

    ssl_certificate     /etc/ssl/certs/grafana.crt;
    ssl_certificate_key /etc/ssl/private/grafana.key;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers         HIGH:!aNULL:!MD5;

    location / {
      proxy_pass http://grafana;
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto https;
    }
  }

  # Loki write endpoint (for agents)
  server {
    listen 3100 ssl;
    ssl_certificate     /etc/ssl/certs/loki.crt;
    ssl_certificate_key /etc/ssl/private/loki.key;

    # Require auth header for writes
    location /loki/api/v1/push {
      if ($http_x_scope_orgid = "") {
        return 401 "Missing X-Scope-OrgID header";
      }
      proxy_pass http://loki;
    }
  }
}
```

### Kubernetes: cert-manager + Ingress
```bash
# Install cert-manager
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace \
  --set installCRDs=true

# Create ClusterIssuer (Let's Encrypt)
kubectl apply -f - <<'EOF'
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: ops@company.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
      - http01:
          ingress:
            class: nginx
EOF

# Grafana Ingress with TLS
kubectl apply -f - <<'EOF'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: grafana
  namespace: observability
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
    - hosts: [grafana.company.com]
      secretName: grafana-tls
  rules:
    - host: grafana.company.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: grafana
                port:
                  number: 80
EOF
```

---

## Part 4: Cardinality Controls

### Drop High-Cardinality Labels in Alloy
```river
// alloy-config.alloy — relabeling rules

prometheus.relabel "drop_high_cardinality" {
  forward_to = [prometheus.remote_write.mimir.receiver]

  // Drop metrics with no value to production alerting
  rule {
    source_labels = ["__name__"]
    regex         = "go_gc_duration_seconds.*|go_memstats_gc_sys_bytes"
    action        = "drop"
  }

  // Drop label with unbounded values
  rule {
    regex  = "request_id|user_id|session_id|pod_template_hash"
    action = "labeldrop"
  }

  // Normalize env values
  rule {
    source_labels = ["environment"]
    target_label  = "env"
    regex         = "(prod|production)"
    replacement   = "production"
  }
}
```

### Mimir Ingestion Limits
```yaml
# mimir.yaml - protect against cardinality explosions
limits:
  # Per-tenant limits
  ingestion_rate: 50000              # samples/sec
  ingestion_burst_size: 100000
  max_global_series_per_user: 2000000
  max_global_series_per_metric: 50000   # catches bad labeling per metric
  max_label_names_per_series: 30
  max_label_value_length: 1024
  max_metadata_length: 1024

  # Cardinality query protection
  max_fetched_series_per_query: 100000
  max_fetched_chunks_per_query: 2000000
```

---

## Part 5: Meta-Monitoring (Monitor the Stack Itself)

### Alloy scrapes all LGTM components
```river
// meta-monitoring.alloy

prometheus.scrape "loki_self" {
  targets = [{"__address__" = "loki:3100", "component" = "loki"}]
  forward_to = [prometheus.remote_write.mimir.receiver]
  job_name = "loki"
}

prometheus.scrape "tempo_self" {
  targets = [{"__address__" = "tempo:3200", "component" = "tempo"}]
  forward_to = [prometheus.remote_write.mimir.receiver]
  job_name = "tempo"
}

prometheus.scrape "mimir_self" {
  targets = [{"__address__" = "mimir:9009", "component" = "mimir"}]
  forward_to = [prometheus.remote_write.mimir.receiver]
  job_name = "mimir"
}
```

### Alerting Rules for Stack Health
```yaml
# meta-alerting-rules.yaml
groups:
  - name: observability-stack-health
    rules:

      # Loki ingestion dropping
      - alert: LokiIngestionDropped
        expr: sum(rate(loki_discarded_samples_total[5m])) > 0
        for: 2m
        labels:
          severity: critical
          team: platform
        annotations:
          summary: Loki is dropping log samples
          description: "{{ $value }} samples/sec being discarded. Check rate limits."

      # Mimir ingester WAL replay taking too long
      - alert: MimirIngesterUnhealthy
        expr: cortex_ring_members{name="ingester", state!="ACTIVE"} > 0
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: Mimir ingester not in ACTIVE state

      # Alloy dropped spans
      - alert: AlloyTracesDropped
        expr: increase(otelcol_exporter_send_failed_spans_ratio_total[5m]) > 0
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: Alloy is failing to export spans to Tempo

      # Storage nearly full (local filesystem mode)
      - alert: ObservabilityStorageHigh
        expr: |
          (
            node_filesystem_size_bytes{mountpoint="/var/tempo"} -
            node_filesystem_avail_bytes{mountpoint="/var/tempo"}
          ) / node_filesystem_size_bytes{mountpoint="/var/tempo"} > 0.85
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: Tempo storage > 85% full
```

---

## Part 6: Grafana Authentication (OIDC)

```ini
# grafana.ini
[server]
root_url = https://grafana.company.com

[auth]
disable_login_form = false

[auth.generic_oauth]
enabled = true
name = Company SSO
client_id = ${GRAFANA_CLIENT_ID}
client_secret = ${GRAFANA_CLIENT_SECRET}
scopes = openid profile email groups
auth_url = https://sso.company.com/auth
token_url = https://sso.company.com/token
api_url = https://sso.company.com/userinfo
role_attribute_path = |
  contains(groups[*], 'grafana-admin') && 'Admin' ||
  contains(groups[*], 'grafana-editor') && 'Editor' ||
  'Viewer'
allow_sign_up = true

[users]
auto_assign_org = true
auto_assign_org_role = Viewer
```

---

## Final Production Checklist

```
Storage
  [x] S3/GCS backend configured (not filesystem)
  [x] Lifecycle policies on S3 buckets (match retention periods)
  [x] Separate buckets per component

Retention
  [x] Loki: per-tenant retention via runtime-config.yaml
  [x] Mimir: compactor retention per tenant
  [x] Tempo: block_retention set (cost driver)

Security
  [x] TLS on all external endpoints
  [x] OIDC/SSO configured for Grafana
  [x] Multi-tenancy enabled (Loki + Mimir)
  [x] No secrets in config files (env vars or K8s secrets)

Performance
  [x] Cardinality limit labels dropped at Alloy
  [x] Recording rules for top 10 most-used queries
  [x] Query cache enabled (Loki/Mimir query frontend)
  [x] Ingestion rate limits set per tenant

High Availability
  [x] Replication factor = 3 for ingesters
  [x] Multiple Grafana replicas
  [x] PodDisruptionBudgets set

Operations
  [x] Meta-monitoring (LGTM stack monitors itself)
  [x] Alerts for ingestion errors, storage full, component down
  [x] Runbooks linked from alert annotations
  [x] Backup of Grafana SQLite/PostgreSQL database
```

## Congratulations — Stack is Production-Ready!

→ Review `12_PRODUCTION.md` for the full patterns reference
→ Review `ALTERNATIVES.md` to evaluate when to migrate or supplement
