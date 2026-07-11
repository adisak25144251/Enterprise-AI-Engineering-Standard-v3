# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume II — AI Agent Operating System

# Chapter 4 — Evidence-Based Verification

---

## Document Metadata

| Field             | Value                                                                                                      |
| ----------------- | ---------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-AOS-004                                                                                              |
| Document Name     | Evidence-Based Verification                                                                                |
| Version           | 3.0 Draft                                                                                                  |
| Status            | Normative                                                                                                  |
| Classification    | Enterprise Engineering Standard                                                                            |
| Owner             | Engineering Governance Board                                                                               |
| Review Cycle      | Quarterly                                                                                                  |
| Applies To        | AI Coding Agents, Human Engineers, Engineering Teams                                                       |
| Related Documents | EAIES-AOS-README, EAIES-AOS-001, EAIES-AOS-002, EAIES-AOS-003, EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004 |

---

# 1. Executive Summary

This document defines the **Evidence-Based Verification** standard for AI-assisted software engineering.

Evidence-Based Verification requires that every claim about correctness, safety, compatibility, security, performance, or completion be supported by real evidence.

AI Coding Agents MUST NOT claim that work is complete, tested, safe, or production-ready unless the claim is supported by actual verification evidence.

The central rule is:

```text
If it was not checked, do not claim it was verified.
If it was only assumed, label it as an assumption.
If it failed, report the failure.
If it could not be verified, say why.
```

This standard protects the organization from false confidence.

---

# 2. Purpose

The purpose of this document is to ensure that AI Coding Agents and human engineers verify engineering work using observable, auditable evidence.

This standard prevents:

- fabricated test results
- exaggerated confidence
- unsupported success claims
- hidden failures
- unclear verification scope
- unreported assumptions
- unverified production risk
- misleading final reports
- unsafe deployment decisions

Verification is not a ceremonial step.

Verification is the evidence layer that proves whether engineering work is safe enough to proceed.

---

# 3. Scope

This document applies whenever an AI Coding Agent or human engineer:

- changes code
- adds code
- modifies tests
- updates configuration
- changes build logic
- modifies CI/CD
- changes infrastructure
- changes database logic
- modifies authentication
- modifies authorization
- changes public APIs
- updates dependencies
- performs refactoring
- prepares a deployment
- supports production incidents
- reports task completion

This document applies to all repositories, programming languages, frameworks, tools, and AI Coding Agent platforms.

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword            | Meaning                                     |
| ------------------ | ------------------------------------------- |
| MUST               | Mandatory requirement                       |
| MUST NOT           | Strict prohibition                          |
| SHALL              | Enterprise-level mandatory requirement      |
| SHALL NOT          | Enterprise-level prohibition                |
| SHOULD             | Strong recommendation                       |
| SHOULD NOT         | Strong recommendation against               |
| MAY                | Optional practice                           |
| VERIFIED           | Confirmed by actual evidence                |
| PARTIALLY VERIFIED | Some evidence exists but limitations remain |
| NOT VERIFIED       | No verification was performed               |
| ASSUMED            | Believed based on context but not proven    |
| UNKNOWN            | Insufficient information                    |
| BLOCKED            | Cannot proceed safely                       |

AI Coding Agents MUST clearly distinguish between verified facts, assumptions, unknowns, and unverified items.

---

# 5. Definitions

## 5.1 Verification

Verification is the process of checking whether a change behaves as intended.

Verification may include:

- running tests
- running builds
- running lint checks
- running type checks
- executing commands
- inspecting code
- tracing edge cases
- reviewing logs
- reviewing CI output
- reviewing deployment output
- checking staging behavior
- checking production behavior

---

## 5.2 Evidence

Evidence is concrete proof that verification was performed.

Evidence may include:

- command executed
- command output
- test result
- build result
- lint result
- type-check result
- static analysis result
- manual trace notes
- file path reference
- code reference
- CI job result
- log excerpt
- benchmark result
- security scan result
- reviewer approval
- staging validation result

---

## 5.3 Verification Claim

A verification claim is any statement that asserts that work has been checked.

Examples:

```text
Tests passed.
Build succeeded.
Lint passed.
The bug is fixed.
The API is backward compatible.
The change is safe.
No security risk was found.
Deployment is ready.
```

Verification claims MUST be supported by evidence.

---

## 5.4 Verification Scope

Verification scope describes what was checked and what was not checked.

Example:

```text
Verified:
- Unit tests for parser behavior

Not verified:
- Full integration suite
- Production deployment
```

---

## 5.5 Verification Inflation

Verification inflation occurs when a report claims more certainty than the evidence supports.

Example:

```text
Claim: Production-ready.
Evidence: Only local unit tests were run.
```

Verification inflation is prohibited.

---

# 6. Core Rule

AI Coding Agents MUST verify with evidence before claiming success.

This means:

```text
Do not say tests passed unless tests were run.
Do not say build passed unless build was run.
Do not say fixed unless behavior was verified.
Do not say safe unless risk was reviewed.
Do not say production-ready unless deployment readiness was reviewed.
Do not hide failures.
Do not convert assumptions into facts.
```

---

# 7. Verification Principles

## 7.1 Evidence Over Confidence

Confidence MUST come from evidence, not from plausibility.

AI-generated code may look correct and still fail.

---

## 7.2 Actual Output Matters

The agent MUST read actual command output.

It is not enough to run a command.

The result must be interpreted and reported accurately.

---

## 7.3 Failing Checks Are Evidence

A failing test, build error, or lint failure is still useful evidence.

Failures MUST be reported, not hidden.

---

## 7.4 Verification Depth Must Match Risk

Low-risk changes may require lightweight verification.

High-risk and critical-risk changes require stronger verification.

---

## 7.5 Partial Verification Must Be Labeled

If only some checks were completed, the final report MUST say so.

---

## 7.6 Unknown Is Not Verified

If the agent cannot check something, it must be marked as not verified or unknown.

---

## 7.7 Manual Reasoning Is Not the Same as Execution

Manual tracing is useful, but it is not the same as running automated tests.

The report must distinguish them.

---

# 8. Verification Levels

EAIES defines six verification levels.

| Level | Name                            | Description                            |
| ----: | ------------------------------- | -------------------------------------- |
|     0 | Assumption                      | No verification performed              |
|     1 | Static Inspection               | Code/config inspected                  |
|     2 | Local Execution                 | Command or code executed locally       |
|     3 | Automated Tests                 | Automated tests executed               |
|     4 | Integration Verification        | Integrated behavior verified           |
|     5 | Staging / Production Validation | Environment-level validation completed |

The final report MUST NOT claim a higher verification level than was achieved.

---

## 8.1 Level 0 — Assumption

No verification was performed.

Allowed only when:

- execution is impossible
- repository is unavailable
- tool access is unavailable
- task is conceptual
- user requested analysis only

Report as:

```text
Verification Level: 0 — Assumption

Not verified:
- No repository execution was performed.

Reason:
- No executable environment was available.
```

---

## 8.2 Level 1 — Static Inspection

Code, configuration, or documentation was inspected, but no execution occurred.

Examples:

- file read
- call sites reviewed
- config checked
- tests inspected
- diff reviewed

Report as:

```text
Verification Level: 1 — Static Inspection

Verified:
- Inspected src/parser.ts.
- Inspected tests/parser.test.ts.
- Confirmed no public API signature changed.
```

---

## 8.3 Level 2 — Local Execution

A command or code path was executed locally, but not necessarily through automated tests.

Examples:

- script executed
- local build command run
- local CLI command run
- manual app startup
- local reproduction attempt

Report as:

```text
Verification Level: 2 — Local Execution

Ran:
npm run build

Result:
Build completed without errors.
```

---

## 8.4 Level 3 — Automated Tests

Automated tests were executed.

Examples:

- unit tests
- component tests
- targeted tests
- regression tests
- snapshot tests
- test suite subset

Report as:

```text
Verification Level: 3 — Automated Tests

Ran:
npm test -- parser

Result:
12/12 tests passing.
```

---

## 8.5 Level 4 — Integration Verification

Integrated behavior was verified across modules, services, or external boundaries.

Examples:

- integration tests
- API contract tests
- database integration tests
- end-to-end tests
- containerized service checks
- staging-like local environment

Report as:

```text
Verification Level: 4 — Integration Verification

Ran:
npm run test:integration

Result:
34/34 integration tests passing.
```

---

## 8.6 Level 5 — Staging / Production Validation

Behavior was validated in staging or production environment.

Examples:

- staging smoke test
- canary validation
- production health check
- deployment monitoring
- post-deployment verification
- rollback validation

Report as:

```text
Verification Level: 5 — Staging Validation

Verified:
- Staging deployment completed.
- Health check passed.
- Login smoke test passed.
```

---

# 9. Verification Workflow

The Evidence-Based Verification workflow contains ten steps.

```text
Step 1  — Identify Verification Requirements
Step 2  — Discover Available Commands
Step 3  — Select Relevant Checks
Step 4  — Add or Update Tests
Step 5  — Run Targeted Verification
Step 6  — Run Broader Verification Where Needed
Step 7  — Trace Edge Cases
Step 8  — Review Failures
Step 9  — Record Unverified Items
Step 10 — Report Evidence Honestly
```

Workflow diagram:

```text
Risk Level
    ↓
Verification Requirements
    ↓
Command Discovery
    ↓
Relevant Checks
    ↓
Test Additions
    ↓
Command Execution
    ↓
Output Review
    ↓
Edge Case Trace
    ↓
Unverified Items
    ↓
Evidence-Based Report
```

---

# 10. Step 1 — Identify Verification Requirements

## 10.1 Objective

The AI Coding Agent must determine what kind of verification is required for the task.

---

## 10.2 Required Questions

The agent SHOULD ask:

```text
What behavior changed?
What risk level applies?
What tests cover this behavior?
What command verifies the changed behavior?
Does this affect public API?
Does this affect data?
Does this affect security?
Does this affect deployment?
Does this require integration verification?
```

---

## 10.3 Verification Requirement Template

```text
Verification Requirements

Risk level:
Behavior changed:
Tests required:
Build required:
Lint required:
Type-check required:
Integration required:
Security review required:
Deployment verification required:
Manual edge cases:
```

---

# 11. Step 2 — Discover Available Commands

## 11.1 Objective

The agent must use real repository commands, not invented commands.

---

## 11.2 Command Sources

Inspect:

```text
package.json
Makefile
README.md
CONTRIBUTING.md
pyproject.toml
tox.ini
pytest.ini
Cargo.toml
go.mod
pom.xml
build.gradle
.github/workflows/*
scripts/*
Dockerfile
docker-compose.yml
```

---

## 11.3 Command Types

Identify commands for:

- install
- build
- unit test
- targeted test
- integration test
- end-to-end test
- lint
- type-check
- format check
- static analysis
- security scan
- local run
- CI simulation

---

## 11.4 Command Discovery Template

```text
Command Discovery

Package manager:
Build command:
Unit test command:
Targeted test command:
Integration test command:
Lint command:
Type-check command:
Format command:
Security scan command:
Command evidence source:
Unknown commands:
```

---

# 12. Step 3 — Select Relevant Checks

## 12.1 Objective

The agent should select checks that match the changed behavior and risk level.

---

## 12.2 Check Selection Rules

The agent SHOULD:

- run targeted tests for changed behavior
- run broader tests for shared logic
- run lint if configured
- run type-check if typed language is used
- run build if build output may be affected
- run integration tests for cross-boundary changes
- run security checks for security-sensitive changes
- manually trace edge cases for behavior changes

---

## 12.3 Common Check Mapping

| Change Type           | Recommended Checks                                          |
| --------------------- | ----------------------------------------------------------- |
| Documentation only    | Markdown review or static inspection                        |
| Unit logic bug fix    | Unit tests, edge-case trace                                 |
| Shared utility        | Unit tests, call-site review, regression tests              |
| UI component          | Component tests, visual/manual check where possible         |
| API change            | Unit tests, API tests, contract review                      |
| Database logic        | Unit tests, integration tests, migration review             |
| Auth / Permission     | Security tests, regression tests, unauthorized access tests |
| Dependency update     | Build, test suite, changelog review                         |
| CI/CD change          | Workflow validation where possible                          |
| Infrastructure change | Plan/dry-run where possible, deployment review              |
| Performance change    | Benchmark or load-related evidence where possible           |

---

# 13. Step 4 — Add or Update Tests

## 13.1 Objective

Changed behavior SHOULD be covered by tests.

---

## 13.2 When Tests Should Be Added

Add or update tests when:

- bug is fixed
- feature behavior changes
- validation changes
- error handling changes
- public API behavior changes
- data transformation changes
- security logic changes
- authorization logic changes
- regression risk exists

---

## 13.3 Test Coverage Targets

Tests SHOULD cover:

- normal path
- edge cases
- failure path
- regression case
- boundary values
- unauthorized access where relevant
- invalid input where relevant
- compatibility behavior where relevant

---

## 13.4 When Tests Cannot Be Added

If tests cannot be added, report why.

Examples:

```text
Not verified by automated tests:
- Existing project has no test framework.
- Test environment requires unavailable external service.
- Behavior requires staging credentials.
```

The agent SHOULD still perform static inspection and manual edge-case tracing where possible.

---

# 14. Step 5 — Run Targeted Verification

## 14.1 Objective

Run the smallest relevant verification command first.

---

## 14.2 Targeted Verification Examples

Examples:

```text
npm test -- parser
pnpm vitest src/utils/parser.test.ts
pytest tests/test_parser.py
go test ./internal/parser
cargo test parser
mvn test -Dtest=ParserTest
```

---

## 14.3 Required Reporting

For each command, report:

```text
Command:
Purpose:
Result:
Important output:
```

Example:

```text
Command:
pnpm vitest src/utils/parser.test.ts

Purpose:
Verify parser empty-input regression tests.

Result:
8/8 tests passing.
```

---

# 15. Step 6 — Run Broader Verification Where Needed

## 15.1 Objective

For medium, high, and critical-risk changes, targeted tests may not be enough.

---

## 15.2 Broader Checks

Depending on risk, run:

- full unit test suite
- integration tests
- build
- lint
- type-check
- end-to-end tests
- smoke tests
- migration checks
- security scans
- performance checks

---

## 15.3 When Broader Verification Is Required

Broader verification SHOULD be performed when:

- shared logic changed
- public API changed
- authentication changed
- authorization changed
- database logic changed
- dependency changed
- build config changed
- CI/CD changed
- infrastructure changed
- production deployment is planned

---

## 15.4 If Broader Verification Cannot Run

Report clearly:

```text
NOT verified:
- Full integration suite

Reason:
- Requires staging database credentials not available in this environment.

Recommended follow-up:
- Run integration suite in CI before merge.
```

---

# 16. Step 7 — Trace Edge Cases

## 16.1 Objective

Manual edge-case tracing complements automated tests.

---

## 16.2 Common Edge Cases

Trace relevant cases:

```text
null input
undefined input
empty string
empty array
zero
negative number
large number
missing field
duplicate value
invalid format
malformed JSON
unauthorized user
expired token
network timeout
dependency failure
database failure
concurrent request
retry behavior
partial failure
permission denied
file not found
```

---

## 16.3 Edge Case Trace Template

```text
Edge Case Trace

Case:
Expected behavior:
Actual or reasoned behavior:
Evidence:
Result:
```

---

## 16.4 Reporting Manual Trace

Example:

```text
Manual edge-case trace:
- Empty string → returns [] before split operation.
- Whitespace-only string → trims to empty and returns [].
- Null input → existing type guard still returns [].
```

Manual trace MUST NOT be reported as automated test execution.

---

# 17. Step 8 — Review Failures

## 17.1 Objective

Failures must be understood and reported honestly.

---

## 17.2 Failure Types

Failures may include:

- test failure
- build failure
- lint failure
- type error
- runtime error
- command not found
- missing dependency
- timeout
- environment error
- external service error
- permission error

---

## 17.3 Required Failure Handling

The agent MUST:

- read failure output
- identify likely cause where possible
- distinguish caused-by-change vs pre-existing where possible
- fix the root cause if in scope
- avoid hiding failure
- report unresolved failure
- avoid removing tests to pass

---

## 17.4 Failure Report Template

```text
Failure Report

Command:
Failure summary:
Relevant output:
Likely cause:
Changed-code related: Yes / No / Unknown
Action taken:
Remaining issue:
Recommended follow-up:
```

---

# 18. Step 9 — Record Unverified Items

## 18.1 Objective

The agent must document what was not verified.

---

## 18.2 Common Unverified Items

Examples:

```text
Full regression suite
Integration tests
End-to-end tests
Staging deployment
Production deployment
Real external API call
Database migration on production data
Performance under load
Security scan
Browser visual verification
Mobile device verification
Rollback execution
```

---

## 18.3 Unverified Item Template

```text
Not verified:
Reason:
Risk:
Recommended follow-up:
```

---

## 18.4 Rule

Unverified items MUST be reported when relevant.

Omitting unverified items creates false confidence.

---

# 19. Step 10 — Report Evidence Honestly

## 19.1 Objective

The final report must accurately reflect actual verification.

---

## 19.2 Minimum Verification Report

For non-trivial tasks, include:

```text
## Verification

- [x] Ran `<command>` → <result>
- [x] Traced edge case: `<case>` → <outcome>
- [ ] NOT verified: `<item>` — reason: <why>
```

---

## 19.3 High-Risk Verification Report

For high-risk or critical-risk tasks, include:

```text
## Verification

Verification Level:
Commands run:
Test results:
Build result:
Lint result:
Type-check result:
Security checks:
Integration checks:
Manual edge cases:
Failures:
Not verified:
Reason not verified:
Recommended follow-up:
```

---

# 20. Verification Depth by Risk Level

## 20.1 Low-Risk Verification

Examples:

- typo fix
- documentation update
- comment clarification

Minimum verification:

- static inspection
- preview where useful
- no production impact statement

---

## 20.2 Medium-Risk Verification

Examples:

- local bug fix
- validation change
- component behavior change

Minimum verification:

- targeted tests
- manual edge-case trace
- lint or type-check where configured and relevant
- report assumptions

---

## 20.3 High-Risk Verification

Examples:

- shared utility
- public API
- authentication
- authorization
- database logic
- dependency upgrade

Minimum verification:

- targeted tests
- broader regression tests where possible
- build
- lint/type-check where configured
- call-site review
- security/data review where relevant
- deployment/rollback review where relevant

---

## 20.4 Critical-Risk Verification

Examples:

- destructive migration
- mass data operation
- secrets management
- permission model change
- production infrastructure change

Minimum verification:

- formal verification plan
- staging validation where possible
- backup/recovery review where relevant
- rollback validation where possible
- security review
- deployment review
- post-deployment verification plan
- human approval before production action

---

# 21. Verification Status Terms

Use these terms consistently.

| Status             | Meaning                                   |
| ------------------ | ----------------------------------------- |
| Verified           | Confirmed by evidence                     |
| Partially verified | Some checks performed; limitations remain |
| Not verified       | No check was performed                    |
| Assumed            | Believed but not proven                   |
| Unknown            | Not enough information                    |
| Failed             | Check was run and failed                  |
| Blocked            | Cannot safely proceed                     |

---

# 22. Confidence Model

Confidence must be evidence-based.

## 22.1 Confidence Categories

Use:

```text
Implementation Confidence:
Verification Confidence:
Architecture Confidence:
Security Confidence:
Deployment Confidence:
```

---

## 22.2 Confidence Levels

| Level   | Meaning                                      |
| ------- | -------------------------------------------- |
| High    | Strong evidence supports the claim           |
| Medium  | Some evidence exists, but limitations remain |
| Low     | Limited evidence or significant uncertainty  |
| Unknown | Not enough evidence                          |

---

## 22.3 Confidence Rules

The agent MUST NOT state high confidence when:

- no tests were run
- relevant code was not inspected
- call sites were not checked for shared logic
- security impact is unknown
- data impact is unknown
- deployment impact is unknown
- failures remain unresolved
- assumptions are high-impact

---

# 23. Verification Anti-Patterns

## 23.1 Claiming Tests Passed Without Running Tests

Bad:

```text
Tests pass.
```

Good:

```text
Ran `npm test` → 42/42 tests passing.
```

---

## 23.2 Saying “It Should Work”

Bad:

```text
It should work now.
```

Good:

```text
Verified with `pytest tests/test_parser.py` → 8/8 passing.
```

---

## 23.3 Hiding Failures

Bad:

```text
Everything is complete.
```

when build failed.

Good:

```text
Ran `npm run build` → failed with TypeScript error in src/api/user.ts.
The failure appears related to this change and remains unresolved.
```

---

## 23.4 Verification Inflation

Bad:

```text
Production-ready.
```

after only static inspection.

Good:

```text
Static inspection completed. No runtime tests were run. Production readiness is not verified.
```

---

## 23.5 Manual Trace Presented as Automated Test

Bad:

```text
Tests pass.
```

when only manually reasoned through code.

Good:

```text
Manual trace completed for empty input. Automated tests were not run.
```

---

## 23.6 Ignoring Environment Failure

Bad:

```text
Could not run tests, but the fix is done.
```

Good:

```text
Not verified by tests because dependency installation failed. Recommend running CI before merge.
```

---

## 23.7 Removing Failing Tests

Bad:

```text
Deleted failing tests.
```

Good:

```text
Investigated failing tests and fixed implementation. If a test is invalid, document evidence before changing it.
```

---

# 24. Examples

## 24.1 Example — Good Verification Report

```text
## Verification

- [x] Ran `pnpm vitest src/utils/parser.test.ts`
  → 8/8 tests passing

- [x] Ran `pnpm lint`
  → no lint errors

- [x] Traced edge case: empty string
  → returns [] before split operation

- [ ] NOT verified: full integration suite
  — reason: not configured in this repository
```

---

## 24.2 Example — Partial Verification

```text
## Verification

- [x] Static inspection completed for src/auth/middleware.ts.
- [x] Searched call sites for requireAuth.
- [ ] NOT verified: automated auth regression tests
  — reason: test environment requires unavailable identity provider credentials.

Risk:
Authorization behavior is high-risk and should be verified in CI/staging before deployment.
```

---

## 24.3 Example — Failed Verification

```text
## Verification

- [x] Ran `npm run typecheck`
  → failed with TypeScript error in src/api/users.ts.

Result:
Change is not ready.

Action:
The error needs to be fixed or investigated before merge.
```

---

## 24.4 Example — Security-Sensitive Verification

Task:

Modify authorization middleware.

Expected verification:

```text
- unauthorized user denied
- authorized user allowed
- expired token denied
- missing token denied
- role mismatch denied
- protected routes inspected
- security reviewer approval recommended
```

Report:

```text
Verification:
- Added authorization regression tests for missing token, expired token, role mismatch, and valid role.
- Ran `npm test -- auth` → 16/16 passing.
- Searched protected route usage and found 24 routes.
- Deployment requires human security review due to high-risk auth behavior.
```

---

# 25. Verification Evidence Register

For high-risk and critical-risk tasks, teams SHOULD maintain a Verification Evidence Register.

Template:

```text
Verification Evidence Register

Task:
Risk level:
Verification level achieved:
Commands run:
Results:
Manual checks:
Security checks:
Data checks:
Deployment checks:
Failures:
Not verified:
Approver:
Date:
```

Example:

```text
Task: Update authentication middleware
Risk level: High
Verification level achieved: 3
Commands run:
- npm test -- auth
- npm run typecheck
Results:
- Auth tests 16/16 passing
- Type-check passed
Manual checks:
- Inspected 24 protected route usages
Not verified:
- Staging login flow
Approver:
- Security review required before deployment
Date:
- 2026-01-01
```

---

# 26. Verification Checklist

Before final report, complete:

```text
[ ] I identified verification requirements.
[ ] I discovered commands from repository evidence.
[ ] I selected checks matching the risk level.
[ ] I added or updated tests where behavior changed.
[ ] I ran targeted verification where possible.
[ ] I ran broader verification where risk required and tools allowed.
[ ] I read actual command output.
[ ] I reported passing checks accurately.
[ ] I reported failing checks accurately.
[ ] I traced relevant edge cases.
[ ] I listed unverified items.
[ ] I listed assumptions.
[ ] I avoided unsupported success claims.
[ ] I avoided verification inflation.
[ ] I reported confidence based on evidence.
```

---

# 27. Audit Criteria

An auditor SHOULD be able to confirm:

- verification requirements were identified
- commands were discovered from repository evidence
- tests were added or updated where behavior changed
- relevant commands were run where possible
- command outputs were reported accurately
- failures were disclosed
- unverified items were disclosed
- assumptions were labeled
- confidence matched evidence
- final report did not exaggerate verification
- high-risk work received appropriate verification depth
- critical-risk work had approval and post-deployment verification plan

---

# 28. Relationship to Other EAIES Documents

This document builds on:

```text
Volume-II-Agent-Operating-System/01-Agent-Workflow.md
Volume-II-Agent-Operating-System/02-Inspect-Before-Change.md
Volume-II-Agent-Operating-System/03-Minimal-Safe-Diff.md
```

It operationalizes the governance principles defined in:

```text
Volume-I-Governance/02-Core-Principles.md
Volume-I-Governance/03-Engineering-Gates.md
Volume-I-Governance/04-Risk-Based-Governance.md
```

It is expanded by:

```text
Volume-III-Engineering/03-Testing-Standard.md
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-V-Operations/01-Deployment-Safety.md
Volume-V-Operations/02-Observability.md
Volume-V-Operations/03-Rollback-Plan.md
Volume-VI-Templates-Checklists-Playbooks/01-Final-Report-Template.md
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
```

---

# 29. Summary

Evidence-Based Verification ensures that engineering claims are grounded in real proof.

The core rules are:

```text
Do not claim what you did not check.
Do not hide failures.
Do not inflate confidence.
Do not treat assumptions as evidence.
Do not report partial verification as full verification.
```

A safe AI Coding Agent must:

1. Discover real verification commands.
2. Run relevant checks where possible.
3. Read actual output.
4. Add or update tests when behavior changes.
5. Trace edge cases.
6. Report failures honestly.
7. Report unverified items clearly.
8. Base confidence on evidence.

This document completes the first core operating set of Volume II.

---

# 30. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 31. Volume II Completion Note

This document completes the first AI Agent Operating System set:

```text
Volume-II-Agent-Operating-System/README.md
Volume-II-Agent-Operating-System/01-Agent-Workflow.md
Volume-II-Agent-Operating-System/02-Inspect-Before-Change.md
Volume-II-Agent-Operating-System/03-Minimal-Safe-Diff.md
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
```

After saving this file, continue with:

```text
Volume-III-Engineering/README.md
```

Volume III defines the enterprise software engineering standards for architecture review, code modification, testing, and performance engineering.
