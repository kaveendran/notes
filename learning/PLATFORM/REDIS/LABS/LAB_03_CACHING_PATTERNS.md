# LAB 03 — Caching Patterns

## Goal
Implement cache-aside correctly, measure the speedup, handle invalidation, and defend against cache stampede — the failure mode that takes down real systems.

> Stack: Python + `redis`. A slow "database" is simulated with `time.sleep`.

---

## Step 0: Setup

```bash
pip install redis
docker run -d --name redis -p 6379:6379 redis:7-alpine
```
```python
import redis, time, json, threading
r = redis.Redis(host="localhost", port=6379, decode_responses=True)

def slow_db_query(product_id: int) -> dict:
    time.sleep(0.5)                      # pretend this is an expensive SQL join
    return {"id": product_id, "name": f"Product {product_id}", "price": 9.99}
```

---

## Step 1: Cache-Aside (Lazy Loading)

```python
def get_product(product_id: int) -> dict:
    key = f"cache:product:{product_id}"
    cached = r.get(key)
    if cached is not None:               # HIT
        return json.loads(cached)
    value = slow_db_query(product_id)    # MISS → load from DB
    r.set(key, json.dumps(value), ex=30) # populate with a 30s TTL
    return value

t = time.time(); get_product(1); print("cold:", time.time() - t)   # ~0.5s
t = time.time(); get_product(1); print("warm:", time.time() - t)   # ~0.0005s
```
You just turned a 500 ms call into a sub-millisecond one. That ratio is *why Redis exists*.

---

## Step 2: Invalidation on write

```python
def update_product(product_id: int, new_price: float):
    # write to DB (omitted) ...
    key = f"cache:product:{product_id}"
    r.delete(key)                        # simplest correct strategy: delete, let next read repopulate
    # (alternative: write-through — update the cache value here too)
```
**Rule:** *delete-on-write* is safer than *update-on-write* because it avoids caching a value that a concurrent transaction is also changing.

---

## Step 3: Cache penetration (missing keys)

Requests for non-existent products miss the cache *and* the DB every time. Cache the negative result:
```python
def get_product_safe(product_id: int):
    key = f"cache:product:{product_id}"
    cached = r.get(key)
    if cached == "__MISSING__":
        return None                      # known-absent, cached
    if cached is not None:
        return json.loads(cached)
    value = slow_db_query_returns_none_if_absent(product_id)
    if value is None:
        r.set(key, "__MISSING__", ex=10) # short TTL for negatives
        return None
    r.set(key, json.dumps(value), ex=30)
    return value
```

---

## Step 4: Demonstrate cache stampede

```python
def naive_get(product_id):
    key = f"cache:product:{product_id}"
    v = r.get(key)
    if v is None:
        v = slow_db_query(product_id)    # if 50 threads arrive here at once → 50 DB hits
        r.set(key, json.dumps(v), ex=30)
        return v
    return json.loads(v)

r.delete("cache:product:1")              # force a cold key
hits = []
def worker(): hits.append(naive_get(1))
threads = [threading.Thread(target=worker) for _ in range(50)]
[t.start() for t in threads]; [t.join() for t in threads]
# All 50 missed simultaneously → 50 calls to the slow DB. This is the stampede.
```

---

## Step 5: Stampede protection with a recompute lock

Only one caller recomputes; the rest briefly wait and then read the freshly-set value.
```python
def get_with_lock(product_id: int):
    key = f"cache:product:{product_id}"
    lock_key = f"lock:{key}"
    v = r.get(key)
    if v is not None:
        return json.loads(v)

    # Try to become the single recomputing worker
    if r.set(lock_key, "1", nx=True, px=5000):     # got the lock
        try:
            value = slow_db_query(product_id)
            r.set(key, json.dumps(value), ex=30)
            return value
        finally:
            r.delete(lock_key)
    else:
        # someone else is recomputing — wait briefly, then read
        for _ in range(50):
            time.sleep(0.02)
            v = r.get(key)
            if v is not None:
                return json.loads(v)
        return slow_db_query(product_id)            # fallback if lock holder is slow
```
Re-run the 50-thread test against `get_with_lock` → **1 DB hit**, not 50.

---

## Step 6: Measure hit rate

```python
info = r.info("stats")
hits, misses = info["keyspace_hits"], info["keyspace_misses"]
print(f"hit rate: {hits / (hits + misses):.2%}")
```

---

## Checkpoint
- [ ] Implemented cache-aside and measured cold vs warm latency
- [ ] Invalidate via delete-on-write
- [ ] Cached negative results to stop cache penetration
- [ ] Reproduced a cache stampede with concurrent threads
- [ ] Eliminated the stampede with a recompute lock (50 hits → 1)
- [ ] Read `keyspace_hits`/`keyspace_misses` to compute hit rate

→ Next: `LAB_04_PUBSUB_AND_STREAMS.md`
