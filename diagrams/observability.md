# Monitoring and observability

The upper paths carry measurements and logs. Grafana queries both stores and presents separate snapshot-backed detail.

```mermaid
flowchart LR
  N["Node exporter"] -->|"Metrics"| P[("Prometheus")]
  K["kube-state-metrics"] --> P
  E["the-eye aggregates"] --> P
  A["Pod logs"] --> C["Alloy"] --> L[("Loki")]
  P -->|"Query results"| G["Grafana"]
  L -->|"Log results"| G
  S["Validated scan snapshots"] -->|"Prepared tables"| G
  G --> H["Operator"]
  classDef core fill:#173654,color:#fff,stroke:#173654
  classDef stores fill:#dbf4ed,color:#103f3b,stroke:#278579
  class G core
  class P,L stores
```

Arrows show data direction. Prometheus initiates the scrapes. [Signal interpretation](../docs/observability.md)
