# Explainability and Verifiability of AI in ICU Mortality Prediction

Bachelor thesis project by **Chen Yuqi**, supervised by **Dr. Kovásznai Gergely**, Eszterházy Károly Catholic University, 2026.

## Overview

This project develops an ensemble machine learning system (XGBoost + MLP with soft voting) for predicting ICU mortality using the [MIMIC-IV v2.2](https://physionet.org/content/mimiciv/2.2/) database. Beyond predictive performance, the thesis focuses on two under-explored aspects of clinical AI deployment:

- **Explainability** via SHAP (SHapley Additive exPlanations)
- **Verifiability** through five quantitative experiments: clinical monotonicity, perturbation robustness, subgroup fairness, SHAP explanation consistency, and cross-model agreement

A Streamlit-based Clinical Decision Support System (CDSS) integrates prediction, explanation, and verification into a single interface.

## Key Results

| Model | AUROC | PR-AUC | Brier Score |
|---|---:|---:|---:|
| Logistic Regression | 0.829 | 0.460 | 0.161 |
| MLP | 0.862 | 0.527 | 0.067 |
| XGBoost | 0.885 | 0.579 | 0.113 |
| **Ensemble** | **0.887** | **0.572** | **0.074** |

The ensemble AUROC was 0.887 with a 95% confidence interval of 0.883--0.891.

## Repository Structure

```text
notebooks/
  Mimic.ipynb                     # Data extraction and cohort construction
  Lab_Feature_Extraction.ipynb    # Laboratory value extraction from MIMIC-IV
  Enhanced_Evaluation.ipynb       # Model training, 5-fold CV, SHAP analysis
  Verifiability_Experiments.ipynb # Five verifiability experiments
cdss/
  app.py                          # Streamlit CDSS application
figures/                          # Generated plots and case-study screenshots
.gitignore
README.md
```

## Verifiability Experiments

The project includes five checks that look beyond aggregate AUROC:

- **Clinical monotonicity:** tests whether predicted risk moves in clinically expected directions when one feature is swept and all other features are held fixed.
- **Perturbation robustness:** adds small Gaussian noise to the inputs and checks whether predictions and rankings remain stable.
- **Subgroup fairness:** compares AUROC, calibration error, sensitivity, and specificity across age and sex subgroups.
- **SHAP consistency:** checks whether explanations remain similar after small input perturbations.
- **Cross-model agreement:** compares XGBoost and MLP predictions to identify cases where the ensemble may be less reliable.

The latest monotonicity figure is saved as `figures/monotonicity_v2.png`.

## CDSS

To launch the Clinical Decision Support System:

```bash
pip install streamlit pandas numpy joblib shap matplotlib xgboost scikit-learn
streamlit run cdss/app.py
```

The CDSS currently includes:

- 58 clinical features from vital signs and laboratory markers
- Ensemble mortality risk prediction with an adjustable alert threshold
- SHAP waterfall explanation for the selected patient
- Verification indicators for model agreement and prediction stability
- Clinical caution notes for cases where validation results suggest more careful interpretation, such as older patients or SpO2-related SHAP drivers

Note: The CDSS requires the trained model file (`ensemble_mortality_model.pkl`) and feature medians file (`feature_medians.json`). These files are derived from MIMIC-IV and are not included in this repository.

## Data Access

This project uses the **MIMIC-IV v2.2** database, which requires credentialed access through [PhysioNet](https://physionet.org/content/mimiciv/2.2/). The raw data, derived CSV files, and trained model artifacts are excluded from this repository in compliance with the PhysioNet Data Use Agreement.

To reproduce the results:

1. Obtain MIMIC-IV access via PhysioNet.
2. Run `Mimic.ipynb` to extract the base cohort.
3. Run `Lab_Feature_Extraction.ipynb` to add laboratory features.
4. Run `Enhanced_Evaluation.ipynb` for model training and evaluation.
5. Run `Verifiability_Experiments.ipynb` for verifiability analysis.
6. Generate the model artifact and median file before launching `cdss/app.py`.

## Technologies

- Python 3.10+
- scikit-learn, XGBoost, SHAP
- Streamlit
- Google Colab for model training
- MIMIC-IV v2.2 through PhysioNet

## License

This repository is for academic use. The MIMIC-IV data is subject to the [PhysioNet Credentialed Health Data License](https://physionet.org/content/mimiciv/view-license/2.2/).
