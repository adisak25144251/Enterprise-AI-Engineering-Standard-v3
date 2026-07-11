# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume VI — Templates, Checklists & Playbooks

---

## Document Metadata

| Field             | Value                                                                                                                                                                                                                                                                                                      |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-TCP-README                                                                                                                                                                                                                                                                                           |
| Document Name     | Templates, Checklists & Playbooks Overview                                                                                                                                                                                                                                                                 |
| Version           | 3.0 Draft                                                                                                                                                                                                                                                                                                  |
| Status            | Normative                                                                                                                                                                                                                                                                                                  |
| Classification    | Enterprise Engineering Standard                                                                                                                                                                                                                                                                            |
| Owner             | Engineering Governance Board                                                                                                                                                                                                                                                                               |
| Review Cycle      | Quarterly                                                                                                                                                                                                                                                                                                  |
| Applies To        | AI Coding Agents, Software Engineers, Security Engineers, DevOps, SRE, QA, Engineering Managers, Reviewers                                                                                                                                                                                                 |
| Related Documents | EAIES-GOV-001, EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-001, EAIES-AOS-002, EAIES-AOS-003, EAIES-AOS-004, EAIES-ENG-001, EAIES-ENG-002, EAIES-ENG-003, EAIES-ENG-004, EAIES-SRC-001, EAIES-SRC-002, EAIES-SRC-003, EAIES-SRC-004, EAIES-OPS-001, EAIES-OPS-002, EAIES-OPS-003, EAIES-OPS-004 |

---

# 1. Executive Summary

Volume VI provides reusable templates, checklists, and playbooks for applying EAIES v3.0 consistently across engineering work.

Earlier volumes define what must be done.

Volume VI provides practical instruments for doing it.

The central rule of this volume is:

```text id="hg0zvl"
Standards become enforceable only when teams use consistent templates, checklists, evidence records, and decision logs.
```

This volume includes:

* final report template
* code review checklist
* production readiness checklist
* architecture decision record template

These artifacts help AI Coding Agents and human engineers produce consistent, evidence-based, auditable outputs.

---

# 2. Purpose

The purpose of Volume VI is to convert EAIES governance, agent workflow, engineering standards, security requirements, and operational controls into reusable working documents.

This volume helps teams:

* standardize final reports
* reduce missing review items
* improve code review quality
* improve production readiness
* capture architecture decisions
* preserve evidence
* disclose assumptions and risks
* prevent unsupported claims
* improve auditability
* make AI-assisted engineering repeatable

Templates are not decorative documents.

Templates are operational controls.

---

# 3. Scope

This volume applies to:

* AI-assisted code changes
* code review
* final engineering reports
* pull request summaries
* production readiness reviews
* security-sensitive changes
* deployment preparation
* architecture decisions
* operational reviews
* incident follow-ups
* compliance evidence collection
* multi-agent handoff records

This volume applies to:

* AI Coding Agents
* Software Engineers
* Code Reviewers
* Security Engineers
* QA Engineers
* DevOps Engineers
* SRE Teams
* Platform Engineers
* Architects
* Engineering Managers
* Product Owners
* Release Managers
* Compliance Teams
* Internal Audit Teams

---

# 4. Core Philosophy

Volume VI is based on eight principles.

---

## 4.1 Evidence Must Be Easy to Record

If evidence is difficult to record, teams will skip it.

Templates make evidence capture simple, repeatable, and reviewable.

---

## 4.2 Checklists Reduce Human and AI Error

Checklists help prevent missed controls, especially during complex or high-risk work.

They are especially important for AI-assisted engineering because AI agents may produce plausible but incomplete outputs.

---

## 4.3 Reports Must Separate Facts from Assumptions

Final reports must clearly distinguish:

* verified facts
* executed checks
* failed checks
* unverified items
* assumptions
* risks
* follow-up actions

---

## 4.4 Production Readiness Requires More Than Tests

A change is not production-ready only because tests pass.

Production readiness also requires:

* deployment safety
* observability
* rollback plan
* incident readiness
* security review
* compliance review where relevant

---

## 4.5 Architecture Decisions Must Be Preserved

Important architecture decisions must be recorded so future engineers and AI agents can understand why a system is designed a certain way.

---

## 4.6 Templates Must Not Encourage False Confidence

A completed template is not automatically proof of quality.

Each section must be filled with honest, specific, evidence-based content.

---

## 4.7 Risk Determines Depth

Low-risk work may use lightweight templates.

High-risk and critical-risk work require full checklists, evidence registers, and human review.

---

## 4.8 AI Agents Must Use Templates Honestly

AI Coding Agents MUST NOT fabricate checklist completion, command output, review evidence, approvals, or production results.

If something was not checked, the agent must mark it as not checked.

---

# 5. Volume VI Document Structure

Volume VI contains the following documents.

```text id="m98sjh"
Volume-VI-Templates-Checklists-Playbooks/
│
├── README.md
├── 01-Final-Report-Template.md
├── 02-Code-Review-Checklist.md
├── 03-Production-Readiness-Checklist.md
└── 04-ADR-Template.md
```

---

# 6. Document Map

## 6.1 01-Final-Report-Template.md

Defines the standard final report format for AI-assisted engineering work.

Covers:

* summary
* files changed
* implementation details
* verification evidence
* security review
* performance review
* compatibility review
* deployment review
* assumptions
* unverified items
* risks and follow-ups
* confidence statement

This template prevents vague completion reports and unsupported claims.

---

## 6.2 02-Code-Review-Checklist.md

Defines the enterprise checklist for reviewing AI-assisted code changes.

Covers:

* correctness
* scope control
* architecture fit
* maintainability
* tests
* security
* performance
* compatibility
* error handling
* observability
* documentation
* AI-generated code risks

This checklist helps reviewers detect unsafe, incomplete, or low-quality code changes.

---

## 6.3 03-Production-Readiness-Checklist.md

Defines the checklist for determining whether a change is ready for production deployment.

Covers:

* release scope
* deployment risk
* verification evidence
* security review
* observability
* rollback
* configuration
* secrets
* migration safety
* incident readiness
* approvals
* residual risk

This checklist prevents premature production-readiness claims.

---

## 6.4 04-ADR-Template.md

Defines the Architecture Decision Record template for capturing significant technical decisions.

Covers:

* decision context
* problem statement
* options considered
* decision
* consequences
* risks
* alternatives rejected
* compliance impact
* operational impact
* review date

This template preserves architecture reasoning for future engineers and AI agents.

---

# 7. When Volume VI Must Be Used

Volume VI MUST be used when:

* AI Coding Agent completes a non-trivial engineering task
* code is modified in a production-intended repository
* a pull request is prepared
* a code review is performed
* a deployment is being prepared
* production readiness is evaluated
* a significant architecture decision is made
* security-sensitive code is changed
* compliance-relevant evidence is needed
* high-risk or critical-risk work is performed
* multi-agent handoff requires structured evidence

Volume VI SHOULD be used for all enterprise engineering tasks where repeatability and auditability matter.

---

# 8. Template Selection Guide

Use the following guide to select the correct template or checklist.

| Situation                           | Required Artifact                                 |
| ----------------------------------- | ------------------------------------------------- |
| Completing an AI-assisted code task | Final Report Template                             |
| Reviewing changed code              | Code Review Checklist                             |
| Preparing production deployment     | Production Readiness Checklist                    |
| Making architecture decision        | ADR Template                                      |
| Security-sensitive change           | Final Report + Code Review + Security section     |
| High-risk deployment                | Production Readiness Checklist + Rollback section |
| Compliance-relevant change          | Final Report + Evidence section                   |
| Multi-agent handoff                 | Final Report + relevant checklist evidence        |
| Incident follow-up decision         | ADR or Final Report as appropriate                |

---

# 9. Risk-Based Template Depth

## 9.1 Low Risk

Examples:

* documentation correction
* comment update
* typo fix
* non-runtime change

Expected artifact depth:

* concise final report
* verification statement
* no unsupported claims

---

## 9.2 Medium Risk

Examples:

* isolated bug fix
* small feature
* local validation update
* non-critical configuration update

Expected artifact depth:

* final report
* relevant test evidence
* code review checklist where review is required
* risks and unverified items disclosed

---

## 9.3 High Risk

Examples:

* authentication change
* authorization change
* public API change
* database migration
* dependency upgrade
* production configuration change

Expected artifact depth:

* full final report
* code review checklist
* security review evidence
* production readiness checklist
* rollback review
* human review recommendation

---

## 9.4 Critical Risk

Examples:

* destructive migration
* production secret exposure
* identity system migration
* data breach remediation
* payment system change
* production-wide infrastructure change

Expected artifact depth:

* full final report
* full review checklist
* production readiness checklist
* security and compliance evidence
* rollback or recovery plan
* incident readiness
* formal approval record
* audit evidence register

---

# 10. Standard Artifact Quality Requirements

All templates and checklists in this volume MUST be completed with:

* specific information
* actual evidence
* clear scope
* honest limitations
* explicit assumptions
* risk disclosure
* verification status
* owner or reviewer where required
* date or context where relevant

Templates MUST NOT be completed with vague statements such as:

```text id="wnaqqo"
Looks good.
All checked.
Should work.
Probably safe.
Production-ready.
No issues.
Compliant.
```

unless the statement is supported by specific evidence and scope.

---

# 11. Evidence Status Values

Use these standard evidence status values across Volume VI.

| Status             | Meaning                                   |
| ------------------ | ----------------------------------------- |
| VERIFIED           | Checked with evidence                     |
| PARTIALLY VERIFIED | Some checks completed; limitations remain |
| NOT VERIFIED       | Not checked                               |
| FAILED             | Check failed                              |
| BLOCKED            | Could not check due to blocker            |
| NOT APPLICABLE     | Does not apply, with reason               |
| ASSUMED            | Assumption made; not verified             |

AI Coding Agents MUST NOT convert assumptions into verified claims.

---

# 12. Standard Evidence Record Format

Use this format when recording evidence.

```text id="n6mgqo"
Evidence Record

Check:
Purpose:
Method:
Command or source:
Result:
Evidence:
Limitations:
Status:
Owner:
Date:
```

Example:

```text id="tw9fqm"
Evidence Record

Check: Unit tests
Purpose: Verify authorization policy behavior
Method: Automated test execution
Command or source: npm test -- auth
Result: 16/16 passing
Evidence: CI job #1234
Limitations: Staging validation not performed
Status: VERIFIED
Owner: Platform Security Team
Date: 2026-01-01
```

---

# 13. Standard Risk Disclosure Format

Use this format for risk reporting.

```text id="b9nbk7"
Risk Disclosure

Risk:
Risk level:
Affected area:
Impact:
Likelihood:
Mitigation:
Residual risk:
Owner:
Follow-up:
```

---

# 14. Standard Assumption Format

Use this format for assumptions.

```text id="hp7wst"
Assumption

Assumption:
Reason:
Impact if wrong:
How to verify:
Owner:
```

Assumptions are not defects when disclosed honestly.

Undisclosed assumptions are operational risk.

---

# 15. Standard “Not Verified” Format

Use this format when something could not be verified.

```text id="r5s1ph"
Not Verified

Item:
Reason:
Risk:
Recommended verification:
Owner:
```

This prevents silent gaps in evidence.

---

# 16. AI Agent Template Rules

AI Coding Agents MUST follow these rules when using Volume VI.

```text id="bnfq9f"
[ ] Do not fabricate command output.
[ ] Do not claim tests passed unless tests were run.
[ ] Do not mark checklist items complete without evidence.
[ ] Do not mark items not applicable without reason.
[ ] Do not hide failed checks.
[ ] Do not omit security impact when security is relevant.
[ ] Do not omit deployment impact when production is relevant.
[ ] Do not omit assumptions.
[ ] Do not omit residual risk.
[ ] Do not claim human approval unless approval was provided.
```

AI Coding Agents SHOULD:

```text id="e6s4sy"
[ ] Use consistent report structure.
[ ] Keep reports concise but complete.
[ ] Include file-by-file change summary.
[ ] Include verification commands and results.
[ ] Label unverified items clearly.
[ ] Recommend follow-up actions.
[ ] Identify risk level.
[ ] Preserve auditability.
```

---

# 17. Final Report Overview

A final report should answer:

```text id="i2w8kp"
What was changed?
Why was it changed?
Where was it changed?
How was it verified?
What was not verified?
What risks remain?
What follow-up is needed?
```

The final report is the primary artifact for closing an AI-assisted engineering task.

It must be truthful, specific, and evidence-based.

---

# 18. Code Review Checklist Overview

A code review checklist should help reviewers confirm:

```text id="l7q79n"
Is the change correct?
Is the scope controlled?
Does the architecture still make sense?
Are tests meaningful?
Is security preserved?
Is performance preserved?
Is compatibility preserved?
Is operational impact understood?
Is AI-generated code reviewed critically?
```

The checklist is not a replacement for engineering judgment.

It is a guardrail for consistent review.

---

# 19. Production Readiness Checklist Overview

A production readiness checklist should confirm:

```text id="fk1xfq"
Can this be deployed safely?
Can failure be detected?
Can it be rolled back or recovered?
Are secrets safe?
Are migrations safe?
Are approvals recorded?
Is residual risk acceptable?
```

Passing tests alone does not mean production-ready.

Production readiness requires operational evidence.

---

# 20. ADR Overview

An Architecture Decision Record should explain:

```text id="uivlt7"
What decision was made?
Why was it made?
What options were considered?
What trade-offs were accepted?
What consequences follow?
When should the decision be reviewed?
```

ADRs preserve decision context and prevent repeated debate.

They also help future AI agents avoid hallucinating architecture intent.

---

# 21. Template Governance

Templates in this volume are governed by EAIES governance principles.

Template changes SHOULD be reviewed when they affect:

* required evidence
* security review
* compliance review
* production readiness
* approval rules
* auditability
* risk classification
* final report requirements

Templates MUST NOT be weakened to make engineering work appear complete.

---

# 22. Checklist Governance

Checklists SHOULD be updated when:

* recurring defects appear
* audit findings identify gaps
* incidents reveal missing controls
* security standards evolve
* deployment process changes
* architecture patterns change
* AI agent failure modes are discovered

Checklist changes should improve quality, not create process noise.

---

# 23. Playbook Governance

Playbooks SHOULD be:

* clear
* executable
* risk-aware
* owner-defined
* tested where practical
* reviewed periodically
* updated after incidents
* linked to templates and checklists

A playbook that nobody can follow during pressure is not effective.

---

# 24. Common Template Anti-Patterns

## 24.1 Empty Template Completion

Bad:

```text id="xxc8pd"
All sections filled with “N/A”.
```

Good:

```text id="bmzcru"
Each non-applicable section includes a reason.
```

---

## 24.2 Verification Inflation

Bad:

```text id="ewolwc"
Verified.
```

Good:

```text id="vxhj20"
Ran `npm test -- auth` with 16/16 passing. Integration tests were not run.
```

---

## 24.3 Checklist Theater

Bad:

```text id="1d74m8"
All checklist items checked without inspection.
```

Good:

```text id="c6v8by"
Checklist items are marked PASS, FAIL, NOT VERIFIED, or NOT APPLICABLE with evidence.
```

---

## 24.4 Hidden Risk

Bad:

```text id="c1g0w5"
No risks.
```

Good:

```text id="sb61wz"
No known runtime risk based on inspected files. Staging validation was not performed.
```

---

## 24.5 Unsupported Production Readiness

Bad:

```text id="bf6fly"
Ready for production.
```

Good:

```text id="si0wqd"
Build and unit tests passed. Production readiness still requires deployment, observability, and rollback review.
```

---

## 24.6 ADR Without Alternatives

Bad:

```text id="qr1wqg"
Decision: use service X.
```

Good:

```text id="nllavm"
Decision records context, options considered, reasons, trade-offs, consequences, and review date.
```

---

# 25. Example Workflow Using Volume VI

For a medium-risk bug fix:

```text id="6eiq6u"
1. Make minimal safe code change.
2. Add or update regression test.
3. Run targeted verification.
4. Complete Final Report Template.
5. Complete relevant Code Review Checklist items.
6. Disclose unverified items.
```

For a high-risk authorization change:

```text id="xzliip"
1. Complete architecture and security review.
2. Add allowed and denied authorization tests.
3. Complete Code Review Checklist.
4. Complete Final Report Template.
5. Complete Production Readiness Checklist before deployment.
6. Record rollback and observability evidence.
7. Recommend human security approval.
```

For a major architecture decision:

```text id="1yf4pa"
1. Identify decision context.
2. Record options considered.
3. Evaluate trade-offs.
4. Document selected decision.
5. Record consequences and risks.
6. Save ADR.
7. Link ADR in final report or PR.
```

---

# 26. Metrics

Organizations SHOULD track:

* final report completion rate
* final report quality score
* checklist completion rate
* checklist evidence completeness
* production readiness checklist usage
* ADR coverage for major decisions
* missing evidence incidents
* unsupported completion claims
* unsupported production-readiness claims
* repeated checklist failures
* review defects found after merge
* audit findings caused by missing evidence
* AI-generated report correction rate
* high-risk changes without required templates

---

# 27. Audit Criteria

An auditor SHOULD be able to confirm:

* required template was used
* evidence was recorded
* checklist statuses were accurate
* not applicable items had reasons
* not verified items were disclosed
* assumptions were listed
* risks were disclosed
* approvals were recorded where required
* final report did not overclaim verification
* production readiness was not claimed without operational review
* architecture decisions were recorded where required

---

# 28. Relationship to Previous Volumes

Volume VI operationalizes Volume I governance:

```text id="n1xcn5"
Volume-I-Governance/01-Governance-Model.md
Volume-I-Governance/02-Core-Principles.md
Volume-I-Governance/03-Engineering-Gates.md
Volume-I-Governance/04-Risk-Based-Governance.md
```

Volume VI operationalizes Volume II agent workflow:

```text id="bxr9c0"
Volume-II-Agent-Operating-System/01-Agent-Workflow.md
Volume-II-Agent-Operating-System/02-Inspect-Before-Change.md
Volume-II-Agent-Operating-System/03-Minimal-Safe-Diff.md
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
```

Volume VI operationalizes Volume III engineering standards:

```text id="zq7kj3"
Volume-III-Engineering/01-Architecture-Review.md
Volume-III-Engineering/02-Code-Modification-Policy.md
Volume-III-Engineering/03-Testing-Standard.md
Volume-III-Engineering/04-Performance-Engineering.md
```

Volume VI operationalizes Volume IV security, risk, and compliance controls:

```text id="irg7ot"
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-IV-Security-Risk-Compliance/02-OWASP-Checklist.md
Volume-IV-Security-Risk-Compliance/03-Secret-Management.md
Volume-IV-Security-Risk-Compliance/04-Compliance-Mapping.md
```

Volume VI operationalizes Volume V operations standards:

```text id="e8c9li"
Volume-V-Operations/01-Deployment-Safety.md
Volume-V-Operations/02-Observability.md
Volume-V-Operations/03-Rollback-Plan.md
Volume-V-Operations/04-Incident-Response.md
```

---

# 29. Relationship to Later Volumes

Volume VI supports later multi-agent workflows in:

```text id="qvdgh4"
Volume-VII-Multi-Agent/
```

Multi-agent workflows require consistent handoff artifacts, review checklists, verification evidence, and final reports.

Volume VI also supports the Appendix:

```text id="edpn72"
Appendix/Glossary.md
Appendix/Reference-Standards.md
Appendix/Prompt-Standard.md
Appendix/Audit-Guide.md
```

The Appendix provides terminology, reference alignment, prompt standardization, and audit guidance.

---

# 30. Recommended Reading Order

Read Volume VI in this order:

```text id="qd1v1a"
README.md
    ↓
01-Final-Report-Template.md
    ↓
02-Code-Review-Checklist.md
    ↓
03-Production-Readiness-Checklist.md
    ↓
04-ADR-Template.md
```

---

# 31. Volume VI Completion Criteria

Volume VI is complete when the following documents exist and are approved:

```text id="q1tn2a"
[ ] README.md
[ ] 01-Final-Report-Template.md
[ ] 02-Code-Review-Checklist.md
[ ] 03-Production-Readiness-Checklist.md
[ ] 04-ADR-Template.md
```

Each document must include:

* purpose
* scope
* usage rules
* template or checklist
* completion guidance
* examples
* anti-patterns
* audit criteria
* relationship to other EAIES documents
* revision history

---

# 32. Summary

Volume VI provides the practical templates, checklists, and playbooks required to apply EAIES v3.0 consistently.

Its core message is:

```text id="7gkzcc"
Repeatable engineering quality requires repeatable artifacts.
```

AI Coding Agents and engineers must use these artifacts to:

* report accurately
* review consistently
* verify honestly
* prepare safely for production
* preserve architecture decisions
* disclose assumptions
* record evidence
* support auditability

Templates do not replace thinking.

Templates make good engineering thinking visible.

---

# 33. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 34. Next Document

Continue with:

```text id="yio4c6"
Volume-VI-Templates-Checklists-Playbooks/01-Final-Report-Template.md
```

This next document defines the standard final report template for AI-assisted engineering work.
