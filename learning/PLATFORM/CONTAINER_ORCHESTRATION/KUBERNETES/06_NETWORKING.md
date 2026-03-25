# 06 — Kubernetes: Networking & CNI

## Kubernetes Networking Model

Three fundamental rules:
1. **Every Pod gets its own IP address**
2. **Pods on any node can communicate with all Pods on any other node without NAT**
3. **Agents on a node can communicate with all Pods on that node**

---

## Network Layers

```
┌─────────────────────────────────────────────┐
│  External Traffic                           │
│  (Internet/VPC)                             │
│        │                                   │
│  ┌─────▼──────┐                            │
│  │  Ingress   │  HTTP/HTTPS routing        │
│  └─────┬──────┘                            │
│        │                                   │
│  ┌─────▼──────┐                            │
│  │  Service   │  ClusterIP / NodePort / LB │
│  └─────┬──────┘                            │
│        │                                   │
│  ┌─────▼──────┐                            │
│  │  Pod       │  10.x.x.x/16              │
│  │  Network   │  (CNI manages this)        │
│  └────────────┘                            │
└─────────────────────────────────────────────┘
```

---

## CNI — Container Network Interface

CNI plugins implement pod networking. Kubernetes delegates networking to whichever CNI plugin is installed.

| Plugin | Features | Use Case |
|--------|----------|----------|
| **Calico** | NetworkPolicy, BGP routing | Production, security-focused |
| **Flannel** | Simple overlay | Dev/testing, simple setups |
| **Weave Net** | Encrypted, simple | Multi-cloud |
| **Cilium** | eBPF-based, L7 policy | High performance, observability |
| **Canal** | Flannel + Calico | Balanced |

```bash
# Check which CNI is installed
kubectl get pods -n kube-system | grep -E 'calico|flannel|weave|cilium'
```

---

## kube-proxy & iptables

`kube-proxy` runs on each node and programs `iptables` (or IPVS) rules to implement Service routing:

```
Request → Service ClusterIP:Port
             ↓ iptables DNAT
         Pod IP:Port (randomly selected from Endpoints)
```

```bash
# See kube-proxy mode
kubectl describe configmap kube-proxy -n kube-system | grep mode
```

---

## DNS (CoreDNS)

```bash
# Check CoreDNS pods
kubectl get pods -n kube-system -l k8s-app=kube-dns

# Test DNS from a pod
kubectl run test-dns --image=busybox --rm -it -- \
  nslookup kubernetes.default.svc.cluster.local

# DNS search domains in pods:
# default.svc.cluster.local
# svc.cluster.local
# cluster.local
```

---

## Network Policies

Default: all pods can talk to all pods.
NetworkPolicy restricts this.

### Deny all ingress (whitelist approach)
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-ingress
  namespace: production
spec:
  podSelector: {}        # Apply to ALL pods
  policyTypes:
    - Ingress
  # No ingress rules = deny all
```

### Allow only specific traffic
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-api
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
        - namespaceSelector:
            matchLabels:
              environment: production
      ports:
        - port: 3000
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: postgres
      ports:
        - port: 5432
    - to:                       # Allow DNS
        - namespaceSelector: {}
      ports:
        - port: 53
          protocol: UDP
```

---

## Ingress (HTTP Routing)

Ingress routes HTTP/HTTPS traffic to services based on host/path:

```
example.com/api  → api-service:80
example.com/web  → web-service:80
api.example.com  → api-service:80
```

Requires an **Ingress Controller** (nginx, traefik, etc.):

```bash
# Install nginx ingress controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.2/deploy/static/provider/cloud/deploy.yaml
```

See `11_INGRESS.md` for full coverage.

---

## Useful Networking Debug Commands

```bash
# Test connectivity from inside cluster
kubectl run curl-test --image=curlimages/curl --rm -it -- \
  curl http://api-service:80

# DNS lookup
kubectl run nslookup --image=busybox --rm -it -- \
  nslookup api-service.default.svc.cluster.local

# Check pod network details
kubectl get pod mypod -o wide
kubectl describe pod mypod | grep -A 5 IP

# Check service endpoints
kubectl get endpoints api-service

# Check network policies
kubectl get networkpolicies -A
```

---

## Next Steps
→ `07_STORAGE.md` — PersistentVolumes, PVCs, and StorageClasses
