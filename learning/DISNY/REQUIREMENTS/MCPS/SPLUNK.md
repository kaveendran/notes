# Splunk MCP Server

## What is Splunk?

Splunk is an enterprise **data observability and security platform** that ingests, indexes, and searches machine-generated data at massive scale. In practice it is the central logging, monitoring, and threat-detection brain for most large enterprises.

### What Splunk Does

Everything that happens in a computer system produces logs, metrics, and events — web servers write access logs, applications write error traces, network devices write traffic records, security tools write alerts. Splunk's job is to **collect all of that, index it, and make it searchable and alertable in near-real-time**.

### Core Components

| Component                            | What It Does                                                                                                                           |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| **Indexer**                          | Receives raw data, parses it, and stores it in compressed indexed form. This is what makes searching fast even over petabytes.         |
| **Search Head**                      | The UI and query engine where users write SPL queries and build dashboards.                                                            |
| **Forwarder**                        | A lightweight agent installed on servers that ships logs to the indexer.                                                               |
| **SPL** (Search Processing Language) | Splunk's query language — like SQL but purpose-built for time-series log data. e.g. `index=web_logs status=500 \| stats count by host` |
| **Knowledge Objects**                | Saved enrichments: saved searches, alerts, dashboards, field extractions, data models, lookups, macros.                                |
| **KV Store**                         | A key-value database built into Splunk for storing lookup tables and app state.                                                        |

### Splunk Observability Cloud (SignalFx)
Splunk acquired SignalFx in 2019. This is a separate product suite focused on:
- **Infrastructure monitoring** — CPU, memory, network metrics from hosts and Kubernetes
- **APM (Application Performance Monitoring)** — distributed traces, service maps, latency analysis
- **SignalFlow** — a streaming analytics language for processing metrics in real time (different from SPL)
- **Detectors** — real-time alerting rules that fire when metrics cross thresholds

### Deployment Models
| Model | Description |
|-------|-------------|
| **Splunk Enterprise** | Self-hosted on your own servers. Full control. |
| **Splunk Cloud Platform** | SaaS version managed by Splunk. Same capabilities, no infra to run. |
| **Splunk Observability Cloud** | The SignalFx-derived cloud monitoring product (separate from the log platform). |

### Why Splunk Matters in an AIOps Context
Splunk is almost always the source of truth for "what went wrong" in enterprise systems. An AI agent with Splunk MCP access can:
- Run SPL queries to find error spikes when an incident fires
- Browse metric trees and query performance data across all monitored services
- Use the AI tools to generate SPL from plain English ("find all 5xx errors in the last hour grouped by service")
- Pull active alerts and correlate with log patterns for automated root cause analysis

---

## MCP Server Overview
The official Splunk MCP server is a Splunk-supported product that exposes SPL search, AI-assisted query generation, and Observability Cloud tooling to AI agents. GA as of v1.0.0; current version 1.1.0 (April 2026).

---

## Official Links
- Splunkbase App (ID 7931): https://splunkbase.splunk.com/app/7931
- GitHub (official): https://github.com/CiscoDevNet/Splunk-MCP-Server-official
- Cloud docs: https://help.splunk.com/en/splunk-cloud-platform/mcp-server-for-splunk-platform/1.1/about-mcp-server-for-splunk-platform
- Observability Gateway: `https://<SCS_Region>.api.scs.splunk.com/system/mcp-gateway/v1/`

**Compatible Splunk versions:** 9.2, 9.3, 9.4, 10.0, 10.1, 10.2, 10.3

---

## Available Tools

### Core Platform Tools (`splunk_` prefix)
| Tool | Purpose |
|------|---------|
| `splunk_run_query` | Execute an SPL search and return results |
| `splunk_get_info` | Retrieve instance metadata (version, hardware, status) |
| `splunk_get_indexes` | List all data indexes |
| `splunk_get_index_info` | Detailed config and status for a specific index |
| `splunk_get_metadata` | Metadata for hosts/sources/sourcetypes within a time window |
| `splunk_get_user_info` | Current user profile, roles, and permissions |
| `splunk_get_user_list` | All users with auth details, roles, account status |
| `splunk_get_kv_store_collections` | KV Store stats: size, record count, storage metrics |
| `splunk_get_knowledge_objects` | Knowledge objects by type (16+ types: saved searches, alerts, lookups, macros, data models, field extractions, event types, tags, workflow actions, reports) |
| `splunk_run_saved_search` | Execute an existing named saved search (beta) |

### AI Assistant Tools (`saia_` prefix)
*Requires separate Splunk AI Assistant for SPL app.*

| Tool | Purpose |
|------|---------|
| `saia_generate_spl` | Generate SPL from natural language |
| `saia_explain_spl` | Translate complex SPL to plain English |
| `saia_optimize_spl` | Rewrite SPL for improved performance |
| `saia_ask_splunk_question` | Answer questions about Splunk concepts and best practices |

### Observability Tools (via MCP Gateway)
*Requires Splunk Observability Cloud access.*

#### Metrics & SignalFlow
| Tool | Purpose |
|------|---------|
| `get_metric_names` | Search metric names using wildcards |
| `get_metric_metadata` | Dimensions, properties, sample values for a metric |
| `generate_signalflow_program` | Generate SignalFlow from natural language |
| `execute_signalflow_program` | Execute SignalFlow and return data stream |

#### APM (Application Performance Monitoring)
| Tool | Purpose |
|------|---------|
| `get_apm_environments` | List all APM environments |
| `get_apm_services` | List services within an environment |
| `get_apm_service_dependencies` | Inbound/outbound dependencies with rates and latencies |
| `get_apm_service_latency` | Latency breakdown by tag |
| `get_apm_service_errors_and_requests` | Error and request breakdown by tag |
| `get_apm_exemplar_traces` | Sample traces filtered by errors or latency buckets |
| `get_apm_trace_tool` | Full trace details and spans for a trace ID |

#### Alerting
| Tool | Purpose |
|------|---------|
| `search_alerts_or_incidents` | Search for active alerts or incidents |

---

## Installation & Configuration

### Step 1 — Install the App
- **Splunk Cloud Platform**: Install from Splunkbase (App ID 7931)
- **Splunk Enterprise**: Standard add-on install to Search Head
- **Observability-only**: No Splunkbase install needed — connect directly to MCP Gateway

### Step 2 — Enable Prerequisites
- Allow REST API access (required for Cloud Platform)
- Enable token authentication on all instances

### Step 3 — Configure RBAC
```ini
# authorize.conf
[role_mcp_user]
mcp_tool_execute = enabled
mcp_tool_admin = enabled
```

### Step 4 — Create an Encrypted MCP Token
1. Open the Splunk MCP Server app in your Splunk deployment
2. Navigate to the token creation section
3. Generate a new encrypted token
4. Copy immediately — shown only once

> Tokens are special encrypted type and cannot be reused for direct Splunk API calls.

---

## Client Configuration

### Splunk Enterprise/Cloud Only
```json
{
  "mcpServers": {
    "splunk-mcp-server": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://<SPLUNK_HOST>:8089/services/mcp",
        "--header", "Authorization: Bearer <YOUR_ENCRYPTED_TOKEN>"
      ]
    }
  }
}
```

### Splunk + Observability (MCP Gateway)
```json
{
  "mcpServers": {
    "splunk-mcp-server": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://<SCS_Region>.api.scs.splunk.com/system/mcp-gateway/v1/",
        "--header", "Authorization: Bearer <JWT_TOKEN>",
        "--header", "splunk_tenant: <SPLUNK_TENANT_NAME>",
        "--header", "X-SF-TOKEN: <SIGNALFX_ACCESS_TOKEN>",
        "--header", "X-SF-REALM: <O11Y_REALM>"
      ]
    }
  }
}
```

### Observability Only
```json
{
  "mcpServers": {
    "splunk-mcp-server": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://<SCS_Region>.api.scs.splunk.com/system/mcp-gateway/v1/",
        "--header", "X-SF-TOKEN: <SIGNALFX_ACCESS_TOKEN>",
        "--header", "X-SF-REALM: <O11Y_REALM>"
      ]
    }
  }
}
```

---

## Authentication Reference
| Deployment | Required Credentials | Headers |
|-----------|---------------------|---------|
| Enterprise/Cloud only | Encrypted MCP token | `Authorization: Bearer <token>` |
| Splunk + Observability | MCP token + SignalFx token + realm | `Authorization`, `splunk_tenant`, `X-SF-TOKEN`, `X-SF-REALM` |
| Observability only | SignalFx access token + realm | `X-SF-TOKEN`, `X-SF-REALM` |

**O11y Realm examples:** `us1`, `eu0`, `mon0`
**SCS Region examples:** `dub10` (Ireland), `pdx10` (Oregon)

---

## Architecture Notes
- Exposes functionality exclusively as MCP Tools (no Resources or Prompts)
- Protocol version: `2025-03-26` | Transport: Streamable HTTP
- Fully enforces Splunk RBAC — agents see only what the underlying user account can see
- Admins can enable/disable individual tools via the app UI
