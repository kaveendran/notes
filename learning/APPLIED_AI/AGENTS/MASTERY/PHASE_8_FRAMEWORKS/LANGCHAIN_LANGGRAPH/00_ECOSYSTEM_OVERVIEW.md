# LangChain & LangGraph — Complete Coverage Index

> **This section** is a complete, structured reference for LangChain and LangGraph — every concept, every pattern, every production consideration — organised so each note builds on the previous.

---

## The Package Ecosystem (Know What Each Package Does)

```
langchain-core          ← Primitive interfaces: Runnable, BaseMessage, BaseTool
                          Install this to use any LangChain abstraction
                          
langchain               ← Concrete chains, agents, memory (uses langchain-core)
                          The "standard library" of LangChain patterns
                          
langchain-community     ← 300+ third-party integrations (vector stores, tools, LLMs)
                          Community-maintained; quality varies
                          
langchain-anthropic     ← Official Anthropic/Claude integration
langchain-openai        ← Official OpenAI integration
langchain-google-genai  ← Official Google integration

langsmith               ← Observability, tracing, eval platform
                          Goes with any of the above

langgraph               ← Agent orchestration as state machines
                          Independent package — can use without langchain
                          
langgraph-checkpoint-sqlite   ← SQLite persistence for LangGraph
langgraph-checkpoint-postgres ← PostgreSQL persistence for LangGraph
```

### Install

```bash
# Minimal for Claude agents
pip install langchain-core langchain-anthropic langgraph

# Full stack
pip install langchain langchain-community langchain-anthropic \
            langgraph langgraph-checkpoint-sqlite langsmith

# Specific integrations
pip install langchain-openai            # OpenAI
pip install langchain-google-vertexai   # Google Vertex AI  
pip install qdrant-client               # Qdrant vector store
pip install chromadb                    # Chroma vector store
```

### Version Compatibility Matrix

| LangChain | LangGraph | Python | Notes |
|-----------|-----------|--------|-------|
| 0.3.x | 0.2.x | 3.9+ | Current stable |
| 0.3.x | 0.3.x | 3.11+ | Latest features (Command, Send v2) |

Always pin versions in production:
```toml
# pyproject.toml
langchain-core = "^0.3.0"
langchain-anthropic = "^0.3.0"
langgraph = "^0.3.0"
```

---

## The Mental Model: LangChain vs LangGraph

```
LangChain                          LangGraph
─────────────────────────────      ─────────────────────────────
Linear pipelines                   Cyclical state machines
A → B → C → output                 A → B → (condition) → C → A
Stateless by default               Stateful with checkpoints
Good for: RAG, simple chains       Good for: agents, multi-turn
LCEL: | pipe operator              Graph: add_node, add_edge
```

**They compose perfectly:**
- Use LangChain for building retrieval pipelines, prompt templates, output parsers
- Use LangGraph for the agent control flow that orchestrates those pipelines

---

## Learning Path Through This Section

```
                   ┌──────────────────────────────────────┐
                   │          START HERE                   │
                   │  01_CORE_PRIMITIVES                   │
                   │  (Messages, Models, Prompts, Parsers) │
                   └───────────────┬──────────────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │  02_LCEL_AND_RUNNABLES        │
                    │  (The pipe | operator)        │
                    └──────────────┬──────────────┘
                                   │
               ┌───────────────────┼───────────────────┐
               ▼                   ▼                   ▼
   03_RETRIEVERS_RAG    04_TOOLS_TOOLKITS    ─── (ready for LangGraph)
   (Vector stores,      (Tool creation,
    RAG chains)          bind_tools)
               │                   │
               └────────────┬──────┘
                             ▼
              05_LANGGRAPH_FOUNDATIONS
              06_STATE_DESIGN
              07_ROUTING_AND_CONTROL_FLOW
              08_PERSISTENCE_AND_CHECKPOINTS
              09_HUMAN_IN_THE_LOOP
              10_STREAMING
              11_SUBGRAPHS_AND_COMPOSITION
              12_MULTI_AGENT_PATTERNS
              13_LANGGRAPH_PLATFORM
                             │
                             ▼
                  LAB_END_TO_END_AGENT
```

---

## Files in This Section

| File | Topic | Level |
|------|-------|-------|
| [[01_CORE_PRIMITIVES]] | Messages, Models, Prompts, OutputParsers | Foundation |
| [[02_LCEL_AND_RUNNABLES]] | Pipe operator, RunnablePassthrough, parallel | Foundation |
| [[03_RETRIEVERS_AND_RAG]] | Embeddings, vector stores, retrieval, RAG | Intermediate |
| [[04_TOOLS_AND_TOOLKITS]] | Tool creation, binding, ToolNode | Intermediate |
| [[05_LANGGRAPH_FOUNDATIONS]] | StateGraph, nodes, edges, compile, invoke | Foundation |
| [[06_STATE_DESIGN]] | TypedDict, reducers, MessagesState, channels | Core |
| [[07_ROUTING_AND_CONTROL_FLOW]] | Conditional edges, Send, Command | Core |
| [[08_PERSISTENCE_AND_CHECKPOINTS]] | MemorySaver, thread_id, time travel | Core |
| [[09_HUMAN_IN_THE_LOOP]] | interrupt(), update_state, approval flows | Advanced |
| [[10_STREAMING]] | astream_events, token streaming, UI | Advanced |
| [[11_SUBGRAPHS_AND_COMPOSITION]] | Composable graphs, input/output schema | Advanced |
| [[12_MULTI_AGENT_PATTERNS]] | Supervisor, swarm, handoff() | Advanced |
| [[13_LANGGRAPH_PLATFORM]] | Deployment, Studio, REST API | Production |
| [[LAB_END_TO_END_AGENT]] | Complete agent with all features | Capstone |

---

*Next: [[01_CORE_PRIMITIVES]]*
