# GitHub MCP Server

## What is GitHub in an AIOps Context?

GitHub is the **source control and deployment event system** — and in AIOps, it is the single most important source for **change-correlated root cause analysis**. The majority of production incidents in software systems are caused by code deployments, configuration changes, or infrastructure-as-code updates. GitHub is where all of these changes originate.

An AI agent with GitHub MCP access can answer the most critical RCA question in any incident investigation: **"Did something change just before this failure?"** The timestamp correlation between a GitHub deployment event and a metric degradation is the highest-confidence, lowest-ambiguity root cause signal available.

### What GitHub Provides for AIOps

| Capability | AIOps Signal |
|-----------|-------------|
| **Commits** | Exact code changes — diff of what changed and when |
| **Pull Requests** | The review record of what was merged — author, reviewers, linked issues |
| **Deployments** | Deployment events with environment (production/staging), status (success/failure), and SHA |
| **Releases** | Tagged versions — correlate production incidents to the release that introduced them |
| **Actions / Workflows** | CI/CD pipeline results — did the deployment succeed? Did tests pass before deploy? |
| **Issues** | Bug reports and feature requests — check if the failure was a known risk before deployment |
| **Code Search** | Find the exact code path responsible for an error, given a stack trace |

### The Change-Correlation RCA Pattern

This is the most reliable RCA pattern in software operations:

```
Incident detected at 14:23
    ↓
Agent queries GitHub Deployments for affected service
    → Last deployment at 14:09 (14 minutes before incident)
    → Deployed by: jane.doe, SHA: a3f7c21
    ↓
Agent queries the commit diff
    → Changed: database connection pool configuration (max_connections: 50 → 20)
    ↓
Root cause confirmed: connection pool reduction in the 14:09 deploy
    caused connection exhaustion under production load
```

Studies across major technology companies (Google SRE, Netflix, Facebook) consistently show that **60–80% of production incidents are directly caused by recent deployments or configuration changes**. Without GitHub integration, an agent is blind to the single most common failure cause.

### How GitHub Differs from Other Sources

| | GitHub | ServiceNow Change | AppDynamics | CloudWatch |
|--|--------|------------------|-------------|------------|
| What changed | Exact code diff, line by line | Approval record only (no diff) | No change data | Deployment markers only |
| When it changed | Commit and deployment timestamps | Scheduled change window | No timing data | Approximate |
| Who changed it | Author, approvers, reviewers | Change manager name | No author data | No author data |
| Why it changed | PR description, linked issue | CAB justification | No reason data | No reason data |
| Rollback path | Revert PR, rerun previous deploy | Manual CAB re-approval | No rollback capability | No rollback capability |

GitHub wins on every dimension for change-correlated RCA. ServiceNow Change Management tells you that a change was planned; GitHub tells you exactly what changed, line by line.

---

## Key Concepts

| Term | What It Means |
|------|--------------|
| **Repository (Repo)** | A codebase under version control. In microservice architectures, there is typically one repo per service. |
| **Commit** | A snapshot of code changes with a unique SHA hash, author, timestamp, and message. The atomic unit of change. |
| **Branch** | A parallel line of development. Deployments always originate from a specific branch (usually `main` or `release/*`). |
| **Pull Request (PR)** | A proposed set of commits from one branch into another, with code review. Merging a PR to `main` typically triggers a deployment. |
| **Deployment** | A GitHub event recording that a specific SHA was deployed to a specific environment (production, staging). Created by CI/CD pipelines via the GitHub Deployments API. |
| **Deployment Status** | The outcome of a deployment: `success`, `failure`, `in_progress`, `queued`. Failed deployments are themselves a root cause signal. |
| **Release** | A named, tagged version of the software. Releases group multiple commits under a human-readable version number (v2.4.1). |
| **Workflow Run** | An execution of a GitHub Actions CI/CD pipeline. Contains test results, build logs, and deployment outcomes. |
| **SHA** | The unique 40-character hex identifier for a specific commit. Cross-reference SHA between GitHub deployments and AppDynamics/CloudWatch deployment markers. |
| **Code Search** | GitHub's full-text search across all files in a repository. Used to locate the code path responsible for a specific error class or exception. |

---

## MCP Server Overview

The **official GitHub MCP server** is published and maintained by GitHub under the `github` organization. It is production-ready and actively maintained. It exposes GitHub's full API surface — repositories, issues, pull requests, commits, deployments, releases, Actions workflows, and code search — as MCP tools.

---

## Official Links
- GitHub (official): https://github.com/github/github-mcp-server
- Docker Hub: https://hub.docker.com/r/ghcr.io/github/github-mcp-server
- GitHub Models integration: https://docs.github.com/en/copilot/using-github-copilot/using-claude

---

## Available Tools

### Repositories (Service Discovery)
| Tool | Purpose |
|------|---------|
| `search_repositories` | Find repositories by name, topic, or language — maps service names to repos |
| `get_file_contents` | Retrieve a specific file from a repo (e.g., deployment config, environment config) |
| `list_commits` | List commits on a branch with author, timestamp, and message — primary change timeline |
| `get_commit` | Get the full diff of a specific commit — see exactly what changed |

### Pull Requests (Change Review Record)
| Tool | Purpose |
|------|---------|
| `list_pull_requests` | List PRs filtered by state (open/closed/merged), author, base branch, or date range |
| `get_pull_request` | Full PR detail — title, description, author, reviewers, linked issues, merge timestamp |
| `get_pull_request_files` | The exact file diff for a PR — every line changed, added, or deleted |
| `get_pull_request_reviews` | Reviewer approval/rejection decisions — surface who approved a risky change |
| `list_pull_request_commits` | All commits included in a PR |

### Deployments (Change-Correlation Core)
| Tool | Purpose |
|------|---------|
| `list_deployments` | List all deployments for a repo, filterable by environment (`production`, `staging`) and SHA |
| `get_deployment` | Full deployment record: SHA deployed, environment, creator, timestamp, description |
| `list_deployment_statuses` | Status history for a deployment — `in_progress` → `success` or `failure` |

### Releases (Version Correlation)
| Tool | Purpose |
|------|---------|
| `list_releases` | All releases with tag name, publish date, and release notes |
| `get_release` | Full release detail including the diff from the previous release |
| `get_tag` | Resolve a tag name to a specific commit SHA |

### Issues (Known Risk Tracking)
| Tool | Purpose |
|------|---------|
| `list_issues` | List issues filtered by state, label, assignee, or date |
| `get_issue` | Full issue detail — useful for checking if a failure mode was a known/reported risk |
| `search_issues` | Full-text search across issue titles and bodies |
| `create_issue` | Create a new bug report or incident-linked issue |
| `add_issue_comment` | Add investigation findings or incident context to an existing issue |

### Actions / Workflows (CI/CD Outcomes)
| Tool | Purpose |
|------|---------|
| `list_workflow_runs` | List CI/CD pipeline executions — filter by branch, status (success/failure), and time |
| `get_workflow_run` | Full run detail including triggered commit, duration, and outcome |
| `list_workflow_run_jobs` | Individual job results within a workflow run — identify which test or build step failed |
| `download_workflow_run_logs` | Retrieve build/test logs — useful when a failed deployment is the root cause |

### Code Search (Stack Trace → Source)
| Tool | Purpose |
|------|---------|
| `search_code` | Full-text search across all files in all repos — map exception class names to source files |

---

## Prerequisites
- GitHub account with access to the target repositories
- Personal Access Token (PAT) or GitHub App with appropriate scopes
- Docker (recommended) or Go 1.21+ for building from source

---

## Authentication: Creating a GitHub Personal Access Token

### Fine-grained PAT (Recommended)

1. Navigate to **GitHub Settings → Developer settings → Personal access tokens → Fine-grained tokens**
2. Click **Generate new token**
3. Set expiration (90 days recommended; automate rotation)
4. Select **Repository access** → only the repos the agent needs
5. Set permissions:
   - **Contents**: Read (for commit diffs and file contents)
   - **Deployments**: Read (for deployment events)
   - **Issues**: Read + Write (for creating and commenting on issues)
   - **Pull requests**: Read
   - **Actions**: Read (for workflow run results)
   - **Metadata**: Read (required baseline)
6. Generate and copy the token

### GitHub App (Recommended for Production)

For production deployments, use a GitHub App instead of a PAT:
- Scoped to specific organizations and repositories
- Tokens rotate automatically every hour
- Audit trail shows actions taken by the app, not a user account

---

## Installation

### Docker (Recommended)
```bash
docker pull ghcr.io/github/github-mcp-server
docker run -e GITHUB_PERSONAL_ACCESS_TOKEN=ghp_xxx ghcr.io/github/github-mcp-server
```

### Build from Source
```bash
git clone https://github.com/github/github-mcp-server
cd github-mcp-server
go build -o github-mcp-server ./cmd/github-mcp-server
```

---

## Client Configuration

### Claude Desktop (Windows: `%APPDATA%\Claude\claude_desktop_config.json`)
```json
{
  "mcpServers": {
    "github": {
      "command": "docker",
      "args": [
        "run", "--rm", "-i",
        "-e", "GITHUB_PERSONAL_ACCESS_TOKEN",
        "ghcr.io/github/github-mcp-server"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_your_token_here"
      }
    }
  }
}
```

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "github": {
      "command": "docker",
      "args": [
        "run", "--rm", "-i",
        "-e", "GITHUB_PERSONAL_ACCESS_TOKEN",
        "ghcr.io/github/github-mcp-server"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_your_token_here"
      }
    }
  }
}
```

---

## Key AIOps Use Patterns

### Pattern 1 — Deploy-Correlated RCA (Primary Pattern)
```
Incident at 14:23 → checkout-service error rate spike

1. list_deployments(repo="checkout-service", environment="production")
   → Last deploy at 14:09, SHA: a3f7c21, by jane.doe

2. get_commit(sha="a3f7c21")
   → diff shows: config/db.yaml — max_connections changed 50 → 20

3. Root cause confirmed: connection pool reduction in 14:09 deploy
   Recommendation: revert a3f7c21 or hotfix max_connections back to 50
```

### Pattern 2 — Failed Deployment as Root Cause
```
CloudWatch: lambda error rate spike at 09:15

1. list_workflow_runs(repo="data-pipeline", branch="main", status="failure")
   → Workflow run failed at 09:12 — deployment step errored

2. get_workflow_run_jobs(run_id=...)
   → "deploy-lambda" job failed: permission denied on S3 bucket

Root cause: failed deployment left lambda with stale code
Action: re-trigger deployment after fixing IAM role
```

### Pattern 3 — Known Risk Check Before Escalation
```
Incident: auth-service returning 401 errors

1. search_issues(repo="auth-service", query="401 token validation")
   → Issue #847 opened 3 days ago: "JWT validation breaks when clock skew > 5s"
   → Status: Open, no fix merged yet

Root cause likely: known open issue, not a new regression
Recommendation: apply documented workaround from issue #847 comments
```

### Pattern 4 — Post-Incident Evidence Capture
```
After resolving incident:

1. create_issue(repo="checkout-service",
     title="[Post-Incident] Connection pool exhaustion — INC042315",
     body="Root cause: max_connections reduced in deploy a3f7c21...")

2. add_issue_comment(issue_number=...,
     body="Resolution: reverted to SHA f2a1b9c. Connection pool restored.")

3. Link GitHub issue to ServiceNow INC042315 for cross-system traceability
```

---

## Key Design Notes
- `list_deployments` is the agent's first query on any incident — always check for a recent production deployment before querying telemetry. Change events are the highest-signal, lowest-cost RCA path.
- `get_pull_request_files` returns the exact line-level diff — feed this to the agent's reasoning to identify what configuration or code change most plausibly caused the observed failure mode.
- Cross-reference deployment SHA with AppDynamics deployment markers (`appd_get_metric_data` with deployment event overlay) to confirm the exact timestamp correlation.
- When a deployment status shows `failure`, the root cause is the deployment failure itself — check `list_workflow_run_jobs` for the specific step that errored before querying any observability tooling.
- Code search (`search_code`) is most useful when Splunk or CloudWatch surfaces an exception class or error string — search for that string across repos to locate the source file and understand the code path.
