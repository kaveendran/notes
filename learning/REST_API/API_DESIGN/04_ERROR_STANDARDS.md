# 04 — Error Standards & 05 — Security Best Practices

## Consistent Error Format

```json
{
  "error_code": "MACHINE_READABLE_CODE",
  "message": "Human-readable message",
  "details": null,
  "request_id": "uuid"
}

// Validation error with details
{
  "error_code": "VALIDATION_ERROR",
  "message": "Request validation failed",
  "details": [
    {"field": "email", "message": "value is not a valid email address"},
    {"field": "password", "message": "ensure this value has at least 8 characters"}
  ],
  "request_id": "550e8400-e29b-41d4-a716-446655440000"
}
```

## Error Code Conventions

```
AUTH_REQUIRED         → 401
INVALID_TOKEN         → 401
EXPIRED_TOKEN         → 401
FORBIDDEN             → 403
USER_NOT_FOUND        → 404
POST_NOT_FOUND        → 404
EMAIL_EXISTS          → 409
VALIDATION_ERROR      → 422
RATE_LIMIT_EXCEEDED   → 429
INTERNAL_ERROR        → 500
SERVICE_UNAVAILABLE   → 503
```

---

# Security Best Practices

## Input Validation

```python
class UserCreate(BaseModel):
    name: str = Field(..., min_length=2, max_length=100, pattern=r'^[a-zA-Z\s]+$')
    email: EmailStr
    password: str = Field(..., min_length=8)

    @field_validator("password")
    @classmethod
    def strong_password(cls, v):
        if not any(c.isupper() for c in v):
            raise ValueError("Must contain uppercase letter")
        if not any(c.isdigit() for c in v):
            raise ValueError("Must contain a number")
        return v
```

## SQL Injection Prevention

```python
# ✅ SAFE: SQLAlchemy parameterized queries
result = await db.execute(
    select(User).where(User.email == email)  # Parameterized!
)

# ✅ SAFE: Parameterized raw SQL
await db.execute(text("SELECT * FROM users WHERE email = :e"), {"e": email})

# ❌ DANGEROUS: String formatting
await db.execute(text(f"SELECT * FROM users WHERE email = '{email}'"))
```

## Secrets Never in Response

```python
class UserResponse(BaseModel):
    id: int
    name: str
    email: str
    created_at: datetime
    # hashed_password: NOT HERE!
    # internal_notes: NOT HERE!
```

## Rate Limiting

```python
# Per-endpoint limits
login_limiter = RateLimiter(calls=5, period=60)      # 5 per minute
register_limiter = RateLimiter(calls=3, period=3600)  # 3 per hour
api_limiter = RateLimiter(calls=100, period=60)       # 100 per minute

@router.post("/auth/login", dependencies=[Depends(login_limiter)])
async def login(...):
    ...
```

## HTTPS & HSTS

```nginx
# nginx — enforce HTTPS
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

## CORS Whitelist

```python
# Never use allow_origins=["*"] with credentials!
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://myapp.com"],  # Explicit whitelist only
    allow_credentials=True,
)
```

## Audit Logging

```python
async def log_sensitive_action(
    request: Request,
    action: str,
    user_id: int,
    resource_id: int | None = None,
):
    await audit_log_repo.create({
        "user_id": user_id,
        "action": action,
        "resource_id": resource_id,
        "ip_address": request.client.host,
        "user_agent": request.headers.get("user-agent"),
        "timestamp": datetime.utcnow(),
    })

# Use on sensitive routes
@router.delete("/users/{id}")
async def delete_user(id: int, request: Request, admin: CurrentAdmin):
    await user_repo.delete(id)
    await log_sensitive_action(request, "user.deleted", admin.id, id)
```
