# homelab · Kubernetes security engineering

I run a three-node ARM64 Kubernetes cluster to study two questions. How can I tell whether a security change reduced exposure? When a service fails, what evidence survives the failure?

The first question shaped **the-eye**, a scanning and reporting workflow that keeps incomplete scans out of trend data. The second shaped how I investigate outages across the host, cluster and application layers.

| Engineering result | Evidence | What it establishes |
|---|---|---|
| 40 of 40 image references scanned | [Scan acceptance rules](docs/the-eye.md) | The selected inventory was covered and 54 pod configurations were checked separately. |
| 63.18% of baseline occurrences absent | [Remediation accounting](docs/case-studies/remediation.md) | The comparison separates retired images from changes to retained workloads. |
| 13 minutes 44 seconds between node state changes | [Worker outage investigation](docs/case-studies/worker-outage.md) | Cluster events and application samples measure different parts of recovery. |

**Evidence window:** December 2026. These are dated observations from a personal lab. Node labels are aliases. The diagrams preserve component relationships while omitting live addresses and access details.

## How the system fits together

A separate Linux workstation runs Ansible, schedules backups and scans images. One Raspberry Pi hosts the control plane and two run workloads. Local NVMe keeps storage simple, but a pod restart on another worker cannot make a node-local disk available there.

| Start here | What to look for |
|---|---|
| [Hardware and cluster design](docs/architecture/README.md) | Physical layout, placement constraints, runtime and deployed applications |
| [Traffic and trust](docs/architecture/network.md) | How a request reaches a service and where TLS terminates |
| [Deployment and hardening](docs/automation.md) | Ansible ordering, controls and change verification |
| [Observability](docs/observability.md) | Correlating Prometheus samples, Loki logs and Grafana snapshots |
| [the-eye](docs/the-eye.md) | Trivy coverage, TrivyHub receipts and failure handling |
| [Recovery](docs/recovery.md) | What a verified archive proves and where recovery still needs testing |
| [Roadmap](roadmap/README.md) | Planned expansion to six nodes and the quorum decision |

Browse the [six architecture diagrams](diagrams/README.md) or the [screenshot plan](images/screenshots/README.md). This repository contains engineering notes and diagrams. Operational inventory, deployment credentials and raw evidence stay outside it.

## Companion repositories

- [ansible-kubernetes](https://github.com/iamtylerman/ansible-kubernetes) contains the reusable provisioning roles and offline inventory checks.
- [devsecops-lab](https://github.com/iamtylerman/devsecops-lab) includes a synthetic scan comparison and the evidence verifier behind the remediation analysis.
