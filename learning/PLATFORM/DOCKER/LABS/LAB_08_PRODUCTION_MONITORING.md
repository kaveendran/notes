# Lab 08 — Production Monitoring Stack

Parent: [[00_LAB_INDEX]]
Prev: [[LAB_07_MULTI_PLATFORM_BUILD]]
Next: [[LAB_09_DEBUGGING_CONTAINERS]]

---

## What You'll Build

Complete observability stack for Docker containers:
- **Prometheus**: metrics collection
- **Grafana**: dashboards
- **cAdvisor**: container resource metrics (CPU, memory, network, disk)
- **Node Exporter**: host-level metrics
- **Alertmanager**: alert routing (optional)

All running in Docker Compose, monitoring themselves and any other containers on the host.

---

## Architecture

```
Docker Host
  ├── cAdvisor (:8090)         → scrapes container metrics from /sys/fs/cgroup
  ├── Node Exporter (:9100)    → scrapes host metrics from /proc, /sys
  ├── Prometheus (:9090)       → pulls metrics from cAdvisor + Node Exporter
  ├── Grafana (:3000)          → queries Prometheus, renders dashboards
  └── Your app containers      → optionally expose /metrics endpoint
```

---

## Project Structure

```bash
mkdir -p docker-lab-08/{prometheus,grafana/{provisioning/{datasources,dashboards},dashboards}} && cd docker-lab-08
```

---

## Prometheus Config

`prometheus/prometheus.yml`:
```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s
  external_labels:
    environment: 'lab'

scrape_configs:
  # Prometheus itself
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # Container metrics from cAdvisor
  - job_name: 'cadvisor'
    scrape_interval: 10s
    static_configs:
      - targets: ['cadvisor:8080']

  # Host metrics from node-exporter
  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']

  # Docker daemon metrics (if enabled in daemon.json)
  - job_name: 'docker'
    static_configs:
      - targets: ['host.docker.internal:9323']

  # Your application (if it exposes /metrics)
  - job_name: 'myapp'
    static_configs:
      - targets: ['web:8000']
    metrics_path: /metrics
    scrape_interval: 30s
```

---

## Grafana Provisioning

`grafana/provisioning/datasources/prometheus.yml`:
```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false
```

`grafana/provisioning/dashboards/dashboard.yml`:
```yaml
apiVersion: 1

providers:
  - name: Default
    type: file
    options:
      path: /etc/grafana/dashboards
```

---

## Docker Compose

`compose.yaml`:
```yaml
name: monitoring

services:
  # ---- Metrics Collection ----
  prometheus:
    image: prom/prometheus:v2.51.0
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--storage.tsdb.retention.time=7d'
      - '--web.enable-lifecycle'         # reload config via API
      - '--web.enable-admin-api'
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus-data:/prometheus
    networks:
      - monitoring
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:9090/-/healthy"]
      interval: 30s
      timeout: 10s
      retries: 3

  # ---- Container Metrics ----
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:v0.49.1
    ports:
      - "8090:8080"
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
      - /dev/disk/:/dev/disk:ro
    devices:
      - /dev/kmsg
    privileged: true
    networks:
      - monitoring
    restart: unless-stopped

  # ---- Host Metrics ----
  node-exporter:
    image: prom/node-exporter:v1.7.0
    command:
      - '--path.rootfs=/host'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/host:ro,rslave
    network_mode: host    # needs host network for accurate NIC metrics
    restart: unless-stopped

  # ---- Visualization ----
  grafana:
    image: grafana/grafana:10.4.0
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_USER: admin
      GF_SECURITY_ADMIN_PASSWORD: grafana
      GF_USERS_ALLOW_SIGN_UP: "false"
      GF_FEATURE_TOGGLES_ENABLE: "publicDashboards"
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - ./grafana/dashboards:/etc/grafana/dashboards:ro
      - grafana-data:/var/lib/grafana
    networks:
      - monitoring
    depends_on:
      prometheus:
        condition: service_healthy
    restart: unless-stopped

  # ---- Your App (being monitored) ----
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    networks:
      - monitoring
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
    restart: unless-stopped

networks:
  monitoring:
    driver: bridge

volumes:
  prometheus-data:
  grafana-data:
```

---

## Expose Metrics from Your App (FastAPI)

For Python apps using `prometheus-fastapi-instrumentator`:

```python
from fastapi import FastAPI
from prometheus_fastapi_instrumentator import Instrumentator

app = FastAPI()
Instrumentator().instrument(app).expose(app)  # exposes /metrics

@app.get("/health")
def health():
    return {"status": "healthy"}
```

```
requirements.txt additions:
prometheus-fastapi-instrumentator==6.1.0
```

---

## Run and Explore

```bash
docker compose up -d

# Wait for everything to start
docker compose ps

# Access UIs
echo "Prometheus: http://localhost:9090"
echo "Grafana:    http://localhost:3000 (admin/grafana)"
echo "cAdvisor:   http://localhost:8090"
echo "node-exp:   http://localhost:9100/metrics"

# Check targets in Prometheus
curl http://localhost:9090/api/v1/targets | python3 -m json.tool | grep health

# Query metrics manually
curl 'http://localhost:9090/api/v1/query?query=container_memory_usage_bytes' \
  | python3 -m json.tool | head -30
```

---

## Key Prometheus Queries

```promql
# Container CPU usage (% of total cores)
rate(container_cpu_usage_seconds_total{name!=""}[5m]) * 100

# Container memory usage (bytes)
container_memory_usage_bytes{name!=""}

# Container network I/O
rate(container_network_receive_bytes_total[5m])
rate(container_network_transmit_bytes_total[5m])

# Container restarts
changes(container_start_time_seconds{name!=""}[1h])

# Host memory available
node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes * 100

# Host disk usage
(node_filesystem_size_bytes - node_filesystem_free_bytes) / node_filesystem_size_bytes * 100

# OOM kills
increase(container_oom_events_total[1h])
```

---

## Grafana Dashboard Setup

1. Open `http://localhost:3000` → login `admin/grafana`
2. Datasources → already configured (Prometheus)
3. Dashboards → Import → Enter ID:
   - `193` — Docker Host & Container Overview (popular community dashboard)
   - `1860` — Node Exporter Full
   - `14282` — Docker Containers for Prometheus

Or create your own panel:
- Panel type: Time series
- Query: `container_memory_usage_bytes{name=~".+"}`
- Legend: `{{name}}`

---

## Reload Prometheus Config Without Restart

```bash
# Edit prometheus.yml to add a new scrape target, then:
curl -X POST http://localhost:9090/-/reload

# Verify reload
docker compose logs prometheus | grep "Completed loading of configuration file"
```

---

## Alerting (Optional)

```yaml
# prometheus/alert.rules.yml
groups:
  - name: containers
    rules:
      - alert: ContainerHighMemory
        expr: container_memory_usage_bytes{name!=""} > 400 * 1024 * 1024
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Container {{ $labels.name }} memory > 400MB"
          description: "Memory: {{ humanize $value }}"

      - alert: ContainerRestarting
        expr: changes(container_start_time_seconds{name!=""}[30m]) > 2
        labels:
          severity: critical
        annotations:
          summary: "Container {{ $labels.name }} restarted 3+ times in 30m"
```

---

## Verification Checklist

- [ ] Prometheus `http://localhost:9090/targets` shows all 3 targets as `UP`
- [ ] cAdvisor shows container metrics at `http://localhost:8090`
- [ ] Grafana dashboard shows real container metrics
- [ ] `container_memory_usage_bytes` query returns data in Prometheus
- [ ] `docker stats` numbers roughly match Prometheus metrics
- [ ] Reload config: add a new scrape target, POST to /-/reload, verify it appears

→ [[LAB_09_DEBUGGING_CONTAINERS]]
