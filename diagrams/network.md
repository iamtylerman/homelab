# Network and ingress

Solid arrows trace a request. Dotted arrows show advertisement and certificate management.

```mermaid
flowchart TB
  U["Trusted client"] -->|"HTTPS · dashboard.example.invalid"| IP["Ingress service<br/>192.0.2.20 · example"]
  L["MetalLB · layer 2"] -.->|"Advertises"| IP
  IP --> T["Traefik · TLS termination"]
  CA["Private CA issuer"] -.-> CM["cert-manager"]
  CM -.->|"Reconciles certificate"| T
  T -->|"Host rule"| S["Backend service"]
  S --> P["Ready application pod"]
  N["Calico · VXLAN across nodes"] --- P
  classDef edge fill:#173654,color:#fff,stroke:#173654
  classDef trust fill:#dbf4ed,color:#103f3b,stroke:#278579
  class IP,T edge
  class CA,CM trust
```

The address is reserved for documentation. [Trust and troubleshooting](../docs/architecture/network.md)
