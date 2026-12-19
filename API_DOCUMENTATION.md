# CropDoc AI 2.0 — API Documentation

Base URL: `http://127.0.0.1:8000` (interactive Swagger schema at `/docs`).

---

## 1. System & Health

- **`GET /api/health`**: Returns service status, database path, and configured leaf model directory.
- **`GET /`**: Serves the interactive Leaflet + Plotly dashboard HTML.

## 2. Field Management

- **`GET /api/fields`**: List all registered agricultural fields.
- **`POST /api/fields`**: Create or update a field.
  - Body JSON: `{ "name": str, "crop_type": str, "growth_stage": str?, "planting_date": str?, "location_name": str?, "polygon_geojson": GeoJSON Polygon }`
- **`GET /api/fields/{field_id}`**: Returns complete field state (`field`, `satellite_observations`, `zones`, `weather`, `temporal_trend`, `recurring_problem_zones`, `inspections`, `feedback`, `interventions`, `timeline_events`).

## 3. Satellite Intelligence & Weather

- **`POST /api/fields/{field_id}/satellite/sync`**:
  - Body JSON: `{ "start_date": "YYYY-MM-DD"?, "end_date": "YYYY-MM-DD"?, "mode": "auto"|"live"|"demo", "max_scenes": 6 }`
  - Acquires Sentinel-2 L2A bands via Element84 STAC COGs (or labeled demo fallback), applies SCL cloud/shadow masking, computes NDVI/NDRE/NDWI/FVC and MAD anomalies, regenerates ranked inspection zones, and updates temporal status.
- **`POST /api/fields/{field_id}/weather/sync`**:
  - Body JSON: `{ "start_date": "YYYY-MM-DD"?, "end_date": "YYYY-MM-DD"?, "mode": "auto"|"live"|"demo" }`
  - Fetches daily Open-Meteo archive weather, calculates cumulative soybean GDD (`10°C–30°C`), VPD, 7-day water balance, and contextual drought/fungal scores.

## 4. Leaf Analysis & Closed-Loop Inspections

- **`POST /api/leaf/analyze`**: Multipart form upload (`file`) for standalone calibrated leaf disease inference, image quality audit, uncertainty metrics, and Grad-CAM overlay URL.
- **`POST /api/fields/{field_id}/inspections`**: Multipart form upload (`file`, `zone_id`, `latitude`, `longitude`, `gps_uncertainty_m`, `observation_date`, `crop_type`, `growth_stage`, `visible_symptoms`).
  - Runs Leaf AI + Grad-CAM, queries weather GDD gap, evaluates the 6-check Spatial-Temporal Alignment Gate, executes Subjective Logic / Dempster-Shafer Evidential Fusion + Causal Conflict check, and persists the linked inspection record to SQLite field memory.

## 5. Farmer Feedback, Interventions & Reports

- **`POST /api/fields/{field_id}/feedback`**: Logs farmer symptoms, suspected cause, recovery status, and `verification_status` (`farmer_reported` | `agronomist_verified`).
- **`POST /api/fields/{field_id}/interventions`**: Logs field interventions (`intervention_date`, `action_type`, `description`) for pre/post-intervention satellite comparison.
- **`GET /api/fields/{field_id}/report?format=markdown|json`**: Exports an auditable inspection and field-memory report.

## 6. Benchmarks

- **`GET /api/benchmarks/leaf-model`**: Returns calibrated leaf model validation & held-out test metrics (`models/leaf_disease/metrics.json`).
- **`GET /api/benchmarks/fusion`**: Returns controlled perturbation & causal-conflict benchmark summary (`reports/fusion_benchmarks/benchmark_summary.json`).
