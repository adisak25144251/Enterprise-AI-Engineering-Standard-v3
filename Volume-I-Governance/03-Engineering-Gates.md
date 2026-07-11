# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume I — Governance & Core Principles

# Chapter 3 — Engineering Gates

---

## Document Metadata

| Field             | Value                                       |
| ----------------- | ------------------------------------------- |
| Document ID       | EAIES-GOV-003                               |
| Document Name     | Engineering Gates                           |
| Version           | 3.0 Draft                                   |
| Status            | Normative                                   |
| Classification    | Enterprise Engineering Standard             |
| Owner             | Engineering Governance Board                |
| Review Cycle      | Quarterly                                   |
| Applies To        | Humans, AI Coding Agents, Engineering Teams |
| Related Documents | EAIES-GOV-001, EAIES-GOV-002, EAIES-GOV-004 |

---

# 1. Executive Summary

This document defines the mandatory engineering gates used to control the quality, safety, security, reliability, and production readiness of AI-assisted software engineering work.

Engineering gates are structured decision checkpoints.

They ensure that work does not progress from idea to implementation, deployment, or production without meeting minimum enterprise requirements.

Under EAIES v3.0, every non-trivial engineering task SHOULD pass through the gates defined in this document.

High-risk and critical-risk tasks MUST pass through all applicable gates before deployment.

---

# 2. Purpose

The purpose of this document is to provide a clear governance mechanism for deciding whether an engineering task is ready to proceed.

Engineering gates prevent unsafe progression by requiring evidence at each stage.

This document ensures that AI Coding Agents and human engineers:

* understand the requirement before implementation
* inspect architecture before modifying code
* assess risk before making changes
* verify behavior before completion
* consider deployment safety before release
* report evidence before claiming success
* stop when conditions are unsafe or unknown

---

# 3. Scope

This document applies to engineering activities involving:

* code changes
* feature development
* bug fixes
* refactoring
* API changes
* database changes
* infrastructure changes
* CI/CD changes
* security changes
* dependency updates
* deployment preparation
* production support
* incident remediation
* AI-generated code modifications

This document applies to:

* AI Coding Agents
* Human Software Engineers
* Technical Leads
* Engineering Managers
* Architects
* Security Engineers
* DevOps Engineers
* SRE Teams
* QA Engineers
* Product Teams
* Audit Teams

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword    | Meaning                                       |
| ---------- | --------------------------------------------- |
| MUST       | Mandatory requirement                         |
| MUST NOT   | Strict prohibition                            |
| SHALL      | Enterprise-level mandatory requirement        |
| SHALL NOT  | Enterprise-level prohibition                  |
| SHOULD     | Strong recommendation                         |
| SHOULD NOT | Strong recommendation against                 |
| MAY        | Optional practice                             |
| PASS       | Gate requirement satisfied                    |
| FAIL       | Gate requirement not satisfied                |
| BLOCKED    | Cannot safely proceed                         |
| WAIVED     | Exception approved through governance process |

AI Coding Agents MUST NOT mark a gate as passed unless supporting evidence exists.

---

# 5. Definitions

## 5.1 Engineering Gate

An Engineering Gate is a required checkpoint that determines whether work may proceed to the next stage.

A gate evaluates whether necessary conditions have been satisfied.

---

## 5.2 Gate Evidence

Gate Evidence is the proof used to support a gate decision.

Examples include:

* requirement summary
* architecture notes
* file inspection notes
* call-site search results
* test output
* build output
* security review notes
* risk classification
* deployment notes
* rollback plan
* human approval

---

## 5.3 Gate Owner

A Gate Owner is the role responsible for approving or rejecting a gate.

Examples:

* Technical Lead
* Architect
* Security Engineer
* QA Engineer
* DevOps Engineer
* SRE
* Engineering Manager

For low-risk tasks, the same person may satisfy multiple gate responsibilities.

For high-risk or critical-risk tasks, independent review SHOULD be used.

---

## 5.4 Gate Failure

A Gate Failure occurs when the required evidence is missing, incomplete, contradictory, or insufficient.

A failed gate blocks progression unless a formal exception is approved.

---

## 5.5 Gate Waiver

A Gate Waiver is an approved exception allowing work to proceed despite incomplete gate satisfaction.

Waivers MUST be documented and time-limited.

---

# 6. Engineering Gate Model

EAIES defines seven primary engineering gates.

```text
Gate 1 — Requirements Gate
    ↓
Gate 2 — Architecture Gate
    ↓
Gate 3 — Risk Gate
    ↓
Gate 4 — Implementation Gate
    ↓
Gate 5 — Verification Gate
    ↓
Gate 6 — Deployment Gate
    ↓
Gate 7 — Reporting Gate
```

Each gate answers one core question:

| Gate                | Core Question                                        |
| ------------------- | ---------------------------------------------------- |
| Requirements Gate   | Do we understand what must be done?                  |
| Architecture Gate   | Do we understand where and how it should be changed? |
| Risk Gate           | Do we understand what could go wrong?                |
| Implementation Gate | Was the smallest safe change made?                   |
| Verification Gate   | Was the change verified with evidence?               |
| Deployment Gate     | Can this be released safely?                         |
| Reporting Gate      | Was the work reported honestly and completely?       |

---

# 7. Gate 1 — Requirements Gate

## 7.1 Objective

The Requirements Gate ensures that the engineering task is understood before work begins.

No implementation SHOULD begin until the agent or engineer can explain the objective clearly.

---

## 7.2 Required Inputs

The Requirements Gate requires:

* user request
* problem statement
* expected outcome
* known constraints
* known non-goals
* ambiguity assessment
* acceptance criteria where available

---

## 7.3 Mandatory Checks

The agent or engineer MUST identify:

1. What was requested?
2. What does “done” mean?
3. What behavior is expected?
4. What behavior must not change?
5. What files, modules, or systems may be involved?
6. Is this a bug fix, feature, refactor, test change, documentation change, or operational change?
7. Is any requirement ambiguous?
8. Is ambiguity high-risk?
9. Is human clarification required?
10. Can work proceed safely under explicit assumptions?

---

## 7.4 Pass Criteria

The Requirements Gate PASSES when:

* the objective is stated clearly
* expected outcome is understood
* key constraints are identified
* high-risk ambiguity is resolved or escalated
* assumptions are documented
* non-goals are understood where relevant

---

## 7.5 Fail Criteria

The Requirements Gate FAILS when:

* the objective is unclear
* acceptance criteria are unknown and materially important
* the agent cannot determine what behavior should change
* the change could affect production behavior without clear intent
* unresolved ambiguity could cause data loss, security risk, or production outage

---

## 7.6 Gate Evidence Template

```text
Requirements Gate Evidence

Objective:
Expected outcome:
Non-goals:
Constraints:
Known ambiguity:
Assumptions:
Clarification required: Yes / No
Gate result: PASS / FAIL / BLOCKED
```

---

# 8. Gate 2 — Architecture Gate

## 8.1 Objective

The Architecture Gate ensures that the change is made in the correct layer, module, component, or service.

This gate prevents fixes that work locally but damage system design.

---

## 8.2 Required Inputs

The Architecture Gate requires inspection of:

* repository structure
* relevant modules
* public interfaces
* dependency boundaries
* call sites
* related tests
* configuration
* existing design patterns

---

## 8.3 Mandatory Checks

The agent or engineer MUST identify:

1. Which layer should be changed?
2. Which files are directly relevant?
3. Which files are indirectly affected?
4. What calls the function, class, route, or module?
5. What does the changed code depend on?
6. Is this a shared utility?
7. Is this a public API?
8. Is this on a hot path?
9. Does this affect serialized data or database schema?
10. Does this change violate existing architecture?
11. Is there an existing pattern that should be followed?
12. Would an alternative layer be safer?

---

## 8.4 Layer Decision Checklist

For each non-trivial change, determine whether the correct location is:

* UI Layer
* API Layer
* Application Layer
* Domain Layer
* Service Layer
* Repository Layer
* Infrastructure Layer
* Data Layer
* Shared Utility
* Configuration
* Test Layer
* CI/CD Layer
* Documentation Layer

---

## 8.5 Pass Criteria

The Architecture Gate PASSES when:

* relevant architecture has been inspected
* the correct change location is justified
* call sites are checked where needed
* dependency impact is understood
* public API impact is identified
* data impact is identified
* the implementation approach fits existing patterns

---

## 8.6 Fail Criteria

The Architecture Gate FAILS when:

* the change location is guessed
* actual relevant code was not read
* call sites were not checked for shared logic
* public API impact is unknown
* data impact is unknown
* the change bypasses established architecture without justification
* the agent invents nonexistent APIs, files, or patterns

---

## 8.7 Gate Evidence Template

```text
Architecture Gate Evidence

Relevant files inspected:
Relevant call sites:
Layer selected:
Reason for selected layer:
Public API affected: Yes / No / Unknown
Database affected: Yes / No / Unknown
Shared logic affected: Yes / No / Unknown
Architecture risk:
Gate result: PASS / FAIL / BLOCKED
```

---

# 9. Gate 3 — Risk Gate

## 9.1 Objective

The Risk Gate ensures that engineering risk is identified, classified, and mitigated before implementation proceeds.

---

## 9.2 Required Inputs

The Risk Gate requires:

* task type
* files affected
* systems affected
* security relevance
* data relevance
* production relevance
* rollback considerations
* deployment considerations

---

## 9.3 Risk Levels

| Risk Level | Description                                                           | Example                                                       |
| ---------- | --------------------------------------------------------------------- | ------------------------------------------------------------- |
| Low        | Localized, low-impact change                                          | Documentation update, isolated test update                    |
| Medium     | Feature behavior changes with limited scope                           | Form validation, UI behavior, local service logic             |
| High       | Shared logic, API, security, data, or infrastructure impact           | Auth middleware, database query logic, public API             |
| Critical   | Could cause outage, data loss, security breach, or compliance failure | Production migration, permission model, destructive operation |

---

## 9.4 Risk Dimensions

The agent or engineer SHOULD assess:

* user impact
* business impact
* security impact
* data impact
* operational impact
* architecture impact
* performance impact
* compliance impact
* deployment impact
* rollback complexity

---

## 9.5 Mandatory Checks

The agent or engineer MUST ask:

1. Could this break production?
2. Could this affect user data?
3. Could this weaken security?
4. Could this change public behavior?
5. Could this break backward compatibility?
6. Could this affect performance?
7. Could this affect deployment or rollback?
8. Could this affect compliance?
9. Could this affect external integrations?
10. Could this introduce hidden operational burden?

---

## 9.6 Pass Criteria

The Risk Gate PASSES when:

* risk level is classified
* blast radius is documented
* major risk dimensions are considered
* mitigation actions are identified
* required approvals are known
* rollback considerations are documented where relevant

---

## 9.7 Fail Criteria

The Risk Gate FAILS when:

* risk level is unknown
* blast radius is unknown
* data impact is unknown for data-related changes
* security impact is unknown for security-related changes
* production impact is unknown for deployment-related changes
* rollback risk is ignored
* critical ambiguity remains unresolved

---

## 9.8 Gate Evidence Template

```text
Risk Gate Evidence

Risk level: Low / Medium / High / Critical
Blast radius:
Security impact:
Data impact:
Operational impact:
Performance impact:
Deployment impact:
Rollback complexity:
Mitigations:
Approval required: Yes / No
Gate result: PASS / FAIL / BLOCKED
```

---

# 10. Gate 4 — Implementation Gate

## 10.1 Objective

The Implementation Gate ensures that the actual change is focused, safe, understandable, and aligned with the approved plan.

---

## 10.2 Required Inputs

The Implementation Gate requires:

* implementation plan
* relevant files inspected
* selected approach
* expected files to change
* tests to add or update
* coding standard awareness
* dependency awareness

---

## 10.3 Mandatory Checks

The agent or engineer MUST confirm:

1. Is the diff limited to the task?
2. Are unrelated files untouched?
3. Is the change aligned with existing style?
4. Are naming conventions followed?
5. Are comments useful and not excessive?
6. Are public APIs preserved unless intentionally changed?
7. Are errors handled correctly?
8. Are secrets absent?
9. Are debug logs removed?
10. Are tests added or updated where behavior changed?
11. Are destructive operations avoided or approved?
12. Is the code understandable to future maintainers?

---

## 10.4 Minimal Safe Diff Rule

The implementation SHOULD be the smallest safe diff that solves the problem.

The agent or engineer SHOULD NOT:

* perform drive-by refactoring
* rename unrelated symbols
* reformat unrelated files
* move files unnecessarily
* rewrite working modules without approval
* change architecture unless required

---

## 10.5 Pass Criteria

The Implementation Gate PASSES when:

* the implementation matches the stated objective
* changes are limited and relevant
* no unrelated files are modified
* existing patterns are followed
* tests are added or updated when appropriate
* no known secrets or debug artifacts are introduced
* no public behavior changes occur unintentionally

---

## 10.6 Fail Criteria

The Implementation Gate FAILS when:

* unrelated files are modified
* the implementation changes more than necessary
* security controls are weakened
* errors are silenced
* tests are removed improperly
* public APIs are changed without call-site review
* secrets or credentials are introduced
* implementation does not match the objective

---

## 10.7 Gate Evidence Template

```text
Implementation Gate Evidence

Files changed:
Reason for each file:
Unrelated files changed: Yes / No
Public API changed: Yes / No
Tests added or updated: Yes / No
Security-sensitive change: Yes / No
Implementation notes:
Gate result: PASS / FAIL / BLOCKED
```

---

# 11. Gate 5 — Verification Gate

## 11.1 Objective

The Verification Gate ensures that the change has been checked with real evidence.

This gate prevents unsupported claims such as “it should work.”

---

## 11.2 Required Inputs

The Verification Gate requires:

* test commands
* build commands
* lint commands
* type-check commands
* manual trace notes
* failure outputs where applicable
* unverified items
* assumptions

---

## 11.3 Verification Levels

| Level   | Name                          | Description                            |
| ------- | ----------------------------- | -------------------------------------- |
| Level 0 | Assumption                    | No verification performed              |
| Level 1 | Static Inspection             | Code/config inspected                  |
| Level 2 | Local Execution               | Command or code executed locally       |
| Level 3 | Automated Tests               | Automated tests executed               |
| Level 4 | Integration Verification      | Integrated behavior verified           |
| Level 5 | Staging/Production Validation | Environment-level validation completed |

The final report MUST NOT claim a higher verification level than was actually achieved.

---

## 11.4 Mandatory Checks

The agent or engineer MUST confirm:

1. Were relevant tests run?
2. Were new tests added for changed behavior?
3. Did the test output pass or fail?
4. Was build run if configured and relevant?
5. Was lint run if configured and relevant?
6. Was type-checking run if configured and relevant?
7. Were edge cases manually traced?
8. Were failures reported honestly?
9. Were unverified items listed?
10. Were assumptions clearly labeled?

---

## 11.5 Edge Case Verification

For changed behavior, relevant edge cases SHOULD be traced.

Common edge cases include:

* null input
* undefined input
* empty input
* invalid input
* missing fields
* duplicate values
* zero
* negative values
* very large values
* unauthorized access
* expired tokens
* network failure
* timeout
* retry behavior
* concurrent requests
* dependency failure
* database failure
* file permission failure

---

## 11.6 Pass Criteria

The Verification Gate PASSES when:

* relevant verification was performed
* command outputs are summarized accurately
* failures are disclosed
* edge cases are traced where relevant
* unverified items are clearly stated
* assumptions are documented
* claims do not exceed evidence

---

## 11.7 Fail Criteria

The Verification Gate FAILS when:

* tests are claimed but not run
* output is fabricated
* failures are hidden
* unverified work is presented as verified
* edge cases are ignored for high-risk behavior
* no explanation is given for missing verification
* tests are removed to make builds pass

---

## 11.8 Gate Evidence Template

```text
Verification Gate Evidence

Verification level achieved:
Commands run:
Results:
Tests added:
Tests updated:
Manual edge cases traced:
Failures:
Not verified:
Reason not verified:
Assumptions:
Gate result: PASS / FAIL / BLOCKED
```

---

# 12. Gate 6 — Deployment Gate

## 12.1 Objective

The Deployment Gate ensures that release, rollback, operational, and production safety concerns have been addressed before deployment.

---

## 12.2 Required Inputs

The Deployment Gate requires:

* deployment impact assessment
* rollback plan
* configuration changes
* migration plan where relevant
* observability considerations
* feature flag decision
* operational owner
* release notes where relevant

---

## 12.3 Mandatory Checks

The agent or engineer MUST ask:

1. Does this change require deployment?
2. Does this change affect configuration?
3. Does this change require environment variables?
4. Does this change affect database schema?
5. Does this change require migration?
6. Can the change be rolled back?
7. Will old code work with new data?
8. Will new code work with old data?
9. Is a feature flag needed?
10. Is staged rollout needed?
11. Are logs, metrics, or alerts needed?
12. Is a runbook needed?
13. Is post-deployment verification required?

---

## 12.4 Production-Impacting Changes

The following changes SHOULD receive special deployment review:

* database migrations
* authentication changes
* authorization changes
* payment or financial logic
* user data processing
* background jobs
* queue processing
* scheduled tasks
* caching changes
* public API changes
* infrastructure changes
* dependency upgrades
* configuration changes
* logging changes involving sensitive data

---

## 12.5 Pass Criteria

The Deployment Gate PASSES when:

* deployment impact is understood
* rollback or recovery has been considered
* migration risk is documented
* configuration risk is documented
* observability needs are considered
* staged rollout needs are considered
* post-deployment verification is defined where relevant

---

## 12.6 Fail Criteria

The Deployment Gate FAILS when:

* production impact is unknown
* rollback is ignored for risky changes
* database migration lacks safety review
* configuration requirements are unknown
* observability gaps are ignored
* sensitive data logging risk is unresolved
* deployment order is unsafe or unknown

---

## 12.7 Gate Evidence Template

```text
Deployment Gate Evidence

Deployment required: Yes / No
Production impact:
Configuration changes:
Database migration: Yes / No
Rollback plan:
Feature flag required: Yes / No
Staged rollout required: Yes / No
Observability changes:
Post-deployment verification:
Gate result: PASS / FAIL / BLOCKED
```

---

# 13. Gate 7 — Reporting Gate

## 13.1 Objective

The Reporting Gate ensures that the final output is honest, complete, auditable, and useful to humans.

---

## 13.2 Required Inputs

The Reporting Gate requires:

* summary of work
* file-by-file change list
* verification evidence
* unverified items
* assumptions
* risks
* follow-ups
* confidence statement

---

## 13.3 Mandatory Final Report Sections

Every non-trivial engineering task SHOULD report:

```text
## Summary

## Changes

## Verification

## Security Review

## Performance Review

## Compatibility Review

## Assumptions

## Risks / Follow-ups

## Confidence
```

For high-risk or critical-risk tasks, also include:

```text
## Architecture Impact

## Blast Radius

## Data Safety Review

## Deployment Notes

## Rollback Plan

## Approval Requirements
```

---

## 13.4 Mandatory Checks

The agent or engineer MUST confirm:

1. Does the report state what changed?
2. Are file paths listed?
3. Does the report state why changes were made?
4. Are verification commands listed?
5. Are results accurately summarized?
6. Are failures disclosed?
7. Are unverified items listed?
8. Are assumptions listed?
9. Are risks disclosed?
10. Does the report avoid unsupported claims?

---

## 13.5 Pass Criteria

The Reporting Gate PASSES when:

* changes are described accurately
* verification is evidenced
* assumptions are disclosed
* limitations are disclosed
* risks are disclosed
* no unsupported success claims are made
* the report is useful for review and audit

---

## 13.6 Fail Criteria

The Reporting Gate FAILS when:

* the report is vague
* files changed are not listed
* tests are claimed without evidence
* assumptions are omitted
* unverified items are hidden
* risks are minimized without basis
* output is misleading

---

## 13.7 Gate Evidence Template

```text
Reporting Gate Evidence

Summary included: Yes / No
File-by-file changes included: Yes / No
Verification evidence included: Yes / No
Assumptions included: Yes / No
Risks included: Yes / No
Unverified items included: Yes / No
Confidence stated: Yes / No
Gate result: PASS / FAIL / BLOCKED
```

---

# 14. Risk-Based Gate Requirements

Not every task requires the same depth of gate evidence.

The required rigor depends on risk level.

| Risk Level | Required Gate Depth                                     |
| ---------- | ------------------------------------------------------- |
| Low        | Lightweight gate review                                 |
| Medium     | Standard gate review                                    |
| High       | Full gate review with independent review where possible |
| Critical   | Formal gate review with documented approval             |

---

## 14.1 Low-Risk Tasks

Examples:

* typo fix
* documentation formatting
* isolated test name update
* comment clarification

Minimum gates:

* Requirements Gate
* Implementation Gate
* Reporting Gate

---

## 14.2 Medium-Risk Tasks

Examples:

* small feature behavior change
* validation logic update
* isolated service change
* new unit tests

Minimum gates:

* Requirements Gate
* Architecture Gate
* Risk Gate
* Implementation Gate
* Verification Gate
* Reporting Gate

---

## 14.3 High-Risk Tasks

Examples:

* shared utility change
* public API change
* authentication logic
* authorization logic
* database query logic
* dependency upgrade

Required gates:

* Requirements Gate
* Architecture Gate
* Risk Gate
* Implementation Gate
* Verification Gate
* Deployment Gate
* Reporting Gate

Additional requirements:

* call-site review
* regression testing
* security review where relevant
* rollback consideration
* human approval where needed

---

## 14.4 Critical-Risk Tasks

Examples:

* destructive database migration
* permission model change
* production infrastructure change
* mass data update
* secrets management change
* deployment pipeline change
* incident remediation in production

Required gates:

* all gates
* formal approval
* rollback plan
* staged deployment plan
* post-deployment verification
* incident readiness review
* audit record

---

# 15. Gate Status Values

Each gate MUST be marked using one of the following statuses.

| Status         | Meaning                              |
| -------------- | ------------------------------------ |
| PASS           | Requirements satisfied with evidence |
| FAIL           | Requirements not satisfied           |
| BLOCKED        | Cannot proceed safely                |
| WAIVED         | Approved exception exists            |
| NOT APPLICABLE | Gate does not apply to this task     |

A gate MUST NOT be marked PASS without evidence.

---

# 16. Stop Conditions

AI Coding Agents and engineers MUST stop or escalate when:

* requirements are unclear and high-risk
* data loss is possible
* security impact is unknown
* production impact is unknown
* destructive action is requested
* credentials are involved
* authorization behavior may change
* public API compatibility is uncertain
* migration rollback is unknown
* verification cannot be performed for a critical change
* requested action conflicts with governance policy

---

# 17. Gate Exception Process

Gate exceptions MAY be granted only when justified and documented.

## 17.1 Required Exception Fields

```text
Gate Exception Request

Gate:
Requirement not met:
Reason:
Risk level:
Compensating control:
Approver:
Expiration:
Review date:
```

---

## 17.2 Emergency Exception

During incidents, emergency work MAY proceed with reduced upfront review only when delay would increase harm.

However, the following MUST occur after the emergency:

* document what happened
* document what gates were bypassed
* document why
* perform post-incident review
* create corrective actions
* update standards if needed

---

# 18. Gate Evidence Register

For high-risk and critical-risk tasks, teams SHOULD maintain a Gate Evidence Register.

Example:

| Gate         | Status | Evidence                             | Owner        | Date       |
| ------------ | ------ | ------------------------------------ | ------------ | ---------- |
| Requirements | PASS   | Acceptance criteria documented       | Product Lead | 2026-01-01 |
| Architecture | PASS   | ADR-012 reviewed                     | Architect    | 2026-01-01 |
| Risk         | PASS   | Risk level High, rollback documented | Tech Lead    | 2026-01-01 |
| Verification | PASS   | Unit + integration tests passing     | QA           | 2026-01-01 |
| Deployment   | PASS   | Canary rollout approved              | DevOps       | 2026-01-01 |
| Reporting    | PASS   | Final report completed               | Engineer     | 2026-01-01 |

---

# 19. AI Agent Gate Checklist

Before making changes, an AI Coding Agent SHOULD verify:

```text
[ ] I understand the task objective.
[ ] I know what “done” means.
[ ] I identified relevant files.
[ ] I inspected actual code before editing.
[ ] I searched call sites where needed.
[ ] I identified test framework and existing tests.
[ ] I classified risk level.
[ ] I planned the smallest safe change.
[ ] I avoided unrelated files.
[ ] I added or updated tests where needed.
[ ] I ran verification where possible.
[ ] I reported verification evidence.
[ ] I reported what was not verified.
[ ] I listed assumptions.
[ ] I disclosed risks.
```

---

# 20. Engineering Gate Anti-Patterns

The following patterns are prohibited or strongly discouraged.

## 20.1 Gate Theater

Creating gate documents without real evidence.

Example:

```text
Security reviewed: yes
```

without actual security review notes.

---

## 20.2 Rubber-Stamp Approval

Approving a gate without reading the evidence.

---

## 20.3 Retrospective Justification

Making a change first and inventing rationale afterward.

---

## 20.4 Verification Inflation

Claiming a higher verification level than was actually achieved.

---

## 20.5 Hidden Risk

Knowing a risk exists but omitting it from the report.

---

## 20.6 Scope Creep

Expanding the change beyond the approved objective.

---

## 20.7 Emergency Abuse

Labeling normal work as emergency work to bypass governance.

---

## 20.8 AI Confidence Without Evidence

Trusting AI-generated code because it appears plausible.

---

# 21. Examples

## 21.1 Example — Low-Risk Documentation Update

Task:

Fix a typo in README.

Required gates:

* Requirements Gate
* Implementation Gate
* Reporting Gate

Acceptable report:

```text
Summary:
Fixed typo in README.md.

Changes:
README.md — corrected spelling.

Verification:
Reviewed rendered Markdown locally.

Assumptions:
None.

Risks:
No production impact.
```

---

## 21.2 Example — Medium-Risk Validation Update

Task:

Update email validation logic.

Required gates:

* Requirements Gate
* Architecture Gate
* Risk Gate
* Implementation Gate
* Verification Gate
* Reporting Gate

Required evidence:

* validation file inspected
* call sites checked
* tests added for valid and invalid emails
* test command run
* edge cases traced

---

## 21.3 Example — High-Risk Authentication Change

Task:

Modify authentication middleware.

Required gates:

* all gates

Required evidence:

* protected routes inspected
* authorization behavior reviewed
* unauthorized access tests added
* authorized access tests added
* security review completed
* rollback considered
* deployment notes documented

---

## 21.4 Example — Critical Database Migration

Task:

Change production user table schema.

Required gates:

* all gates
* formal approval
* migration plan
* rollback plan
* backup consideration
* staging verification
* post-deployment verification

The task MUST NOT proceed if rollback and data safety are unknown.

---

# 22. Metrics

Organizations SHOULD measure engineering gate effectiveness.

## 22.1 Gate Quality Metrics

* gate failure rate
* gate waiver rate
* missing evidence rate
* late risk discovery rate
* production incident after gate pass
* verification inflation incidents
* exception approval count
* audit finding count

---

## 22.2 Engineering Outcome Metrics

* change failure rate
* deployment frequency
* lead time for changes
* mean time to recovery
* escaped defect rate
* rollback frequency
* hotfix frequency

---

## 22.3 AI Agent Metrics

* unsupported claims detected
* hallucinated API usage
* unrelated file modifications
* missed call-site checks
* unverified test claims
* risk classification accuracy
* human correction rate

---

# 23. Audit Criteria

An auditor SHOULD be able to confirm:

* gate status was recorded
* gate evidence exists
* requirements were understood
* architecture impact was reviewed
* risk level was classified
* implementation was scoped
* verification was performed or limitation documented
* deployment risk was reviewed where relevant
* final report was complete
* exceptions were approved and documented
* AI agent claims matched actual evidence

---

# 24. Relationship to Other EAIES Documents

This document operationalizes the principles defined in:

```text
Volume-I-Governance/02-Core-Principles.md
```

It is further expanded by:

```text
Volume-I-Governance/04-Risk-Based-Governance.md
Volume-II-Agent-Operating-System/01-Agent-Workflow.md
Volume-III-Engineering/03-Testing-Standard.md
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-V-Operations/01-Deployment-Safety.md
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
```

When gate requirements conflict with a stricter security, data safety, or deployment policy, the stricter policy applies.

---

# 25. Summary

Engineering Gates are mandatory checkpoints that prevent unsafe engineering work from progressing unchecked.

The seven EAIES gates are:

1. Requirements Gate
2. Architecture Gate
3. Risk Gate
4. Implementation Gate
5. Verification Gate
6. Deployment Gate
7. Reporting Gate

The core rule is simple:

```text
No gate passes without evidence.
No high-risk change proceeds without risk review.
No production-impacting change proceeds without deployment safety review.
No final report claims more than was verified.
```

---

# 26. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 27. Next Document

Continue with:

```text
Volume-I-Governance/04-Risk-Based-Governance.md
```

This next document defines how engineering risk is classified, scored, governed, escalated, and approved across AI-assisted software engineering work.
