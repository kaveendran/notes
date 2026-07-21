# 07 — LogQL: Loki Query Language

## What is LogQL?

LogQL is Loki's query language, inspired by PromQL. Every LogQL query starts with a **log stream selector** (which streams to fetch) and optionally adds a **pipeline** (how to filter and transform them).

---

## Query Structure

```
{label_selector} | pipeline_stage_1 | pipeline_stage_2 | ...
```

There are two query types:
- **Log queries** → return log lines
- **Metric queries** → return numeric time-series (aggregated from logs)

---

## Log Stream Selector

The selector uses label matchers inside `{}`:

```logql
# Exact match
{app="payment-service"}

# Regex match
{app=~"payment.*|checkout.*"}

# Negative match
{app="api", env!="dev"}

# Negative regex
{app!~"test.*"}

# Multiple labels (AND)
{app="api", env="production", region="us-east-1"}
```

---

## Pipeline Stages

### 1. Line Filter (fast, runs first)
```logql
{app="api"} |= "error"           # contains "error"
{app="api"} != "debug"           # does NOT contain "debug"
{app="api"} |~ "ERR.*timeout"    # regex match
{app="api"} !~ "health.*check"   # regex NOT match
```

### 2. Parser — JSON
```logql
# Parse JSON log lines into fields
{app="api"} | json

# Extract specific fields
{app="api"} | json status_code="response.status", user="context.user_id"

# After parsing, filter on fields
{app="api"} | json | status_code >= 500

# Example log line:
# {"level":"error","msg":"payment failed","user_id":"u123","amount":99.99,"status_code":500}
{app="payment"} | json | level="error" | amount > 50
```

### 3. Parser — Logfmt
```logql
# Parse logfmt (key=value pairs)
{app="api"} | logfmt

# Example log line:
# level=error method=POST path=/checkout duration=1532ms status=500
{app="api"} | logfmt | status=500 | duration > 1000
```

### 4. Parser — Pattern
```logql
# Named capture groups from unstructured logs
{app="nginx"} | pattern `<ip> - - [<_>] "<method> <path> <_>" <status> <bytes>`

# Example log line:
# 192.168.1.1 - - [01/Jan/2024] "POST /api/checkout HTTP/1.1" 500 1234
{app="nginx"} | pattern `... "<method> <path> <_>" <status> <_>` | status="500"
```

### 5. Parser — Regexp
```logql
{app="legacy"} | regexp `(?P<level>\w+)\s+(?P<msg>.*)`
```

### 6. Label Filter (after parsing)
```logql
{app="api"} | json
  | status_code >= 400
  | duration_ms > 500
  | method = "POST"
  | env != "dev"
```

### 7. Line Format (reshape output)
```logql
{app="api"} | json
  | line_format "{{.level}} [{{.trace_id}}] {{.msg}} ({{.duration_ms}}ms)"
```

### 8. Label Format (rename/compute labels)
```logql
{app="api"} | json
  | label_format status=status_code, latency=duration_ms
```

### 9. Drop/Keep Labels
```logql
{app="api"} | json | drop __error__, filename
{app="api"} | json | keep level, msg, trace_id
```

---

## Metric Queries

Convert log streams into numeric metrics using aggregation functions.

### Rate and Count
```logql
# Requests per second (log lines per second)
rate({app="api"}[5m])

# Total log count over a range
count_over_time({app="api"}[1h])

# Count with filter
count_over_time({app="api"} |= "error" [5m])
```

### Aggregation Over Multiple Streams
```logql
# Sum request rate across all services
sum(rate({app=~".*-service"}[5m])) by (app)

# Top 5 services by error rate
topk(5,
  sum(rate({app=~".*"} |= "error" [5m])) by (app)
)

# Error rate as percentage
sum(rate({app="api"} |= "error" [5m]))
/
sum(rate({app="api"} [5m]))
* 100
```

### Byte Rate
```logql
bytes_rate({app="api"}[5m])         # bytes ingested per second
bytes_over_time({app="api"}[1h])    # total bytes in window
```

### Quantile Over Time (latency from parsed logs)
```logql
# P99 latency extracted from JSON logs
quantile_over_time(0.99,
  {app="api"} | json | unwrap duration_ms [5m]
) by (endpoint)

# Average latency
avg_over_time(
  {app="api"} | json | unwrap duration_ms [5m]
) by (endpoint)
```

### `unwrap` — Numeric Values from Log Fields
```logql
# Max response size
max_over_time(
  {app="api"} | json | unwrap response_bytes [5m]
) by (service)

# Sum of errors by status code
sum by (status_code) (
  count_over_time(
    {app="api"} | json | status_code >= 400 [5m]
  )
)
```

---

## Practical Examples

### Find All Errors in the Last Hour
```logql
{env="production"} |= "ERROR" | json | level="error"
```

### Trace a Specific Request
```logql
{app=~".*"} | json | trace_id="4bf92f3577b34da6a3ce929d0e0e4736"
```

### Slow API Calls (>2s)
```logql
{app="api"} | json | duration_ms > 2000
  | line_format "{{.method}} {{.path}} took {{.duration_ms}}ms"
```

### Error Rate Dashboard Query
```logql
sum(rate({env="production"} |= "error" [5m])) by (app)
/
sum(rate({env="production"} [5m])) by (app)
```

### Top Endpoints by Request Count
```logql
topk(10,
  sum by (path) (
    count_over_time({app="api"} | json [5m])
  )
)
```

### Kubernetes Pod Logs with Filtering
```logql
{namespace="payments", container="api"}
  | json
  | level="error"
  | line_format "[{{.pod}}] {{.msg}}"
```

---

## LogQL Cheat Sheet

```logql
# Stream selectors
{k="v"}          exact match
{k!="v"}         not equal
{k=~"regex"}     regex match
{k!~"regex"}     regex NOT match

# Line filters
|= "string"      contains
!= "string"      not contains
|~ "regex"       regex match
!~ "regex"       regex not match

# Parsers
| json
| logfmt
| pattern `...`
| regexp `(?P<name>...)`

# Field filters (after parse)
| field = "value"
| field >= 500
| field =~ "regex"

# Metric functions
rate({...}[5m])
count_over_time({...}[5m])
bytes_rate({...}[5m])
sum_over_time({...} | unwrap field [5m])
avg_over_time({...} | unwrap field [5m])
max_over_time({...} | unwrap field [5m])
quantile_over_time(0.99, {..} | unwrap f [5m])

# Aggregations
sum(...) by (label)
avg(...) by (label)
max(...) by (label)
topk(5, ...)
```

---

## Next Steps

→ `08_PROMQL.md` — PromQL for querying Mimir/Prometheus metrics
→ `09_TRACEQL.md` — TraceQL for querying Tempo traces
