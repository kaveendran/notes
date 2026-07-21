# P02 — Instrument a Python App with OpenTelemetry

## Objective
Add OpenTelemetry instrumentation to a FastAPI application and see traces, logs, and metrics flow into the local LGTM stack from P01.

## Prerequisites
- P01 local LGTM stack running
- Python 3.11+
- `pip` available

## Estimated Time: 60–90 minutes

---

## Step 1: Create the Sample App

```bash
mkdir otel-demo-app && cd otel-demo-app
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

pip install fastapi uvicorn httpx structlog \
  opentelemetry-distro \
  opentelemetry-exporter-otlp-proto-grpc \
  opentelemetry-instrumentation-fastapi \
  opentelemetry-instrumentation-httpx \
  prometheus-client
```

---

## Step 2: Telemetry Setup Module

```python
# telemetry.py
import os
import logging
from opentelemetry import trace, metrics
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.sdk.trace.sampling import TraceIdRatioBased
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.metrics import MeterProvider
from opentelemetry.sdk.metrics.export import PeriodicExportingMetricReader
from opentelemetry.exporter.otlp.proto.grpc.metric_exporter import OTLPMetricExporter
from opentelemetry.sdk.resources import Resource
from opentelemetry.semconv.resource import ResourceAttributes
import structlog


OTLP_ENDPOINT = os.getenv("OTLP_ENDPOINT", "http://localhost:4317")
SERVICE_NAME = os.getenv("OTEL_SERVICE_NAME", "demo-api")
ENV = os.getenv("DEPLOYMENT_ENV", "local")


def setup_telemetry():
    resource = Resource.create({
        ResourceAttributes.SERVICE_NAME: SERVICE_NAME,
        ResourceAttributes.SERVICE_VERSION: "1.0.0",
        ResourceAttributes.DEPLOYMENT_ENVIRONMENT: ENV,
    })

    # Traces
    tracer_provider = TracerProvider(
        resource=resource,
        sampler=TraceIdRatioBased(1.0),  # 100% sampling for dev
    )
    tracer_provider.add_span_processor(
        BatchSpanProcessor(
            OTLPSpanExporter(endpoint=OTLP_ENDPOINT, insecure=True)
        )
    )
    trace.set_tracer_provider(tracer_provider)

    # Metrics
    metric_reader = PeriodicExportingMetricReader(
        OTLPMetricExporter(endpoint=OTLP_ENDPOINT, insecure=True),
        export_interval_millis=15000,
    )
    meter_provider = MeterProvider(resource=resource, metric_readers=[metric_reader])
    metrics.set_meter_provider(meter_provider)

    return trace.get_tracer(SERVICE_NAME), metrics.get_meter(SERVICE_NAME)


def setup_logging():
    """Configure structlog to include trace IDs automatically."""
    def add_trace_context(logger, method, event_dict):
        span = trace.get_current_span()
        ctx = span.get_span_context()
        if ctx.is_valid:
            event_dict["traceID"] = format(ctx.trace_id, "032x")
            event_dict["spanID"] = format(ctx.span_id, "016x")
        return event_dict

    structlog.configure(
        processors=[
            structlog.stdlib.filter_by_level,
            structlog.stdlib.add_logger_name,
            structlog.stdlib.add_log_level,
            add_trace_context,
            structlog.stdlib.TimeStamper(fmt="iso"),
            structlog.processors.JSONRenderer(),
        ],
        wrapper_class=structlog.BoundLogger,
        context_class=dict,
        logger_factory=structlog.PrintLoggerFactory(),
    )
    logging.basicConfig(level=logging.INFO)
    return structlog.get_logger()
```

---

## Step 3: The FastAPI Application

```python
# main.py
import random
import asyncio
from contextlib import asynccontextmanager
from fastapi import FastAPI, HTTPException
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor
from opentelemetry.instrumentation.httpx import HTTPXClientInstrumentor
from opentelemetry import trace
from prometheus_client import Counter, Histogram, make_asgi_app
import httpx

from telemetry import setup_telemetry, setup_logging

tracer, meter = setup_telemetry()
log = setup_logging()

# Custom metrics
order_counter = meter.create_counter(
    "orders_processed_total",
    description="Total number of orders processed",
    unit="1",
)

payment_duration = meter.create_histogram(
    "payment_processing_duration_seconds",
    description="Payment processing duration",
    unit="s",
)

cart_value = meter.create_histogram(
    "cart_value_usd",
    description="Cart value at checkout",
    unit="USD",
)


@asynccontextmanager
async def lifespan(app: FastAPI):
    log.info("application_started", service="demo-api", env="local")
    yield
    log.info("application_stopped")


app = FastAPI(title="LGTM Demo API", lifespan=lifespan)
FastAPIInstrumentor.instrument_app(app)
HTTPXClientInstrumentor().instrument()


@app.get("/health")
async def health():
    return {"status": "ok"}


@app.post("/checkout")
async def checkout(user_id: str, cart_total: float):
    with tracer.start_as_current_span("process_checkout") as span:
        span.set_attribute("user.id", user_id)
        span.set_attribute("cart.total", cart_total)
        span.set_attribute("cart.currency", "USD")

        log.info("checkout_started", user_id=user_id, cart_total=cart_total)

        # Simulate validation
        with tracer.start_as_current_span("validate_cart"):
            await asyncio.sleep(random.uniform(0.01, 0.05))
            if cart_total <= 0:
                raise HTTPException(status_code=400, detail="Invalid cart total")

        # Simulate payment processing
        with tracer.start_as_current_span("process_payment") as payment_span:
            import time
            start = time.time()
            await asyncio.sleep(random.uniform(0.1, 0.5))

            # 5% failure rate
            if random.random() < 0.05:
                payment_span.set_status(
                    trace.Status(trace.StatusCode.ERROR, "Payment gateway timeout")
                )
                log.error("payment_failed", user_id=user_id, reason="gateway_timeout")
                raise HTTPException(status_code=502, detail="Payment gateway timeout")

            duration = time.time() - start
            payment_duration.record(duration, {"payment_method": "card"})
            payment_span.set_attribute("payment.duration_ms", int(duration * 1000))

        # Simulate notification
        with tracer.start_as_current_span("send_notification"):
            await asyncio.sleep(random.uniform(0.01, 0.03))

        order_id = f"ORD-{random.randint(10000, 99999)}"
        cart_value.record(cart_total, {"currency": "USD"})
        order_counter.add(1, {"status": "success", "payment_method": "card"})

        log.info("checkout_completed",
                 user_id=user_id,
                 order_id=order_id,
                 cart_total=cart_total)

        span.set_attribute("order.id", order_id)
        return {"order_id": order_id, "status": "confirmed", "total": cart_total}


@app.get("/orders/{order_id}")
async def get_order(order_id: str):
    with tracer.start_as_current_span("get_order") as span:
        span.set_attribute("order.id", order_id)
        await asyncio.sleep(random.uniform(0.005, 0.02))
        log.info("order_fetched", order_id=order_id)
        return {"order_id": order_id, "status": "shipped"}


# Expose Prometheus metrics endpoint (optional alongside OTLP)
metrics_app = make_asgi_app()
app.mount("/metrics", metrics_app)
```

---

## Step 4: Run the App

```bash
# Set OTLP endpoint to Alloy
export OTLP_ENDPOINT=http://localhost:4327  # Alloy's OTLP gRPC port
export OTEL_SERVICE_NAME=demo-api
export DEPLOYMENT_ENV=local

uvicorn main:app --host 0.0.0.0 --port 8080 --reload
```

---

## Step 5: Generate Traffic

```bash
# Simple load generator
for i in $(seq 1 50); do
  USER_ID="user_$(( RANDOM % 100 ))"
  TOTAL=$(echo "scale=2; $RANDOM / 100" | bc)
  curl -s -X POST "http://localhost:8080/checkout?user_id=$USER_ID&cart_total=$TOTAL" > /dev/null
  sleep 0.2
done

# Or use a load testing tool
pip install httpx
python - <<'EOF'
import httpx, asyncio, random

async def load():
    async with httpx.AsyncClient() as client:
        for _ in range(100):
            try:
                await client.post(
                    "http://localhost:8080/checkout",
                    params={"user_id": f"u{random.randint(1,50)}", "cart_total": random.uniform(10, 500)}
                )
            except Exception:
                pass
            await asyncio.sleep(0.1)

asyncio.run(load())
EOF
```

---

## Step 6: Explore the Data in Grafana

### Traces (Tempo)
1. Grafana → Explore → Tempo
2. Query: `{resource.service.name="demo-api"}`
3. Find a slow checkout trace (sort by duration)
4. Click → see span waterfall: `process_checkout` → `validate_cart` → `process_payment`

### Logs (Loki)
1. Grafana → Explore → Loki
2. Query: `{service_name="demo-api"} | json`
3. Filter errors: `{service_name="demo-api"} | json | level="error"`
4. Find a trace ID in a log line → click → jumps to Tempo

### Metrics (Mimir)
1. Grafana → Explore → Mimir
2. Query: `rate(orders_processed_total[5m])`
3. Query: `histogram_quantile(0.99, rate(payment_processing_duration_seconds_bucket[5m]))`

---

## Step 7: Add a Simple Dashboard

In Grafana, create a new dashboard with these panels:

| Panel | Query |
|-------|-------|
| Request Rate | `sum(rate(http_server_request_count_total{service_name="demo-api"}[5m]))` |
| Error Rate % | `100 * sum(rate(http_server_request_count_total{status_code=~"5.."}[5m])) / sum(rate(http_server_request_count_total[5m]))` |
| P99 Latency | `histogram_quantile(0.99, sum(rate(http_server_duration_milliseconds_bucket{service_name="demo-api"}[5m])) by (le))` |
| Orders/sec | `rate(orders_processed_total[5m])` |
| Checkout logs | LogQL: `{service_name="demo-api"} \| json \| level="info"` |

---

## Verification Checklist

- [ ] App runs without errors
- [ ] `/health` returns `{"status": "ok"}`
- [ ] Traces appear in Tempo after traffic generation
- [ ] Logs appear in Loki (JSON structured)
- [ ] Metrics appear in Mimir (`orders_processed_total`)
- [ ] Clicking trace ID in Loki jumps to Tempo (derived fields)
- [ ] Error traces (5% failure rate) visible in Tempo with `{status=error}`

## Next Lab

→ `P03_DASHBOARDS_AND_ALERTS.md` — Build dashboards and set up alerts for this app
