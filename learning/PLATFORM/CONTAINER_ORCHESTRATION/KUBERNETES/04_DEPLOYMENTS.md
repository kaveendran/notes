# 04 — Kubernetes: Deployments & ReplicaSets

## What is a Deployment?

A Deployment manages:
- **ReplicaSet** (ensures N pods running)
- **Rolling updates** (zero-downtime image upgrades)
- **Rollback** (revert to previous version)

```
Deployment
└── ReplicaSet v2 (current, 3 replicas)
└── ReplicaSet v1 (previous, 0 replicas — kept for rollback)
```

---

## Deployment Manifest

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: default
  labels:
    app: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp             # Must match template labels
  strategy:
    type: RollingUpdate      # RollingUpdate | Recreate
    rollingUpdate:
      maxSurge: 1            # Extra pods during update
      maxUnavailable: 0      # Pods that can be down during update
  template:                  # Pod template
    metadata:
      labels:
        app: myapp           # Must match selector
        version: "2.0"
    spec:
      containers:
        - name: app
          image: myapp:2.0
          ports:
            - containerPort: 3000
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          readinessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 10
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 30
            periodSeconds: 10
      terminationGracePeriodSeconds: 30
```

---

## Rolling Update Strategy

```
maxSurge: 1, maxUnavailable: 0, replicas: 3

Step 1: Start 1 new pod (total: 4)
         [v1][v1][v1][v2-starting]
Step 2: v2 ready → remove 1 v1 (total: 3)
         [v1][v1][v2]
Step 3: Start 1 new pod (total: 4)
         [v1][v1][v2][v2-starting]
Step 4: v2 ready → remove 1 v1 (total: 3)
         [v1][v2][v2]
... continues until all v2
```

## Recreate Strategy

Kills ALL pods then creates new ones — downtime occurs, but no version mix:
```yaml
strategy:
  type: Recreate
```
Use for: database migrations that can't run two versions concurrently.

---

## Deployment Commands

```bash
# Apply deployment
kubectl apply -f deployment.yaml

# List deployments
kubectl get deployments
kubectl get deploy  # short form

# Describe
kubectl describe deployment myapp

# Watch rollout
kubectl rollout status deployment/myapp

# History
kubectl rollout history deployment/myapp
kubectl rollout history deployment/myapp --revision=2

# Rollback
kubectl rollout undo deployment/myapp
kubectl rollout undo deployment/myapp --to-revision=1

# Scale
kubectl scale deployment myapp --replicas=5

# Update image
kubectl set image deployment/myapp app=myapp:v3.0

# Pause/Resume rollout
kubectl rollout pause deployment/myapp
kubectl rollout resume deployment/myapp

# Restart all pods (forces re-pull)
kubectl rollout restart deployment/myapp
```

---

## Annotating Deployments (for rollout history)

```bash
kubectl annotate deployment myapp \
  kubernetes.io/change-cause="Deploy v2.0 — adds dark mode"
```

Then `kubectl rollout history deployment/myapp` shows reasons.

---

## Deployment with ConfigMap & Secret

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: myapi:v1
          envFrom:
            - configMapRef:
                name: api-config     # Load all keys as env vars
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: password
          volumeMounts:
            - name: config-file
              mountPath: /etc/app/config.json
              subPath: config.json   # Mount single file
      volumes:
        - name: config-file
          configMap:
            name: api-config-file
```

---

## DaemonSet (One Pod Per Node)

Similar to Deployment but runs exactly one pod per node:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: log-collector
spec:
  selector:
    matchLabels:
      app: log-collector
  template:
    metadata:
      labels:
        app: log-collector
    spec:
      containers:
        - name: fluentd
          image: fluentd:latest
          volumeMounts:
            - name: varlog
              mountPath: /var/log
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
```

Use cases: logging agents, monitoring agents, network plugins, storage daemons.

---

## Jobs & CronJobs

### Job (run to completion)
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
spec:
  completions: 1
  parallelism: 1
  backoffLimit: 3
  template:
    spec:
      containers:
        - name: migrate
          image: myapp:latest
          command: ["python", "manage.py", "migrate"]
      restartPolicy: OnFailure
```

### CronJob
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: backup
spec:
  schedule: "0 2 * * *"   # 2am daily
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: backup
              image: mybackup:latest
          restartPolicy: OnFailure
```

---

## Next Steps
→ `05_SERVICES.md` — Service discovery and networking
