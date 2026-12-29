# the-eye · vulnerability scanning and reporting

[Workflow diagram](../diagrams/scanning.md) · [Remediation case study](case-studies/remediation.md)

**the-eye** is the portfolio name for my running Trivy-based scanning workflow. The automation is in use. Renaming every underlying service and resource is a separate, unfinished migration.

## The acceptance rule

A scheduled job on the management workstation inventories deployed images and pod configurations. It scans ARM64 image content, including locally built images, and checks Kubernetes manifests separately. A lock prevents the scheduled and manual workflows from writing the same evidence concurrently.

I accept a scan only when discovery returns a nonempty inventory, every image succeeds, the configuration scan completes, no scan errors remain and no tag fallback was needed. Mutable tags can identify different content by the time a scan runs. The publisher also reconciles image counts, pod coverage and finding totals against the saved inventory.

A failed attempt must stay visible. It updates attempt health while the last complete scan remains the source for exposure trends. A lower number produced by losing access to an image would otherwise look like an improvement.

## Three independent checks

| Check | December review |
|---|---|
| Coverage | All 40 discovered image references passed the scan gate. The configuration pass covered 54 pod records. |
| Publication | TrivyHub returned the same digest as the independently reconstructed latest snapshot. The reporting store held 28 snapshots. |
| Presentation | The Grafana check exercised both current metrics and saved detail queries. [Query results](observability.md) |

The internal TrivyHub build provides per-run inspection. The workflow keeps detailed package and advisory rows in snapshots. Prometheus scrapes aggregate metrics from a dedicated service. Keeping advisory identifiers and image digests out of metric labels limits time-series growth. Grafana links the summary to detailed evidence for investigation.

## Scope

Image findings describe package exposure. Configuration checks describe workload settings. I keep those totals separate. Neither proves exploitability, runtime compromise or full environment coverage. A successful scan and a successful upload are separate events, so I check both before reporting a change.
