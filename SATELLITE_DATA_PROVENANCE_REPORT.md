# SATELLITE DATA PROVENANCE REPORT

This report traces the exact origin, calculation formula, and provenance classification of every field, satellite pass, weather summary, and inspection-zone value displayed in CropDoc AI.

---

## 1. Provenance of Original Screenshot Values (`Zone A3 / sahyadri_plot_a_Z13`)

In the initial screenshot of `Krishi Vigyan Kendra, Baramati` (`field_965d6fcc`), the dashboard displayed `No Satellite Synced` alongside populated metrics (`NDVI = 0.502`, `NDRE = 0.261`, `NDWI = -0.165`, `Priority score = 0.45`, `FVC purity = 0.50`) for `Zone A3 (sahyadri_plot_a_Z13)`:

| Displayed Value | Origin in App | Provenance Classification | Root Explanation |
| :--- | :--- | :--- | :--- |
| Field header `Krishi Vigyan Kendra, Baramati` (`1.948 ha`, `Malegaon Khurd, Baramati, Pune`) | `fields` table (`field_965d6fcc`) | **Database-cached / Reference Campus Coordinate** | Registered square box (`140 m` around `18.144312, 74.523569`); not a surveyed farmer plot boundary. |
| Status `No Satellite Synced` | `app.js` when `sat.length == 0` | **Database-cached (empty)** | No synced rows existed yet for `field_965d6fcc` at screenshot capture time. |
| `Zone A3 (sahyadri_plot_a_Z13)` (`NDVI=0.502`, `NDRE=0.261`, `NDWI=-0.165`, `Priority=0.45`, `FVC=0.50`) | `seed_demo_fields` -> `generate_demonstration_timeseries` -> `sahyadri_plot_a` | **Demo/Synthetic (leaked via stale DOM)** | Synthesized demonstration pixels from seeded `sahyadri_plot_a` left inside `#zoneDetailBox` when switching fields because `renderZonesTable([])` did not reset `#zoneDetailBox`. |

---

## 2. Provenance of Post-Fix Live Database Records (`data/cropdoc.db`)

After fixing `_extract_scale_offset` and `CropDocDatabase.save_satellite_passes`, both fields in `data/cropdoc.db` contain strictly **Live** data (`is_demonstration = 0`), with zero mixed synthetic rows:

### A. `field_965d6fcc` (`Krishi Vigyan Kendra, Baramati`)
- **Geometry Provenance:** `Reference Campus Box (Verify Plot GIS)` — `18.144312, 74.523569` (`1.948 ha`). Visually verified over Esri World Imagery: encompasses KVK experimental plots on the west/center and partial greenhouse/shade-net roofs on the east edge.
- **Satellite Provenance (`is_demonstration = 0`, `data_source = "sentinel2_l2a_stac"`):**
  - Source: Element84 Earth Search STAC v1 (`sentinel-2-l2a`), AWS S3 Sentinel-2 L2A COGs (`10 m` B3/B4/B8, `20 m` B5/B11/SCL resampled onto `10 m` UTM grid `EPSG:32643`).
  - Latest scene (`2026-12-09`, `S2C_43QDA_20261209_0_L2A`): **Live satellite-derived** (`NDVI = 0.7491`, `NDRE = 0.4828`, `Gao NDWI = 0.3356`, `McFeeters NDWI = -0.7238`, `FVC = 0.7905`, `Stress = 0.0595`, `Valid = 100.0%`).
  - Cloudy scene (`2026-11-29`, `S2C_43QDA_20261129_0_L2A`, SCL `8/10`): **Live satellite-derived cloud mask** (`Valid = 0.0%`, `Cloud = 100.0%`, all index outputs explicitly `None`).
- **Zone Provenance (`12` spatial grid zones, top 4 after live sync):**
  - **Live spatial raster-derived** (computed directly in `src/zones/zoning.py` from UTM-clipped `10 m` pixels and multi-pass historical anomaly history):
    - `Zone B4 (field_965d6fcc_Z24)`: `LOW`, `priority_score = 0.171`, `evsi_score = 0.171`, `mean_ndvi = 0.6322`, `mean_ndre = 0.3487`, `mean_ndwi = 0.2815`, `mean_fvc = 0.5796`, `valid_coverage_fraction = 1.000`, `persistence_ratio = 0.400`, `mean_stress_score = 0.0897`.
    - `Zone A4 (field_965d6fcc_Z14)`: `LOW`, `priority_score = 0.154`, `mean_ndvi = 0.4255`, `mean_fvc = 0.3112` (lower vegetation fraction reflects east-border roof/road edges within the 140m test box).
    - `Zone A1 (field_965d6fcc_Z11)`: `LOW`, `priority_score = 0.148`, `mean_ndvi = 0.8085`, `mean_fvc = 0.8723`.
    - `Zone C4 (field_965d6fcc_Z34)`: `LOW`, `priority_score = 0.133`, `mean_ndvi = 0.7198`, `mean_fvc = 0.7354`.
- **Weather Provenance:** `Open-Meteo ERA5-Land / Historical Weather API` (`is_demonstration = False`, `2026-11-09` to `2026-12-09`, `rain_7d_mm = 0.0`, `cumulative_gdd = 434.3`, `missing_days = 0`).

### B. `sahyadri_plot_a` (`Sahyadri Soybean Plot A`)
- **Satellite Provenance (`is_demonstration = 0`, `data_source = "sentinel2_l2a_stac"`):**
  - 6 live passes (`2026-11-11` to `2026-12-09`, tile `43QCA`), latest `S2C_43QCA_20261209_0_L2A` (`Valid = 100.0%`, `NDVI = 0.1014`, `NDRE = 0.0506`, `Gao NDWI = -0.0806`). Notice these low vegetation values accurately reflect the underlying Pune coordinate surface rather than synthetic demo values (`0.502`) that previously contaminated the table.
  - Top zone (`Zone A1 / sahyadri_plot_a_Z11`): `MEDIUM`, `priority_score = 0.397`, `mean_ndvi = 0.2176`, `mean_stress_score = 0.3005`.

---

## 3. Exact Formulas & Index Definitions in Code

| Metric | Implementation Formula (`src/satellite/indices.py` & `src/zones/zoning.py`) | Bounds / Null Policy |
| :--- | :--- | :--- |
| **NDVI** | `(B8 - B4) / (B8 + B4)` (`nir` and `red`, clipped to `[0.001, 1.0]` inside `valid_mask`) | `[-1, 1]`; `NaN` / `None` on SCL `3, 8, 9, 10` or non-finite optical bands |
| **NDRE** | `(B8 - B5) / (B8 + B5)` (`nir` and `rededge1` resampled from 20m) | `[-1, 1]`; `NaN` when cloud-masked or missing band |
| **NDWI (Gao Canopy)** | `(B8 - B11) / (B8 + B11)` (`nir` and `swir16` resampled from 20m; primary `ndwi` output) | `[-1, 1]`; tracks canopy water content |
| **NDWI (McFeeters)** | `(B3 - B8) / (B3 + B8)` (`green` and `nir`; stored as `ndwi_mcfeeters_mean` in metadata) | `[-1, 1]`; tracks open surface water vs. land/vegetation |
| **FVC** | `0.70 * ((NDVI - 0.15)/0.70)^1.5 + 0.30 * ((NDRE - 0.08)/0.52)` clipped `[0, 1]` | `[0, 1]` heuristic blend (not ground-calibrated LAI) |
| **Priority Score** | `0.40 * severity + 0.25 * persistence + 0.20 * deterioration + 0.15 * area_impact` | `UNOBSERVABLE` (`score=0.0`) if `valid_coverage_fraction < 0.25`; else `HIGH (>=0.62)`, `MEDIUM (>=0.34)`, `LOW` |
| **EVSI Score** | `priority_score * valid_coverage_fraction / (1 + 0.6 * prior_inspections)` (`0.20` when `UNOBSERVABLE`) | Value-of-information inspection ranking heuristic |

---

## 4. Demo / Live Isolation Safeguards

1. **Database Isolation (`src/database/db.py`):** `save_satellite_passes` deletes `is_demonstration != int(is_demo_batch)` per `field_id` prior to inserting passes.
2. **Backend Strictness (`src/satellite/client.py`, `src/api/main.py`):** Sync requests with `mode="live"` set `use_demo_fallback=False` and raise `SatelliteRetrievalError` (mapped to HTTP `502`, or HTTP `400` on invalid geometry) instead of falling back to synthetic data.
3. **UI Labeling (`src/dashboard/static/app.js`, `maps.js`):** `#dataSourceBadge`, `#satTableBody`, `#fieldDetailMetaBox`, `#satRasterStatus`, and `#zonesRasterStatus` prominently label synthetic passes `DEMO SYNTHETIC (...) — Not Live Data` and suppress raster image overlays on demo passes.
