# Lean Six Sigma Green Belt — Distribution and Outlier Analysis

## 1. Purpose

Evaluate manufacturing performance distributions and identify statistically unusual observations using histograms, box plots, and the interquartile range (IQR) method.

The objective is to identify potential equipment reliability and production performance concerns without unnecessarily removing valid manufacturing observations.

## 2. Analytical Scope

| Attribute | Description |
|---|---|
| Dataset | MFG-005 Synthetic Line Performance |
| Manufacturing records | 3,000 |
| Work centers | 49 |
| Analysis platform | Google Colab |
| Programming language | Python |
| Libraries | Pandas, NumPy, Matplotlib |
| Outlier detection method | 1.5 × IQR |

## 3. Variables Evaluated

- Unplanned equipment downtime
- Production achievement
- Good-unit rate
- Reported mean time to repair (MTTR)
- Reported mean time between failures (MTBF)

## 4. Statistical Methodology

### Interquartile Range

IQR = Q3 - Q1

### Lower Outlier Fence

Lower Fence = Q1 - (1.5 × IQR)

### Upper Outlier Fence

Upper Fence = Q3 + (1.5 × IQR)

Observations below the lower fence or above the upper fence were classified as potential statistical outliers.

Statistical outliers were not automatically classified as measurement errors.

## 5. Outlier Detection Results

| Metric | Lower Fence | Upper Fence | Lower Outliers | Upper Outliers | Total Outliers | Percentage |
|---|---:|---:|---:|---:|---:|---:|
| Unplanned downtime | -66.9000 | 180.3000 | 0 | 105 | 105 | 3.50% |
| Production achievement | 27.3678 | 104.6442 | 31 | 0 | 31 | 1.03% |
| Good-unit rate | 97.8234 | 100.9874 | 54 | 0 | 54 | 1.80% |
| Reported MTTR | -3.5375 | 36.5625 | 0 | 117 | 117 | 3.90% |
| Reported MTBF | -116.3500 | 442.4500 | 0 | 341 | 341 | 11.37% |

Outlier counts are calculated independently for each variable.

Individual manufacturing records may contain outliers in multiple variables. Therefore, the counts should not be combined to estimate the number of unique affected records.

## 6. Distribution Analysis

### 6.1 Unplanned Equipment Downtime

- Mean: 63.6602 minutes
- Median: 52.6000 minutes
- Maximum: 330.1000 minutes
- Skewness: 1.4068
- Upper outliers: 105

The right-skewed distribution indicates that a subset of manufacturing observations experienced substantially higher downtime.

These observations represent potential opportunities for equipment failure investigation and maintenance improvement.

### 6.2 Production Achievement

- Mean: 65.4626%
- Median: 66.7896%
- Minimum: 3.0556%
- Skewness: -0.5059
- Lower outliers: 31

The lower outliers identify manufacturing observations with unusually poor production achievement.

Potential contributing factors require further investigation through downtime, reliability, and operational analysis.

### 6.3 Good-Unit Rate

- Mean: 99.3623%
- Median: 99.6476%
- Minimum: 90.0000%
- Skewness: -2.8822
- Lower outliers: 54

The distribution is strongly left-skewed, indicating generally high record-level quality performance with a subset of lower-performing observations.

These observations support continued quality monitoring and investigation.

### 6.4 Mean Time to Repair

- Mean: 17.3336 minutes
- Median: 15.9000 minutes
- Maximum: 138.0000 minutes
- Skewness: 2.2141
- Upper outliers: 117

The strongly right-skewed distribution indicates substantial variability in reported repair times.

Potential improvement opportunities include standardized troubleshooting, maintenance procedures, and repair preparedness.

### 6.5 Mean Time Between Failures

- Mean: 198.6275 minutes
- Median: 147.9000 minutes
- Maximum: 479.8000 minutes
- Skewness: 1.0042
- Upper outliers: 341

Higher MTBF values generally indicate more favorable equipment reliability.

Although 341 observations exceeded the upper IQR fence, these observations were not automatically considered undesirable or erroneous.

## 7. Data Retention Decision

All 3,000 manufacturing records were retained.

The following considerations supported this decision:

- Required measurement variables contained no missing values.
- Selected numeric measurements passed nonnegative value checks.
- Production quantity reconciliation identified no errors.
- Extreme observations may represent meaningful manufacturing performance variation.
- Removing high downtime observations could understate equipment reliability concerns.
- Removing low production or quality observations could overstate manufacturing performance.
- High MTBF observations may represent favorable reliability conditions.

Statistical unusualness alone was not considered sufficient justification for record exclusion.

## 8. Reproducible Python Methodology

The following code reproduces the outlier detection methodology using the validated capstone dataframe.

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

analysis_df = capstone_df.copy(deep=True)

analysis_df["production_achievement_pct"] = (
    analysis_df["actual_production_quantity"]
    / analysis_df["planned_production_quantity"]
) * 100

analysis_df["good_unit_rate_pct"] = (
    analysis_df["good_units_produced"]
    / analysis_df["actual_production_quantity"]
) * 100

metrics = [
    "downtime_unplanned_minutes",
    "production_achievement_pct",
    "good_unit_rate_pct",
    "mttr_minutes",
    "mtbf_minutes"
]

outlier_results = []

for metric in metrics:

    values = analysis_df[metric].dropna()

    q1 = values.quantile(0.25)
    q3 = values.quantile(0.75)
    iqr = q3 - q1

    lower_fence = q1 - (1.5 * iqr)
    upper_fence = q3 + (1.5 * iqr)

    lower_outliers = (values < lower_fence).sum()
    upper_outliers = (values > upper_fence).sum()

    total_outliers = lower_outliers + upper_outliers

    outlier_results.append({
        "Metric": metric,
        "Q1": q1,
        "Q3": q3,
        "IQR": iqr,
        "Lower Fence": lower_fence,
        "Upper Fence": upper_fence,
        "Lower Outliers": lower_outliers,
        "Upper Outliers": upper_outliers,
        "Total Outliers": total_outliers,
        "Outlier Percentage": (
            total_outliers / len(values)
        ) * 100
    })

outlier_summary = pd.DataFrame(outlier_results)

print(outlier_summary.round(4).to_string(index=False))
```

## 9. Distribution Visualization Methodology

### Histogram Generation

```python
for metric in metrics:

    plt.figure(figsize=(10, 5))

    plt.hist(
        analysis_df[metric].dropna(),
        bins=30,
        edgecolor="black"
    )

    plt.title(f"Distribution of {metric}")
    plt.xlabel(metric)
    plt.ylabel("Frequency")
    plt.grid(axis="y", alpha=0.3)
    plt.tight_layout()
    plt.show()
```

### Box Plot Generation

```python
for metric in metrics:

    plt.figure(figsize=(10, 4))

    plt.boxplot(
        analysis_df[metric].dropna(),
        vert=False,
        whis=1.5,
        showfliers=True
    )

    plt.title(f"Box Plot of {metric}")
    plt.xlabel(metric)
    plt.grid(axis="x", alpha=0.3)
    plt.tight_layout()
    plt.show()
```

## 10. Engineering Recommendations

| Finding | Recommended Investigation |
|---|---|
| High unplanned downtime | Mechanical and electrical failure contributors |
| Low production achievement | Equipment availability and operational interruptions |
| Low good-unit rates | Quality deviations and process variability |
| High reported MTTR | Troubleshooting and maintenance response procedures |
| High reported MTBF | Potential favorable reliability conditions |

These recommendations identify investigation priorities rather than verified root causes.

## 11. Analytical Limitations

- Synthetic manufacturing dataset.
- IQR fences are statistical screening thresholds, not engineering specification limits.
- Outlier identification does not establish equipment failure causation.
- Observations may be dependent within work centers.
- No physical equipment inspections were conducted.
- No post-improvement measurements are available.

## 12. Conclusion

Distribution and outlier analysis identified meaningful variability across manufacturing performance and equipment reliability indicators.

Unplanned downtime and reported MTTR contained substantial upper-tail observations, while production achievement and good-unit rates contained lower-tail observations requiring further investigation.

All 3,000 manufacturing records were retained to preserve observed performance variability and avoid introducing unjustified data exclusion bias.

The findings support subsequent Pareto analysis, hypothesis testing, regression analysis, and potential root cause investigation.
