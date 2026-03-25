# 11 — Kubernetes: Ingress & TLS

## What is Ingress?

Ingress manages **external HTTP/HTTPS access** to services. It acts as a smart reverse proxy.

```
Without Ingress:
  app1 → LoadBalancer (paid cloud LB) → $$$
  app2 → LoadBalancer (another LB)    → $$$

With Ingress:
  app1 ──┐
  app2 ──┤── 1 Ingress Controller (1 LB) → $
  app3 ──┘
```

---

## Ingress vs Service Types

| | NodePort | LoadBalancer | Ingress |
|-|----------|-------------|---------|
| Protocol | Any | Any | HTTP/HTTPS only |
| Host/path routing | No | No | Yes |
| TLS termination | No | No | Yes |
| Cloud LB per service | No | Yes ($$$) | No (shared) |

---

## Install NGINX Ingress Controller

```bash
# Cloud (creates a cloud LoadBalancer)
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.10.0/deploy/static/provider/cloud/deploy.yaml

# Local/minikube
minikube addons enable ingress

# Check it's running
kubectl get pods -n ingress-nginx
kubectl get service -n ingress-nginx
```

---

## Basic Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
  namespace: default
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
    - host: myapp.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-service
                port:
                  number: 80
```

---

## Path-Based Routing

```yaml
spec:
  rules:
    - host: example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-service
                port:
                  number: 3000
          - path: /static
            pathType: Prefix
            backend:
              service:
                name: static-service
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-service
                port:
                  number: 80
```

---

## Host-Based Routing (Virtual Hosting)

```yaml
spec:
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: api-service
                port:
                  number: 3000

    - host: www.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-service
                port:
                  number: 80

    - host: admin.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: admin-service
                port:
                  number: 8080
```

---

## TLS / HTTPS

### Step 1: Create TLS secret
```bash
# Self-signed (dev)
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key \
  -out tls.crt \
  -subj "/CN=example.com"

kubectl create secret tls example-tls \
  --key tls.key \
  --cert tls.crt
```

### Step 2: Add TLS to Ingress
```yaml
spec:
  tls:
    - hosts:
        - example.com
        - api.example.com
      secretName: example-tls
  rules:
    - host: example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-service
                port:
                  number: 80
```

---

## cert-manager (Auto TLS from Let's Encrypt)

```bash
# Install cert-manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.14.0/cert-manager.yaml
```

```yaml
# Create ClusterIssuer for Let's Encrypt
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: admin@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
      - http01:
          ingress:
            class: nginx
```

```yaml
# Ingress with auto TLS
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  tls:
    - hosts:
        - example.com
      secretName: example-com-tls    # cert-manager creates this
  rules:
    - host: example.com
      ...
```

---

## Common Nginx Ingress Annotations

```yaml
annotations:
  # Rate limiting
  nginx.ingress.kubernetes.io/limit-rps: "10"

  # Request size
  nginx.ingress.kubernetes.io/proxy-body-size: "50m"

  # CORS
  nginx.ingress.kubernetes.io/enable-cors: "true"
  nginx.ingress.kubernetes.io/cors-allow-origin: "https://example.com"

  # Redirect HTTP to HTTPS
  nginx.ingress.kubernetes.io/ssl-redirect: "true"

  # Basic auth
  nginx.ingress.kubernetes.io/auth-type: basic
  nginx.ingress.kubernetes.io/auth-secret: basic-auth

  # Timeouts
  nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"

  # Rewrite target
  nginx.ingress.kubernetes.io/rewrite-target: /$2
```

---

## Next Steps
→ `12_AUTOSCALING.md` — HPA, VPA, and KEDA
