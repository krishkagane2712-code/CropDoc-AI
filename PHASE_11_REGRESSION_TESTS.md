# Phase 11 — Regression & Negative-Control Test Report

> **Full Pytest Suite Result:** `32 passed, 0 failed` (`22.50s`) via `.\.venv\Scripts\python.exe -m pytest -v`.

---

## 1. Phase 11 Regression & Safety Suite (`tests/test_phase11_refinements.py`)

| Test Case | Purpose & Assertions Verified | Outcome |
|---|---|---|
| `test_refined_conflict_rule_recovers_missed_healthy_cases_and_blocks_false_positives` | **1)** Reproduces composite `{HEALTHY_CANOPY, PEST_DEFOLIATION}` with `Healthy_Soyabean` top-1 (`p = 0.80`): confirms `v1` (`strict_singleton`) yields `causal_conflict_detected == False` while `v2` (`healthy_top1_and_in_focal`) sets `causal_conflict_detected == True`, `dominant_hypothesis == "SYSTEMIC_ABIOTIC_STRESS"`, and `decision_state == "VERIFY"`.<br>**2) Negative Control 1 (No Sat Stress):** Healthy leaf + `sat_stress = 0.14` does **not** trigger conflict.<br>**3) Negative Control 2 (Spatial Misalignment):** `INCOMPATIBLE` GPS distance does **not** trigger conflict.<br>**4) Negative Control 3 (OOD Quarantined):** `OOD_FLAGGED` healthy-class input does **not** trigger healthy conflict.<br>**5) Negative Control 4 (Diseased Top-1):** `Pest` top-1 with Healthy inside RAPS conformal set does **not** trigger `healthy_leaf_in_stressed_canopy`. | **PASSED** |
| `test_real_cached_five_missed_slots_and_diseased_zero_fp` | Runs frozen `csef_ood_v2_calibration.json` across the exact `60` Healthy+Stressed test loop (`5` previously missed slots recovered $\rightarrow$ **`60/60`** exact) and across all **`379` non-healthy V2 test images** (`Rust`, `Mosaic`, `Frog_Leaf_Eye`, `Septoria`, `Pest`) under `sat_stress = 0.78` $\rightarrow$ **`0/379`** false healthy conflicts. | **PASSED** |
| `test_api_supports_baseline_v1_and_v2_modes` | Verifies FastAPI routes preserve default `"csef_ood"` (`v1`) when `pipeline_mode` is omitted, switch cleanly to frozen `v2` threshold (`~1.598`) and `"healthy_top1_and_in_focal"` when `pipeline_mode="csef_ood_v2"`, and persist closed-loop DB records end-to-end. | **PASSED** |

---

## 2. Legacy & Phase 9 Suites Preserved

All 29 pre-existing tests across the following modules continued to pass without regression:
- `tests/test_alignment_experiments.py` (`3 passed`)
- `tests/test_api_e2e.py` (`1 passed`)
- `tests/test_csef_ood_components.py` (`3 passed`)
- `tests/test_leaf_alignment_fusion.py` (`4 passed`)
- `tests/test_satellite_and_zones.py` (`3 passed`)
- `tests/test_spatial_temporal_gate.py` (`8 passed`)
- `tests/test_veap_innovation.py` (`4 passed`)
- `tests/test_weather_and_temporal.py` (`3 passed`)

---

## 3. Live HTTP Endpoint Smoke Check

Started `uvicorn src.api.main:app --host 127.0.0.1 --port 8021` outside sandbox and probed:
- `GET /` $\rightarrow$ `200 OK`
- `GET /api/benchmarks/phase11` $\rightarrow$ `200 OK` (`12,953` bytes JSON)
