---
document_id: ISTESHFAA-P0-GOVERNANCE-MODEL
logical_owner: ISTESHFAA_PROJECT_GOVERNANCE
physical_owner: isteshfaa-project
authority_type: AUTHORITATIVE_POLICY
approval_status: HUMAN_APPROVED
approval_authority_role: PROJECT_AUTHORITY
approval_authority_identity: unresolved
approval_date: 2026-08-14
approval_source: PROJECT_AUTHORITY_ACCELERATED_P0_AUTHORIZATION
---

# P0 Governance Model

## Purpose

This policy defines only the minimum roles and approval boundaries needed to control P0 Foundation construction and the future transition into Product Discovery. Concrete human identities are unresolved unless separately and explicitly assigned.

## Roles

| Role | P0 responsibility | Concrete identity |
|---|---|---|
| `PROJECT_AUTHORITY` | Approves project-level policy, P0 gates, risk acceptance, and lifecycle transitions | `unresolved` |
| `METHODOLOGY_AUTHORITY` | Approves normative reusable methodology policy and methodology contracts | `unresolved` |
| `PRODUCT_AUTHORITY` | Approves Isteshfaa product/business/domain knowledge within delegated scope | `unresolved` |
| `TECHNICAL_AUTHORITY` | Approves architecture and technical decisions within delegated scope | `unresolved` |
| `KNOWLEDGE_MAINTAINER` | Maintains approved knowledge without independently granting approval | `unresolved` |
| `PROJECT_STATE_MAINTAINER` | Applies explicitly approved state changes without defining lifecycle rules | `unresolved` |
| `CONSTRUCTION_AGENT` | Drafts, validates, and reports within explicit authorization | non-human role; session identity not authoritative |

A human may hold more than one role only through explicit assignment. Role combination does not merge scopes or permit an approval to be inferred; concrete role-holder identities remain unresolved in P0.

## Approval invariants

- Agents may draft authoritative candidates but cannot approve them, elevate maturity, resolve authority conflicts, or transition Project State autonomously.
- Approval must be explicit, attributable to an approved role, and recorded durably.
- An unresolved concrete identity must remain marked `unresolved`; no identity may be inferred.
- Project State records approval references but does not define approval policy.
- GitHub Issues, Projects, and pull requests are operational views unless a later approved model delegates a narrow system-of-record role.
- A GitHub Issue is not automatically an authoritative change request.

## Policy precedence and decision ownership

- The Master Constitution is the highest project-level policy. Scoped governance, domain, methodology, and repository policies operate beneath it within their approved boundaries.
- Project-level authority, ownership, recovery, and lifecycle-adoption decisions belong in `isteshfaa-project`.
- Isteshfaa product, business, and domain decisions belong with their canonical knowledge scope in `isteshfaa-docs`.
- Reusable methodology decisions belong to Product Engineering Methodology even when methodology resources are co-located in `isteshfaa-cli`.
- Architecture and technical decisions belong to their technical scope; ADRs are not a universal decision type.

## Approval status semantics

- `PENDING_HUMAN_REVIEW`: content exists but has not received the required human approval.
- `HUMAN_APPROVED`: the applicable human authority explicitly approved the artifact within its scope.
- `HUMAN_FIDELITY_APPROVED_CANONICAL`: an approved migrated decision record passed exact source-fidelity verification and is the canonical authority for its decision family.
- Approval status does not assign a concrete human identity; unresolved identities remain `unresolved`.

## P0 transition control

Product Discovery remains `NOT_STARTED` until all required P0 gates pass and `PROJECT_AUTHORITY` explicitly approves the transition. The unresolved single-device recovery risk must remain open in Project State until an off-machine backup is verified or `PROJECT_AUTHORITY` explicitly accepts the residual risk.

## Status

This document is human-approved for P0. It does not assign concrete authority identities and remains subordinate to the Master Constitution.
