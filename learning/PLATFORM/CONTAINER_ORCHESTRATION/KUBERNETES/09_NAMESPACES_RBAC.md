# 09 — Kubernetes: Namespaces & RBAC

## Namespaces

Namespaces provide **virtual clusters** within one physical cluster — logical isolation for resources.

```bash
# Default namespaces
kubectl get ns
# default       — user workloads if no namespace specified
# kube-system   — K8s system components (DNS, kube-proxy)
# kube-public   — publicly readable data
# kube-node-lease — node heartbeats

# Create namespaces
kubectl create namespace production
kubectl create namespace staging
kubectl create namespace monitoring

# Get resources in a namespace
kubectl get all -n production
kubectl get pods -n kube-system

# Get resources across ALL namespaces
kubectl get pods -A
kubectl get pods --all-namespaces
```

### Namespace Manifest

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    environment: prod
    team: platform
```

### ResourceQuota (Limit namespace resources)

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: production-quota
  namespace: production
spec:
  hard:
    requests.cpu: "10"
    requests.memory: 20Gi
    limits.cpu: "20"
    limits.memory: 40Gi
    pods: "50"
    services: "20"
    persistentvolumeclaims: "10"
    secrets: "50"
    configmaps: "50"
```

### LimitRange (Default limits for containers)

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: production
spec:
  limits:
    - type: Container
      default:           # Default limits if not specified
        cpu: 500m
        memory: 256Mi
      defaultRequest:    # Default requests if not specified
        cpu: 100m
        memory: 128Mi
      max:               # Maximum allowed
        cpu: "2"
        memory: 2Gi
      min:               # Minimum allowed
        cpu: 50m
        memory: 64Mi
```

---

## RBAC — Role-Based Access Control

Four RBAC objects:
1. **Role** — permissions within a namespace
2. **ClusterRole** — permissions cluster-wide
3. **RoleBinding** — binds Role to users/groups/service accounts
4. **ClusterRoleBinding** — binds ClusterRole cluster-wide

### Role (namespace-scoped)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer
  namespace: production
rules:
  - apiGroups: [""]               # "" = core API group
    resources: ["pods", "pods/log", "pods/exec"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "list"]
```

Common verbs: `get`, `list`, `watch`, `create`, `update`, `patch`, `delete`

### ClusterRole (cluster-wide)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: read-only-cluster
rules:
  - apiGroups: ["*"]
    resources: ["*"]
    verbs: ["get", "list", "watch"]
  - nonResourceURLs: ["/healthz", "/metrics"]
    verbs: ["get"]
```

### RoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developer-binding
  namespace: production
subjects:
  - kind: User
    name: alice@example.com
    apiGroup: rbac.authorization.k8s.io
  - kind: Group
    name: developers
    apiGroup: rbac.authorization.k8s.io
  - kind: ServiceAccount
    name: ci-service-account
    namespace: production
roleRef:
  kind: Role
  name: developer
  apiGroup: rbac.authorization.k8s.io
```

### ClusterRoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: monitoring-binding
subjects:
  - kind: ServiceAccount
    name: prometheus
    namespace: monitoring
roleRef:
  kind: ClusterRole
  name: read-only-cluster
  apiGroup: rbac.authorization.k8s.io
```

---

## Service Accounts

Every pod runs as a ServiceAccount. Used for pod-to-API authorization.

```yaml
# Create ServiceAccount
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-service-account
  namespace: production
```

```yaml
# Use in pod
spec:
  serviceAccountName: app-service-account
  automountServiceAccountToken: false   # Don't mount token unless needed
```

---

## RBAC Commands

```bash
# Check what permissions you have
kubectl auth can-i get pods
kubectl auth can-i create deployments -n production
kubectl auth can-i '*' '*'  # admin check

# Check permissions for another user
kubectl auth can-i get pods --as alice@example.com
kubectl auth can-i get pods --as system:serviceaccount:production:app-sa

# List roles and bindings
kubectl get roles -n production
kubectl get rolebindings -n production
kubectl get clusterroles
kubectl get clusterrolebindings

# Describe
kubectl describe rolebinding developer-binding -n production
```

---

## Common RBAC Patterns

### Read-only for monitoring
```bash
kubectl create clusterrole monitoring-reader \
  --verb=get,list,watch \
  --resource=pods,nodes,services,deployments,namespaces
```

### CI/CD service account
```yaml
# Can deploy but not delete
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
  - apiGroups: [""]
    resources: ["services", "configmaps"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
```

### Admin for specific namespace only
```bash
kubectl create rolebinding team-admin \
  --clusterrole=admin \
  --user=teamlead@example.com \
  -n production
```

---

## Next Steps
→ `10_HELM.md` — Package manager for Kubernetes
