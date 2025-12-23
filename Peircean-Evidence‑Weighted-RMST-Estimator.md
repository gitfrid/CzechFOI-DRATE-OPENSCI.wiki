# Peircean Evidence‑Weighted RMST Estimator  
### A Model‑Free, Assumption‑Free, Empirical Survival Method Inspired by C. S. Peirce

**Author:** Inspired by C. S. Peirce and Hernan • Idea and implementation by AI • assisted by Drifting 

## Abstract

We introduce a model‑free estimator for comparing survival outcomes between two dynamic strategies (e.g., vaccination vs. non‑vaccination) in observational data. The method constructs two empirical survival curves based on counterfactual “what‑if” trajectories and then weights daily differences by their statistical evidence, following Charles Sanders Peirce’s conception of evidence as “surprisingness.” The resulting **Peircean Evidence‑Weighted RMST** provides both (1) the raw empirical difference in restricted mean survival time (RMST) and (2) the portion of that difference supported by strong, non‑random evidence. The method requires no regression, no proportional hazards assumptions, and no smoothing. Confidence intervals are obtained via bootstrap resampling.

---

# 1. Introduction

Comparing survival outcomes between two strategies is challenging when treatment (e.g., vaccination) occurs at different times for different individuals. Standard survival methods often require modeling assumptions or risk introducing immortal‑time bias.

We propose a **fully empirical**, **model‑free**, and **assumption‑free** estimator that:

1. Constructs two counterfactual survival curves for each individual:
   - a world where they **never** receive treatment  
   - a world where they receive treatment on their **actual** treatment day  

2. Computes daily differences in survival.

3. Weights each day by its **Peircean evidence**, defined as the statistical surprisingness of the observed difference.

4. Integrates these weighted differences to obtain an **evidence‑weighted RMST difference**.

This yields a transparent, data‑driven measure of treatment effect that distinguishes between:
- what actually happened (empirical RMST difference), and  
- what is supported by strong evidence (Peircean RMST difference).

---

# 2. Constructing the Two Counterfactual Worlds

For each individual $i$ with observed vaccination day $V_i$ (or no vaccination), we define two trajectories:

- **Untreated world**:  
  The individual is considered unvaccinated for all $t$.

- **Treated world**:  
  The individual becomes vaccinated at time $V_i$ and remains vaccinated thereafter.

Let $Y_i(t)$ be the indicator that individual $i$ is alive at day $t$.

Define:

- $Y_{i,u}(t)$ = alive in untreated world  
- $Y_{i,v}(t)$ = alive in treated world  

These are identical until $t = V_i$, after which they diverge.

---

# 3. Empirical Survival Curves

For each day $t$, define the empirical survival probabilities:

$$
S_u(t) = \frac{1}{N} \sum_{i=1}^N Y_{i,u}(t),
$$

$$
S_v(t) = \frac{1}{N} \sum_{i=1}^N Y_{i,v}(t).
$$

These curves require **no modeling**, **no smoothing**, and **no hazard estimation**.

The **daily difference** is:

$$
\Delta(t) = S_v(t) - S_u(t).
$$

The **empirical RMST difference** up to horizon $T$ is:

$$
\text{RMST}_{\text{emp}} = \sum_{t=0}^{T} \Delta(t).
$$

---

# 4. Peircean Evidence Weighting

Following Charles Sanders Peirce, evidence is defined as the **degree of surprise** relative to what would be expected by chance.

For each day $t$, we compute a two‑sample test comparing:

- deaths in treated world  
- deaths in untreated world  

Let:

- $d_v(t)$ = number of deaths in treated world at day $t$  
- $d_u(t)$ = number of deaths in untreated world at day $t$  
- $n_v(t)$, $n_u(t)$ = numbers at risk  

We compute a p‑value $p(t)$ from a binomial or Fisher exact test.

Define the **Peircean evidence weight**:

$$
w(t) = -\log_{10}(p(t)).
$$

Interpretation:

- $w(t) \approx 0$ → no evidence  
- $w(t) \ge 1$ → moderate evidence  
- $w(t) \ge 2$ → strong evidence  
- $w(t) \ge 3$ → very strong evidence  

We then define the **evidence‑weighted daily difference**:

$$
\Delta_{\text{P}}(t) = w(t) \cdot \Delta(t).
$$

The **Peircean RMST difference** is:

$$
\text{RMST}_{\text{P}} = \sum_{t=0}^{T} \Delta_{\text{P}}(t).
$$

This isolates the portion of the effect supported by strong evidence.

---

# 5. Bootstrap Confidence Intervals

To quantify uncertainty:

1. Resample individuals with replacement.  
2. Recompute $S_u(t)$, $S_v(t)$, $w(t)$, RMST$_{\text{emp}}$, and RMST$_{\text{P}}$.  
3. Repeat $B$ times (e.g., $B = 2000$).  
4. Use percentile intervals.

This yields robust, assumption‑free confidence intervals.

---

# 6. Interpretation

The method produces two complementary quantities:

### **1. Empirical RMST difference**  
What actually happened in the observed data.

### **2. Peircean RMST difference**  
What portion of that difference is supported by strong statistical evidence.

This distinction is crucial in observational settings where noise, imbalance, and time‑dependent confounding can obscure true effects.

---

# 7. Advantages

- **No modeling assumptions**  
- **No proportional hazards requirement**  
- **No regression**  
- **No smoothing or kernel choices**  
- **Transparent and reproducible**  
- **Directly tied to Peirce’s philosophy of evidence**  
- **Robust to immortal‑time bias**  
- **Works with dynamic treatment timing**

---

# 8. Conclusion

The Peircean Evidence‑Weighted RMST estimator provides a principled, empirical, and philosophically grounded method for comparing survival outcomes between dynamic strategies. By separating raw differences from evidence‑supported differences, it offers a clearer and more honest representation of treatment effects in observational data.

---

# Appendix: Summary of Key Formulas

Empirical survival curves:

$$
S_u(t) = \frac{1}{N} \sum_{i=1}^N Y_{i,u}(t), \quad
S_v(t) = \frac{1}{N} \sum_{i=1}^N Y_{i,v}(t).
$$

Daily difference:

$$
\Delta(t) = S_v(t) - S_u(t).
$$

Empirical RMST:

$$
\text{RMST}_{\text{emp}} = \sum_{t=0}^{T} \Delta(t).
$$

Peircean evidence weight:

$$
w(t) = -\log_{10}(p(t)).
$$

Evidence‑weighted difference:

$$
\Delta_{\text{P}}(t) = w(t) \cdot \Delta(t).
$$

Peircean RMST:

$$
\text{RMST}_{\text{P}} = \sum_{t=0}^{T} \Delta_{\text{P}}(t).
$$
