# Training a Small Language Model for Mathematical Problem Generation — Text and Visual

> **Scope.** Practical training guide for two parallel tracks of *math question generation*:
> - **Text track**: input = specification, output = problem text + solution + answer.
> - **Visual track**: input = specification, output = problem text + diagram + solution + answer.
>
> **Both tracks are first-class.** Each section below covers them in parallel. Modality-specific advice is flagged with 📝 (text) or 🖼 (visual) where the recipes diverge.
>
> **Audience.** Researcher / engineer with 1–4 GPUs and $500–$5,000 wanting to build a working generator in 1–4 weeks.
>
> **"Small" means** 0.5B–8B parameters (text) or up to 8B on the LM side of a multimodal model (visual). Larger needs multi-GPU + reward-model serving complexity that breaks small-team workflow.
>
> **"Generator" means** a model that takes a *specification* and outputs a *new* problem with a verified answer — not a solver.

---

## Table of Contents

1. Scope and success criteria for both tracks
2. The decision tree — text or visual or both
3. Pipeline overview — three stages plus the verifier (per modality)
4. Choosing the base model
5. Data plan — text and visual
6. Stage 1 — Continued Pretraining (mostly optional)
7. Stage 2 — SFT for generation
8. Stage 3 — RLVR with verifiable rewards
9. Verifier design — text and image-grounded
10. Library and infrastructure stack
11. Hardware sizing
12. Cost analysis
13. Evaluation
14. End-to-end concrete recipes — text 7-day + visual 14-day
15. Common pitfalls
16. Extensions and ablations
17. References

---

## 1. Scope and success criteria

### 1.1 Text track 📝

| Dimension | Minimum-viable | Strong | Reference |
|-----------|---------------|--------|-----------|
| Programmatic solvability | 80% | 95% | CBIT 93% MPSR |
| Format / structural validity | 95% | 99% | TemplateMath ≈ 100% |
| Difficulty match | ±1 grade | ±0.5 grade | Sun 2026 |
| Downstream training utility (Δ AIME-2024) | +1.5 pp | +5 pp | MathSmith +9.8–18.1% rel |

### 1.2 Visual track 🖼

| Dimension | Minimum-viable | Strong | Reference |
|-----------|---------------|--------|-----------|
| Diagram compiles successfully (TikZ → image) | 90% | 99% | DeTikZify-class |
| Diagram is mathematically faithful (matches the problem) | 75% | 90% | DiagramIR back-translation check |
| Programmatic solvability of the text+image problem | 70% | 90% | MAVIS-class |
| Downstream multimodal training utility (Δ MathVerse) | +1 pp | +3 pp | MAVIS-7B +9.3% over open 7Bs |

### 1.3 What to skip on both tracks

- A custom tokenizer (Qwen / DeepSeek / Llama / InternVL all handle math/LaTeX/TikZ).
- Pretraining from scratch (Llemma's 55B-token Proof-Pile-2 is multi-million-dollar territory).
- A frontier judge model in the loop at inference time.
- Pixel-space image generators (DALL-E, FLUX) — they don't preserve mathematical relationships.

---

## 2. The decision tree — text or visual or both

```
                        ┌── grade-school text MWPs only?
                        │   YES → TemplateMath path — programmatic templates, no fine-tuning
                        │
                        ├── Olympiad text problems for capability training?
                        │   YES → MathSmith / PromptCoT / CogAtom recipe (§14.1) 📝
                        │
                        ├── Geometry problems with diagrams only?
                        │   YES → G-LLaVA / Geo170k pipeline + AlphaGeometry-style symbolic
                        │
                        ├── General multimodal math problems with diagrams?
                        │   YES → MAVIS-style data engine extended with TikZ generation (§14.2) 🖼
   What are you   ──────┤
   building?            ├── Both text AND visual problems with one model?
                        │   YES → Train on a multimodal base (Qwen2.5-VL / InternVL3.5)
                        │   with modality-flag in the spec (§14.3) 📝🖼
                        │
                        ├── Educational deployment of isomorphic variants?
                        │   YES → CBIT meta-program (text-only); for visual, extend to TikZ templates
                        │
                        └── Domain-specific (optimisation / equation discovery)?
                            YES → OptMATH-style — out of scope for this guide
```

**Recommendation for a research proposal**: build the unified text+visual generator (decision tree's 4th branch). One specification interface, modality flag in the spec, single multimodal base. Justified because (a) the user's project covers both, (b) cross-modal transfer might help, (c) one verifier harness covers both.

---

## 3. Pipeline overview — three stages per modality

```
TEXT TRACK 📝
┌─────────────────┐    ┌──────────────────┐    ┌────────────────────┐
│   STAGE 1 (opt) │    │     STAGE 2      │    │      STAGE 3       │
│   CPT           │ ─→ │   SFT generator  │ ─→ │   RLVR (GRPO)      │
│ Math base + math│    │ <spec, problem>  │    │ Reward = SymPy /   │
│ corpus          │    │ pairs            │    │ solver consensus + │
│                 │    │                  │    │ difficulty + nov.  │
└─────────────────┘    └──────────────────┘    └────────────────────┘

VISUAL TRACK 🖼
┌──────────────────┐    ┌────────────────────┐    ┌──────────────────────┐
│   STAGE 1 (opt)  │    │     STAGE 2        │    │      STAGE 3         │
│ Multimodal CPT   │ ─→ │ SFT vis. generator │ ─→ │ Multimodal RLVR      │
│ Image-text math  │    │ <spec, problem,    │    │ Reward = solver +    │
│ corpus           │    │  TikZ>             │    │ TikZ-compile +       │
│                  │    │                    │    │ DiagramIR-fidelity   │
└──────────────────┘    └────────────────────┘    └──────────────────────┘
                                                          │
                                                          ▼
                                                ┌──────────────────────┐
                                                │  THE VERIFIERS       │
                                                │  text: SymPy / cons. │
                                                │  visual: TikZ/DIR    │
                                                └──────────────────────┘
```

**Most small-team builds skip Stage 1.** Use math-pretrained / multimodal bases. Start at Stage 2.

---

## 4. Choosing the base model

### 4.1 Text track 📝 — top candidates

| Base | Size | Notes |
|------|------|-------|
| Qwen2.5-Math-1.5B / 7B | 1.5–7B | Math CPT + RM-iterated SFT; CoT + tool-use; permissive |
| DeepSeek-Math-7B | 7B | DeepSeek-Coder-v1.5 + 500B math tokens |
| Llemma-7B / 34B | 7B / 34B | Code Llama + Proof-Pile-2 (55B); strong for formal-leaning |
| DeepSeek-R1-Distill-Qwen-1.5B / 7B | 1.5–7B | Long-CoT distilled |

**Default text-track choice**: Qwen2.5-Math-7B + LoRA r=16 on 1× H100-80 GB.

### 4.2 Visual track 🖼 — top candidates

| Base | Size | Notes |
|------|------|-------|
| **InternVL3.5-8B** | 8B | +16% reasoning over InternVL3 on MathVista/MathVision/MathVerse/DynaMath/We-Math; **strongest open multimodal math base** |
| **Qwen2.5-VL-7B / 72B** | 7B / 72B | Matches GPT-4o on document + diagram tasks |
| **Qwen3-VL** | various | Newer; stronger reasoning |
| **LLaVA-OneVision** | 0.5–72B | Adopted MAVIS-Instruct; SOTA on MathVerse + MathVista among open |
| **Phi-3.5-Vision** | 4.2B | Compact |

**Default visual-track choice**: InternVL3.5-8B + LoRA on 1–2× H100-80 GB.

### 4.3 Unified text+visual choice

If building a single model for both tracks (recommended for the proposal): **InternVL3.5-8B**. It handles text-only math problems (the math-pretrained backbone is competitive with DeepSeek-Math-7B) and visual problems natively. The trade-off vs Qwen2.5-Math-7B: slightly weaker on AIME-class text-only problems, but you avoid running two separate models.

---

## 5. Data plan — text and visual

### 5.1 Text-track SFT data 📝 — `<spec, problem, solution, answer>`

| Spec shape | How to construct | Source paper |
|------------|-----------------|--------------|
| `<concept-list, difficulty>` | Extract concepts from existing problems (GPT-4o or open Qwen-Math) | PromptCoT |
| `<atom-chain>` | Extract atoms from solutions; pair atom-chain back to problem | CogAtom |
| `<concept-explanation pair>` | Sample (concept, explanation) from PlanetMath | MathSmith |
| `<solution>` | Solver→generator inversion | ScaleQuest QFT |
| `<task-definition>` | One paragraph describing the desired problem | Synthetic Data RL |

**Default for hard reasoning**: concept-list + difficulty (PromptCoT shape).
**Size**: 10k–50k high-quality triples. MathSmith uses 8k cold-start.

**Open text corpora to draw seeds from**:
- NuminaMath (860k) — competition math (note: GPT-4o-derived, restrictive licence).
- OpenMathInstruct-2 (14M, ≈600k unique) — Llama-3.1-405B-generated, commercial-permissive.
- Big-Math-RL-Verified (250k) — RL-curated.
- TemplateGSM (7M) — GSM-style verifiable.
- PlanetMath / Wikipedia / arXiv math abstracts — contamination-free seed sources.

### 5.2 Visual-track SFT data 🖼 — `<spec, problem, TikZ-code, solution, answer>`

This is the data design where the proposal does the most novel work. Three viable construction paths:

| Path | How | Source |
|------|-----|--------|
| **MAVIS-style automatic data engine** | Python Matplotlib templates → diagram + caption + Q–A | MAVIS-Caption (558K), MAVIS-Instruct (834K) |
| **TikZ-code synthesis (recommended for novelty)** | LLM authors TikZ code; LaTeX compiles deterministically | DeTikZify (NeurIPS 2024), DaTikZ (120k pairs), MagicGeo |
| **Existing image + LLM-authored problem** | Use Geo170k or CMM12K images; LLM authors a problem text | G-LLaVA, COMET |

**Recommended hybrid**:
- Use MAVIS-Instruct (834K) as the SFT *seed* corpus to teach the model the *visual problem* format.
- Convert each MAVIS Matplotlib diagram to TikZ code (deterministic) so the output schema is `<problem, TikZ, solution, answer>`.
- Add Geo170k geometry problems as a second slice for geometry coverage.

**Open visual corpora**:
- MAVIS-Caption (558K diagram-caption pairs) and MAVIS-Instruct (834K visual math problems with CoT).
- Geo170k (170K geometry image-caption + Q-A).
- CMM12K (12K Chinese multimodal).
- Math-LLaVA training data (360K QA on 40K images).
- DaTikZ (120K paired TikZ + caption).

### 5.3 RL data — specifications only (both tracks)

For Stage 3 you need only the *input side*: specifications. The generator rolls out problems; the verifier scores them. Big-Math (text) and a TikZ-converted MAVIS slice (visual) are the right shapes.

### 5.4 Avoiding contamination on both tracks

1. **Seed selection**. Prefer PlanetMath / Wikipedia / arXiv / OpenWebMath / MAVIS templates / Geo170k. Avoid GSM8K / MATH / AIME / OlympiadBench / MathVista / MathVerse in the *seed*.
2. **n-gram check** (text). 13-gram overlap against the held-out evaluation benchmarks; drop matches.
3. **Visual overlap** (visual). Embedding distance to MathVista / MathVerse images; drop matches.
4. **GSM-Symbolic / MathVerse-perturbation probe**. After training, generate 5 symbolic re-instantiations of held-out problems and check accuracy variance; > 5 pp variance indicates structural memorisation.

### 5.5 Synthetic-bootstrap option (open-only for both tracks)

If you cannot collect enough high-quality SFT data:

- **Text**: ScaleQuest's QFT (solution → problem) + QPO. 7B-only.
- **Visual**: MAVIS-style automatic data engine using only an open multimodal base (InternVL3.5) for caption + problem generation. No GPT-4V dependence.

---

## 6. Stage 1 — Continued Pretraining (CPT, mostly optional)

### 6.1 Text track 📝

Skip if starting from Qwen2.5-Math, DeepSeek-Math, Llemma, or R1-Distill — these have already done it.

If needed: OpenWebMath (14.7B) or MathPile (9.5B), 5–50B tokens, 4× H100 for a week, ~$10k–50k. Rarely worth it for a small team.

### 6.2 Visual track 🖼

Skip if starting from InternVL3.5 / Qwen2.5-VL / LLaVA-OneVision — these have done multimodal CPT.

If you need *math-specific* multimodal pretraining beyond what these provide:
- MAVIS Stage 1 (CLIP-Math) — fine-tune the vision encoder via contrastive learning on diagram-caption pairs.
- MAVIS Stage 2 — projection-layer alignment.

This is the only context where multimodal CPT pays off for a small-team MPG project.

---

## 7. Stage 2 — Supervised Fine-Tuning for generation

### 7.1 Text-track schema 📝

```
<|user|>
Generate a {difficulty} mathematics problem that requires the following concepts:
- {concept_1}
- {concept_2}
- {concept_3}

The problem must have a unique numerical answer.

<|assistant|>
<problem>
{Q}
</problem>
<solution>
{S}
</solution>
<answer>
{A}
</answer>
```

### 7.2 Visual-track schema 🖼

```
<|user|>
Generate a {difficulty} mathematics problem that requires:
- Concepts: {concept_list}
- A diagram of type: {plane_geometry | function_plot | tree | graph | …}
- Modality: text + image

The problem must have a unique numerical answer.

<|assistant|>
<problem>
{Q}
</problem>
<diagram>
\begin{tikzpicture}
{TikZ_code}
\end{tikzpicture}
</diagram>
<solution>
{S}
</solution>
<answer>
{A}
</answer>
```

The TikZ-code-as-output schema is the cleanest way to make the diagram **programmatically verifiable** — it compiles deterministically, rendering identical pixels every run.

### 7.3 SFT recipe (both tracks)

```
Adapter:        LoRA r=16, alpha=32, dropout=0.05, attention + MLP layers
LR:             2e-4 (LoRA) or 1e-5 (full FT)
Schedule:       Cosine, 3% warmup
Batch size:     32 per device, gradient accumulation to 256 effective
Epochs:         3-5 (MathSmith uses 5 with LoRA r=16)
Sequence len:   2048 (text), 4096 (visual — TikZ adds tokens)
Loss:           Standard NLL on the assistant turn only
```

📝 Text-only: 1× H100-80 GB is enough.
🖼 Visual: 1× H100-80 GB for InternVL3.5-8B + LoRA; vision-encoder frozen.

### 7.4 Quality gates after SFT (both tracks)

| Gate | Text 📝 | Visual 🖼 |
|------|---------|----------|
| Schema parse rate | ≥ 95% | ≥ 95% (must include both `<problem>` and `<diagram>`) |
| TikZ compiles | n/a | ≥ 90% (LaTeX run on isolated container) |
| Solver pass rate (using your base solver) | ≥ 60% | ≥ 50% (visual problems are harder to solve) |
| 13-gram / image-embedding overlap with eval benchmarks | 0% | ≤ 5% (visual templates have natural overlap) |

If any gate fails, do not proceed to Stage 3.

---

## 8. Stage 3 — RLVR with Verifiable Rewards

### 8.1 Algorithm: GRPO (both tracks)

For each spec, sample G=8 generations; compute relative advantage within group; PG with KL constraint.

### 8.2 Text-track reward 📝

Composite (MathSmith-style):

```
r_total = α · r_struct + β · r_solvability + γ · r_consistency + δ · r_complexity + ε · r_novelty
```

Default weights: 0.2 / 0.3 / 0.2 / 0.2 / 0.1.

### 8.3 Visual-track reward 🖼 — the novel piece

```
r_total = α · r_struct
        + β · r_solvability_text
        + γ · r_diagram_compile
        + δ · r_diagram_fidelity
        + ε · r_consistency
        + ζ · r_complexity
        + η · r_novelty
```

Default weights: 0.1 / 0.2 / 0.2 / 0.2 / 0.1 / 0.1 / 0.1.

| Reward component | Mechanism | Why it matters |
|------------------|-----------|----------------|
| `r_struct` | XML schema parses; required tags present | Stops malformed outputs |
| `r_solvability_text` | A solver run on the text-only version produces an answer that matches | Text is correct |
| `r_diagram_compile` | LaTeX compiles the TikZ; run inside a sandboxed container | Diagram is renderable |
| `r_diagram_fidelity` | DiagramIR back-translation check OR perturbation test (perturb diagram → answer changes) | **Diagram matches the problem text** — the most novel part |
| `r_consistency` | Solver-consensus across 5 runs converges | Problem is well-posed |
| `r_complexity` | Target IRT band match OR step-count proxy | Difficulty calibration |
| `r_novelty` | 1 − max embedding cosine to seed corpus | Anti-mode-collapse |

### 8.4 RL training recipe (both tracks)

```
Base:           Your SFT checkpoint
Adapter:        LoRA r=16
Algorithm:      GRPO, group size G=8
LR:             5e-6
KL coef β:      0.04
Max new tokens: 1024 (text), 2048 (visual — TikZ adds length)
Rollout engine: vLLM (text) or vLLM with image support (visual)
Verifier:       Run in parallel; ≤ 30s/problem (text), ≤ 60s/problem (visual)
Steps:          500-2000
```

### 8.5 Stopping criterion

Save every 50 steps. Pick by §13 metrics, *not* by reward (avoid reward hacking).

---

## 9. Verifier design — the load-bearing component

### 9.1 Text-track verifiers 📝 (in order of strength)

| Tier | Mechanism | Code |
|------|-----------|------|
| Programmatic numeric answer | Float comparison with tolerance | `abs(model_ans - gt_ans) < 1e-6` |
| Programmatic algebraic | SymPy `simplify(model - gt) == 0` | `sp.simplify(sp.sympify(a) - sp.sympify(b)) == 0` |
| Round-trip | Forward-model the problem with a different solver; compare answer | OptMATH-style |
| Solver-consensus | K=5 samples of a separate solver; majority vote | EQPR / MathSmith |
| Process Reward Model | Math-Shepherd-PRM-7B scores each step | Open |

### 9.2 Visual-track verifiers 🖼 (in order of strength)

| Tier | Mechanism | Status |
|------|-----------|--------|
| **TikZ compile** | LaTeX compiles the generated `<diagram>` block | Mature (DeTikZify, DaTikZ pipelines) |
| **DiagramIR back-translation** | Translate compiled TikZ to an intermediate representation; check fields against the problem text | DiagramIR (arXiv 2511.08283) |
| **Perturbation test (faithfulness)** | Perturb the diagram (e.g., move a labelled point); the correct answer should change. If it doesn't, the diagram is irrelevant. | Novel design — the proposal can pioneer this |
| **MagicGeo coordinate-constraint check** | LLM emits point coordinates; geometric constraints (collinear, equilateral, …) are checked symbolically | MagicGeo (arXiv 2502.13855) |
| **VisualPRM** | Multimodal Process Reward Model from InternVL | Open, limited adoption |
| **Visual-LLM-judge** | InternVL3.5 / GPT-4V judges whether diagram matches text | Self-evaluation bias risk |

**Recommendation**: combine TikZ compile (must pass) + DiagramIR back-translation (must pass) + perturbation test (novelty signal) as the gating verifier; use VisualPRM as a soft signal in Stage 3 reward.

### 9.3 Why this verifier design matters

This is **the cleanest novelty handle in the entire proposal**. Existing multimodal MPG (MAVIS, COMET, G-LLaVA) has *no image-grounded verifier*. They produce visual problems and trust the data engine. The TikZ-compile + DiagramIR + perturbation triple is the first principled verifier for generated math diagrams.

---

## 10. Library and infrastructure stack

### 10.1 Default stack (both tracks)

| Layer | Choice | Why |
|-------|--------|-----|
| Base model | HF transformers | Standard |
| Fine-tune speed | Unsloth | 1.5× speed, 50% less VRAM, GRPO on 5 GB |
| RL algorithm | TRL GRPOTrainer (small) or verl (multi-GPU) | TRL is simpler |
| Rollout engine | vLLM (text) / vLLM-with-image-support or SGLang (visual) | Industry default |
| Quantisation | bf16 (or 4-bit QLoRA if VRAM-tight) | bf16 keeps quality |
| Tracking | Weights & Biases | Free for academic |
| Storage | HF Datasets local cache | Simple |

### 10.2 Visual-specific additions 🖼

| Layer | Choice | Why |
|-------|--------|-----|
| LaTeX compilation | TeX Live in a sandbox container | Deterministic |
| TikZ rendering pipeline | `latexmk` + `pdftoppm` for PNG output | Standard |
| DiagramIR | Implement the back-translation pipeline (arXiv 2511.08283) | Custom |
| MagicGeo coordinate solver | SymPy / Z3 for geometric constraints | Open |
| VisualPRM serving | InternVL VisualPRM model | Optional |

### 10.3 Multi-GPU scaling

For large RL runs: switch to **verl** (ByteDance) or **OpenRLHF**. The HF blog *Engineering Handbook for GRPO + LoRA with verl* is the canonical recipe. AReaL for async-RL when latency matters.

---

## 11. Hardware sizing

### 11.1 Text track 📝 (Qwen2.5-Math-7B-class, LoRA r=16)

| Stage | VRAM |
|-------|------|
| SFT (LoRA, bf16, seq 2048) | 22 GB |
| SFT (LoRA, 4-bit QLoRA, seq 2048) | 10 GB |
| GRPO (LoRA, group 8, seq 1024) | 30 GB train + 22 GB rollout |

### 11.2 Visual track 🖼 (InternVL3.5-8B, LoRA r=16, vision encoder frozen)

| Stage | VRAM |
|-------|------|
| SFT (LoRA, bf16, seq 4096 with image tokens) | 35 GB |
| SFT (LoRA, 4-bit QLoRA) | 18 GB |
| GRPO (LoRA, group 8, seq 2048 + image, frozen vision) | 50 GB train + 30 GB rollout |
| LaTeX compile sandbox | CPU-only |
| DiagramIR back-translation | CPU + small LM |

### 11.3 Time budget (single H100)

| Stage | Text 📝 | Visual 🖼 |
|-------|---------|----------|
| SFT 30k examples × 4 epochs | 4–8 h | 8–16 h |
| GRPO 1000 steps × G=8 | 12–30 h | 30–60 h (TikZ compile adds latency) |

---

## 12. Cost analysis

### 12.1 Text track 📝 ($500 budget)

| Phase | GPU-hours | Cost |
|-------|-----------|------|
| SFT data via GPT-4o cold-start (8k) | n/a | ~$80 |
| SFT (LoRA, 5 epochs) | 8 | $20 |
| GRPO (1000 steps) | 30 | $75 |
| Verifier infra | 15 | $40 |
| Eval (downstream solver fine-tune + AIME) | 20 | $50 |
| Iteration buffer | 100 | $250 |
| **Total** | **~175** | **~$515** |

### 12.2 Visual track 🖼 ($1,500–$2,500 budget)

| Phase | GPU-hours | Cost |
|-------|-----------|------|
| SFT data: convert MAVIS Matplotlib → TikZ (programmatic + LLM polish) | n/a | ~$100 |
| SFT data: Geo170k coverage adaptation | n/a | ~$50 |
| SFT visual generator (LoRA, 4 epochs) | 16 | $40 |
| LaTeX-sandbox setup + DiagramIR implementation | one-off | ~$0 (engineering) |
| GRPO with image-grounded reward (1000 steps) | 60 | $150 |
| Verifier infra (TikZ compile + DiagramIR + perturbation) | 30 | $75 |
| Eval (multimodal solver fine-tune + MathVerse) | 30 | $75 |
| Iteration buffer (visual is harder) | 200 | $500 |
| **Total** | **~340** | **~$890–$1,500** depending on iteration count |

### 12.3 Unified text+visual ($2,500–$5,000)

Train a single InternVL3.5-8B that handles both modalities. Combine §12.1 + §12.2 with shared hardware. ~500 GPU-hours, ~$2,000–$3,500 with iteration.

---

## 13. Evaluation

### 13.1 Pre-training-utility checks (cheap, run before downstream)

| Check | Text 📝 | Visual 🖼 |
|-------|---------|----------|
| Schema parses | ≥ 95% | ≥ 95% |
| TikZ compiles | n/a | ≥ 90% |
| Solvability (base solver) | ≥ 60% | ≥ 50% |
| Difficulty match | ≥ 70% | ≥ 65% |
| Diversity (Distinct-3 / self-BLEU) | track | track |
| Novelty (embedding distance) | mean ≥ 0.4 | mean ≥ 0.4 |
| n-gram / image overlap with eval benchmarks | 0% | ≤ 5% |
| **Diagram-fidelity (perturbation test)** | n/a | ≥ 70% |

### 13.2 Downstream-utility check (gold standard)

| Track | Procedure | Pass threshold |
|-------|-----------|----------------|
| Text 📝 | SFT a Qwen2.5-Math-1.5B on N=1000 generated problems; eval AIME-2024 / MATH-500; compare to NuminaMath | Δ ≥ +1.5 pp on AIME |
| Visual 🖼 | SFT a LLaVA-OneVision-1B on N=1000 generated visual problems; eval MathVerse + MathVista; compare to MAVIS-Instruct slice of equal size | Δ ≥ +1 pp on MathVerse |

### 13.3 Pedagogical-utility check (only for educational deployment)

EQGEVAL on text. For visual, extend EQGEVAL with diagram-clarity dimension judged by SME panel.

### 13.4 Contamination probe (both tracks)

- Text: GSM-Symbolic numeric perturbations on 50 generated problems.
- Visual: MathVerse-style "remove the diagram" probe — does accuracy drop when the diagram is removed? If not, the diagram is irrelevant.

### 13.5 Cost reporting (both tracks)

USD per 1k problems. CBIT's $0.71/1k at K=100 is the production benchmark to beat for text; no visual benchmark exists.

---

## 14. End-to-end concrete recipes

### 14.1 Text-only recipe — 7-day, ~$500, 1× H100-80 GB 📝

**Day 1 — Setup**: Clone TRL, Unsloth, vLLM. Download Qwen2.5-Math-7B. Smoke-test 100 dummy SFT examples.

**Day 2 — SFT data**: Take 5,000 problems from NuminaMath as raw seed. Use GPT-4o (or Qwen2.5-Math-7B with careful prompts) to extract 3–5 *concepts* per problem. Construct triples `<concept-list, difficulty, problem, solution>`. ~$50.

**Day 3 — SFT**: LoRA r=16, 4 epochs, LR 2e-4, batch 32 / accum 8 → 256 effective, sequence 2048. ~6 h. Save every 0.5 epoch.

**Day 4 — Quality gates**: 200 held-out specs. Schema parse ≥ 95%? Solver pass ≥ 60%? Mean problem length 50–300? Iterate if needed.

**Day 5 — RL data + verifier**: 10k held-out specs. SymPy answer-check + Qwen2.5-Math-1.5B 5-sample solver consensus + 13-gram overlap check. vLLM serving SFT checkpoint.

**Day 6 — GRPO**: TRL GRPOTrainer, G=8, LR 5e-6, KL β=0.04, 800 steps. Composite reward 0.2/0.3/0.2/0.2/0.1. ~24 h. Save every 50 steps.

**Day 7 — Evaluation**: §13.1 on every checkpoint; downstream §13.2 on best two; pick by Δ. If Δ < 1.5 pp on AIME, iterate Day 5–6 with revised reward weights.

### 14.2 Visual-only recipe — 14-day, ~$1,500, 1–2× H100-80 GB 🖼

**Days 1–2 — Setup + visual base**: Download InternVL3.5-8B. Set up LaTeX sandbox container with TeX Live. Implement DiagramIR back-translation pipeline (~1 day of engineering).

**Days 3–4 — Visual SFT data**: Take MAVIS-Instruct (834K). Sample 30k. Convert each Matplotlib diagram to TikZ code (deterministic translation). Add 5k Geo170k samples for geometry coverage. Construct quintuples `<concept-list, difficulty, problem, TikZ, solution, answer>`.

**Day 5 — Visual SFT**: LoRA r=16 on InternVL3.5-8B (vision encoder frozen). 4 epochs, LR 2e-4, batch 16 / accum 16 → 256 effective, seq 4096. ~12 h.

**Day 6 — Quality gates**: 200 held-out specs. Schema parse ≥ 95%? TikZ compile ≥ 90%? Solver pass ≥ 50%? Diagram fidelity (perturbation test) ≥ 70%?

**Days 7–8 — Visual verifier infra**: Productionise TikZ compile + DiagramIR + perturbation test. Run all three on a 200-sample held-out set; calibrate thresholds.

**Days 9–11 — Multimodal GRPO**: TRL or verl, G=8, LR 5e-6, KL β=0.04, 800 steps. Composite reward 0.1/0.2/0.2/0.2/0.1/0.1/0.1 (struct, solvability_text, compile, fidelity, consistency, complexity, novelty). ~48–60 h.

**Days 12–13 — Multimodal evaluation**: §13.1 on every checkpoint; §13.2 by SFT a LLaVA-OneVision-1B on N=1000 generated visual problems; eval MathVerse + MathVista; compare to MAVIS-Instruct slice.

**Day 14 — Iteration**: If Δ < 1 pp on MathVerse, revise the diagram-fidelity reward.

### 14.3 Unified text+visual recipe — 21-day, ~$3,000, 2× H100-80 GB 📝🖼

Train one InternVL3.5-8B that handles both modalities via a `modality` flag in the spec.

**Days 1–7**: text-track SFT data (15k text triples) + visual-track SFT data (30k visual quintuples) → unified SFT corpus of 45k.

**Days 8–10**: Unified SFT — LoRA r=16, 4 epochs across all 45k.

**Days 11–14**: Unified verifier — text branch (SymPy + solver consensus) + visual branch (TikZ + DiagramIR + perturbation), both running on the same generation harness, dispatched by the `modality` flag.

**Days 15–18**: Unified GRPO — modality-aware composite reward; the spec controls which reward components apply.

**Days 19–21**: Evaluation — §13.1 / §13.2 on both tracks. Compare to the modality-specific baselines (Qwen2.5-Math-7B for text, MAVIS-7B for visual).

---

## 15. Common pitfalls

1. **Visual-track schema collapse.** The model learns to skip the `<diagram>` block. Mitigate with reject-malformed in SFT data and `r_struct` reward in RL.
2. **TikZ compile failures.** Generated TikZ is syntactically invalid. Mitigate with strict SFT data filtering and compile-as-required in `r_diagram_compile`.
3. **Diagram irrelevance (the MathVerse trap).** The model produces a diagram but the problem can be solved from the text alone. Mitigate with the **perturbation test** as a hard reward gate.
4. **Reward for length.** Padding rationale or TikZ to maximise the length proxy. Mitigate with cap on step count and on TikZ-line count.
5. **Solver-consensus circular reasoning.** The same model generates and verifies. Use a *different* family for verification (e.g., Qwen-Math generator, DeepSeek-Math verifier).
6. **Contamination from seed corpus.** NuminaMath is GPT-4o-distilled from competition problems; MAVIS templates overlap with MathVerse. Use n-gram + image-embedding filters; run GSM-Symbolic / MathVerse perturbation probes.
7. **Underestimating verifier engineering.** SymPy edge cases (text) and TikZ-LaTeX edge cases (visual) eat days. Budget 30% of project time on verifier infra.
8. **Skipping quality gates.** GRPO on a bad SFT amplifies bad behaviour. Pass §7.4 before §8.
9. **Single-checkpoint evaluation.** RL is noisy. Pick by §13 metrics, not by reward.
10. **Diversity collapse.** Track Distinct-3 / self-BLEU over training. Lower KL coefficient or add explicit diversity reward if collapsing.
11. **GPT-4o cold-start dependence.** Reproducibility decays. Open-only via ScaleQuest QFT (text) or InternVL3.5-self-bootstrap (visual).
12. **Unified-model interference.** When training one model on both tracks, performance on each may be slightly lower than dedicated models. Accept this trade-off if cross-modal transfer is helpful.

---

## 16. Extensions and ablations

Once the §14 recipes work, the high-value extensions:

### 16.1 IRT-calibrated difficulty (closes Issue 1 from `ISSUES_AND_GAPS.md`)

Apply AutoIRT on top of generated outputs using a 5–10 solver panel; replace `r_complexity` with target-IRT-band match.

### 16.2 Lean autoformalisation (closes Issue 2)

Add a third output head: `<lean_statement>{stmt}</lean_statement>`. SFT data: pair NL theorem statements with PROOFWALA / ProofNet Lean. Verify with Lean's `extract_goal`.

### 16.3 PRM second-pass (text + visual)

Use Math-Shepherd-PRM-7B (text) and VisualPRM (visual) to score every reasoning step in the generated solution. Reject if any step has PRM < 0.5.

### 16.4 Symbolic-deduction visual generation

AlphaGeometry-style: emit a formal-DSL problem (in addition to NL + TikZ) and verify via a symbolic deduction engine. Strongest possible visual verifier.

### 16.5 Curriculum learning

Per Synthetic Data RL: sort specs by current model pass rate; train on the band where pass rate is non-zero but < 50%.

### 16.6 Multilingual (closes Issue 15 / G6)

Add language flag to spec; bootstrap from MGSM (text) and CMM12K (visual).

---

## 17. References

> Full bibliography in `LITERATURE_REVIEW.md` §19.

### Math base models — text 📝

- Qwen2.5-Math: [Tech report (arXiv 2409.12122)](https://arxiv.org/html/2409.12122v1) · [GitHub](https://github.com/QwenLM/Qwen2.5-Math)
- DeepSeek-Math: [GitHub](https://github.com/deepseek-ai/deepseek-math)
- Llemma: [arXiv 2310.10631](https://arxiv.org/abs/2310.10631)
- DeepSeek-R1-Distill: [GitHub](https://github.com/deepseek-ai/DeepSeek-R1)

### Multimodal bases 🖼

- InternVL3.5: [arXiv 2508.18265](https://arxiv.org/html/2508.18265v1) · [Blog](https://internvl.github.io/blog/2025-08-26-InternVL-3.5/)
- Qwen2.5-VL: [arXiv 2502.13923](https://arxiv.org/pdf/2502.13923) · Qwen3-VL: [arXiv 2511.21631](https://arxiv.org/abs/2511.21631)
- LLaVA-OneVision: adopted MAVIS-Instruct
- VisualPRM: [InternVL blog](https://internvl.github.io/blog/2025-03-13-VisualPRM/)

### Text training corpora

- OpenMathInstruct-2: [arXiv 2410.01560](https://arxiv.org/pdf/2410.01560)
- NuminaMath, MetaMathQA, MMIQC, DART-Math, MathFusion, AgenticMath
- Big-Math-RL-Verified: [arXiv 2502.17387](https://arxiv.org/abs/2502.17387)
- TemplateGSM: [arXiv 2411.18104](https://arxiv.org/abs/2411.18104)
- OpenWebMath, MathPile, AutoMathText-V2

### Visual training corpora

- MAVIS-Caption (558K), MAVIS-Instruct (834K): [arXiv 2407.08739v2](https://arxiv.org/html/2407.08739v2) · [GitHub](https://github.com/ZrrSkywalker/MAVIS)
- Geo170k (G-LLaVA): [GitHub](https://github.com/pipilurj/G-LLaVA)
- CMM12K (COMET): [arXiv 2407.11315](https://arxiv.org/abs/2407.11315)
- Math-LLaVA: [arXiv 2406.17294](https://arxiv.org/html/2406.17294v1)
- DaTikZ (120K): [arXiv 2310.00367](https://arxiv.org/pdf/2310.00367)

### Generation methods (replicate from these)

- PromptCoT — [arXiv 2503.02324](https://arxiv.org/abs/2503.02324) · [HF model](https://huggingface.co/xl-zhao/PromptCoT-Problem-Generation-Model)
- CogAtom — [arXiv 2509.17318](https://arxiv.org/abs/2509.17318)
- MathSmith — [arXiv 2508.05592](https://arxiv.org/html/2508.05592v1)
- ScaleQuest — ACL 2024
- TemplateMath — [arXiv 2411.18104](https://arxiv.org/abs/2411.18104) · [GitHub](https://github.com/iiis-ai/TemplateMath)
- CBIT — [arXiv 2511.07932](https://arxiv.org/abs/2511.07932)
- Synthetic Data RL — [arXiv 2505.17063](https://arxiv.org/abs/2505.17063) · [GitHub](https://github.com/gydpku/Data_Synthesis_RL)
- COMET — [arXiv 2407.11315](https://arxiv.org/abs/2407.11315)
- MAVIS — [arXiv 2407.08739](https://arxiv.org/html/2407.08739v2)
- G-LLaVA — [GitHub](https://github.com/pipilurj/G-LLaVA)

### Diagram synthesis

- DeTikZify (NeurIPS 2024): [paper](https://proceedings.neurips.cc/paper_files/paper/2024/file/9a8d52eb05eb7b13f54b3d9eada667b7-Paper-Conference.pdf)
- DaTikZ + LLaMA fine-tune: [arXiv 2310.00367](https://arxiv.org/pdf/2310.00367)
- MagicGeo (training-free): [arXiv 2502.13855](https://arxiv.org/html/2502.13855)
- DiagramIR: [arXiv 2511.08283](https://arxiv.org/html/2511.08283)
- vTikZ benchmark: [arXiv 2505.04670](https://arxiv.org/abs/2505.04670)

### RL libraries & infra

- TRL: [HF docs](https://huggingface.co/docs/trl) · [GRPO+vLLM cookbook](https://huggingface.co/learn/cookbook/en/grpo_vllm_online_training)
- verl: [GitHub](https://github.com/verl-project/verl) · [HF Engineering Handbook](https://huggingface.co/blog/Weyaxi/engineering-handbook-grpo-lora-with-verl)
- OpenRLHF: [GitHub](https://github.com/openrlhf/openrlhf)
- Unsloth: [docs](https://unsloth.ai/docs)
- vLLM, SGLang: standard
- NeMo-Skills (NVIDIA): [GitHub](https://github.com/NVIDIA-NeMo/Skills)

### Verifiers and evaluation

- Math-Shepherd PRM: [arXiv 2312.08935](https://arxiv.org/pdf/2312.08935)
- Easy2Hard-Bench (IRT): [arXiv 2409.18433](https://arxiv.org/abs/2409.18433)
- AutoIRT: [arXiv 2409.08823](https://arxiv.org/html/2409.08823v1)
- GSM-Symbolic: [arXiv 2410.05229](https://arxiv.org/html/2410.05229v1)
- MathVerse: [Project](https://mathverse-cuhk.github.io/) · ECCV 2024
- MathVista: [arXiv 2310.02255](https://arxiv.org/abs/2310.02255)
- MATH-Vision: [GitHub](https://github.com/mathllm/MATH-V)
- DeepMath-Creative: [arXiv 2505.08744](https://arxiv.org/abs/2505.08744)

---

*Companion documents: `papers.md` · `RESEARCH.md` · `LITERATURE_REVIEW.md` · `AVAILABLE_SOLUTIONS.md` · `SOTA_APPROACHES.md` · `ISSUES_AND_GAPS.md`.*
