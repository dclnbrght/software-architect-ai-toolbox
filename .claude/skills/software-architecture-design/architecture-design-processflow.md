```mermaid
flowchart TD
    start(["Start"]) --> mode["Select workflow mode and output mode"]
    mode --> stateExists{"Process state exists?"}
    stateExists -- Yes --> resume{"Resume or restart?"}
    stateExists -- No --> initialize["Create state file from template"]
    resume -- Resume --> contextCheck
    resume -- Restart --> initialize
    initialize --> contextCheck{"Project context summary exists?"}

    contextCheck -- No --> gather["Gather project context<br/>(delegate to technical analyst)"]
    contextCheck -- Yes --> phase1
    gather --> phase1["Phase 1: Extract design inputs<br/>objectives, use cases, quality scenarios,<br/>constraints, concerns, current state"]
    phase1 --> prioritise{"Prioritise design inputs? (optional)"}
    prioritise -- Yes --> prioritisation["Consult stakeholders and rank inputs<br/>to guide iteration sequencing"]
    prioritise -- No --> iterationPlan
    prioritisation --> iterationPlan["Plan iteration scope for selected mode<br/>Mode 1: first iteration<br/>Mode 2: iterations impacted by changed requirements<br/>Mode 3: next iteration"]

    iterationPlan --> step1["Step 1: Review design inputs"]
    step1 --> step2["Step 2: Establish iteration goal"]
    step2 --> scope["Step 3: Choose system elements to refine<br/>Both modes; whole system when appropriate"]
    scope --> step4["Step 4: Choose design concepts<br/>explore at least two options"]
    step4 --> pocDecision{"Is an important design assumption<br/>uncertain and testable? (optional)"}
    pocDecision -- Yes --> poc["Run time-boxed POC/experiment<br/>record hypothesis, scope, success criteria, results"]
    pocDecision -- No --> step5
    poc --> step5["Step 5: Document options, diagrams,<br/>and any validation evidence"]
    step5 --> step6["Step 6: Record decision and rationale<br/>Place this section before the options"]
    step6 --> humanReview["Request human review of this design iteration"]
    humanReview --> reviewOutcome{"Human review outcome?"}
    reviewOutcome -- Approved --> recordApproval["Record reviewer, date, outcome, and feedback"]
    reviewOutcome -- "Approved with changes" --> recordChanges["Record requested changes and feedback"]
    reviewOutcome -- "Rework required" --> recordRework["Record rework outcome and feedback"]
    recordApproval --> step7
    recordChanges --> applyChanges["Apply requested changes"]
    applyChanges --> step4
    recordRework --> step4
    step7["Step 7: Review iteration goal coverage<br/>All modes; document details in Extended only"] --> more{"More iterations in selected scope?"}
    more -- Yes --> step1
    more -- No --> quality["Phase 3: Run quality checklist"]
    quality --> passed{"Quality checks pass?"}
    passed -- No --> gapType{"Where is the gap?"}
    gapType -- "Design input" --> reviseInput["Revise the affected design input"]
    reviseInput --> phase1
    gapType -- "Design iteration" --> reopenIteration["Reopen the affected design iteration"]
    reopenIteration --> step1
    passed -- Yes --> step8["Step 8: Document and communicate architecture"]
    step8 --> designDoc[("Architecture Design Documentation")]
    designDoc --> communicate["Share design and decisions with stakeholders"]
    communicate --> complete["Mark process state Complete"]

    state[("Process state file<br/>Progress, Current Step, Last Updated")]
    initialize -. "create and populate" .-> state
    resume -. "read and summarize" .-> state
    stateRule["After every completed process step:<br/>mark it complete, set the next step in progress,<br/>and update Current Step and Last Updated"]
    stateRule -. "applies throughout" .-> state
    complete -. "set all steps complete" .-> state

    requirements[("Requirements / PRD")] -. "inputs" .-> phase1
    principles[("Architecture design principles")] -. "apply throughout" .-> step4
    standards[("Technology stack standards")] -. "load at start; use as defaults" .-> step4
    template[("Architecture design template")] -. "produce" .-> designDoc
    designDoc -. "optional, implementation-facing detail" .-> devSpec[("Development Specification<br/>selected option only; link to design")]
    designDoc -. "after implementation" .-> archDescription[("Update Architecture Description / Model<br/>and release documentation to as-built state")]
```
