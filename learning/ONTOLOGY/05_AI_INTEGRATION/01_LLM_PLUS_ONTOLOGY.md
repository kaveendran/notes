# LLM + Ontology — Neuro-Symbolic AI

> LLMs are powerful but hallucinate. Ontologies are precise but rigid.
> Together they're production-ready.

---

## 1. The Problem Each Solves

| Capability | LLM Only | Ontology Only | Combined |
|---|---|---|---|
| Natural language understanding | ✓ | ✗ | ✓ |
| Formal reasoning | ✗ | ✓ | ✓ |
| Consistency guarantee | ✗ | ✓ | ✓ |
| Common sense | ✓ | ✗ | ✓ |
| Domain precision | Hallucination risk | ✓ | ✓ |
| Explainability | Opaque | ✓ | ✓ |
| Scalable knowledge update | ✗ | ✓ | ✓ |

---

## 2. Pattern 1 — Ontology-Grounded RAG

The simplest and most impactful pattern.

```
User Question → LLM converts to SPARQL → SPARQL queries KG
             → KG returns facts → LLM generates grounded answer
```

```python
from langchain.graphs import RdfGraph
from langchain.chains import GraphSparqlQAChain
from langchain_anthropic import ChatAnthropic

# Connect to your ontology endpoint
graph = RdfGraph(
    source_file="medical.ttl",
    serialization="turtle",
    standard="rdf"
)

# Set up chain
llm = ChatAnthropic(model="claude-sonnet-4-6")
chain = GraphSparqlQAChain.from_llm(
    llm, 
    graph=graph,
    verbose=True,
    return_sparql_query=True
)

result = chain.invoke("Which doctors treat patients over 60?")
print(result["result"])
print(result["sparql_query"])  # See what SPARQL was generated
```

---

## 3. Pattern 2 — Text to OWL (Ontology Population)

LLMs extract structured knowledge from unstructured text.

```python
from anthropic import Anthropic
from rdflib import Graph, Namespace, RDF, RDFS, Literal

client = Anthropic()

SYSTEM_PROMPT = """
You are an ontology population agent. 
Given text, extract entities and relationships as RDF triples in Turtle format.

Use these classes: :Person, :Organization, :Drug, :Disease, :Treatment
Use these properties: :worksAt, :treats, :causes, :hasSymptom, :prescribes

Output ONLY valid Turtle syntax. No explanation.
"""

def text_to_rdf(text: str) -> Graph:
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        system=SYSTEM_PROMPT,
        messages=[{
            "role": "user",
            "content": f"Extract RDF triples from:\n\n{text}"
        }]
    )
    
    turtle_text = response.content[0].text
    
    g = Graph()
    g.bind("", Namespace("http://example.org/medical#"))
    g.parse(data=turtle_text, format="turtle")
    return g

# Example
clinical_note = """
Dr. Sarah Johnson at Massachusetts General Hospital treated patient 
James Wilson for Type 2 Diabetes using Metformin. The patient also 
showed symptoms of hypertension.
"""

g = text_to_rdf(clinical_note)
print(g.serialize(format="turtle"))
```

**Output**:
```turtle
:DrSarahJohnson a :Person ;
    :worksAt :MassachusettsGeneralHospital .

:JamesWilson a :Person .

:Metformin a :Drug .
:Type2Diabetes a :Disease .

:DrSarahJohnson :treats :JamesWilson .
:DrSarahJohnson :prescribes :Metformin .
:JamesWilson :hasDiagnosis :Type2Diabetes .
:JamesWilson :hasSymptom :Hypertension .
```

---

## 4. Pattern 3 — LLM as Ontology Reasoner Explainer

```python
def explain_inference(ontology_turtle: str, inferred_fact: str) -> str:
    """Ask the LLM to explain WHY the reasoner inferred this fact"""
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=512,
        messages=[{
            "role": "user",
            "content": f"""
Given this ontology:

{ontology_turtle}

The DL reasoner inferred: {inferred_fact}

Explain step-by-step why this was inferred, 
using plain English that a non-expert can understand.
"""
        }]
    )
    return response.content[0].text
```

---

## 5. Pattern 4 — Ontology-Constrained Generation

Force LLM outputs to conform to your ontology schema.

```python
import json
from owlready2 import *

def get_ontology_schema(onto) -> dict:
    """Extract schema from ontology for LLM prompt"""
    schema = {
        "classes": [c.name for c in onto.classes()],
        "object_properties": [p.name for p in onto.object_properties()],
        "data_properties": [p.name for p in onto.data_properties()]
    }
    return schema

onto = get_ontology("hospital.owl").load()
schema = get_ontology_schema(onto)

SYSTEM = f"""
You are a medical data extractor. Extract structured data from clinical notes.
You must only use these classes: {schema['classes']}
You must only use these properties: {schema['object_properties'] + schema['data_properties']}

Output as JSON-LD that conforms to this schema.
"""

# Now LLM is constrained to your ontology vocabulary
```

---

## 6. Pattern 5 — GraphRAG

Microsoft's GraphRAG approach — use community detection on KG for better context.

```
Documents → LLM extracts KG → Store in graph DB
Query → Find relevant graph communities → Use as context → LLM answers
```

```python
# Simplified GraphRAG pipeline
import networkx as nx
from rdflib import Graph
from anthropic import Anthropic

def build_networkx_from_rdf(rdf_graph: Graph) -> nx.Graph:
    """Convert RDF graph to NetworkX for community detection"""
    nx_graph = nx.Graph()
    for s, p, o in rdf_graph:
        if not isinstance(o, Literal):
            nx_graph.add_edge(str(s), str(o), relation=str(p))
    return nx_graph

def find_relevant_community(nx_graph, query_entities, n_hops=2):
    """Find subgraph relevant to query entities"""
    relevant_nodes = set(query_entities)
    for entity in query_entities:
        if entity in nx_graph:
            neighbors = nx.single_source_shortest_path_length(
                nx_graph, entity, cutoff=n_hops
            )
            relevant_nodes.update(neighbors.keys())
    return nx_graph.subgraph(relevant_nodes)

def graphrag_query(question: str, rdf_graph: Graph) -> str:
    # 1. Extract entities from question
    client = Anthropic()
    entities_response = client.messages.create(
        model="claude-haiku-4-5-20251001",
        max_tokens=256,
        messages=[{
            "role": "user",
            "content": f"Extract entity names from: '{question}'. Return JSON array."
        }]
    )
    entities = json.loads(entities_response.content[0].text)
    
    # 2. Find relevant KG subgraph
    nx_g = build_networkx_from_rdf(rdf_graph)
    subgraph = find_relevant_community(nx_g, entities)
    
    # 3. Convert subgraph to text context
    context_triples = list(subgraph.edges(data=True))[:50]
    context = "\n".join([f"{s} --{d['relation']}--> {o}" 
                          for s, o, d in context_triples])
    
    # 4. Generate answer with context
    answer = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=512,
        messages=[{
            "role": "user",
            "content": f"Context from knowledge graph:\n{context}\n\nQuestion: {question}"
        }]
    )
    return answer.content[0].text
```

---

## 7. Neuro-Symbolic Reasoning

True neuro-symbolic: the neural network IS the reasoner.

### Neural Theorem Provers (NTP)
```python
# The neural network learns to do backward chaining
# Fact: grandfather(X,Z) :- father(X,Y), father(Y,Z)
# This rule is represented as vector operations

# Libraries to explore:
# - NELL (Never Ending Language Learner)
# - Neural LP (Differentiable ILP)
# - RotatE (relational rotation)
```

### LNN (Logical Neural Networks) — IBM
```python
# pip install lnn
from lnn import Model, Predicate, And, Implies, Variable, Fact

# Define predicates
Doctor = Predicate("Doctor")
Specialist = Predicate("Specialist")
Surgeon = Predicate("Surgeon")

x = Variable("x")

# Define rule with learned weights
rule = Implies(And(Doctor(x), Specialist(x)), Surgeon(x))

model = Model()
model["rule"] = rule

# Facts (with confidence)
model.add_data({
    Doctor: {"alice": Fact.TRUE, "bob": Fact.FALSE},
    Specialist: {"alice": Fact.TRUE},
})

# Infer
model.infer()
print(model["Surgeon"].state())  # alice has high confidence
```

---

## Lab 9.1 — Build a SPARQL-Grounded Chatbot

```python
from anthropic import Anthropic
from SPARQLWrapper import SPARQLWrapper, JSON
import re

client = Anthropic()
sparql_endpoint = SPARQLWrapper("http://localhost:3030/medical/sparql")
sparql_endpoint.setReturnFormat(JSON)

def execute_sparql(query: str) -> list[dict]:
    sparql_endpoint.setQuery(query)
    results = sparql_endpoint.query().convert()
    return results["results"]["bindings"]

def chat_with_kg(user_message: str, conversation_history: list) -> str:
    # Step 1: Generate SPARQL
    history_with_message = conversation_history + [{
        "role": "user",
        "content": f"""
Convert this question to SPARQL for querying a medical knowledge graph.
Ontology prefix: PREFIX ex: <http://example.org/medical#>

Question: {user_message}

Output ONLY the SPARQL query, no explanation.
"""
    }]
    
    sparql_response = client.messages.create(
        model="claude-haiku-4-5-20251001",
        max_tokens=512,
        messages=history_with_message
    )
    
    sparql_query = sparql_response.content[0].text.strip()
    
    # Step 2: Execute SPARQL
    try:
        results = execute_sparql(sparql_query)
        kg_context = json.dumps(results, indent=2)
    except Exception as e:
        kg_context = f"Query error: {e}"
    
    # Step 3: Generate natural language answer
    final_response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        system="You are a medical knowledge assistant. Use the KG query results to answer accurately.",
        messages=[{
            "role": "user",
            "content": f"Question: {user_message}\n\nKG Results:\n{kg_context}\n\nAnswer:"
        }]
    )
    
    return final_response.content[0].text

# Interactive chat
history = []
while True:
    question = input("You: ")
    answer = chat_with_kg(question, history)
    print(f"Assistant: {answer}\n")
```

---

## Key Takeaways

1. The core pattern: LLM for language, ontology for ground truth
2. Text → RDF population: LLMs automate ontology population at scale
3. GraphRAG: community detection on KG gives better context than vector RAG
4. Constrain LLM outputs with ontology schema to prevent hallucination
5. True neuro-symbolic: LNN and Neural TPs are research frontier
