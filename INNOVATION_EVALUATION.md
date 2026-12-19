# CropDoc AI 2.0 — V-EAP Experimental Evaluation

**Evaluation Date:** 2026-12-10  
**Evaluation Script:** [evaluate_veap_innovation.py](file:///C:/Users/Vihaan%20Karame/Desktop/MY%20STUFF/Cropdoc_Ai/src/evaluation/evaluate_veap_innovation.py)  
**Outputs:** [veap_evaluation_results.json](file:///C:/Users/Vihaan%20Karame/Desktop/MY%20STUFF/Cropdoc_Ai/reports/veap_evaluation/veap_evaluation_results.json), [veap_redundancy_evaluation.png](file:///C:/Users/Vihaan%20Karame/Desktop/MY%20STUFF/Cropdoc_Ai/reports/veap_evaluation/veap_redundancy_evaluation.png)

---

## 1. Experiment 1: Real Sentinel-2 L2A 10m Spatial Cross-Validation

We acquired live Sentinel-2 L2A scenes from Element84 Earth Search STAC across three distinct real agricultural fields in Maharashtra, fitted `fit_empirical_semivariogram()` on cloud-free NDVI pixels, and ran 30% held-out pixel spatial prediction cross-validation (`120` anchor points, `gps_jitter_m ∈ {0.0, 10.0}`):

| Field (Real Sentinel-2 Scene) | Valid Pixels | Fitted $\hat{\phi}$ (m) | $\kappa$ | Fit Time (ms) | GPS Jitter (m) | Static `65m` RMSE | IDW RMSE | **V-EAP RMSE** | V-EAP Gain vs Static |
|---|---|---|---|---|---|---|---|---|---|
| Pune Smallholder (~2.5 ha, `S2B_43QCA_20261025_0_L2A`) | 303 | **11.29** | 0.9848 | 27.00 | 0.0 | 0.35110 | 0.33119 | 0.34124 | **+2.81%** |
| Pune Smallholder (~2.5 ha, `S2B_43QCA_20261025_0_L2A`) | 303 | **11.29** | 0.9848 | 27.00 | 10.0 | 0.35206 | 0.35684 | **0.34292** | **+2.59%** |
| Baramati Irrigated (~16 ha, `S2C_43QDA_20261030_0_L2A`) | 1,720 | **133.02** | 0.6189 | 81.05 | 0.0 | 0.25038 | 0.22674 | 0.23556 | **+5.92%** |
| Baramati Irrigated (~16 ha, `S2C_43QDA_20261030_0_L2A`) | 1,720 | **133.02** | 0.6189 | 81.05 | 10.0 | 0.25075 | 0.24250 | 0.24295 | **+3.11%** |
| Latur Soybean Block (~36 ha, `S2C_43QFA_20261027_0_L2A`) | 3,768 | **31.41** | 0.4673 | 71.12 | 0.0 | 0.32102 | 0.32016 | **0.31215** | **+2.76%** |
| Latur Soybean Block (~36 ha, `S2C_43QFA_20261027_0_L2A`) | 3,768 | **31.41** | 0.4673 | 71.12 | 10.0 | 0.32103 | 0.32653 | **0.31433** | **+2.09%** |

### Key Takeaways & Error Analysis
1. Real fields exhibit dramatically different correlation ranges ($\hat{\phi} \in [11.29\text{ m}, 133.02\text{ m}]$) and structural continuity ratios ($\kappa \in [0.4673, 0.9848]$), demonstrating why a fixed `65 m` alignment radius miscalibrates spatial transferability.
2. V-EAP beat the static `65 m` baseline on **6/6** field-and-jitter conditions (`+2.09%` to `+5.92%` RMSE reduction; MAE also improved on all 6/6 conditions).
3. Under realistic `10 m` GPS jitter, IDW degraded sharply on Pune (`0.33119 → 0.35684`) and Latur (`0.32016 → 0.32653`), whereas V-EAP's nugget-and-range attenuation preserved the lowest error on noisy heterogeneous fields.

---

## 2. Experiment 2: Multi-Photo Redundancy Control on Held-Out V2 Leaf Test Predictions

Using actual calibrated probabilities from `models/leaf_disease/best_model.pth` (`ResNet-18`, $T = 1.1788$) on the `414` held-out V2 test images (`250` trials per setting, $\hat{\phi} = 45.0\text{ m}$, $\kappa = 0.92$):

| Sampling Protocol | Nominal $M$ | Mean $N_{\text{eff}}$ | Accuracy (Naive) | Accuracy (V-EAP) | Wrong-Pred Conf (Naive) | Wrong-Pred Conf (V-EAP) |
|---|---|---|---|---|---|---|
| `clustered_1.5m` | 1 | 1.000 | 0.704 | 0.704 | 0.3968 | 0.3968 |
| `clustered_1.5m` | 3 | 1.086 | 0.668 | 0.664 | 0.4749 | **0.3942** |
| `clustered_1.5m` | 5 | 1.107 | 0.716 | 0.708 | 0.4907 | **0.3876** |
| `clustered_1.5m` | 8 | 1.120 | 0.696 | 0.712 | 0.4889 | **0.3835** (-21.5%) |
| `evsi_distributed_35m` | 1 | 1.000 | 0.624 | 0.624 | 0.3909 | 0.3909 |
| `evsi_distributed_35m` | 3 | 1.604 | 0.740 | 0.740 | 0.3984 | **0.3638** |
| `evsi_distributed_35m` | 5 | 1.715 | 0.824 | **0.828** | 0.3653 | **0.3276** |
| `evsi_distributed_35m` | 8 | 1.764 | 0.832 | 0.828 | 0.3844 | **0.3337** |

### Key Takeaways
- **Redundancy suppression:** When a farmer snaps 8 clustered photos at the same spot (`clustered_1.5m`), naive evidence summation inflates wrong-prediction Dirichlet confidence from `0.3968` to `0.4889` with zero accuracy gain; V-EAP bounds $N_{\text{eff}} = 1.120$ and cuts wrong-prediction confidence to `0.3835` (`-21.5%`).
- **Value of distributed scouting:** Spacing photos across the zone (`evsi_distributed_35m`) raises zone-level accuracy from `0.624` ($M=1$) to `0.828` ($M=5$) while $N_{\text{eff}}$ rises cleanly from `1.000` to `1.715`.

---

## 3. Experiment 3: Computational Cost

| Operation / Photo Count $M$ | Mean Runtime (ms) |
|---|---|
| Empirical Semivariogram Fit (per satellite sync, 303–3,768 pixels) | `27.0 – 81.1 ms` |
| V-EAP Pooling + 9-pt Gauss-Hermite GPS Convolution ($M=1$) | `1.136 ms` |
| V-EAP Pooling + 9-pt Gauss-Hermite GPS Convolution ($M=5$) | `1.524 ms` |
| V-EAP Pooling + 9-pt Gauss-Hermite GPS Convolution ($M=20$) | `1.568 ms` |

---

## 4. Limitations

1. Experiment 1 validates spatial representativeness directly on real 10m Sentinel-2 pixels, while Experiment 2 tests real V2 held-out leaf model predictions under simulated spatial clustering/distribution protocols because no public dataset contains real paired multi-photo GPS coordinates per zone alongside verified field disease ground truth.
2. Isotropic exponential variograms assume direction-invariant spatial correlation; elongated row-crop irrigation or tillage strips may exhibit directional anisotropy (potential future extension).
