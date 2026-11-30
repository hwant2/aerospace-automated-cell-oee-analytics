# Lean Six Sigma Green Belt — Current-State Process Map

## 1. Purpose

Document the current-state manufacturing process to identify operational activities, equipment failure points, maintenance interventions, quality inspections, and performance monitoring responsibilities.

## 2. Current-State Process Flow

```mermaid
flowchart TD
    A([Start]) --> B[Production scheduling]
    B --> C[Equipment preparation and inspection]
    C --> D[Start manufacturing operations]
    D --> E{Equipment failure detected?}

    E -->|Yes| F[Stop affected equipment]
    F --> G[Record unplanned downtime]
    G --> H[Mechanical and electrical troubleshooting]
    H --> I[Perform authorized corrective maintenance]
    I --> J{Equipment ready for service?}

    J -->|No| H
    J -->|Yes| K[Authorize return to service]
    K --> L[Resume manufacturing operations]

    E -->|No| L

    L --> M[Perform quality inspection]
    M --> N{Product meets requirements?}

    N -->|Yes| O[Record good units]
    N -->|No| P[Record defective units]

    O --> Q[Review production and reliability metrics]
    P --> Q

    Q --> R[Management performance review]
    R --> S([End])

    classDef operation fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef decision fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef maintenance fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef review fill:#dcfce7,stroke:#16a34a,color:#14532d

    class B,C,D,K,L,M,O,P operation
    class E,J,N decision
    class F,G,H,I maintenance
    class Q,R review
```

## 3. Functional Responsibilities

| Functional Area | Process Responsibility |
|---|---|
| Production Planning | Establish production schedules and output requirements |
| Manufacturing Operations | Prepare equipment and execute production activities |
| Mechanical Maintenance | Investigate mechanical faults and perform authorized repairs |
| Electrical and Controls Maintenance | Investigate electrical, sensor, and automation faults |
| Quality Assurance | Inspect products and classify acceptable and defective units |
| Reliability Engineering | Evaluate downtime, MTTR, MTBF, and failure patterns |
| Production Management | Review performance and prioritize improvement opportunities |

## 4. Critical Measurement Points

| Process Activity | Associated Measurement |
|---|---|
| Production scheduling | Planned production quantity |
| Manufacturing operations | Actual production quantity |
| Equipment failure identification | Equipment failure flag |
| Equipment interruption | Unplanned downtime minutes |
| Maintenance intervention | Reported MTTR |
| Equipment reliability review | Reported MTBF |
| Quality inspection | Good and defective units |
| Performance review | Production achievement and good-unit rate |

## 5. Potential Process Improvement Opportunities

| Process Area | Improvement Opportunity |
|---|---|
| Equipment preparation | Standardized condition inspections |
| Failure identification | Earlier detection of equipment degradation |
| Maintenance intervention | Standardized troubleshooting procedures |
| Downtime documentation | Consistent downtime classification |
| Reliability monitoring | Condition-based preventive maintenance |
| Management review | Structured performance monitoring and corrective actions |

These opportunities require further evaluation during the Analyze and Improve phases.

## 6. Process Map Limitations

This process map represents a conceptual current-state manufacturing workflow developed for an educational Lean Six Sigma project.

The workflow has not been independently validated through direct observation of an operating manufacturing facility.

The project uses synthetic manufacturing data and does not disclose proprietary employer procedures.

## 7. Measure Phase Conclusion

The current-state process map establishes a structured representation of manufacturing operations, maintenance activities, quality inspection, and performance monitoring.

Together with the Data Collection Plan, it provides the foundation for statistical analysis and investigation of potential downtime contributors.
