# 11 — Subgraphs & Composition: Composable Graphs, Input/Output Schema

> **Subgraphs** let you build large agent systems from reusable components. A compiled graph is itself a Runnable — it can be a node inside another graph. This is how you avoid monolithic state and build modular agent systems.

---

## 11.1 Why Subgraphs?

```
Without subgraphs:                    With subgraphs:
                                      
┌──────────────────────────┐          ┌──────────────┐
│  One giant graph with    │          │ Parent graph  │
│  all state in one        │          │  ┌─────────┐  │
│  TypedDict, every node   │          │  │Subgraph │  │
│  visible to every other  │          │  │ A       │  │
│  node, impossible to     │          │  └─────────┘  │
│  test in isolation       │          │  ┌─────────┐  │
└──────────────────────────┘          │  │Subgraph │  │
                                      │  │ B       │  │
Problems:                             │  └─────────┘  │
- Monolithic state pollution          └──────────────┘
- Can't reuse components
- Hard to test nodes in isolation     Benefits:
- Naming conflicts across teams       - Isolated state per subgraph
                                      - Composable and reusable
                                      - Team ownership of subgraphs
                                      - Independent testing
```

---

## 11.2 Basic Subgraph — Compile as Node

```python
from langgraph.graph import StateGraph, END, MessagesState
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage

llm = ChatAnthropic(model="claude-sonnet-4-6")

# ── SUBGRAPH ──────────────────────────────────────────────────
class ResearchState(MessagesState):
    research_query: str
    findings: str

def search_web(state: ResearchState) -> dict:
    return {"findings": f"Web results for: {state['research_query']}"}

def summarize_findings(state: ResearchState) -> dict:
    response = llm.invoke(f"Summarize: {state['findings']}")
    return {"messages": [response], "findings": response.content}

research_graph = StateGraph(ResearchState)
research_graph.add_node("search", search_web)
research_graph.add_node("summarize", summarize_findings)
research_graph.set_entry_point("search")
research_graph.add_edge("search", "summarize")
research_graph.add_edge("summarize", END)

research_subgraph = research_graph.compile()

# ── PARENT GRAPH ─────────────────────────────────────────────
class ParentState(MessagesState):
    task: str
    research_output: str

def plan_task(state: ParentState) -> dict:
    return {"messages": [HumanMessage(content=f"Planning: {state['task']}")]}

def format_result(state: ParentState) -> dict:
    return {"messages": [HumanMessage(content=f"Final: {state['research_output']}")]}

parent_graph = StateGraph(ParentState)
parent_graph.add_node("plan", plan_task)
parent_graph.add_node("research", research_subgraph)  # Subgraph as a node!
parent_graph.add_node("format", format_result)

parent_graph.set_entry_point("plan")
parent_graph.add_edge("plan", "research")
parent_graph.add_edge("research", "format")
parent_graph.add_edge("format", END)

app = parent_graph.compile()
```

---

## 11.3 State Schema Transformation

When parent and subgraph state schemas don't match, use a wrapper function:

```python
class ParentState(MessagesState):
    topic: str
    summary: str

class SubgraphState(MessagesState):
    query: str       # Different field name from parent
    result: str      # Different field name from parent

subgraph = subgraph_builder.compile()

def invoke_subgraph(state: ParentState) -> dict:
    """Transform parent state → subgraph input → parent update."""
    # Map parent fields to subgraph fields
    subgraph_input = {
        "messages": state["messages"],
        "query": state["topic"],         # topic → query
        "result": "",
    }
    
    # Run the subgraph
    subgraph_output = subgraph.invoke(subgraph_input)
    
    # Map subgraph output → parent state update
    return {
        "summary": subgraph_output["result"],  # result → summary
        "messages": subgraph_output["messages"],
    }

parent_graph.add_node("research", invoke_subgraph)
```

---

## 11.4 Input/Output Schema on Subgraphs

```python
from typing import TypedDict

class FullSubgraphState(TypedDict):
    query: str           # Input
    search_results: list  # Internal
    llm_calls: int       # Internal counter
    summary: str         # Output

class SubgraphInput(TypedDict):
    query: str

class SubgraphOutput(TypedDict):
    summary: str

subgraph = subgraph_builder.compile(
    # These schemas restrict what the parent sees
    # input_schema=SubgraphInput,    # Only accepts 'query'
    # output_schema=SubgraphOutput   # Only returns 'summary'
)

# Alternatively, use the graph constructor:
subgraph_builder = StateGraph(
    FullSubgraphState,
    input=SubgraphInput,     # Parent only needs to provide 'query'
    output=SubgraphOutput    # Parent only receives 'summary'
)
```

---

## 11.5 Shared State Between Parent and Subgraph

When subgraph state has a superset of parent state fields, LangGraph automatically maps the shared fields:

```python
class ParentState(MessagesState):
    shared_context: str  # This field is shared

class SubgraphState(MessagesState):
    shared_context: str  # Same name — auto-mapped
    internal_field: str  # Subgraph-private

# If both states have "shared_context":
# - Parent passes it to subgraph on invoke
# - Subgraph updates to it flow back to parent
# This is the simplest composition pattern
```

---

## 11.6 Checkpointing in Subgraphs

```python
from langgraph.checkpoint.memory import MemorySaver

# Parent checkpointer is SHARED with subgraphs by default
parent_checkpointer = MemorySaver()

# The subgraph inherits the parent's checkpointer
# Each subgraph invocation gets its own checkpoint namespace
parent_app = parent_graph.compile(checkpointer=parent_checkpointer)

# You can give a subgraph its own checkpointer (isolated)
# subgraph_app = subgraph_builder.compile(checkpointer=MemorySaver())
# This creates independent checkpointing hierarchies
```

---

## 11.7 Reusable Agent Component Pattern

```python
from langchain_core.tools import tool
from langgraph.prebuilt import ToolNode, create_react_agent

# create_react_agent is a prebuilt subgraph factory
# Returns a compiled graph that implements a ReAct agent loop

@tool
def search(query: str) -> str:
    """Search the web."""
    return f"Results for {query}"

@tool
def calculate(expr: str) -> str:
    """Calculate a math expression."""
    return str(eval(expr))

# Creates a fully working ReAct agent as a compiled subgraph
research_agent = create_react_agent(
    model=ChatAnthropic(model="claude-sonnet-4-6"),
    tools=[search, calculate],
    state_modifier="You are a research specialist.",  # System prompt
)

# Use as a subgraph node
parent_graph.add_node("researcher", research_agent)
```

---

## 11.8 Streaming from Subgraphs

```python
# By default, astream_events from parent ALSO includes subgraph events
# Use subgraphs=True (default in v2)

async for event in parent_app.astream_events(
    input,
    config=config,
    version="v2",
    subgraphs=True  # Include events from all nested subgraphs (default True)
):
    # Events from subgraphs include their namespace in parent_ids
    if event["event"] == "on_chat_model_stream":
        print(event["data"]["chunk"].content, end="")

# Filter to only parent graph events (exclude subgraph noise):
async for event in parent_app.astream_events(
    input, config=config, version="v2",
    subgraphs=False  # Only parent graph events
):
    pass
```

---

## 11.9 Multi-Team Graph Composition

```python
# Team A owns the research subgraph
# Team B owns the writing subgraph
# Team C owns the parent orchestrator

# Each team defines their own state and tests independently
# The orchestrator wires them together with schema adapters

# research_subgraph.py (Team A)
research_app = research_graph.compile()

# writing_subgraph.py (Team B)
writing_app = writing_graph.compile()

# orchestrator.py (Team C)
class OrchestratorState(MessagesState):
    topic: str
    research_output: str
    final_article: str

def research_adapter(state: OrchestratorState) -> dict:
    result = research_app.invoke({"query": state["topic"], "messages": []})
    return {"research_output": result["summary"]}

def writing_adapter(state: OrchestratorState) -> dict:
    result = writing_app.invoke({
        "content": state["research_output"],
        "messages": []
    })
    return {"final_article": result["article"]}

orchestrator = StateGraph(OrchestratorState)
orchestrator.add_node("research", research_adapter)
orchestrator.add_node("write", writing_adapter)
orchestrator.set_entry_point("research")
orchestrator.add_edge("research", "write")
orchestrator.add_edge("write", END)
```

---

## Key Insights

1. **A compiled graph IS a Runnable** — `compiled_graph.invoke(input)` works just like any other node function. Wrap it in a function to adapt state schemas.
2. **Shared field names = automatic mapping** — if parent and subgraph states share field names, LangGraph maps them automatically. Use this for `messages`.
3. **`create_react_agent` is just a subgraph factory** — it returns a compiled `StateGraph(MessagesState)`. You can add nodes before or after it in a parent graph.
4. **Subgraphs share the parent's checkpointer** — by default. This means the full execution trace (including subgraph steps) is persisted under the parent's thread_id.
5. **Test subgraphs in isolation** — invoke them directly with `subgraph.invoke({"field": value})` during development. This is the main reason to build with subgraphs.

---

*Prev: [[10_STREAMING]] | Next: [[12_MULTI_AGENT_PATTERNS]]*
