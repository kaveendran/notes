# 10 — Alerting & Grafana OnCall

## Alerting Architecture in LGTM

```
┌────────────────────────────────────────────────────────────┐
│                    GRAFANA ALERTING ENGINE                 │
│                                                            │
│  Alert Rules → evaluate PromQL/LogQL/TraceQL every N secs  │
│       │                                                    │
│       ▼                                                    │
│  Alert States: Normal → Pending → Firing → Resolved        │
│       │                                                    │
│       ▼                                                    │
│  Notification Policies (label-based routing)               │
│       │                                                    │
│       ├──▶ Contact Points (Slack / PagerDuty / email)      │
│       └──▶ Grafana OnCall (on-call schedules + escalation) │
└────────────────────────────────────────────────────────────┘
```

---

## Alert Rule Anatomy

```yaml
# Alert Rule fields:
Rule name:      High Error Rate
Folder:         Production
Group:          api-alerts
Evaluation:     every 1m, for 5m

# Query A (PromQL)
sum(rate(http_requests_total{status=~"5.."}[5m])) by (service)
/
sum(rate(http_requests_total[5m])) by (service)

# Condition
WHEN last() OF query(A, 5m, now) IS ABOVE 0.05

# Labels (for routing)
severity: critical
team: backend
env: production

# Annotations (for human context)
summary: "High error rate on {{ $labels.service }}"
description: "Error rate is {{ $value | humanizePercentage }} — check recent deployments"
runbook_url: "https://wiki.company.com/runbooks/high-error-rate"
```

---

## Alert States

```
         threshold crossed
Normal ─────────────────▶ Pending ──── for duration ──▶ Firing
  ▲                                                        │
  └──────────────── condition resolved ───────────────────┘

Special states:
  No Data  — query returns no data points (service might be down)
  Error    — query itself failed to execute
```

**The `for` duration prevents flapping** — alerts won't fire on a 1-second spike if `for: 5m`.

---

## Alertmanager vs Grafana Alerting

| Feature | Alertmanager (standalone) | Grafana Alerting (built-in) |
|---------|--------------------------|---------------------------|
| Rules | In YAML files | In Grafana UI + provisioning |
| Data sources | Prometheus only | Loki, Mimir, Prometheus, + others |
| Routing | alertmanager.yml | Notification Policies UI |
| Silences | Yes | Yes |
| Inhibition | Yes | Limited |
| Multi-tenancy | No | Yes (Grafana orgs) |

For LGTM stack, use **Grafana Alerting** unless you have an existing Alertmanager setup.

---

## Notification Policies

Policies route alerts to contact points based on label matchers:

```yaml
# Provisioning: alerting/notification-policies.yaml
apiVersion: 1
policies:
  - receiver: default-slack
    group_by: [alertname, service]
    group_wait: 30s          # wait before sending first notification
    group_interval: 5m       # min time between re-notifications for same group
    repeat_interval: 4h      # re-notify if still firing after this duration
    routes:
      - receiver: pagerduty-critical
        matchers:
          - severity = critical
          - env = production
        continue: false       # stop routing after first match
      - receiver: slack-warnings
        matchers:
          - severity = warning
      - receiver: slack-dev
        matchers:
          - env = development
```

---

## Contact Points

### Slack
```yaml
receivers:
  - name: slack-critical
    slack_configs:
      - api_url: "https://hooks.slack.com/services/T.../B.../..."
        channel: "#alerts-critical"
        title: |-
          [{{ .Status | toUpper }}{{ if eq .Status "firing" }}:{{ .Alerts.Firing | len }}{{ end }}]
          {{ .CommonLabels.alertname }}
        text: |-
          {{ range .Alerts }}
          *Service:* {{ .Labels.service }}
          *Summary:* {{ .Annotations.summary }}
          *Value:* {{ .Annotations.description }}
          {{ end }}
        send_resolved: true
```

### PagerDuty
```yaml
  - name: pagerduty-oncall
    pagerduty_configs:
      - routing_key: "your-integration-key"
        description: "{{ .CommonAnnotations.summary }}"
        severity: "{{ .CommonLabels.severity }}"
        client: "Grafana"
        client_url: "{{ .GeneratorURL }}"
        details:
          firing: "{{ .Alerts.Firing | len }}"
          resolved: "{{ .Alerts.Resolved | len }}"
```

### Webhook (generic)
```yaml
  - name: webhook-custom
    webhook_configs:
      - url: "http://my-alert-handler:8080/webhook"
        send_resolved: true
        http_config:
          bearer_token: "secret-token"
```

---

## Silences

Silence alerts during maintenance windows:

```bash
# Via Grafana UI: Alerting → Silences → New Silence
# Or via API:
curl -X POST http://grafana:3000/api/alertmanager/grafana/api/v2/silences \
  -H "Content-Type: application/json" \
  -d '{
    "matchers": [{"name": "service", "value": "payment-service", "isRegex": false}],
    "startsAt": "2024-01-15T10:00:00Z",
    "endsAt": "2024-01-15T12:00:00Z",
    "comment": "Planned maintenance window",
    "createdBy": "ops-team"
  }'
```

---

## Grafana OnCall

Grafana OnCall extends Grafana Alerting with on-call scheduling, escalations, and mobile notifications.

### Key Concepts

| Concept | Definition |
|---------|-----------|
| **Integration** | Connects an alert source (Grafana Alerting, PagerDuty, etc.) to OnCall |
| **Route** | Maps alert labels to escalation chains |
| **Escalation Chain** | Sequence of notification steps if the alert is not acknowledged |
| **Schedule** | Who is on-call when (calendar-based rotation) |
| **Override** | Temporary schedule change (vacation coverage) |
| **Shift** | A block of on-call time |

### Escalation Chain Example
```
Step 1: Notify on-call person via mobile push (wait 5min)
Step 2: If not acknowledged → notify same person via phone call (wait 10min)
Step 3: If not acknowledged → notify backup person via Slack (wait 5min)
Step 4: If not acknowledged → notify team channel + create PagerDuty incident
```

### Integration Config
```yaml
# OnCall integrations are configured in Grafana UI:
# Alerts → OnCall → Integrations → Add Integration
# Choose: Grafana Alerting
# Copy the webhook URL
# Add as contact point in Grafana Alerting
```

---

## SLOs and Error Budgets

Define Service Level Objectives directly in Grafana:

```yaml
# SLO: 99.9% of requests must succeed (3 nines = 43.8 min/month downtime budget)

# Error budget remaining:
1 - (
  sum(increase(http_requests_total{status=~"5.."}[30d]))
  /
  sum(increase(http_requests_total[30d]))
) > (1 - 0.999)

# Burn rate alert (fast burn = spending budget too quickly)
# Alert when burning through error budget 14x faster than normal
(
  sum(rate(http_requests_total{status=~"5.."}[1h]))
  / sum(rate(http_requests_total[1h]))
) / (1 - 0.999) > 14
```

---

## Alerting Best Practices

| Practice | Why |
|----------|-----|
| Alert on symptoms, not causes | "Error rate high" not "CPU high" — user impact matters |
| Set `for: 5m` minimum | Avoid flapping alerts from transient spikes |
| Use `$__rate_interval` in queries | Adapts to dashboard time range |
| Keep alert names descriptive | "HighCheckoutErrorRate" not "Alert1" |
| Always include runbook URL | Reduces MTTR when paged at 3am |
| Test alert queries first | Run in Explore before creating the rule |
| Use inhibition rules | Suppress symptom alerts when root-cause alert fires |
| Avoid alert fatigue | Each team should own their alerts; silence false positives |

---

## Next Steps

→ `11_DEPLOYMENT.md` — Deploy the full LGTM stack
→ `12_PRODUCTION.md` — Production hardening
