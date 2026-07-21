# Mathematical Problem Generation with Foundation Models — Research Synthesis

> **Focus.** Generation of math questions in two modalities — 📝 **text-only** and 🖼 **text + image (visual)** — both first-class. Methods that only solve are excluded.
>
> Companion note to `papers.md`. Synthesises the 17 curated papers, places them in the
> wider 2024–2026 landscape (NuminaMath, OpenMathInstruct, MAVIS, MathVerse, RLVR, etc.),
> and identifies the open problems worth pursuing.
>
> See `LITERATURE_REVIEW.md` for the full review, `SOTA_APPROACHES.md` for current best methods per sub-goal, `ISSUES_AND_GAPS.md` for the forensic critique, `AVAILABLE_SOLUTIONS.md` for the inventory of shippable solutions, and `TRAINING_SLM_FOR_MPG.md` for the parallel text and visual training recipes.

---

## 1. Why this topic matters now

Mathematical reasoning has become the canonical test bed for *Reinforcement Learning
with Verifiable Rewards* (RLVR) because every problem can be machine-checked. The
binding constraint on progress is no longer model architecture — it is **the supply of
high-difficulty, contamination-free, verifiable problems**.

Two camps push synthetic generation:

| Camp | Target | Quality bar |
|------|--------|-------------|
| **Capability research** — squeeze more reasoning out of base LLMs | Training corpus | Hard enough to push frontier; verifiable; novel |
| **Education / EdTech** — produce problems for students | Classroom artefact | Pedagogically sound; aligned to a curriculum / cognitive level; correct |

Almost every paper in `papers.md` lives in one of these camps; a few (`Sun 2026`,
`COMET`) straddle both.

---

## 2. Taxonomy of the 17 papers

Each paper is placed under the *primary* synthesis primitive it innovates on. Several
papers fit more than one cell — secondary tags noted in italics.

### 2.1 Forward synthesis — build problems from primitives

| Primitive | Paper | What is novel |
|-----------|-------|---------------|
| **Concepts → rationale → problem** | **PromptCoT** (Zhao et al., ACL 2025) | Theoretical objective: optimal rationale maximises both `P(rationale\|concepts)` and `P(problem\|rationale, concepts)`. Trains a problem-generator LLM on `<concept, rationale, problem>` triples. |
| **Cognitive atoms → graph walk → problem** | **CogAtom** (Chen et al., EMNLP 2025) | Extracts "atomic" reasoning units from human-written solutions, builds a graph, uses a diversity-promoting random walk + constraint-based recombination. Difficulty controlled by atom count. |
| **Concept–explanation pair → RL-shaped problem** | **MathSmith** (Zhan et al., AAAI 2025) | Random sampling from PlanetMath (avoids contamination). 9 difficulty soft-constraints. RL reward from CoT-length proxy for cognitive complexity. |
| **Parameterised meta-template** | **TemplateMath / TemplateGSM** (Zhang, arXiv 2024) | GPT-4 generates *meta-templates* (programs producing infinite parameterised instances). Each problem ships with a programmatically verifiable solution. 7M GSM-style problems. |

### 2.2 Backward / bidirectional — start from formal object, recover NL

| Approach | Paper | What is novel |
|----------|-------|---------------|
| **MF → PD → NL with rejection-sampling forward verifier** | **OptMATH** (Lu et al., ICML 2025) | Optimisation modelling. Hard rejects become a *new benchmark* (longer NL than NL4OPT/MAMO). Open-sources 0.5B–32B trained models. |
| **Numeric task data → equation generator (Data2Eqn)** | **Bridging the Domain Gap** (Ying et al., 2025) | RL fine-tunes a pretrained equation-discovery foundation model with a downstream-fitness reward — addresses the token-level vs. mathematical-semantics mismatch. |

### 2.3 Multi-role / multi-agent collaborative

| Paper | What is novel |
|-------|---------------|
| **Self-evolving multi-role framework** (Sun et al., arXiv 2026) | Roles: sampler / generator / evaluator / state machine / memory. Improved difficulty model + DAPS sampling. CPT → SFT → **GRPO**. Apprentice learns the evaluator via distillation. Releases HSM3K-CN. |
| **EQPR — Educational Question Planning with self-Reflection** (Cheng et al., ACL 2025) | "Plan-evaluate-optimise" with **MCTS** over a planning tree. Built on EduMath (16k) + EQGEVAL evaluation harness with three educational dimensions. |

### 2.4 Question synthesis from scratch (no external seed problems)

| Paper | What is novel |
|-------|---------------|
| **ScaleQuest** (Ding et al., ACL 2024) | Two-stage *Question Fine-Tuning* + *Question Preference Optimization* turns a 7B problem-solver model into a generator. No GPT-4, no seed problems. 1M problem-solution pairs. |

### 2.5 Reinforcement-learning-driven generation

| Paper | Reward signal |
|-------|---------------|
| **MathSmith** | Structural validity + reasoning complexity (CoT length proxy) + answer consistency. |
| **Synthetic Data RL** (Guo et al., 2025) | Pass-rate-based difficulty adaptation; selection by average solvability across samples. Task-definition is the only human input. |
| **Bridging the Domain Gap** | Downstream numerical fitness on the target Data2Eqn distribution. |

### 2.6 Multimodal

| Paper | What is novel |
|-------|---------------|
| **COMET** (Liu et al., Sci China Info Sci 2024) | Three-stage fine-tuning of an LMM mirrors Dale's *Cone of Experience* educational theory. Releases CMM12K Chinese multimodal dataset. Joint stem-generation + problem-solving in one model. |

### 2.7 Educational deployment / human-facing

| Paper | What is novel |
|-------|---------------|
| **CBIT — Computational Blueprints for Isomorphic Twins** (Kim et al., EMNLP 2025) | Defines **IMPG** (Isomorphic Math Problem Generation). Meta-level generation + template-based selective variation. **Real deployment**: 6,732 learners, 186,870 interactions, 17.8% lower error rate than expert-authored items. |
| **MathWiz** (Ariyarathne et al., 2025) | Minimal input (count + grade + question type only). Studies LLM × prompting × diversity × HF interactions. Honest reporting of weaknesses on grade/type adherence. |
| **ItemForge** (Meissner et al., Frontiers in Education 2024) | Aligned to Anderson–Krathwohl (revised Bloom) cognitive levels. Higher-ed mathematics e-assessment. 240-item expert evaluation. Notes verifier weakness — sample solutions sometimes wrong. |

### 2.8 Low-resource / multilingual

| Paper | What is novel |
|-------|---------------|
| **mBART / mT5 MWPs** (Niyarepola et al., INLG 2022) | Multi-way parallel MWP dataset for Sinhala / Tamil / English. Studies pretraining-data volume × fine-tuning size × seed length × MWP context. Tutors edit ~easily — practical signal. |

### 2.9 Position / vision

| Paper | What is novel |
|-------|---------------|
| **Optimization → Evolutionary Agentic Workflows** (Li et al., 2025) | Position paper. Argues optimisation can become an autonomous evolutionary search over four nested spaces: problem ↔ formulation ↔ algorithm ↔ hyperparameters. Cloud scheduling and ADMM case studies. |

### 2.10 Benchmark for the *inverse* direction (creativity in solving, not generation)

| Paper | What is novel |
|-------|---------------|
| **DeepMath-Creative** (DeepMath team, 2025) | Constructive problems across algebra, geometry, analysis. Even under lenient scoring, **O3 Mini ≈ 70% only on basic undergrad** problems and collapses on harder ones — exposes "memorised pattern recombination" as the dominant capability rather than novel synthesis. *Useful as a stress test for any generator that claims "creative" problems.* |

---

## 3. The dominant pipeline pattern (2024–2026)

Across the papers, a converging skeleton emerges. Most modern systems instantiate
some subset of:

```
   ┌──────────────┐    ┌────────────┐    ┌─────────────┐    ┌──────────────┐
   │  Primitive   │ →  │ Generator  │ →  │  Verifier   │ →  │ Difficulty / │
   │  Library     │    │ (LLM/LMM)  │    │ (rejection) │    │ Diversity RL │
   └──────────────┘    └────────────┘    └─────────────┘    └──────────────┘
       concepts            rationale         answer-           reward shaping
       atoms              + problem          check, NL↔        on CoT length,
       templates                             formal,           pass-rate,
       formulations                          forward-          structural
       seed problems                         model match       validity
```

- **Primitive library** sets a *novelty floor* (PlanetMath in MathSmith, atoms in CogAtom, templates in TemplateMath, MF seeds in OptMATH).
- **Verifier** is what separates trustworthy from untrustworthy synthesis. Strongest
  forms: programmatic (TemplateMath), forward-modelling round-trip (OptMATH),
  solvability rate (Synthetic Data RL). Weakest: human-only review (ItemForge).
- **RL stage** is increasingly common — `MathSmith`, `Synthetic Data RL`, `Sun 2026`
  (GRPO), `Bridging Domain Gap`. Reward signal is the design space's biggest open
  question.

---

## 4. Benchmarks and corpora actually being used

### 4.1 In the 17 papers
- **GSM8K**, **MATH-500**, **AIME2024 / 2025**, **OlympiadBench** — capability benchmarks (PromptCoT, CogAtom, MathSmith).
- **NL4OPT**, **MAMO**, plus OptMATH's own benchmark — optimisation modelling.
- **EduMath (16k)** + **EQGEVAL** (Cheng et al., ACL 2025) — educational alignment.
- **HSM3K-CN** (Sun 2026) — Chinese high-school math.
- **CMM12K** (COMET) — Chinese multimodal.
- **DeepMath-Creative** — creativity / construction.
- **TemplateGSM (7M)** — verifiable training corpus.

### 4.2 Adjacent corpora (not in seed list — strongly worth knowing)
| Corpus | Size | Role |
|--------|------|------|
| **NuminaMath** | 860k competition problem–solution pairs | Largest open competition-math set; restrictive licence (GPT-4o-derived). |
| **OpenMathInstruct-2** | 14M problem-solution pairs (≈600k unique problems) | Llama-3.1-405B-Instruct generated; commercially permissive; +15.9% MATH absolute when fine-tuning Llama-3.1-8B. |
| **MetaMathQA** | ~395k | Question bootstrapping from MATH/GSM8K. |
| **WizardMath / Evol-Instruct** | varies | Iterative instruction evolution. |
| **MMIQC** | mixed web + synthetic | IQC iterative composing + rejection sampling — outperforms MetaMathQA across model scales. |
| **DART-Math** | difficulty-aware | Difficulty-aware *rejection tuning*. |
| **AgenticMath** | recent agentic | Multi-agent rephrasing + CoT-augmented answers + QA evaluation. |
| **miniF2F** | 244 problems | Lean 4 formalised — bridges into theorem-proving ecosystem. |

### 4.3 Difficulty calibration tooling
- **Easy2Hard-Bench** (NeurIPS 2024) — IRT / Glicko-2 difficulty labels.
- Implicit signals papers actually use: CoT length (MathSmith), atom count (CogAtom),
  pass rate across samples (Synthetic Data RL), structural complexity (CBIT), and
  custom difficulty models with fine-grained guidance (Sun 2026).

---

## 5. Evaluation criteria for problem *generation* (vs. solving)

A non-obvious finding from cross-reading the 17 papers: **the field has not yet
converged on a standard evaluation suite for generators.** The criteria that recur:

1. **Mathematical correctness** (verifier or human).
2. **Structural consistency / isomorphism** (CBIT, Sun 2026).
3. **Diversity** (lexical, structural, conceptual — measured ad-hoc).
4. **Difficulty match** to a target curriculum or benchmark (PromptCoT against AIME).
5. **Innovation / novelty** vs. the seed corpus (Sun 2026's IMPG framing).
6. **Educational alignment** (Bloom level — ItemForge; multi-dim objectives — EQPR).
7. **Downstream training utility** — fine-tune a solver on synthesised data and measure on GSM8K/MATH/AIME (PromptCoT, CogAtom, MathSmith, ScaleQuest, OptMATH, TemplateMath, Synthetic Data RL).
8. **Real-world deployment outcome** — only **CBIT** reports A/B-style classroom data.

For generation-specific benchmarks, **EQGEVAL** (Cheng et al., ACL 2025) is the most
ambitious offering in the seed list, though it is education-flavoured. There is room
for a community standard that combines difficulty, novelty, and verifiability.

---

## 6. Open problems / gaps worth pursuing

1. **Verifier gap on free-text and proofs.** Programmatic verification scales for
   GSM-style; forward-modelling works for optimisation; but free-form proof
   generation is largely *absent* from the seed list. Connecting to the Lean / Coq
   autoformalisation literature (DeepSeek-Prover, ProofWala, miniF2F, FormaRL) is
   still an open bridge.
2. **Contamination accounting.** GSM8K and MATH are now demonstrably contaminated
   for many model families (≈13% accuracy drop on equivalent unseen-style benchmarks).
   Synthesised training data risks recapitulating the contamination unless seeds
   come from contamination-free corpora — **MathSmith** (PlanetMath) and **CogAtom**
   (atoms re-extracted from solutions) handle this most explicitly.
3. **Difficulty calibration beyond proxies.** CoT-length (MathSmith) and atom-count
   (CogAtom) are crude. A psychometric (IRT / Easy2Hard) layer over generators is
   under-explored.
4. **Creative vs. recombinatory problems.** DeepMath-Creative shows top frontier
   models collapse on construction. None of the seed papers claim to generate
   *creative* problems in this sense — the closest is Sun 2026's IMPG framing, but
   its "innovation" is structural variation, not authentic novel construction.
5. **Multilingual coverage.** Only Niyarepola et al. (2022) targets low-resource
   languages directly. HSM3K-CN and CMM12K extend Chinese coverage. Indic, Arabic,
   African languages remain unaddressed.
6. **Multimodal generation.** Only **COMET** generates multimodal problems (with
   diagrams / figures). Geometry, graph problems, physical-setting MWPs need this
   far more than they currently get.
7. **Pedagogical evaluation in the wild.** **CBIT** (6,732 learners) is the lone
   real-classroom report. The field needs more deployment evidence to separate
   "good benchmark scores" from "good for students".
8. **Cost / model-dependence.** Most pipelines depend on GPT-4 or Llama-3.1-405B.
   ScaleQuest is the standout — a 7B model that bootstraps its own corpus — and
   deserves more attention as a pattern.
9. **Cross-pollination with theorem proving.** Bridging *natural-language problem
   generation* with *formal statement generation* (autoformalisation literature) is
   wide open. miniF2F and PROOFWALA-style multilingual proof datasets give one side;
   PromptCoT / CogAtom give the other.
10. **Generation-evaluation harnesses.** The field still rolls its own evaluator
    nearly every paper. EQGEVAL is a step; a shared, multi-dimensional harness
    (correctness × difficulty × novelty × pedagogical fit × downstream utility)
    would let papers compare directly.

---

## 7. Two competing design philosophies (summary mental model)

| Axis | Forward / Recombinatory | Backward / Verification-first |
|------|-------------------------|--------------------------------|
| Starting point | Concepts, atoms, templates | Solution / formulation / equation |
| Strength | Diversity & difficulty control | Correctness guarantees |
| Weakness | Verifier needed *after* | Limited novelty (variations of known forms) |
| Exemplars in this list | PromptCoT, CogAtom, MathSmith, TemplateMath | OptMATH, AgenticMath-style multi-agent rephrasing, ScaleQuest's QPO |

A practical synthesis pipeline borrows from both: forward generation for novelty,
backward verification + RL shaping for trust.

---

## 8. Quick reference — the 17 papers in one line each

1. **PromptCoT** — concept→rationale→problem with a principled dual-likelihood objective; SOTA on GSM8K/MATH-500/AIME2024.
2. **Bridging the Domain Gap** — RL-finetune a foundation model on Data2Eqn with downstream-fitness reward to fix domain mismatch.
3. **CBIT (Computational Blueprints)** — define **IMPG**; meta-generation + template variation; deployed to 6,732 learners with 17.8% lower error than expert items.
4. **Sun 2026 self-evolving multi-role framework** — sampler/generator/evaluator/state-machine/memory + DAPS + CPT→SFT→GRPO; HSM3K-CN.
5. **OptMATH** — bidirectional MF→PD→NL synthesis with forward-modelling rejection sampling; rejects become a new harder benchmark.
6. **Synthetic Data RL** — task definition is the only human input; difficulty adapts to model solvability; +29.2 pp on GSM8K (Qwen-2.5-7B).
7. **Optimization → Evolutionary Agentic Workflows** — position paper; four nested optimisation spaces for autonomous foundation-model agents.
8. **TemplateMath / TemplateGSM** — GPT-4 meta-templates → 7M verifiable GSM problems; substrate for RLVR.
9. **MathSmith** — random PlanetMath concept-explanation pairs + 9 difficulty constraints + RL on CoT length; built from scratch (no contamination).
10. **ItemForge** — Bloom-aligned higher-ed e-assessment; honest about sample-solution errors → verifier weakness.
11. **DeepMath-Creative** — constructive-problem benchmark; even O3 Mini ≈ 70% on easy and collapses on harder → memorisation rather than creation.
12. **MathWiz** — minimal input (count, grade, type); systematic study of LLM × prompt × diversity × HF for elementary MWPs.
13. **COMET** — multimodal LMM with three-stage "cone of experience" fine-tuning; releases CMM12K.
14. **CogAtom** — cognitive atoms + diversity-promoting random walk + constraint-based recombination; AIME-level structural variation.
15. **EQPR** — plan-evaluate-optimise with MCTS for educational objectives; EduMath + EQGEVAL.
16. **ScaleQuest** — generator-from-solver via QFT + QPO; 1M problems from a 7B model with no GPT-4 / no seeds.
17. **mBART/mT5 MWPs** — multi-way parallel MWP dataset for Sinhala / Tamil / English; tutors find generations easy to edit.

---

## 9. Suggested deeper reading paths

- **If you care about training frontier solvers**: PromptCoT → CogAtom → MathSmith → OpenMathInstruct-2 → DART-Math → MMIQC → RLVR survey ([arxiv 2506.08446](https://arxiv.org/abs/2506.08446)).
- **If you care about EdTech deployment**: CBIT → ItemForge → EQPR → MathWiz → Niyarepola.
- **If you care about scientific-domain math**: OptMATH → Bridging the Domain Gap → Li et al. position paper.
- **If you care about evaluation**: DeepMath-Creative → EQGEVAL (in EQPR) → MathEval ([Springer link](https://link.springer.com/article/10.1007/s44366-025-0053-z)) → Easy2Hard-Bench.
- **If you care about multimodal/multilingual**: COMET → mBART/mT5 MWPs → HSM3K-CN.
- **If you care about formal proofs (gap area)**: DeepSeek-Prover, ProofWala, miniF2F, FormaRL — *not in the seed list but the natural next frontier*.

---

## 10. One-paragraph state-of-the-field

The field has converged on a recognisable pipeline — primitive library → LLM
generator → verifier → RL/diversity shaping — and is now competing on the *quality
of each stage*. The strongest current generators (PromptCoT, CogAtom, MathSmith)
push the difficulty frontier by isolating concepts or atoms and recombining them;
the most pragmatic ones (TemplateMath, ScaleQuest) prioritise scale and
verifiability; the most deployment-credible (CBIT) trades novelty for structural
consistency in real classrooms. The frontier-blocker is no longer "can we make a
problem?" but "can we make a problem that is **simultaneously novel, hard,
verifiable, and pedagogically meaningful** — and prove it on something other than
GSM8K?" The cleanest open opportunities are (a) bridging to formal-proof generation
ecosystems, (b) shared multi-dimensional generation benchmarks, and (c) pipelines
that don't depend on GPT-4-class teacher models.

---

## Sources (web research used to extend the seed list)

- [A Survey on LLMs for Mathematical Reasoning (arXiv 2506.08446)](https://arxiv.org/abs/2506.08446)
- [Survey on Mathematical Reasoning and Optimization with LLMs (arXiv 2503.17726)](https://arxiv.org/abs/2503.17726)
- [Mathematical Language Models: A Survey (ACM Computing Surveys)](https://dl.acm.org/doi/10.1145/3773985)
- [OpenMathInstruct-2: Accelerating AI for Math (arXiv 2410.01560)](https://arxiv.org/pdf/2410.01560)
- [NuminaMath dataset paper](http://faculty.bicmr.pku.edu.cn/~dongbin/Publications/numina_dataset.pdf)
- [PromptCoT (arXiv 2503.02324)](https://arxiv.org/abs/2503.02324) · [GitHub](https://github.com/zhaoxlpku/PromptCoT)
- [Computational Blueprints / CBIT (arXiv 2511.07932)](https://arxiv.org/abs/2511.07932)
- [Multi-Agent Collaborative Framework for Math Problem Generation (arXiv 2511.03958)](https://arxiv.org/html/2511.03958)
- [AgenticMath (arXiv 2510.19361)](https://arxiv.org/abs/2510.19361)
- [MetaMath GitHub](https://github.com/meta-math/MetaMath) · [Augmenting MWPs via Iterative Question Composing (MMIQC)](https://arxiv.org/html/2401.09003) · [DART-Math](https://tongyx361.github.io/assets/dart-math/paper-dart-math.pdf) · [MathFusion (arXiv 2503.16212)](https://arxiv.org/pdf/2503.16212)
- [WizardMath / Evol-Instruct](https://openreview.net/pdf?id=mMPMHWOdOy)
- [RLVR: implicit incentives for correct reasoning (arXiv 2506.14245)](https://arxiv.org/abs/2506.14245)
- [Awesome RLVR list](https://github.com/opendilab/awesome-RLVR)
- [Easy2Hard-Bench (NeurIPS 2024)](https://proceedings.neurips.cc/paper_files/paper/2024/file/4e6f22305275966513990f53cec908e0-Paper-Datasets_and_Benchmarks_Track.pdf)
- [MathEval comprehensive benchmark](https://link.springer.com/article/10.1007/s44366-025-0053-z)
- [Multi-objective math problem generation (Information Fusion)](https://www.sciencedirect.com/science/article/abs/pii/S1566253525001101)
- [GSM8K contamination — careful examination (NeurIPS 2024)](https://proceedings.neurips.cc/paper_files/paper/2024/file/53384f2090c6a5cac952c598fd67992f-Paper-Datasets_and_Benchmarks_Track.pdf) · [Benchmarking Benchmark Leakage (arXiv 2404.18824)](https://arxiv.org/html/2404.18824v1) · [Static-to-dynamic contamination survey (arXiv 2502.17521)](https://arxiv.org/html/2502.17521v2)
- [DeepSeek-Prover (arXiv 2405.14333)](https://arxiv.org/pdf/2405.14333) · [ProofWala (arXiv 2502.04671)](https://arxiv.org/pdf/2502.04671) · [miniF2F context](https://arxiv.org/pdf/2406.01940) · [FormaRL](https://openreview.net/pdf?id=Z2El1U94bq)
- [AIME 2024 leaderboard](https://llm-stats.com/benchmarks/aime-2024) · [AIME 2025 leaderboard](https://llm-stats.com/benchmarks/aime-2025) · [AIME 2025 analysis (IntuitionLabs)](https://intuitionlabs.ai/articles/aime-2025-ai-benchmark-explained)
