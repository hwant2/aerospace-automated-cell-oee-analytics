# Executive Summary

## Reducing Unplanned Equipment Downtime in Aerospace Automated Manufacturing Cells Using Lean Six Sigma DMAIC

**Author:** Harold Wanton

**Methodology:** Lean Six Sigma Green Belt — DMAIC

**Project Classification:** Manufacturing Analytics, Equipment Reliability, and Maintenance Optimization

**Project Status:** Baseline Analysis and Improvement Planning Completed

**Implementation Status:** Proposed — Not Implemented

---

## 1. Executive Overview

This project applies Lean Six Sigma DMAIC methodology to evaluate unplanned equipment downtime, manufacturing performance, maintenance effectiveness, and equipment reliability within a synthetic aerospace automated manufacturing environment.

The analysis integrates statistical methods, manufacturing analytics, maintenance engineering principles, and structured continuous improvement techniques to identify potential reliability improvement opportunities.

A standardized condition-based preventive maintenance program was selected as the preferred improvement strategy following evaluation of six engineering alternatives.

The project establishes a comprehensive analytical and operational framework for future implementation, performance validation, and sustained process improvement.

## 2. Business Problem

Unplanned equipment downtime represents a significant operational challenge within automated manufacturing environments.

Equipment interruptions can contribute to:

- Reduced production achievement.
- Decreased equipment availability.
- Increased maintenance requirements.
- Production scheduling disruptions.
- Reduced operational efficiency.
- Increased potential maintenance costs.

The synthetic manufacturing dataset exhibited substantial unplanned downtime and production achievement below the proposed operational target.

## 3. Project Scope

| Attribute | Description |
|---|---|
| Dataset | MFG-005 Synthetic Line Performance |
| Manufacturing observations | 3,000 |
| Manufacturing work centers | 49 |
| Original dataset variables | 118 |
| Historical data period | January 2020–December 2024 |
| Overall dataset completeness | 99.34% |
| Project methodology | Define, Measure, Analyze, Improve, Control |
| Analysis environment | Python, Google Colab, SQL |
| Primary focus | Equipment reliability and unplanned downtime reduction |

The project uses synthetic manufacturing data and does not contain proprietary employer information.

## 4. Baseline Manufacturing Performance

| Performance Indicator | Baseline Result |
|---|---:|
| Planned production | 2,219,673 units |
| Actual production | 1,448,365 units |
| Good units produced | 1,444,421 units |
| Defective units produced | 3,944 units |
| Production shortfall | 771,308 units |
| Aggregate production achievement | 65.2513% |
| Aggregate good-unit rate | 99.7277% |
| Total unplanned downtime | 190,980.6634 min |
| Average unplanned downtime | 63.6602 min |
| Average reported MTTR | 17.3336 min |
| Average reported MTBF | 198.6275 min |
| Failure-flagged record proportion | 38.47% |

Production achievement represents actual production relative to planned production and is not equivalent to overall equipment effectiveness (OEE).

## 5. DMAIC Methodology

### Define

Established the project problem statement, objectives, scope, stakeholder responsibilities, project charter, and team charter.

### Measure

Validated manufacturing data, established baseline performance indicators, developed a data collection plan, and documented a conceptual manufacturing process map.

### Analyze

Applied statistical and engineering methods to evaluate equipment downtime, manufacturing performance, maintenance classifications, and potential root causes.

### Improve

Developed six potential improvement alternatives and selected a preferred maintenance improvement strategy using a weighted decision matrix.

### Control

Developed a proposed control plan incorporating performance monitoring, preventive maintenance compliance, statistical process control, corrective action procedures, and continuous improvement responsibilities.

## 6. Statistical and Engineering Methods

The project incorporated:

- Data validation and quality assessment.
- Descriptive statistical analysis.
- Distribution analysis.
- Interquartile range outlier analysis.
- Pareto analysis.
- Welch's independent-samples t-test.
- Mann-Whitney U test.
- Work-center-adjusted regression analysis.
- Cluster-robust statistical inference.
- Pearson correlation analysis.
- Spearman correlation analysis.
- Maintenance performance comparisons.
- Equipment condition score analysis.
- Ishikawa cause-and-effect analysis.
- Five Whys analysis.
- Weighted decision matrix evaluation.
- Statistical process control planning.

## 7. Key Analytical Findings

### 7.1 Mechanical and Electrical Downtime

Mechanical and electrical categories represented the largest contributors to categorized equipment downtime.

| Downtime Category | Total Minutes | Categorized Share |
|---|---:|---:|
| Mechanical | 91,668.10 | 49.48% |
| Electrical | 35,032.70 | 18.91% |
| Combined | 126,700.80 | 68.39% |

These findings support prioritizing mechanical and electrical equipment reliability investigations.

### 7.2 Equipment Failure Association

Work-center-adjusted regression analysis identified an association of approximately 67.80 additional minutes of unplanned downtime among failure-flagged records.

| Regression Indicator | Result |
|---|---:|
| Adjusted coefficient | 67.7991 min |
| Cluster-robust standard error | 1.7310 |
| 95% confidence interval | 64.3187–71.2795 min |
| Two-sided p-value | 4.302251e-38 |
| Model R-squared | 0.4247 |
| Manufacturing work centers | 49 |

The result establishes a statistically significant association within the synthetic dataset rather than a verified causal relationship.

### 7.3 Equipment Reliability Relationships

| Variable Relationship | Spearman Correlation |
|---|---:|
| Downtime and reported MTBF | -0.8215 |
| Downtime and reported MTTR | 0.6598 |
| Downtime and equipment failure flag | 0.6771 |
| Downtime and production achievement | -0.6232 |

The findings support further investigation of equipment reliability, maintenance response effectiveness, and production interruptions.

### 7.4 Planned Maintenance Performance

Records containing an affirmative planned maintenance flag exhibited more favorable descriptive performance.

| Performance Indicator | Observed Difference |
|---|---:|
| Average unplanned downtime | 26.76% lower |
| Average reported MTBF | 30.18% higher |
| Failure-flagged record proportion | 5.75 percentage points lower |
| Production achievement | 2.88 percentage points higher |

These comparisons support further evaluation of structured preventive maintenance scheduling.

The results do not independently establish maintenance effectiveness or causation.

### 7.5 Equipment Condition Performance

| Equipment Condition Score | Average Downtime | Production Achievement |
|---|---:|---:|
| Score <= 4 | 148.9449 min | 46.2763% |
| Score > 4 to 6 | 70.3157 min | 62.9144% |
| Score > 6 to 8 | 52.4592 min | 67.8998% |
| Score > 8 | 40.3875 min | 77.0942% |

Higher equipment condition score groups exhibited more favorable descriptive manufacturing and reliability performance.

Unequal group sizes and potential confounding require cautious interpretation.

### 7.6 Downtime Reporting Accuracy

The analysis identified discrepancies between reported and categorized downtime.

A subsequent analytical reproducibility audit identified floating-point representation errors affecting record classification at the 0.1-minute reconciliation tolerance boundary.

| Measurement Indicator | Corrected Result |
|---|---:|
| Reported downtime | 190,980.6634 min |
| Categorized downtime | 185,251.7000 min |
| Net reconciliation discrepancy | 5,728.9634 min |
| Net discrepancy percentage | 2.9998% |
| Records within reconciliation tolerance | 2,958 |
| Records outside reconciliation tolerance | 42 |
| Undercategorized records | 38 |
| Overcategorized records | 4 |
| Corrected reconciliation compliance | 98.60% |
| Proposed reconciliation target | 99.00% |

The corrected methodology rounds record-level reconciliation differences to eight decimal places before applying the inclusive 0.1-minute tolerance.

An epsilon-adjusted comparison produced identical corrected classifications.

All 14 corrected reconciliation validation checks passed.

The original reconciliation compliance of 86.97% was superseded by the corrected baseline of 98.60%.

The total net downtime discrepancy remains unchanged at 5,728.9634 minutes.

The findings support continued improvement of downtime classification, documentation, and measurement reconciliation.

The correction demonstrates improved analytical accuracy and reproducibility rather than an actual operational performance improvement.

## 8. Proposed Improvement Alternatives

Six improvement alternatives were evaluated:

1. Standardized condition-based preventive maintenance.
2. Mechanical and electrical inspection procedures.
3. Standardized equipment troubleshooting procedures.
4. Critical spare parts inventory optimization.
5. Operator inspection and technical training.
6. Improved downtime classification and reporting.

The evaluation incorporated potential downtime reduction, technical feasibility, implementation cost, sustainability, implementation time, and safety and quality considerations.

## 9. Selected Improvement Strategy

### Standardized Condition-Based Preventive Maintenance

The selected strategy received a preliminary weighted decision score of 4.55 out of 5.00.

The proposed maintenance program incorporates:

- Equipment criticality assessments.
- Standardized equipment condition assessments.
- Mechanical inspection procedures.
- Electrical and controls inspection procedures.
- Preventive maintenance scheduling.
- Standardized troubleshooting procedures.
- Corrective action tracking.
- Equipment reliability monitoring.
- Improved maintenance documentation.

The selected strategy addresses multiple analytical findings while establishing a framework for future reliability improvement.

The weighted evaluation represents preliminary engineering judgment rather than measured implementation effectiveness.

## 10. Proposed Performance Targets

| Performance Indicator | Baseline | Proposed Target |
|---|---:|---:|
| Total unplanned downtime | 190,980.6634 min | <= 152,784.5307 min |
| Average unplanned downtime | 63.6602 min | <= 50.9282 min |
| Production achievement | 65.2513% | >= 80.00% |
| Good-unit rate | 99.7277% | >= 99.73% |
| Average reported MTTR | 17.3336 min | <= 15.60 min |
| Average reported MTBF | 198.6275 min | >= 218.49 min |
| Failure-flagged record proportion | 38.47% | <= 30.77% |
| Downtime reconciliation | 98.60% | >= 99.00% |

The proposed primary improvement objective is a 20% reduction in average unplanned equipment downtime.

Under comparable operating exposure, the corresponding total downtime reduction target is approximately:

- 38,196.13 minutes.
- 636.60 hours.

These values represent proposed improvement targets and not verified operational savings.

## 11. Proposed Sustainability Framework

The Control Plan establishes requirements for:

- Daily manufacturing performance monitoring.
- Weekly equipment reliability reviews.
- Preventive maintenance compliance of at least 95%.
- Scheduled mechanical and electrical inspection completion of 100%.
- Maintenance documentation completion of 100%.
- Downtime reconciliation compliance of at least 99%.
- Corrective action tracking.
- Statistical process control.
- Monthly downtime Pareto analysis.
- Quarterly maintenance strategy reviews.

Statistical control limits must be established using appropriate chronological measurements and validated process stability.

## 12. Professional Competencies Demonstrated

| Competency | Project Application |
|---|---|
| Lean Six Sigma | Complete DMAIC documentation |
| Manufacturing analytics | Production and downtime performance evaluation |
| Reliability engineering principles | MTTR, MTBF, and equipment condition analysis |
| Maintenance planning | Preventive maintenance strategy development |
| Statistical analysis | Hypothesis testing, regression, and correlation |
| Root cause investigation | Ishikawa diagram and Five Whys methodology |
| Data quality management | Dataset validation and downtime reconciliation |
| Data quality management | Dataset validation, downtime reconciliation, and numerical precision correction |
| Analytical reproducibility | Independent notebook reproduction, numerical discrepancy investigation, and corrected methodology validation |
| Analytical quality assurance | Floating-point boundary investigation, classification integrity checks, and reconciliation verification |
| Engineering decision-making | Weighted improvement selection |
| Project management | Project charter, scope, responsibilities, and milestones |
| Continuous improvement | Performance targets and sustainability framework |
| Technical documentation | Reproducible analytical methods and structured reporting |
| Python programming | Statistical analysis and data visualization |
| SQL | Supporting manufacturing performance analysis |

## 13. Business and Engineering Value

The project demonstrates a structured approach to connecting manufacturing performance data with equipment maintenance and reliability improvement opportunities.

Potential organizational applications include:

- Aerospace manufacturing.
- Automated production systems.
- Industrial equipment maintenance.
- Reliability engineering.
- Maintenance planning and scheduling.
- Equipment service operations.
- Manufacturing process improvement.
- Industrial technical support.
- Asset performance management.

The analytical framework can be adapted to operational environments using validated equipment histories, maintenance records, production measurements, and approved engineering procedures.

## 14. Project Limitations

- The project uses synthetic manufacturing data.
- Statistical associations do not establish causation.
- Physical equipment failure mechanisms were not independently verified.
- Improvement scores represent preliminary engineering judgments.
- Implementation costs have not been independently estimated.
- No actual maintenance improvement program was implemented.
- No post-improvement measurements are available.
- No statistical control limits have been established.
- No actual operational savings have been achieved.
- No verified financial benefits have been calculated.

## 15. Project Documentation

| DMAIC Phase | Documentation |
|---|---|
| Define | [Define Phase](../01-Define/README.md) |
| Measure | [Measure Phase](../02-Measure/README.md) |
| Analyze | [Analyze Phase](../03-Analyze/README.md) |
| Improve | [Improve Phase](../04-Improve/README.md) |
| Control | [Control Phase](../05-Control/README.md) |

## 16. Executive Conclusion

This Lean Six Sigma Green Belt capstone demonstrates the application of statistical analysis, manufacturing analytics, equipment reliability principles, maintenance planning, and structured continuous improvement methodology.

The analysis identified mechanical and electrical downtime categories, equipment failure indicators, reported equipment reliability, maintenance scheduling, and equipment condition as important areas for further investigation.

A standardized condition-based preventive maintenance program was selected as the preferred improvement strategy, supported by a comprehensive proposed Control Plan.

The project establishes a reproducible analytical foundation and structured improvement framework for future authorized implementation and operational validation.

The analytical reproducibility audit demonstrated the importance of numerical precision, consistent measurement definitions, and transparent documentation.

A floating-point tolerance classification issue was investigated and corrected, producing a validated reconciliation compliance baseline of 98.60%.

All 14 corrected reconciliation validation checks passed while preserving the original reported downtime totals and primary Pareto findings.

This correction demonstrates analytical quality assurance and methodological improvement without claiming operational performance gains.

The completed analytical work demonstrates the ability to translate manufacturing data into evidence-based maintenance recommendations while maintaining appropriate distinctions between statistical findings, engineering hypotheses, proposed targets, and verified operational results.

## 17. Revision History

| Revision | Description |
|---|---|
| 1.0 | Initial executive summary of the Lean Six Sigma DMAIC capstone. |
| 1.1 | Updated reconciliation results, documented numerical precision correction, and expanded demonstrated analytical quality assurance competencies. |

Revision 1.1 preserves the original project objectives, primary statistical findings, selected improvement strategy, and proposed operational performance targets.

---

## Author

**Harold Wanton**

Professional Portfolio Focus:

- Equipment Reliability
- Industrial Maintenance
- Aerospace Manufacturing
- Manufacturing Analytics
- Lean Six Sigma
- Maintenance Optimization
- Industrial Automation
- Technical Project Management

[GitHub Professional Portfolio](https://github.com/hwant2)
