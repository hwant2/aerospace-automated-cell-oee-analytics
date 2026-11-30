# Aerospace Automated Manufacturing Cell — OEE, Production & Automation Analytics

**Manufacturing Operations | Equipment Reliability | Production Analytics | SQL | Python**

## Project Overview

This project examines production performance, equipment reliability, downtime, bottlenecks, product quality, and operating costs in a simulated automated manufacturing environment.

Using Python, SQL, and SQLite, I analyzed 3,000 manufacturing records to identify performance gaps, compare equipment failure patterns, evaluate production constraints, and highlight work centers that may benefit from further operational investigation.

The goal is to demonstrate how manufacturing data can support maintenance planning, reliability analysis, production monitoring, and operational decision-making.

**Data disclaimer:** This project uses synthetic manufacturing data. It does not contain actual Airbus, HII, Navy, or other commercial or government production records.

---

## Lean Six Sigma Green Belt — DMAIC Capstone

![Lean Six Sigma](https://img.shields.io/badge/Lean%20Six%20Sigma-Green%20Belt-green)
![DMAIC](https://img.shields.io/badge/DMAIC-5%20Phases%20Documented-blue)
![Analysis](https://img.shields.io/badge/Baseline%20Analysis-Completed-green)
![Implementation](https://img.shields.io/badge/Implementation-Proposed-yellow)

### Reducing Unplanned Equipment Downtime in Aerospace Automated Manufacturing Cells

This repository includes a comprehensive Lean Six Sigma Green Belt capstone extending the original manufacturing analytics project through the application of the Define, Measure, Analyze, Improve, and Control (DMAIC) methodology.

The capstone integrates manufacturing analytics, statistical modeling, equipment reliability, mechanical and electrical maintenance principles, maintenance planning, and structured continuous improvement.

### Capstone Documentation

| Document | Description |
|---|---|
| [Complete DMAIC Capstone](Lean-Six-Sigma-DMAIC/README.md) | Main project overview and complete documentation navigation |
| [Executive Summary](Lean-Six-Sigma-DMAIC/Reports/Executive_Summary.md) | Management-level findings and engineering recommendations |
| [Final Project Report](Lean-Six-Sigma-DMAIC/Reports/Final_Project_Report.md) | Comprehensive technical engineering report |
| [Lessons Learned](Lean-Six-Sigma-DMAIC/Reports/Lessons_Learned.md) | Professional reflection and technical competencies |
| [Control Plan](Lean-Six-Sigma-DMAIC/05-Control/Control_Plan.md) | Proposed performance monitoring and maintenance sustainability framework |
| [Analytical Reproducibility Report](Lean-Six-Sigma-DMAIC/REPRODUCIBILITY.md) | Comprehensive numerical validation, precision corrections, and methodological limitations |
| [Executed Validation Notebook](Lean-Six-Sigma-DMAIC/DMAIC_Reproducibility_Validation.ipynb) | Reproducible Python analysis and 694 automated validation checks |
| [Python Dependencies](Lean-Six-Sigma-DMAIC/requirements.txt) | Observed analytical software environment and package versions |

### DMAIC Methodology

```mermaid
flowchart LR
    A[Define] --> B[Measure]
    B --> C[Analyze]
    C --> D[Improve]
    D --> E[Control]
    E -. Continuous Improvement .-> A
```

| Phase | Project Application | Documentation |
|---|---|---|
| Define | Project scope, objectives, stakeholder responsibilities, and project charters | [View Define](Lean-Six-Sigma-DMAIC/01-Define/README.md) |
| Measure | Data validation, baseline performance, and process mapping | [View Measure](Lean-Six-Sigma-DMAIC/02-Measure/README.md) |
| Analyze | Statistical analysis, reliability assessment, and candidate root cause investigation | [View Analyze](Lean-Six-Sigma-DMAIC/03-Analyze/README.md) |
| Improve | Weighted evaluation of six maintenance improvement alternatives | [View Improve](Lean-Six-Sigma-DMAIC/04-Improve/README.md) |
| Control | Performance monitoring, maintenance compliance, and corrective action planning | [View Control](Lean-Six-Sigma-DMAIC/05-Control/README.md) |

### Key Capstone Findings

| Analytical Indicator | Result |
|---|---:|
| Manufacturing observations analyzed | 3,000 |
| Manufacturing work centers | 49 |
| Original dataset variables | 118 |
| Overall dataset completeness | 99.34% |
| Total unplanned downtime | 190,980.66 min |
| Average unplanned downtime | 63.66 min |
| Aggregate production achievement | 65.25% |
| Aggregate good-unit rate | 99.7277% |
| Mechanical and electrical share of categorized downtime | 68.39% |
| Adjusted failure-associated downtime | +67.80 min |
| Downtime and reported MTBF Spearman correlation | -0.8215 |
| Planned maintenance group average downtime difference | 26.76% lower |
| Planned maintenance group average reported MTBF difference | 30.18% higher |
| Downtime reconciliation compliance | 98.60% |
| Records outside reconciliation tolerance | 42 |

The adjusted failure-associated downtime estimate accounts for work-center differences using cluster-robust statistical inference.

Maintenance group comparisons are descriptive and do not establish causation.

Production achievement is not equivalent to overall equipment effectiveness (OEE).

### Analytical Reproducibility and Numerical Quality Assurance

A separate Google Colab validation notebook was developed
to reproduce the principal manufacturing, statistical,
maintenance, and reliability findings.

| Validation Indicator | Result |
|---|---:|
| Analytical stages completed | 10/10 |
| Automated validation checks executed | 694 |
| Successful validation checks | 689 |
| Historical superseded checks | 5 |
| Unresolved numerical failures | 0 |
| Historical cumulative validation rate | 99.28% |
| Corrected downtime reconciliation compliance | 98.60% |

The audit identified floating-point precision effects
at the inclusive 0.1-minute downtime reconciliation
tolerance boundary.

The corrected methodology improved numerical classification
accuracy without changing the reported total downtime
or net reconciliation discrepancy.

All 14 corrected reconciliation validation checks passed.

Historical validation failures were retained to preserve
analytical transparency and revision traceability.

The completed audit demonstrates computational
reproducibility within the observed execution environment.

**[View the Analytical Reproducibility Report](Lean-Six-Sigma-DMAIC/REPRODUCIBILITY.md)**

**[View the Executed Python Validation Notebook](Lean-Six-Sigma-DMAIC/DMAIC_Reproducibility_Validation.ipynb)**

### Statistical and Engineering Methods

- Descriptive statistical analysis.
- Distribution and outlier analysis.
- Pareto analysis.
- Levene variance testing.
- Welch's independent-samples t-test.
- Mann-Whitney U test.
- Ordinary least squares regression.
- Work-center-adjusted regression.
- Cluster-robust statistical inference.
- Pearson and Spearman correlation analysis.
- Maintenance performance analysis.
- Equipment condition assessment.
- Ishikawa cause-and-effect analysis.
- Five Whys methodology.
- Weighted decision matrix.
- Statistical process control planning.

### Selected Maintenance Improvement Strategy

A standardized condition-based preventive maintenance program was selected following weighted evaluation of six improvement alternatives.

| Rank | Improvement Alternative | Weighted Score |
|---:|---|---:|
| 1 | Condition-based preventive maintenance | 4.55 |
| 2 | Standardized troubleshooting | 4.45 |
| 3 | Mechanical and electrical inspections | 4.40 |
| 4 | Improved downtime reporting | 4.00 |
| 5 | Operator inspection and training | 3.70 |
| 6 | Critical spare parts optimization | 3.30 |

The selected strategy incorporates equipment criticality assessments, mechanical and electrical inspections, condition monitoring, standardized troubleshooting, preventive maintenance scheduling, and reliability performance monitoring.

The weighted scores represent preliminary engineering judgments rather than measured implementation effectiveness.

### Proposed Performance Improvement Targets

| Performance Indicator | Baseline | Proposed Target |
|---|---:|---:|
| Average unplanned downtime | 63.6602 min | <= 50.9282 min |
| Production achievement | 65.2513% | >= 80.00% |
| Good-unit rate | 99.7277% | >= 99.73% |
| Average reported MTTR | 17.3336 min | <= 15.60 min |
| Average reported MTBF | 198.6275 min | >= 218.49 min |
| Failure-flagged record proportion | 38.47% | <= 30.77% |
| Downtime reconciliation | 98.60% | >= 99.00% |

The proposed 20% downtime reduction corresponds to approximately 636.60 hours of summed downtime under comparable operating exposure.

This represents a proposed improvement target rather than achieved operational savings.

### Professional Competencies Demonstrated

| Competency | Project Application |
|---|---|
| Lean Six Sigma | Complete DMAIC documentation |
| Manufacturing analytics | Production and downtime performance evaluation |
| Equipment reliability | Reported MTTR, MTBF, and equipment condition analysis |
| Maintenance planning | Condition-based preventive maintenance strategy |
| Mechanical and electrical maintenance | Proposed inspection and troubleshooting requirements |
| Statistical modeling | Hypothesis testing, regression, and correlation |
| Root cause analysis | Ishikawa and Five Whys methodology |
| Data quality management | Data validation and downtime reconciliation |
| Analytical reproducibility | Independent statistical reproduction and validation |
| Numerical quality assurance | Floating-point precision investigation and tolerance correction |
| Technical revision management | Documented analytical corrections and cross-document consistency |
| Engineering decision-making | Weighted improvement prioritization |
| Project management | Scope, objectives, responsibilities, and milestones |
| Continuous improvement | Performance monitoring and corrective action planning |
| Technical documentation | Structured engineering reports and analytical methods |

### Project Status and Limitations

The analytical and DMAIC documentation portions of the capstone are complete.

The analytical reproducibility audit is complete,
with all ten analytical stages validated and no
unresolved numerical failures.

The exact original selection of 27 maintenance-related
variables was not independently reconstructed.

Identical dependency installation in a separate
execution environment remains unverified.

Historical numerical discrepancies and their corrections
are documented in the analytical reproducibility report.

The project uses synthetic manufacturing data and simulated project roles.

The proposed maintenance improvement strategy has not been implemented in an actual manufacturing environment.

No post-improvement measurements, verified operational savings, established statistical control limits, or verified financial benefits are claimed.

Future authorized implementation and comparable post-improvement measurements are required to validate operational effectiveness.

**[Explore the Complete Lean Six Sigma DMAIC Capstone](Lean-Six-Sigma-DMAIC/README.md)**

---

## Business Problem

Automated manufacturing operations depend on equipment availability, production throughput, quality control, and effective maintenance planning.

When production falls below plan or equipment experiences recurring downtime, operations teams need reliable information to determine where to focus improvement efforts.

This analysis addresses five primary questions:

1. How closely does actual production meet planned output?
2. Which work centers experience the greatest downtime and production losses?
3. How does equipment failure status relate to downtime and repair time?
4. Which work centers show potential bottleneck conditions?
5. Where are the largest reported downtime and quality costs concentrated?

## Dataset

**Source:** [MFG-005 Synthetic Line Performance Dataset](https://huggingface.co/datasets/xpertsystems/mfg005-sample)

| Attribute | Description |
|---|---|
| Records analyzed | 3,000 |
| Dataset columns | 118 |
| Data type | Synthetic manufacturing operations |
| Database | SQLite |
| Development environment | Google Colab |

## Technology Stack

| Technology | Application |
|---|---|
| Python | Data analysis and visualization |
| Pandas | Data manipulation and aggregation |
| SQL | Operational queries |
| SQLite | Relational data analysis |
| Matplotlib | Data visualization |
| Google Colab | Development environment |
| GitHub | Version control and documentation |

## Analytical Methodology

The project covers seven analytical areas:

1. **Production performance:** Planned output, actual output, good units, defects, and scrap.
2. **Work-center downtime:** Unplanned downtime and equipment interruption patterns.
3. **Equipment reliability:** Failure flags, MTBF, MTTR, and equipment condition.
4. **Bottleneck analysis:** Cycle-time losses, utilization, throughput, and work-in-progress.
5. **Maintenance analysis:** Maintenance categories and equipment condition indicators.
6. **Production quality:** Defective units, first-pass yield, scrap, and rework.
7. **Manufacturing costs:** Downtime costs and reported cost-of-poor-quality exposure.

## Executive Findings

### 1. Production Performance

| Metric | Result |
|---|---:|
| Planned production | 2,219,673 units |
| Actual production | 1,448,365 units |
| Good units | 1,444,421 |
| Defective units | 3,944 |
| Scrap units | 393 |
| Target achievement | 65.25% |
| Good-unit rate | 99.73% |

Actual production was 771,308 units below plan.

WC-022 had the lowest production achievement among the analyzed work centers, at 57.98%.

### 2. Equipment Reliability

| Metric | Failure flagged | No failure flag |
|---|---:|---:|
| Records | 1,154 | 1,846 |
| Average unplanned downtime | 105.41 min | 37.56 min |
| Average MTTR | 25.38 min | 12.30 min |
| Average MTBF | 139.53 min | 235.57 min |

Failure-flagged records averaged approximately 2.81 times as much unplanned downtime as records without a failure flag.

Across the full dataset, average MTBF was 198.63 minutes and average MTTR was 17.33 minutes.

These relationships are descriptive and do not establish causation.

### 3. Work-Center Downtime

The highest cumulative unplanned downtime totals from the earlier analysis were:

| Work center | Unplanned downtime |
|---|---:|
| WC-039 | 5,690.89 min |
| WC-034 | 5,439.38 min |
| WC-005 | 5,136.43 min |

These work centers warrant further investigation into failure patterns, maintenance activity, and operating conditions.

### 4. Bottleneck and Cycle-Time Analysis

| Work center | Total cycle-time loss |
|---|---:|
| WC-034 | 8,170.65 sec |
| WC-046 | 8,011.05 sec |
| WC-041 | 7,308.53 sec |
| WC-039 | 7,218.04 sec |

WC-034 recorded the highest cumulative cycle-time loss in the validated query results.

High cycle-time loss alone does not establish the underlying cause of a bottleneck. Further analysis should account for production volume, utilization, and work-in-progress.

### 5. Manufacturing Cost Exposure

| Work center | Combined reported cost |
|---|---:|
| WC-039 | $964,395.66 |
| WC-034 | $893,222.44 |
| WC-005 | $876,852.33 |

WC-039 recorded $802,824.16 in downtime costs and $161,571.50 in cost-of-poor-quality values.

These are synthetic modeled costs, not actual company losses. The combined metric adds reported downtime cost and cost of poor quality; underlying cost definitions should be reviewed for possible overlap.

## Manufacturing Analytics Visualizations

### Executive Manufacturing Performance Dashboard

![Executive Manufacturing Performance Dashboard](Visualizations/executive_manufacturing_dashboard.png)

This executive dashboard summarizes production attainment, output quality, downtime cost exposure, and integrated maintenance investment priorities across the synthetic manufacturing dataset.

Key findings include 65.25% production achievement, a 99.73% good-unit rate, and $28.34 million in synthetic downtime costs. WC-028 ranked first across all four tested investment-priority weighting scenarios.

The dashboard is a static visualization generated with Python and Matplotlib. Investment priority scores are exploratory rankings, not predicted financial returns.

### Production Output vs. Plan

![Production Output vs Plan](Visualizations/production_output_vs_plan.png)

### Work-Center Downtime

![Work Center Downtime](Visualizations/work_center_downtime.png)

### Equipment Failure and Downtime

![Equipment Failure Downtime](Visualizations/equipment_failure_downtime.png)

## Repository Structure

```text
aerospace-automated-cell-oee-analytics/
├── Documentation/
│   └── sql_validation_report.md
├── Python/
│   └── Aerospace_Manufacturing_Analytics.ipynb
├── SQL/
│   ├── production_analysis.sql
│   ├── downtime_analysis.sql
│   ├── reliability_analysis.sql
│   ├── bottleneck_analysis.sql
│   └── quality_cost_analysis.sql
├── Results/
│   ├── Original analysis CSV files
│   └── Five verified SQL result CSV files
├── Visualizations/
│   ├── executive_manufacturing_dashboard.png
│   ├── production_output_vs_plan.png
│   ├── work_center_downtime.png
│   └── equipment_failure_downtime.png
└── README.md
```

## SQL Validation

The five SQL scripts were tested against the 3,000-record synthetic dataset using SQLite and pandas.

| Analysis | Queries passed |
|---|---:|
| Production and OEE | 4 |
| Downtime | 5 |
| Equipment reliability | 4 |
| Bottlenecks | 5 |
| Quality and costs | 6 |
| **Total** | **24** |

All 24 SQL statements executed without reported errors.

See `Documentation/sql_validation_report.md` for additional validation details.

## Reproducing the Analysis

1. Download the synthetic MFG-005 dataset from the linked source.
2. Open the Python notebook in Google Colab.
3. Install or import the required Python libraries.
4. Load the CSV into pandas.
5. Create a SQLite database table named `production_data`.
6. Execute the SQL scripts in the `SQL` folder.
7. Compare outputs with the verified CSV results.

## Operational Applications

This project demonstrates analytical approaches applicable to:

- Production performance monitoring
- Equipment reliability and maintenance planning
- Downtime investigation
- Manufacturing bottleneck analysis
- Quality performance monitoring
- Operational cost assessment
- Data-driven reporting and continuous improvement

## Limitations and Future Development

The dataset is synthetic, and the analysis is descriptive.

Although the dataset contains OEE availability, performance, quality, and overall OEE fields, additional validation is needed before using them for a formally verified aggregate OEE calculation.

Future improvements include:

- Validating OEE calculations and aggregation methods
- Extending the completed static executive dashboard into an interactive dashboard
- Adding downtime Pareto analysis
- Comparing normalized work-center performance
- Exploring predictive equipment failure models
- Automating production and reliability reporting

## Professional Skills Demonstrated

**Technical:** Python, SQL, SQLite, Pandas, data validation, aggregation, visualization, and analytical reporting.

**Manufacturing:** Production monitoring, equipment reliability, preventive maintenance, downtime analysis, bottleneck investigation, and quality assessment.

**Business:** KPI reporting, operational decision support, cost analysis, and process improvement.

## Author

**Harold Wanton**

Aerospace Manufacturing | Mechanical Maintenance | Operations & Data Analytics

[GitHub Profile](https://github.com/hwant2)
