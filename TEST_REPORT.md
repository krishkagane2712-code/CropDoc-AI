# CropDoc AI 2.0 — Test & Verification Report

**Test Date:** 2026-12-10  
**Runner:** `.\.venv\Scripts\python.exe -m pytest -v` (Python 3.13.17, PyTorch 2.11.0+cu128, CUDA RTX 5060)

---

## 1. Automated Test Suite Summary

**Result:** **22 / 22 PASSED** (`10.67s`, 0 failures).

| Test File | Tests | Scope Verified | Result |
|---|---|---|---|
| `tests/test_spatial_temporal_gate.py` | 8 | Preserved v1 `calculate_alignment`, validation errors, zero-day tolerance | 8 PASSED |
| `tests/test_alignment_experiments.py` | 3 | Monotonic score decay with distance, time gap, and GPS uncertainty | 3 PASSED |
| `tests/test_satellite_and_zones.py` | 3 | SCL cloud/shadow masking (`NaN`), MAD anomaly detection, demo time-series & HIGH/MEDIUM/LOW/UNOBSERVABLE zone ranking | 3 PASSED |
| `tests/test_weather_and_temporal.py` | 3 | Soybean GDD & VPD formulas, weather context, 5 temporal monitoring states + pre/post-intervention comparison | 3 PASSED |
| `tests/test_leaf_alignment_fusion.py` | 4 | Image quality gate rejection, real leaf inference + Grad-CAM generation, 4-state continuous alignment gate, causal conflict preservation (`healthy_leaf_in_stressed_canopy -> VERIFY`) | 4 PASSED |
| `tests/test_api_e2e.py` | 1 | Full closed-loop FastAPI workflow (`create_field`, invalid GeoJSON `400`, satellite/weather sync, image inspection upload, feedback, intervention, Markdown & JSON report export) | 1 PASSED |

---

## 2. Live External Integration & Server Verification

- **Live Sentinel-2 L2A STAC + COG Windowed Reads:** Tested against `https://earth-search.aws.element84.com/v1` (`sentinel-2-l2a`) on a Pune soybean polygon (`lat ~ 18.515, lon ~ 73.855`, `2026-10-01` to `2026-10-31`). Successfully retrieved 4 real scenes (`S2C_43QCA_20261020_0_L2A`, `S2A_43QCA_20261022_0_L2A`, `S2B_43QCA_20261025_0_L2A`, `S2C_43QCA_20261030_0_L2A`), computed NDVI/NDRE/NDWI/FVC, and prioritized 25 sub-field zones (`HIGH` top zone `demo_pune_Z25`, score `0.6323`).
- **Live Open-Meteo Archive Weather:** Tested against `https://archive-api.open-meteo.com/v1/archive` (`2026-10-01` to `2026-10-31`). Retrieved `31` valid daily records, cumulative GDD `504.6 °C·day`, 7-day rain `7.6 mm`.
- **Live Uvicorn HTTP Server Probe:** Started `uvicorn src.api.main:app --host 127.0.0.1 --port 8765` and verified `200 OK` on `/`, `/static/app.js`, `/static/styles.css`, `/api/health`, `/api/fields`, `/api/fields/sahyadri_plot_a`, `/api/benchmarks/leaf-model`, `/api/benchmarks/fusion`, and `/api/fields/sahyadri_plot_a/report`.
