# CropDoc AI 2.0 — Setup Guide

## 1. Prerequisites

- Windows 10/11 (tested on Windows with Python `3.13.17`)
- Python 3.11+ (virtual environment `.venv` already configured in repo)
- Optional: NVIDIA CUDA GPU for faster leaf model training/inference (CPU works for inference and dashboard)
- Internet access for live Sentinel-2 L2A STAC (`earth-search.aws.element84.com`) and Open-Meteo historical weather (`archive-api.open-meteo.com`). No API keys are required for either public source; offline/cached demonstration mode works without internet.

---

## 2. Environment Setup

```powershell
# 1. Activate or use the existing virtual environment
.\.venv\Scripts\python.exe -m pip install -r requirements.txt

# 2. Optional: create local .env from template
Copy-Item .env.example .env
```

> **Windows App Control Note:** On environments where `.venv\Scripts\pip.exe` or `.venv\Scripts\pytest.exe` shims are blocked by Application Control policy, invoke tools through Python directly: `.\.venv\Scripts\python.exe -m pytest` and `.\.venv\Scripts\python.exe -m uvicorn ...`.

---

## 3. Running the Application (API + Interactive Dashboard)

```powershell
.\.venv\Scripts\python.exe -m uvicorn src.api.main:app --host 127.0.0.1 --port 8000
```

Then open your browser to:
- **Dashboard UI:** `http://127.0.0.1:8000/`
- **Interactive OpenAPI Docs:** `http://127.0.0.1:8000/docs`

On first startup, CropDoc AI initializes `data/cropdoc.db` and seeds a demonstration parcel (`Sahyadri Soybean Plot A`) so you can immediately explore zones, maps, temporal charts, and leaf inspections. Click **Sync Live Sentinel-2 & Weather** in the top bar to fetch live satellite COGs and Open-Meteo daily records for any field polygon.

---

## 4. Running Tests & Reproducing ML / Fusion Pipelines

```powershell
# Run full automated test suite
.\.venv\Scripts\python.exe -m pytest -q

# Run fusion & alignment perturbation benchmark
.\.venv\Scripts\python.exe -m src.evaluation.benchmark_fusion

# Re-train improved leaf candidates & export calibrated artifacts (requires raw MH-SoyaHealthVision)
.\.venv\Scripts\python.exe -u src/models/train_leaf_improved.py --arch resnet18
.\.venv\Scripts\python.exe -u src/models/train_leaf_improved.py --arch efficientnet_b0
.\.venv\Scripts\python.exe -u -m src.evaluation.finalize_leaf_model
```
