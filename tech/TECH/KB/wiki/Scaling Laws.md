---
title: Scaling Laws
date_added: 2026-05-14
tags: [scaling, llm, deep-learning, training, compute]
status: draft
source_paper: ["Scaling Laws for Neural Language Models (Kaplan et al., 2020)", "Training Compute-Optimal Large Language Models (Hoffmann et al., 2022)"]
importance: high
---

## Summary

Scaling laws describe the empirical relationships between model performance and three key factors: the number of model parameters, the size of the training dataset, and the amount of compute used during training. Pioneered by Kaplan et al. (2020) at OpenAI and later refined by Hoffmann et al. (2022) at DeepMind (the "Chinchilla" paper), these laws reveal that language model loss follows smooth power-law curves as each of these variables grows — enabling researchers to predict performance and make principled decisions about resource allocation before committing to expensive training runs.

## Key Ideas

- **Power-law scaling**: Model loss decreases predictably as a power law with respect to parameters (N), data tokens (D), and compute (C). The relationship holds across many orders of magnitude.
- **Compute-optimal frontier (Chinchilla)**: Hoffmann et al. showed that for a fixed compute budget, the optimal strategy is to scale parameters and data roughly equally — overturning the earlier assumption that larger models trained on fixed data were always better. The rule of thumb: ~20 tokens per parameter.
- **Emergent capabilities**: Beyond smooth loss curves, certain capabilities (e.g., multi-step arithmetic, chain-of-thought reasoning) appear abruptly at threshold scales, not predicted by loss alone.
- **Data bottleneck**: As models grow, high-quality data becomes the binding constraint. Repeated token exposure degrades returns significantly.
- **Irreducible loss**: Even infinite compute cannot reduce loss below a floor set by the inherent entropy of natural language (irreducible loss).

## How It Connects

- [[Transformer Architecture]] — the architecture that scaling laws were primarily characterised on
- [[Training Compute & FLOPs]] — how compute (C ≈ 6ND) is estimated and tracked
- [[Data Curation]] — why scaling laws make data quality a first-class concern
- [[Emergent Abilities in LLMs]] — the non-smooth phenomena that scaling laws don't fully explain
- [[Model Evaluation & Benchmarks]] — loss is a proxy; downstream task scaling can differ
- [[Chinchilla]] — the landmark model demonstrating compute-optimal training

## Research Gaps

- Do scaling laws hold for modalities beyond text (vision, audio, multimodal)?
- How do scaling laws interact with RLHF/fine-tuning stages — do they still govern post-training alignment?
- Can data quality be formally incorporated into the scaling law framework, not just quantity?
- What drives emergent capabilities — is there a finer-grained predictor than raw scale?
- Do scaling laws plateau, and if so, at what horizon?

## Quotes Worth Keeping

> "We find that language modeling performance improves smoothly and predictably as we scale up model size, data, and compute." — Kaplan et al., 2020

> "Given a fixed FLOPs budget, the optimal model is significantly smaller than the models currently being trained." — Hoffmann et al., 2022
