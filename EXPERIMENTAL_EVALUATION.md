# CropDoc AI 2.0 — CSEF-OOD Experimental Evaluation & Ablation Report

> **Scientific Integrity Statement:** All reported metrics are directly observed outputs from `reports/csef_ood_baseline/baseline_snapshot.json` and `reports/csef_ood_evaluation/csef_ood_evaluation.json`. Unlabeled overhead UAV folders (`Soyabean_UAV-Based_Image_Dataset`, 4 classes) were treated **strictly as out-of-scale OOD negative test inputs** and **never** as labeled disease ground truth. All negative findings and covariate-shift gaps are reported without omission.

---

## 1. Immutable Pre-Modification Baseline (`models/leaf_disease/best_model.pth`)

Evaluated via `.\.venv\Scripts\python.exe -u -m src.evaluation.baseline_snapshot` on date-grouped `MH-SoyaHealthVision` Leaf V2 splits (`T = 1.1788`, binary abstention `conf < 0.52` or `norm_entropy > 0.78`):

| Split | Images | Acc (All) | Macro-F1 (All) | Canonical Family Acc | ECE | Coverage | Abstention Rate | Acc (Answered) | Family Acc (Answered) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **V2 Validation** | 423 | 0.7139 | 0.6977 | 0.8605 | 0.0327 | 0.7754 | 0.2246 | 0.7957 | 0.8963 |
| **V2 Held-Out Test** | 414 | **0.6836** | **0.6758** | **0.8575** | 0.0372 | **0.7464** | **0.2536** | **0.7832** | **0.8900** |

### Per-Class V2 Held-Out Test Breakdown (`n = 414`)
- `Healthy_Soyabean` (`n=35`): Precision `1.000`, Recall `1.000`, F1 `1.000`
- `Caterpillar and Semilooper Pest Attack` (`n=88`): Precision `0.628`, Recall `0.807`, F1 `0.706`
- `Soyabean_Mosaic` (`n=103`): Precision `0.871`, Recall `0.592`, F1 `0.705`
- `Soyabean_Rust` (`n=127`): Precision `0.604`, Recall `0.709`, F1 `0.652`
- `Soyabean_Frog_Leaf_Eye` (`n=23`): Precision `0.647`, Recall `0.478`, F1 `0.550`
- `Soyabean_Spectoria_Brown_Spot` (`n=38`): Precision `0.500`, Recall `0.395`, F1 `0.441`

Notice that **exact fine-grained pathology separation is the hard bottleneck** (39.5%–70.9% recall among the four foliar pathologies), while canonical pathology-family accuracy reaches `0.8575` (`0.8900` when answered). Baseline fusion on aligned V2 test pairs (`n = 414`) emitted `190` `STRONG EVIDENCE` and `224` `VERIFY` (`coverage = 1.0`, `hypothesis_accuracy_on_answered = 0.8889`).

---

## 2. Independent Verification of Mathematical Assumptions

### A. Feature Normalization for Mahalanobis Distance
Tested on `n=423` ID V2 validation vs. `uav_canopy_400` (`400` real 4K UAV overhead canopy photos from `MH-SoyaHealthVision`):
- On validation-vs-UAV alone, both `normalize=True` (L2 unit sphere) and `normalize=False` reached `AUROC = 1.0`, `AUPR = 1.0`.
- Across the full OOD suite, **`normalize_features=True` was selected** because it improved combined UAV `AUROC` (`1.0000` vs. `0.9986` unnormalized) and Mahalanobis-only UAV `AUROC` (`1.0000` vs. `0.9884`), and cut UAV `FPR@95%TPR` to `0.0000` (vs. `0.0072`).
- **Observed Covariate-Shift Tradeoff (Reported Honestly):** At the V2 validation 95th-quantile threshold (`id_fpr_quantile = 0.95`, nominal 5% val FPR), the actual held-out V2 test false-positive OOD rate was **`0.1135` (11.35%)** for L2-normalized embeddings vs. **`0.0821` (8.21%)** unnormalized. This gap reflects genuine date-grouped shift between validation collection dates and test collection dates in `MH-SoyaHealthVision`.

### B. OOD Detection Performance Across Four Genuine / Stress OOD Domains
Evaluated with L2-normalized features fitted strictly on V2 Train (centroids + Ledoit-Wolf shrinkage covariance) and V2 Val thresholds (`weight_mahal = 0.65`, `weight_energy = 0.35`) against `414` held-out ID test photos:

| OOD Test Domain | Detector | AUROC | AUPR | FPR@95%TPR | FPR@90%TPR | TPR at Val-95 Thr |
|---|---|---:|---:|---:|---:|---:|
| **UAV Overhead Canopy (`n=400`)** | Mahalanobis Only | **1.0000** | **1.0000** | **0.0000** | **0.0000** | — |
| *(Cross-scale domain shift)* | Energy Only | 0.9322 | 0.9271 | 0.3188 | 0.2391 | — |
| | **Combined (0.65M + 0.35E)** | **1.0000** | **1.0000** | **0.0000** | **0.0000** | **1.0000** |
| **Severe Blur + Darkness (`n=414`)** | Mahalanobis Only | 1.0000 | 1.0000 | 0.0000 | 0.0000 | — |
| *(Radius 6.0 blur + 0.25x gain)* | Energy Only | 1.0000 | 1.0000 | 0.0000 | 0.0000 | — |
| | **Combined** | **1.0000** | **1.0000** | **0.0000** | **0.0000** | **1.0000** |
| **Gaussian Noise Corruption (`n=414`)** | Mahalanobis Only | **0.9988** | **0.9989** | **0.0000** | **0.0000** | — |
| *($\sigma = 65$ pixel noise)* | Energy Only | 0.6647 | 0.6151 | 0.7174 | 0.6232 | — |
| | **Combined** | 0.9962 | 0.9968 | 0.0097 | 0.0000 | **0.9903** |
| **Synthetic Non-Foliar Texture (`n=200`)** | Mahalanobis Only | **1.0000** | **1.0000** | **0.0000** | **0.0000** | — |
| *(Soil/concrete/sky gradients)* | Energy Only | 0.5174 | 0.3238 | 0.7971 | 0.7778 | — |
| | **Combined** | **1.0000** | **1.0000** | **0.0000** | **0.0000** | **1.0000** |

**Key Ablation Finding (OOD):** Energy-only OOD detection **fails severely** on Gaussian noise (`AUROC = 0.6647`, `FPR95 = 0.7174`) and synthetic non-foliar textures (`AUROC = 0.5174`, `FPR95 = 0.7971`, near-random guessing) because linear classifier logits can remain spiky on meaningless spatial textures. Adding class-conditional Mahalanobis distance in penultimate embedding space resolves this failure completely (`AUROC >= 0.9962`, `TPR >= 0.9903` across all four OOD domains).

---

## 3. RAPS Conformal Calibration & Canonical Hypothesis Collapse (`n = 414` Test)

Calibrated strictly on V2 Validation (`n = 423`, `k_reg = 1`, `lam_reg = 0.05`, deterministic `u_vals = 0.0`) and evaluated on held-out V2 Test (`n = 414`):

| Setting | Target Coverage | $\hat{q}$ | Empirical Test Coverage [95% Wilson CI] | Avg Set Size | Exact Singleton Rate | Canonical Family Coverage | Canonical Singleton Collapse Rate |
|---|---:|---:|---|---:|---:|---:|---:|
| **$\alpha = 0.10$ (Deployed)** | **0.90** | `0.9019` | **0.9227** `[0.8929, 0.9447]` | `2.111` | `0.3188` | **0.9855** | **0.4928** |
| $\alpha = 0.15$ | 0.85 | `0.7536` | `0.8502` `[0.8127, 0.8814]` | `1.587` | `0.5000` | `0.9565` | `0.7053` |

### Class-Wise Test Coverage ($\alpha = 0.10$)
- `Healthy_Soyabean` (`n=35`): Coverage **`1.0000`**, Avg Set Size `1.086`
- `Caterpillar and Semilooper Pest Attack` (`n=88`): Coverage **`0.9659`**, Avg Set Size `1.739`
- `Soyabean_Rust` (`n=127`): Coverage **`0.9528`**, Avg Set Size `2.244`
- `Soyabean_Mosaic` (`n=103`): Coverage **`0.8738`**, Avg Set Size `2.330`
- `Soyabean_Spectoria_Brown_Spot` (`n=38`): Coverage **`0.8684`**, Avg Set Size `2.737`
- `Soyabean_Frog_Leaf_Eye` (`n=23`): Coverage **`0.7826`**, Avg Set Size `2.348`

**Interpretation & Limitation:** Marginal finite-sample coverage (`0.9227 >= 0.90` at $\alpha = 0.10$, and `0.8502 >= 0.85` at $\alpha = 0.15$) holds on the V2 date-grouped test split, and mapping conformal sets onto canonical pathology hypotheses collapses multi-class fungal sets into actionable singleton `{FOLIAR_PATHOLOGY}` beliefs in **49.28%** of all test cases (rising from 31.88% raw exact-class singletons) with **98.55%** canonical hypothesis coverage. However, marginal conformal guarantees do **not** guarantee identical class-conditional coverage on minority/hard classes (`Frog_Leaf_Eye = 78.26%` vs. `Healthy = 100.0%`), nor under unseen field illumination/farm shifts outside `MH-SoyaHealthVision`.

---

## 4. Seven-Way System Ablation (`414` ID + `200` UAV OOD + `60` Causal Conflict)

All seven pipeline variants were run under identical alignment (`gamma_total` with `gdd_difference=12.0`), satellite, weather, and test inputs (`src/evaluation/evaluate_csef_ood.py`):

| Variant | ID Coverage | ID Family Acc (Answered) [95% CI] | ID Error (Answered) | UAV OOD Rejection | UAV False Healthy | Causal Conflicts Preserved | AURC (ID) | Batch Runtime (ms) |
|---|---:|---|---:|---:|---:|---:|---:|---:|
| `1_baseline_binary_abstain` | `0.7464` | `0.8997` `[0.8611, 0.9284]` | `0.1003` | `0.7650` | `0.0` | **`60/60`** | `0.0767` | `256.1` |
| `2_mahalanobis_ood_only` | `0.6739` | **`0.9104`** `[0.8711, 0.9386]` | `0.0896` | **`1.0000`** | `0.0` | **`60/60`** | `0.0988` | `271.0` |
| `3_energy_ood_only` | `0.7440` | `0.8994` `[0.8607, 0.9282]` | `0.1006` | `0.6200` | `0.0` | **`60/60`** | `0.0776` | `265.5` |
| `4_combined_ood_baseline_fusion` | `0.6981` | `0.9066` `[0.8675, 0.9350]` | `0.0934` | **`1.0000`** | `0.0` | **`60/60`** | `0.0901` | `275.5` |
| `5_raps_without_ood` | **`1.0000`** | `0.8792` `[0.8443, 0.9072]` | `0.1208` | `0.0000` | `0.0` | `55/60` | **`0.0515`** | `172.2` |
| `6_ood_plus_raps_leaf_only` | `0.8841` | `0.8689` `[0.8304, 0.8996]` | `0.1311` | **`1.0000`** | `0.0` | `0/60` | `0.1250` | `82.4` |
| **`7_complete_csef_ood`** | **`0.8865`** | `0.8856` `[0.8489, 0.9142]` | `0.1144` | **`1.0000`** | `0.0` | `55/60` | **`0.0592`** | `164.4` |

### Critical Comparative Analysis & Negative / Tradeoff Findings
1. **Coverage + Risk-Coverage (`AURC`) Gain Over Baseline:** Complete CSEF-OOD increases actionable ID coverage by **+14.01 percentage points** (`0.7464` $\rightarrow$ `0.8865`) while reducing selective Risk-Coverage `AURC` by **22.8%** (`0.0767` $\rightarrow$ `0.0592`) because ambiguous foliar-disease pairs collapse onto `FOLIAR_PATHOLOGY` rather than triggering binary abstention.
2. **Cross-Scale OOD Protection:** Adding RAPS without OOD gating (`5_raps_without_ood`) drops UAV OOD rejection to **`0.0000` (0%)**—confirming that conformal sets alone blindly emit large label sets on out-of-scale aerial imagery. Adding Mahalanobis+Energy OOD gating restores **`1.0000` (100%)** UAV scale-mismatch rejection (vs. `0.7650` baseline heuristic entropy and `0.6200` energy-only).
3. **Why `7_complete_csef_ood` Preserved `55/60` (91.7%) vs. `60/60` Causal Conflicts (Error Analysis):** On V2 test `Healthy_Soyabean` (`n = 35`), RAPS at $\alpha = 0.10$ had average set size `1.086` (`~3/35` borderline Healthy leaf images yielded a 2-class set rather than singleton `{Healthy_Soyabean}`). Consequently, `leaf_focal_set` was a non-singleton composite set instead of `frozenset(["HEALTHY_CANOPY"])`, so the explicit healthy-vs-stressed causal conflict flag did not fire on those repeated samples (all such cases still conservatively returned `VERIFY`, not `HEALTHY_CANOPY`, preventing false healthy claims). Meanwhile, `6_ood_plus_raps_leaf_only` caught **`0/60`** causal conflicts because unimodal leaf inference lacks satellite canopy context.
4. **Accuracy vs. Coverage Tradeoff:** `2_mahalanobis_ood_only` achieved the highest answered accuracy (`0.9104`) only by abstaining on nearly a third of all ID images (`coverage = 0.6739`), yielding worse `AURC` (`0.0988`). Complete CSEF-OOD balances high coverage (`0.8865`) with low risk (`AURC = 0.0592`) and `100%` OOD scale rejection.
5. **Inference Latency:** Complete CSEF-OOD averaged `164.4 ms` across the full ablation batch (`0.24 ms/sample` on cached vectors/probabilities; single-image end-to-end REST inference remains dominated by ResNet-18 + Grad-CAM forward/backward passes).

---

## 5. Reproducibility Artifacts

- Scripts: `src/evaluation/baseline_snapshot.py`, `src/evaluation/evaluate_csef_ood.py`
- JSON / CSV Outputs: `reports/csef_ood_baseline/baseline_snapshot.json`, `reports/csef_ood_evaluation/csef_ood_evaluation.json`, `reports/csef_ood_evaluation/seven_way_ablation.csv`, `reports/csef_ood_evaluation/ood_score_separation.png`
- Fitted Calibration File: `models/leaf_disease/csef_ood_calibration.json`
- Pytest Verification (`.\.venv\Scripts\python.exe -m pytest -v`): `29 passed, 0 failed` (`tests/test_csef_ood_components.py` and `tests/test_api_e2e.py`).
