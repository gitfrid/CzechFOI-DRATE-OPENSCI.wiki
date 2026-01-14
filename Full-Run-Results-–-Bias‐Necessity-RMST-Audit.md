## Full Run Results: Bias-Necessity RMST Falsification Analysis (100% Czech Data)

**Completed: January 2026**  
This page presents the results from the **full-population run** (n ≈ 10.81 million subjects) of the **Bias-Necessity RMST Falsification Pipeline** using the complete Czech mortality-vaccination registry extract.

**Run Summary** (from `run_info.json`):
- **Rows Processed**: 10,811,849
- **Quick Test Mode**: False
- **Sample Fraction**: 1.0
- **Placebo Simulations**: 30 (stable bands)
- **Bootstrap Replications**: 300
- **RMST Horizon (τ)**: 30 days
- **Lag Range**: -30 to +90 days
- **Seed**: 12345 (fully deterministic)

**Key Outputs** (directory: [AG_bias_necessity_rmst_full_opt](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/tree/main/Plot%20Results/AG_bias_necessity_rmst_full_opt)):
- `pre_vax_summary.csv` & `pre_vax_risk_compA.png` / `pre_vax_risk_compB.png` — Pre-vaccination mortality gradient
- `rel_day_diagnostics.csv` — Risk-set diagnostics, censoring flags
- `rmst_real.csv` — Observed RMST + CIs (mostly bootstrap due to high τ-mass)
- `rmst_placebo_sims_summary.csv` — Placebo mean + 2.5–97.5% bands
- `rmst_real_vs_placebo_mean.png` — Main comparative plot
- `rmst_difference.png` — Real − Placebo difference
- `decision_summary.json` — Pre-specified falsification verdict
- `warnings.log` — Technical notes (mostly high prop_at_tau in late positive lags)

Grey vertical bands in plots indicate unreliable regions (heavy censoring or small risk sets).

---

## 1. Pre-Vaccination Mortality Gradient  
Strong evidence of baseline selection / Healthy Vaccinee Effect

**Comparator A** (eventual vaccinees alive & unvaccinated at T_q):

<img src="https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/raw/main/Plot%20Results/AG_bias_necessity_rmst_full_opt/pre_vax_risk_compA.png" width="750">

**Key observations**:
- Earliest quantile (Feb 2021): future vaccinated 30-day mortality risk ≈ **0.119%** vs comparator ≈ **0%**
- Risk drops sharply after March 2021 and stabilizes near zero for later quantiles
- Comparator A remains flat at ~0% across the entire rollout

**Interpretation**:
The strong decreasing gradient in pre-exposure mortality among future vaccinees is a **classic signature of frailty/healthy-vaccinee selection**.  
Early vaccination waves targeted the most vulnerable; as they received the shot (or died), the remaining unvaccinated pool became progressively healthier.  
**→ Selection on latent health is necessary** to explain the data.

(Comparator B — all alive at T_q — shows the same qualitative pattern.)

---

## 2. Real vs Placebo RMST Curves  
Testing whether selection alone can quantitatively reproduce the observed survival pattern

<img src="https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/raw/main/Plot%20Results/AG_bias_necessity_rmst_full_opt/rmst_real_vs_placebo_mean.png" width="750">

**Main findings**:
- **Negative lags (−30 to 0)**: Real and placebo curves are **extremely close** (difference < 0.005 days)
- **At day 0**: both drop sharply (artifact of conditioning on survival + mass at τ)
- **Positive lags (+1 to +90)**: Real RMST remains **consistently higher** by ~0.03–0.04 days
- Placebo bands are narrow (30 simulations, full data)

**Interpretation**:
The placebo simulation (zero biological effect, same uptake hazards) almost perfectly matches the **pre-vaccination** survival behavior.  
Post-vaccination, a small but persistent gap remains — however, the **overwhelming majority** of the curve shape is explained by selection dynamics alone.

---

## 3. RMST Difference (Real − Placebo)  
Visualizing the residual "benefit" after accounting for selection

<img src="https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/raw/main/Plot%20Results/AG_bias_necessity_rmst_full_opt/rmst_difference.png" width="750">

**Pattern**:
- Pre-vaccination window: difference near **zero** (strong negative control success)
- Sharp rise crossing day 0, peaking around **+0.045 days** shortly after vaccination
- Then gradual decline, stabilizing at **~0.031 days** by day +90

**Interpretation**:
- Virtually no differential survival advantage exists **before** vaccination — strong falsification of immortal-time-like artifacts
- The remaining post-vaccination gap (~0.03 days on 30-day RMST ≈ 0.1% relative difference) is small and could represent:
  - Residual unmodeled selection
  - Stochastic variation
  - Very small true biological effect

Given the excellent pre-vaccination match, **selection bias remains the quantitatively dominant explanation**.

---

## 4. Pre-specified Falsification Verdict  
(from `decision_summary.json`)

```json
{
  "pre_vax_falsified": false,
  "neg_lag_falsified": true,
  "placebo_strong_match": true,
  "overall_biology_only_rejected": true,
  "selection_sufficiency_note": "suggestive evidence of selection-type mechanisms if placebo match; inconclusive otherwise. Placebo sufficiency is conditional on uptake hazards estimated under real-world selection.",
  "placebo_interpretation": {
    "status": "lower_bound_only",
    "reason": [
      "hazards estimated under real-world selection",
      "placebo assigned to never-vaccinated only",
      "no feedback from simulated deaths into hazard"
    ]
  }
}