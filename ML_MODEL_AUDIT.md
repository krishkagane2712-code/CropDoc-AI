# CropDoc AI 2.0 — ML Model & Dataset Audit

**Audit Date:** 2026-12-10  
**Hardware:** NVIDIA GeForce RTX 5060 Laptop GPU (`torch 2.11.0+cu128`, `CUDA: True`), Windows, Python 3.13.17.

---

## 1. Existing Datasets Audited

### Dataset: `MH-SoyaHealthVision` (`data/raw/MH-SoyaHealthVision/`)

Contains two distinct sub-datasets:

1. **`Soyabean_Leaf_Image_Dataset`** (2,782 raw files across 6 classes):
   - `Caterpillar and Semilooper Pest Attack`: 582
   - `Healthy_Soyabean`: 204
   - `Soyabean_Frog_Leaf_Eye`: 169
   - `Soyabean_Mosaic`: 707
   - `Soyabean_Rust`: 852
   - `Soyabean_Spectoria_Brown_Spot`: 268
   - **Data Quality & Leakage Audit (`src/data/prepare_dataset.py`, `reports/label_conflicts.json`):**
     - 13 conflicting SHA-256 hashes (26 files) appeared across multiple class folders (e.g., `Soyabean_Mosaic` vs `Soyabean_Rust`, `Caterpillar` vs `Soyabean_Mosaic`, `Frog_Leaf_Eye` vs `Mosaic`) and were excluded.
     - Exact duplicate files within the same class were deduplicated by SHA-256, leaving **2,756 unique clean images**.
     - Filename timestamps (`YYYYMMDD_HHMMSS`) exist for 2,631 images across 43 dates; 125 images lack date patterns and are restricted strictly to `train`.
     - EXIF check (200-image sample): 200/200 contain EXIF DateTime, only 3/200 contain EXIF GPS coordinates.
     - **Important Limitation:** `Healthy_Soyabean` only spans 5 known collection dates, and filename date is a session proxy rather than a verified field ID.

2. **`Soyabean_UAV-Based_Image_Dataset`** (2,842 raw files across 4 classes):
   - `Healthy_Soyabean`: 280
   - `Soyabean Semilooper and Caterpillar_Pest_Attack`: 790
   - `Soyabean_Mosaic`: 772
   - `Soyabean_Rust`: 1,000
   - EXIF check (200-image sample): 0/200 GPS tags, 0/200 DateTime tags.
   - **Status:** Currently unused by any training script. Not paired with GPS coordinates linking to the leaf dataset, so it cannot validate spatial alignment.

---

## 2. Existing Data Splits

| Split File | Method | Train | Val | Test | Leakage Risk & Notes |
|---|---|---|---|---|---|
| `data/processed/leaf_split.json` | Stratified random split (SHA-256 grouped) | 1,929 | 414 | 413 | **High session leakage:** same-date / burst-shot photos appear in train and test, inflating accuracy (~93% reported in early weighted experiments). |
| `data/processed/leaf_split_date_grouped.json` | Initial date-grouped split | — | — | — | Superseded by v2 due to missing-date handling and class balance issues. |
| `data/processed/leaf_split_date_grouped_v2.json` | Global date-grouped simulated annealing (`seed=42`, 0 date overlap across splits, 125 undated images forced to train) | 1,919 (23 dates + 125 undated) | 423 (11 dates) | 414 (9 dates) | **Best defensible split.** Zero date leakage across splits; exposes real session/domain shift. |

---

## 3. Existing Model Checkpoints & Observed Metrics

### Checkpoints Found (`data/processed/models/`)

1. `resnet18_leaf_best.pth` — Earlier random-split ResNet-18 checkpoint (inflated by same-date session leakage).
2. `resnet18_leaf_weighted_best.pth` — Earlier random-split weighted ResNet-18 checkpoint.
3. `date_grouped_v2/resnet18_baseline_best.pth` — **Active V2 baseline**: ResNet-18 (`ResNet18_Weights.DEFAULT`), AdamW (`lr=1e-4`), 8 epochs, unweighted CrossEntropyLoss, best epoch = 3 (val loss = 0.8354).
4. `date_grouped_v2/resnet18_weighted_best.pth` — **Active V2 weighted candidate**: Same architecture with inverse-sqrt class weights (`1.00` to `2.27`).

### Verified Held-Out V2 Test Results (`reports/leaf_classifier_date_grouped_v2/test/model_comparison.json`, 414 images)

| Model | Test Accuracy | Macro Precision | Macro Recall | Macro F1 | Weighted F1 |
|---|---|---|---|---|---|
| **V2 Baseline ResNet-18** | **0.6353** | **0.6427** | 0.6246 | **0.6262** | **0.6386** |
| V2 Weighted ResNet-18 | 0.6014 | 0.6049 | **0.6399** | 0.6055 | 0.6146 |

### Per-Class Held-Out Test Performance (V2 Baseline, `baseline_test_results.json`)

| Class | Support | Precision | Recall | F1 |
|---|---|---|---|---|
| `Caterpillar and Semilooper Pest Attack` | 88 | 0.5280 | 0.7500 | 0.6197 |
| `Healthy_Soyabean` | 35 | 1.0000 | 1.0000 | 1.0000 |
| `Soyabean_Frog_Leaf_Eye` | 23 | 0.5294 | 0.3913 | 0.4500 |
| `Soyabean_Mosaic` | 103 | 0.8293 | 0.6602 | 0.7351 |
| `Soyabean_Rust` | 127 | 0.6364 | 0.5512 | 0.5907 |
| `Soyabean_Spectoria_Brown_Spot` | 38 | 0.3333 | 0.3947 | 0.3614 |

### Calibration & Reliability Audit (`reports/model_reliability/reliability_metrics.json`, V2 Validation, 423 images)

- Accuracy: `0.6785`, Macro-F1: `0.6667`
- NLL: `0.8354`, Multiclass Brier Score: `0.4301`
- **Expected Calibration Error (ECE): `0.1185`** (mean confidence `0.7961` vs accuracy `0.6785` — **systematically overconfident by ~11.8 percentage points!**)
- Key error modes (`error_summary.json`): Major visual confusion among `Rust` ↔ `Caterpillar` (31 + 12), `Mosaic` → `Caterpillar` (19), `Rust` ↔ `Spectoria` (14 + 11), and `Frog-eye` → `Rust` (9). `Healthy_Soyabean` achieves 1.00 F1 partly due to distinct acquisition conditions across only 5 collection dates.

---

## 4. Missing ML Components & Action Plan

1. **Calibration & Selective Abstention:** No temperature scaling or calibrated uncertainty threshold exists. Uncalibrated softmax overconfidence (`0.796` mean confidence at `0.678` accuracy) will corrupt multimodal fusion unless calibrated on validation data.
2. **Model Improvement Experiment (Validation-Driven):** With RTX 5060 GPU available, we should run a controlled training comparison on `leaf_split_date_grouped_v2.json` (testing regularized transfer learning with cosine LR schedule, label smoothing, stronger color/lighting invariance to reduce date-session overfitting, and backbone comparison such as `ResNet-34` / `EfficientNet-B0` / `ConvNeXt-Tiny`), selecting strictly on V2 validation macro-F1/loss and evaluating the winner ONCE on V2 test alongside the frozen baseline.
3. **Inference Service & Explainability:** No `src/leaf/` inference module exists. Must build standalone inference loading saved weights (`models/leaf_disease/`), image quality checks (resolution, blur/Laplacian variance, brightness/contrast, green-pixel sanity warning), Grad-CAM overlay generation, calibrated probabilities, entropy/margin uncertainty, and abstention.
4. **Satellite Intelligence:** No deep-learning model should be fabricated for satellite disease classification (no ground-truth disease labels exist for Sentinel-2). Use defensible statistical remote-sensing baselines: robust seasonal median/MAD anomaly scoring, spectral unmixing / FVC estimation, spatial clustering into inspection zones, and temporal trend analysis.
5. **Evidence Alignment & Fusion:** Implement both the interpretable compatibility checks and continuous geostatistical / GDD discounting feeding Subjective Logic / Dirichlet + Dempster-Shafer combination, and benchmark with risk-coverage / AURC / perturbation sweeps.
