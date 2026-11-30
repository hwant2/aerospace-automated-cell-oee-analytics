# Phase 3 — Analyze

## 1. Purpose

Apply statistical analysis and Lean Six Sigma analytical tools to identify significant contributors to unplanned equipment downtime, evaluate equipment reliability relationships, and investigate potential root causes.

## 2. Analytical Scope

- 3,000 synthetic manufacturing records
- 49 manufacturing work centers
- Three production shifts
- 118 original dataset variables
- Observation period: January 2020 – December 2024

## 3. Analytical Methods

| Method | Application |
|---|---|
| Descriptive statistics | Evaluate baseline performance and variability |
| Histograms | Examine measurement distributions |
| Box plots | Identify potential outliers |
| Interquartile range | Evaluate unusual observations |
| Pareto analysis | Prioritize downtime contributors |
| Levene's test | Evaluate variance differences |
| Welch's t-test | Compare failure-related downtime |
| Mann-Whitney U test | Evaluate distribution differences |
| Regression analysis | Adjust for work-center differences |
| Pearson correlation | Evaluate linear relationships |
| Spearman correlation | Evaluate monotonic relationships |
| Ishikawa diagram | Organize potential root causes |
| 5 Whys | Investigate potential underlying causes |

## 4. Key Statistical Findings

### Equipment Failure and Downtime

| Metric | Result |
|---|---:|
| Failure-flagged records | 1,154 |
| Non-failure-flagged records | 1,846 |
| Average downtime with failure flag | 105.4113 min |
| Average downtime without failure flag | 37.5601 min |
| Unadjusted mean difference | 67.8512 min |
| Work-center-adjusted difference | 67.7991 min |
| Adjusted 95% confidence interval | 64.3187–71.2795 min |
| Regression R-squared | 0.4247 |

Equipment failure flags were significantly associated with increased unplanned downtime.

The regression model included work-center fixed effects and work-center-clustered standard errors.

These findings establish statistical association, not verified causation.

### Downtime Category Analysis

| Downtime Category | Minutes | Share of Categorized Downtime |
|---|---:|---:|
| Mechanical | 91,668.10 | 49.48% |
| Electrical | 35,032.70 | 18.91% |
| Tooling | 23,179.50 | 12.51% |
| Quality hold | 14,965.90 | 8.08% |
| Material | 13,654.20 | 7.37% |
| Operator | 6,751.30 | 3.64% |
| Total | 185,251.70 | 100.00% |

Mechanical and electrical categories accounted for 68.39% of categorized downtime.

The three largest categories accounted for approximately 80.91% of categorized downtime.

### Work-Center Pareto Analysis

- Total work centers: 49
- Work centers required to reach 80% of downtime: 37
- Top ten work centers' downtime contribution: 25.33%

The conventional 80/20 concentration pattern was not supported at the work-center level.

This finding supports evaluating broader maintenance practices rather than concentrating exclusively on a small number of work centers.

### Correlation Analysis

| Variable Relationship | Pearson | Spearman |
|---|---:|---:|
| Downtime and production achievement | -0.6891 | -0.6232 |
| Downtime and MTTR | 0.5149 | 0.6598 |
| Downtime and MTBF | -0.6476 | -0.8215 |
| Downtime and failure flag | 0.6435 | 0.6771 |
| Downtime and good-unit rate | -0.1579 | -0.1301 |

### Planned Maintenance Comparison

| Metric | Planned Maintenance Flag: Yes | Planned Maintenance Flag: No |
|---|---:|---:|
| Records | 250 | 2,750 |
| Average unplanned downtime | 47.6896 min | 65.1121 min |
| Average reported MTBF | 252.2268 min | 193.7548 min |
| Failure-flagged record proportion | 33.20% | 38.95% |
| Production achievement | 67.90% | 65.02% |

Records with an affirmative planned maintenance flag exhibited approximately 26.76% lower average unplanned downtime.

This observational comparison supports further investigation of preventive maintenance practices but does not establish maintenance effectiveness or causation.

## 5. Potential Root Causes

- Mechanical component degradation
- Electrical and control system faults
- Inconsistent preventive maintenance scheduling
- Insufficient condition monitoring
- Nonstandard troubleshooting procedures
- Downtime reporting inconsistencies

These are candidate root causes requiring physical equipment inspection and operational validation.

## 6. Phase Deliverables

- Statistical hypotheses
- Descriptive statistical analysis
- Distribution and outlier analysis
- Pareto analysis
- Hypothesis testing
- Regression analysis
- Correlation analysis
- Maintenance performance comparison
- Root cause analysis

## 7. Analytical Limitations

- Synthetic manufacturing dataset
- Observational baseline analysis
- Potential unmeasured confounding variables
- Repeated observations within work centers
- Downtime category reconciliation discrepancies
- No implemented improvement
- No post-improvement measurements

Statistical significance does not independently establish causation or operational effectiveness.

## 8. Analyze Phase Conclusion

The analysis identified significant associations between equipment failure flags, unplanned downtime, production achievement, and reported reliability indicators.

Mechanical and electrical downtime categories represent the largest categorized improvement opportunities.

The findings provide an evidence-based foundation for evaluating a standardized condition-based preventive maintenance program during the Improve phase.
