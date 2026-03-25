# 03 — FastAPI: Request & Response Models (Pydantic v2)

## Pydantic v2 Basics

```python
from pydantic import BaseModel, Field, field_validator, model_validator
from pydantic import EmailStr, HttpUrl, constr
from typing import Annotated
from datetime import datetime
from enum import Enum
import uuid


class UserRole(str, Enum):
    admin = "admin"
    user = "user"
    moderator = "moderator"


class UserBase(BaseModel):
    name: str = Field(..., min_length=2, max_length=100, examples=["Alice"])
    email: EmailStr
    age: int = Field(..., ge=0, le=150)
    role: UserRole = UserRole.user
    website: HttpUrl | None = None
    bio: str | None = Field(None, max_length=500)


class UserCreate(UserBase):
    password: str = Field(..., min_length=8)
    confirm_password: str

    @model_validator(mode="after")
    def passwords_match(self) -> "UserCreate":
        if self.password != self.confirm_password:
            raise ValueError("Passwords do not match")
        return self


class UserUpdate(BaseModel):
    name: str | None = Field(None, min_length=2, max_length=100)
    email: EmailStr | None = None
    bio: str | None = None

    model_config = {"extra": "forbid"}   # Reject unknown fields


class UserResponse(UserBase):
    id: uuid.UUID
    created_at: datetime
    updated_at: datetime

    model_config = {"from_attributes": True}   # Enable ORM mode (SQLAlchemy objects)
```

---

## Field Validators

```python
from pydantic import field_validator, model_validator

class UserCreate(BaseModel):
    username: str
    email: str
    phone: str | None = None

    @field_validator("username")
    @classmethod
    def username_alphanumeric(cls, v: str) -> str:
        if not v.isalnum():
            raise ValueError("Username must be alphanumeric")
        return v.lower()   # Transform: store lowercase

    @field_validator("email")
    @classmethod
    def email_not_disposable(cls, v: str) -> str:
        disposable = ["mailinator.com", "tempmail.com"]
        domain = v.split("@")[1]
        if domain in disposable:
            raise ValueError("Disposable email addresses not allowed")
        return v.lower()

    @model_validator(mode="before")   # Runs before field validation
    @classmethod
    def strip_whitespace(cls, data: dict) -> dict:
        return {k: v.strip() if isinstance(v, str) else v for k, v in data.items()}
```

---

## Nested Models

```python
class Address(BaseModel):
    street: str
    city: str
    country: str
    zip_code: str = Field(..., pattern=r"^\d{5}(-\d{4})?$")


class OrderItem(BaseModel):
    product_id: int
    quantity: int = Field(..., ge=1)
    unit_price: float


class Order(BaseModel):
    id: int
    user_id: int
    shipping_address: Address
    items: list[OrderItem]
    total: float | None = None

    @model_validator(mode="after")
    def compute_total(self) -> "Order":
        self.total = sum(item.quantity * item.unit_price for item in self.items)
        return self
```

---

## Schema Separation Pattern

Never expose your DB model directly — use separate schemas:

```python
# schemas/user.py

# What client sends to CREATE
class UserCreate(BaseModel):
    name: str
    email: EmailStr
    password: str

# What client sends to UPDATE (all optional)
class UserUpdate(BaseModel):
    name: str | None = None
    email: EmailStr | None = None
    bio: str | None = None

# What API returns (never include password!)
class UserResponse(BaseModel):
    id: int
    name: str
    email: str
    created_at: datetime
    model_config = {"from_attributes": True}

# Public profile (even less info)
class UserPublic(BaseModel):
    id: int
    name: str
    model_config = {"from_attributes": True}

# Internal — used between services (has more fields)
class UserInternal(UserResponse):
    hashed_password: str
    is_active: bool
```

---

## Response Customization

```python
from fastapi.responses import JSONResponse, Response, StreamingResponse
from fastapi.encoders import jsonable_encoder

# Custom JSON response (set cookies, headers)
@app.post("/login")
def login(credentials: LoginRequest):
    token = create_token(credentials)
    response = JSONResponse(content={"access_token": token})
    response.set_cookie(
        key="session",
        value=token,
        httponly=True,
        secure=True,
        samesite="lax",
        max_age=3600,
    )
    return response


# No content
@app.delete("/users/{id}", status_code=204)
def delete_user(id: int):
    db.delete(id)
    return Response(status_code=204)


# Streaming response (large files, real-time data)
import io

@app.get("/export/csv")
def export_csv():
    def generate():
        yield "id,name,email\n"
        for user in get_all_users():
            yield f"{user.id},{user.name},{user.email}\n"

    return StreamingResponse(
        generate(),
        media_type="text/csv",
        headers={"Content-Disposition": "attachment; filename=users.csv"},
    )
```

---

## Pagination Response Pattern

```python
from pydantic import BaseModel
from typing import Generic, TypeVar

T = TypeVar("T")

class PaginatedResponse(BaseModel, Generic[T]):
    items: list[T]
    total: int
    page: int
    size: int
    pages: int

    @classmethod
    def create(cls, items: list, total: int, page: int, size: int):
        return cls(
            items=items,
            total=total,
            page=page,
            size=size,
            pages=-(-total // size),  # ceiling division
        )


@app.get("/users", response_model=PaginatedResponse[UserResponse])
def list_users(page: int = 1, size: int = 20):
    offset = (page - 1) * size
    users = db.query(User).offset(offset).limit(size).all()
    total = db.query(User).count()
    return PaginatedResponse.create(users, total, page, size)
```

---

## Custom Exception Handlers

```python
from fastapi import Request
from fastapi.responses import JSONResponse
from fastapi.exceptions import RequestValidationError
from starlette.exceptions import HTTPException as StarletteHTTPException


# Override default validation error format
@app.exception_handler(RequestValidationError)
async def validation_exception_handler(request: Request, exc: RequestValidationError):
    errors = []
    for error in exc.errors():
        errors.append({
            "field": ".".join(str(x) for x in error["loc"][1:]),
            "message": error["msg"],
            "type": error["type"],
        })
    return JSONResponse(
        status_code=422,
        content={"detail": "Validation error", "errors": errors},
    )


# Custom application exception
class AppException(Exception):
    def __init__(self, status_code: int, detail: str, error_code: str):
        self.status_code = status_code
        self.detail = detail
        self.error_code = error_code


@app.exception_handler(AppException)
async def app_exception_handler(request: Request, exc: AppException):
    return JSONResponse(
        status_code=exc.status_code,
        content={"error_code": exc.error_code, "detail": exc.detail},
    )

# Raise it anywhere:
# raise AppException(404, "User not found", "USER_NOT_FOUND")
```

---

## Next Steps
→ `04_DEPENDENCY_INJECTION.md` — FastAPI's DI system
