# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume III — Enterprise Software Engineering Standards

# Chapter 1 — Architecture Review

---

## Document Metadata

| Field             | Value                                                                                                                                    |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-ENG-001                                                                                                                            |
| Document Name     | Architecture Review                                                                                                                      |
| Version           | 3.0 Draft                                                                                                                                |
| Status            | Normative                                                                                                                                |
| Classification    | Enterprise Engineering Standard                                                                                                          |
| Owner             | Engineering Governance Board                                                                                                             |
| Review Cycle      | Quarterly                                                                                                                                |
| Applies To        | AI Coding Agents, Software Engineers, Architects, Technical Leads, Engineering Teams                                                     |
| Related Documents | EAIES-GOV-001, EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-001, EAIES-AOS-002, EAIES-AOS-003, EAIES-AOS-004, EAIES-ENG-README |

---

# 1. Executive Summary

This document defines the enterprise architecture review standard for AI-assisted software engineering.

Architecture Review ensures that software changes are made in the correct layer, respect system boundaries, preserve public contracts, and do not introduce unnecessary coupling, hidden dependencies, or long-term technical debt.

AI Coding Agents must not modify code based only on local symptoms.

They must understand where the change belongs in the architecture.

The central rule is:

```text
Do not fix in the wrong layer.
Do not break boundaries.
Do not change architecture accidentally.
```

A code change may pass tests locally and still be architecturally wrong.

Architecture Review prevents local fixes from becoming system-wide problems.

---

# 2. Purpose

The purpose of this document is to define how AI Coding Agents and engineering teams review architecture before making non-trivial changes.

This standard helps prevent:

* wrong-layer fixes
* broken module boundaries
* circular dependencies
* public API breakage
* domain logic leaking into UI
* infrastructure concerns leaking into domain logic
* duplicated business rules
* hidden coupling
* fragile integration patterns
* unreviewed architecture drift
* unmaintainable AI-generated code

Architecture Review is not bureaucracy.

It is the discipline of making sure the change belongs where it is made.

---

# 3. Scope

This document applies whenever work involves:

* feature development
* bug fixes affecting behavior
* shared logic changes
* public API changes
* domain logic changes
* data model changes
* service boundary changes
* infrastructure changes
* dependency changes
* refactoring
* performance-sensitive changes
* security-sensitive changes
* AI-generated code intended for production
* changes that affect more than one module or layer

This document applies to:

* AI Coding Agents
* Software Engineers
* Technical Leads
* Architects
* Engineering Managers
* QA Engineers
* DevOps Engineers
* SRE Teams
* Security Engineers
* Internal Reviewers
* Audit Teams

For trivial documentation or isolated comment changes, lightweight architecture review MAY be sufficient.

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword             | Meaning                                                                       |
| ------------------- | ----------------------------------------------------------------------------- |
| MUST                | Mandatory requirement                                                         |
| MUST NOT            | Strict prohibition                                                            |
| SHALL               | Enterprise-level mandatory requirement                                        |
| SHALL NOT           | Enterprise-level prohibition                                                  |
| SHOULD              | Strong recommendation                                                         |
| SHOULD NOT          | Strong recommendation against                                                 |
| MAY                 | Optional practice                                                             |
| ARCHITECTURE IMPACT | Effect on system structure, boundaries, dependencies, or contracts            |
| BOUNDARY            | A separation between layers, modules, services, contexts, or responsibilities |
| CONTRACT            | An interface or behavior relied upon by consumers                             |
| COUPLING            | Degree of dependency between components                                       |
| COHESION            | Degree to which code in a module belongs together                             |

AI Coding Agents MUST distinguish between verified architecture facts, assumptions, unknowns, and risks.

---

# 5. Definitions

## 5.1 Architecture

Architecture is the structure of the software system, including:

* layers
* modules
* services
* boundaries
* dependencies
* interfaces
* data flow
* control flow
* deployment topology
* integration patterns
* ownership boundaries
* operational responsibilities

Architecture defines how parts of the system relate to one another.

---

## 5.2 Architecture Review

Architecture Review is the process of evaluating whether a proposed change fits the intended system structure and design principles.

It answers:

```text
Where should this change be made?
Why is this the correct layer?
What boundaries are affected?
What contracts are affected?
What dependencies are introduced?
What risks are created?
```

---

## 5.3 Layer

A layer is a logical level of responsibility within a system.

Common layers include:

* UI Layer
* API Layer
* Application Layer
* Domain Layer
* Service Layer
* Repository Layer
* Infrastructure Layer
* Data Layer
* Configuration Layer
* Test Layer
* CI/CD Layer

---

## 5.4 Boundary

A boundary separates responsibilities.

Boundaries may exist between:

* frontend and backend
* API and domain logic
* domain logic and infrastructure
* service and database
* internal and external systems
* public and private APIs
* trusted and untrusted input
* synchronous and asynchronous processing
* human-owned and AI-generated workflows

---

## 5.5 Contract

A contract is any behavior or interface relied upon by other code or users.

Examples:

* function signature
* API response shape
* database schema
* event payload
* queue message
* CLI command
* configuration key
* environment variable
* error response
* validation rule
* authentication behavior
* authorization behavior

Contracts must be protected unless intentionally changed.

---

# 6. Core Rule

AI Coding Agents and engineers MUST review architecture before making non-trivial changes.

This means:

```text
Understand the layer.
Understand the boundary.
Understand the dependency.
Understand the contract.
Understand the blast radius.
Then implement.
```

The agent MUST NOT fix a problem in a convenient file merely because the file is easy to edit.

---

# 7. Architecture Review Principles

## 7.1 Correct Layer First

The change should be made in the layer that owns the responsibility.

Examples:

| Problem                    | Likely Correct Layer                |
| -------------------------- | ----------------------------------- |
| Button label wrong         | UI Layer                            |
| Request validation missing | API or Application Layer            |
| Business rule incorrect    | Domain or Service Layer             |
| Query inefficient          | Repository or Data Layer            |
| External API retry missing | Infrastructure or Integration Layer |
| Permission check missing   | Authorization / Security Layer      |
| Deployment config wrong    | CI/CD or Infrastructure Layer       |

A fix in the wrong layer may hide the problem and increase future risk.

---

## 7.2 Preserve Separation of Concerns

Each module or layer should have a clear responsibility.

AI Coding Agents MUST avoid mixing:

* UI rendering with business rules
* domain logic with database details
* API controllers with complex business decisions
* infrastructure code with domain policies
* test utilities with production logic
* security checks with unrelated formatting logic

---

## 7.3 Dependency Direction Must Be Intentional

Dependencies should flow in the intended direction.

Common safe direction:

```text
UI
 ↓
API / Application
 ↓
Domain / Service
 ↓
Repository
 ↓
Infrastructure / Database
```

Architecture-specific patterns may differ, but the agent must follow the project’s existing structure.

---

## 7.4 Public Contracts Must Be Protected

Public contracts MUST NOT be changed accidentally.

Before changing a contract, inspect:

* call sites
* consumers
* tests
* documentation
* versioning expectations
* backward compatibility requirements
* deployment dependencies

---

## 7.5 High Cohesion, Low Coupling

Architecture should increase cohesion and avoid unnecessary coupling.

Good architecture keeps related logic together and unrelated logic separate.

Bad architecture spreads one responsibility across many unrelated places or makes one module depend on many unrelated modules.

---

## 7.6 Explicit Over Implicit

Architecture should favor explicit behavior over hidden behavior.

Avoid:

* magic global state
* implicit initialization order
* hidden environment assumptions
* undocumented conventions
* untracked side effects
* hidden data transformations

---

## 7.7 Reuse Must Be Earned

Do not create shared abstractions too early.

A local solution is often safer than a premature shared framework.

Shared utilities should be created only when reuse is real, stable, and understood.

---

## 7.8 Architecture Must Support Verification

A design that cannot be tested or verified creates operational risk.

Architecture should enable:

* unit testing
* integration testing
* dependency mocking
* clear interfaces
* observable failures
* safe rollback
* maintainable debugging

---

# 8. Architecture Review Workflow

Architecture Review contains ten steps.

```text
Step 1  — Identify System Context
Step 2  — Identify Correct Layer
Step 3  — Identify Boundaries
Step 4  — Identify Contracts
Step 5  — Map Dependencies
Step 6  — Assess Coupling and Cohesion
Step 7  — Assess Data Flow
Step 8  — Assess Security and Trust Boundaries
Step 9  — Assess Operational Impact
Step 10 — Decide and Document
```

Workflow diagram:

```text
System Context
    ↓
Layer Selection
    ↓
Boundary Review
    ↓
Contract Review
    ↓
Dependency Mapping
    ↓
Coupling / Cohesion
    ↓
Data Flow Review
    ↓
Security Boundary Review
    ↓
Operational Impact
    ↓
Architecture Decision
```

---

# 9. Step 1 — Identify System Context

## 9.1 Objective

Understand the part of the system affected by the task.

---

## 9.2 Required Questions

The AI Coding Agent SHOULD answer:

```text
What system or module is involved?
What user or process triggers this behavior?
What input enters the system?
What output leaves the system?
What service owns the behavior?
What downstream systems may be affected?
Is the behavior internal or public-facing?
```

---

## 9.3 System Context Template

```text
System Context

Task:
Affected system:
Affected module:
Primary user or caller:
Input:
Output:
Upstream dependencies:
Downstream dependencies:
Internal or public-facing:
Known constraints:
```

---

# 10. Step 2 — Identify Correct Layer

## 10.1 Objective

Determine where the change belongs.

---

## 10.2 Standard Layer Model

The following layer model may be used unless the project defines its own architecture.

```text
UI Layer
    ↓
API Layer
    ↓
Application Layer
    ↓
Domain Layer
    ↓
Service Layer
    ↓
Repository Layer
    ↓
Infrastructure Layer
    ↓
Data Layer
```

---

## 10.3 Layer Responsibilities

| Layer                | Responsibility                                    |
| -------------------- | ------------------------------------------------- |
| UI Layer             | Presentation, user interaction, client-side state |
| API Layer            | Request/response handling, protocol adaptation    |
| Application Layer    | Use cases, orchestration, workflow                |
| Domain Layer         | Business rules, domain models, invariants         |
| Service Layer        | Reusable business operations                      |
| Repository Layer     | Data access abstraction                           |
| Infrastructure Layer | External systems, files, network, queues, cloud   |
| Data Layer           | Schema, migrations, persistence structures        |
| Configuration Layer  | Runtime behavior, environment settings            |
| Test Layer           | Verification and regression protection            |
| CI/CD Layer          | Build, test, release, deployment automation       |

---

## 10.4 Layer Selection Questions

```text
Which layer owns this responsibility?
Is the current bug caused by this layer or a lower layer?
Would fixing here duplicate logic elsewhere?
Would fixing here bypass existing validation or security?
Would fixing here make the system harder to test?
Would fixing here break a public contract?
```

---

## 10.5 Layer Decision Template

```text
Layer Decision

Selected layer:
Reason:
Alternative layers considered:
Why alternatives were rejected:
Risk:
Required tests:
```

---

# 11. Step 3 — Identify Boundaries

## 11.1 Objective

Identify which boundaries the change touches.

---

## 11.2 Boundary Types

Boundaries include:

* module boundary
* service boundary
* API boundary
* domain boundary
* database boundary
* security boundary
* deployment boundary
* ownership boundary
* external integration boundary
* trust boundary
* AI-human responsibility boundary

---

## 11.3 Boundary Review Questions

```text
Does this change cross a module boundary?
Does this change cross a service boundary?
Does this change cross a security boundary?
Does this change cross a database boundary?
Does this change affect an external integration?
Does this change move responsibility between layers?
Does this change require another team’s ownership review?
```

---

## 11.4 Boundary Review Template

```text
Boundary Review

Boundaries affected:
Boundary owner:
Cross-boundary data:
Cross-boundary contract:
Security/trust boundary affected: Yes / No
External integration affected: Yes / No
Ownership review required: Yes / No
```

---

# 12. Step 4 — Identify Contracts

## 12.1 Objective

Identify contracts that may be affected by the change.

---

## 12.2 Contract Types

Contracts may include:

* function signature
* exported class
* API endpoint
* request schema
* response schema
* error schema
* database schema
* event payload
* queue message
* webhook payload
* CLI command
* configuration key
* environment variable
* permission behavior
* logging format
* metrics name
* file format

---

## 12.3 Contract Review Questions

```text
Is any public interface affected?
Is any serialized data affected?
Is any API response affected?
Is any database schema affected?
Is any configuration key affected?
Is any external client affected?
Is any error behavior affected?
Is compatibility preserved?
Is versioning required?
```

---

## 12.4 Contract Review Template

```text
Contract Review

Contracts affected:
Public API affected: Yes / No
Data format affected: Yes / No
Configuration affected: Yes / No
Backward compatibility:
Migration required: Yes / No
Versioning required: Yes / No
Documentation update required: Yes / No
```

---

# 13. Step 5 — Map Dependencies

## 13.1 Objective

Identify dependencies introduced, removed, or affected.

---

## 13.2 Dependency Categories

Review:

* internal imports
* external packages
* framework APIs
* shared utilities
* database tables
* schemas
* environment variables
* secrets
* queues
* caches
* storage buckets
* file paths
* network calls
* third-party APIs
* generated code
* CI/CD workflows
* deployment resources

---

## 13.3 Dependency Questions

```text
Does this introduce a new dependency?
Does this remove an existing dependency?
Does this increase coupling?
Is the dependency stable?
Is the dependency optional or required?
Can the dependency fail?
Is the dependency mocked in tests?
Does the dependency require credentials?
Does the dependency affect production?
```

---

## 13.4 Dependency Mapping Template

```text
Dependency Mapping

New dependencies:
Modified dependencies:
Removed dependencies:
Internal dependencies:
External dependencies:
Runtime dependencies:
Test dependencies:
Deployment dependencies:
Risk notes:
```

---

# 14. Step 6 — Assess Coupling and Cohesion

## 14.1 Objective

Evaluate whether the change improves or weakens system structure.

---

## 14.2 Coupling Review

High coupling may occur when:

* one module imports too many unrelated modules
* domain logic depends on infrastructure details
* UI code depends on database details
* services depend on each other cyclically
* feature logic is spread across unrelated modules
* configuration is read from many places inconsistently

---

## 14.3 Cohesion Review

Low cohesion may occur when:

* one module has unrelated responsibilities
* one function handles many unrelated use cases
* tests require excessive setup because logic is scattered
* business rules are duplicated across layers
* side effects are mixed with pure logic unnecessarily

---

## 14.4 Coupling / Cohesion Template

```text
Coupling and Cohesion Review

Coupling increased: Yes / No
Cohesion improved: Yes / No
New dependency direction:
Possible circular dependency:
Responsibility remains clear: Yes / No
Refactor needed: Yes / No
Risk:
```

---

# 15. Step 7 — Assess Data Flow

## 15.1 Objective

Understand how data moves through the system and whether the change affects data meaning, integrity, or compatibility.

---

## 15.2 Data Flow Questions

```text
Where does the data originate?
Where is the data validated?
Where is the data transformed?
Where is the data persisted?
Where is the data serialized?
Where is the data returned?
Who consumes the data?
Does the data format change?
Does the meaning of any field change?
```

---

## 15.3 Data Flow Risks

Risks include:

* data loss
* data corruption
* inconsistent validation
* duplicated transformation
* incompatible serialized format
* broken migration
* stale cached data
* incorrect analytics
* missing audit trail
* privacy exposure

---

## 15.4 Data Flow Template

```text
Data Flow Review

Input source:
Validation location:
Transformation location:
Persistence location:
Serialization format:
Consumers:
Data compatibility:
Data safety risk:
Migration required: Yes / No
```

---

# 16. Step 8 — Assess Security and Trust Boundaries

## 16.1 Objective

Determine whether the change affects trust, access, identity, or data protection.

---

## 16.2 Security Boundary Questions

```text
Does untrusted input enter here?
Is authentication required?
Is authorization required?
Are roles or permissions affected?
Are secrets accessed?
Is sensitive data logged?
Is user data exposed?
Is external input validated?
Can this change enable injection?
Can this change weaken auditability?
```

---

## 16.3 Trust Boundary Examples

Trust boundaries include:

* browser to server
* user input to backend
* public API to internal service
* internal service to database
* application to third-party service
* AI model output to tool execution
* unauthenticated to authenticated context
* user role to privileged role

---

## 16.4 Security Boundary Template

```text
Security Boundary Review

Trust boundary affected:
Authentication impact:
Authorization impact:
Input validation impact:
Sensitive data impact:
Secret handling impact:
Audit logging impact:
Security review required: Yes / No
```

---

# 17. Step 9 — Assess Operational Impact

## 17.1 Objective

Determine whether the architecture change affects deployment, observability, reliability, or operations.

---

## 17.2 Operational Questions

```text
Does this require deployment sequencing?
Does this require new environment variables?
Does this affect health checks?
Does this affect logs, metrics, or traces?
Does this affect alerts?
Does this affect rollback?
Does this affect background jobs?
Does this affect queues?
Does this affect cache invalidation?
Does this affect runbooks?
```

---

## 17.3 Operational Risk Template

```text
Operational Impact Review

Deployment impact:
Configuration impact:
Observability impact:
Reliability impact:
Rollback impact:
Runbook required: Yes / No
SRE / DevOps review required: Yes / No
```

---

# 18. Step 10 — Decide and Document

## 18.1 Objective

Make and document an architecture decision proportionate to risk.

---

## 18.2 Decision Outcomes

Architecture review may produce one of the following outcomes:

| Outcome                  | Meaning                                       |
| ------------------------ | --------------------------------------------- |
| APPROVED                 | Proposed approach fits architecture           |
| APPROVED WITH CONDITIONS | Approach may proceed if conditions are met    |
| REVISE                   | Approach needs modification                   |
| BLOCKED                  | Cannot proceed safely                         |
| ESCALATE                 | Requires architect, security, or owner review |

---

## 18.3 Architecture Decision Template

```text
Architecture Decision

Decision:
Selected approach:
Reason:
Alternatives considered:
Architecture impact:
Public contract impact:
Data impact:
Security impact:
Operational impact:
Conditions:
Approver:
```

---

# 19. Architecture Review Depth by Risk Level

## 19.1 Low Risk

Examples:

* documentation update
* isolated comment
* formatting-only change

Required review:

* confirm no architecture impact
* confirm no behavior change

---

## 19.2 Medium Risk

Examples:

* local validation update
* isolated service behavior
* component behavior change

Required review:

* identify correct layer
* inspect relevant files
* inspect tests
* check limited call sites
* report compatibility impact

---

## 19.3 High Risk

Examples:

* shared logic
* public API
* domain logic
* authentication logic
* authorization logic
* data access logic
* dependency upgrade
* infrastructure behavior

Required review:

* full layer review
* boundary review
* contract review
* call-site review
* security or data review where relevant
* regression tests
* deployment consideration

---

## 19.4 Critical Risk

Examples:

* permission model redesign
* service boundary redesign
* destructive database migration
* production infrastructure replacement
* authentication system migration
* encryption/key management change

Required review:

* formal architecture review
* ADR required
* risk owner identified
* rollback or recovery plan
* security review where relevant
* SRE/DevOps review where relevant
* approval record
* audit evidence

---

# 20. Architecture Decision Records

## 20.1 Objective

Significant architecture decisions SHOULD be documented using an ADR.

---

## 20.2 When ADR Is Required

An ADR SHOULD be created when a change:

* changes system boundaries
* introduces new service
* changes public API strategy
* changes database architecture
* introduces new infrastructure dependency
* changes authentication or authorization architecture
* changes deployment strategy
* introduces major dependency
* changes cross-team ownership
* creates long-term technical direction

---

## 20.3 ADR Template

```md
# ADR-000 — Title

## Status

Proposed / Accepted / Superseded / Deprecated

## Context

What problem are we solving?

## Decision

What decision was made?

## Alternatives Considered

What options were evaluated?

## Consequences

Positive and negative consequences.

## Risk

Architecture, security, data, operational, and compliance risks.

## Rollback / Migration

How can this decision be reversed or migrated?

## References

Related documents, issues, pull requests, standards.
```

---

# 21. Architecture Review Checklist

Before implementation, complete the relevant checklist.

```text
[ ] System context identified.
[ ] Correct layer selected.
[ ] Alternative layers considered.
[ ] Boundaries identified.
[ ] Public contracts reviewed.
[ ] Dependencies mapped.
[ ] Call sites checked where needed.
[ ] Coupling impact assessed.
[ ] Cohesion impact assessed.
[ ] Data flow reviewed.
[ ] Security boundary reviewed.
[ ] Operational impact reviewed.
[ ] Deployment impact considered.
[ ] Rollback impact considered.
[ ] ADR required decision made.
[ ] Architecture risk documented.
```

---

# 22. AI Agent Architecture Checklist

AI Coding Agents SHOULD complete the following before changing non-trivial code.

```text
[ ] I know which layer owns the behavior.
[ ] I inspected the actual implementation.
[ ] I inspected similar existing patterns.
[ ] I searched call sites where shared logic is involved.
[ ] I identified public contract impact.
[ ] I identified data impact.
[ ] I identified security boundary impact.
[ ] I identified dependency changes.
[ ] I avoided fixing in the wrong layer.
[ ] I avoided introducing unnecessary abstraction.
[ ] I avoided increasing coupling without reason.
[ ] I documented architecture assumptions.
[ ] I reported architecture uncertainty.
```

---

# 23. Architecture Anti-Patterns

## 23.1 Fixing in the Wrong Layer

Bad:

```text
A domain rule is wrong, but the agent patches one UI screen.
```

Good:

```text
Fix the domain rule where it is owned, then update UI tests if needed.
```

---

## 23.2 Business Logic in UI

Bad:

```text
Client-side component determines eligibility rules that should be enforced on the server.
```

Good:

```text
Eligibility is enforced in domain/application layer; UI only presents result.
```

---

## 23.3 Infrastructure Leakage Into Domain

Bad:

```text
Domain model imports cloud storage SDK directly.
```

Good:

```text
Domain depends on an interface; infrastructure implements it.
```

---

## 23.4 Circular Dependencies

Bad:

```text
Service A imports Service B, and Service B imports Service A.
```

Good:

```text
Extract shared responsibility or invert dependency.
```

---

## 23.5 Premature Shared Abstraction

Bad:

```text
Agent creates generic framework for one local use case.
```

Good:

```text
Keep local implementation until reuse and abstraction boundaries are clear.
```

---

## 23.6 Public Contract Drift

Bad:

```text
API response changes accidentally because internal model changed.
```

Good:

```text
API response schema remains stable through explicit mapping.
```

---

## 23.7 Hidden Dependency on Environment

Bad:

```text
Behavior changes based on undocumented environment variable.
```

Good:

```text
Configuration is explicit, documented, validated, and tested.
```

---

## 23.8 AI-Hallucinated Architecture

Bad:

```text
Agent assumes repository uses clean architecture because folders resemble it.
```

Good:

```text
Agent inspects actual imports, dependencies, naming, and existing patterns.
```

---

# 24. Examples

## 24.1 Example — Correct Layer Selection

Task:

Email validation accepts invalid email addresses.

Unsafe approach:

```text
Patch validation only in one frontend form.
```

Why unsafe:

* other clients may bypass UI validation
* backend may still accept invalid data
* behavior is inconsistent

Safer approach:

```text
Inspect backend validation layer.
Fix validation where data is accepted.
Add tests for invalid and valid email.
Keep UI validation aligned but not authoritative.
```

---

## 24.2 Example — Public API Change

Task:

Rename `userId` to `id` in API response.

Architecture review:

```text
Public contract affected: Yes
Consumers affected: Unknown
Backward compatibility risk: High
Recommended approach:
- Add `id` while preserving `userId`
- Update docs
- Add deprecation note
- Add contract tests
- Plan removal later
```

---

## 24.3 Example — Repository Layer Fix

Task:

Dashboard is slow due to repeated database queries.

Unsafe approach:

```text
Cache result in UI component.
```

Safer architecture review:

```text
Identify query source in repository layer.
Check N+1 query pattern.
Optimize query or batching at data access layer.
Add performance-related test or query count check where possible.
Report performance verification limits.
```

---

## 24.4 Example — Authorization Logic

Task:

Admin-only route allows normal users.

Architecture review:

```text
Security boundary affected: Yes
Correct layer: Authorization middleware / policy layer
Public behavior affected: Yes
Risk level: High
Required checks:
- inspect protected route registration
- inspect role policy
- add tests for unauthorized and authorized users
- recommend security review before deployment
```

---

# 25. Architecture Review Evidence

For medium-risk or higher tasks, final reports SHOULD include architecture evidence.

Example:

```text
Architecture Impact:
- Correct layer identified as domain service because the rule is used by API and background jobs.
- Inspected src/domain/userEligibility.ts and two call sites.
- Public API response shape unchanged.
- No database schema change.
```

For high-risk tasks:

```text
Architecture Impact:
- Authorization middleware affects 24 protected routes.
- Role policy is centralized in src/auth/policy.ts.
- Change is high-risk because unauthorized access behavior changes.
- Security review recommended before production deployment.
```

---

# 26. Architecture Metrics

Organizations SHOULD track:

* wrong-layer fix incidents
* public API break incidents
* circular dependency incidents
* unapproved architecture changes
* ADR coverage for major decisions
* architecture review rejection rate
* refactor regression rate
* technical debt trend
* coupling trend
* module ownership clarity
* AI-generated architecture correction rate
* production incidents caused by architecture drift

---

# 27. Audit Criteria

An auditor SHOULD be able to confirm:

* correct layer was identified
* relevant boundaries were reviewed
* public contracts were considered
* dependencies were mapped
* call sites were checked where required
* security and trust boundaries were reviewed where relevant
* data flow was reviewed where relevant
* operational impact was considered
* ADR was created where required
* architecture assumptions were disclosed
* final implementation matched architecture decision
* AI agent did not invent architecture or APIs

---

# 28. Relationship to Other EAIES Documents

This document builds on:

```text
Volume-III-Engineering/README.md
```

It implements governance principles from:

```text
Volume-I-Governance/02-Core-Principles.md
Volume-I-Governance/03-Engineering-Gates.md
Volume-I-Governance/04-Risk-Based-Governance.md
```

It depends on AI Agent operating rules from:

```text
Volume-II-Agent-Operating-System/01-Agent-Workflow.md
Volume-II-Agent-Operating-System/02-Inspect-Before-Change.md
Volume-II-Agent-Operating-System/03-Minimal-Safe-Diff.md
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
```

It is followed by:

```text
Volume-III-Engineering/02-Code-Modification-Policy.md
Volume-III-Engineering/03-Testing-Standard.md
Volume-III-Engineering/04-Performance-Engineering.md
```

Later volumes expand related areas:

```text
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-V-Operations/01-Deployment-Safety.md
Volume-V-Operations/02-Observability.md
Volume-VI-Templates-Checklists-Playbooks/04-ADR-Template.md
```

---

# 29. Summary

Architecture Review ensures that software changes fit the system instead of merely changing code.

The essential rules are:

```text
Fix in the correct layer.
Respect boundaries.
Protect contracts.
Map dependencies.
Review data flow.
Review security boundaries.
Consider operational impact.
Document significant decisions.
```

AI Coding Agents must not guess architecture.

They must inspect actual repository structure, dependency direction, existing patterns, and contracts before making non-trivial changes.

Good architecture review makes software safer to change, easier to test, easier to operate, and easier to audit.

---

# 30. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 31. Next Document

Continue with:

```text
Volume-III-Engineering/02-Code-Modification-Policy.md
```

This next document defines the enterprise policy for safely modifying code, tests, configuration, dependencies, generated files, and public interfaces.
