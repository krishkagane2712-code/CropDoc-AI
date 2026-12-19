# SATELLITE DASHBOARD FIX REPORT

## 1. Visual & Functional Deficiencies Resolved

| Area | Symptom Before Fix | Root Cause | Implemented Fix |
| :--- | :--- | :--- | :--- |
| **Geographic Basemap** | Overview, Field Detail, and Anomalies maps showed blank beige tiles over rural Baramati. | `maps.js` hardcoded `"osm"` for 3 of 4 maps; OpenStreetMap has no detailed parcel features at Zoom 17–18 in rural Malegaon Khurd. | Switched default basemap across all 4 Leaflet maps (`overviewMap`, `fieldDetailMap`, `satelliteMap`, `zonesMap`) to Esri `World_Imagery` (with live OSM switch via `#basemapSelect`), added metric `L.control.scale()`, and wired `tileerror` banners. |
| **Sentinel-2 Raster Visualization** | Maps showed only empty polygon outlines without pixel imagery. | No endpoint served the retrieved Sentinel-2 reflectance raster arrays to Leaflet. | Added `render_raster_overlay_png` (`src/satellite/client.py`) and `GET /api/fields/{field_id}/satellite/{scene_id}/raster.png` (`src/api/main.py`) with `X-Raster-Bounds-WGS84` headers; `maps.js` fetches blob overlays for `ndvi`, `ndre`, `ndwi`, and `stress` layers. |
| **Selected Zone State Leakage** | Unsynced or switched field showed stale `Zone A3 (sahyadri_plot_a_Z13)` (`NDVI=0.502`). | `loadFieldDetail` kept `state.selectedZoneId` and `renderZonesTable([])` did not clear `#zoneDetailBox`. | Reset `state.selectedZoneId = null` in `loadFieldDetail`, added empty-state clearing in `renderZonesTable` and `Plotly.purge` in `charts.js`, and passed `selectedSat` cleanly to `renderAllMaps`. |
| **Provenance & Loading States** | Demo vs. live ambiguity; no sync progress indicator or campus reference warning. | Generic badge text and unsignaled async sync clicks. | Disabled `#syncLiveBtn`/`#syncDemoBtn` during sync with status text; explicitly labeled `DEMO SYNTHETIC (...) — Not Live Data` vs `Live Sentinel-2 L2A (...)`; added `Reference Campus Box (Verify Plot GIS)` indicator for Baramati/Malegaon Khurd; added `#satRasterStatus` & `#zonesRasterStatus`. |

---

## 2. Modified Dashboard & Backend Files

1. `src/satellite/indices.py` — PB04/05 negative-overshoot tolerance, physical reflectance clamping `[0.001, 1.0]`, and dual Gao + McFeeters NDWI calculation.
2. `src/satellite/client.py` — `earthsearch:boa_offset_applied` double-offset fix in `_extract_scale_offset`, polygon validation (`_validate_polygon_wgs84`), `SatelliteRetrievalError`, unfiltered closest-date lookup on empty STAC search, `green` (B3) ingestion, and `render_raster_overlay_png`.
3. `src/database/db.py` — `save_satellite_passes` enforces strict `is_demonstration` isolation per field.
4. `src/api/main.py` — `400`/`502` error mapping on `POST /api/fields/{field_id}/satellite/sync` and new `GET /api/fields/{field_id}/satellite/{scene_id}/raster.png` endpoint.
5. `src/dashboard/static/maps.js` — Esri imagery default on all maps, scale bars, `tileerror` alerts, race-safe async `L.imageOverlay` fetching, and `#satRasterStatus` / `#zonesRasterStatus` updates.
6. `src/dashboard/static/charts.js` — `Plotly.purge` cleanup on empty satellite arrays.
7. `src/dashboard/static/app.js` — `selectedZoneId` reset, empty `#zoneDetailBox` reset, loading indicator on sync buttons, demo/live badges, and Baramati reference-box badge.
8. `src/dashboard/templates/index.html` & `src/dashboard/static/styles.css` — `#satRasterStatus`, `#zonesRasterStatus`, and `.cropdoc-pixelated-raster` styling.
9. `tests/test_satellite_edge_cases.py` — 10 edge-case and integration regression tests.

---

## 3. Preserved Artifacts & Verification

- Preserved leaf disease ResNet-18 checkpoint weights, calibration artifacts (`v1` / `v2`), baseline / CSEF-OOD evaluation pipelines, and existing `eval_*` / `demo_pune_*` cache files untouched.
- Confirmed via `.\.venv\Scripts\python.exe -m pytest -v` (`42 passed` in `42.35s`) and live browser verification on restarted FastAPI server (`http://127.0.0.1:8001`).
- **User Action Needed on Port 8000:** If your browser tab is open on the older `uvicorn` instance already bound to `127.0.0.1:8000` before this fix, restart that terminal's `uvicorn src.api.main:create_app --factory --host 127.0.0.1 --port 8000` process so port `8000` serves the new `/raster.png` route (and hard-refresh the browser tab).
