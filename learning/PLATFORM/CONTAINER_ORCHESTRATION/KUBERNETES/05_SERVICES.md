# 05 — Kubernetes: Services & DNS

## The Problem Services Solve

Pods are ephemeral — they die, get rescheduled, get new IP addresses. A Service provides a **stable network endpoint** that load-balances to a dynamic set of pods.

```
Without Service:
  Pod IP: 10.0.0.5 → Pod dies → new Pod IP: 10.0.0.8
  Your app has hardcoded 10.0.0.5 → BROKEN

With Service:
  Service IP (ClusterIP): 10.96.10.100 → ALWAYS stable
  Service routes to healthy pods automatically
```

---

## Service Types

### 1. ClusterIP (default)
Only reachable within the cluster:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-service
spec:
  type: ClusterIP
  selector:
    app: api           # Routes to pods with this label
  ports:
    - port: 80         # Service port
      targetPort: 3000 # Container port
      protocol: TCP
```

```bash
# Access within cluster
curl http://api-service:80
curl http://api-service.default.svc.cluster.local:80
```

### 2. NodePort
Exposes service on each node's IP at a static port (30000–32767):

```yaml
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080    # Optional — auto-assigned if omitted
```

Access: `http://<any-node-ip>:30080`

### 3. LoadBalancer
Creates an external load balancer (cloud provider):

```yaml
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

Cloud provider creates a load balancer → assigns external IP:
```bash
kubectl get service web
# EXTERNAL-IP: 34.120.55.100
```

### 4. ExternalName
Maps a service to an external DNS name:

```yaml
spec:
  type: ExternalName
  externalName: my-database.us-east-1.rds.amazonaws.com
```

---

## How Services Work (Selectors & Endpoints)

```yaml
# Service selects pods by label
selector:
  app: myapp
  version: "2.0"
```

Kubernetes automatically maintains **Endpoints** object:

```bash
kubectl get endpoints api-service
# → api-service   10.0.0.5:3000,10.0.0.7:3000,10.0.0.9:3000
```

When pod dies → removed from Endpoints
When new pod starts → added to Endpoints

---

## DNS in Kubernetes

Built-in **CoreDNS** provides DNS for all services:

```
Service DNS format:
<service-name>.<namespace>.svc.cluster.local

Examples:
api-service.default.svc.cluster.local
postgres.production.svc.cluster.local

From same namespace — short form works:
curl http://api-service
curl http://postgres:5432
```

---

## Headless Services (StatefulSets / Direct DNS)

No ClusterIP — DNS returns individual pod IPs:

```yaml
spec:
  clusterIP: None     # Headless
  selector:
    app: postgres
```

DNS returns all pod IPs. Used with StatefulSets where you need to reach specific pods:
```
postgres-0.postgres-headless.default.svc.cluster.local
postgres-1.postgres-headless.default.svc.cluster.local
```

---

## Service Without Selector (External Services)

Route to resources outside the cluster:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  ports:
    - port: 5432
---
apiVersion: v1
kind: Endpoints
metadata:
  name: external-db
subsets:
  - addresses:
      - ip: 192.168.1.50   # External database IP
    ports:
      - port: 5432
```

---

## Port Forwarding (Dev/Debug)

```bash
# Forward local port to pod
kubectl port-forward pod/mypod 8080:3000

# Forward to service
kubectl port-forward service/api-service 8080:80

# Access: http://localhost:8080
```

---

## Network Policies (Firewall Rules)

Restrict traffic between pods:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-api-to-db
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: postgres
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: api
      ports:
        - port: 5432
```

> Without NetworkPolicy, all pods can talk to each other by default.

---

## Service Commands

```bash
kubectl get services
kubectl get svc               # short form
kubectl describe svc myapp
kubectl get endpoints myapp

# Expose a deployment as a service
kubectl expose deployment myapp \
  --type=ClusterIP \
  --port=80 \
  --target-port=3000
```

---

## Next Steps
→ `06_NETWORKING.md` — CNI, networking deep dive
