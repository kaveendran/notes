# API Gateways — Curriculum Index

A ruthless 2-hour deep dive into API Gateways — what they are, how they work, how to configure them, and what kills them in production.

---

## Learning Path (study in order)

```
── GATEWAY THEORY (applies to any gateway) ──
01_FUNDAMENTALS         What a gateway is, the 3 core jobs, mental models
02_ROUTING              Route matching, path rewriting, load balancing, service discovery
03_AUTH_AND_SECURITY    API keys, JWT, OAuth, mTLS, CORS, IP filtering
04_RATE_LIMITING        4 algorithms, Redis, dimensions, distributed limiting
05_TRANSFORMATIONS      Header/body transforms, SSL termination, caching, protocol translation
06_OBSERVABILITY        Access logs, metrics (4 golden signals), distributed tracing
07_PRODUCTION_PATTERNS  Timeouts, retries, circuit breaker, health checks, canary
08_KONG_HANDS_ON        End-to-end Kong config: services, routes, JWT, rate limits, plugins

── APACHE APISIX (primary gateway — read after 01-07 theory) ──
APISIX_01_FUNDAMENTALS  What APISIX is, etcd architecture, vs Kong, 7 core objects
APISIX_02_CORE_OBJECTS  Routes, Services, Upstreams, Consumers, Credentials, Consumer Groups
APISIX_03_PLUGINS       Plugin lifecycle phases, all key plugins with full config
APISIX_04_HANDS_ON      End-to-end APISIX: JWT, tiered rate limits, circuit breaker, metrics
```

---

## Time Budget (2 hours)

| File | Minutes |
|---|---|
| 01 Fundamentals | 10 |
| 02 Routing | 15 |
| 03 Auth and Security | 20 |
| 04 Rate Limiting | 15 |
| 05 Transformations | 15 |
| 06 Observability | 10 |
| 07 Production Patterns | 15 |
| 08 Kong Hands-On | 20 |

---

## Key Concepts Cheatsheet

```
Gateway         = reverse proxy + policy enforcement + traffic router
Service         = your upstream application (in Kong terms)
Route           = rule that maps a request pattern to a Service
Plugin          = policy applied to a route/service/consumer (auth, rate limit, log)
Consumer        = identity making requests (a user, an app, a service)
Upstream        = backend host(s) behind a service
strip_path      = remove the matched path prefix before forwarding
JWT             = self-contained signed token; gateway validates signature locally
API Key         = static credential; gateway looks it up in DB
Rate Limit      = reject requests exceeding threshold (returns 429)
Circuit Breaker = stop routing to unhealthy upstream; return 503 fast
Health Check    = active probe or passive traffic monitoring of upstream instances
mTLS            = mutual TLS; both sides present certificates
Canary          = route small % of traffic to new version
```

---

## The Mental Model in One Diagram

```
External Client
      │
      │  HTTPS (encrypted)
      ▼
┌─────────────────────────────────┐
│         API GATEWAY             │
│                                 │
│  1. TLS termination             │
│  2. Auth (JWT / API Key)        │
│  3. Rate limiting               │
│  4. Request transform           │
│  5. Route matching              │
│  6. Load balance                │
│  7. Health check (active)       │
│  8. Forward to upstream         │
│  9. Response transform          │
│  10. Log + metrics + trace      │
└─────────────────────────────────┘
      │
      │  HTTP (plain, internal network)
      ├──────────────────► Order Service
      ├──────────────────► User Service
      └──────────────────► Payment Service
```

Every request passes through all 10 steps. The service sees none of steps 1–4.
