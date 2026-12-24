# Model card: stroke-type (bleed vs not bleed) classifier

**Status:** educational prototype trained on simulated data. **Not for clinical use.**

## Intended use (hypothetical)
Support triage of adults with suspected acute stroke, before imaging, by flagging likely intracerebral hemorrhage (ICH). It would serve as decision support for trained clinicians, never as a replacement for CT/MRI.

## Out of scope
- Subarachnoid hemorrhage, pediatric patients, stroke subtyping beyond ICH vs not-ICH.
- Use as a stand-alone rule-out before thrombolysis.

## Model
XGBoost (300 trees, depth 3) on 23 features: GFAP, UCH-L1, NT-proBNP, RBP4, D-dimer, time from onset, vitals, NIHSS, symptoms and history. A logistic-regression model performs almost identically and is a reasonable, more transparent alternative.

## Data
3,000 simulated patients (18% ICH, 56% ischemic, 26% mimic), split 75/25, stratified, with a fixed seed. See `data/DATA_CARD.md`.

## Acceptance criterion (pre-specified)
Bleed sensitivity ≥ 0.90 on the held-out test set. Threshold fixed on training data only.

## Performance (test set, 95% bootstrap CI)
AUC 0.971 (0.956–0.984); sensitivity 0.906 (0.855–0.952); specificity 0.938 (0.917–0.956); NPV 0.978.
The point estimate meets the criterion. The lower CI bound (0.855) does not, so a larger validation set would be needed.

## Known failure modes
- Small bleeds (< ~6 mL) are missed most often.
- Brain tumors and some clot strokes (GFAP rises later) raise GFAP and cause false alarms.
- Performance drops when blood is drawn > 4.5 h after onset.
- Unknown onset time (wake-up stroke) is common; the model uses a missing-onset flag.

## Risks and mitigations
| Risk | Effect | Mitigation |
|---|---|---|
| Missed bleed (false negative) | Clot-buster given to a bleed patient → harm | High-sensitivity threshold; never used without imaging |
| False alarm | Delayed clot treatment | Report PPV; clinician review |
| Assay/site differences | Shifted GFAP levels break cutoffs | Assay-specific calibration; external validation |
| Dataset shift (simulated → real) | Real accuracy lower | Re-train and validate on real prospective data |

## Ethical / regulatory note
A real version would be an IVD with software (SaMD) components and would need clinical performance studies plus regulatory approval (e.g., CDSCO in India) before any use.
