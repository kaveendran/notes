# 05 — GraphQL Performance & Caching

## DataLoader Deep Dive

DataLoader solves the N+1 problem by batching database calls within a single request tick. This is the single most impactful performance optimization in GraphQL.

### How DataLoader Works Internally

```
Request tick:
  Resolver A calls: loader.load("user_1")  → Promise pending
  Resolver B calls: loader.load("user_1")  → Promise pending (deduped)
  Resolver C calls: loader.load("user_2")  → Promise pending
  Resolver D calls: loader.load("user_3")  → Promise pending

End of tick → DataLoader fires batch function with ["user_1", "user_2", "user_3"]
  → SELECT * FROM users WHERE id IN ('user_1', 'user_2', 'user_3')
  → Returns [User1, User2, User3]

DataLoader maps results back:
  loader.load("user_1") → User1 (resolved for both A and B)
  loader.load("user_2") → User2
  loader.load("user_3") → User3
```

One DB query instead of N. Automatic deduplication within a request.

### Critical: DataLoaders Are Per-Request

```python
# WRONG — shared DataLoader across requests
# Caches grow unbounded, stale data served to other users
author_loader = DataLoader(load_fn=batch_load_authors)  # module-level — WRONG

# CORRECT — fresh DataLoader per request
async def get_context(request: Request) -> dict:
    return {
        "author_loader": DataLoader(load_fn=batch_load_authors),  # new each request
        "comment_loader": DataLoader(load_fn=batch_load_comments),
        "user": await get_current_user(request),
    }
```

### Many-to-One vs One-to-Many DataLoaders

```python
# Many posts → One author (simple case)
async def batch_load_authors(author_ids: list[str]) -> list[Author | None]:
    """Key: author_id → Value: single Author"""
    rows = await db.fetch_all(
        "SELECT * FROM users WHERE id = ANY(:ids)",
        {"ids": author_ids}
    )
    # IMPORTANT: Result list must map 1:1 with input IDs (same order)
    by_id = {row["id"]: author_from_row(row) for row in rows}
    return [by_id.get(id) for id in author_ids]  # None if not found


# One author → Many posts (one-to-many is trickier)
async def batch_load_posts_by_author(author_ids: list[str]) -> list[list[Post]]:
    """Key: author_id → Value: list of Posts"""
    rows = await db.fetch_all(
        "SELECT * FROM posts WHERE author_id = ANY(:ids)",
        {"ids": author_ids}
    )
    # Group by author_id
    by_author: dict[str, list[Post]] = {id: [] for id in author_ids}
    for row in rows:
        by_author[row["author_id"]].append(post_from_row(row))
    return [by_author[id] for id in author_ids]  # Return in same order as input
```

### DataLoader with Custom Cache

```python
from strawberry.dataloader import DataLoader
from functools import lru_cache

# Override cache for special cases
class TTLCache:
    """Cache with TTL — for data that changes but can be briefly stale."""
    def __init__(self, ttl_seconds: int = 60):
        self._cache: dict = {}
        self._timestamps: dict = {}
        self.ttl = ttl_seconds

    def get(self, key):
        if key in self._cache:
            if time.time() - self._timestamps[key] < self.ttl:
                return self._cache[key]
            del self._cache[key]
        return None

    def set(self, key, value):
        self._cache[key] = value
        self._timestamps[key] = time.time()

    def delete(self, key):
        self._cache.pop(key, None)

# Use with DataLoader
product_loader = DataLoader(
    load_fn=batch_load_products,
    cache_map=TTLCache(ttl_seconds=30),
)
```

---

## Response Caching

### The GraphQL Caching Problem

REST caching is simple: `GET /users/123` always returns the same user, so HTTP caching with `Cache-Control` and `ETag` works naturally.

GraphQL is harder:
- All queries hit `POST /graphql` — POST is not cached by HTTP by default
- Each query is different, even if it overlaps with others
- Public and private data can be mixed in one query

### Approach 1: Persisted Queries (APQ)

Convert POST to GET for cacheable queries by pre-registering queries on the server.

```
Without APQ:
  POST /graphql  { "query": "query GetUser { user(id: 1) { name } }" }
  → Not cacheable at CDN level

With APQ:
  1. Client sends query hash: GET /graphql?extensions={"persistedQuery":{"version":1,"sha256Hash":"abc123"}}
  2. If hash is known: server executes → CDN caches the GET response
  3. If hash unknown: server responds 404 → client re-sends with full query → server stores
```

```python
# Strawberry APQ
from strawberry.extensions import PersistedQueriesExtension

schema = strawberry.Schema(
    query=Query,
    extensions=[PersistedQueriesExtension],  # Built into Strawberry
)
```

### Approach 2: Cache-Control Directive

Apollo's `@cacheControl` directive annotates schema fields with cache hints. The server calculates the minimum TTL across all fields in the response.

```graphql
type Query {
  # This response can be cached for 1 hour
  productCatalog: [Product!]! @cacheControl(maxAge: 3600)

  # This must not be cached (user-specific)
  myCart: Cart! @cacheControl(maxAge: 0, scope: PRIVATE)

  # Mix — system calculates minimum TTL
  homepage: Homepage!
}

type Homepage {
  featuredProducts: [Product!]! @cacheControl(maxAge: 3600)
  userGreeting: String! @cacheControl(maxAge: 0, scope: PRIVATE)
  # → entire homepage response gets maxAge: 0 because of userGreeting
}
```

### Approach 3: Application-Level Cache (Redis)

Cache expensive resolver results in Redis:

```python
import json
import redis
from functools import wraps

r = redis.Redis(host="localhost", port=6379, decode_responses=True)

def cache(ttl: int = 300, key_prefix: str = ""):
    """Decorator to cache resolver results in Redis."""
    def decorator(fn):
        @wraps(fn)
        async def wrapper(*args, **kwargs):
            cache_key = f"{key_prefix}:{fn.__name__}:{hash(str(args) + str(kwargs))}"
            cached = r.get(cache_key)
            if cached:
                return json.loads(cached)

            result = await fn(*args, **kwargs)
            r.setex(cache_key, ttl, json.dumps(result, default=str))
            return result
        return wrapper
    return decorator


@strawberry.type
class Query:

    @strawberry.field
    @cache(ttl=3600, key_prefix="products")
    async def product_catalog(self) -> list[Product]:
        """Results cached for 1 hour — safe because catalog changes rarely."""
        return await fetch_all_products_from_db()

    @strawberry.field
    async def my_cart(self, info: Info) -> Cart:
        """No cache — user-specific, always fresh."""
        user = info.context["user"]
        return await fetch_cart(user.id)
```

### Cache Invalidation on Mutation

```python
@strawberry.mutation
async def update_product(self, id: strawberry.ID, input: UpdateProductInput) -> Product:
    product = await update_product_in_db(str(id), input)

    # Invalidate affected cache entries
    r.delete(f"product:{id}")
    r.delete("products:catalog:*")  # wildcard delete via SCAN + DEL

    return product
```

---

## Query Batching

HTTP-level query batching: send multiple operations in one request.

```python
# Client sends array of operations
[
  { "query": "query A { user(id: 1) { name } }" },
  { "query": "query B { post(id: 5) { title } }" },
  { "query": "query C { posts(first: 10) { title } }" }
]

# Server executes all and returns array of results
[
  { "data": { "user": { "name": "Alice" } } },
  { "data": { "post": { "title": "Hello" } } },
  { "data": { "posts": [...] } }
]
```

```python
# FastAPI — handle batched requests
from fastapi import Request
from fastapi.responses import JSONResponse

@app.post("/graphql/batch")
async def graphql_batch(request: Request):
    body = await request.json()
    operations = body if isinstance(body, list) else [body]

    results = []
    for op in operations:
        result = await schema.execute(
            op["query"],
            variable_values=op.get("variables"),
            context_value=await get_context(request),
        )
        results.append(result.data)

    return JSONResponse(results)
```

---

## N+1 Detection and Prevention

### Detecting N+1 in Development

```python
# Log all SQL queries — see N+1 patterns during development
import logging
logging.basicConfig()
logging.getLogger("sqlalchemy.engine").setLevel(logging.INFO)

# Or use a query counter
class QueryCounter:
    def __init__(self):
        self.count = 0
        self.queries = []

    def record(self, query):
        self.count += 1
        self.queries.append(query)

# Strawberry extension to detect N+1
from strawberry.extensions import SchemaExtension

class QueryCounterExtension(SchemaExtension):
    def on_executing_start(self):
        self.execution_context.context["query_counter"] = QueryCounter()

    def on_executing_end(self):
        counter = self.execution_context.context["query_counter"]
        if counter.count > 10:
            import warnings
            warnings.warn(f"Possible N+1: {counter.count} DB queries for this request")
```

### Preventing N+1 with Eager Loading

When you know a field will always be requested, fetch it eagerly:

```python
# Instead of lazy-loading author in resolver:
async def get_posts(limit: int, db) -> list[Post]:
    # Eager load authors with a JOIN — no DataLoader needed
    rows = await db.fetch_all("""
        SELECT p.*, u.id as author_id, u.name as author_name, u.email as author_email
        FROM posts p
        JOIN users u ON p.author_id = u.id
        LIMIT :limit
    """, {"limit": limit})
    return [post_with_author_from_row(row) for row in rows]
```

### DataLoader vs JOIN — When to Use Each

| Scenario | Use |
|----------|-----|
| Field requested on most queries, relationship is 1:1 | JOIN in the parent query |
| Field requested on some queries, selective fetching needed | DataLoader |
| Same entity needed across many unrelated resolvers | DataLoader (deduplication) |
| List of children (1:many) | DataLoader with grouped results |
| Complex filtering on children | DataLoader with filter arguments |

---

## Subscription Performance

### Pub/Sub at Scale

In-memory pub/sub (used in `02_PROJECT`) only works on a single server instance. For production with multiple instances:

```python
# Use Redis pub/sub for multi-instance subscriptions
import aioredis
import json

class RedisPubSub:
    def __init__(self, redis_url: str):
        self.redis_url = redis_url
        self._redis = None

    async def connect(self):
        self._redis = await aioredis.create_redis_pool(self.redis_url)

    async def publish(self, topic: str, message: dict):
        await self._redis.publish(topic, json.dumps(message))

    async def subscribe(self, topic: str):
        """Returns an async generator of messages."""
        channel, = await self._redis.subscribe(topic)
        async for raw_message in channel.iter():
            yield json.loads(raw_message)

# In subscriptions.py
@strawberry.subscription
async def order_updated(self, order_id: strawberry.ID, info: Info) -> AsyncGenerator[Order, None]:
    pubsub: RedisPubSub = info.context["pubsub"]
    async for payload in pubsub.subscribe(f"order:{order_id}"):
        yield order_from_payload(payload)
```

### Throttling Subscriptions

Prevent a subscription from overwhelming slow clients:

```python
import asyncio

@strawberry.subscription
async def price_updates(self, symbol: str, info: Info) -> AsyncGenerator[Price, None]:
    """Throttled to 1 update per second regardless of underlying data rate."""
    async for price in get_price_stream(symbol):
        yield price
        await asyncio.sleep(1.0)  # Throttle to 1/sec
```

---

## Performance Monitoring

### Tracing Extension

```python
import time
from strawberry.extensions import SchemaExtension
from strawberry.extensions.tracing import ApolloTracingExtension

# Apollo Studio tracing format (built-in)
schema = strawberry.Schema(
    query=Query,
    extensions=[ApolloTracingExtension],
)

# Response includes timing data:
# {
#   "data": {...},
#   "extensions": {
#     "tracing": {
#       "version": 1,
#       "startTime": "2024-01-15T10:30:00Z",
#       "endTime": "2024-01-15T10:30:00.045Z",
#       "duration": 45000000,
#       "execution": {
#         "resolvers": [
#           { "path": ["user"], "duration": 5000000 },
#           { "path": ["user", "posts"], "duration": 30000000 }
#         ]
#       }
#     }
#   }
# }
```

### Custom Resolver Timing

```python
import time
from contextlib import contextmanager

@contextmanager
def timer(name: str, context: dict):
    start = time.perf_counter()
    yield
    elapsed_ms = (time.perf_counter() - start) * 1000
    context.setdefault("timings", {})[name] = elapsed_ms
    if elapsed_ms > 100:  # Log slow resolvers
        import logging
        logging.warning(f"Slow resolver: {name} took {elapsed_ms:.1f}ms")
```

---

## Performance Checklist

```
DataLoader
  ☐ Every foreign key relationship uses a DataLoader
  ☐ DataLoaders created per-request (not shared)
  ☐ One-to-many relationships batch correctly (grouped results)

Caching
  ☐ Persisted queries enabled for public queries
  ☐ Expensive read-heavy resolvers cached in Redis
  ☐ Cache invalidation wired to mutations

Queries
  ☐ Max depth set (prevents deeply nested resolver chains)
  ☐ Max complexity set (prevents expensive query combinations)
  ☐ Pagination on all list queries (no unbounded fetches)

Monitoring
  ☐ Slow resolver logging in place (> 100ms threshold)
  ☐ Query count per request logged
  ☐ Apollo Tracing or equivalent enabled in staging
```

---

## Resources

| Resource | What it covers |
|----------|---------------|
| [DataLoader GitHub](https://github.com/graphql/dataloader) | Original JS DataLoader — concepts apply to all implementations |
| [Strawberry DataLoader Docs](https://strawberry.rocks/docs/guides/dataloaders) | Python-specific implementation |
| [GraphQL Caching — Apollo Docs](https://www.apollographql.com/docs/apollo-server/performance/caching/) | APQ, cache hints, CDN caching |
| [Production Ready GraphQL](https://book.productionreadygraphql.com/) | Full book on production patterns (paid) |
| [DataLoader: Batching and Caching](https://medium.com/@__xuorig__/the-graphql-dataloader-pattern-visualized-3064a00f319f) | Visual explanation of batching |

---

## Next Steps
→ `06_FEDERATION.md` — Apollo Federation: splitting your GraphQL schema across microservices
