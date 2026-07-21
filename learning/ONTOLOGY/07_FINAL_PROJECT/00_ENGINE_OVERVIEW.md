# Final Project — Build Your Own Ontology Engine

> This is not a tutorial project. This is a production-grade system.
> By the end, you will have built something you can put on your resume.

---

## Project: MindForge Ontology Engine

**MindForge** is a Palantir-inspired ontology engine for the healthcare domain.

### What You're Building

```
┌──────────────────────────────────────────────────────────┐
│                  MindForge Ontology Engine               │
│                                                          │
│  1. Healthcare Ontology (OWL 2 DL)                      │
│  2. Object API (FastAPI + SPARQL)                        │
│  3. OWL Reasoner integration (HermiT via owlready2)     │
│  4. SHACL validation layer                               │
│  5. LLM grounding layer (Claude + SPARQL)                │
│  6. Digital Twin component (real-time IoT simulation)    │
│  7. Audit trail + lineage tracking                       │
│  8. Web UI (Streamlit or React)                          │
└──────────────────────────────────────────────────────────┘
```

---

## Phase 1 — Core Ontology (Week 11)

### 1.1 Healthcare Domain Ontology

Build this in Protégé first, then export to Turtle.

**Classes to model**:
```
MedicalEntity
├── Person
│   ├── HealthProfessional
│   │   ├── Doctor
│   │   │   ├── GeneralPractitioner
│   │   │   ├── Specialist
│   │   │   │   ├── Cardiologist
│   │   │   │   ├── Neurologist
│   │   │   │   └── Surgeon
│   │   ├── Nurse
│   │   │   ├── RegisteredNurse
│   │   │   └── NursePractitioner
│   │   └── Pharmacist
│   └── Patient
│       ├── InPatient
│       ├── OutPatient
│       └── EmergencyPatient
├── Organization
│   ├── Hospital
│   ├── Clinic
│   └── Pharmacy
├── MedicalCondition
│   ├── Disease
│   ├── Syndrome
│   └── Injury
├── Medication
│   ├── PrescriptionDrug
│   └── OTCDrug
└── MedicalProcedure
    ├── Surgery
    ├── Diagnostic
    └── Treatment
```

**Key properties**:
```
Object Properties:
  treats (Doctor → Patient)
  prescribes (Doctor → Medication)
  diagnoses (Doctor → MedicalCondition)
  worksAt (HealthProfessional → Organization)
  administeredBy (Medication → HealthProfessional)
  isPartOf (Organization → Organization)
  hasCondition (Patient → MedicalCondition)
  contraindicatedWith (Medication → Medication) [symmetric]

Data Properties:
  name (Person → xsd:string)
  age (Person → xsd:integer)
  licenseNumber (HealthProfessional → xsd:string)
  dosage (Medication → xsd:string)
  admissionDate (InPatient → xsd:dateTime)
```

**Axioms that enable inference**:
```
# A Surgeon is a Doctor who performs surgeries
Surgeon ≡ Doctor ⊓ ∃performs.Surgery

# ICU patients need at least 2 nurses
ICUPatient ⊑ (≥2 assignedTo Nurse)

# Doctors who treat emergency patients are on-call
∃treats.EmergencyPatient ⊑ OnCallDoctor

# Prescriptions must use licensed professionals
prescribes rdfs:domain HealthProfessional
prescribes rdfs:range Medication
```

### 1.2 Ontology File Structure
```
mindforge/
├── ontology/
│   ├── core/
│   │   ├── medical_core.ttl          # Base classes
│   │   ├── medical_properties.ttl    # All properties
│   │   └── medical_individuals.ttl   # Sample data
│   ├── shapes/
│   │   ├── doctor_shapes.ttl         # SHACL for Doctor
│   │   ├── patient_shapes.ttl        # SHACL for Patient
│   │   └── medication_shapes.ttl     # SHACL for Medication
│   └── rules/
│       └── medical_rules.ttl         # SWRL / OWL rules
```

---

## Phase 2 — Object API (Week 12)

### 2.1 FastAPI Application Structure

```
mindforge/
├── api/
│   ├── main.py                       # FastAPI app
│   ├── routers/
│   │   ├── objects.py                # Object CRUD
│   │   ├── links.py                  # Link traversal
│   │   ├── actions.py                # Action execution
│   │   ├── query.py                  # SPARQL passthrough
│   │   └── reasoning.py              # Inference endpoints
│   ├── core/
│   │   ├── ontology_registry.py      # Object type definitions
│   │   ├── object_resolver.py        # Resolve objects from triple store
│   │   ├── link_traverser.py         # Follow links
│   │   ├── action_engine.py          # Execute actions
│   │   ├── reasoning_engine.py       # OWL reasoning
│   │   ├── validation.py             # SHACL validation
│   │   └── audit_logger.py           # Audit trail
│   └── models/
│       ├── object_types.py           # Pydantic models
│       └── responses.py
├── storage/
│   ├── triple_store.py               # Fuseki client
│   └── cache.py                      # Redis cache
├── ai/
│   ├── sparql_generator.py           # LLM → SPARQL
│   └── grounding_agent.py            # Claude + ontology tools
└── docker-compose.yml
```

### 2.2 Core Engine Implementation

```python
# api/core/ontology_registry.py

from dataclasses import dataclass, field
from typing import Any

@dataclass
class PropertyDef:
    name: str
    property_type: str          # "object" or "data"
    range_type: str             # Class or XSD type
    required: bool = False
    multivalued: bool = False

@dataclass
class LinkDef:
    name: str
    from_type: str
    to_type: str
    cardinality: str            # "one-to-one", "one-to-many", "many-to-many"
    inverse_name: str | None = None

@dataclass
class ObjectTypeDef:
    name: str
    iri: str
    parent_types: list[str]
    properties: list[PropertyDef]
    description: str = ""

class OntologyRegistry:
    """Central registry of all object types and links in the ontology"""
    
    def __init__(self):
        self._object_types: dict[str, ObjectTypeDef] = {}
        self._links: dict[str, LinkDef] = {}
    
    def register_object_type(self, obj_type: ObjectTypeDef):
        self._object_types[obj_type.name] = obj_type
    
    def register_link(self, link: LinkDef):
        self._links[link.name] = link
    
    def get_object_type(self, name: str) -> ObjectTypeDef | None:
        return self._object_types.get(name)
    
    def get_link(self, name: str) -> LinkDef | None:
        return self._links.get(name)
    
    def get_all_object_types(self) -> list[ObjectTypeDef]:
        return list(self._object_types.values())
    
    def load_from_ontology(self, graph):
        """Auto-populate registry from OWL ontology"""
        from rdflib import OWL, RDFS, RDF
        
        for cls in graph.subjects(RDF.type, OWL.Class):
            if not isinstance(cls, BNode):
                name = cls.split("#")[-1] if "#" in str(cls) else cls.split("/")[-1]
                parents = [
                    str(p).split("#")[-1] 
                    for p in graph.objects(cls, RDFS.subClassOf)
                    if not isinstance(p, BNode)
                ]
                self.register_object_type(ObjectTypeDef(
                    name=name,
                    iri=str(cls),
                    parent_types=parents,
                    properties=[]
                ))
```

```python
# api/core/object_resolver.py

from rdflib import Graph, URIRef, RDF
from .ontology_registry import OntologyRegistry
from storage.triple_store import TripleStoreClient

class ObjectResolver:
    def __init__(self, registry: OntologyRegistry, store: TripleStoreClient):
        self.registry = registry
        self.store = store
    
    def get_object(self, object_type: str, object_id: str, 
                   user_context: dict) -> dict | None:
        obj_def = self.registry.get_object_type(object_type)
        if not obj_def:
            raise ValueError(f"Unknown object type: {object_type}")
        
        query = f"""
            PREFIX ex: <http://example.org/medical#>
            PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
            
            SELECT ?prop ?value WHERE {{
                ex:{object_id} a ex:{object_type} ;
                               ?prop ?value .
            }}
        """
        
        results = self.store.query(query)
        if not results:
            return None
        
        obj = {"id": object_id, "type": object_type}
        for row in results:
            prop_name = str(row["prop"]).split("#")[-1]
            obj[prop_name] = str(row["value"])
        
        return obj
    
    def list_objects(self, object_type: str, filters: dict = None,
                     limit: int = 100, offset: int = 0) -> list[dict]:
        filter_clauses = ""
        if filters:
            for prop, value in filters.items():
                filter_clauses += f'\n    ?obj ex:{prop} "{value}" .'
        
        query = f"""
            PREFIX ex: <http://example.org/medical#>
            
            SELECT DISTINCT ?obj WHERE {{
                ?obj a ex:{object_type} .
                {filter_clauses}
            }}
            LIMIT {limit}
            OFFSET {offset}
        """
        
        objects = []
        for row in self.store.query(query):
            obj_id = str(row["obj"]).split("#")[-1]
            obj = self.get_object(object_type, obj_id, {})
            if obj:
                objects.append(obj)
        
        return objects
```

```python
# api/routers/objects.py

from fastapi import APIRouter, HTTPException, Query, Depends
from typing import Optional
from ..core.object_resolver import ObjectResolver
from ..core.audit_logger import AuditLogger

router = APIRouter(prefix="/api/v1/objects", tags=["objects"])

@router.get("/{object_type}")
async def list_objects(
    object_type: str,
    limit: int = Query(default=100, le=1000),
    offset: int = Query(default=0),
    resolver: ObjectResolver = Depends(get_resolver),
    audit: AuditLogger = Depends(get_audit)
):
    objects = resolver.list_objects(object_type, limit=limit, offset=offset)
    audit.log("system", "READ", object_type, "*")
    return {"objects": objects, "count": len(objects)}

@router.get("/{object_type}/{object_id}")
async def get_object(
    object_type: str,
    object_id: str,
    resolver: ObjectResolver = Depends(get_resolver)
):
    obj = resolver.get_object(object_type, object_id, {})
    if not obj:
        raise HTTPException(404, f"{object_type} '{object_id}' not found")
    return obj

@router.get("/{object_type}/{object_id}/links/{link_type}")
async def get_linked_objects(
    object_type: str,
    object_id: str,
    link_type: str,
    traverser = Depends(get_traverser)
):
    linked = traverser.traverse(object_type, object_id, link_type)
    return {"linked_objects": linked}

@router.post("/{object_type}")
async def create_object(
    object_type: str,
    body: dict,
    resolver: ObjectResolver = Depends(get_resolver),
    validator = Depends(get_validator),
    audit: AuditLogger = Depends(get_audit)
):
    # Validate against SHACL shapes
    violations = validator.validate_object(object_type, body)
    if violations:
        raise HTTPException(422, {"violations": violations})
    
    # Store in triple store
    obj_id = resolver.create_object(object_type, body)
    
    # Audit
    audit.log("system", "CREATE", object_type, obj_id, new_value=body)
    
    return {"id": obj_id, "type": object_type, **body}
```

---

## Phase 3 — Reasoning and AI Layer (Week 13)

### 3.1 Reasoning Engine

```python
# api/core/reasoning_engine.py

from owlready2 import get_ontology, sync_reasoner_hermit
from rdflib import Graph
from owlrl import DeductiveClosure, OWLRL_Semantics

class ReasoningEngine:
    def __init__(self, ontology_path: str):
        self.ontology_path = ontology_path
    
    def infer_facts(self, instance_data: Graph) -> Graph:
        """Run OWL-RL reasoning over base ontology + instance data"""
        combined = Graph()
        combined.parse(self.ontology_path, format="turtle")
        combined += instance_data
        
        DeductiveClosure(OWLRL_Semantics).expand(combined)
        return combined
    
    def classify_individual(self, individual_iri: str, 
                             graph: Graph) -> list[str]:
        """Return all classes an individual belongs to (including inferred)"""
        inferred = self.infer_facts(graph)
        
        from rdflib import URIRef, RDF
        individual = URIRef(individual_iri)
        
        return [
            str(cls) for _, _, cls 
            in inferred.triples((individual, RDF.type, None))
        ]
    
    def check_consistency(self, graph: Graph) -> tuple[bool, list[str]]:
        """Check if the graph is OWL-consistent"""
        try:
            combined = Graph()
            combined.parse(self.ontology_path, format="turtle")
            combined += graph
            DeductiveClosure(OWLRL_Semantics).expand(combined)
            return True, []
        except Exception as e:
            return False, [str(e)]
    
    def get_violated_constraints(self, graph: Graph) -> list[dict]:
        """Run SHACL validation and return violations"""
        from pyshacl import validate
        shapes = Graph()
        shapes.parse("ontology/shapes/", format="turtle")
        
        conforms, _, report_text = validate(
            graph,
            shacl_graph=shapes,
            inference="rdfs"
        )
        
        violations = []
        if not conforms:
            # Parse violations from report
            violations = self._parse_violations(report_text)
        
        return violations
```

### 3.2 AI Grounding Agent

```python
# ai/grounding_agent.py

import json
from anthropic import Anthropic
from ..core.object_resolver import ObjectResolver
from ..core.link_traverser import LinkTraverser
from ..storage.triple_store import TripleStoreClient

class OntologyGroundedAgent:
    """Claude agent grounded in the MindForge ontology"""
    
    def __init__(self, resolver: ObjectResolver, 
                 traverser: LinkTraverser,
                 store: TripleStoreClient):
        self.client = Anthropic()
        self.resolver = resolver
        self.traverser = traverser
        self.store = store
        
        self.tools = [
            {
                "name": "search_objects",
                "description": "Search for objects of a given type with optional filters",
                "input_schema": {
                    "type": "object",
                    "properties": {
                        "object_type": {"type": "string", 
                                       "description": "The type of object (Doctor, Patient, Medication, etc.)"},
                        "filters": {"type": "object", 
                                   "description": "Key-value pairs to filter by"},
                        "limit": {"type": "integer", "default": 10}
                    },
                    "required": ["object_type"]
                }
            },
            {
                "name": "get_object",
                "description": "Get a specific object by ID",
                "input_schema": {
                    "type": "object",
                    "properties": {
                        "object_type": {"type": "string"},
                        "object_id": {"type": "string"}
                    },
                    "required": ["object_type", "object_id"]
                }
            },
            {
                "name": "traverse_link",
                "description": "Follow a relationship from an object to related objects",
                "input_schema": {
                    "type": "object",
                    "properties": {
                        "from_type": {"type": "string"},
                        "from_id": {"type": "string"},
                        "link_type": {"type": "string", 
                                     "description": "The relationship (treats, prescribes, worksAt, etc.)"}
                    },
                    "required": ["from_type", "from_id", "link_type"]
                }
            },
            {
                "name": "run_sparql",
                "description": "Run a custom SPARQL query for complex questions",
                "input_schema": {
                    "type": "object",
                    "properties": {
                        "query": {"type": "string"}
                    },
                    "required": ["query"]
                }
            }
        ]
    
    def chat(self, user_message: str, history: list = None) -> str:
        messages = (history or []) + [
            {"role": "user", "content": user_message}
        ]
        
        system = """You are an AI assistant for the MindForge healthcare ontology engine.
You have access to tools to query the knowledge graph.
Always ground your answers in actual data from the ontology.
If data is not available, say so — don't guess."""
        
        while True:
            response = self.client.messages.create(
                model="claude-sonnet-4-6",
                max_tokens=4096,
                system=system,
                tools=self.tools,
                messages=messages
            )
            
            if response.stop_reason == "end_turn":
                return response.content[0].text
            
            # Handle tool calls
            tool_calls = [b for b in response.content if b.type == "tool_use"]
            
            messages.append({"role": "assistant", "content": response.content})
            tool_results = []
            
            for tool_call in tool_calls:
                result = self._execute_tool(tool_call.name, tool_call.input)
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": tool_call.id,
                    "content": json.dumps(result)
                })
            
            messages.append({"role": "user", "content": tool_results})
    
    def _execute_tool(self, tool_name: str, inputs: dict) -> dict:
        if tool_name == "search_objects":
            results = self.resolver.list_objects(
                inputs["object_type"],
                filters=inputs.get("filters"),
                limit=inputs.get("limit", 10)
            )
            return {"objects": results}
        
        elif tool_name == "get_object":
            obj = self.resolver.get_object(
                inputs["object_type"], inputs["object_id"], {}
            )
            return obj or {"error": "not found"}
        
        elif tool_name == "traverse_link":
            linked = self.traverser.traverse(
                inputs["from_type"], inputs["from_id"], inputs["link_type"]
            )
            return {"linked_objects": linked}
        
        elif tool_name == "run_sparql":
            results = self.store.query(inputs["query"])
            return {"results": results}
        
        return {"error": f"Unknown tool: {tool_name}"}
```

---

## Phase 4 — Integration and UI (Week 14)

### 4.1 Docker Compose Full Stack

```yaml
# docker-compose.yml
version: '3.9'

services:
  fuseki:
    image: stain/jena-fuseki
    ports:
      - "3030:3030"
    volumes:
      - fuseki_data:/fuseki
    environment:
      - ADMIN_PASSWORD=admin123
      - FUSEKI_DATASET_1=medical
    command: --update --mem /medical

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  api:
    build: .
    ports:
      - "8000:8000"
    depends_on:
      - fuseki
      - redis
    environment:
      - FUSEKI_URL=http://fuseki:3030
      - REDIS_URL=redis://redis:6379
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - ONTOLOGY_PATH=/app/ontology/core
    volumes:
      - ./ontology:/app/ontology

  ui:
    build: ./ui
    ports:
      - "8501:8501"
    depends_on:
      - api
    environment:
      - API_URL=http://api:8000

volumes:
  fuseki_data:
```

### 4.2 Streamlit UI

```python
# ui/app.py
import streamlit as st
import requests

API_URL = "http://localhost:8000/api/v1"

st.title("MindForge Ontology Engine")

tab1, tab2, tab3, tab4 = st.tabs(["Objects", "Query", "AI Chat", "Reasoning"])

with tab1:
    st.header("Browse Objects")
    
    object_type = st.selectbox("Object Type", 
                                ["Doctor", "Patient", "Medication", 
                                 "Hospital", "MedicalCondition"])
    
    if st.button("Load Objects"):
        resp = requests.get(f"{API_URL}/objects/{object_type}")
        objects = resp.json()["objects"]
        st.dataframe(objects)
    
    # Object detail
    obj_id = st.text_input("Object ID for detail view")
    if obj_id:
        resp = requests.get(f"{API_URL}/objects/{object_type}/{obj_id}")
        st.json(resp.json())
        
        # Show linked objects
        link_type = st.selectbox("Follow link", ["treats", "prescribes", "worksAt"])
        if st.button("Traverse"):
            resp = requests.get(f"{API_URL}/objects/{object_type}/{obj_id}/links/{link_type}")
            st.json(resp.json())

with tab2:
    st.header("SPARQL Query")
    
    query = st.text_area("SPARQL Query", height=200, value="""
PREFIX ex: <http://example.org/medical#>
SELECT ?doctor ?patient WHERE {
    ?doctor a ex:Doctor ;
            ex:treats ?patient .
}
LIMIT 10
    """)
    
    if st.button("Execute Query"):
        resp = requests.post(f"{API_URL}/query/sparql", 
                            json={"query": query})
        st.json(resp.json())

with tab3:
    st.header("AI Chat (Ontology Grounded)")
    
    if "messages" not in st.session_state:
        st.session_state.messages = []
    
    for msg in st.session_state.messages:
        with st.chat_message(msg["role"]):
            st.write(msg["content"])
    
    if prompt := st.chat_input("Ask about the healthcare knowledge graph..."):
        st.session_state.messages.append({"role": "user", "content": prompt})
        
        resp = requests.post(f"{API_URL}/ai/chat", 
                            json={"message": prompt,
                                  "history": st.session_state.messages[:-1]})
        answer = resp.json()["answer"]
        
        st.session_state.messages.append({"role": "assistant", "content": answer})
        st.rerun()

with tab4:
    st.header("Reasoning")
    
    st.subheader("Infer Classes for Individual")
    individual_id = st.text_input("Individual IRI")
    if st.button("Classify"):
        resp = requests.get(f"{API_URL}/reasoning/classify/{individual_id}")
        st.json(resp.json())
    
    st.subheader("Consistency Check")
    if st.button("Check KB Consistency"):
        resp = requests.get(f"{API_URL}/reasoning/consistency")
        result = resp.json()
        if result["consistent"]:
            st.success("Knowledge base is consistent!")
        else:
            st.error(f"Inconsistency detected: {result['violations']}")
```

---

## Evaluation Criteria

Your engine will be evaluated on:

| Criterion | Weight | Check |
|---|---|---|
| OWL ontology correctness | 20% | HermiT passes without errors |
| Reasoning inference works | 20% | New facts inferred correctly |
| SPARQL API responds correctly | 15% | All endpoints return right data |
| SHACL validation rejects bad data | 15% | Bad instances caught |
| LLM agent uses tools correctly | 15% | Grounded answers, not hallucinations |
| Audit trail complete | 10% | All mutations logged |
| UI is usable | 5% | Can browse objects and chat |

---

## Stretch Goals

1. **Federation**: Query across two ontology instances (hospital A + hospital B)
2. **KG Embeddings**: Train TransE on your KG, expose link prediction API
3. **Temporal reasoning**: Add time-stamped assertions, query "what was true on date X"
4. **Digital Twin**: Add real-time MQTT sensor simulation updating the ontology
5. **Export**: Generate FHIR R4 JSON from your ontology data
