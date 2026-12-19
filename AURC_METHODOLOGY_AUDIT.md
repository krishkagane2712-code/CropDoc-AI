# AURC Methodology & Comparative Risk-Coverage Audit

> **Key Paradox Explained:** Complete CSEF-OOD (`7_complete_csef_ood`) improves selective Risk-Coverage `AURC` by **`22.8%`** (`0.0767 → 0.0592`), yet **error among answered samples increases** slightly from `0.1003` (`10.03%`) to `0.1144` (`11.44%`). This audit verifies the exact math and protocol fairness behind both numbers.

---

## 1. Exact Mathematical Definition in `src/evaluation/evaluate_csef_ood.py`

Lines 365–370 & 487–492 of `src/evaluation/evaluate_csef_ood.py` define **full-population selective Risk-Coverage** (matching Geifman & El-Yaniv selective classification with abstention penalty, applied identically across all 7 variants on $N = 414$ V2 Test ID cases):

1. Sort all $N = 414$ samples in descending order of confidence $c_i$ (`c_val` if answered, **`0.0` if abstained**):
   $$\pi = \text{argsort}(-c, \text{kind}=\text{"stable"}).$$
2. Define per-sample loss $e_i \in \{0, 1\}$:
   $$e_i = \begin{cases} 0 & \text{if answered (`not abstained`) AND } \hat{h}_i = h_i^{\text{true}} \\ 1 & \text{if wrong OR abstained (`ans == False`).} \end{cases}$$
3. Cumulative coverage and cumulative risk at prefix $k \in \{1, \dots, N\}$:
   $$\text{cov}(k) = \frac{k}{N}, \qquad R(k) = \frac{1}{k}\sum_{j=1}^{k} e_{\pi(j)}, \qquad \text{AURC} = \int_{1/N}^{1} R(\text{cov})\, d\text{cov} \approx \text{trapezoid}(R, \text{cov}).$$

### Protocol Fairness Check Across Variants
Our audit tested three subtle potential biases in `evaluate_csef_ood.py`:
1. **Random Tie-Breaking on `conf = 0.0` Abstentions:** Averaging 50 random permutations over abstained tail ties gave identical results to 4 decimals (`0.0767` Baseline, `0.0592` Complete CSEF-OOD).
2. **Ranking Score Difference (`Subjective Logic` vs. `BetP`):** Because `1_baseline_binary_abstain` ranked answered predictions using `fuse_evidence` projected probability whereas `7_complete_csef_ood` used `fuse_csef_ood` pignistic `BetP`, we re-ran **both** methods using **identical external ranking scalars** (`max_p` and `1 - H(p)`):

| Metric (`N = 414` V2 Test ID Cases) | `1_baseline_binary_abstain` | `7_complete_csef_ood` | Delta / Direction |
|---|---:|---:|---|
| **Coverage** (`answered / 414`) | `0.7464` (`309 / 414`) | **`0.8865`** (`367 / 414`) | **+14.01 pts** (`+58` answered) |
| **Correct Answered** | `278` | **`325`** | **`+47` more true answers** |
| **Wrong Answered** | `31` | `42` | `+11` errors on rescued hard cases |
| **Error on Answered Subset** (`wrong / answered`) | **`0.1003`** (`10.03%`) | `0.1144` (`11.44%`) | `+1.41 pts` (harder marginals added) |
| **Abstained Total** | `105` | **`47`** | `-58` abstentions |
| ↳ *Abstained where Top-1 Family Was Actually Correct* | **`80 / 105`** (`76.2%`) | `37 / 47` | **`43` correct predictions recovered!** |
| **Full-Population Error Rate (including abstentions)** | `0.3285` (`136 / 414`) | **`0.2150`** (`89 / 414`) | **`-11.35 pts` lower full error** |
| **Reported Full-Pop AURC** (`conf_dec`) | `0.0767` | **`0.0592`** | **`-22.8%`** (better overall risk-coverage) |
| **Fair Shared-Ranking AURC (`max_p`)** | `0.0908` | **`0.0753`** | **`-17.1%`** (still clearly better) |
| **Fair Shared-Ranking AURC (`1 - norm_entropy`)** | `0.0927` | **`0.0807`** | **`-12.9%`** (still clearly better) |
| **Answered-Only Conditional AURC** *(ignores abstained cases!)* | **`0.0262`** | `0.0454` | Baseline appears lower *only* when abstentions are ignored! |

---

## 2. Operating-Point Risk-Coverage Curve Comparison (`N = 414`)

| Target Coverage Slice `top_frac` | Baseline Full-Pop Risk | CSEF-OOD Full-Pop Risk | What Is Happening on the Curve? |
|---|---:|---:|---|
| `0.20` (Top 20% highest conf) | `0.0120` | **`0.0120`** | Identical ultra-clean high-confidence core |
| `0.40` | **`0.0181`** | **`0.0120`** | Both variants near ~1–2% error |
| `0.60` | **`0.0444`** | `0.0806` | **Audit Finding:** `BetP` over-ranks multi-class collapses ahead of easier baseline predictions! |
| `0.7464` (Baseline max coverage) | **`0.1003`** | `0.1100` | Baseline operating endpoint |
| **`0.8865`** (CSEF-OOD max coverage) | **`0.2425`** *(abstain penalty)* | **`0.1144`** | **Baseline stalls at 74.6% & incurs tail penalty; CSEF-OOD resolves 81% of rescued cases cleanly!** |
| `1.00` (Full 414 population) | `0.3285` | **`0.2150`** | Complete 11.35-pt total error reduction |

---

## 3. Why AURC Improves While Answered Error Increases (Summary)

1. **Conditioning Bias on Answered-Only Error (`10.03%` vs. `11.44%`):** Baseline's `10.03%` error is computed over only the **easiest 74.64%** of leaves. It discarded **`105`** borderline images (`80` of which had correct top-1 canonical families like *Rust* vs. *Septoria* $\rightarrow$ `FOLIAR_PATHOLOGY`!).
2. **Marginal Recovery Quality:** When CSEF-OOD answers `+58` more samples via canonical focal collapse (`47` correct, `11` wrong $\rightarrow$ **`81.0%` marginal accuracy** on recovered samples), mixing `81.0%`-accurate harder samples with the `89.97%` easiest core mathematically increases the answered-subset error slightly (`+1.41 pts`), even though **total full-population error drops from `32.85%` to `21.50%`** and **shared-ranking AURC improves under every metric (`0.0908 → 0.0753`, `0.0767 → 0.0592`)**.
3. **Important Algorithmic Weakness Exposed by the Curve (`0.60` slice):** Between coverage `0.40` and `0.746`, `BetP` (`confidence_in_decision`) gives `0.0806` risk at `60%` coverage vs. `0.0444` for Subjective Logic—showing that **`BetP` after canonical collapse slightly over-estimates certainty for multi-class foliar guesses compared to top-1 entropy**.
