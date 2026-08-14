# Isteshfaa Project Control Plane — Agent Instructions

## Scope

This repository is the thin Project Control Plane. It does not own Isteshfaa product/business/domain knowledge and does not own reusable CLI implementation. Product Engineering Methodology is logically independent from CLI implementation even when methodology resources are physically co-located with the CLI.

## Required read order

Before project-control work, read:

1. `project/state.yaml`
2. `project/manifest.yaml`
3. the applicable record in `decisions/` when the task reaches that decision boundary
4. the applicable policy in `foundation/` when the task requires that policy
5. `recovery/PRE_FOUNDATION_BASELINE.md` when work could affect preserved CLI/docs state

Then read the applicable repository-local instructions at `../isteshfaa-cli/AGENTS.md` or `../isteshfaa-docs/AGENTS.md` before changing that repository.

Do not load the full current-state audit, the complete B0 recovery package, every decision record, or entire CLI/docs trees by default. Treat them as historical or scoped evidence and read them only when the active task requires them.

## Authority and approval

- Refer to human authority by approved role. Concrete identities remain `unresolved` until explicitly assigned.
- Agents may draft, analyze, validate, and report. Agents may not infer human approval, elevate maturity, or transition Project State autonomously.
- `PROJECT_STATE` records the current position. It does not define lifecycle rules.
- Only explicit `GENERATED` or `DERIVED` artifacts inherit authority from canonical inputs.

## Repository boundaries

- Keep Isteshfaa-specific product and business knowledge in `isteshfaa-docs`.
- Keep reusable automation and interfaces in `isteshfaa-cli`.
- Keep project composition, Project State, project governance, lifecycle-profile selection, and project-scoped decisions here.
- Do not initialize Git in the workspace root.

## Recovery and safety

- Do not mutate the preserved pre-Foundation state of `isteshfaa-cli` or `isteshfaa-docs` until the recovery gate in Project State is resolved or explicitly risk-accepted by `PROJECT_AUTHORITY`.
- Never delete, clean, reset, overwrite, mass-format, move, or reinterpret recovery evidence without explicit authorization.
- Stop on authority conflict, ambiguous decision migration, invalid state, or unexpected cross-repository mutation.

## Tooling

At the start of a shell-working session, distinguish `RTK_INSTALLED`, `RTK_COMMAND_EXECUTION_WORKING`, and `RTK_METRICS_WORKING`; a metrics failure does not prove command compression is unavailable. Prefer targeted reads and RTK for supported high-volume inspection when compression retains required evidence. Fall back immediately to raw commands when exact output is required or compression is incomplete or ambiguous. Correctness, reproducibility, and evidence always override token savings.
