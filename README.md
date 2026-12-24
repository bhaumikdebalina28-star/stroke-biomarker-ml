# Bleed or clot? Predicting stroke type from blood biomarkers

> ⚠️ **Learning project on SIMULATED data.** No real patients. The data is generated to match published summary statistics (see [`data/DATA_CARD.md`](data/DATA_CARD.md)). Nothing here is clinical evidence or a medical device.

## Why it matters
Clot-busting drugs save brains in ischemic (clot) strokes, but they can be fatal in a brain bleed (ICH). Today a CT scan is needed to tell the two apart, which costs time. The blood protein **GFAP** rises quickly after a bleed, so it could support earlier triage.

**Question:** can a model built on blood biomarkers plus basic clinical data flag bleeds reliably enough to be useful?

## Data
3,000 simulated suspected-stroke patients: 557 bleeds, 1,674 clot strokes and 769 stroke mimics. Features cover GFAP, UCH-L1, NT-proBNP, RBP4, D-dimer, time since onset, vitals, NIHSS and history, with realistic missing values. The simulation reproduces published GFAP accuracy by time window (details in the data card).

## Approach
1. **Explore:** marker levels by diagnosis and over time (`src/01_explore.py`).
2. **Train:** GFAP-only → simple 4-feature logistic regression → all-feature logistic regression → XGBoost, compared with 5-fold cross-validation on the training set (`src/02_train.py`).
3. **Pre-specified acceptance criterion:** the model must catch **≥ 90% of bleeds**, because a missed bleed is the dangerous error. Each model's decision threshold is fixed on training data *before* the test set is touched.
4. **Evaluate once** on a held-out 25% test set, with bootstrap 95% CIs, accuracy by time window and error analysis (`src/03_evaluate.py`).
5. **Explain** with SHAP (`src/04_explain.py`).

## Results (held-out test set, n = 750)

| Model | AUC | Bleed sensitivity | Specificity | NPV |
|---|---|---|---|---|
| GFAP only | 0.949 (0.930–0.967) | 0.921 | 0.843 | 0.979 |
| Baseline logistic regression | 0.950 (0.927–0.971) | 0.871 | 0.869 | 0.967 |
| Logistic regression, all features | 0.968 (0.952–0.982) | 0.906 | 0.921 | 0.977 |
| XGBoost, all features | 0.971 (0.956–0.984) | 0.906 | 0.938 | 0.978 |

Full table with CIs: `results/test_metrics.csv`.

![GFAP by diagnosis](figures/01_gfap_by_diagnosis.png)
![ROC](figures/03_roc_test.png)
![SHAP](figures/04_shap_summary.png)

## What I learned
- **GFAP does most of the work.** Adding everything else lifts specificity from 0.84 to 0.94 at the same bleed sensitivity, which means fewer false alarms.
- **XGBoost barely beats logistic regression** (0.971 vs 0.968 AUC, with overlapping CIs). The simpler, more explainable model is arguably the better choice.
- **Missed bleeds are small bleeds**: median volume 5.4 mL vs 15.6 mL across all bleeds. That is a known biological limit of GFAP.
- **False alarms** come mostly from clot strokes (where GFAP can catch up later) and from **brain tumors**, a realistic confounder.
- Accuracy is best within 3 h of onset and drops after 4.5 h.

## Limitations
- Simulated data: the markers are less inter-correlated than in real patients, so combined-model gains are likely **overstated**.
- Real-world validation would need prospective, multi-site patient data, and assay-specific cutoffs.
- See [`MODEL_CARD.md`](MODEL_CARD.md).

## Run it
```bash
pip install -r requirements.txt
cd src
python 01_explore.py
python 02_train.py
python 03_evaluate.py
python 04_explain.py
```
