# Test 04 — Production & Architecture

## Instructions
These questions are scenario-based. Write detailed answers — production questions rarely have a single right answer, but some answers are clearly better than others.

---

## Section A — Deployment & Scaling

**Q1.** Your Loki deployment uses the default filesystem backend. You need to migrate to production. Name the key changes required and why:

---

**Q2.** Explain the trade-off between these two Loki deployment modes:

| Mode | Replicas |
|------|---------|
| Monolithic | 1 pod |
| Simple Scalable | read=3, write=3, backend=1 |

When would you choose each?

---

**Q3.** You have 3 Mimir ingesters. The `replication_factor` is 3. One ingester crashes. What happens to:
- **Writes** — can they continue?
- **Reads** — can they continue?
- **Data durability** — is any data lost?

---

**Q4.** You deploy LGTM on Kubernetes. The Alloy pod needs to collect logs from all other pods in the cluster. What RBAC permissions does Alloy need and why?

---

**Q5.** A Grafana instance becomes a single point of failure. Describe how to make it highly available.

---

## Section B — Cost & Performance

**Q6.** Your team's monthly observability bill is $8,000/month on a self-hosted setup (object storage + compute). The CTO asks you to cut costs by 40%. Name 4 concrete levers you can pull, explaining the trade-off for each:

```
Lever 1: _______________  Trade-off: _______________
Lever 2: _______________  Trade-off: _______________
Lever 3: _______________  Trade-off: _______________
Lever 4: _______________  Trade-off: _______________
```

---

**Q7.** A Mimir dashboard is timing out with "query too long" errors for a 30-day view. What are the two main fixes?

---

**Q8.** Your Loki query `{app=~".*"} |= "error"` returns in 45 seconds. How do you improve its performance?

---

**Q9.** A developer adds this metric to their app:
```python
REQUEST_COUNTER = Counter(
    'http_requests_total',
    ['method', 'endpoint', 'status_code', 'user_id', 'request_id']
)
```
What is the problem, and what should they do instead?

---

## Section C — Security & Multi-Tenancy

**Q10.** You have two teams: `team-payments` and `team-infrastructure`. They must not see each other's logs or metrics. Describe how to configure this in Loki and Mimir.

---

**Q11.** A contractor needs read-only access to Grafana dashboards for `team-payments` only. How do you configure this? (Grafana feature name + steps)

---

**Q12.** Where should database passwords, S3 access keys, and OIDC secrets be stored in a Kubernetes-based LGTM deployment? What should NOT be done?

---

## Section D — Alerting & Incident Response

**Q13.** Describe what **alert fatigue** is and give three practices that prevent it.

---

**Q14.** Design an alerting strategy for an e-commerce checkout service. Include:
- What metrics/signals to alert on
- Severity levels
- Who gets notified for each severity
- How to avoid paging during planned maintenance

---

**Q15.** A P0 incident occurs at 2am. The on-call engineer receives an alert. Describe the full investigation workflow using LGTM tools, from receiving the alert to identifying the root cause.

---

## Section E — Stack Comparison (Alternatives)

**Q16.** Your company is evaluating Datadog vs self-hosted LGTM. Fill in this comparison for your team (50 engineers, 200 services, 100 GB/day log volume):

| Criterion | Datadog | LGTM (self-hosted) |
|-----------|---------|-------------------|
| Monthly cost (estimate) | | |
| Setup time | | |
| Operational burden | | |
| Query language | | |
| Vendor lock-in | | |

---

**Q17.** A startup with 3 engineers and no dedicated DevOps asks which observability stack to use. What do you recommend and why?

---

**Q18.** Which stack would you choose for a company that primarily needs full-text search across compliance logs for legal investigations? Justify your answer.

---

**Q19.** Compare Honeycomb vs Loki for high-cardinality log analysis (e.g., filtering by user_id across billions of events). Which is better and why?

---

## Section F — Architecture Design

**Q20.** Design a complete observability architecture for a Python microservices application (5 services) running on Kubernetes. Include:
- Instrumentation approach
- Collection layer
- Storage
- Visualization
- Alerting
Draw the data flow diagram (ASCII is fine)

---

## Answers

<details>
<summary>Click to reveal answers</summary>

**A1.** Key changes:
1. **Object storage backend** (S3/GCS instead of filesystem) — filesystem doesn't scale, no HA, dies when pod restarts
2. **Replication factor ≥ 3** — single ingester = single point of failure
3. **Distributed KV store** (consul/etcd/memberlist instead of inmemory) — inmemory ring doesn't work across multiple pods
4. **Retention policies** — default may be too short or too long for cost
5. **Multi-tenancy enabled** — needed for team isolation in production
6. **TLS** — encrypt data in transit

**A2.** Monolithic: all components in one process — simple, great for development and small teams (<10 services, <10 GB/day). No HA, no scaling. Simple Scalable: read and write paths separated — scale reads independently from writes, can survive ingester restarts without data loss. Required for production use cases. Choose monolithic for dev/learning; Simple Scalable or microservices for production.

**A3.** With replication_factor=3 and 1 ingester down (2 remaining):
- **Writes**: Quorum = 2 (floor(3/2)+1 = 2). With 2 ingesters available, writes succeed (write quorum met).
- **Reads**: Quorum = 2. With 2 ingesters, reads succeed for data that has been flushed to object storage or exists on remaining ingesters.
- **Data durability**: Data written in the last ~2-10 minutes (still in WAL, not yet flushed) on the crashed ingester may be lost. Data flushed to object storage is safe.

**A4.** Alloy needs RBAC to: `list/watch Pods` (for log discovery and label enrichment), `list/watch Nodes` (for node-level metadata), optionally `list/watch Services/Endpoints` (for service discovery). Without these, Alloy cannot discover what pods exist or which namespace/labels to attach to log streams. Use a ServiceAccount + ClusterRole with these verbs on these resources.

**A5.** Multi-replica Grafana HA: (1) Use PostgreSQL or MySQL as Grafana's database (instead of SQLite) — multiple Grafana pods can share state. (2) Run 3+ Grafana pods. (3) Put a load balancer in front. (4) Configure session storage (Redis) so dashboard sessions persist across pods. (5) Use Grafana's provisioning (GitOps) for dashboards/datasources so any pod serves the same config.

**A6.**
- Lever 1: Reduce log verbosity (drop DEBUG/INFO in prod) — Trade-off: harder to debug subtle issues
- Lever 2: Increase trace sampling ratio (1% vs 10%) — Trade-off: miss rare error traces
- Lever 3: Reduce Mimir metric scrape interval (60s vs 15s) — Trade-off: lower resolution, longer alert detection time
- Lever 4: Shorten retention periods (14 days vs 90 days for logs) — Trade-off: can't investigate incidents older than retention window

**A7.** Fix 1: **Recording rules** — pre-compute the expensive query as a lower-resolution metric; dashboard queries the pre-computed metric. Fix 2: **Query sharding** — ensure Mimir's query frontend is splitting the 30-day query into time shards and executing them in parallel. Also: ensure the `max_fetched_series_per_query` limit is not being hit.

**A8.** Performance improvements:
1. Narrow the stream selector: `{app="api", env="production"}` instead of `{app=~".*"}` — avoids scanning all streams
2. Use a line filter as the first pipeline stage: `|= "error"` before `| json`
3. Parse only what you need: `| json level` not `| json` (all fields)
4. Enable Loki's query result cache in the query frontend config

**A9.** Problem: `user_id` and `request_id` are high-cardinality labels — millions of unique values → billions of unique time-series → ingester memory explosion, slow queries, Prometheus/Mimir crash. Fix: remove `user_id` and `request_id` from labels. If you need per-user analytics, use log-based metrics in Loki or aggregate user events in application code. Labels should only be low-cardinality dimensions (method, endpoint, status_code are fine).

**A10.** Multi-tenancy:
- Loki: set `auth_enabled: true`. Each team's agents send with header `X-Scope-OrgID: team-payments`. Loki enforces isolation — team-payments can only read their own streams.
- Mimir: set `multitenancy_enabled: true`. Same header approach. Add per-tenant limits in `overrides`.
- Grafana: create separate Grafana **Organizations** or use **Teams** with folder permissions, pointing to tenant-specific datasources.

**A11.** Grafana **Teams** + **Folder Permissions**:
1. Create Team: `payments-readonly`
2. Add contractor user to team
3. Assign dashboards to folder `Payments`
4. Set folder permission: Team `payments-readonly` → Viewer
5. Ensure default org permissions don't grant broader access

**A12.** Should be stored in: Kubernetes Secrets (for small deployments) or HashiCorp Vault / AWS Secrets Manager (for production). Reference them as environment variables in pod specs or via volume mounts. Should NOT be: hardcoded in config files, committed to git, in docker-compose.yml environment variables without secrets management, or in Grafana provisioning YAML files.

**A13.** Alert fatigue: engineers start ignoring alerts because too many are noisy, wrong, or low-severity. Results in missed critical alerts. Prevention:
1. Only alert on symptoms that directly impact users (not every CPU spike)
2. Set `for: 5m` minimum to avoid transient alerts
3. Tune thresholds based on historical data (don't guess 5% — measure your baseline)
4. Implement silence rules for planned maintenance
5. Regularly review alert history — suppress or delete alerts that never helped

**A14.** Checkout service alerting:
- **P0/Critical** (page on-call): Error rate >5% for 5 min, Service down (no metrics for 2 min), Payment success rate <95% — → PagerDuty/phone call
- **P1/Warning** (Slack notification): P99 latency >1s for 10 min, Error rate >1% for 10 min → Slack #alerts-warning
- **P2/Info** (log to ticket): Cart abandonment rate spike, Unusual traffic pattern → JIRA/Linear ticket auto-created
- Maintenance: Use Grafana Silences with a maintenance window. Or, in Alloy, add a label `maintenance="true"` during the window and use inhibition rules in Alertmanager.

**A15.** Incident workflow:
1. **Alert received**: Grafana alert fires `CheckoutHighErrorRate` — 15% error rate
2. **Grafana dashboard**: Check service overview dashboard — error rate started at 02:12. Which service? Error rate is on `payment-service`.
3. **Mimir (PromQL)**: Narrow to specific endpoint: `rate(http_requests_total{service="payment-service",status=~"5.."}[5m]) by (endpoint)` — `/process-payment` is the culprit.
4. **Loki (LogQL)**: `{app="payment-service"} | json | level="error" | endpoint="/process-payment"` — logs show "Stripe API timeout" errors starting at 02:11.
5. **Tempo (TraceQL)**: `{resource.service.name="payment-service" && status=error}` — find a failing trace → see span waterfall: the `stripe-api-call` span is timing out at 30s.
6. **Root cause**: Stripe API is having an outage. Check Stripe status page. Mitigation: route to backup payment provider.

**A16.**
| Criterion | Datadog | LGTM (self-hosted) |
|-----------|---------|-------------------|
| Monthly cost | ~$15,000-25,000+ | ~$500-2,000 (compute + S3) |
| Setup time | Hours | Days/weeks |
| Operational burden | Minimal | High (infra team needed) |
| Query language | DQL (proprietary) | PromQL/LogQL/TraceQL (standards) |
| Vendor lock-in | Very high | Low (OTel standard) |

**A17.** Recommendation: **New Relic** (free tier) or **Grafana Cloud** (free tier). Reasoning: 3 engineers can't afford the operational overhead of self-hosted LGTM (Kubernetes expertise, tuning, on-call). The free tiers cover most startup use cases (<100GB logs/month, <5M spans/month). As the team grows and hits limits, they can migrate — OTel instrumentation means vendor switching is easy.

**A18.** **ELK Stack (Elasticsearch + Kibana)** or **Splunk**. Reason: Compliance log analysis requires full-text search across log content with complex query expressions. Elasticsearch's inverted index allows searching arbitrary strings within log lines — e.g., `"SELECT * FROM users WHERE id=12345"` or a specific contract number. Loki's label-only index doesn't support this. Splunk adds compliance features (FedRAMP, HIPAA-certified deployment, audit trails). For lower cost with full-text search, Elasticsearch/Kibana (open-source) is the right choice.

**A19.** Honeycomb is better for this use case. Honeycomb stores raw events with all attributes (including user_id) and queries at read time — no pre-aggregation, no cardinality limit. Filtering by user_id="user_98765" across billions of events is a first-class query. Loki doesn't index content — filtering by user_id requires scanning all log chunks for the time range matching, which is slow at scale. Honeycomb's BubbleUp feature can also automatically find which user_id segment is driving anomalies. Trade-off: Honeycomb is more expensive than Loki for high-volume use cases.

**A20.** Sample architecture:
```
┌──────────────────────────────────────────────────────────┐
│                   K8S CLUSTER                            │
│                                                          │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐          │
│  │ svc1 │ │ svc2 │ │ svc3 │ │ svc4 │ │ svc5 │          │
│  │OTel  │ │OTel  │ │OTel  │ │OTel  │ │OTel  │          │
│  │ SDK  │ │ SDK  │ │ SDK  │ │ SDK  │ │ SDK  │          │
│  └──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘          │
│     └────────┴────────┴────────┴────────┘               │
│                       │ OTLP gRPC                        │
│              ┌────────▼─────────┐                        │
│              │  Alloy DaemonSet │◄── K8s pod logs        │
│              │  (per node)      │◄── K8s metrics         │
│              └───┬──────┬───────┘                        │
└──────────────────┼──────┼────────────────────────────────┘
       logs/traces │      │ metrics
    ┌──────────────▼──┐ ┌─▼────────────┐
    │     Loki        │ │   Mimir       │
    │  (S3 backend)   │ │ (S3 backend) │
    └────────┬────────┘ └──────┬───────┘
             │                  │
         ┌───▼───────────────────▼────┐
         │          Tempo             │
         │       (S3 backend)         │
         └──────────────┬─────────────┘
                        │
               ┌────────▼────────┐
               │    Grafana      │◄── OIDC SSO
               │  (PostgreSQL DB │
               │   + 3 replicas) │
               └─────────────────┘
```
Alerting: Grafana Alerting → Notification Policies → PagerDuty (critical) + Slack (warning)

</details>

---

## Score

```
16-20 correct → Production-ready knowledge — attempt P05 lab
11-15 correct → Review 10_ALERTING.md, 11_DEPLOYMENT.md, 12_PRODUCTION.md + ALTERNATIVES.md
< 11 correct  → Complete all practicals P01-P04; review all lesson files
```

---

## Next Steps After Completing All Tests

1. Complete all 5 practicals
2. Build a personal project using the full LGTM stack
3. Deploy LGTM to a cloud provider (AWS/GCP) with S3 and explore Grafana Cloud
4. Contribute to or benchmark against alternatives: try SigNoz or VictoriaMetrics
5. Get the **Grafana Associate Certification** (Grafana Labs official exam)
