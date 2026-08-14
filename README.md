# Isteshfaa Project Control Plane

`isteshfaa-project` is the thin, cross-repository Project Control Plane for Isteshfaa. It owns project composition, approved project-level governance, authoritative Project State, project lifecycle adoption/profile, and project-scoped decision records.

Repository boundaries:

- `isteshfaa-project`: project control, state, governance, coordination, and project-scoped decisions.
- `isteshfaa-docs`: canonical Isteshfaa product, business, and domain knowledge.
- `isteshfaa-cli`: reusable Product Engineering implementation, automation, validation, and interfaces.
- Product Engineering Methodology: a logically independent reusable operating model, even if some methodology resources are initially co-located with the CLI.

The workspace root remains a non-Git checkout container. This repository has no remote during P0 construction.

## P0 status

The repository is being constructed as the minimum P0 Foundation. Product Discovery is **NOT STARTED**. The authoritative machine-readable current position will be recorded in `project/state.yaml`; this README is only an orientation view.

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

