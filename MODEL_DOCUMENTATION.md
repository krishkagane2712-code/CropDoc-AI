# CropDoc AI 2.0 — Model & Benchmark Documentation

---

## 1. Leaf Disease Classification Model (`models/leaf_disease/`)

### Dataset & Anti-Leakage Split
- **Source Dataset:** `MH-SoyaHealthVision/Soyabean_Leaf_Image_Dataset` (2,782 raw files across 6 soybean classes).
- **Deduplication & Conflict Removal (`src/data/prepare_dataset.py`):** 13 conflicting SHA-256 hashes (26 files appearing in multiple classes) excluded; exact duplicates grouped (`2,756` clean images).
- **Split (`data/processed/leaf_split_date_grouped_v2.json`):** Global date-grouped split via simulated annealing (`seed=42`) with **0 date overlap** between splits; 125 undated images assigned strictly to `train`.
  - Train: `1,919` images | Validation: `423` images (11 dates) | Held-out Test: `414` images (9 dates).

### Model Selection & Temperature Scaling (Validation-Only)
All candidate selection and scalar temperature scaling ($T$) were performed strictly on the `423`-image V2 validation split (`src/models/train_leaf_improved.py`, `src/evaluation/finalize_leaf_model.py`):

| Candidate | Val Acc | Val Macro-F1 | Val NLL (Cal) | Val ECE (Raw → Cal) | Temperature $T$ |
|---|---|---|---|---|---|
| `resnet18_baseline` | 0.6785 | 0.6667 | 0.7890 | 0.1200 → 0.0556 | 1.4144 |
| **`resnet18_improved` (Selected)** | **0.7139** | **0.6977** | **0.7648** | **0.0683 → 0.0327** | **1.1788** |
| `efficientnet_b0_improved` | 0.6974 | 0.6761 | 0.8532 | 0.0600 → 0.0380 | 1.1705 |

`resnet18_improved` training recipe: ImageNet-pretrained `ResNet-18`, `Dropout(0.25)`, `RandomResizedCrop(224, scale=(0.68, 1.0))`, horizontal/vertical flips, `RandomRotation(18)`, `ColorJitter`, `CrossEntropyLoss(label_smoothing=0.05)`, `AdamW(lr=1.5e-4, weight_decay=1e-2)`, `CosineAnnealingLR(14 epochs)`, best checkpoint selected at Epoch 5.

### Held-Out V2 Test Set Evaluation (`414` images, evaluated once)

| Model | Test Accuracy | Test Macro-F1 | Test NLL (Cal) | Test ECE (Raw → Cal) |
|---|---|---|---|---|
| `resnet18_baseline` | 0.6353 | 0.6262 | 0.8805 | 0.1414 → 0.0786 |
| **`resnet18_improved`** | **0.6836** | **0.6758** | **0.8162** | **0.0603 → 0.0372** |

Per-class test F1 (`resnet18_improved`):
- `Healthy_Soyabean` (support 35): `1.0000` *(caveat: 5 collection dates in dataset)*
- `Caterpillar and Semilooper Pest Attack` (88): `0.7065` (recall `0.8068`)
- `Soyabean_Mosaic` (103): `0.7052` (precision `0.8714`, recall `0.5922`)
- `Soyabean_Rust` (127): `0.6522` (recall `0.7087`)
- `Soyabean_Frog_Leaf_Eye` (23): `0.5500`
- `Soyabean_Spectoria_Brown_Spot` (38): `0.4412`

### Saved Artifacts (`models/leaf_disease/`)
- `best_model.pth`, `model_config.json`, `class_mapping.json`, `metrics.json`, `training_history.csv`
- Confusion matrix plot: `reports/leaf_model_final/test_confusion_matrix.png`

---

## 2. Alignment Gate & Evidential Fusion Perturbation Benchmark (`reports/fusion_benchmarks/`)

Evaluated across `300` controlled perturbation & causal-conflict simulation scenarios (`src/evaluation/benchmark_fusion.py`):

| Method | Coverage | Accuracy (Answered) | False-Healthy Rate | AURC | Causal Conflicts Preserved |
|---|---|---|---|---|---|
| `A_satellite_only` | 0.8700 | 0.8046 | 0.0000 | 0.1118 | — |
| `B_naive_fusion` | 1.0000 | 0.5033 | 0.5602 | 0.2639 | 0 / 45 |
| `C_uncertainty_threshold` | 0.3100 | 0.8172 | 0.2881 | 0.4355 | — |
| **`D_cropdoc_alignment_gated`** | **0.8700** | **1.0000** | **0.0000** | **0.0800** | **45 / 45** |

> **Scientific Caveat:** This benchmark measures controlled perturbation & conflict-handling behavior (GPS mismatch, stale GDD gap, cloud occlusion, healthy leaf vs stressed canopy) rather than real-world paired satellite-leaf ground truth.
