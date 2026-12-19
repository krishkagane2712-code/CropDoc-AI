# Phase 11 — Reproducibility Protocol & Command Reference

---

## 1. Software, Hardware & Frozen Artifacts

- **Python / Runtime:** `.venv` Python 3.13.17, PyTorch `2.11.0+cu128` (NVIDIA RTX 5060 CUDA when available; CPU-compatible).
- **Immutable Classifier Checkpoint:** `models/leaf_disease/best_model.pth` (`ResNet-18`, calibrated temperature $T = 1.1788496$).
- **Manifest Partition (`data/processed/leaf_split_date_grouped_v2.json`):**
  - `train`: `1,919` images (`23` unique dates + `125` missing-date images assigned strictly to train)
  - `validation`: `423` images (`11` unique dates, `0` missing dates)
  - `test`: `414` images (`9` unique dates, `0` missing dates)
- **Versioned Calibrations:**
  - `v1`: `models/leaf_disease/csef_ood_calibration.json` (`threshold = 1.4165`, global Val `q = 0.95`, `alpha = 0.10`, `q_hat = 0.9019`, `conflict_rule = strict_singleton`)
  - `v2`: `models/leaf_disease/csef_ood_v2_calibration.json` (`threshold = 1.598177`, `selected_ood_rule = C1_date_balanced_val_q95`, `seed = 42`, `alpha = 0.10`, `q_hat = 0.9019`, `conflict_rule = healthy_top1_and_in_focal`)
- **Random Seeds:**
  - `evaluate_csef_ood.py` UAV original 400 sample & synthetic OOD: `seed = 42`
  - `calibrate_ood_v2.py` Val-only noise/non-foliar stress generation: `seed = 101`
  - `evaluate_phase11.py` Disjoint UAV 400 sample (`2,442` pool excluding `seed=42` indices): `seed = 202611`

---

## 2. Exact Reproduction Commands

Execute from repository root (`Cropdoc_Ai`):

```powershell
# 1. Verify pre-modification baseline metrics
.\.venv\Scripts\python.exe -u -m src.evaluation.baseline_snapshot

# 2. Verify/rebuild base feature cache & v1 calibration
.\.venv\Scripts\python.exe -u -m src.evaluation.evaluate_csef_ood

# 3. Calibrate and freeze v2 OOD threshold strictly from Train + Validation
.\.venv\Scripts\python.exe -u -m src.evaluation.calibrate_ood_v2

# 4. Run 5-way comparative evaluation on frozen v1/v2 calibrations + disjoint UAV
.\.venv\Scripts\python.exe -u -m src.evaluation.evaluate_phase11

# 5. Run all 32 unit, regression, negative-control, and API tests
.\.venv\Scripts\python.exe -m pytest -v
```

---

## 3. Generated Versioned Outputs

- `reports/phase11_evaluation/val_only_calibration_report.json`
- `reports/phase11_evaluation/phase11_results.json`
- `reports/phase11_evaluation/five_way_comparison.csv`
- `data/cache/phase11_disjoint_and_jitter.npz`
- Live HTTP API endpoints verified (`HTTP 200`): `GET /`, `GET /api/health`, `GET /api/benchmarks/csef-ood`, `GET /api/benchmarks/phase11` (`len = 12953`).
