#### This page provides the raw output files for each methodology. 
Every method is tested against the real dataset, a stress-test reclassification, and a null-hypothesis simulation to ensure scientific rigour.

---

### AC) Hernán Style Pooled Logistics (RMST)
> **What it asks:** "Based on a statistical model, what would the difference in survival time be if everyone was vaccinated versus if no one was ever vaccinated?"
> **How it works:** It uses a mathematical "smoothing" engine (Logistic Regression) to calculate the daily risk of death. It is the gold standard for creating a counterfactual estimate using observational data.

* **Real Data (Czech-FOI):** [Standard AG70 Analysis (.txt)](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AC%29%20hernan_style_poold_logistics_RMST/AC%29%20hernan_style_poold_logistics_RMST_AG70.txt?raw=true)
    * ΔRMST: 17.3 days** | VE: 62.9% | Survival: 97.4% vs 93.0%
* **Stress Test (UVX->VX):** [Reclassified Dataset Analysis (.txt)](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AC%29%20hernan_style_poold_logistics_RMST/AC%29%20hernan_style_poold_logistics_RMST_DeathOrAlive_RECLASSIFIED_AG70.txt?raw=true)
    * ΔRMST: 2.5 days** | VE: 9.5% | Survival: 93.6% vs 93.0%
* **Null Hypothesis (HR=1):** [Simulation Dataset Analysis (.txt)](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AC%29%20hernan_style_poold_logistics_RMST/AC%29%20hernan_style_poold_logistics_RMST_SIM_AG70.txt?raw=true)
    * ΔRMST: -0.01 days** | VE: ~0% | Survival: 93.3% vs 93.3%

---

### AE) Empirical Dynamic CC RMST
> **What it asks:** "If we create identical 'Digital Twins' of every person to follow two parallel paths, how much longer did the vaccinated twins live historically?"
> **How it works:** It uses a **Clone-Censor (CC)** design. It creates two clones of every subject at Day 0 to ensure the groups start identical.



> **The Two Outcomes:** > * **Empirical (Historical):** The raw record of what actually happened.
> * **Counterfactual (CC):** The **"Historical Perfect Experiment."** Measures what happened if we force the data into a perfect experimental structure where everyone starts identical. 

#### Real Data (Czech-FOI)
* **Standard Log (.log):** [Download Log](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AE%29%20emperical_dynamic_CC_RMST/AE%29%20emperical_dynamic_CC_RMST_AG70.log?raw=true)
    * **Empirical (Historical):** ΔRMST: 17.31 days | VE: 62.9% | Survival: 97.4% vs 93.0%
    * **Counterfactual (CC):** ΔRMST: 17.28 days | VE: 62.7% | Survival: 97.3% vs 93.0%
    * *Selection Bias Diagnostic (ΔΔRMST): 0.03 days (Negligible)*

#### Stress Test (UVX->VX)
* **Reclassified Log (.log):** [Download Log](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AE%29%20emperical_dynamic_CC_RMST/AE%29%20emperical_dynamic_CC_RMST_DeathOrAlive_RECLASSIFIED_AG70.log?raw=true)
    * **Empirical (Historical):** ΔRMST: 2.53 days | VE: 9.5% | Survival: 93.6% vs 93.0%
    * **Counterfactual (CC):** ΔRMST: 2.51 days | VE: 9.3% | Survival: 93.6% vs 93.1%

#### Null Hypothesis (HR=1)
* **Simulation Log (.log):** [Download Log](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AE%29%20emperical_dynamic_CC_RMST/AE%29%20emperical_dynamic_CC_RMST_SIM_AG70.log?raw=true)
    * **Empirical (Historical):** ΔRMST: -0.01 days | VE: ~0% | Survival: 93.3% vs 93.3%
    * **Counterfactual (CC):** ΔRMST: 0.00 days | VE: 0.0% | Survival: 93.3% vs 93.3%

---

### AE) C.S. Pierce Evidence Weighted RMST
> **What it asks:** "How much 'evidential weight' does each death provide toward the vaccine's effectiveness?"
> **How it works:** This is an information-theory approach that weights outcomes based on the density of events at each time point. 

> **The Two Outcomes:**
> * **Unfiltered:** The raw evidence calculation including all daily fluctuations.
> * **Filtered:** Removes "mathematical noise" to show only the robust, high-confidence survival signal.

#### Real Data (Czech-FOI)
* **Standard AG70 Log (.txt):** [Download Log](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AE%29%20C.S.%20Pierce%20evidence%20weighted%20RMST/AE%29%20C.S.%20Pierce%20evidence%20weighted%20RMST_AG70_log.txt?raw=true)
    * **Unfiltered:** ΔRMST: 17.31 days | VE: 62.9% | Survival: 97.4% vs 93.0%
    * **Filtered:** ΔRMST: 17.30 days | VE: 62.8% | Survival: 97.4% vs 93.0%

#### Stress Test (UVX->VX)
* **Reclassified Log (.txt):** [Download Log](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AE%29%20C.S.%20Pierce%20evidence%20weighted%20RMST/AE%29%20C.S.%20Pierce%20evidence%20weighted%20RMST_DeathOrAlive_RECLASSIFIED_AG70_log.txt?raw=true)
    * **Unfiltered:** ΔRMST: 2.53 days | VE: 9.5% | Survival: 93.6% vs 93.0%
    * **Filtered:** ΔRMST: 2.52 days | VE: 9.4% | Survival: 93.6% vs 93.0%

#### Null Hypothesis (HR=1)
* **Simulation Log (.txt):** [Download Log](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AE%29%20C.S.%20Pierce%20evidence%20weighted%20RMST/AE%29%20C.S.%20Pierce%20evidence%20weighted%20RMST_SIM_AG70_log.txt?raw=true)
    * **Unfiltered:** ΔRMST: -0.01 days | VE: ~0% | Survival: 93.3% vs 93.3%
    * **Filtered:** ΔRMST: 0.00 days | VE: 0.0% | Survival: 93.3% vs 93.3%

---

### AE) Landmark RMST
> **What it asks:** "If we pick a specific 'starting line' in time (the Landmark), how many extra days did the vaccinated group live from that point forward?"
> **How it works:** It ignores early-stage data and measures survival from a fixed point in the pandemic. This prevents early selection bias from affecting the final result.



* **Real Data (Czech-FOI):** [Standard AG70 Log (.log)](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AE%29%20Landmark_RMST/AE%29%20Landmark_full_emperical_RMST_AG70.log?raw=true)
    * ΔRMST: 12.02 days** | VE: 44.2% | Survival: 96.7% vs 94.1%
* **Stress Test (UVX->VX):** [Reclassified Dataset Log (.log)](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AE%29%20Landmark_RMST/AE%29%20Landmark_full_emperical_RMST_DeathOrALive_RECLASSIFIED_AG70.log?raw=true)
    * ΔRMST: 1.76 days** | VE: 7.9% | Survival: 94.6% vs 94.1%
* **Null Hypothesis (HR=1):** [Simulation Dataset Log (.log)](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AE%29%20Landmark_RMST/AE%29%20Landmark_full_emperical_RMST_SIM_AG70.log?raw=true)
    * ΔRMST: 0.00 days** | VE: 0.0% | Survival: 94.3% vs 94.3%

---
[🏠 Back to Home](Home)