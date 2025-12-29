# Scientific Metrological Forensic Analysis – Parts I–III

---

## **Part I: Data Integrity Audit & Bias Quantification**

This section presents a **structured forensic audit** of Czech vaccination and mortality data, focusing on bias estimation rather than causal vaccine effect.

### **Objectives**

- Detect the degree to which **selection effects** influence observed survival advantages
- Use RMST and sensitivity analyses to quantify bias
- Evaluate systematic patterns across age strata

---

### **Key Diagnostics**

#### **1. Relationship Between RMST Gain and Baseline Mortality**

Estimated RMST differences at 180 days increase proportionally with age-specific background mortality rates in unvaccinated cohorts. This pattern is not consistent with a dominant biological effect, which typically manifests through *relative* risk reduction rather than absolute scaling with baseline mortality. Instead, it reflects **systematic baseline differences** between vaccinated and unvaccinated groups.

---

#### **2. Temporal Sensitivity: Reduction of Estimated Benefit**

Applying progressively longer **lag periods** (0 → 42 days) after vaccination consistently reduces apparent RMST gains in most age groups.  

- **Immediate Post-Vaccination Bias:** The bias signal is particularly strong in the first days to weeks post-vaccination, when no biological vaccine effect on mortality is plausible, yet apparent survival advantages are largest — a classic hallmark of **Healthy Vaccinee Bias**.

This demonstrates that early post-vaccination risk-set composition contributes materially to naïve survival estimates.

---

### **Visual Evidence**

![Scientific Metrological Forensic Analysis Plot](https://raw.githubusercontent.com/gitfrid/CzechFOI-DRATE-OPENSCI/main/Plot%20Results/AG%29%20metrological%20calibration/scientific_forensic_analysis_20251228_224832.png)

**Figure 1.**  
Left: RMST gain versus age-specific background mortality across lag specifications.  
Right: RMST gain as a function of lag period by age group.

---

### **Bias Erosion Summary: Lag Sensitivity**

| Age Group | Raw Gain (Lag 0) | Gain (Lag 42) | Relative Reduction |
|-----------|------------------|---------------|--------------------|
| 40+       | 1.54 h           | 1.18 h        | 23.0%              |
| 50+       | 4.95 h           | 3.76 h        | 24.2%              |
| 60+       | 19.45 h          | 11.05 h       | 43.2%              |
| 70+       | 50.11 h          | 28.72 h       | 42.7%              |
| 80+       | 116.63 h         | 63.64 h       | 45.4%              |
| 90+       | 117.04 h         | 65.09 h       | 44.4%              |
| 100+      | –78.06 h         | –66.46 h      | —                  |

**Note:** Negative and unstable values in the 100+ cohort likely reflect sparse data.

---

### **Reproducible Output**

- [Full forensic results and logs](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/tree/main/Plot%20Results/AG%29%20metrological%20calibration)

- [Plain-text scientific summary](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AG%29%20metrological%20calibration/scientific_metrological_forensic_analysis.txt)

---

### **Part I Conclusion**

The systematic association between RMST gain and background mortality, together with the substantial reduction of apparent benefit after lag adjustment, demonstrates that **selection bias is a major contributor** to the large survival advantages reported in unadjusted population comparisons.

---

## **Part II: Methods and Statistical Rationale**

### **Study Design**

- Age-stratified cohorts derived from Czech national vaccination and mortality data
- Vaccination dates define exposure timing; lag periods applied to exclude early post-vaccination events
- Person-days at risk are computed separately for vaccinated and unvaccinated individuals

---

### **Restricted Mean Survival Time (RMST)**

Restricted Mean Survival Time up to a fixed horizon $\tau$ is defined as the area under the survival curve:

$$
\text{RMST}(\tau) = \int_0^\tau S(t)\, dt
$$

where:  
- $S(t)$ is the survival probability at time $t$  
- $\tau = 180$ days is the prespecified follow-up horizon  

The RMST difference between vaccinated and unvaccinated groups is:

$$
\Delta \text{RMST} = \text{RMST}_\text{vaccinated} - \text{RMST}_\text{unvaccinated}
$$

This represents the **absolute survival-time advantage**, expressed in hours.

---

### **Mathematical Description of the Script**

For each age stratum and lag period, the script performs the following steps:

1. **Risk-Set Construction**
   - Vaccinated individuals enter at day $v_\text{day} + \text{lag}$
   - Unvaccinated individuals enter symmetrically for comparison to maintain cohort balance

2. **Daily Hazard Estimation**

For each day $t$:

$$
h(t) = \frac{\text{deaths at day } t}{\text{persons at risk at day } t}
$$

3. **Hazard Modeling**

- Daily hazards are smoothed using cubic regression splines with $df = 6$
- A binomial GLM with ridge regularization is applied:

$$
\text{logit}(h(t)) = \beta_0 + \beta_1 \cdot \text{vaccinated} + \sum_{k=1}^{K} \beta_{k+1} \cdot B_k(t)
$$

where $B_k(t)$ are the spline basis functions

4. **Survival Curve Estimation**

Cumulative survival probabilities for each group are computed as:

$$
S(t) = \prod_{s=0}^{t} \big(1 - h(s)\big)
$$

5. **RMST Computation**

The restricted mean survival time for each group is obtained by summing over the survival probabilities:

$$
\text{RMST}_\text{group}(\tau) = \sum_{t=0}^{\tau} S_\text{group}(t)
$$

6. **RMST Gain**

The primary estimand is:

$$
\Delta \text{RMST} = \text{RMST}_\text{vaccinated} - \text{RMST}_\text{unvaccinated}
$$

7. **Bootstrap for Uncertainty**

Non-parametric bootstrap resampling generates distributions of $\Delta \text{RMST}$ to quantify variability and assess stability of results.

---

### **Bias Detection Strategy**

- Examine the relationship between $\Delta \text{RMST}$ and baseline mortality
- Evaluate how RMST estimates change with progressively longer lag periods
- Confirm consistency of patterns across all age strata

---

### **Residual Signals**

After lag adjustment, residual RMST gains remain. These are:

- **Smaller and heterogeneous** compared with naive gains  
- May reflect **unmeasured confounders** (comorbidities, socioeconomic status) or differences in risk-set composition  
- **Cannot be assumed causal** — they represent a mixture of baseline differences, random variation, and potential minor biological effect

---

### **Part III: Discussion and Interpretation**

### **Principal Findings**

- RMST gains scale systematically with background mortality, indicating non-random cohort composition
- Lag adjustment removes a substantial portion of apparent survival advantage
- Residual gains remain but are markedly smaller and heterogeneous
- Estimates in extreme age groups show higher variability due to limited data

---

### **Scientific Implications**

The analysis shows that **unadjusted survival differences substantially overstate apparent benefit** in population-level comparisons. Explicit bias quantification using RMST, lag sensitivity, and baseline mortality relationships provides a robust framework for interpreting observational survival data.

---

### **Limitations**

- Residual confounding beyond age and timing may remain
- Sparse data in extreme age groups increase uncertainty
- Results depend on modeling choices and time horizon

---

### **Conclusion**

This metrological forensic audit demonstrates that **selection bias accounts for a significant share** of the apparent survival advantage observed in crude Czech vaccination comparisons.  

While residual signals persist after lag adjustment, they are **substantially smaller than unadjusted estimates** and **cannot be assumed causal** without additional, independent validation.

---
