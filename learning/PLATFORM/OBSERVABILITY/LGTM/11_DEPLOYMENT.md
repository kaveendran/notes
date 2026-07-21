# 11 — Deployment: Docker Compose & Kubernetes

## Overview

| Environment | Method | Use Case |
|------------|--------|----------|
| Local development | Docker Compose | Fast setup, learning, testing |
| Small production | Docker Compose | Single-server, small teams |
| Production | Kubernetes + Helm | Scalability, HA, GitOps |
| Managed | Grafana Cloud | Zero ops, pay-per-use |

---

## Docker Compose: Minimal LGTM Stack

```yaml
# docker-compose.yml
version: "3.9"

networks:
  observability:
    driver: bridge

volumes:
  grafana_data:
  loki_data:
  tempo_data:
  mimir_data:

services:

  # ─── LOKI ──────────────────────────────────────────────────
  loki:
    image: grafana/loki:latest
    container_name: loki
    ports:
      - "3100:3100"
    command: -config.file=/etc/loki/config.yaml
    volumes:
      - ./config/loki.yaml:/etc/loki/config.yaml
      - loki_data:/loki
    networks: [observability]
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost:3100/ready"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ─── TEMPO ─────────────────────────────────────────────────
  tempo:
    image: grafana/tempo:latest
    container_name: tempo
    ports:
      - "3200:3200"   # Tempo HTTP
      - "4317:4317"   # OTLP gRPC
      - "4318:4318"   # OTLP HTTP
    command: -config.file=/etc/tempo/config.yaml
    volumes:
      - ./config/tempo.yaml:/etc/tempo/config.yaml
      - tempo_data:/var/tempo
    networks: [observability]

  # ─── MIMIR ─────────────────────────────────────────────────
  mimir:
    image: grafana/mimir:latest
    container_name: mimir
    ports:
      - "9009:9009"
    command:
      - --config.file=/etc/mimir/config.yaml
      - --target=all,alertmanager
    volumes:
      - ./config/mimir.yaml:/etc/mimir/config.yaml
      - mimir_data:/data/mimir
    networks: [observability]

  # ─── GRAFANA ───────────────────────────────────────────────
  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      - GF_AUTH_ANONYMOUS_ENABLED=true
      - GF_AUTH_ANONYMOUS_ORG_ROLE=Admin
      - GF_AUTH_DISABLE_LOGIN_FORM=true
    volumes:
      - grafana_data:/var/lib/grafana
      - ./config/grafana/provisioning:/etc/grafana/provisioning
      - ./config/grafana/dashboards:/var/lib/grafana/dashboards
    networks: [observability]
    depends_on:
      loki:
        condition: service_healthy

  # ─── ALLOY (collector) ─────────────────────────────────────
  alloy:
    image: grafana/alloy:latest
    container_name: alloy
    ports:
      - "12345:12345"  # Alloy UI
      - "4327:4317"    # OTLP gRPC (host → alloy)
      - "4328:4318"    # OTLP HTTP (host → alloy)
    command:
      - run
      - /etc/alloy/config.alloy
      - --server.http.listen-addr=0.0.0.0:12345
    volumes:
      - ./config/alloy/config.alloy:/etc/alloy/config.alloy
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks: [observability]
    depends_on: [loki, tempo, mimir]
```

---

## Config Directory Structure

```
observability/
├── docker-compose.yml
├── config/
│   ├── loki.yaml
│   ├── tempo.yaml
│   ├── mimir.yaml
│   ├── alloy/
│   │   └── config.alloy
│   └── grafana/
│       ├── provisioning/
│       │   ├── datasources/
│       │   │   ├── loki.yaml
│       │   │   ├── tempo.yaml
│       │   │   └── mimir.yaml
│       │   └── dashboards/
│       │       └── dashboards.yaml
│       └── dashboards/
│           └── overview.json
```

---

## Loki Config (minimal)
```yaml
# config/loki.yaml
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

## Tempo Config (minimal)
```yaml
# config/tempo.yaml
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
ingester:
  trace_idle_period: 10s
  max_block_duration: 5m
compactor:
  compaction:
    block_retention: 336h
storage:
  trace:
    backend: local
    local:
      path: /var/tempo/traces
    wal:
      path: /var/tempo/wal
```

## Mimir Config (minimal)
```yaml
# config/mimir.yaml
multitenancy_enabled: false
server:
  http_listen_port: 9009
common:
  storage:
    backend: filesystem
    filesystem:
      dir: /data/mimir
blocks_storage:
  backend: filesystem
  filesystem:
    dir: /data/mimir/blocks
  tsdb:
    dir: /data/mimir/tsdb
    retention_period: 13w
ingester:
  ring:
    kvstore:
      store: inmemory
    replication_factor: 1
distributor:
  ring:
    kvstore:
      store: inmemory
```

---

## Kubernetes Deployment (Helm)

### Prerequisites
```bash
# Add Grafana Helm repository
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

### Deploy Loki (Simple Scalable mode)
```bash
# values-loki.yaml
cat > values-loki.yaml <<EOF
loki:
  auth_enabled: false
  commonConfig:
    replication_factor: 1
  storage:
    type: s3
    s3:
      endpoint: s3.amazonaws.com
      region: us-east-1
      bucketnames: my-loki-bucket
      access_key_id: ${AWS_ACCESS_KEY_ID}
      secret_access_key: ${AWS_SECRET_ACCESS_KEY}

singleBinary:
  replicas: 1

read:
  replicas: 0
write:
  replicas: 0
backend:
  replicas: 0
EOF

helm upgrade --install loki grafana/loki \
  --namespace observability --create-namespace \
  -f values-loki.yaml
```

### Deploy Tempo
```bash
helm upgrade --install tempo grafana/tempo-distributed \
  --namespace observability \
  --set storage.trace.backend=s3 \
  --set "storage.trace.s3.bucket=my-tempo-bucket" \
  --set "storage.trace.s3.region=us-east-1"
```

### Deploy Mimir
```bash
helm upgrade --install mimir grafana/mimir-distributed \
  --namespace observability \
  --set mimir.structuredConfig.common.storage.backend=s3 \
  --set "mimir.structuredConfig.blocks_storage.s3.bucket_name=my-mimir-bucket"
```

### Deploy Grafana
```bash
cat > values-grafana.yaml <<EOF
persistence:
  enabled: true
  size: 10Gi

datasources:
  datasources.yaml:
    apiVersion: 1
    datasources:
      - name: Loki
        type: loki
        url: http://loki-gateway.observability.svc.cluster.local
        access: proxy
      - name: Tempo
        type: tempo
        url: http://tempo-query-frontend.observability.svc.cluster.local:3200
        access: proxy
      - name: Mimir
        type: prometheus
        url: http://mimir-nginx.observability.svc.cluster.local/prometheus
        access: proxy
        isDefault: true
EOF

helm upgrade --install grafana grafana/grafana \
  --namespace observability \
  -f values-grafana.yaml
```

### Deploy Alloy (for collection)
```bash
helm upgrade --install alloy grafana/alloy \
  --namespace observability \
  --set-file alloy.configMap.content=./config/alloy/k8s-config.alloy
```

---

## Kube-Prometheus-Stack (All-in-One)

For quick Kubernetes setup including Prometheus, Grafana, and alerting:

```bash
helm upgrade --install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  --set prometheus.prometheusSpec.remoteWrite[0].url=http://mimir:9009/api/v1/push \
  --set grafana.enabled=true \
  --set alertmanager.enabled=true
```

---

## Quick Start Command

```bash
# Start everything
docker compose up -d

# Check health
docker compose ps
curl http://localhost:3100/ready  # Loki
curl http://localhost:3200/ready  # Tempo
curl http://localhost:9009/ready  # Mimir

# Open UIs
# Grafana: http://localhost:3000
# Alloy:   http://localhost:12345
# Mimir:   http://localhost:9009/prometheus

# Tail logs
docker compose logs -f alloy

# Stop everything
docker compose down -v  # -v to remove volumes
```

---

## Next Steps

→ `12_PRODUCTION.md` — Hardening, retention, scaling
→ `PRACTICALS/P01_LOCAL_STACK_SETUP.md` — Hands-on lab
