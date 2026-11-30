# Lean Six Sigma Green Belt — Correlation Analysis

## 1. Purpose

Evaluate statistical relationships between unplanned equipment downtime, production achievement, product quality, equipment failure indicators, and reported equipment reliability measurements.

The analysis applies Pearson and Spearman correlation methods to identify potential maintenance and manufacturing improvement opportunities.

## 2. Analytical Environment

| Attribute | Description |
|---|---|
| Dataset | MFG-005 Synthetic Line Performance |
| Manufacturing observations | 3,000 |
| Manufacturing work centers | 49 |
| Variables evaluated | 6 |
| Missing values in selected variables | 0 |
| Programming language | Python |
| Analysis environment | Google Colab |
| Analytical libraries | Pandas, NumPy, SciPy, Matplotlib, Seaborn |

## 3. Variables Evaluated

| Variable | Description |
|---|---|
| downtime_unplanned_minutes | Reported unplanned equipment downtime |
| production_achievement_pct | Record-level actual production relative to planned production |
| good_unit_rate_pct | Record-level good units relative to actual production |
| mttr_minutes | Reported mean time to repair |
| mtbf_minutes | Reported mean time between failures |
| failure_binary | Binary equipment failure indicator |

Equipment failure flags were encoded as follows:

- Yes = 1
- No = 0

## 4. Correlation Methodology

### 4.1 Pearson Correlation

Pearson correlation measures the direction and strength of linear relationships between variables.

Correlation coefficients range from -1 to +1.

- Positive coefficients indicate positive linear relationships.
- Negative coefficients indicate negative linear relationships.
- Coefficients near zero indicate weak linear relationships.

### 4.2 Spearman Correlation

Spearman correlation evaluates monotonic relationships using ranked observations.

This method was included because several manufacturing performance variables exhibited skewed distributions and statistical outliers.

Comparing Pearson and Spearman coefficients provides additional insight into the consistency and characteristics of observed relationships.

Neither correlation method independently establishes causation.

## 5. Pearson Correlation Matrix

| Variable | Downtime | Production | Quality | MTTR | MTBF | Failure |
|---|---:|---:|---:|---:|---:|---:|
| Downtime | 1.0000 | -0.6891 | -0.1579 | 0.5149 | -0.6476 | 0.6435 |
| Production | -0.6891 | 1.0000 | 0.2493 | -0.3343 | 0.4509 | -0.4228 |
| Quality | -0.1579 | 0.2493 | 1.0000 | -0.1059 | 0.0599 | -0.0990 |
| MTTR | 0.5149 | -0.3343 | -0.1059 | 1.0000 | -0.1657 | 0.6109 |
| MTBF | -0.6476 | 0.4509 | 0.0599 | -0.1657 | 1.0000 | -0.3425 |
| Failure | 0.6435 | -0.4228 | -0.0990 | 0.6109 | -0.3425 | 1.0000 |

## 6. Spearman Correlation Matrix

| Variable | Downtime | Production | Quality | MTTR | MTBF | Failure |
|---|---:|---:|---:|---:|---:|---:|
| Downtime | 1.0000 | -0.6232 | -0.1301 | 0.6598 | -0.8215 | 0.6771 |
| Production | -0.6232 | 1.0000 | 0.2401 | -0.3747 | 0.5144 | -0.4161 |
| Quality | -0.1301 | 0.2401 | 1.0000 | -0.0983 | 0.0941 | -0.1016 |
| MTTR | 0.6598 | -0.3747 | -0.0983 | 1.0000 | -0.2180 | 0.7014 |
| MTBF | -0.8215 | 0.5144 | 0.0941 | -0.2180 | 1.0000 | -0.3519 |
| Failure | 0.6771 | -0.4161 | -0.1016 | 0.7014 | -0.3519 | 1.0000 |

## 7. Primary Downtime Relationships

| Variable Relationship | Pearson | Spearman | Direction |
|---|---:|---:|---|
| Downtime and production achievement | -0.6891 | -0.6232 | Negative |
| Downtime and good-unit rate | -0.1579 | -0.1301 | Negative |
| Downtime and MTTR | 0.5149 | 0.6598 | Positive |
| Downtime and MTBF | -0.6476 | -0.8215 | Negative |
| Downtime and equipment failure flag | 0.6435 | 0.6771 | Positive |

Both correlation methods produced consistent relationship directions across the evaluated downtime variables.

## 8. Engineering Interpretation

### 8.1 Downtime and Production Achievement

Pearson correlation: -0.6891

Spearman correlation: -0.6232

Higher unplanned equipment downtime was associated with lower production achievement.

This relationship supports further investigation of equipment availability, production interruptions, and maintenance reliability.

Production achievement is not equivalent to overall equipment effectiveness (OEE).

### 8.2 Downtime and Equipment Reliability

Pearson correlation: -0.6476

Spearman correlation: -0.8215

Higher reported MTBF values were associated with lower unplanned equipment downtime.

The Spearman coefficient represents the strongest absolute off-diagonal correlation observed in the Spearman matrix.

The stronger rank-based relationship suggests that the monotonic association is more pronounced than the linear association.

This finding supports investigating equipment reliability, preventive maintenance practices, and condition monitoring.

### 8.3 Downtime and Repair Time

Pearson correlation: 0.5149

Spearman correlation: 0.6598

Higher reported MTTR values were associated with increased unplanned equipment downtime.

This relationship supports further investigation of:

- Standardized troubleshooting procedures.
- Maintenance response preparedness.
- Technical training.
- Repair documentation.
- Critical spare parts availability.

The analysis does not independently establish the effectiveness of these proposed interventions.

### 8.4 Downtime and Equipment Failure Flags

Pearson correlation: 0.6435

Spearman correlation: 0.6771

Equipment failure flags were positively associated with unplanned equipment downtime.

These findings are consistent with the previously conducted hypothesis testing and work-center-adjusted regression analysis.

Failure-flagged records do not necessarily represent distinct equipment failure events.

### 8.5 Downtime and Product Quality

Pearson correlation: -0.1579

Spearman correlation: -0.1301

Unplanned equipment downtime exhibited a comparatively weak negative relationship with record-level good-unit rates.

The relationship indicates that higher downtime was generally associated with lower good-unit rates, although the observed association was substantially weaker than the relationships involving production achievement and equipment reliability.

Product quality should remain a monitored performance requirement during any proposed maintenance improvement.

### 8.6 Equipment Failure Flags and Repair Time

Pearson correlation: 0.6109

Spearman correlation: 0.7014

Equipment failure flags were positively associated with reported MTTR.

This relationship supports further investigation of equipment failure characteristics, troubleshooting requirements, and maintenance response variability.

## 9. Comparison of Pearson and Spearman Results

| Relationship | Pearson | Spearman | Absolute Coefficient Difference |
|---|---:|---:|---:|
| Downtime and production achievement | -0.6891 | -0.6232 | 0.0659 |
| Downtime and good-unit rate | -0.1579 | -0.1301 | 0.0278 |
| Downtime and MTTR | 0.5149 | 0.6598 | 0.1449 |
| Downtime and MTBF | -0.6476 | -0.8215 | 0.1739 |
| Downtime and failure flag | 0.6435 | 0.6771 | 0.0336 |

The largest difference among the evaluated downtime relationships occurred between downtime and reported MTBF.

The stronger Spearman coefficients for MTTR and MTBF indicate that rank-based associations capture relationship characteristics that may not be fully represented by linear correlation.

Distribution shape, outliers, nonlinear relationships, and shared measurement definitions may influence these differences.

## 10. Reproducible Python Methodology

The following code reproduces the correlation analysis methodology using the validated capstone dataframe.

### 10.1 Prepare Analytical Variables

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

analysis_df = capstone_df.copy(deep=True)

analysis_df["production_achievement_pct"] = (
    analysis_df["actual_production_quantity"]
    / analysis_df["planned_production_quantity"]
) * 100

analysis_df["good_unit_rate_pct"] = (
    analysis_df["good_units_produced"]
    / analysis_df["actual_production_quantity"]
) * 100

analysis_df["failure_binary"] = (
    analysis_df["equipment_failure_flag"]
    .astype(str)
    .str.strip()
    .str.lower()
    .map({"yes": 1, "no": 0})
)

correlation_variables = [
    "downtime_unplanned_minutes",
    "production_achievement_pct",
    "good_unit_rate_pct",
    "mttr_minutes",
    "mtbf_minutes",
    "failure_binary"
]

correlation_df = (
    analysis_df[correlation_variables]
    .copy()
)

assert len(correlation_df) == 3000
assert correlation_df.isna().sum().sum() == 0
```

### 10.2 Calculate Pearson Correlations

```python
pearson_matrix = correlation_df.corr(
    method="pearson"
)

print("Pearson Correlation Matrix")

print(
    pearson_matrix.round(4).to_string()
)
```

### 10.3 Calculate Spearman Correlations

```python
spearman_matrix = correlation_df.corr(
    method="spearman"
)

print("Spearman Correlation Matrix")

print(
    spearman_matrix.round(4).to_string()
)
```

### 10.4 Generate Pearson Correlation Heatmap

```python
labels = [
    "Downtime",
    "Production",
    "Quality",
    "MTTR",
    "MTBF",
    "Failure"
]

plt.figure(figsize=(10, 8))

sns.heatmap(
    pearson_matrix,
    annot=True,
    fmt=".3f",
    cmap="RdBu_r",
    center=0,
    vmin=-1,
    vmax=1,
    square=True,
    xticklabels=labels,
    yticklabels=labels,
    linewidths=0.5
)

plt.title("Pearson Correlation Matrix")

plt.tight_layout()
plt.show()
```

### 10.5 Generate Spearman Correlation Heatmap

```python
plt.figure(figsize=(10, 8))

sns.heatmap(
    spearman_matrix,
    annot=True,
    fmt=".3f",
    cmap="RdBu_r",
    center=0,
    vmin=-1,
    vmax=1,
    square=True,
    xticklabels=labels,
    yticklabels=labels,
    linewidths=0.5
)

plt.title("Spearman Correlation Matrix")

plt.tight_layout()
plt.show()
```

### 10.6 Compare Downtime Correlations

```python
downtime_variable = "downtime_unplanned_minutes"

correlation_comparison = pd.DataFrame({
    "Pearson": pearson_matrix[downtime_variable],
    "Spearman": spearman_matrix[downtime_variable]
})

correlation_comparison = (
    correlation_comparison.drop(
        index=downtime_variable
    )
)

correlation_comparison["Absolute_Difference"] = (
    correlation_comparison["Pearson"]
    - correlation_comparison["Spearman"]
).abs()

print(
    correlation_comparison.round(4).to_string()
)
```

## 11. Maintenance Improvement Implications

| Analytical Finding | Proposed Engineering Priority |
|---|---|
| Negative downtime and MTBF relationship | Equipment reliability and condition monitoring |
| Positive downtime and MTTR relationship | Standardized troubleshooting and repair preparedness |
| Negative downtime and production relationship | Equipment availability and interruption reduction |
| Positive downtime and failure relationship | Mechanical and electrical failure investigation |
| Weak negative downtime and quality relationship | Continued product quality monitoring |

These priorities are intended to guide further investigation and improvement planning.

## 12. Analytical Limitations

- The dataset contains synthetic manufacturing observations.
- Correlation does not establish causation.
- Correlation coefficients are descriptive and unadjusted for work-center clustering.
- Potential confounding variables were not controlled in the correlation matrices.
- Shared measurement definitions may influence observed relationships.
- Synthetic data-generation mechanisms may contribute to the observed associations.
- Reported MTTR and MTBF values were not independently reconstructed from equipment event histories.
- No physical equipment inspections were performed.
- No actual improvement program was implemented.
- No post-improvement measurements are available.

## 13. Conclusion

Correlation analysis identified meaningful statistical relationships between unplanned equipment downtime, production achievement, reported repair times, and equipment reliability indicators.

Reported MTBF exhibited the strongest absolute Spearman correlation with unplanned downtime, while reported MTTR and equipment failure flags demonstrated positive associations with downtime.

The findings support further evaluation of condition-based preventive maintenance, standardized troubleshooting, mechanical and electrical inspections, and equipment reliability monitoring.

These results provide analytical evidence for improvement planning without claiming verified causation or operational improvement.
