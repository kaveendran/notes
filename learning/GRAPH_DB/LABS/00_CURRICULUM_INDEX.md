# Graph Databases & Knowledge Representation — Lab Curriculum

> **Goal**: Go from graph theory fundamentals to production-grade knowledge graph systems. Each lab builds on the previous using a single continuous project: a **Threat Intelligence Knowledge Graph** that connects cyber vulnerabilities, actors, assets, and attack paths — exactly the kind of system used in enterprise security, supply chain analysis, and AI-augmented research.

---

## What This Curriculum Is

This is NOT a reformat of Neo4j docs. It is a **bottom-up build** through four layers:

```
Layer 4 — Production Systems        (Labs 17–20)
Layer 3 — Applied Graph AI          (Labs 12–16)
Layer 2 — Graph Algorithms          (Labs 09–11)
Layer 1 — Foundations & Databases   (Labs 01–08)
```

By Lab 20 you have: a fully operational GraphRAG system where an LLM reasons over a structured knowledge graph to answer questions no pure vector search could handle.

---

## Why Graph? The Core Problem

Relational databases model **things and their properties**.  
Graph databases model **things, their properties, AND the relationships between them as first-class data**.

```
Relational: "Who are Alice's friends?" → JOIN users ON friends.friend_id = users.id
Graph:       "Who are Alice's friends?" → MATCH (alice)-[:FRIEND]->(f) RETURN f

Relational: "Who are Alice's friends-of-friends in fintech?" → 3 JOINs + filter
Graph:       MATCH (alice)-[:FRIEND*2]->(f) WHERE f.industry = "fintech" RETURN f
             → Same syntax, just change the depth number
```

**The deeper the relationship chain, the worse relational gets. Graph stays constant.**

---

## When to Reach for a Graph Database

| Problem Signal                         | Why Graph Wins                                                  |
| -------------------------------------- | --------------------------------------------------------------- |
| "How are A and B connected?"           | Path queries are native, not bolted-on JOINs                    |
| Data has variable-depth hierarchies    | Recursive SQL is painful; graph is trivial                      |
| Relationships carry attributes         | Edge properties are first-class (weight, timestamp, confidence) |
| Entity resolution across sources       | Merging duplicates is a graph unification problem               |
| Fraud rings, supply chain loops        | Cycle detection is a built-in algorithm                         |
| Recommendations ("people like you...") | Collaborative filtering is a graph traversal                    |
| "Explain why this decision was made"   | The explanation IS a path through the graph                     |

---

## Graph DB Landscape

| Database           | Model                      | Query Language   | Best For                           |
| ------------------ | -------------------------- | ---------------- | ---------------------------------- |
| **Neo4j**          | Property Graph             | Cypher           | General purpose, industry standard |
| **Amazon Neptune** | Property Graph + RDF       | Gremlin / SPARQL | AWS-native, dual model             |
| **ArangoDB**       | Multi-model (doc+graph)    | AQL              | Flexible, self-hosted              |
| **TigerGraph**     | Property Graph             | GSQL             | Large-scale analytics              |
| **Stardog**        | Knowledge Graph / RDF      | SPARQL + Stardog | Enterprise ontologies              |
| **Memgraph**       | Property Graph (in-memory) | Cypher           | Real-time, streaming               |
| **Dgraph**         | Property Graph             | DQL / GraphQL    | Distributed, open source           |
| **Weaviate**       | Vector + Graph hybrid      | GraphQL          | RAG-first, semantic search         |

---

## Curriculum Map

```
PHASE 1 — GRAPH THEORY FOUNDATIONS
  Lab 01  Graph Theory — Nodes, Edges, Paths, and What Makes a Graph
  Lab 02  Graph Data Models — Property Graph vs RDF vs Hypergraph

PHASE 2 — GRAPH DATABASES: NEO4J + CYPHER
  Lab 03  Neo4j Setup + Cypher Fundamentals
  Lab 04  Advanced Cypher — Paths, Aggregations, Subqueries
  Lab 05  Graph Schema Design — Modeling Real Problems

PHASE 3 — KNOWLEDGE REPRESENTATION
  Lab 06  Knowledge Graphs — Ontologies, Taxonomies, and Semantics
  Lab 07  RDF Triples + SPARQL Queries
  Lab 08  OWL Ontologies + Automated Reasoning

PHASE 4 — GRAPH ALGORITHMS
  Lab 09  Traversal Algorithms — BFS, DFS, Shortest Path
  Lab 10  Centrality — PageRank, Betweenness, Eigenvector
  Lab 11  Community Detection — Louvain, Label Propagation

PHASE 5 — APPLIED GRAPH AI
  Lab 12  GraphRAG — Grounding LLMs with Knowledge Graphs
  Lab 13  Graph Neural Networks — Message Passing + GCN
  Lab 14  Entity Resolution + Knowledge Graph Construction

PHASE 6 — REAL-WORLD SYSTEMS
  Lab 15  Fraud Detection — Ring Transactions + Velocity Analysis
  Lab 16  Recommendation Engine — Collaborative Filtering on Graphs
  Lab 17  Supply Chain Knowledge Graph — Risk Propagation
  Lab 18  Cyber Security — Attack Graph Analysis (MITRE ATT&CK)

PHASE 7 — PRODUCTION
  Lab 19  Graph at Scale — Sharding, Replication, Performance
  Lab 20  Production GraphRAG — Neo4j + Embeddings + Claude
```

---

## Lab Files

| Lab | File                         | Core Concept                                                  |
| --- | ---------------------------- | ------------------------------------------------------------- |
| 01  | [[01_GRAPH_THEORY]]          | Nodes, edges, directed, weighted, paths, cycles, complexity   |
| 02  | [[02_GRAPH_DATA_MODELS]]     | Property Graph, RDF Triple Store, Hypergraph — when each fits |
| 03  | [[03_NEO4J_AND_CYPHER]]      | Docker setup, MATCH/CREATE/MERGE, first queries               |
| 04  | [[04_ADVANCED_CYPHER]]       | Path queries, WITH/UNWIND, APOC, GDS library                  |
| 05  | [[05_SCHEMA_DESIGN]]         | Node/relationship naming, property placement, index strategy  |
| 06  | [[06_KNOWLEDGE_GRAPHS]]      | Ontologies, entity typing, Wikidata, Google KG patterns       |
| 07  | [[07_RDF_AND_SPARQL]]        | Triples, named graphs, SPARQL SELECT/CONSTRUCT/ASK            |
| 08  | [[08_OWL_AND_REASONING]]     | Classes, properties, restrictions, Pellet/HermiT inference    |
| 09  | [[09_TRAVERSAL_ALGORITHMS]]  | BFS, DFS, Dijkstra, A* — in Cypher + Python                   |
| 10  | [[10_CENTRALITY_ALGORITHMS]] | PageRank, Betweenness, Closeness, Degree — GDS                |
| 11  | [[11_COMMUNITY_DETECTION]]   | Louvain, Label Propagation, WCC, Triangle Count               |
| 12  | [[12_GRAPH_RAG]]             | Entity extraction, KG + vector hybrid, Microsoft GraphRAG     |
| 13  | [[13_GRAPH_NEURAL_NETWORKS]] | Message passing, GCN, GraphSAGE, PyTorch Geometric            |
| 14  | [[14_ENTITY_RESOLUTION]]     | NER, coreference, KG construction pipeline                    |
| 15  | [[15_FRAUD_DETECTION]]       | Ring transactions, shared devices, velocity rules             |
| 16  | [[16_RECOMMENDATION_ENGINE]] | Collaborative filtering, content-based, hybrid graph          |
| 17  | [[17_SUPPLY_CHAIN_KG]]       | Supplier graph, single-source dependency, risk propagation    |
| 18  | [[18_CYBER_SECURITY_GRAPH]]  | MITRE ATT&CK, attack paths, blast radius analysis             |
| 19  | [[19_GRAPH_AT_SCALE]]        | Neo4j Fabric, Amazon Neptune, read replicas, caching          |
| 20  | [[20_GRAPHRAG_ARCHITECTURE]] | Production Neo4j + embeddings + LLM integration               |

---

## Key Vocabulary (Before You Start)

| Term                | What It Is                                      | Analogy                                   |
| ------------------- | ----------------------------------------------- | ----------------------------------------- |
| Node / Vertex       | An entity in the graph                          | Row in a table                            |
| Edge / Relationship | A connection between two nodes                  | Foreign key — but with its own properties |
| Label               | The type of a node (`:Person`, `:Company`)      | Table name                                |
| Relationship Type   | The type of an edge (`WORKS_AT`, `KNOWS`)       | The name of the join                      |
| Property            | Key-value attribute on a node or edge           | Column value                              |
| Traversal           | Following edges from node to node               | Walking a path                            |
| Pattern             | A template for what to match in the graph       | SQL WHERE clause                          |
| Ontology            | Formal schema of entity types and relationships | Database schema + business rules          |
| Triple              | Subject → Predicate → Object (RDF model)        | A single fact sentence                    |
| Community           | A cluster of densely connected nodes            | A team within a company                   |
| Centrality          | How "important" a node is in the network        | Influence score                           |
| GraphRAG            | Using a knowledge graph to ground LLM answers   | RAG but with structured reasoning paths   |

---

## Prerequisites

- Python 3.11+
- Basic SQL and data modeling comfort
- Docker (for Neo4j)
- API key for Claude (for Labs 12, 20)
