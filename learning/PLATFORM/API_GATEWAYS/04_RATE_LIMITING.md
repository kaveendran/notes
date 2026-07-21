# API Gateway — Rate Limiting

> **Goal:** Understand every rate limiting algorithm, how they're implemented, and how to configure them correctly.

---

## Why Rate Limiting

Without rate limiting:
- One buggy client hammers your API with 50,000 req/s → your service crashes for everyone
- Competitor scrapes your entire product catalog in 10 minutes
- Attacker brute-forces login endpoint — 1000 password attempts/second
- Your database falls over from legitimate traffic spike

Rate limiting = **protecting your system by controlling the rate of incoming requests**.

---

## The 4 Algorithms

### Algorithm 1: Fixed Window Counter

**How it works:**
- Divide time into fixed windows: 12:00:00–12:01:00, 12:01:00–12:02:00, etc.
- Each window has a counter per client
- Counter resets at window boundary

```
Window: 12:00 - 12:01  |  Limit: 100 req/min
User A: 99 requests     → allowed
User A: request 100     → allowed
User A: request 101     → 429 Too Many Requests

12:01:00 hits → counter resets to 0
User A: request 1       → allowed again
```

**Problem — boundary burst:**
```
11:59:50 → 100 requests (legal, within 11:59–12:00 window)
12:00:00 → counter resets
12:00:05 → 100 more requests (legal, within 12:00–12:01 window)

Result: 200 requests in 15 seconds — double the limit
```

**Use when:** You don't care about bursts at window boundaries, simple to implement, Redis `INCR` + `EXPIRE`.

### Algorithm 2: Sliding Window Log

**How it works:**
- Keep a timestamp log of every request
- On each request, count timestamps within the last `window_size` seconds
- If count < limit → allow and add timestamp; else → reject

```
Limit: 5 req/min
Log: [12:00:10, 12:00:20, 12:00:30, 12:00:40, 12:00:50]

Request at 12:01:05:
  Count timestamps in [12:00:05, 12:01:05] = 5 → REJECT (at limit)

Request at 12:01:15:
  Count timestamps in [12:00:15, 12:01:15] = 4 (12:00:10 expired) → ALLOW
  Add 12:01:15 to log
```

**Precise.** No boundary burst problem. **Expensive** — stores every request timestamp. For 1M users at 100 req/min = 100M log entries in Redis. Don't use at scale.

### Algorithm 3: Sliding Window Counter (Hybrid) ← Most Common in Production

**How it works:**
- Keep counters per fixed window
- Approximate the sliding window by weighting the previous window's count

```
current_count = (prev_window_count × overlap_fraction) + current_window_count

overlap_fraction = how much of the previous window is still within the sliding window
```

**Example:**
```
Limit: 100 req/min
Prev window (11:59-12:00): 80 requests
Current window (12:00-12:01): 20 requests
Current time: 12:00:30 (30s into current window = 50% overlap with previous)

Estimated rate = (80 × 0.5) + 20 = 60 requests
→ 40 more requests allowed
```

**This is how Kong, Redis-Cell, and Nginx rate limiters work.** It's an approximation but good enough — errors < 0.003% at 95th percentile.

### Algorithm 4: Token Bucket

**How it works:**
- Each client has a "bucket" that holds up to `capacity` tokens
- Tokens refill at `rate` tokens/second
- Each request consumes 1 token (or more for expensive operations)
- Request blocked if 0 tokens

```
Capacity: 10 tokens
Refill: 2 tokens/second
Current: 10 tokens (full)

Burst: 10 requests in 1 second → consumes all 10 tokens → next request waits
After 5 seconds: 10 tokens refilled
```

**Key property: allows bursts.** A user who hasn't made requests for 10 minutes has a full bucket and can burst. This is usually what you want — punish sustained overload, not occasional bursts.

**Use when:** You want to allow burst traffic but prevent sustained abuse. AWS API Gateway, Stripe's rate limiter.

### Algorithm 5: Leaky Bucket

**How it works:**
- Requests enter a queue (the "bucket")
- Requests are processed at a fixed rate ("leak")
- Queue full → requests dropped

**Smooths traffic** — output is always at a constant rate regardless of input bursts. Used for **traffic shaping**, not just limiting.

**Use when:** You need guaranteed steady output rate, not just limiting. Less common for API gateways.

---

## Rate Limit Dimensions — What You're Limiting Per

This is as important as the algorithm. You can limit per:

| Dimension | Example | Use For |
|---|---|---|
| **IP address** | 1000 req/hr per IP | Unauthenticated endpoints, DDoS protection |
| **User ID** | 100 req/min per user | Authenticated endpoints, fair use |
| **API Key / Consumer** | 10,000 req/day per key | Developer APIs, paid tiers |
| **Tenant** | 50,000 req/day per org | SaaS, enterprise tiers |
| **Route** | 500 req/min for /search | Protect expensive endpoints |
| **Global** | 100,000 req/min total | Absolute system capacity cap |

In production: **combine dimensions**. A user gets 100 req/min AND the `/search` route gets 500 req/min AND the system gets 100,000 req/min total. All three limits apply — the first one hit triggers rejection.

---

## Distributed Rate Limiting (Why Redis is Required)

If your gateway runs on 3 nodes, a simple in-memory counter fails:

```
Node 1 counter: User A = 40 requests
Node 2 counter: User A = 40 requests
Node 3 counter: User A = 40 requests

Total: 120 requests — 20% over limit, and the limit was never enforced
```

**Solution: centralised counter in Redis**

```
All nodes: INCR rate_limit:user:42:window:202601031400   (atomic Redis operation)
If result > limit → reject with 429
```

Redis `INCR` is atomic — no race conditions. `EXPIRE` on the key handles window resets.

**Kong rate limit config:**
```yaml
plugins:
  - name: rate-limiting
    service: order-service
    config:
      minute: 100           # 100 req/min per consumer
      hour: 5000            # 5000 req/hr per consumer
      day: 50000            # 50000 req/day per consumer
      limit_by: consumer    # or: ip, credential, service, header
      policy: redis         # use redis for distributed counting (not local)
      redis_host: redis.internal
      redis_port: 6379
      fault_tolerant: true  # if redis down, allow requests through (availability > correctness)
```

---

## Response Headers (What You Must Return)

When rate limiting, always return these headers so clients can adapt:

```
HTTP/1.1 200 OK
X-RateLimit-Limit-Minute: 100      # the limit
X-RateLimit-Remaining-Minute: 74   # requests left this window
X-RateLimit-Reset-Minute: 1735690800  # Unix timestamp when window resets
Retry-After: 32                     # (on 429) seconds until they can retry
```

If you don't return these, clients don't know why they're getting 429s or when to retry. Exponential backoff without `Retry-After` leads to thundering herd.

---

## Status Code and Response

**429 Too Many Requests** is the correct status code. Return a clear body:

```json
{
  "error": "rate_limit_exceeded",
  "message": "Too many requests. You are allowed 100 requests per minute.",
  "retry_after": 32
}
```

Not `403 Forbidden` (that's auth). Not `503 Service Unavailable` (that's backend down). `429`.

---

## Practical Configurations

### Scenario 1: Public API — No Auth Required
```yaml
plugins:
  - name: rate-limiting
    route: public-search-route
    config:
      minute: 30
      limit_by: ip
      policy: redis
      hide_client_headers: false
```

### Scenario 2: Authenticated API — Per User
```yaml
plugins:
  - name: rate-limiting
    service: order-service
    config:
      minute: 100
      hour: 2000
      limit_by: consumer    # requires key-auth or jwt plugin to identify consumer
      policy: redis
```

### Scenario 3: Tiered Rate Limits (Free vs Paid)
```yaml
# Free tier consumer group
plugins:
  - name: rate-limiting
    consumer_group: free-tier
    config:
      minute: 10
      day: 1000

# Paid tier consumer group  
plugins:
  - name: rate-limiting
    consumer_group: paid-tier
    config:
      minute: 1000
      day: 100000
```

Assign consumers to groups when they upgrade their plan.

---

## Common Mistakes

1. **Limiting by IP behind a load balancer** — all traffic looks like it comes from the LB's IP. You get 1000 users sharing one rate limit. Fix: use `X-Forwarded-For`, configure gateway to trust it.

2. **No Redis in multi-node setup** — each node has its own counter, actual limit is `limit × node_count`. Fix: always use Redis policy in production.

3. **`fault_tolerant: false` in Kong** — if Redis is down, all requests get rejected. This turns a Redis outage into a full API outage. Usually set to `true` unless you require strict limiting.

4. **Only limiting by IP for authenticated endpoints** — a user behind NAT shares IP with 100 others. One user's burst affects everyone. Fix: limit authenticated endpoints by consumer/user.

5. **No `Retry-After` header** — clients retry immediately in a loop, making the problem worse. Always return it on 429.

---

## Check Your Understanding

1. What is the boundary burst problem with Fixed Window and how does Sliding Window fix it?
2. Why does rate limiting require Redis in a multi-gateway-node deployment?
3. You have a `/search` endpoint that's CPU-intensive. A user can do 100 req/min overall but you only want 20 req/min on `/search`. How do you configure this?
4. What's the correct HTTP status code for rate limit exceeded, and what headers must you return?
5. Token bucket allows bursts. When is this a problem?
