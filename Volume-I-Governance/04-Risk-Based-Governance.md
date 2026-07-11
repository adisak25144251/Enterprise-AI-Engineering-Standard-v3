# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume I — Governance & Core Principles

# Chapter 4 — Risk-Based Governance

---

## Document Metadata

| Field             | Value                                       |
| ----------------- | ------------------------------------------- |
| Document ID       | EAIES-GOV-004                               |
| Document Name     | Risk-Based Governance                       |
| Version           | 3.0 Draft                                   |
| Status            | Normative                                   |
| Classification    | Enterprise Engineering Standard             |
| Owner             | Engineering Governance Board                |
| Review Cycle      | Quarterly                                   |
| Applies To        | Humans, AI Coding Agents, Engineering Teams |
| Related Documents | EAIES-GOV-001, EAIES-GOV-002, EAIES-GOV-003 |

---

# 1. Executive Summary

This document defines the risk-based governance model for AI-assisted software engineering under the Enterprise AI Engineering Standard (EAIES) v3.0.

Risk-based governance ensures that engineering work is controlled according to its potential impact.

Not every task requires the same level of review, testing, approval, or documentation.

A small documentation change may require lightweight review, while a production database migration, authentication change, authorization change, or deployment pipeline change requires formal risk assessment, approval, verification, rollback planning, and post-deployment monitoring.

The central rule is:

```text
The higher the risk, the stronger the governance.
```

---

# 2. Purpose

The purpose of this document is to define how engineering risk is:

* identified
* classified
* scored
* mitigated
* approved
* monitored
* reported
* audited

This document ensures that humans and AI Coding Agents do not treat all engineering changes equally.

Instead, the organization applies proportionate governance based on risk.

---

# 3. Scope

This document applies to all AI-assisted and human-performed engineering work involving:

* software code
* APIs
* databases
* infrastructure
* CI/CD pipelines
* cloud resources
* security controls
* authentication
* authorization
* logging
* observability
* deployment
* rollback
* production support
* incident remediation
* automated agents
* AI-generated code
* AI-generated configuration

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
* Data Engineers
* Product Owners
* Compliance Teams
* Internal Audit Teams

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword       | Meaning                                                |
| ------------- | ------------------------------------------------------ |
| MUST          | Mandatory requirement                                  |
| MUST NOT      | Strict prohibition                                     |
| SHALL         | Enterprise-level mandatory requirement                 |
| SHALL NOT     | Enterprise-level prohibition                           |
| SHOULD        | Strong recommendation                                  |
| SHOULD NOT    | Strong recommendation against                          |
| MAY           | Optional practice                                      |
| RISK          | Potential negative impact from an engineering activity |
| IMPACT        | Severity of harm if the risk occurs                    |
| LIKELIHOOD    | Probability that the risk may occur                    |
| MITIGATION    | Action taken to reduce risk                            |
| RESIDUAL RISK | Risk remaining after mitigation                        |
| APPROVAL      | Formal acceptance by authorized role                   |
| BLOCKED       | Cannot proceed safely                                  |

AI Coding Agents MUST clearly distinguish between verified risk, assumed risk, unknown risk, and mitigated risk.

---

# 5. Definitions

## 5.1 Risk

Risk is the possibility that an engineering change may cause negative impact.

Examples:

* production outage
* data loss
* security breach
* degraded performance
* broken API compatibility
* compliance failure
* failed deployment
* user-facing bug
* broken integration
* operational burden
* hidden maintenance cost

---

## 5.2 Risk-Based Governance

Risk-Based Governance is the practice of applying stronger controls to higher-risk work and lighter controls to lower-risk work.

Controls may include:

* additional review
* additional testing
* architecture approval
* security approval
* deployment approval
* rollback planning
* staged rollout
* post-deployment verification
* audit record

---

## 5.3 Impact

Impact measures how severe the damage would be if the risk occurs.

Impact may affect:

* users
* data
* revenue
* security
* availability
* compliance
* reputation
* internal teams
* external integrations
* operational stability

---

## 5.4 Likelihood

Likelihood measures how probable it is that a risk may occur.

Likelihood depends on:

* code complexity
* test coverage
* change size
* system maturity
* deployment complexity
* historical defect rate
* dependency reliability
* AI uncertainty
* human uncertainty
* environmental uncertainty

---

## 5.5 Residual Risk

Residual Risk is the remaining risk after mitigations are applied.

A task may proceed only when residual risk is accepted by the appropriate authority.

---

## 5.6 Risk Owner

A Risk Owner is the person or team accountable for managing and accepting risk.

Examples:

* Technical Lead
* Engineering Manager
* Architect
* Security Lead
* Product Owner
* DevOps Lead
* SRE Lead

AI Coding Agents may identify and document risk, but they do not own organizational risk acceptance.

---

# 6. Risk Governance Principles

EAIES defines the following risk governance principles.

---

## Principle 1 — Risk Must Be Visible

Risk MUST be documented clearly.

Hidden risk is unacceptable.

The agent or engineer MUST disclose:

* what may go wrong
* who may be affected
* how severe the impact could be
* what uncertainty remains
* what mitigation exists

---

## Principle 2 — Risk Must Be Classified

Every non-trivial engineering task SHOULD receive a risk classification.

At minimum, classify as:

* Low
* Medium
* High
* Critical

---

## Principle 3 — Risk Must Be Proportionately Governed

Governance effort SHOULD match risk level.

Low-risk changes should not be overburdened.

Critical-risk changes must not be under-governed.

---

## Principle 4 — Risk Must Be Reduced Before Acceptance

Risk should be mitigated before it is accepted.

Mitigations may include:

* smaller diff
* additional tests
* feature flag
* staged rollout
* rollback plan
* security review
* architecture review
* dependency pinning
* monitoring
* manual approval

---

## Principle 5 — Risk Acceptance Requires Authority

AI Coding Agents MUST NOT accept enterprise risk on behalf of the organization.

Humans with proper authority remain responsible for risk acceptance.

---

## Principle 6 — Unknown Risk Is Not Low Risk

If risk is unknown, the task MUST NOT be classified as low risk.

Unknown risk must be investigated, mitigated, escalated, or explicitly documented.

---

# 7. Risk Classification Model

EAIES defines four standard risk levels.

---

## 7.1 Low Risk

Low-risk work has limited impact and is unlikely to affect production behavior.

Examples:

* typo correction
* documentation formatting
* isolated test name update
* non-functional comment update
* local README improvement
* small internal example update

Typical controls:

* lightweight inspection
* focused implementation
* basic verification
* concise report

---

## 7.2 Medium Risk

Medium-risk work affects behavior but has limited blast radius.

Examples:

* local feature logic update
* UI validation change
* isolated service logic update
* non-critical dependency update
* unit test addition
* internal helper change with limited call sites

Typical controls:

* requirements review
* architecture inspection
* call-site review where needed
* tests added or updated
* verification evidence
* assumptions documented

---

## 7.3 High Risk

High-risk work affects shared logic, security, data, APIs, infrastructure, or production behavior.

Examples:

* public API change
* shared utility change
* database query logic change
* authentication middleware update
* authorization logic update
* payment logic update
* background job logic update
* dependency upgrade with broad impact
* CI/CD pipeline change
* production configuration change

Typical controls:

* full engineering gates
* architecture review
* security review where relevant
* regression tests
* rollback consideration
* deployment review
* human approval where needed

---

## 7.4 Critical Risk

Critical-risk work could cause production outage, data loss, security breach, compliance failure, or irreversible damage.

Examples:

* destructive database migration
* mass data update
* permission model redesign
* secrets management change
* production infrastructure replacement
* deployment pipeline rewrite
* emergency production hotfix
* authentication system migration
* encryption key rotation
* irreversible data transformation

Typical controls:

* formal risk review
* formal approval
* rollback or recovery plan
* staged deployment
* backup validation
* post-deployment verification
* incident readiness
* audit record

---

# 8. Risk Dimensions

Risk MUST be assessed across relevant dimensions.

---

## 8.1 User Impact

Questions:

```text
Could users experience errors?
Could users lose access?
Could users see incorrect data?
Could users perform unauthorized actions?
Could user trust be affected?
```

---

## 8.2 Business Impact

Questions:

```text
Could business operations stop?
Could revenue be affected?
Could service delivery be delayed?
Could customer commitments be breached?
Could internal operations be disrupted?
```

---

## 8.3 Security Impact

Questions:

```text
Could authentication be weakened?
Could authorization be bypassed?
Could secrets be exposed?
Could input validation be weakened?
Could sensitive data be logged?
Could dependency risk increase?
Could AI prompt injection risk increase?
```

---

## 8.4 Data Impact

Questions:

```text
Could data be lost?
Could data be corrupted?
Could data be duplicated?
Could data become inconsistent?
Could old code fail with new data?
Could new code fail with old data?
Could migration rollback fail?
```

---

## 8.5 Operational Impact

Questions:

```text
Could deployment fail?
Could rollback fail?
Could monitoring become insufficient?
Could alerts become noisy or silent?
Could support workload increase?
Could incident response become harder?
```

---

## 8.6 Architecture Impact

Questions:

```text
Could coupling increase?
Could cohesion decrease?
Could boundaries be violated?
Could public interfaces break?
Could technical debt increase?
Could future changes become harder?
```

---

## 8.7 Performance Impact

Questions:

```text
Could latency increase?
Could throughput decrease?
Could memory usage increase?
Could database load increase?
Could N+1 queries be introduced?
Could network round trips increase?
Could unbounded processing occur?
```

---

## 8.8 Compliance Impact

Questions:

```text
Could auditability decrease?
Could retention policies be violated?
Could access controls weaken?
Could regulated data be mishandled?
Could evidence requirements be unmet?
Could approval records be missing?
```

---

# 9. Risk Scoring Model

EAIES uses a simple impact × likelihood model.

## 9.1 Impact Score

| Score | Level    | Description                                               |
| ----- | -------- | --------------------------------------------------------- |
| 1     | Minimal  | No production impact or only cosmetic impact              |
| 2     | Minor    | Limited feature impact, easy recovery                     |
| 3     | Moderate | User-facing or operational impact, recoverable            |
| 4     | Major    | Broad user, data, security, or operational impact         |
| 5     | Severe   | Outage, data loss, security breach, or compliance failure |

---

## 9.2 Likelihood Score

| Score | Level          | Description                                          |
| ----- | -------------- | ---------------------------------------------------- |
| 1     | Rare           | Very unlikely due to simple change and strong tests  |
| 2     | Unlikely       | Possible but not expected                            |
| 3     | Possible       | Reasonably possible                                  |
| 4     | Likely         | Likely due to complexity, weak tests, or uncertainty |
| 5     | Almost Certain | Expected unless mitigated                            |

---

## 9.3 Risk Score

```text
Risk Score = Impact Score × Likelihood Score
```

---

## 9.4 Risk Score Bands

| Score | Risk Level | Governance                   |
| ----: | ---------- | ---------------------------- |
|   1–4 | Low        | Lightweight controls         |
|   5–9 | Medium     | Standard controls            |
| 10–16 | High       | Full controls                |
| 17–25 | Critical   | Formal controls and approval |

---

# 10. Risk Matrix

| Impact \ Likelihood |   1 Rare | 2 Unlikely | 3 Possible |    4 Likely | 5 Almost Certain |
| ------------------- | -------: | ---------: | ---------: | ----------: | ---------------: |
| 5 Severe            | 5 Medium |    10 High |    15 High | 20 Critical |      25 Critical |
| 4 Major             |    4 Low |   8 Medium |    12 High |     16 High |      20 Critical |
| 3 Moderate          |    3 Low |   6 Medium |   9 Medium |     12 High |          15 High |
| 2 Minor             |    2 Low |      4 Low |   6 Medium |    8 Medium |          10 High |
| 1 Minimal           |    1 Low |      2 Low |      3 Low |       4 Low |         5 Medium |

---

# 11. Risk Classification Procedure

For non-trivial engineering work, use the following procedure.

---

## Step 1 — Identify the Task Type

Classify the task as one or more of:

```text
Documentation
Test-only change
Bug fix
Feature change
Refactor
API change
Database change
Security change
Infrastructure change
CI/CD change
Dependency update
Production hotfix
Incident remediation
```

---

## Step 2 — Identify Blast Radius

Document affected areas:

```text
Files:
Modules:
Services:
APIs:
Databases:
Jobs:
Queues:
Caches:
External integrations:
Users:
Operations:
```

---

## Step 3 — Assess Impact

Assign impact score from 1 to 5.

Use the highest relevant dimension.

Example:

If code impact is minor but security impact is major, classify impact as major.

---

## Step 4 — Assess Likelihood

Assign likelihood score from 1 to 5.

Consider:

* complexity
* test coverage
* change size
* uncertainty
* dependency maturity
* production sensitivity
* AI-generated uncertainty
* historical failures

---

## Step 5 — Calculate Risk Score

Calculate:

```text
Risk Score = Impact × Likelihood
```

---

## Step 6 — Determine Risk Level

Use the risk score bands:

```text
1–4      Low
5–9      Medium
10–16    High
17–25    Critical
```

---

## Step 7 — Identify Mitigations

Possible mitigations:

* reduce scope
* split change into smaller parts
* add tests
* run regression suite
* add feature flag
* add logging or metrics
* perform security review
* perform architecture review
* create rollback plan
* stage deployment
* require approval

---

## Step 8 — Assess Residual Risk

After mitigation, reassess:

```text
Original risk:
Mitigation:
Residual risk:
Accepted by:
```

---

# 12. Required Controls by Risk Level

## 12.1 Low Risk Controls

Low-risk tasks SHOULD include:

* objective summary
* relevant file inspection
* focused change
* basic verification
* short report

Approval:

* usually self-review or peer review

---

## 12.2 Medium Risk Controls

Medium-risk tasks SHOULD include:

* requirements gate
* architecture gate
* risk gate
* implementation gate
* verification gate
* reporting gate
* tests added or updated where needed
* call-site review where relevant

Approval:

* peer review or technical lead review

---

## 12.3 High Risk Controls

High-risk tasks MUST include:

* all applicable engineering gates
* explicit risk classification
* blast radius analysis
* architecture review
* security review where relevant
* test plan
* regression verification
* deployment impact review
* rollback consideration
* final evidence-based report

Approval:

* technical lead approval
* architecture approval where relevant
* security approval where relevant
* deployment approval where relevant

---

## 12.4 Critical Risk Controls

Critical-risk tasks MUST include:

* formal risk review
* documented approval
* complete gate evidence
* rollback or recovery plan
* staged rollout plan
* backup plan where data is affected
* incident response readiness
* post-deployment verification
* audit evidence register

Approval:

* engineering manager approval
* technical lead approval
* architecture approval
* security approval where relevant
* SRE or DevOps approval where relevant
* product or business approval where relevant

---

# 13. AI-Specific Risk Factors

AI Coding Agents introduce additional risks.

## 13.1 Hallucinated APIs

Risk:

AI may generate calls to nonexistent APIs, libraries, methods, configuration keys, or files.

Mitigation:

* inspect actual documentation
* inspect installed dependencies
* search codebase
* run type-checking or tests
* report uncertainty

---

## 13.2 Unsupported Verification Claims

Risk:

AI may claim that code works without evidence.

Mitigation:

* require command output
* require verification level
* require unverified item list
* prohibit unsupported claims

---

## 13.3 Over-Broad Refactoring

Risk:

AI may rewrite large parts of a system unnecessarily.

Mitigation:

* enforce minimal safe diff
* require file-by-file justification
* prohibit unrelated changes

---

## 13.4 Hidden Assumptions

Risk:

AI may silently assume business rules, environment details, or expected behavior.

Mitigation:

* require assumptions section
* inspect existing behavior
* ask or escalate high-risk ambiguity
* compare with similar code

---

## 13.5 Plausible but Incorrect Code

Risk:

AI-generated code may look correct but fail in edge cases.

Mitigation:

* add tests
* run verification
* manually trace edge cases
* review call sites
* use static analysis where available

---

# 14. Risk Escalation Rules

Risk MUST be escalated when:

* production impact is possible and unclear
* data loss is possible
* security behavior may change
* authorization behavior may change
* authentication behavior may change
* destructive operations are requested
* rollback is unknown
* public API compatibility is uncertain
* compliance impact is possible
* verification cannot be performed for high-risk change
* AI uncertainty remains high
* business rules are ambiguous

---

# 15. Risk Acceptance Rules

Risk acceptance MUST be explicit for high-risk and critical-risk tasks.

## 15.1 Who May Accept Risk

| Risk Level | Risk Acceptance Authority                           |
| ---------- | --------------------------------------------------- |
| Low        | Engineer or AI-assisted self-review                 |
| Medium     | Peer reviewer or Technical Lead                     |
| High       | Technical Lead plus relevant owner                  |
| Critical   | Engineering Manager plus required governance owners |

---

## 15.2 AI Agents Cannot Accept Enterprise Risk

AI Coding Agents MAY:

* identify risk
* classify risk
* suggest mitigations
* document residual risk
* recommend escalation

AI Coding Agents MUST NOT:

* approve production risk
* approve security risk
* approve data loss risk
* approve compliance exceptions
* approve destructive actions

---

# 16. Risk Register

For high-risk and critical-risk work, teams SHOULD maintain a Risk Register.

## 16.1 Risk Register Template

```text
Risk ID:
Task:
Risk description:
Risk level:
Impact score:
Likelihood score:
Risk score:
Blast radius:
Mitigation:
Residual risk:
Risk owner:
Approval:
Review date:
Status:
```

---

## 16.2 Example Risk Register Entry

```text
Risk ID: RISK-2026-001
Task: Update authentication middleware
Risk description: Unauthorized users may gain access if role check fails.
Risk level: High
Impact score: 5
Likelihood score: 3
Risk score: 15
Blast radius: All protected routes
Mitigation: Add regression tests for authorized and unauthorized access.
Residual risk: Medium
Risk owner: Security Lead
Approval: Required before deployment
Review date: 2026-01-01
Status: Open
```

---

# 17. Risk Mitigation Patterns

## 17.1 Reduce Scope

Split large changes into smaller, independently verifiable changes.

---

## 17.2 Add Tests

Add tests for:

* normal path
* edge cases
* failure path
* security path
* regression case

---

## 17.3 Use Feature Flags

Feature flags help reduce deployment risk by separating deploy from release.

---

## 17.4 Use Staged Rollout

Roll out gradually:

```text
Internal
↓
Small percentage
↓
Expanded percentage
↓
Full release
```

---

## 17.5 Add Observability

Add or verify:

* logs
* metrics
* traces
* alerts
* dashboards
* health checks

---

## 17.6 Create Rollback Plan

Define:

* rollback command
* rollback owner
* rollback trigger
* rollback validation
* data recovery path

---

## 17.7 Require Independent Review

Use independent review for:

* security logic
* data migrations
* infrastructure changes
* production hotfixes
* critical dependencies
* public API changes

---

# 18. Risk Review Checklist

Use this checklist before implementing medium-risk or higher tasks.

```text
[ ] Task objective is clear.
[ ] Expected behavior is documented.
[ ] Non-goals are documented.
[ ] Relevant files are identified.
[ ] Relevant files are inspected.
[ ] Call sites are checked where needed.
[ ] Public API impact is known.
[ ] Data impact is known.
[ ] Security impact is known.
[ ] Performance impact is considered.
[ ] Operational impact is considered.
[ ] Deployment impact is considered.
[ ] Rollback complexity is considered.
[ ] Risk level is classified.
[ ] Mitigations are identified.
[ ] Residual risk is documented.
[ ] Approval requirements are known.
```

---

# 19. AI Agent Risk Checklist

Before changing code, an AI Coding Agent SHOULD complete:

```text
[ ] I understand the requested outcome.
[ ] I identified what must not change.
[ ] I inspected relevant files.
[ ] I searched call sites where relevant.
[ ] I checked whether this affects public API.
[ ] I checked whether this affects database or persistence.
[ ] I checked whether this affects authentication or authorization.
[ ] I checked whether this affects deployment or configuration.
[ ] I classified risk level.
[ ] I identified blast radius.
[ ] I planned the smallest safe change.
[ ] I identified verification commands.
[ ] I identified assumptions.
[ ] I identified unresolved unknowns.
[ ] I will not claim verification without evidence.
```

---

# 20. Stop Conditions

The AI Coding Agent or engineer MUST stop, escalate, or request approval when:

* task may delete data
* task may modify production data
* task may expose secrets
* task may weaken authentication
* task may weaken authorization
* task may change encryption or key management
* task may alter financial logic
* task may change audit logging
* task may alter compliance controls
* task may break public API compatibility
* task may require irreversible migration
* task may require production credentials
* task requires destructive command execution
* risk is unknown and potentially high
* user request conflicts with governance standards

---

# 21. Risk-Based Verification Requirements

Verification depth depends on risk.

| Risk Level | Minimum Verification                                                                                 |
| ---------- | ---------------------------------------------------------------------------------------------------- |
| Low        | Static inspection or simple local check                                                              |
| Medium     | Relevant tests, lint/type-check where configured                                                     |
| High       | Unit tests, regression tests, security/performance review where relevant                             |
| Critical   | Full test plan, staging validation where possible, rollback verification, post-deployment validation |

---

## 21.1 Low-Risk Verification

Acceptable evidence:

* file inspected
* Markdown preview checked
* simple command executed
* no production impact stated

---

## 21.2 Medium-Risk Verification

Expected evidence:

* relevant test command
* tests added or updated if behavior changed
* manual edge-case trace
* lint or type-check where configured

---

## 21.3 High-Risk Verification

Expected evidence:

* unit tests
* integration or regression tests
* security review where relevant
* architecture review where relevant
* call-site inspection
* rollback consideration

---

## 21.4 Critical-Risk Verification

Expected evidence:

* full verification plan
* staging validation where available
* migration validation where relevant
* backup or recovery confirmation
* rollback validation
* monitoring plan
* post-deployment verification plan
* formal approval record

---

# 22. Risk-Based Reporting Requirements

Every non-trivial final report SHOULD include:

```text
## Summary

## Risk Classification

## Blast Radius

## Changes

## Verification

## Security Review

## Data Safety Review

## Deployment / Rollback Notes

## Assumptions

## Residual Risk

## Approval Requirements

## Confidence
```

For low-risk tasks, a shorter report MAY be used.

For high-risk and critical-risk tasks, the full report is mandatory.

---

# 23. Confidence Model

Confidence MUST be based on evidence, not optimism.

## 23.1 Confidence Categories

```text
Implementation Confidence:
Verification Confidence:
Architecture Confidence:
Security Confidence:
Deployment Confidence:
```

---

## 23.2 Confidence Levels

| Level   | Meaning                                      |
| ------- | -------------------------------------------- |
| High    | Strong evidence exists                       |
| Medium  | Some evidence exists, but limitations remain |
| Low     | Limited evidence or significant uncertainty  |
| Unknown | Not enough information                       |

---

## 23.3 Confidence Rule

The agent or engineer MUST NOT state high confidence when:

* tests were not run
* relevant files were not inspected
* call sites were not checked
* security impact is unknown
* data impact is unknown
* deployment impact is unknown
* assumptions are high-impact

---

# 24. Risk Anti-Patterns

## 24.1 Treating Unknown as Low Risk

Unknown impact is not low impact.

---

## 24.2 Hiding Residual Risk

Known residual risk must be disclosed.

---

## 24.3 Over-Trusting AI Output

AI-generated code must be inspected and verified.

---

## 24.4 Skipping Rollback Planning

Production-impacting changes require rollback or recovery thinking.

---

## 24.5 Ignoring Blast Radius

Shared utilities, middleware, and public APIs often have broad blast radius.

---

## 24.6 Accepting Risk Without Authority

Only authorized humans may accept organizational risk.

---

## 24.7 Confusing Local Success With Production Safety

Passing local tests does not automatically mean production readiness.

---

## 24.8 Reducing Tests to Reduce Risk Appearance

Removing tests hides risk; it does not reduce risk.

---

# 25. Examples

## 25.1 Low-Risk Example

Task:

Fix spelling in documentation.

Risk assessment:

```text
Impact: 1
Likelihood: 1
Risk score: 1
Risk level: Low
```

Controls:

* inspect file
* edit typo
* preview Markdown if needed
* concise report

---

## 25.2 Medium-Risk Example

Task:

Change client-side form validation.

Risk assessment:

```text
Impact: 2
Likelihood: 3
Risk score: 6
Risk level: Medium
```

Controls:

* inspect validation logic
* inspect tests
* add tests for valid and invalid inputs
* run test suite
* report edge cases

---

## 25.3 High-Risk Example

Task:

Modify shared API response formatter.

Risk assessment:

```text
Impact: 4
Likelihood: 3
Risk score: 12
Risk level: High
```

Controls:

* inspect all call sites
* verify API compatibility
* add regression tests
* review serialization behavior
* check clients
* document compatibility risk

---

## 25.4 Critical-Risk Example

Task:

Run production data migration that deletes duplicate records.

Risk assessment:

```text
Impact: 5
Likelihood: 4
Risk score: 20
Risk level: Critical
```

Controls:

* formal approval
* backup validation
* dry run
* migration script review
* rollback or recovery plan
* staged execution
* post-migration verification
* audit record

---

# 26. Audit Criteria

An auditor SHOULD be able to verify that:

* risk level was classified
* risk score was justified
* impact and likelihood were assessed
* blast radius was documented
* mitigations were identified
* residual risk was disclosed
* approval authority matched risk level
* verification matched risk level
* final report did not exaggerate confidence
* AI-generated claims were supported by evidence
* exceptions were documented
* high-risk changes had appropriate review
* critical-risk changes had formal approval

---

# 27. Relationship to Other EAIES Documents

This document expands the governance model defined in:

```text
Volume-I-Governance/01-Governance-Model.md
```

It operationalizes the principles defined in:

```text
Volume-I-Governance/02-Core-Principles.md
```

It works together with:

```text
Volume-I-Governance/03-Engineering-Gates.md
```

It is further expanded by:

```text
Volume-IV-Security-Risk-Compliance/04-Compliance-Mapping.md
Volume-V-Operations/01-Deployment-Safety.md
Volume-V-Operations/03-Rollback-Plan.md
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
```

When conflict occurs, the stricter safety, security, data protection, or compliance requirement applies.

---

# 28. Summary

Risk-Based Governance ensures that engineering work is controlled according to potential impact.

The core rules are:

1. Every non-trivial task should be risk classified.
2. Unknown risk is not low risk.
3. Higher-risk work requires stronger controls.
4. AI agents may identify risk but cannot accept enterprise risk.
5. High-risk and critical-risk work require documented mitigation.
6. Production-impacting changes require rollback or recovery planning.
7. Verification depth must match risk level.
8. Final reports must disclose residual risk honestly.

The purpose is not to slow engineering down.

The purpose is to make engineering safer, more predictable, more auditable, and more production-ready.

---

# 29. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 30. Volume I Completion Note

This document completes the first core governance set of Volume I:

```text
Volume-I-Governance/README.md
Volume-I-Governance/01-Governance-Model.md
Volume-I-Governance/02-Core-Principles.md
Volume-I-Governance/03-Engineering-Gates.md
Volume-I-Governance/04-Risk-Based-Governance.md
```

After saving this file, continue with:

```text
Volume-II-Agent-Operating-System/README.md
```

Volume II defines how AI Coding Agents must operate step-by step during real engineering work.
