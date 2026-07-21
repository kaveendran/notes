# Lab 01 — Containerize a FastAPI App

Parent: [[00_LAB_INDEX]]
Next: [[LAB_02_MULTISTAGE_GO_BUILD]]

---

## What You'll Build

A production-ready containerized FastAPI application with:
- Multi-stage Dockerfile (dev + production targets)
- Non-root user
- Health check endpoint
- Proper dependency caching
- `.dockerignore`
- Compose for local development

---

## Why This Matters

Most tutorials show you a 3-line Dockerfile that "works". Production requires: proper layer caching (fast rebuilds), non-root user (security), health checks (orchestration), and a clean separation of dev vs prod config.

---

## Step 1: The Application

```bash
mkdir -p docker-lab-01/app && cd docker-lab-01
```

`app/main.py`:
```python
from fastapi import FastAPI
from contextlib import asynccontextmanager
import time

app = FastAPI(title="Docker Lab API")

start_time = time.time()

@app.get("/")
def root():
    return {"message": "Hello from Docker Lab 01", "version": "1.0"}

@app.get("/health")
def health():
    uptime = time.time() - start_time
    return {"status": "healthy", "uptime_seconds": round(uptime, 2)}

@app.get("/items/{item_id}")
def get_item(item_id: int, q: str = None):
    return {"item_id": item_id, "query": q}
```

`requirements.txt`:
```
fastapi==0.110.0
uvicorn[standard]==0.29.0
```

`requirements-dev.txt`:
```
-r requirements.txt
pytest==8.1.0
httpx==0.27.0
```

`app/test_main.py`:
```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_root():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json()["version"] == "1.0"

def test_health():
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json()["status"] == "healthy"

def test_item():
    response = client.get("/items/42?q=test")
    assert response.status_code == 200
    assert response.json()["item_id"] == 42
```

---

## Step 2: The Dockerfile

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim AS base
WORKDIR /app

# Install system deps (rarely changes — near top for cache)
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*

# Create non-root user
RUN addgroup --system --gid 1001 appgroup \
    && adduser --system --uid 1001 --gid 1001 --no-create-home appuser

# ---- Development stage ----
FROM base AS development
COPY requirements-dev.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements-dev.txt
COPY --chown=appuser:appgroup . .
USER 1001
CMD ["uvicorn", "app.main:app", "--reload", "--host", "0.0.0.0", "--port", "8000"]

# ---- Production stage ----
FROM base AS production
# Copy deps separately for cache efficiency
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install --no-cache-dir -r requirements.txt

# Copy app code (changes most often — last)
COPY --chown=appuser:appgroup app/ ./app/

USER 1001

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=10s --start-period=15s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "2"]
```

---

## Step 3: .dockerignore

```dockerignore
.git
.gitignore
*.md
.env
.env.*
__pycache__/
*.pyc
*.pyo
.pytest_cache/
.mypy_cache/
dist/
build/
*.egg-info/
.venv/
venv/
.tox/
```

---

## Step 4: Compose for Development

`compose.yaml`:
```yaml
services:
  api:
    build:
      context: .
      target: development
    ports:
      - "8000:8000"
    volumes:
      - ./app:/app/app      # live reload
    environment:
      - PYTHONUNBUFFERED=1
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 10s
      timeout: 5s
      retries: 3
      start_period: 5s
```

---

## Step 5: Build and Test

```bash
# Development workflow
docker compose up -d
curl http://localhost:8000
curl http://localhost:8000/health

# Verify live reload: edit app/main.py, change the message
# Curl again — reflects immediately

# Run tests inside container
docker compose run --rm api pytest app/test_main.py -v

# Stop dev environment
docker compose down

# Build production image
docker build --target production -t fastapi-lab:v1.0 .

# Test production image
docker run -d --name prod-test -p 8001:8000 fastapi-lab:v1.0

# Wait for health
until [ "$(docker inspect prod-test --format '{{.State.Health.Status}}')" = "healthy" ]; do
  echo "Waiting for healthy..."; sleep 3
done

curl http://localhost:8001/health

# Verify non-root
docker exec prod-test id   # should show uid=1001

# Check size
docker images fastapi-lab:v1.0

docker rm -f prod-test
```

---

## Verification Checklist

You got it right when:
- [ ] `docker compose up` starts the dev server with live reload
- [ ] Editing `app/main.py` reflects without restarting the container
- [ ] Tests pass: `docker compose run --rm api pytest`
- [ ] Production image shows `uid=1001` in `docker exec ... id`
- [ ] Production container reaches `(healthy)` state
- [ ] Image size is < 200MB
- [ ] `docker history fastapi-lab:v1.0` doesn't show any secrets or credentials

---

## What's Next

→ [[LAB_02_MULTISTAGE_GO_BUILD]] — Multi-stage build with a Go binary → 8MB image
