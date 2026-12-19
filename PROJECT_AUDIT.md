# CropDoc AI 2.0 — Project Audit

**Audit Date:** 2026-12-10  
**Repository Root:** `c:\Users\Vihaan Karame\Desktop\MY STUFF\Cropdoc_Ai`  
**Environment Audited:** Windows, Python 3.13.17 (`.venv`), PyTorch 2.11.0+cu128, CUDA available (`NVIDIA GeForce RTX 5060 Laptop GPU`), pytest 9.1.1.

---

## 1. Executive Summary of Current State

The repository currently contains **early foundational work** on two components only:
1. **Leaf Disease Dataset Auditing & ResNet-18 Experiments** (`src/data/`, `src/models/`, `src/evaluation/`): Careful, scientifically rigorous data cleaning, SHA-256 duplicate/conflict removal, a V2 global date-grouped train/val/test split on `MH-SoyaHealthVision/Soyabean_Leaf_Image_Dataset`, baseline and class-weighted ResNet-18 training, reliability/calibration evaluation, and held-out test evaluation.
2. **Preliminary Spatial-Temporal Alignment Gate** (`src/alignment/spatial_temporal_gate.py`): A 117-line prototype implementing exponential distance + GPS uncertainty and day-difference scoring with hard thresholds (`ALIGNED` vs `REVIEW`), accompanied by 11 passing unit/experiment tests (`tests/test_spatial_temporal_gate.py`, `tests/test_alignment_experiments.py`) and a small CSV experiment script.

Everything else in the CropDoc AI 2.0 blueprint — satellite ingestion & vegetation indices, spatial anomaly & inspection-zone mapping, production leaf inference with quality checks & Grad-CAM, continuous evidential alignment & reliability-aware fusion, causal conflict decomposition, weather integration, temporal monitoring, field memory database, farmer inspection & feedback workflows, REST API, and interactive dashboard — is **NOT IMPLEMENTED**.

---

## 2. Existing Directory Structure

- `README.md` (empty, 0 bytes)
- `requirements.txt` (minimal: `numpy`, `pandas`, `scikit-learn`, `pillow`, `opencv-python`, `matplotlib`, `pytest`, `python-dotenv`)
- `CropDoc_AI_Project_Summary_v2.pdf`
- `CropDoc AI 2.0_ system architecture - Claude.pdf`
- `CropDoc AI 2.0 Technical Review & Architecture Report.pdf`
- `CropDoc AI 2.0 — Independent Research, Prior-Art and Design Review.pdf`
- `data/raw/MH-SoyaHealthVision/` (`Soyabean_Leaf_Image_Dataset`: 2,782 raw images across 6 classes; `Soyabean_UAV-Based_Image_Dataset`: 2,842 images across 4 classes)
- `data/processed/` (`leaf_split.json`, `leaf_split_date_grouped.json`, `leaf_split_date_grouped_v2.json`, model checkpoints under `models/`)
- `src/alignment/` (`spatial_temporal_gate.py`)
- `src/data/` (`analyze_filenames.py`, `check_image_quality.py`, `inspect_dataset.py`, `prepare_dataset.py`)
- `src/models/` (`train_leaf_classifier.py`, `train_leaf_classifier_weighted.py`, `train_leaf_date_grouped.py`)
- `src/evaluation/` (17 evaluation, splitting, and error-analysis scripts)
- `reports/` (dataset audits, label conflict audit, model comparison, reliability metrics, alignment CSVs)
- `tests/` (`test_alignment_experiments.py`, `test_spatial_temporal_gate.py` — 11 passing tests)

---

## 3. Module-by-Module Audit Table

| Module | Current Status | Existing Implementation | Missing Work | Priority |
|---|---|---|---|---|
| Satellite Intelligence | NOT IMPLEMENTED | None. No Sentinel-2 ingestion, band math, cloud masking, or baseline modeling exists. | Sentinel-2 STAC/COG acquisition + cached demo fallback, SCL cloud/shadow masking, CRS/timestamp validation, NDVI/NDRE/NDWI/FVC calculation, seasonal baseline, robust anomaly scoring, explicit missingness handling. | P0 |
| Anomaly Detection | NOT IMPLEMENTED | None. | Robust statistical anomaly scoring (median/MAD z-score against baseline), multi-index stress profiling, separation of valid missing/cloudy vs normal vs anomalous pixels. | P0 |
| Spatial Mapping | NOT IMPLEMENTED | None. | Connected anomaly zone / grid-cell extraction, severity & persistence scoring, measurable HIGH/MEDIUM/LOW priority ranking with explanations, hotspot GeoJSON maps, EVSI guidance. | P0 |
| Leaf Classification | PARTIALLY IMPLEMENTED | Training/eval scripts and frozen ResNet-18 checkpoints (`resnet18_baseline_best.pth`, `resnet18_weighted_best.pth`) trained on V2 date-grouped split (63.53% test acc, 0.6262 macro-F1). Calibration audit (`ECE=0.1185`) exists. | Production inference service, input image quality gate (readability/blur/exposure/resolution), probability calibration (temperature scaling fitted on val only), Grad-CAM visual explanation, predictive uncertainty & abstention, clean `models/leaf_disease/` export. | P0 |
| Farmer Inspection | NOT IMPLEMENTED | None. (`inspect_dataset.py` only checks raw dataset EXIF). | Field & zone selection, inspection recommendation workflow, leaf photo upload with EXIF/manual GPS + uncertainty + timestamp, crop type/stage/symptom capture, persistent linkage to field, zone, and satellite pass. | P0 |
| Alignment Gate | PARTIALLY IMPLEMENTED | `src/alignment/spatial_temporal_gate.py` implements hard-threshold `calculate_alignment()` (`ALIGNED`/`REVIEW`) using Euclidean planar approximation + GPS uncertainty + calendar days; 11 pytest tests pass. | 6-check gate (spatial overlap with zone geometry, centroid distance + GPS covariance, GDD thermal-time decay, FVC pixel purity, cloud/image quality, crop/stage match), 4 internal states (`COMPATIBLE`, `PARTIALLY_COMPATIBLE`, `INCOMPATIBLE`, `INSUFFICIENT_EVIDENCE`), continuous discounting weights $\gamma_m \in [0,1]$, backward-compatible API. | P0 |
| Evidence Fusion | NOT IMPLEMENTED | None. | Reliability-aware evidence fusion combining satellite, leaf, weather, and alignment weights; causal conflict decomposition (foliar disease vs systemic stress matrix); 3 decision states (`STRONG EVIDENCE`, `VERIFY`, `INSUFFICIENT EVIDENCE`); auditable explanations; benchmark comparisons (Sat-only, Naive, Uncertainty-only, Gated). | P0 |
| Weather Integration | NOT IMPLEMENTED | None. | Historical weather client (Open-Meteo API + offline cache/fallback), temperature, rainfall, humidity, VPD/water stress indicators, Growing Degree Days (GDD), source/resolution/timestamp/missingness metadata. | P1 |
| Temporal Monitoring | NOT IMPLEMENTED | None. | Multi-pass historical NDVI/NDRE/NDWI tracking, successive pass comparison, trend state (`IMPROVING`, `DETERIORATING`, `STABLE`, `NEWLY_ABNORMAL`, `INSUFFICIENT_HISTORICAL_DATA`), early-warning flags, persistence tracking. | P1 |
| Field Memory | NOT IMPLEMENTED | None. | Persistent SQLite database storing fields, satellite passes, zones, inspections, leaf predictions, alignment/fusion decisions, farmer feedback, interventions, recurring hotspot tracking, pre/post-intervention comparison. | P1 |
| Farmer Feedback | NOT IMPLEMENTED | None. | Submission and storage of visible symptoms, suspected causes, field interventions, recovery updates, explicitly separating farmer-reported notes from independently verified agronomic ground truth. | P1 |
| Dashboard | NOT IMPLEMENTED | None. | FastAPI REST API + interactive web dashboard covering all 15 required views (overview, fields, satellite & index layers, anomaly & priority maps, leaf analyzer + Grad-CAM, alignment & fusion audit, weather, temporal trends, inspections, feedback, field memory, reports). | P1 |
| Continuous Evidential Fusion (Dirichlet / Subjective Logic / Dempster-Shafer) | PROPOSED / RESEARCH-LEVEL | Described in Technical Review PDF Section 6 (Diagram 4B). | Implement mathematically grounded Subjective Logic + Dirichlet + Dempster-Shafer belief combination discounted by continuous $\gamma_m$ alongside causal conflict matrix, and empirically benchmark with risk-coverage curves (AURC) and perturbation sweeps while documenting paired-data limitations. | P1 |

---

## 4. Existing Bugs, Gaps & Environment Findings

1. **Git repository uninitialized commits:** `.git` exists on branch `master`, but `git log` shows **zero commits** (`fatal: your current branch 'master' does not have any commits yet`). All existing files are untracked.
2. **Pytest collection warning:** `tests` runs `pytest` cleanly (11 passed), though pytest logs a `PytestCollectionWarning` on `src/evaluation/evaluate_date_grouped_v2_test.py:38` because `TestImageDataset` starts with `Test`. (We should configure `pytest.ini` / `pyproject.toml` so `testpaths = tests`.)
3. **Missing runtime dependencies:** `requirements.txt` lacks web/API (`fastapi`, `uvicorn`, `python-multipart`), geospatial (`shapely`, `pyproj`, `rasterio`), HTTP (`httpx`), and satellite STAC (`pystac-client`, `planetary-computer`) packages.
4. **Windows Application Control note:** Direct `.exe` shims like `.venv\Scripts\pip.exe` and `.venv\Scripts\pytest.exe` are blocked by Windows App Control, whereas `.venv\Scripts\python.exe -m pip ...` and `.venv\Scripts\python.exe -m pytest ...` execute cleanly.
5. **Dataset ground-truth constraint (from `inspect_dataset.py` & EXIF audit):** Out of 200 sampled leaf images in `MH-SoyaHealthVision`, only 3 had EXIF GPS tags and 200 had EXIF datetimes; UAV images had 0 GPS/datetime EXIF tags. There is **no real paired satellite-to-leaf-diagnosis ground truth dataset** in the repository, consistent with the Project Summary and Technical Review PDFs.

---

## 5. Development Roadmap

1. **Phase 1 — Repository Stabilization:** Pin/install dependencies in `.venv`, create `pyproject.toml` / `pytest.ini`, `.env.example`, config module (`src/config.py`), and initialize clean git baseline commit.
2. **Phase 2 & 3 — Core Intelligence (Satellite, Spatial Mapping, Weather):** Implement `src/satellite/`, `src/zones/`, and `src/weather/` with real STAC Sentinel-2 COG / Open-Meteo integration + verified offline/demonstration cache fallback, SCL cloud/shadow masking, NDVI/NDRE/NDWI/FVC, robust MAD anomaly scoring, and measurable inspection-zone ranking.
3. **Phase 3B — Leaf ML Calibration, Improvement & Inference:** Audit & package `resnet18_baseline_best.pth`, fit Temperature Scaling on validation only, run a controlled improvement experiment (validation-selected only, tested once on V2 test), build `src/leaf/` inference with quality checks, calibrated uncertainty, abstention, and Grad-CAM, and export clean `models/leaf_disease/` artifacts.
4. **Phase 4 — Alignment Gate & Reliability-Aware Fusion:** Upgrade `src/alignment/` (preserving existing `calculate_alignment` API) with continuous $\gamma_m$ discounting (spatial/GPS covariance, GDD thermal decay, FVC purity) and 4 internal states; build `src/fusion/` with Dirichlet/Subjective Logic/Dempster-Shafer + Causal Conflict Matrix + 3 decision states (`STRONG EVIDENCE`, `VERIFY`, `INSUFFICIENT EVIDENCE`) + full evaluation/ablation suite (risk-coverage, AURC, perturbation sweeps).
5. **Phase 5 & 6 — Database, Inspections, Temporal Monitoring & Field Memory:** Implement SQLite persistence (`src/database/`), inspection & feedback workflows (`src/inspection/`), temporal trend & recovery tracking (`src/temporal/`), and closed-loop field memory (`src/memory/`).
6. **Phase 7 — FastAPI Backend & Interactive Dashboard:** Build modular REST API (`src/api/`) and rich interactive multi-view web dashboard (`src/dashboard/`) with Leaflet maps, Plotly charts, Grad-CAM viewer, auditable fusion explanations, and downloadable reports (`src/reporting/`).
7. **Phase 8 & 9 — Testing & Documentation:** Full unit, integration, API, and end-to-end tests + all required Markdown documentation deliverables.
