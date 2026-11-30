# Lean Six Sigma Green Belt — Maintenance Performance Analysis

## 1. Purpose

Evaluate relationships between maintenance classifications, planned maintenance indicators, equipment condition scores, unplanned equipment downtime, and manufacturing performance.

The objective is to identify evidence-based maintenance improvement opportunities and establish analytical support for the Improve phase.

## 2. Analytical Environment

| Attribute | Description |
|---|---|
| Dataset | MFG-005 Synthetic Line Performance |
| Manufacturing observations | 3,000 |
| Manufacturing work centers | 49 |
| Original dataset variables | 118 |
| Derived analytical variables | 2 |
| Relevant variables identified | 27 |
| Missing values in relevant variables | 0 |
| Programming language | Python |
| Analysis environment | Google Colab |
| Analytical libraries | Pandas, NumPy, SciPy, Matplotlib |

## 3. Maintenance Classification Distribution

| Maintenance Classification | Records | Percentage |
|---|---:|---:|
| Preventive | 1,246 | 41.53% |
| Corrective | 1,040 | 34.67% |
| Predictive | 415 | 13.83% |
| Emergency | 299 | 9.97% |
| Total | 3,000 | 100.00% |

Maintenance classifications describe the recorded last maintenance type associated with each manufacturing observation.

They do not necessarily represent distinct maintenance work orders or independently verified maintenance events.

## 4. Maintenance Classification Performance

### 4.1 Downtime and Equipment Failure Indicators

| Maintenance Type | Records | Failure-Flagged Records | Failure Proportion | Total Downtime (min) | Mean Downtime (min) |
|---|---:|---:|---:|---:|---:|
| Emergency | 299 | 124 | 41.47% | 20,022.8273 | 66.9660 |
| Preventive | 1,246 | 493 | 39.57% | 80,412.3713 | 64.5364 |
| Predictive | 415 | 148 | 35.66% | 26,718.3661 | 64.3816 |
| Corrective | 1,040 | 389 | 37.40% | 63,827.0987 | 61.3722 |

### 4.2 Reliability and Production Performance

| Maintenance Type | Median Downtime (min) | Mean MTTR (min) | Mean MTBF (min) | Mean Condition Score | Production Achievement |
|---|---:|---:|---:|---:|---:|
| Emergency | 57.40 | 18.3783 | 194.8987 | 5.8916 | 64.0486% |
| Preventive | 53.90 | 17.3016 | 197.7567 | 5.9798 | 65.4770% |
| Predictive | 55.70 | 17.2234 | 194.2376 | 6.0477 | 65.0110% |
| Corrective | 50.30 | 17.1156 | 202.4945 | 6.0693 | 65.4191% |

### 4.3 Engineering Interpretation

Emergency maintenance records exhibited the highest average unplanned downtime and highest failure-flagged record proportion.

Predictive maintenance records exhibited the lowest failure-flagged record proportion.

Corrective maintenance records exhibited the lowest average unplanned downtime and highest average reported MTBF among the maintenance classifications.

These findings do not establish that corrective maintenance is more effective than preventive or predictive maintenance.

Differences in equipment condition, maintenance timing, operating exposure, equipment selection, and other confounding variables may influence the observed results.

## 5. Planned Maintenance Indicator Analysis

### 5.1 Group Distribution

| Planned Maintenance Flag | Records | Percentage |
|---|---:|---:|
| Yes | 250 | 8.33% |
| No | 2,750 | 91.67% |
| Total | 3,000 | 100.00% |

The planned maintenance indicator is evaluated separately from the recorded last maintenance classification.

These variables should not be treated as interchangeable.

### 5.2 Downtime and Failure Performance

| Metric | Planned Flag: Yes | Planned Flag: No |
|---|---:|---:|
| Records | 250 | 2,750 |
| Failure-flagged records | 83 | 1,071 |
| Failure-flagged proportion | 33.2000% | 38.9455% |
| Total unplanned downtime | 11,922.4000 min | 179,058.2634 min |
| Average unplanned downtime | 47.6896 min | 65.1121 min |
| Median unplanned downtime | 37.9000 min | 54.0000 min |

### 5.3 Reliability and Production Performance

| Metric | Planned Flag: Yes | Planned Flag: No |
|---|---:|---:|
| Average reported MTTR | 16.5404 min | 17.4057 min |
| Average reported MTBF | 252.2268 min | 193.7548 min |
| Average equipment condition score | 6.3504 | 5.9806 |
| Planned production | 178,514 | 2,041,159 |
| Actual production | 121,214 | 1,327,151 |
| Aggregate production achievement | 67.9017% | 65.0195% |

### 5.4 Comparative Performance

| Performance Indicator | Observed Difference |
|---|---:|
| Average unplanned downtime | 26.76% lower |
| Average reported MTBF | 30.18% higher |
| Failure-flagged record proportion | 5.75 percentage points lower |
| Aggregate production achievement | 2.88 percentage points higher |

Records containing an affirmative planned maintenance flag exhibited more favorable observed performance across several reliability and production indicators.

The comparison supports further investigation of structured preventive maintenance scheduling.

The results do not independently establish that planned maintenance caused the observed differences.

## 6. Equipment Condition Score Analysis

### 6.1 Descriptive Statistics

| Metric | Result |
|---|---:|
| Observations | 3,000 |
| Mean condition score | 6.0114 |
| Standard deviation | 1.0278 |
| Minimum | 2.0 |
| Maximum | 9.9 |

### 6.2 Equipment Condition Classification

Equipment condition scores were grouped into four analytical ranges.

| Condition Group | Score Range |
|---|---|
| Group 1 | Score <= 4 |
| Group 2 | Score > 4 and <= 6 |
| Group 3 | Score > 6 and <= 8 |
| Group 4 | Score > 8 |

These ranges are analytical groupings and do not represent validated manufacturer inspection or equipment acceptance criteria.

### 6.3 Condition and Failure Performance

| Condition Group | Records | Failure-Flagged Records | Failure Proportion | Mean Downtime (min) |
|---|---:|---:|---:|---:|
| Score <= 4 | 86 | 61 | 70.9302% | 148.9449 |
| Score > 4 to 6 | 1,455 | 610 | 41.9244% | 70.3157 |
| Score > 6 to 8 | 1,403 | 470 | 33.4996% | 52.4592 |
| Score > 8 | 56 | 13 | 23.2143% | 40.3875 |

### 6.4 Condition and Reliability Performance

| Condition Group | Median Downtime (min) | Mean MTTR (min) | Mean MTBF (min) | Production Achievement |
|---|---:|---:|---:|---:|
| Score <= 4 | 142.55 | 18.3767 | 135.1523 | 46.2763% |
| Score > 4 to 6 | 60.60 | 17.5671 | 174.2282 | 62.9144% |
| Score > 6 to 8 | 43.90 | 17.1292 | 225.1679 | 67.8998% |
| Score > 8 | 31.10 | 14.7857 | 265.1232 | 77.0942% |

### 6.5 Engineering Interpretation

Higher equipment condition score groups exhibited:

- Lower average unplanned downtime.
- Lower failure-flagged record proportions.
- Lower average reported MTTR.
- Higher average reported MTBF.
- Higher aggregate production achievement.

The highest condition score group exhibited approximately 72.88% lower average downtime than the lowest condition score group.

However, the lowest and highest condition groups contained only 86 and 56 observations, respectively.

These descriptive comparisons require cautious interpretation due to unequal group sizes, potential confounding, and the possibility of reverse causation.

## 7. Equipment Condition Correlation Analysis

Spearman correlation was used to evaluate monotonic relationships between equipment condition scores and manufacturing performance indicators.

| Performance Indicator | Spearman Correlation |
|---|---:|
| Unplanned downtime | -0.2434 |
| Equipment failure flag | -0.1268 |
| Reported MTTR | -0.0663 |
| Reported MTBF | 0.2464 |
| Production achievement | 0.2269 |

Equipment condition scores exhibited negative associations with downtime, failure flags, and reported MTTR.

Positive associations were observed with reported MTBF and production achievement.

The individual record-level correlations were comparatively modest.

The stronger differences observed between extreme condition groups should not be interpreted as evidence of a strong individual-level causal relationship.

## 8. Additional Operational Indicators

| Operational Indicator | Category | Records |
|---|---|---:|
| Operator variance flag | Yes | 468 |
| Operator variance flag | No | 2,532 |
| Quality alert flag | Yes | 134 |
| Quality alert flag | No | 2,866 |

These indicators were identified as potentially relevant operational variables.

Their independent effects on equipment downtime were not established in this analysis.

## 9. Reproducible Python Methodology

The following examples reproduce the analytical grouping methodology.

The validated capstone dataframe must be loaded before execution.

### 9.1 Prepare Analytical Variables

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

analysis_df = capstone_df.copy(deep=True)

analysis_df["failure_binary"] = (
    analysis_df["equipment_failure_flag"]
    .astype(str)
    .str.strip()
    .str.lower()
    .map({"yes": 1, "no": 0})
)

analysis_df["production_achievement_pct"] = (
    analysis_df["actual_production_quantity"]
    / analysis_df["planned_production_quantity"]
) * 100

assert len(analysis_df) == 3000
assert analysis_df["failure_binary"].notna().all()
```

### 9.2 Identify Maintenance and Condition Variables

```python
keywords = [
    "maintenance",
    "condition",
    "operator",
    "quality_alert"
]

candidate_columns = [
    column
    for column in analysis_df.columns
    if any(
        keyword in column.lower()
        for keyword in keywords
    )
]

for column in candidate_columns:
    print(
        column,
        analysis_df[column].dtype,
        analysis_df[column].nunique()
    )
```

The exact maintenance classification, planned maintenance flag, and equipment condition column names must be confirmed against the original dataset before running the remaining examples.

### 9.3 Define Reusable Performance Summary

```python
def summarize_performance(data, group_column):

    summary = (
        data.groupby(
            group_column,
            observed=True
        )
        .agg(
            records=(
                "downtime_unplanned_minutes",
                "size"
            ),
            failure_records=(
                "failure_binary",
                "sum"
            ),
            total_downtime=(
                "downtime_unplanned_minutes",
                "sum"
            ),
            mean_downtime=(
                "downtime_unplanned_minutes",
                "mean"
            ),
            median_downtime=(
                "downtime_unplanned_minutes",
                "median"
            ),
            mean_mttr=(
                "mttr_minutes",
                "mean"
            ),
            mean_mtbf=(
                "mtbf_minutes",
                "mean"
            ),
            planned_production=(
                "planned_production_quantity",
                "sum"
            ),
            actual_production=(
                "actual_production_quantity",
                "sum"
            )
        )
    )

    summary["failure_proportion_pct"] = (
        summary["failure_records"]
        / summary["records"]
    ) * 100

    summary["production_achievement_pct"] = (
        summary["actual_production"]
        / summary["planned_production"]
    ) * 100

    return summary
```

### 9.4 Maintenance Classification Comparison

```python
maintenance_column = input(
    "Enter verified maintenance classification column: "
).strip()

assert maintenance_column in analysis_df.columns

maintenance_summary = summarize_performance(
    analysis_df,
    maintenance_column
)

print(
    maintenance_summary.round(4).to_string()
)
```

### 9.5 Planned Maintenance Comparison

```python
planned_column = input(
    "Enter verified planned maintenance flag column: "
).strip()

assert planned_column in analysis_df.columns

planned_summary = summarize_performance(
    analysis_df,
    planned_column
)

print(
    planned_summary.round(4).to_string()
)
```

### 9.6 Equipment Condition Group Analysis

```python
condition_column = input(
    "Enter verified equipment condition score column: "
).strip()

assert condition_column in analysis_df.columns

analysis_df["condition_group"] = pd.cut(
    analysis_df[condition_column],
    bins=[
        -np.inf,
        4,
        6,
        8,
        np.inf
    ],
    labels=[
        "Score <= 4",
        "Score > 4 to 6",
        "Score > 6 to 8",
        "Score > 8"
    ],
    right=True
)

condition_summary = summarize_performance(
    analysis_df,
    "condition_group"
)

print(
    condition_summary.round(4).to_string()
)
```

### 9.7 Equipment Condition Correlations

```python
condition_variables = [
    condition_column,
    "downtime_unplanned_minutes",
    "failure_binary",
    "mttr_minutes",
    "mtbf_minutes",
    "production_achievement_pct"
]

condition_correlations = (
    analysis_df[condition_variables]
    .corr(method="spearman")
    [condition_column]
    .drop(index=condition_column)
)

print(
    condition_correlations.round(4)
)
```

### 9.8 Condition Group Visualization

```python
plt.figure(figsize=(10, 6))

condition_summary["mean_downtime"].plot(
    kind="bar",
    color="steelblue",
    edgecolor="black"
)

plt.title(
    "Average Unplanned Downtime by Equipment Condition"
)

plt.xlabel("Equipment Condition Score Group")
plt.ylabel("Average Unplanned Downtime (minutes)")
plt.xticks(rotation=0)
plt.grid(axis="y", alpha=0.3)
plt.tight_layout()
plt.show()
```

## 10. Proposed Maintenance Improvement Priorities

| Priority | Proposed Improvement | Analytical Justification |
|---:|---|---|
| 1 | Condition-based preventive maintenance | Favorable performance among higher condition score groups |
| 2 | Structured maintenance scheduling | 26.76% lower observed average downtime among planned maintenance records |
| 3 | Mechanical and electrical inspections | 68.39% of categorized downtime |
| 4 | Standardized troubleshooting | Positive association between reported MTTR and downtime |
| 5 | Equipment condition monitoring | Positive association between condition scores and reported MTBF |
| 6 | Maintenance documentation improvements | Identified downtime category reconciliation discrepancies |

These priorities represent proposed engineering interventions.

Their effectiveness must be evaluated through authorized implementation and comparable post-improvement measurements.

## 11. Analytical Limitations

- Synthetic manufacturing dataset.
- Observational baseline analysis.
- Unequal maintenance and condition group sizes.
- Potential confounding and reverse causation.
- Maintenance classifications do not necessarily represent distinct work orders.
- Failure-flagged records do not necessarily represent distinct failure events.
- Reported MTTR and MTBF values were not independently reconstructed.
- Equipment condition group thresholds are analytical classifications.
- Group comparisons were not adjusted for work-center clustering.
- No physical equipment inspections were conducted.
- No maintenance improvement program was implemented.
- No verified operational savings were achieved.

## 12. Conclusion

Maintenance performance analysis identified favorable observed relationships between planned maintenance indicators, equipment condition scores, equipment reliability, and production achievement.

Records with an affirmative planned maintenance flag exhibited approximately 26.76% lower average unplanned downtime and 30.18% higher average reported MTBF.

Higher equipment condition score groups consistently exhibited more favorable descriptive reliability and production performance.

Combined with the Pareto analysis, hypothesis testing, regression analysis, and correlation findings, these results support further evaluation of a standardized condition-based preventive maintenance program.

The findings establish analytical justification for improvement planning without claiming verified maintenance effectiveness or causal operational improvements.
