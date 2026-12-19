# CropDoc AI 2.0 — System Architecture

> **Core Design Principle:** *"CropDoc AI checks whether the evidence truly belongs together before trusting a crop-health conclusion."*

---

## 1. Architectural Overview (Integrated with CSEF-OOD & V-EAP)

CropDoc AI 2.0 is a modular, closed-loop agricultural decision-support system integrating Sentinel-2 L2A remote sensing, sub-field inspection zoning, Open-Meteo weather/GDD context, calibrated ResNet-18 leaf classification with feature-space OOD gating and RAPS conformal prediction sets (**CSEF-OOD**), continuous spatial-temporal alignment & V-EAP semivariogram pooling, Dempster-Shafer power-set evidential fusion, and persistent SQLite field memory.

```mermaid
flowchart TB
    S2["Sentinel-2 L2A STAC COGs<br/>(src/satellite/cog_reader.py)"] --> IND["SCL Masking (Cloud/Shadow=NaN)<br/>NDVI / NDRE / NDWI / FVC (indices.py)"]
    IND --> ANOM["Seasonal Median/MAD Baseline & Anomaly<br/>+ Exponential Semivariogram (variogram.py)"]
    ANOM --> ZONE["UTM Grid Zoning + Priority + EVSI<br/>(src/zones/zoning.py)"]

    WX["Open-Meteo Archive / Demo Fallback<br/>(src/weather/client.py)"] --> GDD["Soybean GDD (10-30°C), VPD & Water Balance"]

    PHOTO["Farmer Leaf Photo + GPS ± σ + Date + Crop/Stage"] --> QUAL["Image Quality Gate<br/>(src/leaf/quality.py)"]
    QUAL --> CNN["Calibrated ResNet-18 (T=1.1788)<br/>+ 4-View TTA + Grad-CAM (inference.py)"]

    CNN -- "512-d Penultimate Features + Logits" --> OOD["FeatureOODDetector<br/>L2-Mahalanobis + Energy (src/leaf/ood.py)"]
    CNN -- "Calibrated Probs" --> RAPS["RAPSConformalPredictor<br/>Prediction Set C(x) (src/leaf/conformal.py)"]
    RAPS --> MAP["Canonical Taxonomy Mapping<br/>F_leaf ⊆ Theta (focal_sets.py)"]

    ZONE --> ALN["Continuous Spatial-Temporal Gate (gamma_total)<br/>& V-EAP N_eff Pooling (continuous_gate.py)"]
    GDD --> ALN
    PHOTO --> ALN

    ZONE --> FUS["CSEF-OOD Power-Set Dempster-Shafer Fusion<br/>(or preserved Baseline Evidential Mode)<br/>Asymmetric Causal Conflict Check BEFORE Normalization"]
    GDD --> FUS
    OOD --> FUS
    MAP --> FUS
    ALN --> FUS

    FUS --> DEC["STRONG EVIDENCE | VERIFY | INSUFFICIENT EVIDENCE<br/>+ Explanation, Ignorance & Next Action"]
    DEC --> DB["SQLite 8-Table Field Memory (db.py)"]
    DB --> TEMP["Temporal Trajectory & Recovery Loop (monitoring.py)"]
    DB --> UI["FastAPI REST + Leaflet/Plotly Dashboard<br/>& Markdown/JSON Reports"]
```

---

## 2. End-to-End Inference & Evidence Alignment Workflow

```mermaid
sequenceDiagram
    actor Scout as Farmer / Field Scout
    participant UI as Dashboard / FastAPI
    participant Leaf as LeafClassifierService
    participant Gate as Alignment Gate + V-EAP
    participant Fusion as CSEF-OOD / Baseline Fusion
    participant DB as SQLite Field Memory

    Scout->>UI: Upload geotagged leaf photo (pipeline_mode=csef_ood|baseline)
    UI->>Leaf: predict(image, save_gradcam=True)
    Leaf-->>UI: Quality + Grad-CAM + Probs + OODAssessment + ConformalSet C(x) + F_leaf
    UI->>Gate: evaluate_alignment(satellite_zone, leaf_gps_date, GDD, variogram)
    Gate-->>UI: gamma_total in [0,1] + Alignment State
    alt pipeline_mode == "csef_ood"
        UI->>Fusion: fuse_csef_ood(sat_bpa, C(x), OOD, gamma_total, weather)
        Note over Fusion: OOD flagged -> full ignorance Theta<br/>Sat stress + {HEALTHY} -> Causal Conflict -> VERIFY
        Fusion-->>UI: Power-set BPA (2^Theta), Decision State, BetP, Explanations
    else pipeline_mode == "baseline"
        UI->>Fusion: fuse_evidence(sat, top1_leaf, gamma_total, weather)
        Fusion-->>UI: Singleton Subjective Logic Beliefs & Decision State
    end
    UI->>DB: save_inspection(...) + timeline event
```

---

## 3. Module Separation (`src/`)

- **`src/config.py`**: Environment-driven configuration (`Settings`) loaded via `.env` / defaults.
- **`src/satellite/`**:
  - `cog_reader.py`: Pure-Python HTTP byte-range COG reader (`tifffile` + `httpx` + `pyproj`) reading windowed 10m/20m Sentinel-2 L2A bands without GDAL/rasterio C++ binary dependencies.
  - `indices.py`: SCL cloud/shadow/water/nodata masking (masked pixels stay `NaN`, never treated as healthy), `NDVI`, `NDRE`, `NDWI` (Gao canopy water index), and continuous `FVC` (Fractional Vegetation Cover).
  - `anomaly.py`: Robust seasonal per-pixel Median/MAD baseline (with spatial fallback when `<2` historical passes exist) and composite stress scoring. Satellite anomalies never name a specific disease.
  - `client.py`: Element84 Earth Search STAC client with local NPZ caching and explicitly flagged `demonstration_synthetic` fallback (`is_demonstration=True`).
- **`src/zones/zoning.py`**: Sub-field UTM polygon grid zoning, persistence & deterioration calculation, Expected Value of Information (`EVSI`), and measurable `HIGH`/`MEDIUM`/`LOW`/`UNOBSERVABLE` prioritization.
- **`src/weather/client.py`**: Open-Meteo Archive API client with local caching, daily modified soybean GDD (`10°C–30°C`), VPD, 7-day water balance (`rain - ET0`), drought & fungal humidity context scores, explicit missingness tracking, and demo fallback.
- **`src/leaf/`**:
  - `quality.py`: Readability, minimum resolution, aspect ratio, Laplacian blur variance, exposure, contrast, and foliar content validation.
  - `gradcam.py`: Layer-4 Grad-CAM saliency overlay generator.
  - `ood.py`: Penultimate ResNet-18 feature & logit extraction, L2-normalized class-conditional Mahalanobis distance (Ledoit-Wolf precision) + free-energy score (`FeatureOODDetector`, `OODAssessment`).
  - `conformal.py`: Split-conformal Regularized Adaptive Prediction Sets (`RAPSConformalPredictor`, `ConformalSetResult`) calibrated on V2 held-out validation data.
  - `inference.py`: Calibrated CNN inference (`T=1.1788`, 4-view TTA epistemic std, Grad-CAM) augmented with `csef_ood_calibration.json` loading to emit `ood_assessment`, `conformal_set`, and `canonical_focal_set`.
- **`src/alignment/`**:
  - `spatial_temporal_gate.py`: Preserved v1 hard-threshold gate (`calculate_alignment`) for backward compatibility.
  - `continuous_gate.py`: Six-check continuous alignment gate computing $\gamma_{\text{total}} = \gamma_{\text{spatial}} \cdot \gamma_{\text{temporal}} \cdot \gamma_{\text{purity}} \cdot \gamma_{\text{quality}} \cdot \gamma_{\text{crop}} \in [0, 1]$ emitting `COMPATIBLE`, `PARTIALLY_COMPATIBLE`, `INCOMPATIBLE`, or `INSUFFICIENT_EVIDENCE`.
  - `variogram.py`: Empirical exponential semivariogram fitting, GPS-convolved correlation quadrature, and effective sample size $N_{\text{eff}}$ multi-photo Kriging pooling (**V-EAP**).
- **`src/fusion/`**:
  - `evidential.py`: Baseline 4-hypothesis Subjective Logic + Dirichlet fusion (`fuse_evidence`, `fuse_multi_photo_evidence`) preserved via `pipeline_mode="baseline"`.
  - `focal_sets.py`: Canonical taxonomy collapse (`map_conformal_classes_to_focal_set`) and exact power-set Dempster-Shafer evidence combination with upstream OOD quarantine and asymmetric causal conflict preservation (`fuse_csef_ood`).
- **`src/temporal/monitoring.py`**: Multi-pass trajectory analysis (`IMPROVING`, `DETERIORATING`, `STABLE`, `NEWLY_ABNORMAL`, `INSUFFICIENT_HISTORICAL_DATA`), early-warning indicators (NDRE dropping before NDVI), recurring anomaly detection, and pre/post-intervention evaluation.
- **`src/database/db.py`** & **`src/memory/service.py`**: SQLite 8-table persistence and closed-loop workflow orchestrator supporting selectable `pipeline_mode="csef_ood" | "baseline"`.
- **`src/reporting/report_generator.py`**: Auditable Markdown and JSON report builder.
- **`src/api/main.py`** & **`src/dashboard/`**: FastAPI REST service (including `/api/benchmarks/csef-ood` and `pipeline_mode` parameter support) and interactive Leaflet + Plotly web application.
