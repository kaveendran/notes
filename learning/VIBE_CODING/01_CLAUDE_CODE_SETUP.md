# 01 — Claude Code Setup: Configuration for Serious Engineering

Parent: [[00_OVERVIEW]]

> **Core Insight**: Claude Code's default configuration is conservative — it asks permission for everything. Mastery means configuring it precisely for your workflow so friction is zero on routine operations and explicit on risky ones.

---

## Installation

```bash
# Requires Node.js 18+
npm install -g @anthropic-ai/claude-code

# Verify
claude --version

# First run (sets up API key)
claude

# Or set key in environment
export ANTHROPIC_API_KEY="sk-ant-..."
```

**IDE Extensions:**
- VS Code: search "Claude Code" in extensions marketplace
- JetBrains: available in plugin marketplace

---

## The Settings Hierarchy

Claude Code has three settings layers (each can override the previous):

```
~/.claude/settings.json          ← User-level (all projects)
<project>/.claude/settings.json  ← Project-level (shared via git)
<project>/.claude/settings.local.json  ← Local (gitignored, personal)
```

```json
// Example ~/.claude/settings.json
{
  "permissions": {
    "allow": [
      "Bash(git log:*)",
      "Bash(git status:*)",
      "Bash(git diff:*)",
      "Bash(npm run *:*)",
      "Bash(python *:*)",
      "Bash(pytest:*)"
    ],
    "deny": [
      "Bash(rm -rf:*)",
      "Bash(git push --force:*)"
    ]
  },
  "env": {
    "ANTHROPIC_MODEL": "claude-opus-4-7",
    "MAX_THINKING_TOKENS": "10000"
  }
}
```

---

## Permission Modes

When you run `claude`, you choose a permission mode:

```
1. Default (recommended): Ask for most tool calls
2. Auto-approve:          --dangerously-skip-permissions
3. Plan mode:             /plan before executing
```

**For development workflows:**
```bash
# Standard development — asks for non-read operations
claude

# Trusted project where you want maximum autonomy
claude --dangerously-skip-permissions

# Review what would happen before it does
claude
> /plan "Refactor the auth module"
```

**Best practice**: Use default mode with a good `allow` list rather than skipping all permissions. This gives you speed without losing the safety net.

---

## The Allow List Strategy

Build your allow list over time. Start minimal, add as friction becomes painful:

```json
{
  "permissions": {
    "allow": [
      // Always safe: read operations
      "Read(*)",
      "Glob(*)",
      "Grep(*)",
      
      // Safe git operations
      "Bash(git log:*)",
      "Bash(git status:*)", 
      "Bash(git diff:*)",
      "Bash(git add:*)",
      "Bash(git commit:*)",
      
      // Project-specific test runner
      "Bash(npm test:*)",
      "Bash(npm run build:*)",
      "Bash(pytest:*)",
      "Bash(go test:*)",
      
      // Package managers (read, not publish)
      "Bash(npm install:*)",
      "Bash(pip install:*)"
    ],
    "deny": [
      // Never auto-approve destructive operations
      "Bash(rm -rf:*)",
      "Bash(git push --force:*)",
      "Bash(DROP TABLE:*)"
    ]
  }
}
```

---

## Model Selection

```json
// In settings.json or settings.local.json
{
  "env": {
    "ANTHROPIC_MODEL": "claude-opus-4-7"    // Most capable, slowest
    // "ANTHROPIC_MODEL": "claude-sonnet-4-6"  // Balanced (default)
    // "ANTHROPIC_MODEL": "claude-haiku-4-5-20251001"  // Fast, cheap
  }
}
```

**When to use which model:**
| Task | Model |
|------|-------|
| Complex architecture, reasoning | Opus |
| Daily development work | Sonnet (default) |
| Simple edits, quick lookups | Haiku |
| Ralph Loop (long autonomous work) | Opus — worth the cost |

**Fast mode** (`/fast`): Uses Opus with faster output. Toggle for intensive sessions.

---

## Keyboard Shortcuts (Claude Code Desktop)

| Shortcut | Action |
|----------|--------|
| `Enter` | Send message |
| `Shift+Enter` | Newline in message |
| `Ctrl+C` | Cancel current operation |
| `Ctrl+Z` | Undo last action (where applicable) |
| `↑` | Navigate to previous message |
| `Tab` | Autocomplete file paths |
| `Ctrl+R` | Restore context after compaction |
| `Esc` | Exit plan mode without executing |

**In-conversation commands:**
```
/clear          — clear conversation context
/compact        — manually compact context
/plan           — enter plan mode (preview before execute)
/fast           — toggle fast mode (Opus with faster output)
/config         — view/edit settings
/review         — review current PR
/init           — initialize CLAUDE.md for project
/help           — full command reference
```

---

## MCP Server Quick Setup

MCP (Model Context Protocol) servers extend Claude Code with tools. Install with:

```bash
# GitHub MCP — manage PRs, issues, repos
claude mcp add github -- npx -y @modelcontextprotocol/server-github

# Filesystem MCP — extended file operations
claude mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem /path/to/project

# PostgreSQL — database introspection and queries
claude mcp add postgres -- npx -y @modelcontextprotocol/server-postgres postgresql://user:pass@localhost/db

# Brave Search — web search in context
claude mcp add brave-search -- npx -y @modelcontextprotocol/server-brave-search

# Check configured MCPs
claude mcp list
```

Detailed MCP setup: [[04_MCP_SERVERS]]

---

## Project Initialization

When starting a new project with Claude Code:

```bash
# 1. Navigate to project
cd my-project

# 2. Initialize CLAUDE.md (auto-generates from codebase)
claude
> /init

# 3. Review and customize the generated CLAUDE.md
# Add: architecture decisions, tech stack, conventions, anti-patterns

# 4. Create project settings
mkdir -p .claude
touch .claude/settings.json   # shared team settings
touch .claude/settings.local.json  # personal settings (gitignore this)
```

---

## The `.claude/` Directory Structure

```
project/
├── .claude/
│   ├── settings.json          ← shared with team (commit this)
│   ├── settings.local.json    ← personal, gitignored
│   ├── .ralph-loop.local.md   ← Ralph loop state (auto-created)
│   └── commands/              ← custom slash commands
│       ├── deploy.md
│       └── audit.md
└── CLAUDE.md                  ← project context for Claude
```

---

## Slash Command Creation

Create custom commands for your project:

```bash
# Create a custom deploy command
mkdir -p .claude/commands
```

```markdown
<!-- .claude/commands/deploy.md -->
---
description: "Deploy to staging environment"
allowed-tools: ["Bash(npm run build:*)", "Bash(docker:*)", "Bash(kubectl:*)", "Read(*)"]
---

# Deploy to Staging

1. Run `npm run build` and verify it succeeds
2. Run the test suite — abort if any tests fail
3. Build Docker image with tag `staging-$(git rev-parse --short HEAD)`
4. Push to container registry
5. Apply Kubernetes manifests in `k8s/staging/`
6. Monitor rollout with `kubectl rollout status`
7. Report deployment URL when complete
```

Now `/deploy` is available in your project.

---

## Cost Management

```bash
# Check current session usage
# (shown in Claude Code UI at bottom of screen)

# Reduce cost without sacrificing quality:

# 1. Use prompt caching — structure prompts so stable parts come first
# 2. Use /compact when context gets large
# 3. Use Haiku for read-only research tasks
# 4. Set MAX_THINKING_TOKENS to control reasoning depth
{
  "env": {
    "MAX_THINKING_TOKENS": "5000"   // default: 8000
  }
}
```

---

## Gotchas / Traps

- **Context window fills up silently.** Claude will auto-compact, but may lose important context. Regularly use `/clear` for new tasks.
- **`settings.local.json` is NOT gitignored by default.** Add it to `.gitignore` yourself or your API key / personal settings could be committed.
- **MCP servers run as local processes.** They have access to whatever permissions you give them. Audit MCP server source code before using with sensitive projects.
- **On Windows: Git Bash path for hooks.** See [[03_RALPH_LOOP_MASTERY]] for the Ralph Loop Windows fix.
- **Model setting in `env` only works in some contexts.** Prefer using the `/fast` toggle or model selector in the UI.

## Resources

- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code/overview)
- [Claude Code Settings Reference](https://docs.anthropic.com/en/docs/claude-code/settings)
- [Claude Code Permissions Guide](https://docs.anthropic.com/en/docs/claude-code/security)

→ Next: [[02_CONTEXT_ENGINEERING]] — making every session start with maximum context
