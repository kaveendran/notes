# 01 — gRPC Fundamentals

## What is gRPC?

gRPC is a high-performance, open-source Remote Procedure Call (RPC) framework developed by Google. It lets you call functions on a remote server as if they were local functions.

```
Without gRPC (REST):                      With gRPC:
  client.post("/users", {"name": "Alice"})   stub.CreateUser(CreateUserRequest(name="Alice"))
  → HTTP request over network                → Looks like a local function call
  → Deserialize JSON response                → Strongly typed, binary protocol
  → Hope the response shape is what you expected
```

---

## Why gRPC Exists — Problems with REST at Scale

**1. Performance**
- REST uses JSON (text format) — large, slow to parse
- gRPC uses Protocol Buffers (binary) — compact, fast to serialize/deserialize
- REST is HTTP/1.1 by default — one request per connection
- gRPC uses HTTP/2 — multiplexed streams, header compression

**2. Type Safety**
- REST: types exist in documentation, not enforced at runtime
- gRPC: `.proto` file defines exact types, code generated from schema — mismatch is a compile error

**3. Streaming**
- REST: request-response only (must use SSE or WebSockets for streaming)
- gRPC: built-in bidirectional streaming as a first-class concept

**4. Code Generation**
- REST: you write client code manually, it can drift from server
- gRPC: generate client stubs from `.proto` — client and server always in sync

---

## gRPC vs REST vs GraphQL

| Aspect | REST | GraphQL | gRPC |
|--------|------|---------|------|
| **Protocol** | HTTP/1.1 or HTTP/2 | HTTP/1.1 or HTTP/2 | HTTP/2 only |
| **Data format** | JSON (text) | JSON (text) | Protocol Buffers (binary) |
| **Schema / contract** | Optional (OpenAPI) | Required (SDL) | Required (.proto file) |
| **Code generation** | Optional | Optional | Built-in / essential |
| **Type safety** | Weak | Strong | Strong |
| **Streaming** | Limited (SSE, WS) | Subscriptions (WS) | Native (4 patterns) |
| **Browser support** | Native | Native | Needs grpc-web proxy |
| **Performance** | Medium | Medium | Highest |
| **Human readable** | Yes (JSON) | Yes (JSON) | No (binary) |
| **Versioning** | URL (/v1/) | Schema evolution | Proto field numbers |
| **Best for** | Public APIs, web | Complex queries, mobile | Microservices, internal |
| **Learning curve** | Low | Medium | Medium-High |

> Use gRPC for: internal microservice communication, high-throughput services, polyglot environments where you need strong contracts across teams/languages.

---

## Protocol Buffers (Protobuf)

Protocol Buffers is Google's binary serialization format. It is the default encoding for gRPC.

### Why Binary?

```
JSON (text):
  {"id": 1, "name": "Alice", "email": "alice@example.com", "active": true}
  → 66 bytes

Protobuf (binary, approximate):
  → 28 bytes (~60% smaller)
  → 5-10x faster to encode/decode
  → Strictly typed
  → Backward compatible (via field numbers)
```

### .proto File Syntax

```protobuf
// user.proto

syntax = "proto3";   // Always use proto3

package user;        // Namespace for generated code

option go_package = "github.com/example/user";       // Go
option java_package = "com.example.user";             // Java
// Python doesn't need this

// ─── Message Definitions ──────────────────────────────────────

message User {
  string id     = 1;   // Field number 1 — NEVER change these
  string name   = 2;
  string email  = 3;
  bool   active = 4;
  int32  age    = 5;

  repeated string roles = 6;   // repeated = list/array

  // Nested message
  Address address = 7;

  // Enum field
  UserStatus status = 8;
}

message Address {
  string street = 1;
  string city   = 2;
  string country = 3;
}

enum UserStatus {
  USER_STATUS_UNSPECIFIED = 0;   // proto3: first value must be 0
  USER_STATUS_ACTIVE      = 1;
  USER_STATUS_INACTIVE    = 2;
  USER_STATUS_BANNED      = 3;
}

// Well-known types from google.protobuf:
import "google/protobuf/timestamp.proto";
import "google/protobuf/wrappers.proto";   // Nullable primitives

message AuditedUser {
  string id = 1;
  string name = 2;
  google.protobuf.Timestamp created_at = 3;
  google.protobuf.StringValue middle_name = 4;  // nullable string
}
```

### Protobuf vs JSON Comparison

| Feature | JSON | Protobuf |
|---------|------|---------|
| **Format** | Text | Binary |
| **Schema** | Optional | Required (.proto) |
| **Size** | Larger (field names repeated) | Smaller (field numbers, binary) |
| **Speed** | Slower parse/serialize | 5-10x faster |
| **Human readable** | Yes | No (need tooling) |
| **Backward compat** | Manual | Built-in (via field numbers) |
| **Type safety** | No | Yes |
| **Null handling** | Native | Default values (no null in proto3) |

> Proto3 removed the concept of null — unset fields return their default value (0, "", false, []). Use `google.protobuf.StringValue` wrapper types for truly nullable fields.

---

## gRPC Communication Patterns

### 1. Unary RPC

The classic: one request → one response. Works just like a function call.

```
CLIENT                          SERVER
  |                               |
  |  GetUser(GetUserRequest)      |
  |------------------------------>|
  |                               |
  |  UserResponse                 |
  |<------------------------------|
  |                               |
```

```protobuf
rpc GetUser (GetUserRequest) returns (User);
```

Use for: Simple lookups, creates, updates, deletes.

---

### 2. Server Streaming RPC

Client sends one request, server sends back a stream of responses.

```
CLIENT                          SERVER
  |                               |
  |  ListUsers(ListUsersRequest)  |
  |------------------------------>|
  |                               |
  |  User (record 1)              |
  |<------------------------------|
  |  User (record 2)              |
  |<------------------------------|
  |  User (record 3)              |
  |<------------------------------|
  |  ... (stream)                 |
  |<------------------------------|
  |  (stream closed)              |
  |<------------------------------|
```

```protobuf
rpc ListUsers (ListUsersRequest) returns (stream User);
```

Use for: Large dataset streaming, real-time feeds (stock prices, log tailing), progressive results.

---

### 3. Client Streaming RPC

Client sends a stream of requests, server responds once when done.

```
CLIENT                          SERVER
  |                               |
  |  UploadChunk (chunk 1)        |
  |------------------------------>|
  |  UploadChunk (chunk 2)        |
  |------------------------------>|
  |  UploadChunk (chunk 3)        |
  |------------------------------>|
  |  (stream closed)              |
  |------------------------------>|
  |                               |
  |  UploadResponse               |
  |<------------------------------|
```

```protobuf
rpc UploadFile (stream FileChunk) returns (UploadResponse);
```

Use for: File uploads, IoT sensor data aggregation, batch inserts.

---

### 4. Bidirectional Streaming RPC

Both client and server send streams independently. Full duplex.

```
CLIENT                          SERVER
  |                               |
  |  Message (from client)        |
  |------------------------------>|
  |                               |
  |  Message (from server)        |
  |<------------------------------|
  |                               |
  |  Message (from client)        |
  |------------------------------>|
  |                               |
  |  Message (from client)        |
  |------------------------------>|
  |                               |
  |  Message (from server)        |
  |<------------------------------|
  |  Message (from server)        |
  |<------------------------------|
  |                               |
  |  (either side closes stream)  |
```

```protobuf
rpc Chat (stream ChatMessage) returns (stream ChatMessage);
```

Use for: Chat applications, collaborative editing, real-time gaming, live monitoring.

---

## HTTP/2 as Transport

gRPC is built on top of HTTP/2. Understanding HTTP/2 helps explain gRPC's performance.

```
HTTP/1.1 (REST default):
  ┌──────────────────────────────────────────┐
  │  Connection 1: Request → Wait → Response │
  │  Connection 2: Request → Wait → Response │
  │  Connection 3: Request → Wait → Response │
  └──────────────────────────────────────────┘
  Each request needs a new connection (or uses keep-alive sequentially).
  Head-of-line blocking: slow response blocks the queue.

HTTP/2 (gRPC transport):
  ┌──────────────────────────────────────────────────┐
  │  Single TCP Connection                            │
  │                                                   │
  │  Stream 1: [REQ] ───────────────────── [RES]     │
  │  Stream 3:    [REQ] ─────────── [RES]            │
  │  Stream 5:       [REQ] ──────────────── [RES]    │
  │  Stream 7:          [REQ] ──── [RES]             │
  │                                                   │
  │  All multiplexed over one connection.             │
  └──────────────────────────────────────────────────┘
```

HTTP/2 features gRPC leverages:
- **Multiplexing**: Multiple streams over one connection (no head-of-line blocking per stream)
- **Header compression (HPACK)**: Repeated headers (like auth token) not re-sent
- **Binary framing**: More efficient than text HTTP/1.1
- **Flow control**: Back-pressure for streaming
- **Server push**: Not heavily used by gRPC

---

## gRPC Service Definition (.proto)

A complete service definition combining all four RPC patterns:

```protobuf
// user_service.proto

syntax = "proto3";

package userservice;

import "google/protobuf/empty.proto";
import "google/protobuf/timestamp.proto";

// ─── Messages ─────────────────────────────────────────────────

message User {
  string id         = 1;
  string name       = 2;
  string email      = 3;
  bool   active     = 4;
  repeated string roles = 5;
  google.protobuf.Timestamp created_at = 6;
}

message GetUserRequest {
  string id = 1;
}

message CreateUserRequest {
  string name  = 1;
  string email = 2;
  repeated string roles = 3;
}

message UpdateUserRequest {
  string id    = 1;
  string name  = 2;   // Optional fields: send empty string to skip update
  string email = 3;
}

message ListUsersRequest {
  int32  page_size  = 1;
  string page_token = 2;
  string filter     = 3;  // e.g., "active=true"
}

message DeleteUserRequest {
  string id = 1;
}

message DeleteUserResponse {
  bool success = 1;
  string message = 2;
}

message WatchUsersRequest {
  repeated string user_ids = 1;  // Watch specific users for changes
}

message UserEvent {
  enum EventType {
    EVENT_TYPE_UNSPECIFIED = 0;
    CREATED = 1;
    UPDATED = 2;
    DELETED = 3;
  }
  EventType type = 1;
  User user = 2;
  google.protobuf.Timestamp occurred_at = 3;
}

message BulkCreateRequest {
  repeated CreateUserRequest users = 1;
}

message BulkCreateResponse {
  int32 created_count = 1;
  repeated string created_ids = 2;
  repeated string failed_emails = 3;
}

// ─── Service Definition ───────────────────────────────────────

service UserService {
  // Unary: simple request-response
  rpc GetUser (GetUserRequest) returns (User);
  rpc CreateUser (CreateUserRequest) returns (User);
  rpc UpdateUser (UpdateUserRequest) returns (User);
  rpc DeleteUser (DeleteUserRequest) returns (DeleteUserResponse);

  // Server streaming: server sends many responses
  rpc ListUsers (ListUsersRequest) returns (stream User);

  // Client streaming: client sends many requests
  rpc BulkCreateUsers (stream CreateUserRequest) returns (BulkCreateResponse);

  // Bidirectional streaming: both sides stream
  rpc WatchUsers (stream WatchUsersRequest) returns (stream UserEvent);
}
```

---

## gRPC Status Codes

gRPC has its own set of status codes (different from HTTP status codes).

| Code | Value | Meaning | HTTP Equivalent |
|------|-------|---------|----------------|
| `OK` | 0 | Success | 200 |
| `CANCELLED` | 1 | Client cancelled the request | 499 |
| `UNKNOWN` | 2 | Unknown server error | 500 |
| `INVALID_ARGUMENT` | 3 | Invalid request parameter | 400 |
| `DEADLINE_EXCEEDED` | 4 | Timeout | 504 |
| `NOT_FOUND` | 5 | Resource doesn't exist | 404 |
| `ALREADY_EXISTS` | 6 | Resource already exists | 409 |
| `PERMISSION_DENIED` | 7 | Not authorized | 403 |
| `RESOURCE_EXHAUSTED` | 8 | Rate limited / quota exceeded | 429 |
| `FAILED_PRECONDITION` | 9 | System not in required state | 400 |
| `ABORTED` | 10 | Concurrency conflict | 409 |
| `UNIMPLEMENTED` | 12 | Method not implemented | 501 |
| `INTERNAL` | 13 | Internal server error | 500 |
| `UNAVAILABLE` | 14 | Service temporarily unavailable | 503 |
| `UNAUTHENTICATED` | 16 | Not authenticated | 401 |

```python
# Raising gRPC status codes in Python
import grpc

context.abort(grpc.StatusCode.NOT_FOUND, "User not found")
context.abort(grpc.StatusCode.INVALID_ARGUMENT, "Email is required")
context.abort(grpc.StatusCode.UNAUTHENTICATED, "Invalid token")
```

---

## When to Use gRPC

### gRPC is ideal for:

```
┌──────────────────────────────────────────────────────────┐
│  INTERNAL MICROSERVICES                                   │
│  Service A ──gRPC──> Service B ──gRPC──> Service C       │
│  (same org, same VPC, strong contracts needed)           │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│  HIGH-THROUGHPUT APIs                                     │
│  Millions of requests/sec                                 │
│  Binary protocol + HTTP/2 = significant performance gain │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│  POLYGLOT ENVIRONMENTS                                    │
│  Python service ──gRPC──> Go service                     │
│  Java service   ──gRPC──> Rust service                   │
│  Proto generates clients in all languages from one file  │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│  MOBILE CLIENTS (when latency matters)                    │
│  gRPC-Web proxy → smaller payloads, faster parsing       │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│  IoT / EMBEDDED SYSTEMS                                   │
│  Low bandwidth environments                               │
│  Binary protocol minimizes data transfer                 │
└──────────────────────────────────────────────────────────┘
```

### Avoid gRPC when:

- Building a **public API** (REST is easier for external developers)
- The client is a **browser** (needs grpc-web proxy, extra complexity)
- You need **human-readable** wire format for debugging
- Your team is small and **simplicity** matters more than performance

---

## Key Takeaways

> gRPC = HTTP/2 + Protocol Buffers + Code Generation. It's not just a protocol — it's a complete RPC framework.

> The `.proto` file is the single source of truth. Both client and server are generated from it — schema drift is impossible.

> Proto field numbers (= 1, = 2, etc.) are the actual wire format identifiers. Never renumber or reuse field numbers once in production — it breaks backward compatibility.

> gRPC is not for public APIs. Use it where you control both client and server. The binary format and required tooling make it hostile to external developers.

---

## Next Steps
→ `02_PROJECT_GRPC_PYTHON.md` — Build a full gRPC microservice in Python with all 4 RPC patterns
