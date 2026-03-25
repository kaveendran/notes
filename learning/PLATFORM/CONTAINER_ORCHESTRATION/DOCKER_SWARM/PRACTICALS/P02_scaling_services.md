# P02 — Scaling Services

## Goal
Understand how Swarm distributes tasks, handles load balancing, and responds to failures.

---

## Lab Steps

### 1. Deploy a custom app that shows its hostname
```bash
docker service create \
  --name echo-app \
  --replicas 1 \
  --publish 8080:8080 \
  hashicorp/http-echo \
  -text="Hello from $(hostname)"
```

Better: use a real echo service
```bash
docker service create \
  --name echo-app \
  --replicas 1 \
  --publish 8080:8080 \
  mendhak/http-https-echo:31
```

### 2. Verify single replica
```bash
curl http://localhost:8080
docker service ps echo-app
```

### 3. Scale to 5 replicas
```bash
docker service scale echo-app=5
docker service ps echo-app
```

### 4. See load balancing in action
```bash
# Hit the endpoint multiple times — responses come from different tasks
for i in {1..10}; do
  curl -s http://localhost:8080 | grep hostname
done
```

### 5. Simulate node resource pressure
```bash
# Check resource usage
docker stats --no-stream

# View task distribution
docker service ps echo-app
```

### 6. Remove replicas
```bash
docker service scale echo-app=2
docker service ps echo-app
# Swarm gracefully stops excess tasks
```

### 7. Set resource limits and scale
```bash
docker service update \
  --limit-cpu 0.25 \
  --limit-memory 64M \
  --reserve-memory 32M \
  echo-app

docker service scale echo-app=10
# Swarm will refuse if not enough resources
```

### 8. Clean up
```bash
docker service rm echo-app
```

---

## Bonus: Visualize Distribution

```bash
# Deploy visualizer
docker service create \
  --name visualizer \
  --publish 9000:8080 \
  --constraint 'node.role==manager' \
  --mount type=bind,source=/var/run/docker.sock,target=/var/run/docker.sock \
  dockersamples/visualizer

# Open http://localhost:9000
```

---

## Checkpoint Questions
- [ ] How does Swarm decide which node gets which task?
- [ ] What happens to traffic when you scale from 5 to 2?
- [ ] What is the VIP and why does load balancing work?
