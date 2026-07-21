# Phase 4 — Memory Architecture: Deep Memory Systems

> **The core question**: Agents without memory are stateless chatbots. Agents with memory are assistants that get better over time, know your preferences, and can pick up where they left off. This note covers every memory type and how to implement a production memory system.

---

## 4.1 The Cognitive Architecture Mapping

Cognitive scientists identify four types of human memory. Agents need all four.

```
┌───────────────────────────────────────────────────────────┐
│                  AGENT MEMORY SYSTEM                       │
│                                                           │
│  ┌─────────────────────────────────────────────────────┐  │
│  │          WORKING MEMORY (in-context)                │  │
│  │  The conversation, current task state, recent obs.  │  │
│  │  Capacity: ~200k tokens. Duration: this session.   │  │
│  └─────────────────────────────────────────────────────┘  │
│                           │                               │
│  ┌────────────┐  ┌─────────▼──────────┐  ┌────────────┐  │
│  │ EPISODIC   │  │    SEMANTIC        │  │ PROCEDURAL │  │
│  │ MEMORY     │  │    MEMORY          │  │ MEMORY     │  │
│  │            │  │                    │  │            │  │
│  │ Specific   │  │ Facts, concepts,   │  │ How to do  │  │
│  │ past       │  │ relationships,     │  │ things:    │  │
│  │ events     │  │ entity data        │  │ workflows, │  │
│  │            │  │                    │  │ patterns   │  │
│  │ "Last week │  │ "Paris is the     │  │ "When user │  │
│  │ user asked │  │ capital of France" │  │ asks X,    │  │
│  │ about X"   │  │                    │  │ do Y then Z│  │
│  └──────┬─────┘  └─────────┬──────────┘  └─────┬──────┘  │
│         │                  │                    │         │
│         └──────────────────▼────────────────────┘         │
│                    VECTOR DATABASE                         │
│              (Qdrant, Pinecone, Chroma)                   │
└───────────────────────────────────────────────────────────┘
```

---

## 4.2 Working Memory (In-Context)

The conversation history. The most obvious type. The most mismanaged.

### The problem: context windows fill up

With 100+ turn conversations, you hit context limits. The naive solution (truncate) loses important information. Smart solutions:

**Option 1: Sliding window with summary**
```python
class ContextWindowManager:
    def __init__(self, max_tokens: int = 150_000, summary_threshold: int = 100_000):
        self.max_tokens = max_tokens
        self.summary_threshold = summary_threshold
        self.messages: list[dict] = []
        self.summary: str = ""
    
    def add_message(self, role: str, content: str):
        self.messages.append({"role": role, "content": content})
        
        # Estimate tokens (rough: 4 chars per token)
        total_tokens = sum(len(m["content"]) // 4 for m in self.messages)
        
        if total_tokens > self.summary_threshold:
            self._compress_old_messages()
    
    def _compress_old_messages(self):
        """Summarize oldest 50% of messages."""
        midpoint = len(self.messages) // 2
        to_compress = self.messages[:midpoint]
        self.messages = self.messages[midpoint:]
        
        # Summarize the compressed messages
        from anthropic import Anthropic
        client = Anthropic()
        
        summary_text = "\n".join([f"{m['role']}: {m['content']}" 
                                  for m in to_compress])
        
        response = client.messages.create(
            model="claude-haiku-4-5-20251001",  # Cheap model for summaries
            max_tokens=512,
            messages=[{
                "role": "user",
                "content": f"Summarize this conversation history concisely:\n{summary_text}"
            }]
        )
        
        self.summary = response.content[0].text
    
    def get_context(self) -> list[dict]:
        """Get messages to send to LLM, with summary prepended if needed."""
        if self.summary:
            summary_msg = {
                "role": "user",
                "content": f"[Earlier conversation summary: {self.summary}]"
            }
            return [summary_msg] + self.messages
        return self.messages
```

**Option 2: MemGPT-style virtual context (paging)**
```python
# MemGPT concept: the agent manages its own context like virtual memory
# It can "evict" old memories to external storage and "load" them back

class VirtualContextAgent:
    def __init__(self):
        self.core_memory = {}      # Always in context (like registers)
        self.archival_memory = []  # Vector DB (like disk)
        self.conversation = []     # Recent conversation (like RAM)
        
        # Tools the agent can call to manage its memory
        self.memory_tools = [
            "core_memory_append",    # Add to always-present memory
            "core_memory_replace",   # Update always-present memory
            "archival_memory_search", # Search long-term store
            "archival_memory_insert", # Save to long-term store
            "conversation_search"    # Search past conversations
        ]
```

---

## 4.3 Episodic Memory (What Happened)

Stores specific past events. Enables the agent to say "last time you asked me to analyze a dataset, here's what worked."

```python
# episodic_memory.py
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams, PointStruct
from anthropic import Anthropic
import json, uuid
from datetime import datetime

client = Anthropic()
qdrant = QdrantClient(":memory:")  # Use host/port for production

COLLECTION = "episodic_memory"

def setup_episodic_store():
    qdrant.create_collection(
        collection_name=COLLECTION,
        vectors_config=VectorParams(size=1536, distance=Distance.COSINE),
    )

def embed(text: str) -> list[float]:
    """Get embedding using Claude's... actually use a dedicated embedding model."""
    # Claude doesn't have an embedding endpoint — use OpenAI or Cohere
    # For this example, we'll use a simple hash-based mock
    import hashlib
    hash_bytes = hashlib.sha256(text.encode()).digest()
    # Expand to 1536 dimensions (mock — in production use real embeddings)
    vector = [(b / 255.0) - 0.5 for b in hash_bytes * (1536 // 32 + 1)]
    return vector[:1536]

def store_episode(
    task: str,
    outcome: str,
    success: bool,
    context: dict = None
):
    """Store a task episode in episodic memory."""
    
    episode = {
        "task": task,
        "outcome": outcome,
        "success": success,
        "timestamp": datetime.now().isoformat(),
        "context": context or {}
    }
    
    # Embed the task description for retrieval
    task_embedding = embed(task)
    
    qdrant.upsert(
        collection_name=COLLECTION,
        points=[PointStruct(
            id=str(uuid.uuid4()),
            vector=task_embedding,
            payload=episode
        )]
    )

def retrieve_similar_episodes(current_task: str, top_k: int = 3) -> list[dict]:
    """Find similar past tasks and how they were handled."""
    
    query_embedding = embed(current_task)
    
    results = qdrant.search(
        collection_name=COLLECTION,
        query_vector=query_embedding,
        limit=top_k
    )
    
    return [hit.payload for hit in results]

def build_episodic_context(current_task: str) -> str:
    """Build context string from relevant past episodes."""
    
    episodes = retrieve_similar_episodes(current_task)
    
    if not episodes:
        return ""
    
    context_parts = ["Relevant past experiences:"]
    for ep in episodes:
        status = "✓ Succeeded" if ep["success"] else "✗ Failed"
        context_parts.append(
            f"- Task: {ep['task'][:100]}\n"
            f"  {status}: {ep['outcome'][:150]}\n"
            f"  When: {ep['timestamp'][:10]}"
        )
    
    return "\n".join(context_parts)

# Agent with episodic memory
def episodic_agent(task: str) -> str:
    # Retrieve relevant past experiences
    episodic_context = build_episodic_context(task)
    
    system = "You are a helpful agent."
    if episodic_context:
        system += f"\n\n{episodic_context}"
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        system=system,
        messages=[{"role": "user", "content": task}]
    )
    
    answer = response.content[0].text
    
    # Store this episode
    store_episode(task, answer[:200], success=True)
    
    return answer
```

---

## 4.4 Semantic Memory (What Is True)

Facts about the world, about users, about the domain. Unlike episodic memory (events), semantic memory is about stable facts.

```python
# semantic_memory.py — using a knowledge graph approach

class SemanticMemory:
    """Stores facts as entity-relation-entity triples."""
    
    def __init__(self):
        self.facts: dict[str, list[dict]] = {}  # entity -> list of facts
        self.qdrant = QdrantClient(":memory:")
        self._setup_collection()
    
    def _setup_collection(self):
        self.qdrant.create_collection(
            "semantic_memory",
            vectors_config=VectorParams(size=1536, distance=Distance.COSINE)
        )
    
    def remember_fact(self, subject: str, predicate: str, obj: str, 
                      confidence: float = 1.0, source: str = "user"):
        """Store a semantic fact: subject predicate object."""
        
        fact = {
            "subject": subject,
            "predicate": predicate,
            "object": obj,
            "confidence": confidence,
            "source": source,
            "timestamp": datetime.now().isoformat()
        }
        
        # Store in entity index
        self.facts.setdefault(subject, []).append(fact)
        
        # Store embedding for semantic search
        fact_text = f"{subject} {predicate} {obj}"
        embedding = embed(fact_text)
        
        self.qdrant.upsert(
            "semantic_memory",
            [PointStruct(
                id=str(uuid.uuid4()),
                vector=embedding,
                payload=fact
            )]
        )
    
    def recall_about(self, entity: str) -> list[dict]:
        """Get all known facts about an entity."""
        return self.facts.get(entity, [])
    
    def search_facts(self, query: str, top_k: int = 5) -> list[dict]:
        """Semantic search over all stored facts."""
        embedding = embed(query)
        results = self.qdrant.search("semantic_memory", embedding, limit=top_k)
        return [hit.payload for hit in results]
    
    def build_user_context(self, user_id: str) -> str:
        """Build a context string summarizing what we know about a user."""
        
        facts = self.recall_about(user_id)
        if not facts:
            return ""
        
        lines = [f"Known about {user_id}:"]
        for fact in facts:
            lines.append(f"- {fact['predicate']}: {fact['object']}")
        
        return "\n".join(lines)

# Usage
memory = SemanticMemory()

# Learn facts about the user
memory.remember_fact("user_123", "works_as", "software engineer")
memory.remember_fact("user_123", "prefers", "Python over Java")
memory.remember_fact("user_123", "timezone", "UTC-5")
memory.remember_fact("user_123", "project", "building a trading bot")

# Retrieve when user comes back
context = memory.build_user_context("user_123")
print(context)
# Known about user_123:
# - works_as: software engineer
# - prefers: Python over Java
# - timezone: UTC-5
# - project: building a trading bot
```

---

## 4.5 Procedural Memory (How To Do Things)

Skills, workflows, and patterns the agent has learned to execute reliably.

```python
class ProceduralMemory:
    """Stores reusable procedures/workflows."""
    
    def __init__(self):
        self.procedures: dict[str, dict] = {}
    
    def learn_procedure(self, name: str, trigger_pattern: str, 
                        steps: list[str], success_rate: float = 1.0):
        """Learn a reusable procedure."""
        self.procedures[name] = {
            "trigger": trigger_pattern,
            "steps": steps,
            "success_rate": success_rate,
            "use_count": 0
        }
    
    def find_applicable_procedure(self, task: str) -> dict | None:
        """Find a stored procedure that applies to the current task."""
        
        for name, proc in self.procedures.items():
            # Simple pattern matching — in production use semantic similarity
            if any(keyword in task.lower() for keyword in proc["trigger"].split(",")):
                return {"name": name, **proc}
        
        return None
    
    def apply_procedure(self, procedure: dict, context: dict) -> str:
        """Convert procedure steps into an agent prompt."""
        
        steps_text = "\n".join([f"{i+1}. {step}" 
                               for i, step in enumerate(procedure["steps"])])
        
        return f"""I know how to handle this type of task.
Follow this established procedure:
{steps_text}

Execute each step systematically."""

# Example procedures
proc_memory = ProceduralMemory()

proc_memory.learn_procedure(
    name="data_analysis",
    trigger_pattern="analyze,dataset,csv,statistics",
    steps=[
        "Load and inspect the data (shape, dtypes, first 5 rows)",
        "Check for missing values and outliers",
        "Compute descriptive statistics",
        "Identify correlations between variables",
        "Generate insights and recommendations"
    ],
    success_rate=0.92
)

proc_memory.learn_procedure(
    name="debug_code",
    trigger_pattern="debug,error,exception,fix,broken",
    steps=[
        "Read the error message carefully",
        "Identify the exact line causing the error",
        "Check types and values at that line",
        "Trace the data flow backward",
        "Apply and test the fix",
        "Add a test to prevent regression"
    ],
    success_rate=0.87
)
```

---

## 4.6 Production Memory Stack: Mem0

Mem0 is a production-ready personal memory layer for agents. Use it instead of building from scratch.

```python
from mem0 import Memory

config = {
    "vector_store": {
        "provider": "qdrant",
        "config": {"collection_name": "agent_memory", "host": "localhost", "port": 6333}
    },
    "llm": {
        "provider": "anthropic",
        "config": {"model": "claude-sonnet-4-6", "api_key": "your-key"}
    },
    "embedder": {
        "provider": "openai",  # Mem0 uses OpenAI embeddings by default
        "config": {"model": "text-embedding-3-small"}
    }
}

memory = Memory.from_config(config)

# Store memories
memory.add("User prefers dark mode and vim keybindings", user_id="user_123")
memory.add("User is building a Python trading bot using IBKR API", user_id="user_123")
memory.add("User has experience with LangChain but is new to LangGraph", user_id="user_123")

# Search memories
relevant = memory.search("what tools does the user prefer?", user_id="user_123")
for m in relevant:
    print(m["memory"])
```

---

## Key Insights

1. **Working memory is free but limited** — use it for recency. Use external stores for persistence.
2. **Semantic memory is often enough** — episodic memory is expensive to retrieve. Start with semantic (entity facts) and add episodic only if needed.
3. **Memory without forgetting is useless** — old facts become stale. Implement TTL and confidence decay.
4. **Embed the right things** — don't embed the full conversation. Embed extracted facts and summaries.
5. **Memory injection timing matters** — inject memory at the system prompt level, not mid-conversation. Don't dump everything — top-3 relevant memories is usually right.

---

*Prev: [[../PHASE_3_ORCHESTRATION/02_MIXTURE_OF_AGENTS]] | Next: [[02_MEMORY_CONSOLIDATION_AND_FORGETTING]]*
