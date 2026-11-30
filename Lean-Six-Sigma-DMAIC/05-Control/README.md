# Phase 5 — Control

## 1. Phase Overview

The Control phase establishes a structured performance monitoring and maintenance management framework designed to sustain proposed improvements in equipment reliability, manufacturing performance, and maintenance effectiveness.

The selected improvement strategy is a standardized condition-based preventive maintenance program incorporating mechanical and electrical inspections, equipment condition monitoring, standardized troubleshooting, and maintenance documentation.

The Control phase defines the performance indicators, monitoring frequencies, responsibilities, corrective action procedures, and validation requirements necessary to evaluate and sustain future improvements.

## 2. Control Phase Objectives

- Sustain the proposed 20% reduction in unplanned equipment downtime.
- Maintain aggregate production achievement of at least 80%.
- Maintain an aggregate good-unit rate of at least 99.73%.
- Improve equipment reliability.
- Reduce equipment repair duration.
- Maintain preventive maintenance compliance.
- Standardize mechanical and electrical inspections.
- Improve maintenance documentation accuracy.
- Establish corrective action and escalation procedures.
- Support continuous improvement.

These objectives represent proposed performance requirements rather than achieved operational results.

## 3. Baseline and Proposed Performance Targets

| Performance Indicator | Baseline | Proposed Target |
|---|---:|---:|
| Total unplanned downtime | 190,980.6634 min | <= 152,784.5307 min |
| Average unplanned downtime | 63.6602 min | <= 50.9282 min |
| Aggregate production achievement | 65.2513% | >= 80.00% |
| Aggregate good-unit rate | 99.7277% | >= 99.73% |
| Average reported MTTR | 17.3336 min | <= 15.60 min |
| Average reported MTBF | 198.6275 min | >= 218.49 min |
| Failure-flagged record proportion | 38.47% | <= 30.77% |

Total downtime comparisons require comparable operating exposure and measurement periods.

Production achievement is calculated as actual production divided by planned production and is not equivalent to overall equipment effectiveness (OEE).

## 4. Maintenance Process Control Requirements

| Control Requirement | Proposed Target | Monitoring Frequency |
|---|---:|---|
| Preventive maintenance completion | >= 95% | Weekly |
| Scheduled mechanical inspections | 100% | Per approved schedule |
| Scheduled electrical inspections | 100% | Per approved schedule |
| Critical deficiencies addressed before authorized return to service | 100% | Per occurrence |
| Downtime record reconciliation | >= 99% | Daily |
| Maintenance documentation completion | 100% | Weekly |

These process control targets require operational approval before implementation.

Applicable equipment manufacturer requirements, safety procedures, and quality requirements remain mandatory.

## 5. Statistical Process Control Framework

Statistical process control methods are proposed to evaluate process stability, identify abnormal performance, and support corrective action decisions.

| Performance Indicator | Proposed Monitoring Method |
|---|---|
| Unplanned equipment downtime | Individuals and Moving Range chart |
| Production achievement | Individuals and Moving Range chart or suitable subgroup chart |
| Product defect proportion | P-chart |
| Equipment failure-flagged proportion | P-chart, subject to statistical assumptions |
| Reported MTTR | Individuals and Moving Range chart |
| Reported MTBF | Reliability trend analysis |
| Downtime category contributions | Monthly Pareto analysis |
| Preventive maintenance compliance | Run chart |
| Inspection completion | Compliance monitoring |
| Downtime reporting accuracy | Reconciliation monitoring |

Control chart selection must be validated against the measurement structure, subgroup characteristics, observation dependence, and operating conditions.

## 6. Performance Targets Versus Statistical Control Limits

Performance targets represent desired operational outcomes.

Statistical control limits represent expected process variation estimated from appropriate process measurements.

Performance targets must not be treated as statistical control limits.

Upper and lower control limits will be established only after:

1. Appropriate chronological performance data are available.
2. Measurement definitions have been validated.
3. Suitable rational subgroups have been identified where applicable.
4. Baseline process stability has been evaluated.
5. Work-center differences and observation dependence have been considered.
6. The selected statistical monitoring method has been validated.

No statistical control limits are claimed in this capstone.

## 7. Monitoring and Review Schedule

### 7.1 Daily Monitoring

- Average unplanned equipment downtime.
- Production achievement.
- Good-unit rate.
- Downtime classification and reconciliation.
- Abnormal equipment conditions.
- Critical equipment deficiencies.

### 7.2 Weekly Monitoring

- Preventive maintenance completion.
- Equipment failure-flagged proportion.
- Reported MTTR.
- Reported MTBF.
- Maintenance documentation completion.
- Corrective action status.
- Inspection compliance.

### 7.3 Monthly Monitoring

- Downtime category Pareto analysis.
- Manufacturing work-center performance.
- Equipment reliability trends.
- Recurring equipment failure patterns.
- Maintenance program effectiveness.
- Outstanding corrective actions.

### 7.4 Quarterly Monitoring

- Preventive maintenance strategy effectiveness.
- Equipment criticality classifications.
- Inspection procedure effectiveness.
- Maintenance resource requirements.
- Technical training requirements.
- Continuous improvement opportunities.

## 8. Proposed Control Responsibilities

| Project Role | Responsibility |
|---|---|
| Green Belt Project Leader | Performance monitoring, KPI reporting, documentation, and improvement tracking |
| Mechanical SME | Mechanical inspection compliance and corrective action support |
| Electrical/Controls SME | Electrical inspection compliance, diagnostics, and corrective action support |
| Reliability Engineer | Statistical process monitoring, reliability trends, and maintenance optimization |
| Process Owner | Operational approval, resource allocation, accountability, and long-term sustainability |

These responsibilities represent simulated project roles established for the academic capstone.

## 9. Corrective Action and Escalation Framework

When abnormal performance or missed targets are identified, the proposed response process includes:

1. Identify and document the performance deviation.
2. Evaluate measurement accuracy.
3. Investigate potential contributing factors.
4. Assign corrective action responsibility.
5. Establish an approved corrective action timeline.
6. Complete authorized corrective actions.
7. Verify corrective action effectiveness.
8. Document findings and lessons learned.
9. Continue performance monitoring.
10. Escalate unresolved or recurring issues to the process owner.

Safety-critical conditions require affected operations to be stopped in accordance with applicable authorized safety procedures.

Quality-related deviations require appropriate containment, investigation, and disposition under approved quality procedures.

## 10. Proposed Control Response Workflow

```mermaid
flowchart TD

    A[Collect performance measurements] --> B[Validate measurement accuracy]

    B --> C[Review performance indicators]

    C --> D{Safety or quality concern?}

    D -->|Yes| E[Apply approved safety or quality response]

    E --> H[Investigate contributing factors]

    D -->|No| F{Target missed or abnormal variation?}

    F -->|No| G[Continue routine monitoring]

    F -->|Yes| H

    H --> I[Assign corrective action responsibility]

    I --> J[Complete authorized corrective action]

    J --> K{Corrective action effective?}

    K -->|No| L[Escalate and revise corrective action]

    L --> H

    K -->|Yes| M[Document and verify results]

    M --> G

    G --> A
```

## 11. Maintenance Documentation Requirements

The proposed maintenance documentation framework includes:

- Equipment identification.
- Manufacturing work-center identification.
- Maintenance classification.
- Inspection date.
- Inspection results.
- Equipment condition assessment.
- Identified deficiencies.
- Corrective action requirements.
- Maintenance work-order reference.
- Responsible maintenance personnel.
- Completion status.
- Verification results.
- Authorized return-to-service status.
- Downtime classification.

Documentation requirements should be incorporated into an approved maintenance management system.

## 12. Post-Improvement Validation Requirements

The proposed improvement program must be evaluated using comparable baseline and post-improvement measurements.

Validation requirements include:

- Confirm comparable operating exposure.
- Verify a minimum 20% reduction in average unplanned downtime.
- Evaluate total downtime reduction under comparable exposure.
- Verify aggregate production achievement of at least 80%.
- Verify an aggregate good-unit rate of at least 99.73%.
- Evaluate reported MTTR and MTBF performance.
- Evaluate equipment failure-flagged record proportions.
- Conduct appropriate statistical hypothesis testing.
- Evaluate process stability.
- Verify maintenance and inspection compliance.
- Document actual implementation costs and benefits.
- Obtain process owner approval.

The statistical evaluation should account for work-center differences, measurement dependence, and other relevant operating conditions.

No post-improvement measurements are currently available.

## 13. Continuous Improvement Framework

The proposed control system supports continuous improvement through:

- Routine performance monitoring.
- Preventive maintenance program reviews.
- Equipment reliability assessments.
- Corrective action tracking.
- Updated maintenance procedures.
- Technical knowledge sharing.
- Improved maintenance documentation.
- Periodic review of equipment condition criteria.
- Evaluation of recurring downtime contributors.

Future improvements should be based on validated operational evidence and appropriate engineering approval.

## 14. Phase Deliverables

| Deliverable | Description |
|---|---|
| [Control Plan](Control_Plan.md) | Detailed performance monitoring requirements, measurement methods, responsibilities, control mechanisms, and corrective action procedures |

## 15. Project Limitations

- The project uses synthetic manufacturing data.
- The selected improvement program has not been implemented.
- No actual maintenance compliance measurements are available.
- No post-improvement performance measurements are available.
- Statistical control limits have not been established.
- Physical equipment failure mechanisms remain unverified.
- No verified operational savings have been achieved.
- No verified financial benefits have been calculated.

The Control phase represents a proposed operational sustainability framework.

## 16. Phase Conclusion

The Control phase establishes a structured approach for monitoring equipment reliability, manufacturing performance, preventive maintenance compliance, inspection effectiveness, and maintenance documentation.

The proposed control framework integrates statistical process control, performance targets, corrective action procedures, maintenance accountability, and continuous improvement practices.

Future authorized implementation and post-improvement validation are required before the proposed maintenance strategy can be classified as operationally successful.

This framework completes the planned DMAIC methodology and establishes requirements for sustained equipment reliability and manufacturing performance improvement.
