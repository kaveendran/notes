# P04 — Kubernetes Observability with LGTM

## Objective
Deploy observability infrastructure to a Kubernetes cluster and instrument a microservices application to send telemetry via Grafana Alloy.

## Prerequisites
- kubectl configured against a cluster (local: kind/minikube/k3s, or cloud)
- Helm 3.x installed
- `helm repo add grafana https://grafana.github.io/helm-charts && helm repo update`

## Estimated Time: 90–120 minutes

---

## Step 1: Create the Observability Namespace

```bash
kubectl create namespace observability
kubectl config set-context --current --namespace=observability
```

---

## Step 2: Deploy Loki (Simple Scalable)

```bash
# values-loki.yaml
cat > values-loki.yaml <<'EOF'
loki:
  auth_enabled: false
  commonConfig:
    replication_factor: 1
  storage:
    type: filesystem
  schemaConfig:
    configs:
      - from: "2024-01-01"
        store: tsdb
        object_store: filesystem
        schema: v13
        index:
          prefix: index_
          period: 24h

singleBinary:
  replicas: 1
  persistence:
    enabled: true
    size: 10Gi

read:
  replicas: 0
write:
  replicas: 0
backend:
  replicas: 0

gateway:
  enabled: true

monitoring:
  selfMonitoring:
    enabled: false
  serviceMonitor:
    enabled: false
EOF

helm upgrade --install loki grafana/loki \
  --namespace observability \
  --values values-loki.yaml \
  --wait
```

---

## Step 3: Deploy Tempo

```bash
cat > values-tempo.yaml <<'EOF'
tempo:
  storage:
    trace:
      backend: local
      local:
        path: /var/tempo/traces
      wal:
        path: /var/tempo/wal
  retention: 24h
  metricsGenerator:
    enabled: true
    remoteWriteUrl: "http://mimir-nginx/api/v1/push"

receiver:
  otlp:
    grpc:
      enabled: true
    http:
      enabled: true

persistence:
  enabled: true
  size: 10Gi
EOF

helm upgrade --install tempo grafana/tempo \
  --namespace observability \
  --values values-tempo.yaml \
  --wait
```

---

## Step 4: Deploy Mimir

```bash
cat > values-mimir.yaml <<'EOF'
mimir:
  structuredConfig:
    multitenancy_enabled: false
    blocks_storage:
      backend: filesystem
      filesystem:
        dir: /data/mimir/blocks
      tsdb:
        dir: /data/mimir/tsdb
    ingester:
      ring:
        replication_factor: 1
    distributor:
      ring:
        kvstore:
          store: inmemory
    ingester:
      ring:
        kvstore:
          store: inmemory

mimir-distributed:
  enabled: false

# Single binary mode for simplicity
nginx:
  enabled: true

persistence:
  enabled: true
  size: 20Gi
EOF

helm upgrade --install mimir grafana/mimir-distributed \
  --namespace observability \
  --set mimir.structuredConfig.common.storage.backend=filesystem \
  --wait
```

---

## Step 5: Deploy Grafana Alloy (DaemonSet)

Alloy runs on every node to collect logs from all pods.

```bash
# alloy-values.yaml
cat > alloy-values.yaml <<'EOF'
alloy:
  configMap:
    create: true
    content: |
      // ─── OTLP RECEIVER ──────────────────────────────────────────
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

      // ─── TEMPO ──────────────────────────────────────────────────
      otelcol.exporter.otlp "tempo" {
        client {
          endpoint = "tempo.observability.svc.cluster.local:4317"
          tls { insecure = true }
        }
      }

      // ─── LOKI ───────────────────────────────────────────────────
      otelcol.exporter.loki "default" {
        forward_to = [loki.write.default.receiver]
      }

      loki.write "default" {
        endpoint {
          url = "http://loki-gateway.observability.svc.cluster.local/loki/api/v1/push"
        }
      }

      // ─── MIMIR ──────────────────────────────────────────────────
      otelcol.exporter.prometheus "mimir" {
        forward_to = [prometheus.remote_write.mimir.receiver]
      }

      prometheus.remote_write "mimir" {
        endpoint {
          url = "http://mimir-nginx.observability.svc.cluster.local/api/v1/push"
        }
      }

      // ─── KUBERNETES POD LOGS ────────────────────────────────────
      discovery.kubernetes "pods" {
        role = "pod"
      }

      discovery.relabel "pod_logs" {
        targets = discovery.kubernetes.pods.targets
        rule {
          source_labels = ["__meta_kubernetes_pod_annotation_loki_io_scrape"]
          action        = "keep"
          regex         = "true"
        }
        rule {
          source_labels = ["__meta_kubernetes_namespace"]
          target_label  = "namespace"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_name"]
          target_label  = "pod"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_container_name"]
          target_label  = "container"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_label_app"]
          target_label  = "app"
        }
      }

      loki.source.kubernetes "pods" {
        targets    = discovery.relabel.pod_logs.output
        forward_to = [loki.write.default.receiver]
      }

      // ─── KUBERNETES METRICS ─────────────────────────────────────
      discovery.kubernetes "service_monitors" {
        role = "pod"
      }

      discovery.relabel "metrics_pods" {
        targets = discovery.kubernetes.service_monitors.targets
        rule {
          source_labels = ["__meta_kubernetes_pod_annotation_prometheus_io_scrape"]
          action        = "keep"
          regex         = "true"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_annotation_prometheus_io_port"]
          target_label  = "__address__"
          replacement   = "${1}"
          regex         = "(.+)"
          # combine pod IP with port
        }
      }

      prometheus.scrape "annotated_pods" {
        targets    = discovery.relabel.metrics_pods.output
        forward_to = [prometheus.remote_write.mimir.receiver]
      }

controller:
  type: daemonset

rbac:
  create: true

serviceAccount:
  create: true
EOF

helm upgrade --install alloy grafana/alloy \
  --namespace observability \
  --values alloy-values.yaml \
  --wait
```

---

## Step 6: Deploy Grafana

```bash
cat > values-grafana.yaml <<'EOF'
persistence:
  enabled: true
  size: 5Gi

adminPassword: admin

grafana.ini:
  feature_toggles:
    enable: traceqlEditor

datasources:
  datasources.yaml:
    apiVersion: 1
    datasources:
      - name: Loki
        type: loki
        uid: loki
        url: http://loki-gateway.observability.svc.cluster.local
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
        url: http://tempo.observability.svc.cluster.local:3200
        access: proxy
        jsonData:
          tracesToLogsV2:
            datasourceUid: loki
            filterByTraceID: true
          serviceMap:
            datasourceUid: mimir
      - name: Mimir
        type: prometheus
        uid: mimir
        url: http://mimir-nginx.observability.svc.cluster.local/prometheus
        access: proxy
        isDefault: true

dashboardProviders:
  dashboardproviders.yaml:
    apiVersion: 1
    providers:
      - name: default
        type: file
        options:
          path: /var/lib/grafana/dashboards

dashboards:
  default:
    kubernetes-cluster:
      gnetId: 15520     # Kubernetes cluster overview from grafana.com
      revision: 1
      datasource: Mimir
    loki-logs:
      gnetId: 13639     # Loki log dashboard
      revision: 1
      datasource: Loki
EOF

helm upgrade --install grafana grafana/grafana \
  --namespace observability \
  --values values-grafana.yaml \
  --wait

# Get access
kubectl port-forward svc/grafana 3000:80 -n observability &
echo "Grafana: http://localhost:3000 (admin/admin)"
```

---

## Step 7: Deploy a Sample Instrumented App

```yaml
# demo-app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-api
  namespace: default
  labels:
    app: demo-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-api
  template:
    metadata:
      labels:
        app: demo-api
      annotations:
        loki.io/scrape: "true"                  # enables Alloy log collection
        prometheus.io/scrape: "true"            # enables Alloy metric collection
        prometheus.io/port: "8080"
        prometheus.io/path: "/metrics"
    spec:
      containers:
        - name: demo-api
          image: your-registry/demo-api:latest  # from P02
          ports:
            - containerPort: 8080
          env:
            - name: OTLP_ENDPOINT
              value: "http://alloy.observability.svc.cluster.local:4317"
            - name: OTEL_SERVICE_NAME
              value: "demo-api"
            - name: DEPLOYMENT_ENV
              value: "kubernetes"
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 256Mi
---
apiVersion: v1
kind: Service
metadata:
  name: demo-api
  namespace: default
spec:
  selector:
    app: demo-api
  ports:
    - port: 80
      targetPort: 8080
```

```bash
kubectl apply -f demo-app.yaml
```

---

## Step 8: Verify End-to-End

```bash
# Check all pods are running
kubectl get pods -n observability

# Check Alloy is collecting from pods
kubectl logs -n observability -l app.kubernetes.io/name=alloy --tail=50

# Port-forward the demo app and generate traffic
kubectl port-forward svc/demo-api 8080:80 &
for i in $(seq 1 30); do
  curl -s -X POST "http://localhost:8080/checkout?user_id=k8s_user&cart_total=99.99"
  sleep 1
done
```

Then in Grafana:
- Loki: `{namespace="default", pod=~"demo-api.*"} | json`
- Tempo: `{resource.service.name="demo-api"}`
- Mimir: `rate(orders_processed_total[5m])`

---

## Verification Checklist

- [ ] All observability pods Running in `observability` namespace
- [ ] Alloy DaemonSet running on all nodes
- [ ] Demo-api pods visible in Loki with `{namespace="default", app="demo-api"}`
- [ ] Traces from demo-api visible in Tempo
- [ ] Kubernetes node metrics in Mimir (if kube-prometheus-stack installed)
- [ ] Grafana dashboards imported and showing data
- [ ] Service map visible in Grafana (Tempo → nodeGraph)

## Next Lab

→ `P05_PRODUCTION_HARDENING.md` — Add TLS, object storage, retention policies
