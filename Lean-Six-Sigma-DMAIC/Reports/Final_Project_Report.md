# Final Project Report

## Reducing Unplanned Equipment Downtime in Aerospace Automated Manufacturing Cells Using Lean Six Sigma DMAIC

**Author:** Harold Wanton  
**Methodology:** Lean Six Sigma Green Belt — DMAIC  
**Project Classification:** Manufacturing Analytics and Equipment Reliability  
**Document Revision:** 1.1  
**Analytical Status:** Completed  
**Implementation Status:** Proposed — Not Implemented  

---

## 1. Abstract

This project applies Lean Six Sigma DMAIC methodology to evaluate unplanned equipment downtime, production achievement, maintenance performance, and equipment reliability within a synthetic aerospace automated manufacturing environment.

The analysis evaluated 3,000 manufacturing observations across 49 work centers using descriptive statistics, Pareto analysis, hypothesis testing, regression analysis, correlation analysis, maintenance performance comparisons, and structured root cause investigation.

Mechanical and electrical downtime categories accounted for 68.39% of categorized downtime. Work-center-adjusted regression analysis identified an association of approximately 67.80 additional minutes of unplanned downtime among failure-flagged records.

Records containing an affirmative planned maintenance flag exhibited 26.76% lower average unplanned downtime and 30.18% higher average reported MTBF.

A standardized condition-based preventive maintenance program was selected through weighted evaluation of six improvement alternatives.

A comprehensive Control Plan was developed to establish proposed performance targets, maintenance compliance requirements, corrective action procedures, and statistical process monitoring.

A subsequent analytical reproducibility audit identified floating-point precision errors affecting downtime reconciliation classifications. The corrected methodology established a reconciliation compliance baseline of 98.60% and passed all 14 corrected reconciliation validation checks while preserving the original downtime totals and primary Pareto findings.

The project demonstrates the application of manufacturing analytics and continuous improvement methodology without claiming verified operational implementation or realized financial benefits.

## 2. Introduction

Automated manufacturing environments depend on equipment reliability, maintenance effectiveness, production coordination, and consistent operational performance.

Unplanned equipment downtime can negatively affect production achievement, equipment availability, maintenance resources, and manufacturing schedules.

Lean Six Sigma provides a structured methodology for identifying operational problems, establishing measurable performance baselines, evaluating potential contributing factors, selecting improvement alternatives, and developing sustainable control mechanisms.

This project integrates Lean Six Sigma methodology with manufacturing analytics and equipment maintenance principles to develop an evidence-based reliability improvement framework.

## 3. Project Objectives

### 3.1 Primary Objective

Develop a proposed maintenance improvement strategy targeting a minimum 20% reduction in average unplanned equipment downtime.

### 3.2 Supporting Objectives

- Increase aggregate production achievement to at least 80%.
- Maintain an aggregate good-unit rate of at least 99.73%.
- Evaluate equipment failure indicators.
- Identify major downtime contributors.
- Evaluate reported MTTR and MTBF.
- Assess maintenance classification performance.
- Evaluate equipment condition relationships.
- Improve downtime reporting consistency.
- Develop a structured preventive maintenance strategy.
- Establish a comprehensive Control Plan.

## 4. Dataset and Analytical Environment

### 4.1 Dataset Information

| Attribute | Description |
|---|---|
| Dataset | MFG-005 Synthetic Line Performance |
| Source | XpertSystems |
| Manufacturing observations | 3,000 |
| Original variables | 118 |
| Manufacturing work centers | 49 |
| Earliest observation date | January 1, 2020 |
| Latest observation date | December 30, 2024 |
| Dataset classification | Synthetic manufacturing data |

Dataset source:

https://huggingface.co/datasets/xpertsystems/mfg005-sample

### 4.2 Analytical Tools

| Tool | Application |
|---|---|
| Python | Data preparation and statistical analysis |
| Pandas | Data manipulation and aggregation |
| NumPy | Numerical calculations |
| SciPy | Statistical hypothesis testing |
| Statsmodels | Regression analysis and statistical inference |
| Matplotlib | Data visualization |
| SQL | Supporting manufacturing performance analysis |
| Google Colab | Analytical development environment |
| GitHub | Documentation and portfolio publication |
| Mermaid | Process and cause-and-effect documentation |

### 4.3 Data Confidentiality

The project uses publicly available synthetic manufacturing data.

No proprietary employer maintenance records, restricted engineering documentation, or confidential production information were used.

The aerospace manufacturing context represents the professional application of the analytical methodology rather than an actual employer implementation.

## 5. Define Phase

### 5.1 Problem Statement

The synthetic manufacturing dataset exhibited substantial unplanned equipment downtime, reduced production achievement, and variability in equipment reliability.

The project was established to investigate potential contributing factors and develop a structured maintenance improvement strategy.

### 5.2 Project Scope

Included:

- Unplanned equipment downtime.
- Manufacturing work-center performance.
- Production achievement.
- Good-unit rates.
- Equipment failure indicators.
- Reported MTTR and MTBF.
- Maintenance classifications.
- Equipment condition scores.
- Downtime reporting accuracy.
- Proposed maintenance improvement strategies.

Excluded:

- Physical equipment modifications.
- Actual maintenance program implementation.
- Proprietary employer information.
- Verified equipment failure investigations.
- Actual implementation cost analysis.
- Verified financial savings.

### 5.3 Proposed Project Roles

| Role | Responsibility |
|---|---|
| Green Belt Project Leader | Project coordination, statistical analysis, and documentation |
| Mechanical SME | Mechanical equipment and maintenance expertise |
| Electrical/Controls SME | Electrical equipment and control system expertise |
| Reliability Engineer | Reliability analysis and maintenance optimization |
| Process Owner | Operational oversight and implementation approval |

These roles represent a simulated multidisciplinary project structure.

### 5.4 Define Phase Deliverables

- [Project Charter](../01-Define/Project_Charter.md)
- [Team Charter](../01-Define/Team_Charter.md)
- [Define Phase Overview](../01-Define/README.md)

## 6. Measure Phase

### 6.1 Data Validation

| Validation Indicator | Result |
|---|---:|
| Manufacturing observations | 3,000 |
| Original dataset variables | 118 |
| Duplicate rows | 0 |
| Missing data cells | 2,340 |
| Overall dataset completeness | 99.34% |
| Required analytical variables | 11 |
| Missing values in required variables | 0 |
| Invalid observation dates | 0 |
| Negative values in selected production and maintenance measurements | 0 |

All identified missing values occurred within the coolant consumption variable.

The variable was excluded from the required analytical scope without removing manufacturing observations.

### 6.2 Production Data Integrity

Validation confirmed:

- No actual production quantities exceeded planned production quantities.
- No good-unit quantities exceeded actual production quantities.
- No defective-unit quantities exceeded actual production quantities.
- Good units plus defective units equaled actual production for all records.
- No zero planned or actual production quantities were identified.

### 6.3 Baseline Manufacturing Performance

| Performance Indicator | Baseline |
|---|---:|
| Planned production | 2,219,673 |
| Actual production | 1,448,365 |
| Good units | 1,444,421 |
| Defective units | 3,944 |
| Production shortfall | 771,308 |
| Aggregate production achievement | 65.2513% |
| Aggregate good-unit rate | 99.7277% |
| Aggregate defect rate | 0.2723% |
| Total unplanned downtime | 190,980.6634 min |
| Average unplanned downtime | 63.6602 min |
| Average reported MTTR | 17.3336 min |
| Average reported MTBF | 198.6275 min |
| Failure-flagged records | 1,154 |
| Failure-flagged record proportion | 38.47% |

Production achievement is calculated as total actual production divided by total planned production.

It is not equivalent to overall equipment effectiveness (OEE).

### 6.4 Process Mapping

A conceptual manufacturing process map was developed to represent:

- Production scheduling.
- Equipment preparation and inspection.
- Manufacturing operations.
- Equipment failure identification.
- Maintenance response.
- Mechanical and electrical troubleshooting.
- Equipment readiness verification.
- Production recovery.
- Product quality inspection.
- Reliability and management review.

The process map represents a conceptual workflow rather than a verified employer-specific manufacturing process.

### 6.5 Measure Phase Deliverables

- [Data Collection Plan](../02-Measure/Data_Collection_Plan.md)
- [Process Map](../02-Measure/Process_Map.md)
- [Measure Phase Overview](../02-Measure/README.md)

## 7. Analyze Phase

### 7.1 Descriptive Statistical Analysis

| Variable | Mean | Standard Deviation | Median |
|---|---:|---:|---:|
| Unplanned downtime | 63.6602 | 51.3063 | 52.6000 |
| Record-level production achievement | 65.4626 | 13.8934 | 66.7896 |
| Record-level good-unit rate | 99.3623 | 0.6461 | 99.6476 |
| Reported MTTR | 17.3336 | 10.4203 | 15.9000 |
| Reported MTBF | 198.6275 | 136.4535 | 147.9000 |

Record-level percentage averages differ from aggregate production and quality ratios because individual records have different production quantities.

### 7.2 Distribution and Outlier Analysis

The interquartile range methodology identified the following statistical outliers:

| Variable | Outlier Records | Percentage |
|---|---:|---:|
| Unplanned downtime | 105 | 3.50% |
| Production achievement | 31 | 1.03% |
| Good-unit rate | 54 | 1.80% |
| Reported MTTR | 117 | 3.90% |
| Reported MTBF | 341 | 11.37% |

All 3,000 observations were retained.

Statistical outliers were not automatically classified as data errors.

High reported MTBF values may represent favorable reliability performance rather than abnormal equipment degradation.

### 7.3 Work-Center Pareto Analysis

| Work Center | Unplanned Downtime (min) | Share |
|---|---:|---:|
| WC-039 | 5,690.8927 | 2.9798% |
| WC-034 | 5,439.3775 | 2.8481% |
| WC-005 | 5,136.4291 | 2.6895% |
| WC-041 | 4,657.9000 | 2.4389% |
| WC-045 | 4,642.8000 | 2.4310% |
| WC-011 | 4,598.3300 | 2.4077% |
| WC-046 | 4,591.7000 | 2.4043% |
| WC-037 | 4,588.8000 | 2.4028% |
| WC-044 | 4,547.7990 | 2.3813% |
| WC-025 | 4,475.0000 | 2.3432% |

The ten highest-ranked work centers accounted for approximately 25.33% of total unplanned downtime.

Approximately 37 of the 49 work centers were required to reach 80% of total downtime.

The conventional 80/20 concentration pattern was not supported at the work-center level.

Differences in observation counts and operating exposure should be considered when comparing work centers.

### 7.4 Downtime Category Pareto Analysis

| Downtime Category | Total Minutes | Categorized Share |
|---|---:|---:|
| Mechanical | 91,668.10 | 49.4830% |
| Electrical | 35,032.70 | 18.9109% |
| Tooling | 23,179.50 | 12.5124% |
| Quality hold | 14,965.90 | 8.0787% |
| Material | 13,654.20 | 7.3706% |
| Operator | 6,751.30 | 3.6444% |
| Total | 185,251.70 | 100.00% |

Mechanical and electrical categories accounted for 126,700.80 minutes, representing 68.3939% of categorized downtime.

The three largest categories accounted for approximately 80.91% of categorized downtime.

### 7.5 Downtime Reconciliation

| Measurement Indicator | Corrected Result |
|---|---:|
| Reported downtime | 190,980.6634 min |
| Categorized downtime | 185,251.7000 min |
| Net discrepancy | 5,728.9634 min |
| Net discrepancy percentage | 2.9998% |
| Records within tolerance | 2,958 |
| Records outside tolerance | 42 |
| Undercategorized records | 38 |
| Overcategorized records | 4 |
| Undercategorized minutes | 5,739.2634 min |
| Overcategorized minutes | 0.8000 min |
| Within-tolerance net discrepancy | -9.5000 min |
| Analytical tolerance | 0.1 min, inclusive |
| Reconciliation compliance | 98.60% |

#### Numerical Precision Investigation

During the analytical reproducibility audit, floating-point representation errors were identified at the reconciliation tolerance boundary.

Three calculation methods were evaluated.

| Calculation Method | Within Tolerance | Outside Tolerance | Compliance |
|---|---:|---:|---:|
| Direct floating-point comparison | 2,605 | 395 | 86.8333% |
| Epsilon-adjusted comparison | 2,958 | 42 | 98.6000% |
| Rounded-difference comparison | 2,958 | 42 | 98.6000% |

A total of 699 records were identified near the 0.1-minute tolerance boundary.

The epsilon-adjusted methodology reclassified 353 records relative to the direct floating-point comparison.

The exact original unadjusted classification of 2,609 compliant records was not reproduced. Differences in arithmetic order or computational environment remain possible explanations but were not independently verified.

The corrected analytical methodology rounds record-level reconciliation differences to eight decimal places before applying the inclusive tolerance threshold.

Both corrected calculation methods produced identical record classifications.

#### Corrected Methodology Validation

| Validation Indicator | Result |
|---|---:|
| Validation checks performed | 14 |
| Validation checks passed | 14 |
| Validation checks failed | 0 |
| Overall validation | PASS |

The original reconciliation compliance of 86.97% was superseded by the corrected baseline of 98.60%.

The total net downtime discrepancy remains unchanged at 5,728.9634 minutes.

Reported downtime was retained as the primary performance indicator.

Categorized downtime was used as the denominator for category-level Pareto analysis.

Unreconciled downtime was not artificially allocated to individual categories.

The correction represents improved analytical accuracy and reproducibility rather than an actual operational performance improvement.

### 7.6 Hypothesis Testing

A supplementary baseline hypothesis test evaluated whether failure-flagged records exhibited greater average unplanned downtime than non-failure-flagged records.

Null hypothesis:

Mean downtime among failure-flagged records is less than or equal to mean downtime among non-failure-flagged records.

Alternative hypothesis:

Mean downtime among failure-flagged records is greater than mean downtime among non-failure-flagged records.

Significance level: 0.05.

| Indicator | Failure Flag: Yes | Failure Flag: No |
|---|---:|---:|
| Records | 1,154 | 1,846 |
| Mean downtime | 105.4113 min | 37.5601 min |
| Standard deviation | 52.1283 min | 28.4385 min |
| Median downtime | 94.20 min | 33.10 min |

| Statistical Test | Result |
|---|---:|
| Levene test statistic | 278.2786 |
| Levene test p-value | 8.168445e-60 |
| Welch t-statistic | 40.6008 |
| Welch one-sided p-value | 4.439303e-248 |
| Mann-Whitney U statistic | 1,920,929 |
| Mann-Whitney one-sided p-value | 2.929528e-301 |
| Observed mean difference | 67.8512 min |
| Two-sided 95% confidence interval | 64.5732–71.1291 min |

The supplementary null hypothesis was rejected.

Failure-flagged records exhibited significantly greater downtime under the applied baseline statistical tests.

The Mann-Whitney result provides supporting rank-based evidence rather than a direct test of the mean difference.

These initial tests did not adjust for work-center clustering.

The primary pre-improvement versus post-improvement hypotheses remain untested because no post-improvement measurements are available.

### 7.7 Regression Analysis

A work-center-adjusted ordinary least squares regression model was developed using cluster-robust standard errors.

Model specification:

```python
downtime_unplanned_minutes ~ failure_binary + C(work_center_id)
```

| Regression Indicator | Result |
|---|---:|
| Observations | 3,000 |
| Work-center clusters | 49 |
| Adjusted failure coefficient | 67.7991 min |
| Cluster-robust standard error | 1.7310 |
| t-statistic | 39.1675 |
| Two-sided p-value | 4.302251e-38 |
| 95% confidence interval | 64.3187–71.2795 min |
| R-squared | 0.4247 |
| Adjusted R-squared | 0.4151 |

The adjusted estimate remained consistent with the unadjusted mean difference.

Failure-flagged records were associated with approximately 67.80 additional minutes of downtime after accounting for work-center differences.

Other potential confounding variables were not independently controlled.

The regression result does not establish causation.

### 7.8 Correlation Analysis

| Downtime Relationship | Pearson | Spearman |
|---|---:|---:|
| Production achievement | -0.6891 | -0.6232 |
| Good-unit rate | -0.1579 | -0.1301 |
| Reported MTTR | 0.5149 | 0.6598 |
| Reported MTBF | -0.6476 | -0.8215 |
| Equipment failure flag | 0.6435 | 0.6771 |

The strongest absolute Spearman relationship involving downtime occurred with reported MTBF.

Higher reported MTBF was associated with lower unplanned downtime.

Higher reported MTTR and affirmative equipment failure flags were associated with greater unplanned downtime.

These correlations are descriptive and may be influenced by shared measurement definitions, synthetic data-generation mechanisms, and potential confounding.

### 7.9 Maintenance Classification Analysis

| Maintenance Type | Records | Failure Proportion | Mean Downtime |
|---|---:|---:|---:|
| Emergency | 299 | 41.47% | 66.9660 min |
| Preventive | 1,246 | 39.57% | 64.5364 min |
| Predictive | 415 | 35.66% | 64.3816 min |
| Corrective | 1,040 | 37.40% | 61.3722 min |

Emergency maintenance records exhibited the highest average downtime and failure-flagged record proportion.

These descriptive results do not establish the comparative effectiveness of maintenance strategies.

### 7.10 Planned Maintenance Analysis

| Indicator | Planned Flag: Yes | Planned Flag: No |
|---|---:|---:|
| Records | 250 | 2,750 |
| Average downtime | 47.6896 min | 65.1121 min |
| Average reported MTTR | 16.5404 min | 17.4057 min |
| Average reported MTBF | 252.2268 min | 193.7548 min |
| Failure-flagged proportion | 33.20% | 38.95% |
| Production achievement | 67.9017% | 65.0195% |

Records with an affirmative planned maintenance flag exhibited:

- 26.76% lower average unplanned downtime.
- 30.18% higher average reported MTBF.
- 5.75 percentage points lower failure-flagged record proportion.
- 2.88 percentage points higher production achievement.

These findings support further investigation of structured maintenance scheduling.

They do not establish that planned maintenance caused the observed differences.

### 7.11 Equipment Condition Analysis

| Condition Score Group | Records | Mean Downtime | Mean MTBF | Production Achievement |
|---|---:|---:|---:|---:|
| Score <= 4 | 86 | 148.9449 | 135.1523 | 46.2763% |
| Score > 4 to 6 | 1,455 | 70.3157 | 174.2282 | 62.9144% |
| Score > 6 to 8 | 1,403 | 52.4592 | 225.1679 | 67.8998% |
| Score > 8 | 56 | 40.3875 | 265.1232 | 77.0942% |

Higher equipment condition score groups exhibited more favorable descriptive reliability and manufacturing performance.

The highest condition score group exhibited approximately 72.88% lower average downtime than the lowest condition score group.

The extreme groups contained relatively few observations.

Condition score thresholds represent analytical groupings rather than approved equipment inspection acceptance criteria.

### 7.12 Root Cause Investigation

The Ishikawa 6M methodology and Five Whys analysis were used to organize potential contributing factors.

| Cause Category | Primary Investigation Areas |
|---|---|
| Machine | Mechanical degradation and electrical faults |
| Method | Maintenance scheduling and troubleshooting procedures |
| Measurement | Downtime reconciliation and documentation |
| Manpower | Technical training and operator inspection variability |
| Material | Tooling, material availability, and spare parts |
| Environment | Operating conditions, temperature, and loading |

The analytical findings support further investigation of preventive maintenance scheduling, equipment condition monitoring, mechanical and electrical inspections, and standardized troubleshooting.

Specific physical root causes remain unverified.

### 7.13 Analyze Phase Deliverables

- [Hypotheses](../03-Analyze/Hypotheses.md)
- [Descriptive Statistics](../03-Analyze/Descriptive_Statistics.md)
- [Distribution and Outlier Analysis](../03-Analyze/Distribution_and_Outlier_Analysis.md)
- [Pareto Analysis](../03-Analyze/Pareto_Analysis.md)
- [Hypothesis Testing](../03-Analyze/Hypothesis_Testing.md)
- [Regression Analysis](../03-Analyze/Regression_Analysis.md)
- [Correlation Analysis](../03-Analyze/Correlation_Analysis.md)
- [Maintenance Performance Analysis](../03-Analyze/Maintenance_Performance_Analysis.md)
- [Root Cause Analysis](../03-Analyze/Root_Cause_Analysis.md)
- [Analyze Phase Overview](../03-Analyze/README.md)

## 8. Improve Phase

### 8.1 Improvement Alternatives

Six improvement alternatives were developed:

1. Standardized condition-based preventive maintenance.
2. Mechanical and electrical inspection procedures.
3. Standardized equipment troubleshooting procedures.
4. Critical spare parts inventory optimization.
5. Operator inspection and technical training.
6. Improved downtime classification and reporting.

### 8.2 Weighted Evaluation Criteria

| Criterion | Weight |
|---|---:|
| Potential downtime reduction | 30% |
| Technical feasibility | 20% |
| Implementation cost | 15% |
| Sustainability | 15% |
| Implementation time | 10% |
| Safety and quality | 10% |
| Total | 100% |

Each alternative was evaluated using a five-point scoring scale.

Higher cost and time scores represent more favorable expected affordability and implementation duration.

Safety and quality compliance remain mandatory regardless of the weighted score.

### 8.3 Improvement Selection

| Rank | Improvement Alternative | Weighted Score |
|---:|---|---:|
| 1 | Condition-based preventive maintenance | 4.55 |
| 2 | Standardized troubleshooting | 4.45 |
| 3 | Mechanical and electrical inspections | 4.40 |
| 4 | Improved downtime reporting | 4.00 |
| 5 | Operator inspection and training | 3.70 |
| 6 | Critical spare parts optimization | 3.30 |

Scores represent preliminary engineering judgments.

The precision-corrected reconciliation findings were incorporated into the supporting measurement evidence for improved downtime reporting.

The original preliminary weighted decision scores were retained. Future implementation planning should reassess the reporting improvement alternative using the corrected baseline, validated operational requirements, and actual implementation costs.

The relatively small differences between the three highest-ranked alternatives warrant further review if implementation assumptions change.

### 8.4 Selected Improvement Strategy

The preferred strategy is a standardized condition-based preventive maintenance program incorporating:

- Equipment criticality assessment.
- Mechanical equipment inspections.
- Electrical and controls inspections.
- Equipment condition monitoring.
- Preventive maintenance scheduling.
- Standardized troubleshooting.
- Corrective action tracking.
- Maintenance documentation.
- Equipment reliability monitoring.

### 8.5 Proposed Implementation Roadmap

| Stage | Proposed Activity |
|---:|---|
| 1 | Review and validate baseline measurements |
| 2 | Validate candidate physical root causes |
| 3 | Establish equipment criticality |
| 4 | Develop approved inspection procedures |
| 5 | Establish condition-based maintenance requirements |
| 6 | Develop standardized troubleshooting procedures |
| 7 | Obtain safety and operational approvals |
| 8 | Conduct authorized pilot implementation |
| 9 | Collect comparable post-improvement measurements |
| 10 | Evaluate statistical and operational performance |
| 11 | Transition to sustained process monitoring |

No implementation activities were performed during this synthetic-data project.

### 8.6 Proposed Improvement Targets

| Performance Indicator | Baseline | Proposed Target |
|---|---:|---:|
| Total unplanned downtime | 190,980.6634 min | <= 152,784.5307 min |
| Average unplanned downtime | 63.6602 min | <= 50.9282 min |
| Production achievement | 65.2513% | >= 80.00% |
| Good-unit rate | 99.7277% | >= 99.73% |
| Average reported MTTR | 17.3336 min | <= 15.60 min |
| Average reported MTBF | 198.6275 min | >= 218.49 min |
| Failure-flagged proportion | 38.47% | <= 30.77% |
| Downtime reconciliation compliance | 98.60% | >= 99.00% |

Under comparable operating exposure, the proposed 20% downtime reduction corresponds to approximately 38,196.13 minutes or 636.60 hours.

These figures represent proposed targets rather than realized savings.

### 8.7 Improve Phase Deliverables

- [List of Possible Improvements](../04-Improve/List_of_Possible_Improvements.md)
- [Improve Phase Overview](../04-Improve/README.md)

## 9. Control Phase

### 9.1 Control Strategy

The proposed Control Plan establishes performance monitoring, maintenance accountability, corrective action procedures, statistical process monitoring, and continuous improvement requirements.

### 9.2 Maintenance Compliance Requirements

| Control Requirement | Proposed Target |
|---|---:|
| Preventive maintenance completion | >= 95% |
| Scheduled mechanical inspection completion | 100% |
| Scheduled electrical inspection completion | 100% |
| Critical deficiency resolution before authorized return to service | 100% |
| Downtime reconciliation compliance | >= 99% |
| Maintenance documentation completion | 100% |

The precision-corrected downtime reconciliation baseline is 98.60%, compared with the proposed compliance target of 99.00%.

At a comparable evaluation size of 3,000 records, achieving the proposed target would require 2,970 compliant records, representing 12 additional compliant records relative to the corrected baseline.

Future monitoring should consistently apply the validated rounded-difference methodology and the approved inclusive reconciliation tolerance.

The proposed target does not represent an achieved operational improvement.

### 9.3 Statistical Process Monitoring

| Performance Indicator | Proposed Monitoring Method |
|---|---|
| Unplanned downtime | Individuals and Moving Range chart |
| Production achievement | I-MR chart or suitable subgroup chart |
| Product defect proportion | P-chart |
| Failure-flagged proportion | P-chart, subject to assumptions |
| Reported MTTR | Individuals and Moving Range chart |
| Reported MTBF | Reliability trend analysis |
| Downtime categories | Pareto analysis |
| Preventive maintenance compliance | Run chart |

Statistical control limits must be developed using appropriate chronological data, validated measurement definitions, suitable subgroup structures, and evaluated process stability.

Performance targets must not be treated as statistical control limits.

### 9.4 Corrective Action Framework

The proposed corrective action process includes:

1. Identify performance deviations.
2. Address immediate safety and quality concerns.
3. Validate measurement accuracy.
4. Investigate potential contributing factors.
5. Assign corrective action responsibilities.
6. Complete authorized corrective actions.
7. Verify corrective action effectiveness.
8. Document findings and closure.
9. Continue performance monitoring.
10. Escalate unresolved or recurring issues.

### 9.5 Performance Review Schedule

| Frequency | Review Focus |
|---|---|
| Daily | Downtime, production, quality, and reporting accuracy |
| Weekly | Reliability indicators, PM compliance, and corrective actions |
| Monthly | Pareto analysis, work-center performance, and recurring failures |
| Quarterly | Maintenance strategy, training, and continuous improvement |

### 9.6 Control Phase Deliverables

- [Control Plan](../05-Control/Control_Plan.md)
- [Control Phase Overview](../05-Control/README.md)

## 10. Post-Improvement Validation Strategy

Future authorized implementation must be followed by comparable performance measurement.

The primary project hypotheses evaluate whether:

- Average unplanned downtime decreases.
- Aggregate production achievement increases.
- The aggregate good-unit rate exceeds the specified statistical threshold of 99.73%.

Operational quality acceptance requires a good-unit rate of at least 99.73%.

The proposed statistical quality hypothesis requires evidence of performance above that threshold.

Potential evaluation methods include:

- Welch's independent-samples t-test where appropriate.
- Nonparametric comparison methods.
- Bootstrap confidence intervals for aggregate production ratios.
- Appropriate proportion tests.
- Work-center-adjusted regression models.
- Cluster-aware statistical inference.
- Statistical process control.

Method selection must account for observation dependence, operating exposure, measurement structure, and potential confounding.

Statistical significance must be evaluated alongside practical engineering significance and operational requirements.

No post-improvement hypotheses have been tested.

## 11. Business and Engineering Implications

The analytical findings support potential applications in:

- Aerospace manufacturing.
- Industrial automation.
- Equipment reliability engineering.
- Maintenance planning and scheduling.
- Industrial equipment service.
- Manufacturing operations management.
- Technical project management.
- Asset performance management.
- Continuous improvement.
- Industrial technical support.

The proposed framework demonstrates how manufacturing performance measurements can support maintenance prioritization and structured engineering decisions.

Actual organizational benefits require operational validation.

## 12. Financial and Operational Benefit Assessment

The proposed downtime reduction target is approximately 636.60 hours under comparable operating exposure.

A future financial evaluation would require:

- Verified downtime reduction.
- Validated equipment operating costs.
- Maintenance labor costs.
- Replacement component costs.
- Implementation expenses.
- Production recovery measurements.
- Contribution margin or other approved financial measures.
- Review of overlapping downtime across equipment.

Summed downtime hours across multiple work centers must not automatically be interpreted as equivalent facility-wide production hours.

No financial savings, return on investment, or verified cost avoidance are claimed.

## 13. Project Limitations

The following limitations apply:

- Synthetic manufacturing data.
- Observational baseline analysis.
- Potential confounding variables.
- Potential synthetic data-generation dependencies.
- Unequal maintenance and equipment condition group sizes.
- Unverified physical equipment failure mechanisms.
- Reported MTTR and MTBF not independently reconstructed from event histories.
- Downtime category reconciliation discrepancies.
- Preliminary improvement evaluation scores.
- Unverified implementation costs.
- No actual maintenance program implementation.
- No post-improvement measurements.
- No established statistical control limits.
- No verified operational or financial savings.

These limitations are maintained throughout the project to preserve analytical transparency and professional integrity.

## 14. Reproducibility and Documentation

The project documentation includes:

- Analytical variable definitions.
- Data validation results.
- Statistical methodologies.
- Python analysis examples.
- Statistical result tables.
- Engineering interpretations.
- Proposed maintenance improvement alternatives.
- Weighted decision matrix.
- Root cause investigation framework.
- Performance monitoring requirements.
- Corrective action procedures.

Individual analysis documents provide additional methodological detail.

Some code examples require confirmation of original dataset column names before execution.

The published code and reported outputs should be independently reviewed during the repository verification process.

### 14.1 Analytical Reproducibility Audit

A separate Google Colab notebook was established to reproduce the published analytical results directly from the source dataset.

The reproducibility audit includes:

- Dataset integrity verification.
- Baseline performance indicator reproduction.
- Descriptive statistical reproduction.
- Distribution and outlier verification.
- Work-center Pareto reproduction.
- Source-derived downtime category Pareto reproduction.
- Numerical precision investigation.
- Corrected reconciliation methodology validation.

The reconciliation investigation identified floating-point representation errors affecting classification at the 0.1-minute tolerance boundary.

The corrected rounded-difference methodology was cross-validated against an epsilon-adjusted calculation.

All 14 corrected reconciliation validation checks passed.

Affected analytical documents, improvement planning documentation, and the proposed Control Plan require consistent application of the corrected results.

Additional statistical reproducibility checks and repository-wide documentation verification remain in progress.

The audit distinguishes verified analytical results, corrected numerical methodologies, preliminary engineering judgments, and proposed operational improvements.

## 15. Professional Competencies Demonstrated

| Competency | Application |
|---|---|
| Lean Six Sigma | Structured DMAIC methodology |
| Data analytics | Manufacturing data preparation and evaluation |
| Statistical analysis | Hypothesis testing, regression, and correlation |
| Reliability engineering principles | MTTR, MTBF, and equipment condition assessment |
| Mechanical maintenance principles | Mechanical inspection planning |
| Electrical maintenance principles | Electrical and controls inspection planning |
| Maintenance management | Preventive maintenance strategy development |
| Root cause analysis | Ishikawa and Five Whys methodology |
| Project management | Scope, objectives, roles, and implementation planning |
| Decision analysis | Weighted improvement selection |
| Data quality management | Dataset validation, downtime reconciliation, and numerical precision correction |
| Analytical reproducibility | Separate notebook reproduction and source-derived statistical verification |
| Analytical quality assurance | Numerical discrepancy investigation, tolerance boundary validation, and classification integrity checks |
| Technical revision management | Documented methodological corrections and cross-document consistency management |
| Continuous improvement | Control planning and performance monitoring |
| Technical documentation | Structured engineering reports and reproducible methods |

## 16. Project Conclusion

This project applied Lean Six Sigma DMAIC methodology to investigate unplanned equipment downtime, manufacturing performance, maintenance effectiveness, and equipment reliability within a synthetic aerospace automated manufacturing environment.

Analysis of 3,000 manufacturing observations across 49 work centers identified mechanical and electrical downtime categories as major contributors to categorized downtime.

Equipment failure flags exhibited a substantial positive association with unplanned downtime, while reported equipment reliability and planned maintenance indicators exhibited favorable descriptive relationships with manufacturing performance.

A standardized condition-based preventive maintenance program was selected through weighted evaluation of six improvement alternatives.

The proposed Control Plan establishes measurable performance targets, maintenance compliance requirements, statistical monitoring methods, corrective action procedures, and continuous improvement responsibilities.

The project demonstrates the integration of manufacturing analytics, maintenance engineering principles, statistical analysis, and structured project management.

Future authorized implementation and comparable post-improvement measurements are required to validate the effectiveness of the proposed improvement strategy.

## 17. Related Documentation

- [Executive Summary](Executive_Summary.md)
- [DMAIC Project Overview](../README.md)
- [Original Aerospace Automated Manufacturing Cell Analytics Project](../../README.md)
- [Dataset Source](https://huggingface.co/datasets/xpertsystems/mfg005-sample)
## 18. Revision History

| Revision | Description |
|---|---|
| 1.0 | Initial comprehensive Lean Six Sigma DMAIC final project report. |
| 1.1 | Incorporated precision-corrected downtime reconciliation results, documented numerical root cause investigation, updated performance monitoring requirements, and expanded analytical reproducibility documentation. |

Revision 1.1 preserves the original project objectives, primary statistical findings, proposed maintenance strategy, and operational performance targets.

The revision documents improvements in analytical accuracy and technical documentation without claiming verified operational improvements or financial savings.

---

## Author

**Harold Wanton**

Professional Portfolio Areas:

- Equipment Reliability
- Industrial Maintenance
- Aerospace Manufacturing
- Industrial Automation
- Manufacturing Analytics
- Lean Six Sigma
- Maintenance Optimization
- Technical Project Management

[GitHub Professional Portfolio](https://github.com/hwant2)
