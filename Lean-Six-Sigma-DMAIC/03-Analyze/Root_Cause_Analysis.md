# Lean Six Sigma Green Belt — Root Cause Analysis

## 1. Purpose

Identify and evaluate potential root causes of excessive unplanned equipment downtime using statistical evidence, engineering reasoning, the Ishikawa diagram, and the 5 Whys methodology.

The objective is to establish evidence-based improvement priorities while distinguishing observed statistical relationships from unverified physical root causes.

## 2. Problem Statement

Analysis of 3,000 synthetic manufacturing records across 49 work centers identified substantial unplanned equipment downtime, reduced production achievement, and variability in equipment reliability.

| Performance Indicator | Baseline |
|---|---:|
| Total unplanned downtime | 190,980.6634 min |
| Average unplanned downtime | 63.6602 min |
| Aggregate production achievement | 65.2513% |
| Aggregate good-unit rate | 99.7277% |
| Average reported MTTR | 17.3336 min |
| Average reported MTBF | 198.6275 min |
| Failure-flagged record proportion | 38.47% |

The proposed project objective is to reduce unplanned equipment downtime by 20% while improving production achievement and maintaining product quality.

## 3. Supporting Analytical Evidence

| Analytical Finding | Result |
|---|---:|
| Mechanical share of categorized downtime | 49.48% |
| Electrical share of categorized downtime | 18.91% |
| Combined mechanical and electrical share | 68.39% |
| Work-center-adjusted failure association | +67.7991 min |
| Downtime and MTBF Spearman correlation | -0.8215 |
| Downtime and MTTR Spearman correlation | 0.6598 |
| Downtime and production Spearman correlation | -0.6232 |
| Planned maintenance group average downtime | 26.76% lower |
| Planned maintenance group average MTBF | 30.18% higher |
| Records outside downtime reconciliation tolerance | 42 |
| Precision-corrected reconciliation compliance | 98.60% |

These findings provide statistical and descriptive evidence for investigating equipment reliability and maintenance practices.

They do not independently establish physical root causes.

## 4. Ishikawa Diagram — 6M Methodology

The Ishikawa cause-and-effect methodology organizes potential contributors into six categories:

- Machine
- Method
- Measurement
- Manpower
- Material
- Mother Nature / Environment

### 4.1 Cause-and-Effect Diagram

```mermaid
flowchart LR

    A["Machine"] --> P["Excessive Unplanned Equipment Downtime"]
    B["Method"] --> P
    C["Measurement"] --> P
    D["Manpower"] --> P
    E["Material"] --> P
    F["Environment"] --> P

    A1["Mechanical component degradation"] --> A
    A2["Electrical and control system faults"] --> A
    A3["Reduced equipment reliability"] --> A

    B1["Potential PM scheduling deficiencies"] --> B
    B2["Nonstandard troubleshooting procedures"] --> B
    B3["Insufficient condition monitoring"] --> B

    C1["Downtime classification discrepancies"] --> C
    C2["Potential condition scoring inconsistency"] --> C
    C3["Maintenance documentation limitations"] --> C

    D1["Potential technical skill gaps"] --> D
    D2["Maintenance staffing limitations"] --> D
    D3["Operator inspection variability"] --> D

    E1["Tooling degradation"] --> E
    E2["Material availability interruptions"] --> E
    E3["Potential spare parts delays"] --> E

    F1["Potential temperature effects"] --> F
    F2["Potential operating load variability"] --> F
    F3["Potential environmental contamination"] --> F

    classDef category fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef problem fill:#fee2e2,stroke:#dc2626,color:#7f1d1d

    class A,B,C,D,E,F category
    class P problem
```

The diagram represents candidate causes developed for investigation rather than confirmed physical failure mechanisms.

## 5. Detailed 6M Analysis

### 5.1 Machine

Potential contributors:

- Mechanical component wear.
- Bearing degradation.
- Lubrication deficiencies.
- Alignment problems.
- Electrical component faults.
- Sensor and control system faults.
- Reduced equipment reliability.

Supporting evidence:

- Mechanical downtime: 91,668.10 minutes.
- Electrical downtime: 35,032.70 minutes.
- Combined share: 68.39% of categorized downtime.
- Downtime and reported MTBF Spearman correlation: -0.8215.

Evidence classification:

Downtime category contributions and reliability associations are supported by the dataset.

Specific component-level failure mechanisms require physical inspection and validation.

### 5.2 Method

Potential contributors:

- Inconsistent preventive maintenance scheduling.
- Insufficient condition-based inspections.
- Nonstandard troubleshooting procedures.
- Inadequate maintenance response preparation.
- Potential deficiencies in maintenance task prioritization.

Supporting evidence:

- Planned maintenance flagged records exhibited 26.76% lower average downtime.
- Planned maintenance flagged records exhibited 30.18% higher average reported MTBF.
- Reported MTTR exhibited a positive Spearman correlation of 0.6598 with downtime.

Evidence classification:

Observed maintenance and reliability associations support further investigation.

Actual maintenance procedure deficiencies have not been independently verified.

### 5.3 Measurement

Potential contributors:

- Inconsistent downtime classification.
- Incomplete downtime category reconciliation.
- Potential equipment condition scoring variability.
- Maintenance documentation limitations.
- Numerical precision limitations in analytical calculations.

Supporting evidence:

| Measurement Indicator | Result |
|---|---:|
| Reported downtime | 190,980.6634 min |
| Categorized downtime | 185,251.7000 min |
| Net reconciliation discrepancy | 5,728.9634 min |
| Net discrepancy percentage | 2.9998% |
| Reconciliation tolerance | 0.1 min, inclusive |
| Records within tolerance | 2,958 |
| Records outside tolerance | 42 |
| Undercategorized records | 38 |
| Overcategorized records | 4 |
| Reconciliation compliance | 98.60% |

#### Numerical Precision Investigation

The analytical reproducibility audit identified floating-point representation errors at the 0.1-minute tolerance boundary.

Rounding record-level reconciliation differences to eight decimal places before classification corrected the numerical precision issue.

An epsilon-adjusted comparison independently produced identical corrected classifications.

The corrected methodology passed all 14 reconciliation validation checks.

Evidence classification:

Downtime reconciliation discrepancies remain directly supported by the dataset.

Although the corrected reconciliation compliance is 98.60%, the total net discrepancy remains unchanged at 5,728.9634 minutes.

The underlying reasons for the remaining discrepancies require additional investigation.

The numerical correction represents an improvement in analytical accuracy rather than an improvement in operational performance.

### 5.4 Manpower

Potential contributors:

- Technical training gaps.
- Maintenance staffing limitations.
- Operator inspection variability.
- Inconsistent troubleshooting experience.
- Communication deficiencies between maintenance and production personnel.

Supporting evidence:

- Operator variance flags were present in 468 manufacturing records.
- Operator-related downtime totaled 6,751.30 minutes.

Evidence classification:

Operator-related indicators are available in the dataset.

The independent effects of staffing, training, and personnel experience were not established.

### 5.5 Material

Potential contributors:

- Tooling degradation.
- Material availability interruptions.
- Critical spare parts shortages.
- Replacement component delays.

Supporting evidence:

| Downtime Category | Minutes | Categorized Share |
|---|---:|---:|
| Tooling | 23,179.50 | 12.51% |
| Material | 13,654.20 | 7.37% |
| Combined | 36,833.70 | 19.88% |

Evidence classification:

Tooling and material downtime contributions are supported by the dataset.

Specific inventory deficiencies and spare parts delays remain unverified.

### 5.6 Mother Nature / Environment

Potential contributors:

- Operating temperature variability.
- Environmental contamination.
- Equipment loading differences.
- Operating conditions.
- Facility environmental variability.

Evidence classification:

These factors represent engineering investigation hypotheses.

Their independent contributions to unplanned downtime were not established during the capstone analysis.

## 6. Five Whys Analysis

### Problem

Excessive unplanned equipment downtime is associated with reduced manufacturing production achievement.

| Level | Question | Proposed Explanation | Evidence Status |
|---|---|---|---|
| Why 1 | Why is unplanned downtime excessive? | Equipment failure flags are associated with increased downtime. | Statistically supported association |
| Why 2 | Why should equipment-related interruptions be prioritized? | Mechanical and electrical categories represent the largest categorized downtime contributors. | Supported by Pareto analysis |
| Why 3 | Why might mechanical and electrical interruptions occur? | Equipment degradation and component faults may contribute to interruptions. | Engineering hypothesis |
| Why 4 | Why might degradation remain undetected? | Inspection and condition monitoring practices may be insufficient. | Requires validation |
| Why 5 | Why might inspection and monitoring practices be insufficient? | A standardized condition-based preventive maintenance framework may be lacking or inconsistently applied. | Requires validation |

The Five Whys analysis identifies a potential underlying maintenance management issue.

The sequence is an investigation framework rather than a verified causal chain.

## 7. Root Cause Evidence Assessment

| Candidate Cause | Supporting Evidence | Assessment |
|---|---|---|
| Equipment failure-related downtime | Adjusted association of +67.7991 minutes | Strong statistical association |
| Mechanical downtime | 49.48% of categorized downtime | Observed category contribution |
| Electrical downtime | 18.91% of categorized downtime | Observed category contribution |
| Reduced equipment reliability | Downtime and MTBF correlation of -0.8215 | Descriptive statistical association |
| Longer repair times | Downtime and MTTR correlation of 0.6598 | Descriptive statistical association |
| Preventive maintenance scheduling deficiencies | Planned maintenance group comparisons | Potential cause requiring validation |
| Equipment degradation | Condition score group comparisons | Potential cause requiring validation |
| Downtime reporting inconsistencies | 42 records outside corrected reconciliation tolerance | Observed measurement discrepancy |
| Numerical precision limitations | Floating-point boundary effects identified during reproducibility audit | Confirmed analytical issue; corrected methodology validated |
| Technical training deficiencies | Limited operator-related indicators | Unverified |
| Spare parts shortages | Material and tooling downtime categories | Unverified |
| Environmental effects | Engineering considerations | Unverified |

## 8. Proposed Root Cause Statement

Excessive unplanned equipment downtime within the synthetic manufacturing dataset is strongly associated with equipment failure flags, mechanical and electrical downtime categories, and reduced reported equipment reliability.

Potential deficiencies in preventive maintenance scheduling, equipment condition monitoring, mechanical and electrical inspections, and standardized troubleshooting practices warrant further investigation.

Physical equipment inspections, maintenance record reviews, and operational validation are required before these potential deficiencies can be classified as verified root causes.

## 9. Root Cause Validation Plan

| Candidate Cause | Proposed Validation Method | Responsible Role |
|---|---|---|
| Mechanical degradation | Review inspection findings and component failure histories | Mechanical SME |
| Electrical and control faults | Review diagnostic records, alarms, and inspection findings | Electrical/Controls SME |
| Preventive maintenance deficiencies | Review maintenance schedules and work-order completion | Reliability Engineer |
| Condition monitoring deficiencies | Evaluate inspection procedures and condition assessment criteria | Reliability Engineer |
| Troubleshooting variability | Review repair procedures and maintenance response records | Mechanical and Electrical SMEs |
| Downtime reporting discrepancies | Reconcile downtime records and classification procedures | Green Belt Project Leader |
| Spare parts availability | Review inventory and maintenance delay records | Process Owner and Maintenance Team |
| Environmental influences | Evaluate operating conditions and available environmental measurements | Reliability Engineer |

All assigned responsibilities represent proposed project roles.

Physical validation activities were not conducted as part of this synthetic-data capstone.

## 10. Recommended Improvement Direction

Based on the analytical evidence, the following improvement opportunities should be evaluated:

1. Standardized condition-based preventive maintenance.
2. Mechanical and electrical inspection procedures.
3. Standardized equipment troubleshooting procedures.
4. Critical spare parts inventory optimization.
5. Operator inspection and technical training.
6. Improved downtime classification and reporting.

These alternatives will be evaluated during the Improve phase using a weighted decision matrix.

## 11. Analytical Limitations

- The project uses synthetic manufacturing data.
- Statistical association does not establish causation.
- Physical equipment failure mechanisms were not independently verified.
- Maintenance procedures were not evaluated through direct facility observation.
- Potential confounding variables remain.
- Some proposed root causes are based on engineering reasoning.
- No actual improvement program was implemented.
- No post-improvement measurements are available.
- No operational downtime savings or financial benefits have been verified.

## 12. Analyze Phase Conclusion

The Analyze phase applied descriptive statistics, distribution analysis, Pareto analysis, hypothesis testing, regression analysis, correlation analysis, maintenance performance comparisons, and structured root cause investigation.

The strongest findings include:

- Mechanical and electrical categories accounted for 68.39% of categorized downtime.
- Equipment failure flags were associated with approximately 67.80 additional minutes of downtime after accounting for work-center differences.
- Reported MTBF exhibited a Spearman correlation of -0.8215 with downtime.
- Planned maintenance flagged records exhibited 26.76% lower average downtime.
- Higher equipment condition score groups exhibited more favorable descriptive reliability performance.
- Precision-corrected downtime reconciliation identified 42 manufacturing records outside the inclusive 0.1-minute tolerance.
- Corrected reconciliation compliance was 98.60%, with an unchanged net downtime discrepancy of 5,728.9634 minutes.
- The reproducibility audit confirmed floating-point boundary effects and validated a corrected analytical methodology.

These findings provide an analytical foundation for evaluating condition-based preventive maintenance and supporting reliability improvement alternatives.

The project will proceed to the Improve phase to evaluate proposed solutions, prioritize interventions, and establish an implementation framework.

---

## 13. Revision History

| Revision | Description |
|---|---|
| 1.0 | Initial structured root cause analysis using statistical evidence, Ishikawa methodology, and Five Whys. |
| 1.1 | Updated measurement evidence using precision-corrected reconciliation results and documented the confirmed numerical precision issue. |

Revision 1.1 preserves the original statistical associations, primary engineering findings, and proposed maintenance improvement direction.

The revision improves analytical accuracy without claiming verified physical root causes or operational performance improvements.
