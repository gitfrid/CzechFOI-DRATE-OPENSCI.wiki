# Methodological Framework: Bias-Necessity via Biology-only Falsification

## 1. Scientific Aim

This analysis does **not** estimate the causal effect of vaccination on mortality.

Instead, it addresses a logically prior question:

> Are the observed mortality patterns compatible with any biologically plausible process in which vaccination affects mortality **only after** exposure?

If not, **selection or another non-biological bias must exist**, regardless of effect size.

This is a **model falsification problem**, not an estimation problem.

## 2. Why This Is Possible with Limited Covariates

Although only age and sex are observed, the data contain strong temporal information:

- exact vaccination and death dates  
- full population coverage  
- pre-exposure mortality  
- time-varying vaccination uptake  

Temporal structure allows falsification of entire causal models without heavy covariate adjustment.

## 3. Biology-Only Null Hypothesis

Under a biology-only data-generating process:

- vaccination cannot affect mortality before it occurs  
- future vaccination is independent of past death, given age and sex  

Systematic pre-vaccination mortality differences violate this hypothesis.

## 4. Relation to Target Trial Logic (Hernán & Robins)

A target trial would randomize vaccination at time *t* and follow individuals forward.

This analysis does **not** emulate that trial to estimate an effect.  
Instead, it tests whether the **exchangeability required for such a trial** is empirically plausible.

If pre-vaccination mortality differs by future vaccination status, no target trial emulation can recover a causal effect without unverifiable assumptions.

## 5. Negative Control Reasoning

Two biologically guaranteed negative controls are used:

- mortality **before** vaccination  
- **placebo vaccination dates** with no biological effect  

Any association in these controls falsifies biology-only explanations.

## 6. Causal Graphs

### 6.1 Biology-Only Model

```mermaid
graph TD
    Frailty --> Vaccination
    Age --> Vaccination
    Sex --> Vaccination
    Age --> Death
    Sex --> Death
    Vaccination --> Death
    Frailty --> Death
```

## 7. Empirical Tests Implemented

The pipeline implements three independent falsification tests, each exploiting temporal directionality and negative controls to probe the biology-only null hypothesis.

### 7.1 Pre-Vaccination Mortality (Temporal Falsification)

**Objective:**  
Test whether mortality in a fixed window **before** vaccination differs systematically across groups defined by **future** vaccination timing (quantiles of eventual vaccination date).

**Implementation details:**
- Window: typically 30 days before the median vaccination date of each quantile
- Stratified by broad age groups (conditioning coarsely on $X = (\text{age}, \text{sex})$)
- Comparator: either all individuals alive at the quantile date, or restricted to eventual vaccinators (configurable)
- Plots: separate figures per age group showing mortality rate vs. vaccination time quantile

**Logical implication:**  
Under biology-only, vaccination cannot influence mortality backward in time.  
Any systematic gradient (especially lower pre-vaccination mortality among earlier or more frequent vaccinators) falsifies the null hypothesis:

$$
D(t < V) \perp\!\!\!\perp V \mid X
$$

With population-scale data, even small systematic differences are highly detectable.

### 7.2 Lagged Restricted Mean Survival Time (RMST)

**Objective:**  
Compute Restricted Mean Survival Time (RMST) as a function of relative time since vaccination, including **negative lags**, to test temporal asymmetry.

**Implementation details:**
- **RMSTₜ** = expected survival time over the next **τ** days (default τ = 30 days)
- Computed conditional on survival to the calendar day corresponding to each relative lag
- Uses Kaplan–Meier estimator + influence-function variance (with heavy-censoring suppression when prop censored > 50%)
- Includes lags from −30 to +60 days (configurable)
- Negative lags serve as a **negative control**: any deviation from zero effect is biologically impossible

**Logical implication:**  
Biology-only models require:

$$
\text{RMST difference}(\text{lag} < 0) = 0
$$

Symmetry around lag = 0, or non-zero effects at negative lags, directly falsifies the null.

### 7.3 Placebo Vaccination Process (Selection Sufficiency Test)

**Objective:**  
Determine whether selection on latent health alone is sufficient to reproduce the observed RMST patterns, by simulating a placebo process with **no biological effect**.

**Implementation details:**
- Uptake hazards estimated from real data: daily probability of vaccination given alive, stratified by age group, sex, and calendar day
- Placebo dates assigned only to **never-vaccinated** individuals (to avoid contamination by real biological effects)
- Simulation uses discrete-time hazard model: each day, draw Bernoulli trial with estimated hazard
- Resulting placebo vaccination dates are fed into the **exact same RMST pipeline** as real dates
- Multiple simulations (default 3) → mean placebo curve + uncertainty bands
- Final comparison: real RMST curve vs. placebo RMST curve (including negative lags)

**Logical implication:**  
If the placebo RMST curve closely reproduces the shape, magnitude, and age pattern of the real curve (especially including negative-lag effects), then **selection on latent health alone** is sufficient to explain the observed patterns — no biological effect is required.

**Caveat:**  
Placebo is restricted to never-vaccinated to preserve purity → latent frailty distribution may differ from the real vaccinated group.  
→ **Success** (placebo ≈ real) is extremely strong evidence for selection sufficiency  
→ **Partial failure** (placebo weaker) leaves ambiguity (selection + biology vs. different U distribution)

Together, these three tests form a **triangulation**:
- Pre-vaccination mortality → proves bias necessity  
- Negative-lag RMST → confirms temporal directionality violation  
- Placebo match → assesses whether selection is quantitatively sufficient

No single test is dispositive on its own, but the joint pattern is extremely difficult to explain without invoking selection on unobserved health/frailty.

## 8. Why Conventional Adjustment Cannot Eliminate This Bias

The dominant bias pathway is:

**Vaccination ← Frailty → Death**

- Frailty ($U$) is unobserved and multidimensional  
- Conditioning on survival to vaccination time opens a collider  
- Age and sex are insufficient to block the path

This is a **structural feature** of the data-generating process — not a limitation of the chosen estimator.

Conventional regression-based adjustment, propensity score methods, or even machine-learning-based balancing cannot close this backdoor path without heroic assumptions about the distribution of $U$ given $X$.

## 9. Interpretation – What We Can and Cannot Claim

**We can rigorously claim:**

- Any biologically plausible model in which vaccination affects mortality **only after** exposure is incompatible with the data  
- Selection on latent health (or equivalent non-biological bias) is **necessary**  
- Selection alone is **sufficient** to generate patterns of this magnitude (if placebo ≈ real)

**We cannot claim:**

- The true causal effect size of vaccination on mortality  
- Net benefit or net harm of vaccination  
- Exact percentage decomposition of bias vs biology  
- That selection is the only possible non-biological explanation (other reporting/timing biases remain possible, though less plausible)

This is **partial identification** — ruling out an entire class of explanations (biology-only), not point-identifying a single parameter.

## 10. Summary

Temporal falsification + negative controls + placebo process together demonstrate that the observed mortality patterns **cannot** arise from biology alone under any reasonable assumptions.

This is **not** a vaccine effectiveness study.  
It is a demonstration of **bias necessity** and **selection sufficiency** using structural logic, temporal constraints, and negative controls.

The analysis remains agnostic about the magnitude and direction of any true biological effect — it only shows that **something else** (selection on latent health) must be present and is capable of explaining the vast majority of the observed association.

**References / Further Reading**  
- Hernán & Robins – *Causal Inference: What If*  
- Robins – Structural nested models and g-estimation  
- Pearl – *The Book of Why* (negative controls, backdoor paths)