# 09 — TraceQL: Tempo Query Language

## What is TraceQL?

TraceQL is Tempo's query language for **searching, filtering, and analyzing distributed traces**. Unlike LogQL (which searches log content) or PromQL (which aggregates numbers), TraceQL operates on the structure of traces — finding specific spans, conditions, and patterns across service call graphs.

---

## Query Structure

```
{ spanset-pipeline } | aggregation

# Simple span filter
{.http.status_code = 500}

# With aggregation
{ status = error } | count() > 3
```

---

## Span Attributes

### Span Intrinsics (built-in fields)
```traceql
{duration > 2s}                    # span duration
{status = error}                   # span status: ok, error, unset
{status = ok}
{name = "POST /checkout"}          # span name/operation
{kind = server}                    # span kind: client, server, producer, consumer, internal
{kind = client}
{rootName = "GET /api/users"}      # name of the root span
{rootService = "frontend"}         # service of the root span
{traceDuration > 5s}               # total trace duration
```

### Resource Attributes (service-level metadata)
```traceql
{resource.service.name = "payment-service"}
{resource.k8s.namespace.name = "production"}
{resource.k8s.pod.name =~ "api-.*"}
{resource.deployment.environment = "production"}
```

### Span Attributes (operation-level metadata)
```traceql
{.http.status_code = 500}
{.http.method = "POST"}
{.http.url =~ ".*/checkout"}
{.db.system = "postgresql"}
{.db.statement =~ ".*SELECT.*orders.*"}
{.messaging.system = "kafka"}
{.rpc.grpc.status_code = 2}        # gRPC status codes
{.cart.id = "abc123"}              # custom attributes
```

---

## Comparison Operators

```traceql
=     equal
!=    not equal
>     greater than
>=    greater than or equal
<     less than
<=    less than or equal
=~    regex match
!~    regex NOT match
```

---

## Combining Conditions (Spanset Pipeline)

```traceql
# AND — span must match both
{resource.service.name = "api" && .http.status_code = 500}

# OR — span matches either
{.http.status_code = 500 || .http.status_code = 503}

# NOT
{!(.http.status_code = 200)}

# Combined
{
  resource.service.name = "payment-service" &&
  .http.status_code >= 500 &&
  duration > 1s
}
```

---

## Structural Operators (Multi-Span Queries)

These query relationships between spans within a trace.

### `>>` — Descendant (A is ancestor of B)
```traceql
# Traces where auth-service has a slow DB call somewhere below it
{resource.service.name = "auth-service"} >> {.db.system = "postgresql" && duration > 500ms}
```

### `>` — Child (B is a direct child of A)
```traceql
# Direct parent-child relationship
{name = "process_order"} > {name = "charge_card"}
```

### `~` — Sibling (same parent)
```traceql
{name = "auth"} ~ {name = "rate-limit"}
```

### `&&` Between Spansets
```traceql
# Trace contains BOTH conditions (in any span)
{resource.service.name = "frontend"} && {status = error}
```

### `||` Between Spansets
```traceql
# Trace matches either condition
{.http.status_code = 500} || {duration > 10s}
```

---

## Aggregation Functions

Apply after `|` to aggregate metrics across matching spansets:

```traceql
# Count of matching spans in each trace
{status = error} | count() > 3

# Average duration of matching spans
{.db.system = "postgresql"} | avg(duration) > 200ms

# Max duration
{resource.service.name = "api"} | max(duration) > 5s

# Min duration
{.http.status_code = 200} | min(duration)

# Sum
{.http.method = "POST"} | sum(duration) > 10s
```

---

## Pipeline Operations

Chain operations to refine results:

```traceql
# Filter + select specific attributes
{status = error}
| select(.http.status_code, .http.url, resource.service.name)

# Filter spans by attribute after initial selection
{resource.service.name = "api"}
| {.http.status_code >= 400}
```

---

## Practical Examples

### Find All Errors in Production
```traceql
{resource.deployment.environment = "production" && status = error}
```

### Slow Checkout Flow (>3s end-to-end)
```traceql
{rootName = "POST /checkout" && traceDuration > 3s}
```

### Slow Database Calls from Specific Service
```traceql
{resource.service.name = "payment-service"} >> {.db.system = "postgresql" && duration > 1s}
```

### Find Traces with Cascading Errors (>3 error spans)
```traceql
{status = error} | count() > 3
```

### Specific User's Requests
```traceql
{.user.id = "user_12345"}
```

### gRPC Errors
```traceql
{.rpc.grpc.status_code != 0 && kind = client}
```

### HTTP 5xx in Specific Namespace
```traceql
{resource.k8s.namespace.name = "payments" && .http.status_code >= 500}
```

### Service-to-Service Slow Calls
```traceql
# Any span where frontend calls api and it takes >2s
{resource.service.name = "frontend" && kind = client}
>> {resource.service.name = "api-service" && duration > 2s}
```

---

## TraceQL vs Other Query Languages

| Feature | TraceQL | LogQL | PromQL |
|---------|---------|-------|--------|
| Data type | Distributed traces | Log lines | Numeric time-series |
| Primary use | Find specific traces, understand call paths | Search/aggregate log content | Alert on metrics, dashboards |
| Temporal | Yes (trace/span duration) | Yes (time range) | Yes (time range) |
| Structural queries | Yes (parent-child, ancestor) | No | No |
| Aggregation | count, avg, max, min, sum | rate, count, quantile | Full math |

---

## TraceQL in Grafana Explore

```
1. Data source: Tempo
2. Query type: Search or TraceQL
3. Enter query: {status=error && traceDuration > 2s}
4. Results: list of matching traces
5. Click trace → opens span waterfall view
6. Click span → see attributes, linked logs (if configured)
```

---

## Next Steps

→ `10_ALERTING.md` — Alerting in the LGTM stack
→ `04_TEMPO.md` — Back to Tempo architecture and sampling
