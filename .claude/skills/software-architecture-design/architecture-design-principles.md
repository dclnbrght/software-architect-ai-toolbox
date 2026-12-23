# Architecture Design Principles & Conventions

These are the high-level architecture design principles to follow when working on software design.

**Audience:** Architects, tech leads, and engineers making significant design decisions.<br>
**When to apply:** At the start of new projects, during major architectural reviews, or when evaluating solution options.

---

## 1. Follow a Structured Design Process

- Follow the ADD 3.0 (Attribute Driven Design) methodology for all significant architecture work.
- Identify and weigh up all applicable quality attributes before proposing a solution.
- **Always investigate and compare more than one potential solution**, jumping straight to implementation is not designing.

**Why:** A structured process overcomes internal bias, surfaces trade-offs early, and produces decisions that can be justified and reviewed.

---

## 2. Decisions

- Delay important decisions to the **last responsible moment**, but no longer. Waiting too long increases the cost of change.
- **Document every significant decision** and the rationale behind it. By default, record decisions within the design document; when `DECISION-RECORD-MODE` is `separate-adr`, create a separate Architecture Decision Record (ADR) and link it from the design document.
- Record what was *not* chosen, and why, this context is as valuable as the chosen option.

**Why:** Undocumented decisions are lost to time. Future engineers (and future you) need the reasoning, not just the outcome.

---

## 3. Put Security & Data Privacy First

- Consider security and data privacy **from the start** of the project, not as an afterthought.
- Perform a **Threat Modelling** exercise for all significant features or new systems.
- Favour security and data privacy **over convenience**.
- Always apply the **principle of least privilege**, components, services, and users should have only the access they need.
- Always apply encryption in transit and at rest for sensitive data.
- Avoid storing sensitive data unless absolutely necessary.

**Why:** Many systems handle sensitive patient data. Security and privacy failures are high-impact, high-visibility, and difficult to remediate after the fact.

---

## 4. Apply Responsible Use of AI

- Explicitly address AI-specific risks in the threat model: prompt injection, data leakage, hallucination, model drift, and inappropriate use.
- Ensure AI-generated outputs are subject to appropriate human review or validation where consequential.
- Be transparent in the design about where AI is used and what its limitations are.

**Why:** AI introduces unique failure modes that standard software design patterns do not cover. Responsible AI design requires deliberate, documented consideration.

---

## 5. Favour Evolution Over Revolution

- Evolving existing components and services is often **safer and more valuable** than starting from scratch.
- Break large changes into **releasable phases (plateaus)**, each phase should deliver value independently.
- Favour **delivering value in increments** over delivering perfection.
- Avoid big-bang redesigns; prefer strangler fig or incremental migration patterns where applicable.

**Why:** Large, sweeping changes carry high risk and delay value delivery. Incremental evolution keeps systems stable and feedback loops short.

---

## 6. Separation of Concerns Across Business Domains

- Design for **high cohesion** (related things together) and **low coupling** (unrelated things apart).
- Respect domain boundaries, avoid cross-domain data dependencies where possible.
- Use well-defined interfaces and contracts between domains and services.
- Avoid shared databases across domains; prefer data ownership per domain.

**Why:** Poor separation leads to fragile systems where a change in one area breaks another. Domain boundaries enable independent evolution and deployment.

---

## 7. Choose Appropriate Technologies

- Favour **open standards** over proprietary solutions.
- Favour **mature, widely adopted 3rd party libraries and frameworks** over building custom solutions.
- Favour **LTS (Long-Term Support) versions** over the latest release, stability over novelty.
- Evaluate technology choices against the quality attribute scenarios, not just feature lists.
- Consider the team's existing skills when selecting unfamiliar technologies.

**Why:** Technology choices have long-term consequences. Mature, standard technologies reduce risk, ease hiring, and benefit from larger communities and support ecosystems.

---

## 8. Consider Cross-Cutting Concerns

Address the following cross-cutting concerns explicitly in the design, these are often missed or bolted on late:

| Concern | Examples |
|---|---|
| **Authentication & Authorisation** | OAuth 2.0 / OIDC, RBAC, ABAC |
| **Logging & Observability** | Structured logging, distributed tracing, metrics |
| **Caching** | Cache invalidation strategy, cache levels (in-memory, distributed) |
| **Localisation** | Language support, date/time/currency formatting |
| **Configuration** | Environment-specific config, secrets management |
| **Error Handling** | Consistent error responses, graceful degradation |
| **Health & Readiness** | Health check endpoints, liveness/readiness probes |
| **Auditing** | Who did what, when, especially for sensitive data |

**Why:** Cross-cutting concerns affect every part of a system. Designing for them early avoids scattered, inconsistent implementations.

---

## 9. Testing Strategy

- **Design for automated testing**, if it cannot be tested automatically, the design should be reconsidered.
- Design components and services so they can be **tested in isolation** (unit/integration) and **together** (end-to-end).
- Prefer dependency injection and clear interfaces to enable test doubles (mocks/stubs/fakes).
- Document the intended testing strategy as part of the architecture: what types of tests, at what level, and what tooling.
- Consider testability a quality attribute; surface it in QA scenarios.

**Why:** Testability must be designed in, not retrofitted. Poorly testable systems incur long-term maintenance debt.

---

## 10. Release & Deployment Strategy

- **Design for automated deployments**, manual deployment steps are a risk and a bottleneck.
- Design for both **on-premise and cloud** deployments where applicable (containerisation, environment-agnostic config).
- Favour **independent deployability**, services should be deployable without coordinating releases with other services.
- Define **versioned service contracts** to allow consumers and producers to evolve independently.
- Consider rollback, blue/green, and canary deployment strategies for high-risk changes.

**Why:** Deployment is a first-class architectural concern. Complex or fragile deployment pipelines slow teams down and increase the risk of production incidents.

---

## 11. Consider Costs & Return on Investment

- Evaluate **hosting and infrastructure costs** as part of technology decisions, especially for cloud services with consumption-based pricing.
- Evaluate **3rd party licence costs**, open-source alternatives should be considered where commercially equivalent.
- Design with cost scalability in mind, a solution that's affordable today should remain affordable under projected growth.
- Avoid over-engineering solutions beyond what the business case justifies.

**Why:** Architecture decisions have financial consequences. Cost-blind designs create operational surprises and can undermine business viability.

---

## 12. Don't Take DRY Too Far

- Sensible, **intentional code duplication is better than tight coupling**.
- Shared abstractions are only justified when the things being shared are genuinely the same concern, not just superficially similar.
- Premature abstraction creates hidden dependencies; prefer duplication until the pattern is clearly stable and justified.

**Why:** Misapplied DRY (Don't Repeat Yourself) leads to shared components that couple unrelated parts of the system. When shared code changes, everything that depends on it is affected.

---

## Application in Design Practice

When applying these principles during a design exercise:

1. **At the start of a project:** Review all principles and identify which are most relevant to the project's context. Call out any that require special attention in the design objectives.

2. **During iteration:** Use principles 3, 6, 8, 9, 10 as a lens when evaluating design options, e.g., "does Option A support independent deployability better than Option B?"

3. **When making decisions:** Apply principles 1, 2, 7, 11 — have you explored more than one option? Have you considered costs and technology maturity? Is the decision documented with rationale?

4. **Before finalising:** Check principles 3, 4, 8, 9, 10 — have security, cross-cutting concerns, testing and deployment been explicitly addressed in the design?

---