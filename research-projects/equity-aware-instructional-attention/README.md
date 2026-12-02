# The Economics of Instructional Attention
### Explainable AI, Educational Equity, and Robotic Teacher Assistance

**Research domains:** Economics of Education · Educational Data Science · Institutional Research · Applied Econometrics · Responsible AI · EdTech · Human–AI Complementarity

**Working paper (2026) | Historical empirical benchmark and prospective evaluation framework**

Research by **Muhammad Siddique, PhD**, with **Dr. Dana Onayemi** identified in the manuscript as Research Advisor, Judson University, Illinois, USA.

[Research portfolio](https://muhammad-siddique-research.github.io/) · [Data documentation](https://www.statsmodels.org/v0.14.6/datasets/generated/star98.html) · [Evidence and replication notes](EVIDENCE.md)

> **Research premise:** Predicting educational disadvantage is not the same as identifying where scarce instructional attention produces the greatest learning benefit.

## Research overview

This study develops **Equity-Aware Instructional Attention Allocation (EIAA)**, a framework linking educational needs assessment to teacher-supervised resource decisions. It treats instructional attention as a scarce input into human capital formation and tests whether additional predictive complexity provides practical value for a capacity-constrained institutional review process.

The historical component combines robust econometrics and explainable machine learning using district-level mathematics attainment data. The prospective component specifies how a teacher-controlled software assistant and optional robotic embodiment could be evaluated separately. The research deliberately distinguishes conditional associations, retrospective prediction, and the causal value of an intervention.

| Empirical scope | Study design |
|---|---|
| 303 unified California school districts | 1998 STAR98 cross-section |
| 267,611 tested ninth graders represented in aggregate counts | District, not student, is the unit of analysis |
| 242 training / 61 held-out districts | Fixed seed-42 cross-sectional split |
| 25 outer validation folds | Five-fold nested validation repeated five times |

## Research questions and scholarly contribution

1. How does economic disadvantage relate to district mathematics attainment after adjustment for observed instructional characteristics?
2. Does the pupil–teacher ratio moderate the disadvantage–attainment gradient?
3. Can regularized or ensemble prediction outperform simple benchmarks, and does better prediction improve a fixed-capacity review queue?
4. How do feature availability and socioeconomic context influence prediction errors across district groups?
5. In a future randomized trial, does teacher-controlled software improve independent learning or reduce workload, and does physical embodiment add sufficient incremental value?

The distinctive contribution is the **prediction-to-review evaluation**: model selection based on aggregate error need not optimize the operational decision for which the model is intended. This distinction has implications for institutional research, algorithm procurement, education policy and the economics of technology adoption.

## Selected empirical results

![Predictive performance versus capacity-limited review performance](assets/decision-evidence.svg)

*Source: Working manuscript, Tables 3 and 6. These are manuscript-reported estimates; the project page is not an independent computational replication. Lower MAE is better; higher retrieval is better.*

### Econometric evidence

| Specification | Adjusted attainment difference per 10 percentage-point higher low-income share |
|---|---:|
| Core OLS, HC3 robust inference | −6.84 pp (95% CI: −7.50 to −6.18) |
| Expanded OLS, demographic sensitivity | −4.59 pp |
| Tested-enrollment-weighted least squares | −6.70 pp |
| OLS without college-preparatory participation | −7.23 pp |
| Fractional-logit average marginal derivative | −6.79 pp (95% parameter-simulation interval: −7.35 to −6.21) |

The core staffing interaction is −0.13 (95% CI: −0.43 to 0.18; p = .412). Its imprecision does not support the hypothesized moderation, but does not imply that staffing is irrelevant. These estimates are conditional associations, not causal effects.

### Predictive benchmarking

| Model | Training CV MAE (pp) | Held-out MAE (pp) | Held-out R² |
|---|---:|---:|---:|
| Mean-only baseline | 14.91 | 15.76 | −0.013 |
| Ridge regression | 8.03 | **7.07** | 0.795 |
| Random forest (training-selected) | **7.97** | 7.84 | 0.749 |
| Gradient boosting | 8.07 | 7.39 | 0.791 |

The random forest had the lowest training-CV MAE, while ridge achieved the lowest error in the fixed holdout. Permutation importance identified low-income share as the dominant predictive signal; importance is not a causal effect.

### Operational validation: Does improved prediction improve review?

| Ridge specification | Nested mean MAE (pp) | Mean bottom-quartile retrieval (recall@15) |
|---|---:|---:|
| Income only | 8.02 | **68.0%** |
| Full ridge | **7.80** | 67.7% |
| Without income | 12.68 | 41.3% |

The richer model improves mean MAE by 0.22 percentage points but does not improve mean recall in the illustrative 15-district review queue. This descriptive near-tie is not a formal equivalence test. A transparent, inexpensive comparator may be more defensible than additional complexity when the operational goal is prioritizing institutional review.

The equity audit also reports higher-disadvantage versus lower-disadvantage MAE of 9.41 versus 6.51 for the forest, compared with 7.45 versus 6.74 for ridge. These small-sample descriptive differences warrant further investigation, not a fairness certification.

## EIAA: From evidence to accountable decisions

```mermaid
flowchart TD
 A["Historical district benchmark"] --> B["Aggregate needs review"]
 B --> C["Prospective validation with current data"]
 C --> D["Teacher-controlled classroom evidence"]
 D --> E["Teacher review and approved scaffold"]
 E --> F["Independent learning assessment"]
 F --> G["Evaluate learning, time, access and cost"]
 G --> D
```

The district model is **not** an individual-student risk score. A future classroom system would use current, authorized formative evidence, communicate uncertainty, permit teacher overrides, and avoid biometric surveillance or autonomous educational placement.

## Institutional research and policy relevance

| Application | Proposed use |
|---|---|
| Institutional Research & Planning | Compare transparent evidence-based rules for aggregate needs review; audit the operational value of predictive models. |
| Educational Evaluation | Design measurable outcomes, preregister intervention comparisons, examine heterogeneity and implementation fidelity. |
| Learning Analytics & EdTech | Build teacher-facing, accessible formative feedback and decision-support tools that preserve professional authority. |
| Economics of Education & Public Policy | Assess resource constraints, incremental learning benefits, opportunity costs and equitable access. |
| Responsible AI | Document feature reliance, uncertainty, subgroup errors, data governance and human override requirements. |

Applications to contemporary schools or postsecondary institutions require new context-specific data and validation. The historical benchmark is not evidence about current institutions.

## Prospective research and evaluation

The manuscript proposes a staged cluster-randomized comparison:

| Arm | Intervention | Scientific purpose |
|---|---|---|
| A | Usual instruction | Comparator |
| B | Teacher-reviewed software support | Incremental effect of software versus usual instruction |
| C | Matched software plus robotic interaction | Incremental effect of embodiment versus software |

The primary outcome is unassisted endline mathematics achievement. Additional outcomes include net teacher time, accessibility, subgroup outcomes, implementation fidelity and incremental costs. Randomization, institutional review, privacy approval, power analysis, assessment design and analysis registration are future requirements, not completed milestones.

**Deployment criterion:** A technology should demonstrate meaningful incremental learning or efficiency gains at an acceptable cost without compromising independent learning, access or student privacy.

## Methods and reproducibility

- HC3-robust OLS, weighted least squares and fractional-response regression.
- Ridge, random forest and gradient boosting with training-only model tuning.
- Repeated nested cross-validation, feature ablation and held-out permutation importance.
- Capacity-limited retrieval and descriptive disadvantage-group error auditing.
- Prospective intention-to-treat, cluster-level inference and cost-effectiveness evaluation design.

The manuscript documents Python, Statsmodels, scikit-learn, pandas and NumPy; exact versions, seeds and data fingerprint are recorded in [EVIDENCE.md](EVIDENCE.md). The original replication archive is referenced by the manuscript but is not included in this public project entry. No runnable replication release or DOI is claimed here.

## Scientific limitations and publication status

STAR98 is a historical, aggregate cross-section without individual trajectories, longitudinal identifiers, observed AI exposure, robotic treatment, teacher time logs or implementation costs. The evaluation is internal and contemporaneous, not out-of-time forecasting. Historical hypotheses are exploratory and the prospective hypotheses are untested. The manuscript is a working paper, not a peer-reviewed publication.

The next steps are a contemporary source-data replication, a teacher-facing software feasibility study, and a preregistered randomized evaluation. Release of the full manuscript and original replication materials is subject to author approval and applicable data rights.

## Selected methodological and theoretical foundations

- Kleinberg et al. (2015). [Prediction policy problems](https://doi.org/10.1257/aer.p20151023).
- Kitagawa & Tetenov (2018). [Empirical welfare maximization methods for treatment choice](https://doi.org/10.3982/ECTA13288).
- Papke & Wooldridge (1996). [Econometric methods for fractional response variables](https://doi.org/10.1002/(SICI)1099-1255(199611)11:6%3C619::AID-JAE418%3E3.0.CO;2-1).
- Belpaeme et al. (2018). [Social robots for education: A review](https://doi.org/10.1126/scirobotics.aat5954).
- Roschelle et al. (2016). [Online mathematics homework increases student achievement](https://doi.org/10.1177/2332858416673968).

These references are drawn from the working manuscript.

---

**Research interests:** Educational Equity · Human Capital · Institutional Effectiveness · Learning Analytics · Explainable AI · Applied Econometrics · Evidence-Based Policy · Human–Robot Interaction

[Back to research profile](../../README.md)
