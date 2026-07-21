# LAB 05 — Rate Limiting & Distributed Locks

## Goal
Build three rate limiters (fixed window, sliding window, token bucket) and a correct distributed lock — using Lua to make check-then-act logic atomic. This is the coordination layer of real distributed systems.

---

## Part A — Rate Limiting

### A1: Fixed window (simplest, has edge bursts)
```python
import redis, time
r = redis.Redis(decode_responses=True)

def fixed_window(user: str, limit=10, window=60) -> bool:
    bucket = int(time.time()) // window
    key = f"rl:fixed:{user}:{bucket}"
    count = r.incr(key)
    if count == 1:
        r.expire(key, window)
    return count <= limit
```
⚠️ Flaw: 10 requests at 0:59 + 10 at 1:00 = 20 in ~1 second across the window boundary.

### A2: Sliding window (accurate, sorted set of timestamps)
```python
def sliding_window(user: str, limit=10, window=60) -> bool:
    key = f"rl:slide:{user}"
    now = time.time()
    pipe = r.pipeline()
    pipe.zremrangebyscore(key, 0, now - window)   # drop old entries
    pipe.zadd(key, {f"{now}:{id(object())}": now})# record this request
    pipe.zcard(key)                                # count in window
    pipe.expire(key, window)
    _, _, count, _ = pipe.execute()
    return count <= limit
```
Accurate to the second — no boundary burst.

### A3: Token bucket via Lua (atomic, allows controlled bursts)
The gold standard: tokens refill at a steady rate, requests consume tokens, bursts allowed up to bucket capacity. Must be atomic → Lua.
```python
TOKEN_BUCKET = """
local key      = KEYS[1]
local rate     = tonumber(ARGV[1])   -- tokens per second
local capacity = tonumber(ARGV[2])   -- max burst
local now      = tonumber(ARGV[3])
local cost     = tonumber(ARGV[4])

local data    = redis.call('HMGET', key, 'tokens', 'ts')
local tokens  = tonumber(data[1]) or capacity
local last    = tonumber(data[2]) or now

-- refill based on elapsed time
tokens = math.min(capacity, tokens + (now - last) * rate)

local allowed = tokens >= cost
if allowed then tokens = tokens - cost end

redis.call('HMSET', key, 'tokens', tokens, 'ts', now)
redis.call('EXPIRE', key, math.ceil(capacity / rate) * 2)
return allowed and 1 or 0
"""

bucket = r.register_script(TOKEN_BUCKET)

def token_bucket(user: str, rate=1, capacity=10) -> bool:
    return bool(bucket(keys=[f"rl:tb:{user}"], args=[rate, capacity, time.time(), 1]))
```
Why Lua: the read-modify-write of `tokens` must be one atomic step, or two concurrent requests both see "9 tokens" and both pass.

### Test it
```python
allowed = sum(token_bucket("ada") for _ in range(15))
print(f"{allowed}/15 allowed")   # ~10 (capacity), rest rejected
```

---

## Part B — Distributed Locks

### B1: Acquire — `SET key token NX PX`
```python
import uuid
def acquire(resource: str, ttl_ms=30000):
    token = str(uuid.uuid4())                      # unique → proves ownership
    ok = r.set(f"lock:{resource}", token, nx=True, px=ttl_ms)
    return token if ok else None
```
- `NX` → only one acquirer wins.
- `PX` (TTL) → a crashed holder can't deadlock forever.

### B2: Release — must be atomic (Lua), check-then-delete
```python
RELEASE = """
if redis.call('GET', KEYS[1]) == ARGV[1] then
    return redis.call('DEL', KEYS[1])
else
    return 0
end
"""
release_script = r.register_script(RELEASE)

def release(resource: str, token: str) -> bool:
    return bool(release_script(keys=[f"lock:{resource}"], args=[token]))
```
**Why the token + Lua matter:** if your work outran the TTL, the lock expired and someone else acquired it. A naive `DEL` would delete *their* lock. Checking the token (atomically) prevents releasing a lock you no longer own.

### B3: Use it
```python
token = acquire("invoice:7")
if token:
    try:
        # critical section — only one worker across the whole fleet runs this
        process_invoice(7)
    finally:
        release("invoice:7", token)
else:
    print("busy — another worker holds the lock")
```

### B4: Production note — Redlock
For a single Redis instance, the above is correct enough for most apps. If you need a lock that survives the loss of any single Redis node, the **Redlock** algorithm acquires the lock on a majority of N independent masters. The `redlock-py` / `redis-py` `Lock` helpers implement variants. (Redlock's safety is debated — for most workloads, a single-instance lock + idempotent operations is the pragmatic choice.)

---

## Checkpoint
- [ ] Built a fixed-window limiter and identified its boundary-burst flaw
- [ ] Built an accurate sliding-window limiter with a sorted set
- [ ] Built an atomic token-bucket limiter in Lua (`register_script`)
- [ ] Acquired a lock with `SET NX PX` and a unique token
- [ ] Released it atomically with a check-then-delete Lua script
- [ ] Can explain why the token + Lua prevent releasing someone else's lock

→ Next: `LAB_06_PERSISTENCE_AND_HA.md`
