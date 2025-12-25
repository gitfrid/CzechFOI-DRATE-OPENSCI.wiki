#### This page provides the raw output files for each methodology. 
Every method is tested against the real dataset, a stress-test reclassification, and a null-hypothesis simulation to ensure scientific rigour.

---

### AC) Hernán Style Pooled Logistics (RMST)

Scientific gold standard (except that I did not use covariates by design)

> **What it asks:** "Based on a statistical model, what would the difference in survival time have been if everyone in the population was vaccinated versus if no one was vaccinated?"
> **How it works:** It uses person-day regression (Logistic Model) to estimate the counterfactual. It smooths the raw data to find the underlying treatment effect while adjusting for time-varying factors.


* Real Data (Czech-FOI): [Standard AG70 Analysis (.txt)](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AC%29%20hernan_style_poold_logistics_RMST/AC%29%20hernan_style_poold_logistics_RMST_AG70.txt?raw=true)
    * ΔRMST: 17.30 days | 95% CI: [15.21, 19.39] | VE: 62.9% | Survival: 97.4% vs 93.0%
* Stress Test (5% UVX->VX): [Reclassified Dataset Analysis (.txt)](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AC%29%20hernan_style_poold_logistics_RMST/AC%29%20hernan_style_poold_logistics_RMST_DeathOrAlive_RECLASSIFIED_AG70.txt?raw=true)
    * ΔRMST: 6.27 days | 95% CI: [-3.94, 10.74] | VE: 22.1% | Survival: 94.8% vs 93.0%
* Null Hypothesis (HR=1): [Simulation Dataset Analysis (.txt)](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AC%29%20hernan_style_poold_logistics_RMST/AC%29%20hernan_style_poold_logistics_RMST_SIM_AG70.txt?raw=true)
    * ΔRMST: -0.01 days | 95% CI: [-1.15, 1.13] | VE: 0.0% | Survival: 93.3% vs 93.3%

---

### AE) Empirical Dynamic CC RMST
> **What it asks:** "Based on raw history, what is the survival gap if we compare every person to an identical 'digital twin' starting at Time 0?"
> **How it works:** A Clone-Censor (CC) design. It compares the Empirical (History)—the raw record of what happened—against the Counterfactual (CC), which is the "Historical Perfect Experiment" where clones are forced to stay on their assigned path.


* Real Data (Czech-FOI): [Standard AG70 Log (.log)](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AE%29%20emperical_dynamic_CC_RMST/AE%29%20emperical_dynamic_CC_RMST_AG70.log?raw=true)
    * Empirical: ΔRMST: 17.31 days | VE: 62.9% | Survival: 97.4% vs 93.0%
    * Counterfactual: ΔRMST: 17.28 days | 95% CI: [15.12, 19.45] | VE: 62.7% | Survival: 97.3% vs 93.0%
    * Bias Diagnostic (ΔΔRMST): 0.03 days
* Stress Test (5% UVX->VX): [Reclassified Dataset Log (.log)](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AE%29%20emperical_dynamic_CC_RMST/AE%29%20emperical_dynamic_CC_RMST_DeathOrAlive_RECLASSIFIED_AG70.log?raw=true)
    * Empirical: ΔRMST: 2.53 days | VE: 9.5% | Survival: 93.6% vs 93.0%
    * Counterfactual: ΔRMST: 2.51 days | 95% CI: [1.82, 3.20] | VE: 9.3% | Survival: 93.6% vs 93.1%
* Null Hypothesis (HR=1): [Simulation Dataset Log (.log)](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AE%29%20emperical_dynamic_CC_RMST/AE%29%20emperical_dynamic_CC_RMST_SIM_AG70.log?raw=true)
    * Empirical: ΔRMST: -0.01 days | VE: 0.0% | Survival: 93.3% vs 93.3%
    * Counterfactual: ΔRMST: 0.00 days | 95% CI: [-0.05, 0.05] | VE: 0.0% | Survival: 93.3% vs 93.3%

---

### AE) C.S. Pierce Evidence Weighted RMST (experimental)
> **What it asks:** "How much 'weight' does each death carry, and what is the robust signal when we adjust for the density of evidence?"
> **How it works:** An information-theory approach. It compares the Final Empirical result (raw signal) against the Final Weighted result (adjusted for evidence strength to filter out noise).


* Real Data (Czech-FOI): [Download Log](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AE%29%20C.S.%20Pierce%20evidence%20weighted%20RMST/AE%29%20C.S.%20Pierce%20evidence%20weighted%20RMST_AG70_log.txt?raw=true)
    * Final Empirical ΔRMST: 12.63 days | VE: 46.1% | Survival: 96.8% vs 94.1%
    * Final Weighted ΔRMST: 2.49 days | VE: 9.1% | Survival: 95.5% vs 95.1%
* Stress Test (5% UVX->VX): [Download Log](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AE%29%20C.S.%20Pierce%20evidence%20weighted%20RMST/AE%29%20C.S.%20Pierce%20evidence%20weighted%20RMST_DeathOrAlive_RECLASSIFIED_AG70_log.txt?raw=true)
    * Final Empirical ΔRMST: 1.84 days | VE: 8.2% | Survival: 94.7% vs 94.1%
    * Final Weighted ΔRMST: 0.36 days | VE: 1.6% | Survival: 94.3% vs 94.2%
* Null Hypothesis (HR=1): [Download Log](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AE%29%20C.S.%20Pierce%20evidence%20weighted%20RMST/AE%29%20C.S.%20Pierce%20evidence%20weighted%20RMST_SIM_AG70_log.txt?raw=true)
    * Final Empirical ΔRMST: -0.01 days | VE: 0.0% | Survival: 93.3% vs 93.3%
    * Final Weighted ΔRMST: 0.00 days | VE: 0.0% | Survival: 93.3% vs 93.3%

---

### AE) Landmark RMST (experimental)
> **What it asks:** "If we pick a fixed starting line (Landmark) once the vaccination program is stable, what is the survival difference from that point on?"
> **How it works:** It ignores all history prior to the Landmark (day 361) to eliminate early-phase immortal time bias and ensure we are comparing settled cohorts.


* Real Data (Czech-FOI): [Standard AG70 Log (.log)](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AE%29%20Landmark_RMST/AE%29%20Landmark_full_emperical_RMST_AG70.log?raw=true)
    * ΔRMST: 12.02 days | VE: 44.2% | Survival: 96.7% vs 94.1%
* Stress Test (5% UVX->VX): [Reclassified Dataset Log (.log)](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AE%29%20Landmark_RMST/AE%29%20Landmark_full_emperical_RMST_DeathOrALive_RECLASSIFIED_AG70.log?raw=true)
    * ΔRMST: 1.76 days | VE: 7.9% | Survival: 94.6% vs 94.1%
* Null Hypothesis (HR=1): [Simulation Dataset Log (.log)](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AE%29%20Landmark_RMST/AE%29%20Landmark_full_emperical_RMST_SIM_AG70.log?raw=true)
    * ΔRMST: 0.00 days | VE: 0.0% | Survival: 94.3% vs 94.3%

---
[🏠 Back to Home](Home)