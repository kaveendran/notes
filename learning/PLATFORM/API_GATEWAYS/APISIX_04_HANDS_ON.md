# Apache APISIX — End-to-End Hands-On Configuration

> **Goal:** Configure a complete, production-representative APISIX setup from scratch — all concepts applied in sequence.

---

## What We're Building

```
Client
  │
  ▼ :9080
Apache APISIX
  │
  ├── /api/orders/*  → Order Service (order-svc:8080)  [JWT auth, rate limit 100/min]
  └── /api/users/*   → User Service  (user-svc:8081)   [JWT auth, rate limit 50/min]

Policies:
  ✓ JWT authentication (HS256)
  ✓ Per-consumer rate limiting (free-tier: 100/min, paid-tier: 1000/min)
  ✓ Security headers on all responses
  ✓ Authorization header stripped before upstream
  ✓ Prometheus metrics
  ✓ Circuit breaker on order service
  ✓ Health checks on both upstreams
```

---

## Setup

```yaml
# docker-compose.yml
version: "3"
services:
  etcd:
    image: bitnami/etcd:3.5
    environment:
      ALLOW_NONE_AUTHENTICATION: "yes"
      ETCD_ADVERTISE_CLIENT_URLS: http://etcd:2379
    ports:
      - "2379:2379"
    healthcheck:
      test: ["CMD", "etcdctl", "endpoint", "health"]
      interval: 5s

  apisix:
    image: apache/apisix:3.9.0-debian
    volumes:
      - ./config.yaml:/usr/local/apisix/conf/config.yaml
    ports:
      - "9080:9080"      # proxy
      - "9180:9180"      # admin
      - "9443:9443"      # HTTPS proxy
    depends_on:
      etcd:
        condition: service_healthy

  order-service:
    image: kennethreitz/httpbin
    ports: ["8080:80"]

  user-service:
    image: kennethreitz/httpbin
    ports: ["8081:80"]
```

```yaml
# config.yaml
apisix:
  node_listen: 9080
  enable_ipv6: false

deployment:
  role: traditional
  role_traditional:
    config_provider: etcd
  admin:
    admin_listen:
      ip: 0.0.0.0
      port: 9180
    admin_key:
      - name: admin
        key: my-secret-admin-key-change-this
        role: admin

etcd:
  host:
    - "http://etcd:2379"
  prefix: /apisix
  timeout: 30

plugins:
  - jwt-auth
  - key-auth
  - limit-count
  - proxy-rewrite
  - response-rewrite
  - cors
  - ip-restriction
  - prometheus
  - opentelemetry
  - api-breaker
  - real-ip
```

```bash
export ADMIN_KEY="my-secret-admin-key-change-this"
export ADMIN="http://127.0.0.1:9180/apisix/admin"

docker-compose up -d
sleep 5
curl $ADMIN/routes -H "X-API-KEY: $ADMIN_KEY" | jq .  # should return empty list
```

---

## Step 1: Create Upstreams with Health Checks

```bash
# Order Service upstream
curl "$ADMIN/upstreams/order-upstream" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "order-upstream",
    "type": "roundrobin",
    "nodes": {
      "order-service:80": 1
    },
    "scheme": "http",
    "timeout": { "connect": 3, "send": 10, "read": 30 },
    "retries": 2,
    "checks": {
      "active": {
        "type": "http",
        "http_path": "/status/200",
        "timeout": 1,
        "healthy": { "interval": 10, "successes": 2 },
        "unhealthy": { "interval": 5, "http_failures": 3, "http_statuses": [500, 503] }
      },
      "passive": {
        "unhealthy": { "http_failures": 5, "http_statuses": [500, 502, 503, 504] }
      }
    }
  }'

# User Service upstream
curl "$ADMIN/upstreams/user-upstream" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "user-upstream",
    "type": "roundrobin",
    "nodes": { "user-service:80": 1 },
    "scheme": "http",
    "timeout": { "connect": 3, "send": 10, "read": 30 }
  }'
```

---

## Step 2: Create Consumer Groups (Tiered Rate Limits)

```bash
# Free tier: 100 req/min
curl "$ADMIN/consumer_groups/free-tier" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "plugins": {
      "limit-count": {
        "count": 100,
        "time_window": 60,
        "rejected_code": 429,
        "rejected_msg": "Rate limit exceeded. Free tier: 100 requests/minute.",
        "key": "consumer_name",
        "key_type": "var",
        "show_limit_quota_header": true,
        "policy": "local"
      }
    }
  }'

# Paid tier: 1000 req/min
curl "$ADMIN/consumer_groups/paid-tier" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "plugins": {
      "limit-count": {
        "count": 1000,
        "time_window": 60,
        "rejected_code": 429,
        "key": "consumer_name",
        "key_type": "var",
        "show_limit_quota_header": true,
        "policy": "local"
      }
    }
  }'
```

---

## Step 3: Create Consumers and JWT Credentials

```bash
# Alice - free tier
curl "$ADMIN/consumers" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "username": "alice", "group_id": "free-tier" }'

curl "$ADMIN/consumers/alice/credentials/alice-jwt" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "plugins": {
      "jwt-auth": {
        "key": "alice-key",
        "secret": "alice-very-long-secret-for-hs256-min-32-chars",
        "algorithm": "HS256"
      }
    }
  }'

# Bob - paid tier
curl "$ADMIN/consumers" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "username": "bob", "group_id": "paid-tier" }'

curl "$ADMIN/consumers/bob/credentials/bob-jwt" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "plugins": {
      "jwt-auth": {
        "key": "bob-key",
        "secret": "bob-very-long-secret-for-hs256-min-32-chars-x",
        "algorithm": "HS256"
      }
    }
  }'
```

---

## Step 4: Create a Reusable Plugin Config (Security Headers)

```bash
curl "$ADMIN/plugin_configs/security-headers" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "plugins": {
      "response-rewrite": {
        "headers": {
          "set": {
            "X-Content-Type-Options": "nosniff",
            "X-Frame-Options": "DENY",
            "Strict-Transport-Security": "max-age=31536000; includeSubDomains",
            "Cache-Control": "no-store"
          },
          "remove": ["X-Powered-By", "Server", "Via"]
        }
      },
      "cors": {
        "allow_origins": "https://app.example.com",
        "allow_methods": "GET,POST,PUT,DELETE,PATCH,OPTIONS",
        "allow_headers": "Authorization,Content-Type",
        "max_age": 3600
      }
    }
  }'
```

---

## Step 5: Create Routes

```bash
# Orders route
curl "$ADMIN/routes/orders-route" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "orders-route",
    "uri": "/api/orders*",
    "methods": ["GET", "POST", "PUT", "DELETE", "PATCH"],
    "upstream_id": "order-upstream",
    "plugin_config_id": "security-headers",
    "plugins": {
      "jwt-auth": {
        "hide_credentials": true,
        "store_in_ctx": true
      },
      "proxy-rewrite": {
        "regex_uri": ["^/api/orders(.*)", "/anything$1"],
        "headers": {
          "set": {
            "X-Consumer-Name": "$consumer_name",
            "X-Request-ID": "$request_id"
          }
        }
      },
      "api-breaker": {
        "break_response_code": 503,
        "max_breaker_sec": 60,
        "unhealthy": { "http_statuses": [500, 502, 503, 504], "failures": 3 },
        "healthy": { "http_statuses": [200], "successes": 1 }
      }
    }
  }'

# Users route
curl "$ADMIN/routes/users-route" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "users-route",
    "uri": "/api/users*",
    "methods": ["GET", "POST", "PUT", "DELETE"],
    "upstream_id": "user-upstream",
    "plugin_config_id": "security-headers",
    "plugins": {
      "jwt-auth": {
        "hide_credentials": true
      },
      "proxy-rewrite": {
        "regex_uri": ["^/api/users(.*)", "/anything$1"],
        "headers": {
          "set": { "X-Consumer-Name": "$consumer_name" }
        }
      }
    }
  }'
```

---

## Step 6: Global Prometheus Metrics

```bash
curl "$ADMIN/global_rules/prometheus" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "plugins": {
      "prometheus": { "prefer_name": true }
    }
  }'
```

---

## Step 7: Generate Tokens and Test

```python
# generate_token.py
import jwt, time

configs = [
    ("alice", "alice-key", "alice-very-long-secret-for-hs256-min-32-chars"),
    ("bob",   "bob-key",   "bob-very-long-secret-for-hs256-min-32-chars-x"),
]

for name, key, secret in configs:
    token = jwt.encode(
        {"key": key, "exp": int(time.time()) + 86400},
        secret,
        algorithm="HS256"
    )
    print(f"{name}: {token}")
```

```bash
python generate_token.py
# Copy tokens into env vars:
export ALICE_TOKEN="eyJhbGci..."
export BOB_TOKEN="eyJhbGci..."

# Test 1: No auth → 401
curl -i http://127.0.0.1:9080/api/orders/123
# HTTP/1.1 401 Unauthorized  {"message":"Missing JWT token in request"}

# Test 2: Alice authenticated → 200
curl -i http://127.0.0.1:9080/api/orders/123 \
  -H "Authorization: Bearer $ALICE_TOKEN"
# HTTP/1.1 200 OK
# X-RateLimit-Limit: 100
# X-RateLimit-Remaining: 99
# X-Content-Type-Options: nosniff    ← from plugin_config

# Test 3: Bob (paid) → 200 with higher limit
curl -i http://127.0.0.1:9080/api/orders/123 \
  -H "Authorization: Bearer $BOB_TOKEN"
# X-RateLimit-Limit: 1000

# Test 4: Rate limit Alice (101st request)
for i in $(seq 1 101); do
  curl -s -o /dev/null -w "%{http_code}\n" \
    http://127.0.0.1:9080/api/orders/123 \
    -H "Authorization: Bearer $ALICE_TOKEN"
done
# First 100: 200, Request 101: 429

# Test 5: Check metrics
curl http://127.0.0.1:9091/apisix/prometheus/metrics | grep apisix_http_requests_total
```

---

## Patch Operations (Live Changes, Zero Downtime)

```bash
# Disable a route temporarily
curl "$ADMIN/routes/orders-route" -X PATCH \
  -H "X-API-KEY: $ADMIN_KEY" \
  -d '{ "status": 0 }'

# Re-enable
curl "$ADMIN/routes/orders-route" -X PATCH \
  -H "X-API-KEY: $ADMIN_KEY" \
  -d '{ "status": 1 }'

# Add a new plugin to an existing route
curl "$ADMIN/routes/orders-route" -X PATCH \
  -H "X-API-KEY: $ADMIN_KEY" \
  -d '{
    "plugins": {
      "ip-restriction": {
        "whitelist": ["10.0.0.0/8"],
        "rejected_code": 403
      }
    }
  }'

# Upgrade Alice to paid tier
curl "$ADMIN/consumers/alice" -X PATCH \
  -H "X-API-KEY: $ADMIN_KEY" \
  -d '{ "group_id": "paid-tier" }'
```

All changes are live **immediately**. APISIX picked up the etcd change. No restart, no reload.

---

## Verify Everything

```bash
# List all routes
curl "$ADMIN/routes" -H "X-API-KEY: $ADMIN_KEY" | jq '.list[].value.name'

# List all consumers
curl "$ADMIN/consumers" -H "X-API-KEY: $ADMIN_KEY" | jq '.list[].value.username'

# Check upstream health
curl "$ADMIN/upstreams/order-upstream" -H "X-API-KEY: $ADMIN_KEY" | jq .

# Validate a route config before applying
curl "$ADMIN/schema/validate/routes" -X POST \
  -H "X-API-KEY: $ADMIN_KEY" \
  -d '{ "uri": "/test", "upstream_id": "order-upstream" }'
```

---

## Declarative Config (adc — APISIX Declarative Config)

Like Kong's deck, but for APISIX:

```bash
# Install adc
npm install -g @api7/adc

# Dump current config
adc dump --backend apisix \
  --server http://127.0.0.1:9180 \
  --token my-secret-admin-key-change-this \
  -o apisix-config.yaml

# Sync config to APISIX
adc sync --backend apisix \
  --server http://127.0.0.1:9180 \
  --token my-secret-admin-key-change-this \
  -f apisix-config.yaml

# Diff
adc diff --backend apisix ...
```

---

## What You've Built

```
✓ Two upstreams with active + passive health checks and circuit breakers
✓ Consumer groups for tiered rate limiting (free vs paid)
✓ Two consumers (Alice = free, Bob = paid) with JWT credentials
✓ Reusable plugin_config for security headers (one place, applied to all routes)
✓ JWT auth with credential stripping and consumer name injection
✓ Path rewriting (/api/orders/* → service internal path)
✓ Circuit breaker on order service (3 failures → open)
✓ Global Prometheus metrics
✓ Zero-downtime live config changes via PATCH
```

---

## Quick Reference Card

```bash
# CRUD patterns
GET    $ADMIN/routes                  # list all
GET    $ADMIN/routes/my-route         # get one
PUT    $ADMIN/routes/my-route -d '{…}' # create/replace
PATCH  $ADMIN/routes/my-route -d '{…}' # partial update
DELETE $ADMIN/routes/my-route         # delete

# Resources
/routes        /services      /upstreams
/consumers     /consumers/{username}/credentials/{id}
/consumer_groups              /plugin_configs
/global_rules  /ssls          /protos
/stream_routes /secrets/{manager}/{id}

# Paging
$ADMIN/routes?page=1&page_size=20

# Disable plugin without removing
"plugin-name": { "_meta": { "disable": true } }

# Force delete (ignores references)
DELETE $ADMIN/upstreams/1?force=true
```
