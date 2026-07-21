# Microsoft Teams MCP Server

## What is Microsoft Teams?

Microsoft Teams is an enterprise collaboration and communication platform built into the Microsoft 365 ecosystem. Think of it as a single workplace hub that combines:

- **Chat** — persistent 1:1 and group messaging (like Slack)
- **Channels** — topic-based discussion threads within a "Team" (a workspace for a project or department)
- **Meetings & Video Calls** — scheduled and ad-hoc video conferencing (like Zoom, built in)
- **File Sharing** — each channel has a SharePoint folder behind it; files shared in chats live in OneDrive
- **Apps & Bots** — third-party integrations (Jira, ServiceNow, GitHub, etc.) embed directly into channels
- **Calls** — full PSTN phone system replacement (Teams Phone)

### Key Concepts You Need to Know

| Term | What It Means |
|------|--------------|
| **Tenant** | Your company's Microsoft 365 subscription — identified by a unique tenant ID (a UUID). All users, teams, and data live inside this boundary. |
| **Team** | A workspace (like a Slack workspace) — usually maps to a project, department, or squad. A team has channels, members, and settings. |
| **Channel** | A threaded topic area inside a Team. Standard channels are visible to all team members. Private channels restrict visibility. Shared channels can include external guests. |
| **Chat** | A direct conversation outside of a team/channel. Can be 1:1 or a group chat. |
| **Microsoft Graph API** | The unified REST API that powers Teams (and all of M365). When an MCP server says it uses "Graph API", it means it's calling `graph.microsoft.com` on your behalf. |
| **Entra ID (Azure AD)** | Microsoft's identity platform. All auth for Teams goes through here — OAuth apps are registered here, tokens come from here. |
| **M365 Copilot** | Microsoft's AI add-on SKU for Microsoft 365. Required for the official Work IQ MCP server. Separate from a standard M365 Business license. |

### Why Teams Matters in an Enterprise AIOps Context
Large enterprises (like Disney) use Teams as the primary human communication layer. An AI agent with Teams MCP access can:
- Post incident alerts to an ops channel the moment a monitoring system fires
- Create a war-room chat and add responders automatically
- Send status updates and resolution summaries without human copy-paste
- Search message history to understand if a similar incident happened before

---

## MCP Server Overview
The Microsoft Teams MCP server exposes Teams chat and channel operations to AI agents. Two options exist: the official Microsoft Work IQ server (preview, M365 Copilot license required) and the community `floriscornel/teams-mcp` (most practical for developer use, no Copilot license needed).

---

## Option 1 — Official: Microsoft Work IQ Teams MCP (Preview)

### Official Link
- Docs: https://learn.microsoft.com/en-us/microsoft-agent-365/mcp-server-reference/teams
- Catalog: https://learn.microsoft.com/en-us/microsoft-agent-365/tooling-servers-overview
- Remote endpoint: `https://agent365.svc.cloud.microsoft/agents/tenants/{tenant_id}/servers/mcp_TeamsServer`

### Prerequisites
- Microsoft 365 Copilot license
- Azure App Registration with `McpServers.Teams.All` permission
- Redirect URI: `http://localhost:8080/callback`

### Available Tools (23 tools)

#### Chat Tools (12)
| Tool | Purpose |
|------|---------|
| `mcp_graph_chat_createChat` | Create a new 1:1 or group chat |
| `mcp_graph_chat_getChat` | Retrieve chat metadata |
| `mcp_graph_chat_updateChat` | Update group chat topic |
| `mcp_graph_chat_deleteChat` | Soft-delete a chat |
| `mcp_graph_chat_listChats` | List chats for the caller |
| `mcp_graph_chat_addChatMember` | Add member to a chat |
| `mcp_graph_chat_listChatMembers` | List chat participants |
| `mcp_graph_chat_postMessage` | Post a message to a chat |
| `mcp_graph_chat_getChatMessage` | Retrieve a specific message |
| `mcp_graph_chat_listChatMessages` | List messages in a chat |
| `mcp_graph_chat_updateChatMessage` | Edit a chat message |
| `mcp_graph_chat_deleteChatMessage` | Soft-delete a chat message |

#### Channel & Team Tools (11)
| Tool | Purpose |
|------|---------|
| `mcp_graph_teams_listTeams` | List teams a user belongs to |
| `mcp_graph_teams_getTeam` | Get team properties |
| `mcp_graph_teams_listChannels` | List all channels in a team |
| `mcp_graph_teams_getChannel` | Get specific channel details |
| `mcp_graph_teams_createChannel` | Create a standard or shared channel |
| `mcp_graph_teams_createPrivateChannel` | Create a private channel |
| `mcp_graph_teams_updateChannel` | Update channel name/description |
| `mcp_graph_teams_listChannelMembers` | List channel members |
| `mcp_graph_teams_addChannelMember` | Add member to private/shared channel |
| `mcp_graph_teams_updateChannelMember` | Update member role |
| `mcp_graph_teams_listChannelMessages` | List channel messages |
| `mcp_graph_teams_postChannelMessage` | Post to a channel |
| `mcp_graph_teams_replyToChannelMessage` | Reply to a channel message thread |

### Configuration
```json
{
  "mcpServers": {
    "WorkIQ-TeamsServer": {
      "type": "http",
      "url": "https://agent365.svc.cloud.microsoft/agents/tenants/{YOUR_TENANT_ID}/servers/mcp_TeamsServer",
      "oauth": {
        "clientId": "{YOUR_APP_CLIENT_ID}",
        "callbackPort": 8080
      }
    }
  }
}
```

---

## Option 2 — Community: floriscornel/teams-mcp (Recommended)

### Official Link
- GitHub: https://github.com/floriscornel/teams-mcp
- npm: `@floriscornel/teams-mcp`

### Prerequisites
- Node.js 18+
- Microsoft 365 account
- Azure App Registration with delegated Graph API permissions

### Available Tools (26 tools)

| Category | Tools |
|----------|-------|
| Authentication | `auth_status` |
| Users | `get_current_user`, `get_user`, `search_users` |
| Teams & Channels | `list_teams`, `list_channels`, `get_channel_messages`, `get_channel_message_replies`, `send_channel_message`, `reply_to_channel_message`, `update_channel_message`, `delete_channel_message`, `list_team_members`, `search_users_for_mentions` |
| Chats | `list_chats`, `get_chat_messages`, `send_chat_message`, `create_chat`, `update_chat_message`, `delete_chat_message` |
| Media | `download_message_hosted_content`, `download_chat_hosted_content` |
| Search | `search_messages` (KQL), `get_my_mentions` |
| Files | `send_file_to_channel`, `send_file_to_chat` |

### Authentication Setup
```bash
# First-time authentication (opens device flow)
npx @floriscornel/teams-mcp@latest authenticate

# Read-only mode
npx @floriscornel/teams-mcp@latest authenticate --read-only

# Verify token
npx @floriscornel/teams-mcp@latest check
```
Tokens cached at `~/.teams-mcp-token-cache.json` and auto-refreshed.

### Required Graph API Permissions
```
User.Read, User.ReadBasic.All, Team.ReadBasic.All,
Channel.ReadBasic.All, ChannelMessage.Read.All, ChannelMessage.Send,
ChannelMessage.ReadWrite, Chat.ReadWrite, TeamMember.Read.All,
Files.ReadWrite.All
```

### Configuration (Claude Desktop / Claude Code)
```json
{
  "mcpServers": {
    "teams-mcp": {
      "command": "npx",
      "args": ["-y", "@floriscornel/teams-mcp@latest"]
    }
  }
}
```

For read-only mode add env: `"TEAMS_MCP_READ_ONLY": "true"`

---

## Decision Guide
| Scenario | Recommended |
|----------|------------|
| Enterprise with M365 Copilot license | Work IQ Teams (official, preview) |
| Developer / team use with full CRUD | floriscornel/teams-mcp |
| Automated posting to a specific channel | InditexTech/mcp-teams-server |
| Meeting scheduling only | alivnavc/Microsoft-Teams-Meetings-MCP-Server |
