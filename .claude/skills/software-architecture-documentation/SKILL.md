---
name: software-architecture-documentation
description: Creates, reviews, and updates audience-focused current-state software architecture documentation from verified project sources.
metadata:
  author: Declan Bright
  version: "1.0"
---

# Software Architecture Documentation Skill

Creates and maintains current-state architecture descriptions so stakeholders can understand the system's actual boundaries, structures, behavior, and operational context.

## When to Use

- Creating or updating current-state architecture documentation for an existing system
- Preparing Mermaid architecture views for particular stakeholder concerns
- Reviewing architecture documentation for accuracy, clarity, consistency, and traceability
- Updating architecture documentation to reflect verified changes to the as-built system

Do not use this skill to document a proposed target architecture, make architecture decisions, or replace the ADD design workflow. Approved designs and ADRs can be consulted as references, but document target-state elements separately and never present them as current-state facts. Record unresolved design choices as open questions for the responsible architect.

Every current-state architecture document must include at least one Mermaid diagram. Include a system-context diagram by default; add component, runtime, data-flow, or deployment views when they clarify important aspects of the documented system.

## Full Instructions

See [software-architecture-documentation.instructions.md](software-architecture-documentation.instructions.md) for source inspection, documentation workflow, architecture views, and quality checks.
