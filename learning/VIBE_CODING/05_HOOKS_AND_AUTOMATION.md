# 05 — Hooks and Automation: Programmable AI Behavior

Parent: [[00_OVERVIEW]]

> **Core Insight**: Hooks let you intercept Claude Code events and run shell commands. They are the mechanism that makes Ralph Loop possible. They also enable automated behaviors like "run tests after every file edit" or "notify Slack when Claude finishes a task."

---

## What Are Hooks?

Hooks are shell commands that execute at specific Claude Code lifecycle events. They run outside Claude's awareness — you can use them to:

- **Pre-tool**: run before Claude calls a tool (validation, logging)
- **Post-tool**: run after Claude calls a tool (trigger side effects)
- **Stop**: run when Claude tries to end the session (the Ralph Loop mechanism)
- **Notification**: run when Claude sends a notification
- **Pre-compact**: run before context compaction

```json
// .claude/settings.json
{
  "hooks": {
    "Stop": [{
      "command": "bash /path/to/stop-hook.sh"
    }],
    "PostToolUse": [{
      "matcher": "Write",
      "command": "bash /path/to/run-tests.sh"
    }]
  }
}
```

---

## Hook Types Reference

### Stop Hook
Fires when Claude tries to exit the session.

```json
"Stop": [{
  "command": "bash ${CLAUDE_PLUGIN_ROOT}/hooks/stop-hook.sh"
}]
```

**Use cases:**
- Ralph Loop (re-inject prompt when Claude tries to exit)
- Required cleanup before session ends
- Notification when Claude finishes autonomous work

**How Ralph Loop's stop hook works:**
```bash
#!/bin/bash
# stop-hook.sh

STATE_FILE="${CLAUDE_PROJECT_ROOT}/.claude/.ralph-loop.local.md"

# Check if Ralph Loop is active
if [ ! -f "$STATE_FILE" ]; then
  exit 0  # No active loop, allow exit
fi

# Read the prompt from state file
PROMPT=$(grep "^PROMPT:" "$STATE_FILE" | cut -d: -f2-)
COMPLETION=$(grep "^COMPLETION_PROMISE:" "$STATE_FILE" | cut -d: -f2-)
ITERATIONS=$(grep "^ITERATION:" "$STATE_FILE" | cut -d: -f2-)

# Check for completion promise in recent output
if echo "$CLAUDE_OUTPUT" | grep -q "$COMPLETION"; then
  # Promise detected — remove state file and allow exit
  rm "$STATE_FILE"
  exit 0
fi

# Increment iteration count
# ... update state file ...

# Re-inject prompt (non-zero exit code causes Claude to receive it)
echo "$PROMPT"
exit 1  # Non-zero exit = block exit + inject this output as next prompt
```

---

### PreToolUse Hook
Fires before Claude calls a tool. Can block the tool call.

```json
"PreToolUse": [{
  "matcher": "Bash",
  "command": "bash ~/.claude/hooks/validate-bash.sh"
}]
```

**Environment variables available:**
- `$CLAUDE_TOOL_NAME` — name of the tool being called
- `$CLAUDE_TOOL_INPUT` — JSON of the tool's input parameters

**Example: Block dangerous commands**
```bash
#!/bin/bash
# validate-bash.sh — block destructive bash commands

COMMAND=$(echo "$CLAUDE_TOOL_INPUT" | python3 -c "import sys,json; print(json.load(sys.stdin)['command'])")

# Block patterns
if echo "$COMMAND" | grep -qE "rm -rf|DROP TABLE|git push --force|> /dev/null"; then
  echo "BLOCKED: Dangerous command detected: $COMMAND" >&2
  exit 1  # Non-zero exit blocks the tool call
fi

exit 0  # Allow
```

---

### PostToolUse Hook
Fires after Claude calls a tool. Cannot block but can trigger side effects.

```json
"PostToolUse": [{
  "matcher": "Write",
  "command": "bash ~/.claude/hooks/on-file-write.sh"
}]
```

**Example: Auto-run tests after file write**
```bash
#!/bin/bash
# on-file-write.sh

FILE=$(echo "$CLAUDE_TOOL_RESULT" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('file_path',''))")

# If a Python test file was modified, run it
if echo "$FILE" | grep -q "test_.*\.py$"; then
  pytest "$FILE" -v --no-header 2>&1
fi

# If a TypeScript file was modified, run the type checker
if echo "$FILE" | grep -q "\.ts$"; then
  npx tsc --noEmit 2>&1 | head -20
fi
```

---

### Notification Hook
Fires when Claude sends a notification (progress updates, warnings).

```json
"Notification": [{
  "command": "bash ~/.claude/hooks/notify.sh"
}]
```

**Example: Desktop notification when Ralph Loop finishes**
```bash
#!/bin/bash
# notify.sh — send Windows toast notification

MESSAGE=$(echo "$CLAUDE_NOTIFICATION" | python3 -c "import sys,json; print(json.load(sys.stdin)['message'])")

# Windows PowerShell notification
powershell -Command "
[Windows.UI.Notifications.ToastNotificationManager, Windows.UI.Notifications, ContentType=WindowsRuntime] | Out-Null
\$template = [Windows.UI.Notifications.ToastNotificationManager]::GetTemplateContent([Windows.UI.Notifications.ToastTemplateType]::ToastText01)
\$template.GetElementsByTagName('text').Item(0).InnerText = 'Claude Code: $MESSAGE'
\$notifier = [Windows.UI.Notifications.ToastNotificationManager]::CreateToastNotifier('Claude Code')
\$notifier.Show([Windows.UI.Notifications.ToastNotification]::new(\$template))
"
```

---

## Hook Environment Variables

| Variable | Available In | Content |
|----------|-------------|---------|
| `$CLAUDE_PROJECT_ROOT` | All | Absolute path to project |
| `$CLAUDE_PLUGIN_ROOT` | All | Plugin directory |
| `$CLAUDE_TOOL_NAME` | PreToolUse, PostToolUse | Tool being called |
| `$CLAUDE_TOOL_INPUT` | PreToolUse | JSON of tool input |
| `$CLAUDE_TOOL_RESULT` | PostToolUse | JSON of tool result |
| `$CLAUDE_NOTIFICATION` | Notification | JSON notification data |
| `$CLAUDE_OUTPUT` | Stop | Claude's final output text |

---

## Useful Hook Recipes

### Recipe 1: Commit After Every Successful Test Run
```bash
#!/bin/bash
# post-test-hook.sh
# Called after test suite runs — auto-commit if tests pass

TEST_RESULT="$CLAUDE_TOOL_RESULT"

if echo "$TEST_RESULT" | grep -q "passed"; then
  cd "$CLAUDE_PROJECT_ROOT"
  git add -A
  TIMESTAMP=$(date +"%Y-%m-%d %H:%M")
  git commit -m "wip: auto-commit after passing tests [$TIMESTAMP]" --no-verify
fi
```

### Recipe 2: Log All Claude Commands for Audit Trail
```bash
#!/bin/bash
# audit-log.sh
LOG_FILE="$CLAUDE_PROJECT_ROOT/.claude/audit.log"

echo "$(date -u +"%Y-%m-%dT%H:%M:%SZ") TOOL=$CLAUDE_TOOL_NAME INPUT=$CLAUDE_TOOL_INPUT" >> "$LOG_FILE"
```

### Recipe 3: Block Writes to Protected Files
```bash
#!/bin/bash
# protect-files.sh
PROTECTED=("config/production.yml" "secrets.env" ".env.production")

FILE=$(echo "$CLAUDE_TOOL_INPUT" | python3 -c "import sys,json; print(json.load(sys.stdin).get('file_path',''))")

for protected in "${PROTECTED[@]}"; do
  if [[ "$FILE" == *"$protected"* ]]; then
    echo "BLOCKED: $FILE is protected. Explicitly approve this change." >&2
    exit 1
  fi
done
exit 0
```

### Recipe 4: Auto-format After File Writes
```bash
#!/bin/bash
# auto-format.sh
FILE=$(echo "$CLAUDE_TOOL_RESULT" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('file_path',''))" 2>/dev/null)

if [ -z "$FILE" ]; then exit 0; fi

case "$FILE" in
  *.py)   ruff format "$FILE" 2>/dev/null ;;
  *.ts|*.tsx|*.js|*.jsx) npx prettier --write "$FILE" 2>/dev/null ;;
  *.go)   gofmt -w "$FILE" 2>/dev/null ;;
  *.rs)   rustfmt "$FILE" 2>/dev/null ;;
esac
```

---

## Configuring Hooks with `/update-config` Skill

The `/update-config` skill is the fastest way to add hooks:

```
"When Claude finishes a task, run the test suite automatically"
→ /update-config adds PostToolUse hook for Write tool

"Block Claude from touching production config files"
→ /update-config adds PreToolUse hook for Write/Edit with matcher

"After every session, notify me via Slack"
→ /update-config adds Notification hook with Slack webhook
```

---

## Hook Debugging

```bash
# Test your hook manually before installing
CLAUDE_TOOL_INPUT='{"command":"rm -rf /"}' bash ~/.claude/hooks/validate-bash.sh
echo "Exit code: $?"

# View hook logs if you add logging
tail -f "$CLAUDE_PROJECT_ROOT/.claude/audit.log"

# Disable a hook temporarily (comment it out in settings.json)
# Use /config to edit settings live
```

---

## The Update-Config Skill

For behavioral automation ("from now on, whenever X"), use the `/update-config` skill — it modifies `settings.json` directly. This is more reliable than trying to remember to enable things in each session.

```
Examples that need /update-config (not memory):
  "Always allow git commit"  → adds to permissions.allow
  "Run prettier after each write" → adds PostToolUse hook  
  "Block rm -rf" → adds to permissions.deny OR PreToolUse hook
  "Set model to Opus" → adds to env.ANTHROPIC_MODEL
```

---

## Gotchas / Traps

- **Hooks run synchronously.** A slow hook blocks Claude from proceeding. Keep hooks fast (<1s) or run async with `&`.
- **Hook exit code matters.** Non-zero exit in PreToolUse BLOCKS the tool. Non-zero in Stop REINJECTS output. Non-zero in PostToolUse is currently ignored.
- **Hooks can fail silently** if the script path is wrong or not executable. Test manually first.
- **Windows paths in hooks.** Use forward slashes or `$VARIABLE` notation. Mixing backslashes and bash causes failures.
- **Hook output goes to Claude's context** in some cases. Keep hook output minimal and structured.

## Resources

- [Claude Code Hooks Reference](https://docs.anthropic.com/en/docs/claude-code/hooks)
- [Ralph Loop stop-hook.sh source](https://github.com/anthropics/claude-code-plugins)

→ Next: [[06_MULTI_AGENT_WORKFLOWS]]
