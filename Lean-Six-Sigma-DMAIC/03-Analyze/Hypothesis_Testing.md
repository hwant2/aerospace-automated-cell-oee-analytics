# Lean Six Sigma Green Belt — Hypothesis Testing

## 1. Purpose

Evaluate whether equipment failure flags are statistically associated with increased unplanned equipment downtime within the synthetic aerospace manufacturing dataset.

This supplementary baseline analysis supports maintenance improvement prioritization and potential root cause investigation.

## 2. Research Question

Do manufacturing records containing an equipment failure flag exhibit significantly greater average unplanned downtime than records without an equipment failure flag?

## 3. Statistical Hypotheses

### Null Hypothesis (H0)

Average unplanned downtime among failure-flagged records is less than or equal to average unplanned downtime among non-failure-flagged records.

H0: Mean_failure <= Mean_no_failure

### Alternative Hypothesis (H1)

Average unplanned downtime among failure-flagged records is greater than average unplanned downtime among non-failure-flagged records.

H1: Mean_failure > Mean_no_failure

## 4. Statistical Testing Parameters

| Parameter | Value |
|---|---|
| Significance level | 0.05 |
| Confidence level | 95% |
| Hypothesis direction | One-sided |
| Total observations | 3,000 |
| Manufacturing work centers | 49 |
| Statistical environment | Python and Google Colab |
| Statistical libraries | SciPy, Pandas, NumPy |

## 5. Group Descriptive Statistics

| Statistic | Failure Flag: Yes | Failure Flag: No |
|---|---:|---:|
| Observations | 1,154 | 1,846 |
| Mean downtime (min) | 105.4113 | 37.5601 |
| Standard deviation (min) | 52.1283 | 28.4385 |
| Minimum (min) | 30.1000 | 0.0000 |
| First quartile (min) | 67.3500 | 15.6000 |
| Median (min) | 94.2000 | 33.1000 |
| Third quartile (min) | 131.0000 | 54.0750 |
| Maximum (min) | 330.1000 | 185.5000 |

Failure-flagged records exhibited substantially higher average and median unplanned downtime.

Failure flags identify manufacturing records associated with equipment failures and do not necessarily represent distinct failure events.

## 6. Levene's Test for Equality of Variances

### Purpose

Determine whether the two comparison groups exhibit equal population variances.

### Hypotheses

H0: Population variances are equal.

H1: Population variances are unequal.

### Results

| Statistical Metric | Result |
|---|---:|
| Levene's statistic | 278.2786 |
| P-value | 8.168445e-60 |
| Significance level | 0.05 |
| Statistical decision | Reject H0 |

### Interpretation

The test identified statistically significant differences in downtime variance between the two groups.

Welch's t-test was selected because it does not require equal population variances.

## 7. Welch's Independent-Samples t-Test

### Purpose

Evaluate whether average unplanned downtime is significantly greater among failure-flagged manufacturing records.

### Results

| Statistical Metric | Result |
|---|---:|
| Failure-flagged mean | 105.4113 min |
| Non-failure-flagged mean | 37.5601 min |
| Mean difference | 67.8512 min |
| Welch's t-statistic | 40.6008 |
| Degrees of freedom | 1587.6109 |
| One-sided p-value | 4.439303e-248 |
| Two-sided 95% CI lower bound | 64.5732 min |
| Two-sided 95% CI upper bound | 71.1291 min |
| Statistical decision | Reject H0 |

### Interpretation

Failure-flagged manufacturing records exhibited approximately 67.85 additional minutes of average unplanned downtime compared with non-failure-flagged records.

The one-sided p-value was substantially below the established significance level.

The unadjusted statistical comparison supports an association between equipment failure flags and increased unplanned downtime.

## 8. Mann-Whitney U Test

### Purpose

Evaluate whether failure-flagged downtime observations tend to be greater than non-failure-flagged observations using a nonparametric statistical method.

This supplementary test was selected because downtime distributions exhibited positive skewness.

### Results

| Statistical Metric | Result |
|---|---:|
| Mann-Whitney U statistic | 1,920,929 |
| One-sided p-value | 2.929528e-301 |
| Significance level | 0.05 |
| Statistical decision | Reject H0 |

### Interpretation

The nonparametric comparison provides additional evidence that failure-flagged observations tend to exhibit greater unplanned downtime.

The Mann-Whitney U test evaluates rank-based distribution differences rather than directly testing equality of arithmetic means.

The results are consistent with the direction of the Welch's t-test findings.

## 9. Practical Significance

| Performance Metric | Result |
|---|---:|
| Average downtime without failure flag | 37.5601 min |
| Average downtime with failure flag | 105.4113 min |
| Additional average downtime | 67.8512 min |
| Relative increase in average downtime | 180.65% |
| Failure-to-nonfailure downtime ratio | Approximately 2.81 |

### Relative Difference Calculation

Relative Increase (%) =

((Failure Mean - Nonfailure Mean) / Nonfailure Mean) × 100

Failure-flagged records exhibited approximately 2.81 times the average unplanned downtime of non-failure-flagged records.

The magnitude of the observed difference provides a practical basis for prioritizing equipment reliability investigations.

The observed difference should not be interpreted as recoverable downtime savings.

## 10. Reproducible Python Methodology

The following code reproduces the statistical testing methodology using the validated capstone dataframe.

### 10.1 Prepare Comparison Groups

```python
import pandas as pd
import numpy as np
from scipy import stats

analysis_df = capstone_df.copy(deep=True)

failure_flag = (
    analysis_df["equipment_failure_flag"]
    .astype(str)
    .str.strip()
    .str.lower()
)

failure_group = analysis_df.loc[
    failure_flag == "yes",
    "downtime_unplanned_minutes"
].dropna()

no_failure_group = analysis_df.loc[
    failure_flag == "no",
    "downtime_unplanned_minutes"
].dropna()

assert len(failure_group) == 1154
assert len(no_failure_group) == 1846

print("Failure-flagged observations:", len(failure_group))
print("Non-failure observations:", len(no_failure_group))

print("Failure mean:", failure_group.mean())
print("Non-failure mean:", no_failure_group.mean())
```

### 10.2 Levene's Test

```python
levene_result = stats.levene(
    failure_group,
    no_failure_group,
    center="median"
)

print("Levene statistic:", levene_result.statistic)
print("Levene p-value:", levene_result.pvalue)
```

### 10.3 Welch's t-Test

```python
welch_result = stats.ttest_ind(
    failure_group,
    no_failure_group,
    equal_var=False,
    alternative="greater"
)

print("Welch t-statistic:", welch_result.statistic)
print("Degrees of freedom:", welch_result.df)
print("One-sided p-value:", welch_result.pvalue)
```

### 10.4 Mann-Whitney U Test

```python
mann_whitney_result = stats.mannwhitneyu(
    failure_group,
    no_failure_group,
    alternative="greater",
    method="asymptotic"
)

print("Mann-Whitney U:", mann_whitney_result.statistic)
print("One-sided p-value:", mann_whitney_result.pvalue)
```

### 10.5 Mean Difference and Confidence Interval

```python
mean_failure = failure_group.mean()
mean_no_failure = no_failure_group.mean()

mean_difference = mean_failure - mean_no_failure

standard_error = np.sqrt(
    failure_group.var(ddof=1) / len(failure_group)
    +
    no_failure_group.var(ddof=1) / len(no_failure_group)
)

critical_value = stats.t.ppf(
    0.975,
    welch_result.df
)

ci_lower = (
    mean_difference
    - critical_value * standard_error
)

ci_upper = (
    mean_difference
    + critical_value * standard_error
)

relative_increase = (
    mean_difference / mean_no_failure
) * 100

downtime_ratio = (
    mean_failure / mean_no_failure
)

print("Mean difference:", mean_difference)
print("95% CI:", ci_lower, ci_upper)
print("Relative increase (%):", relative_increase)
print("Downtime ratio:", downtime_ratio)
```

## 11. Statistical Decision Summary

| Statistical Test | Purpose | Decision |
|---|---|---|
| Levene's test | Evaluate equal variances | Reject equal variances |
| Welch's t-test | Compare average downtime | Reject H0 |
| Mann-Whitney U test | Compare rank-based distributions | Reject H0 |

All three tests produced statistically significant results at the 0.05 significance level.

The Welch's and Mann-Whitney tests provide consistent directional evidence of greater downtime among failure-flagged observations.

These tests are supplementary exploratory baseline analyses.

## 12. Engineering Recommendations

The statistical findings support further investigation of:

- Mechanical equipment degradation.
- Electrical and control system faults.
- Preventive maintenance scheduling.
- Equipment condition monitoring.
- Maintenance response procedures.
- Standardized troubleshooting practices.
- Equipment failure documentation.

These recommendations represent investigation priorities rather than independently verified root causes.

## 13. Statistical Limitations

- The dataset contains synthetic manufacturing observations.
- Observations may be dependent within manufacturing work centers.
- Unadjusted statistical tests do not account for work-center clustering.
- Potential confounding variables remain.
- Statistical significance does not independently establish causation.
- Equipment failure flags and downtime may reflect related data-generation mechanisms.
- No physical equipment inspections were performed.
- No post-improvement measurements are available.

A subsequent regression analysis incorporates work-center fixed effects and clustered standard errors to evaluate the robustness of the observed association.

## 14. Conclusion

Hypothesis testing identified a statistically significant association between equipment failure flags and increased unplanned equipment downtime.

Failure-flagged records exhibited approximately 67.85 additional minutes of average downtime and approximately 180.65% greater average downtime than non-failure-flagged records.

Welch's t-test and the Mann-Whitney U test produced consistent directional findings.

These results support prioritizing equipment reliability and maintenance improvement investigations.

The primary post-improvement hypotheses remain untested because no improvement program has been implemented and no post-improvement measurements are available.
