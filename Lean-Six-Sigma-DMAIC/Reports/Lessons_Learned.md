# Lessons Learned and Professional Reflection

## Reducing Unplanned Equipment Downtime in Aerospace Automated Manufacturing Cells Using Lean Six Sigma DMAIC

**Author:** Harold Wanton  
**Methodology:** Lean Six Sigma Green Belt — DMAIC  
**Document Revision:** 1.1  

---

## 1. Introduction

Completing this Lean Six Sigma Green Belt capstone strengthened my understanding of how structured continuous improvement methodologies can be applied to equipment reliability, industrial maintenance, manufacturing performance, and operational decision-making.

My professional background in shipbuilding, mechanical maintenance, quality assurance, aerospace manufacturing equipment service, and military leadership provided a practical foundation for understanding the engineering and operational challenges examined throughout this project.

The project allowed me to integrate my technical maintenance experience with statistical analysis, data analytics, maintenance planning, and structured problem-solving methodologies.

## 2. Define Phase Lessons Learned

The Define phase reinforced the importance of establishing a clear problem statement before attempting to develop solutions.

I learned that effective continuous improvement projects require:

- Clearly defined business problems.
- Measurable project objectives.
- Realistic project boundaries.
- Defined stakeholder responsibilities.
- Structured project planning.
- Alignment between technical and operational requirements.

Developing the Project Charter and Team Charter demonstrated the importance of establishing accountability and defining project expectations before conducting detailed analysis.

The simulated multidisciplinary team structure also reinforced the value of integrating mechanical, electrical, reliability, and operational expertise.

## 3. Measure Phase Lessons Learned

The Measure phase strengthened my understanding of data quality, measurement consistency, and baseline performance development.

The project evaluated 3,000 manufacturing observations across 49 work centers and 118 original dataset variables.

Data validation identified 2,340 missing values within the coolant consumption variable. However, all 11 required analytical variables were complete.

This demonstrated that missing data must be evaluated within the context of the analytical objectives rather than automatically removing entire observations.

Additional lessons included:

- Establishing consistent performance indicator definitions.
- Validating production quantity relationships.
- Reviewing missing values and duplicate observations.
- Distinguishing aggregate performance ratios from record-level averages.
- Establishing comparable measurement periods.
- Documenting analytical assumptions.

One important lesson was recognizing that production achievement is not equivalent to overall equipment effectiveness.

Accurate performance measurement requires clearly defined metrics and appropriate supporting data.

## 4. Analyze Phase Lessons Learned

The Analyze phase provided the greatest opportunity to integrate statistical analysis with equipment maintenance and reliability principles.

I applied multiple analytical methods, including:

- Descriptive statistics.
- Distribution analysis.
- Interquartile range outlier analysis.
- Pareto analysis.
- Statistical hypothesis testing.
- Regression analysis.
- Cluster-robust statistical inference.
- Pearson correlation analysis.
- Spearman correlation analysis.
- Maintenance performance comparisons.
- Equipment condition analysis.
- Ishikawa cause-and-effect analysis.
- Five Whys analysis.

### 4.1 Pareto Analysis

The work-center Pareto analysis demonstrated that the conventional 80/20 concentration pattern should not be assumed without supporting evidence.

The ten highest-ranked work centers accounted for approximately 25.33% of total unplanned downtime.

However, category-level analysis identified mechanical and electrical downtime as major contributors, accounting for 68.39% of categorized downtime.

This reinforced the importance of selecting the appropriate level of analysis when prioritizing maintenance improvement opportunities.

### 4.2 Statistical Hypothesis Testing

Hypothesis testing demonstrated the importance of selecting statistical methods appropriate for the characteristics of the data.

The analysis identified unequal group variances and used Welch's independent-samples t-test, supported by a Mann-Whitney U test.

I learned that statistical significance must be interpreted alongside practical engineering significance and methodological limitations.

### 4.3 Regression Analysis

Work-center-adjusted regression analysis identified an association of approximately 67.80 additional minutes of downtime among failure-flagged records.

The use of cluster-robust standard errors strengthened my understanding of how grouped manufacturing observations can affect statistical inference.

This reinforced the importance of evaluating analytical assumptions rather than relying exclusively on simple group comparisons.

### 4.4 Correlation Analysis

The correlation analysis identified several important reliability relationships.

| Relationship | Spearman Correlation |
|---|---:|
| Downtime and reported MTBF | -0.8215 |
| Downtime and reported MTTR | 0.6598 |
| Downtime and production achievement | -0.6232 |
| Downtime and equipment failure flag | 0.6771 |

These findings strengthened my understanding of the relationships between equipment reliability, maintenance response, and manufacturing performance.

However, correlation does not establish causation.

Shared measurement definitions, potential confounding variables, and synthetic data-generation mechanisms must be considered when interpreting these relationships.

### 4.5 Maintenance Performance Analysis

Records containing an affirmative planned maintenance flag exhibited:

- 26.76% lower average unplanned downtime.
- 30.18% higher average reported MTBF.
- 5.75 percentage points lower failure-flagged record proportion.
- 2.88 percentage points higher production achievement.

These findings demonstrated the potential value of investigating structured maintenance scheduling and equipment condition monitoring.

The observed differences do not establish that planned maintenance caused the more favorable performance.

### 4.6 Root Cause Analysis

The Ishikawa and Five Whys methodologies reinforced the importance of distinguishing observed symptoms from potential underlying causes.

Although statistical analysis identified important downtime contributors and reliability relationships, physical equipment failure mechanisms could not be independently verified using synthetic manufacturing data.

I learned that statistical findings should guide technical investigations rather than replace equipment inspections, maintenance histories, and engineering validation.

### 4.7 Analytical Reproducibility and Numerical Precision

During the analytical reproducibility audit, I identified discrepancies between the originally published downtime reconciliation classifications and independently reproduced results.

Further investigation identified floating-point representation errors affecting comparisons at the 0.1-minute reconciliation tolerance boundary.

I evaluated three calculation approaches:

- Direct floating-point comparison.
- Epsilon-adjusted comparison.
- Rounded-difference comparison.

Both corrected calculation methods produced identical record classifications.

| Validation Indicator | Corrected Result |
|---|---:|
| Total manufacturing records | 3,000 |
| Records within reconciliation tolerance | 2,958 |
| Records outside reconciliation tolerance | 42 |
| Corrected reconciliation compliance | 98.60% |
| Net downtime discrepancy | 5,728.9634 min |
| Corrected validation checks passed | 14 of 14 |

The corrected methodology superseded the originally published reconciliation compliance of 86.97%.

The exact original unadjusted classification was not reproduced, reinforcing the importance of documenting computational environments, calculation methods, and numerical precision requirements.

This investigation strengthened my understanding of:

- Floating-point numerical representation.
- Numerical precision and tolerance boundaries.
- Independent analytical reproduction.
- Classification integrity verification.
- Statistical and computational quality assurance.
- Technical revision management.
- Transparent documentation of analytical corrections.

One of the most important lessons was recognizing that mathematically equivalent calculations can produce different computational classifications when numerical precision is not appropriately managed.

The correction improved analytical accuracy without changing the original downtime totals, primary Pareto findings, or actual manufacturing performance.

This experience reinforced the importance of independently validating analytical results before using them to support engineering and operational decisions.

## 5. Improve Phase Lessons Learned

The Improve phase strengthened my understanding of structured engineering decision-making.

Six potential improvement alternatives were evaluated using a weighted decision matrix.

The evaluation incorporated:

- Potential downtime reduction.
- Technical feasibility.
- Implementation cost.
- Sustainability.
- Implementation time.
- Safety and quality.

Standardized condition-based preventive maintenance received the highest preliminary weighted score of 4.55 out of 5.00.

This demonstrated the importance of evaluating improvement alternatives using multiple operational and engineering considerations rather than selecting a solution based on a single performance indicator.

The relatively small differences between the highest-ranked alternatives also demonstrated the importance of reviewing evaluation assumptions and conducting sensitivity analysis when business priorities change.

Safety and quality requirements must remain mandatory regardless of an alternative's weighted score.

## 6. Control Phase Lessons Learned

The Control phase reinforced that continuous improvement requires more than identifying problems and recommending solutions.

Sustainable improvement requires:

- Defined performance indicators.
- Consistent measurement procedures.
- Assigned responsibilities.
- Maintenance compliance monitoring.
- Corrective action tracking.
- Statistical process monitoring.
- Documentation requirements.
- Periodic management review.

Developing the Control Plan strengthened my understanding of the distinction between operational performance targets and statistical control limits.

Performance targets describe desired outcomes, while statistical control limits describe expected process variation.

I also learned that achieving an improvement target does not independently establish process stability.

Future operational implementation would require appropriate baseline and post-improvement measurements, validated statistical methods, and process owner approval.

## 7. Professional Application

The knowledge developed throughout this project complements my professional experience in industrial maintenance, shipbuilding, quality assurance, aerospace manufacturing equipment service, and military leadership.

### 7.1 Equipment Reliability

The project strengthened my ability to evaluate:

- Equipment downtime patterns.
- Reported maintenance and reliability indicators.
- Equipment condition relationships.
- Maintenance performance variability.
- Potential reliability improvement opportunities.

### 7.2 Mechanical and Electrical Maintenance

The project demonstrated how mechanical and electrical maintenance knowledge can support data-driven engineering decisions.

Potential professional applications include:

- Mechanical equipment inspections.
- Electrical and control system inspections.
- Preventive maintenance planning.
- Equipment troubleshooting.
- Equipment condition monitoring.
- Maintenance documentation.
- Corrective action development.

### 7.3 Aerospace Manufacturing

The project strengthened my understanding of how equipment reliability can influence production achievement within automated manufacturing environments.

The analytical framework can support future investigations involving manufacturing equipment, industrial automation, production interruptions, and maintenance effectiveness.

### 7.4 Quality Assurance

The project reinforced the importance of:

- Measurement accuracy.
- Documentation consistency.
- Inspection requirements.
- Corrective action verification.
- Product quality monitoring.
- Process compliance.
- Traceability.

### 7.5 Project Management and Leadership

The DMAIC methodology provided a structured framework for integrating project planning, stakeholder responsibilities, technical analysis, improvement selection, and performance monitoring.

These principles complement my military leadership and industrial maintenance experience.

## 8. Technical Competencies Developed

| Competency | Project Application |
|---|---|
| Lean Six Sigma DMAIC | Structured continuous improvement |
| Python programming | Data preparation and statistical analysis |
| SQL | Supporting manufacturing performance analysis |
| Data validation | Measurement integrity and completeness assessment |
| Analytical reproducibility | Independent reproduction of published analytical results |
| Numerical quality assurance | Floating-point precision investigation and tolerance validation |
| Technical revision management | Documented analytical corrections and cross-document consistency management |
| Statistical analysis | Hypothesis testing and descriptive statistics |
| Regression modeling | Work-center-adjusted statistical analysis |
| Reliability analysis | Reported MTTR, MTBF, and equipment condition |
| Maintenance planning | Proposed preventive maintenance strategy |
| Root cause analysis | Ishikawa and Five Whys methodology |
| Decision analysis | Weighted improvement evaluation |
| Statistical process control | Proposed monitoring framework |
| Technical documentation | Structured engineering reports |
| Project management | Project scope, responsibilities, and milestones |

## 9. Challenges and Lessons

| Challenge | Lesson Learned |
|---|---|
| Missing dataset values | Evaluate missing information against analytical requirements |
| Unequal group variances | Select appropriate statistical testing methods |
| Grouped manufacturing observations | Consider clustering and observation dependence |
| Statistical outliers | Investigate unusual values before removing observations |
| Downtime reconciliation discrepancies | Validate measurement definitions and reporting consistency |
| Floating-point representation errors | Standardize numerical precision before applying classification thresholds |
| Analytical reproduction discrepancies | Investigate calculation differences and validate corrected methodologies |
| Cross-document numerical consistency | Maintain consistent validated results and transparent revision histories |
| Corrected analytical baselines | Distinguish measurement corrections from actual operational improvements |
| Unequal maintenance group sizes | Interpret descriptive comparisons cautiously |
| Potential confounding | Avoid unsupported causal conclusions |
| Synthetic manufacturing data | Distinguish analytical findings from actual operational evidence |
| Unverified implementation costs | Avoid unsupported financial benefit claims |
| Missing post-improvement measurements | Separate proposed targets from achieved results |

## 10. Future Professional Development

This project established a foundation for continued professional development in the following areas:

### Industrial Automation and Controls

- Programmable logic controllers.
- Industrial sensors and instrumentation.
- Electrical troubleshooting.
- Industrial communication networks.
- Equipment diagnostic systems.

### Equipment Reliability and Maintenance

- Condition monitoring.
- Reliability-centered maintenance.
- Failure mode and effects analysis.
- Vibration analysis fundamentals.
- Maintenance planning and scheduling.
- Computerized maintenance management systems.

### Advanced Manufacturing Analytics

- Time-series analysis.
- Statistical process control.
- Equipment performance dashboards.
- Reliability modeling.
- Maintenance data integration.
- Automated performance reporting.

### Continuous Improvement and Project Management

- Advanced Lean Six Sigma methodologies.
- Process capability analysis.
- Risk management.
- Engineering project coordination.
- Financial benefit validation.
- Continuous improvement leadership.

## 11. Future Project Enhancements

Potential extensions of this project include:

1. Obtain authorized operational manufacturing and maintenance data.
2. Validate equipment-specific failure mechanisms.
3. Develop equipment criticality assessments.
4. Conduct failure mode and effects analysis.
5. Integrate condition monitoring measurements.
6. Develop automated maintenance performance dashboards.
7. Establish validated statistical control limits.
8. Conduct authorized pilot improvement implementation.
9. Evaluate comparable post-improvement measurements.
10. Calculate verified operational and financial benefits.

These activities represent future development opportunities and have not been completed as part of this capstone.

## 12. Professional Integrity and Analytical Limitations

One of the most important lessons from this project was the importance of accurately representing analytical findings and professional accomplishments.

The project uses synthetic manufacturing data.

Although the analytical work was completed, the proposed maintenance improvement strategy has not been implemented in an actual manufacturing environment.

The proposed 20% downtime reduction and approximately 636.60 hours of reduced downtime represent improvement targets rather than achieved operational results.

No verified financial savings, operational cost avoidance, or post-implementation performance improvements are claimed.

Maintaining these distinctions is essential to responsible engineering analysis, professional credibility, and evidence-based decision-making.

The analytical reproducibility audit further reinforced these principles.

When numerical discrepancies were identified, the appropriate response was to investigate the calculation methodology, validate the corrected results, preserve the historical record, and update affected technical documentation.

Correcting an analytical baseline does not establish an improvement in equipment reliability, maintenance effectiveness, or manufacturing performance.

Transparent correction of analytical errors is an essential component of professional accountability and responsible data-driven decision-making.

## 13. Final Reflection

Completing this Lean Six Sigma Green Belt capstone strengthened my ability to approach industrial maintenance and manufacturing challenges through structured, evidence-based problem-solving.

The project allowed me to combine my professional maintenance experience with statistical analysis, manufacturing analytics, reliability principles, and continuous improvement methodology.

The most valuable lesson was understanding how technical maintenance knowledge and data analytics can complement one another when evaluating equipment performance and developing improvement strategies.

I also gained a greater appreciation for measurement integrity, statistical assumptions, multidisciplinary collaboration, and the importance of validating improvement outcomes before claiming operational success.

The analytical reproducibility investigation also strengthened my ability to approach numerical discrepancies using the same structured problem-solving principles applied in equipment troubleshooting.

Rather than accepting inconsistent results, I investigated the underlying calculation behavior, evaluated alternative methods, validated the corrected classifications, and documented the findings.

This experience demonstrated how technical troubleshooting, statistical analysis, and quality assurance principles can complement one another in industrial analytics and engineering applications.

Moving forward, I intend to continue developing my technical capabilities in industrial automation, equipment reliability, instrumentation, electrical troubleshooting, manufacturing analytics, and continuous improvement.

This project represents an important step in my professional development toward integrating hands-on technical experience with engineering analysis, maintenance optimization, and technical leadership.

## 14. Revision History

| Revision | Description |
|---|---|
| 1.0 | Initial professional reflection and lessons learned from the Lean Six Sigma DMAIC capstone. |
| 1.1 | Added analytical reproducibility findings, numerical precision lessons, corrected methodology validation, and technical revision management competencies. |

Revision 1.1 documents additional professional learning gained during the analytical reproducibility audit.

The revision does not claim actual operational improvements, implemented maintenance changes, or verified financial savings.

---

## Related Project Documentation

- [Executive Summary](Executive_Summary.md)
- [Final Project Report](Final_Project_Report.md)
- [DMAIC Project Overview](../README.md)
- [Original Manufacturing Analytics Project](../../README.md)

## Author

**Harold Wanton**

[GitHub Professional Portfolio](https://github.com/hwant2)
