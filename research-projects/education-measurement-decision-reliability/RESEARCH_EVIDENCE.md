# Research evidence | Beyond Predictive Accuracy

**Educational Measurement, Machine Learning, and Decision Reliability in U.S. School Districts**

**Muhammad Siddique, PhD** · Empirical working research · December 2026

[Project overview](README.md) · [Professional research portfolio](https://muhammad-siddique-research.github.io/)

This technical exhibit presents selected aggregate results from the executed SEDA 2025.2 analytical package. Figures are newly formatted vector visualizations of its saved results, not simulated data. All tables and equations refer to the same working study; no new estimation is claimed in this exhibit.

## 1. Measurement audit: high correlation, different decisions

![Figure 1. Review-slot replacement rates by subject and capacity](figures/review-turnover.svg)

**Figure 1. Estimator-sensitive review-list replacement.** Rates compare bottom-ranked district lists constructed from paired published OL and EB achievement fields. They are not misclassification rates against a known true achievement measure.

**Table 1. Matched-estimator review lists in 2025**

| Subject | Capacity | Eligible districts | Review slots | Shared slots | Replaced slots | Replacement rate |
|:---|---:|---:|---:|---:|---:|---:|
| Mathematics | 5% | 9,516 | 476 | 423 | 53 | 11.13% |
| Mathematics | 10% | 9,516 | 952 | 872 | 80 | 8.40% |
| Mathematics | 20% | 9,516 | 1,904 | 1,797 | 107 | 5.62% |
| Reading/language arts | 5% | 9,286 | 465 | 415 | 50 | 10.75% |
| Reading/language arts | 10% | 9,286 | 929 | 850 | 79 | 8.50% |
| Reading/language arts | 20% | 9,286 | 1,858 | 1,731 | 127 | 6.84% |

*Source:* Author calculations from [SEDA 2025.2](https://doi.org/10.25740/np279jm6134), saved manuscript Table 2 (queue results). Both estimates and subject-specific assessment counts are required. Spearman correlations: mathematics .9908; reading/language arts .9901.

For a review capacity of fraction $q$ among $n$ matched districts, define the number of review slots $K_q$ and estimator-specific list $\mathcal{Q}_q^{(m)}$:

```math
K_q=\lceil qn\rceil,\qquad
\mathcal{Q}_q^{(m)}=\mathrm{Bottom}_{K_q}
\{Y_i^{(m)}:i\in\mathcal{I}\},\quad m\in\{OL,EB\}.
```

The replacement rate and Jaccard overlap are:

```math
D_q=1-\frac{|\mathcal{Q}_q^{(OL)}\cap\mathcal{Q}_q^{(EB)}|}{K_q},
\qquad
J_q=\frac{|\mathcal{Q}_q^{(OL)}\cap\mathcal{Q}_q^{(EB)}|}
{|\mathcal{Q}_q^{(OL)}\cup\mathcal{Q}_q^{(EB)}|}.
```

At 10% mathematics capacity, $D_q=80/952=0.0840$. The 80 entries and 80 exits change the binary selection status of 160 distinct districts. The key inference is that whole-distribution rank agreement does not ensure agreement in a capacity-constrained decision.

## 2. Assessment volume and measurement disagreement

![Figure 2. Average absolute estimator disagreement by assessment-count quartile](figures/assessment-volume-disagreement.svg)

**Figure 2. Measurement disagreement across assessment-volume quartiles.** The mean absolute OL–EB difference in the lowest quartile is approximately 4.17 times that of the highest quartile.

**Table 2. Distribution of disagreement and review-status changes**

| Mathematics count quartile | Districts | Assessment-count range | Mean absolute disagreement | Changed review status (10%) |
|:---|---:|---:|---:|---:|
| Q1 — lowest | 2,379 | 21–224 | .074194 | 82 |
| Q2 | 2,385 | 225–497 | .043700 | 36 |
| Q3 | 2,376 | 498–1,272 | .028090 | 20 |
| Q4 — highest | 2,376 | 1,273–178,573 | .017795 | 22 |

*Source:* Author calculations from SEDA 2025.2; saved quartiles.csv. Differences are in cohort-scale units. Quartile sizes vary because of ties. Assessment volume does not equal distinct student enrollment and is not a proxy established here for poverty or demographic disadvantage.

**Inferential insight:** The measurement choice has a disproportionate descriptive association with lower assessment-volume strata: 82 of 160 changed statuses occur in Q1. This does not establish demographic discrimination, inaccurate placement, or the causal effect of district size.

## 3. Econometric inference and coefficient stability

Let $A_{it}$ be absolute disagreement in district $i$ and year $t$, $N_{it}$ the assessment count, and $S_{it}$ the adjusted OL standard-error field. Define:

```math
A_{it}=|Y_{it}^{(OL)}-Y_{it}^{(EB)}|,\quad
C_{it}=\log(N_{it}),\quad P_{it}=10S_{it}.
```

The state-by-year fixed-effects regression and its nested standard-error-controlled extension are:

```math
A_{it}=\beta C_{it}+\gamma|Y_{it}^{(OL)}|
+\alpha_{g(i),t}+u_{it}.
```

```math
A_{it}=\beta_P C_{it}+\gamma_P|Y_{it}^{(OL)}|
+\delta P_{it}+\alpha_{g(i),t}+e_{it}.
```

Larger $S_{it}$ denotes greater reported uncertainty (lower precision). State-by-year fixed effects absorb shared state/DC-year conditions. The comparison is a descriptive audit of generated statistics, not a causal model of educational achievement.

![Figure 3. Fixed-effects coefficient estimates and clustered confidence intervals](figures/fixed-effects-sensitivity.svg)

**Figure 3. Specification sensitivity of the log assessment-count coefficient.** Horizontal intervals use the saved state-clustered covariance and t-reference calculations. The adjusted model changes the sign.

**Table 3. Conditional associations with estimator disagreement**

| Specification | Observations | State/DC clusters | Coefficient | 95% confidence interval |
|:---|---:|---:|---:|:---|
| State–year FE | 186,761 | 50 | −.021757 | [−.023132, −.020382] |
| District + year FE | 186,761 | 50 | −.052294 | [−.055856, −.048732] |
| State–year FE + standard-error control | 186,761 | 50 | +.002685 | [.001904, .003466] |
| 2022–2025 state–year FE | 43,181 | 45 | −.017383 | [−.019960, −.014806] |
| Unflagged state–year FE | 182,238 | 50 | −.021987 | [−.023311, −.020662] |

*Source:* Author calculations from SEDA 2025.2; saved regression.csv. All models control for absolute OL achievement. All displayed count coefficients have two-sided p-values below .001 under the reported covariance and t-reference. Unflagged denotes the archived flag-zero restriction; release-specific flag interpretation requires technical documentation verification.

### Exact nested-regression accounting

Following the least-squares covariate-decomposition identity, residualize count and reported uncertainty against the common controls (state-year effects and absolute OL achievement). Denote these residuals by $\widetilde{C}$ and $\widetilde{P}$.

```math
\hat{\beta}=\hat{\beta}_P+\hat{\delta}\hat{\pi},
\qquad
\hat{\pi}=\frac{(\widetilde{C})^{\top} \widetilde{P}}{(\widetilde{C})^{\top} \widetilde{C}}.
```

The saved numerical identity is:

```math
-0.02175730=0.00268499-0.02444229.
```

The residual numerical error is approximately $1.04\times10^{-17}$. All 50 leave-one-state-out estimations retain a negative baseline and a positive adjusted count coefficient. This isolates a mechanical, conditional source of specification sensitivity, not a causal mediation effect.

*Method reference:* Gelbach, J. B. (2016). When do covariates matter? And which ones, and how much? *Journal of Labor Economics, 34*(2), 509–543. [DOI](https://doi.org/10.1086/683668).

## 4. Chronological machine learning and decision performance

The predictive task uses lagged district mathematics and reading achievement, log assessment count, and reported subject standard errors. Candidate models are trained on pre-2024 consecutive-year pairs (131,447 observations), selected on 2024 (10,490), and refitted through 2024 (141,937), then evaluated on a common 2025 sample of 9,022 districts. Models are evaluated retrospectively on the released data vintage; this is not a real-time forecasting reconstruction.

**Table 4. Prediction and priority retrieval on the common 2025 test sample**

| Model | MAE | RMSE | Test R² | Bottom-decile recall |
|:---|---:|---:|---:|---:|
| Training mean | .38105 | .48612 | −.02855 | 18.83% |
| Persistence | .09643 | .14162 | .91271 | 80.29% |
| Ridge regression | .09504 | .13781 | .91734 | 80.18% |
| Histogram gradient boosting | .09470 | .13786 | .91728 | 79.73% |

*Source:* Author calculations from SEDA 2025.2; saved prediction.csv. All metrics compare predictions against observed OL mathematics estimates. The bottom-decile list contains 903 districts. MAE and RMSE are expressed in cohort-scale units.

```math
\mathrm{MAE}=\frac{1}{n}\sum_i|Y_i-\hat{Y}_{i}|,
\qquad
\mathrm{Recall}_q=\frac{|\mathcal{B}_q\cap\widehat{\mathcal{B}}_q|}{K_q}.
```

Here $\mathcal{B}_q$ is the lower-tail list based on the observed target and $\widehat{\mathcal{B}}_q$ is the list based on forecasts. Retrieval evaluates agreement with a statistical target, not verified educational need.

Boosting reduces MAE by 1.79% relative to persistence (paired difference −.001725; 95% interval [−.003279, −.000172]) but retrieves 720 rather than 725 of 903 primary review targets. A lower average prediction error is therefore not sufficient evidence of better priority retrieval.

![Figure 4. Boosting minus persistence retrieval contrasts](figures/retrieval-contrasts.svg)

**Figure 4. Retrieval differences across targets and review capacities.** All six intervals for boosting relative to persistence include zero; the point estimates change sign at wider capacity.

**Table 5. Sensitivity to target and capacity**

| Target | Capacity | Persistence recall | Ridge recall | Boosting recall | Boosting − persistence (pp) | 95% CI (pp) |
|:---|---:|---:|---:|---:|---:|:---|
| OL | 5% | 76.55% | 76.55% | 75.44% | −1.11 | [−3.59, +1.38] |
| OL | 10% | 80.29% | 80.18% | 79.73% | −.55 | [−2.14, +1.04] |
| OL | 20% | 86.59% | 87.04% | 86.98% | +.39 | [−.63, +1.41] |
| EB | 5% | 82.96% | 82.52% | 81.19% | −1.77 | [−4.92, +1.38] |
| EB | 10% | 86.16% | 85.60% | 85.94% | −.22 | [−1.85, +1.41] |
| EB | 20% | 90.19% | 90.36% | 90.47% | +.28 | [−.95, +1.51] |

*Source:* Author calculations from SEDA 2025.2; saved retrieval_audit.csv. Both targets use the same 9,022 districts, 39 state/DC clusters and unchanged OL-trained predictions. Paired intervals condition on realized selection thresholds and fitted forecasts. They are exploratory, pointwise intervals, not simultaneous or prospective uncertainty bounds.

## 5. Decision implications and limits

- **Measurement design:** Audit alternative defensible estimates before implementing a resource-constrained ranking.
- **Statistical inference:** A narrow confidence interval does not protect a coefficient from changes in conditioning or measurement.
- **Model selection:** Evaluate strong persistence and regularized baselines alongside nonlinear ML; use both loss and decision-relevant retrieval metrics.
- **Responsible AI:** Treat list membership as a review signal requiring human judgment, not automatic evidence of need or an allocation entitlement.
- **Transferability:** The framework is relevant to survey, behavioral and organizational measurement problems, but this application is administrative district achievement research.

## 6. Provenance and research quality

Data source: [Stanford Education Data Archive 2025.2](https://doi.org/10.25740/np279jm6134) · [Official download portal](https://edopportunity.org/trends/data/downloads/).

The source archive contains 1,731,550 records; the analyzed copy's SHA-256 is:

`b14e35d4c8f25ffd1fe91f4d7fa10feb895ef9b6a0482f0f0de3cb04824e89de`

The original analysis reports 20/20 executed computational checks, including common-sample prediction validation, coefficient reproduction, list-count identities and state-omission accounting. This exhibit is based on saved analytical outputs, not an independent new rerun. The full 2025.2 technical documentation and codebook remain pending; no peer-review, prospective accuracy, causal identification, or demographic fairness certification is claimed. Only selected aggregate results and their visualizations are shared; no district-level source records, district rankings, predictions or full manuscript are released here.

[Return to project overview](README.md)
