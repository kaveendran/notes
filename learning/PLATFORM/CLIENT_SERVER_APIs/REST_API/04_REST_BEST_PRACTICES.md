# 04 — REST API Best Practices

## API Versioning Strategies

| Strategy | Example | Pros | Cons |
|----------|---------|------|------|
| **URL Path** | `/v1/users` | Obvious, easy to test in browser, cacheable | URL changes, purists argue it violates REST (URI should identify resource, not version) |
| **Query Parameter** | `/users?version=1` | No URL change, optional | Easy to forget, messy URLs, harder to route in gateway |
| **Request Header** | `Accept-Version: 1` or `Accept: application/vnd.myapi.v1+json` | Clean URLs, REST-pure | Hard to test in browser, less visible |
| **Subdomain** | `v1.api.example.com` | Clean separation | DNS/infra overhead |

> Industry consensus: **URL path versioning** (`/v1/`) wins for its simplicity, discoverability, and ease of routing. Use it unless you have a specific reason not to.

Best practices:
- Start with `/v1/` from day one, even if you don't plan to version
- Never remove a version without a deprecation period (minimum 6 months)
- Use `Sunset` header to communicate deprecation: `Sunset: Sat, 01 Jan 2026 00:00:00 GMT`
- Only increment the major version for breaking changes

---

## Pagination Patterns

### 1. Offset Pagination

```
GET /api/v1/posts?offset=20&limit=10
```

```python
# Server implementation
@app.get("/api/v1/posts")
def list_posts(offset: int = 0, limit: int = Query(default=20, le=100)):
    total = db.query(Post).count()
    items = db.query(Post).offset(offset).limit(limit).all()
    return {
        "data": items,
        "pagination": {
            "total": total,
            "offset": offset,
            "limit": limit,
            "has_more": offset + limit < total,
        }
    }
```

Pros: Easy to implement, can jump to any page, user can see "page X of Y"
Cons: Inconsistent if items inserted/deleted mid-pagination (items skip or repeat), slow on large OFFSET values (DB scans and discards rows)

---

### 2. Cursor Pagination

```
GET /api/v1/posts?cursor=eyJpZCI6MTAwfQ&limit=10
```

The cursor encodes the position (usually a base64-encoded ID or timestamp).

```python
import base64, json

def encode_cursor(item_id: int) -> str:
    return base64.b64encode(json.dumps({"id": item_id}).encode()).decode()

def decode_cursor(cursor: str) -> dict:
    return json.loads(base64.b64decode(cursor.encode()).decode())

@app.get("/api/v1/posts")
def list_posts(cursor: Optional[str] = None, limit: int = Query(default=20, le=100)):
    query = db.query(Post).order_by(Post.id.asc())

    if cursor:
        cursor_data = decode_cursor(cursor)
        query = query.filter(Post.id > cursor_data["id"])

    items = query.limit(limit + 1).all()  # Fetch one extra to check has_more
    has_more = len(items) > limit
    items = items[:limit]

    next_cursor = encode_cursor(items[-1].id) if has_more and items else None

    return {
        "data": items,
        "pagination": {
            "next_cursor": next_cursor,
            "has_more": has_more,
        }
    }
```

Pros: Stable (no skips/duplicates on insert/delete), O(1) regardless of position, scales to billions of rows
Cons: Cannot jump to arbitrary page, no "page X of Y" info

---

### 3. Keyset Pagination

Similar to cursor but uses the actual column values directly (no encoding).

```
GET /api/v1/posts?after_id=100&limit=10
GET /api/v1/posts?created_before=2024-01-15T10:00:00Z&limit=10
```

Best when sorting by indexed unique columns. Uses DB index efficiently.

```python
@app.get("/api/v1/posts")
def list_posts(after_id: Optional[int] = None, limit: int = 20):
    query = db.query(Post).order_by(Post.id.asc())
    if after_id:
        query = query.filter(Post.id > after_id)
    items = query.limit(limit).all()
    return {"data": items, "next_after_id": items[-1].id if items else None}
```

---

### Pagination Comparison

| Pattern | Best For | Downside |
|---------|----------|----------|
| **Offset** | Admin UIs, small datasets, "page 5 of 20" UX | Slow at high offsets, data drift |
| **Cursor** | Feeds, infinite scroll, large datasets | No random access |
| **Keyset** | Time-ordered data, sorted feeds | Must sort by indexed unique column |

---

## Filtering & Sorting

### Filtering Conventions

```
# Simple equality
GET /api/v1/users?status=active&role=admin

# Range filters
GET /api/v1/orders?created_after=2024-01-01&created_before=2024-12-31
GET /api/v1/products?price_min=10&price_max=100

# Array/IN filter
GET /api/v1/posts?tag=python&tag=api   (repeated param = OR)
GET /api/v1/posts?tags=python,api      (comma-separated)

# Search
GET /api/v1/products?q=wireless+headphones

# Field selection (sparse fieldsets)
GET /api/v1/users?fields=id,email,name
```

### Sorting Conventions

```
# Single sort
GET /api/v1/products?sort=price           # ascending
GET /api/v1/products?sort=-price          # descending (minus prefix)

# Multiple sort fields
GET /api/v1/products?sort=-created_at,name
```

```python
from fastapi import Query
from typing import Optional

ALLOWED_SORT_FIELDS = {"name", "price", "created_at", "updated_at"}

@app.get("/api/v1/products")
def list_products(
    q: Optional[str] = None,
    status: Optional[str] = None,
    price_min: Optional[float] = None,
    price_max: Optional[float] = None,
    sort: str = "-created_at",
    limit: int = Query(default=20, le=100),
    offset: int = 0,
):
    query = db.query(Product)

    if q:
        query = query.filter(Product.name.ilike(f"%{q}%"))
    if status:
        query = query.filter(Product.status == status)
    if price_min is not None:
        query = query.filter(Product.price >= price_min)
    if price_max is not None:
        query = query.filter(Product.price <= price_max)

    # Parse sort parameter
    descending = sort.startswith("-")
    sort_field = sort.lstrip("-")

    if sort_field not in ALLOWED_SORT_FIELDS:
        raise HTTPException(400, f"Invalid sort field: {sort_field}")

    col = getattr(Product, sort_field)
    query = query.order_by(col.desc() if descending else col.asc())

    return query.offset(offset).limit(limit).all()
```

---

## Error Response Design — RFC 7807 Problem Details

RFC 7807 defines a standard JSON format for HTTP error responses.

```
Content-Type: application/problem+json
```

```json
{
  "type": "https://api.example.com/errors/validation-error",
  "title": "Validation Error",
  "status": 422,
  "detail": "The request body contains invalid fields.",
  "instance": "/api/v1/users/create",
  "errors": [
    {
      "field": "email",
      "message": "Invalid email format",
      "code": "INVALID_EMAIL"
    },
    {
      "field": "age",
      "message": "Must be at least 18",
      "code": "MIN_VALUE_VIOLATION"
    }
  ],
  "trace_id": "550e8400-e29b-41d4-a716-446655440000"
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `type` | Yes | URI identifying the error type (link to docs) |
| `title` | Yes | Human-readable short summary |
| `status` | Yes | HTTP status code |
| `detail` | No | Human-readable explanation specific to this occurrence |
| `instance` | No | URI of the specific request that caused the error |

```python
# FastAPI RFC 7807 error handler
from fastapi import Request
from fastapi.responses import JSONResponse
from pydantic import ValidationError

class ProblemDetail(BaseModel):
    type: str
    title: str
    status: int
    detail: Optional[str] = None
    instance: Optional[str] = None

@app.exception_handler(404)
async def not_found_handler(request: Request, exc):
    return JSONResponse(
        status_code=404,
        content=ProblemDetail(
            type="https://api.example.com/errors/not-found",
            title="Resource Not Found",
            status=404,
            detail=str(exc.detail),
            instance=str(request.url),
        ).model_dump(),
        media_type="application/problem+json",
    )

@app.exception_handler(ValidationError)
async def validation_handler(request: Request, exc: ValidationError):
    return JSONResponse(
        status_code=422,
        content={
            "type": "https://api.example.com/errors/validation-error",
            "title": "Validation Error",
            "status": 422,
            "detail": "Request body failed validation",
            "errors": exc.errors(),
        },
        media_type="application/problem+json",
    )
```

---

## Response Envelope vs Bare Resource

**Bare resource** (recommended for simple cases):
```json
GET /api/v1/users/123
→ { "id": 123, "email": "alice@example.com", "name": "Alice" }
```

**Envelope** (useful when adding metadata):
```json
GET /api/v1/users/123
→ {
    "data": { "id": 123, "email": "alice@example.com" },
    "meta": { "version": "1.0" }
  }
```

> Use bare resources for single item endpoints. Use envelopes for list endpoints where you need pagination metadata. Be consistent.

```json
// Good list response with envelope
GET /api/v1/users
→ {
    "data": [...],
    "pagination": {
      "total": 150,
      "offset": 0,
      "limit": 20,
      "has_more": true
    }
  }
```

---

## Idempotency Keys for POST Requests

POST requests are not idempotent by default — submitting twice creates two records. Use idempotency keys to prevent duplicates (critical for payments, order creation).

```
POST /api/v1/payments
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
Content-Type: application/json

{ "amount": 100, "currency": "USD" }
```

Server behavior:
1. Check if idempotency key was seen before
2. If yes: return the cached response (same status code + body)
3. If no: process normally, store key + response with TTL (e.g. 24h)

```python
import hashlib
from functools import wraps

# Simple Redis-based idempotency
async def get_cached_response(key: str, redis) -> Optional[dict]:
    cached = await redis.get(f"idempotency:{key}")
    return json.loads(cached) if cached else None

async def cache_response(key: str, response: dict, redis, ttl: int = 86400):
    await redis.setex(f"idempotency:{key}", ttl, json.dumps(response))

@app.post("/api/v1/payments")
async def create_payment(
    request: Request,
    body: PaymentRequest,
    redis = Depends(get_redis),
):
    idempotency_key = request.headers.get("Idempotency-Key")

    if idempotency_key:
        cached = await get_cached_response(idempotency_key, redis)
        if cached:
            return JSONResponse(content=cached, headers={"X-Idempotent-Replayed": "true"})

    result = await process_payment(body)

    if idempotency_key:
        await cache_response(idempotency_key, result, redis)

    return result
```

---

## Rate Limiting Headers

```
HTTP/1.1 200 OK
X-RateLimit-Limit: 1000          # Max requests per window
X-RateLimit-Remaining: 950       # Requests remaining in current window
X-RateLimit-Reset: 1712000000    # Unix timestamp when window resets
Retry-After: 60                  # (on 429) seconds to wait before retrying
```

When limit exceeded:
```
HTTP/1.1 429 Too Many Requests
Retry-After: 60
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1712000060
```

```python
# FastAPI with slowapi rate limiter
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter

@app.get("/api/v1/search")
@limiter.limit("10/minute")
async def search(request: Request, q: str):
    return {"results": []}
```

---

## Caching: ETag, Last-Modified, Cache-Control

### HTTP Conditional Request Flow

```
CLIENT                                    SERVER
  |                                          |
  |  GET /api/v1/posts/123                   |
  |----------------------------------------->|
  |                                          |
  |  200 OK                                  |
  |  ETag: "abc123"                          |
  |  Last-Modified: Mon, 01 Apr 2024 12:00:00 GMT
  |  Cache-Control: max-age=60, must-revalidate
  |<----------------------------------------|
  |                                          |
  |  [60 seconds pass, cache expired]        |
  |                                          |
  |  GET /api/v1/posts/123                   |
  |  If-None-Match: "abc123"                 |
  |  If-Modified-Since: Mon, 01 Apr 2024...  |
  |----------------------------------------->|
  |                                          |
  |  [Resource unchanged]                    |
  |                                          |
  |  304 Not Modified                        |
  |  (empty body — saves bandwidth!)         |
  |<----------------------------------------|
  |                                          |
  |  [Resource changed]                      |
  |                                          |
  |  200 OK                                  |
  |  ETag: "def456"   (new ETag)             |
  |  [new body]                              |
  |<----------------------------------------|
```

```python
import hashlib
from fastapi import Response
from fastapi.responses import JSONResponse

@app.get("/api/v1/posts/{post_id}")
async def get_post(
    post_id: int,
    request: Request,
    response: Response,
):
    post = db.get_post(post_id)
    if not post:
        raise HTTPException(404)

    # Generate ETag from content hash
    content = post.model_dump_json()
    etag = f'"{hashlib.md5(content.encode()).hexdigest()}"'

    # Check conditional request
    if_none_match = request.headers.get("If-None-Match")
    if if_none_match == etag:
        return Response(status_code=304)

    response.headers["ETag"] = etag
    response.headers["Cache-Control"] = "max-age=60, must-revalidate"
    response.headers["Last-Modified"] = post.updated_at.strftime(
        "%a, %d %b %Y %H:%M:%S GMT"
    )
    return post
```

### Cache-Control Directives

| Directive | Meaning |
|-----------|---------|
| `max-age=N` | Cache for N seconds |
| `no-cache` | Must revalidate before using cached copy |
| `no-store` | Never cache (sensitive data) |
| `private` | Only browser cache, not CDN/proxy |
| `public` | CDNs and proxies can cache |
| `must-revalidate` | Must revalidate when stale |
| `immutable` | Content will never change (use with hashed URLs) |

---

## OpenAPI / Swagger Spec

```yaml
# openapi.yaml
openapi: "3.1.0"
info:
  title: "Books API"
  version: "1.0.0"
  description: "A simple library management API"
  contact:
    name: "API Support"
    email: "api@example.com"

servers:
  - url: "https://api.example.com/v1"
    description: "Production"
  - url: "http://localhost:8000/v1"
    description: "Local development"

paths:
  /books:
    get:
      operationId: listBooks
      summary: "List all books"
      tags: [Books]
      parameters:
        - name: q
          in: query
          schema: { type: string }
          description: "Search query"
        - name: limit
          in: query
          schema: { type: integer, default: 20, maximum: 100 }
        - name: cursor
          in: query
          schema: { type: string }
          description: "Pagination cursor"
      responses:
        "200":
          description: "List of books"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/BookListResponse"
        "429":
          $ref: "#/components/responses/RateLimited"

    post:
      operationId: createBook
      summary: "Create a new book"
      tags: [Books]
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/CreateBookRequest"
      responses:
        "201":
          description: "Book created"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Book"
        "422":
          $ref: "#/components/responses/ValidationError"

  /books/{book_id}:
    get:
      operationId: getBook
      summary: "Get a book by ID"
      tags: [Books]
      parameters:
        - name: book_id
          in: path
          required: true
          schema: { type: integer }
      responses:
        "200":
          description: "Book details"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Book"
        "404":
          $ref: "#/components/responses/NotFound"

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  schemas:
    Book:
      type: object
      properties:
        id: { type: integer }
        title: { type: string }
        author: { type: string }
        isbn: { type: string }
        published_at: { type: string, format: date }
      required: [id, title, author]

    CreateBookRequest:
      type: object
      properties:
        title: { type: string, minLength: 1, maxLength: 200 }
        author: { type: string }
        isbn: { type: string, pattern: "^[0-9]{13}$" }
      required: [title, author]

    BookListResponse:
      type: object
      properties:
        data:
          type: array
          items:
            $ref: "#/components/schemas/Book"
        pagination:
          type: object
          properties:
            next_cursor: { type: string, nullable: true }
            has_more: { type: boolean }

  responses:
    NotFound:
      description: Resource not found
      content:
        application/problem+json:
          schema:
            $ref: "#/components/schemas/ProblemDetail"
    ValidationError:
      description: Validation failed
      content:
        application/problem+json:
          schema:
            $ref: "#/components/schemas/ProblemDetail"
    RateLimited:
      description: Rate limit exceeded
      headers:
        Retry-After:
          schema: { type: integer }
```

> FastAPI auto-generates OpenAPI spec from your code — visit `/docs` (Swagger UI) or `/redoc` for interactive documentation.

---

## Naming Conventions Cheatsheet

### URL Structure

```
# Collections: plural nouns
GET    /api/v1/users           # List users
POST   /api/v1/users           # Create user

# Single resource: plural noun + ID
GET    /api/v1/users/123       # Get user
PUT    /api/v1/users/123       # Replace user
PATCH  /api/v1/users/123       # Partial update
DELETE /api/v1/users/123       # Delete user

# Nested resources (max 2 levels deep)
GET    /api/v1/users/123/posts          # User's posts
POST   /api/v1/users/123/posts          # Create post for user
GET    /api/v1/users/123/posts/456      # Specific post of user

# Actions (when CRUD doesn't fit)
POST   /api/v1/users/123/activate       # Activate user
POST   /api/v1/orders/456/cancel        # Cancel order
POST   /api/v1/emails/send              # Send email
```

### HTTP Methods

| Method | Action | Idempotent | Safe |
|--------|--------|------------|------|
| GET | Read | Yes | Yes |
| POST | Create / Action | No | No |
| PUT | Replace (full update) | Yes | No |
| PATCH | Partial update | No* | No |
| DELETE | Delete | Yes | No |

*PATCH can be made idempotent with careful implementation

### Response Status Codes

| Status | When to Use |
|--------|-------------|
| 200 OK | Successful GET, PUT, PATCH |
| 201 Created | Successful POST that created a resource |
| 204 No Content | Successful DELETE (no body) |
| 400 Bad Request | Malformed request syntax |
| 401 Unauthorized | Not authenticated |
| 403 Forbidden | Authenticated but not authorized |
| 404 Not Found | Resource doesn't exist |
| 409 Conflict | State conflict (duplicate, version mismatch) |
| 422 Unprocessable Entity | Validation errors |
| 429 Too Many Requests | Rate limited |
| 500 Internal Server Error | Unhandled server error |

### Field Naming

```
# Use snake_case for JSON fields (most common in REST)
{ "user_id": 1, "created_at": "2024-01-01", "is_active": true }

# Dates: ISO 8601 format always
"created_at": "2024-04-01T10:30:00Z"       # UTC
"created_at": "2024-04-01T12:30:00+02:00"  # With timezone

# Boolean: use is_ or has_ prefix
"is_active": true
"has_subscription": false

# IDs: string or integer (string preferred for UUIDs)
"id": "550e8400-e29b-41d4-a716-446655440000"
```

---

## Next Steps
→ Explore `../GRAPHQL/01_GRAPHQL_FUNDAMENTALS.md` — GraphQL as an alternative to REST
