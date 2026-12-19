# CropDoc AI 2.0 — V-EAP Technical Design & Mathematical Formulation

**Innovation:** *Variogram-Adaptive Geostatistical Evidence Alignment & Redundancy-Aware Multi-Photo Evidential Pooling (V-EAP)*

---

## 1. Exact Technical Problem

In CropDoc AI 2.0's baseline architecture:
1. **Static Spatial Decay (`phi_range_m = 65.0`):** `evaluate_alignment()` assumed every field has identical spatial correlation range (`65 m`) and penalized GPS uncertainty with an uncalibrated quadratic cutoff `1 - sigma^2 / 50^2`. In reality, a localized pest pocket has a short correlation range (`~15–30 m`), whereas a field-wide moisture/vigor gradient persists over `120–250 m`.
2. **Multi-Photo Spatial Redundancy Blindness:** When a farmer submits $M > 1$ leaf photos in a zone, naive Bayesian/Dirichlet aggregation treats all $M$ photos as independent observations. Five photos snapped 1 m apart on the same plant inflate evidence mass $5\times$ even if the CNN misclassifies that plant!

---

## 2. Before-and-After Architecture

```
BEFORE (Baseline CropDoc 2.0):
  Sentinel-2 NDVI ──▶ Zone Priority
  Single Leaf Photo + Static φ=65m ──▶ γ_spatial ──▶ Single-Photo Dirichlet Fusion

AFTER (V-EAP Innovation):
  Sentinel-2 NDVI ──▶ Empirical Semivariogram γ̂(h) ──▶ Fitted (c0, c1, φ̂, κ)
                            │                                  │
                            ▼                                  ▼
             GPS-Convolved Correlation γ_spatial    M×M Spatial Correlation Matrix R_ij
                            │                                  │
                            │                                  ▼
                            │                   Kriging Weights w & N_eff = 1ᵀ R⁻¹ 1
                            │                                  │
                            └──────────────┬───────────────────┘
                                           ▼
                      N_eff-Bounded Multi-Photo Dirichlet + Dempster-Shafer Fusion
                                           │
                                           ▼
                        Active Next-Sample EVSI Coordinate (max ΔN_eff)
```

---

## 3. Mathematical Formulation

### Stage 1: Empirical Semivariogram Estimation from Sentinel-2
Given cloud-free valid pixel coordinates $\{\mathbf{x}_i\}_{i=1}^{N}$ in UTM meters and standardized NDVI values $z_i = (v_i - \bar{v}) / s_v$:
$$\hat{\gamma}(h_b) = \frac{1}{2|N(h_b)|} \sum_{(i,j) \in N(h_b)} (z_i - z_j)^2$$

We fit a bounded isotropic exponential semivariogram via Cressie-weighted nonlinear least squares ($\text{weight } w_b = \sqrt{|N(h_b)|} / h_b$):
$$\gamma(h; c_0, c_1, \hat{\phi}) = c_0 + c_1 \left(1 - \exp\!\left(-\frac{h}{\hat{\phi}}\right)\right), \quad c_0 \ge 0,\; c_1 > 0,\; \hat{\phi} \in [10, 400]\text{ m}$$

The **structural continuity ratio** is:
$$\kappa = \frac{c_1}{c_0 + c_1} \in [0.15, 0.99]$$
When micro-noise dominates ($c_0 \gg c_1$), $\kappa \to 0$, preventing point photos from extrapolating across noisy pixels.

### Stage 2: GPS-Covariance-Convolved Spatial Discount Weight
Let total horizontal geolocation uncertainty combining Sentinel-2 CE95 ($\sigma_{\text{S2}} \approx 10\text{ m}$) and smartphone GPS ($\sigma_{\text{GPS}}$) be $\sigma = \sqrt{\sigma_{\text{S2}}^2 + \sigma_{\text{GPS}}^2}$, with $\boldsymbol{\epsilon} \sim \mathcal{N}(\mathbf{0}, \sigma^2 I_2)$. We compute $\gamma_{\text{spatial}}$ by integrating the variogram correlation kernel over the 2D Gaussian error distribution via exact 9-point Gauss-Hermite tensor quadrature:
$$\gamma_{\text{spatial}}(\mathbf{x}_{\text{photo}}, \text{zone}) = \kappa \sum_{a=1}^{3}\sum_{b=1}^{3} \omega_a \omega_b \exp\!\left(-\frac{\sqrt{(d_{\text{eff}} + \eta_a \sigma)^2 + (\eta_b \sigma)^2}}{\hat{\phi}}\right)$$
where $\eta \in \{-\sqrt{3}, 0, \sqrt{3}\}$ and $\omega \in \{1/6, 4/6, 1/6\}$.

### Stage 3: Redundancy-Corrected Multi-Photo Kriging Weights & Effective Sample Size ($N_{\text{eff}}$)
For $M$ geotagged leaf photos at UTM coordinates $\{\mathbf{x}_1, \dots, \mathbf{x}_M\}$ inside a zone, form the $M \times M$ spatial correlation matrix:
$$R_{ij} = \begin{cases} 1, & i = j \\ \kappa \exp\!\left(-\frac{\|\mathbf{x}_i - \mathbf{x}_j\|_2}{\hat{\phi}}\right), & i \neq j \end{cases}$$

Solving $R \mathbf{u} = \mathbf{1}$ yields:
- **Effective Independent Sample Size:**
  $$N_{\text{eff}} = \operatorname{clip}\!\left(\sum_{i=1}^{M} u_i,\; 1.0,\; M\right)$$
- **Kriging Representativeness Weights** (modulated by per-photo reliability $r_i \gamma_i$):
  $$w_i = \frac{\max(0, u_i) \cdot r_i \gamma_i}{\sum_{j=1}^{M} \max(0, u_j) \cdot r_j \gamma_j}$$
- **Bounded Multi-Photo Dirichlet Evidence:**
  $$\tilde{\mathbf{e}}_{\text{leaf}} = \left(M_0 \cdot \min(N_{\text{eff}}, 2.6) \cdot \bar{r}\right) \sum_{i=1}^{M} w_i \mathbf{p}_i$$
  so clustered photos ($R_{ij} \to \kappa \implies N_{\text{eff}} \approx 1$) cannot inflate belief mass above a single independent sample, whereas spatially distributed photos earn up to $2.6\times$ evidence mass.

### Stage 4: Active Next-Sample EVSI Guidance
For candidate interior points $\mathbf{x}^* \in \text{Zone}$:
$$\mathbf{x}^*_{\text{next}} = \arg\max_{\mathbf{x}^*} \left[\mathbf{1}^T R(\{\mathbf{x}_1,\dots,\mathbf{x}_M, \mathbf{x}^*\})^{-1} \mathbf{1} - N_{\text{eff}}\right]$$
guiding the farmer directly to the spatial location that maximizes independent information gain.
