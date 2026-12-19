# CropDoc AI 2.0 — CSEF-OOD Implementation Report

> **Innovation Implemented:** **CSEF-OOD** (*Conformal-Set Evidential Fusion with Cross-Scale Mahalanobis & Energy OOD Gating*)
> **Repository Truthfulness Note:** All baseline weights (`models/leaf_disease/best_model.pth`), fallback checkpoints (`data/processed/models/`), and raw datasets (`data/raw/MH-SoyaHealthVision/`) were preserved unmodified. Calibration parameters for CSEF-OOD are stored separately in `models/leaf_disease/csef_ood_calibration.json`.

---

## 1. Executive Summary & Architectural Integration

Prior to CSEF-OOD, CropDoc AI's leaf classification pipeline paired a temperature-scaled `ResNet-18` (`T = 1.1788`) with a heuristic binary abstention threshold (`confidence < 0.52` or `normalized_entropy > 0.78`) and projected only the top-1 class (`HEALTHY_CANOPY`, `FOLIAR_PATHOLOGY`, or `PEST_DEFOLIATION`) into singleton Subjective Logic fusion (`src/fusion/evidential.py`). This created two verified failure modes:
1. **Intra-Family Binary Abstention Waste:** Ambiguity between two foliar fungal diseases (e.g., *Soybean Rust* vs. *Septoria Brown Spot*, both belonging to `FOLIAR_PATHOLOGY`) triggered complete abstention instead of pooling belief onto `FOLIAR_PATHOLOGY`.
2. **Cross-Scale / OOD Extrapolation Vulnerability:** Submitting overhead canopy/UAV images or severely corrupted/non-foliar photos caused the softmax layer to emit overconfident wrong foliar labels that propagated into multimodal fusion.

**CSEF-OOD** resolves both gaps through five modular components while retaining `"baseline"` mode as an explicit API/dashboard fallback:

```
Leaf Photo ──▶ [Image Quality Gate] ──▶ [ResNet-18 + Temperature T=1.1788]
                                               │               │
                 ┌─────────────────────────────┘               └───────────────────────────┐
                 ▼ (512-d avgpool + logits)                                                ▼ (calibrated probs)
     [FeatureOODDetector (src/leaf/ood.py)]                                    [RAPSConformalPredictor (src/leaf/conformal.py)]
     • L2-normalized class-conditional Mahalanobis (Ledoit-Wolf)               • Split-conformal q_hat on V2 val (alpha=0.10)
     • Logit free energy E(x) = -T logsumexp(z / T)                            • Outputs C(x) ⊆ Y
                 │                                                                         │
                 │                                                                         ▼ (map_conformal_classes_to_focal_set)
                 │                                                             Canonical Subset F_leaf ⊆ Theta
                 └─────────────────────────────┬───────────────────────────────────────────┘
                                               ▼
                      [fuse_csef_ood (src/fusion/focal_sets.py) + Alignment Gate (γ)]
                      • OOD images -> full ignorance Theta (excluded from fusion)
                      • Dempster-Shafer power-set combination over 2^Theta
                      • Causal Conflict Check BEFORE Dempster normalization
                                               │
                                               ▼
                               [STRONG EVIDENCE | VERIFY | INSUFFICIENT EVIDENCE]
```

---

## 2. Implemented Modules & Files

### A. Feature-Space Mahalanobis & Energy OOD Detector — `src/leaf/ood.py`
- **`extract_penultimate_features_and_logits(model, x)`**: Extracts the 512-dimensional global average pooled embedding (`model.avgpool`) alongside raw classification logits (`model.fc`) in a single forward pass.
- **`compute_energy_score(logits, temperature=1.0)`**: Computes $E(x) = -T \log \sum_{c=1}^{K} \exp(z_c / T)$.
- **`FeatureOODDetector`**:
  - Fits per-class centroids $\mu_c$ and a Ledoit-Wolf shrunk pooled covariance precision matrix $\Sigma^{-1}$ strictly on the `MH-SoyaHealthVision` V2 **training** split (`normalize_features=True` L2 unit-sphere projection before covariance estimation).
  - Computes minimum class-conditional Mahalanobis distance $D_M(x) = \min_c \sqrt{(f(x) - \mu_c)^T \Sigma^{-1} (f(x) - \mu_c)}$.
  - Calibrates standardization moments ($\mu_M, \sigma_M, \mu_E, \sigma_E$) and 95th-quantile ID thresholds strictly on V2 **validation** (`id_fpr_quantile = 0.95`).
  - Combined score: $S_{\text{OOD}}(x) = 0.65 \cdot z_M(x) + 0.35 \cdot z_E(x)$.
  - Emits `OODAssessment` containing `mahalanobis_distance`, `energy_score`, `z_mahalanobis`, `z_energy`, `combined_ood_score`, `ood_threshold`, `is_ood`, `ood_reliability_factor`, `mode`, and `reason`.

### B. RAPS Conformal Prediction-Set Generator — `src/leaf/conformal.py`
- **`RAPSConformalPredictor`**:
  - Implements deterministic Regularized Adaptive Prediction Sets (Angelopoulos et al., ICLR 2021) calibrated exclusively on V2 held-out validation probabilities (`alpha = 0.10`, `k_reg = 1`, `lam_reg = 0.05`, finite-sample level $\lceil (n+1)(1-\alpha) \rceil / n$).
  - Uses deterministic `u_vals = 0.0` (cumulative probability mass strictly preceding the true rank plus rank penalty $\lambda_{\text{reg}} \max(0, r - k_{\text{reg}})$) and includes rank $r$ at inference while $\sum_{j < r} p_{(j)} + \lambda_{\text{reg}}\mathbb{I}[r > k_{\text{reg}}] \le \hat{q}$, allowing genuinely confident inputs ($p_{(1)} \ge \hat{q}$) to yield singleton sets instead of artificially forcing $\ge 2$ classes.
  - Emits `ConformalSetResult` (`alpha`, `target_coverage`, `q_hat`, `predicted_classes`, `set_size`, `is_singleton`, `cumulative_set_probability`, `explanation`).

### C. Canonical Hypothesis Taxonomy & Dempster-Shafer Power-Set Fusion — `src/fusion/focal_sets.py`
- **Frame of Discernment $\Theta$:** `{"HEALTHY_CANOPY", "FOLIAR_PATHOLOGY", "PEST_DEFOLIATION", "SYSTEMIC_ABIOTIC_STRESS"}`.
- **Agronomically Justified Taxonomy Mapping (`map_conformal_classes_to_focal_set`)**:
  - `Healthy_Soyabean` $\rightarrow$ `HEALTHY_CANOPY`
  - `{Soyabean_Rust, Soyabean_Frog_Leaf_Eye, Soyabean_Spectoria_Brown_Spot, Soyabean_Mosaic}` $\rightarrow$ `FOLIAR_PATHOLOGY` (all four are foliar infectious pathologies; multi-class foliar ambiguity collapses cleanly to singleton `{FOLIAR_PATHOLOGY}` rather than mixing unrelated hypotheses)
  - `Caterpillar and Semilooper Pest Attack` $\rightarrow$ `PEST_DEFOLIATION`
  - Unrelated conformal mixes (e.g., `Rust` + `Pest`) remain composite focal sets (`{FOLIAR_PATHOLOGY, PEST_DEFOLIATION}`), and 3-way overlaps across Healthy + Disease + Pest revert to full ignorance $\Theta$.
- **`fuse_csef_ood`**:
  - Assigns satellite vegetation anomalies to composite stress subsets (`{FOLIAR_PATHOLOGY, PEST_DEFOLIATION, SYSTEMIC_ABIOTIC_STRESS}`), never a single disease.
  - Gates OOD/scale-mismatched images (`ood.is_ood == True`) to full ignorance $\Theta$ before fusion so OOD imagery cannot corrupt satellite stress or trigger false healthy overrides.
  - Preserves **Asymmetric Causal Conflict Detection** prior to Dempster normalization: a stressed satellite zone (`mean_stress_score >= 0.45`) paired with an aligned `{HEALTHY_CANOPY}` focal set raises `VERIFY` + `SYSTEMIC_ABIOTIC_STRESS`.
  - Applies exact subset-intersection Dempster combination (`combine_bpa_dempster`) over $2^\Theta$ and computes pignistic probabilities (`BetP(h)`) and singleton beliefs (`Bel({h})`).

### D. Calibration Artifact & Reproducible Scripts
- **`models/leaf_disease/csef_ood_calibration.json`**: Stores fitted `FeatureOODDetector` centroids, Ledoit-Wolf precision matrix, validation z-score moments/thresholds, and `RAPSConformalPredictor` (`alpha=0.10`, `q_hat=0.9019`).
- **`src/evaluation/baseline_snapshot.py`**: Snapshots pre-modification baseline metrics into `reports/csef_ood_baseline/baseline_snapshot.json`.
- **`src/evaluation/evaluate_csef_ood.py`**: Extracts and caches embeddings (`data/cache/csef_ood_features.npz`), verifies L2 normalization vs. unnormalized Mahalanobis embeddings, evaluates OOD separation, computes conformal coverage metrics, and executes the 7-way ablation (`reports/csef_ood_evaluation/csef_ood_evaluation.json`, `seven_way_ablation.csv`, `ood_score_separation.png`).

### E. End-to-End Integration (`src/leaf/`, `src/memory/`, `src/api/`, `src/dashboard/`)
- **`src/leaf/inference.py`**: `LeafClassifierService` loads `csef_ood_calibration.json` when present, extracts base-view penultimate features and logits cleanly alongside TTA views, and populates `ood_assessment`, `conformal_set`, and `canonical_focal_set` on `LeafPredictionResult`.
- **`src/memory/service.py`**: `CropDocWorkflowService.submit_inspection(..., pipeline_mode="csef_ood")` routes to `fuse_csef_ood(...)` by default or preserves `fuse_evidence(...)` when `pipeline_mode="baseline"`.
- **`src/api/main.py`**:
  - Added `pipeline_mode: str = Form(default="csef_ood")` (`"csef_ood"` or `"baseline"`) to `POST /api/leaf/analyze` and `POST /api/fields/{field_id}/inspections`.
  - Added `GET /api/benchmarks/csef-ood` serving `reports/csef_ood_evaluation/csef_ood_evaluation.json`.
- **`src/dashboard/templates/index.html` & `src/dashboard/static/app.js`**:
  - Added Pipeline Mode selector (`CSEF-OOD` vs. `Baseline`) in Tab 4.
  - Displayed OOD status, Mahalanobis/Energy z-scores, RAPS conformal set, canonical focal hypotheses, power-set BPA $m(A)$ in Tab 5, and the 7-way ablation table in the Benchmarks tab, explicitly noting calibrated scores are distribution-relative rather than standalone true field probabilities.

---

## 3. Verification Summary

- **Unit & Integration Tests:** `.\.venv\Scripts\python.exe -m pytest -v` passed **29 / 29** tests in `49.57s`, covering all legacy unit tests plus `tests/test_csef_ood_components.py` and the expanded `tests/test_api_e2e.py` verifying both `pipeline_mode="csef_ood"`, `pipeline_mode="baseline"`, `/api/leaf/analyze`, and `/api/benchmarks/csef-ood`.
- **Live Server Verification:** Started `uvicorn src.api.main:app` on `127.0.0.1:8019` and verified `HTTP 200` on `/`, `/api/health`, and `/api/benchmarks/csef-ood`.
