# AI Model Risk Validation Report

## Executive Summary

- ROC-AUC is 0.7933, with a Gini coefficient of 0.5866. These metrics describe borrower ranking performance within the evaluated sample.
- The model underpredicts defaults in the evaluated sample, with a predicted-minus-observed PD difference of -8.32 percentage points.
- Underprediction occurs in 10 of 10 evaluated borrower risk groups.
- The bootstrap PD error interval [-9.69, -6.97] pp provides evidence of aggregate underprediction, subject to the bootstrap assumptions.
- The score PSI is 0.4836.
- credit_score exhibits the largest measured CSI (0.5227). Distributional changes alone do not establish causation.

## Validation Scope

**Model:** Logistic regression PD model

**Dataset:** Synthetic stressed credit portfolio

**Sample size:** 3000

**Objective:** 
Perform a comprehensive model validation covering:

- Discrimination
- Calibration
- Calibration curve
- Statistical uncertainty
- Population and characteristic stability
- Relevant supervisory guidance on outcomes analysis
  and ongoing model monitoring


**Execution status:** finished

## Quantitative Evidence

| Metric | Result |
|---|---|
| Dataset type | Synthetic stressed credit portfolio |
| Sample size | 3000 |
| Number of defaults | 765 |
| Execution status | finished |
| Data quality | Passed |
| Data quality issues | None detected |
| ROC-AUC | 0.7933 |
| Gini coefficient | 0.5866 |
| KS statistic | 0.4346 |
| Brier score | 0.15556 |
| Same-sample baseline Brier | 0.18998 |
| Observed default rate | 25.50% |
| Average predicted PD | 17.18% |
| Predicted minus observed | -8.32 pp |
| Sample-level direction | Underprediction |
| Calibration risk groups | 10 |
| Weighted absolute calibration gap | 8.32 pp |
| auc 95% CI | [0.7742, 0.8121] |
| brier_score 95% CI | [0.1461, 0.1649] |
| pd_gap_pp 95% CI | [-9.6891, -6.9739] pp |

## Population and Characteristic Stability

| Metric | Stability Index |
|---|---|
| Score PSI | 0.4836 |
| CSI - credit_score | 0.5227 |
| CSI - debt_to_income | 0.3388 |
| CSI - utilization | 0.4036 |
| CSI - prior_delinquencies | 0.0375 |

## Supervisory Guidance Assessment

SR 26-2 addresses outcomes analysis, ongoing model monitoring, performance deterioration, and potential model recalibration or redevelopment as follows:

Outcomes analysis compares model outputs to real-world outcomes to assess model performance relative to its objectives and business use. It can take various forms, including back-testing, outlier analysis, or monitoring activities, and may identify material errors or persistent deviations beyond established performance thresholds. When such deviations occur, model adjustment, recalibration, or redevelopment may be warranted. In models that rely substantially on expert judgment, quantitative outcomes analysis helps evaluate the quality of that judgment [S1].

Ongoing model monitoring evaluates whether a model is performing as expected in light of changes in products, exposures, client behavior, data relevance, or market conditions. If a model no longer performs as expected, it may warrant overlays, adjustments, or redevelopment, depending on the banking organization’s model risk management policy [S2].

Performance deterioration is recognized as a key indicator that may require action. Validation helps identify such deterioration over time and informs judgments about acceptable performance ranges. When performance deviates meaningfully from expectations, banking organizations generally consider whether model adjustments, recalibration, or redevelopment are warranted [S3].

Thus, SR 26-2 establishes that outcomes analysis and ongoing monitoring are integral to detecting performance issues, and that when such issues arise—particularly persistent deviations or deterioration—banks should evaluate whether recalibration or redevelopment is appropriate, guided by their model risk management policies [S1][S2][S3].


### Retrieved Sources


- **S1:** SR 26-2, page 9. [Source PDF](https://www.federalreserve.gov/supervisionreg/srletters/SR2602a1.pdf#page=9) — Cited.

- **S2:** SR 26-2, page 9. [Source PDF](https://www.federalreserve.gov/supervisionreg/srletters/SR2602a1.pdf#page=9) — Cited.

- **S3:** SR 26-2, page 7. [Source PDF](https://www.federalreserve.gov/supervisionreg/srletters/SR2602a1.pdf#page=7) — Cited.

- **S4:** SR 26-2, page 8. [Source PDF](https://www.federalreserve.gov/supervisionreg/srletters/SR2602a1.pdf#page=8) — Retrieved but not cited.


Note: Citation identifiers were checked. Semantic verification of individual claims requires further review.

## Limitations

- Results are specific to the supplied portfolio.

- Synthetic data cannot establish real-world model performance.

- Bootstrap intervals assume independent observations and a fixed fitted model.

- Stability indices do not establish causation.

- No institution-specific acceptance criteria have been supplied.

- LLM-generated research requires human review.

## Recommended Follow-Up

- Validate performance on representative, independent borrower data.

- Investigate calibration deterioration and consider recalibration if supported by further validation.

- Investigate changes in borrower characteristics and default behavior.

- Establish institution-specific monitoring thresholds and escalation procedures.

## Execution Audit Trail

1. `evaluate_data_quality`

2. `evaluate_discrimination`

3. `evaluate_calibration`

4. `evaluate_calibration_curve`

5. `evaluate_uncertainty`

6. `evaluate_stability`

7. `research_guidance`

## Conclusion

This report provides analytical evidence and supervisory research for independent model risk review. It does not constitute model approval or a regulatory compliance determination.