# Service Graphs (Topology Maps)

## What is a Service Graph?

A **service graph** (also called a topology map or dependency map) is a real-time directed graph that shows which services, infrastructure components, and external dependencies exist in your system and how they relate to each other. Each node is a service, database, queue, or infrastructure component. Each edge is a call relationship — "Service A calls Service B".

In an AIOps context, the service graph is not a nice-to-have visualization — it is **the structural backbone of root cause analysis**. Without it, an agent can see that five services are failing simultaneously but cannot determine which one caused the others. With it, the agent traverses upstream from the failing symptom to the root cause node.

### Why Topology Is the Most Critical RCA Signal

When a failure occurs, monitoring tools produce a flood of alerts — CPU high on node A, error rate up on service B, latency degraded on service C. Without topology, these look like five independent problems. With topology, the agent sees that A → B → C in the call chain, meaning A is the root and B and C are downstream victims. This is the difference between five teams being paged and one team being paged.

Every major AIOps platform (Dynatrace Smartscape, Datadog Service Map, New Relic Entity Graph) makes topology the first query in any incident investigation for exactly this reason.

---

## Key Concepts

| Term | What It Means |
|------|--------------|
| **Node** | A single entity in the graph — a microservice, database, message queue, external API, load balancer, or infrastructure host. |
| **Edge** | A directed call relationship between two nodes. Direction matters: A → B means A calls B. If B fails, A is the caller (symptom); B is the dependency (potential root cause). |
| **Upstream** | Services that call the current node. If the current node fails, its upstream callers are affected (symptoms). |
| **Downstream** | Services the current node calls. If a downstream node fails, the current node may be a victim, not the root cause. |
| **Blast Radius** | The set of all services that are directly or transitively affected by a failing node. Traversing all upstream callers gives you the blast radius. |
| **Critical Path** | The dependency chain from a user-facing entry point to the specific failing backend service. The critical path is what the agent reconstructs during RCA. |
| **CMDB** | Configuration Management Database (ServiceNow). The authoritative inventory of all IT assets and their relationships. The enterprise-grade source for static topology. |
| **Flow Map** | AppDynamics' term for a live service graph — auto-discovered from instrumented call chains. Shows real-time traffic volume and error rates on each edge. |
| **Service Map** | AWS X-Ray / CloudWatch Application Signals' term for a topology graph auto-built from distributed traces. |
| **Shared Dependency** | A node that appears as a downstream dependency for multiple services simultaneously. When a shared dependency fails (e.g., a central auth service, a shared database), it causes correlated failures across many callers — a classic cascade pattern. |

---

## Sources for Service Graph Data

The service graph must be assembled from multiple MCP sources. No single source gives the complete picture.

### Source 1 — AppDynamics Flow Map (Live, Application Layer)

AppDynamics auto-discovers the call graph from its APM agents. The flow map shows:
- Every business transaction's call chain across instrumented services
- Real-time error rates and response times on each edge
- Backend dependencies (databases, external APIs) even if they aren't instrumented

**What the agent queries:**
- `appd_get_tiers_and_nodes` — list all services in an application and their current health
- `appd_get_backends` — list all external dependencies detected at the application boundary
- `appd_get_bt_performance` — get per-business-transaction call chains revealing which service hop is degraded

**Limitation:** Only covers services with AppDynamics agents installed. Does not cover pure infrastructure (EC2 instances, RDS clusters that aren't called through instrumented code).

---

### Source 2 — ServiceNow CMDB (Authoritative, Infrastructure Layer)

The CMDB is the enterprise system of record for infrastructure topology. It contains:
- Every server, container, database, network device as a Configuration Item (CI)
- Relationships between CIs: "Application X runs on Server Y", "Server Y connects to Database Z"
- Business service maps: which IT services depend on which CIs

**What the agent queries:**
- `servicenow_get_ci` — retrieve a Configuration Item by name or sys_id
- `servicenow_query_cmdb_relations` — list all CIs related to a given CI (upstream and downstream)
- `servicenow_get_service_map` — retrieve the business service impact map showing what's affected

**Limitation:** CMDB accuracy depends on regular updates. In fast-moving environments, the CMDB can lag behind actual infrastructure state by days or weeks (stale topology). Always cross-check against live telemetry.

---

### Source 3 — AWS CloudWatch Application Signals / X-Ray (Live, AWS Layer)

For AWS-native workloads, CloudWatch Application Signals (built on X-Ray distributed tracing) generates a service map from actual trace data. This shows:
- All AWS services in the call chain (Lambda → API Gateway → RDS → S3)
- Per-edge latency, error rate, and fault rate
- Cross-account and cross-region service dependencies

**What the agent queries:**
- `get_metric_data` (CloudWatch) with X-Ray service-level metrics
- `analyze_metric` — analyze per-service-edge latency trends
- CloudWatch Service Lens console data exposed via Application Signals

**Limitation:** AWS services only. Does not cover on-premises or multi-cloud components.

---

## How the Agent Uses the Service Graph

### Pattern 1 — Blast Radius Discovery (Starting from Root Cause)

```
Agent detects: auth-service health violation in AppDynamics

Step 1: Query CMDB relations for auth-service
        → Returns: 14 applications depend on auth-service

Step 2: Query AppDynamics health for each dependent application
        → Returns: 11 of 14 show elevated error rates

Step 3: Agent concludes: auth-service is root cause
        Blast radius: 11 applications affected
        Action: Page auth-service team, not 11 individual service teams
```

### Pattern 2 — Root Cause Traversal (Starting from a Symptom)

```
Agent receives: checkout-service alert (high error rate)

Step 1: Query AppDynamics backends for checkout-service
        → Returns: checkout-service → payment-api → stripe-gateway

Step 2: Query CloudWatch alarms for payment-api
        → Returns: payment-api has active alarm on connection timeout

Step 3: Query CMDB for payment-api dependencies
        → Returns: payment-api → rds-payments-db (shared with 3 other services)

Step 4: Query CloudWatch for rds-payments-db connection count
        → Returns: connection pool exhausted 8 minutes ago

Root cause identified: rds-payments-db connection pool exhaustion
checkout-service is a downstream victim, not the root cause
```

### Pattern 3 — Shared Dependency Detection

```
Agent detects: 6 unrelated services alerting simultaneously

Step 1: Query CMDB for shared dependencies across all 6 services
        → Returns: all 6 share redis-session-cache as a downstream dependency

Step 2: Query CloudWatch for redis-session-cache
        → Returns: memory exhaustion alarm fired 2 minutes before the 6 alerts

Root cause: shared cache failure causing correlated upstream failures
```

---

## Required Data in Each Graph Node

For the agent to reason effectively, each node in the service graph must carry:

| Field | Purpose |
|-------|---------|
| `service_name` | Canonical identifier matching across AppDynamics, CMDB, and CloudWatch |
| `health_status` | Current status: HEALTHY / DEGRADED / DOWN |
| `error_rate` | Current error rate % |
| `latency_p99` | Current 99th percentile latency |
| `owner_team` | Who to page if this is the root cause |
| `environment` | prod / staging / dev — filter non-prod from RCA |
| `last_deploy_time` | Timestamp of last deployment — key for change-correlated RCA |
| `dependencies` | List of downstream service names |
| `callers` | List of upstream service names |

---

## Gap Analysis

| Gap | Impact | Mitigation |
|-----|--------|-----------|
| No unified graph store | Agent must reassemble topology from 3 sources on every query — slow and error-prone | Build a topology cache that merges AppDynamics + CMDB + X-Ray on a schedule |
| CMDB staleness | Topology may not reflect recently deployed services | Always validate CMDB data against live AppDynamics flow map |
| AppDynamics coverage gaps | Services without APM agents are invisible to flow map | Cross-reference with CMDB to identify unmonitored services |
| No dynamic edge weights | Graph edges are binary (exists/doesn't exist) — no traffic volume weighting | Enrich edges with AppDynamics BT call volume for weighted traversal |

---

## Agent Decision Rules Using the Service Graph

1. **Multiple services alerting simultaneously → always check for shared dependency first** before paging multiple teams.
2. **A service with no callers alerting → likely a root cause** (nothing upstream to blame).
3. **A service with many callers alerting → high blast radius root cause** — prioritize this investigation above all others.
4. **A service that only has downstream alerts (not itself) → it is a victim**, not the root cause. Do not page its team.
5. **Alert timestamp predates all dependent alerts by >60 seconds → strong root cause signal** regardless of topology position.
