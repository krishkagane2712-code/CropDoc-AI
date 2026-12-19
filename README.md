# CropDoc AI 2.0

**Evidence-Aligned Multimodal Agricultural Crop-Health Decision-Support System**

> *"CropDoc AI checks whether the evidence truly belongs together before trusting a crop-health conclusion."*

---

## Key Capabilities

1. **Satellite Intelligence (`src/satellite/`)**
   - Live Sentinel-2 L2A acquisition via Element84 Earth Search STAC and pure-Python HTTP byte-range Cloud-Optimized GeoTIFF (COG) reads (`tifffile` + `pyproj`).
   - Scene Classification Layer (SCL) cloud/shadow/water masking (`NaN` for missing/cloudy pixels; never treated as healthy).
   - `NDVI`, `NDRE`, `NDWI` (Gao canopy water), and continuous Fractional Vegetation Cover (`FVC`).
   - Robust seasonal median/MAD anomaly detection; satellite stress never outputs a specific disease name.
   - Local caching plus clearly labeled `demonstration_synthetic` fallback (`is_demonstration=True`) when offline.
2. **Spatial Anomaly & Inspection-Zone Mapping (`src/zones/`)**
   - Sub-field UTM polygon grid zoning with measurable priority scoring (`severity`, `persistence`, `deterioration`, `area_impact`) and Expected Value of Information (`EVSI`) into `HIGH`, `MEDIUM`, `LOW`, and `UNOBSERVABLE` priorities.
3. **Calibrated Leaf Disease AI & Explainability (`src/leaf/`, `models/leaf_disease/`)**
   - Input quality gate (resolution, aspect ratio, Laplacian blur variance, exposure, contrast, foliar content).
   - Temperature-scaled `ResNet-18` (6 soybean classes, trained & selected on `leaf_split_date_grouped_v2.json` without date leakage) with 4-view TTA uncertainty, low-confidence/poor-quality abstention, and Layer-4 Grad-CAM overlays.
4. **Spatial-Temporal Evidence Alignment Gate (`src/alignment/`)**
   - Six-check continuous discounting gate ($\gamma_{\text{total}} = \gamma_{\text{spatial}} \cdot \gamma_{\text{temporal}} \cdot \gamma_{\text{purity}} \cdot \gamma_{\text{quality}} \cdot \gamma_{\text{crop}}$) incorporating UTM centroid/edge distance, GPS + Sentinel-2 CE95 uncertainty, Growing Degree Days (GDD) thermal decay, FVC pixel purity, cloud/image quality, and crop/stage match (`COMPATIBLE`, `PARTIALLY_COMPATIBLE`, `INCOMPATIBLE`, `INSUFFICIENT_EVIDENCE`).
5. **Reliability-Aware Evidential Fusion (`src/fusion/`)**
   - Subjective Logic / Dirichlet + Dempster-Shafer belief combination with asymmetric **Causal Conflict Decomposition** (a healthy leaf photo inside a valid satellite NDVI drop triggers a Causal Conflict Alert and `VERIFY` rather than cancelling systemic canopy stress).
   - Emits `STRONG EVIDENCE`, `VERIFY`, or `INSUFFICIENT EVIDENCE` with full supporting/contradicting/discounted/excluded/unknowns audit trails.
6. **Weather, Temporal Monitoring & Field Memory (`src/weather/`, `src/temporal/`, `src/database/`, `src/memory/`)**
   - Open-Meteo historical weather & modified soybean GDD (`10°C–30°C`), VPD, and 7-day water balance.
   - Multi-pass trajectory tracking (`IMPROVING`, `DETERIORATING`, `STABLE`, `NEWLY_ABNORMAL`, `INSUFFICIENT_HISTORICAL_DATA`) and pre/post-intervention recovery comparison persisted in SQLite (`data/cropdoc.db`).
7. **FastAPI Backend & Interactive Dashboard (`src/api/`, `src/dashboard/`)**
   - Interactive Leaflet field/zone maps, Plotly vegetation/weather/belief charts, Grad-CAM inspection viewer, farmer feedback & intervention logs, and Markdown/JSON audit report exports.

---

## Quick Start

```powershell
.\.venv\Scripts\python.exe -m uvicorn src.api.main:app --host 127.0.0.1 --port 8000
```

Open `http://127.0.0.1:8000/` for the dashboard or `http://127.0.0.1:8000/docs` for the OpenAPI docs.

## Documentation Index

- [PROJECT_AUDIT.md](PROJECT_AUDIT.md) — Initial repository audit & gap analysis
- [ML_MODEL_AUDIT.md](ML_MODEL_AUDIT.md) — Dataset, leakage, and checkpoint audit
- [SYSTEM_ARCHITECTURE.md](SYSTEM_ARCHITECTURE.md) — Modular architecture & data flow
- [IMPLEMENTATION_STATUS.md](IMPLEMENTATION_STATUS.md) — Final status of every module
- [SETUP_GUIDE.md](SETUP_GUIDE.md) — Environment setup & commands
- [API_DOCUMENTATION.md](API_DOCUMENTATION.md) — FastAPI endpoints & payloads
- [MODEL_DOCUMENTATION.md](MODEL_DOCUMENTATION.md) — Leaf model training, calibration & fusion benchmarks
- [TEST_REPORT.md](TEST_REPORT.md) — Automated tests & live verification results
