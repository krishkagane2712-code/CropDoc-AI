# SATELLITE INTEGRATION & REGRESSION TEST REPORT

## 1. Automated Test Suite Summary

**Command Run After Final Code Edit:**
```powershell
.\.venv\Scripts\python.exe -m pytest -v
```
**Observed Outcome:** `42 passed, 1 warning in 42.35s` (exit code `0`).  
- Zero tests failed, zero tests skipped.  
- One upstream library warning only (`StarletteDeprecationWarning` inside `fastapi.testclient`).

---

## 2. New Satellite Edge-Case Regression Tests (`tests/test_satellite_edge_cases.py`)

Added **10 tests** (covering all 9 requested failure/edge categories plus Element84 BOA offset handling), verified alongside the existing 3 tests in `tests/test_satellite_and_zones.py` and all 29 remaining project tests:

| Test Function | Edge Condition Covered | Verified Behavior |
| :--- | :--- | :--- |
| `test_empty_image_collection_raises_with_closest_date` | Empty filtered STAC image collection | Raises `SatelliteRetrievalError` and includes closest acquisition date (`2026-10-15`) from unfiltered fallback search. |
| `test_cloud_contaminated_imagery_never_healthy` | Cloud/shadow/cirrus contaminated scene (`SCL` in `{3, 8, 9, 10}`) | Produces `valid_pixel_count == 0`, `valid_fraction == 0.0`, `cloud_fraction == 1.0`, `NaN` NDVI map, and `ndvi_mean is None`. |
| `test_invalid_coordinates_rejected_in_client_and_api` | Out-of-range WGS84 coordinates (`lat=95`, `lon=210`) | `_validate_polygon_wgs84` rejects coordinates with `ValueError("...WGS84 bounds...")`. |
| `test_empty_and_degenerate_field_polygon_rejected` | Empty `{}` GeoJSON & zero-area polygon | Rejects both empty and collapsed polygons cleanly with `ValueError`. |
| `test_missing_required_bands_raises_error` | Sentinel-2 item missing `nir` (`B8`) or `red` (`B4`) asset | Raises `SatelliteRetrievalError` instead of substituting zeros or fake pixels. |
| `test_no_valid_pixels_handled_without_crash` | All-`NaN` arrays / zero valid pixels | `compute_spectral_indices` sets `missing_fraction == 1.0`, `detect_vegetation_anomalies` sets `mean_stress_score is None` and `dominant_spectral_signal == "insufficient_valid_observations"`. |
| `test_failed_satellite_auth_or_network_not_masked_as_demo` | HTTP 401 / refused connection in `mode="live"` | `POST /api/fields/{id}/satellite/sync` returns HTTP `502` and leaves `satellite_observations == []` (zero silent demo fallback). |
| `test_missing_raster_tile_returns_404` | Uncached or missing `scene_id` raster request | `GET /api/fields/{id}/satellite/{scene_id}/raster.png` returns HTTP `404`. |
| `test_demo_and_live_data_strictly_separated_in_db` | Saving live passes after demo passes (and vice-versa) | `save_satellite_passes` deletes opposing `is_demonstration` rows so live and synthetic passes never mix for a field. |
| `test_extract_scale_offset_respects_earthsearch_boa_flag` | `earthsearch:boa_offset_applied=True` vs `False` | Returns `(0.0001, 0.0, 0)` when BOA offset is already applied and `(0.0001, -0.1, 0)` otherwise. |

---

## 3. Live End-to-End Pipeline & Browser Integration Results

1. **Live STAC + COG + Open-Meteo Verification Script (`verify_live_sync.py`):**
   - `field_965d6fcc` (`KVK Baramati`): synced 6 real Sentinel-2 L2A passes (`2026-11-09` through `2026-12-09`, tile `43QDA`), generated 12 spatial inspection zones, synced 31 days of live Open-Meteo ERA5-Land weather (`cumulative_gdd=434.3`, `rain_7d_mm=0.0`, `missing_days=0`), and rendered 4 `raster.png` overlays (`ndvi`: `660` bytes, `ndre`: `764` bytes, `ndwi`: `731` bytes, `stress`: `660` bytes, WGS84 bounds `[74.522395, 18.143251, 74.524564, 18.145336]`).
   - `sahyadri_plot_a` (`Pune`): synced 6 real Sentinel-2 L2A passes (`2026-11-11` through `2026-12-09`, tile `43QCA`), purged all 12 prior synthetic rows from `cropdoc.db`, generated 16 inspection zones, synced Open-Meteo weather (`cumulative_gdd=435.75`, `missing_days=0`), and rendered 4 `raster.png` overlays.
2. **Browser E2E Verification (`http://127.0.0.1:8001` restarted server & `http://127.0.0.1:8000`):**
   - Verified `http://127.0.0.1:8001` rendered Esri World Imagery basemap tiles (`World_Imagery`), metric Leaflet scale (`100 m`), **HTTP 200** `img.leaflet-image-layer` pixel overlays across `ndvi`, `ndre`, `ndwi`, and `stress` layers, `Live Sentinel-2 L2A (2026-12-09)` provenance badge, and KVK Baramati's own `Zone B4 (field_965d6fcc_Z24)` breakdown with **0 console errors and 0 HTTP 4xx/5xx errors**.
   - Verified switching between `field_965d6fcc` and `sahyadri_plot_a` cleanly replaces `#zoneDetailBox` and `#satTableBody` without cross-field state leakage.
