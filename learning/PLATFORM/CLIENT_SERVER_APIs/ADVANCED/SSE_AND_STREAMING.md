# Server-Sent Events & HTTP Streaming

## SSE vs WebSockets vs Polling

| Feature | Short Polling | WebSockets | Server-Sent Events |
|---------|--------------|------------|--------------------|
| Direction | Client → Server | Full-duplex (both) | Server → Client only |
| Protocol | HTTP (new connection) | WS (persistent) | HTTP (persistent) |
| Browser built-in | fetch/XHR | WebSocket API | EventSource API |
| Auto-reconnect | No (you implement) | No (you implement) | YES (built-in) |
| Text/Binary | Both | Both | Text only |
| Multiplexing | Via multiple requests | Single connection | Single connection |
| Overhead after connect | High (headers per req) | Very low (framed) | Low (chunked HTTP) |
| Firewall/proxy friendly | Yes | Mostly | Yes (plain HTTP) |
| Max connections (browser) | 6 per domain | Unlimited | 6 per domain (HTTP/1.1) |
| Use case | Status checks | Chat, gaming | Dashboards, LLM streaming |

> SSE is the right choice when data flows one way: server pushes updates to client. Simpler than WebSockets, handles reconnection automatically.

---

## SSE Protocol: text/event-stream Format

SSE uses a specific text format over a persistent HTTP connection:

```
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive

data: Hello, world!\n\n

data: {"price": 42.50, "symbol": "BTC"}\n\n

event: priceAlert
data: {"symbol": "ETH", "threshold_hit": true}\n\n

id: 1001
event: update
data: {"count": 99}
retry: 3000\n\n
```

**Event fields:**
| Field | Required | Purpose |
|-------|----------|---------|
| `data:` | Yes | The payload (can span multiple lines) |
| `event:` | No | Named event type (default: `message`) |
| `id:` | No | Event ID — sent as Last-Event-ID on reconnect |
| `retry:` | No | Reconnect delay in ms (default: 3000ms) |

Two newlines `\n\n` terminate an event. A blank line between events.

**Multi-line data:**
```
data: line 1
data: line 2
data: line 3

```
Browser receives: `"line 1\nline 2\nline 3"`

---

## SSE Reconnection: Last-Event-ID

The browser's EventSource API reconnects automatically after a dropped connection. It sends the last received ID so the server can resume from where it left off:

```
Client connects to /stream
Server sends:
  id: 1001
  data: event A

  id: 1002
  data: event B

  [connection drops]

Client auto-reconnects after retry ms:
  GET /stream
  Last-Event-ID: 1002     ← browser sends this automatically

Server resumes from event 1003 onwards
```

---

## SSE Flow Diagram

```
Browser                              FastAPI Server
   |                                      |
   |--- GET /stream ──────────────────>  |
   |    Accept: text/event-stream         |
   |                                      |
   |<-- HTTP 200 (headers only) ────────  |
   |    Content-Type: text/event-stream   |
   |    [connection stays open]           |
   |                                      |
   |<-- data: {"metric": 42}\n\n ───────  |  server pushes
   |                                      |
   |<-- data: {"metric": 45}\n\n ───────  |  server pushes
   |                                      |
   |  [client closes tab / calls .close()]|
   |--- [TCP FIN] ─────────────────────> |
   |                                      |
   [connection closed, generator cleanup]
```

---

## Use Cases

| Use case | Why SSE fits |
|----------|-------------|
| Live dashboards | Server pushes metrics every N seconds |
| Real-time notifications | Instant push without polling |
| Sports/stock tickers | Continuous one-way data stream |
| Progress bars for long operations | Server streams task progress |
| LLM token streaming | ChatGPT-style "tokens appear as generated" |
| Audit log tails | Stream new log entries as they arrive |

---

## FastAPI SSE with EventSourceResponse

```python
# pip install fastapi uvicorn sse-starlette

import asyncio
import json
import time
import random
from fastapi import FastAPI, Request
from sse_starlette.sse import EventSourceResponse

app = FastAPI()


async def metrics_generator(request: Request):
    """
    Async generator that yields SSE events.
    Checks request.is_disconnected() to clean up when client leaves.
    """
    event_id = 0

    while True:
        # Check if client disconnected
        if await request.is_disconnected():
            print("Client disconnected, stopping generator")
            break

        event_id += 1

        # Simulate metrics
        payload = {
            "cpu_pct": round(random.uniform(10, 90), 1),
            "mem_pct": round(random.uniform(40, 80), 1),
            "req_per_sec": random.randint(100, 500),
            "timestamp": time.time()
        }

        yield {
            "id": str(event_id),
            "event": "metrics",
            "data": json.dumps(payload),
            "retry": 3000   # reconnect after 3s if connection drops
        }

        await asyncio.sleep(1)   # push every second


@app.get("/stream/metrics")
async def stream_metrics(request: Request):
    return EventSourceResponse(metrics_generator(request))


# Streaming with named events
async def notification_generator(request: Request, user_id: str):
    while not await request.is_disconnected():
        # In production: poll a queue or pub/sub
        notification = await get_next_notification(user_id)

        if notification:
            yield {
                "id": notification["id"],
                "event": notification["type"],  # e.g. "payment", "message"
                "data": json.dumps(notification)
            }

        await asyncio.sleep(0.1)


@app.get("/stream/notifications/{user_id}")
async def stream_notifications(request: Request, user_id: str):
    return EventSourceResponse(notification_generator(request, user_id))
```

---

## StreamingResponse for Large Payloads

When you have a large response (file, large query), don't load it all into memory — stream it:

```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
import io
import csv

app = FastAPI()


async def csv_generator(data_rows):
    """Stream CSV row by row — never holds full file in memory."""
    # Header
    yield "id,name,email,created_at\n"

    for row in data_rows:
        yield f'{row["id"]},{row["name"]},{row["email"]},{row["created_at"]}\n'
        await asyncio.sleep(0)  # yield to event loop occasionally


@app.get("/export/users")
async def export_users():
    # In production: query DB in batches
    data_rows = get_all_users_generator()  # generator, not list

    return StreamingResponse(
        csv_generator(data_rows),
        media_type="text/csv",
        headers={"Content-Disposition": "attachment; filename=users.csv"}
    )


# Stream binary file from disk
@app.get("/download/{filename}")
async def download_file(filename: str):
    def file_generator(filepath, chunk_size=65536):
        with open(filepath, "rb") as f:
            while True:
                chunk = f.read(chunk_size)
                if not chunk:
                    break
                yield chunk

    return StreamingResponse(
        file_generator(f"/data/{filename}"),
        media_type="application/octet-stream"
    )
```

---

## HTTP Chunked Transfer Encoding

When the server doesn't know the total content length upfront, it uses chunked encoding:

```
HTTP/1.1 200 OK
Content-Type: application/json
Transfer-Encoding: chunked

1a\r\n                       ← chunk size in hex (26 bytes)
{"partial": "data here"}\r\n
0f\r\n                       ← next chunk (15 bytes)
{"more": "data"}\r\n
0\r\n                        ← zero-length chunk = end of body
\r\n
```

FastAPI's `StreamingResponse` and `EventSourceResponse` use chunked encoding automatically. You don't need to implement this manually.

---

## Full Project: Real-Time Dashboard

```python
# dashboard.py — streams system metrics + custom events

import asyncio
import json
import time
import psutil          # pip install psutil
import random
from fastapi import FastAPI, Request
from fastapi.responses import HTMLResponse
from sse_starlette.sse import EventSourceResponse

app = FastAPI()


# ── Metric collection ──────────────────────────────────────
def collect_metrics() -> dict:
    cpu = psutil.cpu_percent(interval=None)
    mem = psutil.virtual_memory()
    disk = psutil.disk_usage("/")

    return {
        "cpu_pct": cpu,
        "mem_pct": mem.percent,
        "mem_used_gb": round(mem.used / 1024**3, 2),
        "disk_pct": disk.percent,
        "active_connections": random.randint(50, 200),  # simulate
        "requests_per_sec": random.randint(100, 600),
        "timestamp": time.time()
    }


# ── SSE endpoint ───────────────────────────────────────────
async def dashboard_stream(request: Request):
    event_id = 0

    while True:
        if await request.is_disconnected():
            break

        event_id += 1
        metrics = collect_metrics()

        # Send a "metrics" event every second
        yield {
            "id": str(event_id),
            "event": "metrics",
            "data": json.dumps(metrics)
        }

        # Every 10 seconds, also send an "alert" if CPU is high
        if metrics["cpu_pct"] > 80:
            yield {
                "id": f"{event_id}-alert",
                "event": "alert",
                "data": json.dumps({
                    "severity": "warning",
                    "message": f"High CPU: {metrics['cpu_pct']}%"
                })
            }

        await asyncio.sleep(1)


@app.get("/stream/dashboard")
async def stream_dashboard(request: Request):
    return EventSourceResponse(dashboard_stream(request))


# ── HTML client ────────────────────────────────────────────
@app.get("/dashboard")
async def dashboard_page():
    return HTMLResponse("""
<!DOCTYPE html>
<html>
<head>
    <title>Live Dashboard</title>
    <style>
        body { font-family: monospace; padding: 20px; background: #111; color: #0f0; }
        .metric { margin: 10px 0; font-size: 1.2em; }
        .alert { color: #f80; font-weight: bold; }
        #status { color: gray; }
    </style>
</head>
<body>
    <h2>Live System Dashboard</h2>
    <div id="status">Connecting...</div>

    <div class="metric">CPU:  <span id="cpu">--</span>%</div>
    <div class="metric">MEM:  <span id="mem">--</span>%  (<span id="mem_gb">--</span> GB)</div>
    <div class="metric">DISK: <span id="disk">--</span>%</div>
    <div class="metric">Connections: <span id="conns">--</span></div>
    <div class="metric">Req/sec: <span id="rps">--</span></div>

    <div id="alerts"></div>

    <script>
        const es = new EventSource('/stream/dashboard');

        es.addEventListener('open', () => {
            document.getElementById('status').textContent = 'Connected';
        });

        // Listen for named 'metrics' events
        es.addEventListener('metrics', (event) => {
            const data = JSON.parse(event.data);
            document.getElementById('cpu').textContent = data.cpu_pct.toFixed(1);
            document.getElementById('mem').textContent = data.mem_pct.toFixed(1);
            document.getElementById('mem_gb').textContent = data.mem_used_gb;
            document.getElementById('disk').textContent = data.disk_pct.toFixed(1);
            document.getElementById('conns').textContent = data.active_connections;
            document.getElementById('rps').textContent = data.requests_per_sec;
        });

        // Listen for named 'alert' events
        es.addEventListener('alert', (event) => {
            const data = JSON.parse(event.data);
            const div = document.getElementById('alerts');
            const el = document.createElement('div');
            el.className = 'alert';
            el.textContent = `[ALERT] ${data.message}`;
            div.appendChild(el);
            setTimeout(() => el.remove(), 5000);
        });

        es.addEventListener('error', () => {
            document.getElementById('status').textContent = 'Reconnecting...';
            // EventSource auto-reconnects — no action needed
        });
    </script>
</body>
</html>
    """)
```

---

## Browser EventSource API

```javascript
// Connect to SSE endpoint
const es = new EventSource('/stream/data');

// Handle default 'message' events (no event: field)
es.onmessage = (event) => {
    const data = JSON.parse(event.data);
    console.log(data);
};

// Handle named events (event: metrics in SSE)
es.addEventListener('metrics', (event) => {
    const data = JSON.parse(event.data);
    updateDashboard(data);
});

// Handle errors + auto-reconnect
es.onerror = (error) => {
    console.log('SSE error, will auto-reconnect:', error);
    // EventSource.readyState: 0=CONNECTING, 1=OPEN, 2=CLOSED
};

// Close manually when done
es.close();

// SSE with auth headers (EventSource doesn't support headers natively)
// Workaround: use fetch with ReadableStream instead
async function sseWithAuth(url, token) {
    const response = await fetch(url, {
        headers: { "Authorization": `Bearer ${token}` }
    });

    const reader = response.body.getReader();
    const decoder = new TextDecoder();

    while (true) {
        const { done, value } = await reader.read();
        if (done) break;
        const text = decoder.decode(value);
        // Parse SSE text format manually
        for (const line of text.split('\n')) {
            if (line.startsWith('data: ')) {
                const data = JSON.parse(line.slice(6));
                handleEvent(data);
            }
        }
    }
}
```

---

## LLM Token Streaming (ChatGPT-style)

This is exactly how ChatGPT shows tokens appearing one by one as they're generated:

```python
from fastapi import FastAPI, Request
from sse_starlette.sse import EventSourceResponse
import anthropic  # or openai

app = FastAPI()
client = anthropic.Anthropic()


async def llm_stream_generator(prompt: str, request: Request):
    """Stream LLM tokens as SSE events."""

    # anthropic streaming
    with client.messages.stream(
        model="claude-opus-4-5",
        max_tokens=1024,
        messages=[{"role": "user", "content": prompt}]
    ) as stream:
        for text_chunk in stream.text_stream:
            if await request.is_disconnected():
                break

            yield {
                "event": "token",
                "data": json.dumps({"token": text_chunk})
            }

    # Signal completion
    yield {
        "event": "done",
        "data": json.dumps({"status": "complete"})
    }


@app.post("/chat/stream")
async def stream_chat(request: Request, body: dict):
    prompt = body.get("prompt", "")
    return EventSourceResponse(llm_stream_generator(prompt, request))


# JavaScript client for LLM streaming
"""
const es = new EventSource('/chat/stream');  // or use fetch for POST

es.addEventListener('token', (e) => {
    const { token } = JSON.parse(e.data);
    document.getElementById('output').textContent += token;
});

es.addEventListener('done', () => {
    es.close();
    console.log('Stream complete');
});
"""
```

**The pattern:**
```
LLM Model generates tokens
         |
         v  (one token at a time)
FastAPI SSE generator yields each token as an event
         |
         v
Browser EventSource receives each token
         |
         v
JavaScript appends token to the output div
         |
         v
User sees text appearing in real-time  ← the ChatGPT effect
```

---

## Key Takeaways

> SSE is HTTP — no protocol upgrade, works through all proxies and firewalls, respects HTTP semantics.

> Auto-reconnect is built into EventSource. Use `id:` fields so clients can resume from where they left off.

> For LLM streaming, SSE is the standard approach: stream tokens as they're generated, client appends them to the UI. No WebSocket needed.

> StreamingResponse is for large data (files, exports). EventSourceResponse is for real-time event streams. They both use chunked transfer encoding under the hood.
