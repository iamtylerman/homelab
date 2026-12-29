# Infrastructure deployment automation

The deployment sequence groups the eleven Ansible phases. The decision points describe operator checks around those phases.

```mermaid
flowchart TB
  A["Review inventory and version pins"] --> B{"Preflight and recovery checks pass?"}
  B -->|"No"| X["Stop and correct inputs"]
  B -->|"Yes"| C["1–3 · OS, CRI-O and Kubernetes packages"]
  C --> D["4–6 · Control plane, workers and Calico"]
  D --> E["7–9 · Helm, MetalLB, Traefik and cert-manager"]
  E --> F["10–11 · Rancher and observability"]
  F --> G{"Readiness and application checks pass?"}
  G -->|"Yes"| H["Record evidence and accept"]
  G -->|"No"| J["Stop and assess rollback compatibility"]
  classDef step fill:#173654,color:#fff,stroke:#173654
  classDef stop fill:#fff0d3,color:#693908,stroke:#bd7415
  class C,D,E,F step
  class X,J stop
```

For maintenance, scope the change to the affected workload. [Control checks](../docs/automation.md)
