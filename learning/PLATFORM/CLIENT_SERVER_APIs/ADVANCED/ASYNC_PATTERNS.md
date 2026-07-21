# Async API Patterns

## The Problem: Long-Running Tasks

Some operations take too long for a synchronous HTTP request/response cycle:

```
Synchronous (bad for long tasks):

Client ─── POST /process ──────────────────────> Server
           [client waits 5 minutes]
           [HTTP timeout after 30-60s]
           [client gets 504 Gateway Timeout]
           ← ERROR!

Asynchronous (correct):

Client ─── POST /jobs ──────────────────────────> Server
        <── 202 Accepted {job_id: "abc123"} ─────
           [task runs in background]
Client ─── GET /jobs/abc123 ────────────────────> Server
        <── 200 {status: "running", progress: 40%}
Client ─── GET /jobs/abc123 ────────────────────> Server
        <── 200 {status: "completed", result: {...}}
```

---

## Sync vs Async Request Handling

```
SYNCHRONOUS REQUEST HANDLING:

Client         Web Server         Worker Process
  |                |                    |
  |─── POST /───>  |                    |
  |                |──── process ─────> |  (doing work...)
  |                |                    |  [5 seconds]
  |                |<─── result ─────── |
  |<── 200 OK ─── |                    |

Problems:
- Web server thread is BLOCKED during processing
- Client must maintain open connection
- Other requests are queued/delayed
- Timeouts kill long operations

ASYNCHRONOUS REQUEST HANDLING:

Client         Web Server        Task Queue       Worker
  |                |                 |               |
  |─── POST /───>  |                 |               |
  |                |── enqueue ────> |               |
  |<── 202 Acc. ── |                 |── dispatch ─> |
  |                |                 |               | [working]
  |─ GET /status > |                 |               |
  |<── {pending} ─ |                 |               |
  |                |                 |               | [done]
  |─ GET /status > |                 |               |
  |<── {result} ── |                 |               |

Benefits:
- Web server thread freed immediately
- Client polls or gets callback
- Worker can be scaled independently
- Long operations can't timeout the HTTP layer
```

**Latency comparison:**
| Approach | P50 | P99 | Failures |
|----------|-----|-----|---------|
| Sync (short tasks < 1s) | 100ms | 500ms | Low |
| Sync (long tasks) | 30s+ | Timeout | High |
| Async + polling | 200ms (job submit) | 300ms | Very Low |
| Async + webhook | 200ms (submit) | N/A | Very Low |

---

## Async Job Pattern: POST → 202 → GET

The standard REST pattern for async jobs:

```
1. Submit job:
   POST /jobs
   Body: {"type": "image_resize", "image_url": "...", "width": 800}

   Response 202:
   {"job_id": "job_abc123", "status": "queued", "status_url": "/jobs/job_abc123"}

2. Poll for status:
   GET /jobs/job_abc123

   Response (while running):
   {"job_id": "job_abc123", "status": "running", "progress": 45, "started_at": "..."}

   Response (when done):
   {"job_id": "job_abc123", "status": "completed", "result": {...}, "completed_at": "..."}

   Response (on failure):
   {"job_id": "job_abc123", "status": "failed", "error": "Image URL not reachable"}

3. Get result:
   GET /jobs/job_abc123/result
   (or result is embedded in status response)
```

**Job status state machine:**
```
queued ──> running ──> completed
   |           |
   |           └──> failed
   |
   └──> cancelled (if user cancels)
```

---

## Architecture: FastAPI + Celery + Redis

```
                      ┌──────────────────────────────────┐
                      │          Redis                    │
                      │  ┌────────────────┐               │
                      │  │  Task Queue    │  (broker)     │
                      │  │  job:abc123    │               │
                      │  │  job:def456    │               │
                      │  └────────────────┘               │
                      │  ┌────────────────┐               │
                      │  │  Result Store  │  (backend)    │
                      │  │  result:abc123 │               │
                      │  └────────────────┘               │
                      └──────────────────────────────────┘
                            ↑                  ↑
                         enqueue            store result
                            |                  |
┌──────────────┐    ┌───────┴──────┐    ┌─────┴────────┐
│   Clients    │───>│  FastAPI     │    │  Celery      │
│  (browsers,  │<───│  (submit,    │    │  Workers     │
│   services)  │    │   poll)      │    │  (N workers) │
└──────────────┘    └──────────────┘    └──────────────┘
```

---

## Full Implementation: FastAPI + Celery + Redis

### celery_app.py

```python
from celery import Celery
import time
import json

# Redis as both broker (queue) and backend (result store)
celery_app = Celery(
    "tasks",
    broker="redis://localhost:6379/0",
    backend="redis://localhost:6379/1"
)

celery_app.conf.update(
    task_serializer="json",
    result_serializer="json",
    accept_content=["json"],
    result_expires=3600,        # Results expire after 1 hour
    task_track_started=True,    # Enable STARTED state
    worker_prefetch_multiplier=1,  # One task at a time per worker
)


@celery_app.task(bind=True, name="tasks.process_image")
def process_image(self, image_url: str, width: int, height: int):
    """
    Long-running image processing task.
    self = the task instance (for updating progress)
    """
    try:
        self.update_state(state="STARTED", meta={"progress": 0, "status": "Downloading image"})
        time.sleep(2)  # Simulate download

        self.update_state(state="PROGRESS", meta={"progress": 30, "status": "Resizing"})
        time.sleep(3)  # Simulate resize

        self.update_state(state="PROGRESS", meta={"progress": 80, "status": "Saving output"})
        time.sleep(1)  # Simulate save

        # Return the final result
        return {
            "output_url": f"https://cdn.example.com/processed_{width}x{height}.jpg",
            "original_size_mb": 4.2,
            "output_size_mb": 0.8,
        }

    except Exception as exc:
        # Re-raise so Celery marks it as FAILURE
        raise self.retry(exc=exc, countdown=5, max_retries=3)


@celery_app.task(name="tasks.send_email")
def send_email(to: str, subject: str, body: str):
    """Simple email task — no progress updates needed."""
    time.sleep(1)  # Simulate SMTP call
    return {"delivered": True, "to": to}
```

---

### main.py — FastAPI App

```python
from fastapi import FastAPI, HTTPException, BackgroundTasks
from pydantic import BaseModel
from celery.result import AsyncResult
from celery_app import celery_app, process_image, send_email
from datetime import datetime
import uuid

app = FastAPI()


# ── Request/Response schemas ──────────────────────────────

class ImageJobRequest(BaseModel):
    image_url: str
    width: int = 800
    height: int = 600


class JobStatusResponse(BaseModel):
    job_id: str
    status: str           # queued | started | running | completed | failed
    progress: int = 0     # 0-100
    message: str = ""
    result: dict | None = None
    error: str | None = None
    submitted_at: str
    completed_at: str | None = None


# ── Helper ─────────────────────────────────────────────────

def celery_state_to_job_status(task_result: AsyncResult) -> JobStatusResponse:
    """Map Celery task state to our job status schema."""
    state = task_result.state
    info = task_result.info or {}

    submitted_at = ""  # In production: store in DB at submit time

    if state == "PENDING":
        return JobStatusResponse(
            job_id=task_result.id,
            status="queued",
            progress=0,
            message="Job is waiting in queue",
            submitted_at=submitted_at
        )

    elif state == "STARTED":
        return JobStatusResponse(
            job_id=task_result.id,
            status="started",
            progress=info.get("progress", 0),
            message=info.get("status", "Starting"),
            submitted_at=submitted_at
        )

    elif state == "PROGRESS":
        return JobStatusResponse(
            job_id=task_result.id,
            status="running",
            progress=info.get("progress", 0),
            message=info.get("status", "Processing"),
            submitted_at=submitted_at
        )

    elif state == "SUCCESS":
        return JobStatusResponse(
            job_id=task_result.id,
            status="completed",
            progress=100,
            message="Job completed successfully",
            result=task_result.result,
            submitted_at=submitted_at,
            completed_at=datetime.utcnow().isoformat()
        )

    elif state == "FAILURE":
        return JobStatusResponse(
            job_id=task_result.id,
            status="failed",
            progress=0,
            message="Job failed",
            error=str(task_result.info),  # Exception info
            submitted_at=submitted_at
        )

    return JobStatusResponse(
        job_id=task_result.id,
        status=state.lower(),
        submitted_at=submitted_at
    )


# ── Endpoints ──────────────────────────────────────────────

@app.post("/jobs/image-process", status_code=202)
async def submit_image_job(request: ImageJobRequest):
    """
    Submit an image processing job.
    Returns 202 Accepted immediately with job_id.
    """
    task = process_image.delay(
        image_url=request.image_url,
        width=request.width,
        height=request.height
    )

    return {
        "job_id": task.id,
        "status": "queued",
        "status_url": f"/jobs/{task.id}",
        "submitted_at": datetime.utcnow().isoformat()
    }


@app.get("/jobs/{job_id}", response_model=JobStatusResponse)
async def get_job_status(job_id: str):
    """
    Poll job status.
    Returns current state: queued → started → running → completed/failed
    """
    task_result = AsyncResult(job_id, app=celery_app)

    # PENDING means unknown — Celery returns PENDING for non-existent IDs too
    # In production: store job IDs in DB to distinguish "unknown" from "queued"
    if task_result.state == "PENDING":
        # Check if job_id looks valid (e.g., check DB)
        pass

    return celery_state_to_job_status(task_result)


@app.get("/jobs/{job_id}/result")
async def get_job_result(job_id: str):
    """Get just the result once completed."""
    task_result = AsyncResult(job_id, app=celery_app)

    if task_result.state != "SUCCESS":
        raise HTTPException(
            status_code=400,
            detail=f"Job not completed yet. Current state: {task_result.state}"
        )

    return {"job_id": job_id, "result": task_result.result}


@app.delete("/jobs/{job_id}")
async def cancel_job(job_id: str):
    """Cancel a pending or running job."""
    celery_app.control.revoke(job_id, terminate=True)
    return {"job_id": job_id, "status": "cancelled"}


@app.get("/jobs")
async def list_active_jobs():
    """Get active/reserved tasks across all workers."""
    inspect = celery_app.control.inspect()
    active = inspect.active() or {}
    reserved = inspect.reserved() or {}

    all_jobs = []
    for worker, tasks in active.items():
        for task in tasks:
            all_jobs.append({"job_id": task["id"], "status": "running", "worker": worker})
    for worker, tasks in reserved.items():
        for task in tasks:
            all_jobs.append({"job_id": task["id"], "status": "queued", "worker": worker})

    return {"jobs": all_jobs, "total": len(all_jobs)}
```

---

### Running the System

```bash
# Terminal 1: Redis
docker run -p 6379:6379 redis:alpine

# Terminal 2: FastAPI
uvicorn main:app --reload --port 8000

# Terminal 3: Celery worker
celery -A celery_app worker --loglevel=info --concurrency=4

# Terminal 4: Flower (Celery monitoring UI, optional)
pip install flower
celery -A celery_app flower --port=5555
# Visit http://localhost:5555

# Test
curl -X POST http://localhost:8000/jobs/image-process \
  -H "Content-Type: application/json" \
  -d '{"image_url": "https://example.com/photo.jpg", "width": 800}'
# Returns: {"job_id": "abc-123", "status": "queued", ...}

curl http://localhost:8000/jobs/abc-123
# Returns: {"status": "running", "progress": 45, ...}
```

---

## Message Queue Patterns

### Producer / Consumer with Redis Streams

```python
import redis
import json
import time

r = redis.Redis()
STREAM_KEY = "events:jobs"


# PRODUCER — adds events to the stream
def submit_job(job_type: str, payload: dict) -> str:
    msg_id = r.xadd(STREAM_KEY, {
        "type": job_type,
        "payload": json.dumps(payload),
        "submitted_at": str(time.time())
    })
    return msg_id.decode()


# CONSUMER — reads and processes events
def start_consumer(consumer_group: str, consumer_name: str):
    # Create consumer group (idempotent)
    try:
        r.xgroup_create(STREAM_KEY, consumer_group, id="0", mkstream=True)
    except redis.exceptions.ResponseError:
        pass  # Group already exists

    while True:
        # Read up to 10 messages, block for 1 second if empty
        messages = r.xreadgroup(
            consumer_group, consumer_name,
            {STREAM_KEY: ">"},  # ">" = only undelivered messages
            count=10,
            block=1000
        )

        if not messages:
            continue

        for stream, events in messages:
            for msg_id, data in events:
                try:
                    job_type = data[b"type"].decode()
                    payload = json.loads(data[b"payload"])

                    process_job(job_type, payload)

                    # ACK after successful processing
                    r.xack(STREAM_KEY, consumer_group, msg_id)

                except Exception as e:
                    print(f"Failed to process {msg_id}: {e}")
                    # Don't ACK — message stays for retry or DLQ
```

---

## Polling vs Webhook Callback for Job Completion

| Approach | Client does | Server does | Best for |
|----------|------------|-------------|---------|
| Polling | GET /jobs/{id} every N sec | Store state | Browser clients, simple integrations |
| Webhook callback | Registers callback URL | POSTs when done | Server-to-server, event-driven systems |

**Webhook callback pattern:**
```python
class JobRequest(BaseModel):
    payload: dict
    callback_url: str | None = None  # optional webhook URL


@app.post("/jobs", status_code=202)
async def submit_job(request: JobRequest):
    task = run_job.delay(request.payload, callback_url=request.callback_url)
    return {"job_id": task.id}


# In the Celery task:
@celery_app.task
def run_job(payload: dict, callback_url: str | None = None):
    result = do_actual_work(payload)

    if callback_url:
        # Fire webhook when done
        import httpx
        httpx.post(callback_url, json={
            "job_id": run_job.request.id,
            "status": "completed",
            "result": result
        })

    return result
```

---

## Event-Driven Architecture Basics

Events replace direct service-to-service calls. Services don't know about each other — they just emit and consume events.

```
DIRECT CALLS (tight coupling):
  Order Service ──── calls ────> Inventory Service
  Order Service ──── calls ────> Email Service
  Order Service ──── calls ────> Analytics Service
  (Order Service must know about all 3)

EVENT-DRIVEN (loose coupling):
  Order Service ─── publishes "order.created" ──> Event Bus
                                                     |
                                    ┌────────────────┼────────────────┐
                                    v                v                v
                            Inventory Svc      Email Svc       Analytics Svc
                          (subscribes to     (subscribes to  (subscribes to
                          order.created)     order.created)  order.created)
```

```python
# Simple in-process event bus
from typing import Callable, list
import asyncio


class EventBus:
    def __init__(self):
        self._handlers: dict[str, list[Callable]] = {}

    def subscribe(self, event_type: str, handler: Callable):
        if event_type not in self._handlers:
            self._handlers[event_type] = []
        self._handlers[event_type].append(handler)

    async def publish(self, event_type: str, data: dict):
        handlers = self._handlers.get(event_type, [])
        await asyncio.gather(*[handler(data) for handler in handlers])


# Usage
bus = EventBus()


async def handle_order_created(data: dict):
    print(f"Inventory: reserve items for order {data['order_id']}")


async def handle_order_created_email(data: dict):
    print(f"Email: send confirmation to {data['customer_email']}")


bus.subscribe("order.created", handle_order_created)
bus.subscribe("order.created", handle_order_created_email)


async def create_order(order_data: dict):
    # Save to DB...
    order = save_order(order_data)

    # Publish event — all subscribers notified
    await bus.publish("order.created", {
        "order_id": order.id,
        "customer_email": order.customer_email,
        "items": order.items
    })

    return order
```

---

## Key Takeaways

> The async job pattern (202 Accepted + polling) is the correct solution for any operation that takes more than a few seconds.

> Celery + Redis is the go-to stack in Python for background task processing. Redis acts as both the task queue (broker) and result store (backend).

> Task states: PENDING → STARTED → PROGRESS → SUCCESS/FAILURE. Use `update_state()` to push intermediate progress to clients.

> For server-to-server integrations, webhook callbacks are cleaner than polling — the caller registers a URL and gets notified when done, no polling required.

> Event-driven architecture decouples services. Services emit events to a bus; subscribers react independently. This makes services easier to add, change, or scale.
