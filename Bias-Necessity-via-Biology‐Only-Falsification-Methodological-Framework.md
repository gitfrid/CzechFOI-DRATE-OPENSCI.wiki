# Methodological Framework: Bias Necessity via Biology-Only Falsification

## 1. Scientific Aim

This analysis does **not** estimate the causal effect of vaccination on mortality.

Instead, it addresses a logically prior question:

> Are the observed mortality patterns compatible with any biologically plausible process in which vaccination affects mortality only after exposure?

If not, **selection or another non-biological bias must exist**, regardless of effect size.

This is a **model falsification problem**, not an estimation problem.

---

## 2. Why This Is Possible with Limited Covariates

Although only age and sex are observed, the data contain strong temporal information:

- exact vaccination and death dates  
- full population coverage  
- pre-exposure mortality  
- time-varying vaccination uptake  

Temporal structure allows falsification of entire causal models without heavy covariate adjustment.

---

## 3. Biology-Only Null Hypothesis

Under a biology-only data-generating process:

- vaccination cannot affect mortality before it occurs  
- future vaccination is independent of past death, given age and sex  

Systematic pre-vaccination mortality differences violate this hypothesis.

---

## 4. Relation to Target Trial Logic (Hernán & Robins)

A target trial would randomize vaccination at time *t* and follow individuals forward.

This analysis does **not** emulate that trial to estimate an effect.  
Instead, it tests whether the **exchangeability required for such a trial** is empirically plausible.

If pre-vaccination mortality differs by future vaccination status, no target trial emulation can recover a causal effect without unverifiable assumptions.

---

## 5. Negative Control Reasoning

Two biologically guaranteed negative controls are used:

- mortality **before** vaccination  
- **placebo vaccination dates** with no biological effect  

Any association in these controls falsifies biology-only explanations.

---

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



# 7. Empirical Tests Implemented

## 7.1 Pre-Vaccination Mortality

- Mortality in a fixed window before vaccination is compared across groups defined by eventual vaccination timing.  
- Gradients imply selection.

## 7.2 Lagged RMST

- Restricted Mean Survival Time (RMST) is computed relative to vaccination, including negative lags.  
- Biology-only models require zero effects before vaccination.

## 7.3 Placebo Vaccination

- Vaccination dates are simulated using observed uptake hazards by age, sex, and calendar time.  
- Similarity between placebo and real curves demonstrates that selection alone can explain the patterns.

# 8. Why Adjustment Cannot Fix This

The dominant bias pathway is:

Vaccination <- Frailty -> Death


- Frailty is unobserved and cannot be conditioned away.  
- Conditioning on being alive at vaccination time induces collider bias, often amplifying the problem rather than solving it.  
- This is a limitation of the data-generating process, not of statistical technique.

# 9. Interpretation

**What this establishes:**

- Biology-only explanations are incompatible with the data  
- Selection bias is necessary  
- Selection alone can reproduce observed patterns  

**What it does not establish:**

- Causal effect size  
- Biological efficacy or harm  

# 10. Summary

- Temporal falsification, negative controls, and placebo processes together demonstrate that observed mortality patterns cannot arise from biology alone.  
- The analysis establishes bias necessity, not causal efficacy.

