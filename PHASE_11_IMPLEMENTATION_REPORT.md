# Phase 11 — Controlled Refinement Implementation Report (`csef_ood_v2`)

> **Design Rule Followed:** Preserved `models/leaf_disease/best_model.pth`, raw datasets, `baseline` fusion, and `csef_ood` (`v1`, `csef_ood_calibration.json`) untouched. Added `csef_ood_v2` as an explicitly selectable, versioned pipeline across inference, backend workflows, API routes, and dashboard controls without silently changing existing API defaults.

---

## 1. Refinement Summary

| Refinement | Module(s) Modified / Added | Mechanism Implemented | Baseline Preservation |
|---|---|---|---|
| **A. Configurable Causal Conflict Detection** | `src/fusion/focal_sets.py` | Added `conflict_rule: str = "strict_singleton" \| "healthy_top1_and_in_focal"` to `fuse_csef_ood(...)`. Under `"healthy_top1_and_in_focal"`, `healthy_leaf_in_stressed_canopy` triggers when `"HEALTHY_CANOPY" in leaf_focal_set` **and** `leaf.predicted_class == "Healthy_Soyabean"`, still strictly gated by `sat_usable`, `sat_stress >= 0.45`, `leaf_quality_ok`, `not ood_flagged`, and `align_state in ("COMPATIBLE", "PARTIALLY_COMPATIBLE")`. Zero test indices hardcoded. | `conflict_rule="strict_singleton"` remains default for `csef_ood` (`v1`); `baseline` uses `fuse_evidence(...)` unchanged. |
| **B. Validation-Only Date-Balanced OOD Calibration** | `src/leaf/ood.py`, `src/evaluation/calibrate_ood_v2.py`, `models/leaf_disease/csef_ood_v2_calibration.json` | Added `_weighted_quantile`, `set_combined_threshold`, and `combined_scores` to `FeatureOODDetector`. Calibrated & froze `csef_ood_v2_calibration.json` **strictly from `train` + `validation` data** via inverse-date-frequency weighting (`C1_date_balanced_val_q95`, `threshold = 1.5982`), evaluated against Val photometric jitter and Val stress corruptions before any test evaluation. | `models/leaf_disease/csef_ood_calibration.json` (`threshold = 1.4165`) preserved unmodified for `csef_ood` (`v1`). |
| **C. Versioned API, Service & Dashboard Integration** | `src/leaf/inference.py`, `src/memory/service.py`, `src/api/main.py`, `src/dashboard/templates/index.html`, `src/dashboard/static/app.js` | `LeafClassifierService.predict(..., calibration_version="v1" \| "v2")`; `submit_inspection(..., pipeline_mode="csef_ood" \| "csef_ood_v2" \| "baseline")`; API forms accept all three modes (default remains `"csef_ood"`); new endpoint `GET /api/benchmarks/phase11`. | Default `pipeline_mode="csef_ood"` behaves identically to Phase 9. |

---

## 2. Exact Modified & Added Files

### Modified Source Files
1. **`src/fusion/focal_sets.py`**: Added validated `conflict_rule` parameter (`strict_singleton` | `healthy_top1_and_in_focal`), recorded `"causal_conflict_rule"` in returned fusion dictionary.
2. **`src/leaf/ood.py`**: Added `_weighted_quantile()`, `FeatureOODDetector.set_combined_threshold()`, and `FeatureOODDetector.combined_scores()`.
3. **`src/leaf/inference.py`**: Loaded optional `csef_ood_v2_calibration.json` into `self.ood_detector_v2` / `self.raps_conformal_v2` alongside v1 objects; added `calibration_version: str = "v1"` to `predict()`.
4. **`src/memory/service.py`**: Extended `CropDocWorkflowService.submit_inspection()` to accept `"csef_ood_v2"`, routing `calibration_version="v2"` + `conflict_rule="healthy_top1_and_in_focal"`.
5. **`src/api/main.py`**: Updated `POST /api/leaf/analyze` and `POST /api/fields/{field_id}/inspections` to allow `"csef_ood_v2"`, added `GET /api/benchmarks/phase11`.
6. **`src/dashboard/templates/index.html` & `src/dashboard/static/app.js`**: Added `"CSEF-OOD v2"` option to `#inspPipelineMode` and enabled power-set BPA rendering when `fus.pipeline_mode === "csef_ood_v2"`.

### New Evaluation, Config & Test Files
7. **`src/evaluation/calibrate_ood_v2.py`**: Strictly isolated Train+Val threshold selection script producing `models/leaf_disease/csef_ood_v2_calibration.json` and `reports/phase11_evaluation/val_only_calibration_report.json`.
8. **`src/evaluation/evaluate_phase11.py`**: Frozen 5-way comparative evaluator over ID test (`n=414`), strictly disjoint real UAV (`n=400`), photometric jitter (`n=414`), and causal conflict/negative suites, emitting `reports/phase11_evaluation/phase11_results.json` and `five_way_comparison.csv`.
9. **`models/leaf_disease/csef_ood_v2_calibration.json`**: Frozen versioned calibration artifact (`version="csef_ood_v2"`, `selected_ood_rule="C1_date_balanced_val_q95"`, `selected_threshold=1.598177`, `conflict_rule="healthy_top1_and_in_focal"`).
10. **`tests/test_phase11_refinements.py`**: Dedicated regression and negative-control suite.
