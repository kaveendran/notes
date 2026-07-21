# 🚀 PROJECT — Redis as the Agent Runtime Backplane

## The Premise

You're running an **LLM agent service**: users send prompts, the agent reasons, calls tools, and streams back results. Every hard problem in this system is a *shared-state* problem — and Redis is the answer to all of them at once. This capstone wires **every concept from the labs** into one coherent FastAPI service.

> **Why this project?** It's the real reason to learn Redis if you build agent systems: the same instance simultaneously serves as your cache, your rate limiter, your lock manager, your event bus, your job queue, and your vector store. One dependency, six jobs.

---

## What Redis Does in This System

```
                          ┌─────────────────────────────────────────┐
   user ──HTTP──▶ FastAPI │  AGENT RUNTIME                            │
                  gateway │                                           │
                          │  1. Rate limit  ──────▶ token bucket (Lua)│
                          │  2. Session/memory ───▶ HASH + TTL        │
                          │  3. Semantic cache ───▶ RediSearch vector │
                          │  4. Tool exec lock ───▶ SET NX PX + Lua   │
                          │  5. Stream tokens ────▶ Pub/Sub           │
                          │  6. Background jobs ──▶ Streams + groups   │
                          │  7. Usage metrics ────▶ INCR / HLL        │
                          └──────────────────┬────────────────────────┘
                                             ▼
                                      ┌─────────────┐
                                      │    REDIS     │  ← the backplane
                                      │  (Stack)     │
                                      └─────────────┘
```

| #   | Concern                                                                | Redis primitive           | From lab    |
| --- | ---------------------------------------------------------------------- | ------------------------- | ----------- |
| 1   | Per-user LLM rate limiting (LLM calls are expensive)                   | Token bucket (Lua)        | LAB 05      |
| 2   | Conversation memory / session window                                   | Hash + List + TTL         | LAB 02      |
| 3   | **Semantic cache** — skip the LLM if a similar prompt was answered     | Vector KNN (RediSearch)   | §11 of note |
| 4   | Single-flight tool execution (don't run the same expensive tool twice) | Distributed lock          | LAB 05      |
| 5   | Stream agent tokens to the browser in real time                        | Pub/Sub                   | LAB 04      |
| 6   | Async tool / long-running jobs with retries                            | Streams + consumer groups | LAB 04      |
| 7   | Usage analytics (tokens, unique users, cost)                           | INCR + HyperLogLog        | LAB 02      |
|     |                                                                        |                           |             |

---

## Setup

```bash
pip install fastapi uvicorn redis numpy "anthropic>=0.40"  # or your LLM SDK
docker run -d --name redis-stack -p 6379:6379 -p 8001:8001 redis/redis-stack:latest
```
```python
# backplane.py
import redis, json, time, uuid, hashlib
r = redis.Redis(host="localhost", port=6379, decode_responses=True)
rb = redis.Redis(host="localhost", port=6379, decode_responses=False)  # binary for vectors
```

---

## Component 1 — Rate Limiting (protect your LLM budget)

LLM calls cost money and have provider rate limits. Gate every request with a per-user token bucket (the Lua script from LAB 05).
```python
TOKEN_BUCKET = """
local data = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(data[1]) or tonumber(ARGV[2])
local last   = tonumber(data[2]) or tonumber(ARGV[3])
tokens = math.min(tonumber(ARGV[2]), tokens + (ARGV[3]-last)*ARGV[1])
local ok = tokens >= 1
if ok then tokens = tokens - 1 end
redis.call('HMSET', KEYS[1], 'tokens', tokens, 'ts', ARGV[3])
redis.call('EXPIRE', KEYS[1], 3600)
return ok and 1 or 0
"""
_bucket = r.register_script(TOKEN_BUCKET)

def allow_request(user: str, rate=0.5, capacity=20) -> bool:
    # 0.5 tokens/sec ≈ 30 LLM calls/min, burst up to 20
    return bool(_bucket(keys=[f"agent:rl:{user}"], args=[rate, capacity, time.time()]))
```

---

## Component 2 — Conversation Memory

Keep the rolling message window in a list (bounded) and metadata in a hash, all with TTL so idle sessions self-clean.
```python
def append_message(session: str, role: str, content: str, max_turns=20):
    key = f"agent:mem:{session}"
    r.rpush(key, json.dumps({"role": role, "content": content}))
    r.ltrim(key, -max_turns, -1)        # keep only the last N turns (context window budget)
    r.expire(key, 3600)                  # idle sessions expire in 1h

def get_history(session: str) -> list:
    return [json.loads(m) for m in r.lrange(f"agent:mem:{session}", 0, -1)]
```

---

## Component 3 — Semantic Cache (the high-value piece)

Don't call the LLM if a *semantically similar* prompt was already answered. Embed the prompt, do a vector KNN search; on a close enough hit, return the cached answer. This is RAG-style retrieval used as a cache.

### Create the vector index once
```python
from redis.commands.search.field import VectorField, TextField
from redis.commands.search.indexDefinition import IndexDefinition, IndexType

DIM = 1536  # your embedding dimension
def ensure_index():
    try:
        rb.ft("idx:semcache").info()
    except Exception:
        rb.ft("idx:semcache").create_index(
            [
                TextField("prompt"),
                TextField("answer"),
                VectorField("embedding", "HNSW",
                            {"TYPE": "FLOAT32", "DIM": DIM, "DISTANCE_METRIC": "COSINE"}),
            ],
            definition=IndexDefinition(prefix=["semcache:"], index_type=IndexType.HASH),
        )
```

### Lookup + store
```python
import numpy as np
from redis.commands.search.query import Query

def embed(text: str) -> bytes:
    vec = your_embedding_model(text)                 # returns list[float] length DIM
    return np.array(vec, dtype=np.float32).tobytes()

def semantic_lookup(prompt: str, threshold=0.10):
    q = (Query("*=>[KNN 1 @embedding $vec AS dist]")
         .sort_by("dist").return_fields("answer", "dist").dialect(2))
    res = rb.ft("idx:semcache").search(q, query_params={"vec": embed(prompt)})
    if res.docs and float(res.docs[0].dist) < threshold:   # cosine distance: smaller = more similar
        return res.docs[0].answer.decode()
    return None

def semantic_store(prompt: str, answer: str):
    key = f"semcache:{hashlib.sha256(prompt.encode()).hexdigest()}"
    rb.hset(key, mapping={"prompt": prompt, "answer": answer, "embedding": embed(prompt)})
    rb.expire(key, 86400)                              # cache answers for a day
```

---

## Component 4 — Single-Flight Tool Execution

Two concurrent requests trigger the same expensive tool (a web fetch, a heavy compute). Run it once; the second waits and reuses the result. Lock (LAB 05) + result cache.
```python
RELEASE = "if redis.call('GET',KEYS[1])==ARGV[1] then return redis.call('DEL',KEYS[1]) else return 0 end"
_release = r.register_script(RELEASE)

def run_tool_once(tool: str, arg_hash: str, fn):
    result_key, lock_key = f"agent:tool:{tool}:{arg_hash}", f"agent:lock:{tool}:{arg_hash}"
    cached = r.get(result_key)
    if cached: return json.loads(cached)

    token = str(uuid.uuid4())
    if r.set(lock_key, token, nx=True, px=30000):       # we run it
        try:
            result = fn()
            r.set(result_key, json.dumps(result), ex=300)
            return result
        finally:
            _release(keys=[lock_key], args=[token])
    else:                                                # someone else is running it
        for _ in range(150):
            time.sleep(0.1)
            cached = r.get(result_key)
            if cached: return json.loads(cached)
        return fn()                                      # fallback
```

---

## Component 5 — Stream Tokens to the Browser (Pub/Sub)

The agent publishes tokens as it generates; the HTTP layer subscribes and forwards them over SSE/WebSocket.
```python
def publish_token(session: str, token: str):
    r.publish(f"agent:stream:{session}", token)

# FastAPI SSE endpoint
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
app = FastAPI()

@app.get("/stream/{session}")
def stream(session: str):
    def gen():
        p = r.pubsub(); p.subscribe(f"agent:stream:{session}")
        for msg in p.listen():
            if msg["type"] == "message":
                yield f"data: {msg['data']}\n\n"
    return StreamingResponse(gen(), media_type="text/event-stream")
```

---

## Component 6 — Background Job Queue (Streams)

Long-running tools (document ingestion, code execution) go to a durable, ack-based queue so a crashed worker doesn't lose the job.
```python
def enqueue_job(kind: str, payload: dict):
    r.xadd("agent:jobs", {"kind": kind, "payload": json.dumps(payload)},
           maxlen=10000, approximate=True)

def worker(name: str):
    try: r.xgroup_create("agent:jobs", "workers", id="0", mkstream=True)
    except redis.ResponseError: pass
    while True:
        resp = r.xreadgroup("workers", name, {"agent:jobs": ">"}, count=1, block=5000)
        for _s, msgs in resp or []:
            for msg_id, fields in msgs:
                try:
                    handle(fields["kind"], json.loads(fields["payload"]))
                    r.xack("agent:jobs", "workers", msg_id)      # ack only on success
                except Exception:
                    pass   # leave unacked → XAUTOCLAIM retries it later
```

---

## Component 7 — Usage Metrics

```python
def record_usage(user: str, tokens: int):
    day = time.strftime("%Y-%m-%d")
    r.incrby(f"agent:usage:tokens:{day}", tokens)   # total tokens today
    r.pfadd(f"agent:usage:users:{day}", user)       # unique users (HyperLogLog)

def usage_report():
    day = time.strftime("%Y-%m-%d")
    return {
        "tokens_today": int(r.get(f"agent:usage:tokens:{day}") or 0),
        "unique_users_today": r.pfcount(f"agent:usage:users:{day}"),
        "cache_hit_rate": _hit_rate(),
    }

def _hit_rate():
    s = r.info("stats"); h, m = s["keyspace_hits"], s["keyspace_misses"]
    return round(h / (h + m), 4) if (h + m) else 0.0
```

---

## Tying It Together — the request flow

```python
@app.post("/chat/{user}/{session}")
def chat(user: str, session: str, prompt: str):
    if not allow_request(user):                     # 1. rate limit
        return {"error": "rate_limited"}, 429

    if (hit := semantic_lookup(prompt)):            # 3. semantic cache
        record_usage(user, 0)
        return {"answer": hit, "cached": True}

    history = get_history(session)                   # 2. memory
    append_message(session, "user", prompt)

    answer, ntok = call_llm(history + [{"role": "user", "content": prompt}],
                            on_token=lambda t: publish_token(session, t))  # 5. stream

    append_message(session, "assistant", answer)     # 2. memory
    semantic_store(prompt, answer)                    # 3. populate cache
    record_usage(user, ntok)                          # 7. metrics
    return {"answer": answer, "cached": False}
```

---

## Acceptance Criteria

- [ ] **Rate limiting:** 21st rapid request from one user returns 429; recovers as tokens refill.
- [ ] **Memory:** conversation persists across requests, trims to last N turns, expires after idle TTL.
- [ ] **Semantic cache:** asking a *reworded* version of a prior question returns `cached: true` and skips the LLM.
- [ ] **Single-flight:** 10 concurrent identical tool calls invoke the underlying function exactly **once**.
- [ ] **Streaming:** tokens appear at the SSE endpoint in real time as they're published.
- [ ] **Job queue:** killing a worker mid-job leaves the message in `XPENDING`; `XAUTOCLAIM` lets another worker finish it.
- [ ] **Metrics:** `/usage` reports token totals, unique users (HLL), and live cache hit rate.

## Stretch Goals

- Swap standalone Redis for **Sentinel** (LAB 06) and confirm the agent survives a primary failover.
- Add **negative caching** for tool calls that error, with a short TTL (§9.4 of the note).
- Add a **circuit breaker**: if the LLM provider errors N times in a window (sliding-window counter), short-circuit to a fallback for 30s.
- Move the semantic-cache embedding + lookup into a single **Lua/Function** to cut round-trips.
- Add **RedisJSON** to store structured tool outputs and query them by path.

---

## What You Proved

You ran an entire agent runtime's shared-state layer on a single Redis instance — caching, coordination, messaging, queuing, and vector retrieval — each using the exact primitive built for the job. That is the thesis of the whole module: **Redis is the backplane for distributed shared state.**

→ Back to the note: `REDIS.md`
