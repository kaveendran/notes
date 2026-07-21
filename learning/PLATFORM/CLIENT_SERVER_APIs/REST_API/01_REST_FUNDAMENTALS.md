# 01 — REST Fundamentals

Parent: [[../00_INDEX]]

---

## What REST Is (and Isn't)

REST = **Representational State Transfer**

REST is **not a protocol**. It's not a spec you download and implement. It's an **architectural style** — a set of constraints that, when followed, produce systems with desirable properties (scalability, simplicity, evolvability).

Roy Fielding defined REST in his 2000 PhD dissertation by describing the constraints that made the web scale. The web is the largest distributed system in history — REST is the architectural style that made it work.

> "REST is a set of constraints applied to the web's architecture. If your API satisfies those constraints, it's RESTful. If it doesn't, it's just HTTP with JSON."

Practically: REST tells you how to use HTTP well. Most APIs called "REST APIs" are actually REST-ish — they use HTTP + JSON without following all constraints.

---

## The 6 REST Constraints

### 1. Client-Server

The client and server are separate concerns. The client handles the UI; the server handles data storage. They communicate only through a well-defined interface.

**Why it matters:** Client and server can evolve independently. You can rewrite your iOS app without touching the backend. You can migrate your database without touching the frontend.

### 2. Stateless

Every request must contain all information needed to process it. The server holds no session state between requests.

```
# Stateful (NOT REST):
Request 1: POST /login        → server creates session, stores user in memory
Request 2: GET /profile       → server looks up session, finds user

# Stateless (REST):
Request 1: POST /auth/token   → server returns a JWT
Request 2: GET /profile       Authorization: Bearer eyJhb...
                              → server reads user from the JWT itself, no lookup needed
```

**Why it matters:** Any server instance can handle any request. You can add/remove instances freely. No session affinity needed.

### 3. Cacheable

Responses must declare themselves as cacheable or non-cacheable. Clients, proxies, and CDNs can cache cacheable responses.

```http
# Cacheable — can be stored and reused
Cache-Control: max-age=3600, public

# Not cacheable — always go to origin
Cache-Control: no-store

# Conditional — revalidate before using
Cache-Control: no-cache
ETag: "abc123"
```

**Why it matters:** Caching eliminates redundant requests, reduces server load, and improves latency.

### 4. Uniform Interface

This is the defining constraint of REST. It has 4 sub-constraints:

**4a. Identification of resources:** Resources are identified by URIs.
```
/users/42          ← the user with ID 42
/users/42/orders   ← that user's orders
/products/iPhone   ← a product identified by slug
```

**4b. Manipulation through representations:** Clients interact with resources via representations (JSON, XML). The representation is not the resource — it's a snapshot of its state at a point in time.

**4c. Self-descriptive messages:** Each message contains enough information to describe how to process it.
```http
Content-Type: application/json   ← tells the receiver how to parse the body
Authorization: Bearer eyJhb...   ← tells the server who is asking
```

**4d. HATEOAS:** (covered below)

### 5. Layered System

The client can't tell if it's talking directly to the server or through intermediaries (load balancers, caches, gateways). Each layer only sees the adjacent layer.

```
Client → CDN → Load Balancer → API Gateway → App Server → Database
         ↑ (client doesn't know these exist — just hits an IP)
```

**Why it matters:** Enables proxies, CDNs, and gateways transparently. Security layers can be added without changing client or server code.

### 6. Code on Demand (optional)

Servers can extend client functionality by sending executable code. The classic example is JavaScript — the server sends JS and the browser executes it.

This is the only optional constraint. Most "REST APIs" don't use it (they serve JSON, not code). It's relevant for things like analytics scripts, plugin systems, or configurable client behavior.

---

## REST vs SOAP vs RPC

| Dimension | REST | SOAP | JSON-RPC / gRPC |
|-----------|------|------|----------------|
| Type | Architectural style | Protocol | Protocol |
| Transport | HTTP | HTTP, SMTP, TCP | HTTP/2 (gRPC), HTTP (JSON-RPC) |
| Data format | JSON (common), XML, anything | XML only | JSON (JSON-RPC), Protobuf (gRPC) |
| Interface description | OpenAPI (optional) | WSDL (required) | .proto file (gRPC), none (JSON-RPC) |
| Operations | HTTP methods (GET, POST, etc.) | Operations defined in WSDL | Methods named explicitly |
| Error handling | HTTP status codes | SOAP Fault element | Error object in response |
| Caching | Native (HTTP headers) | Hard | Hard |
| Type safety | No (unless OpenAPI codegen) | Yes (via WSDL) | Yes (Protobuf for gRPC) |
| Learning curve | Low | High | Medium |
| Performance | Good | Verbose XML overhead | gRPC: excellent (binary, streaming) |
| Browser support | Native | Needs library | gRPC: needs grpc-web proxy |
| Best for | Public APIs, mobile, web | Enterprise, legacy systems, financial | Internal microservices, streaming |

> SOAP is legacy but you'll encounter it in enterprise systems (banks, insurance). gRPC is excellent for internal service-to-service communication when you control both sides.

---

## Resource Design: Nouns, Not Verbs

REST uses HTTP methods to express actions. The URI names the thing (noun), the method names the action (verb).

**Wrong (RPC-style):**
```
POST /createUser
POST /getUser?id=42
POST /deleteUser
POST /updateUserEmail
```

**Right (REST-style):**
```
POST   /users           ← create a user
GET    /users/42        ← get user 42
DELETE /users/42        ← delete user 42
PATCH  /users/42        ← update user 42 (email, name, etc.)
```

**Resource naming conventions:**

| Rule | Wrong | Right |
|------|-------|-------|
| Plural nouns for collections | `/user` | `/users` |
| Lowercase | `/Users` | `/users` |
| Hyphens not underscores | `/user_profiles` | `/user-profiles` |
| No file extensions | `/users.json` | `/users` (use Accept header) |
| Hierarchy for relationships | `/get-user-orders?user=42` | `/users/42/orders` |
| No trailing slash | `/users/` | `/users` |
| Verbs only for actions (if needed) | `/orders/42/cancel` is OK | `PATCH /orders/42 {"status":"cancelled"}` is better |

### URL structure examples

```
# Collections
GET    /tasks              → list all tasks
POST   /tasks              → create a task

# Individual resources
GET    /tasks/42           → get task 42
PUT    /tasks/42           → replace task 42 entirely
PATCH  /tasks/42           → update task 42 partially
DELETE /tasks/42           → delete task 42

# Sub-resources (nested resources)
GET    /users/7/tasks      → all tasks belonging to user 7
POST   /users/7/tasks      → create a task for user 7
GET    /users/7/tasks/42   → task 42 of user 7

# Filtering, sorting, pagination (query params — not path)
GET    /tasks?status=open
GET    /tasks?sort=due_date&order=asc
GET    /tasks?page=2&per_page=20
GET    /tasks?status=open&assigned_to=7&sort=priority

# Actions that don't map cleanly to CRUD (acceptable to use verbs)
POST   /tasks/42/complete  → mark as complete (alternative to PATCH)
POST   /auth/refresh       → refresh a token (not a resource)
POST   /emails/send        → trigger email send
```

---

## HATEOAS

**Hypermedia As The Engine Of Application State**

The most misunderstood and underimplemented REST constraint.

The idea: API responses include links to related actions/resources. The client doesn't hardcode URLs — it discovers them from the responses, just like a browser discovers links by reading HTML.

### Without HATEOAS
Client knows upfront: "to get a task, do `GET /tasks/{id}`". This is hardcoded client knowledge. If you change the URL, all clients break.

### With HATEOAS

```json
{
  "id": 42,
  "title": "Buy milk",
  "status": "open",
  "_links": {
    "self": {
      "href": "/tasks/42",
      "method": "GET"
    },
    "complete": {
      "href": "/tasks/42/complete",
      "method": "POST"
    },
    "delete": {
      "href": "/tasks/42",
      "method": "DELETE"
    },
    "owner": {
      "href": "/users/7",
      "method": "GET"
    },
    "collection": {
      "href": "/tasks",
      "method": "GET"
    }
  }
}
```

Collection response with pagination links:
```json
{
  "data": [
    {"id": 1, "title": "Task 1"},
    {"id": 2, "title": "Task 2"}
  ],
  "pagination": {
    "total": 47,
    "page": 1,
    "per_page": 20
  },
  "_links": {
    "self":  {"href": "/tasks?page=1"},
    "next":  {"href": "/tasks?page=2"},
    "last":  {"href": "/tasks?page=3"}
  }
}
```

> In practice: most APIs implement a simplified version (include a `_links` object). Full HATEOAS is rare in production because most clients are tightly coupled to the API anyway (same company, versioned together). It's more important for public APIs designed for unknown third-party clients.

---

## Richardson Maturity Model

Leonard Richardson's model grades how "RESTful" an API is on 4 levels.

```
Level 3 ── HATEOAS
  │         Responses contain links to next possible actions
  │         Client navigates the API without hardcoded URLs
  │
Level 2 ── HTTP Verbs
  │         Use GET/POST/PUT/DELETE appropriately
  │         Use correct status codes
  │         Each resource has its own URL
  │
Level 1 ── Resources
  │         Individual URLs per resource
  │         (but might only use POST for everything)
  │
Level 0 ── The Swamp of POX (Plain Old XML/JSON)
           Single endpoint, single method
           RPC over HTTP (e.g., all POST to /api)
```

### Level 0 — The Swamp

All requests go to one endpoint:
```
POST /api
{ "action": "getTask", "id": 42 }

POST /api
{ "action": "createTask", "title": "Buy milk" }
```
This is just using HTTP as a tunnel. SOAP and XML-RPC work this way.

### Level 1 — Resources

Separate URLs per resource, but no correct use of HTTP methods:
```
POST /tasks/42/get
POST /tasks/42/delete
POST /tasks/create
```

### Level 2 — HTTP Verbs

This is what most "REST APIs" actually are. Correct methods + correct status codes:
```
GET    /tasks/42   → 200 OK or 404
DELETE /tasks/42   → 204 or 404
POST   /tasks      → 201 Created
```

### Level 3 — HATEOAS

Level 2 + responses include links. True REST per Fielding's definition.

> Aim for Level 2 as your baseline. Add HATEOAS (Level 3) where it adds real value for clients. Don't sacrifice simplicity for purity.

---

## Idempotency

**Idempotent**: calling the operation N times has the same effect as calling it once.

| Method | Idempotent | Safe | Why |
|--------|-----------|------|-----|
| GET | Yes | Yes | Reading doesn't change state; reading twice = same result |
| HEAD | Yes | Yes | Same as GET |
| OPTIONS | Yes | Yes | Discovery only |
| PUT | Yes | No | Replacing a resource with the same data twice: same final state |
| DELETE | Yes | No | Deleting something twice: still deleted after both calls |
| POST | No | No | Creating something twice creates two things |
| PATCH | Depends | No | `{"status":"done"}` is idempotent; `{"counter": "+1"}` is not |

### Why idempotency matters in production

```
Client sends: DELETE /tasks/42
Network hiccup — client doesn't receive the response
Client retries: DELETE /tasks/42

If DELETE is idempotent (it is):
  First call: task deleted → 204
  Second call: task not found → 404
  Result: same final state (task is gone)

If POST /tasks is not idempotent:
  First call: creates task with ID 42 → 201
  Network hiccup
  Second call: creates ANOTHER task → 201
  Result: duplicate data
```

**Pattern for idempotent POST:** Idempotency keys. Client generates a unique key and sends it with the request. Server uses it as a deduplication key.

```http
POST /tasks
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
Content-Type: application/json

{"title": "Buy milk"}
```

Server stores: "key 550e... → response {id: 42, ...}". On retry, server returns the cached response without creating a duplicate. Stripe uses this pattern for payment APIs.

---

## Summary

- REST is architectural constraints, not a protocol — most APIs are Level 2 (HTTP verbs + status codes), which is fine
- The 6 constraints: Client-Server, Stateless, Cacheable, Uniform Interface, Layered System, Code on Demand
- Name resources with plural nouns, use HTTP methods for actions
- HATEOAS: embed links in responses so clients can navigate without hardcoded URLs
- Idempotency: GET/PUT/DELETE are idempotent, POST is not — design retries accordingly
