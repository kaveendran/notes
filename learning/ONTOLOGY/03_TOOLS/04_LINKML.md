# LinkML — Linked Data Modeling Language

> Define your schema once in YAML. Compile it to everything: Python, JSON Schema, OWL, SHACL, SQL, GraphQL, RDF — no lock-in.

---

## Why LinkML?

The canonical problem: you model data once (e.g., in JSON Schema) and then have to separately write an OWL ontology, SHACL validation shapes, Python dataclasses, and docs by hand. Every downstream format diverges. LinkML makes your YAML schema the **single source of truth**.

| Without LinkML | With LinkML |
|---|---|
| JSON Schema → JSON validation only | One YAML schema → 30+ compiled outputs |
| OWL → semantic reasoning, no devtools | Inherits semantic web URIs automatically |
| SHACL → validation, written by hand | Generates SHACL/ShEx from schema |
| Python dataclasses → manual | Generates Pydantic v2 / dataclasses |
| Docs → manual | Auto-generates searchable mkdocs site |

**Origin**: Developed by Sierra Moxon, Harold Solbrig, Chris Mungall et al. at LBNL. Formally introduced at ICBO 2021. Published in GigaScience (2025). Apache-2.0 licensed.

---

## 1. Core Concepts

LinkML schemas are built from five primitives:

| Concept | OOP Equivalent | Purpose |
|---|---|---|
| **Class** | Class | An entity / record type |
| **Slot** | Attribute | A field/property belonging to a class |
| **Type** | Primitive type | String, integer, URI, float, etc. |
| **Enum** | Enum | Controlled vocabulary (values + ontology meanings) |
| **Subset** | Tag / group | Logical grouping of schema elements |

Key structural mechanisms:
- `is_a` — single inheritance for classes and slots
- `mixins` — reusable property bundles (multiple inheritance)
- `rules` — if/then constraints within a class
- `range` — what type a slot can hold (class, type, or enum)
- `identifier: true` — marks a slot as the primary key
- `class_uri` / `slot_uri` — maps elements to ontology URIs (e.g., OBI, ENVO, schema.org)

The metamodel is self-describing: **LinkML is defined in itself.**

---

## 2. Schema Syntax (YAML)

```yaml
id: https://example.org/biosample
name: biosample-schema
description: Schema for biological samples

prefixes:
  linkml: https://w3id.org/linkml/
  schema: http://schema.org/
  OBI: http://purl.obolibrary.org/obo/OBI_
  ENVO: http://purl.obolibrary.org/obo/ENVO_

imports:
  - linkml:types          # built-in: string, integer, uri, float, boolean…

default_range: string

classes:
  Biosample:
    description: A biological sample
    class_uri: OBI:0000747      # maps to ontology concept
    slots:
      - id
      - name
      - sample_type
      - depth_in_meters
      - env_biome

  Agent:                        # abstract base class
    abstract: true
    slots:
      - id
      - name

  HasAltId:                     # mixin — reusable property bundle
    mixin: true
    slots:
      - alt_id

  Person:
    is_a: Agent                 # inherits id, name
    mixins:
      - HasAltId                # inherits alt_id
    slots:
      - orcid

slots:
  id:
    identifier: true            # primary key
    range: uriorcurie
    required: true

  name:
    range: string
    required: true

  sample_type:
    range: SampleTypeEnum       # points to an enum

  depth_in_meters:
    range: float
    minimum_value: 0
    maximum_value: 11000        # Mariana Trench depth

  env_biome:
    range: string
    pattern: "^ENVO:\\d{8}$"   # regex constraint
    slot_uri: ENVO:01000254     # semantic mapping
    mappings:
      - schema:environmentalFeature

enums:
  SampleTypeEnum:
    permissible_values:
      water:
        description: Aquatic sample
        meaning: ENVO:00002006   # links enum value to ontology
      soil:
        description: Terrestrial soil
        meaning: ENVO:00001998
      sediment:
        description: Marine/freshwater sediment
```

---

## 3. Generators — One Schema → Many Outputs

From a single `.yaml` schema, `gen-*` CLI commands compile to:

### Semantic / RDF Stack
```bash
gen-jsonld-context biosample.yaml   # JSON-LD context for RDF conversion
gen-owl biosample.yaml              # OWL ontology (T-Box)
gen-shacl biosample.yaml            # SHACL validation shapes
gen-shex biosample.yaml             # ShEx shapes
gen-rdf biosample.yaml              # RDF triples of the schema itself
gen-sparql biosample.yaml           # SPARQL queries
gen-yarrrml biosample.yaml          # YARRRML mapping rules
```

### Language / Framework
```bash
gen-python biosample.yaml           # Python dataclasses
gen-pydantic biosample.yaml         # Pydantic v2 models
gen-java biosample.yaml             # Java POJOs
gen-typescript biosample.yaml       # TypeScript interfaces
gen-rust biosample.yaml             # Rust structs
gen-protobuf biosample.yaml         # Protocol Buffers (.proto)
gen-graphql biosample.yaml          # GraphQL schema
```

### Database
```bash
gen-sqltables biosample.yaml        # SQL DDL (CREATE TABLE)
gen-sqlalchemy biosample.yaml       # SQLAlchemy ORM models
gen-sqlvalidation biosample.yaml    # SQL-based validation
gen-typeql biosample.yaml           # TypeDB schema
```

### Documentation & Diagrams
```bash
gen-doc biosample.yaml              # Markdown docs (mkdocs-ready)
gen-erdiagram biosample.yaml        # ER diagram (Mermaid syntax)
gen-plantuml biosample.yaml         # UML class diagram
gen-project biosample.yaml          # Full project scaffold
```

### Other Formats
```bash
gen-json-schema biosample.yaml      # JSON Schema for API validation
gen-excel biosample.yaml            # Excel template for data entry
gen-pandera biosample.yaml          # Pandera DataFrame schema
```

---

## 4. Python Tooling

### Schema Introspection with SchemaView
```python
from linkml_runtime.utils.schemaview import SchemaView

sv = SchemaView("biosample.yaml")

# All classes (including imported)
classes = sv.all_classes()

# Fully induced slots for a class (includes inherited + mixin slots)
slots = sv.class_induced_slots("Biosample")
for s in slots:
    print(s.name, s.range, s.required)

# Resolve range to a class or type
range_class = sv.get_class("SampleTypeEnum")
```

### Loading & Validating Data
```python
from linkml_runtime.loaders import yaml_loader
from linkml.validators.jsonschema import JsonSchemaDataValidator

# Validate a dict against schema
validator = JsonSchemaDataValidator(schema="biosample.yaml")
errors = validator.validate_dict(
    {"id": "BSAM:001", "name": "Deep sea sample", "sample_type": "water"},
    target_class="Biosample"
)
if errors:
    for e in errors:
        print(e)
```

### Using Generated Pydantic Models
```bash
gen-pydantic biosample.yaml > biosample_models.py
```
```python
# Generated Pydantic v2 output
from pydantic import BaseModel, Field
from typing import Optional
from enum import Enum

class SampleTypeEnum(str, Enum):
    water = "water"
    soil = "soil"
    sediment = "sediment"

class Biosample(BaseModel):
    id: str = Field(..., description="Primary key URI")
    name: str
    sample_type: SampleTypeEnum
    depth_in_meters: Optional[float] = Field(None, ge=0, le=11000)
    env_biome: Optional[str] = Field(None, pattern=r"^ENVO:\d{8}$")

# Use it like any Pydantic model
sample = Biosample(id="BSAM:001", name="Vent sample", sample_type="water")
print(sample.model_dump_json())
```

### Schema Automator — Infer Schemas from Existing Data
```bash
pip install linkml-schema-automator

# Infer schema from CSV / TSV
schemauto generalize-csv samples.csv > inferred.yaml

# Convert existing JSON Schema
schemauto import-json-schema existing.json > converted.yaml

# Enrich with ontology term annotations
schemauto annotate-schema inferred.yaml
```

---

## 5. CLI Reference

```bash
pip install linkml           # core toolchain
pip install linkml-runtime   # Python runtime (SchemaView, serializers)

# Lint / validate a schema
linkml-lint biosample.yaml

# Validate data against schema
linkml-validate --schema biosample.yaml --target-class Biosample data.yaml

# Convert data between formats (YAML ↔ JSON ↔ RDF)
linkml-convert --schema biosample.yaml -t json data.yaml

# New project scaffold
gen-project --generator markdown -d ./my-schema biosample.yaml
```

---

## 6. Comparison with Alternatives

| Feature | **LinkML** | JSON Schema | OWL | SHACL | ShEx |
|---|---|---|---|---|---|
| Authoring format | YAML | JSON | Turtle/RDF | Turtle/RDF | ShExC/JSON |
| Inheritance | ✅ full | ⚠️ limited | ✅ | ❌ | ❌ |
| Mixins | ✅ | ❌ | ✅ (unions) | ❌ | ❌ |
| Ontology URI mappings | ✅ built-in | ❌ | ✅ native | ❌ | ❌ |
| Compiles to 30+ formats | ✅ | ❌ | ❌ | ❌ | ❌ |
| RDF/graph validation | ✅ (gen-shacl) | ❌ | ❌ | ✅ native | ✅ native |
| Python/Pydantic codegen | ✅ | ❌ | ❌ | ❌ | ❌ |
| SQL DDL codegen | ✅ | ❌ | ❌ | ❌ | ❌ |
| Open-world reasoning | ❌ | ❌ | ✅ | ❌ | ❌ |
| GUI tooling | ❌ (text only) | ❌ | ✅ Protégé | ❌ | ❌ |
| Learning curve | Low–Medium | Low | High | Medium | Medium |
| License | Apache-2.0 | — | — | — | — |

**Decision heuristic**:
- Need schema in JSON APIs + RDF KGs + SQL + docs → **LinkML**
- Need OWL reasoning / open-world inference → **OWL + HermiT/ELK**
- Pure RDF validation → **native SHACL or ShEx**
- JSON-only API contracts → **JSON Schema or Pydantic**

---

## 7. Real-World Adopters

| Project | Domain | How |
|---|---|---|
| **Biolink Model** | Translational medicine (NCATS Translator) | KG upper schema for clinical + biomedical data |
| **NMDC** (National Microbiome Data Collaborative) | Microbiome science | Environmental sample metadata with ENVO terms |
| **Center for Cancer Data Harmonization** | Cancer research | Patient data standards |
| **Alliance of Genome Resources** | Genomics | Unified gene data model across 7 model organism DBs |
| **OBO Foundry schemas** | Life sciences broadly | Ontology-aligned data interchange formats |

Hundreds of public GitHub projects use LinkML as of 2025. Cloned hundreds of times weekly.

---

## 8. Limitations

- **Expressiveness loss on compile**: Compiling to JSON Schema or SQL DDL loses semantic detail — OWL class expressions, SPARQL constraints, and union ranges may not round-trip cleanly
- **Not a reasoner**: LinkML is schema authoring + codegen, not an inference engine — generate OWL with `gen-owl`, then run HermiT/ELK separately
- **Python-centric ecosystem**: CLI and `linkml-runtime` are Python-only; Java/TypeScript generators exist but ecosystem tooling assumes Python
- **Generator maturity varies**: JSON Schema, Python, Pydantic are stable; Rust, C++ header, TypeDB generators are newer and less battle-tested
- **Ontology integration is optional**: You can use LinkML purely structurally without any ontology mappings, which means interoperability benefits require deliberate adoption
- **No GUI**: Schema authoring is YAML-only — no visual editor like Protégé; complex inheritance hierarchies can get hard to read at scale

---

## 9. Version Notes

| Version | Date | Key Changes |
|---|---|---|
| **1.10.0** (stable) | Feb 2026 | Dropped Pydantic v1 + Python 3.9; added TypeDB, C++ header, SQL validation generators; SQLAlchemy 2.x declarative codegen |
| **1.11.0rc3** | May 2026 | Improved JSON-LD scoped context generation; fixed enum template rendering; XSD URI consistency across generators |
| **1.9.6** | Dec 2025 | Pandera generator refactor; Pydantic `ifabsent` processor; SQLAlchemy decimal mapping fix |

---

## Key Takeaways

1. **Single source of truth**: one YAML schema compiles to OWL, SHACL, JSON Schema, Pydantic, SQL DDL, GraphQL, and searchable docs
2. **Five primitives**: Classes + Slots + Types + Enums + Mixins — all optionally wired to ontology URIs
3. **SchemaView** is the Python-side Swiss Army knife for runtime schema introspection
4. **Workflow**: `gen-pydantic` for APIs → `gen-owl` + `gen-shacl` for KGs → `gen-sqltables` for relational DBs → `gen-doc` for docs
5. **Not a reasoner** — pair with HermiT/ELK for OWL inference, `pyshacl` for data validation
6. **Strongest fit**: scientific / biomedical data that must live in JSON APIs, RDF knowledge graphs, and SQL databases simultaneously — FAIR data by design

---

*LinkML v1.10.0 stable — Apache-2.0 — [linkml.io](https://linkml.io) — `pip install linkml`*
