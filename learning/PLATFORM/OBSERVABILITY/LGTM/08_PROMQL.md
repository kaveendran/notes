# 08 — PromQL: Prometheus Query Language

## What is PromQL?

PromQL is the **query language for Prometheus and Mimir**. It operates on time-series data (metrics) and is optimized for computing rates, aggregations, and alerting conditions. All Grafana dashboards querying Mimir use PromQL.

---

## Data Model

A time-series is uniquely identified by a **metric name + label set**:

```
http_requests_total{method="POST", endpoint="/checkout", status="200"} → float64 value @ timestamp

# Same metric, different label values = different time-series
http_requests_total{method="GET", endpoint="/health", status="200"}
http_requests_total{method="POST", endpoint="/login", status="500"}
```

---

## Selectors

### Instant Vector (single point in time)
```promql
# All time-series matching this metric+labels
http_requests_total{job="api"}

# Exact label match
http_requests_total{method="POST", status="200"}

# Regex match
http_requests_total{endpoint=~"/api/.*"}

# Negative match
http_requests_total{status!="200"}

# Negative regex
http_requests_total{job!~"test.*"}
```

### Range Vector (time window — required for rate/increase)
```promql
# Last 5 minutes of data points
http_requests_total{job="api"}[5m]

# Last 1 hour
http_request_duration_seconds_bucket[1h]
```

---

## Core Functions

### `rate()` — Per-Second Average Rate of Increase
Use for **counters**. Handles resets (counter going to 0 on restart).

```promql
# Requests per second over last 5 min
rate(http_requests_total[5m])

# Rule: range window should be at least 4× scrape interval
# If scrape_interval=15s, use [1m] minimum; prefer [5m]
```

### `increase()` — Total Increase Over a Window
```promql
# How many requests in the last hour?
increase(http_requests_total[1h])
```

### `irate()` — Instant Rate (last two data points)
Use for volatile, spiky metrics. Less smoothing than `rate()`.
```promql
irate(http_requests_total[5m])
```

### `delta()` / `idelta()` — Change for Gauges
```promql
# How much did memory grow in the last 10 minutes?
delta(process_resident_memory_bytes[10m])
```

### `histogram_quantile()` — Percentile from Histogram
```promql
# P99 latency
histogram_quantile(0.99,
  sum(rate(http_request_duration_seconds_bucket[5m])) by (le)
)

# P99 per service
histogram_quantile(0.99,
  sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service)
)
```

### `predict_linear()` — Forecasting
```promql
# Will disk fill up in 4 hours?
predict_linear(node_filesystem_avail_bytes[1h], 4*3600) < 0
```

---

## Aggregation Operators

```promql
sum(http_requests_total) by (service)     # sum, grouped by service
avg(cpu_usage_percent) by (instance)      # average
max(memory_usage_bytes) by (pod)          # max
min(...)
count(up)                                  # count series
count_values("version", app_version)       # count by value
topk(5, sum(rate(...)) by (service))       # top N
bottomk(3, ...)                            # bottom N
stddev(...)                                # standard deviation
quantile(0.95, ...)                        # quantile across series
```

---

## Binary Operators

### Arithmetic
```promql
# Bytes to MB
node_memory_MemFree_bytes / 1024 / 1024

# Error ratio
http_requests_total{status=~"5.."} / http_requests_total
```

### Comparison
```promql
# Is error rate above 5%?
(rate(http_errors_total[5m]) / rate(http_requests_total[5m])) > 0.05

# Disk usage > 90%
(node_filesystem_size_bytes - node_filesystem_free_bytes) / node_filesystem_size_bytes > 0.9
```

### Logical
```promql
# Instances with CPU > 80% AND memory > 90%
(cpu_usage > 80) and (memory_usage > 90)

# Instances with either condition
(cpu_usage > 80) or (memory_usage > 90)

# Unless — filter out matching series
http_requests_total unless http_requests_ignored_total
```

### Vector Matching
```promql
# Match on specific labels between two metrics
http_request_duration_seconds_sum
/
http_request_duration_seconds_count

# Many-to-one matching
sum(container_cpu_usage) by (pod)
* on(pod) group_left(node)
  kube_pod_info
```

---

## Common Patterns (RED Method)

RED = Rate, Errors, Duration — the three metrics every service should expose.

### Request Rate (throughput)
```promql
sum(rate(http_requests_total[5m])) by (service)
```

### Error Rate
```promql
# Absolute error rate (errors/sec)
sum(rate(http_requests_total{status=~"5.."}[5m])) by (service)

# Error ratio (%)
100 * sum(rate(http_requests_total{status=~"5.."}[5m])) by (service)
    / sum(rate(http_requests_total[5m])) by (service)
```

### Duration / Latency
```promql
# P50, P95, P99
histogram_quantile(0.50, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service))
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service))
histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service))

# Average latency
sum(rate(http_request_duration_seconds_sum[5m])) by (service)
/
sum(rate(http_request_duration_seconds_count[5m])) by (service)
```

---

## USE Method (Infrastructure)

USE = Utilization, Saturation, Errors — for infrastructure components.

```promql
# CPU Utilization
1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) by (instance)

# Memory Utilization
1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)

# Disk Utilization
1 - (node_filesystem_avail_bytes / node_filesystem_size_bytes)

# Network Saturation (packet drops)
rate(node_network_receive_drop_total[5m])
```

---

## Alerting Rules

```yaml
# alerting-rules.yaml
groups:
  - name: api_alerts
    rules:
      - alert: HighErrorRate
        expr: |
          (
            sum(rate(http_requests_total{status=~"5.."}[5m])) by (service)
            /
            sum(rate(http_requests_total[5m])) by (service)
          ) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate on {{ $labels.service }}"
          description: "Error rate is {{ $value | humanizePercentage }} for {{ $labels.service }}"

      - alert: SlowP99Latency
        expr: |
          histogram_quantile(0.99,
            sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service)
          ) > 1.0
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "P99 latency above 1s for {{ $labels.service }}"

      - alert: ServiceDown
        expr: up{job=~".*service.*"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Service {{ $labels.instance }} is down"
```

---

## Useful Subqueries

Subqueries allow range queries on instant-vector expressions:

```promql
# Max error rate over the past 1 hour, sampled every 5 minutes
max_over_time(
  (rate(http_errors_total[5m]))[1h:5m]
)
```

---

## PromQL Cheat Sheet

```promql
# Selectors
metric_name{k="v", k2=~"regex"}

# Range vector
metric_name[5m]    # 5m window for rate/increase

# Key functions
rate(counter[5m])                 # per-second rate
increase(counter[1h])             # total increase
histogram_quantile(0.99, ...)     # percentile
delta(gauge[10m])                 # change
predict_linear(gauge[1h], 3600)   # forecast

# Aggregations (always include by() for meaningful results)
sum(...) by (label)
avg(...) by (label)
topk(5, ...)
count(...)

# $__rate_interval in Grafana
# Use $__rate_interval instead of hardcoded [5m] in dashboards
# It auto-adjusts based on the dashboard time range
rate(http_requests_total[$__rate_interval])
```

---

## Next Steps

→ `09_TRACEQL.md` — TraceQL for querying traces in Tempo
→ `10_ALERTING.md` — Setting up alerting rules and routing
