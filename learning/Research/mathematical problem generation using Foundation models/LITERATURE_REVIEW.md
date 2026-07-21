# Mathematical Problem Generation with Foundation Models: A Literature Review

> **Focus.** This review is on the **generation of math questions** in two modalities, both first-class:
> - 📝 **Text-only** math questions
> - 🖼 **Text + image (visual)** math questions
>
> Methods that only *solve* problems are excluded; methods that solve are mentioned only when they also generate problems (AlphaGeometry, AlphaProof's training-time variations, FunSearch).
>
> **What this review pulls in as background only** (§§4 and 9): psychometric AIG, problem-posing pedagogy, code problem generation, formal theorem proving, multi-agent debate, evolutionary mathematical discovery, intelligent-tutoring-system production deployments. These contextualise text/visual MPG but are not the spine.
>
> **What this review focuses on as primary content**: text generators (PromptCoT, MathSmith, CogAtom, ScaleQuest, TemplateMath, EQPR, CBIT, Synthetic Data RL, MATH², Sun 2026, AgenticMath); visual generators and data engines (COMET, MAVIS, G-LLaVA, Math-LLaVA, Geo-LLaVA); diagram-synthesis pathways (DeTikZify, MagicGeo, DaTikZ, DiagramIR); the multimodal bases that fine-tune into generators (InternVL3.5, Qwen2.5/3-VL, LLaVA-OneVision, VisualPRM); and evaluation harnesses (EQGEVAL, MathVerse, MathVista, GSM-Symbolic, Easy2Hard-Bench, DeepMath-Creative).
>
> **§16 Research Gaps** is the load-bearing contribution: each of 11 gaps is stated as a concrete problem, evidenced, scored on impact × tractability, and connected to the next experimentable step. Top three by combined impact and tractability — all directly serving the dual-modality scope: G1 shared multi-dimensional generator benchmark, G2 IRT-calibrated difficulty, G3 NL-MPG → autoformalised Lean bridge.

---

## Table of Contents

1. Abstract
2. Introduction
3. Background and Terminology
4. Historical Foundations Across Three Communities
5. Three Eras of Foundation-Model MPG
6. Field Map and Reading Routes
7. Taxonomy of Approaches
8. Methodological Deep-Dive — The 17 Seed Papers
9. Adjacent Fields That Inform MPG
10. Industry Deployments
11. Comparative Analysis
12. Datasets, Corpora, and Benchmarks
13. Evaluation Methodology
14. Applications
15. Cross-Cutting Themes
16. **Research Gaps — Structured and Prioritised**
17. Discussion
18. Conclusion
19. References

---

## 1. Abstract

Mathematical Problem Generation (MPG) — the automated production of valid, original mathematics problems with verified answers — has crossed from a niche EdTech sub-task into load-bearing infrastructure for frontier reasoning research. By 2026 the supply of synthetic training problems is the principal fuel for Reinforcement Learning with Verifiable Rewards (RLVR), the dominant fine-tuning paradigm for mathematical reasoning after DeepSeek-R1.

This review synthesises 17 seed papers (`papers.md`, 2022–2026) together with five adjacent literatures: (a) Automated Item Generation in psychometrics, with three decades of work on cognitive-model-driven test items; (b) code problem generation; (c) formal theorem proving and autoformalisation, where AlphaProof and Goedel-Prover-V2 have produced silver/gold-medal IMO results in 2024–2025; (d) the mathematics-education tradition of problem posing (Brown & Walter, Silver); and (e) intelligent tutoring systems shipped at scale (Khanmigo, Mathia, ALEKS, ASSISTments, Squirrel AI). We trace a converging *primitive → generator → verifier → RL-shaping* pipeline, classify methods along three orthogonal axes, place the 17 seed papers under a unified taxonomy, and review the strongest empirical evidence per method.

The principal thesis: **MPG has matured methodologically but remains pre-paradigmatic in evaluation.** No shared multi-dimensional harness measures the qualities the field actually cares about (correctness × difficulty × novelty × pedagogical fit × downstream training utility × cost). This is the largest single research opportunity, and it sits at the intersection of capability research, AIG, and formal-proof generation.

We finish by formalising **eleven research gaps** (Section §16), each stated as: *problem*, *evidence it matters*, *success criteria*, *first step*, *priority*. The top three by combined impact and tractability are: (G1) shared multi-dimensional generator benchmark, (G2) calibrated difficulty via psychometric IRT/Glicko-2 instead of CoT-length proxies, (G3) the bridge from natural-language MPG to autoformalised Lean/Coq statements.

---

## 2. Introduction

### 2.1 Why MPG matters now — three converging pressures

1. **Reasoning data is the bottleneck.** Hand-curated benchmarks (MATH, 12k; GSM8K, 8.5k; AIME, 30/year; OlympiadBench, ~8k) are exhausted. NuminaMath (860k), OpenMathInstruct-2 (14M, Llama-3.1-405B-generated), and Big-Math (250k RL-verified) are all *synthetic* by 2025. The training-side question is no longer "is there enough?" but "is it hard, novel, and verifiable?"
2. **Benchmark contamination is provable.** Apple's GSM-Symbolic (ICLR 2025) showed every one of 25 SOTA models — GPT-4o, Gemini, Llama, Phi — has measurable variance across symbolic re-instantiations of GSM8K, and absolute drops on numeric perturbations. Phi/Mistral families lose up to 13 pp on equivalent unseen-style benchmarks; Qwen-1.8B perfectly predicts 5-grams on hundreds of GSM8K examples. New problems must come from somewhere uncontaminated.
3. **Personalisation needs scale.** Squirrel AI Learning generated 111,704 unique exercise pathways for 112,718 students (≈0.99 ratio) — the personalisation demand is per-student, per-session. Human authoring cannot meet this.

### 2.2 A working definition

> **Mathematical Problem Generation (MPG).** Given a specification (concepts, difficulty, type, seed, or task definition) and optionally a target answer or solution, output a new problem `Q` paired with a verifiable answer `A` and (typically) a solution `S`. The problem must be (i) mathematically valid, (ii) novel relative to the specification, (iii) controllable along at least difficulty and topic, and (iv) verifiable by some reproducible mechanism.

Five extensions in the seed list:

- *Isomorphic* (CBIT) — same structure, different surface;
- *Competence-aligned* (ItemForge, EQPR) — Bloom level + curricular fit;
- *Innovative / Creative* (Sun 2026 IMPG, DeepMath-Creative as evaluator) — novel structure;
- *Multimodal* (COMET) — text plus diagram/figure;
- *Domain-specialised* (OptMATH, Bridging Domain Gap) — optimisation modelling, equation discovery.

### 2.3 Scope and method

We focus on *foundation-model-based MPG from 2022 onward*, with a five-section excursus into adjacent fields (§9). Pure problem-solving, classical equation solving, and symbolic-only systems are out of scope unless they inform a generator pipeline.

Primary sources: 17 seed papers (paper-level fetch where available). Additional ~60 sources from targeted searches across surveys, dataset papers, AIG psychometric literature, theorem-proving literature, industry deployment material, and contamination studies.

### 2.4 Organisation

§§3–6 set up background, history, and field-map. §§7–8 are the technical core for the seed papers. §9 broadens to five adjacent fields. §10 surveys industry. §§11–14 cover comparison, data, evaluation, applications. §15 names cross-cutting themes. **§16 formalises research gaps.** §§17–19 close.

---

## 3. Background and Terminology

### 3.1 Foundation models

Almost every method here uses one of: GPT-4 / GPT-4o / o-series (closed, used as generator or judge), Llama / Qwen / DeepSeek (open base), or specialised math-tuned variants (Llemma, Qwen-Math, DeepSeek-Math, MetaMath). Five papers (ItemForge, ScaleQuest, MathSmith, Sun 2026, EQPR) explicitly study cost or independence from frontier closed models.

### 3.2 RLVR — Reinforcement Learning with Verifiable Rewards

Programmatic answer-checking is used as a reward signal in PPO/GRPO RL. Post-DeepSeek-R1 (early 2025), this is the default math fine-tuning paradigm. Three of the seed papers (MathSmith, Synthetic Data RL, Sun 2026) use RLVR. A 2025 finding — that random rewards still recover ~21.4% of the gain on MATH-500 (RLVR Implicitly Incentivizes Correct Reasoning) — means reward design must be defended carefully when scaling synthetic data.

### 3.3 Process Reward Models (PRMs)

Where RLVR scores only the final answer, **PRMs score each step**. Math-Shepherd (2023) defines step quality as the empirical probability of reaching the correct final answer from that step. R-PRM, FG-PRM, and the OpenAI-style step-level supervision provide finer-grained reward signals. PRMs are increasingly used as **secondary verifiers** for synthetic data (Big-Math, OpenR1-Math-220k).

### 3.4 CoT and its proxies

Generators frequently use CoT length as a proxy for cognitive complexity (MathSmith) or majority voting on solver CoT outputs as verification (CBIT, EQPR, Synthetic Data RL). This conflates "model finds problem hard" with "problem is hard" — a recurring confound.

### 3.5 Cognitive taxonomies

- **Anderson–Krathwohl revised Bloom** — used by ItemForge.
- **Dale's Cone of Experience** — used by COMET (symbolic → iconic → direct).
- **Polya's heuristics** — implicit in problem-posing literature.
- **Krutetskii's mathematical abilities** — referenced in EQPR's "core ability" dimension.

### 3.6 Verifier strength hierarchy

| Verifier | Cost | Trust | Examples |
|----------|------|-------|----------|
| Programmatic | low | highest | TemplateMath, CBIT, OptMATH, FunSearch, Goedel-Prover (Lean) |
| Round-trip (forward-model) | medium | high | OptMATH, Synthetic Data RL |
| Solver-consensus (majority vote) | medium | medium | EQPR, MathSmith, CBIT, Math-Shepherd |
| LLM judge with rejection sampling | high | medium | PromptCoT, AgenticMath |
| Step-level PRM | high | medium-high | Math-Shepherd, R-PRM, OpenAI process supervision |
| Human SME | very high | high | ItemForge, MathWiz, Niyarepola |

### 3.7 Glossary

AIG (Automated Item Generation), CoT (Chain-of-Thought), GRPO (Group Relative Policy Optimization), IMPG (Isomorphic / Innovative Math Problem Generation), IQC (Iterative Question Composing), IRT (Item Response Theory), ITS (Intelligent Tutoring Systems), LMM (Large Multimodal Model), MCTS (Monte Carlo Tree Search), MPG (Mathematical Problem Generation), MWP (Math Word Problem), ORM (Outcome Reward Model), PRM (Process Reward Model), QFT/QPO (Question Fine-Tuning / Preference Optimization), RAG (Retrieval-Augmented Generation), RLVR (RL with Verifiable Rewards), TDG (Template-based Data Generation), WIN ("What if not?" — Brown & Walter problem-posing strategy).

---

## 4. Historical Foundations Across Three Communities

MPG sits at a triple intersection that is rarely acknowledged in any single paper. The three traditions:

### 4.1 Psychometric Automated Item Generation (AIG) — 1980s onwards

The *psychometric* tradition of AIG started in **Bejar (1990s)** and matured in **Embretson (2018, *Journal of Educational Measurement*) on AIG for mathematics achievement items**, **Gierl & Lai (2018, *Applied Psychological Measurement*) on solutions and rationales**, and Gierl, Lai, & Tanygin's *Advanced Methods in Automatic Item Generation* (2020).

The Gierl–Lai three-step framework:

1. SMEs identify content for item generation.
2. SMEs build a **cognitive model** — knowledge, skills, abilities required for a class of problems.
3. The cognitive model is rendered as a **template** (parameter slots and constraints), which generates instances.

Two findings travel directly into the LLM era:

- **AIG items are psychometrically equivalent to expert items.** Multiple studies (medical, dental, mathematics) show comparable Rasch fit and discrimination.
- **AIG cognitive models are *re-usable*.** One model produces dozens-to-hundreds of items, transforming cost economics.

CBIT, ItemForge, and EQPR are direct heirs of this tradition; the cognitive-model concept reappears in PromptCoT's *concepts* and in CogAtom's *atoms*. The LLM has displaced the human SME for content extraction, but the methodological skeleton is unchanged.

### 4.2 Mathematics-education problem posing — 1980s onwards

The *education* tradition begins with Brown & Walter's *The Art of Problem Posing* (1983) and Silver (1994, *For the Learning of Mathematics*). Two ideas have travelled:

- **The "What If Not?" (WIN) strategy** — systematically vary attributes of a given problem to generate new problems. This is the pre-LLM intellectual ancestor of CBIT's *isomorphic variation*.
- **Silver's category A/B taxonomy** — pose problems directly from a situation (A) vs. pose further problems from existing problems (B). Almost every MPG paper falls in one of these two cells.

Until ~2020, the field was almost entirely about *human* problem posing — for teacher preparation and student mathematical maturity. The shift to *machine* problem posing happened when seq2seq models matured (Niyarepola 2022 is the seed paper that completes this transition).

### 4.3 Mathematical NLP — 2018 onwards

The *NLP* tradition of MPG tracks:

- **Rule-based MWP generation** (pre-2018) — high correctness, low diversity.
- **Seq2seq generation** — Wu et al. (2018) topic-expression co-attention with RL; Liu et al. (2020) commonsense knowledge graph + equations; Liyanage & Ranathunga (2020) GPT-2 fine-tuning; Niyarepola et al. (INLG 2022) mBART/mT5 multilingual.
- **Foundation-model era** — TemplateMath, MetaMath, WizardMath, OpenMathInstruct, NuminaMath, ScaleQuest, PromptCoT, CogAtom, MathSmith, CBIT.

The three traditions converge in the seed list. PromptCoT/CogAtom/MathSmith are AIG cognitive models implemented with foundation models. CBIT is WIN automated. EQPR/ItemForge are AIG cognitive models that explicitly cite Bloom's taxonomy. **The conceptual primitives are not new; the implementation substrate is.**

---

## 5. Three Eras of Foundation-Model MPG

### Era A — Instruction-tuning bootstrapping (2023–2024)

Generation = mutate or rephrase a seed problem from MATH/GSM8K. Representative methods: **Self-Instruct**, **Evol-Instruct / WizardMath**, **MetaMath / MetaMathQA**, **MMIQC**, **OpenMathInstruct-1/2**, **NuminaMath**, **MathFusion**, **DART-Math**, **Magpie** (alignment-data analogue). Fully GPT-4-dependent for the largest corpora; programmatic verification rare.

### Era B — Atom/concept-driven synthesis (2024–2025)

Generation = build problems from primitives. Representative methods: **TemplateMath / TemplateGSM** (parameterised meta-templates), **PromptCoT** (concept→rationale→problem), **CogAtom** (atom graph + random walk + transfer operators), **MathSmith** (PlanetMath concept-explanation pairs + GRPO), **AI-Assisted Generation of Difficult Math Questions / MATH²** (Shah et al. 2024) which extracts core skills from MATH and forces *pairs* of unrelated skills into one problem.

The contamination angle becomes explicit: MathSmith and CogAtom seed from corpora outside the public benchmarks; MATH² intentionally combines skills out-of-distribution.

### Era C — Agentic, RL-driven, and educational-aligned (2025–2026)

Generation = multi-agent or RL-shaped, often with explicit alignment to either reasoning depth or educational objectives. Representative methods: **Synthetic Data RL** (task definition only), **AgenticMath** (multi-agent rephrasing), **Sun 2026** (sampler/generator/evaluator/state-machine/memory), **EQPR** (MCTS plan-evaluate-optimise), **CBIT** (production-deployed isomorphic generator program), **Big-Math** (RL-curated 250k), **OpenR1-Math-220k** (R1-distilled reasoning traces), **Multi-agent debate** (Debate4MATH, A-HMAD).

Two new ideas mature here: (i) the **generator and the verifier co-evolve** (Sun 2026's apprentice distillation; CBIT's meta-program); (ii) **task definition is the only required input** (Synthetic Data RL).

---

## 6. Field Map and Reading Routes

```
                   ┌── EDUCATION ──────────── CBIT, ItemForge, MathWiz, EQPR,
                   │                          Niyarepola, Sun 2026,
                   │                          Khanmigo, Mathia, ALEKS, Squirrel AI
PROBLEM GENERATION │
   (foundation     ├── CAPABILITY ─────────── PromptCoT, CogAtom, MathSmith,
    models)        │                          ScaleQuest, TemplateMath,
                   │                          Synthetic Data RL, MATH², Big-Math
                   │
                   ├── DOMAIN-SCIENTIFIC ──── OptMATH, Bridging Domain Gap,
                   │                          Li et al. (position), AlphaEvolve
                   │
                   ├── FORMAL / PROOF ──────── AlphaProof, AlphaGeometry,
                   │                          Goedel-Prover, ProofNet,
                   │                          LeanDojo, FunSearch
                   │
                   ├── MULTIMODAL ─────────── COMET
                   │
                   └── EVALUATION ─────────── DeepMath-Creative, MATH²,
                                              GSM-Symbolic, Easy2Hard-Bench,
                                              EQGEVAL, MathArena, MathEval
```

Reading routes:
- **For training frontier solvers**: §§7.1, 8 (PromptCoT/CogAtom/MathSmith/ScaleQuest), §9.6 (Big-Math, OpenR1-Math), §12.
- **For EdTech deployment**: §§7.5, 8 (CBIT/ItemForge/MathWiz/EQPR), §10 (industry), §16 gaps G7, G8.
- **For domain-scientific MPG**: §7.2, §9.5 (FunSearch, AlphaEvolve).
- **For formal-proof generation**: §9.3 (AlphaProof/Goedel-Prover/ProofNet), §16 gap G3.
- **For evaluation methodology**: §13, §16 gaps G1, G2, G4, G6.

---

## 7. Taxonomy of Approaches

Three orthogonal axes.

### 7.1 Primary axis — synthesis primitive

| Primitive | Definition | Seed/external example |
|-----------|-----------|-----------------------|
| Existing problem | Rephrase/mutate a seed | MetaMath, MMIQC, AgenticMath, DART-Math |
| Concept + rationale | Forward construction with explicit reasoning rationale | **PromptCoT**, *MathSmith* |
| Cognitive atom graph | Recombine fundamental reasoning units | **CogAtom** |
| Concept–explanation pair | Sample concept + textbook explanation, build from scratch | **MathSmith** |
| Parameterised template | LLM authors a generator program; instances are sampled | **TemplateMath**, **CBIT** |
| Mathematical formulation | Start from MF/equation; back-translate to NL | **OptMATH**, **Bridging Domain Gap** |
| Task definition only | One-line task spec, retrieve docs, generate Q–A | **Synthetic Data RL**, *Magpie analogue* |
| Solver model itself | Bootstrap a generator from a problem-solver | **ScaleQuest** |
| Educational objective | Concept × Bloom × context | **ItemForge**, **EQPR** |
| Multimodal stem | Image + text stem | **COMET** |
| Cross-lingual seed | Parallel-translated MWPs | **Niyarepola** |
| Multi-role consensus | Sampler / generator / evaluator agents converge | **Sun 2026**, *EQPR*, *AgenticMath* |
| Skill pair / OOD combination | Force two unrelated skills into one problem | **MATH²** (Shah et al.) |
| Subgoal extraction | Mine failing subgoals, convert to easier theorems | **Goedel-Prover** (formal-proof) |
| Program search | Evolutionary code generation with verifier | **FunSearch**, **AlphaEvolve** |

### 7.2 Secondary axis — training/optimisation paradigm

| Paradigm | Examples |
|----------|----------|
| Pure prompting (no training) | MathWiz, ItemForge |
| Supervised fine-tuning of a problem-generator | PromptCoT, CogAtom, COMET, ScaleQuest (QFT) |
| Preference optimisation (DPO/RLHF on generation) | ScaleQuest (QPO), Magpie pipeline |
| GRPO/PPO RL with verifier reward | MathSmith, Synthetic Data RL, Sun 2026 |
| Multi-stage curriculum (CPT → SFT → RL) | Sun 2026, COMET, Goedel-Prover-V2 |
| Algorithm-level planning (MCTS) | EQPR |
| Bidirectional with rejection sampling | OptMATH |
| Evolutionary / program search | FunSearch, AlphaEvolve |
| Multi-agent debate | Debate4MATH, A-HMAD, AgenticMath |

### 7.3 Tertiary axis — deployment target

| Target | Quality bar | Examples |
|--------|------------|---------|
| Training data for solvers | Verifiable; difficulty-matched; diverse | PromptCoT, CogAtom, MathSmith, ScaleQuest, TemplateMath, OptMATH, Synthetic Data RL, Sun 2026, MATH², Big-Math |
| Classroom / e-assessment | Pedagogically aligned; expert-correct; consistent | CBIT, ItemForge, MathWiz, Niyarepola, EQPR, Khanmigo, Mathia, ALEKS, Squirrel AI |
| Hybrid | All of the above | Sun 2026, COMET |
| Evaluation harness | Discriminates current capability | DeepMath-Creative, MATH², GSM-Symbolic, Easy2Hard-Bench, EQGEVAL |
| Position / vision | n/a | Li et al. |

---

## 8. Methodological Deep-Dive — The 17 Seed Papers

This section keeps the deep technical summaries from the previous version. (Adjacent-field methods are §9.)

### 8.1 PromptCoT (Zhao et al., ACL 2025)

Casts rationale generation as variational inference. Optimal rationale satisfies `q*(z|c,x) ∝ p(x|z,c)·p(z|c)` — must be both natural given concepts and useful for problem generation. Pipeline: concept extraction → rationale generation → MLE fine-tune on `<concept, rationale, problem>` triples → rejection sampling using a dual evaluator.

**Numbers.** PromptCoT-Qwen-7B 84.0% on MATH-500 (vs. NuminaMath 81.8%). PromptCoT-DS-7B 60.0% on AIME-2024 (vs. DS-R1-Distill-Qwen-7B baseline 43.3%). Ablation on AIME: full 26.7%, no rationale 10.0% (-16.7 pp), no optimality conditions 16.7% (-10 pp), no rejection sampling 20.0% (-6.7 pp).

### 8.2 CogAtom (Chen et al., EMNLP 2025)

Cognitive Association Graph `G=(V,E,ω)` with log-transformed edge weights `ω_ij = log(1+n_ij)` and supernode pruning (`deg > μ+2σ`). Diversity-promoting random walk: `score(v) = ω/(deg(v)+ε)^α`. Three Cognitive Transfer Operators iteratively refine to chains of length K=10: bridge replacement, counterfactual perturbation, path extension.

**Pipeline.** 9,403 seed problems → 44,117 atoms (after embed+cluster). Random walk + operators → atom chain → frontier-LLM synthesis → problem.

**Numbers.** Qwen2.5-Math-7B + 100K problems: MATH-500 83.0%, AIME-2024 5/30. Scaling to 1.6M: 33% AIME-2024. With DeepSeek-R1-Distill-Qwen-7B: 90.8% MATH-500, 10/30 AIME-2024. Cross-domain physics +9.3%.

### 8.3 MathSmith (Zhan et al., AAAI 2025)

11,000 PlanetMath concept–explanation pairs (no GSM8K/MATH overlap). Cold-start SFT on 8,000 GPT-4o samples (Qwen3-8B + LoRA r=16, 5 epochs). GRPO RL with composite reward:

`r_total = r_struct + r_complexity + r_consistency`

- `r_struct`: format check + exactly 5 reasoning steps.
- `r_complexity`: token-length of teacher CoT (normalised by max).
- `r_consistency`: 1 iff majority answer exists across K samples.

Nine difficulty soft-constraints in the prompt.

**Numbers (Qwen3-8B, long-CoT).** AIME-2024 76.7% (PromptCoT 73.3%); AIME-2025 70.0% (PromptCoT 63.3%); OlympiadBench 68.8%. +9.8% to +18.1% relative on hard benchmarks.

### 8.4 TemplateMath / TemplateGSM (Zhang, ICLR 2025 DATA-FM Workshop)

GPT-4 authors *meta-templates* — Python-like generator programs with parameter ranges and programmatic answers. TemplateGSM = 7M GSM-style problems with verifiable solutions. Substrate for RLVR.

### 8.5 CBIT — Computational Blueprints for Isomorphic Twins (Kim et al., EMNLP 2025)

Defines IMPG with structural-equivalence and conceptual-correctness constraints:
- `E(Q_s⊕S_s) ≠ E(Q_i⊕S_i)`, `|E(·)|` and NL structure preserved
- `R(E(Q_s⊕S_s)) = R(E(Q_i⊕S_i))` — quantitative relationships preserved

Two-stage decomposition: meta-level **generator program** (LLM authors), then **template-based selective variation** (deterministic instantiation). Metrics: MPSR (mean per-problem success rate), CPS (USD cost per success), Success@15.

**Production deployment.** 6,732 learners over 5 months, 32,131 problems, 186,870 interactions. Error rate **0.187%** (CBIT) vs. **0.227%** (human-authored), 17.8% relative reduction. MPSR 93%/89%/83% at K=10/30/100. Cost $0.71 per 1,000 at K=100 (42× cheaper than AIC-Batch baseline).

### 8.6 OptMATH (Lu et al., ICML 2025)

`Seed MF → PD with controllable complexity → NL via back-translation → forward-modelling rejection sampling`. Accepted pairs train models 0.5B–32B. Rejected pairs become a new harder benchmark with longer NL than NL4OPT/MAMO.

### 8.7 Bridging the Domain Gap (Ying et al., 2025)

RL fine-tuning of a Data2Eqn foundation model with reward = numerical fitness on downstream data. Direct policy optimisation; no SFT.

### 8.8 ScaleQuest (Ding et al., ACL 2024)

Convert a *solver* model into a *generator*. Two stages: Question Fine-Tuning (QFT) on `solution → problem`, then Question Preference Optimisation (QPO, DPO-like). 1M problem–solution pairs from a 7B model. GSM8K 91.7%, MATH 72.0%. Beats Self-Instruct (85.1%), TarGen (89.1%), SynthLLM (90.1%) on GSM8K.

### 8.9 Synthetic Data RL (Guo et al., 2025)

Task definition + retrieved documents → Q-A pairs → difficulty adaptation by LLM rewriter (harder for solved, easier for unsolved) → pass-rate selection (top M with non-zero but limited solvability) → GRPO RL. On Qwen-2.5-7B: GSM8K +29.2 pp absolute (91.7% vs. instruction-tuned 88.8%); MATH 72.0%; MedQA 64.5%; CQA-law 92.4%; CFA-finance 73.2%.

### 8.10 Sun 2026 self-evolving multi-role framework

Roles: sampler / generator / evaluator / state-machine / memory. DAPS (Data-driven Association-Guided Path Sampling). Improved difficulty model. CPT → SFT → GRPO. Apprentice distillation transfers evaluator capability to a smaller model. HSM3K-CN dataset of high-quality Chinese high-school problems.

### 8.11 EQPR (Cheng et al., ACL 2025)

MCTS where states = candidate questions and actions = improvement operations. EduMath: 16k problems annotated on 5 dimensions (concept, core quality, core ability, Bloom, context) at 95.2% accuracy. EQGEVAL: solvability + pass rate + win rate.

**Numbers (DeepSeek-V3).** EduMath-CQ: WR 46.23% (DEAR 41.81%), PR 43.11% (REACT 38.91%), solvability 91.73%. EduMath-SQ: PR 91.50%. Human evaluation (100 samples): WR 36.67%, clarity 1.93/2.0.

### 8.12 ItemForge (Meissner et al., Frontiers in Education 2024)

GPT-3.5 + GPT-4, RAG over course materials, multi-agent + CoT prompting. 240 items, three SME mathematicians. Strong concept and Bloom alignment; sample-solution errors flagged as verifier weakness.

### 8.13 MathWiz (Ariyarathne et al., 2025)

Minimal teacher input (count + grade + type). Systematic ablation over LLM × prompt × diversity × HF. Honest negative finding: difficulty calibration to grade is weak.

### 8.14 Niyarepola et al. (INLG 2022)

mBART/mT5 multilingual MWP generation in Sinhala / Tamil / English. Effect size: pretraining-language data > fine-tuning size > seed length.

### 8.15 COMET (Liu et al., Sci China Info Sci 2024)

Three-stage fine-tuning aligning with Dale's *Cone of Experience*: symbolic → iconic → direct. Single LMM does generation + solving. CMM12K: 4 problem types × 12,000 samples (first sizeable Chinese multimodal corpus).

### 8.16 DeepMath-Creative (DeepMath team, 2025)

179 constructive problems (50% algebra, 15% topology, 35% analysis; 60% undergraduate / 40% master's; 40% formal-proof / 60% counterexample). O3 Mini ≈ 70% on basic undergrad; collapses on harder. Authors interpret: "recombination of memorised patterns rather than authentic creative insight."

### 8.17 Optimisation → Evolutionary Agentic Workflows (Li et al., 2025) — position

Argues optimisation problem-solving can become an autonomous evolutionary agent over four nested spaces (problem ↔ formulation ↔ algorithm ↔ hyperparameters). Cloud scheduling and ADMM case studies.

---

## 9. Adjacent Fields That Inform MPG

This is where the literature broadens beyond `papers.md`.

### 9.1 Psychometric Automated Item Generation (AIG)

A literature with thirty years of cumulative validity evidence.

**Foundational works.** Bejar (1990s) on "isomorphic items" for quantitative reasoning; Embretson (2018, *Journal of Educational Measurement*) on AIG efficiency for mathematics achievement; Gierl & Lai (2018, *Applied Psychological Measurement*) extending AIG to solutions and rationales; Gierl, Lai, & Tanygin (2020) *Advanced Methods in Automatic Item Generation*. Newer LLM-aware work: AI-GENIE (network-integrated evaluation, 2024); AI-Assisted Exam Variant Generation (Education Sciences 2025, MDPI).

**What AIG knows that MPG often re-discovers.**

- **Cognitive models predate concept extraction.** PromptCoT's "concepts" are AIG cognitive-model elements re-implemented with an LLM extractor.
- **Item-Response-Theory calibration is mature.** AutoIRT, IRT, Rasch, Glicko-2 have decades of psychometric validity work. **No seed-list paper uses any of these.**
- **AIG validity studies report Rasch fit, discrimination indices, DIF (differential item functioning).** None of these appear in MPG capability-research evaluations.

**What MPG offers AIG.** LLMs can extract cognitive models, produce natural-language items at much lower SME cost, and handle higher Bloom levels (analyse / evaluate / create) where templates fail.

### 9.2 Code Problem Generation

A parallel and more methodologically mature field.

**Benchmarks.** HumanEval, MBPP (entry-level); APPS, CodeContests (competitive); HumanEval+ (80× test-case scale); EvalPlus; CodeARC.

**Generation methods.** **MapCoder** (multi-agent retrieval + planning + coding + debugging for competitive programming, ACL 2024); **Genetic-Instruct** (NVIDIA, ACL Industry 2025) — evolutionary instruction synthesis for code; **AlphaCodium** test-anchored solution refinement; **RLEF** (Reinforcement Learning from Execution Feedback) — Llama 3.1 70B reaches 37.5% on CodeContests test set vs. 29% prior SOTA.

**Three lessons travel back to MPG.**

1. **Execution = perfect verifier.** Code's `execute(solution) == expected` is the cleanest verifier in any AI domain. MPG approaches that come closest — programmatic CBIT, round-trip OptMATH — work because they are *quasi-executable*.
2. **Test-suite hardness matters.** HumanEval+ multiplied test cases by 80×. Math problems often have only one verification test (the answer); multiple test cases (counterexamples, edge cases, alternative valid forms) are absent.
3. **Multi-agent + planning helps competitive programming**. The MPG analogues (AgenticMath, A-HMAD, Sun 2026) follow similar architectures.

### 9.3 Formal Theorem Proving and Autoformalisation

The most mathematically rigorous adjacent field.

**Major artefacts.**

- **Mathlib + LeanDojo** — 122k+ theorems in Lean 4 mathlib; LeanDojo Benchmark 4 has 122,517 theorems, 259,580 tactics, 167,779 premises.
- **ProofNet** — 371 undergraduate-level Lean 3 examples with NL theorem statements.
- **miniF2F** — 244 high-school competition problems formalised in Lean 4.
- **PROOFWALA** — multilingual Lean + Coq dataset; multilingual proof-step prediction model.

**Major systems.**

- **DeepSeek-Prover-V1/V2** — autoformalisation pipeline + RL fine-tuning.
- **Goedel-Prover-V2** (Aug 2025): 88.1% MiniF2F at pass@32; 90.4% with self-correction. Three innovations: scaffolded data synthesis (mining failing subgoals via Lean's `extract_goal`), verifier-guided self-correction, model averaging.
- **AlphaProof** (DeepMind, Nature Feb 2025): RL-based formal reasoning. Solved 4/6 IMO 2024 problems including the hardest (P6, solved by only 5 humans), in 28/42 points (silver medal). Trained on millions of problems with the training loop active during competition.
- **AlphaGeometry 2**: companion system. Solved P4 of IMO 2024.
- **NaturalProver** (NeurIPS 2022): grounded proof generation conditioning on retrieved theorems + definitions.

**The bridge to MPG is structural.** A natural-language MPG generator that *also* outputs an autoformalised Lean statement would inherit Lean's verifier strength. Goedel-Prover-V2's *scaffolded data synthesis* (mining easier subgoals from failed proofs to expand training data) is fundamentally a *problem-generation* pattern, not a proof-generation pattern. **The two communities are converging mechanically without yet sharing literature.**

### 9.4 Multi-Agent Debate (MAD)

A structural pattern reused in multiple seed papers (Sun 2026, EQPR, AgenticMath).

**Foundational.** Du et al. (ICML 2024) *Improving Factuality and Reasoning through Multiagent Debate* — multiple LLM instances propose and debate, achieving consensus. **Debate4MATH** (ACL Findings 2025): step-level debate. **A-HMAD** (Adaptive Heterogeneous MAD, KSU CIS 2025): 4–6% accuracy gain, >30% factual error reduction; agents have distinct roles.

**Critical limitation (Free-MAD 2025; ICLR Blog 2025).** MAD does not consistently outperform single-agent strategies under matched compute. Consensus is not theoretically guaranteed.

**For MPG specifically.** The strongest MAD-style result is CBIT's *meta-program* approach — but this is more accurately described as *agent specialisation* (program author + executor) than debate. EQPR's MCTS is debate-adjacent at the action level. The frontier question: does MAD help generation at all, or only verification?

### 9.5 Evolutionary Mathematical Discovery

An emerging cluster.

- **FunSearch** (Nature Dec 2023, DeepMind): LLM proposes Python functions, evaluator rejects bad ones, evolutionary population search. Discovered new constructions for the cap-set problem (extremal combinatorics) and improved bin-packing heuristics. Substrate for novel mathematics.
- **AlphaEvolve** (DeepMind, May 2025): evolves entire codebases via Gemini Flash + Pro ensemble; substantial extension of FunSearch.
- **LLM4EO**, **GenDLN**, **LLM-assisted crossover** — LLM as mutation/crossover operator inside genetic algorithms.

**Connection to MPG.** Evolutionary methods are the strongest evidence that LLMs can produce *mathematically novel* output (with a cap-set construction beating prior best). For MPG, the analogue would be evolving *problems* under a verifier reward — a path none of the seed-list papers fully realise.

### 9.6 Reasoning Dataset Distillation and Curated RL Corpora

The 2025 explosion of post-DeepSeek-R1 datasets:

- **OpenR1-Math-220k** — Hugging Face, distilled from R1 on a new NuminaMath version.
- **Mixture-of-Thoughts** — 350k verified reasoning traces (math + code + science).
- **Big-Math-RL-Verified** (SynthLabs, Feb 2025) — 250k+ problems with three desiderata (uniquely verifiable, open-ended, closed-form). Includes Big-Math-Reformulated: 47k MCQ → open-ended reformulations.
- **Light-R1-SFT Data** — second-stage SFT data for math reasoning training.
- **OpenMathInstruct-2** (Toshniwal et al., NVIDIA 2024) — 14M (≈600k unique), Llama-3.1-405B-generated, +15.9 pp MATH on Llama-3.1-8B. Commercially permissive.

These corpora are downstream consumers of MPG; they are also a moving target — every six months the "best open math RL dataset" turns over.

---

## 10. Industry Deployments

A field-level reality check: what is actually shipping.

### 10.1 Khanmigo (Khan Academy, 2023–)

**Architecture.** GPT-4 Turbo (then GPT-4o) wrapped in tutor-style prompts containing student proficiency data and pedagogical instructions. **Did not initially generate problems**; works with Khan Academy's existing exercise library.

**Math-specific engineering.**

- Built a **deterministic calculator** to bypass LLM numerical errors.
- Forces the model to *enumerate possible solution paths* the student could take, so it can follow whichever path the student chooses. This is a problem-posing-adjacent behaviour: *given a problem, generate the space of valid approaches*.

**Lesson for MPG.** Khanmigo's pivot from "LLM does math" to "LLM is a tutor over a hand-curated bank" is an **endorsement of CBIT-style template-driven generation**. Khan Academy's problem library is hand-authored.

### 10.2 Mathia (Carnegie Learning)

Adaptive ITS for middle/high school mathematics. Predates the LLM era; combines cognitive-tutor models with adaptive sequencing. Recent integrations of LLM-generated explanations sit on top of a fixed problem inventory. **Problem inventory remains hand-authored.**

### 10.3 ALEKS (McGraw Hill)

Knowledge-Space Theory under the hood. Problem generation is template-based with parameter randomisation — close in spirit to TemplateGSM, but engineered decades earlier. **Heavy mature deployment with no LLM in the generation step as of 2025.**

### 10.4 ASSISTments (WPI / non-profit)

Decades of research data on student interactions. **Hand-authored items**; LLMs are entering for hint generation and explanation, not item generation.

### 10.5 Squirrel AI Learning

Deepest AIG/personalisation deployment in scale.

- 30,000 fine-grained knowledge components from 300 base components (junior-high mathematics).
- 10,000+ middle-school maths "knowledge points" linked into a graph; each point has videos, examples, practice problems.
- 111,704 unique exercise pathways for 112,718 students in a recent challenge — ~one-to-one personalisation.

**Architecture.** Adaptive sequencing over a *human-authored* problem bank with knowledge-component metadata. The problems themselves are not LLM-generated.

### 10.6 Duolingo Math

Gamified, adaptive math practice; problem inventory hand-authored; LLMs used for adaptivity, not item generation.

### 10.7 The pattern

**No major shipping EdTech math product (>1M MAU) generates its problems with an LLM as of late 2025.** CBIT's research-prototype deployment to 6,732 learners is the leading edge of LLM-generated items in production. The industry has cleanly separated: LLMs do *tutoring* (interaction), templates do *items* (inventory).

This is a strong negative-result signal for MPG research that ignores production feasibility. Three lessons:

1. **Programmatic verification is non-negotiable for production.** ItemForge's flagged sample-solution errors would be unacceptable in a shipping product.
2. **A controllable inventory beats a maximally-novel inventory.** Squirrel AI runs 99.1% personalisation with hand-authored items + clever sequencing.
3. **Cost matters.** CBIT's $0.71 per 1000 problems at K=100 is the kind of number production cares about.

---

## 11. Comparative Analysis

### 11.1 Method-by-method

| Method | Primitive | Verifier | Difficulty control | Trains generator? | Strongest evidence |
|--------|-----------|----------|--------------------|-------------------|--------------------|
| PromptCoT | concept + rationale | LLM judge + RS | Concept difficulty | ✅ MLE + RS | MATH-500 84.0%, AIME-2024 60.0% |
| CogAtom | atom graph + walk | Implicit (solver) | Atom-chain length | ❌ | MATH-500 90.8% (DS-R1-Distill), 33% AIME with 1.6M data |
| MathSmith | PlanetMath C-E pair | RL + consistency | 9 soft constraints + RL | ✅ SFT + GRPO | AIME-2024 76.7%, AIME-2025 70.0% |
| TemplateMath | meta-template | Programmatic | Template parameters | n/a | 7M GSM-style, RLVR substrate |
| CBIT | meta-program | Programmatic | Source-controlled | n/a | 0.187% production error vs 0.227% experts |
| OptMATH | MF → PD → NL | Round-trip + RS | Complexity scaling | ✅ | NL4OPT/MAMO/IndustryOR |
| Synthetic Data RL | task def + docs | Pass rate + GRPO | Adaptive | ✅ GRPO | GSM8K +29.2 pp |
| ScaleQuest | solver model | DPO preference | Implicit | ✅ QFT+QPO | GSM8K 91.7% (no GPT-4) |
| EQPR | educational objective | Solver consensus | Multi-dim | ❌ MCTS | EduMath WR 46.2% |
| ItemForge | concept × Bloom | Human SME | Bloom level | ❌ | 240-item study |
| Sun 2026 | DAPS-sampled paths | Multi-role + RL | Fine-grained model | ✅ CPT+SFT+GRPO | HSM3K-CN |
| COMET | multimodal stem | Within-LMM | 3-stage curriculum | ✅ 3-stage SFT | CMM12K |
| MathWiz | grade × type | Human + auto | Grade level (weak) | ❌ | Elementary MWPs |
| Niyarepola | parallel seeds | Tutor review | Implicit | ✅ mBART/mT5 | Sinhala/Tamil/English |
| DeepMath-Creative | n/a (eval) | Human grading | n/a | n/a | O3 Mini 70% ceiling |
| Bridging Domain Gap | foundation model | Numerical fitness | n/a | ✅ RL fine-tune | Data2Eqn |
| MATH² (adj.) | OOD skill pair | LLM judge | Skill pair | ❌ | Lower model scores than MATH |
| Goedel-Prover-V2 (adj.) | subgoal extraction | Lean | Stage curriculum | ✅ multi-stage | MiniF2F 88.1%/90.4% |
| AlphaProof (adj.) | self-generated variations | Lean | Train-time generation | ✅ RL | IMO 2024 silver, 28/42 |
| FunSearch (adj.) | program | Programmatic | Iteration depth | ❌ | Cap-set new construction |

### 11.2 Empirical trajectory on AIME-2024 downstream

When fine-tuning a Qwen-7B-class base (long-CoT) on the listed corpora:

| Corpus | AIME-2024 | Notes |
|--------|-----------|-------|
| NuminaMath | 43.3% | Era A |
| PromptCoT | 60.0% | Era B (DS-7B) |
| MathSmith | 76.7% | Era B/C (Qwen3-8B, long-CoT) |
| CogAtom (1.6M) | 33% | Qwen2.5-Math-7B; different base |

The trajectory is unambiguous: forward primitive recombination (B/C) > rephrasing-bootstrapping (A) on hard benchmarks.

### 11.3 Production deployment ranking

Strongest first: CBIT (6,732 learners, 17.8% lower error than experts). Then ItemForge (240 expert-reviewed items, no learner data). Then EQPR/MathWiz/Niyarepola (research-only). Then capability-research methods (no education deployment).

---

## 12. Datasets, Corpora, and Benchmarks

### 12.1 Synthesised training corpora (seed list)

| Corpus | Size | Source | Verification |
|--------|------|--------|--------------|
| TemplateGSM | 7M | GPT-4 meta-templates | Programmatic |
| HSM3K-CN | n/a | Sun 2026 | Multi-role |
| EduMath | 16k | Cheng et al. | 95.2% annotation |
| CMM12K | 12k | COMET | Mixed |
| OptMATH (training) | n/a | Bidirectional | Round-trip |
| MathSmith output | n/a | PlanetMath + RL | RL + consistency |
| CogAtom output | scales to 1.6M | Atom recombination | LLM synthesis |

### 12.2 Adjacent corpora (essential context)

| Corpus | Size | Generator | Notable |
|--------|------|-----------|---------|
| **OpenMathInstruct-2** | 14M (≈600k unique) | Llama-3.1-405B | +15.9 pp MATH on Llama-3.1-8B; commercial-permissive |
| **NuminaMath** | 860k | GPT-4o-derived | Largest competition-math; restrictive licence |
| **MetaMathQA** | ~395k | GPT-4 question bootstrapping | Standard baseline |
| **MMIQC** | mixed | IQC + RS | Beats MetaMathQA |
| **DART-Math** | difficulty-aware | DA-rejection tuning | Strong on hard |
| **AgenticMath** | recent | Multi-agent rephrasing | Era C exemplar |
| **MathFusion** | recent | Instruction fusion | Synergistic combos |
| **WizardMath** | bootstrapped | Evol-Instruct | Pre-2024 staple |
| **Big-Math-RL-Verified** | 250k+ | Curated for RL | Three desiderata; +47k MCQ→open-ended |
| **OpenR1-Math-220k** | 220k | R1-distilled | Reasoning traces over NuminaMath |
| **Mixture-of-Thoughts** | 350k | Multi-domain distill | Math + code + science |
| **MATH²** (Shah et al.) | small | OOD skill pairs | Demonstrated harder than MATH |

### 12.3 Capability benchmarks

| Benchmark | Domain | Size | Purpose |
|-----------|--------|------|---------|
| **GSM8K** | Grade-school MWP | 8.5K | Easy capability |
| **MATH / MATH-500** | Competition | 12K / 500 | Mid difficulty |
| **AIME-2024 / 2025** | Olympiad-level high school | 30/yr | Hard capability |
| **OlympiadBench** | Olympiad | ~8K | Hard capability |
| **MGSM** | Multilingual GSM | 250 × 10 langs | Multilingual capability |
| **NL4OPT, MAMO, IndustryOR** | Optimisation modelling | varies | Domain |
| **miniF2F** | Lean 4 formalisation | 244 | Bridge to autoformalisation |
| **ProofNet** | Lean undergrad | 371 | Autoformalisation |
| **LeanDojo Benchmark 4** | Lean mathlib4 | 122k+ theorems | Theorem proving |
| **HumanEval / HumanEval+** | Code | 164 / 164 (80× tests) | Code capability |
| **APPS, CodeContests** | Competitive code | thousands | Hard code |
| **DeepMath-Creative** | Construction | 179 | Creativity ceiling |
| **MATH²** | OOD skill pair | small | Difficulty stress test |
| **GSM-Symbolic** | Symbolic GSM8K variants | parametric | Contamination-resistant |
| **Easy2Hard-Bench** | IRT/Glicko-2 calibrated | 6 datasets | Difficulty calibration |
| **EQGEVAL** (in EQPR) | Educational alignment | n/a | Generation eval |
| **MathEval** | Multi-dataset aggregator | 22 datasets | Comprehensive |
| **MathArena** | Live olympiad arena | n/a | Live tracking |

### 12.4 Contamination evidence consolidated

- Phi/Mistral families: up to **13 pp** drop on equivalent unseen-style benchmarks (Zhang et al., NeurIPS 2024).
- Qwen-1.8B: perfect 5-grams on 223 GSM8K *training* examples, 67 MATH training, **25 perfect predictions on the MATH test split**.
- ~50% of 31 surveyed open-source LLMs show training-data leakage on math benchmarks.
- **GSM-Symbolic** (Apple, ICLR 2025): variance across symbolic re-instantiations of every one of 25 SOTA models; absolute drops on numeric perturbations.

This is *the* reason MathSmith seeds from PlanetMath, CogAtom recombines atoms re-extracted from solutions, and MATH² uses OOD skill pairs.

---

## 13. Evaluation Methodology

The largest open methodological gap. We catalogue what is in active use:

### 13.1 Correctness criteria

| Mechanism | Coverage | Examples |
|-----------|----------|----------|
| Programmatic | answer-match | TemplateMath, CBIT, OptMATH |
| Round-trip | NL ↔ formal/MF | OptMATH, Synthetic Data RL |
| Solver consensus | majority across CoT samples | EQPR, MathSmith, CBIT |
| LLM judge + rejection | LLM grades correctness | PromptCoT, AgenticMath |
| Step-level PRM | step-by-step | Math-Shepherd, R-PRM |
| Formal verification | machine-checked proof | AlphaProof, Goedel-Prover, FunSearch |
| Human SME | gold | ItemForge, MathWiz |

### 13.2 Difficulty criteria

| Proxy | Strength | Examples |
|-------|----------|----------|
| Atom count / chain length | structural | CogAtom |
| CoT-length | behavioural | MathSmith |
| Pass-rate band | empirical | Synthetic Data RL |
| 9 soft strategies | heuristic | MathSmith |
| External difficulty model | learned | Sun 2026 |
| Bloom level | pedagogic | ItemForge, EQPR |
| **IRT / Glicko-2** | **psychometric** | **Easy2Hard-Bench (only)** |
| Skill-pair OOD | combinatorial | MATH² |

### 13.3 Diversity / novelty

| Method | Examples |
|--------|----------|
| Random walk on atom graph | CogAtom |
| Counterfactual perturbation | CogAtom |
| Difficulty soft-constraints | MathSmith |
| Multi-role rephrasing | Sun 2026, AgenticMath |
| OOD skill pair | MATH² |
| Self-BLEU / Distinct-N / BERTScore | Generic LLM literature |
| Embedding-based novelty retrieval | LLM novelty literature (semantic similarity) |

**No seed paper uses semantic-novelty retrieval against public corpora to score generated problems.** This is a clear missing measurement.

### 13.4 Pedagogical alignment

- Anderson–Krathwohl Bloom — ItemForge.
- Five educational dimensions — EQPR/EduMath.
- Cone of Experience — COMET.

### 13.5 Downstream training utility

The most-cited test: fine-tune a solver on synthesised data, evaluate on GSM8K/MATH/AIME/OlympiadBench. Used by PromptCoT, CogAtom, MathSmith, ScaleQuest, OptMATH, TemplateMath, Synthetic Data RL, Sun 2026, MATH², Big-Math.

### 13.6 Real-world deployment

Only **CBIT** reports actual classroom outcomes at scale. Niyarepola has tutor-edit-ease but no learner-side data. ItemForge has SME audit only.

### 13.7 Cost / accessibility

- CBIT: $0.71 / 1,000 problems at K=100.
- ScaleQuest: 7B open generator; no GPT-4.
- Synthetic Data RL: 500 initial samples sufficient; +100 demos add only +0.4 pp.

### 13.8 The harness gap

The closest community benchmark *for generators* is **EQGEVAL** in EQPR — three dimensions on EduMath. There is no shared, multi-dimensional generation harness combining correctness × calibrated-difficulty × novelty × pedagogical-fit × downstream-utility × cost.

---

## 14. Applications

### 14.1 Capability training

PromptCoT, CogAtom, MathSmith, ScaleQuest, TemplateMath, OptMATH, Synthetic Data RL, Sun 2026, MATH², Big-Math feed RLVR. The current frontier is **scale × difficulty × contamination-free**.

### 14.2 Education

CBIT (deployed), ItemForge, MathWiz, EQPR, COMET, Niyarepola. Industry runs on hand-authored item banks adapted by ITS — Squirrel AI, Mathia, ALEKS, Khanmigo, ASSISTments. The bridge from research MPG to production is **CBIT-style programmatic verification**.

### 14.3 Domain-scientific

OptMATH (optimisation modelling), Bridging Domain Gap (equation discovery), AlphaEvolve and FunSearch (combinatorial discovery). Round-trip verification is natural in these domains.

### 14.4 Self-improving frontier models

Synthetic Data RL is the canonical demonstration: task spec → synthetic data → RLVR → +29.2 pp absolute. The template is being adopted broadly across reasoning domains.

### 14.5 Creativity benchmarking

DeepMath-Creative, MATH². These are *evaluators*, not generators; they discriminate generators that recombine well from those that genuinely construct.

### 14.6 Formal mathematics

AlphaProof's IMO 2024 silver medal and Goedel-Prover-V2's MiniF2F 90.4% are evidence that *formal* MPG (subgoal extraction) is now competitive with hand-curated formal datasets.

---

## 15. Cross-Cutting Themes

1. **Forward vs. backward generation.** Forward (PromptCoT, CogAtom, MathSmith, TemplateMath) — high novelty, hard verification. Backward (OptMATH, AgenticMath rephrasing) — easy verification, limited novelty. Modern systems combine: forward primary, backward verifier.
2. **Verifier strength dictates corpus value.** Programmatic > round-trip > solver-consensus > LLM-judge > human-only. CBIT's deployment success owes more to its programmatic generator-program than to the LLM.
3. **Difficulty calibration is unsolved.** No seed paper uses IRT / Glicko-2 / Rasch — only Easy2Hard-Bench (adjacent) does.
4. **Innovation vs. recombination.** DeepMath-Creative shows even O3 Mini collapses on construction. Sun 2026 alone defines an *innovative* IMPG task; CogAtom claims diversity but should be re-tested under DeepMath-Creative.
5. **Open vs. closed teacher dependence.** ScaleQuest and Sun 2026 distillation are the cleanest open-only pipelines. Most others depend on GPT-4 / Llama-3.1-405B / DeepSeek-V3.
6. **The shrinking gap between research and EdTech.** Sun 2026 and COMET sit on the boundary; CBIT is the cleanest production crossover.
7. **MAD's unclear value-add.** Multi-Agent Debate has not consistently outperformed matched single-agent strategies; whether it helps *generation* (vs verification) is an open question.
8. **Production wants templates, not novelty.** No major EdTech ships LLM-generated items at scale; they ship templates + adaptivity. CBIT is the leading-edge research prototype that could change this.
9. **Formal mathematics is converging mechanically.** Goedel-Prover-V2's scaffolded-data-synthesis is structurally a problem-generation pattern.
10. **PRMs are quietly becoming the second verifier.** Step-level reward models (Math-Shepherd, R-PRM) are increasingly used to score synthetic data, on top of answer-match.

---

## 16. Research Gaps — Structured and Prioritised

This section is the load-bearing contribution. Each gap is stated as a problem, evidenced, given a success criterion, scored, and connected to a first experimental step. **Priority** combines impact (how much does this unblock?) and tractability (can it be done with current tools?).

> **Scoring scheme.** Impact / Tractability each in {Low, Medium, High}. Priority = combined.

### **G1. Shared multi-dimensional generator benchmark** (P: HIGH × HIGH = ★★★)

- **Problem.** No community benchmark scores generators on the qualities the field cares about: *correctness × calibrated-difficulty × novelty × pedagogical-fit × downstream-utility × cost*. Each paper rolls its own evaluator.
- **Evidence.** EQGEVAL covers 3 dimensions but is education-only. Capability papers report only "downstream MATH/AIME score after fine-tuning". Diversity is reported ad hoc. Cost is mostly absent.
- **Success criteria.** A public benchmark with at least these six dimensions, scored on at least three difficulty bands, with a public leaderboard for at least 10 generators (template, concept-driven, atom-driven, multi-agent, RL).
- **First step.** Extend EQGEVAL with: (i) downstream-training pseudo-utility (fine-tune a small Qwen on N=1000 generated problems; measure MATH-500 delta); (ii) IRT-calibrated difficulty using crowd solver pass rates; (iii) embedding-distance novelty against MATH/GSM8K/NuminaMath; (iv) USD/1000 problems.
- **Why now.** Easy2Hard-Bench provides the IRT scaffold. Embedding-novelty tooling (semantic similarity for novelty) is mature. The downstream-utility loop is already standard.

### **G2. Calibrated difficulty via IRT/Glicko-2 instead of CoT-length proxies** (P: HIGH × MEDIUM = ★★★)

- **Problem.** Difficulty in MPG is currently atom-count, CoT-length, pass-rate band, or "9 soft strategies". None of these are validated psychometrically.
- **Evidence.** AIG psychometric literature (Embretson 2018, Gierl & Lai 2018) calibrates with Rasch / IRT. Easy2Hard-Bench IRT estimates align better with humans than GPT-4 difficulty ranking. Apple's GSM-Symbolic shows numeric perturbations alter difficulty in unmeasured ways.
- **Success criteria.** A generator pipeline that conditions on a *target IRT difficulty band* (3-PL θ ∈ [low, mid, high]) and produces problems whose empirical difficulty matches within 0.5 logits, validated on a panel of solvers spanning capability range.
- **First step.** Apply AutoIRT on top of MathSmith / CogAtom / PromptCoT outputs using a panel of 5–10 open solvers; learn the difficulty mapping; use it as an RL reward.
- **Tractability caveat.** Requires solver panel that is heterogeneous (different sizes, families) — non-trivial but doable.

### **G3. The bridge from natural-language MPG to autoformalised Lean/Coq statements** (P: HIGH × MEDIUM = ★★★)

- **Problem.** NL-MPG (PromptCoT, CogAtom, MathSmith) and formal MPG (Goedel-Prover, AlphaProof, ProofNet) live in different communities. A pipeline that produces both an NL problem *and* its Lean 4 statement would inherit Lean's perfect verifier.
- **Evidence.** Goedel-Prover-V2's *scaffolded data synthesis* mines failing subgoals (a problem-generation pattern). AlphaProof self-generates competition variants during training. miniF2F (244 problems) is too small as a benchmark; LeanDojo Benchmark 4 (122k+ theorems) is too large for evaluation. Neither side leverages the other's literature.
- **Success criteria.** A pipeline that, given a concept set, outputs (i) NL problem, (ii) NL solution, (iii) Lean 4 theorem statement, (iv) Lean 4 proof. Verified end-to-end. Achieves ≥ 50% Lean-verified rate.
- **First step.** Take PromptCoT or CogAtom outputs, autoformalise the *theorem statement only* (not the full proof) using a model trained on PROOFWALA + ProofNet; evaluate Lean's `extract_goal` on the result. Iterate.
- **Why now.** AlphaProof and Goedel-Prover-V2 raised the formal ceiling; the autoformalisation step (NL → formal statement) is independently studied.

### **G4. Contamination-resistant evaluation harness for MPG itself** (P: HIGH × HIGH = ★★★)

- **Problem.** When a generator's quality is validated by training a solver and measuring AIME/MATH, both sides risk contamination. GSM-Symbolic showed contamination is detectable across all 25 SOTA models; the same applies to evaluation of MPG.
- **Evidence.** Phi/Mistral families lose 13 pp on equivalent benchmarks; Qwen-1.8B perfect 5-grams on hundreds of GSM8K examples; ~50% of 31 surveyed open-source LLMs show evidence of leakage.
- **Success criteria.** A held-out evaluation track for generators using contamination-resistant testing — symbolic re-instantiations (à la GSM-Symbolic) of generator outputs *before* training. Standard reporting: post-training delta on the symbolic re-instantiation, not the base.
- **First step.** Apply GSM-Symbolic-style symbolic abstraction to generator outputs from PromptCoT, CogAtom, MathSmith, OpenMathInstruct-2; measure variance across instantiations; report the variance band as a quality signal.

### **G5. Authentic mathematical creativity beyond recombination** (P: HIGH × LOW = ★★)

- **Problem.** DeepMath-Creative shows even O3 Mini ≈ 70% on basic constructive problems and collapses on harder ones. No MPG paper produces problems requiring construction of novel mathematical objects (counterexamples, conjectures, new structures).
- **Evidence.** DeepMath-Creative authors interpret current performance as "recombination of memorised patterns." FunSearch produced a novel cap-set construction — but it is a *solver*, not a generator. Mining Math Conjectures from LLMs (2024) shows pruning approaches.
- **Success criteria.** Generated problems that score on DeepMath-Creative-style human evaluation comparable to expert-authored construction problems (e.g., > 60% expert-judged "novel and non-trivial").
- **First step.** Use FunSearch-style evolutionary loop with a *creativity reward* (low embedding-similarity to known problems combined with non-trivial solver pass rate). Apply to algebraic / combinatorial generation. The cap-set example demonstrates feasibility for mathematical *content*; transferring to *problems* needs a creativity-reward design.
- **Tractability caveat.** Open-ended problem with no tight evaluation criterion. Currently low.

### **G6. Cross-curricular pedagogical alignment beyond Bloom + Chinese/CN** (P: MEDIUM × MEDIUM = ★★)

- **Problem.** Pedagogical-aligned MPG (ItemForge, EQPR, Sun 2026) is largely Chinese curriculum or generic Bloom. Other educational frameworks (US Common Core, UK A-level / GCSE, IB Diploma, French Bac, German Abitur, Indian CBSE) have specific learning-outcome structures that no MPG framework targets.
- **Evidence.** Squirrel AI's 30,000 fine-grained knowledge components for Chinese junior-high vs. US Common Core's distinct hierarchy. EQPR's EduMath is Chinese-curriculum. ItemForge is German higher-ed.
- **Success criteria.** A generator that, given a Common-Core (or A-level / IB / Bac) learning-outcome ID, produces problems aligned to that outcome at ≥ 85% expert-rated alignment.
- **First step.** Build a Common-Core-annotated EduMath equivalent at scale; train a generator with outcome-ID conditioning.

### **G7. Real-classroom learner-outcome evidence at scale** (P: HIGH × LOW = ★★)

- **Problem.** Only CBIT reports learner-side outcomes. Almost every other MPG paper claims pedagogical value without measuring learning.
- **Evidence.** CBIT: 6,732 learners, 17.8% lower error rate than experts; this is the only number in the seed list that reflects what students actually learn.
- **Success criteria.** Three independent A/B-style classroom studies with ≥ 1,000 learners, comparing LLM-generated problems vs. expert items on a learning outcome. Replication on an open dataset.
- **First step.** Partner with an open ITS (ASSISTments has academic data-sharing) to deploy a CBIT-style generator; measure mastery rate, retention, and engagement.
- **Tractability caveat.** Slow; depends on partner cycles. Low tractability for a single research lab.

### **G8. Open-source independence from frontier closed teachers** (P: MEDIUM × HIGH = ★★)

- **Problem.** Most pipelines depend on GPT-4 / Llama-3.1-405B / DeepSeek-V3 as a teacher. Reproducibility decays as teacher models change.
- **Evidence.** OpenMathInstruct-2 used Llama-3.1-405B; NuminaMath used GPT-4o. ScaleQuest stands out as a 7B-only generator. Sun 2026's apprentice distillation is partial open-only.
- **Success criteria.** A frontier-quality MPG corpus (matching MathSmith's AIME-2024 76.7% downstream) generated entirely by ≤ 7B open models, with the full generation logic publishable.
- **First step.** Combine ScaleQuest's QFT/QPO with CogAtom's atom recombination using an open 7B model (Qwen-Math-7B); compare downstream AIME against MathSmith's GPT-4o-cold-start.

### **G9. Multimodal and multilingual MPG at scale** (P: MEDIUM × MEDIUM = ★★)

- **Problem.** Multimodal MPG: only COMET (Chinese, 12k). Multilingual MPG: only Niyarepola (Sinhala/Tamil/English, small). MGSM (250 × 10 langs) is solver-side only.
- **Evidence.** Geometry, combinatorics with diagrams, applied-physics MWPs need multimodal. Indic / Arabic / African languages, plus regional curricula, need multilingual coverage.
- **Success criteria.** A multimodal MPG benchmark covering ≥ 4 problem types × ≥ 5 languages; a multilingual MPG dataset spanning ≥ 8 languages with parallel ground truth.
- **First step.** Extend CMM12K to English + Spanish + Hindi; add geometry diagrams; benchmark COMET, GPT-4o, and a Qwen-VL fine-tune.

### **G10. Process-reward-model verifier for generated problems** (P: MEDIUM × HIGH = ★★)

- **Problem.** Generated problems are typically validated only by the *answer* (Math-Shepherd's outcome reward). PRMs (R-PRM, Math-Shepherd-PRM-7B) score every step but are used on solver outputs, not generator outputs.
- **Evidence.** PRMs report >40% improvement on step-level error identification (Math-Shepherd). Goedel-Prover-V2's verifier-guided self-correction is a PRM analogue.
- **Success criteria.** A PRM trained to score generated *problems* (not solutions) for "well-formedness", "uniqueness of solution", "adversarial reasoning trap absent". Validated on a held-out set of expert-annotated problems.
- **First step.** Annotate ~5k generated problems for these three properties; train a small PRM; use as a rejection filter on generator outputs.

### **G11. Cost / scaling laws for MPG** (P: MEDIUM × MEDIUM = ★★)

- **Problem.** No paper studies the relationship between *USD spent generating* and *downstream improvement*. CBIT reports cost per problem; nobody reports cost per AIME-pp.
- **Evidence.** CBIT: $0.71/1k at K=100. OpenMathInstruct-2: 14M problems, no cost disclosed. ScaleQuest: cheap by construction.
- **Success criteria.** A scaling law: $X spent generating → ΔY% AIME / MATH improvement, with confidence intervals. Replicated across two generator families.
- **First step.** Re-run PromptCoT and CogAtom with budget controls (1k / 10k / 100k / 1M problems); plot AIME/MATH delta vs. cumulative USD.

---

## 17. Discussion

### 17.1 The maturity asymmetry

MPG is methodologically mature but evaluation-immature. Methods (forward, backward, multi-agent, RL, planning) are sophisticated; benchmarks for *generators* are sparse and balkanised. EQGEVAL is the closest community benchmark and it covers only education.

### 17.2 The production reality check

No major EdTech ships LLM-generated math items at scale. Squirrel AI, ALEKS, Carnegie Learning, and Khan Academy run on hand-authored item banks with adaptivity layered on top. CBIT's research-prototype deployment is the leading edge. **This means MPG research that ignores programmatic verification will not transfer to production.**

### 17.3 The three converging traditions

Psychometric AIG (Gierl, Lai, Embretson), education problem posing (Brown & Walter, Silver), and mathematical NLP (PromptCoT, CogAtom) are converging. The convergence has been mostly silent — papers from one tradition rarely cite the others. A field-defining survey that explicitly reconciles the three would be high-impact.

### 17.4 The next paradigm

If RLVR is the 2024–2025 paradigm, the 2026–2027 paradigm appears to be **self-improving multi-stage agentic generation with adaptive psychometric difficulty and built-in autoformalisation**. Sun 2026's apprentice distillation, Synthetic Data RL's pass-rate curriculum, CogAtom's graph-walk diversity, Goedel-Prover-V2's scaffolded synthesis, and Easy2Hard-Bench's IRT calibration each contribute a piece. No paper integrates them.

### 17.5 The gap that gates everything

**G1 (shared multi-dimensional generator benchmark) gates progress on G2, G4, G5, G7, G8, G11.** Without standardised evaluation, comparing methods is futile and most "improvements" are unfalsifiable. This is the single most leveraged research investment.

---

## 18. Conclusion

Mathematical problem generation has crossed from EdTech sub-task to load-bearing infrastructure for both frontier reasoning research and adaptive education. The 17 seed papers in `papers.md`, set against the surrounding ecosystem of AIG psychometrics, problem-posing pedagogy, code generation, theorem proving, multi-agent debate, evolutionary mathematical discovery, and reasoning-dataset distillation, reveal a field with sophisticated methods but immature evaluation. Eleven research gaps — led by a shared multi-dimensional generator benchmark, IRT-calibrated difficulty, and the bridge to autoformalisation — define the next two years of work. The most empirically grounded result so far (CBIT's 17.8% lower error than experts in production deployment) points at the path: programmatic generator programs, validated in real classrooms, with verification as a first-class concern.

---

## 19. References

> Seed papers tagged **[seed]**. Adjacent works cited in §9–§10 and §16 grounded in §§3–4 are listed by topic.

### 19.1 Seed papers (the 17 in `papers.md`)

- **[seed]** Zhao, X., Wu, W., Guan, J., Kong, L. (2025). *PromptCoT: Synthesizing Olympiad-level Problems for Mathematical Reasoning.* ACL 2025. [arXiv 2503.02324](https://arxiv.org/abs/2503.02324) · [GitHub](https://github.com/zhaoxlpku/PromptCoT)
- **[seed]** Ying, W. et al. (2025). *Bridging the Domain Gap in Equation Distillation with Reinforcement Feedback.* arXiv. [Semantic Scholar](https://api.semanticscholar.org/CorpusId:278782774)
- **[seed]** Kim, J., Nam, J., Jo, G. (2025). *Computational Blueprints (CBIT).* EMNLP 2025. [arXiv 2511.07932](https://arxiv.org/abs/2511.07932)
- **[seed]** Sun, Y. et al. (2026). *Self-Evolving Multi-Role Collaborative Framework for Innovative Math Problem Generation.* arXiv.
- **[seed]** Lu, H. et al. (2025). *OptMATH.* ICML 2025. [arXiv 2502.11102](https://arxiv.org/abs/2502.11102)
- **[seed]** Guo, Y. et al. (2025). *Synthetic Data RL: Task Definition Is All You Need.* [arXiv 2505.17063](https://arxiv.org/abs/2505.17063) · [GitHub](https://github.com/gydpku/Data_Synthesis_RL)
- **[seed]** Li, W. et al. (2025). *Optimization → Evolutionary Agentic Workflows.* arXiv.
- **[seed]** Zhang, Y. (2024). *TemplateMath / TemplateGSM.* ICLR 2025 DATA-FM Workshop. [arXiv 2411.18104](https://arxiv.org/abs/2411.18104) · [GitHub](https://github.com/iiis-ai/TemplateMath)
- **[seed]** Zhan, S. et al. (2025). *MathSmith.* AAAI 2025. [arXiv 2508.05592](https://arxiv.org/html/2508.05592v1)
- **[seed]** Meissner, R. et al. (2024). *ItemForge.* Frontiers in Education. [Frontiers article](https://www.frontiersin.org/journals/education/articles/10.3389/feduc.2024.1427502/full)
- **[seed]** Chen, X. et al. (2025). *DeepMath-Creative.* [arXiv 2505.08744](https://arxiv.org/abs/2505.08744)
- **[seed]** Ariyarathne, N. et al. (2025). *MathWiz: Elementary MWP Generation.* arXiv.
- **[seed]** Liu, S. et al. (2024). *COMET.* Sci China Info Sci. [arXiv 2407.11315](https://arxiv.org/abs/2407.11315)
- **[seed]** Chen, Z. et al. (2025). *CogAtom.* EMNLP 2025. [arXiv 2509.17318](https://arxiv.org/abs/2509.17318)
- **[seed]** Cheng, C. et al. (2025). *EQPR.* ACL 2025. [arXiv 2506.00963](https://arxiv.org/abs/2506.00963)
- **[seed]** Ding, Y. et al. (2024). *ScaleQuest.* ACL 2024.
- **[seed]** Niyarepola, K. et al. (2022). *Math Word Problem Generation with Multilingual Language Models.* INLG 2022. [PDF](https://www.aclanthology.org/2022.inlg-main.12.pdf)

### 19.2 Surveys

- *A Survey on Large Language Models for Mathematical Reasoning.* [arXiv 2506.08446](https://arxiv.org/abs/2506.08446)
- *A Survey on Mathematical Reasoning and Optimization with Large Language Models.* [arXiv 2503.17726](https://arxiv.org/abs/2503.17726)
- *Mathematical Language Models: A Survey.* [ACM CSur 10.1145/3773985](https://dl.acm.org/doi/10.1145/3773985)
- *Multi-Step Reasoning with Large Language Models, a Survey.* [DOI 10.1145/3774896](https://dl.acm.org/doi/10.1145/3774896)
- *The Gap of Semantic Parsing — Survey on Automatic MWP Solvers.* [IEEE Xplore](https://ieeexplore.ieee.org/document/8703135/)

### 19.3 Adjacent — synthetic-data corpora

- Toshniwal, S. et al. *OpenMathInstruct-1.* [arXiv 2402.10176](https://arxiv.org/abs/2402.10176)
- Toshniwal, S. et al. *OpenMathInstruct-2.* [arXiv 2410.01560](https://arxiv.org/pdf/2410.01560)
- *NuminaMath dataset.* [PKU PDF](http://faculty.bicmr.pku.edu.cn/~dongbin/Publications/numina_dataset.pdf)
- Yu, L. et al. *MetaMath.* ICLR 2024. [GitHub](https://github.com/meta-math/MetaMath)
- Luo, H. et al. *WizardMath.* [OpenReview](https://openreview.net/pdf?id=mMPMHWOdOy)
- *MMIQC.* [arXiv 2401.09003](https://arxiv.org/html/2401.09003)
- *DART-Math.* [PDF](https://tongyx361.github.io/assets/dart-math/paper-dart-math.pdf)
- *MathFusion.* [arXiv 2503.16212](https://arxiv.org/pdf/2503.16212)
- *AgenticMath.* [arXiv 2510.19361](https://arxiv.org/abs/2510.19361)
- *Big-Math-RL-Verified.* [arXiv 2502.17387](https://arxiv.org/abs/2502.17387) · [HuggingFace](https://huggingface.co/datasets/SynthLabsAI/Big-Math-RL-Verified)
- *OpenR1-Math-220k.* [HuggingFace blog](https://huggingface.co/blog/open-r1/update-2)
- *Magpie.* [arXiv 2406.08464](https://arxiv.org/abs/2406.08464) · ICLR 2025.
- Shah, V. et al. *AI-Assisted Generation of Difficult Math Questions (MATH²).* [arXiv 2407.21009](https://arxiv.org/abs/2407.21009)

### 19.4 Adjacent — RLVR and PRMs

- *RLVR Implicitly Incentivizes Correct Reasoning.* [arXiv 2506.14245](https://arxiv.org/abs/2506.14245)
- *Math-Shepherd.* [arXiv 2312.08935](https://arxiv.org/pdf/2312.08935)
- *The Lessons of Developing PRMs in Mathematical Reasoning.* [arXiv 2501.07301](https://arxiv.org/abs/2501.07301)
- *R-PRM: Reasoning-Driven Process Reward Modeling.* [arXiv 2503.21295](https://arxiv.org/abs/2503.21295)
- *FG-PRM: Fine-Grained Hallucination Detection in Math Reasoning.* [arXiv 2410.06304](https://arxiv.org/html/2410.06304)
- *Awesome RLVR.* [GitHub](https://github.com/opendilab/awesome-RLVR)

### 19.5 Adjacent — psychometric AIG

- Embretson, S. (2018). *Automatic Item Generation: A More Efficient Process for Developing Mathematics Achievement Items?* J Educational Measurement. [Wiley](https://onlinelibrary.wiley.com/doi/10.1111/jedm.12166)
- Gierl, M. J. & Lai, H. (2018). *Using Automatic Item Generation to Create Solutions and Rationales for Computerized Formative Testing.* Applied Psych Measurement. [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5978592/)
- Gierl, M. J., Lai, H., Tanygin, V. (2020). *Advanced Methods in Automatic Item Generation.*
- *AutoIRT.* [arXiv 2409.08823](https://arxiv.org/html/2409.08823v1)
- Bejar, I. I. *Generating Items During Testing: Psychometric Issues and Models.* [Springer Psychometrika](https://link.springer.com/article/10.1007/BF02294564)
- *AI-Assisted Exam Variant Generation.* [MDPI Education Sciences 2025](https://www.mdpi.com/2227-7102/15/8/1029)
- *AI-GENIE: Automatic Item Generation and Validation.* ResearchGate 2024.

### 19.6 Adjacent — problem posing in mathematics education

- Brown, S. & Walter, M. (1983/2005). *The Art of Problem Posing.*
- Silver, E. A. (1994). *On Mathematical Problem Posing.* For the Learning of Mathematics.
- Kilpatrick, J. (1987). *Problem Formulating: Where Do Good Problems Come From?*
- Cai, J., Hwang, S. (2018). *Learning to Teach Through Mathematical Problem Posing.* [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0883035518318093)
- Silver, E. A. & Li, Y. (2025). *Cross-National Perspectives on Mathematical Problem Posing.* SAGE.

### 19.7 Adjacent — code problem generation

- Chen et al. *HumanEval.* OpenAI Codex paper.
- Austin et al. *MBPP.*
- Hendrycks et al. *APPS.*
- *EvalPlus / HumanEval+.* NeurIPS 2023.
- *MapCoder.* [ACL 2024](https://aclanthology.org/2024.acl-long.269.pdf)
- *Genetic-Instruct.* [ACL 2025 Industry](https://aclanthology.org/2025.acl-industry.16.pdf)
- *RLEF.*

### 19.8 Adjacent — theorem proving, autoformalisation, formal mathematics

- *DeepSeek-Prover.* [arXiv 2405.14333](https://arxiv.org/pdf/2405.14333)
- *DeepSeek-Prover-V2.*
- *PROOFWALA.* [arXiv 2502.04671](https://arxiv.org/pdf/2502.04671)
- *Goedel-Prover-V2.* [arXiv 2508.03613](https://arxiv.org/pdf/2508.03613) · [GitHub](https://github.com/Goedel-LM/Goedel-Prover-V2)
- *AlphaProof + AlphaGeometry 2 — Olympiad-level formal mathematical reasoning with RL.* [Nature s41586-025-09833-y](https://www.nature.com/articles/s41586-025-09833-y) · [DeepMind blog](https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level/)
- *NaturalProver.* [arXiv 2205.12910](https://arxiv.org/abs/2205.12910)
- *ProofNet.* [arXiv 2302.12433](https://ar5iv.labs.arxiv.org/html/2302.12433)
- *LeanDojo.* [Project](https://leandojo.org/leandojo.html) · [GitHub](https://github.com/lean-dojo/LeanDojo)
- *miniF2F-test.*
- *FormaRL: Enhancing Autoformalization with no Labeled Data.* [OpenReview](https://openreview.net/pdf?id=Z2El1U94bq)
- *Theorem Prover as a Judge for Synthetic Data Generation.* [arXiv 2502.13137](https://arxiv.org/html/2502.13137)

### 19.9 Adjacent — evolutionary mathematical discovery

- *FunSearch — Mathematical discoveries from program search with LLMs.* [Nature](https://www.nature.com/articles/s41586-023-06924-6) · [GitHub](https://github.com/google-deepmind/funsearch)
- *AlphaEvolve.* DeepMind, May 2025.
- *Mining Math Conjectures from LLMs: A Pruning Approach.* [arXiv 2412.16177](https://arxiv.org/html/2412.16177v1)

### 19.10 Adjacent — multi-agent debate

- Du et al. *Multiagent Debate.* ICML 2024. [arXiv 2305.14325](https://arxiv.org/abs/2305.14325)
- *Debate4MATH.* [ACL Findings 2025](https://aclanthology.org/2025.findings-acl.862.pdf)
- *A-HMAD.* [Springer KSU CIS 2025](https://link.springer.com/article/10.1007/s44443-025-00353-3)
- *Free-MAD: Consensus-Free Multi-Agent Debate.* [arXiv 2509.11035](https://arxiv.org/html/2509.11035v1)
- *Encouraging Divergent Thinking via MAD.* [EMNLP 2024](https://aclanthology.org/2024.emnlp-main.992/)

### 19.11 Adjacent — difficulty calibration and evaluation harnesses

- *Easy2Hard-Bench.* [NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/file/4e6f22305275966513990f53cec908e0-Paper-Datasets_and_Benchmarks_Track.pdf) · [arXiv 2409.18433](https://arxiv.org/abs/2409.18433)
- *MathEval.* [Springer](https://link.springer.com/article/10.1007/s44366-025-0053-z)
- *Multi-objective math problem generation* (Information Fusion). [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S1566253525001101)
- *MGSM (Multilingual Grade School Math).* [arXiv 2210.03057](https://arxiv.org/abs/2210.03057)

### 19.12 Adjacent — contamination

- *A Careful Examination of LLM Performance on Grade School Arithmetic.* [NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/file/53384f2090c6a5cac952c598fd67992f-Paper-Datasets_and_Benchmarks_Track.pdf)
- *Benchmarking Benchmark Leakage.* [arXiv 2404.18824](https://arxiv.org/html/2404.18824v1)
- *Contamination Survey: Static to Dynamic Evaluation.* [arXiv 2502.17521](https://arxiv.org/html/2502.17521v2)
- *GSM-Symbolic.* [arXiv 2410.05229](https://arxiv.org/html/2410.05229v1) · [Apple ML Research](https://machinelearning.apple.com/research/gsm-symbolic)
- *Awesome data contamination.* [GitHub](https://github.com/lyy1994/awesome-data-contamination)

### 19.13 Adjacent — pre-LLM MPG

- Polozov et al. *Personalized Mathematical Word Problem Generation.* IJCAI 2015. [PDF](https://www.ijcai.org/Proceedings/15/Papers/060.pdf)
- *Mathematical Word Problem Generation from Commonsense Knowledge Graph and Equations.* [arXiv 2010.06196](https://arxiv.org/pdf/2010.06196)
- *Math Word Problem Generation with Memory Retrieval.* [Springer](https://link.springer.com/chapter/10.1007/978-3-031-18913-5_29)
- *Towards Generating Math Word Problems from Equations and Topics.* ACL 2019. [Anthology](https://aclanthology.org/W19-8661/)

### 19.14 Adjacent — LLM diversity and novelty metrics

- *Evaluating the Diversity and Quality of LLM Generated Content.* [arXiv 2504.12522](https://arxiv.org/html/2504.12522v1)
- *LLM Generation Novelty Through the Lens of Semantic Similarity.* [arXiv 2510.27313](https://arxiv.org/html/2510.27313)
- *Standardising the Measurement of Text Diversity.* [arXiv 2403.00553](https://arxiv.org/html/2403.00553v1)
- *Effective Semantic Diversity.* OpenReview 2025.

### 19.15 Industry deployments and ITS

- *Khanmigo.* [khanmigo.ai](https://khanmigo.ai/) · [Khan Academy blog on math computation](https://blog.khanacademy.org/khanmigo-math-computation-and-tutoring-updates/)
- *Carnegie Learning / Mathia.* [carnegielearning.com](https://www.carnegielearning.com/)
- *ALEKS.* [aleks.com](https://www.aleks.com/) · [McGraw Hill ALEKS AI](https://www.mheducation.com/highered/digital-products/aleks/latest-features/ai.html)
- *ASSISTments.* WPI.
- *Squirrel AI Learning.* [Wikipedia](https://en.wikipedia.org/wiki/Squirrel_AI) · [Hundred profile](https://hundred.org/en/innovations/squirrel-ai-learning) · [TIME Best Inventions 2025](https://time.com/collections/best-inventions-2025/7318298/squirrel-ai-intelligent-adaptive-learning-system/)
- *Duolingo Math.* [IEEE Spectrum](https://spectrum.ieee.org/amp/duolingo-2659343348)

### 19.16 AIME / capability state-of-the-art

- AIME 2024 leaderboard. [llm-stats.com](https://llm-stats.com/benchmarks/aime-2024)
- AIME 2025 leaderboard. [llm-stats.com](https://llm-stats.com/benchmarks/aime-2025)
- *AIME 2025 Benchmark Analysis.* [IntuitionLabs](https://intuitionlabs.ai/articles/aime-2025-ai-benchmark-explained)

---

*Companion documents: `papers.md` (seed reading list), `RESEARCH.md` (compact synthesis).*
