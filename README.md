# IACO–Gompertz-Fused Meta-Learning Framework for GDM Prediction

> **Research repository — confidential working copy.**
> This repository is intended for controlled research development. Do not publish datasets,
> patient-level records, identifiable information, access credentials, or restricted institutional
> material. Keep repository visibility private unless disclosure has been formally approved.

## Project overview

This project investigates machine-learning and meta-learning workflows for the prediction
of gestational diabetes mellitus (GDM). The two supplied research notebooks contain
experiments using a Gestational Diabetic dataset and an MMC GDM dataset.

The workflows include data preparation, exploratory analysis, polynomial feature
engineering, IACO-based feature selection, class-imbalance handling, ensemble/base
classifiers, Gompertz-function-based fusion, meta-learning experiments, and evaluation.

The repository documentation describes the notebooks as supplied. It does not claim
that the reported results have been independently reproduced or clinically validated.

## Research notebooks

| File | Description |
|---|---|
| `notebooks/GDM_Prediction_Model_1.ipynb` | Experiments using the Gestational Diabetic dataset, including IACO feature selection and a Gompertz-fused meta-learning workflow. |
| `notebooks/GDM_Prediction_Model_2.ipynb` | Experiments using the MMC GDM dataset, including model comparisons and AS-1 to AS-4 ablation variants. |

Add the two notebooks to this folder locally after reviewing and removing sensitive outputs.

## Repository structure

```text
IACO_GDM/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
├── src/
├── data/
│   ├── raw/
│   ├── interim/
│   └── processed/
├── results/
│   ├── figures/
│   └── tables/
├── docs/
└── tests/
```

## Software environment

The notebooks use Python and packages including NumPy, pandas, Matplotlib, Seaborn,
scikit-learn, imbalanced-learn, XGBoost, CatBoost, LightGBM, PyTorch, and
pytorch-tabular. See `requirements.txt`.

Exact package versions and a fully reproducible environment have not yet been established.
Record tested versions after validating the notebooks in a clean environment.

## Data access

Dataset files are not included in this repository. Place authorized local copies under
`data/raw/` and keep them out of version control. Follow dataset licences, institutional
approvals, consent requirements, and applicable data-protection rules.

## Running the notebooks

1. Create and activate a Python environment.
2. Install the dependencies in `requirements.txt`.
3. Place the authorized dataset files in the expected local data directory.
4. Update notebook data paths to local relative paths.
5. Run each notebook from top to bottom in a clean kernel.
6. Save outputs only after checking that they contain no confidential or identifying data.

The original notebooks currently contain Google Colab/Google Drive-specific paths and
dataset filenames. These need to be adapted before the notebooks can run from this
repository on another computer.

## Research integrity and validation

Before treating performance values as final research results, verify:
- patient-level or subject-level separation between training, validation, and test sets;
- that imputation, scaling, feature selection, polynomial expansion, and resampling are
  fitted using training data only;
- that SMOTE is applied only to training folds/data;
- that no post-outcome variables or target leakage are present;
- that meta-model inputs and target arrays have matching samples and correct alignment;
- that reported metrics are calculated from an untouched test set;
- that experiments can be reproduced using recorded seeds and package versions.

## Current status

- [x] Initial notebooks prepared.
- [ ] Confidentiality and output review.
- [ ] Repository documentation reviewed.
- [ ] Data paths made portable.
- [ ] Environment versions pinned after successful testing.
- [ ] Leakage and evaluation audit completed.
- [ ] Reproducibility run completed.
- [ ] Results and figures verified.

## Disclaimer

This is an academic research project, not a clinically validated diagnostic system.
It must not be used for medical decision-making without appropriate validation,
regulatory review, and clinical oversight.
