# Lean Six Sigma Green Belt — Descriptive Statistics

## 1. Purpose

Evaluate baseline manufacturing performance through descriptive statistical analysis of unplanned equipment downtime, production achievement, product quality, and equipment reliability indicators.

## 2. Analytical Environment

| Attribute | Description |
|---|---|
| Dataset | MFG-005 Synthetic Line Performance |
| Sample size | 3,000 records |
| Work centers | 49 |
| Programming language | Python |
| Analysis platform | Google Colab |
| Statistical libraries | Pandas and NumPy |
| Missing required measurements | 0 |

## 3. Statistical Methodology

The following descriptive statistics were calculated:

- Sample count
- Arithmetic mean
- Standard deviation
- Minimum and maximum
- First quartile (Q1)
- Median
- Third quartile (Q3)
- Sample variance
- Skewness
- Excess kurtosis
- Range
- Interquartile range (IQR)

All 3,000 manufacturing records were retained for analysis.

## 4. Measures of Central Tendency

| Metric | Mean | Median |
|---|---:|---:|
| Unplanned downtime (min) | 63.6602 | 52.6000 |
| Production achievement (%) | 65.4626 | 66.7896 |
| Good-unit rate (%) | 99.3623 | 99.6476 |
| Reported MTTR (min) | 17.3336 | 15.9000 |
| Reported MTBF (min) | 198.6275 | 147.9000 |

## 5. Measures of Dispersion

| Metric | Standard Deviation | Variance | Range | IQR |
|---|---:|---:|---:|---:|
| Unplanned downtime | 51.3063 | 2632.3390 | 330.1000 | 61.8000 |
| Production achievement | 13.8934 | 193.0265 | 94.0318 | 19.3191 |
| Good-unit rate | 0.6461 | 0.4174 | 9.9620 | 0.7910 |
| Reported MTTR | 10.4203 | 108.5827 | 138.0000 | 10.0250 |
| Reported MTBF | 136.4535 | 18619.5711 | 445.1000 | 139.7000 |

## 6. Five-Number Summary

| Metric | Minimum | Q1 | Median | Q3 | Maximum |
|---|---:|---:|---:|---:|---:|
| Unplanned downtime | 0.0000 | 25.8000 | 52.6000 | 87.6000 | 330.1000 |
| Production achievement | 3.0556 | 56.3464 | 66.7896 | 75.6655 | 97.0874 |
| Good-unit rate | 90.0000 | 99.0099 | 99.6476 | 99.8009 | 99.9620 |
| Reported MTTR | 0.0000 | 11.5000 | 15.9000 | 21.5250 | 138.0000 |
| Reported MTBF | 34.7000 | 93.2000 | 147.9000 | 232.9000 | 479.8000 |

## 7. Distribution Characteristics

| Metric | Skewness | Excess Kurtosis | Distribution Shape |
|---|---:|---:|---|
| Unplanned downtime | 1.4068 | 2.7467 | Right-skewed |
| Production achievement | -0.5059 | 0.2764 | Moderately left-skewed |
| Good-unit rate | -2.8822 | 20.8425 | Strongly left-skewed |
| Reported MTTR | 2.2141 | 13.9260 | Strongly right-skewed |
| Reported MTBF | 1.0042 | -0.4431 | Right-skewed |

Distribution characteristics were evaluated using sample skewness and excess kurtosis.

These measurements describe distribution shape but do not independently establish statistical normality.

## 8. Engineering Interpretation

### 8.1 Unplanned Equipment Downtime

Average unplanned downtime was 63.6602 minutes per manufacturing record.

The median was 52.6000 minutes, while the maximum recorded downtime was 330.1000 minutes.

The positive skewness indicates that higher downtime observations extend the upper tail of the distribution.

The standard deviation of 51.3063 minutes indicates substantial variability in recorded downtime.

### 8.2 Production Achievement

Average record-level production achievement was 65.4626%.

The median was 66.7896%, with individual observations ranging from 3.0556% to 97.0874%.

The distribution indicates considerable variation in manufacturing performance across observations.

### 8.3 Product Quality

Average record-level good-unit rate was 99.3623%.

The median was 99.6476%, indicating generally high product quality.

Strong negative skewness and elevated excess kurtosis indicate a concentration of high-quality observations with a lower-performing tail.

### 8.4 Mean Time to Repair

Average reported MTTR was 17.3336 minutes.

The maximum reported value was 138 minutes.

Strong positive skewness indicates that some observations contain substantially longer reported repair times.

This supports further investigation of troubleshooting procedures, maintenance response, and repair-time variability.

### 8.5 Mean Time Between Failures

Average reported MTBF was 198.6275 minutes.

The median was 147.9000 minutes, and the standard deviation was 136.4535 minutes.

The distribution indicates substantial variation in reported equipment reliability.

Higher MTBF values are generally desirable and should not automatically be classified as undesirable observations.

## 9. Aggregate Versus Record-Level Performance

| Metric | Record-Level Mean | Aggregate KPI |
|---|---:|---:|
| Production achievement | 65.4626% | 65.2513% |
| Good-unit rate | 99.3623% | 99.7277% |

Record-level means assign equal weight to each manufacturing observation.

Aggregate production achievement is calculated by dividing total actual production by total planned production.

Aggregate good-unit rate is calculated by dividing total good units by total actual production.

Aggregate KPIs are weighted by their respective production quantities and are used for overall project performance evaluation.

Production achievement is not equivalent to overall equipment effectiveness (OEE).

## 10. Reproducible Python Methodology

The following code reproduces the descriptive statistical methodology using the validated capstone dataframe.

```python
import pandas as pd
import numpy as np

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

descriptive_stats = (
    analysis_df[metrics]
    .describe()
    .transpose()
)

descriptive_stats["variance"] = (
    analysis_df[metrics].var(ddof=1)
)

descriptive_stats["skewness"] = (
    analysis_df[metrics].skew()
)

descriptive_stats["kurtosis"] = (
    analysis_df[metrics].kurt()
)

descriptive_stats["range"] = (
    descriptive_stats["max"]
    - descriptive_stats["min"]
)

descriptive_stats["IQR"] = (
    descriptive_stats["75%"]
    - descriptive_stats["25%"]
)

descriptive_stats["missing_values"] = (
    analysis_df[metrics].isna().sum()
)

print(descriptive_stats.round(4).to_string())
```

## 11. Analytical Limitations

- The dataset contains synthetic manufacturing observations.
- Descriptive statistics do not independently establish causation.
- Observations may be dependent within work centers.
- Reported MTTR and MTBF values were not independently reconstructed from equipment event histories.
- No physical manufacturing process was evaluated.
- No post-improvement measurements are available.

## 12. Conclusion

Descriptive statistical analysis identified substantial variability in unplanned downtime, production achievement, and reported equipment reliability.

Unplanned downtime and reported MTTR exhibited right-skewed distributions, supporting further investigation of unusually high observations.

Product quality remained generally high, although lower-performing observations warrant continued monitoring.

These findings establish the statistical foundation for distribution analysis, outlier evaluation, Pareto analysis, hypothesis testing, and potential root cause investigation.
