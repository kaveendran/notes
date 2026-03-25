# 04 — FastAPI: Dependency Injection

## What is Dependency Injection?

FastAPI's DI system lets you declare reusable logic that gets executed before your route handler and has its results injected into it.

```
Request → Run Dependencies → Route Handler → Response
                ↑
    (db session, auth, pagination, rate limit, etc.)
```

---

## Basic Dependency

```python
from fastapi import Depends, FastAPI
from typing import Annotated

app = FastAPI()

def get_db():
    """Yields a DB session, always closes it after request."""
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()


def common_pagination(skip: int = 0, limit: int = 100):
    """Reusable pagination params."""
    return {"skip": skip, "limit": min(limit, 1000)}


@app.get("/users")
def list_users(
    db: Annotated[Session, Depends(get_db)],
    pagination: Annotated[dict, Depends(common_pagination)],
):
    return db.query(User).offset(pagination["skip"]).limit(pagination["limit"]).all()
```

---

## Class-Based Dependencies

```python
class PaginationParams:
    def __init__(
        self,
        page: int = 1,
        size: Annotated[int, Query(ge=1, le=100)] = 20,
    ):
        self.page = page
        self.size = size
        self.offset = (page - 1) * size


@app.get("/posts")
def list_posts(
    pagination: Annotated[PaginationParams, Depends()],
    db: Annotated[Session, Depends(get_db)],
):
    posts = db.query(Post).offset(pagination.offset).limit(pagination.size).all()
    return posts
```

---

## Dependency with Sub-Dependencies

```python
def get_db() -> Generator:
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()


def get_current_user(
    token: Annotated[str, Depends(oauth2_scheme)],
    db: Annotated[Session, Depends(get_db)],
) -> User:
    payload = verify_token(token)
    user = db.query(User).filter(User.id == payload["sub"]).first()
    if not user:
        raise HTTPException(401, "User not found")
    return user


def get_active_user(
    current_user: Annotated[User, Depends(get_current_user)],
) -> User:
    if not current_user.is_active:
        raise HTTPException(400, "Inactive user")
    return current_user


def require_admin(
    current_user: Annotated[User, Depends(get_active_user)],
) -> User:
    if current_user.role != "admin":
        raise HTTPException(403, "Not enough permissions")
    return current_user


# Usage
@app.get("/admin/stats")
def admin_stats(
    admin: Annotated[User, Depends(require_admin)],
):
    return {"stats": "..."}
```

---

## Router-Level Dependencies

```python
# Apply dependency to ALL routes in a router
router = APIRouter(
    prefix="/admin",
    tags=["admin"],
    dependencies=[Depends(require_admin)],   # All routes require admin
)

@router.get("/users")   # Automatically requires admin
def admin_list_users():
    ...


# Apply to entire app
app = FastAPI(dependencies=[Depends(verify_api_key)])
```

---

## Database Session Dependency (Full)

```python
# app/dependencies/db.py
from sqlalchemy.ext.asyncio import AsyncSession
from app.database import AsyncSessionLocal

async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with AsyncSessionLocal() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise

# Type alias for cleaner code
DBSession = Annotated[AsyncSession, Depends(get_db)]
```

```python
# In routes
from app.dependencies.db import DBSession

@router.get("/users")
async def list_users(db: DBSession):
    result = await db.execute(select(User))
    return result.scalars().all()
```

---

## Cache Dependency (lru_cache)

```python
from functools import lru_cache
from app.config import Settings

@lru_cache
def get_settings() -> Settings:
    return Settings()   # Created once, reused forever


# Injected settings
@app.get("/info")
def app_info(settings: Annotated[Settings, Depends(get_settings)]):
    return {"app": settings.APP_NAME, "version": settings.APP_VERSION}
```

---

## Rate Limiting Dependency

```python
from fastapi import Request
import time

class RateLimiter:
    def __init__(self, calls: int, period: int):
        self.calls = calls
        self.period = period
        self._cache: dict = {}

    async def __call__(self, request: Request):
        client_ip = request.client.host
        now = time.time()

        if client_ip not in self._cache:
            self._cache[client_ip] = []

        # Remove old timestamps
        self._cache[client_ip] = [
            ts for ts in self._cache[client_ip]
            if now - ts < self.period
        ]

        if len(self._cache[client_ip]) >= self.calls:
            raise HTTPException(
                status_code=429,
                detail="Rate limit exceeded",
                headers={"Retry-After": str(self.period)},
            )

        self._cache[client_ip].append(now)


# Use as router-level dependency
router = APIRouter(
    dependencies=[Depends(RateLimiter(calls=10, period=60))]
)
```

---

## Request Context / Logging Dependency

```python
import uuid
from fastapi import Request

async def request_context(request: Request) -> dict:
    request_id = str(uuid.uuid4())
    request.state.request_id = request_id
    # Could add structured logging here
    return {"request_id": request_id}


@app.get("/users")
async def list_users(
    ctx: Annotated[dict, Depends(request_context)],
):
    # ctx["request_id"] available for logging
    return users
```

---

## Dependency Injection Testing

```python
# tests/test_users.py
from fastapi.testclient import TestClient
from app.main import app
from app.dependencies.db import get_db

def override_get_db():
    db = TestSessionLocal()
    try:
        yield db
    finally:
        db.close()

app.dependency_overrides[get_db] = override_get_db

client = TestClient(app)
```

---

## Next Steps
→ `05_AUTHENTICATION.md` — JWT, OAuth2, and security
