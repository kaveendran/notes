# API Gateway — Observability

> **Goal:** Understand logging, metrics, and tracing at the gateway level — what to capture, where it goes, how to use it.

---

## The Three Pillars at the Gateway

| Pillar | What It Captures | Used For |
|---|---|---|
| **Logs** | Every request/response event with details | Debugging specific requests, audit trails |
| **Metrics** | Aggregated counts, rates, latencies | Dashboards, alerting, capacity planning |
| **Traces** | Request flow across services | Latency profiling, finding bottlenecks |

The gateway is the **ideal place** to instrument all three — it sees every request, it's between every client and service.

---

## Access Logs

Every gateway should log every request. Minimum fields:

```
{
  "timestamp": "2026-01-03T12:00:00.000Z",
  "request_id": "abc-123-def",          # unique ID for this request
  "method": "GET",
  "path": "/api/orders/123",
  "status": 200,
  "latency_ms": 47,
  "upstream_latency_ms": 43,            # time waiting for backend
  "client_ip": "203.0.113.5",
  "consumer_id": "user:42",             # from auth
  "route": "orders-route",
  "service": "order-service",
  "bytes_sent": 1024,
  "user_agent": "Mozilla/5.0..."
}
```

**NGINX access log format:**
```nginx
log_format main_json escape=json
  '{'
    '"time":"$time_iso8601",'
    '"request_id":"$request_id",'
    '"method":"$request_method",'
    '"uri":"$request_uri",'
    '"status":$status,'
    '"latency_ms":$request_time,'     # $request_time is in seconds, × 1000 for ms
    '"upstream_latency_ms":$upstream_response_time,'
    '"client_ip":"$remote_addr",'
    '"bytes_sent":$bytes_sent'
  '}';

access_log /var/log/nginx/access.log main_json;
```

**Log levels for errors:**
- `2xx` → info
- `4xx` → warning (client errors — noisy but expected)
- `5xx` → error (your problem — alert on these)
- `499` → warning (client disconnected before response — track these separately)

---

## Metrics — What to Measure

**The Four Golden Signals (from Google SRE book):**

| Signal | Metric | Alert When |
|---|---|---|
| **Latency** | p50, p95, p99 of response time | p99 > 500ms, p50 > 100ms |
| **Traffic** | Requests per second (RPS) | Sudden spike or drop |
| **Errors** | 5xx error rate | > 1% of requests |
| **Saturation** | CPU%, memory%, connection pool | > 80% sustained |

**Gateway-specific metrics:**
```
# Request counts
http_requests_total{method="GET", route="orders-route", status="200"} 14820
http_requests_total{method="GET", route="orders-route", status="500"} 3

# Latency histograms
http_request_duration_seconds{route="orders-route", quantile="0.5"} 0.034
http_request_duration_seconds{route="orders-route", quantile="0.95"} 0.112
http_request_duration_seconds{route="orders-route", quantile="0.99"} 0.487

# Rate limit hits
rate_limit_exceeded_total{consumer="user:42", route="orders-route"} 12

# Upstream health
upstream_healthy_targets{service="order-service"} 3
upstream_unhealthy_targets{service="order-service"} 1
```

**Kong Prometheus plugin:**
```yaml
plugins:
  - name: prometheus
    config:
      per_consumer: true           # break down metrics by consumer
      status_code_metrics: true
      latency_metrics: true
      bandwidth_metrics: true
      upstream_health_metrics: true
```

Exposes `/metrics` endpoint → scraped by Prometheus → dashboarded in Grafana.

---

## Distributed Tracing

**The problem:** A request touches Gateway → Order Service → Inventory Service → DB. Latency is 450ms. Which hop is slow?

**Tracing solution:** Every service adds timing spans. Spans are linked by a trace ID. Visualise the full journey.

```
Trace: abc-123-def  Total: 450ms

  Gateway                  0ms → 2ms    (routing, auth)
  ├── Order Service         2ms → 200ms  (slow!)
  │     ├── DB query        5ms → 190ms  (query is the bottleneck)
  └── Inventory Service   200ms → 448ms
        └── Redis lookup  201ms → 210ms
```

### How to implement

**Step 1: Gateway injects trace headers**
```yaml
# Kong OpenTelemetry plugin
plugins:
  - name: opentelemetry
    config:
      endpoint: http://otel-collector:4318/v1/traces
      resource_attributes:
        service.name: api-gateway
      propagation:
        - w3c       # W3C Trace Context — the standard
```

This adds headers to upstream requests:
```
traceparent: 00-abc123def456-89abcdef01234567-01
```

**Step 2: Services read and propagate trace headers**
```python
from opentelemetry import trace
from opentelemetry.propagate import extract

@app.get("/orders/{order_id}")
async def get_order(request: Request, order_id: int):
    # Extract trace context from incoming headers
    context = extract(dict(request.headers))
    
    with trace.get_tracer(__name__).start_as_current_span(
        "get_order", context=context
    ) as span:
        span.set_attribute("order.id", order_id)
        result = await db.get_order(order_id)
        return result
```

**Step 3: All spans flow to a collector (Jaeger, Tempo, Zipkin)**

---

## Request ID Propagation

Simpler than full tracing: every request gets a UUID. Log it everywhere.

**Gateway assigns the ID:**
```nginx
# NGINX — generate request ID
add_header X-Request-Id $request_id;                          # return to client
proxy_set_header X-Request-Id $request_id;                    # forward to service
```

**Service logs it:**
```python
import structlog
log = structlog.get_logger()

@app.middleware("http")
async def log_requests(request: Request, call_next):
    request_id = request.headers.get("X-Request-Id", "unknown")
    log.info("request", request_id=request_id, path=request.url.path)
    response = await call_next(request)
    return response
```

Now when a user reports "my request at 12:03 failed", you grep for request ID and find every log line across every service for that exact request.

---

## Alerting Rules

**Always alert on (page-worthy):**
```yaml
# Prometheus alerting rules
- alert: GatewayHighErrorRate
  expr: rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) > 0.01
  for: 2m
  annotations:
    summary: "Error rate > 1% for 2 minutes"

- alert: GatewayHighLatency
  expr: http_request_duration_seconds{quantile="0.99"} > 0.5
  for: 5m
  annotations:
    summary: "p99 latency > 500ms for 5 minutes"

- alert: UpstreamUnhealthy
  expr: upstream_unhealthy_targets > 0
  for: 1m
  annotations:
    summary: "One or more upstream targets are unhealthy"
```

**Warn on (ticket-worthy):**
```yaml
- alert: RateLimitSpike
  expr: rate(rate_limit_exceeded_total[5m]) > 100
  annotations:
    summary: "Rate limit hits > 100/min — potential attack or broken client"
```

---

## Audit Logging

For compliance (GDPR, SOC2, HIPAA): log who accessed what, when.

```json
{
  "event": "data_access",
  "timestamp": "2026-01-03T12:00:00Z",
  "request_id": "abc-123",
  "consumer_id": "user:42",
  "resource": "/api/orders/123",
  "method": "GET",
  "ip": "203.0.113.5",
  "result": "allowed"
}
```

Audit logs must be:
- **Tamper-evident** — append-only, ideally to an external system
- **Complete** — log denied requests too (failed auth attempts are the most important)
- **Retained** — minimum 90 days (SOC2), 1 year (HIPAA)

---

## Check Your Understanding

1. What are the four golden signals and what does each tell you?
2. A request takes 450ms total. Without tracing, how do you find which service is slow? With tracing?
3. What is a `traceparent` header and which standard defines it?
4. Why should you log 401/403 requests (denied requests)? What would you miss if you only logged allowed requests?
5. The gateway logs a request with `upstream_latency_ms: 350` but `latency_ms: 351`. What is the 1ms difference?
