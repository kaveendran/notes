# CLIENT_SERVER_APIs — Curriculum Index

A structured learning path for backend engineers covering how clients and servers communicate, how HTTP works under the hood, and how to design and build production-grade APIs.

---

## Learning Path (study in this order)

```
1.  CLIENT_SERVER_ARCHITECTURE/01_FUNDAMENTALS
2.  CLIENT_SERVER_ARCHITECTURE/02_HTTP_DEEP_DIVE
3.  CLIENT_SERVER_ARCHITECTURE/03_PROJECT_RAW_SERVER
4.  REST_API/01_REST_FUNDAMENTALS
5.  REST_API/02_PROJECT_REST_FASTAPI
6.  REST_API/03_AUTH_JWT_OAUTH
7.  REST_API/04_REST_BEST_PRACTICES
8.  GRAPHQL/01_GRAPHQL_FUNDAMENTALS
9.  GRAPHQL/02_PROJECT_GRAPHQL_STRAWBERRY
10. GRAPHQL/03_ADVANCED_PATTERNS
11. GRAPHQL/04_AUTH_AND_SECURITY
12. GRAPHQL/05_PERFORMANCE_AND_CACHING
13. GRAPHQL/06_FEDERATION
```

> Start with the fundamentals even if you've used APIs before — the mental model of ports, sockets, and the request/response cycle pays dividends when debugging production issues.

---

## Section 1 — Client-Server Architecture

Core concepts that underpin every networked application.

| # | File | What you learn |
|---|------|---------------|
| 1 | [[CLIENT_SERVER_ARCHITECTURE/01_FUNDAMENTALS]] | Client-server model, 3-tier architecture, stateless vs stateful, sync vs async, DNS resolution |
| 2 | [[CLIENT_SERVER_ARCHITECTURE/02_HTTP_DEEP_DIVE]] | HTTP versions, request/response anatomy, methods, status codes, headers, TLS, CORS, cookies |
| 3 | [[CLIENT_SERVER_ARCHITECTURE/03_PROJECT_RAW_SERVER]] | Build a TCP server from raw sockets in Python, parse HTTP manually, routing, then use stdlib |

---

## Section 2 — REST APIs

Design principles and a full production-grade implementation.

| # | File | What you learn |
|---|------|---------------|
| 4 | [[REST_API/01_REST_FUNDAMENTALS]] | REST constraints, Richardson Maturity Model, resource design, HATEOAS, idempotency |
| 5 | [[REST_API/02_PROJECT_REST_FASTAPI]] | Full CRUD API with FastAPI, Pydantic, SQLite/SQLAlchemy, pagination, error handling |
| 6 | [[REST_API/03_AUTH_JWT_OAUTH]] | JWT structure, OAuth2 flows, API key patterns, session auth |
| 7 | [[REST_API/04_REST_BEST_PRACTICES]] | Versioning, error response formats, filtering, rate limiting design |

---

## Section 3 — GraphQL

Query language for APIs: schema-first design, resolvers, and production patterns.

| # | File | What you learn |
|---|------|---------------|
| 8  | [[GRAPHQL/01_GRAPHQL_FUNDAMENTALS]] | Schema, type system, queries/mutations/subscriptions, resolvers, N+1 problem, introspection |
| 9  | [[GRAPHQL/02_PROJECT_GRAPHQL_STRAWBERRY]] | Book Library API: full CRUD, DataLoader, subscriptions, error handling with Strawberry + FastAPI |
| 10 | [[GRAPHQL/03_ADVANCED_PATTERNS]] | Cursor pagination (Relay spec), fragments, directives, custom scalars, schema evolution |
| 11 | [[GRAPHQL/04_AUTH_AND_SECURITY]] | JWT auth in context, authorization patterns, query depth/complexity limits, CSRF, attack prevention |
| 12 | [[GRAPHQL/05_PERFORMANCE_AND_CACHING]] | DataLoader internals, persisted queries, Redis caching, N+1 detection, subscription scaling |
| 13 | [[GRAPHQL/06_FEDERATION]] | Apollo Federation, subgraph design, @key/@external/@requires, Apollo Router, gateway query planning |

---

## Key Concepts Map

```
Client-Server Model
  ├── Transport Layer
  │     ├── TCP/IP sockets
  │     └── Ports & addressing
  ├── Application Layer
  │     └── HTTP (1.0 / 1.1 / 2 / 3)
  │           ├── Request anatomy
  │           ├── Response anatomy
  │           ├── Methods & status codes
  │           └── TLS / HTTPS
  └── API Design
        ├── REST (architectural style)
        │     ├── 6 constraints
        │     ├── Richardson Maturity Model
        │     └── Resource naming
        ├── SOAP (protocol, legacy)
        └── RPC (gRPC, JSON-RPC)
```

---

## What comes next (future sections)

- `GRPC/` — Protocol Buffers, streaming, performance
- `WEBSOCKETS/` — full-duplex, real-time communication
- `ADVANCED/` — API Gateway, API Security, SSE, async patterns
- `API_VERSIONING/` — URL versioning, header versioning, deprecation strategies
- `RATE_LIMITING/` — token bucket, leaky bucket, sliding window
- `OPENAPI/` — spec-first design, Swagger, code generation

---

## Prerequisites

- Python basics (functions, classes, dicts)
- Basic Linux/terminal comfort
- Understanding of what a network is (IP addresses, concept of a port)

You do NOT need to know any web framework before starting. The project in section 1 builds everything from scratch.
