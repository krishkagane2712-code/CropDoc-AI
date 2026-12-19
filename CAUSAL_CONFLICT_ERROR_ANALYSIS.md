# Causal Conflict Error Analysis — Diagnosing the 5 Missed Cases (`55/60` vs. `60/60`)

> **Problem Audited:** In the 7-way ablation (`src/evaluation/evaluate_csef_ood.py`), `1_baseline_binary_abstain` preserves **`60/60`** causal conflicts (`Healthy_Soyabean` leaf inside a stressed satellite canopy zone with `mean_stress_score = 0.78`), whereas `7_complete_csef_ood` preserved **`55/60` (`91.7%`)**.

---

## 1. Forensic Inspection of the Exact 5 Missed Cases

Looping across `healthy_indices` (`35` Healthy V2 Test photos, cycled over `j = 0..59`), **`32/35`** Healthy images triggered `causal_conflict_detected = True` (`55/60` slots), while **exactly 3 unique images** (`test_index = 106, 109, 114`) accounted for all **5 missed slots** (`j = 18, 21, 26, 53, 56`):

| Slot `j` | Test Index | File | Calibrated `P(Healthy)` | RAPS Conformal Set ($\alpha=0.10, \hat{q}=0.9019$) | Canonical Focal Set $F_{\text{leaf}}$ | OOD Flagged? ($S_{\text{OOD}}$ vs `1.416`) | Final Decision & Hypothesis |
|---|---|---|---|---|---|---|---|
| `18, 53` | `106` | `Healthy_Soyabean/20230902_120008.jpg` | `0.8034` | `["Healthy_Soyabean", "Caterpillar and Semilooper Pest Attack"]` | `{HEALTHY_CANOPY, PEST_DEFOLIATION}` | `False` (`-0.434`) | `VERIFY`, **`PEST_DEFOLIATION`** |
| `21, 56` | `109` | `Healthy_Soyabean/20230902_120209.jpg` | `0.8180` | `["Healthy_Soyabean", "Caterpillar and Semilooper Pest Attack"]` | `{HEALTHY_CANOPY, PEST_DEFOLIATION}` | `False` (`-0.060`) | `VERIFY`, **`PEST_DEFOLIATION`** |
| `26` | `114` | `Healthy_Soyabean/20230902_120300.jpg` | `0.7738` | `["Healthy_Soyabean", "Caterpillar and Semilooper Pest Attack"]` | `{HEALTHY_CANOPY, PEST_DEFOLIATION}` | `False` (`+0.285`) | `VERIFY`, **`PEST_DEFOLIATION`** |

*Note:* None of the 35 Healthy V2 Test images were rejected as OOD (`max S_OOD = +0.285 < 1.416`). Every miss was caused strictly by RAPS set expansion to size 2!

---

## 2. Mathematical Cause of the Failure

1. With $\alpha = 0.10$, RAPS calibrated threshold $\hat{q} = 0.9019$ and rank penalty $\lambda_{\text{reg}} = 0.05$ (`k_reg = 1`).
2. Because RAPS continues adding classes while `cumulative_mass_before_rank + lam_reg <= q_hat`, any sample whose top-1 probability satisfies $p_{(1)} \le 0.9019 - 0.05 = 0.8519$ **always includes rank 2**.
3. For `test_index = 106, 109, 114`, the calibrated classifier strongly preferred **`Healthy_Soyabean`** (`0.774–0.818`), yet because `0.774–0.818 <= 0.8519`, RAPS admitted runner-up `Caterpillar and Semilooper Pest Attack` (`~0.15–0.19`), yielding `F_leaf = {HEALTHY_CANOPY, PEST_DEFOLIATION}`.
4. Next, Dempster's rule in `fuse_csef_ood()` intersected satellite composite stress (`{FOLIAR_PATHOLOGY, PEST_DEFOLIATION, SYSTEMIC_ABIOTIC_STRESS}`) with `F_leaf = {HEALTHY_CANOPY, PEST_DEFOLIATION}`, forcing mass **exclusively onto `{PEST_DEFOLIATION}`** (`m = 0.208–0.225`) while skipping line 252's check (`leaf_focal_set == frozenset(["HEALTHY_CANOPY"])`)!
5. **Crucial Safety Verification:** Even in those 5 slots, CSEF-OOD emitted `decision_state = "VERIFY"` (not `HEALTHY_CANOPY` and not `STRONG EVIDENCE`)—so no false-healthy cancellation occurred—**but it misattributed the dominant hypothesis to `PEST_DEFOLIATION` instead of flagging `causal_conflict_detected = True` / `SYSTEMIC_ABIOTIC_STRESS`**.

---

## 3. Evaluation of Principled Revisions (Positive & Negative Controls)

Let $\text{stress}_{\text{sat}} \ge 0.45$, leaf is usable, aligned, and not OOD (`not ood_flagged`):

| Candidate Conflict Trigger Condition | Conflict Recall (`60` Healthy + Sat Stress Cases) | False Healthy-Conflict Rate on **`379` Diseased/Pest V2 Test Leaves** | Audit Assessment |
|---|---|---|---|
| **Current (`strict_singleton_only`):** `leaf_focal_set == {"HEALTHY_CANOPY"}` | `55 / 60` (`91.7%`) | `0 / 379` (`0.00%`) | Too restrictive when `P(Healthy) ~ 0.80` pulls runner-up pest into RAPS set; misroutes to `PEST_DEFOLIATION`. |
| **Revised (`healthy_top1_and_in_focal`):** `"HEALTHY_CANOPY" in leaf_focal_set` **AND** `leaf.predicted_class == "Healthy_Soyabean"` | **`60 / 60` (`100.0%`)** | **`0 / 379` (`0.00%`)** | **Optimal principled fix:** Fires whenever healthy foliage is *both* conformal-plausible and top-1 calibrated prediction; preserves 0% false conflicts on diseased/pest leaves. |
| **Naive Loose (`healthy_in_focal_any`):** `"HEALTHY_CANOPY" in leaf_focal_set` | `60 / 60` (`100.0%`) | `1 / 379` (`0.26%`) | Unnecessary false conflict when a genuinely diseased leaf happens to include Healthy as a low-ranked conformal member. |

### Expected Effect of Applying `healthy_top1_and_in_focal`
Replacing `leaf_focal_set == frozenset(["HEALTHY_CANOPY"])` with `("HEALTHY_CANOPY" in leaf_focal_set and leaf.predicted_class == "Healthy_Soyabean")` in `src/fusion/focal_sets.py` restores **`60/60` (`100.0%`)** causal conflict preservation while maintaining **`0/379` (`0.00%`)** false healthy-leaf conflicts on diseased imagery and **`0/200`** false conflicts on OOD UAV imagery (protected upstream by `not ood_flagged`). *(Per Phase 10 non-modification rules, existing code was left unchanged until review approval.)*
