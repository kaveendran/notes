# P06 — RBAC & Security

## Goal
Create namespaces, roles, and test access control between users.

---

## Step 1: Create namespaces

```bash
kubectl create namespace dev
kubectl create namespace production
kubectl create namespace staging
```

---

## Step 2: Create a ServiceAccount

```yaml
# dev-service-account.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: dev-user
  namespace: dev
```

```bash
kubectl apply -f dev-service-account.yaml
```

---

## Step 3: Create a Role (namespace-scoped)

```yaml
# dev-role.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer
  namespace: dev
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log", "pods/exec"]
    verbs: ["get", "list", "watch", "create", "delete"]
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
  - apiGroups: [""]
    resources: ["services", "configmaps"]
    verbs: ["get", "list", "watch", "create", "update"]
  # Cannot touch secrets
```

```bash
kubectl apply -f dev-role.yaml
kubectl describe role developer -n dev
```

---

## Step 4: Bind Role to ServiceAccount

```yaml
# dev-rolebinding.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: dev-user-binding
  namespace: dev
subjects:
  - kind: ServiceAccount
    name: dev-user
    namespace: dev
roleRef:
  kind: Role
  name: developer
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl apply -f dev-rolebinding.yaml
```

---

## Step 5: Test permissions

```bash
# Test what dev-user can do in dev namespace
kubectl auth can-i get pods -n dev \
  --as=system:serviceaccount:dev:dev-user
# → yes

kubectl auth can-i delete pods -n dev \
  --as=system:serviceaccount:dev:dev-user
# → yes

kubectl auth can-i get secrets -n dev \
  --as=system:serviceaccount:dev:dev-user
# → no

# dev-user cannot access production namespace
kubectl auth can-i get pods -n production \
  --as=system:serviceaccount:dev:dev-user
# → no
```

---

## Step 6: Read-only ClusterRole

```yaml
# readonly-clusterrole.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: read-only
rules:
  - apiGroups: ["*"]
    resources: ["*"]
    verbs: ["get", "list", "watch"]
```

```bash
kubectl apply -f readonly-clusterrole.yaml

# Bind to a service account
kubectl create clusterrolebinding readonly-binding \
  --clusterrole=read-only \
  --serviceaccount=dev:dev-user

# Now dev-user can read everywhere
kubectl auth can-i get pods -n production \
  --as=system:serviceaccount:dev:dev-user
# → yes

kubectl auth can-i delete pods -n production \
  --as=system:serviceaccount:dev:dev-user
# → no
```

---

## Step 7: ResourceQuota per namespace

```yaml
# quota.yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: dev
spec:
  hard:
    requests.cpu: "2"
    requests.memory: 4Gi
    limits.cpu: "4"
    limits.memory: 8Gi
    pods: "20"
    services: "10"
```

```bash
kubectl apply -f quota.yaml
kubectl describe resourcequota dev-quota -n dev
```

---

## Step 8: LimitRange

```yaml
# limitrange.yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: dev-limits
  namespace: dev
spec:
  limits:
    - type: Container
      default:
        cpu: 200m
        memory: 128Mi
      defaultRequest:
        cpu: 50m
        memory: 64Mi
      max:
        cpu: "1"
        memory: 512Mi
```

```bash
kubectl apply -f limitrange.yaml

# Deploy a pod without resource specs
kubectl run test-limits --image=nginx:alpine -n dev
kubectl get pod test-limits -n dev -o yaml | grep -A 10 resources
# Shows auto-applied defaults!
```

---

## Step 9: Cleanup

```bash
kubectl delete namespace dev staging production
kubectl delete clusterrole read-only
kubectl delete clusterrolebinding readonly-binding
```

---

## Checkpoint
- [ ] Created Role with specific permissions
- [ ] ServiceAccount bound to Role
- [ ] Verified `kubectl auth can-i` works correctly
- [ ] ResourceQuota limits namespace resources
- [ ] LimitRange applies default requests/limits
