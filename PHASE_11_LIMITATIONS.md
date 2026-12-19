# Phase 11 — Methodological & Scientific Limitations

> **Strict Honesty Disclosure:** Do **not** cite Phase 11 experiments as proof of patentability, research novelty, multi-farm generalization, or real-world agronomic readiness. Below are all known dataset, protocol, and generalization limits.

---

## 1. Historical Test-Set Awareness Limitation (Critical Disclosure)

Although `src/evaluation/calibrate_ood_v2.py` strictly loaded **only** `train` and `validation` splits and froze `threshold = 1.5982` before running `evaluate_phase11.py`, **the existing `test` set (`414` images) cannot be claimed as completely untouched**, because:
1. Phase 9 (`evaluate_csef_ood.py`) already observed test-paired UAV outcomes when selecting `normalized_L2`, and Phase 10 audited `test` error profiles (`11.35%` FPR, early-Sep drift, and the 3 missed Healthy images `test_index = 106, 109, 114`).
2. Refinement A (`healthy_top1_and_in_focal`) was specifically motivated by inspecting the failure mode on those `MH-SoyaHealthVision` Healthy test profiles—even though the rule itself uses no hardcoded test indices and preserves `0/379` diseased false positives logically.

An unbiased prospective claim therefore still requires a **genuinely brand-new, never-before-inspected field test cohort**.

---

## 2. Dataset Confounding & Generalization Boundaries

1. **Camera-Year Confounding (`Healthy_Soyabean`):** EXIF audit confirmed sampled Val/Test `Healthy_Soyabean` photos came from a **`Samsung SM-A135F` (2023)** whereas diseased/pest photos came from a **`Samsung Galaxy F34 5G` (2024)**. Performance on healthy vs. diseased leaves taken by the *same* smartphone or across unseen Android/iOS cameras is unknown.
2. **Photometric Sensitivity Under v2 (`16.43%` Jitter FPR):** Even with date-balanced calibration (`thr = 1.5982`), strong $+25\%$ brightness / $-15\%$ contrast exposure shifts trigger `16.43%` false-positive OOD rejections across the 414 test leaves. Future work should add Gray-World / CLAHE color constancy normalization during ResNet-18 training and OOD extraction.
3. **Slight Noise TPR Tradeoff:** Raising the threshold from `1.4165` (`v1`) to `1.5982` (`v2`) traded a `-0.24%` sensitivity drop on Gaussian noise corruption (`0.9903 → 0.9879`, 1 additional sample missed out of 414). **`100%` OOD detection cannot be guaranteed outside the evaluated UAV/noise/blur/synthetic-non-foliar suites**, particularly against subtle unseen field artifacts (e.g., weeds, soil clods mixed with foliage, or non-soybean crops like cotton/maize).
4. **Weak Point Recall on `Caterpillar and Semilooper Pest Attack` (`50.0%` Fam Acc in Fusion Ablation):** Even when answered in v2, `Caterpillar` pest imagery shows `0.500` family accuracy (`1 - 0.50` often confused with foliar pathology in `ResNet-18`), representing a major backbone limitation that cannot be fixed by post-hoc calibration alone.

---

## 3. Lack of Paired Real-World Satellite-to-Leaf Ground Truth

- The `60` causal-conflict scenarios and the `414` multimodal fusion pairs combine **real `MH-SoyaHealthVision` leaf photos** with **synthesized satellite canopy stress scores & alignment states** (`mean_stress_score = 0.72–0.78`, `gamma_total = 0.6945`).
- Therefore, Phase 11 validates **end-to-end pipeline logic, calibration, and algorithmic consistency**, NOT real-world diagnostic precision across live Sentinel-2 pixels or verified root/nutrient stress outcomes.

---

## 4. Required Data & Next Experiments Before External Deployment

1. **Multi-Farm / Multi-Camera Leaf Collection:** At least 3 independent farms, ≥3 cameras per class (including Healthy on the same camera as diseased), without same-day class confounding.
2. **Natural Non-Soybean & Field-Clutter OOD Set:** Real photographs of neighboring crops, bare soil, dry residue, insects, and farm equipment for realistic OOD specificity testing.
3. **Geo-Registered Sentinel-2 + Scout Field Trial:** Real RTK-geotagged scouting inspections matched chronologically with cloud-screened Sentinel-2 L2A acquisitions and independent agronomist/lab soil+pathology assays.
