# AppDynamics MCP Server

## What is AppDynamics?

AppDynamics (acquired by Cisco in 2017) is an **Application Performance Monitoring (APM) and Business Performance Monitoring platform**. Where Splunk focuses on logs and raw data search, AppDynamics focuses on the **runtime behavior of applications** — how fast they run, where they slow down, and which business transactions are being impacted.

### The Core Idea: Code-Level Visibility

AppDynamics works by injecting lightweight **agents** into your application code (Java, .NET, Node.js, Python, Go, PHP, etc.). These agents automatically instrument the code and report back:
- Every **business transaction** (a request flow through the system — e.g. a user checkout, an API call)
- The full **call chain** (which services and database queries the transaction touched)
- **Response times, error rates, throughput** at every layer
- **Infrastructure metrics** (CPU, memory, JVM heap) from every node running your app

### Key Concepts

| Term                          | What It Means                                                                                                                                                                                                          |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Application**               | The top-level entity in AppDynamics — maps to a deployed app or service (e.g., "checkout-service", "streaming-api").                                                                                                   |
| **Tier**                      | A logical group of identical nodes within an application (e.g., "web-tier", "auth-tier"). Tiers usually map to microservices or server roles.                                                                          |
| **Node**                      | An individual process/instance running in a tier. If you have 5 replicas of auth-service, that's 5 nodes in the auth tier.                                                                                             |
| **Business Transaction (BT)** | A named unit of work — AppDynamics auto-discovers these from incoming requests. Every `/api/login` call is a BT. You track performance, errors, and anomalies at the BT level.                                         |
| **Health Rule**               | A configurable alerting policy: "if error rate for BT X exceeds 5% for 10 minutes → alert". AppDynamics evaluates these continuously.                                                                                  |
| **Health Violation**          | When a health rule threshold is breached — the active alert. You'd query `appd_get_health_violations` to see what's firing right now.                                                                                  |
| **Snapshot**                  | A sampled full call chain for a single slow or errored transaction. Contains every method call, DB query, and remote service call for that specific request — the "flight recorder" for diagnosing a specific failure. |
| **Backend**                   | An external dependency that AppDynamics detects but doesn't instrument inside (e.g., a third-party API, a DB you don't own). Measured by response time and error rate at the call boundary.                            |
| **Service Endpoint**          | A specific entry point of a service, usually a REST endpoint or message queue listener.                                                                                                                                |
| **Metric Tree**               | AppDynamics organizes all metrics in a hierarchical tree: `Application Infrastructure Performance > tier > node > JVM > Heap`. You browse or query by metric path.                                                     |
| **Dashboard**                 | Visual board of widgets showing metric graphs, health indicators, and BT performance. Can be auto-built or manually assembled.                                                                                         |

### How It Differs from Splunk
| | Splunk | AppDynamics |
|--|--------|------------|
| Primary data | Logs, events, machine data | Application traces, metrics, call chains |
| Visibility level | System-level (what happened) | Code-level (why it's slow, where it broke) |
| Agent model | Forwarder ships logs | APM agent instruments code at runtime |
| Query language | SPL | REST API / metric paths |
| Primary use case | Log search, SIEM, compliance | APM, transaction tracing, performance baselines |

### Why AppDynamics Matters in an AIOps Context
AppDynamics gives you the "inside the application" view that logs alone can't provide. An AI agent with AppDynamics MCP access can:
- Detect active health violations and anomalies the moment performance degrades
- Pull transaction snapshots to see exactly which DB query or downstream call caused a slowdown
- Run automated root cause analysis (`appd_diagnose_issue`) that correlates violations, errors, and traces
- Query business transaction performance to understand user-impact severity of an incident
- Auto-build dashboards for newly deployed services

---

## MCP Server Overview
There is no official Cisco-published AppDynamics MCP server. The definitive community implementation is by developer `asafkiv`, widely catalogued across MCP aggregators. It exposes 30 tools across performance monitoring, health rules, dashboards, and automated root cause analysis.

---

## Official Link
- GitHub: https://github.com/asafkiv/appdynamics-mcp-server

---

## Available Tools (30 tools across 8 categories)

### Discovery (1)
| Tool                    | Purpose                                                   |
| ----------------------- | --------------------------------------------------------- |
| `appd_get_applications` | List all monitored applications with optional name filter |

### Health Monitoring (7)
| Tool                         | Purpose                                                                                                                                                                  |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `appd_get_health_rules`      | List all health rules or get details on a specific rule                                                                                                                  |
| `appd_create_health_rule`    | Create a health rule with warning/critical thresholds; entity types: `OVERALL_APPLICATION_PERFORMANCE`, `BUSINESS_TRANSACTION_PERFORMANCE`, `TIER_NODE_HEALTH`, `CUSTOM` |
| `appd_update_health_rule`    | Modify an existing health rule                                                                                                                                           |
| `appd_delete_health_rule`    | Remove a health rule                                                                                                                                                     |
| `appd_enable_health_rule`    | Enable or disable a health rule                                                                                                                                          |
| `appd_get_health_violations` | Retrieve active health violations                                                                                                                                        |
| `appd_get_anomalies`         | Retrieve detected anomalies                                                                                                                                              |

### Application Performance (4)
| Tool | Purpose |
|------|---------|
| `appd_get_business_transactions` | List all business transactions |
| `appd_get_bt_performance` | Get performance metrics for a specific BT |
| `appd_get_service_endpoints` | List service endpoints |
| `appd_get_service_endpoint_performance` | Get performance data for a service endpoint |

### Infrastructure (2)
| Tool | Purpose |
|------|---------|
| `appd_get_tiers_and_nodes` | List application tiers and their nodes |
| `appd_get_backends` | List backend dependencies |

### Diagnostics (2)
| Tool | Purpose |
|------|---------|
| `appd_get_snapshots` | Retrieve transaction snapshots (call chains, slow transactions) |
| `appd_get_errors` | Retrieve error events |

### Root Cause Analysis (1)
| Tool | Purpose |
|------|---------|
| `appd_diagnose_issue` | Automated parallel fetch of violations, anomalies, errors, and snapshots; returns ranked root cause candidates, merged timeline, and investigation steps |

### Metrics (2)
| Tool | Purpose |
|------|---------|
| `appd_browse_metric_tree` | Browse the metric tree interactively (including custom and machine-agent metrics) |
| `appd_get_metric_data` | Query any metric by path with rollup control (time-series vs. aggregate) |

### Dashboards (11)
| Tool | Purpose |
|------|---------|
| `appd_get_dashboards` | List all dashboards |
| `appd_get_dashboard` | Retrieve a specific dashboard by ID or name |
| `appd_create_dashboard` | Create a new dashboard |
| `appd_update_dashboard` | Update dashboard properties |
| `appd_add_widget_to_dashboard` | Add a widget with per-widget rollup control |
| `appd_clone_dashboard` | Clone an existing dashboard |
| `appd_delete_dashboard` | Delete a dashboard |
| `appd_export_dashboard` | Export dashboard definition as JSON |
| `appd_import_dashboard` | Import a dashboard from JSON |
| `appd_save_dashboard_file` | Build dashboard JSON locally without creating in AppDynamics |
| `appd_auto_build_dashboard` | Auto-discover all tiers, BTs, health rules and create a full multi-section dashboard |

---

## Prerequisites
- Node.js v18+ with `npx` and `tsx` available
- AppDynamics account (SaaS or on-premises controller) with admin/Account Owner access
- MCP-compatible client (Claude Desktop, Cursor, etc.)

---

## Authentication: Creating AppDynamics API Credentials

### Recommended: OAuth2 Client Credentials

1. Log in to AppDynamics Controller as Account Owner
2. Navigate to **Settings > Administration > API Clients**
3. Click **"+ Create"**
4. Enter a Client Name (e.g., `mcp-server`) and description
5. Click **"Generate Secret"** — copy the UUID client secret
6. Set token expiration (increase to 1 hour for typical MCP usage)
7. Assign appropriate roles (read-only for monitoring; admin for write operations)
8. Save

This gives you:
- `APPD_CLIENT_NAME`: the name entered (e.g., `mcp-server`)
- `APPD_CLIENT_SECRET`: the generated UUID
- `APPD_ACCOUNT_NAME`: visible at **Settings > License > Account**

---

## Installation
```bash
git clone https://github.com/asafkiv/appdynamics-mcp-server
cd appdynamics-mcp-server
npm install
cp .env.example .env
# Edit .env with your credentials
```

### `.env` Format
```env
APPD_URL=https://mycompany.saas.appdynamics.com
APPD_CLIENT_NAME=mcp-server
APPD_CLIENT_SECRET=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
APPD_ACCOUNT_NAME=mycompany
```

---

## Client Configuration

### Claude Desktop (macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`)
### Claude Desktop (Windows: `%APPDATA%\Claude\claude_desktop_config.json`)
```json
{
  "mcpServers": {
    "appdynamics": {
      "command": "npx",
      "args": ["tsx", "/absolute/path/to/appdynamics-mcp-server/src/index.ts"],
      "env": {
        "APPD_URL": "https://mycompany.saas.appdynamics.com",
        "APPD_CLIENT_NAME": "mcp-server",
        "APPD_CLIENT_SECRET": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
        "APPD_ACCOUNT_NAME": "mycompany"
      }
    }
  }
}
```

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "appdynamics": {
      "command": "npx",
      "args": ["tsx", "src/index.ts"],
      "cwd": "/absolute/path/to/appdynamics-mcp-server",
      "env": {
        "APPD_URL": "https://mycompany.saas.appdynamics.com",
        "APPD_CLIENT_NAME": "mcp-server",
        "APPD_CLIENT_SECRET": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
        "APPD_ACCOUNT_NAME": "mycompany"
      }
    }
  }
}
```

---

## Key Design Notes
- Tools accept application names (not just internal IDs) — natural language friendly
- `appd_diagnose_issue` accepts a plain-language problem description and does automated parallel analysis
- `appd_auto_build_dashboard` + `appd_save_dashboard_file` support a review-before-publish workflow: save locally → inspect JSON → import
- No published npm package yet — runs from source via `tsx`
