# Phase 3 — Orchestration: Hierarchical Patterns & Advanced Topologies

> **The core question**: You've seen the supervisor pattern. That's one topology. This note covers every multi-agent topology, when each breaks down, and how to design systems that don't collapse under complexity.

---

## 3.1 The Topology Zoo

Most developers only learn one topology (supervisor/worker) and try to force every problem into it. Master agents know which topology to reach for based on the problem's structure.

```
TOPOLOGY 1: PIPELINE (sequential)
A → B → C → D
Good for: document processing, ETL, content creation with stages
Bad for: anything requiring backtracking or parallel work

TOPOLOGY 2: SUPERVISOR/WORKER (star)
        SUPERVISOR
       /    |    \
      A     B     C
Good for: routing requests to specialists
Bad for: work requiring cross-worker coordination

TOPOLOGY 3: HIERARCHICAL (tree)
         COORDINATOR
        /           \
   SUPERVISOR-1  SUPERVISOR-2
    /    \          /    \
   A      B        C      D
Good for: large teams, domain decomposition
Bad for: tasks that cross domain boundaries

TOPOLOGY 4: MESH (graph)
   A ←──────────────► B
   ▲    ↘        ↗    ▲
   │      BROKER       │
   ▼    ↗        ↘    ▼
   C ←──────────────► D
Good for: agents that need to collaborate dynamically
Bad for: systems where you need predictable execution order

TOPOLOGY 5: MIXTURE OF AGENTS (parallel voting)
   QUERY
   ├──► Agent A ──────┐
   ├──► Agent B ──────► AGGREGATOR → ANSWER
   └──► Agent C ──────┘
Good for: tasks where diversity of approaches matters
Bad for: tasks where agents need each other's outputs

TOPOLOGY 6: SWARM (emergent)
   Agent A ←──────────► Agent B
           ↘          ↗
            Shared state
           ↗          ↘
   Agent C ←──────────► Agent D
Good for: simulation, optimization, self-organizing tasks
Bad for: anything requiring deterministic control
```

---

## 3.2 Hierarchical Agent Trees with LangGraph

```python
# hierarchical_agents.py
from langgraph.graph import StateGraph, END
from langgraph.prebuilt import ToolNode
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage, AIMessage, SystemMessage
from typing import TypedDict, Annotated
import operator

# ─── State Definitions ─────────────────────────────────────────────────────

class CoordinatorState(TypedDict):
    task: str
    domain: str           # Which domain this belongs to
    subresults: list[str]  # Results from sub-supervisors
    final_answer: str

class SupervisorState(TypedDict):
    task: str
    worker_assignments: list[dict]
    worker_results: Annotated[list[str], operator.add]
    synthesis: str

class WorkerState(TypedDict):
    task: str
    result: str

# ─── LLM Setup ─────────────────────────────────────────────────────────────

llm = ChatAnthropic(model="claude-sonnet-4-6")

# ─── Worker Agents (leaf nodes) ────────────────────────────────────────────

def make_worker_agent(specialization: str):
    """Factory: creates a worker agent with a given specialization."""
    
    def worker_node(state: WorkerState) -> WorkerState:
        response = llm.invoke([
            SystemMessage(content=f"You are a specialist in {specialization}. "
                         f"Execute the given task using your expertise."),
            HumanMessage(content=state["task"])
        ])
        return {"result": response.content}
    
    graph = StateGraph(WorkerState)
    graph.add_node("execute", worker_node)
    graph.set_entry_point("execute")
    graph.add_edge("execute", END)
    
    return graph.compile()

# Create specialized workers
research_worker = make_worker_agent("academic and technical research")
analysis_worker = make_worker_agent("data analysis and statistical reasoning")
writing_worker = make_worker_agent("clear technical writing and documentation")
code_worker = make_worker_agent("Python and systems programming")

# ─── Supervisor (middle tier) ──────────────────────────────────────────────

def make_supervisor(workers: dict):
    """Create a supervisor that manages a set of workers."""
    
    worker_descriptions = "\n".join(
        [f"- {name}: {desc}" for name, desc in workers.items()]
    )
    
    def assign_node(state: SupervisorState) -> SupervisorState:
        """Decide which workers to use and with what subtasks."""
        response = llm.invoke([
            SystemMessage(content=f"""You are a supervisor managing these workers:
{worker_descriptions}

Break the given task into subtasks. Assign each to the best worker.
Respond as JSON: [{{"worker": "name", "subtask": "description"}}, ...]"""),
            HumanMessage(content=state["task"])
        ])
        
        import json, re
        text = response.content
        json_match = re.search(r'\[.*\]', text, re.DOTALL)
        if json_match:
            assignments = json.loads(json_match.group())
        else:
            assignments = [{"worker": list(workers.keys())[0], "subtask": state["task"]}]
        
        return {"worker_assignments": assignments}
    
    def execute_workers_node(state: SupervisorState) -> SupervisorState:
        """Execute each worker assignment."""
        results = []
        
        for assignment in state["worker_assignments"]:
            worker_name = assignment["worker"]
            subtask = assignment["subtask"]
            
            if worker_name in workers:
                worker_fn = workers[worker_name]
                result = worker_fn.invoke({"task": subtask})
                results.append(f"[{worker_name}]: {result['result']}")
            else:
                results.append(f"[{worker_name}]: Worker not found")
        
        return {"worker_results": results}
    
    def synthesize_node(state: SupervisorState) -> SupervisorState:
        """Combine worker results into coherent output."""
        combined = "\n\n".join(state["worker_results"])
        
        response = llm.invoke([
            SystemMessage(content="Synthesize the following worker outputs into a coherent, unified result."),
            HumanMessage(content=f"Original task: {state['task']}\n\nWorker outputs:\n{combined}")
        ])
        
        return {"synthesis": response.content}
    
    graph = StateGraph(SupervisorState)
    graph.add_node("assign", assign_node)
    graph.add_node("execute_workers", execute_workers_node)
    graph.add_node("synthesize", synthesize_node)
    
    graph.set_entry_point("assign")
    graph.add_edge("assign", "execute_workers")
    graph.add_edge("execute_workers", "synthesize")
    graph.add_edge("synthesize", END)
    
    return graph.compile()

# Create domain supervisors
research_supervisor = make_supervisor({
    "researcher": research_worker,
    "analyst": analysis_worker,
})

writing_supervisor = make_supervisor({
    "writer": writing_worker,
    "coder": code_worker,
})

# ─── Coordinator (top tier) ────────────────────────────────────────────────

def coordinator_route(state: CoordinatorState) -> str:
    """Route to the right supervisor based on task domain."""
    response = llm.invoke([
        SystemMessage(content="""Classify this task's primary domain.
Respond with ONLY one word: "research" or "writing"."""),
        HumanMessage(content=state["task"])
    ])
    domain = response.content.strip().lower()
    return "research_supervisor" if "research" in domain else "writing_supervisor"

def research_supervisor_node(state: CoordinatorState) -> CoordinatorState:
    result = research_supervisor.invoke({"task": state["task"], 
                                         "worker_assignments": [], 
                                         "worker_results": [],
                                         "synthesis": ""})
    return {"subresults": [result["synthesis"]], "domain": "research"}

def writing_supervisor_node(state: CoordinatorState) -> CoordinatorState:
    result = writing_supervisor.invoke({"task": state["task"],
                                        "worker_assignments": [],
                                        "worker_results": [],
                                        "synthesis": ""})
    return {"subresults": [result["synthesis"]], "domain": "writing"}

def final_assembly_node(state: CoordinatorState) -> CoordinatorState:
    response = llm.invoke([
        SystemMessage(content="You are a coordinator. Present the final result clearly."),
        HumanMessage(content=f"Task: {state['task']}\n\nDomain results:\n{state['subresults']}")
    ])
    return {"final_answer": response.content}

# Build coordinator graph
coordinator_graph = StateGraph(CoordinatorState)
coordinator_graph.add_node("route", lambda s: s)  # Pass-through for routing
coordinator_graph.add_node("research_supervisor", research_supervisor_node)
coordinator_graph.add_node("writing_supervisor", writing_supervisor_node)
coordinator_graph.add_node("final_assembly", final_assembly_node)

coordinator_graph.set_entry_point("route")
coordinator_graph.add_conditional_edges("route", coordinator_route, {
    "research_supervisor": "research_supervisor",
    "writing_supervisor": "writing_supervisor"
})
coordinator_graph.add_edge("research_supervisor", "final_assembly")
coordinator_graph.add_edge("writing_supervisor", "final_assembly")
coordinator_graph.add_edge("final_assembly", END)

system = coordinator_graph.compile()

# Usage
result = system.invoke({
    "task": "Research the impact of transformer architecture on NLP, then write a summary",
    "domain": "",
    "subresults": [],
    "final_answer": ""
})
print(result["final_answer"])
```

---

## 3.3 Dynamic Routing vs Static Routing

**Static routing** (what we've done above): The supervisor decides upfront which workers to use, based on the task.

**Dynamic routing**: Workers can spawn other workers, redirect tasks, or return "I can't do this — route me elsewhere."

```python
# Dynamic routing example: agents can escalate
def worker_with_escalation(state: WorkerState) -> WorkerState:
    response = llm.invoke([
        SystemMessage(content="Execute this task. If it's outside your expertise, "
                     "respond with ESCALATE: [reason]"),
        HumanMessage(content=state["task"])
    ])
    
    if response.content.startswith("ESCALATE:"):
        reason = response.content[9:].strip()
        return {
            "result": None,
            "escalation_reason": reason,
            "escalated": True
        }
    
    return {"result": response.content, "escalated": False}
```

---

## 3.4 Cross-Agent State Sharing

The hardest orchestration problem: agents need to share state without creating tight coupling.

**Pattern 1: Shared blackboard**
```python
from threading import Lock

class AgentBlackboard:
    def __init__(self):
        self._data: dict = {}
        self._lock = Lock()
    
    def write(self, key: str, value, agent_id: str):
        with self._lock:
            self._data[key] = {"value": value, "written_by": agent_id, 
                               "timestamp": time.time()}
    
    def read(self, key: str):
        with self._lock:
            return self._data.get(key, {}).get("value")
    
    def read_all(self) -> dict:
        with self._lock:
            return {k: v["value"] for k, v in self._data.items()}

blackboard = AgentBlackboard()
# Agents can write and read from shared blackboard
```

**Pattern 2: Event streaming (recommended for async systems)**
```python
import asyncio

class AgentEventBus:
    def __init__(self):
        self.subscribers: dict[str, list[asyncio.Queue]] = {}
    
    def subscribe(self, event_type: str) -> asyncio.Queue:
        queue = asyncio.Queue()
        self.subscribers.setdefault(event_type, []).append(queue)
        return queue
    
    async def publish(self, event_type: str, data: dict):
        for queue in self.subscribers.get(event_type, []):
            await queue.put(data)

event_bus = AgentEventBus()

# Agent A publishes a discovery
await event_bus.publish("research_complete", {"topic": "quantum", "findings": "..."})

# Agent B (subscribed) automatically receives it
queue = event_bus.subscribe("research_complete")
event = await queue.get()
print(event["findings"])
```

---

## Key Insights

1. **Topology is architecture** — choosing the wrong topology is like choosing the wrong database. It's very expensive to change later. Think before you build.
2. **Hierarchical trees don't scale beyond 3 levels** — each level adds latency and context dilution. If you need 4+ levels, redesign the domain decomposition.
3. **State sharing is the source of most multi-agent bugs** — use immutable messages between agents when possible. Mutable shared state requires locking.
4. **Dynamic routing enables resilience but hurts predictability** — for critical workflows, static routing is safer. For exploratory tasks, dynamic routing is more powerful.

---

*Prev: [[../PHASE_2_PROTOCOLS/LAB_PROTOCOL_GATEWAY]] | Next: [[02_MIXTURE_OF_AGENTS]]*
