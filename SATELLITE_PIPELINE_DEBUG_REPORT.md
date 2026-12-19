# SATELLITE PIPELINE DEBUG REPORT

**Target Field Investigated:** `field_965d6fcc` (`Krishi Vigyan Kendra, Baramati`, `Soybean`, Malegaon Khurd, Baramati, Pune)  
**Coordinate & Geometry:** `18.144312° N, 74.523569° E` (~`140 m` reference square box, `1.948 ha`, UTM Zone 43N `EPSG:32643`, MGRS tile `43QDA`)

---

## 1. End-to-End Pipeline Trace & Root-Cause Findings

Before this investigation, the live dashboard showed `No Satellite Synced`, an empty beige OSM background with only a dashed field box, and leftover `Zone A3 (sahyadri_plot_a_Z13)` metrics (`NDVI = 0.502`, `NDRE = 0.261`, `NDWI = -0.165`, `Priority = 0.45`, `FVC = 0.50`). Tracing the full ingestion-to-render pipeline uncovered **five interacting bugs**:

### Root Cause 1 (Critical Radiometric Bug): Double-Application of Sentinel-2 BOA Offset (`-0.1`)
- **Location:** `src/satellite/client.py` (`_extract_scale_offset`) and `src/satellite/indices.py` (`compute_spectral_indices`).
- **Observed Mechanism:**
  - The configured backend uses **Element84 Earth Search STAC v1** (`https://earth-search.aws.element84.com/v1`, collection `sentinel-2-l2a`) and HTTP byte-range reads via `src/satellite/cog_reader.py` (`tifffile` + `httpx` + `pyproj`) — Google Earth Engine (`earthengine-api`) is **not** installed and `.env` is absent.
  - Element84 items carry `s2:processing_baseline = "05.13"` and `"offset": -0.1` inside `raster:bands`, **but also set `"earthsearch:boa_offset_applied": true` in `item.properties`**, indicating the `-1000` DN BOA offset has already been applied inside the Cloud-Optimized GeoTIFFs (`uint16`).
  - `_extract_scale_offset` previously ignored `earthsearch:boa_offset_applied` and subtracted `-0.1` a second time. Over `S2C_43QDA_20261209_0_L2A`, this turned physical reflectances (`green=0.0439`, `red=0.0383`, `rededge1=0.0946`, `nir=0.2511`, `swir16=0.1438`) into negative values (`green=-0.0561`, `red=-0.0617`, `rededge1=-0.0054`, `nir=0.1511`, `swir16=0.0438`).
  - In the earlier `indices.py` (`red >= -0.05` validity filter), **81.3% (183/225)** of clear vegetated land pixels (`SCL = 4, 5`) were silently discarded, collapsing `valid_fraction` to `0.1867` and marking zones `UNOBSERVABLE`. Even after widening `(red > -0.25)` without fixing `_extract_scale_offset`, clamping `-0.0617` to `0.001` inflated NDVI to `0.9440` and NDRE to `0.8828`.
- **Fix Applied:**
  1. Updated `_extract_scale_offset` in `src/satellite/client.py` to check `item.properties.get("earthsearch:boa_offset_applied", False)` and set `offset = 0.0` when `True`.
  2. Updated `compute_spectral_indices` in `src/satellite/indices.py` to tolerate minor negative overshoot (`> -0.25`) cleanly, clamp optical bands to `[0.001, 1.0]` inside the valid mask before ratios, and compute both Gao canopy NDWI `(B8 - B11)/(B8 + B11)` and McFeeters surface-water NDWI `(B3 - B8)/(B3 + B8)` when `green` (B3) is available.

### Root Cause 2: Demo vs. Live Database Contamination (`src/database/db.py`)
- **Observed Mechanism:** Inspecting `data/cropdoc.db` showed `sahyadri_plot_a` held **12 `demonstration_synthetic` passes alongside 6 live `sentinel2_l2a_stac` passes** simultaneously because `save_satellite_passes` upserted on `(field_id, scene_id)` without removing passes from the opposite provenance mode.
- **Fix Applied:** Updated `CropDocDatabase.save_satellite_passes` in `src/database/db.py` to delete opposing `is_demonstration != int(is_demo_batch)` rows for that `field_id` before inserting the new batch. Verified after sync: `field_965d6fcc` holds strictly 6 live rows (`is_demonstration=0`) and `sahyadri_plot_a` holds strictly 6 live rows (`is_demonstration=0`).

### Root Cause 3: Stale ZoneLeakage & Missing Chart Reset in Frontend (`src/dashboard/static/app.js`, `charts.js`)
- **Observed Mechanism:** When switching from `Sahyadri Soybean Plot A` (or an earlier selected zone) to an unsynced field (`zones.length == 0`) or via field cards, `state.selectedZoneId` was not cleared in `loadFieldDetail(fieldId)` and `renderZonesTable([])` only cleared `<tbody id="zonesTableBody">`, leaving `sahyadri_plot_a_Z13` inside `#zoneDetailBox`. `renderOverviewTrendChart` and `renderTemporalCharts` also skipped `Plotly.purge()` on empty pass arrays.
- **Fix Applied:** Cleared `state.selectedZoneId = null` in `loadFieldDetail`, added an explicit empty-state reset for `#zoneDetailBox` and `#zonesTableBody` in `renderZonesTable`, purged Plotly canvases on empty series, and added sync loading/disabled states in `runSync`.

### Root Cause 4: Blank Cream OSM Basemap & Missing Sentinel-2 Raster Overlays (`src/dashboard/static/maps.js`, `src/api/main.py`)
- **Observed Mechanism:** `ensureMap` defaulted `overview`, `fieldDetail`, and `zones` maps to OpenStreetMap tiles (which render uniform cream `#F2EFE9` at Zoom 17–18 over unmapped rural Baramati farmland) and never rendered actual Sentinel-2 10m pixel rasters, scale controls, or tile-failure alerts.
- **Fix Applied:**
  1. Added `render_raster_overlay_png` in `src/satellite/client.py` and `GET /api/fields/{field_id}/satellite/{scene_id}/raster.png` in `src/api/main.py` returning transparent RGBA PNGs of real cached Sentinel-2 pixels (`ndvi`, `ndre`, `ndwi`, `stress`) plus `X-Raster-Bounds-WGS84`.
  2. Updated `maps.js` to default all maps to Esri `World_Imagery` (with switcher to OSM), add metric `L.control.scale()`, attach `tileerror` warnings, and asynchronously overlay live `/raster.png` via `L.imageOverlay`.

### Root Cause 5: Silent Exception Swallowing & Missing Closest-Date Diagnostics (`src/satellite/client.py`, `src/api/main.py`)
- **Observed Mechanism:** Strict validation for malformed polygons/coordinates and closest-scene diagnostics when a cloud-filtered STAC search returned 0 scenes were absent, and API sync failures returned generic HTTP 500 rather than clean `400`/`502` responses.
- **Fix Applied:** Added `_validate_polygon_wgs84()`, `SatelliteRetrievalError`, unfiltered 180-day closest-acquisition-date reporting on empty filtered searches, strict failure propagation when `mode == "live"` or `not use_demo_fallback`, and `400`/`502` error mapping in `POST /api/fields/{field_id}/satellite/sync`.

---

## 2. Verification of Field Location & Live Sentinel-2 Retrieval (`field_965d6fcc`)

- **Field Record Status:** `Krishi Vigyan Kendra, Baramati` (`18.144312, 74.523569`, `140 m` box, `1.948 ha`). Visual comparison against Esri World Imagery confirms the box covers campus agricultural plots along with shade-net/building edges along the eastern border (`Zone A4` / `Zone B4`). **This remains a temporary campus reference box rather than a surveyed soybean plot boundary** and is now badged accordingly in Field Metadata (`Reference Campus Box (Verify Plot GIS)`).
- **Live Sentinel-2 L2A Retrieval Results (`field_965d6fcc`, 45-day window ending `2026-12-11`):**

| Date | Scene ID | Scene Cloud % | Valid Px % | Mask Cloud % | Mean NDVI | Mean NDRE | Mean NDWI (Gao) | Mean NDWI (McFeeters) | Mean Stress | Signal |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `2026-11-09` | `S2C_43QDA_20261109_0_L2A` | 0.00003% | 100.0% | 0.0% | 0.7179 | 0.4667 | 0.3274 | -0.6849 | 0.2662 | `canopy_vigor_ndvi_decline` |
| `2026-11-11` | `S2A_43QDA_20261111_0_L2A` | 0.00002% | 100.0% | 0.0% | 0.7320 | 0.5082 | 0.3422 | -0.7038 | 0.2640 | `canopy_vigor_ndvi_decline` |
| `2026-11-24` | `S2B_43QDA_20261124_0_L2A` | 3.63% | 29.8% | 70.2% | 0.5712 | 0.3578 | 0.2497 | -0.5340 | 0.1451 | `canopy_water_deficit_signal` |
| `2026-11-29` | `S2C_43QDA_20261129_0_L2A` | 58.34% | **0.0%** | **100.0%** | `None` | `None` | `None` | `None` | `None` | `insufficient_valid_observations` |
| `2026-12-04` | `S2B_43QDA_20261204_0_L2A` | 5.83% | 100.0% | 0.0% | 0.7598 | 0.5202 | 0.3272 | -0.7308 | 0.0176 | `none_detected` |
| `2026-12-09` | `S2C_43QDA_20261209_0_L2A` | 0.00012% | 100.0% | 0.0% | **0.7491** | **0.4828** | **0.3356** | **-0.7238** | **0.0595** | `none_detected` |

- **Operational Note:** Because an earlier pre-edit `uvicorn` process remained bound on `http://127.0.0.1:8000`, `/raster.png` returned 404 on port `8000` during browser inspection, while the restarted updated FastAPI app verified on `http://127.0.0.1:8001` returned **HTTP 200** for all four layers (`ndvi`, `ndre`, `ndwi`, `stress`) with live `img.leaflet-image-layer` pixel overlays and `0` console/network errors. Restarting the user's port `8000` server completes deployment on port `8000`.

---

## 3. Exact Source Files Modified

- `src/satellite/indices.py`
- `src/satellite/client.py`
- `src/database/db.py`
- `src/api/main.py`
- `src/dashboard/static/maps.js`
- `src/dashboard/static/charts.js`
- `src/dashboard/static/app.js`
- `src/dashboard/static/styles.css`
- `src/dashboard/templates/index.html`
- `tests/test_satellite_edge_cases.py`
