# Issues with Current SOTA Approaches — Method-by-Method Analysis

> **Purpose.** Forensic critique of each currently-leading method for math question generation. For a research proposal, "what is broken about the SOTA" is the most defensible motivation: every issue below is a candidate research question.
>
> Each issue is stated as: **what the paper claims** → **what is actually weak** → **why it matters for a generator** → **how a proposal could close it**.
>
> **Companion to.** `SOTA_APPROACHES.md` (which ranks the SOTA), `LITERATURE_REVIEW.md` §16 (broader research gaps).

---

## Table of Contents

1. How to read this document
2. Issues with text-only SOTA generators
3. Issues with multimodal SOTA generators and data engines
4. Issues with diagram-synthesis pathways
5. Issues with evaluation and verification
6. Cross-cutting issues — present in nearly every method
7. Issue → proposal-opportunity map
8. References

---

## 1. How to read this document

This is a deliberately critical reading. The methods reviewed here *are* SOTA — they advance the field. The point of the critique is that **every SOTA leaves a measurable seam open**, and a research proposal needs to identify which seam to target.

For each method we ask five questions:
1. What does the paper claim it does well?
2. Where does the *mechanism* (not the published result) actually break?
3. What follow-on weakness does that cause for a *generator* (vs a solver)?
4. Has anyone tested under stress conditions (contamination, OOD, calibration)?
5. What is the smallest research move that would close the gap?

---

## 2. Issues with text-only SOTA generators

### 2.1 **MathSmith** — currently strongest hard-problem generator

**Claim.** PlanetMath cold-start + GRPO with composite reward → AIME-2024 76.7% downstream on Qwen3-8B long-CoT.

**Issues identified.**

| Issue | Detail | Why it matters |
|-------|--------|----------------|
| **CoT-length is a gameable difficulty proxy** | Reward `r_complexity` = normalised teacher CoT length over K samples | Generator is incentivised to produce *verbose* problems, not *deep* problems. A grade-9 word problem with a long arithmetic CoT can score higher than a true Olympiad geometry. |
| **Hard-coded 5-step structural target** | `r_struct` rewards exactly 5 reasoning steps | Genuine Olympiad problems have variable depth (sometimes 2 brilliant steps, sometimes 12). The 5-step constraint is brittle. |
| **9 difficulty "soft constraints" are heuristic** | Multi-step / cross-topic / reverse logic / distractors / abstract / multiple paths / advanced / extreme / non-standard | These are bullet-point prompts, not learned signals. Their relative weight is undefined. |
| **8k GPT-4o cold-start is not open-source** | SFT depends on closed teacher | Reproducibility decays as GPT-4o changes; ScaleQuest-style fully-open path is foregone. |
| **No diversity reward** | RL reward has no term for novelty across the batch | Mode collapse risk: generator finds one high-reward problem template and repeats it. |
| **Solver-consensus verifier (`r_consistency`) is circular if same family** | If teacher and student are from the same family, agreement may not equal correctness | Two wrong models can agree confidently. |
| **No multimodal extension** | Text-only by design | Cannot serve the visual half of the proposal scope. |

**Proposal handle.** Replace CoT-length with a *psychometric* difficulty target (IRT band over a heterogeneous solver panel). Add an explicit diversity term. Bootstrap cold-start via ScaleQuest's QFT instead of GPT-4o.

### 2.2 **PromptCoT** — Olympiad with rationale grounding

**Claim.** Variational dual-likelihood objective `q*(z|c,x) ∝ p(x|z,c)·p(z|c)`. Released model on HF.

**Issues.**

| Issue | Detail | Why it matters |
|-------|--------|----------------|
| **Concept extraction depends on GPT-4** | Step 1 of the pipeline | Open-only reproducibility decays. |
| **Rationale is unstructured natural language** | Black-box NL artefact | Cannot be ablated piece-by-piece, validated against a curriculum, or evolved. The "optimal rationale" is whatever GPT-4 happens to produce. |
| **No RL stage** | MLE + rejection sampling only | The strongest RL methods (MathSmith) report most of their gain at the RL stage. |
| **LLM judge in rejection sampling** | Verifier is the same generator family | Self-evaluation bias. |
| **Released model is small** | xl-zhao/PromptCoT-Problem-Generation-Model is HF-hosted but limited | Difficult to assess generalisation across difficulty bands. |
| **No multimodal path** | Text-only. | |

**Proposal handle.** Make the rationale *structured* (concept-graph + dependency relations rather than free text), add a GRPO stage with an external verifier, extend to multimodal by treating diagram code as a separate output head.

### 2.3 **CogAtom** — atom-level recombination at scale

**Claim.** Cognitive Association Graph + diversity-promoting random walk + 3 transfer operators → 1.6M problems, MATH-500 90.8% downstream.

**Issues.**

| Issue | Detail | Why it matters |
|-------|--------|----------------|
| **"Atom" granularity is fuzzy** | 9,403 seed problems → 44,117 atoms after cluster consolidation | The same reasoning step can be split into 1, 2, or 5 atoms depending on the LLM extractor's mood. |
| **Atoms are extracted from existing problems** | Seed = 9,403 problems | Atoms inherit whatever bias / contamination the seed had. Not contamination-free. |
| **No verification stage beyond LLM synthesis** | Final problem comes from "prompting a powerful LLM" | Generated problems may be ill-formed, have wrong answers, or be unsolvable. No round-trip check. |
| **Transfer operators are heuristic** | Bridge replacement, counterfactual perturbation, path extension | Designed by hand; no learned policy; no diversity metric. |
| **Difficulty proxy = atom-chain length** | Hard-coded K=10 | Same gameability as MathSmith's CoT-length. |
| **Cross-domain claim only on physics** | +9.3% physics | Not validated on chemistry, biology, economics, social sciences. |

**Proposal handle.** Define atoms with a programmatic schema (e.g., predicate-logic templates) so granularity is measurable. Add round-trip verification. Replace atom-chain length with calibrated IRT difficulty.

### 2.4 **ScaleQuest** — open-only generator

**Claim.** 7B-only, no GPT-4. QFT (solver→generator) + QPO (DPO).

**Issues.**

| Issue | Detail | Why it matters |
|-------|--------|----------------|
| **Generator inherits the solver's training distribution** | If the seed solver hasn't seen Olympiad geometry, neither will the generator | Hard problems (AIME / OlympiadBench) underrepresented in output. |
| **No external verification** | DPO preferences only | "Diverse and solvable" is a relative ranking, not absolute correctness. |
| **7B base limits expressiveness** | 1M problems with limited structural complexity | Cannot generate problems requiring deep multi-domain integration. |
| **No multimodal extension** | Text-only. | |

**Proposal handle.** Combine ScaleQuest's open-only QFT/QPO with CogAtom's atom recombination as the *prompting* signal. Add a programmatic verifier on top.

### 2.5 **Synthetic Data RL** — task-definition-only

**Claim.** GSM8K +29.2 pp absolute on Qwen-2.5-7B from a one-line task definition.

**Issues.**

| Issue | Detail | Why it matters |
|-------|--------|----------------|
| **"Task definition" is a fuzzy interface** | A paragraph in natural language | Two researchers writing the same task description produce different generators. Reproducibility issue. |
| **Strong rewriter required** | LLM rewriter generates harder/easier variants | Closed-LLM dependence at the rewriter stage. |
| **Pass-rate selection is solver-centric** | Selected problems are those the base model "occasionally solves" | The selection is a property of the solver, not of the problem. Different solver → different "good" problems. |
| **+0.4 pp from +100 demos** | Adding 100 human demos barely moves the needle | Suggests RL is the lever but doesn't validate the *quality* of the synthesised problems independently. |
| **No multimodal version** | Text-only. | |

**Proposal handle.** Decouple the difficulty-adaptation rewriter from the generator (use a structured difficulty controller). Validate problem quality independent of the solver via human review or downstream-utility against multiple solvers.

### 2.6 **TemplateGSM** — verifiable substrate at scale

**Claim.** 7M GSM-style problems with programmatic verification.

**Issues.**

| Issue | Detail | Why it matters |
|-------|--------|----------------|
| **Templates limit difficulty to seed style** | GSM-class only | Cannot push past grade-school. |
| **Novelty is parameter-level** | Structural variation absent | Memorisation of the template family is straightforward; contamination resistance is weak. |
| **GPT-4 authors templates** | Closed teacher dependence | Reproducibility decay. |
| **No multimodal templates** | Text-only. | |

**Proposal handle.** Authoring templates with an open 7B model (ScaleQuest-style); extending the meta-template approach to *visual* problems via TikZ-code templates.

### 2.7 **Big-Math-RL-Verified** — RL-curated corpus

**Claim.** 250k+ problems satisfying three desiderata.

**Issues.**

| Issue | Detail | Why it matters |
|-------|--------|----------------|
| **Curated, not generated** | Filters existing problem sources | Inherits whatever contamination the source has. |
| **Three-desiderata filter discards** | Removes problems that are open-ended without closed-form, or have multiple valid forms | Problems requiring proof or construction are filtered out — exactly the hardest. |
| **Reformulation rewriter** | 47k MCQ→open-ended via LLM rewriter | Rewriter quality untested at scale. |

**Proposal handle.** Generate-then-curate (rather than curate existing) using an explicit difficulty-targeted generator.

### 2.8 **EQPR** — educational alignment

**Claim.** MCTS plan-evaluate-optimise. WR 46.23%, PR 91.50% on EduMath-SQ.

**Issues.**

| Issue | Detail | Why it matters |
|-------|--------|----------------|
| **MCTS state-action design is hand-engineered** | States = question versions; actions = "improvement operations" hand-named | No learned policy; the action space is whatever the authors decided. |
| **5 educational dimensions are Chinese-curriculum-specific** | Concept × core quality × core ability × Bloom × context | Common Core, A-level, IB, Bac, Abitur not addressed. |
| **Solvability via DeepSeek-V3 majority vote** | Same solver family used to evaluate solvability | Circular if extended to other DS-V3-tuned settings. |
| **Win-rate evaluation depends on LLM judge** | DeepSeek-V3 again | Self-evaluation bias. |
| **No production deployment at scale** | Research only; no learner outcomes | Pedagogical claim is unvalidated in classrooms. |

**Proposal handle.** Cross-curricular extension; learn the action policy via RL rather than hand-engineer; multi-judge evaluation with model heterogeneity.

### 2.9 **CBIT** — production-deployed isomorphic generator

**Claim.** 6,732 learners, 187k interactions, 0.187% error vs experts 0.227% (17.8% reduction). $0.71/1000 problems.

**Issues.**

| Issue | Detail | Why it matters |
|-------|--------|----------------|
| **Isomorphic only — by construction NOT novel** | Problems vary numerical values, preserving structure | Cannot generate genuinely new problems. Cannot push higher Bloom levels (analyse / evaluate / create). |
| **Meta-program authoring requires LLM expertise** | LLM must produce a working generator program in code | Expensive call; failure mode is generator program that compiles but produces wrong answers — caught only by the verifier. |
| **Limited to templatisable problem structure** | Open-ended construction problems cannot be expressed as parameter sweeps | DeepMath-Creative-style problems are out of reach. |
| **Single Korean EdTech context** | The 5-month deployment is one platform | Generalisation to other contexts and curricula not shown. |

**Proposal handle.** Hybrid pipeline that uses CBIT for isomorphic *and* a separate generator (PromptCoT/MathSmith-class) for genuinely new problems, with the same verification harness.

### 2.10 **MATH²** — OOD skill-pair extreme difficulty

**Claim.** Pairs unrelated skills; lower model accuracy than MATH; useful as in-context examples.

**Issues.**

| Issue | Detail | Why it matters |
|-------|--------|----------------|
| **Skill pairing is heuristic** | Random pairs from MATH skill list | Not all skill pairs make valid problems. Many pairs produce nonsense. |
| **No automatic verification of validity** | Filters by LLM judge | Same self-evaluation issue. |
| **Limited dataset size** | Small | Cannot scale to RLVR substrate. |
| **"Hard" by OOD-ness, not by pedagogy** | Difficulty is distributional, not cognitive | Useful for capability research but not for education. |

**Proposal handle.** Constrained skill-pair search using a knowledge graph of mathematical prerequisites; verification via solver consensus across heterogeneous panel.

### 2.11 **Sun 2026** — multi-role innovation framework

**Claim.** Sampler / generator / evaluator / state-machine / memory + GRPO + apprentice distillation.

**Issues.**

| Issue | Detail | Why it matters |
|-------|--------|----------------|
| **High pipeline complexity** | 5 roles, DAPS, CPT → SFT → GRPO, distillation | Reproducibility cost is high; ablation difficult. |
| **Chinese-curriculum-bound** | HSM3K-CN | Cross-curricular validation absent. |
| **Apprentice distillation may lose quality** | Distillation generally degrades the evaluator | The published claim ("no major drop") needs replication. |
| **Innovation metric is implicit** | "Innovation" is what the system optimises for, but no shared definition | Cannot be benchmarked against other innovation-claiming methods (e.g., CogAtom's "diversity"). |

**Proposal handle.** Distil the multi-role design into a leaner pipeline (single generator + external verifier); make innovation metric explicit (embedding-distance to seed corpus + downstream-novelty test).

### 2.12 **AgenticMath** / multi-agent rephrasing

**Claim.** Multi-agent rephrasing → diverse, logically consistent paraphrases.

**Issues.**

| Issue | Detail | Why it matters |
|-------|--------|----------------|
| **Multi-Agent Debate doesn't consistently beat single-agent** | Free-MAD (2025) and ICLR Blogposts 2025 critique: MAD does not consistently outperform matched-compute single-agent | The whole multi-agent generation framing is on shaky empirical ground. |
| **Rephrasing inherits seed limitations** | Cannot exceed the difficulty / structure of the seeds | Useful for augmentation, not for novel generation. |

**Proposal handle.** Ablate the multi-agent component cleanly against matched-compute single-agent; accept the result.

---

## 3. Issues with multimodal SOTA generators and data engines

### 3.1 **MAVIS** — best automatic data engine for visual math

**Claim.** 558K diagram-caption pairs + 834K visual math problems with CoT, generated independently of human intervention or GPT API. MAVIS-7B beats LLaVA-NeXT-110B by +6.9% on MathVerse.

**Issues.**

| Issue | Detail | Why it matters |
|-------|--------|----------------|
| **Diagrams generated from predetermined Matplotlib templates** | Plane geometry / analytic geometry / function plots only | No 3D, no statistics, no combinatorics-with-trees, no applied physics setups, no graph theory diagrams, no probability trees. Massive coverage gap. |
| **Three diagram types only** | Same as above | The template-bound diversity ceiling. |
| **MAVIS-7B is a *solver*, not a *generator*** | The output of the data engine is consumed by an MLLM-as-solver | Despite the data-engine framing, the released model does not generate new visual problems given a specification. |
| **Templates require manual authoring** | New diagram types = new code | Engineering burden scales linearly with coverage. |
| **No image-grounded RL** | Training is SFT + DPO on existing 834K | Cannot RL-shape the generator with verifier feedback on its own outputs. |

**Proposal handle.** Replace Matplotlib templates with TikZ-code synthesis for richer diagram types; train MAVIS-style data engine with RLVR using compiled-diagram correctness as reward.

### 3.2 **G-LLaVA / Geo170k** — geometry-specific generator/solver

**Claim.** G-LLaVA-7B surpasses GPT-4V on MathVista geometry; G-LLaVA-13B +27.4 over LLaVA-13B on geometry.

**Issues.**

| Issue | Detail | Why it matters |
|-------|--------|----------------|
| **Geometry-only** | Cannot extend to arithmetic, algebra-with-graphs, statistics | Single-domain. |
| **Geo170k is curated/extracted** | Not freshly generated; from existing geometry corpora | Contamination risk; also limits scale. |
| **G-LLaVA is primarily a solver** | The "generator" is the data-engine pipeline that produces Geo170k, not the released model | Same gap as MAVIS. |

**Proposal handle.** Use G-LLaVA's strength on geometry as part of a *multi-modal MoE* covering different math sub-fields, with verification per sub-field.

### 3.3 **COMET** — only published true multimodal MPG generator

**Claim.** Three-stage Cone-of-Experience tuning; releases CMM12K (12K Chinese multimodal); single LMM does generation + solving.

**Issues.**

| Issue | Detail | Why it matters |
|-------|--------|----------------|
| **Chinese-only (CMM12K)** | Not multilingual | Limits adoption. |
| **CMM12K is small (12K)** | Compared to MAVIS-Instruct's 834K | Cannot serve as RLVR substrate at scale. |
| **Three-stage curriculum is post-hoc justified** | Cone-of-Experience theory is educational pedagogy from 1946, mapped onto fine-tuning | Difficult to ablate; no clean evidence the three-stage ordering matters. |
| **No image-grounded verification** | Generated diagrams are never checked for fidelity | The "image" produced is feature-level; whether the generated diagram correctly depicts the generated problem is unverified. |
| **Four problem types only** | Limited coverage. | |
| **No RL stage** | SFT-only across the three stages. | |

**Proposal handle.** Replace the post-hoc curriculum with a verifiable training signal; replace feature-level image with TikZ-rendered images; add RL stage with image-grounded reward.

### 3.4 **Math-LLaVA / Geo-LLaVA** — bootstrapping multimodal solvers

**Issue.** Both are *solvers*. Their data engines (360k QA on 40k images for Math-LLaVA; meta-ICL for Geo-LLaVA) are minor compared to MAVIS in scale and rigor.

**Proposal handle.** Not strong novelty handles in themselves; useful as solver baselines.

### 3.5 **MathVerse finding — most damning result for multimodal MPG**

**Claim** (from MathVerse paper, ECCV 2024). When the MLLM is given the same problem with and without the diagram, **most MLLMs score 5%+ HIGHER without the visual input**.

**Implications.**

- MLLMs largely solve multimodal math problems by **reading the text and ignoring the diagram**.
- A multimodal MPG generator that produces realistic diagrams may *not* improve a downstream multimodal solver, because the solver isn't using the diagram anyway.
- **The bottleneck is solvers that actually use diagrams** — and those solvers don't yet exist at the open scale.

**This is the deepest issue in the field.** Generation cannot be cleanly evaluated until solvers improve at *seeing*. Otherwise, generation quality on the visual side is being scored by a blind judge.

**Proposal handle.** Adopt or build a *visual-faithful evaluation*: verify that the generated diagram *changes* the answer when modified (a faithful diagram is one whose perturbation changes the correct answer). This isolates generation quality from solver-blindness.

### 3.6 **Multimodal bases (InternVL3.5, Qwen2.5/3-VL)**

**Issue.** Strong on math reasoning when given diagrams, weaker on *generating* diagrams. No off-the-shelf multimodal MPG generator exists analogous to PromptCoT.

**Proposal handle.** Fine-tune a multimodal base (InternVL3.5 or Qwen2.5-VL) on a TikZ-augmented MAVIS-style corpus.

---

## 4. Issues with diagram-synthesis pathways

### 4.1 **TikZ / Asymptote code synthesis** (DeTikZify, MagicGeo, DaTikZ)

**Issues.**

| Issue | Detail |
|-------|--------|
| **No published math MPG system uses TikZ systematically** | DeTikZify is for graphics in general, not math problems specifically. MagicGeo is geometry only. |
| **TikZ has limited expressiveness for some math** | 3D, animation, complex shading require Asymptote or other tools. |
| **Compilation can fail** | Generated TikZ may be syntactically invalid or produce empty output. |
| **No image-vs-problem fidelity check** | Compiled diagram may compile but not match the problem text. |

**Proposal handle.** This is the cleanest novelty handle. Use TikZ-code-as-output, compile deterministically, then add a **DiagramIR-style back-translation check** to verify the rendered diagram matches the problem text.

### 4.2 **Template-based (MAVIS Matplotlib, AlphaGeometry DSL)**

**Issue.** Templates limit diversity. New diagram types require manual code.

**Proposal handle.** Hybrid: TikZ for diversity + templates for high-volume known types.

### 4.3 **Pixel-space (DALL-E, FLUX, SD)**

**Issue.** Doesn't preserve mathematical relationships. No published math MPG system uses pixel generators.

**Proposal handle.** Avoid for math content; use only for decorative illustrations if at all.

---

## 5. Issues with evaluation and verification

### 5.1 **EQGEVAL** — best generator evaluation harness

**Issues.**

| Issue | Detail |
|-------|--------|
| **Three dimensions only** | Solvability + pass-rate + win-rate |
| **Education-specific** | Doesn't measure capability training utility |
| **No novelty / contamination measurement** | Generated problems may overlap MATH/GSM8K |
| **No cost dimension** | $/1k problems unmeasured |
| **No difficulty-calibration measurement** | Generated difficulty is unanchored |

**Proposal handle.** Extend EQGEVAL with: (1) IRT-calibrated difficulty match, (2) embedding-distance novelty, (3) downstream-utility (small-solver fine-tune delta), (4) USD cost.

### 5.2 **Capability training proxy** (de facto standard)

**Issues.**

| Issue | Detail |
|-------|--------|
| **Confounded by solver choice** | Different solvers give different rankings of generators |
| **Single-checkpoint noise** | RL fine-tunes are noisy; pick by best-of-N rather than last |
| **Contamination risk** | The solver may have seen AIME-style problems in pretraining |
| **Expensive** | Need to fine-tune for each generator candidate |

### 5.3 **DeepMath-Creative**

**Issues.**

| Issue | Detail |
|-------|--------|
| **Evaluation only** | Tells you generators fail at construction; doesn't help build creative ones |
| **Lenient scoring already** | Strict scoring would show even lower pass rate |
| **Recombination vs creation distinction is fuzzy** | Hard to operationalise |

### 5.4 **Easy2Hard-Bench** (IRT calibration)

**Issues.**

| Issue | Detail |
|-------|--------|
| **No MPG paper integrates it** | The most leveraged unused tool in the field |
| **Six datasets only; limited domain** | Needs extension to more math sub-fields |

---

## 6. Cross-cutting issues — present in nearly every method

These appear in *most or all* SOTA approaches and are the strongest research-proposal motivations.

### Issue 1. **No method uses psychometric IRT/Glicko-2 difficulty calibration**

Every text generator uses a heuristic proxy (CoT length, atom count, pass-rate band, "9 strategies", Bloom level). Easy2Hard-Bench provides the IRT scaffold; no MPG paper uses it. The proxies are gameable and not validated against human difficulty.

### Issue 2. **No method has formal verification of NL problems**

Goedel-Prover-V2 produces verified Lean proofs; PromptCoT/CogAtom/MathSmith produce NL problems. Nobody connects them. The strongest possible verifier (Lean) is on the wrong side of the pipeline.

### Issue 3. **No method has image-grounded verification of generated diagrams**

MAVIS uses Matplotlib templates (limited). COMET produces feature-level images (unverified). DALL-E/FLUX don't preserve relationships. TikZ-compile + DiagramIR-back-translation is the cleanest open pathway, but no MPG paper uses it.

### Issue 4. **Most methods depend on closed teacher models**

PromptCoT, CogAtom, MathSmith, MATH², AgenticMath, EQPR all use GPT-4 / GPT-4o / DeepSeek-V3 as a teacher. ScaleQuest and Sun 2026 distillation are partial exceptions. Reproducibility decays as teachers change.

### Issue 5. **Most methods seed from contaminated corpora**

NuminaMath is GPT-4o-distilled from competition problems; MATH/GSM8K leakage is well-documented (Phi/Mistral 13 pp drops; Qwen-1.8B perfect 5-grams). Only MathSmith (PlanetMath) and CogAtom (atom re-extraction) explicitly target contamination-free seeds.

### Issue 6. **No shared multi-dimensional evaluation harness for generators**

EQGEVAL is the closest community standard but covers only education and only 3 dimensions. Each paper rolls its own evaluation. Comparing methods is currently impossible at the level of "which is better, all things considered".

### Issue 7. **MathVerse blindness — multimodal solvers don't actually see diagrams**

This is a meta-issue. Until solvers actually use the visual modality, generators producing better diagrams cannot be measured by downstream solver lift. The whole multimodal MPG evaluation chain is partially blind.

### Issue 8. **No method generates problems requiring construction or proof**

DeepMath-Creative shows even O3 Mini collapses on construction. No generator targets construction; all target answer-form problems. Genuine mathematical creativity is absent from MPG.

### Issue 9. **Difficulty proxies are *behavioural*, not *psychometric***

CoT length / atom count / pass rate are properties of *the solver*, not of the problem. A psychometric IRT calibration is a property of *the problem*, validated across solvers. Every seed paper uses behavioural proxies.

### Issue 10. **Mode collapse / diversity decay is rarely measured**

MathSmith, PromptCoT, CogAtom report downstream solver lift but not embedding-diversity over training. RL with verifier reward but no diversity reward classically mode-collapses.

### Issue 11. **No method publishes cost-per-quality scaling laws**

CBIT reports $0.71/1k. No other generator publishes USD per AIME-pp. This makes ROI invisible.

### Issue 12. **Production deployment evidence is essentially zero**

Only CBIT (research prototype) has published learner-side data at scale. Khanmigo, Mathia, ALEKS, ASSISTments, Squirrel AI all run on hand-authored item banks. The deployment path for LLM-generated math content is unproven.

### Issue 13. **Multimodal generation methods are all data-engines, not generators**

MAVIS, G-LLaVA-data-engine, COMET-LMM all produce *training data for solvers*. None is a generator that, given a specification at inference time, produces a new visual problem with a verified diagram and answer. The generator-vs-data-engine distinction is rarely flagged in the literature.

### Issue 14. **No method handles the full multimodal RLVR loop**

Text-only RLVR (MathSmith, Synthetic Data RL) is mature. There is no published multimodal analogue with image-grounded verification in the reward.

### Issue 15. **Pedagogical frameworks are curriculum-bound**

EQPR's 5 dimensions = Chinese curriculum. ItemForge = German higher-ed. CBIT = Korean EdTech. No method generalises across curricula.

---

## 7. Issue → proposal-opportunity map

| Issue | Where it appears | Tractable proposal targeting it |
|-------|------------------|----------------------------------|
| **Issue 1** (no IRT calibration) | All 12 text methods | **Calibrated-difficulty MPG**: integrate Easy2Hard-Bench / AutoIRT into PromptCoT or MathSmith pipeline as an explicit reward term over a heterogeneous solver panel |
| **Issue 2** (no NL→Lean bridge) | All NL generators | **Dual-output generator**: produce NL problem + Lean 4 statement; verify via Lean's `extract_goal` and Goedel-Prover-V2 for hard cases |
| **Issue 3** (no image-grounded verification) | All multimodal generators | **TikZ-code MPG**: PromptCoT-style concept→rationale→problem extended to emit TikZ; compile deterministically; DiagramIR back-translation check |
| **Issue 4** (closed-teacher dependence) | Most methods | **Open-only path**: ScaleQuest QFT/QPO + open base + open verifier; benchmark cost vs MathSmith |
| **Issue 5** (contamination) | Most methods | **PlanetMath/atom-only seeding** + GSM-Symbolic-style probe of generator outputs |
| **Issue 6** (no shared harness) | All methods | **EQGEVAL+** : extend EQGEVAL to 6 dimensions (correctness × IRT-difficulty × novelty × pedagogical fit × downstream utility × cost) |
| **Issue 7** (MathVerse blindness) | All multimodal methods | **Visual-faithfulness evaluator**: a generated diagram is faithful iff perturbing the diagram changes the correct answer |
| **Issue 8** (no construction) | All methods | **Construction-targeted RL**: reward signal includes "is this a counterexample/construction problem?"; seed from research-mathematics corpora rather than textbooks |
| **Issue 9** (behavioural difficulty) | All methods | Same as Issue 1 — IRT calibration |
| **Issue 10** (diversity decay) | RL methods | Add explicit embedding-distance diversity term in reward; measure self-BLEU / Distinct-3 over training |
| **Issue 11** (no cost scaling laws) | All methods | Publish USD-per-AIME-pp curves; first paper to do this is automatically novel |
| **Issue 12** (production gap) | All methods except CBIT | Partner with an open ITS (ASSISTments) for an A/B classroom study |
| **Issue 13** (data engines vs generators) | Multimodal methods | Build a true *generator* (inference-time, given a spec) for visual problems with verification |
| **Issue 14** (no multimodal RLVR) | All multimodal methods | Multimodal GRPO with image-grounded reward (tied to Issue 3) |
| **Issue 15** (curriculum-bound) | Educational methods | Cross-curricular EduMath equivalent; conditioning on outcome ID across Common Core / A-level / IB |

---

## 8. References

> Full bibliography in `LITERATURE_REVIEW.md` §19. Below: works whose specific results or critiques are cited above.

- **MathSmith** — [arXiv 2508.05592](https://arxiv.org/html/2508.05592v1)
- **PromptCoT** — [arXiv 2503.02324](https://arxiv.org/abs/2503.02324) · [HF model](https://huggingface.co/xl-zhao/PromptCoT-Problem-Generation-Model)
- **CogAtom** — [arXiv 2509.17318](https://arxiv.org/abs/2509.17318)
- **ScaleQuest** — ACL 2024
- **Synthetic Data RL** — [arXiv 2505.17063](https://arxiv.org/abs/2505.17063)
- **TemplateMath / TemplateGSM** — [arXiv 2411.18104](https://arxiv.org/abs/2411.18104)
- **Big-Math-RL-Verified** — [arXiv 2502.17387](https://arxiv.org/abs/2502.17387)
- **EQPR / EduMath** — [arXiv 2506.00963](https://arxiv.org/abs/2506.00963)
- **CBIT** — [arXiv 2511.07932](https://arxiv.org/abs/2511.07932)
- **MATH²** — [arXiv 2407.21009](https://arxiv.org/abs/2407.21009)
- **Sun 2026** — multi-role IMPG framework
- **AgenticMath** — [arXiv 2510.19361](https://arxiv.org/abs/2510.19361)
- **MAVIS** — [arXiv 2407.08739](https://arxiv.org/html/2407.08739v2)
- **G-LLaVA / Geo170k** — [GitHub](https://github.com/pipilurj/G-LLaVA)
- **COMET / CMM12K** — [arXiv 2407.11315](https://arxiv.org/abs/2407.11315)
- **Math-LLaVA** — [arXiv 2406.17294](https://arxiv.org/html/2406.17294v1)
- **Geo-LLaVA** — [arXiv 2412.10455](https://arxiv.org/abs/2412.10455)
- **MathVerse — most MLLMs score 5%+ higher without visual input** — [Project](https://mathverse-cuhk.github.io/) · ECCV 2024
- **DeTikZify** — [NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/file/9a8d52eb05eb7b13f54b3d9eada667b7-Paper-Conference.pdf)
- **MagicGeo** — [arXiv 2502.13855](https://arxiv.org/html/2502.13855)
- **DaTikZ** — [arXiv 2310.00367](https://arxiv.org/pdf/2310.00367)
- **DiagramIR** — [arXiv 2511.08283](https://arxiv.org/html/2511.08283)
- **Easy2Hard-Bench** — [arXiv 2409.18433](https://arxiv.org/abs/2409.18433)
- **AutoIRT** — [arXiv 2409.08823](https://arxiv.org/html/2409.08823v1)
- **GSM-Symbolic** — [arXiv 2410.05229](https://arxiv.org/html/2410.05229v1)
- **DeepMath-Creative** — [arXiv 2505.08744](https://arxiv.org/abs/2505.08744)
- **Goedel-Prover-V2** — [arXiv 2508.03613](https://arxiv.org/pdf/2508.03613)
- **PROOFWALA** — [arXiv 2502.04671](https://arxiv.org/pdf/2502.04671)
- **AlphaGeometry** — [Nature 2024](https://www.nature.com/articles/s41586-023-06747-5)
- **Multi-Agent Debate critique (Free-MAD)** — [arXiv 2509.11035](https://arxiv.org/html/2509.11035v1) · [ICLR Blogposts 2025](https://d2jud02ci9yv69.cloudfront.net/2025-04-28-mad-159/blog/mad/)
- **Contamination evidence** — [Zhang et al., NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/file/53384f2090c6a5cac952c598fd67992f-Paper-Datasets_and_Benchmarks_Track.pdf) · [arXiv 2404.18824](https://arxiv.org/html/2404.18824v1)

---

*Companion documents: `papers.md` · `RESEARCH.md` · `LITERATURE_REVIEW.md` · `TRAINING_SLM_FOR_MPG.md` · `AVAILABLE_SOLUTIONS.md` · `SOTA_APPROACHES.md`.*
