# 04 — GraphQL Auth & Security

## Authentication vs Authorization

```
Authentication: Who are you?         → JWT / session / API key
Authorization:  What can you access? → resolver-level checks, schema directives
```

GraphQL handles **neither** — both are your responsibility in resolvers.

---

## Authentication Patterns

### JWT in Context

The most common pattern: validate the token in the context builder (runs once per request), then make the user available to all resolvers.

```python
# main.py — context builder
import jwt
from fastapi import Request, HTTPException
from database import get_user_by_id

SECRET_KEY = "your-secret-key"  # use env var in production

async def get_context(request: Request) -> dict:
    """
    Context runs ONCE per request.
    Resolvers access context["user"] — no repeated token parsing.
    """
    user = None
    auth_header = request.headers.get("Authorization", "")

    if auth_header.startswith("Bearer "):
        token = auth_header[7:]
        try:
            payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
            user = await get_user_by_id(payload["sub"])
        except jwt.ExpiredSignatureError:
            raise HTTPException(status_code=401, detail="Token expired")
        except jwt.InvalidTokenError:
            raise HTTPException(status_code=401, detail="Invalid token")

    return {
        "user": user,         # None if unauthenticated
        "request": request,
        **get_loaders(),
    }
```

```python
# In a resolver — check authentication
@strawberry.field
def my_profile(self, info: Info) -> User:
    if not info.context["user"]:
        raise PermissionError("Authentication required")
    return info.context["user"]
```

### API Key Authentication

```python
async def get_context(request: Request) -> dict:
    user = None
    api_key = request.headers.get("X-API-Key") or request.query_params.get("api_key")

    if api_key:
        user = await get_user_by_api_key(api_key)
        if not user:
            raise HTTPException(status_code=401, detail="Invalid API key")

    return {"user": user, "request": request, **get_loaders()}
```

---

## Authorization Patterns

### Pattern 1: Inline Resolver Checks (Simple)

Best for small APIs. Authorization logic lives in each resolver.

```python
@strawberry.type
class Mutation:

    @strawberry.mutation
    async def delete_post(self, id: strawberry.ID, info: Info) -> bool:
        user = info.context["user"]
        if not user:
            raise PermissionError("Must be logged in")

        post = await get_post(str(id))
        if not post:
            raise ValueError("Post not found")

        # Owner check
        if post.author_id != user.id and user.role != "ADMIN":
            raise PermissionError("Can only delete your own posts")

        await delete_post(str(id))
        return True
```

### Pattern 2: Permission Helper Functions (Recommended)

Extract authorization logic into reusable helpers:

```python
# permissions.py
from strawberry.types import Info

def require_auth(info: Info):
    """Raises if user is not authenticated."""
    if not info.context["user"]:
        raise PermissionError("Authentication required")
    return info.context["user"]

def require_role(info: Info, role: str):
    """Raises if user doesn't have the required role."""
    user = require_auth(info)
    if user.role != role and user.role != "ADMIN":
        raise PermissionError(f"Requires {role} role")
    return user

def require_owner_or_admin(info: Info, resource_user_id: str):
    """Raises if user doesn't own the resource and isn't an admin."""
    user = require_auth(info)
    if user.id != resource_user_id and user.role != "ADMIN":
        raise PermissionError("Access denied")
    return user
```

```python
# In resolvers — clean and consistent
@strawberry.mutation
async def update_post(self, id: strawberry.ID, input: UpdatePostInput, info: Info) -> Post:
    post = await get_post(str(id))
    require_owner_or_admin(info, post.author_id)
    # ... do update
```

### Pattern 3: Schema Directives (Declarative Auth)

Define auth in the schema itself — resolvers stay clean.

```python
# auth_directive.py
import strawberry
from strawberry.schema_directives import SchemaDirectiveExtension
from strawberry.types import Info

@strawberry.schema_directive(locations=[strawberry.DirectiveLocation.FIELD_DEFINITION])
class IsAuthenticated:
    """Marks a field as requiring authentication."""
    pass

@strawberry.schema_directive(locations=[strawberry.DirectiveLocation.FIELD_DEFINITION])
class HasRole:
    """Marks a field as requiring a specific role."""
    role: str


class IsAuthenticatedExtension(SchemaDirectiveExtension):
    def resolve(self, next_, source, info: Info, **kwargs):
        if not info.context.get("user"):
            raise PermissionError("Authentication required")
        return next_(source, info, **kwargs)
```

```python
# In schema — auth is declared, not scattered in resolvers
@strawberry.type
class Query:
    public_posts: list[Post] = strawberry.field(resolver=get_public_posts)

    @strawberry.field(directives=[IsAuthenticated()])
    def my_posts(self, info: Info) -> list[Post]:
        return get_posts_by_user(info.context["user"].id)

    @strawberry.field(directives=[HasRole(role="ADMIN")])
    def admin_stats(self, info: Info) -> AdminStats:
        return get_admin_stats()
```

---

## Attack Prevention

### 1. Query Depth Limiting

Without depth limits, a client can craft recursive queries that hammer your resolvers:

```graphql
# Malicious — infinite nesting
query DeepNesting {
  user(id: "1") {
    friends {
      friends {
        friends {
          friends {  # ← goes N levels deep, runs N^depth queries
            name
          }
        }
      }
    }
  }
}
```

```python
# Strawberry — configure depth limit in schema
import strawberry
from strawberry.extensions import MaxTokensLimiter

schema = strawberry.Schema(
    query=Query,
    mutation=Mutation,
    extensions=[
        MaxTokensLimiter(max_token_count=1000),  # tokens in query
    ]
)
```

```python
# Using graphql-core directly for depth limiting
from graphql import build_schema, parse, validate
from graphql.validation import NoDeprecatedCustomRule

def validate_query_depth(query_string: str, max_depth: int = 7) -> list[str]:
    """Returns list of errors if depth exceeds max."""
    errors = []

    def check_depth(selection_set, current_depth):
        if current_depth > max_depth:
            errors.append(f"Query exceeds max depth of {max_depth}")
            return
        if selection_set:
            for selection in selection_set.selections:
                if hasattr(selection, 'selection_set'):
                    check_depth(selection.selection_set, current_depth + 1)

    ast = parse(query_string)
    for definition in ast.definitions:
        if hasattr(definition, 'selection_set'):
            check_depth(definition.selection_set, 1)

    return errors
```

### 2. Query Complexity Limiting

Each field gets a cost score. Reject queries above a threshold.

```python
from strawberry.extensions import QueryDepthLimiter, QueryComplexityLimiter

# Assign complexity to expensive fields
@strawberry.type
class Query:
    @strawberry.field(extensions=[QueryComplexityLimiter(complexity=10)])
    def expensive_report(self) -> Report:
        ...

    @strawberry.field(extensions=[QueryComplexityLimiter(complexity=1)])
    def user(self, id: strawberry.ID) -> User:
        ...

schema = strawberry.Schema(
    query=Query,
    extensions=[
        QueryDepthLimiter(max_depth=10),
        # Reject queries with total complexity > 100
    ]
)
```

Manual complexity calculation:

```python
def calculate_complexity(query_ast, schema, max_complexity=100):
    """
    Simple field-count complexity.
    Real implementations weight fields by cost.
    """
    complexity = [0]

    def visit_field(field):
        complexity[0] += 1
        # Lists cost more — multiply by estimated return count
        field_def = get_field_def(schema, field)
        if is_list_type(field_def.type):
            complexity[0] += 10  # assume list returns ~10 items

    traverse_query(query_ast, visit_field)

    if complexity[0] > max_complexity:
        raise ValueError(f"Query too complex: {complexity[0]} > {max_complexity}")
```

### 3. Disable Introspection in Production

```python
from strawberry.extensions import DisableIntrospectionExtension

production_schema = strawberry.Schema(
    query=Query,
    mutation=Mutation,
    extensions=[DisableIntrospectionExtension],
)
```

Or conditionally:

```python
import os
extensions = []
if os.getenv("ENV") == "production":
    extensions.append(DisableIntrospectionExtension)

schema = strawberry.Schema(query=Query, extensions=extensions)
```

### 4. Rate Limiting

GraphQL uses a single endpoint, so HTTP-level rate limiting applies to all queries equally. For per-operation rate limiting:

```python
import time
from collections import defaultdict
from strawberry.extensions import SchemaExtension

class RateLimitExtension(SchemaExtension):
    """Simple in-memory rate limiter. Use Redis in production."""

    _calls: dict[str, list[float]] = defaultdict(list)
    WINDOW = 60        # seconds
    MAX_CALLS = 100    # per window

    def on_executing_start(self):
        user = self.execution_context.context.get("user")
        key = user.id if user else self.execution_context.context["request"].client.host

        now = time.time()
        # Purge old entries
        self._calls[key] = [t for t in self._calls[key] if now - t < self.WINDOW]

        if len(self._calls[key]) >= self.MAX_CALLS:
            raise PermissionError(f"Rate limit exceeded: max {self.MAX_CALLS} requests per {self.WINDOW}s")

        self._calls[key].append(now)
```

### 5. Field-Level Authorization (Row Security)

```python
@strawberry.type
class User:
    id: strawberry.ID
    name: str
    email: str            # Everyone can see name
    phone: str | None     # Only the user themselves can see this

    @strawberry.field
    def phone(self, info: Info) -> str | None:
        current_user = info.context.get("user")
        # Only self or admin can see phone
        if not current_user:
            return None
        if current_user.id == self.id or current_user.role == "ADMIN":
            return self._phone
        return None
```

---

## CSRF Protection

GraphQL endpoints that accept cookies must protect against CSRF. Two approaches:

### Approach 1: Require custom header

```python
async def get_context(request: Request) -> dict:
    # CSRF protection: custom headers can't be set by cross-site forms
    if request.method == "POST":
        if not request.headers.get("X-Requested-With"):
            raise HTTPException(status_code=403, detail="CSRF protection: missing X-Requested-With header")
    ...
```

### Approach 2: Use tokens (not cookies) for auth

If you use `Authorization: Bearer <token>` in headers instead of cookies, CSRF is not a concern — cross-site requests cannot set custom headers.

---

## Security Checklist

```
Schema
  ☐ Introspection disabled in production
  ☐ Max query depth set (recommend: 7-10)
  ☐ Max query complexity set
  ☐ No sensitive data in field descriptions (they appear in introspection)

Authentication
  ☐ JWTs validated in context builder, not in each resolver
  ☐ Token expiry enforced
  ☐ Refresh token rotation implemented

Authorization
  ☐ Every mutation checks auth
  ☐ List queries filter by ownership (don't return all users' data)
  ☐ Field-level hiding for sensitive data

Transport
  ☐ HTTPS only in production
  ☐ CORS configured correctly (not *)
  ☐ Rate limiting on the /graphql endpoint

Input Validation
  ☐ Input types validate on enum boundaries
  ☐ String lengths bounded (prevent megabyte inputs)
  ☐ File upload size limits enforced
```

---

## Resources

| Resource | What it covers |
|----------|---------------|
| [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) | Complete security guide |
| [Strawberry Auth Docs](https://strawberry.rocks/docs/guides/authentication) | Strawberry-specific patterns |
| [How to GraphQL — Auth](https://www.howtographql.com/graphql-python/4-authentication/) | Tutorial walkthrough |
| [GraphQL Security — Apollo Blog](https://www.apollographql.com/blog/graphql-security-overview-and-attack-vectors) | Attack vectors and defenses |

---

## Next Steps
→ `05_PERFORMANCE_AND_CACHING.md` — DataLoader deep dive, persisted queries, CDN and response caching
