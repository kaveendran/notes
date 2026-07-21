# Lab 11 — Sandboxes: Isolated Code Execution

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[10_HUMAN_IN_THE_LOOP]] | Next: [[12_STREAMING]]

---

## What You'll Build

A data analysis agent that can:
- Accept CSV files from the user
- Write and execute Python analysis code in isolation
- Generate matplotlib charts
- Return results — without ever touching your local Python environment or credentials

---

## Why This Matters

When your agent writes and runs code, you need isolation. Without a sandbox:
- Agent-generated code runs with YOUR permissions
- A bad prompt injection could `rm -rf`, exfiltrate files, make network requests
- Installed packages pollute your environment
- Bugs in generated code crash your application

**A sandbox is the answer**: the agent gets a full Linux container with Python, internet access, and filesystem — completely isolated from your host.

---

## The Two Patterns

```
Pattern A: Agent-in-Sandbox
  Agent lives INSIDE the sandbox
  → Pro: tight coupling, mirrors local dev
  → Con: API keys inside sandbox (can be exfiltrated)
  → Con: need to rebuild image on code changes
  
Pattern B: Sandbox-as-Tool (Recommended)
  Agent runs OUTSIDE, calls sandbox tools via provider API
  → Pro: API keys stay outside sandbox
  → Pro: update agent code without rebuilding images
  → Pro: cleaner state separation
  → Con: network latency on execute() calls
```

Deep Agents defaults to **Sandbox-as-Tool pattern**.

---

## Sandbox Backends Overview

| Provider | Best For | Notes |
|----------|----------|-------|
| Modal | Serverless workloads, GPU access | Fast cold start |
| Daytona | Full dev environments, git integration | Good for coding agents |
| Runloop | Persistent dev environments | Long-lived sandboxes |
| LangSmith | Quick setup, LangSmith customers | Private beta |
| AgentCore | AWS-native | Bedrock integration |

---

## Basic Setup: Modal Sandbox

```bash
pip install deepagents modal
modal token new  # authenticate
```

```python
from deepagents import create_deep_agent
from deepagents.sandboxes import ModalSandbox

sandbox = ModalSandbox(
    image="python:3.11-slim",           # base container image
    # install packages inside the sandbox
    setup_commands=["pip install pandas matplotlib seaborn scipy"],
)

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    backend=sandbox,
    system_prompt="""You are a data analysis agent.
    When given data files, write Python code to analyze them.
    Use matplotlib for visualizations.
    Save charts to /output/charts/ and analysis to /output/analysis.md""",
)
```

With a sandbox backend, the agent automatically gets an `execute()` tool:

```
execute("python analyze.py")         → runs in the sandbox container
execute("pip install statsmodels")   → installs in sandbox only
execute("ls /data/")                 → sandbox filesystem listing
```

---

## Uploading Files to the Sandbox

Use the file transfer API to seed the sandbox before running:

```python
# Application code: upload user's CSV before the agent runs
import asyncio

async def analyze_user_data(csv_path: str, user_question: str):
    # 1. Seed the sandbox with the user's file
    await sandbox.upload_files({
        "/data/sales.csv": open(csv_path, "rb").read()
    })
    
    # 2. Run the agent
    result = agent.invoke({
        "messages": [{
            "role": "user",
            "content": f"Analyze /data/sales.csv — {user_question}"
        }]
    })
    
    # 3. Retrieve outputs after execution
    chart_bytes = await sandbox.download_files(["/output/charts/revenue.png"])
    
    return result, chart_bytes
```

---

## Sandbox Lifecycle

### Thread-Scoped (Default)
Each conversation thread gets its own fresh sandbox:

```
Thread 1: New sandbox created → fresh Python environment
Thread 2: New sandbox created → completely separate
Thread 1 (follow-up): Reuses Thread 1's sandbox → packages/files still there
Thread 1 expires (TTL or cleanup): Sandbox destroyed
```

Best for: most use cases. Each user gets a clean environment.

```python
sandbox = ModalSandbox(
    image="python:3.11-slim",
    lifecycle="thread",  # default
    ttl_seconds=3600,    # destroy after 1 hour of inactivity
)
```

### Assistant-Scoped
All threads share one persistent sandbox:

```python
sandbox = ModalSandbox(
    image="python:3.11-slim",
    lifecycle="assistant",  # shared across all threads
    # Files, installed packages, cloned repos persist
)
```

Best for: expensive setup (GPU models, large datasets, complex installs) that should persist across users.

---

## Critical Security: NEVER Put Secrets in Sandboxes

```python
# WRONG — agent can read and exfiltrate this
sandbox = ModalSandbox(
    image="python:3.11-slim",
    env_vars={
        "OPENAI_API_KEY": "sk-...",    # ← DANGER: agent can print this
        "DATABASE_URL": "postgres://...",  # ← DANGER
    }
)

# RIGHT — secrets stay in tools outside the sandbox
def query_database(sql: str) -> str:
    """Execute a SQL query against the company database."""
    # Database credentials are in THIS function's scope
    # in your application's environment — not in the sandbox
    conn = psycopg2.connect(os.environ["DATABASE_URL"])
    cursor = conn.cursor()
    cursor.execute(sql)
    return str(cursor.fetchall())

# Agent calls this tool; the tool handles auth externally
agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[query_database],  # auth in tool, not in sandbox
    backend=sandbox,
)
```

**The rule**: Sandbox is for compute. Authentication happens in tools outside the sandbox.

---

## If You Must Inject Secrets (Last Resort)

Only if absolutely unavoidable:

```python
# Mitigations when secrets MUST be in the sandbox:
sandbox = ModalSandbox(
    image="python:3.11-slim",
    env_vars={"DB_TOKEN": limited_scope_token},
    network_access=False,    # block outbound network (prevents exfiltration)
)

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    backend=sandbox,
    interrupt_on={...},  # HITL on ALL execute() calls
)
```

Still risky — prefer the external tool pattern above.

---

## Output Handling: Auto-Saved Large Outputs

When `execute()` returns very large output (stdout > threshold), the harness automatically saves it to a file instead of loading into context:

```
execute("python generate_report.py")
→ Output is 50,000 characters
→ Auto-saved to /execution_output/run_abc123.txt
→ Agent sees: "Output saved to /execution_output/run_abc123.txt"
→ Agent reads the file when needed
```

This prevents context overflow from large code outputs.

---

## Custom Sandbox: Implement BackendProtocol

If you need a sandbox provider not on the supported list:

```python
from deepagents.backends import BackendProtocol

class MyCustomSandbox(BackendProtocol):
    """Custom sandbox using our internal container platform."""
    
    async def execute(self, command: str, **kwargs) -> str:
        """Run command in isolated container, return stdout."""
        # Your container platform API
        result = await self.container_client.run(
            command=command,
            container_id=self.container_id,
        )
        return result.stdout
    
    # BackendProtocol builds ls, read, write, glob, grep
    # on top of execute() — you only implement execute()
```

---

## Exercise

Build the data analysis agent:

1. Set up a Modal (or mock LocalShellBackend for dev) sandbox
2. Create sample CSV data: 90 days of sales by product and region
3. Ask the agent: "Analyze sales trends, identify top performers, create a 6-panel dashboard"
4. Upload the CSV via `upload_files` before invoke
5. Download the generated chart via `download_files` after invoke
6. Verify the chart exists and the analysis is in the message history

**You know you got it right when**: Python code was written and executed inside the sandbox, charts were generated, and your host environment has zero new packages installed.

---

## Next

→ [[12_STREAMING]] — Watch your agent's work in real time: token streaming, tool call visibility, subagent progress tracking
