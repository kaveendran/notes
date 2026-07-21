# SPARQL — The Query Language of Knowledge Graphs

> SPARQL is to RDF what SQL is to relational databases. Master it.

---

## 1. The Mental Model

SPARQL works by **pattern matching against triples**.

```sparql
SELECT ?person
WHERE {
    ?person a :Doctor .          # match any triple: ?person rdf:type :Doctor
    ?person :treats ?patient .   # and: ?person treats ?patient
}
```

Variables start with `?`. The engine finds all variable bindings that make the pattern true.

---

## 2. Query Types

| Type | Returns | Use Case |
|---|---|---|
| `SELECT` | Table of variable bindings | Most queries |
| `ASK` | Boolean (yes/no) | Does X exist? |
| `CONSTRUCT` | New RDF graph | Transform/convert data |
| `DESCRIBE` | RDF about a resource | Explore a node |

---

## 3. SELECT — Core Patterns

### Basic Graph Pattern
```sparql
PREFIX ex: <http://example.org/medical#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?doctor ?label
WHERE {
    ?doctor a ex:Doctor ;
            rdfs:label ?label .
}
```

### Filter
```sparql
SELECT ?patient ?age
WHERE {
    ?patient a ex:Patient ;
             ex:age ?age .
    FILTER (?age > 60)
}
```

### Optional (LEFT JOIN)
```sparql
SELECT ?doctor ?specialty
WHERE {
    ?doctor a ex:Doctor .
    OPTIONAL { ?doctor ex:specialization ?specialty . }
}
# Returns doctors even if they have no specialization
```

### Union
```sparql
SELECT ?person
WHERE {
    { ?person a ex:Doctor . }
    UNION
    { ?person a ex:Nurse . }
}
```

### NOT EXISTS / MINUS
```sparql
# Doctors who have no patients
SELECT ?doctor
WHERE {
    ?doctor a ex:Doctor .
    FILTER NOT EXISTS { ?doctor ex:treats ?patient . }
}
```

### Property Path (SPARQL 1.1)
```sparql
# Any subclass of Person (transitive)
SELECT ?class
WHERE {
    ?class rdfs:subClassOf+ ex:Person .
    # + means 1 or more hops
    # * means 0 or more hops
    # ? means 0 or 1 hop
}

# Chain: find hospitals that Alice is based in
SELECT ?hospital
WHERE {
    ex:alice (ex:worksAt / ex:locatedIn) ?hospital .
}
```

---

## 4. Aggregation and Grouping

```sparql
# Count patients per doctor
SELECT ?doctor (COUNT(?patient) AS ?patientCount)
WHERE {
    ?doctor a ex:Doctor ;
            ex:treats ?patient .
}
GROUP BY ?doctor
HAVING (COUNT(?patient) > 5)
ORDER BY DESC(?patientCount)
LIMIT 10
```

---

## 5. ASK

```sparql
# Is there any doctor who treats more than 100 patients?
ASK {
    SELECT ?doctor (COUNT(?p) AS ?n) WHERE {
        ?doctor a ex:Doctor ;
                ex:treats ?p .
    }
    GROUP BY ?doctor
    HAVING (COUNT(?p) > 100)
}
```

---

## 6. CONSTRUCT — Graph Transformation

```sparql
# Build a simplified graph: just Person -[knows]-> Person
CONSTRUCT {
    ?a ex:knows ?b .
}
WHERE {
    ?a ex:treats ?b .
}
# Creates new triples using the treat relationship as a "knows" relationship
```

---

## 7. DESCRIBE

```sparql
DESCRIBE ex:alice
# Returns all triples where alice is subject or object
```

---

## 8. UPDATE — SPARQL Update (Write Operations)

```sparql
# Insert
PREFIX ex: <http://example.org/medical#>

INSERT DATA {
    ex:carol a ex:Patient ;
             ex:age 38 ;
             rdfs:label "Carol White" .
    ex:alice ex:treats ex:carol .
}

# Delete
DELETE DATA {
    ex:alice ex:treats ex:bob .
}

# Delete/Insert (update)
DELETE { ex:bob ex:age ?old }
INSERT { ex:bob ex:age 46 }
WHERE  { ex:bob ex:age ?old }

# Delete all facts about carol
DELETE WHERE {
    ex:carol ?p ?o .
}
```

---

## 9. Named Graphs

```sparql
# Query across named graphs
SELECT ?s ?p ?o ?graph
WHERE {
    GRAPH ?graph { ?s ?p ?o }
}

# Query a specific graph
SELECT ?doctor
WHERE {
    GRAPH <http://example.org/hospital-A> {
        ?doctor a ex:Doctor .
    }
}

# Insert into named graph
INSERT DATA {
    GRAPH <http://example.org/hospital-B> {
        ex:dan a ex:Doctor .
    }
}
```

---

## 10. Federated Queries (SERVICE)

```sparql
# Query your local store AND Wikidata simultaneously
SELECT ?doctor ?wikidataDoctor
WHERE {
    ?doctor a ex:Doctor ;
            ex:name ?name .
    
    SERVICE <https://query.wikidata.org/sparql> {
        ?wikidataDoctor wdt:P106 wd:Q39631 ;  # occupation: physician
                        rdfs:label ?name .
        FILTER(LANG(?name) = "en")
    }
}
```

---

## Lab 5.1 — SPARQL Over a Live Endpoint (Python)

```python
from SPARQLWrapper import SPARQLWrapper, JSON

# Connect to Wikidata
sparql = SPARQLWrapper("https://query.wikidata.org/sparql")
sparql.setReturnFormat(JSON)

# Find AI researchers who studied at MIT
query = """
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?person ?personLabel ?school
WHERE {
    ?person wdt:P106 wd:Q1650915 .       # occupation: researcher
    ?person wdt:P101 wd:Q11660 .         # field: AI
    ?person wdt:P69 wd:Q49108 .          # educated at MIT
    ?person rdfs:label ?personLabel .
    FILTER(LANG(?personLabel) = "en")
}
LIMIT 20
"""

sparql.setQuery(query)
results = sparql.query().convert()

for r in results["results"]["bindings"]:
    print(r["personLabel"]["value"])
```

---

## Lab 5.2 — Local SPARQL Endpoint with Fuseki

```bash
# Download Apache Jena Fuseki
# https://jena.apache.org/documentation/fuseki2/

# Start server (in-memory dataset)
./fuseki-server --mem /medical

# Load data via HTTP
curl -X POST -H "Content-Type: text/turtle" \
     --data-binary @medical.ttl \
     http://localhost:3030/medical/data

# Query via HTTP
curl -X POST \
     -H "Content-Type: application/sparql-query" \
     -H "Accept: application/json" \
     --data 'SELECT * WHERE { ?s a <http://example.org/medical#Doctor> }' \
     http://localhost:3030/medical/sparql
```

```python
# Query Fuseki from Python
from SPARQLWrapper import SPARQLWrapper, JSON

sparql = SPARQLWrapper("http://localhost:3030/medical/sparql")
sparql.setReturnFormat(JSON)
sparql.setQuery("""
    PREFIX ex: <http://example.org/medical#>
    SELECT ?doctor (COUNT(?patient) as ?n)
    WHERE {
        ?doctor a ex:Doctor ;
                ex:treats ?patient .
    }
    GROUP BY ?doctor
    ORDER BY DESC(?n)
""")

results = sparql.query().convert()
for r in results["results"]["bindings"]:
    print(r)
```

---

## Lab 5.3 — SPARQL for Ontology Introspection

```sparql
# List all classes in the ontology
SELECT DISTINCT ?class
WHERE {
    { ?class a owl:Class . }
    UNION
    { ?x a ?class . }
}
ORDER BY ?class

# Get the full class hierarchy
SELECT ?child ?parent
WHERE {
    ?child rdfs:subClassOf ?parent .
    FILTER(!isBlank(?child) && !isBlank(?parent))
}

# Find all properties and their domains/ranges
SELECT ?prop ?domain ?range
WHERE {
    ?prop a owl:ObjectProperty .
    OPTIONAL { ?prop rdfs:domain ?domain . }
    OPTIONAL { ?prop rdfs:range ?range . }
}

# Find equivalent classes
SELECT ?classA ?classB
WHERE {
    ?classA owl:equivalentClass ?classB .
    FILTER(?classA != ?classB)
    FILTER(!isBlank(?classA) && !isBlank(?classB))
}
```

---

## Key Takeaways

1. SPARQL = pattern matching over triple graphs
2. Property paths (`+`, `*`, `/`) enable traversal without recursive queries
3. OPTIONAL, UNION, FILTER NOT EXISTS cover all JOIN types you know from SQL
4. CONSTRUCT transforms graphs — key for data integration
5. Named graphs = multiple datasets in one store
6. SERVICE enables federated queries across the internet
