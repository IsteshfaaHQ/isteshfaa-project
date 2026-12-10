---
decision_id: RA-2026-12-10-OWNER-AUTHORITY-ROLES
title: Project owner assumes PROJECT_AUTHORITY and PRODUCT_AUTHORITY roles
logical_owner: ISTESHFAA_PROJECT_CONTROL
physical_owner: isteshfaa-project
authority_type: EXPLICIT_CURRENT_USER_ROLE_ASSIGNMENT
status: RECORDED
effective_date: "2026-12-10"
source:
  type: CURRENT_PROJECT_OWNER_INSTRUCTION
  summary: The project owner explicitly instructed that they be recorded as holding the PRODUCT_AUTHORITY role, together with project-level authority, for approving the 2026-12-10 analysis work.
assigned_roles:
  - role: PROJECT_AUTHORITY
    identity: "GitHub @abdo-taher (project owner)"
  - role: PRODUCT_AUTHORITY
    identity: "GitHub @abdo-taher (project owner)"
unassigned_roles:
  - METHODOLOGY_AUTHORITY
  - TECHNICAL_AUTHORITY
  - KNOWLEDGE_MAINTAINER
  - PROJECT_STATE_MAINTAINER
recorded_by:
  role: CONSTRUCTION_AGENT
  identity: not authoritative
---

# Project owner assumes PROJECT_AUTHORITY and PRODUCT_AUTHORITY

## Decision

The project owner explicitly instructed the construction agent, in the working session of 2026-12-10, to record them as **PRODUCT_AUTHORITY**. The same instruction covered project-level approval, so the owner is also recorded as **PROJECT_AUTHORITY**. The owner's identity is recorded as their GitHub account, `@abdo-taher`, which merges organization pull requests.

The [Governance Model](../foundation/GOVERNANCE_MODEL.md) allows one human to hold several roles "only through explicit assignment". This record is that explicit assignment. Holding both roles does not merge their scopes. Each approval must still name the role under which it is given.

## What this record does and does not do

- It **resolves** the open decision "Assign concrete human identities to approved authority roles", but only for PROJECT_AUTHORITY and PRODUCT_AUTHORITY.
- The other roles stay `unresolved`: METHODOLOGY_AUTHORITY, TECHNICAL_AUTHORITY, KNOWLEDGE_MAINTAINER and PROJECT_STATE_MAINTAINER.
- It **does not**:
  - approve the Project Manifest or the Lifecycle Profile;
  - pass any P0 gate;
  - re-pin the methodology contract;
  - request or approve the Foundation-to-Product-Discovery transition.

  Each of those still needs its own explicit decision.
- Earlier approvals with an `unresolved` identity keep their recorded wording. This record does not reattribute them.
- The product-knowledge approval given under this role on 2026-12-10 is recorded in `isteshfaa-docs`, which is the canonical home for product knowledge.

## Project State effect

Project State revision 7 adds an `authority_assignments` block and narrows the corresponding open decision. The lifecycle phase, stage, gates, blockers and work authorization are unchanged.
