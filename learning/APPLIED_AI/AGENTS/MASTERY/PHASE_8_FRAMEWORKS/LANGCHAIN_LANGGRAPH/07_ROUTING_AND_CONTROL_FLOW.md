# 07 — Routing & Control Flow: Conditional Edges, Send, Command

> **Control flow** determines which nodes run and in what order. LangGraph gives you three tools: conditional edges (simple routing), `Send` (fan-out to parallel work), and `Command` (routing + state update in one).

---

## 7.1 Conditional Edges (Core Routing)

```python
from langgraph.graph import StateGraph, END

def router(state: MyState) -> str:
    """Returns the name of the next node to execute."""
    if state["error"]:
        return "error_handler"
    if state["needs_human"]:
        return "human_review"
    if state["iterations"] >= 5:
        return END
    return "agent"

graph.add_conditional_edges(
    "agent",          # From this node
    router,           # Routing function
)

# Optional: explicit path map (for clarity, also validates node names)
graph.add_conditional_edges(
    "agent",
    router,
    {
        "error_handler": "error_handler",
        "human_review": "human_review",
        END: END,
        "agent": "agent",  # Loops back to itself
    }
)
```

### Multiple output destinations from one routing function

```python
def classify_task(state: State) -> str:
    task_type = state["task_type"]
    routing = {
        "research": "researcher",
        "code": "coder",
        "write": "writer",
        "analyze": "analyst",
    }
    return routing.get(task_type, "general_agent")

graph.add_conditional_edges("classifier", classify_task)
```

---

## 7.2 Routing with Literals (Type Safety)

```python
from typing import Literal

def route(state: State) -> Literal["search", "calculate", "respond", "__end__"]:
    last_msg = state["messages"][-1]
    if hasattr(last_msg, "tool_calls") and last_msg.tool_calls:
        tool_name = last_msg.tool_calls[0]["name"]
        if "search" in tool_name:
            return "search"
        return "calculate"
    return "respond"

# END is "__end__" as a string — use the imported END constant
```

---

## 7.3 Conditional Entry Point

```python
# Different starting nodes based on input
def entry_router(state: State) -> str:
    if state.get("use_cache") and state.get("cached_result"):
        return "format_output"  # Skip computation
    return "process"

graph.set_conditional_entry_point(entry_router)
# Or equivalently:
graph.add_conditional_edges(START, entry_router)
```

---

## 7.4 The Send API — Dynamic Fan-Out

`Send` lets a single node dynamically spawn N copies of another node, each with its own state. This is for **map-reduce patterns** (process N items in parallel).

```python
from langgraph.types import Send
from typing import Annotated
import operator

class ResearchState(TypedDict):
    topics: list[str]                           # Input: list of topics to research
    topic_results: Annotated[list[dict], operator.add]  # Accumulate results
    final_report: str

class TopicState(TypedDict):
    topic: str      # Single topic for this worker
    result: dict    # This worker's output

def research_topic(state: TopicState) -> dict:
    """Process a single topic."""
    topic = state["topic"]
    # ... research the topic ...
    return {"result": {"topic": topic, "findings": f"Findings about {topic}"}}

def collect_and_report(state: ResearchState) -> dict:
    """Aggregate all results into a report."""
    all_findings = state["topic_results"]
    report = "\n".join(f"- {r['topic']}: {r['findings']}" for r in all_findings)
    return {"final_report": report}

# Fan-out routing function — returns a list of Send objects
def dispatch_research(state: ResearchState) -> list[Send]:
    return [
        Send("research_worker", {"topic": topic})
        for topic in state["topics"]
    ]

graph = StateGraph(ResearchState)
graph.add_node("research_worker", research_topic)
graph.add_node("report", collect_and_report)

graph.set_entry_point("dispatch")  # Needs a dispatch node

# OR use conditional edge from a "dispatch" node:
def plan(state: ResearchState) -> dict:
    return {}  # Nothing to update — just a routing hop

graph.add_node("plan", plan)
graph.set_entry_point("plan")
graph.add_conditional_edges("plan", dispatch_research)  # Returns list[Send]
graph.add_edge("research_worker", "report")
graph.add_edge("report", END)

app = graph.compile()
result = app.invoke({
    "topics": ["LangGraph", "LangChain", "LangSmith"],
    "topic_results": [],
    "final_report": ""
})
```

### Send with parent state fields

```python
# Send can include additional context from parent state
def dispatch_with_context(state: State) -> list[Send]:
    return [
        Send("worker", {
            "item": item,
            "config": state["global_config"],  # Pass parent state fields
            "user_id": state["user_id"],
        })
        for item in state["items"]
    ]
```

---

## 7.5 Command — Routing + State Update Combined

`Command` lets a node both **update state** and **specify the next node** in one return. Useful when the routing decision depends on what the node computed.

```python
from langgraph.types import Command
from typing import Literal

def quality_checker(state: State) -> Command[Literal["revise", "publish"]]:
    score = evaluate_quality(state["draft"])
    
    if score < 0.7:
        return Command(
            update={"quality_score": score, "revision_count": state["revision_count"] + 1},
            goto="revise"       # Route to revise node
        )
    else:
        return Command(
            update={"quality_score": score, "approved": True},
            goto="publish"      # Route to publish node
        )

# No need for add_conditional_edges — Command handles it
graph.add_node("quality_checker", quality_checker)
graph.add_edge("draft_writer", "quality_checker")
# LangGraph automatically registers the goto targets
```

### Command with graph-level goto

```python
# Navigate to nodes in the parent graph (from a subgraph)
from langgraph.types import Command

def subgraph_node(state) -> Command:
    return Command(
        update={"result": "done"},
        goto="parent_node",   # Jump to a node in the parent graph
        graph=Command.PARENT  # Target the parent graph
    )
```

---

## 7.6 Loops and Retry Patterns

```python
class IterativeState(TypedDict):
    messages: Annotated[list, operator.add]
    iterations: int
    quality_score: float
    max_iterations: int

def generate(state: IterativeState) -> dict:
    response = llm.invoke(state["messages"])
    return {
        "messages": [response],
        "iterations": state["iterations"] + 1
    }

def evaluate(state: IterativeState) -> dict:
    # Score the latest generation
    score = compute_quality(state["messages"][-1].content)
    return {"quality_score": score}

def should_continue(state: IterativeState) -> str:
    if state["quality_score"] >= 0.9:
        return END
    if state["iterations"] >= state["max_iterations"]:
        return END  # Give up after max attempts
    return "generate"  # Try again

graph = StateGraph(IterativeState)
graph.add_node("generate", generate)
graph.add_node("evaluate", evaluate)
graph.set_entry_point("generate")
graph.add_edge("generate", "evaluate")
graph.add_conditional_edges("evaluate", should_continue)

app = graph.compile()
result = app.invoke({
    "messages": [HumanMessage(content="Write a poem about AI")],
    "iterations": 0,
    "quality_score": 0.0,
    "max_iterations": 5,
})
```

---

## 7.7 Complete Pattern: Multi-Agent Router

```python
from langgraph.graph import StateGraph, END, MessagesState
from langgraph.types import Command
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage, SystemMessage
from typing import Literal

llm = ChatAnthropic(model="claude-sonnet-4-6")

class RouterState(MessagesState):
    task_type: str
    specialist_result: str

def intent_classifier(state: RouterState) -> Command[Literal["coder", "analyst", "writer"]]:
    last_msg = state["messages"][-1].content
    
    classification_prompt = f"""Classify this request as exactly one of: coder, analyst, writer
    
Request: {last_msg}
Reply with just the classification word."""
    
    result = llm.invoke(classification_prompt)
    task_type = result.content.strip().lower()
    
    return Command(
        update={"task_type": task_type},
        goto=task_type if task_type in ["coder", "analyst", "writer"] else "writer"
    )

def make_specialist(role: str, system_prompt: str):
    def specialist(state: RouterState) -> dict:
        messages = [SystemMessage(content=system_prompt)] + state["messages"]
        response = llm.invoke(messages)
        return {
            "messages": [response],
            "specialist_result": response.content
        }
    return specialist

graph = StateGraph(RouterState)
graph.add_node("classifier", intent_classifier)
graph.add_node("coder", make_specialist("coder", "You are an expert software engineer."))
graph.add_node("analyst", make_specialist("analyst", "You are a data analyst."))
graph.add_node("writer", make_specialist("writer", "You are a professional writer."))

graph.set_entry_point("classifier")
for node in ["coder", "analyst", "writer"]:
    graph.add_edge(node, END)

app = graph.compile()
```

---

## Key Insights

1. **`add_conditional_edges` is not optional for cycles** — without it, edges are fixed. Any loop requires a conditional edge that can return `END`.
2. **`Send` is the map in map-reduce** — spawn N workers with one routing function, collect with a reducer. Each worker gets its own isolated state snapshot.
3. **`Command` replaces two separate constructs** — instead of "node updates state" + "separate conditional edge reads state to route", `Command` does both atomically.
4. **Always guard loops with a counter** — `iterations >= max_iterations → END`. Infinite loops in production will drain your API budget silently.
5. **Routing function return type is just a string** — return node names as plain strings. The graph resolves them. Typos cause `ValueError` at runtime, not compile time — use Literal types.

---

*Prev: [[06_STATE_DESIGN]] | Next: [[08_PERSISTENCE_AND_CHECKPOINTS]]*
