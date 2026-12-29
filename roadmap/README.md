# Roadmap

## Current baseline

One control-plane node, two workers and a separate management workstation. The cluster runs scheduled vulnerability scanning and encrypted backups. It uses node-local storage and has a single control-plane failure domain.

## Planned expansion

| Role | Current | Addition | Planned total |
|---|---:|---:|---:|
| Control plane | 1 | 1 | 2 |
| Workers | 2 | 2 | 4 |
| Cluster nodes | 3 | 3 | 6 |

**Design decision before expansion:** determine the etcd membership and API endpoint strategy. If both control-plane nodes each host a voting etcd member, that two-member group needs both votes. Losing either member loses quorum. A second control-plane host alone does not establish high availability. See the [etcd quorum guidance](https://etcd.io/docs/v3.6/faq/).

Before placing workloads on the new workers I plan to measure rack power, cooling, link negotiation and storage requirements. Acceptance checks include node readiness, telemetry visibility and a controlled workload placement test.

## Proposed engineering work

- **Availability:** rehearse a node loss in isolation and record which workloads recover without manual storage intervention.
- **Recovery:** measure an application restore from a verified backup, including the gap between restored and latest evidence.
- **Reporting:** finish the underlying the-eye naming migration while preserving the existing schedule, history and dashboard continuity.
- **Operations:** record a physical baseline after rack changes and compare link state across boots.

These are planning targets. Hardware selection, timing and the final availability design remain open.
