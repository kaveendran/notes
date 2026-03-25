# 02 — API Versioning

## Versioning Strategies

### 1. URL Path (Most Common)
```
/api/v1/users
/api/v2/users

✅ Pros: Clear, easy to test, bookmarkable
❌ Cons: URL changes break links
```

### 2. Query Parameter
```
/api/users?version=1
/api/users?version=2

✅ Pros: URL stays stable
❌ Cons: Easy to miss, messy
```

### 3. Header
```
Accept: application/vnd.myapi.v2+json
API-Version: 2

✅ Pros: Clean URLs
❌ Cons: Hidden, hard to test in browser
```

**Recommendation: URL path versioning** — explicit and easy to debug.

---

## Implementation in FastAPI

```python
# app/main.py
from app.routers.v1 import users as users_v1, posts as posts_v1
from app.routers.v2 import users as users_v2

# Mount versioned routers
app.include_router(users_v1.router, prefix="/api/v1")
app.include_router(posts_v1.router, prefix="/api/v1")
app.include_router(users_v2.router, prefix="/api/v2")
```

```python
# app/routers/v1/users.py
router = APIRouter(prefix="/users", tags=["v1/users"])

@router.get("/", response_model=list[UserResponseV1])
async def list_users_v1(db: DBSession):
    # V1 response — no pagination
    users = await user_repo.get_all(db)
    return users


# app/routers/v2/users.py
router = APIRouter(prefix="/users", tags=["v2/users"])

@router.get("/", response_model=PaginatedResponse[UserResponseV2])
async def list_users_v2(
    page: int = 1,
    size: int = 20,
    db: DBSession = Depends(get_db),
):
    # V2 response — with pagination and new fields
    users = await user_repo.get_paginated(db, page, size)
    return users
```

---

## Deprecation Strategy

```python
import warnings
from fastapi import Response

@router.get("/api/v1/users", deprecated=True)  # Shows in docs
async def list_users_v1(response: Response):
    response.headers["Sunset"] = "Sat, 01 Jan 2025 00:00:00 GMT"
    response.headers["Deprecation"] = "true"
    response.headers["Link"] = '</api/v2/users>; rel="successor-version"'
    return await list_users_impl()
```

---

## Version Negotiation (Header-Based)

```python
from fastapi import Header

@app.get("/api/users")
async def get_users(
    accept_version: str = Header(None, alias="API-Version"),
):
    version = accept_version or "1"
    if version == "2":
        return await get_users_v2()
    return await get_users_v1()
```

---

## Next Steps
→ `03_PAGINATION.md` — Pagination, filtering, sorting
