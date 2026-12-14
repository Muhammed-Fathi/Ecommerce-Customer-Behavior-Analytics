# Dataset — Online Shoppers Purchasing Intention

This folder contains the copy of the **UCI Online Shoppers Purchasing Intention** dataset used by the notebook. Nothing in this file has been resampled, filtered, shuffled, repaired or re-encoded by this project, and all cleaning happens in memory inside the notebook.

> **Status of the word "official" — officially verified.** The committed file has been compared **byte-for-byte with the file downloaded directly from the official UCI endpoint** (`https://archive.ics.uci.edu/static/public/468/online+shoppers+purchasing+intention+dataset.zip`). Both files are **1,072,063 bytes** with **SHA-256 `b3055ee355f59134d851d32641183cb4a8b45def7124d2f50442a042f358e0d9`**. The gate recorded as open during implementation (§3.3) is therefore **closed**, and this copy may be described as *officially verified*.
>
> The earlier **mirror-verified** record is kept unchanged in §3.1 as historical evidence of how the file was identified while the official endpoint was unreachable from the implementation environment. The committed dataset was **not** replaced or re-encoded at any point.

## 1. File

| Property | Value |
|---|---|
| File name | `online_shoppers_intention.csv` |
| Size | 1,072,063 bytes |
| Rows (sessions) | 12,330 |
| Columns | 18 (17 input features + `Revenue` target) |
| Line endings | CRLF, 12,331 CRLF / 0 bare LF (preserved by `.gitattributes`; identical to the official download, see §3.2) |
| Encoding | ASCII / UTF-8 compatible |
| **SHA-256** | `b3055ee355f59134d851d32641183cb4a8b45def7124d2f50442a042f358e0d9` |
| MD5 (reference only) | `cc6ec1db03b4f10f8de52c56ff48b085` |

The bytes are protected from line-ending conversion by `.gitattributes` (`data/online_shoppers_intention.csv -text`), so a checkout on Windows keeps the file at exactly 1,072,063 bytes.

Verify the file yourself:

```bash
# Linux / macOS
sha256sum data/online_shoppers_intention.csv

# Windows PowerShell
Get-FileHash data\online_shoppers_intention.csv -Algorithm SHA256
```

The notebook verifies the same checksum in its second code section and stops with an assertion error if the file does not match.

## 2. Official metadata (from UCI)

| Item | Value |
|---|---|
| Dataset | *Online Shoppers Purchasing Intention Dataset*, ID **468** |
| Publisher | UCI Machine Learning Repository |
| Page | <https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset> |
| Direct download | <https://archive.ics.uci.edu/static/public/468/online+shoppers+purchasing+intention+dataset.zip> (contains `online_shoppers_intention.csv`) |
| Creators | C. Sakar, Y. Kastro (2018) |
| License | **CC BY 4.0** — redistribution permitted with attribution |
| **Citation** | Sakar, C. & Kastro, Y. (2018). *Online Shoppers Purchasing Intention Dataset* [Dataset]. UCI Machine Learning Repository. <https://doi.org/10.24432/C5F88Q> |
| Introductory paper | Sakar, C.O., Polat, S.O., Katircioglu, M., Kastro, Y. (2019). *Real-time prediction of online shoppers' purchasing intention using multilayer perceptron and LSTM recurrent neural networks.* Neural Computing and Applications. <https://doi.org/10.1007/s00521-018-3523-0> |
| Design note | UCI states that each session belongs to a **different user** within a one-year period, to avoid bias towards a specific campaign, special day, user profile or period |

The dataset is redistributed here unchanged for course reproducibility, with the attribution and license stated above. Any public reuse must credit the UCI repository and the original authors.

## 3. Checksum evidence and provenance — read this before citing the hash

**UCI does not publish a SHA-256 for this file.** The recorded hash was therefore *not* taken from an official checksum page. It is **mirror-derived** evidence, and it is deliberately kept separate from the official metadata above.

### 3.1 Historical record — mirror evidence used before the official endpoint was reachable

Three independent public sources agree on the file's identity, each resolved at an **immutable commit**:

| # | Source | Immutable reference | Evidence |
|---|---|---|---|
| 1 | `gregkseno/revenue-analysis` | `github.com/gregkseno/revenue-analysis` @ `952db5bc2d14ea7fb8041d294d1fe5b72889804d`, path `online_shoppers_intention.csv` | Git-LFS pointer: `oid sha256:b3055ee355f59134d851d32641183cb4a8b45def7124d2f50442a042f358e0d9`, `size 1072063` |
| 2 | `smbrownai/shopper_intervention` | `github.com/smbrownai/shopper_intervention` @ `d9b2c3ddf752d12a28613d17b70f21775665af21`, path `data/online_shoppers_intention.csv.dvc` | DVC record: `md5: cc6ec1db03b4f10f8de52c56ff48b085`, `size: 1072063` |
| 3 | `thrika/Predicting-Purchasing-Intent-of-Online-Shoppers` | `github.com/thrika/Predicting-Purchasing-Intent-of-Online-Shoppers` @ `f2df3bb384251627cfd2db5bf2f48aaf2c89ce8d`, path `online_shoppers_intention.csv` | Plain (non-LFS) file: **1,072,063 bytes**, SHA-256 `b3055ee3…f358e0d9`, MD5 `cc6ec1db…b085` |

The committed file was downloaded from source 3 and compared with the committed copy using `cmp`: **byte-identical**. Sources 1 and 2 independently confirm the same size, and the same SHA-256 (source 1) and MD5 (source 2).

This mirror evidence is **retained as historical record**, not as the current basis for the checksum: it was the only evidence available while the implementation environment could not reach `archive.ics.uci.edu`. The current basis is the official comparison in §3.2.

### 3.2 Official UCI comparison — **closed, byte-identical**

The official ZIP was downloaded from the UCI endpoint and its CSV was hashed and measured independently. The comparison was performed on the project owner's Windows machine and is summarised here in sanitised form (no local paths, usernames or machine identifiers are reproduced).

| Check | Committed copy | Official UCI download | Result |
|---|---|---|---|
| Size | 1,072,063 bytes | 1,072,063 bytes | **match** |
| SHA-256 | `b3055ee355f59134d851d32641183cb4a8b45def7124d2f50442a042f358e0d9` | `b3055ee355f59134d851d32641183cb4a8b45def7124d2f50442a042f358e0d9` | **match** |
| Line endings | CRLF, 12,331 CRLF / 0 bare LF | inherently identical (see note) | **match** |

Source URL:

```text
https://archive.ics.uci.edu/static/public/468/online+shoppers+purchasing+intention+dataset.zip
```

Only **size and SHA-256** were measured on the official download. Because an identical SHA-256 means identical bytes, the line-ending structure (and every other byte) is necessarily the same; that row is a consequence of the hash match, not a separate measurement.

Evidence trail, quoted from the owner's complete console output (executed by the owner; inspected by the implementation author):

```text
=== 4. OFFICIAL UCI COMPARISON ===
Official SHA256: b3055ee355f59134d851d32641183cb4a8b45def7124d2f50442a042f358e0d9
Official bytes: 1072063
UCI_OFFICIAL_COMPARISON=PASS
```

The comparison was computed on the official file with `Get-FileHash` and a size check, and the script sets `PASS` only when **both** match the committed copy. A mismatch would have produced `MISMATCH` and a warning that no file was replaced, so the `PASS` line is a computed result rather than a summary assertion. The dataset's integrity was re-checked **after** the notebook execution and was unchanged (`FINAL_DATASET_CHECK=PASS`).

This closes the gate that was open during implementation, when `archive.ics.uci.edu` was unreachable from the implementation environment (`curl` failed with `SSL_ERROR_SYSCALL`, HTTP 000) and no official ZIP had been fetched. One statement from the earlier record still holds and is **not** contradicted by this result: UCI publishes no SHA-256 of its own, so the checksum remains a *derived* fingerprint. What is now established is the stronger, independent fact that the **bytes are identical to the official download**.

The committed dataset was **not** replaced, re-encoded or modified when the gate closed.

### 3.3 Historical procedure (how the gap was closed) — retained for auditability

```powershell
# Windows PowerShell
Invoke-WebRequest -Uri "https://archive.ics.uci.edu/static/public/468/online+shoppers+purchasing+intention+dataset.zip" -OutFile "$env:TEMP\ossi.zip"
Expand-Archive -Path "$env:TEMP\ossi.zip" -DestinationPath "$env:TEMP\ossi"
Get-FileHash "$env:TEMP\ossi\online_shoppers_intention.csv" -Algorithm SHA256
```

**If the hash matches** `b3055ee355f59134d851d32641183cb4a8b45def7124d2f50442a042f358e0d9`: the committed file is byte-identical to the official download, and this document may then be changed to say *officially verified*. **This is the branch that occurred** — see §3.2 (size and SHA-256 both matched, `UCI_OFFICIAL_COMPARISON=PASS`).

**If the hash does not match**, do **not** swap the file silently. The mismatch must first be reported and reviewed, because the published evaluation artefacts were produced from the current bytes. The procedure is:

1. Record both hashes, sizes and line-ending counts, and the URL/date of the official download.
2. Report the mismatch to the reviewer/owner **before** replacing anything, so the decision is deliberate and traceable.
3. If the replacement is approved, replace the file, update every recorded checksum (notebook constant, this file, `README.md`, `docs/VERIFICATION_REPORT.md`), re-execute the notebook end-to-end from cleared outputs, and commit the new notebook, figures and result tables **together with** the new dataset so the repository never mixes old results with new bytes.
4. If the replacement is rejected, keep the current bytes and restate the provenance as mirror-verified with the discrepancy documented.

The mismatch procedure above was **not** triggered: no discrepancy was found, so no replacement, re-execution or checksum update was required.

> **Retained for auditability.** §3.3 is kept as the record of the agreed procedure if a future re-download disagrees. It is also the rule to follow if the official file is ever revised upstream: report, review, then re-derive every reported result from the new bytes rather than mixing generations.

## 4. Column descriptions

| Column | Type | Description |
|---|---|---|
| `Administrative` | integer | Number of administrative pages visited in the session |
| `Administrative_Duration` | float | Total seconds spent on administrative pages |
| `Informational` | integer | Number of informational pages visited |
| `Informational_Duration` | float | Total seconds spent on informational pages |
| `ProductRelated` | integer | Number of product-related pages visited |
| `ProductRelated_Duration` | float | Total seconds spent on product-related pages |
| `BounceRates` | float | Average bounce rate of the pages visited, 0–0.2 |
| `ExitRates` | float | Average exit rate of the pages visited, 0–0.2 |
| `PageValues` | float | Average value of the pages visited before completing a transaction |
| `SpecialDay` | float | Closeness of the visit to a special day: 0 = not close, 1 = very close |
| `Month` | text | Month of the visit (`Feb`, `Mar`, `May`, `June`, `Jul`, `Aug`, `Sep`, `Oct`, `Nov`, `Dec`) |
| `OperatingSystems` | integer code | Operating system identifier (nominal) |
| `Browser` | integer code | Browser identifier (nominal) |
| `Region` | integer code | Geographic region identifier (nominal) |
| `TrafficType` | integer code | Traffic source identifier (nominal) |
| `VisitorType` | text | `Returning_Visitor`, `New_Visitor`, `Other` |
| `Weekend` | boolean | `True` if the session happened at the weekend |
| `Revenue` | boolean | **Target** — `True` if the session ended with a purchase |

UCI does not publish the meaning of the integer codes for `OperatingSystems`, `Browser`, `Region` and `TrafficType`, so they are treated as unknown nominal labels throughout the project.

## 5. Verified quality profile

| Check | Result |
|---|---|
| Rows × columns | 12,330 × 18 |
| Missing values | 0 in every column |
| Purchase sessions (`Revenue = True`) | 1,908 (15.47 %) |
| Non-purchase sessions | 10,422 (84.53 %) |
| Exact duplicate rows (all 18 values) | 125 |
| Distinct feature-vector groups (16 eligible features) | 12,205 |
| Excess duplicate rows (rows − distinct groups) | 125 |
| Groups with conflicting `Revenue` labels | 0 |
| Negative page counts or durations | 0 |
| Rates outside [0, 1] | 0 |
| `SpecialDay` values | {0.0, 0.2, 0.4, 0.6, 0.8, 1.0} only |
| Sessions with zero pages visited | 6 |
| Rows where `BounceRates` > `ExitRates` | 175 (kept: possible for individual pages, documented in the notebook) |

These values are recomputed by the notebook on every run; `results/preprocessing_summary.csv` stores the executed output.

Note on terminology: *excess duplicate rows* (125) is **rows minus distinct groups** — the number of rows that would disappear if one copy of each repeated group were kept. It is not the number of rows that sit inside repeated groups, which is larger.

## 6. Usage in this project

* The notebook reads this file with `pd.read_csv` and never writes to it.
* `PageValues` and `Revenue` are excluded from the model inputs (leakage precaution, notebook Section 6.1).
* Duplicate rows are **kept** — UCI describes the sessions as distinct users, and the file has no customer identifier to prove otherwise. Their cross-split leakage is prevented by grouping identical feature vectors inside one side of a stratified `StratifiedGroupKFold` holdout (Section 6.2). They still influence descriptive statistics and model fitting, which the notebook states explicitly.
