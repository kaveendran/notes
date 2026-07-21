# 05 — LangGraph Foundations: StateGraph, Nodes, Edges, Compile, Invoke

> **LangGraph** turns agent control flow into a directed graph — nodes do work, edges define the flow, state carries data between them. Everything else is built on these three primitives.

---

## 5.1 The Core Mental Model

```
State = the data flowing through the graph (a TypedDict)
Node  = a Python function that reads state and returns partial state updates
Edge  = a connection between nodes (fixed or conditional)

graph.compile() → an "app" that is itself a Runnable (invoke/stream/batch)
```

The key insight: **nodes never modify state directly — they return partial updates** and LangGraph merges them.

---

## 5.2 Minimal Graph (Hello World)

```python
from typing import TypedDict
from langgraph.graph import StateGraph, END

# 1. Define state
class SimpleState(TypedDict):
    message: str
    count: int

# 2. Define nodes (functions that take state, return partial state)
def increment(state: SimpleState) -> dict:
    return {"count": state["count"] + 1}

def shout(state: SimpleState) -> dict:
    return {"message": state["message"].upper()}

# 3. Build graph
graph = StateGraph(SimpleState)

graph.add_node("increment", increment)
graph.add_node("shout", shout)

# 4. Define edges
graph.set_entry_point("increment")   # Where execution starts
graph.add_edge("increment", "shout") # increment → shout
graph.add_edge("shout", END)         # shout → done

# 5. Compile
app = graph.compile()

# 6. Invoke
result = app.invoke({"message": "hello world", "count": 0})
print(result)
# {"message": "HELLO WORLD", "count": 1}
```

---

## 5.3 Node Anatomy

A node is any Python callable that:
- Takes the full state as input
- Returns a **dict** with only the keys to update (partial update)

```python
# Node as a plain function
def my_node(state: MyState) -> dict:
    # Read from state
    data = state["some_field"]
    
    # Do work
    result = do_something(data)
    
    # Return ONLY the keys you want to update
    # Unmentioned keys are preserved as-is
    return {"processed": result}

# Node as a class (useful when node needs initialisation)
class LLMNode:
    def __init__(self, model: str):
        self.llm = ChatAnthropic(model=model)
    
    def __call__(self, state: MyState) -> dict:
        response = self.llm.invoke(state["messages"])
        return {"messages": [response]}

# Register both
graph.add_node("process", my_node)
graph.add_node("llm", LLMNode("claude-sonnet-4-6"))
```

### The START and END sentinels

```python
from langgraph.graph import StateGraph, START, END

# START is the virtual entry point — use with add_edge for explicit entry
graph.add_edge(START, "first_node")  # Equivalent to set_entry_point

# END is the terminal node — execution stops when this is reached
graph.add_edge("last_node", END)

# Multiple paths can lead to END
graph.add_edge("success_path", END)
graph.add_edge("error_path", END)
```

---

## 5.4 Edge Types

### Fixed edge (always)
```python
graph.add_edge("node_a", "node_b")  # Always goes A → B
```

### Conditional edge (dynamic routing)
```python
def routing_function(state: MyState) -> str:
    if state["error"]:
        return "error_handler"
    elif state["needs_review"]:
        return "reviewer"
    else:
        return END  # Return END string or the node name

graph.add_conditional_edges(
    "processor",           # Source node
    routing_function,      # Function that returns the next node name
    # Optional: map return values to node names
    {
        "error_handler": "error_handler",
        "reviewer": "reviewer",
        END: END
    }
)
```

---

## 5.5 Compile Options

```python
from langgraph.checkpoint.memory import MemorySaver

# Basic compile
app = graph.compile()

# With persistence (memory checkpointing)
checkpointer = MemorySaver()
app = graph.compile(checkpointer=checkpointer)

# With interrupt points (human-in-the-loop)
app = graph.compile(
    checkpointer=checkpointer,
    interrupt_before=["review_node"],  # Pause BEFORE this node
    interrupt_after=["generate_node"],  # Pause AFTER this node
)
```

---

## 5.6 Invocation Methods

```python
# Synchronous invoke — returns final state
final_state = app.invoke(
    {"messages": [HumanMessage(content="Hello")]},
    config={"configurable": {"thread_id": "session_42"}}
)

# Async invoke
import asyncio
final_state = asyncio.run(
    app.ainvoke(
        {"messages": [HumanMessage(content="Hello")]},
        config={"configurable": {"thread_id": "session_42"}}
    )
)

# Stream — yields state after each node
for step in app.stream(
    {"messages": [HumanMessage(content="Hello")]},
    config={"configurable": {"thread_id": "session_42"}}
):
    # step is a dict: {node_name: state_update}
    for node_name, state_update in step.items():
        print(f"[{node_name}] updated: {list(state_update.keys())}")

# Streaming with output_mode="values" (full state each step)
for state in app.stream(
    input,
    config=config,
    stream_mode="values"  # Full state after each node (not just the delta)
):
    print(state)
```

---

## 5.7 Graph Introspection

```python
# Draw the graph (ASCII)
app.get_graph().print_ascii()

# Get nodes and edges
graph_data = app.get_graph()
print(graph_data.nodes)   # All node names
print(graph_data.edges)   # All edges

# Visualise as PNG (needs graphviz)
from IPython.display import Image
Image(app.get_graph().draw_mermaid_png())
```

---

## 5.8 Complete Example: Document Summarisation Pipeline

```python
from typing import TypedDict, Optional
from langgraph.graph import StateGraph, END
from langchain_anthropic import ChatAnthropic
from langchain_core.prompts import ChatPromptTemplate

llm = ChatAnthropic(model="claude-sonnet-4-6")

class DocState(TypedDict):
    document: str           # Input
    word_count: int         # Computed
    summary: Optional[str]  # Output
    key_points: Optional[list[str]]
    is_long: bool           # Routing flag

def analyze(state: DocState) -> dict:
    words = len(state["document"].split())
    return {
        "word_count": words,
        "is_long": words > 500
    }

def summarize_short(state: DocState) -> dict:
    prompt = f"Summarize in 2 sentences:\n\n{state['document']}"
    result = llm.invoke(prompt)
    return {"summary": result.content}

def summarize_long(state: DocState) -> dict:
    prompt = f"Summarize in 5 sentences with key points:\n\n{state['document']}"
    result = llm.invoke(prompt)
    return {"summary": result.content}

def extract_key_points(state: DocState) -> dict:
    prompt = f"List 3-5 key points as bullet points:\n\n{state['document']}"
    result = llm.invoke(prompt)
    points = [line.strip() for line in result.content.split("\n") if line.strip().startswith("•")]
    return {"key_points": points}

def route_by_length(state: DocState) -> str:
    return "summarize_long" if state["is_long"] else "summarize_short"

# Build
graph = StateGraph(DocState)
graph.add_node("analyze", analyze)
graph.add_node("summarize_short", summarize_short)
graph.add_node("summarize_long", summarize_long)
graph.add_node("extract_key_points", extract_key_points)

graph.set_entry_point("analyze")
graph.add_conditional_edges("analyze", route_by_length)
graph.add_edge("summarize_short", "extract_key_points")
graph.add_edge("summarize_long", "extract_key_points")
graph.add_edge("extract_key_points", END)

app = graph.compile()

result = app.invoke({
    "document": "Your document text here...",
    "word_count": 0,
    "summary": None,
    "key_points": None,
    "is_long": False,
})

print(result["summary"])
print(result["key_points"])
```

---

## Key Insights

1. **Nodes return partial updates, not full state** — return `{"key": value}` for only what changed. LangGraph merges it with the existing state.
2. **`END` is a string sentinel** — return `END` from routing functions and use `graph.add_edge("node", END)`. It's imported from `langgraph.graph`.
3. **`compile()` locks the graph** — once compiled, the structure is frozen. Mutate the graph before compiling.
4. **`app.invoke()` returns final state** — it runs the entire graph to completion and returns the final state dict (not a message, not a string).
5. **State is the API** — the TypedDict you define IS the interface between every node. Design it carefully; everything flows through it.

---

*Prev: [[04_TOOLS_AND_TOOLKITS]] | Next: [[06_STATE_DESIGN]]*
