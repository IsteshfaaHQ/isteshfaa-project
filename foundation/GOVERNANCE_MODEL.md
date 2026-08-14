---
document_id: ISTESHFAA-P0-GOVERNANCE-MODEL
authority_type: AUTHORITATIVE_POLICY_CANDIDATE
approval_status: PENDING_HUMAN_REVIEW
approval_authority_role: PROJECT_AUTHORITY
approval_authority_identity: unresolved
---

# P0 Governance Model

## Purpose

This candidate policy defines only the minimum roles and approval boundaries needed to control P0 Foundation construction and the future transition into Product Discovery. Concrete human identities are unresolved unless separately and explicitly assigned.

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

## Approval invariants

- Agents may draft authoritative candidates but cannot approve them, elevate maturity, resolve authority conflicts, or transition Project State autonomously.
- Approval must be explicit, attributable to an approved role, and recorded durably.
- An unresolved concrete identity must remain marked `unresolved`; no identity may be inferred.
- Project State records approval references but does not define approval policy.
- GitHub Issues, Projects, and pull requests are operational views unless a later approved model delegates a narrow system-of-record role.
- A GitHub Issue is not automatically an authoritative change request.

## P0 transition control

Product Discovery remains `NOT_STARTED` until all required P0 gates pass and `PROJECT_AUTHORITY` explicitly approves the transition. The unresolved single-device recovery risk must remain open in Project State until an off-machine backup is verified or `PROJECT_AUTHORITY` explicitly accepts the residual risk.

## Status

This document is pending human review. It does not assign concrete authority identities and does not supersede the approved B1/B2/B3 conceptual decision records.
