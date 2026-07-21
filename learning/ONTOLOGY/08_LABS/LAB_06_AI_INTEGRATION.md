# Lab 06 — AI Integration (LLM + Ontology + RAG)

> Build systems where LLMs reason over structured knowledge. These labs cover neuro-symbolic patterns, SPARQL-grounded chatbots, and GraphRAG.

---

## Lab 9.1 — SPARQL-Grounded Chatbot with Claude

```python
from anthropic import Anthropic
from SPARQLWrapper import SPARQLWrapper, JSON

client = Anthropic()
sparql = SPARQLWrapper("http://localhost:3030/lab_medical/sparql")
sparql.setReturnFormat(JSON)

ONTOLOGY_SCHEMA = """
Medical Knowledge Graph Schema
Prefix: med: <http://example.org/medical#>

Classes: Doctor, Patient, Surgeon, Drug, Diagnosis, Hospital
Properties:
  treats (Doctor → Patient)
  prescribes (Doctor → Drug)
  diagnoses (Doctor → Diagnosis)
  worksAt (Doctor → Hospital)
  hasDiagnosis (Patient → Diagnosis)
  hasName (xsd:string)
  hasAge (xsd:integer)
  hasSpecialty (xsd:string)
"""

TOOLS = [
    {
        "name": "query_knowledge_graph",
        "description": "Execute a SPARQL SELECT query against the medical knowledge graph.",
        "input_schema": {
            "type": "object",
            "properties": {
                "sparql_query": {
                    "type": "string",
                    "description": "Valid SPARQL 1.1 SELECT query using med: prefix"
                },
                "explanation": {
                    "type": "string",
                    "description": "Why you are running this query"
                }
            },
            "required": ["sparql_query", "explanation"]
        }
    }
]

def execute_sparql(query: str) -> str:
    try:
        sparql.setQuery(query)
        results = sparql.query().convert()["results"]["bindings"]
        if not results:
            return "No results found in the knowledge graph."
        rows = [{k: v["value"].split("#")[-1] for k, v in b.items()} for b in results]
        return str(rows)
    except Exception as e:
        return f"SPARQL error: {str(e)}"

def chat(user_message: str, conversation_history: list) -> str:
    conversation_history.append({"role": "user", "content": user_message})

    while True:
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=1024,
            system=f"""You are a medical knowledge graph assistant.
Use the query_knowledge_graph tool to answer questions precisely.
Always query before answering factual questions. Do not guess.

{ONTOLOGY_SCHEMA}""",
            tools=TOOLS,
            messages=conversation_history,
        )

        if response.stop_reason == "end_turn":
            answer = response.content[0].text
            conversation_history.append({"role": "assistant", "content": answer})
            return answer

        if response.stop_reason == "tool_use":
            conversation_history.append({
                "role": "assistant",
                "content": response.content
            })

            tool_results = []
            for block in response.content:
                if block.type == "tool_use":
                    print(f"  [SPARQL] {block.input.get('explanation', '')}")
                    print(f"  Query: {block.input['sparql_query'][:100]}...")
                    result = execute_sparql(block.input["sparql_query"])
                    tool_results.append({
                        "type": "tool_result",
                        "tool_use_id": block.id,
                        "content": result
                    })

            conversation_history.append({
                "role": "user",
                "content": tool_results
            })

# Run the chatbot
history = []
questions = [
    "Which doctors are in the knowledge graph?",
    "Who does Alice treat?",
    "What is the average age of patients?",
    "Which cardiologists work at City Hospital?",
]

for q in questions:
    print(f"\nQ: {q}")
    answer = chat(q, history)
    print(f"A: {answer}")
```

---

## Lab 9.2 — Text to RDF Extraction Pipeline

```python
from anthropic import Anthropic
from rdflib import Graph, Namespace, RDF, Literal, URIRef
from rdflib.namespace import XSD
from pyshacl import validate
import json
import re

client = Anthropic()
MED = Namespace("http://example.org/medical#")

EXTRACT_PROMPT = """Extract all medical entities and relations from the clinical note below.

Output ONLY valid JSON with this exact structure:
{
  "entities": [
    {"id": "short_snake_case_id", "type": "Doctor|Patient|Drug|Diagnosis|Hospital", "name": "Full Name"}
  ],
  "relations": [
    {"subject_id": "id", "predicate": "treats|prescribes|diagnoses|worksAt|hasDiagnosis", "object_id": "id"}
  ]
}

Rules:
- id must be lowercase with underscores, no spaces
- Only use the types and predicates listed above
- A relation predicate must match its domain/range (e.g., treats: Doctor→Patient)
"""

def extract_knowledge(text: str) -> dict:
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        messages=[{
            "role": "user",
            "content": f"{EXTRACT_PROMPT}\n\nClinical note:\n{text}"
        }]
    )
    raw = response.content[0].text.strip()
    # Strip markdown code blocks if present
    raw = re.sub(r"```(?:json)?", "", raw).strip()
    return json.loads(raw)

def to_rdf(extracted: dict) -> Graph:
    g = Graph()
    g.bind("med", MED)

    for ent in extracted["entities"]:
        uri = MED[ent["id"]]
        g.add((uri, RDF.type, MED[ent["type"]]))
        g.add((uri, MED.hasName, Literal(ent["name"], datatype=XSD.string)))

    for rel in extracted["relations"]:
        subj = MED[rel["subject_id"]]
        obj  = MED[rel["object_id"]]
        g.add((subj, MED[rel["predicate"]], obj))

    return g

def validate_rdf(g: Graph, shapes_path: str) -> tuple[bool, str]:
    shapes_g = Graph()
    shapes_g.parse(shapes_path)
    conforms, _, text = validate(g, shacl_graph=shapes_g)
    return conforms, text

# Test with clinical notes
notes = [
    "Dr. Sarah Martinez at City Hospital diagnosed patient John Chen with Type 2 Diabetes and prescribed Metformin 500mg.",
    "Cardiologist Dr. Williams treated patients Emma Thompson and David Park for hypertension at General Hospital. He also prescribed Lisinopril to Emma.",
    "Patient record: Bob Lee (age 45) was seen by Dr. Alice Chen. Diagnosis: Hypertension. Prescribed: Amlodipine.",
]

for i, note in enumerate(notes, 1):
    print(f"\n--- Note {i} ---")
    print(note)

    extracted = extract_knowledge(note)
    print(f"\nExtracted:")
    print(f"  Entities: {[e['name'] for e in extracted['entities']]}")
    print(f"  Relations: {[(r['subject_id'], r['predicate'], r['object_id']) for r in extracted['relations']]}")

    g = to_rdf(extracted)
    print(f"  RDF triples: {len(g)}")

    # Save each extraction
    g.serialize(f"extracted_{i}.ttl", format="turtle")

# Merge all graphs
merged = Graph()
merged.bind("med", MED)
for i in range(1, len(notes)+1):
    merged.parse(f"extracted_{i}.ttl", format="turtle")

print(f"\nMerged graph: {len(merged)} triples")
merged.serialize("merged_kg.ttl", format="turtle")
```

---

## Lab 9.3 — GraphRAG: Community Detection + LLM Answering

```python
from rdflib import Graph, RDF, OWL, RDFS, URIRef
import networkx as nx
from anthropic import Anthropic
import json

client = Anthropic()

def rdf_to_networkx(kg: Graph) -> nx.Graph:
    G = nx.Graph()
    for s, p, o in kg:
        if isinstance(s, URIRef) and isinstance(o, URIRef):
            s_name = str(s).split("#")[-1]
            o_name = str(o).split("#")[-1]
            p_name = str(p).split("#")[-1]
            G.add_edge(s_name, o_name, relation=p_name)
    return G

def detect_communities(G: nx.Graph) -> dict[int, list[str]]:
    # Louvain community detection
    try:
        import community as community_louvain
        partition = community_louvain.best_partition(G)
    except ImportError:
        # Fallback: greedy modularity
        from networkx.algorithms.community import greedy_modularity_communities
        comms = list(greedy_modularity_communities(G))
        partition = {}
        for i, comm in enumerate(comms):
            for node in comm:
                partition[node] = i

    communities = {}
    for node, comm_id in partition.items():
        communities.setdefault(comm_id, []).append(node)
    return communities

def summarize_community(nodes: list[str], G: nx.Graph) -> str:
    edges = []
    for u, v, data in G.edges(data=True):
        if u in set(nodes) or v in set(nodes):
            edges.append(f"{u} --[{data.get('relation', '')}]--> {v}")

    context = "\n".join(edges[:40])

    resp = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=200,
        messages=[{
            "role": "user",
            "content": f"""Summarize this knowledge graph community in 2-3 sentences.
What do these entities have in common? What are their key relationships?

Edges:
{context}"""
        }]
    )
    return resp.content[0].text.strip()

def build_graphrag_index(ttl_path: str) -> dict:
    kg = Graph()
    kg.parse(ttl_path)

    G = rdf_to_networkx(kg)
    communities = detect_communities(G)

    print(f"Graph: {G.number_of_nodes()} nodes, {G.number_of_edges()} edges")
    print(f"Communities detected: {len(communities)}")

    summaries = {}
    for comm_id, nodes in communities.items():
        if len(nodes) < 2:
            continue
        print(f"  Summarizing community {comm_id} ({len(nodes)} nodes)...")
        summaries[comm_id] = {
            "nodes": nodes,
            "summary": summarize_community(nodes, G)
        }

    return summaries

def graphrag_query(question: str, index: dict) -> str:
    all_summaries = "\n\n".join(
        f"Community {cid} ({len(v['nodes'])} entities: {', '.join(v['nodes'][:5])}...):\n{v['summary']}"
        for cid, v in index.items()
    )

    resp = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=512,
        messages=[{
            "role": "user",
            "content": f"""You are answering questions about a medical knowledge graph.
Use the community summaries below to answer the question.
If multiple communities are relevant, synthesize across them.

{all_summaries}

Question: {question}"""
        }]
    )
    return resp.content[0].text

# Run it
index = build_graphrag_index("merged_kg.ttl")

# Save index
with open("graphrag_index.json", "w") as f:
    json.dump(index, f, indent=2)

# Query
questions = [
    "What types of medical professionals are in this knowledge graph?",
    "Which patients have been diagnosed with serious conditions?",
    "Give me an overview of the medical treatments recorded.",
]

for q in questions:
    print(f"\nQ: {q}")
    print(f"A: {graphrag_query(q, index)}")
```

---

## Lab 9.4 — Ontology-Constrained LLM Classification

Force LLM output to respect the class hierarchy from your ontology.

```python
from anthropic import Anthropic
from owlready2 import *
from rdflib import Graph, RDFS, URIRef
import json

client = Anthropic()

# Load ontology hierarchy
onto = get_ontology("http://example.org/medical.owl")
with onto:
    class Person(Thing): pass
    class HealthProfessional(Person): pass
    class Doctor(HealthProfessional): pass
    class Surgeon(Doctor): pass
    class Specialist(Doctor): pass
    class GeneralPractitioner(Doctor): pass
    class Nurse(HealthProfessional): pass
    class Patient(Person): pass

# Build valid class hierarchy dict
def build_hierarchy(root_class) -> dict:
    hierarchy = {}
    for cls in onto.classes():
        parents = [p.name for p in cls.is_a if isinstance(p, type) and p != owl.Thing]
        hierarchy[cls.name] = parents
    return hierarchy

hierarchy = build_hierarchy(Thing)
valid_classes = list(hierarchy.keys())

CLASSIFY_PROMPT = f"""Classify the medical entity described in the text.
You MUST choose one of these exact classes: {valid_classes}
The class hierarchy (child → parents) is: {json.dumps(hierarchy, indent=2)}
Choose the most specific class that fits. Output ONLY the class name, nothing else."""

def classify_entity(description: str) -> str:
    resp = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=50,
        messages=[{
            "role": "user",
            "content": f"{CLASSIFY_PROMPT}\n\nEntity: {description}"
        }]
    )
    predicted = resp.content[0].text.strip()

    # Validate against ontology
    if predicted not in valid_classes:
        # Find closest valid class
        predicted = "Person"  # fallback

    return predicted

test_entities = [
    "Dr. Smith performs cardiac surgeries at the hospital.",
    "Nurse Johnson administers medications in the ICU.",
    "Mr. Brown was admitted for treatment of diabetes.",
    "Dr. Lee handles general checkups and referrals.",
    "Dr. Chen specializes in pediatric neurology.",
]

for entity in test_entities:
    cls = classify_entity(entity)
    parents = hierarchy.get(cls, [])
    print(f"'{entity[:40]}...' → {cls} (parents: {parents})")
```
