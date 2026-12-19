# Phase 10 — Independent Scientific Audit of CSEF-OOD

> **Audit Scope & Policy:** Conducted strictly read-only against existing repository source code, raw manifests, saved checkpoints (`models/leaf_disease/best_model.pth`), calibration files (`models/leaf_disease/csef_ood_calibration.json`), and evaluation caches (`data/cache/csef_ood_features.npz`). Zero source files, model weights, or datasets were modified during this audit.

---

## 1. Executive Summary & Audit Verdict

An independent reproduction and forensic audit of **CSEF-OOD** confirms that **all headline quantitative metrics are bit-for-bit reproducible** from `src/evaluation/baseline_snapshot.py` and `src/evaluation/evaluate_csef_ood.py`. However, deeper inspection uncovered **four concrete methodological vulnerabilities and reporting clarifications** that must be understood honestly before claiming research novelty or clinical/agronomic readiness:

| Audit Area | Verified Finding | Severity | Companion Report |
|---|---|---|---|
| **1. Reproduction & Runtime Scope** | All classification, OOD, RAPS, and 7-way ablation numbers reproduce identically; however, CSV `runtime_ms` (`171.7 ms`) measures cached 674-vector batch arithmetic (`~0.25 ms/sample`), whereas actual end-to-end single-image REST/inference takes **`910.0 ms`** (`652.1 ms` without Grad-CAM). | Moderate (Documentation clarification) | This report |
| **2. UAV Subset Overlap & Normalization Selection Peeking** | `evaluate_csef_ood.py` used `uav_f[:200]` inside the 7-way ablation (a 100% subset of `uav_canopy_400`), AND picked `normalized_L2` over `unnormalized` by comparing `uav_canopy_400` AUROC (`1.0` vs `0.9986`) which uses `test_f` as negatives. Crucially, auditing a **completely disjoint `300`-image UAV sample** from the remaining `2,442` UAV images still yields **`AUROC = 1.0000`, `TPR@Val95 = 1.0000`**. | Low–Moderate (Protocol hygiene) | This report (§3–§4) |
| **3. 5/60 Missed Causal Conflicts** | All 5 missed conflict slots come from 3 unique `Healthy_Soyabean` photos (`test_index = 106, 109, 114`) with `P(Healthy) = 0.774–0.818` where RAPS (`q_hat = 0.9019`) included runner-up pest (`Caterpillar`), collapsing Dempster intersection onto `PEST_DEFOLIATION` instead of triggering causal conflict (`VERIFY` + `SYSTEMIC_ABIOTIC_STRESS`). | Actionable (Fix verified `60/60`, `0/379` false conflicts) | [`CAUSAL_CONFLICT_ERROR_ANALYSIS.md`](CAUSAL_CONFLICT_ERROR_ANALYSIS.md) |
| **4. 11.35% ID Test OOD FPR & Camera/Date Confounding** | EXIF metadata reveals **`Healthy_Soyabean` (`2023`, `samsung SM-A135F`)** is hardware- and year-confounded against **`2024` diseased leaves (`samsung Galaxy F34 5G`)**. Furthermore, Val dates skew toward late Sep 2024 (`20240916–28`), whereas early-Sep Test dates (`20240902` FPR `25.37%`, `20240906` FPR `22.22%`) experience domain drift. | High (External validity limit) | [`DATE_SHIFT_ROBUSTNESS.md`](DATE_SHIFT_ROBUSTNESS.md) |
| **5. Conformal Non-Exchangeability** | Overall test coverage holds (`0.9227 >= 0.90` at $\alpha=0.10$), yet date-level coverage drops to `0.8444` (`20240906`) and class coverage drops to `0.7826` (`Soyabean_Frog_Leaf_Eye`, $n=23$). Mondrian class-conditional conformal sets hurt `Mosaic` (`0.7767`) and inflated set sizes (`3.3–4.1`). | Moderate (Claim boundary) | [`CONFORMAL_VALIDITY_AUDIT.md`](CONFORMAL_VALIDITY_AUDIT.md) |
| **6. AURC Decomposition** | Full-population AURC treats abstentions as `risk = 1.0`. Baseline discarded `105` samples (`80/105` had *correct* top-1 canonical family!), creating `0.3285` full-population error; CSEF-OOD drops full-pop error to `0.2150` (`AURC: 0.0767 → 0.0592`), even under identical ranking scalars (`max_p: 0.0908 → 0.0753`). However, `BetP` sorts *within* answered samples slightly worse (`0.0454` vs `0.0262`). | Moderate (Interpretation nuance) | [`AURC_METHODOLOGY_AUDIT.md`](AURC_METHODOLOGY_AUDIT.md) |

---

## 2. Independent Verification of All Reported Numbers

Re-running `.\.venv\Scripts\python.exe -u -m src.evaluation.baseline_snapshot` and `.\.venv\Scripts\python.exe -u -m src.evaluation.evaluate_csef_ood` confirmed exact numerical equivalence across all stored artifacts:

| Metric | Stored Reports | Independent Audit Run | Match? |
|---|---:|---:|---|
| Baseline Val Acc / Cov / Ans Acc (`n=423`) | `0.7139` / `0.7754` / `0.7957` | `0.7139` / `0.7754` / `0.7957` | Exact |
| Baseline Test Acc / Macro-F1 / Cov (`n=414`) | `0.6836` / `0.6758` / `0.7464` | `0.6836` / `0.6758` / `0.7464` | Exact |
| Normalized L2 ID Test FPR@Val95 (`n=414`) | `0.1135` | `0.1135` | Exact |
| Unnormalized ID Test FPR@Val95 (`n=414`) | `0.0821` | `0.0821` | Exact |
| OOD Combined AUROC (`uav_400`, `blur_414`, `noise_414`, `nonfoliar_200`) | `1.0`, `1.0`, `0.9962`, `1.0` | `1.0`, `1.0`, `0.9962`, `1.0` | Exact |
| RAPS $\alpha=0.10$ Coverage / Set Size / Singleton / Fam Cov / Fam Collapse | `0.9227` / `2.111` / `0.3188` / `0.9855` / `0.4928` | `0.9227` / `2.111` / `0.3188` / `0.9855` / `0.4928` | Exact |
| RAPS $\alpha=0.15$ Coverage / Set Size / Singleton / Fam Cov / Fam Collapse | `0.8502` / `1.587` / `0.5000` / `0.9565` / `0.7053` | `0.8502` / `1.587` / `0.5000` / `0.9565` / `0.7053` | Exact |
| `7_complete_csef_ood` ID Cov / Fam Acc / UAV Rej / Conflicts / AURC | `0.8865` / `0.8856` / `1.0000` / `55/60` / `0.0592` | `0.8865` / `0.8856` / `1.0000` / `55/60` / `0.0592` | Exact |

### Discrepancies Identified Between Documentation and Underlying Runtime
1. **Runtime Meaning:** `IMPLEMENTATION_REPORT.md` & `EXPERIMENTAL_EVALUATION.md` noted `164.4 ms` batch runtime (`171.7 ms` in reproduction run) for cached embeddings/probabilities (`674` samples $\rightarrow \approx 0.25\text{ ms}$ post-CNN fusion overhead). Direct benchmarking of `LeafClassifierService.predict()` on 5 real images shows end-to-end CPU/GPU image inference averages **`910.0 ms`** (`[1014.9, 992.6, 1014.4, 796.8, 731.4] ms`) with Layer-4 Grad-CAM enabled, and **`652.1 ms`** (`[245.1, 883.7, 836.1, 639.3, 656.3] ms`) without Grad-CAM.
2. **Test-Set Model Selection Peeking (`evaluate_csef_ood.py` lines 259–261):** Choosing `normalized_L2` over `unnormalized` compared `uav_canopy_400` AUROC (`1.0000` vs `0.9986`), which involves `test_f`. Selection between feature normalization modes should rely strictly on validation-only criteria (or L2 normalization fixed a priori by directional hypersphere geometry) rather than test-paired OOD AUROC.

---

## 3. OOD Dataset Audit: Natural vs. Synthetic vs. Scale Mismatch & Overlap

Inspection of `data/raw/MH-SoyaHealthVision/Soyabean_UAV-Based_Image_Dataset/` confirms **`2,842`** real 4K (`3840×2160`) overhead UAV canopy images across four folders (`Healthy_Soyabean: 280`, `Soyabean Semilooper_Pest_Attack: 790`, `Soyabean_Mosaic: 772`, `rust: 1000`):

1. **Confirmed Overlap:** `uav_canopy_400` sampled `400` images with `seed=42`, and `run_seven_way_ablation` sliced `data["uav_l"][:200]` (`200/200` overlap with `uav_canopy_400`).
2. **Disjoint 300-Image Real UAV Verification:** Sampling **`300` completely disjoint UAV images** (`seed=999`) strictly from the remaining `2,442` unused UAV files produced **`AUROC = 1.0000`, `AUPR = 1.0000`, `FPR@95%TPR = 0.0000`, and `TPR@Val95 = 1.0000`**. Thus, cross-scale UAV detection generalizes identically to disjoint UAV scenes.
3. **OOD Taxonomy Distinction:**
   - *Real Cross-Scale Natural OOD:* `uav_canopy_400` & `disjoint_300_real_uav` (genuine 4K field UAV photography).
   - *Synthetic Sensor Corruptions:* `corrupt_blur_dark_414` (Gaussian radius 6.0 + 0.25x gain) & `corrupt_gaussian_noise_414` ($\sigma = 55$ RGB noise in code — note: a prior summary note mentioned $\sigma=65$, whereas `evaluate_csef_ood.py` line 104 applies `rng.normal(0, 55.0)`! **Caught discrepancy!**).
   - *Synthetic Non-Foliar Textures:* `synthetic_non_foliar_200` (soil-brown, sky-blue, uniform noise). *Limitation:* No external natural non-soybean datasets (e.g., PlantDoc weeds, bark, soil close-ups from another farm) are stored in the repository.
   - *Legitimate In-Distribution Photometric Variation:* Applying $+25\%$ brightness and $-15\%$ contrast to 200 valid V2 test leaf images increased OOD false-positive rejection slightly from `11.35%` to **`14.00%`** (`0.1400`), confirming moderate sensitivity to severe exposure shifts.

---

## 4. Scientific Validation Roadmap (Field Reality Requirements)

Synthetic conflict tuples (`60` test pairs pairing real `Healthy_Soyabean` leaves with simulated `mean_stress_score=0.78`) prove **algorithmic correctness of the conflict-preservation logic under controlled inputs**; they do **not** validate real-world agricultural accuracy or yield benefit. Truly validating CropDoc AI clinically requires:
1. **Multi-Farm / Multi-Device Leaf Corpus:** Leaves captured across ≥3 smartphone cameras and ≥3 lighting regimes per class to eliminate the `2023 SM-A135F` vs `2024 Galaxy F34 5G` camera-class shortcut.
2. **Geo-Registered Leaf + Sentinel-2 Paired Trials:** Field plots with RTK/corrected GPS ($\le 3\text{ m}$), Sentinel-2 L2A overpasses within $\pm 3\text{ days}$, and ground-truth agronomy labels (distinguishing foliar lesions from confirmed root rot, waterlogging, nitrogen deficiency, and soil salinity).
3. **Natural Non-Foliar & Mixed-Crop OOD Benchmarks:** Real field photos of soil, machinery, weeds, pods, stems, and maize/cotton leaves to measure OOD false positives without synthetic noise proxies.
