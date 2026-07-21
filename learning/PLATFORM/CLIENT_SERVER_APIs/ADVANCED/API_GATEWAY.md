# API Gateway Deep Dive

## What is an API Gateway?

An API Gateway is a **single entry point** for all client requests to your backend services. It sits in front of your microservices and handles cross-cutting concerns so each service doesn't have to.

```
WITHOUT Gateway:
  Mobile App ─────────────────────────> User Service :8001
  Web App    ──────────────────────────> Order Service :8002
  Partner API ─────────────────────────> Payment Service :8003
  (each client knows every service URL, handles auth separately, etc.)

WITH Gateway:
                              ┌─────────────────────────────────┐
  Mobile App ──┐              │         API GATEWAY             │
  Web App    ──┼──────────>   │  auth | rate limit | routing    │──> User Service
  Partner API ─┘   port 443   │  logging | SSL | transform      │──> Order Service
                              └─────────────────────────────────┘──> Payment Service
  (one entry point, all policy enforced centrally)
```

---

## Gateway Responsibilities

| Responsibility | What it does | Without gateway |
|---------------|-------------|----------------|
| **Routing** | Routes `/users/*` to User Service, `/orders/*` to Order Service | Each service needs public endpoint |
| **Authentication** | Validates JWT/API key before request reaches service | Every service implements auth |
| **Rate Limiting** | 100 req/min per IP, 1000/min per API key | Every service implements rate limiting |
| **SSL Termination** | Handles HTTPS; backend services can use plain HTTP internally | Every service manages certs |
| **Request Transformation** | Rename headers, convert XML→JSON, add/remove fields | Complex adapter code in each service |
| **Response Caching** | Cache `/products` responses for 60s | Every service implements cache |
| **Logging / Metrics** | Centralized access logs and latency metrics | Scattered logs across services |
| **CORS** | Handle preflight requests centrally | Every service configures CORS |
| **Circuit Breaking** | Stop forwarding to unhealthy services | Every caller implements circuit breaker |
| **Load Balancing** | Distribute across multiple instances of a service | Separate LB per service |

---

## Gateway vs Load Balancer vs Reverse Proxy

| Feature | Load Balancer | Reverse Proxy | API Gateway |
|---------|--------------|---------------|-------------|
| Primary purpose | Distribute traffic | Forward requests | Manage API traffic |
| Layer | L4 (TCP) or L7 (HTTP) | L7 (HTTP) | L7 (HTTP) |
| Service awareness | No | No | Yes (routes by path/header) |
| Auth / rate limit | No | No | Yes |
| Request transformation | No | Limited | Yes |
| API key management | No | No | Yes |
| Developer portal | No | No | Often yes |
| Examples | AWS ALB, HAProxy | Nginx, Caddy | Kong, AWS API GW, Traefik |
| Complexity | Low | Low | Medium-High |

> A reverse proxy sits in front of one app. A gateway sits in front of many services and understands the API layer.

---

## Popular API Gateways Comparison

| Feature | Kong | AWS API Gateway | Nginx | Traefik |
|---------|------|----------------|-------|---------|
| Open source | Yes (Community) | No | Yes | Yes |
| Deployment | Self-hosted / Cloud | Cloud only | Self-hosted | Self-hosted |
| Config style | Admin API / YAML | AWS Console / CDK | nginx.conf | YAML / Labels |
| Plugin ecosystem | Large (Lua, Go) | Lambda authorizers | Limited | Medium |
| Auth support | JWT, OAuth, Key Auth | Cognito, Lambda | Basic | Middleware |
| Rate limiting | Built-in | Built-in | ngx_limit_req | Middleware |
| Service discovery | Yes | Via VPC | Manual | Consul, Docker, K8s |
| Learning curve | Medium | Medium | Low | Low |
| Best for | Large microservices | AWS-native teams | Simple proxying | Kubernetes / Docker |

---

## Request Lifecycle Through a Gateway

```
Client Request
      |
      v
[1] TLS Termination
    Gateway decrypts HTTPS → uses plain HTTP internally
      |
      v
[2] Request Parsing
    Extract headers, path, query params, body
      |
      v
[3] Authentication
    Validate JWT / API Key
    → FAIL: return 401 Unauthorized
      |
      v
[4] Rate Limiting
    Check request count for this client
    → EXCEEDED: return 429 Too Many Requests
      |
      v
[5] Routing
    Match path /orders/123 → Order Service at 10.0.1.5:8002
    → NOT FOUND: return 404
      |
      v
[6] Request Transformation
    Add X-User-ID header from JWT claims
    Remove Authorization header (service doesn't need it)
      |
      v
[7] Circuit Breaker Check
    Is Order Service healthy?
    → OPEN: return 503 Service Unavailable
      |
      v
[8] Proxy to Upstream
    Forward modified request to Order Service
      |
      v
[9] Response Transformation
    Add CORS headers, compress, rename fields
      |
      v
[10] Logging & Metrics
     Record: latency, status code, user ID, endpoint
      |
      v
Client Response
```

---

## Backend for Frontend (BFF) Pattern

Different clients have different needs. A mobile app wants compact payloads; a web app wants richer data; a partner API wants a stable contract.

```
                                    ┌──────────────┐
Mobile App ─────────────────────>  │  Mobile BFF  │ ─┐
(small payload, offline-first)      └──────────────┘  │
                                                       │  ┌──────────────┐
Web App  ───────────────────────>  ┌──────────────┐   ├─>│  User Svc    │
(rich data, GraphQL)                │   Web BFF    │ ──┤  └──────────────┘
                                    └──────────────┘   │  ┌──────────────┐
Partner API ────────────────────>  ┌──────────────┐   ├─>│  Order Svc   │
(stable versioned REST)             │  Partner BFF │ ──┘  └──────────────┘
                                    └──────────────┘      ┌──────────────┐
                                                          │  Product Svc │
                                                           └──────────────┘
```

Each BFF is a thin gateway layer optimised for one client type. They share the same backend services but present different APIs.

---

## Rate Limiting Algorithms

### Fixed Window

Simplest. Count requests in a fixed time window (e.g., 100 req per minute).

```
Window: [00:00 - 01:00]
  req 1: count = 1  ✓
  req 2: count = 2  ✓
  ...
  req 100: count = 100 ✓
  req 101: REJECTED (429)

Window resets: [01:00 - 02:00]
  req 1: count = 1 ✓  ← burst of 200 req/min possible at boundary!
```

Problem: at the boundary between windows, a client can send 100 req at 00:59 and 100 req at 01:01 = 200 req in 2 seconds.

### Sliding Window

Fix the boundary problem by counting in a rolling window:

```
"Last 60 seconds" always, not "within this minute bucket"

Time 00:59: req count in [23:59 - 00:59] = 99 → OK
Time 01:01: req count in [00:01 - 01:01] = 99 (old requests aged out) → OK
```

More accurate, more expensive (Redis sorted set per user).

### Token Bucket

```
Bucket holds max N tokens.
Tokens refill at rate R tokens/second.
Each request consumes 1 token.

max=10, refill=2/sec

t=0: bucket=10, req arrives → bucket=9 ✓
t=0: bucket=9,  req arrives → bucket=8 ✓
...
t=0: bucket=0,  req arrives → REJECTED (429)
t=1: bucket=2 (refilled),  req arrives → bucket=1 ✓

Allows bursts up to N, then sustained rate of R req/sec.
```

### Leaky Bucket

```
Requests enter a queue (bucket).
A worker drains the queue at a fixed rate.

Rate = 10 req/sec

[req1, req2, req3, req4 ...] → queue
           ↓
    [drain at 10/sec] → process
           ↓
If queue full → DROP (429)

Smooths out bursts. Output is always at fixed rate.
Unlike token bucket which allows burst output.
```

| Algorithm | Burst allowed | Memory | Accuracy |
|-----------|--------------|--------|----------|
| Fixed Window | At boundary | Low (1 counter) | Low |
| Sliding Window | No | Medium (sorted set) | High |
| Token Bucket | Yes (up to N) | Low (1 counter) | High |
| Leaky Bucket | No (queued) | Medium (queue size) | High |

---

## Circuit Breaker Pattern in the Gateway

Prevents cascading failures when a downstream service is struggling:

```
States:

CLOSED (normal)
    |
    | error_rate > threshold (e.g. 50% errors in 10s)
    v
OPEN (failing — reject all requests fast)
    |
    | after timeout (e.g. 30s)
    v
HALF-OPEN (probe — allow one request through)
    |
    | success → CLOSED
    | failure → back to OPEN
```

```
Client → Gateway → [CIRCUIT BREAKER] → Order Service

CLOSED: forwards requests normally
OPEN:   immediately returns 503, doesn't even call Order Service
        (protects Order Service from more load while it recovers)
HALF-OPEN: sends 1 test request — if it succeeds, reset to CLOSED
```

---

## Nginx as API Gateway — Minimal Config

```nginx
# /etc/nginx/nginx.conf

events { worker_connections 1024; }

http {
    # Define upstream service pools
    upstream user_service {
        server user-svc:8001;
        server user-svc-2:8001;    # multiple instances = load balancing
    }

    upstream order_service {
        server order-svc:8002;
    }

    # Rate limiting: 100 req/sec per IP, burst of 20
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=100r/s;

    server {
        listen 80;
        listen 443 ssl;

        # SSL Termination
        ssl_certificate     /etc/ssl/certs/server.crt;
        ssl_certificate_key /etc/ssl/private/server.key;

        # Security headers
        add_header X-Content-Type-Options nosniff;
        add_header X-Frame-Options DENY;
        add_header Strict-Transport-Security "max-age=31536000" always;

        # Enforce HTTPS
        if ($scheme != "https") {
            return 301 https://$host$request_uri;
        }

        # Route /api/users/* → User Service
        location /api/users/ {
            limit_req zone=api_limit burst=20 nodelay;

            # Strip /api prefix before forwarding
            rewrite ^/api(.*)$ $1 break;

            proxy_pass http://user_service;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

            # Timeouts
            proxy_connect_timeout 5s;
            proxy_read_timeout    30s;
        }

        # Route /api/orders/* → Order Service
        location /api/orders/ {
            limit_req zone=api_limit burst=20 nodelay;

            rewrite ^/api(.*)$ $1 break;
            proxy_pass http://order_service;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }

        # Health check endpoint (no rate limit)
        location /health {
            return 200 '{"status":"ok"}';
            add_header Content-Type application/json;
        }
    }
}
```

---

## Key Takeaways

> The API gateway pattern trades a single point of failure for a single place to enforce policy. Make it HA (multiple instances behind a load balancer).

> Start simple: Nginx handles 80% of gateway needs. Add Kong or Traefik when you need dynamic plugin configuration without config file reloads.

> The circuit breaker in the gateway protects your whole system, not just one service-to-service call.
