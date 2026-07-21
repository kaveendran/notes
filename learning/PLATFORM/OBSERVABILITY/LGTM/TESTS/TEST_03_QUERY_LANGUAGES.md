# Test 03 — Query Languages (LogQL, PromQL, TraceQL)

## Instructions
Write queries from scratch. These are practical, hands-on questions. A working query counts; close alternatives may get partial credit.

---

## Section A — LogQL

**Q1.** Select all log streams from the `payment-service` app in the `production` environment:
```logql
// your answer
```

---

**Q2.** From those streams, filter to show only lines containing the word "error":
```logql
// your answer
```

---

**Q3.** Parse JSON logs and show only entries where `status_code` is 500 or higher:
```logql
// your answer
```

---

**Q4.** You have log lines in this format:
```
level=error method=POST path=/checkout duration_ms=1532 status=500
```
Write a LogQL query to parse these lines and filter to entries where `duration_ms > 1000`:
```logql
// your answer
```

---

**Q5.** What is the error in this query?
```logql
{app="api"} | json | level = "error" | response_time > 500
```

---

**Q6.** Write a LogQL **metric query** to compute the per-second rate of error log lines for `app="api"` over a 5-minute window:
```logql
// your answer
```

---

**Q7.** Using `quantile_over_time`, write a query for the P95 response time extracted from JSON log field `duration_ms` for `app="api"`:
```logql
// your answer
```

---

**Q8.** Format each matching log line to output just: `[traceID] ERROR: message` (fields: `trace_id`, `level`, `msg`):
```logql
// your answer (starting from {app="api"} | json ...)
```

---

## Section B — PromQL

**Q9.** Write a PromQL query for the per-second request rate of `http_requests_total` for `job="api"` over 5 minutes:
```promql
// your answer
```

---

**Q10.** What is the difference between `rate()` and `increase()`? When would you use each?

---

**Q11.** Write a PromQL query for the P99 HTTP request latency, grouped by `service`, using a histogram metric `http_request_duration_seconds`:
```promql
// your answer
```

---

**Q12.** Write a PromQL expression for the error rate (as a 0.0-1.0 ratio) where errors are `status_code=~"5.."`:
```promql
// your answer (metric: http_requests_total with label status_code)
```

---

**Q13.** Which of these PromQL queries is INCORRECT and why?

```
A) rate(http_requests_total[5m])
B) rate(memory_usage_bytes[5m])
C) histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))
D) increase(http_errors_total[1h])
```

---

**Q14.** Write a PromQL query to find the top 3 services by error rate:
```promql
// your answer
```

---

**Q15.** In a Grafana dashboard, why should you use `$__rate_interval` instead of a hardcoded `[5m]`?

---

**Q16.** Write a PromQL alerting expression that fires when disk usage exceeds 90%:
```promql
// Metrics available:
// node_filesystem_size_bytes{mountpoint, instance}
// node_filesystem_avail_bytes{mountpoint, instance}
```

---

## Section C — TraceQL

**Q17.** Write a TraceQL query to find all traces from the `checkout-service` where status is error:
```traceql
// your answer
```

---

**Q18.** Write a TraceQL query to find all traces with a total duration over 5 seconds:
```traceql
// your answer
```

---

**Q19.** Write a TraceQL query to find spans where an HTTP status code is 500 or higher:
```traceql
// your answer
```

---

**Q20.** What is the `>>` operator in TraceQL? Write a query using it to find traces where the `api-service` has a descendant database span taking longer than 1 second:
```traceql
// your answer
```

---

**Q21.** Write a TraceQL query to find traces that have MORE THAN 3 error spans:
```traceql
// your answer
```

---

**Q22.** What is the difference between these two TraceQL queries?

```traceql
# Query A
{resource.service.name="frontend"} && {status=error}

# Query B
{resource.service.name="frontend" && status=error}
```

---

## Section D — Cross-Signal Concepts

**Q23.** You see a spike in your error rate metric at 14:35. Describe the query workflow using all three languages (PromQL → LogQL → TraceQL) to investigate this incident.

---

**Q24.** What is an **exemplar** and how does it help connect a PromQL alert to a specific trace in Tempo?

---

## Answers

<details>
<summary>Click to reveal answers</summary>

**A1.**
```logql
{app="payment-service", env="production"}
```

**A2.**
```logql
{app="payment-service", env="production"} |= "error"
```

**A3.**
```logql
{app="payment-service", env="production"} | json | status_code >= 500
```

**A4.**
```logql
{app="payment-service"} | logfmt | duration_ms > 1000
```

**A5.** The field name used in parsing was likely `response_time` but if the JSON field is named differently (e.g., `duration_ms` or `responseTime`), the filter will silently not match. Also, if `response_time` is a string in the JSON, the `> 500` comparison will fail. You need to parse the log, verify field names match exactly, and ensure numeric values are properly typed. The real issue in the query as shown is that `response_time` may not exist as a parsed field — it would need to be in the JSON log.

**A6.**
```logql
rate({app="api"} |= "error" [5m])
```

**A7.**
```logql
quantile_over_time(0.95,
  {app="api"} | json | unwrap duration_ms [5m]
)
```

**A8.**
```logql
{app="api"} | json
| line_format "[{{.trace_id}}] ERROR: {{.msg}}"
```

**A9.**
```promql
rate(http_requests_total{job="api"}[5m])
```

**A10.** `rate()` returns the per-second average rate over the window — use for dashboards and alert expressions on ongoing rate. `increase()` returns the total increase (rate × duration) — use for "how many X happened in the last hour" type questions (e.g., total errors in 1h).

**A11.**
```promql
histogram_quantile(0.99,
  sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service)
)
```

**A12.**
```promql
sum(rate(http_requests_total{status_code=~"5.."}[5m])) by (service)
/
sum(rate(http_requests_total[5m])) by (service)
```

**A13.** B is incorrect. `rate()` should only be used on **counters** (metrics that only increase). `memory_usage_bytes` is a **gauge** (can go up and down). Using `rate()` on a gauge gives meaningless results — it may return negative values when memory decreases. Use `delta()` for gauges or just query the gauge directly.

**A14.**
```promql
topk(3,
  sum(rate(http_requests_total{status_code=~"5.."}[5m])) by (service)
  /
  sum(rate(http_requests_total[5m])) by (service)
)
```

**A15.** `$__rate_interval` automatically adjusts the window based on the dashboard's time range and the data source's scrape interval. A hardcoded `[5m]` may be too short (under-smoothed, spiky) for a 7-day view or unnecessarily wide for a 5-minute view. Using `$__rate_interval` ensures the rate window is always appropriate for the current zoom level.

**A16.**
```promql
(
  node_filesystem_size_bytes - node_filesystem_avail_bytes
) / node_filesystem_size_bytes > 0.9
```

**A17.**
```traceql
{resource.service.name="checkout-service" && status=error}
```

**A18.**
```traceql
{traceDuration > 5s}
```

**A19.**
```traceql
{.http.status_code >= 500}
```

**A20.** `>>` is the "descendant" structural operator — span A `>>` span B means B appears anywhere in the subtree below A (not just direct child). Query:
```traceql
{resource.service.name="api-service"} >> {.db.system != "" && duration > 1s}
```

**A21.**
```traceql
{status=error} | count() > 3
```

**A22.**
- Query A: `&&` between two **spansets** — finds traces that contain AT LEAST ONE span matching the first condition AND AT LEAST ONE span matching the second condition (they can be different spans).
- Query B: `&&` within a single **spanset filter** — finds traces that contain a span which is SIMULTANEOUSLY from frontend AND has error status (same span must match both conditions).

**A23.** Workflow:
1. **PromQL** (Mimir): Confirm spike — `rate(http_requests_total{status=~"5.."}[5m])` — identify which service has the spike.
2. **LogQL** (Loki): Filter error logs — `{app="payment-service"} | json | level="error"` — read the actual error messages. Note the `traceID` field in a log line.
3. **TraceQL** (Tempo): Look up the trace — `{resource.service.name="payment-service" && status=error}` or click trace ID from log → see span waterfall → identify which specific operation failed and where time was spent.

**A24.** An exemplar is a sample attached to a histogram metric data point that carries an embedded trace ID. When a histogram bucket records a slow request (e.g., a 2-second request added to the `>1s` bucket), the exemplar carries the `trace_id` of that specific request. In Grafana, you can click the exemplar dot on a time series graph → it opens the exact Tempo trace that caused that data point.

</details>

---

## Score

```
20-24 correct → Ready for Test 04 (Production)
14-19 correct → Review 07_LOGQL.md, 08_PROMQL.md, 09_TRACEQL.md + run queries in Explore
< 14 correct  → Complete P02 and P03 practicals; re-read query language files
```
