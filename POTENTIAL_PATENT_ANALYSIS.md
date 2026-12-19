# CropDoc AI 2.0 — Potential Patentability & Prior-Art Analysis (CSEF-OOD)

> **Legal Disclaimer:** This technical analysis identifies established prior art, technical differentiators, empirical evidence, and open patentability questions for academic/legal review. It does **not** constitute legal advice, a freedom-to-operate opinion, or a guarantee of patentability. Any patent filing requires a formal prior-art search and review by a registered patent attorney under jurisdiction-specific statutes (e.g., 35 U.S.C. § 101 / § 103 in the US, EPO problem-solution approach, or Section 3(k) of the Indian Patents Act).

---

## 1. Summary of Implemented Mechanism (`CSEF-OOD`)

CropDoc AI integrates **Conformal-Set Evidential Fusion with Cross-Scale Feature-Space OOD Gating** (`src/leaf/ood.py`, `src/leaf/conformal.py`, `src/fusion/focal_sets.py`) with the existing **Continuous Spatial-Temporal Evidence Alignment Gate** (`src/alignment/continuous_gate.py`) and **V-EAP Semivariogram Pooling** (`src/alignment/variogram.py`). Specifically, the implemented workflow:
1. Extracts penultimate 512-d L2-normalized ResNet-18 embeddings and classifier logits (`extract_penultimate_features_and_logits`) to flag out-of-scale aerial/canopy photos or corrupted inputs using joint class-conditional Ledoit-Wolf Mahalanobis distance and logit free energy calibrated on validation quantiles (`FeatureOODDetector`), gating OOD inputs directly to full Dempster-Shafer ignorance $\Theta$.
2. Generates finite-sample RAPS conformal prediction sets $C(x) \subseteq \mathcal{Y}$ calibrated on held-out date-grouped validation data (`RAPSConformalPredictor`), eliminating brittle top-1 abstention heuristics.
3. Maps heterogeneous species/disease prediction sets $C(x)$ onto **agronomically justified canonical causal focal subsets** $F_{\text{leaf}} \subseteq \Theta = \{\text{HEALTHY\_CANOPY}, \text{FOLIAR\_PATHOLOGY}, \text{PEST\_DEFOLIATION}, \text{SYSTEMIC\_ABIOTIC\_STRESS}\}$ so within-family ambiguity (e.g., *Rust* vs. *Septoria*) collapses cleanly into singleton `{FOLIAR_PATHOLOGY}` mass, while cross-family ambiguity stays as composite subsets in $2^\Theta$.
4. Combines composite satellite vegetation stress focal sets (which never pinpoint a specific disease alone), alignment-discounted conformal leaf focal sets, and bounded weather priors via exact Dempster-Shafer power-set intersection—while detecting **asymmetric causal conflict** (healthy foliage inside a high-stress satellite zone $\rightarrow$ `VERIFY` + `SYSTEMIC_ABIOTIC_STRESS`) **before** Dempster normalization.

---

## 2. Established Prior Art (What Already Exists)

Every individual mathematical primitive inside CSEF-OOD has known published prior art:

| Prior Art Reference | Year / ID | Established Contribution | Relation to CSEF-OOD |
|---|---|---|---|
| **RAPS Conformal Prediction** (Angelopoulos et al.) | 2021, *ICLR* (`arXiv:2009.14193`) | Finite-sample regularized adaptive prediction sets over softmax logits | `RAPSConformalPredictor` directly uses RAPS (`k_reg=1`, `lam_reg=0.05`) |
| **Mahalanobis & Energy OOD Detection** (Lee et al., NeurIPS 2018; Liu et al., NeurIPS 2020) | 2018 / 2020 | Class-conditional Gaussian Mahalanobis distance & Helmholtz logit energy $E(x)$ | `FeatureOODDetector` combines L2-normalized Mahalanobis + Energy z-scores |
| **Trusted Multi-View Classification (TMC)** (Han et al.) | 2021, *ICLR* (`arXiv:2102.02051`) | Dynamic Dirichlet / Dempster-Shafer evidence fusion across views | Prior multimodal fusion over singletons; lacks conformal sets, OOD cross-scale gating, and causal conflict preservation |
| **Evidential Uncertainty Sets via Conformal Prediction** (Karimi & Samavi) | 2024, `arXiv:2406.10787` | Combining conformal prediction with evidential uncertainty sets | Applied to unimodal classification; does not bridge multimodal satellite-leaf causal conflict or taxonomy collapse |
| **Cross-Scale Soybean Leaf-to-UAV Contrastive Framework** (Mohanty et al.) | 2026, *Scientific Reports* (`10.1038/s41598-026-56162-9`) | Documents leaf-to-UAV shift on `MH-SoyaHealthVision` & uses supervised contrastive alignment | Requires labeled UAV training data to classify UAV imagery; does **not** use OOD gating or multimodal satellite fusion |
| **Space2Ground 2.0 & CropSight-US** | 2026 (`arXiv:2607.28247`, `10.5194/essd-18-3069-2026`) | Multimodal street-view + Sentinel-2 fusion for crop-type mapping | Restricted to crop-type classification; lacks conformal pathology sets, OOD scale gating, and non-foliar stress separation |
| **US 12,470,672 B2** | 2025 | Couples near-surface plant images with overlapping satellite imagery/dates to train upscaled disease models | Training-time spatial-temporal pairing rule, **not** inference-time OOD + conformal focal-set abstention |
| **US 9,115,368 B2** & **US 11,663,753** | 2015 / 2023 | Semivariogram field-trial adjustment; satellite productivity zoning | Single-modality geospatial tools without leaf DL conformal sets or multimodal conflict rules |

---

## 3. Technical Differentiators & Measurable Technical Effect

### What Is Genuinely Different in CropDoc AI's Integration
1. **Cross-Scale Physical Safety Gating Prior to Multimodal Belief Fusion:** Rather than blindly trusting softmax/TMC uncertainty on overhead UAV photos or requiring paired UAV training labels, CSEF-OOD places an L2-normalized Mahalanobis+Energy gate *upstream* of conformal focal-set construction so cross-scale photos are cleanly quarantined as full ignorance $\Theta$ without overwriting stressed satellite zones.
2. **Hierarchical Taxonomy Collapse from Fine-Grained RAPS Sets to Coarse Agronomic Focal Sets:** Bridging fine-grained species-disease conformal sets $C(x) \subseteq \mathcal{Y}$ onto coarser causal-mechanism focal sets $F_{\text{leaf}} \subseteq \Theta$ creates a mathematically valid "collapse" (49.28% of ID test samples become singleton canonical beliefs while preserving 98.55% canonical family coverage), resolving the tension between multi-class leaf confusion and coarse actionable scouting decisions.
3. **Asymmetric Causal Conflict Detection Inside Set-Valued Dempster-Shafer Fusion:** Preserves physical scale asymmetry—satellite 10m stress paired with a single aligned healthy leaf still forces `VERIFY` and `SYSTEMIC_ABIOTIC_STRESS` rather than cancelling stress via Dempster conflict normalization.

### Verified Technical Effect (`reports/csef_ood_evaluation/csef_ood_evaluation.json`)
- **Cross-Scale UAV OOD Rejection:** Increased from `76.5%` (baseline binary entropy) and `0.0%` (RAPS without OOD) to **`100.0%`** (`AUROC = 1.0`, `FPR95 = 0.0` against 400 real UAV canopy images; `AUROC = 0.9962–1.0` on noise/blur/non-foliar OOD domains, whereas Energy-only OOD collapsed to `0.5174`–`0.6647` AUROC).
- **Actionable ID Coverage & Selective Risk:** Increased V2 test ID coverage from **`74.64%`** to **`88.65%`** (+14.01 pts) and cut Risk-Coverage `AURC` by **22.8%** (`0.0767` $\rightarrow$ `0.0592`) without degrading family decision accuracy (`88.56%` vs. `89.97%`).
- **Causal Conflict Protection:** Preserved **`55/60` (`91.7%`)** explicit conflict flags (`60/60` conservative `VERIFY` non-healthy outputs) vs. `0/60` for leaf-only OOD+RAPS.

---

## 4. Prior-Art Risks, Speculative Aspects & Legal Review Checklist

### Key Prior-Art & Patentability Risks (Do Not Ignore)
1. **Non-Obviousness / Inventive Step Risk (35 U.S.C. § 103 / EPO Art. 56):** An examiner may argue that combining RAPS (2021), Mahalanobis OOD (2018), Energy OOD (2020), and Dempster-Shafer belief sets is a straightforward assembly of known uncertainty quantification blocks unless the claim focuses tightly on the **physical asymmetric causal invariance** (sub-pixel single-leaf vs. 10m canopy stress non-cancellation + cross-scale OOD gating + domain-specific focal taxonomy collapse).
2. **Software / Abstract Idea Subject-Matter Eligibility (35 U.S.C. § 101 / India § 3(k)):** Pure classification or belief-mass equations risk rejection as abstract mathematical methods unless tied closely to technical remote-sensing signal ingestion (Sentinel-2 SCL/pixel reflectance), physical GPS uncertainty footprints, and concrete technical effects (preventing false field dispatches / eliminating sensor-scale corruption).
3. **Unproven Real-World Field Claims:** No geo-registered, multi-date paired dataset linking *actual* farmer leaf photos, *real* Sentinel-2 overpasses, and agronomist root/soil assays exists in the repository; the causal conflict scenarios (`55/60`) used synthetic stressed satellite parameters paired with real `MH-SoyaHealthVision` Healthy leaf photos, and UAV photos came from an independent folder without ground truth disease labels. Additionally, date-grouped test shift raised ID Mahalanobis+Energy FPR from nominal `5.0%` on validation to `11.35%` on test.

### Questions & Artifacts to Prepare for a Patent Attorney
1. Focus claim drafting on the **closed-loop cyber-physical gating pipeline** rather than the generic OOD or RAPS equations alone: specifically tying (a) multi-scale reflectance footprints (10 m satellite voxel vs. ~0.01 m² leaf view) and GPS uncertainty to (b) embedding-space cross-scale OOD quarantine to full ignorance $\Theta$, and (c) taxonomy-collapsed conformal focal sets under asymmetric causal conflict rules.
2. Conduct professional keyword + CPC classification searches (`G06V 20/10`, `G06T 7/00`, `G06N 7/01`, `A01B 79/00`) across USPTO, EPO, WIPO, and CNIPA beyond our preliminary Google Patents scan.
3. Collect a small **genuinely paired multi-date Sentinel-2 + GPS leaf inspection field trial** (e.g., 50–100 plots across farms/cameras) to empirically benchmark real-world false-alert reduction and recalibrate OOD conformal p-values under domain shift before filing a non-provisional utility specification.
