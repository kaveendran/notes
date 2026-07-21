# 09 — Human-in-the-Loop: interrupt(), update_state, Approval Flows

> **Human-in-the-loop (HITL)** lets you pause graph execution mid-run, show a human what's happening, and either approve/reject or modify state before resuming. It's the bridge between full autonomy and human oversight.

---

## 9.1 The HITL Architecture

```
Graph executes...
    → hits interrupt point
    → saves checkpoint
    → returns control to caller (app.invoke() returns)
    
Human reviews state, approves/edits
    → calls app.invoke(None, config=same_config) to resume
    → OR calls app.update_state() to inject a correction first
    
Graph resumes from saved checkpoint
```

The key: **the graph pauses, the checkpointer saves state, the caller gets control back**. No polling. No callbacks. Pure checkpoint-based suspension.

---

## 9.2 interrupt() — Pause Inside a Node

`interrupt()` is a function you call inside a node to pause execution at that exact point.

```python
from langgraph.types import interrupt
from langgraph.checkpoint.memory import MemorySaver
from langgraph.graph import StateGraph, MessagesState, END
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage

llm = ChatAnthropic(model="claude-sonnet-4-6")

def generate_action(state: MessagesState) -> dict:
    """Generate an action plan that needs human approval."""
    response = llm.invoke(state["messages"])
    return {"messages": [response]}

def execute_action(state: MessagesState) -> dict:
    """Execute — but ask human to approve first."""
    last_msg = state["messages"][-1]
    
    # Interrupt: pause and ask human for approval
    # The value passed to interrupt() is shown to the human
    human_decision = interrupt({
        "question": "Should I proceed with this action?",
        "proposed_action": last_msg.content,
        "risk_level": "medium"
    })
    
    # Execution resumes here after human responds
    # human_decision contains whatever was passed to update_state
    if human_decision.get("approved"):
        result = do_the_thing(last_msg.content)
        return {"messages": [AIMessage(content=f"Done: {result}")]}
    else:
        return {"messages": [AIMessage(content="Action cancelled by user.")]}

graph = StateGraph(MessagesState)
graph.add_node("generate", generate_action)
graph.add_node("execute", execute_action)
graph.set_entry_point("generate")
graph.add_edge("generate", "execute")
graph.add_edge("execute", END)

checkpointer = MemorySaver()
app = graph.compile(checkpointer=checkpointer)
```

---

## 9.3 Running HITL: The Full Flow

```python
config = {"configurable": {"thread_id": "hitl_session_1"}}

# Step 1: Start execution — runs until interrupt
result = app.invoke(
    {"messages": [HumanMessage(content="Delete all inactive users from the database")]},
    config=config
)
# result is a GraphInterrupt exception wrapped as the return value

# Check if we're interrupted
state = app.get_state(config)
print("Graph paused at:", state.next)  # ["execute"]
print("Interrupt data:", state.tasks[0].interrupts[0].value)
# {"question": "Should I proceed?", "proposed_action": "...", "risk_level": "medium"}

# Step 2: Human reviews and approves
# Update state to inject the human's decision
app.update_state(
    config,
    {"__interrupt__": {"approved": True, "reviewer": "alice"}},  # The human's response
    as_node="execute"  # Pretend this update is from the execute node
)

# Actually, with interrupt(), the standard pattern is simpler:
# Just invoke again with the human's response as Command(resume=...)
```

### Cleaner HITL with Command(resume=)

```python
from langgraph.types import Command

# After interrupt, resume with human's decision
result = app.invoke(
    Command(resume={"approved": True, "comment": "Looks good"}),
    config=config
)
# Graph resumes from where it interrupted
# interrupt() returns {"approved": True, "comment": "Looks good"}
```

---

## 9.4 interrupt_before and interrupt_after (Compile-Time)

Alternative to `interrupt()` — pause before or after specific nodes at compile time:

```python
# Pause BEFORE "execute" runs — so you can inspect and edit state
app = graph.compile(
    checkpointer=checkpointer,
    interrupt_before=["execute"],   # Pause just before execute
)

# Or pause AFTER "generate" runs — to review what was generated
app = graph.compile(
    checkpointer=checkpointer,
    interrupt_after=["generate"],   # Pause just after generate
)

# Both
app = graph.compile(
    checkpointer=checkpointer,
    interrupt_before=["execute"],
    interrupt_after=["generate"],
)
```

### HITL flow with interrupt_before

```python
config = {"configurable": {"thread_id": "review_thread"}}

# Run — pauses before "execute"
result = app.invoke(
    {"messages": [HumanMessage(content="Send an email to all users")]},
    config=config
)
# Execution stopped. State is saved.

# Inspect what "generate" produced
state = app.get_state(config)
print("Next node:", state.next)   # ["execute"]
print("Proposed action:", state.values["messages"][-1].content)

# Option A: Approve — resume without changes
result = app.invoke(None, config=config)

# Option B: Edit — modify the proposed action, then resume
app.update_state(
    config,
    {"messages": [AIMessage(content="Send email ONLY to premium users")]},
)
result = app.invoke(None, config=config)

# Option C: Reject — redirect to a different node
app.update_state(config, {"cancelled": True}, as_node="execute")
result = app.invoke(None, config=config)
```

---

## 9.5 Complete Approval Workflow

```python
from typing import TypedDict, Annotated, Optional, Literal
from langgraph.graph import StateGraph, END
from langgraph.checkpoint.memory import MemorySaver
from langgraph.types import interrupt, Command
import operator

class WorkflowState(TypedDict):
    request: str
    proposed_changes: list[str]
    approved: Optional[bool]
    reviewer: Optional[str]
    executed_changes: Annotated[list[str], operator.add]
    rejection_reason: Optional[str]

def analyze_request(state: WorkflowState) -> dict:
    changes = [
        f"Change 1 for: {state['request']}",
        f"Change 2 for: {state['request']}",
    ]
    return {"proposed_changes": changes}

def request_approval(state: WorkflowState) -> dict:
    """Show changes to human and wait for their decision."""
    decision = interrupt({
        "message": "Please review the proposed changes",
        "changes": state["proposed_changes"],
        "instructions": "Respond with: {approved: bool, reviewer: str, reason?: str}"
    })
    
    return {
        "approved": decision.get("approved", False),
        "reviewer": decision.get("reviewer", "unknown"),
        "rejection_reason": decision.get("reason"),
    }

def execute_changes(state: WorkflowState) -> dict:
    results = []
    for change in state["proposed_changes"]:
        results.append(f"Executed: {change}")
    return {"executed_changes": results}

def handle_rejection(state: WorkflowState) -> dict:
    return {"executed_changes": [f"Rejected by {state['reviewer']}: {state['rejection_reason']}"]}

def route_after_approval(state: WorkflowState) -> Literal["execute", "reject"]:
    return "execute" if state["approved"] else "reject"

# Build graph
graph = StateGraph(WorkflowState)
graph.add_node("analyze", analyze_request)
graph.add_node("review", request_approval)
graph.add_node("execute", execute_changes)
graph.add_node("reject", handle_rejection)

graph.set_entry_point("analyze")
graph.add_edge("analyze", "review")
graph.add_conditional_edges("review", route_after_approval)
graph.add_edge("execute", END)
graph.add_edge("reject", END)

checkpointer = MemorySaver()
app = graph.compile(checkpointer=checkpointer)

# Usage
config = {"configurable": {"thread_id": "approval_1"}}

# Phase 1: Analyze and reach interrupt
result = app.invoke({
    "request": "Migrate users to new auth system",
    "proposed_changes": [],
    "approved": None,
    "reviewer": None,
    "executed_changes": [],
    "rejection_reason": None,
}, config=config)

# Human reviews...
state = app.get_state(config)
print("Waiting for approval:", state.tasks[0].interrupts[0].value)

# Phase 2: Human approves
result = app.invoke(
    Command(resume={"approved": True, "reviewer": "alice"}),
    config=config
)
print(result["executed_changes"])
```

---

## 9.6 Multi-Step HITL (Multiple Interrupts)

A single graph run can have multiple interrupt points:

```python
def node_with_multiple_checks(state: State) -> dict:
    # First approval
    step1_decision = interrupt({"step": 1, "action": "fetch data"})
    
    if step1_decision["approved"]:
        data = fetch_data()
        
        # Second approval based on what was fetched
        step2_decision = interrupt({"step": 2, "data_preview": data[:100]})
        
        if step2_decision["approved"]:
            process(data)
    
    return {}

# Each interrupt() call pauses and requires a separate resume
# invoke(Command(resume={...}), config=config) — resumes to next interrupt or END
```

---

## Key Insights

1. **`interrupt()` returns whatever you pass to `Command(resume=...)`** — this is the communication channel between human and graph. Design the interrupt payload as a clear question, and the resume payload as a structured answer.
2. **`interrupt_before/after` vs `interrupt()`** — compile-time interrupts are good for checkpointing workflows where you always want to review specific nodes. `interrupt()` is better for dynamic situations where the node itself decides when to ask.
3. **Resume = `app.invoke(Command(resume=value), config=same_config)`** — same thread_id = same conversation, same checkpoint_id = resume from that exact point.
4. **Multiple concurrent pending approvals** — use different `thread_id` values. Each thread is independent. Build a queue by tracking all thread_ids with pending interrupts.
5. **`update_state` is for editing** — use it to correct the state the human sees before resuming. `Command(resume=...)` is for approval/rejection. They're different tools.

---

*Prev: [[08_PERSISTENCE_AND_CHECKPOINTS]] | Next: [[10_STREAMING]]*
