# 15 — FastAPI: Production Deployment

## Gunicorn + Uvicorn Workers

```bash
# Production server
gunicorn app.main:app \
  --workers 4 \
  --worker-class uvicorn.workers.UvicornWorker \
  --bind 0.0.0.0:8000 \
  --timeout 120 \
  --keep-alive 5 \
  --access-logfile - \
  --error-logfile - \
  --log-level warning
```

**Workers formula:** `(2 × CPU cores) + 1`

---

## Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

# System deps
RUN apt-get update && apt-get install -y \
    libpq-dev gcc \
    && rm -rf /var/lib/apt/lists/*

# Python deps (separate layer for caching)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# App code
COPY . .

# Non-root user
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

EXPOSE 8000

CMD ["gunicorn", "app.main:app", \
     "--workers", "4", \
     "--worker-class", "uvicorn.workers.UvicornWorker", \
     "--bind", "0.0.0.0:8000"]
```

---

## docker-compose.yml (Full Stack)

```yaml
version: "3.8"

services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgresql+asyncpg://postgres:${POSTGRES_PASSWORD}@postgres/mydb
      REDIS_URL: redis://redis:6379
      SECRET_KEY: ${SECRET_KEY}
      DEBUG: "false"
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped

  worker:
    build: .
    command: celery -A app.worker worker --loglevel=warning --concurrency=4
    environment:
      DATABASE_URL: postgresql+asyncpg://postgres:${POSTGRES_PASSWORD}@postgres/mydb
      REDIS_URL: redis://redis:6379
    depends_on:
      - postgres
      - redis
    restart: unless-stopped

  beat:
    build: .
    command: celery -A app.worker beat --loglevel=warning
    depends_on:
      - redis
    restart: unless-stopped

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: mydb
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    command: redis-server --maxmemory 256mb --maxmemory-policy allkeys-lru
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
      - ./nginx/certs:/etc/nginx/certs
    depends_on:
      - api

volumes:
  postgres_data:
  redis_data:
```

---

## Nginx Config

```nginx
# nginx/nginx.conf
events {}
http {
  upstream api {
    server api:8000;
  }

  server {
    listen 80;
    server_name myapi.com;
    return 301 https://$server_name$request_uri;
  }

  server {
    listen 443 ssl http2;
    server_name myapi.com;

    ssl_certificate /etc/nginx/certs/cert.pem;
    ssl_certificate_key /etc/nginx/certs/key.pem;

    client_max_body_size 10M;

    location / {
      proxy_pass http://api;
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto $scheme;
      proxy_read_timeout 120s;
    }

    location /ws {
      proxy_pass http://api;
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
      proxy_read_timeout 86400s;
    }
  }
}
```

---

## Environment Variables Management

```bash
# .env (never commit to git!)
POSTGRES_PASSWORD=supersecretpassword
SECRET_KEY=your-256-bit-secret-key
AWS_ACCESS_KEY_ID=AKIA...
AWS_SECRET_ACCESS_KEY=...

# Generate secret key
python -c "import secrets; print(secrets.token_hex(32))"
```

---

## Logging Configuration

```python
# app/logging_config.py
import logging.config

LOGGING_CONFIG = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "json": {
            "()": "pythonjsonlogger.jsonlogger.JsonFormatter",
            "format": "%(asctime)s %(name)s %(levelname)s %(message)s",
        },
    },
    "handlers": {
        "console": {
            "class": "logging.StreamHandler",
            "formatter": "json",
        },
    },
    "root": {
        "level": "INFO",
        "handlers": ["console"],
    },
    "loggers": {
        "uvicorn": {"level": "WARNING"},
        "sqlalchemy.engine": {"level": "WARNING"},
    },
}

logging.config.dictConfig(LOGGING_CONFIG)
```

---

## Database Connection Pooling

```python
engine = create_async_engine(
    settings.DATABASE_URL,
    pool_size=10,          # Persistent connections
    max_overflow=20,       # Extra connections under load
    pool_timeout=30,       # Wait this long for connection
    pool_recycle=3600,     # Recycle every hour
    pool_pre_ping=True,    # Verify connection health
)
```

---

## Production Checklist

```
Security:
  [x] DEBUG=False in production
  [x] HTTPS only (redirect HTTP)
  [x] Security headers middleware
  [x] Rate limiting on all endpoints
  [x] Docs hidden (/docs disabled)
  [x] Secrets via env vars, never hardcoded
  [x] Dependencies pinned (pip freeze)

Performance:
  [x] Async DB (asyncpg driver)
  [x] Connection pooling configured
  [x] Redis caching for expensive queries
  [x] GZip middleware enabled
  [x] Static files served by nginx, not Python

Reliability:
  [x] Health check endpoint
  [x] Graceful shutdown handling
  [x] Alembic migrations run before startup
  [x] DB connection retry logic
  [x] Celery with retry on failure

Observability:
  [x] Structured JSON logging
  [x] Request ID in every log
  [x] Response time logged
  [x] Error alerting (Sentry)
  [x] Metrics endpoint (/metrics for Prometheus)
```

---

## Sentry Integration

```python
import sentry_sdk
from sentry_sdk.integrations.fastapi import FastApiIntegration
from sentry_sdk.integrations.sqlalchemy import SqlalchemyIntegration

sentry_sdk.init(
    dsn=settings.SENTRY_DSN,
    integrations=[FastApiIntegration(), SqlalchemyIntegration()],
    traces_sample_rate=0.1,   # 10% of requests traced
    environment=settings.ENVIRONMENT,
)
```

---

## Congratulations on Phase 1!
Next phase: SQLAlchemy deep dive
→ `../SQLALCHEMY/01_INTRO.md`
