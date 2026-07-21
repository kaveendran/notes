# 03 — Advanced GraphQL Patterns

## Cursor-Based Pagination (Relay Spec)

Offset pagination breaks when data changes during traversal. Cursor pagination uses an opaque pointer to a position in the result set.

### Why Offset Fails

```
Page 1: SELECT * FROM posts ORDER BY created_at DESC LIMIT 10 OFFSET 0
→ returns posts 1-10

# A new post is inserted at the top

Page 2: SELECT * FROM posts ORDER BY created_at DESC LIMIT 10 OFFSET 10
→ returns posts 11-20 (but post 1 has shifted — you see post 10 twice)
```

### Relay Connection Spec

```graphql
type PostEdge {
  node: Post!
  cursor: String!    # opaque base64 token — encodes position
}

type PageInfo {
  hasNextPage: Boolean!
  hasPreviousPage: Boolean!
  startCursor: String      # cursor of first edge
  endCursor: String        # cursor of last edge
}

type PostConnection {
  edges: [PostEdge!]!
  pageInfo: PageInfo!
  totalCount: Int!
}

type Query {
  posts(
    first: Int          # forward pagination: take N after cursor
    after: String       # forward pagination: start cursor
    last: Int           # backward pagination: take N before cursor
    before: String      # backward pagination: start cursor
    filter: PostFilter
  ): PostConnection!
}
```

### Implementing Cursor Pagination in Python

```python
import base64
from dataclasses import dataclass

def encode_cursor(post_id: str, created_at: str) -> str:
    """Cursor encodes position — opaque to the client."""
    raw = f"{created_at}:{post_id}"
    return base64.b64encode(raw.encode()).decode()

def decode_cursor(cursor: str) -> tuple[str, str]:
    raw = base64.b64decode(cursor.encode()).decode()
    created_at, post_id = raw.split(":", 1)
    return created_at, post_id

def paginate_posts(
    first: int = 10,
    after: str | None = None,
    filter_status: str | None = None,
    db_session,
) -> PostConnection:
    query = db_session.query(PostModel).order_by(PostModel.created_at.desc())

    if filter_status:
        query = query.filter(PostModel.status == filter_status)

    if after:
        after_created_at, after_id = decode_cursor(after)
        # Use keyset pagination: rows after the cursor position
        query = query.filter(
            (PostModel.created_at < after_created_at) |
            ((PostModel.created_at == after_created_at) & (PostModel.id < after_id))
        )

    # Fetch one extra to determine hasNextPage
    rows = query.limit(first + 1).all()
    has_next = len(rows) > first
    rows = rows[:first]

    edges = [
        PostEdge(
            node=post_from_db(row),
            cursor=encode_cursor(row.id, str(row.created_at))
        )
        for row in rows
    ]

    return PostConnection(
        edges=edges,
        page_info=PageInfo(
            has_next_page=has_next,
            has_previous_page=after is not None,
            start_cursor=edges[0].cursor if edges else None,
            end_cursor=edges[-1].cursor if edges else None,
        ),
        total_count=query.count(),
    )
```

### Client Usage

```graphql
# First page
query GetPosts {
  posts(first: 10) {
    edges {
      cursor
      node {
        id
        title
        createdAt
      }
    }
    pageInfo {
      hasNextPage
      endCursor
    }
    totalCount
  }
}

# Next page — pass endCursor from previous response
query GetMorePosts($after: String!) {
  posts(first: 10, after: $after) {
    edges {
      node { id title }
    }
    pageInfo {
      hasNextPage
      endCursor
    }
  }
}
```

---

## Fragments

Fragments prevent repetition in queries — define a selection set once, reuse everywhere.

### Inline Fragments

Used for union/interface type discrimination:

```graphql
query Search($q: String!) {
  search(query: $q) {
    ... on Post {
      title
      content
    }
    ... on User {
      name
      email
    }
  }
}
```

### Named Fragments

Define once, use in multiple queries:

```graphql
fragment PostFields on Post {
  id
  title
  createdAt
  author {
    name
    avatarUrl
  }
}

fragment PostWithContent on Post {
  ...PostFields          # spread named fragment
  content
  tags
}

query GetPost($id: ID!) {
  post(id: $id) {
    ...PostWithContent
  }
}

query GetPosts {
  posts(first: 10) {
    edges {
      node {
        ...PostFields    # reuse same fragment
      }
    }
  }
}
```

> Fragment co-location: define fragments next to the component that uses them. Apollo Client and Relay enforce this pattern — each component declares exactly what data it needs.

---

## Directives

Directives modify how fields are executed or returned.

### Built-in Directives

```graphql
query GetPost($id: ID!, $withContent: Boolean!, $skipAuthor: Boolean!) {
  post(id: $id) {
    title
    content @include(if: $withContent)   # only include if true
    author @skip(if: $skipAuthor) {       # skip if true
      name
    }
  }
}
```

### Custom Server-Side Directives

```python
# Strawberry example: @deprecated directive (built-in)
@strawberry.type
class User:
    id: strawberry.ID
    email: str
    username: str = strawberry.field(
        deprecation_reason="Use email instead. Will be removed in v3."
    )
```

### Schema Directives Use Cases

```graphql
# Auth directive — enforce on specific fields
type Query {
  publicPosts: [Post!]!
  adminDashboard: Dashboard! @auth(requires: ADMIN)
  myProfile: User! @auth(requires: USER)
}

# Rate limit directive
type Query {
  expensiveReport: Report! @rateLimit(max: 5, window: "1m")
}

# Cache directive
type Query {
  productCatalog: [Product!]! @cacheControl(maxAge: 3600)
}
```

---

## Custom Scalars

When the built-in 5 scalar types aren't enough.

### Common Custom Scalars

```graphql
scalar DateTime     # ISO 8601 string: "2024-01-15T10:30:00Z"
scalar Date         # Date only: "2024-01-15"
scalar JSON         # Arbitrary JSON value
scalar URL          # Validated URL string
scalar EmailAddress # Validated email
scalar UUID         # UUID string
scalar Upload       # File upload (multipart)
scalar BigInt       # Integers beyond 32-bit
```

### Implementing in Strawberry

```python
import strawberry
from datetime import datetime, date
from strawberry.scalars import JSON

# DateTime is built into Strawberry — just import and use
from strawberry import scalar

# Custom URL scalar with validation
from typing import NewType
from urllib.parse import urlparse

URLString = strawberry.scalar(
    NewType("URL", str),
    description="A valid URL string",
    serialize=lambda v: str(v),
    parse_value=lambda v: _validate_url(v),
    parse_literal=lambda ast, **kwargs: _validate_url(ast.value),
)

def _validate_url(value: str) -> str:
    result = urlparse(value)
    if not all([result.scheme, result.netloc]):
        raise ValueError(f"Invalid URL: {value}")
    return value


@strawberry.type
class Article:
    id: strawberry.ID
    title: str
    published_at: datetime       # DateTime scalar — auto-handled
    source_url: URLString        # Custom URL scalar
    metadata: JSON               # Arbitrary JSON
```

---

## Query Variables and Aliases

### Variables

Always use variables for dynamic values — never interpolate strings into queries.

```graphql
# Wrong — string interpolation (injection risk, no type checking)
query {
  user(id: "USER_ID_HERE") {
    name
  }
}

# Right — variables
query GetUser($id: ID!) {
  user(id: $id) {
    name
  }
}
# Send as: { "variables": { "id": "123" } }
```

### Aliases

Fetch the same field multiple times with different arguments:

```graphql
query CompareBooks {
  book1: book(id: "book_1") {
    title
    averageRating
  }
  book2: book(id: "book_2") {
    title
    averageRating
  }
}
```

```json
{
  "data": {
    "book1": { "title": "1984", "averageRating": 4.5 },
    "book2": { "title": "Animal Farm", "averageRating": 4.2 }
  }
}
```

---

## Schema Design Best Practices

### Nullability Strategy

```graphql
# Avoid making everything non-nullable
type Post {
  id: ID!           # Always has an ID — non-nullable is correct
  title: String!    # Always has a title — non-nullable is correct
  content: String!  # Has content — non-nullable is correct

  # These CAN be null — make them nullable
  publishedAt: DateTime      # null if draft
  deletedAt: DateTime        # null if not deleted
  featuredImage: String      # null if no image

  # Avoid [Type!]! when the list might be empty — [Type!]! is fine for empty lists
  # Only use ! on the list element when null elements make no sense
  tags: [String!]!           # List always exists, elements always strings
  comments: [Comment!]!      # List always exists (can be empty)
  editor: User               # nullable — post might not have an editor
}
```

> The GraphQL spec says: make fields nullable by default unless you can guarantee they will never be null. If a resolver throws and a non-nullable field can't be resolved, GraphQL nulls out the entire parent object — this can cascade up and wipe out your `data` field entirely.

### ID vs Database IDs

```graphql
# Use opaque IDs — clients shouldn't construct them
type Post {
  id: ID!   # This is "post_abc123", not "123"
}

# Expose database integer separately if needed for display
type Post {
  id: ID!          # opaque global ID for GraphQL
  postNumber: Int! # human-readable sequential number
}
```

### Mutations Return the Modified Object

```graphql
# Wrong — returns nothing useful
type Mutation {
  deletePost(id: ID!): Boolean!
  updatePost(id: ID!, title: String!): Boolean!
}

# Right — return the affected object (or a result union)
type Mutation {
  deletePost(id: ID!): DeletePostResult!
  updatePost(id: ID!, input: UpdatePostInput!): UpdatePostResult!
}

union DeletePostResult = DeletedPost | NotFoundError | UnauthorizedError
union UpdatePostResult = Post | NotFoundError | ValidationError | UnauthorizedError
```

### Input Type Naming Convention

```graphql
# Always suffix with Input
input CreatePostInput { ... }
input UpdatePostInput { ... }
input DeletePostInput { ... }
input PostFilterInput { ... }
```

---

## Schema Evolution and Deprecation

GraphQL avoids versioning through careful evolution:

```graphql
type User {
  id: ID!
  email: String!

  # Deprecated field — still works, but clients should migrate
  username: String @deprecated(reason: "Use `displayName` instead. Removed in schema v3.")

  # New field replacing it
  displayName: String!
}

type Query {
  # Deprecated query
  getUser(id: ID!): User @deprecated(reason: "Use `user(id:)` instead.")

  # New query
  user(id: ID!): User
}
```

```python
# Strawberry deprecation
@strawberry.type
class User:
    id: strawberry.ID
    email: str
    username: str = strawberry.field(
        deprecation_reason="Use displayName instead. Removed in schema v3."
    )
    display_name: str
```

> Never remove a field without deprecating it first. Give clients at least one release cycle to migrate. Use schema registry tooling (Apollo Studio, Hive) to track field usage before removing deprecated fields.

---

## Key Takeaways

> Cursor pagination is always safer than offset pagination for production APIs — it doesn't skip or duplicate items when data changes.

> Use named fragments co-located with the components that need the data. This prevents over-fetching at the query level and makes data requirements explicit.

> Make fields nullable unless you're certain they will always have a value. A nullable field that fails returns null; a non-nullable field that fails can bubble up and nullify the entire response.

> Never remove fields without a deprecation period. GraphQL's `@deprecated` directive is your schema versioning tool.

---

## Resources

| Resource | What it covers |
|----------|---------------|
| [GraphQL Cursor Connections Spec](https://relay.dev/graphql/connections.htm) | Official Relay pagination spec |
| [GraphQL Best Practices](https://graphql.org/learn/best-practices/) | Official nullability and pagination guidance |
| [Principled GraphQL](https://principledgraphql.com/) | Apollo's 10 principles for production GraphQL |
| [GraphQL Schema Design Guide](https://www.apollographql.com/blog/graphql-schema-design-building-evolvable-schemas) | Schema evolution patterns |

---

## Next Steps
→ `04_AUTH_AND_SECURITY.md` — Authentication, authorization patterns, and attack prevention
