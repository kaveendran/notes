# 04 — Tools & Toolkits: Tool Creation, Binding, ToolNode

> **Tools** are how LLMs act on the world. This note covers every way to define tools in LangChain, bind them to models, execute them, and wire them into LangGraph's `ToolNode` for agentic loops.

---

## 4.1 The @tool Decorator (Simplest)

```python
from langchain_core.tools import tool

@tool
def get_weather(city: str) -> str:
    """Get the current weather for a city.
    
    Args:
        city: The city name (e.g., "London", "New York")
    
    Returns:
        A string describing current weather conditions.
    """
    # Real implementation would call a weather API
    return f"Weather in {city}: 22°C, partly cloudy"

# The decorator extracts:
print(get_weather.name)         # "get_weather"
print(get_weather.description)  # The docstring
print(get_weather.args_schema)  # Pydantic schema from type hints

# Direct invocation
result = get_weather.invoke({"city": "London"})
print(result)  # "Weather in London: 22°C, partly cloudy"
```

### Tool with complex inputs

```python
from typing import Optional
from langchain_core.tools import tool

@tool
def search_database(
    query: str,
    table: str,
    limit: int = 10,
    filter_active: Optional[bool] = None
) -> list[dict]:
    """Search the database for records matching a query.
    
    Args:
        query: Search terms to match against record fields
        table: Database table to search ("users", "orders", "products")
        limit: Maximum number of results to return (default 10)
        filter_active: If True, only active records. If False, only inactive.
    
    Returns:
        List of matching records as dictionaries.
    """
    # Implementation...
    return [{"id": 1, "name": "Alice", "status": "active"}]

print(search_database.args_schema.schema())
# Full JSON schema with all fields, types, and descriptions
```

---

## 4.2 StructuredTool (More Control)

```python
from langchain_core.tools import StructuredTool
from pydantic import BaseModel, Field

class WebSearchInput(BaseModel):
    query: str = Field(description="Search query to look up")
    num_results: int = Field(default=5, description="Number of results to return", ge=1, le=20)
    
def web_search_fn(query: str, num_results: int = 5) -> str:
    """Execute a web search."""
    # Real implementation
    return f"Top {num_results} results for '{query}': ..."

web_search = StructuredTool(
    name="web_search",
    description="Search the web for current information. Use for facts, news, or anything requiring up-to-date data.",
    func=web_search_fn,
    args_schema=WebSearchInput,
)

# Or use from_function
web_search = StructuredTool.from_function(
    func=web_search_fn,
    name="web_search",
    description="Search the web for current information.",
    args_schema=WebSearchInput,
)
```

---

## 4.3 Async Tools

```python
from langchain_core.tools import tool
import aiohttp

@tool
async def fetch_url(url: str) -> str:
    """Fetch the content of a URL.
    
    Args:
        url: The URL to fetch
    
    Returns:
        The text content of the page.
    """
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as resp:
            return await resp.text()

# Async invocation
import asyncio
result = asyncio.run(fetch_url.ainvoke({"url": "https://example.com"}))
```

---

## 4.4 Binding Tools to Models

```python
from langchain_anthropic import ChatAnthropic
from langchain_core.tools import tool

llm = ChatAnthropic(model="claude-sonnet-4-6")

@tool
def calculator(expression: str) -> float:
    """Evaluate a mathematical expression. e.g., '2 + 2 * 3'"""
    return eval(expression)  # Use safer parser in production

@tool
def get_time() -> str:
    """Get the current date and time."""
    from datetime import datetime
    return datetime.now().isoformat()

# Bind tools to model — model will now know about these tools
llm_with_tools = llm.bind_tools([calculator, get_time])

# The model can now return tool calls
response = llm_with_tools.invoke("What is 42 * 17 + 8?")

if response.tool_calls:
    for tool_call in response.tool_calls:
        print(tool_call["name"])  # "calculator"
        print(tool_call["args"])  # {"expression": "42 * 17 + 8"}
```

### Forcing tool use

```python
# Force the model to always call a specific tool
llm_forced = llm.bind_tools(
    [calculator, get_time],
    tool_choice="calculator"  # Must call calculator
)

# Or force any tool (not free text)
llm_forced_any = llm.bind_tools(
    [calculator, get_time],
    tool_choice="any"  # Must call one of the tools
)
```

---

## 4.5 Manual Tool Execution Loop

```python
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage, ToolMessage
from langchain_core.tools import tool

llm = ChatAnthropic(model="claude-sonnet-4-6")

@tool
def get_stock_price(ticker: str) -> str:
    """Get the current stock price for a ticker symbol."""
    prices = {"AAPL": 185.42, "GOOG": 172.81, "MSFT": 415.33}
    price = prices.get(ticker.upper(), "Unknown ticker")
    return f"{ticker}: ${price}"

tools = [get_stock_price]
tool_map = {t.name: t for t in tools}
llm_with_tools = llm.bind_tools(tools)

def run_agent(user_message: str) -> str:
    messages = [HumanMessage(content=user_message)]
    
    while True:
        response = llm_with_tools.invoke(messages)
        messages.append(response)
        
        # No tool calls → we're done
        if not response.tool_calls:
            return response.content
        
        # Execute each tool call
        for tc in response.tool_calls:
            tool = tool_map[tc["name"]]
            result = tool.invoke(tc["args"])
            messages.append(ToolMessage(
                content=str(result),
                tool_call_id=tc["id"]
            ))
        # Loop back to get the model's next response

answer = run_agent("What are the current prices for AAPL and MSFT?")
```

---

## 4.6 ToolNode (LangGraph's Built-in Tool Executor)

`ToolNode` is LangGraph's prebuilt tool executor. It takes a list of tools and automatically:
- Reads `tool_calls` from the last `AIMessage`
- Executes each tool in parallel
- Returns `ToolMessage` results

```python
from langgraph.prebuilt import ToolNode
from langchain_core.tools import tool

@tool
def search(query: str) -> str:
    """Search for information."""
    return f"Results for: {query}"

@tool  
def calculate(expression: str) -> str:
    """Calculate a math expression."""
    return str(eval(expression))

tools = [search, calculate]
tool_node = ToolNode(tools)

# ToolNode takes a state dict with "messages" key
# and returns {"messages": [ToolMessage, ...]}
from langchain_core.messages import AIMessage

state = {
    "messages": [
        AIMessage(
            content="",
            tool_calls=[
                {"name": "search", "args": {"query": "Python docs"}, "id": "1", "type": "tool_call"},
                {"name": "calculate", "args": {"expression": "2+2"}, "id": "2", "type": "tool_call"},
            ]
        )
    ]
}

result = tool_node.invoke(state)
# result["messages"] contains two ToolMessages
for msg in result["messages"]:
    print(msg.tool_call_id, msg.content)
```

---

## 4.7 Complete ReAct Agent with ToolNode

```python
from typing import Annotated
from typing_extensions import TypedDict
from langgraph.graph import StateGraph, END
from langgraph.prebuilt import ToolNode
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import BaseMessage, HumanMessage
from langchain_core.tools import tool
import operator

# 1. Define tools
@tool
def web_search(query: str) -> str:
    """Search the web for current information."""
    return f"[Search results for '{query}']"

@tool
def code_interpreter(code: str) -> str:
    """Execute Python code and return the result."""
    try:
        import io, contextlib
        f = io.StringIO()
        with contextlib.redirect_stdout(f):
            exec(code)
        return f.getvalue() or "Code executed successfully (no output)"
    except Exception as e:
        return f"Error: {e}"

tools = [web_search, code_interpreter]

# 2. Model with tools bound
llm = ChatAnthropic(model="claude-sonnet-4-6").bind_tools(tools)

# 3. State
class AgentState(TypedDict):
    messages: Annotated[list[BaseMessage], operator.add]

# 4. Agent node
def agent(state: AgentState) -> dict:
    response = llm.invoke(state["messages"])
    return {"messages": [response]}

# 5. Routing function
def should_continue(state: AgentState) -> str:
    last_message = state["messages"][-1]
    if last_message.tool_calls:
        return "tools"
    return END

# 6. Build graph
tool_node = ToolNode(tools)

graph = StateGraph(AgentState)
graph.add_node("agent", agent)
graph.add_node("tools", tool_node)
graph.set_entry_point("agent")
graph.add_conditional_edges("agent", should_continue)
graph.add_edge("tools", "agent")

app = graph.compile()

# 7. Run
result = app.invoke({
    "messages": [HumanMessage(content="Search for LangGraph and then calculate 42 * 17")]
})

for msg in result["messages"]:
    print(f"{type(msg).__name__}: {msg.content[:100] if msg.content else '[tool call]'}")
```

---

## 4.8 Tool Error Handling

```python
from langchain_core.tools import tool, ToolException

@tool
def divide(a: float, b: float) -> float:
    """Divide a by b.
    
    Args:
        a: Numerator
        b: Denominator (must not be zero)
    """
    if b == 0:
        raise ToolException("Cannot divide by zero. Please provide a non-zero denominator.")
    return a / b

# ToolNode handles ToolException gracefully:
# It passes the error message back to the model as a ToolMessage
# so the model can recover and try again

# You can also configure ToolNode's error handling
tool_node = ToolNode(
    tools=[divide],
    handle_tool_errors=True  # Default: converts exceptions to error messages
)

# Or handle errors in the tool itself
@tool
def safe_divide(a: float, b: float) -> str:
    """Divide a by b, returning an error message if b is zero."""
    if b == 0:
        return "Error: division by zero — please provide a non-zero denominator"
    return f"{a} / {b} = {a/b:.4f}"
```

---

## 4.9 Toolkits (Pre-built Tool Collections)

LangChain community provides pre-built toolkits for common services:

```python
# GitHub toolkit
from langchain_community.agent_toolkits import GitHubToolkit
from langchain_community.utilities.github import GitHubAPIWrapper

github = GitHubAPIWrapper()
toolkit = GitHubToolkit.from_github_api_wrapper(github)
tools = toolkit.get_tools()
# Tools: create_file, read_file, update_file, list_issues, create_issue, etc.

# SQL toolkit (for database Q&A)
from langchain_community.agent_toolkits import SQLDatabaseToolkit
from langchain_community.utilities import SQLDatabase
from langchain_openai import ChatOpenAI

db = SQLDatabase.from_uri("sqlite:///my_database.db")
llm = ChatOpenAI(model="gpt-4o")
sql_toolkit = SQLDatabaseToolkit(db=db, llm=llm)
tools = sql_toolkit.get_tools()
# Tools: sql_db_query, sql_db_schema, sql_db_list_tables, sql_db_query_checker

# Filesystem toolkit
from langchain_community.agent_toolkits import FileManagementToolkit

file_tools = FileManagementToolkit(
    root_dir="/safe/sandbox/directory"  # Restricts all file ops to this dir
).get_tools()
# Tools: read_file, write_file, list_directory, copy_file, move_file, etc.
```

---

## Key Insights

1. **`@tool` docstring IS the tool description** — the LLM reads it to decide when to use the tool. Write it for the LLM, not for humans. Be specific about what it accepts and returns.
2. **`ToolNode` runs tools in parallel** — if the model calls 3 tools at once, `ToolNode` executes all 3 concurrently and returns all results in one round trip.
3. **`bind_tools()` vs `bind_tools(tool_choice=)`** — default lets the model decide; `tool_choice="any"` forces tool use; `tool_choice="tool_name"` forces a specific tool.
4. **Always put tools in a dict for manual loops** — `{t.name: t for t in tools}` so you can dispatch by name from `tool_call["name"]`.
5. **ToolException → recoverable error** — raise it inside a tool and `ToolNode` will send the error as a ToolMessage so the model can adapt. Don't silently fail.

---

*Prev: [[03_RETRIEVERS_AND_RAG]] | Next: [[05_LANGGRAPH_FOUNDATIONS]]*
