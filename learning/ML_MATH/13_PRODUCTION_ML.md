# 13 — Production ML: From Model to System

Parent: [[00_CURRICULUM]] | Prev: [[12_GRAPH_NEURAL_NETWORKS]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** builds everything from zero, using biology and bioinformatics examples. Every symbol is explained *before* it is used. When you reach the **"Advanced track begins here"** divider, you'll be ready for the original, denser notes below it. Take the primer top-to-bottom — don't skip ahead.

### 1. Why you should care (bioinformatics framing)

Suppose you trained a classifier that flags **tumor vs. normal** from a gene-expression sample and it scores 96% on your held-out data. That is **not a product** — it's a coffee-break demo. The moment a real lab feeds it samples run on a *new sequencer*, six months later, with a slightly different prep protocol, that accuracy can quietly rot and nobody notices. **Production ML** is the discipline of building the whole *system* around the model so it keeps working — and so a colleague (or a regulator) can reproduce exactly what you did.

### 2. The biology picture (no math symbols yet)

Think of your model like a **diagnostic assay** you're deploying in a clinical lab. Nobody validates a new ELISA kit once and then never checks it again. A real assay has: a defined sample-intake process, standardized reagents, calibration controls, a validation cohort, batch-to-batch quality control, recorded lot numbers, and ongoing monitoring for drift. A deployed ML model needs *exactly* the same scaffolding. **The model file is just one reagent inside a much bigger assay.**

> [!tip] The one idea
> A trained model is **not** a product. The product is a **pipeline**:
> **data → features → training → evaluation → deployment → monitoring → feedback**, running in a loop.
> Most real-world ML failures are **data or pipeline failures**, not "the math was wrong."

### 3. Build it from zero

**The pipeline, stage by stage.**
1. **Data** — the raw samples (expression profiles, images, reads). Garbage in, garbage out; most failures start here.
2. **Features** — the numbers you actually feed the model, derived from raw data (normalized counts, batch-corrected values). The recipe that turns raw data into features must be **identical** in training and in production. If it isn't, you get **train/serve skew** — the model sees differently-shaped inputs live than it trained on, like calibrating an assay at one temperature and running it at another.
3. **Training** — fit the model's parameters on the **training** split.
4. **Evaluation** — measure quality on data the model *never trained on*. Accuracy alone lies on imbalanced data (if 99% of samples are healthy, "always predict healthy" scores 99%!), so you need precision/recall and friends — see [[05_STATISTICAL_LEARNING_THEORY]].
5. **Deployment** — package the model so it can score new samples (an overnight batch job, or a live service).
6. **Monitoring** — watch the running system for trouble. This is the stage beginners skip and professionals obsess over.
7. **Feedback loop** — new labeled outcomes flow back in, you retrain, and the loop repeats.

**Drift: why a model rots.** The world your model trained on is not frozen.
- **Data drift (covariate shift)**: the *inputs* change. A new sequencing machine or reagent lot shifts the distribution of your feature values even though the underlying biology (tumor vs. normal) is unchanged. Written $P(X)$ **changes** — the notation just means "the distribution of the inputs $X$."
- **Label / concept drift**: the *relationship* between inputs and answer changes. E.g. a new tumor subtype appears that expresses differently, so the input→label mapping has moved. Written $P(Y \mid X)$ **changes** — read "the probability of label $Y$ given inputs $X$."

You **monitor** precisely to catch drift before it silently harms patients.

**Reproducibility & versioning.** A bioinformatics result nobody can reproduce is not a result. *Reproducible* means: **same data + same code + same environment ⇒ same model**, every time. That requires **versioning** three things: the **data** (which exact dataset snapshot), the **code** (which git commit), and the **model** (which trained artifact — so you can roll back to last week's model if the new one misbehaves). This is the ML version of recording lot numbers and protocol versions in a lab notebook.

**Why monitoring matters (the punchline).** Unlike ordinary software, an ML model can fail **silently** — it keeps returning confident, well-formed answers while quietly being *wrong* because the world drifted. No crash, no error log. The only way to know is to watch three things over time: **input distributions**, **output distributions**, and (once labels eventually arrive) **accuracy**. Two master patterns show up here:
- Pattern (7) **uncertainty is information** — a model that also reports *how confident it is* lets you route low-confidence cases to a human ([[10_PROBABILISTIC_ML]] covers calibration).
- Pattern (5) **bias–variance** — it tells you whether disappointing accuracy comes from a model too simple (**bias**) or one that memorized its training batch (**variance**) — see [[05_STATISTICAL_LEARNING_THEORY]] and [[00_TRANSFORMATION_FRAMEWORK]].

### 4. See it — Mermaid diagrams

**The production pipeline is a loop, not a line:**

```mermaid
flowchart LR
    D["data"] --> F["features"]
    F --> T["training"]
    T --> E["evaluation"]
    E --> DEP["deployment"]
    DEP --> M["monitoring"]
    M --> FB["feedback<br/>new labels arrive"]
    FB --> D
```

**Monitoring catches drift before it hurts anyone:**

```mermaid
flowchart TD
    LIVE["live samples arrive"] --> CHK{"input distribution<br/>still looks like training data"}
    CHK -->|"yes"| OK["trust predictions"]
    CHK -->|"no, drift detected"| ALERT["alert<br/>investigate and retrain"]
```

**The model is a small slice of the real system:**

```mermaid
flowchart TD
    SYS["production ML system"] --> DATA["data plus features<br/>most of the work"]
    SYS --> MODEL["model code<br/>a small slice"]
    SYS --> OPS["serving plus monitoring plus versioning<br/>most of the work"]
```

### 5. Worked by hand (tiny numbers)

**Why accuracy lies.** A tumor screen is tested on 100 samples: 10 are truly tumor, 90 are normal. The model calls "tumor" 8 times — 6 are correct, 2 are false alarms — and it **misses 4 real tumors**.

Count the four outcomes:
- **TP** (true positive, called tumor & is tumor) $= 6$
- **FP** (false positive, called tumor but normal) $= 2$
- **FN** (false negative, missed a real tumor) $= 4$
- **TN** (true negative, correctly called normal) $= 88$

Now the metrics:
$$\text{accuracy} = \frac{TP + TN}{100} = \frac{6 + 88}{100} = 94\%$$
Sounds great! But:
$$\text{recall} = \frac{TP}{TP + FN} = \frac{6}{10} = 60\% \qquad \text{precision} = \frac{TP}{TP + FP} = \frac{6}{8} = 75\%$$

For a cancer screen, **missing 40% of real tumors** is a disaster — and 94% accuracy hid it completely. That is why accuracy alone is effectively banned on imbalanced clinical data.

### 6. Run it in Python

```python
import numpy as np

# --- Why accuracy lies: a tumor screen on imbalanced data ---
# 100 samples: 10 true tumors, 90 normal.
# Model called "tumor" 8 times: 6 correct, 2 false alarms; missed 4 tumors.
TP, FP, FN, TN = 6, 2, 4, 88
accuracy  = (TP + TN) / (TP + FP + FN + TN)
recall    = TP / (TP + FN)     # of real tumors, how many did we catch?
precision = TP / (TP + FP)     # of tumor calls, how many were right?
print(f"accuracy={accuracy:.0%}  recall={recall:.0%}  precision={precision:.0%}")
# accuracy=94%  recall=60%  precision=75%  -> 94% hid that we miss 40% of tumors

# --- A tiny drift monitor: has the input distribution shifted? ---
rng = np.random.default_rng(0)
train_feature = rng.normal(loc=5.0, scale=1.0, size=1000)   # training batch
live_feature  = rng.normal(loc=6.2, scale=1.0, size=1000)   # months later, new sequencer

def standardized_shift(a, b):
    # simple standardized mean shift as a drift signal
    return abs(a.mean() - b.mean()) / a.std()

shift = standardized_shift(train_feature, live_feature)
print(f"drift signal = {shift:.2f} ->", "ALERT: retrain" if shift > 0.5 else "ok")
```

Run it: the classifier looks 94% accurate yet misses 40% of tumors, and the drift monitor fires when the live feature's mean has crept away from the training mean — the two ways production ML actually bites you.

### 7. 🔗 How this connects

- **← Prerequisites:** [[05_STATISTICAL_LEARNING_THEORY]] (train/val/test discipline, overfitting, why accuracy misleads), [[10_PROBABILISTIC_ML]] (calibration and uncertainty, so you can flag low-confidence cases). In truth the **whole curriculum** feeds into this module — everything you built now has to survive contact with the real world.
- **→ Used next in:** this is the **capstone** module — the destination where every model you trained gets deployed and kept alive.
- **⭐ Master patterns:** (5) **bias–variance** (diagnosing *why* a model underperforms) and (7) **uncertainty is information** (calibrated confidence drives human-in-the-loop review) — see [[00_TRANSFORMATION_FRAMEWORK]].
- **🧪 Lab:** [[LABS/LAB_10_CAPSTONE_FULL_PIPELINE]] — build the full pipeline end to end.

### 8. ✅ Check yourself

> [!question] Q1
> A model gets **99% accuracy** detecting a disease that occurs in **1%** of samples. Why might this be worthless?
> > [!success]- Answer
> > A model that *always predicts "healthy"* also scores 99%. Accuracy is meaningless on imbalanced data — you must check **recall** (did it catch the rare positives?) and **precision**.

> [!question] Q2
> Your lab buys a new sequencer, and months later accuracy drops even though the code never changed. Which kind of drift is this, and what should have caught it?
> > [!success]- Answer
> > **Data drift / covariate shift** — the input distribution $P(X)$ moved while the biology $P(Y\mid X)$ stayed the same. **Input-distribution monitoring** (comparing live feature distributions to the training distribution) would have flagged it.

> [!question] Q3
> What **three** things must you version to make a result reproducible?
> > [!success]- Answer
> > The **data** (exact snapshot), the **code** (git commit), and the **model** (trained artifact). Pinning the **environment** matters too. Same data + same code + same environment ⇒ same model.

> [!question] Q4
> A model flags **20** samples as tumor; **15** are correct. There were **25** true tumors in the set. Compute precision and recall.
> > [!success]- Answer
> > Precision $= 15/20 = 75\%$ (of your tumor calls, how many were right). Recall $= 15/25 = 60\%$ (of real tumors, how many you caught).

> [!question] Q5
> Why can an ML model fail **silently**, where ordinary software would crash?
> > [!success]- Answer
> > It keeps returning confident, well-formed predictions even when they're wrong, because the input distribution has drifted. No exception is thrown and no log line appears — only **monitoring** of inputs, outputs, and delayed accuracy reveals the rot.

### 9. 🌉 Bridge into the advanced notes

You now have the intuition. The original notes below use compact notation — here's your decoder so nothing looks foreign:

| Advanced notation | What it means (primer words) |
|---|---|
| $P(X)$ | the distribution of the input features |
| $P(Y \mid X)$ | probability of label $Y$ given inputs $X$ — what the model estimates |
| covariate shift | inputs drift; the input→label rule is unchanged |
| concept drift | the input→label rule itself changes |
| PSI / KL divergence / KS test | numeric tests for "has a distribution moved?" |
| precision / recall / F1 | quality metrics that survive class imbalance |
| calibration | a "90% confident" prediction should be right 90% of the time |
| train/serve skew | features computed differently in training vs. production |

> [!note] Ready
> Everything from the divider down is the original, denser treatment (the ML iceberg, feature engineering, evaluation metrics, distribution shift, serving patterns, MLOps, anti-patterns). You have the foundation to follow it now.

---
### ⏭️ Advanced track begins here
---

> **Core Insight**: A model is not a product. Production ML is 90% everything around the model — data pipelines, feature engineering, monitoring, feedback loops, serving infrastructure. Most ML failures in production are data or system failures, not model failures.

---

## Theory

### The ML System Iceberg

```
What people think ML is:
          ┌──────────────────┐
          │    Model code     │   ← tiny
          └──────────────────┘

What ML actually is:
  Data collection & cleaning
  Feature engineering
  Training pipeline
  Validation & testing
  Serving infrastructure
  Monitoring & alerting
  A/B testing framework
  Feedback loops
  ┌──────────────────┐
  │    Model code     │   ← ~5% of the work
  └──────────────────┘
  Data versioning
  Model versioning
  Retraining triggers
  Deployment pipeline
```

The model is the easiest part. Getting it right in production is the hard part.

---

### Data: The Real Foundation

**The most common source of ML failures is data, not models.**

```
Data quality issues:
  Label noise:        incorrect labels (common in crowdsourced data)
  Feature leakage:    using features that contain information about the label
                      from the future (e.g., a feature computed AFTER the event)
  Train/serve skew:   data distribution at training ≠ at serving
  Distribution shift: world changes; model's training distribution becomes stale
  Selection bias:     data collection process is biased toward certain examples
  Survivorship bias:  only successful outcomes are recorded
```

**Feature leakage** is the most dangerous because it's hard to detect:
```
Example: predicting loan default
  Dangerous feature: account was flagged by compliance team
  Why: compliance flags AFTER looking at behavior → uses future information
  
  How to detect: time-based split (train on past, validate on future)
                 not random split (which scrambles time)
```

---

### Feature Engineering

**The difference between a 75% and 90% accurate model is usually features, not model architecture.**

```
Numerical features:
  Normalization:       z = (x - μ) / σ      (standard score)
  Min-max scaling:     z = (x - min) / range
  Log transform:       log(1 + x)            (for right-skewed data)
  Box-Cox:             more general power transform
  Quantile transform:  map to uniform or normal distribution

Categorical features:
  One-hot encoding:    sparse binary vector (good for low cardinality)
  Ordinal encoding:    integer mapping (for ordered categories)
  Target encoding:     encode with mean of target per category (careful: leakage)
  Embedding:           learned dense vector (for high cardinality or NLP)

Temporal features:
  Time-since-event:    e.g., days since last purchase
  Cyclical encoding:   sin/cos encoding for hour/day/month (preserves periodicity)
  Lag features:        past values as features for time series
  Rolling statistics:  mean/std over past window
```

---

### Evaluation: Metrics That Matter

**Accuracy is almost never the right metric.**

```
Classification:
  Accuracy:     (TP + TN) / Total           → misleading on imbalanced data
  Precision:    TP / (TP + FP)              → "when you say positive, how often right?"
  Recall:       TP / (TP + FN)              → "how many positives did you catch?"
  F1 score:     2PR / (P + R)               → harmonic mean
  AUC-ROC:      area under ROC curve        → ranking quality, threshold-independent
  PR-AUC:       area under PR curve         → better for imbalanced classes

Regression:
  MSE / RMSE:   sensitive to outliers       → use for Gaussian noise
  MAE:          robust to outliers          → use for Laplace noise / outliers
  MAPE:         relative error              → use when scale varies

Ranking:
  NDCG:         normalized discounted cumulative gain
  MRR:          mean reciprocal rank
  Precision@k:  precision of top k results
```

**Calibration**: a model with 90% confidence should be right 90% of the time.
```
Calibration plot: plot predicted probability vs actual frequency
Perfect calibration = diagonal line
Overconfident: predicted 0.9, actual 0.7 → output probs are too high
```

---

### The Train/Val/Test Split Discipline

```
Train:      fit model parameters
Validation: select hyperparameters, architecture, features
Test:       one final evaluation — NEVER used during development

Temporal data: ALWAYS split by time, never randomly
  Train: Jan–Sep 2023
  Val:   Oct 2023
  Test:  Nov–Dec 2023

The test set is sacred. Every time you look at it, you are leaking information.
```

---

### Distribution Shift and Monitoring

**Types of shift:**
```
Covariate shift:     P(X) changes, P(Y|X) stable
  Example: new demographics of users
  Detection: compare feature distributions (KS test, PSI)

Concept drift:       P(Y|X) changes, P(X) stable
  Example: fraud patterns change
  Detection: monitor model performance metrics over time

Label shift:         P(Y) changes, P(X|Y) stable
  Example: seasonality in product categories
  Detection: monitor prediction distribution

Data quality issues: upstream data pipeline breaks
  Example: feature becomes null due to bug
  Detection: data validation (schema checks, range checks, null rates)
```

**Key monitoring metrics:**
```
Model metrics:    accuracy, AUC, F1 on labeled data (often delayed)
Data metrics:     feature distribution drift (PSI, KL divergence, KS test)
Prediction metrics: distribution of model outputs (early warning)
Business metrics: downstream impact (conversions, clicks, revenue)
```

---

### Model Serving Patterns

```
Batch inference:
  Run predictions on stored data periodically (offline)
  Use for: offline scoring, reports, non-real-time features
  Latency: hours to days (doesn't matter)
  Scale: can process massive volumes cheaply

Online inference:
  Predictions on request, in real-time
  Use for: live recommendations, fraud detection, user-facing features
  Latency: <100ms typically
  Scale: must handle peak QPS

Streaming inference:
  Process events as they arrive (Kafka/Kinesis consumers)
  Use for: fraud detection on transactions, anomaly detection
  Latency: seconds

Feature stores:
  Unified feature computation layer
  Serve same features at training and serving time
  Prevents train/serve skew
  Examples: Feast, Hopsworks, Tecton
```

---

### ML System Design Checklist

Before deploying any ML system:

```
Data:
  □ Train/val/test split is time-based (if temporal data)
  □ No feature leakage (validate with time-forward holdout)
  □ Data validation in pipeline (schema, distributions, nulls)
  □ Labeled data for evaluation is representative of production

Model:
  □ Baseline established (rule-based or simple model)
  □ Evaluation metric matches business objective
  □ Model is calibrated (not just accurate)
  □ Failure modes are understood and acceptable

Production:
  □ Model versioning (can roll back)
  □ A/B testing framework in place before launch
  □ Feature drift monitoring
  □ Prediction distribution monitoring
  □ Retraining trigger defined (time-based or performance-based)
  □ Alerting on data quality issues
  □ Latency and throughput requirements met

Ethics:
  □ Fairness evaluation across demographic groups
  □ Model explanation capability (for regulated domains)
  □ Data privacy compliance
```

---

### Experiment Tracking and MLOps

```
Experiment tracking: log every training run
  - Parameters (hyperparameters, architecture)
  - Metrics (train/val loss, AUC, etc.)
  - Artifacts (model weights, confusion matrices)
  Tools: MLflow, Weights & Biases, Neptune

Model registry: version control for models
  - Staging → Production → Archived lifecycle
  - Link model to training run and dataset version
  Tools: MLflow Model Registry, Vertex AI Model Registry

Data versioning: version control for datasets
  - Reproducibility: same data + same code = same model
  Tools: DVC (Data Version Control), Delta Lake

Orchestration: manage multi-step training pipelines
  - Feature engineering → training → evaluation → registration
  Tools: Airflow, Prefect, Metaflow, Vertex AI Pipelines
```

---

## Key Anti-Patterns to Avoid

| Anti-pattern | Consequence | Fix |
|-------------|-------------|-----|
| Random split on time-series | Overestimated model quality | Always split by time |
| Feature leakage | Model appears perfect, fails in prod | Time-forward validation |
| Multiple test set evaluations | Overfitted to test set | Use test set once |
| No baseline | Don't know if ML adds value | Always build simple baseline first |
| Single metric optimization | Gaming the metric | Use multiple metrics + business review |
| No monitoring | Silent model degradation | Monitor data and predictions daily |
| Big-bang deployment | High risk | Canary, A/B testing, gradual rollout |

---

## Resources

- Chip Huyen — [Designing Machine Learning Systems](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/)
- [Rules of ML (Google)](https://developers.google.com/machine-learning/guides/rules-of-ml)
- [Machine Learning Engineering (Andriy Burkov, free)](http://www.mlebook.com/)
- [ML Test Score (Google SRE for ML)](https://storage.googleapis.com/pub-tools-public-publication-data/pdf/aad9f93b86b7addfea4c419b9100c6cdd26cacea.pdf)

## Completion

You have completed all 13 modules. Now do the labs: [[LABS/LAB_01_NUMPY_LINEAR_ALGEBRA]] → [[LABS/LAB_10_CAPSTONE_FULL_PIPELINE]]

Return to [[00_CURRICULUM]] to track your progress.
