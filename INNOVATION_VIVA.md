# CropDoc AI 2.0 — V-EAP Viva & Professor Presentation Guide

## 1. The 60-Second Pitch

> "A smartphone leaf photo covers roughly $0.01\text{ m}^2$, whereas one Sentinel-2 pixel covers $100\text{ m}^2$—a $10{,}000\times$ scale gap. Earlier versions of CropDoc checked compatibility using a fixed hardcoded $65\text{ m}$ cutoff, and if a farmer uploaded 5 photos from the exact same plant, naive fusion treated them as 5 independent pieces of evidence.
>
> Our innovation—**V-EAP (Variogram-Adaptive Geostatistical Evidence Alignment and Redundancy-Aware Multi-Photo Pooling)**—measures the actual spatial correlation range $\hat{\phi}$ and micro-noise ratio directly from the Sentinel-2 canopy raster using an empirical semivariogram. It integrates GPS uncertainty over that fitted field correlation kernel, and uses Kriging weights and **Effective Sample Size ($N_{\text{eff}}$)** to stop clustered photos from inflating false certainty while guiding the scout to the exact next location in the zone that maximizes independent information."

---

## 2. Core Questions Examiners Ask (with Concise Answers)

1. **Why not keep a fixed radius like 50 m or 65 m?**
   - On three real Sentinel-2 fields we measured in Maharashtra, the fitted correlation range varied from **$11.29\text{ m}$** (patchy 2.5 ha Pune plot) to **$133.02\text{ m}$** (uniform 16 ha Baramati farm). A fixed $65\text{ m}$ rule is 6× too wide for patchy plots and 2× too narrow for uniform plots.

2. **How do you stop 5 photos of one wrong leaf from fooling the AI?**
   - We build the $M \times M$ spatial correlation matrix $R_{ij} = \kappa \exp(-d_{ij}/\hat{\phi})$ between the photos and compute $N_{\text{eff}} = \mathbf{1}^T R^{-1}\mathbf{1}$. For 8 photos within $1.5\text{ m}$, $N_{\text{eff}} = 1.12$ instead of $8.0$, reducing wrong-prediction confidence by **21.5%** on held-out soybean leaf test images.

3. **How do you handle GPS error mathematically?**
   - Instead of a brittle `if gps > 50m: reject` rule, we integrate the variogram correlation function against the 2D Gaussian combined Sentinel-2 + phone GPS error ellipse ($\sigma = \sqrt{\sigma_{\text{S2}}^2 + \sigma_{\text{GPS}}^2}$) using 9-point Gauss-Hermite quadrature.

4. **What if the satellite says stressed, and the aligned leaf photo says healthy?**
   - Spatial compatibility is not causal compatibility. Our Subjective Logic / Dempster-Shafer fusion separates foliar diseases from systemic abiotic/root stresses and flags a **Causal Conflict Alert (`VERIFY`)** so a healthy leaf never cancels a canopy water or root crisis.

5. **Does this add heavy latency?**
   - No. Variogram fitting runs once per satellite sync in **27–81 ms**, and multi-photo $N_{\text{eff}}$ pooling + next-sample EVSI guidance runs in **1.1–1.6 ms** per inspection.
