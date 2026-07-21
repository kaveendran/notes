# 12 — Multi-Agent Patterns: Supervisor, Handoff, Swarm, Network

> **Multi-agent graphs** in LangGraph come in three flavours: supervisor (central coordinator), swarm (peer-to-peer handoffs), and network (direct edges between agents). Each solves a different coordination problem.

---

## 12.1 The Three Patterns At a Glance

```
SUPERVISOR                     SWARM                       NETWORK
                               
User → Supervisor              User → Agent A              User → Agent A
         │                              │ (hands off)               │
    ┌────┼────┐                        Agent B                  Agent B
    │    │    │                         │ (hands off)            │
 Agent  Agent Agent                   Agent C                Agent C
    │    │    │                              │
    └────┼────┘                          (done)
         │ (synthesize)
       Answer

When: Tasks need a            When: Sequential tasks      When: You know the
central coordinator           where each agent            routing statically
deciding who to call          picks the next agent        at design time
```

---

## 12.2 Supervisor Pattern

A supervisor LLM routes tasks to specialist agents and synthesizes their outputs.

```python
from langgraph.graph import StateGraph, END, MessagesState
from langgraph.prebuilt import create_react_agent
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage, AIMessage
from langchain_core.tools import tool
from typing import Literal

llm = ChatAnthropic(model="claude-sonnet-4-6")

# ── SPECIALIST AGENTS ─────────────────────────────────────────

@tool
def web_search(query: str) -> str:
    """Search the web."""
    return f"Web search results for: {query}"

@tool
def run_python(code: str) -> str:
    """Execute Python code."""
    try:
        import io, contextlib
        f = io.StringIO()
        with contextlib.redirect_stdout(f):
            exec(code)
        return f.getvalue() or "No output"
    except Exception as e:
        return f"Error: {e}"

researcher = create_react_agent(
    llm, [web_search], 
    state_modifier="You are a research specialist. Search for information when asked."
)

coder = create_react_agent(
    llm, [run_python],
    state_modifier="You are a coding specialist. Write and execute Python code."
)

# ── SUPERVISOR ────────────────────────────────────────────────

from pydantic import BaseModel

class RouteDecision(BaseModel):
    next: Literal["researcher", "coder", "FINISH"]
    instruction: str

def supervisor(state: MessagesState) -> dict:
    """Supervisor decides which agent to call next."""
    routing_prompt = """You are a supervisor managing a team of AI agents.
    
Available agents:
- researcher: Searches the web for information
- coder: Writes and executes Python code
- FINISH: End if the task is complete

Current conversation:
{messages}

Which agent should handle this next? Provide clear instructions for that agent."""
    
    structured_llm = llm.with_structured_output(RouteDecision)
    decision = structured_llm.invoke(routing_prompt.format(
        messages="\n".join(f"{m.type}: {m.content}" for m in state["messages"])
    ))
    
    return {
        "next_agent": decision.next,
        "agent_instruction": decision.instruction
    }

# ── STATE AND GRAPH ────────────────────────────────────────────

from typing import Annotated
import operator

class SupervisorState(MessagesState):
    next_agent: str
    agent_instruction: str

def call_agent(agent_name: str, agent_compiled):
    def node(state: SupervisorState) -> dict:
        # Pass only the instruction to the agent
        result = agent_compiled.invoke({
            "messages": [HumanMessage(content=state["agent_instruction"])]
        })
        # Bring the agent's final response back into supervisor state
        return {"messages": [AIMessage(content=f"[{agent_name}]: {result['messages'][-1].content}")]}
    return node

def route_supervisor(state: SupervisorState) -> Literal["researcher", "coder", "__end__"]:
    next_agent = state.get("next_agent", "FINISH")
    if next_agent == "FINISH":
        return END
    return next_agent

graph = StateGraph(SupervisorState)
graph.add_node("supervisor", supervisor)
graph.add_node("researcher", call_agent("researcher", researcher))
graph.add_node("coder", call_agent("coder", coder))

graph.set_entry_point("supervisor")
graph.add_conditional_edges("supervisor", route_supervisor)
graph.add_edge("researcher", "supervisor")  # Always return to supervisor
graph.add_edge("coder", "supervisor")

app = graph.compile()

result = app.invoke({
    "messages": [HumanMessage(content="Research the latest LangGraph version and write code to install it")],
    "next_agent": "",
    "agent_instruction": "",
})
```

---

## 12.3 Swarm Pattern with handoff()

`handoff()` creates a tool that agents can call to transfer control to another agent. The current agent hands off by calling the tool, and the target agent picks up.

```python
from langgraph.prebuilt import create_react_agent
from langgraph.types import Command
from langchain_core.tools import tool

# Agent can call this tool to transfer to another agent
def make_handoff_tool(target_agent: str):
    @tool
    def handoff(message: str) -> Command:
        f"""Transfer to {target_agent}.
        
        Args:
            message: Context and instructions for {target_agent}
        """
        return Command(
            goto=target_agent,
            update={"messages": [HumanMessage(content=message)]}
        )
    handoff.__name__ = f"transfer_to_{target_agent}"
    return handoff

# Each agent gets tools to hand off to peers
billing_agent = create_react_agent(
    llm,
    tools=[
        billing_tool,
        make_handoff_tool("technical_support"),  # Can hand off to tech support
    ],
    state_modifier="You handle billing inquiries. Transfer to technical_support if the issue is technical."
)

tech_agent = create_react_agent(
    llm,
    tools=[
        tech_tool,
        make_handoff_tool("billing"),            # Can hand off back to billing
        make_handoff_tool("escalation"),         # Can escalate
    ],
    state_modifier="You handle technical issues. Transfer to escalation for critical problems."
)

escalation_agent = create_react_agent(
    llm,
    tools=[escalation_tool],
    state_modifier="You handle escalated issues. Provide resolution or schedule a callback."
)
```

---

## 12.4 Swarm Graph Assembly

```python
from langgraph.graph import StateGraph, MessagesState, START

class SwarmState(MessagesState):
    active_agent: str  # Track who currently has control

def entry_router(state: SwarmState) -> str:
    return state.get("active_agent", "triage")

graph = StateGraph(SwarmState)
graph.add_node("triage", triage_agent)
graph.add_node("billing", billing_agent)
graph.add_node("technical_support", tech_agent)
graph.add_node("escalation", escalation_agent)

# Entry: determine which agent handles this (based on active_agent or triage)
graph.add_conditional_edges(START, entry_router)

# When agents finish without a handoff, they go to END
# The handoff tools themselves set the next destination via Command

app = graph.compile(checkpointer=MemorySaver())

result = app.invoke(
    {
        "messages": [HumanMessage(content="My payment failed but the service still works intermittently")],
        "active_agent": "triage"
    },
    config={"configurable": {"thread_id": "swarm_1"}}
)
```

---

## 12.5 Prebuilt Multi-Agent with langgraph.prebuilt

LangGraph provides `create_react_agent` which you've seen, and increasingly offers higher-level multi-agent scaffolding:

```python
# The cleanest supervisor pattern uses a prebuilt supervisor node
from langgraph_supervisor import create_supervisor  # When available

# Or build it manually with the routing pattern:
from langgraph.prebuilt import create_react_agent

agents = {
    "researcher": create_react_agent(llm, [search_tool]),
    "writer": create_react_agent(llm, [draft_tool]),
    "reviewer": create_react_agent(llm, [review_tool]),
}

# Supervisor selects from this list
AGENT_LIST = list(agents.keys()) + ["FINISH"]
```

---

## 12.6 Network Pattern (Static Routing)

When you know the routing graph at design time:

```python
# Pipeline: Research → Write → Review → Publish

class PipelineState(MessagesState):
    topic: str
    draft: str
    review_notes: str
    approved: bool

def research_node(state: PipelineState) -> dict:
    result = llm.invoke(f"Research this topic thoroughly: {state['topic']}")
    return {"messages": [result]}

def write_node(state: PipelineState) -> dict:
    context = state["messages"][-1].content
    result = llm.invoke(f"Write an article based on:\n{context}")
    return {"draft": result.content, "messages": [result]}

def review_node(state: PipelineState) -> dict:
    result = llm.invoke(f"Review this article and provide notes:\n{state['draft']}")
    approved = "APPROVED" in result.content.upper()
    return {
        "review_notes": result.content,
        "approved": approved,
        "messages": [result]
    }

def publish_node(state: PipelineState) -> dict:
    return {"messages": [AIMessage(content=f"Published: {state['draft'][:100]}...")]}

def revision_node(state: PipelineState) -> dict:
    result = llm.invoke(
        f"Revise this article based on feedback:\nArticle: {state['draft']}\nFeedback: {state['review_notes']}"
    )
    return {"draft": result.content, "messages": [result]}

graph = StateGraph(PipelineState)
graph.add_node("research", research_node)
graph.add_node("write", write_node)
graph.add_node("review", review_node)
graph.add_node("publish", publish_node)
graph.add_node("revise", revision_node)

graph.set_entry_point("research")
graph.add_edge("research", "write")
graph.add_edge("write", "review")
graph.add_conditional_edges(
    "review",
    lambda s: "publish" if s["approved"] else "revise"
)
graph.add_edge("revise", "review")  # Re-review after revision
graph.add_edge("publish", END)
```

---

## 12.7 Agent Communication: Shared vs Isolated State

```python
# Pattern 1: Shared message list (simple, agents see full history)
# → MessagesState with accumulated messages

# Pattern 2: Each agent gets a clean message thread (isolated)
# → Use wrapper nodes that extract only relevant context

def call_isolated_agent(agent, task: str, context: str) -> str:
    """Call an agent with only the context it needs."""
    result = agent.invoke({
        "messages": [
            SystemMessage(content=f"Context: {context}"),
            HumanMessage(content=task)
        ]
    })
    return result["messages"][-1].content

# Pattern 3: Blackboard (shared structured state)
class BlackboardState(TypedDict):
    # Individual agent outputs stored in named fields
    research_findings: str
    code_output: str
    review_result: str
    # Only the final synthesis reads all fields
    final_output: str
```

---

## Key Insights

1. **Supervisor loops require a counter** — a supervisor that always routes back to itself will loop infinitely if the specialist never provides a satisfying answer. Add `iteration_count` and a max check.
2. **Handoff tools use `Command`** — the `Command(goto=target)` returned by a handoff tool is intercepted by LangGraph's `ToolNode` and redirected as a graph edge. It's not executed as a tool result.
3. **Isolate agent prompts** — when wiring agents into a multi-agent system, give each one a clear role in its system prompt and explicitly tell it when to transfer vs when to finish.
4. **Swarm is best for customer service / triage** — when you can't predict which agent handles a request and agents themselves know their own domain boundaries.
5. **Network (pipeline) is best for content workflows** — when the order of operations is fixed: research → draft → review → publish.

---

*Prev: [[11_SUBGRAPHS_AND_COMPOSITION]] | Next: [[13_LANGGRAPH_PLATFORM]]*
