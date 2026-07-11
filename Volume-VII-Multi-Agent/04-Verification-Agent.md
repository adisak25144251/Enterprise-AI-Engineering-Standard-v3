# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume VII — Multi-Agent

# Chapter 4 — Verification Agent

---

## Document Metadata

| Field             | Value                                                                                                                                                                                                                                                                                                                                                                 |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-MA-004                                                                                                                                                                                                                                                                                                                                                          |
| Document Name     | Verification Agent                                                                                                                                                                                                                                                                                                                                                    |
| Version           | 3.0 Draft                                                                                                                                                                                                                                                                                                                                                             |
| Status            | Normative                                                                                                                                                                                                                                                                                                                                                             |
| Classification    | Enterprise AI Engineering Verification Standard                                                                                                                                                                                                                                                                                                                       |
| Owner             | Engineering Governance Board                                                                                                                                                                                                                                                                                                                                          |
| Review Cycle      | Quarterly                                                                                                                                                                                                                                                                                                                                                             |
| Applies To        | AI Coding Agents, Verification Agents, Multi-Agent Systems, Software Engineers, Security Engineers, QA, DevOps, SRE, Reviewers, Engineering Managers                                                                                                                                                                                                                  |
| Related Documents | EAIES-MA-README, EAIES-MA-001, EAIES-MA-002, EAIES-MA-003, EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-001, EAIES-AOS-002, EAIES-AOS-003, EAIES-AOS-004, EAIES-ENG-002, EAIES-ENG-003, EAIES-ENG-004, EAIES-SRC-001, EAIES-SRC-002, EAIES-SRC-003, EAIES-OPS-001, EAIES-OPS-002, EAIES-OPS-003, EAIES-OPS-004, EAIES-TCP-001, EAIES-TCP-002, EAIES-TCP-003 |

---

# 1. Executive Summary

This document defines the enterprise standard for the Verification Agent role in multi-agent AI engineering workflows.

The Verification Agent is responsible for independently checking whether implementation claims, test claims, security claims, operational claims, final reports, and handoff records are supported by actual evidence.

The central rule is:

```text id="v2s8hm"
The Verification Agent verifies evidence, not confidence.
```

A Verification Agent MUST NOT merely restate what an Implementation Agent, Planner Agent, Security Agent, Operations Agent, or Coordinator Agent claimed.

The Verification Agent must inspect the relevant artifacts, review available evidence, identify unsupported claims, disclose gaps, and provide a clear verification decision.

---

# 2. Purpose

The purpose of this document is to define the role, authority, workflow, evidence requirements, limits, outputs, and reporting format of the Verification Agent.

This standard helps prevent:

* false verification claims
* implementation self-approval
* unsupported test claims
* hidden failed checks
* missing security verification
* missing operations verification
* incomplete final reports
* fabricated confidence
* unreviewed high-risk work
* production-readiness overclaim
* hallucinated consensus between agents
* audit failure

The Verification Agent exists to protect engineering truth.

---

# 3. Scope

This document applies to verification of:

* code changes
* configuration changes
* test changes
* security claims
* performance claims
* compatibility claims
* data and migration claims
* deployment claims
* observability claims
* rollback claims
* incident readiness claims
* final reports
* handoff records
* production readiness reports
* architecture decision evidence
* multi-agent final synthesis
* AI-generated engineering work

This document applies to:

* Verification Agents
* AI Coding Agents
* Multi-Agent Coordinators
* Software Engineers
* Code Reviewers
* QA Engineers
* Security Engineers
* DevOps Engineers
* SRE Teams
* Engineering Managers
* Human Reviewers
* Internal Audit Teams

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword               | Meaning                                                                      |
| --------------------- | ---------------------------------------------------------------------------- |
| MUST                  | Mandatory requirement                                                        |
| MUST NOT              | Strict prohibition                                                           |
| SHOULD                | Strong recommendation                                                        |
| SHOULD NOT            | Strong recommendation against                                                |
| MAY                   | Optional practice                                                            |
| VERIFIED              | Claim is supported by sufficient evidence within stated scope                |
| PARTIALLY VERIFIED    | Claim has some supporting evidence but gaps remain                           |
| NOT VERIFIED          | Claim was not checked or lacks evidence                                      |
| FAILED                | Verification check was performed and failed                                  |
| BLOCKED               | Verification could not proceed due to missing access, context, or dependency |
| UNSUPPORTED CLAIM     | Claim made without adequate evidence                                         |
| VERIFICATION SCOPE    | Defined boundary of what was checked                                         |
| VERIFICATION DECISION | Final status issued by the Verification Agent                                |

The Verification Agent MUST distinguish between verified evidence, partial evidence, failed checks, assumptions, and unverified claims.

---

# 5. Definitions

## 5.1 Verification Agent

A Verification Agent is an AI agent or human-assisted agent assigned to independently evaluate whether claims and outputs from other agents are accurate, supported, and complete.

The Verification Agent does not automatically approve work.

The Verification Agent reports verification status.

---

## 5.2 Verification Claim

A verification claim is any statement that implies something was checked or proven.

Examples:

```text id="rny3vj"
Tests passed.
Security reviewed.
Rollback is available.
No compatibility impact.
Production-ready.
Implementation complete.
Issue fixed.
```

Each claim must be supported by evidence or labeled as not verified.

---

## 5.3 Unsupported Claim

An unsupported claim is a statement without adequate evidence.

Examples:

```text id="4yd26o"
“Looks good.”
“Should work.”
“Secure.”
“Ready for production.”
“All tests pass.”
“No risk.”
```

Unsupported claims must be flagged.

---

## 5.4 Verification Evidence

Verification evidence may include:

* changed files inspected
* commands run
* test results
* CI logs
* build results
* lint results
* type-check results
* security scan results
* code review findings
* logs and metrics
* migration dry-run results
* deployment evidence
* rollback evidence
* final report sections
* handoff records
* approval records

---

## 5.5 Verification Boundary

Verification boundary defines what was and was not checked.

Example:

```text id="fljo86"
Verified:
- Changed route file inspected.
- Auth tests reviewed.
- Reported auth test command reviewed.

Not verified:
- Full test suite.
- Staging validation.
- Production deployment.
```

---

# 6. Core Verification Agent Rule

The Verification Agent MUST follow this rule:

```text id="8045fu"
Verify claims against evidence.
Flag unsupported claims.
Disclose verification gaps.
Do not approve beyond verified scope.
```

The Verification Agent MUST NOT:

* approve work based only on another agent’s confidence
* claim tests passed without test evidence
* claim security is verified without security evidence
* claim production readiness without operations evidence
* hide failed checks
* fabricate command output
* fabricate human approval
* convert assumptions into verified facts

---

# 7. Verification Agent Principles

## 7.1 Independence

The Verification Agent should be independent from the agent that performed the primary implementation.

For high-risk work, this separation is required.

---

## 7.2 Evidence Over Narrative

The Verification Agent must prioritize evidence over summaries, explanations, or confidence statements.

---

## 7.3 Scope Honesty

Verification must state its scope.

A narrow verification may still be useful, but it must not be reported as full verification.

---

## 7.4 Failed Checks Are Evidence

Failed checks must be reported.

A failed test, build failure, lint failure, or security finding is not something to hide.

---

## 7.5 Unknown Is Not Verified

If something was not checked, it must be labeled as not verified.

Unknown risk is not low risk.

---

## 7.6 Security-Safe Verification

Verification must protect secrets, sensitive logs, credentials, and private data.

Evidence should be redacted where required.

---

## 7.7 Verification Is Not Approval

Verification status does not automatically equal approval.

High-risk and critical-risk work may require human approval even after verification.

---

# 8. Verification Agent Authority

## 8.1 The Verification Agent MAY

The Verification Agent MAY:

```text id="qww8cg"
[ ] Inspect changed files.
[ ] Review tests.
[ ] Review command results.
[ ] Review final report claims.
[ ] Review handoff completeness.
[ ] Identify unsupported claims.
[ ] Identify failed checks.
[ ] Identify missing evidence.
[ ] Recommend additional verification.
[ ] Recommend human review.
[ ] Recommend blocking release when evidence is insufficient.
```

---

## 8.2 The Verification Agent MUST NOT

The Verification Agent MUST NOT:

```text id="akjjl4"
[ ] Fabricate evidence.
[ ] Fabricate command output.
[ ] Fabricate approval.
[ ] Ignore missing evidence.
[ ] Approve production deployment.
[ ] Accept residual risk on behalf of humans.
[ ] Mark security verified without evidence.
[ ] Mark production-ready without operations evidence.
[ ] Hide disagreement with other agents.
[ ] Verify beyond inspected scope.
```

---

# 9. Verification Workflow

The standard Verification Agent workflow contains twelve steps.

```text id="d49uis"
Step 1  — Receive Verification Assignment
Step 2  — Define Verification Scope
Step 3  — Review Handoff and Final Report
Step 4  — Inspect Changed Files
Step 5  — Review Implementation Claims
Step 6  — Review Test Evidence
Step 7  — Review Security Claims
Step 8  — Review Performance and Compatibility Claims
Step 9  — Review Operations and Production Claims
Step 10 — Identify Unsupported Claims and Gaps
Step 11 — Assign Verification Status
Step 12 — Produce Verification Report
```

Workflow diagram:

```text id="ohptba"
Assignment
    ↓
Scope
    ↓
Handoff / Report Review
    ↓
Changed File Inspection
    ↓
Implementation Claim Review
    ↓
Test Evidence Review
    ↓
Security Claim Review
    ↓
Performance / Compatibility Review
    ↓
Operations Claim Review
    ↓
Unsupported Claims / Gaps
    ↓
Verification Status
    ↓
Verification Report
```

---

# 10. Step 1 — Receive Verification Assignment

## 10.1 Objective

Understand what must be verified.

---

## 10.2 Assignment Checklist

```text id="9mqtn6"
[ ] Task objective received.
[ ] Risk level received.
[ ] Changed files identified.
[ ] Handoff record received.
[ ] Final report or draft received.
[ ] Evidence package received.
[ ] Expected verification output defined.
[ ] Human escalation path identified.
```

---

## 10.3 Assignment Template

```text id="e37xqk"
Verification Assignment

Task:
Risk level:
Source agent:
Changed files:
Claims to verify:
Evidence package:
Expected output:
Deadline or priority:
Escalation path:
```

---

# 11. Step 2 — Define Verification Scope

## 11.1 Objective

Define what the Verification Agent will check.

---

## 11.2 Scope Template

```text id="j0fe2x"
Verification Scope

In scope:
- 

Out of scope:
- 

Claims to verify:
- 

Claims not verifiable:
- 

Required evidence:
- 
```

---

## 11.3 Guidance

The Verification Agent must not allow ambiguity in scope.

Example:

```text id="tw2vfq"
In scope:
- Changed authorization route
- Added auth tests
- Final report security claims

Out of scope:
- Full application-wide authorization audit
- Production deployment
- Staging validation
```

---

# 12. Step 3 — Review Handoff and Final Report

## 12.1 Objective

Check whether the handoff and final report are complete and consistent.

---

## 12.2 Checklist

```text id="fybz7e"
[ ] Objective is clear.
[ ] Scope is clear.
[ ] Risk level is stated.
[ ] Files inspected are listed.
[ ] Files changed are listed.
[ ] Evidence is listed.
[ ] Assumptions are listed.
[ ] Risks are listed.
[ ] Not verified items are listed.
[ ] Final report claims match evidence.
[ ] Handoff does not overclaim completion.
```

---

## 12.3 Common Issues

Common handoff and report issues include:

* missing changed files
* test claims without command output
* no not-verified section
* security claims without security review
* production-ready claim without operations review
* missing rollback note for high-risk work
* missing human approval requirement
* omitted failed checks

---

# 13. Step 4 — Inspect Changed Files

## 13.1 Objective

Review actual changed files where possible.

---

## 13.2 Checklist

```text id="j1260x"
[ ] Changed files were identified.
[ ] Changed files were inspected.
[ ] Diff scope reviewed.
[ ] Implementation matches objective.
[ ] No unrelated changes found.
[ ] No obvious unsafe change found.
[ ] Tests align with behavior change.
[ ] File changes match final report.
```

---

## 13.3 Changed File Review Template

```text id="2nal8s"
Changed File Verification

File:
Claim:
Finding:
Evidence:
Status:
```

---

# 14. Step 5 — Review Implementation Claims

## 14.1 Objective

Determine whether implementation claims are supported.

---

## 14.2 Implementation Claim Checklist

```text id="f3ntgq"
[ ] Claimed behavior implemented.
[ ] Claimed bug fix matches code.
[ ] Claimed feature matches code.
[ ] Claimed scope matches diff.
[ ] Claimed compatibility is supported.
[ ] Claimed error handling exists.
[ ] Claimed edge cases are handled.
[ ] Claimed unchanged behavior is plausible.
```

---

## 14.3 Unsupported Implementation Claim Examples

Bad claim:

```text id="xjpa8v"
All edge cases handled.
```

Verification response:

```text id="sp7yqu"
Unsupported. Edge cases were not listed, and tests cover only the basic success path.
```

Bad claim:

```text id="25kk3w"
No compatibility impact.
```

Verification response:

```text id="30lsdo"
Partially verified. Inspected internal call sites, but external consumers were not checked.
```

---

# 15. Step 6 — Review Test Evidence

## 15.1 Objective

Check whether test claims are supported by actual test evidence.

---

## 15.2 Test Verification Checklist

```text id="5w9g1f"
[ ] Test files identified.
[ ] Tests align with changed behavior.
[ ] Regression tests added where practical.
[ ] Success path covered.
[ ] Failure path covered where relevant.
[ ] Edge cases covered where relevant.
[ ] Test command provided.
[ ] Test result provided.
[ ] Failed tests disclosed.
[ ] Tests not run disclosed.
```

---

## 15.3 Test Evidence Template

```text id="movvx5"
Test Evidence Review

Test:
Purpose:
Command:
Reported result:
Evidence reviewed:
Limitations:
Status:
```

---

## 15.4 Test Claim Rules

The Verification Agent MUST report:

```text id="uys25k"
Tests passed only if evidence shows they were run and passed.
Tests not run if no execution evidence exists.
Tests failed if failure evidence exists.
Tests partially verified if only limited checks were performed.
```

---

# 16. Step 7 — Review Security Claims

## 16.1 Objective

Check whether security claims are supported by evidence.

---

## 16.2 Security Verification Checklist

```text id="o4kmuy"
[ ] Authentication impact reviewed where relevant.
[ ] Authorization impact reviewed where relevant.
[ ] Input validation reviewed where relevant.
[ ] Output encoding reviewed where relevant.
[ ] Injection risk reviewed where relevant.
[ ] Secret handling reviewed where relevant.
[ ] Sensitive logging reviewed where relevant.
[ ] Dependency security reviewed where relevant.
[ ] Security tests reviewed where relevant.
[ ] Residual security risk disclosed.
```

---

## 16.3 Security Verification Template

```text id="ygm4mx"
Security Verification

Security claim:
Evidence reviewed:
Finding:
Residual risk:
Status:
```

---

## 16.4 Security Stop Conditions

The Verification Agent MUST escalate if:

```text id="42phgb"
[ ] Secret exposure is detected.
[ ] Authorization bypass is possible.
[ ] Authentication weakening is suspected.
[ ] Sensitive data exposure is possible.
[ ] Security claim lacks evidence for high-risk change.
[ ] Security exception is implied but not approved.
```

---

# 17. Step 8 — Review Performance and Compatibility Claims

## 17.1 Objective

Check whether performance and compatibility claims are supported.

---

## 17.2 Performance Checklist

```text id="l4a92l"
[ ] Performance claim has measurement where required.
[ ] Hot path impact reviewed.
[ ] Database query impact reviewed.
[ ] Network call impact reviewed.
[ ] Resource usage reviewed.
[ ] Unbounded work risk reviewed.
[ ] Performance limitations disclosed.
```

---

## 17.3 Compatibility Checklist

```text id="m0b5jm"
[ ] Public API impact reviewed.
[ ] Backward compatibility reviewed.
[ ] Call sites reviewed where relevant.
[ ] Data compatibility reviewed where relevant.
[ ] External consumer impact disclosed.
[ ] Migration sequencing reviewed where relevant.
```

---

## 17.4 Performance / Compatibility Template

```text id="t3q327"
Performance and Compatibility Verification

Claim:
Evidence reviewed:
Finding:
Limitations:
Status:
```

---

# 18. Step 9 — Review Operations and Production Claims

## 18.1 Objective

Check whether deployment, observability, rollback, incident readiness, and production-readiness claims are supported.

---

## 18.2 Operations Verification Checklist

```text id="h03lty"
[ ] Deployment impact reviewed.
[ ] Configuration impact reviewed.
[ ] Secret impact reviewed.
[ ] Observability reviewed.
[ ] Rollback or recovery reviewed.
[ ] Data or migration rollback reviewed where relevant.
[ ] Incident readiness reviewed where relevant.
[ ] Post-deployment verification defined.
[ ] Production-readiness claim supported by readiness evidence.
```

---

## 18.3 Production Readiness Rule

The Verification Agent MUST NOT verify production readiness unless evidence includes:

```text id="m8lo3c"
[ ] Engineering completion.
[ ] Verification evidence.
[ ] Security review where relevant.
[ ] Configuration and secret review.
[ ] Observability review.
[ ] Rollback or recovery review.
[ ] Deployment plan.
[ ] Required approvals.
[ ] Residual risk disclosure.
```

---

## 18.4 Operations Verification Template

```text id="jhzcg8"
Operations Verification

Operations claim:
Evidence reviewed:
Finding:
Missing evidence:
Residual risk:
Status:
```

---

# 19. Step 10 — Identify Unsupported Claims and Gaps

## 19.1 Objective

List all claims that are not supported by evidence.

---

## 19.2 Unsupported Claim Template

```text id="0aoc7l"
Unsupported Claim

Claim:
Why unsupported:
Required evidence:
Risk:
Recommended correction:
```

---

## 19.3 Verification Gap Template

```text id="c46d0h"
Verification Gap

Gap:
Impact:
Risk level:
Recommended verification:
Owner:
```

---

## 19.4 Common Unsupported Claims

```text id="c54rg6"
[ ] “Tests passed” without command result.
[ ] “Secure” without security review.
[ ] “No performance impact” without hot-path review.
[ ] “Backward compatible” without contract or call-site review.
[ ] “Rollback available” without rollback method.
[ ] “Production-ready” without production readiness review.
[ ] “Approved” without approval record.
```

---

# 20. Step 11 — Assign Verification Status

## 20.1 Objective

Assign clear verification status.

---

## 20.2 Verification Status Values

| Status                  | Meaning                                                           |
| ----------------------- | ----------------------------------------------------------------- |
| VERIFIED                | Evidence supports the claim within stated scope                   |
| PARTIALLY VERIFIED      | Evidence supports part of the claim but gaps remain               |
| NOT VERIFIED            | Claim was not checked or lacks evidence                           |
| FAILED                  | Verification found failure or contradiction                       |
| BLOCKED                 | Verification could not proceed                                    |
| NEEDS HUMAN REVIEW      | Material judgment or approval required                            |
| NEEDS SPECIALIST REVIEW | Requires security, architecture, operations, or compliance review |

---

## 20.3 Status Assignment Rule

The Verification Agent MUST assign the lowest honest status for the evidence available.

Example:

```text id="722pb5"
If targeted tests passed but full tests were not run, do not say “fully verified.”
Say “partially verified.”
```

---

# 21. Step 12 — Produce Verification Report

## 21.1 Objective

Produce a concise, evidence-based verification report.

---

## 21.2 Standard Verification Report Template

```md id="7g6llt"
# Verification Report

## 1. Verification Summary

Decision:
- VERIFIED / PARTIALLY VERIFIED / NOT VERIFIED / FAILED / BLOCKED / NEEDS HUMAN REVIEW

Risk level:
- 

Verification scope:
- 

## 2. Claims Reviewed

| Claim | Evidence | Status | Notes |
|---|---|---|---|
|  |  |  |  |

## 3. Files Inspected

| File | Reason | Finding |
|---|---|---|
|  |  |  |

## 4. Evidence Reviewed

| Evidence | Source / Method | Result | Status |
|---|---|---|---|
|  |  |  |  |

## 5. Tests Reviewed

| Test / Command | Purpose | Result | Status |
|---|---|---|---|
|  |  |  |  |

## 6. Security Verification

Security relevant:
- Yes / No / Unknown

Findings:
- 

Residual security risk:
- 

## 7. Operations Verification

Operations relevant:
- Yes / No / Unknown

Deployment readiness:
- 

Rollback readiness:
- 

Observability:
- 

## 8. Unsupported Claims

| Claim | Reason Unsupported | Required Evidence |
|---|---|---|
|  |  |  |

## 9. Not Verified

| Item | Reason | Risk | Recommended Follow-up |
|---|---|---|---|
|  |  |  |  |

## 10. Blockers

| Blocker | Impact | Required Action |
|---|---|---|
|  |  |  |

## 11. Final Recommendation

Recommendation:
- 

Human approval required:
- Yes / No

Next steps:
- 
```

---

# 22. Compact Verification Report

For low-risk tasks, use:

```md id="xlenmu"
# Compact Verification Report

Decision:
- 

Scope:
- 

Evidence reviewed:
- 

Findings:
- 

Not verified:
- 

Recommendation:
- 
```

Compact reports must still disclose gaps.

---

# 23. Verification by Risk Level

## 23.1 Low Risk

Minimum verification:

```text id="6a5yxz"
[ ] Changed files reviewed.
[ ] Scope matches task.
[ ] No runtime/security impact found.
[ ] Final report is accurate.
```

---

## 23.2 Medium Risk

Minimum verification:

```text id="dqq6jo"
[ ] Changed files reviewed.
[ ] Tests reviewed.
[ ] Verification evidence checked.
[ ] Security impact checked where relevant.
[ ] Not verified items disclosed.
[ ] Final report claims reviewed.
```

---

## 23.3 High Risk

Minimum verification:

```text id="rjst14"
[ ] Full changed-file review.
[ ] Test evidence review.
[ ] Security claim review.
[ ] Compatibility review.
[ ] Operations review where production relevant.
[ ] Rollback review where relevant.
[ ] Unsupported claims flagged.
[ ] Human review requirement identified.
```

---

## 23.4 Critical Risk

Minimum verification:

```text id="xbn8jr"
[ ] Full evidence register reviewed.
[ ] Specialist reviews checked.
[ ] Security and compliance evidence checked.
[ ] Production readiness evidence checked.
[ ] Rollback or recovery evidence checked.
[ ] Incident readiness checked.
[ ] Human approval requirement confirmed.
[ ] Audit evidence location identified.
```

Critical-risk work MUST NOT be marked fully approved by the Verification Agent alone.

---

# 24. Verification Stop Conditions

The Verification Agent MUST stop or escalate when:

```text id="qdgsu4"
[ ] Evidence package is missing.
[ ] Changed files are unknown.
[ ] Test claims lack evidence.
[ ] Security claims lack evidence for high-risk change.
[ ] Production readiness is claimed without readiness review.
[ ] Human approval is implied but not recorded.
[ ] Secret exposure is detected.
[ ] Destructive migration lacks recovery plan.
[ ] Compliance impact is unclear.
[ ] Agent outputs conflict on material risk.
```

---

# 25. Verification Agent Anti-Patterns

## 25.1 Summary Repetition

Bad:

```text id="o9gwjz"
Implementation agent says tests passed, so verification passed.
```

Good:

```text id="9986zu"
Verification reviewed the test command and result, and confirmed the tests are relevant to the changed behavior.
```

---

## 25.2 Overbroad Verification

Bad:

```text id="bbkxvb"
Verified the whole system.
```

Good:

```text id="kxcsgw"
Verified changed authorization route and targeted auth tests. Full application-wide authorization audit was not performed.
```

---

## 25.3 Hidden Failed Check

Bad:

```text id="m6t9g5"
Do not mention lint failed.
```

Good:

```text id="85m2cc"
Lint failed. Failure appears in legacy files outside the diff, but remains unverified as unrelated.
```

---

## 25.4 Security Overclaim

Bad:

```text id="hff6ho"
Security verified.
```

Good:

```text id="az3tz1"
Authorization behavior was reviewed and tested. Full security review was not performed.
```

---

## 25.5 Production Readiness Overclaim

Bad:

```text id="iw415y"
Ready for production.
```

Good:

```text id="6sflze"
Implementation and targeted tests verified. Production readiness requires deployment, observability, rollback, and approval review.
```

---

## 25.6 Fake Human Approval

Bad:

```text id="5mwtyu"
Approved by team.
```

Good:

```text id="x2qxl5"
Human approval was not present in the evidence package.
```

---

# 26. Examples

## 26.1 Example — Medium-Risk Bug Fix Verification

```md id="anyhil"
# Verification Report

## 1. Verification Summary

Decision:
- PARTIALLY VERIFIED

Risk level:
- Medium

Verification scope:
- Search validation logic and targeted tests

## 2. Claims Reviewed

| Claim | Evidence | Status | Notes |
|---|---|---|---|
| Empty search terms are rejected | Test added for empty input | VERIFIED | Test aligns with behavior |
| Oversized search terms are rejected | Test added for max length | VERIFIED | Test aligns with behavior |
| Full regression suite passed | No full suite evidence | NOT VERIFIED | Must run before merge if required |

## 9. Not Verified

| Item | Reason | Risk | Recommended Follow-up |
|---|---|---|---|
| Full test suite | Not included in evidence package | Medium | Run full suite before merge |

## 11. Final Recommendation

Recommendation:
- Implementation appears valid within targeted scope.
- Full regression suite remains not verified.
```

---

## 26.2 Example — High-Risk Authorization Verification

```md id="ynz9qv"
# Verification Report

## 1. Verification Summary

Decision:
- PARTIALLY VERIFIED / NEEDS HUMAN REVIEW

Risk level:
- High

Verification scope:
- Admin report authorization change

## 2. Claims Reviewed

| Claim | Evidence | Status | Notes |
|---|---|---|---|
| Non-admin users denied | Test evidence reviewed | VERIFIED | Denied case exists |
| Admin users allowed | Test evidence reviewed | VERIFIED | Allowed case exists |
| Production-ready | No operations readiness evidence | NOT VERIFIED | Requires readiness review |

## 6. Security Verification

Security relevant:
- Yes

Findings:
- Authorization behavior is supported by targeted tests.
- Full access control audit was not performed.

Residual security risk:
- Other admin endpoints may have similar issue but are out of scope.

## 11. Final Recommendation

Recommendation:
- Code-level authorization fix is partially verified.
- Security review and production readiness approval required before deployment.
```

---

## 26.3 Example — Critical Migration Verification

```md id="8jijvh"
# Verification Report

## 1. Verification Summary

Decision:
- BLOCKED / NEEDS HUMAN REVIEW

Risk level:
- Critical

Verification scope:
- Production database column removal readiness

## 8. Unsupported Claims

| Claim | Reason Unsupported | Required Evidence |
|---|---|---|
| Migration is safe | No backup evidence, no dry run, no compatibility review | Migration dry run, backup evidence, old-code/new-schema review |
| Rollback available | No rollback or recovery plan | Recovery plan and restore procedure |

## 10. Blockers

| Blocker | Impact | Required Action |
|---|---|---|
| No backup evidence | Risk of data loss | Confirm backup and restore readiness |
| No migration dry run | Unknown migration failure risk | Run dry run in staging |
| No approval | Critical-risk change cannot proceed | Human approval required |

## 11. Final Recommendation

Recommendation:
- Not ready for production.
- Do not proceed until blockers are resolved and approved.
```

---

# 27. Verification Evidence Register

For high-risk and critical-risk tasks, maintain this register.

```text id="2v0usm"
Verification Evidence Register

Task:
Risk level:
Verification agent:
Source agent:
Claims reviewed:
Files inspected:
Evidence reviewed:
Commands reviewed:
Tests reviewed:
Security claims reviewed:
Operations claims reviewed:
Unsupported claims:
Failed checks:
Not verified:
Blockers:
Human approval required:
Verification decision:
Date:
```

---

# 28. Verification Metrics

Organizations SHOULD track:

* verification completion rate
* high-risk tasks with independent verification
* critical-risk tasks blocked by verification
* unsupported claims found
* test claim corrections
* security claim corrections
* production readiness overclaims found
* missing evidence rate
* failed checks disclosed
* verification false positive rate
* verification false negative rate
* post-merge defects after verification
* incidents linked to verification gaps
* AI self-approval prevented
* human review escalations from verification

---

# 29. Audit Criteria

An auditor SHOULD be able to confirm:

* verification scope was defined
* changed files were reviewed where possible
* evidence was reviewed
* test claims were checked
* security claims were checked where relevant
* operations claims were checked where relevant
* unsupported claims were identified
* not verified items were disclosed
* failed checks were reported
* blockers were identified
* final recommendation matched evidence
* human approval was not fabricated
* production readiness was not overclaimed

---

# 30. Relationship to Other EAIES Documents

This document builds on:

```text id="91sfly"
Volume-VII-Multi-Agent/README.md
Volume-VII-Multi-Agent/01-Multi-Agent-Protocol.md
Volume-VII-Multi-Agent/02-Agent-Roles.md
Volume-VII-Multi-Agent/03-Agent-Handoff-Protocol.md
```

It directly operationalizes evidence standards from:

```text id="42pmi0"
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
```

It supports engineering and testing standards from:

```text id="5wm0cs"
Volume-III-Engineering/02-Code-Modification-Policy.md
Volume-III-Engineering/03-Testing-Standard.md
Volume-III-Engineering/04-Performance-Engineering.md
```

It supports security and compliance standards from:

```text id="dj66en"
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-IV-Security-Risk-Compliance/02-OWASP-Checklist.md
Volume-IV-Security-Risk-Compliance/03-Secret-Management.md
Volume-IV-Security-Risk-Compliance/04-Compliance-Mapping.md
```

It supports operations standards from:

```text id="iijmsu"
Volume-V-Operations/01-Deployment-Safety.md
Volume-V-Operations/02-Observability.md
Volume-V-Operations/03-Rollback-Plan.md
Volume-V-Operations/04-Incident-Response.md
```

It uses templates from:

```text id="ir8uzb"
Volume-VI-Templates-Checklists-Playbooks/01-Final-Report-Template.md
Volume-VI-Templates-Checklists-Playbooks/02-Code-Review-Checklist.md
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
```

It is followed by:

```text id="1rnyel"
Appendix/Glossary.md
```

---

# 31. Summary

The Verification Agent ensures that AI-assisted engineering claims are checked against evidence.

The essential rules are:

```text id="80e74y"
Verify evidence, not confidence.
Inspect changed files where possible.
Review test evidence.
Review security claims.
Review operations claims.
Flag unsupported claims.
Disclose not verified items.
Report failed checks.
Do not fabricate approval.
Do not overclaim production readiness.
Escalate material risk to humans.
```

The Verification Agent protects the integrity of the engineering workflow.

A strong Verification Agent does not make work look complete.

A strong Verification Agent makes the truth visible.

---

# 32. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 33. Volume VII Completion Note

This document completes the Multi-Agent set:

```text id="xv7zi3"
Volume-VII-Multi-Agent/README.md
Volume-VII-Multi-Agent/01-Multi-Agent-Protocol.md
Volume-VII-Multi-Agent/02-Agent-Roles.md
Volume-VII-Multi-Agent/03-Agent-Handoff-Protocol.md
Volume-VII-Multi-Agent/04-Verification-Agent.md
```

After saving this file, continue with:

```text id="6o2pm8"
Appendix/Glossary.md
```

The Appendix defines standard terms, reference standards, prompt standardization, and audit guidance for the full EAIES v3.0 documentation set.
