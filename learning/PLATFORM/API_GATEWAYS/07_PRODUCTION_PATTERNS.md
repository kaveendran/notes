# API Gateway — Production Patterns

> **Goal:** Circuit breaking, retries, timeouts, health checks, canary releases — the patterns that keep your gateway resilient.

---

## Timeouts

**Every request must have a timeout.** Without timeouts, a slow upstream holds a gateway connection open indefinitely. Under load, all connections fill up → gateway stops serving all traffic.

Three timeouts you must configure:

```yaml
# Kong service config
services:
  - name: order-service
    url: http://order-svc:8080
    connect_timeout: 3000       # ms to establish TCP connection
    write_timeout: 10000        # ms for gateway to send request to upstream
    read_timeout: 30000         # ms to wait for upstream response
```

**Rules of thumb:**
- Connect timeout: 1–5 seconds (if TCP connection takes longer, something's wrong)
- Read timeout: depends on your SLA. If client expects response in 30s, set 25s here
- For expensive operations (reports, exports): longer is acceptable, but use async instead

**What happens on timeout:** Gateway returns `504 Gateway Timeout` to client. Client should retry (if idempotent) or show error.

---

## Retries

Automatic retry of failed requests. Only retry **safe and idempotent** requests:
- Safe: GET, HEAD (no side effects)
- Idempotent: PUT, DELETE (same result if called once or 100 times)
- **NEVER retry POST** (creates duplicate orders, charges, etc.)

```yaml
services:
  - name: order-service
    url: http://order-svc:8080
    retries: 3                  # retry up to 3 times on failure
```

**What triggers a retry:**
- TCP connection refused (pod restarting)
- TCP connection reset
- Response timeout (upstream never responded)
- `502 Bad Gateway`

**What does NOT trigger a retry:**
- `4xx` errors (client errors, retrying won't help)
- `500` errors if not idempotent (could cause duplicate processing)

**Retry with backoff (NGINX upstream):**
```nginx
upstream order_service {
    server order-svc-1:8080;
    server order-svc-2:8080;
    server order-svc-3:8080;
}

location /api/orders/ {
    proxy_pass http://order_service;
    proxy_next_upstream error timeout http_502 http_503;
    proxy_next_upstream_tries 3;
    proxy_next_upstream_timeout 10s;
}
```

NGINX retries on the **next upstream** (different server), not the same one. This handles the "one server is down" case naturally.

---

## Circuit Breaker

**The problem without circuit breaker:**
```
Order Service becomes slow (DB overloaded)
Gateway sends request → waits 30s → timeout
Meanwhile, 1000 more requests arrive → all waiting 30s
Gateway connection pool exhausted → ALL services fail, not just order-service
```

**Circuit breaker pattern:**
```
CLOSED state: requests pass through normally
  ↓ if error rate > threshold for window period
OPEN state: immediately reject requests (no waiting), return 503
  ↓ after sleep_window seconds
HALF-OPEN state: allow 1 request through to test if service recovered
  ↓ if succeeds: → CLOSED
  ↓ if fails: → OPEN again
```

```yaml
# Kong (requires health check configuration)
upstreams:
  - name: order-service
    healthchecks:
      passive:                          # based on actual traffic
        healthy:
          successes: 2                  # 2 successes → healthy
        unhealthy:
          http_failures: 3              # 3 consecutive failures → unhealthy
          http_statuses: [500, 502, 503, 504]
          timeouts: 2
      active:                           # probe the /health endpoint
        healthy:
          interval: 5                   # check every 5s
          successes: 2
        unhealthy:
          interval: 5
          http_failures: 3
        http_path: /health
```

When a target is marked unhealthy, Kong stops routing to it (circuit open). Active health checks probe it until it's healthy again (circuit close).

---

## Health Checks

**Two types:**

### Active (Proactive)
Gateway periodically sends HTTP requests to `/health` endpoint of each upstream instance. If it returns non-200, mark instance unhealthy and stop routing to it.

```yaml
      active:
        http_path: /health
        healthy:
          interval: 10          # check every 10 seconds
          successes: 2          # 2 consecutive successes = healthy
        unhealthy:
          interval: 5           # check more frequently if unhealthy
          http_failures: 3      # 3 failures = unhealthy
```

**Your service's `/health` endpoint should check:**
- Can it connect to the database?
- Can it connect to Redis/cache?
- Is it not running out of memory?
- Return `200` if fully operational, `503` if degraded

### Passive (Reactive)
Gateway watches actual traffic. If responses from an upstream are failing (5xx, timeouts), mark it unhealthy without sending probes.

```yaml
      passive:
        healthy:
          http_statuses: [200, 201, 202, 204, 301, 302]
          successes: 5
        unhealthy:
          http_statuses: [429, 500, 503]
          http_failures: 5
          timeouts: 3
```

**Use both.** Active catches dead instances before real traffic hits them. Passive catches instances that are responding but returning errors.

---

## Canary Releases / Traffic Splitting

Deploy new version to 10% of traffic first. If no errors, gradually increase.

```yaml
# Kong (using traffic-splitting plugin or weighted upstreams)
upstreams:
  - name: order-service-canary
    targets:
      - target: order-svc-v1:8080
        weight: 90              # 90% to stable v1
      - target: order-svc-v2:8080
        weight: 10              # 10% to new v2
```

Increase weight of v2 over time: 10% → 25% → 50% → 100%.

**Header-based canary (opt-in):**
```yaml
routes:
  - name: orders-v2-canary
    paths: [/api/orders]
    headers:
      X-Beta-User: ["true"]     # only users with this header get v2
    service: order-service-v2
  - name: orders-stable
    paths: [/api/orders]
    service: order-service-v1
```

Internal testers send `X-Beta-User: true`. Everyone else gets v1.

---

## Request Queuing / Load Shedding

When your upstream is at capacity, don't accept more work — reject it early with `503`.

Better to fail fast (client gets immediate error and can retry elsewhere) than queue forever (everyone waits, eventually times out anyway).

```nginx
# NGINX — limit concurrent connections per upstream
upstream order_service {
    server order-svc:8080 max_conns=100;  # max 100 concurrent to this server
    queue 50 timeout=10s;                 # queue up to 50 more, reject after 10s
}
```

When queue is full: `502 Bad Gateway` immediately. Client knows to back off.

---

## Global Rate Limiting vs Service Rate Limiting

**Global limit:** Total traffic the gateway accepts, regardless of which service.
**Service limit:** Traffic to a specific service.

```yaml
plugins:
  # Global — protect the entire gateway
  - name: rate-limiting
    config:
      minute: 100000
      limit_by: ip
      policy: redis

  # Service-specific — protect expensive service
  - name: rate-limiting
    service: ml-inference-service
    config:
      minute: 1000            # ML is expensive, strict limit
      limit_by: consumer
      policy: redis
```

---

## Connection Pooling (Keep-Alive)

Opening a new TCP connection per request = wasted latency. Reuse connections.

```nginx
upstream order_service {
    server order-svc:8080;
    keepalive 32;              # maintain 32 persistent connections per worker
    keepalive_requests 100;    # reuse connection for up to 100 requests
    keepalive_timeout 60s;     # close idle connection after 60s
}

location /api/orders/ {
    proxy_pass http://order_service;
    proxy_http_version 1.1;               # required for keepalive
    proxy_set_header Connection "";       # remove "close" header
}
```

**Impact:** For services under load, connection reuse reduces latency by 5–15ms per request (no TCP handshake + TLS handshake overhead).

---

## Graceful Degradation

When an upstream is down, return cached data or a default response instead of error:

```lua
-- Kong custom Lua plugin
local function get_orders(order_id)
    local ok, response = pcall(kong.service.request.get_body)
    if not ok or response.status >= 500 then
        -- Upstream failed, return cached response
        local cached = kong.cache:get("orders:" .. order_id)
        if cached then
            return cached, "stale"
        end
        -- No cache, return empty fallback
        return { orders = [], message = "Service temporarily unavailable" }, "fallback"
    end
    return response, "fresh"
end
```

**Not all endpoints can degrade gracefully.** A payment endpoint should never return a fake success. An order history endpoint can return stale cached data.

---

## Production Checklist

```
TIMEOUTS
  [ ] connect_timeout configured (3s)
  [ ] read_timeout configured (appropriate for SLA)
  [ ] All services have timeouts, no defaults

RETRIES
  [ ] Retries only on safe/idempotent methods
  [ ] POST endpoints have retries disabled
  [ ] next_upstream configured (try different instance)

HEALTH CHECKS
  [ ] Active health checks on all upstreams
  [ ] Passive health checks enabled
  [ ] /health endpoint on every service checks dependencies

CIRCUIT BREAKING
  [ ] Unhealthy thresholds configured
  [ ] Recovery (healthy) thresholds configured

RATE LIMITING
  [ ] Redis configured (not in-memory) for distributed limiting
  [ ] Per-consumer limits on authenticated routes
  [ ] Per-IP limits on public routes
  [ ] Rate limit headers returned on all responses

OBSERVABILITY
  [ ] Access logs with request_id, consumer, latency, status
  [ ] Prometheus metrics endpoint enabled
  [ ] Trace headers (traceparent) injected
  [ ] Alerts on error rate, latency, upstream health

SECURITY
  [ ] TLS 1.2+ only, TLS 1.0/1.1 disabled
  [ ] Authorization header stripped before forwarding
  [ ] Security response headers added (HSTS, X-Frame-Options)
  [ ] Request size limit configured
```

---

## Check Your Understanding

1. Without a circuit breaker, how does one slow upstream take down your entire gateway?
2. Why should you never retry POST requests automatically?
3. What is the difference between active and passive health checks? When does each trigger?
4. A canary deployment sends 10% of traffic to v2. After 30 minutes, error rate on v2 is 0.5% vs 0.1% on v1. What do you do?
5. Why does connection pooling reduce latency even if the server response time is unchanged?
