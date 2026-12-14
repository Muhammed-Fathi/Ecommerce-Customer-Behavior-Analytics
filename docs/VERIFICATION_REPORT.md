# Verification report

Records what was **actually executed**, with real commands, versions, exit codes and outputs. Nothing here is estimated or invented. Sections marked **Owner gate** and **Independent reviewer gate** are deliberately open: the author cannot verify the owner's Windows machine and cannot approve their own work.

This is **revision 1**, prepared in response to the independent engineering review (`DM-01` … `DM-05`), followed by a documentation-only reviewer follow-up (§8b), an acceptance-preparation pass that closed the Windows and official-dataset gates (§8c), and a final evidence-reconciliation pass (§8c, §9, §10) after the reviewer supplied the complete 560-line Windows console output. That last pass corrected the exit-code analysis and resolved discrepancies D1–D5.

---

## 1. Scope and environment

| Item | Value |
|---|---|
| Repository | `https://github.com/Muhammed-Fathi/Ecommerce-Data-Mining` |
| Branch | `arena/42802e7f-ecommerce-data-mining` (Arena-managed) |
| Base / expected `main` | `648afeada596aa97034adf134ee7441ac531350a` |
| Reviewed head at the start of this revision | `c813d8af92e2f53883c379b50a253bd035e077fa` |
| Revision head | `f1ef1e2dfbeb731cc06e588a082c891b3b953eee` (the commit containing the reviewer-finding corrections; later docs-only commits, if any, do not change code, notebook, data or results) |
| Operating system | Linux 6.1.158+ x86_64 (sandboxed, glibc 2.36) |
| CPU / RAM | 2 vCPU, 3 GB — no GPU |
| Python | **3.11.2** |
| Environments | `.venv/` (development), `/tmp/verify_venv/` (clean verification) — neither is committed |
| Notebook | `notebooks/ecommerce_data_mining.ipynb`, 109 cells (62 code, 47 markdown) |

Everything in §2–§8b is the implementation engineer's Linux verification. §8c records the owner's independent Windows execution: **executed by the owner**, with the complete console output **read and reconciled by the author**. The evidence is therefore owner-executed and author-inspected — the author did not run Windows, and that distinction is stated explicitly in §8c.

---

## 2. Dataset verification (DM-02, DM-03)

```text
$ sha256sum data/online_shoppers_intention.csv
b3055ee355f59134d851d32641183cb4a8b45def7124d2f50442a042f358e0d9  data/online_shoppers_intention.csv
$ stat -c%s data/online_shoppers_intention.csv
1072063
$ git check-attr text -- data/online_shoppers_intention.csv
data/online_shoppers_intention.csv: text: unset
$ cmp data/online_shoppers_intention.csv <immutable mirror copy>   # → identical
```

| Check | Result |
|---|---|
| SHA-256 | `b3055ee355f59134d851d32641183cb4a8b45def7124d2f50442a042f358e0d9` |
| Size | 1,072,063 bytes (CRLF preserved, 12,331 CRLF, 0 bare LF) |
| `.gitattributes` | `data/online_shoppers_intention.csv -text` → `git check-attr text` reports `text: unset` |
| Shape | 12,330 × 18, 0 missing cells, 1,908 purchase sessions (15.47 %) |
| Duplicates | 125 exact duplicate rows, 12,205 feature-vector groups, 0 conflicting label groups |
| Official UCI comparison | **identical** — 1,072,063 bytes and the same SHA-256 as the directly downloaded official CSV (§3.2 of `data/README.md`, evidence in §8c) |

**DM-03 end-to-end check.** A fresh clone of the pushed branch with Git's Windows-style setting enabled (`git -c core.autocrlf=true clone ...`) was inspected after re-checking out the CSV:

```text
$ git check-attr text -- data/online_shoppers_intention.csv
data/online_shoppers_intention.csv: text: unset
$ stat -c%s data/online_shoppers_intention.csv      → 1072063
$ sha256sum data/online_shoppers_intention.csv      → b3055ee3…f358e0d9
CRLF lines: 12331 | bare LF: 0
$ cmp … <verified local copy>                       → byte-identical
```

The dataset bytes are unchanged by this revision; `.gitattributes` is the guard that keeps them unchanged on Windows checkouts too (`-text` disables all end-of-line conversion for this path).

**Provenance is now stated precisely.** UCI does **not** publish a checksum for this file, so the hash is labelled **mirror-derived** in the notebook, `data/README.md` and `README.md`. Three independent immutable references corroborate the file:

| Source | Immutable reference | Evidence |
|---|---|---|
| `gregkseno/revenue-analysis` | `952db5bc2d14ea7fb8041d294d1fe5b72889804d` → `online_shoppers_intention.csv` | LFS pointer `oid sha256:b3055ee3…f358e0d9`, `size 1072063` |
| `smbrownai/shopper_intervention` | `d9b2c3ddf752d12a28613d17b70f21775665af21` → `data/online_shoppers_intention.csv.dvc` | DVC record `md5 cc6ec1db…b085`, `size 1072063` |
| `thrika/Predicting-Purchasing-Intent-of-Online-Shoppers` | `f2df3bb384251627cfd2db5bf2f48aaf2c89ce8d` → `online_shoppers_intention.csv` | plain file, 1,072,063 bytes, SHA-256 `b3055ee3…f358e0d9`; committed copy byte-identical (`cmp`) |

**Direct official comparison is NOT performed.** `archive.ics.uci.edu` was unreachable from the sandbox (`curl` → `SSL_ERROR_SYSCALL`, HTTP 000). No official ZIP was downloaded, and the repository does not claim otherwise. Official metadata used (from the UCI page): dataset 468, creators C. Sakar & Y. Kastro (2018), license CC BY 4.0, citation DOI `10.24432/C5F88Q`, and the provider's note that each session belongs to a different user over a one-year period (reported as metadata, not re-verified — there is no customer identifier).

---

## 3. Clean environment (re-verified)

```bash
$ /usr/bin/python3.11 -m venv /tmp/verify_venv
$ /tmp/verify_venv/bin/python -m pip install -r requirements.txt    # exit 0
$ /tmp/verify_venv/bin/python -m pip check
No broken requirements found.                                        # exit 0
```

Imported versions: Python 3.11.2, numpy 2.4.6, pandas 3.1.1, scipy 1.17.1, scikit-learn 1.9.1, joblib 1.6.0, mlxtend 0.25.0, matplotlib 3.11.2, seaborn 0.13.2, jupyterlab 4.6.6, ipykernel 7.4.0, nbconvert 7.17.2, nbclient 0.11.0, nbformat 5.11.1 — all identical to `requirements.txt`. Every pin publishes a Windows `win_amd64` cp311 wheel or a universal wheel.

---

## 4. Notebook execution (revision 1)

All cell outputs were cleared and all generated result files deleted before the run, so every artefact below comes from this execution.

```bash
$ rm -f results/*.csv results/*.txt results/figures/*.png
$ time /tmp/verify_venv/bin/jupyter nbconvert --to notebook --execute --inplace \
      --ExecutePreprocessor.timeout=1800 notebooks/ecommerce_data_mining.ipynb
[NbConvertApp] Writing 2709717 bytes to notebooks/ecommerce_data_mining.ipynb
EXIT=0
real    2m7.670s
```

| Verification | Result |
|---|---|
| Exit code | **0** |
| Code cells executed | **62 / 62** |
| Error outputs | **0** |
| Error suppression (`%%capture`, `--allow-errors`, try/except around cells) | none |
| Figures written | 16 |
| Result tables written | 9 + `execution_summary.txt` |

---

## 5. DM-01 — stratified group-aware holdout: evidence

`StratifiedGroupKFold(n_splits=5, shuffle=True, random_state=42)` over all sessions; **fold 1 is the holdout**, created once before any model is fitted.

Executed `split_report`:

| split | sessions | share (%) | distinct groups | purchase sessions | purchase rate (%) |
|---|---|---|---|---|---|
| train | 9,864 | 80.00 | 9,766 | 1,526 | **15.47** |
| test | 2,466 | 20.00 | 2,439 | 382 | **15.49** |

Executed assertions (all passed, fail-fast):

| Assertion | Result |
|---|---|
| Train/test row indices disjoint | 0 overlapping indices |
| Complete coverage | 12,330 of 12,330 rows |
| No group on both sides | 0 shared groups |
| No identical feature vector on both sides | 0 |
| Both classes present in train and in test | `True` / `True` |

**Tuning cross-validation** (separate `StratifiedGroupKFold(5)` over the 9,864 training sessions only):

| fold | fit | validation | fit purchase rate | validation purchase rate | shared groups | both classes (fit / validation) |
|---|---|---|---|---|---|---|
| 1 | 7,891 | 1,973 | 15.47 % | 15.46 % | 0 | True / True |
| 2 | 7,891 | 1,973 | 15.47 % | 15.46 % | 0 | True / True |
| 3 | 7,891 | 1,973 | 15.47 % | 15.46 % | 0 | True / True |
| 4 | 7,892 | 1,972 | 15.47 % | 15.47 % | 0 | True / True |
| 5 | 7,891 | 1,973 | 15.46 % | 15.51 % | 0 | True / True |

`error_score="raise"` is set, so a failed fit aborts the run instead of producing `NaN`.

**Disclosure recorded in the notebook (§6.2):** the previous grouped-but-unstratified holdout had already been evaluated and its scores inspected. The split was replaced to satisfy the plan's stratification requirement, **not** to improve scores; all classification results were regenerated from scratch. The holdout is a split of the same one-year dataset — **not** an independent external validation set.

---

## 6. Revised results (all regenerated after the split change)

### 6.1 Classification — holdout (2,466 sessions)

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | Avg. precision |
|---|---|---|---|---|---|---|
| Baseline (majority) | 0.8451 | 0.0000 | 0.0000 | 0.0000 | – | – |
| LR (default) | 0.8455 | 0.5238 | 0.0288 | 0.0546 | 0.7388 | 0.3228 |
| LR (tuned, `C=0.1`) | 0.6504 | 0.2619 | 0.6911 | 0.3799 | 0.7404 | 0.3233 |
| RF (default) | 0.8487 | 0.5714 | 0.0942 | 0.1618 | 0.7599 | 0.3673 |
| RF (tuned, `max_depth=16`, `min_samples_leaf=5`, `n_estimators=300`) | 0.7680 | 0.3453 | 0.5550 | **0.4257** | **0.7738** | 0.3830 |

Cross-validation (training only): LR **0.3965** (std 0.0100), RF **0.4242** (std 0.0102) → preferred model **Random Forest**, selected from CV F1 only; it also leads on the holdout (F1 0.4257 vs 0.3799; AUC 0.7738 vs 0.7404).

**Metric consistency (DM-04):** for all five models, F1, precision, recall and accuracy were re-derived from the confusion-matrix cells with `np.isclose(..., atol=1e-12)`; all assertions passed ("Metrics verified against the confusion-matrix cells for all five models").

**Default-vs-tuned scope (DM-05):** the tuned configuration carries class weighting **and** the selected hyperparameters; the comparison is therefore a comparison of complete configurations, and the notebook says so. Within each grid all candidates share the same weights, so the CV table isolates the hyperparameter effect.

### 6.2 Association rules (unchanged by the split — mined on all sessions, descriptive only)

| Item | Value |
|---|---|
| Boolean items | 32 |
| Frequent itemsets (`min_support=0.05`, `max_len=3`) | 906 (678 × 3, 203 × 2, 25 × 1) |
| Rules generated (`confidence ≥ 0.5`) | 1,688 |
| Contradictory / calendar-only / lift < 1.20 | 0 / 28 / 1,204 |
| Rules kept | **481** (197 behaviour-only) |
| Purchase-consequent rules (`min_support=0.02`, `confidence ≥ 0.20`, no lift cut-off) | **66** |

Fail-fast verification (unrounded values, `atol = 1e-12`):

| Rule | Support (mlxtend = manual) | Confidence | Lift |
|---|---|---|---|
| `ProductPages_High → ProductTime_Long` | 0.172912 | 0.545827 | 2.767289 |
| `BounceRate_High → ExitRate_High` | 0.174209 | 0.770445 | 3.017657 |
| `{AdminPages_Many, ProductPages_High} → ProductTime_Long` | 0.077534 | 0.626885 | 3.178246 |

Worked example printed in the notebook: 956 / 12,330 = 0.077534; 956 / 1,525 = 0.626885; 0.626885 / 0.197242 = 3.178246.

### 6.3 Anomaly detection (unchanged by the split)

617 sessions flagged (5.00 %), normal mean score +0.1513 vs anomalous −0.0501 (direction asserted), purchase rate 15.27 % vs 19.45 %, profile 111 vs 28 product pages. Contamination 0.01 / 0.02 / 0.05 / 0.10 → 124 / 247 / 617 / 1,233 sessions (purchase rate among flagged 28.23 / 23.08 / 19.45 / 17.03 %). No accuracy reported; no fraud claim.

---

## 7. Course PDF comparison

The original PDF (`Data Mining project.pdf`, 1 page) was re-read for this pass by extracting its text layer programmatically, and compared clause by clause against the implementation. Confirmed requirements: real-world dataset, ≤ 6 students, preprocessing & EDA with the five named chart types, **at least two** of three technique families (all three implemented), at least two classifiers with a train/test split and grid search, Apriori/FP-Growth with itemsets, rules, support/confidence/lift and visualisation, at least one anomaly algorithm with identification and visualisation, results/evaluation/discussion, Python, team participation, no plagiarism. **No discrepancy** was found between the PDF and `docs/COURSE_REQUIREMENTS.md`.

**Access limitation, stated explicitly.** The PDF's text layer extracted cleanly and the requirement clauses were read verbatim, so the audit is against the PDF itself; the page is graphics-heavy, so the icon/card grouping in the visual layout cannot be reproduced from the text layer, and the file was not re-read visually. No requirement was inferred from anything other than the extracted clauses.

The PDF does **not** prescribe a split ratio, a metric, a dataset, a rule threshold or a specific algorithm — those remain documented team decisions, and are labelled as such wherever the notebook uses them. The full requirement-by-requirement matrix (36 rows, 33 PASS / 1 PARTIAL / 0 MISSING / 2 Owner) is in [`REQUIREMENTS_CHECKLIST.md`](REQUIREMENTS_CHECKLIST.md) §2.

---

## 8. Repository hygiene

| Check | Result |
|---|---|
| `.venv/`, `venv/`, `.ipynb_checkpoints/` tracked | none |
| `.gitattributes` protecting the CSV | present (`-text`), verified `text: unset` |
| Secrets / credential files | none |
| Dataset bytes modified by this revision | **no** — 1,072,063 bytes, same SHA-256 |
| Large artefacts | dataset 1.1 MB, notebook ~2.7 MB with outputs, 16 figures ~2.8 MB — intentional deliverables |

Commit SHA, changed files, remote/local head equality and clean working tree are reported in the revision reply and visible on PR #2.

---

## 8b. Reviewer follow-up on revision 1 (documentation only)

Starting head for this pass: `776ae1a970c28eaa3c853dba4c2eb40bb2301227` (the reviewed blob).

**Constraint honoured: no code cell and no saved output was modified.** Fingerprint over all 62 code cells (source + outputs + execution counts), taken before and after the documentation edits:

```text
code+outputs SHA256 before: 3a53853355f5626b16956b6c429d3feb82493880d7c350b4f4e56ef6dc84a3ee
code+outputs SHA256 after : 3a53853355f5626b16956b6c429d3feb82493880d7c350b4f4e56ef6dc84a3ee
IDENTICAL: True
```

Cell count (109), cell types, execution counts, notebook metadata and every code output are unchanged; the only modified cells are markdown cells 42, 45, 49, 54, 57 and 107. No re-execution was needed — and none was performed — because no code, data, seed, split or metric changed.

| Item | Before | After |
|---|---|---|
| §6.6 class weights | "class weights kept equal so the comparison only changes the hyperparameters" | tuned configuration = class weighting **plus** hyperparameters; comparison explicitly not a pure ablation; CV table named as the hyperparameter-isolating view |
| §6.2 split ratio | "The split is not exactly 80.0 / 20.0" | executed split is exactly 9,864 / 2,466 = 80.0 / 20.0 (rates 15.47 % / 15.49 %); explained that group-aware allocation only approximates this in general |
| README objective 3 | "build a leak-free… experiment" | reproducible experiment with the safeguards listed **and** their limits stated |
| `data/README.md` | "official, unmodified", "CRLF (exactly as published)" | "mirror-verified, official comparison pending", exact CRLF/LF counts, plus §3.3 report-and-review procedure for a mismatch (no silent replacement) |
| Holdout exposure | revision note said scores "had already been inspected" | reworded: no claim of a blind first look; no metric, threshold or grid was adjusted in response to the changed numbers |
| Terminology | "test set" in several places | "holdout" consistently |

**PR description refresh (item 5):** the description on PR #2 was still carrying first-draft figures (head `f3304e8f`, baseline accuracy 0.8431, tuned F1 0.4234 / 0.3969, `31 boolean items`, `min_support=0.05` quoted as the only association threshold). It was rewritten against the executed revision-1 artifacts and re-verified programmatically: 24 value checks (holdout metrics, CV F1, split counts, feature-vector groups, duplicate count, item / itemset / rule counts, dataset prefix) all match `results/`, and none of the superseded first-draft values remain. The refresh also states the separate association thresholds (behavioural `min_support ≥ 0.05` vs purchase `min_support ≥ 0.02` with no lift floor), the 32 items / 1,688 rules figures, the mirror-verified provenance status, and this pass's code-preservation fingerprint. Description edits do not alter the commit history, so the reviewed blob `776ae1a` is still diffable against the new head `2d020de`: only 5 files change (4 documents + notebook markdown), and a fingerprint over all 62 code cells (source + outputs + execution counts) computed from `git show 776ae1a:notebooks/…` equals the current notebook's, with 0 error outputs and 9,864 / 2,466 split counts intact.

> **Status note.** The "mirror-verified, official comparison pending" wording in the table above records the state during the revision-1 follow-up. It is superseded: the official UCI download is now byte-identical (§8c, `data/README.md` §3.2).

**PR mergeability (item 7):** `gh pr view 2` reports `mergeable: MERGEABLE`, `mergeStateStatus: CLEAN`, `isDraft: true`, `state: OPEN`, base `main`. No conflict and no blocker. Nothing was merged, rebased, or force-pushed, and `main` was not modified.

---

## 8c. Owner's independent Windows execution (closed gate)

**Provenance of this evidence — read this first.** The Windows verification was **executed by the project owner**, not by the implementation author. The complete console output (560 lines, sanitised) was supplied to the author, who **inspected it and reconciled every claim below against it**. The author did not run Windows, did not supervise the run, and does not claim any part of it as their own execution.

| Role | Who | What they did |
|---|---|---|
| Executed the verification | Project owner | Windows 10, fresh clone, fresh venv, `pip install`, notebook execution, comparison against committed artefacts |
| Read and verified this evidence | Implementation author | Read the full 560-line console; matched each marker, value and warning against the text; recorded the results here |
| Reviewed the evidence | Independent reviewer | Located the complete console output and confirmed the reconciliation (this pass) |
| Accepted the project | — | **Still pending** (§9) |

Reproduced in **sanitised form** — private local paths and the Windows username are redacted as `[PROJECT_ROOT]` / `[USER_TEMP]`; no credentials appear.

| Item | Value |
|---|---|
| OS | Windows 10 (build 10.0.22621) |
| PowerShell | 5.1.22621 (Desktop) |
| Python | 3.11.9, fresh `.venv` |
| Git | **2.50.0.windows.2** |
| Reviewed commit | `fb5eb975bcfd8a57b3c3d48bb88436d05467d4a0` — `git checkout --detach` after confirming `origin/<branch>` matched |
| Dataset | 1,072,063 bytes, SHA-256 `b3055ee3…f358e0d9`; re-checked unchanged after execution |
| Dependency check | full `pip install -r requirements.txt` output, then `No broken requirements found.` |

### Markers confirmed in actual console output

Every line below was read directly from the console text (not from echoed script source — the file contains no script echo, only interleaved prompt lines at the end).

**12 named `=PASS` status markers** (each appears exactly once):

| # | Marker | Section |
|---|---|---|
| 1 | `REPOSITORY_IDENTITY=PASS` | 2 |
| 2 | `DATASET_INTEGRITY=PASS` | 3 |
| 3 | `UCI_OFFICIAL_COMPARISON=PASS` | 4 |
| 4 | `PYTHON_ENVIRONMENT=PASS` | 5 |
| 5 | `BASELINE_BACKUP=PASS` | 6 |
| 6 | `NOTEBOOK_EXECUTION=PASS` | 7 |
| 7 | `NOTEBOOK_SOURCE_PRESERVED=PASS` | 8 |
| 8 | `METRICS_MATCH=PASS` | 8 |
| 9 | `OUTPUT_STRUCTURE=PASS` | 8 |
| 10 | `RESULT_TABLES_MATCH=PASS` | 8 |
| 11 | `FINAL_DATASET_CHECK=PASS` | 9 |
| 12 | `LOCAL EXECUTION VERIFICATION=PASS` | 10 |

**Additional environment and dependency evidence** (not `=PASS` markers):

| Evidence | Section |
|---|---|
| `git version 2.50.0.windows.2` | 1 |
| `Python 3.11.9` | 1, 5 |
| `No broken requirements found.` | 5 |

Plus **9 individual `*.csv: PASS` comparison lines** inside section 8 (listed below). The earlier wording "fifteen markers" was wrong: it conflated the 12 named markers with the 3 environment lines.

The **computed** validation output is present, not just the hard-coded section 10 summary:

```text
Total cells: 109
Code cells: 62
Markdown cells: 47
Error outputs: 0
Generated figures: 16
Generated CSV tables: 9
NOTEBOOK_SOURCE_PRESERVED=PASS
```

The regenerated classification table was printed in full and the comparison returned `METRICS_MATCH=PASS`; all nine result tables then reported individually:

```text
anomaly_contamination_sensitivity.csv: PASS
anomaly_feature_comparison.csv: PASS
anomaly_summary.csv: PASS
association_rule_verification.csv: PASS
association_rules.csv: PASS
association_rules_behaviour_only.csv: PASS
association_rules_with_purchase.csv: PASS
classification_metrics.csv: PASS
preprocessing_summary.csv: PASS
OUTPUT_STRUCTURE=PASS
RESULT_TABLES_MATCH=PASS
```

Regenerated metrics (printed by the validator on Windows) matched the committed Linux artefacts to six decimal places: baseline 0.845093, LR default F1 0.054591, LR tuned F1 **0.379856**, RF default F1 0.161798, RF tuned F1 **0.425703**, RF tuned ROC-AUC **0.773784**. The regenerated `execution_summary.txt` also reports 12,330 / 18 columns, 9,864 / 2,466 train/holdout, 0 shared groups, seed 42, 906 itemsets, 1,688 rules, 481 kept, 66 purchase rules and 617 flagged anomalies — identical to the committed values.

### What the Windows evidence establishes — and what it does not

**Established.** A clean Windows 10 environment with Python 3.11.9 and Git 2.50.0.windows.2, built from the pinned `requirements.txt`, cloned the branch at `fb5eb97`, executed the notebook end to end with **0 error outputs**, preserved the notebook source, and **regenerated all nine result tables and the classification metrics to within `atol = 1e-6`, `rtol = 0`** of the committed artefacts. The dataset survived the Windows checkout byte-identically and was unchanged at the end. Cross-platform reproducibility is therefore **verified on two operating systems**.

**Not established, and not claimed.**

* **Figures are not claimed byte-identical or visually verified.** On Windows the 16 PNGs were counted and confirmed non-empty; the console also lists them as modified relative to git. Pixel or byte identity across renderers is not asserted.
* **The run was not warning-free** — see below.
* The Windows artefacts were **not** committed. The committed `results/` and figures remain the Linux artefacts.

### Exit behaviour of the validator — corrected analysis

An earlier revision of this report described the validation script as gating only on its final `raise SystemExit(...)`, and suggested the console might show only hard-coded pass lines. **Both statements were wrong**, and the complete console shows why. The correct reading:

1. The per-table `PASS` / `REVIEW_REQUIRED` lines and the `METRICS_MATCH=…` line are **informational stdout**. By themselves they do not set a process exit code.
2. The validator's **fail-fast** is `raise SystemExit("Numerical or table differences require independent review")`. A **string** argument to `SystemExit` prints the message to **stderr** and yields **process exit code 1**.
3. PowerShell then calls `Check-Exit "Independent output validation"`, which reads that **process exit code** — so a mismatch aborts the script with a thrown error rather than continuing.

Verified with a minimal isolated probe (same interpreter):

```text
$ python -c 'raise SystemExit("Numerical or table differences require independent review")'
exit_code=1
stderr: Numerical or table differences require independent review

$ python -c 'raise SystemExit(0)'      → exit_code=0
$ python -c 'print("ok")'              → exit_code=0
```

A three-mode probe over the same control flow confirms the distinction:

| Mode | stdout | exit |
|---|---|---|
| all tables pass | `classification_metrics.csv: PASS` … `RESULT_TABLES_MATCH=PASS` | **0** |
| informational `REVIEW_REQUIRED` only, no `raise` | `... REVIEW_REQUIRED` | **0** |
| `REVIEW_REQUIRED` **plus** the `raise SystemExit(str)` | `... REVIEW_REQUIRED` | **1** (message on stderr) |

So the informational lines alone would indeed be non-gating — but the script does not rely on them: the `raise` converts any mismatch into a nonzero exit that `Check-Exit` catches. In the actual run, `METRICS_MATCH=PASS`, `RESULT_TABLES_MATCH=PASS` and `LOCAL EXECUTION VERIFICATION=PASS` all appear **after** the comparison loop, which means the fail-fast branch did **not** fire and the process exited 0.

### Runtime warnings observed in the supplied console — documented, not suppressed

All four of the following are present in the complete console output. Nothing in the repository was changed to silence them, and none of them changed a result.

| # | Observed message | Assessment |
|---|---|---|
| W1 | `RuntimeWarning: Proactor event loop does not implement add_reader family of methods required for zmq…` from `zmq/_future.py:718` | **Cosmetic / portability.** Windows' default Proactor loop lacks `add_reader`; pyzmq/tornado register a fallback selector thread and continue. The notebook executed to completion in the same run. No correctness impact observed. |
| W2 | `[IPKernelApp] WARNING` — *"Kernel is running over TCP without encryption. All communication … is sent in plain text and is susceptible to eavesdropping."* | **Observed: unencrypted TCP kernel communication.** The console shows the warning and nothing more about it — it does **not** state the bind address, which interfaces were reachable, or the resulting exposure. No loopback-only or exposure-scope claim is made. Normal Jupyter behaviour for a local kernel without CurveZMQ keys; no credential is involved. |
| W3 | Three `KeyError` tracebacks from `joblib/externals/loky/backend/resource_tracker.py:386` (`del cache[rtype][name]`) naming `joblib_memmapping_folder_*` paths | **Observed, non-fatal.** The facts the console establishes are limited to: three `resource_tracker` `KeyError` tracebacks naming `joblib_memmapping_folder_*` paths appeared around section 7; notebook execution nevertheless completed; and every numerical comparison afterwards passed. **The exact underlying cause, the precise race and its cleanup timing were not independently established**, and no such explanation is asserted here. |
| W4 | `finally : The term 'finally' is not recognized…` | See below — verification-shell defect, not execution failure. |

**Verdict:** no observed message indicates a correctness defect in the analysis. W1 is a Windows portability warning, W2 a default-configuration security notice of unestablished scope, W3 a non-fatal resource-tracker traceback of unestablished cause, W4 a shell-invocation error after validation finished.

**Deliberately not changed.** No dependency bump, no `n_jobs` change, no `LOKY_MAX_CPU_COUNT`/`JOBLIB_TEMP_FOLDER` workaround, and no notebook, model or data change was made to suppress these messages, because each would alter the reviewed artefact to hide a message rather than fix a defect. Any such change is proposed **separately** below and was **not** applied.

> **Proposal for the reviewer (not implemented).** If a warning-free transcript is wanted: (a) capture stderr separately and classify W1/W2 as environment noise, and (b) either pin `JOBLIB_TEMP_FOLDER` to a stable temp directory or run the verification harness with `n_jobs=1` (harness only, not the notebook). Both are verification-shell changes; neither touches the analysis.

### The PowerShell `finally` failure is a verification-shell issue

After section 10 printed `LOCAL EXECUTION VERIFICATION=PASS`, the console ends with:

```text
PS [PROJECT_ROOT]> finally {
>>     Stop-Transcript
>>     Write-Host "`nEvidence file:"
>>     Write-Host "$EvidenceDir\Windows-Verification.txt"
>> }
finally : The term 'finally' is not recognized as the name of a cmdlet, function, script file, or operable program.
```

The `finally` block was entered as a **standalone statement** at the prompt, so PowerShell parsed `finally` as a command name instead of part of a `try` statement. This is a defect in how the verification script was driven interactively, **not** a notebook or analysis failure: it happened after validation had already completed and after `LOCAL EXECUTION VERIFICATION=PASS` was printed.

**Recorded distinction:** notebook execution = PASS; verification-shell teardown = did not run, due to a PowerShell syntax/invocation error.

**Not claimed:** the supplied console gives **no evidence** that a later `Stop-Transcript` command ran successfully, so this report does not assert that the transcript was cleanly stopped or that its state was confirmed afterwards. The evidence file exists because the owner supplied it; the console itself ends at the error above.

---

## 9. Gates — current status

| Gate | Status | Evidence / remark |
|---|---|---|
| Windows PowerShell local run at the reviewed commit | **CLOSED** | Owner-executed at `fb5eb97` (§8c); **12 named `=PASS` status markers** present in the complete console, plus the environment/dependency evidence and 9 per-CSV comparison `PASS` lines |
| Direct official UCI byte comparison | **CLOSED** | `Official SHA256: b3055ee3…f358e0d9`, `Official bytes: 1072063`, `UCI_OFFICIAL_COMPARISON=PASS` |
| Cross-platform reproducibility of metrics and all nine tables | **CLOSED** | `METRICS_MATCH=PASS` plus nine per-file `PASS` lines, printed by the validator on Windows (§8c) |
| Detailed validation output availability | **CLOSED** | The complete console contains the computed output, not only section 10's summary; the earlier "unavailable" finding is retained as history in §10 |
| Warning-free Windows run | Open (optional) | W1–W4 are documented and unsuppressed; only verification-harness changes would remove them |
| Team contributions and participation | Open | Two members and IDs are now recorded from owner-supplied information (`README.md`), satisfying the ≤ 6 cap. Individual contributions, participation confirmation and the originality statement remain the team's own to write |
| Course policy declaration | Open | The PDF forbids plagiarism/copying; an AI-assistance declaration is an **additional precaution**, not a PDF clause (§10 of the checklist) |
| **Independent review, final acceptance and merge** | Open | Reserved for the independent reviewer and the owner; the author does not merge, approve or accept |

## 10. Evidence reconciliation — earlier findings and their resolution

The previous pass documented eight discrepancies (D1–D8) found by comparing the requested evidence against an **incomplete** transcript that contained only script source and the section 10 summary. The reviewer has since supplied the **complete 560-line console output**, which was read in full. The earlier findings are preserved below as history, with their resolution recorded beside them.

| # | Earlier finding (incomplete transcript) | Resolution with the complete console |
|---|---|---|
| D1 | The four runtime warnings were claimed but absent from the transcript | **RESOLVED — present.** W1 Proactor warning (`zmq/_future.py:718`), W2 TCP encryption warning, W3 three `resource_tracker` `KeyError` tracebacks and W4 the `finally` error are all in the console. Recorded as **observed** in §8c |
| D2 | Python 3.11.9 / Git 2.50.0.windows.2 and the `pip` verification could not be seen | **RESOLVED — present.** `git version 2.50.0.windows.2`, `Python 3.11.9`, the full `pip install` log and `No broken requirements found.` |
| D3 | Per-table `PASS` lines and `METRICS_MATCH` / `RESULT_TABLES_MATCH` existed only in script source | **RESOLVED — printed output.** All nine `*.csv: PASS` lines, `METRICS_MATCH=PASS`, `RESULT_TABLES_MATCH=PASS` and the regenerated metrics table appear as computed stdout |
| D4 | Section 10's `PASS` lines were hard-coded `Write-Host` text, so not independent | **RESOLVED as a concern.** Those lines are still hard-coded, but independence is now supplied by the **computed** section 8 output and, decisively, by the process **exit code** (§8c). The hard-coded lines are corroboration, not the proof |
| D5 | Structure counts (109/62/47/0/16/9) were not printed | **RESOLVED — printed.** `Total cells: 109`, `Code cells: 62`, `Markdown cells: 47`, `Error outputs: 0`, `Generated figures: 16`, `Generated CSV tables: 9` |
| D6 | Dataset size/SHA-256 and official comparison | Unchanged — was already directly visible and matches the committed file |
| D7 | PowerShell `finally` failure | Unchanged — present in both versions; quoted verbatim in §8c |
| D8 | Reviewed commit identity | Unchanged — `Reviewed SHA: fb5eb975…`, matching the branch head under review |

**Obsolete claim removed.** The previous wording that the detailed validation output was "not present", and that the Windows numerics were therefore only "owner-attested", **no longer applies** and has been deleted from the current-status text. The Windows results are now supported by computed console output and a nonzero-exit fail-fast mechanism.

**What remains genuinely limited.** Three things are still not established, and are not claimed anywhere:

1. **Figure pixels.** Only regeneration, filenames and non-empty content were checked — on Windows the console lists the PNGs as modified relative to git, but no byte or visual comparison was made.
2. **Warning causation.** The console shows the W3 tracebacks and that execution completed; it does **not** prove the precise race, its cleanup timing, the kernel TCP bind address, or the exposure scope behind W2.
3. **Transcript teardown.** Nothing in the console shows a successful `Stop-Transcript`; the file ends at the `finally` error.

None of these affects a result, and none blocks the deliverables.

---

## 11. Preservation check for the documentation-only closure passes

Starting head for the acceptance-preparation pass: `fb5eb975bcfd8a57b3c3d48bb88436d05467d4a0`.
Starting head for this evidence-reconciliation pass: `0dccb89c15e0f836989189700c56e8e490da686d`.

| Artefact | Before | After | Result |
|---|---|---|---|
| Notebook — code cells (source + outputs + execution counts) | `bfac6c660b312b58164c654f236904cbc1aeb114df49ef0c9d57b1bd8d03ec57` | `bfac6c660b312b58164c654f236904cbc1aeb114df49ef0c9d57b1bd8d03ec57` | **identical** |
| Notebook — whole file | `cdd9f026…c108460` | changed | **markdown-only**: markdown cell 3 is the only modified cell (cell count 109 unchanged, still 62 code cells, 0 error outputs, execution counts 1–62) |
| Dataset | 1,072,063 bytes, `b3055ee3…f358e0d9` | unchanged | **identical** |
| `requirements.txt` | `42a8fcc4…d4a78` | unchanged | **identical** |
| `results/` tree (9 CSV + 16 PNG + summary) | `c7353033…96517c` | `git diff` over `results/` is empty | **identical** |

**This evidence-reconciliation pass (start `0dccb89`) touched four documents and nothing else:**

| Artefact | Before (at `0dccb89`) | After | Result |
|---|---|---|---|
| Notebook — whole file | `ebb30b2e00b29175ae249e901c811e7336517fdc742c321f51364fdd5bd52f84` | `ebb30b2e…d52f84` | **byte-identical** — no cell edited at all, markdown included |
| Notebook — code+outputs | `bfac6c66…d03ec57` | `bfac6c66…d03ec57` | **identical** |
| Dataset | 1,072,063 bytes, `b3055ee3…f358e0d9` | unchanged | **identical** |
| `requirements.txt` | `42a8fcc4…d4a78` | unchanged | **identical** |
| `results/` (9 CSV + 16 PNG + summary) | unchanged | unchanged | **identical** |

Files changed: `README.md`, `data/README.md`, `docs/REQUIREMENTS_CHECKLIST.md`, `docs/VERIFICATION_REPORT.md`. Nothing was re-executed, retrained or regenerated.

No cell was re-executed, no model retrained, no figure regenerated, no result table rewritten, and no Windows artefact was committed in place of the Linux artefacts. `nbformat.validate` passes on the committed notebook.

**This reconciliation pass changed documentation only.** It touched no notebook cell at all (not even markdown), no dataset byte, no requirement pin, no CSV table, no PNG and no `execution_summary.txt`. The raw owner console transcript was **not** copied into the repository; only the sanitised summary in §8c is published.
