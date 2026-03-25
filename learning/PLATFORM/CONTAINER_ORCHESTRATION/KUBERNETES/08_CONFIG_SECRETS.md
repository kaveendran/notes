# 08 — Kubernetes: ConfigMaps & Secrets

## ConfigMap

Stores **non-sensitive** configuration as key-value pairs.

### Create ConfigMap

```bash
# From literal values
kubectl create configmap app-config \
  --from-literal=LOG_LEVEL=info \
  --from-literal=MAX_CONNECTIONS=100 \
  --from-literal=DB_HOST=postgres

# From env file
kubectl create configmap app-config --from-env-file=.env

# From file(s)
kubectl create configmap nginx-config --from-file=nginx.conf
kubectl create configmap configs --from-file=./config-dir/
```

### ConfigMap Manifest

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  LOG_LEVEL: "info"
  MAX_CONNECTIONS: "100"
  DB_HOST: "postgres"
  config.json: |              # Multi-line value (file content)
    {
      "feature_flags": {
        "dark_mode": true,
        "beta_ui": false
      }
    }
  nginx.conf: |
    server {
      listen 80;
      location / { proxy_pass http://backend; }
    }
```

### Use ConfigMap in Pod

```yaml
spec:
  containers:
    - name: app
      # Option 1: Load ALL keys as environment variables
      envFrom:
        - configMapRef:
            name: app-config

      # Option 2: Load specific keys
      env:
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: LOG_LEVEL

      # Option 3: Mount as files
      volumeMounts:
        - name: config-volume
          mountPath: /etc/config

  volumes:
    - name: config-volume
      configMap:
        name: app-config
        # Optional: select specific keys
        items:
          - key: config.json
            path: app-config.json
          - key: nginx.conf
            path: nginx/nginx.conf
```

---

## Secrets

Stores **sensitive data** — encoded as base64 (not encrypted by default in etcd without additional config).

> K8s Secrets are base64-encoded, NOT encrypted. For real encryption:
> - Enable **Encryption at Rest** (EncryptionConfig)
> - Use **Vault** or **AWS Secrets Manager** via CSI driver

### Create Secret

```bash
# From literals
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password='S3cur3P@ss!'

# From files
kubectl create secret generic tls-secret \
  --from-file=tls.crt=./cert.crt \
  --from-file=tls.key=./cert.key

# TLS secret (special type)
kubectl create secret tls my-tls \
  --cert=tls.crt \
  --key=tls.key
```

### Secret Manifest

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque              # Opaque | kubernetes.io/tls | kubernetes.io/dockerconfigjson
stringData:               # Auto base64-encoded
  username: admin
  password: "S3cur3P@ss!"
# OR use data: with base64 values
# data:
#   username: YWRtaW4=     (echo -n admin | base64)
#   password: UzNjdXIzUEBzcyE=
```

### Use Secret in Pod

```yaml
spec:
  containers:
    - name: app
      # As environment variables
      env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: password

      # Load all keys
      envFrom:
        - secretRef:
            name: db-secret

      # As files (recommended for credentials)
      volumeMounts:
        - name: secret-volume
          mountPath: /run/secrets
          readOnly: true

  volumes:
    - name: secret-volume
      secret:
        secretName: db-secret
        defaultMode: 0400   # Read-only by owner
```

---

## Secret for Private Registry

```bash
kubectl create secret docker-registry regcred \
  --docker-server=my-registry.example.com \
  --docker-username=myuser \
  --docker-password=mypassword \
  --docker-email=me@example.com
```

```yaml
spec:
  imagePullSecrets:
    - name: regcred
  containers:
    - name: app
      image: my-registry.example.com/myapp:v1.0
```

---

## External Secrets (Production Pattern)

Use **External Secrets Operator** to sync from AWS Secrets Manager, HashiCorp Vault, etc.:

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-credentials
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secretsmanager
    kind: ClusterSecretStore
  target:
    name: db-secret
  data:
    - secretKey: password
      remoteRef:
        key: prod/db/credentials
        property: password
```

---

## Commands

```bash
# ConfigMap
kubectl get configmap
kubectl get cm                          # short
kubectl describe cm app-config
kubectl edit cm app-config             # Live edit (pods need restart)

# Secret
kubectl get secrets
kubectl describe secret db-secret      # Shows keys but NOT values
kubectl get secret db-secret -o jsonpath='{.data.password}' | base64 -d

# Delete
kubectl delete cm app-config
kubectl delete secret db-secret
```

---

## Next Steps
→ `09_NAMESPACES_RBAC.md` — Multi-tenancy and security
