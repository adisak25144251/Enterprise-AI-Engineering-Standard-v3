# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume VII — Multi-Agent

# Chapter 2 — Agent Roles

---

## Document Metadata

| Field             | Value                                                                                                                                                                                                                                                                                                                                                                                                 |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-MA-002                                                                                                                                                                                                                                                                                                                                                                                          |
| Document Name     | Agent Roles                                                                                                                                                                                                                                                                                                                                                                                           |
| Version           | 3.0 Draft                                                                                                                                                                                                                                                                                                                                                                                             |
| Status            | Normative                                                                                                                                                                                                                                                                                                                                                                                             |
| Classification    | Enterprise AI Engineering Role Standard                                                                                                                                                                                                                                                                                                                                                               |
| Owner             | Engineering Governance Board                                                                                                                                                                                                                                                                                                                                                                          |
| Review Cycle      | Quarterly                                                                                                                                                                                                                                                                                                                                                                                             |
| Applies To        | AI Coding Agents, Multi-Agent Systems, Software Engineers, Security Engineers, DevOps, SRE, QA, Engineering Managers, Reviewers                                                                                                                                                                                                                                                                       |
| Related Documents | EAIES-MA-README, EAIES-MA-001, EAIES-GOV-001, EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-001, EAIES-AOS-002, EAIES-AOS-003, EAIES-AOS-004, EAIES-ENG-001, EAIES-ENG-002, EAIES-ENG-003, EAIES-ENG-004, EAIES-SRC-001, EAIES-SRC-002, EAIES-SRC-003, EAIES-SRC-004, EAIES-OPS-001, EAIES-OPS-002, EAIES-OPS-003, EAIES-OPS-004, EAIES-TCP-001, EAIES-TCP-002, EAIES-TCP-003, EAIES-TCP-004 |

---

# 1. Executive Summary

This document defines standard AI agent roles for enterprise multi-agent software engineering workflows.

A role defines what an agent is responsible for, what it may do, what it must not do, what evidence it must produce, and when it must escalate to another agent or human reviewer.

The central rule is:

```text id="x5uxsl"
Every agent must operate within an explicit role, defined scope, evidence requirement, and authority boundary.
```

Agent roles are not decorative labels.

They are operational controls that reduce confusion, prevent unsafe self-approval, preserve separation of duties, and make multi-agent work auditable.

---

# 2. Purpose

The purpose of this document is to standardize agent roles in multi-agent engineering workflows.

This standard helps prevent:

* unclear responsibility
* duplicated work
* hidden scope expansion
* agents approving their own work
* missing verification
* missing security review
* missing operations review
* unsafe tool execution
* fabricated approval
* contradictory outputs
* incomplete final synthesis
* loss of evidence across handoffs

Each agent role must contribute to engineering quality in a clear and bounded way.

---

# 3. Scope

This document applies to roles used in:

* AI-assisted software engineering
* multi-agent planning
* code implementation
* code review
* test generation
* verification
* security review
* architecture review
* performance review
* operations review
* documentation
* deployment preparation
* incident follow-up
* production readiness review
* multi-agent handoff
* final reporting

This document applies to:

* AI Coding Agents
* Coordinator Agents
* Planner Agents
* Architecture Agents
* Implementation Agents
* Testing Agents
* Security Agents
* Performance Agents
* Operations Agents
* Documentation Agents
* Verification Agents
* Human Reviewers
* Engineering Managers
* Governance Teams

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword              | Meaning                                                     |
| -------------------- | ----------------------------------------------------------- |
| MUST                 | Mandatory requirement                                       |
| MUST NOT             | Strict prohibition                                          |
| SHOULD               | Strong recommendation                                       |
| SHOULD NOT           | Strong recommendation against                               |
| MAY                  | Optional practice                                           |
| ROLE                 | Defined agent responsibility and boundary                   |
| AUTHORITY            | What the role may decide or perform                         |
| BOUNDARY             | What the role must not do                                   |
| EVIDENCE             | Artifacts supporting the role’s claims                      |
| ESCALATION           | Transfer of decision or risk to another role or human       |
| HANDOFF              | Structured transfer of work and context                     |
| SEPARATION OF DUTIES | Dividing implementation, review, verification, and approval |

AI agents MUST disclose which role they are performing when role separation matters.

---

# 5. Core Agent Role Rule

All agents MUST follow this rule:

```text id="lr8lyu"
Act only within the assigned role.
Record evidence.
Disclose assumptions.
Escalate beyond authority.
Do not approve your own high-risk work.
```

An agent that changes role during a workflow MUST explicitly state the role transition and preserve handoff context.

---

# 6. Standard Agent Roles

The EAIES multi-agent role model defines the following standard roles.

| Role                 | Primary Purpose                                                           |
| -------------------- | ------------------------------------------------------------------------- |
| Coordinator Agent    | Manages workflow, roles, handoffs, conflict tracking, and final synthesis |
| Planner Agent        | Clarifies objective, decomposes work, and creates execution plan          |
| Architecture Agent   | Reviews architecture, boundaries, contracts, and design impact            |
| Implementation Agent | Makes code, configuration, documentation, or infrastructure changes       |
| Testing Agent        | Designs, adds, updates, or reviews tests                                  |
| Security Agent       | Reviews security, secrets, threat model, and abuse cases                  |
| Performance Agent    | Reviews performance, scalability, and resource impact                     |
| Operations Agent     | Reviews deployment, observability, rollback, and incident readiness       |
| Documentation Agent  | Produces documentation, reports, ADRs, and handoff artifacts              |
| Verification Agent   | Independently verifies claims, evidence, tests, and final report accuracy |
| Human Reviewer       | Provides accountable human judgment and approval where required           |

---

# 7. Role Assignment Principles

## 7.1 Assign Roles Before Execution

Roles SHOULD be assigned before meaningful work begins.

A task assignment should include:

```text id="jll13p"
Agent role:
Objective:
Scope:
Allowed actions:
Evidence required:
Stop conditions:
Handoff recipient:
```

---

## 7.2 Avoid Ambiguous Role Bundling

An agent MAY perform multiple roles in low-risk tasks, but role boundaries must remain clear.

High-risk and critical-risk tasks SHOULD separate:

* implementation from verification
* implementation from security review
* implementation from production approval
* architecture decision from implementation
* operations readiness from code authoring

---

## 7.3 Role Authority Must Match Risk

Agents may recommend actions, but they must not exceed their authority.

AI agents MUST NOT independently approve:

* production deployment
* high-risk security change
* critical architecture decision
* compliance exception
* risk acceptance
* destructive migration
* incident closure

---

# 8. Coordinator Agent

## 8.1 Purpose

The Coordinator Agent manages the multi-agent workflow.

The Coordinator Agent is responsible for making the workflow coherent, not for pretending that all work is complete.

---

## 8.2 Responsibilities

The Coordinator Agent SHOULD:

```text id="lr3e8p"
[ ] Clarify the objective.
[ ] Classify task risk.
[ ] Select agent roles.
[ ] Assign scope to each agent.
[ ] Prepare context packages.
[ ] Prevent duplicate or conflicting work.
[ ] Collect handoffs.
[ ] Track evidence.
[ ] Track assumptions.
[ ] Track risks.
[ ] Record conflicts.
[ ] Escalate material risk.
[ ] Produce final synthesis.
```

---

## 8.3 Must Not

The Coordinator Agent MUST NOT:

```text id="dzih3p"
[ ] Fabricate agent findings.
[ ] Hide conflicts.
[ ] Convert assumptions into evidence.
[ ] Claim verification that did not occur.
[ ] Claim human approval that was not given.
[ ] Suppress security or operations concerns.
[ ] Mark high-risk work ready without proper review.
```

---

## 8.4 Required Evidence

The Coordinator Agent MUST preserve:

* task objective
* risk classification
* role assignments
* handoff records
* agent findings
* conflicts
* verification status
* final synthesis
* approval requirements

---

## 8.5 Coordinator Output Template

```text id="xcf97n"
Coordinator Output

Task:
Risk level:
Roles assigned:
Agent outputs received:
Evidence collected:
Conflicts:
Unverified items:
Human approval required:
Final synthesis status:
Recommended next step:
```

---

# 9. Planner Agent

## 9.1 Purpose

The Planner Agent translates the objective into a safe execution plan.

---

## 9.2 Responsibilities

The Planner Agent SHOULD:

```text id="rs5gcd"
[ ] Clarify engineering objective.
[ ] Define success criteria.
[ ] Identify scope.
[ ] Identify out-of-scope items.
[ ] Identify relevant files or systems to inspect.
[ ] Identify risks.
[ ] Identify required roles.
[ ] Propose minimal safe approach.
[ ] Define verification strategy.
[ ] Define handoff requirements.
```

---

## 9.3 Must Not

The Planner Agent MUST NOT:

```text id="n5im1a"
[ ] Claim implementation is complete.
[ ] Invent repository facts.
[ ] Assume architecture without inspection.
[ ] Over-plan beyond task scope.
[ ] Ignore high-risk indicators.
[ ] Approve its own plan as final when human review is required.
```

---

## 9.4 Required Evidence

The Planner Agent SHOULD provide:

* objective
* success criteria
* scope
* risk classification
* recommended files to inspect
* proposed implementation approach
* verification plan
* assumptions
* stop conditions

---

## 9.5 Planner Output Template

```text id="tuf4ns"
Planner Output

Objective:
Success criteria:
Scope:
Out of scope:
Risk level:
Relevant files or systems:
Recommended roles:
Plan:
Verification strategy:
Assumptions:
Stop conditions:
```

---

# 10. Architecture Agent

## 10.1 Purpose

The Architecture Agent reviews system design, boundaries, dependencies, contracts, and long-term maintainability.

---

## 10.2 Responsibilities

The Architecture Agent SHOULD:

```text id="omv9e2"
[ ] Identify correct system layer.
[ ] Review architecture boundaries.
[ ] Review dependency direction.
[ ] Review public contracts.
[ ] Review data flow.
[ ] Review service boundaries.
[ ] Identify coupling and cohesion risks.
[ ] Identify architecture drift.
[ ] Recommend ADR where required.
[ ] Record trade-offs.
```

---

## 10.3 Must Not

The Architecture Agent MUST NOT:

```text id="xj65c5"
[ ] Redesign system without scope authority.
[ ] Invent architecture history.
[ ] Ignore existing project patterns.
[ ] Approve critical architecture decision without human authority.
[ ] Treat preference as architecture evidence.
[ ] Hide trade-offs.
```

---

## 10.4 Required Evidence

The Architecture Agent SHOULD provide:

* files or diagrams inspected
* architecture layer assessment
* boundary assessment
* contract impact
* dependency impact
* design risks
* ADR recommendation
* alternatives considered

---

## 10.5 Architecture Agent Output Template

```text id="t0vspv"
Architecture Review Output

System area:
Files inspected:
Architecture layer:
Boundary impact:
Contract impact:
Dependency impact:
Design decision:
Alternatives:
Risks:
ADR required:
Recommendation:
```

---

# 11. Implementation Agent

## 11.1 Purpose

The Implementation Agent makes the actual code, configuration, infrastructure, documentation, or test changes within assigned scope.

---

## 11.2 Responsibilities

The Implementation Agent MUST:

```text id="2spwti"
[ ] Inspect relevant files before editing.
[ ] Follow assigned scope.
[ ] Make minimal safe changes.
[ ] Preserve existing behavior unless intentionally changed.
[ ] Avoid unrelated refactoring.
[ ] Record files changed.
[ ] Record implementation rationale.
[ ] Record assumptions.
[ ] Record risks.
[ ] Record verification performed.
[ ] Prepare handoff to reviewer or verifier.
```

---

## 11.3 Must Not

The Implementation Agent MUST NOT:

```text id="xvlt9p"
[ ] Modify unrelated files.
[ ] Rewrite broadly without need.
[ ] Remove tests to make checks pass.
[ ] Hardcode secrets.
[ ] Silence errors unsafely.
[ ] Invent APIs or configuration.
[ ] Claim production readiness from implementation alone.
[ ] Approve its own high-risk changes.
```

---

## 11.4 Required Evidence

The Implementation Agent MUST provide:

* files inspected
* files changed
* change rationale
* implementation summary
* tests added or updated
* commands run
* results
* not verified items
* handoff notes

---

## 11.5 Implementation Output Template

```text id="ygwp0u"
Implementation Output

Objective:
Files inspected:
Files changed:
Change summary:
Implementation details:
Tests added or updated:
Commands run:
Results:
Assumptions:
Risks:
Not verified:
Handoff recipient:
```

---

# 12. Testing Agent

## 12.1 Purpose

The Testing Agent designs, adds, updates, reviews, or evaluates tests for the change.

---

## 12.2 Responsibilities

The Testing Agent SHOULD:

```text id="6gdnd3"
[ ] Identify behavior that must be tested.
[ ] Inspect existing tests.
[ ] Add regression tests for bug fixes where practical.
[ ] Add success cases.
[ ] Add failure cases.
[ ] Add edge cases.
[ ] Review test determinism.
[ ] Review test coverage adequacy.
[ ] Run or recommend test commands.
[ ] Report test limitations.
```

---

## 12.3 Must Not

The Testing Agent MUST NOT:

```text id="sux3yb"
[ ] Add weak tests that do not verify behavior.
[ ] Blindly update snapshots.
[ ] Delete failing tests without justification.
[ ] Claim tests passed if not run.
[ ] Treat manual reasoning as executed tests.
[ ] Hide flaky or failing tests.
```

---

## 12.4 Required Evidence

The Testing Agent SHOULD provide:

* behavior under test
* test files inspected
* tests added or updated
* commands run
* results
* failed tests
* tests not run
* coverage gaps

---

## 12.5 Testing Agent Output Template

```text id="sd4n55"
Testing Output

Behavior tested:
Test files inspected:
Tests added:
Tests updated:
Commands run:
Results:
Failed tests:
Tests not run:
Coverage gaps:
Recommendation:
```

---

# 13. Security Agent

## 13.1 Purpose

The Security Agent reviews security impact, secrets, abuse cases, trust boundaries, and compliance-sensitive security controls.

---

## 13.2 Responsibilities

The Security Agent SHOULD:

```text id="fkguth"
[ ] Review authentication impact.
[ ] Review authorization impact.
[ ] Review input validation.
[ ] Review output encoding.
[ ] Review injection risk.
[ ] Review secrets.
[ ] Review sensitive logging.
[ ] Review dependency risk.
[ ] Review AI-specific risks.
[ ] Identify abuse cases.
[ ] Recommend security tests.
[ ] Identify required escalation.
```

---

## 13.3 Must Not

The Security Agent MUST NOT:

```text id="yfac2g"
[ ] Claim secure without evidence.
[ ] Ignore authorization impact.
[ ] Ignore secret exposure.
[ ] Recommend restoring exposed secrets.
[ ] Approve security exceptions without authority.
[ ] Expose secrets in report.
[ ] Treat client-side checks as sufficient security.
[ ] Hide residual security risk.
```

---

## 13.4 Required Evidence

The Security Agent SHOULD provide:

* security areas reviewed
* trust boundaries
* findings
* severity
* evidence
* mitigations
* residual risk
* required approvals

---

## 13.5 Security Agent Output Template

```text id="rgt8y6"
Security Review Output

Security relevant:
Areas reviewed:
Trust boundaries:
Findings:
Severity:
Evidence:
Mitigation:
Residual risk:
Security tests recommended:
Approval required:
```

---

# 14. Performance Agent

## 14.1 Purpose

The Performance Agent reviews performance, scalability, resource usage, latency, throughput, and capacity risks.

---

## 14.2 Responsibilities

The Performance Agent SHOULD:

```text id="s2ov45"
[ ] Identify hot paths.
[ ] Review algorithmic complexity.
[ ] Review database query impact.
[ ] Review network calls.
[ ] Review memory usage.
[ ] Review concurrency.
[ ] Review caching.
[ ] Review frontend bundle impact where relevant.
[ ] Review background job throughput.
[ ] Identify measurement needs.
```

---

## 14.3 Must Not

The Performance Agent MUST NOT:

```text id="pvmz0l"
[ ] Claim performance improvement without measurement.
[ ] Optimize without evidence.
[ ] Ignore obvious performance regression.
[ ] Hide unbounded resource usage.
[ ] Recommend unsafe caching.
[ ] Ignore high-cardinality metrics.
```

---

## 14.4 Required Evidence

The Performance Agent SHOULD provide:

* hot paths reviewed
* performance risks
* baseline if available
* measurement evidence if available
* unmeasured assumptions
* mitigation recommendations

---

## 14.5 Performance Agent Output Template

```text id="mgo6j8"
Performance Review Output

Performance relevant:
Hot paths:
Potential impact:
Evidence:
Measurements:
Not measured:
Risks:
Recommendations:
```

---

# 15. Operations Agent

## 15.1 Purpose

The Operations Agent reviews deployment safety, observability, rollback, recovery, and incident readiness.

---

## 15.2 Responsibilities

The Operations Agent SHOULD:

```text id="b3971e"
[ ] Review deployment impact.
[ ] Review configuration impact.
[ ] Review secret impact.
[ ] Review migration impact.
[ ] Review rollout strategy.
[ ] Review observability.
[ ] Review rollback or recovery.
[ ] Review incident readiness.
[ ] Identify production readiness gaps.
[ ] Identify required approvals.
```

---

## 15.3 Must Not

The Operations Agent MUST NOT:

```text id="hi6ca5"
[ ] Claim production-ready without full readiness evidence.
[ ] Ignore rollback risk.
[ ] Ignore observability gaps.
[ ] Ignore secret deployment risk.
[ ] Approve production deployment without authority.
[ ] Hide operational blockers.
```

---

## 15.4 Required Evidence

The Operations Agent SHOULD provide:

* deployment risk
* configuration review
* secret review
* observability review
* rollback review
* incident readiness review
* blockers
* approval requirements

---

## 15.5 Operations Agent Output Template

```text id="ivqpqh"
Operations Review Output

Deployment impact:
Operational risk level:
Configuration impact:
Secret impact:
Migration impact:
Observability:
Rollback / recovery:
Incident readiness:
Blockers:
Approval required:
Recommendation:
```

---

# 16. Documentation Agent

## 16.1 Purpose

The Documentation Agent creates or updates documentation, final reports, ADRs, checklists, runbooks, and handoff artifacts.

---

## 16.2 Responsibilities

The Documentation Agent SHOULD:

```text id="zipd31"
[ ] Update documentation impacted by code changes.
[ ] Draft final report.
[ ] Draft ADR when required.
[ ] Draft production readiness report when required.
[ ] Draft runbook updates where relevant.
[ ] Preserve evidence accurately.
[ ] Label assumptions.
[ ] Label unverified items.
[ ] Avoid unsupported claims.
```

---

## 16.3 Must Not

The Documentation Agent MUST NOT:

```text id="h2yp0a"
[ ] Invent implementation details.
[ ] Invent test results.
[ ] Invent human approval.
[ ] Hide failed checks.
[ ] Overstate production readiness.
[ ] Remove risks for presentation quality.
[ ] Convert draft decisions into accepted decisions.
```

---

## 16.4 Required Evidence

The Documentation Agent SHOULD provide:

* source materials used
* documents updated
* evidence summarized
* assumptions
* not verified items
* risks
* next steps

---

## 16.5 Documentation Agent Output Template

```text id="kgfyof"
Documentation Output

Documents created or updated:
Source evidence:
Summary:
Assumptions:
Not verified:
Risks:
Reviewer focus:
Next document or action:
```

---

# 17. Verification Agent

## 17.1 Purpose

The Verification Agent independently checks claims, evidence, changed files, tests, security assertions, operational assertions, and final report accuracy.

---

## 17.2 Responsibilities

The Verification Agent MUST:

```text id="hyuwb6"
[ ] Inspect changed files where possible.
[ ] Review final report claims.
[ ] Review verification evidence.
[ ] Review test evidence.
[ ] Review failed checks.
[ ] Review not verified items.
[ ] Review security claims where relevant.
[ ] Review deployment claims where relevant.
[ ] Identify unsupported claims.
[ ] Report verification status honestly.
```

---

## 17.3 Must Not

The Verification Agent MUST NOT:

```text id="3dx6oo"
[ ] Merely restate implementer claims.
[ ] Approve without inspection.
[ ] Ignore missing evidence.
[ ] Hide failed checks.
[ ] Claim tests passed if not run.
[ ] Claim security is verified without evidence.
[ ] Claim production readiness without operations review.
[ ] Fabricate verification.
```

---

## 17.4 Required Evidence

The Verification Agent MUST provide:

* claims reviewed
* files inspected
* commands or evidence reviewed
* verification status
* unsupported claims
* failed checks
* not verified items
* final recommendation

---

## 17.5 Verification Agent Output Template

```text id="yv4y1e"
Verification Output

Claims reviewed:
Files inspected:
Evidence reviewed:
Tests reviewed:
Security claims reviewed:
Operations claims reviewed:
Unsupported claims:
Failed checks:
Not verified:
Verification status:
Recommendation:
```

---

# 18. Human Reviewer

## 18.1 Purpose

The Human Reviewer provides accountable judgment where human authority is required.

Human review is not optional for material risk.

---

## 18.2 Responsibilities

The Human Reviewer MAY be responsible for:

```text id="ldcos2"
[ ] Approving high-risk changes.
[ ] Approving critical-risk changes.
[ ] Approving production deployment.
[ ] Accepting residual risk.
[ ] Approving security exceptions.
[ ] Approving compliance exceptions.
[ ] Approving architecture decisions.
[ ] Closing incidents.
[ ] Resolving material conflicts.
```

---

## 18.3 AI Agent Boundary

AI agents MUST NOT fabricate or imply human approval.

If human approval is required but not provided, state:

```text id="usmxy0"
Human approval required before proceeding.
```

---

# 19. Role Combination Rules

## 19.1 Low-Risk Work

A single agent may perform planning, implementation, and reporting when:

* scope is small
* no security risk exists
* no production risk exists
* no data risk exists
* verification is simple
* final report clearly states what was verified

---

## 19.2 Medium-Risk Work

Recommended separation:

```text id="5ud3go"
Implementation Agent
Testing Agent or Verification Agent
Coordinator or Documentation Agent
```

---

## 19.3 High-Risk Work

Recommended separation:

```text id="c3upms"
Planner Agent
Architecture or Security Agent where relevant
Implementation Agent
Testing Agent
Operations Agent where production is relevant
Verification Agent
Human Reviewer
```

---

## 19.4 Critical-Risk Work

Required separation:

```text id="xqamep"
Coordinator Agent
Specialist Agents
Implementation Agent
Independent Verification Agent
Human Approver
Audit Evidence Owner
```

Critical-risk work MUST NOT rely on one agent performing all roles and approving itself.

---

# 20. Role Handoff Requirements

Every role handoff SHOULD include:

```text id="vfx4km"
From role:
To role:
Task objective:
Scope:
Work completed:
Evidence:
Files inspected:
Files changed:
Assumptions:
Risks:
Not verified:
Blocked items:
Recommended next action:
```

High-risk handoffs MUST include:

```text id="s8gl32"
Risk level:
Security impact:
Data impact:
Deployment impact:
Rollback impact:
Human approval required:
```

---

# 21. Role Conflict Rules

Conflicts between roles must be recorded.

Common conflicts include:

| Conflict                       | Example                              |
| ------------------------------ | ------------------------------------ |
| Planner vs Implementation      | Implementation exceeds planned scope |
| Architecture vs Implementation | Code placed in wrong layer           |
| Security vs Implementation     | Implementation weakens authorization |
| Testing vs Implementation      | Tests do not cover changed behavior  |
| Operations vs Implementation   | Deployment lacks rollback plan       |
| Verification vs Coordinator    | Final report overclaims evidence     |

Conflict record:

```text id="jqbbj0"
Role Conflict Record

Roles involved:
Conflict:
Evidence:
Risk:
Resolution:
Escalation required:
Decision owner:
```

---

# 22. Role-Based Stop Conditions

Agents MUST stop or escalate when:

```text id="hfn16k"
[ ] Assigned scope is unclear.
[ ] Required context is missing.
[ ] Role authority is insufficient.
[ ] Security exposure is detected.
[ ] Destructive action is required.
[ ] Production deployment approval is needed.
[ ] Compliance impact is unclear.
[ ] Another role reports a blocking conflict.
[ ] Verification evidence is missing for high-risk claim.
```

---

# 23. Role-Based Evidence Matrix

| Role           | Required Evidence                                              |
| -------------- | -------------------------------------------------------------- |
| Coordinator    | Role assignments, handoffs, conflicts, final synthesis         |
| Planner        | Objective, scope, plan, risk, verification strategy            |
| Architecture   | Boundaries, contracts, dependencies, ADR recommendation        |
| Implementation | Files inspected, files changed, change summary, tests, results |
| Testing        | Test plan, tests added, commands, results, gaps                |
| Security       | Security areas reviewed, findings, risk, mitigations           |
| Performance    | Hot paths, impact, measurements or limitations                 |
| Operations     | Deployment, observability, rollback, incident readiness        |
| Documentation  | Source evidence, documents updated, assumptions, gaps          |
| Verification   | Claims reviewed, evidence checked, unsupported claims          |
| Human Reviewer | Approval, conditions, risk acceptance, decision record         |

---

# 24. Agent Role Assignment Template

Use this template before multi-agent execution.

```text id="d1i7kq"
Agent Role Assignment

Task:
Risk level:
Coordinator:
Human owner:

Agent role:
Assigned agent:
Objective:
Scope:
Allowed actions:
Excluded actions:
Required evidence:
Expected output:
Handoff recipient:
Stop conditions:
Approval required:
```

---

# 25. Agent Role Output Register

Use this register to track outputs from all roles.

```text id="j0q0ny"
Agent Role Output Register

Task:
Risk level:
Coordinator:
Role:
Agent:
Output received:
Evidence received:
Files inspected:
Files changed:
Assumptions:
Risks:
Not verified:
Conflicts:
Status:
```

---

# 26. Agent Role Anti-Patterns

## 26.1 Role Without Boundary

Bad:

```text id="gv74pf"
Agent is told to “handle everything.”
```

Good:

```text id="djggc1"
Agent is assigned implementation only, with verification delegated to another role.
```

---

## 26.2 Implementer Self-Approval

Bad:

```text id="9a0v0d"
Implementation Agent changes code and declares it approved for production.
```

Good:

```text id="t0vpos"
Implementation Agent reports changes; Verification Agent checks evidence; Human Reviewer approves production if required.
```

---

## 26.3 Security Role Used as Decoration

Bad:

```text id="2crsmy"
Security Agent says “looks secure” without reviewing auth, input, secrets, or logs.
```

Good:

```text id="hs9d65"
Security Agent records reviewed areas, findings, evidence, residual risk, and required approvals.
```

---

## 26.4 Documentation Agent Invents Evidence

Bad:

```text id="idbyit"
Documentation Agent writes that all tests passed without test evidence.
```

Good:

```text id="7f4yz6"
Documentation Agent states which tests were reported as run and which were not verified.
```

---

## 26.5 Coordinator Hides Disagreement

Bad:

```text id="bkdebf"
Coordinator omits Verification Agent concern from final report.
```

Good:

```text id="3gnuvl"
Coordinator records disagreement, evidence, decision owner, and required follow-up.
```

---

# 27. Examples

## 27.1 Medium-Risk Bug Fix Role Assignment

```text id="3jizd8"
Task:
- Fix search validation bug.

Risk level:
- Medium

Roles:
- Planner Agent: define scope and success criteria.
- Implementation Agent: update validation logic.
- Testing Agent: add regression test.
- Verification Agent: review diff and test evidence.
- Documentation Agent: complete final report.
```

Expected outcome:

```text id="mnlvze"
Implementation complete with targeted test evidence and disclosed unverified items.
```

---

## 27.2 High-Risk Authorization Change Role Assignment

```text id="03ilfr"
Task:
- Enforce server-side admin authorization.

Risk level:
- High

Roles:
- Coordinator Agent: manage workflow and final synthesis.
- Architecture Agent: confirm correct enforcement layer.
- Implementation Agent: modify route/service authorization.
- Testing Agent: add admin allowed and non-admin denied tests.
- Security Agent: review authorization risk.
- Operations Agent: review rollout and rollback.
- Verification Agent: verify evidence.
- Human Reviewer: approve before production.
```

Expected outcome:

```text id="33m13t"
Code may be implementation-complete, but production deployment requires human security review and readiness approval.
```

---

## 27.3 Critical Migration Role Assignment

```text id="k1f800"
Task:
- Remove deprecated production database column.

Risk level:
- Critical

Roles:
- Coordinator Agent
- Architecture Agent
- Data / Migration Agent
- Implementation Agent
- Testing Agent
- Operations Agent
- Security / Compliance Agent
- Verification Agent
- Human Approver
```

Required result:

```text id="0874i3"
Formal approval, migration evidence, backup/recovery plan, rollback strategy, incident readiness, and audit evidence before production.
```

---

# 28. Metrics

Organizations SHOULD track:

* role assignment completeness
* role confusion incidents
* implementer self-approval incidents
* high-risk tasks with separated verification
* critical-risk tasks with human approval
* missing role evidence
* handoff quality by role
* conflicts by role pair
* security findings by Security Agent
* production readiness gaps by Operations Agent
* unsupported claims found by Verification Agent
* final report corrections
* role-based cycle time
* repeated role boundary violations

---

# 29. Audit Criteria

An auditor SHOULD be able to confirm:

* roles were assigned before execution
* each role had defined scope
* each role produced required evidence
* handoffs preserved context
* implementation and verification were separated where required
* security role reviewed security-relevant changes
* operations role reviewed production-relevant changes
* verification role independently checked claims
* human approvals were recorded where required
* no agent fabricated approval
* no agent exceeded authority without escalation
* conflicts were recorded and resolved or escalated

---

# 30. Relationship to Other EAIES Documents

This document builds on:

```text id="72pw9u"
Volume-VII-Multi-Agent/README.md
Volume-VII-Multi-Agent/01-Multi-Agent-Protocol.md
```

It depends on agent operating rules from:

```text id="svl9wn"
Volume-II-Agent-Operating-System/01-Agent-Workflow.md
Volume-II-Agent-Operating-System/02-Inspect-Before-Change.md
Volume-II-Agent-Operating-System/03-Minimal-Safe-Diff.md
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
```

It supports engineering, security, and operations standards from:

```text id="ixkh4d"
Volume-III-Engineering/01-Architecture-Review.md
Volume-III-Engineering/02-Code-Modification-Policy.md
Volume-III-Engineering/03-Testing-Standard.md
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-V-Operations/01-Deployment-Safety.md
Volume-V-Operations/02-Observability.md
Volume-V-Operations/03-Rollback-Plan.md
```

It uses templates from:

```text id="7lmto7"
Volume-VI-Templates-Checklists-Playbooks/01-Final-Report-Template.md
Volume-VI-Templates-Checklists-Playbooks/02-Code-Review-Checklist.md
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
Volume-VI-Templates-Checklists-Playbooks/04-ADR-Template.md
```

It is followed by:

```text id="0uk82q"
Volume-VII-Multi-Agent/03-Agent-Handoff-Protocol.md
Volume-VII-Multi-Agent/04-Verification-Agent.md
```

---

# 31. Summary

The Agent Roles standard defines clear responsibilities, boundaries, authority, evidence requirements, and escalation rules for enterprise multi-agent engineering.

The essential rules are:

```text id="3hh11g"
Assign roles clearly.
Define scope.
Define authority.
Record evidence.
Separate duties by risk.
Prevent self-approval.
Escalate beyond authority.
Preserve handoff context.
Record conflicts.
Maintain human accountability.
```

Agent roles make multi-agent workflows safer, clearer, and more auditable.

Without role clarity, multi-agent workflows can create confusion, duplicate work, and false confidence.

---

# 32. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 33. Next Document

Continue with:

```text id="k5q9ws"
Volume-VII-Multi-Agent/03-Agent-Handoff-Protocol.md
```

This next document defines the enterprise protocol for safe handoff between AI agents, including required handoff fields, evidence transfer, assumption transfer, risk transfer, and final handoff validation.
