# Phase 2 — Measure

## Purpose

Establish reliable baseline performance measurements for evaluating equipment downtime, production achievement, product quality, and equipment reliability.

## Dataset Overview

| Attribute | Description |
|---|---|
| Dataset | MFG-005 Synthetic Line Performance |
| Manufacturing records | 3,000 |
| Original variables | 118 |
| Work centers | 49 |
| Production shifts | 3 |
| Observation start | January 1, 2020 |
| Observation end | December 30, 2024 |
| Data type | Synthetic manufacturing data |

[Original Dataset](https://huggingface.co/datasets/xpertsystems/mfg005-sample)

## Data Validation Results

| Validation Check | Result |
|---|---|
| Duplicate records | 0 |
| Overall data completeness | 99.34% |
| Required measurement fields | 11 of 11 present |
| Missing values in required fields | 0 |
| Invalid observation dates | 0 |
| Negative values in selected numeric fields | 0 |
| Production quantity reconciliation errors | 0 |
| Records retained | 3,000 |

The coolant consumption variable contained 2,340 missing values and was excluded from the capstone analysis. No manufacturing records were removed.

## Baseline Performance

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
| Average MTTR | 17.3336 min |
| Average MTBF | 198.6275 min |
| Failure-flagged records | 1,154 |
| Failure-flagged record proportion | 38.4667% |

## Measurement Methodology

- Validate dataset structure and required variables.
- Evaluate missing values and duplicate records.
- Verify production quantity consistency.
- Establish operational definitions for performance metrics.
- Calculate baseline production and reliability indicators.
- Document measurement limitations and discrepancies.

## Analytical Tools

- Python
- Pandas
- NumPy
- SQL
- SQLite
- Google Colab

## Phase Deliverables

- Data Collection Plan
- Current-State Process Map
- Validated Baseline Performance Measurements

## Measurement Limitations

The dataset is synthetic and does not represent actual employer production records.

Production achievement is calculated as actual production divided by planned production. It is not equivalent to overall equipment effectiveness (OEE).

Failure-flagged records do not necessarily represent distinct equipment failure events.

All baseline measurements describe the supplied dataset. Post-improvement measurements are not available.
