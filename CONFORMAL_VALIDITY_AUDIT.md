# Conformal Validity & Taxonomy Mapping Audit

> **Scope Audited:** Split-conformal `RAPSConformalPredictor` (`src/leaf/conformal.py`) calibrated on `MH-SoyaHealthVision` V2 Validation (`n = 423`, 11 dates) and evaluated on V2 Held-Out Test (`n = 414`, 9 dates), followed by `map_conformal_classes_to_focal_set()` (`src/fusion/focal_sets.py`).

---

## 1. Finite-Sample Calibration Size & Expected Coverage Spread

Under exact exchangeability between calibration ($n_{\text{cal}} = 423$) and test ($n_{\text{test}} = 414$) samples, split conformal prediction guarantees marginal coverage $\mathbb{P}(Y_{n+1} \in C(X_{n+1})) \in \left[1 - \alpha, \; 1 - \alpha + \frac{1}{n_{\text{cal}}+1}\right)$ over the joint draw, while for a single fixed finite calibration + test realization the Binomial + Beta uncertainty standard deviation is:
$$\sigma_{\text{split}} \approx \sqrt{\frac{\alpha(1-\alpha)}{n_{\text{cal}}} + \frac{\alpha(1-\alpha)}{n_{\text{test}}}} = \sqrt{\frac{0.09}{423} + \frac{0.09}{414}} \approx \mathbf{0.0207} \quad (\text{at } \alpha = 0.10).$$
Observed V2 test coverage matches or exceeds nominal targets:
- $\alpha = 0.10$ (`q_hat = 0.9019`): **`0.9227`** (`95% Wilson CI [0.8929, 0.9447]`, `avg_set_size = 2.111`)
- $\alpha = 0.15$ (`q_hat = 0.7536`): **`0.8502`** (`95% Wilson CI [0.8127, 0.8814]`, `avg_set_size = 1.587`)

---

## 2. Empirical Evidence of Date-Level Non-Exchangeability

Because CropDoc's V2 manifest splits by collection date (`leaf_split_date_grouped_v2.json`), **exchangeability does NOT strictly hold at the date-cluster level**. Grouping V2 test conformal coverage by date ($\alpha = 0.10$) demonstrates non-uniform coverage across dates:

| Test Date | $n$ | Classes Present | Empirical Coverage | Avg Set Size |
|---|---:|---|---:|---:|
| `20230902` | 35 | `Healthy_Soyabean` (only `2023` camera) | **`1.0000`** | `1.086` |
| `20240823` | 6 | `Caterpillar`, `Mosaic` | `1.0000` | `2.000` |
| `20240902` | 67 | 4 classes | `0.9701` | `2.418` |
| `20240905` | 24 | 3 classes | `0.9583` | `2.042` |
| **`20240906`** | 45 | 3 classes | **`0.8444`** *(below 0.90)* | `2.156` |
| `20240910` | 25 | 3 classes | `1.0000` | `1.720` |
| `20240915` | 1 | `Mosaic` | `1.0000` | `4.000` |
| `20240926` | 64 | 5 classes | `0.9219` | `2.234` |
| **`20240927`** | 147 | 5 classes | **`0.8844`** *(slightly below 0.90)* | `2.218` |

**Audit Claim Boundary:** Marginal coverage (`0.9227`) holds on average across V2 Test, **but distribution-free coverage CANNOT be claimed for unseen individual farm visits, unseen smartphones, or future seasons** without weighted/adaptive conformal recalibration.

---

## 3. Class-Wise Coverage Disparity & Mondrian Evaluation

Because standard split conformal guarantees **marginal** rather than **class-conditional** coverage, rare or visually overlapping classes fall below $1 - \alpha$:

| Class | Val $n_{\text{cal}}$ | Marginal RAPS Test $n$ | Marginal Coverage ($\alpha=0.10$) | Marginal Avg Size | Mondrian $\hat{q}_c$ Test Coverage | Mondrian Avg Size |
|---|---:|---:|---:|---:|---:|---:|
| `Caterpillar and Semilooper Pest Attack` | 86 | 88 | `0.9659` | `1.739` | `1.0000` (`q=1.012`) | `3.409` |
| `Healthy_Soyabean` | 34 | 35 | `1.0000` | `1.086` | `1.0000` (`q=0.000`) | `3.486` |
| `Soyabean_Frog_Leaf_Eye` | 30 | 23 | **`0.7826`** | `2.348` | `1.0000` (`q=1.111`) | `3.261` |
| `Soyabean_Mosaic` | 107 | 103 | `0.8738` | `2.330` | **`0.7767`** (`q=0.684`) | **`4.107`** |
| `Soyabean_Rust` | 124 | 127 | `0.9528` | `2.244` | `0.8976` (`q=0.812`) | `3.819` |
| `Soyabean_Spectoria_Brown_Spot` | 42 | 38 | `0.8684` | `2.737` | `1.0000` (`q=1.105`) | `3.789` |

**Why Naive Mondrian Class-Conditional RAPS Failed Here:**
Fitting separate per-class quantiles $\hat{q}_c$ on tiny calibration groups ($n_{\text{cal}} = 30\text{–}42$ for Frog-eye, Healthy, Septoria vs. `107–124` for Mosaic/Rust) caused extreme quantile variance: $\hat{q}_{\text{Frog-eye}} = 1.1112$ forced `3.26–4.11` average classes per prediction set (almost uninformative!), while `Soyabean_Mosaic` dropped from **`87.38%` down to `77.67%`** under date-grouped test shift (`q=0.6839`). Keeping marginal RAPS while transparently reporting class-wise shortfalls (`78.26%` on `Frog_Leaf_Eye`) is far more defensible.

---

## 4. Mathematical Validity of Canonical Taxonomy Mapping

Let $\tau: \mathcal{Y} \rightarrow \Theta$ map the 6 species/disease classes onto the canonical causal hypotheses via `map_conformal_classes_to_focal_set(C(x))`:
$$\tau(C(x)) = \{ \tau(y) : y \in C(x) \}.$$
**Theorem (Monotonicity Under Coarse Epistemic Collapse):**
For *every* sample $x$ and true label $y \in \mathcal{Y}$:
$$y \in C(x) \implies \tau(y) \in \tau(C(x)).$$
Therefore, the canonical focal-set coverage **strictly lower-bounded by** the raw conformal coverage:
$$\mathbb{P}\big(\tau(Y) \in F_{\text{leaf}}(X)\big) \ge \mathbb{P}\big(Y \in C(X)\big) \ge 1 - \alpha \quad \text{(under exchangeability)}.$$
This explains why empirical canonical hypothesis coverage reaches **`0.9855`** at $\alpha = 0.10$ (`0.9565` at $\alpha = 0.15$) while raising singleton rates from `0.3188` to **`0.4928`**: merging visually confusable leaf fungal classes (`Rust`, `Frog_Leaf_Eye`, `Septoria`, `Mosaic`) into `{FOLIAR_PATHOLOGY}` preserves coverage validity mathematically without inflating error, while cleanly leaving cross-family confusion (`FOLIAR_PATHOLOGY` vs. `PEST_DEFOLIATION`) uncollapsed.

**Important Caveat:** While $\tau$ preserves $\tau(Y) \in F_{\text{leaf}}(X)$ **membership coverage**, the downstream Dempster-Shafer belief mass `m(F_leaf)` and pignistic probability `BetP` are heuristic weighted evidence masses (combining quality, alignment $\gamma_{\text{total}}$, OOD factor, and cumulative conformal probability)—**not** calibrated conformal probabilities themselves.
