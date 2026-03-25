# 02 — FastAPI: Routing & Path Operations

## HTTP Methods

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/items")          # Read list
@app.get("/items/{id}")     # Read one
@app.post("/items")         # Create
@app.put("/items/{id}")     # Full update
@app.patch("/items/{id}")   # Partial update
@app.delete("/items/{id}")  # Delete
@app.head("/items")         # Headers only
@app.options("/items")      # CORS preflight
```

---

## Path Parameters

```python
from fastapi import Path

@app.get("/users/{user_id}")
def get_user(
    user_id: int = Path(..., ge=1, description="The user's ID")
):
    return {"user_id": user_id}


# Multiple path params
@app.get("/users/{user_id}/posts/{post_id}")
def get_user_post(user_id: int, post_id: int):
    return {"user_id": user_id, "post_id": post_id}


# Enum path param
from enum import Enum

class ModelName(str, Enum):
    alexnet = "alexnet"
    resnet = "resnet"
    lenet = "lenet"

@app.get("/models/{model_name}")
def get_model(model_name: ModelName):
    return {"model": model_name, "value": model_name.value}


# File path (captures slashes)
@app.get("/files/{file_path:path}")
def read_file(file_path: str):
    return {"file_path": file_path}
    # GET /files/home/user/doc.txt → file_path = "home/user/doc.txt"
```

---

## Query Parameters

```python
from fastapi import Query
from typing import Annotated

# Optional query param with default
@app.get("/items")
def list_items(
    skip: int = 0,
    limit: int = 10,
    q: str | None = None,
):
    return {"skip": skip, "limit": limit, "q": q}
# GET /items?skip=0&limit=10&q=foo


# Required query param (no default)
@app.get("/search")
def search(q: str):  # Required!
    return {"query": q}


# Validated query param
@app.get("/items")
def list_items(
    limit: Annotated[int, Query(ge=1, le=100, description="Items per page")] = 10,
    q: Annotated[str | None, Query(min_length=3, max_length=50)] = None,
):
    return {"limit": limit, "q": q}


# List query param
@app.get("/filter")
def filter_items(
    tags: Annotated[list[str], Query()] = [],
):
    return {"tags": tags}
# GET /filter?tags=python&tags=fastapi
```

---

## Request Body (Pydantic)

```python
from pydantic import BaseModel, Field, EmailStr
from datetime import datetime

class UserCreate(BaseModel):
    name: str = Field(..., min_length=2, max_length=100)
    email: EmailStr
    age: int = Field(..., ge=0, le=150)
    bio: str | None = None

@app.post("/users", status_code=201)
def create_user(user: UserCreate):
    return user


# Body + Path + Query together
@app.put("/users/{user_id}")
def update_user(
    user_id: int,
    user: UserCreate,
    notify: bool = False,    # Query param
):
    return {"user_id": user_id, "user": user, "notify": notify}


# Multiple body parameters
from fastapi import Body

@app.post("/items/{item_id}")
def update_item(
    item_id: int,
    item: Item,
    user: User,
    importance: Annotated[int, Body(gt=0)] = 1,
):
    return {"item_id": item_id, "item": item, "user": user}
```

---

## Headers & Cookies

```python
from fastapi import Header, Cookie

@app.get("/headers")
def get_headers(
    user_agent: Annotated[str | None, Header()] = None,
    x_token: Annotated[str | None, Header()] = None,   # X-Token header
):
    return {"user_agent": user_agent, "x_token": x_token}


@app.get("/cookies")
def get_cookies(
    session_id: Annotated[str | None, Cookie()] = None,
):
    return {"session_id": session_id}
```

---

## Response Model

```python
class UserResponse(BaseModel):
    id: int
    name: str
    email: str
    created_at: datetime
    # Note: password NOT included


@app.post("/users", response_model=UserResponse, status_code=201)
def create_user(user: UserCreate):
    # Returns DB object — FastAPI filters to UserResponse fields only
    return db_user


# Exclude unset/None fields from response
@app.get("/users/{id}", response_model=UserResponse, response_model_exclude_none=True)
def get_user(id: int):
    ...


# Multiple possible response types
from fastapi.responses import JSONResponse

@app.get(
    "/items/{id}",
    responses={
        200: {"model": ItemResponse},
        404: {"model": ErrorResponse},
    }
)
def get_item(id: int):
    if not found:
        return JSONResponse(status_code=404, content={"detail": "Not found"})
    return item
```

---

## Status Codes

```python
from fastapi import status

@app.post("/users", status_code=status.HTTP_201_CREATED)
@app.delete("/users/{id}", status_code=status.HTTP_204_NO_CONTENT)
@app.get("/users/{id}", status_code=status.HTTP_200_OK)
```

---

## APIRouter (modular routing)

```python
# app/routers/users.py
from fastapi import APIRouter, Depends, HTTPException, status

router = APIRouter(
    prefix="/users",
    tags=["users"],
    responses={404: {"description": "Not found"}},
)

@router.get("/", response_model=list[UserResponse])
def list_users():
    ...

@router.get("/{user_id}", response_model=UserResponse)
def get_user(user_id: int):
    ...

@router.post("/", response_model=UserResponse, status_code=201)
def create_user(user: UserCreate):
    ...
```

```python
# app/main.py
from app.routers import users, posts

app.include_router(users.router, prefix="/api/v1")
# Results in: GET /api/v1/users, GET /api/v1/users/{id}, etc.
```

---

## HTTPException

```python
from fastapi import HTTPException, status

@app.get("/users/{user_id}")
def get_user(user_id: int):
    user = db.get(user_id)
    if not user:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"User {user_id} not found",
            headers={"X-Error": "User not found"},
        )
    return user
```

---

## Next Steps
→ `03_REQUEST_RESPONSE.md` — Pydantic models, validation, serialization
