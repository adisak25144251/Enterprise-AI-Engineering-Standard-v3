# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume VI — Templates, Checklists & Playbooks

# Chapter 2 — Code Review Checklist

---

## Document Metadata

| Field             | Value                                                                                                                                                                                                                                                                           |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-TCP-002                                                                                                                                                                                                                                                                   |
| Document Name     | Code Review Checklist                                                                                                                                                                                                                                                           |
| Version           | 3.0 Draft                                                                                                                                                                                                                                                                       |
| Status            | Normative                                                                                                                                                                                                                                                                       |
| Classification    | Enterprise Engineering Checklist                                                                                                                                                                                                                                                |
| Owner             | Engineering Governance Board                                                                                                                                                                                                                                                    |
| Review Cycle      | Quarterly                                                                                                                                                                                                                                                                       |
| Applies To        | AI Coding Agents, Software Engineers, Code Reviewers, Security Engineers, QA Engineers, DevOps, SRE, Engineering Managers                                                                                                                                                       |
| Related Documents | EAIES-TCP-README, EAIES-TCP-001, EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-001, EAIES-AOS-002, EAIES-AOS-003, EAIES-AOS-004, EAIES-ENG-001, EAIES-ENG-002, EAIES-ENG-003, EAIES-ENG-004, EAIES-SRC-001, EAIES-SRC-002, EAIES-SRC-003, EAIES-OPS-001, EAIES-OPS-002 |

---

# 1. Executive Summary

This document defines the enterprise checklist for reviewing AI-assisted code changes.

Code review is a quality, safety, security, maintainability, and operational control.

The central rule is:

```text id="1x83wt"
Do not approve code because it looks plausible. Approve code only after reviewing correctness, scope, risk, tests, security, compatibility, and operational impact.
```

AI-generated code MUST be reviewed with the same rigor as human-written code, and often with additional scrutiny because AI-generated code may appear correct while hiding unsafe assumptions, missing edge cases, or unsupported behavior.

---

# 2. Purpose

The purpose of this document is to provide a structured checklist for reviewing code changes in an enterprise environment.

This checklist helps reviewers detect:

* incorrect behavior
* excessive diff scope
* architecture violations
* unsafe refactoring
* weak tests
* hidden security regressions
* performance regressions
* compatibility breaks
* missing error handling
* weak observability
* unsafe dependencies
* unsafe configuration changes
* unsupported AI-generated assumptions
* missing documentation
* missing deployment considerations

Code review must verify the change, not merely read the diff.

---

# 3. Scope

This checklist applies to:

* pull requests
* merge requests
* patch reviews
* AI-generated code reviews
* human-written code reviews
* security-sensitive code changes
* production-intended code changes
* refactors
* bug fixes
* feature additions
* tests
* configuration changes
* dependency changes
* infrastructure-as-code changes
* generated code changes
* deployment-related changes
* incident follow-up changes

This checklist applies to:

* AI Coding Agents
* Software Engineers
* Code Reviewers
* Security Engineers
* QA Engineers
* DevOps Engineers
* SRE Teams
* Platform Engineers
* Technical Leads
* Architects
* Engineering Managers

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword            | Meaning                             |
| ------------------ | ----------------------------------- |
| MUST               | Mandatory requirement               |
| MUST NOT           | Strict prohibition                  |
| SHOULD             | Strong recommendation               |
| SHOULD NOT         | Strong recommendation against       |
| MAY                | Optional practice                   |
| PASS               | Reviewed and acceptable             |
| FAIL               | Reviewed and issue found            |
| PARTIAL            | Reviewed but incomplete             |
| NOT VERIFIED       | Not checked                         |
| NOT APPLICABLE     | Does not apply, with reason         |
| BLOCKED            | Could not review due to blocker     |
| NEEDS HUMAN REVIEW | Requires accountable human judgment |

AI Coding Agents MUST NOT mark checklist items as `PASS` without evidence or review.

---

# 5. Definitions

## 5.1 Code Review

Code review is the structured examination of a code change to determine whether it is correct, safe, maintainable, testable, secure, compatible, and operationally acceptable.

---

## 5.2 Reviewer

A reviewer is a person or authorized process responsible for evaluating a code change.

AI Coding Agents may assist with review but MUST NOT replace required human approval for high-risk or critical-risk changes.

---

## 5.3 Review Evidence

Review evidence is information showing what was reviewed and what was found.

Examples:

```text id="96s80f"
Reviewed changed files.
Checked call sites.
Ran tests.
Reviewed authorization behavior.
Inspected dependency lock file.
Confirmed no secrets added.
Identified unverified staging behavior.
```

---

## 5.4 Review Finding

A review finding is an issue, risk, gap, or concern discovered during code review.

Findings should be specific, actionable, and evidence-based.

---

# 6. Core Code Review Rule

Code reviewers MUST follow this rule:

```text id="l1m4yo"
Review the actual change, the surrounding code, the tests, the risk, and the evidence before approving.
```

The reviewer MUST NOT approve based only on:

* clean formatting
* plausible AI output
* good naming
* passing one narrow test
* confidence statement
* author reputation
* incomplete final report
* absence of visible errors

---

# 7. Code Review Principles

## 7.1 Correctness First

The change must solve the intended problem without creating incorrect behavior.

---

## 7.2 Scope Control

The change should be as small as practical while still solving the problem safely.

Unrelated refactors, formatting churn, and hidden behavior changes increase review risk.

---

## 7.3 Architecture Fit

The change should belong in the correct layer and respect system boundaries.

---

## 7.4 Tests Must Match Behavior

Tests should verify meaningful behavior, including edge cases and failure cases where relevant.

---

## 7.5 Security Must Be Preserved

Security controls must not be weakened.

Authentication, authorization, validation, secrets, logging, and dependency risk require explicit review when relevant.

---

## 7.6 Performance Must Not Regress Silently

Changes to hot paths, loops, queries, network calls, rendering, or background jobs require performance review.

---

## 7.7 Compatibility Must Be Protected

Public APIs, schemas, contracts, event formats, CLI behavior, and configuration must not break unintentionally.

---

## 7.8 Operational Impact Must Be Understood

Production-impacting changes require deployment, observability, rollback, and incident readiness consideration.

---

## 7.9 AI Output Requires Critical Review

AI-generated code is not inherently safe.

Reviewers must look for:

* hallucinated APIs
* missing edge cases
* unsafe defaults
* overbroad changes
* weak tests
* unsupported assumptions
* hidden security issues

---

# 8. Code Review Workflow

The standard code review workflow contains ten steps.

```text id="x4f27v"
Step 1  — Understand Objective
Step 2  — Review Scope and Diff
Step 3  — Inspect Relevant Context
Step 4  — Review Correctness
Step 5  — Review Tests
Step 6  — Review Security
Step 7  — Review Performance
Step 8  — Review Compatibility
Step 9  — Review Operations Impact
Step 10 — Record Findings and Decision
```

Workflow diagram:

```text id="f3oc31"
Objective
    ↓
Scope / Diff
    ↓
Context
    ↓
Correctness
    ↓
Tests
    ↓
Security
    ↓
Performance
    ↓
Compatibility
    ↓
Operations
    ↓
Findings / Decision
```

---

# 9. Step 1 — Understand Objective

## 9.1 Objective

Confirm what the change is supposed to accomplish.

---

## 9.2 Checklist

```text id="3idsdn"
[ ] Requested objective is clear.
[ ] Engineering objective is clear.
[ ] Success criteria are stated.
[ ] Scope is defined.
[ ] Out-of-scope items are identified.
[ ] Final report or PR description matches the diff.
```

---

## 9.3 Review Questions

```text id="ugmznl"
What problem is this change solving?
Is the implementation aligned with the requested objective?
Does the diff include unrelated work?
Does the report overclaim what was accomplished?
```

---

# 10. Step 2 — Review Scope and Diff

## 10.1 Objective

Confirm the change is focused, reviewable, and does not include unrelated modifications.

---

## 10.2 Checklist

```text id="0mr27e"
[ ] Diff is reasonably scoped.
[ ] Changed files are explained.
[ ] No unrelated formatting churn.
[ ] No unrelated refactoring.
[ ] No unexplained generated files.
[ ] No unexplained dependency changes.
[ ] No unexplained configuration changes.
[ ] No unrelated public API changes.
[ ] Minimal safe diff principle followed.
```

---

## 10.3 Red Flags

Red flags include:

* many files changed for a small bug
* broad rewrites without need
* generated files changed without explanation
* lock file changed unexpectedly
* tests weakened or deleted
* security checks removed
* errors swallowed
* unrelated style changes mixed with logic changes

---

# 11. Step 3 — Inspect Relevant Context

## 11.1 Objective

Review the surrounding code and dependencies needed to judge the change.

---

## 11.2 Checklist

```text id="3h7fux"
[ ] Relevant files were inspected.
[ ] Call sites were checked where behavior changed.
[ ] Tests were inspected.
[ ] Configuration was inspected where relevant.
[ ] Dependency impact was inspected where relevant.
[ ] Architecture layer was checked.
[ ] Public contract was checked where relevant.
```

---

## 11.3 Review Questions

```text id="98at4x"
Is this change in the correct file or layer?
Are there call sites that may break?
Are there hidden dependencies?
Are there existing tests that should be updated?
Does the change align with existing patterns?
```

---

# 12. Step 4 — Review Correctness

## 12.1 Objective

Determine whether the code actually works as intended.

---

## 12.2 Checklist

```text id="qn5bgj"
[ ] Logic matches the requirement.
[ ] Edge cases are handled.
[ ] Error cases are handled.
[ ] Null, empty, invalid, or missing values are handled where relevant.
[ ] State transitions are valid.
[ ] Concurrency risk is reviewed where relevant.
[ ] Time, timezone, ordering, and race conditions are considered where relevant.
[ ] External dependency failures are handled where relevant.
[ ] No silent failure was introduced.
[ ] No behavior was changed unintentionally.
```

---

## 12.3 Correctness Review Questions

```text id="fgmhme"
What happens on success?
What happens on failure?
What happens with invalid input?
What happens with missing data?
What happens under retry?
What happens if dependency fails?
What happens if this runs twice?
What happens under load or concurrency?
```

---

# 13. Step 5 — Review Tests

## 13.1 Objective

Confirm that tests meaningfully verify changed behavior.

---

## 13.2 Checklist

```text id="dbtdq1"
[ ] Tests were added or updated for behavior changes.
[ ] Regression test added for bug fix where practical.
[ ] Tests include success cases.
[ ] Tests include failure cases where relevant.
[ ] Tests include edge cases where relevant.
[ ] Tests are deterministic.
[ ] Tests do not rely on fragile timing.
[ ] Tests do not weaken existing coverage.
[ ] Snapshots were not blindly updated.
[ ] Deleted tests are justified.
[ ] Test commands and results are reported.
```

---

## 13.3 Test Review Questions

```text id="wm738k"
Would the test fail without the fix?
Does the test verify behavior or implementation details only?
Are important negative cases tested?
Are authorization denied cases tested?
Are invalid input cases tested?
Are tests meaningful enough for the risk level?
```

---

# 14. Step 6 — Review Security

## 14.1 Objective

Confirm the change does not introduce or worsen security risk.

---

## 14.2 Checklist

```text id="jbt88m"
[ ] Authentication impact reviewed.
[ ] Authorization impact reviewed.
[ ] Input validation reviewed.
[ ] Output encoding reviewed.
[ ] Injection risk reviewed.
[ ] File handling reviewed where relevant.
[ ] Command execution reviewed where relevant.
[ ] Secret handling reviewed.
[ ] Sensitive logging reviewed.
[ ] Dependency security reviewed.
[ ] AI-specific security reviewed where relevant.
[ ] Security tests added where practical.
```

---

## 14.3 Security Review Questions

```text id="n9r2fw"
Does this trust user input?
Does this expose data?
Does this bypass authorization?
Does this weaken authentication?
Does this log sensitive data?
Does this introduce a new dependency?
Does this execute untrusted content?
Does this use AI output for privileged action?
```

---

## 14.4 Security Stop Conditions

Stop and escalate if:

* secret exposure is found
* authorization bypass is possible
* authentication is weakened
* production credential is involved
* data exposure risk is high
* security verification is missing for high-risk change
* compliance impact is material and unclear

---

# 15. Step 7 — Review Performance

## 15.1 Objective

Confirm the change does not introduce unacceptable performance risk.

---

## 15.2 Checklist

```text id="hzpvgl"
[ ] Hot paths reviewed.
[ ] Algorithmic complexity reviewed.
[ ] Database query impact reviewed.
[ ] N+1 query risk reviewed.
[ ] Network call placement reviewed.
[ ] Loop behavior reviewed.
[ ] Memory usage reviewed.
[ ] Caching impact reviewed.
[ ] Bundle size impact reviewed where relevant.
[ ] Background job impact reviewed where relevant.
[ ] Performance claims supported by measurement where made.
```

---

## 15.3 Performance Review Questions

```text id="8zxn7w"
Does this add work inside a loop?
Does this add database calls?
Does this add network calls?
Does this load unbounded data?
Does this increase payload size?
Does this affect startup time?
Does this affect high-traffic endpoints?
Does this affect background job throughput?
```

---

# 16. Step 8 — Review Compatibility

## 16.1 Objective

Confirm the change preserves intended compatibility.

---

## 16.2 Checklist

```text id="2iu62c"
[ ] Public API compatibility reviewed.
[ ] Backward compatibility reviewed.
[ ] Database schema compatibility reviewed.
[ ] Event contract compatibility reviewed.
[ ] Configuration compatibility reviewed.
[ ] CLI or command behavior reviewed where relevant.
[ ] File format compatibility reviewed where relevant.
[ ] Frontend-backend contract reviewed where relevant.
[ ] External consumer impact reviewed where relevant.
[ ] Versioning or migration path documented where needed.
```

---

## 16.3 Compatibility Review Questions

```text id="hk3t88"
Can old clients still work?
Can new code work with old data?
Can old code work with new data?
Will existing integrations break?
Was a contract changed intentionally?
Is versioning needed?
Is migration sequencing needed?
```

---

# 17. Step 9 — Review Operations Impact

## 17.1 Objective

Confirm that deployment and operational impact are understood.

---

## 17.2 Checklist

```text id="nxoplj"
[ ] Deployment impact reviewed.
[ ] Configuration impact reviewed.
[ ] Secret impact reviewed.
[ ] Migration impact reviewed.
[ ] Observability reviewed.
[ ] Rollback or recovery reviewed.
[ ] Post-deployment verification considered.
[ ] Incident readiness considered for high-risk changes.
[ ] Required approvals identified.
[ ] Residual operational risk disclosed.
```

---

## 17.3 Operations Review Questions

```text id="54mgaj"
Can this be deployed safely?
Can failure be detected?
Can the change be rolled back?
Are logs and metrics sufficient?
Are secrets affected?
Is a migration required?
Is a feature flag needed?
Who owns post-deployment verification?
```

---

# 18. Step 10 — Record Findings and Decision

## 18.1 Objective

Document review result clearly.

---

## 18.2 Review Decision Values

Use one of the following decisions.

| Decision                  | Meaning                                               |
| ------------------------- | ----------------------------------------------------- |
| APPROVE                   | Acceptable for merge within reviewed scope            |
| APPROVE WITH NOTES        | Acceptable with minor non-blocking notes              |
| REQUEST CHANGES           | Must be changed before approval                       |
| NEEDS SECURITY REVIEW     | Security review required                              |
| NEEDS ARCHITECTURE REVIEW | Architecture decision or review required              |
| NEEDS OPERATIONS REVIEW   | Deployment/operations review required                 |
| BLOCKED                   | Cannot proceed due to missing information or evidence |

---

## 18.3 Review Finding Template

```text id="8ah87h"
Review Finding

Finding:
Category:
Severity:
Evidence:
Impact:
Recommended change:
Blocking: Yes / No
Owner:
```

---

## 18.4 Review Decision Template

```text id="e4sfjm"
Code Review Decision

Decision:
Scope reviewed:
Evidence reviewed:
Blocking findings:
Non-blocking findings:
Required follow-up:
Approver:
Date:
```

---

# 19. Master Code Review Checklist

Use this checklist for general review.

```text id="l0vhhv"
[ ] Objective is clear.
[ ] Scope is controlled.
[ ] Diff is minimal and focused.
[ ] Relevant context was inspected.
[ ] Logic is correct.
[ ] Edge cases are handled.
[ ] Error handling is safe.
[ ] Tests are meaningful.
[ ] Test results are reported.
[ ] Security impact is reviewed.
[ ] Performance impact is reviewed.
[ ] Compatibility impact is reviewed.
[ ] Data or migration impact is reviewed.
[ ] Deployment impact is reviewed.
[ ] Observability impact is reviewed.
[ ] Rollback impact is reviewed.
[ ] Assumptions are disclosed.
[ ] Not verified items are disclosed.
[ ] Final report is accurate.
[ ] No unsupported claims are made.
```

---

# 20. AI-Generated Code Review Checklist

Use this checklist when reviewing code produced or modified by AI.

```text id="uyiyuq"
[ ] AI-generated code was inspected by a human or review agent.
[ ] No hallucinated APIs or methods.
[ ] No invented configuration names.
[ ] No invented environment variables.
[ ] No fabricated tests.
[ ] No unsupported dependency use.
[ ] No broad rewrite beyond scope.
[ ] No hidden security weakening.
[ ] No hardcoded secrets.
[ ] No fragile assumptions.
[ ] No unexplained generated files.
[ ] Existing project patterns are followed.
[ ] Error handling is explicit.
[ ] Edge cases are considered.
[ ] Verification evidence exists.
```

---

# 21. Security-Sensitive Code Review Checklist

Use this checklist when the change touches authentication, authorization, secrets, input validation, data access, file handling, command execution, or AI tool execution.

```text id="65niif"
[ ] Authentication behavior preserved or intentionally changed.
[ ] Authorization enforced server-side.
[ ] Object-level authorization reviewed.
[ ] Tenant isolation reviewed where relevant.
[ ] Input validation reviewed.
[ ] Output encoding reviewed.
[ ] SQL / NoSQL injection risk reviewed.
[ ] Command injection risk reviewed.
[ ] File path traversal risk reviewed.
[ ] Secrets are not hardcoded.
[ ] Secrets are not logged.
[ ] Sensitive data is not exposed in responses.
[ ] Sensitive data is not exposed in logs.
[ ] Dependency risk reviewed.
[ ] Security tests added where practical.
[ ] Residual security risk disclosed.
```

---

# 22. API Code Review Checklist

Use this checklist for API changes.

```text id="6fdwi8"
[ ] Request schema validated.
[ ] Response schema reviewed.
[ ] Authentication required where needed.
[ ] Authorization enforced server-side.
[ ] Object-level access checked.
[ ] Error responses safe and consistent.
[ ] Pagination or limits applied where relevant.
[ ] Rate limiting considered where relevant.
[ ] Sensitive fields excluded.
[ ] Backward compatibility reviewed.
[ ] API contract tests updated where relevant.
[ ] Observability added or reviewed.
```

---

# 23. Database Code Review Checklist

Use this checklist for database changes.

```text id="g0vg1k"
[ ] Migration is necessary.
[ ] Migration is backward compatible where possible.
[ ] Migration is reviewed for data loss.
[ ] Migration is reviewed for locks and performance.
[ ] Old code/new schema compatibility reviewed.
[ ] New code/old schema compatibility reviewed.
[ ] Backfill strategy reviewed where relevant.
[ ] Rollback or recovery plan exists.
[ ] Backup requirement considered.
[ ] Data integrity checks defined.
[ ] Query performance reviewed.
[ ] Tests or migration dry run included where practical.
```

---

# 24. Frontend Code Review Checklist

Use this checklist for frontend changes.

```text id="8w8oul"
[ ] User flow matches requirement.
[ ] State management is clear.
[ ] Loading states handled.
[ ] Error states handled.
[ ] Empty states handled.
[ ] Accessibility considered.
[ ] Responsive behavior considered.
[ ] Client-side checks are not treated as security controls.
[ ] Sensitive data not exposed unnecessarily.
[ ] API contract compatibility reviewed.
[ ] Performance impact reviewed.
[ ] Bundle size impact considered where relevant.
```

---

# 25. Backend Code Review Checklist

Use this checklist for backend changes.

```text id="wj9aku"
[ ] Business logic belongs in correct layer.
[ ] Input validation occurs at trust boundary.
[ ] Authorization occurs before privileged operation.
[ ] Database access is safe.
[ ] External dependency failures handled.
[ ] Idempotency considered where relevant.
[ ] Retry behavior safe.
[ ] Timeout behavior safe.
[ ] Concurrency risk reviewed.
[ ] Logs are structured and safe.
[ ] Metrics considered where relevant.
[ ] Tests cover success and failure behavior.
```

---

# 26. Dependency Review Checklist

Use this checklist when dependencies are added, removed, or upgraded.

```text id="mqp3u2"
[ ] Dependency change is necessary.
[ ] Package source is trusted.
[ ] Version is appropriate.
[ ] Known vulnerabilities reviewed where possible.
[ ] Transitive dependencies reviewed where practical.
[ ] Lock file change reviewed.
[ ] Breaking changes reviewed.
[ ] License risk considered where required.
[ ] Existing dependency could not reasonably solve the need.
[ ] Build and tests run where practical.
[ ] Rollback path exists.
```

---

# 27. Configuration Review Checklist

Use this checklist for configuration changes.

```text id="9agikz"
[ ] Configuration change is necessary.
[ ] Environment scope is clear.
[ ] Default value is safe.
[ ] Production value is controlled.
[ ] Secret values are not committed.
[ ] Previous value is known where rollback matters.
[ ] Validation occurs at startup where relevant.
[ ] Change is documented.
[ ] Rollback value is known.
[ ] Approval required for production changes.
```

---

# 28. Observability Review Checklist

Use this checklist when operational visibility is relevant.

```text id="5jkz1d"
[ ] Important behavior is logged.
[ ] Logs are structured where practical.
[ ] Logs do not expose secrets.
[ ] Metrics are meaningful.
[ ] Metric labels are bounded.
[ ] Traces are considered where relevant.
[ ] Alerts are actionable where relevant.
[ ] Dashboards are identified where relevant.
[ ] Health checks are meaningful.
[ ] Correlation IDs are considered.
[ ] Post-deployment verification signals are identified.
```

---

# 29. Review Checklist by Risk Level

## 29.1 Low Risk

Minimum review:

```text id="qjgb4x"
[ ] Scope confirmed.
[ ] Changed files reviewed.
[ ] No runtime impact confirmed.
[ ] No security impact confirmed.
[ ] Final report accurate.
```

---

## 29.2 Medium Risk

Minimum review:

```text id="gqd9kz"
[ ] Objective and scope reviewed.
[ ] Relevant code context inspected.
[ ] Correctness reviewed.
[ ] Tests reviewed.
[ ] Security impact reviewed where relevant.
[ ] Compatibility impact reviewed.
[ ] Verification evidence reviewed.
[ ] Not verified items disclosed.
```

---

## 29.3 High Risk

Minimum review:

```text id="7sh9gb"
[ ] Full diff reviewed.
[ ] Architecture impact reviewed.
[ ] Security impact reviewed.
[ ] Tests and verification reviewed.
[ ] Edge cases reviewed.
[ ] Compatibility reviewed.
[ ] Deployment impact reviewed.
[ ] Rollback reviewed.
[ ] Human approval required.
[ ] Residual risks recorded.
```

---

## 29.4 Critical Risk

Minimum review:

```text id="6ta4rj"
[ ] Formal architecture/security/operations review completed.
[ ] Risk owner identified.
[ ] Approval required.
[ ] Full verification evidence reviewed.
[ ] Rollback or recovery plan reviewed.
[ ] Incident readiness reviewed.
[ ] Compliance impact reviewed.
[ ] Audit evidence retained.
[ ] AI agent does not independently approve.
```

---

# 30. Code Review Report Template

Use this template to record review results.

```md id="7whxta"
# Code Review Report

## Review Summary

Decision:
- APPROVE / APPROVE WITH NOTES / REQUEST CHANGES / NEEDS REVIEW / BLOCKED

Risk level:
- Low / Medium / High / Critical

Scope reviewed:
- 

## Files Reviewed

| File | Review Focus | Finding |
|---|---|---|
|  |  |  |

## Checklist Results

| Area | Status | Evidence / Notes |
|---|---|---|
| Objective |  |  |
| Scope |  |  |
| Correctness |  |  |
| Tests |  |  |
| Security |  |  |
| Performance |  |  |
| Compatibility |  |  |
| Operations |  |  |
| Documentation |  |  |

## Findings

| Finding | Severity | Blocking | Recommended Action |
|---|---|---|---|
|  |  |  |  |

## Verification Reviewed

| Evidence | Result | Limitation |
|---|---|---|
|  |  |  |

## Not Reviewed

| Item | Reason | Risk |
|---|---|---|
|  |  |  |

## Final Decision

Decision:
- 

Rationale:
- 

Required follow-up:
- 
```

---

# 31. Code Review Anti-Patterns

## 31.1 Approval by Appearance

Bad:

```text id="2be4bh"
Looks good to me.
```

Good:

```text id="9ib4n1"
Reviewed changed files, auth tests, and authorization logic. Requested one change for missing non-admin denied test.
```

---

## 31.2 Ignoring Scope Creep

Bad:

```text id="i8zu7p"
Approve bug fix that also refactors unrelated modules.
```

Good:

```text id="5vl94n"
Request separation of unrelated refactor from bug fix.
```

---

## 31.3 Blind Snapshot Update

Bad:

```text id="ufed1u"
Accept snapshot changes without reviewing output behavior.
```

Good:

```text id="tvfi0d"
Review snapshot diff and confirm it reflects intended UI behavior.
```

---

## 31.4 Security Assumption

Bad:

```text id="03thb2"
Assume existing middleware handles authorization.
```

Good:

```text id="vd7bge"
Inspect middleware ordering and add denied-case test.
```

---

## 31.5 Ignoring Failed Checks

Bad:

```text id="b7qfzp"
Approve while CI is failing without explanation.
```

Good:

```text id="c9qjna"
Classify failure as blocking or unrelated with evidence.
```

---

## 31.6 AI Deference

Bad:

```text id="k8g5oi"
Trust AI-generated code because it is well formatted.
```

Good:

```text id="j2k6p0"
Review AI-generated code against requirements, call sites, tests, security, and project patterns.
```

---

# 32. Examples

## 32.1 Example — Request Changes for Missing Test

Finding:

```text id="9hflme"
The bug fix changes validation behavior, but no regression test covers the rejected empty input case.
```

Decision:

```text id="uo2bjx"
REQUEST CHANGES
```

Recommended action:

```text id="l3hbkz"
Add regression test verifying empty search input returns validation error before database access.
```

---

## 32.2 Example — Security Review Finding

Finding:

```text id="q4sew2"
Admin endpoint checks authentication but does not enforce admin authorization.
```

Severity:

```text id="7bbf0a"
High
```

Recommended action:

```text id="vdlwkv"
Add server-side admin permission check and tests for normal user denied and admin user allowed.
```

---

## 32.3 Example — Performance Finding

Finding:

```text id="r94sx9"
New code calls external API inside loop for every item in a list.
```

Risk:

```text id="91cvfd"
May cause latency spike, rate-limit failures, and increased cost.
```

Recommended action:

```text id="xb6dsq"
Batch requests or move external call outside loop where possible.
```

---

## 32.4 Example — Approve With Notes

Decision:

```text id="etp5nw"
APPROVE WITH NOTES
```

Rationale:

```text id="9snzlw"
Change is scoped, tests passed, and no security risk found. Recommend adding dashboard panel before high-traffic rollout, but this is not blocking for staging deployment.
```

---

# 33. Metrics

Organizations SHOULD track:

* code review completion rate
* review finding count
* blocking finding count
* post-merge defect rate
* security findings found in review
* performance findings found in review
* missing test findings
* scope creep findings
* AI-generated code defect rate
* review turnaround time
* high-risk changes without required review
* repeated review findings
* approval with failed checks
* unsupported review claims

---

# 34. Audit Criteria

An auditor SHOULD be able to confirm:

* code review was performed
* changed files were reviewed
* objective and scope were evaluated
* correctness was reviewed
* tests were reviewed
* security was reviewed where relevant
* performance was reviewed where relevant
* compatibility was reviewed where relevant
* operations impact was reviewed where relevant
* findings were recorded
* blocking issues were resolved or accepted by authority
* approval was not fabricated
* AI-generated code was not approved without review
* final decision was evidence-based

---

# 35. Relationship to Other EAIES Documents

This document builds on:

```text id="l1877w"
Volume-VI-Templates-Checklists-Playbooks/README.md
Volume-VI-Templates-Checklists-Playbooks/01-Final-Report-Template.md
```

It supports engineering standards from:

```text id="dc00vq"
Volume-III-Engineering/01-Architecture-Review.md
Volume-III-Engineering/02-Code-Modification-Policy.md
Volume-III-Engineering/03-Testing-Standard.md
Volume-III-Engineering/04-Performance-Engineering.md
```

It supports security standards from:

```text id="7bvnd9"
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-IV-Security-Risk-Compliance/02-OWASP-Checklist.md
Volume-IV-Security-Risk-Compliance/03-Secret-Management.md
```

It supports operational standards from:

```text id="brhfqf"
Volume-V-Operations/01-Deployment-Safety.md
Volume-V-Operations/02-Observability.md
Volume-V-Operations/03-Rollback-Plan.md
```

It is followed by:

```text id="eo2frm"
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
Volume-VI-Templates-Checklists-Playbooks/04-ADR-Template.md
```

---

# 36. Summary

The Code Review Checklist ensures that AI-assisted and human-written code changes are reviewed systematically.

The essential rules are:

```text id="yril8u"
Understand the objective.
Control the scope.
Inspect context.
Review correctness.
Review tests.
Review security.
Review performance.
Review compatibility.
Review operations impact.
Record findings.
Make evidence-based decisions.
```

Code review is not a formality.

It is one of the most important controls for preventing defects, regressions, security failures, operational incidents, and unsafe AI-generated code from reaching production.

---

# 37. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 38. Next Document

Continue with:

```text id="lzkqxe"
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
```

This next document defines the enterprise checklist for determining whether a change is ready for production deployment.
