# Physical and cluster architecture

[Physical layout](../../diagrams/physical.md) · [Kubernetes components](../../diagrams/kubernetes.md) · [Traffic and trust](network.md)

## Hardware inventory

| Alias | Responsibility | Hardware | Operating system |
|---|---|---|---|
| admin-01 | Administration, automation and reporting | Intel Core i7, 12 logical CPUs, approximately 16 GB RAM | RHEL 10 |
| control-01 | Kubernetes control plane and etcd | Raspberry Pi 5 Model B, 4 cores, 16 GB RAM, 500 GB NVMe | Ubuntu Server 26.04 LTS |
| worker-01 | Worker with local persistent storage | Raspberry Pi 5 Model B, 4 cores, 16 GB RAM, 500 GB NVMe | Ubuntu Server 26.04 LTS |
| worker-02 | Worker with local persistent storage | Raspberry Pi 5 Model B, 4 cores, 16 GB RAM, 500 GB NVMe | Ubuntu Server 26.04 LTS |

Each Pi reports about 465.8 GiB of disk capacity. The three drives are independent. Adding their capacities together would overstate the storage available to a workload that needs redundancy.

The rack groups the three Ethernet-connected boards. The management workstation is outside the Kubernetes scheduling boundary. The physical diagram groups equipment by function and omits exact placement, cabling and power distribution. The [outage investigation](../case-studies/worker-outage.md) explains why I now check link negotiation after moving hardware.

## Running software

| Layer | Components | Responsibility |
|---|---|---|
| Cluster | Kubernetes 1.36, CRI-O 1.36, etcd, CoreDNS | Workload scheduling, container execution, state and discovery |
| Cluster management | Rancher, Fleet, Rancher Backup, Metrics Server | Administration, management controllers, application backup and resource metrics |
| Connectivity | Calico VXLAN, MetalLB, Traefik, cert-manager | Pod connectivity, service advertisement, routing and certificate lifecycle |
| Telemetry | Prometheus, node exporter, kube-state-metrics, Alloy, Loki, Grafana | Host and cluster metrics, pod logs and dashboards |
| Workloads | Home Assistant and an internally maintained ARM64 TrivyHub build | Home automation and vulnerability reporting |

I checked software placement against running workloads, node status and volume bindings. Installation of a controller alone does not establish that every supported feature is in use.

## Failure boundaries

The cluster has one control plane. Existing containers may continue running during an API outage, but scheduling and reconciliation depend on restoring control-plane service. Worker capacity and control-plane availability are separate problems.

The live inventory showed six bound volumes with a retain policy. Node affinity ties local data to a worker. Retention helps prevent accidental reclamation. Recovering from disk loss still requires an independent copy. The [expansion plan](../../roadmap/README.md) treats storage recovery separately from compute capacity.
