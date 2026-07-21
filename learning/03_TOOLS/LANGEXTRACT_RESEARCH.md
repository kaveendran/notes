# LangExtract: Comprehensive Research Report

**Google's LLM-Powered Structured Extraction Library with Source Grounding**

*Researched: April 29, 2026 | Current version: v1.3.0*

---

## 1. What It Is and the Core Problem It Solves

### Origin and Purpose

LangExtract is an open-source Python library released by Google on July 30, 2025, under the Apache 2.0 license. It lives under the `google` GitHub organization and was initially developed for clinical text processing before being generalized across domains. It is listed as a component of Google's **Health AI Developer Foundations** platform, though Google explicitly states it is "not an officially supported Google product" — a distinction with real production implications (see Section 7).

The library's stated goal: extract structured, grounded information from unstructured text using LLMs. The emphasis is on two words most extraction tools ignore: *grounded* and *structured simultaneously*. The gap it fills is specific — most extraction tools give you reliable structure (Pydantic validators, schema enforcement) or provenance tracking (which sentence it came from), but rarely both, and almost none are optimized for documents that exceed a single LLM context window.

### Why Structured Extraction from Unstructured Text Is Hard

The naive approach — "just ask the model to return JSON" — breaks in four compounding ways:

1. **Schema drift**: Models hallucinate field names, invent nested structures, or silently omit required fields. JSON mode helps but does not enforce your semantic schema.
2. **Provenance loss**: You get the extracted value but not the sentence, paragraph, or page it came from. In regulated industries this is a blocker, not an inconvenience.
3. **Long-document recall degradation**: The "lost in the middle" problem is real. A single-pass extraction over a 50-page document will miss entities appearing in the middle, or entities requiring cross-paragraph reasoning.
4. **Hallucination of examples**: When you provide few-shot examples in the prompt, models sometimes extract from the *examples themselves* rather than the input text. LangExtract actively detects and filters this pathology.

LangExtract addresses all four: controlled generation for schema enforcement, character-level offset tracking for provenance, multi-pass chunked processing for recall, and automatic example-leakage detection.

---

## 2. Architecture and How It Works

### The Core Extraction Loop

`lx.extract()` is the single entry point. Internally it executes this pipeline:

```
Input text / URL / document
        ↓
Sentence/paragraph-aware chunking (max_char_buffer)
        ↓
Parallel LLM calls across workers (max_workers)
        ↓
Multi-pass extraction (extraction_passes)
        ↓
_fuzzy_align_extraction: maps LLM output to character offsets in source
        ↓
Schema reconciliation + cross-chunk coreference resolution (v1.2.0+)
        ↓
ExtractionResult with char_interval per entity
```

### Prompt Scaffolding and Few-Shot Schema Definition

LangExtract does not use a formal schema language like Pydantic or Zod. Schema is defined *by example*. You provide 2–5 `ExampleData` objects — each containing a source text snippet and expected `Extraction` objects — and the library uses these to construct the LLM prompt and infer the output structure for controlled generation.

```python
import langextract as lx

examples = [
    lx.data.ExampleData(
        text="Patient was prescribed metformin 500mg twice daily for type 2 diabetes.",
        extractions=[
            lx.data.Extraction(
                extraction_class="medication",
                extraction_text="metformin",
                attributes={
                    "dosage": "500mg",
                    "frequency": "twice daily",
                    "indication": "type 2 diabetes"
                }
            )
        ]
    )
]

result = lx.extract(
    text_or_documents=clinical_note,
    prompt_description="Extract all medications, dosages, frequencies, and clinical indications.",
    examples=examples,
    model_id="gemini-2.5-flash"
)
```

Quality lever: 2–3 high-quality, verbatim examples consistently outperform larger sets of mediocre ones. The `extraction_text` inside your examples must appear verbatim (or nearly so) in the source text — the fuzzy aligner has limits.

### Source Grounding: The Key Differentiator

Every entity in `result.extractions` carries a `char_interval` — a `(start, end)` tuple referencing exact byte offsets in the original source string. This is implemented via `_fuzzy_align_extraction`, which performs approximate string matching between the model's extracted text and the source. When exact matching fails (the model paraphrased), it falls back to fuzzy alignment and logs a warning.

As of v1.3.0, the difflib-based fuzzy aligner was replaced with a faster O(n·m²) LCS algorithm, improving performance on large documents significantly.

```python
for entity in result.extractions:
    print(entity.extraction_class, "|", entity.extraction_text)
    print(f"  Source chars: {entity.char_interval.start}–{entity.char_interval.end}")
    print(f"  Attributes: {entity.attributes}")
```

This char_interval is what powers the interactive HTML visualization and what gives LangExtract its primary value proposition in auditable, regulated, or agent-citation contexts.

### Chunking Strategy and Parallel Extraction

The chunker respects paragraph and sentence boundaries rather than making arbitrary splits at a character limit. `max_char_buffer` controls chunk size — smaller chunks improve precision but increase API call count and cost. Chunks are dispatched in parallel via `max_workers`. Tune this against your API rate limits (common guidance: reduce to 5 workers if you hit 429 errors).

Benchmark on a 150-page SEC 10-K filing:
- **Gemini 2.5 Flash**: ~45 seconds, ~$0.03/document, 96% precision
- **Gemini 2.5 Pro**: ~120 seconds, ~$0.15/document, higher recall on complex entities
- **GPT-4o**: ~90 seconds, ~$0.25/document

### Multi-Pass Reconciliation

`extraction_passes` controls how many sequential sweeps the library makes. First pass catches obvious entities; subsequent passes target low-yield chunks. Reported improvement: single-pass ~85% recall, three passes ~96% recall on complex documents. Multi-pass costs scale linearly with pass count.

As of v1.2.0, cross-chunk context awareness for coreference resolution was added — entities referred to by pronoun in one chunk can now be resolved to their full form from another chunk.

### Visualization Output

```python
lx.io.save_annotated_documents([result], output_name="results.jsonl")
html_content = lx.visualize("results.jsonl")
with open("review.html", "w") as f:
    f.write(html_content)
```

Self-contained HTML. Entities highlighted in original text, color-coded by `extraction_class`, with attribute tooltips. The **RadExtract** demo (live at `google-radextract.hf.space`) is a production example: yellow underlines for general findings, red underlines for clinically significant ones.

---

## 3. Supported Models and Providers

### Built-in Providers

| Provider | Models | Notes |
|---|---|---|
| Gemini (default) | gemini-2.5-flash, gemini-2.5-pro | Controlled generation; flash recommended for production |
| OpenAI | gpt-4o, gpt-4o-mini, o1, o3 | No native controlled generation; v1.2.1 fixed `reasoning_effort` param for o1/o3 |
| Vertex AI | Gemini via Vertex | Batch API for cost-optimized high-volume processing |
| Ollama | gemma3:4b, any pulled model | Local inference; `model_url="http://localhost:11434"`; set `use_schema_constraint=False` |

For Ollama/local models, the absence of controlled generation means you must: set `use_schema_constraint=False`, set `fence_output=False`, and explicitly instruct the model to return JSON in your prompt. Failure to do this produces `ResolverParsingError`.

### Plugin Architecture

LangExtract uses Python entry points for provider discovery. Install any `langextract-*` package and it registers itself. Current community providers (`COMMUNITY_PROVIDERS.md`):

- **langextract-litellm**: Routes through LiteLLM — Anthropic/Claude, Azure, Cohere, 100+ providers
- **langextract-vllm**: Self-hosted or distributed model serving
- **langextract-outlines**: FSM-based constrained decoding on local models
- **langextract-llama-cpp**: GGUF models from HuggingFace
- **langextract-bedrock**: AWS Bedrock, all inference profiles

Community plugins are independently maintained. Review source code and maintenance status before production deployment.

---

## 4. Concrete Use Cases

### Medical/Clinical: RadExtract

The flagship demo. RadExtract (live on HuggingFace Spaces) takes free-text radiology reports and extracts structured findings with visual clinical significance flags. The source grounding is the clinical value: a radiologist or auditor can see exactly which sentence in the report justifies each extracted finding. This is a direct answer to "why not just ask GPT-4 to summarize?" — a summary cannot be audited at the sentence level.

More broadly: medications, dosages, routes, and indications from clinical notes, linking entities to each other via `attributes` dictionaries.

### Legal Document Extraction

Contract clause extraction: parties, obligations, termination conditions, jurisdiction, and penalty clauses scattered across dense, long documents. Multi-pass chunking handles this well. One reported outcome: review time reduced from 6 weeks to 3 days with 98% accuracy in clause identification and a 92% reduction in missed deadlines.

### Literary Text Analysis: Romeo and Juliet

The official quickstart uses *Romeo and Juliet* fetched directly from Project Gutenberg via URL. The extraction task: characters, their emotions, and relationships. This is the canonical demonstration because it is long, public domain, and well-known — making it easy to evaluate recall and precision without domain expertise.

```python
result = lx.extract(
    text_or_documents="https://www.gutenberg.org/files/1513/1513-0.txt",
    prompt_description="Extract characters, their emotions, and their relationships to other characters.",
    examples=examples,
    model_id="gemini-2.5-flash",
    extraction_passes=3,
    max_workers=20,
    max_char_buffer=1000
)
```

Note: as of v1.3.0, URL fetching is opt-in by default for security.

### Knowledge Graph Construction from Text

The use case most directly relevant to agent system builders. LangExtract extracts entity nodes and relationship-bearing attributes from raw text; those map naturally to Neo4j `CREATE` statements or RDF triples. Documented pipeline: LangExtract (extraction + provenance) → entity resolution → Neo4j (graph storage) → graph query layer for agent retrieval.

The `attributes` field on `Extraction` is the relationship carrier. If you extract a `person` entity with `attributes={"role": "CEO", "organization": "Acme Corp"}`, you have both the entity node and its edge properties. LangExtract has no first-class "relation" type — encoding related entities as attribute values is the established pattern.

Industrial applications: equipment manuals, maintenance logs, and failure reports from manufacturing and petrochemical operations turned into queryable knowledge graphs.

### Long-Document Processing at Scale

Batch processing via Vertex AI:

```python
from langextract import batch
job_id = batch.submit(
    documents="path/to/documents.txt",
    prompt="Extract key findings from medical reports",
    examples=examples,
    model_id="gemini-2.5-flash"
)
results = batch.retrieve(job_id)
```

Scale benchmark: 10,000 SEC filings monthly — ~12.5 hours, ~$300, ~800 documents/hour throughput.

---

## 5. Hands-on Essentials

### Installation

```bash
# Base install (Gemini only)
pip install langextract

# With OpenAI support
pip install langextract[openai]

# Development mode
git clone https://github.com/google/langextract.git
pip install -e ".[dev]"
```

```bash
export GOOGLE_API_KEY="your-key"
export OPENAI_API_KEY="your-key"
```

### Minimal Working Example

```python
import langextract as lx

examples = [
    lx.data.ExampleData(
        text="Alice filed a breach of contract claim against Acme Corp on March 15, 2024.",
        extractions=[
            lx.data.Extraction(
                extraction_class="legal_event",
                extraction_text="breach of contract claim",
                attributes={
                    "plaintiff": "Alice",
                    "defendant": "Acme Corp",
                    "date": "March 15, 2024"
                }
            )
        ]
    )
]

result = lx.extract(
    text_or_documents=my_contract_text,
    prompt_description="Extract all legal claims, parties, and filing dates.",
    examples=examples,
    model_id="gemini-2.5-flash"
)

for entity in result.extractions:
    print(entity.extraction_class, "|", entity.extraction_text)
    print(entity.attributes)
    print(f"  chars {entity.char_interval.start}–{entity.char_interval.end}")
```

### Defining ExampleData and Extraction Objects

`ExampleData` wraps a source text sample and its expected extractions. `Extraction` has three fields:

- `extraction_class`: string label for your entity taxonomy
- `extraction_text`: *verbatim* span from the source text — not a paraphrase
- `attributes`: `dict[str, str]` for any contextual metadata (dosages, roles, dates, related entities)

The `extraction_text` must appear in (or be very close to) the actual source text. Paraphrases degrade grounding accuracy.

### Visualization Workflow

```python
lx.io.save_annotated_documents([result], output_name="output.jsonl")
html_content = lx.visualize("output.jsonl")
with open("review.html", "w") as f:
    f.write(html_content)
```

Open in any browser. Entities are highlighted in original text, color-coded by class, with attribute tooltips. The JSONL output can also be loaded into data pipelines directly.

---

## 6. Comparison with Alternatives

| Tool | Approach | Source Grounding | Long-Doc Native | Schema Enforcement | Best For |
|---|---|---|---|---|---|
| **LangExtract** | Few-shot + controlled gen | Yes — char offsets | Yes — chunking + multi-pass | Example-driven | Auditable extraction, long docs, KG construction |
| **Instructor** | Pydantic + retry loops | No | Manual | Pydantic validators + retry | Most Python extraction tasks; most battle-tested |
| **LangChain output parsers** | Prompt templates + parsers | No | Via manual splitting | Partial | Already inside LangChain/LangGraph pipelines |
| **Outlines** | FSM-constrained decoding | No | No | Token-level hard constraint | Self-hosted models needing strict type enforcement |
| **BAML** | Schema-Aligned Parsing | No | No | Post-generation parsing | Cross-language teams, messy model outputs |
| **Marvin** | `extract()` / `cast()` | No | No | Simple types | Quick prototypes, OpenAI-only contexts |
| **Raw JSON mode / tool use** | Vendor-native schema | No | Manual | Vendor schema | Simple schemas, existing provider integration |

### When to Choose LangExtract Specifically

- You need to know *where* in the source document each entity came from — for compliance, audit, human review, or agent-citation
- Your documents exceed a single LLM context window
- You want interactive visual review of extractions in context
- You are building a knowledge graph from text and need entity-attribute pairs with provenance
- Your extraction schema needs to adapt quickly to new domains without fine-tuning

### When Not to Reach for LangExtract

- You want tight Pydantic validation with automatic retry loops: Instructor is faster and more ergonomic
- You need multi-language SDK support (Python, TypeScript, Ruby, Go): BAML
- You are inside LangChain/LangGraph and extraction is a minor step: use LangChain structured output
- You need hard token-level schema enforcement on self-hosted models: Outlines or vLLM grammar constraints
- You need sub-second latency on short texts: raw structured outputs via provider API

---

## 7. Production Considerations

### Cost

Long-document processing multiplies API costs through chunking. A 150-page document at $0.03 (Gemini Flash) is cheap. At 10,000 documents/month that is ~$300 and ~12.5 hours compute. Multiple extraction passes multiply costs proportionally — three passes is roughly 3x token spend. The Vertex AI Batch API reduces costs further for offline workloads. Size `max_char_buffer` carefully: too small increases call count, too large hurts recall in dense sections.

### Latency and Parallelism

Tune `max_workers` against your API rate limits. Reported guidance: reduce from 10 to 5 workers to avoid 429 errors. Gemini Flash at max parallelism achieves ~800 documents/hour for 150-page documents. This is a batch/pipeline tool, not a real-time one.

### Reliability of Source Grounding

`_fuzzy_align_extraction` is the reliability weak point. When the LLM paraphrases an entity, the fuzzy matcher attempts alignment and warns on non-exact matches. If it fails, the entity may be dropped or assigned incorrect offsets. Mitigation: instruct the model in your `prompt_description` to return exact quotes from the source text rather than paraphrases, and use verbatim spans in your `ExampleData` instances. The v1.3.0 LCS algorithm improves fuzzy match speed significantly.

### Known Issues from GitHub

| Issue | Description | Status in v1.3.0 |
|---|---|---|
| #277 | Long ExampleData (13k+ chars) causes `_fuzzy_align_extraction` to hang for 17+ minutes | Partially mitigated by LCS algorithm |
| #240 | 503 "Model overloaded" errors abort the entire pipeline with no retry | Fixed in v1.3.0 (exponential backoff added) |
| #258 | `ResolverParsingError` on malformed model output crashes full run | Improved error suppression in v1.2.1 |
| #1 | Gemini 2.0 Flash repetitive token patterns in controlled generation | Use Gemini 2.5 Flash instead |
| #178 | Large PDF processing is slow; no native PDF parsing | Extract text first with pdfplumber/pymupdf |

**Recommended production patterns:**
- Wrap `lx.extract()` in try/except; log the failing chunk and continue
- Validate with `lx.io.validate()` before downstream ingestion
- Keep `ExampleData` examples short (under 2,000 characters each)
- Use Gemini 2.5 Flash over 2.0 Flash
- Pin to a specific library version; the API is still evolving

---

## 8. Ecosystem and Community Signals

**Release cadence:**
- July 30, 2025: Public open-source release
- August 2025: Rapid patch releases (v1.0.5–v1.0.9) — Ollama timeout fixes, custom provider plugin architecture, OpenAI-compatible endpoint `base_url`
- November 2025: v1.1.0 — Vertex AI Batch API, community providers (Outlines, vLLM, llama-cpp-python)
- March 2026: v1.2.0 — cross-chunk coreference resolution, better empty-chunk handling
- April 2026: v1.3.0 — automatic retry on transient API errors, faster LCS fuzzy aligner, URL opt-in security

**Google support level:** Listed in Health AI Developer Foundations documentation with an explicit "not an officially supported Google product" disclaimer. Treat this as a well-resourced Google Labs project — active development, no SLA, no guaranteed API stability across major versions.

**Community activity:**
- Active GitHub issues tracker with 290+ discussions
- Five community provider plugins in official registry
- RAGFlow filed a feature request to integrate LangExtract into its ingestion pipeline, indicating cross-project traction
- Published integrations: LangExtract + Neo4j for industrial knowledge graphs, LangExtract + Gemma/Ollama for air-gapped deployments

**Notable integrations:**
- HuggingFace Spaces (RadExtract live demo — the most visible showcase)
- Vertex AI Batch API (first-class support since v1.1.0)
- LiteLLM community provider (Claude, Azure, Cohere, 100+ models via proxy)
- Project Gutenberg URL support baked into the official quickstart

---

## 9. Verdict and Recommendations

### Where LangExtract Shines

**Use it when provenance is non-negotiable.** If any human — a clinician, a lawyer, a compliance officer, or an agent's planning module — needs to verify that an extracted fact is actually present in the source document at a specific location, LangExtract is currently the only open-source tool in this space that provides character-offset grounding as a first-class, built-in feature.

**Use it for long-document extraction pipelines.** The chunking + parallel + multi-pass architecture handles 150-page documents reliably without you wiring up your own splitter, dispatcher, and deduplicator. Cross-chunk coreference resolution (v1.2.0+) handles the entity-resolution problem that plagues naive chunking approaches.

**Use it as the extraction layer in knowledge graph construction.** The `attributes` dict on `Extraction` objects maps naturally to edge properties in Neo4j or RDF predicates. The `char_interval` gives you a citation for every triple — valuable for KG auditing and for agent systems that need to surface their evidence.

**Use it for domain adaptation without fine-tuning.** The few-shot approach means adapting to a new schema (a new legal jurisdiction's clause taxonomy, a new clinical note format) requires 2–3 annotated examples, not thousands of labeled documents.

### Where It Does Not Fit

**Not a general-purpose LLM output parser.** Instructor is faster to set up, more battle-tested at scale, and integrates Pydantic's full validation ecosystem. For simple schemas without provenance requirements, Instructor wins on developer ergonomics.

**Not for strict token-level schema enforcement on self-hosted models.** Outlines or vLLM grammar sampling are better here. LangExtract's `use_schema_constraint=False` path for Ollama means you are back to relying on prompt-based compliance with its attendant fragility.

**Not for real-time, low-latency extraction.** Even at Gemini Flash speed, multi-pass chunked extraction is measured in tens of seconds for substantial documents. For sub-second extraction of short texts, raw structured outputs via the provider API are the right tool.

**Not production-stable in the enterprise sense.** The "not an officially supported Google product" disclaimer is real. Pin to a specific version, test upgrades carefully, and plan for API changes across minor versions.

### For Agent System and Knowledge Graph Builders

If you are building agents that ingest and reason over documents — clinical notes, legal filings, technical manuals, earnings transcripts — LangExtract belongs in your extraction layer specifically because its `char_interval` output gives agents citable evidence. An agent that says "the contract terminates on December 31, 2026 (chars 4821–4853 of contract.pdf)" is qualitatively more trustworthy and debuggable than one that paraphrases from memory.

The practical pipeline: LangExtract (extract entities + provenance) → entity resolution and normalization → Neo4j or a vector store with metadata → agent retrieval with source citation. The library handles the hardest part of that pipeline — getting reliable, attributed structure out of raw text at document scale — with a small amount of configuration and no fine-tuning required.

---

## Sources

- [GitHub: google/langextract](https://github.com/google/langextract)
- [Google Developers Blog: Introducing LangExtract](https://developers.googleblog.com/introducing-langextract-a-gemini-powered-information-extraction-library/)
- [Google Health AI Developer Foundations: LangExtract](https://developers.google.com/health-ai-developer-foundations/libraries/langextract)
- [RadExtract HuggingFace Demo](https://google-radextract.hf.space/)
- [LangExtract Production Deep-Dive — genmind.ch](https://genmind.ch/posts/LangExtract-Production-LLM-Powered-Information-Extraction/)
- [DataCamp: LangExtract Guide with Practical Examples](https://www.datacamp.com/tutorial/langextract)
- [Towards Data Science: Using LangExtract and Gemma for Structured Data Extraction](https://towardsdatascience.com/using-googles-langextract-and-gemma-for-structured-data-extraction/)
- [COMMUNITY_PROVIDERS.md — google/langextract](https://github.com/google/langextract/blob/main/COMMUNITY_PROVIDERS.md)
- [GitHub Releases — google/langextract](https://github.com/google/langextract/releases)
- [MarkTechPost: Google AI Releases LangExtract](https://www.marktechpost.com/2025/08/04/google-ai-releases-langextract-an-open-source-python-library-that-extracts-structured-data-from-unstructured-text-documents/)
- [InfoQ: Google Launched LangExtract](https://www.infoq.com/news/2025/08/google-langextract-python/)
