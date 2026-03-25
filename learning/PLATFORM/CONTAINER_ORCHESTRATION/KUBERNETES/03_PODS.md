# 03 — Kubernetes: Pods — The Atomic Unit

## What is a Pod?

A Pod is the **smallest deployable unit** in Kubernetes. It wraps one or more containers that:
- Share the same network namespace (same IP, same ports)
- Share the same storage volumes
- Are always co-located on the same node
- Are scheduled together

> Rule of thumb: One container per pod (usually). Multi-container pods are for sidecar patterns.

---

## Pod Manifest

```yaml
# pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
  namespace: default
  labels:
    app: myapp
    tier: frontend
  annotations:
    owner: "team-alpha"
    version: "1.0"
spec:
  containers:
    - name: app
      image: nginx:1.25-alpine
      ports:
        - containerPort: 80
          protocol: TCP
      env:
        - name: ENV_VAR
          value: "hello"
        - name: SECRET_VAR
          valueFrom:
            secretKeyRef:
              name: my-secret
              key: password
      resources:
        requests:
          cpu: "100m"       # 0.1 CPU core
          memory: "128Mi"
        limits:
          cpu: "500m"       # 0.5 CPU core
          memory: "256Mi"
      livenessProbe:
        httpGet:
          path: /healthz
          port: 80
        initialDelaySeconds: 10
        periodSeconds: 30
        failureThreshold: 3
      readinessProbe:
        httpGet:
          path: /ready
          port: 80
        initialDelaySeconds: 5
        periodSeconds: 10
      volumeMounts:
        - name: config-vol
          mountPath: /etc/config
        - name: data-vol
          mountPath: /data
  volumes:
    - name: config-vol
      configMap:
        name: my-configmap
    - name: data-vol
      emptyDir: {}
  restartPolicy: Always      # Always | OnFailure | Never
  serviceAccountName: default
```

---

## Health Probes

### Liveness Probe
"Is this container alive?" — if it fails, kubelet kills and restarts the container.

### Readiness Probe
"Is this container ready to serve traffic?" — if it fails, pod is removed from Service endpoints (no traffic sent to it).

### Startup Probe
"Has the container finished starting?" — protects slow-starting apps from liveness killing them too early.

```yaml
# HTTP probe
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 15
  periodSeconds: 20

# TCP probe
readinessProbe:
  tcpSocket:
    port: 5432
  initialDelaySeconds: 5
  periodSeconds: 10

# Command probe
livenessProbe:
  exec:
    command:
      - cat
      - /tmp/healthy
  initialDelaySeconds: 5
  periodSeconds: 5
```

---

## Resource Requests vs Limits

```
requests: what the pod NEEDS (used for scheduling)
limits:   what the pod CAN USE MAX (enforced at runtime)

If memory limit exceeded → container is OOMKilled (restarted)
If CPU limit exceeded → container is throttled (not killed)
```

```yaml
resources:
  requests:
    cpu: "250m"      # 250 millicores = 0.25 CPU
    memory: "64Mi"
  limits:
    cpu: "500m"
    memory: "128Mi"
```

CPU units:
- `1` = 1 vCPU / core
- `500m` = 0.5 vCPU
- `100m` = 0.1 vCPU

Memory units: `Ki`, `Mi`, `Gi`

---

## Multi-Container Patterns

### Sidecar Pattern
Helper container running alongside the main app:

```yaml
spec:
  containers:
    - name: app
      image: myapp:latest
    - name: log-shipper
      image: fluent/fluent-bit
      volumeMounts:
        - name: logs
          mountPath: /var/log
  volumes:
    - name: logs
      emptyDir: {}
```

### Init Containers
Run to completion BEFORE main containers start:

```yaml
spec:
  initContainers:
    - name: init-db
      image: busybox
      command: ['sh', '-c', 'until nc -z postgres 5432; do sleep 2; done']
  containers:
    - name: app
      image: myapp:latest
```

---

## Pod Commands

```bash
# Create pod
kubectl apply -f pod.yaml

# List pods
kubectl get pods
kubectl get pods -o wide          # show node info
kubectl get pods -n kube-system   # system pods

# Describe pod (events, conditions)
kubectl describe pod my-pod

# Logs
kubectl logs my-pod
kubectl logs my-pod -c container-name  # specific container
kubectl logs -f my-pod                 # follow

# Execute into pod
kubectl exec -it my-pod -- bash
kubectl exec -it my-pod -c container-name -- sh

# Copy files
kubectl cp my-pod:/app/log.txt ./log.txt
kubectl cp ./config.json my-pod:/app/config.json

# Delete pod
kubectl delete pod my-pod
```

---

## Pod Lifecycle

```
Pending → Running → Succeeded
                 → Failed
                 → Unknown
```

| Phase | Meaning |
|-------|---------|
| Pending | Accepted, image downloading or waiting to be scheduled |
| Running | At least one container running |
| Succeeded | All containers exited with code 0 |
| Failed | At least one container exited with non-zero code |
| Unknown | Cannot determine state (node failure) |

---

## Pod vs Deployment

> You almost never create pods directly. Use Deployments.

| | Pod | Deployment |
|-|-----|-----------|
| Restarts on failure | Yes (if policy=Always) | Yes, always |
| Replicas | 1 | N |
| Rolling updates | No | Yes |
| Rollback | No | Yes |
| Self-healing | Basic | Full |

---

## Next Steps
→ `04_DEPLOYMENTS.md` — Managing application lifecycle with Deployments
