# Software Design Process State — {PROJECT-NAME}

**Path Variables:** See [Variables](../../../config/variables.md) for variable definitions such as `{PROJECTS-PATH}`.

## Session

| Field | Value |
|-------|-------|
| **Mode** | Mode 1 / Mode 2 / Mode 3 |
| **Output Mode** | Standard / Extended |
| **Decision Record Mode** | embedded / separate-adr |
| **Started** | YYYY-MM-DD HH:MM |
| **Last Updated** | YYYY-MM-DD HH:MM |
| **Status** | In Progress / Complete |

## Current Step

**Step:** _(name of the step currently in progress or last completed)_
**Detail:** _(e.g., "Iteration 2 — Security Architecture — options drafted, pending human review")_

## Progress

| Step | Status | Started | Completed | Notes |
|------|--------|---------|-----------|-------|
| _(populated from process flow at session start)_ | | | | |

> **Status key:** ⬜ Pending · 🔄 In Progress · ✅ Complete · ⏸ Blocked
>
> Steps are derived from the workflow in `architecture-design-processflow.md` when this state file is created. Design iterations are added as the iteration plan is confirmed.

## Artefacts

| Artefact | Path |
|----------|------|
| PRD / Requirements | `{PROJECTS-PATH}/context/PRD.md` |
| Software Architecture Standards | |
| Design Document | `{PROJECTS-PATH}/architecture/{PROJECT-NAME}-software-design.md` |
| Decision Records for Iterations | N/A (embedded) / `{PROJECTS-PATH}/architecture/decisions/` (separate-adr) |

## Notes

<!-- Context needed to resume this session, e.g. outstanding questions, decisions deferred, human feedback received -->
