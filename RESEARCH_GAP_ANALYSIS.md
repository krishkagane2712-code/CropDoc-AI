# CropDoc AI 2.0 — Research Gap Analysis

**Purpose:** Synthesize cross-paper technical gaps across the reviewed literature (Phase 3) and map them directly to verified weaknesses in the current CropDoc AI 2.0 codebase (Phase 4).

---

## 1. Classification of Identified Research Gaps

Below, we explicitly distinguish **Acknowledged Gaps** (stated by original authors), **Inferred Cross-Paper Gaps** (emerging when comparing multiple studies), and **Unverified Gaps** (requiring dedicated paired field trials).

### Gap 1 (Inferred Cross-Paper + Acknowledged): Binary Top-1 Abstention Discards Partial Diagnostic Evidence on Confused Foliar Diseases
- **What existing research does:** Selective classification (`arXiv:2208.12084`) and confidence thresholding abstain completely when top-1 probability falls below a threshold; Conformal Prediction (`arXiv:2009.14193`, `arXiv:2406.10787`) outputs prediction sets with $1-\alpha$ coverage guarantees, while TMC (`arXiv:2102.02051`) fuses singleton Dirichlet views.
- **Remaining limitation:** No agricultural satellite-plus-leaf system converts **calibrated Conformal Prediction Sets** (e.g., `C(x) = {Soyabean_Rust, Soyabean_Frog_Leaf_Eye}`) into **Dempster-Shafer composite focal-element mass functions**! When CropDoc's `ResNet-18` splits probability across two visually similar fungal diseases (`Rust` 0.44, `Frog-eye` 0.41, `Healthy` 0.01), current top-1 abstention (`conf < 0.52`) discards the entire leaf observation (`abstained=True`), throwing away the strong composite evidence that `FOLIAR_PATHOLOGY` is occurring!
- **Agricultural impact:** In `models/leaf_disease/metrics.json`, `Septoria` recall is `39.47%` and `Frog_Leaf_Eye` recall is `47.83%` due to inter-fungal visual overlap. Preserving ambiguity within a disease family while still separating `Foliar` vs `Pest` vs `Healthy` prevents unnecessary `INSUFFICIENT EVIDENCE` dead-ends.
- **Experimental validation:** Directly testable on CropDoc's held-out `414`-image V2 date-grouped test set (`leaf_split_date_grouped_v2.json`) and Risk-Coverage / AURC benchmarks.

### Gap 2 (Acknowledged + Inferred): Cross-Scale Semantic Collapse & Zero OOD Scale Gating (Leaf `0.01 m²` vs. UAV `~2 m²` vs. Sentinel-2 `100 m²`)
- **What existing research does:** Mohanty et al. (`10.1038/s41598-026-56162-9`) proved that a close-up leaf classifier drops to **40% accuracy** when evaluated zero-shot on UAV canopy images from `MH-SoyaHealthVision`. Their contrastive adaptation improves UAV accuracy, but assumes every input belongs to one of 4 known closed-set classes.
- **Remaining limitation:** Standard CNNs + temperature scaling remain **confidently wrong** when handed an out-of-scale image (e.g., a drone/wide-canopy shot submitted to a close-up leaf classifier, or an unrelated crop/background clutter). Meanwhile, CropDoc AI's `Soyabean_UAV-Based_Image_Dataset` (`2,842` 4K images) sits completely unused.
- **Agricultural impact:** Farmers often snap whole-plant or multi-leaf canopy photos instead of single-leaf macro shots. Without penultimate-embedding **Mahalanobis / Energy OOD gating** or a **Unified Cross-Scale Dual-Head / Contrastive Model**, the fusion gate ingests corrupted leaf probabilities.
- **Experimental validation:** Directly testable using CropDoc's real `Soyabean_Leaf_Image_Dataset` (`2,756` images) vs `Soyabean_UAV-Based_Image_Dataset` (`2,842` images) — zero fabricated data required!

### Gap 3 (Inferred Cross-Paper): Phenological Non-Stationarity in Satellite Anomaly Baselines
- **What existing research does:** CropDoc's `anomaly.py` (and standard rolling-median baselines) computes pixel median and MAD across prior passes regardless of thermal crop progression (`GDD`).
- **Remaining limitation:** Over a 45-day window (`~500 GDD` in our live Maharashtra test), healthy soybean canopies naturally shift from early vegetative green-up to peak pod-fill (`R4`) and later senescence (`R7`). Calendar medians either generate false anomalies during rapid growth/senescence or inflate MAD so real mid-season stress is masked.
- **Technical requirement:** Fit a **GDD-Indexed Phenological Expected Trajectory** $(NDVI, NDRE, NDWI) = f(\text{GDD}_{\text{cum}})$ using historical passes + Open-Meteo GDD already computed in `src/weather/`.
- **Experimental validation:** Testable on multi-month live Sentinel-2 L2A time series over real soybean fields in Maharashtra.

### Gap 4 (Inferred + Unverified Real-World): Heuristic Binary Causal Conflict vs. Continuous Multi-Spectral / Weather Causal Attribution
- **What existing research does:** `Space2Ground 2.0` and `US 12,470,672 B2` treat ground-to-satellite fusion symmetrically; CropDoc's `evidential.py` adds a critical causal safeguard (`healthy_leaf_in_stressed_canopy`), but triggers it via a binary `if` rule (`sat_stress >= 0.45 and leaf == Healthy and conf >= 0.60`).
- **Remaining limitation:** Doesn't continuously score *degree of causal mismatch* across $\Delta\text{NDWI}$ (water stress), $\Delta\text{NDRE}$ (chlorophyll), weather VPD/water balance, and leaf belief sets, nor use non-paradoxical Yager/Murphy conflict redistribution when two sources strongly disagree.
- **Unverified status:** Full empirical proof of root/nutrient vs foliar causal attribution requires **real paired field trials with lab pathology + soil/root assays**, which do not exist in any public dataset.

### Gap 5 (Inferred): Isotropic Geostatistics in Row-Crop Anisotropic Fields
- **What existing research does:** CropDoc's V-EAP (`src/alignment/variogram.py`) fits an isotropic exponential semivariogram. `US 9,115,368 B2` notes anisotropy in agricultural trial plots.
- **Remaining limitation:** Row-crop planting, drip/furrow lines, and wind-borne rust spores exhibit directional anisotropy ($\phi_{\parallel} > \phi_{\perp}$). An isotropic fit averages along-row and across-row ranges.

---

## 2. Research-Gap Matrix Mapped to Existing CropDoc AI Components

| Research Gap | Supporting Papers / Patents | Existing CropDoc Component | Current Limitation in Code | Proposed Improvement | Expected Contribution |
|---|---|---|---|---|---|
| **G1: Binary Top-1 Abstention Discards Ambiguous Pathology Mass** | Angelopoulos et al. (`2009.14193`), Karimi & Samavi (`2406.10787`), Manchingal (`2510.22261`), Han et al. (`2102.02051`) | `src/leaf/inference.py`, `src/fusion/evidential.py` | `conf < 0.52` throws away entire leaf prediction even when top-2 fungal classes share `>0.85` mass; Dempster-Shafer only models 4 singletons. | **Conformal Prediction Set → Dempster-Shafer Composite Focal Masses** (e.g., $m(\{\text{Foliar}\})$ vs $m(\{\text{Foliar}, \text{Pest}\})$) with $1-\alpha$ statistical coverage guarantee. | Higher useful coverage at equal/lower error on confused classes (`Rust`/`Frog-eye`/`Septoria`); mathematically guaranteed selective calibration. |
| **G2: Cross-Scale Collapse & Zero OOD Gating (Leaf vs UAV)** | Mohanty et al. (`10.1038/s41598-026-56162-9`), Singh et al. (`1911.10317`), Shinde & Attar (`10.1016/j.dib.2025.111517`) | `src/leaf/inference.py`, `data/raw/.../Soyabean_UAV-Based_Image_Dataset` (unused) | Temperature-scaled softmax gives false confidence on out-of-scale UAV/canopy or non-leaf photos; 2,842 UAV images unused. | **Penultimate-Embedding Mahalanobis + Energy OOD Scale Gate + Cross-Scale Contrastive Adapter** using both Leaf & UAV datasets. | Reliable rejection/routing of out-of-scale photos (AUROC on Leaf vs UAV OOD) + unified cross-scale canopy/leaf classification. |
| **G3: Phenological Non-Stationarity in Satellite Baseline** | Yasmeen & Ahmed (`10.1109/InGARSS61818.2024.10984001`), Mannade (2021) | `src/satellite/anomaly.py`, `src/weather/client.py` | `build_seasonal_baseline()` takes raw `nanmedian` across dates, ignoring thermal-time (GDD) crop growth curve. | **GDD-Indexed Phenological Residual Baseline** linking Sentinel-2 trajectories to accumulated Open-Meteo GDD. | Separates normal green-up/senescence from true mid-season stress; lowers false alerts across full-season time series. |
| **G4: Binary Causal Conflict Rule & Dempster Paradox** | Han et al. (`2102.02051`), `Space2Ground 2.0` (`2607.28247`) | `src/fusion/evidential.py` | Causal conflict uses a hardcoded `if` check (`sat_stress >= 0.45 and leaf == Healthy`); standard Dempster normalization distorts high conflict. | **Continuous Bipartite Causal Compatibility Matrix + Conflict-Aware Belief Redistribution**. | Smooth causal disambiguation (`foliar` vs `systemic` vs `early onset`) without discontinuous threshold cliffs. |
| **G5: Isotropic Spatial Correlation in Row Crops** | `US 9,115,368 B2`, `src/alignment/variogram.py` | `src/alignment/variogram.py` | Assumes identical spatial range $\hat{\phi}$ in all compass directions. | **2D Anisotropic Directional Semivariogram Tensor** ($\phi_{\text{major}}, \phi_{\text{minor}}, \theta$). | Better spatial interpolation & scout placement on row-planted / furrow-irrigated fields. |
