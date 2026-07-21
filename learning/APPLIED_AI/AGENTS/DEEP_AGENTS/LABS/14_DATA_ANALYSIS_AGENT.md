# Lab 14 — Use Case: Data Analysis Agent

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[13_DEEP_RESEARCH_AGENT]] | Next: [[15_CONTENT_BUILDER_AGENT]]

---

## What You'll Build

An agent that accepts any CSV file and produces:
- Exploratory data analysis (stats, distributions, correlations)
- A 6-panel visualization dashboard
- Finds in a formatted analysis report
- Optionally posts findings to Slack

All analysis code runs inside a sandbox. Credentials never enter the container.

---

## Why This Is a Good Deep Agents Use Case

Data analysis is perfect for the sandbox-as-tool pattern:
- Agent writes Python code (pandas, matplotlib, seaborn) inside the container
- Can install any package without affecting your environment
- Charts are generated as files, transferred out via `download_files`
- Slack credentials stay in your tool, not in the sandbox

This use case exercises: **backends (sandbox) + file transfer + custom tools (Slack) + runtime context**.

---

## Architecture

```
User uploads CSV
      ↓
Application: upload_files() → sandbox
      ↓
Agent invoked
      ↓
Agent: execute("import pandas as pd; df = pd.read_csv('/data/sales.csv'); ...")
      ↓
Agent: execute("matplotlib code → save charts to /output/charts/")
      ↓
Agent: writes analysis to /output/analysis.md
      ↓
Agent: calls post_to_slack(analysis + chart paths)
      ↓
post_to_slack tool: uploads /output/charts/ files to Slack
      ↓
Application: download_files(["/output/"]) → return to user
```

---

## Full Implementation

```python
import os
import asyncio
from slack_sdk import WebClient
from deepagents import create_deep_agent
from deepagents.sandboxes import ModalSandbox   # or LocalShellBackend for dev
from langgraph.checkpoint.memory import MemorySaver

# --- Sandbox Setup ---
# In dev, use LocalShellBackend (no sandbox infra needed)
from deepagents.backends import LocalShellBackend
sandbox = LocalShellBackend(root_dir="/tmp/analysis_workspace/")
# In production, replace with:
# sandbox = ModalSandbox(
#     image="python:3.11-slim",
#     setup_commands=["pip install pandas matplotlib seaborn scipy numpy"],
# )

# --- Slack Tool (credentials stay outside sandbox) ---
def post_to_slack(
    message: str,
    channel: str = "#data-insights",
    chart_paths: list[str] = None,
) -> str:
    """Post analysis results to Slack with optional chart attachments.
    
    Use this after completing analysis to share findings with the team.
    Uploads any chart files and posts the analysis message.
    """
    slack_token = os.environ["SLACK_BOT_TOKEN"]  # from app env, never sandbox
    client = WebClient(token=slack_token)
    
    # Upload charts if provided
    file_responses = []
    for chart_path in (chart_paths or []):
        if os.path.exists(chart_path):
            response = client.files_upload_v2(
                channels=channel,
                file=chart_path,
                filename=os.path.basename(chart_path),
            )
            file_responses.append(response["file"]["permalink"])
    
    # Post the message
    client.chat_postMessage(
        channel=channel,
        text=message,
        blocks=[{"type": "section", "text": {"type": "mrkdwn", "text": message}}],
    )
    
    return f"Posted to {channel}. Charts uploaded: {len(file_responses)}"

# --- Agent ---
agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[post_to_slack],
    backend=sandbox,
    checkpointer=MemorySaver(),   # for multi-turn follow-up questions
    system_prompt="""You are a data analyst agent. When given a CSV file:

    ANALYSIS PROCESS:
    1. Load and inspect the data first: shape, dtypes, nulls, basic stats
    2. Write and run Python code step-by-step (don't write one giant script)
    3. After each execute(), check the output before continuing
    4. Save all charts to /output/charts/  (matplotlib savefig)
    5. Write your analysis narrative to /output/analysis.md as you go
    
    VISUALIZATION REQUIREMENTS:
    Always produce a 6-panel dashboard:
    - Panel 1: Time series (if date column exists) or distribution of main metric
    - Panel 2: Bar chart of top category breakdowns
    - Panel 3: Heatmap of correlations
    - Panel 4: Box plots for outlier detection
    - Panel 5: Trend analysis
    - Panel 6: Summary metrics table as image
    
    Code conventions:
    - Always: plt.tight_layout(); plt.savefig('/output/charts/dashboard.png', dpi=150)
    - Use seaborn for styling: import seaborn as sns; sns.set_theme()
    - Handle missing values: df.fillna(df.median(numeric_only=True), inplace=True)
    
    When analysis is complete, call post_to_slack with:
    - A 3-bullet executive summary
    - 3 key findings with numbers
    - chart_paths=['/output/charts/dashboard.png']
    """,
)

# --- Application Code ---
async def run_analysis(csv_path: str, question: str, thread_id: str):
    """Upload CSV, run analysis, download outputs."""
    
    # 1. Upload the CSV to sandbox
    with open(csv_path, "rb") as f:
        csv_bytes = f.read()
    
    await sandbox.upload_files({"/data/sales.csv": csv_bytes})
    
    # 2. Run the agent
    result = agent.invoke(
        {
            "messages": [{
                "role": "user",
                "content": f"Analyze /data/sales.csv. {question}"
            }]
        },
        config={"configurable": {"thread_id": thread_id}}
    )
    
    # 3. Retrieve outputs
    output_files = await sandbox.download_files([
        "/output/charts/dashboard.png",
        "/output/analysis.md",
    ])
    
    return result, output_files

# Run
import asyncio
result, outputs = asyncio.run(run_analysis(
    csv_path="sales_data.csv",
    question="What are the top-performing products and regions? Any seasonal trends?",
    thread_id="analysis-session-001",
))

print("Analysis complete")
print("Files:", list(outputs.keys()))
```

---

## Sample CSV for Testing

```python
import pandas as pd
import numpy as np

# Generate sample sales data
np.random.seed(42)
n = 500

data = {
    "date": pd.date_range("2024-01-01", periods=n, freq="D").repeat(1)[:n],
    "product": np.random.choice(["Payments", "Billing", "Connect", "Radar"], n),
    "region": np.random.choice(["US", "EU", "APAC", "LATAM"], n),
    "revenue": np.random.lognormal(mean=10, sigma=1.5, size=n).round(2),
    "customers": np.random.randint(10, 500, n),
    "churn_rate": np.random.beta(2, 20, n).round(4),
}

df = pd.DataFrame(data)
df.to_csv("sales_data.csv", index=False)
print(df.head())
```

---

## Multi-Turn Analysis (Using Checkpointer)

With `checkpointer=MemorySaver()`, users can ask follow-up questions:

```python
# First message: initial analysis
result = agent.invoke(
    {"messages": [{"role": "user", "content": "Analyze sales_data.csv"}]},
    config={"configurable": {"thread_id": "session-001"}}
)

# Follow-up: agent remembers the data context
result2 = agent.invoke(
    {"messages": [{"role": "user", "content": "Focus on APAC region — what's driving churn there?"}]},
    config={"configurable": {"thread_id": "session-001"}}  # same thread
)

# Another follow-up
result3 = agent.invoke(
    {"messages": [{"role": "user", "content": "Create a forecast for the next 30 days using ARIMA"}]},
    config={"configurable": {"thread_id": "session-001"}}
)
```

---

## Error Handling Pattern for Code Execution

Agent-generated code will fail sometimes. Design the system prompt to handle this:

```python
system_prompt = """
When execute() returns an error:
1. Read the full error message carefully
2. Fix the specific error in the code
3. Re-run the corrected code
4. Do NOT apologize or explain the error at length — just fix it and continue
5. If the same error persists after 3 attempts, write what you tried to /output/debug.log
   and proceed with a simpler alternative approach
"""
```

---

## Exercise

Build the data analysis agent:

1. Generate the sample sales CSV (code above)
2. Run the agent with question: "What's the revenue trend by product? Which product has the highest growth?"
3. Verify the agent wrote Python code (visible in execute() tool calls)
4. Verify a chart was generated at `/output/charts/dashboard.png`
5. Add a follow-up question without re-uploading the CSV (multi-turn)

**Extension**: Add a second tool `save_to_database(table_name, data_json)` that inserts analysis results into a SQLite DB. Use runtime context to pass the DB path.

---

## Next

→ [[15_CONTENT_BUILDER_AGENT]] — Memory files, skills, subagents, and image generation working together
