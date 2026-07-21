# 01 — GraphQL Fundamentals

## What Problem Does GraphQL Solve?

### Problem 1: Over-fetching

With REST, the endpoint returns everything even if you only need a few fields.

```
GET /api/v1/users/123
→ {
    "id": 123,
    "email": "alice@example.com",
    "name": "Alice",
    "avatar_url": "...",
    "bio": "...",          # Not needed
    "created_at": "...",   # Not needed
    "address": {...},      # Not needed
    "preferences": {...},  # Not needed
    "subscription": {...}  # Not needed
  }
```

Your mobile screen only needed `name` and `avatar_url`. You received and parsed all of it.

### Problem 2: Under-fetching (N+1 Roundtrips)

To render a blog post with author info and comments:

```
GET /api/v1/posts/456           # 1st request — get post
GET /api/v1/users/123           # 2nd request — get author
GET /api/v1/posts/456/comments  # 3rd request — get comments
GET /api/v1/users/7             # 4th request — get comment author 1
GET /api/v1/users/15            # 5th request — get comment author 2
GET /api/v1/users/22            # 6th request — get comment author 3
```

6 network roundtrips to render one page.

### GraphQL Solution

```graphql
query GetPostPage($postId: ID!) {
  post(id: $postId) {
    title
    content
    author {
      name
      avatarUrl
    }
    comments {
      text
      author {
        name
      }
    }
  }
}
```

One request. Get exactly what you asked for.

---

## REST vs GraphQL

| Aspect | REST | GraphQL |
|--------|------|---------|
| **Endpoint count** | Many (`/users`, `/posts`, `/comments`) | One (`/graphql`) |
| **Response shape** | Fixed by server | Defined by client query |
| **Over-fetching** | Common | Eliminated |
| **Under-fetching** | Common (N+1 roundtrips) | Eliminated |
| **Versioning** | URL path (`/v1/`, `/v2/`) | Schema evolution with deprecation |
| **Type safety** | Optional (OpenAPI) | Built-in (schema is the contract) |
| **Caching** | HTTP caching (ETag, Cache-Control) | More complex (POST requests, persisted queries) |
| **Learning curve** | Low | Medium |
| **Tooling** | Mature (curl, Postman, etc.) | Good (GraphiQL, Apollo Studio) |
| **File uploads** | Native multipart | Requires spec extension |
| **Real-time** | SSE / WebSockets (separate) | Subscriptions built-in |
| **Best for** | Public APIs, simple CRUD, file handling | Complex clients, mobile apps, rapid iteration |

> GraphQL doesn't replace REST everywhere. Use REST for public APIs, file uploads, simple CRUD. Use GraphQL when clients have diverse data needs or you have a complex object graph.

---

## GraphQL Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                          CLIENTS                              │
│                                                               │
│   ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│   │  React SPA  │  │ Mobile App  │  │  Another Microservice│ │
│   └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘ │
└──────────┼────────────────┼─────────────────────┼────────────┘
           │                │                     │
           │   GraphQL queries / mutations         │
           └────────────────┴──────────────────────┘
                                   │
                                   ▼
                    ┌──────────────────────────┐
                    │     GRAPHQL SERVER        │
                    │                           │
                    │  Schema + Type System     │
                    │  Query Parser             │
                    │  Query Validator          │
                    │  Execution Engine         │
                    │  Resolver Functions       │
                    └───────────┬───────────────┘
                                │
           ┌────────────────────┼──────────────────────┐
           │                    │                      │
           ▼                    ▼                      ▼
   ┌──────────────┐    ┌──────────────┐      ┌──────────────────┐
   │  PostgreSQL  │    │  Redis Cache │      │  External REST   │
   │  (primary DB)│    │              │      │  API (payments,  │
   └──────────────┘    └──────────────┘      │  shipping, etc.) │
                                             └──────────────────┘
```

---

## Core Concepts

### Schema

The schema is the contract between client and server. It defines all types and available operations.

```graphql
# The schema tells clients:
# - What data exists
# - What queries are available
# - What mutations exist
# - What fields each type has
# - What types each field returns

schema {
  query: Query          # Read operations
  mutation: Mutation    # Write operations
  subscription: Subscription  # Real-time operations
}
```

### Query

A read operation (like GET in REST).

```graphql
# Client sends:
query {
  user(id: "123") {
    name
    email
  }
}

# Server responds:
{
  "data": {
    "user": {
      "name": "Alice",
      "email": "alice@example.com"
    }
  }
}
```

### Mutation

A write operation (like POST/PUT/DELETE in REST).

```graphql
mutation CreatePost($input: CreatePostInput!) {
  createPost(input: $input) {
    id
    title
    createdAt
  }
}
```

### Subscription

Real-time updates over WebSocket.

```graphql
subscription OnNewMessage($chatId: ID!) {
  messageAdded(chatId: $chatId) {
    id
    text
    author {
      name
    }
  }
}
```

---

## Type System

### Scalar Types

Built-in primitive types:

| Scalar | Description | Example |
|--------|-------------|---------|
| `Int` | 32-bit integer | `42` |
| `Float` | Double-precision float | `3.14` |
| `String` | UTF-8 string | `"hello"` |
| `Boolean` | True or false | `true` |
| `ID` | Unique identifier (serialized as string) | `"123"` |

Custom scalars (common additions):
```graphql
scalar DateTime    # ISO 8601 date-time strings
scalar JSON        # Arbitrary JSON object
scalar Upload      # File upload (via spec)
```

### Object Types

The main building block — a named type with fields.

```graphql
type User {
  id: ID!              # ! means non-nullable (required)
  email: String!
  name: String!
  bio: String          # nullable — can return null
  createdAt: DateTime!
  posts: [Post!]!      # List of non-nullable Posts, list itself non-nullable
  role: Role!
}
```

### Enum Types

```graphql
enum Role {
  ADMIN
  EDITOR
  VIEWER
}

enum PostStatus {
  DRAFT
  PUBLISHED
  ARCHIVED
}
```

### Interface Types

Abstract type — objects implementing it must include all its fields.

```graphql
interface Node {
  id: ID!
}

interface Timestamped {
  createdAt: DateTime!
  updatedAt: DateTime!
}

type Post implements Node & Timestamped {
  id: ID!
  createdAt: DateTime!
  updatedAt: DateTime!
  title: String!
  content: String!
}
```

### Union Types

A field that can return one of several unrelated types.

```graphql
union SearchResult = Post | User | Comment

type Query {
  search(query: String!): [SearchResult!]!
}
```

Client must use inline fragments:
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
    ... on Comment {
      text
    }
  }
}
```

### Input Types

Objects used as mutation/query arguments (cannot be output types).

```graphql
input CreatePostInput {
  title: String!
  content: String!
  status: PostStatus = DRAFT   # Default value
  tags: [String!]
}

type Mutation {
  createPost(input: CreatePostInput!): Post!
}
```

---

## Schema Definition Language (SDL) — Full Example

```graphql
scalar DateTime

# ─── Enums ────────────────────────────────────────────────────
enum Role {
  ADMIN
  USER
}

enum PostStatus {
  DRAFT
  PUBLISHED
  ARCHIVED
}

# ─── Interfaces ───────────────────────────────────────────────
interface Node {
  id: ID!
}

# ─── Object Types ─────────────────────────────────────────────
type User implements Node {
  id: ID!
  email: String!
  name: String!
  role: Role!
  posts(limit: Int = 10, offset: Int = 0): [Post!]!
  createdAt: DateTime!
}

type Post implements Node {
  id: ID!
  title: String!
  content: String!
  status: PostStatus!
  author: User!
  comments: [Comment!]!
  tags: [String!]!
  createdAt: DateTime!
  updatedAt: DateTime!
}

type Comment implements Node {
  id: ID!
  text: String!
  author: User!
  post: Post!
  createdAt: DateTime!
}

# ─── Input Types ──────────────────────────────────────────────
input CreatePostInput {
  title: String!
  content: String!
  tags: [String!] = []
  status: PostStatus = DRAFT
}

input UpdatePostInput {
  title: String
  content: String
  status: PostStatus
}

# ─── Pagination ───────────────────────────────────────────────
type PageInfo {
  hasNextPage: Boolean!
  hasPreviousPage: Boolean!
  startCursor: String
  endCursor: String
}

type PostEdge {
  node: Post!
  cursor: String!
}

type PostConnection {
  edges: [PostEdge!]!
  pageInfo: PageInfo!
  totalCount: Int!
}

# ─── Root Types ───────────────────────────────────────────────
type Query {
  # Single resource
  user(id: ID!): User
  post(id: ID!): Post

  # Lists with pagination
  posts(
    first: Int
    after: String
    status: PostStatus
  ): PostConnection!

  # Search
  searchPosts(query: String!): [Post!]!

  # Current user
  me: User
}

type Mutation {
  createPost(input: CreatePostInput!): Post!
  updatePost(id: ID!, input: UpdatePostInput!): Post!
  deletePost(id: ID!): Boolean!
  addComment(postId: ID!, text: String!): Comment!
}

type Subscription {
  postPublished: Post!
  commentAdded(postId: ID!): Comment!
}
```

---

## Resolvers

A resolver is a function that returns the data for a specific field in your schema. Every field in GraphQL ultimately has a resolver.

```
Query.user(id: "123")   →  resolver fetches user from DB
User.posts              →  resolver fetches posts for that user
Post.author             →  resolver fetches author for each post
```

### Resolver Signature

```python
def resolver(parent, info, **kwargs):
    # parent: the resolved value of the parent field
    # info: context — db session, current user, dataloaders
    # kwargs: arguments passed to this field in the query
```

### Resolver Chain

```
Query.post(id: "1")
  │
  └─→ resolves to: Post { id: "1", title: "...", authorId: "5" }
        │
        ├─→ Post.title  → trivial: returns post.title (auto-resolved)
        │
        └─→ Post.author
              │
              └─→ resolves to: User { id: "5", name: "Alice" }
                    │
                    └─→ User.name → trivial: returns user.name
```

---

## The N+1 Problem

Without optimization, nested resolvers cause N+1 database queries:

```
# Query: fetch 10 posts with their authors
query {
  posts(first: 10) {
    title
    author {    # ← This triggers a DB query FOR EACH post
      name
    }
  }
}
```

```
SQL:  SELECT * FROM posts LIMIT 10              # 1 query
SQL:  SELECT * FROM users WHERE id = 1          # 1 query per post
SQL:  SELECT * FROM users WHERE id = 2
SQL:  SELECT * FROM users WHERE id = 3
... (10 more queries!)
```

Total: 11 queries for 10 posts. With 100 posts: 101 queries.

### Solution: DataLoader (Batching)

DataLoader collects all IDs requested during a single tick, then fetches them in one batch:

```
10 posts → 10 requests for User(id=1), User(id=2), ... User(id=10)
DataLoader batches → SELECT * FROM users WHERE id IN (1,2,3,...,10)
```

Total: 2 queries regardless of how many posts.

---

## GraphQL Execution Engine

How a query gets resolved step by step:

```
1. CLIENT SENDS QUERY
   ┌────────────────────────────────┐
   │ query {                        │
   │   post(id: "1") {              │
   │     title                      │
   │     author { name }            │
   │   }                            │
   │ }                              │
   └────────────────────────────────┘
           │
           ▼
2. PARSE → Abstract Syntax Tree (AST)
   OperationDefinition
     SelectionSet
       Field: post
         Arguments: id="1"
         SelectionSet
           Field: title
           Field: author
             SelectionSet
               Field: name
           │
           ▼
3. VALIDATE against schema
   - Does field "post" exist on Query type?
   - Does field "author" exist on Post type?
   - Do argument types match?
   - Are non-nullable fields handled?
           │
           ▼
4. EXECUTE
   - Call Query.post resolver with id="1"
   - Resolver returns Post object
   - Traverse selection set:
     - Call Post.title resolver (or auto-resolve from object)
     - Call Post.author resolver → returns User object
       - Call User.name resolver (or auto-resolve)
           │
           ▼
5. COERCE & RETURN
   {
     "data": {
       "post": {
         "title": "Hello World",
         "author": { "name": "Alice" }
       }
     }
   }
```

---

## Introspection

GraphQL servers expose their own schema via introspection queries. This is how tools like GraphiQL and Apollo Studio work — they query the schema itself.

```graphql
# List all types
{
  __schema {
    types {
      name
      kind
      description
    }
  }
}

# Inspect a specific type
{
  __type(name: "Post") {
    name
    fields {
      name
      type {
        name
        kind
      }
      description
    }
  }
}

# Check available queries
{
  __schema {
    queryType {
      fields {
        name
        description
        args {
          name
          type { name }
        }
      }
    }
  }
}
```

> In production, consider disabling introspection to hide your schema from potential attackers. But keep it enabled in development — it powers your tooling.

---

## Key Takeaways

> GraphQL is not a database query language — it's an API query language. Resolvers decide how data is fetched; GraphQL handles the selection and assembly.

> The schema is the single source of truth. Frontend and backend teams can agree on the schema first, then develop in parallel.

> DataLoaders are mandatory for production GraphQL — without them, you'll hammer your database with N+1 queries.

> GraphQL is not always better than REST. For public APIs where caching is critical, REST is often simpler and more performant.

---

## Next Steps
→ `02_PROJECT_GRAPHQL_STRAWBERRY.md` — Build a full GraphQL API with Python/FastAPI
