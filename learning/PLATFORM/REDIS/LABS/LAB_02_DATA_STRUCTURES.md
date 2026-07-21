# LAB 02 — Data Structures Deep Dive

## Goal
Use every core Redis data structure for the access pattern it's built for. By the end you should *reach for the right structure reflexively*.

---

## Step 1: Hashes — model an object

```redis
HSET user:1042 name "Ada" plan "pro" logins 0
HGETALL user:1042
HGET user:1042 plan
HINCRBY user:1042 logins 1        # update ONE field, no blob rewrite
HMGET user:1042 name plan
HDEL user:1042 plan
HEXISTS user:1042 name
```
**Why a hash, not 3 string keys?** One key, atomic multi-field ops, less memory, groups the object.

---

## Step 2: Lists — a queue and a "latest N" feed

```redis
# FIFO queue: producers LPUSH, workers RPOP
LPUSH jobs "job1" "job2" "job3"
LRANGE jobs 0 -1                  # [job3, job2, job1]
RPOP jobs                         # job1 (oldest out first → FIFO)
LLEN jobs

# "Latest 5 activities" — push + trim keeps it bounded
LPUSH feed:1042 "logged in" "viewed cart" "checked out"
LTRIM feed:1042 0 4              # keep only newest 5
LRANGE feed:1042 0 -1

# Blocking pop (worker waits for work)
BRPOP jobs 5                     # blocks up to 5s; returns when item arrives
```

---

## Step 3: Sets — uniqueness and set algebra

```redis
SADD online:users 1 2 3 7
SADD premium:users 2 7 99
SISMEMBER online:users 3         # 1 (true), O(1)
SCARD online:users               # 4

# "Online AND premium users right now"
SINTER online:users premium:users        # {2, 7}
SUNION online:users premium:users
SDIFF online:users premium:users          # online but not premium

SRANDMEMBER online:users 2       # random sample (no removal)
SPOP online:users                # random + remove (raffle)
```

---

## Step 4: Sorted Sets — leaderboard (the headline feature)

```redis
ZADD leaderboard 1500 "ada" 1320 "linus" 1780 "grace" 900 "guido"

# Top 3
ZREVRANGE leaderboard 0 2 WITHSCORES

# Bump a score atomically
ZINCRBY leaderboard 50 "ada"     # 1550

# Where does Ada rank? (0-based, highest first)
ZREVRANK leaderboard "ada"

# Everyone scoring 1000–1600
ZRANGEBYSCORE leaderboard 1000 1600 WITHSCORES

# Keep only top 100 (trim the tail)
ZREMRANGEBYRANK leaderboard 0 -101

ZCARD leaderboard
ZSCORE leaderboard "ada"
```

### Bonus: sorted set as a time index
```redis
# score = timestamp → "events in a time window" (basis of sliding-window rate limit)
ZADD events 1709500001 "e1" 1709500005 "e2" 1709500060 "e3"
ZRANGEBYSCORE events 1709500000 1709500010   # events in that 10s window
```

---

## Step 5: Streams — append-only event log with acks

```redis
XADD orders * item "book" qty 2          # * = auto ID
XADD orders * item "pen"  qty 5
XLEN orders
XRANGE orders - +                         # all events

# Consumer group (reliable, ack-based processing)
XGROUP CREATE orders fulfil 0
XREADGROUP GROUP fulfil worker1 COUNT 1 STREAMS orders >
# ... process the message, then ack it by ID:
XACK orders fulfil <id>
XPENDING orders fulfil                    # what's delivered-but-not-acked (retry candidates)
```

---

## Step 6: Bitmaps — 1 bit per user (daily active users)

```redis
# Did user N log in today? bit offset = user id
SETBIT dau:2026-06-04 1042 1
SETBIT dau:2026-06-04 7 1
GETBIT dau:2026-06-04 1042        # 1
BITCOUNT dau:2026-06-04           # how many distinct users active today
# 1M users ≈ 125 KB. That's the whole point.
```

---

## Step 7: HyperLogLog — approximate unique counts, ~12 KB

```redis
PFADD visitors:home "ip1" "ip2" "ip3" "ip1"
PFCOUNT visitors:home             # ~3 (probabilistic, ~0.81% error)
PFADD visitors:about "ip2" "ip9"
PFMERGE visitors:all visitors:home visitors:about
PFCOUNT visitors:all
# Count millions of uniques in 12 KB instead of a giant set.
```

---

## Decision table — which structure?

| You need… | Use |
|-----------|-----|
| Cache a serialized object/value + TTL | **String** |
| Object with independently-updatable fields | **Hash** |
| FIFO/LIFO queue, "latest N" feed | **List** |
| Uniqueness, membership, set algebra | **Set** |
| Ranking, top-N, time-window index, priority | **Sorted Set** |
| Reliable event log with acks/replay/consumer groups | **Stream** |
| Per-entity boolean flags at scale | **Bitmap** |
| Approximate unique cardinality at scale | **HyperLogLog** |

---

## Checkpoint
- [ ] Modeled a user as a hash and updated one field with `HINCRBY`
- [ ] Built a FIFO queue with `LPUSH`/`RPOP` and a bounded feed with `LTRIM`
- [ ] Computed `SINTER` of two sets ("online AND premium")
- [ ] Built a leaderboard: `ZADD`, `ZREVRANGE`, `ZREVRANK`, `ZINCRBY`
- [ ] Queried a sorted set as a time-window index
- [ ] Produced + consumed + acked a Stream via a consumer group
- [ ] Understand bitmaps and HyperLogLog as memory-efficient counters

→ Next: `LAB_03_CACHING_PATTERNS.md`
