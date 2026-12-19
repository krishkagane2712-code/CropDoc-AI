# SECOND FIELD END-TO-END TEST REPORT

**Test Server:** Existing CropDoc AI 2.0 Web Application (`http://127.0.0.1:8001/`)  
**Registered Field ID:** `field_1323001f` (`KVK Narayangaon Demo Farm, Junnar`)  
**Preserved First Field:** `field_965d6fcc` (`Krishi Vigyan Kendra, Baramati`, untouched)  
**Verified Automated Suite:** `.\.venv\Scripts\python.exe -m pytest -v` → **42 passed, 1 warning in 44.40s**

---

## 1. Selected Field & Why It Was Selected

**Selected Field:** **Gramonnati Mandal Krishi Vigyan Kendra (KVK), Narayangaon Demo Farm — Junnar, Pune District, Maharashtra**

Selection rationale compared against 4 other evaluated Pune candidates (`CoAP Agronomy/Botany Farm`, `ARI Hol Farm Baramati`, `ICAR-DOGR Rajgurunagar`, `Perne Rural Belt`) on live `2026-12-09` Sentinel-2 L2A imagery:

| Candidate | Location / Subdistrict | MGRS Tile | Sentinel-2 Scene | Best 140m Block NDVI | Selection Notes |
| :--- | :--- | :---: | :--- | :---: | :--- |
| **KVK Narayangaon Demo Farm (Selected)** | **Narayangaon, Junnar** (`19.1009, 73.9727`) | `43QCB` | `S2C_43QCB_20261209_0_L2A` | **mean 0.708 (p25 0.686)** | Publicly documented ICAR KVK demonstration campus (`~21.17 ha` farm), distinct northern Pune region (Junnar), distinct Sentinel-2 tile (`43QCB`), high uniform canopy cover. |
| College of Agriculture Pune Farm | Shivajinagar, Pune (`18.5408, 73.8468`) | `43QCA` | `S2C_43QCA_20261209_0_L2A` | mean 0.547 (p25 0.498) | Surrounded by urban buildings/canals inside Pune city (`window_med=0.344`). |
| ARI Hol Farm | Baramati West (`18.1092, 74.3535`) | `43QDA` | `S2C_43QDA_20261209_0_L2A` | mean 0.778 (p25 0.752) | Shares same Baramati region and `43QDA` tile as KVK Baramati. |
| ICAR-DOGR Rajgurunagar | Khed (`18.8590, 73.8933`) | `43QCA` | `S2C_43QCA_20261209_0_L2A` | mean 0.656 (p25 0.572) | Primarily onion/garlic research station. |
| Perne Rural Belt | Haveli/Shirur (`18.6332, 74.0683`) | `43QCA` | `S2C_43QCA_20261209_0_L2A` | mean 0.793 (p25 0.788) | Active agricultural parcel, but no named institutional demonstration farm record. |

---

## 2. Geographic Sources & Coordinate Verification

- **Institutional Records:** Gramonnati Mandal's Krishi Vigyan Kendra (KVK), Narayangaon, Pune-Nashik Highway, Taluka Junnar, District Pune, Maharashtra `410504` (`kvknarayangaon.in`, `icar.org.in`, `kisaanhelpline.com`).
- **Campus Coordinate Reference:** `19° 6' 10" N, 73° 58' 19" E` (`19.1028° N, 73.9719° E`, Wikimapia / KVK directory).
- **Selected Cultivated Block Coordinates:** `19.1009° N, 73.9727° E` (~220 m south of the campus point marker, inside the vegetated instructional demonstration farm verified on Sentinel-2 `S2C_43QCB_20261209_0_L2A` and Esri World Imagery).
- **Separation from KVK Baramati:** >120 km NNW of `18.1443° N, 74.5235° E` (different agro-subregion and different MGRS tile `43QCB` vs `43QDA`).

---

## 3. Field Boundary & Area Provenance

- **Form Limitation Documented:** The existing `#newFieldForm` modal (`src/dashboard/templates/index.html` / `src/dashboard/static/app.js`) accepts center latitude (`step="0.0001"`), center longitude (`step="0.0001"`), and approximate plot width in meters (`newSizeM`), constructing an axis-aligned WGS84 bounding square (`polygon_geojson`) rather than arbitrary surveyed parcel vertices.
- **Surveyed Reference Context:** KVK Narayangaon instructional/demonstration farm spans ~`21.17 ha` within a `51.5-acre` campus, with Frontline Demonstration blocks documented at `2–4 ha`. The registered `140 m` box gives a `1.949 ha` (`202` Sentinel-2 10m pixels) sampling block inside the farm:
  - **Stored GeoJSON Polygon (`data/cropdoc.db`):**
    `[[[73.97203454471996, 19.100271182177504], [73.97336545528005, 19.100271182177504], [73.97336545528005, 19.101528817822494], [73.97203454471996, 19.101528817822494], [73.97203454471996, 19.100271182177504]]]`
- **Crop & Growth Stage Provenance:** KVK Narayangaon conducts oilseed/soybean Kharif FLDs alongside pulses and Rabi vegetables; because current December cultivar identity inside this exact `1.949 ha` block cannot be verified from remote sensing alone, **Crop Type = `UNKNOWN`** and **Growth Stage = `UNVERIFIED`**.

---

## 4. Actual Registration Values

Submitted through the existing **+ New Field** modal (`#openNewFieldBtn` → `#newFieldForm` → `POST /api/fields`):

| Form Field | Entered Value | Stored DB Column (`fields`) |
| :--- | :--- | :--- |
| Field Name | `KVK Narayangaon Demo Farm, Junnar` | `name` (`field_id = field_1323001f`) |
| Crop Type | `UNKNOWN` | `crop_type` |
| Growth Stage | `UNVERIFIED` | `growth_stage` |
| Location Label | `Gramonnati Mandal KVK, Narayangaon, Junnar, Pune` | `location_name` |
| Center Latitude | `19.1009` | `centroid_lat` |
| Center Longitude | `73.9727` | `centroid_lon` |
| Approx Plot Width | `140` m | `area_ha = 1.949` |

Verified simultaneously in `#fieldSelect` and **My Fields**: `Krishi Vigyan Kendra, Baramati` (`field_965d6fcc`, `1.948 ha`, `NDVI 0.75`), `Sahyadri Soybean Plot A` (`sahyadri_plot_a`, `2.43 ha`), and `KVK Narayangaon Demo Farm, Junnar` (`field_1323001f`, `1.949 ha`). Zero stale Baramati zones or charts leaked onto the initial unsynced `field_1323001f` view.

---

## 5. Live Sentinel-2 Scenes & Weather Retrieved (`Sync Live Sentinel-2 & Weather`)

Triggered via `#syncLiveBtn` (`POST /api/fields/field_1323001f/satellite/sync` & `/weather/sync`, `mode="live"`):

- **Data Source:** Element84 Earth Search STAC v1 (`sentinel2_l2a_stac`, `is_demonstration = False`, `earthsearch:boa_offset_applied = True` handled cleanly without double-offset).
- **Live Raster Bounds (`WGS84`):** `[73.971589, 19.099819, 73.973857, 19.102001]` (`202` pixels inside field mask per pass; `raster.png` sizes e.g. `688` bytes for `ndvi`).
- **Live Weather (`Open-Meteo ERA5-Land / Historical Weather API`, `is_demonstration = False`):**
  - Window: `31` days, `missing_days = 0`, `cumulative_gdd = 389.0 °C·d`, `rain_7d_mm = 0.0`, `water_balance_7d_mm = -25.39 mm`, `drought_context_score = 0.442`, `foliar_fungal_context_score = 0.300`.

---

## 6. NDVI, NDRE & NDWI Results (`field_1323001f`)

| Acquisition Date | Scene ID | Scene Cloud % | Valid Pixels | Cloud Mask Frac | Mean NDVI | Mean NDRE | Mean NDWI (Gao) | Mean NDWI (McFeeters) | Mean FVC | Mean Stress |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `2026-11-14` | `S2B_43QCB_20261114_0_L2A` | 15.09% | 202 / 202 (`1.0`) | `0.0` | `0.6157` | `0.4556` | `0.2619` | `-0.5798` | `0.6008` | `0.1784` |
| `2026-11-24` | `S2B_43QCB_20261124_0_L2A` | 0.29% | 202 / 202 (`1.0`) | `0.0` | `0.6472` | `0.4656` | `0.2601` | `-0.6104` | `0.6464` | `0.1988` |
| `2026-11-29` | `S2C_43QCB_20261129_0_L2A` | 47.14% | 202 / 202 (`1.0`) | `0.0` | `0.4843` | `0.3268` | `0.2432` | `-0.4487` | `0.3760` | `0.7442` |
| `2026-12-01` | `S2A_43QCB_20261201_0_L2A` | 56.10% | **0 / 202 (`0.0`)** | **`1.0`** | **`None`** | **`None`** | **`None`** | **`None`** | **`None`** | **`None`** |
| `2026-12-04` | `S2B_43QCB_20261204_0_L2A` | 5.90% | 202 / 202 (`1.0`) | `0.0` | `0.6574` | `0.4709` | `0.2481` | `-0.6231` | `0.6623` | `0.0259` |
| `2026-12-09` | `S2C_43QCB_20261209_0_L2A` | 0.0008% | 202 / 202 (`1.0`) | `0.0` | **`0.7091`** | **`0.4770`** | **`0.2623`** | `-0.6708` | **`0.7331`** | **`0.0243`** |

- Temporal trajectory (`2026-11-14` → `2026-12-09`): `IMPROVING` (`ΔNDVI = +0.0517` vs `2026-12-04`); the cloudy pass (`2026-12-01`) was properly masked to `None` rather than misclassified as healthy or stressed.

---

## 7. Generated Inspection Zones (`12` Zones)

Computed in UTM (`src/zones/zoning.py`) from the live Sentinel-2 raster stack:

| Zone | Zone ID | Priority | Score | Mean NDVI | Mean NDRE | Mean NDWI | Mean Stress | Persistence |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Zone C2** (Top) | `field_1323001f_Z32` | `LOW` | `0.208` | `0.6081` | `0.3610` | `0.1432` | `0.0706` | `0.600` (`3/5`) |
| Zone C1 | `field_1323001f_Z31` | `LOW` | `0.185` | `0.7366` | `0.4805` | `0.2248` | `0.1297` | `0.200` |
| Zone C3 | `field_1323001f_Z33` | `LOW` | `0.169` | `0.5694` | `0.3765` | `0.1477` | `0.0169` | `0.600` |
| Zone B2 | `field_1323001f_Z22` | `LOW` | `0.079` | `0.7335` | `0.4615` | `0.2462` | `0.0336` | `0.200` |
| Zone B3 | `field_1323001f_Z23` | `LOW` | `0.064` | `0.7472` | `0.4816` | `0.2762` | `0.0185` | `0.200` |
| Zone B1 | `field_1323001f_Z21` | `LOW` | `0.058` | `0.7190` | `0.5102` | `0.2919` | `0.0085` | `0.200` |
| Zone C4 | `field_1323001f_Z34` | `LOW` | `0.057` | `0.7476` | `0.5047` | `0.2629` | `0.0079` | `0.200` |
| Zones A1–A4, B4 | `Z11`–`Z14`, `Z24` | `LOW` | `0.050` | `0.6877`–`0.7761` | `0.4745`–`0.5559` | `0.2800`–`0.3555` | `0.0000` | `0.200` |

---

## 8. Leaf Image Source & Ground-Truth Label

- **Dataset:** Local held-out **test** partition of `MH-SoyaHealthVision` (`data/processed/leaf_split_date_grouped_v2.json` — unseen during ResNet-18 training and OOD/RAPS calibration).
- **Exact File Path:** `data/raw/MH-SoyaHealthVision/Soyabean_Leaf_Image_Dataset/Soyabean_Mosaic/Soyabean_Mosaic/20240823_104307.jpg`
- **Ground-Truth Label:** `Soyabean_Mosaic`
- **Photograph Type & Provenance:** Real in-field smartphone photograph (`Samsung Galaxy F34 5G`, `1884 × 2162 px`) with embedded EXIF GPS `16.973249° N, 74.093991° E` and capture timestamp `2024-08-23`. **Associated strictly as an `EXTERNAL / UNPAIRED` test sample**, not a photograph collected inside `KVK Narayangaon Demo Farm, Junnar`.

---

## 9. Exact ResNet-18 Inference Results (`CSEF-OOD v2`)

Executed via both **Leaf Disease Analysis** (`POST /api/leaf/analyze`) and **Field Inspections** (`POST /api/fields/field_1323001f/inspections`, `pipeline_mode="csef_ood_v2"`):

- **Image Quality Gate:** `usable = True`, `quality_score = 0.9746` (`97%`, Laplacian blur variance `1291.98`, mean brightness `131.07`, green fraction `0.9143`).
- **Top-1 Prediction:** `Soyabean_Mosaic` (`Soybean Mosaic Virus`, matches ground truth).
- **Temperature-Scaled Calibration (`T = 1.1788`):**
  - `Soyabean_Mosaic`: **0.7342**
  - `Caterpillar and Semilooper Pest Attack`: `0.1349`
  - `Soyabean_Rust`: `0.0699`
  - `Healthy_Soyabean`: `0.0287`
  - `Soyabean_Frog_Leaf_Eye`: `0.0229`
  - `Soyabean_Spectoria_Brown_Spot`: `0.0095`
- **Uncertainty & Saliency:** `normalized_entropy = 0.511`, `top2_margin = 0.5993`, `epistemic_tta_std = 0.0721`, `abstained = False`, Grad-CAM saved (`gradcam_32d63ba1dd.png`).

---

## 10. OOD & RAPS Conformal Prediction Results (`CSEF-OOD v2`)

- **Cross-Scale OOD Detection (`combined`, threshold `v2 = 1.598`):**
  - `is_ood = False` (**`IN_DISTRIBUTION`**)
  - `combined_ood_score = 0.746` (`<= 1.598`)
  - `mahalanobis_distance = 27.259` (`z_mahalanobis = 0.879`)
  - `energy_score = -3.427` (`z_energy = 0.501`)
  - `ood_reliability_factor = 0.888`
- **RAPS Conformal Prediction Set (`alpha = 0.10`, target coverage >= 90%, `q_hat = 0.9019`):**
  - `predicted_classes`: `['Soyabean_Mosaic', 'Caterpillar and Semilooper Pest Attack']` (`set_size = 2`, cumulative calibrated mass `0.869`).
  - `canonical_focal_set`: `['FOLIAR_PATHOLOGY', 'PEST_DEFOLIATION']`.

---

## 11. Spatial-Temporal Evidence Alignment Result

Submitted to `field_1323001f_Z32` (`Zone C2`, centroid `19.10048, 73.97254`, pass `2026-12-09`) using the leaf photograph's actual EXIF GPS (`16.973249, 74.093991`) and date (`2024-08-23`):

- **`alignment_state = "INCOMPATIBLE"`**
- **Discounting Weights:** `gamma_spatial = 0.0`, `gamma_temporal = 0.0`, `gamma_purity = 0.7962`, `gamma_quality = 0.9746`, `gamma_crop = 0.0` → **`gamma_total = 0.000`** (`variogram_gps_convolved (exponential)`, `effective_range_m = 26.4 m`).
- **Measured Gaps:**
  - `distance_to_centroid_m = 235,730.99 m` (`235,706.92 m` outside zone polygon; combined GPS uncertainty `11.18 m`).
  - `day_difference = 838 days` (`ΔGDD = 11,730.6 °C·d`).
  - `crop_compatible = False` (`zone is 'UNKNOWN'`, `photo is 'soybean'`).

---

## 12. Evidence Fusion Result (`csef_ood_v2`, Inspection `insp_89704331ec`)

- **`decision_state = "VERIFY"`** (no autonomous `STRONG EVIDENCE` corroboration granted).
- **`leaf_canonical_focal_set = "THETA (Full Ignorance)"`** — leaf conformal set was **explicitly excluded** due to `INCOMPATIBLE` alignment (`gamma_total = 0.0`).
- **Dempster-Shafer Power-Set BPA (`causal_conflict_rule = "healthy_top1_and_in_focal"`):**
  - `m({HEALTHY_CANOPY}) = 0.6258` (driven purely by Sentinel-2 baseline canopy vigor `stress = 0.0706`)
  - `m(THETA (Full Ignorance)) = 0.2965`
  - `m({SYSTEMIC_ABIOTIC_STRESS}) = 0.0496`
  - `m({FOLIAR_PATHOLOGY}) = 0.0281`
  - `dempster_conflict K = 0.1409`, `causal_conflict_detected = False`.
- **Excluded Evidence:** `Leaf conformal set ['Soyabean_Mosaic', 'Caterpillar and Semilooper Pest Attack'] kept separate (INCOMPATIBLE).`
- **Recommended Next Action:** *"Satellite and leaf observations are misaligned; capture a fresh geotagged photo inside the zone."*

---

## 13. APIs & Source Functions Executed

- `POST /api/fields` → `CropDocDatabase.create_or_update_field` (`src/api/main.py`, `src/database/db.py`)
- `POST /api/fields/field_1323001f/satellite/sync` → `CropDocWorkflowService.sync_satellite_and_zones` → `SatelliteService.analyze_timeseries` → `compute_spectral_indices`, `detect_vegetation_anomalies`, `generate_inspection_zones`
- `GET /api/fields/field_1323001f/satellite/{scene_id}/raster.png` (`ndvi`, `ndre`, `ndwi`, `stress`) → `SatelliteService.render_raster_overlay_png`
- `POST /api/fields/field_1323001f/weather/sync` → `WeatherService.get_context`
- `POST /api/leaf/analyze` (`pipeline_mode="csef_ood_v2"`) → `LeafClassifierService.predict` (`calibration_version="v2"`)
- `POST /api/fields/field_1323001f/inspections` (`pipeline_mode="csef_ood_v2"`) → `CropDocWorkflowService.submit_inspection` → `evaluate_alignment` → `fuse_csef_ood`
- `GET /api/benchmarks/phase11`, `/api/benchmarks/csef-ood`, `/api/benchmarks/fusion`, `/api/benchmarks/leaf-model`
- `GET /api/fields/field_1323001f/report?format=markdown` → `build_markdown_report`

---

## 14. Browser Verification & Website Screenshot Evidence

1. **Full End-to-End Browser Run (`http://127.0.0.1:8001/` prior to reload-persistence patch):**
   - Executed interactively across **My Fields**, **Overview**, **Satellite Intelligence**, **Crop Stress & Anomalies**, **Temporal Monitoring**, **Weather Intelligence**, **Leaf Disease Analysis** (`#leafOrigImg` + `#leafGradcamImg` + `csef_ood_v2` RAPS/OOD), **Field Inspections** → **Evidence Alignment & Fusion** (`INCOMPATIBLE`, `γ=0.000`, `VERIFY`), **Model Intelligence**, **Benchmarks**, and **Reports** with `0` console errors and `0` HTTP `>=400` responses.
   - Host-verified end-of-run screenshot:
     `C:/Users/Vihaan Karame/.gemini/antigravity/brain/0837bf54-06c5-44db-8efd-6ebf867e333c/browser_evidence/4a628ae0-86f6-43ed-8dfd-6d174a07d308/final_step_51.png`
2. **Post-Reload Leaf Image & Grad-CAM Hydration Fix + API Verification (`http://127.0.0.1:8001/`):**
   - Root cause discovered when inspecting why uploaded leaf images disappeared across page reloads: `CropDocDatabase._row_to_inspection` previously omitted `image_url` and `gradcam_url` when reading persisted inspections for `GET /api/fields/{field_id}`, causing `renderLeafResult()` in `src/dashboard/static/app.js` to execute `vis.classList.add("hidden")`.
   - Fixed `CropDocDatabase._row_to_inspection` (`src/database/db.py`) to populate `image_url` and `gradcam_url`, added `resetLeafResult()` and inspection `visible_symptoms` notes in `src/dashboard/static/app.js`, restarted `uvicorn` on `http://127.0.0.1:8001/`, and verified directly via HTTP `GET`:
     - `/api/fields/field_1323001f` → `image_url = "/media/uploads/insp_field_1323001f_71a02163.jpg"`, `gradcam_url = "/media/gradcam/gradcam_32d63ba1dd.png"`
     - `GET http://127.0.0.1:8001/media/uploads/insp_field_1323001f_71a02163.jpg` → **HTTP 200**
     - `GET http://127.0.0.1:8001/media/gradcam/gradcam_32d63ba1dd.png` → **HTTP 200**
   - Automated **post-fix** browser re-verification was blocked when the `browser` subagent (`flash`) returned `RESOURCE_EXHAUSTED (code 429): Individual quota reached`; API persistence and test suite checks passed completely.

---

## 15. Failures, Caveats & Limitations Observed

1. **Plot Geometry Square Approximation:** `#newFieldForm` only accepts a single centroid coordinate and width (`140 m`), generating a square bounding box (`1.949 ha`) rather than surveyed multi-vertex cadastral boundaries.
2. **Unverified Winter Crop Identity:** While KVK Narayangaon executes seasonal oilseed/soybean frontline demonstrations, active December vegetation (`NDVI=0.709`) cannot be assumed to be soybean from satellite indices alone and is recorded as `UNKNOWN` / `UNVERIFIED`.
3. **External Test Sample Corroboration Abstention:** Uploading held-out `20240823_104307.jpg` with its genuine EXIF GPS (`16.9732° N, 74.0940° E`) and capture date (`2024-08-23`) rightly triggers `INCOMPATIBLE` alignment (`235.7 km`, `838 days`); true field-level diagnostic corroboration requires fresh geotagged leaf photographs captured inside `field_1323001f` within the satellite pass window.
4. **First-Sync COG Latency:** Uncached HTTP range reads for 6 Sentinel-2 scenes (`43QCB`) took ~225 seconds on first live sync (~0s on subsequent cached reads).
5. **Preserved Pre-Existing Records:** `Krishi Vigyan Kendra, Baramati` (`field_965d6fcc`), `Sahyadri Soybean Plot A` (`sahyadri_plot_a`), ResNet-18 weights, OOD/RAPS calibrations, and all evaluation benchmarks remain completely preserved.

---

## 16. Exact Files Changed

- **Application Code Modified for Persisted Leaf Media Hydration:**
  - `src/database/db.py` (`_row_to_inspection` hydrates `image_url` and `gradcam_url` from stored `image_path` / `gradcam_path` on DB reads).
  - `src/dashboard/static/app.js` (added `resetLeafResult()` cleanup when switching to fields without inspections, and rendered `visible_symptoms` notes inside `#inspectionHistoryList`).
- **Model Weights, Calibrations & Pipelines:** Untouched (`best_model.pth`, `v1`/`v2` calibrations, baseline, and CSEF-OOD algorithms unchanged).
- **Database Updated via App Workflows:** `data/cropdoc.db` (registered `field_1323001f`, 6 live `43QCB` satellite passes, 12 inspection zones, 1 Open-Meteo weather summary, 1 `csef_ood_v2` inspection record `insp_89704331ec`).
- **Report Updated:** `SECOND_FIELD_END_TO_END_TEST_REPORT.md`
