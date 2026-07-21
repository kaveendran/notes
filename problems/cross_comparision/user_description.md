## Problem Statement
Financial document validation is currently manual. There is no automated 
system to detect discrepancies between entities extracted from the same 
document across multiple extractions (intra-set), or between entities 
across different document types (cross-document).

## Context
- Documents: utility bills, ID docs, financial statements, base inputs
- Extraction pipeline produces multiple extraction runs per document
- No shared identity layer across extractions or document types

## Goals
- Intra-set: detect conflicting extractions of the same entity (e.g., two name extractions differ)
- Cross-document: validate entities against a source-of-truth document by configurable rules

## Non-Goals
- Not building the extraction pipeline itself
- Not handling real-time streaming documents (batch only, v1)

## Constraints
- Rules must be configurable (no hardcoded logic per agent)
- Must support LLM-based semantic comparison for fuzzy matches

## Open Questions
- What defines "same entity" across extraction runs? (schema key? semantic similarity?)
- Who configures the cross-document rules — engineers or end users?
