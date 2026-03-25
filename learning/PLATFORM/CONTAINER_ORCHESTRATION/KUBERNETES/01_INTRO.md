# 01 — Kubernetes: Introduction & Why Kubernetes

## What is Kubernetes?

Kubernetes (K8s) is an **open-source container orchestration platform** originally developed by Google (based on their internal Borg system). It automates deployment, scaling, and management of containerized applications.

> "Kubernetes is a platform for building platforms." — Kelsey Hightower

---

## Why Kubernetes Over Swarm?

| Feature | Docker Swarm | Kubernetes |
|---------|-------------|------------|
| Learning curve | Low | High |
| Cluster complexity | Simple | Complex |
| Community & ecosystem | Small | Massive |
| Auto-scaling (HPA/VPA) | No | Yes |
| Custom resource types | No | Yes (CRDs) |
| Multi-tenancy | Basic | Advanced RBAC |
| Stateful apps | Limited | StatefulSets |
| Service mesh integration | No | Istio/Linkerd |
| Storage classes | Limited | Rich ecosystem |
| Job/CronJob primitives | No | Yes |
| Cloud provider support | Basic | Excellent |
| Industry adoption | Declining | Industry standard |

---

## Core Concepts at a Glance

```
KUBERNETES CLUSTER
│
├── Control Plane (Manager equivalent)
│   ├── API Server          — entry point for all commands
│   ├── etcd                — cluster state database
│   ├── Scheduler           — decides which node for each pod
│   ├── Controller Manager  — watches state, reconciles
│   └── Cloud Controller    — integrates with AWS/GCP/Azure
│
└── Worker Nodes
    ├── kubelet             — agent on each node
    ├── kube-proxy          — network rules
    └── Container Runtime   — containerd / CRI-O
```

---

## Kubernetes Object Hierarchy

```
Namespace
└── Deployment
    └── ReplicaSet
        └── Pod
            └── Container(s)
```

| Object | Purpose |
|--------|---------|
| **Pod** | Smallest deployable unit — 1+ containers |
| **ReplicaSet** | Ensures N pods are always running |
| **Deployment** | Declarative updates for Pods & ReplicaSets |
| **Service** | Stable network endpoint for a set of pods |
| **Namespace** | Virtual cluster — isolation boundary |
| **ConfigMap** | Non-sensitive configuration |
| **Secret** | Sensitive data |
| **PersistentVolume** | Storage resource in the cluster |
| **Ingress** | HTTP/HTTPS routing rules |

---

## Declarative vs Imperative

Kubernetes is **declarative** — you describe the *desired state*, and Kubernetes continuously works to match reality to that state.

```
You:  "I want 3 replicas of myapp:v2 running"
K8s:  "Currently 2 running. Starting 1 more..."
You:  (one pod crashes)
K8s:  "Only 2 running. Starting 1 more..."
```

This is the **reconciliation loop** — the heart of Kubernetes.

### Imperative (avoid in production)
```bash
kubectl run nginx --image=nginx
kubectl scale deployment/web --replicas=3
```

### Declarative (preferred)
```bash
kubectl apply -f deployment.yaml
# K8s figures out what needs to change
```

---

## kubectl — Your Main Tool

```bash
# Check cluster connection
kubectl cluster-info

# View all nodes
kubectl get nodes

# View everything in default namespace
kubectl get all

# Apply a manifest
kubectl apply -f myfile.yaml

# Delete resources
kubectl delete -f myfile.yaml

# Get detailed info
kubectl describe pod mypod

# Execute commands in a pod
kubectl exec -it mypod -- bash

# View logs
kubectl logs mypod
kubectl logs -f mypod  # follow

# Port forward
kubectl port-forward pod/mypod 8080:3000
```

---

## Kubernetes Release Cycle

- New minor version every ~4 months (e.g., 1.29, 1.30, 1.31)
- Support window: N-2 (last 3 minor versions)
- Check current version: https://kubernetes.io/releases/

---

## Real-World K8s Usage

Used by: Google, Netflix, Spotify, Airbnb, GitHub, and virtually every major tech company.

Managed services (no need to manage control plane):
- **AWS EKS** — Elastic Kubernetes Service
- **GCP GKE** — Google Kubernetes Engine
- **Azure AKS** — Azure Kubernetes Service
- **DigitalOcean DOKS**

---

## Next Steps
→ `02_ARCHITECTURE.md` — Deep dive into cluster architecture
