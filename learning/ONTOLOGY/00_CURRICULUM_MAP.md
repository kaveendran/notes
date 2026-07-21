# Ontology Engineering — Ruthless Curriculum
## For Computer Science & AI Engineers

> **Goal**: Go from zero to building a production-grade ontology engine.
> **Style**: Ruthless. No fluff. Every module has theory → code → lab → project.

---

## The Learning Arc

```
PHASE 1: FOUNDATIONS (Weeks 1–2)
  Logic → Description Logic → RDF/OWL/SPARQL

PHASE 2: TOOLS & ENGINES (Weeks 3–4)
  Protégé → Reasoners → Triple Stores → APIs

PHASE 3: KNOWLEDGE GRAPHS (Weeks 5–6)
  Graph theory → Real KGs → Embedding + Reasoning

PHASE 4: AI INTEGRATION (Weeks 7–8)
  Neuro-symbolic → LLM + Ontology → RAG over KGs

PHASE 5: REAL-WORLD SYSTEMS (Weeks 9–10)
  Digital Twins → Palantir-style Ontology Engines

PHASE 6: BUILD IT (Weeks 11–14)
  Final Project: Your own ontology engine
```

---

## Module Index

| # | Module | Key Outcome |
|---|--------|-------------|
| 01 | [[01_FOUNDATIONS/01_LOGIC_AND_SETS]] | Reason formally about knowledge |
| 02 | [[01_FOUNDATIONS/02_DESCRIPTION_LOGIC]] | Understand the math behind OWL |
| 03 | [[01_FOUNDATIONS/03_ONTOLOGY_ANATOMY]] | Name every part of an ontology |
| 04 | [[02_STANDARDS/01_RDF_AND_RDFS]] | Model triples, build graphs |
| 05 | [[02_STANDARDS/02_OWL]] | Write expressive ontologies |
| 06 | [[02_STANDARDS/03_SPARQL]] | Query any knowledge graph |
| 07 | [[02_STANDARDS/04_SHACL]] | Validate graph data |
| 08 | [[03_TOOLS/01_PROTEGE_AND_EDITORS]] | Build ontologies visually + code |
| 09 | [[03_TOOLS/02_REASONERS]] | Run inference engines |
| 10 | [[03_TOOLS/03_TRIPLE_STORES]] | Deploy persistent KG backends |
| 11 | [[04_KNOWLEDGE_GRAPHS/01_KG_THEORY]] | Graph algorithms on KGs |
| 12 | [[04_KNOWLEDGE_GRAPHS/02_REAL_WORLD_KGs]] | Study Google KG, Wikidata, DBpedia |
| 13 | [[04_KNOWLEDGE_GRAPHS/03_KG_EMBEDDINGS]] | TransE, RotatE, KGE for ML |
| 14 | [[05_AI_INTEGRATION/01_NEURO_SYMBOLIC]] | Combine neural + symbolic reasoning |
| 15 | [[05_AI_INTEGRATION/02_LLM_PLUS_ONTOLOGY]] | Grounding LLMs with ontologies |
| 16 | [[05_AI_INTEGRATION/03_RAG_OVER_KG]] | GraphRAG, KG-augmented generation |
| 17 | [[06_REAL_WORLD/01_DIGITAL_TWINS]] | Ontology-driven digital twins |
| 18 | [[06_REAL_WORLD/02_PALANTIR_ENGINE]] | How Palantir's ontology layer works |
| 19 | [[06_REAL_WORLD/03_INDUSTRY_STANDARDS]] | BRICK, IFC, FIBO, SOSA/SSN |
| 20 | [[07_FINAL_PROJECT/00_ENGINE_OVERVIEW]] | **Build your ontology engine** |

---

## Stack You Will Master

```
Languages:    Python, SPARQL, Turtle/OWL, Cypher
Libraries:    RDFLib, Owlready2, PyKEEN, LangChain, NetworkX
Stores:       Apache Jena Fuseki, Oxigraph, Neo4j, Stardog (trial)
Reasoners:    HermiT, Pellet, ELK, Whelk
Tools:        Protégé, ROBOT, Widoco
Infra:        FastAPI, Docker, PostgreSQL (for hybrid storage)
```

---

## End State

You will have built:
1. A **domain ontology** (healthcare or manufacturing)
2. A **SPARQL + REST API** query layer
3. A **reasoning engine** that infers new facts
4. A **LLM grounding layer** that uses your ontology for RAG
5. A **digital twin prototype** backed by your ontology
6. A **Palantir-inspired object layer** with lineage tracking
