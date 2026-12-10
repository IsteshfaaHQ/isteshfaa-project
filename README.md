# Isteshfaa Project Control Plane

`isteshfaa-project` is the thin, cross-repository Project Control Plane for Isteshfaa. It owns project composition, approved project-level governance, authoritative Project State, project lifecycle adoption/profile, and project-scoped decision records.

Repository boundaries:

- `isteshfaa-project`: project control, state, governance, coordination, and project-scoped decisions.
- `isteshfaa-docs`: canonical Isteshfaa product, business, and domain knowledge.
- `isteshfaa-cli`: reusable Product Engineering implementation, automation, validation, and interfaces.
- Product Engineering Methodology: a logically independent reusable operating model, even if some methodology resources are initially co-located with the CLI.

The workspace root remains a non-Git checkout container. The project-control remote is [IsteshfaaHQ/isteshfaa-project](https://github.com/IsteshfaaHQ/isteshfaa-project).

## Status update 2026-12-10

P0 Foundation **passed**. Both defined transitions are approved: the project is now in `product-definition / requirements-definition`, Project State revision 8. A1 implementation is authorized as a governed exception in [WD-2026-12-10-A1-IMPLEMENTATION](decisions/WD-2026-12-10-A1-IMPLEMENTATION.md), on a Laravel + Flutter stack with one repository per layer. See [PD-2026-12-10](decisions/PD-2026-12-10-GATES-TRANSITIONS-AND-A1-IMPLEMENTATION.md).

## P0 status (historical)

The repository contains the minimum P0 Foundation artifacts. The authoritative machine-readable position is recorded in `project/state.yaml`, which currently retains `foundation / minimum-foundation` and `Product Discovery: NOT_STARTED` while later repository evidence is reconciled. This README is an orientation view and does not independently approve a lifecycle transition.

The November 28 publication, recovery verification, and remaining state-reconciliation work are recorded in [CS-2026-11-28-RESUME](changesets/CS-2026-11-28-RESUME.md).

## Current authorized work

The [current user work direction](decisions/WD-2026-11-28-FULL-SCOPE-DISCOVERY.md) authorizes full-product discovery and analysis with continuous capture in private documentation. Start with broad coverage, then deepen individual areas progressively; an initial example or delivery stage does not limit the analysis scope.

Current tooling work is an audit of actual CLI capability and a draft topic-context approach. It does not authorize new implementation. The previously authorized [CLI issue #3](https://github.com/IsteshfaaHQ/isteshfaa-cli/issues/3) is completed through [CLI PR #7](https://github.com/IsteshfaaHQ/isteshfaa-cli/pull/7); the [earlier work direction](decisions/WD-2026-11-28-PUBLISHED-BASELINE-CONTINUATION.md) remains part of the work history.

The owner reported that a local copy exists and directed the current work to proceed from published material. [OPS-01](https://github.com/IsteshfaaHQ/isteshfaa-project/issues/1) retains the historical evidence gap; it does not block this authorized scope or require the local copy before work can proceed. No further generic permission is needed to prepare the authorized drafts.

New analysis remains draft or provisional until separately approved. The formal lifecycle record, selected methodology, and existing approval records retain their current values; current work authorization is recorded separately in `project/state.yaml` revision 6.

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
