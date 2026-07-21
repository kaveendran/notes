# Lab 18 — ACP + Frontend Integration

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[17_PRODUCTION_DEPLOY]]

---

## What You'll Build

Two integrations that let humans interact with the agent through real interfaces:
1. **ACP**: Your agent exposed inside VS Code / Zed / JetBrains as a coding assistant
2. **React Frontend**: Real-time streaming UI with subagent progress, todo lists, and file browsing

---

## ACP: Agent Communication Protocol

### What It Is vs MCP

```
MCP (Model Context Protocol):   Agent → external tools
                                 Agent calls tools hosted by servers
                                 
ACP (Agent Communication Protocol): Agent ↔ editor
                                     Editor sends prompts, gets rich streaming responses
                                     Editor provides project context to agent
```

Use ACP when: you want your custom agent available inside an IDE with project context.
Use MCP when: you want the agent to call external APIs as tools.

### How ACP Works

Your agent runs as an ACP server. The editor sends requests via stdin/stdout. The agent responds with rich streaming updates including file edits, terminal output, and conversation.

```
Editor (Zed/VSCode/JetBrains)
    ↕  stdin/stdout (ACP protocol)
ACP Server (your deep agent)
    ↕  internal
create_deep_agent(...)
```

### ACP Server Setup

```bash
pip install deepagents acp-sdk
```

```python
# acp_server.py
from acp_sdk.server import Server
from deepagents import create_deep_agent

# Your regular agent
agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[web_search, run_tests, write_file],
    system_prompt="""You are a coding assistant with access to the project.
    Help with: code review, bug fixes, feature implementation, refactoring.
    Always: read existing code before writing, run tests after changes.
    """,
)

# Wrap in ACP server
server = Server()

@server.agent()
async def coding_assistant(input_text: str, context: dict = None):
    result = await agent.ainvoke({
        "messages": [{"role": "user", "content": input_text}]
    })
    yield result["messages"][-1].content

if __name__ == "__main__":
    server.run_stdio()  # reads from stdin, writes to stdout
```

### VS Code Integration

```json
// .vscode/settings.json
{
  "acp.agents": {
    "market-intelligence": {
      "command": "python",
      "args": ["acp_server.py"],
      "cwd": "${workspaceFolder}"
    }
  }
}
```

### Zed Integration

```json
// zed settings.json
{
  "agent": {
    "agents": {
      "market-intelligence": {
        "command": "python acp_server.py"
      }
    }
  }
}
```

---

## Frontend: React Streaming UI

### The `useStream` Hook

LangChain provides `@langchain/react` with a `useStream` hook that handles:
- Connecting to a deployed agent's streaming endpoint
- Rendering messages as they arrive
- Tracking subagent status
- Reconnecting if interrupted
- Loading conversation history

```bash
npm install @langchain/react
```

```typescript
// src/components/ResearchUI.tsx
import { useStream } from "@langchain/react";
import { useState } from "react";

interface ResearchUIProps {
  deploymentUrl: string;
  assistantId: string;
}

export function ResearchUI({ deploymentUrl, assistantId }: ResearchUIProps) {
  const [threadId] = useState(() => crypto.randomUUID());
  
  const { 
    stream,           // function: (userMessage) => void
    messages,         // Message[] — grows as agent responds
    isRunning,        // boolean — true while agent is executing
    interrupt,        // InterruptData | null — pending HITL approval
    resolveInterrupt, // function: (decision) => void
    error,           // Error | null
  } = useStream({
    apiUrl: deploymentUrl,
    assistantId,
    threadId,
    streamSubgraphs: true,          // see subagent events
    reconnectOnMount: true,         // resume interrupted sessions
    fetchStateHistory: true,        // load prior messages on return
  });

  const [input, setInput] = useState("");
  
  const handleSubmit = () => {
    if (!input.trim() || isRunning) return;
    stream({ messages: [{ role: "user", content: input }] });
    setInput("");
  };
  
  return (
    <div className="research-ui">
      {/* Messages */}
      <div className="messages">
        {messages.map((msg, i) => (
          <ChatMessage key={i} message={msg} />
        ))}
        {isRunning && <ThinkingIndicator />}
      </div>
      
      {/* HITL Interrupt Handler */}
      {interrupt && (
        <InterruptPanel
          interrupt={interrupt}
          onApprove={() => resolveInterrupt({ type: "approve" })}
          onEdit={(newArgs) => resolveInterrupt({ type: "edit", args: newArgs })}
          onReject={() => resolveInterrupt({ type: "reject" })}
        />
      )}
      
      {/* Input */}
      <div className="input-area">
        <input
          value={input}
          onChange={e => setInput(e.target.value)}
          onKeyDown={e => e.key === "Enter" && handleSubmit()}
          disabled={isRunning}
          placeholder="Research a company, analyze data, or build a report..."
        />
        <button onClick={handleSubmit} disabled={isRunning || !input.trim()}>
          Send
        </button>
      </div>
    </div>
  );
}
```

---

## UI Pattern 1: Subagent Streaming Progress

Show users which subagent is working and on what:

```typescript
import { useStream } from "@langchain/react";

function SubagentPanel() {
  const { messages } = useStream({ ... });
  
  // Extract active subagents from message stream
  const activeSubagents = messages
    .filter(m => m.type === "subagent_start")
    .map(m => ({
      id: m.agent_id,
      name: m.agent_name,
      task: m.task_description,
      status: "running",
    }));
  
  return (
    <div className="subagent-panel">
      <h3>Active Workers</h3>
      {activeSubagents.map(sa => (
        <div key={sa.id} className="subagent-card">
          <span className="spinner" />
          <strong>{sa.name}</strong>
          <span>{sa.task}</span>
        </div>
      ))}
    </div>
  );
}
```

---

## UI Pattern 2: Live Todo List

Sync the agent's planning state to the UI:

```typescript
function TodoPanel() {
  const { state } = useStream({ ... });
  
  // state.todos comes from the agent's write_todos tool
  const todos = state?.todos ?? [];
  
  return (
    <div className="todo-panel">
      <h3>Research Plan</h3>
      {todos.map((todo, i) => (
        <div key={i} className={`todo-item ${todo.status}`}>
          <span className={`status-icon ${todo.status}`} />
          {todo.task}
        </div>
      ))}
    </div>
  );
}
```

---

## UI Pattern 3: File Browser (Sandbox)

For data analysis agents, let users browse generated files:

```typescript
function FileBrowser() {
  const { state } = useStream({ ... });
  const [selectedFile, setSelectedFile] = useState<string | null>(null);
  
  const files = Object.keys(state?.files ?? {});
  
  return (
    <div className="file-browser">
      <div className="file-tree">
        {files.map(path => (
          <div 
            key={path} 
            className={`file-item ${selectedFile === path ? "selected" : ""}`}
            onClick={() => setSelectedFile(path)}
          >
            {path.endsWith(".png") ? "🖼" : "📄"} {path.split("/").pop()}
          </div>
        ))}
      </div>
      
      {selectedFile && (
        <div className="file-preview">
          {selectedFile.endsWith(".png") ? (
            <img 
              src={`data:image/png;base64,${btoa(state.files[selectedFile])}`}
              alt="Generated chart"
            />
          ) : (
            <pre>{state?.files[selectedFile]}</pre>
          )}
        </div>
      )}
    </div>
  );
}
```

---

## Handling Reconnection

Users often close tabs mid-session. `useStream` handles this:

```typescript
const { messages, isRunning } = useStream({
  apiUrl: deploymentUrl,
  assistantId,
  threadId: storedThreadId,  // persist thread ID in localStorage
  
  reconnectOnMount: true,      // resume if agent was mid-run when tab closed
  fetchStateHistory: true,     // load all prior messages for returning users
});

// When user returns to a thread that was mid-execution,
// the stream reconnects and continues from where it left off
```

---

## HITL in the Frontend

```typescript
function InterruptPanel({ interrupt, onApprove, onEdit, onReject }) {
  const [editedArgs, setEditedArgs] = useState(interrupt.args);
  
  return (
    <div className="interrupt-panel">
      <h3>⚠️ Approval Required</h3>
      <p><strong>Action:</strong> {interrupt.tool}</p>
      
      <div className="args-editor">
        <h4>Arguments (editable):</h4>
        <textarea
          value={JSON.stringify(editedArgs, null, 2)}
          onChange={e => setEditedArgs(JSON.parse(e.target.value))}
        />
      </div>
      
      <div className="actions">
        <button onClick={onApprove} className="approve">Approve</button>
        <button onClick={() => onEdit(editedArgs)} className="edit">Approve with Edits</button>
        <button onClick={onReject} className="reject">Reject</button>
      </div>
    </div>
  );
}
```

---

## Comparison: Deep Agents vs Claude Agent SDK vs Codex SDK

Now that you've completed the curriculum, here's when to use each:

| Dimension | Deep Agents | Claude Agent SDK | Codex SDK |
|-----------|-------------|-----------------|-----------|
| Model choice | Any (100+ providers) | Anthropic + Azure/Vertex/Bedrock | OpenAI |
| Open source | Yes (MIT) | No | No |
| AGENTS.md | Yes | No | No |
| Long-term memory | Yes (StoreBackend) | No | No |
| Virtual filesystem | Yes (pluggable backends) | Limited | Workspace modes |
| Sandbox pattern | Sandbox-as-tool | Agent-in-sandbox | Cloud execution |
| Deploy | `deepagents deploy` | Custom hosting | OpenAI cloud |
| Observability | LangSmith | Custom | OpenAI Traces |

**Choose Deep Agents when**: you need model flexibility, persistent memory, filesystem architecture, or self-hosting.

---

## Exercise

Build a minimal React frontend for your market intelligence agent:

1. Deploy the agent to LangSmith (or run locally with `deepagents serve`)
2. Create a React app with `useStream` connected to your deployment
3. Add a todo list panel showing the agent's research plan
4. Add a subagent progress panel
5. Handle a HITL interrupt from the frontend (post_to_slack approval)

---

## Curriculum Complete

You've built the full stack:

```
Foundation       → create_deep_agent, invoke, harness components
Models & Tools   → providers, structured output, middleware
Backends         → ephemeral/persistent/composite storage
Context          → compression, offloading, runtime context
Subagents        → delegation, context isolation, orchestration
Async Subagents  → background tasks, non-blocking execution
Memory           → AGENTS.md, StoreBackend, consolidation
Skills           → progressive disclosure, SKILL.md
Permissions      → filesystem access control rules
HITL             → interrupt/resume, approval workflows
Sandboxes        → isolated code execution, file transfer
Streaming        → token streams, subagent events, custom signals
Use Cases        → research, data analysis, content creation
CLI & MCP        → terminal agent, tool extension
Production       → multi-tenancy, rate limiting, observability
ACP & Frontend   → editor integration, React UI
```

See [[00_CURRICULUM_INDEX]] for the full map.
See [[AGENT HARNESS]] for the conceptual framework these build on.
