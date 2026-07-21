# API Gateway — Kong Hands-On Configuration

> **Goal:** Configure a real Kong gateway from scratch — services, routes, plugins, consumers. This is where all prior theory gets applied.

---

## Architecture of What We're Building

```
Client
  ↓
Kong Gateway (port 8000)
  ├── /api/orders/*   → Order Service (port 8080)
  └── /api/users/*    → User Service (port 8081)

Policies applied:
  - JWT authentication on all routes
  - Rate limiting: 100 req/min per consumer
  - Request logging
  - Strip Authorization header before forwarding
  - Inject X-User-Id from JWT claim
```

---

## Setup: Docker Compose

```yaml
# docker-compose.yml
version: "3"
services:
  kong-db:
    image: postgres:15
    environment:
      POSTGRES_USER: kong
      POSTGRES_PASSWORD: kong
      POSTGRES_DB: kong
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "kong"]
      interval: 5s

  kong-migration:
    image: kong:3.6
    command: kong migrations bootstrap
    environment:
      KONG_DATABASE: postgres
      KONG_PG_HOST: kong-db
      KONG_PG_USER: kong
      KONG_PG_PASSWORD: kong
    depends_on:
      kong-db:
        condition: service_healthy

  kong:
    image: kong:3.6
    environment:
      KONG_DATABASE: postgres
      KONG_PG_HOST: kong-db
      KONG_PG_USER: kong
      KONG_PG_PASSWORD: kong
      KONG_PROXY_LISTEN: "0.0.0.0:8000"
      KONG_ADMIN_LISTEN: "0.0.0.0:8001"
      KONG_PROXY_ACCESS_LOG: /dev/stdout
      KONG_ADMIN_ACCESS_LOG: /dev/stdout
      KONG_PROXY_ERROR_LOG: /dev/stderr
      KONG_ADMIN_ERROR_LOG: /dev/stderr
    ports:
      - "8000:8000"      # proxy port — clients hit this
      - "8001:8001"      # admin API — internal only in production
    depends_on:
      - kong-migration
    healthcheck:
      test: ["CMD", "kong", "health"]
      interval: 10s

  order-service:
    image: my-order-service:latest
    ports:
      - "8080:8080"

  user-service:
    image: my-user-service:latest
    ports:
      - "8081:8081"
```

```bash
docker-compose up -d
# Wait for kong to be healthy
curl http://localhost:8001/status   # should return 200
```

---

## Step 1: Create Services

A **Service** in Kong = your upstream application.

```bash
# Order service
curl -X POST http://localhost:8001/services \
  --data name=order-service \
  --data url=http://order-service:8080

# User service
curl -X POST http://localhost:8001/services \
  --data name=user-service \
  --data url=http://user-service:8081 \
  --data connect_timeout=3000 \
  --data read_timeout=30000 \
  --data retries=3
```

**Verify:**
```bash
curl http://localhost:8001/services
```

---

## Step 2: Create Routes

A **Route** = the rule that matches incoming requests to a Service.

```bash
# Orders route
curl -X POST http://localhost:8001/services/order-service/routes \
  --data name=orders-route \
  --data "paths[]=/api/orders" \
  --data "methods[]=GET" \
  --data "methods[]=POST" \
  --data "methods[]=PUT" \
  --data "methods[]=DELETE" \
  --data strip_path=true

# Users route
curl -X POST http://localhost:8001/services/user-service/routes \
  --data name=users-route \
  --data "paths[]=/api/users" \
  --data "methods[]=GET" \
  --data "methods[]=POST" \
  --data "methods[]=PUT" \
  --data strip_path=true
```

**Test routing (no auth yet):**
```bash
curl http://localhost:8000/api/orders     # should reach order-service
curl http://localhost:8000/api/users      # should reach user-service
```

---

## Step 3: Add JWT Authentication

```bash
# Enable JWT plugin on the gateway (applies to ALL routes)
curl -X POST http://localhost:8001/plugins \
  --data name=jwt

# Or enable only on specific service:
curl -X POST http://localhost:8001/services/order-service/plugins \
  --data name=jwt \
  --data "config.claims_to_verify[]=exp" \
  --data "config.header_names[]=Authorization"
```

**Create a consumer and issue JWT credentials:**
```bash
# Create consumer (represents a user or application)
curl -X POST http://localhost:8001/consumers \
  --data username=alice \
  --data custom_id=user:42

# Create JWT credential for this consumer
curl -X POST http://localhost:8001/consumers/alice/jwt \
  --data algorithm=HS256 \
  --data key=alice-app-key         # iss claim in JWT must match this
  --data secret=super-secret-hmac  # used to sign the JWT
```

Kong returns: `{ "key": "alice-app-key", "secret": "super-secret-hmac", ... }`

**Generate a JWT to test:**
```python
import jwt, time

payload = {
    "iss": "alice-app-key",      # must match 'key' above
    "sub": "user:42",
    "exp": int(time.time()) + 3600
}
token = jwt.encode(payload, "super-secret-hmac", algorithm="HS256")
print(token)
```

**Test authenticated request:**
```bash
curl http://localhost:8000/api/orders \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiJ9..."
# → 200 OK

curl http://localhost:8000/api/orders
# → 401 Unauthorized { "message": "No API key found in request" }
```

---

## Step 4: Add Rate Limiting

```bash
curl -X POST http://localhost:8001/plugins \
  --data name=rate-limiting \
  --data "config.minute=100" \
  --data "config.hour=5000" \
  --data "config.limit_by=consumer" \
  --data "config.policy=local"    # use redis in production
```

**Test rate limiting:**
```bash
# Fire 101 requests
for i in $(seq 1 101); do
  STATUS=$(curl -s -o /dev/null -w "%{http_code}" \
    http://localhost:8000/api/orders \
    -H "Authorization: Bearer $TOKEN")
  echo "Request $i: $STATUS"
done
# First 100: 200, Request 101: 429
```

---

## Step 5: Add Request Transformer (Auth Header Injection)

Strip the JWT, inject user ID as a header:

```bash
curl -X POST http://localhost:8001/plugins \
  --data name=request-transformer \
  --data "config.remove.headers[]=Authorization" \
  --data "config.add.headers[]=X-Consumer-Username:$(consumer.username)" \
  --data "config.add.headers[]=X-Consumer-Custom-Id:$(consumer.custom_id)"
```

Now order-service receives:
```
GET /orders HTTP/1.1
X-Consumer-Username: alice
X-Consumer-Custom-Id: user:42
(no Authorization header)
```

---

## Step 6: Add Response Headers (Security)

```bash
curl -X POST http://localhost:8001/plugins \
  --data name=response-transformer \
  --data "config.add.headers[]=X-Content-Type-Options:nosniff" \
  --data "config.add.headers[]=X-Frame-Options:DENY" \
  --data "config.add.headers[]=Strict-Transport-Security:max-age=31536000; includeSubDomains" \
  --data "config.remove.headers[]=X-Powered-By" \
  --data "config.remove.headers[]=Server"
```

---

## Step 7: Add Prometheus Metrics

```bash
curl -X POST http://localhost:8001/plugins \
  --data name=prometheus \
  --data "config.per_consumer=true" \
  --data "config.status_code_metrics=true" \
  --data "config.latency_metrics=true"
```

**Scrape metrics:**
```bash
curl http://localhost:8001/metrics
```

---

## Declarative Config (Production Way — deck)

Instead of curl commands, manage Kong config as code:

```yaml
# kong.yaml
_format_version: "3.0"

services:
  - name: order-service
    url: http://order-service:8080
    connect_timeout: 3000
    read_timeout: 30000
    retries: 3
    routes:
      - name: orders-route
        paths: [/api/orders]
        methods: [GET, POST, PUT, DELETE]
        strip_path: true
    plugins:
      - name: jwt
        config:
          claims_to_verify: [exp]
      - name: rate-limiting
        config:
          minute: 100
          limit_by: consumer
          policy: redis
          redis_host: redis.internal
          redis_port: 6379

  - name: user-service
    url: http://user-service:8081
    routes:
      - name: users-route
        paths: [/api/users]
        methods: [GET, POST, PUT]
        strip_path: true
    plugins:
      - name: jwt

plugins:
  - name: prometheus
    config:
      per_consumer: true
  - name: request-transformer
    config:
      remove:
        headers: [Authorization]
      add:
        headers:
          - X-Consumer-Custom-Id:$(consumer.custom_id)
  - name: response-transformer
    config:
      add:
        headers:
          - X-Content-Type-Options:nosniff
          - X-Frame-Options:DENY
      remove:
        headers: [X-Powered-By, Server]

consumers:
  - username: alice
    custom_id: user:42
    jwt_secrets:
      - key: alice-app-key
        secret: super-secret-hmac
        algorithm: HS256
```

```bash
# Apply config
deck sync -s kong.yaml --kong-addr http://localhost:8001

# Validate before applying
deck validate -s kong.yaml

# Diff without applying
deck diff -s kong.yaml
```

---

## Verify Everything Works

```bash
# 1. No auth → 401
curl -i http://localhost:8000/api/orders
# HTTP/1.1 401 Unauthorized

# 2. Valid JWT → 200, with injected headers
curl -i http://localhost:8000/api/orders \
  -H "Authorization: Bearer $VALID_TOKEN"
# HTTP/1.1 200 OK
# X-RateLimit-Limit-Minute: 100
# X-RateLimit-Remaining-Minute: 99

# 3. Expired JWT → 401
curl -i http://localhost:8000/api/orders \
  -H "Authorization: Bearer $EXPIRED_TOKEN"
# HTTP/1.1 401 Unauthorized {"message":"Token is expired"}

# 4. Rate limit exceeded → 429
# (after 100 requests)
# HTTP/1.1 429 Too Many Requests
# Retry-After: 32

# 5. Check metrics
curl http://localhost:8001/metrics | grep http_requests_total
```

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| `401 No API key` | JWT plugin enabled but no token sent | Add `Authorization: Bearer <token>` |
| `401 Invalid key` | JWT `iss` doesn't match consumer's `key` field | Make `iss` in JWT = `key` when creating consumer credential |
| `401 Token expired` | JWT `exp` in past | Generate new token with future `exp` |
| Route returns `404` from Kong (not service) | No route matched | Check `paths`, `methods`, `hosts` on route |
| Route returns `404` from service | Route matched but service path wrong | Check `strip_path` setting |
| `502 Bad Gateway` | Kong can't reach upstream | Check service URL, container networking |
| Rate limit not working | `limit_by: consumer` but no auth plugin | Auth plugin must run before rate limiter |

---

## What You've Built

```
✓ Two services registered with correct timeouts and retries
✓ Routes with path prefix stripping
✓ JWT authentication enforcing token validation
✓ Rate limiting 100 req/min per consumer using Redis
✓ Request transformation: Authorization stripped, consumer ID injected
✓ Response transformation: security headers added, tech stack hidden
✓ Prometheus metrics endpoint
✓ All config as declarative YAML (gitops-ready)
```
