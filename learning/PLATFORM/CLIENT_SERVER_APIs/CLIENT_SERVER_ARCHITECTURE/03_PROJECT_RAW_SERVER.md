# 03 — Project: Build a Raw HTTP Server in Python

Parent: [[../00_INDEX]]

> Goal: understand what HTTP actually is at the wire level by implementing it yourself. No frameworks, no `requests` library. Raw TCP sockets.

---

## What we're building

```
Client (curl)                   Our Server (Python socket)
     │                                    │
     │── TCP connect ─────────────────────►│
     │── "GET /hello HTTP/1.1\r\n..." ────►│  raw bytes
     │                                    │  parse manually
     │◄── "HTTP/1.1 200 OK\r\n..." ────────│  build manually
     │── TCP close ──────────────────────►│
```

The full project has 4 stages:

1. Bare TCP echo server (understand socket API)
2. Parse an HTTP request from raw bytes
3. Return a valid HTTP response
4. Add routing and POST body parsing

Then: same thing with Python's `http.server` stdlib.

---

## Stage 1: Bare TCP Server

```python
# server_v1.py — echo whatever the client sends
import socket

HOST = "127.0.0.1"
PORT = 8080

# socket.AF_INET  = IPv4
# socket.SOCK_STREAM = TCP (vs SOCK_DGRAM for UDP)
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# SO_REUSEADDR lets you restart the server immediately without waiting for
# the OS to release the port (avoids "Address already in use" errors)
server_socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)

# Bind: claim this address/port
server_socket.bind((HOST, PORT))

# Listen: start accepting connections, queue up to 5 pending connections
server_socket.listen(5)
print(f"Listening on {HOST}:{PORT}")

while True:
    # accept() blocks until a client connects
    # Returns a new socket for THIS specific connection + client address
    client_socket, client_address = server_socket.accept()
    print(f"Connection from {client_address}")

    # recv(4096) = read up to 4096 bytes
    data = client_socket.recv(4096)
    print(f"Received:\n{data.decode()}")

    # Echo it back
    client_socket.send(data)

    # Close this client's connection (not the server socket)
    client_socket.close()
```

Test it:
```bash
python server_v1.py &
curl -v http://127.0.0.1:8080/hello
# You'll see curl's output and the server prints the raw HTTP request
```

What you'll see the server receive:
```
GET /hello HTTP/1.1\r\n
Host: 127.0.0.1:8080\r\n
User-Agent: curl/7.88.1\r\n
Accept: */*\r\n
\r\n
```

---

## Stage 2: Parse the HTTP Request

An HTTP request is:
1. Request line: `METHOD PATH HTTP/VERSION\r\n`
2. Headers: `Header-Name: value\r\n` (zero or more)
3. Blank line: `\r\n` (marks end of headers)
4. Body: raw bytes (only for POST/PUT/PATCH)

```python
# http_parser.py

def parse_request(raw_bytes: bytes) -> dict:
    """
    Parse raw HTTP request bytes into a structured dict.
    Returns: { method, path, query_string, http_version, headers, body }
    """
    # Decode to string — HTTP headers are always ASCII/UTF-8 text
    raw = raw_bytes.decode("utf-8", errors="replace")

    # Split headers section from body at the blank line (\r\n\r\n)
    if "\r\n\r\n" in raw:
        headers_section, body = raw.split("\r\n\r\n", 1)
    else:
        headers_section = raw
        body = ""

    # Split into individual lines
    lines = headers_section.split("\r\n")

    # First line is always the request line
    request_line = lines[0]
    parts = request_line.split(" ")
    method = parts[0]           # e.g. "GET"
    full_path = parts[1]        # e.g. "/tasks?status=open"
    http_version = parts[2]     # e.g. "HTTP/1.1"

    # Split path from query string
    if "?" in full_path:
        path, query_string = full_path.split("?", 1)
    else:
        path = full_path
        query_string = ""

    # Parse headers (everything after the request line)
    headers = {}
    for line in lines[1:]:
        if ": " in line:
            key, value = line.split(": ", 1)
            headers[key.lower()] = value  # normalize to lowercase

    return {
        "method": method,
        "path": path,
        "query_string": query_string,
        "http_version": http_version,
        "headers": headers,
        "body": body,
    }


# Test the parser
if __name__ == "__main__":
    sample = (
        b"POST /tasks?priority=high HTTP/1.1\r\n"
        b"Host: localhost:8080\r\n"
        b"Content-Type: application/json\r\n"
        b"Content-Length: 28\r\n"
        b"\r\n"
        b'{"title": "Buy milk"}'
    )
    result = parse_request(sample)
    print(result)
    # {'method': 'POST', 'path': '/tasks', 'query_string': 'priority=high',
    #  'http_version': 'HTTP/1.1',
    #  'headers': {'host': 'localhost:8080', 'content-type': 'application/json', 'content-length': '28'},
    #  'body': '{"title": "Buy milk"}'}
```

---

## Stage 3: Build HTTP Responses

An HTTP response is:
1. Status line: `HTTP/VERSION STATUS_CODE REASON\r\n`
2. Headers: `Header-Name: value\r\n`
3. Blank line: `\r\n`
4. Body: the content

```python
# http_response.py
import json

def build_response(
    status_code: int,
    body: str | dict | None = None,
    content_type: str = "application/json",
    extra_headers: dict = None,
) -> bytes:
    """
    Build a raw HTTP/1.1 response as bytes.
    """
    # Map common status codes to their reason phrases
    STATUS_REASONS = {
        200: "OK",
        201: "Created",
        204: "No Content",
        400: "Bad Request",
        404: "Not Found",
        405: "Method Not Allowed",
        500: "Internal Server Error",
    }
    reason = STATUS_REASONS.get(status_code, "Unknown")

    # Serialize body
    if body is None:
        body_bytes = b""
    elif isinstance(body, dict) or isinstance(body, list):
        body_bytes = json.dumps(body).encode("utf-8")
    else:
        body_bytes = str(body).encode("utf-8")

    # Assemble headers
    headers = {
        "Content-Type": content_type,
        "Content-Length": str(len(body_bytes)),
        "Connection": "close",
    }
    if extra_headers:
        headers.update(extra_headers)

    # Build the response string
    status_line = f"HTTP/1.1 {status_code} {reason}\r\n"
    header_lines = "".join(f"{k}: {v}\r\n" for k, v in headers.items())
    response = status_line + header_lines + "\r\n"

    # Combine headers (text) + body (bytes)
    return response.encode("utf-8") + body_bytes


# Examples
if __name__ == "__main__":
    r = build_response(200, {"id": 1, "title": "Buy milk"})
    print(r.decode())
    # HTTP/1.1 200 OK
    # Content-Type: application/json
    # Content-Length: 28
    # Connection: close
    #
    # {"id": 1, "title": "Buy milk"}
```

---

## Stage 4: Full Server with Routing and POST

```python
# server_v2.py — full HTTP server with routing
import socket
import json
from http_parser import parse_request
from http_response import build_response

HOST = "127.0.0.1"
PORT = 8080

# In-memory "database"
tasks = {}
next_id = 1

# ── Route Handlers ───────────────────────────────────────────────────────────

def handle_get_tasks(request: dict) -> bytes:
    """GET /tasks — return all tasks"""
    return build_response(200, list(tasks.values()))


def handle_post_tasks(request: dict) -> bytes:
    """POST /tasks — create a new task"""
    global next_id
    try:
        data = json.loads(request["body"])
    except json.JSONDecodeError:
        return build_response(400, {"error": "Invalid JSON"})

    if "title" not in data:
        return build_response(400, {"error": "'title' field required"})

    task = {
        "id": next_id,
        "title": data["title"],
        "done": False,
    }
    tasks[next_id] = task
    next_id += 1

    return build_response(
        201,
        task,
        extra_headers={"Location": f"/tasks/{task['id']}"},
    )


def handle_get_task(request: dict, task_id: int) -> bytes:
    """GET /tasks/{id}"""
    task = tasks.get(task_id)
    if task is None:
        return build_response(404, {"error": f"Task {task_id} not found"})
    return build_response(200, task)


def handle_delete_task(request: dict, task_id: int) -> bytes:
    """DELETE /tasks/{id}"""
    if task_id not in tasks:
        return build_response(404, {"error": f"Task {task_id} not found"})
    del tasks[task_id]
    return build_response(204)


# ── Router ───────────────────────────────────────────────────────────────────

def route(request: dict) -> bytes:
    """
    Match the request method + path to a handler.
    Returns raw HTTP response bytes.
    """
    method = request["method"]
    path = request["path"]

    # Exact routes
    if path == "/tasks":
        if method == "GET":
            return handle_get_tasks(request)
        elif method == "POST":
            return handle_post_tasks(request)
        else:
            return build_response(405, {"error": f"Method {method} not allowed"})

    # Parameterized routes: /tasks/{id}
    parts = path.split("/")  # ['', 'tasks', '42']
    if len(parts) == 3 and parts[1] == "tasks":
        try:
            task_id = int(parts[2])
        except ValueError:
            return build_response(400, {"error": "Task ID must be an integer"})

        if method == "GET":
            return handle_get_task(request, task_id)
        elif method == "DELETE":
            return handle_delete_task(request, task_id)
        else:
            return build_response(405, {"error": f"Method {method} not allowed"})

    # Nothing matched
    return build_response(404, {"error": f"Route {method} {path} not found"})


# ── Main Server Loop ─────────────────────────────────────────────────────────

def serve():
    server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    server_socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    server_socket.bind((HOST, PORT))
    server_socket.listen(5)
    print(f"Server running on http://{HOST}:{PORT}")

    while True:
        client_socket, addr = server_socket.accept()
        try:
            # Read the request — in production you'd loop until \r\n\r\n
            raw = client_socket.recv(4096)
            if not raw:
                continue

            request = parse_request(raw)
            print(f"{request['method']} {request['path']}")

            response = route(request)
            client_socket.send(response)

        except Exception as e:
            # Don't let one bad request kill the server
            error_response = build_response(500, {"error": str(e)})
            client_socket.send(error_response)
        finally:
            client_socket.close()


if __name__ == "__main__":
    serve()
```

---

## Test with curl

```bash
# Start the server
python server_v2.py

# Create tasks
curl -s -X POST http://127.0.0.1:8080/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Buy milk"}'
# {"id": 1, "title": "Buy milk", "done": false}

curl -s -X POST http://127.0.0.1:8080/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Call dentist"}'
# {"id": 2, "title": "Call dentist", "done": false}

# List all tasks
curl -s http://127.0.0.1:8080/tasks
# [{"id": 1, "title": "Buy milk", "done": false}, {"id": 2, ...}]

# Get one task
curl -s http://127.0.0.1:8080/tasks/1
# {"id": 1, "title": "Buy milk", "done": false}

# Try a 404
curl -s http://127.0.0.1:8080/tasks/99
# {"error": "Task 99 not found"}

# Delete a task
curl -s -X DELETE http://127.0.0.1:8080/tasks/1
# (empty 204 response)

# Bad JSON
curl -s -X POST http://127.0.0.1:8080/tasks \
  -H "Content-Type: application/json" \
  -d 'not json'
# {"error": "Invalid JSON"}

# See full headers
curl -v http://127.0.0.1:8080/tasks
```

---

## Known Limitations of Our Raw Server

This server is educational — here's what production servers handle that ours doesn't:

| Issue | Problem | Real solution |
|-------|---------|--------------|
| Single-threaded | One request at a time, all others queue | Threads, async I/O, or multiprocessing |
| Incomplete reads | `recv(4096)` might not get the full request | Loop reading until `\r\n\r\n` then read Content-Length more bytes |
| Large requests | 4096 byte limit on request | Chunked reading with buffer |
| Slow clients | Blocking on a slow sender | `select()` / `epoll` / async sockets |
| No keep-alive | Connection closed after every request | Loop within the connection; parse multiple requests |
| No TLS | All traffic in plaintext | Use `ssl.wrap_socket()` or put Nginx in front |

---

## Same Thing with Python's `http.server` stdlib

Python ships with `http.server` which handles all the raw socket/HTTP parsing for you:

```python
# server_stdlib.py
from http.server import HTTPServer, BaseHTTPRequestHandler
import json

tasks = {}
next_id = 1


class TaskHandler(BaseHTTPRequestHandler):
    """
    BaseHTTPRequestHandler gives us:
      self.command     → HTTP method ("GET", "POST", etc.)
      self.path        → request path ("/tasks")
      self.headers     → parsed headers dict
      self.rfile       → file-like object to read request body
      self.send_response(code)
      self.send_header(key, value)
      self.end_headers()
      self.wfile       → file-like object to write response body
    """

    def do_GET(self):
        if self.path == "/tasks":
            self._json_response(200, list(tasks.values()))
        elif self.path.startswith("/tasks/"):
            try:
                task_id = int(self.path.split("/")[2])
                task = tasks.get(task_id)
                if task:
                    self._json_response(200, task)
                else:
                    self._json_response(404, {"error": "Not found"})
            except (ValueError, IndexError):
                self._json_response(400, {"error": "Invalid ID"})
        else:
            self._json_response(404, {"error": "Not found"})

    def do_POST(self):
        global next_id
        if self.path == "/tasks":
            # Read body based on Content-Length header
            content_length = int(self.headers.get("Content-Length", 0))
            body = self.rfile.read(content_length)

            try:
                data = json.loads(body)
            except json.JSONDecodeError:
                self._json_response(400, {"error": "Invalid JSON"})
                return

            if "title" not in data:
                self._json_response(400, {"error": "'title' required"})
                return

            task = {"id": next_id, "title": data["title"], "done": False}
            tasks[next_id] = task
            next_id += 1
            self._json_response(201, task)
        else:
            self._json_response(404, {"error": "Not found"})

    def _json_response(self, status: int, data: dict | list):
        """Helper to send a JSON response"""
        body = json.dumps(data).encode("utf-8")
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    # Suppress the default request logging (optional)
    def log_message(self, format, *args):
        print(f"{self.command} {self.path} → {args[1]}")


if __name__ == "__main__":
    server = HTTPServer(("127.0.0.1", 8081), TaskHandler)
    print("Serving on http://127.0.0.1:8081")
    server.serve_forever()
```

```bash
python server_stdlib.py

curl -s -X POST http://127.0.0.1:8081/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Walk the dog"}'

curl -s http://127.0.0.1:8081/tasks
```

---

## What you learned

By building this from scratch:
- HTTP is text (with binary body support) sent over a TCP stream
- The blank line separating headers from body is not optional — it's how the client/server knows where headers end
- `Content-Length` is critical: without it, you can't know when the body is done
- Routing is just string matching on method + path
- Every framework (FastAPI, Django, Flask) is ultimately doing what `server_v2.py` does, just with many more features and production hardening on top
