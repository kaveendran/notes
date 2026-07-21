# 01 — Webhooks: Complete Guide

## What is a Webhook?

A webhook is a **server-to-server HTTP callback**. Instead of your server polling another service for changes, the other service calls YOU when something happens.

> "Don't call us, we'll call you." — the webhook philosophy.

---

## Webhooks vs Polling vs WebSockets

| Factor | Polling | WebSockets | Webhooks |
|--------|---------|------------|----------|
| Who initiates | Your client | Either side | The event source |
| Connection | New per request | Persistent | New per event |
| Latency | Poll interval | Near real-time | Near real-time |
| Use case | Check status | Chat, gaming | Payment events, CI/CD |
| Client needs a server? | No | No | YES |
| Works across the internet? | Yes | Sometimes | Yes |
| Complexity | Low | Medium | Medium |
| Retry on failure? | N/A (you re-poll) | N/A | Must implement |

**When to use webhooks:**
- Stripe sending you payment confirmations
- GitHub notifying you of push events
- Twilio telling you an SMS was delivered
- Any event-driven integration between two servers

**When NOT to use webhooks:**
- Browser clients (they can't receive inbound HTTP)
- High-frequency data (use SSE or WebSockets instead)
- When you can't expose a public endpoint

---

## Webhook Flow

```
Event happens on Source                 Your Server
(e.g. payment completed)                   |
         |                                 |
         v                                 |
  Source prepares payload                  |
  + signs with HMAC                        |
         |                                 |
         v                                 |
  POST https://yourserver.com/webhooks  -->|
  Headers:                                 |
    Content-Type: application/json         |
    X-Signature-256: sha256=abc123...      |
  Body: {                                  |
    "event": "payment.completed",          v
    "id": "evt_xyz",             Verify HMAC signature
    "data": {...}                           |
  }                                        v
                                   If valid: return 200 OK
                                   (FAST — within 5 seconds)
                                           |
                                           v
                                   Enqueue for async processing
                                           |
                                           v
                                   Background worker processes
                                   (send email, update DB, etc.)
```

---

## Webhook Payload Design

A well-designed webhook payload is self-describing:

```json
{
  "id": "evt_01HN7X9K2P3Q4R5S6T7U8V9W0",
  "type": "payment.completed",
  "created_at": "2024-01-15T10:30:00Z",
  "api_version": "2024-01-01",
  "data": {
    "object": "payment",
    "id": "pay_abc123",
    "amount": 4999,
    "currency": "usd",
    "customer_id": "cus_xyz",
    "status": "succeeded"
  },
  "livemode": true
}
```

**Fields to always include:**
| Field | Purpose |
|-------|---------|
| id | Unique event ID — used for deduplication |
| type | Event name in dot notation (resource.action) |
| created_at | ISO 8601 timestamp |
| api_version | Which version of your API schema this is |
| data | The actual event payload |
| livemode | true = production, false = test |

---

## Signature Verification: HMAC-SHA256

Anyone on the internet can POST to your webhook endpoint. Without signature verification, an attacker can fake events (fake payment.completed, etc.).

**How it works:**
1. You share a secret with the event source when registering
2. The source computes `HMAC-SHA256(secret, request_body)` and sends it in a header
3. You compute the same hash and compare — if they match, the request is genuine

```python
import hmac
import hashlib
import json
from fastapi import Request, HTTPException


WEBHOOK_SECRET = "whsec_your_secret_here"


def compute_signature(payload: bytes, secret: str) -> str:
    """Compute HMAC-SHA256 signature of the raw payload bytes."""
    return hmac.new(
        key=secret.encode("utf-8"),
        msg=payload,
        digestmod=hashlib.sha256
    ).hexdigest()


def verify_signature(payload: bytes, secret: str, signature_header: str) -> bool:
    """
    Verify webhook signature from header like: sha256=abc123...
    Uses constant-time comparison to prevent timing attacks.
    """
    if not signature_header or not signature_header.startswith("sha256="):
        return False

    expected = "sha256=" + compute_signature(payload, secret)
    received = signature_header

    # CRITICAL: use hmac.compare_digest, NOT == operator
    # Regular == is vulnerable to timing attacks
    return hmac.compare_digest(expected, received)


# Example FastAPI usage
async def verify_webhook_request(request: Request) -> bytes:
    """Extract and verify the raw body. Returns raw bytes for processing."""
    raw_body = await request.body()
    signature = request.headers.get("X-Signature-256", "")

    if not verify_signature(raw_body, WEBHOOK_SECRET, signature):
        raise HTTPException(status_code=401, detail="Invalid webhook signature")

    return raw_body
```

> NEVER compare signatures with `==`. Use `hmac.compare_digest()` which takes constant time regardless of where strings differ. Regular `==` short-circuits on the first mismatch, leaking timing information.

---

## Retry Logic and Idempotency

Webhook deliveries can fail. The source will retry — your endpoint might process the same event **multiple times**.

**Exponential backoff retry schedule (typical):**
```
Attempt 1: immediate
Attempt 2: 5 seconds later
Attempt 3: 30 seconds later
Attempt 4: 5 minutes later
Attempt 5: 30 minutes later
Attempt 6: 2 hours later
Attempt 7: 12 hours later
→ Give up → move to dead letter queue
```

**Idempotency key** = the event `id` field. Store processed IDs so you can skip duplicates:

```python
import redis

r = redis.Redis()

def is_duplicate(event_id: str) -> bool:
    """Return True if we've already processed this event."""
    key = f"webhook:processed:{event_id}"
    # SET key value NX EX 86400
    # NX = only set if not exists, EX = expire after 1 day
    result = r.set(key, "1", nx=True, ex=86400)
    return result is None  # None means key already existed


def process_event(event: dict):
    event_id = event["id"]

    if is_duplicate(event_id):
        print(f"Skipping duplicate event {event_id}")
        return

    # Process the event
    do_actual_work(event)
```

---

## Delivery Guarantees

| Guarantee | What it means | Implementation |
|-----------|--------------|----------------|
| At-most-once | Delivered 0 or 1 times, never duplicated | Fire and forget, no retry |
| At-least-once | Delivered 1+ times, might duplicate | Retry on failure (most webhooks) |
| Exactly-once | Delivered exactly 1 time | At-least-once + idempotent consumer |

> Most webhook systems use **at-least-once**. You must make your consumer idempotent.

---

## Dead Letter Queue Pattern

Events that fail all retries go to a dead letter queue (DLQ) for investigation:

```
Normal Flow:
  Event → Queue → Consumer → Success → Done

Failed Events:
  Event → Queue → Consumer → FAIL
                     |
                     v (retry N times)
                  FAIL again
                     |
                     v
              Dead Letter Queue (DLQ)
                     |
                     v
          Alert → Human investigation
                     |
                     v
          Replay from DLQ after fix
```

```python
# Redis-based DLQ
import redis
import json
from datetime import datetime

r = redis.Redis()

DLQ_KEY = "webhook:dead_letter_queue"
RETRY_KEY = "webhook:retry_queue"


def move_to_dlq(event: dict, reason: str, attempts: int):
    """Move a failed event to the dead letter queue."""
    dlq_entry = {
        "event": event,
        "reason": reason,
        "attempts": attempts,
        "failed_at": datetime.utcnow().isoformat()
    }
    r.lpush(DLQ_KEY, json.dumps(dlq_entry))
    print(f"Event {event['id']} moved to DLQ after {attempts} attempts: {reason}")


def get_dlq_events() -> list:
    """Get all events in the DLQ for inspection."""
    items = r.lrange(DLQ_KEY, 0, -1)
    return [json.loads(item) for item in items]


def replay_from_dlq(event_id: str):
    """Re-queue a specific event from the DLQ for reprocessing."""
    events = get_dlq_events()
    for entry in events:
        if entry["event"]["id"] == event_id:
            r.lpush(RETRY_KEY, json.dumps(entry["event"]))
            print(f"Re-queued event {event_id}")
            return
    print(f"Event {event_id} not found in DLQ")
```

---

## Webhook Receiver Best Practices

```
RULE 1: Return 200 OK immediately, process async.
         Never do slow work in the request handler.
         The source has a short timeout (5-30 seconds).
         If you time out → it counts as failure → retry.

RULE 2: Verify the signature before anything else.
         Reject unsigned requests with 401.

RULE 3: Deduplicate using the event ID.
         Store processed IDs in Redis with TTL.

RULE 4: Make your handlers idempotent.
         Processing the same event twice should be safe.

RULE 5: Log the raw payload before processing.
         Useful for debugging and audit trails.

RULE 6: Return 2xx only if the event was accepted.
         Return 4xx for bad requests (wrong signature, malformed).
         Return 5xx if you had a server error (triggers retry).
```

---

## Full Implementation

### webhook_sender.py — Fires Events with HMAC

```python
import httpx
import json
import hmac
import hashlib
import uuid
from datetime import datetime


class WebhookSender:
    """Sends signed webhook events to registered endpoints."""

    def __init__(self, secret: str):
        self.secret = secret

    def sign_payload(self, payload_bytes: bytes) -> str:
        """Create HMAC-SHA256 signature."""
        sig = hmac.new(
            key=self.secret.encode(),
            msg=payload_bytes,
            digestmod=hashlib.sha256
        ).hexdigest()
        return f"sha256={sig}"

    async def send(self, endpoint_url: str, event_type: str, data: dict) -> dict:
        """Send a signed webhook event. Returns delivery result."""
        event = {
            "id": f"evt_{uuid.uuid4().hex[:20]}",
            "type": event_type,
            "created_at": datetime.utcnow().isoformat(),
            "api_version": "2024-01-01",
            "data": data
        }

        payload_bytes = json.dumps(event, separators=(",", ":")).encode()
        signature = self.sign_payload(payload_bytes)

        headers = {
            "Content-Type": "application/json",
            "X-Signature-256": signature,
            "X-Webhook-ID": event["id"],
        }

        async with httpx.AsyncClient(timeout=30) as client:
            try:
                response = await client.post(
                    endpoint_url,
                    content=payload_bytes,
                    headers=headers
                )
                return {
                    "event_id": event["id"],
                    "status_code": response.status_code,
                    "success": 200 <= response.status_code < 300,
                    "response": response.text
                }
            except httpx.TimeoutException:
                return {"event_id": event["id"], "success": False, "error": "timeout"}
            except Exception as e:
                return {"event_id": event["id"], "success": False, "error": str(e)}


# Usage
async def main():
    sender = WebhookSender(secret="whsec_mysecretkey123")

    result = await sender.send(
        endpoint_url="https://yourserver.com/webhooks",
        event_type="payment.completed",
        data={
            "payment_id": "pay_123",
            "amount": 4999,
            "currency": "usd",
            "customer_id": "cus_abc"
        }
    )
    print(result)
```

---

### webhook_receiver.py — FastAPI Endpoint

```python
import json
import hmac
import hashlib
import redis
import asyncio
from datetime import datetime
from fastapi import FastAPI, Request, HTTPException, BackgroundTasks
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

app = FastAPI()
r = redis.Redis(host="localhost", port=6379, decode_responses=True)

WEBHOOK_SECRET = "whsec_mysecretkey123"
MAX_RETRIES = 7
RETRY_DELAYS = [0, 5, 30, 300, 1800, 7200, 43200]  # seconds


def verify_signature(raw_body: bytes, signature_header: str) -> bool:
    if not signature_header or not signature_header.startswith("sha256="):
        return False
    expected = "sha256=" + hmac.new(
        WEBHOOK_SECRET.encode(), raw_body, hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(expected, signature_header)


def is_duplicate(event_id: str) -> bool:
    return r.set(f"webhook:seen:{event_id}", "1", nx=True, ex=86400) is None


async def process_payment_completed(data: dict):
    """Actual business logic — runs in background."""
    payment_id = data.get("payment_id")
    logger.info(f"Processing payment {payment_id}...")

    await asyncio.sleep(0.1)  # Simulate DB write

    # In production: update DB, send email, trigger fulfillment, etc.
    logger.info(f"Payment {payment_id} processed successfully")


async def dispatch_event(event: dict):
    """Route event to the right handler."""
    event_type = event.get("type")
    data = event.get("data", {})

    handlers = {
        "payment.completed": process_payment_completed,
        # "payment.failed": process_payment_failed,
        # "customer.created": process_customer_created,
    }

    handler = handlers.get(event_type)
    if handler:
        await handler(data)
    else:
        logger.warning(f"No handler for event type: {event_type}")


@app.post("/webhooks")
async def receive_webhook(request: Request, background_tasks: BackgroundTasks):
    """
    Main webhook receiver.
    - Verifies signature
    - Deduplicates
    - Returns 200 immediately
    - Processes async in background
    """
    # 1. Get raw body (MUST be raw bytes for signature verification)
    raw_body = await request.body()

    # 2. Log incoming request
    logger.info(f"Webhook received from {request.client.host}")

    # 3. Verify signature — reject if invalid
    signature = request.headers.get("X-Signature-256", "")
    if not verify_signature(raw_body, signature):
        logger.warning("Invalid webhook signature")
        raise HTTPException(status_code=401, detail="Invalid signature")

    # 4. Parse payload
    try:
        event = json.loads(raw_body)
    except json.JSONDecodeError:
        raise HTTPException(status_code=400, detail="Invalid JSON")

    event_id = event.get("id")
    if not event_id:
        raise HTTPException(status_code=400, detail="Missing event ID")

    # 5. Deduplicate
    if is_duplicate(event_id):
        logger.info(f"Duplicate event {event_id}, ignoring")
        return {"status": "ok", "note": "duplicate"}

    # 6. Return 200 IMMEDIATELY — schedule processing for background
    background_tasks.add_task(dispatch_event, event)

    return {"status": "accepted", "event_id": event_id}


@app.get("/webhooks/health")
async def health():
    return {"status": "ok", "timestamp": datetime.utcnow().isoformat()}
```

---

## Testing Webhooks Locally

You need a public URL for the event source to POST to. Two tools:

**Option 1: ngrok**
```bash
# Install ngrok, then:
ngrok http 8000

# Output:
# Forwarding https://abc123.ngrok.io -> http://localhost:8000
# Use https://abc123.ngrok.io/webhooks as your webhook URL
```

**Option 2: smee.io (free, no install)**
```bash
npm install -g smee-client

# Create a channel at https://smee.io — get URL like:
# https://smee.io/abcDEF123

# Forward to local server:
smee --url https://smee.io/abcDEF123 --target http://localhost:8000/webhooks
```

**Test with curl:**
```bash
# Compute signature
BODY='{"id":"evt_test001","type":"payment.completed","created_at":"2024-01-01T00:00:00Z","data":{"payment_id":"pay_001"}}'
SECRET="whsec_mysecretkey123"
SIG="sha256=$(echo -n "$BODY" | openssl dgst -sha256 -hmac "$SECRET" | cut -d' ' -f2)"

curl -X POST http://localhost:8000/webhooks \
  -H "Content-Type: application/json" \
  -H "X-Signature-256: $SIG" \
  -d "$BODY"
```

---

## Key Takeaways

> Return 200 fast, process async. This is the single most important rule for webhook receivers.

> Signature verification + idempotency keys together give you security and reliability.

> The combination of at-least-once delivery + idempotent processing = effectively exactly-once outcomes.

> Dead letter queues prevent silent data loss — always implement them for production webhook systems.
