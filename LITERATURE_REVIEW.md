# CropDoc AI 2.0 — Academic & Patent Literature Review

**Methodology:** Every publication, DOI/arXiv identifier, dataset, metric, and patent listed below was verified against source records and current project files during this review. Where a reference's exact empirical metric was not present in verified abstracts/sources, no number is fabricated.

---

## 1. Existing CropDoc AI Repository Baseline (Phase 1 Summary)

Before reviewing external literature, inspection of the actual repository confirms that CropDoc AI 2.0 currently implements:
- **Satellite Acquisition & Screening (`src/satellite/`):** Live Sentinel-2 L2A STAC COG windowed reads via Element84 Earth Search (`cog_reader.py`), SCL cloud/shadow/water masking keeping masked pixels as `NaN` (`indices.py`), `NDVI`/`NDRE`/`NDWI`/`FVC`, seasonal Median/MAD anomaly detection (`anomaly.py`), and labeled offline demo fallback (`client.py`). *Note: Google Earth Engine is documented as optional in `.env.example`, not active in runtime code.*
- **Sub-Field Zoning (`src/zones/zoning.py`):** UTM grid zoning scored via weighted severity, persistence, deterioration, area impact, and `EVSI` (`HIGH`, `MEDIUM`, `LOW`, `UNOBSERVABLE`).
- **Leaf Classification (`src/leaf/`, `models/leaf_disease/`):** Image quality validation (`quality.py`), temperature-scaled `ResNet-18` (`T=1.1788`) trained on deduplicated V2 date-grouped `MH-SoyaHealthVision` Leaf data (`0.6836` test accuracy, `0.6758` macro-F1, `0.0372` ECE), 4-view TTA uncertainty, top-1 scalar abstention (`conf < 0.52`), and Layer-4 Grad-CAM (`gradcam.py`). *Note: `Soyabean_UAV-Based_Image_Dataset` (`2,842` 4K images) in `data/raw/MH-SoyaHealthVision/` is currently unused.*
- **Alignment & Fusion (`src/alignment/`, `src/fusion/`):** Legacy threshold gate (`spatial_temporal_gate.py`), 6-check continuous gate (`continuous_gate.py`), V-EAP empirical semivariogram + GPS-covariance quadrature + Kriging $N_{\text{eff}}$ multi-photo pooling (`variogram.py`), and 4-hypothesis Subjective Logic / Dempster-Shafer fusion with a threshold-based causal conflict alert (`evidential.py`).
- **Weather, Temporal, Memory & UI (`src/weather/`, `src/temporal/`, `src/database/`, `src/api/`, `src/dashboard/`):** Open-Meteo daily archive + soybean GDD (`10°C–30°C`), 5-state temporal tracking, SQLite 8-table field memory, FastAPI backend, and Leaflet/Plotly dashboard.

---

## 2. Leaf Disease Datasets, Domain Shift & Cross-Scale Vision

### Paper 1 — PlantVillage Benchmark (Foundational)
- **Title:** *Using Deep Learning for Image-Based Plant Disease Detection*
- **Authors:** Sharada P. Mohanty, David P. Hughes, Marcel Salathé
- **Year / Venue:** 2016, *Frontiers in Plant Science* (`arXiv:1604.03169`)
- **DOI / URL:** `10.48550/arXiv.1604.03169` | https://arxiv.org/abs/1604.03169
- **Research Problem:** Automated visual classification of crop species and foliar diseases from leaf photographs.
- **Methodology & Models:** Fine-tuned AlexNet and GoogLeNet on ~54,306 lab-controlled single-leaf images (38 crop-disease classes).
- **Experimental Results:** Achieved up to 99.35% held-out accuracy on uniform-background laboratory images; accuracy dropped substantially (~31%) when tested on unconstrained web images.
- **Acknowledged Limitations:** Homogeneous backgrounds, controlled lighting, and single-leaf framing do not reflect field reality.
- **Inferred Gaps:** Lab test accuracy masks severe session/background leakage and fails to calibrate epistemic uncertainty under field domain shift.
- **Relevance to CropDoc AI:** Explains why CropDoc must never equate controlled-dataset accuracy with field diagnostic reliability.

### Paper 2 — PlantDoc In-the-Wild Benchmark
- **Title:** *PlantDoc: A Dataset for Visual Plant Disease Detection*
- **Authors:** Davinder Singh, Naman Jain, Pranjali Jain, Pratik Kayal, Sudhakar Kumawat, Nipun Batra
- **Year / Venue:** 2020, *ACM CoDS-COMAD* (`arXiv:1911.10317`)
- **DOI / URL:** `10.1145/3371158.3371196` | https://arxiv.org/abs/1911.10317
- **Research Problem:** Evaluating plant disease classifiers under real-world lighting, clutter, multiple leaves, and varied angles.
- **Methodology & Dataset:** 2,598 internet-scraped field images across 13 plant species and 17 disease classes; benchmarked VGG-16, InceptionV3, MobileNet, and Faster R-CNN.
- **Experimental Results:** Highlighted severe lab-to-field generalization collapse when models trained on PlantVillage are evaluated on wild imagery.
- **Acknowledged Limitations:** Web-scraped labels carry annotation noise and lack geospatial/agronomic metadata.
- **Inferred Gaps:** Lacks paired satellite/weather context and lacks calibrated set-valued or OOD abstention mechanisms.
- **Relevance to CropDoc AI:** Reinforces the need for OOD/scale gating and uncertainty-preserving fusion before trusting leaf CNN outputs.

### Paper 3 — MH-SoyaHealthVision Dataset (Project's Core Dataset)
- **Title:** *MH-SoyaHealthVision: An Indian UAV and Leaf Image Dataset for Integrated Crop Health Assessment*
- **Authors:** Sayali Shinde, Vahida Attar
- **Year / Venue:** 2025, *Data in Brief* (Mendeley Data 2024)
- **DOI / URL:** `10.1016/j.dib.2025.111517` | Mendeley DOI: `10.17632/hkbgh5s3b7.1`
- **Research Problem:** Providing real Indian field soybean imagery across both close-range leaf and aerial UAV perspectives.
- **Dataset & Structure:** `Soyabean_Leaf_Image_Dataset` (6 classes, 2,782 raw images in workspace) and `Soyabean_UAV-Based_Image_Dataset` (4 classes, 2,842 4K `3840×2160` images in workspace).
- **Acknowledged Limitations:** RGB-only modality (lacks hyperspectral, multispectral, or thermal bands).
- **Inferred Gaps (Verified in Repo Audit):** (1) 26 duplicate files carry conflicting class labels across folders (`reports/label_conflicts.json`); (2) only 3/200 sampled leaf images and 0/200 sampled UAV images contain EXIF GPS; (3) no paired ground-to-UAV spatial linking exists.
- **Relevance to CropDoc AI:** Primary dataset for CropDoc's soybean classifier (`ResNet-18`), while the UAV portion remains completely untapped.

### Paper 4 — Cross-Scale Soybean Leaf-to-UAV Contrastive Framework
- **Title:** *A multi-scale supervised contrastive framework for cross-domain soybean disease classification using leaf and UAV imagery*
- **Authors:** Shreeya Smita Mohanty, Vaibhavv Maheshwari, Prakash K. Aithal, Roshan David Jathanna
- **Year / Venue:** 2026, *Scientific Reports*
- **DOI / URL:** `10.1038/s41598-026-56162-9`
- **Research Problem:** Bridging the extreme cross-scale domain shift between close-up soybean leaf photos and overhead UAV canopy images in `MH-SoyaHealthVision`.
- **Methodology & Models:** Evaluated 6 backbones (including MaxViT, ConvNeXt) with CLAHE + Gray-World color constancy and supervised contrastive feature alignment across Leaf + UAV scales (4 shared classes: Healthy, Mosaic, Pest, Rust).
- **Experimental Results:** Leaf-level ensemble reached 87.08% accuracy, but **zero-shot transfer from Leaf to UAV collapsed to ~40% accuracy**; supervised contrastive alignment elevated UAV accuracy to ~98% and increased silhouette separability from 0.19 to 0.59.
- **Acknowledged Limitations:** Semantic asymmetry between single-leaf labels and whole-canopy patch labels; natural illumination and soil/weed clutter; limited to 4 shared classes.
- **Inferred Gaps:** Focuses purely on supervised feature alignment for classification—lacks **cross-scale OOD detection / abstention** when an unseen scale or disease appears, and does not connect to Sentinel-2 satellite anomalies or evidential fusion.
- **Relevance to CropDoc AI:** Directly proves that CropDoc's current close-up leaf classifier cannot safely process overhead/canopy photos without cross-scale adaptation or OOD gating.

---

## 3. Uncertainty Quantification, Conformal Prediction & Evidential Fusion

### Paper 5 — Evidential Deep Learning (EDL)
- **Title:** *Evidential Deep Learning to Quantify Classification Uncertainty*
- **Authors:** Murat Sensoy, Lance A. Kaplan, Melih Kandemir
- **Year / Venue:** 2018, *NeurIPS* (`arXiv:1806.01768`)
- **DOI / URL:** `10.48550/arXiv.1806.01768` | https://arxiv.org/abs/1806.01768
- **Methodology:** Replaces softmax point estimates with Subjective Logic Dirichlet parameters $\alpha = e + 1$ learned from neural logits, giving explicit epistemic uncertainty $u = K / \sum \alpha_k$.
- **Acknowledged / Inferred Limitations:** Standard EDL training losses can struggle on complex fine-grained classes and lack finite-sample coverage guarantees under distribution shift.
- **Relevance to CropDoc AI:** Mathematical foundation of CropDoc's Dirichlet opinion representation in `src/fusion/evidential.py`.

### Paper 6 — Trusted Multi-View Classification (TMC)
- **Title:** *Trusted Multi-View Classification*
- **Authors:** Zongbo Han, Changqing Zhang, Huazhu Fu, Joey Tianyi Zhou
- **Year / Venue:** 2021, *ICLR* (`arXiv:2102.02051`; extended *IEEE TPAMI* 2022)
- **DOI / URL:** `10.48550/arXiv.2102.02051` | https://arxiv.org/abs/2102.02051
- **Methodology:** Computes per-view Dirichlet belief masses and combines views dynamically via Dempster-Shafer combination so noisy views are down-weighted by epistemic uncertainty.
- **Acknowledged / Inferred Limitations:** (1) Pure late fusion lacks cross-view causal/feature interaction; (2) Dempster's normalization rule can behave counterintuitively under severe view conflict; (3) assumes all views are complete; (4) **completely blind to spatial-temporal separation or physical sample correlation**.
- **Relevance to CropDoc AI:** CropDoc extends TMC with V-EAP spatial discounting and causal conflict separation, yet still uses singleton Dempster combination rather than set-valued conformal focal elements.

### Paper 7 — Regularized Adaptive Prediction Sets (RAPS Conformal Prediction)
- **Title:** *Uncertainty Sets for Image Classifiers using Conformal Prediction*
- **Authors:** Anastasios N. Angelopoulos, Stephen Bates, Jitendra Malik, Michael I. Jordan
- **Year / Venue:** 2021, *ICLR Spotlight* (`arXiv:2009.14193`)
- **DOI / URL:** `10.48550/arXiv.2009.14193` | https://arxiv.org/abs/2009.14193
- **Methodology:** Wraps any pretrained classifier (with temperature scaling) to output **prediction sets** $C(x) \subseteq \mathcal{Y}$ guaranteeing $\mathbb{P}(Y \in C(X)) \ge 1 - \alpha$ on exchangeable calibration/test data, reducing set size 5–10× via regularization.
- **Acknowledged Limitations:** Exchangeability assumption breaks under severe covariate/domain shift unless paired with OOD detection or weighted conformal calibration.
- **Relevance to CropDoc AI:** Directly solves CropDoc's brittle binary abstention (`conf < 0.52`): instead of discarding ambiguous leaf predictions (`Rust` vs `Frog-eye`), RAPS outputs `{Rust, Frog-eye}`, preserving `FOLIAR_PATHOLOGY` belief mass!

### Paper 8 — Evidential Uncertainty Sets via Conformal Prediction
- **Title:** *Evidential Uncertainty Sets in Deep Classifiers Using Conformal Prediction*
- **Authors:** Hamed Karimi, Reza Samavi
- **Year / Venue:** 2024, *arXiv preprint* (`arXiv:2406.10787`)
- **DOI / URL:** `10.48550/arXiv.2406.10787` | https://arxiv.org/abs/2406.10787
- **Methodology:** Bridges Evidential Deep Learning and Conformal Prediction to construct adaptive prediction sets with statistical coverage guarantees from Dirichlet evidence.
- **Inferred Gaps:** Applied strictly to single-view image classification; does not integrate spatial-temporal satellite evidence or Dempster-Shafer multi-modal focal set fusion.

### Paper 9 — Calibrated Selective Classification & Epistemic Deep Learning
- **Titles:** *Calibrated Selective Classification* (Adam Fisch, Tommi Jaakkola, Regina Barzilay, 2022, `arXiv:2208.12084`); *Epistemic Deep Learning: Enabling Machine Learning Models to Know When They Do Not Know* (Shireen Kudukkil Manchingal, 2025, `arXiv:2510.22261`, Random-Set Neural Networks).
- **Relevance & Gaps:** Formalize selective risk-coverage evaluation (`AURC`) and belief-set representations for crop abstention, but remain unimodal and lack spatial-temporal multimodal gating.

---

## 4. Sentinel-2 Remote Sensing, Pixel Purity & Multimodal Satellite-Ground Fusion

### Paper 10 — EU JRC Pixel Purity Limits
- **Title:** *Assessing Spatial Limits of Sentinel-2 Data on Arable Crops in the Context of Checks by Monitoring*
- **Authors:** Blanka Vajsová, Dominique Fasbender, Csaba Wirnhardt, Slavko Lemajic, Wim Devos
- **Year / Venue:** 2020, *Remote Sensing*, 12(14), 2195
- **DOI / URL:** `10.3390/rs12142195` | https://doi.org/10.3390/rs12142195
- **Methodology & Results:** Benchmarked 10m Sentinel-2 against 3m PlanetScope across 867 arable fields under 0.5 ha; found ~10% failed reliability and proposed geometric rules ($\ge 8$ pure interior pixels and $<60\%$ loss after 5 m inward erosion).
- **Acknowledged / Inferred Limitations:** Geometric erosion causes near-100% rejection on small localized sub-field hotspots (e.g., 20×20 m zones); targets subsidy compliance rather than sub-field pathology fusion.

### Paper 11 — Sentinel-2 Crop Stress & Moisture Separation
- **Titles:** *Detection and Analysis of Crop Stresses in Precision Agriculture Using Sentinel-2 Images* (Gausiya Yasmeen, Tasneem Ahmed, 2024, *IEEE InGARSS*, DOI: `10.1109/InGARSS61818.2024.10984001`); *Moisture Stress Detection in Soybean Crops Using Sentinel-2 Time-Series NDVI and Machine Learning Techniques* (Rahul B. Mannade, 2021, *IJISAE*).
- **Methodology & Findings:** Combine NDVI, Red-Edge (NDRE), and SWIR-based NDWI to separate water/moisture limitation from structural canopy vigor loss.
- **Inferred Gaps:** Static calendar thresholds or single-modality classifiers still struggle to disambiguate root/abiotic stress from foliar fungal infection without co-located ground pathology evidence.

### Paper 12 — Space2Ground 2.0 & CropSight-US (Multimodal Satellite + Street Imagery)
- **Titles:** *Space2Ground 2.0: A Multi-Source Dataset and Framework for Agricultural Monitoring through Fusion of Street-Level and Satellite Imagery* (Iason Tsardanidis et al., 2026, `arXiv:2607.28247`, DOI: `10.48550/arXiv.2607.28247`); *CropSight-US: an object-based crop type ground truth dataset using street view and Sentinel-2 satellite imagery across the contiguous United States, 2013–2023* (Zhijie Zhou, Yin Liu, Chunyuan Diao, 2026, *ESSD*, DOI: `10.5194/essd-18-3069-2026`).
- **Methodology & Results:** Fuse Sentinel-1/2 time series with geotagged street-level imagery via viewpoint ray-casting and late fusion (`~84%` crop-type accuracy, +5 pts over satellite-only) or sample uncertainty scores.
- **Acknowledged / Inferred Limitations:** Restricted to **static crop-type identification**; GPS/compass drift misprojects photos onto neighboring parcels; **no temporal/GDD decay, no pathology classification, no causal conflict decomposition, and no multi-photo redundancy discounting**.

---

## 5. Relevant Patent Literature (Google Patents / USPTO / CNIPA)

| Patent ID | Focus | Overlap with CropDoc AI | Key Distinction / Unaddressed Gap |
|---|---|---|---|
| **US 12,470,672 B2** (2025) | Coupling near-surface photos with satellite imagery where footprints & dates overlap to train upscaled plant condition/disease models | Footprint + temporal overlap pairing | Overlap is a **training-time pairing rule**, not an inference-time evidential abstention, set-valued conformal fusion, or causal conflict engine. |
| **US 11,663,753** (2023) | EOSDA cloud masking & clustering multi-year vegetation indices into productivity zones | Satellite zone mapping | Standard zoning; no ground-photo alignment or multimodal fusion. |
| **US 11,688,069** (2023) | Farmers Edge sequential satellite delta alerting scaled by acreage | Temporal change alerting | Single-modality satellite alerting; no phenological GDD baseline or ground alignment. |
| **US 9,115,368 B2** | Spatial autocorrelation & spherical/anisotropic semivariograms for field-trial plant traits | Semivariogram covariance | Used for single-modality breeding plot adjustment, not multimodal satellite-leaf evidence weighting or Dempster-Shafer fusion. |
| **US 2023/0032688 A1** & **CN 117036968 A** | Spatial autocorrelation-guided soil/crop sampling & remote-sensing cluster evaluation | Spatial sampling optimization | Does not integrate calibrated CNN prediction sets, OOD gating, or Dirichlet/Dempster-Shafer conflict resolution. |
