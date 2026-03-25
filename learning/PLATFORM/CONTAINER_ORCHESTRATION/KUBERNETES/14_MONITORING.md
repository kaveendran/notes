# 14 — Kubernetes: Monitoring with Prometheus & Grafana

## Observability Stack

```
Apps/K8s ──metrics──► Prometheus ──query──► Grafana (dashboards)
                            │
                            └──alerts──► AlertManager ──► Slack/PagerDuty
```

---

## Install kube-prometheus-stack (All-in-one)

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set grafana.adminPassword=admin123 \
  --set prometheus.prometheusSpec.retention=15d \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.storageClassName=fast-ssd \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=50Gi
```

What gets installed:
- **Prometheus** — metrics collection & storage
- **Grafana** — dashboards (pre-built K8s dashboards included)
- **AlertManager** — alert routing
- **node-exporter** — node metrics (DaemonSet)
- **kube-state-metrics** — K8s object metrics
- **Prometheus Operator** — manages Prometheus via CRDs

---

## Access Dashboards

```bash
# Grafana
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
# Open: http://localhost:3000 (admin / admin123)

# Prometheus
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
# Open: http://localhost:9090
```

---

## Instrumenting Your App

### Add Prometheus metrics to your app (Python)

```python
from prometheus_client import Counter, Histogram, start_http_server

REQUEST_COUNT = Counter('http_requests_total', 'Total HTTP requests', ['method', 'endpoint'])
REQUEST_DURATION = Histogram('http_request_duration_seconds', 'HTTP request duration')

@app.route('/api/users')
def get_users():
    with REQUEST_DURATION.time():
        REQUEST_COUNT.labels(method='GET', endpoint='/api/users').inc()
        return users

# Expose metrics endpoint
start_http_server(8080)  # /metrics endpoint
```

### ServiceMonitor (tells Prometheus to scrape your app)

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: myapp-monitor
  namespace: production
  labels:
    release: monitoring    # Must match Prometheus selector
spec:
  selector:
    matchLabels:
      app: myapp
  endpoints:
    - port: metrics
      path: /metrics
      interval: 30s
```

---

## Key Metrics to Monitor

### Node metrics (node-exporter)
```promql
# CPU usage
100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory usage
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100

# Disk usage
(1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100
```

### Pod metrics (container)
```promql
# Container CPU usage
rate(container_cpu_usage_seconds_total{container!=""}[5m]) * 100

# Container memory usage
container_memory_working_set_bytes{container!=""}

# Pod restarts
increase(kube_pod_container_status_restarts_total[1h])
```

### Deployment metrics (kube-state-metrics)
```promql
# Replicas not ready
kube_deployment_status_replicas_unavailable > 0

# Pods not running
kube_pod_status_phase{phase!="Running"} > 0
```

---

## Alerting Rules

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: myapp-alerts
  namespace: monitoring
  labels:
    release: monitoring
spec:
  groups:
    - name: myapp
      rules:
        - alert: HighCPUUsage
          expr: |
            (sum(rate(container_cpu_usage_seconds_total{namespace="production"}[5m]))
             / sum(kube_node_status_capacity{resource="cpu"})) * 100 > 80
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "High CPU usage in production"
            description: "CPU usage is {{ $value }}%"

        - alert: PodCrashLooping
          expr: |
            rate(kube_pod_container_status_restarts_total[15m]) * 60 * 15 > 0
          for: 0m
          labels:
            severity: critical
          annotations:
            summary: "Pod is crash looping"
            description: "Pod {{ $labels.pod }} is restarting frequently"

        - alert: DeploymentReplicasMismatch
          expr: |
            kube_deployment_spec_replicas != kube_deployment_status_available_replicas
          for: 15m
          labels:
            severity: warning
          annotations:
            summary: "Deployment replicas mismatch"
```

---

## AlertManager Configuration

```yaml
# alertmanager.yaml
global:
  slack_api_url: 'https://hooks.slack.com/services/xxx'

route:
  group_by: ['alertname', 'namespace']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  receiver: 'slack-notifications'
  routes:
    - match:
        severity: critical
      receiver: 'pagerduty'

receivers:
  - name: 'slack-notifications'
    slack_configs:
      - channel: '#alerts'
        text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'

  - name: 'pagerduty'
    pagerduty_configs:
      - service_key: 'your-pagerduty-key'
```

---

## Logging: Loki Stack

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm install loki grafana/loki-stack \
  --namespace monitoring \
  --set grafana.enabled=false \
  --set promtail.enabled=true
```

Access logs in Grafana via Loki datasource with LogQL:
```logql
{namespace="production", app="api"} |= "ERROR"
{job="myapp"} | json | status_code >= 500
```

---

## Next Steps
→ `15_CICD.md` — CI/CD pipeline integration with Kubernetes
