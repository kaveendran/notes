# P02 — First Deployment

## Goal
Deploy an application using all Kubernetes primitives: Pod → Deployment → Service → scale → update → rollback.

---

## Step 1: Run a pod directly (then never do this again)

```bash
kubectl run web --image=nginx:alpine
kubectl get pods
kubectl describe pod web
kubectl logs web
kubectl exec -it web -- sh
exit
kubectl delete pod web
```

---

## Step 2: Create a Deployment from manifest

Save as `deployment.yaml` (in `manifests/` folder):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels:
    app: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
        version: v1
    spec:
      containers:
        - name: web
          image: nginx:1.24-alpine
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 200m
              memory: 128Mi
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 5
```

```bash
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl get pods -l app=web
kubectl rollout status deployment/web
```

---

## Step 3: Create a Service

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

```bash
kubectl apply -f service.yaml
kubectl get services

# Test (minikube)
minikube service web --url
curl $(minikube service web --url)

# Test (kind/k3s)
curl http://localhost:30080
```

---

## Step 4: Scale

```bash
kubectl scale deployment web --replicas=6
kubectl get pods -w   # Watch 3 new pods appear

kubectl scale deployment web --replicas=2
kubectl get pods -w   # Watch 4 pods terminate
```

---

## Step 5: Rolling Update

```bash
# Update image
kubectl set image deployment/web web=nginx:1.25-alpine

# Watch the rollout
kubectl rollout status deployment/web

# Check history
kubectl rollout history deployment/web

# Annotate the update
kubectl annotate deployment web \
  kubernetes.io/change-cause="Upgrade nginx 1.24 → 1.25"
kubectl rollout history deployment/web
```

---

## Step 6: Rollback

```bash
# Rollback to previous
kubectl rollout undo deployment/web
kubectl rollout status deployment/web

# Rollback to specific revision
kubectl rollout history deployment/web
kubectl rollout undo deployment/web --to-revision=1
```

---

## Step 7: Self-healing test

```bash
kubectl get pods -l app=web

# Delete one pod — watch it restart
POD=$(kubectl get pods -l app=web -o name | head -1)
kubectl delete $POD
kubectl get pods -l app=web -w
# New pod starts immediately to maintain replicas=3
```

---

## Step 8: Inspect everything

```bash
# Full deployment YAML
kubectl get deployment web -o yaml

# Events for the deployment
kubectl describe deployment web

# See which ReplicaSets exist (rollout history)
kubectl get replicasets -l app=web

# Resource usage
kubectl top pods -l app=web
```

---

## Checkpoint
- [ ] Deployment running with 3 replicas
- [ ] Service accessible from outside cluster
- [ ] Scaled up and down successfully
- [ ] Rolling update completed without downtime
- [ ] Rollback worked correctly
- [ ] Self-healing observed (pod auto-restarted)
