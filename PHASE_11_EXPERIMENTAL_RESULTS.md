# Phase 11 — Controlled Experimental Results

> **Evaluation Protocol:** Frozen calibrations (`csef_ood_calibration.json` v1 threshold `1.4165`, `csef_ood_v2_calibration.json` v2 threshold `1.5982` calibrated strictly on Val via `calibrate_ood_v2.py`). UAV evaluation uses **`disjoint_uav_400`** sampled cleanly (`seed=202611`) from the `2,442` UAV images excluded from `uav_canopy_400`.

---

## 1. Validation-Only OOD Threshold Selection (`val_only_calibration_report.json`)

Evaluated strictly on `validation` (`n = 423`, 11 dates) and Val-derived jitter (`+25%` brightness, `-15%` contrast) / corruptions without accessing Test or UAV:

| Val-Only Candidate Rule | Threshold | Val ID FPR | Worst Val Date ($n \ge 10$) FPR | Val Jitter FPR | Val Blur TPR | Val Noise TPR | Val Non-Foliar TPR | Selected? |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| `C0_global_val_q95_v1` | `1.4165` | `0.0520` | `0.1000` | `0.0827` | `1.0000` | `0.9905` | `1.0000` | Reference v1 |
| **`C1_date_balanced_val_q95`** | **`1.5982`** | **`0.0189`** | `0.1000` | **`0.0544`** | `1.0000` | `0.9740` | `1.0000` | **Selected (Fallback)** |
| `C2_date_balanced_val_q97` | `1.7885` | `0.0095` | `0.1000` | `0.0331` | `1.0000` | `0.9645` | `1.0000` | — |
| `C3_val_global_q98` | `1.5968` | `0.0213` | `0.1000` | `0.0544` | `1.0000` | `0.9740` | `1.0000` | — |
| `C4_val_date_q95_envelope_p90` | `1.9637` | `0.0095` | `0.1000` | `0.0236` | `1.0000` | `0.9243` | `1.0000` | — |

*Note:* None of C0–C4 satisfied every simultaneous hard constraint (`min_val_ood_tpr >= 0.98` failed at `0.9740` on $\sigma=55$ Val Gaussian noise), so the script fell back as designed to `C1_date_balanced_val_q95` (`1.5982`), weighting each Val sample by $1 / n_{\text{date}}$.

---

## 2. Underlying Classifier & Conformal Baseline (Unchanged Across v1/v2)

- **V2 Held-Out Test (`N = 414`):** Point Accuracy = **`0.6836`**, Macro-F1 = **`0.6758`**.
- **RAPS Conformal Set ($\alpha = 0.10, \hat{q} = 0.9019$):** Empirical Test Coverage = **`0.9227`** (`95% CI [0.8929, 0.9447]`), Average Set Size = **`2.111`**, Canonical Family Coverage = **`0.9855`**.

---

## 3. Five-Way System Comparison (`N = 414` ID Test + `400` Disjoint UAV + `60` Conflict + `379` Diseased Negative Control)

**AURC Exact Mathematical Definition:** Let $c_i$ be decision confidence (`0.0` if abstained/OOD-flagged) and full-population risk indicator $e_i = 0$ iff answered AND dominant canonical hypothesis matches true family, else $e_i = 1$ (penalizing abstentions as $1.0$). Sorted descending by $c_i$, $\text{AURC} = \int_{1/N}^1 R(\text{cov})\,d\text{cov}$ via trapezoidal rule. Both model-specific (`aurc_full_pop`) and identical external `max_p` ranking (`aurc_shared_maxp_full_pop`) are reported:

| Pipeline Variant | Answered Cov | Answered Fam Acc [95% CI] | Answered Error | Full-Pop Risk | AURC (Full) | AURC (`max_p`) | ID OOD FPR | Disjoint UAV Rej | Conflict Recall (`60`) | Diseased FP (`379`) | Cached Batch (ms) |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `1_original_baseline` | `0.7464` | `0.8997` `[0.861, 0.928]` | **`0.1003`** | `0.3285` | `0.0767` | `0.0908` | `0.2536` | `0.8275` | **`60/60`** | `0` | `190.2` |
| `2_csef_ood_v1` | `0.8865` | `0.8856` `[0.849, 0.914]` | `0.1144` | `0.2150` | `0.0592` | `0.0753` | `0.1135` | **`1.0000`** | `55/60` | `0` | `109.3` |
| `3_csef_ood_conflict_v2_only` | `0.8865` | `0.8856` `[0.849, 0.914]` | `0.1144` | `0.2150` | `0.0592` | `0.0753` | `0.1135` | **`1.0000`** | **`60/60`** | **`0`** | `107.5` |
| `4_csef_ood_ood_v2_only` | `0.9348` | `0.8863` `[0.851, 0.914]` | `0.1137` | `0.1715` | `0.0536` | `0.0719` | **`0.0652`** | **`1.0000`** | `55/60` | `0` | `106.3` |
| **`5_complete_csef_ood_v2`** | **`0.9348`** | `0.8863` `[0.851, 0.914]` | `0.1137` | **`0.1715`** | **`0.0536`** | **`0.0719`** | **`0.0652`** | **`1.0000`** | **`60/60`** | **`0`** | `107.6` |

### Why AURC & Coverage Improve While Answered-Only Error Increases (`0.1003 → 0.1137`)
Baseline abstained on `105` samples (`0.7464` coverage), causing high full-population risk (`0.3285`). Complete CSEF-OOD v2 reduces abstentions/OOD rejections to just `27 / 414` (`0.9348` coverage), recovering `+78` net borderline samples (mostly ambiguous foliar-disease pairs collapsed onto `FOLIAR_PATHOLOGY`) whose marginal accuracy (~`83%`) slightly trails the easiest `74.6%` core, increasing answered-subset error by `+1.34 pts` while slashing full-population error by **`-15.70 pts`** and reducing `AURC` under both `conf_dec` (`-30.1%`) and shared `max_p` (`-20.8%`).

---

## 4. Frozen OOD Detector Domain Comparison (v1 `1.4165` vs. v2 `1.5982`)

| Domain | AUROC | AUPR | FPR@95%TPR | v1 TPR@1.4165 [95% CI] | v2 TPR@1.5982 [95% CI] |
|---|---:|---:|---:|---|---|
| **ID V2 Test (`n=414`)** *(Lower FPR is better)* | — | — | — | FPR **`0.1135`** `[0.0865, 0.1477]` | FPR **`0.0652`** `[0.0452, 0.0932]` |
| **ID Photometric Jitter (`n=414`)** *(Lower FPR is better)* | — | — | — | FPR **`0.2391`** | FPR **`0.1643`** |
| **Disjoint Real UAV (`n=400`, zero overlap)** | `1.0000` | `1.0000` | `0.0000` | **`1.0000`** `[0.9905, 1.0000]` | **`1.0000`** `[0.9905, 1.0000]` |
| **Original UAV Canopy (`n=400`)** | `1.0000` | `1.0000` | `0.0000` | **`1.0000`** `[0.9905, 1.0000]` | **`1.0000`** `[0.9905, 1.0000]` |
| **Blur + Darkness (`n=414`)** | `1.0000` | `1.0000` | `0.0000` | **`1.0000`** `[0.9908, 1.0000]` | **`1.0000`** `[0.9908, 1.0000]` |
| **Gaussian Noise $\sigma=55$ (`n=414`)** | `0.9962` | `0.9968` | `0.0097` | **`0.9903`** `[0.9754, 0.9962]` | **`0.9879`** `[0.9720, 0.9948]` *(1 more miss)* |
| **Synthetic Non-Foliar (`n=200`)** | `1.0000` | `1.0000` | `0.0000` | **`1.0000`** `[0.9812, 1.0000]` | **`1.0000`** `[0.9812, 1.0000]` |

---

## 5. Date-Wise & Class-Wise Breakdown (`2_csef_ood_v1` vs. `5_complete_csef_ood_v2`)

### By Collection Date (Test `N = 414`)
- `20230902` (`n=35`, Healthy): v1 OOD FPR `0.0000`, Fam Acc `1.000` $\rightarrow$ v2 OOD FPR **`0.0000`**, Fam Acc `1.000`
- `20240823` (`n=6`): v1 FPR `0.3333` $\rightarrow$ v2 FPR `0.3333`
- **`20240902` (`n=67`)**: v1 OOD FPR `0.2537` (Cov `0.7463`) $\rightarrow$ v2 OOD FPR **`0.1045`** (Cov `0.8955`, Fam Acc `0.9000`)
- **`20240905` (`n=24`)**: v1 OOD FPR `0.1250` $\rightarrow$ v2 OOD FPR **`0.0417`** (Cov `0.9583`, Fam Acc `0.7826`)
- **`20240906` (`n=45`)**: v1 OOD FPR `0.2222` $\rightarrow$ v2 OOD FPR **`0.1333`** (Cov `0.8667`, Fam Acc `0.8718`)
- `20240910` (`n=25`): FPR `0.0400` $\rightarrow$ `0.0400`
- `20240915` (`n=1`): FPR `1.0000` $\rightarrow$ `1.0000`
- `20240926` (`n=64`): FPR `0.0781` $\rightarrow$ **`0.0625`**
- `20240927` (`n=147`): FPR `0.0544` $\rightarrow$ **`0.0340`** (Cov `0.9660`)

### By Class (Test `N = 414`)
- `Caterpillar and Semilooper Pest Attack` (`n=88`): v1 OOD FPR `0.0909`, Fam Acc `0.5125` $\rightarrow$ v2 FPR **`0.0682`**, Fam Acc `0.5000` *(weakest class; pest-vs-fungal visual confusion remains the primary accuracy bottleneck)*
- `Healthy_Soyabean` (`n=35`): FPR `0.0000`, Fam Acc `1.0000` (identical)
- `Soyabean_Frog_Leaf_Eye` (`n=23`): FPR `0.0000`, Fam Acc `1.0000`
- `Soyabean_Mosaic` (`n=103`): FPR `0.1650` $\rightarrow$ **`0.1068`** (Fam Acc `0.9783`)
- `Soyabean_Rust` (`n=127`): FPR `0.0787` $\rightarrow$ **`0.0394`** (Fam Acc `0.9918`)
- `Soyabean_Spectoria_Brown_Spot` (`n=38`): FPR `0.3158` $\rightarrow$ **`0.1316`** (Cov `0.8684`, Fam Acc `1.0000`)

---

## 6. Latency Separation (Cached Arithmetic vs. End-to-End Image Inference)

- **Cached Vector Post-CNN Fusion (`src/evaluation/evaluate_phase11.py` across 874 ID/OOD/conflict scenarios):** `107.6 ms` total batch (`~0.12 ms/scenario`).
- **True End-to-End Single-Image Inference (`LeafClassifierService.predict(..., calibration_version="v2")`, 5 images):**
  - **With Layer-4 Grad-CAM:** **`878.6 ms`** mean (`[928.9, 973.0, 999.2, 714.2, 777.9] ms`).
  - **Without Grad-CAM:** **`660.2 ms`** mean (`[287.6, 853.9, 865.1, 636.0, 658.6] ms`).
