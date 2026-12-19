# Updated Patent Gap & Technical Contribution Analysis (Post Phase-10 Audit)

> **Purpose:** Reassess patentability and prior-art boundaries strictly from **verified Phase 10 audit evidence**—separating established mathematical building blocks from CropDoc AI's specific technical integration, demonstrated effects, and remaining unvalidated claims. *This analysis is technical/academic research, not legal advice or a claim of patentability.*

---

## 1. Separation of Established Prior Art vs. CropDoc Technical Mechanism

| Layer in CropDoc AI | Exact Prior Art (Established) | What CropDoc Implements Specifically | Technical Distinction Assessment |
|---|---|---|---|
| **Embedding OOD Gate (`src/leaf/ood.py`)** | Lee et al. (2018) class-conditional Mahalanobis + Liu et al. (2020) Logit Energy; Mohanty et al. (2026) documents Leaf-to-UAV domain shift on `MH-SoyaHealthVision` | Applies L2-normalized Mahalanobis+Energy *not* as a post-hoc UI warning, but as an upstream **cross-scale quarantine signal** assigning full Dempster-Shafer ignorance $\Theta$ to aerial/unusable images inside multimodal satellite-ground fusion | Individual OOD formulas are standard; value lies purely in preventing cross-scale sensor poisoning during multimodal fusion (`100%` UAV rejection vs. `0%` RAPS-only). |
| **Conformal Sets (`src/leaf/conformal.py`)** | Angelopoulos et al. (*ICLR* 2021, RAPS `arXiv:2009.14193`); Karimi & Samavi (`arXiv:2406.10787`) | Wraps temperature-scaled classifier into deterministic RAPS prediction sets `u=0` strictly calibrated on held-out date-grouped splits | Algorithmically identical to split-conformal RAPS; marginal coverage only (`0.9227`), degrades on `20240906` (`0.8444`) and `Frog_Leaf_Eye` (`0.7826`). |
| **Taxonomy Collapse + Asymmetric Power-Set Fusion (`src/fusion/focal_sets.py`)** | Han et al. (*ICLR* 2021, TMC `arXiv:2102.02051`); Dempster-Shafer pignistic transform (`BetP`); `US 12,470,672 B2` (training-time pairing) | **Specific Coupled Mechanism:** (1) Monotonic many-to-one collapse $\tau(C(x)) \subseteq \Theta$ converting fine-grained leaf uncertainty into actionable scouting focal hypotheses (`49.28%` canonical singletons); (2) Pre-normalization asymmetric conflict rule protecting `10 m` canopy stress against `0.01 m²` healthy leaf false-cancellation; (3) Continuous spatial-temporal alignment $\gamma_{\text{total}}$ with V-EAP semivariogram $N_{\text{eff}}$ | **Highest-differentiation core:** Unlike TMC (which trusts singleton views symmetrically) and `US 12,470,672 B2` (which pairs images only during training), CSEF-OOD enforces scale-asymmetric epistemic safety *at inference*. |

---

## 2. What Has Been Experimentally Demonstrated vs. What Remains Speculative

### Experimentally Demonstrated (Verified in Phase 10 Audit)
1. **Cross-Scale UAV Rejection Without Paired UAV Training Labels:** Achieved `AUROC = 1.0000`, `TPR@Val95 = 1.0000` on both `uav_canopy_400` and **`disjoint_300_real_uav`** (`0` overlap with `uav_canopy_400`), preventing aerial scale-mismatch photos from triggering `HEALTHY_CANOPY` overrides (`0.0%` false healthy rate).
2. **Mahalanobis Necessity Over Energy-Only OOD:** Demonstrated Energy-only collapses on synthetic non-foliar (`AUROC = 0.5174`) and Gaussian noise (`0.6647`), while joint Mahalanobis+Energy maintains `AUROC >= 0.9962`.
3. **Full-Population Risk-Coverage Improvement Across Protocols:** Canonical taxonomy collapse raised actionable ID coverage from `74.64%` to `88.65%` (`+47` true decisions, `+11` errors) and cut full-population AURC under both fusion scoring (`0.0767 → 0.0592`) and shared external scalars (`max_p: 0.0908 → 0.0753`), while answered-only error increased by `+1.41 pts` (`10.03% → 11.44%`).

### Speculative / Unproven Gaps Revealed by Phase 10 Audit (Must Not Be Claimed!)
1. **Camera-Date Hardware Confounding in `Healthy_Soyabean`:** All sampled Val/Test `Healthy_Soyabean` photos (`2023`) came from a **`Samsung SM-A135F`**, whereas all `2024` diseased leaves came from a **`Samsung Galaxy F34 5G`**. Cross-camera robustness on unseen smartphones is **unverified**.
2. **Real-World Date-Shift Sensitivity (`11.35%` ID Test FPR / `14.0%` Photometric Jitter FPR):** Validation-calibrated OOD quantiles suffered elevated false positives on early-Sep 2024 dates (`20240902 = 25.37%`, `20240906 = 22.22%`). Real-field distribution-free guarantees are **not** proven.
3. **Simulated Causal Conflict Pairs (`55/60`, Fixable to `60/60`):** Conflict preservation (`55/60` currently, `60/60` verified under `("HEALTHY_CANOPY" in fset and top1 == "Healthy_Soyabean")`) used real `Healthy_Soyabean` images paired with **synthetic stressed satellite inputs** (`mean_stress_score=0.78`), NOT agronomist-verified root-rot/drought field plots matched to live Sentinel-2 passes.
4. **Intra-Answered Ranking Tradeoff (`BetP` vs. Subjective Logic):** `BetP` degraded mid-curve (`c = 0.60`) risk (`0.0806` vs. `0.0444`), showing focal-set collapse prioritizes **coverage** cleanly but does **not** strictly dominate Subjective Logic on mid-coverage calibration without further tuning.

---

## 3. Formal Patentability Risk Assessment (No Guarantees)

- **35 U.S.C. § 103 / EPO Inventive Step:** Examiners could cite Angelopoulos (2021) + Lee (2018) + Han (2021) + `US 12,470,672 B2` as a prima facie obviousness combination unless claims anchor tightly on the **non-obvious cyber-physical interplay**: computing pixel-to-leaf footprint mismatch ($\gamma_{\text{spatial}}, N_{\text{eff}}$), quarantining cross-scale OOD embeddings to $\Theta$, and conditionally gating Dempster normalization when `0.01 m²` healthy conformal predictions conflict with `10 m` canopy reflectance deficit.
- **35 U.S.C. § 101 / India Patents Act § 3(k) Eligibility:** Pure belief/conformal formulas risk software-method rejection unless explicitly tied to physical Sentinel-2 reflectance bands, EXIF/RTK GPS uncertainty covariance, and tangible technical effects (preventing false pesticide dispatches or sensor-scale contamination in automated scouting queues).
- **Mandatory Pre-Filing Validation Needed:** Collect a genuinely geo-registered, multi-camera, multi-date paired dataset linking actual farmer leaf photos, live Sentinel-2 L2A overpasses, and soil/root assays to replace simulated conflict tuples before filing.
