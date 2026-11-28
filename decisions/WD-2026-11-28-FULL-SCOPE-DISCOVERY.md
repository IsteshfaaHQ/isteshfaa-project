---
direction_id: WD-2026-11-28-FULL-SCOPE-DISCOVERY
title: Full-product discovery and continuous draft capture
logical_owner: ISTESHFAA_PROJECT_CONTROL
physical_owner: isteshfaa-project
authority_type: EXPLICIT_CURRENT_USER_WORK_DIRECTION
status: ACTIVE_FOR_STATED_SCOPE
effective_date: "2026-11-28"
source:
  type: CURRENT_PROJECT_OWNER_INSTRUCTION
  summary: Analyze the full intended product scope, capture the work continuously in private documentation, and assess existing tooling before proposing its topic-context approach.
recorded_by:
  role: CONSTRUCTION_AGENT
  identity: unresolved
approval_scope: CURRENT_WORK_AUTHORIZATION_ONLY
previous_direction: decisions/WD-2026-11-28-PUBLISHED-BASELINE-CONTINUATION.md
---

# Full-product discovery and continuous draft capture

## Current direction and relationship to earlier work

The project owner clarified that the next work should examine the full intended product scope and continuously capture the analysis in the private documentation repository. The analysis should establish broad coverage and then deepen individual areas progressively. An initial example, flow, or delivery stage is not the boundary of the authorized analysis.

The owner also requested an assessment of the CLI's actual capability and a draft approach for assembling topic-specific working context. The current tooling scope is audit and proposal preparation; it does not start a new implementation task.

This record captures that explicit current instruction. It replaces the narrower immediate work sequence of the [previous direction](WD-2026-11-28-PUBLISHED-BASELINE-CONTINUATION.md), while preserving that record and the evidence of work completed under it. Authority comes from the current user instruction, not an agent, issue status, or merge.

## Authorized work

1. Map the full intended product scope and its relationships using published sources. Keep analysis coverage separate from delivery prioritization so future delivery areas remain visible in discovery and analysis.
2. Progress from the broad map to detailed analysis of individual areas, shared processes, context-specific variations, handoffs, rules, information needs, and unresolved decisions. Technology and implementation choices are not the current output.
3. Continuously capture the work in the existing private documentation repository, with source references, stable identifiers, maturity, assumptions, questions, and links between related findings. New analysis remains `DRAFT` or `PROVISIONAL`; recorded owner decisions retain their actual scope.
4. Audit the existing CLI implementation against its published claims. Prepare a reviewable topic-context approach that distinguishes advisory context assembly, executed validation, and technically enforced controls. Do not claim that producing instructions or context alone enforces their use.
5. Maintain the linked issues and the organization Project as operational views of actual progress and evidence.

This authorized draft work may proceed without another generic permission request. Receiving the local checkout or recovering missing historical revisions is not a prerequisite.

## Completed earlier tooling work

The previously authorized [CLI issue #3](https://github.com/IsteshfaaHQ/isteshfaa-cli/issues/3) is closed as completed. Its change was merged in [CLI PR #7](https://github.com/IsteshfaaHQ/isteshfaa-cli/pull/7) at `11c75e45a25265295b7c51d2318f022d69aa1e82`.

That completed task remains part of the work history. It is not the active tooling task and does not extend this direction into new implementation.

## Source, knowledge, and publication boundaries

This update starts from Project main `272650462255a23691d03c2392ddf3b322209cf0`. Each analysis or capability assessment should identify the published source revisions it actually uses.

Product details, business analysis, and their decisions remain in the private documentation repository. This public record contains only work coordination and authorization metadata.

Existing approved knowledge retains its recorded authority. Broader analysis does not automatically revise approved strategy, activate a delivery stage, approve a requirements baseline, select technology, or approve the proposed context approach. Source evidence, current user input, proposed interpretations, assumptions, and unresolved questions remain distinguishable.

Repository review and applicable checks continue to apply to published changes. No new product implementation or tooling implementation is authorized by this analysis direction.

## Formal lifecycle and historical evidence

In this record, discovery and analysis describe the currently authorized work. They do not assert activation of the formal Product Discovery phase. Project State revision 6 records this work authorization separately from the retained formal lifecycle position.

The formal phase, stage, readiness gates, methodology pins, approval statuses, and unresolved authority identities retain their existing values. This record does not reconstruct an older transition or missing state revision.

[OPS-01](https://github.com/IsteshfaaHQ/isteshfaa-project/issues/1) remains a separate historical reconciliation item, nonblocking for the authorized scope. The earlier work direction, verified recovery evidence, and historical observations remain intact.

## Reviewable outcomes

The outputs are a private coverage map, progressively detailed and traceable analysis, continuously maintained decision and question records, and an evidence-based CLI capability assessment with a draft topic-context approach. Each output states what is established, proposed, or still unresolved.
