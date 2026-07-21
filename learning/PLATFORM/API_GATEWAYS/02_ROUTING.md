# API Gateway — Routing

> **Goal:** Understand exactly how a gateway decides which upstream gets a request, and every mechanism it uses to make that decision.

---

## What Routing Is

Routing = **the logic that maps an incoming request to a specific upstream service**.

A gateway sees: `GET /api/orders/123 Host: api.example.com`
It must decide: send this to the Order Service.

Every gateway has a **route table** — a list of rules evaluated against each incoming request.

---

## Route Matching — The 5 Dimensions

A route rule can match on any combination of these:

### 1. Path
```
/api/orders          → exact match
/api/orders/*        → prefix match (wildcard)
/api/orders/[0-9]+   → regex match (Kong, NGINX support this)
```

More specific paths win over less specific:
- `/api/orders/123` beats `/api/orders/*` beats `/*`

### 2. Method
```
GET /api/orders     → read route
POST /api/orders    → write route (could route to different service)
```

### 3. Host
```
api.example.com     → production gateway
staging.example.com → staging gateway
```
Lets you run a **multi-tenant gateway** — one gateway, multiple domains, each routing to different backends.

### 4. Headers
```
X-Version: v2   → route to v2 service
Accept: application/vnd.api.v2+json → content-negotiated routing
```
Used for **header-based versioning** and **canary releases**.

### 5. Query Parameters
```
?env=staging → route to staging service
```
Rarely used in production routing (query params are for business logic), but valid.

---

## Route Priority / Conflicts

When multiple rules match, the gateway must pick one. Rules:
- **Most specific path wins** — `/api/orders/123` beats `/api/orders/`
- **Explicit method beats wildcard method**
- **More conditions = higher priority** — a rule matching path + host + header beats one matching only path

In Kong, you set explicit `priority` on routes. In NGINX, order in the config file determines precedence (first match wins for `location` blocks, but `=` exact beats `^~` prefix beats regex).

---

## Upstream Configuration

Once a route matches, the gateway needs to know where to send it. The **upstream** is the backend service definition.

```yaml
# Conceptual upstream definition
upstream: order-service
  targets:
    - host: order-svc-1.internal  port: 8080  weight: 100
    - host: order-svc-2.internal  port: 8080  weight: 100
    - host: order-svc-3.internal  port: 8080  weight: 100
  health_checks:
    interval: 10s
    path: /health
    healthy_threshold: 2
    unhealthy_threshold: 3
```

The gateway load-balances across all healthy targets in the upstream.

---

## Load Balancing Algorithms

| Algorithm | How It Works | Use When |
|---|---|---|
| **Round Robin** | Rotate through targets in order | All targets are identical |
| **Weighted Round Robin** | Rotate but send more traffic to higher-weight targets | One server is more powerful |
| **Least Connections** | Send to target with fewest active connections | Requests have variable duration |
| **IP Hash** | Hash client IP → always same target | Need sticky sessions |
| **Random** | Pick randomly | Simple, low overhead |

**Round robin is the default everywhere.** Use least-connections for WebSocket or long-polling.

---

## Path Rewriting

The gateway's path doesn't need to match what the upstream expects.

```
Client sends:    GET /api/orders/123
Gateway routes to: http://order-svc:8080

Without rewrite: Order Service sees GET /api/orders/123
With rewrite:    Order Service sees GET /orders/123
```

This lets you:
- **Strip the `/api` prefix** — services don't need to know they're behind a gateway
- **Version your public API** independently of internal service paths
- **Migrate** `/api/v1/orders` → `/api/v2/orders` without changing the service

**NGINX rewrite:**
```nginx
location /api/orders/ {
    rewrite ^/api/orders/(.*) /orders/$1 break;
    proxy_pass http://order-service;
}
```

**Kong strip_path:** Set `strip_path: true` on a route to remove the matched prefix before forwarding.

---

## Virtual Hosts (Host-Based Routing)

One gateway instance can handle multiple domains by routing based on the `Host` header:

```
Request: Host: orders.api.example.com → Order Service
Request: Host: users.api.example.com  → User Service
Request: Host: admin.example.com      → Admin Panel (internal only)
```

This is how cloud providers run one API Gateway that serves thousands of customers — each customer has their own hostname, each hostname maps to their services.

---

## Service Discovery Integration

In production, service instances come and go (containers restart, scale in/out). You don't hardcode IPs.

**How it works:**
1. Services register themselves with a registry (Consul, Kubernetes DNS, AWS ECS)
2. Gateway queries the registry to get current healthy instances
3. Gateway updates its upstream target list dynamically

```
Kong + Consul:
  - Order Service starts → registers as order-svc in Consul
  - Kong polls Consul every 5s
  - Kong's upstream for order-svc always has current healthy instances
```

In Kubernetes, you just point the gateway at the **Service** DNS name (`order-service.default.svc.cluster.local`) and Kubernetes handles the rest — kube-proxy load balances across pods.

---

## Practical: NGINX Routing Config

```nginx
# nginx.conf

upstream order_service {
    server order-svc-1:8080 weight=1;
    server order-svc-2:8080 weight=1;
    keepalive 32;  # reuse connections
}

upstream user_service {
    server user-svc:8080;
}

server {
    listen 443 ssl;
    server_name api.example.com;

    # Exact match — highest priority
    location = /health {
        return 200 "OK";
    }

    # Strip /api/orders prefix, forward to order service
    location /api/orders/ {
        proxy_pass http://order_service/orders/;   # note trailing slash = strip prefix
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # Route users
    location /api/users/ {
        proxy_pass http://user_service/users/;
    }

    # Fallback 404
    location / {
        return 404;
    }
}
```

**Key insight on `proxy_pass` trailing slash:** 
- `proxy_pass http://order_service` → forwards full path including `/api/orders/`
- `proxy_pass http://order_service/orders/` → strips `/api/orders/`, replaces with `/orders/`

---

## Practical: Kong Route Config (Declarative)

```yaml
# kong.yaml (deck format)

services:
  - name: order-service
    url: http://order-svc:8080
    routes:
      - name: orders-route
        paths:
          - /api/orders
        methods:
          - GET
          - POST
          - PUT
          - DELETE
        strip_path: true          # /api/orders/123 → /123 sent upstream
        preserve_host: false

  - name: user-service
    url: http://user-svc:8080
    routes:
      - name: users-route
        paths:
          - /api/users
        strip_path: true

  - name: admin-service
    url: http://admin-svc:8080
    routes:
      - name: admin-route
        hosts:
          - admin.example.com     # only accessible via this hostname
        paths:
          - /
```

Apply with: `deck sync -s kong.yaml`

---

## Check Your Understanding

1. A request comes in: `POST /api/orders`. Two routes exist: one for `*` all paths, one for `/api/orders`. Which wins and why?
2. What does `strip_path: true` do? Give a concrete input/output example.
3. You have 3 upstream instances. One is slow. Which load-balancing algorithm should you use?
4. What is the difference between path-based routing and host-based routing?
