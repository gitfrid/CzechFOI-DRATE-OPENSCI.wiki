# Scientific Metrological Forensic Analysis – Parts I–III

---

## **Part I: Data Integrity Audit & Bias Quantification**

This section presents a **structured forensic audit** of Czech vaccination and mortality data, focusing on bias estimation rather than causal vaccine effect.

### **Objectives**

- Detect the degree to which **selection effects** influence observed survival advantages.
- Use RMST and sensitivity analyses to quantify bias.
- Evaluate systematic patterns across age strata.

---

### **Key Diagnostics**

#### **1. Relationship Between RMST Gain and Baseline Mortality**

Estimated RMST differences at 180 days increase proportionally with age-specific background mortality rates in unvaccinated cohorts. This pattern is not consistent with a dominant biological effect, which typically manifests through *relative* risk reduction rather than absolute scaling with baseline mortality. Instead, it reflects **systematic baseline differences** between vaccinated and unvaccinated groups.

---

#### **2. Temporal Sensitivity: Reduction of Estimated Benefit**

Applying progressively longer **lag periods** (0 → 42 days) after vaccination consistently reduces apparent RMST gains in most age groups. This shows that early post-vaccination risk set composition contributes substantially to naive survival estimates.

---

### **Visual Evidence**

![Scientific Metrological Forensic Analysis Plot](https://raw.githubusercontent.com/gitfrid/CzechFOI-DRATE-OPENSCI/main/Plot%20Results/AG%29%20metrological%20calibration/scientific_forensic_analysis_20251228_224832.png)

*(Left: RMST gain vs. background mortality · Right: RMST gain as a function of lag period by age group)*

---

### **Bias Erosion Summary: Lag Sensitivity**

| Age Group | Raw Gain (Lag 0) | Gain (Lag 42) | Relative Reduction |
|-----------|------------------|---------------|--------------------|
| 40+       | 1.54 h           | 1.18 h        | 23.0%             |
| 50+       | 4.95 h           | 3.76 h        | 24.2%             |
| 60+       | 19.45 h          | 11.05 h       | 43.2%             |
| 70+       | 50.11 h          | 28.72 h       | 42.7%             |
| 80+       | 116.63 h         | 63.64 h       | 45.4%             |
| 90+       | 117.04 h         | 65.09 h       | 44.4%             |
| 100+      | –78.06 h         | –66.46 h      | —                 |

**Note:** Negative and unstable values in the 100+ cohort likely reflect sparse data.

---

### **Reproducible Output**

- **Full forensic results and logs:**  
  https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/tree/main/Plot%20Results/AG)%20metrological%20calibration

- **Plain-text scientific summary:**  
  https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AG)%20metrological%20calibration/scientific_metrological_forensic_analysis.txt

---

### **Part I Conclusion**

The systematic association between RMST gain and background mortality and the substantial reduction of apparent benefit after lag adjustment demonstrate that **selection bias is a major contributor** to the large survival advantages reported in unadjusted population comparisons.

---

## **Part II: Methods and Statistical Rationale**

### **Study Design**

- Age-stratified cohorts from Czech vaccination and mortality data
- Lag periods applied to exclude early post-vaccination events
- Person-days at risk computed separately for vaccinated and unvaccinated individuals

---

### **Restricted Mean Survival Time (RMST)**

\[
\text{RMST}(\tau) = \int_0^\tau S(t)\, dt
\]

RMST measures absolute survival time over a fixed horizon (180 days).  
Differences quantify **absolute survival-time advantage**.

---

### **Implementation Details**

- Lag-period adjustment excludes early risk set exposure (0–42 days)
- Time-dependent hazards modeled with cubic regression splines (df = 6)
- Binomial GLM with frequency weighting and ridge regularization
- RMST computed by integrating survival curves

---

### **Bias Detection Strategy**

- Evaluate the relationship between RMST gain and baseline mortality
- Examine how estimated gains change as lag period increases
- Use age-stratified replication to assess consistency

---

### **Uncertainty Quantification**

Non-parametric bootstrap resampling (100 iterations per age group) assesses variability and stability of RMST estimates.

---

## **Part III: Discussion and Interpretation**

### **Principal Findings**

- RMST gains scale with background mortality, indicating non-random cohort composition.
- Lag adjustment removes a substantial portion of the apparent survival advantage.
- Residual gains remain but are markedly smaller and heterogeneous.
- Sparsity in very old age strata increases variability.

---

### **Scientific Implications**

The analysis shows that **unadjusted survival differences substantially overstate apparent benefit**. The magnitude of detected bias has important implications for interpreting observational vaccine effectiveness results.

The framework—combining RMST, lag sensitivity, and baseline mortality analysis—is broadly useful for other large observational datasets where treatment assignment is not randomized.

---

### **Limitations**

- Residual confounding beyond age and timing may remain
- Small cohort sizes in extreme age groups increase uncertainty
- Results depend on chosen time horizon and modeling assumptions

---

### **Conclusion**

This forensic audit demonstrates that **selection bias accounts for a significant share** of the apparent survival advantage observed in crude Czech vaccination comparisons. While residual signals persist after bias adjustment, they are much smaller than unadjusted estimates and cannot be assumed causal without additional, independent validation.

---

