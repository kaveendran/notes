# 04 — MCP Servers: Extending Claude's Toolset

Parent: [[00_OVERVIEW]]

> **Core Insight**: MCP (Model Context Protocol) servers give Claude hands beyond the local filesystem. With the right MCP setup, Claude can query databases, manage GitHub issues, search the web, interact with APIs — all without you copy-pasting results into the conversation.

---

## What Is MCP?

Model Context Protocol is an open standard (Anthropic, 2024) for connecting AI models to external tools and data sources.

```
Claude ←→ MCP Client (Claude Code) ←→ MCP Server ←→ External System
                                         (local process)

The MCP server runs locally, acts as a bridge.
Claude calls tools; MCP server executes them against the real system.
```

**Why this matters**: Instead of:
```
You: "Here's the database schema: [paste 500 lines]"
Claude: [answers about the schema]
```

You get:
```
Claude: [calls mcp_postgres_query("SELECT * FROM information_schema.tables")]
Claude: [calls mcp_postgres_query("EXPLAIN ANALYZE SELECT ...")]
Claude: [directly reads live schema and query plans]
```

---

## Installing MCPs

```bash
# Add an MCP server to Claude Code
claude mcp add <name> -- <command> [args]

# Examples:
claude mcp add github -- npx -y @modelcontextprotocol/server-github
claude mcp add postgres -- npx -y @modelcontextprotocol/server-postgres postgresql://user:pass@localhost/mydb
claude mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem /path/to/project
claude mcp add brave -- npx -y @modelcontextprotocol/server-brave-search

# List configured MCPs
claude mcp list

# Remove an MCP
claude mcp remove <name>

# View MCP details
claude mcp get <name>
```

MCPs are stored in `~/.claude/settings.json`:
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_..."
      }
    }
  }
}
```

---

## Essential MCPs and When to Use Them

### GitHub MCP
```bash
claude mcp add github -- npx -y @modelcontextprotocol/server-github
# Requires: GITHUB_PERSONAL_ACCESS_TOKEN env var
```

**What it can do:**
- Create/read/close issues and PRs
- Search repositories
- Read file contents from any public repo
- Create/update files in repos
- Add PR comments

**Best for:**
- "Create a GitHub issue for each TODO in this file"
- "Read the README from that open-source library I want to use"
- "Comment on this PR with a code review"
- "Check if there are similar issues already filed"

---

### PostgreSQL MCP
```bash
claude mcp add postgres -- npx -y @modelcontextprotocol/server-postgres \
  postgresql://user:password@localhost:5432/mydb
```

**What it can do:**
- Execute SELECT queries
- Describe tables and schemas
- Explain query plans
- Read database structure

**Best for:**
- "Find why this query is slow — run EXPLAIN ANALYZE"
- "Show me all tables and their columns"
- "Find users who registered but never completed onboarding"
- "Generate a migration based on these schema changes"

**Safety**: The postgres MCP by default only allows read operations. For write access, use explicit per-session approval.

---

### Filesystem MCP
```bash
# Grants access to a specific directory (useful for worktrees, monorepos)
claude mcp add project-files -- npx -y @modelcontextprotocol/server-filesystem /projects/myapp
```

**When to use**: When your project spans multiple directories that aren't all under Claude Code's working directory. Usually not needed for standard projects.

---

### Brave Search MCP
```bash
# Requires Brave Search API key (free tier available)
BRAVE_API_KEY=BSA... claude mcp add brave -- npx -y @modelcontextprotocol/server-brave-search
```

**What it can do:**
- Web search with results returned to Claude

**Best for:**
- "What's the current stable version of [library]?"
- "Has this security vulnerability been patched?"
- "Find an example of [pattern] in a popular open-source project"
- Research tasks without leaving the session

---

### Atlassian MCP (Jira + Confluence)
Available in your setup via the pre-configured Claude AI integrations.

**What it can do:**
- Create/read/update Jira issues
- Search Jira with JQL
- Create/read Confluence pages
- Manage sprints and projects

**Best for:**
- "Create Jira tasks for the items in this TASKS.md file"
- "Update the Confluence architecture page with the new service diagram"
- "Find all open bugs assigned to me"

---

### Draw.io / Excalidraw MCPs
Available in your setup for diagram creation.

**Best for:**
- "Create a system architecture diagram for this microservices setup"
- "Generate a data flow diagram from this codebase"
- "Sketch the entity relationship diagram based on these models"

---

## MCP Security Model

MCPs run as local processes with the permissions you give them. Key principles:

```
Principle of least privilege:
  - Only connect MCPs to the data they need
  - Database MCP: read-only user (not root)
  - GitHub MCP: repo-scoped token (not org-admin)
  - Filesystem MCP: specific directory (not ~/)

Audit before installing:
  - MCP servers execute code on your machine
  - Check source: prefer official @modelcontextprotocol/* packages
  - Read the README and permissions required

Environment variables for secrets:
  - Never hardcode tokens in settings.json
  - Use env vars: "env": {"GITHUB_TOKEN": "$GITHUB_TOKEN"}
```

---

## Building a Custom MCP Server

When you need to connect Claude to a proprietary internal system:

```typescript
// Simple custom MCP server skeleton (TypeScript)
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { CallToolRequestSchema, ListToolsRequestSchema } from "@modelcontextprotocol/sdk/types.js";

const server = new Server({ name: "my-company-mcp", version: "1.0.0" });

// Define what tools are available
server.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [{
    name: "get_deployment_status",
    description: "Get the deployment status of a service in our internal system",
    inputSchema: {
      type: "object",
      properties: {
        service_name: { type: "string" }
      },
      required: ["service_name"]
    }
  }]
}));

// Implement tool calls
server.setRequestHandler(CallToolRequestSchema, async (request) => {
  if (request.params.name === "get_deployment_status") {
    const { service_name } = request.params.arguments as { service_name: string };
    // Call your internal API
    const status = await fetchInternalDeploymentStatus(service_name);
    return { content: [{ type: "text", text: JSON.stringify(status) }] };
  }
});

const transport = new StdioServerTransport();
await server.connect(transport);
```

```bash
# Register your custom MCP
claude mcp add internal-deployments -- node /path/to/my-company-mcp.js
```

---

## MCP Workflow Patterns

### Pattern 1: Research + Implement
```
Session: "Add rate limiting to the auth endpoints"
→ Claude calls brave_search("FastAPI rate limiting best practices 2025")
→ Reads up-to-date library options
→ Implements with the latest approach
→ No outdated training data problem
```

### Pattern 2: Database-Aware Migrations
```
Session: "Add search indexes to improve query performance"
→ Claude calls postgres_query("EXPLAIN ANALYZE SELECT * FROM users WHERE email = ?")
→ Sees actual query plan and costs
→ Identifies which columns need indexes
→ Writes targeted migration
→ Verifies with follow-up EXPLAIN ANALYZE
```

### Pattern 3: GitHub-Driven Development
```
Session: "Implement all the issues labeled 'backend' in this sprint"
→ Claude calls github_list_issues(labels=["backend"], milestone="Sprint 42")
→ Reads each issue description and acceptance criteria
→ Implements each one
→ Creates PR with issue reference
→ Adds implementation comment to each issue
```

---

## Gotchas / Traps

- **MCP servers must be running to work.** They're started automatically by Claude Code when configured. If an MCP fails to start, Claude silently loses those tools.
- **`npx -y` downloads the package on first use.** First run may be slow. Use `npm install -g` for packages you use daily.
- **Database MCP sends real queries.** Be careful with write access — Claude can modify your data.
- **GitHub MCP can create real issues/PRs.** Double-check what it's doing before approving actions against your repos.
- **Rate limits apply.** GitHub API, Brave Search, etc. all have rate limits. Large automations may hit them.

## Resources

- [MCP Official Documentation](https://modelcontextprotocol.io/)
- [MCP Server Registry](https://github.com/modelcontextprotocol/servers)
- [Building MCP Servers](https://modelcontextprotocol.io/docs/concepts/tools)
- [Claude Code MCP Guide](https://docs.anthropic.com/en/docs/claude-code/mcp)

→ Next: [[05_HOOKS_AND_AUTOMATION]]
