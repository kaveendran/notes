# P05 — Persistent Storage

## Goal
Create PersistentVolumes, PVCs, and use them with a database.

---

## Step 1: Create a PersistentVolume (local)

```yaml
# pv.yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-pv-1
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /tmp/k8s-data/pv1
    type: DirectoryOrCreate
```

```bash
kubectl apply -f pv.yaml
kubectl get pv
kubectl describe pv local-pv-1
# Status: Available
```

---

## Step 2: Create a PVC

```yaml
# pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
  storageClassName: manual
```

```bash
kubectl apply -f pvc.yaml
kubectl get pvc
# Status: Bound (K8s bound it to local-pv-1)
kubectl get pv
# Status: Bound
```

---

## Step 3: Use PVC in a Pod

```yaml
# storage-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: storage-test
spec:
  containers:
    - name: app
      image: busybox
      command: ["sh", "-c", "echo 'Hello from pod' > /data/test.txt; sleep 3600"]
      volumeMounts:
        - name: storage
          mountPath: /data
  volumes:
    - name: storage
      persistentVolumeClaim:
        claimName: my-pvc
```

```bash
kubectl apply -f storage-pod.yaml
kubectl exec storage-test -- cat /data/test.txt
# → Hello from pod

# Delete pod
kubectl delete pod storage-test

# Recreate pod
kubectl apply -f storage-pod.yaml
kubectl exec storage-test -- cat /data/test.txt
# → Hello from pod (DATA PERSISTS!)
```

---

## Step 4: Deploy PostgreSQL with PVC

```yaml
# postgres-with-storage.yaml
apiVersion: v1
kind: Secret
metadata:
  name: postgres-secret
stringData:
  password: "secretpassword"
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  storageClassName: manual
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
spec:
  replicas: 1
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
          env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: postgres-secret
                  key: password
            - name: POSTGRES_DB
              value: mydb
          ports:
            - containerPort: 5432
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
          readinessProbe:
            exec:
              command: ["pg_isready", "-U", "postgres"]
            initialDelaySeconds: 5
            periodSeconds: 5
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: postgres-pvc
---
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

```bash
kubectl apply -f postgres-with-storage.yaml

# Wait for it to be ready
kubectl rollout status deployment/postgres

# Create a table and insert data
kubectl exec -it $(kubectl get pod -l app=postgres -o name) -- \
  psql -U postgres -d mydb -c "
    CREATE TABLE test (id SERIAL PRIMARY KEY, name TEXT);
    INSERT INTO test (name) VALUES ('Alice'), ('Bob');
    SELECT * FROM test;
  "

# Restart the pod
kubectl rollout restart deployment/postgres
kubectl rollout status deployment/postgres

# Data still there!
kubectl exec -it $(kubectl get pod -l app=postgres -o name) -- \
  psql -U postgres -d mydb -c "SELECT * FROM test;"
```

---

## Step 5: Dynamic StorageClass (minikube)

```bash
# Minikube has a default StorageClass
kubectl get storageclass
# standard (default)

# No need to create PV manually!
cat > dynamic-pvc.yaml << 'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  # No storageClassName = use default
EOF

kubectl apply -f dynamic-pvc.yaml
kubectl get pvc dynamic-pvc
kubectl get pv   # Auto-provisioned PV appears
```

---

## Step 6: Cleanup

```bash
kubectl delete -f postgres-with-storage.yaml
kubectl delete pod storage-test
kubectl delete pvc my-pvc dynamic-pvc
kubectl delete pv local-pv-1
```

---

## Checkpoint
- [ ] PV and PVC created and bound
- [ ] Data written in one pod, survives pod deletion
- [ ] PostgreSQL data persists across restarts
- [ ] Dynamic provisioning with StorageClass works
