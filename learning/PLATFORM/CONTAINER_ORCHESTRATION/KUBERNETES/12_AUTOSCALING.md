# 12 — Kubernetes: Autoscaling — HPA, VPA, KEDA

## Three Types of Autoscaling

| Type               | What It Scales            | Based On                              |
| ------------------ | ------------------------- | ------------------------------------- |
| HPA                | Pod replicas (horizontal) | CPU, memory, custom metrics           |
| VPA                | Pod CPU/memory requests   | Historical usage                      |
| Cluster Autoscaler | Nodes                     | Unschedulable pods                    |
| KEDA               | Pod replicas              | External event sources (queues, etc.) |
|                    |                           |                                       |

---

## HPA — Horizontal Pod Autoscaler

Automatically scales the number of pod replicas.

### Prerequisites: Metrics Server

```bash
# Install metrics-server
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Verify
kubectl top pods
kubectl top nodes
```

### Basic HPA (CPU-based)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api
  minReplicas: 2
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70    # Target 70% CPU
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
```

```bash
# Or create imperatively
kubectl autoscale deployment api \
  --cpu-percent=70 \
  --min=2 \
  --max=20

# Check HPA status
kubectl get hpa
kubectl describe hpa api-hpa
```

### HPA with Custom Metrics

```yaml
metrics:
  - type: Pods
    pods:
      metric:
        name: http_requests_per_second
      target:
        type: AverageValue
        averageValue: "1000"

  - type: External
    external:
      metric:
        name: queue_messages_ready
        selector:
          matchLabels:
            queue: worker-queue
      target:
        type: AverageValue
        averageValue: "30"
```

### HPA Behavior Tuning

```yaml
behavior:
  scaleDown:
    stabilizationWindowSeconds: 300    # Wait 5min before scaling down
    policies:
      - type: Percent
        value: 10                       # Scale down max 10% at once
        periodSeconds: 60
  scaleUp:
    stabilizationWindowSeconds: 0      # Scale up immediately
    policies:
      - type: Pods
        value: 4                        # Add max 4 pods at once
        periodSeconds: 15
```

---

## VPA — Vertical Pod Autoscaler

Adjusts CPU/memory requests based on actual usage.

```bash
# Install VPA (not built-in)
git clone https://github.com/kubernetes/autoscaler.git
cd autoscaler/vertical-pod-autoscaler
./hack/vpa-up.sh
```

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: api-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api
  updatePolicy:
    updateMode: "Auto"     # Auto | Initial | Off (recommendation only)
  resourcePolicy:
    containerPolicies:
      - containerName: api
        minAllowed:
          cpu: 100m
          memory: 128Mi
        maxAllowed:
          cpu: "2"
          memory: 2Gi
```

> Do NOT use HPA and VPA (in Auto mode) together on the same deployment for CPU/memory — they conflict.

---

## KEDA — Kubernetes Event-Driven Autoscaling

Scale to zero based on external event sources: Kafka, SQS, Redis, HTTP, etc.

```bash
# Install KEDA
helm repo add kedacore https://kedacore.github.io/charts
helm install keda kedacore/keda --namespace keda --create-namespace
```

### KEDA with AWS SQS

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: worker-scaler
spec:
  scaleTargetRef:
    name: worker-deployment
  minReplicaCount: 0          # Scale to ZERO when no messages
  maxReplicaCount: 50
  triggers:
    - type: aws-sqs-queue
      metadata:
        queueURL: https://sqs.us-east-1.amazonaws.com/123456789/my-queue
        queueLength: "10"     # One pod per 10 messages
        awsRegion: us-east-1
```

### KEDA with Kafka

```yaml
triggers:
  - type: kafka
    metadata:
      bootstrapServers: kafka:9092
      consumerGroup: my-group
      topic: my-topic
      lagThreshold: "50"     # One pod per 50 messages lag
```

### KEDA with HTTP (scale to zero on traffic)

```yaml
triggers:
  - type: http
    metadata:
      targetPendingRequests: "100"
```

---

## Cluster Autoscaler

Adds/removes nodes based on pending pods:

```bash
# AWS EKS example
helm repo add autoscaler https://kubernetes.github.io/autoscaler
helm install cluster-autoscaler autoscaler/cluster-autoscaler \
  --set autoDiscovery.clusterName=my-cluster \
  --set awsRegion=us-east-1
```

Add annotation to node group:
```
k8s.io/cluster-autoscaler/enabled: "true"
k8s.io/cluster-autoscaler/my-cluster: "owned"
```

---

## Autoscaling Best Practices

1. Always set **resource requests** — HPA needs them
2. Use **stabilizationWindowSeconds** to prevent flapping
3. **HPA + KEDA** work well together (KEDA adds event-source scaling)
4. Set **minReplicas ≥ 2** for production (no single point of failure)
5. Use **PodDisruptionBudget** with autoscaling:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api-pdb
spec:
  minAvailable: 2    # Always keep at least 2 pods running
  selector:
    matchLabels:
      app: api
```

---

## Next Steps
→ `13_STATEFULSETS.md` — Running stateful applications
