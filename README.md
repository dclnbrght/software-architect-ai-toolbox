# Software Architect AI Toolbox

A collection of agents, skills, instructions, and templates for AI-assisted software architecture work. The software design process uses Attribute Driven Design (ADD) 3.0 with project-specific adaptations and emphasizes explicit quality attributes, alternatives, trade-offs, and recorded decisions.

More info here: [Attribute Driven Design in Software Architecture](https://declanbright.com/software-architecture-attribute-driven-design/)

## Repository contents

| Path | Purpose |
|------|---------|
| `.claude/agents/` | Software architect, technical analyst, and technical writer agent definitions |
| `.claude/skills/` | Skills for architecture design, ADRs, project-context gathering, and current-state architecture documentation |
| `.claude/config/variables.md` | Project path and name variables used by the workflows |
| `docs/context/` | Project requirements, generated project overviews, and context summaries (includes a placeholder PRD) |
| `docs/architecture/` | Generated architecture designs, process-state files, and optional `decisions/` ADRs |

## Agents and associated skills

| Agent | Responsibility | Associated skills |
|-------|----------------|------------------|
| [Software Architect](.claude/agents/software-architect.agent.md) | Leads ADD architecture design and its design decisions. Delegates project-context gathering to the Technical Analyst. | [Software Architecture Design](.claude/skills/software-architecture-design/SKILL.md); [Architecture Decision Record](.claude/skills/architecture-decision-record/SKILL.md) |
| [Technical Analyst](.claude/agents/technical-analyst.agent.md) | Gathers and summarizes project context. | [Gather Project Context](.claude/skills/gather-project-context/SKILL.md) |
| [Technical Writer](.claude/agents/technical-writer.agent.md) | Documents the verified current-state architecture. | [Software Architecture Documentation](.claude/skills/software-architecture-documentation/SKILL.md) |

The agent and skill files are stored using the `.claude/` directory layout. Check that this layout and the agent definition format are supported by your AI coding environment before using them; adapt the files to that environment's discovery conventions if needed.

## Using the software architecture design workflow

1. Make the agent and skill definitions available in the target project's workspace, following that environment's conventions.
2. Use `docs/context/PRD.md` as the default requirements input. Instead of or alongside it, specify one or more relevant files in `docs/context/` (for example, a project brief or context summary) as inputs. Only the specified files are treated as design inputs; the workflow does not assume every file in the folder is relevant.
3. In `.claude/config/variables.md`, use the active workspace as the default `WORKSPACE-PATH` and the workspace folder name as `PROJECT-NAME` (override either if needed). `PROJECTS-PATH` defaults to `{WORKSPACE-PATH}/docs`, keeping generated documentation under `docs/context/` and `docs/architecture/`.
4. Ask the *software-architect* agent to create a new design, update a design after requirements change, or add the next iteration. Provide the project name, the PRD or specific context file paths to use, and the required workflow mode:
   - **Mode 1 — New design:** create the design inputs and first architecture iteration.
   - **Mode 2 — Update design:** identify requirement changes and update impacted inputs and iterations.
   - **Mode 3 — Next iteration:** choose the next design topic for an existing design.
5. Choose **Standard** output for the concise design record or **Extended** output for additional traceability sections.
6. Set `DECISION-RECORD-MODE` in `.claude/config/variables.md` to `embedded` (the default) or `separate-adr`. In separate-ADR mode, each design iteration links to its authoritative ADR under `docs/architecture/decisions/`; options and comparison remain in the design document.

The workflow maintains a process-state file in `docs/architecture/` so work can be resumed. Project overviews and context summaries are written to `docs/context/`, alongside the project requirements. The output template contains rendering instructions: the generated document must include only sections for the selected output and decision-record modes, with all template instructions, conditional markers, and unused placeholders removed.

Use the Architecture Decision Record skill directly to create, review, or supersede a standalone ADR without running the full ADD workflow. Accepted decisions should be superseded by a new ADR rather than rewritten.

Use the *technical-writer* agent to document the current-state architecture, architecture views, and verified as-built behavior. Current-state architecture documents include at least one Mermaid diagram, normally a system-context view. Its responsibilities are separate from the Software Architect agent: the architect owns the ADD Architecture Design Document and design decisions; the writer documents the system as it exists today, using approved designs and ADRs as references but verifying claims against current implementation evidence.

## Optional activities and outputs

- **Prioritise design inputs** with stakeholders when a project has many inputs or multiple iterations; use the agreed priorities to sequence the work.
- **Run a proof of concept or experiment** when a significant design assumption is uncertain and can be tested. Time-box it, define a hypothesis and measurable success criteria, and record results and limitations as decision evidence.
- The **Architecture Design Document** is the primary required output. An implementation-facing **Development Specification** is optional; it should describe the selected option and link back to the design document.
- After implementation, use the Technical Writer workflow to update the **current-state architecture description**, model, or release documentation to reflect verified as-built behavior.

## Companion resource

For a separate AI-assisted threat-modelling resource, see [AI-Assisted Threat Modelling](https://github.com/dclnbrght/ai-assisted-threat-modelling). Threat modelling is not configured as a complete in-repository workflow in this toolbox.
