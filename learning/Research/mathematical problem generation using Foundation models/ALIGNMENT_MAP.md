# Proposal Alignment Map

> Maps each section of [PROPOSAL.md](PROPOSAL.md) to the existing research notes that source it. Use this to trace any claim back to its origin and to know which existing file to update if a section needs to evolve.
>
> Built from the 10-section structure in `Math_MPG_Proposal_Guide.pdf`.

---

## Section-by-section sources

### 01 · Title

| Source | Contribution |
|--------|--------------|
| `Math_MPG_Proposal_Guide.pdf` p. 3 | Required ingredients (task + approach + modality scope + agentic angle) |
| `SOTA_APPROACHES.md` §7 | "Verifier-grounded" framing — the differentiator |

### 02 · Abstract

| Source | Contribution |
|--------|--------------|
| `RESEARCH.md` §1, §10 | "State of the field" framing; binding constraint as supply of verifiable problems |
| `LITERATURE_REVIEW.md` §1 | Existing abstract — anchor narrative |
| `SOTA_APPROACHES.md` §7.1 | TikZ-code-as-output novelty handle |
| `ISSUES_AND_GAPS.md` §6 Issue 14 | Multimodal RLVR as innovation |
| `LITERATURE_REVIEW.md` §16 G2 | IRT calibration framing |

### 03 · Introduction & Background

| Subsection | Source | Notes |
|------------|--------|-------|
| **A. Educational need** | `LITERATURE_REVIEW.md` §10 (industry deployments) | Khanmigo / ALEKS / ASSISTments / Squirrel AI / Mathia citations |
| **B. FM relevance** | `RESEARCH.md` §1 + §4 | Solver / generator dual demand; benchmark list |
| **B. FM relevance** | `AVAILABLE_SOLUTIONS.md` §2 | Concrete model lineup (Qwen-Math, Llama-3, InternVL, LLaVA-OneVision) |
| **C. Specific challenges** | `ISSUES_AND_GAPS.md` §6 Issue 1, 2, 3 | Modality / verification / controllability — the three challenge axes |
| **C. Specific challenges** | `LITERATURE_REVIEW.md` §16 G2 | Behavioural-vs-psychometric difficulty |
| **D. Problem statement** | `RESEARCH.md` §10 | "Simultaneously novel, hard, verifiable, pedagogically meaningful" |

### 04 · Literature Review

| Theme | Source | Notes |
|-------|--------|-------|
| **Theme 1 — MPG history** | `RESEARCH.md` §2.1–§2.4 | PromptCoT / CogAtom / MathSmith / TemplateMath / ScaleQuest taxonomy |
| **Theme 1** | `LITERATURE_REVIEW.md` §5 | Three eras of FM-MPG framing |
| **Theme 1** | `LITERATURE_REVIEW.md` §8 | One-line summaries of all 17 seed papers |
| **Theme 1** | `ISSUES_AND_GAPS.md` §2 | Forensic critique source for "four limitations recur" |
| **Theme 2 — FM math reasoning** | `RESEARCH.md` §4.2 | NuminaMath / OpenMathInstruct-2 corpus stats |
| **Theme 2** | `ISSUES_AND_GAPS.md` §6 Issue 5 | Contamination evidence (13 pp drops, ~50% leakage) |
| **Theme 3 — Multimodal** | `RESEARCH.md` §2.6 | COMET deep dive |
| **Theme 3** | `LITERATURE_REVIEW.md` §8 (COMET entry) | Three-stage Cone-of-Experience detail |
| **Theme 3** | `SOTA_APPROACHES.md` §3, §4 | MAVIS / G-LLaVA / Math-LLaVA / Geo-LLaVA classification; TikZ pathway |
| **Theme 3** | `AVAILABLE_SOLUTIONS.md` §6 | Multimodal-specific solutions inventory |
| **Theme 4 — Agentic AI** | `LITERATURE_REVIEW.md` §9 (multi-agent debate, evolutionary discovery) | Adjacent fields |
| **Theme 4** | `RESEARCH.md` §2.3 | Sun 2026 multi-role + EQPR MCTS |
| **Theme 4** | `ISSUES_AND_GAPS.md` §6 Issue 14 | "No method handles full multimodal RLVR loop" |
| **Gap statement** | `LITERATURE_REVIEW.md` §16 (whole section, esp. G1, G3, G4, G9) | The 11 prioritised gaps |
| **Gap statement** | `ISSUES_AND_GAPS.md` §7 | Issue → proposal-opportunity map |

### 05 · Research Questions & Objectives

| RQ | Sourced from |
|----|--------------|
| **RQ1** (text-only IRT-calibrated MPG) | `LITERATURE_REVIEW.md` §16 G1 + G2 + G4 + G8 ; `ISSUES_AND_GAPS.md` §6 Issues 1, 5, 9 |
| **RQ2** (multimodal TikZ-grounded MPG) | `SOTA_APPROACHES.md` §7.1 ; `LITERATURE_REVIEW.md` §16 G9 ; `ISSUES_AND_GAPS.md` §6 Issues 3, 7, 13 |
| **RQ3** (agentic multimodal RLVR) | `LITERATURE_REVIEW.md` §16 G10 ; `ISSUES_AND_GAPS.md` §6 Issue 14 ; `RESEARCH.md` §2.3 |
| **Objectives O1–O5** | Direct mapping from RQs; O5 maps to G1 (shared benchmark) |

### 06 · Methodology

| Phase / element | Source | Notes |
|-----------------|--------|-------|
| **Phase 1 — Text-only pipeline** | `TRAINING_SLM_FOR_MPG.md` §14.1 | Full 7-day, ~$500 recipe with hyperparameters |
| **Phase 1 — base models** | `AVAILABLE_SOLUTIONS.md` §2.1 | Qwen2.5-Math / DeepSeek-Math / Llemma |
| **Phase 1 — seeding** | `ISSUES_AND_GAPS.md` §6 Issue 5 | PlanetMath + atom re-extraction for contamination resistance |
| **Phase 1 — IRT calibration** | `LITERATURE_REVIEW.md` §16 G2 ; `TRAINING_SLM_FOR_MPG.md` §16.1 | AutoIRT + heterogeneous solver panel |
| **Phase 1 — verifier** | `TRAINING_SLM_FOR_MPG.md` §9 | SymPy + cross-family solver consensus + n-gram contamination probe |
| **Phase 1 — evaluation** | `TRAINING_SLM_FOR_MPG.md` §13 | Schema parse / pass rate / diversity / downstream utility |
| **Phase 2 — Multimodal pipeline** | `TRAINING_SLM_FOR_MPG.md` §14.2 | 14-day, ~$1.5k visual recipe |
| **Phase 2 — TikZ-as-output** | `SOTA_APPROACHES.md` §4, §7.1 | DeTikZify, MagicGeo, DaTikZ, DiagramIR pathway |
| **Phase 2 — multimodal seeds** | `AVAILABLE_SOLUTIONS.md` §3.3 | MAVIS-Instruct, Geo170k, CMM12K |
| **Phase 2 — perturbation test** | `ISSUES_AND_GAPS.md` §6 Issue 7 | MathVerse trap mitigation |
| **Phase 3 — Agentic loop** | `TRAINING_SLM_FOR_MPG.md` §14.3 + §16 | Unified recipe + extensions |
| **Phase 3 — RLVR composite reward** | `TRAINING_SLM_FOR_MPG.md` §8 | GRPO with multi-component reward |
| **Phase 3 — image-grounded reward** | `ISSUES_AND_GAPS.md` §6 Issue 14 ; `SOTA_APPROACHES.md` §7.1 | The novel reward components |
| **Transversal benchmark** | `LITERATURE_REVIEW.md` §16 G1 | The 6-dimensional generator benchmark |
| **Curriculum / Bloom + Common Core** | `LITERATURE_REVIEW.md` §16 G6 ; `ISSUES_AND_GAPS.md` §6 Issue 15 | Cross-curricular generalisation |

### 07 · Expected Contributions

| Contribution | Source |
|--------------|--------|
| **C1 Unified pipeline** | `SOTA_APPROACHES.md` §7.1 (non-existent SOTA #1) |
| **C2 English multimodal dataset** | `LITERATURE_REVIEW.md` §16 G9 ; `AVAILABLE_SOLUTIONS.md` §3.3 (gap in coverage) |
| **C3 Multimodal RLVR** | `ISSUES_AND_GAPS.md` §6 Issue 14 ; `TRAINING_SLM_FOR_MPG.md` §8 |
| **C4 Multi-dimensional benchmark** | `LITERATURE_REVIEW.md` §16 G1 |
| **C5 IRT-calibrated difficulty** | `LITERATURE_REVIEW.md` §16 G2 ; `ISSUES_AND_GAPS.md` §6 Issues 1, 9 |
| **Publication targets** | `LITERATURE_REVIEW.md` §17.4 (next paradigm framing) |

### 08 · Timeline & Work Plan

| Year | Source for activities |
|------|------------------------|
| **Year 1** | `TRAINING_SLM_FOR_MPG.md` §14.1 + §16.1 (IRT extension) |
| **Year 2** | `TRAINING_SLM_FOR_MPG.md` §14.2 + `AVAILABLE_SOLUTIONS.md` §3.3 (dataset construction) |
| **Year 3** | `TRAINING_SLM_FOR_MPG.md` §14.3 (unified) + §16.3 (PRM) ; `LITERATURE_REVIEW.md` §16 G1 (benchmark) |
| **Year 4** | Standard thesis consolidation; not sourced from research notes |

> Supervisor email guidance ("agentic AI in latter part of project") drives Year 3 placement of the agentic phase, per `Math_MPG_Proposal_Guide.pdf` p. 13 tip.

### 09 · Limitations & Risks

| Limitation | Source |
|------------|--------|
| Multimodal data scarcity | `LITERATURE_REVIEW.md` §16 G9 ; `AVAILABLE_SOLUTIONS.md` §11 |
| Evaluation validity | `LITERATURE_REVIEW.md` §16 G1 ; `ISSUES_AND_GAPS.md` §6 Issue 6 |
| Computational cost | `TRAINING_SLM_FOR_MPG.md` §11, §12 |
| Closed-teacher dependence | `LITERATURE_REVIEW.md` §16 G8 ; `ISSUES_AND_GAPS.md` §6 Issue 4 |
| Diagram fidelity hardness | `ISSUES_AND_GAPS.md` §6 Issues 3, 7, 13 ; `TRAINING_SLM_FOR_MPG.md` §15 (pitfalls 2, 3) |
| Contamination | `ISSUES_AND_GAPS.md` §6 Issue 5 ; `TRAINING_SLM_FOR_MPG.md` §15 pitfall 6 |

### 10 · References

| Source | Notes |
|--------|-------|
| `LITERATURE_REVIEW.md` §19 | Full bibliography with all 17 seed papers + adjacent works |
| `papers.md` | Original 17 seed papers with abstracts |
| `Math_MPG_Proposal_Guide.pdf` p. 15–16 | Recommended core reference set (anchor papers + foundational works) |

---

## Reverse map — which existing file feeds which proposal sections?

| File | Primary contribution to proposal |
|------|-----------------------------------|
| `papers.md` | §10 references; §04 Theme 1 individual paper details |
| `RESEARCH.md` | §02 abstract framing; §03 problem statement; §04 Themes 1 & 3 taxonomy |
| `LITERATURE_REVIEW.md` | §04 entire literature review (deep source); §05 RQ derivation via §16; §10 references |
| `SOTA_APPROACHES.md` | §04 Theme 3 (multimodal SOTA); §06 Phase 2 method (TikZ pathway); §07 C1 framing |
| `ISSUES_AND_GAPS.md` | §03C challenges; §05 RQ motivation; §06 phase-by-phase verifier choices; §09 limitations |
| `AVAILABLE_SOLUTIONS.md` | §06 base-model and dataset choices; §09 cost mitigation |
| `TRAINING_SLM_FOR_MPG.md` | §06 entire methodology (Phases 1, 2, 3 — recipes, hyperparameters, evaluation); §08 timeline activities; §09 cost limitations |

---

## What is *not* in the existing notes and needs to be authored

These are the bits of the proposal that are not derivable from the existing research and need fresh authoring before submission:

1. **Supervisor's ACL 2025 Findings paper citation** — request the correct citation format from supervisor. *(Pending; flagged in §10 references.)*
2. **Massey University-specific formatting** — confirm with supervisor whether APA 7th is required (default assumed) and whether a cover page / signed declaration is needed.
3. **Year 4 thesis-consolidation activities** — currently a generic phase; refine if Massey requires specific viva or thesis-defence milestones.
4. **Classroom-pilot partnership commitment** — Year 3 mentions a classroom pilot "if partner secured". If a Massey partnership (school, ITS provider, or Squirrel AI / ASSISTments contact) is in scope, write it in. Otherwise, drop it to keep the proposal honest.
5. **Cost numbers in §09 limitations** — currently cite TRAINING_SLM_FOR_MPG.md figures (~$500 / ~$1.5k / ~$3k). Confirm institutional HPC availability before submission; if HPC is free, those numbers should be reframed as "academic compute budget" rather than out-of-pocket cost.
6. **Curriculum specifics** — the proposal currently mentions Bloom + Common Core / NCEA generically. If Massey expects an NZ-curriculum focus, expand the curriculum-alignment subsection in §06 transversal evaluation.

---

## Suggested next steps

1. **Read PROPOSAL.md once end-to-end** to verify the narrative arc reads as intended.
2. **Trim to word budget** — current draft sits at the upper end of 3,000–5,000 words. Theme 1 and Theme 2 of §04 are the easiest to trim.
3. **Get the supervisor's ACL 2025 Findings paper citation** and slot it into the anchor papers section.
4. **Confirm classroom-pilot scope** for Year 3.
5. **Run the Final Checklist at the bottom of PROPOSAL.md** before submission.
