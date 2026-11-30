# Lean Six Sigma Green Belt — Regression Analysis

## 1. Purpose

Evaluate the relationship between equipment failure flags and unplanned equipment downtime while accounting for systematic differences across manufacturing work centers.

This analysis extends the supplementary baseline hypothesis testing through ordinary least squares regression, work-center fixed effects, and cluster-robust standard errors.

## 2. Research Question

Does the association between equipment failure flags and increased unplanned equipment downtime remain statistically significant after accounting for work-center differences?

## 3. Analytical Environment

| Attribute | Description |
|---|---|
| Dataset | MFG-005 Synthetic Line Performance |
| Observations | 3,000 |
| Manufacturing work centers | 49 |
| Programming language | Python |
| Analysis platform | Google Colab |
| Statistical libraries | Statsmodels, SciPy, Pandas, NumPy |
| Regression method | Ordinary least squares |
| Fixed effects | Manufacturing work center |
| Standard errors | Work-center clustered |

## 4. Model Variables

| Variable | Classification | Description |
|---|---|---|
| downtime_unplanned_minutes | Dependent variable | Reported unplanned downtime |
| failure_binary | Independent variable | Binary equipment failure indicator |
| work_center_id | Fixed effect | Manufacturing work-center identifier |

### Binary Variable Encoding

- Equipment failure flag Yes = 1
- Equipment failure flag No = 0

## 5. Statistical Model

The regression model was specified as:

```text
Downtime(i,j) = β0 + β1 × Failure(i,j) + γ(j) + ε(i,j)
```

Where:

- i represents an individual manufacturing observation.
- j represents the manufacturing work center.
- β0 represents the intercept.
- β1 represents the estimated equipment failure association.
- γ(j) represents work-center fixed effects.
- ε(i,j) represents the residual error.

Work-center fixed effects account for systematic differences in average downtime between manufacturing work centers.

Cluster-robust standard errors account for potential dependence among observations within the same work center.

## 6. Statistical Hypotheses

### Null Hypothesis (H0)

After accounting for work-center differences, equipment failure flags are not positively associated with unplanned equipment downtime.

H0: β1 <= 0

### Alternative Hypothesis (H1)

After accounting for work-center differences, equipment failure flags are positively associated with unplanned equipment downtime.

H1: β1 > 0

### Statistical Parameters

- Significance level: 0.05
- Confidence level: 95%
- Hypothesis direction: One-sided

## 7. Data Eligibility and Validation

| Validation Metric | Result |
|---|---:|
| Total observations | 3,000 |
| Failure-flagged observations | 1,154 |
| Non-failure-flagged observations | 1,846 |
| Manufacturing work centers | 49 |
| Work centers containing both failure categories | 49 |
| Missing required measurements | 0 |

All manufacturing work centers contained both failure-flagged and non-failure-flagged observations.

This supported estimation of the equipment failure association using within-work-center variation.

## 8. Regression Results

| Statistical Metric | Result |
|---|---:|
| Equipment failure coefficient | 67.7991 |
| Cluster-robust standard error | 1.7310 |
| t-statistic | 39.1675 |
| One-sided p-value | 2.151126e-38 |
| Two-sided p-value | 4.302251e-38 |
| Two-sided 95% CI lower bound | 64.3187 |
| Two-sided 95% CI upper bound | 71.2795 |
| R-squared | 0.4247 |
| Adjusted R-squared | 0.4151 |
| Observations | 3,000 |
| Work-center clusters | 49 |

## 9. Statistical Decision

The one-sided p-value was substantially below the established significance level of 0.05.

Reject the null hypothesis.

Equipment failure flags remained statistically associated with increased unplanned equipment downtime after accounting for work-center fixed effects and within-work-center observation dependence through clustered standard errors.

## 10. Regression Coefficient Interpretation

The estimated equipment failure coefficient was 67.7991 minutes.

Within the fitted model, failure-flagged manufacturing records were associated with approximately 67.80 additional minutes of unplanned downtime after accounting for work-center differences.

The two-sided 95% confidence interval ranged from approximately 64.32 to 71.28 additional minutes.

The estimated coefficient represents a statistical association rather than an independently established causal effect.

## 11. Comparison With Unadjusted Hypothesis Testing

| Metric | Unadjusted Welch Analysis | Adjusted Regression |
|---|---:|---:|
| Estimated downtime difference | 67.8512 min | 67.7991 min |
| 95% CI lower bound | 64.5732 min | 64.3187 min |
| 95% CI upper bound | 71.1291 min | 71.2795 min |
| One-sided p-value | 4.439303e-248 | 2.151126e-38 |
| Work-center fixed effects | No | Yes |
| Cluster-robust standard errors | No | Yes |

### Coefficient Stability

| Comparison Metric | Result |
|---|---:|
| Absolute difference between estimates | 0.0521 min |
| Relative difference | Approximately 0.0768% |

The estimated downtime association changed minimally after accounting for work-center fixed effects.

The adjusted model also addressed potential within-work-center observation dependence through clustered standard errors.

These findings support the robustness of the observed association to the specific adjustment performed.

They do not establish robustness to all possible confounding variables.

## 12. Model Explanatory Performance

The regression model produced an R-squared value of 0.4247.

Approximately 42.47% of the observed variation in unplanned downtime was explained by the combined model containing equipment failure flags and work-center fixed effects.

The adjusted R-squared value was 0.4151.

The remaining variation may reflect additional operational factors, equipment conditions, maintenance practices, measurement variability, or other unmodeled influences.

R-squared does not establish predictive accuracy on unseen data or causal validity.

## 13. Reproducible Python Methodology

The following code reproduces the regression methodology using the validated capstone dataframe.

### 13.1 Prepare Regression Data

```python
import pandas as pd
import numpy as np
import statsmodels.formula.api as smf
from scipy import stats

analysis_df = capstone_df.copy(deep=True)

analysis_df["failure_binary"] = (
    analysis_df["equipment_failure_flag"]
    .astype(str)
    .str.strip()
    .str.lower()
    .map({"yes": 1, "no": 0})
)

regression_columns = [
    "downtime_unplanned_minutes",
    "failure_binary",
    "work_center_id"
]

regression_df = (
    analysis_df[regression_columns]
    .dropna()
    .copy()
)

assert len(regression_df) == 3000

assert (
    regression_df["work_center_id"].nunique()
    == 49
)

print("Observations:", len(regression_df))

print(
    "Work centers:",
    regression_df["work_center_id"].nunique()
)
```

### 13.2 Validate Within-Work-Center Variation

```python
within_center_variation = (
    regression_df
    .groupby("work_center_id")["failure_binary"]
    .nunique()
)

centers_with_both_groups = (
    within_center_variation == 2
).sum()

print(
    "Work centers containing both failure groups:",
    centers_with_both_groups
)

assert centers_with_both_groups == 49
```

### 13.3 Fit Fixed-Effects Regression

```python
model = smf.ols(
    formula=(
        "downtime_unplanned_minutes "
        "~ failure_binary + C(work_center_id)"
    ),
    data=regression_df
).fit(
    cov_type="cluster",
    cov_kwds={
        "groups": regression_df["work_center_id"],
        "use_correction": True,
        "df_correction": True
    },
    use_t=True
)

print(model.summary())
```

### 13.4 Extract Regression Results

```python
coefficient = model.params["failure_binary"]

standard_error = model.bse["failure_binary"]

t_statistic = model.tvalues["failure_binary"]

two_sided_p = model.pvalues["failure_binary"]

one_sided_p = (
    two_sided_p / 2
    if t_statistic >= 0
    else 1 - two_sided_p / 2
)

confidence_interval = (
    model.conf_int(alpha=0.05)
    .loc["failure_binary"]
)

regression_results = pd.DataFrame({
    "Metric": [
        "Failure coefficient",
        "Cluster-robust standard error",
        "t-statistic",
        "One-sided p-value",
        "Two-sided p-value",
        "95% CI lower bound",
        "95% CI upper bound",
        "R-squared",
        "Adjusted R-squared",
        "Observations",
        "Work-center clusters"
    ],
    "Result": [
        coefficient,
        standard_error,
        t_statistic,
        one_sided_p,
        two_sided_p,
        confidence_interval.iloc[0],
        confidence_interval.iloc[1],
        model.rsquared,
        model.rsquared_adj,
        int(model.nobs),
        regression_df["work_center_id"].nunique()
    ]
})

print(regression_results.to_string(index=False))
```

### 13.5 Compare Adjusted and Unadjusted Estimates

```python
unadjusted_difference = (
    regression_df.loc[
        regression_df["failure_binary"] == 1,
        "downtime_unplanned_minutes"
    ].mean()
    -
    regression_df.loc[
        regression_df["failure_binary"] == 0,
        "downtime_unplanned_minutes"
    ].mean()
)

absolute_difference = abs(
    unadjusted_difference - coefficient
)

relative_difference = (
    absolute_difference
    / abs(unadjusted_difference)
) * 100

print("Unadjusted difference:", unadjusted_difference)
print("Adjusted coefficient:", coefficient)
print("Absolute difference:", absolute_difference)
print("Relative difference (%):", relative_difference)
```

## 14. Engineering Implications

The regression findings support further investigation of:

- Mechanical equipment failure mechanisms.
- Electrical and control system faults.
- Equipment condition monitoring.
- Preventive maintenance scheduling.
- Standardized troubleshooting procedures.
- Maintenance response and repair preparedness.
- Reliability improvement across manufacturing work centers.

The analysis provides statistical evidence for prioritizing equipment reliability investigations.

It does not identify specific failed components or establish verified physical root causes.

## 15. Potential Future Model Enhancements

Future analysis could evaluate additional explanatory variables, including:

- Production shift.
- Equipment condition scores.
- Maintenance classification.
- Planned maintenance indicators.
- Operating exposure.
- Equipment age and utilization, where available.
- Environmental and operating conditions.
- Time-period effects.

Additional variables should be selected using engineering knowledge, measurement availability, and appropriate statistical reasoning.

Potential mediators, overlapping measurements, and variables recorded after equipment failure require careful evaluation before inclusion.

## 16. Statistical Limitations

- The dataset contains synthetic manufacturing observations.
- The regression is an observational baseline analysis.
- Work-center fixed effects do not eliminate all confounding.
- Cluster-robust standard errors do not correct model misspecification.
- Dependence between different work centers was not evaluated.
- Additional operational variables were not included.
- Predictive performance on unseen data was not evaluated.
- No physical equipment inspections were conducted.
- No post-improvement measurements are available.

The regression coefficient must not be interpreted as guaranteed recoverable downtime or verified improvement savings.

## 17. Conclusion

The fixed-effects regression analysis identified a statistically significant association between equipment failure flags and increased unplanned equipment downtime.

After accounting for work-center differences, failure-flagged manufacturing records were associated with approximately 67.80 additional minutes of downtime.

The adjusted estimate remained consistent with the unadjusted Welch's t-test result.

These findings strengthen the analytical justification for investigating mechanical and electrical equipment reliability, preventive maintenance practices, and standardized condition monitoring.

The results support evidence-based improvement planning without claiming verified causation or implemented operational improvements.
