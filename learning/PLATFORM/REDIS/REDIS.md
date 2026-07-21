# Redis — The Complete Note

> **Redis** = **RE**mote **DI**ctionary **S**erver. An in-memory, single-threaded, key-value data structure store used as a cache, message broker, database, and coordination layer. Microsecond reads, sub-millisecond writes.

---

## Module Index

| # | File | What it covers |
|---|------|----------------|
| 📘 | `REDIS.md` (this note) | Why Redis, what we use it for, data structures, persistence, replication, clustering, patterns, production |
| 🧪 | `LABS/LAB_01_SETUP_AND_CLI.md` | Install, redis-cli, strings, TTL, INCR |
| 🧪 | `LABS/LAB_02_DATA_STRUCTURES.md` | Lists, sets, hashes, sorted sets, streams, bitmaps, HyperLogLog |
| 🧪 | `LABS/LAB_03_CACHING_PATTERNS.md` | Cache-aside, write-through, TTL, stampede protection |
| 🧪 | `LABS/LAB_04_PUBSUB_AND_STREAMS.md` | Pub/Sub, Streams, consumer groups |
| 🧪 | `LABS/LAB_05_RATE_LIMIT_AND_LOCKS.md` | Token bucket, sliding window, distributed locks, Lua |
| 🧪 | `LABS/LAB_06_PERSISTENCE_AND_HA.md` | RDB/AOF, replication, Sentinel, Cluster |
| 🚀 | `PROJECT_AGENT_BACKPLANE.md` | Capstone: Redis as the runtime backplane for an LLM agent system |

---

## 1. Why Redis? (The Why)

Every backend eventually hits the same wall: the database is the bottleneck. Disk-backed databases (Postgres, MySQL) are durable and consistent, but a query touches disk, parses SQL, plans, locks, and serializes. That's **milliseconds**. When you serve the same data thousands of times per second, those milliseconds compound into latency, CPU, and money.

Redis answers a different question: *what if the entire dataset lived in RAM, and the server spoke a tiny binary protocol over a single thread with no locking?*

### The core value propositions

| Reason | What it buys you |
|--------|------------------|
| **Speed** | Data lives in RAM. Reads/writes are O(1) for most ops. ~100k–1M ops/sec from a single node, p99 well under 1 ms. |
| **Data structures, not just blobs** | Memcached gives you `string → string`. Redis gives you lists, sets, sorted sets, hashes, streams, bitmaps, geospatial indexes — *server-side* operations on rich types. |
| **Atomicity** | Single-threaded command execution means every command is atomic. `INCR`, `SETNX`, sorted-set updates — no race conditions, no application-level locking. |
| **Versatility** | One tool that is a cache, a queue, a pub/sub bus, a rate limiter, a session store, a leaderboard, a lock manager, and (with modules) a search engine and vector DB. |
| **Simplicity** | A single binary, no dependencies, a human-readable protocol you can speak over `telnet`. Operationally boring in the best way. |
| **TTL built in** | Every key can expire. This is what makes Redis a *natural* cache rather than a database you have to garbage-collect yourself. |

### The mental model

> Redis is a **shared, networked, persistent (optional) data structure library** that all your app servers can talk to. Think of it as the `dict`, `list`, `set`, and `heapq` from your language's standard library — but living in a separate process that survives restarts and is reachable by every node in your fleet, with atomic operations and expiry.

That reframing is the key. You're not "adding a cache." You're giving your distributed system a place to keep **shared mutable state** that is fast, atomic, and ephemeral.

---

## 2. What We Use Redis For (The What)

These are the canonical, production-proven use cases. Each maps to a lab and/or the capstone project.

| Use case | How it works | Redis primitive |
|----------|--------------|-----------------|
| **Caching** | Store expensive query/computation results with a TTL; serve from RAM instead of recomputing. | `GET`/`SET` + `EX`, `HASH` |
| **Session store** | Keep web session state outside the app server so any node can serve any user (stateless app tier). | `HASH` + TTL |
| **Rate limiting** | Count requests per user/IP per window; reject over the limit. | `INCR` + `EXPIRE`, sorted sets, Lua |
| **Leaderboards / ranking** | Maintain a sorted score → member index, query top-N or a member's rank in O(log n). | `ZSET` (sorted set) |
| **Queues / job processing** | Producers push tasks, workers pop them; reliable delivery with consumer groups. | `LIST` (`LPUSH`/`BRPOP`), `STREAM` |
| **Pub/Sub messaging** | Broadcast events to many subscribers (chat, notifications, live updates). | `PUBLISH`/`SUBSCRIBE`, Streams |
| **Distributed locks** | Coordinate exclusive access across processes (only one worker runs a job). | `SET NX PX`, Redlock |
| **Counters & metrics** | Real-time counts (views, likes, online users) without hammering the DB. | `INCR`, `HyperLogLog`, bitmaps |
| **Deduplication / seen-sets** | "Have I processed this ID before?" in O(1). | `SET`, `SETNX`, Bloom filter (module) |
| **Geospatial** | "Find drivers within 2 km." | `GEO` commands (sorted-set backed) |
| **Full-text & vector search** | Search documents, semantic similarity for RAG/agents. | RediSearch + vector index (Redis Stack) |
| **Feature flags / config** | Hot configuration readable by every node instantly. | `HASH`, pub/sub for invalidation |

### When NOT to use Redis (just as important)

- **As your only durable system of record** for critical financial/transactional data. Redis is RAM-first; even with AOF you can lose the last fraction of a second on crash. Use it *alongside* a durable DB.
- **For datasets that don't fit in RAM.** RAM is expensive. If your working set is 2 TB, Redis is the wrong tool (or you need careful eviction + a cache-only role).
- **For complex multi-key queries / joins / ad-hoc analytics.** Redis has no query planner. Model your access patterns explicitly, or use a real database.
- **When strong cross-key transactional consistency matters.** `MULTI/EXEC` is limited; it is not a relational transaction.

---

## 3. Architecture: Why It's Fast

```
        ┌─────────────────────────────────────────┐
        │              Redis Server                 │
        │                                           │
 clients│   ┌──────────────┐    ┌───────────────┐  │
 ───────┼──▶│  Event Loop   │───▶│  Command      │  │
 (TCP)  │   │ (epoll/kqueue)│    │  Dispatch     │  │
 ───────┼──▶│  SINGLE       │    │  (atomic,     │  │
 ───────┼──▶│  THREAD       │    │   serial)     │  │
        │   └──────────────┘    └───────┬───────┘  │
        │                               ▼          │
        │                    ┌──────────────────┐  │
        │                    │  In-RAM Keyspace  │  │
        │                    │  (hash table of   │  │
        │                    │   key → object)   │  │
        │                    └─────────┬─────────┘  │
        │                              ▼            │
        │                   ┌────────────────────┐ │
        │                   │ Persistence (async) │ │
        │                   │   RDB snapshot       │ │
        │                   │   AOF append log     │ │
        │                   └────────────────────┘ │
        └─────────────────────────────────────────┘
```

**Why single-threaded is a feature, not a bug:**

- No locks, no mutexes, no context-switch overhead. The CPU never fights itself.
- Every command runs to completion before the next starts → **everything is atomic for free**.
- The bottleneck is rarely CPU; it's the network and RAM. A single core easily saturates a 10 GbE link with small ops.
- Modern Redis (6+) uses **multiple I/O threads** for *reading/writing sockets*, but command *execution* stays serial. (Redis 7+ and the Valkey fork push further on this.)

> **Implication for you:** A single slow command (`KEYS *`, a huge `SORT`, an O(n) `LRANGE` over a million-element list) blocks *every other client*. The cardinal sin in Redis is the O(n) command on a large structure. Always think about command complexity.

---

## 4. Data Structures — The Heart of Redis

This is what separates Redis from a dumb cache. Pick the structure that matches your access pattern; the server does the work.

### 4.1 Strings — the workhorse
The value is a byte string (text, JSON, a number, a serialized blob, even an image up to 512 MB).

```bash
SET user:1042:name "Ada"
GET user:1042:name
SET session:abc "{...json...}" EX 3600     # expire in 1 hour
SETNX lock:job:7 "owner-A"                  # set only if not exists (lock primitive)
INCR pageviews                              # atomic counter, returns new value
INCRBY downloads 5
APPEND log:line "more text"
MGET k1 k2 k3                               # batch get
SET cfg:flag 1 XX                           # set only if it already exists
```
**Use for:** caching serialized objects, counters, flags, locks, simple sessions.

### 4.2 Hashes — objects / field maps
A key holding a map of field → value. Lets you update one field without rewriting the whole blob.

```bash
HSET user:1042 name "Ada" age 36 plan "pro"
HGET user:1042 plan
HGETALL user:1042
HINCRBY user:1042 logins 1
HDEL user:1042 age
HEXPIRE user:1042 60 FIELDS 1 plan          # Redis 7.4+: per-field TTL
```
**Use for:** representing objects (a user, a config), session data, shopping carts. More memory-efficient than many string keys.

### 4.3 Lists — ordered, linked-list semantics
Push/pop from either end in O(1). The classic queue/stack.

```bash
LPUSH queue:emails "job1" "job2"            # push to head
RPUSH queue:emails "job3"                   # push to tail
RPOP queue:emails                           # pop from tail (FIFO with LPUSH)
BRPOP queue:emails 5                         # BLOCKING pop, wait up to 5s
LRANGE queue:emails 0 -1                     # view all (O(n) — careful!)
LLEN queue:emails
LMOVE src dst LEFT RIGHT                      # atomic move between lists (reliable queue)
```
**Use for:** simple job queues (`LPUSH`/`BRPOP`), activity feeds, "latest N" lists (with `LTRIM`).

### 4.4 Sets — unordered, unique members
Membership tests and set algebra in O(1)/O(n).

```bash
SADD tags:post:9 "redis" "cache" "db"
SISMEMBER tags:post:9 "redis"               # O(1) membership
SCARD tags:post:9                            # count
SMEMBERS tags:post:9
SINTER online:users premium:users           # intersection (e.g., online AND premium)
SUNION / SDIFF
SPOP / SRANDMEMBER                           # random member (raffles, sampling)
```
**Use for:** tags, unique visitors, "who's online," dedup, relationship sets, "users who did X AND Y".

### 4.5 Sorted Sets (ZSET) — the killer feature
Every member has a `score`; members are kept ordered by score. Range queries and rank lookups in **O(log n)**.

```bash
ZADD leaderboard 1500 "ada" 1320 "linus" 1780 "grace"
ZINCRBY leaderboard 50 "ada"                 # bump a score atomically
ZREVRANGE leaderboard 0 9 WITHSCORES         # top 10
ZRANK leaderboard "ada"                       # what rank is Ada?
ZREVRANK leaderboard "ada"
ZRANGEBYSCORE leaderboard 1000 1500          # everyone in a score band
ZREMRANGEBYRANK leaderboard 0 -101           # keep only top 100
```
**Use for:** leaderboards, priority queues, **time-ordered indexes** (score = timestamp → sliding-window rate limiting, "events in last 60s"), top-N rankings, autocomplete with scores.

> **Pro pattern:** Sorted sets with `score = unix_timestamp_ms` are the backbone of sliding-window rate limiters and time-range queries. You'll use this in `LAB_05`.

### 4.6 Streams — append-only log (Redis 5+)
An immutable, time-ordered log with consumer groups. This is Redis's answer to Kafka-lite messaging with **at-least-once delivery and acknowledgement**.

```bash
XADD events * type "click" user "1042"       # * = auto-generated ID (ts-seq)
XLEN events
XRANGE events - +                            # read range
XREAD COUNT 10 BLOCK 0 STREAMS events $       # tail the stream, block for new
# Consumer groups: each message delivered to one consumer per group
XGROUP CREATE events workers $ MKSTREAM
XREADGROUP GROUP workers c1 COUNT 1 STREAMS events >
XACK events workers <id>                      # acknowledge processed
XPENDING events workers                       # see un-acked (for retries)
```
**Use for:** event sourcing, reliable job queues that need acks/retries, activity logs, fan-out to multiple consumer groups. **Prefer Streams over Lists** when you need delivery guarantees, replay, or multiple independent consumers.

### 4.7 Specialized structures

| Structure | Command family | Use case |
|-----------|----------------|----------|
| **Bitmaps** | `SETBIT`, `GETBIT`, `BITCOUNT` | Per-user daily active flags, A/B buckets — 1 bit per user, insanely memory-efficient. |
| **HyperLogLog** | `PFADD`, `PFCOUNT` | Approximate unique counts (unique visitors) in ~12 KB regardless of cardinality. |
| **Geospatial** | `GEOADD`, `GEOSEARCH` | "Within radius" queries; backed by a sorted set. |
| **Bloom filter** *(module)* | `BF.ADD`, `BF.EXISTS` | Probabilistic "have I seen this?" with tiny memory. |

---

## 5. Keyspace, Expiry & Eviction

### Key naming convention
Use `:` as a namespace separator. Make keys descriptive and predictable.
```
object-type:id:field      →  user:1042:profile
                              session:abc123
                              ratelimit:user:1042:1709500000
                              cache:product:9:detail
```

### TTL / Expiry
```bash
EXPIRE key 60          # expire in 60s
PEXPIRE key 60000      # milliseconds
TTL key                # seconds remaining (-1 = no expiry, -2 = gone)
PERSIST key            # remove expiry
SET key val EX 60      # set + expire atomically (preferred)
```
Expiry is how Redis stays a *cache* and not a leaking memory hog. **Always set a TTL on cache keys.**

### Eviction policies (what happens when `maxmemory` is hit)
Set `maxmemory` and `maxmemory-policy` in `redis.conf`:

| Policy | Behavior | When to use |
|--------|----------|-------------|
| `noeviction` | Reject writes (errors) | Redis-as-database; you never want silent data loss |
| `allkeys-lru` | Evict least-recently-used across all keys | **General cache** (most common) |
| `allkeys-lfu` | Evict least-*frequently*-used | Cache where some keys are hot long-term |
| `volatile-lru` | LRU but only among keys with a TTL | Mixed: durable keys + cache keys in one instance |
| `volatile-ttl` | Evict keys with nearest expiry | Mixed workloads |
| `allkeys-random` | Random | Rarely useful |

> **Rule of thumb:** Pure cache → `allkeys-lru` (or `allkeys-lfu`). Mixed durable+cache → put TTLs on cache keys and use `volatile-lru`.

---

## 6. Persistence — RDB vs AOF

Redis is in-memory, but it can survive restarts. Two mechanisms, often used together.

|                          | **RDB (snapshot)**                            | **AOF (append-only file)**               |
| ------------------------ | --------------------------------------------- | ---------------------------------------- |
| **What**                 | Point-in-time binary dump of the dataset      | Log of every write command               |
| **Config**               | `save 900 1` (snapshot if ≥1 change in 900s)  | `appendonly yes`, `appendfsync everysec` |
| **Recovery granularity** | Lose everything since last snapshot (minutes) | Lose ≤1 second (with `everysec`)         |
| **File size**            | Compact                                       | Larger (grows; needs rewrite/compaction) |
| **Restart speed**        | Fast (load binary)                            | Slower (replay log)                      |
| **CPU cost**             | Periodic `fork()` + dump                      | Continuous appends                       |

**Recommended production setup:** enable **both**. RDB for fast restarts and backups, AOF
(`appendfsync everysec`) for durability. 

This is the default in modern Redis.

```bash
# Force a snapshot now (blocking)
SAVE
# Background snapshot (non-blocking, forks)
BGSAVE
# Rewrite/compact the AOF
BGREWRITEAOF
LASTSAVE                # unix time of last successful save
```

> **Durability truth:** Even AOF `everysec` can lose up to 1 second on crash. `appendfsync always` is durable but slow (fsync per write). This is *why Redis is not your system of record* for money.

---

## 7. Replication, Sentinel & Cluster (High Availability + Scale)

### 7.1 Replication (read scaling + redundancy)
One **primary** (read/write), N **replicas** (read-only copies, async replication).
```bash
# On a replica:
REPLICAOF <primary-host> <primary-port>
# Check role/health:
INFO replication
```
- Replicas serve reads → scale read throughput horizontally.
- Replication is **asynchronous** → replicas can lag; a failed primary can lose the un-replicated tail.
- Replication alone gives you redundancy but **not automatic failover**.

### 7.2 Sentinel (automatic failover)
Sentinel processes monitor primary + replicas; on primary failure they elect a new primary and reconfigure clients.
```
  ┌──────────┐   ┌──────────┐   ┌──────────┐
  │Sentinel 1│   │Sentinel 2│   │Sentinel 3│   (quorum-based, odd number)
  └────┬─────┘   └────┬─────┘   └────┬─────┘
       └──── monitor ─┴──── monitor ─┘
                      ▼
        Primary ◀── replicates ── Replica(s)
        (auto-promote a replica if primary dies)
```
Use Sentinel when you want HA but your data **fits on one node**.

### 7.3 Cluster (horizontal scale + HA)
When the dataset (or write throughput) exceeds one node, **Redis Cluster** shards the keyspace across nodes using **16384 hash slots**.
- `slot = CRC16(key) mod 16384`; each node owns a slot range.
- Each shard has a primary + replicas (built-in failover).
- **Multi-key operations must touch keys in the same slot.** Use **hash tags** `{...}` to co-locate related keys:
  ```
  user:{1042}:profile  and  user:{1042}:cart  → same slot (only "1042" is hashed)
  ```
- Clients are cluster-aware and route commands to the right node (redirect on `MOVED`/`ASK`).

| Topology | Data fits one node? | Need failover? | Choose |
|----------|--------------------|----------------|--------|
| Single instance | Yes | No (dev / cache-only) | Standalone |
| Primary + replicas + Sentinel | Yes | Yes | **Sentinel** |
| Sharded | No (too big / too many writes) | Yes | **Cluster** |

---

## 8. Atomicity Tools: Transactions, Lua, Pipelining

### Pipelining (throughput, NOT atomicity)
Send many commands without waiting for each reply → eliminates round-trip latency. Most client libraries do this with a `pipeline()` context.
```python
pipe = r.pipeline()
for i in range(1000):
    pipe.set(f"k:{i}", i)
pipe.execute()    # one network round-trip instead of 1000
```

### Transactions — `MULTI`/`EXEC`
Queue commands, execute them as one atomic batch. `WATCH` adds optimistic locking (abort if a watched key changed).
```bash
WATCH balance:1042
MULTI
DECRBY balance:1042 100
INCRBY balance:9 100
EXEC          # nil if a WATCHed key changed → retry
```
> Caveat: no rollback. If a command in the block errors at runtime, others still apply. It's "all queued, all run," not ACID.

### Lua scripting — true atomic logic (the power tool)
A Lua script runs **atomically** on the server (single-threaded → no interleaving). This is how you build correct rate limiters, locks, and check-then-act logic without races.
```lua
-- atomic "get-and-delete-if-matches" (safe lock release)
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
else
    return 0
end
```
```bash
EVAL "<script>" 1 lock:job:7 owner-A
SCRIPT LOAD "<script>"     # cache it, then call by SHA with EVALSHA
```
**Functions** (Redis 7+) are the modern, registered alternative to ad-hoc `EVAL`. You'll write a rate-limiter script in `LAB_05`.

---

## 9. Caching Patterns (Production-Grade)

The "add a cache" instinct hides real subtlety. The patterns:

### 9.1 Cache-Aside (Lazy Loading) — the default
App checks cache; on miss, loads from DB, writes to cache with TTL.
```
read(key):
    v = redis.get(key)
    if v is None:                 # MISS
        v = db.query(key)
        redis.set(key, v, ex=300) # populate, 5-min TTL
    return v
```
- ✅ Only caches what's actually requested. Resilient to cache outages.
- ⚠️ First request per key is slow (cold). Stale until TTL expires.
- **Invalidation:** on write, `DEL` the key (or update it).

### 9.2 Write-Through
Write to cache and DB together (synchronously). Cache always fresh; writes are slower.

### 9.3 Write-Behind (Write-Back)
Write to cache immediately, flush to DB asynchronously. Fast writes, risk of loss if Redis dies before flush. Used for high-write, loss-tolerant data (metrics).

### 9.4 The two failure modes you must design for

**Cache Stampede / Thundering Herd** — a hot key expires; 10,000 concurrent requests all miss and hammer the DB simultaneously.
- *Fixes:* (a) a short-lived **lock** so only one request recomputes while others wait/serve stale; (b) **probabilistic early expiration** (recompute slightly before TTL); (c) `SETNX`-guarded recompute.

**Cache Penetration** — requests for keys that don't exist in the DB either, so every request misses and hits the DB.
- *Fixes:* cache the "not found" result (with a short TTL), or front it with a **Bloom filter**.

> You'll implement cache-aside + stampede protection in `LAB_03`.

---

## 10. Distributed Coordination Patterns

### 10.1 Distributed lock (single instance)
```bash
SET lock:resource <unique-token> NX PX 30000   # acquire: set if-not-exists, 30s safety TTL
# ... do work ...
# release ONLY if we still own it (Lua, atomic):
EVAL "if redis.call('GET',KEYS[1])==ARGV[1] then return redis.call('DEL',KEYS[1]) else return 0 end" 1 lock:resource <unique-token>
```
- The unique token prevents releasing someone else's lock (after your TTL expired).
- The TTL prevents a dead holder from deadlocking forever.
- For multi-node correctness, the **Redlock** algorithm uses N independent masters — but it's debated; for most apps a single-instance lock with a sane TTL is enough.

### 10.2 Rate limiting
- **Fixed window:** `INCR key` + `EXPIRE`; simple but allows bursts at window edges.
- **Sliding window:** sorted set of request timestamps; `ZADD` now, `ZREMRANGEBYSCORE` to drop old, `ZCARD` to count. Accurate, slightly more expensive.
- **Token bucket:** Lua script tracking tokens + last-refill time → smooth limiting with burst allowance.

### 10.3 Leaderboard
Pure sorted set (§4.5). `ZADD`/`ZINCRBY` to update, `ZREVRANGE`/`ZREVRANK` to query. O(log n) everything.

---

## 11. Redis Stack & Modules (Beyond Core)

"Redis Stack" bundles Redis with official modules that turn it into a multi-model platform:

| Module | Adds | Why it matters |
|--------|------|----------------|
| **RediSearch** | Secondary indexes, full-text search, **vector similarity (KNN)** | Search your hashes/JSON; **vector store for RAG / agent memory** |
| **RedisJSON** | Native JSON type with path queries (`JSON.SET`, `JSON.GET $.a.b`) | Store/query documents without serialize/deserialize round-trips |
| **RedisTimeSeries** | Time-series type with downsampling/aggregation | Metrics, IoT |
| **RedisBloom** | Bloom & Cuckoo filters, Top-K, Count-Min Sketch | Probabilistic membership/frequency at scale |

> **For agent systems (your world):** RediSearch's vector index makes Redis a viable **low-latency vector DB** for semantic caching and short-term retrieval — used directly in the capstone project. `FT.CREATE ... VECTOR HNSW ...` then `FT.SEARCH` with a `KNN` query.

---

## 12. Production Checklist

### Security
- **Never expose Redis to the internet.** Bind to private interfaces; default has no auth. The internet is full of bots scanning port 6379.
- Set `requirepass` (or ACL users in Redis 6+: `ACL SETUSER`). Use TLS for in-transit encryption.
- **Disable/rename dangerous commands** in shared environments: `FLUSHALL`, `FLUSHDB`, `KEYS`, `CONFIG`, `DEBUG` (`rename-command`).
- Run as non-root; enable `protected-mode`.

### Observability
```bash
INFO                  # everything: memory, clients, stats, replication, persistence
INFO memory           # used_memory, fragmentation, maxmemory
INFO stats            # ops/sec, hits/misses, evictions, expired
MEMORY USAGE key      # bytes for one key
SLOWLOG GET 10        # slowest recent commands — find your O(n) sins
LATENCY DOCTOR        # latency analysis
CLIENT LIST           # who's connected
DBSIZE                # number of keys
```
Watch: **hit rate** (`keyspace_hits / (hits+misses)`), **evicted_keys**, **memory fragmentation ratio**, **connected_clients**, **blocked_clients**, replication lag.

### Operational landmines
- 🚫 **`KEYS *` in production** — O(n), blocks the whole server. Use `SCAN` (cursor-based, non-blocking).
- 🚫 **Big O(n) ops on large structures** (`LRANGE 0 -1` on a million-item list, `SMEMBERS` on a huge set). Page with `SCAN`/`SSCAN`/`HSCAN`/`ZSCAN`.
- 🚫 **No TTLs on cache keys** → unbounded memory growth → OOM or mass eviction.
- 🚫 **One giant hash/list/zset** (a "hot key") → can't be sharded, becomes a bottleneck and a slow-delete hazard.
- 🚫 Unbounded connections → use a **connection pool** in your client.
- ⚠️ Deleting a huge key blocks; use `UNLINK` (async delete) instead of `DEL`.

---

## 13. Redis vs Alternatives

| | **Redis** | **Memcached** | **Valkey** | **Kafka** | **Postgres** |
|-|-----------|---------------|-----------|-----------|--------------|
| Model | Rich data structures | String KV only | Redis fork (OSS) | Distributed log | Relational |
| Persistence | RDB + AOF | None | RDB + AOF | Durable log | Full ACID |
| Use as cache | ✅ Excellent | ✅ Pure cache | ✅ | ❌ | Via extensions |
| Pub/Sub & queues | ✅ (Streams) | ❌ | ✅ | ✅✅ (its job) | LISTEN/NOTIFY |
| Multi-thread | I/O threads, serial exec | Fully threaded | Like Redis | N/A | Per-connection |
| When | Default for most caching/coordination | Simplest possible cache | License-sensitive orgs (BSD) | High-throughput durable streaming | System of record |

> **Note on licensing:** Redis changed its license (2024) to SSPL/RSAL. **Valkey** is the Linux Foundation BSD-licensed fork, drop-in compatible. AWS ElastiCache, etc. now offer Valkey. For learning, the API is identical — everything in this note applies to both.

---

## 14. Quick Reference — Most-Used Commands

```bash
# Connection / admin
redis-cli                          # connect (default localhost:6379)
redis-cli -h host -p 6379 -a pass  # remote + auth
PING / ECHO / SELECT 0 / DBSIZE / FLUSHDB
INFO / CONFIG GET maxmemory / CONFIG SET maxmemory-policy allkeys-lru

# Keys
EXISTS k / DEL k / UNLINK k / TYPE k / RENAME k k2
EXPIRE k 60 / TTL k / PERSIST k
SCAN 0 MATCH "user:*" COUNT 100    # iterate safely (never KEYS *)

# Strings / counters
SET k v EX 60 NX / GET k / MSET / MGET / INCR / INCRBY / DECR / APPEND

# Hashes
HSET h f v / HGET / HGETALL / HMGET / HINCRBY / HDEL / HKEYS / HVALS

# Lists
LPUSH / RPUSH / LPOP / RPOP / BRPOP / LRANGE / LLEN / LTRIM / LMOVE

# Sets
SADD / SREM / SISMEMBER / SMEMBERS / SCARD / SINTER / SUNION / SDIFF

# Sorted sets
ZADD / ZINCRBY / ZRANGE / ZREVRANGE WITHSCORES / ZRANK / ZRANGEBYSCORE / ZCARD

# Streams
XADD / XLEN / XRANGE / XREAD / XGROUP CREATE / XREADGROUP / XACK / XPENDING

# Pub/Sub
SUBSCRIBE ch / PUBLISH ch msg / PSUBSCRIBE news.*

# Scripting / txn
MULTI / EXEC / WATCH / EVAL / EVALSHA / SCRIPT LOAD
```

---

## 15. Where to Go Next

1. **`LABS/LAB_01_SETUP_AND_CLI.md`** — get Redis running, learn the CLI muscle memory.
2. Work the labs in order (01 → 06). Each is hands-on and self-contained.
3. **`PROJECT_AGENT_BACKPLANE.md`** — the capstone: assemble caching, rate limiting, locks, pub/sub, queues, and vector search into a single Redis-powered backplane for an LLM agent runtime.

> **The one-sentence takeaway:** Redis is a fast, atomic, in-memory data-structure server — reach for it whenever your distributed system needs shared mutable state (cache, counters, queues, locks, rankings, events) with microsecond access and built-in expiry.
