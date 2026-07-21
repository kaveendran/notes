# Lab 20 — Production GraphRAG Architecture

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[19_GRAPH_AT_SCALE]]

---

## What You'll Build

A production-ready GraphRAG system: Neo4j (structured graph) + vector embeddings (semantic search) + Claude (reasoning and generation) combined into a unified question-answering API. This is the architecture used by enterprise security, biomedical research, and financial intelligence platforms.

---

## Why GraphRAG > Pure RAG at Production Scale

| Capability | Pure Vector RAG | GraphRAG |
|---|---|---|
| Semantic search | ✓ | ✓ (via hybrid) |
| Multi-hop reasoning | ✗ | ✓ (graph traversal) |
| Entity disambiguation | ✗ | ✓ (entity resolution) |
| Structured aggregations | ✗ | ✓ (Cypher COUNT, SUM) |
| Relationship explanations | ✗ | ✓ (path traversal) |
| Up-to-date structured data | Requires re-embedding | ✓ (query at runtime) |
| Hallucination resistance | Medium | High (grounded in graph) |
| Query latency | 50–200ms | 100–500ms |

---

## Production Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        USER INTERFACE                           │
│                (Slack Bot / Web App / API)                       │
└─────────────────────┬───────────────────────────────────────────┘
                       │ user question (natural language)
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                    QUERY ROUTER                                  │
│   Claude classifies intent:                                      │
│   - "factual/structural" → Graph Query Path                     │
│   - "semantic/fuzzy" → Vector Search Path                       │
│   - "complex/multi-step" → Hybrid Path                          │
└────────────┬────────────────────┬───────────────────────────────┘
             │                    │
             ▼                    ▼
┌────────────────────┐  ┌─────────────────────────────────────────┐
│   GRAPH PATH       │  │         VECTOR PATH                     │
│                    │  │                                         │
│ 1. Entity extraction│  │ 1. Embed query                         │
│ 2. Cypher gen      │  │ 2. ANN search (Neo4j vector index)      │
│ 3. Neo4j execute   │  │ 3. Retrieve top-k chunks                │
│ 4. Result → Claude │  │ 4. Result → Claude                      │
└────────────┬───────┘  └──────────────┬──────────────────────────┘
             │                          │
             └──────────┬───────────────┘
                        ▼
┌─────────────────────────────────────────────────────────────────┐
│               CONTEXT ASSEMBLY                                   │
│   Graph results + Vector chunks + Conversation history          │
└─────────────────────┬───────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│               CLAUDE REASONING & GENERATION                     │
│   System: domain expert + graph schema                          │
│   User: context + question                                      │
│   → Structured answer with citations                            │
└─────────────────────────────────────────────────────────────────┘
```

---

## Implementation

```python
pip install anthropic neo4j sentence-transformers fastapi uvicorn

import anthropic
from neo4j import GraphDatabase
from sentence_transformers import SentenceTransformer
import numpy as np
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import json
from typing import Optional

# Configuration
client = anthropic.Anthropic()
driver = GraphDatabase.driver("bolt://localhost:7687", auth=("neo4j", "password123"))
embedder = SentenceTransformer("all-MiniLM-L6-v2")

app = FastAPI(title="GraphRAG API")


# ============================================================
# STEP 1: Build Vector Index on Graph Nodes
# ============================================================

def embed_graph_entities():
    """Embed all entity descriptions and store back in Neo4j."""
    
    with driver.session() as session:
        # Get all entities with descriptions
        result = session.run("""
            MATCH (n)
            WHERE n.name IS NOT NULL
            RETURN id(n) AS node_id, labels(n)[0] AS label,
                   n.name AS name, 
                   coalesce(n.description, n.name + " is a " + labels(n)[0]) AS text
            LIMIT 1000
        """)
        
        entities = [(r["node_id"], r["label"], r["name"], r["text"]) for r in result]
        
        # Batch embed
        texts = [e[3] for e in entities]
        embeddings = embedder.encode(texts, batch_size=32, show_progress_bar=True)
        
        # Store embeddings back in Neo4j
        for (node_id, label, name, text), emb in zip(entities, embeddings):
            session.run("""
                MATCH (n) WHERE id(n) = $node_id
                SET n.embedding = $embedding
            """, node_id=node_id, embedding=emb.tolist())
        
        # Create vector index (Neo4j 5.11+)
        session.run("""
            CREATE VECTOR INDEX entity_embeddings IF NOT EXISTS
            FOR (n:ThreatActor|Malware|CVE|Software|Technique|Incident)
            ON n.embedding
            OPTIONS {indexConfig: {
                `vector.dimensions`: 384,
                `vector.similarity_function`: 'cosine'
            }}
        """)
        
        print(f"Embedded {len(entities)} entities")

# Run once on startup
# embed_graph_entities()


# ============================================================
# STEP 2: Query Router
# ============================================================

ROUTING_SYSTEM = """You are a query router for a threat intelligence knowledge graph system.
Classify the user's question into one of these categories:

- STRUCTURED: question has a clear, factual answer from graph traversal
  Examples: "What malware does APT29 use?", "Which CVEs affect Windows?", "Show me all Russian actors"
  
- SEMANTIC: question requires finding conceptually similar content
  Examples: "Tell me about nation-state phishing campaigns", "What's similar to Cobalt Strike?"
  
- ANALYTICAL: question requires computation or multi-step reasoning
  Examples: "Which CVE to patch first?", "What's the blast radius of Log4Shell?", "Most central node?"
  
- HYBRID: needs both graph traversal and semantic search
  Examples: "Explain the risk of using unsupported software given recent campaigns"

Return JSON: {"type": "STRUCTURED|SEMANTIC|ANALYTICAL|HYBRID", "entities": ["entity names mentioned"]}"""

def route_query(question: str) -> dict:
    """Classify query and extract mentioned entities."""
    response = client.messages.create(
        model="claude-haiku-4-5-20251001",  # fast model for routing
        max_tokens=200,
        system=ROUTING_SYSTEM,
        messages=[{"role": "user", "content": question}]
    )
    return json.loads(response.content[0].text)


# ============================================================
# STEP 3: Graph Retrieval
# ============================================================

CYPHER_GEN_SYSTEM = """You generate Cypher queries for a Neo4j threat intelligence graph.

SCHEMA:
- (:ThreatActor {name, origin, sophistication})
- (:Malware {name, category})
- (:CVE {id, cvss, patched})
- (:Software {name, vendor})
- (:Technique {id, name, detection})
- (:Tactic {name, shortname})
- (:Incident {id, name, date, severity})

RELATIONSHIPS:
- (ThreatActor)-[:USES {confidence}]->(Malware)
- (Malware)-[:EXPLOITS]->(CVE)
- (CVE)-[:AFFECTS]->(Software)
- (ThreatActor)-[:ATTRIBUTED_TO]->(Incident)
- (ThreatActor)-[:EMPLOYS]->(Technique)
- (Technique)-[:BELONGS_TO_TACTIC]->(Tactic)

RULES:
- Always add LIMIT 25
- Use DISTINCT when collecting
- Return human-readable fields, not node objects
- Use parameterized queries with {param} syntax

Return ONLY the Cypher query, no explanation."""

def generate_and_execute_cypher(question: str, entities: list) -> dict:
    """Generate Cypher query from question and execute it."""
    
    entity_hint = f"Known entities: {', '.join(entities)}" if entities else ""
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=500,
        system=CYPHER_GEN_SYSTEM,
        messages=[{"role": "user", "content": f"{entity_hint}\n\nQuestion: {question}"}]
    )
    
    cypher = response.content[0].text.strip()
    if cypher.startswith("```"):
        cypher = cypher.split("```")[1]
        if cypher.startswith("cypher"):
            cypher = cypher[6:]
    
    try:
        with driver.session() as session:
            result = session.run(cypher)
            records = [r.data() for r in result]
            return {
                "success": True,
                "query": cypher,
                "results": records,
                "count": len(records)
            }
    except Exception as e:
        return {"success": False, "query": cypher, "error": str(e)}


# ============================================================
# STEP 4: Vector Retrieval
# ============================================================

def vector_search(query: str, top_k: int = 5) -> list:
    """Find semantically similar entities using vector search."""
    
    query_embedding = embedder.encode(query).tolist()
    
    with driver.session() as session:
        result = session.run("""
            CALL db.index.vector.queryNodes('entity_embeddings', $k, $embedding)
            YIELD node, score
            RETURN node.name AS name, labels(node)[0] AS type,
                   score, 
                   coalesce(node.description, "") AS description
            ORDER BY score DESC
        """, k=top_k, embedding=query_embedding)
        
        return [r.data() for r in result]


# ============================================================
# STEP 5: Context Assembly + Final Generation
# ============================================================

ANSWER_SYSTEM = """You are a senior threat intelligence analyst with access to a structured knowledge graph.

Your answers must be:
1. ACCURATE: only cite data from the provided graph context
2. SPECIFIC: use exact entity names, CVE IDs, confidence scores
3. ACTIONABLE: always end with a clear recommendation or implication
4. CITED: reference which data points support each claim

Format: structured markdown with headers if the answer is complex. 
Conversational prose if the answer is simple.

If the graph data doesn't support the answer, explicitly say so."""

def generate_answer(
    question: str,
    graph_data: Optional[dict] = None,
    vector_results: Optional[list] = None,
    conversation_history: Optional[list] = None
) -> str:
    """Generate final answer from assembled context."""
    
    context_parts = []
    
    if graph_data and graph_data.get("success") and graph_data.get("results"):
        context_parts.append(f"## Graph Query Results\nQuery: `{graph_data['query']}`\n\n")
        context_parts.append(json.dumps(graph_data["results"][:15], indent=2, default=str))
    elif graph_data and not graph_data.get("success"):
        context_parts.append(f"## Graph Query Note\nQuery failed: {graph_data.get('error')}")
    
    if vector_results:
        context_parts.append("\n\n## Semantically Related Entities\n")
        for r in vector_results:
            context_parts.append(f"- **{r['name']}** ({r['type']}, relevance: {r['score']:.3f}): {r['description']}")
    
    context = "\n".join(context_parts) if context_parts else "No graph data available."
    
    messages = conversation_history or []
    messages.append({
        "role": "user",
        "content": f"Context from knowledge graph:\n{context}\n\nQuestion: {question}"
    })
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=2000,
        system=ANSWER_SYSTEM,
        messages=messages
    )
    
    return response.content[0].text


# ============================================================
# STEP 6: Full Pipeline
# ============================================================

class QuestionRequest(BaseModel):
    question: str
    conversation_history: Optional[list] = None

class AnswerResponse(BaseModel):
    answer: str
    query_type: str
    cypher_query: Optional[str] = None
    sources_count: int

@app.post("/ask", response_model=AnswerResponse)
async def ask(request: QuestionRequest):
    """Main GraphRAG endpoint."""
    
    question = request.question
    history = request.conversation_history or []
    
    # Route
    route = route_query(question)
    query_type = route["type"]
    entities = route.get("entities", [])
    
    graph_data = None
    vector_results = None
    
    # Execute appropriate retrieval strategy
    if query_type in ("STRUCTURED", "ANALYTICAL", "HYBRID"):
        graph_data = generate_and_execute_cypher(question, entities)
    
    if query_type in ("SEMANTIC", "HYBRID"):
        vector_results = vector_search(question)
    
    # If structured query failed, fall back to vector
    if graph_data and not graph_data.get("success"):
        vector_results = vector_search(question)
    
    # Generate answer
    answer = generate_answer(
        question,
        graph_data=graph_data,
        vector_results=vector_results,
        conversation_history=history
    )
    
    sources = 0
    if graph_data and graph_data.get("results"):
        sources += len(graph_data["results"])
    if vector_results:
        sources += len(vector_results)
    
    return AnswerResponse(
        answer=answer,
        query_type=query_type,
        cypher_query=graph_data["query"] if graph_data and graph_data.get("success") else None,
        sources_count=sources
    )

# Run: uvicorn lab20:app --reload
```

---

## Deployment Configuration

```yaml
# docker-compose.yml — Full production stack
version: '3.8'

services:
  neo4j:
    image: neo4j:5.15-enterprise
    environment:
      - NEO4J_AUTH=neo4j/password123
      - NEO4J_ACCEPT_LICENSE_AGREEMENT=yes
      - NEO4J_dbms_memory_heap_max__size=4G
      - NEO4J_dbms_memory_pagecache_size=2G
      - NEO4J_PLUGINS=["apoc","graph-data-science"]
    volumes:
      - neo4j-data:/data
    ports:
      - "7474:7474"
      - "7687:7687"

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  graphrag-api:
    build: .
    environment:
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - NEO4J_URL=bolt://neo4j:7687
      - REDIS_URL=redis://redis:6379
    ports:
      - "8000:8000"
    depends_on:
      - neo4j
      - redis

volumes:
  neo4j-data:
```

---

## Where Graph Knowledge Representation Is Used (Summary)

| Domain | Application | Graph Problem |
|---|---|---|
| **Cybersecurity** | Threat intelligence, attack paths, SIEM | Traversal, centrality, blast radius |
| **Financial Services** | Fraud detection, KYC, AML, risk | Rings, velocity, counterparty exposure |
| **Healthcare** | Drug interactions, disease pathways, clinical KG | OWL reasoning, pathway analysis |
| **E-Commerce** | Recommendations, product catalog, search | Collaborative filtering, community |
| **Supply Chain** | Supplier risk, disruption modelling | Cascade simulation, single-source |
| **Knowledge Management** | Enterprise search, Q&A, documentation KG | GraphRAG, entity resolution |
| **Life Sciences** | Protein interactions, drug target discovery | GNNs, link prediction |
| **Legal** | Contract analysis, case law graph, precedent | Path queries, ontology reasoning |
| **Social Media** | Influence measurement, community detection | PageRank, Louvain, betweenness |
| **Telecom** | Network topology, fault propagation, root cause | Traversal, shortest path |
| **HR/Org Design** | Org charts, skill graphs, succession planning | Hierarchy traversal, centrality |
| **Government** | Intelligence analysis, sanctions networks | Community detection, entity resolution |
| **Media/Publishing** | Content knowledge graph, topic modelling | Semantic graphs, recommendation |
| **Logistics** | Route optimisation, port dependency | Weighted shortest path, flow |
| **Energy** | Grid dependency, outage propagation | Cascade simulation, critical paths |

---

## The Capstone Project

Build a complete working system using everything from Labs 01–20:

1. **Domain**: choose one from the table above (or threat intelligence if you followed the thread)
2. **Data**: load real data (public datasets or synthetic)
3. **Schema**: design and document a proper ontology (Lab 05–06)
4. **Algorithms**: run centrality + community detection, interpret results (Labs 09–11)
5. **GraphRAG**: build the Q&A endpoint (Lab 12 + this lab)
6. **GNN** (optional): train a link prediction model (Lab 13)
7. **Production**: deploy with Docker Compose, add Redis cache (Lab 19)
8. **Demo**: 10 questions the system can answer that would be impossible with SQL alone

**Success metric**: a stakeholder in your chosen domain can use the system for 30 minutes and get answers they couldn't get before — without knowing anything about graphs.

---

## Curriculum Complete

You have built:
- Graph theory foundations and data model literacy
- Neo4j + Cypher mastery from fundamentals to advanced patterns
- Knowledge graph schema design and OWL ontologies
- RDF/SPARQL for standards-compliant linked data
- All major graph algorithms (traversal, centrality, community)
- GraphRAG with Claude for LLM-grounded reasoning
- Graph Neural Networks for ML on graph data
- Entity resolution pipeline for KG construction from text
- Production deployments: fraud, recommendations, supply chain, cybersecurity
- Scale and performance tuning

The next frontier: **temporal graphs** (how does the graph change over time?), **heterogeneous information networks** (multiple node and edge types in deep learning), and **Neuro-symbolic AI** (combining GNNs with OWL reasoning).
