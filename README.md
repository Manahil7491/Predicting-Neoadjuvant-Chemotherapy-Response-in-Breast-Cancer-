# Predicting Neoadjuvant Chemotherapy Response in Breast Cancer from Gene Expression

A machine learning model that predicts pathological complete response (pCR) vs.
residual disease (RD) after neoadjuvant chemotherapy (NAC), using pre-treatment
RNA-seq gene expression. Trained on one public cohort and stress-tested against
two independent ones.

## Status

Proof of concept, not a validated predictor. The model shows real, moderate
signal within its training cohort (leakage-safe cross-validated ROC-AUC ≈ 0.72,
tuned ≈ 0.74) but did **not** generalize to either of the two independent
external cohorts it was tested against. Both failures were traced to specific,
diagnosable data-compatibility issues rather than an absence of biological
signal — details in the write-up.

## Files

| File | What it is |
|---|---|
| `MLcancerdataset_clean.ipynb` | Full pipeline: data loading, cleaning, feature filtering, PCA, model training/tuning, and the external validation attempt on GSE123845 |
| `NAC_Response_Writeup.docx` | Results, external validation, discussion, limitations, and conclusion |
| `README.md` | This file |

## Data

Not included in this repo — pulled directly from GEO at runtime via `GEOparse`
and the series' supplementary files.

- **Training:** [GSE163882](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE163882) — 222 samples, TPM expression, pCR/RD labels
- **External validation:** [GSE123845](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE123845) — 112 pre-treatment samples used (of 227 total across 3 timepoints), TPM expression, pCR/RD labels
- A third cohort, GSE240671, was also attempted (raw-count/TPM mismatch caused prediction collapse) but isn't reproduced in the notebook — see the write-up for that result.

## Method summary

1. Filter to genes expressed in ≥20/222 training samples (23,682 of 60,279 genes)
2. log2(TPM + 1) transform
3. Stratified 80/20 train/test split
4. Feature pipeline: `VarianceThreshold(0.5)` → `StandardScaler` → `PCA(0.95 variance)`
5. Compare Logistic Regression, Random Forest, SVM — SVM wins
6. 5-fold leakage-safe cross-validation + grid search tuning (`C=10, gamma=0.001`)
7. Final pipeline refit on all 222 training samples, applied unmodified to external cohorts

## Key results

| | ROC-AUC |
|---|---|
| SVM, held-out test split | 0.7069 |
| SVM, 5-fold CV | 0.7091 ± 0.0604 |
| SVM, leakage-safe 5-fold CV | 0.7234 ± 0.0554 |
| SVM, tuned (leakage-safe CV) | 0.7366 |
| External validation, GSE123845 | 0.3762 (collapsed — see write-up) |

## Known limitations

- Training cohort is small (n=222) relative to the feature space
- External cohorts were validated against each series' independently-processed
  public expression matrix, not a harmonized re-quantification from raw reads —
  this is the direct cause of both external validation failures
- GSE123845's gene-symbol annotation only maps to ~70% of the training feature
  set after symbol→Ensembl conversion; the unmapped ~30% is zero-filled, which
  likely destabilizes the fitted scaler/PCA on external data
