# Lean Six Sigma Green Belt — DMAIC Capstone

## Reducing Unplanned Equipment Downtime in Aerospace Automated Manufacturing Cells

**Author:** Harold Wanton  
**Methodology:** Lean Six Sigma DMAIC  
**Project Focus:** Equipment Reliability, Manufacturing Analytics, and Maintenance Optimization  
**Analytical Status:** Completed  
**Implementation Status:** Proposed — Not Implemented  

![Methodology](https://img.shields.io/badge/Methodology-Lean%20Six%20Sigma-green)
![DMAIC](https://img.shields.io/badge/DMAIC-5%20Phases%20Documented-blue)
![Python](https://img.shields.io/badge/Python-Analytics-3776AB)
![SQL](https://img.shields.io/badge/SQL-Manufacturing%20Analytics-orange)
![Dataset](https://img.shields.io/badge/Dataset-Synthetic-lightgrey)
![Implementation](https://img.shields.io/badge/Implementation-Proposed-yellow)

---

## 1. Project Overview

This Lean Six Sigma Green Belt capstone applies the Define, Measure, Analyze, Improve, and Control methodology to investigate unplanned equipment downtime, manufacturing performance, maintenance effectiveness, and equipment reliability.

The project integrates statistical analysis, manufacturing analytics, mechanical and electrical maintenance principles, reliability analysis, and structured continuous improvement methodology.

A standardized condition-based preventive maintenance program was selected through weighted evaluation of six improvement alternatives.

The completed analytical work establishes a framework for future authorized implementation, performance validation, and sustained equipment reliability improvement.

## 2. Executive Documentation

| Document | Description |
|---|---|
| [Executive Summary](Reports/Executive_Summary.md) | Management-level overview of project findings and recommendations |
| [Final Project Report](Reports/Final_Project_Report.md) | Comprehensive technical report covering all five DMAIC phases |
| [Lessons Learned](Reports/Lessons_Learned.md) | Professional reflection, technical competencies, and future development opportunities |

### 2.1 Analytical Reproducibility and Validation

The analytical findings were independently recalculated
in a separate Google Colab validation notebook.

| Validation Indicator | Result |
|---|---:|
| Analytical stages completed | 10/10 |
| Automated validation checks executed | 694 |
| Successful checks | 689 |
| Historical superseded checks | 5 |
| Unresolved numerical failures | 0 |
| Historical cumulative validation rate | 99.28% |
| Corrected downtime reconciliation compliance | 98.60% |

| Reproducibility Resource | Description |
|---|---|
| [Analytical Reproducibility Report](REPRODUCIBILITY.md) | Comprehensive validation results, numerical precision corrections, software environment, and methodological limitations |
| [Reproducibility Notebook](DMAIC_Reproducibility_Validation.ipynb) | Executed Python calculations, statistical analyses, validation checks, and visualizations |
| [Python Dependencies](requirements.txt) | Exact package versions observed during analytical validation |

The five historical reconciliation failures were
superseded following a documented numerical precision
correction.

All 14 corrected reconciliation validation checks passed.

No unresolved numerical validation failures remain.

The audit establishes computational reproducibility
within the observed execution environment rather than
verified operational improvement effectiveness.

## 3. Project at a Glance

| Project Attribute | Result |
|---|---:|
| Manufacturing observations analyzed | 3,000 |
| Manufacturing work centers | 49 |
| Original dataset variables | 118 |
| Dataset completeness | 99.34% |
| DMAIC phases documented | 5 |
| Improvement alternatives evaluated | 6 |
| Historical data period | 2020–2024 |
| Proposed downtime reduction | 20% |

## 4. Baseline Manufacturing Performance

| Performance Indicator | Baseline |
|---|---:|
| Planned production | 2,219,673 units |
| Actual production | 1,448,365 units |
| Good units produced | 1,444,421 units |
| Defective units produced | 3,944 units |
| Production shortfall | 771,308 units |
| Aggregate production achievement | 65.2513% |
| Aggregate good-unit rate | 99.7277% |
| Aggregate defect rate | 0.2723% |
| Total unplanned downtime | 190,980.6634 min |
| Average unplanned downtime | 63.6602 min |
| Average reported MTTR | 17.3336 min |
| Average reported MTBF | 198.6275 min |
| Failure-flagged record proportion | 38.47% |

Production achievement represents actual production relative to planned production and is not equivalent to overall equipment effectiveness (OEE).

## 5. DMAIC Methodology

```mermaid
flowchart LR
    A[Define] --> B[Measure]
    B --> C[Analyze]
    C --> D[Improve]
    D --> E[Control]
    E -. Continuous Improvement .-> A
```

| Phase | Primary Objective | Documentation Status |
|---|---|---|
| Define | Establish the problem, scope, objectives, and responsibilities | Complete |
| Measure | Validate data and establish baseline performance | Complete |
| Analyze | Evaluate downtime contributors and candidate root causes | Complete |
| Improve | Evaluate and select proposed improvement alternatives | Complete |
| Control | Establish proposed performance monitoring and sustainability requirements | Complete |

Documentation completion does not represent actual operational implementation.

## 6. Complete DMAIC Documentation

### Phase 1 — Define

[Define Phase Overview](01-Define/README.md)

| Deliverable | Description |
|---|---|
| [Project Charter](01-Define/Project_Charter.md) | Problem statement, project objectives, scope, milestones, and responsibilities |
| [Team Charter](01-Define/Team_Charter.md) | Simulated multidisciplinary team structure, accountability, and communication requirements |

### Phase 2 — Measure

[Measure Phase Overview](02-Measure/README.md)

| Deliverable | Description |
|---|---|
| [Data Collection Plan](02-Measure/Data_Collection_Plan.md) | Measurement definitions, data validation, and baseline performance |
| [Process Map](02-Measure/Process_Map.md) | Conceptual manufacturing, maintenance, and quality assurance workflow |

### Phase 3 — Analyze

[Analyze Phase Overview](03-Analyze/README.md)

| Deliverable | Description |
|---|---|
| [Hypotheses](03-Analyze/Hypotheses.md) | Primary improvement hypotheses and supplementary analytical hypotheses |
| [Descriptive Statistics](03-Analyze/Descriptive_Statistics.md) | Statistical distributions and baseline performance measurements |
| [Distribution and Outlier Analysis](03-Analyze/Distribution_and_Outlier_Analysis.md) | Distribution characteristics and interquartile range analysis |
| [Pareto Analysis](03-Analyze/Pareto_Analysis.md) | Work-center downtime prioritization |
| [Hypothesis Testing](03-Analyze/Hypothesis_Testing.md) | Welch's t-test and Mann-Whitney U test |
| [Regression Analysis](03-Analyze/Regression_Analysis.md) | Work-center-adjusted regression with cluster-robust inference |
| [Correlation Analysis](03-Analyze/Correlation_Analysis.md) | Pearson and Spearman correlation analysis |
| [Maintenance Performance Analysis](03-Analyze/Maintenance_Performance_Analysis.md) | Maintenance classifications, downtime categories, and equipment condition |
| [Root Cause Analysis](03-Analyze/Root_Cause_Analysis.md) | Ishikawa 6M methodology and Five Whys investigation |

### Phase 4 — Improve

[Improve Phase Overview](04-Improve/README.md)

| Deliverable | Description |
|---|---|
| [List of Possible Improvements](04-Improve/List_of_Possible_Improvements.md) | Six improvement alternatives, weighted decision matrix, and proposed implementation strategy |

### Phase 5 — Control

[Control Phase Overview](05-Control/README.md)

| Deliverable | Description |
|---|---|
| [Control Plan](05-Control/Control_Plan.md) | Performance monitoring, statistical process control planning, maintenance compliance, and corrective action procedures |

## 7. Key Analytical Findings

### 7.1 Mechanical and Electrical Downtime

| Category | Downtime Minutes | Categorized Share |
|---|---:|---:|
| Mechanical | 91,668.10 | 49.48% |
| Electrical | 35,032.70 | 18.91% |
| Combined | 126,700.80 | 68.39% |

Mechanical and electrical categories accounted for approximately 68.39% of categorized downtime.

This finding supports prioritizing mechanical and electrical reliability investigations.

### 7.2 Equipment Failure Association

Work-center-adjusted regression analysis identified an association of approximately 67.80 additional minutes of downtime among failure-flagged records.

| Regression Indicator | Result |
|---|---:|
| Observations | 3,000 |
| Work-center clusters | 49 |
| Adjusted coefficient | 67.7991 min |
| Cluster-robust standard error | 1.7310 |
| 95% confidence interval | 64.3187–71.2795 min |
| Two-sided p-value | 4.302251e-38 |
| R-squared | 0.4247 |

The regression establishes a statistical association within the synthetic dataset rather than a verified causal relationship.

### 7.3 Equipment Reliability Relationships

| Downtime Relationship | Spearman Correlation |
|---|---:|
| Reported MTBF | -0.8215 |
| Reported MTTR | 0.6598 |
| Equipment failure flag | 0.6771 |
| Production achievement | -0.6232 |

### 7.4 Planned Maintenance Performance

Records containing an affirmative planned maintenance flag exhibited:

- 26.76% lower average unplanned downtime.
- 30.18% higher average reported MTBF.
- 5.75 percentage points lower failure-flagged record proportion.
- 2.88 percentage points higher production achievement.

These descriptive comparisons support further investigation of preventive maintenance scheduling.

They do not establish that planned maintenance caused the observed differences.

### 7.5 Equipment Condition Performance

| Equipment Condition Score | Average Downtime | Production Achievement |
|---|---:|---:|
| Score <= 4 | 148.94 min | 46.28% |
| Score > 4 to 6 | 70.32 min | 62.91% |
| Score > 6 to 8 | 52.46 min | 67.90% |
| Score > 8 | 40.39 min | 77.09% |

Higher equipment condition score groups exhibited more favorable descriptive manufacturing and reliability performance.

Unequal group sizes and potential confounding require cautious interpretation.

### 7.6 Data Quality and Downtime Reconciliation

| Measurement Indicator | Result |
|---|---:|
| Reported downtime | 190,980.6634 min |
| Categorized downtime | 185,251.7000 min |
| Net discrepancy | 5,728.9634 min |
| Records outside reconciliation tolerance | 42 |
| Baseline reconciliation compliance | 98.60% |

Reported downtime was retained as the primary performance indicator.

Categorized downtime was used for category-level Pareto analysis.

## 8. Improvement Selection

Six potential improvement alternatives were evaluated using a weighted decision matrix.

| Rank | Improvement Alternative | Weighted Score |
|---:|---|---:|
| 1 | Condition-based preventive maintenance | 4.55 |
| 2 | Standardized troubleshooting | 4.45 |
| 3 | Mechanical and electrical inspections | 4.40 |
| 4 | Improved downtime reporting | 4.00 |
| 5 | Operator inspection and training | 3.70 |
| 6 | Critical spare parts optimization | 3.30 |

The evaluation incorporated potential downtime reduction, technical feasibility, implementation cost, sustainability, implementation time, and safety and quality.

Scores represent preliminary engineering judgments rather than measured implementation effectiveness.

## 9. Selected Improvement Strategy

### Standardized Condition-Based Preventive Maintenance

The selected strategy integrates:

- Equipment criticality assessment.
- Equipment condition monitoring.
- Mechanical equipment inspections.
- Electrical and controls inspections.
- Preventive maintenance scheduling.
- Standardized troubleshooting.
- Corrective action tracking.
- Maintenance documentation.
- Equipment reliability monitoring.

All proposed maintenance activities require applicable manufacturer procedures, authorized personnel, equipment-specific safety controls, and operational approval.

## 10. Proposed Performance Targets

| Performance Indicator | Baseline | Proposed Target |
|---|---:|---:|
| Total unplanned downtime | 190,980.6634 min | <= 152,784.5307 min |
| Average unplanned downtime | 63.6602 min | <= 50.9282 min |
| Production achievement | 65.2513% | >= 80.00% |
| Good-unit rate | 99.7277% | >= 99.73% |
| Average reported MTTR | 17.3336 min | <= 15.60 min |
| Average reported MTBF | 198.6275 min | >= 218.49 min |
| Failure-flagged proportion | 38.47% | <= 30.77% |
| Downtime reconciliation | 98.60% | >= 99.00% |

The proposed 20% reduction corresponds to approximately 38,196.13 minutes or 636.60 hours of downtime under comparable operating exposure.

These values represent proposed improvement targets rather than realized operational savings.

## 11. Proposed Control Framework

| Control Requirement | Proposed Target |
|---|---:|
| Preventive maintenance completion | >= 95% |
| Scheduled mechanical inspection completion | 100% |
| Scheduled electrical inspection completion | 100% |
| Critical deficiencies resolved before authorized return to service | 100% |
| Downtime reconciliation compliance | >= 99% |
| Maintenance documentation completion | 100% |

The Control Plan establishes daily, weekly, monthly, and quarterly performance review requirements.

Statistical control limits must be developed using appropriate chronological measurements and validated process stability.

## 12. Statistical and Analytical Methods

- Data validation and quality assessment.
- Descriptive statistics.
- Distribution analysis.
- Interquartile range outlier analysis.
- Pareto analysis.
- Levene variance testing.
- Welch's independent-samples t-test.
- Mann-Whitney U test.
- Ordinary least squares regression.
- Work-center-adjusted regression.
- Cluster-robust statistical inference.
- Pearson correlation.
- Spearman correlation.
- Maintenance performance comparisons.
- Equipment condition analysis.
- Ishikawa cause-and-effect analysis.
- Five Whys methodology.
- Weighted decision matrix.
- Statistical process control planning.

## 13. Technology Stack

| Technology | Application |
|---|---|
| Python | Statistical analysis and automation |
| Pandas | Data preparation and manipulation |
| NumPy | Numerical calculations |
| SciPy | Statistical hypothesis testing |
| Statsmodels | Regression modeling and statistical inference |
| Matplotlib | Data visualization |
| SQL | Supporting manufacturing performance analysis |
| Google Colab | Analytical development environment |
| GitHub | Version control and technical documentation |
| Mermaid | Process mapping and workflow visualization |
| Markdown | Professional project documentation |

## 14. Repository Structure

```text
Lean-Six-Sigma-DMAIC/
│
├── README.md
├── REPRODUCIBILITY.md
├── requirements.txt
├── DMAIC_Reproducibility_Validation.ipynb
│
├── 01-Define/
│   ├── README.md
│   ├── Project_Charter.md
│   └── Team_Charter.md
│
├── 02-Measure/
│   ├── README.md
│   ├── Data_Collection_Plan.md
│   └── Process_Map.md
│
├── 03-Analyze/
│   ├── README.md
│   ├── Hypotheses.md
│   ├── Descriptive_Statistics.md
│   ├── Distribution_and_Outlier_Analysis.md
│   ├── Pareto_Analysis.md
│   ├── Hypothesis_Testing.md
│   ├── Regression_Analysis.md
│   ├── Correlation_Analysis.md
│   ├── Maintenance_Performance_Analysis.md
│   └── Root_Cause_Analysis.md
│
├── 04-Improve/
│   ├── README.md
│   └── List_of_Possible_Improvements.md
│
├── 05-Control/
│   ├── README.md
│   └── Control_Plan.md
│
└── Reports/
    ├── Executive_Summary.md
    ├── Final_Project_Report.md
    └── Lessons_Learned.md
```

## 15. Original Manufacturing Analytics Project

This capstone extends the original Aerospace Automated Manufacturing Cell OEE Analytics project by applying structured Lean Six Sigma methodology to manufacturing performance and equipment reliability.

Supporting repository resources:

- [Original Project Overview](../README.md)
- [Python Analysis Notebook](../Python/Aerospace_Manufacturing_Analytics.ipynb)
- [SQL Validation Report](../Documentation/sql_validation_report.md)
- [SQL Analysis](../SQL/)
- [Analytical Results](../Results/)
- [Manufacturing Visualizations](../Visualizations/)

### Original Manufacturing Dashboard

![Executive Manufacturing Dashboard](../Visualizations/executive_manufacturing_dashboard.png)

The original dashboard provides supporting descriptive manufacturing analysis and should not be interpreted as evidence of post-improvement performance.

## 16. Professional Competencies Demonstrated

| Competency | Project Application |
|---|---|
| Lean Six Sigma | Complete DMAIC documentation |
| Equipment reliability | Reported MTTR, MTBF, and equipment condition analysis |
| Mechanical maintenance | Proposed mechanical inspection requirements |
| Electrical maintenance | Proposed electrical and controls inspection requirements |
| Maintenance planning | Condition-based preventive maintenance strategy |
| Manufacturing analytics | Production and downtime analysis |
| Statistical modeling | Hypothesis testing, regression, and correlation |
| Root cause investigation | Ishikawa and Five Whys methodology |
| Quality assurance | Data validation and performance monitoring |
| Engineering decision-making | Weighted improvement prioritization |
| Project management | Project charter, scope, responsibilities, and milestones |
| Continuous improvement | Control planning and corrective action framework |
| Technical documentation | Structured engineering reports and analytical methods |

## 17. Industry Applications

The analytical framework supports potential applications in:

- Aerospace manufacturing.
- Industrial automation.
- Automated manufacturing equipment.
- Equipment reliability engineering.
- Industrial maintenance.
- Maintenance planning and scheduling.
- Industrial technical support.
- Asset performance management.
- Operational technology.
- Manufacturing operations management.
- Continuous improvement.
- Technical project management.

## 18. Project Completion and Validation Status

### Completed Analytical Deliverables

- [x] Project Charter.
- [x] Team Charter.
- [x] Data Collection Plan.
- [x] Conceptual Process Map.
- [x] Baseline performance analysis.
- [x] Descriptive statistical analysis.
- [x] Distribution and outlier analysis.
- [x] Pareto analysis.
- [x] Supplementary baseline hypothesis testing.
- [x] Regression analysis.
- [x] Correlation analysis.
- [x] Maintenance performance analysis.
- [x] Candidate root cause investigation.
- [x] Improvement alternatives evaluation.
- [x] Weighted decision matrix.
- [x] Proposed Control Plan.
- [x] Executive Summary.
- [x] Final Project Report.
- [x] Lessons Learned.
- [x] Independent analytical reproducibility audit.
- [x] Automated numerical validation checks.
- [x] Numerical precision correction and verification.
- [x] Analytical reproducibility report.
- [x] Observed Python dependency documentation.
- [x] Executed reproducibility validation notebook.

### Future Operational Validation

- [ ] Physical equipment root cause validation.
- [ ] Equipment-specific maintenance procedure approval.
- [ ] Authorized pilot implementation.
- [ ] Post-improvement data collection.
- [ ] Primary improvement hypothesis testing.
- [ ] Statistical control limit development.
- [ ] Process stability validation.
- [ ] Verified downtime reduction.
- [ ] Verified production improvement.
- [ ] Verified financial benefits.
- [ ] Process owner approval.

## 19. Project Limitations

- The project uses synthetic manufacturing data.
- The aerospace manufacturing context is a professional analytical application.
- Project team roles are simulated.
- Statistical associations do not establish causation.
- Physical equipment failure mechanisms remain unverified.
- Reported MTTR and MTBF were not independently reconstructed from equipment event histories.
- Improvement scores reflect preliminary engineering judgments.
- No actual maintenance improvement program was implemented.
- No post-improvement measurements are available.
- No statistical control limits have been established.
- No verified operational savings have been achieved.
- No verified financial benefits have been calculated.
- The exact original selection of 27 maintenance-related variables was not independently reconstructed.
- Identical dependency installation in a separate environment remains unverified.
- Minor numerical precision differences are documented in the analytical reproducibility report.
- Five historical reconciliation validation failures were superseded by the corrected methodology.

## 20. Data Source

**Dataset:** MFG-005 Synthetic Line Performance

**Provider:** XpertSystems

https://huggingface.co/datasets/xpertsystems/mfg005-sample

No proprietary employer maintenance records, restricted engineering documentation, or confidential production information were used.

## 21. Conclusion

This Lean Six Sigma Green Belt capstone demonstrates the integration of industrial maintenance experience, manufacturing analytics, statistical analysis, equipment reliability principles, and structured continuous improvement methodology.

The project establishes an evidence-based framework for investigating equipment downtime, evaluating maintenance improvement alternatives, and developing sustainable performance monitoring requirements.

A standardized condition-based preventive maintenance program was selected as the preferred improvement strategy.

Future authorized implementation and comparable post-improvement measurements are required to validate operational effectiveness.

---

## Author

**Harold Wanton**

Professional focus:

Equipment Reliability | Industrial Maintenance | Aerospace Manufacturing | Industrial Automation | Operational Technology | Manufacturing Analytics | Lean Six Sigma | Technical Project Management

[GitHub Professional Portfolio](https://github.com/hwant2)

[Return to Main Repository](../README.md)
