# Diabetic Retinopathy QSAR Pipeline

A machine learning QSAR (Quantitative Structure-Activity Relationship) screening pipeline designed to identify potential aldose reductase inhibitors from *Tinospora cordifolia* (Gurjo) phytochemicals for diabetic retinopathy research.

## Pipeline Overview
1. **Data Curation & Binarization:** Cleans, deduplicates, and standardizes SMILES strings from `BioActivityAR.csv` (793 compounds), categorizing compounds into Actives ($\text{pIC}_{50} \ge 6.0$) and Inactives ($\text{pIC}_{50} \le 5.0$).
2. **Molecular Featurization:** Generates 1024-bit Morgan fingerprints (radius 2) using RDKit.
3. **Scaffold Splitting:** Applies an 80/20 Bemis-Murcko scaffold split to prevent structural data leakage between training and holdout test sets.
4. **Model Benchmarking & Ensemble:** Tunes and evaluates Random Forest, XGBoost, and SVC classifiers via 5-fold stratified cross-validation (optimizing for MCC, ROC-AUC, and PR-AUC), alongside a soft-voting consensus ensemble.
5. **Validation & Virtual Screening:** Verifies model robustness using a 20-iteration Y-scrambling permutation test and ranks 75 Gurjo phytochemicals (`gurjo_compiled_smiles.csv`) by predicted activity probability and Tanimoto similarity.

## Key Results
* **Best Individual Model:** SVC (`C=10`, RBF kernel) achieved a Mean CV MCC of **0.760 ± 0.091** and ROC-AUC of **0.926 ± 0.038**.
* **Consensus Ensemble:** Achieved a Mean CV MCC of **0.747 ± 0.083** and ROC-AUC of **0.937 ± 0.035**.
* **Y-Scrambling Check:** Passed with a baseline scrambled MCC of **-0.0056** ($\Delta = +0.7651$).

## Dependencies
* `rdkit`
* `scikit-learn`
* `xgboost`
* `pandas`, `numpy`, `matplotlib`, `seaborn`
