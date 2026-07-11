# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume VII — Multi-Agent

# Chapter 3 — Agent Handoff Protocol

---

## Document Metadata

| Field             | Value                                                                                                                                                                                                                                                                                                                     |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-MA-003                                                                                                                                                                                                                                                                                                              |
| Document Name     | Agent Handoff Protocol                                                                                                                                                                                                                                                                                                    |
| Version           | 3.0 Draft                                                                                                                                                                                                                                                                                                                 |
| Status            | Normative                                                                                                                                                                                                                                                                                                                 |
| Classification    | Enterprise AI Engineering Protocol                                                                                                                                                                                                                                                                                        |
| Owner             | Engineering Governance Board                                                                                                                                                                                                                                                                                              |
| Review Cycle      | Quarterly                                                                                                                                                                                                                                                                                                                 |
| Applies To        | AI Coding Agents, Multi-Agent Systems, Software Engineers, Security Engineers, DevOps, SRE, QA, Engineering Managers, Reviewers                                                                                                                                                                                           |
| Related Documents | EAIES-MA-README, EAIES-MA-001, EAIES-MA-002, EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-001, EAIES-AOS-002, EAIES-AOS-003, EAIES-AOS-004, EAIES-ENG-001, EAIES-ENG-002, EAIES-ENG-003, EAIES-SRC-001, EAIES-SRC-003, EAIES-OPS-001, EAIES-OPS-002, EAIES-OPS-003, EAIES-TCP-001, EAIES-TCP-002, EAIES-TCP-003 |

---

# 1. Executive Summary

This document defines the enterprise protocol for transferring work safely between AI agents, human reviewers, and engineering roles.

A handoff is the structured transfer of task context, scope, evidence, assumptions, risks, changed files, verification status, and next actions from one agent or role to another.

The central rule is:

```text id="7k3qx5"
No agent should continue work from an unclear, incomplete, unverifiable, or unsafe handoff.
```

Agent handoff is a critical control in multi-agent engineering.

A poor handoff can cause:

* duplicated work
* missed files
* unsafe assumptions
* lost verification evidence
* hidden risks
* incorrect continuation
* security leakage
* false completion claims
* production-readiness overclaims
* audit failure

A good handoff allows the next agent or human reviewer to continue safely without guessing.

---

# 2. Purpose

The purpose of this document is to standardize handoff between agents and roles in enterprise AI engineering workflows.

This protocol helps ensure that:

* task objective is preserved
* scope is preserved
* evidence is transferred
* assumptions are disclosed
* risks are not lost
* unverified items remain visible
* blockers are communicated
* security-sensitive data is protected
* next action is clear
* final synthesis is accurate
* audit trail remains complete

Agent handoff is not a casual summary.

It is an engineering control.

---

# 3. Scope

This protocol applies to handoffs between:

* Planner Agent and Implementation Agent
* Architecture Agent and Implementation Agent
* Implementation Agent and Testing Agent
* Implementation Agent and Security Agent
* Testing Agent and Verification Agent
* Security Agent and Coordinator Agent
* Operations Agent and Coordinator Agent
* Verification Agent and Coordinator Agent
* Documentation Agent and Human Reviewer
* AI Agent and Human Reviewer
* AI Agent and another AI Agent in a later session
* AI Agent and final report owner

This protocol applies to:

* code changes
* test changes
* security review
* production readiness
* deployment review
* rollback planning
* incident follow-up
* architecture decision records
* documentation updates
* multi-agent verification
* final synthesis

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword          | Meaning                                                                 |
| ---------------- | ----------------------------------------------------------------------- |
| MUST             | Mandatory requirement                                                   |
| MUST NOT         | Strict prohibition                                                      |
| SHOULD           | Strong recommendation                                                   |
| SHOULD NOT       | Strong recommendation against                                           |
| MAY              | Optional practice                                                       |
| HANDOFF          | Structured transfer of work and context                                 |
| SENDER           | Agent or human providing the handoff                                    |
| RECEIVER         | Agent or human receiving the handoff                                    |
| CONTEXT PACKAGE  | Information required to continue work safely                            |
| EVIDENCE PACKAGE | Records supporting claims made during handoff                           |
| HANDOFF GAP      | Missing information that prevents safe continuation                     |
| ACCEPTANCE       | Receiver confirms handoff is sufficient to proceed                      |
| ESCALATION       | Transfer of unresolved risk or authority issue to higher-level reviewer |

AI agents MUST distinguish between completed work, partially completed work, assumptions, blocked work, and unverified claims.

---

# 5. Definitions

## 5.1 Handoff

A handoff is the structured transfer of engineering work from one role to another.

A handoff may transfer:

* plan
* implementation
* test evidence
* security findings
* performance findings
* operations review
* final report draft
* unresolved risks
* recommended next steps

---

## 5.2 Context Package

A context package is the set of information needed to understand the task.

It usually includes:

* objective
* scope
* risk level
* relevant files
* relevant constraints
* known decisions
* known assumptions
* expected output

---

## 5.3 Evidence Package

An evidence package is the set of records supporting claims made by the sender.

Examples:

* files inspected
* files changed
* commands run
* test results
* scan results
* review findings
* logs or metrics where safe
* final report draft
* checklist results

---

## 5.4 Handoff Gap

A handoff gap is missing or unclear information that prevents safe continuation.

Examples:

```text id="xby3j2"
Changed files not listed.
Tests claimed but command not provided.
Security risk mentioned but not explained.
Assumptions not disclosed.
Risk level missing.
Rollback status unclear.
Human approval implied but not recorded.
```

---

# 6. Core Handoff Rule

All agent handoffs MUST follow this rule:

```text id="3ekhaw"
Transfer objective, scope, evidence, assumptions, risks, not verified items, blockers, and next actions explicitly.
```

The receiving agent MUST NOT proceed blindly if critical handoff information is missing.

---

# 7. Handoff Principles

## 7.1 Preserve Task Intent

The receiver must understand the original objective, not only the latest action.

Bad:

```text id="93z1md"
Continue the fix.
```

Good:

```text id="9fwa65"
Continue the authorization fix. Objective: ensure authenticated non-admin users cannot access admin report data.
```

---

## 7.2 Preserve Scope

The sender must state what was in scope and out of scope.

This prevents uncontrolled scope expansion.

---

## 7.3 Preserve Evidence

Claims must be backed by evidence.

Bad:

```text id="dsvcd6"
Tests passed.
```

Good:

```text id="scfaek"
Ran `npm test -- auth` → 16/16 passing.
```

---

## 7.4 Preserve Uncertainty

Unverified items, failed checks, assumptions, and blockers must remain visible.

Do not clean up uncertainty for presentation quality.

---

## 7.5 Preserve Risk

Risk classification and residual risks must be transferred.

A downstream agent must not treat a high-risk task as low risk because risk was omitted.

---

## 7.6 Protect Sensitive Information

Handoffs must not expose secrets or sensitive data unnecessarily.

Use references and redaction.

---

## 7.7 Make Next Action Clear

The receiving agent should know exactly what to do next.

Bad:

```text id="j0g8k7"
Please review.
```

Good:

```text id="8l1cgo"
Next action: verify that the non-admin denied test fails without the fix and passes with the fix.
```

---

# 8. Handoff Lifecycle

The standard handoff lifecycle contains ten steps.

```text id="gxeus9"
Step 1  — Prepare Handoff
Step 2  — Identify Sender and Receiver
Step 3  — State Objective and Scope
Step 4  — Transfer Work Completed
Step 5  — Transfer Evidence
Step 6  — Transfer Assumptions and Risks
Step 7  — Transfer Not Verified and Blocked Items
Step 8  — Define Next Action
Step 9  — Receiver Validates Handoff
Step 10 — Record Handoff Status
```

Workflow diagram:

```text id="y618hc"
Prepare Handoff
    ↓
Sender / Receiver
    ↓
Objective / Scope
    ↓
Work Completed
    ↓
Evidence
    ↓
Assumptions / Risks
    ↓
Not Verified / Blocked
    ↓
Next Action
    ↓
Receiver Validation
    ↓
Handoff Status
```

---

# 9. Step 1 — Prepare Handoff

## 9.1 Objective

The sending agent prepares a complete and safe transfer record.

---

## 9.2 Preparation Checklist

```text id="zze9qm"
[ ] Objective is clear.
[ ] Scope is clear.
[ ] Work completed is listed.
[ ] Files inspected are listed.
[ ] Files changed are listed.
[ ] Commands run are listed.
[ ] Results are recorded.
[ ] Assumptions are listed.
[ ] Risks are listed.
[ ] Not verified items are listed.
[ ] Blockers are listed.
[ ] Sensitive data is redacted.
[ ] Next action is stated.
```

---

# 10. Step 2 — Identify Sender and Receiver

## 10.1 Objective

Identify who is transferring work and who is receiving it.

---

## 10.2 Template

```text id="kcuad8"
Handoff Participants

From:
Role:
To:
Role:
Date:
Task:
Risk level:
```

---

## 10.3 Guidance

The handoff must make role responsibility clear.

Example:

```text id="g2g7wb"
From:
- Implementation Agent

To:
- Verification Agent

Purpose:
- Verify changed authorization code and test evidence.
```

---

# 11. Step 3 — State Objective and Scope

## 11.1 Objective

Preserve the task’s intent and boundaries.

---

## 11.2 Template

```text id="uj858i"
Objective and Scope

Original objective:
Engineering objective:
In scope:
Out of scope:
Explicit exclusions:
Success criteria:
```

---

## 11.3 Guidance

The receiver should not have to infer the purpose of the task from changed files alone.

---

# 12. Step 4 — Transfer Work Completed

## 12.1 Objective

Describe what was actually completed.

---

## 12.2 Template

```text id="ixsehd"
Work Completed

Completed:
- 

Partially completed:
- 

Not started:
- 

Changed behavior:
- 

Unchanged behavior:
- 
```

---

## 12.3 Guidance

Do not exaggerate work completion.

If work is partial, state it clearly.

---

# 13. Step 5 — Transfer Evidence

## 13.1 Objective

Transfer evidence supporting all relevant claims.

---

## 13.2 Evidence Checklist

```text id="1mc288"
[ ] Files inspected.
[ ] Files changed.
[ ] Commands run.
[ ] Test results.
[ ] Review findings.
[ ] Security findings.
[ ] Performance findings.
[ ] Operations findings.
[ ] Logs or metrics where safe.
[ ] Checklist results.
[ ] Approval records where applicable.
```

---

## 13.3 Evidence Template

```text id="qwkf5e"
Evidence Package

Files inspected:
- 

Files changed:
- 

Commands run:
- 

Results:
- 

Review findings:
- 

Evidence limitations:
- 
```

---

## 13.4 Evidence Status Values

Use these values:

| Status             | Meaning                     |
| ------------------ | --------------------------- |
| VERIFIED           | Evidence confirms the claim |
| PARTIALLY VERIFIED | Evidence is incomplete      |
| NOT VERIFIED       | Not checked                 |
| FAILED             | Check failed                |
| BLOCKED            | Could not check             |
| ASSUMED            | Assumed but not verified    |
| NOT APPLICABLE     | Not relevant, with reason   |

---

# 14. Step 6 — Transfer Assumptions and Risks

## 14.1 Objective

Ensure uncertainty and risk do not disappear during handoff.

---

## 14.2 Assumption Template

```text id="a50lj6"
Assumptions

| Assumption | Reason | Impact if Wrong | How to Verify |
|---|---|---|---|
|  |  |  |  |
```

---

## 14.3 Risk Template

```text id="u0tkra"
Risks

| Risk | Level | Impact | Mitigation | Owner |
|---|---|---|---|---|
|  |  |  |  |  |
```

---

## 14.4 Guidance

Assumptions and risks must be transferred even if they make the handoff look less complete.

Honest uncertainty is safer than hidden uncertainty.

---

# 15. Step 7 — Transfer Not Verified and Blocked Items

## 15.1 Objective

Make incomplete verification and blockers visible to the receiving agent.

---

## 15.2 Not Verified Template

```text id="uvgaym"
Not Verified

| Item | Reason | Risk | Recommended Follow-up |
|---|---|---|---|
|  |  |  |  |
```

---

## 15.3 Blocker Template

```text id="8ny2q6"
Blocked Items

| Blocker | Impact | Needed Action | Owner |
|---|---|---|---|
|  |  |  |  |
```

---

## 15.4 Guidance

A receiving agent should never discover late that a major check was not performed.

---

# 16. Step 8 — Define Next Action

## 16.1 Objective

Tell the receiving agent exactly what to do next.

---

## 16.2 Next Action Template

```text id="7cdxw5"
Recommended Next Action

Next role:
Next action:
Required evidence:
Stop conditions:
Escalation path:
```

---

## 16.3 Examples

```text id="23hvkf"
Next action:
- Verification Agent should inspect `src/routes/adminReports.ts` and confirm tests cover admin allowed and non-admin denied cases.
```

```text id="346ruu"
Next action:
- Operations Agent should review deployment strategy, observability, and rollback before production readiness is claimed.
```

---

# 17. Step 9 — Receiver Validates Handoff

## 17.1 Objective

The receiving agent confirms whether the handoff is sufficient to proceed.

---

## 17.2 Receiver Acceptance Checklist

```text id="66wv72"
[ ] Objective is understandable.
[ ] Scope is clear.
[ ] Risk level is stated.
[ ] Files inspected are listed.
[ ] Files changed are listed.
[ ] Evidence is sufficient.
[ ] Assumptions are visible.
[ ] Risks are visible.
[ ] Not verified items are visible.
[ ] Blockers are visible.
[ ] Next action is clear.
[ ] Sensitive data is handled safely.
```

---

## 17.3 Receiver Decision Values

| Decision                  | Meaning                                      |
| ------------------------- | -------------------------------------------- |
| ACCEPTED                  | Handoff is sufficient to proceed             |
| ACCEPTED WITH LIMITATIONS | Can proceed but gaps remain                  |
| NEEDS CLARIFICATION       | Missing information blocks safe continuation |
| BLOCKED                   | Cannot proceed safely                        |
| ESCALATE                  | Requires human or specialist review          |

---

## 17.4 Receiver Validation Template

```text id="m4ov5h"
Handoff Validation

Decision:
Reason:
Missing information:
Risks:
Proceeding with limitations:
Escalation required:
Receiver:
Date:
```

---

# 18. Step 10 — Record Handoff Status

## 18.1 Objective

Record final handoff status for audit and workflow continuity.

---

## 18.2 Handoff Status Template

```text id="gwab7d"
Handoff Status Record

Task:
From:
To:
Status:
Accepted by:
Date:
Limitations:
Next action:
Evidence location:
```

---

# 19. Standard Agent Handoff Template

Use this template for normal agent handoffs.

```md id="dbhtks"
# Agent Handoff

## 1. Handoff Participants

From:
Role:

To:
Role:

Task:
Risk level:
Date:

---

## 2. Objective and Scope

Original objective:
- 

Engineering objective:
- 

In scope:
- 

Out of scope:
- 

Success criteria:
- 

---

## 3. Work Completed

Completed:
- 

Partially completed:
- 

Not started:
- 

Changed behavior:
- 

Unchanged behavior:
- 

---

## 4. Files Inspected

| File | Reason | Finding |
|---|---|---|
|  |  |  |

---

## 5. Files Changed

| File | Change Type | Reason |
|---|---|---|
|  |  |  |

---

## 6. Evidence Package

| Evidence | Method / Source | Result | Status |
|---|---|---|---|
|  |  |  |  |

Commands run:
- 

Results:
- 

---

## 7. Findings

Functional findings:
- 

Security findings:
- 

Performance findings:
- 

Operations findings:
- 

Documentation findings:
- 

---

## 8. Assumptions

| Assumption | Reason | Impact if Wrong | How to Verify |
|---|---|---|---|
|  |  |  |  |

---

## 9. Risks

| Risk | Level | Impact | Mitigation | Owner |
|---|---|---|---|---|
|  |  |  |  |  |

---

## 10. Not Verified

| Item | Reason | Risk | Recommended Follow-up |
|---|---|---|---|
|  |  |  |  |

---

## 11. Blocked Items

| Blocker | Impact | Needed Action | Owner |
|---|---|---|---|
|  |  |  |  |

---

## 12. Security-Sensitive Information

Secrets included:
- No / Yes

Sensitive data included:
- No / Yes

Redaction performed:
- 

Security notes:
- 

---

## 13. Recommended Next Action

Next role:
- 

Next action:
- 

Required evidence:
- 

Stop conditions:
- 

Escalation path:
- 

---

## 14. Handoff Validation

Receiver decision:
- ACCEPTED / ACCEPTED WITH LIMITATIONS / NEEDS CLARIFICATION / BLOCKED / ESCALATE

Receiver notes:
- 
```

---

# 20. Compact Handoff Template

Use this template for low-risk work.

```md id="qi4o3x"
# Compact Agent Handoff

From:
To:
Task:
Risk level:

Objective:
- 

Work completed:
- 

Files changed:
- 

Evidence:
- 

Assumptions:
- 

Not verified:
- 

Risks:
- 

Next action:
- 
```

Compact handoffs MUST still disclose assumptions, risks, and unverified items.

---

# 21. High-Risk Handoff Requirements

For high-risk work, handoff MUST include:

```text id="g107o1"
[ ] Risk level and rationale.
[ ] Security impact.
[ ] Data impact.
[ ] Architecture impact.
[ ] Deployment impact.
[ ] Rollback or recovery impact.
[ ] Human approval requirement.
[ ] Verification evidence.
[ ] Not verified items.
[ ] Residual risk.
```

High-risk handoffs must not be summarized vaguely.

---

# 22. Critical-Risk Handoff Requirements

For critical-risk work, handoff MUST include:

```text id="txzalw"
[ ] Formal risk classification.
[ ] Formal evidence register.
[ ] Security review.
[ ] Compliance review where relevant.
[ ] Data and migration review where relevant.
[ ] Operations review.
[ ] Rollback or recovery plan.
[ ] Incident readiness.
[ ] Human approval requirement.
[ ] Audit evidence location.
```

Critical-risk handoff SHOULD be reviewed by a human owner before proceeding.

---

# 23. Security-Safe Handoff

## 23.1 Security Rule

Handoffs MUST NOT expose secrets unnecessarily.

---

## 23.2 Do Not Include

```text id="zeh0ts"
[ ] API keys.
[ ] Passwords.
[ ] Tokens.
[ ] Private keys.
[ ] Session cookies.
[ ] Authorization headers.
[ ] Raw production credentials.
[ ] Personal data beyond need.
[ ] Unredacted incident logs.
```

---

## 23.3 Use Instead

```text id="opoxll"
[ ] Secret reference name.
[ ] Redacted value.
[ ] Secure storage path.
[ ] Evidence that secret exists.
[ ] Confirmation of rotation status.
[ ] Access-controlled evidence location.
```

---

## 23.4 Safe Example

Bad:

```text id="lizpy3"
The token is sk_live_...
```

Good:

```text id="zt37dv"
Payment provider token reference `PAYMENT_PROVIDER_API_KEY` was reviewed in the approved secret store. Value was not included in handoff.
```

---

# 24. Handoff by Role Pair

## 24.1 Planner to Implementation

Must include:

```text id="g2ofz7"
[ ] Objective.
[ ] Scope.
[ ] Relevant files to inspect.
[ ] Minimal safe plan.
[ ] Risks.
[ ] Success criteria.
[ ] Verification strategy.
```

---

## 24.2 Implementation to Testing

Must include:

```text id="q5hbek"
[ ] Changed behavior.
[ ] Files changed.
[ ] Existing tests inspected.
[ ] Tests added or needed.
[ ] Edge cases.
[ ] Commands run.
[ ] Not verified items.
```

---

## 24.3 Implementation to Security

Must include:

```text id="1yg6x6"
[ ] Security-relevant files changed.
[ ] Authentication impact.
[ ] Authorization impact.
[ ] Input validation impact.
[ ] Secret impact.
[ ] Sensitive logging impact.
[ ] Residual risk.
```

---

## 24.4 Implementation to Operations

Must include:

```text id="olf7qo"
[ ] Deployment impact.
[ ] Configuration impact.
[ ] Secret impact.
[ ] Migration impact.
[ ] Observability impact.
[ ] Rollback impact.
[ ] Incident readiness concerns.
```

---

## 24.5 Testing to Verification

Must include:

```text id="nyr6ed"
[ ] Tests added.
[ ] Tests updated.
[ ] Commands run.
[ ] Test results.
[ ] Failed tests.
[ ] Tests not run.
[ ] Coverage gaps.
```

---

## 24.6 Verification to Coordinator

Must include:

```text id="avp2fz"
[ ] Claims reviewed.
[ ] Evidence reviewed.
[ ] Unsupported claims.
[ ] Failed checks.
[ ] Not verified items.
[ ] Verification decision.
[ ] Recommendation.
```

---

## 24.7 Coordinator to Human Reviewer

Must include:

```text id="0t8m0w"
[ ] Task objective.
[ ] Risk level.
[ ] Agents involved.
[ ] Evidence summary.
[ ] Conflicts.
[ ] Residual risk.
[ ] Approval required.
[ ] Decision needed.
```

---

# 25. Handoff Acceptance Rules

The receiver SHOULD reject or request clarification when:

```text id="sn41ne"
[ ] Objective is unclear.
[ ] Scope is missing.
[ ] Risk level is missing.
[ ] Changed files are not listed.
[ ] Test claims lack evidence.
[ ] Security claims lack evidence.
[ ] Production readiness is claimed without operations review.
[ ] Human approval is implied but not recorded.
[ ] Sensitive data is exposed unnecessarily.
[ ] Not verified items are omitted.
[ ] Blockers are hidden.
```

---

# 26. Handoff Stop Conditions

Agents MUST stop and escalate when:

```text id="vh5ty5"
[ ] Handoff requires destructive action without authorization.
[ ] Secret exposure is detected.
[ ] Compliance impact is unclear.
[ ] High-risk verification evidence is missing.
[ ] Production deployment approval is missing.
[ ] Handoff contains contradictory instructions.
[ ] Handoff asks receiver to ignore failed checks.
[ ] Handoff asks receiver to conceal risk.
```

---

# 27. Handoff Anti-Patterns

## 27.1 “Continue” Without Context

Bad:

```text id="wlf8h2"
Continue from here.
```

Good:

```text id="mefqp9"
Continue from implementation handoff. Objective, changed files, tests run, risks, and not verified items are included.
```

---

## 27.2 Missing Changed Files

Bad:

```text id="f0y333"
I updated the code.
```

Good:

```text id="qlln2b"
Files changed:
- `src/auth/policy.ts`
- `tests/auth.test.ts`
```

---

## 27.3 Missing Test Evidence

Bad:

```text id="fmfrxc"
Tests passed.
```

Good:

```text id="ox1fxc"
Ran `npm test -- auth` → 16/16 passing. Full test suite was not run.
```

---

## 27.4 Hidden Assumptions

Bad:

```text id="mkeszl"
No issues.
```

Good:

```text id="6p11ix"
Assumption: existing middleware runs before admin route. Needs verification by inspecting route registration.
```

---

## 27.5 Security Leakage

Bad:

```text id="tgblfm"
Paste production token into handoff.
```

Good:

```text id="0kj81u"
Reference approved secret name and redact actual value.
```

---

## 27.6 False Completion

Bad:

```text id="b9nacb"
Ready for production.
```

Good:

```text id="0ooago"
Implementation complete. Production readiness requires operations review, rollback review, and human approval.
```

---

# 28. Examples

## 28.1 Example — Planner to Implementation Handoff

```md id="i57k0a"
# Agent Handoff

## Participants

From: Planner Agent  
To: Implementation Agent  
Task: Search validation bug fix  
Risk level: Medium

## Objective and Scope

Engineering objective:
- Reject empty and oversized search terms before database access.

In scope:
- Validation logic
- Regression tests

Out of scope:
- Full search ranking rewrite
- Database indexing changes

## Recommended Plan

1. Inspect existing validation.
2. Add empty-string and max-length checks.
3. Add regression tests.
4. Run targeted search tests.

## Assumptions

| Assumption | Impact if Wrong | How to Verify |
|---|---|---|
| Search validation is centralized | Fix may miss other path | Inspect search route and validation module |

## Next Action

Implementation Agent should inspect validation and route files before editing.
```

---

## 28.2 Example — Implementation to Verification Handoff

```md id="ewhwkx"
# Agent Handoff

## Participants

From: Implementation Agent  
To: Verification Agent  
Task: Admin authorization fix  
Risk level: High

## Work Completed

Completed:
- Added server-side admin authorization check.
- Added tests for admin allowed and non-admin denied.

## Files Inspected

| File | Reason | Finding |
|---|---|---|
| `src/routes/adminReports.ts` | Endpoint logic | Login check existed, admin check missing |
| `src/auth/policy.ts` | Authorization utility | Admin role helper exists |
| `tests/auth.test.ts` | Existing auth tests | Missing admin report denied case |

## Files Changed

| File | Change Type | Reason |
|---|---|---|
| `src/routes/adminReports.ts` | Modified | Added admin authorization enforcement |
| `tests/auth.test.ts` | Test added | Added allowed and denied cases |

## Evidence Package

| Evidence | Method / Source | Result | Status |
|---|---|---|---|
| Auth tests | `npm test -- auth` | 16/16 passing | VERIFIED |

## Not Verified

| Item | Reason | Risk | Recommended Follow-up |
|---|---|---|---|
| Full test suite | Time not available | Medium | Run before merge |
| Staging validation | Not performed | Medium | Validate before production |

## Next Action

Verification Agent should inspect changed files and confirm tests match the authorization behavior.
```

---

## 28.3 Example — Verification to Coordinator Handoff

```md id="m2fkbc"
# Agent Handoff

## Participants

From: Verification Agent  
To: Coordinator Agent  
Task: Admin authorization fix  
Risk level: High

## Verification Summary

Claims reviewed:
- Admin authorization added.
- Non-admin denied test added.
- Auth tests passed.

Evidence reviewed:
- Changed route file
- Changed test file
- Reported test command

Verification status:
- PARTIALLY VERIFIED

Unsupported claims:
- Production readiness not verified.
- Full access control audit not performed.

Not verified:
- Full test suite
- Staging validation
- Production rollout

Recommendation:
- Implementation may proceed to human security review.
- Do not claim production-ready until operations and readiness review are complete.
```

---

# 29. Handoff Evidence Register

For high-risk and critical-risk workflows, maintain a handoff evidence register.

```text id="hmwl1b"
Handoff Evidence Register

Task:
Risk level:
Handoff ID:
From:
To:
Date:
Objective:
Files inspected:
Files changed:
Commands run:
Evidence:
Assumptions:
Risks:
Not verified:
Blocked items:
Receiver decision:
Escalation:
Final status:
```

---

# 30. Handoff Metrics

Organizations SHOULD track:

* handoff completion rate
* handoff acceptance rate
* handoffs requiring clarification
* blocked handoffs
* missing evidence rate
* missing changed-file rate
* missing assumption rate
* missing risk disclosure rate
* security leakage incidents
* handoff-related defects
* context loss incidents
* high-risk handoffs with full evidence
* critical-risk handoffs with human review
* final report errors caused by poor handoff

---

# 31. Audit Criteria

An auditor SHOULD be able to confirm:

* handoff sender and receiver were identified
* objective was preserved
* scope was preserved
* files inspected were listed
* files changed were listed
* evidence was transferred
* assumptions were disclosed
* risks were disclosed
* not verified items were disclosed
* blockers were disclosed
* next action was clear
* receiver accepted, rejected, or escalated handoff
* sensitive data was protected
* human approval was not fabricated
* production readiness was not overclaimed

---

# 32. Relationship to Other EAIES Documents

This document builds on:

```text id="8mrx7a"
Volume-VII-Multi-Agent/README.md
Volume-VII-Multi-Agent/01-Multi-Agent-Protocol.md
Volume-VII-Multi-Agent/02-Agent-Roles.md
```

It supports verification standards from:

```text id="63hmgf"
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
Volume-VII-Multi-Agent/04-Verification-Agent.md
```

It uses templates from:

```text id="kx9faa"
Volume-VI-Templates-Checklists-Playbooks/01-Final-Report-Template.md
Volume-VI-Templates-Checklists-Playbooks/02-Code-Review-Checklist.md
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
Volume-VI-Templates-Checklists-Playbooks/04-ADR-Template.md
```

It supports operational standards from:

```text id="y0mdd2"
Volume-V-Operations/01-Deployment-Safety.md
Volume-V-Operations/02-Observability.md
Volume-V-Operations/03-Rollback-Plan.md
Volume-V-Operations/04-Incident-Response.md
```

It supports security standards from:

```text id="45mmox"
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-IV-Security-Risk-Compliance/03-Secret-Management.md
Volume-IV-Security-Risk-Compliance/04-Compliance-Mapping.md
```

It is followed by:

```text id="o329wz"
Volume-VII-Multi-Agent/04-Verification-Agent.md
```

---

# 33. Summary

The Agent Handoff Protocol ensures that AI agents and human reviewers can continue engineering work safely without guessing.

The essential rules are:

```text id="dshif3"
Preserve objective.
Preserve scope.
Preserve evidence.
Preserve assumptions.
Preserve risks.
Preserve not verified items.
Preserve blockers.
Protect sensitive data.
Define next action.
Validate handoff before continuing.
```

A handoff is successful only when the next agent or human can proceed safely, accurately, and auditably.

Poor handoff creates hidden risk.

Good handoff preserves engineering truth.

---

# 34. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 35. Next Document

Continue with:

```text id="700ecu"
Volume-VII-Multi-Agent/04-Verification-Agent.md
```

This next document defines the responsibilities, limits, workflow, evidence requirements, and reporting standard for an independent Verification Agent.
