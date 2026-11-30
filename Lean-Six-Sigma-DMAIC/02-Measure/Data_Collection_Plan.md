# Lean Six Sigma Green Belt — Data Collection Plan

## 1. Purpose

Establish a structured data collection and validation methodology to evaluate unplanned equipment downtime, production achievement, product quality, and equipment reliability.

## 2. Data Source

| Attribute | Description |
|---|---|
| Dataset | MFG-005 Synthetic Line Performance |
| Data collection method | Secondary dataset analysis |
| Manufacturing records | 3,000 |
| Original variables | 118 |
| Work centers | 49 |
| Production shifts | 3 |
| Observation period | January 1, 2020 – December 30, 2024 |
| Analysis environment | Google Colab |
| Data processing tools | Python, Pandas, NumPy, SQL, SQLite |

[Original Dataset](https://huggingface.co/datasets/xpertsystems/mfg005-sample)

## 3. Required Measurement Variables

| Variable | Data Type | Measurement Purpose |
|---|---|---|
| work_center_id | Categorical | Identify manufacturing work centers |
| shift_date | Date | Establish observation periods |
| shift_number | Discrete | Identify production shifts |
| downtime_unplanned_minutes | Continuous | Measure unplanned downtime |
| planned_production_quantity | Discrete | Establish production targets |
| actual_production_quantity | Discrete | Measure actual production |
| good_units_produced | Discrete | Measure acceptable production |
| defective_units_produced | Discrete | Measure defective production |
| equipment_failure_flag | Binary categorical | Identify failure-flagged records |
| mttr_minutes | Continuous | Evaluate reported repair-time metrics |
| mtbf_minutes | Continuous | Evaluate reported reliability metrics |

## 4. Operational Definitions

### Total Unplanned Downtime

Sum of reported unplanned downtime minutes across all included manufacturing records.

### Average Unplanned Downtime

Total unplanned downtime divided by the number of manufacturing records.

### Production Achievement

Total actual production divided by total planned production, multiplied by 100.

### Good-Unit Rate

Total good units divided by total actual production, multiplied by 100.

### Defect Rate

Total defective units divided by total actual production, multiplied by 100.

### Failure-Flagged Record Proportion

Number of records containing an affirmative equipment failure flag divided by the total number of records, multiplied by 100.

### Mean Time to Repair (MTTR)

Arithmetic mean of the dataset's reported MTTR values.

### Mean Time Between Failures (MTBF)

Arithmetic mean of the dataset's reported MTBF values.

The reported MTTR and MTBF averages are record-level summaries, not independently reconstructed equipment reliability estimates.

## 5. Data Collection Responsibilities

| Role | Proposed Responsibility |
|---|---|
| Green Belt Project Leader | Data collection, validation, and documentation |
| Mechanical SME | Review mechanical maintenance measurements |
| Electrical/Controls SME | Review electrical and automation measurements |
| Reliability Engineer | Review reliability indicators and statistical methods |
| Process Owner | Review measurement requirements and operational applicability |

Responsibilities represent a simulated project team.

## 6. Data Validation Procedures

- Verify dataset dimensions and required measurement fields.
- Identify duplicate manufacturing records.
- Evaluate missing values.
- Validate observation dates.
- Identify invalid negative numeric measurements.
- Verify actual production does not exceed planned production.
- Verify good and defective units reconcile with actual production.
- Confirm equipment failure flag categories.
- Document data exclusions and measurement limitations.

## 7. Executed Data Validation Results

| Validation Check | Result |
|---|---:|
| Original records | 3,000 |
| Records retained | 3,000 |
| Duplicate records | 0 |
| Missing cells across original dataset | 2,340 |
| Overall completeness | 99.34% |
| Required measurement fields available | 11 of 11 |
| Missing values in required fields | 0 |
| Invalid observation dates | 0 |
| Negative values in selected numeric fields | 0 |
| Production reconciliation errors | 0 |

All 2,340 missing values occurred in the coolant_consumption_litres variable, representing 78% of that field.

The variable was excluded from the capstone analysis. No manufacturing records were removed.

## 8. Production Shift Distribution

| Shift | Records |
|---|---:|
| Shift 1 | 1,335 |
| Shift 2 | 1,026 |
| Shift 3 | 639 |
| Total | 3,000 |

## 9. Equipment Failure Flag Distribution

| Failure Flag | Records | Percentage |
|---|---:|---:|
| Yes | 1,154 | 38.47% |
| No | 1,846 | 61.53% |
| Total | 3,000 | 100.00% |

Failure-flagged records do not necessarily represent distinct equipment failure events.

## 10. Downtime Category Reconciliation

Reported unplanned downtime was compared with the sum of the available downtime categories.

The analytical reconciliation tolerance was established at 0.1 minute per record, inclusive.

Following the analytical reproducibility audit, record-level reconciliation differences are rounded to eight decimal places before applying the tolerance threshold.

| Reconciliation Metric | Corrected Result |
|---|---:|
| Total reported downtime | 190,980.6634 min |
| Total categorized downtime | 185,251.7000 min |
| Net reconciliation discrepancy | 5,728.9634 min |
| Net discrepancy percentage | 2.9998% |
| Records within tolerance | 2,958 |
| Undercategorized records outside tolerance | 38 |
| Overcategorized records outside tolerance | 4 |
| Records outside tolerance | 42 |
| Reconciliation compliance | 98.60% |
| Undercategorized minutes | 5,739.2634 min |
| Overcategorized minutes | 0.8000 min |
| Within-tolerance net discrepancy | -9.5000 min |

### 10.1 Measurement and Numerical Precision Requirements

The following standardized reconciliation procedure shall be used for future analytical reproduction:

1. Calculate the sum of the six available downtime categories for each record.
2. Subtract categorized downtime from reported unplanned downtime.
3. Round the resulting difference to eight decimal places.
4. Classify records with an absolute difference of 0.1 minute or less as within tolerance.
5. Classify differences greater than 0.1 minute as undercategorized.
6. Classify differences less than -0.1 minute as overcategorized.
7. Calculate reconciliation compliance as the percentage of records within tolerance.

### 10.2 Analytical Validation

The reproducibility audit identified floating-point representation errors affecting classifications at the reconciliation tolerance boundary.

The rounded-difference methodology was independently cross-validated against an epsilon-adjusted comparison.

Both corrected methodologies produced identical record classifications.

All 14 corrected reconciliation validation checks passed.

The original reconciliation compliance of 86.97% was superseded by the corrected baseline of 98.60%.

Reported unplanned downtime was retained as the primary performance measurement.

Categorized downtime was used as the denominator for downtime category Pareto analysis.

Unreconciled downtime was not artificially assigned to individual categories.

The corrected methodology improves measurement accuracy and analytical reproducibility without changing the original downtime totals or representing an actual operational improvement.



## 11. Validated Baseline Performance

| Performance Metric | Baseline |
|---|---:|
| Planned production | 2,219,673 units |
| Actual production | 1,448,365 units |
| Good units | 1,444,421 |
| Defective units | 3,944 |
| Production shortfall | 771,308 units |
| Production achievement | 65.2513% |
| Good-unit rate | 99.7277% |
| Defect rate | 0.2723% |
| Total unplanned downtime | 190,980.6634 min |
| Average unplanned downtime | 63.6602 min |
| Average reported MTTR | 17.3336 min |
| Average reported MTBF | 198.6275 min |

## 12. Future Measurement Requirements

Following authorized implementation of the proposed improvement:

- Collect comparable post-improvement measurements.
- Maintain consistent operational definitions.
- Evaluate equivalent production exposure.
- Monitor differences across work centers and shifts.
- Reconcile downtime classifications.
- Validate measurement completeness.
- Conduct appropriate statistical comparisons.

## 13. Data Limitations

This project uses synthetic manufacturing data.

The dataset does not represent actual employer production records, and no physical measurement system validation was performed.

Production achievement is not equivalent to overall equipment effectiveness (OEE).

Reported statistical relationships do not independently establish causation.

Post-improvement measurements and verified operational results are not available.

## 14. Measure Phase Conclusion

All 3,000 manufacturing records were retained for analysis. Required measurement fields were complete, and production quantity reconciliation checks identified no errors.

The validated baseline provides the foundation for statistical analysis, potential root cause investigation, improvement selection, and future process control planning.
