# 13 — Kubernetes: StatefulSets & Databases

## Why Not Deployments for Databases?

| Feature | Deployment | StatefulSet |
|---------|-----------|-------------|
| Pod names | Random (pod-xyz123) | Stable (pod-0, pod-1) |
| Pod hostname | Random | Stable DNS |
| Start order | Parallel | Sequential (0, 1, 2...) |
| Delete order | Random | Reverse (2, 1, 0) |
| Storage | Shared or ephemeral | Each pod gets own PVC |
| Network identity | Unstable | Stable |

---

## StatefulSet Manifest

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres-headless   # Must reference headless service
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:15
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: postgres-secret
                  key: password
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
          livenessProbe:
            exec:
              command: ["pg_isready", "-U", "postgres"]
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            exec:
              command: ["pg_isready", "-U", "postgres"]
            initialDelaySeconds: 5
            periodSeconds: 5
  volumeClaimTemplates:             # Each pod gets its own PVC!
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: fast-ssd
        resources:
          requests:
            storage: 20Gi
---
# Headless service for stable DNS
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
spec:
  clusterIP: None      # Headless!
  selector:
    app: postgres
  ports:
    - port: 5432
---
# Regular service for reads (optional)
apiVersion: v1
kind: Service
metadata:
  name: postgres
spec:
  selector:
    app: postgres
  ports:
    - port: 5432
```

---

## Stable DNS for StatefulSet Pods

With serviceName: `postgres-headless`:

```
postgres-0.postgres-headless.default.svc.cluster.local
postgres-1.postgres-headless.default.svc.cluster.local
postgres-2.postgres-headless.default.svc.cluster.local
```

This allows:
- Primary (postgres-0) to have a known stable address
- Replicas to connect to the primary by name
- Cluster members to discover each other

---

## StatefulSet Lifecycle

```bash
# Deploy (starts sequentially: 0 → 1 → 2)
kubectl apply -f statefulset.yaml

# Watch rollout
kubectl rollout status statefulset/postgres

# List pods (notice stable names)
kubectl get pods -l app=postgres
# postgres-0   Running
# postgres-1   Running
# postgres-2   Running

# Each pod has its own PVC
kubectl get pvc
# data-postgres-0  Bound
# data-postgres-1  Bound
# data-postgres-2  Bound

# Scale up (postgres-3 is added)
kubectl scale statefulset postgres --replicas=4

# Scale down (postgres-3 removed first)
kubectl scale statefulset postgres --replicas=2
```

---

## Real-World: PostgreSQL HA with Patroni (via Helm)

```bash
# Install Bitnami PostgreSQL HA
helm install postgres bitnami/postgresql-ha \
  --set postgresql.password=secretpass \
  --set postgresql.repmgrPassword=repmgrpass \
  --set persistence.size=20Gi \
  -n production
```

---

## Real-World: Redis Cluster

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis
spec:
  serviceName: redis-headless
  replicas: 6      # 3 masters + 3 replicas
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:7-alpine
          command:
            - redis-server
            - --cluster-enabled yes
            - --cluster-config-file /data/nodes.conf
          ports:
            - containerPort: 6379
            - containerPort: 16379
          volumeMounts:
            - name: data
              mountPath: /data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 5Gi
```

---

## Update Strategy

```yaml
spec:
  updateStrategy:
    type: RollingUpdate       # RollingUpdate | OnDelete
    rollingUpdate:
      partition: 0            # Only update pods with ordinal >= partition
                              # partition: 2 → only updates pod-2 and above
                              # useful for canary updates on StatefulSets
```

### Canary update pattern
```bash
# Update only pod-2 (highest ordinal) first
kubectl patch statefulset postgres \
  -p '{"spec":{"updateStrategy":{"rollingUpdate":{"partition":2}}}}'

kubectl set image statefulset/postgres postgres=postgres:16

# Verify pod-2 is healthy
kubectl exec postgres-2 -- psql -U postgres -c 'SELECT version();'

# Roll out to rest
kubectl patch statefulset postgres \
  -p '{"spec":{"updateStrategy":{"rollingUpdate":{"partition":0}}}}'
```

---

## Commands

```bash
kubectl get statefulsets
kubectl get sts          # short form
kubectl describe sts postgres
kubectl rollout status sts/postgres
kubectl rollout history sts/postgres
kubectl rollout undo sts/postgres
kubectl delete sts postgres    # Does NOT delete PVCs (data safe)
```

---

## Next Steps
→ `14_MONITORING.md` — Prometheus, Grafana, and alerting
