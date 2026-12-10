---
decision_id: PD-2026-12-10-GATES-TRANSITIONS-AND-A1-IMPLEMENTATION
title: Technical authority, P0 gate closure, lifecycle transitions and A1 implementation authorization
logical_owner: ISTESHFAA_PROJECT_CONTROL
physical_owner: isteshfaa-project
authority_type: EXPLICIT_CURRENT_USER_DECISION
status: RECORDED
effective_date: "2026-12-10"
source:
  type: CURRENT_PROJECT_OWNER_INSTRUCTION
  summary: >-
    On 2026-12-10 the owner answered "Yes, I approve" to three requests:
    authorize implementation, approve the stage transition, and assign TECHNICAL_AUTHORITY.
    The owner then chose themselves as TECHNICAL_AUTHORITY, chose the Laravel + Flutter stack,
    and chose one repository per layer.
decided_by:
  - role: PROJECT_AUTHORITY
    identity: "GitHub @abdo-taher (project owner)"
  - role: TECHNICAL_AUTHORITY
    identity: "GitHub @abdo-taher (project owner)"
recorded_by:
  role: CONSTRUCTION_AGENT
  identity: not authoritative
---

# Technical authority, gate closure, transitions and A1 implementation

## 1. Role assignment

The owner, GitHub `@abdo-taher`, now also holds **TECHNICAL_AUTHORITY**. This adds to the PROJECT_AUTHORITY and PRODUCT_AUTHORITY roles recorded in [RA-2026-12-10](RA-2026-12-10-OWNER-AUTHORITY-ROLES.md). The scopes of these roles remain separate.

These roles remain `unresolved`:

- METHODOLOGY_AUTHORITY
- KNOWLEDGE_MAINTAINER
- PROJECT_STATE_MAINTAINER

## 2. P0 gates

These five gates were previously blocked. They now pass on the evidence below.

| Gate | Evidence |
|---|---|
| P0-G05 manifest approved | The owner, as PROJECT_AUTHORITY, approves `project/manifest.yaml`. It is updated with the methodology re-pin and the new repositories. |
| P0-G06 methodology contract approved | Re-pinned to `lifecycle-contract.yaml` v0.2.0 at isteshfaa-cli `ba61ea36056415c837969f6ad07b1089972d11ea`. Its `approved_by` records METHODOLOGY_AUTHORITY, HUMAN_APPROVED, 2026-08-28. The identity was recorded at the time as unresolved; this record does not reattribute it. |
| P0-G07 normative guidance approved | `normative-guidance.md` v0.2.0 is `HUMAN_APPROVED` by METHODOLOGY_AUTHORITY, at the same revision. |
| P0-G08 lifecycle profile approved | The owner, as PROJECT_AUTHORITY, approves `project/lifecycle-profile.yaml`. It is updated to contract v0.2.0 and enables both defined transitions. |
| P0-G15 transition approved | This record. |

The methodology pin drift recorded on 2026-12-09 (v0.1.0-p0 pinned while v0.2.0 was approved) is resolved by this re-pin.

## 3. Transitions approved

| Transition | Gates | Evidence |
|---|---|---|
| foundation → product-discovery | P0-G01 to P0-G15 | `project/state.yaml` (G01–G04 and G09–G14 already passed) and §2 above |
| product-discovery → product-definition, initial stage business-analysis | PD-G01 to PD-G11 | See the breakdown below. |

The PD gate evidence, all in isteshfaa-docs:

| Gate | Evidence |
|---|---|
| PD-G01 to PD-G05 | Vision, principles, scope, landscape and prioritization: PSV, PSP, PSS, PSBL and PSPR-001 are approved |
| PD-G06 | Roadmap: PSDP-001 is approved |
| PD-G07 | Target stage: A1 is `PRODUCT_AUTHORITY_APPROVED` |
| PD-G08 | Unresolved questions are classified in `CLOSURE_DECISION_LOG_2026-12-10.md`, its A1 addendum and the refinement log |
| PD-G09 | Deferrals and open gates are preserved in the configuration register and the pre-launch list |
| PD-G10 | No blocking authority conflict: OPS-01 is nonblocking historical reconciliation |
| PD-G11 | This record |

**Resulting position:** phase `product-definition`, stage `requirements-definition`.

Business analysis and A1 requirements are recorded in isteshfaa-docs. The requirements are specified and still DRAFT. They are baselined when this record merges.

## 4. Governed exception: A1 implementation

Methodology v0.2.0 defines **no transitions after product-definition**. The phases it does not reach are solution-definition, delivery, validation-and-release and operate-and-evolve.

PROJECT_AUTHORITY therefore authorizes A1 implementation as an **explicit governed exception**, rather than as a phase transition. The exception is recorded in [WD-2026-12-10-A1-IMPLEMENTATION](WD-2026-12-10-A1-IMPLEMENTATION.md).

The formal phase stays `product-definition` until METHODOLOGY_AUTHORITY defines later transitions. That is follow-up item METH-01.

## 5. Technical decisions (TECHNICAL_AUTHORITY)

- **ADR-0002 is accepted.** The style is AS-1, a modular monolith, with an AS-4 path to integrations.
- **The stack for A1 is:**
  - **Backend:** Laravel (PHP) modular monolith on PostgreSQL. It serves the API and the provider and platform web operations.
  - **Person mobile app:** Flutter.
  - **Web (clinic and platform operations):** a separate SPA in `isteshfaa-web`, which calls the Laravel API. The owner asked for "the best technology that fits the backend, as an SPA". On that delegation the choice is:
    - Vue 3 with TypeScript, built with Vite;
    - Quasar for the UI, because it has built-in RTL and Arabic support;
    - Pinia for state, Vue Router for routing and vue-i18n for translation, with Arabic as the default language;
    - Vitest for tests;
    - authentication with Laravel Sanctum.

    Inertia was considered and set aside, because it would require the web UI to live inside the backend repository.
- **Repositories (one per layer, private, in IsteshfaaHQ):**
  - `isteshfaa-backend`
  - `isteshfaa-mobile`
  - `isteshfaa-web`
- **ADR-0003 to ADR-0008 are accepted as the design baseline for increment 0 onwards.** Their open questions stay open. They are resolved in implementation ADRs inside the code repositories.

## 6. Not changed

- Legal and clinical confirmations are still required before real-world launch. The configuration register keeps them as protective defaults.
- No production deployment and no real patient data. Work happens on branches with draft PRs; merging is an owner act.
