---
direction_id: WD-2026-12-10-A1-IMPLEMENTATION
title: A1 implementation work direction (governed exception)
logical_owner: ISTESHFAA_PROJECT_CONTROL
physical_owner: isteshfaa-project
authority_type: EXPLICIT_CURRENT_USER_WORK_DIRECTION
status: ACTIVE_FOR_STATED_SCOPE
effective_date: "2026-12-10"
source:
  type: CURRENT_PROJECT_OWNER_INSTRUCTION
  summary: The owner approved implementation of A1 with Laravel + Flutter, using one repository per layer.
recorded_by:
  role: CONSTRUCTION_AGENT
  identity: unresolved
previous_direction: decisions/WD-2026-11-28-FULL-SCOPE-DISCOVERY.md
decision_ref: decisions/PD-2026-12-10-GATES-TRANSITIONS-AND-A1-IMPLEMENTATION.md
---

# A1 implementation work direction

## Authorized

Implementation of the A1 Connected Clinical Core is authorized, following the isteshfaa-docs sources below.

- **Scope:** increments 0–5 of `docs/05-Architecture/A1_DELIVERY_PLAN.md`, starting with increment 0 (walking skeleton).
- **Repositories:** these new private repositories:
  - `isteshfaa-backend` (Laravel)
  - `isteshfaa-mobile` (Flutter)
  - `isteshfaa-web` (web client for clinics and platform operations)
- **Agent permissions:** agents may create these repositories, work on feature branches, run local tests, commit, push, and open draft PRs.
- **Sources:**
  - requirements: `docs/03-Requirements/`
  - configuration register
  - Solution Definition drafts: `docs/05-Architecture`, `06-Database`, `07-APIs`, `10-Security`
  - ADR-0002 to ADR-0008

## Not authorized

- Merging to `main` without the owner's instruction.
- Any deployment to staging or production.
- Use of real patient data. Use synthetic data only.
- Real payment, identity-verification or messaging vendor credentials.
- Unlocking any configuration-register safe-default flag.
- Real-world launch. Launch still requires the legal, clinical and readiness gates.

## Quality bar

Use the Definition of Ready and Definition of Done in the delivery plan.

Every change must have:
- tests;
- authorization tests for protected data;
- traceability to FR and acceptance-criterion IDs.

## Relationship to other directions

- WD-2026-11-28 (analysis) stays active for analysis work.
- This direction adds implementation scope. It does not replace that direction.
