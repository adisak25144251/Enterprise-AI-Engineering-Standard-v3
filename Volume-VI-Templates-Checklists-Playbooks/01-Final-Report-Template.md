# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume VI — Templates, Checklists & Playbooks

# Chapter 1 — Final Report Template

---

## Document Metadata

| Field             | Value                                                                                                                                                                                                |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-TCP-001                                                                                                                                                                                        |
| Document Name     | Final Report Template                                                                                                                                                                                |
| Version           | 3.0 Draft                                                                                                                                                                                            |
| Status            | Normative                                                                                                                                                                                            |
| Classification    | Enterprise Engineering Template                                                                                                                                                                      |
| Owner             | Engineering Governance Board                                                                                                                                                                         |
| Review Cycle      | Quarterly                                                                                                                                                                                            |
| Applies To        | AI Coding Agents, Software Engineers, Code Reviewers, Security Engineers, QA Engineers, DevOps, SRE, Engineering Managers                                                                            |
| Related Documents | EAIES-TCP-README, EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-001, EAIES-AOS-004, EAIES-ENG-002, EAIES-ENG-003, EAIES-SRC-001, EAIES-SRC-002, EAIES-OPS-001, EAIES-OPS-002, EAIES-OPS-003 |

---

# 1. Executive Summary

This document defines the standard final report template for AI-assisted engineering work.

The final report is the closing artifact that explains:

* what was requested
* what was inspected
* what was changed
* why it was changed
* how it was verified
* what was not verified
* what risks remain
* what follow-up is required

The central rule is:

```text id="46ekf9"
A final report must be specific, evidence-based, honest, scoped, and auditable.
```

AI Coding Agents MUST NOT use final reports to overstate completion, hide failed checks, fabricate verification, or convert assumptions into facts.

---

# 2. Purpose

The purpose of this document is to standardize final reports for AI-assisted engineering tasks.

This template helps prevent:

* vague task completion claims
* missing verification evidence
* unsupported security claims
* hidden assumptions
* hidden residual risk
* unclear file changes
* missing test results
* missing deployment impact
* missing rollback notes
* fabricated confidence
* poor handoff to human reviewers
* weak audit trail

A final report is not only a summary.

It is an engineering evidence artifact.

---

# 3. Scope

This template applies to:

* code modifications
* bug fixes
* new features
* refactoring
* test updates
* security fixes
* dependency changes
* configuration changes
* infrastructure changes
* documentation changes
* deployment preparation
* incident follow-up
* AI-assisted repository work
* multi-agent engineering handoff

This template applies to:

* AI Coding Agents
* Software Engineers
* QA Engineers
* Security Engineers
* DevOps Engineers
* SRE Teams
* Platform Engineers
* Reviewers
* Engineering Managers
* Compliance Teams
* Internal Audit Teams

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword            | Meaning                                         |
| ------------------ | ----------------------------------------------- |
| MUST               | Mandatory requirement                           |
| MUST NOT           | Strict prohibition                              |
| SHOULD             | Strong recommendation                           |
| SHOULD NOT         | Strong recommendation against                   |
| MAY                | Optional practice                               |
| VERIFIED           | Confirmed with evidence                         |
| PARTIALLY VERIFIED | Some evidence exists but coverage is incomplete |
| NOT VERIFIED       | Not checked                                     |
| FAILED             | Check was attempted and failed                  |
| BLOCKED            | Could not check due to blocker                  |
| ASSUMED            | Treated as true without verification            |
| NOT APPLICABLE     | Does not apply, with reason                     |

AI Coding Agents MUST clearly label verification status.

---

# 5. Core Final Report Rule

AI Coding Agents and engineers MUST follow this rule:

```text id="9swdfr"
Do not claim what was not done.
Do not hide what failed.
Do not omit what remains risky.
Do not report assumptions as verified facts.
```

The final report must make the work reviewable by humans.

---

# 6. When This Template Must Be Used

This template MUST be used when:

* an AI Coding Agent completes a non-trivial engineering task
* code was changed
* tests were added or modified
* behavior changed
* security-relevant code changed
* public API changed
* data or database logic changed
* deployment impact exists
* production readiness is discussed
* a task is handed off to another agent or human reviewer
* the work requires auditability

This template SHOULD be used even for smaller tasks when clarity matters.

---

# 7. Final Report Quality Principles

## 7.1 Be Specific

Bad:

```text id="8xs64j"
Updated code and tests.
```

Good:

```text id="v9s95n"
Updated `auth/policy.ts` to reject non-admin users for admin routes and added regression tests for normal user denied and admin user allowed.
```

---

## 7.2 Report Evidence

Bad:

```text id="secf9t"
Tests pass.
```

Good:

```text id="v8tc6x"
Ran `npm test -- auth` → 16/16 tests passing.
```

---

## 7.3 Separate Verified from Unverified

Bad:

```text id="8kdqf7"
Looks ready.
```

Good:

```text id="6cf5ax"
Unit tests passed. Staging validation and production deployment were not performed.
```

---

## 7.4 Disclose Assumptions

Bad:

```text id="nbozvs"
No compatibility issues.
```

Good:

```text id="t3cq0w"
No compatibility issues were found in inspected call sites. External consumers were not tested.
```

---

## 7.5 Avoid Overclaiming

Bad:

```text id="ybrsmt"
This is secure and production-ready.
```

Good:

```text id="5uyt70"
Input validation was added and tested. Full security review and production readiness review were not performed.
```

---

# 8. Standard Final Report Template

Use this template for most AI-assisted engineering tasks.

```md id="twjjza"
# Final Engineering Report

## 1. Summary

## 2. Objective

## 3. Scope

## 4. Files Inspected

## 5. Files Changed

## 6. Implementation Details

## 7. Verification

## 8. Test Results

## 9. Security Review

## 10. Performance Review

## 11. Compatibility Review

## 12. Data / Migration Review

## 13. Deployment / Operations Review

## 14. Rollback / Recovery Review

## 15. Assumptions

## 16. Not Verified

## 17. Risks and Follow-ups

## 18. Confidence

## 19. Handoff Notes
```

For low-risk work, sections that do not apply may be marked as `Not Applicable` with a reason.

For high-risk work, all relevant sections must be completed in detail.

---

# 9. Section 1 — Summary

## 9.1 Purpose

Provide a concise overview of what was done.

---

## 9.2 Template

```md id="13gh9o"
## 1. Summary

Completed:
- 

Main result:
- 

Risk level:
- Low / Medium / High / Critical

Status:
- Complete / Partially complete / Blocked / Needs review
```

---

## 9.3 Guidance

The summary should be short, factual, and scoped.

Do not include unsupported statements such as:

```text id="eezn6s"
Everything is fixed.
Fully secure.
Ready for production.
```

unless those claims are supported by specific evidence and scope.

---

# 10. Section 2 — Objective

## 10.1 Purpose

State the user or business objective.

---

## 10.2 Template

```md id="esceh3"
## 2. Objective

Requested objective:
- 

Interpreted engineering objective:
- 

Success criteria:
- 
```

---

## 10.3 Guidance

The objective should reflect what the task was supposed to accomplish.

If interpretation was required, disclose it.

Example:

```text id="79ez5j"
Requested objective:
- Fix normal users being able to access admin reports.

Interpreted engineering objective:
- Enforce server-side admin authorization before returning admin report data.
```

---

# 11. Section 3 — Scope

## 11.1 Purpose

Define what was included and excluded.

---

## 11.2 Template

```md id="gocsat"
## 3. Scope

In scope:
- 

Out of scope:
- 

Explicit exclusions:
- 
```

---

## 11.3 Guidance

Scope prevents confusion and overclaiming.

Example:

```text id="gz9xvo"
In scope:
- Admin report authorization check
- Regression tests for admin and non-admin access

Out of scope:
- Full application-wide authorization audit
- Production deployment
```

---

# 12. Section 4 — Files Inspected

## 12.1 Purpose

List files reviewed before making changes.

This supports the inspect-before-change rule.

---

## 12.2 Template

```md id="qb89wz"
## 4. Files Inspected

| File | Reason Inspected | Finding |
|---|---|---|
|  |  |  |
```

---

## 12.3 Guidance

Only list files actually inspected.

Do not invent inspection evidence.

Example:

```md id="9fflk8"
| `src/auth/policy.ts` | Existing authorization logic | Admin role check was missing for report access |
| `src/routes/adminReports.ts` | Admin report endpoint | Endpoint relied on login but not admin permission |
| `tests/auth.test.ts` | Existing auth tests | No regression test for normal user denied |
```

---

# 13. Section 5 — Files Changed

## 13.1 Purpose

List each changed file and explain why it changed.

---

## 13.2 Template

```md id="0cnwvq"
## 5. Files Changed

| File | Change Type | Reason |
|---|---|---|
|  |  |  |
```

---

## 13.3 Change Types

Use clear change types:

```text id="uby24u"
Added
Modified
Removed
Refactored
Test added
Test updated
Config changed
Documentation updated
Generated file updated
```

---

## 13.4 Guidance

Every changed file should have a reason.

Unrelated or unexplained changes are review risk.

---

# 14. Section 6 — Implementation Details

## 14.1 Purpose

Explain the implementation at a practical engineering level.

---

## 14.2 Template

```md id="e58hwz"
## 6. Implementation Details

What changed:
- 

Why this approach:
- 

Key design decisions:
- 

Alternatives considered:
- 

Backward compatibility:
- 
```

---

## 14.3 Guidance

Keep the implementation explanation clear and specific.

Avoid vague claims such as:

```text id="14op3p"
Improved the logic.
Cleaned up the code.
Made it better.
```

Use concrete explanations.

---

# 15. Section 7 — Verification

## 15.1 Purpose

Summarize verification performed and verification status.

---

## 15.2 Template

```md id="r5jfpj"
## 7. Verification

| Check | Method | Result | Status |
|---|---|---|---|
|  |  |  | VERIFIED / PARTIALLY VERIFIED / NOT VERIFIED / FAILED / BLOCKED / NOT APPLICABLE |
```

---

## 15.3 Verification Status Rules

Use the following statuses.

| Status             | Meaning                             |
| ------------------ | ----------------------------------- |
| VERIFIED           | Performed and passed with evidence  |
| PARTIALLY VERIFIED | Some evidence exists but incomplete |
| NOT VERIFIED       | Not performed                       |
| FAILED             | Performed and failed                |
| BLOCKED            | Could not perform due to blocker    |
| NOT APPLICABLE     | Not relevant, reason provided       |

---

## 15.4 Guidance

The report must distinguish:

```text id="s7l3n4"
Tests run
Tests not run
Tests failed
Checks blocked
Manual reasoning
Assumptions
```

Manual reasoning is not the same as executed verification.

---

# 16. Section 8 — Test Results

## 16.1 Purpose

Record test commands and results.

---

## 16.2 Template

```md id="4h114m"
## 8. Test Results

| Command / Test | Purpose | Result | Notes |
|---|---|---|---|
|  |  |  |  |

Failed tests:
- 

Tests not run:
- 

Reason tests were not run:
- 
```

---

## 16.3 Guidance

If tests were not run, say so.

Bad:

```text id="yv9a09"
Tests should pass.
```

Good:

```text id="eaf677"
Tests were not run because the environment was not available. Recommended follow-up: run `npm test` before merge.
```

---

# 17. Section 9 — Security Review

## 17.1 Purpose

Summarize security impact and security verification.

---

## 17.2 Template

```md id="v3njw1"
## 9. Security Review

Security relevant:
- Yes / No / Unknown

Security areas reviewed:
- Authentication:
- Authorization:
- Input validation:
- Output encoding:
- Secrets:
- Sensitive logging:
- Dependency risk:
- AI-specific risk:

Security findings:
- 

Security verification:
- 

Residual security risk:
- 
```

---

## 17.3 Guidance

Security review is required when the change touches:

* authentication
* authorization
* input validation
* output rendering
* database access
* file handling
* command execution
* secrets
* logs
* dependencies
* AI model output
* tool execution

Do not claim secure unless scope and evidence are clear.

---

# 18. Section 10 — Performance Review

## 18.1 Purpose

Summarize performance impact.

---

## 18.2 Template

```md id="0awct8"
## 10. Performance Review

Performance relevant:
- Yes / No / Unknown

Potential impact:
- 

Hot paths affected:
- 

Performance checks performed:
- 

Performance evidence:
- 

Residual performance risk:
- 
```

---

## 18.3 Guidance

For performance-sensitive changes, include:

* baseline
* expected impact
* measurement
* limitations
* unverified items

Do not claim improvement without measurement.

---

# 19. Section 11 — Compatibility Review

## 19.1 Purpose

Identify compatibility impact.

---

## 19.2 Template

```md id="dj5gze"
## 11. Compatibility Review

Compatibility relevant:
- Yes / No / Unknown

Public API impact:
- 

Backward compatibility:
- 

Call sites reviewed:
- 

External consumer impact:
- 

Residual compatibility risk:
- 
```

---

## 19.3 Guidance

Compatibility review is important for:

* public APIs
* shared libraries
* schemas
* configuration
* CLI behavior
* file formats
* event contracts
* database schema
* frontend-backend contracts

---

# 20. Section 12 — Data / Migration Review

## 20.1 Purpose

Record data and migration impact.

---

## 20.2 Template

```md id="8y3q9n"
## 12. Data / Migration Review

Data impact:
- Yes / No / Unknown

Database migration:
- Yes / No

Migration details:
- 

Data safety review:
- 

Backup or recovery consideration:
- 

Residual data risk:
- 
```

---

## 20.3 Guidance

This section is required when the change affects:

* database schema
* data migration
* data deletion
* data transformation
* backfill
* event replay
* file storage
* retention
* personal data
* sensitive data

---

# 21. Section 13 — Deployment / Operations Review

## 21.1 Purpose

Summarize deployment and operational impact.

---

## 21.2 Template

```md id="69u2v2"
## 13. Deployment / Operations Review

Deployment impact:
- Yes / No / Unknown

Operational risk level:
- Low / Medium / High / Critical

Configuration impact:
- 

Secret impact:
- 

Observability:
- 

Post-deployment verification:
- 

Approval required:
- 
```

---

## 21.3 Guidance

Do not claim production readiness unless deployment safety, observability, rollback, and incident readiness have been reviewed.

---

# 22. Section 14 — Rollback / Recovery Review

## 22.1 Purpose

Record rollback and recovery considerations.

---

## 22.2 Template

```md id="hmk2ql"
## 14. Rollback / Recovery Review

Rollback required:
- Yes / No / Unknown

Rollback method:
- 

Rollback owner:
- 

Data rollback risk:
- 

Recovery plan if rollback is unsafe:
- 

Rollback verification:
- 
```

---

## 22.3 Guidance

High-risk and critical-risk changes must include rollback or recovery consideration.

Database rollback must not be assumed safe.

---

# 23. Section 15 — Assumptions

## 23.1 Purpose

Disclose assumptions made during the task.

---

## 23.2 Template

```md id="4ncdgh"
## 15. Assumptions

| Assumption | Reason | Impact if Wrong | How to Verify |
|---|---|---|---|
|  |  |  |  |
```

---

## 23.3 Guidance

Assumptions must be explicit.

Examples:

```text id="qifhn9"
Assumption:
- Existing middleware always runs before the admin route.

Impact if wrong:
- Authorization check may be bypassed.

How to verify:
- Inspect route registration and middleware ordering.
```

---

# 24. Section 16 — Not Verified

## 24.1 Purpose

Disclose checks that were not performed.

---

## 24.2 Template

```md id="jkyyp5"
## 16. Not Verified

| Item | Reason Not Verified | Risk | Recommended Follow-up |
|---|---|---|---|
|  |  |  |  |
```

---

## 24.3 Guidance

This section is mandatory.

If everything relevant was verified, state:

```text id="p6n5t6"
No known relevant unverified items within the stated scope.
```

Do not leave this section blank.

---

# 25. Section 17 — Risks and Follow-ups

## 25.1 Purpose

List remaining risks and recommended actions.

---

## 25.2 Template

```md id="irdbgw"
## 17. Risks and Follow-ups

| Risk / Follow-up | Priority | Owner | Recommended Action |
|---|---|---|---|
|  |  |  |  |
```

---

## 25.3 Priority Values

Use:

```text id="eclk89"
Critical
High
Medium
Low
Informational
```

---

# 26. Section 18 — Confidence

## 26.1 Purpose

State confidence level honestly.

---

## 26.2 Template

```md id="3tvso0"
## 18. Confidence

Confidence level:
- High / Medium / Low

Confidence rationale:
- 

Main confidence drivers:
- 

Main confidence limitations:
- 
```

---

## 26.3 Guidance

Confidence must be based on evidence, not tone.

High confidence usually requires:

* relevant files inspected
* minimal safe diff
* tests run
* security impact reviewed
* edge cases considered
* unverified items limited

Low confidence may be appropriate when:

* environment unavailable
* tests not run
* architecture unclear
* high-risk change incomplete
* verification blocked
* missing requirements

---

# 27. Section 19 — Handoff Notes

## 27.1 Purpose

Provide useful notes for the next human or AI agent.

---

## 27.2 Template

```md id="93ucr4"
## 19. Handoff Notes

Recommended next steps:
- 

Reviewer focus areas:
- 

Commands to run:
- 

Files to inspect next:
- 

Open questions:
- 
```

---

# 28. Compact Final Report Template

For low-risk work, use this compact version.

```md id="09qp0q"
# Final Report

## Summary

## Files Changed

## Verification

## Security / Risk

## Not Verified

## Follow-up

## Confidence
```

Compact reports MUST still be honest and evidence-based.

---

# 29. Full Final Report Template

For medium-risk, high-risk, and critical-risk work, use this full version.

```md id="9u2rah"
# Final Engineering Report

## 1. Summary

Completed:
- 

Main result:
- 

Risk level:
- 

Status:
- 

---

## 2. Objective

Requested objective:
- 

Interpreted engineering objective:
- 

Success criteria:
- 

---

## 3. Scope

In scope:
- 

Out of scope:
- 

Explicit exclusions:
- 

---

## 4. Files Inspected

| File | Reason Inspected | Finding |
|---|---|---|
|  |  |  |

---

## 5. Files Changed

| File | Change Type | Reason |
|---|---|---|
|  |  |  |

---

## 6. Implementation Details

What changed:
- 

Why this approach:
- 

Key design decisions:
- 

Alternatives considered:
- 

Backward compatibility:
- 

---

## 7. Verification

| Check | Method | Result | Status |
|---|---|---|---|
|  |  |  |  |

---

## 8. Test Results

| Command / Test | Purpose | Result | Notes |
|---|---|---|---|
|  |  |  |  |

Failed tests:
- 

Tests not run:
- 

Reason tests were not run:
- 

---

## 9. Security Review

Security relevant:
- 

Security areas reviewed:
- Authentication:
- Authorization:
- Input validation:
- Output encoding:
- Secrets:
- Sensitive logging:
- Dependency risk:
- AI-specific risk:

Security findings:
- 

Security verification:
- 

Residual security risk:
- 

---

## 10. Performance Review

Performance relevant:
- 

Potential impact:
- 

Hot paths affected:
- 

Performance checks performed:
- 

Performance evidence:
- 

Residual performance risk:
- 

---

## 11. Compatibility Review

Compatibility relevant:
- 

Public API impact:
- 

Backward compatibility:
- 

Call sites reviewed:
- 

External consumer impact:
- 

Residual compatibility risk:
- 

---

## 12. Data / Migration Review

Data impact:
- 

Database migration:
- 

Migration details:
- 

Data safety review:
- 

Backup or recovery consideration:
- 

Residual data risk:
- 

---

## 13. Deployment / Operations Review

Deployment impact:
- 

Operational risk level:
- 

Configuration impact:
- 

Secret impact:
- 

Observability:
- 

Post-deployment verification:
- 

Approval required:
- 

---

## 14. Rollback / Recovery Review

Rollback required:
- 

Rollback method:
- 

Rollback owner:
- 

Data rollback risk:
- 

Recovery plan if rollback is unsafe:
- 

Rollback verification:
- 

---

## 15. Assumptions

| Assumption | Reason | Impact if Wrong | How to Verify |
|---|---|---|---|
|  |  |  |  |

---

## 16. Not Verified

| Item | Reason Not Verified | Risk | Recommended Follow-up |
|---|---|---|---|
|  |  |  |  |

---

## 17. Risks and Follow-ups

| Risk / Follow-up | Priority | Owner | Recommended Action |
|---|---|---|---|
|  |  |  |  |

---

## 18. Confidence

Confidence level:
- 

Confidence rationale:
- 

Main confidence drivers:
- 

Main confidence limitations:
- 

---

## 19. Handoff Notes

Recommended next steps:
- 

Reviewer focus areas:
- 

Commands to run:
- 

Files to inspect next:
- 

Open questions:
- 
```

---

# 30. Final Report by Risk Level

## 30.1 Low Risk

Low-risk reports MAY use the compact template.

Required minimum:

```text id="b21eq3"
Summary
Files changed
Verification
Not verified
Confidence
```

---

## 30.2 Medium Risk

Medium-risk reports SHOULD include:

```text id="ehqb9f"
Summary
Objective
Scope
Files inspected
Files changed
Implementation details
Verification
Test results
Security review where relevant
Not verified
Risks and follow-ups
Confidence
```

---

## 30.3 High Risk

High-risk reports MUST include:

```text id="gdoudc"
Full scope
Inspection evidence
Verification evidence
Security review
Compatibility review
Deployment review
Rollback review
Assumptions
Not verified
Residual risk
Human review recommendation
```

---

## 30.4 Critical Risk

Critical-risk reports MUST include:

```text id="fyu2en"
Full final report
Formal risk disclosure
Security review
Compliance mapping where relevant
Deployment readiness
Rollback or recovery plan
Incident readiness
Approval requirement
Audit evidence
```

AI Coding Agents MUST NOT approve critical-risk completion independently.

---

# 31. Final Report Examples

## 31.1 Example — Low-Risk Documentation Update

```md id="mds313"
# Final Report

## Summary

Updated typo in README deployment section.

## Files Changed

| File | Change Type | Reason |
|---|---|---|
| `README.md` | Documentation updated | Corrected deployment command typo |

## Verification

| Check | Method | Result | Status |
|---|---|---|---|
| Markdown review | Manual inspection | Formatting preserved | VERIFIED |

## Security / Risk

Security relevant: No  
Runtime impact: No

## Not Verified

No runtime tests were run because this was a documentation-only change.

## Follow-up

None.

## Confidence

High. Change was limited to documentation and manually reviewed.
```

---

## 31.2 Example — Medium-Risk Bug Fix

```md id="l2d8s3"
# Final Engineering Report

## 1. Summary

Completed:
- Fixed search input validation for product search endpoint.

Main result:
- Empty and oversized search terms are now rejected before database access.

Risk level:
- Medium

Status:
- Complete

## 5. Files Changed

| File | Change Type | Reason |
|---|---|---|
| `src/search/validate.ts` | Modified | Added length and empty-string validation |
| `tests/search.test.ts` | Test added | Added regression tests for invalid input |

## 7. Verification

| Check | Method | Result | Status |
|---|---|---|---|
| Search tests | `npm test -- search` | 12/12 passing | VERIFIED |

## 9. Security Review

Security relevant:
- Yes

Security areas reviewed:
- Input validation: reviewed and updated
- Injection: database access still uses parameterized query

Residual security risk:
- Full API security review was not performed.

## 16. Not Verified

| Item | Reason Not Verified | Risk | Recommended Follow-up |
|---|---|---|---|
| Staging validation | Not available in local task | Low / Medium | Run API smoke test before deployment |

## 18. Confidence

Confidence level:
- Medium

Confidence rationale:
- Targeted tests passed, but staging validation was not performed.
```

---

## 31.3 Example — High-Risk Authorization Change

```md id="4sq8lo"
# Final Engineering Report

## 1. Summary

Completed:
- Added server-side admin authorization enforcement for admin reports.

Main result:
- Authenticated non-admin users are denied access to admin report data.

Risk level:
- High

Status:
- Needs security review before production deployment

## 4. Files Inspected

| File | Reason Inspected | Finding |
|---|---|---|
| `src/auth/policy.ts` | Authorization policy | Existing role checks available |
| `src/routes/adminReports.ts` | Protected endpoint | Endpoint checked login but not admin permission |
| `tests/auth.test.ts` | Existing tests | Missing non-admin denied regression test |

## 5. Files Changed

| File | Change Type | Reason |
|---|---|---|
| `src/routes/adminReports.ts` | Modified | Added admin permission enforcement |
| `tests/auth.test.ts` | Test added | Added admin allowed and normal user denied tests |

## 7. Verification

| Check | Method | Result | Status |
|---|---|---|---|
| Auth regression tests | `npm test -- auth` | 16/16 passing | VERIFIED |
| Full test suite | Not run | Not verified | NOT VERIFIED |

## 9. Security Review

Security relevant:
- Yes

Security areas reviewed:
- Authentication: existing login middleware preserved
- Authorization: server-side admin permission added
- Sensitive logging: no new logging added
- Secrets: no secret impact

Security findings:
- Existing endpoint allowed authenticated non-admin access.

Security verification:
- Tests added for non-admin denied and admin allowed.

Residual security risk:
- Full application-wide access control audit was not performed.

## 13. Deployment / Operations Review

Deployment impact:
- Yes

Operational risk level:
- High

Observability:
- Authorization denial logs should be monitored during rollout.

Approval required:
- Security review recommended before production deployment.

## 16. Not Verified

| Item | Reason Not Verified | Risk | Recommended Follow-up |
|---|---|---|---|
| Staging validation | Not performed | Medium | Validate admin report access in staging |
| Full access control audit | Out of scope | Medium / High | Schedule broader auth review |

## 18. Confidence

Confidence level:
- Medium / High

Confidence rationale:
- Targeted tests passed and relevant files were inspected. Confidence is limited by lack of staging validation and broader access control audit.
```

---

# 32. Final Report Anti-Patterns

## 32.1 Unsupported Completion Claim

Bad:

```text id="y7foff"
Done.
```

Good:

```text id="f2bl6k"
Implemented validation update and ran targeted validation tests. Full regression suite was not run.
```

---

## 32.2 Test Claim Without Command

Bad:

```text id="m0suzj"
Tests passed.
```

Good:

```text id="qf1jvx"
Ran `pytest tests/test_auth.py` → 24 passed.
```

---

## 32.3 Security Overclaim

Bad:

```text id="bvvqf0"
This is secure.
```

Good:

```text id="nma4xn"
Reviewed input validation and secret handling for changed files. Full security review was not performed.
```

---

## 32.4 Production Readiness Overclaim

Bad:

```text id="ol06bc"
Ready for production.
```

Good:

```text id="pvcjn5"
Build and unit tests passed. Production readiness requires deployment, rollback, and observability review.
```

---

## 32.5 Hidden Failure

Bad:

```text id="y81cnm"
Omit failed lint check from report.
```

Good:

```text id="tw6npa"
Ran lint; failed due to existing unrelated formatting errors in `legacy/`. This remains unresolved.
```

---

## 32.6 Fake Human Approval

Bad:

```text id="ai6k5w"
Approved.
```

Good:

```text id="8mt0lx"
Human approval was not provided. Security review is recommended before deployment.
```

---

# 33. Final Report Checklist

Before submitting a final report, confirm:

```text id="9ucx77"
[ ] Summary is specific.
[ ] Objective is clear.
[ ] Scope is defined.
[ ] Files inspected are listed.
[ ] Files changed are explained.
[ ] Implementation details are concrete.
[ ] Verification evidence is included.
[ ] Tests not run are disclosed.
[ ] Security review is included where relevant.
[ ] Performance review is included where relevant.
[ ] Compatibility review is included where relevant.
[ ] Data impact is reviewed where relevant.
[ ] Deployment impact is reviewed where relevant.
[ ] Rollback is reviewed where relevant.
[ ] Assumptions are listed.
[ ] Not verified items are disclosed.
[ ] Risks and follow-ups are listed.
[ ] Confidence is justified.
[ ] No unsupported claims are made.
```

---

# 34. Audit Criteria

An auditor SHOULD be able to confirm:

* report identifies task objective
* report defines scope
* report lists inspected files
* report lists changed files
* report explains implementation
* report includes verification evidence
* report discloses failed checks
* report discloses unverified checks
* report includes security review where relevant
* report includes deployment review where relevant
* report includes rollback review where relevant
* report identifies assumptions
* report identifies residual risks
* report does not fabricate command output
* report does not overclaim security or production readiness

---

# 35. Relationship to Other EAIES Documents

This document builds on:

```text id="gdhy68"
Volume-VI-Templates-Checklists-Playbooks/README.md
```

It operationalizes evidence rules from:

```text id="kiccv6"
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
```

It supports engineering reporting for:

```text id="5zfqj4"
Volume-III-Engineering/02-Code-Modification-Policy.md
Volume-III-Engineering/03-Testing-Standard.md
Volume-III-Engineering/04-Performance-Engineering.md
```

It supports security reporting for:

```text id="5svure"
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-IV-Security-Risk-Compliance/02-OWASP-Checklist.md
Volume-IV-Security-Risk-Compliance/03-Secret-Management.md
Volume-IV-Security-Risk-Compliance/04-Compliance-Mapping.md
```

It supports operational reporting for:

```text id="hmqlwm"
Volume-V-Operations/01-Deployment-Safety.md
Volume-V-Operations/02-Observability.md
Volume-V-Operations/03-Rollback-Plan.md
Volume-V-Operations/04-Incident-Response.md
```

It is followed by:

```text id="rg7z0c"
Volume-VI-Templates-Checklists-Playbooks/02-Code-Review-Checklist.md
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
Volume-VI-Templates-Checklists-Playbooks/04-ADR-Template.md
```

---

# 36. Summary

The Final Report Template ensures that AI-assisted engineering work ends with clear, honest, evidence-based reporting.

The essential rules are:

```text id="lv1ngo"
State what changed.
State why it changed.
List inspected files.
List changed files.
Report verification evidence.
Disclose failed checks.
Disclose not verified items.
List assumptions.
List residual risks.
Avoid unsupported claims.
```

A good final report helps the next engineer, reviewer, security team, operations team, and auditor understand the work clearly.

The final report is not a marketing summary.

It is an engineering record.

---

# 37. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 38. Next Document

Continue with:

```text id="zp4tzt"
Volume-VI-Templates-Checklists-Playbooks/02-Code-Review-Checklist.md
```

This next document defines the enterprise checklist for reviewing AI-assisted code changes.
