# Isteshfaa Project Control Plane

`isteshfaa-project` is the thin, cross-repository Project Control Plane for Isteshfaa. It owns project composition, approved project-level governance, authoritative Project State, project lifecycle adoption/profile, and project-scoped decision records.

Repository boundaries:

- `isteshfaa-project`: project control, state, governance, coordination, and project-scoped decisions.
- `isteshfaa-docs`: canonical Isteshfaa product, business, and domain knowledge.
- `isteshfaa-cli`: reusable Product Engineering implementation, automation, validation, and interfaces.
- Product Engineering Methodology: a logically independent reusable operating model, even if some methodology resources are initially co-located with the CLI.

The workspace root remains a non-Git checkout container. The project-control remote is [IsteshfaaHQ/isteshfaa-project](https://github.com/IsteshfaaHQ/isteshfaa-project).

## P0 status

The repository contains the minimum P0 Foundation artifacts. The authoritative machine-readable position is recorded in `project/state.yaml`, which currently retains `foundation / minimum-foundation` and `Product Discovery: NOT_STARTED` while later repository evidence is reconciled. This README is an orientation view and does not independently approve a lifecycle transition.

The November 28 publication, recovery verification, and remaining state-reconciliation work are recorded in [CS-2026-11-28-RESUME](changesets/CS-2026-11-28-RESUME.md).

## Current authorized work

The [current user work direction](decisions/WD-2026-11-28-PUBLISHED-BASELINE-CONTINUATION.md) authorizes preparation and review of private business-analysis drafts and the scoped [existing CLI task](https://github.com/IsteshfaaHQ/isteshfaa-cli/issues/3), using material already published in the organization.

The owner reported that a local copy exists and directed the current work to proceed from the published baseline. [OPS-01](https://github.com/IsteshfaaHQ/isteshfaa-project/issues/1) retains the historical evidence gap; it does not block this authorized scope or require the local copy before work can proceed.

New analysis remains draft or provisional until separately approved. The formal lifecycle record, selected methodology, and existing approval records retain their current values; current work authorization is recorded separately in `project/state.yaml`.

## Read order

1. `foundation/MASTER_CONSTITUTION.md`
2. `foundation/GOVERNANCE_MODEL.md`
3. `project/manifest.yaml`
4. `project/state.yaml`
5. `project/lifecycle-profile.yaml`
6. `decisions/`
7. `foundation/DISCOVERY_CAPTURE_POLICY.md`
8. `recovery/PRE_FOUNDATION_BASELINE.md`

Construction evidence is recorded in `construction/P0_CONSTRUCTION_RECORD.md`.
