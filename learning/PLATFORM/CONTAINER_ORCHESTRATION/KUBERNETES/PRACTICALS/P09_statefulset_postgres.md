# P09 — StatefulSet with PostgreSQL

## Goal
Deploy a 3-node PostgreSQL cluster using StatefulSet, observe stable identities, and test data persistence.

---

## Step 1: Create namespace and secret

```bash
kubectl create namespace databases

kubectl create secret generic postgres-secret \
  --from-literal=password=secretpassword \
  -n databases
```

---

## Step 2: Deploy PostgreSQL StatefulSet

```yaml
# postgres-statefulset.yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
  namespace: databases
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
    - port: 5432
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: databases
spec:
  selector:
    app: postgres
  ports:
    - port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: databases
spec:
  serviceName: postgres-headless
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
          image: postgres:15-alpine
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: postgres-secret
                  key: password
            - name: POSTGRES_DB
              value: mydb
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
          readinessProbe:
            exec:
              command: ["pg_isready", "-U", "postgres"]
            initialDelaySeconds: 10
            periodSeconds: 5
          livenessProbe:
            exec:
              command: ["pg_isready", "-U", "postgres"]
            initialDelaySeconds: 30
            periodSeconds: 10
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 1Gi
```

```bash
kubectl apply -f postgres-statefulset.yaml

# Watch pods come up sequentially
kubectl get pods -n databases -w
# postgres-0   Running
# postgres-1   Running  (starts after 0 is Ready)
# postgres-2   Running  (starts after 1 is Ready)
```

---

## Step 3: Verify stable DNS names

```bash
# Each pod has stable DNS
kubectl run dns-test --image=busybox --rm -it -- sh

nslookup postgres-0.postgres-headless.databases.svc.cluster.local
nslookup postgres-1.postgres-headless.databases.svc.cluster.local
nslookup postgres-2.postgres-headless.databases.svc.cluster.local
exit
```

---

## Step 4: Verify each pod has its OWN PVC

```bash
kubectl get pvc -n databases
# data-postgres-0  Bound
# data-postgres-1  Bound
# data-postgres-2  Bound

kubectl get pv
# Three separate PVs
```

---

## Step 5: Write data to postgres-0

```bash
kubectl exec -it postgres-0 -n databases -- \
  psql -U postgres -d mydb -c "
    CREATE TABLE users (
      id SERIAL PRIMARY KEY,
      name TEXT,
      created_at TIMESTAMP DEFAULT NOW()
    );
    INSERT INTO users (name) VALUES ('Alice'), ('Bob'), ('Charlie');
    SELECT * FROM users;
  "
```

---

## Step 6: Test data isolation (each pod has own storage)

```bash
# postgres-1 does NOT have the table (separate storage)
kubectl exec -it postgres-1 -n databases -- \
  psql -U postgres -d mydb -c "SELECT * FROM users;"
# → ERROR: relation "users" does not exist
```

---

## Step 7: Test persistence — delete a pod

```bash
# Delete postgres-0
kubectl delete pod postgres-0 -n databases

# Watch it come back with SAME name
kubectl get pods -n databases -w
# postgres-0   Terminating
# postgres-0   Pending
# postgres-0   Running

# Data is still there!
kubectl exec -it postgres-0 -n databases -- \
  psql -U postgres -d mydb -c "SELECT * FROM users;"
# → Alice, Bob, Charlie still present
```

---

## Step 8: Ordered scale-down

```bash
kubectl scale statefulset postgres --replicas=1 -n databases

# Watch pods terminate in reverse order: 2 → 1 → 0
kubectl get pods -n databases -w
```

---

## Step 9: Cleanup

```bash
kubectl delete statefulset postgres -n databases
kubectl delete service postgres postgres-headless -n databases
# PVCs are NOT deleted automatically
kubectl delete pvc -l app=postgres -n databases
kubectl delete namespace databases
kubectl delete secret postgres-secret -n databases 2>/dev/null || true
```

---

## Checkpoint
- [ ] Pods started sequentially
- [ ] Each pod has stable hostname (postgres-0, postgres-1, postgres-2)
- [ ] Each pod has own PVC
- [ ] Data on postgres-0 survived pod deletion
- [ ] Data is isolated between pods (not shared)
- [ ] Scale-down terminates in reverse order
