# P03 — Rolling Updates & Rollbacks

## Goal
Deploy a service, perform a zero-downtime rolling update, simulate a failure, and rollback.

---

## Lab Steps

### 1. Deploy v1
```bash
docker service create \
  --name myapp \
  --replicas 4 \
  --publish 8080:80 \
  --update-parallelism 1 \
  --update-delay 10s \
  --update-failure-action rollback \
  nginx:1.23-alpine
```

### 2. Watch update in action
In a separate terminal, keep watching:
```bash
watch -n 1 'docker service ps myapp | head -20'
```

### 3. Perform rolling update to v2
```bash
docker service update \
  --image nginx:1.25-alpine \
  myapp
```

Watch the terminal from step 2 — you'll see:
- Tasks update one at a time (parallelism=1)
- 10s delay between each
- Old tasks shut down after new ones are healthy

### 4. Verify no downtime
In another terminal, hammer the endpoint during update:
```bash
while true; do
  curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080
  sleep 0.5
done
```
You should always see 200 — never a gap.

### 5. Check update history
```bash
docker service inspect myapp --pretty
# Shows PreviousSpec — the version before last update
```

### 6. Rollback manually
```bash
docker service rollback myapp
# Reverts to previous image version

docker service ps myapp
# Watch rollback happening
```

### 7. Simulate a bad deploy (failure action)

First, update rollback config:
```bash
docker service update \
  --update-failure-action rollback \
  --update-monitor 30s \
  --update-max-failure-ratio 0.25 \
  myapp
```

Deploy a bad image:
```bash
docker service update \
  --image nginx:DOES_NOT_EXIST \
  myapp

# Watch what happens — Swarm detects failure and auto-rolls back
watch docker service ps myapp
```

### 8. Control parallelism
```bash
# Update 2 at a time
docker service update \
  --update-parallelism 2 \
  --update-delay 5s \
  --image nginx:1.24-alpine \
  myapp
```

### 9. Clean up
```bash
docker service rm myapp
```

---

## Checkpoint Questions
- [ ] What does `--update-parallelism 2` mean in production terms?
- [ ] Why is `--update-monitor` important?
- [ ] What is the `PreviousSpec` in `docker service inspect`?
- [ ] When would you use `--update-failure-action continue` vs `rollback`?
