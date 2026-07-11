# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume III — Enterprise Software Engineering Standards

---

## Document Metadata

| Field             | Value                                                                                                                  |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-ENG-README                                                                                                       |
| Document Name     | Enterprise Software Engineering Standards Overview                                                                     |
| Version           | 3.0 Draft                                                                                                              |
| Status            | Normative                                                                                                              |
| Classification    | Enterprise Engineering Standard                                                                                        |
| Owner             | Engineering Governance Board                                                                                           |
| Review Cycle      | Quarterly                                                                                                              |
| Applies To        | AI Coding Agents, Software Engineers, Architects, QA, DevOps, SRE                                                      |
| Related Documents | EAIES-GOV-001, EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-001, EAIES-AOS-002, EAIES-AOS-003, EAIES-AOS-004 |

---

# 1. Executive Summary

Volume III defines the enterprise software engineering standards that govern how software should be designed, changed, tested, and optimized when humans and AI Coding Agents work together.

Volume I defines governance.

Volume II defines how AI Coding Agents operate.

Volume III defines how software engineering work itself must be performed.

This volume establishes standards for:

- architecture review
- code modification
- testing
- performance engineering
- maintainability
- compatibility
- engineering quality
- technical decision-making

The central rule of this volume is:

```text
Software changes must be architecturally sound, minimally scoped, tested, maintainable, and production-aware.
```

---

# 2. Purpose

The purpose of Volume III is to ensure that all AI-assisted and human-performed engineering work follows consistent engineering discipline.

This volume helps prevent:

- fragile architecture
- unsafe code changes
- untested behavior
- broad refactors without control
- broken public APIs
- performance regressions
- hidden technical debt
- unmaintainable AI-generated code
- behavior changes without verification
- production incidents caused by poor engineering practice

Volume III converts the principles from Volume I and the agent workflow from Volume II into concrete engineering standards.

---

# 3. Scope

This volume applies to all engineering work involving:

- application code
- service code
- frontend code
- backend code
- API code
- domain logic
- shared libraries
- test code
- build logic
- performance-sensitive code
- database access code
- framework integration code
- AI-generated code
- refactoring
- bug fixes
- feature development

This volume applies to:

- AI Coding Agents
- Software Engineers
- Technical Leads
- Architects
- QA Engineers
- Engineering Managers
- Platform Engineers
- DevOps Engineers
- SRE Teams
- Code Reviewers
- Internal Audit Teams

---

# 4. Core Engineering Philosophy

Enterprise software engineering under EAIES follows eight core ideas.

---

## 4.1 Architecture Before Implementation

Implementation must fit the architecture.

A change should be made in the correct layer, module, service, or boundary.

AI Coding Agents MUST NOT guess architecture from filenames alone.

---

## 4.2 Code Changes Must Be Intentional

Every code change must have a reason.

Every changed file should map to the task objective.

Unrelated changes increase risk and reduce auditability.

---

## 4.3 Behavior Changes Require Tests

When behavior changes, tests SHOULD be added or updated.

If tests cannot be added, the reason MUST be reported.

---

## 4.4 Maintainability Is a First-Class Requirement

Code should be understandable by future humans and AI agents.

Maintainability includes:

- clear structure
- readable naming
- simple control flow
- low coupling
- high cohesion
- explicit behavior
- minimal hidden state

---

## 4.5 Public Contracts Must Be Protected

Public interfaces must not be changed casually.

Public contracts include:

- APIs
- SDK methods
- CLI commands
- database schemas
- event payloads
- queue messages
- configuration keys
- environment variables
- serialized data formats

---

## 4.6 Performance Must Be Purposeful

Performance work should be guided by evidence, risk, and system behavior.

Optimization must not compromise correctness, security, or maintainability.

---

## 4.7 AI-Generated Code Requires Engineering Review

AI-generated code may be useful, but it is not automatically correct.

It must be inspected, tested, reviewed, and verified.

---

## 4.8 Engineering Quality Must Be Auditable

A reviewer or auditor should be able to determine:

- why the change was made
- what files changed
- what behavior changed
- what tests were run
- what risks remain
- what assumptions were made

---

# 5. Volume III Document Structure

Volume III contains the following documents.

```text
Volume-III-Engineering/
│
├── README.md
├── 01-Architecture-Review.md
├── 02-Code-Modification-Policy.md
├── 03-Testing-Standard.md
└── 04-Performance-Engineering.md
```

---

# 6. Document Map

## 6.1 01-Architecture-Review.md

Defines how architecture must be reviewed before implementation.

Covers:

- system context
- layer selection
- module boundaries
- dependency direction
- coupling and cohesion
- public API impact
- data model impact
- integration boundaries
- architecture decision records
- anti-patterns
- architecture gate criteria

This document prevents AI agents from fixing problems in the wrong layer.

---

## 6.2 02-Code-Modification-Policy.md

Defines how code may be safely modified.

Covers:

- code change scope
- file ownership
- public API modification
- backward compatibility
- error handling
- comments
- naming
- refactoring control
- generated files
- dependency changes
- review expectations

This document prevents unsafe, broad, or unreviewable code changes.

---

## 6.3 03-Testing-Standard.md

Defines the enterprise testing standard for AI-assisted software engineering.

Covers:

- unit testing
- integration testing
- regression testing
- end-to-end testing
- test discovery
- test design
- edge cases
- test maintenance
- test reporting
- when tests must be added
- when tests cannot be run
- evidence-based test reporting

This document ensures behavior changes are verified with appropriate test coverage.

---

## 6.4 04-Performance-Engineering.md

Defines how performance-sensitive changes must be analyzed and verified.

Covers:

- performance risk
- hot paths
- algorithmic complexity
- database query performance
- N+1 query risk
- memory usage
- network round trips
- caching
- pagination
- batching
- benchmarks
- performance reporting

This document prevents performance regressions and premature optimization.

---

# 7. When Volume III Must Be Used

Volume III MUST be used whenever the task involves:

- modifying production-intended code
- changing architecture
- changing shared logic
- changing public APIs
- changing database access logic
- changing validation logic
- changing business rules
- changing security-sensitive logic
- changing performance-sensitive code
- refactoring
- adding features
- fixing bugs
- adding or updating tests
- optimizing code
- reviewing AI-generated code

Volume III SHOULD be used for any non-trivial engineering task.

---

# 8. Engineering Quality Model

EAIES defines engineering quality as a multidimensional model.

```text
Engineering Quality =
Correctness
× Maintainability
× Security
× Reliability
× Testability
× Observability
× Operability
× Performance
```

A serious weakness in one dimension can undermine the quality of the whole system.

---

## 8.1 Correctness

Correctness means the system behaves according to requirements.

Indicators:

- expected behavior is implemented
- edge cases are handled
- tests pass
- regressions are avoided
- business rules are respected

---

## 8.2 Maintainability

Maintainability means the system can be safely changed over time.

Indicators:

- clear structure
- simple logic
- readable names
- low coupling
- high cohesion
- minimal duplication
- understandable tests

---

## 8.3 Security

Security means the system protects users, data, credentials, and operations.

Indicators:

- input validation
- authorization checks
- secure defaults
- protected secrets
- safe logging
- dependency awareness

---

## 8.4 Reliability

Reliability means the system behaves acceptably under failure conditions.

Indicators:

- clear error handling
- timeouts
- bounded retries
- idempotency
- graceful degradation
- no silent failures

---

## 8.5 Testability

Testability means the behavior can be verified efficiently and repeatedly.

Indicators:

- deterministic tests
- clear interfaces
- mockable dependencies
- testable units
- meaningful assertions
- reproducible failures

---

## 8.6 Observability

Observability means the system can be understood from external signals.

Indicators:

- logs
- metrics
- traces
- correlation IDs
- health checks
- actionable errors

---

## 8.7 Operability

Operability means the system can be deployed, monitored, maintained, and recovered.

Indicators:

- deployment procedure
- rollback path
- runbooks
- alerting
- dashboards
- incident playbooks

---

## 8.8 Performance

Performance means the system uses resources efficiently while preserving correctness.

Indicators:

- acceptable latency
- acceptable throughput
- bounded memory usage
- efficient database access
- controlled I/O
- no unbounded loops

---

# 9. Architecture-to-Code Alignment

Every implementation should align with the system architecture.

The AI Coding Agent or engineer SHOULD determine whether the change belongs in:

```text
UI Layer
API Layer
Application Layer
Domain Layer
Service Layer
Repository Layer
Infrastructure Layer
Data Layer
Shared Utility Layer
Configuration Layer
Test Layer
CI/CD Layer
Documentation Layer
```

The selected layer must be justified when the task is non-trivial.

---

# 10. Standard Engineering Workflow

For non-trivial engineering tasks, Volume III uses the following workflow.

```text
Requirement
    ↓
Architecture Review
    ↓
Risk Classification
    ↓
Code Modification Plan
    ↓
Test Plan
    ↓
Minimal Safe Implementation
    ↓
Verification
    ↓
Performance / Security / Compatibility Review
    ↓
Final Report
```

This workflow is compatible with Volume II AI Agent Workflow and Volume I Engineering Gates.

---

# 11. Engineering Gate Alignment

Volume III maps to the EAIES Engineering Gates as follows.

| Engineering Gate    | Volume III Responsibility                        |
| ------------------- | ------------------------------------------------ |
| Requirements Gate   | Confirm behavior and non-goals                   |
| Architecture Gate   | Confirm correct layer and boundaries             |
| Risk Gate           | Identify technical blast radius                  |
| Implementation Gate | Ensure focused code modification                 |
| Verification Gate   | Ensure tests and checks support claims           |
| Deployment Gate     | Identify release and rollback implications       |
| Reporting Gate      | Report changes, evidence, assumptions, and risks |

---

# 12. Risk-Based Engineering Depth

The depth of engineering review depends on risk level.

| Risk Level | Required Engineering Depth                                                         |
| ---------- | ---------------------------------------------------------------------------------- |
| Low        | Focused change, basic inspection, concise report                                   |
| Medium     | Architecture inspection, tests, verification evidence                              |
| High       | Full architecture review, call-site review, regression tests, compatibility review |
| Critical   | Formal review, approval, rollback planning, staged release, audit evidence         |

---

## 12.1 Low-Risk Engineering Work

Examples:

- documentation edits
- comments
- formatting of isolated files
- test name corrections

Required controls:

- inspect target file
- make focused change
- verify no production behavior changed
- report clearly

---

## 12.2 Medium-Risk Engineering Work

Examples:

- local bug fix
- validation change
- isolated feature behavior
- component behavior update

Required controls:

- inspect relevant source files
- inspect tests
- add or update tests where behavior changed
- run relevant verification
- report assumptions

---

## 12.3 High-Risk Engineering Work

Examples:

- shared utility changes
- public API changes
- authentication logic
- authorization logic
- data access logic
- dependency upgrades
- CI/CD logic

Required controls:

- architecture review
- call-site review
- security or data review where relevant
- regression tests
- compatibility assessment
- deployment and rollback notes

---

## 12.4 Critical-Risk Engineering Work

Examples:

- destructive database migration
- permission model redesign
- production infrastructure change
- secrets management change
- irreversible data transformation

Required controls:

- formal architecture review
- formal risk review
- approval record
- rollback or recovery plan
- staging validation where available
- post-deployment verification plan
- audit record

---

# 13. Code Quality Requirements

AI Coding Agents and engineers SHOULD write code that is:

- simple
- explicit
- readable
- testable
- maintainable
- secure
- compatible
- observable where relevant
- aligned with existing style
- limited to the task objective

Code SHOULD NOT be:

- clever without reason
- overly abstract
- tightly coupled
- silently failing
- dependent on hidden global state
- difficult to test
- inconsistent with project patterns
- broader than the task requires

---

# 14. Public API Protection

Public APIs require special care.

Public API changes may affect:

- internal clients
- external clients
- SDKs
- mobile apps
- web apps
- integrations
- documentation
- tests
- analytics
- compliance
- deployment plans

AI Coding Agents MUST NOT change public API behavior without:

- identifying consumers where possible
- checking call sites
- documenting compatibility impact
- adding or updating tests
- reporting migration considerations
- recommending review for high-risk changes

---

# 15. Refactoring Governance

Refactoring is allowed only when it is controlled.

Refactoring SHOULD:

- have a clear scope
- preserve behavior
- be reviewed separately when large
- include tests or regression verification
- avoid unrelated feature changes
- improve maintainability

Refactoring MUST NOT be used to hide behavior changes.

---

# 16. Testing Expectations

When behavior changes, tests SHOULD be added or updated.

Testing should cover:

- happy path
- edge cases
- failure path
- regression case
- authorization path where relevant
- invalid input where relevant
- compatibility behavior where relevant

If tests are not added, the final report MUST explain why.

---

# 17. Performance Expectations

Performance-sensitive code SHOULD be reviewed for:

- hot-path impact
- algorithmic complexity
- memory usage
- database query count
- N+1 query risk
- network round trips
- payload size
- caching behavior
- pagination
- batching
- concurrency limits

Performance optimization should be evidence-based.

---

# 18. AI-Generated Code Review Requirements

AI-generated code MUST be reviewed as untrusted until inspected and verified.

Review AI-generated code for:

- hallucinated APIs
- missing imports
- wrong assumptions
- unsafe defaults
- weak error handling
- security flaws
- edge case gaps
- untested behavior
- inconsistent style
- unnecessary complexity
- compatibility breaks

AI-generated code MUST NOT be merged or deployed based only on apparent plausibility.

---

# 19. Engineering Report Expectations

For non-trivial engineering tasks, reports SHOULD include:

```md
## Summary

## Architecture Impact

## Risk Classification

## Changes

## Testing / Verification

## Security Review

## Performance Review

## Compatibility Review

## Assumptions

## Risks / Follow-ups

## Confidence
```

For low-risk tasks, a shorter report MAY be used.

For high-risk or critical-risk tasks, full reporting is required.

---

# 20. Engineering Anti-Patterns

The following patterns are prohibited or strongly discouraged.

---

## 20.1 Fixing in the Wrong Layer

Changing UI logic to compensate for a domain logic bug may hide the root cause.

---

## 20.2 Broad Rewrite for Local Bug

Rewriting a module to fix one edge case increases risk.

---

## 20.3 Public API Break Without Compatibility Plan

Changing public contracts without consumer review can break downstream systems.

---

## 20.4 Test Weakening

Reducing test assertions to make tests pass hides defects.

---

## 20.5 Premature Optimization

Optimizing without evidence can reduce maintainability and introduce bugs.

---

## 20.6 Hidden Business Rule

Embedding undocumented business logic into code creates long-term risk.

---

## 20.7 Silent Exception Handling

Catching errors without meaningful handling hides failures.

---

## 20.8 Over-Abstracted AI Code

AI-generated abstractions may look elegant but create unnecessary complexity.

---

## 20.9 Unreviewed Dependency Change

Dependency updates can introduce hidden breaking changes.

---

## 20.10 Ignoring Edge Cases

A change that handles only the happy path is incomplete when edge cases are relevant.

---

# 21. Standard Engineering Checklist

Before completing non-trivial engineering work, confirm:

```text
[ ] Objective is clear.
[ ] Correct layer was identified.
[ ] Relevant files were inspected.
[ ] Call sites were checked where needed.
[ ] Public API impact was assessed.
[ ] Data impact was assessed.
[ ] Security impact was assessed.
[ ] Performance impact was assessed.
[ ] Implementation is minimal and focused.
[ ] Tests were added or updated where behavior changed.
[ ] Verification was run where possible.
[ ] Edge cases were considered.
[ ] Final diff was reviewed.
[ ] Assumptions were documented.
[ ] Risks were disclosed.
[ ] Report includes evidence.
```

---

# 22. Engineering Metrics

Organizations SHOULD track:

- change failure rate
- escaped defect rate
- review rejection rate
- test coverage trend
- regression defect count
- public API break incidents
- performance regression incidents
- technical debt trend
- refactor success rate
- mean time to recovery
- AI-generated code correction rate
- unsupported AI claim rate
- post-deployment defect rate

---

# 23. Audit Criteria

An auditor SHOULD be able to verify:

- architecture impact was reviewed
- changed files matched the objective
- public API impact was assessed
- data impact was assessed
- security impact was assessed
- tests were added or updated where appropriate
- verification evidence exists
- assumptions were disclosed
- risks were disclosed
- performance impact was considered
- final report matches actual changes
- no unrelated files were modified
- no unsupported AI claims were made

---

# 24. Relationship to Previous Volumes

Volume III builds on Volume I:

```text
Volume-I-Governance/01-Governance-Model.md
Volume-I-Governance/02-Core-Principles.md
Volume-I-Governance/03-Engineering-Gates.md
Volume-I-Governance/04-Risk-Based-Governance.md
```

Volume III also builds on Volume II:

```text
Volume-II-Agent-Operating-System/01-Agent-Workflow.md
Volume-II-Agent-Operating-System/02-Inspect-Before-Change.md
Volume-II-Agent-Operating-System/03-Minimal-Safe-Diff.md
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
```

Volume I answers:

```text
What governs the work?
```

Volume II answers:

```text
How must the AI Agent operate?
```

Volume III answers:

```text
How must the engineering work itself be designed, changed, tested, and reviewed?
```

---

# 25. Relationship to Later Volumes

Volume III is expanded by later volumes.

```text
Volume-IV-Security-Risk-Compliance/
```

Defines secure coding, OWASP controls, secret management, compliance mapping, and software supply chain security.

```text
Volume-V-Operations/
```

Defines deployment safety, observability, rollback, and incident response.

```text
Volume-VI-Templates-Checklists-Playbooks/
```

Defines reusable templates, checklists, reports, ADRs, and production readiness documents.

```text
Volume-VII-Multi-Agent/
```

Defines how multiple AI agents collaborate, hand off work, verify each other, and avoid conflicting actions.

---

# 26. Recommended Reading Order

Read Volume III in this order:

```text
README.md
    ↓
01-Architecture-Review.md
    ↓
02-Code-Modification-Policy.md
    ↓
03-Testing-Standard.md
    ↓
04-Performance-Engineering.md
```

---

# 27. Volume III Completion Criteria

Volume III is complete when the following documents exist and are approved:

```text
[ ] README.md
[ ] 01-Architecture-Review.md
[ ] 02-Code-Modification-Policy.md
[ ] 03-Testing-Standard.md
[ ] 04-Performance-Engineering.md
```

Each document must include:

- executive summary
- purpose
- scope
- normative requirements
- engineering rules
- standard operating procedures
- checklists
- anti-patterns
- examples
- metrics
- audit criteria
- revision history

---

# 28. Summary

Volume III defines enterprise software engineering standards for AI-assisted development.

Its core message is:

```text
Good AI-assisted engineering is still engineering.
```

AI Coding Agents and engineers must:

- respect architecture
- modify code intentionally
- preserve compatibility
- add or update tests for changed behavior
- avoid unnecessary refactoring
- consider performance impact
- report evidence
- keep changes maintainable and reviewable

This volume ensures that AI-assisted development produces software that is not only fast to generate, but safe to maintain and reliable to operate.

---

# 29. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 30. Next Document

Continue with:

```text
Volume-III-Engineering/01-Architecture-Review.md
```

This next document defines how architecture must be reviewed before AI Coding Agents or engineers modify code.
