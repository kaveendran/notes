# Apache APISIX — Fundamentals & Architecture

> **What this is:** APISIX-specific notes. The `01–08` files cover gateway theory using Kong as reference. These APISIX notes apply that theory directly to APISIX's model — read the theory files first, then come here for the APISIX-specific implementation.

---

## What Apache APISIX Is

Apache APISIX is a **cloud-native, high-performance API Gateway** built on **NGINX + LuaJIT + etcd**.

- Open source under Apache Software Foundation (not a company-owned product)
- Positioned as both an API Gateway and an **AI Gateway** (LLM traffic management)
- Handles HTTP, gRPC, Dubbo, MQTT, WebSocket, TCP/UDP (stream routes)

**Performance claim:** 18,000 QPS on a single CPU core (with limit-count + Prometheus plugins active). Competitors benchmark at ~1,700 QPS. Latency: 0.2ms vs ~2ms. This comes from LuaJIT JIT compilation + radix tree route matching.

---

## Architecture: The Two Planes

```
┌─────────────────────────────────────────────────┐
│                  CONTROL PLANE                  │
│                                                 │
│   Admin API (port 9180)  ←→  etcd               │
│   Dashboard (port 9180/ui)                      │
│   apisix-manager (optional)                     │
└──────────────────────┬──────────────────────────┘
                       │ config sync (watches etcd)
┌──────────────────────▼──────────────────────────┐
│                   DATA PLANE                    │
│                                                 │
│   NGINX workers  +  LuaJIT  +  Plugin Runtime   │
│   Proxy Port: 9080 (HTTP)                       │
│              9443 (HTTPS)                       │
│              9100 (Prometheus metrics)          │
└─────────────────────────────────────────────────┘
```

### etcd is the single source of truth
- All config (routes, services, upstreams, consumers, plugins) lives in etcd
- APISIX watches etcd for changes and applies them **immediately without restart**
- This is "hot reload" — add a route at 3pm, it's live in milliseconds, zero downtime

### No database (unlike Kong)
Kong uses PostgreSQL or Cassandra. APISIX only needs etcd. This simplifies ops — one less stateful system.

---

## APISIX vs Kong — Key Differences

| Feature | APISIX | Kong |
|---|---|---|
| Storage | etcd only | PostgreSQL / Cassandra |
| Config reload | Instant (etcd watch) | DB polling or deck sync |
| Performance | 18k QPS (claimed) | ~1.7k QPS (claimed) |
| Plugin language | Lua (native), Go, Java, Python, JS, WASM | Lua (native) |
| Credentials storage | Separate `credentials` resource | Attached to consumers |
| Route priority | Explicit `priority` field | Auto (more conditions = higher) |
| Admin API auth | `X-API-KEY` header | Same concept |
| Stream (TCP/UDP) | Built-in | Enterprise only |
| Dashboard | Built-in (port 9180/ui) | Separate install |

**Key APISIX concept difference:** Consumers and their credentials are **decoupled**. A consumer exists independently. Credentials (key-auth, jwt-auth, etc.) are attached to the consumer separately. This lets one consumer have multiple credential types.

---

## Request Lifecycle in APISIX

```
Client Request
      │
      ▼
  NGINX Worker receives request
      │
      ▼
  Route Matching (radix tree — O(k) where k = path length)
      │
      ▼
  Plugin Execution — 7 phases in order:
  
  1. rewrite      → modify request before upstream (path rewrite, header set)
  2. access       → auth, rate limiting, IP check — can reject here (returns 4xx)
  3. before_proxy → final request modifications
  4. ──────────── REQUEST FORWARDED TO UPSTREAM ─────────────
  5. header_filter → modify response headers
  6. body_filter   → modify response body
  7. log           → async, after response sent (don't block client)
      │
      ▼
  Response to Client
```

**Critical:** Plugins in the `access` phase can **stop the chain** (return 401, 403, 429). Plugins in `log` phase cannot — the response is already sent.

---

## Core Objects — The 7 Building Blocks

Understanding these is the entire mental model:

```
┌──────────┐     references    ┌─────────────┐     references    ┌──────────┐
│  ROUTE   │ ────────────────► │   SERVICE   │ ────────────────► │ UPSTREAM │
└──────────┘                   └─────────────┘                   └──────────┘
     │ has plugins                  │ has plugins                      │ has nodes
     │                              │                                  │ (backends)
     ▼                              ▼
┌──────────────┐          ┌──────────────────┐
│ PLUGIN CONFIG│          │  CONSUMER GROUP  │
│  (reusable   │          │  (shared plugins │
│   plugin set)│          │   for consumers) │
└──────────────┘          └──────────────────┘
                                    ▲
                          ┌─────────┴──────┐
                          │   CONSUMER     │
                          │ (alice, bob..) │
                          └────────────────┘
                                    │
                          ┌─────────┴──────┐
                          │  CREDENTIALS   │
                          │ (jwt, key-auth)│
                          └────────────────┘
```

| Object | What It Is |
|---|---|
| **Route** | Matches a request (URI, method, host, headers) → applies plugins → sends to service/upstream |
| **Service** | Reusable bundle of upstream + plugins. Multiple routes share one service. |
| **Upstream** | Set of backend nodes with load balancing config. |
| **Consumer** | An identity (user, app). Plugins are applied per-consumer. |
| **Credentials** | Auth secrets attached to a consumer (jwt, api-key, basic-auth). |
| **Plugin Config** | A reusable set of plugin configs. Attach to multiple routes instead of duplicating. |
| **Consumer Group** | Shared plugin set for multiple consumers (e.g., "free-tier", "paid-tier"). |
| **Global Rule** | Plugins that run on **every** request, regardless of route. |

---

## Port Reference

| Port | Purpose |
|---|---|
| `9080` | HTTP proxy (client traffic) |
| `9443` | HTTPS proxy (client traffic) |
| `9180` | Admin API + Dashboard |
| `9091` | Prometheus metrics (if enabled) |
| `9092` | Control plane port |

---

## Configuration File: config.yaml

APISIX reads `config.yaml` at startup. Key sections:

```yaml
# config.yaml
apisix:
  node_listen: 9080          # HTTP proxy port
  ssl:
    enable: true
    listen:
      - port: 9443
        enable_http2: true

deployment:
  role: traditional          # traditional | control_plane | data_plane
  role_traditional:
    config_provider: etcd
  admin:
    admin_listen:
      ip: 0.0.0.0
      port: 9180
    admin_key:
      - name: admin
        key: your-secret-admin-key     # CHANGE THIS
        role: admin
      - name: viewer
        key: your-viewer-key
        role: viewer                   # read-only access

etcd:
  host:
    - http://etcd:2379
  prefix: /apisix            # all keys stored under this prefix
  timeout: 30

plugin_attr:
  prometheus:
    export_uri: /apisix/prometheus/metrics
    export_addr:
      ip: 0.0.0.0
      port: 9091
```

**Role modes:**
- `traditional`: single node, both control + data plane
- `control_plane`: only serves admin API, no traffic
- `data_plane`: only proxies traffic, syncs config from etcd

---

## Quick Start

```bash
# Start APISIX + etcd with Docker
curl -sL https://run.api7.ai/apisix/quickstart | sh

# Verify
curl http://127.0.0.1:9080 --head | grep Server
# Server: APISIX/3.x.x

# Admin API is at 9180
curl http://127.0.0.1:9180/apisix/admin/routes \
  -H "X-API-KEY: edd1c9f034335f136f87ad84b625c8f1"
```

**Production:** Change the default admin key. The default `edd1c9f034335f136f87ad84b625c8f1` is public knowledge.

---

## Check Your Understanding

1. Why does APISIX not need a relational database (PostgreSQL) while Kong does?
2. A new route is added to APISIX via the Admin API. How quickly does it become active? Why?
3. In which plugin phase would you implement JWT validation? Which phase would you use for logging?
4. What is the difference between a Service and an Upstream?
5. What is a Consumer Group and when would you use one?
