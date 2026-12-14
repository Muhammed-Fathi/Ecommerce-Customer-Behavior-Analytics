# Requirements acceptance checklist

Requirement-by-requirement compliance matrix for the course project, plus the engineering gates and review history.

**Status legend:** **PASS** = implemented and evidenced by an executed notebook output or committed artefact. **PARTIAL** = implemented with a scope limit the course text does not settle, or evidence the author cannot verify alone. **MISSING** = not implemented. **Owner** = cannot be completed by the implementation engineer (team/course-policy matters).

## 1. Source of truth for this matrix

The matrix below was built by reading the **original course PDF** (`Data Mining project.pdf`, 1 page, "COURSE PROJECT / Data Mining", Eng. Aya Mohamed, 20 marks), not only the transcription in [`COURSE_REQUIREMENTS.md`](COURSE_REQUIREMENTS.md).

**Access note.** The PDF is a single graphics-heavy page. Its text layer was extracted programmatically and the requirement clauses were confirmed verbatim, so the audit below is based on the PDF itself; however, the PDF's visual layout (icons, grouping of the A/B/C technique cards) cannot be fully reproduced from a text layer, and the file was **not** re-read visually. No requirement in this matrix was inferred from anything other than the extracted clauses. The transcription in `COURSE_REQUIREMENTS.md` agrees with the PDF; **no discrepancy was found** in this pass either.

**Status legend**

* **PASS** — implemented, and evidenced by an executed notebook output or a committed artefact.
* **PARTIAL** — implemented, but with a scope limit the course text does not settle, or with evidence the author cannot verify alone.
* **MISSING** — not implemented.
* **Owner** — cannot be completed or confirmed by the implementation engineer (team information, course-policy declarations).

### 1a. What is a PDF requirement, and what is not

The PDF is short and does not cover everything this repository documents. To keep the matrix honest, its rows are separated into four kinds, and only the first is a **course requirement**:

| Kind | What it means | Examples in this repository |
|---|---|---|
| **Explicit PDF requirement** | Stated in the PDF text | Real-world dataset; Python; ≥ 2 of 3 technique families; ≥ 2 classifiers; train/test split; Grid Search and/or Randomized Search; support/confidence/lift; ≥ 1 anomaly algorithm; five named chart types; results/discussion; ≤ 6 students; plagiarism prohibition |
| **Derived engineering quality check** | Not in the PDF; adopted by this project to raise quality, and reported as such | Group-aware split with 0 shared feature vectors; `PageValues` and `Revenue` excluded; leakage assertions; `atol = 1e-12` rule re-computation; `error_score="raise"`; SHA-256 dataset pinning; cross-platform reproducibility |
| **Optional reviewer recommendation** | Suggested during review; not required by the course | A warning-free verification transcript; capturing stderr separately; a `JOBLIB_TEMP_FOLDER` pin in the harness |
| **Owner / team responsibility** | Cannot be discharged by the implementation author | Team names, IDs and contributions; originality confirmation; any course-policy declaration |

Two precision points, because overstating them would be a false compliance claim:

* **Technique count.** The PDF requires **at least two** of the three families. This project implements **all three**. "All three" is an *exceedance*, not a requirement, and is not scored as extra compliance.
* **AI-assistance declarations.** The PDF forbids plagiarism and copying other teams' work. It **does not** mandate a signed AI-use declaration. Where this repository mentions one, it is labelled an *additional precaution subject to course policy* — never a verbatim requirement.

## 2. Requirement-by-requirement compliance matrix

### 2.1 Project overview and team

| ID | Exact requirement (PDF) | Implementation location | Supporting evidence | Status | Remaining owner action |
|---|---|---|---|---|---|
| C01 | "Students are required to implement a practical Data Mining project using a real-world dataset, applying the techniques covered throughout the course." | `data/online_shoppers_intention.csv`; whole notebook | UCI ID 468, 12,330 real sessions (not synthetic), SHA-256 `b3055ee3…f358e0d9`, byte-identical to the official UCI download; all three taught technique families implemented | **PASS** | — |
| C02 | "Each team must consist of a maximum of 6 students." | `README.md` → Team | **Two** members listed with owner-supplied names and IDs (42310346, 42310368); 2 ≤ 6, so the cap is satisfied. The four unused placeholder rows were removed | **PASS** | — |
| C03 | "All team members must participate and understand the project." | `README.md` → Team | Membership is known, but participation cannot be evidenced from a repository | **Owner** | Team confirms participation and walk-through readiness per section |
| C04 | "All team members must participate…" (attribution of contribution) | `README.md` → Team | **Deliberately absent** — no roles or contributions are invented; the table records names and IDs only | **Owner** | Team writes each member's contribution itself |
| C05 | "Plagiarism or copying other teams’ work is not allowed." | `docs/COURSE_REQUIREMENTS.md` → Important notes; dataset attribution in `README.md` | Dataset attribution recorded; originality and compliance are not independently established by technical tests | **PARTIAL** | Team responsibility under applicable course rules |
| C06 | "Python must be used for implementation." | Whole notebook | 62 code cells, 100 % Python 3.11; no R/other-language code | **PASS** | — |
| C07 | "Projects must demonstrate practical application of the covered techniques." | §6–§9; README Business insights | Techniques applied to a business question (predict purchase intent, find behaviour co-occurrence, flag unusual sessions) with six evidence-linked insights | **PASS** | — |

### 2.2 Requirement 1 — Data Preprocessing & Exploratory Data Analysis

| ID | Exact requirement (PDF) | Implementation location | Supporting evidence | Status | Remaining owner action |
|---|---|---|---|---|---|
| P01 | "Handle missing values" | §3.2 (audit), §6.3 (imputation inside pipelines) | Executed audit: 0 missing cells in 12,330 × 18; no value imputed in the raw data; defensive median / most-frequent imputers live inside the `Pipeline` so they can only learn from training rows | **PASS** | — |
| P02 | "Handle… duplicate records" | §3.3, §6.2 | 125 exact duplicate rows vs **12,205 distinct feature-vector groups**; 0 groups with conflicting labels; policy = keep rows, split by group; 0 shared groups / 0 shared feature vectors between train and holdout (asserted) | **PASS** | — |
| P03 | "Perform data cleaning and necessary transformations" | §3.4–§3.6 | Integer codes → named categories, `Month` → ordered categorical, booleans normalised; 11 invalid-value checks; before/after table in `results/preprocessing_summary.csv`; preprocessing confined to `Pipeline`/`ColumnTransformer` | **PASS** | — |
| P04 | "Explore the dataset using statistical analysis" | §4, §5 | `describe()` with median, skew, missing counts; class-balance table; per-class group medians; correlation matrix | **PASS** | — |
| P05 | "Create appropriate data visualizations, such as histograms" | §5.2 | Figure 2 `fig02_numeric_histograms.png` | **PASS** | — |
| P06 | "…box plots" | §5.3 | Figure 3 `fig03_boxplots_numeric.png` | **PASS** | — |
| P07 | "…scatter plots" | §5.4 | Figure 4 `fig04_scatter_relationships.png` | **PASS** | — |
| P08 | "…bar charts" | §5.5–§5.6 | Figures 5–6 `fig05_categorical_distributions.png`, `fig06_purchase_rate_groups.png` | **PASS** | — |
| P09 | "…correlation heatmaps" | §5.7 | Figure 7 `fig07_correlation_heatmap.png` | **PASS** | — |
| P10 | "…and other relevant plots to identify patterns, distributions, and relationships between features" | §5–§8 | Target-distribution plot (Figure 1), grid-search curve (8), confusion matrices (9), ROC/PR curves (10), model comparison (11), feature importance (12), rule scatter (13), anomaly scores (14), anomaly comparison (15), final metrics (16) | **PASS** | — |
| P11 | Visualisations must be readable: "$titles, labels, legends" (implied by "appropriate") | All figure cells | Every figure sets a title, axis labels, units and a legend where more than one series is drawn; figures saved to `results/figures/` | **PASS** | — |

### 2.3 Requirement 2 — Data Mining Techniques ("at least TWO")

| ID | Exact requirement (PDF) | Implementation location | Supporting evidence | Status | Remaining owner action |
|---|---|---|---|---|---|
| T00 | "Students must implement at least TWO of the following: A. Supervised Machine Learning, B. Association Rule Mining, C. Anomaly Detection" | §6, §7, §8 | **All three** implemented and executed | **PASS** (exceeds the minimum) | — |

#### A. Supervised Machine Learning

| ID | Exact requirement (PDF) | Implementation location | Supporting evidence | Status | Remaining owner action |
|---|---|---|---|---|---|
| A01 | "Apply at least two classification algorithms." | §6.3–§6.8 | Logistic Regression + Random Forest, plus a majority-class baseline for reference | **PASS** | — |
| A02 | "Split the dataset into training and testing sets." | §6.2 | Stratified group-aware holdout: 9,864 / 2,466 sessions (80.0 / 20.0 %), rates 15.47 % / 15.49 %; disjoint indices, full coverage, 0 shared groups, both classes asserted in each part | **PASS** | — |
| A03 | "Apply Hyperparameter Tuning using Grid Search and/or Randomized Search." | §6.4–§6.5 | `GridSearchCV` (Grid Search) for both algorithms on training rows only, `StratifiedGroupKFold(5)`, `scoring="f1"`, `error_score="raise"`, 4 + 6 candidates; best params recorded | **PASS** | — |
| A04 | "Evaluate and compare model performance using appropriate metrics." | §6.7–§6.8 | Accuracy, precision, recall, F1, ROC-AUC, average precision; confusion matrices; per-class classification reports; ROC and PR curves; comparison table + Figure 11; `results/classification_metrics.csv` | **PASS** | — |
| A05 | Implied: tuning must not leak the test set | §6.4–§6.5 | CV runs on training rows only; holdout scored once; preprocessing fitted inside pipelines | **PASS** | — |

#### B. Association Rule Mining

| ID | Exact requirement (PDF) | Implementation location | Supporting evidence | Status | Remaining owner action |
|---|---|---|---|---|---|
| B01 | "Apply Apriori or FP-Growth." | §7.3 | **Apriori** via Mlxtend on 32 boolean **session** items (`min_support = 0.05`, `max_len = 3`; purchase view `min_support = 0.02`) | **PASS** | — |
| B02 | "Generate frequent itemsets and association rules." | §7.3–§7.4 | **906** frequent itemsets (25 × 1, 203 × 2, 678 × 3) → **1,688** rules → **481** retained (197 behaviour-only, 66 purchase-consequent, 0 contradictory) | **PASS** | — |
| B03 | "Evaluate rules using Support, Confidence, and Lift." | §7.4–§7.5 | All three reported for every rule and used in filtering; independently re-computed with plain pandas, fail-fast assertions at `atol = 1e-12` on unrounded values; `results/association_rule_verification.csv` → `all_match = True` | **PASS** | — |
| B04 | "Visualize the discovered patterns and association rules where appropriate." | §7.6 | Figure 13 `fig13_association_rules.png` — support vs confidence coloured by lift, plus top-10 behavioural rules | **PASS** | — |
| B05 | Implied: transactions are the right unit | §7.2 | One transaction = one browsing **session** (not a shopping basket), stated explicitly with the consequence for interpretation | **PASS** | — |

#### C. Anomaly Detection

| ID | Exact requirement (PDF) | Implementation location | Supporting evidence | Status | Remaining owner action |
|---|---|---|---|---|---|
| N01 | "Apply at least one anomaly detection algorithm." | §8.2 | **Isolation Forest** (300 trees, `contamination = 0.05`) on 9 numeric browsing features, with `Revenue` and `PageValues` excluded | **PASS** | — |
| N02 | "Identify and analyze unusual data points or patterns." | §8.2–§8.4 | **617** flagged sessions (5.00 %); score direction verified (mean +0.1513 normal vs −0.0501 anomalous); feature profile table; representative sessions; contamination sensitivity (0.01 → 28.23 % purchase rate, 0.10 → 17.03 %) | **PASS** | — |
| N03 | "Visualize the detected anomalies and distinguish them from normal observations." | §8.3 | Figure 14 `fig14_anomaly_scores.png` (scores vs session length + score distribution with threshold) and Figure 15 `fig15_anomaly_comparison.png` (box plots, Normal vs Anomalous) | **PASS** | — |
| N04 | Implied: no ground truth, so no accuracy claim | §8.5, Limitations | No accuracy/precision/recall for anomalies anywhere; no fraud interpretation | **PASS** | — |

### 2.4 Requirement 3 — Results and Evaluation

| ID | Exact requirement (PDF) | Implementation location | Supporting evidence | Status | Remaining owner action |
|---|---|---|---|---|---|
| E01 | "Present and interpret the obtained results." | §9; README Results | Interpretation paragraph after every figure; results tables in README; `results/execution_summary.txt` | **PASS** | — |
| E02 | "Compare algorithms or techniques where applicable." | §6.8, §9.1 | Default vs tuned for both algorithms; cross-algorithm comparison (Figure 11); explicit statement that the three techniques answer different questions and their metrics are **not** comparable across techniques | **PASS** | — |
| E03 | "Discuss findings and conclusions." | §9.2–§9.5 | Findings, business insights, 13 documented limitations, conclusion | **PASS** | — |

## 3. Counts

36 requirement rows were audited (C = overview/team/policy, P = preprocessing & EDA, T = technique selection, A = supervised learning, B = association rules, N = anomaly detection, E = results/evaluation).

| Status | Count | Rows |
|---|---|---|
| **PASS** | 33 | all technical rows; plus C01, C02 (2 members ≤ 6), C06, C07 |
| **PARTIAL** | 1 | C05 (originality confirmation is the team's statement, not recorded as confirmed) |
| **MISSING** | 0 | — |
| **Owner** | 2 | C03 (participation), C04 (attribution of contribution) |

**Honest summary.** Every **technical** requirement in the course PDF — preprocessing, EDA and all five named chart types, two classifiers, train/test split, grid search, evaluation metrics, Apriori with itemsets/rules/support/confidence/lift/visualisation, anomaly detection with identification and visualisation, and results/evaluation/discussion — is **PASS**, each backed by an executed notebook output or a committed artefact. The team cap is also **PASS**: two members, names and IDs supplied by the owner. **No requirement is MISSING.** What remains is not technical and not the author's to assert: C03 participation, C04 individual contributions and C05 originality confirmation are the team's own statements.

Counts were produced by parsing the matrix programmatically rather than by hand, so they cannot drift from the table above.

## Engineering gates

| Gate | Evidence | Status |
|---|---|---|
| Dataset bytes preserved across operating systems | `.gitattributes` contains `data/online_shoppers_intention.csv -text`; file is 1,072,063 bytes with SHA-256 `b3055ee3…f358e0d9`, unchanged | **Done** — DM-03 |
| Raw data checksum recorded and independently corroborated | SHA-256 `b3055ee355f59134d851d32641183cb4a8b45def7124d2f50442a042f358e0d9`, 1,072,063 bytes; corroborated by three immutable mirror references (LFS pointer, DVC record, byte-identical plain file); **not an official UCI checksum** and labelled as mirror-derived in the notebook, `data/README.md` and `README.md` | **Done** — DM-02 |
| Official UCI license and citation recorded | CC BY 4.0 and Sakar & Kastro (2018), DOI `10.24432/C5F88Q` in `data/README.md`, `README.md` and the notebook | **Done** — DM-02 |
| Official UCI download cross-checked by the owner | **Closed.** The owner downloaded the official ZIP from `archive.ics.uci.edu/static/public/468/…` and compared: **1,072,063 bytes and SHA-256 `b3055ee3…f358e0d9` on both sides** (`UCI_OFFICIAL_COMPARISON=PASS`). Mirror evidence retained as history in `data/README.md` §3.1 | **Done** — `data/README.md` §3.2 |
| Leakage controls; holdout untouched; group isolation | `Revenue` and `PageValues` excluded; stratified holdout chosen before fitting with 0 shared groups / 0 shared feature vectors asserted; preprocessing fitted inside pipelines on training data only; tuning used training data only; holdout evaluated once. The notebook states explicitly that the experiment is **not** completely leakage-free and that the holdout is **not** an external validation set | **Done** — §6.1–§6.7 |
| Clean Python 3.11 environment with pinned dependencies and `pip check` | `requirements.txt` (14 pinned packages), `pip check` output recorded in `docs/VERIFICATION_REPORT.md` | **Done** — see verification report |
| Full fresh-kernel notebook run with outputs and figures verified | `jupyter nbconvert --to notebook --execute --inplace` → exit code 0, 62/62 code cells executed, 0 error outputs, 16 figures + 9 result tables + execution summary written | **Done** — see verification report |
| README setup instructions valid; Windows instructions provided and `.venv` excluded | `.gitignore` excludes `.venv/`, `venv/`, `.ipynb_checkpoints/`, OS files; README has PowerShell activation, kernel setup, execution commands matching the real structure — and the owner's Windows run executed exactly this workflow successfully | **Done** |
| Owner runs the notebook in a clean Windows venv at the reviewed commit | **Closed.** Windows 10, Python 3.11.9, Git 2.50.0.windows.2, fresh venv, `pip check` clean, at reviewed SHA `fb5eb97`: repository identity PASS, notebook execution PASS, source preservation PASS, output structure PASS, metrics PASS, all nine result tables PASS, final dataset PASS. Warnings documented and not suppressed | **Done** — see verification report §8c |
| Independent reviewer inspects the exact draft PR head | Draft PR opened; review not performed by the author | **Independent reviewer** |
| Owner approves merge after local run and course/team compliance | — | **Owner** |

## Independent review round 1 — findings closed in this revision

| Finding | Resolution | Evidence |
|---|---|---|
| DM-01 holdout not stratified | Replaced the grouped-but-unstratified split with `StratifiedGroupKFold(5)` fold 1; asserts disjoint indices, full coverage, 0 shared groups, both classes; revision note documents that earlier holdout results had been seen | notebook §6.2, executed `split_report` |
| DM-02 provenance overstated | Hash now labelled **mirror-derived** everywhere; three immutable mirror references listed with exact repositories, paths and commits; official citation and DOI added; direct UCI comparison kept open | `data/README.md` §3, notebook §2, `README.md` |
| DM-03 line-ending protection | Added `.gitattributes` with `data/online_shoppers_intention.csv -text`; bytes and SHA-256 unchanged | `.gitattributes`, checksum re-check |
| DM-04 weak verification | Fail-fast assertions at `atol = 1e-12` on unrounded rule values; `error_score="raise"`; metric-vs-confusion-matrix assertions for all five models | notebook §6.7, §7.5 |
| DM-05 documentation accuracy | Separate rule thresholds documented; EDA figure count corrected; duplicate-table label corrected; duplicate influence explained; UCI "different user" design noted with identifier caveat; no absolute leakage-free claim; class-weighting scope explained; execution summary column count clarified | notebook, `README.md`, `data/README.md`, this file |

## Reviewer follow-up on revision 1 — documentation pass

| Review item | Resolution | Evidence |
|---|---|---|
| 1. §6.6 claimed class weights were equal | §6.6 now states that the tuned configuration carries class weighting *and* the selected hyperparameters, and that the comparison is not a pure hyperparameter ablation; the CV table is named as the place where hyperparameters are isolated | notebook §6.3, §6.5, §6.6 |
| 2. "split is not exactly 80/20" was wrong | The executed split is 9,864 / 2,466 = exactly 80.0 / 20.0. Text now reports that outcome and explains that group-aware stratification only *approximates* the ratio in general, because whole groups are allocated | notebook §6.2, README results §1 |
| 3. README Objectives claimed "leak-free" | Replaced with the implemented safeguards plus an explicit statement of what they do not cover | `README.md` Overview/Objectives |
| 4. "official, unmodified" / "exactly as published" | Qualified as **mirror-verified pending the direct UCI comparison**, plus a documented report-and-review procedure if the hashes disagree (no silent replacement) | `data/README.md` §1, §3.3, `README.md` |
| 5. PR description outdated | PR description updated for revision 1 | PR #2 description |
| 6. Other contradictions | Earlier-holdout exposure reworded to avoid implying a blind first look; class weighting vs hyperparameter selection linked in §6.6 and §9.2; "test set" renamed to holdout consistently in the notebook and README | notebook §6.2, §6.6, §6.7, §9.2; `README.md` |
| 7. Mergeability | `mergeable = MERGEABLE`, `mergeStateStatus = CLEAN`, draft, not merged | §4 of the verification report |

Only markdown and documentation files changed in this pass; all 62 code cells and every saved output are byte-identical to the reviewed HEAD (fingerprint recorded in `docs/VERIFICATION_REPORT.md`).

> **Status note.** The history tables above describe what each review round *did*. Their "mirror-verified, official comparison pending" wording records the state at that time and is **no longer the current status**: the official UCI download has since been compared and is byte-identical (§2.1 gate table, `data/README.md` §3.2).

## Open items (not completed by the implementation engineer)

~~1. Owner Windows verification~~ — **closed** (Windows 10 / Python 3.11.9 / Git 2.50.0.windows.2, all checks PASS at `fb5eb97`).
~~2. Official UCI download cross-check~~ — **closed** (identical 1,072,063 bytes and SHA-256).

Still open, and deliberately not closed by the author:

3. **Team contributions** — the `README.md` team table now records the two owner-supplied members and IDs, and the four unused placeholder rows were removed. What remains is for the **team** to write: each member's contribution, and confirmation that each can explain the section they own. The course cap (≤ 6) is satisfied with 2 members.
4. **Originality / course policy** — confirming that the work satisfies the plagiarism rule is the team's statement; it is not marked as confirmed here. If course policy requires an AI-assistance disclosure, add it then — the PDF forbids plagiarism and copying other teams' work but **does not mandate a signed AI-use declaration**.
5. **Independent re-review**, **final acceptance** and **merge** — reserved for the reviewer and the project owner; the author does not merge, approve or declare acceptance.
