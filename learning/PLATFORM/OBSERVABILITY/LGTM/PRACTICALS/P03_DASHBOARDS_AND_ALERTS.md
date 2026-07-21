# P03 — Build Dashboards & Configure Alerting

## Objective
Create a production-quality service dashboard and configure alerting rules with Slack/webhook notifications.

## Prerequisites
- P01 stack running
- P02 demo-api running and generating traffic
- Basic understanding of PromQL and LogQL

## Estimated Time: 60–90 minutes

---

## Part 1: Service Dashboard

### Dashboard Structure (RED Method)

We'll build a service overview dashboard with:
- Request rate (R)
- Error rate (E)
- Latency distribution (D)
- Log panel with real-time errors
- Trace search panel

---

### Step 1: Create the Dashboard

1. Grafana → Dashboards → New → New Dashboard
2. Settings (gear icon):
   - Title: `Demo API — Service Overview`
   - Tags: `demo-api`, `production`
   - Time range: Last 15 minutes
   - Refresh: 30s

### Step 2: Add Template Variables

Go to Settings → Variables:

```
Variable 1:
  Name: service
  Type: Query
  Data source: Mimir
  Query: label_values(http_server_request_count_total, service_name)
  Multi-value: false

Variable 2:
  Name: interval
  Type: Interval
  Values: 30s,1m,5m,10m,30m,1h
  Auto: enabled
```

---

### Step 3: Row 1 — Request Rate

**Panel: Requests/sec**
```promql
# Query A
sum(rate(http_server_request_count_total{service_name="$service"}[$interval])) by (http_method)

# Visualization: Time Series
# Legend: {{http_method}}
# Unit: requests/sec
```

**Panel: Request Rate by Status**
```promql
sum(rate(http_server_request_count_total{service_name="$service"}[$interval])) by (http_status_code)
```

---

### Step 4: Row 2 — Error Rate

**Panel: Error Rate %**
```promql
100 *
sum(rate(http_server_request_count_total{service_name="$service", http_status_code=~"5.."}[$interval]))
/
sum(rate(http_server_request_count_total{service_name="$service"}[$interval]))
```
- Visualization: Time Series
- Unit: Percent (0-100)
- Thresholds: 0=green, 1=yellow, 5=red

**Panel: Error Count (Stat)**
```promql
sum(increase(http_server_request_count_total{service_name="$service", http_status_code=~"5.."}[1h]))
```
- Visualization: Stat
- Unit: requests
- Color mode: Background

---

### Step 5: Row 3 — Latency

**Panel: Latency Heatmap**
```promql
sum(rate(http_server_duration_milliseconds_bucket{service_name="$service"}[$interval])) by (le)
```
- Visualization: Heatmap
- Unit: milliseconds

**Panel: P50/P95/P99 Latency**
```promql
# Query A (P50)
histogram_quantile(0.50, sum(rate(http_server_duration_milliseconds_bucket{service_name="$service"}[$interval])) by (le))

# Query B (P95)
histogram_quantile(0.95, sum(rate(http_server_duration_milliseconds_bucket{service_name="$service"}[$interval])) by (le))

# Query C (P99)
histogram_quantile(0.99, sum(rate(http_server_duration_milliseconds_bucket{service_name="$service"}[$interval])) by (le))
```
- Visualization: Time Series
- Unit: milliseconds
- Legend: P{{quantile}}

---

### Step 6: Row 4 — Business Metrics

**Panel: Orders Processed**
```promql
sum(rate(orders_processed_total[$interval])) by (status)
```

**Panel: Checkout P99 (payment)**
```promql
histogram_quantile(0.99, sum(rate(payment_processing_duration_seconds_bucket[$interval])) by (le))
```
- Unit: seconds

---

### Step 7: Row 5 — Logs Panel

- Visualization: **Logs**
- Data source: Loki
- Query:
```logql
{service_name="demo-api"} | json | level="error"
```
- Show time: enabled
- Show labels: disabled (too noisy)
- Wrap lines: enabled

---

### Step 8: Row 6 — Trace Search Panel

- Visualization: **Table** or **Traces**
- Data source: Tempo
- Query type: Search
- Service name: demo-api
- Min duration: 500ms

---

### Step 9: Save Dashboard as JSON (GitOps)

1. Settings (gear) → JSON Model → Copy
2. Save as `config/grafana/dashboards/demo-api-overview.json`
3. Restart Grafana (or it picks up automatically via provisioning)

---

## Part 2: Alerting

### Step 1: Create Alert Rules

Go to Grafana → Alerting → Alert Rules → New Alert Rule.

**Rule 1: High Error Rate**
```yaml
Name: DemoAPI-HighErrorRate
Folder: Production
Group: demo-api-alerts
Evaluate every: 1m
For: 3m

# Query A (PromQL)
100 *
sum(rate(http_server_request_count_total{service_name="demo-api",http_status_code=~"5.."}[5m]))
/
sum(rate(http_server_request_count_total{service_name="demo-api"}[5m]))

# Condition: WHEN last() IS ABOVE 5

Labels:
  severity: critical
  service: demo-api
  team: backend

Annotations:
  summary: Error rate above 5% for demo-api
  description: "Current error rate: {{ $values.A }}%"
  runbook_url: https://wiki.internal/runbooks/high-error-rate
```

**Rule 2: High P99 Latency**
```yaml
Name: DemoAPI-SlowP99
Folder: Production
Group: demo-api-alerts
Evaluate every: 1m
For: 5m

# Query A (PromQL)
histogram_quantile(0.99,
  sum(rate(http_server_duration_milliseconds_bucket{service_name="demo-api"}[5m])) by (le)
)

# Condition: WHEN last() IS ABOVE 500  (500ms)

Labels:
  severity: warning
  service: demo-api

Annotations:
  summary: P99 latency above 500ms for demo-api
  description: "P99 latency is {{ $values.A | humanizeDuration }}"
```

**Rule 3: Service Down**
```yaml
Name: DemoAPI-Down
Folder: Production
Group: demo-api-alerts
Evaluate every: 30s
For: 1m

# Query A
absent(http_server_request_count_total{service_name="demo-api"})

# Condition: WHEN last() IS ABOVE 0 (absent returns 1 when missing)

Labels:
  severity: critical

Annotations:
  summary: demo-api is returning no metrics (possibly down)
```

---

### Step 2: Configure Contact Point

**Alerting → Contact Points → Add contact point**

For local testing, use a webhook receiver (webhook.site gives a free URL):

```yaml
Name: test-webhook
Type: Webhook
URL: https://webhook.site/your-unique-id
HTTP Method: POST
Send resolved: enabled
```

For Slack:
```yaml
Name: slack-alerts
Type: Slack
Webhook URL: https://hooks.slack.com/services/...
Channel: #lgtm-alerts
Title: |
  {{ if eq .Status "firing" }}🔴{{ else }}✅{{ end }}
  [{{ .Status | toUpper }}] {{ .CommonLabels.alertname }}
Body: |
  *Service:* {{ .CommonLabels.service }}
  *Severity:* {{ .CommonLabels.severity }}
  {{ range .Alerts }}
  {{ .Annotations.description }}
  {{ end }}
```

---

### Step 3: Configure Notification Policy

**Alerting → Notification Policies**

```yaml
Default policy:
  Receiver: test-webhook
  Group by: [alertname, service]
  Group wait: 30s
  Repeat interval: 1h

Nested routes:
  - Receiver: slack-alerts
    Matchers:
      severity = critical
    Group wait: 10s
```

---

### Step 4: Trigger the Alerts

Increase the demo app's error rate by sending bad requests:

```bash
# Generate errors
for i in $(seq 1 100); do
  curl -s -X POST "http://localhost:8080/checkout?user_id=test&cart_total=-1" > /dev/null
  sleep 0.1
done
```

Watch in **Alerting → Alert Rules** — rule moves from Normal → Pending → Firing.
Check contact point for notification delivery.

---

### Step 5: Add Annotations for Deployments

Add an annotation to mark a "deployment" event on your dashboards:

```bash
curl -X POST http://localhost:3000/api/annotations \
  -H "Content-Type: application/json" \
  -d '{
    "time": '"$(date +%s%3N)"',
    "tags": ["deployment", "demo-api"],
    "text": "demo-api v1.1.0 deployed"
  }'
```

In your dashboard, add an annotation query:
- Settings → Annotations → Add
- Data source: Grafana (built-in)
- Query: tags: `deployment`

---

## Verification Checklist

- [ ] Dashboard shows request rate, error rate, and latency
- [ ] Template variable `$service` filters all panels
- [ ] Log panel shows real-time errors
- [ ] Alert rule reaches Firing state when errors injected
- [ ] Contact point receives notification
- [ ] Silencing an alert prevents notifications during the silence window
- [ ] Deployment annotation appears on time series panels

## Next Lab

→ `P04_KUBERNETES_OBSERVABILITY.md` — Deploy LGTM on Kubernetes
