---
document_id: ISTESHFAA-P0-DISCOVERY-CAPTURE-POLICY
authority_type: AUTHORITATIVE_POLICY_CANDIDATE
approval_status: PENDING_HUMAN_REVIEW
approval_authority_role: PROJECT_AUTHORITY
approval_authority_identity: unresolved
---

# P0 Discovery Capture Policy

## Purpose and activation

This candidate policy defines the minimum provenance and maturity controls required to capture Product Discovery knowledge safely before the full Knowledge Model and Document Taxonomy are approved. It does not start Product Discovery. It becomes effective only after human approval and an approved Project State transition.

## Capture rules

1. New discovery content begins as `DRAFT`, `DISCOVERED`, or `PROVISIONAL` and cannot silently become `APPROVED` or `BASELINED`.
2. Agents may capture and structure evidence but may not invent requirements, stakeholder positions, healthcare rules, approvals, or authority identities.
3. Every captured item must identify its source or explicitly state that its source is unresolved.
4. Contradictions, uncertainty, and missing authority must remain explicit.
5. `MASTER_CONTEXT.md` remains provisional recovery context. It must not be silently elevated, rewritten as the canonical knowledge baseline, or treated as approved product truth.
6. Existing documentation taxonomy and scaffolds remain preserved during P0. This policy does not decide the future Document Taxonomy.
7. B1 does not decide whether BRD, SRS, User Stories, Use Cases, BPMN, API specifications, or similar artifacts are canonical authored knowledge, structured collections, partially generated outputs, or derived presentations.
8. Only artifacts explicitly designated `GENERATED` or `DERIVED` inherit authority from canonical inputs.

## Minimum capture metadata

Until a later Knowledge Model supersedes this minimum, a discovery item should record:

- stable provisional identifier;
- title and artifact/concept type;
- maturity/status;
- provenance and source references;
- capture date;
- author or agent role;
- relevant repository/path;
- open questions, contradictions, and confidence where applicable;
- approval status and authority role, with concrete identity `unresolved` unless explicitly assigned.

## Ownership boundary

Isteshfaa-specific product, business, and domain knowledge belongs in `isteshfaa-docs`. Project State, project governance, and project-scoped decisions belong in `isteshfaa-project`. Reusable implementation and automation belong in `isteshfaa-cli`. This policy does not authorize mutation of either existing repository during Waves 1–4.

## Prohibited elevation

File existence, structural placement, agent output, Git history, issue status, or generated presentation alone does not prove approval or canonical authority. Elevation of maturity requires an explicit human approval record under the applicable governance scope.
