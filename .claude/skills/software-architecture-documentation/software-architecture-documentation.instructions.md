---
description: "Instructions for creating, reviewing, and maintaining software architecture documentation."
---

# Create or Update Current-State Architecture Documentation

## Purpose and Scope

Describe the system's current, as-built architecture clearly and accurately for its intended stakeholders. This skill produces current-state architecture descriptions and views; it does not document a proposed target architecture, own the ADD Architecture Design Document, choose between design options, create new architectural decisions, or supersede the Architecture Decision Record workflow.

Approved architecture designs and ADRs may be used as reference sources, but verify their decisions against current implementation evidence before describing them as current. Clearly separate any target-state information needed for comparison. If a required design choice is unresolved, identify it as an open question and request clarification from the user or responsible architect. Do not present assumptions as approved decisions or current behavior.

## Inputs and Source Inspection

Resolve `{WORKSPACE-PATH}`, `{PROJECTS-PATH}`, and `{PROJECT-NAME}` using [Path and Project Variables](../../config/variables.md).

Before requesting source material, inspect what is available in the workspace, including:

- Existing current-state architecture descriptions, approved architecture design documents, and Architecture Decision Records
- Existing architecture descriptions, diagrams, and relevant project documentation
- Source code, configuration, deployment manifests, and dependency definitions that can confirm implementation details
- Existing operational or release documentation, when relevant

Ask only about relevant information that is missing, inaccessible, or requires stakeholder clarification, such as intended audiences, undocumented behavior, or unresolved ownership. Identify source limitations and conflicting evidence in the documentation or its review notes.

## Workflow

1. Confirm the documentation goal, intended audiences, and system scope. Treat the output as a current-state description.
2. Inventory and inspect relevant sources. Distinguish verified implementation facts from approved design intent, assumptions, and unresolved questions. Use code, configuration, deployment information, and stakeholder confirmation to validate current behavior.
3. Select the architecture views that answer stakeholder concerns. Include at least one Mermaid diagram in every current-state architecture document; use a system-context diagram by default. Add component, runtime, data-flow, or deployment views when needed to explain important structures or behavior.
4. Draft or update the documentation using clear, concise language, consistent terminology, and traceable links to source decisions.
5. Validate every diagram, name, boundary, responsibility, and interaction against available sources. Clearly label assumptions, gaps, and discrepancies. Do not omit the required diagram because evidence is incomplete; show verified information and explicitly mark unknowns or source limitations.
6. Ask the user or responsible stakeholders to review statements that cannot be verified from available evidence. Incorporate confirmed corrections.
7. Save the result at the user-specified location. If no location is specified, use `{PROJECTS-PATH}/architecture/{PROJECT-NAME}-current-state-architecture.md` and preserve existing project conventions.

## Documentation Content

Choose content based on the goal and stakeholder concerns. An architecture description may include:

- Purpose, status, scope, audience, and current system context
- System boundaries, users, external systems, and dependencies
- Major components or building blocks, responsibilities, and interfaces
- Relevant runtime interactions, data flows, and state ownership
- Deployment or infrastructure structure, where useful
- Cross-cutting concerns and quality attributes as verified in the current system
- Links to the design document, relevant ADRs, requirements, and implementation sources
- Open questions, source limitations, or differences between approved design intent and current as-built behavior

Use Mermaid fenced code blocks for all required architecture diagrams. Label diagram nodes and relationships consistently with the text. Diagrams must represent documented or verified information; mark uncertain elements explicitly and do not imply that planned target-state elements already exist.

## Writing and Maintenance Rules

- Write for the named audience; define unfamiliar terms and acronyms.
- Prefer concrete responsibilities and relationships over vague claims.
- Keep decision rationale in the authoritative design document or ADR; link to it instead of duplicating it.
- Do not silently change the status of a design or decision.
- Document current implementation facts; distinguish them from approved but not yet implemented design intent.
- Preserve existing project conventions and avoid unrelated rewrites.

## Quality Checklist

- [ ] Purpose, audience, scope, and status as a current-state description are clear.
- [ ] Statements are supported by identified sources or explicitly marked as assumptions.
- [ ] Components, boundaries, responsibilities, and interactions are consistent across prose and diagrams.
- [ ] At least one Mermaid diagram is included; it presents the system context unless another view better serves the documented scope.
- [ ] Additional Mermaid views are included when needed to explain important runtime, component, data-flow, or deployment behavior.
- [ ] Diagrams answer stakeholder concerns and match the accompanying explanation.
- [ ] Current-state claims are verified against implementation sources; design records and ADRs are clearly identified as references, not proof of implementation.
- [ ] Unresolved questions, source limitations, and design-to-implementation differences are visible.
- [ ] The result is concise, navigable, and free of template instructions or unused placeholders.
