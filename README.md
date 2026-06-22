# 🧬 Biomedical AI Portfolio

Five end-to-end machine-learning projects across medical signals, imaging, NLP,
and tabular clinical data — built with **real datasets** and **honest,
clinically-meaningful evaluation** (no leaked train/test splits, documented
limitations, rigor over inflated numbers).

## Projects

| # | Project | Domain | Data | Method | Headline result |
|---|---------|--------|------|--------|-----------------|
| 1 | [ECG Arrhythmia & Diagnostic Classification](https://github.com/mariohehu/ecg-arrhythmia-classifier) | Signals (1D) | MIT-BIH · PTB-XL | 1D SE-ResNet, RR features, focal loss | **PTB-XL macro-AUC 0.93** (SOTA-level) · MIT-BIH inter-patient macro-F1 0.32 (honest) |
| 2 | [Brain Tumor Segmentation](https://github.com/mariohehu/brain-tumor-segmentation) | Imaging (2D) | LGG MRI (real) | Attention U-Net | **Dice 0.88** (patient-level split) |
| 3 | [Drug-Drug Interaction Checker](https://github.com/mariohehu/drug-interaction-checker) | NLP | SemEval DDI-2013 | BioBERT NER + R-BERT relation extraction | **Macro-F1 0.74** · NER F1 0.96 |
| 4 | [Patient Readmission Prediction](https://github.com/mariohehu/patient-readmission-prediction) | Tabular | UCI Diabetes 130-hospitals | XGBoost + SHAP | ROC-AUC 0.67 + **fairness · calibration · decision-curve** |
| 5 | [Wearable Health Dashboard](https://github.com/mariohehu/wearable-health-dashboard) | Time-series | Synthetic wearable | HistGradientBoosting anomaly detection | **F1 0.92** (per-type eval) |

## What makes this portfolio different

- **Real data** — MIT-BIH, PTB-XL, LGG MRI, UCI Diabetes (130 hospitals), SemEval DDI-2013.
- **Honest evaluation** — inter-patient / patient-level splits (not the leaky "99% accuracy" random splits common online); limitations stated openly.
- **Clinical rigor** — subgroup fairness, probability calibration, net-benefit decision curves, per-class analysis, model comparisons.
- **Engineering** — unit tests, inference CLIs, saved models, reproducible pipelines (including **free Kaggle-GPU** runs where CPU wasn't enough).
- **Breadth** — CNNs, U-Net, transformers/NLP, gradient boosting, anomaly detection.

## Tech stack

Python · PyTorch · scikit-learn · XGBoost / LightGBM · Transformers (BioBERT) ·
SHAP · pandas / NumPy · pytest. Trained on CPU and free Kaggle GPU (Tesla P100).

## Repository map

Each project is a self-contained repo with its own README, results, trained
model, tests, and reproduction instructions:

- 🫀 [`ecg-arrhythmia-classifier`](https://github.com/mariohehu/ecg-arrhythmia-classifier)
- 🧠 [`brain-tumor-segmentation`](https://github.com/mariohehu/brain-tumor-segmentation)
- 💊 [`drug-interaction-checker`](https://github.com/mariohehu/drug-interaction-checker)
- 🏥 [`patient-readmission-prediction`](https://github.com/mariohehu/patient-readmission-prediction)
- ⌚ [`wearable-health-dashboard`](https://github.com/mariohehu/wearable-health-dashboard)

---
*Datasets are not redistributed here; each repo documents how to obtain them.
Results reflect honest, reproducible evaluation protocols.*
