---
name: architecture-decision-record
description: Creates, reviews, and supersedes standalone Architecture Decision Records (ADRs), or records decisions for the software architecture design workflow.
metadata:
  author: Declan Bright
  version: "1.0"
---

# Architecture Decision Record Skill

Creates and maintains standalone Architecture Decision Records for significant architectural decisions.

## When to Use

- Recording a decision without running the full software architecture design workflow
- Reviewing a proposed ADR
- Superseding an accepted ADR when a decision changes
- Recording an iteration decision when `DECISION-RECORD-MODE` is `separate-adr`

## Full Instructions

See [architecture-decision-record.instructions.md](architecture-decision-record.instructions.md) for the workflow, lifecycle, output location, and quality checklist.

Use [templates/architecture-decision-record-template.md](templates/architecture-decision-record-template.md) for new ADRs unless an existing project ADR convention should be followed.
