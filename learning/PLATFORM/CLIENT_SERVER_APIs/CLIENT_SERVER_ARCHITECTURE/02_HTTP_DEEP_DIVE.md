# 02 — HTTP Deep Dive

Parent: [[../00_INDEX]]

---

## HTTP Version Comparison

| Feature | HTTP/1.0 | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---------|----------|----------|--------|--------|
| Year | 1996 | 1997 | 2015 | 2022 |
| Connection per request | Yes (new TCP per request) | No (keep-alive default) | No (multiplexed) | No (multiplexed) |
| Pipelining | No | Yes (rarely used) | Native multiplexing | Native multiplexing |
| Header compression | No | No | HPACK | QPACK |
| Server push | No | No | Yes | Yes |
| Transport | TCP | TCP | TCP | QUIC (UDP-based) |
| Head-of-line blocking | Per connection | Per connection | Per connection (TCP) | Eliminated |
| TLS | Optional | Optional | Effectively required | Required |
| Binary protocol | No (text) | No (text) | Yes (frames) | Yes (frames) |

**HTTP/1.1** is still the most common version you'll work with day-to-day.

**HTTP/2** matters for browser-facing APIs with many small requests (loads resources in parallel over one connection).

**HTTP/3** uses QUIC (UDP) to eliminate TCP's head-of-line blocking — one dropped packet in HTTP/2 blocks the entire connection because TCP retransmits in order. QUIC handles streams independently.

> For your backend API, the HTTP version is usually handled by Nginx/Caddy in front of your app. Your FastAPI app speaks HTTP/1.1 to Nginx; Nginx speaks HTTP/2 to the client.

---

## Anatomy of an HTTP Request

```
POST /api/tasks?priority=high HTTP/1.1          ← Request Line
Host: api.example.com                           ← Headers (start)
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
Accept: application/json
Content-Length: 47
User-Agent: curl/7.88.1
Connection: keep-alive                          ← Headers (end)
                                                ← Blank line (CRLF) — separates headers from body
{"title": "Buy milk", "due_date": "2026-04-05"} ← Body (only for POST/PUT/PATCH)
```

**Breaking it down:**

| Part | What it is | Example |
|------|-----------|---------|
| Method | HTTP verb — what operation to perform | `POST` |
| Path | Resource being targeted | `/api/tasks` |
| Query string | Optional key-value params after `?` | `?priority=high` |
| HTTP version | Protocol version | `HTTP/1.1` |
| Host header | Required in HTTP/1.1 — which virtual host | `api.example.com` |
| Content-Type | Format of the request body | `application/json` |
| Authorization | Credentials (Bearer token, Basic auth, etc.) | `Bearer eyJ...` |
| Content-Length | Size of body in bytes | `47` |
| Blank line | Mandatory separator — two CRLFs | `\r\n\r\n` |
| Body | Data being sent (absent for GET, HEAD) | JSON payload |

---

## Anatomy of an HTTP Response

```
HTTP/1.1 201 Created                            ← Status Line
Content-Type: application/json                  ← Headers (start)
Content-Length: 89
Location: /api/tasks/42
X-Request-ID: f4a3b2c1-1234-5678-abcd-ef0123456789
Cache-Control: no-store
Date: Tue, 01 Apr 2026 10:00:00 GMT             ← Headers (end)
                                                ← Blank line
{                                               ← Body
  "id": 42,
  "title": "Buy milk",
  "due_date": "2026-04-05",
  "created_at": "2026-04-01T10:00:00Z"
}
```

**Breaking it down:**

| Part | What it is |
|------|-----------|
| HTTP version | Version the server is responding with |
| Status code | 3-digit number indicating outcome |
| Reason phrase | Human-readable status (ignored by machines) |
| Content-Type | Format of the response body |
| Content-Length | Size of body (lets client know when to stop reading) |
| Location | Where the new resource lives (used with 201 Created, 301/302 redirects) |
| X-Request-ID | Custom header — useful for tracing requests across logs |
| Cache-Control | How (or whether) this response can be cached |
| Blank line | Mandatory separator |
| Body | The actual response data — JSON, HTML, binary, etc. |

---

## HTTP Methods

| Method | Safe? | Idempotent? | Has Body? | Use case |
|--------|-------|-------------|-----------|---------|
| GET | Yes | Yes | No | Retrieve a resource |
| HEAD | Yes | Yes | No | Like GET but no body — check headers, existence |
| OPTIONS | Yes | Yes | No | Ask what methods a resource supports (used in CORS preflight) |
| POST | No | No | Yes | Create a resource, trigger an action |
| PUT | No | Yes | Yes | Replace a resource entirely (full update) |
| PATCH | No | No* | Yes | Partially update a resource |
| DELETE | No | Yes | Sometimes | Delete a resource |
| CONNECT | No | No | No | Establish a tunnel (used by HTTPS proxies) |
| TRACE | No | Yes | No | Echo the request back (debugging, rarely used) |

> **Safe** = has no side effects on server state. GET should never modify data.
> **Idempotent** = calling it N times has the same effect as calling it once. DELETE /tasks/5 called 10 times: first call deletes it, subsequent calls get 404 — but the state is the same after all 10 calls.
> *PATCH idempotency depends on implementation. `PATCH /tasks/1 {"status": "done"}` is idempotent. `PATCH /counter {"increment": 1}` is not.

**PUT vs PATCH:**
```
# PUT — replace the whole resource
PUT /tasks/42
{ "title": "New title", "status": "done", "due_date": "2026-04-10" }
# All fields required — missing fields get overwritten to null/default

# PATCH — update only what you send
PATCH /tasks/42
{ "status": "done" }
# Only status changes; title and due_date stay as-is
```

---

## HTTP Status Codes

### 1xx — Informational

Rarely seen by application developers.

| Code | Name | When |
|------|------|------|
| 100 | Continue | Server received headers, client can send body |
| 101 | Switching Protocols | Used when upgrading to WebSocket |

### 2xx — Success

| Code | Name | When |
|------|------|------|
| 200 | OK | Standard success for GET, PUT, PATCH, DELETE |
| 201 | Created | POST created a new resource; include `Location` header |
| 202 | Accepted | Request accepted but processing is async (job queued) |
| 204 | No Content | Success but no body (DELETE, PATCH with no return) |

### 3xx — Redirection

| Code | Name | When |
|------|------|------|
| 301 | Moved Permanently | Resource has permanently moved (browser caches this) |
| 302 | Found | Temporary redirect |
| 304 | Not Modified | Client's cached version is still valid (with ETag/Last-Modified) |
| 307 | Temporary Redirect | Like 302 but preserves the HTTP method |
| 308 | Permanent Redirect | Like 301 but preserves the HTTP method |

> 301 vs 307: if you POST to a 301, most browsers will change it to a GET for the redirect. 307 tells the client to POST again to the new URL. This matters for form submissions.

### 4xx — Client Errors

| Code | Name | When |
|------|------|------|
| 400 | Bad Request | Malformed request syntax, invalid JSON, missing required fields |
| 401 | Unauthorized | Not authenticated — "you need to log in" |
| 403 | Forbidden | Authenticated but not allowed — "you can't do this" |
| 404 | Not Found | Resource doesn't exist |
| 405 | Method Not Allowed | Route exists but not for this method (GET on a POST-only endpoint) |
| 409 | Conflict | Request conflicts with current state (duplicate username, version mismatch) |
| 410 | Gone | Resource existed but was permanently deleted |
| 422 | Unprocessable Entity | Request is well-formed but semantically invalid (FastAPI uses this for Pydantic errors) |
| 429 | Too Many Requests | Rate limit exceeded |

> 401 vs 403 confusion: 401 = "I don't know who you are". 403 = "I know who you are but you can't do this". If someone is logged in and tries to access another user's data, that's 403, not 401.

### 5xx — Server Errors

| Code | Name | When |
|------|------|------|
| 500 | Internal Server Error | Unhandled exception — something broke in your code |
| 502 | Bad Gateway | Reverse proxy got a bad response from the upstream app server |
| 503 | Service Unavailable | Server is overloaded or down for maintenance |
| 504 | Gateway Timeout | Reverse proxy timed out waiting for the upstream app |

> 502 and 504 are almost always Nginx/load-balancer errors. If you see them, check if your app server (Gunicorn, Uvicorn) is actually running.

---

## HTTP Headers

### Common Request Headers

| Header | Purpose | Example |
|--------|---------|---------|
| `Host` | Required in HTTP/1.1 — target server | `api.example.com` |
| `Authorization` | Credentials | `Bearer eyJhb...` / `Basic dXNlcjpwYXNz` |
| `Content-Type` | Format of request body | `application/json` |
| `Accept` | What formats the client can handle | `application/json, text/html` |
| `Accept-Encoding` | What compression the client supports | `gzip, deflate, br` |
| `Accept-Language` | Preferred response language | `en-US,en;q=0.9` |
| `User-Agent` | Client software identifier | `curl/7.88.1` |
| `Referer` | Page that led to this request | `https://example.com/page` |
| `Cookie` | Send stored cookies | `session=abc123; theme=dark` |
| `If-None-Match` | Conditional get — only return if ETag changed | `"abc123def456"` |
| `X-Request-ID` | Client-generated trace ID | `f4a3b2c1-...` |

### Common Response Headers

| Header | Purpose | Example |
|--------|---------|---------|
| `Content-Type` | Format of response body | `application/json` |
| `Content-Length` | Body size in bytes | `247` |
| `Content-Encoding` | Compression used | `gzip` |
| `Cache-Control` | Caching directives | `max-age=3600, public` |
| `ETag` | Version identifier for the resource | `"abc123def456"` |
| `Last-Modified` | When resource was last changed | `Tue, 01 Apr 2026 10:00:00 GMT` |
| `Location` | Redirect target or created resource URL | `/api/tasks/42` |
| `Set-Cookie` | Set a cookie on the client | `session=abc123; HttpOnly; Secure` |
| `WWW-Authenticate` | Required auth method (sent with 401) | `Bearer realm="api"` |
| `X-Rate-Limit-Remaining` | Custom — how many requests left | `97` |
| `Access-Control-Allow-Origin` | CORS — who can access this | `https://app.example.com` |
| `Strict-Transport-Security` | HSTS — force HTTPS | `max-age=31536000` |

---

## HTTPS / TLS Handshake

HTTPS = HTTP over TLS. TLS handles authentication (you're talking to the real server) and encryption (nobody in between can read the data).

```
CLIENT                                          SERVER
  │                                               │
  │──── ClientHello ─────────────────────────────►│
  │     TLS version: 1.3                          │
  │     Cipher suites supported: [AES-256, ...]   │
  │     Client random: [32 bytes]                 │
  │                                               │
  │◄─── ServerHello ──────────────────────────────│
  │     Chosen cipher: AES-256-GCM-SHA384         │
  │     Server random: [32 bytes]                 │
  │     Session ID                                │
  │                                               │
  │◄─── Certificate ──────────────────────────────│
  │     Server's public key + cert chain          │
  │     Signed by trusted CA (Let's Encrypt, etc) │
  │                                               │
  │  [Client verifies cert against trusted CAs]   │
  │  [Client generates pre-master secret]         │
  │  [Both derive session keys from randoms]      │
  │                                               │
  │──── ClientKeyExchange ───────────────────────►│
  │     Pre-master secret (encrypted with         │
  │     server's public key)                      │
  │                                               │
  │──── ChangeCipherSpec ────────────────────────►│
  │──── Finished (encrypted) ───────────────────►│
  │                                               │
  │◄─── ChangeCipherSpec ─────────────────────────│
  │◄─── Finished (encrypted) ─────────────────────│
  │                                               │
  │  [Handshake complete — symmetric key agreed]  │
  │                                               │
  │──── GET /api/tasks HTTP/1.1 (encrypted) ─────►│
  │◄─── 200 OK { ... } (encrypted) ───────────────│
```

> TLS 1.3 simplified this — it reduces the handshake to 1 round-trip (vs 2 in TLS 1.2). For repeated connections, TLS 1.3 supports 0-RTT resumption.

**What the certificate proves:** The server has a certificate issued by a Certificate Authority (CA) that your OS/browser trusts. The cert says "this public key belongs to api.example.com". CA's signature proves they verified domain ownership. Man-in-the-middle attackers can't fake this without the CA signing their cert too.

---

## Cookies and Sessions

### Cookies

Server sends `Set-Cookie` header. Client stores it and sends it back on every subsequent request to that domain.

```http
# Server sets it:
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Strict; Max-Age=86400

# Client sends it back automatically:
GET /dashboard HTTP/1.1
Cookie: session_id=abc123
```

**Cookie flags:**
| Flag | Effect |
|------|--------|
| `HttpOnly` | JavaScript can't read this cookie (prevents XSS stealing sessions) |
| `Secure` | Only sent over HTTPS |
| `SameSite=Strict` | Only sent for same-site requests (prevents CSRF) |
| `SameSite=Lax` | Sent for top-level navigations from other sites |
| `Max-Age=N` | Expires after N seconds |
| `Domain=.example.com` | Sent to all subdomains of example.com |

### Sessions

Session = server-side state keyed by a session ID stored in a cookie.

```
Client                     App Server              Redis
  │── GET /dashboard ──────►│                        │
  │   Cookie: sid=abc123     │── GET sid:abc123 ─────►│
  │                          │◄── { user_id: 7, ... } │
  │◄── 200 + dashboard data ─│                        │
```

vs JWT: JWT is self-contained (server doesn't look anything up), but you can't invalidate a JWT before it expires. Sessions can be invalidated by deleting the Redis key.

---

## CORS (Cross-Origin Resource Sharing)

The browser enforces a **Same-Origin Policy**: JavaScript on `app.example.com` can't make requests to `api.other.com` by default. CORS is the mechanism to explicitly allow cross-origin requests.

**Origins are compared by:** scheme + domain + port. `http://example.com` and `https://example.com` are different origins.

### Simple requests (no preflight)

GET/POST with basic headers. Browser adds `Origin` header; server must respond with `Access-Control-Allow-Origin`.

```http
# Request
GET /api/data HTTP/1.1
Origin: https://app.example.com

# Response — if server allows it
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://app.example.com
```

### Preflight (OPTIONS request)

For requests with custom headers, non-simple methods, or JSON body — browser sends a preflight first.

```http
# Browser sends preflight automatically
OPTIONS /api/tasks HTTP/1.1
Origin: https://app.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: Content-Type, Authorization

# Server must respond to the preflight
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Max-Age: 86400

# Then browser sends the actual request
POST /api/tasks HTTP/1.1
Origin: https://app.example.com
Content-Type: application/json
...
```

> CORS is browser-enforced only. curl and server-to-server calls are not affected by CORS. If your API works with curl but not from the browser, it's a CORS issue.

---

## Connection Keep-Alive and Pipelining

### Keep-Alive (HTTP/1.1 default)

HTTP/1.0 opened a new TCP connection for every request. HTTP/1.1 reuses the same TCP connection for multiple requests.

```
HTTP/1.0:
  TCP connect → GET /html → TCP close
  TCP connect → GET /css  → TCP close
  TCP connect → GET /js   → TCP close

HTTP/1.1 Keep-Alive:
  TCP connect → GET /html → GET /css → GET /js → TCP close (eventually)
  (requests still sequential, but no TCP setup overhead per request)
```

### Pipelining

Send multiple requests without waiting for responses — responses come back in order. Rarely used in practice because head-of-line blocking: if request 1's response is slow, requests 2 and 3 are stuck.

### HTTP/2 Multiplexing

Proper solution to pipelining's problems. Multiple requests/responses interleaved on the same connection in independent streams. A slow response in stream 3 doesn't block streams 1, 2, 4.

```
HTTP/2 connection:
  ├── Stream 1: GET /api/user     → ... 200 OK (user data)
  ├── Stream 2: GET /api/tasks    → ... 200 OK (tasks) [arrives before stream 1]
  └── Stream 3: GET /api/settings → ... 200 OK (settings)
```

---

## Summary

- HTTP is a text-based, stateless, request-response protocol (HTTP/2+ use binary frames)
- Every request has: method, path, headers, optional body
- Every response has: status code, headers, optional body
- Correct status codes matter for caching, client behavior, and debugging
- TLS adds encryption and server identity verification on top of TCP
- CORS is a browser security feature — configure it in your server, not your client code
- Keep-alive (HTTP/1.1) and multiplexing (HTTP/2) reduce TCP connection overhead
