# Lab 09 — Debugging Broken Containers

Parent: [[00_LAB_INDEX]]
Prev: [[LAB_08_PRODUCTION_MONITORING]]
Next: [[LAB_10_CAPSTONE_MICROSERVICES]]

---

## What You'll Build

A structured debugging lab with 6 broken containers. Each scenario is a real failure pattern you'll encounter in production. Your job: diagnose and fix each one.

---

## Setup: Run All Broken Containers

```bash
mkdir -p docker-lab-09 && cd docker-lab-09
```

---

## Scenario 1: Container Exits Immediately

```bash
# Start a "broken" container
docker run -d --name scenario1 python:3.12-slim python myapp.py
```

### Your Task
Figure out why it exits and what the error is.

### Debug Steps

```bash
# Step 1: Check status
docker ps -a | grep scenario1
# Status: Exited (2) X seconds ago

# Step 2: Check exit code
docker inspect scenario1 --format '{{.State.ExitCode}}'
# 2 = general error

# Step 3: Check logs
docker logs scenario1
# "python: can't open file '/myapp.py': [Errno 2] No such file or directory"

# Step 4: The fix
# myapp.py doesn't exist in the container. Either COPY it or run a different command.
docker run --rm python:3.12-slim python -c "print('fixed')"
```

**Root cause**: The file `myapp.py` wasn't copied into the image.

```bash
docker rm scenario1
```

---

## Scenario 2: OOM Kill

```bash
docker run -d --name scenario2 --memory=32m python:3.12-slim python3 -c "
data = []
while True:
    data.append(b'x' * 1024 * 1024)
"
```

### Debug Steps

```bash
# Wait 10 seconds, then investigate
sleep 12

docker ps -a | grep scenario2
# Exited (137) — 137 = killed by signal 9

docker inspect scenario2 --format '{{.State.OOMKilled}}'
# true

docker inspect scenario2 --format '{{.State.ExitCode}}'
# 137

# On Linux, also check:
dmesg | grep -i "oom\|killed process" | tail -5

# Fix: increase memory limit or fix the memory leak
docker rm scenario2
```

**Root cause**: Application allocates unbounded memory. Fix by increasing limit AND fixing the leak.

---

## Scenario 3: Network Connectivity Issue

```bash
# Two containers that can't talk to each other
docker run -d --name db-broken postgres:16-alpine \
  -e POSTGRES_PASSWORD=test

docker run -d --name app-broken --link db-broken:db \
  alpine sh -c "apk add postgresql-client && psql -h db -U postgres -c 'SELECT 1'"
```

### Debug Steps

```bash
docker logs app-broken
# "could not connect to server: Connection refused"

# Check network
docker inspect app-broken --format '{{json .NetworkSettings.Networks}}' | python3 -m json.tool
docker inspect db-broken --format '{{json .NetworkSettings.Networks}}' | python3 -m json.tool
# Both on default bridge — they can communicate by IP but not by name reliably

# Check if db is ready
docker inspect db-broken --format '{{.State.Status}}'
# The app started before postgres was ready — timing issue

# Fix: use user-defined network + wait for DB to be healthy
docker rm -f db-broken app-broken

docker network create debug-net

docker run -d --name db-fixed --network debug-net \
  -e POSTGRES_PASSWORD=test \
  --health-cmd "pg_isready -U postgres" \
  --health-interval 5s \
  postgres:16-alpine

# Wait until healthy
until [ "$(docker inspect db-fixed --format '{{.State.Health.Status}}')" = "healthy" ]; do
  echo "Waiting..."; sleep 2
done

docker run --rm --network debug-net alpine sh -c \
  "apk add --no-cache postgresql-client && psql -h db-fixed -U postgres -c 'SELECT 1' -d postgres"

docker rm -f db-fixed
docker network rm debug-net
```

**Root cause**: Container started before dependency was ready. Fix: health checks + `depends_on condition: service_healthy`.

---

## Scenario 4: Permission Denied Inside Container

```bash
# Create a file owned by root
mkdir -p /tmp/scenario4-data
echo "important data" > /tmp/scenario4-data/config.txt
chmod 600 /tmp/scenario4-data/config.txt  # root only

docker run -d --name scenario4 \
  --user 1000:1000 \
  -v /tmp/scenario4-data:/app/data \
  alpine sh -c "cat /app/data/config.txt && sleep 1000"
```

### Debug Steps

```bash
docker logs scenario4
# "cat: /app/data/config.txt: Permission denied"

# Check file ownership on host
ls -la /tmp/scenario4-data/
# -rw------- 1 root root ... config.txt (or your user)

# Check what user the container runs as
docker inspect scenario4 --format '{{.Config.User}}'
# 1000:1000

# The file is owned by root (or another user), container runs as 1000 → denied

# Fix option 1: Change host file permissions
chmod 644 /tmp/scenario4-data/config.txt
docker restart scenario4
docker logs scenario4   # should work now

# Fix option 2: Match UIDs
# chown 1000:1000 /tmp/scenario4-data/config.txt

# Fix option 3: Use named volumes with proper init in entrypoint

docker rm -f scenario4
```

**Root cause**: Mismatch between container uid and host file ownership.

---

## Scenario 5: Port Already in Use

```bash
# Start a container on port 5432
docker run -d --name postgres-first -p 5432:5432 \
  -e POSTGRES_PASSWORD=test postgres:16-alpine

# Try to start another on same port
docker run -d --name postgres-second -p 5432:5432 \
  -e POSTGRES_PASSWORD=test postgres:16-alpine
```

### Debug Steps

```bash
# postgres-second fails to start
docker ps -a | grep postgres-second
# Status: Created (never started) or Exited

docker logs postgres-second
# docker: Error response from daemon: driver failed programming external connectivity:
# Bind for 0.0.0.0:5432 failed: port is already allocated

# Find what's using the port
ss -tlnp | grep 5432    # on host
docker ps --filter publish=5432   # which container has it

# Fix: use different host port
docker run -d --name postgres-second -p 5433:5432 \
  -e POSTGRES_PASSWORD=test postgres:16-alpine

docker rm -f postgres-first postgres-second
```

**Root cause**: Two containers can't bind the same host port. Use different host ports or remove the binding and use internal networking.

---

## Scenario 6: Unhealthy but Running

```bash
# Container that's running but serving errors
docker run -d --name scenario6 \
  --health-cmd="exit 1" \
  --health-interval=5s \
  --health-retries=2 \
  --health-start-period=0s \
  nginx:alpine
```

### Debug Steps

```bash
# Shows as running but unhealthy
docker ps | grep scenario6
# Up X seconds (unhealthy)

# Inspect health history
docker inspect scenario6 --format '{{json .State.Health}}' | python3 -m json.tool
# Shows: Status: unhealthy, FailingStreak: N, Log with exit codes

# Check what the health command actually does
docker inspect scenario6 --format '{{.Config.Healthcheck}}'

# Check the application is actually running despite failing health check
curl http://localhost  # (if nginx port was published)

# Fix: correct the health check command
docker rm -f scenario6

docker run -d --name scenario6-fixed \
  --health-cmd="curl -f http://localhost/ || exit 1" \
  --health-interval=10s \
  -p 8080:80 \
  nginx:alpine

watch docker ps   # observe: starting → healthy
docker rm -f scenario6-fixed
```

**Root cause**: Wrong health check command. Container is running fine but health check was broken.

---

## Full Debugging Toolkit Reference

```bash
# Check why a container died
docker ps -a                                          # see exit status
docker logs CONTAINER --tail 50                       # last output
docker inspect CONTAINER | grep -A3 '"State"'        # state details
docker inspect CONTAINER --format '{{.State.ExitCode}}'
docker inspect CONTAINER --format '{{.State.OOMKilled}}'
docker inspect CONTAINER --format '{{json .State.Health}}' | python3 -m json.tool

# Network debugging
docker inspect CONTAINER --format '{{json .NetworkSettings.Networks}}'
docker network inspect NETWORK
nsenter -t $(docker inspect CONTAINER --format '{{.State.Pid}}') -n ss -tlnp

# Filesystem debugging
docker exec CONTAINER ls -la /path/to/check
docker inspect CONTAINER --format '{{json .Mounts}}'
ls $(docker inspect CONTAINER --format '{{.GraphDriver.Data.UpperDir}}')

# Process debugging
docker top CONTAINER
docker stats CONTAINER --no-stream
docker exec CONTAINER ps aux

# Enter namespace from host (even without shell in container)
PID=$(docker inspect CONTAINER --format '{{.State.Pid}}')
nsenter -t $PID --all sh   # requires tools on HOST

# Debug sidecar approach (netshoot)
docker run -it --rm \
  --network container:TARGET \
  --pid container:TARGET \
  nicolaka/netshoot
```

---

## Debugging Decision Tree

```
Container won't start?
  → docker logs → what error?
  → docker inspect → exit code?
  
Exit code 137?
  → OOMKilled: true? → increase memory limit
  → Signal 9? → host killed it (OOM or manual)

Exit code 127?
  → Command not found — wrong CMD or missing binary in image

Permission denied?
  → docker exec ... id → what user?
  → ls -la on host side → who owns the files?
  → Match UIDs or fix permissions

Can't connect to other container?
  → Same network? → docker network inspect
  → DNS resolving? → docker exec ... ping other-container
  → Service ready? → health check status

Port conflict?
  → ss -tlnp | grep PORT → who has it?
  → Use different host port or remove -p and use internal network
```

---

## Verification Checklist

- [ ] Scenario 1: Identified "no such file" error from logs
- [ ] Scenario 2: Confirmed OOMKilled: true and exit code 137
- [ ] Scenario 3: Fixed with user-defined network + health check wait
- [ ] Scenario 4: Fixed permission issue by matching UID or changing permissions
- [ ] Scenario 5: Fixed port conflict by using different host port
- [ ] Scenario 6: Fixed unhealthy healthcheck command

→ [[LAB_10_CAPSTONE_MICROSERVICES]]
