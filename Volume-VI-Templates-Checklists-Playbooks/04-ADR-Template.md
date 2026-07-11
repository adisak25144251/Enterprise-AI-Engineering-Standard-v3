# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume VI — Templates, Checklists & Playbooks

# Chapter 4 — ADR Template

---

## Document Metadata

| Field             | Value                                                                                                                                                                                                                                                            |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-TCP-004                                                                                                                                                                                                                                                    |
| Document Name     | Architecture Decision Record Template                                                                                                                                                                                                                            |
| Version           | 3.0 Draft                                                                                                                                                                                                                                                        |
| Status            | Normative                                                                                                                                                                                                                                                        |
| Classification    | Enterprise Architecture Template                                                                                                                                                                                                                                 |
| Owner             | Engineering Governance Board                                                                                                                                                                                                                                     |
| Review Cycle      | Quarterly                                                                                                                                                                                                                                                        |
| Applies To        | AI Coding Agents, Software Engineers, Architects, Technical Leads, Security Engineers, DevOps, SRE, Engineering Managers                                                                                                                                         |
| Related Documents | EAIES-TCP-README, EAIES-TCP-001, EAIES-TCP-002, EAIES-TCP-003, EAIES-GOV-001, EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-002, EAIES-ENG-001, EAIES-ENG-002, EAIES-ENG-004, EAIES-SRC-001, EAIES-SRC-004, EAIES-OPS-001, EAIES-OPS-002, EAIES-OPS-003 |

---

# 1. Executive Summary

This document defines the enterprise Architecture Decision Record, or ADR, template for capturing significant technical decisions in AI-assisted software engineering.

An ADR records:

- what decision was made
- why the decision was needed
- what options were considered
- what trade-offs were accepted
- what risks remain
- what consequences follow
- when the decision should be reviewed

The central rule is:

```text id="jgmarl"
Important architecture decisions must be recorded before their context is forgotten.
```

AI Coding Agents SHOULD create or recommend ADRs when a task changes architecture, boundaries, dependencies, data flow, security model, deployment model, operational model, or long-term maintainability.

---

# 2. Purpose

The purpose of this document is to standardize how architecture decisions are recorded.

This template helps prevent:

- undocumented architecture changes
- repeated technical debates
- hidden trade-offs
- unexplained dependency choices
- accidental architecture drift
- unclear ownership
- lost decision context
- AI hallucination about system intent
- future refactoring without historical reasoning
- unsupported claims about why architecture exists

Architecture decisions are not only technical choices.

They are long-term governance records.

---

# 3. Scope

This template applies to decisions involving:

- system architecture
- service boundaries
- domain boundaries
- database architecture
- API contracts
- authentication model
- authorization model
- event architecture
- integration strategy
- dependency selection
- infrastructure architecture
- deployment strategy
- observability strategy
- AI agent workflow architecture
- security architecture
- compliance-relevant architecture
- significant refactoring
- technology adoption
- technology deprecation
- cross-team technical decisions

This template applies to:

- AI Coding Agents
- Software Engineers
- Architects
- Technical Leads
- Engineering Managers
- Platform Engineers
- Security Engineers
- DevOps Engineers
- SRE Teams
- Product Owners
- Compliance Teams

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword     | Meaning                                       |
| ----------- | --------------------------------------------- |
| MUST        | Mandatory requirement                         |
| MUST NOT    | Strict prohibition                            |
| SHOULD      | Strong recommendation                         |
| SHOULD NOT  | Strong recommendation against                 |
| MAY         | Optional practice                             |
| ADR         | Architecture Decision Record                  |
| CONTEXT     | Conditions and facts that led to the decision |
| DECISION    | Selected technical direction                  |
| ALTERNATIVE | Option considered but not selected            |
| CONSEQUENCE | Result or trade-off caused by the decision    |
| STATUS      | Current state of the ADR                      |
| REVIEW DATE | Date when the decision should be revisited    |

AI Coding Agents MUST distinguish between recorded decisions, assumptions, proposed decisions, and decisions requiring human approval.

---

# 5. Definitions

## 5.1 Architecture Decision Record

An Architecture Decision Record is a short, structured document that captures an important architecture decision and its rationale.

An ADR should be:

- clear
- specific
- dated
- owned
- scoped
- evidence-based
- reviewable
- easy to search
- linked to related work

---

## 5.2 Architecture Decision

An architecture decision is a decision that affects system structure, constraints, or long-term technical direction.

Examples:

```text id="isq72w"
Use event-driven integration between services.
Adopt PostgreSQL for transactional storage.
Use server-side authorization enforcement.
Split monolith module into bounded services.
Adopt feature flags for high-risk releases.
Use OpenTelemetry for distributed tracing.
```

---

## 5.3 Decision Context

Decision context explains why the decision is needed.

It includes:

- problem
- constraints
- risks
- business drivers
- technical drivers
- security drivers
- operational drivers
- compliance drivers
- current system limitations

---

## 5.4 Consequence

A consequence is an expected result of the decision.

Consequences may be positive, negative, neutral, or uncertain.

Examples:

- improved reliability
- increased operational complexity
- easier rollback
- stronger security posture
- migration cost
- vendor dependency
- increased learning curve

---

# 6. Core ADR Rule

AI Coding Agents and engineering teams MUST follow this rule:

```text id="uefiy1"
Do not make significant architecture changes without recording the decision, alternatives, rationale, consequences, and review criteria.
```

An ADR must make the decision understandable to future engineers and future AI agents.

---

# 7. When an ADR Is Required

An ADR SHOULD be created when a decision affects:

- architecture boundaries
- public contracts
- database design
- service decomposition
- shared libraries
- security model
- authentication strategy
- authorization strategy
- deployment model
- observability architecture
- rollback strategy
- platform dependency
- major third-party dependency
- compliance-relevant behavior
- long-term maintainability
- cross-team technical ownership
- irreversible migration
- high-risk or critical-risk implementation

An ADR MAY be unnecessary for:

- small bug fixes
- simple documentation updates
- local refactoring with no architecture impact
- test-only improvements
- reversible low-risk implementation details

---

# 8. ADR Status Values

Use one of the following status values.

| Status       | Meaning                                   |
| ------------ | ----------------------------------------- |
| Proposed     | Decision is drafted but not approved      |
| Accepted     | Decision is approved and active           |
| Superseded   | Replaced by a newer ADR                   |
| Deprecated   | No longer recommended but may still exist |
| Rejected     | Considered and not accepted               |
| Deferred     | Decision postponed                        |
| Under Review | Decision is being re-evaluated            |

---

# 9. ADR Naming Convention

ADR files SHOULD use a consistent naming convention.

Recommended format:

```text id="d156u9"
ADR-0001-short-decision-title.md
ADR-0002-use-postgresql-for-transactional-store.md
ADR-0003-adopt-opentelemetry-for-distributed-tracing.md
```

File naming rules:

```text id="z4exhh"
[ ] Use sequential number.
[ ] Use lowercase kebab-case title.
[ ] Keep title short and searchable.
[ ] Do not rename accepted ADRs unless governance permits.
[ ] Supersede instead of rewriting history.
```

---

# 10. ADR Workflow

The standard ADR workflow contains ten steps.

```text id="gp0irr"
Step 1  — Identify Decision Need
Step 2  — Define Problem and Context
Step 3  — Identify Constraints
Step 4  — List Options Considered
Step 5  — Evaluate Trade-offs
Step 6  — Record Decision
Step 7  — Record Consequences
Step 8  — Review Security and Operations Impact
Step 9  — Record Approval and Review Date
Step 10 — Link ADR to Implementation
```

Workflow diagram:

```text id="y6a9tw"
Decision Need
    ↓
Problem / Context
    ↓
Constraints
    ↓
Options
    ↓
Trade-offs
    ↓
Decision
    ↓
Consequences
    ↓
Security / Operations Impact
    ↓
Approval / Review Date
    ↓
Implementation Link
```

---

# 11. Full ADR Template

Use this template for significant architecture decisions.

```md id="xfnv9m"
# ADR-0000 — Decision Title

## Status

Proposed / Accepted / Superseded / Deprecated / Rejected / Deferred / Under Review

## Date

YYYY-MM-DD

## Owner

Name / Team

## Reviewers

-

## Related Documents

-

---

## 1. Context

Describe the situation that requires a decision.

Include:

- current system state
- problem
- business drivers
- technical drivers
- security drivers
- operational drivers
- compliance drivers where relevant

---

## 2. Problem Statement

What specific problem must be solved?

---

## 3. Decision Drivers

-
-
-

---

## 4. Constraints

Technical constraints:

-

Business constraints:

-

Security constraints:

-

Operational constraints:

-

Compliance constraints:

-

---

## 5. Options Considered

| Option   | Description | Pros | Cons |
| -------- | ----------- | ---- | ---- |
| Option A |             |      |      |
| Option B |             |      |      |
| Option C |             |      |      |

---

## 6. Decision

We will:

-

---

## 7. Rationale

Why this decision was selected:

-

Why alternatives were not selected:

-

---

## 8. Consequences

Positive consequences:

-

Negative consequences:

-

Neutral consequences:

-

Unknowns:

-

---

## 9. Security Review

Security impact:

- Yes / No / Unknown

Security considerations:

-

Residual security risk:

-

Required security approval:

-

---

## 10. Compliance Review

Compliance impact:

- Yes / No / Unknown

Compliance considerations:

-

Evidence required:

-

Required compliance approval:

-

---

## 11. Operations Review

Deployment impact:

-

Observability impact:

-

Rollback / recovery impact:

-

Incident readiness impact:

-

---

## 12. Performance Review

Performance impact:

-

Scalability impact:

-

Evidence or assumptions:

-

---

## 13. Compatibility Review

Backward compatibility:

-

Migration path:

-

External consumer impact:

-

---

## 14. Risks

| Risk | Level | Mitigation | Owner |
| ---- | ----- | ---------- | ----- |
|      |       |            |       |

---

## 15. Assumptions

| Assumption | Impact if Wrong | How to Verify |
| ---------- | --------------- | ------------- |
|            |                 |               |

---

## 16. Implementation Notes

Implementation steps:

-

Sequencing:

-

Dependencies:

-

Testing strategy:

-

---

## 17. Decision Review

Review date:

-

Review trigger:

-

Superseded by:

-

---

## 18. Approval

Decision owner:

-

Approved by:

-

Approval date:

-

Conditions:

-
```

---

# 12. Compact ADR Template

Use this template for smaller architecture decisions.

```md id="0cnsq3"
# ADR-0000 — Decision Title

## Status

Proposed / Accepted / Superseded / Deprecated / Rejected / Deferred / Under Review

## Date

YYYY-MM-DD

## Owner

Name / Team

## Context

## Decision

## Options Considered

## Consequences

## Risks

## Review Date
```

Compact ADRs MUST still include rationale and consequences.

---

# 13. Section Guidance

## 13.1 Status

Status identifies the lifecycle state of the decision.

Example:

```text id="d71yav"
Status: Accepted
```

Do not mark as accepted unless approval is actually given.

---

## 13.2 Context

Context explains why the decision exists.

Good context includes facts and constraints.

Bad context:

```text id="y9l579"
We need a better system.
```

Good context:

```text id="nn0uhh"
The current API service performs payment status polling synchronously during user checkout, causing user-facing latency and timeout risk. The team needs an asynchronous integration model that preserves payment status correctness and improves checkout reliability.
```

---

## 13.3 Problem Statement

The problem statement should be narrow and specific.

Example:

```text id="yqoaiq"
How should payment status updates be processed so that checkout remains responsive while payment state remains correct and auditable?
```

---

## 13.4 Decision Drivers

Decision drivers explain what matters most.

Examples:

```text id="iox426"
Reliability
Auditability
Rollback safety
Low operational complexity
Security boundary preservation
Backward compatibility
Team familiarity
Cost control
Latency reduction
Compliance evidence
```

---

## 13.5 Constraints

Constraints may include:

- time
- budget
- staffing
- platform limits
- regulatory obligations
- data residency
- existing contracts
- operational maturity
- latency limits
- security policy
- legacy compatibility

---

## 13.6 Options Considered

At least two options SHOULD be considered for meaningful decisions.

Each option should include:

- description
- benefits
- drawbacks
- risk
- implementation cost
- operational impact

---

## 13.7 Decision

The decision should be direct.

Example:

```text id="o8vj25"
We will process payment status updates asynchronously using a durable queue and idempotent worker, while keeping checkout response synchronous only for initial payment intent creation.
```

---

## 13.8 Rationale

Rationale explains why the selected option is better for the context.

Rationale should not be marketing language.

It should connect to decision drivers.

---

## 13.9 Consequences

Consequences should include both benefits and trade-offs.

Example:

```text id="upnt1i"
Positive:
- Checkout latency is reduced.
- Payment processing becomes retryable.
- Audit trail improves.

Negative:
- More operational complexity.
- Queue monitoring is required.
- Eventual consistency must be handled in UI.

Unknown:
- Initial queue throughput under peak campaign traffic requires measurement.
```

---

# 14. ADR Review Checklist

Before accepting an ADR, confirm:

```text id="tktvn4"
[ ] Decision need is clear.
[ ] Context is specific.
[ ] Problem statement is narrow.
[ ] Decision drivers are listed.
[ ] Constraints are identified.
[ ] Multiple options were considered where practical.
[ ] Selected decision is explicit.
[ ] Rationale is evidence-based.
[ ] Alternatives rejected are explained.
[ ] Positive consequences are listed.
[ ] Negative consequences are listed.
[ ] Security impact reviewed.
[ ] Compliance impact reviewed where relevant.
[ ] Operations impact reviewed.
[ ] Performance impact reviewed where relevant.
[ ] Compatibility impact reviewed.
[ ] Risks are recorded.
[ ] Assumptions are recorded.
[ ] Review date or trigger is defined.
[ ] Approval status is accurate.
```

---

# 15. ADR by Risk Level

## 15.1 Low Risk

Examples:

- minor internal implementation choice
- local structure decision

ADR may be unnecessary.

If created, compact ADR is acceptable.

---

## 15.2 Medium Risk

Examples:

- adopting internal library
- changing module boundary
- choosing new testing strategy
- changing non-critical integration pattern

Expected ADR depth:

```text id="x90brn"
[ ] Context
[ ] Decision
[ ] Options considered
[ ] Consequences
[ ] Risks
[ ] Review date
```

---

## 15.3 High Risk

Examples:

- public API architecture
- authentication model
- authorization model
- database architecture
- service decomposition
- event-driven integration
- production deployment strategy

Expected ADR depth:

```text id="m3gqra"
[ ] Full ADR template
[ ] Security review
[ ] Operations review
[ ] Compatibility review
[ ] Migration path
[ ] Approval record
```

---

## 15.4 Critical Risk

Examples:

- identity platform migration
- payment architecture
- regulated data architecture
- encryption key architecture
- production-wide infrastructure architecture
- irreversible data migration strategy

Expected ADR depth:

```text id="tu6l2f"
[ ] Full ADR template
[ ] Formal risk review
[ ] Security approval
[ ] Compliance review
[ ] Operations approval
[ ] Rollback or recovery strategy
[ ] Incident readiness
[ ] Audit evidence
```

AI Coding Agents MUST NOT independently accept critical-risk ADRs.

---

# 16. ADR Governance Rules

## 16.1 Preserve Decision History

Accepted ADRs SHOULD NOT be rewritten to hide past decisions.

If a decision changes, create a new ADR that supersedes the old ADR.

---

## 16.2 Superseding ADRs

When superseding an ADR, update both documents.

Old ADR:

```text id="5er83o"
Status: Superseded by ADR-0007
```

New ADR:

```text id="7x90p7"
Supersedes: ADR-0003
```

---

## 16.3 Approval Integrity

Do not mark an ADR accepted unless the appropriate decision owner approved it.

AI Coding Agents may draft ADRs but MUST NOT fabricate approval.

---

## 16.4 ADR Location

Recommended location:

```text id="i7eysm"
docs/adr/
architecture/adr/
decision-records/
```

The project should use one consistent ADR location.

---

# 17. AI Agent ADR Rules

AI Coding Agents MUST follow these rules.

```text id="vpaczi"
[ ] Do not invent architecture history.
[ ] Do not mark proposed decisions as accepted.
[ ] Do not fabricate approval.
[ ] Do not omit alternatives.
[ ] Do not hide trade-offs.
[ ] Do not claim compliance approval.
[ ] Do not ignore security impact.
[ ] Do not ignore operations impact.
[ ] Do not treat assumptions as facts.
[ ] Do not overwrite existing ADRs without reason.
```

AI Coding Agents SHOULD:

```text id="4w1j1d"
[ ] Recommend ADR when architecture changes.
[ ] Draft ADR using project context.
[ ] Link ADR to implementation.
[ ] Identify risks and assumptions.
[ ] Preserve decision history.
[ ] Recommend human review for high-risk decisions.
```

---

# 18. ADR Anti-Patterns

## 18.1 Decision Without Context

Bad:

```text id="o5j7lq"
Use Kafka.
```

Good:

```text id="j79rq9"
Use Kafka for durable event streaming because the system requires ordered processing, replay capability, and independent consumers across payment, notification, and audit workflows.
```

---

## 18.2 No Alternatives

Bad:

```text id="w0x62u"
Decision made without considering alternatives.
```

Good:

```text id="qkrx0i"
Compared synchronous API calls, database polling, message queue, and event stream before selecting durable queue.
```

---

## 18.3 Hidden Trade-Offs

Bad:

```text id="srvdec"
This improves scalability.
```

Good:

```text id="w2svuf"
This improves scalability but adds queue operations, retry handling, dead-letter monitoring, and eventual consistency.
```

---

## 18.4 Fake Approval

Bad:

```text id="xg53zl"
Status: Accepted
Approved by: Architecture Board
```

when no approval occurred.

Good:

```text id="moyxux"
Status: Proposed
Approval required from Architecture Board.
```

---

## 18.5 ADR as Sales Pitch

Bad:

```text id="p8kq56"
This is a world-class modern architecture.
```

Good:

```text id="eb0jov"
This architecture reduces checkout latency and improves retryability, with the trade-off of additional operational complexity.
```

---

## 18.6 Rewriting History

Bad:

```text id="u0wnz7"
Edit old accepted ADR to make it appear the team always chose the new direction.
```

Good:

```text id="2zhvhj"
Create a new ADR that supersedes the old decision and explains why the decision changed.
```

---

# 19. Examples

## 19.1 Example — Medium-Risk ADR

```md id="1iit3t"
# ADR-0004 — Use Feature Flags for Risky UI Releases

## Status

Accepted

## Date

2026-01-01

## Owner

Frontend Platform Team

## Context

The team frequently releases dashboard UI changes that affect different user groups. Several prior releases required emergency fixes because behavior could not be disabled without redeploying.

## Problem Statement

How should risky dashboard UI behavior be released so that it can be disabled quickly if problems occur?

## Options Considered

| Option                  | Pros                          | Cons                               |
| ----------------------- | ----------------------------- | ---------------------------------- |
| Direct deployment       | Simple                        | Requires redeploy to disable       |
| Feature flag            | Fast rollback, staged rollout | Requires flag lifecycle management |
| Separate branch release | Isolated                      | Operationally heavy                |

## Decision

Use feature flags for risky dashboard UI behavior.

## Consequences

Positive:

- Faster rollback
- Staged rollout possible

Negative:

- Flags require ownership and cleanup
- Both old and new paths must be tested

## Review Date

2026-04-01
```

---

## 19.2 Example — High-Risk ADR

```md id="xn1cr2"
# ADR-0008 — Enforce Authorization in Backend Services

## Status

Proposed

## Date

2026-01-01

## Owner

Platform Security Team

## Context

Several frontend applications hide restricted actions in the UI, but backend endpoints do not consistently enforce object-level authorization. This creates risk that users can access restricted data by calling APIs directly.

## Problem Statement

Where should authorization be enforced for protected business operations?

## Decision Drivers

- Security
- Consistency
- Auditability
- Testability
- Defense in depth

## Options Considered

| Option                        | Pros                           | Cons                               |
| ----------------------------- | ------------------------------ | ---------------------------------- |
| UI-only authorization         | Simple frontend implementation | Not secure                         |
| Middleware-only authorization | Centralized                    | May not handle object-level rules  |
| Service-layer authorization   | Close to business logic        | Requires consistent implementation |
| Policy engine                 | Central policy model           | Adds operational complexity        |

## Decision

Enforce authorization server-side in the service layer, with route middleware for authentication and coarse access checks.

## Rationale

Service-layer authorization provides access to business objects and user context needed for object-level decisions. Middleware remains useful for authentication and coarse route protection.

## Consequences

Positive:

- Stronger access control
- Easier authorization tests
- Reduced reliance on UI hiding

Negative:

- Requires service-layer refactoring
- Requires consistent policy patterns
- Requires migration of existing endpoints

## Security Review

Security impact:

- High

Residual security risk:

- Existing endpoints must be audited.

Required security approval:

- Yes

## Operations Review

Deployment impact:

- High-risk rollout because access behavior changes.

Rollback / recovery impact:

- Rollback may reintroduce weaker authorization.

## Review Date

2026-03-01
```

---

# 20. ADR Evidence Register

For high-risk and critical-risk architecture decisions, maintain evidence.

```text id="7a81qf"
ADR Evidence Register

ADR:
Decision:
Status:
Owner:
Reviewers:
Context evidence:
Options evidence:
Security review:
Compliance review:
Operations review:
Approval:
Risks:
Assumptions:
Review date:
Related implementation:
```

Example:

```text id="1rt4by"
ADR: ADR-0008
Decision: Enforce authorization in backend services
Status: Proposed
Owner: Platform Security Team
Reviewers: Architecture Board, Security Team
Context evidence:
- Existing endpoint audit finding
Security review:
- High security impact
Operations review:
- Rollback may reintroduce weak authorization
Approval:
- Pending
Related implementation:
- Admin API authorization migration
```

---

# 21. ADR Metrics

Organizations SHOULD track:

- ADR count by status
- accepted ADRs
- proposed ADRs awaiting review
- superseded ADRs
- high-risk decisions without ADR
- ADRs without review date
- ADRs without alternatives
- ADRs without consequences
- ADRs without owner
- architecture drift from accepted ADRs
- incidents linked to missing ADRs
- AI-generated ADR correction rate
- ADRs with missing approval evidence

---

# 22. Audit Criteria

An auditor SHOULD be able to confirm:

- significant decisions have ADRs
- ADR status is accurate
- decision context is specific
- alternatives were considered
- rationale is documented
- consequences are documented
- risks are recorded
- assumptions are disclosed
- security impact is reviewed where relevant
- operations impact is reviewed where relevant
- approval is not fabricated
- superseded ADRs preserve history
- review date or review trigger exists

---

# 23. Relationship to Other EAIES Documents

This document builds on:

```text id="r1fged"
Volume-VI-Templates-Checklists-Playbooks/README.md
Volume-VI-Templates-Checklists-Playbooks/01-Final-Report-Template.md
Volume-VI-Templates-Checklists-Playbooks/02-Code-Review-Checklist.md
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
```

It supports architecture governance from:

```text id="px6nrb"
Volume-I-Governance/01-Governance-Model.md
Volume-I-Governance/03-Engineering-Gates.md
Volume-I-Governance/04-Risk-Based-Governance.md
```

It operationalizes architecture review from:

```text id="9ghju5"
Volume-III-Engineering/01-Architecture-Review.md
```

It supports security and compliance review from:

```text id="fk1inq"
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-IV-Security-Risk-Compliance/04-Compliance-Mapping.md
```

It supports operations planning from:

```text id="lmc9ue"
Volume-V-Operations/01-Deployment-Safety.md
Volume-V-Operations/02-Observability.md
Volume-V-Operations/03-Rollback-Plan.md
Volume-V-Operations/04-Incident-Response.md
```

It is followed by:

```text id="e5yy9h"
Volume-VII-Multi-Agent/README.md
```

---

# 24. Summary

The ADR Template preserves important architecture decisions so that future teams and AI agents understand the system’s design intent.

The essential rules are:

```text id="a5v14k"
Record important architecture decisions.
Explain context.
Define the problem.
List options.
Explain the selected decision.
Record trade-offs.
Review security and operations impact.
Record risks and assumptions.
Do not fabricate approval.
Preserve decision history.
```

An ADR is not bureaucracy.

An ADR is long-term engineering memory.

---

# 25. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 26. Volume VI Completion Note

This document completes the Templates, Checklists & Playbooks set:

```text id="mpsrwd"
Volume-VI-Templates-Checklists-Playbooks/README.md
Volume-VI-Templates-Checklists-Playbooks/01-Final-Report-Template.md
Volume-VI-Templates-Checklists-Playbooks/02-Code-Review-Checklist.md
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
Volume-VI-Templates-Checklists-Playbooks/04-ADR-Template.md
```

After saving this file, continue with:

```text id="d7x8ip"
Volume-VII-Multi-Agent/README.md
```

Volume VII defines multi-agent protocols, agent roles, handoff rules, verification agent responsibilities, and enterprise workflows for coordinated AI engineering.
