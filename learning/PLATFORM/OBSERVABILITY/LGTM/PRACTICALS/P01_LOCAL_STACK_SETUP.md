# P01 — Spin Up a Full Local LGTM Stack

## Objective
Stand up a complete local LGTM observability stack using Docker Compose and verify all components are working end-to-end.

## Prerequisites
- Docker Desktop installed and running
- `curl` available
- ~4 GB free RAM
- ~2 GB free disk

## Estimated Time: 45–60 minutes

---

## Step 1: Create the Project Structure

```bash
mkdir lgtm-local && cd lgtm-local
mkdir -p config/grafana/provisioning/{datasources,dashboards}
mkdir -p config/grafana/dashboards
mkdir -p config/alloy
```

---

## Step 2: Create Component Configs

### `config/loki.yaml`
```yaml
auth_enabled: false
server:
  http_listen_port: 3100
  grpc_listen_port: 9096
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
ruler:
  alertmanager_url: http://localhost:9093
limits_config:
  allow_structured_metadata: true
  volume_enabled: true
```

### `config/tempo.yaml`
```yaml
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
  flush_check_period: 10s
  max_block_duration: 5m
compactor:
  compaction:
    block_retention: 1h   # short for local dev
storage:
  trace:
    backend: local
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
  defaults:
    metrics_generator:
      processors: [service-graphs, span-metrics]
      generate_native_histograms: both
```



### `config/mimir.yaml`
```yaml
multitenancy_enabled: false
server:
  http_listen_port: 9009
  grpc_listen_port: 9095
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
    retention_period: 1d   # short for local dev
ingester:
  ring:
    kvstore:
      store: inmemory
    replication_factor: 1
distributor:
  ring:
    kvstore:
      store: inmemory
limits:
  ingestion_rate: 30000
```



### `config/alloy/config.alloy`
```river
// Receive OTLP from applications
otelcol.receiver.otlp "default" {
  grpc { endpoint = "0.0.0.0:4317" }
  http { endpoint = "0.0.0.0:4318" }
  output {
    metrics = [otelcol.processor.batch.default.input]
    logs    = [otelcol.processor.batch.default.input]
    traces  = [otelcol.processor.batch.default.input]
  }
}

otelcol.processor.batch "default" {
  output {
    metrics = [otelcol.exporter.prometheus.mimir.input]
    logs    = [otelcol.exporter.loki.default.input]
    traces  = [otelcol.exporter.otlp.tempo.input]
  }
}

// Export traces to Tempo
otelcol.exporter.otlp "tempo" {
  client {
    endpoint = "tempo:4317"
    tls { insecure = true }
  }
}

// Export logs to Loki
otelcol.exporter.loki "default" {
  forward_to = [loki.write.default.receiver]
}

loki.write "default" {
  endpoint {
    url = "http://loki:3100/loki/api/v1/push"
  }
}

// Export metrics to Mimir
otelcol.exporter.prometheus "mimir" {
  forward_to = [prometheus.remote_write.mimir.receiver]
}

prometheus.remote_write "mimir" {
  endpoint {
    url = "http://mimir:9009/api/v1/push"
  }
}

// Scrape Alloy's own metrics
prometheus.scrape "alloy_self" {
  targets = [{"__address__" = "localhost:12345"}]
  forward_to = [prometheus.remote_write.mimir.receiver]
}

// Collect Docker container logs
discovery.docker "containers" {
  host = "unix:///var/run/docker.sock"
}

loki.source.docker "containers" {
  host       = "unix:///var/run/docker.sock"
  targets    = discovery.docker.containers.targets
  forward_to = [loki.write.default.receiver]
  labels     = {"source" = "docker"}
}
```

### `config/grafana/provisioning/datasources/datasources.yaml`
```yaml
apiVersion: 1
datasources:
  - name: Loki
    type: loki
    uid: loki
    url: http://loki:3100
    access: proxy
    jsonData:
      derivedFields:
        - name: TraceID
          matcherRegex: '"traceID":"(\w+)"'
          url: '$${__value.raw}'
          datasourceUid: tempo

  - name: Tempo
    type: tempo
    uid: tempo
    url: http://tempo:3200
    access: proxy
    jsonData:
      tracesToLogsV2:
        datasourceUid: loki
        filterByTraceID: true
        filterBySpanID: false
      serviceMap:
        datasourceUid: mimir
      nodeGraph:
        enabled: true

  - name: Mimir
    type: prometheus
    uid: mimir
    url: http://mimir:9009/prometheus
    access: proxy
    isDefault: true
```

### `config/grafana/provisioning/dashboards/dashboards.yaml`
```yaml
apiVersion: 1
providers:
  - name: default
    type: file
    options:
      path: /var/lib/grafana/dashboards
```

---

## Step 3: Create docker-compose.yml

```yaml
# docker-compose.yml
version: "3.9"
networks:
  lgtm:
    driver: bridge
volumes:
  grafana_data:
  loki_data:
  tempo_data:
  mimir_data:

services:
  loki:
    image: grafana/loki:3.0.0
    container_name: loki
    ports: ["3100:3100"]
    command: -config.file=/etc/loki/config.yaml
    volumes:
      - ./config/loki.yaml:/etc/loki/config.yaml
      - loki_data:/loki
    networks: [lgtm]
    healthcheck:
      test: ["CMD-SHELL", "wget -q --spider http://localhost:3100/ready || exit 1"]
      interval: 10s
      retries: 5

  tempo:
    image: grafana/tempo:2.5.0
    container_name: tempo
    ports:
      - "3200:3200"
      - "4317:4317"
      - "4318:4318"
    command: -config.file=/etc/tempo/config.yaml
    volumes:
      - ./config/tempo.yaml:/etc/tempo/config.yaml
      - tempo_data:/var/tempo
    networks: [lgtm]

  mimir:
    image: grafana/mimir:2.13.0
    container_name: mimir
    ports: ["9009:9009"]
    command:
      - --config.file=/etc/mimir/config.yaml
      - --target=all,alertmanager
    volumes:
      - ./config/mimir.yaml:/etc/mimir/config.yaml
      - mimir_data:/data/mimir
    networks: [lgtm]

  alloy:
    image: grafana/alloy:v1.2.0
    container_name: alloy
    ports:
      - "12345:12345"
      - "4327:4317"   # map to 4327 since tempo uses 4317 on host
      - "4328:4318"
    command:
      - run
      - /etc/alloy/config.alloy
      - --server.http.listen-addr=0.0.0.0:12345
    volumes:
      - ./config/alloy/config.alloy:/etc/alloy/config.alloy
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks: [lgtm]
    depends_on: [loki, tempo, mimir]

  grafana:
    image: grafana/grafana:11.0.0
    container_name: grafana
    ports: ["3000:3000"]
    environment:
      - GF_AUTH_ANONYMOUS_ENABLED=true
      - GF_AUTH_ANONYMOUS_ORG_ROLE=Admin
      - GF_AUTH_DISABLE_LOGIN_FORM=true
      - GF_FEATURE_TOGGLES_ENABLE=traceqlEditor
    volumes:
      - grafana_data:/var/lib/grafana
      - ./config/grafana/provisioning:/etc/grafana/provisioning
      - ./config/grafana/dashboards:/var/lib/grafana/dashboards
    networks: [lgtm]
    depends_on:
      loki:
        condition: service_healthy
```

---

## Step 4: Start and Verify

```bash
# Start all services
docker compose up -d

# Watch logs until all are healthy
docker compose logs -f

# Health checks
curl -s http://localhost:3100/ready      # Loki → ready
curl -s http://localhost:3200/ready      # Tempo → ready
curl -s http://localhost:9009/ready      # Mimir → ready
curl -s http://localhost:12345/-/ready   # Alloy → ready
```

---

## Step 5: Send Test Data

### Send a test log to Loki
```bash
curl -X POST http://localhost:3100/loki/api/v1/push \
  -H "Content-Type: application/json" \
  -d '{
    "streams": [{
      "stream": {"app": "test-app", "env": "local"},
      "values": [["'"$(date +%s%N)"'", "Hello from LGTM lab! level=info msg=test_event"]]
    }]
  }'
```

### Send a test trace to Tempo (via OTLP HTTP)
```bash
curl -X POST http://localhost:4318/v1/traces \
  -H "Content-Type: application/json" \
  -d '{
    "resourceSpans": [{
      "resource": {
        "attributes": [{"key": "service.name", "value": {"stringValue": "test-service"}}]
      },
      "scopeSpans": [{
        "spans": [{
          "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
          "spanId": "00f067aa0ba902b7",
          "name": "test-span",
          "kind": 2,
          "startTimeUnixNano": "'"$(date +%s%N)"'",
          "endTimeUnixNano": "'"$(( $(date +%s%N) + 1000000 ))"'",
          "status": {}
        }]
      }]
    }]
  }'
```

### Send a test metric to Mimir
```bash
cat <<EOF | curl -X POST http://localhost:9009/api/v1/push \
  --data-binary @- \
  -H 'Content-Type: application/x-protobuf' \
  -H 'X-Prometheus-Remote-Write-Version: 0.1.0'
EOF
# (Use Alloy's prometheus.scrape instead for real metrics)
```

---

## Step 6: Explore in Grafana

1. Open **http://localhost:3000**
2. **Explore** → Data source: **Loki** → Query: `{app="test-app"}`
3. **Explore** → Data source: **Tempo** → TraceQL: `{resource.service.name="test-service"}`
4. **Explore** → Data source: **Mimir** → PromQL: `up`
5. Check **Alloy UI** at http://localhost:12345

---

## Verification Checklist

- [ ] All containers running (`docker compose ps`)
- [ ] All health endpoints return "ready"
- [ ] Test log appears in Loki (Grafana Explore)
- [ ] Test trace appears in Tempo (Grafana Explore)
- [ ] Mimir returns metrics (`up` query shows results)
- [ ] Alloy UI shows active components at :12345
- [ ] Docker container logs appear in Loki automatically

---

## Cleanup

```bash
docker compose down -v   # stop + remove volumes
```

## Next Lab

→ `P02_APP_INSTRUMENTATION.md` — Instrument a real Python app with OpenTelemetry
