# Lab 03 — SPARQL

> Master the query language of knowledge graphs. By the end you can write complex queries, run them against live endpoints, and build a SPARQL API.

---

## Lab 5.1 — SPARQL Against Wikidata

```python
from SPARQLWrapper import SPARQLWrapper, JSON
import pandas as pd

WIKIDATA = "https://query.wikidata.org/sparql"

def query_wikidata(sparql: str) -> pd.DataFrame:
    sw = SPARQLWrapper(WIKIDATA)
    sw.setReturnFormat(JSON)
    sw.addCustomHttpHeader("User-Agent", "ontology-learning/1.0")
    sw.setQuery(sparql)
    results = sw.query().convert()
    bindings = results["results"]["bindings"]
    rows = [{k: v["value"] for k, v in b.items()} for b in bindings]
    return pd.DataFrame(rows)

# Query 1: Nobel Prize winners in Physics born after 1950
df = query_wikidata("""
SELECT ?person ?personLabel ?birthDate ?country ?countryLabel WHERE {
    ?person wdt:P166 wd:Q38104 .           # Nobel Prize in Physics
    ?person wdt:P569 ?birthDate .
    ?person wdt:P27 ?country .
    FILTER(?birthDate > "1950-01-01"^^xsd:date)
    SERVICE wikibase:label {
        bd:serviceParam wikibase:language "en" .
    }
}
ORDER BY ?birthDate
LIMIT 20
""")
print(df.to_string())

# Query 2: Chain of inheritance — subclasses of Vehicle
df2 = query_wikidata("""
SELECT ?subclass ?subclassLabel WHERE {
    ?subclass wdt:P279* wd:Q42889 .   # wdt:P279* = subclassOf* (transitive)
    SERVICE wikibase:label {
        bd:serviceParam wikibase:language "en" .
    }
}
LIMIT 50
""")
print(f"\nVehicle subclasses: {len(df2)}")

# Query 3: Federated — authors who have both a Wikidata entry and wrote about medicine
df3 = query_wikidata("""
SELECT ?author ?authorLabel ?workLabel WHERE {
    ?work wdt:P50 ?author .
    ?work wdt:P921 wd:Q11190 .    # main subject: medicine
    SERVICE wikibase:label {
        bd:serviceParam wikibase:language "en" .
    }
}
LIMIT 20
""")
print(df3.to_string())
```

---

## Lab 5.2 — Local Fuseki: Load and Query

```python
import requests
from SPARQLWrapper import SPARQLWrapper, JSON, POST

FUSEKI = "http://localhost:3030"
DB = "lab_medical"

# Step 1: Create dataset
resp = requests.post(
    f"{FUSEKI}/$/datasets",
    auth=("admin", "admin"),
    data={"dbName": DB, "dbType": "tdb2"}
)
print(f"Dataset created: {resp.status_code}")

# Step 2: Load data
MEDICAL_TTL = """
@prefix med: <http://example.org/medical#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

med:alice a med:Doctor ;
    rdfs:label "Alice Chen" ;
    med:hasSpecialty "Cardiology" ;
    med:hasAge 42 .

med:bob a med:Patient ;
    rdfs:label "Bob Lee" ;
    med:hasAge 35 ;
    med:hasDiagnosis med:hypertension .

med:carol a med:Surgeon ;
    rdfs:label "Carol Smith" ;
    med:hasSpecialty "Neurosurgery" ;
    med:hasAge 51 .

med:alice med:treats med:bob .
med:carol med:treats med:bob .

med:Surgeon rdfs:subClassOf med:Doctor .
"""

resp = requests.post(
    f"{FUSEKI}/{DB}/data",
    data=MEDICAL_TTL.encode(),
    headers={"Content-Type": "text/turtle"}
)
print(f"Data loaded: {resp.status_code}")

# Step 3: Query
sparql = SPARQLWrapper(f"{FUSEKI}/{DB}/sparql")
sparql.setReturnFormat(JSON)

# Basic SELECT
sparql.setQuery("""
    PREFIX med: <http://example.org/medical#>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    SELECT ?doctor ?label ?specialty WHERE {
        ?doctor a med:Doctor ;
                rdfs:label ?label ;
                med:hasSpecialty ?specialty .
    }
""")
results = sparql.query().convert()["results"]["bindings"]
for r in results:
    print(f"{r['label']['value']} — {r['specialty']['value']}")

# OPTIONAL
sparql.setQuery("""
    PREFIX med: <http://example.org/medical#>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    SELECT ?person ?label ?specialty WHERE {
        ?person rdfs:label ?label .
        OPTIONAL { ?person med:hasSpecialty ?specialty }
    }
""")
results = sparql.query().convert()["results"]["bindings"]
print("\nAll people (specialty optional):")
for r in results:
    spec = r.get("specialty", {}).get("value", "—")
    print(f"  {r['label']['value']}: {spec}")
```

---

## Lab 5.3 — SPARQL Introspection (Query the Ontology Itself)

```python
from SPARQLWrapper import SPARQLWrapper, JSON

sparql = SPARQLWrapper("http://localhost:3030/lab_medical/sparql")
sparql.setReturnFormat(JSON)

# 1. List all classes
sparql.setQuery("""
    PREFIX owl: <http://www.w3.org/2002/07/owl#>
    SELECT DISTINCT ?class WHERE {
        { ?class a owl:Class }
        UNION
        { ?s a ?class }
    }
""")
print("Classes:")
for r in sparql.query().convert()["results"]["bindings"]:
    print(f"  {r['class']['value'].split('#')[1]}")

# 2. List all properties used
sparql.setQuery("""
    SELECT DISTINCT ?p WHERE {
        ?s ?p ?o .
        FILTER(!isLiteral(?o))
        FILTER(STRSTARTS(STR(?p), "http://example.org/"))
    }
""")
print("\nObject properties used:")
for r in sparql.query().convert()["results"]["bindings"]:
    print(f"  {r['p']['value'].split('#')[1]}")

# 3. Count individuals per class
sparql.setQuery("""
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    SELECT ?class (COUNT(?ind) AS ?count) WHERE {
        ?ind a ?class .
        FILTER(STRSTARTS(STR(?class), "http://example.org/"))
    }
    GROUP BY ?class
    ORDER BY DESC(?count)
""")
print("\nIndividuals per class:")
for r in sparql.query().convert()["results"]["bindings"]:
    cls = r['class']['value'].split('#')[1]
    cnt = r['count']['value']
    print(f"  {cls}: {cnt}")

# 4. Find all subclass chains
sparql.setQuery("""
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    SELECT ?child ?parent WHERE {
        ?child rdfs:subClassOf ?parent .
        FILTER(STRSTARTS(STR(?child), "http://example.org/"))
    }
""")
print("\nSubclass hierarchy:")
for r in sparql.query().convert()["results"]["bindings"]:
    c = r['child']['value'].split('#')[1]
    p = r['parent']['value'].split('#')[1]
    print(f"  {c} ⊑ {p}")
```

---

## Lab 5.4 — Advanced SPARQL: Aggregates, FILTER, HAVING

```python
from SPARQLWrapper import SPARQLWrapper, JSON

sparql = SPARQLWrapper("http://localhost:3030/lab_medical/sparql")
sparql.setReturnFormat(JSON)

# 1. Average age per class
sparql.setQuery("""
    PREFIX med: <http://example.org/medical#>
    SELECT ?class (AVG(?age) AS ?avgAge) (COUNT(?p) AS ?count) WHERE {
        ?p a ?class ;
           med:hasAge ?age .
        FILTER(STRSTARTS(STR(?class), "http://example.org/"))
    }
    GROUP BY ?class
    HAVING (COUNT(?p) > 0)
    ORDER BY DESC(?avgAge)
""")
for r in sparql.query().convert()["results"]["bindings"]:
    cls = r['class']['value'].split('#')[1]
    avg = float(r['avgAge']['value'])
    cnt = r['count']['value']
    print(f"  {cls}: avg age {avg:.1f} (n={cnt})")

# 2. Doctors who treat patients older than themselves
sparql.setQuery("""
    PREFIX med: <http://example.org/medical#>
    SELECT ?doctorLabel ?doctorAge ?patientLabel ?patientAge WHERE {
        ?doctor a med:Doctor ;
                rdfs:label ?doctorLabel ;
                med:hasAge ?doctorAge ;
                med:treats ?patient .
        ?patient rdfs:label ?patientLabel ;
                 med:hasAge ?patientAge .
        FILTER(?patientAge > ?doctorAge)
    }
""")
for r in sparql.query().convert()["results"]["bindings"]:
    print(f"  {r['doctorLabel']['value']} (age {r['doctorAge']['value']}) treats "
          f"{r['patientLabel']['value']} (age {r['patientAge']['value']})")

# 3. CONSTRUCT — build a new subgraph
sparql.setQuery("""
    PREFIX med: <http://example.org/medical#>
    PREFIX ex: <http://output.org/>
    CONSTRUCT {
        ?doctor ex:cares_for ?patient .
        ?doctor ex:speciality ?spec .
    }
    WHERE {
        ?doctor a med:Doctor ;
                med:treats ?patient ;
                med:hasSpecialty ?spec .
    }
""")
import rdflib
result_graph = rdflib.ConjunctiveGraph()
result_graph.parse(
    data=sparql.query().convert().serialize(format="n3"),
    format="n3"
)
print(f"\nConstructed graph triples: {len(result_graph)}")
```

---

## Lab 5.5 — Build a SPARQL-Backed REST API

```python
from fastapi import FastAPI, HTTPException
from SPARQLWrapper import SPARQLWrapper, JSON
from pydantic import BaseModel
import uvicorn

app = FastAPI(title="Medical KG API")
sparql = SPARQLWrapper("http://localhost:3030/lab_medical/sparql")
sparql.setReturnFormat(JSON)

def run_query(q: str) -> list[dict]:
    sparql.setQuery(q)
    results = sparql.query().convert()
    return [{k: v["value"] for k, v in b.items()}
            for b in results["results"]["bindings"]]

@app.get("/doctors")
def list_doctors():
    return run_query("""
        PREFIX med: <http://example.org/medical#>
        PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
        SELECT ?id ?label ?specialty WHERE {
            ?id a med:Doctor ;
                rdfs:label ?label .
            OPTIONAL { ?id med:hasSpecialty ?specialty }
        }
    """)

@app.get("/doctors/{specialty}")
def doctors_by_specialty(specialty: str):
    results = run_query(f"""
        PREFIX med: <http://example.org/medical#>
        PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
        SELECT ?id ?label WHERE {{
            ?id a med:Doctor ;
                rdfs:label ?label ;
                med:hasSpecialty "{specialty}" .
        }}
    """)
    if not results:
        raise HTTPException(404, f"No doctors with specialty: {specialty}")
    return results

@app.get("/patients/{doctor_name}/patients")
def patients_of_doctor(doctor_name: str):
    return run_query(f"""
        PREFIX med: <http://example.org/medical#>
        PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
        SELECT ?patient ?patientLabel WHERE {{
            ?doctor rdfs:label "{doctor_name}"@en ;
                    med:treats ?patient .
            ?patient rdfs:label ?patientLabel .
        }}
    """)

if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8000)
# Test: curl http://localhost:8000/doctors
# Test: curl http://localhost:8000/doctors/Cardiology
```
