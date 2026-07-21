# Jira / Atlassian MCP Server

## What is Jira?

Jira (by Atlassian) is the world's most widely used **project tracking and issue management platform** for software development teams. It is where engineers, product managers, and QA teams plan work, track bugs, manage sprints, and coordinate releases.

While ServiceNow is the IT operations system of record (incidents, changes, CMDB), Jira is the **software engineering system of record** — the source of truth for what the development team is building, what's broken, and what's been shipped.

### The Atlassian Ecosystem

Jira doesn't exist alone — it's part of a tightly integrated suite:

| Product | What It Does |
|---------|-------------|
| **Jira Software** | Agile project tracking — issues, sprints, epics, backlogs, boards. The core product. |
| **Jira Service Management (JSM)** | IT helpdesk / service desk — like ServiceNow lite. Handles external and internal service requests with SLA tracking. Many orgs use both ServiceNow AND JSM. |
| **Confluence** | Team wiki and knowledge base. Where architecture docs, runbooks, meeting notes, and product specs live. Deeply linked to Jira issues. |
| **Compass** | Developer portal for tracking microservices, their health, owners, and dependencies. Newer product. |
| **Bitbucket** | Git hosting (Atlassian's GitHub equivalent). |
| **Jira Align** | Enterprise portfolio management — aligns multiple teams/programs to strategic goals. |

### Key Concepts

| Term | What It Means |
|------|--------------|
| **Issue** | The fundamental unit in Jira — could be a Bug, Story, Task, Epic, Sub-task, or custom type. Every issue has a key like `PROJ-1234`. |
| **Project** | A container for issues — usually maps to one product, service, or team. Has its own board, backlog, and workflows. |
| **Epic** | A large body of work that spans multiple sprints. Contains many Stories. |
| **Story** | A user-facing feature or requirement, usually sized to fit within one sprint. |
| **Bug** | A defect in existing functionality. |
| **Sprint** | A time-boxed iteration (usually 1-2 weeks) where a team commits to completing a set of issues from the backlog. |
| **Backlog** | The prioritized list of all unstarted work in a project. |
| **Board** | A Kanban or Scrum visual board showing issues in columns (To Do → In Progress → Done). |
| **Workflow** | The states an issue moves through and the transitions allowed (e.g., `Open → In Progress → In Review → Done`). |
| **JQL** (Jira Query Language) | Jira's query language for searching issues: `project = PROJ AND status = "In Progress" AND assignee = currentUser()` |
| **Worklog** | Time logged against an issue by a team member. Used for tracking actual vs estimated effort. |
| **SLA** | Service Level Agreement — tracked in Jira Service Management. Defines how quickly issues of a given priority must be responded to or resolved. |
| **Component** | A sub-category within a project (e.g., "auth", "payments", "frontend"). Issues are tagged with components for filtering. |
| **Version / Release** | A named release milestone. Issues are "fixed in" a version — used to generate release notes and track what's going out in a deployment. |
| **Confluence Page** | A Jira issue can be linked to Confluence documentation — runbooks, design docs, post-mortems. |

### Jira vs ServiceNow — Understanding the Boundary

This is a common source of confusion in enterprise environments:

| | Jira | ServiceNow |
|--|------|-----------|
| Primary user | Software engineers, PMs, QA | IT ops, support agents, change managers |
| Issue type | Feature, bug, task, story | Incident, change request, service request |
| Workflow focus | Build → ship software | Run → maintain IT services |
| Agile/scrum | Core feature | Add-on module |
| CMDB | Not present | Core feature |
| SLA tracking | In JSM only | Core ITSM feature |
| Typical trigger | Engineer finds a bug / PM writes a story | Monitoring alert fires / user submits a ticket |

**In many large enterprises (like Disney), both systems coexist:**
- ServiceNow handles the P1 incident during an outage
- Jira gets a bug filed for the engineering fix
- They're linked: the ServiceNow incident references the Jira ticket; the Jira ticket references the post-mortem Confluence page

### Why Jira Matters in an AIOps Context
An AI agent with Jira MCP access can:
- Automatically create bug tickets when errors are detected by monitoring systems
- Search existing issues to check if a bug has already been reported (deduplication)
- Transition issues through workflow states (e.g., mark as "In Progress" when an engineer starts working on it)
- Add work notes and comments with investigation findings from monitoring tools
- Create sprint stories for technical debt or infrastructure improvements identified post-incident
- Query sprint velocity and open issues to understand team capacity during an incident
- Link Jira bugs to Confluence runbooks and post-mortems for institutional knowledge capture

---

## MCP Server Overview
Two options: (1) the **official Atlassian Rovo MCP server** (remote, hosted, GA Feb 2026) for high-level AI-driven workflows, and (2) the **community sooperset/mcp-atlassian** (self-hosted Python, 72 tools) for full programmatic CRUD including sprints, worklogs, service desk, attachments, and SLAs. Jira Server/Data Center is only supported by the community server.

---

## Option 1 — Official: Atlassian Rovo MCP Server

### Official Links
- GitHub: https://github.com/atlassian/atlassian-mcp-server
- Support docs: https://support.atlassian.com/atlassian-rovo-mcp-server/docs/use-atlassian-rovo-mcp-server/
- GA announcement: https://www.atlassian.com/blog/announcements/atlassian-rovo-mcp-ga

### MCP Server URL
```
https://mcp.atlassian.com/v1/mcp
```
> The older SSE endpoint `https://mcp.atlassian.com/v1/sse` is deprecated and stops working after **30 June 2026**.

### Prerequisites
- Atlassian Cloud site with Jira, Confluence, and/or Compass
- Node.js v18+ and `npx` (only needed for clients without native HTTP transport)
- Modern browser for OAuth consent flow

### Available Tools
**Jira Cloud:** search & summarize issues, create issues, update issues, bulk create issues, create & link epics

**Confluence Cloud:** search pages (semantic via Rovo), summarize pages, create pages, update pages, bulk create pages

**Compass:** create service components, bulk import components, query service dependencies

**Cross-platform:** link Jira tickets to Confluence pages, fetch Confluence docs tied to Compass components

### Authentication

**OAuth 2.1 (default):** Browser-based 3LO consent flow. No credentials in config files. On first connection, browser redirects to Atlassian to authorize scopes.

**API Token (admin-enabled):** Create a scoped "Rovo MCP" API token at `https://id.atlassian.com/manage-profile/security/api-tokens`. Requires org admin to enable this option.

### Configuration

**Claude Desktop (`claude_desktop_config.json`):**
```json
{
  "mcpServers": {
    "atlassian-mcp-server": {
      "command": "npx",
      "args": ["mcp-remote", "https://mcp.atlassian.com/v1/mcp"]
    }
  }
}
```

**Claude Code CLI (one-time):**
```bash
claude mcp add --transport sse atlassian https://mcp.atlassian.com/v1/sse
```

**VS Code / Cursor (`mcp.json`):**
```json
{
  "servers": {
    "atlassian-mcp-server": {
      "url": "https://mcp.atlassian.com/v1/mcp",
      "type": "http"
    }
  }
}
```

---

## Option 2 — Community: sooperset/mcp-atlassian (Recommended for Full CRUD)

### Official Links
- GitHub: https://github.com/sooperset/mcp-atlassian
- PyPI: https://pypi.org/project/mcp-atlassian/
- Docker: `ghcr.io/sooperset/mcp-atlassian:latest`
- Tools reference: https://mcp-atlassian.soomiles.com/docs/tools-reference

### Prerequisites
- Python 3.10+ and `uv` package manager (recommended), OR Docker
- Atlassian Cloud API token OR Jira Server/DC v8.14+ / Confluence Server v6.0+ Personal Access Token

### Complete Tool List (72 tools)

#### Jira Issues (8)
| Tool | Purpose |
|------|---------|
| `jira_get_issue` | Retrieve full issue details by key |
| `jira_search` | JQL-based issue search with pagination |
| `jira_get_project_issues` | Fetch all issues from a project |
| `jira_create_issue` | Create a new issue |
| `jira_update_issue` | Modify fields on an existing issue |
| `jira_delete_issue` | Permanently delete an issue |
| `jira_batch_create_issues` | Bulk create multiple issues |
| `jira_batch_get_changelogs` | Retrieve change history in bulk |

#### Jira Fields & Search (2)
| Tool | Purpose |
|------|---------|
| `jira_search_fields` | Explore available fields and their keys |
| `jira_get_field_options` | Get valid values for a field |

#### Jira Comments & Transitions (4)
| Tool | Purpose |
|------|---------|
| `jira_add_comment` | Post a comment on an issue |
| `jira_edit_comment` | Modify an existing comment |
| `jira_get_transitions` | List available workflow transitions |
| `jira_transition_issue` | Move issue to a different status |

#### Jira Projects & Versions (5)
| Tool | Purpose |
|------|---------|
| `jira_get_all_projects` | List all accessible projects |
| `jira_get_project_versions` | List release versions for a project |
| `jira_get_project_components` | List components in a project |
| `jira_create_version` | Create a new release version |
| `jira_batch_create_versions` | Create multiple versions at once |

#### Jira Agile & Sprints (7)
| Tool | Purpose |
|------|---------|
| `jira_get_agile_boards` | List all agile boards |
| `jira_get_board_issues` | Fetch issues on a board |
| `jira_get_sprints_from_board` | List sprints on a board |
| `jira_get_sprint_issues` | Get all issues in a sprint |
| `jira_create_sprint` | Create a new sprint |
| `jira_update_sprint` | Rename, set dates, or close a sprint |
| `jira_add_issues_to_sprint` | Move issues into a sprint |

#### Jira Links & Epics (5)
| Tool | Purpose |
|------|---------|
| `jira_get_link_types` | List available issue link type names |
| `jira_link_to_epic` | Associate an issue with an epic |
| `jira_create_issue_link` | Create a typed link between two issues |
| `jira_create_remote_issue_link` | Link an issue to an external URL |
| `jira_remove_issue_link` | Remove a link between issues |

#### Jira Worklogs (2)
| Tool | Purpose |
|------|---------|
| `jira_get_worklog` | Retrieve time tracking entries for an issue |
| `jira_add_worklog` | Log work hours against an issue |

#### Jira Attachments (2)
| Tool | Purpose |
|------|---------|
| `jira_download_attachments` | Download file attachments from an issue |
| `jira_get_issue_images` | Extract embedded images from issue content |

#### Jira Users & Watchers (4)
| Tool | Purpose |
|------|---------|
| `jira_get_user_profile` | Retrieve a user's profile information |
| `jira_get_issue_watchers` | List all watchers on an issue |
| `jira_add_watcher` | Subscribe a user to an issue |
| `jira_remove_watcher` | Remove a watcher from an issue |

#### Jira Service Desk (3)
| Tool | Purpose |
|------|---------|
| `jira_get_service_desk_for_project` | Find the service desk for a project |
| `jira_get_service_desk_queues` | List queues in a service desk |
| `jira_get_queue_issues` | Retrieve issues in a service desk queue |

#### Jira Forms & Metrics (5)
| Tool | Purpose |
|------|---------|
| `jira_get_issue_proforma_forms` | Access forms attached to an issue |
| `jira_get_proforma_form_details` | Get form field specs |
| `jira_update_proforma_form_answers` | Submit form responses |
| `jira_get_issue_dates` | Retrieve created/updated/due dates |
| `jira_get_issue_sla` | Access SLA tracking data |

#### Jira Development Info (2)
| Tool | Purpose |
|------|---------|
| `jira_get_issue_development_info` | View linked commits and PRs |
| `jira_get_issues_development_info` | Bulk fetch development info |

#### Confluence Pages (9)
| Tool | Purpose |
|------|---------|
| `confluence_search` | Search content via CQL or free text |
| `confluence_get_page` | Retrieve full page content |
| `confluence_get_page_children` | List child/subpages |
| `confluence_get_page_history` | View version history |
| `confluence_create_page` | Publish a new page |
| `confluence_update_page` | Edit an existing page |
| `confluence_delete_page` | Remove a page |
| `confluence_move_page` | Reorganize page in space hierarchy |
| `confluence_get_page_diff` | Compare two versions of a page |

#### Confluence Comments (3)
| Tool | Purpose |
|------|---------|
| `confluence_get_comments` | Retrieve all comments on a page |
| `confluence_add_comment` | Post a new comment |
| `confluence_reply_to_comment` | Reply to an existing comment |

#### Confluence Labels (2)
| Tool | Purpose |
|------|---------|
| `confluence_get_labels` | View labels applied to a page |
| `confluence_add_label` | Apply a label to a page |

#### Confluence Users (1)
`confluence_search_user` — Find user accounts by name or email

#### Confluence Analytics (1)
`confluence_get_page_views` — Retrieve view count and engagement data

#### Confluence Attachments (7)
| Tool | Purpose |
|------|---------|
| `confluence_upload_attachment` | Upload a single file to a page |
| `confluence_upload_attachments` | Upload multiple files |
| `confluence_get_attachments` | List all attachments on a page |
| `confluence_download_attachment` | Download a specific attachment |
| `confluence_download_content_attachments` | Download all attachments at once |
| `confluence_delete_attachment` | Remove an attachment |
| `confluence_get_page_images` | Extract embedded images from page content |

---

## Authentication

### Jira/Confluence Cloud (API Token)
1. Go to: https://id.atlassian.com/manage-profile/security/api-tokens
2. Click "Create API token" — copy the value
3. Use your account email as username
4. Set `JIRA_URL` to `https://yoursite.atlassian.net`

### Jira/Confluence Server or Data Center (PAT)
1. Generate a Personal Access Token from your Jira/Confluence profile
2. Set `JIRA_PERSONAL_TOKEN` (no username needed)
3. Set `JIRA_URL` to your internal server URL (e.g., `https://jira.yourcompany.com`)

---

## Client Configuration

### Claude Desktop — Cloud with API Token (recommended quickstart)
```json
{
  "mcpServers": {
    "mcp-atlassian": {
      "command": "uvx",
      "args": ["mcp-atlassian"],
      "env": {
        "JIRA_URL": "https://yourcompany.atlassian.net",
        "JIRA_USERNAME": "you@yourcompany.com",
        "JIRA_API_TOKEN": "your_api_token_here",
        "CONFLUENCE_URL": "https://yourcompany.atlassian.net/wiki",
        "CONFLUENCE_USERNAME": "you@yourcompany.com",
        "CONFLUENCE_API_TOKEN": "your_api_token_here"
      }
    }
  }
}
```

### Claude Desktop — Jira Data Center with PAT
```json
{
  "mcpServers": {
    "mcp-atlassian": {
      "command": "uvx",
      "args": ["mcp-atlassian"],
      "env": {
        "JIRA_URL": "https://jira.yourcompany.com",
        "JIRA_PERSONAL_TOKEN": "your_personal_access_token",
        "CONFLUENCE_URL": "https://confluence.yourcompany.com",
        "CONFLUENCE_PERSONAL_TOKEN": "your_confluence_pat"
      }
    }
  }
}
```

### Docker
```bash
docker run -it --rm \
  -e JIRA_URL=https://yourcompany.atlassian.net \
  -e JIRA_USERNAME=you@yourcompany.com \
  -e JIRA_API_TOKEN=your_api_token \
  ghcr.io/sooperset/mcp-atlassian:latest
```

### Limit Exposed Tools (optional)
```json
"env": {
  "ENABLED_TOOLS": "jira_search,jira_get_issue,jira_create_issue,jira_transition_issue"
}
```

---

## Decision Guide
| Consideration | Official (Rovo MCP) | Community (sooperset) |
|---------------|--------------------|-----------------------|
| Hosting | Remote (Atlassian-managed) | Self-hosted |
| Tool depth | ~15 high-level tools | 72 full API tools |
| Jira Server/Data Center | Not supported | Supported (v8.14+) |
| Auth complexity | Low — OAuth browser flow | Medium — API token or PAT |
| Credentials in config | None | Yes — token in env vars |
| Sprint/agile tooling | No | Yes (7 tools) |
| Service desk | No | Yes (3 tools) |
| Attachments | No | Yes (9 tools) |
| SLA / worklog | No | Yes |
| Best for | Quick setup, cloud-only | Full CRUD, automation pipelines, agent harness |
