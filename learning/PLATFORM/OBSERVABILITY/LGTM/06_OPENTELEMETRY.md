# 06 — OpenTelemetry & Grafana Alloy

## What is OpenTelemetry?

OpenTelemetry (OTel) is the **CNCF standard for vendor-neutral telemetry instrumentation**. It provides:
- A unified SDK for generating metrics, logs, and traces in your application code
- A wire protocol (OTLP) for sending telemetry data
- A Collector for receiving, processing, and exporting telemetry

> Think of it as: the USB-C standard for observability — instrument once, send anywhere (Tempo, Jaeger, Datadog, Zipkin, etc.)

---

## OTel Architecture in LGTM

```
┌──────────────────────────────────────────────┐
│               YOUR APPLICATION               │
│                                              │
│  ┌─────────────────────────────────────┐     │
│  │        OTel SDK                     │     │
│  │  - Traces (spans, context prop)     │     │
│  │  - Metrics (counters, histograms)   │     │
│  │  - Logs (bridge to existing logger) │     │
│  └──────────────┬──────────────────────┘     │
└─────────────────┼────────────────────────────┘
                  │ OTLP (gRPC:4317 / HTTP:4318)
                  ▼
┌─────────────────────────────────────────────┐
│          GRAFANA ALLOY (or OTel Collector)  │
│                                             │
│  Receive → Process → Export                 │
│    OTLP  →  filter  →  Loki (logs)          │
│            batch    →  Tempo (traces)       │
│            sample   →  Mimir (metrics)      │
└─────────────────────────────────────────────┘
```

---

## OpenTelemetry SDK Setup

### Python (FastAPI)
```bash
pip install opentelemetry-distro opentelemetry-exporter-otlp-proto-grpc
opentelemetry-bootstrap -a install  # auto-installs instrumentations
```

```python
# main.py
from opentelemetry import trace, metrics
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.metrics import MeterProvider
from opentelemetry.exporter.otlp.proto.grpc.metric_exporter import OTLPMetricExporter
from opentelemetry.sdk.metrics.export import PeriodicExportingMetricReader
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor
from opentelemetry.instrumentation.sqlalchemy import SQLAlchemyInstrumentor

import os

OTLP_ENDPOINT = os.getenv("OTLP_ENDPOINT", "http://alloy:4317")

# Traces
tracer_provider = TracerProvider()
tracer_provider.add_span_processor(
    BatchSpanProcessor(OTLPSpanExporter(endpoint=OTLP_ENDPOINT))
)
trace.set_tracer_provider(tracer_provider)

# Metrics
reader = PeriodicExportingMetricReader(
    OTLPMetricExporter(endpoint=OTLP_ENDPOINT),
    export_interval_millis=15000
)
metrics.set_meter_provider(MeterProvider(metric_readers=[reader]))

# Auto-instrument FastAPI + SQLAlchemy
app = FastAPI()
FastAPIInstrumentor.instrument_app(app)
SQLAlchemyInstrumentor().instrument()

# Custom span
tracer = trace.get_tracer(__name__)

@app.get("/checkout")
async def checkout(cart_id: str):
    with tracer.start_as_current_span("process_checkout") as span:
        span.set_attribute("cart.id", cart_id)
        span.set_attribute("cart.item_count", 3)
        result = await process_payment(cart_id)
        span.set_attribute("payment.status", result.status)
        return result
```

### Environment Variables (alternative to code config)
```bash
OTEL_SERVICE_NAME=payment-service
OTEL_EXPORTER_OTLP_ENDPOINT=http://alloy:4317
OTEL_EXPORTER_OTLP_PROTOCOL=grpc
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.1    # 10% sampling
OTEL_LOG_LEVEL=info

# Run with auto-instrumentation
opentelemetry-instrument python main.py
```

### Go
```go
package main

import (
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc"
    "go.opentelemetry.io/otel/sdk/trace"
    "go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp"
)

func initTracer(ctx context.Context) (*trace.TracerProvider, error) {
    exporter, err := otlptracegrpc.New(ctx,
        otlptracegrpc.WithEndpoint("alloy:4317"),
        otlptracegrpc.WithInsecure(),
    )
    if err != nil {
        return nil, err
    }

    tp := trace.NewTracerProvider(
        trace.WithBatcher(exporter),
        trace.WithResource(resource.NewWithAttributes(
            semconv.SchemaURL,
            semconv.ServiceName("my-service"),
            semconv.ServiceVersion("1.0.0"),
        )),
    )
    otel.SetTracerProvider(tp)
    return tp, nil
}

// Wrap HTTP handler with automatic tracing
http.Handle("/api", otelhttp.NewHandler(myHandler, "api-operation"))
```

---

## Grafana Alloy

Grafana Alloy is the **next-generation OpenTelemetry Collector** from Grafana Labs, replacing the legacy Prometheus Agent and Promtail. It uses a configuration language called **River** (`.alloy` files).

### Alloy vs OTel Collector

| Feature | Grafana Alloy | OTel Collector |
|---------|--------------|----------------|
| Config language | River (typed, readable) | YAML |
| Native integrations | Prometheus scraping, Loki, Tempo, Mimir | Plugin-based |
| Service discovery | Kubernetes, Docker, EC2, DNS | Plugin-based |
| UI | Built-in web UI at :12345 | None |
| Maintainer | Grafana Labs | CNCF |

### Alloy Configuration (River syntax)

```river
// alloy-config.alloy

// ─── RECEIVE ──────────────────────────────────────────
otelcol.receiver.otlp "default" {
  grpc {
    endpoint = "0.0.0.0:4317"
  }
  http {
    endpoint = "0.0.0.0:4318"
  }

  output {
    metrics = [otelcol.processor.batch.default.input]
    logs    = [otelcol.processor.batch.default.input]
    traces  = [otelcol.processor.batch.default.input]
  }
}

// ─── PROCESS ──────────────────────────────────────────
otelcol.processor.batch "default" {
  output {
    metrics = [otelcol.exporter.prometheus.mimir.input]
    logs    = [otelcol.exporter.loki.default.input]
    traces  = [otelcol.exporter.otlp.tempo.input]
  }
}

// ─── EXPORT ───────────────────────────────────────────
otelcol.exporter.otlp "tempo" {
  client {
    endpoint = "tempo:4317"
    tls {
      insecure = true
    }
  }
}

otelcol.exporter.loki "default" {
  forward_to = [loki.write.default.receiver]
}

loki.write "default" {
  endpoint {
    url = "http://loki:3100/loki/api/v1/push"
  }
}

otelcol.exporter.prometheus "mimir" {
  forward_to = [prometheus.remote_write.mimir.receiver]
}

prometheus.remote_write "mimir" {
  endpoint {
    url = "http://mimir:9009/api/v1/push"
  }
}

// ─── SCRAPE PROMETHEUS METRICS ────────────────────────
prometheus.scrape "app_metrics" {
  targets = [
    {"__address__" = "myapp:8000", "app" = "payment-service"},
  ]
  forward_to = [prometheus.remote_write.mimir.receiver]
  scrape_interval = "15s"
}

// ─── COLLECT DOCKER LOGS ──────────────────────────────
discovery.docker "containers" {
  host = "unix:///var/run/docker.sock"
}

loki.source.docker "containers" {
  host       = "unix:///var/run/docker.sock"
  targets    = discovery.docker.containers.targets
  forward_to = [loki.write.default.receiver]
}
```

### Alloy Kubernetes Config
```river
// Auto-discover all pods and scrape their /metrics endpoints
discovery.kubernetes "pods" {
  role = "pod"
}

discovery.relabel "pods" {
  targets = discovery.kubernetes.pods.targets
  rule {
    source_labels = ["__meta_kubernetes_pod_annotation_prometheus_io_scrape"]
    action        = "keep"
    regex         = "true"
  }
  rule {
    source_labels = ["__meta_kubernetes_pod_annotation_prometheus_io_port"]
    target_label  = "__address__"
    replacement   = "${__meta_kubernetes_pod_ip}:${1}"
    regex         = "(.+)"
  }
}

prometheus.scrape "kubernetes_pods" {
  targets    = discovery.relabel.pods.output
  forward_to = [prometheus.remote_write.mimir.receiver]
}
```

---

## OTLP Protocol

All LGTM components speak OTLP natively:

```
OTLP over gRPC (default, preferred):
  Endpoint: :4317
  Content-Type: application/grpc

OTLP over HTTP:
  Endpoint: :4318
  Traces:  POST /v1/traces
  Metrics: POST /v1/metrics
  Logs:    POST /v1/logs
  Content-Type: application/x-protobuf (or application/json)
```

---

## Semantic Conventions

OTel defines standard attribute names — use them for automatic Grafana dashboard compatibility:

```python
# HTTP
span.set_attribute("http.method", "POST")
span.set_attribute("http.url", "https://api.example.com/checkout")
span.set_attribute("http.status_code", 200)
span.set_attribute("http.request_content_length", 1234)

# Database
span.set_attribute("db.system", "postgresql")
span.set_attribute("db.name", "payments")
span.set_attribute("db.operation", "SELECT")
span.set_attribute("db.statement", "SELECT * FROM orders WHERE id = $1")

# Messaging
span.set_attribute("messaging.system", "kafka")
span.set_attribute("messaging.destination", "payment-events")
span.set_attribute("messaging.operation", "publish")

# Service identity (set in resource, not span)
resource.SERVICE_NAME = "payment-service"
resource.SERVICE_VERSION = "2.1.0"
resource.DEPLOYMENT_ENVIRONMENT = "production"
```

---

## Next Steps

→ `07_LOGQL.md` — Querying logs in Loki
→ `11_DEPLOYMENT.md` — Full Docker Compose and Kubernetes deployment setup
