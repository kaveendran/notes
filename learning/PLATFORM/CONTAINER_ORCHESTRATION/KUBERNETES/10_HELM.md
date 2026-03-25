# 10 — Kubernetes: Helm — Package Manager

## What is Helm?

Helm is the **package manager for Kubernetes** — like apt/brew but for K8s applications.

```
Without Helm: 10+ YAML files, manual versioning, complex upgrades
With Helm:    helm install myapp ./mychart --set image.tag=v2.0
```

---

## Core Concepts

| Term | Description |
|------|-------------|
| **Chart** | A package of K8s manifests (like a deb/rpm package) |
| **Release** | A deployed instance of a chart |
| **Repository** | Collection of charts (like apt/npm registry) |
| **Values** | Configuration that customizes a chart |

---

## Install Helm

```bash
# Linux/macOS
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# macOS
brew install helm

# Windows
choco install kubernetes-helm
```

---

## Using Pre-built Charts

```bash
# Add a chart repository
helm repo add stable https://charts.helm.sh/stable
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

# Update repos
helm repo update

# Search for charts
helm search repo postgres
helm search repo nginx

# Show chart info
helm show chart bitnami/postgresql
helm show values bitnami/postgresql

# Install a chart
helm install my-postgres bitnami/postgresql \
  --namespace production \
  --set auth.postgresPassword=secretpass \
  --set primary.persistence.size=20Gi

# Install with values file
helm install my-postgres bitnami/postgresql \
  -f values.yaml \
  -n production

# List releases
helm list -n production
helm list -A  # all namespaces

# Upgrade
helm upgrade my-postgres bitnami/postgresql \
  --set auth.postgresPassword=newpass \
  -n production

# Rollback
helm rollback my-postgres 1  # rollback to revision 1
helm history my-postgres     # see all revisions

# Uninstall
helm uninstall my-postgres -n production
```

---

## Creating Your Own Chart

```bash
# Scaffold a new chart
helm create myapp

# Structure created:
# myapp/
# ├── Chart.yaml          # Chart metadata
# ├── values.yaml         # Default values
# ├── templates/          # K8s manifests with templating
# │   ├── deployment.yaml
# │   ├── service.yaml
# │   ├── ingress.yaml
# │   ├── hpa.yaml
# │   ├── serviceaccount.yaml
# │   ├── _helpers.tpl    # Template helpers (functions)
# │   └── NOTES.txt       # Post-install notes
# └── charts/             # Sub-chart dependencies
```

### Chart.yaml

```yaml
apiVersion: v2
name: myapp
description: My application Helm chart
type: application
version: 1.2.0          # Chart version
appVersion: "2.5.1"     # Application version
```

### values.yaml

```yaml
replicaCount: 2

image:
  repository: myregistry.example.com/myapp
  tag: "2.5.1"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: true
  host: myapp.example.com
  tls: true

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 256Mi

env:
  LOG_LEVEL: info
  DB_HOST: postgres

secrets:
  enabled: true
  dbPassword: ""   # Set at deploy time, not stored in chart
```

### templates/deployment.yaml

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
            - containerPort: {{ .Values.service.targetPort | default 3000 }}
          env:
            {{- range $key, $val := .Values.env }}
            - name: {{ $key }}
              value: {{ $val | quote }}
            {{- end }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

---

## Helm Template Functions

```yaml
# String operations
{{ .Values.name | upper }}
{{ .Values.name | lower }}
{{ .Values.name | quote }}
{{ .Values.name | trimAll " " }}

# Conditionals
{{- if .Values.ingress.enabled }}
# ingress resource here
{{- end }}

{{- if eq .Values.service.type "LoadBalancer" }}
# ...
{{- end }}

# Loops
{{- range .Values.env }}
- name: {{ .name }}
  value: {{ .value }}
{{- end }}

# Defaults
{{ .Values.replicas | default 1 }}

# Include helper
{{ include "myapp.fullname" . }}
```

---

## Multiple Values Files

```bash
# Base values
values.yaml

# Environment overrides
values.production.yaml
values.staging.yaml

# Deploy with override
helm install myapp ./myapp \
  -f values.yaml \
  -f values.production.yaml \
  --set image.tag=v2.1.0
```

---

## Lint & Debug

```bash
# Lint chart for errors
helm lint ./myapp

# Render templates without installing
helm template myapp ./myapp -f values.yaml

# Dry run
helm install myapp ./myapp --dry-run

# Debug with verbose output
helm install myapp ./myapp --debug
```

---

## Next Steps
→ `11_INGRESS.md` — HTTP routing, TLS, and Ingress controllers
