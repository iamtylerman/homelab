# Backup assurance and recovery

The management workstation runs a daily encrypted backup before the scheduled vulnerability scan. The backup workflow checks archive integrity and retains the newest 14 completed routine backups. The December review found a successful service result and a verification marker for the latest scheduled archive.

## Recovery boundaries

| Protected state | Recovery concern |
|---|---|
| Cluster snapshot, PKI and configuration | Restore compatible versions and consistent trust material on isolated hosts. |
| Ansible project and version choices | Reconstruct the management environment before attempting deployment. Keep access material separate. |
| Grafana database and configuration | Use a compatible version and preserve encryption settings. The database and cluster snapshot have separate capture times. |
| TrivyHub database, recovery artifact and reporting evidence | Reconcile scan identifiers, receipts and counts before enabling scheduled writers. |

Backup verification checks ciphertext and decrypted archive integrity. A readable archive alone cannot demonstrate application recovery. The project backup does not guarantee restoration of Prometheus history, Loki history or every application volume.

## Recovery acceptance plan

1. Work from an independent copy in an isolated environment and verify the archive manifest.
2. Rebuild the administrative environment and match the recorded component versions.
3. Recover control-plane state into a separate target. Check API readiness, identity, networking and controllers.
4. Recover application data using its own consistency requirements. Validate a dashboard query, a historical snapshot and a representative application action.
5. Reconcile scheduled jobs and avoid duplicate writers. Record elapsed time and missing data before deciding whether to cut over.

This is an acceptance plan. I have not established a measured end-to-end recovery time or a guaranteed recovery point for every workload.
