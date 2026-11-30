# Lean Six Sigma Green Belt — Pareto Analysis

## 1. Purpose

Apply Pareto analysis to identify the largest contributors to unplanned equipment downtime and establish evidence-based maintenance improvement priorities.

Two levels of Pareto analysis were conducted:

- Manufacturing work-center downtime analysis
- Downtime category analysis

## 2. Analytical Scope

| Attribute | Description |
|---|---|
| Dataset | MFG-005 Synthetic Line Performance |
| Manufacturing records | 3,000 |
| Manufacturing work centers | 49 |
| Downtime categories | 6 |
| Total reported unplanned downtime | 190,980.6634 minutes |
| Total categorized downtime | 185,251.7000 minutes |
| Analysis environment | Google Colab |
| Analytical tools | Python, Pandas, NumPy, Matplotlib |

## 3. Pareto Analysis Methodology

Pareto analysis was performed using the following procedures:

1. Aggregate downtime by work center or downtime category.
2. Rank contributors in descending order.
3. Calculate each contributor's percentage of total downtime.
4. Calculate cumulative downtime percentages.
5. Identify contributors associated with approximately 80% of downtime.
6. Evaluate whether the conventional 80/20 concentration pattern is supported.
7. Establish potential improvement priorities.

### Individual Contribution

Contribution (%) = Individual Downtime / Total Downtime × 100

### Cumulative Contribution

Cumulative Contribution (%) = Running Sum of Individual Contributions

## 4. Work-Center Pareto Analysis

### 4.1 Top Ten Work Centers

| Rank | Work Center | Records | Total Downtime (min) | Mean Downtime (min) | Contribution | Cumulative |
|---:|---|---:|---:|---:|---:|---:|
| 1 | WC-039 | 77 | 5,690.8927 | 73.9077 | 2.9798% | 2.9798% |
| 2 | WC-034 | 81 | 5,439.3775 | 67.1528 | 2.8481% | 5.8280% |
| 3 | WC-005 | 66 | 5,136.4291 | 77.8247 | 2.6895% | 8.5175% |
| 4 | WC-041 | 64 | 4,657.9000 | 72.7797 | 2.4389% | 10.9564% |
| 5 | WC-045 | 63 | 4,642.8000 | 73.6952 | 2.4310% | 13.3874% |
| 6 | WC-011 | 61 | 4,598.3300 | 75.3825 | 2.4077% | 15.7952% |
| 7 | WC-046 | 71 | 4,591.7000 | 64.6718 | 2.4043% | 18.1994% |
| 8 | WC-037 | 66 | 4,588.8000 | 69.5273 | 2.4028% | 20.6022% |
| 9 | WC-044 | 73 | 4,547.7990 | 62.2986 | 2.3813% | 22.9835% |
| 10 | WC-025 | 68 | 4,475.0000 | 65.8088 | 2.3432% | 25.3267% |

### 4.2 Work-Center Concentration Results

| Metric | Result |
|---|---:|
| Total manufacturing work centers | 49 |
| Work centers required to reach 80% of downtime | 37 |
| Percentage of work centers required | 75.51% |
| Top ten work-center contribution | 25.33% |
| Highest individual contribution | 2.98% |

### 4.3 Engineering Interpretation

The conventional 80/20 concentration pattern was not supported at the work-center level.

Approximately 75.51% of work centers were required to account for at least 80% of reported unplanned downtime.

This indicates that downtime was distributed across a substantial portion of the manufacturing environment rather than concentrated within a small number of work centers.

Work-center observation counts varied. Consequently, total downtime rankings should be evaluated alongside average downtime and comparable operating exposure.

The results support investigating broader maintenance practices rather than exclusively targeting a limited number of work centers.

## 5. Downtime Category Pareto Analysis

### 5.1 Category Reconciliation

| Metric | Result |
|---|---:|
| Reported unplanned downtime | 190,980.6634 min |
| Categorized downtime | 185,251.7000 min |
| Net reconciliation discrepancy | 5,728.9634 min |
| Net discrepancy percentage | 2.9998% |
| Reconciliation tolerance | 0.1 min per record |
| Records within tolerance | 2,609 |
| Records outside tolerance | 391 |

Reported unplanned downtime was retained as the primary project performance indicator.

Categorized downtime was used as the denominator for the category Pareto analysis.

Unreconciled downtime was not artificially assigned to individual categories.

### 5.2 Downtime Category Results

| Rank | Category | Downtime (min) | Records Affected | Category Share | Cumulative Share |
|---:|---|---:|---:|---:|---:|
| 1 | Mechanical | 91,668.10 | 1,873 | 49.4830% | 49.4830% |
| 2 | Electrical | 35,032.70 | 1,433 | 18.9109% | 68.3939% |
| 3 | Tooling | 23,179.50 | 1,317 | 12.5124% | 80.9063% |
| 4 | Quality hold | 14,965.90 | 608 | 8.0787% | 88.9850% |
| 5 | Material | 13,654.20 | 1,190 | 7.3706% | 96.3556% |
| 6 | Operator | 6,751.30 | 832 | 3.6444% | 100.0000% |
| | Total | 185,251.70 | | 100.0000% | |

Records may contain downtime in multiple categories. Category record counts should not be interpreted as unique equipment failure events.

### 5.3 Mechanical and Electrical Downtime

| Metric | Result |
|---|---:|
| Mechanical downtime | 91,668.10 min |
| Electrical downtime | 35,032.70 min |
| Combined downtime | 126,700.80 min |
| Share of categorized downtime | 68.3939% |
| Ratio to total reported downtime | 66.3422% |

Mechanical and electrical downtime represented the two largest categorized downtime contributors.

The combined categories provide a substantial opportunity for further maintenance investigation.

### 5.4 Top Three Downtime Categories

Mechanical, electrical, and tooling downtime accounted for approximately 80.91% of categorized downtime.

Three of the six categories were required to exceed the 80% cumulative threshold.

Although the conventional 80/20 ratio was not demonstrated, Pareto analysis successfully identified the dominant downtime categories.

## 6. Engineering Investigation Priorities

| Priority | Category | Proposed Investigation |
|---:|---|---|
| 1 | Mechanical | Bearings, lubrication, alignment, drive systems, component wear |
| 2 | Electrical | Sensors, motors, wiring, connections, control systems |
| 3 | Tooling | Tool condition, setup procedures, replacement intervals |
| 4 | Quality hold | Inspection delays and process deviations |
| 5 | Material | Material availability and production interruptions |
| 6 | Operator | Standard operating procedures and training requirements |

These investigation priorities are proposed engineering considerations rather than verified component-level failure causes.

## 7. Improvement Opportunity Scenario

The project established a proposed 20% reduction in total unplanned downtime.

| Metric | Value |
|---|---:|
| Baseline reported downtime | 190,980.6634 min |
| Proposed reduction | 20% |
| Required downtime reduction | 38,196.1327 min |
| Target total downtime | 152,784.5307 min |
| Combined mechanical and electrical downtime | 126,700.8000 min |
| Required reduction within combined categories | Approximately 30.15% |

If the entire proposed downtime reduction were achieved exclusively through mechanical and electrical improvements, the combined categories would require an approximately 30.15% reduction.

This scenario assumes comparable production exposure, additive reductions, no overlapping savings, and unchanged downtime contributions from other categories.

The scenario represents a hypothetical improvement requirement, not achieved downtime savings or a validated forecast.

## 8. Reproducible Python Methodology

### 8.1 Work-Center Pareto Analysis

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

analysis_df = capstone_df.copy(deep=True)

work_center_pareto = (
    analysis_df.groupby("work_center_id")
    .agg(
        records=("downtime_unplanned_minutes", "size"),
        total_downtime=("downtime_unplanned_minutes", "sum"),
        mean_downtime=("downtime_unplanned_minutes", "mean")
    )
    .sort_values("total_downtime", ascending=False)
    .reset_index()
)

work_center_pareto["contribution_pct"] = (
    work_center_pareto["total_downtime"]
    / work_center_pareto["total_downtime"].sum()
) * 100

work_center_pareto["cumulative_pct"] = (
    work_center_pareto["contribution_pct"].cumsum()
)

centers_to_80 = (
    np.searchsorted(
        work_center_pareto["cumulative_pct"].to_numpy(),
        80
    ) + 1
)

print(work_center_pareto.head(10).round(4))

print("Work centers required to reach 80%:", centers_to_80)
```

### 8.2 Work-Center Pareto Visualization

```python
fig, ax1 = plt.subplots(figsize=(16, 6))

ax1.bar(
    work_center_pareto["work_center_id"],
    work_center_pareto["total_downtime"],
    color="steelblue"
)

ax1.set_ylabel("Unplanned Downtime (minutes)")
ax1.set_xlabel("Manufacturing Work Center")
ax1.tick_params(axis="x", rotation=90)

ax2 = ax1.twinx()

ax2.plot(
    work_center_pareto["work_center_id"],
    work_center_pareto["cumulative_pct"],
    color="darkorange",
    marker="o",
    markersize=3
)

ax2.axhline(
    80,
    color="red",
    linestyle="--",
    label="80% Threshold"
)

ax2.set_ylabel("Cumulative Downtime (%)")
ax2.set_ylim(0, 105)
ax2.legend(loc="lower right")

plt.title("Manufacturing Work-Center Downtime Pareto Analysis")
plt.tight_layout()
plt.show()
```

### 8.3 Downtime Category Pareto Visualization

The following code reconstructs the category Pareto chart using the previously calculated category totals.

```python
category_pareto = pd.DataFrame({
    "Category": [
        "Mechanical",
        "Electrical",
        "Tooling",
        "Quality Hold",
        "Material",
        "Operator"
    ],
    "Downtime_Minutes": [
        91668.10,
        35032.70,
        23179.50,
        14965.90,
        13654.20,
        6751.30
    ]
})

category_pareto = category_pareto.sort_values(
    "Downtime_Minutes",
    ascending=False
)

category_pareto["Contribution_Pct"] = (
    category_pareto["Downtime_Minutes"]
    / category_pareto["Downtime_Minutes"].sum()
) * 100

category_pareto["Cumulative_Pct"] = (
    category_pareto["Contribution_Pct"].cumsum()
)

fig, ax1 = plt.subplots(figsize=(12, 6))

ax1.bar(
    category_pareto["Category"],
    category_pareto["Downtime_Minutes"],
    color="steelblue"
)

ax1.set_ylabel("Categorized Downtime (minutes)")
ax1.set_xlabel("Downtime Category")

ax2 = ax1.twinx()

ax2.plot(
    category_pareto["Category"],
    category_pareto["Cumulative_Pct"],
    color="darkorange",
    marker="o",
    linewidth=2
)

ax2.axhline(
    80,
    color="red",
    linestyle="--",
    label="80% Threshold"
)

ax2.set_ylabel("Cumulative Downtime (%)")
ax2.set_ylim(0, 105)
ax2.legend(loc="lower right")

plt.title("Manufacturing Downtime Category Pareto Analysis")
plt.tight_layout()
plt.show()
```

## 9. Analytical Limitations

- Synthetic manufacturing dataset.
- Unequal observation counts across work centers.
- Operating exposure differences require further evaluation.
- Downtime category reconciliation discrepancies remain.
- Category totals do not independently establish physical root causes.
- No actual equipment inspections were performed.
- No improvement program was implemented.
- No verified downtime savings were achieved.

## 10. Conclusion

Pareto analysis identified mechanical and electrical downtime as the dominant categorized contributors, accounting for approximately 68.39% of categorized unplanned downtime.

Work-center analysis demonstrated that downtime was broadly distributed throughout the manufacturing environment.

These findings support further evaluation of standardized condition-based preventive maintenance, mechanical and electrical inspections, and improved downtime reporting practices.

The results establish investigation priorities for subsequent hypothesis testing, root cause analysis, and improvement selection.
