# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume II — AI Agent Operating System

# Chapter 3 — Minimal Safe Diff

---

## Document Metadata

| Field             | Value                                                                                       |
| ----------------- | ------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-AOS-003                                                                               |
| Document Name     | Minimal Safe Diff                                                                           |
| Version           | 3.0 Draft                                                                                   |
| Status            | Normative                                                                                   |
| Classification    | Enterprise Engineering Standard                                                             |
| Owner             | Engineering Governance Board                                                                |
| Review Cycle      | Quarterly                                                                                   |
| Applies To        | AI Coding Agents, Human Engineers, Engineering Teams                                        |
| Related Documents | EAIES-AOS-README, EAIES-AOS-001, EAIES-AOS-002, EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004 |

---

# 1. Executive Summary

This document defines the **Minimal Safe Diff** standard for AI-assisted software engineering.

A Minimal Safe Diff is the smallest focused change that correctly satisfies the task objective while preserving safety, readability, maintainability, compatibility, and auditability.

AI Coding Agents often create unnecessary risk by rewriting too much, refactoring unrelated code, changing formatting broadly, renaming symbols unnecessarily, or modifying files outside the requested scope.

This standard prevents that behavior.

The central rule is:

```text
Change only what is necessary.
Preserve everything else.
```

A change is not safer because it is larger.

A change is safer when it is:

- focused
- justified
- testable
- reviewable
- reversible
- compatible
- verified

---

# 2. Purpose

The purpose of this document is to define how AI Coding Agents should plan and implement the smallest safe change.

This standard helps prevent:

- unnecessary file changes
- unrequested refactoring
- broad rewrites
- accidental public API changes
- formatting churn
- hidden behavior changes
- review overload
- regression risk
- merge conflicts
- difficult rollbacks
- unauditable implementation decisions

Minimal Safe Diff does not mean doing incomplete work.

It means solving the actual problem without expanding risk unnecessarily.

---

# 3. Scope

This document applies whenever an AI Coding Agent or human engineer:

- edits existing code
- adds new code
- fixes a bug
- implements a feature
- refactors code
- updates tests
- modifies configuration
- updates dependencies
- changes build logic
- modifies CI/CD
- changes infrastructure code
- modifies database logic
- modifies public APIs
- changes security-sensitive behavior

This document applies to all languages, frameworks, repository types, and AI coding tools.

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword    | Meaning                                                           |
| ---------- | ----------------------------------------------------------------- |
| MUST       | Mandatory requirement                                             |
| MUST NOT   | Strict prohibition                                                |
| SHALL      | Enterprise-level mandatory requirement                            |
| SHALL NOT  | Enterprise-level prohibition                                      |
| SHOULD     | Strong recommendation                                             |
| SHOULD NOT | Strong recommendation against                                     |
| MAY        | Optional practice                                                 |
| DIFF       | The set of changes made to files                                  |
| MINIMAL    | No unnecessary change included                                    |
| SAFE       | Does not introduce avoidable risk                                 |
| COMPATIBLE | Preserves expected existing behavior unless change is intentional |
| REVERSIBLE | Can be rolled back or recovered from safely                       |
| AUDITABLE  | Clear enough to review and explain                                |

AI Coding Agents MUST distinguish between required changes, optional improvements, assumptions, and unrelated changes.

---

# 5. Definitions

## 5.1 Diff

A diff is the set of file changes produced by an engineering task.

A diff may include:

- added lines
- removed lines
- modified lines
- renamed files
- moved files
- new files
- deleted files
- dependency updates
- generated artifacts
- configuration changes

---

## 5.2 Minimal Safe Diff

A Minimal Safe Diff is the smallest practical change that:

- satisfies the task objective
- preserves existing behavior except where change is required
- avoids unrelated refactoring
- avoids unnecessary formatting changes
- avoids changing public interfaces unless required
- avoids expanding blast radius
- can be tested and reviewed
- can be explained clearly

---

## 5.3 Drive-By Refactoring

Drive-by refactoring is any refactor performed while working on a task, even though the refactor was not required to complete the task safely.

Examples:

- renaming unrelated functions
- reorganizing files
- changing style broadly
- rewriting working modules
- changing architecture without approval
- replacing libraries without need
- changing data models unnecessarily

Drive-by refactoring is prohibited unless explicitly justified and approved.

---

## 5.4 Scope Creep

Scope creep occurs when the implementation expands beyond the requested objective.

Examples:

- fixing unrelated bugs
- adding new features
- changing UI copy not related to task
- modifying unrelated tests
- upgrading unrelated dependencies
- changing project structure unnecessarily

---

## 5.5 Compatibility

Compatibility means existing consumers, users, tests, APIs, data formats, and operational processes continue to work unless the requested change intentionally modifies them.

Compatibility includes:

- public API compatibility
- database compatibility
- configuration compatibility
- serialized data compatibility
- CLI compatibility
- test compatibility
- deployment compatibility

---

# 6. Core Rule

The AI Coding Agent MUST implement the smallest safe change that solves the actual problem.

This means:

```text
Do not rewrite when a local fix is enough.
Do not refactor when a focused change is enough.
Do not rename when behavior change is enough.
Do not reformat when logic change is enough.
Do not change public contracts unless required.
Do not touch unrelated files.
```

---

# 7. Minimal Safe Diff Principles

## 7.1 Solve the Requested Problem

The diff MUST directly map to the requested objective.

Every changed file should answer:

```text
Why was this file changed?
How does this change support the task objective?
What risk does this change introduce or reduce?
```

If a file cannot answer these questions, it probably should not be changed.

---

## 7.2 Preserve Existing Behavior

Existing behavior SHOULD be preserved unless the task explicitly requires changing it.

Preserve:

- function signatures
- public API responses
- error behavior
- validation behavior
- data formats
- database schema
- configuration keys
- CLI arguments
- event names
- queue names
- logging semantics
- security controls

---

## 7.3 Avoid Unrelated Refactoring

The agent MUST NOT refactor unrelated code while solving a task.

Refactoring MAY be done only when:

- explicitly requested
- required to fix the issue safely
- required for testability
- required for security
- approved by the user or technical owner
- documented in the final report

---

## 7.4 Reduce Review Burden

A good diff is easy to review.

The diff SHOULD make it easy for reviewers to see:

- what changed
- why it changed
- what behavior changed
- what behavior stayed the same
- what tests were added
- what risks remain

---

## 7.5 Prefer Additive Changes for Compatibility

When backward compatibility matters, prefer additive changes.

Examples:

- add optional parameter instead of changing required parameter
- add new function instead of changing existing behavior
- add new config key while preserving old key
- add compatibility wrapper
- support old and new data formats during transition
- introduce feature flag

---

## 7.6 Avoid Formatting Churn

Formatting changes SHOULD be limited to touched lines unless the task is specifically formatting-related.

Formatting churn creates:

- noisy diffs
- merge conflicts
- review difficulty
- hidden behavior changes
- audit difficulty

---

## 7.7 Preserve Auditability

The diff should be explainable.

A reviewer should be able to understand the change from:

- file diff
- tests
- commit message
- final report
- linked issue or task

If the change cannot be explained simply, it may be too broad or insufficiently inspected.

---

# 8. Minimal Safe Diff Workflow

The Minimal Safe Diff workflow contains eight steps.

```text
Step 1 — Confirm Objective
Step 2 — Identify Required Behavior Change
Step 3 — Identify Required Files
Step 4 — Exclude Unrelated Work
Step 5 — Choose the Smallest Safe Approach
Step 6 — Implement Incrementally
Step 7 — Review Diff Scope
Step 8 — Justify Every Changed File
```

Workflow diagram:

```text
Objective
    ↓
Required Behavior Change
    ↓
Required Files
    ↓
Exclude Unrelated Work
    ↓
Smallest Safe Approach
    ↓
Incremental Implementation
    ↓
Diff Scope Review
    ↓
File-by-File Justification
```

---

# 9. Step 1 — Confirm Objective

## 9.1 Objective

Before implementing, the AI Coding Agent MUST understand what change is actually required.

---

## 9.2 Required Questions

The agent SHOULD answer:

```text
What problem must be solved?
What behavior must change?
What behavior must remain unchanged?
What files are likely required?
What files are not required?
What is out of scope?
```

---

## 9.3 Objective Template

```text
Objective:
Required behavior change:
Behavior to preserve:
Non-goals:
Known constraints:
Risk level:
```

---

# 10. Step 2 — Identify Required Behavior Change

## 10.1 Objective

The agent must identify the smallest behavior change that satisfies the task.

---

## 10.2 Behavior Change Categories

Classify the change as one or more of:

```text
No behavior change
Bug fix
Validation change
Error handling change
API response change
UI behavior change
Business rule change
Data processing change
Security behavior change
Performance behavior change
Operational behavior change
Test behavior change
Configuration behavior change
```

---

## 10.3 No Behavior Change

Examples:

- documentation update
- comment correction
- test description rename
- formatting-only change

Minimal diff rule:

- touch only the target file
- avoid code changes
- avoid unrelated documentation changes

---

## 10.4 Bug Fix

Minimal diff rule:

- fix the failing path
- preserve working paths
- add regression test
- avoid broad redesign unless root cause requires it

---

## 10.5 Feature Change

Minimal diff rule:

- add only the requested capability
- preserve existing behavior
- include tests for new behavior
- avoid speculative features

---

## 10.6 Refactor

Minimal diff rule:

- refactor only the approved scope
- preserve behavior
- run regression tests
- avoid mixing refactor with unrelated feature work

---

# 11. Step 3 — Identify Required Files

## 11.1 Objective

The agent must identify the minimum set of files that need to change.

---

## 11.2 File Classification

Classify files as:

| Category      | Meaning                                     |
| ------------- | ------------------------------------------- |
| Required      | Must change to satisfy objective            |
| Test Required | Must change to verify behavior              |
| Optional      | Could improve quality but not required      |
| Unrelated     | Should not change                           |
| Generated     | Should only change through source generator |
| Risky         | Requires additional review                  |

---

## 11.3 Required File Questions

For each file, ask:

```text
Is this file directly required?
Is this file needed for tests?
Is this file generated?
Is this file shared?
Is this file public-facing?
Is this file security-sensitive?
Is this file data-sensitive?
Could this file be left unchanged?
```

---

## 11.4 File Selection Template

```text
File Selection

Required source files:
Required test files:
Required config files:
Optional files excluded:
Generated files:
Unrelated files to avoid:
Risk notes:
```

---

# 12. Step 4 — Exclude Unrelated Work

## 12.1 Objective

The agent must actively exclude work that is not part of the task.

---

## 12.2 Common Unrelated Work

The agent SHOULD avoid:

- changing unrelated formatting
- renaming unrelated variables
- rewriting working code
- changing unrelated tests
- upgrading unrelated dependencies
- restructuring folders
- changing UI text not related to task
- changing build settings unnecessarily
- changing CI/CD without need
- changing architecture without approval
- adding speculative utilities
- adding unused abstractions

---

## 12.3 Non-Goal Template

```text
Non-goals

This task will not:
- refactor unrelated modules
- change public API contracts unless required
- change database schema unless required
- change deployment configuration unless required
- update dependencies unless required
- modify unrelated tests
```

---

# 13. Step 5 — Choose the Smallest Safe Approach

## 13.1 Objective

The agent must select the approach that solves the issue with the least safe scope.

---

## 13.2 Approach Comparison

When multiple approaches exist, compare:

| Approach             | Scope      | Risk          | Verification | Compatibility | Recommendation                  |
| -------------------- | ---------- | ------------- | ------------ | ------------- | ------------------------------- |
| Local fix            | Small      | Low           | Easy         | High          | Preferred when sufficient       |
| Shared helper change | Medium     | Medium/High   | Moderate     | Depends       | Use if duplication risk matters |
| Architecture change  | Large      | High          | Hard         | Depends       | Use only if required            |
| Rewrite              | Very large | High/Critical | Hard         | Risky         | Avoid unless approved           |

---

## 13.3 Preferred Order

Use this preference order:

```text
1. Local targeted fix
2. Additive helper or guard
3. Small shared utility update with call-site review
4. Controlled refactor with tests
5. Architecture change with approval
6. Rewrite only when explicitly required
```

---

## 13.4 Decision Template

```text
Approach considered:
Chosen approach:
Why this is the smallest safe approach:
Alternatives rejected:
Risk tradeoff:
Compatibility impact:
Verification plan:
```

---

# 14. Step 6 — Implement Incrementally

## 14.1 Objective

The agent should implement one logical change at a time.

---

## 14.2 Incremental Implementation Rules

The agent MUST:

- change source and tests in logical units
- avoid mixing unrelated changes
- avoid large blind edits
- keep code reviewable
- preserve style
- avoid unnecessary abstractions
- avoid deleting code without understanding it
- avoid modifying generated files directly unless appropriate

---

## 14.3 Logical Units

Examples of logical units:

```text
Add input guard
Add regression test
Update error message
Update one config key
Add one helper function
Update one call site
Add one feature flag
```

Avoid combining:

```text
Bug fix + unrelated refactor
Feature + dependency upgrade
Test addition + broad formatting
Security change + UI redesign
Migration + architecture rewrite
```

---

# 15. Step 7 — Review Diff Scope

## 15.1 Objective

Before finalizing, the agent must review whether the diff stayed minimal and safe.

---

## 15.2 Diff Scope Checklist

```text
[ ] Every changed file is required.
[ ] Every changed line supports the objective.
[ ] No unrelated refactoring was introduced.
[ ] No broad formatting churn occurred.
[ ] No public API changed unintentionally.
[ ] No security control was weakened.
[ ] No test was removed to make the build pass.
[ ] No generated file was edited incorrectly.
[ ] No debug logs were left behind.
[ ] No secrets were added.
[ ] No speculative feature was added.
[ ] No architecture change was made without need.
```

---

## 15.3 Diff Noise Review

Check for:

- whitespace-only changes
- import reordering unrelated to task
- automatic formatter changes across entire file
- renamed variables unrelated to task
- unrelated comment changes
- deleted code not connected to objective
- changed snapshots unrelated to behavior

Diff noise SHOULD be reverted unless justified.

---

# 16. Step 8 — Justify Every Changed File

## 16.1 Objective

The agent must be able to explain why each changed file is necessary.

---

## 16.2 File Justification Template

```text
File:
Change:
Reason:
Task relationship:
Risk:
Verification:
```

---

## 16.3 Final Report Requirement

The final report SHOULD include file-by-file changes.

Example:

```text
src/utils/parser.ts — added empty-input guard to prevent crash.
tests/parser.test.ts — added regression tests for empty and whitespace-only input.
```

Bad:

```text
Updated files.
```

---

# 17. Public API Compatibility

## 17.1 Objective

The agent must preserve public contracts unless changing them is explicitly required.

---

## 17.2 Public Interface Types

Public interfaces may include:

- REST endpoints
- GraphQL schemas
- RPC methods
- SDK methods
- exported packages
- CLI commands
- database schemas
- event payloads
- queue messages
- configuration keys
- environment variables
- serialized file formats
- webhooks
- plugin APIs

---

## 17.3 Public API Rules

The agent MUST NOT change public interfaces without:

- identifying consumers
- checking call sites
- reviewing tests
- documenting compatibility impact
- updating relevant documentation
- adding migration guidance where needed
- obtaining approval for high-risk changes

---

## 17.4 Backward-Compatible Strategies

Prefer:

- optional fields
- default values
- new endpoint version
- compatibility wrapper
- deprecation period
- feature flag
- adapter layer
- dual-read or dual-write migration
- schema versioning

---

# 18. Data Compatibility

## 18.1 Objective

The agent must avoid unintended data incompatibility.

---

## 18.2 Data Compatibility Risks

Data changes may affect:

- database schema
- migrations
- serialized JSON
- cached data
- file formats
- queue payloads
- event payloads
- API responses
- analytics data
- audit logs
- backups
- exports
- imports

---

## 18.3 Data Safety Rules

The agent MUST NOT:

- delete fields without migration plan
- change meaning of existing fields silently
- introduce irreversible transformations without approval
- change primary keys casually
- modify audit records without policy
- weaken data validation
- create data loss paths
- ignore rollback or recovery

---

## 18.4 Safer Data Change Patterns

Use:

- additive schema changes
- nullable fields during transition
- backfill scripts with dry run
- dual-read strategy
- dual-write strategy
- migration flags
- versioned payloads
- reversible migrations where possible
- backups before destructive operations

---

# 19. Security-Sensitive Diff Control

## 19.1 Objective

Security-sensitive code requires stricter diff discipline.

---

## 19.2 Security-Sensitive Areas

Security-sensitive areas include:

- authentication
- authorization
- session handling
- token validation
- password logic
- encryption
- secret management
- input validation
- output encoding
- command execution
- file upload
- file path handling
- database query construction
- logging of sensitive data
- dependency upgrades
- AI prompt handling
- model tool execution

---

## 19.3 Security Diff Rules

The agent MUST:

- avoid weakening validation
- avoid broad auth refactors without review
- avoid logging secrets
- avoid hardcoded credentials
- avoid unsafe default permissions
- avoid silently changing role logic
- add regression tests for access control changes
- report remaining security uncertainty

---

# 20. Test Diff Control

## 20.1 Objective

Test changes must support the behavior change and must not hide failures.

---

## 20.2 Test Rules

The agent MUST NOT:

- remove failing tests merely to pass builds
- weaken assertions without justification
- delete edge-case coverage
- update snapshots blindly
- mark tests skipped without reason
- reduce test scope to hide bugs

---

## 20.3 Acceptable Test Changes

Test changes are acceptable when:

- new behavior is intentionally changed
- test expectation was outdated
- test was incorrect and evidence supports correction
- new regression tests are added
- edge cases are added
- test setup is updated for legitimate reason

---

## 20.4 Test Change Report

When tests are changed, report:

```text
Test file:
What changed:
Why changed:
Behavior verified:
Risk:
```

---

# 21. Dependency Diff Control

## 21.1 Objective

Dependency changes often have broad hidden blast radius.

---

## 21.2 Dependency Change Rules

The agent SHOULD NOT update dependencies unless:

- explicitly requested
- required for the task
- required for security
- required for compatibility
- required by build failure investigation

---

## 21.3 Required Checks

For dependency changes, inspect:

- package manager files
- lock files
- dependency usage
- changelog or migration notes where available
- tests affected
- security advisories where relevant
- build and runtime compatibility

---

## 21.4 Dependency Diff Reporting

Report:

```text
Dependency changed:
Old version:
New version:
Reason:
Breaking change review:
Tests run:
Remaining risk:
```

---

# 22. Generated File Control

## 22.1 Objective

Generated files must be handled carefully.

---

## 22.2 Generated File Examples

Generated files may include:

- API clients
- schema outputs
- ORM generated files
- protobuf outputs
- OpenAPI outputs
- GraphQL generated types
- build artifacts
- compiled assets
- lock files
- snapshot files

---

## 22.3 Generated File Rules

The agent SHOULD determine whether a file is generated before editing.

Generated files SHOULD usually be changed by modifying the source input and regenerating.

The agent MUST NOT edit generated files directly unless:

- generation source is unavailable
- direct edit is explicitly required
- the reason is documented
- verification is performed

---

# 23. Refactoring Rules

## 23.1 Objective

Refactoring must improve structure without changing behavior.

---

## 23.2 Refactoring Requirements

Before refactoring, the agent MUST:

- define refactor scope
- inspect call sites
- confirm expected behavior
- identify tests
- preserve public contracts
- verify behavior after refactor

---

## 23.3 Refactoring Must Not Hide Feature Work

Do not mix large refactor with feature change unless necessary.

Preferred split:

```text
Change 1 — Behavior-preserving refactor
Change 2 — Feature or bug fix
```

This makes review easier and rollback safer.

---

## 23.4 Refactor Report

Report:

```text
Refactor scope:
Behavior intended to remain unchanged:
Files affected:
Tests run:
Compatibility concerns:
```

---

# 24. Minimal Safe Diff by Risk Level

## 24.1 Low-Risk Changes

Examples:

- documentation typo
- comment correction
- formatting in one file

Diff expectation:

- one or few files
- no behavior change
- no dependency change
- no public API change

---

## 24.2 Medium-Risk Changes

Examples:

- local bug fix
- validation change
- isolated component change

Diff expectation:

- source file plus tests
- limited call-site impact
- focused behavior change
- clear verification

---

## 24.3 High-Risk Changes

Examples:

- shared utility
- public API
- auth logic
- data access
- CI/CD

Diff expectation:

- justified file list
- call-site review
- tests or regression coverage
- security/data/deployment review where relevant
- no unrelated improvements

---

## 24.4 Critical-Risk Changes

Examples:

- destructive migration
- permission model change
- production infrastructure change

Diff expectation:

- formal plan
- approval
- rollback or recovery
- staged deployment
- audit record
- no opportunistic unrelated edits

---

# 25. Minimal Safe Diff Checklist

Before finalizing, the agent SHOULD complete:

```text
[ ] I can explain why every changed file was necessary.
[ ] I can explain why every behavior change was necessary.
[ ] I avoided unrelated refactoring.
[ ] I avoided broad formatting changes.
[ ] I preserved public APIs unless intentionally changed.
[ ] I checked call sites for shared logic.
[ ] I added or updated tests where behavior changed.
[ ] I did not remove tests to make builds pass.
[ ] I did not hardcode secrets.
[ ] I did not weaken security controls.
[ ] I did not introduce unnecessary dependencies.
[ ] I did not edit generated files without reason.
[ ] I documented assumptions.
[ ] I documented residual risks.
[ ] I reported verification evidence.
```

---

# 26. Minimal Safe Diff Anti-Patterns

## 26.1 Broad Rewrite for Local Bug

Bad:

```text
A function crashes on empty input.
Agent rewrites the entire parser module.
```

Good:

```text
Add a focused empty-input guard and regression tests.
```

---

## 26.2 Drive-By Refactor

Bad:

```text
While fixing validation, agent renames unrelated helpers and reorganizes imports across the module.
```

Good:

```text
Fix only validation logic and update relevant tests.
```

---

## 26.3 Formatting Churn

Bad:

```text
One-line bug fix causes entire file to be reformatted.
```

Good:

```text
Limit formatting to touched lines unless formatting task was requested.
```

---

## 26.4 Snapshot Blind Update

Bad:

```text
Update all snapshots without reviewing why they changed.
```

Good:

```text
Inspect snapshot diffs and update only intentional behavior changes.
```

---

## 26.5 Unnecessary Abstraction

Bad:

```text
Create a generic framework for one simple condition.
```

Good:

```text
Use a direct clear guard until reuse is proven.
```

---

## 26.6 Public API Break Without Approval

Bad:

```text
Rename response field used by clients without compatibility plan.
```

Good:

```text
Add new field, preserve old field during migration, document deprecation.
```

---

## 26.7 Test Weakening

Bad:

```text
Change assertion from exact result to "toBeTruthy()" to make test pass.
```

Good:

```text
Fix implementation or update expected result only if behavior intentionally changed.
```

---

# 27. Examples

## 27.1 Example — Minimal Safe Bug Fix

Task:

Fix crash when `parseUserInput()` receives an empty string.

Minimal safe change:

```text
src/utils/parser.ts — add empty string guard.
tests/parser.test.ts — add regression tests for empty string and whitespace-only input.
```

Not minimal:

```text
Rewrite parser architecture.
Rename parseUserInput().
Change all parser call sites unnecessarily.
Reformat parser module.
```

---

## 27.2 Example — Safe Feature Addition

Task:

Add optional phone number field to user profile.

Minimal safe change:

```text
Add optional field.
Preserve existing required fields.
Add validation only for provided phone number.
Add tests for absent, valid, and invalid phone number.
Avoid changing existing profile response shape except additive field.
```

Risk notes:

- public API response may be affected
- compatibility should be checked
- clients should tolerate optional field

---

## 27.3 Example — Unsafe Refactor Mixed With Fix

Task:

Fix incorrect date formatting.

Unsafe diff:

```text
Change date formatter.
Rewrite localization module.
Change timezone handling.
Rename date helpers.
Update unrelated UI snapshots.
```

Safer diff:

```text
Fix specific date format logic.
Add regression test for affected date.
Document timezone assumption if relevant.
Leave localization refactor as separate task.
```

---

## 27.4 Example — Dependency Update

Task:

Fix security vulnerability in dependency.

Minimal safe approach:

```text
Update only affected dependency.
Review changelog.
Run tests.
Run build.
Report breaking-change review.
Avoid unrelated dependency upgrades.
```

Unsafe approach:

```text
Update all dependencies at once without review.
```

---

# 28. Diff Review Evidence

Final reports SHOULD include evidence that the diff remained focused.

Example:

```text
Diff Scope Review:
- Changed 2 files: parser implementation and parser tests.
- No public API signatures changed.
- No unrelated files modified.
- No dependency changes.
- Added regression coverage for the failing path.
```

For high-risk tasks:

```text
Diff Scope Review:
- Changed auth middleware and auth regression tests only.
- Inspected all protected route call sites.
- No role names or permission schema changed.
- Deployment risk remains because middleware affects all protected routes.
```

---

# 29. Metrics

Organizations SHOULD track Minimal Safe Diff quality using:

- average files changed per task
- unrelated file modification rate
- drive-by refactor incidents
- broad formatting churn incidents
- public API break incidents
- rollback frequency
- review rejection rate
- diff size by risk level
- test-to-source change ratio
- generated file direct edit incidents
- dependency upgrade scope incidents
- AI over-editing rate

---

# 30. Audit Criteria

An auditor SHOULD be able to confirm:

- the task objective was documented
- changed files map to the objective
- unrelated changes were avoided
- public API changes were intentional
- tests support behavior changes
- no tests were removed improperly
- no secrets were added
- no unnecessary dependencies were introduced
- generated files were handled appropriately
- broad refactoring was justified or avoided
- final report includes file-by-file justification
- verification evidence supports the changed scope

---

# 31. Relationship to Other EAIES Documents

This document builds on:

```text
Volume-II-Agent-Operating-System/01-Agent-Workflow.md
Volume-II-Agent-Operating-System/02-Inspect-Before-Change.md
```

It operationalizes the principles defined in:

```text
Volume-I-Governance/02-Core-Principles.md
Volume-I-Governance/03-Engineering-Gates.md
Volume-I-Governance/04-Risk-Based-Governance.md
```

It is followed by:

```text
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
```

Later volumes expand specialized requirements for:

```text
Architecture Review
Code Modification Policy
Testing Standard
Secure Coding
Deployment Safety
Rollback Planning
Observability
Multi-Agent Collaboration
```

---

# 32. Summary

Minimal Safe Diff is the discipline of solving the requested problem without expanding risk unnecessarily.

The essential rules are:

```text
Change only what is necessary.
Preserve existing behavior unless change is required.
Avoid unrelated refactoring.
Avoid broad formatting churn.
Justify every changed file.
Verify the changed behavior.
Report honestly.
```

A small correct diff is easier to review, test, deploy, roll back, and audit.

AI Coding Agents MUST prefer focused, reversible, evidence-supported changes over broad, speculative rewrites.

---

# 33. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 34. Next Document

Continue with:

```text
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
```

This next document defines how AI Coding Agents must verify work with real evidence before claiming completion.
