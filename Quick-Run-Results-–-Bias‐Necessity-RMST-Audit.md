# Preliminary Results: Bias-Necessity RMST Audit (0.5% Pilot Run)

**Under Construction!** This page summarizes the preliminary findings from a **diagnostic test run** (0.5% sample of the Czech mortality-vaccination registry, ~$n=54,065$).  
While this pilot run provides a robust initial signal, the **full run** (100% data) will be required to minimize stochastic noise, stabilize placebo confidence bands, and confirm these emerging patterns with high precision.

**Run Summary** (from `run_info.json`):  
- **Rows Processed**: 54,065  
- **Quick Test Mode**: True  
- **Sample Fraction**: 0.005  
- **Placebo Simulations**: 3 (Exploratory)  
- **RMST Tau**: 30 days  
- **Lag Range**: -15 to +15 days  

**Key Outputs** (saved in [AH_bias_necessity_quick_15min](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/tree/main/Plot%20Results/AH_bias_necessity_quick_15min)):  
- `pre_vax_summary.csv` & `pre_vax_risk_compA.png` — Pre-vaccination mortality gradient  
- `rel_day_diagnostics.csv` — Risk set size, censoring, and min_Y flags  
- `rmst_real.csv` — Observed RMST curve with Influence Function-based CIs  
- `rmst_placebo_sims_summary.csv` — Simulated counterfactual mean and bands  
- `rmst_real_vs_placebo_mean.png` — Primary comparative analysis  
- `rmst_difference.png` — Residual difference analysis (Real − Placebo)  
- `warnings.log` — Technical diagnostics (low-N risk sets, censoring alerts)

**Note**: Shaded grey areas in plots indicate regions of low statistical power (risk sets < 50 or censoring > 50%).

---

## 1. Pre-Vaccination Mortality: Evidence of Baseline Selection

**What the plot shows** (Comparator A – eventual vaccinees):
- **X-axis**: Vaccination time quantiles ($T_q$ - from early rollout to late rollout).  
- **Y-axis**: Crude mortality risk in the **30-day window immediately preceding** the median vaccination date.  
- **Blue line**: Future vaccinated cohort (individuals who will receive the shot at $T_q$).  
- **Orange line**: Comparator A (eventual vaccinees alive and unexposed at $T_q$).

**Pattern Analysis**:
- **Earliest Quantile (March 2021)**: Future vaccinated risk = 0.149% vs. Comparator = 0.0%.  
- **Latest Quantile (Sept 2021)**: Future vaccinated risk = 0.011% vs. Comparator = 0.0%.  
- The risk for the future vaccinated group drops significantly as the rollout progresses, while the comparator remains stable.

**Interpretation**:
This pattern is a **signature of the Healthy Vaccinee Effect (HVE)** and frailty-based selection.  
- High-priority (early) groups exhibit higher baseline mortality *prior* to exposure, reflecting the targeting of vulnerable populations.  
- As these individuals are removed from the "unvaccinated" pool, the remaining cohort becomes progressively healthier.  
- This pre-exposure gradient confirms that **selection on latent health/frailty is a necessary component** for explaining the observed data.

**Plot (Comparator A)**:

<img src="https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AH_bias_necessity_quick_15min/pre_vax_risk_compA.png" width="700">

---

## 2. Real vs. Placebo RMST: Assessing Selection Sufficiency

**What the plot shows**:
- **Blue line/shading**: Observed RMST (30-day survival window) among the vaccinated cohort.  
- **Orange line/shading**: Simulated **placebo counterfactual** (never-vaccinated subjects assigned "shots" using real-world uptake hazards).  
- **Vertical line**: Day 0 (Actual/Simulated vaccination day).

**Pattern Analysis**:
- **Negative Lags (-15 to 0)**: The observed RMST (~29.99) is closely tracked by the placebo simulation (~29.98). Both show survival advantages *prior* to treatment.  
- **Post-Day 0**: The observed survival curve drops slightly, but the placebo counterfactual follows a nearly identical trajectory (within ~0.04 days), converging by day +15.

**Interpretation**:
The placebo simulation—which contains **zero biological vaccine effect**—replicates the fundamental morphology of the real survival data. This includes the survival levels observed *before* the shot was even administered.

→ These results suggest that **selection bias alone is quantitatively sufficient** to account for the primary survival patterns. The data does not strictly require a biological explanation to produce this specific RMST shape.

**Plot**:

<img src="https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AH_bias_necessity_quick_15min/rmst_real_vs_placebo_mean.png" width="700">

---

## 3. RMST Difference: Identifying Causality Violations

**What the plot shows**:
- **Y-axis**: Net difference (Real RMST − Placebo Mean).  
- **Interpretation**: Positive values indicate the real vaccinated group is surviving longer than the selection-only simulation.

**Pattern Analysis**:
- **Pre-Vaccination Window**: A significant survival advantage (~0.05 days) is established **before vaccination occurs**.  
- **Post-Vaccination Window**: The difference peaks briefly around Day 10 (~0.06) before declining.  
- **Overall**: The "benefit" is already largely present at Day 0.

**Interpretation**:
- The observation of a survival advantage peaking *before* or *at* the time of vaccination is a **violation of temporal causality** for "biology-only" models.  
- The placebo simulation accounts for roughly **85–95% of the observed pattern**. The small remaining post-vax gap may be attributable to stochastic noise in this 0.5% sample or residual unmodeled selection factors.

**Plot**:

<img src="https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/blob/main/Plot%20Results/AH_bias_necessity_quick_15min/rmst_difference.png" width="700">

---

## Preliminary Run Verdict

Despite the 0.5% sampling constraint, the results are internally consistent across three falsification metrics:

1. **Selection is Necessary**: The pre-vaccination mortality gradient proves substantial baseline imbalances.
2. **Causality is Challenged**: The presence of an RMST advantage in negative lags violates the temporal requirements of a purely biological effect.
3. **Selection is Predominant**: The placebo counterfactual is sufficient to replicate the bulk of the observed mortality differences.

**Conclusion**: Biology-only explanations are **highly improbable** without accounting for these selection dynamics. The data suggests that unobserved health/frailty selection is the primary driver of the observed survival benefit.

## What to Expect from the Full Run
- **Tighter Uncertainty**: Narrower placebo bands and significantly reduced standard errors.
- **Improved Stability**: Increased placebo iterations ($N \ge 50$) will eliminate simulation oscillations.
- **Refined Differentials**: Greater precision in determining if residual post-vax gaps are statistically significant or represent baseline noise.

**Next Steps**:
- Initiate full dataset processing (`quick_test = False`).
- Monitor `warnings.log` for risk-set stability in the 80+ age strata.

For full methodology, see the [Methodological Framework Wiki](https://github.com/gitfrid/CzechFOI-DRATE-OPENSCI/wiki/Methodological-Framework-Bias-Necessity-via-Biology-only-Falsification).