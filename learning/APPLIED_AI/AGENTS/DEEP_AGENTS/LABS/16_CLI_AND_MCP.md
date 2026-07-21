# Lab 16 — CLI, MCP Tools, Configuration

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[15_CONTENT_BUILDER_AGENT]] | Next: [[17_PRODUCTION_DEPLOY]]

---

## What You'll Build

A configured Deep Agents CLI environment with:
- Default model set to your preferred provider
- MCP servers for database and filesystem access
- Per-project AGENTS.md and skills
- LangSmith tracing enabled

---

## What the CLI Is

The Deep Agents CLI (`deepagents`) is the same SDK you've been using programmatically, packaged as a terminal tool. It's a complete coding agent with:

```
Built-in tools (same as SDK):
  File operations: read, write, edit (with approval prompts)
  Shell execution: run commands (requires approval or allow-list)
  Web search: Tavily if configured
  HTTP requests: call any API
  Task planning: write_todos
  Memory: AGENTS.md files per project
  Skills: /path/to/skills/ directories
  MCP tools: any MCP server
  LangSmith tracing: if LANGSMITH_API_KEY set
```

---

## Installation

```bash
# Install the CLI
uv tool install deepagents-cli

# Or run directly without installing
uvx deepagents-cli

# Verify
deepagents --version
```

---

## Quick Setup

```bash
# Set up API keys globally
mkdir -p ~/.deepagents
cat > ~/.deepagents/.env << 'EOF'
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...
TAVILY_API_KEY=tvly-...
LANGSMITH_API_KEY=...
LANGSMITH_TRACING=true
EOF
```

---

## Configuration: `~/.deepagents/config.toml`

```toml
# ~/.deepagents/config.toml

[models]
# What /model command saves to
default = "anthropic:claude-sonnet-4-6"

[models.providers.anthropic]
api_key_env = "ANTHROPIC_API_KEY"

[models.providers.openai]
api_key_env = "OPENAI_API_KEY"

[models.providers.groq]
api_key_env = "GROQ_API_KEY"
class_path = "langchain_groq:ChatGroq"
# Requires: uv tool install 'deepagents-cli[groq]'

# Per-model parameter overrides
[models.providers.anthropic.params]
max_retries = 6

# Custom provider using any LangChain BaseChatModel subclass
[models.providers.my_local_llm]
class_path = "langchain_ollama:ChatOllama"
params = {model = "llama3.2"}

[themes]
# active theme
default = "langchain-dark"

[update]
auto_update = true
```

---

## Slash Commands Reference

```
/model                    List available models
/model gpt-5.4            Switch to specific model
/model                    Interactive model picker (shows installed providers)

/remember "..."           Save something to AGENTS.md memory

/skill /path/to/skills/   Load a skills directory for this session

/tokens                   Show current context window usage

/threads                  List recent conversation threads

/theme                    Interactive theme picker

/update                   Check for CLI updates

! ls -la                  Run a shell command (! prefix)
```

---

## MCP Tools: Extending the CLI

MCP (Model Context Protocol) servers provide additional tools to the agent without modifying the CLI itself. The agent treats MCP tools exactly like built-in tools.

### Example: Database MCP Server

```json
// .mcp.json in project root
{
  "mcpServers": {
    "sqlite-db": {
      "command": "uvx",
      "args": ["mcp-server-sqlite", "--db-path", "./research.db"]
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "./workspace"]
    },
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_TOKEN}"
      }
    }
  }
}
```

### MCP Auto-Discovery Order (Precedence)

```
~/.deepagents/.mcp.json          ← always loaded, lowest priority
<project>/.deepagents/.mcp.json  ← project subdirectory
<project>/.mcp.json              ← project root, highest priority
```

### MCP Security Model

```
stdio servers at user level (~/.deepagents/):  → always trusted
stdio servers at project level:                → prompted on first use
                                               → fingerprint stored after approval
                                               → use --trust-project-mcp to skip
SSE/HTTP servers (any level):                  → always trusted
```

```bash
# Skip approval prompts for project MCP servers (CI/scripts)
deepagents --trust-project-mcp

# Disable ALL MCP servers
deepagents --no-mcp

# Override MCP config location
deepagents --mcp-config /custom/path/.mcp.json
```

---

## Project AGENTS.md

The CLI looks for AGENTS.md in two places:
1. `~/.deepagents/AGENTS.md` — global memory, loaded in all projects
2. `./AGENTS.md` — project-level, loaded when CLI starts in that directory

Both are loaded, with project AGENTS.md taking precedence for conflicts.

```markdown
# ~/.deepagents/AGENTS.md — Global Preferences
I prefer concise responses over long explanations.
When writing code, always use type annotations.
My preferred shell is zsh on macOS.

# ./AGENTS.md — Project-Level (example for the content project)
This is the market intelligence research project.
Research database: ./research.db (SQLite via MCP)
Output directory: ./output/
Current focus: fintech and payments infrastructure
```

---

## Non-Interactive Mode (Scripts & CI)

```bash
# Single task, no UI
deepagents -n "Analyze the sales data in ./data/sales.csv and output a summary to ./output/summary.md"

# Pipe input
echo "What are the key risks in this contract?" | cat contract.txt - | deepagents

# Allow specific shell commands without prompting
deepagents --shell-allow-list "git,npm,python" -n "Run tests and fix any failures"
```

---

## Hooks: React to CLI Events

```json
// ~/.deepagents/hooks.json
{
  "hooks": [
    {
      "event": "task.complete",
      "command": "notify-send 'Deep Agent' 'Task completed'"
    },
    {
      "event": "permission.request",
      "command": "logger -t deepagents '${tool_name} requested permission'"
    },
    {
      "event": "session.end",
      "command": "/usr/local/bin/backup-agent-output.sh"
    }
  ]
}
```

Available events:
- `session.start` / `session.end`
- `user.prompt` — fires on every user message
- `input.required` — agent waiting for user input
- `permission.request` — tool needs approval
- `tool.error` — tool call failed
- `task.complete` — todo item marked complete
- `context.compact` — context was compressed

Hooks receive JSON payload on stdin. They run fire-and-forget (5-second timeout).

---

## Multiple Model Profiles

```toml
[models.providers.anthropic]
api_key_env = "ANTHROPIC_API_KEY"
params = {max_retries = 6}

# Custom profile: faster/cheaper for quick tasks
[models.profiles.fast]
model = "anthropic:claude-haiku-4-5-20251001"
params = {max_retries = 3}

# Custom profile: maximum capability
[models.profiles.deep]
model = "anthropic:claude-opus-4-6"
params = {max_retries = 10, timeout = 300}
```

Switch in session:
```
/model fast       → uses claude-haiku-4-5-20251001
/model deep       → uses claude-opus-4-6
```

---

## LangSmith Tracing

```bash
# .env
LANGSMITH_API_KEY=...
LANGSMITH_TRACING=true
LANGSMITH_PROJECT=market-intelligence-agent
```

Or per-session override:
```bash
DEEPAGENTS_CLI_LANGSMITH_PROJECT=my-debug-session deepagents
```

Traces appear in LangSmith UI with full tool call history, token counts, subagent spans.

---

## Exercise

1. Install the CLI and configure your `~/.deepagents/config.toml` with at least 2 providers
2. Create a `.mcp.json` for your project directory with a filesystem MCP server
3. Create a project `AGENTS.md` describing your current work context
4. Run: `deepagents` in your project directory, ask it to list files and summarize the project
5. Verify MCP tools loaded: look for "✓ Loaded N MCP tools" at startup

---

## Next

→ [[17_PRODUCTION_DEPLOY]] — Deploy to LangSmith, multi-tenancy, rate limiting, observability at scale
