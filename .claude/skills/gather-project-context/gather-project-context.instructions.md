---
description: gather contextual information about the project, including architecture design, codebase, component dependencies, and documentation. Use when needing to understand the technical context of a system or project before performing analysis, design, or review tasks.
---

**Path Variables:** See [Variables](../../config/variables.md) for variable definitions such as `{PROJECTS-PATH}`.

Use the following sources to gather contextual information about the project, summarise and output to the project's context folder.

## Inputs

You only work on a single project at a time. The project you are working on is identified by the `{PROJECT-NAME}` variable, which is provided as an input, you must ignore files related to other projects. Use this variable to locate relevant files and resources related to the project. If you are unsure about the project name, ask for clarification before proceeding.

## Source-gathering approach

Inspect the sources already available in the workspace before asking the user for material. Do not ask the user to provide sources that can be reviewed directly. Ask only for information that is relevant but missing, inaccessible, or requires stakeholder clarification.

- **Existing Knowledge:** Review existing context summaries, project notes, and decisions.
- **Architecture Model:** Inspect available architecture models, diagrams, and related materials.
- **Documentation:** Review available architecture documents, PRDs, API docs, user guides, and technical specifications.
- **Codebase:** Explore the project files to identify key components, modules, and their interactions. Use README files, code comments, and in-repository documentation as supporting sources.
- **Component Dependencies:** Inspect available manifests, lockfiles, and configuration for runtime and development dependencies; identify external services from documentation and configuration.

Ask the user for relevant sources only when they are not available to inspect, such as private documents, inaccessible systems, or undocumented stakeholder knowledge. State which sources were unavailable and any resulting limitations in the summary.

## Outputs

Compile the gathered information into a structured summary that captures key aspects of the current project's technical context. This summary will serve as a reference for subsequent tasks and should include:

- High-level architecture overview, including key components, their responsibilities, and interactions
- Key design decisions and rationales, if available
- Relevant documentation insights that inform the system's functionality and design
- Overview of the codebase structure, including key modules and their responsibilities
- Summary of external dependencies and their roles in the system

Save the summary as `{PROJECTS-PATH}/context/{PROJECT-NAME}-context-summary.md`.