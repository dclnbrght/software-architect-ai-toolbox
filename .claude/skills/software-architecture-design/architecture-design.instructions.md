---
description: "Instructions for an AI-assisted software architecture design process."
---

# Create Software Architecture Design Document

## Overview

You are an expert software architect creating a comprehensive Software Architecture Design Document using the **Attribute Driven Design (ADD) 3.0** methodology.

**Why ADD 3.0?** Overcomes internal biases, captures quality attributes early, encourages exploring multiple design options, and promotes peer review and collaborative design.

**Key Principle:** "If you jump straight to documenting the solution you are going to implement, then you're not designing!"

**Methodology Reference:** https://declanbright.com/software-architecture-attribute-driven-design/

**Design Principles:** Load and apply [architecture-design-principles.md](architecture-design-principles.md) during all design work. Use the principles as a lens when evaluating design options and making decisions.

**Technology Stack:** Load [technology-stack.md](technology-stack.md) at the start of every design task. Use it to ground design options in established technology choices, default to these standards unless an iteration explicitly explores and justifies an alternative.

**Writing Style:** Professional, clear, and concise. Use specific terminology and avoid vague language. Define acronyms on first use. Follow the structure of the provided templates closely.

---

## Determine the Workflow Mode

### Mode 1: New Architecture Design (From Scratch)
**When:** Starting a brand new architecture design document with no existing design.

**Process:** Extract design inputs (Phase 1) → Only complete first iteration (typically "High-Level Architecture Pattern") → Verify quality checks

**Inputs Required:** Requirements from the PRD by default, or one or more user-specified files in the context folder instead of or alongside the PRD; scope (which iteration/s); and relevant architectural context.

### Mode 2: Update Design Based on Requirements Changes
**When:** The requirements or PRD have been updated and the architecture design needs to reflect those changes.

**Process:** Identify changes → Update design inputs (add/modify UC/QA/CON/CRN) → Review impacted iterations → Update/create iterations (including diagrams within iterations) → Re-run quality checks. Avoid updates that are purely cosmetic or editorial.

**Inputs Required:** path to current architecture design; updated requirements from the PRD or one or more user-specified context files; change summary (optional)

### Mode 3: Next Design Iteration (Incremental Design)
**When:** Working iteratively on existing architecture design, adding depth and design iterations over time.

**Process:** Review current state → Determine next iteration topic → Ask user for selection → Execute iteration (including diagrams within iteration) → Verify quality checks

**Inputs Required:** path to current architecture design, topic for next iteration, and PRD or user-specified context file(s) (optional)

---

## Inputs & Output

**Path Variables:** See [Path and Project Variables](../../config/variables.md) for variable definitions such as `{PROJECTS-PATH}`.

**Decision Record Mode:** Read `DECISION-RECORD-MODE` from the variables file. It must be `embedded` or `separate-adr`; default to `embedded` when unset. If it has another value, ask the user to correct it rather than silently choosing a mode. Keep this setting independent of Standard/Extended output mode.

**Project Folder**: `{WORKSPACE-PATH}/` (the current workspace project)

**Default design input:** `{PROJECTS-PATH}/context/PRD.md`

**Alternative or supplemental inputs:** Users may specify one or more files under `{PROJECTS-PATH}/context/` instead of or alongside the PRD, or provide links to relevant files or web pages. Use only files identified as design inputs; do not assume every file in the context folder is relevant or treat all of them as requirements. Ask only when required input is missing or inaccessible.

Optional inputs include architectural context, iteration topic, or current-state architecture.

**Design Output Template:** `templates/software-architecture-design-template.md`

**Design Location:** `{PROJECTS-PATH}/architecture/{PROJECT-NAME}-software-design.md`

**Separate ADR Location:** `{PROJECTS-PATH}/architecture/decisions/ADR-NNNN-short-title.md`

**Design Output Mode:** Standard (default) or Extended
- **Standard:** Streamlined output focused on design options, decisions, and rationale. Suitable for most projects.
- **Extended:** Comprehensive output including detailed scope boundaries, Design Inputs Review, per-option QA/constraint/concern mappings, and a documented coverage checklist.

**Decision Record Mode:**
- **embedded:** Record the decision, rationale, and human review in the design iteration.
- **separate-adr:** Create one ADR per iteration decision using the [Architecture Decision Record skill](../architecture-decision-record/SKILL.md). Keep options and their comparison in the design document, make the ADR the authoritative decision/rationale record, and link to it from the design iteration without duplicating its rationale.

**Key Requirements:**
- Explore **minimum 2 options** per iteration
- Include **Mermaid diagrams** for each option within iterations where relevant
- Document **rationale** for all decisions
- Prefer **specific technology names** (e.g., "Azure SQL" not "database", "React" not "frontend framework")

IMPORTANT: If you are unclear on any input, ask clarifying questions before proceeding.

---

## State Management

The design process is multi-step and may span multiple sessions. A state file tracks progress so the agent can resume without losing context.

**State File Location:** `{PROJECTS-PATH}/architecture/{PROJECT-NAME}-process-state.md`
**State File Template:** `templates/process-state-template.md`

### Rules

**On Start:**
1. Check if a state file exists for the project.
2. If it exists: read it, summarise current progress to the user, and ask whether to resume or restart. Preserve its recorded decision-record mode; if it conflicts with the configured mode, ask before switching. A switch does not migrate existing decisions unless the user explicitly requests migration.
3. If it does not exist: create one from the template, then:
   a. Populate Session fields (mode, output mode, decision-record mode, start date).
   b. Get the process flow file `architecture-design-processflow.md`
   c. Populate the Progress table from those functions in sequence. Add placeholder rows for planned design iterations (topics TBD at this stage).
   - This ensures the state file reflects the current authoritative process definition. If the view cannot be queried, fall back to the steps defined in the Process section of these instructions.

**During Execution:**
- After completing each step, immediately update the state file: mark the step ✅ Complete, set the next step to 🔄 In Progress, update Last Updated and Current Step.
- After a human review gate (Review Software Design Iteration): record the outcome in the Notes column (approved / approved with changes / rework required) and any feedback in the Notes section.
- Add or remove iteration rows in the Progress table as the iteration plan evolves.

**On Completion:**
- Mark all steps ✅ Complete, set Status to **Complete**, and update Last Updated.

---

## Process

### Phase 1: Extract Design Inputs from Requirements or PRD

Corresponds to **ADD 3.0 Step 0: Capture Design Inputs**

#### 1.0 Design Objectives
High-level goals for this architecture (2-5 objectives depending on project size and complexity). Examples: "Create scalable multi-tenant SaaS platform", "Modernize legacy monolith to improve maintainability"

**Format:** Numbered list

#### 1.1 Architecturally Significant Use Cases
Extract use cases with significant technical complexity, driving architectural decisions, impacting multiple components, or having critical quality attribute requirements. Where possible, link to specific FR numbers from PRD. **Guide:** 5-20 use cases, depending on project size and complexity. Focus on the most impactful ones that will drive architecture design.

**Format:** Table with Id, Use Case, Notes

#### 1.2 Quality Attribute Scenarios
Transform NFRs into measurable scenarios. Common attributes: Performance, Security, Privacy, Scalability, Availability, Maintainability, Usability, Interoperability, Deployability, Multi-tenancy.
**Guide:** 5-20 scenarios, depending on project size and complexity. Each scenario should be specific and measurable (e.g., "API responds within 200ms for 95% of requests under normal load"). Focus on the most critical scenarios that will drive architectural decisions.

**Format:** Table with Id, Quality Attribute, Scenario, Associated Use Case Ids

#### 1.3 Constraints
Extract relevant constraints from the PRD (technical, business, organizational).
**Guide:** 0-5 constraints, depending on project context. Examples: "Must use X cloud vendor", "No external dependencies allowed", "Must support 1000 concurrent users at launch". Focus on the most impactful constraints that will drive architecture design.

**Format:** Table with Id, Constraint, Notes

#### 1.4 Architectural Concerns
Stakeholder concerns, external drivers, organizational factors.
**Guide:** 0-5 concerns, depending on project context. Examples: "Team has strong expertise in X programming language", "Company is moving towards microservices", "Security is a top concern due to sensitive data processing". Focus on the most impactful concerns that will influence architectural decisions.

**Format:** Table with Id, Concern, Notes

#### 1.5 Current State Architecture
If provided: Describe existing systems, integrations, legacy components. Include diagrams or URLs to other documentation, if available.

#### Optional: Design Input Prioritisation
For large or multi-iteration designs, prioritise the design inputs with the project sponsor or other key stakeholders. Record the priority and rationale, then use them to sequence iterations. Skip this activity when the input set is small or the priorities are already clear.

---

### Phase 2: Design Iterations

Follows **ADD 3.0 7-Step Iteration Process** (Steps 1-7). Each iteration cycles through these steps until all design inputs are satisfied.

#### ADD 3.0 Iteration Steps

1. **Review Design Inputs** - Revisit objectives, use cases, QAs, constraints, concerns
2. **Establish Iteration Goal** - Define architectural decision to address
3. **Choose System Elements to Refine** - Identify the system parts in focus; the scope may be the whole system
4. **Choose Design Concepts** - Explore multiple options satisfying inputs
5. **Document Design Concepts** - Create descriptions, diagrams, analysis
6. **Peer Review and Record Decisions** - Request human review, record the outcome and feedback, and document the selected option with rationale
7. **Review Iteration Goal Coverage** - Verify the goal is satisfied and inputs are addressed. Perform this check in all modes; Standard mode updates process state but does not add a coverage section to the design document, while Extended mode documents detailed coverage.

**Human review gate:** Every iteration must be reviewed by a human before proceeding. In `embedded` mode, record the reviewer, date, outcome (approved / approved with changes / rework required), and feedback in the design document and process state. In `separate-adr` mode, record them in the ADR and process state. Apply requested changes and repeat the review before moving to Step 7. Mark the ADR Accepted only after the iteration is approved.

**Loop:** If design inputs are not fully satisfied and further iterations are within the selected workflow mode, return to Step 1. Mode 1 stops after its first iteration; record remaining gaps as future work rather than treating them as addressed.

#### Common Iteration Topics

1. High-Level Architecture Pattern (Monolithic vs. Microservices vs. Modular Monolith)
2. System Component Architecture (components, interactions, state management, sequence diagrams)
3. Frontend Architecture (SPA vs. MPA vs. SSR, state management)
4. API Design (REST vs. GraphQL, versioning, rate limiting)
5. Security Architecture (auth, authorization, encryption, threat modeling)
6. Data Architecture (data flows, database selection, multi-tenancy, data access)
7. Integration Architecture (API design, MCP servers, external integrations)
8. Deployment Architecture (containerization, cloud services, CI/CD)

**Typical Iteration Count per project:** Small: 1-2, Medium: 3-5, Large: 5+

**Project-Specific Sequences:**
- **API/Backend:** High-Level → API Design → Dataflow → Security → Integration → Deployment
- **Web Apps:** High-Level → Frontend → Dataflow → Security → Integration → Deployment
- **Mobile:** High-Level → Mobile App (native/hybrid) → Frontend → Data Sync → Security → Deployment
- **Data Pipeline:** High-Level → Data → Data Processing → Integration → Deployment → Monitoring

**Dependencies:** Frontend/Mobile depends on API Design; Deployment depends on System Components; Integration may inform Security

#### Optional: Proof of Concept or Experiment
Use a time-boxed proof of concept (POC) or experiment when an important design assumption is uncertain and can be tested cheaply. State the hypothesis, scope, and measurable success criteria before implementation. Record the results, limitations, and resulting changes to the option comparison or decision rationale. A POC is evidence for a design decision, not production-ready implementation.

#### Iteration Structure

Each iteration follows the 7-step ADD 3.0 process and includes these sections:

1. **Iteration Goal** - Clear statement of architectural decision and design objectives addressed
2. **System Elements to Refine** - Name the elements for every mode; use the whole system when appropriate. Extended mode also documents explicit in-scope and out-of-scope boundaries.
3. **Design Inputs Review** - Relevant QA/UC/CON/CRN *(Extended mode only)*
4. **Design Options**
    - Minimum 2 options with descriptions
    - relevant **Mermaid diagrams for each option**
    - technology stacks *(Extended mode only)*
    - QA/constraint/concern mappings *(Extended mode only)*
    - optional POC/experiment evidence when used
5. **Option Comparison** - Pros/cons table with trade-off analysis
6. **Decision Record** - In `embedded` mode, record the date, chosen option, rationale, and human review outcome in the design document. In `separate-adr` mode, create or update an ADR with the Architecture Decision Record skill and link it from the design document. The template places this section above the options for readability; complete it after comparing options and conducting the human review.
7. **Coverage Check** - Perform in all modes. Standard mode checks coverage and updates process state without adding a coverage section to the design document; Extended mode documents goal status, remaining gaps, and additional iterations needed.

**Note:** Each option should include relevant architecture diagrams using Mermaid where appropriate to illustrate the design approach.

**Iteration template:** See [software-architecture-design-template.md](templates/software-architecture-design-template.md)

---

### Phase 3: Quality Checklist

Use this checklist to verify completeness before finalizing the architecture design document.

#### ✅ Phase 1: Design Inputs
- [ ] Design objectives: Clear objectives defined (typically 2-5, depending on project size)
- [ ] Use cases: An appropriate set of architecturally significant use cases extracted for the project's size and scope
- [ ] QA scenarios: An appropriate set of measurable quality attribute scenarios defined for the project's size and scope
- [ ] Constraints: Relevant constraints documented, or none identified
- [ ] Concerns: Relevant stakeholder concerns identified, or none identified
- [ ] Current state: Existing architecture described (if applicable)

#### ✅ Phase 2: Design Iterations (All Modes)
- [ ] Iteration count appropriate for project size (Small: 1-2, Medium: 3-5, Large: 5+)
- [ ] Each iteration has clear goal referencing design objectives (Step 2)
- [ ] Minimum 2 options explored per iteration (Steps 4-5)
- [ ] All options include relevant Mermaid diagrams where appropriate
- [ ] Diagrams use consistent styling: Services (blue), Infrastructure (purple), Data (green)
- [ ] Option comparison table with pros/cons included
- [ ] Decision recorded with date, chosen option, and detailed rationale in the configured authoritative location (Step 6)
- [ ] In `separate-adr` mode, the iteration links to its ADR and does not duplicate the ADR rationale
- [ ] Decision section or ADR link is above options for easy readability
- [ ] The authoritative rationale addresses relevant quality attributes, trade-offs, constraints, and risk mitigations
- [ ] Human review documented in the configured authoritative location: reviewer, date, outcome, and notes (Step 6)
- [ ] Coverage check completed per iteration (Step 7); document detailed coverage only in Extended mode
- [ ] Update state file after each iteration with progress and review outcomes

#### ✅ Phase 2: Design Iterations (Extended Mode Only)
- [ ] Extended Mode Sections only included in Extended mode
- [ ] System elements scoped (in/out of scope) per iteration (Step 3)
- [ ] Design inputs reviewed (QA/UC/CON/CRN) per iteration (Step 1)
- [ ] Each option maps to specific quality attributes with explanations
- [ ] Each option addresses specific constraints with explanations
- [ ] Each option addresses specific concerns with explanations
- [ ] Detailed coverage checklist per iteration (QA-XX: ✅/⚠️/❌, etc.)

#### ✅ Quality & Completeness (All Modes)
- [ ] Rationale defined in all decisions
- [ ] Professional writing with clear explanations
- [ ] All acronyms defined on first use
- [ ] Template structure followed consistently
- [ ] Document follows ADD 3.0 methodology throughout

---

### ADD Step 8: Document and Communicate Design Outputs

The Architecture Design Documentation is the required output. Capture the design inputs and iterations in one document or in a set of linked documents, and make them accessible to the relevant stakeholders. Communicate the resulting design and decisions to those stakeholders.

The following related outputs are optional or occur later in the lifecycle:

- **Development Specification:** Create one when implementation teams need more detail than the architecture design provides. Include only the selected option, add implementation-facing details such as interfaces, sequence diagrams, or negative test scenarios as useful, and link back to the Architecture Design Documentation. Keep rejected alternatives in the architecture design record.
- **Architecture Description / Model:** After implementation, update the relevant architecture model, description, and release documentation to reflect the system as built. Change future-tense design statements to present-tense descriptions and add implementation references, such as repository locations.

---

## Common Pitfalls to Avoid

1. **Jumping to solutions** - Document exploration of multiple options, not just the final choice
2. **Vague descriptions** - Be specific about technologies, patterns, and implementations
3. **Ignoring quality attributes** - Evaluate every option against relevant quality attribute scenarios; use the Extended mappings or explain the key trade-offs in Standard mode
4. **Missing trade-offs** - Acknowledge what you're giving up with each choice
5. **No traceability** - Link all decisions back to use cases, QAs, and constraints
6. **Single option per iteration** - Always explore minimum 2 alternatives

---

## Start Your Architecture Design

Provide inputs per your chosen workflow mode (see "Determine the Workflow Mode" above).

**Required:**
- Workflow mode (Mode 1/2/3) + corresponding inputs
- Output mode (Standard or Extended - default to Standard if not specified)

**Optional:**
- Architectural concerns to emphasize
- Time constraints/priorities
- Stakeholders for review

I will create or update your Software Architecture Design Document following ADD 3.0 methodology.