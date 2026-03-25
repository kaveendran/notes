# P07 — Helm Charts

## Goal
Deploy apps with community Helm charts, then create your own chart from scratch.

---

## Part A: Using Community Charts

### 1. Setup
```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add stable https://charts.helm.sh/stable
helm repo update
```

### 2. Deploy PostgreSQL
```bash
# Look at available values
helm show values bitnami/postgresql | head -50

# Install with custom values
helm install my-postgres bitnami/postgresql \
  --set auth.postgresPassword=secret123 \
  --set primary.persistence.size=2Gi \
  --namespace storage \
  --create-namespace

# Check status
helm list -n storage
kubectl get pods -n storage

# Connect to it
kubectl run pg-client --image=postgres:15 --rm -it \
  --env="PGPASSWORD=secret123" \
  -- psql -h my-postgres-postgresql.storage.svc.cluster.local \
          -U postgres -d postgres
```

### 3. Upgrade
```bash
helm upgrade my-postgres bitnami/postgresql \
  --set auth.postgresPassword=secret123 \
  --set primary.persistence.size=5Gi \
  -n storage

helm history my-postgres -n storage
```

### 4. Rollback
```bash
helm rollback my-postgres 1 -n storage
```

### 5. Uninstall
```bash
helm uninstall my-postgres -n storage
# Note: PVCs remain (data safe) - delete manually if needed
kubectl delete pvc -l app.kubernetes.io/name=postgresql -n storage
```

---

## Part B: Create Your Own Chart

### 1. Scaffold
```bash
helm create myapp
cd myapp
ls -la
```

### 2. Customize `values.yaml`
```yaml
# values.yaml
replicaCount: 2

image:
  repository: nginx
  tag: "1.25-alpine"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: false

resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    cpu: 200m
    memory: 128Mi

config:
  logLevel: info
  maxConnections: "100"
```

### 3. Edit `templates/deployment.yaml` (trim the auto-generated one)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "myapp.fullname" . }}
  labels:
    {{- include "myapp.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "myapp.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "myapp.selectorLabels" . | nindent 8 }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - containerPort: 80
          env:
            - name: LOG_LEVEL
              value: {{ .Values.config.logLevel | quote }}
            - name: MAX_CONNECTIONS
              value: {{ .Values.config.maxConnections | quote }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

### 4. Lint and template
```bash
helm lint .

# Render templates (dry-run)
helm template myapp-release . --values values.yaml

# Dry-run install
helm install myapp-release . --dry-run --debug
```

### 5. Install
```bash
helm install myapp-release . -n default

helm list
kubectl get pods -l app.kubernetes.io/name=myapp
```

### 6. Override values at install
```bash
helm install myapp-prod . \
  --set replicaCount=5 \
  --set image.tag=1.24-alpine \
  --set config.logLevel=warn \
  -n production \
  --create-namespace
```

### 7. Create values files per environment
```bash
# values.staging.yaml
replicaCount: 1
config:
  logLevel: debug

# values.production.yaml
replicaCount: 5
config:
  logLevel: warn
resources:
  requests:
    cpu: 200m
    memory: 256Mi

helm install myapp . -f values.yaml -f values.production.yaml
```

### 8. Package and share
```bash
helm package .
# Creates: myapp-0.1.0.tgz

helm install myapp-from-pkg ./myapp-0.1.0.tgz
```

---

## Checkpoint
- [ ] Installed community chart (PostgreSQL)
- [ ] Upgraded and rolled back Helm release
- [ ] Created own chart with template variables
- [ ] Overrode values at install time
- [ ] Rendered templates locally for review
