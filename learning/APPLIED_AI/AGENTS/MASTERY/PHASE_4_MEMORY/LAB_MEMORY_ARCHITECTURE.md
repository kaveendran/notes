# Phase 4 Lab — Build a Personal AI Memory System

> **Goal**: Build a complete memory system for an AI assistant that persists everything it learns about you — your preferences, past conversations, facts about your work, and how-to procedures. This is the kind of memory system that makes assistants like Claude Code useful over time.

---

## What You're Building

An agent that:
1. After every conversation, extracts facts worth remembering
2. Stores them in the right memory type (episodic/semantic/procedural)
3. Before every response, retrieves relevant memories and injects them
4. Can be asked "What do you know about me?"
5. Forgets old/stale memories (TTL-based forgetting)

---

## Setup

```bash
pip install anthropic qdrant-client sentence-transformers
# Start Qdrant locally
docker run -p 6333:6333 qdrant/qdrant
```

---

## Implementation

```python
# personal_memory.py
import json
import uuid
import time
from datetime import datetime, timedelta
from dataclasses import dataclass
from enum import Enum
from anthropic import Anthropic
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams, PointStruct, Filter, FieldCondition, MatchValue

client = Anthropic()
qdrant = QdrantClient("localhost", port=6333)

class MemoryType(str, Enum):
    EPISODIC = "episodic"   # Events: "User asked about X on Monday"
    SEMANTIC = "semantic"   # Facts: "User prefers Python"
    PROCEDURAL = "procedural"  # Skills: "When user asks for code, always include types"

@dataclass
class Memory:
    id: str
    type: MemoryType
    content: str
    user_id: str
    importance: float  # 0-1
    created_at: float
    last_accessed: float
    access_count: int
    expires_at: float | None  # TTL

# ─── Setup Collections ────────────────────────────────────────────────────────

from sentence_transformers import SentenceTransformer
embedder = SentenceTransformer('all-MiniLM-L6-v2')  # Small, fast, good quality

def setup_memory_collections():
    for collection in ["episodic", "semantic", "procedural"]:
        try:
            qdrant.get_collection(collection)
        except:
            qdrant.create_collection(
                collection_name=collection,
                vectors_config=VectorParams(size=384, distance=Distance.COSINE)
            )

def embed(text: str) -> list[float]:
    return embedder.encode(text).tolist()

# ─── Memory Operations ────────────────────────────────────────────────────────

def store_memory(memory: Memory):
    """Store a memory in the appropriate collection."""
    
    vector = embed(memory.content)
    
    qdrant.upsert(
        collection_name=memory.type.value,
        points=[PointStruct(
            id=memory.id,
            vector=vector,
            payload={
                "content": memory.content,
                "user_id": memory.user_id,
                "importance": memory.importance,
                "created_at": memory.created_at,
                "last_accessed": memory.last_accessed,
                "access_count": memory.access_count,
                "expires_at": memory.expires_at
            }
        )]
    )

def retrieve_memories(query: str, user_id: str, 
                      memory_types: list[MemoryType] = None,
                      top_k: int = 5,
                      min_importance: float = 0.3) -> list[dict]:
    """Retrieve relevant memories across all types."""
    
    if memory_types is None:
        memory_types = list(MemoryType)
    
    query_vector = embed(query)
    all_results = []
    
    for mem_type in memory_types:
        results = qdrant.search(
            collection_name=mem_type.value,
            query_vector=query_vector,
            limit=top_k,
            query_filter=Filter(
                must=[FieldCondition(key="user_id", match=MatchValue(value=user_id))]
            ),
            with_payload=True
        )
        
        for hit in results:
            payload = hit.payload
            
            # Skip expired memories
            if payload.get("expires_at") and time.time() > payload["expires_at"]:
                continue
            
            # Skip low importance
            if payload.get("importance", 1.0) < min_importance:
                continue
            
            # Update access stats
            payload["last_accessed"] = time.time()
            payload["access_count"] = payload.get("access_count", 0) + 1
            
            all_results.append({
                "type": mem_type.value,
                "content": payload["content"],
                "importance": payload["importance"],
                "score": hit.score,
                "age_days": (time.time() - payload["created_at"]) / 86400
            })
    
    # Sort by relevance × importance
    all_results.sort(key=lambda x: x["score"] * x["importance"], reverse=True)
    return all_results[:top_k]

def forget_stale_memories():
    """Remove expired and low-importance memories."""
    
    deleted = 0
    current_time = time.time()
    
    for collection in ["episodic", "semantic", "procedural"]:
        # Scroll through all points (in production, use TTL indexes)
        results = qdrant.scroll(collection_name=collection, limit=100)
        
        for point in results[0]:
            payload = point.payload
            
            # Delete if expired
            if payload.get("expires_at") and current_time > payload["expires_at"]:
                qdrant.delete(collection_name=collection, points_selector=[point.id])
                deleted += 1
                continue
            
            # Decay: reduce importance of old, rarely accessed memories
            age_days = (current_time - payload.get("created_at", current_time)) / 86400
            access_count = payload.get("access_count", 0)
            
            if age_days > 30 and access_count < 2:
                # Reduce importance
                new_importance = payload.get("importance", 0.5) * 0.8
                if new_importance < 0.2:
                    qdrant.delete(collection_name=collection, points_selector=[point.id])
                    deleted += 1
    
    return deleted

# ─── Memory Extraction from Conversations ─────────────────────────────────────

def extract_memories(conversation: list[dict], user_id: str) -> list[Memory]:
    """Extract memories worth storing from a conversation."""
    
    conversation_text = "\n".join([
        f"{msg['role'].upper()}: {msg['content']}"
        for msg in conversation[-10:]  # Last 10 messages
    ])
    
    response = client.messages.create(
        model="claude-haiku-4-5-20251001",
        max_tokens=1024,
        messages=[{
            "role": "user",
            "content": f"""Extract memories from this conversation worth storing for future reference.

Conversation:
{conversation_text}

For each memory:
1. Classify: EPISODIC (what happened), SEMANTIC (facts about user), PROCEDURAL (how to help them)
2. Rate importance 1-10 (10=critical, 1=trivial)
3. Set TTL in days (0=permanent, 7=week, 30=month, 365=year)

Format each memory as JSON on its own line:
{{"type": "semantic|episodic|procedural", "content": "...", "importance": 8, "ttl_days": 0}}

Rules:
- Only store non-obvious things
- Semantic: user preferences, skills, context, constraints  
- Episodic: significant events, decisions made, problems solved
- Procedural: patterns that would help assist this user better
- Skip pleasantries, trivial facts, things that will be in the conversation anyway
"""
        }]
    )
    
    memories = []
    text = response.content[0].text
    
    import re
    json_lines = re.findall(r'\{[^}]+\}', text)
    
    for json_str in json_lines:
        try:
            mem_data = json.loads(json_str)
            
            mem_type = MemoryType(mem_data.get("type", "semantic"))
            importance = mem_data.get("importance", 5) / 10.0
            ttl_days = mem_data.get("ttl_days", 0)
            
            expires_at = None
            if ttl_days > 0:
                expires_at = time.time() + ttl_days * 86400
            
            memories.append(Memory(
                id=str(uuid.uuid4()),
                type=mem_type,
                content=mem_data["content"],
                user_id=user_id,
                importance=importance,
                created_at=time.time(),
                last_accessed=time.time(),
                access_count=0,
                expires_at=expires_at
            ))
        except (json.JSONDecodeError, KeyError):
            pass
    
    return memories

# ─── Memory-Augmented Agent ───────────────────────────────────────────────────

class MemoryAugmentedAgent:
    def __init__(self, user_id: str):
        self.user_id = user_id
        self.conversation_history: list[dict] = []
        setup_memory_collections()
    
    def chat(self, message: str) -> str:
        """Process a message with memory retrieval and storage."""
        
        # Retrieve relevant memories
        memories = retrieve_memories(message, self.user_id, top_k=5)
        
        # Build memory context
        memory_context = ""
        if memories:
            memory_parts = []
            for mem in memories:
                age_str = f"{mem['age_days']:.0f} days ago" if mem['age_days'] > 1 else "recently"
                memory_parts.append(f"[{mem['type']} memory from {age_str}]: {mem['content']}")
            
            memory_context = "\n\nWhat I know about you:\n" + "\n".join(memory_parts)
        
        # Build messages
        self.conversation_history.append({"role": "user", "content": message})
        
        system = f"""You are a personal AI assistant with persistent memory.
You remember what you've learned about the user from previous conversations.{memory_context}

Use this context to personalize your responses. Reference remembered facts naturally, 
not robotically. If you're using a remembered preference, you don't need to say "I remember...".
Just apply the knowledge."""
        
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=1024,
            system=system,
            messages=self.conversation_history
        )
        
        answer = response.content[0].text
        self.conversation_history.append({"role": "assistant", "content": answer})
        
        # Extract and store new memories every 5 messages
        if len(self.conversation_history) % 10 == 0:
            new_memories = extract_memories(self.conversation_history, self.user_id)
            for mem in new_memories:
                store_memory(mem)
            if new_memories:
                print(f"  [Memory] Stored {len(new_memories)} new memories")
        
        return answer
    
    def what_do_you_know(self) -> str:
        """Return a summary of all memories about this user."""
        
        all_memories = []
        for mem_type in MemoryType:
            results = qdrant.scroll(
                collection_name=mem_type.value,
                scroll_filter=Filter(
                    must=[FieldCondition(key="user_id", match=MatchValue(value=self.user_id))]
                ),
                limit=100
            )
            for point in results[0]:
                all_memories.append(f"[{mem_type.value}] {point.payload['content']}")
        
        if not all_memories:
            return "I don't have any stored memories about you yet."
        
        return "Here's what I know about you:\n" + "\n".join(all_memories)


# ─── Run It ───────────────────────────────────────────────────────────────────

if __name__ == "__main__":
    agent = MemoryAugmentedAgent(user_id="demo_user")
    
    # Conversation 1: Establish facts
    print("=== Conversation 1 ===")
    print(agent.chat("I'm a Python developer working on a trading bot. I prefer concise code examples."))
    print(agent.chat("My bot uses IBKR API. Can you explain how to handle connection retries?"))
    
    # Force memory extraction
    memories = extract_memories(agent.conversation_history, "demo_user")
    for mem in memories:
        store_memory(mem)
        print(f"Stored: [{mem.type}] {mem.content}")
    
    # Clear conversation (simulate new session)
    agent.conversation_history = []
    
    print("\n=== New Session ===")
    print(agent.chat("I need help with error handling in my project"))
    # Agent should remember: Python developer, trading bot, IBKR, prefers concise code
    
    print("\n=== What the agent knows ===")
    print(agent.what_do_you_know())
```

---

## Extension Challenges

1. **Add memory importance scoring** — facts about user's job should be more important than today's lunch preference
2. **Add conflict resolution** — if user says "I prefer Java" but previously said "I prefer Python", update the semantic memory
3. **Add memory summarization** — when episodic memories get old, compress them into semantic facts
4. **Add privacy controls** — let the user say "forget everything about my salary" and delete those memories
5. **Integrate with your Deep Agents curriculum** — add this memory system to one of the Labs 07-08 agents

---

*Prev: [[01_MEMORY_SYSTEMS_DEEP]] | Next: [[../PHASE_5_TOOLS/01_TOOL_DESIGN_PATTERNS]]*
