# P12 — Full Microservices App (Capstone)

## Goal
Deploy a complete multi-service application using everything learned: Deployments, Services, Ingress, Secrets, ConfigMaps, PVC, HPA, and Namespaces.

---

## Architecture: Online Bookstore

```
Internet
    │
[Ingress nginx]
    ├── /         → frontend (React app)
    ├── /api      → api-gateway
    └── /admin    → admin-service

api-gateway
    ├── → user-service (ClusterIP)
    ├── → book-service (ClusterIP)
    └── → order-service (ClusterIP)

book-service → postgres (StatefulSet)
order-service → postgres
               └── redis (cache)
```

---

## Step 1: Create namespace & secrets

```bash
kubectl create namespace bookstore

kubectl create secret generic db-secret \
  --from-literal=password=bookstoredb123 \
  -n bookstore

kubectl create secret generic redis-secret \
  --from-literal=password=redis456 \
  -n bookstore
```

---

## Step 2: ConfigMap

```yaml
# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: bookstore
data:
  LOG_LEVEL: "info"
  DB_NAME: "bookstore"
  DB_USER: "admin"
  REDIS_HOST: "redis"
  REDIS_PORT: "6379"
  API_GATEWAY_URL: "http://api-gateway:3000"
```

```bash
kubectl apply -f configmap.yaml
```

---

## Step 3: Database (PostgreSQL StatefulSet)

```yaml
# postgres.yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
  namespace: bookstore
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
    - port: 5432
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: bookstore
spec:
  selector:
    app: postgres
  ports:
    - port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: bookstore
spec:
  serviceName: postgres-headless
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:15-alpine
          env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: password
            - name: POSTGRES_DB
              valueFrom:
                configMapKeyRef:
                  name: app-config
                  key: DB_NAME
            - name: POSTGRES_USER
              valueFrom:
                configMapKeyRef:
                  name: app-config
                  key: DB_USER
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
          readinessProbe:
            exec:
              command: ["pg_isready", "-U", "admin"]
            initialDelaySeconds: 10
            periodSeconds: 5
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 2Gi
```

---

## Step 4: Redis Cache

```yaml
# redis.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  namespace: bookstore
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:7-alpine
          command:
            - redis-server
            - --requirepass
            - $(REDIS_PASSWORD)
          env:
            - name: REDIS_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: redis-secret
                  key: password
          ports:
            - containerPort: 6379
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 200m
              memory: 256Mi
---
apiVersion: v1
kind: Service
metadata:
  name: redis
  namespace: bookstore
spec:
  selector:
    app: redis
  ports:
    - port: 6379
```

---

## Step 5: Microservices (using nginx as placeholder)

```yaml
# services.yaml
---
# book-service
apiVersion: apps/v1
kind: Deployment
metadata:
  name: book-service
  namespace: bookstore
spec:
  replicas: 2
  selector:
    matchLabels:
      app: book-service
  template:
    metadata:
      labels:
        app: book-service
    spec:
      containers:
        - name: book-service
          image: nginx:alpine
          ports:
            - containerPort: 80
          envFrom:
            - configMapRef:
                name: app-config
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: password
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 256Mi
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: book-service
  namespace: bookstore
spec:
  selector:
    app: book-service
  ports:
    - port: 80
---
# user-service (similar pattern)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
  namespace: bookstore
spec:
  replicas: 2
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
    spec:
      containers:
        - name: user-service
          image: nginx:alpine
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
---
apiVersion: v1
kind: Service
metadata:
  name: user-service
  namespace: bookstore
spec:
  selector:
    app: user-service
  ports:
    - port: 80
```

---

## Step 6: HPA for book-service

```yaml
# hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: book-service-hpa
  namespace: bookstore
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: book-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

---

## Step 7: Ingress

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: bookstore-ingress
  namespace: bookstore
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$2
spec:
  ingressClassName: nginx
  rules:
    - host: bookstore.local
      http:
        paths:
          - path: /books(/|$)(.*)
            pathType: Prefix
            backend:
              service:
                name: book-service
                port:
                  number: 80
          - path: /users(/|$)(.*)
            pathType: Prefix
            backend:
              service:
                name: user-service
                port:
                  number: 80
```

---

## Step 8: Deploy everything

```bash
kubectl apply -f configmap.yaml
kubectl apply -f postgres.yaml
kubectl apply -f redis.yaml
kubectl apply -f services.yaml
kubectl apply -f hpa.yaml
kubectl apply -f ingress.yaml

# Wait for everything
kubectl get all -n bookstore

# Add to /etc/hosts
echo "$(minikube ip)  bookstore.local" | sudo tee -a /etc/hosts

# Test
curl http://bookstore.local/books
curl http://bookstore.local/users
```

---

## Step 9: Verify everything works

```bash
# Check all pods
kubectl get pods -n bookstore -o wide

# Check all services
kubectl get svc -n bookstore

# Check HPA
kubectl get hpa -n bookstore

# Check PVCs
kubectl get pvc -n bookstore

# Check ingress
kubectl get ingress -n bookstore

# View logs
kubectl logs -l app=book-service -n bookstore --tail=20

# Check resource usage
kubectl top pods -n bookstore
```

---

## Step 10: Cleanup

```bash
kubectl delete namespace bookstore
sudo sed -i '/bookstore.local/d' /etc/hosts
```

---

## Congratulations!

You have mastered:
- Docker Swarm for simpler orchestration
- Kubernetes core primitives
- Networking and service discovery
- Storage and stateful applications
- Security (RBAC, Secrets)
- Helm packaging
- Ingress and TLS
- Autoscaling
- Monitoring

### Next Steps to Master Level:
1. **CKA exam** — validate your knowledge
2. **Istio** — service mesh (mTLS, traffic management, observability)
3. **ArgoCD** — GitOps for production
4. **Karpenter** — intelligent node autoscaling
5. **OPA/Gatekeeper** — policy enforcement
6. **Crossplane** — infrastructure as K8s resources
