# LAB 01 — Setup & CLI Fundamentals

## Goal
Get Redis running, build redis-cli muscle memory, and internalize strings, counters, and TTL — the foundation everything else builds on.

---

## Step 1: Run Redis (Docker — recommended)

```bash
# Plain Redis
docker run -d --name redis -p 6379:6379 redis:7-alpine

# OR Redis Stack (includes RediSearch, RedisJSON, vector search — needed for the project)
docker run -d --name redis-stack -p 6379:6379 -p 8001:8001 redis/redis-stack:latest
# RedisInsight GUI now at http://localhost:8001
```

Verify:
```bash
docker exec -it redis redis-cli PING       # → PONG
```

---

## Step 2: Enter the CLI and warm up

```bash
docker exec -it redis redis-cli
```
```redis
127.0.0.1:6379> PING
127.0.0.1:6379> SET greeting "hello redis"
127.0.0.1:6379> GET greeting
127.0.0.1:6379> DBSIZE
127.0.0.1:6379> TYPE greeting
127.0.0.1:6379> DEL greeting
127.0.0.1:6379> EXISTS greeting        # 0
```

---

## Step 3: Strings + atomic counters

```redis
SET pageviews 0
INCR pageviews            # 1
INCR pageviews            # 2
INCRBY pageviews 10       # 12
DECR pageviews            # 11
GET pageviews

# Atomicity proof: this would be a race in app code (read-modify-write),
# but INCR is a single atomic server-side op — safe across 1000 clients.
```

---

## Step 4: TTL / expiry — the cache foundation

```redis
SET session:abc "user-1042" EX 10     # expires in 10 seconds
TTL session:abc                        # ~10, counts down
GET session:abc
# wait 10 seconds...
TTL session:abc                        # -2  (key is gone)
GET session:abc                        # (nil)

# -1 means "exists, no expiry"
SET permanent "forever"
TTL permanent                          # -1

# Set expiry after the fact
EXPIRE permanent 30
PERSIST permanent                      # remove expiry → back to -1
```

---

## Step 5: Conditional sets (the lock primitive)

```redis
SET lock:job:7 "ownerA" NX        # OK  (NX = only if not exists)
SET lock:job:7 "ownerB" NX        # (nil) — already held
SET lock:job:7 "ownerC" XX        # OK  (XX = only if it exists)
SET lock:job:7 "ownerD" NX PX 5000   # acquire with 5s safety TTL
```

---

## Step 6: Inspect the server

```redis
INFO server
INFO memory
INFO stats
CONFIG GET maxmemory
CONFIG GET maxmemory-policy
SLOWLOG GET 5
```

---

## Step 7: SCAN, not KEYS (build the right habit now)

```redis
MSET user:1 a user:2 b user:3 c product:1 x
KEYS user:*          # WORKS but is O(n) and BLOCKS — never in prod
SCAN 0 MATCH user:* COUNT 100   # cursor-based, non-blocking — the right way
```

---

## Connect from Python (used in later labs)

```python
# pip install redis
import redis
r = redis.Redis(host="localhost", port=6379, decode_responses=True)
print(r.ping())                 # True
r.set("hello", "world", ex=60)
print(r.get("hello"))
print(r.incr("counter"))
```

---

## Checkpoint
- [ ] Redis (or Redis Stack) running and `PING` → `PONG`
- [ ] Used `SET/GET/DEL/EXISTS/TYPE`
- [ ] `INCR`/`INCRBY` and understand why it's atomic
- [ ] Watched a key expire via `TTL` (-2)
- [ ] Used `NX`/`XX`/`EX`/`PX` flags on `SET`
- [ ] Know to use `SCAN` instead of `KEYS`
- [ ] Connected from Python with a `decode_responses=True` client

→ Next: `LAB_02_DATA_STRUCTURES.md`
