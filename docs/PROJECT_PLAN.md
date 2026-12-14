# Project implementation plan

Status: planning baseline; no implementation or results verified.

## Scope
E-Commerce Customer Behavior Analysis Using Data Mining. Use the official UCI Online Shoppers Purchasing Intention dataset (https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset). Expected raw shape: 12,330 rows, 18 columns including Revenue. Confirm actual data, source attribution and license before redistribution. Preserve raw bytes, record SHA-256, source URL and download instructions. No synthetic or fabricated results.

## Deliverables
- data/online_shoppers_intention.csv and data/README.md (source, license, features, checksum).
- notebooks/ecommerce_data_mining.ipynb (one main notebook, easy English and beginner-friendly Python).
- results/figures/ and classification_metrics.csv, association_rules.csv, anomaly_summary.csv under results/.
- README.md with overview, workflow, actual results, selected figures, setup and run instructions, limitations, references, actual team contributions or clearly marked placeholders.
- requirements.txt with tested compatible versions; .gitignore; docs/VERIFICATION_REPORT.md; update REQUIREMENTS_CHECKLIST.md with evidence.
- Python 3.11, NumPy, pandas, matplotlib, seaborn, scikit-learn, mlxtend, JupyterLab, ipykernel, nbconvert; add only justified dependencies. Never commit .venv. Use relative paths and seed 42. CPU only; no paid services.

## Notebook workflow
1. Introduction, imports, dataset load and data dictionary.
2. Check shape, types, missing values, duplicates, categories and invalid values; document before/after counts, preserve raw data. Identical rows may be distinct sessions; distinguish exact row duplicates from identical predictive feature vectors. No arbitrary outlier removal.
3. Descriptive statistics and meaningful histograms, box plots, scatter plots, bar charts and correlation heatmap. Treat encoded categorical fields as categories. Interpret major figures.
4. Classification: Logistic Regression and Random Forest; majority-class baseline. Exclude Revenue and PageValues from predictor inputs (precaution against target-related leakage; define task as session-level retrospective prediction, not a proven real-time system). Use approximately 80/20 stratified group-aware train/test split with groups defined by identical eligible raw feature vectors; assert group disjointness. Use StratifiedGroupKFold for training-only five-fold GridSearchCV with the same groups; verify disjointness and both classes in folds, report actual split proportions. Fit imputers/encoding/scaling inside pipelines; address imbalance through training-only class weighting or justified alternative. Select preferred model using CV F1; evaluate default and tuned models once on same untouched test set. Report accuracy, precision, recall, F1, ROC-AUC, confusion matrices, classification reports, ROC and precision-recall curves; explain baseline and imbalance. No test-driven tuning.
5. Association mining: Apriori with boolean session transactions, not shopping baskets. Document fixed or descriptive discretization thresholds, one-hot items, support and confidence settings. Generate frequent itemsets and rules with support, confidence, lift; independently verify representative calculations. Avoid contradictory items; interpret relevant rules including purchase-associated rules if available. Association is not causation.
6. Anomaly detection: Isolation Forest with interpretable numerical browsing features, excluding Revenue and PageValues. Document contamination and score direction, label counts, plots comparing normal and anomalous sessions, summary statistics and representative examples. No fraud or accuracy claims without ground truth.
7. Results, comparisons, conclusions, limitations and references, all grounded in executed output.
8. Save results and figures; fresh-kernel full execution with no manual steps and portable paths from documented working directory. Save executed notebook.

## Delivery workflow
Owner provides original PDF; implementation engineer checks it against COURSE_REQUIREMENTS.md. Arena works on an isolated feature branch (feat/ecommerce-data-mining or platform-required arena branch), opens draft PR targeting main; no direct implementation commits to main, no merge or force push. Report exact head SHA, files, data checksum/counts, dependency versions, execution command and actual exit code, results, known limitations and checklist evidence. Independent reviewer inspects code and outputs; owner runs clean Windows venv and notebook execution at exact reviewed SHA. Final merge only after independent review, local validation and owner approval. Students must participate, understand code and comply with course academic integrity and AI-use rules. No invented team participation or evidence.
