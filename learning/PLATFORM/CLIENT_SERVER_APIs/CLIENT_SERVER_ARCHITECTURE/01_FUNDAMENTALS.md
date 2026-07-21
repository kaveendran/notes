# 01 — Client-Server Architecture: Fundamentals

Parent: [[../00_INDEX]]

---

## What is the Client-Server Model?

Two roles in every networked communication:

- **Client**: initiates the conversation, makes requests, consumes responses
- **Server**: listens for requests, processes them, returns responses

The client always starts the exchange. The server never pushes unsolicited data in a basic client-server model (WebSockets break this rule — that's why they're special).

```
  CLIENT                          SERVER
  ──────                          ──────
  Browser                         Nginx / App
  Mobile App          ─────►      FastAPI / Express
  CLI tool (curl)    request       Flask / Rails
  Another service   ◄─────        Spring Boot
                    response
```

> The "server" is just a program that opens a port, waits, and handles what arrives. A server and client can run on the same machine.

---

## Types of Clients

| Client type | Examples | Characteristics |
|-------------|----------|----------------|
| Browser | Chrome, Firefox, Safari | Renders HTML/CSS/JS, auto-handles cookies, CORS enforced |
| Mobile app | iOS app, Android app | Custom HTTP client, controls its own TLS verification |
| CLI tool | curl, wget, httpie | Great for testing, no automatic state management |
| Server-to-server | Python requests, Go http.Client | Service A calling Service B — very common in microservices |
| Embedded/IoT | Firmware making HTTP calls | Often constrained environments, no full TLS stack |

---

## Types of Servers

| Server type | Role | Examples |
|-------------|------|----------|
| Web server | Serves static files, terminates HTTP | Nginx, Apache |
| Application server | Runs business logic | Gunicorn+FastAPI, Node.js, Tomcat |
| Database server | Stores and retrieves data | PostgreSQL, MySQL, MongoDB |
| Cache server | Stores computed results in memory | Redis, Memcached |
| Message broker | Queues async work | RabbitMQ, Kafka |
| Reverse proxy | Sits in front of app servers, routes/balances | Nginx, Caddy, Traefik |

In real production systems, a single "server" role is often split across all of the above.

---

## The 3-Tier Architecture

The standard pattern for web applications. Each tier has a distinct responsibility.

```
┌─────────────────────────────────────────────────────────┐
│                   TIER 1: PRESENTATION                   │
│   Browser / Mobile App / CLI                             │
│   Renders UI, sends user actions as HTTP requests        │
└──────────────────────┬──────────────────────────────────┘
                       │  HTTP requests
                       ▼
┌─────────────────────────────────────────────────────────┐
│                  TIER 2: APPLICATION                     │
│   App Server (FastAPI, Express, Django)                  │
│   Business logic, auth, validation, orchestration        │
│   Reads/writes to the data tier                          │
└──────────────────────┬──────────────────────────────────┘
                       │  SQL queries / ORM calls
                       ▼
┌─────────────────────────────────────────────────────────┐
│                    TIER 3: DATA                          │
│   Database (PostgreSQL), Cache (Redis), Blob Store (S3)  │
│   Persistent storage, query processing                   │
└─────────────────────────────────────────────────────────┘
```

**Why separate tiers?**
- You can scale each independently (add more app servers without touching the DB)
- You can swap the DB without touching the frontend
- Security: only the app server touches the database, not the client directly

> A "2-tier" architecture skips the app server — the client talks directly to the database. You see this in some legacy desktop apps. It's bad practice for public-facing apps because it exposes your database.

---

## Stateless vs Stateful Servers

### Stateless

The server holds **zero memory of previous requests**. Every request is self-contained and must carry all the information the server needs to fulfill it.

```
Request 1:  GET /profile  Authorization: Bearer eyJhb...  → server handles
Request 2:  GET /profile  Authorization: Bearer eyJhb...  → server handles same way
                                                              (doesn't "remember" request 1)
```

**Benefits:**
- Any instance can handle any request (horizontal scaling works perfectly)
- A crashed server losing its memory doesn't break clients
- Easier to reason about

**How state is managed anyway:**
- Auth state → JWT token in the request header (client carries it)
- Session state → stored in Redis, ID sent via cookie (offloaded to a cache tier)
- User data → database (offloaded to data tier)

> REST mandate: servers MUST be stateless. If you find yourself storing per-client state in your app server's memory, you've violated this constraint and broken horizontal scalability.

### Stateful

The server remembers who you are across requests. Your state lives in server memory.

```
Connection 1:  Client A connects → server allocates a session object in RAM
               Client A sends messages → server looks up that session
               Client A disconnects → server frees the session
```

**Examples:**
- WebSocket connections (the server holds the open connection)
- FTP/SSH sessions (connection-oriented protocols)
- Some gaming servers (game world state per-player in memory)

**Problem:** If you run 3 instances of a stateful server, a client connected to instance 1 can't be served by instance 2. You need "sticky sessions" (load balancer always routes the same client to the same instance). This complicates scaling.

---

## Synchronous vs Asynchronous Communication

### Synchronous (request-response)

Client sends a request, then **waits** for the response before doing anything else.

```
Client                         Server
  │                               │
  │──── GET /api/data ───────────►│
  │      (client is blocked)      │ processing...
  │◄──── 200 OK { data: [...] } ──│
  │                               │
  │ (client continues)            │
```

- Simple mental model
- Client knows immediately if it worked
- If the server is slow, the client is stuck waiting
- HTTP is synchronous at the protocol level

### Asynchronous

Client sends a request and **does not wait** — it continues doing other things. The response arrives later (callback, event, polling).

**Pattern 1: Callbacks / Events**
```
Client fires request → continues doing other work
                    → response arrives → callback fires
```

**Pattern 2: Message Queue**
```
Client                Queue              Worker              Client
  │── publish job ───►│                    │                   │
  │   (returns 202)   │◄── consume ────────│                   │
  │                   │                    │ processing...      │
  │                   │                    │── result ─────────►│
```

**Pattern 3: Polling**
```
Client sends: POST /export → gets back { job_id: "abc123" }
Client polls: GET /export/abc123/status → { status: "processing" }
Client polls: GET /export/abc123/status → { status: "done", url: "..." }
```

> Use async when operations take more than ~200ms, when you want to decouple producers from consumers, or when you need to handle spikes in load. HTTP itself is sync, but you can build async patterns on top of it.

---

## Monolith vs Microservices vs Serverless

| Dimension | Monolith | Microservices | Serverless |
|-----------|----------|---------------|------------|
| Deployment unit | One big binary/app | Many small services | Functions |
| Communication | In-process function calls | HTTP/gRPC/message queues | Event triggers |
| Scaling | Scale everything together | Scale each service independently | Auto-scaled per invocation |
| Operational complexity | Low | High | Medium |
| Latency | No network hop between modules | Network latency between services | Cold start latency |
| Data model | Shared DB (easy joins) | Each service owns its DB | Depends |
| Team size fit | Small (1-10 devs) | Large (many teams) | Any |
| Debugging | Easy (one log stream) | Hard (distributed tracing needed) | Medium |
| Cost at low volume | Fixed server cost | Fixed server cost | Near zero |
| Cost at high volume | Scale entire app | Scale only what needs it | Can get expensive |

> Start with a monolith. Extract services when you have concrete pain: a single component needs different scaling, separate deployment cadences, or a different team owns it. "Microservices by default" is premature optimization.

---

## Key Concepts: Ports and Sockets

### Ports

A port is a 16-bit number (0–65535) that identifies a specific process on a machine. IP address gets you to the machine; port gets you to the right program on that machine.

```
Incoming packet: destination = 192.168.1.10 : 443
                                ──────────────  ───
                                IP (machine)    Port (program: nginx)
```

**Well-known ports:**
| Port | Protocol | Used by |
|------|----------|---------|
| 22 | SSH | Remote terminal |
| 80 | HTTP | Web servers |
| 443 | HTTPS | Web servers (TLS) |
| 5432 | PostgreSQL | Database |
| 6379 | Redis | Cache |
| 8000 | HTTP | Dev servers (FastAPI default) |
| 27017 | MongoDB | Database |

### Sockets

A socket is the endpoint of a two-way connection — it's the combination of IP + Port. A TCP connection is identified by a 4-tuple:

```
(source IP, source port, destination IP, destination port)
```

When your browser connects to google.com:443, it uses a random ephemeral source port (e.g., 54821). The server can tell connections apart because the source port is different for each.

---

## DNS Resolution Flow

When you type `api.example.com` in a curl command, here's what happens before a single byte of your HTTP request is sent:

```
Step 1: Check local cache
  OS checks /etc/hosts → not found
  OS checks DNS resolver cache → not found (first visit)

Step 2: Ask the Recursive Resolver
  Your machine → ISP's recursive resolver (or 8.8.8.8 if using Google DNS)
  "What is the IP for api.example.com?"

Step 3: Resolver asks Root Name Server
  Recursive resolver → Root NS
  Root NS says: "I don't know, but .com is handled by Verisign's name servers"
  Returns: ns1.verisign.com (TLD name server)

Step 4: Resolver asks TLD Name Server
  Recursive resolver → Verisign's NS
  Verisign says: "example.com is handled by ns1.example.com"
  Returns: ns1.example.com (authoritative name server)

Step 5: Resolver asks Authoritative Name Server
  Recursive resolver → ns1.example.com
  "What is api.example.com?"
  Returns: A record → 203.0.113.42

Step 6: Answer returned, cached
  Resolver caches the result (for the TTL duration, e.g., 300 seconds)
  Returns 203.0.113.42 to your machine
  Your machine caches it too

Step 7: TCP connection established
  Your machine: SYN to 203.0.113.42:443
  Server: SYN-ACK
  Your machine: ACK
  (3-way handshake complete — connection open)

Step 8: HTTP request sent
  GET /endpoint HTTP/1.1
  Host: api.example.com
  ...
```

> DNS TTL matters in production. If you change a server's IP, clients with cached old records will keep hitting the old IP until the TTL expires. Low TTL (60s) means faster propagation but more DNS queries. High TTL (3600s) means better cache performance.

---

## Summary

- Client initiates, server responds — always
- 3-tier = Presentation / Application / Data — each independently scalable
- Stateless servers are the foundation of horizontal scaling
- Async patterns (queues, polling) are layered on top of sync HTTP
- Ports identify processes; sockets are the endpoint of a connection
- DNS is a distributed hierarchical lookup — results are cached with TTL
