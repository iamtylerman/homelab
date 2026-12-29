# Physical infrastructure

The workstation administers the rack over Ethernet. The drawing shows connectivity and storage ownership, without assigning rack positions or switch ports.

```mermaid
flowchart TB
  A["admin-01<br/>RHEL workstation"] --> L["Local Ethernet"]
  subgraph rack["Current rack · three ARM64 boards"]
    direction LR
    C["control-01<br/>Raspberry Pi 5"] --- CD[("Local NVMe")]
    W["worker-01<br/>Raspberry Pi 5"] --- WD[("Local NVMe")]
    X["worker-02<br/>Raspberry Pi 5"] --- XD[("Local NVMe")]
  end
  L --- C
  L --- W
  L --- X
  classDef admin fill:#173654,color:#fff,stroke:#173654
  classDef drive fill:#dbf4ed,color:#103f3b,stroke:#278579
  class A,L admin
  class CD,WD,XD drive
```

[Hardware specifications](../docs/architecture/README.md)
