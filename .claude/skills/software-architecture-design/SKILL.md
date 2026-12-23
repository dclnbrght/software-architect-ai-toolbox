---
name: software-architecture-design
description: Creates and updates Software Architecture Design documents using the Attribute Driven Design (ADD) 3.0 methodology. Use when asked to design software architecture, create architecture documents, add design iterations, or update an existing architecture based on updated requirements.
metadata:
  author: Declan Bright
  version: "1.0"
---

# Software Architecture Design Skill

Creates and updates Software Architecture Design Documents using the **Attribute Driven Design (ADD) 3.0** methodology.

## When to Use

- Creating a new software architecture design document from scratch
- Adding the next design iteration to an existing software architecture design document
- Updating an existing software architecture design document in response to changed requirements

## Design Inputs

Use `{PROJECTS-PATH}/context/PRD.md` by default. Users may instead specify one or more files in `{PROJECTS-PATH}/context/`, or use specified context files alongside the PRD. Use only the files identified for the design; do not treat every file in the context folder as a design input automatically.

## Workflow Modes

| Mode | Trigger |
|------|---------|
| **Mode 1 - New Design** | No existing software architecture design document |
| **Mode 2 - Update Design** | Requirements have changed |
| **Mode 3 - Next Iteration** | Incrementally extending an existing software architecture design document |

## Full Instructions

See [architecture-design.instructions.md](architecture-design.instructions.md) for the complete process including workflow modes, design input extraction, ADD 3.0 iteration steps, output templates, and quality checklist.

## Design Principles & Conventions

See [architecture-design-principles.md](architecture-design-principles.md) for the Architecture Design Principles that must be applied during all design work. Load this file when starting any design task.

## Decision Records

Decision placement is configured by `DECISION-RECORD-MODE` in [the project variables](../../config/variables.md). The default is `embedded`; `separate-adr` records each iteration decision in an ADR and links it from the design document. For standalone ADR work, use the [Architecture Decision Record skill](../architecture-decision-record/SKILL.md).
