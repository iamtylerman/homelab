# How much of the reduction came from retiring workloads?

[the-eye workflow](../the-eye.md)

I compared complete image inventories from **26 and 29 December 2026**. A simple subtraction would have hidden a large change in what the cluster ran. Four image identities had left the inventory.

## Reconciliation

| Observation | Occurrences |
|---|---:|
| Baseline | 3,303 |
| Baseline occurrences absent at comparison | 2,087 |
| Of those, associated with retired image identities | 1,157 |
| Of those, absent on retained identities | 930 |
| Newly observed occurrences | 3 |
| Comparison total | 1,219 |

The two middle categories partition the 2,087 absent rows. The inventory balances as **3,303 − 2,087 + 3 = 1,219**. The absent share of the baseline is **63.18%**. The net change is 2,084 fewer occurrences.

More than half of the absent rows came from retirement. Calling the full reduction a patching result would have overstated the work. Even the 930 absent rows on retained identities require supporting deployment and package evidence before I attribute them to a specific fix.

## Matching method

1. Group comparable images by logical repository identity. Review additions, removals and repository renames before accepting the comparison.
2. Match the result type, package and advisory within that identity, preserving repeated occurrences. A new image digest or package version alone does not resolve a finding.
3. Carry severity reclassifications forward. Count a finding moved between severity levels once.
4. Compare both directions so newly observed findings remain visible. Keep candidate build estimates separate from deployed evidence.

As a second check, **345 distinct CVE identifiers** present at baseline were absent from the comparison inventory. One CVE can occur in multiple images and packages. The distinct count cannot be added to the occurrence count.

## Decision

I report exposure removed through retirement separately from changes on retained workloads. For a patch claim I want a reviewed candidate, evidence of the deployed image and a complete follow-up scan. Historical snapshots support that review without publishing raw package lists.
