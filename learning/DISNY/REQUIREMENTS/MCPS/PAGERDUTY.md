# PagerDuty MCP Server

## What is PagerDuty?

PagerDuty is an **incident management and on-call alerting platform** used by operations and engineering teams to route, escalate, and coordinate responses to production incidents. It sits between your monitoring systems (Splunk, CloudWatch, AppDynamics) and your human responders — receiving alerts, deduplicating them into incidents, and routing them to the right on-call engineer based on ownership schedules and escalation policies.

### What PagerDuty Does

| Capability | What It Manages |
|-----------|----------------|
| **Alert Routing** | Receives alert events from monitoring tools via webhook or API and routes them to the correct service and team based on configured rules |
| **On-Call Scheduling** | Maintains rotating on-call schedules — who is the primary responder for each service at any given time |
| **Escalation Policies** | If the primary responder doesn't acknowledge within N minutes, automatically escalate to a secondary or manager |
| **Incident Management** | Groups related alerts into a single incident, tracks acknowledgement, resolution, and timeline |
| **AIOps / Event Intelligence** | ML-based alert grouping, noise reduction, and past-incident correlation — reduces alert storms into actionable incidents |
| **Postmortems** | Built-in postmortem workflow with timeline reconstruction from incident events |
| **Response Plays** | Pre-defined runbooks that trigger automatically for specific incident types — mobilize a team, create a conference bridge, notify stakeholders |
| **Status Pages** | Public or internal status pages that update automatically as incidents are opened and resolved |

### Key Concepts

| Term | What It Means |
|------|--------------|
| **Service** | A logical entity in PagerDuty representing an application, microservice, or system component. Alerts are routed to services, not individuals. Each service has an escalation policy. |
| **Incident** | A production event that requires human response. Created when an alert triggers a service. Has states: Triggered → Acknowledged → Resolved. |
| **Alert** | A raw signal from a monitoring tool. Multiple alerts can roll up into a single incident (deduplication). |
| **Escalation Policy** | Defines who gets paged and in what order if the incident is not acknowledged. Layer 1: primary on-call. Layer 2: secondary. Layer 3: manager. |
| **On-Call Schedule** | A rotation that determines who is the active on-call responder for a service at any moment. Can be daily, weekly, or follow-the-sun. |
| **Team** | A group of users who own one or more services. Teams have their own escalation policies and schedules. |
| **Integration** | A configured connection between PagerDuty and a monitoring tool (Splunk, CloudWatch, AppDynamics, etc.). Each integration has a unique routing key. |
| **Event Rule** | A rule that transforms, routes, or suppresses incoming events before they become alerts. Used to filter noise at ingestion. |
| **Response Play** | An automated action sequence triggered at incident creation — e.g., "add responders", "send Slack message", "create conference bridge". |
| **Postmortem** | A structured incident review document auto-generated from the incident timeline. Contains what happened, contributing factors, and action items. |
| **Urgency** | High urgency = immediate page (phone call + SMS). Low urgency = notification only (email + Slack). Determined by alert severity. |

### How PagerDuty Fits in the AIOps Stack

```
Monitoring Tools (Splunk, CloudWatch, AppDynamics)
    │  send alerts via webhook/API
    ▼
PagerDuty Event Intelligence
    │  deduplicates, groups, suppresses noise
    ▼
PagerDuty Incident
    │  routes to correct on-call team
    ▼
On-Call Engineer
    │  acknowledges, investigates
    ▼
ServiceNow Incident Record
    │  formal ITSM record created (for enterprise compliance)
    ▼
Jira Bug / Postmortem Task
```

### Why PagerDuty Matters in an AIOps Context

PagerDuty is the **ownership and escalation layer** — it tells the agent who owns which service and whether anyone is already responding. An AI agent with PagerDuty MCP access can:
- Determine who is currently on-call for a failing service before paging (avoid paging the wrong team)
- Check if a PagerDuty incident already exists for the current failure (avoid creating duplicate incidents)
- Trigger or acknowledge incidents programmatically as part of automated remediation workflows
- Retrieve incident history to understand MTTR trends and repeat failure patterns per service
- Check whether a failing service has active response plays already executing
- Retrieve escalation policy to understand the full response chain before recommending escalation

---

## MCP Server Overview

There is no official PagerDuty-published MCP server as of early 2026. The production-ready community implementation is by `wpfleger96`, catalogued across MCP aggregators. It exposes PagerDuty's REST API v2 as MCP tools covering incidents, services, schedules, on-call information, and teams.

---

## Official Links
- GitHub: https://github.com/wpfleger96/pagerduty-mcp-server
- PyPI: https://pypi.org/project/pagerduty-mcp-server/
- PagerDuty REST API v2 Reference: https://developer.pagerduty.com/api-reference/

---

## Available Tools

### Incidents (Core RCA Surface)
| Tool | Purpose |
|------|---------|
| `get_incidents` | List incidents filtered by status (triggered/acknowledged/resolved), service, team, urgency, or time range |
| `get_incident` | Retrieve full detail for a specific incident including timeline, alerts, responders, and notes |
| `get_incident_alerts` | List all raw alerts grouped under a specific incident |
| `get_incident_notes` | Retrieve responder notes added during investigation — key for historical pattern matching |
| `create_incident_note` | Add an investigation finding or resolution note to an active incident |
| `manage_incident` | Acknowledge, resolve, escalate, or reassign an incident programmatically |

### Services (Ownership Mapping)
| Tool | Purpose |
|------|---------|
| `get_services` | List all PagerDuty services with their current status and escalation policy |
| `get_service` | Retrieve full service details — integrations, escalation policy, team owner, alert grouping config |

### Schedules and On-Call (Who to Page)
| Tool | Purpose |
|------|---------|
| `get_schedules` | List all on-call rotation schedules |
| `get_schedule` | Retrieve a specific schedule with the full rotation calendar |
| `get_oncalls` | Query who is currently on-call for a specific schedule, escalation policy, or team — returns user name and contact info |

### Escalation Policies (Response Chain)
| Tool | Purpose |
|------|---------|
| `get_escalation_policies` | List all escalation policies |
| `get_escalation_policy` | Retrieve the full escalation chain for a policy — layer 1, layer 2, layer 3 responders and timeout intervals |

### Teams (Ownership Resolution)
| Tool | Purpose |
|------|---------|
| `get_teams` | List all teams with their member counts and owned services |
| `get_team` | Retrieve team details including member list and associated services |

### Users
| Tool | Purpose |
|------|---------|
| `get_users` | List users filtered by team or email |
| `get_user` | Retrieve user profile including contact methods (phone, SMS, email, push) |

---

## Prerequisites
- Python 3.10+
- PagerDuty account with REST API access
- API key with read access minimum; write access required for incident management tools

---

## Authentication: Creating a PagerDuty API Key

### User API Key (Recommended for Development)

1. Log in to PagerDuty
2. Navigate to **My Profile → User Settings → API Access → Create New API Key**
3. Enter a description (e.g., `aiops-mcp-agent`)
4. Select **Read-only** for monitoring; **Full Access** for incident management and write operations
5. Copy the key — it is only shown once

### Service Account API Key (Recommended for Production)

1. Navigate to **Integrations → API Access Keys → Create New API Key**
2. Assign to a dedicated service account (not a personal user account)
3. Grant minimum necessary permissions

---

## Installation

```bash
pip install pagerduty-mcp-server
```

Or from source:
```bash
git clone https://github.com/wpfleger96/pagerduty-mcp-server
cd pagerduty-mcp-server
pip install -e .
```

---

## Client Configuration

### Claude Desktop (Windows: `%APPDATA%\Claude\claude_desktop_config.json`)
```json
{
  "mcpServers": {
    "pagerduty": {
      "command": "python",
      "args": ["-m", "pagerduty_mcp_server"],
      "env": {
        "PAGERDUTY_API_KEY": "your-api-key-here"
      }
    }
  }
}
```

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "pagerduty": {
      "command": "python",
      "args": ["-m", "pagerduty_mcp_server"],
      "env": {
        "PAGERDUTY_API_KEY": "your-api-key-here"
      }
    }
  }
}
```

---

## Key AIOps Use Patterns

### Pattern 1 — Who Owns a Failing Service?
```
appd_get_health_violations() → "checkout-service is failing"
pagerduty_get_services(query="checkout") → get service ID
pagerduty_get_oncalls(escalation_policy_id=...) → "Jane Smith is on-call"
pagerduty_get_user(user_id=...) → phone: +1-555-0123
```

### Pattern 2 — Is Anyone Already Responding?
```
pagerduty_get_incidents(
  service_ids=[checkout_service_id],
  statuses=["triggered","acknowledged"]
) → check if incident already open
→ If yes: add note with findings, do not duplicate
→ If no: create new incident or trigger alert
```

### Pattern 3 — Historical MTTR Analysis
```
pagerduty_get_incidents(
  service_ids=[target_service],
  statuses=["resolved"],
  since="90 days ago"
) → compute MTTR from created_at → resolved_at
→ Identify services with degrading MTTR trend → flag for reliability review
```

---

## Key Design Notes
- `get_oncalls` is time-aware — pass `since` and `until` to query who will be on-call at a future time, useful for maintenance window planning
- `manage_incident` with `status=resolved` and `resolution=<text>` closes the incident and populates the resolution field — the agent should call this after auto-remediation completes
- Incident `notes` are the richest historical signal: they contain responder observations in real-time. Always retrieve notes when doing historical pattern matching
- PagerDuty's own AIOps (Event Intelligence) layer handles deduplication before incidents reach the MCP — the agent sees already-grouped, noise-reduced incidents, not raw alert floods
