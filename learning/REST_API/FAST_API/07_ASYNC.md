# 07 — FastAPI: Async Programming

## Sync vs Async in FastAPI

```python
# SYNC — FastAPI runs in a threadpool (blocking OK, but less scalable)
@app.get("/sync")
def sync_route():
    time.sleep(1)      # Blocks the thread
    return {"ok": True}

# ASYNC — FastAPI runs in the event loop (never block here!)
@app.get("/async")
async def async_route():
    await asyncio.sleep(1)    # Non-blocking
    return {"ok": True}
```

**Rule:** If a function does I/O (DB, HTTP, file), make it `async`. If it's CPU-bound (image processing, ML), keep it sync or use a thread/process pool.

---

## When to Use What

| Operation | Use | Why |
|-----------|-----|-----|
| Async DB (SQLAlchemy async) | `async def` | Non-blocking |
| Sync DB (SQLAlchemy sync) | `def` | FastAPI uses threadpool |
| External HTTP (httpx async) | `async def` | Non-blocking |
| CPU-intensive task | `def` + `run_in_executor` | Don't block event loop |
| File I/O | `async def` + `aiofiles` | Non-blocking |
| Redis (redis-py async) | `async def` | Non-blocking |

---

## Async DB Patterns

```python
import asyncio
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

# Single query
async def get_user(db: AsyncSession, user_id: int) -> User | None:
    return await db.get(User, user_id)

# Execute statement
async def list_active_users(db: AsyncSession) -> list[User]:
    result = await db.execute(
        select(User).where(User.is_active == True).order_by(User.created_at)
    )
    return list(result.scalars().all())

# Parallel queries — run both at the same time!
async def get_dashboard_data(db: AsyncSession, user_id: int):
    users_task = db.execute(select(func.count(User.id)))
    posts_task = db.execute(select(func.count(Post.id)))

    users_count, posts_count = await asyncio.gather(
        users_task, posts_task
    )
    return {
        "users": users_count.scalar(),
        "posts": posts_count.scalar(),
    }
```

---

## Async HTTP Calls (httpx)

```python
import httpx

# Client reuse (recommended — connection pooling)
http_client: httpx.AsyncClient | None = None

@asynccontextmanager
async def lifespan(app: FastAPI):
    global http_client
    http_client = httpx.AsyncClient(timeout=30.0)
    yield
    await http_client.aclose()


async def fetch_external_data(url: str) -> dict:
    response = await http_client.get(url)
    response.raise_for_status()
    return response.json()


# Parallel external calls
async def get_enriched_user(user_id: int) -> dict:
    user = await get_user(db, user_id)

    github_data, avatar_data = await asyncio.gather(
        fetch_external_data(f"https://api.github.com/users/{user.username}"),
        fetch_external_data(f"https://avatar.api/{user.email}"),
        return_exceptions=True,    # Don't fail if one fails
    )
    return {
        "user": user,
        "github": github_data if not isinstance(github_data, Exception) else None,
        "avatar": avatar_data if not isinstance(avatar_data, Exception) else None,
    }
```

---

## CPU-Bound Tasks (Thread/Process Pool)

```python
import asyncio
from concurrent.futures import ProcessPoolExecutor, ThreadPoolExecutor
from fastapi import BackgroundTasks

# CPU bound: image processing, PDF generation, ML inference
def process_image_sync(image_data: bytes) -> bytes:
    # CPU-intensive, runs in separate process
    return do_heavy_processing(image_data)


@app.post("/images/process")
async def process_image(
    file: UploadFile,
    background_tasks: BackgroundTasks,
):
    image_data = await file.read()

    # Run CPU-bound task without blocking event loop
    loop = asyncio.get_event_loop()
    with ProcessPoolExecutor() as pool:
        processed = await loop.run_in_executor(
            pool, process_image_sync, image_data
        )

    return {"size": len(processed)}
```

---

## Async Context Managers

```python
# Async file operations
import aiofiles

async def save_file(path: str, content: bytes) -> None:
    async with aiofiles.open(path, "wb") as f:
        await f.write(content)

async def read_file(path: str) -> str:
    async with aiofiles.open(path, "r") as f:
        return await f.read()
```

---

## Async Generators (Streaming)

```python
from fastapi.responses import StreamingResponse
import asyncio

async def event_stream(user_id: int):
    """Server-Sent Events stream."""
    while True:
        events = await get_new_events(user_id)
        for event in events:
            yield f"data: {event.json()}\n\n"
        await asyncio.sleep(1)


@app.get("/events/stream")
async def stream_events(current_user: CurrentUser):
    return StreamingResponse(
        event_stream(current_user.id),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache",
            "X-Accel-Buffering": "no",
        },
    )
```

---

## Async Caching with Redis

```python
import json
from redis.asyncio import Redis
from functools import wraps

redis: Redis | None = None

def cache(ttl: int = 300):
    """Async caching decorator."""
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            cache_key = f"{func.__name__}:{args}:{kwargs}"
            cached = await redis.get(cache_key)
            if cached:
                return json.loads(cached)

            result = await func(*args, **kwargs)
            await redis.setex(cache_key, ttl, json.dumps(result, default=str))
            return result
        return wrapper
    return decorator


@cache(ttl=60)
async def get_user_stats(user_id: int) -> dict:
    # Expensive query — cached for 60 seconds
    return await compute_user_stats(user_id)
```

---

## Common Async Mistakes

```python
# ❌ WRONG: Blocking sync call in async route
@app.get("/bad")
async def bad_route():
    time.sleep(5)         # Blocks entire event loop!
    requests.get(url)     # Sync HTTP in async = blocks!
    return {}

# ✅ CORRECT
@app.get("/good")
async def good_route():
    await asyncio.sleep(5)           # Non-blocking
    async with httpx.AsyncClient() as c:
        await c.get(url)             # Non-blocking
    return {}

# ❌ WRONG: Creating new connection per request
@app.get("/bad-db")
async def bad_db():
    engine = create_async_engine(...)   # Expensive! Do once at startup
    ...

# ✅ CORRECT: Engine created once, session per request
@app.get("/good-db")
async def good_db(db: DBSession):
    ...
```

---

## Next Steps
→ `08_MIDDLEWARE.md` — Request/response middleware
