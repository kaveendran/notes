# 18 — Health Checks

## Theory

### Container Status vs Health Status

```
docker ps shows two things:
  STATUS: Up X minutes        ← process is running
  STATUS: Up X minutes (healthy) ← process + healthcheck passing
  STATUS: Up X minutes (unhealthy) ← running but healthcheck failing
  STATUS: Up X minutes (starting) ← healthcheck not yet run
```

A container can be "running" but not "healthy". Without health checks, Docker thinks a container that's running but serving errors is fine.

### HEALTHCHECK Instruction

```dockerfile
HEALTHCHECK [OPTIONS] CMD command

Options:
  --interval=DURATION    Time between health checks (default 30s)
  --timeout=DURATION     Time to wait for command to return (default 30s)
  --start-period=DURATION  Grace period after container starts (default 0s)
  --start-interval=DURATION  Check interval during start period (default 5s, Docker 25+)
  --retries=N            Consecutive failures before marking unhealthy (default 3)
```

The healthcheck command returns:
- `0` → healthy
- `1` → unhealthy
- `2` → reserved (treat as unhealthy)

### Common Health Check Patterns

```dockerfile
# HTTP health endpoint
HEALTHCHECK --interval=30s --timeout=10s --start-period=15s --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1

# TCP port check (curl not available)
HEALTHCHECK --interval=30s --timeout=5s \
  CMD nc -z localhost 8080 || exit 1

# PostgreSQL
HEALTHCHECK --interval=10s --timeout=5s --retries=5 \
  CMD pg_isready -U postgres || exit 1

# Redis
HEALTHCHECK --interval=10s --timeout=5s \
  CMD redis-cli ping | grep PONG || exit 1

# MySQL
HEALTHCHECK --interval=10s --timeout=5s \
  CMD mysqladmin ping -h localhost --silent || exit 1

# Custom script
HEALTHCHECK CMD ["/app/healthcheck.sh"]
```

### Health Check in docker run

```bash
docker run -d \
  --health-cmd="curl -f http://localhost:8080/health || exit 1" \
  --health-interval=30s \
  --health-timeout=10s \
  --health-retries=3 \
  --health-start-period=15s \
  myapp
```

### Checking Health Status

```bash
# Quick status
docker ps   # shows (healthy) / (unhealthy) / (starting)

# Detailed health history (last 5 results)
docker inspect CONTAINER --format '{{json .State.Health}}' | python3 -m json.tool

# Health status only
docker inspect CONTAINER --format '{{.State.Health.Status}}'

# Wait until healthy (useful in scripts)
until [ "$(docker inspect CONTAINER --format '{{.State.Health.Status}}')" = "healthy" ]; do
  sleep 2
done
echo "Container is healthy!"
```

### depends_on with health checks (Compose)

```yaml
services:
  api:
    image: myapi
    depends_on:
      db:
        condition: service_healthy   # wait until db healthcheck passes
      redis:
        condition: service_healthy
      migrations:
        condition: service_completed_successfully  # one-off init

  db:
    image: postgres:16-alpine
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 10s

  redis:
    image: redis:7-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5

  migrations:
    image: myapi
    command: python manage.py migrate
    depends_on:
      db:
        condition: service_healthy
    restart: "no"
```

### Startup Ordering: The Real Problem

`depends_on` solves the "service must be running" problem. Health checks solve the "service must be READY" problem.

```
Without health checks:
  db container starts → postgres binary starts → takes 5s to be ready
  api starts → tries to connect → connection refused → crash loop

With health checks + condition: service_healthy:
  db container starts → healthcheck polls pg_isready → waits → healthy
  api starts → db is guaranteed ready → connects successfully
```

### Restart Policies and Health

Docker does NOT automatically restart unhealthy containers. But orchestrators (Swarm, Kubernetes) do. For standalone Docker:

```bash
# Restart policy doesn't respond to health status (only to exit/crash)
docker run --restart=always myapp   # restarts on crash, not on unhealthy

# A container can be unhealthy but running forever if it doesn't exit
# Solution: make your healthcheck kill the app on failure, or use an orchestrator
```

Workaround for standalone: use a process supervisor or `docker run --health-*` with a script that exits the app.

### Writing a Good Health Endpoint

```python
# FastAPI health endpoint
from fastapi import FastAPI, HTTPException
import asyncpg, redis.asyncio as redis

app = FastAPI()

@app.get("/health")
async def health():
    checks = {}
    
    # Check database
    try:
        conn = await asyncpg.connect(DATABASE_URL)
        await conn.execute("SELECT 1")
        await conn.close()
        checks["database"] = "ok"
    except Exception as e:
        checks["database"] = str(e)
    
    # Check cache
    try:
        r = redis.from_url(REDIS_URL)
        await r.ping()
        checks["cache"] = "ok"
    except Exception as e:
        checks["cache"] = str(e)
    
    if all(v == "ok" for v in checks.values()):
        return {"status": "healthy", "checks": checks}
    else:
        raise HTTPException(status_code=503, detail={"status": "unhealthy", "checks": checks})
```

---

## Key Commands Reference

| Command / Config | Purpose |
|---------|---------|
| `HEALTHCHECK CMD` | Dockerfile health check |
| `--health-cmd` | Runtime health check |
| `docker inspect ... Health` | View health history |
| `condition: service_healthy` | Compose dependency wait |
| `condition: service_completed_successfully` | One-off init container wait |

---

## Lab Exercises

**Exercise 1**: Observe health states.
```bash
docker run -d --name health-demo \
  --health-cmd="exit 0" \
  --health-interval=5s \
  --health-retries=2 \
  alpine sleep 1000

# Watch states transition
watch docker ps -a

# After it's healthy, make it fail
docker exec health-demo sh -c "echo failing" > /dev/null  # (simulated)

# To actually make it fail, we need a failing check:
docker rm -f health-demo

docker run -d --name health-fail \
  --health-cmd="exit 1" \
  --health-interval=3s \
  --health-retries=2 \
  alpine sleep 1000

watch docker ps   # watch it go from starting → unhealthy
docker inspect health-fail --format '{{json .State.Health.Log}}' | python3 -m json.tool
docker rm -f health-fail
```

**Exercise 2**: Compose dependency ordering with healthcheck.
```yaml
# /tmp/health-compose.yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: test
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 5s

  waiter:
    image: alpine
    command: sh -c "echo 'DB is ready!' && sleep 10"
    depends_on:
      db:
        condition: service_healthy
```
```bash
docker compose -f /tmp/health-compose.yaml up
# Watch: waiter doesn't start until postgres is healthy
docker compose -f /tmp/health-compose.yaml down -v
```

---

## Gotchas / Traps
- `start_period` is the grace period — failures during this period don't count toward retries. Set it long enough for your app to start but short enough not to delay production deployments unnecessarily.
- The health check command runs **inside the container**. If your container doesn't have `curl`, `curl -f` will fail with `curl not found`, marking the container unhealthy. Use `wget -qO- ... || exit 1` or install curl.
- `condition: service_healthy` in Compose requires the service to have a healthcheck defined. If there's no HEALTHCHECK in the image and no healthcheck in Compose, the condition silently falls back to `service_started`.
- Docker's `--restart` policy does NOT restart on unhealthy state — it only restarts on container exit. An unhealthy running container stays running. Kubernetes handles this differently (liveness probes restart the container).
- Health check stdout/stderr is captured but not shown by `docker logs`. View it with `docker inspect ... .State.Health.Log`.

## Next

→ [[19_MULTI_PLATFORM_BUILDS]] — buildx, QEMU, multi-arch manifests
