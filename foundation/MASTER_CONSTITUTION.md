---
document_id: ISTESHFAA-MASTER-CONSTITUTION
logical_owner: ISTESHFAA_PROJECT_GOVERNANCE
physical_owner: isteshfaa-project
authority_type: AUTHORITATIVE_POLICY
approval_status: HUMAN_APPROVED
approval_authority_role: PROJECT_AUTHORITY
approval_authority_identity: unresolved
approval_date: 2026-08-14
approval_source: PROJECT_AUTHORITY_ACCELERATED_P0_AUTHORIZATION
---

# Isteshfaa Master Constitution

## Purpose and status

This document is the highest project-level policy for durable, non-negotiable principles, authority boundaries, governance invariants, and foundational constraints. It is authoritative through explicit human approval by the `PROJECT_AUTHORITY` role.

It must not contain detailed business requirements, operational state, task tracking, complete architecture inventories, or implementation details. More specific approved governance and domain policies operate beneath it within their defined scopes.

## Constitutional principles

1. Isteshfaa-specific product, business, and domain knowledge belongs in `isteshfaa-docs`.
2. Every authoritative knowledge concept must have one canonical home and a stable identity.
3. Authority is contextual by domain, scope, maturity, environment, and time.
4. Draft, recovered, and provisional content cannot override approved or baselined content.
5. `PROJECT_STATE` is the authoritative versioned record of the project's current lifecycle position; it does not define lifecycle rules.
6. The approved Product Engineering Lifecycle defines the allowed operating model: phases, stages, prerequisites, deliverables, gates, criteria, and transitions.
7. Product Engineering Methodology is logically independent from CLI implementation. Physical co-location does not transfer conceptual authority.
8. Implementation evidence describes actual behavior; approved specifications describe intended behavior. Mismatch must be explicit drift, risk, decision, or change request.
9. Chat, agent memory, uploads, and sessions are working context and cannot be the sole canonical source.
10. Agents and automation may propose, validate, derive, and synchronize, but may not infer approval or resolve authority conflicts silently.
11. Only artifacts explicitly designated `GENERATED` or `DERIVED` inherit authority from their canonical inputs.
12. Audit and recovery artifacts carry temporal evidentiary authority, not product or policy authority.
13. Secrets must remain outside versioned repositories.
14. Product Discovery may begin only after required gates pass and a human `PROJECT_AUTHORITY` approves the transition.
15. Authority conflicts, contradictory evidence, and specification/implementation drift must remain explicit; they may not be resolved silently.
16. Recovery and audit evidence must be preserved until an explicitly authorized retention or retirement decision permits otherwise.

## Change control

Changes to approved constitutional policy require an explicit, reviewable human decision. Scoped policies operate beneath this Constitution and may not override it.
