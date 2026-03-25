# P01 — First Swarm Cluster

## Goal
Initialize a single-node swarm, deploy your first service, and verify it works.

## Prerequisites
- Docker Desktop installed
- Terminal access

---

## Lab Steps

### 1. Initialize the Swarm
```bash
docker swarm init
```
Note the join token in the output — you'll use it in P04.

### 2. Verify swarm status
```bash
docker node ls
# Should show 1 node with "Leader" status

docker info | grep -A 5 "Swarm:"
```

### 3. Deploy your first service
```bash
docker service create \
  --name hello-web \
  --replicas 3 \
  --publish 8080:80 \
  nginx:alpine

# Verify
docker service ls
docker service ps hello-web
```

### 4. Test the service
```bash
curl http://localhost:8080
# Should return nginx welcome page
```

### 5. Inspect internals
```bash
# Full service inspection
docker service inspect hello-web --pretty

# Which containers are running?
docker ps --filter name=hello-web

# Container names follow: <stack>_<service>.<replica>.<task-id>
```

### 6. View logs
```bash
docker service logs hello-web
docker service logs -f hello-web
```

### 7. Scale up and down
```bash
# Scale to 5
docker service scale hello-web=5
docker service ps hello-web

# Scale down
docker service scale hello-web=2
docker service ps hello-web
# Watch how tasks are stopped cleanly
```

### 8. Kill a container manually (chaos test)
```bash
# Get a container ID
docker ps --filter name=hello-web -q | head -1

# Kill it
docker kill <container-id>

# Watch swarm restart it automatically
watch docker service ps hello-web
```

### 9. Update the service
```bash
docker service update \
  --image nginx:1.25-alpine \
  hello-web

docker service ps hello-web
# Watch rolling update happen
```

### 10. Clean up
```bash
docker service rm hello-web
docker service ls   # Should be empty
```

---

## Checkpoint Questions
- [ ] What is the difference between a "task" and a "service"?
- [ ] Why did the swarm restart the container after you killed it?
- [ ] How does the rolling update avoid downtime?

## Key Takeaways
- Swarm automatically reschedules failed containers
- Services provide a stable endpoint even as tasks come and go
- `docker service scale` is instantaneous and safe
