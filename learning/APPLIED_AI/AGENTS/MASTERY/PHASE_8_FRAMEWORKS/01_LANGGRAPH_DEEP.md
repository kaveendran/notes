# Phase 8 — Framework Mastery: LangGraph Deep Dive

> **The core question**: LangGraph is the most powerful agent orchestration framework available. Most developers use 10% of its capabilities. This note covers the parts that separate junior from senior LangGraph users: persistence, subgraphs, streaming, and interrupt patterns.

---

## 8.1 Why LangGraph Exists

LangChain's original LCEL (chains) was stateless and linear. Real agents need:
- **State that persists across turns** (remember the conversation)
- **Conditional branching** (go to tool A or tool B based on LLM output)
- **Cycles** (go back to LLM after tool execution)
- **Human-in-the-loop** (pause and wait for user input)
- **Streaming** (emit results as they're generated)

LangGraph models agents as **state machines** where:
- Nodes are functions that transform state
- Edges define transitions (can be conditional)
- State is a typed dict that flows through the graph

---

## 8.2 Core Concepts with Code

### Basic graph anatomy
```python
from langgraph.graph import StateGraph, END
from langgraph.checkpoint.memory import MemorySaver
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage, AIMessage, ToolMessage
from typing import TypedDict, Annotated
import operator

class AgentState(TypedDict):
    # Annotated with operator.add means: when parallel nodes both add messages,
    # they're concatenated (not overwritten)
    messages: Annotated[list, operator.add]
    task: str
    step_count: int
    is_complete: bool

llm = ChatAnthropic(model="claude-sonnet-4-6")
tools = []  # Your tools here
llm_with_tools = llm.bind_tools(tools)

def agent_node(state: AgentState) -> AgentState:
    """The LLM node — decides what to do next."""
    
    response = llm_with_tools.invoke(state["messages"])
    
    return {
        "messages": [response],
        "step_count": state["step_count"] + 1,
        "is_complete": response.stop_reason == "end_turn" and not response.tool_calls
    }

def tool_node(state: AgentState) -> AgentState:
    """Execute any tool calls from the last message."""
    
    last_message = state["messages"][-1]
    tool_results = []
    
    for tool_call in last_message.tool_calls:
        # Find and execute the tool
        tool_fn = {t.name: t for t in tools}.get(tool_call["name"])
        if tool_fn:
            result = tool_fn.invoke(tool_call["args"])
            tool_results.append(ToolMessage(
                content=str(result),
                tool_call_id=tool_call["id"]
            ))
    
    return {"messages": tool_results}

def should_continue(state: AgentState) -> str:
    """Routing function: determines next node."""
    
    if state["is_complete"] or state["step_count"] >= 10:
        return END
    
    last_message = state["messages"][-1]
    if hasattr(last_message, 'tool_calls') and last_message.tool_calls:
        return "tools"
    
    return END

# Build the graph
graph = StateGraph(AgentState)
graph.add_node("agent", agent_node)
graph.add_node("tools", tool_node)

graph.set_entry_point("agent")
graph.add_conditional_edges("agent", should_continue, {
    "tools": "tools",
    END: END
})
graph.add_edge("tools", "agent")  # After tools, always go back to agent

# Compile with memory persistence
memory = MemorySaver()
app = graph.compile(checkpointer=memory)
```

---

## 8.3 Persistence and Multi-Turn Conversations

This is LangGraph's killer feature — state persists across invocations via a `thread_id`.

```python
# Thread-based multi-turn with persistence
config = {"configurable": {"thread_id": "user_123_session_456"}}

# Turn 1
result1 = await app.ainvoke(
    {"messages": [HumanMessage(content="What's the capital of France?")],
     "task": "", "step_count": 0, "is_complete": False},
    config=config
)
print(result1["messages"][-1].content)  # "Paris"

# Turn 2 — graph automatically loads previous state from thread_id
result2 = await app.ainvoke(
    {"messages": [HumanMessage(content="And what's the population of that city?")]},
    config=config
)
# The graph knows "that city" is Paris because it has the conversation history
print(result2["messages"][-1].content)
```

### Using SQLite for persistent memory (not just in-memory)
```python
from langgraph.checkpoint.sqlite import SqliteSaver

with SqliteSaver.from_conn_string("checkpoints.db") as saver:
    app = graph.compile(checkpointer=saver)
    # State persists even if you restart the process
```

---

## 8.4 Human-in-the-Loop with Interrupt

LangGraph can pause the graph at any node and wait for human input. This is the most powerful HITL pattern available.

```python
from langgraph.graph import StateGraph, END, interrupt

class HITLState(TypedDict):
    messages: Annotated[list, operator.add]
    pending_action: dict | None       # Action waiting for approval
    action_approved: bool | None
    human_feedback: str | None

def agent_node(state: HITLState) -> HITLState:
    response = llm_with_tools.invoke(state["messages"])
    
    # Check if the proposed action needs approval
    if hasattr(response, 'tool_calls') and response.tool_calls:
        dangerous_tools = ["send_email", "delete_file", "execute_sql", "make_payment"]
        
        for tool_call in response.tool_calls:
            if tool_call["name"] in dangerous_tools:
                # Store the pending action — we'll interrupt before executing
                return {
                    "messages": [response],
                    "pending_action": tool_call,
                    "action_approved": None
                }
    
    return {"messages": [response], "pending_action": None}

def approval_node(state: HITLState) -> HITLState:
    """This node INTERRUPTS and waits for human approval."""
    
    pending = state["pending_action"]
    
    # The interrupt call pauses the graph here
    # The graph returns to the caller with a special "interrupt" status
    # The caller must resume with updated state containing the approval decision
    human_input = interrupt({
        "message": f"Approve this action? {pending['name']}({pending['args']})",
        "action": pending
    })
    
    return {
        "action_approved": human_input.get("approved", False),
        "human_feedback": human_input.get("feedback", "")
    }

def execute_or_skip_node(state: HITLState) -> HITLState:
    """Execute the approved action or skip it based on human decision."""
    
    if not state.get("action_approved"):
        # Human rejected — tell the agent
        return {"messages": [ToolMessage(
            content=f"Action rejected by human. Reason: {state.get('human_feedback', 'No reason given')}",
            tool_call_id=state["pending_action"]["id"]
        )]}
    
    # Execute the approved action
    tool_call = state["pending_action"]
    tool_fn = tools_dict.get(tool_call["name"])
    result = tool_fn(tool_call["args"])
    
    return {"messages": [ToolMessage(
        content=str(result),
        tool_call_id=tool_call["id"]
    )]}

# Build HITL graph
hitl_graph = StateGraph(HITLState)
hitl_graph.add_node("agent", agent_node)
hitl_graph.add_node("approval", approval_node)
hitl_graph.add_node("execute_or_skip", execute_or_skip_node)

hitl_graph.set_entry_point("agent")
hitl_graph.add_conditional_edges("agent", 
    lambda s: "approval" if s.get("pending_action") else END,
    {"approval": "approval", END: END}
)
hitl_graph.add_edge("approval", "execute_or_skip")
hitl_graph.add_edge("execute_or_skip", "agent")

hitl_app = hitl_graph.compile(checkpointer=memory, interrupt_before=["approval"])

# Running with HITL
async def run_with_human(task: str, thread_id: str):
    config = {"configurable": {"thread_id": thread_id}}
    
    state = {"messages": [HumanMessage(content=task)], 
             "pending_action": None, "action_approved": None, 
             "human_feedback": None}
    
    while True:
        result = await hitl_app.ainvoke(state, config=config)
        
        # Check if we're waiting for approval
        current_state = await hitl_app.aget_state(config)
        
        if current_state.next == ("approval",):
            # Get interrupt value
            interrupt_data = current_state.tasks[0].interrupts[0].value
            print(f"\nAPPROVAL NEEDED: {interrupt_data['message']}")
            human_decision = input("Approve? (y/n): ").lower() == "y"
            
            # Resume with human decision
            await hitl_app.aupdate_state(config, {
                "action_approved": human_decision,
                "human_feedback": "" if human_decision else "User rejected"
            })
            state = None  # Don't reinitialize — use existing thread state
        else:
            # Graph completed
            print("\nFinal result:", result["messages"][-1].content)
            break
```

---

## 8.5 Subgraphs (Composable Agent Systems)

```python
# Subgraph: a full agent graph that can be used as a node in a parent graph

# Define a research subgraph
research_graph = StateGraph(ResearchState)
research_graph.add_node("search", search_node)
research_graph.add_node("read", read_node)
research_graph.add_node("synthesize", synthesize_node)
# ... edges ...
compiled_research = research_graph.compile()

# Use it as a node in a larger graph
def research_subgraph_node(state: ParentState) -> ParentState:
    """Call the research subgraph as a node."""
    result = compiled_research.invoke({
        "query": state["current_task"],
        "max_results": 5
    })
    return {"research_results": result["synthesis"]}

parent_graph = StateGraph(ParentState)
parent_graph.add_node("research", research_subgraph_node)
parent_graph.add_node("write", write_node)
# ...
```

---

## 8.6 Streaming

```python
# Stream events from a LangGraph agent
async def stream_agent(task: str):
    async for event in app.astream_events(
        {"messages": [HumanMessage(content=task)], 
         "task": task, "step_count": 0, "is_complete": False},
        version="v2"
    ):
        kind = event["event"]
        
        if kind == "on_chat_model_stream":
            # LLM is generating tokens
            chunk = event["data"]["chunk"]
            if hasattr(chunk, 'content') and chunk.content:
                print(chunk.content, end="", flush=True)
        
        elif kind == "on_tool_start":
            print(f"\n[Calling tool: {event['name']}]", flush=True)
        
        elif kind == "on_tool_end":
            print(f"[Tool result: {event['data']['output'][:100]}]", flush=True)
```

---

## 8.7 LangGraph vs CrewAI vs AutoGen: Choosing Your Framework

| Feature | LangGraph | CrewAI | AutoGen |
|---------|-----------|--------|---------|
| **Paradigm** | State machine graph | Role-based teams | Conversational multi-agent |
| **Control** | Fine-grained | Medium | Coarse |
| **Persistence** | Built-in (checkpointer) | Manual | Via sessions |
| **HITL** | Native (interrupt) | Manual | Via confirmation |
| **Streaming** | Native | Limited | Limited |
| **Learning curve** | High | Low | Medium |
| **Best for** | Production systems | Quick team builds | Research/experiments |
| **Debugging** | LangSmith traces | Limited | AutoGen Studio |

**My recommendation**: Learn LangGraph deeply. Use CrewAI for prototyping. Ignore AutoGen unless you need its specific conversational pattern.

---

## Key Insights

1. **LangGraph's power is its persistence model** — thread-based state is what makes multi-turn agents work at scale. Use it.
2. **`interrupt` is underused** — most tutorials skip HITL entirely. In production, HITL is not optional for any agent that takes irreversible actions.
3. **Subgraphs let you compose complex systems from simple ones** — build small, well-tested subgraphs, then compose them. Don't build monolith graphs.
4. **The `add` reducer for messages is not obvious** — it means parallel branches can both add messages without clobbering each other. Learn all reducers.
5. **Use the LangGraph Studio for visualization** — the graph visualizer makes debugging infinitely easier than reading code

---

*Prev: [[../PHASE_7_PRODUCTION/01_PRODUCTION_AGENT_SYSTEMS]] | Next: [[../PHASE_9_FRONTIER/01_SELF_IMPROVING_AGENTS]]*
