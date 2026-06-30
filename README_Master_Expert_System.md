# Photoluminescent Material AI Expert System

**AI-driven expert system for predicting Dq/B crystal field parameters and ranking Cr³⁺-doped NIR phosphor candidates using Gradient Boosting, Gaussian Process Regression, and Artificial Neural Networks.**

Developed at the Institute of Nuclear Sciences "Vinča", University of Belgrade, this repository unifies three independently developed machine learning models into a single comparative expert system for the computational discovery of near-infrared (NIR) emitting Cr³⁺-doped inorganic phosphors.

---

## Overview

The crystal field parameter **Dq/B** governs the emission wavelength of Cr³⁺-activated phosphors. Materials with Dq/B in the range **2.2–2.8** emit in the physiological transparency window (650–900 nm), relevant for bioimaging, plant-growth lighting, and night-vision applications. Experimental determination of Dq/B requires synthesis and spectroscopic characterization — a slow, resource-intensive process this system replaces with computational pre-screening from structural and chemical descriptors alone.

This repository implements and rigorously compares **three distinct machine learning paradigms** for the same prediction task, on the same underlying dataset, enabling direct evaluation of their relative strengths for materials informatics applications in the small-data regime.

---

## Machine Learning Pipeline

![AI-Driven Pipeline for Photoluminescent Material Discovery](pipeline.png)

*Five-phase methodological framework: Data Collection → Feature Engineering → Model Construction → Evaluation & Optimization → Experimental Validation.*

---

## Models Implemented

| Model | Repository | Algorithm | Key Strength |
|---|---|---|---|
| **CatBoost** | [Cr3-CatBoost-Expert-System](https://github.com/KirkaSSS/Cr3-CatBoost-Expert-System) | Gradient Boosting (symmetric decision trees) | Computational efficiency, native categorical handling, interpretable feature importance |
| **Gaussian Process** | [Cr3-GP-Expert-System](https://github.com/KirkaSSS/Cr3-GP-Expert-System) | GPR with Matérn 5/2 ARD kernel | Calibrated posterior uncertainty, principled Bayesian framework |
| **ANN (MLP)** | KirkaSSS/phD-AI | Multilayer Perceptron (2 hidden layers) | Captures continuous nonlinear descriptor interactions |

Each model is trained and validated independently on the same dataset and hold-out validation strategy, enabling direct comparison of predictive performance, computational cost, and uncertainty quantification approach.

---

## Comparative Model Performance

Cross-validated performance on 207 training compounds, with hold-out validation on 36 withheld compounds spanning all crystal field regimes (WCF, Edge, Tier 1, Edge2, SCF):

| Model | CV R² | CV MAE | CV RMSE | Uncertainty Method |
|---|---|---|---|---|
| **CatBoost** | 0.6037 | 0.1642 | 0.2288 | Ensemble σ (10×10-fold) |
| **Gaussian Process** | ~0.53 | 0.171 | 0.229 | Posterior σ (Bayesian, calibrated) |
| **ANN (MLP)** | 0.5119 | 0.1696 | 0.2296 | Ensemble σ (10×10-fold) |

CatBoost achieves the highest point-prediction accuracy, attributable to its native handling of the mixed continuous/categorical descriptor set (`SGR No.`, `beta`) and robustness to the limited training set size. The Gaussian Process model offers the most principled uncertainty quantification through its Bayesian posterior, at comparable point-prediction accuracy. The ANN, despite requiring substantially more extensive hyperparameter optimization (Bayesian search via Optuna, 50 trials) to reach competitive performance, demonstrates that gradient-based deep learning approaches can approach tree-based and kernel-based methods on small tabular materials datasets when properly regularized (RobustScaler, Dropout, L2 weight decay, Batch Normalization).

---

## Methodological Approach

### Hold-out Validation Strategy

All three models share an identical, leak-free validation protocol. From the full dataset of 243 experimentally characterized Cr³⁺-doped phosphor host lattices, 36 compounds are withheld entirely prior to any model training — selected to span all crystal field regimes (weak field, edge cases, target NIR window, strong field) rather than only the target window, ensuring a representative test of generalization across the full Dq/B range [1.17–3.43]. The remaining 207 compounds constitute the training set used for cross-validation and hyperparameter optimization.

### Dataset

The training dataset comprises 15 structural and chemical descriptors per host lattice (electronic, geometric, and structural), assembled through an exhaustive survey of the peer-reviewed literature, ICSD, and Materials Project. A full **Datasheet for Datasets** (Gebru et al. framework) documenting dataset composition, collection process, and preprocessing decisions is available in each model repository.

### Tier Classification

All three models classify candidate compositions into four tiers based on predicted Dq/B and prediction uncertainty σ:

| Tier | Condition | Priority |
|---|---|---|
| Tier 1 — Strong | Predicted Dq/B ∈ [2.2, 2.8], σ < 0.2 | Highest |
| Tier 2 — Promising | Predicted Dq/B ∈ [2.2, 2.8], σ < 0.4 | High |
| Tier 3 — Uncertain / Edge | In range but uncertain, or near boundary | Medium |
| Tier 4 — Out of range | Outside target range | Excluded |

---

## Repository Structure

This repository serves as the **central reference point** linking the three model-specific implementations. Each linked repository is self-contained with its own training script, Streamlit GUI, dataset, and documentation:

- **[Cr3-CatBoost-Expert-System](https://github.com/KirkaSSS/Cr3-CatBoost-Expert-System)** — CatBoost implementation, Streamlit app, hold-out validation
- **[Cr3-GP-Expert-System](https://github.com/KirkaSSS/Cr3-GP-Expert-System)** — Gaussian Process implementation, ARD feature relevance, Streamlit app
- **phD-AI (ANN)** — Multilayer Perceptron implementation, Optuna hyperparameter search, Streamlit app

---

## Authors

**Snežana Đurković**
ORCID: [0009-0007-6638-0682](https://orcid.org/0009-0007-6638-0682)
PhD Candidate, OMAS Group — Optical Materials and Spectroscopy
Institute of Nuclear Sciences "Vinča", University of Belgrade

*Developed under the supervision of:*
**Prof. Dr. Miroslav Dramićanin**
**Dr. Zoran Ristić**
Institute of Nuclear Sciences "Vinča", University of Belgrade

---

## Citation

If you use this work, please cite the relevant model-specific repository (CatBoost, GP, or ANN) directly, or this repository for the overall expert system framework:

```
Đurković S., Dramićanin M.D., Ristić Z. Photoluminescent Material AI Expert System:
A Comparative Machine Learning Framework for Cr³⁺ Phosphor Discovery.
OMAS Group, Institute of Nuclear Sciences Vinča, University of Belgrade, 2026.
https://github.com/KirkaSSS/Photoluminescent-Material-AI-Expert-System
```

---

## License

MIT License — free to use, modify, and distribute with attribution.
