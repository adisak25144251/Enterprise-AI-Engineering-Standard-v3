# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume III — Enterprise Software Engineering Standards

# Chapter 3 — Testing Standard

---

## Document Metadata

| Field             | Value                                                                                                                                 |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-ENG-003                                                                                                                         |
| Document Name     | Testing Standard                                                                                                                      |
| Version           | 3.0 Draft                                                                                                                             |
| Status            | Normative                                                                                                                             |
| Classification    | Enterprise Engineering Standard                                                                                                       |
| Owner             | Engineering Governance Board                                                                                                          |
| Review Cycle      | Quarterly                                                                                                                             |
| Applies To        | AI Coding Agents, Software Engineers, QA Engineers, Technical Leads, Code Reviewers                                                   |
| Related Documents | EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-001, EAIES-AOS-002, EAIES-AOS-003, EAIES-AOS-004, EAIES-ENG-001, EAIES-ENG-002 |

---

# 1. Executive Summary

This document defines the enterprise testing standard for AI-assisted software engineering.

Testing is the primary mechanism for proving that software behavior is correct, stable, compatible, and safe to change.

AI Coding Agents and human engineers MUST treat tests as engineering evidence, not as decoration.

The central rule is:

```text id="vbl50z"
Behavior changes require verification.
Verification should be automated where practical.
Test results must be reported honestly.
```

This standard prevents unsafe practices such as:

- changing behavior without tests
- weakening tests to make builds pass
- deleting failing tests
- blindly updating snapshots
- claiming tests passed without running them
- ignoring edge cases
- relying only on AI confidence

---

# 2. Purpose

The purpose of this document is to define how tests must be designed, added, updated, executed, reviewed, and reported in AI-assisted engineering work.

This standard ensures that software changes are:

- testable
- repeatable
- evidence-based
- regression-resistant
- compatible
- auditable
- safe for production review

Testing helps prove that the system works not only for the happy path, but also for edge cases, failures, invalid input, permission boundaries, and compatibility scenarios.

---

# 3. Scope

This standard applies to:

- unit tests
- integration tests
- end-to-end tests
- regression tests
- component tests
- contract tests
- security tests
- performance tests
- snapshot tests
- smoke tests
- migration tests
- manual verification notes
- CI test execution
- test reporting

This standard applies whenever an AI Coding Agent or human engineer:

- changes runtime behavior
- fixes bugs
- adds features
- modifies validation
- changes error handling
- changes API behavior
- changes authentication
- changes authorization
- changes database logic
- changes configuration
- changes dependencies
- refactors code
- prepares a release
- verifies a production-impacting change

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword         | Meaning                                                  |
| --------------- | -------------------------------------------------------- |
| MUST            | Mandatory requirement                                    |
| MUST NOT        | Strict prohibition                                       |
| SHALL           | Enterprise-level mandatory requirement                   |
| SHALL NOT       | Enterprise-level prohibition                             |
| SHOULD          | Strong recommendation                                    |
| SHOULD NOT      | Strong recommendation against                            |
| MAY             | Optional practice                                        |
| TEST            | Repeatable check of expected behavior                    |
| REGRESSION TEST | Test proving a previously failing behavior remains fixed |
| TEST EVIDENCE   | Actual test command and result                           |
| FLAKY TEST      | Test that passes or fails inconsistently                 |
| SNAPSHOT TEST   | Test comparing output to stored reference output         |
| NOT VERIFIED    | No test or check was performed                           |

AI Coding Agents MUST distinguish between tests that were run, tests that were not run, tests that failed, and tests that were only inspected.

---

# 5. Definitions

## 5.1 Test

A test is a repeatable check that verifies specific expected behavior.

A good test has:

- clear purpose
- deterministic result
- meaningful assertion
- controlled setup
- clear failure signal
- maintainable structure

---

## 5.2 Test Evidence

Test evidence is proof that a test or verification command was actually performed.

Examples:

```text id="8a1q8o"
npm test → 42/42 tests passing
pytest tests/test_parser.py → 8/8 passing
go test ./... → PASS
cargo test → 125 passed
```

A test claim without command output is not evidence.

---

## 5.3 Regression Test

A regression test verifies that a previously failing or risky behavior does not break again.

Bug fixes SHOULD include regression tests when practical.

---

## 5.4 Test Coverage

Test coverage describes the extent to which behavior, branches, paths, and risk scenarios are checked.

Coverage percentage alone is not sufficient.

Meaningful coverage matters more than numeric coverage.

---

## 5.5 Flaky Test

A flaky test produces inconsistent results without intentional code changes.

Flaky tests reduce trust and MUST be investigated when they block reliable verification.

---

# 6. Core Testing Rule

AI Coding Agents and engineers MUST follow this rule:

```text id="j44y4z"
If behavior changes, test the changed behavior.
If a bug is fixed, add or update a regression test where practical.
If tests cannot be run, report that they were not run.
If a test fails, report the failure.
```

The agent MUST NOT:

- claim tests passed without running them
- delete tests to make builds pass
- weaken assertions without evidence
- hide failing test output
- update snapshots blindly
- treat manual reasoning as automated testing
- treat AI confidence as test evidence

---

# 7. Testing Principles

## 7.1 Tests Must Verify Behavior

Tests should verify observable behavior, not implementation details unnecessarily.

Good tests answer:

```text id="e05lq4"
Given this input and state,
when this action happens,
then this expected outcome occurs.
```

---

## 7.2 Tests Must Be Deterministic

Tests SHOULD produce the same result when run under the same conditions.

Avoid uncontrolled:

- time
- randomness
- network access
- database state
- filesystem state
- environment variables
- external APIs
- test ordering

---

## 7.3 Tests Must Be Meaningful

A test is weak if it only checks that something is truthy, not null, or does not throw without verifying expected behavior.

Prefer specific assertions.

---

## 7.4 Tests Must Match Risk

Higher-risk changes require stronger tests.

Authentication, authorization, database migration, public API, and deployment changes require more rigorous testing than local documentation changes.

---

## 7.5 Tests Must Not Hide Defects

Tests must not be weakened to make a build pass.

If expected behavior changed intentionally, update the test and explain why.

If the implementation is wrong, fix the implementation.

---

## 7.6 Tests Are Part of the Product

Tests are maintained code.

They should be readable, clear, stable, and aligned with system behavior.

---

# 8. Testing Workflow

The standard testing workflow contains ten steps.

```text id="cxzn6l"
Step 1  — Identify Behavior Change
Step 2  — Discover Existing Tests
Step 3  — Identify Test Level
Step 4  — Design Test Cases
Step 5  — Add or Update Tests
Step 6  — Run Targeted Tests
Step 7  — Run Broader Tests Where Needed
Step 8  — Investigate Failures
Step 9  — Record Unverified Items
Step 10 — Report Test Evidence
```

Workflow diagram:

```text id="fgk8kb"
Behavior Change
    ↓
Existing Tests
    ↓
Test Level
    ↓
Test Case Design
    ↓
Test Implementation
    ↓
Targeted Test Run
    ↓
Broader Test Run
    ↓
Failure Review
    ↓
Unverified Items
    ↓
Evidence Report
```

---

# 9. Step 1 — Identify Behavior Change

## 9.1 Objective

Determine whether the task changes system behavior.

---

## 9.2 Behavior Change Questions

The AI Coding Agent SHOULD ask:

```text id="yjh1kr"
Does runtime behavior change?
Does API behavior change?
Does validation behavior change?
Does error behavior change?
Does data transformation change?
Does permission behavior change?
Does UI behavior change?
Does configuration behavior change?
Does performance behavior change?
Does deployment behavior change?
```

---

## 9.3 Behavior Change Template

```text id="e721xt"
Behavior Change

Changed behavior:
Old behavior:
New behavior:
Affected users:
Affected modules:
Risk level:
Testing required:
```

---

# 10. Step 2 — Discover Existing Tests

## 10.1 Objective

Before adding or changing tests, inspect current test structure.

---

## 10.2 Test Discovery Targets

Search for:

- function names
- class names
- component names
- route names
- API endpoints
- error messages
- expected values
- feature keywords
- domain terms
- test descriptions
- fixtures
- mocks
- snapshots

---

## 10.3 Test Discovery Locations

Look in common locations:

```text id="x936p0"
tests/
test/
spec/
__tests__/
src/**/*.test.*
src/**/*.spec.*
app/**/*.test.*
cypress/
playwright/
e2e/
integration/
features/
```

---

## 10.4 Test Discovery Template

```text id="x7ww8v"
Test Discovery

Existing tests found: Yes / No
Relevant test files:
Test framework:
Test command:
Covered behavior:
Missing behavior:
Fixtures or mocks:
Unknowns:
```

---

# 11. Step 3 — Identify Test Level

## 11.1 Objective

Select the appropriate type of test for the behavior and risk.

---

## 11.2 Test Levels

| Test Level       | Purpose                                     |
| ---------------- | ------------------------------------------- |
| Unit Test        | Verify small logic in isolation             |
| Component Test   | Verify UI/component behavior                |
| Integration Test | Verify interaction between modules          |
| Contract Test    | Verify public interface compatibility       |
| End-to-End Test  | Verify full user or system flow             |
| Security Test    | Verify access, validation, and protection   |
| Performance Test | Verify latency, throughput, or resource use |
| Smoke Test       | Verify critical path still works            |
| Migration Test   | Verify schema/data migration behavior       |

---

## 11.3 Test Level Selection

| Change Type         | Recommended Test Level                      |
| ------------------- | ------------------------------------------- |
| Local pure function | Unit test                                   |
| UI behavior         | Component or end-to-end test                |
| API response        | Unit, integration, or contract test         |
| Shared utility      | Unit plus regression tests                  |
| Database query      | Integration test                            |
| Authentication      | Security and integration tests              |
| Authorization       | Security and regression tests               |
| Dependency upgrade  | Existing test suite plus build              |
| CI/CD change        | Workflow validation or dry run              |
| Migration           | Migration test and rollback/recovery review |

---

# 12. Step 4 — Design Test Cases

## 12.1 Objective

Design tests that cover meaningful behavior and risk.

---

## 12.2 Standard Test Case Categories

Tests SHOULD consider:

```text id="2w8gu6"
Happy path
Edge case
Failure path
Invalid input
Boundary value
Regression case
Compatibility case
Security case
Concurrency case
Timeout case
Dependency failure case
```

---

## 12.3 Edge Case Examples

Common edge cases include:

- null
- undefined
- empty string
- empty array
- zero
- negative number
- large number
- duplicate value
- missing field
- invalid format
- malformed JSON
- unknown enum value
- expired token
- missing token
- unauthorized role
- network timeout
- database unavailable
- concurrent request
- retry exhaustion

---

## 12.4 Test Design Template

```text id="sl10tm"
Test Design

Behavior under test:
Test level:
Cases:
- Happy path:
- Edge case:
- Failure path:
- Regression case:
- Security case:
Expected result:
Test data:
Mocks/stubs:
```

---

# 13. Step 5 — Add or Update Tests

## 13.1 Objective

Implement tests that verify the intended behavior.

---

## 13.2 Test Implementation Rules

Tests SHOULD:

- use existing project test style
- use clear names
- assert specific outcomes
- avoid unnecessary implementation coupling
- avoid excessive mocking
- isolate external dependencies where appropriate
- remain deterministic
- clean up state
- avoid hidden ordering dependency
- avoid hardcoded secrets
- avoid live external services unless explicitly intended

---

## 13.3 Test Naming

Test names SHOULD describe behavior.

Good:

```text id="u6knfg"
returns empty list when input is empty
denies access when user lacks admin role
preserves userId field for backward compatibility
```

Bad:

```text id="kdp14v"
works
test case 1
should be ok
```

---

## 13.4 Assertion Rules

Assertions SHOULD verify specific outcomes.

Bad:

```text id="53a2ej"
expect(result).toBeTruthy()
```

Better:

```text id="8a893w"
expect(result).toEqual([])
```

Bad:

```text id="urrohu"
expect(response.status).not.toBe(500)
```

Better:

```text id="5sv49a"
expect(response.status).toBe(403)
expect(response.body.error.code).toBe("FORBIDDEN")
```

---

# 14. Step 6 — Run Targeted Tests

## 14.1 Objective

Run tests directly related to the changed behavior first.

---

## 14.2 Targeted Test Examples

```text id="4doqov"
npm test -- parser
pnpm vitest src/utils/parser.test.ts
pytest tests/test_parser.py
go test ./internal/parser
cargo test parser
mvn test -Dtest=ParserTest
```

---

## 14.3 Required Reporting

For each targeted test command, report:

```text id="ckbpt3"
Command:
Purpose:
Result:
Failures:
```

Example:

```text id="3gfngc"
Command:
pnpm vitest src/utils/parser.test.ts

Purpose:
Verify parser empty-input regression behavior.

Result:
8/8 tests passing.
```

---

# 15. Step 7 — Run Broader Tests Where Needed

## 15.1 Objective

Run broader test suites when risk or blast radius requires it.

---

## 15.2 When Broader Tests Are Needed

Broader tests SHOULD be run when the change affects:

- shared utilities
- public APIs
- authentication
- authorization
- database logic
- dependency versions
- configuration
- build logic
- deployment logic
- multiple modules
- critical user flows

---

## 15.3 Broader Test Types

Broader verification may include:

- full unit test suite
- integration test suite
- end-to-end suite
- build
- lint
- type-check
- contract tests
- security tests
- migration tests
- smoke tests

---

## 15.4 If Broader Tests Cannot Run

Report clearly:

```text id="gx5i70"
Not verified:
Full integration test suite

Reason:
Requires staging database credentials unavailable in this environment.

Recommended follow-up:
Run full integration suite in CI before merge.
```

---

# 16. Step 8 — Investigate Failures

## 16.1 Objective

Failures must be reviewed and handled honestly.

---

## 16.2 Failure Handling Rules

The AI Coding Agent MUST:

- read the failure output
- identify likely cause where possible
- distinguish new failure from pre-existing failure where evidence allows
- fix failure if in scope
- report failure if unresolved
- avoid deleting or weakening tests to hide failure

---

## 16.3 Failure Report Template

```text id="xk8cmv"
Test Failure Report

Command:
Failure summary:
Relevant output:
Likely cause:
Related to current change: Yes / No / Unknown
Action taken:
Remaining issue:
Recommended follow-up:
```

---

# 17. Step 9 — Record Unverified Items

## 17.1 Objective

Anything not tested must be reported when relevant.

---

## 17.2 Common Unverified Items

Examples:

```text id="lgx11c"
Full regression suite
Integration tests
End-to-end tests
Browser visual behavior
Mobile device behavior
External API behavior
Database migration on production-like data
Performance under load
Security scan
Staging deployment
Production deployment
Rollback behavior
```

---

## 17.3 Unverified Item Template

```text id="19t8r9"
Not verified:
Reason:
Risk:
Recommended follow-up:
```

---

# 18. Step 10 — Report Test Evidence

## 18.1 Objective

Final reports must provide honest test evidence.

---

## 18.2 Standard Test Report

```md id="2v387b"
## Testing / Verification

- [x] Ran `<command>` → `<result>`
- [x] Added regression test for `<behavior>`
- [x] Traced edge case `<case>` → `<result>`
- [ ] NOT verified: `<item>` — reason: `<reason>`
```

---

## 18.3 High-Risk Test Report

For high-risk or critical-risk work:

```md id="l81q7u"
## Testing / Verification

Risk level:
Test levels used:
Tests added:
Tests updated:
Commands run:
Results:
Failures:
Security cases:
Data cases:
Compatibility cases:
Performance cases:
Not verified:
Recommended follow-up:
```

---

# 19. Testing Requirements by Change Type

## 19.1 Bug Fix

Bug fixes SHOULD include:

- regression test for failing case
- test for normal path
- test for edge case if relevant

---

## 19.2 Feature Addition

Feature additions SHOULD include:

- tests for new behavior
- tests for invalid input
- tests for compatibility with existing behavior
- tests for permissions where relevant

---

## 19.3 Refactor

Refactoring SHOULD include:

- regression tests proving behavior remains unchanged
- targeted tests for affected modules
- broader tests if shared logic changed

Refactoring MUST NOT rely only on visual code similarity.

---

## 19.4 Public API Change

Public API changes SHOULD include:

- contract tests
- response schema tests
- backward compatibility tests
- error behavior tests
- documentation update review

---

## 19.5 Authentication / Authorization Change

Authentication and authorization changes MUST include security-focused tests where practical.

Test cases SHOULD include:

- no token
- invalid token
- expired token
- unauthorized role
- authorized role
- privilege boundary
- route protection
- audit logging where relevant

---

## 19.6 Database / Migration Change

Database and migration changes SHOULD include:

- migration test
- rollback or recovery review
- schema compatibility test
- old-code/new-schema consideration
- new-code/old-schema consideration
- data integrity check
- performance impact review

---

## 19.7 Dependency Change

Dependency changes SHOULD include:

- build
- existing test suite
- relevant integration tests
- breaking change review
- security review where relevant

---

# 20. Snapshot Testing Policy

## 20.1 Core Rule

Snapshots MUST NOT be updated blindly.

---

## 20.2 Snapshot Update Requirements

Before updating snapshots, verify:

- why output changed
- whether change is intentional
- whether behavior is correct
- whether unrelated snapshots changed
- whether snapshot diff is reviewable

---

## 20.3 Snapshot Anti-Pattern

Bad:

```text id="zs2ir4"
Update all snapshots because tests failed.
```

Good:

```text id="femixz"
Review snapshot diff, confirm intended UI output change, update only affected snapshot.
```

---

# 21. Mocking and Stubbing Policy

## 21.1 Objective

Mocks should isolate behavior without hiding real integration risk.

---

## 21.2 Mocking Rules

Mocks SHOULD:

- represent realistic behavior
- fail when contract changes unexpectedly
- be simple and local where possible
- avoid duplicating complex production logic
- avoid hiding integration failures

---

## 21.3 Mocking Anti-Patterns

Avoid:

- over-mocking every dependency
- mocking the system under test
- mocks that always return success
- mocks with behavior unlike real service
- stale mocks after contract changes
- hiding authorization or validation behavior

---

# 22. Flaky Test Policy

## 22.1 Core Rule

Flaky tests reduce verification trust and SHOULD be investigated.

---

## 22.2 Common Causes

Flakiness may come from:

- time dependency
- random data
- test order dependency
- shared global state
- uncontrolled network calls
- slow external services
- concurrency race
- missing cleanup
- environment assumptions

---

## 22.3 Flaky Test Handling

The agent or engineer SHOULD:

- identify likely cause
- isolate nondeterminism
- avoid simply skipping the test
- stabilize setup and teardown
- document remaining uncertainty

Skipping a flaky test requires justification.

---

# 23. Test Data Policy

## 23.1 Objective

Test data should be clear, minimal, and safe.

---

## 23.2 Test Data Rules

Test data SHOULD:

- be deterministic
- avoid real personal data
- avoid secrets
- be minimal but meaningful
- clearly represent the case being tested
- be reset or isolated between tests

---

## 23.3 Prohibited Test Data

Tests MUST NOT include:

- real passwords
- production tokens
- private keys
- real customer personal data
- sensitive operational credentials
- live payment credentials

---

# 24. Manual Verification Policy

## 24.1 Core Rule

Manual verification is valid evidence only when clearly labeled.

Manual verification is not the same as automated testing.

---

## 24.2 Manual Verification Examples

Manual verification may include:

- UI click-through
- local app startup
- API call with local tool
- log inspection
- edge-case reasoning
- command-line smoke test
- browser visual check

---

## 24.3 Manual Verification Report

```text id="538dbe"
Manual Verification

Action:
Environment:
Expected:
Observed:
Evidence:
Limitations:
```

---

# 25. Test Integrity Rules

The AI Coding Agent MUST NOT:

```text id="1jh9br"
[ ] Delete failing tests to make a build pass.
[ ] Weaken assertions without evidence.
[ ] Mark tests skipped without justification.
[ ] Update snapshots blindly.
[ ] Hide test failures.
[ ] Claim tests passed without running them.
[ ] Treat manual reasoning as automated test execution.
[ ] Use real secrets in tests.
[ ] Use production personal data in tests.
[ ] Ignore flaky test risk.
```

---

# 26. Testing Depth by Risk Level

## 26.1 Low Risk

Examples:

- documentation typo
- comment change
- non-behavior formatting

Minimum testing:

- static inspection
- preview where relevant

---

## 26.2 Medium Risk

Examples:

- local bug fix
- validation change
- isolated feature

Minimum testing:

- targeted tests
- regression test where practical
- edge-case trace
- lint/type-check where configured and relevant

---

## 26.3 High Risk

Examples:

- shared utility
- public API
- authentication
- authorization
- database access
- dependency upgrade

Minimum testing:

- targeted tests
- regression tests
- broader test suite where possible
- contract or integration tests where relevant
- security tests where relevant
- compatibility review

---

## 26.4 Critical Risk

Examples:

- destructive migration
- permission model redesign
- production infrastructure change
- secrets management change

Minimum testing:

- formal test plan
- staging validation where possible
- rollback or recovery verification where possible
- security review
- data integrity validation
- post-deployment verification plan
- approval record

---

# 27. AI Agent Testing Checklist

Before final response, the AI Coding Agent SHOULD confirm:

```text id="gxj97g"
[ ] I identified whether behavior changed.
[ ] I searched for existing tests.
[ ] I inspected relevant tests.
[ ] I selected appropriate test level.
[ ] I added or updated tests where behavior changed.
[ ] I avoided weakening assertions.
[ ] I avoided blindly updating snapshots.
[ ] I ran targeted tests where possible.
[ ] I ran broader tests where risk required and tools allowed.
[ ] I read actual test output.
[ ] I reported failures honestly.
[ ] I listed unverified items.
[ ] I did not claim tests passed without evidence.
```

---

# 28. Testing Anti-Patterns

## 28.1 No Regression Test for Bug Fix

Bad:

```text id="p2v7j9"
Fix bug but add no test for the failing case.
```

Good:

```text id="rvd9jh"
Fix bug and add regression test that fails before the fix and passes after it.
```

---

## 28.2 Weak Assertion

Bad:

```text id="cgg9pi"
expect(result).toBeTruthy()
```

Good:

```text id="o5n7cs"
expect(result).toEqual(expectedValue)
```

---

## 28.3 Blind Snapshot Update

Bad:

```text id="et9bq7"
Update every changed snapshot.
```

Good:

```text id="fpfsvl"
Review snapshot diff and update only intentional output changes.
```

---

## 28.4 Ignoring Failing Tests

Bad:

```text id="6o2cjk"
Tests failed, but likely unrelated.
```

Good:

```text id="pr2d7q"
Tests failed in auth policy. Failure cause is unknown and must be investigated before completion.
```

---

## 28.5 Claiming Manual Trace as Test

Bad:

```text id="5cm5nm"
Tests passed.
```

when no tests were run.

Good:

```text id="13ykei"
Manual edge-case trace completed. Automated tests were not run.
```

---

## 28.6 Test Deletion

Bad:

```text id="zwtywn"
Remove failing test because behavior changed.
```

Good:

```text id="obhx6v"
Update expected behavior only when change is intentional and documented.
```

---

# 29. Examples

## 29.1 Example — Parser Bug Fix

Task:

Fix crash when parser receives empty string.

Recommended tests:

```text id="ci6hs9"
- returns [] for empty string
- returns [] for whitespace-only string
- preserves normal parsing behavior
- handles invalid input consistently
```

Report:

```text id="le5tdi"
Testing:
- Added regression tests for empty and whitespace-only input.
- Ran `pnpm vitest src/utils/parser.test.ts` → 8/8 passing.
- Full integration suite not run because not configured.
```

---

## 29.2 Example — Authorization Change

Task:

Fix admin-only route access.

Recommended tests:

```text id="q2l8lm"
- missing token denied
- normal user denied
- admin user allowed
- expired token denied
- role mismatch denied
```

Report:

```text id="2ymjah"
Testing:
- Added authorization regression tests.
- Ran `npm test -- auth` → 16/16 passing.
- Security review recommended before deployment because authorization behavior is high risk.
```

---

## 29.3 Example — Public API Additive Change

Task:

Add `displayName` to user API response.

Recommended tests:

```text id="h8yxus"
- response includes displayName when present
- response preserves existing name field
- response remains valid when displayName is absent
- contract test confirms backward compatibility
```

---

## 29.4 Example — Dependency Upgrade

Task:

Upgrade validation library.

Recommended tests:

```text id="5zf8t0"
- run validation unit tests
- run API tests that depend on validation
- run build
- run type-check
- review changelog for breaking changes
```

---

# 30. Test Evidence Register

For high-risk and critical-risk work, teams SHOULD maintain a Test Evidence Register.

Template:

```text id="7j1zxp"
Test Evidence Register

Task:
Risk level:
Behavior changed:
Tests added:
Tests updated:
Commands run:
Results:
Failures:
Unverified items:
Approver:
Date:
```

Example:

```text id="07r6d7"
Task: Update authorization middleware
Risk level: High
Behavior changed: Admin-only access enforcement
Tests added:
- missing token denied
- normal user denied
- admin user allowed
Commands run:
- npm test -- auth
Results:
- 16/16 passing
Unverified items:
- staging login flow
Approver:
- Security review required before deployment
Date:
- 2026-01-01
```

---

# 31. Testing Metrics

Organizations SHOULD track:

- test pass rate
- flaky test rate
- regression test addition rate
- behavior changes without tests
- escaped defect rate
- test weakening incidents
- snapshot blind update incidents
- average verification level
- code coverage trend
- meaningful coverage review score
- CI failure rate
- time to fix failing tests
- AI unsupported test claim rate
- production incidents caused by insufficient tests

---

# 32. Audit Criteria

An auditor SHOULD be able to confirm:

- behavior change was identified
- existing tests were inspected
- appropriate test level was selected
- tests were added or updated where behavior changed
- regression tests were added for bug fixes where practical
- tests were not weakened without justification
- snapshots were not updated blindly
- test commands were discovered from repository evidence
- actual test results were reported
- failures were disclosed
- unverified items were disclosed
- confidence matched test evidence
- high-risk changes had sufficient testing depth

---

# 33. Relationship to Other EAIES Documents

This document builds on:

```text id="e9y0fk"
Volume-III-Engineering/README.md
Volume-III-Engineering/01-Architecture-Review.md
Volume-III-Engineering/02-Code-Modification-Policy.md
```

It operationalizes:

```text id="nla769"
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
```

It is related to:

```text id="kfq325"
Volume-I-Governance/03-Engineering-Gates.md
Volume-I-Governance/04-Risk-Based-Governance.md
```

It is followed by:

```text id="dvu7e2"
Volume-III-Engineering/04-Performance-Engineering.md
```

Later volumes expand specialized testing and verification concerns:

```text id="ahxie7"
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-IV-Security-Risk-Compliance/02-OWASP-Checklist.md
Volume-V-Operations/01-Deployment-Safety.md
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
```

---

# 34. Summary

The Testing Standard ensures that software behavior is verified with meaningful, repeatable evidence.

The essential rules are:

```text id="go61em"
Test changed behavior.
Add regression tests for bug fixes where practical.
Do not weaken tests to pass.
Do not delete failing tests to hide defects.
Do not update snapshots blindly.
Report actual commands and results.
Disclose what was not verified.
```

AI Coding Agents and engineers must treat tests as part of the system’s safety infrastructure.

Good tests make software easier to change, easier to review, easier to deploy, and safer to operate.

---

# 35. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 36. Next Document

Continue with:

```text id="wac4cm"
Volume-III-Engineering/04-Performance-Engineering.md
```

This next document defines how performance-sensitive software changes must be reviewed, tested, and reported.
