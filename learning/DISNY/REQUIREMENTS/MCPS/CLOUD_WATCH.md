# AWS CloudWatch MCP Server

## What is AWS CloudWatch?

Amazon CloudWatch is AWS's **native observability service** — the built-in monitoring, logging, and alerting system for everything running on AWS. If you run infrastructure on AWS (EC2 instances, Lambda functions, RDS databases, ECS containers, API Gateway, etc.), CloudWatch is where all the telemetry goes by default.

### What CloudWatch Does

CloudWatch is not a single product — it's a family of related services under one roof:

| Service                          | What It Does                                                                                                                                                                                                       |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **CloudWatch Metrics**           | Collects numerical time-series data from AWS services (CPU utilization, request count, error rate, latency). Every AWS service publishes metrics here automatically. You can also push custom application metrics. |
| **CloudWatch Logs**              | Stores and indexes log streams from Lambda, EC2, ECS, API Gateway, and any custom application that ships logs via the CloudWatch agent or SDK.                                                                     |
| **CloudWatch Alarms**            | Threshold-based alerting on any metric. When CPU > 80% for 5 minutes → send SNS notification, trigger Auto Scaling, etc.                                                                                           |
| **CloudWatch Logs Insights**     | An interactive query engine for CloudWatch Logs. Uses a SQL-like query language to run ad-hoc analysis across log groups.                                                                                          |
| **CloudWatch Anomaly Detection** | ML-based baseline modeling for metrics and logs — automatically detects deviations from normal seasonal patterns.                                                                                                  |
| **CloudWatch Dashboards**        | Visual boards of metric graphs and alarm states (managed separately, not exposed by the MCP server).                                                                                                               |

### Key Concepts

| Term                    | What It Means                                                                                                                                                                                  |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Namespace**           | The category a metric belongs to. AWS services use namespaces like `AWS/EC2`, `AWS/Lambda`, `AWS/RDS`. Custom app metrics go in a namespace you define (e.g., `MyApp/Orders`).                 |
| **Metric**              | A named time-series measurement within a namespace (e.g., `CPUUtilization` in `AWS/EC2`).                                                                                                      |
| **Dimension**           | A key-value filter that identifies which specific resource a metric belongs to (e.g., `InstanceId=i-0abc123` for an EC2 instance). A metric + dimension set = one time series.                 |
| **Log Group**           | A named container for log streams. Typically one per application or AWS service (e.g., `/aws/lambda/my-function`).                                                                             |
| **Log Stream**          | A sequence of log events from a single source within a log group (e.g., one Lambda execution environment).                                                                                     |
| **Logs Insights Query** | A query written in CloudWatch's own language (not SQL, not SPL) to filter, aggregate, and analyze log events. Queries are async — you submit them, get a query ID back, then poll for results. |
| **Alarm**               | A rule that evaluates a metric against a threshold and transitions between `OK`, `ALARM`, and `INSUFFICIENT_DATA` states.                                                                      |
| **Alarm History**       | The record of all state transitions for an alarm over time — useful for root cause correlation.                                                                                                |
| **Region**              | AWS is divided into geographic regions (e.g., `us-east-1`, `eu-west-1`). CloudWatch data is completely isolated per region — you can only see data for the region you're querying.             |

### How It Differs from Splunk and AppDynamics
|                | CloudWatch                           | Splunk                            | AppDynamics                            |
| -------------- | ------------------------------------ | --------------------------------- | -------------------------------------- |
| Scope          | AWS infrastructure only              | Any system that ships data to it  | Applications with APM agents installed |
| Metrics source | Auto-collected from AWS services     | Custom, requires forwarders       | Auto-instrumented from app code        |
| Log source     | AWS services + CloudWatch agent      | Anything                          | Limited (primarily app traces)         |
| Query language | Logs Insights (custom)               | SPL                               | REST API / metric paths                |
| Cost model     | Pay-per-metric, pay-per-log GB       | Licensed by data ingestion volume | Licensed per monitored node            |
| Best for       | AWS-native infrastructure monitoring | Enterprise-wide log aggregation   | Code-level application performance     |

### Why CloudWatch Matters in an AIOps Context
For organizations heavily on AWS, CloudWatch is the ground truth for infrastructure health. An AI agent with CloudWatch MCP access can:
- Check if any alarms are currently firing before escalating an incident
- Retrieve metric time series to quantify the blast radius of an outage (e.g., Lambda error rate spike)
- Run Logs Insights queries to find error patterns in application logs
- Analyze alarm history to understand whether this is a recurring pattern or a new failure
- Recommend alarm configurations based on historical metric behavior

---

## MCP Server Overview
The official AWS Labs CloudWatch MCP server enables AI agents to query metrics, inspect alarms, and analyze logs from Amazon CloudWatch. It is an official AWS offering under the `awslabs` GitHub organization. Current version: **0.0.25**.

---

## Official Links
- Documentation: https://awslabs.github.io/mcp/servers/cloudwatch-mcp-server
- GitHub (monorepo): https://github.com/awslabs/mcp/tree/main/src/cloudwatch-mcp-server
- PyPI: https://pypi.org/project/awslabs.cloudwatch-mcp-server/
- AWS Announcement: https://aws.amazon.com/about-aws/whats-new/2025/07/amazon-cloudwatch-application-signals-mcp-servers-for-ai-assisted-troubleshooting/

---

## Available Tools (11 tools)

### Metrics (4)
| Tool                            | Purpose                                                                                     |
| ------------------------------- | ------------------------------------------------------------------------------------------- |
| `get_metric_data`               | Retrieve time-series metric data for any metric/namespace/dimension combination             |
| `get_metric_metadata`           | Comprehensive metadata: what a metric measures, how it's calculated, recommended statistics |
| `get_recommended_metric_alarms` | Alarm configuration suggestions based on statistical analysis of historical data            |
| `analyze_metric`                | Evaluate metric data for trends, seasonality, anomalies, and statistical properties         |

### Alarms (2)
| Tool                | Purpose                                                        |
| ------------------- | -------------------------------------------------------------- |
| `get_active_alarms` | List all currently active (in-alarm) CloudWatch alarms         |
| `get_alarm_history` | Historical state transitions and patterns for a specific alarm |

### Logs (5)
| Tool                             | Purpose                                                                                                                |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `describe_log_groups`            | List and describe CloudWatch log groups and their metadata                                                             |
| `analyze_log_group`              | Analyze a log group for anomalies, error patterns within a time window; uses CloudWatch anomaly detectors if available |
| `execute_log_insights_query`     | Execute a Logs Insights query against one or more log groups; returns a query ID                                       |
| `get_logs_insight_query_results` | Retrieve results of a previously submitted Logs Insights query                                                         |
| `cancel_logs_insight_query`      | Stop an in-progress Logs Insights query                                                                                |

---

## Prerequisites

### Runtime
- Python 3.10+ (for uvx/pip method) **OR** Docker Desktop
- Server must run locally — stdio transport only (no remote/SSE)

### AWS
- Active AWS account with CloudWatch data in the target region
- AWS credentials configured via one of:
  - `aws configure` (recommended)
  - Environment variables (`AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`)
  - IAM instance profile
  - Named AWS profile

### IAM Permissions Required
```
cloudwatch:DescribeAlarms
cloudwatch:DescribeAlarmHistory
cloudwatch:GetMetricData
cloudwatch:ListMetrics
logs:DescribeLogGroups
logs:DescribeQueryDefinitions
logs:ListLogAnomalyDetectors
logs:ListAnomalies
logs:StartQuery
logs:GetQueryResults
logs:StopQuery
```

---

## Installation

### Step 1 — Install uv
```bash
# macOS/Linux
curl -Ls https://astral.sh/uv/install.sh | sh

# Windows (PowerShell)
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### Step 2 — Configure AWS Credentials
```bash
aws configure
# Prompts for: AWS Access Key ID, Secret, Region, output format
```

---

## Client Configuration

### Linux/macOS (uvx)
```json
{
  "mcpServers": {
    "awslabs.cloudwatch-mcp-server": {
      "command": "uvx",
      "args": ["awslabs.cloudwatch-mcp-server@latest"],
      "env": {
        "AWS_PROFILE": "your-aws-profile-name",
        "AWS_REGION": "us-east-1",
        "FASTMCP_LOG_LEVEL": "ERROR"
      },
      "disabled": false,
      "autoApprove": [],
      "transportType": "stdio"
    }
  }
}
```

### Windows (uv tool run)
```json
{
  "mcpServers": {
    "awslabs.cloudwatch-mcp-server": {
      "command": "uv",
      "args": [
        "tool", "run",
        "--from", "awslabs.cloudwatch-mcp-server@latest",
        "awslabs.cloudwatch-mcp-server.exe"
      ],
      "env": {
        "AWS_PROFILE": "your-aws-profile-name",
        "AWS_REGION": "us-east-1",
        "FASTMCP_LOG_LEVEL": "ERROR"
      },
      "disabled": false,
      "timeout": 60,
      "type": "stdio"
    }
  }
}
```

### Docker
```json
{
  "mcpServers": {
    "awslabs.cloudwatch-mcp-server": {
      "command": "docker",
      "args": [
        "run", "--rm", "--interactive",
        "-v", "~/.aws:/root/.aws",
        "-e", "AWS_PROFILE=your-aws-profile-name",
        "-e", "AWS_REGION=us-east-1",
        "awslabs/cloudwatch-mcp-server:latest"
      ],
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Build Docker image yourself:
```bash
git clone https://github.com/awslabs/mcp.git
cd mcp/src/cloudwatch-mcp-server
docker build -t awslabs/cloudwatch-mcp-server:latest .
```

---

## Environment Variable Reference
| Variable                | Required       | Description                                            |
| ----------------------- | -------------- | ------------------------------------------------------ |
| `AWS_PROFILE`           | Recommended    | Named AWS profile from `~/.aws/credentials`            |
| `AWS_REGION`            | Recommended    | Target AWS region (e.g., `us-east-1`)                  |
| `AWS_ACCESS_KEY_ID`     | Alt to profile | Direct key-based auth                                  |
| `AWS_SECRET_ACCESS_KEY` | Alt to profile | Direct key-based auth                                  |
| `AWS_SESSION_TOKEN`     | Alt to profile | Required for temporary credentials (SSO, assumed role) |
| `FASTMCP_LOG_LEVEL`     | Optional       | `ERROR` for production; `DEBUG` for troubleshooting    |

---

## Limitations
- **Local-only transport**: stdio only — cannot be deployed as a shared remote HTTP/SSE server
- **Region scope**: Each instance targets one region; run multiple instances for multi-region queries
- **Log analysis dependency**: `analyze_log_group` leverages CloudWatch anomaly detectors; falls back to raw pattern analysis if not enabled

## Companion Servers
- `awslabs.cloudwatch-applicationsignals-mcp-server` — SLO tracking and distributed tracing (pairs well for full-stack observability)
- `awslabs/Log-Analyzer-with-MCP` — standalone server focused exclusively on deep CloudWatch Logs analysis
