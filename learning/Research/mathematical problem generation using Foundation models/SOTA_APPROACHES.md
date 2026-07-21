# SOTA Approaches for Math *Question Generation* — Text and Visual

> **Scope.** This document is laser-focused on **generation** of math questions, in two modalities: **text-only** and **text + image (visual)**. Methods that only *solve* problems are excluded; methods that solve are mentioned only when they are also generators (AlphaGeometry, AlphaProof's training-time generation, FunSearch).
>
> Companion to `AVAILABLE_SOLUTIONS.md` (full inventory of what is shippable). This doc ranks *what is the best generator for each generation sub-goal*, with concrete numbers.
>
> **Snapshot date.** Late 2025 / early 2026.

---

## Table of Contents

1. Quick verdict by generation target
2. Text question generation — by sub-goal
3. Visual / multimodal question generation — by sub-goal
4. Diagram-synthesis pathways (the multimodal-generation gap)
5. Cross-cutting generation patterns
6. Generation-side evaluation
7. The two "non-existent SOTAs" — proposal opportunities
8. References

---

## 1. Quick verdict by generation target

| If you want to generate… | Best current method |
|---------------------------|--------------------|
| **Text — Olympiad-level training problems** | **MathSmith** |
| **Text — Olympiad with rationale grounding** | **PromptCoT** (only released, off-the-shelf MPG model) |
| **Text — atom-level recombination at scale** | **CogAtom** |
| **Text — open-only, no GPT-4 teacher** | **ScaleQuest** |
| **Text — RL-shaped from a one-line task definition** | **Synthetic Data RL** |
| **Text — programmatically verifiable substrate** | **TemplateGSM** |
| **Text — RL-curated for downstream RLVR** | **Big-Math-RL-Verified** |
| **Text — educational alignment with multi-dim objectives** | **EQPR** (MCTS plan-evaluate-optimise) |
| **Text — production-deployed isomorphic variants** | **CBIT** (only one with real classroom evidence) |
| **Text — extreme difficulty via OOD skill pairs** | **MATH²** |
| **Text — innovative (not just isomorphic) variants** | **Sun 2026** multi-role IMPG |
| **Visual — entire automatic data engine for math + diagrams** | **MAVIS** |
| **Visual — geometry-specific NL+diagram generation** | **G-LLaVA** (Geo170k pipeline) |
| **Visual — single LMM that does generation + solving** | **COMET** |
| **Visual — formal-symbolic problem + proof generation** | **AlphaGeometry** (synthetic 1B diagrams) |
| **Visual — diagram code synthesis** | **DeTikZify** + **MagicGeo** |
| **Discovery-style new problem/object generation** | **FunSearch / AlphaEvolve** |
| **Difficulty-calibrated generation (target IRT band)** | ***none currently*** — Easy2Hard-Bench is the only IRT scaffold; no generator integrates it |
| **Image-grounded verified multimodal generation** | ***none currently*** — proposal opportunity |
| **NL-MPG with autoformalised Lean output** | ***none currently*** — proposal opportunity |

---

## 2. Text question generation — by sub-goal

| Goal | SOTA | Output specifics | Source |
|------|------|------------------|--------|
| **Hardest training problems (AIME-class)** | **MathSmith** | Generates problems from PlanetMath concept-explanation pairs via SFT cold-start (8k GPT-4o samples) + GRPO with composite reward (structural / complexity / consistency). Downstream: Qwen3-8B long-CoT reaches **AIME-2024 76.7%, AIME-2025 70.0%, OlympiadBench 68.8%**. +9.8–18.1% relative over PromptCoT on hard. | [arXiv 2508.05592](https://arxiv.org/html/2508.05592v1) |
| **Olympiad with rationale grounding** | **PromptCoT** | Concept→rationale→problem. Variational dual likelihood `q*(z\|c,x) ∝ p(x\|z,c)·p(z\|c)`. **The only released, off-the-shelf MPG model on HF.** Downstream PromptCoT-DS-7B AIME-2024 60.0% (vs DS-R1-Distill-Qwen-7B 43.3%). PromptCoT-Qwen-7B MATH-500 84.0%. | [arXiv 2503.02324](https://arxiv.org/abs/2503.02324) · [HF model](https://huggingface.co/xl-zhao/PromptCoT-Problem-Generation-Model) |
| **Atom-level recombination at scale** | **CogAtom** | 9,403 seed problems → 44,117 atoms. Cognitive Association Graph with diversity-promoting random walk + 3 transfer operators (bridge replacement, counterfactual perturbation, path extension). Scales to **1.6M problems**. Downstream: MATH-500 **90.8%** (DS-R1-Distill-Qwen-7B), AIME-2024 33% with 1.6M data. | [arXiv 2509.17318](https://arxiv.org/abs/2509.17318) |
| **Open-only, no GPT-4 teacher** | **ScaleQuest** | 7B-only generator via QFT (Question Fine-Tuning, solver→generator) + QPO (Question Preference Optimization, DPO). 1M problem-solution pairs. Downstream **GSM8K 91.7%, MATH 72.0%**. Beats Self-Instruct (85.1%), TarGen (89.1%), SynthLLM (90.1%). | ACL 2024 |
| **Task-definition-only RL** | **Synthetic Data RL** | Task spec + retrieved docs → Q–A pairs → difficulty adaptation by LLM rewriter (harder for solved, easier for unsolved) → top-M selection by pass rate → GRPO. Qwen-2.5-7B: **+29.2 pp absolute on GSM8K** (91.7% vs 88.8%). Cross-domain: MedQA 64.5%, CFA-finance 73.2%, CQA-law 92.4%. | [arXiv 2505.17063](https://arxiv.org/abs/2505.17063) |
| **Programmatically verifiable substrate** | **TemplateGSM** | GPT-4 authors meta-templates (parameterised generator programs); each template produces unbounded instances with programmatic answers. **7M+ GSM-style problems** with 100% verifiable solutions. RLVR substrate. | [arXiv 2411.18104](https://arxiv.org/abs/2411.18104) |
| **RL-curated for downstream RLVR** | **Big-Math-RL-Verified** | 250k+ problems with three desiderata: uniquely verifiable, open-ended, closed-form. Includes 47k MCQ-to-open-ended *reformulations*. Manually filtered. | [arXiv 2502.17387](https://arxiv.org/abs/2502.17387) · [HF dataset](https://huggingface.co/datasets/SynthLabsAI/Big-Math-RL-Verified) |
| **Educational alignment** | **EQPR** | MCTS plan-evaluate-optimise. State = candidate question; action = improvement op (e.g., "increase real-world relevance"). EduMath: 16k problems annotated on 5 dimensions (concept, core quality, core ability, Bloom, context) at 95.2% accuracy. EduMath-CQ on DeepSeek-V3: **WR 46.23%**, PR 43.11%, solvability 91.73%. | [arXiv 2506.00963](https://arxiv.org/abs/2506.00963) |
| **Production-deployed isomorphic variants** | **CBIT** | Two-stage decomposition: meta-level **generator program** (LLM authors), template-based selective variation (deterministic instantiation). **Production**: 6,732 learners, 187k interactions, **0.187% error vs experts 0.227%** (17.8% relative reduction). $0.71/1000 problems at K=100. | [arXiv 2511.07932](https://arxiv.org/abs/2511.07932) |
| **OOD skill-pair extreme difficulty** | **MATH²** | Forces *pairs of unrelated skills* into one problem — out-of-distribution by construction. Models score lower on MATH² than MATH; useful as in-context examples to push solvers. | [arXiv 2407.21009](https://arxiv.org/abs/2407.21009) |
| **Innovative (not isomorphic) variants** | **Sun 2026** | Multi-role: sampler / generator / evaluator / state machine / memory. DAPS (Data-driven Association-Guided Path Sampling). Improved difficulty model. CPT → SFT → GRPO. Apprentice distillation. Releases HSM3K-CN (Chinese high-school). Defines IMPG at the *innovative* level distinct from CBIT's isomorphic. | arXiv 2026 |
| **Multi-agent rephrasing** | **AgenticMath** | Multi-agent system: seed filter → agentic question rephrase → CoT augment → QA evaluation. | [arXiv 2510.19361](https://arxiv.org/abs/2510.19361) |
| **Largest commercial-permissive corpus** | **OpenMathInstruct-2** | 14M (≈600k unique) Llama-3.1-405B-generated. Solution augmentation + problem-solution augmentation. +15.9 pp MATH on Llama-3.1-8B. | [arXiv 2410.01560](https://arxiv.org/pdf/2410.01560) |

---

## 3. Visual / multimodal question generation — by sub-goal

The thinnest area. Most "multimodal MPG" actually generates *text* given a pre-existing image. Truly generating *both* the problem text and a faithful diagram is largely unsolved.

### 3.1 Full multimodal generators (text + diagram together)

| Goal | SOTA | Output specifics | Source |
|------|------|------------------|--------|
| **Automatic data engine producing visual math problems with CoT** | **MAVIS** | Diagrams generated via Python Matplotlib over predetermined templates (plane geometry / analytic geometry / function plots). Independent of human intervention and GPT API. **Datasets released**: MAVIS-Caption (558K diagram-caption pairs), MAVIS-Instruct (**834K visual math problems with CoT rationales**). Four-stage training: CLIP-Math vision encoder → LLM alignment → instruction tuning → DPO. **MAVIS-7B beats open 7Bs by +9.3%, beats LLaVA-NeXT-110B by +6.9% on MathVerse**. Adopted by LLaVA-OneVision. | [arXiv 2407.08739](https://arxiv.org/html/2407.08739v2) · [GitHub](https://github.com/ZrrSkywalker/MAVIS) |
| **Geometry-specific NL+diagram generation** | **G-LLaVA / Geo170k** | 170k geometric image-caption + Q-A pairs. **G-LLaVA-7B surpasses GPT-4V on MathVista geometry**; G-LLaVA-13B +27.4 over LLaVA-13B on geometry. | [GitHub](https://github.com/pipilurj/G-LLaVA) · ICLR 2025 |
| **Single LMM that does generation + solving** | **COMET** | Three-stage Cone-of-Experience tuning (symbolic → iconic → direct). Releases CMM12K (12k Chinese multimodal). **Only paper in the seed list that is a true multimodal MPG generator.** | [arXiv 2407.11315](https://arxiv.org/abs/2407.11315) |
| **Bootstrapping visual math model** | **Math-LLaVA** | 360k QA on 40k images. | [arXiv 2406.17294](https://arxiv.org/html/2406.17294v1) |
| **Geometry with meta in-context learning** | **Geo-LLaVA** | Meta-ICL adaptation for geometry. | [arXiv 2412.10455](https://arxiv.org/abs/2412.10455) |

### 3.2 Multimodal bases (use as the foundation for your own generator)

| Goal | SOTA | Notes | Source |
|------|------|-------|--------|
| **Best general-purpose multimodal base for math** | **InternVL3.5-8B / 78B** | **+16% reasoning over InternVL3** on MathVista / MathVision / MathVerse / DynaMath / We-Math / LogicVista | [arXiv 2508.18265](https://arxiv.org/html/2508.18265v1) · [blog](https://internvl.github.io/blog/2025-08-26-InternVL-3.5/) |
| **Strongest open multimodal that matches GPT-4o** | **Qwen2.5-VL / Qwen3-VL** | Matches GPT-4o + Claude 3.5 Sonnet on document + diagram tasks | [arXiv 2502.13923](https://arxiv.org/pdf/2502.13923) · [arXiv 2511.21631](https://arxiv.org/abs/2511.21631) |
| **Multimodal step-level verifier** | **VisualPRM (InternVL)** | Multimodal Process Reward Model — score reasoning steps on visual problems | [InternVL blog](https://internvl.github.io/blog/2025-03-13-VisualPRM/) |

### 3.3 Most diagnostic multimodal evaluation

| Benchmark | What it shows | Source |
|-----------|---------------|--------|
| **MathVerse** | **Most MLLMs score 5%+ HIGHER without the visual input** — they don't actually see diagrams. The most discriminating multimodal-math benchmark. | [Project](https://mathverse-cuhk.github.io/) · ECCV 2024 |
| **MathVista** | 6,141 examples from 28 datasets + 3 new. GPT-4V was 49.9% at release. | [arXiv 2310.02255](https://arxiv.org/abs/2310.02255) |
| **MATH-V (MATH-Vision)** | NeurIPS 2024 | [GitHub](https://github.com/mathllm/MATH-V) |
| **We-Math** | Used in InternVL3.5 evaluation | n/a |
| **DynaMath** | Dynamic / parameterised multimodal eval | n/a |
| **MV-MATH** | Multi-image-context math | [CVPR 2025](https://openaccess.thecvf.com/content/CVPR2025/papers/Wang_MV-MATH_Evaluating_Multimodal_Math_Reasoning_in_Multi-Visual_Contexts_CVPR_2025_paper.pdf) |

**Important**: every multimodal *math* benchmark above is *evaluation*-side. There is no community benchmark for evaluating multimodal math problem **generators** as of late 2025.

### 3.4 Symbolic / formal visual generation (an alternative path)

| Goal | SOTA | Output specifics |
|------|------|------------------|
| **Olympiad-level synthetic geometry with formal proofs** | **AlphaGeometry / AlphaGeometry 2** | **Generated 1 BILLION random diagrams** of geometric objects; combined primitive steps (lines/circles/angles) into millions of novel theorem statements; symbolic deduction engine produces proofs; works backwards to find auxiliary constructs. **DSL with 757-token vocabulary**. Solved IMO 2024 P4. | [Nature 2024](https://www.nature.com/articles/s41586-023-06747-5) · [DeepMind blog](https://deepmind.google/discover/blog/alphageometry-an-olympiad-level-ai-system-for-geometry/) |
| **Discovery-style new mathematical objects** | **FunSearch / AlphaEvolve** | LLM proposes Python functions; evaluator rejects bad ones; evolutionary population search. **Discovered new cap-set construction** beyond prior best (extremal combinatorics) and improved bin-packing heuristics. AlphaEvolve (May 2025) extends to whole codebases via Gemini Flash + Pro ensemble. | [Nature 2023](https://www.nature.com/articles/s41586-023-06924-6) · [GitHub](https://github.com/google-deepmind/funsearch) |
| **Self-generated training-time variations** | **AlphaProof** | Trained on millions of problems; **training loop active during IMO 2024 contest** generating self-variations of contest problems. Silver medal, 28/42, 4/6 problems. | [Nature 2025](https://www.nature.com/articles/s41586-025-09833-y) |

---

## 4. Diagram-synthesis pathways — the multimodal-generation gap

If you want to generate *new* mathematically faithful diagrams (not just reuse images), three pathways exist. None has produced an end-to-end MPG system, but they are the building blocks the proposal can combine.

### 4.1 LLM-generated diagram code (TikZ / Asymptote / PGF)

| System | Strength | Source |
|--------|----------|--------|
| **DeTikZify** (NeurIPS 2024) | Synthesises graphics programs for scientific visualisations. **Substantially outperforms GPT-4V and Claude 3 at TikZ generation.** | [NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/file/9a8d52eb05eb7b13f54b3d9eada667b7-Paper-Conference.pdf) |
| **DaTikZ + LLaMA fine-tune** | 120k paired TikZ + captions; fine-tuned LLaMA produces figures more human-like than GPT-4 / Claude 2. | [arXiv 2310.00367](https://arxiv.org/pdf/2310.00367) |
| **MagicGeo** (training-free) | Text-guided geometric diagram generation. Uses point coordinates + LLM zero-shot code generation; no fine-tuning. Maintains structural clarity and high text-fidelity. | [arXiv 2502.13855](https://arxiv.org/html/2502.13855) |
| **vTikZ benchmark** | First benchmark for TikZ code customisation with visual outcome preservation. | [arXiv 2505.04670](https://arxiv.org/abs/2505.04670) |
| **DiagramIR** | Automatic pipeline for **educational math diagram evaluation** via TikZ→IR back-translation. | [arXiv 2511.08283](https://arxiv.org/html/2511.08283) |

**Why this path matters for visual MPG**: TikZ/Asymptote compile *deterministically*. The compiled image is mathematically faithful by construction. **This is the closest thing to programmatic verification for visual problems.** No published math-problem-generator integrates this — it is the cleanest novelty handle in §7.

### 4.2 Template-based diagram generation (Matplotlib / DSL)

- **MAVIS**: Python Matplotlib over predetermined templates (plane geometry / analytic geometry / function plots).
- **AlphaGeometry**: a custom 757-token DSL specifying geometric primitives.

Strength: programmatic correctness. Weakness: limited diagram diversity (templates / DSL bound).

### 4.3 Pure image generation (DALL-E / FLUX / SD)

**Not recommended** for math. Pixel-space generators do not preserve mathematical relationships (angle equality, parallel lines, function shape). No published math MPG system uses pixel-space generators. Use only for *decorative* illustrations, never for the mathematical content.

---

## 5. Cross-cutting generation patterns

These are the recurring building blocks. The strongest generators combine multiple.

| Pattern | Best exemplar | Why it works |
|---------|---------------|--------------|
| **Concept → rationale → problem** | PromptCoT | Theoretical grounding (variational dual likelihood); ablation: removing rationale costs **−16.7 pp on AIME** |
| **Atom graph + walk + recombination** | CogAtom | Native difficulty control via atom-chain length; diversity by construction |
| **Forward primitive synthesis from contamination-free seed** | MathSmith (PlanetMath) | Avoids GSM8K/MATH/AIME leakage |
| **Meta-level generator program (LLM authors a generator)** | CBIT, TemplateMath | Programmatic verification baked in |
| **Bidirectional NL ↔ formal with rejection sampling** | OptMATH | Round-trip verification |
| **Solver → generator (QFT/QPO)** | ScaleQuest | Eliminates GPT-4 dependence |
| **Task-definition-only with pass-rate curriculum** | Synthetic Data RL | Minimal human input |
| **Multi-role with apprentice distillation** | Sun 2026 | Self-evolving |
| **MCTS plan-evaluate-optimise** | EQPR | Multi-dim educational objectives |
| **OOD skill pair** | MATH² | Exits the seed distribution |
| **Symbolic primitive sampling + deduction (formal)** | AlphaGeometry | 1B diagrams generated |
| **LLM-as-mutation in evolutionary search + verifier** | FunSearch / AlphaEvolve | Produces *novel mathematics*, not just novel problems |
| **Automatic data engine independent of GPT API** | MAVIS | Visual MPG at scale |
| **GRPO with composite reward (struct + complexity + consistency)** | MathSmith | RL shaping for difficulty |

---

## 6. Generation-side evaluation

The field is *evaluation-immature for generators*. There is no shared multi-dimensional benchmark.

| Approach | SOTA | Notes |
|----------|------|-------|
| **Multi-dimensional educational** | **EQGEVAL** (in EQPR) | Three dimensions: solvability + pass-rate (educational alignment) + win-rate. Closest community standard for **generators**. | [arXiv 2506.00963](https://arxiv.org/abs/2506.00963) |
| **Capability training proxy** | Fine-tune small solver on N=1000 generated problems → measure AIME / MATH delta vs NuminaMath | De facto standard; not yet a shared benchmark |
| **Creativity ceiling probe** | **DeepMath-Creative** | 179 constructive problems. **O3 Mini ~ 70% on basic undergrad; collapses on harder.** Authors interpret as "recombination of memorised patterns." | [arXiv 2505.08744](https://arxiv.org/abs/2505.08744) |
| **Difficulty calibration** | **Easy2Hard-Bench** | IRT / Glicko-2 calibrated; the only psychometric scaffold. **No MPG paper integrates this** — open opportunity. | [arXiv 2409.18433](https://arxiv.org/abs/2409.18433) |
| **Contamination resistance** | **GSM-Symbolic** + **MATH²** | Symbolic re-instantiation reveals leakage on every one of 25 SOTA models. | [arXiv 2410.05229](https://arxiv.org/html/2410.05229v1) · [arXiv 2407.21009](https://arxiv.org/abs/2407.21009) |
| **Multimodal generation eval** | **none** | No benchmark for evaluating multimodal *generators* as of late 2025 | — |

---

## 7. The two "non-existent SOTAs" — proposal opportunities

Two concrete novelty handles where there is *no current SOTA* and a rigorous proposal can plausibly create one.

### 7.1 **Multimodal MPG generator with image-grounded verification**

**State now.** COMET is the only multimodal MPG generator. MAVIS is the best automatic data *engine* (template-based diagrams via Matplotlib). G-LLaVA, Math-LLaVA, Geo-LLaVA are mostly *solvers* with data engines attached. Frontier multimodal LLMs (Qwen2.5-VL, InternVL3.5, GPT-4o, Gemini 2.5) can be *prompted* to generate problems but with no verification of diagram fidelity.

**What is missing.** No published method does for MathVista / MathVerse what MathSmith did for AIME — produces a generator whose output trains a solver to a measurable downstream lift on multimodal benchmarks. **Image-grounded verification is unsolved**: how do you check that the diagram correctly depicts the problem and admits the stated answer?

**Path to claim SOTA.**

1. **TikZ-code-as-output**: instead of generating an image, generate TikZ/Asymptote code (DeTikZify shows this is feasible at SOTA quality).
2. **Compile deterministically** to image; solve constraints symbolically (point coordinates, MagicGeo-style) to verify the diagram is geometrically faithful.
3. **DiagramIR-style back-translation** of the generated TikZ to an intermediate representation, against which automatic checks run.
4. **GRPO-style RLVR** with a composite reward: (a) text problem solver-consensus, (b) compiled-diagram correctness via DiagramIR, (c) MathVerse-style downstream lift on a small held-out solver.
5. **Validate** by training a solver (LLaVA-OneVision class) on the generated corpus and measuring MathVerse / MathVista delta vs MAVIS-Instruct.

### 7.2 **NL-MPG with autoformalised Lean output**

**State now.** PromptCoT / CogAtom / MathSmith produce NL problems. Goedel-Prover-V2 / AlphaProof produce Lean proofs. **No published method generates an NL problem AND its Lean 4 statement, then verifies via Lean.** Goedel-Prover-V2's *scaffolded data synthesis* (mining failing subgoals as easier theorems) is structurally a problem-generation pattern; nobody has connected it back to NL generators.

**Path to claim SOTA.**

1. PromptCoT-style concept-rationale-problem with an additional `<lean_statement>` output head.
2. SFT data: pair NL theorem statements with PROOFWALA + ProofNet Lean statements (autoformalisation pairs).
3. Verify with Lean's `extract_goal` (well-formed statement) and full Lean proof search via Goedel-Prover for trickier cases.
4. RLVR reward: (a) Lean statement type-checks, (b) Lean proof exists with bounded search budget, (c) NL solver-consensus.
5. **Result**: a generator whose problems carry formal verification by construction. Strongest possible verifier.

---

## 8. References

> Full bibliography in `LITERATURE_REVIEW.md` §19. Below are only the works cited as SOTA above.

### Text generation methods

- **MathSmith** — [arXiv 2508.05592](https://arxiv.org/html/2508.05592v1)
- **PromptCoT** — [arXiv 2503.02324](https://arxiv.org/abs/2503.02324) · [HF model](https://huggingface.co/xl-zhao/PromptCoT-Problem-Generation-Model) · [GitHub](https://github.com/zhaoxlpku/PromptCoT)
- **CogAtom** — [arXiv 2509.17318](https://arxiv.org/abs/2509.17318)
- **ScaleQuest** — ACL 2024
- **Synthetic Data RL** — [arXiv 2505.17063](https://arxiv.org/abs/2505.17063) · [GitHub](https://github.com/gydpku/Data_Synthesis_RL)
- **TemplateMath / TemplateGSM** — [arXiv 2411.18104](https://arxiv.org/abs/2411.18104) · [GitHub](https://github.com/iiis-ai/TemplateMath)
- **Big-Math-RL-Verified** — [arXiv 2502.17387](https://arxiv.org/abs/2502.17387) · [HF dataset](https://huggingface.co/datasets/SynthLabsAI/Big-Math-RL-Verified)
- **EQPR** — [arXiv 2506.00963](https://arxiv.org/abs/2506.00963)
- **CBIT** — [arXiv 2511.07932](https://arxiv.org/abs/2511.07932)
- **MATH²** — [arXiv 2407.21009](https://arxiv.org/abs/2407.21009)
- **Sun 2026** — multi-role IMPG framework
- **AgenticMath** — [arXiv 2510.19361](https://arxiv.org/abs/2510.19361)
- **OpenMathInstruct-2** — [arXiv 2410.01560](https://arxiv.org/pdf/2410.01560)

### Multimodal generation methods

- **MAVIS** — [arXiv 2407.08739](https://arxiv.org/html/2407.08739v2) · [GitHub](https://github.com/ZrrSkywalker/MAVIS)
- **G-LLaVA** — [GitHub](https://github.com/pipilurj/G-LLaVA) · ICLR 2025
- **COMET** — [arXiv 2407.11315](https://arxiv.org/abs/2407.11315)
- **Math-LLaVA** — [arXiv 2406.17294](https://arxiv.org/html/2406.17294v1)
- **Geo-LLaVA** — [arXiv 2412.10455](https://arxiv.org/abs/2412.10455)

### Multimodal bases

- **InternVL3.5** — [arXiv 2508.18265](https://arxiv.org/html/2508.18265v1) · [blog](https://internvl.github.io/blog/2025-08-26-InternVL-3.5/)
- **Qwen2.5-VL** — [arXiv 2502.13923](https://arxiv.org/pdf/2502.13923) · **Qwen3-VL** — [arXiv 2511.21631](https://arxiv.org/abs/2511.21631)
- **VisualPRM** — [InternVL blog](https://internvl.github.io/blog/2025-03-13-VisualPRM/)

### Multimodal evaluation

- **MathVerse** — [Project](https://mathverse-cuhk.github.io/) · ECCV 2024
- **MathVista** — [arXiv 2310.02255](https://arxiv.org/abs/2310.02255)
- **MATH-Vision** — [GitHub](https://github.com/mathllm/MATH-V)
- **MV-MATH** — [CVPR 2025](https://openaccess.thecvf.com/content/CVPR2025/papers/Wang_MV-MATH_Evaluating_Multimodal_Math_Reasoning_in_Multi-Visual_Contexts_CVPR_2025_paper.pdf)

### Diagram synthesis

- **DeTikZify** — [NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/file/9a8d52eb05eb7b13f54b3d9eada667b7-Paper-Conference.pdf)
- **DaTikZ + LLaMA fine-tune** — [arXiv 2310.00367](https://arxiv.org/pdf/2310.00367)
- **MagicGeo** (training-free) — [arXiv 2502.13855](https://arxiv.org/html/2502.13855)
- **vTikZ benchmark** — [arXiv 2505.04670](https://arxiv.org/abs/2505.04670)
- **DiagramIR** — [arXiv 2511.08283](https://arxiv.org/html/2511.08283)

### Symbolic / formal visual generation

- **AlphaGeometry** — [Nature 2024](https://www.nature.com/articles/s41586-023-06747-5) · [DeepMind blog](https://deepmind.google/discover/blog/alphageometry-an-olympiad-level-ai-system-for-geometry/)
- **AlphaProof + AlphaGeometry 2** — [Nature 2025](https://www.nature.com/articles/s41586-025-09833-y)
- **FunSearch** — [Nature 2023](https://www.nature.com/articles/s41586-023-06924-6) · [GitHub](https://github.com/google-deepmind/funsearch)
- **AlphaEvolve** — DeepMind, May 2025

### Calibration / contamination / evaluation

- **Easy2Hard-Bench** — [arXiv 2409.18433](https://arxiv.org/abs/2409.18433)
- **GSM-Symbolic** — [arXiv 2410.05229](https://arxiv.org/html/2410.05229v1)
- **DeepMath-Creative** — [arXiv 2505.08744](https://arxiv.org/abs/2505.08744)

### For the "Lean bridge" opportunity

- **Goedel-Prover-V2** — [arXiv 2508.03613](https://arxiv.org/pdf/2508.03613) · [GitHub](https://github.com/Goedel-LM/Goedel-Prover-V2)
- **PROOFWALA** — [arXiv 2502.04671](https://arxiv.org/pdf/2502.04671)
- **ProofNet** — [arXiv 2302.12433](https://ar5iv.labs.arxiv.org/html/2302.12433)
- **LeanDojo** — [Project](https://leandojo.org/leandojo.html)

---

*Companion documents: `papers.md` · `RESEARCH.md` · `LITERATURE_REVIEW.md` · `TRAINING_SLM_FOR_MPG.md` · `AVAILABLE_SOLUTIONS.md`.*
