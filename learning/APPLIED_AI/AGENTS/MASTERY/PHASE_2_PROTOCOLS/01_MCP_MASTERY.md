# Phase 2 — Protocol Mastery: MCP (Model Context Protocol)

> **The core question**: When an agent needs to use a tool, how does it communicate with that tool in a standardized way? MCP is Anthropic's answer — an open protocol that defines exactly how any LLM can connect to any data source or tool without custom integration code.

---

## 2.1 The Problem Before MCP

Before MCP (pre-November 2024), connecting an LLM to tools meant:
- Writing custom integration code for every tool
- Different APIs for different frameworks (LangChain vs LlamaIndex vs raw API)
- No standardization — a tool built for GPT-4 didn't work with Claude
- "N×M problem": N models × M tools = N×M integration points

MCP solves this with a single standard: any MCP-compatible client (LLM application) + any MCP server (tool) = it works.

---

## 2.2 MCP Architecture

```
┌────────────────────────────────────────────────────────────┐
│                     HOST APPLICATION                        │
│  (Claude Desktop, Claude Code, your agent app)              │
│                                                             │
│  ┌──────────────┐         ┌──────────────────────────────┐ │
│  │  LLM (Claude) │◄───────►│      MCP CLIENT              │ │
│  │               │         │                              │ │
│  │  Uses tool    │         │  Protocol layer              │ │
│  │  results      │         │  (JSON-RPC 2.0 over stdio    │ │
│  └──────────────┘         │   or SSE)                    │ │
│                            └───────────────┬─────────────┘ │
└────────────────────────────────────────────│───────────────┘
                                             │ MCP Protocol
                    ┌────────────────────────▼──────────────┐
                    │           MCP SERVER                   │
                    │                                       │
                    │  ┌──────────┐ ┌────────┐ ┌────────┐   │
                    │  │  Tools   │ │ Prompts│ │  Res.  │   │
                    │  │          │ │        │ │        │   │
                    │  │ execute()│ │ get()  │ │ read() │   │
                    │  └──────────┘ └────────┘ └────────┘   │
                    │                                       │
                    │  [Filesystem] [Database] [Web API]    │
                    └───────────────────────────────────────┘
```

### Three primitives

| Primitive | What it is | Example |
|-----------|-----------|---------|
| **Tools** | Functions the LLM can call | `search(query)`, `create_file(path, content)` |
| **Resources** | Data the LLM can read | File contents, database rows, API responses |
| **Prompts** | Reusable prompt templates | "Summarize this document", "Debug this code" |

---

## 2.3 Building Your First MCP Server

```python
# weather_server.py
import asyncio
import httpx
from mcp.server import Server
from mcp.server.stdio import stdio_server
from mcp import types

# Initialize the MCP server
app = Server("weather-service")

@app.list_tools()
async def list_tools() -> list[types.Tool]:
    """Tell the MCP client what tools are available."""
    return [
        types.Tool(
            name="get_weather",
            description="Get current weather for a city",
            inputSchema={
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "City name (e.g., 'London', 'New York')"
                    },
                    "units": {
                        "type": "string",
                        "enum": ["celsius", "fahrenheit"],
                        "default": "celsius"
                    }
                },
                "required": ["city"]
            }
        ),
        types.Tool(
            name="get_forecast",
            description="Get 5-day weather forecast for a city",
            inputSchema={
                "type": "object",
                "properties": {
                    "city": {"type": "string"},
                    "days": {"type": "integer", "minimum": 1, "maximum": 7, "default": 5}
                },
                "required": ["city"]
            }
        )
    ]

@app.call_tool()
async def call_tool(name: str, arguments: dict) -> list[types.TextContent]:
    """Execute a tool call."""
    
    if name == "get_weather":
        city = arguments["city"]
        units = arguments.get("units", "celsius")
        
        # Call a real weather API
        async with httpx.AsyncClient() as client:
            try:
                # Using Open-Meteo (free, no API key needed)
                # First, geocode the city
                geo_response = await client.get(
                    "https://geocoding-api.open-meteo.com/v1/search",
                    params={"name": city, "count": 1}
                )
                geo_data = geo_response.json()
                
                if not geo_data.get("results"):
                    return [types.TextContent(
                        type="text",
                        text=f"City '{city}' not found."
                    )]
                
                location = geo_data["results"][0]
                lat, lon = location["latitude"], location["longitude"]
                
                # Get weather
                weather_response = await client.get(
                    "https://api.open-meteo.com/v1/forecast",
                    params={
                        "latitude": lat,
                        "longitude": lon,
                        "current": "temperature_2m,wind_speed_10m,weather_code",
                        "temperature_unit": "celsius" if units == "celsius" else "fahrenheit"
                    }
                )
                weather = weather_response.json()
                current = weather["current"]
                
                result = f"""Weather in {city}:
Temperature: {current['temperature_2m']}°{'C' if units == 'celsius' else 'F'}
Wind Speed: {current['wind_speed_10m']} km/h
Conditions: {_weather_code_to_desc(current['weather_code'])}"""
                
            except Exception as e:
                result = f"Error fetching weather: {str(e)}"
        
        return [types.TextContent(type="text", text=result)]
    
    elif name == "get_forecast":
        # Similar implementation with forecast endpoint
        return [types.TextContent(type="text", text="5-day forecast data here")]
    
    else:
        raise ValueError(f"Unknown tool: {name}")

def _weather_code_to_desc(code: int) -> str:
    codes = {0: "Clear sky", 1: "Mainly clear", 2: "Partly cloudy",
             3: "Overcast", 45: "Foggy", 61: "Slight rain",
             63: "Moderate rain", 65: "Heavy rain", 80: "Rain showers"}
    return codes.get(code, f"Code {code}")

# Add resources
@app.list_resources()
async def list_resources() -> list[types.Resource]:
    return [
        types.Resource(
            uri="weather://cities/top-10",
            name="Top 10 Most Queried Cities",
            description="List of frequently requested cities",
            mimeType="text/plain"
        )
    ]

@app.read_resource()
async def read_resource(uri: str) -> str:
    if uri == "weather://cities/top-10":
        return "London, New York, Tokyo, Paris, Sydney, Dubai, Singapore, Toronto, Berlin, Mumbai"
    raise ValueError(f"Unknown resource: {uri}")

async def main():
    async with stdio_server() as (read_stream, write_stream):
        await app.run(read_stream, write_stream, app.create_initialization_options())

if __name__ == "__main__":
    asyncio.run(main())
```

### Register this server in Claude Desktop

```json
// ~/.config/claude/claude_desktop_config.json (Mac/Linux)
// %APPDATA%\Claude\claude_desktop_config.json (Windows)
{
  "mcpServers": {
    "weather": {
      "command": "python",
      "args": ["C:/path/to/weather_server.py"],
      "env": {}
    }
  }
}
```

---

## 2.4 Building an MCP Client (Using Your Server Programmatically)

```python
# mcp_client.py
import asyncio
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client
from anthropic import Anthropic

async def run_agent_with_mcp(user_message: str, server_path: str):
    """Run Claude as an agent using an MCP server for tools."""
    
    anthropic = Anthropic()
    
    # Connect to MCP server
    server_params = StdioServerParameters(
        command="python",
        args=[server_path],
    )
    
    async with stdio_client(server_params) as (read, write):
        async with ClientSession(read, write) as session:
            # Initialize the session
            await session.initialize()
            
            # Get available tools
            tools_result = await session.list_tools()
            
            # Convert MCP tools to Anthropic tool format
            anthropic_tools = [
                {
                    "name": tool.name,
                    "description": tool.description,
                    "input_schema": tool.inputSchema
                }
                for tool in tools_result.tools
            ]
            
            print(f"Available tools: {[t['name'] for t in anthropic_tools]}")
            
            messages = [{"role": "user", "content": user_message}]
            
            # Agentic loop
            while True:
                response = anthropic.messages.create(
                    model="claude-sonnet-4-6",
                    max_tokens=4096,
                    tools=anthropic_tools,
                    messages=messages
                )
                
                # Check if we're done
                if response.stop_reason == "end_turn":
                    final_text = next(
                        (b.text for b in response.content if hasattr(b, 'text')),
                        "No text response"
                    )
                    return final_text
                
                # Handle tool use
                if response.stop_reason == "tool_use":
                    # Add assistant message with tool calls
                    messages.append({
                        "role": "assistant",
                        "content": response.content
                    })
                    
                    # Execute each tool call
                    tool_results = []
                    for block in response.content:
                        if block.type == "tool_use":
                            print(f"Calling tool: {block.name}({block.input})")
                            
                            # Call tool via MCP
                            result = await session.call_tool(block.name, block.input)
                            
                            tool_results.append({
                                "type": "tool_result",
                                "tool_use_id": block.id,
                                "content": result.content[0].text if result.content else "No result"
                            })
                    
                    # Add tool results to conversation
                    messages.append({
                        "role": "user",
                        "content": tool_results
                    })

async def main():
    result = await run_agent_with_mcp(
        "What's the weather in London and Tokyo? Which is warmer?",
        "weather_server.py"
    )
    print(f"\nFinal Answer: {result}")

asyncio.run(main())
```

---

## 2.5 Advanced MCP Patterns

### Server-Sent Events (SSE) Transport
For web servers instead of stdio:

```python
from mcp.server.sse import SseServerTransport
from starlette.applications import Starlette
from starlette.routing import Route

# Same server code, different transport
sse = SseServerTransport("/messages")

async def handle_sse(request):
    async with sse.connect_sse(request.scope, request.receive, request._send) as streams:
        await app.run(streams[0], streams[1], app.create_initialization_options())

starlette_app = Starlette(routes=[
    Route("/sse", endpoint=handle_sse),
])
```

### Sampling (LLM from within an MCP server)
MCP servers can ask the host application's LLM to do work:

```python
@app.call_tool()
async def call_tool(name: str, arguments: dict) -> list[types.TextContent]:
    if name == "analyze_document":
        # MCP server asks the host LLM to analyze a document
        # (the host pays for the tokens)
        result = await app.request_context.session.create_message(
            messages=[{
                "role": "user",
                "content": {"type": "text", "text": f"Analyze: {arguments['text']}"}
            }],
            maxTokens=512,
            includeContext="none"
        )
        return [types.TextContent(type="text", text=result.content.text)]
```

### Roots (File system access)
Allow servers to know which directories they can access:

```python
@app.list_tools()
async def list_tools() -> list[types.Tool]:
    # Check what roots (directories) are available
    roots = await app.request_context.session.list_roots()
    accessible_paths = [r.uri for r in roots.roots]
    # Only offer file tools if we have root access
    ...
```

---

## 2.6 MCP Security Model

**Key principle**: The user controls what the server can access, not the LLM.

Security checklist for MCP servers:
- Never allow the server to read outside declared roots
- Validate all tool inputs before execution
- Log all tool calls with user ID and timestamp
- Rate limit expensive operations
- Never allow shell execution unless explicitly required

```python
# Safe file server example
import os

ALLOWED_ROOT = "/safe/directory/only"

@app.call_tool()
async def call_tool(name: str, arguments: dict):
    if name == "read_file":
        path = arguments["path"]
        
        # Security: ensure path is within allowed root
        abs_path = os.path.realpath(os.path.join(ALLOWED_ROOT, path))
        if not abs_path.startswith(ALLOWED_ROOT):
            raise ValueError("Path traversal attempt detected")
        
        if not os.path.exists(abs_path):
            raise FileNotFoundError(f"File not found: {path}")
        
        with open(abs_path) as f:
            return [types.TextContent(type="text", text=f.read())]
```

---

## Key Insights

1. **MCP is plumbing, not intelligence** — it standardizes how tools connect, not what they do. You still need to design good tool schemas and handle errors.
2. **SSE vs stdio** — stdio is simpler for local tools; SSE is needed for web-accessible tools or multi-user servers
3. **Resources are underused** — most people only use Tools. Resources let the LLM pull data without burning a tool call slot.
4. **The protocol is evolving** — MCP is still maturing. Stay up to date with the official spec at modelcontextprotocol.io

---

*Prev: [[../PHASE_1_REASONING/LAB_REASONING_ENGINE]] | Next: [[02_A2A_MASTERY]]*
