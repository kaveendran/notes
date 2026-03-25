# P10 — Ingress with TLS

## Goal
Set up Nginx Ingress controller, route traffic to multiple services, and enable TLS.

---

## Step 1: Enable Ingress (Minikube)

```bash
minikube addons enable ingress
kubectl get pods -n ingress-nginx -w
# Wait for ingress-nginx-controller to be Running
```

For Kind:
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.10.0/deploy/static/provider/kind/deploy.yaml
```

---

## Step 2: Deploy two services

```bash
# Service A
kubectl create deployment web-a --image=nginx:alpine
kubectl expose deployment web-a --port=80
kubectl exec -it $(kubectl get pod -l app=web-a -o name) -- \
  sh -c "echo 'App A' > /usr/share/nginx/html/index.html"

# Service B
kubectl create deployment web-b --image=nginx:alpine
kubectl expose deployment web-b --port=80
kubectl exec -it $(kubectl get pod -l app=web-b -o name) -- \
  sh -c "echo 'App B' > /usr/share/nginx/html/index.html"
```

---

## Step 3: Basic Ingress (path-based)

```yaml
# path-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: demo-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
    - http:
        paths:
          - path: /a
            pathType: Prefix
            backend:
              service:
                name: web-a
                port:
                  number: 80
          - path: /b
            pathType: Prefix
            backend:
              service:
                name: web-b
                port:
                  number: 80
```

```bash
kubectl apply -f path-ingress.yaml
kubectl get ingress

# Get minikube IP
INGRESS_IP=$(minikube ip)

# Test routing
curl http://$INGRESS_IP/a
# → App A

curl http://$INGRESS_IP/b
# → App B
```

---

## Step 4: Host-based routing

```bash
# Add fake DNS entries to /etc/hosts
INGRESS_IP=$(minikube ip)
echo "$INGRESS_IP  app-a.local app-b.local" | sudo tee -a /etc/hosts
```

```yaml
# host-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: host-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: app-a.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-a
                port:
                  number: 80
    - host: app-b.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-b
                port:
                  number: 80
```

```bash
kubectl apply -f host-ingress.yaml

curl http://app-a.local
# → App A

curl http://app-b.local
# → App B
```

---

## Step 5: TLS with self-signed certificate

```bash
# Generate self-signed cert
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key \
  -out tls.crt \
  -subj "/CN=app-a.local/O=Demo"

# Create TLS secret
kubectl create secret tls app-a-tls --key tls.key --cert tls.crt
```

```yaml
# tls-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: tls-ingress
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - app-a.local
      secretName: app-a-tls
  rules:
    - host: app-a.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-a
                port:
                  number: 80
```

```bash
kubectl apply -f tls-ingress.yaml

# Test HTTPS (ignore cert warning)
curl -k https://app-a.local
# → App A (served over HTTPS!)

# HTTP redirects to HTTPS
curl -v http://app-a.local
# → 308 redirect to https://
```

---

## Step 6: Rate limiting annotation

```yaml
metadata:
  annotations:
    nginx.ingress.kubernetes.io/limit-rps: "5"
    nginx.ingress.kubernetes.io/limit-connections: "10"
```

```bash
# Test rate limiting
for i in {1..20}; do
  curl -s -o /dev/null -w "%{http_code}\n" http://app-a.local
done
# After 5 req/s → 503 Service Unavailable
```

---

## Cleanup

```bash
kubectl delete ingress demo-ingress host-ingress tls-ingress
kubectl delete deployment web-a web-b
kubectl delete service web-a web-b
kubectl delete secret app-a-tls
rm tls.key tls.crt
sudo sed -i '/app-a.local/d' /etc/hosts
```

---

## Checkpoint
- [ ] Nginx ingress controller running
- [ ] Path-based routing works (/a → service-a, /b → service-b)
- [ ] Host-based routing works (different domains → different services)
- [ ] TLS certificate created and HTTPS working
- [ ] HTTP → HTTPS redirect working
