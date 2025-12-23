# Peircean Evidence‑Weighted RMST Estimator  
### A Model‑Free, Assumption‑Free, Empirical Survival Method Inspired by C. S. Peirce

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

We compute a