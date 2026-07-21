# 06 — State Design: TypedDict, Reducers, MessagesState, Channels

> **State design is the most important architectural decision in LangGraph.** The state TypedDict is the API between every node. Design it wrong and you rewrite everything.

---

## 6.1 Basic TypedDict State

```python
from typing import TypedDict, Optional, Literal

class AgentState(TypedDict):
    # Input fields (set at invocation)
    user_query: str
    user_id: str
    
    # Working fields (built up during execution)
    retrieved_docs: list[str]
    tool_outputs: list[dict]
    
    # Control fields (for routing)
    current_step: str
    needs_escalation: bool
    error: Optional[str]
    
    # Output fields
    final_answer: Optional[str]
    confidence: Literal["high", "medium", "low"]
```

**Rule:** every field that any node reads or writes must be declared. Optional fields need a default or `None`.

---

## 6.2 Reducers — How State Updates Are Merged

By default, each field in state is **overwritten** on update. Reducers let you control merge behaviour.

```python
from typing import Annotated
import operator

class State(TypedDict):
    # Default (overwrite): last write wins
    current_answer: str
    
    # Annotated with reducer: custom merge logic
    all_answers: Annotated[list[str], operator.add]   # List concatenation
    total_count: Annotated[int, operator.add]          # Integer addition
    
    # Custom reducer function
    errors: Annotated[list[str], lambda old, new: list(set(old + new))]
```

### How reducers work in practice

```python
# Without reducer (overwrite):
# Node A returns {"current_answer": "foo"}
# Node B returns {"current_answer": "bar"}
# Final: {"current_answer": "bar"}  ← A's value lost

# With operator.add reducer:
# Node A returns {"all_answers": ["foo"]}
# Node B returns {"all_answers": ["bar"]}
# Final: {"all_answers": ["foo", "bar"]}  ← both preserved

# This matters for parallel branches — without a reducer,
# parallel nodes that update the same field will race and lose data
```

---

## 6.3 MessagesState — The Standard for Agents

`MessagesState` is LangGraph's built-in state for agent conversation patterns. It uses `add_messages` reducer which handles de-duplication and proper message ordering.

```python
from langgraph.graph import MessagesState

# MessagesState is equivalent to:
# class MessagesState(TypedDict):
#     messages: Annotated[list[BaseMessage], add_messages]

# add_messages reducer:
# - Appends new messages to the list
# - De-duplicates by message ID (for updates)
# - Handles HumanMessage, AIMessage, ToolMessage correctly
```

### Using MessagesState

```python
from langgraph.graph import StateGraph, END, MessagesState
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage, SystemMessage
from langgraph.prebuilt import ToolNode
from langchain_core.tools import tool

llm = ChatAnthropic(model="claude-sonnet-4-6")

@tool
def get_time() -> str:
    """Get current time."""
    from datetime import datetime
    return datetime.now().strftime("%H:%M:%S")

tools = [get_time]
llm_with_tools = llm.bind_tools(tools)
tool_node = ToolNode(tools)

def agent(state: MessagesState) -> dict:
    # Prepend system message if not already there
    messages = state["messages"]
    if not messages or not isinstance(messages[0], SystemMessage):
        messages = [SystemMessage(content="You are a helpful assistant.")] + messages
    
    response = llm_with_tools.invoke(messages)
    return {"messages": [response]}

def should_continue(state: MessagesState) -> str:
    if state["messages"][-1].tool_calls:
        return "tools"
    return END

graph = StateGraph(MessagesState)
graph.add_node("agent", agent)
graph.add_node("tools", tool_node)
graph.set_entry_point("agent")
graph.add_conditional_edges("agent", should_continue)
graph.add_edge("tools", "agent")

app = graph.compile()

result = app.invoke({
    "messages": [HumanMessage(content="What time is it?")]
})
print(result["messages"][-1].content)
```

---

## 6.4 Extending MessagesState

Add custom fields on top of the messages list:

```python
from langgraph.graph import MessagesState
from typing import TypedDict, Annotated, Optional
import operator

class EnhancedState(MessagesState):
    # MessagesState already has: messages: Annotated[list, add_messages]
    
    # Add your fields
    user_id: str
    session_start: str
    tool_calls_made: Annotated[int, operator.add]  # Count tool invocations
    retrieved_docs: Annotated[list[str], operator.add]  # Accumulate docs
    final_answer: Optional[str]
    
    # Metadata for observability
    total_tokens: Annotated[int, operator.add]
```

---

## 6.5 Custom Reducer Functions

```python
from typing import Annotated

# Keep only the most recent N items
def keep_last_5(old: list, new: list) -> list:
    combined = old + new
    return combined[-5:]

# Merge dicts (new values win on conflict)
def merge_dicts(old: dict, new: dict) -> dict:
    return {**old, **new}

# Max value reducer
def take_max(old: float, new: float) -> float:
    return max(old, new)

class State(TypedDict):
    recent_messages: Annotated[list[str], keep_last_5]
    metadata: Annotated[dict, merge_dicts]
    best_score: Annotated[float, take_max]
```

---

## 6.6 Input and Output Schema

Control what the compiled graph accepts as input and what it returns:

```python
from typing import TypedDict

class FullState(TypedDict):
    query: str          # User provides this
    user_id: str        # User provides this
    retrieved_docs: list  # Internal working state
    llm_calls: int       # Internal counter
    answer: str          # Final output
    cost_usd: float      # Final output

# Define separate input/output schemas
class InputSchema(TypedDict):
    query: str
    user_id: str

class OutputSchema(TypedDict):
    answer: str
    cost_usd: float

graph = StateGraph(
    FullState,
    input=InputSchema,   # Graph only accepts these keys
    output=OutputSchema  # Graph only returns these keys
)

# Now:
# app.invoke({"query": "...", "user_id": "..."})  ← clean input
# result  →  {"answer": "...", "cost_usd": 0.004}  ← clean output
```

---

## 6.7 State with Pydantic (Type Validation)

```python
from pydantic import BaseModel, Field
from langgraph.graph import StateGraph

class ValidatedState(BaseModel):
    query: str = Field(min_length=1, max_length=1000)
    temperature: float = Field(default=0.0, ge=0.0, le=2.0)
    messages: list = Field(default_factory=list)
    max_iterations: int = Field(default=10, ge=1, le=50)

# LangGraph supports Pydantic models as state
graph = StateGraph(ValidatedState)
# State updates are automatically validated
```

---

## 6.8 Channels (Advanced State Control)

Channels are the low-level mechanism behind reducers. You usually don't need them directly, but understanding them explains reducer behavior.

```python
from langgraph.channels import LastValue, Topic, EphemeralValue

# LastValue (default) — stores one value, overwritten each update
# Topic — append-only, like a list with add reducer
# EphemeralValue — cleared after each superstep (like a buffer)

from langgraph.graph.state import StateGraph

# Using channels directly (rare — prefer TypedDict + Annotated)
from typing import Annotated
from langgraph.channels import BinaryOperatorAggregate

# BinaryOperatorAggregate is what Annotated[X, operator.add] uses internally
```

---

## 6.9 State Design Checklist

```
State field categories:
├── Input fields        — Set once at invoke(), never modified
│   └── user_query, config, session_id
├── Accumulator fields  — Use reducer (operator.add)
│   └── messages, retrieved_docs, tool_outputs, token_counts
├── Singleton fields    — Overwrite (no reducer needed)
│   └── current_answer, last_error, status
├── Control fields      — For routing decisions
│   └── needs_escalation, retry_count, quality_score
└── Output fields       — Final state exposed to caller
    └── final_answer, report, cost

Reducer decision tree:
- Is this a list that multiple nodes might append to?  → operator.add
- Is this a counter?                                    → operator.add
- Is this a "latest value wins" field?                  → no reducer (default)
- Is this a dict that gets enriched incrementally?      → merge_dicts reducer
- Do parallel branches write to this field?             → MUST have a reducer
```

---

## Key Insights

1. **Parallel branches require reducers** — if two branches both update `retrieved_docs`, the last one to finish overwrites the other. Use `Annotated[list, operator.add]`.
2. **`MessagesState` uses `add_messages` not `operator.add`** — `add_messages` is smarter: it handles message ID deduplication and knows about message types.
3. **Design state for observability** — add `tool_calls_made: Annotated[int, operator.add]` and `total_tokens: Annotated[int, operator.add]` from day one. Trivial to add, invaluable later.
4. **Input/output schema makes your graph a clean API** — callers don't see internal working state, and you can change internals without breaking the interface.
5. **TypedDict fields must all be present at invocation** — OR use `total=False` to make all fields optional, then check `state.get("field")` in nodes.

---

*Prev: [[05_LANGGRAPH_FOUNDATIONS]] | Next: [[07_ROUTING_AND_CONTROL_FLOW]]*
