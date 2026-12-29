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
