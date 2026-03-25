# P11 — Monitoring Stack: Prometheus + Grafana

## Goal
Deploy full monitoring stack, explore metrics, create dashboards, and set up alerts.

---

## Step 1: Install kube-prometheus-stack

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

kubectl create namespace monitoring

helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set grafana.adminPassword=admin123 \
  --set prometheus.prometheusSpec.retention=1d

# Wait for all pods
kubectl get pods -n monitoring -w
```

---

## Step 2: Access Grafana

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80

# Open: http://localhost:3000
# Login: admin / admin123
```

Navigate to:
- `Dashboards → Kubernetes → Compute Resources → Cluster`
- `Dashboards → Kubernetes → Networking`
- `Dashboards → Node Exporter → Full`

---

## Step 3: Access Prometheus

```bash
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
# Open: http://localhost:9090
```

Try these queries:
```promql
# All running pods
count(kube_pod_status_phase{phase="Running"})

# CPU usage by pod
rate(container_cpu_usage_seconds_total{container!=""}[5m])

# Memory usage
container_memory_working_set_bytes{container!=""}

# Nodes ready
kube_node_status_condition{condition="Ready",status="true"}
```

---

## Step 4: Deploy an instrumented app

```yaml
# instrumented-app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sample-app
  namespace: default
spec:
  replicas: 2
  selector:
    matchLabels:
      app: sample-app
  template:
    metadata:
      labels:
        app: sample-app
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8080"
        prometheus.io/path: "/metrics"
    spec:
      containers:
        - name: app
          image: prom/prometheus   # Has /metrics endpoint
          ports:
            - containerPort: 9090
              name: metrics
---
apiVersion: v1
kind: Service
metadata:
  name: sample-app
spec:
  selector:
    app: sample-app
  ports:
    - name: metrics
      port: 9090
      targetPort: 9090
```

---

## Step 5: Create a ServiceMonitor

```yaml
# servicemonitor.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: sample-app-monitor
  namespace: monitoring
  labels:
    release: monitoring
spec:
  namespaceSelector:
    matchNames:
      - default
  selector:
    matchLabels:
      app: sample-app
  endpoints:
    - port: metrics
      path: /metrics
      interval: 15s
```

```bash
kubectl apply -f servicemonitor.yaml

# After ~2min, check Prometheus targets
# http://localhost:9090/targets → should show sample-app
```

---

## Step 6: Create an alert rule

```yaml
# alert-rules.yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: demo-alerts
  namespace: monitoring
  labels:
    release: monitoring
    prometheus: kube-prometheus
    role: alert-rules
spec:
  groups:
    - name: demo
      rules:
        - alert: HighPodCount
          expr: count(kube_pod_status_phase{phase="Running"}) > 20
          for: 1m
          labels:
            severity: warning
          annotations:
            summary: "High pod count"
            description: "More than 20 pods running"

        - alert: NodeHighCPU
          expr: |
            (1 - avg by(node)(rate(node_cpu_seconds_total{mode="idle"}[5m]))) * 100 > 80
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "High CPU on node {{ $labels.node }}"
```

```bash
kubectl apply -f alert-rules.yaml

# Check in Prometheus UI: Status → Rules
# http://localhost:9090/rules
```

---

## Step 7: Access AlertManager

```bash
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-alertmanager 9093:9093
# Open: http://localhost:9093
```

---

## Step 8: Create Grafana Dashboard

1. Open Grafana → `+` → `Dashboard` → `Add Visualization`
2. Data source: `Prometheus`
3. Query:
   ```promql
   count by (namespace) (kube_pod_status_phase{phase="Running"})
   ```
4. Set visualization: `Bar gauge`
5. Title: "Running Pods by Namespace"
6. Save dashboard

---

## Cleanup

```bash
helm uninstall monitoring -n monitoring
kubectl delete namespace monitoring
kubectl delete deployment sample-app
kubectl delete service sample-app
```

---

## Checkpoint
- [ ] Prometheus scraping cluster metrics
- [ ] Grafana dashboards showing pod/node data
- [ ] ServiceMonitor pointing to custom app
- [ ] Alert rule created and visible in Prometheus
- [ ] Created a custom Grafana panel
