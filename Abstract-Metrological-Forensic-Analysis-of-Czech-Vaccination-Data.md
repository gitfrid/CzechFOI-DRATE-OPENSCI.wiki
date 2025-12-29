# Abstract: Scientific Metrological Forensic Analysis of Czech Vaccination Data

This page provides a concise overview of a **forensic metrological audit** applied to Czech national vaccination and mortality data. The analysis is **not a vaccine efficacy study**; rather, it rigorously quantifies **selection bias** in observational survival comparisons.

---

### **Purpose**

To determine the extent to which observed all-cause survival advantages among vaccinated individuals reflect:

- **True biological protection**, or
- **Systematic cohort-selection effects** (Healthy Vaccinee Bias)

The audit uses **Restricted Mean Survival Time (RMST)** combined with **lag-period sensitivity analysis** and **baseline mortality correlations** to identify and quantify bias.

---

### **Key Findings**

1. **Systematic Scaling with Baseline Mortality**
   - RMST gains increase approximately linearly with age-specific background mortality
   - This pattern is a strong indicator of **selection bias** rather than causal protection

2. **Lag-Period Sensitivity**
   - Introducing a post-vaccination lag (0 → 42 days) reduces apparent RMST gains substantially across most age groups
   - The **bias signal is particularly strong in the immediate post-vaccination period (first days to weeks)**, when no biological vaccine effect on mortality is plausible, yet apparent survival advantages are largest — a classic hallmark of **Healthy Vaccinee Bias**
   - Suggests that early post-vaccination risk-set composition explains a large portion of naive survival advantages

3. **Residual Signals**
   - Some positive survival differences remain after bias adjustment
   - These residuals are smaller, heterogeneous, and **cannot be assumed causal** without independent confirmation
   - Residual gains may reflect unmeasured confounding, timing differences, or random variation rather than biological vaccine effect

---

### **Visual Summary**

![Scientific Metrological Forensic Analysis Plot](https://raw.githubusercontent.com/gitfrid/CzechFOI-DRATE-OPENSCI/main/Plot%20Results/AG%29%20metrological%20calibration/scientific_forensic_analysis_20251228_224832.png)

*RMST gain vs. background mortality (left) and RMST gain as a function of lag period by age group (right).*

---

### **Reproducible Materials**

- **Full analysis script:** [AG) metrological calibration.py](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Py%20Scripts/AG%29%20metrological%20calibration.py)  
- **Raw mortality dataset:** Vesely_106_202403141131.csv ([Download Link](https://github.com/PalackyUniversity/uzis-data-analysis/blob/main/data/Vesely_106_202403141131.tar.xz))  
- **Plain-text forensic summary:** [scientific_metrological_forensic_analysis.txt](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AG%29%20metrological%20calibration/scientific_metrological_forensic_analysis.txt)

---

### **Conclusion**

The analysis provides **robust evidence that a substantial portion of apparent survival advantages** in early Czech observational comparisons is **driven by Healthy Vaccinee Bias**. The strongest bias occurs in the **first days to weeks post-vaccination**, when no biological mortality reduction is plausible.  

While some residual signals remain after lag adjustment, they are **smaller, heterogeneous, and cannot be confidently interpreted as causal**.  

This abstract links directly to the **[full analysis (Parts I–III)](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/wiki/Scientific-Metrological-Forensic-Analysis)** for detailed methods, results, and interpretation.
