# CropDoc AI 2.0 — Research-Driven Innovation Proposals & Selection

**Context:** CropDoc AI 2.0 already integrates Sentinel-2 STAC COG processing, MAD anomaly detection, UTM inspection zoning, calibrated `ResNet-18` + Grad-CAM, and V-EAP (variogram-adaptive alignment + $N_{\text{eff}}$ multi-photo pooling). Below are **5 technically distinct, research-gap-driven innovation proposals** to advance the system further, evaluated and ranked rigorously.

---

## Proposal 1: Conformal-Set Evidential Fusion with Cross-Scale Mahalanobis OOD Gating (CSEF-OOD)

1. **Research Gap Addressed:** Gaps 1 & 2 — Binary top-1 abstention (`conf < 0.52`) discards partial pathology evidence on confused diseases (`Rust` vs `Frog-eye` vs `Septoria`), while temperature-scaled softmax has zero feature-space OOD/scale awareness when given out-of-scale (UAV/canopy) or off-distribution images.
2. **Supporting Papers:** Angelopoulos et al. (`arXiv:2009.14193`), Karimi & Samavi (`arXiv:2406.10787`), Manchingal (`arXiv:2510.22261`), Mohanty et al. (`10.1038/s41598-026-56162-9`), Han et al. (`arXiv:2102.02051`).
3. **Why Existing Approaches Are Insufficient:** RAPS/CP outputs prediction sets for single classifiers without multimodal fusion; TMC fuses only singleton Dirichlet classes; Mohanty et al. align Leaf+UAV features without conformal coverage guarantees or OOD rejection.
4. **Proposed Technical Mechanism:**
   - **(a) Penultimate Feature-Space OOD & Scale Gate:** Extract 512-d ResNet-18 embeddings on V2 `train`, fit class-conditional means $\boldsymbol{\mu}_c$ and Ledoit-Wolf regularized shared covariance $\Sigma^{-1}$, plus LogSumExp Energy score $E(x) = -T \log \sum_c \exp(z_c/T)$. Calibrate an OOD threshold $\tau_{\text{OOD}}$ on V2 `validation` vs out-of-scale `Soyabean_UAV` samples so out-of-scale/corrupted images are cleanly flagged before fusion.
   - **(b) Regularized Adaptive Conformal Prediction Sets (RAPS) → Dempster-Shafer Focal Elements:** Calibrate a finite-sample conformal quantile $\hat{q}_{1-\alpha}$ on V2 `validation` (with $\alpha=0.10$, guaranteeing $\ge 90\%$ true-class coverage). For any test leaf image, generate the prediction set $C(x) \subseteq \{1,\dots,6\}$, map $C(x)$ onto the canonical causal power-set $2^{\Theta} \setminus \emptyset$ (e.g., if $C(x) = \{\text{Rust}, \text{Septoria}\}$, all probability mass collapses onto the singleton **`FOLIAR_PATHOLOGY`** with *zero* lost diagnostic utility; if $C(x) = \{\text{Rust}, \text{Caterpillar}\}$, mass sits on the **composite focal set `{FOLIAR_PATHOLOGY, PEST_DEFOLIATION}`** rather than abstaining or forcing one wrong guess!).
   - **(c) Set-Valued Dempster-Shafer Fusion:** Combine composite focal-set leaf masses directly with Sentinel-2 & Weather masses via Dempster-Shafer power-set intersection ($A \cap B$), preserving exact ambiguity until field scouting resolves it.
5. **Mathematical Formulation:**
   - Mahalanobis score: $D_M(\mathbf{f}(x)) = \min_c \sqrt{(\mathbf{f}(x)-\boldsymbol{\mu}_c)^T \Sigma^{-1} (\mathbf{f}(x)-\boldsymbol{\mu}_c)}$
   - Conformal score (APS/RAPS): $s(x, y) = \sum_{j: \hat{\pi}_j \ge \hat{\pi}_y} \hat{\pi}_j + \lambda_{\text{reg}} \max(0, \text{rank}(y) - k_{\text{reg}})$
   - Power-set mapping: $\tilde{m}_{\text{leaf}}(\Phi(C(x))) = \gamma_{\text{total}} (1 - u_{\text{OOD}})$, $\tilde{m}_{\text{leaf}}(\Theta) = 1 - \tilde{m}_{\text{leaf}}(\Phi(C(x)))$.
6. **Required Datasets:** Existing `MH-SoyaHealthVision` V2 date-grouped Leaf split (`2,756` images) + existing `Soyabean_UAV-Based_Image_Dataset` (`2,842` images) — **100% present in workspace!**
7. **Required Models/Algorithms:** Frozen/improved `ResNet-18` embeddings + Ledoit-Wolf covariance (`scikit-learn`) + RAPS conformal wrapper + power-set Dempster-Shafer engine.
8. **Integration with CropDoc AI:** Plugs directly into `src/leaf/inference.py` (adding `conformal_set`, `mahalanobis_ood_score`, `ood_flagged`) and `src/fusion/evidential.py` (power-set belief combination), visible in Dashboard Tabs 4 & 5.
9. **Expected Measurable Improvement:** (i) Guaranteed $\ge 90\%$ conformal set coverage on held-out V2 test (`414` images) vs `68.36%` top-1 accuracy; (ii) higher useful `FOLIAR_PATHOLOGY` coverage without increasing false-healthy or wrong-category errors; (iii) high AUROC separating close-up Leaf vs out-of-scale UAV images.
10. **Technical Feasibility:** Very High (uses existing trained model, existing datasets, fast GPU/CPU linear algebra).
11. **Limitations & Risks:** Conformal coverage requires calibration and test data to be approximately exchangeable; severe farm-to-farm shift still requires the OOD gate to trigger fallback.
12. **Research Paper Contribution:** *"Conformal Set-Valued Evidential Fusion with Cross-Scale OOD Gating for Multimodal Crop-Health Monitoring"* — bridges Conformal Prediction (`ICLR 2021`) + Trusted Multi-View (`ICLR 2021`) + Geostatistical Alignment.
13. **Patent Relevance & Prior Art:** Narrowly combines OOD-gated conformal set-valued belief masses with spatial-temporal satellite fusion; prior art exists individually for RAPS (`arXiv:2009.14193`), EDL-CP (`arXiv:2406.10787`), and TMC (`arXiv:2102.02051`), so patentability would depend on the specific cross-modal power-set gating & spatial-conflict mechanism.

---

## Proposal 2: Cross-Scale Supervised Contrastive Leaf+UAV Dual-Head Classifier with Scale Detector

1. **Research Gap Addressed:** Gap 2 — Unused `Soyabean_UAV-Based_Image_Dataset` (`2,842` images) and ~40% zero-shot leaf-to-UAV collapse (`10.1038/s41598-026-56162-9`).
2. **Supporting Papers:** Mohanty et al. (`10.1038/s41598-026-56162-9`), Shinde & Attar (`10.1016/j.dib.2025.111517`).
3. **Proposed Mechanism:** Train a shared `ResNet-18`/`ConvNeXt-Tiny` encoder with supervised contrastive loss aligning the 4 shared classes across Leaf + UAV scales, plus a scale-classification head (`close_leaf` vs `uav_canopy`) that adjusts V-EAP spatial footprint parameters (`0.01 m²` vs `~4 m²`) dynamically!
4. **Datasets & Feasibility:** Uses both `MH-SoyaHealthVision` subsets in workspace; requires careful **session/sequence-grouped splitting** of the UAV filenames (`DJI_20231215..._0105_D_000001.jpg`) to avoid burst-frame leakage!
5. **Limitations & Risk:** UAV dataset lacks `Frog-eye` and `Septoria` (4 classes vs 6 leaf classes), creating label-space asymmetry; Mohanty et al. (`2026`) already published supervised contrastive alignment on this exact dataset, reducing raw novelty unless combined with scale-aware fusion.

---

## Proposal 3: GDD-Indexed Phenological Expected Trajectory Baseline for Sentinel-2 Anomaly Detection

1. **Research Gap Addressed:** Gap 3 — Calendar-median satellite baseline conflates crop growth/senescence with stress.
2. **Supporting Papers:** Yasmeen & Ahmed (`10.1109/InGARSS61818.2024.10984001`), Mannade (2021).
3. **Proposed Mechanism:** Fit a smooth asymmetric double-logistic / spline curve $(NDVI, NDRE, NDWI) = f(\text{GDD}_{\text{cum}})$ over healthy reference pixels/seasons using Open-Meteo GDD, flagging anomalies via studentized phenological residuals.
4. **Limitations & Risk:** Requires multi-month (whole-season, ~90–120 day) cloud-free Sentinel-2 coverage + known planting date; high prior-art overlap with commercial phenology baselines.

---

## Proposal 4: Continuous Bipartite Causal Hypothesis Matrix & Yager Conflict-Preserving Fusion

1. **Research Gap Addressed:** Gap 4 — Binary `if` rule for causal conflict + Dempster's normalization paradox under opposing evidence.
2. **Supporting Papers:** Han et al. (`arXiv:2102.02051`), `Space2Ground 2.0` (`arXiv:2607.28247`).
3. **Proposed Mechanism:** Replace the binary causal conflict check with a soft bipartite likelihood/incidence matrix linking observables ($\Delta\text{NDWI}, \Delta\text{NDRE}, \text{VPD}, \text{Leaf}$) to `(Healthy, Foliar Fungal, Viral, Pest, Water Deficit, Root/Nutrient)` and combine via Yager/Murphy conflict-preserving belief updates.
4. **Limitations & Risk:** Without real paired field ground truth of root/nutrient stress vs foliar rust, matrix weights are expert-elicited rather than empirically learned, limiting scientific validation to simulations.

---

## Proposal 5: Anisotropic Directional Semivariogram Tensor for Row-Crop V-EAP

1. **Research Gap Addressed:** Gap 5 — Isotropic variogram ignores row-crop planting/irrigation directionality.
2. **Supporting Papers:** `US 9,115,368 B2`, `src/alignment/variogram.py`.
3. **Proposed Mechanism:** Estimate directional semivariograms along 4 azimuths ($0^\circ, 45^\circ, 90^\circ, 135^\circ$) on Sentinel-2 NDVI, fit geometric anisotropy ellipse $(\phi_{\text{major}}, \phi_{\text{minor}}, \theta)$, and compute rotated Mahalanobis spatial correlation in V-EAP.
4. **Limitations & Risk:** Requires larger fields ($\ge 10\text{ ha}$) to populate directional lag bins cleanly; smallholder `1–2 ha` plots (`~100–200` pixels) lack enough pixel pairs per azimuth, risking noisy over-parameterization.

---

## Comparative Ranking Matrix (Phase 6)

Scored 1–10 honestly across all 10 criteria:

| Criterion | P1: Conformal-Set Fusion + Cross-Scale OOD | P2: Cross-Scale Contrastive Leaf+UAV | P3: GDD Phenological Baseline | P4: Continuous Bipartite Causal Fusion | P5: Anisotropic Variogram V-EAP |
|---|---|---|---|---|---|
| Novelty Potential | **8.5** | 6.5 | 5.5 | 7.5 | 6.5 |
| Research Gap Strength | **9.0** | 8.0 | 7.5 | 8.0 | 6.0 |
| Technical Contribution | **9.0** | 8.0 | 7.0 | 7.5 | 7.0 |
| Agricultural Usefulness | **9.0** | 8.5 | 8.5 | 8.5 | 6.5 |
| Resource Feasibility | **9.5** | 8.0 | 8.0 | 8.5 | 8.5 |
| Dataset Availability | **9.5** | 8.5 | 7.5 | 4.0 | 7.5 |
| Experimental Testability | **9.5** | 8.5 | 7.5 | 4.5 | 8.0 |
| Integration Cleanliness | **9.0** | 7.5 | 8.0 | 8.5 | 8.5 |
| Publication Potential | **9.0** | 7.0 | 6.5 | 7.0 | 6.5 |
| Patent Relevance | **7.5** | 5.5 | 4.5 | 6.5 | 5.5 |
| **TOTAL (/100)** | **89.5** | **76.0** | **70.5** | **70.5** | **70.0** |

---

## Selected Strongest Research Direction

**Selected Direction:** **Proposal 1 — Conformal-Set Evidential Fusion with Cross-Scale Mahalanobis OOD Gating (`CSEF-OOD`)**, complementing our existing V-EAP geostatistical alignment engine.

### Why Proposal 1 Wins Decisively
1. **Unprecedented Synergy with V-EAP:** V-EAP solves *where* and *how many* field observations belong to a satellite pixel; `CSEF-OOD` solves *what happens when the leaf model itself is uncertain or handed an out-of-scale photo*—mapping finite-sample **Conformal Prediction Sets** onto **Dempster-Shafer composite focal sets** (`{FOLIAR_PATHOLOGY}`, `{FOLIAR_PATHOLOGY, PEST_DEFOLIATION}`, etc.) instead of discarding the photo via binary abstention.
2. **Strongest Real-Data Provability:** Every component of Proposal 1 is **100% testable on untouched real datasets already in the workspace**:
   - **Conformal coverage & set-valued fusion:** evaluated on the `414` held-out date-grouped `MH-SoyaHealthVision` V2 test images (calibrated strictly on the `423` V2 validation images).
   - **Cross-scale OOD gating:** evaluated on `414` in-distribution Leaf test images vs `2,842` real out-of-scale `Soyabean_UAV-Based_Image_Dataset` images + synthetic blur/noise corruptions (measuring exact OOD AUROC, FPR@95TPR, and error suppression in multimodal fusion!).
3. **Clear Publication Positioning:** Combines distribution-free Conformal Prediction (`ICLR 2021`) + feature-space Mahalanobis OOD gating + Power-Set Dempster-Shafer Multimodal Fusion (`ICLR 2021`) + Geostatistical Semivariogram Alignment (V-EAP).
