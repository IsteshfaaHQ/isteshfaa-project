---
direction_id: WD-2026-11-28-PUBLISHED-BASELINE-CONTINUATION
title: Continue scoped work from the published baseline
logical_owner: ISTESHFAA_PROJECT_CONTROL
physical_owner: isteshfaa-project
authority_type: EXPLICIT_CURRENT_USER_WORK_DIRECTION
status: ACTIVE_FOR_STATED_SCOPE
effective_date: "2026-11-28"
source:
  type: CURRENT_PROJECT_OWNER_INSTRUCTION
  summary: Use the published current material to continue business analysis and the existing CLI work; a reported local copy is not a prerequisite.
recorded_by:
  role: CONSTRUCTION_AGENT
  identity: unresolved
approval_scope: CURRENT_WORK_AUTHORIZATION_ONLY
---

# Continue scoped work from the published baseline

## Current direction

The project owner confirmed that a local copy exists and directed the work to proceed using the material already published in the organization. The owner requested continuation of business analysis and existing CLI work, with practical, reviewable steps.

This record durably captures that current instruction. Its authority comes from the explicit current user direction, not from the agent, an issue status, a merge, or an inferred historical decision.

## Authorized scope

1. Prepare, analyze, review, and iterate draft business-analysis artifacts in the existing private documentation repository, using its published approved product sources.
2. Identify source evidence, proposed interpretations, assumptions, unanswered questions, and matters requiring later product review.
3. Specify, implement, and behaviorally test the existing CLI task tracked by [CLI issue #3](https://github.com/IsteshfaaHQ/isteshfaa-cli/issues/3), preserving the task's existing scope boundary and quality checks.
4. Maintain the linked issues and the organization Project as operational work views.
5. Keep the unrecovered project-control history as an explicit historical gap that is **nonblocking for this authorized scope**.

The current work may begin under this direction. It is not conditional on receiving the local checkout, recovering historical revisions, or obtaining another generic permission to prepare the authorized drafts and tooling change.

## Published inputs at the start of this work

| Repository | Reviewed published revision |
|---|---|
| `isteshfaa-project` | `c0c5b694b31ed3a2edcf931e9713e14a29853a3c` |
| `isteshfaa-docs` | `8c1b1c95a70dab7e8125d4f0df95ead614b81aa6` |
| `isteshfaa-cli` | `6bd998076b65d938564e8f4bbdc7d21b5cf14f2b` |

These identify the published working inputs. They do not change the methodology version selected by the Project Manifest or lifecycle profile. Subsequent task commits should preserve traceability to their reviewed inputs.

The [verified recovery reference](../recovery/PRE_FOUNDATION_BASELINE.md#verification-2026-11-28) remains available. Recovery snapshots are historical evidence and are not substituted for the current published working baseline.

## Knowledge and implementation boundaries

- Existing approved product strategy remains authoritative within its recorded scope.
- New business-analysis content is marked `DRAFT` or `PROVISIONAL`. Its preparation and review do not automatically approve its conclusions or establish a requirements baseline.
- Product details and their analysis stay in the private documentation repository. This public record contains only coordination and authorization metadata.
- The CLI task is maintenance of existing tooling within its issue's defined acceptance criteria. It does not authorize unrelated scaffold expansion, new product implementation, or a release commitment.
- Normal review and required repository checks apply to the resulting changes.

## Historical gap and formal lifecycle record

[OPS-01](https://github.com/IsteshfaaHQ/isteshfaa-project/issues/1) retains the discrepancy between the visible project-control history and later references to that history. The reported local copy has not been inspected. Its contents are not presumed, reconstructed, or silently imported.

The gap remains visible but does not block the work authorized above. If the local history is supplied later, it can be compared with the published records as a separate reconciliation task.

The current direction does not assert that missing historical transitions occurred. It does not declare formal phase readiness, alter gate results, select a new methodology version, assign unresolved authority identities, or elevate product approval statuses.

Project State revision 5 records this current work authorization separately from the retained formal lifecycle fields. It is a new present-day record, not a reconstruction of an older missing revision.

## Reviewable outcomes

The immediate outcomes are a traceable draft analysis for owner review and a focused, tested CLI change. Questions that affect new product policy remain explicit in the draft, while the authorized analysis and tooling work continue.

This direction updates the immediate work instruction recorded in [CS-2026-11-28-RESUME](../changesets/CS-2026-11-28-RESUME.md) and OPS-01. It does not discard their factual recovery verification or historical observations.
