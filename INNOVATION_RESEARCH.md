# CropDoc AI 2.0 — Innovation Research, Prior-Art Analysis & Candidate Ranking

**Scope:** Phases 1–4 R&D assessment of the existing CropDoc AI 2.0 repository (`src/`, `models/leaf_disease/`, `data/raw/MH-SoyaHealthVision/`), live prior-art searches across academic literature and patent databases, and comparative scoring of eight distinct technical innovation candidates.

---

## 1. Critical Inspection of Existing System (Phase 1)

| Component | Current Mechanism | Genuine Strength | Critical Technical Weakness |
|---|---|---|---|
| **Satellite Screening & Anomaly** (`src/satellite/`) | Sentinel-2 L2A STAC COGs, SCL masking, NDVI/NDRE/NDWI/FVC, Median/MAD z-score | Never treats missing/cloudy pixels as healthy; never equates spectral stress with a disease name. | Baseline mixes phenological growth stages if raw dates span green-up to senescence. |
| **Zone Prioritization** (`src/zones/zoning.py`) | Sub-field UTM grid cells scored via weighted severity, persistence, deterioration, area impact, EVSI | Transparent measurable priority scoring (`HIGH`/`MEDIUM`/`LOW`/`UNOBSERVABLE`). | Prioritizes zones as whole blocks; gives no sub-zone optimal sampling coordinate as photos arrive. |
| **Leaf Classifier** (`src/leaf/`, `models/leaf_disease/`) | Temperature-scaled `ResNet-18` (`0.6836` V2 test acc, `0.0372` ECE) + quality gate + Grad-CAM | Validation-only calibration & date-grouped anti-leakage evaluation. | Softmax + 4-view TTA lacks feature-space OOD distance gating; `Soyabean_UAV-Based_Image_Dataset` (`2,842` images) is unused. |
| **Alignment Gate** (`src/alignment/continuous_gate.py`) | 6-check continuous $\gamma_{\text{spatial}} \cdot \gamma_{\text{temporal}} \cdot \gamma_{\text{purity}} \cdot \gamma_{\text{quality}} \cdot \gamma_{\text{crop}}$ | Avoids brittle 8-pixel/5m cliff; accounts for GDD and FVC. | **Static hardcoded `phi_range_m = 65.0` and `gps_radius_limit_m = 50.0`**, ignoring actual field spatial autocorrelation and nugget variance. |
| **Evidential Fusion** (`src/fusion/evidential.py`) | 4-hypothesis Subjective Logic + Dempster-Shafer + causal conflict check | Preserves `healthy_leaf_in_stressed_canopy` conflicts (`VERIFY`). | **Single-photo-centric:** pooling $M > 1$ photos inside a zone without modeling spatial correlation double-counts clustered photos from the same plant. |

---

## 2. Prior-Art & Patent Landscape Investigation (Phase 3)

Web searches across Google Patents, arXiv, ScienceDirect, ESSD, and MDPI confirmed the following state of the art:

1. **Multimodal Ground-to-Satellite Pairing & Fusion:**
   - **US 12,470,672 B2** (*Jiang & Guan, Univ. of Illinois, Nov 2025*): Claims 13 & 16 pair near-surface images with satellite images whose geographic footprints and dates partially overlap to *train* upscaled satellite models for plant growth, stress, and disease. *Gap:* Overlap is a training-time pairing filter, not an inference-time geostatistical discounting or multi-sample spatial redundancy gate.
   - **Space2Ground 2.0** (*arXiv:2607.28247, 2026*): Associates geotagged Mapillary street imagery with Sentinel-1/2 time series via camera ray-casting and late probability averaging for crop-type mapping (~84% acc). *Gap:* Static crop-type classification; no disease abstention, no temporal/GDD decay, no variogram correlation modeling.
   - **CropSight-US** (*ESSD 18:3069, May 2026*): Assigns sample-level uncertainty scores to ground objects paired with Sentinel-2. *Gap:* Roadside crop-type benchmark; lacks pathology conflict decomposition or multi-photo redundancy control.
   - **Vajsová et al.** (*Remote Sensing 12(14):2195, 2020*): EU JRC geometric pixel-purity rules ($\ge 8$ pure pixels, $< 60\%$ loss after 5 m erosion buffer). *Gap:* Hard field-level suitability filter; causes near-constant abstention on smallholder zones and does not model continuous spatial correlation.

2. **Evidential Fusion & Selective Abstention:**
   - **Trusted Multi-View Classification** (*Han et al., ICLR 2021, arXiv:2102.02051*): Parameterizes Dirichlet/Subjective Logic belief masses per modality and combines via Dempster-Shafer. *Gap:* Discounts views purely from feature-space uncertainty; completely blind to physical geolocation separation, GPS covariance, and spatial autocorrelation between samples.
   - **Selective Classification & Crop Abstention** (*Fisch et al., arXiv:2208.12084; Manchingal, arXiv:2510.22261*): Optimizes Risk-Coverage / AURC on single-view models. *Gap:* Binary single-view rejection; does not decompose causal conflicts or pool spatially correlated field samples.

3. **Geostatistical Semivariograms & Spatial Sampling in Agriculture:**
   - **US 9,115,368 B2**: Uses spherical semivariograms to adjust breeding field-plot crop traits for spatial dependence. *Gap:* Single-modality agronomic trial adjustment; does not connect satellite semivariograms to multimodal leaf-to-satellite discounting or Subjective Logic fusion.
   - **US 2023/0032688 A1** & **CN 117036968 A**: Optimize soil/crop sampling using spatial autocorrelation metrics or cluster analysis. *Gap:* Neither computes GPS-covariance-convolved Dirichlet discounting nor Kriging-weighted Effective Sample Size ($N_{\text{eff}}$) pooling across smartphone leaf photos inside Dempster-Shafer fusion.
   - **DLR Two-Tier UAV Vineyard Inspection**: Uses Sentinel-2 NDVI anomalies to trigger adaptive UAV path planning via Value of Information. *Gap:* Optimizes UAV flight trajectories rather than smartphone leaf-to-pixel evidential pooling.

4. **GDD Phenology Baselines & Mahalanobis OOD:**
   - Thermal-time (GDD) normalized Sentinel-2 baselines (e.g., Savitzky-Golay / LSP) and Mahalanobis penultimate-feature OOD detection (*Lee et al., 2018*) are well-established in literature and commercial patents.

---

## 3. Eight Innovation Candidates & Comparative Scoring (Phase 4)

Each candidate is scored 1–10 honestly (where higher Integration Ease = lower implementation difficulty):

| # | Innovation Candidate | Problem Addressed | Technical Novelty | Diff vs Prior Art | Feasibility | Agri Value | Research Potential | Integration Ease | Experimental Provability | **Total (/70)** |
|---|---|---|---|---|---|---|---|---|---|---|
| **1** | **Variogram-Adaptive Geostatistical Alignment & Redundancy-Aware Multi-Photo Evidential Pooling (V-EAP)** | Static 65 m gate radius ignores field heterogeneity; clustered photos double-count certainty | **8.5** | **8.5** | **9.0** | **9.0** | **9.0** | **8.0** | **9.5** | **61.5** |
| 2 | Conformal Set-Valued Belief Masses in Dempster-Shafer Fusion | Top-1 abstention discards partial class information among similar diseases | 7.5 | 7.5 | 8.5 | 7.5 | 8.5 | 8.0 | 9.0 | 56.5 |
| 3 | Mahalanobis + Energy OOD Gating for Cross-Scale Leaf Abstention | Softmax overconfidence on UAV/non-leaf/cluttered photos | 6.0 | 5.5 | 9.0 | 8.0 | 7.0 | 8.5 | 9.0 | 53.0 |
| 4 | Active Next-Best-Sample Kriging Scouting Planner (standalone) | Scouts lack sub-zone waypoint guidance | 6.5 | 5.5 | 8.5 | 8.5 | 7.0 | 7.5 | 7.5 | 51.0 |
| 5 | GDD-Indexed Phenological Expected Trajectory Baseline | Raw temporal median mixes vegetative & senescent stages | 5.5 | 4.5 | 8.0 | 8.5 | 6.5 | 7.5 | 7.5 | 48.0 |
| 6 | Asymmetric Bipartite Causal Incidence Matrix (learned/structured) | Binary `if` causal conflict check between leaf and satellite | 7.5 | 7.0 | 6.5 | 8.5 | 8.0 | 6.5 | 4.5 | 48.5 |
| 7 | Online Agronomist-Verified Reliability Weight Adaptation | Field memory does not update fusion weights over time | 6.5 | 6.0 | 7.5 | 7.5 | 6.5 | 7.0 | 4.0 | 45.0 |
| 8 | Cross-Scale Leaf → UAV → Sentinel-2 Hierarchical Bridge | Unused UAV dataset; 10,000× scale gap | 7.0 | 6.5 | 5.5 | 7.5 | 7.5 | 5.0 | 3.5 | 42.5 |

---

## 4. Candidate Selection (Phase 5)

**Selected Innovation:** **Candidate 1 — Variogram-Adaptive Geostatistical Evidence Alignment & Redundancy-Aware Multi-Photo Evidential Pooling (V-EAP)**.

### Why V-EAP Beats All Other Candidates
1. **Solves the exact core scientific gap identified in the project's Technical Review:** Bridges the $10,000\times$ scale gap (`0.01 m²` leaf photo vs `100 m²` Sentinel-2 pixel) using *field-measured within-field spatial autocorrelation* rather than arbitrary static distance cutoffs (`65 m`).
2. **Defensible differentiation from prior art:** Combines (i) per-pass Sentinel-2 empirical semivariogram estimation, (ii) GPS-error-convolved Dirichlet evidence discounting, (iii) Kriging-derived Effective Sample Size ($N_{\text{eff}}$) pooling across multiple field photos to eliminate spatial-redundancy overconfidence, and (iv) active $\Delta N_{\text{eff}}$ next-sample waypoint guidance inside one closed-loop evidential engine.
3. **100% Provable on Real Project Data:** Unlike Ideas 6–8 (which require nonexistent multi-year paired ground-truth labels), V-EAP can be experimentally validated right now on **real Sentinel-2 L2A 10m rasters** (spatial cross-validation RMSE vs static `65 m` and IDW) AND **real `MH-SoyaHealthVision` V2 held-out test predictions** (overconfidence & false-high-certainty suppression under clustered vs distributed scouting)!
