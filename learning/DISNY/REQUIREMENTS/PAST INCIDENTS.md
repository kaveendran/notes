# Past Incidents

## What is Past Incident Data?

Past incident data is the historical record of every production failure, outage, performance degradation, and service disruption that has occurred in the system — along with how each was diagnosed and resolved. In an AIOps context, this history is a **pattern library**: the fastest path to a correct root cause is recognizing that you have seen this failure mode before.

Without past incident data, every incident is a fresh investigation starting from zero. With it, the agent can match current symptoms against historical records and surface the most likely root cause and resolution in seconds rather than minutes.

IBM Watson AIOps, PagerDuty AIOps, and ServiceNow AIOps all use historical incident correlation as their primary acceleration mechanism — not because it is clever, but because **most production failures are recurring**. Studies across enterprise environments consistently show that 70–80% of incidents are repeats of a previous failure pattern.

---

## Key Concepts

| Term | What It Means |
|------|--------------|
| **Incident** | A production event where a service experienced degraded or failed behavior. Tracked in ServiceNow (`incident` table) with severity, timeline, and resolution. |
| **Problem** | ServiceNow's term for the root cause of one or more recurring incidents. When the same failure pattern repeats, a Problem record is created to track the permanent fix. |
| **Known Error** | A confirmed root cause with a documented workaround — even before the permanent fix is in place. The KEDB (Known Error Database) is the structured library of these. |
| **Postmortem** | A structured document written after a significant incident covering timeline, root cause, contributing factors, and action items. The highest-quality historical signal. |
| **MTTR** | Mean Time to Resolve — the average time from incident detection to resolution. Historical MTTR by service and failure type informs how urgently the agent should escalate. |
| **Symptom Fingerprint** | A structured representation of what a failure looks like — which metrics were anomalous, which services were affected, which alerts fired. Used for similarity matching against historical incidents. |
| **Resolution Pattern** | The sequence of actions that resolved a past incident — restart service, increase connection pool, roll back deployment, scale up replicas. The agent maps current fingerprints to past resolution patterns. |
| **Recurrence Rate** | How often a given root cause reappears. High recurrence rate → Problem record should exist; if it doesn't, the agent should create one. |

---

## Why Past Incidents Are the Fastest RCA Path

The investigation sequence for any new incident should start with history, not fresh telemetry:

```
New incident fires
    │
    ├── Step 1: Match against past incident library
    │           → "We've seen this before 4 times. Root cause was RDS connection pool exhaustion.
    │              Average resolution: increase max_connections parameter. MTTR: 12 minutes."
    │           → Agent recommends resolution immediately
    │
    └── Step 2: Only if no match → begin fresh telemetry investigation
                → query AppDynamics, CloudWatch, Splunk from scratch
```

This order matters. Most teams skip Step 1 and go straight to Step 2 — burning 30 minutes of investigation time on a problem that was already solved three months ago.

---

## Data Sources

### Source 1 — ServiceNow Incident Records (Primary)

ServiceNow's `incident` table is the authoritative record of production failures for enterprise IT. Each incident record contains:

| Field | RCA Value |
|-------|----------|
| `short_description` | Symptom summary — used for NLP similarity matching |
| `description` | Full symptom description with alert text |
| `cmdb_ci` | The Configuration Item (service/server) the incident is against — links to topology |
| `category` / `subcategory` | Failure classification (network, application, database, etc.) |
| `priority` | P1–P5 — filters to high-severity incidents only |
| `opened_at` | Incident start timestamp |
| `resolved_at` | Resolution timestamp — derive MTTR |
| `close_notes` | How it was resolved — the resolution pattern |
| `cause` | Root cause field (when filled in) |
| `related_incidents` | Linked incidents — reveals correlated failure patterns |
| `change_request` | Linked change request — confirms if a deploy caused the incident |

**ServiceNow Problem Records** (`problem` table) are even more valuable — they represent confirmed, recurring root causes with known workarounds:

| Field | RCA Value |
|-------|----------|
| `known_error` | Boolean — this root cause has a documented workaround |
| `workaround` | The interim fix the team applies while the permanent fix is built |
| `resolution_code` | How the problem was permanently resolved |
| `related_incidents` | All incidents that were symptoms of this problem |

**What the agent queries:**
- `servicenow_search_incidents` — full-text and field search across incident history
- `servicenow_get_incident` — retrieve a specific incident record with all fields
- `servicenow_query_table` with `problem` table — retrieve known errors and their workarounds
- `servicenow_get_related_records` — find all incidents linked to a given problem

---

### Source 2 — Jira Issues (Engineering Root Cause Layer)

While ServiceNow captures the operational incident, the engineering root cause often lives in Jira. After an incident, engineers file a bug or post-incident task that contains the technical details — the exact code path, the configuration error, the infrastructure misconfiguration.

| Field | RCA Value |
|-------|----------|
| `summary` | Bug title — technical symptom description |
| `description` | Engineering analysis of the root cause |
| `labels` | `incident-postmortem`, `reliability`, `rca` tags |
| `components` | Which service component caused the issue |
| `fix_version` | Which release contained the fix — correlates to deployment events |
| `linked_issues` | Link to the ServiceNow incident number |
| `comments` | Investigation thread with engineering findings |

**What the agent queries:**
- `jira_search_issues` with JQL: `labels = "incident-postmortem" AND component = "checkout-service"`
- `jira_get_issue` — retrieve full issue with all comments and linked issues
- `jira_search_issues` with JQL: `project = SRE AND issuetype = Bug AND created >= -90d`

---

### Source 3 — Splunk Historical Searches (Log-Level Evidence)

Splunk retains logs from past incidents. When the agent matches a current incident fingerprint to a historical one, it can rerun the same Splunk queries that resolved the past incident to confirm the match.

**What the agent queries:**
- `splunk_search` — rerun saved searches from past incident investigations
- `splunk_get_saved_searches` — retrieve the investigation queries saved during past incidents
- Saved search naming convention: `INC[number]-[service]-[failure-type]` (e.g., `INC042315-checkout-db-timeout`)

---

## Symptom Fingerprint Schema

For reliable pattern matching, each incident fingerprint should be structured consistently. The agent builds this fingerprint from current telemetry and matches it against historical records:

```json
{
  "fingerprint": {
    "affected_services": ["checkout-service", "payment-api"],
    "alert_types": ["high_error_rate", "latency_p99_breach"],
    "infrastructure_signals": ["rds_connection_count_high", "cpu_normal"],
    "time_of_day": "business_hours",
    "day_of_week": "weekday",
    "preceded_by_deploy": true,
    "deploy_age_minutes": 23,
    "shared_dependency_implicated": "rds-payments-db",
    "error_codes": ["ECONNREFUSED", "ORA-00018"]
  }
}
```

The more fields that match between a current fingerprint and a historical one, the higher the confidence that the root cause and resolution are the same.

---

## Agent Workflow: Historical Correlation

```
1. Incident detected (from AppDynamics alert or CloudWatch alarm)

2. Agent builds symptom fingerprint:
   - Which services are affected (from service graph traversal)
   - Which alert types fired
   - Which infrastructure metrics are anomalous
   - Whether a deploy preceded the incident

3. Agent queries ServiceNow incident history:
   servicenow_search_incidents(
     cmdb_ci = affected_service,
     short_description CONTAINS keywords from current alerts,
     resolved = true,
     opened_at >= 12 months ago
   )

4. Agent queries Jira for engineering post-mortems:
   jira_search_issues(
     labels = "incident-postmortem",
     component = affected_service,
     created >= -12m
   )

5. Agent ranks matches by fingerprint similarity score

6. If high-confidence match found:
   → Surface resolution pattern from close_notes / Jira comments
   → Surface workaround from ServiceNow Problem KEDB
   → Recommend action immediately

7. If no match found:
   → Begin fresh telemetry investigation
   → After resolution, create new incident record in history
```

---

## What Must Be Captured After Every Incident

For the pattern library to grow, the agent must ensure every resolved incident is written back with structured data:

| Field to Populate | Why It Matters |
|-------------------|---------------|
| `close_notes` (ServiceNow) | The resolution steps — future agent reads this |
| `cause` (ServiceNow) | Structured root cause field — enables exact matching |
| `related_change` (ServiceNow) | Link to the deploy that caused it |
| Jira postmortem issue | Engineering-level root cause with code references |
| Splunk saved search | The queries that confirmed the root cause |

**The agent's write-back loop:** After resolving an incident, the agent calls `servicenow_update_incident` to populate `close_notes` and `cause`, then calls `jira_create_issue` to file a postmortem task if one doesn't exist. This keeps the historical library current without requiring manual effort from engineers.

---

## Gap Analysis

| Gap | Impact | Mitigation |
|-----|--------|-----------|
| `cause` and `close_notes` fields often left blank by human responders | Pattern matching fails on poorly documented incidents | Agent enforces write-back at incident resolution — auto-populates from investigation findings |
| No standardized symptom fingerprint format | Historical incidents use free-text descriptions — hard to match programmatically | Adopt structured fingerprint schema; agent populates it at incident creation |
| Postmortem Jira issues not linked to ServiceNow incidents | Two separate knowledge bases that don't cross-reference | Agent creates bidirectional links using `jira_update_issue` and `servicenow_update_incident` at close time |
| Incidents older than 18 months may be archived | Pattern matching misses older recurring issues | Index archived incidents into Splunk for long-term searchability |
