# Machine Learning & Mathematics — Ruthless Mastery Curriculum

> **Goal**: Transform how you think. ML is not a collection of algorithms — it is applied mathematics revealing the structure of data. These notes build the mathematical intuition that makes every algorithm obvious in hindsight.
> **Structure**: Each module = wrong model → right model → deep theory → visual intuition → exercises → gotchas.
> **Start here**: Read [[00_TRANSFORMATION_FRAMEWORK]] first — it lays out the 7 master patterns that recur across all of ML.

> [!tip] 🧬 New to ML / coming from biology? Read this first
> Every module and lab now opens with a **`🧬 START HERE (Beginner Primer)`** section that builds from zero using biology & bioinformatics examples, Mermaid diagrams, and practice with answers. Read the primer, then cross the **"Advanced track begins here"** divider when ready. **Beginner path:** primers of [[00_TRANSFORMATION_FRAMEWORK]] → 01 → 02 → 03 → 04, doing each matching 🧪 lab as you go.

---

## 🗺️ Learning Map — how every note connects

Follow the arrows. An arrow means "this idea is used by that one," so this is also the order that keeps you never confused.

```mermaid
flowchart TD
    FW["⭐ 00 Framework<br/>7 master patterns"]
    subgraph P1["Phase 1 · Math Foundations"]
        M01["01 Linear Algebra"]
        M02["02 Calculus & Autodiff"]
        M03["03 Probability & Stats"]
        M04["04 Optimization"]
    end
    subgraph P2["Phase 2 · Learning Theory"]
        M05["05 Learning Theory"]
        M06["06 Classical ML"]
    end
    subgraph P3["Phase 3 · Neural Nets"]
        M07["07 Neural Nets"]
        M08["08 Deep Learning"]
        M09["09 Transformers"]
    end
    subgraph P4["Phase 4 · Frontier"]
        M10["10 Probabilistic ML"]
        M11["11 Reinforcement Learning"]
        M12["12 Graph Neural Nets"]
    end
    subgraph P5["Phase 5 · Production"]
        M13["13 Production ML"]
    end
    FW --> M01
    M01 --> M02 --> M04
    M01 --> M03
    M03 --> M05
    M04 --> M05
    M05 --> M06
    M01 --> M06
    M06 --> M07
    M02 --> M07
    M07 --> M08 --> M09
    M03 --> M10
    M03 --> M11
    M08 --> M12
    M01 --> M12
    M09 --> M13
    M10 --> M13
    M11 --> M13
    M12 --> M13
```

**Each module has a hands-on lab — do it right after the module:**

```mermaid
flowchart LR
    M01["01 LinAlg"] -.-> L01["🧪 LAB 01 · PCA"]
    M07["07 Neural"] -.-> L02["🧪 LAB 02 · Backprop"]
    M04["04 Optim"] -.-> L03["🧪 LAB 03 · Landscapes"]
    M06["06 Classical"] -.-> L04["🧪 LAB 04 · SVM"]
    M08["08 DeepLearn"] -.-> L05["🧪 LAB 05 · CNN"]
    M09["09 Transformers"] -.-> L06["🧪 LAB 06 · miniGPT"]
    M10["10 ProbML"] -.-> L07["🧪 LAB 07 · VAE"]
    M11["11 RL"] -.-> L08["🧪 LAB 08 · PolicyGradient"]
    M12["12 GNN"] -.-> L09["🧪 LAB 09 · GCN"]
    M13["13 Production"] -.-> L10["🧪 LAB 10 · Capstone"]
```

---

## Phase 1 — Mathematical Foundations

| # | Module | Core Insight |
|---|--------|-------------|
| 01 | [[01_LINEAR_ALGEBRA]] | Matrices ARE transformations. Eigendecomposition finds their natural axes. |
| 02 | [[02_CALCULUS_AND_AUTODIFF]] | Derivatives = local linear maps. Chain rule = composition of maps = backprop. |
| 03 | [[03_PROBABILITY_AND_STATISTICS]] | Models are assumptions. Inference is belief updating. MLE = maximizing likelihood. |
| 04 | [[04_OPTIMIZATION]] | Loss landscapes are high-dimensional manifolds. Gradient descent follows the slope. |

## Phase 2 — Learning Theory

| # | Module | Core Insight |
|---|--------|-------------|
| 05 | [[05_STATISTICAL_LEARNING_THEORY]] | Generalization is about complexity control, not fitting the training set. |
| 06 | [[06_CLASSICAL_ML]] | Every classical algorithm is a geometric assumption about decision boundaries. |

## Phase 3 — Neural Networks

| # | Module | Core Insight |
|---|--------|-------------|
| 07 | [[07_NEURAL_NETWORKS_FROM_SCRATCH]] | A neural net is parameterized function composition. Backprop is the chain rule. |
| 08 | [[08_DEEP_LEARNING_ARCHITECTURES]] | Architectures encode inductive biases: locality, equivariance, sequential structure. |
| 09 | [[09_TRANSFORMERS_AND_ATTENTION]] | Attention = differentiable, content-based memory retrieval. |

## Phase 4 — Probabilistic and Frontier ML

| # | Module | Core Insight |
|---|--------|-------------|
| 10 | [[10_PROBABILISTIC_ML]] | Bayesian learning maintains uncertainty. Generative models learn the data distribution. |
| 11 | [[11_REINFORCEMENT_LEARNING]] | RL = learning by consequence. Credit assignment is the hard problem. |
| 12 | [[12_GRAPH_NEURAL_NETWORKS]] | Message passing = aggregating neighborhood evidence. Transformers are dense GNNs. |

## Phase 5 — Production

| # | Module | Core Insight |
|---|--------|-------------|
| 13 | [[13_PRODUCTION_ML]] | A model is not a product. An ML system includes data, features, monitoring, feedback loops. |

---

## Labs

| # | Lab | What You Build |
|---|-----|----------------|
| LAB 01 | [[LABS/LAB_01_NUMPY_LINEAR_ALGEBRA]] | PCA from scratch — compress images with eigendecomposition |
| LAB 02 | [[LABS/LAB_02_BACKPROP_FROM_SCRATCH]] | Neural net with only NumPy — forward + backward pass |
| LAB 03 | [[LABS/LAB_03_OPTIMIZATION_LANDSCAPES]] | Visualize loss landscapes + compare 5 optimizers |
| LAB 04 | [[LABS/LAB_04_SVM_AND_KERNELS]] | SVM from scratch — dual, kernel trick, visualize margins |
| LAB 05 | [[LABS/LAB_05_CNN_FROM_SCRATCH]] | Implement conv layer manually + train on MNIST |
| LAB 06 | [[LABS/LAB_06_MINITRANSFORMER]] | Character-level transformer — build GPT in 200 lines |
| LAB 07 | [[LABS/LAB_07_VAE]] | Variational autoencoder — visualize latent space |
| LAB 08 | [[LABS/LAB_08_POLICY_GRADIENT]] | REINFORCE algorithm on CartPole from scratch |
| LAB 09 | [[LABS/LAB_09_GNN_NODE_CLASSIFICATION]] | GCN on Karate Club + Cora citation network |
| LAB 10 | [[LABS/LAB_10_CAPSTONE_FULL_PIPELINE]] | End-to-end ML system: data → features → model → eval → monitoring |

---

## Learning Path

```
Week 1–2:   Phase 1 (Modules 01–04) — build the mathematical foundation
Week 3:     Phase 2 (Modules 05–06) — understand WHY learning works
Week 4–5:   Phase 3 (Modules 07–09) — neural networks to transformers
Week 6:     Phase 4 (Modules 10–12) — probabilistic ML, RL, GNN
Week 7:     Phase 5 (Module 13) — production systems
Week 8–10:  All 10 Labs — implement everything from primitives
```

---

## Core References (all free)

**Textbooks**
- Gilbert Strang — [Linear Algebra and Its Applications (MIT OCW 18.06)](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/)
- Hastie, Tibshirani, Friedman — [Elements of Statistical Learning](https://hastie.su.domains/ElemStatLearn/)
- Goodfellow, Bengio, Courville — [Deep Learning Book](https://www.deeplearningbook.org/)
- Murphy — [Probabilistic Machine Learning (Vol 1 & 2)](https://probml.github.io/pml-book/)
- Sutton & Barto — [Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book-2nd.html)
- Hamilton — [Graph Representation Learning](https://www.cs.mcgill.ca/~wlh/grl_book/)
- Shalev-Shwartz & Ben-David — [Understanding Machine Learning](https://www.cs.huji.ac.il/~shais/UnderstandingMachineLearning/)

**Courses**
- 3Blue1Brown — [Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) + [Essence of Calculus](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr)
- Stanford CS229 — [Machine Learning](https://cs229.stanford.edu/)
- Stanford CS231n — [CNNs for Visual Recognition](https://cs231n.stanford.edu/)
- Stanford CS224W — [Graph ML](http://web.stanford.edu/class/cs224w/)
- Andrej Karpathy — [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) ← highest ROI course in existence
- fast.ai — [Practical Deep Learning](https://course.fast.ai/)
- David Silver UCL — [Reinforcement Learning](https://www.davidsilver.uk/teaching/)
- Stat 110 (Harvard) — [Probability](https://projects.iq.harvard.edu/stat110)

---

## How to Use This Curriculum

1. **Never skip "The Wrong Mental Model."** It erases bad intuitions that block understanding.
2. **Draw every diagram yourself** before reading the explanation. Force prediction.
3. **Run every code block** — reading code is not the same as running it.
4. **After each module, close the notes and explain the core insight from memory.**
5. **Labs are non-negotiable** — math only becomes real when you implement it from primitives.
6. **Return to earlier modules after completing later ones.** Linear algebra looks different after backprop.
