# 15 — Kubernetes: CI/CD Integration

## CI/CD for Kubernetes — The Flow

```
Code Push → CI Build → Test → Build Image → Push Registry
                                                    ↓
                                          CD Deploy to K8s
                                          (kubectl apply / helm upgrade)
```

---

## GitOps (Modern Pattern)

```
Code Repo (app code) → Build → Push image to registry
Git Repo (k8s manifests) → GitOps Controller watches repo
                                        ↓
                              Applies changes to cluster
```

Tools: **ArgoCD**, **FluxCD**

---

## ArgoCD Setup

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Access UI
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Get initial password
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
```

### ArgoCD Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/myapp-k8s
    targetRevision: HEAD
    path: production
    # For Helm charts:
    # chart: myapp
    # helm:
    #   valueFiles:
    #     - values.production.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true         # Delete removed resources
      selfHeal: true      # Fix manual changes
    syncOptions:
      - CreateNamespace=true
```

---

## GitHub Actions → Kubernetes Deployment

```yaml
# .github/workflows/deploy.yml
name: Build and Deploy

on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Build Docker image
        run: |
          docker build -t ${{ secrets.REGISTRY }}/myapp:${{ github.sha }} .

      - name: Push to registry
        run: |
          echo ${{ secrets.REGISTRY_PASSWORD }} | docker login \
            ${{ secrets.REGISTRY }} -u ${{ secrets.REGISTRY_USER }} --password-stdin
          docker push ${{ secrets.REGISTRY }}/myapp:${{ github.sha }}

      - name: Configure kubectl
        uses: azure/k8s-set-context@v3
        with:
          method: kubeconfig
          kubeconfig: ${{ secrets.KUBE_CONFIG }}

      - name: Deploy to Kubernetes
        run: |
          kubectl set image deployment/myapp \
            app=${{ secrets.REGISTRY }}/myapp:${{ github.sha }} \
            -n production

          kubectl rollout status deployment/myapp -n production --timeout=5m

      - name: Notify on failure
        if: failure()
        run: |
          kubectl rollout undo deployment/myapp -n production
```

---

## Helm in CI/CD

```yaml
      - name: Deploy with Helm
        run: |
          helm upgrade --install myapp ./helm/myapp \
            --namespace production \
            --create-namespace \
            --set image.tag=${{ github.sha }} \
            --set image.repository=${{ secrets.REGISTRY }}/myapp \
            --atomic \           # Rollback on failure
            --timeout 5m \
            --wait
```

---

## Kubernetes Manifests in Git (Kustomize)

Structure:
```
k8s/
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── staging/
    │   ├── kustomization.yaml
    │   └── patch-replicas.yaml
    └── production/
        ├── kustomization.yaml
        └── patch-resources.yaml
```

```yaml
# k8s/overlays/production/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
bases:
  - ../../base
namespace: production
images:
  - name: myapp
    newTag: "v2.5.0"     # CI updates this
patches:
  - path: patch-resources.yaml
```

```bash
# Apply with kustomize
kubectl apply -k k8s/overlays/production/

# In CI — update image tag
cd k8s/overlays/production
kustomize edit set image myapp:${{ github.sha }}
git commit -am "Deploy ${{ github.sha }}"
git push
# ArgoCD picks up the change and deploys
```

---

## Rollout Strategies for CI/CD

### Blue/Green Deployment

```bash
# Deploy green (new version)
kubectl apply -f deployment-green.yaml

# Test green
kubectl port-forward service/myapp-green 8080:80

# Switch traffic (update service selector)
kubectl patch service myapp \
  -p '{"spec":{"selector":{"version":"green"}}}'

# Remove blue
kubectl delete deployment myapp-blue
```

### Canary Deployment (Manual)

```yaml
# 90% traffic → stable (90 replicas)
# 10% traffic → canary (10 replicas)
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-stable
spec:
  replicas: 9
  selector:
    matchLabels:
      app: myapp
      track: stable
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: myapp
      track: canary
---
# Service selects BOTH (by app label only)
apiVersion: v1
kind: Service
metadata:
  name: myapp
spec:
  selector:
    app: myapp   # Routes to both stable and canary
```

---

## CI/CD Best Practices

1. **Never deploy from local machine** — all changes through git
2. **Use image digests** (sha256) not just tags in production
3. **Always set `--atomic`** in helm upgrades — auto-rollback on failure
4. **Check rollout status** with timeout in CI
5. **Separate deploy pipelines** for staging vs production
6. **Store kubeconfig as secret** — never commit it
7. **Use RBAC for CI** — CI service account should only have deploy permissions

---

## Congratulations!
You've completed the full theory curriculum.

### Now do the practicals:
→ `PRACTICALS/P01_cluster_setup.md`

### After all practicals, you'll be ready for:
- **CKA** (Certified Kubernetes Administrator)
- **CKAD** (Certified Kubernetes Application Developer)
