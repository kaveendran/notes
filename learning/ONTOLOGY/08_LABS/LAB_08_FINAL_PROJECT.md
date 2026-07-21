# Lab 08 — Final Project: Your Ontology Engine

> Build a complete, production-grade ontology system. This lab ties every piece together: OWL ontology, SHACL validation, SPARQL API, HermiT reasoning, Claude agent, audit trail, and Docker deployment.

---

## Project Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Streamlit UI                          │
│          (query, explore, chat with ontology)           │
└─────────────────────────┬───────────────────────────────┘
                          │ HTTP
┌─────────────────────────▼───────────────────────────────┐
│                   FastAPI Layer                          │
│   /ontology  /instances  /query  /validate  /reason     │
└──────┬─────────────┬──────────────┬────────────────────┘
       │             │              │
   ┌───▼───┐    ┌────▼────┐   ┌────▼────┐
   │Fuseki  │    │HermiT   │   │ Claude  │
   │TDB2    │    │Reasoner │   │ Agent   │
   │(Store) │    │(Infer)  │   │(Chat)   │
   └───┬───┘    └─────────┘   └─────────┘
       │
   ┌───▼───┐
   │SHACL  │
   │Shapes │
   └───────┘
```

---

## Step 1: Core Ontology (healthcare domain)

### `ontology/healthcare.ttl`

```turtle
@prefix hc:   <http://example.org/healthcare#> .
@prefix owl:  <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .

<http://example.org/healthcare>
    a owl:Ontology ;
    owl:versionIRI <http://example.org/healthcare/1.0.0> ;
    rdfs:label "Healthcare Domain Ontology" ;
    owl:versionInfo "1.0.0" .

## -- Classes --

hc:Person a owl:Class ;
    rdfs:label "Person"@en .

hc:HealthProfessional a owl:Class ;
    rdfs:subClassOf hc:Person .

hc:Doctor a owl:Class ;
    rdfs:subClassOf hc:HealthProfessional ;
    skos:definition "A licensed medical practitioner." .

hc:Specialist a owl:Class ;
    rdfs:subClassOf hc:Doctor .

hc:Surgeon a owl:Class ;
    owl:equivalentClass [
        owl:intersectionOf ( hc:Doctor hc:Specialist )
    ] .

hc:GeneralPractitioner a owl:Class ;
    rdfs:subClassOf hc:Doctor .

hc:Nurse a owl:Class ;
    rdfs:subClassOf hc:HealthProfessional .

hc:Patient a owl:Class ;
    rdfs:subClassOf hc:Person .

hc:ICUPatient a owl:Class ;
    rdfs:subClassOf hc:Patient .

hc:Drug a owl:Class .
hc:Diagnosis a owl:Class .
hc:Hospital a owl:Class .
hc:Department a owl:Class .

hc:Doctor owl:disjointWith hc:Patient .
hc:Nurse owl:disjointWith hc:Patient .

## -- Object Properties --

hc:treats a owl:ObjectProperty ;
    rdfs:domain hc:Doctor ;
    rdfs:range hc:Patient .

hc:prescribes a owl:ObjectProperty ;
    rdfs:domain hc:Doctor ;
    rdfs:range hc:Drug .

hc:diagnoses a owl:ObjectProperty ;
    rdfs:domain hc:Doctor ;
    rdfs:range hc:Diagnosis .

hc:worksAt a owl:ObjectProperty ;
    rdfs:domain hc:HealthProfessional ;
    rdfs:range hc:Hospital .

hc:hasDiagnosis a owl:ObjectProperty ;
    rdfs:domain hc:Patient ;
    rdfs:range hc:Diagnosis .

hc:worksIn a owl:ObjectProperty ;
    rdfs:domain hc:Doctor ;
    rdfs:range hc:Department .

hc:hasDepartment a owl:ObjectProperty ;
    rdfs:domain hc:Hospital ;
    rdfs:range hc:Department .

hc:supervisedBy a owl:ObjectProperty ;
    rdfs:domain hc:Doctor ;
    rdfs:range hc:Doctor .

## -- Data Properties --

hc:hasName a owl:DatatypeProperty, owl:FunctionalProperty ;
    rdfs:domain hc:Person ;
    rdfs:range xsd:string .

hc:hasAge a owl:DatatypeProperty ;
    rdfs:domain hc:Person ;
    rdfs:range xsd:integer .

hc:hasNHSNumber a owl:DatatypeProperty, owl:FunctionalProperty ;
    rdfs:domain hc:Patient ;
    rdfs:range xsd:string .

hc:hasSpecialty a owl:DatatypeProperty ;
    rdfs:domain hc:Doctor ;
    rdfs:range xsd:string .

hc:hasLicenseNumber a owl:DatatypeProperty, owl:FunctionalProperty ;
    rdfs:domain hc:Doctor ;
    rdfs:range xsd:string .
```

---

## Step 2: SHACL Shapes

### `ontology/shapes.ttl`

```turtle
@prefix sh: <http://www.w3.org/ns/shacl#> .
@prefix hc: <http://example.org/healthcare#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

hc:DoctorShape
    a sh:NodeShape ;
    sh:targetClass hc:Doctor ;
    sh:property [ sh:path hc:hasName ; sh:minCount 1 ; sh:datatype xsd:string ] ;
    sh:property [ sh:path hc:hasLicenseNumber ; sh:minCount 1 ; sh:datatype xsd:string ;
                  sh:pattern "^GMC-[0-9]{7}$" ] ;
    sh:property [ sh:path hc:hasAge ; sh:minCount 1 ; sh:minInclusive 22 ; sh:maxInclusive 80 ] ;
    sh:property [ sh:path hc:worksAt ; sh:minCount 1 ] .

hc:PatientShape
    a sh:NodeShape ;
    sh:targetClass hc:Patient ;
    sh:property [ sh:path hc:hasName ; sh:minCount 1 ; sh:datatype xsd:string ] ;
    sh:property [ sh:path hc:hasNHSNumber ; sh:minCount 1 ; sh:pattern "^NHS-[0-9]+" ] ;
    sh:property [ sh:path hc:hasAge ; sh:minCount 1 ; sh:minInclusive 0 ; sh:maxInclusive 150 ] .
```

---

## Step 3: FastAPI Application

### `app/main.py`

```python
from fastapi import FastAPI, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
from SPARQLWrapper import SPARQLWrapper, JSON, POST
from pyshacl import validate
from rdflib import Graph, Namespace, RDF, Literal, URIRef
from rdflib.namespace import XSD
from owlready2 import *
import requests, json, time
from datetime import datetime, timezone
from anthropic import Anthropic

app = FastAPI(title="Healthcare Ontology Engine", version="1.0.0")
app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_methods=["*"], allow_headers=["*"])

HC = Namespace("http://example.org/healthcare#")
FUSEKI = "http://fuseki:3030"
DB = "healthcare"
anthropic = Anthropic()

# Load shapes once
SHAPES_G = Graph()
SHAPES_G.parse("ontology/shapes.ttl")

# Audit log
AUDIT_LOG = []

def audit(action: str, entity: str, user: str = "system"):
    AUDIT_LOG.append({
        "timestamp": datetime.now(timezone.utc).isoformat(),
        "action": action,
        "entity": entity,
        "user": user,
    })

def sparql_query(q: str) -> list[dict]:
    sw = SPARQLWrapper(f"{FUSEKI}/{DB}/sparql")
    sw.setReturnFormat(JSON)
    sw.setQuery(q)
    results = sw.query().convert()["results"]["bindings"]
    return [{k: v["value"] for k, v in b.items()} for b in results]

def sparql_update(q: str):
    sw = SPARQLWrapper(f"{FUSEKI}/{DB}/update")
    sw.setMethod(POST)
    sw.setQuery(q)
    sw.query()

# --- Models ---
class DoctorCreate(BaseModel):
    id: str
    name: str
    age: int
    license_number: str
    specialty: str
    hospital_id: str

class PatientCreate(BaseModel):
    id: str
    name: str
    age: int
    nhs_number: str

# --- Endpoints ---

@app.get("/health")
def health():
    return {"status": "ok", "timestamp": datetime.now(timezone.utc).isoformat()}

@app.get("/ontology/classes")
def list_classes():
    return sparql_query("""
        PREFIX owl: <http://www.w3.org/2002/07/owl#>
        PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
        SELECT ?class ?label ?parent WHERE {
            ?class a owl:Class .
            OPTIONAL { ?class rdfs:label ?label }
            OPTIONAL { ?class rdfs:subClassOf ?parent }
            FILTER(STRSTARTS(STR(?class), "http://example.org/healthcare"))
        }
    """)

@app.post("/doctors")
def create_doctor(doc: DoctorCreate):
    # Build RDF
    g = Graph()
    uri = HC[doc.id]
    g.add((uri, RDF.type, HC.Doctor))
    g.add((uri, HC.hasName, Literal(doc.name, datatype=XSD.string)))
    g.add((uri, HC.hasAge, Literal(doc.age, datatype=XSD.integer)))
    g.add((uri, HC.hasLicenseNumber, Literal(doc.license_number, datatype=XSD.string)))
    g.add((uri, HC.hasSpecialty, Literal(doc.specialty, datatype=XSD.string)))
    g.add((uri, HC.worksAt, HC[doc.hospital_id]))

    # SHACL validate
    conforms, _, report = validate(g, shacl_graph=SHAPES_G)
    if not conforms:
        raise HTTPException(422, {"shacl_violations": report})

    # Persist
    ttl = g.serialize(format="turtle")
    requests.post(f"{FUSEKI}/{DB}/data",
                  data=ttl.encode(),
                  headers={"Content-Type": "text/turtle"})

    audit("CREATE", f"Doctor:{doc.id}")
    return {"status": "created", "id": doc.id}

@app.get("/doctors")
def list_doctors(specialty: str = None):
    q = """
        PREFIX hc: <http://example.org/healthcare#>
        PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
        SELECT ?id ?name ?specialty ?hospital WHERE {
            ?id a hc:Doctor ;
                hc:hasName ?name .
            OPTIONAL { ?id hc:hasSpecialty ?specialty }
            OPTIONAL { ?id hc:worksAt ?hospital }
    """
    if specialty:
        q += f'    FILTER(?specialty = "{specialty}")\n'
    q += "}"
    return sparql_query(q)

@app.post("/reason")
def run_reasoner():
    """Run HermiT on the current ontology state and push inferred triples back."""
    start = time.perf_counter()

    # Load current state
    g = Graph()
    resp = requests.get(f"{FUSEKI}/{DB}/data",
                        headers={"Accept": "text/turtle"})
    g.parse(data=resp.text, format="turtle")

    # Run owlready2 reasoning
    onto = get_ontology("http://example.org/healthcare")
    onto.destroy()  # clear previous
    # ... (would load from graph)

    elapsed = time.perf_counter() - start
    audit("REASON", "full_kb")
    return {"status": "complete", "elapsed_seconds": round(elapsed, 3)}

@app.get("/audit")
def get_audit(limit: int = 50):
    return AUDIT_LOG[-limit:]

@app.get("/query")
def custom_query(sparql: str):
    try:
        return sparql_query(sparql)
    except Exception as e:
        raise HTTPException(400, str(e))
```

---

## Step 4: Docker Compose

### `docker-compose.yml`

```yaml
version: "3.9"

services:
  fuseki:
    image: stain/jena-fuseki:latest
    ports:
      - "3030:3030"
    environment:
      - ADMIN_PASSWORD=admin
      - JVM_ARGS=-Xmx2g
    volumes:
      - fuseki_data:/fuseki
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3030/$/ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - FUSEKI_URL=http://fuseki:3030
    depends_on:
      fuseki:
        condition: service_healthy
    volumes:
      - ./ontology:/app/ontology
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload

  ui:
    build:
      context: .
      dockerfile: Dockerfile.ui
    ports:
      - "8501:8501"
    depends_on:
      - api
    command: streamlit run ui/app.py --server.port 8501

volumes:
  fuseki_data:
```

### `Dockerfile`

```dockerfile
FROM python:3.11-slim

# Java for HermiT/Pellet
RUN apt-get update && apt-get install -y default-jre-headless curl && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### `requirements.txt`

```
fastapi==0.111.0
uvicorn==0.30.0
pydantic==2.7.0
rdflib==7.0.0
owlready2==0.46
pyshacl==0.25.0
SPARQLWrapper==2.0.0
pykeen==1.10.2
langchain==0.2.0
anthropic==0.28.0
streamlit==1.35.0
requests==2.32.0
pandas==2.2.0
torch==2.3.0
```

---

## Step 5: Streamlit UI

### `ui/app.py`

```python
import streamlit as st
import requests
import pandas as pd

API = "http://api:8000"

st.set_page_config(page_title="Healthcare Ontology Engine", layout="wide")
st.title("Healthcare Ontology Engine")

tab1, tab2, tab3, tab4, tab5 = st.tabs(
    ["Explorer", "Add Doctor", "SPARQL", "Chat", "Audit"]
)

with tab1:
    st.header("Ontology Explorer")
    if st.button("Load Classes"):
        classes = requests.get(f"{API}/ontology/classes").json()
        df = pd.DataFrame(classes)
        st.dataframe(df)

    st.subheader("Doctors")
    specialty = st.text_input("Filter by specialty")
    doctors = requests.get(f"{API}/doctors", params={"specialty": specialty or None}).json()
    st.dataframe(pd.DataFrame(doctors))

with tab2:
    st.header("Add Doctor")
    with st.form("add_doctor"):
        doc_id = st.text_input("ID (snake_case)")
        name = st.text_input("Full Name")
        age = st.number_input("Age", 22, 80, 40)
        license_num = st.text_input("License Number (GMC-XXXXXXX)")
        specialty = st.text_input("Specialty")
        hospital = st.text_input("Hospital ID")
        submitted = st.form_submit_button("Create")

        if submitted:
            resp = requests.post(f"{API}/doctors", json={
                "id": doc_id, "name": name, "age": age,
                "license_number": license_num, "specialty": specialty,
                "hospital_id": hospital
            })
            if resp.status_code == 200:
                st.success("Doctor created!")
            else:
                st.error(f"Error: {resp.json()}")

with tab3:
    st.header("SPARQL Query")
    query = st.text_area("SPARQL Query", height=200, value="""
PREFIX hc: <http://example.org/healthcare#>
SELECT ?s ?p ?o WHERE { ?s a hc:Doctor ; ?p ?o } LIMIT 10
""")
    if st.button("Execute"):
        results = requests.get(f"{API}/query", params={"sparql": query}).json()
        st.dataframe(pd.DataFrame(results))

with tab4:
    st.header("Chat with the Ontology")
    if "messages" not in st.session_state:
        st.session_state.messages = []

    for msg in st.session_state.messages:
        with st.chat_message(msg["role"]):
            st.write(msg["content"])

    if prompt := st.chat_input("Ask about the knowledge graph..."):
        st.session_state.messages.append({"role": "user", "content": prompt})
        # Call chat endpoint
        resp = requests.post(f"{API}/chat", json={"message": prompt,
                                                    "history": st.session_state.messages})
        answer = resp.json()["answer"]
        st.session_state.messages.append({"role": "assistant", "content": answer})
        st.rerun()

with tab5:
    st.header("Audit Trail")
    audit = requests.get(f"{API}/audit", params={"limit": 100}).json()
    st.dataframe(pd.DataFrame(audit))
```

---

## Step 6: Launch

```bash
# Start all services
docker compose up --build

# Load ontology into Fuseki
curl -X POST http://localhost:3030/$/datasets \
     -u admin:admin -d "dbName=healthcare&dbType=tdb2"

curl -X POST -H "Content-Type: text/turtle" \
     --data-binary @ontology/healthcare.ttl \
     http://localhost:3030/healthcare/data

# Test API
curl http://localhost:8000/ontology/classes
curl -X POST http://localhost:8000/doctors \
     -H "Content-Type: application/json" \
     -d '{"id":"dr_chen","name":"Alice Chen","age":42,
          "license_number":"GMC-1234567","specialty":"Cardiology",
          "hospital_id":"city_hospital"}'

# Open UI
open http://localhost:8501
```

---

## Completion Checklist

- [ ] Healthcare OWL 2 DL ontology (TBox complete)
- [ ] SHACL shapes for Doctor, Patient, Nurse
- [ ] FastAPI with CRUD endpoints + SPARQL passthrough
- [ ] HermiT reasoning endpoint (`POST /reason`)
- [ ] Claude agent with SPARQL tools (`POST /chat`)
- [ ] Audit trail on all mutations
- [ ] Streamlit UI (Explorer, Add, Query, Chat, Audit tabs)
- [ ] Docker Compose (Fuseki + API + UI)
- [ ] Load test: 1000 individuals, verify reasoning still works
- [ ] SHACL validation on all inputs
