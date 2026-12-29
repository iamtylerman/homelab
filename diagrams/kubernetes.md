# Kubernetes architecture

The API is the coordination point. The worker pool groups workloads by function without promising a fixed pod placement.

```mermaid
flowchart TB
  M["Ansible and Helm"] --> API
  R["Rancher management"] --> API
  subgraph CP["control-01"]
    API["Kubernetes API"] <--> DB[("etcd")]
    S["Scheduler and controllers"] <--> API
  end
  subgraph WP["worker-01 and worker-02"]
    K["Kubelets"] --> CR["CRI-O"]
    CR --> A["Application pods"]
    CR --> O["Telemetry pods"]
    A --> V[("Node-local volumes")]
    O --> V
  end
  K <-->|"Desired state and status"| API
  C["Calico networking"] --- A
  C --- O
  classDef key fill:#173654,color:#fff,stroke:#173654
  classDef storage fill:#dbf4ed,color:#103f3b,stroke:#278579
  class API,CR key
  class DB,V storage
```

A retained volume remains tied to its storage location. [Design tradeoffs](../docs/architecture/README.md)
