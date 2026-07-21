# RAG over Knowledge Graphs — Grounding LLMs with Structured Knowledge

> Unstructured RAG retrieves chunks. KG-RAG retrieves facts. The difference is precision, multi-hop reasoning, and no hallucination on known facts.

---

## 1. Why KG-RAG Over Plain RAG

| | Vector RAG | KG-RAG |
|---|---|---|
| **Retrieval unit** | Text chunks | Triples / subgraphs |
| **Multi-hop** | Weak (depends on chunk coverage) | Strong (graph traversal) |
| **Precision** | Approximate | Exact (SPARQL) |
| **Hallucination** | Can hallucinate known facts | Known facts from KG = grounded |
| **Schema awareness** | No | Full (ontology) |
| **Update** | Re-embed on change | Insert triple |

**Best case for KG-RAG**: structured domains (medicine, law, finance) where facts have strict relationships and precision matters.

---

## 2. Architecture Patterns

### Pattern A — Text-to-SPARQL (T2SPARQL)

```
User question
     ↓
LLM generates SPARQL
     ↓
Execute on triple store
     ↓
Format results as context
     ↓
LLM generates answer
```

### Pattern B — Subgraph Retrieval + LLM

```
User question
     ↓
Entity linking (find relevant entities in KG)
     ↓
Subgraph extraction (k-hop neighborhood)
     ↓
Linearize subgraph to text
     ↓
LLM generates answer from subgraph
```

### Pattern C — GraphRAG (Microsoft, 2024)

```
Full corpus
     ↓
Extract entities + relations (LLM)
     ↓
Build KG
     ↓
Community detection (Leiden algorithm)
     ↓
LLM generates community summaries
     ↓
Query: hierarchical search over communities
     ↓
Final answer synthesis
```

---

## 3. Pattern A: Text-to-SPARQL Pipeline

```python
from anthropic import Anthropic
from SPARQLWrapper import SPARQLWrapper, JSON

client = Anthropic()

ONTOLOGY_SCHEMA = """
Ontology: Medical Knowledge Graph
Prefix: med: <http://example.org/medical#>

Classes: med:Doctor, med:Patient, med:Drug, med:Diagnosis, med:Hospital

Object Properties:
  med:treats (Doctor → Patient)
  med:prescribes (Doctor → Drug)
  med:diagnoses (Doctor → Diagnosis)
  med:worksAt (Doctor → Hospital)
  med:hasDiagnosis (Patient → Diagnosis)

Data Properties:
  med:hasName (xsd:string)
  med:hasAge (xsd:integer)
  med:hasSpecialty (xsd:string)

Sample individuals: med:alice (Doctor), med:bob (Patient)
"""

def generate_sparql(question: str) -> str:
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=512,
        system=f"""You are a SPARQL expert. Given the ontology schema below, 
generate a valid SPARQL 1.1 SELECT query to answer the user's question.
Output ONLY the SPARQL query, nothing else.

{ONTOLOGY_SCHEMA}""",
        messages=[{"role": "user", "content": question}]
    )
    return response.content[0].text.strip()

def execute_sparql(query: str, endpoint: str) -> list[dict]:
    sparql = SPARQLWrapper(endpoint)
    sparql.setReturnFormat(JSON)
    sparql.setQuery(query)
    try:
        results = sparql.query().convert()
        return results["results"]["bindings"]
    except Exception as e:
        return [{"error": str(e)}]

def format_results(bindings: list[dict]) -> str:
    if not bindings:
        return "No results found."
    rows = []
    for b in bindings:
        row = {k: v["value"] for k, v in b.items()}
        rows.append(str(row))
    return "\n".join(rows)

def answer_question(question: str, endpoint: str) -> str:
    # Step 1: Generate SPARQL
    sparql_query = generate_sparql(question)
    print(f"Generated SPARQL:\n{sparql_query}\n")

    # Step 2: Execute
    results = execute_sparql(sparql_query, endpoint)
    formatted = format_results(results)

    # Step 3: Generate final answer
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=512,
        messages=[{
            "role": "user",
            "content": f"""Question: {question}

SPARQL results:
{formatted}

Answer the question based only on the SPARQL results. 
If results are empty, say the information is not in the knowledge base."""
        }]
    )
    return response.content[0].text

# Usage
endpoint = "http://localhost:3030/medical/sparql"
answer = answer_question(
    "Which doctors treat patients with hypertension?",
    endpoint
)
print(answer)
```

---

## 4. Pattern B: Subgraph Retrieval

```python
from rdflib import Graph, URIRef
from anthropic import Anthropic
import json

client = Anthropic()

class SubgraphRetriever:
    def __init__(self, kg: Graph):
        self.kg = kg

    def find_entity(self, name: str) -> URIRef | None:
        """Simple string match on rdfs:label."""
        from rdflib.namespace import RDFS
        for s, p, o in self.kg.triples((None, RDFS.label, None)):
            if name.lower() in str(o).lower():
                return s
        return None

    def extract_subgraph(self, entity: URIRef, k_hops: int = 2) -> list[tuple]:
        """BFS k-hop neighborhood."""
        visited = {entity}
        frontier = {entity}
        triples = []

        for _ in range(k_hops):
            next_frontier = set()
            for node in frontier:
                for s, p, o in self.kg.triples((node, None, None)):
                    triples.append((str(s), str(p), str(o)))
                    if o not in visited and isinstance(o, URIRef):
                        next_frontier.add(o)
                        visited.add(o)
                for s, p, o in self.kg.triples((None, None, node)):
                    triples.append((str(s), str(p), str(o)))
                    if s not in visited:
                        next_frontier.add(s)
                        visited.add(s)
            frontier = next_frontier

        return triples

    def linearize(self, triples: list[tuple]) -> str:
        lines = []
        for s, p, o in triples:
            s_label = s.split("#")[-1].split("/")[-1]
            p_label = p.split("#")[-1].split("/")[-1]
            o_label = o.split("#")[-1].split("/")[-1]
            lines.append(f"{s_label} --{p_label}--> {o_label}")
        return "\n".join(lines)


def kg_rag_answer(question: str, retriever: SubgraphRetriever) -> str:
    # 1. Extract key entities from question
    resp = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=256,
        messages=[{
            "role": "user",
            "content": f"Extract the key named entities from this question as a JSON list. Only output JSON.\nQuestion: {question}"
        }]
    )
    entities = json.loads(resp.content[0].text)

    # 2. Retrieve subgraphs for each entity
    all_triples = []
    for entity_name in entities:
        entity = retriever.find_entity(entity_name)
        if entity:
            all_triples.extend(retriever.extract_subgraph(entity, k_hops=2))

    context = retriever.linearize(list(set(all_triples)))

    # 3. Answer
    resp = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=512,
        messages=[{
            "role": "user",
            "content": f"""Knowledge Graph context:
{context}

Question: {question}
Answer based only on the knowledge graph context above."""
        }]
    )
    return resp.content[0].text


# Usage
g = Graph()
g.parse("medical.ttl")
retriever = SubgraphRetriever(g)
print(kg_rag_answer("What does Dr. Smith specialize in?", retriever))
```

---

## 5. Pattern C: GraphRAG — Community-Based

```python
import networkx as nx
from anthropic import Anthropic
from rdflib import Graph, RDF, OWL
import community as community_louvain  # python-louvain

client = Anthropic()

def build_networkx_from_rdf(kg: Graph) -> nx.Graph:
    G = nx.Graph()
    for s, p, o in kg:
        if isinstance(s, URIRef) and isinstance(o, URIRef):
            s_label = str(s).split("#")[-1]
            o_label = str(o).split("#")[-1]
            G.add_edge(s_label, o_label, relation=str(p).split("#")[-1])
    return G

def detect_communities(G: nx.Graph) -> dict[str, int]:
    return community_louvain.best_partition(G)

def summarize_community(nodes: list[str], G: nx.Graph) -> str:
    subgraph_edges = []
    for u, v, data in G.edges(data=True):
        if u in nodes or v in nodes:
            subgraph_edges.append(f"{u} --{data.get('relation','')}→ {v}")

    context = "\n".join(subgraph_edges[:50])  # cap for token budget

    resp = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=256,
        messages=[{
            "role": "user",
            "content": f"""Summarize this knowledge graph community in 2-3 sentences.
Focus on what these entities have in common and their key relationships.

Graph edges:
{context}"""
        }]
    )
    return resp.content[0].text

def graphrag_index(kg: Graph) -> dict[int, str]:
    G = build_networkx_from_rdf(kg)
    partition = detect_communities(G)

    # Group nodes by community
    communities = {}
    for node, community_id in partition.items():
        communities.setdefault(community_id, []).append(node)

    # Summarize each community
    summaries = {}
    for comm_id, nodes in communities.items():
        print(f"Summarizing community {comm_id} ({len(nodes)} nodes)...")
        summaries[comm_id] = summarize_community(nodes, G)

    return summaries

def graphrag_query(question: str, summaries: dict[int, str]) -> str:
    # Find relevant communities
    all_summaries = "\n\n".join(
        f"Community {cid}:\n{summary}"
        for cid, summary in summaries.items()
    )

    resp = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        messages=[{
            "role": "user",
            "content": f"""Based on these knowledge graph community summaries,
answer the question. Use multiple communities if needed.

{all_summaries}

Question: {question}"""
        }]
    )
    return resp.content[0].text
```

---

## 6. Tool-Calling Agent with SPARQL

Build a full agent that decides when to query the KG.

```python
from anthropic import Anthropic
from SPARQLWrapper import SPARQLWrapper, JSON
import json

client = Anthropic()

TOOLS = [
    {
        "name": "sparql_query",
        "description": "Execute a SPARQL query against the medical knowledge graph to get precise facts.",
        "input_schema": {
            "type": "object",
            "properties": {
                "query": {
                    "type": "string",
                    "description": "A valid SPARQL 1.1 SELECT query"
                }
            },
            "required": ["query"]
        }
    },
    {
        "name": "get_entity_details",
        "description": "Get all known facts about a specific entity by its name.",
        "input_schema": {
            "type": "object",
            "properties": {
                "entity_name": {
                    "type": "string",
                    "description": "The name of the entity to look up"
                }
            },
            "required": ["entity_name"]
        }
    }
]

def execute_tool(tool_name: str, tool_input: dict, endpoint: str) -> str:
    sparql = SPARQLWrapper(endpoint)
    sparql.setReturnFormat(JSON)

    if tool_name == "sparql_query":
        sparql.setQuery(tool_input["query"])
        results = sparql.query().convert()
        bindings = results["results"]["bindings"]
        if not bindings:
            return "No results found."
        return json.dumps([{k: v["value"] for k, v in b.items()} for b in bindings], indent=2)

    elif tool_name == "get_entity_details":
        name = tool_input["entity_name"]
        sparql.setQuery(f"""
            PREFIX med: <http://example.org/medical#>
            PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
            SELECT ?p ?o WHERE {{
                ?entity rdfs:label "{name}"@en ;
                        ?p ?o .
            }}
        """)
        results = sparql.query().convert()
        bindings = results["results"]["bindings"]
        return json.dumps([{k: v["value"] for k, v in b.items()} for b in bindings], indent=2)

def kg_agent(question: str, endpoint: str) -> str:
    messages = [{"role": "user", "content": question}]

    system = """You are a medical knowledge graph assistant. 
Use the SPARQL tools to find precise answers from the knowledge base.
Always query the knowledge graph before answering factual questions."""

    while True:
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=1024,
            system=system,
            tools=TOOLS,
            messages=messages
        )

        if response.stop_reason == "end_turn":
            return response.content[0].text

        if response.stop_reason == "tool_use":
            messages.append({"role": "assistant", "content": response.content})

            tool_results = []
            for block in response.content:
                if block.type == "tool_use":
                    result = execute_tool(block.name, block.input, endpoint)
                    tool_results.append({
                        "type": "tool_result",
                        "tool_use_id": block.id,
                        "content": result
                    })

            messages.append({"role": "user", "content": tool_results})

# Usage
answer = kg_agent(
    "Which doctors at City Hospital treat patients over 60 with diabetes?",
    "http://localhost:3030/medical/sparql"
)
print(answer)
```

---

## 7. Hybrid: Dense Retrieval + SPARQL

For cases where entity names in the question don't match exactly.

```python
from sentence_transformers import SentenceTransformer
import numpy as np
from rdflib import Graph
from rdflib.namespace import RDFS

class HybridKGRetriever:
    def __init__(self, kg: Graph, sparql_endpoint: str):
        self.kg = kg
        self.endpoint = sparql_endpoint
        self.encoder = SentenceTransformer("all-MiniLM-L6-v2")
        self._build_entity_index()

    def _build_entity_index(self):
        self.entities = []
        self.entity_labels = []
        for s, _, label in self.kg.triples((None, RDFS.label, None)):
            self.entities.append(str(s))
            self.entity_labels.append(str(label))

        if self.entity_labels:
            self.entity_embeddings = self.encoder.encode(self.entity_labels)

    def find_entities(self, question: str, top_k: int = 3) -> list[str]:
        q_emb = self.encoder.encode([question])
        scores = np.dot(self.entity_embeddings, q_emb.T).squeeze()
        top_idxs = np.argsort(scores)[::-1][:top_k]
        return [self.entities[i] for i in top_idxs]

    def retrieve_and_answer(self, question: str) -> str:
        # Step 1: Find relevant entities via dense retrieval
        entities = self.find_entities(question)

        # Step 2: Build a SPARQL query anchored to those entities
        entity_values = " ".join(f"<{e}>" for e in entities)
        sparql_q = f"""
            SELECT ?s ?p ?o WHERE {{
                VALUES ?s {{ {entity_values} }}
                ?s ?p ?o .
            }}
        """

        # Step 3: Execute and return context
        from SPARQLWrapper import SPARQLWrapper, JSON
        sw = SPARQLWrapper(self.endpoint)
        sw.setReturnFormat(JSON)
        sw.setQuery(sparql_q)
        results = sw.query().convert()["results"]["bindings"]
        return results
```

---

## Key Takeaways

1. T2SPARQL is the most precise pattern — the LLM generates SPARQL, the triple store executes it exactly
2. Subgraph retrieval is the fallback when T2SPARQL fails — k-hop BFS around linked entities
3. GraphRAG's community summaries are good for "what is this domain about" queries, not precision lookups
4. Tool-calling agents outperform one-shot T2SPARQL — they can self-correct by retrying failed queries
5. Hybrid dense + SPARQL handles fuzzy entity names while keeping factual precision
