# Mathematical Problem Generation Using Foundation Models — Research Proposal Draft

> **Target:** Massey University Project Application | May 2026
> **Word budget:** 3,000–5,000 words (current draft sits at the upper end; trim to taste).
> **Source map:** every section is sourced from existing notes — see [ALIGNMENT_MAP.md](ALIGNMENT_MAP.md) for traceability.
> **Anchor papers:** COMET (Liu et al., 2024) and the supervisor's ACL 2025 Findings paper.
>
> Companion notes: [RESEARCH.md](RESEARCH.md), [LITERATURE_REVIEW.md](LITERATURE_REVIEW.md), [SOTA_APPROACHES.md](SOTA_APPROACHES.md), [ISSUES_AND_GAPS.md](ISSUES_AND_GAPS.md), [AVAILABLE_SOLUTIONS.md](AVAILABLE_SOLUTIONS.md), [TRAINING_SLM_FOR_MPG.md](TRAINING_SLM_FOR_MPG.md), [papers.md](papers.md).

---

## 01 · Title *(10–15 words)*

**Primary:**
Generating Text-Only and Multimodal Mathematics Problems with Verifier-Grounded Agentic Foundation Models

**Alternates:**
- *Foundation Model Pipelines for Controllable, Verifier-Grounded Mathematical Problem Generation Across Text and Diagram Modalities*
- *Bridging Text-Only and Multimodal Mathematical Problem Generation via Agentic Foundation Models*

**Why this title.** It names the task (mathematical problem generation), the approach (Foundation Models — covering both LLMs and LMMs), the modality scope (text + multimodal), and the differentiator (verifier-grounded agentic generation). The verifier-grounded framing distinguishes this work from generic "LLM generates problems" titles already saturating the field.

---

## 02 · Abstract *(200–300 words; written last)*

Designing high-quality mathematics problems is time-consuming, requires deep pedagogical and mathematical expertise, and does not scale to the personalised learning demands of modern intelligent tutoring systems. Foundation Models — including Large Language Models (LLMs) such as Qwen-Math and Llama-3, and Large Multimodal Models (LMMs) such as InternVL-3.5, LLaVA-OneVision, and GPT-4o — now demonstrate strong mathematical reasoning ability on benchmarks like GSM8K, MATH, and MathVista, making them natural candidates for automated Mathematical Problem Generation (MPG). However, existing work treats stem generation and problem solving as separate tasks, focuses almost exclusively on text-only problems, and has no shared mechanism for image-grounded verification of generated diagrams. The COMET framework (Liu et al., 2024) unifies stem generation and solving for Chinese multimodal problems, but no comparable open, English-language, text-and-multimodal pipeline exists.

This project develops a unified Foundation Model pipeline for generating both text-only and multimodal mathematics problems, with three innovations beyond current state-of-the-art: (i) **TikZ-code-as-output** to produce diagrams that are deterministically compilable and back-translatable for verification; (ii) **agentic refinement** through a generator–critic–refiner loop with verifiable rewards (RLVR) including image-grounded reward components; and (iii) **psychometrically-calibrated difficulty control** using item-response-theory (IRT) bands rather than the CoT-length and atom-count proxies dominant in current literature. Outputs include an open-source pipeline, an English-language multimodal mathematics dataset, a multi-dimensional generator benchmark (correctness × IRT-difficulty × novelty × pedagogical fit × downstream utility × cost), and three peer-reviewed publications across the four-year programme.

---

## 03 · Introduction & Background *(500–700 words)*

### A. The educational need

Designing high-quality mathematics problems is one of the most time-intensive activities in modern curriculum design. Each problem requires deep pedagogical expertise to align it with a target learning outcome, careful calibration of difficulty, and verification that the stated solution is correct. The cost per item is high, and the supply scales linearly with expert time. Yet the demand for problems is now growing super-linearly: intelligent tutoring systems (ITS), adaptive-learning platforms, personalised assessment products, and curriculum-aligned exam generators all require large, diverse, curriculum-aligned problem banks (Khanmigo, ALEKS, ASSISTments, Squirrel AI, Carnegie Learning's Mathia). The asymmetry between linear supply and super-linear demand defines the problem space this project addresses.

A second, parallel demand has emerged from inside frontier-AI research itself. *Reinforcement Learning with Verifiable Rewards* (RLVR) has become the dominant paradigm for improving mathematical reasoning in foundation models, and its binding constraint is no longer architecture but the supply of high-difficulty, contamination-free, machine-verifiable problems. Both communities — EdTech and capability-research — now pull on the same synthetic-generation pipeline.

### B. Foundation Models and their relevance to MPG

Foundation Models (FMs) are large-scale pre-trained models including Large Language Models (Qwen2.5-Math, Llama-3, Mistral, DeepSeek-Math, GPT-4) and Large Multimodal Models (InternVL-3.5, LLaVA-OneVision, Qwen2.5-VL, GPT-4o, Gemini 2.5). Recent evaluations on GSM8K, MATH (Hendrycks et al., 2021), AIME, OlympiadBench, MathVista (Lu et al., 2023), and MathVerse demonstrate that FMs can solve, explain, and — at least in principle — generate mathematical problems with substantial fluency. Their capacity for instruction-following, few-shot generalisation, and chain-of-thought reasoning (Wei et al., 2022) makes them a natural substrate for automated MPG at scale. The literature on solving has matured; the literature on generation lags behind.

### C. The specific challenges

Three challenges currently constrain FM-based MPG.

**Modality.** The dominant generation pipelines (PromptCoT, CogAtom, MathSmith, ScaleQuest, TemplateMath) target text-only output. Mathematics curricula across primary, secondary, and tertiary education depend heavily on diagrams: geometric figures, Cartesian graphs, statistical visualisations, and applied-physics setups. The only published multimodal MPG generator is COMET (Liu et al., 2024), which is Chinese-language, narrow in topic coverage, and does not include image-grounded verification.

**Verification.** Programmatic verification works for GSM-style word problems (TemplateMath) and forward-modelling works for optimisation (OptMATH), but free-form proof generation and diagram fidelity verification remain largely unsolved. The strongest possible verifier — Lean's type checker — is not yet connected to natural-language problem generators. Image-grounded verification of generated diagrams is, by recent surveys, an open research problem.

**Controllability.** Existing pipelines control difficulty via behavioural proxies (CoT length in MathSmith, atom count in CogAtom, pass-rate bands in Synthetic Data RL, "9 soft-strategies" in MathSmith). None of these are validated psychometrically. Item-response theory (IRT), the standard psychometric calibration in educational measurement, has not been applied to FM-generated problems despite tooling (Easy2Hard-Bench, AutoIRT) becoming mature.

### D. Problem statement

This research investigates the use of Foundation Models to automatically generate high-quality mathematics problems — both text-only and multimodal — using a unified, verifier-grounded pipeline that supports controllable generation by curriculum topic, IRT-calibrated difficulty, and question type, and that incorporates an agentic refinement loop with image-grounded reward signals for quality assurance. The work positions itself as the open, English-language, text-and-multimodal counterpart to COMET, extended with explicit image-grounded verification and psychometric difficulty calibration that no current method provides.

---

## 04 · Literature Review *(700–1,000 words)*

The literature review is organised thematically across four bodies of work and ends with an explicit gap statement. Detailed methodological deep-dives sit in [LITERATURE_REVIEW.md §8](LITERATURE_REVIEW.md), with a forensic critique of each method in [ISSUES_AND_GAPS.md](ISSUES_AND_GAPS.md).

### Theme 1 — Mathematical Problem Generation: from templates to RL

Early MPG used hand-engineered templates and rule systems and did not generalise across topics. Neural approaches (Seq2Seq, fine-tuned T5/GPT) introduced fluency but lacked verification. The first wave of LLM-based MPG — Drori et al. (2022) using Codex for college-level stems; Zong & Krishnamachari (2023) using GPT-3 few-shot prompting — treated stem generation and problem solving as separate tasks and remained text-only. The 2024–2026 wave is methodologically richer: PromptCoT (Zhao et al., ACL 2025) introduces a principled dual-likelihood objective over `<concept, rationale, problem>` triples; CogAtom (Chen et al., EMNLP 2025) builds a graph of reasoning atoms and recombines them via random walks; MathSmith (Zhan et al., AAAI 2025) seeds from PlanetMath to avoid contamination and uses RL with a CoT-length proxy; TemplateMath (Zhang, 2024) uses GPT-4 to generate parameterised meta-templates yielding 7M programmatically verifiable problems; ScaleQuest (Ding et al., ACL 2024) bootstraps a 7B problem-generator from a solver with no GPT-4 dependency. CBIT (Kim et al., EMNLP 2025) is the field's only published real-classroom deployment, with 6,732 learners and 17.8% lower error rate than expert-authored items.

Across all of these, four limitations recur: (1) text-only output, (2) closed-teacher dependence (most use GPT-4 / DeepSeek-V3), (3) behavioural rather than psychometric difficulty proxies, (4) ad hoc evaluation harnesses with no shared benchmark.

### Theme 2 — Foundation Models for mathematical reasoning

The solver side of FM-based mathematics has matured rapidly. Chain-of-Thought prompting (Wei et al., 2022) unlocked reasoning trajectories. WizardMath, MathCoder, DeepSeekMath, and Qwen2.5-Math now exceed 80% on GSM8K and 50% on MATH. Datasets such as NuminaMath (860k competition pairs) and OpenMathInstruct-2 (14M pairs from Llama-3.1-405B) feed continued progress. This corpus is overwhelmingly text-only and overwhelmingly contaminated: GSM8K and MATH show 13-percentage-point accuracy drops on equivalent unseen-style benchmarks (GSM-Symbolic), and ~50% of 31 surveyed open-source LLMs show evidence of leakage. Strong solving is a prerequisite for trustworthy generation — a model that cannot solve reliably cannot generate solvable problems — but the solving literature does not, by itself, solve generation.

### Theme 3 — Multimodal mathematical reasoning and generation

Multimodal benchmarks (MathVista, MathVerse, GeoQA, MATH-V, We-Math) test solving on image-text problems. On the generation side, the field is markedly thinner. **COMET** (Liu et al., 2024) is the only published unified multimodal MPG framework: it uses a three-stage fine-tuning protocol mirroring Dale's *Cone of Experience* educational theory (symbolic → iconic → direct experience), unifies stem generation and problem solving, and releases the Chinese Multimodal Math dataset (CMM12K). Its limitations are substantive: Chinese-language only, closed fine-tuning, no image-grounded verification of generated diagrams, and no psychometric difficulty model. **GeoGPT4V** (Cai et al., 2024) generates geometry problems via GPT-4V but is narrow (geometry-only) and dependent on a proprietary teacher model. **MAVIS** is the strongest data engine for multimodal training but is template-based (Matplotlib) and scopes generation as data engineering rather than as inference-time problem generation. **G-LLaVA**, **Math-LLaVA**, **Geo-LLaVA** are all primarily solvers with data engines attached. Across the multimodal literature, no method provides what MathSmith provides for text: a measurable downstream-lift generator with explicit verification of diagram fidelity.

The most promising direction is **TikZ-code-as-output**: emit TikZ/Asymptote code rather than pixel images, compile deterministically, and run a back-translation check (DiagramIR) for fidelity. DeTikZify, MagicGeo (training-free), and DaTikZ (120k pairs) demonstrate this is feasible at SOTA quality. No MPG paper currently uses this pathway end-to-end.

### Theme 4 — Agentic AI and verifier-grounded generation

Agentic workflows — multi-step LLM pipelines where models autonomously plan, execute, and refine outputs — have recently been applied to instruction-data synthesis (AgentInstruct, AgenticMath, Multi-Agent Collaborative Framework for Math Problem Generation 2025). Sun et al. (2026) propose a self-evolving multi-role framework (sampler, generator, evaluator, state machine, memory) for innovative MPG with CPT → SFT → GRPO training. EQPR (Cheng et al., ACL 2025) uses MCTS over a planning tree for educational objectives. None of these methods integrates *image-grounded* verification into the agentic loop, and none pair the generator with formal-proof verification (Lean / Coq) despite Goedel-Prover-V2 and AlphaProof making this technically tractable.

### The gap

> Despite progress in FM-based mathematical reasoning and early multimodal problem generation, **no existing work provides a unified, open Foundation Model pipeline that (1) generates both text-only and image-text mathematics problems in a single framework, (2) supports controllable generation by curriculum topic and IRT-calibrated difficulty, (3) verifies generated diagrams via deterministic compilation and back-translation, and (4) closes an agentic refinement loop with verifiable image-grounded rewards.** This proposal addresses exactly that gap, drawing on the three converging traditions — psychometric AIG (Embretson, Gierl & Lai), problem-posing pedagogy (Brown & Walter, Silver), and mathematical NLP (PromptCoT, CogAtom, COMET) — that the literature reveals but rarely cross-cites.

---

## 05 · Research Questions & Objectives *(200–350 words)*

### Research questions

| RQ | Question |
|----|----------|
| **RQ1** | How effectively can Foundation Models generate mathematically valid, IRT-difficulty-calibrated, contamination-resistant text-only mathematics problems across curriculum topics, evaluated against human-authored items and via downstream solver-training utility? |
| **RQ2** | To what extent can Large Multimodal Models, with TikZ-code-as-output and image-grounded verification, generate coherent and solvable text-and-diagram mathematics problems whose diagrams are *load-bearing* (perturbing the diagram changes the correct answer)? |
| **RQ3** | How does an agentic generator–critic–refiner pipeline with verifiable text and image-grounded rewards (multimodal RLVR) improve problem quality, diversity, and pedagogical alignment compared to single-pass FM generation? |

### Supporting objectives

- **O1.** Conduct a systematic review of FM-based MPG and multimodal mathematical reasoning to formalise gaps. *(Already completed; documented in [LITERATURE_REVIEW.md](LITERATURE_REVIEW.md) and [RESEARCH.md](RESEARCH.md).)*
- **O2.** Develop and evaluate a text-only MPG pipeline with controllable generation parameters (topic, IRT difficulty band, question type) and contamination-resistant seeding, baselining against PromptCoT, CogAtom, MathSmith, ScaleQuest. *Maps to RQ1.*
- **O3.** Extend the pipeline to multimodal generation using TikZ-code-as-output, deterministic compilation, and DiagramIR back-translation for diagram fidelity verification. *Maps to RQ2.*
- **O4.** Design and evaluate an agentic generator–critic–refiner loop with multimodal RLVR using a composite reward (structural validity + solver consensus + diagram compile + diagram fidelity + IRT-band match + diversity). *Maps to RQ3.*
- **O5.** Construct and publicly release: (a) an English-language multimodal mathematics dataset, (b) the unified pipeline as open-source code, (c) a multi-dimensional generator benchmark addressing G1 from the gap analysis. *Spans all RQs.*

The RQ-to-Objective-to-Phase mapping is preserved in §06 below; reviewers can trace each methodological choice back to its motivating research question.

---

## 06 · Methodology *(700–1,000 words)*

The project executes in three technical phases that mirror the three RQs, plus a transversal evaluation programme. Each phase produces a publication-ready deliverable. Detailed training recipes — base models, hyperparameters, hardware, cost — are spelled out in [TRAINING_SLM_FOR_MPG.md §14](TRAINING_SLM_FOR_MPG.md). What follows is the methodology summary.

### Phase 1 — Text-only MPG pipeline *(addresses RQ1)*

**Base models.** Open-weight math-specialised LLMs as generators: Qwen2.5-Math-7B as the primary; Llama-3-8B and DeepSeek-Math-7B as cross-family comparators. ScaleQuest-7B is included as an open-only baseline.

**Input representation.** Specs of the form `<topic, IRT-difficulty-band, question-type, language, curriculum-outcome-id>` where topic is drawn from a curated taxonomy (algebra, geometry, statistics, calculus, combinatorics), the IRT band is a 3-PL θ ∈ {low, mid, high}, question type ∈ {open-ended, multiple-choice, word-problem, construction, proof}.

**Seeding.** PlanetMath concept–explanation pairs (contamination-resistant; following MathSmith) plus CogAtom-style atoms re-extracted from human solutions. Seed corpus is screened with a GSM-Symbolic-style probe before use.

**Training.** Three stages, mirroring [TRAINING_SLM_FOR_MPG.md §6–§8](TRAINING_SLM_FOR_MPG.md): (1) optional continued pre-training on math-specific corpora; (2) supervised fine-tuning on `<concept-list, IRT band, problem, solution>` triples — LoRA r=16, 4 epochs, LR 2e-4; (3) GRPO RLVR (TRL or verl, G=8, LR 5e-6, KL β=0.04, 800 steps) with a composite reward.

**Verifier.** SymPy answer-checking + a separate-family solver consensus (Qwen-Math generator, DeepSeek-Math verifier) to avoid circular reasoning + 13-gram overlap probe against MATH/GSM8K/NuminaMath/MAVIS to flag contamination.

**Evaluation (RQ1-specific).** §13 in [TRAINING_SLM_FOR_MPG.md](TRAINING_SLM_FOR_MPG.md): schema parse rate, solver pass rate, mean problem length distribution, lexical and embedding diversity, IRT-band match accuracy validated against a panel of 5–10 heterogeneous solvers, downstream utility (fine-tune Qwen2.5-Math-1.5B on N=1,000 generated problems and measure MATH-500/AIME delta).

### Phase 2 — Multimodal MPG pipeline *(addresses RQ2)*

**Base models.** InternVL-3.5-8B as primary; LLaVA-OneVision and Qwen2.5-VL as comparators.

**Diagram-synthesis pathway: TikZ-code-as-output.** Following the analysis in [SOTA_APPROACHES.md §4 and §7.1](SOTA_APPROACHES.md), the generator emits structured output with a `<diagram>{TikZ}</diagram>` block alongside the natural-language problem. TikZ compiles deterministically to image; DiagramIR back-translation runs an automatic fidelity check; a perturbation test (perturb the diagram, re-solve, verify the answer changes) acts as a hard reward gate against the *MathVerse trap* — diagrams that are decorative rather than load-bearing.

**Seeding.** MAVIS-Instruct (834k) with deterministic Matplotlib→TikZ translation; Geo170k for geometry; CMM12K (English-translated) as multimodal anchor.

**Training.** SFT on quintuples `<concept-list, IRT band, problem, TikZ, solution, answer>`, then multimodal GRPO with a composite reward including structural validity, text solver consensus, diagram compile success, DiagramIR fidelity, perturbation consistency, and complexity. Vision encoder frozen during LoRA adaptation.

**Evaluation (RQ2-specific).** Adds image-text coherence metrics, diagram fidelity (DiagramIR back-translation), perturbation-test consistency, and human-educator review of visual grounding quality. Downstream utility: fine-tune a LLaVA-OneVision-1B on N=1,000 generated multimodal problems and measure MathVerse / MathVista delta against a MAVIS-Instruct slice baseline.

### Phase 3 — Agentic refinement pipeline *(addresses RQ3)*

**Architecture.** A generator–critic–refiner loop where: (i) a *generator FM* (Phase-1/2 fine-tune) produces an initial problem from the spec; (ii) a *critic FM* (separate family — DeepSeek-Math for text, Qwen2.5-VL for diagrams) evaluates mathematical validity, IRT-band match, diagram fidelity, novelty against the seed corpus, and pedagogical alignment; (iii) a *refiner FM* revises the problem in response to structured critic feedback. The loop terminates when all reward components clear threshold or a budget cap is reached.

**Reward signal.** The same composite reward as Phase 2 RLVR, run as a verifier in the loop. Image-grounded reward components — diagram compile, DiagramIR fidelity, perturbation consistency — are first-class. This is the *multimodal RLVR* analogue identified as Issue 14 in [ISSUES_AND_GAPS.md §6](ISSUES_AND_GAPS.md).

**Ablations.** Single-pass vs. agentic; zero-shot vs. CoT vs. structured-feedback critic; same-family vs. cross-family critic; diversity-reward on vs. off (Distinct-3 / self-BLEU monitored over training).

**Evaluation (RQ3-specific).** Δ over single-pass baselines on every Phase-1/2 metric; refinement-step efficiency curves; mode-collapse monitoring; end-to-end cost-per-quality (USD per AIME-pp).

### Transversal evaluation programme

Across all phases, the project builds a multi-dimensional generator benchmark addressing G1 from [LITERATURE_REVIEW.md §16](LITERATURE_REVIEW.md): correctness × IRT-difficulty × novelty × pedagogical-fit × downstream-utility × cost. Human evaluation is conducted by trained mathematics educators on stratified samples for each phase. Curriculum alignment uses Bloom's revised taxonomy, supplemented by Common Core / NCEA-aligned outcome IDs to address curriculum-bound critiques (Issue 15). All evaluation code, generator outputs, and human ratings are released alongside the benchmark.

---

## 07 · Expected Contributions *(250–400 words)*

| # | Contribution | Maps to RQ | Concrete deliverable |
|---|--------------|------------|----------------------|
| **C1** | **Unified open-source FM pipeline for text-and-multimodal MPG** — the first English-language analogue of COMET, with TikZ-code-as-output and image-grounded verification absent from current methods | RQ1, RQ2 | GitHub repository, model checkpoints on Hugging Face, reproducible training configs |
| **C2** | **English-language multimodal mathematics problem dataset** — addresses the Chinese-only / geometry-only scope of CMM12K, GeoQA, MAVIS-Instruct slices | RQ2 | Annotated dataset on Hugging Face, with TikZ source, ground-truth answers, IRT calibration |
| **C3** | **Multimodal RLVR with image-grounded reward components** — the first published method to integrate diagram compile, DiagramIR fidelity, and perturbation consistency into the RL reward | RQ3 | Training code (TRL/verl extension), reward implementation, ablation tables |
| **C4** | **Multi-dimensional MPG generator benchmark** — closes G1 from the gap analysis: correctness × IRT-difficulty × novelty × pedagogical-fit × downstream-utility × cost | All | Public leaderboard, evaluation harness, human-rated reference set |
| **C5** | **IRT-calibrated difficulty control for FM-generated problems** — replaces CoT-length / atom-count proxies with psychometric calibration via AutoIRT and a heterogeneous solver panel | RQ1, RQ2, RQ3 | Difficulty calibration module, solver panel, validation against expert ratings |

### Broader impact

- **Practical.** A reproducible pipeline that EdTech platforms and ITS researchers can deploy directly, reducing educator authoring workload while preserving verifiability.
- **Research.** Cross-pollinates psychometric AIG, problem-posing pedagogy, and mathematical NLP — three traditions the field has so far developed in silos (see [LITERATURE_REVIEW.md §17.3](LITERATURE_REVIEW.md)).
- **Community.** Open-source release of pipeline, dataset, benchmark, and evaluation harness lowers the barrier for follow-on research and removes the closed-teacher dependence that constrains current MPG reproducibility.

### Publication targets

- **Year 1–2 paper (text-only MPG with IRT calibration):** ACL / EMNLP / AIED main conferences.
- **Year 2–3 paper (multimodal MPG with image-grounded verification):** NeurIPS / ICLR / EMNLP.
- **Year 3 paper (agentic multimodal RLVR + benchmark):** ACL / NeurIPS Datasets & Benchmarks track.

---

## 08 · Timeline & Work Plan *(100–200 words + table)*

The project is structured in four phases aligned with the three research questions. Phases 1 and 2 build the core text-only and multimodal pipelines and release the dataset; Phase 3 introduces the agentic extension and the benchmark; Phase 4 consolidates findings into the thesis. Each phase produces at least one peer-reviewed publication. Per the supervisor's guidance, the agentic AI component is placed in Year 3, with the foundational text-only and multimodal pipelines preceding it.

| Year | Phase | Key activities | Milestones / output |
|------|-------|----------------|----------------------|
| **Year 1** | Foundation & Text-only MPG | Systematic literature review (already drafted); seed-corpus construction (PlanetMath + CogAtom atoms); Phase-1 SFT and GRPO; IRT calibration via AutoIRT + solver panel; build evaluation harness | Literature review published or filed as TR; **first paper submission** (text-only IRT-calibrated MPG) |
| **Year 2** | Multimodal MPG pipeline | Extend pipeline to LMMs (InternVL-3.5); TikZ-code-as-output schema; DiagramIR back-translation infra; English multimodal dataset construction; multimodal SFT + GRPO; human-educator evaluation | Multimodal dataset released; **second paper submission** (multimodal MPG with TikZ verification) |
| **Year 3** | Agentic Refinement & Benchmark | Generator–critic–refiner loop; multimodal RLVR with image-grounded rewards; ablation studies; multi-dimensional benchmark construction; classroom pilot (if partner secured) | Agentic pipeline demonstrated; **third paper submission**; **benchmark released** |
| **Year 4** | Thesis & Consolidation | Cross-phase analysis; thesis writing; respond to examiner feedback; viva preparation | Project thesis submitted; final publication (extended journal version) |

---

## 09 · Limitations & Risks *(150–250 words)*

| Limitation / Risk | Mitigation strategy |
|-------------------|---------------------|
| **Multimodal data scarcity** — existing multimodal math datasets are Chinese-only (CMM12K), narrow (GeoQA), or template-based data engines (MAVIS) | This is treated as Contribution C2 — constructing a new English-language multimodal dataset is an explicit research output, not a blocker. |
| **Evaluation validity** — automatic surface metrics (BLEU, BERTScore) are weak proxies for mathematical correctness, pedagogical value, and diagram fidelity | The evaluation programme uses solver-consensus correctness, IRT-calibrated difficulty, DiagramIR back-translation, perturbation-test diagram fidelity, and human-educator review. Building this multi-dimensional harness is itself Contribution C4. |
| **Computational cost** — fine-tuning 7–8 B FMs on multimodal corpora and running RLVR is GPU-intensive | Parameter-efficient fine-tuning (LoRA, QLoRA), inference via vLLM, single H100-80GB feasibility validated by cost estimates in [TRAINING_SLM_FOR_MPG.md §12](TRAINING_SLM_FOR_MPG.md) (~$500 text, ~$1.5k visual, ~$3k unified). Use institutional HPC where available. |
| **Closed-teacher dependence** — much of the existing literature relies on GPT-4 / DeepSeek-V3, harming reproducibility | The project explicitly targets an open-only path (ScaleQuest-style QFT/QPO + open base + open verifier), aligned with G8 in the gap analysis. |
| **Diagram fidelity is hard** — image-grounded verification is an open problem; perturbation tests can produce false positives | Phase 2 begins with grounding text problems in *given* images before scaling to full image generation; the perturbation test is one of three independent fidelity signals (compile + DiagramIR + perturbation), reducing single-signal failure modes. |
| **Contamination of seed corpora** — NuminaMath is GPT-4o-distilled; MATH and GSM8K are demonstrably leaked | Seed only from PlanetMath and re-extracted atoms; run GSM-Symbolic-style probes on outputs; report variance bands as a quality signal. |

---

## 10 · References *(20–30 entries; APA 7th)*

> Full bibliography in [LITERATURE_REVIEW.md §19](LITERATURE_REVIEW.md). The list below is the proposal-ready selection.

### Anchor papers

- Liu, S., Feng, J., Yang, Z., et al. (2024). *COMET: 'Cone of experience' enhanced large multimodal model for mathematical problem generation*. Science China Information Sciences.
- [Supervisor's ACL 2025 Findings paper — citation pending].

### Mathematical Problem Generation (text-only)

- Drori, I., et al. (2022). A neural network solves, explains, and generates university math problems. *PNAS*.
- Zhao, X., Wu, W., Guan, J., & Kong, L. (2025). *PromptCoT: Synthesizing olympiad-level problems for mathematical reasoning*. ACL 2025.
- Chen, Z., et al. (2025). *CogAtom: Cognitive atom recombination for mathematical problem generation*. EMNLP 2025.
- Zhan, Y., et al. (2025). *MathSmith: RL-shaped problem synthesis from PlanetMath concepts*. AAAI 2025.
- Zhang, B. (2024). *TemplateMath / TemplateGSM: Programmatically verifiable math problems at scale*. arXiv.
- Ding, Y., et al. (2024). *ScaleQuest: A 7B math problem generator without GPT-4*. ACL 2024.
- Cheng, Y., et al. (2025). *EQPR: Educational question planning with self-reflection*. ACL 2025.
- Sun, Y., et al. (2026). *Self-evolving multi-role collaborative framework for innovative math problem generation*. arXiv.
- Kim, J., Nam, J., & Jo, G. (2025). *Computational Blueprints for Isomorphic Twins (CBIT)*. EMNLP 2025.

### Foundation Models for mathematical reasoning

- Hendrycks, D., et al. (2021). Measuring mathematical problem solving with the MATH dataset. *NeurIPS Datasets & Benchmarks*.
- Cobbe, K., et al. (2021). *Training verifiers to solve math word problems (GSM8K)*. arXiv.
- Wei, J., et al. (2022). Chain-of-thought prompting elicits reasoning in large language models. *NeurIPS*.
- Luo, H., et al. (2023). *WizardMath: Empowering mathematical reasoning for LLMs*. arXiv.

### Multimodal models, benchmarks, and diagram synthesis

- Lu, P., et al. (2023). *MathVista: Evaluating mathematical reasoning of foundation models in visual contexts*. ICLR 2024.
- Shi, W., et al. (2024). *Math-LLaVA: Bootstrapping mathematical reasoning for multimodal LLMs*. arXiv.
- Liu, H., et al. (2024). Visual instruction tuning (LLaVA). *NeurIPS*.
- Cai, S., et al. (2024). *GeoGPT4V: Geometry problem generation with GPT-4V*. arXiv.
- Belouadi, J., et al. (2024). *DeTikZify: Synthesizing graphics programs from sketches and images*. NeurIPS.
- Zhang, R., et al. (2024). *MAVIS: Mathematical visual instruction tuning with an automatic data engine*. arXiv.

### Agentic AI and verifier-grounded synthesis

- Mitra, A., et al. (2024). *AgentInstruct: Toward generative teaching with agentic flows*. arXiv.
- *AgenticMath: Enhancing LLM reasoning via agentic-based math data generation* (2025). arXiv:2510.19361.
- *Multi-agent collaborative framework for math problem generation* (2025). EDM 2025 Proceedings.
- Lin, J., et al. (2025). *Goedel-Prover-V2: Scaffolded data synthesis for theorem proving*. arXiv.

### Evaluation, contamination, and psychometrics

- Mirzadeh, I., et al. (2024). *GSM-Symbolic: Understanding the limitations of mathematical reasoning in LLMs*. arXiv.
- Ding, M., et al. (2024). *Easy2Hard-Bench: Standardized difficulty labels for profiling LLM performance and generalization*. NeurIPS 2024.
- Embretson, S. E. (2018). An analysis of automatic item generation models. *Educational Measurement: Issues and Practice*.
- Gierl, M. J., & Lai, H. (2018). Using automatic item generation to create solutions and rationales for computerized formative testing. *Applied Psychological Measurement*.

---

## Final Checklist Before Submitting

- [ ] Title mentions Foundation Models, multimodal, and mathematics problem generation
- [ ] Abstract written last; reads as a self-contained mini-proposal
- [ ] Introduction ends with explicit problem statement
- [ ] Literature review covers all four themes (MPG, FM reasoning, multimodal, agentic AI)
- [ ] COMET (Liu et al., 2024) discussed in detail with limitations
- [ ] Gap stated explicitly in one paragraph at end of literature review
- [ ] Research questions specific, scoped, non-trivial
- [ ] Every RQ maps to a methodology phase
- [ ] Methodology names specific models, datasets, hyperparameters
- [ ] Evaluation framework includes automatic + human + downstream-utility
- [ ] Contributions include pipeline, dataset, agentic framework, benchmark
- [ ] Timeline places agentic AI in Year 3 (per supervisor guidance)
- [ ] Limitations paired with specific mitigations
- [ ] References include both anchor papers + 20+ supporting works
- [ ] Word count within 3,000–5,000 (currently upper end — trim Theme 1/2 if over)
- [ ] APA 7th formatting consistent throughout
