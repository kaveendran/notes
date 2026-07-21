# Currently Available Solutions for Mathematical Problem Generation

> Inventory of what is *actually shippable today* — open-weight models, open datasets, runnable pipelines, deployed products, and closed APIs — for both **text-only** and **text+image** mathematical problem generation. Snapshot as of late 2025 / early 2026.

**Legend.** 🔓 open-weight model · 📦 open dataset · 🛠 open code/pipeline · 💰 closed API · 🏢 production EdTech · 🔬 research prototype · 🖼 multimodal

---

## Table of Contents

1. Released MPG generator models (off-the-shelf)
2. Open base models for fine-tuning
3. Open datasets you can use directly
4. Open generation pipelines (runnable code)
5. Closed APIs that can act as generators
6. Multimodal-specific solutions (text + image)
7. Formal-proof generation systems
8. Verifiers and supporting infrastructure
9. EdTech production systems
10. Capability summary matrix
11. What is *not* available — the gaps

---

## 1. Released MPG generator models — off-the-shelf

These are models you can download today and use for problem generation directly.

| 🔓 Model | Where | Trains on | Output |
|----------|-------|-----------|--------|
| **PromptCoT-Problem-Generation-Model** | [HuggingFace `xl-zhao/PromptCoT-Problem-Generation-Model`](https://huggingface.co/xl-zhao/PromptCoT-Problem-Generation-Model) | Olympiad concept-rationale-problem triples | Olympiad-level problems with solutions |
| **PromptCoT 2.0** (released as dataset) | [HuggingFace papers/2509.19894](https://huggingface.co/papers/2509.19894) | EM-style concept → rationale → problem | 4.8M prompts + GPT-OSS-120B responses |
| **MathSmith model** | Repository associated with [arXiv 2508.05592](https://arxiv.org/html/2508.05592v1) | PlanetMath cold-start + GRPO | Hard problems (AIME-level) |
| **CogAtom-trained models** | Linked from [arXiv 2509.17318](https://arxiv.org/abs/2509.17318) | Atom-graph synthesis | Olympiad-difficulty problems |

**Practical note.** PromptCoT is the only production-ready, off-the-shelf MPG model on HuggingFace as of Q4 2025. Most other "generators" require running the seed paper's pipeline yourself.

---

## 2. Open base models for fine-tuning

Math-pretrained foundation models you can build on:

### 2.1 Text-only math bases

| 🔓 Model | Size | Notes |
|----------|------|-------|
| **Qwen2.5-Math-1.5B / 7B / 72B** | 1.5–72B | [Qwen team blog](https://qwenlm.github.io/blog/qwen2.5-math/) · Self-improvement pipeline; CoT + tool-use; Chinese + English |
| **DeepSeek-Math-7B** | 7B | [GitHub](https://github.com/deepseek-ai/deepseek-math) · DeepSeek-Coder-v1.5 + 500B math tokens |
| **Llemma-7B / 34B** | 7B / 34B | [arXiv 2310.10631](https://arxiv.org/abs/2310.10631) · Code Llama + Proof-Pile-2 (55B); strong for formal |
| **DeepSeek-R1-Distill-Qwen-1.5B / 7B / 14B / 32B** | 1.5–32B | Long-CoT reasoning distilled; AIME-2024 28.9% (1.5B), 55.5% (7B) |
| **DeepSeek-R1-Distill-Llama-8B / 70B** | 8B / 70B | Same family on Llama backbones |
| **Phi-3-Math / Phi-4** | 3.8B / 14B | Microsoft; compact; English-strong |
| **Qwen3 / Qwen3-Math** | various | [Qwen3 technical report](https://arxiv.org/pdf/2505.09388) |

### 2.2 Multimodal bases (for text + image MPG) 🖼

| 🔓 Model | Size | Notes |
|----------|------|-------|
| **Qwen2.5-VL-3B / 7B / 72B** | 3–72B | [Tech report arXiv 2502.13923](https://arxiv.org/pdf/2502.13923) · Strong on diagrams & OCR; matches GPT-4o on many tasks |
| **Qwen3-VL** | various | [arXiv 2511.21631](https://arxiv.org/abs/2511.21631) · Newer, stronger reasoning |
| **InternVL3 / 3.5** | 1B–78B | [InternVL3 blog](https://internvl.github.io/blog/2025-04-11-InternVL-3.0/) · [InternVL3.5](https://internvl.github.io/blog/2025-08-26-InternVL-3.5/) · +16% reasoning over InternVL3; benchmarked on MathVista/MathVision/MathVerse/DynaMath/WeMath |
| **LLaVA-OneVision** | 0.5–72B | Adopted MAVIS-Instruct as training data; SOTA on MathVerse / MathVista |
| **Phi-3.5-Vision** | 4.2B | Compact multimodal |

---

## 3. Open datasets you can use directly

### 3.1 Text-only training corpora 📦

| Corpus | Size | Source | Best for |
|--------|------|--------|----------|
| **OpenMathInstruct-2** | 14M (≈600k unique) | [arXiv 2410.01560](https://arxiv.org/pdf/2410.01560) · Llama-3.1-405B generated · NVIDIA | Largest commercial-permissive math SFT |
| **NuminaMath** | 860k | Competition problems · GPT-4o-derived | Olympiad-level SFT (restrictive licence) |
| **TemplateGSM** | 7M | [arXiv 2411.18104](https://arxiv.org/abs/2411.18104) · GPT-4 meta-templates | Verifiable GSM-style for RLVR |
| **Big-Math-RL-Verified** | 250k+ | [arXiv 2502.17387](https://arxiv.org/abs/2502.17387) · [HF dataset](https://huggingface.co/datasets/SynthLabsAI/Big-Math-RL-Verified) | Curated specifically for RL |
| **OpenR1-Math-220k** | 220k | R1-distilled reasoning traces over NuminaMath | Long-CoT RL data |
| **OpenMathReasoning** | varies | [NeMo-Skills release](https://nvidia.github.io/NeMo-Skills/releases/openmathreasoning/) | Training mid-large reasoning models |
| **Mixture-of-Thoughts** | 350k | HuggingFace · math + code + science | Multi-domain reasoning |
| **MetaMathQA** | ~395k | GPT-4 question bootstrapping | Standard SFT baseline |
| **MMIQC** | mixed | [arXiv 2401.09003](https://arxiv.org/html/2401.09003) · IQC + RS | Beats MetaMathQA |
| **DART-Math** | difficulty-aware | Difficulty-aware rejection tuning | Strong on hard problems |
| **MATH²** | small | [arXiv 2407.21009](https://arxiv.org/abs/2407.21009) · OOD skill pairs | Hard-difficulty validation |
| **PromptCoT 2.0** | 4.8M | [HF papers/2509.19894](https://huggingface.co/papers/2509.19894) | Concept-rationale-problem prompts |
| **HSM3K-CN** | n/a | Sun 2026 | Chinese high-school math |
| **EduMath** | 16k | EQPR (ACL 2025) · 5 educational dimensions | Educational alignment |

### 3.2 Math pretraining corpora 📦

| Corpus | Tokens |
|--------|--------|
| **OpenWebMath** | 14.7B · [GitHub](https://github.com/keirp/OpenWebMath) |
| **MathPile** | 9.5B · [GitHub](https://github.com/GAIR-NLP/MathPile) |
| **Proof-Pile-2** | 55B · Llemma project |
| **AutoMathText-V2** | 2.46T · [Project page](https://iiis-ai.github.io/AutoMathText-V2/) |

### 3.3 Multimodal training datasets 🖼📦

| Corpus | Size | Source |
|--------|------|--------|
| **Geo170k** | 170k geometry image-caption + Q-A pairs | G-LLaVA project · [GitHub](https://github.com/pipilurj/G-LLaVA) |
| **MAVIS-Instruct** | 900k visual math problems with CoT rationales | [GitHub](https://github.com/ZrrSkywalker/MAVIS) · [arXiv 2407.08739](https://arxiv.org/html/2407.08739v1) |
| **MAVIS-Caption** | math image-caption pairs | MAVIS project |
| **CMM12K** | 12k Chinese multimodal | COMET · [arXiv 2407.11315](https://arxiv.org/abs/2407.11315) |
| **Math-LLaVA training data** | 360k QA on 40k images | [arXiv 2406.17294](https://arxiv.org/html/2406.17294v1) |

### 3.4 Multimodal evaluation benchmarks 🖼📦

| Benchmark | Size | Purpose |
|-----------|------|---------|
| **MathVista** | 6,141 | [arXiv 2310.02255](https://arxiv.org/abs/2310.02255) · 28 datasets + 3 new (IQTest, FunctionQA, PaperQA); GPT-4V 49.9% best |
| **MathVerse** | 2,612 problems × 6 versions = 15K | [Project](https://mathverse-cuhk.github.io/) · [ECCV 2024](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/01270.pdf) · Tests whether MLLMs *see* diagrams |
| **MATH-V (MATH-Vision)** | n/a | NeurIPS 2024 · [GitHub](https://github.com/mathllm/MATH-V) |
| **We-Math** | n/a | Used in InternVL3.5 evaluation |
| **DynaMath** | n/a | Dynamic/parameterised multimodal eval |
| **MV-MATH** | n/a | [CVPR 2025](https://openaccess.thecvf.com/content/CVPR2025/papers/Wang_MV-MATH_Evaluating_Multimodal_Math_Reasoning_in_Multi-Visual_Contexts_CVPR_2025_paper.pdf) · Multi-image contexts |
| **MMMU** | 11K | Massive multi-discipline · [Project](https://mmmu-benchmark.github.io/) |
| **GeoQA** | n/a | Geometry problem-answer pairs |
| **LogicVista** | n/a | Logical-visual reasoning |

**Important.** All multimodal *math* benchmarks are *evaluation*-side. There is no community benchmark for evaluating multimodal math problem **generators** as of late 2025.

### 3.5 Capability benchmarks (text-only) 📦

| Benchmark | Size | Purpose |
|-----------|------|---------|
| **GSM8K** | 8.5K | Grade-school MWP |
| **MATH / MATH-500** | 12K / 500 | Mid-difficulty |
| **AIME-2024 / 2025** | 30/yr | Olympiad-level high school |
| **OlympiadBench** | ~8K | Olympiad |
| **MGSM** | 250 × 10 langs | Multilingual GSM |
| **GSM-Symbolic** | parametric | Apple's contamination-resistant variant · [arXiv 2410.05229](https://arxiv.org/html/2410.05229v1) |
| **Easy2Hard-Bench** | 6 datasets | IRT/Glicko-2 calibrated · [arXiv 2409.18433](https://arxiv.org/abs/2409.18433) |
| **DeepMath-Creative** | 179 | Creativity ceiling · [arXiv 2505.08744](https://arxiv.org/abs/2505.08744) |
| **MathArena** | live | Olympiad arena |
| **MathEval** | 22 datasets | Comprehensive |
| **EQGEVAL** (in EQPR) | n/a | Generation-side evaluation (education) |

---

## 4. Open generation pipelines — runnable code

### 4.1 Text-only MPG pipelines 🛠

| Pipeline | Repo | Approach |
|----------|------|----------|
| **PromptCoT** | [GitHub zhaoxlpku/PromptCoT](https://github.com/zhaoxlpku/PromptCoT) · [inclusionAI fork](https://github.com/inclusionAI/PromptCoT) | Concept → rationale → problem |
| **CogAtom** | [GitHub Icarus-1111/CogAtom](https://github.com/Icarus-1111/CogAtom) (linked from EMNLP paper) | Cognitive atom graph + walk |
| **TemplateMath** | [GitHub iiis-ai/TemplateMath](https://github.com/iiis-ai/TemplateMath) | Parameterised meta-templates |
| **MathSmith** | linked from [arXiv 2508.05592](https://arxiv.org/html/2508.05592v1) | PlanetMath + GRPO |
| **Synthetic Data RL** | [GitHub gydpku/Data_Synthesis_RL](https://github.com/gydpku/Data_Synthesis_RL) | Task-definition only |
| **NeMo-Skills** | [GitHub NVIDIA-NeMo/Skills](https://github.com/NVIDIA-NeMo/Skills) | Full data-gen + train + eval pipeline used to win AIMO2 |
| **Open-R1** | [GitHub huggingface/open-r1](https://github.com/huggingface/open-r1) | DeepSeek-R1 reproduction |

### 4.2 Multimodal MPG pipelines 🖼🛠

| Pipeline | Repo | Approach |
|----------|------|----------|
| **MAVIS** | [GitHub ZrrSkywalker/MAVIS](https://github.com/ZrrSkywalker/MAVIS) | Visual instruction tuning + automatic data engine |
| **G-LLaVA** | [GitHub pipilurj/G-LLaVA](https://github.com/pipilurj/G-LLaVA) | Geometry problem solving |
| **COMET** | linked from [arXiv 2407.11315](https://arxiv.org/abs/2407.11315) | "Cone of experience" multimodal MPG |
| **Math-LLaVA** | [arXiv 2406.17294](https://arxiv.org/html/2406.17294v1) | Bootstrapping multimodal math |
| **Geo-LLaVA** | [arXiv 2412.10455](https://arxiv.org/abs/2412.10455) | Meta in-context learning for geometry |

### 4.3 RL infrastructure 🛠

| Library | Strength |
|---------|----------|
| **TRL** | HF-native; simplest GRPO + vLLM integration; [HF cookbook](https://huggingface.co/learn/cookbook/en/grpo_vllm_online_training) |
| **verl** (ByteDance) | [GitHub](https://github.com/verl-project/verl) · Multi-GPU; FSDP/DeepSpeed/Megatron; 200+ hyperparameters |
| **OpenRLHF** | [GitHub](https://github.com/openrlhf/openrlhf) · Ray-based; agent paradigm |
| **AReaL** | [GitHub](https://github.com/inclusionAI/AReaL) · Async-RL; ~2× speed |
| **ROLL** (Alibaba) | [GitHub](https://github.com/alibaba/ROLL) |
| **Unsloth** | [docs](https://unsloth.ai/docs) · LoRA-friendly; GRPO on 5 GB VRAM |

### 4.4 Inference / rollout engines 🛠

| Engine | Use |
|--------|-----|
| **vLLM** | Industry default rollout backend |
| **SGLang** | [GitHub](https://github.com/sgl-project/sglang) · High-performance; native RL integrations |

---

## 5. Closed APIs as generators 💰

Used as the *teacher* in many seed papers. Useful for SFT data generation; reproducibility decays as model versions change.

| API | Strength for MPG | Notes |
|-----|------------------|-------|
| **OpenAI o-series (o1, o3, o4-mini)** | AIME-2024 91.7% (o4-mini) | Strongest reasoning |
| **GPT-4o** | Used by NuminaMath, MathSmith cold-start, ItemForge | Workhorse for SFT data gen |
| **Claude Opus 4.x / Sonnet** | Strong reasoning + writing | Underused in published MPG; high quality |
| **Gemini 2.5 Pro / Deep Think** | IMO 2024 gold-medal standard | Strongest visible math frontier |
| **DeepSeek V3 / R1** | Open-weight frontier | Used by AgenticMath, EQPR, others |

---

## 6. Multimodal-specific solutions (text + image) 🖼

The thinnest area. Inventory:

### 6.1 Generation models / pipelines

- **COMET** 🔓🛠 — three-stage fine-tuning aligned with Cone of Experience; releases CMM12K (12k Chinese multimodal); the first multimodal model that does *both* generation and solving in one LMM.
- **MAVIS-7B** 🔓 — strongest open-source multimodal math SOLVER (NB: not a generator, but its data engine produces problems).
- **G-LLaVA-7B / 13B** 🔓 — geometry-focused; surpasses GPT-4V on geometry; outperforms LLaVA-13B by +27.4 on MathVista geometry.
- **Math-LLaVA** 🔓 — multimodal math solver bootstrapped from 360k QAs.
- **Geo-LLaVA** 🔓 — geometry with meta-ICL.

### 6.2 Multimodal generation as a *capability* of frontier multimodal LLMs

- **Qwen2.5-VL** / **Qwen3-VL** 🔓 — general-purpose; strong on diagrams; can be prompted to generate problems.
- **InternVL3 / 3.5** 🔓 — strong reasoning; +16% over InternVL3 on multimodal benchmarks.
- **GPT-4o, o-series, Claude, Gemini** 💰 — frontier multimodal generation through prompting.

### 6.3 Diagram generation paths

- **TikZ / Asymptote code generation** — get the LLM to produce diagram code, compile to image. Programmatic and verifiable. *No published MPG paper uses this systematically — gap.*
- **Image generators** (DALL-E 3, FLUX, Stable Diffusion) — produce illustrative images but not mathematically faithful diagrams. **Not recommended for math problems.**

### 6.4 Formal-geometry path

- **AlphaGeometry / AlphaGeometry 2** 🔓 — formal Euclidean geometry; not text+image generation but the *formal-geometry generator* has produced IMO-level problems via self-play.

**Bottom line on multimodal.** Available solutions are *solvers* + *evaluation benchmarks* + *fine-tuning data*. There is **no off-the-shelf open multimodal MPG generator** the way PromptCoT exists for text-only.

---

## 7. Formal-proof generation systems

Adjacent but increasingly relevant for verified MPG.

| 🔓 System | Where | Notable |
|-----------|-------|---------|
| **AlphaProof** 💰 | DeepMind, [Nature s41586-025-09833-y](https://www.nature.com/articles/s41586-025-09833-y) | IMO 2024 silver medal; closed |
| **AlphaGeometry 2** 🔓 | DeepMind | IMO 2024 P4 |
| **Goedel-Prover-V2** 🔓 | [GitHub](https://github.com/Goedel-LM/Goedel-Prover-V2) · [arXiv 2508.03613](https://arxiv.org/pdf/2508.03613) | 88.1%/90.4% MiniF2F (32B); 84.6% (8B) matches DeepSeek-Prover-V2-671B |
| **DeepSeek-Prover-V2** 🔓 | DeepSeek | Strongest open formal prover |
| **NaturalProver** 🔓 | [arXiv 2205.12910](https://arxiv.org/abs/2205.12910) | Grounded NL proof generation |
| **PROOFWALA** 🔓 | [arXiv 2502.04671](https://arxiv.org/pdf/2502.04671) | Multilingual Lean + Coq |
| **LeanDojo** 🔓 | [Project](https://leandojo.org/leandojo.html) | Tooling for Lean interaction |
| **ProofNet** 📦 | [arXiv 2302.12433](https://ar5iv.labs.arxiv.org/html/2302.12433) | 371 undergrad-level Lean 3 + NL |
| **miniF2F** 📦 | competition formalisations | 244 high-school problems |
| **FunSearch** 🔓🛠 | [Nature 2023](https://www.nature.com/articles/s41586-023-06924-6) · [GitHub](https://github.com/google-deepmind/funsearch) | Evolutionary code search; new cap-set construction |
| **AlphaEvolve** 💰 | DeepMind, May 2025 | Evolves entire codebases |

---

## 8. Verifiers and supporting infrastructure 🛠

| Component | Tool | Use |
|-----------|------|-----|
| **Algebraic equivalence** | SymPy | Free; core verifier |
| **Process Reward Model** | Math-Shepherd-PRM-7B 🔓 · [arXiv 2312.08935](https://arxiv.org/pdf/2312.08935) | Step-level scoring |
| **PRM (extension)** | R-PRM, FG-PRM | Better step verification |
| **Multimodal PRM** | VisualPRM (InternVL) 🔓 · [Blog](https://internvl.github.io/blog/2025-03-13-VisualPRM/) | Multimodal step scoring |
| **Formal verifier** | Lean 4 + LeanDojo | Gold-standard |
| **Outcome reward** | answer-match | Standard final-answer check |

---

## 9. EdTech production systems 🏢

**Critical finding: none of these generate problems with an LLM at scale.**

| Product | Item generation | LLM role |
|---------|-----------------|----------|
| **Khanmigo** (Khan Academy) | Hand-authored bank | Tutor only |
| **Carnegie Learning Mathia** | Hand-authored | Adaptive sequencing |
| **ALEKS** (McGraw Hill) | Template + parameter randomisation (decades-old AIG) | None for items |
| **ASSISTments** (WPI) | Hand-authored | Hint generation |
| **Squirrel AI** | Hand-authored bank (10k–30k knowledge components) | Adaptive sequencing |
| **Duolingo Math** | Hand-authored | Adaptivity |
| **Assess.ai** | LLM-aided assessment generation | LLM-in-the-loop |
| **CBIT** 🔬 | LLM-authored generator program (research deployment) | Production-leading edge |

---

## 10. Capability summary matrix

| Capability | Text-only | Multimodal (text + image) |
|------------|-----------|----------------------------|
| Off-the-shelf generator | ✅ PromptCoT-Problem-Generation-Model | ❌ no open generator (only data engines like MAVIS) |
| Open base models | ✅ Qwen2.5-Math, DeepSeek-Math, Llemma, R1-Distill | ✅ Qwen2.5-VL, Qwen3-VL, InternVL3.5, LLaVA-OneVision |
| Open training datasets | ✅ many (NuminaMath, OpenMathInstruct-2, Big-Math, ...) | ⚠ limited (Geo170k, MAVIS-Instruct 900k, CMM12K, Math-LLaVA 360k) |
| Open evaluation benchmarks | ✅ many | ✅ MathVista, MathVerse, MATH-V, We-Math, MV-MATH, DynaMath |
| Open generation pipelines | ✅ many | ⚠ MAVIS-style data engines exist; pure-MPG pipelines do not |
| Programmatic verifier | ✅ SymPy | ❌ image-grounded verification is unsolved |
| Step-level PRM | ✅ Math-Shepherd-PRM-7B | ⚠ VisualPRM exists but limited adoption |
| Production deployment | ⚠ CBIT only | ❌ none |
| Formal verification | ✅ Lean / Coq | ❌ no formal multimodal math system |

---

## 11. What is *not* available — the gaps that matter for a research proposal

Mapping back to `LITERATURE_REVIEW.md` §16 gaps:

1. **No open multimodal MPG generator at scale.** Solvers exist (G-LLaVA, MAVIS-7B, Math-LLaVA), data engines exist (MAVIS), but no community generator analogous to PromptCoT for images. *(Gap G9 + extension)*
2. **No image-grounded verifier.** SymPy works for text; nothing equivalent ensures a generated diagram is mathematically faithful to the problem. **The most concrete novel contribution opportunity.**
3. **No shared multi-dimensional generator benchmark.** Evaluation is balkanised across EQGEVAL, MATH², DeepMath-Creative, GSM-Symbolic. *(Gap G1)*
4. **No IRT-calibrated MPG pipeline.** All seed papers use proxy difficulty (CoT length, atom count, pass-rate band). *(Gap G2)*
5. **No bridge from NL-MPG to autoformalised Lean.** Goedel-Prover-V2 mines failing subgoals — structurally a problem-generation pattern — but no NL-MPG paper connects to it. *(Gap G3)*
6. **No open multimodal-MPG-with-RLVR system.** The text-only RLVR recipe (MathSmith, Synthetic Data RL) does not yet have a published multimodal analogue.
7. **No production-scale LLM-generated EdTech math system.** Even with CBIT's 6,732-learner deployment, no major shipping product (>1M MAU) generates items with LLMs. *(Gap G7)*
8. **No multimodal contamination-resistance protocol.** GSM-Symbolic exists for text. Multimodal benchmarks have known leakage but no symbolic-perturbation analogue.

---

*Companion documents in this folder: `papers.md` · `RESEARCH.md` · `LITERATURE_REVIEW.md` · `TRAINING_SLM_FOR_MPG.md`.*
