---
name: gather-project-context
description: Gathers contextual information about a project including documentation, architecture design, codebase structure, and component dependencies. Use when needing to understand the technical context of a system before performing analysis, design, or review tasks.
metadata:
  author: Declan Bright
  version: "1.0"
---

# Gather Project Context Skill

Collects and summarises technical context for a named project from documentation, architecture models, codebase, and dependency sources.

## When to Use

- Before performing architecture design, threat modelling, or code review tasks
- When needing a structured overview of a project's components, decisions, and dependencies

## Inputs

- `{PROJECT-NAME}` — the project to gather context for

## Output

**Path Variables:** See [Variables](../../config/variables.md) for variable definitions.

`{PROJECTS-PATH}/context/{PROJECT-NAME}-context-summary.md`


## Full Instructions

See [gather-project-context.instructions.md](gather-project-context.instructions.md) for sources to consult (documentation, architecture models, codebase, dependencies) and the required output structure.
