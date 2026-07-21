# Lab 03 — Full-Stack App with Compose

Parent: [[00_LAB_INDEX]]
Prev: [[LAB_02_MULTISTAGE_GO_BUILD]]
Next: [[LAB_04_PRIVATE_REGISTRY_AND_SIGNING]]

---

## What You'll Build

A complete three-tier application:
- **web**: FastAPI backend (built from Dockerfile)
- **db**: PostgreSQL (with health check + persistent volume)
- **cache**: Redis (with health check)
- **nginx**: Reverse proxy (for frontend + API routing)

All with: health checks, proper startup ordering, network isolation, named volumes, and secrets.

---

## Architecture

```
Browser → nginx:80
             ├── / → static files
             └── /api → web:8000

web:8000 → db:5432 (PostgreSQL)
         → cache:6379 (Redis)

Networks:
  frontend-net: nginx ↔ web
  backend-net:  web ↔ db ↔ cache
```

---

## Project Structure

```bash
mkdir -p docker-lab-03/{app,nginx,init-scripts} && cd docker-lab-03
```

```
docker-lab-03/
├── compose.yaml
├── compose.override.yaml     (dev overrides)
├── Dockerfile
├── requirements.txt
├── .env.example
├── app/
│   └── main.py
├── nginx/
│   └── nginx.conf
└── init-scripts/
    └── 01_init.sql
```

---

## Application Code

`app/main.py`:
```python
from fastapi import FastAPI, HTTPException
from contextlib import asynccontextmanager
import asyncpg, redis.asyncio as aioredis
import os, time

DATABASE_URL = os.environ["DATABASE_URL"]
REDIS_URL = os.environ.get("REDIS_URL", "redis://cache:6379")

db_pool = None
redis_client = None

@asynccontextmanager
async def lifespan(app: FastAPI):
    global db_pool, redis_client
    db_pool = await asyncpg.create_pool(DATABASE_URL, min_size=2, max_size=10)
    redis_client = aioredis.from_url(REDIS_URL, decode_responses=True)
    yield
    await db_pool.close()
    await redis_client.aclose()

app = FastAPI(title="Full Stack Lab", lifespan=lifespan)

@app.get("/api/health")
async def health():
    checks = {}
    try:
        await db_pool.fetchval("SELECT 1")
        checks["database"] = "ok"
    except Exception as e:
        checks["database"] = str(e)
    try:
        await redis_client.ping()
        checks["cache"] = "ok"
    except Exception as e:
        checks["cache"] = str(e)

    status = "healthy" if all(v == "ok" for v in checks.values()) else "degraded"
    return {"status": status, "checks": checks, "uptime": round(time.time())}

@app.get("/api/items")
async def list_items():
    cached = await redis_client.get("items:all")
    if cached:
        return {"source": "cache", "items": cached}
    rows = await db_pool.fetch("SELECT id, name, created_at::text FROM items ORDER BY id")
    items = [dict(r) for r in rows]
    await redis_client.setex("items:all", 60, str(items))
    return {"source": "database", "items": items}

@app.post("/api/items")
async def create_item(name: str):
    await redis_client.delete("items:all")  # invalidate cache
    row = await db_pool.fetchrow(
        "INSERT INTO items (name) VALUES ($1) RETURNING id, name, created_at::text", name
    )
    return dict(row)

@app.delete("/api/items/{item_id}")
async def delete_item(item_id: int):
    result = await db_pool.execute("DELETE FROM items WHERE id = $1", item_id)
    if result == "DELETE 0":
        raise HTTPException(404, "Item not found")
    await redis_client.delete("items:all")
    return {"deleted": item_id}
```

`requirements.txt`:
```
fastapi==0.110.0
uvicorn[standard]==0.29.0
asyncpg==0.29.0
redis==5.0.3
```

`init-scripts/01_init.sql`:
```sql
CREATE TABLE IF NOT EXISTS items (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

INSERT INTO items (name) VALUES
    ('First item'),
    ('Second item'),
    ('Third item');
```

`nginx/nginx.conf`:
```nginx
events { worker_connections 1024; }

http {
    upstream api {
        server web:8000;
    }

    server {
        listen 80;

        location /api/ {
            proxy_pass http://api;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }

        location / {
            return 200 '{"message":"Full Stack Lab running","routes":["/api/items","/api/health"]}';
            add_header Content-Type application/json;
        }
    }
}
```

---

## compose.yaml (Production Config)

```yaml
name: fullstack-lab

services:
  nginx:
    image: nginx:1.25-alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    networks:
      - frontend
    depends_on:
      web:
        condition: service_healthy
    restart: unless-stopped

  web:
    build: .
    environment:
      DATABASE_URL: postgresql://appuser:${DB_PASSWORD}@db:5432/appdb
      REDIS_URL: redis://cache:6379
    networks:
      - frontend
      - backend
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/api/health"]
      interval: 15s
      timeout: 10s
      retries: 3
      start_period: 20s
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: appdb
    volumes:
      - db-data:/var/lib/postgresql/data
      - ./init-scripts:/docker-entrypoint-initdb.d:ro
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d appdb"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 10s
    restart: unless-stopped

  cache:
    image: redis:7-alpine
    command: redis-server --maxmemory 128mb --maxmemory-policy allkeys-lru
    volumes:
      - cache-data:/data
    networks:
      - backend
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
    restart: unless-stopped

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true   # no external internet access from backend

volumes:
  db-data:
  cache-data:
```

## compose.override.yaml (Dev Additions)

```yaml
services:
  web:
    build:
      target: development
    volumes:
      - ./app:/app/app
    command: ["uvicorn", "app.main:app", "--reload", "--host", "0.0.0.0", "--port", "8000"]

  db:
    ports:
      - "5432:5432"   # expose for local DB tools

  cache:
    ports:
      - "6379:6379"   # expose for local Redis tools
```

`.env.example` (copy to `.env`):
```env
DB_PASSWORD=changeme_in_production
```

---

## Dockerfile

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim AS base
WORKDIR /app
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
RUN addgroup --system --gid 1001 appgroup \
    && adduser --system --uid 1001 --gid 1001 --no-create-home appuser

FROM base AS development
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt
COPY --chown=appuser:appgroup . .
USER 1001
CMD ["uvicorn", "app.main:app", "--reload", "--host", "0.0.0.0", "--port", "8000"]

FROM base AS production
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip pip install --no-cache-dir -r requirements.txt
COPY --chown=appuser:appgroup app/ ./app/
USER 1001
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "2"]
```

---

## Run and Test

```bash
# Setup
cp .env.example .env
# Edit .env if desired

# Start the full stack
docker compose up -d

# Watch startup order (db and cache must be healthy before web)
docker compose ps

# Wait for everything to be healthy
docker compose ps   # all should show (healthy)

# Test the API
curl http://localhost/api/health
curl http://localhost/api/items

# Create an item
curl -X POST "http://localhost/api/items?name=TestItem"

# Verify caching: first call = database, second = cache
curl http://localhost/api/items   # {"source":"database",...}
curl http://localhost/api/items   # {"source":"cache",...}

# Test network isolation: web should NOT reach external internet via backend-net
docker compose exec web curl --max-time 5 http://example.com  
# Should fail — backend network is internal: true

# View logs
docker compose logs web -f

# Scale web (no state on web tier)
docker compose up -d --scale web=2   # Note: nginx upstream doesn't auto-discover — for demo only

# Persistence test
docker compose down
docker compose up -d
curl http://localhost/api/items   # data still there (named volume)

# Full teardown
docker compose down -v   # also removes volumes
```

---

## Verification Checklist

- [ ] `docker compose ps` shows all 4 services as `(healthy)`
- [ ] `/api/health` returns `{"status":"healthy"}`
- [ ] Second call to `/api/items` returns `"source":"cache"`
- [ ] After `compose down` + `compose up`, data persists (without `-v`)
- [ ] `docker compose exec web curl http://example.com` fails (isolated backend network)
- [ ] DB accessible locally: `psql postgresql://appuser:changeme_in_production@localhost:5432/appdb` (with `5432:5432` in override)

→ [[LAB_04_PRIVATE_REGISTRY_AND_SIGNING]]
