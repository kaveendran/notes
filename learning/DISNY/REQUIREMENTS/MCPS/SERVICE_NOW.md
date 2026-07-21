# ServiceNow MCP Server

## What is ServiceNow?

ServiceNow is an enterprise **IT Service Management (ITSM) and workflow automation platform**. It is the system of record for IT operations in large organizations — the place where incidents are filed, change requests are approved, service catalog items are ordered, and business processes are automated.

Originally launched as a cloud-based IT helpdesk ticketing system, ServiceNow has expanded into a broad platform covering IT, HR, customer service, legal, finance, and security operations — all on a single integrated data model.

### What ServiceNow Does

| Module | What It Manages |
|--------|----------------|
| **ITSM (IT Service Management)** | The core: Incident Management, Problem Management, Change Management, Service Catalog. |
| **Incident Management** | When something breaks in production — a "P1 incident" is created here, responders are assigned, status is tracked, and resolution is documented. |
| **Change Management** | Formal approval process for making changes to production systems. A CAB (Change Advisory Board) reviews change requests before they go live. |
| **Problem Management** | Tracks root causes of recurring incidents so they can be permanently fixed (different from the incident itself). |
| **Service Catalog** | A menu of IT services employees can request — "Provision a new laptop", "Grant access to GitHub", "Spin up a test environment". |
| **CMDB** (Configuration Management Database) | The inventory of all IT assets and their relationships — servers, applications, databases, network devices, and how they depend on each other. |
| **HRSD** (HR Service Delivery) | HR workflows — onboarding, offboarding, employee requests. Same platform, different domain. |
| **CSM** (Customer Service Management) | External customer support cases. |
| **SecOps** (Security Operations) | Vulnerability management and security incident response. |
| **Agile / Scrum** | Sprint planning, story tracking, epic management — a Jira-like project management module built in. |

### Key Concepts

| Term               | What It Means                                                                                                                                                           |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Instance**       | Your company's dedicated ServiceNow environment — accessed at `yourcompany.service-now.com`. Each instance is a separate database and application stack.                |
| **Table**          | Everything in ServiceNow is a database table. Incidents are in the `incident` table. Change requests in `change_request`. The REST API exposes all tables as endpoints. |
| **Record**         | A single row in a table — one incident, one change request, one catalog item. Identified by a `sys_id` (a UUID) or a human-readable number like `INC0012345`.           |
| **sys_id**         | ServiceNow's internal unique identifier for every record — a 32-character hex UUID. The canonical way to reference any object programmatically.                         |
| **Flow**           | An automated workflow built in Flow Designer (ServiceNow's no-code automation engine). Triggered by events, runs actions on records.                                    |
| **Script Include** | Reusable server-side JavaScript functions that other scripts and flows call.                                                                                            |
| **Update Set**     | A container for customizations made to a ServiceNow instance — used to migrate changes between dev → staging → production environments.                                 |
| **PDI**            | Personal Developer Instance — a free ServiceNow sandbox available at developer.servicenow.com for learning and development.                                             |
| **Now Assist**     | ServiceNow's generative AI layer — can summarize incidents, suggest resolutions, draft KB articles. Requires Pro Plus or Enterprise Plus license.                       |

### ServiceNow in an Enterprise AIOps Workflow
ServiceNow is the **action layer** for incident management. When monitoring systems (Splunk, AppDynamics, CloudWatch) detect a problem, the human response process lives in ServiceNow. An AI agent with ServiceNow MCP access can:
- Automatically create an incident record when a monitoring alert fires (closing the loop from detection to ticket)
- Update incident status, add work notes, and assign to the right team without human involvement
- Query the CMDB to understand which business services are affected by a failing component
- Submit change requests programmatically and track approval status
- Create knowledge base articles from resolved incidents to prevent recurrence
- Build sprint stories for engineering work identified during post-incident reviews

### Typical Incident Lifecycle in ServiceNow
```
Alert fires (Splunk/CloudWatch) 
  → AI creates INC record in ServiceNow  
  → AI assigns to on-call team 
  → Team investigates and adds work notes 
  → AI updates status to "In Progress" 
  → Issue resolved → AI resolves INC, drafts KB article
  → Problem record created for root cause work
```

---

## MCP Server Overview
Two distinct tracks exist: (1) the **official native ServiceNow MCP server** (Zurich/Yokohama platform releases) that exposes Now Assist skills to external agents, and (2) **community implementations** that let AI agents (Claude, Cursor, etc.) call into a ServiceNow instance. For Claude Code integration, the community track is the practical path.

---

## Track 1 — Official: Native ServiceNow MCP Server (Zurich/Yokohama)

### What It Is
Turns your ServiceNow instance itself into an MCP server. Exposes your published Now Assist skills as tools external AI agents can call.

### Official Links
- Community guide: https://www.servicenow.com/community/now-assist-articles/enable-mcp-and-a2a-for-your-agentic-workflows-with-faqs-updated/ta-p/3373907
- Docs (Zurich): https://www.servicenow.com/docs/r/zurich/intelligent-experiences/add-an-oauth-2-1-mcp-server.html
- Docs (Yokohama): https://www.servicenow.com/docs/r/yokohama/intelligent-experiences/add-an-oauth-2-1-mcp-server.html

### Prerequisites
- Platform version: **Zurich Patch 4+** or **Yokohama Patch 11+**
- Now Assist SKU (Pro Plus or Enterprise Plus)
- Latest AI Agents store app (v6.x+)
- Latest Model Context Protocol Client store app (v1.1+)
- Plugin: `sn_mcp_server`

### Authentication
- OAuth 2.1 only (tokens last 30 min, auto-refreshed)

### What It Exposes
- Your own published Now Assist skills (ITSM, HRSD, custom — whatever you built in Skill Kit)

---

## Track 2 — Community: Agent-to-ServiceNow

### Option A: echelon-ai-labs/servicenow-mcp — Recommended for Claude Code

**Repository:** https://github.com/echelon-ai-labs/servicenow-mcp
**Language:** Python 3.11+
**Tools:** 74 tools across 11 domains

#### Full Tool List

| Domain | Tools |
|--------|-------|
| Incident Management (5) | `create_incident`, `update_incident`, `add_comment`, `resolve_incident`, `list_incidents` |
| Service Catalog (10) | `list_catalog_items`, `get_catalog_item`, `list_catalog_categories`, `create_catalog_category`, `update_catalog_category`, `move_catalog_items`, `create_catalog_item_variable`, `list_catalog_item_variables`, `update_catalog_item_variable`, `list_catalogs` |
| Catalog Optimization (2) | `get_optimization_recommendations`, `update_catalog_item` |
| Change Management (8) | `create_change_request`, `update_change_request`, `list_change_requests`, `get_change_request_details`, `add_change_task`, `submit_change_for_approval`, `approve_change`, `reject_change` |
| Agile/Scrum (13) | `create_story`, `update_story`, `list_stories`, `create_story_dependency`, `delete_story_dependency`, `create_epic`, `update_epic`, `list_epics`, `create_scrum_task`, `update_scrum_task`, `list_scrum_tasks`, `create_project`, `update_project` |
| Workflow Management (5) | `list_workflows`, `get_workflow`, `create_workflow`, `update_workflow`, `delete_workflow` |
| Script Includes (5) | `list_script_includes`, `get_script_include`, `create_script_include`, `update_script_include`, `delete_script_include` |
| Changesets (7) | `list_changesets`, `get_changeset_details`, `create_changeset`, `update_changeset`, `commit_changeset`, `publish_changeset`, `add_file_to_changeset` |
| Knowledge Base (8) | `create_knowledge_base`, `list_knowledge_bases`, `create_category`, `create_article`, `update_article`, `publish_article`, `list_articles`, `get_article` |
| User Management (9) | `create_user`, `update_user`, `get_user`, `list_users`, `create_group`, `update_group`, `add_group_members`, `remove_group_members`, `list_groups` |
| UI Policy (2) | `create_ui_policy`, `create_ui_policy_action` |

#### Installation
```bash
git clone https://github.com/echelon-ai-labs/servicenow-mcp.git
cd servicenow-mcp
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -e .
```

#### Configuration (Claude Desktop / Claude Code) — Basic Auth
```json
{
  "mcpServers": {
    "ServiceNow": {
      "command": "/path/to/.venv/bin/python",
      "args": ["-m", "servicenow_mcp.cli"],
      "env": {
        "SERVICENOW_INSTANCE_URL": "https://your-instance.service-now.com",
        "SERVICENOW_USERNAME": "your-username",
        "SERVICENOW_PASSWORD": "your-password",
        "SERVICENOW_AUTH_TYPE": "basic"
      }
    }
  }
}
```

#### Configuration — OAuth
```json
{
  "mcpServers": {
    "ServiceNow": {
      "command": "/path/to/.venv/bin/python",
      "args": ["-m", "servicenow_mcp.cli"],
      "env": {
        "SERVICENOW_INSTANCE_URL": "https://your-instance.service-now.com",
        "SERVICENOW_AUTH_TYPE": "oauth",
        "SERVICENOW_CLIENT_ID": "your-client-id",
        "SERVICENOW_CLIENT_SECRET": "your-client-secret",
        "SERVICENOW_TOKEN_URL": "https://your-instance.service-now.com/oauth_token.do"
      }
    }
  }
}
```

#### Limit Exposed Tools (optional)
```
MCP_TOOL_PACKAGE=catalog_builder
# Options: service_desk, change_coordinator, knowledge_author, platform_developer, system_administrator, agile_management
```

---

### Option B: jschuller/mcp-server-servicenow — Zero-Install via uvx

**Repository:** https://github.com/jschuller/mcp-server-servicenow
**Tools:** 19 tools (generic table, CMDB, system, update sets)

```bash
# Add directly to Claude Code — no separate install
claude mcp add servicenow -- uvx mcp-server-servicenow \
  --instance-url https://your-instance.service-now.com \
  --auth-type basic \
  --username admin \
  --password your-password
```

```json
{
  "mcpServers": {
    "servicenow": {
      "command": "uvx",
      "args": ["mcp-server-servicenow"],
      "env": {
        "SERVICENOW_INSTANCE_URL": "https://your-instance.service-now.com",
        "SERVICENOW_AUTH_TYPE": "basic",
        "SERVICENOW_USERNAME": "admin",
        "SERVICENOW_PASSWORD": "your-password"
      }
    }
  }
}
```

| Domain | Tools |
|--------|-------|
| Table API (6) | `list_records`, `get_record`, `create_record`, `update_record`, `delete_record`, `aggregate_records` |
| CMDB (5) | `list_ci`, `get_ci`, `create_ci`, `update_ci`, `get_ci_relationships` |
| System (3) | `get_system_properties`, `get_current_user`, `get_table_schema` |
| Update Sets (5) | `list_update_sets`, `get_update_set`, `create_update_set`, `set_current_update_set`, `list_update_set_changes` |

---

### Option C: aartiq/servicenow-mcp — Enterprise Scale (400+ tools)

**Repository:** https://github.com/aartiq/servicenow-mcp
**Language:** Node.js 20+

```bash
npm install -g @aartiq/servicenow-mcp
npx @aartiq/servicenow-mcp setup   # interactive wizard
```

```json
{
  "mcpServers": {
    "servicenow-mcp": {
      "command": "node",
      "args": ["/path/to/servicenow-mcp/dist/server.js"],
      "env": {
        "SERVICENOW_INSTANCE_URL": "https://yourinstance.service-now.com",
        "SERVICENOW_AUTH_METHOD": "basic",
        "SERVICENOW_BASIC_USERNAME": "admin",
        "SERVICENOW_BASIC_PASSWORD": "password",
        "WRITE_ENABLED": "false",
        "CMDB_WRITE_ENABLED": "false",
        "SCRIPTING_ENABLED": "false",
        "NOW_ASSIST_ENABLED": "false"
      }
    }
  }
}
```

#### Permission Tiers
| Tier | Env Var | Controls |
|------|---------|---------|
| 0 (always on) | — | All read/query operations |
| 1 | `WRITE_ENABLED=true` | Create/update ITSM, HRSD, CSM records |
| 2 | `CMDB_WRITE_ENABLED=true` | Configuration item modifications |
| 3 | `SCRIPTING_ENABLED=true` | Business rules, script includes, changesets |
| 4 | `NOW_ASSIST_ENABLED=true` | Agentic playbooks and Now Assist integration |

---

## ServiceNow Credentials Reference

| Requirement | Detail |
|-------------|--------|
| Instance | Free PDI at https://developer.servicenow.com or licensed instance |
| API access | REST API enabled by default on all modern instances |
| Service account | Dedicated user (not personal login) recommended for production |
| Required roles | `itil` (basic ITSM), `catalog_admin` (catalog), `user_admin` (users), `admin` (full) |
| OAuth App Registry | System OAuth > Application Registry > New; Token URL: `https://your-instance.service-now.com/oauth_token.do` |

---

## Decision Guide
| Use Case | Recommended |
|----------|------------|
| Claude Code / Claude Desktop, ITSM-focused | echelon-ai-labs (Python, 74 tools) |
| Zero-install, generic table + CMDB access | jschuller/mcp-server-servicenow (uvx) |
| Enterprise production, all modules | aartiq/servicenow-mcp (Node.js, 400+ tools) |
| Exposing ServiceNow to external agents | Native ServiceNow MCP (Zurich/Yokohama) |
