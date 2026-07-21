# 02 — Project: gRPC Microservices in Python

## Project Overview

Build a **User Service** with all 4 gRPC patterns:
- `GetUser` — Unary RPC
- `ListUsers` — Server streaming RPC
- `CreateUser` / `UpdateUser` / `DeleteUser` — Unary RPCs
- `BulkCreateUsers` — Client streaming RPC
- `WatchUsers` — Bidirectional streaming RPC

```
grpc-user-service/
├── proto/
│   └── user_service.proto        # Service definition
├── generated/                    # Auto-generated (do not edit)
│   ├── user_service_pb2.py       # Message classes
│   └── user_service_pb2_grpc.py  # Service stubs
├── server.py                     # gRPC server implementation
├── client.py                     # gRPC client (demo + testing)
└── requirements.txt
```

---

## Setup & Installation

```bash
# requirements.txt
grpcio==1.64.0
grpcio-tools==1.64.0
grpcio-status==1.64.0

pip install -r requirements.txt
```

---

## Proto File Definition

```protobuf
// proto/user_service.proto

syntax = "proto3";

package userservice;

import "google/protobuf/timestamp.proto";
import "google/protobuf/empty.proto";

// ─── Enums ────────────────────────────────────────────────────

enum UserStatus {
  USER_STATUS_UNSPECIFIED = 0;
  USER_STATUS_ACTIVE      = 1;
  USER_STATUS_INACTIVE    = 2;
}

// ─── Core Messages ────────────────────────────────────────────

message User {
  string id           = 1;
  string name         = 2;
  string email        = 3;
  UserStatus status   = 4;
  repeated string roles = 5;
  google.protobuf.Timestamp created_at = 6;
}

// ─── Request / Response Messages ─────────────────────────────

message GetUserRequest {
  string id = 1;
}

message CreateUserRequest {
  string name           = 1;
  string email          = 2;
  repeated string roles = 3;
}

message UpdateUserRequest {
  string id     = 1;
  string name   = 2;  // Empty string = no update
  string email  = 3;  // Empty string = no update
  UserStatus status = 4;  // 0 (UNSPECIFIED) = no update
}

message DeleteUserRequest {
  string id = 1;
}

message DeleteUserResponse {
  bool success   = 1;
  string message = 2;
}

message ListUsersRequest {
  int32  limit  = 1;   // Max users to stream (0 = no limit)
  string filter = 2;   // e.g., "active" to filter by status
}

message BulkCreateResponse {
  int32 created_count    = 1;
  repeated string ids    = 2;
  repeated string errors = 3;
}

message WatchRequest {
  string client_id = 1;  // Identify the watching client
}

message UserEvent {
  enum EventType {
    EVENT_UNSPECIFIED = 0;
    CREATED = 1;
    UPDATED = 2;
    DELETED = 3;
  }
  EventType type = 1;
  User user      = 2;
}

// ─── Service ──────────────────────────────────────────────────

service UserService {
  // Unary RPCs
  rpc GetUser    (GetUserRequest)    returns (User);
  rpc CreateUser (CreateUserRequest) returns (User);
  rpc UpdateUser (UpdateUserRequest) returns (User);
  rpc DeleteUser (DeleteUserRequest) returns (DeleteUserResponse);

  // Server streaming — server sends a stream of Users
  rpc ListUsers (ListUsersRequest) returns (stream User);

  // Client streaming — client sends a stream of CreateUserRequests
  rpc BulkCreateUsers (stream CreateUserRequest) returns (BulkCreateResponse);

  // Bidirectional streaming — watch for user events
  rpc WatchUsers (stream WatchRequest) returns (stream UserEvent);
}
```

---

## Code Generation

```bash
# Generate Python code from .proto file
python -m grpc_tools.protoc \
  --proto_path=proto \
  --python_out=generated \
  --grpc_python_out=generated \
  proto/user_service.proto

# This generates:
#   generated/user_service_pb2.py        ← Message classes
#   generated/user_service_pb2_grpc.py   ← Service base class + stub

# Fix import in generated file (known issue with grpc_tools):
# In generated/user_service_pb2_grpc.py, change:
#   import user_service_pb2 as user__service__pb2
# to:
#   from generated import user_service_pb2 as user__service__pb2
# Or add generated/ to sys.path before importing
```

```bash
# Create __init__.py so Python treats generated/ as package
touch generated/__init__.py
```

---

## Server Implementation

```python
# server.py
import grpc
import uuid
import time
import queue
import threading
from concurrent import futures
from datetime import datetime, timezone
from google.protobuf.timestamp_pb2 import Timestamp

import sys
sys.path.insert(0, ".")
from generated import user_service_pb2 as pb2
from generated import user_service_pb2_grpc as pb2_grpc


# ─── In-Memory Database ───────────────────────────────────────────────────────

def now_timestamp() -> Timestamp:
    ts = Timestamp()
    ts.FromDatetime(datetime.now(timezone.utc))
    return ts

USERS_DB: dict[str, pb2.User] = {
    "user_001": pb2.User(
        id="user_001", name="Alice Johnson", email="alice@example.com",
        status=pb2.USER_STATUS_ACTIVE, roles=["admin", "user"],
        created_at=now_timestamp(),
    ),
    "user_002": pb2.User(
        id="user_002", name="Bob Smith", email="bob@example.com",
        status=pb2.USER_STATUS_ACTIVE, roles=["user"],
        created_at=now_timestamp(),
    ),
    "user_003": pb2.User(
        id="user_003", name="Carol White", email="carol@example.com",
        status=pb2.USER_STATUS_INACTIVE, roles=["user"],
        created_at=now_timestamp(),
    ),
}

# Event bus for WatchUsers streaming
_event_queues: list[queue.Queue] = []
_event_lock = threading.Lock()

def publish_event(event: pb2.UserEvent):
    """Broadcast a user event to all active WatchUsers subscribers."""
    with _event_lock:
        for q in _event_queues:
            q.put(event)

def subscribe_events() -> queue.Queue:
    q = queue.Queue()
    with _event_lock:
        _event_queues.append(q)
    return q

def unsubscribe_events(q: queue.Queue):
    with _event_lock:
        if q in _event_queues:
            _event_queues.remove(q)


# ─── Servicer Class ───────────────────────────────────────────────────────────

class UserServiceServicer(pb2_grpc.UserServiceServicer):
    """
    Implements all RPC methods defined in the .proto file.
    Each method corresponds to one RPC in the service.
    """

    # ── Unary: GetUser ────────────────────────────────────────────────────────

    def GetUser(self, request: pb2.GetUserRequest, context: grpc.ServicerContext) -> pb2.User:
        """
        Unary RPC: one request → one response.
        Most basic pattern.
        """
        user = USERS_DB.get(request.id)

        if not user:
            context.abort(grpc.StatusCode.NOT_FOUND, f"User '{request.id}' not found")
            return pb2.User()  # Never reached, but satisfies type checker

        return user

    # ── Unary: CreateUser ─────────────────────────────────────────────────────

    def CreateUser(self, request: pb2.CreateUserRequest, context: grpc.ServicerContext) -> pb2.User:
        # Validate
        if not request.name:
            context.abort(grpc.StatusCode.INVALID_ARGUMENT, "Name is required")
        if not request.email:
            context.abort(grpc.StatusCode.INVALID_ARGUMENT, "Email is required")
        if "@" not in request.email:
            context.abort(grpc.StatusCode.INVALID_ARGUMENT, f"Invalid email: {request.email}")

        # Check duplicate email
        if any(u.email == request.email for u in USERS_DB.values()):
            context.abort(grpc.StatusCode.ALREADY_EXISTS, f"Email '{request.email}' already in use")

        user_id = f"user_{uuid.uuid4().hex[:8]}"
        new_user = pb2.User(
            id=user_id,
            name=request.name,
            email=request.email,
            status=pb2.USER_STATUS_ACTIVE,
            roles=list(request.roles) or ["user"],
            created_at=now_timestamp(),
        )
        USERS_DB[user_id] = new_user

        # Publish event for WatchUsers subscribers
        publish_event(pb2.UserEvent(type=pb2.UserEvent.CREATED, user=new_user))

        return new_user

    # ── Unary: UpdateUser ─────────────────────────────────────────────────────

    def UpdateUser(self, request: pb2.UpdateUserRequest, context: grpc.ServicerContext) -> pb2.User:
        user = USERS_DB.get(request.id)
        if not user:
            context.abort(grpc.StatusCode.NOT_FOUND, f"User '{request.id}' not found")

        # Build updated user (proto messages are immutable — create new)
        updated = pb2.User(
            id=user.id,
            name=request.name if request.name else user.name,
            email=request.email if request.email else user.email,
            status=request.status if request.status != pb2.USER_STATUS_UNSPECIFIED else user.status,
            roles=user.roles,
            created_at=user.created_at,
        )
        USERS_DB[user.id] = updated

        publish_event(pb2.UserEvent(type=pb2.UserEvent.UPDATED, user=updated))

        return updated

    # ── Unary: DeleteUser ─────────────────────────────────────────────────────

    def DeleteUser(self, request: pb2.DeleteUserRequest, context: grpc.ServicerContext) -> pb2.DeleteUserResponse:
        user = USERS_DB.pop(request.id, None)

        if not user:
            context.abort(grpc.StatusCode.NOT_FOUND, f"User '{request.id}' not found")

        publish_event(pb2.UserEvent(type=pb2.UserEvent.DELETED, user=user))

        return pb2.DeleteUserResponse(success=True, message=f"User '{request.id}' deleted")

    # ── Server Streaming: ListUsers ───────────────────────────────────────────

    def ListUsers(self, request: pb2.ListUsersRequest, context: grpc.ServicerContext):
        """
        Server Streaming RPC: server yields multiple responses.
        Client receives them as a stream (iterator).

        This is useful for large result sets — no need to buffer everything in memory.
        """
        users = list(USERS_DB.values())

        # Apply filter
        if request.filter == "active":
            users = [u for u in users if u.status == pb2.USER_STATUS_ACTIVE]
        elif request.filter == "inactive":
            users = [u for u in users if u.status == pb2.USER_STATUS_INACTIVE]

        # Apply limit
        if request.limit > 0:
            users = users[:request.limit]

        for user in users:
            # Check if client cancelled the stream
            if context.is_active():
                # Simulate some processing time (in real world: DB query per batch)
                time.sleep(0.05)
                yield user
            else:
                # Client disconnected — stop streaming
                return

    # ── Client Streaming: BulkCreateUsers ────────────────────────────────────

    def BulkCreateUsers(self, request_iterator, context: grpc.ServicerContext) -> pb2.BulkCreateResponse:
        """
        Client Streaming RPC: client sends a stream of requests.
        Server reads all of them, then returns one response.

        request_iterator is an iterable — loop through it to consume the stream.
        """
        created_ids = []
        errors = []

        for request in request_iterator:  # Consume the client's stream
            # Validate each item
            if not request.name or not request.email:
                errors.append(f"Skipped: missing name or email (email={request.email!r})")
                continue

            if any(u.email == request.email for u in USERS_DB.values()):
                errors.append(f"Skipped: duplicate email {request.email}")
                continue

            user_id = f"user_{uuid.uuid4().hex[:8]}"
            new_user = pb2.User(
                id=user_id,
                name=request.name,
                email=request.email,
                status=pb2.USER_STATUS_ACTIVE,
                roles=list(request.roles) or ["user"],
                created_at=now_timestamp(),
            )
            USERS_DB[user_id] = new_user
            created_ids.append(user_id)
            publish_event(pb2.UserEvent(type=pb2.UserEvent.CREATED, user=new_user))

        # Return single response after consuming entire stream
        return pb2.BulkCreateResponse(
            created_count=len(created_ids),
            ids=created_ids,
            errors=errors,
        )

    # ── Bidirectional Streaming: WatchUsers ───────────────────────────────────

    def WatchUsers(self, request_iterator, context: grpc.ServicerContext):
        """
        Bidirectional Streaming RPC: both client and server stream.

        Client sends: WatchRequest messages (could update filter criteria)
        Server sends: UserEvent messages (CREATED, UPDATED, DELETED)

        We use a thread to consume client requests, while main thread yields events.
        """
        # Subscribe to event bus
        event_queue = subscribe_events()

        # Consume client messages in background thread
        # (Client could send filter updates, ping keepalives, etc.)
        def consume_client_stream():
            try:
                for request in request_iterator:
                    print(f"[WatchUsers] Client '{request.client_id}' connected/updated watch")
            except Exception:
                pass  # Client disconnected

        client_thread = threading.Thread(target=consume_client_stream, daemon=True)
        client_thread.start()

        # Stream events to client
        try:
            while context.is_active():
                try:
                    # Wait for an event (with timeout to check if client still connected)
                    event = event_queue.get(timeout=1.0)
                    yield event
                except queue.Empty:
                    continue  # No event, check context and loop
        finally:
            unsubscribe_events(event_queue)


# ─── Server Startup ───────────────────────────────────────────────────────────

def serve():
    server = grpc.server(
        futures.ThreadPoolExecutor(max_workers=10),
        options=[
            ('grpc.max_receive_message_length', 10 * 1024 * 1024),  # 10MB
            ('grpc.max_send_message_length', 10 * 1024 * 1024),     # 10MB
        ]
    )

    pb2_grpc.add_UserServiceServicer_to_server(UserServiceServicer(), server)

    server.add_insecure_port("[::]:50051")
    server.start()
    print("gRPC User Service running on port 50051")
    print("Use 'grpcurl -plaintext localhost:50051 list' to inspect")

    try:
        server.wait_for_termination()
    except KeyboardInterrupt:
        print("Shutting down...")
        server.stop(grace=5)


if __name__ == "__main__":
    serve()
```

---

## Client Implementation

```python
# client.py
import grpc
import time
import sys
sys.path.insert(0, ".")
from generated import user_service_pb2 as pb2
from generated import user_service_pb2_grpc as pb2_grpc


def create_channel() -> grpc.Channel:
    return grpc.insecure_channel(
        "localhost:50051",
        options=[
            ("grpc.keepalive_time_ms", 10000),
            ("grpc.keepalive_timeout_ms", 5000),
        ]
    )


# ── 1. Unary RPC: GetUser ─────────────────────────────────────────────────────

def demo_get_user(stub: pb2_grpc.UserServiceStub):
    print("\n=== 1. Unary: GetUser ===")

    # Success case
    try:
        user = stub.GetUser(pb2.GetUserRequest(id="user_001"))
        print(f"Got user: {user.name} ({user.email}) - roles: {list(user.roles)}")
    except grpc.RpcError as e:
        print(f"Error: {e.code()} — {e.details()}")

    # Not found case
    try:
        stub.GetUser(pb2.GetUserRequest(id="nonexistent"))
    except grpc.RpcError as e:
        print(f"Expected error: [{e.code()}] {e.details()}")


# ── 2. Unary RPC: CreateUser ──────────────────────────────────────────────────

def demo_create_user(stub: pb2_grpc.UserServiceStub) -> str:
    print("\n=== 2. Unary: CreateUser ===")

    try:
        new_user = stub.CreateUser(pb2.CreateUserRequest(
            name="Dave Wilson",
            email="dave@example.com",
            roles=["user", "editor"],
        ))
        print(f"Created: {new_user.id} — {new_user.name}")
        return new_user.id
    except grpc.RpcError as e:
        print(f"Error creating user: [{e.code()}] {e.details()}")
        return ""


# ── 3. Unary RPC: UpdateUser ──────────────────────────────────────────────────

def demo_update_user(stub: pb2_grpc.UserServiceStub, user_id: str):
    print("\n=== 3. Unary: UpdateUser ===")

    if not user_id:
        print("No user ID to update, skipping")
        return

    try:
        updated = stub.UpdateUser(pb2.UpdateUserRequest(
            id=user_id,
            name="Dave Wilson (Updated)",
            status=pb2.USER_STATUS_INACTIVE,
        ))
        print(f"Updated: {updated.name} — status: {pb2.UserStatus.Name(updated.status)}")
    except grpc.RpcError as e:
        print(f"Error: [{e.code()}] {e.details()}")


# ── 4. Server Streaming: ListUsers ───────────────────────────────────────────

def demo_list_users(stub: pb2_grpc.UserServiceStub):
    print("\n=== 4. Server Streaming: ListUsers ===")

    # Stream all users — server sends them one by one
    response_stream = stub.ListUsers(pb2.ListUsersRequest(filter="active"))

    print("Streaming active users from server:")
    for user in response_stream:  # Iterate the stream
        print(f"  → {user.id}: {user.name} ({user.email})")

    print("Stream complete.")


# ── 5. Client Streaming: BulkCreateUsers ─────────────────────────────────────

def demo_bulk_create(stub: pb2_grpc.UserServiceStub):
    print("\n=== 5. Client Streaming: BulkCreateUsers ===")

    def generate_users():
        """Generator that yields CreateUserRequest messages."""
        users_to_create = [
            ("Eve Adams", "eve@example.com", ["user"]),
            ("Frank Brown", "frank@example.com", ["user", "editor"]),
            ("Grace Lee", "grace@example.com", ["admin"]),
            ("", "", []),  # Invalid — will be skipped with error
            ("Alice Johnson", "alice@example.com", []),  # Duplicate — will be skipped
        ]
        for name, email, roles in users_to_create:
            print(f"  → Sending: {name!r} <{email}>")
            yield pb2.CreateUserRequest(name=name, email=email, roles=roles)
            time.sleep(0.1)  # Simulate pacing

    # Client streams requests, server returns one response
    response = stub.BulkCreateUsers(generate_users())
    print(f"Bulk create result: {response.created_count} created")
    print(f"Created IDs: {list(response.ids)}")
    if response.errors:
        print(f"Errors: {list(response.errors)}")


# ── 6. Bidirectional Streaming: WatchUsers ────────────────────────────────────

def demo_watch_users(stub: pb2_grpc.UserServiceStub):
    """
    Watch for user events in a separate thread while creating users in main thread.
    """
    print("\n=== 6. Bidirectional Streaming: WatchUsers ===")

    import threading

    events_received = []

    def watch_events():
        """Run in separate thread — consumes server's event stream."""
        def send_watch_requests():
            yield pb2.WatchRequest(client_id="demo-client")
            # In a real app, could yield more requests to update filter criteria
            time.sleep(10)  # Keep stream alive for 10 seconds

        try:
            for event in stub.WatchUsers(send_watch_requests()):
                event_name = pb2.UserEvent.EventType.Name(event.type)
                print(f"  [EVENT] {event_name}: {event.user.name} ({event.user.id})")
                events_received.append(event)
        except grpc.RpcError:
            pass  # Stream ended

    watcher_thread = threading.Thread(target=watch_events, daemon=True)
    watcher_thread.start()

    time.sleep(0.5)  # Give watcher time to connect

    # Create a user — watcher should receive CREATED event
    print("Creating a user — watcher should receive event...")
    stub.CreateUser(pb2.CreateUserRequest(
        name="Watch Test User",
        email="watch@example.com",
    ))

    # Update a user — watcher should receive UPDATED event
    time.sleep(0.3)
    print("Updating user_002 — watcher should receive event...")
    stub.UpdateUser(pb2.UpdateUserRequest(
        id="user_002",
        name="Bob Smith (Modified)",
    ))

    time.sleep(1.0)  # Wait for events to arrive
    print(f"Total events received by watcher: {len(events_received)}")


# ── Error Handling ─────────────────────────────────────────────────────────────

def demo_error_handling(stub: pb2_grpc.UserServiceStub):
    print("\n=== Error Handling ===")

    # Invalid argument
    try:
        stub.CreateUser(pb2.CreateUserRequest(name="", email=""))
    except grpc.RpcError as e:
        print(f"INVALID_ARGUMENT: {e.details()}")

    # Not found
    try:
        stub.DeleteUser(pb2.DeleteUserRequest(id="does_not_exist"))
    except grpc.RpcError as e:
        print(f"NOT_FOUND: {e.details()}")

    # Check status code
    try:
        stub.GetUser(pb2.GetUserRequest(id="nobody"))
    except grpc.RpcError as e:
        if e.code() == grpc.StatusCode.NOT_FOUND:
            print(f"Handled NOT_FOUND: {e.details()}")
        elif e.code() == grpc.StatusCode.UNAVAILABLE:
            print("Server unavailable — retry with backoff")
        else:
            raise  # Unexpected error — re-raise


# ── Main ───────────────────────────────────────────────────────────────────────

def main():
    with create_channel() as channel:
        stub = pb2_grpc.UserServiceStub(channel)

        demo_get_user(stub)
        new_user_id = demo_create_user(stub)
        demo_update_user(stub, new_user_id)
        demo_list_users(stub)
        demo_bulk_create(stub)
        demo_watch_users(stub)
        demo_error_handling(stub)

        print("\nAll demos complete.")


if __name__ == "__main__":
    main()
```

---

## Running and Testing

### Start the Server

```bash
python server.py
# Output: gRPC User Service running on port 50051
```

### Run the Client Demo

```bash
# In a separate terminal
python client.py
```

### Test with grpcurl

`grpcurl` is like `curl` for gRPC — useful for manual testing and debugging.

```bash
# Install
brew install grpcurl
# or
go install github.com/fullstorydev/grpcurl/cmd/grpcurl@latest

# List available services
grpcurl -plaintext localhost:50051 list
# → userservice.UserService

# List methods on a service
grpcurl -plaintext localhost:50051 list userservice.UserService
# → userservice.UserService.GetUser
# → userservice.UserService.CreateUser
# → userservice.UserService.ListUsers
# ...

# Describe a message type
grpcurl -plaintext localhost:50051 describe userservice.User

# Call GetUser (Unary)
grpcurl -plaintext \
  -d '{"id": "user_001"}' \
  localhost:50051 \
  userservice.UserService/GetUser

# Call CreateUser (Unary)
grpcurl -plaintext \
  -d '{"name": "Test User", "email": "test@example.com", "roles": ["user"]}' \
  localhost:50051 \
  userservice.UserService/CreateUser

# Call ListUsers (Server Streaming) — grpcurl handles streams
grpcurl -plaintext \
  -d '{"filter": "active"}' \
  localhost:50051 \
  userservice.UserService/ListUsers
# Output: prints each streamed User as it arrives

# Use proto reflection for schema discovery (requires server-side reflection)
# Add to server.py:
# from grpc_reflection.v1alpha import reflection
# SERVICE_NAMES = (pb2.DESCRIPTOR.services_by_name['UserService'].full_name,
#                  reflection.SERVICE_NAME)
# reflection.enable_server_reflection(SERVICE_NAMES, server)
```

---

## REST vs gRPC Code Comparison

Same "get user by ID" operation in both styles:

### REST Version

```python
# REST Server (FastAPI)
@app.get("/api/v1/users/{user_id}")
def get_user(user_id: str):
    user = db.get(user_id)
    if not user:
        raise HTTPException(404, "User not found")
    return user

# REST Client
import httpx
response = httpx.get(f"http://localhost:8000/api/v1/users/{user_id}")
if response.status_code == 404:
    print("Not found")
elif response.status_code == 200:
    user = response.json()
    print(user["name"])
```

### gRPC Version

```python
# gRPC Server
def GetUser(self, request, context):
    user = USERS_DB.get(request.id)
    if not user:
        context.abort(grpc.StatusCode.NOT_FOUND, "User not found")
    return user

# gRPC Client
try:
    user = stub.GetUser(pb2.GetUserRequest(id=user_id))
    print(user.name)
except grpc.RpcError as e:
    if e.code() == grpc.StatusCode.NOT_FOUND:
        print("Not found")
```

### Comparison

| Aspect | REST (FastAPI) | gRPC (Python) |
|--------|---------------|---------------|
| **Lines of code** | ~6 server + ~5 client | ~6 server + ~5 client |
| **Schema** | Optional (Pydantic model) | Required (.proto) |
| **Type safety** | Pydantic validates at runtime | Types enforced at codegen + runtime |
| **Error codes** | HTTP status (404, 400, etc.) | gRPC StatusCode enum |
| **Streaming** | Requires SSE/WebSocket | Built-in (4 patterns) |
| **Client codegen** | Optional (openapi-generator) | Required (protoc) |
| **Browser calls** | Native fetch/xhr | Needs grpc-web proxy |
| **Debugging** | curl, browser dev tools | grpcurl, grpc-gateway |
| **Performance** | JSON over HTTP/1.1 | Binary over HTTP/2 |

---

## Production Considerations

### TLS/SSL

```python
# Server with TLS
server_credentials = grpc.ssl_server_credentials(
    private_key_certificate_chain_pairs=[
        (open("server.key", "rb").read(), open("server.crt", "rb").read())
    ]
)
server.add_secure_port("[::]:50051", server_credentials)

# Client with TLS
channel_credentials = grpc.ssl_channel_credentials(
    root_certificates=open("ca.crt", "rb").read()
)
channel = grpc.secure_channel("api.example.com:443", channel_credentials)
```

### Interceptors (Middleware)

```python
# Server-side interceptor for logging + auth
class AuthInterceptor(grpc.ServerInterceptor):
    def intercept_service(self, continuation, handler_call_details):
        metadata = dict(handler_call_details.invocation_metadata)
        token = metadata.get("authorization", "").replace("Bearer ", "")

        if not token:
            def abort_handler(request, context):
                context.abort(grpc.StatusCode.UNAUTHENTICATED, "Missing token")
            return grpc.unary_unary_rpc_method_handler(abort_handler)

        # Verify token...
        return continuation(handler_call_details)

server = grpc.server(
    futures.ThreadPoolExecutor(max_workers=10),
    interceptors=[AuthInterceptor()]
)
```

### Deadlines and Timeouts

```python
# Client sets a deadline (timeout) for each call
try:
    user = stub.GetUser(
        pb2.GetUserRequest(id="user_001"),
        timeout=5.0  # 5 seconds — raises DEADLINE_EXCEEDED if exceeded
    )
except grpc.RpcError as e:
    if e.code() == grpc.StatusCode.DEADLINE_EXCEEDED:
        print("Request timed out — try again or fail fast")
```

### Retry with Exponential Backoff

```python
import time

def get_user_with_retry(stub, user_id: str, max_retries: int = 3) -> pb2.User:
    retryable_codes = {grpc.StatusCode.UNAVAILABLE, grpc.StatusCode.DEADLINE_EXCEEDED}

    for attempt in range(max_retries):
        try:
            return stub.GetUser(pb2.GetUserRequest(id=user_id), timeout=5.0)
        except grpc.RpcError as e:
            if e.code() in retryable_codes and attempt < max_retries - 1:
                wait = (2 ** attempt) + 0.1  # Exponential backoff: 1s, 2s, 4s
                print(f"Retry {attempt + 1}/{max_retries} after {wait:.1f}s — {e.code()}")
                time.sleep(wait)
            else:
                raise
```

---

## Key Takeaways

> Never edit generated files (`*_pb2.py`, `*_pb2_grpc.py`). Always regenerate from `.proto` when the schema changes.

> The servicer class (`UserServiceServicer`) implements the server logic. The stub (`UserServiceStub`) is the auto-generated client. The proto generates both.

> gRPC error handling is explicit — always check `e.code()` and handle `UNAVAILABLE` with retries. gRPC services in microservices environments are expected to retry transient failures.

> For server streaming, the client gets a regular Python iterator. For client streaming, the server gets a regular Python iterator. Bidirectional streaming is just two iterators running concurrently.

---

## Next Steps
→ Explore `../../OBSERVABILITY/` — How to monitor gRPC services with Prometheus + Grafana
→ Explore `../../LOAD_BALANCERS/` — Load balancing gRPC (requires HTTP/2-aware LB)
