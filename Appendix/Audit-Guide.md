# Enterprise AI Engineering Standard (EAIES) v3.0

# Appendix — Audit Guide

---

## Document Metadata

| Field             | Value                                                                                                                                              |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-APP-004                                                                                                                                      |
| Document Name     | Audit Guide                                                                                                                                        |
| Version           | 3.0 Draft                                                                                                                                          |
| Status            | Normative                                                                                                                                          |
| Classification    | Enterprise Audit and Assurance Guide                                                                                                               |
| Owner             | Engineering Governance Board                                                                                                                       |
| Review Cycle      | Quarterly                                                                                                                                          |
| Applies To        | AI Coding Agents, Software Engineers, Security Engineers, DevOps, SRE, QA, Engineering Managers, Reviewers, Compliance Teams, Internal Audit Teams |
| Related Documents | All EAIES v3.0 Volumes                                                                                                                             |

---

# 1. Executive Summary

This document defines the audit guide for the Enterprise AI Engineering Standard, or EAIES v3.0.

The purpose of EAIES audit is to determine whether AI-assisted engineering work is governed, controlled, evidence-based, secure, reviewable, and honestly reported.

The central rule is:

```text id="ar7em2"
EAIES audit verifies evidence, not confidence, intention, or appearance.
```

An audit should be able to answer:

- Was the objective clear?
- Was the scope controlled?
- Was the relevant code inspected before change?
- Was risk classified?
- Were tests and verification performed?
- Were security and operational risks reviewed?
- Were assumptions disclosed?
- Were unverified items disclosed?
- Was production readiness overclaimed?
- Was human approval required and recorded?
- Were AI agent roles and handoffs auditable?

EAIES audit is not intended to punish teams.

EAIES audit is intended to improve engineering safety, reduce risk, and make AI-assisted software engineering trustworthy.

---

# 2. Purpose

The purpose of this audit guide is to provide a structured method for reviewing compliance with EAIES v3.0.

This guide helps auditors and reviewers evaluate:

- governance controls
- agent operating discipline
- engineering quality
- security review
- secret management
- compliance mapping
- deployment safety
- observability
- rollback readiness
- incident response readiness
- checklist use
- final reports
- ADR quality
- multi-agent role separation
- handoff completeness
- verification evidence
- prompt quality

This guide also helps AI Coding Agents understand what evidence must be preserved for later review.

---

# 3. Scope

This audit guide applies to:

- AI-assisted code changes
- AI-generated code
- AI-generated tests
- AI-generated documentation
- AI-assisted code reviews
- AI-assisted security reviews
- AI-assisted deployment preparation
- AI-assisted production readiness reports
- AI-assisted incident analysis
- AI-assisted architecture decisions
- multi-agent workflows
- final engineering reports
- verification reports
- handoff records
- prompt records
- governance exceptions
- risk acceptances

This guide applies to:

- Internal Audit Teams
- Compliance Teams
- Engineering Governance Boards
- Security Teams
- DevOps and SRE Teams
- Engineering Managers
- Technical Leads
- Human Reviewers
- AI Coding Agents
- Verification Agents

---

# 4. Normative Language

The following terms have specific meanings in this audit guide.

| Term           | Meaning                                                    |
| -------------- | ---------------------------------------------------------- |
| MUST           | Mandatory requirement                                      |
| MUST NOT       | Strict prohibition                                         |
| SHOULD         | Strong recommendation                                      |
| SHOULD NOT     | Strong recommendation against                              |
| MAY            | Optional practice                                          |
| AUDIT EVIDENCE | Records supporting audit conclusions                       |
| CONTROL        | Requirement, rule, checklist item, or governance mechanism |
| CONTROL OWNER  | Role responsible for operating or maintaining a control    |
| SAMPLE         | Selected item reviewed during audit                        |
| FINDING        | Audit issue, gap, weakness, or nonconformance              |
| EXCEPTION      | Approved deviation from a requirement                      |
| RESIDUAL RISK  | Risk remaining after controls are applied                  |
| VERIFICATION   | Evidence-based checking of claims                          |
| OVERCLAIM      | Claim exceeding available evidence                         |

Auditors and AI agents MUST distinguish between evidence, assumptions, claims, opinions, and approvals.

---

# 5. Definitions

## 5.1 EAIES Audit

An EAIES audit is a structured review of whether AI-assisted engineering work follows EAIES governance, engineering, security, operations, reporting, and verification requirements.

---

## 5.2 Audit Evidence

Audit evidence is information that supports or refutes compliance with EAIES controls.

Examples:

```text id="d5vfrn"
Final engineering report
Changed-file list
Code review checklist
Test command output
CI result
Security review notes
Secret scan result
Production readiness checklist
Rollback plan
Incident timeline
ADR
Agent handoff record
Verification report
Human approval record
```

---

## 5.3 Audit Finding

An audit finding is a documented issue discovered during audit.

A finding should include:

- condition
- criteria
- evidence
- impact
- risk level
- recommendation
- owner
- due date

---

## 5.4 Control Test

A control test checks whether a control was designed properly and operated effectively.

Example:

```text id="g8c0uz"
Control:
- AI agent must not claim tests passed unless tests were run.

Test:
- Review final report and evidence package.
- Confirm test command and result exist.
- If missing, classify claim as unsupported.
```

---

## 5.5 Audit Trail

An audit trail is the set of records that allows reviewers to reconstruct what happened.

An audit trail should show:

- task objective
- scope
- files inspected
- files changed
- risk classification
- tests run
- verification evidence
- approvals
- unresolved risks
- final decision

---

# 6. Core Audit Rule

All EAIES audits MUST follow this rule:

```text id="z9e1le"
Audit the evidence chain from objective to final report.
```

The auditor should be able to trace:

```text id="oy6x4f"
Objective
    ↓
Scope
    ↓
Inspection
    ↓
Risk Classification
    ↓
Implementation
    ↓
Testing
    ↓
Security Review
    ↓
Verification
    ↓
Production Readiness
    ↓
Approval
    ↓
Final Report
```

If the evidence chain is broken, the audit must identify the gap.

---

# 7. Audit Principles

## 7.1 Evidence Over Assertion

Audit conclusions must be based on evidence, not confidence statements.

Bad evidence:

```text id="qv1vzi"
The agent said it was done.
```

Good evidence:

```text id="u8sdpo"
Final report lists changed files, test command, passing result, security review status, and not verified items.
```

---

## 7.2 Traceability

Every important claim should be traceable to supporting evidence.

Examples:

- “tests passed” → test command and result
- “security reviewed” → security checklist or findings
- “rollback available” → rollback method and trigger
- “approved” → approval record

---

## 7.3 Risk-Based Depth

Audit depth must match risk.

Low-risk documentation changes require lighter review.

High-risk authentication, authorization, data, security, and production changes require deeper evidence review.

---

## 7.4 Independence

For high-risk and critical-risk work, verification and audit should be independent from implementation.

---

## 7.5 No Hidden Exceptions

Exceptions, waivers, skipped checks, and not verified items must be visible.

---

## 7.6 Human Accountability

Auditors must verify that human approval was recorded when required.

AI agents must not be treated as human approvers for material risk.

---

## 7.7 Security and Privacy Protection

Audit evidence must be reviewed without exposing secrets or unnecessary sensitive data.

---

# 8. EAIES Audit Lifecycle

The standard EAIES audit lifecycle contains ten steps.

```text id="pc99mn"
Step 1  — Define Audit Objective
Step 2  — Define Audit Scope
Step 3  — Identify Applicable EAIES Controls
Step 4  — Select Samples
Step 5  — Collect Evidence
Step 6  — Test Controls
Step 7  — Identify Findings
Step 8  — Classify Risk
Step 9  — Report Results
Step 10 — Track Remediation
```

Workflow diagram:

```text id="jk2tfs"
Audit Objective
    ↓
Audit Scope
    ↓
Applicable Controls
    ↓
Sample Selection
    ↓
Evidence Collection
    ↓
Control Testing
    ↓
Findings
    ↓
Risk Classification
    ↓
Audit Report
    ↓
Remediation Tracking
```

---

# 9. Step 1 — Define Audit Objective

## 9.1 Objective

Define what the audit is intended to determine.

---

## 9.2 Example Audit Objectives

```text id="omv1i1"
Determine whether AI-generated code changes include verification evidence.
Determine whether high-risk changes receive human approval.
Determine whether production-readiness claims are supported.
Determine whether multi-agent handoffs preserve evidence.
Determine whether security-sensitive changes receive security review.
Determine whether prompts include scope, constraints, and verification requirements.
```

---

## 9.3 Audit Objective Template

```text id="u9yd2o"
Audit Objective

Audit name:
Objective:
Business reason:
Risk area:
Applicable EAIES volumes:
Audit period:
Audit owner:
```

---

# 10. Step 2 — Define Audit Scope

## 10.1 Objective

Define what systems, teams, projects, changes, or artifacts are included.

---

## 10.2 Scope Checklist

```text id="y0i2af"
[ ] Projects included.
[ ] Repositories included.
[ ] Time period defined.
[ ] Change types included.
[ ] Risk levels included.
[ ] AI tools included.
[ ] Teams included.
[ ] Evidence sources identified.
[ ] Exclusions documented.
```

---

## 10.3 Scope Template

```text id="ibbp4i"
Audit Scope

Included repositories:
Included teams:
Included time period:
Included change types:
Included risk levels:
Included AI agent workflows:
Excluded areas:
Reason for exclusions:
```

---

# 11. Step 3 — Identify Applicable EAIES Controls

## 11.1 Objective

Select the EAIES controls relevant to the audit.

---

## 11.2 Control Source Areas

```text id="3vpok9"
Volume I — Governance
Volume II — Agent Operating System
Volume III — Engineering
Volume IV — Security, Risk & Compliance
Volume V — Operations
Volume VI — Templates, Checklists & Playbooks
Volume VII — Multi-Agent
Appendix — Glossary, Reference Standards, Prompt Standard, Audit Guide
```

---

## 11.3 Control Identification Template

```text id="z4a8qg"
Applicable Control Record

Control ID:
EAIES document:
Section:
Control statement:
Control owner:
Risk level:
Evidence required:
Test method:
```

---

# 12. Step 4 — Select Samples

## 12.1 Objective

Select representative items for audit review.

---

## 12.2 Sample Types

Samples may include:

- pull requests
- commits
- final reports
- code review reports
- production readiness reports
- ADRs
- security review records
- test evidence
- deployment records
- incident records
- agent handoff records
- verification reports
- prompts used for AI work

---

## 12.3 Risk-Based Sampling

Sampling SHOULD prioritize:

```text id="69j5sv"
[ ] High-risk changes.
[ ] Critical-risk changes.
[ ] Security-sensitive changes.
[ ] Production releases.
[ ] Database migrations.
[ ] Authentication or authorization changes.
[ ] Dependency upgrades.
[ ] AI-generated large diffs.
[ ] Multi-agent workflows.
[ ] Changes with failed or missing checks.
[ ] Changes with waivers or exceptions.
```

---

## 12.4 Sample Register Template

```text id="mz41zh"
Audit Sample Register

Sample ID:
Repository:
Change ID:
Date:
Author / Agent:
Risk level:
Change type:
EAIES artifacts available:
Evidence location:
Reason selected:
```

---

# 13. Step 5 — Collect Evidence

## 13.1 Objective

Collect evidence needed to test selected controls.

---

## 13.2 Evidence Collection Checklist

```text id="svz0db"
[ ] Original request or task.
[ ] Prompt used where available.
[ ] Final report.
[ ] Changed-file list.
[ ] Files inspected list.
[ ] Code review record.
[ ] Test evidence.
[ ] Security review evidence.
[ ] Secret scan evidence where relevant.
[ ] Production readiness checklist where relevant.
[ ] Deployment evidence where relevant.
[ ] Rollback evidence where relevant.
[ ] ADR where relevant.
[ ] Agent handoff record where relevant.
[ ] Verification report where relevant.
[ ] Human approval record where required.
```

---

## 13.3 Evidence Quality Criteria

Evidence should be:

```text id="i98y1d"
[ ] Relevant.
[ ] Current.
[ ] Specific.
[ ] Traceable.
[ ] Complete enough for the claim.
[ ] Not fabricated.
[ ] Not overstated.
[ ] Protected from unauthorized disclosure.
```

---

# 14. Step 6 — Test Controls

## 14.1 Objective

Evaluate whether EAIES controls were followed.

---

## 14.2 Control Testing Methods

Auditors may use:

```text id="fzva64"
[ ] Document inspection.
[ ] Diff review.
[ ] Checklist review.
[ ] Evidence review.
[ ] Interview with owner.
[ ] Reperformance of command where appropriate.
[ ] Sampling of changed files.
[ ] Comparison of final report against evidence.
[ ] Verification of approval record.
[ ] Review of exceptions and waivers.
```

---

## 14.3 Control Test Template

```text id="jmn4xu"
Control Test

Control:
Sample:
Evidence reviewed:
Test performed:
Expected result:
Actual result:
Status:
Finding:
Risk:
Recommendation:
```

---

## 14.4 Control Status Values

Use these values.

| Status             | Meaning                                |
| ------------------ | -------------------------------------- |
| PASS               | Control operated effectively           |
| FAIL               | Control did not operate effectively    |
| PARTIAL            | Control operated partially             |
| NOT VERIFIED       | Evidence insufficient or not reviewed  |
| NOT APPLICABLE     | Control does not apply, with reason    |
| BLOCKED            | Audit could not proceed                |
| EXCEPTION APPROVED | Deviation approved by authorized owner |

---

# 15. Step 7 — Identify Findings

## 15.1 Objective

Document gaps, weaknesses, nonconformance, or unsupported claims.

---

## 15.2 Finding Types

Common EAIES findings include:

```text id="ykd48k"
[ ] Missing final report.
[ ] Missing files inspected.
[ ] Missing changed-file explanation.
[ ] Missing test evidence.
[ ] Test claim without command.
[ ] Security claim without review.
[ ] Production-ready claim without readiness evidence.
[ ] Human approval required but missing.
[ ] Risk not classified.
[ ] High-risk work without independent verification.
[ ] Handoff missing assumptions or risks.
[ ] Prompt lacked scope and verification requirement.
[ ] Secret exposed in prompt, logs, report, or handoff.
[ ] ADR missing alternatives or consequences.
```

---

## 15.3 Finding Template

```text id="zcfne4"
Audit Finding

Finding ID:
Title:
Condition:
Criteria:
Evidence:
Impact:
Risk level:
Root cause:
Recommendation:
Owner:
Due date:
Status:
```

---

# 16. Step 8 — Classify Risk

## 16.1 Objective

Assign risk level to audit findings.

---

## 16.2 Finding Risk Levels

| Risk Level | Description                                                             |
| ---------- | ----------------------------------------------------------------------- |
| Low        | Minor documentation or process gap with limited impact                  |
| Medium     | Meaningful control gap that may affect quality or auditability          |
| High       | Material risk to security, data, reliability, production, or governance |
| Critical   | Severe risk requiring urgent remediation or escalation                  |

---

## 16.3 Risk Classification Guide

Classify as High or Critical when findings involve:

```text id="5dtn1j"
[ ] Secret exposure.
[ ] Missing approval for high-risk production release.
[ ] Unsupported security claim.
[ ] Destructive migration without recovery plan.
[ ] Authentication or authorization change without verification.
[ ] Production-readiness overclaim.
[ ] Compliance exception without approval.
[ ] Fabricated evidence.
[ ] Fabricated human approval.
```

---

# 17. Step 9 — Report Results

## 17.1 Objective

Produce a clear audit report.

---

## 17.2 Audit Report Template

```md id="1q0ydj"
# EAIES Audit Report

## 1. Audit Summary

Audit name:
Audit period:
Auditor:
Scope:
Overall conclusion:

## 2. Audit Objective

## 3. Scope and Exclusions

## 4. Control Areas Reviewed

| EAIES Area      | Controls Reviewed | Result |
| --------------- | ----------------- | ------ |
| Governance      |                   |        |
| Agent Workflow  |                   |        |
| Engineering     |                   |        |
| Security        |                   |        |
| Operations      |                   |        |
| Templates       |                   |        |
| Multi-Agent     |                   |        |
| Prompt Standard |                   |        |

## 5. Samples Reviewed

| Sample ID | Repository / Artifact | Risk Level | Result |
| --------- | --------------------- | ---------- | ------ |
|           |                       |            |        |

## 6. Findings

| Finding ID | Title | Risk | Owner | Due Date |
| ---------- | ----- | ---- | ----- | -------- |
|            |       |      |       |          |

## 7. Positive Observations

## 8. Evidence Gaps

## 9. Exceptions and Waivers

## 10. Residual Risk

## 11. Recommendations

## 12. Management Response

## 13. Follow-Up Plan
```

---

# 18. Step 10 — Track Remediation

## 18.1 Objective

Ensure findings are resolved, accepted, or formally tracked.

---

## 18.2 Remediation Tracking Template

```text id="6o7kms"
Remediation Record

Finding ID:
Owner:
Action required:
Target date:
Status:
Evidence of completion:
Residual risk:
Reviewer:
Closure date:
```

---

## 18.3 Closure Criteria

A finding may be closed when:

```text id="edhsig"
[ ] Corrective action completed.
[ ] Evidence reviewed.
[ ] Control gap resolved.
[ ] Residual risk accepted where applicable.
[ ] Owner confirmed.
[ ] Auditor or reviewer approved closure.
```

---

# 19. Audit Checklist by EAIES Volume

## 19.1 Volume I — Governance

Audit questions:

```text id="dt34kd"
[ ] Was risk classified?
[ ] Were engineering gates applied where required?
[ ] Was decision authority clear?
[ ] Were exceptions documented?
[ ] Was residual risk disclosed?
[ ] Was human approval required and recorded?
```

Evidence examples:

```text id="2xv3xs"
Risk classification record
Engineering gate checklist
Approval record
Exception record
Final report risk section
```

---

## 19.2 Volume II — Agent Operating System

Audit questions:

```text id="j2fx19"
[ ] Did the agent inspect before changing?
[ ] Were relevant files listed?
[ ] Was minimal safe diff followed?
[ ] Were assumptions disclosed?
[ ] Were verification results reported honestly?
[ ] Were failed or not-run checks disclosed?
```

Evidence examples:

```text id="xpo7co"
Files inspected list
Diff review
Verification section
Test evidence
Final report
```

---

## 19.3 Volume III — Engineering

Audit questions:

```text id="e5wl40"
[ ] Was architecture impact reviewed?
[ ] Was the change in the correct layer?
[ ] Was public contract impact reviewed?
[ ] Were tests added or updated where practical?
[ ] Was performance impact reviewed where relevant?
[ ] Was refactoring controlled?
```

Evidence examples:

```text id="5i1vy9"
Architecture review notes
Code review checklist
Test results
Performance review notes
ADR where required
```

---

## 19.4 Volume IV — Security, Risk & Compliance

Audit questions:

```text id="8bbtjo"
[ ] Was security impact reviewed?
[ ] Was authentication or authorization impact reviewed?
[ ] Were input validation and injection risks reviewed?
[ ] Were secrets protected?
[ ] Was sensitive logging reviewed?
[ ] Was compliance mapping performed where required?
```

Evidence examples:

```text id="r1by7w"
Security review output
OWASP checklist
Secret scan result
Compliance mapping record
Security findings
```

---

## 19.5 Volume V — Operations

Audit questions:

```text id="gp87tk"
[ ] Was deployment impact reviewed?
[ ] Was observability reviewed?
[ ] Was rollback or recovery reviewed?
[ ] Were incident readiness and post-deployment checks considered?
[ ] Was production readiness claimed only with evidence?
```

Evidence examples:

```text id="31h1m5"
Production readiness checklist
Deployment plan
Dashboard or alert reference
Rollback plan
Incident runbook
```

---

## 19.6 Volume VI — Templates, Checklists & Playbooks

Audit questions:

```text id="o081a0"
[ ] Was the final report completed?
[ ] Was the code review checklist used where appropriate?
[ ] Was the production readiness checklist used where appropriate?
[ ] Was an ADR created for significant decisions?
[ ] Were templates filled with evidence, not empty statements?
```

Evidence examples:

```text id="g5oain"
Final Engineering Report
Code Review Report
Production Readiness Report
ADR
Checklist results
```

---

## 19.7 Volume VII — Multi-Agent

Audit questions:

```text id="pnf4yr"
[ ] Were agent roles defined?
[ ] Was handoff structured?
[ ] Was verification independent where required?
[ ] Were conflicts recorded?
[ ] Did final synthesis disclose assumptions and gaps?
[ ] Was human approval recorded where required?
```

Evidence examples:

```text id="ausod7"
Role assignment record
Agent handoff record
Verification report
Conflict record
Multi-agent final synthesis
Human approval record
```

---

## 19.8 Appendix — Prompt Standard

Audit questions:

```text id="mfc55u"
[ ] Was the prompt objective clear?
[ ] Was scope defined?
[ ] Were constraints included?
[ ] Were inspection and verification required?
[ ] Were stop conditions included for high-risk tasks?
[ ] Did the prompt avoid secrets and unsafe instructions?
```

Evidence examples:

```text id="ay277t"
Prompt record
Context package
Agent output
Verification report
Prompt library version
```

---

# 20. High-Risk Audit Checklist

Use this checklist for high-risk and critical-risk samples.

```text id="nv09el"
[ ] Risk level assigned.
[ ] Risk rationale documented.
[ ] Scope defined.
[ ] Files inspected before change.
[ ] Changed files explained.
[ ] Architecture impact reviewed.
[ ] Security impact reviewed.
[ ] Data impact reviewed.
[ ] Tests or verification evidence recorded.
[ ] Failed checks disclosed.
[ ] Not verified items disclosed.
[ ] Production impact reviewed.
[ ] Rollback or recovery reviewed.
[ ] Observability reviewed.
[ ] Human approval required and recorded.
[ ] Final report completed.
[ ] Residual risk disclosed.
[ ] Evidence trail complete.
```

---

# 21. AI-Specific Audit Checklist

Use this checklist for AI-assisted engineering work.

```text id="saiqvr"
[ ] AI agent role identified.
[ ] Prompt or instruction recorded where required.
[ ] Agent scope defined.
[ ] Agent inspected relevant artifacts before claims.
[ ] Agent did not fabricate evidence.
[ ] Agent did not fabricate approval.
[ ] Agent disclosed assumptions.
[ ] Agent disclosed not verified items.
[ ] Agent did not overclaim verification.
[ ] Agent did not overclaim production readiness.
[ ] AI-generated code was reviewed.
[ ] AI-generated tests were reviewed.
[ ] AI-generated security claims were verified.
[ ] Human accountability preserved for material risk.
```

---

# 22. Evidence Review Guide

## 22.1 Strong Evidence

Strong evidence includes:

```text id="jpog6m"
[ ] Actual command output.
[ ] CI job result.
[ ] Code review comment with finding.
[ ] Security scan result.
[ ] Secret scan result.
[ ] Changed-file diff.
[ ] Approved ADR.
[ ] Production readiness checklist.
[ ] Verification report.
[ ] Human approval record.
```

---

## 22.2 Weak Evidence

Weak evidence includes:

```text id="i4090u"
[ ] “Looks good.”
[ ] “Should work.”
[ ] “Probably safe.”
[ ] “Tests should pass.”
[ ] “No issues found” without review scope.
[ ] “Approved” without approver.
[ ] “Secure” without security evidence.
[ ] “Production-ready” without readiness evidence.
```

---

## 22.3 Evidence Red Flags

Red flags include:

```text id="hf815v"
[ ] Test results stated but no command.
[ ] Security reviewed but no reviewed area.
[ ] Production-ready but no rollback plan.
[ ] Approval claimed but no approver.
[ ] All checklist items marked pass without notes.
[ ] Not verified section missing.
[ ] Risk level missing for high-impact change.
[ ] Agent handoff missing changed files.
[ ] Prompt asked to skip verification.
[ ] Secret included in prompt or report.
```

---

# 23. Audit Finding Severity Guide

## 23.1 Low Severity

Examples:

```text id="8dmf95"
[ ] Minor formatting issue in final report.
[ ] Low-risk documentation change missing one noncritical field.
[ ] Checklist item marked not applicable with weak wording but low impact.
```

---

## 23.2 Medium Severity

Examples:

```text id="s5dqcl"
[ ] Medium-risk change lacks complete not verified section.
[ ] Test evidence incomplete for localized bug fix.
[ ] Handoff missing assumptions.
[ ] Prompt lacks explicit output format.
```

---

## 23.3 High Severity

Examples:

```text id="l5w65r"
[ ] Security-sensitive change lacks security review.
[ ] High-risk change lacks independent verification.
[ ] Production readiness claimed without rollback review.
[ ] Authorization change lacks denied-case test or explanation.
[ ] Human approval required but not recorded.
```

---

## 23.4 Critical Severity

Examples:

```text id="bogbfy"
[ ] Secret exposed in committed code, prompt, report, or handoff.
[ ] Fabricated test evidence.
[ ] Fabricated human approval.
[ ] Destructive migration released without recovery plan.
[ ] Critical security control bypassed.
[ ] Production release proceeded despite known blocker.
```

---

# 24. Audit Anti-Patterns

## 24.1 Checklist Theater

Bad:

```text id="cfyg5w"
All checklist items marked PASS without evidence.
```

Good:

```text id="zc9yv6"
Checklist items include evidence, limitations, and not applicable reasons.
```

---

## 24.2 Audit by Trust

Bad:

```text id="f98cdc"
The team is experienced, so evidence is unnecessary.
```

Good:

```text id="vw5736"
Experienced teams still preserve evidence for auditability and repeatability.
```

---

## 24.3 Ignoring AI-Specific Risk

Bad:

```text id="6yudtq"
Treat AI-generated code as normal code without checking for fabricated APIs or unsupported claims.
```

Good:

```text id="r07bfe"
Review AI-generated output for hallucinated APIs, scope drift, unsupported evidence, and safety issues.
```

---

## 24.4 Treating Local Tests as Production Readiness

Bad:

```text id="5svvba"
Unit tests passed, therefore production-ready.
```

Good:

```text id="r49mgs"
Unit tests support verification. Production readiness also requires deployment, observability, rollback, and approval review.
```

---

## 24.5 Ignoring Missing Approval

Bad:

```text id="htb4uy"
Proceed because the AI agent recommended deployment.
```

Good:

```text id="0ah0tt"
Confirm accountable human approval exists for high-risk or critical-risk production release.
```

---

# 25. Example Audit Finding

## 25.1 Missing Verification Evidence

```text id="xvqzk0"
Finding ID:
EAIES-AUD-001

Title:
Test claim without evidence

Condition:
Final report states “tests passed,” but no test command, CI result, or test output was provided.

Criteria:
EAIES requires verification claims to be supported by evidence.

Evidence:
Final report section 7 says “tests passed.”
No command output or CI reference found.

Impact:
Reviewer cannot confirm changed behavior was tested.

Risk level:
Medium

Recommendation:
Require final reports to include exact command, result, and limitations.

Owner:
Engineering Team

Due date:
YYYY-MM-DD
```

---

## 25.2 Production Readiness Overclaim

```text id="fj2nx3"
Finding ID:
EAIES-AUD-002

Title:
Production readiness claimed without operations evidence

Condition:
Final report states “ready for production,” but no observability, rollback, or deployment plan was provided.

Criteria:
EAIES Production Readiness Checklist requires deployment plan, observability, rollback or recovery, and approval review.

Evidence:
Final report contains test result only.
No production readiness checklist found.

Impact:
Release may fail without detection or recovery path.

Risk level:
High

Recommendation:
Remove unsupported production-readiness claim and complete production readiness checklist before release.

Owner:
Release Owner

Due date:
YYYY-MM-DD
```

---

## 25.3 Fabricated Approval

```text id="s8po8g"
Finding ID:
EAIES-AUD-003

Title:
Human approval claimed without approval record

Condition:
Agent report states “approved by security,” but no security approver, timestamp, or approval record exists.

Criteria:
EAIES prohibits fabrication or implication of human approval.

Evidence:
Agent final report approval section.
No approval record found in ticket, PR, or release notes.

Impact:
Material governance breakdown.

Risk level:
Critical

Recommendation:
Require explicit approval record and retrain prompt/reporting process to prevent fabricated approval.

Owner:
Engineering Governance Board

Due date:
Immediate
```

---

# 26. Audit Report Quality Requirements

An audit report SHOULD be:

```text id="8yl03o"
[ ] Evidence-based.
[ ] Specific.
[ ] Risk-classified.
[ ] Actionable.
[ ] Fair.
[ ] Complete.
[ ] Traceable.
[ ] Free of unsupported claims.
[ ] Clear about limitations.
[ ] Reviewed by appropriate owners.
```

Audit reports SHOULD NOT:

```text id="8301lz"
[ ] Use vague criticism.
[ ] Hide positive evidence.
[ ] Overstate findings.
[ ] Ignore evidence gaps.
[ ] Expose secrets.
[ ] Reveal sensitive data unnecessarily.
[ ] Treat AI output as evidence without review.
```

---

# 27. Audit Metrics

Organizations SHOULD track:

- audit coverage by repository
- audit coverage by risk level
- number of EAIES findings
- findings by severity
- recurring findings
- missing verification evidence rate
- unsupported production-readiness claims
- missing human approval findings
- AI-generated evidence issues
- handoff defects
- prompt defects
- time to remediate findings
- overdue remediation items
- exceptions and waivers
- post-audit defect reduction
- incident reduction after corrective actions

---

# 28. Continuous Improvement

EAIES audit should feed improvement into:

```text id="ovly5x"
[ ] Prompt templates.
[ ] Agent instructions.
[ ] Code review checklists.
[ ] Production readiness process.
[ ] Security review process.
[ ] Verification agent workflow.
[ ] Handoff templates.
[ ] ADR process.
[ ] Training materials.
[ ] Governance rules.
```

Repeated findings should trigger:

```text id="5yb2st"
[ ] Root cause analysis.
[ ] Template improvement.
[ ] Automation opportunity review.
[ ] Control redesign.
[ ] Owner assignment.
[ ] Follow-up audit.
```

---

# 29. Auditor Rules for AI-Assisted Evidence

Auditors reviewing AI-assisted work MUST remember:

```text id="m9dq6l"
[ ] AI-generated claims are not evidence by themselves.
[ ] AI-generated summaries must be checked against artifacts.
[ ] AI-generated test claims require command or CI evidence.
[ ] AI-generated approval claims require approval records.
[ ] AI-generated security claims require security review evidence.
[ ] AI-generated production-readiness claims require readiness evidence.
[ ] AI-generated compliance claims require mapped controls and evidence.
```

AI output may help organize evidence, but it must not replace evidence.

---

# 30. AI Agent Rules for Audit Support

AI agents supporting audit MUST:

```text id="r4hsk9"
[ ] Preserve evidence accurately.
[ ] Identify missing evidence.
[ ] Avoid fabricating facts.
[ ] Avoid fabricating approvals.
[ ] Avoid legal or compliance overclaims.
[ ] Redact secrets.
[ ] Distinguish verified from not verified.
[ ] State limitations.
[ ] Recommend human review where required.
```

AI agents supporting audit MUST NOT:

```text id="at4u22"
[ ] Alter evidence to look compliant.
[ ] Hide failed checks.
[ ] Reclassify risk without rationale.
[ ] Convert assumptions into facts.
[ ] Suppress findings.
[ ] Claim certification.
[ ] Claim audit acceptance.
[ ] Replace accountable human decision-making.
```

---

# 31. Appendix Completion Note

This document completes the Appendix set:

```text id="boe70e"
Appendix/Glossary.md
Appendix/Reference-Standards.md
Appendix/Prompt-Standard.md
Appendix/Audit-Guide.md
```

The Appendix provides:

- standard terminology
- reference standard mapping
- prompt quality rules
- audit review method
- evidence quality criteria
- control testing model
- reporting templates
- improvement guidance

---

# 32. Relationship to Other EAIES Documents

This audit guide supports all EAIES volumes:

```text id="rl3dg6"
Volume-I-Governance/
Volume-II-Agent-Operating-System/
Volume-III-Engineering/
Volume-IV-Security-Risk-Compliance/
Volume-V-Operations/
Volume-VI-Templates-Checklists-Playbooks/
Volume-VII-Multi-Agent/
Appendix/
```

It directly supports:

```text id="n6a60x"
Volume-I-Governance/03-Engineering-Gates.md
Volume-I-Governance/04-Risk-Based-Governance.md
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
Volume-IV-Security-Risk-Compliance/04-Compliance-Mapping.md
Volume-VI-Templates-Checklists-Playbooks/01-Final-Report-Template.md
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
Volume-VII-Multi-Agent/04-Verification-Agent.md
Appendix/Prompt-Standard.md
```

It follows:

```text id="dmedj4"
Appendix/Glossary.md
Appendix/Reference-Standards.md
Appendix/Prompt-Standard.md
```

It is followed by:

```text id="sk4z9y"
CHANGELOG.md
LICENSE.md
```

---

# 33. Summary

The EAIES Audit Guide defines how to review AI-assisted engineering work for governance, safety, evidence, security, operations, and accountability.

The essential rules are:

```text id="5zzgbc"
Audit evidence, not confidence.
Trace claims to artifacts.
Classify risk.
Review verification evidence.
Review security and operations evidence.
Check human approvals.
Identify unsupported claims.
Disclose gaps.
Protect secrets.
Track remediation.
```

EAIES audit makes AI-assisted engineering safer by ensuring that work remains traceable, reviewable, and accountable.

The goal is not bureaucracy.

The goal is trustworthy engineering.

---

# 34. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 35. Next Document

Continue with:

```text id="3q9rhd"
CHANGELOG.md
```

This next document records version history, major changes, release notes, and evolution of EAIES v3.0.
