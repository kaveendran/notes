# 08 — FastAPI: Middleware

## What is Middleware?

Middleware intercepts every request before it reaches your route handler and every response before it's sent back.

```
Client Request
    ↓
Middleware 1 (CORS)
    ↓
Middleware 2 (Auth logging)
    ↓
Middleware 3 (Request ID)
    ↓
Route Handler
    ↓
Middleware 3 (add headers)
    ↓
Middleware 2 (log response time)
    ↓
Middleware 1 (CORS headers)
    ↓
Client Response
```

---

## CORS Middleware

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://myapp.com", "http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE", "PATCH"],
    allow_headers=["Authorization", "Content-Type"],
    expose_headers=["X-Request-ID"],
    max_age=600,   # Cache preflight for 10 minutes
)

# Dev: allow all origins
# allow_origins=["*"]
# Note: Cannot use allow_credentials=True with allow_origins=["*"]
```

---

## Custom Middleware — Request ID & Timing

```python
import time
import uuid
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.requests import Request
from starlette.responses import Response


class RequestIDMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next) -> Response:
        request_id = str(uuid.uuid4())
        request.state.request_id = request_id

        start_time = time.perf_counter()
        response = await call_next(request)
        process_time = time.perf_counter() - start_time

        response.headers["X-Request-ID"] = request_id
        response.headers["X-Process-Time"] = f"{process_time:.4f}s"
        return response


app.add_middleware(RequestIDMiddleware)
```

---

## Logging Middleware

```python
import logging
import json

logger = logging.getLogger("api.access")


class AccessLogMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next) -> Response:
        start = time.perf_counter()

        response = await call_next(request)

        duration = time.perf_counter() - start
        log_data = {
            "method": request.method,
            "path": request.url.path,
            "status": response.status_code,
            "duration_ms": round(duration * 1000, 2),
            "client_ip": request.client.host if request.client else None,
            "request_id": getattr(request.state, "request_id", None),
        }

        if response.status_code >= 500:
            logger.error(json.dumps(log_data))
        elif response.status_code >= 400:
            logger.warning(json.dumps(log_data))
        else:
            logger.info(json.dumps(log_data))

        return response
```

---

## Security Headers Middleware

```python
class SecurityHeadersMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next) -> Response:
        response = await call_next(request)
        response.headers["X-Content-Type-Options"] = "nosniff"
        response.headers["X-Frame-Options"] = "DENY"
        response.headers["X-XSS-Protection"] = "1; mode=block"
        response.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
        response.headers["Referrer-Policy"] = "strict-origin-when-cross-origin"
        response.headers["Permissions-Policy"] = "geolocation=(), microphone=()"
        response.headers["Content-Security-Policy"] = (
            "default-src 'self'; "
            "script-src 'self'; "
            "style-src 'self' 'unsafe-inline'; "
        )
        return response
```

---

## GZip Compression

```python
from fastapi.middleware.gzip import GZipMiddleware

app.add_middleware(GZipMiddleware, minimum_size=1000)  # Compress responses > 1KB
```

---

## Trusted Hosts Middleware

```python
from fastapi.middleware.trustedhost import TrustedHostMiddleware

app.add_middleware(
    TrustedHostMiddleware,
    allowed_hosts=["myapi.com", "*.myapi.com", "localhost"],
)
```

---

## Rate Limiting Middleware (with Redis)

```python
from redis.asyncio import Redis
import time

class RateLimitMiddleware(BaseHTTPMiddleware):
    def __init__(self, app, redis: Redis, calls: int = 100, period: int = 60):
        super().__init__(app)
        self.redis = redis
        self.calls = calls
        self.period = period

    async def dispatch(self, request: Request, call_next) -> Response:
        # Skip rate limiting for health checks
        if request.url.path in ["/health", "/metrics"]:
            return await call_next(request)

        client_ip = request.client.host
        key = f"rate_limit:{client_ip}"
        now = int(time.time())
        window_start = now - self.period

        # Sliding window using Redis sorted set
        pipe = self.redis.pipeline()
        pipe.zremrangebyscore(key, 0, window_start)
        pipe.zadd(key, {str(now): now})
        pipe.zcard(key)
        pipe.expire(key, self.period)
        results = await pipe.execute()

        request_count = results[2]

        if request_count > self.calls:
            return Response(
                content='{"detail": "Rate limit exceeded"}',
                status_code=429,
                media_type="application/json",
                headers={"Retry-After": str(self.period)},
            )

        response = await call_next(request)
        response.headers["X-RateLimit-Limit"] = str(self.calls)
        response.headers["X-RateLimit-Remaining"] = str(max(0, self.calls - request_count))
        return response
```

---

## Middleware Order Matters!

```python
# Add in reverse order — last added = outermost
app.add_middleware(GZipMiddleware)              # 5. outermost
app.add_middleware(SecurityHeadersMiddleware)   # 4.
app.add_middleware(AccessLogMiddleware)         # 3.
app.add_middleware(RequestIDMiddleware)         # 2.
app.add_middleware(CORSMiddleware, ...)         # 1. innermost (closest to handler)
```

Execution order: CORS → RequestID → AccessLog → Security → GZip

---

## Middleware vs Dependency

| | Middleware | Dependency |
|-|-----------|-----------|
| Runs on | ALL requests | Only decorated routes |
| Access to | Request + Response | Request only (unless yield) |
| Use for | Cross-cutting concerns | Route-specific logic |
| Examples | Logging, CORS, auth | DB session, current user |

---

## Next Steps
→ `09_BACKGROUND_TASKS.md` — Background tasks and Celery
