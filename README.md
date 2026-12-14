# E-Commerce Customer Behavior Analysis Using Data Mining

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9.1-F7931E?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-3.1.1-150458?logo=pandas&logoColor=white)
![License](https://img.shields.io/badge/data%20license-CC%20BY%204.0-green)

A university **Data Mining** course project that analyses real online-shopping sessions with three complementary techniques:

| # | Technique | Method(s) | Question answered |
|---|---|---|---|
| 1 | **Supervised classification** | Logistic Regression · Random Forest · majority-class baseline | Will this session end with a purchase? |
| 2 | **Association rule mining** | Apriori (Mlxtend) | Which browsing behaviours occur together? |
| 3 | **Anomaly detection** | Isolation Forest | Which sessions look unlike the rest? |

The course requires **at least two** of the three categories; this project deliberately implements **all three**, each with its own evaluation, visualisation and honest interpretation.

---

## Table of contents

- [Overview](#overview)
- [Problem statement](#problem-statement)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Workflow](#workflow)
- [Implemented techniques](#implemented-techniques)
- [Repository structure](#repository-structure)
- [Requirements](#requirements)
- [Installation](#installation)
- [Jupyter kernel setup](#jupyter-kernel-setup)
- [Running the notebook](#running-the-notebook)
- [Cross-platform verification](#cross-platform-verification)
- [Results](#results)
- [Selected visualisations](#selected-visualisations)
- [Business insights](#business-insights)
- [Limitations](#limitations)
- [Reproducibility notes](#reproducibility-notes)
- [Documentation](#documentation)
- [References](#references)
- [Team](#team)

---

## Overview

An online shop records what every visitor does: how many product pages they open, how long they stay, how often they leave immediately, which month and which visitor type they belong to. This project asks a practical question — **can that behaviour tell us who will buy?** — and adds two further analyses that a single classifier cannot provide: which behaviours cluster together (association rules), and which sessions are genuinely unusual (anomaly detection).

Everything is implemented in **one beginner-friendly Jupyter notebook** (`notebooks/ecommerce_data_mining.ipynb`) using straightforward Python, descriptive names and explanations written for a student presentation.

## Problem statement

> Given the recorded behaviour of a completed browsing session, predict whether the session ended in a purchase; describe which behavioural patterns co-occur; and identify sessions whose behaviour is statistically extreme.

**Scope, stated honestly.** This is **retrospective session-level prediction**, not a validated real-time system. The features summarise a session that has already ended, so the project answers *"how well does recorded browsing behaviour explain purchase outcomes?"* and never claims to warn a shop mid-visit.

Leakage safeguards applied throughout, and what they do **not** cover:

* `Revenue` (the target) and `PageValues` (a purchase-derived Google Analytics metric) are excluded from all model inputs.
* Sessions are split **by group** with class stratification, and group isolation is **asserted** — 0 shared groups and 0 shared feature vectors across the holdout boundary, and the same assertion inside all five tuning folds. The holdout is created before any model is fitted.
* **All** preprocessing is fitted inside pipelines on training data only.
* Hyperparameter tuning runs on training rows only (`StratifiedGroupKFold`), never on the holdout.
* The holdout is scored once, with the configuration already chosen by cross-validation.

These close the two concrete leaks in this dataset. They do **not** eliminate every possible source of leakage: the remaining features are still aggregates of the same session that produced the label, and the holdout is a split of the same one-year sample rather than an independent external dataset. No claim is made that the experiment is leakage-free in an absolute sense.

## Objectives

1. Audit the raw dataset honestly (schema, missing values, duplicates, invalid values) and document every decision.
2. Explore the data statistically and visually, and interpret the findings in plain English.
3. Build a reproducible classification experiment with two algorithms, hyperparameter tuning and a majority-class baseline, with the leakage safeguards actually implemented and their limits stated: `Revenue` and `PageValues` excluded, stratified group-aware holdout, preprocessing fitted inside pipelines on training data only, holdout evaluated once.
4. Discover interpretable association rules from a boolean transactional view of sessions.
5. Detect anomalous sessions, explain the contamination parameter, and avoid unsupported fraud/accuracy claims.
6. Present all results with the limitations they deserve, and make the work easy for every team member to explain.

## Dataset

| Property | Value |
|---|---|
| Name | *Online Shoppers Purchasing Intention Dataset* (UCI ID **468**) |
| Source | UCI Machine Learning Repository — <https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset> |
| Local file | `data/online_shoppers_intention.csv` (1,072,063 bytes, SHA-256 `b3055ee3…f358e0d9`; **byte-identical to the official UCI download**) |
| SHA-256 | `b3055ee355f59134d851d32641183cb4a8b45def7124d2f50442a042f358e0d9` |
| Shape | **12,330 sessions × 18 columns** (17 features + `Revenue`) |
| Target | `Revenue` ∈ {`True`, `False`} |
| Class balance | 1,908 purchases (**15.47 %**) vs 10,422 non-purchases (84.53 %) |
| Missing values | **0** |
| Exact duplicate rows | 125 |
| Distinct feature-vector groups | 12,205 |
| License | **CC BY 4.0** — redistribution permitted with attribution |
| Citation | Sakar, C. & Kastro, Y. (2018). *Online Shoppers Purchasing Intention Dataset* [Dataset]. UCI Machine Learning Repository. <https://doi.org/10.24432/C5F88Q> |

### Dataset attribution and license

The data come from the UCI Machine Learning Repository and were originally published by Sakar, Polat, Katircioglu and Kastro (2019). They are redistributed here unchanged under **CC BY 4.0** for course reproducibility. Any reuse must credit the UCI repository and the original authors.

### Checksum provenance — what is and is not verified

| Question | Answer |
|---|---|
| Does UCI publish this SHA-256? | **No.** The hash is not an official UCI checksum. |
| Where does the recorded hash come from? | **Derived, then officially confirmed.** It was originally established from mirror evidence (three independent sources at immutable commits, listed below) and has since been reproduced by hashing the official UCI download. |
| Is it compared with the official UCI download? | **Yes.** The official ZIP was downloaded and compared on the owner's Windows machine: 1,072,063 bytes and SHA-256 `b3055ee3…f358e0d9` on both sides. See `data/README.md` §3.2. |

The mirror evidence below is kept as the **historical record** of how the file was identified while the official endpoint was unreachable from the implementation environment. It is no longer the current basis for the checksum — the official byte comparison is.

Mirror evidence (exact references, historical):

1. `gregkseno/revenue-analysis` @ `952db5b`, `online_shoppers_intention.csv` — Git-LFS pointer declaring `oid sha256:b3055ee3…f358e0d9`, `size 1072063`.
2. `smbrownai/shopper_intervention` @ `d9b2c3d`, `data/online_shoppers_intention.csv.dvc` — DVC record declaring `md5 cc6ec1db…b085`, `size 1072063`.
3. `thrika/Predicting-Purchasing-Intent-of-Online-Shoppers` @ `f2df3bb`, `online_shoppers_intention.csv` — plain file, 1,072,063 bytes; the committed copy is **byte-identical** to it (`cmp`).

UCI also states that each session belongs to a **different user** within a one-year period. We report that as provider metadata: the file has no customer identifier, so it cannot be re-verified, which is why the 125 repeated rows are kept and handled by grouping. Full details and the exact owner commands are in [`data/README.md`](data/README.md).

## Workflow

```mermaid
flowchart TD
    A["Raw dataset<br/>12,330 × 18<br/>SHA-256 verified"] --> B["Data quality audit<br/>missing · duplicates · invalid values"]
    B --> C["Cleaning & transformations<br/>nominal codes → text · Month ordered"]
    C --> D["Descriptive statistics<br/>& EDA (Figures 1-7)"]
    C --> E["Stratified group-aware holdout<br/>~80/20 by feature vector"]
    C --> F["Boolean session transactions<br/>32 discretised items"]
    C --> G["Numerical browsing features<br/>9 features"]

    E --> H["Preprocessing pipelines<br/>impute · one-hot · scale<br/>(fit on training only)"]
    H --> I["GridSearchCV<br/>StratifiedGroupKFold × 5<br/>metric: F1"]
    I --> J["Baseline · LR · RF<br/>default vs tuned"]
    J --> K["Held-out test evaluation<br/>accuracy · precision · recall<br/>F1 · ROC-AUC · curves"]

    F --> L["Apriori<br/>min_support 0.05 · max_len 3"]
    L --> M["Rules → filter contradictions<br/>& calendar-only rules"]
    M --> N["Rules + purchase rules<br/>support · confidence · lift"]

    G --> O["Isolation Forest<br/>contamination 0.05"]
    O --> P["Scores · labels · profiles<br/>contamination sensitivity"]

    K --> Q["Results, discussion<br/>insights & limitations"]
    N --> Q
    P --> Q
```

## Implemented techniques

**1. Supervised machine learning** (notebook Section 6)

* Logistic Regression and Random Forest, plus a majority-class `DummyClassifier` baseline.
* **Stratified group-aware holdout:** `StratifiedGroupKFold(n_splits=5, shuffle=True, random_state=42)` fold 1 is the ~20 % holdout, chosen once before any model is fitted. The notebook asserts disjoint row indices, complete row coverage, **0 shared groups**, **0 shared feature vectors**, and both classes in each part.
* `StratifiedGroupKFold` with 5 folds again — on the training part only — for tuning, with both classes verified in every fitting and validation part.
* `GridSearchCV` on training data only, **F1 of the purchase class** as the selection metric, `error_score="raise"` so a failed fit stops the run instead of becoming `NaN`.
* Class imbalance handled by the F1 objective plus `class_weight="balanced"` / `"balanced_subsample"` in the **tuned** configuration. The default-versus-tuned comparison therefore reflects class weighting *and* hyperparameter choice together.
* Default **and** tuned versions of both algorithms evaluated on the same revised holdout, with preprocessing and tuning restricted to training rows. Earlier holdout results had already been inspected in a previous revision. The tuned configuration also carries class weighting, so default-versus-tuned compares whole configurations, not hyperparameters alone (the CV table isolates the hyperparameters).
* The executed split lands on exactly 9,864 / 2,466 sessions (80.0 % / 20.0 %, purchase rates 15.47 % / 15.49 %). That exact ratio is an outcome of this dataset and seed, not a guarantee of group-aware stratification, which allocates whole groups and is only *approximately* 80/20 in general.
* Full reporting: accuracy, precision, recall, F1, ROC-AUC, average precision, confusion matrices, classification reports, ROC and precision-recall curves, cross-validation table, best hyperparameters.

**2. Association rule mining** (Section 7)

* A transaction = one browsing session (not a shopping basket); items = interpretable behaviour bands.
* 32 boolean items covering page counts, durations, bounce/exit rates, special days, weekend, visitor type and month.
* Discretisation thresholds documented with their rationale; every band family is mutually exclusive and exhaustive (asserted).
* Apriori with `min_support=0.05`, `max_len=3`, `min_threshold (confidence)=0.5`.
* Filtering removes contradictory rules, calendar-only rules, and rules below support 0.05 / confidence 0.50 / lift 1.20.
* Support, confidence and lift independently re-computed with plain pandas and matched exactly.
* Separate mining of rules whose consequent is `Purchase`.

**3. Anomaly detection** (Section 8)

* Isolation Forest on 9 numerical browsing features (`Revenue` and `PageValues` excluded).
* Anomaly scores, normal/anomalous labels, counts, feature profiles and representative sessions.
* Documented direction of the score and a contamination sensitivity analysis (1 %, 2 %, 5 %, 10 %).
* No accuracy metric and no fraud claim — there is no verified anomaly ground truth.

## Repository structure

```
Ecommerce-Data-Mining/
├── data/
│   ├── online_shoppers_intention.csv      # UCI 468 dataset, 1,072,063 bytes, SHA-256 verified
│   └── README.md                          # source, license, schema, checksum, QC profile
├── notebooks/
│   └── ecommerce_data_mining.ipynb        # the whole implementation, executed with outputs
├── results/
│   ├── figures/                           # 16 figures (PNG, 150 dpi)
│   │   ├── fig01_target_distribution.png
│   │   ├── fig02_numeric_histograms.png
│   │   ├── fig03_boxplots_numeric.png
│   │   ├── fig04_scatter_relationships.png
│   │   ├── fig05_categorical_distributions.png
│   │   ├── fig06_purchase_rate_groups.png
│   │   ├── fig07_correlation_heatmap.png
│   │   ├── fig08_gridsearch_results.png
│   │   ├── fig09_confusion_matrices.png
│   │   ├── fig10_roc_pr_curves.png
│   │   ├── fig11_model_comparison.png
│   │   ├── fig12_feature_importance.png
│   │   ├── fig13_association_rules.png
│   │   ├── fig14_anomaly_scores.png
│   │   ├── fig15_anomaly_comparison.png
│   │   └── fig16_final_metrics.png
│   ├── classification_metrics.csv
│   ├── association_rules.csv
│   ├── association_rules_behaviour_only.csv
│   ├── association_rules_with_purchase.csv
│   ├── association_rule_verification.csv
│   ├── anomaly_summary.csv
│   ├── anomaly_feature_comparison.csv
│   ├── anomaly_contamination_sensitivity.csv
│   ├── preprocessing_summary.csv
│   └── execution_summary.txt
├── docs/
│   ├── COURSE_REQUIREMENTS.md
│   ├── PROJECT_PLAN.md
│   ├── REQUIREMENTS_CHECKLIST.md
│   └── VERIFICATION_REPORT.md
├── README.md
├── requirements.txt
└── .gitignore
```

## Requirements

* **Python 3.11** (tested with 3.11.2 on Linux/CPython)
* No GPU, no cloud service, no API key, no paid dependency.
* Pinned versions (all ship pre-built wheels for Windows and Linux, so no compiler is needed):

| Package | Version | Used for |
|---|---|---|
| numpy | 2.4.6 | numerical work |
| pandas | 3.1.1 | data handling |
| scipy | 1.17.1 | dependency of scikit-learn / mlxtend |
| scikit-learn | 1.9.1 | models, pipelines, tuning, metrics |
| mlxtend | 0.25.0 | Apriori + association rules |
| matplotlib | 3.11.2 | figures |
| seaborn | 0.13.2 | statistical plots |
| jupyterlab | 4.6.6 | editing / running the notebook |
| ipykernel | 7.4.0 | Python kernel |
| nbconvert / nbclient | 7.17.2 / 0.11.0 | automated notebook execution |

The exact versions in `requirements.txt` are the ones that were installed and verified; run `pip check` after installation to confirm a consistent environment.

A complete run takes about **2 minutes** on a normal laptop CPU.

## Installation

### Linux / macOS

```bash
git clone https://github.com/Muhammed-Fathi/Ecommerce-Data-Mining.git
cd Ecommerce-Data-Mining

python3.11 -m venv .venv
source .venv/bin/activate

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip check
```

### Windows (PowerShell)

```powershell
git clone https://github.com/Muhammed-Fathi/Ecommerce-Data-Mining.git
cd Ecommerce-Data-Mining

py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip check
```

> If PowerShell blocks the activation script, run once in the same window:
> `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`
> and then activate again. Alternatively use `.\.venv\Scripts\activate.bat` from `cmd.exe`.

## Jupyter kernel setup

Register the virtual environment as a named kernel so the notebook always uses the project dependencies:

```bash
# Linux / macOS
python -m ipykernel install --user --name ecommerce-data-mining --display-name "Python 3 (ecommerce-data-mining)"
```

```powershell
# Windows PowerShell
python -m ipykernel install --user --name ecommerce-data-mining --display-name "Python 3 (ecommerce-data-mining)"
```

Then select **Python 3 (ecommerce-data-mining)** in JupyterLab (top-right kernel selector).

## Running the notebook

**Option A — interactively (JupyterLab):**

```bash
jupyter lab
```

Open `notebooks/ecommerce_data_mining.ipynb` and choose *Run → Run All Cells*. The notebook also works when started from inside `notebooks/`, because it searches upwards for the `data/` folder.

**Option B — automated full execution (command line):**

```bash
# Linux / macOS — execute in place, fails with a non-zero exit code on any cell error
jupyter nbconvert --to notebook --execute --inplace notebooks/ecommerce_data_mining.ipynb

# Windows PowerShell
jupyter nbconvert --to notebook --execute --inplace notebooks\ecommerce_data_mining.ipynb
```

**Option C — execute into a separate copy** (keeps the committed notebook untouched):

```bash
jupyter nbconvert --to notebook --execute notebooks/ecommerce_data_mining.ipynb \
  --output ecommerce_data_mining_executed.ipynb
```

Every cell is deterministic: the random seed is fixed at **42**, and the notebook verifies the dataset SHA-256 before doing anything else.

## Cross-platform verification

The project was verified twice, independently, on two operating systems, from a **clean virtual environment built from `requirements.txt`** each time.

| | Linux (implementation) | Windows 10 (project owner) |
|---|---|---|
| Python | 3.11.2 | 3.11.9 |
| Git | sandbox git | 2.50.0.windows.2 |
| Repository identity | `fb5eb97` | `fb5eb975bcfd8a57b3c3d48bb88436d05467d4a0` |
| Dataset SHA-256 | `b3055ee3…f358e0d9` | same |
| Official UCI comparison | not possible (host unreachable) | **PASS** — same 1,072,063 bytes and SHA-256 |
| `pip check` | No broken requirements found | `No broken requirements found.` |
| Full notebook execution | exit 0, 62/62 code cells, 0 error outputs | exit 0, 62/62 code cells, 0 error outputs |
| Classification metrics | `results/classification_metrics.csv` | **`METRICS_MATCH=PASS`** (`atol = 1e-6`, `rtol = 0`) |
| Other eight result tables | committed copies | **nine individual `*.csv: PASS`** lines, then `RESULT_TABLES_MATCH=PASS` |
| Notebook source after execution | unchanged | unchanged |
| Final dataset check | unchanged | unchanged |
| Validator exit behaviour | exit 0 | exit 0 — a mismatch raises `SystemExit("…")`, printing to stderr and returning **1**, which `Check-Exit` turns into an abort |

The Windows comparison is a **computed** check, not a summary line: the validator printed the regenerated classification table, all nine per-table `PASS` results and `METRICS_MATCH=PASS`, then exited 0. Its fail-fast is `raise SystemExit("Numerical or table differences require independent review")`, and a string-valued `SystemExit` returns process exit code **1** (verified with an isolated probe), so a mismatch could not have been mistaken for a pass.

Windows regeneration reproduced the committed artefacts: **109 cells** (62 code, 47 markdown), execution counts 1–62, **zero error outputs**, **16 figures** and **9 CSV tables**, all non-empty. Key figures matched on both platforms: 12,330 sessions, 18 raw columns, 9,864 training / 2,466 holdout sessions, 0 shared groups, seed 42, tuned Logistic Regression F1 **0.379856**, tuned Random Forest F1 **0.425703** and ROC-AUC **0.773784**, 906 frequent itemsets, 1,688 generated rules, 481 retained rules, 66 purchase-consequent rules and 617 flagged anomalies.

Two scope notes, stated deliberately:

* **Figures were checked for regeneration, not pixels.** The 16 PNGs were verified to exist, keep the same filenames and be non-empty on Windows. They are **not** claimed to be byte-identical or visually identical across platforms, because matplotlib output legitimately differs between renderers.
* **The Windows run was not warning-free.** It emitted a ZeroMQ/Proactor event-loop warning, a Jupyter kernel TCP encryption warning and three Joblib/Loky `resource_tracker` tracebacks about temporary memmapping folders, while every check above still passed. These are documented, assessed and **not** suppressed in [`docs/VERIFICATION_REPORT.md`](docs/VERIFICATION_REPORT.md) §8c. Warning causation, kernel bind address and exposure scope are **not** claimed beyond what the console shows.
* **The evidence was executed by the owner, read by the author.** The Windows run and its complete console output are the owner's; the implementation author inspected the full transcript and reconciled every marker and value in it, and did not run Windows directly.

A standalone PowerShell `finally` block in the owner's console also failed after validation had completed. That is a defect in the *verification shell*, not in the notebook execution: it happened after the final `PASS` lines were printed.

## Results

> All numbers below are produced by executing the notebook; the same values are stored in `results/classification_metrics.csv`, `results/association_rules*.csv`, `results/anomaly_summary.csv` and `results/execution_summary.txt`.

### 1. Classification — holdout (2,466 sessions = 20.0 %, 15.49 % buyers; never used for fitting or tuning)

| Model | Accuracy | Precision (purchase) | Recall (purchase) | **F1 (purchase)** | ROC-AUC | Avg. precision |
|---|---|---|---|---|---|---|
| Baseline (majority class) | 0.8451 | 0.0000 | 0.0000 | 0.0000 | – | – |
| Logistic Regression (default) | 0.8455 | 0.5238 | 0.0288 | 0.0546 | 0.7388 | 0.3228 |
| **Logistic Regression (tuned)** | 0.6504 | 0.2619 | 0.6911 | **0.3799** | 0.7404 | 0.3233 |
| Random Forest (default) | 0.8487 | 0.5714 | 0.0942 | 0.1618 | 0.7599 | 0.3673 |
| **Random Forest (tuned)** | 0.7680 | 0.3453 | 0.5550 | **0.4257** | **0.7738** | 0.3830 |

**Cross-validation (training data only, `StratifiedGroupKFold`, 5 folds, metric = F1):**

| Model | Best hyperparameters | Mean CV F1 | Std | Mean training F1 |
|---|---|---|---|---|
| Logistic Regression | `C = 0.1` | 0.3965 | 0.0100 | 0.4026 |
| **Random Forest** | `max_depth = 16`, `min_samples_leaf = 5`, `n_estimators = 300` | **0.4242** | 0.0102 | 0.6843 |

**Preferred model: Random Forest (tuned)** — selected from cross-validation only, and it also has the higher F1 and ROC-AUC on the revised holdout (F1 0.4257 vs 0.3799, ROC-AUC 0.774 vs 0.740).

Key observations:

* The **default** models look accurate (≈ 85 %) only because they almost never predict a purchase (recall 0.03–0.09). Their accuracy barely beats the majority-class baseline — exactly the trap this project avoids.
* **Tuning changed the precision/recall balance far more than the ranking**: ROC-AUC moves only slightly while F1 multiplies by 2.6 (Random Forest) to 7.0 (Logistic Regression). The cause is the tuned configuration itself — class weighting plus the selected hyperparameters — not an explicit decision-threshold optimisation: no probability cut-off was tuned or searched, and every model is scored at the default 0.5 cut-off.
* The fully grown Random Forest reaches training F1 = 1.000 but validation F1 = 0.117 — a textbook over-fitting demonstration.
* `ExitRates` is the most important feature in **both** models, followed by product-page duration and product-page counts.
* The holdout is a stratified split of the **same one-year dataset**, not an independent external validation set.

### 2. Association rule mining

| Step | Count |
|---|---|
| Boolean items built from sessions | 32 |
| Frequent itemsets (`min_support = 0.05`, `max_len = 3`) | **906** (678 of size 3, 203 of size 2, 25 single items) |
| Rules generated (`confidence ≥ 0.5`) | 1,688 |
| Rules kept after filtering (support ≥ 0.05, confidence ≥ 0.5, lift ≥ 1.2, no contradictions, no calendar-only rules) | **481** |
| Behaviour-only rules (no calendar/segment item) | **197** |
| Rules with `Purchase` as the consequent | **66** (mined separately: `min_support = 0.02`, `confidence ≥ 0.20`, ranked by lift, no lift cut-off) |

Two threshold sets are used on purpose: the behavioural rules need support ≥ 0.05 because they describe the whole shop, while purchase rules need a lower support floor (0.02) because buyers are only 15.5 % of sessions — a 5 % floor would hide nearly all of them.

Representative rules (support, confidence, lift — recomputed independently in the notebook with a **fail-fast assertion** at `atol = 1e-12`):

| Rule | Support | Confidence | Lift |
|---|---|---|---|
| `{BounceRate_High, ProductPages_Low} → {ExitRate_High}` | 0.1234 | 0.8890 | 3.4821 |
| `{AdminPages_None, BounceRate_High} → {ExitRate_High}` | 0.1440 | 0.8534 | 3.3424 |
| `{ProductPages_High} → {ProductTime_Long}` | 0.1729 | 0.5458 | 2.7673 |
| `{AdminPages_Many, Month_Nov} → {Purchase}` | 0.0225 | 0.4017 | 2.5961 |
| `{Month_Nov, ProductTime_Long} → {Purchase}` | 0.0305 | 0.3992 | 2.5794 |
| `{AdminPages_Many, ProductTime_Long} → {Purchase}` | 0.0239 | 0.2932 | 1.8950 |

### 3. Anomaly detection

| Metric | Value |
|---|---|
| Algorithm | Isolation Forest, 300 trees, `contamination = 0.05` |
| Sessions flagged anomalous | **617 (5.00 %)** |
| Mean anomaly score — normal vs anomalous | +0.1513 vs −0.0501 |
| Purchase rate — normal vs anomalous | 15.27 % vs **19.45 %** |
| Profile of flagged sessions | 111 vs 28 product pages, 4,640 s vs 1,013 s, 34.5 % vs 8.9 % near a special day |

Contamination sensitivity (the flag count follows the setting almost exactly, which is why the proportion is a **design choice**, not a finding):

| `contamination` | Sessions flagged | Share of data | Purchase rate among flagged |
|---|---|---|---|
| 0.01 | 124 | 1.01 % | 28.23 % |
| 0.02 | 247 | 2.00 % | 23.08 % |
| 0.05 | 617 | 5.00 % | 19.45 % |
| 0.10 | 1,233 | 10.00 % | 17.03 % |

The tighter the setting, the more "hyper-engaged" the flagged group: at 1 % contamination 28.2 % of flagged sessions buy, versus 15.5 % overall.

The flagged sessions are **not** "bad traffic": they are mostly hyper-engaged, long, multi-page visits that convert slightly *above* average. **No accuracy is reported** because the dataset contains no verified anomaly labels, and no fraud claim is made anywhere.

## Selected visualisations

| | |
|---|---|
| ![Target distribution](results/figures/fig01_target_distribution.png) | ![Purchase rate by group](results/figures/fig06_purchase_rate_groups.png) |
| **Figure 1** — imbalanced target (15.5 % purchases) | **Figure 6** — conversion by month and visitor type |
| ![Correlation heatmap](results/figures/fig07_correlation_heatmap.png) | ![Model comparison](results/figures/fig11_model_comparison.png) |
| **Figure 7** — correlations; `PageValues` (r = 0.49) is the leakage risk | **Figure 11** — test-set comparison of the four models |
| ![ROC and PR curves](results/figures/fig10_roc_pr_curves.png) | ![Association rules](results/figures/fig13_association_rules.png) |
| **Figure 10** — ROC (AUC 0.739–0.774) and precision-recall curves | **Figure 13** — support/confidence/lift and top behavioural rules |
| ![Anomaly scores](results/figures/fig14_anomaly_scores.png) | ![Feature importance](results/figures/fig12_feature_importance.png) |
| **Figure 14** — Isolation Forest scores vs the 0 threshold | **Figure 12** — what drives the tuned models |

## Business insights

1. **Deep product browsing is the strongest behavioural purchase signal** — product-page counts and duration dominate both models and the behaviour-only rules (`{ProductPages_High} → {ProductTime_Long}`, lift 2.77).
2. **Exit rate is the single most important feature in both models.** High exit rates push a session towards "no purchase"; the fast-abandon pattern (`{BounceRate_High, ProductPages_Low} → {ExitRate_High}`, lift 3.48, 12.3 % of all sessions) is a concrete target for landing-page improvement.
3. **Seasonality is strong.** November converts at 25.4 % and October at 21.0 %, against a 15.5 % average, while February (1.6 %) and May (10.9 %) lag — and purchase-associated rules involving November reach lifts of 2.4–2.6.
4. **New visitors convert better than returning ones** in this shop (24.9 % vs 13.9 %), a counter-intuitive result worth a discussion slide.
5. **Use model outputs as exploratory signals, not individual decisions.** The tuned Random Forest catches about 56 % of buyers while roughly two thirds of its "will buy" predictions are wrong; useful for prioritising campaigns, not for promising individual outcomes.
6. **"Unusual" is not "bad".** The 5 % anomaly list is dominated by hyper-engaged sessions near special days, while the wasteful single-page exits are too common to be anomalies.

## Limitations

1. **Retrospective, not real-time.** Features summarise finished sessions; no claim of live purchase prediction.
2. **`PageValues` excluded** as a leakage precaution. This removes the most predictive feature, so the reported F1 (0.38–0.43) is a *behaviour-only* result and lower than results in write-ups that keep `PageValues`.
3. **Not completely leakage-free.** Grouping and `PageValues` removal close the two obvious leaks, but the remaining features are still aggregates of the same session that produced the label.
4. **No customer identifier.** UCI states the sessions belong to different users, but the file cannot confirm it, so the 125 exact duplicates are kept (grouping prevents cross-split leakage only) and they still influence descriptive statistics and model fitting.
5. **Not an external validation set.** The holdout is a stratified, group-aware split of the same one-year sample.
6. **Single-seed models.** The Random Forest uses one fixed seed; multi-seed averaging would shift F1 by a few thousandths, not the conclusions.
7. **Single shop, one year** (Feb–Dec). Month and visitor-type findings are descriptive for this shop only.
8. **Discretisation is a modelling choice** — different Apriori bands would yield different rule lists.
9. **Correlated inputs** (`BounceRates`/`ExitRates` r = 0.91; page counts vs durations r = 0.86) make individual coefficients unstable and produce partly redundant rules.
10. **No anomaly ground truth**, so no anomaly accuracy, precision or recall is reported.
11. **Observational data** — no causal claims; a rule's lift is co-occurrence, not effect.
12. **Lean hyperparameter grids** to keep runtime around two minutes on a normal CPU.
13. **Modest absolute performance** (ROC-AUC ≈ 0.77): the model ranks sessions usefully but cannot identify individual buyers precisely.

## Reproducibility notes

* Fixed random seed **42** for the split, cross-validation, models and Isolation Forest.
* Dataset integrity asserted by **SHA-256** in the notebook's first section, and independently confirmed against the **official UCI download** (identical bytes and hash). `.gitattributes` keeps the CSV free of line-ending conversion.
* All preprocessing lives inside scikit-learn pipelines fitted on training data only.
* Relative, portable paths; the notebook locates the repository root automatically.
* No downloads at run time, no GPU, no API keys, no hidden state; re-running gives identical results.
* The verified environment and its exact outputs are recorded in [`docs/VERIFICATION_REPORT.md`](docs/VERIFICATION_REPORT.md).

## Documentation

| File | Purpose |
|---|---|
| [`docs/COURSE_REQUIREMENTS.md`](docs/COURSE_REQUIREMENTS.md) | Transcription of the course PDF, checked against the original |
| [`docs/PROJECT_PLAN.md`](docs/PROJECT_PLAN.md) | Planning baseline that this implementation follows |
| [`docs/REQUIREMENTS_CHECKLIST.md`](docs/REQUIREMENTS_CHECKLIST.md) | Requirement-by-requirement evidence table |
| [`docs/VERIFICATION_REPORT.md`](docs/VERIFICATION_REPORT.md) | Commands, versions, exit codes and verification evidence |
| [`data/README.md`](data/README.md) | Dataset source, license, schema, checksum |

## References

1. UCI Machine Learning Repository — *Online Shoppers Purchasing Intention Dataset*, ID 468, 2018. <https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset> (CC BY 4.0)
2. Sakar, C.O., Polat, S.O., Katircioglu, M., Kastro, Y. (2019). *Real-time prediction of online shoppers' purchasing intention using multilayer perceptron and LSTM recurrent neural networks.* Neural Computing and Applications. <https://doi.org/10.1007/s00521-018-3523-0>
3. Pedregosa, F. et al. (2011). *Scikit-learn: Machine Learning in Python.* JMLR 12: 2825–2830. <https://scikit-learn.org>
4. Raschka, S. (2018). *MLxtend: Providing machine learning and data science utilities and extensions to Python's scientific computing stack.* JOSS 3(24): 638. <http://rasbt.github.io/mlxtend/>
5. Liu, F.T., Ting, K.M., Zhou, Z.-H. (2008). *Isolation Forest.* IEEE ICDM.
6. Agrawal, R., Srikant, R. (1994). *Fast Algorithms for Mining Association Rules.* VLDB.
7. Hunter, J.D. (2007). *Matplotlib: A 2D Graphics Environment.* Computing in Science & Engineering 9(3): 90–95.
8. Waskom, M. (2021). *seaborn: statistical data visualization.* JOSS 6(60): 3021.

## Team

| Member | Full name | Student ID |
|---|---|---|
| 1 | Muhammed Fathi Kamal Ahmed | 42310346 |
| 2 | Mahmoud Sherif | 42310368 |
