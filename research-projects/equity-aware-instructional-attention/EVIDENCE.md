# Evidence scope and reproducibility

This record documents the evidence presented in the supplied 2026 working manuscript, *The Economics of Instructional Attention: Explainable AI, Educational Equity, and Robotic Teacher Assistance*. It is an evidence summary, not an independent reproduction.

## Source and unit of analysis

- [Statsmodels STAR98 documentation (0.14.6)](https://www.statsmodels.org/v0.14.6/datasets/generated/star98.html)
- 1998 historical cross-section; 303 unified California districts; 267,611 tested ninth graders represented by aggregate counts.
- Outcome: percentage of tested ninth graders above the national mathematics median, not a statewide proficiency or pass rate.
- No individual-level records, treatment assignment, AI usage, teacher workload, or robot efficacy outcomes.

## Manuscript-reported computational provenance

| Item | Reported value |
|---|---|
| Python | 3.13.5 |
| Statsmodels | 0.14.6 |
| scikit-learn | 1.8.0 |
| pandas | 2.2.3 |
| NumPy | 2.3.5 |
| Original split seed | 42 |
| Repeated outer validation seed | 2026 |
| Loaded CSV SHA-256 | 27da26dbbfe1c891d50eaff97c94fea873ab48ad7da1bdd07e2f1a22e20b84ef |

The manuscript describes executing analysis.py, extension.py and robustness.py in that order with requirements.txt, exact split indices, model outputs and regenerated figures. Those original scripts and archive were not supplied with this project update and are not represented as publicly available. Data should be loaded from Statsmodels rather than redistributed until rights are confirmed. The fingerprint above is transcribed, not recalculated.

## Claim register

| Claim | Manuscript location | Scope |
|---|---|---|
| Low-income gradient −6.84 pp (95% CI −7.50, −6.18) | Table 2, section 4.2 | Adjusted district association |
| Fractional-logit derivative −6.79 pp | Section 4.2 | Model-based sensitivity |
| Ridge holdout MAE 7.07 pp | Table 3 | Fixed cross-sectional holdout |
| Full versus income-only ridge mean MAE 7.80 vs 8.02 | Table 6 | Repeated nested internal validation |
| Full versus income-only retrieval 67.7% vs 68.0% | Table 6 | Descriptive review-queue comparison, not equivalence |
| Software/robot evaluation | Section 5.3; Appendix B | Prospective protocol, no realized effect |

No DOI, independent external validation, published peer review, deployed assistant, or proven treatment benefit is asserted. The complete manuscript and reproduction materials should be released only after applicable author approvals and data-use checks.
