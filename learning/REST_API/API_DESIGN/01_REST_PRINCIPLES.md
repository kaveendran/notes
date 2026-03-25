# 01 — REST Principles & URL Design

## REST Constraints

1. **Client-Server** — UI and server are separated
2. **Stateless** — No session stored on server; each request is self-contained
3. **Cacheable** — Responses must define whether they can be cached
4. **Uniform Interface** — Consistent URL + HTTP method conventions
5. **Layered System** — Client doesn't know if talking to load balancer, cache, or app

---

## URL Design Rules

```
✅ GOOD                              ❌ BAD
/users                               /getUsers
/users/42                            /user?id=42
/users/42/posts                      /getUserPosts?userId=42
/users/42/posts/7                    /getPost?id=7&userId=42
/users/42/posts/7/comments           /user/42/getPostComments/7

POST /users                          GET /createUser
PUT  /users/42                       POST /updateUser/42
DELETE /users/42                     POST /deleteUser?id=42
```

**Rules:**
- Use **nouns**, not verbs (the HTTP method IS the verb)
- Use **plural** for collections: `/users`, `/posts`
- Use **lowercase** with hyphens: `/user-settings`, not `/userSettings`
- Nest resources max **2 levels** deep: `/users/42/posts` is fine, deeper = use query params

---

## HTTP Methods Semantics

| Method | Purpose | Idempotent | Safe |
|--------|---------|-----------|------|
| GET | Read resource | Yes | Yes |
| POST | Create resource | No | No |
| PUT | Full replace | Yes | No |
| PATCH | Partial update | No | No |
| DELETE | Delete resource | Yes | No |

**Idempotent** = Same result whether called 1 or N times

---

## Status Codes

```
2xx Success:
  200 OK              — GET, PUT, PATCH (with body)
  201 Created         — POST (new resource created)
  202 Accepted        — Async action accepted
  204 No Content      — DELETE, PUT/PATCH with no body

3xx Redirect:
  301 Moved Permanently
  302 Found (temporary redirect)
  304 Not Modified    — Caching (ETag match)

4xx Client Error:
  400 Bad Request     — Invalid input
  401 Unauthorized    — Not authenticated
  403 Forbidden       — Authenticated but not authorized
  404 Not Found
  405 Method Not Allowed
  409 Conflict        — Duplicate, version conflict
  410 Gone            — Permanently deleted
  422 Unprocessable   — Validation error (FastAPI default)
  429 Too Many Requests

5xx Server Error:
  500 Internal Server Error
  502 Bad Gateway     — Upstream error
  503 Service Unavailable
  504 Gateway Timeout
```

---

## Request/Response Patterns

```python
# Collection
GET /posts
{
  "items": [...],
  "total": 42,
  "page": 1,
  "size": 20
}

# Resource
GET /posts/1
{
  "id": 1,
  "title": "...",
  "author": {...},
  "created_at": "2024-01-15T10:30:00Z"  # ISO 8601 always!
}

# Created
POST /posts  → 201
Location: /posts/42   # Header pointing to new resource
{
  "id": 42,
  "title": "..."
}

# Deleted
DELETE /posts/42  → 204 No Content
(empty body)

# Error
{
  "error_code": "VALIDATION_ERROR",
  "message": "...",
  "errors": [{"field": "email", "message": "invalid email"}]
}
```

---

## Non-CRUD Actions

For actions that don't fit CRUD:

```
POST /users/42/activate          → Activate user
POST /orders/7/cancel            → Cancel order
POST /posts/5/publish            → Publish post
POST /payments/process           → Process payment
POST /emails/send                → Send email
POST /auth/login                 → Login
POST /auth/logout                → Logout
POST /auth/refresh               → Refresh token
GET  /users/42/export            → Export user data
POST /import/csv                 → Import from CSV
```

---

## Next Steps
→ `02_VERSIONING.md` — API versioning strategies
