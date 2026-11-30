# Lean Six Sigma DMAIC — Analytical Reproducibility Report

**Author:** Harold Wanton  
**Project:** Reducing Unplanned Equipment Downtime in Aerospace Automated Manufacturing Cells Using Lean Six Sigma DMAIC  
**Revision:** 1.0  
**Analytical Validation Status:** Complete — No Unresolved Numerical Failures

---

## 1. Purpose

This document establishes the analytical reproducibility,
numerical validation, software environment, data integrity,
and methodological limitations of the Lean Six Sigma Green
Belt portfolio project.

The reproducibility audit was conducted in a separate Google
Colab notebook to independently recalculate the analytical
results presented throughout the DMAIC documentation.

The audit included:

- Source dataset integrity verification.
- Manufacturing baseline reproduction.
- Descriptive statistical analysis.
- Distribution and outlier analysis.
- Pareto analysis and downtime reconciliation.
- Statistical hypothesis testing.
- Work-center adjusted regression analysis.
- Pearson and Spearman correlation analysis.
- Maintenance performance analysis.
- Weighted improvement decision matrix validation.

The audit verifies computational reproducibility rather than
actual operational implementation effectiveness.

## 2. Dataset Source

The project uses the MFG-005 synthetic manufacturing line
performance dataset.

**Dataset repository:**

https://huggingface.co/datasets/xpertsystems/mfg005-sample

**Pinned dataset revision:**

427854b6ec8cddc3f929685d9efd58bfdc2a8af3

**Reproducible dataset URL:**

https://huggingface.co/datasets/xpertsystems/mfg005-sample/resolve/427854b6ec8cddc3f929685d9efd58bfdc2a8af3/mfg005_synthetic_line_performance.csv

The pinned source revision was successfully accessed during
the analytical reproducibility audit.

The dataset is synthetic and does not represent proprietary
employer manufacturing records.

## 3. Verified Dataset Characteristics

| Measurement | Verified Result |
|---|---:|
| Original records | 3,000 |
| Original variables | 118 |
| Analytical variables | 121 |
| Derived analytical variables | 3 |
| Manufacturing work centers | 49 |
| Duplicate records | 0 |
| Complete original variables | 117 |
| Original variables containing missing values | 1 |
| Total missing values | 2,340 |
| Overall original dataset completeness | 99.34% |
| Records retained for analysis | 3,000 |

All missing values were associated with the
`coolant_consumption_litres` variable.

This variable contained 78% missing observations and was
excluded from the relevant analytical calculations.

No manufacturing records were removed solely because of
missing coolant consumption measurements.

### 3.1 Derived Analytical Variables

| Variable | Calculation |
|---|---|
| production_achievement_pct | Actual production divided by planned production multiplied by 100 |
| good_unit_rate_pct | Good units divided by actual production multiplied by 100 |
| failure_binary | Binary encoding of the equipment failure flag |

Aggregate production and quality indicators were calculated
using ratios of summed quantities rather than unweighted
averages of individual record percentages.

## 4. Verified Software Environment

The following environment was observed during the completed
Google Colab reproducibility audit.

| Component | Observed Version |
|---|---|
| Python | 3.13.18 |
| Python implementation | CPython |
| Operating system | Linux |
| Architecture | x86_64 |
| pandas | 2.2.3 |
| numpy | 2.4.6 |
| scipy | 1.16.3 |
| statsmodels | 0.15.0 |
| matplotlib | 3.10.0 |
| seaborn | 0.13.2 |

These versions document the observed execution environment.

Availability of identical package builds and compatibility
in a separately provisioned environment have not been
independently verified.

## 5. Analytical Reproducibility Scope

| Stage | Analytical Component | Status |
|---:|---|---|
| 1 | Dataset integrity | PASS |
| 2 | Baseline manufacturing performance | PASS |
| 3 | Descriptive statistics | PASS |
| 4 | Distribution and outlier analysis | PASS |
| 5 | Pareto analysis and corrected downtime reconciliation | PASS |
| 6 | Statistical hypothesis testing | PASS |
| 7 | Work-center adjusted regression analysis | PASS |
| 8 | Pearson and Spearman correlation analysis | PASS |
| 9 | Maintenance and equipment condition performance | PASS |
| 10 | Weighted improvement decision matrix | PASS |

All ten analytical stages were completed.

The PASS designation for Stage 5 reflects the corrected
reconciliation methodology.

The PASS designation for Stage 9 reflects numerical
reproduction of the maintenance analyses, subject to the
variable inventory limitation described in Section 11.

## 6. Automated Validation Results

| Validation Component | Executed | Passed | Historical Superseded |
|---|---:|---:|---:|
| Dataset integrity | 4 | 4 | 0 |
| Baseline manufacturing performance | 14 | 14 | 0 |
| Descriptive statistics | 60 | 60 | 0 |
| Distribution and outlier analysis | 30 | 30 | 0 |
| Work-center Pareto analysis | 66 | 66 | 0 |
| Original category Pareto and reconciliation | 55 | 50 | 5 |
| Corrected reconciliation validation | 14 | 14 | 0 |
| Hypothesis testing | 33 | 33 | 0 |
| Regression analysis | 29 | 29 | 0 |
| Correlation analysis | 96 | 96 | 0 |
| Maintenance performance analysis | 179 | 179 | 0 |
| Weighted decision matrix | 114 | 114 | 0 |
| **Total** | **694** | **689** | **5** |

### 6.1 Final Audit Summary

| Measurement | Result |
|---|---:|
| Analytical stages completed | 10/10 |
| Automated checks executed | 694 |
| Successful automated checks | 689 |
| Historical superseded checks | 5 |
| Historical cumulative pass rate | 99.28% |
| Unresolved numerical failures | 0 |

The five historical reconciliation failures are retained
to preserve analytical transparency and revision history.

All corrected reconciliation validation checks passed.

Supplementary manual inventory reviews and exploratory
diagnostic calculations are excluded from the automated
validation totals.

## 7. Reproduced Manufacturing Performance

| Performance Indicator | Reproduced Result |
|---|---:|
| Planned production | 2,219,673 units |
| Actual production | 1,448,365 units |
| Good units produced | 1,444,421 units |
| Defective units produced | 3,944 units |
| Production shortfall | 771,308 units |
| Aggregate production achievement | 65.2513% |
| Aggregate good-unit rate | 99.7277% |
| Aggregate defect rate | 0.2723% |
| Total unplanned downtime | 190,980.6634 min |
| Average unplanned downtime | 63.6602 min |
| Average reported MTTR | 17.3336 min |
| Average reported MTBF | 198.6275 min |
| Failure-flagged records | 1,154 |
| Failure-flagged record proportion | 38.4667% |

Production achievement is not equivalent to overall
equipment effectiveness (OEE).

Failure-flagged records are not necessarily distinct
physical equipment failure events.

## 8. Reproduced Statistical and Engineering Findings

### 8.1 Pareto Analysis

Mechanical and electrical downtime categories accounted
for 126,700.80 minutes, representing 68.3939% of
categorized downtime.

The three largest downtime categories accounted for
80.9063% of categorized downtime.

At the work-center level, 37 of 49 work centers were
required to reach approximately 80% of total unplanned
downtime.

The conventional 80/20 concentration pattern was not
supported at the work-center level.

### 8.2 Statistical Hypothesis Testing

| Measurement | Reproduced Result |
|---|---:|
| Failure-flagged mean downtime | 105.4113 min |
| Non-failure mean downtime | 37.5601 min |
| Unadjusted mean difference | 67.8512 min |
| Welch t-statistic | 40.6008 |
| Welch one-sided p-value | 4.439303e-248 |
| Mann-Whitney U statistic | 1,920,929 |
| Mann-Whitney one-sided p-value | 2.929528e-301 |
| Mean difference 95% CI lower bound | 64.5732 min |
| Mean difference 95% CI upper bound | 71.1291 min |

The supplementary baseline null hypothesis was rejected at
the 0.05 significance level.

These results establish statistical association within
the synthetic dataset rather than physical causation.

### 8.3 Work-Center Adjusted Regression

The regression model used work-center fixed effects
and work-center clustered standard errors.

Model specification:

    downtime_unplanned_minutes ~
    failure_binary + C(work_center_id)

| Measurement | Reproduced Result |
|---|---:|
| Observations | 3,000 |
| Work-center clusters | 49 |
| Adjusted failure coefficient | 67.7991 min |
| Clustered standard error | 1.7310 |
| t-statistic | 39.1675 |
| Two-sided p-value | 4.302251e-38 |
| 95% CI lower bound | 64.3187 min |
| 95% CI upper bound | 71.2795 min |
| R-squared | 0.4247 |
| Adjusted R-squared | 0.4151 |

Failure-flagged records remained associated with
approximately 67.80 additional minutes of downtime
after accounting for work-center differences.

Other potential confounding variables remain unadjusted.

### 8.4 Correlation Analysis

| Relationship With Unplanned Downtime | Pearson | Spearman |
|---|---:|---:|
| Production achievement | -0.6891 | -0.6232 |
| Good-unit rate | -0.1579 | -0.1301 |
| Reported MTTR | 0.5149 | 0.6598 |
| Reported MTBF | -0.6476 | -0.8215 |
| Equipment failure | 0.6435 | 0.6771 |

All published Pearson and Spearman matrix coefficients
were reproduced to four decimal places.

Correlation coefficients do not establish causation.

### 8.5 Planned Maintenance Performance

| Measurement | Planned Flag: Yes | Planned Flag: No |
|---|---:|---:|
| Records | 250 | 2,750 |
| Average downtime | 47.6896 | 65.1121 |
| Average reported MTBF | 252.2268 | 193.7548 |
| Failure proportion | 33.2000% | 38.9455% |
| Production achievement | 67.9017% | 65.0195% |

Reproduced comparative findings:

- 26.7577% lower average downtime.
- 30.1783% higher average reported MTBF.
- 5.7455 percentage points lower failure proportion.
- 2.8822 percentage points higher production achievement.

These comparisons describe observed differences between
baseline groups rather than implemented improvements.

### 8.6 Equipment Condition Performance

| Condition Group | Records | Average Downtime |
|---|---:|---:|
| Score <= 4 | 86 | 148.9449 min |
| Score > 4 to 6 | 1,455 | 70.3157 min |
| Score > 6 to 8 | 1,403 | 52.4592 min |
| Score > 8 | 56 | 40.3875 min |

The highest condition group exhibited 72.8843% lower
average downtime than the lowest condition group.

The extreme groups contain relatively few observations.

The condition score thresholds represent analytical
groupings rather than manufacturer-approved equipment
acceptance criteria.

### 8.7 Weighted Improvement Decision Matrix

| Rank | ID | Improvement Alternative | Score |
|---:|---|---|---:|
| 1 | I01 | Condition-based preventive maintenance | 4.55 |
| 2 | I03 | Standardized troubleshooting | 4.45 |
| 3 | I02 | Mechanical and electrical inspections | 4.40 |
| 4 | I06 | Improved downtime reporting | 4.00 |
| 5 | I05 | Operator inspection and training | 3.70 |
| 6 | I04 | Critical spare parts optimization | 3.30 |

All 36 original ratings, six evaluation weights,
36 weighted contributions, six final scores,
and six rankings were successfully validated.

A separate matrix multiplication calculation reproduced
the weighted scores.

The selected improvement alternative remains standardized
condition-based preventive maintenance.

The ratings represent preliminary engineering judgments,
not independently verified implementation effectiveness.

## 9. Numerical Precision Correction

The analytical reproducibility audit identified
floating-point precision effects at the inclusive
0.1-minute downtime reconciliation tolerance boundary.

Direct comparison of unrounded floating-point differences
could classify mathematically equivalent boundary values
inconsistently.

The corrected methodology rounds record-level differences
to eight decimal places before applying the tolerance.

### 9.1 Corrected Classification Method

```python
reported = analysis_df["downtime_unplanned_minutes"]

categorized = analysis_df[
    [
        "downtime_category_mechanical",
        "downtime_category_electrical",
        "downtime_category_tooling",
        "downtime_category_material",
        "downtime_category_operator",
        "downtime_category_quality_hold"
    ]
].sum(axis=1)

difference = (reported - categorized).round(8)

within_tolerance = difference.abs() <= 0.1

underreported_categories = difference > 0.1

overreported_categories = difference < -0.1
```

An alternative epsilon-adjusted comparison produced
the same corrected classification counts.

### 9.2 Historical and Corrected Results

| Measurement | Original Published | Corrected |
|---|---:|---:|
| Records within tolerance | 2,609 | 2,958 |
| Records outside tolerance | 391 | 42 |
| Underreported category records | 189 | 38 |
| Overreported category records | 202 | 4 |
| Reconciliation compliance | 86.97% | 98.60% |
| Net downtime discrepancy | 5,728.9634 | 5,728.9634 |

The fresh unrounded reproduction produced 2,605 records
within tolerance and 395 outside tolerance.

The exact cause of the small difference between the
original published unrounded counts and the fresh
unrounded reproduction was not independently established.

Floating-point boundary effects were confirmed.

### 9.3 Corrected Validation Results

| Measurement | Result |
|---|---:|
| Corrected validation checks | 14 |
| Passed | 14 |
| Failed | 0 |
| Corrected reconciliation compliance | 98.60% |
| Proposed compliance target | 99.00% |
| Remaining compliance gap | 0.40 percentage points |
| Required compliant records at comparable exposure | 2,970 |
| Additional compliant records required | 12 |

The numerical correction does not represent a physical
equipment reliability improvement or actual reduction
in manufacturing downtime.

The original preliminary improvement ratings were
retained to preserve the approved evaluation framework.

## 10. Numerical Validation Tolerances

Validation tolerances were selected according to the
published precision and analytical measurement type.

| Validation Type | Method |
|---|---|
| Record counts and identifiers | Exact comparison |
| Most four-decimal numerical references | Absolute tolerance of 0.0001 |
| Two-decimal comparative percentages | Absolute tolerance of 0.005 percentage points |
| Weighted decision calculations | Absolute tolerance of 1e-10 |
| Statistical p-values | Relative tolerance where applicable |
| Downtime reconciliation | Eight-decimal rounding before inclusive 0.1-minute comparison |

### 10.1 Minor Precision Observations

The relative difference between the unadjusted and
adjusted regression coefficients reproduced as
approximately 0.0767%, compared with the originally
published 0.0768%.

The absolute difference between Pearson and Spearman
production-achievement correlations reproduced as
approximately 0.0660, compared with the published 0.0659.

These minor numerical differences were evaluated using
documented validation tolerances and did not change
the substantive analytical conclusions.

## 11. Outstanding Methodological Limitations

### 11.1 Maintenance Variable Inventory

The original maintenance analysis documented
27 relevant variables.

The narrower keyword-based reproduction identified
11 candidate variables.

The complete original 118-variable dataset inventory
was subsequently reviewed.

All variables required for the reproduced maintenance
calculations were available and complete.

However, the exact original selection methodology
for all 27 relevant variables was not independently
reconstructed.

This limitation does not invalidate the reproduced
maintenance calculations but remains an outstanding
documentation observation.

### 11.2 Synthetic Data

The dataset represents synthetic manufacturing
operations.

Observed relationships may reflect the underlying
synthetic data generation methodology.

### 11.3 Statistical Limitations

- Observational relationships do not establish causation.
- Some analytical variables share underlying inputs.
- Not all potential confounding variables were controlled.
- Unadjusted statistical comparisons may be affected by
  work-center clustering.
- Extreme equipment condition groups have small samples.
- Physical equipment failure mechanisms remain unverified.

### 11.4 Implementation Limitations

- No actual maintenance intervention was implemented.
- No post-improvement dataset was collected.
- No operational performance improvement was verified.
- No actual financial savings were established.
- Improvement ratings remain preliminary judgments.
- Safety and quality approvals remain mandatory.

### 11.5 Environment and Presentation Limitations

The software versions document the observed execution
environment.

Installation of identical dependencies in a separate
environment has not been independently verified.

Numerical validation does not constitute comprehensive
visual inspection of every generated chart.

## 12. Reproduction Procedure

The analytical workflow should be reproduced in the
following sequence:

1. Establish a compatible Python environment.
2. Review the observed package versions in Section 4.
3. Load the dataset using the pinned source URL.
4. Verify the original 3,000-by-118 dataset dimensions.
5. Validate required analytical variables.
6. Create the three derived analytical variables.
7. Reproduce baseline manufacturing performance.
8. Execute descriptive and distribution analyses.
9. Execute Pareto and corrected reconciliation analyses.
10. Reproduce statistical hypothesis testing.
11. Reproduce the work-center adjusted regression.
12. Reproduce Pearson and Spearman correlations.
13. Reproduce maintenance and condition analyses.
14. Reproduce the weighted decision matrix.
15. Compare results against the documented references.
16. Record numerical discrepancies and limitations.

The analytical validation notebook was executed in
Google Colab.

Publication of the standalone notebook and dependency
documentation is tracked separately from this report.

## 13. Related Project Documentation

### Analyze Phase

- [Descriptive Statistics](03-Analyze/Descriptive_Statistics.md)
- [Distribution and Outlier Analysis](03-Analyze/Distribution_and_Outlier_Analysis.md)
- [Pareto Analysis](03-Analyze/Pareto_Analysis.md)
- [Hypothesis Testing](03-Analyze/Hypothesis_Testing.md)
- [Regression Analysis](03-Analyze/Regression_Analysis.md)
- [Correlation Analysis](03-Analyze/Correlation_Analysis.md)
- [Maintenance Performance Analysis](03-Analyze/Maintenance_Performance_Analysis.md)
- [Root Cause Analysis](03-Analyze/Root_Cause_Analysis.md)

### Improve and Control Phases

- [Improvement Alternatives](04-Improve/List_of_Possible_Improvements.md)
- [Control Plan](05-Control/Control_Plan.md)

### Project Reports

- [Executive Summary](Reports/Executive_Summary.md)
- [Final Project Report](Reports/Final_Project_Report.md)
- [Lessons Learned](Reports/Lessons_Learned.md)

### Project Navigation

- [Lean Six Sigma DMAIC Portfolio](README.md)
- [Main Aerospace Manufacturing Analytics Portfolio](../README.md)

## 14. Conclusion

The analytical reproducibility audit successfully
completed all ten planned analytical stages.

A total of 694 automated checks were executed, with
689 successful results and five historical reconciliation
checks superseded by a corrected numerical methodology.

No unresolved numerical validation failures remain.

The audit reproduced the principal manufacturing,
statistical, reliability, maintenance, and improvement
prioritization findings presented throughout the
Lean Six Sigma DMAIC portfolio.

The documented precision correction, methodological
limitations, and software environment provide a
transparent record of analytical reproducibility.

The project demonstrates applied statistical analysis,
industrial maintenance analytics, reliability
assessment, structured problem solving, and technical
documentation using synthetic manufacturing data.

## 15. Revision History

| Revision | Description |
|---|---|
| 1.0 | Initial analytical reproducibility report documenting ten completed analytical stages, 694 automated checks, corrected downtime reconciliation, observed software environment, and methodological limitations. |
