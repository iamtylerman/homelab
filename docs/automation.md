# Infrastructure as code and security controls

[Deployment diagram](../diagrams/deployment.md)

## Why the order matters

Ansible organizes the deployment into eleven phases. The first three prepare the operating system, CRI-O and Kubernetes packages. The next three initialize the control plane, join workers and establish Calico networking. Helm and MetalLB precede ingress, certificate management, Rancher and finally the monitoring stack.

That order makes failures easier to isolate. A pending service address deserves a MetalLB check before changing an ingress route. An image that cannot start on ARM64 deserves an architecture check before changing application configuration.

The management workstation separates inventory and site variables from role logic. The private configuration baseline includes a local check for expected node membership, address uniqueness, monitoring placement and the disabled reset flag. It can detect an inventory mistake without contacting a cluster node. It cannot establish runtime health.

## Controls and verification

| Risk | Implementation | Evidence or limitation |
|---|---|---|
| Excess container privileges | The TrivyHub workload runs as non-root, drops all Linux capabilities, disables privilege escalation and uses runtime-default seccomp. | Verified in the deployed pod template. This is a workload-specific observation. |
| Unnecessary access | The same workload disables automatic service-account token mounting and uses a read-only root filesystem. | Explicit writable mounts still need protection and backup. |
| Configuration drift | Ansible hardening tasks check ownership and file type before tightening kubelet permissions. | Review task results and service health. A playbook alone is insufficient evidence of compliance. |
| Unsupported images | Candidate review checks platform and scan output before a workload change. | A clean candidate report is insufficient until the deployed image is identified again. |

## Making a change reversible

I scope a change to one workload, identify its current image and storage, preserve recovery material, then check the proposed build. After rollout I check readiness and an application-level operation before accepting the result. The next complete inventory establishes the observed vulnerability delta. If validation fails, I stop and assess rollback against data compatibility. Reverting source code cannot reverse a database migration.

## Manual GitOps delivery with Argo CD

I tested a narrow ownership boundary on the ARM64 cluster. Ansible installs the controller and creates an isolated consumer. Argo CD manages one ConfigMap mounted read-only by that consumer. The test exercises delivery without handing the controller access to application deployments, persistent storage or networking.

```mermaid
flowchart LR
  Git[Signed change] --> CI[Hosted validation]
  CI --> Review[Operator checks exact revision]
  Review --> Pin[Pin approved commit]
  Pin --> Compare[Argo CD compares desired and live state]
  Compare --> Sync[Manual sync]
  Sync --> Config[Isolated ConfigMap]
  Config --> Pod[Read-only volume]
```

| Test | Observed result |
|---|---|
| Change live configuration outside Git | Argo CD reported OutOfSync while health stayed Healthy. Manual sync restored the declared value. |
| Submit a revision with failed CI | The promotion command refused it and the deployment branch remained unchanged. This is a workstation control. The private repository plan cannot enforce a branch rule against direct writes. |
| Deliver and revert a signed change | Each revision passed CI before manual sync. A new revert commit restored the original value without rewriting history. |

The controller fetches Git using a dedicated read-only identity. Hosted runners have no cluster credentials. Prometheus monitors three Argo CD scrape targets and Grafana shows reconciliation state. Automated synchronization, pruning and self-healing remain disabled. The pilot covers configuration delivery only. Existing application releases remain under their original management.

One practical lesson was the delay between Kubernetes accepting the change and the file changing inside the projected volume. I verified the mounted value after both delivery and rollback. A successful sync alone would have missed that interval.
