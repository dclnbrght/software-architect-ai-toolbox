# {{ Project Name }} - Software Architecture Design

*Based on [ADD 3.0 (Attribute Driven Design)](https://www.sei.cmu.edu/documents/2545/2018_010_001_513930.pdf) software architecture design process from the SEI.*

- **Document Version:** {{ 1.0 }}
- **Last Updated:** {{ YYYY-MM-DD }}
- **Author(s):** {{ Name(s) }}
- **Status:** {{ Draft | In Review | Approved }}
- **Output Mode:** {{ Standard | Extended }}
- **Decision Record Mode:** {{ embedded | separate-adr }}

## Template Rendering Instructions (remove this section from the completed document)

Before delivering the architecture design document:

1. Set **Output Mode** to `Standard` or `Extended`, as agreed for the design session.
2. Set **Decision Record Mode** to `embedded` or `separate-adr` using `DECISION-RECORD-MODE` from the project variables.
3. Evaluate every conditional block delimited by `<!-- IF ... -->` and `<!-- END IF -->` against the selected output and decision-record modes. Keep matching contents and remove both marker lines; remove complete non-matching blocks, including contents and marker lines.
4. Remove this instruction section, all remaining template comments, and every unused `{{ placeholder }}`. Do not leave empty headings or sections that belonged to a removed block.
5. Keep optional sections only when relevant; otherwise omit them or state that no applicable information was identified.
6. When omitting an optional section, also remove its corresponding Table of Contents entry (including Design Input Prioritisation and Related Delivery Outputs).
7. Add a linked Table of Contents entry for each iteration and option, using the same unique anchor IDs as their headings.

Conditional blocks in this template are not nested. Supported conditions are `OUTPUT_MODE == "Extended"`, `DECISION-RECORD-MODE == "embedded"`, and `DECISION-RECORD-MODE == "separate-adr"`. Do not include the conditional markers or rendering instructions in the completed document.

Use these Mermaid styles in each option diagram, assigning a class to every applicable node:

```text
classDef service fill:#dbeafe,stroke:#2563eb,color:#111827
classDef infrastructure fill:#ede9fe,stroke:#7c3aed,color:#111827
classDef data fill:#dcfce7,stroke:#16a34a,color:#111827
classDef external fill:#f3f4f6,stroke:#6b7280,color:#111827
```

---

## Table of Contents

- [Design Objectives](#design-objectives)
- [Definitions & Acronyms](#definitions--acronyms)
- [Design Inputs](#design-inputs)
  - [Architecturally Significant Use Cases](#architecturally-significant-use-cases)
  - [Quality Attribute Scenarios](#quality-attribute-scenarios)
  - [Constraints](#constraints)
  - [Architectural Concerns](#architectural-concerns)
  - [Current State Architecture](#current-state-architecture)
  - [Design Input Prioritisation](#design-input-prioritisation)
- [Design Iterations](#design-iterations)
  - [Iteration {{iteration number}}: {{iteration title}}](#iteration-{{iteration-number}})
    - [Option {{iteration number}}.1: {{option 1 title}}](#option-{{iteration-number}}-1)
    - [Option {{iteration number}}.2: {{option 2 title}}](#option-{{iteration-number}}-2)
- [Related Delivery Outputs (Optional)](#related-delivery-outputs-optional)
- [Resources](#resources)

---

## Design Objectives

{{ State 2-5 high-level goals for the architecture. }}

1. {{ Design objective 1 }}
2. {{ Design objective 2 }}
3. {{ Design objective 3 }}

**Related Documents:**
- Product Requirements Document (PRD): {{ link/path }}
- {{ Other relevant docs }}

---

## Definitions & Acronyms

- **{{ Term }}** - {{ Description }}
- **ADD** - Attribute Driven Design
- **QA** - Quality Attribute
- **UC** - Use Case
- **CON** - Constraint
- **CRN** - Concern

---

## Design Inputs

### Architecturally Significant Use Cases

{{ Capture architecturally significant use cases and link them to relevant functional requirements where possible. Target: 5-20, depending on project size. }}

| Id | Use Case | Notes |
|----|----------|-------|
| UC-01 | {{ Use case description }} | {{ Relevant requirement or notes }} |

### Quality Attribute Scenarios

{{ Convert relevant non-functional requirements into measurable scenarios and associate them with use cases. Target: 5-20, depending on project size. }}

| Id | Quality Attribute | Scenario | Associated Use Case Ids |
|----|-------------------|----------|-------------------------|
| QA-01 | {{ Quality attribute }} | {{ Measurable scenario }} | {{ UC-XX }} |

### Constraints

{{ Capture relevant technical, business, or organizational constraints. Target: 0-5, depending on project context. }}

| Id | Constraint | Notes |
|----|------------|-------|
| CON-01 | {{ Constraint description }} | {{ Architectural impact }} |

### Architectural Concerns

{{ Capture relevant stakeholder concerns, external drivers, and organizational factors. Target: 0-5, depending on context. }}

| Id | Concern | Notes |
|----|---------|-------|
| CRN-01 | {{ Concern description }} | {{ Architectural implication }} |

### Current State Architecture

{{ If applicable: Describe existing systems, integrations, legacy components. Highlight known issues, technical debt or functional limitations. Include diagrams or links to documentation if available. }}

### Design Input Prioritisation

{{ Optional. For large or multi-iteration designs, record stakeholder-agreed input priorities to guide iteration sequencing. Omit this section if prioritisation is unnecessary. }}

| Design Input Id | Priority | Rationale / Stakeholder |
|-----------------|----------|-------------------------|
| {{ UC/QA/CON/CRN-XX }} | {{ High / Medium / Low }} | {{ Why this priority and who agreed }} |

---

## Design Iterations

{{ Each iteration explores architectural decisions following ADD 3.0 methodology. Always include minimum 2 options per iteration. }}

### <a id="iteration-{{iteration-number}}"></a>{{iteration number}}. {{ Iteration Title }}

#### Iteration Goal

{{ State the architectural decision this iteration will address. }}

<!-- IF DECISION-RECORD-MODE == "embedded" -->
#### Decision & Rationale

{{ IMPORTANT: keep the decision section above the options for easy readability }}

**Date:** {{ YYYY-MM-DD }}

**Chosen Option:** {{ Option ID }} - {{ Option Title }}

**Rationale:**

{{ Succinct explanation including the following where relevant }}

**Human Review:**
- **Reviewed By:** {{ Name/Role }}
- **Review Date:** {{ YYYY-MM-DD }}
- **Review Outcome:** {{ Approved / Approved with changes / Rework required }}
- **Review Notes:** {{ Feedback from peer review, concerns raised, and how they were addressed }}
<!-- END IF -->

<!-- IF DECISION-RECORD-MODE == "separate-adr" -->
#### Decision Record

**Chosen Option:** {{ Option ID }} - {{ Option Title }}

**Decision Record:** [ADR-NNNN: {{ Decision Title }}](decisions/ADR-NNNN-short-title.md)
<!-- END IF -->

#### System Elements to Refine

**Elements:** {{ Name the system elements or aspects addressed in this iteration. For a whole-system design, state that explicitly. Include this scoping decision in both output modes. }}

<!-- IF OUTPUT_MODE == "Extended" -->
**In Scope:** {{ List components, layers, or subsystems being designed in this iteration }}

**Out of Scope:** {{ List what is explicitly not being addressed in this iteration }}

#### Design Inputs Review

**Quality Attributes:**
- QA-XX: {{ Scenario description }}
- QA-XX: {{ Scenario description }}

**Use Cases:**
- UC-XX: {{ Use case description }}
- UC-XX: {{ Use case description }}

**Constraints:**
- CON-XX: {{ Constraint description }}

**Concerns:**
- CRN-XX: {{ Concern description }}
<!-- END IF -->

#### <a id="option-{{iteration-number}}-1"></a>Option {{iteration number}}.1 - {{ Option Title }}

{{ Describe the approach, components and responsibilities, data flows, communication patterns, and state management as relevant. Do not include code samples. }}

**Architecture Diagram:**

```mermaid
{{ Insert this option's Mermaid diagram and use the required styles from the rendering instructions. }}
```

<!-- IF OUTPUT_MODE == "Extended" -->

**Satisfies Quality Attributes:**
- **QA-XX:** {{ Specific explanation of how this option satisfies this quality attribute }}

**Addresses Constraints:**
- **CON-XX:** {{ Specific explanation of how this option addresses this constraint }}

**Addresses Concerns:**
- **CRN-XX:** {{ Specific explanation of how this option addresses this concern }}

**Technology Stack:**
- {{ Specific technology }}
- {{ Additional technologies }}

<!-- END IF -->

#### <a id="option-{{iteration-number}}-2"></a>Option {{iteration number}}.2 - {{ Option Title }}

{{ Describe the alternative pattern, major components and responsibilities, data flows, communication patterns, and state management. Do not include code samples. }}

**Architecture Diagram:**

```mermaid
{{ Insert this option's Mermaid diagram and use the required styles from the rendering instructions. }}
```

<!-- IF OUTPUT_MODE == "Extended" -->

**Satisfies Quality Attributes:**
- **QA-XX:** {{ Specific explanation of how this option satisfies this quality attribute }}

**Addresses Constraints:**
- **CON-XX:** {{ Specific explanation of how this option addresses this constraint }}

**Addresses Concerns:**
- **CRN-XX:** {{ Specific explanation of how this option addresses this concern }}

**Technology Stack:**
- {{ Specific technology 1 }}
- {{ Specific technology 2 }}
- {{ Additional technologies }}

<!-- END IF -->

#### Option Comparison

| Option | Pros | Cons | Notes |
|--------|------|------|-------|
| OPT-1.1 | {{ Advantages }} | {{ Disadvantages }} | {{ Trade-off notes }} |
| OPT-1.2 | {{ Advantages }} | {{ Disadvantages }} | {{ Trade-off notes }} |

#### Validation Evidence (Optional)

{{ If a proof of concept or experiment was run, summarize the assumptions and options tested, hypothesis, scope, success criteria, results, limitations, and effect on the comparison or decision. Omit this section if none was run. }}

<!-- IF OUTPUT_MODE == "Extended" -->
#### Coverage Check

**Iteration Goal Status:** {{ ✅ Achieved / ⚠️ Partially Achieved / ❌ Not Achieved }}

**Design Inputs Addressed:**

| Design Input Id | Status | Explanation / Remaining Gap |
|-----------------|--------|-----------------------------|
| {{ QA/UC/CON/CRN-XX }} | {{ Fully / Partially / Not addressed }} | {{ Rationale or remaining gap }} |

**Remaining Gaps:** {{ List any quality attributes, use cases, or concerns not yet fully addressed }}

**Additional Iterations Needed:** {{ [ ] Yes - Specify why / [x] No }}
<!-- END IF -->

## Related Delivery Outputs (Optional)

{{ Keep this section only when related outputs exist or are planned. The Architecture Design Document remains the primary design record. }}

- **Development Specification:** {{ Link/path if created. Include only the selected option in the specification and link back to this design document. }}
- **Architecture Description / Model:** {{ Link/path to the architecture description, model, or release documentation to update after implementation. }}

## Resources

{{ Links to relevant material, external documentation, reference architectures }}

- [ADD 3.0 Methodology](https://www.sei.cmu.edu/documents/2545/2018_010_001_513930.pdf)
- {{ Link to PRD }}
- {{ Link to technical specifications / standards }}
- {{ Link to Threat Model }}
- {{ Reference architecture examples }}
- {{ Team documentation }}