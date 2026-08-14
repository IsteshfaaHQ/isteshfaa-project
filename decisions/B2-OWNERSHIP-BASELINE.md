---
decision_family: B2
title: Repository & Foundation Ownership Model
source_classification: HISTORICAL_MIGRATION_EVIDENCE
source_path: workspace/FOUNDATION_DECISIONS_PENDING.md
source_sha256: 8057732316a707cd3950bd8abaaba38d0c243c1ef5a96de5c0f928969d7eea90
migration_status: HUMAN_FIDELITY_APPROVED_CANONICAL
authority_type: AUTHORITATIVE_DECISION
approval_status: HUMAN_APPROVED
baseline_status: HUMAN-APPROVED CONCEPTUAL BASELINE
approval_authority_role: PROJECT_AUTHORITY
approval_authority_identity: unresolved
approval_date: 2026-08-14
approval_source: PROJECT_AUTHORITY_ACCELERATED_P0_AUTHORIZATION
---

# B2 — Repository & Foundation Ownership Model

The following decision rows were migrated verbatim from the verified temporary migration source and are the canonical authority for the B2 family after human fidelity approval. No wording was reconstructed, improved, merged, renamed, or redesigned.

| Decision | Human-approved conceptual decision |
|---|---|
| `B2-D01` | Adopt a thin `isteshfaa-project` control repository as future cross-repository owner. |
| `B2-D02` | Keep the workspace root as a non-Git checkout container. |
| `B2-D03` | Keep `isteshfaa-docs` as sole owner of Isteshfaa product/business knowledge. |
| `B2-D04` | Keep `isteshfaa-cli` as reusable implementation and automation, not methodology authority, project data or healthcare truth. |
| `B2-D05` | Place canonical Project State in project control with derived/mirrored views elsewhere. |
| `B2-D06 — AMENDED` | Establish Product Engineering Methodology as a logically independent reusable conceptual operating model. Isteshfaa adopts a selected methodology version/profile; CLI implements and automates it; Project State records current position. |
| `B2-D07` | Permit initial physical co-location of methodology resources with CLI only if identity, version, ownership and extraction boundaries remain distinct. |
| `B2-D08` | Keep one Isteshfaa `MASTER_CONSTITUTION` in project control. |
| `B2-D09` | Place project governance in control, methodology principles with methodology and repository policies with their repositories. |
| `B2-D10` | Adopt one portable Project Manifest as project-composition and methodology-adoption authority. |
| `B2-D11` | Treat repository registry data as part of or derived from the Project Manifest. |
| `B2-D12` | Use logical repository IDs, remotes and relative checkout conventions. |
| `B2-D13` | Separate methodology, tool, project, repository, local, environment and secret configuration. |
| `B2-D14` | Keep secrets exclusively outside versioned repositories. |
| `B2-D15` | Scope agent instructions by project, repository, methodology area and directory. |
| `B2-D16` | Separate template engine ownership from methodology template/content ownership. |
| `B2-D17` | Keep MCP a thin interface over shared CLI application services. |
| `B2-D18` | Use one organization-level GitHub Project while retaining repository-scoped Issues and PRs. |
| `B2-D19` | Coordinate multi-repository changes through one project-owned change set and final compatibility/state update. |
| `B2-D20` | Distinguish project, methodology, profile, CLI, schema, template and docs compatibility identities from Git SHAs. |
| `B2-D21` | Support exact revision locking for baselines and compatible references for development. |
| `B2-D22` | Keep decisions with their logical scope and maintain a derived project-wide Decision Log. |
| `B2-D23` | Limit pre-discovery Foundation work to P0 and defer advanced automation. |
| `B2-D24` | Do not create a separate methodology repository until independent release, ownership or distribution needs are demonstrated. |
| `B2-D25` | Require CLI versions to declare supported methodology versions; incompatibility is explicit rather than silently reinterpreted. |
| `B2-D26` | Require the Project Manifest to select methodology and CLI identities independently. |

No separate deferred-item register exists in the temporary migration source. Deferrals expressed in the approved wording remain in force; no deferred content was reconstructed.
