# 02 — Kubernetes: Architecture Deep Dive

## Cluster Overview

```
┌──────────────────────────────────────────────────────────┐
│                    KUBERNETES CLUSTER                    │
│                                                          │
│  ┌─────────────────────────────────────────────────┐    │
│  │              CONTROL PLANE                      │    │
│  │                                                 │    │
│  │  ┌──────────┐  ┌──────┐  ┌──────────────────┐  │    │
│  │  │ API      │  │ etcd │  │ Controller       │  │    │
│  │  │ Server   │  │      │  │ Manager          │  │    │
│  │  └────┬─────┘  └──────┘  └──────────────────┘  │    │
│  │       │                                         │    │
│  │  ┌────▼─────┐  ┌──────────────────────────┐    │    │
│  │  │ Scheduler│  │ Cloud Controller Manager │    │    │
│  │  └──────────┘  └──────────────────────────┘    │    │
│  └─────────────────────────────────────────────────┘    │
│                         │ API                            │
│  ┌──────────────────────┼──────────────────────────┐    │
│  │    WORKER NODES       │                          │    │
│  │                       │                          │    │
│  │  Node 1          Node 2          Node 3          │    │
│  │ ┌──────────┐  ┌──────────┐  ┌──────────┐       │    │
│  │ │ kubelet  │  │ kubelet  │  │ kubelet  │       │    │
│  │ │ kube-proxy│  │kube-proxy│  │kube-proxy│       │    │
│  │ │ Pods     │  │ Pods     │  │ Pods     │       │    │
│  │ └──────────┘  └──────────┘  └──────────┘       │    │
│  └─────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────┘
```

---

## Control Plane Components

### 1. API Server (`kube-apiserver`)
- The **single entry point** for all Kubernetes operations
- RESTful API — everything (kubectl, dashboard, operators) talks to it
- Validates and persists objects to etcd
- Stateless — can be load balanced for HA

```bash
# Everything goes through the API
kubectl get pods
# → kubectl → API Server → etcd → response
```

### 2. etcd
- **Distributed key-value store** — the cluster's "brain"
- Stores ALL cluster state: pods, configs, secrets, RBAC
- Uses Raft consensus (like Swarm managers)
- Should always run in odd numbers: 3, 5, 7

```
Cluster state lives here:
/registry/pods/default/mypod
/registry/deployments/default/myapp
/registry/secrets/default/mysecret
```

> Backup etcd regularly in production — losing it = losing cluster state.

### 3. Scheduler (`kube-scheduler`)
Watches for **new pods with no assigned node**, selects the best node.

Scheduling decision process:
1. **Filtering** — eliminate nodes that can't run the pod (resources, taints, affinity)
2. **Scoring** — rank remaining nodes (least loaded, data locality, etc.)
3. **Assign** — bind pod to highest-scored node

### 4. Controller Manager (`kube-controller-manager`)
Runs all built-in **controllers** in a single process. Each controller watches for changes and reconciles state:

| Controller | What It Does |
|-----------|-------------|
| ReplicaSet | Ensures N pod replicas running |
| Deployment | Manages rolling updates |
| Node | Monitors node health |
| Service Account | Creates default service accounts |
| Endpoints | Populates Endpoints objects |
| Job | Manages batch jobs to completion |
| CronJob | Manages scheduled jobs |

### 5. Cloud Controller Manager
Integrates with cloud provider APIs:
- Creates load balancers for `LoadBalancer` services
- Manages node lifecycle (add/remove from cloud)
- Manages storage volumes

---

## Worker Node Components

### 1. kubelet
- Primary agent on each node
- Watches API server for pods assigned to its node
- Starts/stops containers via the Container Runtime Interface (CRI)
- Reports node/pod status back to API server
- Runs health checks (liveness/readiness probes)

### 2. kube-proxy
- Maintains network rules on each node
- Implements Kubernetes Service networking
- Uses iptables/ipvs to route traffic to pods

### 3. Container Runtime
Implements the Container Runtime Interface (CRI):
- **containerd** (most common, default in modern K8s)
- **CRI-O** (lightweight, focused on K8s)
- ~~Docker Engine~~ (deprecated in K8s 1.24+)

---

## Communication Flow

### Creating a Deployment

```
1. kubectl apply -f deployment.yaml
2. → API Server (validates, stores in etcd)
3. → Deployment Controller (creates ReplicaSet)
4. → ReplicaSet Controller (creates Pod objects)
5. → Scheduler (assigns pods to nodes)
6. → kubelet on assigned nodes (pulls image, starts containers)
7. → kubelet reports status back to API Server
8. → Status stored in etcd
```

---

## High Availability Setup

```
                    Load Balancer
                         │
               ┌─────────┼─────────┐
               ▼         ▼         ▼
          API Server  API Server  API Server
               │         │         │
               └────────►etcd◄─────┘
                    (3-node cluster)
```

Recommendations for HA:
- 3+ control plane nodes (odd number)
- 3+ etcd nodes (can be co-located or separate)
- Load balancer in front of API servers
- At least 3 worker nodes

---

## Namespaces

Namespaces provide virtual clusters within a physical cluster:

```bash
# Default namespaces
kubectl get namespaces
# → default        (your workloads)
# → kube-system    (K8s system components)
# → kube-public    (publicly readable)
# → kube-node-lease (node heartbeats)
```

```bash
# Create namespace
kubectl create namespace production
kubectl create namespace staging

# Deploy to specific namespace
kubectl apply -f app.yaml -n production

# Set default namespace for session
kubectl config set-context --current --namespace=production
```

---

## Next Steps
→ `03_PODS.md` — The atomic unit of Kubernetes
