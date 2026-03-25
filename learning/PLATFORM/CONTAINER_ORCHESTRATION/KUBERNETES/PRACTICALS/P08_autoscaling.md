# P08 — HPA & Autoscaling

## Goal
Configure HPA and observe automatic scaling under load.

---

## Step 1: Ensure metrics-server is running

```bash
# Minikube
minikube addons enable metrics-server

# Others
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Verify
kubectl top nodes
kubectl top pods
```

---

## Step 2: Deploy the app with resource requests

```yaml
# hpa-demo.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: php-apache
spec:
  replicas: 1
  selector:
    matchLabels:
      app: php-apache
  template:
    metadata:
      labels:
        app: php-apache
    spec:
      containers:
        - name: php-apache
          image: registry.k8s.io/hpa-example
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 200m          # HPA needs this
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 128Mi
---
apiVersion: v1
kind: Service
metadata:
  name: php-apache
spec:
  selector:
    app: php-apache
  ports:
    - port: 80
```

```bash
kubectl apply -f hpa-demo.yaml
```

---

## Step 3: Create HPA

```yaml
# hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: php-apache-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache
  minReplicas: 1
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
```

```bash
kubectl apply -f hpa.yaml
kubectl get hpa
# php-apache-hpa  php-apache  0%/50%  1  10  1
```

---

## Step 4: Generate load

In a second terminal:
```bash
# Watch HPA in real time
watch kubectl get hpa

# Also watch pods
watch kubectl get pods -l app=php-apache
```

In first terminal — generate load:
```bash
kubectl run load-generator --image=busybox --rm -it -- \
  /bin/sh -c "while true; do wget -q -O- http://php-apache; done"
```

After ~1 minute, you'll see:
```
NAME              REFERENCE            TARGETS   MINPODS   MAXPODS   REPLICAS
php-apache-hpa    Deployment/php-apache   235%/50%   1         10        4
```

---

## Step 5: Remove load and watch scale-down

```bash
# Stop the load-generator (Ctrl+C in the load terminal)

# Watch it scale back down (takes ~5 minutes due to stabilization window)
watch kubectl get hpa
```

---

## Step 6: Configure scale-down behavior

```yaml
spec:
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 60    # Faster scale-down for demo
      policies:
        - type: Percent
          value: 50
          periodSeconds: 30
```

---

## Step 7: PodDisruptionBudget

Ensure minimum availability during scaling/maintenance:

```yaml
# pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: php-apache-pdb
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: php-apache
```

```bash
kubectl apply -f pdb.yaml
kubectl get pdb

# Try to drain a node while app is running
kubectl drain <node-name> --ignore-daemonsets
# PDB ensures at least 1 pod stays up during drain
```

---

## Step 8: Cleanup

```bash
kubectl delete deployment php-apache
kubectl delete service php-apache
kubectl delete hpa php-apache-hpa
kubectl delete pdb php-apache-pdb
```

---

## Checkpoint
- [ ] HPA created and monitoring CPU
- [ ] Load caused scale-up (observed)
- [ ] Load removal caused scale-down (observed)
- [ ] PodDisruptionBudget protects availability
- [ ] Understood stabilization window behavior
