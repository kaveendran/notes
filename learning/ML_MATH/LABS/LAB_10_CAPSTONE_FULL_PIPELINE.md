# LAB 10 — Capstone: End-to-End ML System

Parent: [[../00_CURRICULUM]] | Theory: [[../13_PRODUCTION_ML]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** frames the capstone as a **clinical diagnostic pipeline** and defines every symbol before it's used. This is the lab that ties the *whole* curriculum together, so its links reach back to several earlier modules. Work straight down; at the **"Advanced track begins here"** divider you'll be ready for the full lab below.

### 1. Why you should care (what you'll build + bio framing)

A model sitting in a notebook is not a diagnostic tool. In this capstone you build the **entire pipeline**: raw data → features → model → *honest* evaluation → fairness audit → live drift monitoring. Think of it as taking a **tumor-vs-normal classifier** from a Jupyter cell all the way to a clinic — where it must keep working month after month as the lab's scanner, reagents, and patient mix quietly change (**batch drift**). The dataset in the lab is Adult Income, but read every step as "diagnose the sample, then keep trusting the diagnosis."

### 2. The biology picture (no symbols)

You have a table of patients. Each **row** is one sample (a biopsy), each **column** is a measurement (age, a marker level, an expression summary), and one column is the **label**: tumor (1) or normal (0).

Two jobs:
1. **Predict** the label for new patients you've never seen.
2. **Keep trusting** that prediction over time — because next quarter's scanner calibration or reagent batch can shift the numbers so the model silently degrades.

A good pipeline does both, and — crucially — never *cheats* by peeking at the answers it will be graded on.

### 3. The key idea from zero (a trustworthy pipeline)

A pipeline is a **chain of transformations**, each stage feeding the next. Two ideas decide whether you can trust the end:

**(a) Bias–variance — pattern (5).** Split your patients into three piles:
$$\text{data} \;\to\; \underbrace{\text{train}}_{\text{fit the model}} \;+\; \underbrace{\text{validation}}_{\text{tune choices}} \;+\; \underbrace{\text{test}}_{\text{touch ONCE, at the end}}$$
A **too-simple** model *underfits* (high **bias** — misses real signal). A **too-flexible** model *memorizes noise* in the training set (high **variance** — fails on new patients). You pick the middle using the *validation* set, and you keep the *test* set sealed so your final accuracy is an honest estimate of real-world performance.

**(b) Uncertainty is information — pattern (7).** A good classifier outputs a **calibrated probability** $p$, not just 0/1. A patient with $p = 0.55$ ("barely tumor") is clinically different from one with $p = 0.99$ — the number itself carries information you must not throw away. The same idea powers **drift monitoring**: you measure how much the *distribution* of incoming data has moved using the **Population Stability Index**:
$$\text{PSI} = \sum_i (a_i - e_i)\,\ln\!\frac{a_i}{e_i}$$
where $e_i$ is the fraction of *training* (expected) samples in bin $i$ and $a_i$ the fraction of *current production* (actual) samples. It's a relative-entropy-style distance between two distributions — small PSI means "same world," large PSI means "your model is now seeing patients it wasn't trained for."

### 4. See it — the lab pipeline

```mermaid
flowchart LR
    D["Raw patient table"] --> E["EDA<br/>missing values and distributions"]
    E --> FE["Feature engineering<br/>encode, combine, bucket"]
    FE --> SP["Split<br/>train / val / test"]
    SP --> M["Compare models<br/>linear to boosted trees"]
    M --> V["Evaluate<br/>AUC, F1, calibration"]
    V --> B["Fairness audit<br/>errors across groups"]
    B --> DP["Deploy"]
    DP --> MO["Monitor drift<br/>PSI over time"]
    MO -->|"drift detected"| FE
```

The bias–variance choice you make at the model-comparison step:

```mermaid
flowchart TD
    S["Too simple model"] --> U["Underfit<br/>high bias"]
    X["Too flexible model"] --> O["Overfit<br/>high variance, memorizes noise"]
    J["Balanced model<br/>chosen on validation"] --> Gd["Generalizes to new patients"]
```

### 5. Warm-up by hand (tiny numbers)

Let's compute a **PSI** drift score by hand with 2 bins. Suppose a marker was evenly split in training but skews high in production:

- Expected (training): $e = [0.5,\ 0.5]$
- Actual (production): $a = [0.7,\ 0.3]$

$$\text{PSI} = (0.7 - 0.5)\ln\tfrac{0.7}{0.5} + (0.3 - 0.5)\ln\tfrac{0.3}{0.5}$$
$$= 0.2\,(0.336) + (-0.2)(-0.511) = 0.067 + 0.102 = 0.17$$

A PSI of $\approx 0.17$ lands in the **0.1–0.2 "slight shift"** band — a *warning*, not yet an alert. Biologically: your reagent batch nudged the marker distribution; watch it, and if PSI climbs past 0.2, retrain.

### 6. Setup in Python

```python
import numpy as np
from sklearn.model_selection import train_test_split

# Tiny bio-flavored table: 6 patients, 2 markers, label tumor(1)/normal(0)
X = np.array([
    [55, 8.1],   # [age, marker_level]
    [62, 9.4],
    [40, 2.1],
    [35, 1.8],
    [70, 7.7],
    [28, 1.2],
])
y = np.array([1, 1, 0, 0, 1, 0])          # tumor vs normal

# GOLDEN RULE: split BEFORE you look at the test set
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.34, random_state=0, stratify=y
)
print("train:", X_train.shape, " test:", X_test.shape)

def psi(expected, actual, bins=2):
    """Population Stability Index: how far production drifted from training."""
    e, edges = np.histogram(expected, bins=bins)
    a, _     = np.histogram(actual, bins=edges)
    e = np.clip(e / e.sum(), 1e-8, None)
    a = np.clip(a / a.sum(), 1e-8, None)
    return np.sum((a - e) * np.log(a / e))

# reproduce the hand calc: two groups, 50/50 vs 70/30
print(round(psi(np.r_[np.zeros(50), np.ones(50)],
                np.r_[np.zeros(70), np.ones(30)]), 2))   # ~0.17
```

The lab uses this exact `psi` idea across many features to build a monitoring dashboard, plus scikit-learn / XGBoost for the models and `calibration_curve` for the probability check.

### 7. 🔗 How this connects

- **← Comes from:** [[../13_PRODUCTION_ML]] — deployment, monitoring, drift, and the discipline of honest evaluation.
- **🧩 Ties together (this is the capstone):** [[../06_CLASSICAL_ML]] (the logistic-regression → tree → boosting models you compare), [[../05_STATISTICAL_LEARNING_THEORY]] (bias–variance, generalization, why the test set is sacred), [[../01_LINEAR_ALGEBRA]] (every patient row is a feature vector; scaling is a transform).
- **⭐ Master patterns:** [[../00_TRANSFORMATION_FRAMEWORK]] — **(5) bias–variance** (pick model complexity on validation) and **(7) uncertainty is information** (calibrated probabilities + PSI drift).
- **↩ Map:** [[../00_CURRICULUM]] — the full curriculum this capstone completes.

### 8. ✅ Before you start (check yourself)

> [!question] Q1
> Why must you never tune your model on the **test** set?
> > [!success]- Answer
> > The test set is your only honest estimate of performance on *new* patients. Tuning on it leaks its information into the model, so your reported accuracy becomes optimistic and untrustworthy — you'd be grading yourself on the exam you studied from.

> [!question] Q2
> A model gets 85% accuracy by always predicting "normal" when only 15% of samples are tumors. Is accuracy a good metric here?
> > [!success]- Answer
> > No — with class imbalance, accuracy hides that the model never catches a tumor. Use **AUC, F1, precision/recall** (and check **recall** on the tumor class especially).

> [!question] Q3
> Two patients both get predicted "tumor," but one has $p = 0.55$ and the other $p = 0.99$. Which master pattern says these are *not* the same result?
> > [!success]- Answer
> > **(7) uncertainty is information** — the probability itself is clinically meaningful, which is why the lab checks **calibration** (do the probabilities mean what they say?).

> [!question] Q4
> Compute the PSI for expected $[0.5, 0.5]$ vs actual $[0.7, 0.3]$. Is it stable, a warning, or an alert?
> > [!success]- Answer
> > $\approx 0.17$ (see the warm-up). That's the **0.1–0.2 "slight shift" / warning** band — monitor closely; retrain if it crosses 0.2.

> [!question] Q5
> Which master pattern warns that a very flexible model may memorize noise and fail on new patients?
> > [!success]- Answer
> > **(5) bias–variance** — high flexibility → high **variance** → overfitting. You trade it off against bias using the validation set.

### 9. 🌉 Bridge into the lab

You have the mental model: a chain of transforms, judged by honest evaluation and watched for drift. Decoder for the terms the lab throws at you:

| In the lab you'll see | Primer words |
|---|---|
| `train_test_split(..., stratify=y)` | make train/val/test piles that keep the class ratio |
| `StandardScaler` | rescale each feature to comparable units (a linear transform) |
| `roc_auc_score`, `f1_score` | metrics that survive class imbalance (not raw accuracy) |
| `calibration_curve` | do predicted probabilities match real frequencies? (pattern 7) |
| FPR / FNR across groups | **fairness audit** — are errors systematically worse for some patients? |
| PSI / `psi(...)` | **drift** score: how far production data moved from training |

> [!note] Ready
> Everything below the divider is the original, full capstone (EDA → feature engineering → model comparison → calibration → fairness → drift dashboard). You now know why each stage exists and what to look for.

---
### ⏭️ Advanced track begins here
---

> **What you build**: A complete, production-quality ML system — data exploration, feature engineering, model selection, evaluation, bias analysis, and a monitoring dashboard. You apply every concept from the curriculum to a real tabular dataset.

---

## Objective

1. Exploratory data analysis (EDA) — understand the data before modeling
2. Feature engineering — create features that capture domain knowledge
3. Model comparison — linear → tree → gradient boosting → neural net
4. Rigorous evaluation — proper splits, multiple metrics, calibration
5. Bias and fairness analysis — audit for systematic errors
6. Drift monitoring — build a dashboard to detect distribution shift

**Dataset**: Adult Income dataset (predict whether income >50K/year)

---

## Setup

```python
pip install numpy pandas matplotlib seaborn scikit-learn xgboost torch
```

---

## Part 1: Data Exploration

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler, LabelEncoder
import warnings
warnings.filterwarnings('ignore')

# Load Adult Income dataset
from sklearn.datasets import fetch_openml
adult = fetch_openml('adult', version=2, as_frame=True)
df = adult.frame.copy()
df.rename(columns={'class': 'income'}, inplace=True)
df['income'] = (df['income'].str.strip() == '>50K').astype(int)

print("Dataset overview:")
print(df.info())
print(f"\nClass distribution:")
print(df['income'].value_counts())
print(f"Class imbalance: {df['income'].mean():.1%} positive")

# ─────────────────────────────────────────────────────────────────────
# ALWAYS DO THIS BEFORE MODELING:
# 1. Missing values
# 2. Distribution of each feature
# 3. Correlation with target
# 4. Potential leakage
# ─────────────────────────────────────────────────────────────────────

print("\nMissing values:")
print(df.isnull().sum())
print("\nMissing '?' values:")
print((df == '?').sum())

# Replace '?' with NaN
df.replace('?', np.nan, inplace=True)
print(f"\nTotal missing after replacement: {df.isnull().sum().sum()}")
```

---

## Part 2: EDA Visualizations

```python
fig, axes = plt.subplots(2, 3, figsize=(15, 10))

# Age distribution by income
axes[0, 0].hist([df[df['income']==0]['age'].dropna(),
                  df[df['income']==1]['age'].dropna()],
                 bins=30, label=['≤50K', '>50K'], alpha=0.7, color=['blue', 'red'])
axes[0, 0].set_xlabel('Age')
axes[0, 0].set_title('Age distribution by income')
axes[0, 0].legend()

# Education level
edu_income = df.groupby('education')['income'].mean().sort_values()
axes[0, 1].barh(range(len(edu_income)), edu_income.values)
axes[0, 1].set_yticks(range(len(edu_income)))
axes[0, 1].set_yticklabels(edu_income.index, fontsize=8)
axes[0, 1].set_xlabel('P(income > 50K)')
axes[0, 1].set_title('Income rate by education')

# Hours per week
axes[0, 2].hist([df[df['income']==0]['hours-per-week'].dropna(),
                  df[df['income']==1]['hours-per-week'].dropna()],
                 bins=30, label=['≤50K', '>50K'], alpha=0.7, color=['blue', 'red'])
axes[0, 2].set_xlabel('Hours per week')
axes[0, 2].set_title('Hours per week by income')
axes[0, 2].legend()

# Occupation
occ_income = df.groupby('occupation')['income'].mean().sort_values()
axes[1, 0].barh(range(len(occ_income)), occ_income.values)
axes[1, 0].set_yticks(range(len(occ_income)))
axes[1, 0].set_yticklabels(occ_income.index, fontsize=8)
axes[1, 0].set_xlabel('P(income > 50K)')
axes[1, 0].set_title('Income rate by occupation')

# Gender (important for fairness analysis later)
gender_income = df.groupby('sex')['income'].agg(['mean', 'count'])
axes[1, 1].bar(gender_income.index, gender_income['mean'])
axes[1, 1].set_ylabel('P(income > 50K)')
axes[1, 1].set_title('Income rate by sex\n(fairness-sensitive feature)')

# Correlation heatmap (numerical features)
num_cols = ['age', 'fnlwgt', 'education-num', 'capital-gain',
            'capital-loss', 'hours-per-week', 'income']
corr = df[num_cols].corr()
im = axes[1, 2].imshow(corr, cmap='RdBu', vmin=-1, vmax=1)
axes[1, 2].set_xticks(range(len(num_cols)))
axes[1, 2].set_yticks(range(len(num_cols)))
axes[1, 2].set_xticklabels(num_cols, rotation=45, ha='right', fontsize=7)
axes[1, 2].set_yticklabels(num_cols, fontsize=7)
axes[1, 2].set_title('Feature correlations')
plt.colorbar(im, ax=axes[1, 2])

plt.tight_layout()
plt.show()
```

---

## Part 3: Feature Engineering

```python
def engineer_features(df):
    """
    Create features that capture domain knowledge.
    This is usually the highest-ROI step in ML.
    """
    df = df.copy()
    
    # Handle missing values
    for col in df.select_dtypes(include='object').columns:
        df[col] = df[col].fillna(df[col].mode()[0])
    for col in df.select_dtypes(include='number').columns:
        df[col] = df[col].fillna(df[col].median())
    
    # ─── NEW FEATURES ──────────────────────────────────────────────────
    
    # Capital: combine gains and losses into net capital
    df['capital_net'] = df['capital-gain'] - df['capital-loss']
    df['has_capital'] = (df['capital_net'] != 0).astype(int)
    
    # Working status: part-time vs full-time vs overwork
    df['work_intensity'] = pd.cut(df['hours-per-week'],
                                  bins=[0, 20, 40, 50, 100],
                                  labels=['part_time', 'full_time', 'overtime', 'extreme'])
    
    # Education bucketing
    edu_map = {
        '1st-4th': 'no_diploma', '5th-6th': 'no_diploma',
        '7th-8th': 'no_diploma', '9th': 'no_diploma',
        '10th': 'some_school', '11th': 'some_school',
        '12th': 'some_school', 'HS-grad': 'hs_grad',
        'Some-college': 'some_college', 'Assoc-acdm': 'assoc',
        'Assoc-voc': 'assoc', 'Bachelors': 'bachelors',
        'Masters': 'graduate', 'Prof-school': 'graduate',
        'Doctorate': 'graduate'
    }
    df['edu_level'] = df['education'].map(edu_map)
    
    # Marital status simplification
    df['married'] = df['marital-status'].isin(
        ['Married-civ-spouse', 'Married-AF-spouse']
    ).astype(int)
    
    # Age buckets
    df['age_group'] = pd.cut(df['age'], bins=[0, 25, 35, 50, 65, 100],
                              labels=['young', 'young_adult', 'middle', 'senior', 'retired'])
    
    # ─── ENCODE CATEGORICALS ───────────────────────────────────────────
    categorical_cols = df.select_dtypes(include=['object', 'category']).columns
    cat_cols_to_encode = [c for c in categorical_cols if c != 'income']
    
    for col in cat_cols_to_encode:
        df[col] = LabelEncoder().fit_transform(df[col].astype(str))
    
    return df

df_engineered = engineer_features(df)

# Separate features and target
SENSITIVE_FEATURES = ['sex', 'race']  # for fairness analysis
feature_cols = [c for c in df_engineered.columns
                if c not in ['income', 'education'] + SENSITIVE_FEATURES]
X = df_engineered[feature_cols].values
y = df_engineered['income'].values
sensitive = df_engineered[SENSITIVE_FEATURES]

# IMPORTANT: time-agnostic data → random split is OK here
# For temporal data: always use time-based split
X_train, X_temp, y_train, y_temp, s_train, s_temp = train_test_split(
    X, y, sensitive, test_size=0.3, random_state=42, stratify=y
)
X_val, X_test, y_val, y_test, s_val, s_test = train_test_split(
    X_temp, y_temp, s_temp, test_size=0.5, random_state=42, stratify=y_temp
)

scaler = StandardScaler()
X_train_s = scaler.fit_transform(X_train)
X_val_s = scaler.transform(X_val)
X_test_s = scaler.transform(X_test)

print(f"Train: {len(X_train)}, Val: {len(X_val)}, Test: {len(X_test)}")
```

---

## Part 4: Model Comparison

```python
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
from sklearn.metrics import (roc_auc_score, f1_score, precision_score,
                              recall_score, brier_score_loss)
from sklearn.calibration import calibration_curve
import xgboost as xgb

models = {
    'Logistic Regression': LogisticRegression(C=1, max_iter=1000, random_state=42),
    'Random Forest': RandomForestClassifier(n_estimators=100, random_state=42, n_jobs=-1),
    'Gradient Boosting': GradientBoostingClassifier(n_estimators=100, random_state=42),
    'XGBoost': xgb.XGBClassifier(n_estimators=100, random_state=42, eval_metric='logloss'),
}

results = {}
val_preds = {}

for name, model in models.items():
    # Train
    if name in ['Logistic Regression']:
        model.fit(X_train_s, y_train)
        prob_val = model.predict_proba(X_val_s)[:, 1]
        prob_test = model.predict_proba(X_test_s)[:, 1]
    else:
        model.fit(X_train, y_train)
        prob_val = model.predict_proba(X_val)[:, 1]
        prob_test = model.predict_proba(X_test)[:, 1]
    
    threshold = 0.5
    pred_val = (prob_val >= threshold).astype(int)
    pred_test = (prob_test >= threshold).astype(int)
    
    results[name] = {
        'val_auc': roc_auc_score(y_val, prob_val),
        'val_f1': f1_score(y_val, pred_val),
        'val_precision': precision_score(y_val, pred_val),
        'val_recall': recall_score(y_val, pred_val),
        'val_brier': brier_score_loss(y_val, prob_val),
        'test_auc': roc_auc_score(y_test, prob_test),
        'test_f1': f1_score(y_test, pred_test),
    }
    val_preds[name] = prob_val
    print(f"{name:25s}: val_AUC={results[name]['val_auc']:.3f}, val_F1={results[name]['val_f1']:.3f}")

# Results table
results_df = pd.DataFrame(results).T
print(f"\n{'Model':<25} {'Val AUC':>8} {'Val F1':>8} {'Val Prec':>10} {'Val Recall':>12}")
print("-" * 65)
for name, row in results_df.iterrows():
    print(f"{name:<25} {row['val_auc']:>8.3f} {row['val_f1']:>8.3f} "
          f"{row['val_precision']:>10.3f} {row['val_recall']:>12.3f}")
```

---

## Part 5: Calibration Analysis

```python
fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# Calibration plots
for name, prob in val_preds.items():
    fraction_pos, mean_pred = calibration_curve(y_val, prob, n_bins=10)
    axes[0].plot(mean_pred, fraction_pos, 'o-', label=name, markersize=4)

axes[0].plot([0, 1], [0, 1], 'k--', label='Perfect calibration')
axes[0].set_xlabel('Mean predicted probability')
axes[0].set_ylabel('Fraction of positives')
axes[0].set_title('Calibration plot\n(curves near diagonal = well-calibrated)')
axes[0].legend(fontsize=8)

# ROC curves
from sklearn.metrics import roc_curve
for name, prob in val_preds.items():
    fpr, tpr, _ = roc_curve(y_val, prob)
    auc = results[name]['val_auc']
    axes[1].plot(fpr, tpr, label=f'{name} (AUC={auc:.3f})')

axes[1].plot([0, 1], [0, 1], 'k--', label='Random')
axes[1].set_xlabel('False Positive Rate')
axes[1].set_ylabel('True Positive Rate')
axes[1].set_title('ROC Curves (validation set)')
axes[1].legend(fontsize=8)

plt.tight_layout()
plt.show()
```

---

## Part 6: Fairness Analysis

```python
print("FAIRNESS ANALYSIS")
print("=" * 60)
print("Always audit ML models for systematic differences across groups\n")

# Use the best model (XGBoost)
best_model = models['XGBoost']
prob_test_xgb = best_model.predict_proba(X_test)[:, 1]
pred_test_xgb = (prob_test_xgb >= 0.5).astype(int)

for feature in SENSITIVE_FEATURES:
    print(f"\n{feature.upper()}:")
    for group in s_test[feature].unique():
        mask = s_test[feature] == group
        n = mask.sum()
        
        if n < 10: continue
        
        group_y = y_test[mask]
        group_pred = pred_test_xgb[mask]
        group_prob = prob_test_xgb[mask]
        
        acc = (group_pred == group_y).mean()
        fpr = ((group_pred == 1) & (group_y == 0)).sum() / (group_y == 0).sum()
        fnr = ((group_pred == 0) & (group_y == 1)).sum() / (group_y == 1).sum()
        pos_rate = group_pred.mean()
        
        print(f"  {group:20s}: n={n:5d}, acc={acc:.3f}, FPR={fpr:.3f}, FNR={fnr:.3f}, "
              f"pos_rate={pos_rate:.3f}")

print("\nFairness metrics to watch:")
print("  Equal opportunity: equal FNR across groups")
print("  Equalized odds: equal FPR AND FNR across groups")
print("  Demographic parity: equal positive prediction rate")
```

---

## Part 7: Drift Monitoring Dashboard

```python
def psi(expected, actual, n_bins=10):
    """
    Population Stability Index: measures feature distribution drift.
    PSI < 0.1: stable, 0.1-0.2: slight shift, > 0.2: significant shift
    """
    expected = np.array(expected)
    actual = np.array(actual)
    
    bins = np.percentile(expected, np.linspace(0, 100, n_bins + 1))
    bins[0] -= 1e-8
    bins[-1] += 1e-8
    
    e_pct = np.histogram(expected, bins=bins)[0] / len(expected)
    a_pct = np.histogram(actual, bins=bins)[0] / len(actual)
    
    e_pct = np.clip(e_pct, 1e-8, None)
    a_pct = np.clip(a_pct, 1e-8, None)
    
    return np.sum((a_pct - e_pct) * np.log(a_pct / e_pct))

# Simulate drift: create "current production data" with distribution shift
np.random.seed(99)
drift_mask = np.random.choice(len(X_test), size=1000, replace=False)
X_production = X_test[drift_mask].copy()

# Artificially shift the age feature (simulate demographic shift in production)
age_col_idx = feature_cols.index('age')
X_production[:, age_col_idx] += np.random.normal(5, 2, 1000)  # older population

# Compute PSI for each feature
feature_names = feature_cols
psi_scores = []

for i, fname in enumerate(feature_names):
    psi_val = psi(X_test[:, i], X_production[:, i])
    psi_scores.append((fname, psi_val))

psi_scores.sort(key=lambda x: x[1], reverse=True)

# Dashboard
fig, axes = plt.subplots(1, 2, figsize=(14, 6))

# PSI bar chart
names, scores = zip(*psi_scores[:15])
colors = ['red' if s > 0.2 else 'orange' if s > 0.1 else 'green' for s in scores]
axes[0].barh(range(len(names)), scores, color=colors)
axes[0].set_yticks(range(len(names)))
axes[0].set_yticklabels(names, fontsize=8)
axes[0].axvline(x=0.1, color='orange', linestyle='--', label='Warning (0.1)')
axes[0].axvline(x=0.2, color='red', linestyle='--', label='Alert (0.2)')
axes[0].set_title('Population Stability Index (PSI)\nFeature drift monitoring')
axes[0].legend()

# Prediction drift
pred_train = best_model.predict_proba(X_train)[:, 1]
pred_prod = best_model.predict_proba(X_production)[:, 1]

axes[1].hist(pred_train, bins=30, alpha=0.5, label='Training', color='blue', density=True)
axes[1].hist(pred_prod, bins=30, alpha=0.5, label='Production', color='red', density=True)
pred_psi = psi(pred_train, pred_prod)
axes[1].set_title(f'Prediction distribution drift\nPSI = {pred_psi:.3f}')
axes[1].set_xlabel('Predicted probability')
axes[1].legend()

plt.suptitle('Model Monitoring Dashboard', fontsize=14)
plt.tight_layout()
plt.show()

print("\nMonitoring summary:")
print(f"{'Feature':<20} {'PSI':>6} {'Status':>8}")
print("-" * 38)
for name, score in psi_scores[:10]:
    status = "ALERT" if score > 0.2 else "WARN" if score > 0.1 else "OK"
    print(f"{name:<20} {score:>6.3f} {status:>8}")
```

---

## Final Reflection

```
You have built a complete ML system from raw data to monitoring dashboard.

Skills exercised in this lab:
┌─────────────────────────────────────────────────────────────┐
│  EDA         → understand data before touching a model      │
│  Feature eng → inject domain knowledge                      │
│  Model comp  → AUC, F1, calibration — not just accuracy     │
│  Val/Test    → proper splits, no data snooping              │
│  Fairness    → systematically audit for bias                │
│  Drift       → PSI for ongoing production monitoring        │
└─────────────────────────────────────────────────────────────┘

Mathematical concepts from the curriculum that appeared here:
┌─────────────────────────────────────────────────────────────┐
│  Logistic regression  → [[06_CLASSICAL_ML]]                 │
│  Gradient boosting    → [[06_CLASSICAL_ML]]                 │
│  Cross-entropy loss   → [[03_PROBABILITY_AND_STATISTICS]]   │
│  Calibration          → [[03_PROBABILITY_AND_STATISTICS]]   │
│  Bias-variance        → [[05_STATISTICAL_LEARNING_THEORY]]  │
│  KL divergence (PSI)  → [[03_PROBABILITY_AND_STATISTICS]]   │
└─────────────────────────────────────────────────────────────┘
```

**Curriculum complete.** Return to [[../00_CURRICULUM]] for the full module list.
