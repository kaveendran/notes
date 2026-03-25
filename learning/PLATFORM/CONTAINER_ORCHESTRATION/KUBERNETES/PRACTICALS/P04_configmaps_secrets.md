# P04 — ConfigMaps & Secrets

## Goal
Use ConfigMaps and Secrets to configure an application without hardcoding values.

---

## Step 1: Create ConfigMap

```bash
# From literals
kubectl create configmap app-config \
  --from-literal=LOG_LEVEL=debug \
  --from-literal=MAX_POOL_SIZE=10 \
  --from-literal=CACHE_TTL=300

kubectl describe configmap app-config
kubectl get configmap app-config -o yaml
```

---

## Step 2: Create ConfigMap from file

```bash
# Create a config file
cat > app.properties << 'EOF'
app.name=MyApp
app.version=2.0
feature.dark_mode=true
feature.beta=false
EOF

kubectl create configmap app-properties --from-file=app.properties

# From entire directory
mkdir configs
echo "server { listen 80; }" > configs/nginx.conf
echo "debug=true" > configs/app.conf
kubectl create configmap nginx-configs --from-file=configs/
```

---

## Step 3: Create Secret

```bash
# From literals
kubectl create secret generic db-credentials \
  --from-literal=username=admin \
  --from-literal=password='P@ssw0rd!'

# Verify (shows keys but not values)
kubectl describe secret db-credentials

# Decode a secret value
kubectl get secret db-credentials \
  -o jsonpath='{.data.password}' | base64 -d
echo  # newline
```

---

## Step 4: Use ConfigMap as environment variables

```yaml
# configmap-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-demo
spec:
  containers:
    - name: app
      image: busybox
      command: ["sh", "-c", "env | sort; sleep 3600"]
      envFrom:
        - configMapRef:
            name: app-config
      env:
        - name: USERNAME
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: username
        - name: PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: password
```

```bash
kubectl apply -f configmap-pod.yaml
kubectl logs config-demo
# You should see LOG_LEVEL, MAX_POOL_SIZE, CACHE_TTL, USERNAME, PASSWORD
```

---

## Step 5: Mount ConfigMap as files

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: volume-demo
spec:
  containers:
    - name: app
      image: busybox
      command: ["sh", "-c", "cat /etc/config/app.properties; sleep 3600"]
      volumeMounts:
        - name: config-vol
          mountPath: /etc/config
        - name: secret-vol
          mountPath: /run/secrets
          readOnly: true
  volumes:
    - name: config-vol
      configMap:
        name: app-properties
    - name: secret-vol
      secret:
        secretName: db-credentials
        defaultMode: 0400
```

```bash
kubectl apply -f volume-demo.yaml
kubectl logs volume-demo

# Exec in and verify
kubectl exec -it volume-demo -- sh
ls /etc/config/
cat /etc/config/app.properties
ls /run/secrets/
cat /run/secrets/username
cat /run/secrets/password
exit
```

---

## Step 6: Live ConfigMap update

```bash
# Update configmap
kubectl edit configmap app-config
# Change LOG_LEVEL to info

# Mounted volumes update automatically (within ~60s)
# But env vars do NOT update — pod must restart

kubectl exec -it volume-demo -- cat /etc/config/LOG_LEVEL
# After ~60s: shows new value (info)
```

---

## Step 7: Use in Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: app
          image: nginx:alpine
          envFrom:
            - configMapRef:
                name: app-config
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: password
```

---

## Step 8: Cleanup

```bash
kubectl delete pod config-demo volume-demo
kubectl delete deployment myapp
kubectl delete configmap app-config app-properties nginx-configs
kubectl delete secret db-credentials
```

---

## Checkpoint
- [ ] Created ConfigMap from literals and files
- [ ] Loaded ConfigMap as environment variables
- [ ] Loaded ConfigMap as volume-mounted files
- [ ] Verified secrets are NOT visible in plain text via `kubectl describe`
- [ ] Observed live ConfigMap volume update
