# Lean Six Sigma Green Belt — Control Plan

## 1. Project Information

| Attribute | Description |
|---|---|
| Project | Reducing Unplanned Equipment Downtime in Aerospace Automated Manufacturing Cells Using Lean Six Sigma DMAIC |
| Project Leader | Harold Wanton |
| Methodology | Lean Six Sigma DMAIC |
| Dataset | MFG-005 Synthetic Line Performance |
| Manufacturing observations | 3,000 |
| Manufacturing work centers | 49 |
| Selected improvement | Standardized condition-based preventive maintenance |
| Document revision | 1.1 |
| Implementation status | Proposed — Not Implemented |

## 2. Purpose

Establish a structured control framework for monitoring manufacturing performance, equipment reliability, preventive maintenance compliance, and maintenance documentation following future authorized implementation of the selected improvement strategy.

The Control Plan defines measurable performance targets, monitoring frequencies, measurement methods, responsible project roles, and corrective action requirements.

## 3. Control Objectives

- Sustain a minimum 20% reduction in average unplanned equipment downtime.
- Maintain aggregate production achievement of at least 80%.
- Maintain an aggregate good-unit rate of at least 99.73%.
- Improve equipment reliability.
- Reduce equipment repair duration.
- Maintain preventive maintenance compliance.
- Standardize mechanical and electrical inspection procedures.
- Improve downtime reporting accuracy.
- Establish corrective action accountability.
- Support continuous improvement.

## 4. Baseline Performance and Control Targets

| Performance Indicator | Baseline | Proposed Target |
|---|---:|---:|
| Total unplanned downtime | 190,980.6634 min | <= 152,784.5307 min |
| Average unplanned downtime | 63.6602 min | <= 50.9282 min |
| Aggregate production achievement | 65.2513% | >= 80.00% |
| Aggregate good-unit rate | 99.7277% | >= 99.73% |
| Average reported MTTR | 17.3336 min | <= 15.60 min |
| Average reported MTBF | 198.6275 min | >= 218.49 min |
| Failure-flagged record proportion | 38.47% | <= 30.77% |
| Downtime reconciliation compliance | 98.60% | >= 99.00% |

Total downtime comparisons require comparable operating exposure.

The proposed targets represent desired operational performance rather than statistical control limits or achieved improvements.

## 5. Primary Performance Control Plan

| ID | Performance Indicator | Measurement Method | Target | Frequency | Responsible Role |
|---|---|---|---|---|---|
| C01 | Average unplanned downtime | Total unplanned downtime divided by eligible records | <= 50.93 min | Daily | Green Belt Project Leader |
| C02 | Total unplanned downtime | Sum of reported unplanned downtime | <= 152,784.53 min under comparable exposure | Comparable evaluation period | Green Belt Project Leader |
| C03 | Production achievement | Total actual production divided by total planned production | >= 80% | Daily | Process Owner |
| C04 | Good-unit rate | Total good units divided by total actual production | >= 99.73% | Daily | Process Owner |
| C05 | Reported MTTR | Mean of eligible reported MTTR measurements | <= 15.60 min | Weekly | Reliability Engineer |
| C06 | Reported MTBF | Mean of eligible reported MTBF measurements | >= 218.49 min | Weekly | Reliability Engineer |
| C07 | Failure-flagged record proportion | Failure-flagged records divided by eligible records | <= 30.77% | Weekly | Reliability Engineer |

Daily and weekly monitoring targets provide operational review thresholds.

Formal project success must be evaluated using comparable baseline and post-improvement measurement periods.

## 6. Maintenance Process Control Plan

| ID | Control Requirement | Measurement Method | Target | Frequency | Responsible Role |
|---|---|---|---|---|---|
| C08 | Preventive maintenance completion | Scheduled PM tasks completed on time divided by scheduled PM tasks due | >= 95% | Weekly | Reliability Engineer |
| C09 | Mechanical inspection completion | Completed scheduled mechanical inspections divided by inspections due | 100% | Per approved schedule | Mechanical SME |
| C10 | Electrical inspection completion | Completed scheduled electrical inspections divided by inspections due | 100% | Per approved schedule | Electrical/Controls SME |
| C11 | Critical deficiency resolution | Critical deficiencies resolved before authorized return to service divided by applicable deficiencies | 100% | Per occurrence | Process Owner |
| C12 | Downtime reconciliation | Records within the inclusive 0.1-minute tolerance after rounding reconciliation differences to eight decimal places, divided by reviewed records | >= 99% | Daily | Green Belt Project Leader |
| C13 | Maintenance documentation | Complete required maintenance records divided by records requiring documentation | 100% | Weekly | Green Belt Project Leader |

When a measurement denominator is zero, the corresponding indicator should be reported as not applicable rather than automatically assigned a value of 100%.

Safety-critical requirements must be satisfied regardless of aggregate maintenance compliance performance.

## 7. Performance Measurement Definitions

### 7.1 Average Unplanned Downtime

Average Unplanned Downtime = Total Unplanned Downtime / Number of Eligible Manufacturing Records

Unit: Minutes per record

Baseline: 63.6602 minutes

Proposed target: 50.9282 minutes or less

### 7.2 Total Unplanned Downtime

Total Unplanned Downtime = Sum of Reported Unplanned Downtime Minutes

Baseline: 190,980.6634 minutes

Proposed target: 152,784.5307 minutes or less

Comparisons must account for operating exposure, production schedules, and measurement period differences.

### 7.3 Production Achievement

Production Achievement (%) = Total Actual Production / Total Planned Production × 100

Baseline: 65.2513%

Proposed target: At least 80%

Production achievement is not equivalent to overall equipment effectiveness (OEE).

### 7.4 Good-Unit Rate

Good-Unit Rate (%) = Total Good Units / Total Actual Production × 100

Baseline: 99.7277%

Proposed target: At least 99.73%

### 7.5 Reported Mean Time to Repair

For consistency with the synthetic baseline:

Average Reported MTTR = Sum of Eligible Reported MTTR Values / Number of Eligible Values

Baseline: 17.3336 minutes

Proposed target: 15.60 minutes or less

Future operational MTTR calculations should use validated repair event histories and approved repair duration definitions.

### 7.6 Reported Mean Time Between Failures

For consistency with the synthetic baseline:

Average Reported MTBF = Sum of Eligible Reported MTBF Values / Number of Eligible Values

Baseline: 198.6275 minutes

Proposed target: At least 218.49 minutes

Future operational MTBF calculations should use validated equipment operating time and distinct failure event histories.

### 7.7 Equipment Failure-Flagged Record Proportion

Failure-Flagged Proportion (%) = Failure-Flagged Records / Eligible Records × 100

Baseline: 38.47%

Proposed target: 30.77% or less

Failure-flagged records do not necessarily represent distinct equipment failure events.

### 7.8 Preventive Maintenance Compliance

PM Compliance (%) = Scheduled PM Tasks Completed on Time / Scheduled PM Tasks Due × 100

Proposed target: At least 95%

### 7.9 Downtime Reconciliation Compliance

Reconciliation Compliance (%) = Records Within Approved Tolerance / Reviewed Records × 100

Proposed target: At least 99%

#### Standardized Measurement Method

1. Calculate total categorized downtime for each manufacturing record.
2. Subtract categorized downtime from reported unplanned downtime.
3. Round the reconciliation difference to eight decimal places.
4. Apply an inclusive absolute reconciliation tolerance of 0.1 minute.
5. Classify records as within tolerance, undercategorized, or overcategorized.
6. Calculate reconciliation compliance using all eligible reviewed records.
7. Investigate remaining discrepancies and correct verified reporting errors.

#### Precision-Corrected Baseline

| Measurement | Result |
|---|---:|
| Total reviewed records | 3,000 |
| Records within tolerance | 2,958 |
| Records outside tolerance | 42 |
| Undercategorized records | 38 |
| Overcategorized records | 4 |
| Reconciliation compliance | 98.60% |
| Proposed compliance target | 99.00% |
| Remaining compliance gap | 0.40 percentage points |
| Required compliant records at comparable sample size | 2,970 |
| Additional compliant records required | 12 |
| Net downtime discrepancy | 5,728.9634 min |

#### Measurement Validation

The analytical reproducibility audit identified floating-point representation errors at the original reconciliation tolerance boundary.

The corrected rounded-difference methodology and an epsilon-adjusted comparison produced identical record classifications.

All 14 corrected reconciliation validation checks passed.

The original reconciliation compliance of 86.97% was superseded by the corrected baseline of 98.60%.

The total net downtime discrepancy remains unchanged.

The corrected baseline represents improved analytical accuracy rather than an operational performance improvement.

The reconciliation tolerance and measurement methodology must be reviewed and approved before operational implementation.

The number of additional compliant records required depends on the size of the future evaluation sample.

## 8. Statistical Process Control Plan

| Performance Indicator | Proposed Control Method | Review Frequency |
|---|---|---|
| Average unplanned downtime | Individuals and Moving Range chart | Daily |
| Production achievement | I-MR chart or suitable rational subgroup chart | Daily |
| Product defect proportion | P-chart | Daily |
| Failure-flagged record proportion | P-chart, subject to assumptions | Weekly |
| Reported MTTR | Individuals and Moving Range chart | Weekly |
| Reported MTBF | Reliability trend analysis | Weekly |
| Downtime category contributions | Pareto analysis | Monthly |
| Preventive maintenance compliance | Run chart | Weekly |
| Inspection compliance | Compliance scorecard | Per approved schedule |
| Downtime reconciliation | Data quality scorecard | Daily |

Control chart selection must account for:

- Chronological observation order.
- Rational subgroup structure.
- Measurement distribution.
- Work-center differences.
- Changing production exposure.
- Observation dependence.
- Measurement accuracy.
- Baseline process stability.

No statistical control limits have been established.

## 9. Statistical Control Limit Development

### 9.1 Individuals and Moving Range Charts

For an appropriate and stable sequence of individual observations, the proposed Individuals chart calculations are:

Center Line = Mean of Individual Observations

Moving Range = Absolute Difference Between Consecutive Observations

Estimated Process Standard Deviation = Average Moving Range / 1.128

Upper Control Limit = Center Line + 3 × Estimated Process Standard Deviation

Lower Control Limit = Center Line - 3 × Estimated Process Standard Deviation

For moving ranges of two consecutive observations:

Moving Range Upper Control Limit = 3.267 × Average Moving Range

Moving Range Lower Control Limit = 0

These formulas assume a suitable measurement sequence and appropriate statistical conditions.

Skewness, autocorrelation, equipment differences, and changing operating conditions must be evaluated before applying these methods.

### 9.2 P-Chart Methodology

For an appropriate binomial proportion:

Overall Proportion = Total Nonconforming Units / Total Inspected Units

Subgroup Standard Error = Square Root of [Overall Proportion × (1 - Overall Proportion) / Subgroup Size]

Upper Control Limit = Overall Proportion + 3 × Subgroup Standard Error

Lower Control Limit = Overall Proportion - 3 × Subgroup Standard Error

Proportion control limits are bounded between zero and one.

Subgroup size, independence, overdispersion, and measurement consistency must be evaluated before using conventional P-chart limits.

### 9.3 Control Limits Versus Performance Targets

Performance targets represent desired operational outcomes.

Statistical control limits describe expected process variation.

A statistically stable process may still fail to achieve performance targets.

A process meeting performance targets may still exhibit abnormal statistical variation.

Both operational performance and statistical stability must be evaluated.

## 10. Corrective Action Response Plan

| Trigger | Proposed Response | Responsible Role |
|---|---|---|
| Average downtime exceeds target | Validate records, review downtime categories, and investigate contributing equipment conditions | Green Belt Project Leader and Reliability Engineer |
| Total downtime exceeds comparable-period target | Review operating exposure, equipment reliability, and maintenance performance | Reliability Engineer |
| Production achievement falls below 80% | Investigate equipment interruptions, scheduling, and production constraints | Process Owner |
| Good-unit rate falls below 99.73% | Apply approved quality containment and investigate nonconforming production | Process Owner |
| Reported MTTR exceeds 15.60 minutes | Review troubleshooting effectiveness, repair documentation, and maintenance response | Mechanical and Electrical SMEs |
| Reported MTBF falls below 218.49 minutes | Review recurring failure patterns, equipment condition, and preventive maintenance strategy | Reliability Engineer |
| Failure-flagged proportion exceeds 30.77% | Investigate equipment failure patterns and validate failure classification | Reliability Engineer |
| PM completion falls below 95% | Review overdue maintenance and establish an approved recovery schedule | Reliability Engineer |
| Scheduled inspection is missed | Document the deviation and reschedule or escalate according to equipment criticality | Responsible SME |
| Critical equipment deficiency remains unresolved | Prevent unauthorized return to service and apply approved safety procedures | Process Owner |
| Downtime reconciliation falls below 99% | Investigate discrepancies and correct verified reporting errors | Green Belt Project Leader |
| Maintenance documentation falls below 100% | Identify missing records and complete required documentation | Green Belt Project Leader |

Corrective actions must be documented, assigned, authorized, completed, and verified.

## 11. Corrective Action Workflow

```mermaid
flowchart TD

    A[Identify performance deviation] --> B{Safety or quality concern?}

    B -->|Yes| C[Apply approved safety or quality response]

    B -->|No| D[Validate measurement accuracy]

    C --> D

    D --> E[Investigate contributing factors]

    E --> F[Assign corrective action owner]

    F --> G[Establish approved completion date]

    G --> H[Complete authorized corrective action]

    H --> I[Verify corrective action effectiveness]

    I --> J{Effective?}

    J -->|No| K[Escalate and revise corrective action]

    K --> E

    J -->|Yes| L[Document closure]

    L --> M[Continue performance monitoring]
```

## 12. Maintenance Inspection Control Requirements

### 12.1 Mechanical Inspection Controls

Proposed inspection categories include:

- Bearing condition.
- Lubrication condition.
- Mechanical alignment.
- Drive system condition.
- Mechanical component wear.
- Abnormal vibration.
- Abnormal noise.
- Evidence of leakage or deterioration.

### 12.2 Electrical and Controls Inspection Controls

Proposed inspection categories include:

- Sensor condition.
- Electrical connection condition.
- Motor condition.
- Wiring and cable condition.
- Control system diagnostic information.
- Recurring electrical fault indicators.
- Abnormal equipment operating conditions.

### 12.3 Inspection Acceptance Requirements

Inspection frequencies, measurement methods, acceptance criteria, and corrective action requirements must be established using:

- Applicable manufacturer documentation.
- Equipment-specific maintenance requirements.
- Approved engineering procedures.
- Equipment criticality.
- Authorized safety procedures.
- Applicable quality requirements.

This capstone does not establish equipment-specific inspection acceptance limits.

## 13. Maintenance Documentation Requirements

Each applicable maintenance record should include:

| Required Field | Purpose |
|---|---|
| Equipment identification | Asset traceability |
| Work-center identification | Manufacturing location traceability |
| Work-order reference | Maintenance activity tracking |
| Inspection date | Maintenance history |
| Maintenance classification | Activity categorization |
| Equipment condition | Condition assessment |
| Inspection findings | Deficiency identification |
| Corrective action | Maintenance response |
| Responsible personnel | Accountability |
| Completion date | Schedule compliance |
| Verification results | Corrective action effectiveness |
| Return-to-service authorization | Operational accountability |
| Downtime classification | Performance measurement |
| Supporting evidence | Technical documentation |

Documentation should be maintained within an approved computerized maintenance management system or equivalent authorized recordkeeping system.

## 14. Monitoring and Review Schedule

### Daily Review

- Unplanned equipment downtime.
- Production achievement.
- Good-unit rate.
- Downtime reconciliation.
- Abnormal equipment conditions.
- Critical equipment deficiencies.

### Weekly Review

- Preventive maintenance compliance.
- Inspection completion.
- Reported MTTR.
- Reported MTBF.
- Failure-flagged record proportion.
- Maintenance documentation.
- Corrective action status.

### Monthly Review

- Downtime Pareto analysis.
- Work-center performance.
- Equipment reliability trends.
- Recurring equipment failures.
- Preventive maintenance effectiveness.
- Outstanding corrective actions.

### Quarterly Review

- Maintenance strategy effectiveness.
- Equipment criticality classifications.
- Inspection procedure effectiveness.
- Technical training requirements.
- Maintenance resource requirements.
- Continuous improvement opportunities.

## 15. Roles and Responsibilities

| Project Role | Control Responsibility |
|---|---|
| Green Belt Project Leader | KPI reporting, documentation, reconciliation monitoring, and improvement tracking |
| Mechanical SME | Mechanical inspection compliance and corrective action support |
| Electrical/Controls SME | Electrical inspection compliance, diagnostics, and corrective action support |
| Reliability Engineer | Statistical process monitoring, reliability analysis, and maintenance optimization |
| Process Owner | Operational approval, resource allocation, escalation, and long-term sustainability |

These responsibilities represent simulated project roles rather than actual assigned organizational personnel.

## 16. Corrective Action Tracking Template

| Field | Entry |
|---|---|
| Corrective action ID | |
| Date identified | |
| Equipment or work center | |
| Performance indicator | |
| Observed performance | |
| Required performance | |
| Description of deviation | |
| Supporting evidence | |
| Potential contributing factors | |
| Responsible role | |
| Proposed corrective action | |
| Approved completion date | |
| Completion status | |
| Verification method | |
| Verification result | |
| Closure approval | |
| Lessons learned | |

## 17. Reproducible Python Monitoring Example

The following example evaluates the proposed performance targets using previously calculated synthetic baseline measurements.

It does not represent actual post-improvement monitoring.

```python
import pandas as pd

control_metrics = pd.DataFrame([
    {
        "Metric": "Average unplanned downtime",
        "Baseline": 63.6602,
        "Target": 50.9282,
        "Direction": "Lower",
        "Unit": "minutes"
    },
    {
        "Metric": "Production achievement",
        "Baseline": 65.2513,
        "Target": 80.00,
        "Direction": "Higher",
        "Unit": "percent"
    },
    {
        "Metric": "Good-unit rate",
        "Baseline": 99.7277,
        "Target": 99.73,
        "Direction": "Higher",
        "Unit": "percent"
    },
    {
        "Metric": "Reported MTTR",
        "Baseline": 17.3336,
        "Target": 15.60,
        "Direction": "Lower",
        "Unit": "minutes"
    },
    {
        "Metric": "Reported MTBF",
        "Baseline": 198.6275,
        "Target": 218.49,
        "Direction": "Higher",
        "Unit": "minutes"
    },
    {
        "Metric": "Failure-flagged proportion",
        "Baseline": 38.47,
        "Target": 30.77,
        "Direction": "Lower",
        "Unit": "percent"
    },
    {
        "Metric": "Downtime reconciliation",
        "Baseline": 2958 / 3000 * 100,
        "Target": 99.00,
        "Direction": "Higher",
        "Unit": "percent"
    }
])

def evaluate_target(value, target, direction):

    if pd.isna(value):
        return "Not Available"

    if direction == "Lower":
        return (
            "Meets Target"
            if value <= target
            else "Below Required Performance"
        )

    return (
        "Meets Target"
        if value >= target
        else "Below Required Performance"
    )

control_metrics["Baseline_Status"] = (
    control_metrics.apply(
        lambda row: evaluate_target(
            row["Baseline"],
            row["Target"],
            row["Direction"]
        ),
        axis=1
    )
)

control_metrics["Post_Improvement"] = float("nan")

control_metrics["Post_Improvement_Status"] = (
    control_metrics.apply(
        lambda row: evaluate_target(
            row["Post_Improvement"],
            row["Target"],
            row["Direction"]
        ),
        axis=1
    )
)

print(
    control_metrics.round(4).to_string(index=False)
)
```

The post-improvement fields intentionally remain unavailable because no actual maintenance improvement program has been implemented.
The downtime reconciliation baseline uses the precision-corrected results established during the analytical reproducibility audit. The baseline compliance of 98.60% remains below the proposed 99.00% target. This monitoring example uses previously validated baseline measurements rather than recalculating reconciliation classifications from the source dataset.

## 18. Post-Improvement Verification Checklist

- [ ] Candidate physical root causes validated.
- [ ] Maintenance procedures reviewed and approved.
- [ ] Equipment-specific inspection criteria established.
- [ ] Required personnel training completed.
- [ ] Safety and operational approvals obtained.
- [ ] Authorized pilot implementation completed.
- [ ] Comparable post-improvement data collected.
- [ ] Minimum 20% average downtime reduction demonstrated.
- [ ] Production achievement of at least 80% demonstrated.
- [ ] Good-unit rate of at least 99.73% demonstrated.
- [ ] Supporting reliability targets evaluated.
- [ ] Appropriate statistical hypothesis testing completed.
- [ ] Process stability evaluated.
- [ ] Preventive maintenance compliance verified.
- [ ] Inspection compliance verified.
- [ ] Precision-corrected downtime reconciliation methodology consistently applied.
- [ ] Downtime reconciliation compliance of at least 99% demonstrated.
- [ ] Remaining downtime classification discrepancies investigated and documented.
- [ ] Maintenance documentation verified.
- [ ] Corrective action effectiveness verified.
- [ ] Implementation costs and benefits documented.
- [ ] Process owner approval obtained.

All implementation and post-improvement verification items remain pending.

## 19. Control Plan Revision Management

The Control Plan should be reviewed and updated when:

- Equipment configurations change.
- Maintenance procedures change.
- Equipment criticality changes.
- New failure mechanisms are identified.
- Performance targets are revised.
- Measurement definitions change.
- Statistical monitoring methods require adjustment.
- Corrective actions establish new maintenance requirements.

Revisions should be documented and approved before operational use.

| Revision | Description | Status |
|---|---|---|
| 1.0 | Initial proposed Control Plan | Academic capstone documentation |
| 1.1 | Corrected reconciliation baseline to 98.60%, standardized numerical precision requirements, and updated monitoring and verification procedures | Analytical methodology validated; operational implementation pending |

Revision 1.1 preserves the original operational performance targets and proposed maintenance improvement strategy.

The corrected reconciliation methodology improves measurement accuracy without establishing achieved operational improvements.

## 20. Project Limitations

- The project uses synthetic manufacturing data.
- Physical equipment failure mechanisms remain unverified.
- Proposed maintenance improvements have not been implemented.
- No actual maintenance compliance measurements are available.
- No post-improvement performance measurements are available.
- Statistical control limits have not been established.
- Implementation costs remain unverified.
- No actual downtime savings have been achieved.
- No verified financial benefits have been calculated.

## 21. Conclusion

The Control Plan establishes a structured framework for sustaining proposed improvements in equipment reliability, manufacturing performance, maintenance compliance, and documentation accuracy.

The proposed framework integrates measurable performance targets, statistical process control, preventive maintenance requirements, inspection compliance, corrective action procedures, and continuous improvement responsibilities.

The Control Plan completes the documented Lean Six Sigma DMAIC methodology while establishing the requirements for future authorized implementation and statistical validation.

Successful operational improvement must be demonstrated through comparable post-improvement measurements, verified process stability, maintenance compliance, and process owner approval.
