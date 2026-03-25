# 14 — FastAPI: Advanced Patterns

## Caching with Redis

```python
# app/cache.py
import json
import hashlib
from functools import wraps
from redis.asyncio import Redis
from typing import Any, Callable

redis: Redis | None = None

def cache_key(*args, **kwargs) -> str:
    raw = json.dumps({"args": args, "kwargs": kwargs}, sort_keys=True, default=str)
    return hashlib.md5(raw.encode()).hexdigest()


def cached(ttl: int = 300, prefix: str = ""):
    """Async cache decorator for any coroutine."""
    def decorator(func: Callable):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            key = f"{prefix}:{func.__name__}:{cache_key(*args, **kwargs)}"
            cached_val = await redis.get(key)
            if cached_val:
                return json.loads(cached_val)

            result = await func(*args, **kwargs)
            await redis.setex(key, ttl, json.dumps(result, default=str))
            return result
        return wrapper
    return decorator


async def invalidate_pattern(pattern: str):
    """Delete all cache keys matching pattern."""
    keys = await redis.keys(pattern)
    if keys:
        await redis.delete(*keys)


# Usage
@cached(ttl=60, prefix="users")
async def get_user_profile(user_id: int) -> dict:
    return await expensive_db_query(user_id)

# Invalidate on update
async def update_user(user_id: int, data: dict):
    await user_repo.update(user_id, data)
    await invalidate_pattern(f"users:*{user_id}*")
```

---

## Event System (Domain Events)

```python
# app/events.py
from dataclasses import dataclass, field
from typing import Callable, Any
from datetime import datetime
import asyncio


@dataclass
class Event:
    event_type: str
    payload: dict
    timestamp: datetime = field(default_factory=datetime.utcnow)


class EventBus:
    def __init__(self):
        self._handlers: dict[str, list[Callable]] = {}

    def subscribe(self, event_type: str):
        def decorator(handler: Callable):
            if event_type not in self._handlers:
                self._handlers[event_type] = []
            self._handlers[event_type].append(handler)
            return handler
        return decorator

    async def publish(self, event: Event):
        handlers = self._handlers.get(event.event_type, [])
        await asyncio.gather(*[handler(event) for handler in handlers])


bus = EventBus()


# Subscribe handlers
@bus.subscribe("user.created")
async def on_user_created(event: Event):
    send_welcome_email.delay(event.payload["user_id"], event.payload["email"])

@bus.subscribe("user.created")
async def on_user_created_analytics(event: Event):
    await analytics.track("signup", event.payload)

@bus.subscribe("order.completed")
async def on_order_completed(event: Event):
    send_receipt_email.delay(event.payload["order_id"])


# Publish from service
async def create_user(data: UserCreate, db: DBSession) -> User:
    user = await user_repo.create(db, data)
    await bus.publish(Event("user.created", {"user_id": user.id, "email": user.email}))
    return user
```

---

## Repository + Unit of Work Pattern

```python
# app/uow.py
from sqlalchemy.ext.asyncio import AsyncSession

class UnitOfWork:
    def __init__(self, session: AsyncSession):
        self.session = session
        self.users = UserRepository(session)
        self.posts = PostRepository(session)
        self.orders = OrderRepository(session)

    async def __aenter__(self):
        return self

    async def __aexit__(self, exc_type, exc_val, exc_tb):
        if exc_type:
            await self.session.rollback()
        else:
            await self.session.commit()

    async def commit(self):
        await self.session.commit()

    async def rollback(self):
        await self.session.rollback()


# Dependency
async def get_uow(db: DBSession) -> UnitOfWork:
    return UnitOfWork(db)


# Usage in routes
@router.post("/orders")
async def create_order(
    data: OrderCreate,
    uow: UnitOfWork = Depends(get_uow),
    current_user: CurrentUser = Depends(),
):
    async with uow:
        user = await uow.users.get_by_id(current_user.id)
        order = await uow.orders.create({"user_id": user.id, ...})
        await uow.users.update(user.id, {"order_count": user.order_count + 1})
        # Single transaction — either all succeed or all rollback
    return order
```

---

## API Versioning

```python
# Approach: URL prefix versioning
from fastapi import FastAPI
from app.routers.v1 import users as users_v1
from app.routers.v2 import users as users_v2

app = FastAPI()

app.include_router(users_v1.router, prefix="/api/v1/users", tags=["v1/users"])
app.include_router(users_v2.router, prefix="/api/v2/users", tags=["v2/users"])

# v2 can add new fields, change behavior, but v1 still works
```

---

## Response Caching (HTTP Cache-Control)

```python
from fastapi import Response

@app.get("/products/{id}")
async def get_product(id: int, response: Response):
    product = await product_repo.get(id)

    response.headers["Cache-Control"] = "public, max-age=300"   # 5 min browser cache
    response.headers["ETag"] = f'"{product.updated_at.timestamp()}"'
    response.headers["Last-Modified"] = product.updated_at.strftime("%a, %d %b %Y %H:%M:%S GMT")

    return product


# Conditional GET (304 Not Modified)
from fastapi import Request

@app.get("/products/{id}")
async def get_product_conditional(id: int, request: Request, response: Response):
    product = await product_repo.get(id)
    etag = f'"{product.updated_at.timestamp()}"'

    if request.headers.get("If-None-Match") == etag:
        return Response(status_code=304)

    response.headers["ETag"] = etag
    return product
```

---

## Soft Delete Pattern

```python
# model
class Post(Base):
    __tablename__ = "posts"
    id: Mapped[int] = mapped_column(primary_key=True)
    deleted_at: Mapped[datetime | None] = mapped_column(nullable=True)

    @property
    def is_deleted(self) -> bool:
        return self.deleted_at is not None


# Repository — filter deleted
async def get_all(self, include_deleted: bool = False) -> list[Post]:
    query = select(Post)
    if not include_deleted:
        query = query.where(Post.deleted_at.is_(None))
    result = await self.db.execute(query)
    return list(result.scalars().all())

async def soft_delete(self, post_id: int) -> bool:
    await self.db.execute(
        update(Post)
        .where(Post.id == post_id)
        .values(deleted_at=datetime.utcnow())
    )
    return True
```

---

## Health Check Endpoint

```python
from fastapi import status

@app.get("/health", include_in_schema=False)
async def health_check(db: DBSession) -> dict:
    checks = {"api": "ok", "database": "unknown", "redis": "unknown"}
    overall = "ok"

    try:
        await db.execute(text("SELECT 1"))
        checks["database"] = "ok"
    except Exception as e:
        checks["database"] = f"error: {str(e)}"
        overall = "degraded"

    try:
        await redis.ping()
        checks["redis"] = "ok"
    except Exception as e:
        checks["redis"] = f"error: {str(e)}"
        overall = "degraded"

    status_code = 200 if overall == "ok" else 503
    return JSONResponse(
        status_code=status_code,
        content={"status": overall, "checks": checks},
    )
```

---

## Next Steps
→ `15_PRODUCTION.md` — Production deployment
