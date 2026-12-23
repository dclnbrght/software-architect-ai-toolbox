---
description: "Instructions for creating, reviewing, and superseding Architecture Decision Records."
---

# Create or Update an Architecture Decision Record

## Purpose

Create a concise, durable record of one significant architecture decision. This skill can be used independently of the ADD design workflow. When the design workflow uses `DECISION-RECORD-MODE = separate-adr`, use this skill to record each iteration decision.

## Inputs

- `{PROJECT-NAME}` and the active workspace
- The decision to record or review
- Relevant requirements, architecture documents, design iterations, and existing ADRs, when available
- Decision makers and reviewers, if known

Inspect project sources and existing ADRs before asking for information. Ask only about relevant information that is missing, inaccessible, or requires stakeholder clarification. State source limitations in the ADR when they affect the decision.

## Workflow

1. Read [Path and Project Variables](../../config/variables.md) and resolve `{WORKSPACE-PATH}` and `{PROJECTS-PATH}`.
2. Inspect `{PROJECTS-PATH}/architecture/decisions/` and the project's available requirements, architecture documentation, and design records. Follow an established project ADR format and numbering convention when one exists.
3. Determine whether to create a new ADR, revise a `Proposed` ADR, review a proposed ADR, or supersede an `Accepted` ADR.
4. Define the problem, decision drivers, considered options, selected outcome, and consequences. Link to existing design documentation rather than duplicating detailed option analysis.
5. Request human confirmation before marking a decision `Accepted`. Record the reviewer, date, outcome, and feedback. If the outcome requests changes or rework, keep the ADR `Proposed`, revise it, and repeat the review.
6. Save a new ADR under `{PROJECTS-PATH}/architecture/decisions/`. If no project convention exists, use `ADR-NNNN-short-title.md`, choosing the next unused number after inspecting existing ADRs. Never overwrite an existing file.
7. Link relevant ADRs from their design iterations and related records.

## ADR Lifecycle

- **Proposed:** The decision is being drafted or reviewed. Revise this ADR in place while it remains proposed.
- **Accepted:** The decision has been approved by the relevant human decision maker(s).
- **Superseded:** A later accepted ADR replaces this decision. Add a link to the successor ADR; preserve the original rationale and context.
- **Withdrawn:** The proposed decision will not be pursued. Record why it was withdrawn.

Do not rewrite an accepted ADR to reflect a new decision. Create a successor ADR, link it to the prior ADR, and update the prior ADR's status and successor reference.

## Output

Use [templates/architecture-decision-record-template.md](templates/architecture-decision-record-template.md). Include:

- A unique identifier, title, status, date, and decision makers
- Context and decision drivers
- Considered options, or links to their detailed analysis
- The selected decision and its rationale
- Positive and negative consequences, risks, and mitigations where relevant
- Human review details and links to supporting sources

In separate-ADR design mode, the ADR is the authoritative record of the selected decision, rationale, consequences, and review outcome. The design document retains the iteration's scope, options, and comparison, then links to the ADR; do not duplicate the full rationale there.

## Quality Checklist

- [ ] The ADR addresses one clear decision.
- [ ] The context and decision drivers are supported by available sources or identified assumptions.
- [ ] Considered options and the selected outcome are clear.
- [ ] Rationale explains why the selected option best addresses the decision drivers.
- [ ] Consequences, trade-offs, and material risks are documented.
- [ ] Status and human review information are accurate.
- [ ] Related requirements, design iterations, and ADRs are linked.
- [ ] Accepted decisions are superseded rather than rewritten.
