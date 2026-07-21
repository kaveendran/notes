# 03 — Grafana: Visualization & Alerting

## What is Grafana?

Grafana is an **open-source analytics and visualization platform**. It does not store data — it queries data sources and renders the results. In the LGTM stack, Grafana is the single UI that unifies logs (Loki), traces (Tempo), and metrics (Mimir/Prometheus).

> Think of it as: the cockpit dashboard — it reads from all instruments (data sources) and displays them together.

---

## Core Concepts

| Concept | Definition |
|---------|-----------|
| **Data Source** | A connection to a backend (Loki, Mimir, Prometheus, PostgreSQL, etc.) |
| **Dashboard** | A collection of panels, organized in rows |
| **Panel** | A single visualization (graph, table, gauge, logs panel, etc.) |
| **Variable** | Dynamic template placeholder — makes dashboards reusable across environments |
| **Annotation** | Markers on time-series graphs (e.g., deployment events) |
| **Alert Rule** | Query-based condition that fires when a threshold is crossed |
| **Contact Point** | Where alerts are sent (Slack, PagerDuty, email, webhook) |
| **Notification Policy** | Routes alerts to the right contact point based on labels |
| **Folder** | Organizational unit for dashboards |

---

## Architecture

```
┌────────────────────────────────────────────┐
│                  GRAFANA                   │
│                                            │
│  ┌──────────┐  ┌──────────┐  ┌─────────┐  │
│  │Dashboard │  │ Explore  │  │Alerting │  │
│  │   UI     │  │  (ad-hoc)│  │ Engine  │  │
│  └────┬─────┘  └────┬─────┘  └────┬────┘  │
│       │             │             │        │
│  ┌────▼─────────────▼─────────────▼────┐  │
│  │          Data Source Plugins         │  │
│  └─────┬──────────┬──────────┬─────────┘  │
└────────┼──────────┼──────────┼────────────┘
         │          │          │
      ┌──▼──┐    ┌──▼──┐    ┌──▼──┐
      │LOKI │    │TEMPO│    │MIMIR│
      └─────┘    └─────┘    └─────┘
```

---

## Data Source Configuration

### Adding Loki
```yaml
# provisioning/datasources/loki.yaml
apiVersion: 1
datasources:
  - name: Loki
    type: loki
    url: http://loki:3100
    access: proxy
    isDefault: false
    jsonData:
      derivedFields:
        - name: TraceID
          matcherRegex: '"traceID":"(\w+)"'
          url: '$${__value.raw}'
          datasourceUid: tempo   # links log lines to Tempo traces
```

### Adding Tempo
```yaml
  - name: Tempo
    type: tempo
    url: http://tempo:3200
    access: proxy
    jsonData:
      tracesToLogsV2:
        datasourceUid: loki
        filterByTraceID: true
      serviceMap:
        datasourceUid: prometheus
```

### Adding Mimir / Prometheus
```yaml
  - name: Mimir
    type: prometheus
    url: http://mimir:9009/prometheus
    access: proxy
    isDefault: true
```

---

## Dashboards

### Dashboard JSON Structure
```json
{
  "title": "API Service Overview",
  "uid": "api-overview",
  "time": { "from": "now-1h", "to": "now" },
  "refresh": "30s",
  "templating": {
    "list": [
      {
        "name": "env",
        "type": "query",
        "datasource": "Mimir",
        "query": "label_values(up, env)"
      }
    ]
  },
  "panels": [ ... ]
}
```

### Panel Types

| Panel Type | Best For |
|------------|----------|
| **Time Series** | Metrics over time (latency, error rate, throughput) |
| **Logs** | Log stream output from Loki |
| **Traces** | Trace list from Tempo |
| **Stat** | Single value (current error rate, uptime) |
| **Gauge** | Value within a known range (CPU %, disk usage) |
| **Bar Gauge** | Comparison across services/instances |
| **Table** | Structured data (top endpoints by latency) |
| **Heatmap** | Distribution over time (request latency histogram) |
| **Node Graph** | Service dependency map |
| **Geomap** | Geographic distribution of traffic |

### Example: Latency Panel
```json
{
  "type": "timeseries",
  "title": "P99 Latency",
  "targets": [{
    "datasource": "Mimir",
    "expr": "histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket{env=\"$env\"}[5m])) by (le, service))"
  }],
  "fieldConfig": {
    "defaults": {
      "unit": "s",
      "thresholds": {
        "steps": [
          {"color": "green", "value": null},
          {"color": "yellow", "value": 0.5},
          {"color": "red", "value": 1.0}
        ]
      }
    }
  }
}
```

---

## Template Variables

Variables make dashboards reusable:

```
# Query variable — pulls values from a data source
Name: service
Query: label_values(http_requests_total, service)
Refresh: On Dashboard Load

# Use in panels:
{service="$service", env="$env"}
```

Common variable types:
- **Query** — values from a data source label/metric
- **Constant** — fixed value (e.g., cluster name)
- **Custom** — manually defined list
- **Interval** — time range selection ($__rate_interval)
- **Datasource** — switch between multiple Mimir tenants

---

## Grafana Alerting

### Alert Rule Anatomy
```yaml
# In Grafana UI: Alerting > Alert Rules > New Rule
Rule name: High Error Rate
Group: api-alerts
Folder: Production

# Query A
datasource: Mimir
expr: sum(rate(http_requests_total{status=~"5.."}[5m])) by (service)
     /
     sum(rate(http_requests_total[5m])) by (service)

# Condition
WHEN last() OF A IS ABOVE 0.05   # 5% error rate

# Evaluation
Every: 1m
For: 5m    # must be true for 5 minutes before firing
```

### Alert States
```
Normal → Pending (threshold crossed) → Firing (after "For" duration)
Firing → Normal (condition resolved)
Firing → No Data (query returns nothing)
```

### Contact Points
```yaml
# provisioning/alerting/contact-points.yaml
apiVersion: 1
contactPoints:
  - name: slack-ops
    receivers:
      - uid: slack-ops-uid
        type: slack
        settings:
          url: "https://hooks.slack.com/services/..."
          channel: "#alerts"
          title: "{{ .CommonLabels.alertname }}"
          text: "{{ .CommonAnnotations.summary }}"
```

### Notification Policy
```yaml
# Routes alerts based on label matchers
policies:
  - receiver: slack-ops
    group_by: [alertname, service]
    group_wait: 30s
    group_interval: 5m
    repeat_interval: 4h
    matchers:
      - severity = critical
    routes:
      - receiver: pagerduty-oncall
        matchers:
          - severity = critical
          - env = production
```

---

## Explore Mode

Explore is the ad-hoc query interface — use it for investigation without building a dashboard.

**Workflow:**
1. Select data source (Loki / Tempo / Mimir)
2. Write a query
3. For Loki: see log stream
4. For Tempo: see trace list → click → span waterfall
5. Use "Split" view: metrics on left, logs on right simultaneously
6. Click trace ID in logs → jumps to Tempo automatically (if derived fields configured)

---

## Grafana Provisioning (GitOps)

Manage dashboards and data sources as code:

```
grafana/
├── provisioning/
│   ├── datasources/
│   │   ├── loki.yaml
│   │   ├── tempo.yaml
│   │   └── mimir.yaml
│   ├── dashboards/
│   │   └── dashboards.yaml    # tells Grafana where to find dashboard JSON
│   └── alerting/
│       ├── contact-points.yaml
│       └── notification-policies.yaml
└── dashboards/
    ├── api-overview.json
    └── infrastructure.json
```

```yaml
# provisioning/dashboards/dashboards.yaml
apiVersion: 1
providers:
  - name: default
    type: file
    options:
      path: /var/lib/grafana/dashboards
      foldersFromFilesStructure: true
```

---

## Useful Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `d` + `d` | Go to dashboards |
| `d` + `e` | Open Explore |
| `Ctrl+Z` / `⌘Z` | Undo in panel editor |
| `e` | Edit panel (when hovering) |
| `v` | View panel full screen |
| `p` + `s` | Share panel |
| `Shift+?` | Show all shortcuts |

---

## Next Steps

→ `04_TEMPO.md` — Distributed tracing with Tempo
→ `10_ALERTING.md` — Advanced alerting patterns and Grafana OnCall
