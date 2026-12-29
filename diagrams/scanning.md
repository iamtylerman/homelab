# the-eye · from inventory to verification

A failed scan changes the status of the attempt. Only a complete inventory can update the current exposure measurement.

```mermaid
flowchart TB
  I["Scheduled or manual inventory"] --> A["Scan ARM64 images"]
  I --> B["Check pod configurations"]
  A --> Q{"Complete and consistent?"}
  B --> Q
  Q -->|"No"| F["Flag failed attempt<br/>Keep previous snapshot"]
  Q -->|"Yes"| S[("Complete snapshot")]
  S --> H["TrivyHub · check receipt"]
  S --> G["Grafana · trends and details"]
  F -->|"Health only"| G
  H --> D["Review package and workload evidence"]
  G --> D
  D --> R{"Disposition"}
  R -->|"Patch"| V["Test candidate and verify rollout"]
  R -->|"Retire"| T["Confirm removal from inventory"]
  R -->|"Defer"| W["Record reason and revisit"]
  V --> I
  T --> I
  W --> I
  classDef accepted fill:#dbf4ed,color:#103f3b,stroke:#278579
  classDef hold fill:#fff0d3,color:#693908,stroke:#bd7415
  class S,V,T accepted
  class F,W hold
```

[Counting retired images separately](../docs/case-studies/remediation.md)
