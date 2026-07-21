API Gateway — Fundamentals

> **Goal:** Understand *exactly* what a gateway is, why it exists, and what problem it solves before touching a single config line.

---

## The Problem Without a Gateway

You have 10 microservices. Every service needs to:
- Authenticate the caller
- Rate-limit requests
- Log access
- Handle CORS
- Terminate TLS

Without a gateway, every service duplicates this logic. One team forgets auth — you have a breach. One team has a different rate-limit logic — you have inconsistency. This is the "cross-cutting concern" problem.

```
WITHOUT GATEWAY:
Client → Service A (has auth + rate limit + logging)
Client → Service B (has auth + rate limit + logging)
Client → Service C (has auth + logging, forgot rate limit)   ← HOLE
```

```
WITH GATEWAY:
Client → Gateway (auth, rate limit, logging, SSL) → Service A
                                                  → Service B
                                                  → Service C
```

The gateway is a **reverse proxy that sits between every external client and every internal service**. It centralises all cross-cutting concerns.

---

## What an API Gateway Is (Precise Definition)

An API Gateway is a server that:
1. **Receives** all inbound client requests
2. **Applies policies** (auth, rate limiting, transformations) to each request
3. **Routes** the request to the correct upstream service
4. **Returns** the upstream's response to the client (optionally transforming it)

It is a **reverse proxy** + **policy enforcement point** + **traffic router** in one.

---

## Gateway vs Load Balancer vs Reverse Proxy

| Thing         | What It Does                                   | Aware of Routes?         | Aware of Auth? |
| ------------- | ---------------------------------------------- | ------------------------ | -------------- |
| Load Balancer | Distributes traffic across identical instances | No (L4) or minimal (L7)  | No             |
| Reverse Proxy | Forwards requests to backends, hides internals | Yes (URL-based)          | No             |
| API Gateway   | All of the above + policies + transformation   | Yes (full routing logic) | Yes            |

**A gateway is a superset of a reverse proxy.** NGINX acting as a reverse proxy is not a gateway. NGINX with Kong or with a plugin that does JWT validation is closer to a gateway.

---

## The Three Core Jobs

### 1. Traffic Management
- **Routing**: `/api/users/*` → User Service, `/api/orders/*` → Order Service
- **Load Balancing**: If User Service has 3 instances, distribute across them
- **Canary / Blue-Green**: Route 5% of traffic to new version

### 2. Policy Enforcement
- **Authentication**: Validate API keys, JWT tokens, OAuth tokens — *before the request reaches the service*
- **Rate Limiting**: 100 req/min per user, 1000 req/min per tenant
- **IP Filtering**: Block known bad actors
- **Request Size Limits**: Reject payloads > 10MB

### 3. Observability
- **Logging**: Every request logged with latency, status code, caller identity
- **Metrics**: p99 latency, error rates, request counts per route
- **Tracing**: Attach trace IDs so you can follow a request across services

---

## Request Flow (Ruthless Detail)

```
1. Client sends: GET /api/orders/123  (with JWT Bearer token)

2. Gateway receives the request

3. Gateway applies policies in order:
   a. TLS termination (decrypt HTTPS → plain HTTP internally)
   b. Authentication plugin: validate JWT signature, extract user_id
   c. Rate limiter plugin: check Redis counter for user_id, reject if exceeded
   d. Request logging plugin: log request start time, route, caller

4. Gateway routes: /api/orders/* → Order Service at http://order-svc:8080

5. Gateway forwards: GET http://order-svc:8080/orders/123
   + injects header: X-User-Id: 42  (from the JWT claim)

6. Order Service responds: 200 { "id": 123, "total": 49.99 }

7. Gateway applies response policies:
   a. Response logging: log status + latency
   b. CORS headers: add Access-Control-Allow-Origin

8. Gateway returns 200 to client
```

The service never saw the JWT. It only saw `X-User-Id: 42`. This is **auth offloading** — the service trusts the gateway.

---

## Key Mental Models

### Gateway is the Single Entry Point
All external traffic goes through it. Internal service-to-service traffic (within your cluster) usually does NOT go through the gateway — that's what a **service mesh** (Istio, Linkerd) handles.

### Plugins / Middleware Chain
Every gateway runs requests through a chain of plugins. Order matters:
```
Auth → Rate Limit → Logging → Route → (upstream) → Response Transform → Return
```
If auth fails, the chain stops. The upstream never gets hit.

### Upstream = Your Backend Service
The term "upstream" = the backend service the gateway forwards to. "Downstream" = the client. You'll see these terms constantly in Kong, NGINX, Envoy docs.

---

## Popular API Gateways

| Gateway | Best For | Notes |
|---|---|---|
| **Kong** | Self-hosted, plugin-rich | Built on NGINX+Lua, huge plugin ecosystem |
| **AWS API Gateway** | AWS-native serverless | Tight Lambda/ECS integration, pay-per-request |
| **NGINX + config** | Simple, high-performance | Manual config, no built-in plugin system |
| **Traefik** | Kubernetes-native | Auto-discovers services from K8s annotations |
| **Envoy** | Programmable, service mesh | Used by Istio internally, complex but powerful |
| **Caddy** | Simplicity | Auto-HTTPS, simple config |

This curriculum uses **Kong** as the reference implementation because it has the richest plugin ecosystem and its concepts transfer directly to every other gateway.

---

## What You Will Learn in This Series

```
01_FUNDAMENTALS          ← YOU ARE HERE
02_ROUTING               ← How requests get matched and forwarded
03_AUTH_AND_SECURITY     ← JWT, API Keys, OAuth at the gateway
04_RATE_LIMITING         ← Algorithms, Redis, per-user vs per-route
05_TRANSFORMATIONS       ← Rewriting requests/responses
06_OBSERVABILITY         ← Logging, metrics, tracing
07_PRODUCTION_PATTERNS   ← Circuit breaking, retries, canary
08_KONG_HANDS_ON         ← Configure a real gateway end-to-end
```

---

## Check Your Understanding

Before moving on, you should be able to answer:
1. Why does a gateway eliminate duplication across services?
2. What is the difference between a gateway and a load balancer?
3. What does "auth offloading" mean and why does it simplify services?
4. What happens if the auth plugin rejects a request — does the upstream ever see it?
