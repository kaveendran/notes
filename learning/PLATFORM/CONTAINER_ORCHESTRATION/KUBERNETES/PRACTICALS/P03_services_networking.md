# P03 — Services & Networking

## Goal
Deploy multiple services and verify DNS, load balancing, and network isolation.

---

## Step 1: Deploy backend and frontend

```bash
# Backend (API)
kubectl create deployment api \
  --image=mendhak/http-https-echo:31 \
  --replicas=3
kubectl expose deployment api --port=8080 --target-port=8080

# Frontend
kubectl create deployment frontend \
  --image=nginx:alpine \
  --replicas=2
kubectl expose deployment frontend --port=80 --type=NodePort
```

---

## Step 2: Test ClusterIP DNS

```bash
# Run a test pod inside the cluster
kubectl run curl-test --image=curlimages/curl --rm -it -- sh

# Inside the pod:
# Test DNS resolution
nslookup api
nslookup api.default.svc.cluster.local
nslookup frontend

# Test connectivity
curl http://api:8080
curl http://frontend:80

# Full DNS format works too
curl http://api.default.svc.cluster.local:8080
exit
```

---

## Step 3: Create a ClusterIP service manually

```yaml
# clusterip-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  type: ClusterIP
  selector:
    app: api
  ports:
    - name: http
      port: 80
      targetPort: 8080
```

```bash
kubectl apply -f clusterip-service.yaml
kubectl get endpoints backend  # Shows pod IPs
```

---

## Step 4: LoadBalancer (cloud) or NodePort (local)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-lb
spec:
  type: LoadBalancer    # NodePort for local
  selector:
    app: frontend
  ports:
    - port: 80
      targetPort: 80
```

```bash
kubectl get svc frontend-lb -w
# Watch for EXTERNAL-IP to be assigned (cloud) or use NodePort locally
```

---

## Step 5: Headless Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-headless
spec:
  clusterIP: None
  selector:
    app: api
  ports:
    - port: 8080
```

```bash
kubectl apply -f headless.yaml

# From a test pod, headless DNS returns individual pod IPs
kubectl run dns-test --image=busybox --rm -it -- nslookup api-headless
# Returns: multiple addresses (one per pod)

# vs regular service
kubectl run dns-test --image=busybox --rm -it -- nslookup api
# Returns: single VIP address
```

---

## Step 6: Network Policy

```yaml
# Deny all ingress to api
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-api
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
    - Ingress
```

```bash
kubectl apply -f network-policy.yaml

# Now frontend can't reach api
kubectl run test --image=curlimages/curl --rm -it -- curl http://api:8080
# Should timeout
```

```yaml
# Allow only from frontend
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-api
spec:
  podSelector:
    matchLabels:
      app: api
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - port: 8080
```

```bash
# Now frontend can reach api, but test pod can't
kubectl run test --image=curlimages/curl --rm -it -- curl --max-time 5 http://api:8080
# Should timeout

# Frontend can reach api
kubectl exec -it $(kubectl get pod -l app=frontend -o name | head -1) -- wget -qO- http://api:8080
```

---

## Step 7: Cleanup

```bash
kubectl delete deployment api frontend
kubectl delete service api frontend backend frontend-lb api-headless
kubectl delete networkpolicy deny-all-api allow-frontend-to-api
```

---

## Checkpoint
- [ ] Services resolve by DNS name from inside cluster
- [ ] ClusterIP load balances across pod replicas
- [ ] Headless service returns individual pod IPs
- [ ] NetworkPolicy blocks traffic as expected
- [ ] External access works via NodePort/LoadBalancer
