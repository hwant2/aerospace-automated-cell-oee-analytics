# Lean Six Sigma Green Belt — Statistical Hypotheses

## 1. Purpose

Establish statistical hypotheses for evaluating unplanned equipment downtime, production achievement, product quality, and equipment failure relationships.

The primary hypotheses are intended to evaluate future post-improvement performance. Supplementary baseline hypotheses evaluate relationships within the existing synthetic manufacturing dataset.

## 2. Statistical Significance

- Significance level (alpha): 0.05
- Confidence level: 95%
- Primary hypothesis direction: One-sided
- Baseline sample size: 3,000 records
- Manufacturing work centers: 49

Reject the null hypothesis when the applicable p-value is below 0.05. Otherwise, fail to reject the null hypothesis.

## 3. Hypothesis 1 — Unplanned Equipment Downtime

### Research Question

Does the proposed condition-based preventive maintenance program reduce average unplanned equipment downtime?

### Null Hypothesis (H0)

Average post-improvement unplanned downtime is greater than or equal to average baseline unplanned downtime.

H0: Mean_post >= Mean_pre

### Alternative Hypothesis (H1)

Average post-improvement unplanned downtime is lower than average baseline unplanned downtime.

H1: Mean_post < Mean_pre

### Performance Criteria

| Metric | Value |
|---|---:|
| Baseline average downtime | 63.6602 min |
| Proposed reduction | 20% |
| Target average downtime | <=50.9282 min |

### Proposed Statistical Method

- One-sided Welch's t-test for independent observations, where appropriate.
- Nonparametric comparison when distributional assumptions are unsuitable.
- Cluster-aware analysis to account for repeated work-center observations.

Statistical significance alone does not demonstrate achievement of the 20% reduction target.

### Status

Pending post-improvement data collection.

## 4. Hypothesis 2 — Production Achievement

### Research Question

Does the proposed improvement increase production achievement?

### Null Hypothesis (H0)

Post-improvement aggregate production achievement is less than or equal to baseline aggregate production achievement.

H0: Achievement_post <= Achievement_pre

### Alternative Hypothesis (H1)

Post-improvement aggregate production achievement is greater than baseline aggregate production achievement.

H1: Achievement_post > Achievement_pre

### Performance Criteria

| Metric | Value |
|---|---:|
| Baseline production achievement | 65.2513% |
| Proposed target | >=80% |

### Proposed Statistical Method

- Bootstrap comparison of aggregate production achievement ratios.
- Work-center-aware resampling where appropriate.
- Confidence interval estimation for the difference in production achievement.

Production achievement is calculated using total actual production divided by total planned production.

It is not equivalent to overall equipment effectiveness (OEE).

### Status

Pending post-improvement data collection.

## 5. Hypothesis 3 — Product Quality

### Research Question

Does post-improvement product quality exceed the established good-unit rate threshold?

### Null Hypothesis (H0)

The post-improvement good-unit rate is less than or equal to 99.73%.

H0: Good_unit_rate_post <= 0.9973

### Alternative Hypothesis (H1)

The post-improvement good-unit rate is greater than 99.73%.

H1: Good_unit_rate_post > 0.9973

### Performance Criteria

| Metric | Value |
|---|---:|
| Baseline good-unit rate | 99.7277% |
| Proposed operational target | >=99.73% |

### Proposed Statistical Method

- One-sided proportion test, subject to applicable assumptions.
- Cluster-aware proportion analysis where observations are dependent.
- Confidence interval estimation for the post-improvement good-unit rate.

Meeting the operational target and statistically demonstrating performance above the threshold are separate evaluation criteria.

### Status

Pending post-improvement data collection.

## 6. Supplementary Baseline Hypothesis — Equipment Failure

### Research Question

Are equipment failure flags associated with increased unplanned equipment downtime?

### Null Hypothesis (H0)

Average downtime among failure-flagged records is less than or equal to average downtime among non-failure-flagged records.

H0: Mean_failure <= Mean_no_failure

### Alternative Hypothesis (H1)

Average downtime among failure-flagged records is greater than average downtime among non-failure-flagged records.

H1: Mean_failure > Mean_no_failure

### Baseline Results

| Metric | Result |
|---|---:|
| Failure-flagged records | 1,154 |
| Non-failure-flagged records | 1,846 |
| Average failure-flagged downtime | 105.4113 min |
| Average non-failure-flagged downtime | 37.5601 min |
| Unadjusted mean difference | 67.8512 min |
| Welch's t-statistic | 40.6008 |
| One-sided p-value | 4.439303e-248 |
| Unadjusted 95% confidence interval | 64.5732–71.1291 min |
| Work-center-adjusted difference | 67.7991 min |
| Adjusted one-sided p-value | 2.151126e-38 |
| Adjusted 95% confidence interval | 64.3187–71.2795 min |

### Statistical Decision

Reject the supplementary null hypothesis at the 0.05 significance level.

Equipment failure flags were statistically associated with increased unplanned downtime.

The adjusted regression model incorporated work-center fixed effects and work-center-clustered standard errors.

These findings do not independently establish causation.

## 7. Hypothesis Status Summary

| Hypothesis | Status |
|---|---|
| H1 — Unplanned downtime reduction | Pending |
| H2 — Production achievement improvement | Pending |
| H3 — Product quality threshold | Pending |
| Supplementary equipment failure hypothesis | Tested; null rejected |

## 8. Statistical Limitations

- Synthetic manufacturing dataset.
- Observational baseline analysis.
- Potential unmeasured confounding variables.
- Repeated observations within work centers.
- Unadjusted baseline tests may be affected by observation dependence.
- No actual improvement implementation.
- No post-improvement measurements.

## 9. Conclusion

The supplementary baseline hypothesis provides statistical evidence of an association between equipment failure flags and increased unplanned equipment downtime.

The three primary improvement hypotheses establish a framework for evaluating future implementation effectiveness.

No post-improvement statistical conclusions or verified operational improvements are claimed.
