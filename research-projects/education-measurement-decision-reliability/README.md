# When Precision Misleads in Education

**Achievement Measurement, Machine Learning, and the Allocation of Instructional Review Across U.S. School Districts**

**Muhammad Siddique, PhD** | Computational Economics · Quantitative Social Science · Educational Measurement · Responsible AI

**Status:** Empirical working paper (December 2026); not peer-reviewed. Public research overview; the full author-use replication package is not hosted here.

## Research problem

Can highly correlated measures and accurate predictive models nevertheless produce materially different decisions under limited review capacity? This study integrates educational measurement, econometric inference, statistical learning and constrained decision evaluation to examine that question using authentic U.S. administrative education data. It distinguishes measurement disagreement, predictive performance and policy usefulness rather than treating them as interchangeable.

## Empirical architecture

| Component | Observed evidence |
|---|---:|
| Original SEDA district-year-subgroup records | 1,731,550 |
| Unique all-student district-year rows | 191,462 |
| Distinct administrative district identifiers | 15,903 |
| Observed assessment years | 2009–2019, 2022–2025 |
| Primary mathematics regression observations | 186,761 |
| 2025 matched mathematics estimator comparison | 9,516 districts |
| Common retrospective 2025 prediction sample | 9,022 districts |

Source: [Stanford Education Data Archive (SEDA 2025.2)](https://doi.org/10.25740/np279jm6134), annual administrative-district subgroup cohort-scale data. Counts describe different analytical units; assessment counts are not unique student enrollment.

## Research design and demonstrated competencies

| Research stage | Executed methods |
|---|---|
| Data engineering and integrity | Python-based archive ingestion, subgroup filtering, unique-key validation, missingness and coverage checks, SHA-256 provenance |
| Measurement science | Paired published OL/EB achievement estimates, rank agreement, absolute disagreement, assessment-volume stratification and alternative review capacities |
| Econometric inference | State-by-year and district/year fixed effects, state-clustered covariance, sensitivity to reported standard-error controls |
| Model diagnostics | Exact nested-regression coefficient decomposition; 50 leave-one-state-out estimations |
| Machine learning | Persistence and mean baselines, ridge regression, histogram gradient boosting, chronological validation and held-out permutation importance |
| Decision analytics | Bottom-tail retrieval, paired state-clustered loss/retrieval contrasts, 5%, 10%, 20% capacity sensitivity and alternate target rankings |
| Research quality assurance | 20/20 executed computational checks; separate source-documentation review pending |

## Research evidence gallery

[**Explore the technical research exhibit: figures, tables, mathematical framework and inferential insights**](RESEARCH_EVIDENCE.md)

![Estimator choice changes the review list](figures/review-turnover.svg)

*Figure 1. Review-slot replacement rates across subjects and capacities, 2025. Source: author calculations from SEDA 2025.2.*

![A precise association reverses with a standard-error control](figures/fixed-effects-sensitivity.svg)

*Figure 2. Log assessment-count coefficient sensitivity with 95% state-clustered intervals. Source: author calculations from SEDA 2025.2.*

The [full evidence exhibit](RESEARCH_EVIDENCE.md) includes four vector figures, five aggregate result tables, the mathematical definition of measurement and decision reliability, nested coefficient accounting, chronological ML evaluation, and capacity/target-specific retrieval contrasts. It provides the supporting evidence for the findings below while preserving the distinction between descriptive associations, prediction and causal identification.

## Mathematical framework

The study separates measurement agreement, econometric stability, and predictive decision performance.

**Measurement disagreement.** For district i and year t, compare the two published achievement estimates on their common scale:

```math
A_{it}=|Y_{it}^{(OL)}-Y_{it}^{(EB)}|.
```

**Capacity-constrained decision reliability.** The replacement rate measures the proportion of review slots that change when the achievement estimator changes:

```math
D_q=1-\frac{|\mathcal{Q}_{q}^{(OL)}\cap\mathcal{Q}_{q}^{(EB)}|}{K_q}.
```

At 10% mathematics review capacity, the observed replacement rate is 80/952 = 8.40%.

**Econometric specification.** The baseline model conditions on absolute OL achievement and state-by-year fixed effects:

```math
A_{it}=\beta C_{it}+\gamma|Y_{it}^{(OL)}|+\alpha_{g(i),t}+u_{it}.
```

Here, count enters as a logarithm. Adding a reported standard-error control yields the exact nested-regression coefficient identity:

```math
\hat{\beta}=\hat{\beta}_{P}+\hat{\delta}\hat{\pi},\qquad -0.02175730=0.00268499-0.02444229.
```

**Predictive accuracy versus priority retrieval.** Mean absolute error and lower-tail retrieval evaluate distinct aspects of model performance:

```math
\mathrm{MAE}=\frac{1}{n}\sum_{i=1}^{n}|Y_i-\hat{Y}_i|.
```

```math
\mathrm{Recall}_{q}=\frac{|\mathcal{B}_{q}\cap\widehat{\mathcal{B}}_{q}|}{K_q}.
```

The observed and predicted lower-tail lists are denoted by B and its predicted counterpart; K is the number of review slots. These equations describe measurement and retrospective decision simulations, not causal estimates or validated intervention effects. See the [full mathematical derivations and empirical results](RESEARCH_EVIDENCE.md).

## Selected empirical findings

### 1. Measurement agreement is not decision agreement

The 2025 mathematics estimators have a Spearman correlation of **0.9908**, yet replacing one estimator with the other replaces **80 of 952** bottom-decile review slots (8.40%). The lists share 872 districts; 160 districts change binary selection status. Mean absolute estimator disagreement is 0.0742 cohort-scale units in the lowest assessment-volume quartile and 0.0178 in the highest.

### 2. Statistical significance is not specification stability

On the common 186,761-row mathematics sample, the coefficient on log assessment count changes from **−0.021757** to **+0.002685** after adding the reported standard-error control. Exact nested-regression accounting attributes −0.024442 to the precision-related term. The identity is reproduced to floating-point tolerance, with the baseline and adjusted signs retained in all 50 state omissions. This is descriptive coefficient accounting, not a causal decomposition.

### 3. Prediction accuracy is not allocation effectiveness

| Model | MAE (lower is better) | Bottom-decile retrieval |
|---|---:|---:|
| Persistence | 0.09643 | 80.29% |
| Ridge regression | 0.09504 | 80.18% |
| Histogram gradient boosting | 0.09470 | 79.73% |

Boosting reduces MAE by 1.79% versus persistence but retrieves five fewer districts (720 versus 725 of 903) at the primary review capacity. Rankings change with capacity and target definition; paired state-clustered retrieval intervals include zero. No universal model superiority is established.

## Decision-oriented research contribution

The study illustrates a transparent evaluation sequence: validate the measurement, quantify model uncertainty, compare against strong baselines, audit the downstream decision, and document the consequences of changing assumptions. The proposed review workflow is a decision-support concept, not an evaluated intervention or funding formula. The same methodological questions are relevant to survey measurement, behavioral research, institutional evaluation and organizational analytics; this study itself uses administrative achievement data, not a survey experiment.

## Reproducibility and evidence boundaries

The author-use analytical package contains Python scripts, aggregate outputs, nine tables, six figures, and an executed QA record. The original data are not redistributed; obtain the appropriate release from the [official SEDA download portal](https://edopportunity.org/trends/data/downloads/) under its data-use terms. The source archive fingerprint identifies the analyzed copy, not a publisher-certified checksum. The exact release-specific technical PDF and codebook still require verification. Evaluation is retrospective, not a prospective forecast; findings are associations and decision simulations, not causal effects or demographic fairness certification. No district-level data, rankings, predictions, or manuscript are published on this page.

[Professional research portfolio](https://muhammad-siddique-research.github.io/) · [GitHub profile](https://github.com/muhammad-siddique-research)
