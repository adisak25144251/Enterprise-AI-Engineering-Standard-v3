# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume VII — Multi-Agent

# Chapter 1 — Multi-Agent Protocol

---

## Document Metadata

| Field             | Value                                                                                                                                                                                                                                                                                                                                                                                   |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-MA-001                                                                                                                                                                                                                                                                                                                                                                            |
| Document Name     | Multi-Agent Protocol                                                                                                                                                                                                                                                                                                                                                                    |
| Version           | 3.0 Draft                                                                                                                                                                                                                                                                                                                                                                               |
| Status            | Normative                                                                                                                                                                                                                                                                                                                                                                               |
| Classification    | Enterprise AI Engineering Protocol                                                                                                                                                                                                                                                                                                                                                      |
| Owner             | Engineering Governance Board                                                                                                                                                                                                                                                                                                                                                            |
| Review Cycle      | Quarterly                                                                                                                                                                                                                                                                                                                                                                               |
| Applies To        | AI Coding Agents, Multi-Agent Systems, Software Engineers, Security Engineers, DevOps, SRE, QA, Engineering Managers, Reviewers                                                                                                                                                                                                                                                         |
| Related Documents | EAIES-MA-README, EAIES-GOV-001, EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-001, EAIES-AOS-002, EAIES-AOS-003, EAIES-AOS-004, EAIES-ENG-001, EAIES-ENG-002, EAIES-ENG-003, EAIES-ENG-004, EAIES-SRC-001, EAIES-SRC-002, EAIES-SRC-003, EAIES-SRC-004, EAIES-OPS-001, EAIES-OPS-002, EAIES-OPS-003, EAIES-OPS-004, EAIES-TCP-001, EAIES-TCP-002, EAIES-TCP-003, EAIES-TCP-004 |

---

# 1. Executive Summary

This document defines the enterprise protocol for coordinating multiple AI agents in software engineering workflows.

A multi-agent workflow may involve specialized agents for planning, architecture review, implementation, testing, security review, operations review, documentation, verification, and final synthesis.

The central rule is:

```text id="h3nkg4"
Multi-agent work must be coordinated through explicit roles, controlled scope, structured handoffs, independent verification, and evidence-based final synthesis.
```

Using multiple AI agents does not automatically improve safety.

A multi-agent workflow is only trustworthy when:

* each agent has a defined role
* each task has clear scope
* each output has evidence
* each handoff preserves context
* each claim is verified or labeled
* conflicts are recorded
* high-risk decisions are escalated to humans
* final reports disclose assumptions, gaps, and residual risk

---

# 2. Purpose

The purpose of this document is to define how multiple AI agents must collaborate safely, consistently, and auditable across engineering tasks.

This protocol helps prevent:

* unclear agent ownership
* duplicated work
* conflicting changes
* context loss
* unsupported agent consensus
* hidden assumptions
* missing verification
* unsafe self-approval
* security leakage during handoff
* incomplete final reporting
* fragmented evidence
* production-readiness overclaims

Multi-agent workflows must improve engineering discipline, not multiply uncertainty.

---

# 3. Scope

This protocol applies to workflows involving:

* two or more AI agents
* AI agent plus human reviewer
* planner agent and implementer agent
* implementer agent and verification agent
* security review agent
* testing agent
* operations review agent
* documentation agent
* architecture review agent
* parallel agents working on separate tasks
* sequential agents continuing work across sessions
* agents producing handoff notes
* agents producing final reports
* agents preparing production-readiness evidence

This protocol applies to:

* AI Coding Agents
* Multi-Agent Systems
* Software Engineers
* Security Engineers
* QA Engineers
* DevOps Engineers
* SRE Teams
* Platform Engineers
* Architects
* Engineering Managers
* Human Reviewers
* Compliance Teams
* Internal Audit Teams

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword        | Meaning                                                            |
| -------------- | ------------------------------------------------------------------ |
| MUST           | Mandatory requirement                                              |
| MUST NOT       | Strict prohibition                                                 |
| SHOULD         | Strong recommendation                                              |
| SHOULD NOT     | Strong recommendation against                                      |
| MAY            | Optional practice                                                  |
| COORDINATOR    | Agent or human responsible for workflow coordination               |
| ROLE           | Explicit responsibility assigned to an agent                       |
| HANDOFF        | Structured transfer of work, evidence, assumptions, and next steps |
| SYNTHESIS      | Final consolidation of agent outputs into a coherent report        |
| CONFLICT       | Disagreement between agent outputs or evidence                     |
| VERIFICATION   | Independent checking of claims, code, tests, and evidence          |
| HUMAN APPROVAL | Accountable human decision for material risk                       |

AI agents MUST distinguish between agent claims, verified evidence, assumptions, unresolved conflicts, and human approvals.

---

# 5. Definitions

## 5.1 Multi-Agent Workflow

A multi-agent workflow is an engineering workflow where more than one AI agent or agent role contributes to the task.

Examples:

```text id="3nr39y"
Planner Agent creates a plan.
Implementation Agent modifies code.
Testing Agent adds regression tests.
Security Agent reviews access control.
Verification Agent checks claims independently.
Coordinator Agent produces final report.
```

---

## 5.2 Coordinator Agent

The Coordinator Agent manages task decomposition, role assignment, handoff integrity, conflict tracking, evidence consolidation, and final synthesis.

The Coordinator Agent MUST NOT fabricate evidence or approval.

---

## 5.3 Specialist Agent

A Specialist Agent performs a focused role such as architecture review, implementation, testing, security review, performance review, operations review, documentation, or verification.

---

## 5.4 Handoff

A handoff is the structured transfer of task context from one agent to another.

A handoff must preserve:

* objective
* scope
* inspected files
* changed files
* evidence
* assumptions
* risks
* blockers
* next action

---

## 5.5 Independent Verification

Independent verification means an agent or human not responsible for the primary implementation reviews the actual evidence, changed files, tests, and claims.

Agreement without inspection is not independent verification.

---

# 6. Core Multi-Agent Protocol Rule

All multi-agent workflows MUST follow this rule:

```text id="ovmz7r"
Define roles before work.
Preserve evidence during handoff.
Verify claims independently.
Record conflicts honestly.
Escalate material risk to humans.
```

Multi-agent workflows MUST NOT rely on informal agreement, hidden context, or unverifiable summaries.

---

# 7. Multi-Agent Operating Principles

## 7.1 Role Clarity

Each agent must have a defined role and scope.

Bad:

```text id="8jvpyj"
Several agents work on the repository without defined responsibilities.
```

Good:

```text id="604jvs"
Coordinator assigns architecture review, implementation, testing, security review, and verification roles.
```

---

## 7.2 Controlled Scope

Each agent should operate within assigned scope.

Agents MUST NOT expand the task without documenting why.

---

## 7.3 Evidence Preservation

Each agent must preserve evidence supporting its claims.

Examples:

* files inspected
* commands run
* test results
* findings
* risks
* assumptions
* limitations
* screenshots or logs where safe
* review decisions

---

## 7.4 Separation of Duties

For high-risk work, implementation and verification SHOULD be separated.

For critical-risk work, independent verification and human approval are required.

---

## 7.5 Handoff Discipline

No agent should continue work based only on vague summaries.

Each handoff must include enough context for safe continuation.

---

## 7.6 Conflict Transparency

Conflicting findings must be recorded and resolved or escalated.

Conflicts MUST NOT be silently hidden in final synthesis.

---

## 7.7 Human Accountability

AI agents can assist, review, and recommend.

Humans remain accountable for:

* high-risk approval
* critical-risk approval
* production deployment
* risk acceptance
* compliance acceptance
* security exceptions
* incident closure

---

## 7.8 Security-Safe Collaboration

Agents must not unnecessarily share secrets, credentials, sensitive data, or raw privileged outputs.

Use references and redaction where possible.

---

# 8. Standard Multi-Agent Workflow

The standard workflow contains twelve stages.

```text id="39shwx"
Stage 1  — Task Intake
Stage 2  — Coordinator Assignment
Stage 3  — Risk Classification
Stage 4  — Role Selection
Stage 5  — Context Preparation
Stage 6  — Task Decomposition
Stage 7  — Agent Execution
Stage 8  — Agent Handoff
Stage 9  — Independent Verification
Stage 10 — Conflict Resolution
Stage 11 — Final Synthesis
Stage 12 — Human Review and Final Report
```

Workflow diagram:

```text id="f68f1j"
Task Intake
    ↓
Coordinator Assignment
    ↓
Risk Classification
    ↓
Role Selection
    ↓
Context Preparation
    ↓
Task Decomposition
    ↓
Agent Execution
    ↓
Agent Handoff
    ↓
Independent Verification
    ↓
Conflict Resolution
    ↓
Final Synthesis
    ↓
Human Review / Final Report
```

---

# 9. Stage 1 — Task Intake

## 9.1 Objective

Understand the task and determine whether multi-agent coordination is appropriate.

---

## 9.2 Intake Checklist

```text id="1v75kr"
[ ] User objective understood.
[ ] Engineering objective defined.
[ ] Repository or artifact scope identified.
[ ] Expected output identified.
[ ] Risk indicators identified.
[ ] Need for multi-agent workflow assessed.
[ ] Human approval need assessed.
```

---

## 9.3 Multi-Agent Use Criteria

A multi-agent workflow SHOULD be considered when:

* task is complex
* task is high-risk
* multiple domains are involved
* security review is required
* architecture review is required
* production readiness is involved
* independent verification is valuable
* parallel work can be safely separated
* final synthesis requires multiple perspectives

Multi-agent workflow SHOULD NOT be used merely to create the appearance of rigor.

---

# 10. Stage 2 — Coordinator Assignment

## 10.1 Objective

Assign one responsible coordinator for the workflow.

---

## 10.2 Coordinator Responsibilities

The Coordinator Agent or human coordinator is responsible for:

* clarifying objective
* classifying risk
* assigning roles
* defining scope
* preparing context
* avoiding duplicate work
* tracking evidence
* collecting handoffs
* resolving conflicts
* escalating risk
* producing final synthesis

---

## 10.3 Coordinator Checklist

```text id="gn5hut"
[ ] Coordinator identified.
[ ] Coordinator authority defined.
[ ] Final synthesis owner identified.
[ ] Human escalation path identified.
[ ] Evidence location identified.
[ ] Handoff format selected.
```

---

# 11. Stage 3 — Risk Classification

## 11.1 Objective

Classify task risk before assigning agents.

---

## 11.2 Risk Levels

| Risk Level | Multi-Agent Expectation                                                                  |
| ---------- | ---------------------------------------------------------------------------------------- |
| Low        | Multi-agent usually unnecessary                                                          |
| Medium     | Optional specialist or verification role                                                 |
| High       | Specialist review and independent verification recommended                               |
| Critical   | Specialist review, independent verification, human approval, and audit evidence required |

---

## 11.3 Risk Classification Template

```text id="r2exmx"
Multi-Agent Risk Classification

Task:
Risk level:
Risk rationale:
Security impact:
Data impact:
Architecture impact:
Deployment impact:
Compliance impact:
Human approval required:
Recommended agent roles:
```

---

# 12. Stage 4 — Role Selection

## 12.1 Objective

Select agent roles appropriate to risk and task type.

---

## 12.2 Common Roles

```text id="o2whvd"
Coordinator Agent
Planner Agent
Architecture Agent
Implementation Agent
Testing Agent
Security Agent
Performance Agent
Operations Agent
Documentation Agent
Verification Agent
Human Reviewer
```

---

## 12.3 Role Selection Guide

| Task Type           | Recommended Roles                                                           |
| ------------------- | --------------------------------------------------------------------------- |
| Small bug fix       | Implementation + Verification                                               |
| Medium feature      | Planner + Implementation + Testing + Verification                           |
| Security change     | Security + Implementation + Testing + Verification                          |
| Architecture change | Architecture + Implementation + Verification + Human Reviewer               |
| Production release  | Operations + Security + Verification + Human Reviewer                       |
| Critical migration  | Architecture + Data + Operations + Security + Verification + Human Approver |

---

# 13. Stage 5 — Context Preparation

## 13.1 Objective

Prepare accurate, current, relevant context for each agent.

---

## 13.2 Context Package

A context package SHOULD include:

```text id="2117lf"
Objective:
Scope:
Risk level:
Relevant files:
Relevant commands:
Architecture notes:
Security constraints:
Operational constraints:
Known assumptions:
Known risks:
Expected output:
Handoff requirements:
```

---

## 13.3 Context Safety

The context package MUST NOT include:

* raw secrets
* private keys
* access tokens
* unnecessary personal data
* confidential production data without need
* unredacted incident evidence
* privileged command outputs beyond role need

---

# 14. Stage 6 — Task Decomposition

## 14.1 Objective

Break work into safe, non-overlapping tasks.

---

## 14.2 Decomposition Rules

Tasks SHOULD be decomposed by:

* domain
* file ownership
* risk area
* workflow stage
* verification responsibility
* output artifact

Tasks SHOULD NOT create overlapping modifications unless coordination is explicit.

---

## 14.3 Task Assignment Template

```text id="kqegw6"
Agent Task Assignment

Agent role:
Objective:
Scope:
Allowed files:
Read-only files:
Excluded files:
Expected output:
Required evidence:
Handoff recipient:
Stop conditions:
```

---

# 15. Stage 7 — Agent Execution

## 15.1 Objective

Each agent performs its assigned work within scope.

---

## 15.2 Execution Rules

Each agent MUST:

```text id="zt8elh"
[ ] Operate within assigned role.
[ ] Inspect relevant files before claims.
[ ] Record files inspected.
[ ] Record files changed.
[ ] Record evidence.
[ ] Record assumptions.
[ ] Record risks.
[ ] Record not verified items.
[ ] Stop when scope or safety boundary is exceeded.
```

Each agent MUST NOT:

```text id="czsal4"
[ ] Modify unrelated files.
[ ] Invent project facts.
[ ] Fabricate command output.
[ ] Hide failures.
[ ] Claim approval.
[ ] Expand scope silently.
[ ] Expose secrets unnecessarily.
```

---

# 16. Stage 8 — Agent Handoff

## 16.1 Objective

Transfer work safely between agents.

---

## 16.2 Standard Handoff Template

```text id="qwk1te"
Agent Handoff

From agent:
To agent:
Role performed:
Task objective:
Scope completed:
Files inspected:
Files changed:
Evidence collected:
Commands run:
Results:
Findings:
Assumptions:
Risks:
Not verified:
Blocked items:
Recommended next step:
Security-sensitive information redacted:
```

---

## 16.3 Handoff Acceptance Checklist

The receiving agent SHOULD confirm:

```text id="ojm5jd"
[ ] Objective is clear.
[ ] Scope is clear.
[ ] Evidence is sufficient to continue.
[ ] Changed files are identified.
[ ] Assumptions are listed.
[ ] Risks are listed.
[ ] Not verified items are listed.
[ ] No required context is missing.
[ ] Sensitive data is handled safely.
```

---

# 17. Stage 9 — Independent Verification

## 17.1 Objective

Verify claims and outputs independently.

---

## 17.2 Verification Requirements

The Verification Agent SHOULD review:

* changed files
* final report claims
* test evidence
* security claims
* deployment claims
* assumptions
* unverified items
* risk classification
* handoff completeness

---

## 17.3 Verification Checklist

```text id="ooyc65"
[ ] Changed files inspected.
[ ] Claimed behavior checked.
[ ] Test evidence reviewed.
[ ] Failed checks reviewed.
[ ] Not verified items reviewed.
[ ] Security claims reviewed.
[ ] Deployment claims reviewed.
[ ] Risks reviewed.
[ ] Assumptions reviewed.
[ ] Final report accuracy reviewed.
```

The Verification Agent MUST NOT simply approve based on another agent’s summary.

---

# 18. Stage 10 — Conflict Resolution

## 18.1 Objective

Resolve or escalate conflicting findings.

---

## 18.2 Conflict Types

Conflicts may include:

* different risk level
* different architecture recommendation
* different security assessment
* different test adequacy assessment
* different production readiness assessment
* overlapping file changes
* incompatible implementation approaches
* contradictory verification results

---

## 18.3 Conflict Resolution Template

```text id="2sx7g4"
Conflict Record

Conflict:
Agents involved:
Evidence for position A:
Evidence for position B:
Risk level:
Resolution:
Unresolved items:
Escalation required:
Decision owner:
```

---

# 19. Stage 11 — Final Synthesis

## 19.1 Objective

Combine all agent outputs into one coherent, evidence-based final report.

---

## 19.2 Final Synthesis Requirements

Final synthesis MUST include:

* task summary
* agents and roles
* files inspected
* files changed
* evidence reviewed
* verification status
* security review
* operations review
* conflicts
* assumptions
* not verified items
* residual risk
* human approval requirements
* final recommendation

---

## 19.3 Final Synthesis Template

```md id="e2mcqb"
# Multi-Agent Final Synthesis

## Task

## Risk Level

## Agents and Roles

| Agent | Role | Output |
|---|---|---|
|  |  |  |

## Files Inspected

## Files Changed

## Evidence Reviewed

## Verification Status

## Security Review

## Operations Review

## Conflicts

## Assumptions

## Not Verified

## Residual Risk

## Human Approval Required

## Final Recommendation
```

---

# 20. Stage 12 — Human Review and Final Report

## 20.1 Objective

Ensure accountable review occurs where required.

---

## 20.2 Human Review Required When

Human review is required when:

```text id="ikm6gh"
[ ] Risk is High or Critical.
[ ] Production deployment is involved.
[ ] Security exception is involved.
[ ] Compliance exception is involved.
[ ] Data loss or destructive migration is possible.
[ ] Secret exposure is involved.
[ ] Architecture decision requires approval.
[ ] Incident closure is being considered.
[ ] AI agents disagree on material risk.
```

---

## 20.3 Final Report Requirement

The final report MUST NOT claim human approval unless it was explicitly provided.

If approval is pending, state:

```text id="wrye45"
Human approval required before production deployment.
```

---

# 21. Multi-Agent Control Matrix

| Control Area      | Requirement                                     |
| ----------------- | ----------------------------------------------- |
| Role Assignment   | Every agent role must be explicit               |
| Scope Control     | Each agent must have defined scope              |
| Evidence          | Each agent must record evidence                 |
| Handoff           | Handoffs must be structured                     |
| Verification      | Independent verification required for high risk |
| Conflict Handling | Conflicts must be recorded                      |
| Security          | Sensitive data must be minimized and redacted   |
| Human Approval    | Required for material risk                      |
| Final Report      | Must synthesize all evidence honestly           |
| Auditability      | Records must support later review               |

---

# 22. Parallel Agent Work Rules

Parallel agent work MAY be used when tasks are independent.

Parallel work is appropriate when:

* files do not overlap
* responsibilities are distinct
* outputs can be merged safely
* coordinator tracks dependencies
* conflicts can be detected

Parallel work is risky when:

* agents edit same files
* architecture direction is unsettled
* data model is changing
* public contracts are changing
* security controls are changing
* context is incomplete

---

# 23. Sequential Agent Work Rules

Sequential work is appropriate when:

* one agent plans
* another implements
* another tests
* another verifies
* another documents

Sequential handoffs MUST preserve context.

Bad:

```text id="6zkh9d"
Continue from previous agent.
```

Good:

```text id="pxj0l0"
Continue implementation from planner handoff. Relevant files inspected: `src/auth/policy.ts`, `src/routes/adminReports.ts`. Risk: High. Required tests: admin allowed and non-admin denied.
```

---

# 24. Security Requirements for Multi-Agent Work

Multi-agent workflows MUST protect sensitive information.

Security rules:

```text id="1gfxff"
[ ] Share least necessary context.
[ ] Redact secrets.
[ ] Use secret references, not values.
[ ] Do not include tokens in handoff.
[ ] Do not share sensitive logs with unrelated agents.
[ ] Restrict privileged tool use.
[ ] Record security-sensitive actions.
[ ] Escalate secret exposure immediately.
```

---

# 25. Multi-Agent Stop Conditions

Agents MUST stop or escalate when:

```text id="fy986r"
[ ] Scope is unclear.
[ ] Required context is missing.
[ ] Risk is higher than assigned authority.
[ ] Secret exposure is detected.
[ ] Destructive action is requested without authorization.
[ ] Agents produce conflicting high-risk findings.
[ ] Verification evidence is missing for high-risk claim.
[ ] Production deployment approval is implied but not given.
[ ] Compliance impact is unclear.
```

---

# 26. Multi-Agent Anti-Patterns

## 26.1 False Consensus

Bad:

```text id="bg6ycd"
All agents agree, so it must be correct.
```

Good:

```text id="z7fql6"
Verification agent reviewed changed files, tests, and security evidence independently.
```

---

## 26.2 Role Confusion

Bad:

```text id="hdse3b"
Implementation agent also approves production deployment.
```

Good:

```text id="02i3k8"
Implementation agent changes code; verification agent checks evidence; human release owner approves deployment.
```

---

## 26.3 Context Loss

Bad:

```text id="zfl3hv"
Next agent receives no list of changed files or assumptions.
```

Good:

```text id="s5gncl"
Handoff includes changed files, evidence, assumptions, risks, and not verified items.
```

---

## 26.4 Hidden Conflict

Bad:

```text id="rc9kqn"
Security agent flags risk, but coordinator omits it from final report.
```

Good:

```text id="a6g0if"
Coordinator records security concern and required follow-up.
```

---

## 26.5 Agent Self-Approval

Bad:

```text id="fu8x1h"
Agent says its own implementation is verified and approved.
```

Good:

```text id="igf7t7"
Independent verification agent checks the implementation and reports evidence.
```

---

# 27. Examples

## 27.1 Medium-Risk Bug Fix

```text id="3nqkfv"
Coordinator:
- Classifies risk as Medium.
- Assigns Implementation Agent and Verification Agent.

Implementation Agent:
- Fixes validation bug.
- Adds regression test.
- Reports changed files and test command.

Verification Agent:
- Reviews diff.
- Confirms regression test covers bug.
- Confirms test evidence.
```

Final recommendation:

```text id="f8kqho"
Implementation complete. Targeted verification passed. Staging validation not performed.
```

---

## 27.2 High-Risk Authorization Change

```text id="xrw6lg"
Coordinator:
- Classifies risk as High.
- Assigns Architecture, Implementation, Testing, Security, Operations, and Verification roles.

Security Agent:
- Reviews server-side authorization.
- Confirms non-admin denied case is required.

Testing Agent:
- Adds admin allowed and non-admin denied tests.

Operations Agent:
- Reviews rollout, observability, and rollback.

Verification Agent:
- Reviews tests and final claims.

Human Reviewer:
- Required before production deployment.
```

---

## 27.3 Critical Migration

```text id="o3t1px"
Coordinator:
- Classifies risk as Critical.
- Requires architecture, data, operations, security, verification, and human approval.

Data Agent:
- Reviews migration safety and data loss risk.

Operations Agent:
- Reviews backup, rollout, rollback, and incident readiness.

Verification Agent:
- Reviews blockers and evidence.

Final decision:
- Not ready unless backup, dry run, recovery plan, and approval are complete.
```

---

# 28. Multi-Agent Evidence Register

For high-risk and critical-risk work, maintain a register.

```text id="y2qdx2"
Multi-Agent Evidence Register

Task:
Risk level:
Coordinator:
Agent roles:
Agent assignments:
Files inspected:
Files changed:
Commands run:
Test evidence:
Security evidence:
Operations evidence:
Conflicts:
Assumptions:
Not verified:
Human approvals:
Residual risk:
Final recommendation:
Date:
```

---

# 29. Metrics

Organizations SHOULD track:

* multi-agent tasks completed
* high-risk tasks with verification agent
* critical-risk tasks with human approval
* handoff completeness score
* handoff defects
* unresolved conflict count
* false consensus incidents
* AI self-approval incidents
* security findings found by specialist agents
* production readiness gaps found by operations agents
* final synthesis correction rate
* missing evidence rate
* context leakage incidents
* multi-agent cycle time
* post-merge defects after multi-agent review

---

# 30. Audit Criteria

An auditor SHOULD be able to confirm:

* multi-agent workflow was justified
* coordinator was identified
* risk was classified
* roles were assigned
* each agent had clear scope
* handoffs were structured
* evidence was recorded
* independent verification occurred where required
* conflicts were recorded
* security-sensitive data was protected
* final synthesis disclosed gaps
* human approvals were recorded where required
* agents did not fabricate approval or evidence

---

# 31. Relationship to Other EAIES Documents

This document builds on:

```text id="liflrh"
Volume-VII-Multi-Agent/README.md
```

It depends on agent workflow rules from:

```text id="rakdxi"
Volume-II-Agent-Operating-System/01-Agent-Workflow.md
Volume-II-Agent-Operating-System/02-Inspect-Before-Change.md
Volume-II-Agent-Operating-System/03-Minimal-Safe-Diff.md
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
```

It depends on governance and risk controls from:

```text id="l08vu9"
Volume-I-Governance/03-Engineering-Gates.md
Volume-I-Governance/04-Risk-Based-Governance.md
```

It uses templates from:

```text id="dvtxpl"
Volume-VI-Templates-Checklists-Playbooks/01-Final-Report-Template.md
Volume-VI-Templates-Checklists-Playbooks/02-Code-Review-Checklist.md
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
Volume-VI-Templates-Checklists-Playbooks/04-ADR-Template.md
```

It is followed by:

```text id="98akz5"
Volume-VII-Multi-Agent/02-Agent-Roles.md
Volume-VII-Multi-Agent/03-Agent-Handoff-Protocol.md
Volume-VII-Multi-Agent/04-Verification-Agent.md
```

---

# 32. Summary

The Multi-Agent Protocol defines how multiple AI agents must coordinate safely in enterprise engineering workflows.

The essential rules are:

```text id="p95717"
Assign roles clearly.
Classify risk early.
Prepare controlled context.
Decompose tasks safely.
Require structured handoffs.
Preserve evidence.
Verify independently.
Record conflicts.
Protect sensitive data.
Escalate material risk to humans.
Synthesize final output honestly.
```

Multi-agent workflows can improve engineering quality only when coordination is explicit, evidence-based, and governed.

Without protocol, multiple agents can create more confusion, not more safety.

---

# 33. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 34. Next Document

Continue with:

```text id="kbj18g"
Volume-VII-Multi-Agent/02-Agent-Roles.md
```

This next document defines standard agent roles, responsibilities, boundaries, permissions, evidence requirements, and anti-patterns for enterprise multi-agent engineering.
