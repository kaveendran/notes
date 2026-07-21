# Lab 10 — Human-in-the-Loop: Interrupt & Resume

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[09_PERMISSIONS]] | Next: [[11_SANDBOXES]]

---

## What You'll Build

A market intelligence agent that:
- Runs autonomously for research and writing
- Pauses before sending any Slack message for your review
- Allows you to approve, edit the message, or cancel
- Handles batched approvals when multiple tools queue simultaneously

---

## Why This Matters

Fully autonomous agents are great for read-only tasks. But real workflows include side effects:
- Posting reports to Slack or Teams
- Sending emails to clients
- Creating Jira tickets
- Writing to production databases

For these, you want the agent to plan and draft autonomously but require human sign-off before executing. This is the **progressive trust model**: tight oversight for new agents, expanding autonomy as you build confidence.

---

## The Interrupt-Resume Flow

```
Agent runs autonomously
    ↓
Agent calls post_to_slack("Here's the Stripe analysis...")
    ↓
Harness: sees interrupt_on=True for this tool
    ↓
Execution pauses — returns control to your code
    ↓
result.interrupts = [ActionRequest(tool="post_to_slack", args={...})]
    ↓
Your code shows the pending action to the user
    ↓
User decides: Approve / Edit args / Reject
    ↓
agent.invoke(Command(resume={"decisions": [{...}]}))
    ↓
Execution resumes from exact pause point
```

The agent's state is checkpointed at the interrupt point. It can wait indefinitely (hours, days) for human input without losing any context.

---

## Required: Checkpointer

Human-in-the-loop REQUIRES a checkpointer. Without it, the agent can't resume after being interrupted.

```python
from langgraph.checkpoint.memory import MemorySaver

# For development
checkpointer = MemorySaver()

# For production: use Postgres or Redis checkpointer
# from langgraph.checkpoint.postgres import PostgresSaver
# checkpointer = PostgresSaver(conn_string="postgresql://...")

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[web_search, post_to_slack],
    checkpointer=checkpointer,  # required for HITL
)
```

---

## Configuring Interrupt Behavior Per Tool

```python
from deepagents import create_deep_agent
from deepagents.human_in_the_loop import InterruptOnConfig

def post_to_slack(message: str, channel: str = "#research") -> str:
    """Post a research report to Slack."""
    # ... actual Slack SDK call
    return "Posted"

def send_email(to: str, subject: str, body: str) -> str:
    """Send email to client."""
    # ... email implementation
    return "Sent"

def web_search(query: str) -> str:
    """Search the web."""
    # ... search implementation
    return "..."

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[web_search, post_to_slack, send_email],
    interrupt_on={
        # Pause before any Slack post — all decision types allowed
        post_to_slack: True,
        
        # Email: only allow editing args (can't just approve as-is)
        # Human MUST review and edit the email before it sends
        send_email: InterruptOnConfig(
            allowed_decisions=["edit", "reject"],  # no "approve"
        ),
        
        # Web search: no interrupt (runs autonomously)
        web_search: False,
    },
    checkpointer=MemorySaver(),
)
```

---

## Handling the Interrupt: Your Application Code

```python
from langgraph.types import Command

# Thread ID must be consistent to maintain state across interrupts
thread_config = {"configurable": {"thread_id": "thread-user-123"}}

# 1. Start the agent
result = agent.invoke(
    {"messages": [{"role": "user", "content": "Research Stripe and post summary to Slack"}]},
    config=thread_config,
)

# 2. Check if an interrupt occurred
while result.interrupts:
    # Get pending approvals
    pending = result.interrupts
    
    for action_request in pending:
        tool_name = action_request.action   # "post_to_slack"
        tool_args = action_request.args     # {"message": "...", "channel": "#research"}
        
        print(f"\n[APPROVAL REQUIRED] {tool_name}")
        print(f"Args: {tool_args}")
        
        # Show options to user
        choice = input("Decision? [approve/edit/reject]: ").strip()
        
        if choice == "approve":
            decision = {"type": "approve"}
            
        elif choice == "edit":
            new_message = input("Enter edited message: ")
            decision = {
                "type": "edit",
                "args": {**tool_args, "message": new_message},  # override args
            }
            
        elif choice == "reject":
            decision = {"type": "reject"}
        
        # 3. Resume execution with the decision
        result = agent.invoke(
            Command(resume={"decisions": [decision]}),
            config=thread_config,  # SAME thread_id — required
        )

print("Final result:", result["messages"][-1].content)
```

---

## Batched Interrupts: Multiple Tools Queued

When the model calls multiple tools in one step, they all queue for approval:

```python
# Model calls: post_to_slack("Report A") + post_to_slack("Report B")
# result.interrupts = [ActionRequest1, ActionRequest2]

if result.interrupts:
    decisions = []
    
    for action_request in result.interrupts:
        print(f"Pending: {action_request.action}({action_request.args})")
        choice = input("approve/edit/reject: ")
        
        if choice == "approve":
            decisions.append({"type": "approve"})
        elif choice == "reject":
            decisions.append({"type": "reject"})
    
    # Send all decisions at once — ORDER MATTERS: matches order of interrupts
    result = agent.invoke(
        Command(resume={"decisions": decisions}),
        config=thread_config,
    )
```

---

## Interrupt Inside a Custom Tool

You can also trigger interrupts manually from within a tool implementation:

```python
from langgraph.types import interrupt

def delete_company_research(company_name: str) -> str:
    """Delete all research files for a company."""
    
    # Custom interrupt with detailed context for the approver
    decision = interrupt(
        value={
            "message": f"About to delete all research for {company_name}",
            "files_affected": [f"/research/{company_name}/**"],
            "action": "delete",
            "warning": "This cannot be undone",
        }
    )
    
    if decision == "approve":
        # ... delete files
        return f"Deleted research for {company_name}"
    else:
        return f"Deletion cancelled"
```

---

## Subagent-Level Interrupts

Configure HITL per subagent — different trust levels for different workers:

```python
researcher = SubAgent(
    name="researcher",
    description="...",
    tools=[web_search],
    interrupt_on={web_search: False},  # researcher runs autonomously
)

publisher = SubAgent(
    name="publisher",
    description="Publishes reports to external systems",
    tools=[post_to_slack, update_crm, send_email],
    interrupt_on={
        post_to_slack: True,    # require approval for all publishing
        update_crm: True,
        send_email: InterruptOnConfig(allowed_decisions=["edit", "reject"]),
    },
)

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    subagents=[researcher, publisher],
    checkpointer=MemorySaver(),
)
```

---

## Production Pattern: Async HITL via Notification

In production, you don't want to block a Python process waiting for human input. Instead:

1. Start the agent in a background task (async or queued)
2. When interrupt occurs, serialize the state (checkpointer does this automatically)
3. Send a notification (email, Slack, UI push notification) with the pending action details
4. Human responds via a web UI or Slack button
5. Your API receives the response and calls `agent.invoke(Command(resume=...), config=thread_config)`

The thread stays paused in the checkpointer for as long as needed — minutes, hours, days.

---

## Exercise

Build the Slack-publishing agent:

1. Configure `post_to_slack` with `interrupt_on=True`
2. Configure `send_email` with `interrupt_on=InterruptOnConfig(allowed_decisions=["edit", "reject"])`
3. Run an invoke that generates a report AND tries to both post to Slack and send an email
4. Approve the Slack post, edit the email, reject the second Slack post
5. Verify the agent resumes correctly after each decision

**You know you got it right when**: the agent pauses at each tool call, accepts your decision, and continues from exactly where it left off.

---

## Next

→ [[11_SANDBOXES]] — Give your agent a safe place to execute code without risk to your host system or credentials
