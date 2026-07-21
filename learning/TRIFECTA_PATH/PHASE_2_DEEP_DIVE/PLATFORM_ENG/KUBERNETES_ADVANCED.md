# Month 9 — Kubernetes Advanced + CKA Certification

**Why:** CKA certification adds $15K-$25K to documented salary. Kubernetes is the runtime for everything you built. You need to own it, not just use it.

---

## Week 1 — Kubernetes Internals

### What Actually Happens When You `kubectl apply`

```
kubectl apply -f deployment.yaml
  → kube-apiserver validates the manifest (schema + admission webhooks)
  → etcd stores the desired state
  → kube-controller-manager detects desired ≠ actual (no pods exist yet)
  → ReplicaSet controller creates Pods
  → kube-scheduler assigns Pods to nodes (based on resources, affinity, taints)
  → kubelet on the assigned node pulls the image and starts the container
  → container runtime (containerd) actually runs the container
```

### What to Learn
- **etcd:** distributed key-value store. All cluster state lives here. Why it's critical.
- **kube-apiserver:** the only component that talks to etcd. All other components go through it.
- **kube-controller-manager:** runs control loops (reconciliation loops) for every resource type
- **kube-scheduler:** assigns pods to nodes. Scoring algorithm.
- **kubelet:** node agent. Watches for pods assigned to its node, ensures they're running.
- **kube-proxy:** manages network rules for Services (iptables or ipvs mode)
- **Container runtime interface (CRI):** kubelet talks to containerd via CRI (not Docker directly)
- **CNI (Container Network Interface):** how pods get network connectivity (Flannel, Calico, Cilium)

### Practice Tasks
- [ ] Set up `kubeadm` cluster (or use kind for local multi-node simulation)
- [ ] Find etcd data: `etcdctl get / --prefix --keys-only | head -20`
- [ ] Watch the reconciliation loop: delete a pod from a deployment. Time how fast it recovers.
- [ ] Look at kubelet logs on a node during pod startup
- [ ] Trace a single request: `kubectl apply` → apiserver → etcd → controller → scheduler → kubelet

### Done When
- [ ] Can explain what each control plane component does without referencing docs
- [ ] Understand why etcd is a single point of failure and how HA etcd solves it

---

## Week 2 — RBAC + Network Policies + Security

### RBAC (Role-Based Access Control)
```yaml
# Role: what actions are allowed on what resources (namespace-scoped)
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: ml-platform
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "create", "update"]

# RoleBinding: who gets the role
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
subjects:
- kind: ServiceAccount
  name: ml-trainer
roleRef:
  kind: Role
  name: deployment-manager
```

- **ClusterRole vs Role:** ClusterRole is cluster-wide; Role is namespace-scoped
- **ServiceAccount:** Identity for pods (not human users)
- **Principle of least privilege:** Every pod should have a ServiceAccount with minimal permissions

### Network Policies
By default, all pods can talk to all other pods. Network policies restrict this.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: ml-api-policy
spec:
  podSelector:
    matchLabels:
      app: ml-api
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          role: gateway
    ports:
    - port: 8080
```

### Pod Security Standards
- **Privileged:** No restrictions. Avoid.
- **Baseline:** Prevents known privilege escalations.
- **Restricted:** Heavily restricted. Best practice for production.

### Practice Tasks
- [ ] Create a ServiceAccount with a Role that allows only reading ConfigMaps
- [ ] Write a NetworkPolicy that allows only the gateway pod to reach the ML API pod
- [ ] Enable Pod Security Standards (restricted) on a namespace. Watch what breaks.
- [ ] Audit your existing deployments: which ones run as root? Fix them.

### Done When
- [ ] Can write RBAC manifests from scratch
- [ ] Have network policies restricting pod-to-pod communication in your cluster

---

## Week 3 — Helm + Kubernetes Operators

### Helm (Kubernetes Package Manager)
- **Chart structure:**
  ```
  mychart/
  ├── Chart.yaml        # name, version, description
  ├── values.yaml       # default configuration values
  ├── templates/        # Kubernetes manifests with Jinja-like templating
  │   ├── deployment.yaml
  │   ├── service.yaml
  │   └── _helpers.tpl  # reusable template snippets
  └── charts/           # dependency charts
  ```
- **Templating:** `{{ .Values.image.tag }}`, `{{ include "mychart.fullname" . }}`
- **Release management:** `helm install`, `helm upgrade --install`, `helm rollback`
- **Helm hooks:** `pre-install`, `post-upgrade` — run jobs at lifecycle points
- Packaging and pushing to OCI registries (Helm 3+)

### Kubernetes Operators
- An Operator is a controller that manages a custom resource
- **CRD (Custom Resource Definition):** extends the Kubernetes API with your own resource types
- **Controller:** watches CRDs and reconciles actual state to desired state
- Examples: Strimzi (Kafka), Cert-Manager (TLS certs), Kubeflow (ML pipelines)

```yaml
# Custom Resource (after CRD is installed)
apiVersion: kafka.strimzi.io/v1beta2
kind: Kafka
metadata:
  name: my-cluster
spec:
  kafka:
    replicas: 3
    storage:
      type: persistent-claim
      size: 100Gi
```

### Practice Tasks
- [ ] Write a Helm chart for your ML API (FastAPI + vLLM) with configurable values
- [ ] Deploy it with helm install. Upgrade it (change image tag). Roll it back.
- [ ] Deploy the Cert-Manager operator. Issue a self-signed TLS certificate.
- [ ] Deploy Kafka using the Strimzi operator (you already used this in Month 5 — understand what the operator is actually doing)

### Done When
- [ ] Have a Helm chart for your ML platform components
- [ ] Can explain what a Kubernetes Operator is and why it's better than a static Deployment for stateful workloads

---

## Week 4 — CKA Exam Preparation

### CKA Exam Format
- 2 hours, 15-20 performance-based tasks in a live Kubernetes environment
- 66% passing score
- Open book: you can use https://kubernetes.io/docs during the exam
- **$395** — register at https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/

### Key Topic Areas
| Domain | Weight |
|--------|--------|
| Storage (PV, PVC, StorageClass) | 10% |
| Troubleshooting | 30% |
| Workloads & Scheduling | 15% |
| Cluster Architecture, Installation & Configuration | 25% |
| Services & Networking | 20% |

### Troubleshooting (30% of exam — practice this the most)
- Pod stuck in `Pending`: check events, node resources, scheduler logs
- Pod stuck in `CrashLoopBackOff`: check logs, readiness/liveness probe config
- Pod stuck in `ImagePullBackOff`: wrong image name, registry auth issue
- Node `NotReady`: check kubelet status, disk pressure, network plugin
- Service not reachable: check selector labels match pod labels, endpoints exist
- Commands: `kubectl describe`, `kubectl logs`, `kubectl get events --sort-by=.lastTimestamp`

### Practice Resources
- Killer.sh (official CKA simulator — 2 free sessions with exam purchase): use these
- KodeKloud CKA course: https://kodekloud.com/courses/certified-kubernetes-administrator-cka/
- Practice environments: `killer.sh`, `labs.play-with-k8s.com`

### Daily Practice (Week 4)
- [ ] 2 hours of `kubectl` practice daily, no notes
- [ ] Can set up a kubeadm cluster from scratch in under 30 minutes
- [ ] Can troubleshoot any of the scenarios above in under 5 minutes
- [ ] Run through all killer.sh scenarios at least twice
- [ ] **TAKE THE CKA EXAM**

---

## Month 9 Milestone

**CKA certified. Full Kubernetes ownership.**
- You understand the control plane, not just the YAML
- RBAC and network policies locking down your ML platform
- Helm charts for all your services
- Operators managing stateful workloads (Kafka, ML pipelines)

This certification on your resume + your capstone project = no more getting filtered out by keyword scanners.
