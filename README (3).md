# Photoluminescent Material AI Expert System

**AI Engine for Cr³⁺-doped NIR-emitting phosphors that predicts Dq/B values · Ranks candidates by confidence degree for experimental validation and further theoretical analysis.**

![AI-Driven Pipeline for Photoluminescent Material Discovery](pipeline.png)

---

## Models

| Model | Repository | Strength |
|---|---|---|
| **Gradient Boosting** | [Cr3-GBM-Comparison](https://github.com/KirkaSSS/Cr3-GBM-Comparison) | XGBoost, LightGBM, CatBoost comparison — independent hyperparameter optimization, 80:20 split, 10-fold CV |
| **Gaussian Process** | [Cr3-GP-Expert-System](https://github.com/KirkaSSS/Cr3-GP-Expert-System) | Calibrated Bayesian uncertainty, ARD feature relevance |
| **ANN (MLP)** | [Cr3-ANN-Expert-System](https://github.com/KirkaSSS/Cr3-ANN-Expert-System) | Nonlinear descriptor interactions, Optuna-optimized |

## Performance Summary

| Model | CV R² | CV MAE |
|---|---|---|
| Gradient Boosting (CatBoost) | 0.60 | 0.164 |
| Gaussian Process | ~0.53 | 0.171 |
| ANN | 0.51 | 0.170 |

## Tier Classification for Synthesis Recommendation

Each model ranks candidate compositions into four tiers based on predicted Dq/B and prediction uncertainty σ, guiding which candidates merit experimental synthesis effort:

| Tier | Condition | Recommendation |
|---|---|---|
| **Tier 1 — Strong** | Dq/B ∈ [2.2, 2.8], σ < 0.2 | Highest priority for synthesis |
| **Tier 2 — Promising** | Dq/B ∈ [2.2, 2.8], σ < 0.4 | Recommended for synthesis |
| **Tier 3 — Uncertain / Edge** | In range but uncertain, or near boundary | Requires further theoretical analysis before synthesis |
| **Tier 4 — Out of range** | Outside target NIR window | Excluded from synthesis pipeline |

Each model repository includes an interactive **Streamlit GUI** for uploading candidate compositions and obtaining Tier-ranked predictions with uncertainty estimates.

## Methodology

243 experimentally characterized Cr³⁺-doped phosphors → 207 training / 36 hold-out validation (spanning WCF, Edge, Tier 1, SCF regimes) → Tier 1–4 candidate ranking by predicted Dq/B and uncertainty.

## Authors

**Snežana Đurković** · ORCID: [0009-0007-6638-0682](https://orcid.org/0009-0007-6638-0682)
**Prof. Dr. Miroslav Dramićanin** · **Dr. Zoran Ristić**
OMAS Group, Institute of Nuclear Sciences "Vinča", University of Belgrade

## License

MIT License
