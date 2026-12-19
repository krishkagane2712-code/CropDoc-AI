# CropDoc AI 2.0 — Complete Frontend Redesign Report

> **Scope & Preservation Rule:** Completely redesigned the web dashboard frontend (`src/dashboard/`) into a modular agritech geospatial & scientific intelligence platform while preserving all existing FastAPI routes, SQLite schemas, `ResNet-18` checkpoints, `CSEF-OOD` (`v1` & `v2`), `V-EAP` geostatistical pooling, and `baseline` workflows untouched.

---

## 1. Visual Design System & Identity (`src/dashboard/static/styles.css`)

- **Agricultural Identity:** Replaced generic SaaS styling with a botanical agritech color system using deep forest navigation (`#0F291E`), botanical pine highlights (`#1B6B3A`), sage/lime data accents (`#4B7A5E`, `#65A30D`), warm canvas background (`#F6F8F5`), and restrained bordered cards (`#DCE5DD`).
- **Semantic Status Tokens:** Strictly mapped status colors by agricultural meaning rather than decorative gradients:
  - Healthy / Compatible / Improving: Muted Green (`#15803D` / `#EAF7EE`)
  - Moderate Stress / Verify / Partial Alignment: Amber (`#B45309` / `#FEF5E7`)
  - Severe Stress / High Priority / Conflict / OOD Flagged: Terracotta Red (`#B91C1C` / `#FDECEC`)
  - Insufficient Evidence / Pending Check: Muted Yellow (`#854D0E` / `#FEF9C3`)
  - Masked Cloud / Unavailable Data: Neutral Slate (`#475569` / `#F1F5F9`)
- **Typography & Responsive Polish:** `Inter` UI typography paired with monospace coordinates/telemetry; responsive mobile drawer navigation (`<= 900px`), `min-width: 0` grid containment, horizontal table scroll containers (`.table-wrap`), and automatic `Plotly.Plots.resize()` + Leaflet `fitBounds()` updates on tab switches and viewport resizing.

---

## 2. Structured Navigation Architecture (`src/dashboard/templates/index.html`)

### Left Sidebar (5 Groups, 15 Functional Views)
- **MAIN:** `Overview`, `My Fields`
- **MONITORING:** `Satellite Intelligence`, `Crop Stress & Anomalies`, `Temporal Monitoring`, `Weather Intelligence`
- **FIELD OPERATIONS:** `Field Inspections`, `Leaf Disease Analysis`, `Field Memory`, `Farmer Feedback`
- **INTELLIGENCE:** `Evidence Alignment & Fusion`, `Model Intelligence`, `Benchmarks`
- **MANAGEMENT:** `Reports`, `Settings`

### Persistent Top Navigation Bar & Dual Experience Modes
- Persistent **Active Field Selector**, **Crop Filter**, **Satellite Pass Date Selector**, **New Field Modal Trigger**, **Active Alerts Popover** (`#notifPopover`), and **View Mode Segmented Control**:
  - **Farmer / Agronomist Mode (`farmer`):** Plain-language screening guidance, zone inspection actions, and minimal technical jargon (`body.view-farmer` hides `.research-only` panels cleanly).
  - **Technical / Research Mode (`research`):** Full scientific observability including raw NDVI/NDRE/NDWI/FVC indices, EVSI scores, Mahalanobis distances & Energy z-scores, RAPS conformal sets, canonical focal hypotheses, Dempster-Shafer $2^\Theta$ BPA masses, V-EAP semivariograms, pipeline mode selectors (`baseline` / `csef_ood` / `csef_ood_v2`), and full benchmark tables.

---

## 3. Modular Frontend File Inventory & API Integrations

| File | Responsibility | Backend Endpoints Consumed |
|---|---|---|
| `src/dashboard/templates/index.html` | Multi-group sidebar shell, topbar controls, dual-view layout markup across all 15 views | Serves on `GET /` |
| `src/dashboard/static/styles.css` | Agritech color variables, semantic badges, 9-stage flow cards, dropzone, responsive breakpoints | Static `/static/styles.css` |
| `src/dashboard/static/api.js` | Shared app state store, `localStorage` view/pipeline persistence, `fetch` error handling, spectral color ramps (`colorForSpectralLayer`), badge/formatting helpers | All JSON API endpoints |
| `src/dashboard/static/maps.js` | Multi-map Leaflet GIS controller (`overviewMap`, `fieldDetailMap`, `satelliteMap` with Esri World Imagery / OSM basemaps & live 5-layer choropleth switching for NDVI/NDRE/NDWI/Stress/Priority, `zonesMap` click-to-GPS picker) | `field.polygon_geojson`, `zones`, `inspections` from `GET /api/fields/{id}` |
| `src/dashboard/static/charts.js` | Plotly visualization suite: Overview NDVI/Stress chart, Multi-pass Temporal indices, Cloud masking stack chart, Daily Weather/GDD chart, Leaf probability bars, Alignment $\gamma$ bars, Dempster-Shafer Belief vs BetP, V-EAP Semivariogram, Per-Class Model metrics, Phase 11 Coverage/AURC chart | Dynamic field & benchmark API payloads |
| `src/dashboard/static/app.js` | Navigation controller, portfolio multi-field aggregation, 9-stage CSEF-OOD evidence flow renderer, drag-and-drop Leaf upload, inspection/feedback/intervention forms, report previewer, benchmark & system health loaders | `GET/POST /api/fields`, `GET /api/fields/{id}`, `/satellite/sync`, `/weather/sync`, `POST /api/leaf/analyze`, `POST /api/fields/{id}/inspections`, `/feedback`, `/interventions`, `/report`, `/api/benchmarks/{leaf-model,fusion,csef-ood,phase11}`, `GET /api/health` |

---

## 4. End-to-End Verification Results

### A. Automated Backend & API Regression Suite
- Command: `.\.venv\Scripts\python.exe -m pytest -v`
- Result: **All 32 tests passed** (`tests/test_api_e2e.py`, `tests/test_phase11_refinements.py`, `tests/test_csef_ood_components.py`, `tests/test_leaf_alignment_fusion.py`, `tests/test_satellite_and_zones.py`, `tests/test_veap_innovation.py`, `tests/test_weather_and_temporal.py`, `tests/test_alignment_experiments.py`, `tests/test_spatial_temporal_gate.py`).

### B. Live Browser Verification (`http://127.0.0.1:8025`)
Verified interactively via headless browser QA across Desktop (`1440×900`) and Mobile (`390×844`):
- **Console & Network Health:** `0` JavaScript console errors, `0` uncaught page errors, `0` failed HTTP requests.
- **Navigation & Modes:** All 15 sidebar routes rendered without errors; switching between `Farmer / Agronomist` and `Technical / Research` toggled `.research-only` panels cleanly; active field, crop filter, and satellite pass date selectors updated visible metrics accurately.
- **Interactive GIS Maps:** `satelliteMap` switched basemaps cleanly and rendered all 5 spectral/priority layers (`NDVI`, `NDRE`, `NDWI`, `Stress Score`, `Priority Tier`) with synchronized dynamic legends and hover tooltips.
- **Leaf Uploads & Pipeline Modes:** Tested geotagged Field Inspection upload using **`csef_ood_v2`** (`VERIFY`, Grad-CAM, alignment `COMPATIBLE`) and standalone Leaf upload using **`baseline`**, confirming both modes and the **9-stage Evidence Alignment & Fusion flow** (`evidenceFlowContainer`, Belief/BetP chart, $2^\Theta$ power-set BPA, V-EAP semivariogram) render cleanly.
- **Responsive Verification (`1440×900` & `390×844`):** After fixing initial CSS Grid card sizing (`min-width: 0`) and tab-switch `Plotly.Plots.resize()` + Leaflet `fitBounds()` logic, re-verification confirmed **`0` horizontal viewport overflow**, **`0` overflowing Plotly SVGs**, **`0` overflowing tables**, properly closing/opening mobile drawer navigation, and properly centered Leaflet map bounds on mobile.
