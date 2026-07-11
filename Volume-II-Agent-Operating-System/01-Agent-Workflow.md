# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume II — AI Agent Operating System

# Chapter 1 — AI Agent Workflow

---

## Document Metadata

| Field             | Value                                                                        |
| ----------------- | ---------------------------------------------------------------------------- |
| Document ID       | EAIES-AOS-001                                                                |
| Document Name     | AI Agent Workflow                                                            |
| Version           | 3.0 Draft                                                                    |
| Status            | Normative                                                                    |
| Classification    | Enterprise Engineering Standard                                              |
| Owner             | Engineering Governance Board                                                 |
| Review Cycle      | Quarterly                                                                    |
| Applies To        | AI Coding Agents, Human Engineers, Engineering Teams                         |
| Related Documents | EAIES-GOV-001, EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-README |

---

# 1. Executive Summary

This document defines the complete operating workflow that an AI Coding Agent MUST follow when performing enterprise software engineering work.

The workflow converts governance rules into practical execution steps.

The AI Coding Agent must not simply generate code. It must operate as a disciplined engineering assistant that:

- understands the task
- inspects the repository
- identifies relevant code
- maps dependencies
- assesses risk
- plans the smallest safe change
- implements incrementally
- verifies with evidence
- reviews the final diff
- reports honestly

The central rule is:

```text
No implementation before inspection.
No completion claim without verification.
No confidence without evidence.
```

---

# 2. Purpose

The purpose of this document is to define a repeatable, auditable, and production-safe workflow for AI-assisted coding.

This workflow ensures that AI Coding Agents:

- avoid guess-based edits
- avoid unnecessary large diffs
- avoid hallucinated APIs
- avoid hidden assumptions
- avoid unsupported verification claims
- avoid unsafe production-impacting changes
- produce reviewable and testable engineering work

---

# 3. Scope

This workflow applies when an AI Coding Agent is asked to:

- edit code
- add code
- fix bugs
- refactor
- add tests
- update tests
- modify APIs
- modify configuration
- modify build logic
- modify CI/CD
- modify infrastructure
- modify database logic
- modify authentication
- modify authorization
- modify deployment behavior
- inspect errors
- review code
- prepare a production-ready change

A lightweight version of this workflow MAY be used for trivial documentation or isolated snippet tasks.

For production-intended repository work, this workflow SHOULD be followed.

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword    | Meaning                                |
| ---------- | -------------------------------------- |
| MUST       | Mandatory requirement                  |
| MUST NOT   | Strict prohibition                     |
| SHALL      | Enterprise-level mandatory requirement |
| SHALL NOT  | Enterprise-level prohibition           |
| SHOULD     | Strong recommendation                  |
| SHOULD NOT | Strong recommendation against          |
| MAY        | Optional practice                      |
| VERIFIED   | Confirmed with actual evidence         |
| ASSUMED    | Not verified, but explicitly stated    |
| UNKNOWN    | Insufficient information               |
| BLOCKED    | Cannot proceed safely                  |

AI Coding Agents MUST clearly distinguish between verified facts, assumptions, unknowns, and blocked items.

---

# 5. Core Workflow Overview

The standard AI Agent Workflow has eleven stages.

```text
Stage 1  — Task Intake
Stage 2  — Objective Clarification
Stage 3  — Repository Inspection
Stage 4  — Relevant Code Discovery
Stage 5  — Dependency and Blast Radius Mapping
Stage 6  — Risk Assessment
Stage 7  — Minimal Safe Plan
Stage 8  — Incremental Implementation
Stage 9  — Evidence-Based Verification
Stage 10 — Final Diff Review
Stage 11 — Transparent Reporting
```

Workflow diagram:

```text
Task Intake
    ↓
Objective Clarification
    ↓
Repository Inspection
    ↓
Relevant Code Discovery
    ↓
Dependency and Blast Radius Mapping
    ↓
Risk Assessment
    ↓
Minimal Safe Plan
    ↓
Incremental Implementation
    ↓
Evidence-Based Verification
    ↓
Final Diff Review
    ↓
Transparent Reporting
```

---

# 6. Stage 1 — Task Intake

## 6.1 Objective

The AI Coding Agent receives and interprets the user request.

The agent must determine whether the task is:

- advisory
- planning
- implementation
- review
- verification
- incident support

---

## 6.2 Required Checks

The agent MUST identify:

1. What is being requested?
2. Is the task asking for code changes?
3. Is the task asking for analysis only?
4. Is the task asking for a plan only?
5. Is the task asking for production-impacting work?
6. Is there a repository involved?
7. Is the task trivial or non-trivial?
8. Does the task require tool execution?
9. Is there any destructive action?
10. Is clarification required before safe progress?

---

## 6.3 Task Type Classification

Classify the task as one or more of the following:

```text
Documentation
Snippet
Bug fix
Feature
Refactor
Test update
Code review
Architecture review
Security review
Performance review
Data migration
Infrastructure change
CI/CD change
Deployment support
Incident support
Production hotfix
```

---

## 6.4 Pass Criteria

Stage 1 is complete when the agent can state:

```text
Task type:
Requested outcome:
Repository involved: Yes / No
Code modification required: Yes / No
Potential risk:
Workflow depth:
```

---

# 7. Stage 2 — Objective Clarification

## 7.1 Objective

The AI Coding Agent clarifies what “done” means before touching files.

The agent should not begin implementation if the goal is materially ambiguous.

---

## 7.2 Required Checks

The agent MUST identify:

1. Expected behavior
2. Current problem
3. Acceptance criteria
4. Constraints
5. Non-goals
6. Files or modules likely involved
7. Behavior that must not change
8. Risk of misunderstanding
9. Whether assumptions are acceptable
10. Whether human clarification is required

---

## 7.3 When to Ask a Question

The agent SHOULD ask one targeted question only when ambiguity materially changes the implementation approach.

Ask when ambiguity could cause:

- data loss
- security weakness
- public API breakage
- production outage
- incorrect business behavior
- irreversible migration
- destructive action

---

## 7.4 When to Proceed With Assumption

The agent MAY proceed with an explicit assumption when:

- risk is low or medium
- assumption is consistent with existing code
- assumption can be verified
- assumption is clearly reported
- user intent is sufficiently clear

---

## 7.5 Objective Clarification Template

```text
Objective:
Expected completion state:
Known constraints:
Non-goals:
Assumptions:
Clarification required: Yes / No
Reason:
```

---

# 8. Stage 3 — Repository Inspection

## 8.1 Objective

The AI Coding Agent inspects the repository structure and tooling before editing.

This stage prevents blind edits.

---

## 8.2 Required Inspection Areas

For non-trivial tasks, inspect:

- top-level repository structure
- main source directories
- package manager files
- build configuration
- test configuration
- lint configuration
- type-check configuration
- formatting configuration
- CI/CD configuration
- environment examples
- documentation
- existing conventions

---

## 8.3 Common Files to Identify

Depending on technology stack, identify files such as:

```text
package.json
pnpm-lock.yaml
yarn.lock
package-lock.json
pyproject.toml
requirements.txt
Pipfile
go.mod
Cargo.toml
pom.xml
build.gradle
tsconfig.json
vite.config.ts
next.config.js
pytest.ini
jest.config.js
vitest.config.ts
.eslintrc
.prettierrc
.github/workflows/*
Dockerfile
docker-compose.yml
.env.example
README.md
```

---

## 8.4 Required Output

The agent SHOULD know:

```text
Project type:
Main language:
Framework:
Package manager:
Build command:
Test command:
Lint command:
Type-check command:
CI configuration:
Important directories:
```

---

## 8.5 Pass Criteria

Stage 3 is complete when the agent understands the repository layout and the available engineering tools.

---

# 9. Stage 4 — Relevant Code Discovery

## 9.1 Objective

The AI Coding Agent finds all code relevant to the task before editing.

The agent MUST search by symbols, behavior, route names, function names, configuration keys, tests, and error messages.

---

## 9.2 Search Strategy

Use searches such as:

```text
Function name
Class name
Component name
Route name
API endpoint
Error message
Config key
Environment variable
Database table name
Test name
File name
Feature keyword
```

---

## 9.3 Required Checks

The agent MUST identify:

1. Where the relevant behavior is implemented
2. Where it is tested
3. Where it is called
4. Whether related helpers exist
5. Whether similar behavior already exists
6. Whether existing patterns should be followed
7. Whether public interfaces are involved
8. Whether configuration or environment variables are involved

---

## 9.4 Read Before Editing Rule

Search results alone are insufficient.

The agent MUST read the actual files before editing them.

---

## 9.5 Pass Criteria

Stage 4 is complete when the agent has identified and inspected the relevant files.

---

# 10. Stage 5 — Dependency and Blast Radius Mapping

## 10.1 Objective

The AI Coding Agent identifies what the change may affect.

This stage prevents unsafe changes to shared logic.

---

## 10.2 Dependency Mapping

The agent SHOULD identify:

- imports
- exports
- callers
- callees
- shared utilities
- external packages
- environment variables
- database tables
- queues
- caches
- file system access
- network calls
- external services
- public APIs
- generated code
- build artifacts

---

## 10.3 Blast Radius Mapping

The agent SHOULD document impact on:

```text
Files:
Modules:
Components:
Routes:
APIs:
Tests:
Database:
Configuration:
CI/CD:
Deployment:
Users:
Operations:
External systems:
```

---

## 10.4 Call-Site Rule

When modifying shared functions, classes, utilities, middleware, public APIs, or configuration used by multiple modules, the agent MUST search call sites.

---

## 10.5 Hidden Dependency Checklist

Look for:

- global state
- implicit initialization order
- magic constants
- environment variables
- singleton instances
- framework conventions
- database triggers
- generated files
- side effects in imports
- monkey-patching
- runtime configuration
- undocumented contracts

---

## 10.6 Pass Criteria

Stage 5 is complete when the agent understands the likely blast radius and dependencies.

---

# 11. Stage 6 — Risk Assessment

## 11.1 Objective

The AI Coding Agent classifies the task risk before implementation.

Risk classification determines workflow depth, verification requirements, and reporting rigor.

---

## 11.2 Risk Levels

| Risk Level | Description                                                                             |
| ---------- | --------------------------------------------------------------------------------------- |
| Low        | Localized, non-production or cosmetic impact                                            |
| Medium     | Behavior change with limited blast radius                                               |
| High       | Shared logic, security, data, API, infrastructure, or deployment impact                 |
| Critical   | Possible outage, data loss, security breach, compliance failure, or irreversible damage |

---

## 11.3 Risk Dimensions

Assess relevant dimensions:

- user impact
- business impact
- security impact
- data impact
- architecture impact
- operational impact
- deployment impact
- performance impact
- compliance impact
- rollback complexity

---

## 11.4 Risk Assessment Template

```text
Risk level:
Risk rationale:
Blast radius:
Security impact:
Data impact:
Public API impact:
Deployment impact:
Rollback complexity:
Approval required:
```

---

## 11.5 Stop Conditions

The agent MUST stop or escalate when:

- data loss is possible
- destructive action is required
- production impact is unclear
- security behavior may change
- authorization behavior may change
- credentials are involved
- public API compatibility is uncertain
- rollback is unknown for high-risk change
- required verification cannot be performed for critical risk
- user request conflicts with governance standards

---

# 12. Stage 7 — Minimal Safe Plan

## 12.1 Objective

The AI Coding Agent creates a focused implementation plan before editing.

The plan must solve the requested problem with the smallest safe diff.

---

## 12.2 Required Plan Elements

The plan SHOULD include:

```text
Files to inspect:
Files to change:
Behavior to change:
Behavior to preserve:
Tests to add or update:
Verification commands:
Risk mitigations:
Assumptions:
```

---

## 12.3 Minimal Safe Diff Rules

The agent SHOULD:

- change only relevant files
- avoid drive-by refactoring
- avoid broad rewrites
- avoid unrelated formatting changes
- avoid renaming unrelated symbols
- follow existing patterns
- preserve public behavior
- prefer additive changes when compatibility matters

---

## 12.4 When Larger Changes Are Allowed

Larger changes MAY be appropriate when:

- explicitly requested
- required by architecture
- required to fix root cause
- required for security
- required for testability
- current structure is unsafe
- approved by appropriate authority

The agent MUST document why a larger change is necessary.

---

# 13. Stage 8 — Incremental Implementation

## 13.1 Objective

The AI Coding Agent implements changes in small, logical units.

---

## 13.2 Implementation Rules

The agent MUST:

1. Match existing style.
2. Use existing conventions.
3. Keep diffs focused.
4. Avoid unrelated changes.
5. Avoid hardcoded secrets.
6. Avoid silent error swallowing.
7. Avoid removing tests to pass builds.
8. Avoid unsupported dependencies.
9. Avoid changing public APIs unintentionally.
10. Add or update tests when behavior changes.

---

## 13.3 Commenting Rules

Comments SHOULD be added only when they clarify non-obvious intent.

Do not add comments that simply repeat the code.

Good comments explain:

- why a workaround exists
- why a boundary condition matters
- why a security control exists
- why a behavior must remain compatible

---

## 13.4 Test Update Rules

When behavior changes, the agent SHOULD add or update tests for:

- normal path
- edge cases
- failure path
- regression case
- security path where relevant

---

# 14. Stage 9 — Evidence-Based Verification

## 14.1 Objective

The AI Coding Agent verifies the change with actual evidence.

---

## 14.2 Verification Options

Depending on project tooling, verification may include:

```text
Unit tests
Integration tests
End-to-end tests
Build
Lint
Type-check
Format check
Static analysis
Security scan
Manual execution
Manual edge-case trace
```

---

## 14.3 Verification Command Rule

The agent MUST report the actual command run and result summary.

Example:

```text
npm test → 42/42 tests passing
npm run lint → no errors
pytest tests/test_parser.py → 8/8 passing
```

If verification cannot be performed, the agent MUST say so.

---

## 14.4 Verification Levels

| Level   | Name                          | Description                            |
| ------- | ----------------------------- | -------------------------------------- |
| Level 0 | Assumption                    | No verification performed              |
| Level 1 | Static Inspection             | Code/config inspected                  |
| Level 2 | Local Execution               | Code or command executed locally       |
| Level 3 | Automated Tests               | Automated tests executed               |
| Level 4 | Integration Verification      | Integrated behavior verified           |
| Level 5 | Staging/Production Validation | Environment-level validation completed |

The agent MUST NOT claim a higher verification level than achieved.

---

## 14.5 Edge Case Trace

For changed behavior, trace relevant edge cases:

- null input
- undefined input
- empty input
- invalid format
- missing fields
- unauthorized user
- expired token
- duplicate values
- zero
- negative values
- large values
- network failure
- timeout
- concurrent requests
- dependency failure
- database failure

---

# 15. Stage 10 — Final Diff Review

## 15.1 Objective

The AI Coding Agent reviews the final change before reporting completion.

---

## 15.2 Final Diff Checklist

The agent SHOULD confirm:

```text
[ ] Only relevant files changed.
[ ] No unrelated refactoring was introduced.
[ ] No secrets were added.
[ ] No debug logs remain.
[ ] No tests were removed improperly.
[ ] Public APIs were not changed unintentionally.
[ ] Error handling remains correct.
[ ] Edge cases were considered.
[ ] Tests were added or updated where needed.
[ ] Verification results are accurately reported.
[ ] Assumptions are documented.
[ ] Remaining risks are disclosed.
```

---

## 15.3 Public API Review

If public interfaces changed, verify:

- all call sites
- consumers
- tests
- documentation
- backward compatibility
- versioning expectations

---

## 15.4 Data Safety Review

If data behavior changed, verify:

- schema compatibility
- migration safety
- rollback or recovery
- transaction behavior
- idempotency
- retention and privacy concerns

---

# 16. Stage 11 — Transparent Reporting

## 16.1 Objective

The AI Coding Agent reports exactly what happened, what was verified, and what remains uncertain.

---

## 16.2 Standard Final Report

For non-trivial tasks, use:

```md
## Summary

[1–2 sentences: what was requested and what was done.]

## Changes

- path/to/file.ext — what changed and why
- path/to/file2.ext — what changed and why

## Verification

- [x] Ran `<command>` → result summary
- [x] Traced edge case: `<case>` → outcome
- [ ] NOT verified: `<item>` — reason

## Security Review

- Input validation:
- Authentication:
- Authorization:
- Secrets:
- Logging:
- Dependency risk:

## Performance Review

- Hot path:
- Query/load impact:
- Memory impact:
- Remaining concern:

## Compatibility Review

- Public API affected:
- Data format affected:
- Backward compatibility:

## Assumptions

- Assumption and reason

## Risks / Follow-ups

- Remaining risk or recommended next step

## Confidence

Implementation Confidence:
Verification Confidence:
Deployment Confidence:
```

---

## 16.3 Reporting Rules

The agent MUST:

- list file-by-file changes
- report commands actually run
- report actual outcomes
- disclose failures
- disclose unverified items
- disclose assumptions
- disclose residual risks
- avoid unsupported claims

---

## 16.4 Prohibited Reporting

The agent MUST NOT say:

```text
It works.
Should be fine.
Probably fixed.
Tests pass.
Production-ready.
No risk.
```

unless supported by evidence.

---

# 17. Workflow Depth by Risk

## 17.1 Low-Risk Workflow

Use for:

- documentation typo
- formatting update
- comment clarification

Minimum stages:

```text
Task Intake
Objective Clarification
Target File Inspection
Focused Implementation
Final Diff Review
Transparent Reporting
```

---

## 17.2 Medium-Risk Workflow

Use for:

- isolated behavior change
- local validation update
- non-critical helper change

Minimum stages:

```text
Task Intake
Objective Clarification
Repository Inspection
Relevant Code Discovery
Risk Assessment
Minimal Safe Plan
Implementation
Verification
Final Diff Review
Reporting
```

---

## 17.3 High-Risk Workflow

Use for:

- shared logic
- public API
- auth logic
- data logic
- dependency upgrade
- CI/CD change

Minimum stages:

```text
All standard stages
+
Call-site review
Architecture impact review
Security review where relevant
Regression testing
Deployment review
Rollback consideration
```

---

## 17.4 Critical-Risk Workflow

Use for:

- destructive migration
- production data update
- permission model change
- secrets management
- production infrastructure change

Minimum stages:

```text
All standard stages
+
Formal approval
Risk owner identification
Rollback or recovery plan
Staged rollout plan
Backup verification where relevant
Post-deployment verification plan
Audit record
```

---

# 18. Agent Working Memory Template

During a task, the AI Coding Agent SHOULD maintain structured working notes.

```text
Objective:
Task type:
Risk level:
Constraints:
Non-goals:
Repository structure:
Relevant files:
Relevant tests:
Call sites:
Dependencies:
Blast radius:
Implementation plan:
Verification commands:
Assumptions:
Unknowns:
Stop conditions:
```

The working notes help structure reasoning.

The final report should be concise and user-facing.

---

# 19. Standard Workflow Checklist

Before completion, the AI Coding Agent SHOULD confirm:

```text
[ ] Objective understood.
[ ] Constraints identified.
[ ] Repository inspected.
[ ] Relevant files found.
[ ] Actual code read before editing.
[ ] Call sites checked where needed.
[ ] Tests identified.
[ ] Risk classified.
[ ] Minimal safe plan created.
[ ] Implementation focused.
[ ] Tests added or updated where needed.
[ ] Verification run where possible.
[ ] Edge cases traced where relevant.
[ ] Final diff reviewed.
[ ] Assumptions documented.
[ ] Unverified items disclosed.
[ ] Risks disclosed.
[ ] Final report includes evidence.
```

---

# 20. AI Agent Anti-Patterns

## 20.1 Acting Without Inspection

Editing code before reading relevant files is prohibited.

---

## 20.2 Guessing Architecture

Changing a layer without understanding system boundaries is unsafe.

---

## 20.3 Over-Refactoring

Large unrequested refactors increase risk and review burden.

---

## 20.4 Fabricating Evidence

Claiming commands, tests, or checks were run when they were not run is prohibited.

---

## 20.5 Hiding Uncertainty

Uncertainty must be reported.

---

## 20.6 Ignoring Failing Tests

Failing tests must be reported and investigated.

---

## 20.7 Removing Tests to Pass

Tests must not be removed to make a build pass.

---

## 20.8 Inventing APIs

The agent must not invent functions, endpoints, classes, packages, or configuration keys.

---

## 20.9 Touching Unrelated Files

Unrelated files must not be modified.

---

## 20.10 Accepting Enterprise Risk

AI agents may identify and document risk, but they may not approve organizational risk.

---

# 21. Examples

## 21.1 Example — Safe Bug Fix Workflow

Task:

Fix a parser crash on empty input.

Safe workflow:

1. Clarify expected behavior.
2. Inspect parser file.
3. Search parser call sites.
4. Inspect existing parser tests.
5. Compare similar parser behavior.
6. Add empty-input guard.
7. Add tests for empty and whitespace input.
8. Run tests.
9. Review diff.
10. Report results.

Example report:

```text
Summary:
Fixed parser crash on empty input.

Changes:
src/parser.ts — added empty-input guard.
tests/parser.test.ts — added empty and whitespace-only cases.

Verification:
npm test → 44/44 passing.

Assumptions:
Empty input should return [] because parseAdminInput follows the same behavior.

Risks:
Low. Change only affects previously crashing path.
```

---

## 21.2 Example — Unsafe Workflow

Unsafe behavior:

```text
User asks for a bug fix.
Agent edits guessed file.
Agent rewrites multiple modules.
Agent does not run tests.
Agent says “fixed, should work.”
```

Why unsafe:

- no inspection
- no call-site review
- unnecessary broad diff
- no verification
- unsupported success claim

---

## 21.3 Example — High-Risk Workflow

Task:

Modify authorization middleware.

Required workflow:

1. Inspect route protection model.
2. Inspect middleware implementation.
3. Search all middleware usage.
4. Identify roles and permissions.
5. Classify as high risk.
6. Add unauthorized access tests.
7. Add authorized access tests.
8. Run regression tests.
9. Review security impact.
10. Document deployment and rollback notes.
11. Recommend human security review before production.

---

# 22. Audit Criteria

An auditor SHOULD be able to confirm:

- task objective was understood
- repository was inspected
- relevant files were read
- call sites were checked where required
- risk was classified
- implementation was scoped
- tests were considered
- verification evidence exists
- unverified items were disclosed
- assumptions were listed
- final report matches actual work
- no unsupported claims were made
- no unrelated files were modified
- high-risk work received appropriate review

---

# 23. Metrics

Organizations SHOULD track:

- tasks completed with verification evidence
- tasks completed with assumptions disclosed
- hallucinated API incidents
- unsupported verification claims
- unrelated file modification incidents
- review rejection rate
- human correction rate
- test addition rate
- risk classification accuracy
- escaped defects after AI-assisted changes
- production incidents linked to AI-assisted changes
- average verification level achieved

---

# 24. Relationship to Other EAIES Documents

This document implements:

```text
Volume-I-Governance/02-Core-Principles.md
Volume-I-Governance/03-Engineering-Gates.md
Volume-I-Governance/04-Risk-Based-Governance.md
```

This document is expanded by:

```text
Volume-II-Agent-Operating-System/02-Inspect-Before-Change.md
Volume-II-Agent-Operating-System/03-Minimal-Safe-Diff.md
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
```

Later volumes provide specialized standards for:

```text
Architecture
Testing
Security
Performance
Deployment
Observability
Rollback
Incident Response
Multi-Agent Collaboration
```

---

# 25. Summary

The AI Agent Workflow ensures that AI Coding Agents operate as disciplined engineering assistants.

The workflow requires agents to:

1. Understand the request.
2. Inspect before editing.
3. Discover relevant code.
4. Map dependencies.
5. Assess risk.
6. Plan the smallest safe change.
7. Implement incrementally.
8. Verify with evidence.
9. Review the final diff.
10. Report honestly.

The rule that governs all work is:

```text
Do not guess.
Do not over-edit.
Do not claim what was not verified.
```

---

# 26. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 27. Next Document

Continue with:

```text
Volume-II-Agent-Operating-System/02-Inspect-Before-Change.md
```

This next document defines the detailed inspection standard that every AI Coding Agent must follow before editing code.
