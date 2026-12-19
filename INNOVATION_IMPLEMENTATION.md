# CropDoc AI 2.0 — V-EAP Implementation Details

## 1. Source Code Map

| File | Responsibility | Key Symbols |
|---|---|---|
| [variogram.py](file:///C:/Users/Vihaan%20Karame/Desktop/MY%20STUFF/Cropdoc_Ai/src/alignment/variogram.py) | Empirical semivariogram fitting, GPS-convolved spatial correlation, Kriging ESS weights & active EVSI waypoint selection | `VariogramFit`, `MultiPhotoPoolingResult`, `fit_empirical_semivariogram`, `gps_convolved_spatial_correlation`, `compute_multi_photo_ess_weights` |
| [client.py](file:///C:/Users/Vihaan%20Karame/Desktop/MY%20STUFF/Cropdoc_Ai/src/satellite/client.py) | Computes & persists per-pass `VariogramFit` inside `SatellitePassAnalysis.variogram` and `metadata_json` | `SatelliteService.analyze_timeseries`, `SatellitePassAnalysis.to_metadata_dict` |
| [continuous_gate.py](file:///C:/Users/Vihaan%20Karame/Desktop/MY%20STUFF/Cropdoc_Ai/src/alignment/continuous_gate.py) | Replaces static `65 m` exponential cutoff with `gps_convolved_spatial_correlation` whenever a `VariogramFit` is available | `evaluate_alignment(..., variogram=...)` |
| [evidential.py](file:///C:/Users/Vihaan%20Karame/Desktop/MY%20STUFF/Cropdoc_Ai/src/fusion/evidential.py) | Multi-photo V-EAP Dirichlet pooling bounded by $N_{\text{eff}}$ + intra-zone spatial heterogeneity detection | `fuse_multi_photo_evidence` |
| [service.py](file:///C:/Users/Vihaan%20Karame/Desktop/MY%20STUFF/Cropdoc_Ai/src/memory/service.py) | Passes latest field variogram into `evaluate_alignment` during inspections and computes zone-level multi-photo pooling | `CropDocWorkflowService.submit_inspection`, `CropDocWorkflowService.get_zone_variogram_pooling` |
| [main.py](file:///C:/Users/Vihaan%20Karame/Desktop/MY%20STUFF/Cropdoc_Ai/src/api/main.py) | Exposes `variogram_pooling` in `/api/fields/{field_id}` and `/api/fields/{field_id}/zones/{zone_id}/variogram-pooling` | `get_field_overview`, `get_zone_variogram_pooling` |
| [index.html](file:///C:/Users/Vihaan%20Karame/Desktop/MY%20STUFF/Cropdoc_Ai/src/dashboard/templates/index.html) & [app.js](file:///C:/Users/Vihaan%20Karame/Desktop/MY%20STUFF/Cropdoc_Ai/src/dashboard/static/app.js) | Interactive Plotly semivariogram curve ($\hat{\gamma}(h)$ vs $\gamma(h)$), $N_{\text{eff}}/M$ badge, Kriging weights, and active next-scout GPS display | `renderVariogramAndPooling` |

---

## 2. Backward Compatibility & Safety

- Existing `src/alignment/spatial_temporal_gate.py` (`calculate_alignment`) and all 11 baseline tests remain untouched and passing.
- `evaluate_alignment()` retains `variogram=None` default so callers without a raster pass gracefully fall back to the continuous static kernel.
- No existing model weights (`data/processed/models/`, `models/leaf_disease/`) or datasets (`data/raw/MH-SoyaHealthVision/`) were modified or overwritten.
- Sparse fields (`< 12` valid cloud-free pixels or `< 3` populated lag bins) trigger `model_type="fallback_sparse"` instead of crashing or overfitting noisy variograms.

---

## 3. Sample Input & Output

**Input:** 4 clustered leaf photos (`1.5 m` apart) vs. 4 distributed leaf photos (`~40 m` apart) inside a zone whose Sentinel-2 NDVI semivariogram fitted $\hat{\phi} = 45.0\text{ m}$, $\kappa = 0.95$:

```json
{
  "clustered_4_photos": {
    "nominal_photo_count": 4,
    "effective_sample_size": 1.12,
    "redundancy_factor": 0.28,
    "mean_pairwise_correlation": 0.93
  },
  "distributed_4_photos": {
    "nominal_photo_count": 4,
    "effective_sample_size": 2.03,
    "redundancy_factor": 0.51,
    "mean_pairwise_correlation": 0.32
  }
}
```
