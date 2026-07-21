# 01 — WebSocket Fundamentals

## The Problem with HTTP for Real-Time

HTTP is a **request-response** protocol. The client always initiates. The server can never push unsolicited data.

For real-time apps (chat, live prices, gaming) you need the server to push data. Three approaches evolved before WebSockets:

---

## Polling vs Long Polling vs SSE vs WebSockets

| Feature | Short Polling | Long Polling | Server-Sent Events | WebSockets |
|---------|--------------|-------------|-------------------|------------|
| Direction | Client → Server | Client → Server | Server → Client only | Full-duplex (both) |
| Connection | New per request | Held open, then new | Persistent, one-way | Persistent, two-way |
| Latency | High (poll interval) | Low | Low | Lowest |
| Overhead | High (HTTP headers each time) | Medium | Low | Very low (after handshake) |
| Server load | High | Medium | Low | Low |
| Browser support | Universal | Universal | Good (no IE) | Good (no IE) |
| Firewall friendly | Yes | Yes | Yes | Mostly (port 443) |
| Protocol | HTTP | HTTP | HTTP (text/event-stream) | WS / WSS |
| Use case | Simple status checks | Notifications | Live feeds, dashboards | Chat, gaming, collaboration |

> WebSockets are not always the right tool. SSE covers 80% of real-time use cases with less complexity.

---

## WebSocket Handshake — HTTP Upgrade

A WebSocket connection starts as a normal HTTP request then upgrades. This is how the protocol negotiation happens:

**Client Request:**
```
GET /chat HTTP/1.1
Host: server.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Sec-WebSocket-Protocol: chat, superchat
Origin: http://example.com
```

**Server Response (101 Switching Protocols):**
```
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
Sec-WebSocket-Protocol: chat
```

After this exchange the TCP connection stays open and both sides switch to the WebSocket framing protocol. No more HTTP.

The `Sec-WebSocket-Accept` value is calculated as:
```python
import base64, hashlib

GUID = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"
key = "dGhlIHNhbXBsZSBub25jZQ=="
accept = base64.b64encode(
    hashlib.sha1((key + GUID).encode()).digest()
).decode()
# Result: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

---

## WebSocket Frame Structure

After the handshake, data is sent in **frames** (not HTTP). Each frame has a binary header:

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-------+-+-------------+-------------------------------+
|F|R|R|R| opcode|M| Payload len |    Extended payload length    |
|I|S|S|S|  (4)  |A|     (7)     |            (16/64)            |
|N|V|V|V|       |S|             |   (if payload len==126/127)   |
| |1|2|3|       |K|             |                               |
+-+-+-+-+-------+-+-------------+-------------------------------+
|     Masking-key (4 bytes, present if MASK set to 1)          |
+-------------------------------+-------------------------------+
|                    Payload Data                               |
+---------------------------------------------------------------+
```

**Key fields:**
- **FIN**: 1 = final fragment, 0 = more fragments follow
- **Opcode**: type of frame
- **MASK**: client→server frames MUST be masked, server→client frames are NOT masked
- **Payload len**: 7 bits for length; 126 = next 2 bytes are length; 127 = next 8 bytes

**Opcodes:**
| Opcode | Meaning |
|--------|---------|
| 0x0 | Continuation frame |
| 0x1 | Text frame (UTF-8) |
| 0x2 | Binary frame |
| 0x8 | Close frame |
| 0x9 | Ping frame |
| 0xA | Pong frame |

---

## Full-Duplex Communication

```
CLIENT                                    SERVER
  |                                         |
  |--- HTTP GET /ws (Upgrade request) ----> |
  |<-- HTTP 101 Switching Protocols ------- |
  |                                         |
  |  [TCP connection stays open — both can send at any time]
  |                                         |
  |--- Text: "Hello!" ------------------>  |
  |<-- Text: "Hi there!" ---------------   |
  |                                         |
  |<-- Text: "Server push: price=$42" --   |  <-- no request needed
  |                                         |
  |--- Binary: [image data] ------------>  |
  |<-- Text: "Image received" ----------   |
  |                                         |
  |--- Close (code 1000) --------------->  |
  |<-- Close (code 1000) ---------------   |
  |                                         |
  [TCP connection terminated]
```

Both client and server can send messages **at any time**, independently of each other. This is what "full-duplex" means.

---

## WebSocket Lifecycle

```
CONNECT
   |
   v
[TCP Handshake]
   |
   v
[HTTP GET with Upgrade headers]
   |
   v
[Server sends 101] ─── FAIL ──> [Error: connection refused]
   |
   v
OPEN (onopen event fires)
   |
   v
MESSAGE EXCHANGE (onmessage events fire)
   |
   +──> [Client sends ping] ──> [Server sends pong] ──> [keepalive]
   |
   v
CLOSE (either side initiates)
   |
   v
[Close frame exchanged with close code]
   |
   v
CLOSED (onclose event fires)
```

---

## WebSocket Close Codes

| Code | Meaning | Notes |
|------|---------|-------|
| 1000 | Normal closure | Clean shutdown, no error |
| 1001 | Going away | Browser navigated away, server restart |
| 1002 | Protocol error | Malformed frame |
| 1003 | Unsupported data | e.g. binary when expecting text |
| 1005 | No status code | No close code was present (internal use) |
| 1006 | Abnormal closure | Connection dropped without close frame |
| 1007 | Invalid frame payload | Bad UTF-8 in text frame |
| 1008 | Policy violation | Generic policy error |
| 1009 | Message too big | |
| 1011 | Internal server error | Server-side unexpected error |
| 4000-4999 | Custom / application codes | You define these |

---

## Decision Tree: WebSockets vs SSE vs Polling

```
Do you need real-time data updates?
       |
      YES
       |
Do you need the CLIENT to send data to the server in real-time?
       |
    YES |                       NO
       |                        |
Do you need        Is order and delivery guarantee critical?
 sub-100ms                      |
  latency?                   YES |              NO
    |                           |               |
  YES |      NO                SSE         Short Polling
    |        |              (reconnects   (simple, cron-like)
WebSocket  WebSocket         automatically)
(gaming,   (chat, collab
 trading)   documents)

Special cases:
- Infrequent updates (< once/min)  → Polling
- Server-only push, many clients   → SSE (lower server overhead)
- Bidirectional, low latency       → WebSockets
- Browser doesn't support WS       → SSE fallback
```

---

## Scalability Challenges

### The Sticky Session Problem

WebSockets are **stateful** — the connection is tied to one server process. If you have 3 servers and a client connects to Server A, all their messages go through Server A.

```
           Load Balancer
          /      |       \
    Server A   Server B   Server C
    (Alice)   (Bob)      (Carol)

Alice sends "Hello Bob" → goes to Server A
Server A has no idea where Bob is!
```

**Solution 1: Sticky Sessions (Session Affinity)**
Load balancer routes the same client always to the same server using IP hash or cookie.

Problem: uneven load, server restart loses all connections on that node.

**Solution 2: Pub/Sub Across Servers (Redis)**

```
           Load Balancer
          /      |       \
    Server A   Server B   Server C
        \          |        /
         \         |       /
          +----> Redis <---+
                Pub/Sub
                Channel

Alice (on A) sends to room "general"
  → Server A publishes to Redis channel "room:general"
  → All servers subscribed to "room:general" receive it
  → Server B sends it to Bob, Server C sends it to Carol
```

---

## Redis Pub/Sub for WebSocket Scaling

```
                    ┌──────────────────────────────────┐
                    │         REDIS SERVER              │
                    │  Channel: room:general            │
                    │  Channel: room:gaming             │
                    │  Channel: user:alice              │
                    └────────────┬─────────────────────┘
                                 │  Pub/Sub
           ┌─────────────────────┼──────────────────────┐
           │                     │                      │
    ┌──────▼──────┐      ┌───────▼─────┐      ┌────────▼────┐
    │  WS Server 1│      │  WS Server 2│      │ WS Server 3 │
    │  (Alice)    │      │  (Bob)      │      │  (Carol)    │
    │  subscribe  │      │  subscribe  │      │  subscribe  │
    │  publish    │      │  publish    │      │  publish    │
    └─────────────┘      └─────────────┘      └─────────────┘
           │                     │                      │
        Alice                   Bob                   Carol
      (Browser)              (Browser)              (Browser)
```

**Flow:**
1. Alice connects to Server 1, Server 1 subscribes to `room:general` in Redis
2. Alice sends "Hello" → Server 1 publishes `{room: "general", msg: "Hello"}` to Redis
3. Redis delivers to all subscribers (Server 1, 2, 3)
4. Server 2 sees it, sends to Bob; Server 3 sends to Carol
5. Server 1 also sends it back to Alice (or deduplicates)

---

## Key Takeaways

> WebSockets solve the problem of full-duplex real-time communication but introduce statefulness that makes horizontal scaling non-trivial.

> The Redis pub/sub pattern is the standard solution: keep WebSocket state per-server, use Redis as the message bus between servers.

> SSE is simpler and often enough — use WebSockets only when you genuinely need client-to-server streaming.

---

## Next Steps
→ `02_PROJECT_REALTIME_CHAT.md` — Build a full chat app with FastAPI + WebSockets
