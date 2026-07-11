# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume IV — Security, Risk & Compliance

# Chapter 4 — Compliance Mapping

---

## Document Metadata

| Field             | Value                                                                                                                                                                  |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-SRC-004                                                                                                                                                          |
| Document Name     | Compliance Mapping                                                                                                                                                     |
| Version           | 3.0 Draft                                                                                                                                                              |
| Status            | Normative                                                                                                                                                              |
| Classification    | Enterprise Engineering Standard                                                                                                                                        |
| Owner             | Engineering Governance Board                                                                                                                                           |
| Review Cycle      | Quarterly                                                                                                                                                              |
| Applies To        | AI Coding Agents, Software Engineers, Security Engineers, Compliance Teams, Internal Audit, DevOps, SRE                                                                |
| Related Documents | EAIES-SRC-README, EAIES-SRC-001, EAIES-SRC-002, EAIES-SRC-003, EAIES-GOV-001, EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-004, EAIES-ENG-002, EAIES-ENG-003 |

---

# 1. Executive Summary

This document defines how EAIES controls map to enterprise compliance obligations, audit evidence, risk acceptance, governance reporting, and control ownership.

Compliance Mapping ensures that AI-assisted engineering work is not only technically correct, but also traceable, reviewable, auditable, and aligned with organizational policy.

The central rule is:

```text id="7qx3fm"
Compliance claims require mapped controls, evidence, ownership, and reviewable records.
```

AI Coding Agents MUST NOT claim compliance with any law, standard, policy, framework, or certification unless the scope, controls, and evidence are clearly documented.

This document does not provide legal advice and does not replace organizational legal, privacy, security, or regulatory review.

It provides an engineering control mapping framework that supports compliance programs.

---

# 2. Purpose

The purpose of this document is to define how engineering controls in EAIES can be mapped to compliance requirements.

This standard helps organizations:

- link engineering work to policy controls
- preserve audit evidence
- document risk classification
- document risk acceptance
- identify control owners
- track security and compliance exceptions
- support internal audits
- support external audits
- reduce unsupported compliance claims
- make AI-assisted engineering auditable

Compliance Mapping turns engineering activity into evidence.

---

# 3. Scope

This document applies to work involving:

- production code
- security-sensitive code
- public APIs
- personal data
- sensitive data
- authentication
- authorization
- secrets
- logging
- telemetry
- audit trails
- infrastructure
- deployment workflows
- incident response
- AI-assisted code generation
- AI agent tool execution
- compliance-sensitive systems
- regulated workflows

This document applies to:

- AI Coding Agents
- Software Engineers
- Security Engineers
- Technical Leads
- Architects
- DevOps Engineers
- SRE Teams
- Compliance Teams
- Internal Audit Teams
- Engineering Managers
- Risk Owners
- Product Owners

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword         | Meaning                                                        |
| --------------- | -------------------------------------------------------------- |
| MUST            | Mandatory requirement                                          |
| MUST NOT        | Strict prohibition                                             |
| SHALL           | Enterprise-level mandatory requirement                         |
| SHALL NOT       | Enterprise-level prohibition                                   |
| SHOULD          | Strong recommendation                                          |
| SHOULD NOT      | Strong recommendation against                                  |
| MAY             | Optional practice                                              |
| CONTROL         | A safeguard, rule, process, or technical mechanism             |
| CONTROL OWNER   | Person or team responsible for control operation               |
| EVIDENCE        | Proof that a control was applied or reviewed                   |
| REQUIREMENT     | Legal, regulatory, contractual, policy, or internal obligation |
| MAPPING         | Link between requirement, control, evidence, and owner         |
| EXCEPTION       | Approved deviation from a control                              |
| RISK ACCEPTANCE | Formal approval to tolerate residual risk                      |

AI Coding Agents MUST distinguish between compliance requirement, engineering control, evidence, assumption, exception, and residual risk.

---

# 5. Definitions

## 5.1 Compliance

Compliance means meeting applicable legal, regulatory, contractual, policy, security, privacy, and governance obligations.

Compliance may involve:

- security controls
- access controls
- data protection
- audit trails
- change management
- incident response
- risk management
- documentation
- approvals
- evidence retention

---

## 5.2 Compliance Mapping

Compliance Mapping is the process of linking a requirement to one or more controls, evidence items, owners, and verification records.

It answers:

```text id="a0nkr9"
What requirement applies?
What control satisfies it?
Who owns the control?
What evidence proves it?
What risk remains?
Was an exception approved?
```

---

## 5.3 Control

A control is a safeguard used to reduce risk or satisfy a requirement.

Controls may be:

- technical
- procedural
- administrative
- detective
- preventive
- corrective
- manual
- automated

Examples:

- authorization tests
- secret scanning
- code review
- deployment approval
- audit logging
- encryption
- access review
- incident response procedure

---

## 5.4 Evidence

Evidence is proof that a control exists, was performed, or was verified.

Evidence may include:

- test results
- scan results
- code review record
- pull request approval
- architecture decision record
- risk register entry
- deployment log
- incident ticket
- audit log
- configuration snapshot
- security review report
- compliance checklist
- final engineering report

---

## 5.5 Exception

An exception is an approved deviation from a required control.

Exceptions MUST be:

- documented
- justified
- time-bound where possible
- owned
- reviewed
- risk-accepted by authorized party

---

# 6. Core Compliance Mapping Rule

AI Coding Agents and engineering teams MUST follow this rule:

```text id="m49sw1"
Do not claim compliance without mapped controls.
Do not claim controls without evidence.
Do not accept risk without authority.
Do not hide exceptions.
Do not treat assumptions as audit evidence.
```

Compliance Mapping requires traceability from requirement to control to evidence.

---

# 7. Compliance Mapping Principles

## 7.1 Traceability

Every compliance-relevant engineering change SHOULD be traceable from:

```text id="xvbkk5"
Requirement
    ↓
Control
    ↓
Implementation
    ↓
Verification
    ↓
Evidence
    ↓
Owner
```

---

## 7.2 Evidence Over Assertion

Compliance claims require evidence.

Bad:

```text id="1u4dpc"
This change is compliant.
```

Good:

```text id="ikpnlc"
Access control was reviewed, authorization tests were added, and test evidence is recorded. Full regulatory compliance was not independently assessed.
```

---

## 7.3 Control Ownership

Every important control SHOULD have an owner.

Unowned controls degrade over time.

---

## 7.4 Risk-Based Depth

Compliance mapping depth should match risk.

High-risk and critical-risk work requires stronger documentation, review, and evidence.

---

## 7.5 No Legal Overclaiming

AI Coding Agents MUST NOT make definitive legal or regulatory compliance claims.

They may help structure engineering evidence and identify mapping candidates.

---

## 7.6 Auditability

Evidence should be clear enough for a reviewer or auditor to understand:

- what was required
- what was done
- what was verified
- what was not verified
- what risk remains
- who approved the risk

---

# 8. Compliance Mapping Workflow

The standard compliance mapping workflow contains ten steps.

```text id="qtamxx"
Step 1  — Identify Compliance Relevance
Step 2  — Identify Applicable Requirement
Step 3  — Select EAIES Controls
Step 4  — Identify Control Owner
Step 5  — Define Evidence Required
Step 6  — Collect Evidence
Step 7  — Assess Residual Risk
Step 8  — Record Exceptions
Step 9  — Review and Approve
Step 10 — Report Compliance Mapping
```

Workflow diagram:

```text id="ixdqw7"
Compliance Relevance
    ↓
Applicable Requirement
    ↓
EAIES Controls
    ↓
Control Owner
    ↓
Evidence Required
    ↓
Evidence Collected
    ↓
Residual Risk
    ↓
Exceptions
    ↓
Approval
    ↓
Compliance Report
```

---

# 9. Step 1 — Identify Compliance Relevance

## 9.1 Objective

Determine whether the task has compliance implications.

---

## 9.2 Compliance Relevance Questions

The AI Coding Agent SHOULD ask:

```text id="nw7xzv"
Does this involve personal data?
Does this involve sensitive data?
Does this involve authentication or authorization?
Does this involve audit logs?
Does this involve payment data?
Does this involve secrets or credentials?
Does this involve production deployment?
Does this involve incident response?
Does this involve regulated records?
Does this involve data retention or deletion?
Does this involve third-party processors?
Does this involve AI model processing of user data?
Does this involve security control changes?
```

If any answer is yes or unknown, compliance mapping may be required.

---

## 9.3 Compliance Relevance Template

```text id="kv2vfp"
Compliance Relevance Review

Task:
Compliance relevant: Yes / No / Unknown
Data involved:
Security controls involved:
Operational controls involved:
Applicable policy or framework:
Risk level:
Mapping required: Yes / No
```

---

# 10. Step 2 — Identify Applicable Requirement

## 10.1 Objective

Identify the requirement or policy obligation that applies.

---

## 10.2 Requirement Types

Requirements may come from:

- internal security policy
- privacy policy
- software development policy
- data protection policy
- incident response policy
- change management policy
- vendor contract
- customer agreement
- industry standard
- legal or regulatory obligation
- audit finding
- risk register
- architecture governance standard

---

## 10.3 Requirement Template

```text id="oiozkz"
Requirement Identification

Requirement source:
Requirement ID:
Requirement text or summary:
Applicability:
System or data affected:
Risk level:
Owner:
```

---

# 11. Step 3 — Select EAIES Controls

## 11.1 Objective

Select EAIES controls that support the requirement.

---

## 11.2 Common EAIES Control Categories

EAIES controls include:

- governance controls
- risk classification controls
- architecture review controls
- code modification controls
- testing controls
- verification controls
- secure coding controls
- OWASP review controls
- secret management controls
- deployment safety controls
- observability controls
- rollback controls
- incident response controls
- documentation controls
- multi-agent handoff controls

---

## 11.3 Control Mapping Template

```text id="0fi7g3"
Control Mapping

Requirement ID:
EAIES control:
Control document:
Control objective:
Implementation evidence:
Verification evidence:
Control owner:
Status:
```

---

# 12. Step 4 — Identify Control Owner

## 12.1 Objective

Assign accountability for each control.

---

## 12.2 Control Owner Types

Control owners may include:

- engineering team
- security team
- platform team
- DevOps team
- SRE team
- product owner
- data owner
- compliance team
- risk owner
- system owner
- service owner

---

## 12.3 Ownership Template

```text id="ymkljp"
Control Ownership

Control:
Owner:
Operator:
Reviewer:
Approver:
Backup owner:
Review frequency:
Escalation path:
```

---

# 13. Step 5 — Define Evidence Required

## 13.1 Objective

Define what evidence is needed to support the control.

---

## 13.2 Evidence Types

Evidence may include:

- requirement review
- architecture review
- code review
- test result
- security test
- OWASP checklist
- secret scan
- dependency scan
- deployment approval
- production readiness checklist
- rollback plan
- incident response record
- audit log
- monitoring dashboard
- access review record
- ADR
- risk register entry

---

## 13.3 Evidence Requirement Template

```text id="kpfxih"
Evidence Requirement

Control:
Evidence required:
Evidence source:
Evidence owner:
Collection method:
Retention location:
Retention period:
Review frequency:
```

---

# 14. Step 6 — Collect Evidence

## 14.1 Objective

Collect and preserve evidence that the control was applied.

---

## 14.2 Evidence Collection Rules

Evidence SHOULD be:

- specific
- dated
- attributable
- tamper-resistant where required
- linked to the change
- retained in approved location
- readable by auditors
- scoped to the requirement

---

## 14.3 Evidence Collection Template

```text id="9y88b5"
Evidence Collection

Requirement ID:
Control:
Evidence item:
Evidence location:
Date:
Collected by:
Result:
Limitations:
```

---

# 15. Step 7 — Assess Residual Risk

## 15.1 Objective

Identify risk remaining after controls are applied.

---

## 15.2 Residual Risk Questions

```text id="32rswl"
What risk remains?
What control reduced the risk?
What was not verified?
What dependency remains?
What assumption remains?
Could the risk affect users, data, security, operations, or compliance?
Who can accept this risk?
```

---

## 15.3 Residual Risk Template

```text id="28xvbd"
Residual Risk Assessment

Risk:
Initial risk level:
Controls applied:
Residual risk level:
Unverified items:
Impact:
Likelihood:
Risk owner:
Acceptance required: Yes / No
```

---

# 16. Step 8 — Record Exceptions

## 16.1 Objective

Document any approved deviation from required control.

---

## 16.2 Exception Requirements

Exceptions MUST include:

- reason
- risk
- owner
- approver
- compensating control
- expiration where possible
- review date
- remediation plan where required

---

## 16.3 Exception Template

```text id="r8pz9v"
Compliance Exception

Exception ID:
Control:
Reason:
Risk:
Compensating control:
Owner:
Approver:
Start date:
Expiration date:
Review date:
Remediation plan:
Status:
```

---

# 17. Step 9 — Review and Approve

## 17.1 Objective

Ensure appropriate review and approval are performed.

---

## 17.2 Approval Triggers

Approval SHOULD be required when:

- high-risk control is waived
- critical-risk control is waived
- secret exposure occurred
- compliance evidence is incomplete
- production deployment proceeds with residual risk
- personal data protection control is affected
- audit logging control is weakened
- access control behavior changes
- incident response obligation is triggered

---

## 17.3 Approval Template

```text id="qtj5x2"
Compliance Approval

Task:
Requirement:
Control:
Risk level:
Residual risk:
Approver:
Approval decision:
Conditions:
Date:
Review date:
```

---

# 18. Step 10 — Report Compliance Mapping

## 18.1 Objective

Provide a concise and evidence-based compliance mapping report.

---

## 18.2 Standard Compliance Report

```md id="qz1jbb"
## Compliance Mapping

Compliance relevance:
Applicable requirements:
EAIES controls applied:
Evidence collected:
Residual risk:
Exceptions:
Approvals:
Not verified:
Recommended follow-up:
```

---

## 18.3 Reporting Rule

The final report MUST NOT claim full compliance beyond the reviewed scope.

Good:

```text id="71ttdp"
This change includes evidence for access control review, authorization tests, and secure logging review. Full organization-wide compliance was not assessed.
```

Bad:

```text id="810agm"
This system is fully compliant.
```

---

# 19. EAIES Control Mapping Matrix

The following matrix provides common mappings between compliance concerns and EAIES documents.

| Compliance Concern   | EAIES Control Source                       | Typical Evidence                    |
| -------------------- | ------------------------------------------ | ----------------------------------- |
| Change governance    | Volume I — Governance Model                | Approval record, gate review        |
| Risk classification  | Volume I — Risk-Based Governance           | Risk register, risk score           |
| Architecture control | Volume III — Architecture Review           | Architecture review notes, ADR      |
| Code change control  | Volume III — Code Modification Policy      | Pull request, diff report           |
| Testing control      | Volume III — Testing Standard              | Test results, CI output             |
| Verification control | Volume II — Evidence-Based Verification    | Command output, verification report |
| Secure coding        | Volume IV — Secure Coding                  | Security review, tests              |
| OWASP review         | Volume IV — OWASP Checklist                | Checklist evidence                  |
| Secret protection    | Volume IV — Secret Management              | Secret scan, rotation record        |
| Deployment safety    | Volume V — Deployment Safety               | Deployment approval, rollout plan   |
| Observability        | Volume V — Observability                   | Logs, metrics, dashboards           |
| Rollback             | Volume V — Rollback Plan                   | Rollback procedure, test            |
| Incident response    | Volume V — Incident Response               | Incident record, timeline           |
| Final reporting      | Volume VI — Final Report Template          | Final report                        |
| Production readiness | Volume VI — Production Readiness Checklist | Readiness checklist                 |
| Multi-agent control  | Volume VII — Multi-Agent Protocol          | Handoff record, verification record |

---

# 20. Common Compliance Domains

## 20.1 Access Control

Compliance concern:

```text id="bcf9xn"
Only authorized users may access protected resources.
```

EAIES controls:

- architecture review
- secure coding
- OWASP broken access control checklist
- authorization testing
- evidence-based verification
- audit logging

Typical evidence:

- authorization policy review
- denied/allowed test results
- protected route inspection
- code review approval
- security review report

---

## 20.2 Data Protection

Compliance concern:

```text id="jwkiia"
Sensitive data must be protected from unauthorized access, exposure, or misuse.
```

EAIES controls:

- secure coding
- secret management
- logging safety
- data flow review
- output filtering
- access control
- compliance evidence register

Typical evidence:

- data flow review
- API response review
- sensitive logging review
- test results
- access control review

---

## 20.3 Secret Protection

Compliance concern:

```text id="0x2ol5"
Credentials, keys, and tokens must be protected.
```

EAIES controls:

- secret management
- secure coding
- OWASP secret checklist
- CI/CD secret review
- secret scanning
- rotation process

Typical evidence:

- secret scan result
- approved secret source
- rotation record
- CI/CD review
- redacted final report

---

## 20.4 Change Management

Compliance concern:

```text id="mer6rz"
Production-impacting changes must be reviewed, approved, verified, and traceable.
```

EAIES controls:

- engineering gates
- risk-based governance
- code modification policy
- testing standard
- deployment safety
- final report template

Typical evidence:

- change ticket
- pull request
- approval record
- test result
- deployment record
- rollback plan

---

## 20.5 Incident Response

Compliance concern:

```text id="875f4q"
Security and operational incidents must be detected, recorded, triaged, and resolved.
```

EAIES controls:

- observability
- incident response
- secret exposure response
- audit logging
- risk register
- post-incident review

Typical evidence:

- incident ticket
- timeline
- mitigation record
- rotation record
- root cause analysis
- follow-up actions

---

# 21. AI-Specific Compliance Mapping

AI-assisted engineering introduces additional compliance considerations.

## 21.1 AI Agent Action Traceability

Compliance concern:

```text id="7o8hfc"
AI-assisted actions must be attributable, reviewable, and auditable.
```

EAIES controls:

- agent workflow
- inspect-before-change
- minimal safe diff
- evidence-based verification
- final report
- multi-agent handoff protocol

Typical evidence:

- task objective
- files inspected
- files changed
- verification evidence
- assumptions
- final report

---

## 21.2 AI Handling of Sensitive Data

Compliance concern:

```text id="0p4uyv"
Sensitive data must not be unnecessarily exposed to AI systems.
```

EAIES controls:

- secure coding
- secret management
- AI-specific secure coding controls
- prompt standard
- compliance mapping

Typical evidence:

- redaction record
- prompt safety note
- sensitive data review
- secret exposure review

---

## 21.3 AI Tool Execution

Compliance concern:

```text id="k5cddo"
AI tools must not perform uncontrolled privileged actions.
```

EAIES controls:

- AI agent operating workflow
- secure coding
- OWASP AI-specific checklist
- deployment safety
- multi-agent protocol

Typical evidence:

- tool permission review
- command approval record
- audit log
- final report
- risk assessment

---

# 22. Compliance Evidence Register

For compliance-relevant work, teams SHOULD maintain a Compliance Evidence Register.

Template:

```text id="hm2w87"
Compliance Evidence Register

Task:
System:
Requirement source:
Requirement ID:
EAIES control:
Control owner:
Evidence required:
Evidence collected:
Evidence location:
Risk level:
Residual risk:
Exception:
Approval:
Date:
Review cycle:
```

Example:

```text id="lqwrh8"
Task: Admin route authorization fix
System: Admin API
Requirement source: Internal Access Control Policy
Requirement ID: ACP-001
EAIES control: Secure Coding / OWASP Broken Access Control
Control owner: Security Engineering
Evidence required:
- authorization tests
- route inspection
- code review
Evidence collected:
- npm test -- auth → 16/16 passing
- protected routes inspected
Evidence location:
- PR #123
Risk level: High
Residual risk:
- staging validation not completed
Exception:
- None
Approval:
- Security review required before deployment
Date:
- 2026-01-01
Review cycle:
- Before production deployment
```

---

# 23. Risk Acceptance

## 23.1 Risk Acceptance Rule

AI Coding Agents MUST NOT accept compliance or security risk on behalf of the organization.

Risk acceptance requires authorized human approval.

---

## 23.2 Risk Acceptance Required When

Risk acceptance is required when:

- control is waived
- required evidence is missing
- high residual risk remains
- critical residual risk remains
- compliance impact is material
- deployment proceeds despite unresolved finding
- production data risk remains
- security verification is incomplete
- compensating control is used instead of required control

---

## 23.3 Risk Acceptance Template

```text id="di1eps"
Risk Acceptance Record

Risk:
Requirement:
Control not fully met:
Reason:
Compensating control:
Residual risk level:
Risk owner:
Approver:
Expiration:
Review date:
Conditions:
```

---

# 24. Compliance Exceptions

## 24.1 Exception Rule

Exceptions must be rare, justified, approved, and reviewed.

---

## 24.2 Exception Lifecycle

```text id="cdj06d"
Request
    ↓
Risk Assessment
    ↓
Compensating Control
    ↓
Approval
    ↓
Time-Bound Exception
    ↓
Periodic Review
    ↓
Closure or Renewal
```

---

## 24.3 Exception Closure

An exception should be closed when:

- required control is implemented
- risk no longer applies
- system is retired
- compensating control becomes permanent and approved
- deadline expires and remediation is complete

---

# 25. Evidence Quality Standard

## 25.1 High-Quality Evidence

High-quality evidence is:

- specific
- current
- linked to task
- produced by actual verification
- attributable
- reviewable
- retained
- not fabricated
- not assumed

---

## 25.2 Low-Quality Evidence

Low-quality evidence includes:

- vague statements
- unsupported claims
- screenshots without context
- incomplete logs
- unlinked test results
- assumptions
- outdated checklists
- unverifiable comments
- AI-generated claims without execution

---

## 25.3 Evidence Quality Checklist

```text id="nyv119"
[ ] Evidence is linked to the task.
[ ] Evidence identifies the control.
[ ] Evidence shows actual result.
[ ] Evidence includes date or context.
[ ] Evidence has an owner or source.
[ ] Evidence is stored in approved location.
[ ] Evidence limitations are disclosed.
```

---

# 26. Compliance Reporting Anti-Patterns

## 26.1 Unsupported Compliance Claim

Bad:

```text id="mzzg9z"
This is compliant.
```

Good:

```text id="frhikr"
Mapped this change to access control requirements and collected authorization test evidence. Broader compliance review was not performed.
```

---

## 26.2 Evidence-Free Control Claim

Bad:

```text id="yh6z1x"
Security controls were applied.
```

Good:

```text id="6q8iz8"
Authorization middleware was inspected, admin route tests were added, and `npm test -- auth` passed.
```

---

## 26.3 Hidden Exception

Bad:

```text id="cx10xt"
Skipped security scan without reporting it.
```

Good:

```text id="mm5fdj"
Security scan was not run because scanner was unavailable. This remains unverified and should be completed before production deployment.
```

---

## 26.4 AI Overclaiming Legal Compliance

Bad:

```text id="5rgyuz"
This satisfies all privacy laws.
```

Good:

```text id="fpwm1m"
This mapping identifies engineering controls for data protection review. Legal compliance must be confirmed by authorized legal or compliance personnel.
```

---

# 27. Examples

## 27.1 Example — Access Control Compliance Mapping

Task:

Fix authorization for admin-only endpoint.

Mapping:

```text id="u5crzb"
Requirement:
Admin functions must be restricted to authorized users.

EAIES controls:
- Secure Coding authorization requirements
- OWASP Broken Access Control checklist
- Testing Standard authorization test cases
- Evidence-Based Verification final report

Evidence:
- route inspection
- admin policy review
- tests for normal user denied
- tests for admin allowed
- test command result

Residual risk:
- staging validation not performed
```

---

## 27.2 Example — Secret Exposure Compliance Mapping

Task:

Remove hardcoded production API key.

Mapping:

```text id="9mreyl"
Requirement:
Production secrets must not be stored in source control.

EAIES controls:
- Secret Management hardcoding prohibition
- Secret exposure response
- Secret rotation record
- Secure Coding secret handling
- OWASP Secret Management checklist

Evidence:
- hardcoded value removed
- runtime secret reference added
- rotation recommended
- secret scan result
- exposure report

Residual risk:
- repository history exposure pending review
```

---

## 27.3 Example — Deployment Compliance Mapping

Task:

Deploy high-risk authentication change.

Mapping:

```text id="c3cguu"
Requirement:
High-risk production changes require review, verification, and rollback plan.

EAIES controls:
- Engineering Gates
- Evidence-Based Verification
- Secure Coding
- Deployment Safety
- Rollback Plan
- Production Readiness Checklist

Evidence:
- risk classification
- authentication tests
- security review
- deployment checklist
- rollback procedure
- approval record
```

---

## 27.4 Example — AI Tool Execution Compliance Mapping

Task:

Allow AI agent to execute limited shell commands.

Mapping:

```text id="rrbgl7"
Requirement:
Privileged automation must be controlled and auditable.

EAIES controls:
- AI Agent Operating System
- Secure Coding AI-specific controls
- OWASP AI-Specific Security checklist
- Multi-Agent Protocol
- Audit Guide

Evidence:
- allowed command list
- tool permission review
- approval requirement for destructive actions
- command audit log
- final report
```

---

# 28. Compliance Mapping Checklist

Before completing compliance-relevant work, confirm:

```text id="yx14bz"
[ ] Compliance relevance was assessed.
[ ] Applicable requirement was identified.
[ ] EAIES controls were selected.
[ ] Control owner was identified.
[ ] Evidence requirements were defined.
[ ] Evidence was collected where possible.
[ ] Evidence limitations were disclosed.
[ ] Residual risk was assessed.
[ ] Exceptions were recorded.
[ ] Risk acceptance was escalated where required.
[ ] Final report avoids unsupported compliance claims.
```

---

# 29. Metrics

Organizations SHOULD track:

- compliance mapping completion rate
- control evidence completeness
- unmapped compliance requirements
- open compliance exceptions
- overdue exception reviews
- residual high-risk items
- control owner coverage
- audit finding count
- repeat audit findings
- unsupported compliance claim incidents
- evidence quality score
- AI-assisted work with missing evidence
- high-risk changes without compliance review
- average time to collect evidence

---

# 30. Audit Criteria

An auditor SHOULD be able to confirm:

- compliance relevance was assessed
- applicable requirements were identified
- EAIES controls were mapped
- control owners were assigned
- evidence requirements were defined
- evidence was collected or limitations were disclosed
- residual risk was recorded
- exceptions were approved where required
- risk acceptance was performed by authorized humans
- reports did not overclaim compliance
- AI-specific compliance risks were considered where relevant
- evidence is retained in an approved location

---

# 31. Relationship to Other EAIES Documents

This document builds on:

```text id="cb5dci"
Volume-IV-Security-Risk-Compliance/README.md
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-IV-Security-Risk-Compliance/02-OWASP-Checklist.md
Volume-IV-Security-Risk-Compliance/03-Secret-Management.md
```

It maps controls from:

```text id="fbeedk"
Volume-I-Governance/01-Governance-Model.md
Volume-I-Governance/03-Engineering-Gates.md
Volume-I-Governance/04-Risk-Based-Governance.md
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
Volume-III-Engineering/01-Architecture-Review.md
Volume-III-Engineering/02-Code-Modification-Policy.md
Volume-III-Engineering/03-Testing-Standard.md
```

It is expanded operationally by:

```text id="ojt32a"
Volume-V-Operations/01-Deployment-Safety.md
Volume-V-Operations/02-Observability.md
Volume-V-Operations/03-Rollback-Plan.md
Volume-V-Operations/04-Incident-Response.md
Volume-VI-Templates-Checklists-Playbooks/01-Final-Report-Template.md
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
Appendix/Audit-Guide.md
```

---

# 32. Summary

Compliance Mapping connects engineering work to governance, evidence, control ownership, and audit readiness.

The essential rules are:

```text id="d1azzh"
Identify compliance relevance.
Map requirements to EAIES controls.
Collect evidence.
Assign owners.
Record exceptions.
Escalate risk acceptance.
Avoid unsupported compliance claims.
Retain audit evidence.
```

AI Coding Agents may assist with mapping, documentation, evidence organization, and checklist completion.

AI Coding Agents MUST NOT independently certify legal, regulatory, or organizational compliance.

Compliance requires mapped controls, actual evidence, and accountable human review.

---

# 33. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 34. Volume IV Completion Note

This document completes the Security, Risk & Compliance set:

```text id="diqf9s"
Volume-IV-Security-Risk-Compliance/README.md
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-IV-Security-Risk-Compliance/02-OWASP-Checklist.md
Volume-IV-Security-Risk-Compliance/03-Secret-Management.md
Volume-IV-Security-Risk-Compliance/04-Compliance-Mapping.md
```

After saving this file, continue with:

```text id="i3x1vq"
Volume-V-Operations/README.md
```

Volume V defines the enterprise operational standards for deployment safety, observability, rollback planning, and incident response.
