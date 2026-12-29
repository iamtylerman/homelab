# Observability across failure boundaries

[Telemetry diagram](../diagrams/observability.md) · [Incident example](case-studies/worker-outage.md)

| Question | Signal | Interpretation |
|---|---|---|
| Can the monitoring system reach this target? | Prometheus scrape success and duration | Compare peer targets to distinguish one failed host from a scrape outage. |
| What did Kubernetes observe? | Node conditions, events and kube-state-metrics | A controller reports state after detection delays. |
| What did the workload emit? | Alloy discovers pod logs and forwards them to Loki. | A gap can reflect collection failure, a quiet application or a stopped source. |
| Is the security summary current? | Latest successful scan time, attempt status and publication receipt | A previous valid snapshot can remain visible after a failed attempt. |

Grafana combines live aggregate metrics with snapshot-backed tables. On 29 December, a read-only dashboard check validated **49 metric values, 33 live queries and 22 snapshot queries**. The check found no pending publication receipts. This tested the reporting path at one point in time.

For host investigations I also consult the node journal and boot boundaries. Pod logging alone cannot reconstruct every host failure. I normalize timestamps before comparing evidence and record uncertainty when the sample interval is wider than the event.
