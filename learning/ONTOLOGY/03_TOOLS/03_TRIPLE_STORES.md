# Triple Stores — The Database Layer for Knowledge Graphs

> A triple store is to an ontology what PostgreSQL is to a relational schema — it persists, indexes, and queries your knowledge at scale.

---

## 1. Core Concepts

A triple store:
- Stores RDF triples `(subject, predicate, object)`
- Exposes a **SPARQL 1.1** endpoint (query + update)
- Optionally runs **inference** (RDFS / OWL-RL / OWL 2 DL)
- Manages **named graphs** (multiple isolated graph contexts)

```
SPARQL endpoint
    /query   → SELECT, CONSTRUCT, ASK, DESCRIBE
    /update  → INSERT, DELETE, LOAD, DROP
    /data    → REST data management (GET, POST, PUT, DELETE)
    /$/      → Admin API (Fuseki)
```

---

## 2. Named Graphs

Named graphs let you partition your knowledge base into labeled subgraphs.

```turtle
# Default graph — no name
:alice a :Doctor .

# Named graph — context matters
GRAPH <http://example.org/hospital-A> {
    :alice a :Doctor .
}
GRAPH <http://example.org/hospital-B> {
    :alice a :Nurse .
}
```

```sparql
-- Query a specific graph
SELECT ?type WHERE {
    GRAPH <http://example.org/hospital-A> {
        :alice a ?type .
    }
}

-- Query across all graphs
SELECT ?g ?type WHERE {
    GRAPH ?g {
        :alice a ?type .
    }
}

-- Union of all graphs
SELECT ?type WHERE {
    { :alice a ?type }       -- default graph
    UNION
    { GRAPH ?g { :alice a ?type } }  -- all named graphs
}
```

---

## 3. Apache Jena Fuseki — The Dev Standard

```bash
# Run with Docker
docker run -p 3030:3030 \
    -e ADMIN_PASSWORD=admin \
    stain/jena-fuseki

# OR with persistent storage
docker run -p 3030:3030 \
    -v $(pwd)/fuseki-data:/fuseki \
    -e ADMIN_PASSWORD=admin \
    stain/jena-fuseki
```

### Dataset Management

```bash
# Create in-memory dataset
curl -X POST http://localhost:3030/$/datasets \
     -u admin:admin \
     -d "dbName=medical&dbType=mem"

# Create persistent dataset
curl -X POST http://localhost:3030/$/datasets \
     -u admin:admin \
     -d "dbName=medical&dbType=tdb2"

# Load Turtle file
curl -X POST \
     -H "Content-Type: text/turtle" \
     --data-binary @medical.ttl \
     http://localhost:3030/medical/data

# Load into named graph
curl -X POST \
     -H "Content-Type: text/turtle" \
     "http://localhost:3030/medical/data?graph=http%3A%2F%2Fexample.org%2Fhospital-A" \
     --data-binary @hospital_a.ttl

# Backup
curl -X POST http://localhost:3030/$/backup/medical \
     -u admin:admin
```

### SPARQL over HTTP

```python
from SPARQLWrapper import SPARQLWrapper, JSON, POST, TURTLE

# Query
sparql = SPARQLWrapper("http://localhost:3030/medical/sparql")
sparql.setReturnFormat(JSON)
sparql.setQuery("""
    PREFIX med: <http://example.org/medical#>
    SELECT ?doctor ?patient WHERE {
        ?doctor a med:Doctor ;
                med:treats ?patient .
        ?patient a med:Patient .
    }
""")
results = sparql.query().convert()
for row in results["results"]["bindings"]:
    print(row["doctor"]["value"], "→", row["patient"]["value"])

# Update (INSERT)
sparql_update = SPARQLWrapper("http://localhost:3030/medical/update")
sparql_update.setMethod(POST)
sparql_update.setQuery("""
    PREFIX med: <http://example.org/medical#>
    INSERT DATA {
        med:dr_jones a med:Doctor ;
                     med:hasAge 45 .
    }
""")
sparql_update.query()
```

---

## 4. SPARQL 1.1 Update — Full CRUD

```sparql
-- INSERT (add triples)
INSERT DATA {
    GRAPH <http://example.org/ward-7> {
        :patient_123 a :ICUPatient ;
            :hasAge 67 ;
            :treatedBy :dr_smith .
    }
}

-- DELETE (remove specific triples)
DELETE DATA {
    :patient_123 :hasAge 67 .
}

-- DELETE + INSERT (update a value)
DELETE { :patient_123 :hasAge ?old }
INSERT { :patient_123 :hasAge 68 }
WHERE  { :patient_123 :hasAge ?old }

-- DELETE WHERE (conditional delete)
DELETE WHERE {
    ?p a :Patient ;
       :hasDischargeDate ?d .
    FILTER(?d < "2020-01-01"^^xsd:date)
}

-- LOAD (import from URL)
LOAD <http://example.org/external-data.ttl>
INTO GRAPH <http://example.org/external>

-- DROP (remove entire graph)
DROP GRAPH <http://example.org/temp>

-- CLEAR (empty a graph, keep it)
CLEAR GRAPH <http://example.org/cache>
```

---

## 5. SPARQL 1.1 Federation

Query multiple endpoints in one query.

```sparql
-- Your local endpoint + Wikidata
SELECT ?doctor ?wikidataLabel WHERE {
    # Local data
    ?doctor a :Doctor ;
            :hasSpecialty ?spec .

    # Join with Wikidata
    SERVICE <https://query.wikidata.org/sparql> {
        ?wikiDoc wdt:P106 wd:Q39631 ;  # occupation: physician
                 rdfs:label ?wikidataLabel .
        FILTER(LANG(?wikidataLabel) = "en")
    }
}
```

---

## 6. Python: Full CRUD Wrapper

```python
from SPARQLWrapper import SPARQLWrapper, JSON, POST
from rdflib import Graph, URIRef, Literal, Namespace
from rdflib.namespace import RDF, RDFS, OWL, XSD

class TripleStore:
    def __init__(self, query_ep, update_ep):
        self.q = SPARQLWrapper(query_ep)
        self.q.setReturnFormat(JSON)
        self.u = SPARQLWrapper(update_ep)
        self.u.setMethod(POST)

    def query(self, sparql: str) -> list[dict]:
        self.q.setQuery(sparql)
        raw = self.q.query().convert()
        return raw["results"]["bindings"]

    def insert(self, triples_turtle: str, graph: str = None):
        if graph:
            sparql = f"INSERT DATA {{ GRAPH <{graph}> {{ {triples_turtle} }} }}"
        else:
            sparql = f"INSERT DATA {{ {triples_turtle} }}"
        self.u.setQuery(sparql)
        self.u.query()

    def delete(self, triples_turtle: str):
        self.u.setQuery(f"DELETE DATA {{ {triples_turtle} }}")
        self.u.query()

    def update(self, delete_pattern: str, insert_pattern: str, where: str):
        self.u.setQuery(f"""
            DELETE {{ {delete_pattern} }}
            INSERT {{ {insert_pattern} }}
            WHERE  {{ {where} }}
        """)
        self.u.query()

    def load_graph(self, ttl_path: str, graph_uri: str):
        g = Graph()
        g.parse(ttl_path)
        ttl = g.serialize(format="turtle")
        # POST directly
        import requests
        requests.post(
            self.u.endpoint,
            data=ttl.encode(),
            headers={"Content-Type": "text/turtle"},
            params={"graph": graph_uri}
        )


# Usage
store = TripleStore(
    "http://localhost:3030/medical/sparql",
    "http://localhost:3030/medical/update"
)

store.insert("""
    PREFIX med: <http://example.org/medical#>
    med:alice a med:Doctor ; med:hasAge 42 .
""")

results = store.query("""
    PREFIX med: <http://example.org/medical#>
    SELECT ?d WHERE { ?d a med:Doctor }
""")
print([r["d"]["value"] for r in results])
```

---

## 7. Performance Tuning

### Indexing (Jena TDB2)
TDB2 creates indexes automatically for all permutations of `(S, P, O)`:
```
SPO, POS, OSP, GSPO, GPOS, GOSP
```
For specific query patterns, add explicit indexes:
```bash
tdb2.tdbloader --loc=/fuseki/databases/medical \
               --verbose medical.nt
```

### Query optimization tips

```sparql
-- BAD: Cartesian product then filter
SELECT ?d ?p WHERE {
    ?d a :Doctor .
    ?p a :Patient .
    ?d :treats ?p .   -- filter comes after cross-product
}

-- GOOD: Join order matters — most selective triple first
SELECT ?d ?p WHERE {
    ?d :treats ?p .   -- most selective (few treat relations)
    ?d a :Doctor .
    ?p a :Patient .
}

-- Use LIMIT + OFFSET for pagination
SELECT ?s WHERE { ?s a :Patient } ORDER BY ?s LIMIT 100 OFFSET 200

-- Use VALUES for batch lookup
VALUES ?id { "P001" "P002" "P003" }
SELECT ?patient WHERE {
    ?patient :hasPatientID ?id .
}
```

### Named graph strategy for large KGs
```
graph:base       → stable ontology schema (TBox)
graph:data-2024  → yearly data snapshots
graph:inferred   → computed/inferred triples (refreshed)
graph:external   → imported external data
graph:temp       → staging area, cleared regularly
```

---

## 8. Triple Store Comparison (Production)

| Feature | Fuseki | Oxigraph | Neo4j+n10s | Stardog | GraphDB |
|---|---|---|---|---|---|
| SPARQL 1.1 | Full | Full | Partial | Full | Full |
| Named graphs | Yes | Yes | Via labels | Yes | Yes |
| OWL reasoning | OWL-RL | Basic | None | OWL 2 SL | OWL 2 RL/EL |
| Text search | Lucene plugin | No | Full-text | Built-in | Built-in |
| Federation | Yes | No | No | Yes | Yes |
| Transactions | Yes | Yes | Yes (ACID) | Yes | Yes |
| Scale | Millions | Millions | Billions | Billions | Hundreds of millions |
| License | Apache | Apache | GPL/Commercial | Commercial | Commercial |

---

## Lab: Fuseki Full Workflow

```python
import requests
from SPARQLWrapper import SPARQLWrapper, JSON, POST

FUSEKI = "http://localhost:3030"
DB = "university"

# 1. Create dataset
requests.post(f"{FUSEKI}/$/datasets",
              auth=("admin", "admin"),
              data={"dbName": DB, "dbType": "tdb2"})

# 2. Load ontology
with open("university.ttl", "rb") as f:
    requests.post(f"{FUSEKI}/{DB}/data",
                  data=f.read(),
                  headers={"Content-Type": "text/turtle"})

# 3. Insert individual
sparql_u = SPARQLWrapper(f"{FUSEKI}/{DB}/update")
sparql_u.setMethod(POST)
sparql_u.setQuery("""
    PREFIX u: <http://example.org/university#>
    INSERT DATA {
        u:alice a u:Professor ;
                u:hasName "Alice Chen" ;
                u:worksIn u:dept_cs .
    }
""")
sparql_u.query()

# 4. Query
sparql_q = SPARQLWrapper(f"{FUSEKI}/{DB}/sparql")
sparql_q.setReturnFormat(JSON)
sparql_q.setQuery("""
    PREFIX u: <http://example.org/university#>
    SELECT ?name ?dept WHERE {
        ?p a u:Professor ;
           u:hasName ?name ;
           u:worksIn ?dept .
    }
""")
for row in sparql_q.query().convert()["results"]["bindings"]:
    print(row["name"]["value"], "in", row["dept"]["value"])

# 5. Update (department change)
sparql_u.setQuery("""
    PREFIX u: <http://example.org/university#>
    DELETE { u:alice u:worksIn ?old }
    INSERT { u:alice u:worksIn u:dept_ai }
    WHERE  { u:alice u:worksIn ?old }
""")
sparql_u.query()

# 6. Delete individual
sparql_u.setQuery("""
    PREFIX u: <http://example.org/university#>
    DELETE WHERE { u:alice ?p ?o }
""")
sparql_u.query()
```

---

## Key Takeaways

1. Named graphs are your partitioning strategy — always separate TBox, ABox, and inferred triples
2. SPARQL 1.1 Update covers full CRUD — no need for a separate REST layer for basic operations
3. Query performance: most selective triple first, use VALUES for batch lookups
4. Fuseki + TDB2 for development, Stardog/GraphDB for production reasoning at scale
5. Federation lets you join local and remote KGs in a single query — use it for Wikidata enrichment
