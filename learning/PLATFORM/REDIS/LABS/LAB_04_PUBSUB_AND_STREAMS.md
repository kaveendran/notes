# LAB 04 — Pub/Sub & Streams

## Goal
Build fire-and-forget broadcasting with Pub/Sub, then a *reliable*, ack-based, replayable message pipeline with Streams + consumer groups — and understand exactly when to use which.

---

## Part A — Pub/Sub (fire-and-forget broadcast)

Pub/Sub delivers a message to **every currently-connected subscriber**. If no one is listening, the message is **gone forever**. No persistence, no replay, no acks.

### CLI demo (two terminals)
```redis
# Terminal 1 — subscriber
SUBSCRIBE chat:room1

# Terminal 2 — publisher
PUBLISH chat:room1 "hello everyone"
PUBLISH chat:room1 "second message"
```
```redis
# Pattern subscription — wildcards
PSUBSCRIBE news.*
PUBLISH news.sports "goal!"     # matches news.*
```

### Python: subscriber
```python
import redis
r = redis.Redis(decode_responses=True)
p = r.pubsub()
p.subscribe("chat:room1")
for msg in p.listen():
    if msg["type"] == "message":
        print("received:", msg["data"])
```
```python
# Publisher (other process)
import redis
redis.Redis(decode_responses=True).publish("chat:room1", "hi from publisher")
```

**Use Pub/Sub for:** live notifications, chat fan-out, cache-invalidation broadcasts, real-time dashboards — anywhere losing a message to an offline client is acceptable.

---

## Part B — Streams (durable, ordered, ack-based)

Streams persist messages, assign ordered IDs, support replay, and deliver each message to exactly one consumer per group with explicit acknowledgement.

### Produce
```python
import redis
r = redis.Redis(decode_responses=True)
r.xadd("tasks", {"type": "resize", "file": "a.jpg"})
r.xadd("tasks", {"type": "resize", "file": "b.jpg"})
print(r.xlen("tasks"))
```

### Consumer group (reliable processing)
```python
# Create the group once (mkstream creates the stream if absent)
try:
    r.xgroup_create("tasks", "workers", id="0", mkstream=True)
except redis.ResponseError:
    pass   # BUSYGROUP — already exists

def worker(name: str):
    while True:
        # ">" = only messages never delivered to this group
        resp = r.xreadgroup("workers", name, {"tasks": ">"}, count=1, block=5000)
        if not resp:
            continue
        for _stream, messages in resp:
            for msg_id, fields in messages:
                print(f"{name} processing {msg_id}: {fields}")
                # ... do the work ...
                r.xack("tasks", "workers", msg_id)   # acknowledge → removed from pending
```
Run `worker("c1")` and `worker("c2")` in two processes → messages are **load-balanced**, each handled once.

### Reliability: pending entries & retries
```python
# What's been delivered but NOT acked (a worker crashed mid-process)?
print(r.xpending("tasks", "workers"))

# Reclaim stuck messages older than 30s to another consumer
r.xautoclaim("tasks", "workers", "c2", min_idle_time=30000, start_id="0")
```

### Cap stream memory (it's append-only)
```python
r.xadd("tasks", {"type": "x"}, maxlen=10000, approximate=True)   # keep ~last 10k
```

---

## Pub/Sub vs Streams — the decision

| | **Pub/Sub** | **Streams** |
|-|-------------|-------------|
| Persistence | None | Yes (until trimmed) |
| Delivery if subscriber offline | Lost | Delivered when it returns |
| Acknowledgement / retry | No | Yes (`XACK`, `XPENDING`, `XAUTOCLAIM`) |
| Replay history | No | Yes (`XRANGE`) |
| Multiple independent consumers | All get every message | Per-group: each msg to one consumer |
| Ordering guarantee | Best-effort | Strict by ID |
| Use for | Live broadcast, notifications | Job queues, event sourcing, "must process once" |

> **Rule:** If losing a message is fine → Pub/Sub. If every message must be processed (with retries) → Streams. Need both fan-out *and* durability at high throughput → reach for Kafka.

---

## Checkpoint
- [ ] Broadcast with `PUBLISH`/`SUBSCRIBE` and a `PSUBSCRIBE` pattern
- [ ] Saw that Pub/Sub drops messages with no live subscriber
- [ ] Produced to a Stream and read it back with `XRANGE`
- [ ] Consumed via a consumer group with two workers (load-balanced, once each)
- [ ] Acknowledged with `XACK` and inspected `XPENDING`
- [ ] Reclaimed stuck messages with `XAUTOCLAIM`
- [ ] Can articulate when to choose Pub/Sub vs Streams

→ Next: `LAB_05_RATE_LIMIT_AND_LOCKS.md`
