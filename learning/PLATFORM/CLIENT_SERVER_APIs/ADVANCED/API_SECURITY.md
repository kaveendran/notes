# API Security: Complete Guide

## OWASP API Security Top 10 (2023)

OWASP = Open Web Application Security Project. Their Top 10 API risks are the most common, high-impact vulnerabilities found in real APIs.

---

### API1: Broken Object Level Authorization (BOLA)

The most common API vulnerability. User can access another user's data by changing an ID.

```python
# VULNERABLE: no ownership check
@app.get("/orders/{order_id}")
async def get_order(order_id: int, current_user: User = Depends(get_current_user)):
    order = db.query(Order).filter(Order.id == order_id).first()
    return order  # Returns ANY order, even belonging to other users!

# SECURE: always filter by current user
@app.get("/orders/{order_id}")
async def get_order(order_id: int, current_user: User = Depends(get_current_user)):
    order = db.query(Order).filter(
        Order.id == order_id,
        Order.user_id == current_user.id  # ownership check
    ).first()
    if not order:
        raise HTTPException(status_code=404)
    return order
```

---

### API2: Broken Authentication

Weak auth mechanisms: no expiry on tokens, weak passwords, missing brute force protection.

```python
# VULNERABLE: no rate limiting on login
@app.post("/login")
async def login(credentials: LoginRequest):
    user = authenticate(credentials.email, credentials.password)
    # Attacker can try millions of passwords

# SECURE: rate limit + account lockout
from slowapi import Limiter
limiter = Limiter(key_func=get_remote_address)

@app.post("/login")
@limiter.limit("5/minute")  # 5 attempts per minute per IP
async def login(request: Request, credentials: LoginRequest):
    # Track failed attempts
    fails = redis.incr(f"login_fail:{credentials.email}")
    if fails > 10:
        raise HTTPException(429, "Account temporarily locked")
    ...
```

---

### API3: Broken Object Property Level Authorization (BOPLA)

User can access or modify properties they shouldn't (mass assignment, over-exposure).

```python
# VULNERABLE: mass assignment — user can set is_admin
class UserUpdate(BaseModel):
    name: str
    email: str
    is_admin: bool    # User can set this!
    internal_notes: str  # User can see this!

# SECURE: separate schemas for input/output
class UserUpdateRequest(BaseModel):
    name: str         # only expose what users can change
    email: str

class UserResponse(BaseModel):
    id: int
    name: str
    email: str
    created_at: datetime
    # is_admin NOT included — never returned to user
```

---

### API4: Unrestricted Resource Consumption

No limits on request size, response size, or request rate → DoS vulnerability.

```python
# VULNERABLE: load 1 million records
@app.get("/users")
async def get_users():
    return db.query(User).all()  # Could be millions of rows

# SECURE: pagination + limits
@app.get("/users")
async def get_users(page: int = 1, limit: int = Query(default=20, le=100)):
    offset = (page - 1) * limit
    users = db.query(User).offset(offset).limit(limit).all()
    return {"data": users, "page": page, "limit": limit}
```

---

### API5: Broken Function Level Authorization

Regular users can access admin endpoints.

```python
# VULNERABLE: no admin check
@app.delete("/admin/users/{user_id}")
async def delete_user(user_id: int, current_user: User = Depends(get_current_user)):
    db.query(User).filter(User.id == user_id).delete()

# SECURE: role check
def require_admin(current_user: User = Depends(get_current_user)):
    if not current_user.is_admin:
        raise HTTPException(status_code=403, detail="Insufficient permissions")
    return current_user

@app.delete("/admin/users/{user_id}")
async def delete_user(user_id: int, admin: User = Depends(require_admin)):
    db.query(User).filter(User.id == user_id).delete()
```

---

### API6: Unrestricted Access to Sensitive Business Flows

Business logic attacks: scraping inventory, buying out stock, bulk account creation.

```python
# Mitigation: rate limit business-critical flows differently
@app.post("/checkout")
@limiter.limit("10/hour")  # Prevent automated purchasing scripts
async def checkout(order: OrderRequest, request: Request, ...):
    ...

@app.post("/register")
@limiter.limit("3/hour")   # Prevent mass account creation
async def register(user: UserCreate, request: Request, ...):
    ...
```

---

### API7: Server-Side Request Forgery (SSRF)

User supplies a URL and your server fetches it — attacker points it at internal services.

```python
# VULNERABLE: fetches any URL
@app.post("/fetch-avatar")
async def fetch_avatar(url: str):
    response = httpx.get(url)  # Attacker sends http://169.254.169.254/metadata (AWS metadata!)
    return response.content

# SECURE: allowlist of domains + block internal ranges
import ipaddress
from urllib.parse import urlparse

ALLOWED_DOMAINS = {"cdn.example.com", "avatars.githubusercontent.com"}

def validate_url(url: str) -> str:
    parsed = urlparse(url)
    if parsed.hostname not in ALLOWED_DOMAINS:
        raise ValueError("Domain not allowed")
    return url
```

---

### API8: Security Misconfiguration

Default creds, verbose error messages, open CORS, debug mode in production.

```python
# VULNERABLE: verbose errors expose internals
@app.exception_handler(Exception)
async def exception_handler(request, exc):
    return JSONResponse({"error": str(exc), "traceback": traceback.format_exc()})
    # Attacker sees your stack traces, file paths, DB schema

# SECURE: generic error in production
@app.exception_handler(Exception)
async def exception_handler(request, exc):
    logger.error(f"Unhandled error: {exc}", exc_info=True)  # log internally
    return JSONResponse(
        status_code=500,
        content={"error": "Internal server error", "request_id": request.state.request_id}
    )
```

---

### API9: Improper Inventory Management

Forgotten API versions, debug endpoints, shadow APIs.

```
Mitigation:
- Document ALL endpoints with OpenAPI
- Version your API: /v1/ /v2/
- Retire old versions with sunset headers
- Use API gateway to enforce which endpoints are live
- Scan regularly with tools like OWASP ZAP
```

---

### API10: Unsafe Consumption of APIs

You consume a third-party API — they get compromised — your service is now exploited.

```python
# SECURE: validate third-party responses just like user input
async def get_user_from_auth_provider(token: str) -> User:
    response = await httpx.get("https://auth-provider.com/userinfo",
                                headers={"Authorization": f"Bearer {token}"})

    # Validate response even from trusted sources
    data = response.json()
    if not isinstance(data.get("id"), str):
        raise ValueError("Invalid user ID from auth provider")
    if len(data.get("email", "")) > 255:
        raise ValueError("Suspiciously long email from auth provider")

    return User(**data)
```

---

## SQL Injection in APIs

```python
# VULNERABLE: string formatting in SQL
@app.get("/users")
async def search_users(name: str):
    query = f"SELECT * FROM users WHERE name = '{name}'"
    # Attacker sends: name = "' OR '1'='1' --"
    # Query becomes: SELECT * FROM users WHERE name = '' OR '1'='1' --'
    # Returns ALL users!
    results = db.execute(query)
    return results

# SECURE: parameterized queries (SQLAlchemy ORM or raw with params)
@app.get("/users")
async def search_users(name: str):
    # ORM (always safe)
    results = db.query(User).filter(User.name == name).all()

    # Raw SQL — use parameters, NEVER string format
    results = db.execute(
        text("SELECT * FROM users WHERE name = :name"),
        {"name": name}
    )
    return results
```

---

## Input Validation: Allowlist vs Blocklist

| Approach | How | Weakness |
|----------|-----|----------|
| Blocklist | Reject known bad patterns (e.g. `<script>`) | Attackers find bypasses: `<ScRiPt>`, URL encoding |
| Allowlist | Only accept known good patterns | Safer but more restrictive |

**Always prefer allowlist (Pydantic + regex):**

```python
from pydantic import BaseModel, validator, Field
import re


class CreateUserRequest(BaseModel):
    username: str = Field(min_length=3, max_length=50)
    email: str = Field(max_length=255)
    age: int = Field(ge=0, le=150)
    bio: str = Field(max_length=500, default="")

    @validator("username")
    def username_alphanumeric(cls, v):
        # Allowlist: only letters, numbers, underscores
        if not re.match(r"^[a-zA-Z0-9_]+$", v):
            raise ValueError("Username must be alphanumeric with underscores only")
        return v

    @validator("email")
    def valid_email(cls, v):
        if not re.match(r"^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+$", v):
            raise ValueError("Invalid email format")
        return v.lower()
```

---

## CORS: Cross-Origin Resource Sharing

Browsers enforce the **Same-Origin Policy**: JavaScript on `app.example.com` cannot call `api.example.com` unless the API explicitly allows it.

**Preflight flow:**
```
Browser (app.example.com)                    Server (api.example.com)
         |                                           |
         |--- OPTIONS /api/users -----------------> |
         |    Origin: https://app.example.com        |
         |    Access-Control-Request-Method: POST    |
         |                                           |
         |<-- 200 OK --------------------------------|
         |    Access-Control-Allow-Origin: https://app.example.com
         |    Access-Control-Allow-Methods: GET, POST, PUT
         |    Access-Control-Allow-Headers: Content-Type, Authorization
         |                                           |
         |--- POST /api/users --------------------> |
         |    (actual request)                       |
```

```python
from fastapi.middleware.cors import CORSMiddleware

# INSECURE: wildcard allows ANY website to call your API
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],   # Don't do this on authenticated APIs
    allow_credentials=True,  # Also invalid with * origin
)

# SECURE: explicit allowlist of trusted origins
app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "https://app.example.com",
        "https://admin.example.com",
    ],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
    max_age=3600,  # Cache preflight response for 1 hour
)
```

---

## Rate Limiting with slowapi

```python
from fastapi import FastAPI, Request
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)
app = FastAPI()
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)


@app.get("/public")
@limiter.limit("100/minute")
async def public_endpoint(request: Request):
    return {"data": "public"}


@app.post("/login")
@limiter.limit("5/minute")   # Stricter for auth endpoints
async def login(request: Request, ...):
    ...


# Per-user rate limiting (authenticated endpoints)
def get_user_id(request: Request) -> str:
    token = request.headers.get("Authorization", "").replace("Bearer ", "")
    user = verify_token(token)
    return str(user.id) if user else get_remote_address(request)

limiter_by_user = Limiter(key_func=get_user_id)

@app.get("/api/data")
@limiter_by_user.limit("1000/hour")
async def get_data(request: Request):
    ...
```

---

## API Key Management

```python
import secrets
import hashlib
import redis

r = redis.Redis()


def generate_api_key() -> tuple[str, str]:
    """
    Returns (raw_key, hashed_key).
    Store only the hash. Return raw to user ONCE.
    """
    raw_key = f"sk_{secrets.token_urlsafe(32)}"
    hashed = hashlib.sha256(raw_key.encode()).hexdigest()
    return raw_key, hashed


def store_api_key(user_id: int, hashed_key: str, name: str):
    """Store hashed key in DB."""
    db.execute(
        "INSERT INTO api_keys (user_id, key_hash, name, created_at) VALUES (?, ?, ?, ?)",
        (user_id, hashed_key, name, datetime.utcnow())
    )


def verify_api_key(raw_key: str) -> dict | None:
    """Look up key by hash. Returns key metadata or None."""
    # Check Redis cache first
    cache_key = f"apikey:{hashlib.sha256(raw_key.encode()).hexdigest()}"
    cached = r.get(cache_key)
    if cached:
        return json.loads(cached)

    hashed = hashlib.sha256(raw_key.encode()).hexdigest()
    key_record = db.query("SELECT * FROM api_keys WHERE key_hash = ?", (hashed,))

    if key_record:
        # Cache for 5 minutes
        r.setex(cache_key, 300, json.dumps(key_record))
    return key_record


# FastAPI dependency
async def require_api_key(x_api_key: str = Header(...)):
    key_data = verify_api_key(x_api_key)
    if not key_data:
        raise HTTPException(status_code=401, detail="Invalid API key")
    return key_data
```

> Never store raw API keys. Hash with SHA-256 and store the hash. Return the raw key once at creation. If the user loses it, they generate a new one.

---

## HTTPS Enforcement and HSTS

```python
from fastapi.middleware.httpsredirect import HTTPSRedirectMiddleware

# Redirect all HTTP to HTTPS
app.add_middleware(HTTPSRedirectMiddleware)
```

**HSTS (HTTP Strict Transport Security):** Tells browsers to ONLY use HTTPS for your domain, for N seconds. Prevents downgrade attacks.

```python
@app.middleware("http")
async def add_security_headers(request: Request, call_next):
    response = await call_next(request)
    response.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains; preload"
    return response
```

---

## Sensitive Data Exposure

**Never return in API responses:**
```python
# WRONG — exposes sensitive fields
class UserResponse(BaseModel):
    id: int
    email: str
    password_hash: str    # Never!
    internal_notes: str   # Never!
    is_admin: bool        # Maybe not
    credit_card_last4: str  # Only if needed
    ssn: str              # Absolutely never

# CORRECT — explicit output schema
class UserPublicResponse(BaseModel):
    id: int
    username: str
    display_name: str
    avatar_url: str
    created_at: datetime
    # Nothing sensitive
```

**In logs, never log:**
- Passwords (even hashed)
- Full credit card numbers
- SSNs / passport numbers
- API keys / tokens
- Personal health information

---

## Logging Best Practices

```python
import structlog
import uuid

logger = structlog.get_logger()


@app.middleware("http")
async def logging_middleware(request: Request, call_next):
    request_id = str(uuid.uuid4())
    request.state.request_id = request_id

    start_time = time.time()
    response = await call_next(request)
    duration_ms = (time.time() - start_time) * 1000

    # WHAT TO LOG:
    logger.info(
        "api_request",
        request_id=request_id,
        method=request.method,
        path=request.url.path,        # path only, NOT query string (may have tokens)
        status_code=response.status_code,
        duration_ms=round(duration_ms, 2),
        user_id=getattr(request.state, "user_id", None),
        ip=request.client.host,
        user_agent=request.headers.get("user-agent", "")[:200],
    )

    # WHAT NOT TO LOG:
    # - request.headers["Authorization"]  (has the token!)
    # - request.url (may have ?api_key=... in query string)
    # - request body containing passwords/PII
    # - response body (too large, may contain PII)

    response.headers["X-Request-ID"] = request_id
    return response
```

---

## Security Headers Cheatsheet

| Header | Value | Purpose |
|--------|-------|---------|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Force HTTPS |
| `X-Content-Type-Options` | `nosniff` | Prevent MIME sniffing |
| `X-Frame-Options` | `DENY` | Prevent clickjacking |
| `X-XSS-Protection` | `1; mode=block` | XSS filter (legacy) |
| `Content-Security-Policy` | `default-src 'self'` | Control resource loading |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Control referrer leakage |
| `Permissions-Policy` | `camera=(), microphone=()` | Disable browser features |
| `Cache-Control` | `no-store` (for sensitive endpoints) | Prevent caching secrets |

```python
# Add all security headers as FastAPI middleware
SECURITY_HEADERS = {
    "Strict-Transport-Security": "max-age=31536000; includeSubDomains",
    "X-Content-Type-Options": "nosniff",
    "X-Frame-Options": "DENY",
    "Referrer-Policy": "strict-origin-when-cross-origin",
    "Permissions-Policy": "camera=(), microphone=(), geolocation=()",
}

@app.middleware("http")
async def add_security_headers(request: Request, call_next):
    response = await call_next(request)
    for header, value in SECURITY_HEADERS.items():
        response.headers[header] = value
    return response
```

---

## Key Takeaways

> BOLA (API1) is the #1 vulnerability. Every single DB query that uses a user-supplied ID must also filter by the authenticated user's ID.

> Input validation with Pydantic + allowlist regex is your first line of defense — validate everything at the boundary.

> Return 200 fast for webhook receivers to avoid false retries. But for your own API endpoints, fail fast with descriptive 4xx errors.

> Never log authorization headers, tokens, passwords, or PII. Log request IDs you can correlate to full traces in your internal systems.
