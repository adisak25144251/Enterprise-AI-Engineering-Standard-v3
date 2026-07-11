# Enterprise AI Engineering Standard (EAIES) v3.0

# Appendix — Glossary

---

## Document Metadata

| Field             | Value                                                                                                                |
| ----------------- | -------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-APP-001                                                                                                        |
| Document Name     | Glossary                                                                                                             |
| Version           | 3.0 Draft                                                                                                            |
| Status            | Normative                                                                                                            |
| Classification    | Enterprise Reference Document                                                                                        |
| Owner             | Engineering Governance Board                                                                                         |
| Review Cycle      | Quarterly                                                                                                            |
| Applies To        | AI Coding Agents, Software Engineers, Security Engineers, DevOps, SRE, QA, Engineering Managers, Reviewers, Auditors |
| Related Documents | All EAIES v3.0 Volumes                                                                                               |

---

# 1. Executive Summary

This glossary defines standard terms used throughout the Enterprise AI Engineering Standard, or EAIES v3.0.

The purpose of this document is to ensure that AI agents, software engineers, security teams, operations teams, reviewers, managers, and auditors use the same terminology when discussing AI-assisted software engineering.

The central rule is:

```text id="5e8xva"
Shared terminology reduces ambiguity, improves verification, and strengthens auditability.
```

When a term in this glossary conflicts with informal usage, the glossary definition should be used for EAIES-related work.

---

# 2. Purpose

The purpose of this glossary is to:

* define EAIES terms consistently
* reduce ambiguity in engineering reports
* support AI agent behavior standards
* improve human review quality
* support audit and compliance review
* align governance, engineering, security, operations, and multi-agent workflows
* distinguish evidence from assumption
* distinguish verification from approval
* distinguish production readiness from code completion

This glossary is part of the EAIES control system.

---

# 3. Scope

This glossary applies to:

* all EAIES v3.0 volumes
* engineering reports
* AI agent handoffs
* code review checklists
* production readiness reviews
* architecture decision records
* security review outputs
* verification reports
* incident records
* compliance mappings
* audit guides
* prompt standards

This glossary applies to both human and AI-generated engineering artifacts.

---

# 4. Normative Language

The following terms are used throughout EAIES v3.0.

| Term               | Meaning                                         |
| ------------------ | ----------------------------------------------- |
| MUST               | Mandatory requirement                           |
| MUST NOT           | Strict prohibition                              |
| SHOULD             | Strong recommendation                           |
| SHOULD NOT         | Strong recommendation against                   |
| MAY                | Optional practice                               |
| VERIFIED           | Confirmed with evidence                         |
| PARTIALLY VERIFIED | Some evidence exists but coverage is incomplete |
| NOT VERIFIED       | Not checked or unsupported by evidence          |
| FAILED             | Check was attempted and failed                  |
| BLOCKED            | Could not proceed due to a blocker              |
| ASSUMED            | Treated as true without verification            |
| NOT APPLICABLE     | Does not apply, with reason                     |

AI agents MUST use these status terms honestly.

---

# 5. A

## Acceptance Criteria

Conditions that must be satisfied for work to be considered complete.

Acceptance criteria should be specific, testable, and tied to the task objective.

---

## Accountable Human

A human person or authorized role responsible for final judgment, approval, risk acceptance, production release, security exception, compliance exception, or incident closure.

AI agents may assist but cannot replace accountable human authority for material risk.

---

## ADR

Architecture Decision Record.

A structured document that records an important architecture decision, context, options considered, rationale, consequences, risks, and review date.

---

## Agent

An AI system, tool, workflow role, or assistant that performs a defined engineering task.

Examples:

* Planner Agent
* Implementation Agent
* Security Agent
* Verification Agent
* Coordinator Agent

---

## Agent Authority

The set of actions or decisions an agent is allowed to perform.

Example:

```text id="sl59ea"
Implementation Agent may modify code within assigned scope.
Implementation Agent may not approve production deployment.
```

---

## Agent Boundary

The limit of an agent’s role, responsibility, or allowed scope.

Agent boundaries prevent self-approval, scope creep, and unsafe authority expansion.

---

## Agent Handoff

A structured transfer of work, context, evidence, assumptions, risks, blockers, and next actions from one agent or human role to another.

---

## Agent Role

A defined responsibility assigned to an agent.

Examples:

* Planner Agent
* Testing Agent
* Operations Agent
* Verification Agent

---

## AI Coding Agent

An AI agent used to inspect, modify, generate, test, review, or document software engineering work.

---

## AI-Generated Code

Code produced or modified by an AI system.

AI-generated code must be reviewed, tested, and verified like human-written code.

---

## AI-Specific Risk

Risk created or amplified by AI behavior.

Examples:

* hallucinated APIs
* fabricated test results
* context poisoning
* prompt injection
* unsafe tool execution
* false confidence
* hidden assumptions

---

## Approval

An explicit decision by an authorized human or governance process allowing work to proceed.

Approval must not be fabricated or implied by AI agents.

---

## Architecture

The structure of a system, including components, boundaries, dependencies, contracts, data flow, deployment model, and operational model.

---

## Architecture Boundary

A separation between system layers, modules, services, domains, trust zones, or responsibilities.

Examples:

* UI layer
* API layer
* domain layer
* data layer
* infrastructure layer

---

## Architecture Decision

A significant technical decision that affects system structure, long-term maintainability, security, performance, data flow, deployment, or operational behavior.

---

## Architecture Drift

Uncontrolled movement away from intended architecture due to repeated ungoverned changes.

---

## Architecture Review

A structured review of system design, boundaries, dependencies, contracts, data flow, risk, and long-term maintainability.

---

## Assumption

Something treated as true without direct verification.

Assumptions must be disclosed.

Example:

```text id="fc8j74"
Assumption: Existing middleware runs before the admin route.
```

---

## Audit Criteria

Conditions used by auditors or reviewers to determine whether a process, artifact, or decision complies with EAIES.

---

## Audit Evidence

Records that support a claim during review or audit.

Examples:

* test output
* CI logs
* approval records
* checklist results
* handoff records
* final reports

---

## Auditability

The ability to reconstruct what happened, why it happened, who or what performed actions, what evidence existed, what risks remained, and what decisions were made.

---

# 6. B

## Backward Compatibility

The ability of new code, schema, API, configuration, or behavior to continue supporting existing consumers, data, or workflows.

---

## Blast Radius

The scope of potential impact caused by a change.

Blast radius may include:

* files
* modules
* services
* users
* data
* security controls
* deployments
* integrations

---

## Blocker

A condition that prevents safe continuation.

Examples:

* missing requirements
* failing critical tests
* missing approval
* unknown data impact
* exposed secret
* unavailable verification environment

---

## Branch

A version-control line of development used to isolate work.

---

## Build

The process of compiling, bundling, packaging, or preparing software for execution or deployment.

---

## Build Evidence

Output showing whether a build was run and what result it produced.

---

# 7. C

## Call Site

A location where a function, class, API, module, component, or service is used.

Call-site inspection helps assess compatibility and blast radius.

---

## Change

Any modification to code, tests, configuration, documentation, infrastructure, dependencies, data schema, or operational behavior.

---

## Change Control

The process of governing changes before they are merged, released, deployed, or accepted.

---

## Change Type

The category of change being made.

Examples:

* bug fix
* feature addition
* refactor
* configuration change
* dependency upgrade
* database migration
* security fix
* documentation update

---

## Checklist

A structured list of review or verification items used to reduce omissions and improve consistency.

---

## Checklist Theater

Completing a checklist superficially without evidence or actual review.

Checklist theater is prohibited.

---

## CI

Continuous Integration.

A system or process that automatically builds, tests, analyzes, or validates code changes.

---

## Claim

A statement that something is true.

Examples:

```text id="e3e4if"
Tests passed.
Security reviewed.
Production-ready.
No compatibility impact.
```

Claims require evidence or must be labeled as assumptions or not verified.

---

## Code Review

A structured review of code changes for correctness, scope, architecture, tests, security, performance, compatibility, and operations impact.

---

## Compatibility Review

A review of whether a change preserves expected behavior for existing consumers, APIs, schemas, clients, integrations, or data.

---

## Compliance

The alignment of engineering work with applicable internal policies, standards, regulations, contractual obligations, or audit requirements.

---

## Compliance Evidence

Records that demonstrate compliance controls were applied.

---

## Compliance Mapping

The process of linking EAIES controls, evidence, owners, and requirements to compliance obligations.

---

## Configuration

Runtime, build-time, deployment-time, or environment-specific settings that influence software behavior.

---

## Configuration Drift

Uncontrolled differences between intended configuration and actual configuration across environments.

---

## Conflict

A disagreement between agents, reviewers, evidence, reports, or decisions.

Conflicts must be recorded and resolved or escalated.

---

## Context Package

Information provided to an agent so it can perform work safely.

A context package may include objective, scope, risk, files, constraints, assumptions, and expected output.

---

## Coordinator Agent

The agent responsible for managing a multi-agent workflow, assigning roles, tracking handoffs, preserving evidence, resolving conflicts, and producing final synthesis.

---

## Correctness

The degree to which software behavior matches requirements, expected behavior, and defined success criteria.

---

## Critical Risk

The highest EAIES risk level.

Critical-risk work may involve severe security, data, operational, compliance, financial, or user impact.

Critical-risk work requires strong evidence, human approval, and auditability.

---

# 8. D

## Data Impact

The effect of a change on stored, processed, transmitted, transformed, retained, deleted, or exposed data.

---

## Data Integrity

The accuracy, consistency, and validity of data throughout its lifecycle.

---

## Data Migration

A change that moves, transforms, adds, removes, restructures, or reinterprets data.

---

## Decision Authority

The role or person authorized to make a decision.

---

## Dependency

A package, library, service, API, platform, infrastructure component, or system relied upon by software.

---

## Dependency Risk

Risk introduced by adding, upgrading, removing, or changing a dependency.

---

## Deployment

The act of releasing code, configuration, infrastructure, data changes, or other artifacts to an environment.

---

## Deployment Evidence

Records showing what was deployed, where, when, by whom or what, and with what result.

---

## Deployment Readiness

The state in which a change has sufficient evidence and controls to be safely deployed according to its risk level.

---

## Deployment Safety

Controls that reduce the risk of deployment failure, user impact, data loss, security exposure, or operational incident.

---

## Diff

The set of changes between two versions of files.

---

## Documentation Agent

An agent responsible for creating or updating documentation, final reports, handoff records, checklists, runbooks, or ADRs.

---

## Drive-By Refactoring

Unrequested refactoring included with a separate change.

Drive-by refactoring increases review risk and is discouraged unless explicitly justified.

---

# 9. E

## Edge Case

A condition at the boundary or unusual path of expected behavior.

Examples:

* empty input
* invalid input
* maximum length
* missing data
* duplicate request
* timeout
* retry
* concurrent update

---

## Engineering Gate

A required review or decision point in the engineering workflow.

Examples:

* requirements gate
* architecture gate
* risk gate
* implementation gate
* verification gate
* deployment gate
* reporting gate

---

## Engineering Governance

Rules, roles, controls, standards, and decision processes used to manage engineering work.

---

## Engineering Quality

The combined quality of correctness, maintainability, security, reliability, testability, observability, operability, and performance.

---

## Evidence

Information that supports a claim.

Examples:

* actual file inspection
* command output
* test result
* CI result
* security finding
* code review note
* approval record
* log or metric
* screenshot where appropriate

Evidence must be real, relevant, and accurately represented.

---

## Evidence-Based Verification

Verification based on actual evidence rather than assumptions, confidence, or plausibility.

---

## Evidence Inflation

Presenting weak, partial, or unrelated evidence as stronger than it is.

Example:

```text id="oi15fc"
Claiming production readiness because unit tests passed.
```

---

## Evidence Register

A structured record of evidence for a task, change, release, review, incident, or decision.

---

## Exception

A documented deviation from a standard requirement.

Exceptions require reason, owner, risk, evidence, and approval where appropriate.

---

## External Consumer

A user, system, client, integration, partner, or service outside the immediate changed code that depends on a contract.

---

# 10. F

## Failed Check

A verification activity that was attempted and did not pass.

Failed checks must be disclosed.

---

## False Consensus

A situation where multiple agents appear to agree but no independent evidence supports the conclusion.

---

## Feature Flag

A mechanism to enable, disable, or vary behavior without deploying new code.

Feature flags may support progressive rollout and rollback.

---

## Final Report

The closing engineering artifact that summarizes objective, scope, files inspected, files changed, implementation, verification, security review, performance review, compatibility review, deployment impact, assumptions, unverified items, risks, and confidence.

---

## Final Synthesis

The process of consolidating outputs from multiple agents into one coherent, evidence-based final report.

---

## Finding

A review result, issue, risk, weakness, defect, gap, or observation discovered during inspection or verification.

---

## Flaky Test

A test that produces inconsistent results without meaningful code changes.

Flaky tests must not be ignored without disclosure.

---

# 11. G

## Gate

A decision point that determines whether work may proceed to the next stage.

---

## Governance Model

The structure defining roles, responsibilities, decision authority, risk levels, controls, and review expectations.

---

## Guardrail

A control intended to prevent unsafe, incorrect, or noncompliant behavior.

---

# 12. H

## Handoff

A structured transfer of work, context, evidence, assumptions, risks, blockers, and next actions.

---

## Handoff Gap

Missing or unclear handoff information that prevents safe continuation.

---

## Hidden Dependency

A dependency that is not obvious from the local code being changed.

Examples:

* configuration dependency
* environment variable
* external service
* database schema
* shared library
* implicit ordering
* runtime side effect

---

## High Risk

A risk level requiring deeper review, stronger evidence, independent verification, and usually human review.

High-risk work may affect security, data, public contracts, production operations, or architecture.

---

## Hot Path

A frequently executed or performance-sensitive path in software.

Examples:

* high-traffic API endpoint
* checkout flow
* authentication path
* rendering loop
* background job processing large queues

---

## Human Approval

Explicit approval from an authorized human.

AI agents must not fabricate or imply human approval.

---

## Human Reviewer

An accountable person who reviews work, accepts risk, approves decisions, or authorizes deployment where required.

---

# 13. I

## Idempotency

The property that an operation can be performed multiple times with the same intended effect.

Idempotency is important for retries, distributed systems, and background jobs.

---

## Implementation Agent

The agent responsible for making code, configuration, infrastructure, documentation, or test changes within assigned scope.

---

## Incident

An event that negatively affects or could affect availability, security, data integrity, performance, compliance, or user experience.

---

## Incident Readiness

The ability to detect, respond to, communicate, mitigate, recover from, and learn from an incident.

---

## Independent Verification

Verification performed by an agent or human not responsible for the primary implementation.

Agreement without inspection is not independent verification.

---

## Inspection

Reading, reviewing, or examining actual artifacts before making claims or changes.

Examples:

* reading relevant code
* checking tests
* reviewing configuration
* inspecting call sites
* reviewing logs or evidence

---

## Integration Test

A test that verifies multiple components working together.

---

# 14. L

## Least Privilege

A security principle requiring that users, systems, agents, credentials, and services have only the permissions necessary to perform their intended function.

---

## Local Verification

Verification performed in a local development environment.

Local verification may be useful but does not automatically prove production readiness.

---

## Log

A recorded event or message produced by a system for debugging, monitoring, audit, or incident response.

Logs must not expose secrets or sensitive data.

---

## Low Risk

A risk level with limited impact, usually requiring lightweight controls.

Examples:

* typo fix
* documentation-only update
* non-runtime metadata update

---

# 15. M

## Maintainability

The ease with which software can be understood, modified, tested, and safely extended.

---

## Material Risk

Risk significant enough to require human judgment, formal approval, or risk acceptance.

---

## Medium Risk

A risk level that requires meaningful review, targeted verification, and disclosure of unverified items.

Examples:

* isolated bug fix
* small feature
* limited validation update

---

## Metric

A numeric measurement used for observability, monitoring, performance review, or operational decision-making.

---

## Migration

A planned change to data, schema, infrastructure, platform, dependency, or architecture.

---

## Minimal Safe Change

The smallest practical change that safely solves the problem while preserving existing behavior and reducing review risk.

---

## Minimal Safe Diff

A diff that is focused, scoped, reviewable, and avoids unrelated modifications.

---

## Multi-Agent Workflow

A workflow in which multiple AI agents or agent roles collaborate on a task.

---

# 16. N

## Not Applicable

A status meaning a requirement does not apply to the task.

The reason must be stated.

---

## Not Verified

A status meaning the item was not checked, could not be checked, or lacks supporting evidence.

---

# 17. O

## Observability

The ability to understand system behavior from logs, metrics, traces, alerts, dashboards, health checks, and other signals.

---

## Operations Agent

An agent responsible for reviewing deployment, observability, rollback, recovery, configuration, secrets, and incident readiness.

---

## Operational Risk

Risk affecting deployment, availability, reliability, monitoring, rollback, incident response, or production support.

---

## Output Encoding

The process of safely transforming output to prevent injection or rendering attacks.

---

## Overclaim

A statement that exceeds available evidence.

Examples:

* “production-ready” when only unit tests passed
* “secure” without security review
* “fully verified” when staging was not checked

---

# 18. P

## Partial Verification

Verification that covers only part of the required evidence or scope.

Partial verification must be labeled.

---

## Performance Agent

An agent responsible for reviewing performance, scalability, latency, throughput, resource use, and capacity risk.

---

## Performance Baseline

A known measurement used for comparison before and after a change.

---

## Performance Regression

A measurable or likely degradation in performance caused by a change.

---

## Planner Agent

An agent responsible for clarifying objectives, defining scope, identifying risks, proposing a minimal safe plan, and defining verification strategy.

---

## Playbook

A repeatable procedure for handling a specific engineering situation.

Examples:

* deployment playbook
* incident response playbook
* rollback playbook
* secret rotation playbook

---

## Post-Deployment Verification

Checks performed after deployment to confirm the change behaves as expected in the target environment.

---

## Production

A live environment serving real users, business operations, real data, or external systems.

---

## Production Readiness

The state in which a change is safe enough to deploy to production based on engineering, security, verification, deployment, observability, rollback, incident readiness, approvals, and residual risk review.

---

## Production Readiness Checklist

A structured checklist used to determine whether a change is ready for production deployment.

---

## Prompt Injection

An attack or failure mode where untrusted input manipulates AI behavior, instructions, tools, or outputs.

---

## Public API

An interface relied upon by external or internal consumers beyond the local implementation.

Examples:

* REST endpoint
* GraphQL schema
* SDK method
* CLI command
* event contract
* library function
* file format

---

# 19. Q

## QA

Quality Assurance.

The discipline of validating that software meets quality expectations.

---

## Quality Gate

A required review, check, or decision used to control progression through the engineering lifecycle.

---

# 20. R

## Recovery

Actions taken to restore acceptable service or data state when rollback is unsafe or insufficient.

---

## Refactor

A code change intended to improve structure without changing external behavior.

Refactoring must still be scoped, reviewed, and verified.

---

## Regression

A defect where previously working behavior stops working.

---

## Regression Test

A test added or updated to ensure a specific bug does not reappear.

---

## Release

A versioned or controlled change prepared for deployment or distribution.

---

## Release Blocker

An issue that should prevent production release unless formally waived by authorized humans.

---

## Residual Risk

Risk that remains after controls, mitigations, and verification.

Residual risk must be disclosed and accepted when material.

---

## Review Evidence

Evidence collected during code review, security review, architecture review, operations review, or verification.

---

## Risk

The possibility of negative impact from a change, decision, failure, or uncertainty.

---

## Risk Acceptance

A formal decision by an authorized human to accept residual risk.

AI agents must not accept material risk on behalf of humans.

---

## Risk Classification

The process of assigning a risk level based on impact, likelihood, and affected areas.

EAIES uses:

* Low
* Medium
* High
* Critical

---

## Risk Register

A structured record of risks, levels, impacts, mitigations, owners, and residual risk.

---

## Rollback

Returning a system to a prior known state after deployment or change.

---

## Rollback Plan

A documented plan for reverting a change or recovering from failure.

---

## Runbook

A procedure used by operations, SRE, support, or incident teams to perform repeatable operational tasks.

---

# 21. S

## Scope

The defined boundary of work.

Scope should describe what is included, what is excluded, and what success means.

---

## Scope Creep

Uncontrolled expansion of work beyond the original objective.

---

## Secret

Sensitive credential or material that must be protected.

Examples:

* API key
* password
* private key
* token
* certificate
* database credential
* signing key

---

## Secret Exposure

Any situation where a secret is visible or accessible outside approved controls.

Secret exposure requires immediate remediation.

---

## Secret Management

The process of storing, accessing, rotating, auditing, and protecting secrets.

---

## Security Agent

An agent responsible for reviewing security impact, secrets, authentication, authorization, trust boundaries, input validation, output encoding, injection risk, sensitive logging, and AI-specific security risks.

---

## Security Finding

A discovered security weakness, vulnerability, missing control, misconfiguration, or risk.

---

## Security Review

A structured review of security impact and security controls.

---

## Separation of Duties

A control requiring different responsibilities to be separated.

Example:

```text id="xw3051"
Implementation Agent writes code.
Verification Agent checks evidence.
Human Reviewer approves production release.
```

---

## Service Boundary

The boundary defining responsibility, ownership, contract, and interaction of a service.

---

## Smoke Test

A lightweight check that confirms basic functionality after build, deployment, or configuration change.

---

## Standard Operating Procedure

A documented repeatable process.

---

## Staging

An environment used to test changes before production.

---

## Stop Condition

A condition that requires work to stop, pause, escalate, or obtain approval.

---

## Structured Handoff

A handoff using required fields for objective, scope, evidence, risks, assumptions, blockers, and next action.

---

## Superseded ADR

An ADR that has been replaced by a newer decision record.

---

## System Boundary

A boundary defining where one system, module, service, trust zone, or ownership area ends and another begins.

---

# 22. T

## Test Evidence

Records showing tests were run and what results occurred.

Examples:

* command output
* CI job result
* test report
* coverage report

---

## Testing Agent

An agent responsible for designing, adding, updating, reviewing, or evaluating tests.

---

## Threat Model

A structured analysis of threats, attackers, assets, trust boundaries, controls, and mitigations.

---

## Trace

A record of a request or operation across system components.

---

## Trust Boundary

A boundary where data, identity, permissions, or control moves between different trust levels.

Examples:

* client to server
* public network to private service
* user input to application logic
* AI output to tool execution

---

# 23. U

## Unknown Risk

Risk that has not been assessed.

Unknown risk must not be treated as low risk.

---

## Unsupported Claim

A claim made without sufficient evidence.

Examples:

```text id="bdc67l"
Secure.
Ready for production.
All tests pass.
No compatibility risk.
```

Unsupported claims must be corrected or labeled as not verified.

---

# 24. V

## Verification

The process of checking claims against evidence.

---

## Verification Agent

An agent responsible for independently checking claims, changed files, evidence, test results, security claims, operations claims, final reports, and handoffs.

---

## Verification Boundary

The stated scope of what verification covered and did not cover.

---

## Verification Evidence

Evidence used to support verification.

---

## Verification Inflation

Overstating verification beyond the actual evidence.

Example:

```text id="h9gbjw"
Saying “fully verified” after running only one targeted test.
```

---

## Verification Report

A structured report produced by the Verification Agent documenting claims reviewed, evidence inspected, unsupported claims, not verified items, blockers, status, and recommendation.

---

## Verification Status

The classification assigned to a claim or task after verification.

Common EAIES statuses:

* VERIFIED
* PARTIALLY VERIFIED
* NOT VERIFIED
* FAILED
* BLOCKED
* NEEDS HUMAN REVIEW
* NEEDS SPECIALIST REVIEW

---

# 25. W

## Waiver

A formal exception allowing work to proceed despite an unmet requirement.

A waiver must include reason, risk, owner, approval, and expiration or review condition.

---

## Workflow

A sequence of steps used to complete engineering work.

---

# 26. EAIES Risk Levels

## 26.1 Low Risk

Low-risk work has limited impact and is usually reversible.

Examples:

* typo correction
* documentation update
* non-runtime formatting change
* comment update

Expected controls:

```text id="f7cxsc"
[ ] Scope confirmed.
[ ] Basic review completed.
[ ] No runtime impact.
[ ] No security impact.
```

---

## 26.2 Medium Risk

Medium-risk work has meaningful but limited impact.

Examples:

* isolated bug fix
* small feature
* validation update
* localized refactor

Expected controls:

```text id="fvzg0e"
[ ] Relevant files inspected.
[ ] Tests reviewed or added.
[ ] Verification evidence recorded.
[ ] Unverified items disclosed.
```

---

## 26.3 High Risk

High-risk work can materially affect users, security, data, architecture, public contracts, or production operations.

Examples:

* authentication change
* authorization change
* public API change
* database migration
* dependency upgrade
* production configuration change

Expected controls:

```text id="tm97jp"
[ ] Architecture or security review where relevant.
[ ] Independent verification.
[ ] Production readiness review where relevant.
[ ] Rollback or recovery review.
[ ] Human approval where required.
```

---

## 26.4 Critical Risk

Critical-risk work can cause severe impact.

Examples:

* destructive migration
* production secret exposure
* identity system migration
* payment system release
* regulated data exposure
* production-wide infrastructure change

Expected controls:

```text id="t64d9z"
[ ] Formal review.
[ ] Independent verification.
[ ] Security and compliance review.
[ ] Production readiness review.
[ ] Rollback or recovery plan.
[ ] Incident readiness.
[ ] Human approval.
[ ] Audit evidence.
```

---

# 27. EAIES Standard Status Terms

Use these status values consistently.

| Status                  | Meaning                               | Example                                |
| ----------------------- | ------------------------------------- | -------------------------------------- |
| VERIFIED                | Checked and supported by evidence     | Targeted tests ran and passed          |
| PARTIALLY VERIFIED      | Some evidence exists but not complete | Unit tests passed, staging not checked |
| NOT VERIFIED            | Not checked or no evidence            | Full test suite not run                |
| FAILED                  | Check was run and failed              | Build failed                           |
| BLOCKED                 | Could not proceed                     | Environment unavailable                |
| ASSUMED                 | Treated as true without evidence      | Middleware order assumed               |
| NOT APPLICABLE          | Does not apply, with reason           | No database impact                     |
| NEEDS HUMAN REVIEW      | Requires accountable human judgment   | High-risk production release           |
| NEEDS SPECIALIST REVIEW | Requires expert review                | Security architecture unclear          |

---

# 28. Common Misuse of Terms

## 28.1 “Done”

Bad:

```text id="my3xhn"
Done.
```

Better:

```text id="nvf4qs"
Implementation complete within scoped files. Targeted tests passed. Staging validation not performed.
```

---

## 28.2 “Verified”

Bad:

```text id="dmdwid"
Verified.
```

Better:

```text id="aid3sk"
Verified changed validation logic and targeted validation tests. Full regression suite not verified.
```

---

## 28.3 “Secure”

Bad:

```text id="byx7od"
Secure.
```

Better:

```text id="eu6mk8"
Reviewed input validation and secret handling in changed files. Full security review not performed.
```

---

## 28.4 “Production-Ready”

Bad:

```text id="7l6wed"
Ready for production.
```

Better:

```text id="mjef2q"
Build and targeted tests passed. Production readiness still requires deployment, observability, rollback, and approval review.
```

---

## 28.5 “Approved”

Bad:

```text id="hktepz"
Approved.
```

Better:

```text id="tp76s1"
Human approval was not provided. Reviewer approval is required before merge.
```

---

# 29. Glossary Governance

This glossary SHOULD be updated when:

* new EAIES documents introduce new terms
* audit findings reveal ambiguous language
* agents repeatedly misuse terms
* security or operations teams require stronger definitions
* organization-specific terminology must be mapped to EAIES terms
* compliance requirements require clarification

Changes to glossary terms SHOULD preserve backward compatibility with existing EAIES documents where possible.

---

# 30. Audit Criteria

An auditor SHOULD be able to confirm:

* EAIES artifacts use glossary terms consistently
* verification statuses are not misused
* assumptions are not reported as facts
* approvals are not fabricated
* production readiness is not overclaimed
* risk levels are applied consistently
* handoff terms are clear
* final reports distinguish verified and not verified items
* multi-agent outputs use role names consistently

---

# 31. Relationship to Other EAIES Documents

This glossary supports all EAIES volumes:

```text id="l2b5u6"
Volume-I-Governance/
Volume-II-Agent-Operating-System/
Volume-III-Engineering/
Volume-IV-Security-Risk-Compliance/
Volume-V-Operations/
Volume-VI-Templates-Checklists-Playbooks/
Volume-VII-Multi-Agent/
```

It is followed by:

```text id="8q87yu"
Appendix/Reference-Standards.md
Appendix/Prompt-Standard.md
Appendix/Audit-Guide.md
```

---

# 32. Summary

The EAIES Glossary provides shared terminology for safe, evidence-based, auditable AI-assisted engineering.

The essential rule is:

```text id="l5890y"
Use terms precisely, especially when describing risk, verification, approval, security, production readiness, and agent responsibility.
```

Clear terminology is a safety control.

Ambiguous terminology creates engineering risk.

---

# 33. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 34. Next Document

Continue with:

```text id="z9asyn"
Appendix/Reference-Standards.md
```

This next document maps EAIES v3.0 to relevant software engineering, security, operations, governance, and audit reference standards.
