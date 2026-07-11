# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume III — Enterprise Software Engineering Standards

# Chapter 2 — Code Modification Policy

---

## Document Metadata

| Field             | Value                                                                                                                  |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-ENG-002                                                                                                          |
| Document Name     | Code Modification Policy                                                                                               |
| Version           | 3.0 Draft                                                                                                              |
| Status            | Normative                                                                                                              |
| Classification    | Enterprise Engineering Standard                                                                                        |
| Owner             | Engineering Governance Board                                                                                           |
| Review Cycle      | Quarterly                                                                                                              |
| Applies To        | AI Coding Agents, Software Engineers, Technical Leads, Code Reviewers, QA Engineers                                    |
| Related Documents | EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-001, EAIES-AOS-002, EAIES-AOS-003, EAIES-AOS-004, EAIES-ENG-001 |

---

# 1. Executive Summary

This document defines the enterprise policy for safely modifying code, tests, configuration, dependencies, generated files, and public interfaces.

AI Coding Agents and human engineers MUST treat every code change as a risk-bearing engineering action.

A code modification is acceptable only when it is:

* necessary
* inspected
* scoped
* understandable
* reviewable
* testable
* compatible
* secure
* maintainable
* verified with evidence

The central rule is:

```text
Modify code intentionally.
Do not modify code accidentally.
Do not modify code without evidence.
```

This policy prevents unsafe AI-generated changes such as broad rewrites, hidden behavior changes, fabricated APIs, unnecessary dependency updates, unreviewed public contract changes, and weakened tests.

---

# 2. Purpose

The purpose of this policy is to ensure that all code modifications are performed safely and consistently across enterprise engineering work.

This document helps prevent:

* unplanned behavior changes
* unrelated file edits
* unsafe refactoring
* public API breakage
* data compatibility issues
* secret exposure
* weakened security controls
* test weakening
* dependency drift
* generated file corruption
* review confusion
* audit gaps
* production regressions

This policy applies equally to code written by humans and code generated or edited by AI Coding Agents.

---

# 3. Scope

This policy applies to modifications involving:

* source code
* test code
* configuration files
* build scripts
* CI/CD workflows
* infrastructure-as-code
* dependency files
* lock files
* generated code
* database migrations
* API schemas
* documentation connected to code behavior
* scripts
* environment examples
* public interfaces
* internal shared libraries

This policy applies to all repository types, programming languages, frameworks, deployment models, and AI coding tools.

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword         | Meaning                                                        |
| --------------- | -------------------------------------------------------------- |
| MUST            | Mandatory requirement                                          |
| MUST NOT        | Strict prohibition                                             |
| SHALL           | Enterprise-level mandatory requirement                         |
| SHALL NOT       | Enterprise-level prohibition                                   |
| SHOULD          | Strong recommendation                                          |
| SHOULD NOT      | Strong recommendation against                                  |
| MAY             | Optional practice                                              |
| MODIFICATION    | Any change to repository content                               |
| PUBLIC CONTRACT | Any interface relied upon by users, clients, systems, or teams |
| GENERATED FILE  | File produced by tooling from a source definition              |
| BEHAVIOR CHANGE | Any change that affects runtime behavior or observable output  |
| COMPATIBILITY   | Ability of existing consumers to continue working              |
| REVIEWABLE      | Easy to inspect, understand, and verify                        |

AI Coding Agents MUST distinguish between intentional changes, accidental changes, assumptions, unknowns, and unverified items.

---

# 5. Definitions

## 5.1 Code Modification

A code modification is any change to source code, tests, configuration, infrastructure, scripts, dependencies, or generated artifacts.

Examples:

* editing a function
* adding a class
* changing validation logic
* updating a test
* modifying package dependencies
* changing environment configuration
* changing CI workflow
* adding a database migration
* updating an API schema
* modifying generated types

---

## 5.2 Behavior Change

A behavior change is any change that affects what the system does.

Examples:

* different API response
* different validation result
* different error message
* different database query
* different permission decision
* different UI behavior
* different retry behavior
* different logging behavior
* different deployment behavior

Behavior changes SHOULD be tested and reported.

---

## 5.3 Public Contract

A public contract is any interface or behavior relied upon by another party.

Examples:

* REST API
* GraphQL schema
* SDK method
* exported package function
* CLI argument
* database schema
* queue message
* event payload
* webhook payload
* configuration key
* environment variable
* error response format
* serialized file format

Public contracts MUST NOT be changed accidentally.

---

## 5.4 Reviewable Change

A reviewable change is clear enough for a human reviewer to understand:

* what changed
* why it changed
* what risk exists
* how it was tested
* what remains unknown

Large, mixed-purpose, or noisy changes are less reviewable.

---

# 6. Core Policy

AI Coding Agents and engineers MUST modify code according to the following rule:

```text
Inspect before changing.
Change only what is necessary.
Preserve public behavior unless intentional.
Test behavior changes.
Report evidence honestly.
```

The agent MUST NOT:

* modify files it has not inspected
* make broad unrequested refactors
* change public APIs without review
* weaken tests
* hide failures
* fabricate verification
* introduce secrets
* introduce unnecessary dependencies
* edit generated files incorrectly
* claim completion without evidence

---

# 7. Code Modification Principles

## 7.1 Intentionality

Every modification MUST have a clear reason.

For every changed file, the agent or engineer SHOULD be able to explain:

```text
What changed?
Why was this file changed?
How does this support the task?
What risk does this introduce?
How was it verified?
```

---

## 7.2 Minimal Safe Scope

The change SHOULD be limited to the smallest safe scope that satisfies the task.

Avoid:

* unrelated cleanup
* broad formatting
* speculative improvements
* unrelated dependency updates
* unnecessary architecture changes
* opportunistic refactoring

---

## 7.3 Compatibility Preservation

Existing behavior SHOULD be preserved unless the task explicitly requires changing it.

Compatibility must be considered for:

* public APIs
* configuration keys
* database schemas
* serialized data
* CLI usage
* event payloads
* queue messages
* tests
* deployment behavior

---

## 7.4 Test Alignment

When behavior changes, tests SHOULD be added or updated.

Tests must verify the intended behavior, not merely make the suite pass.

---

## 7.5 Security Preservation

Code modifications MUST NOT weaken security controls.

Security-relevant changes require additional review and verification.

---

## 7.6 Maintainability

Modified code SHOULD remain readable, simple, and consistent with existing project patterns.

AI-generated code MUST NOT introduce unnecessary complexity.

---

## 7.7 Auditability

The final change and report SHOULD allow future reviewers to reconstruct:

* objective
* files changed
* rationale
* verification
* assumptions
* risks
* follow-ups

---

# 8. Code Modification Workflow

The standard workflow contains ten steps.

```text
Step 1  — Confirm Change Objective
Step 2  — Inspect Existing Code
Step 3  — Classify Change Type
Step 4  — Identify Change Scope
Step 5  — Check Contracts and Call Sites
Step 6  — Modify Code Incrementally
Step 7  — Update Tests
Step 8  — Review Security and Compatibility
Step 9  — Verify With Evidence
Step 10 — Report File-by-File Changes
```

Workflow diagram:

```text
Objective
    ↓
Inspection
    ↓
Change Type
    ↓
Scope
    ↓
Contracts / Call Sites
    ↓
Incremental Modification
    ↓
Tests
    ↓
Security / Compatibility Review
    ↓
Verification
    ↓
Report
```

---

# 9. Step 1 — Confirm Change Objective

## 9.1 Objective

Before modifying code, confirm what the change must accomplish.

---

## 9.2 Required Questions

The agent SHOULD answer:

```text
What is the requested outcome?
What behavior must change?
What behavior must not change?
Is this bug fix, feature, refactor, test update, or configuration change?
Is there production impact?
Is there security or data impact?
```

---

## 9.3 Objective Template

```text
Change Objective

Task:
Expected outcome:
Behavior to change:
Behavior to preserve:
Non-goals:
Risk level:
Assumptions:
```

---

# 10. Step 2 — Inspect Existing Code

## 10.1 Objective

Code must be inspected before modification.

---

## 10.2 Required Inspection

Before editing, inspect:

* target file
* related files
* relevant tests
* call sites
* imports and exports
* configuration
* existing patterns
* similar implementations

---

## 10.3 Prohibited Behavior

The agent MUST NOT:

* edit based only on filename
* edit based only on search result snippet
* edit generated code without checking source generator
* delete code it does not understand
* change behavior it cannot describe
* assume library APIs without evidence

---

# 11. Step 3 — Classify Change Type

## 11.1 Objective

Classify the type of modification because different changes require different controls.

---

## 11.2 Standard Change Types

| Change Type    | Description                                              | Typical Risk    |
| -------------- | -------------------------------------------------------- | --------------- |
| Documentation  | Text or documentation only                               | Low             |
| Test-only      | Adds or updates tests without production behavior change | Low / Medium    |
| Bug fix        | Corrects incorrect behavior                              | Medium          |
| Feature        | Adds new behavior                                        | Medium / High   |
| Refactor       | Changes structure while preserving behavior              | Medium / High   |
| Public API     | Changes external or shared contract                      | High            |
| Data           | Changes persistence, schema, migration, or data meaning  | High / Critical |
| Security       | Changes auth, permission, validation, secret handling    | High / Critical |
| Dependency     | Changes external package or runtime dependency           | Medium / High   |
| Infrastructure | Changes deployment or runtime environment                | High / Critical |

---

## 11.3 Change Type Template

```text
Change Classification

Primary change type:
Secondary change types:
Behavior change: Yes / No
Public contract affected: Yes / No / Unknown
Data affected: Yes / No / Unknown
Security affected: Yes / No / Unknown
Deployment affected: Yes / No / Unknown
Risk level:
```

---

# 12. Step 4 — Identify Change Scope

## 12.1 Objective

Identify exactly which files should change and which should not.

---

## 12.2 File Scope Categories

| Category        | Meaning                                |
| --------------- | -------------------------------------- |
| Required Source | Must change to implement behavior      |
| Required Test   | Must change to verify behavior         |
| Required Config | Must change for runtime/build support  |
| Optional        | Could improve quality but not required |
| Excluded        | Must not change for this task          |
| Generated       | Requires generator-aware handling      |
| Risky           | Requires additional review             |

---

## 12.3 Scope Template

```text
Change Scope

Required source files:
Required test files:
Required config files:
Optional files excluded:
Generated files:
Files explicitly avoided:
Reason:
```

---

# 13. Step 5 — Check Contracts and Call Sites

## 13.1 Objective

Before modifying shared logic or public interfaces, identify consumers.

---

## 13.2 Mandatory Call-Site Review

Call-site review is mandatory when modifying:

* exported functions
* shared utilities
* service methods
* middleware
* API handlers
* validators
* serializers
* database access logic
* configuration keys
* event handlers
* queue handlers
* authentication logic
* authorization logic

---

## 13.3 Contract Review

Check whether the modification affects:

* function signature
* response shape
* request schema
* error format
* database schema
* event payload
* configuration name
* environment variable
* permission behavior
* logging format

---

## 13.4 Contract and Call-Site Template

```text
Contract and Call-Site Review

Symbol or contract:
Call sites found:
Call sites inspected:
Public contract affected:
Backward compatibility:
Migration required:
Documentation update required:
Risk:
```

---

# 14. Step 6 — Modify Code Incrementally

## 14.1 Objective

Make changes in small, reviewable units.

---

## 14.2 Implementation Rules

The agent MUST:

* keep changes focused
* follow existing style
* preserve naming conventions
* avoid unrelated refactoring
* avoid broad formatting churn
* avoid hardcoded secrets
* avoid unnecessary dependencies
* avoid silent exception handling
* avoid deleting tests to pass builds
* avoid public API changes unless intended
* avoid modifying generated files directly without reason

---

## 14.3 Incremental Unit Examples

Good logical units:

```text
Add validation guard.
Add regression test.
Update one call site.
Add feature flag.
Add one helper.
Update documentation for changed API.
```

Avoid mixing:

```text
Bug fix + broad refactor.
Feature + unrelated dependency upgrade.
Security change + UI redesign.
Migration + unrelated formatting.
Test fix + assertion weakening.
```

---

# 15. Step 7 — Update Tests

## 15.1 Objective

Tests should reflect intended behavior.

---

## 15.2 When Tests Are Required

Tests SHOULD be added or updated when modifying:

* business logic
* validation
* error handling
* API behavior
* data transformation
* permissions
* authentication
* authorization
* retry logic
* fallback logic
* performance-sensitive logic

---

## 15.3 Test Integrity Rules

The agent MUST NOT:

* remove failing tests merely to pass
* weaken assertions without evidence
* blindly update snapshots
* skip tests without reason
* delete edge-case coverage
* hide regression failures

---

## 15.4 Test Update Template

```text
Test Change

Test file:
Behavior covered:
Cases added:
Cases updated:
Cases removed:
Reason:
Verification command:
```

---

# 16. Step 8 — Review Security and Compatibility

## 16.1 Objective

Before finalizing, review whether the code change affects security, data, public contracts, or compatibility.

---

## 16.2 Security Review Questions

```text
Does this affect authentication?
Does this affect authorization?
Does this affect input validation?
Does this affect output encoding?
Does this expose secrets?
Does this log sensitive data?
Does this use unsafe command execution?
Does this affect file paths?
Does this affect database query safety?
Does this affect dependency risk?
```

---

## 16.3 Compatibility Review Questions

```text
Does this change public API behavior?
Does this change data format?
Does this change database schema?
Does this change configuration keys?
Does this change CLI behavior?
Does this change event payload?
Does this change error behavior?
Can existing consumers continue working?
```

---

## 16.4 Review Template

```text
Security and Compatibility Review

Security impact:
Data impact:
Public API impact:
Backward compatibility:
Migration required:
Deployment impact:
Remaining concerns:
```

---

# 17. Step 9 — Verify With Evidence

## 17.1 Objective

The change must be verified with actual evidence where possible.

---

## 17.2 Verification Options

Use relevant checks:

* unit tests
* integration tests
* end-to-end tests
* build
* lint
* type-check
* format check
* static analysis
* security scan
* manual edge-case trace
* local execution
* CI validation

---

## 17.3 Verification Report Template

```text
Verification

Commands run:
Results:
Tests added:
Tests updated:
Manual edge cases:
Failures:
Not verified:
Reason not verified:
```

---

# 18. Step 10 — Report File-by-File Changes

## 18.1 Objective

Final reports must make the change auditable.

---

## 18.2 Required Report Elements

For non-trivial changes, include:

```md
## Summary

## Change Classification

## Files Changed

## Verification

## Security Review

## Compatibility Review

## Assumptions

## Risks / Follow-ups

## Confidence
```

---

## 18.3 File-by-File Format

```text
path/to/file.ext — what changed and why
path/to/test.ext — what behavior is verified
path/to/config.ext — why configuration changed
```

Bad:

```text
Updated the code.
```

Good:

```text
src/auth/policy.ts — added role check for admin-only route.
tests/auth/policy.test.ts — added unauthorized and authorized access regression tests.
```

---

# 19. Public API Modification Policy

## 19.1 Core Rule

Public APIs MUST NOT be changed without review.

---

## 19.2 Public API Change Requirements

Before changing public APIs, the agent or engineer MUST:

* identify consumers
* inspect call sites
* assess backward compatibility
* update tests
* update documentation where relevant
* consider versioning
* consider deprecation path
* report migration impact
* recommend approval for high-risk changes

---

## 19.3 Safer Public API Strategies

Prefer:

* additive fields
* optional parameters
* backward-compatible defaults
* new endpoint version
* compatibility wrapper
* feature flag
* deprecation period
* dual support during migration

---

# 20. Error Handling Policy

## 20.1 Core Rule

Errors must not be hidden.

---

## 20.2 Required Practices

Error handling SHOULD:

* preserve diagnostic context
* avoid leaking sensitive data
* use meaningful error types
* fail safely
* be observable
* avoid infinite retries
* distinguish expected from unexpected errors

---

## 20.3 Prohibited Practices

The agent MUST NOT:

* swallow exceptions silently
* return misleading success
* hide failed operations
* log secrets in errors
* convert all errors to generic null without reason
* retry forever
* mask authorization failures

Bad:

```text
catch error and return null without logging or explanation
```

Better:

```text
handle known failure explicitly, log safely, and return an explicit failure state
```

---

# 21. Comment and Documentation Policy

## 21.1 Comment Rules

Comments SHOULD explain why, not merely what.

Good comments explain:

* non-obvious business rule
* compatibility requirement
* security reason
* operational constraint
* workaround reason
* migration note

Avoid comments that repeat obvious code.

---

## 21.2 Documentation Update Rules

Documentation SHOULD be updated when changes affect:

* public APIs
* configuration
* environment variables
* developer workflow
* deployment procedure
* migration procedure
* user-facing behavior
* operational runbook

---

# 22. Dependency Modification Policy

## 22.1 Core Rule

Dependencies SHOULD NOT be changed unless required.

---

## 22.2 Dependency Change Is Allowed When

Dependency changes MAY be made when:

* explicitly requested
* required by the task
* required to fix security issue
* required for compatibility
* required by build failure resolution
* approved as part of upgrade plan

---

## 22.3 Dependency Change Requirements

Before changing dependencies, inspect:

* dependency file
* lock file
* usage sites
* changelog or migration notes where available
* build impact
* test impact
* security impact
* deployment impact

---

## 22.4 Dependency Report Template

```text
Dependency Change

Package:
Old version:
New version:
Reason:
Breaking change review:
Files affected:
Verification:
Remaining risk:
```

---

# 23. Generated File Modification Policy

## 23.1 Core Rule

Generated files SHOULD NOT be edited directly unless justified.

---

## 23.2 Generated File Examples

Generated files include:

* OpenAPI clients
* GraphQL generated types
* protobuf outputs
* ORM generated files
* compiled assets
* build artifacts
* lock files
* snapshots
* schema outputs

---

## 23.3 Required Practices

The agent SHOULD:

* identify source generator
* modify source definition where possible
* regenerate output through documented command
* include generated changes only when expected
* report generation command

---

## 23.4 Direct Edit Exception

Direct editing of generated files MAY be allowed only when:

* generator source is unavailable
* task explicitly requires direct edit
* generated status is uncertain but documented
* change is reviewed carefully
* verification is performed

---

# 24. Configuration Modification Policy

## 24.1 Core Rule

Configuration changes can affect runtime behavior and deployment safety.

They MUST be treated as engineering changes, not simple text edits.

---

## 24.2 Configuration Change Review

Before changing configuration, inspect:

* current config usage
* environment-specific behavior
* defaults
* validation
* deployment dependency
* CI/CD references
* documentation
* rollback implications

---

## 24.3 Configuration Report Template

```text
Configuration Change

Config file:
Key changed:
Old behavior:
New behavior:
Environment affected:
Deployment impact:
Rollback:
Verification:
```

---

# 25. Database and Migration Policy

## 25.1 Core Rule

Database and migration changes are high-risk by default unless proven otherwise.

---

## 25.2 Required Review

Database changes MUST consider:

* schema compatibility
* migration order
* rollback or recovery
* data loss risk
* data corruption risk
* old code with new schema
* new code with old schema
* indexes
* constraints
* transactions
* backups
* performance impact

---

## 25.3 Prohibited Practices

The agent MUST NOT:

* create destructive migration without approval
* drop columns without migration plan
* change primary key casually
* remove audit data without policy
* ignore rollback
* assume production data shape
* modify migration history incorrectly

---

# 26. Refactoring Policy

## 26.1 Core Rule

Refactoring must preserve behavior.

---

## 26.2 Refactoring Requirements

Before refactoring, define:

* refactor objective
* scope
* behavior to preserve
* files affected
* tests required
* rollback risk

---

## 26.3 Prohibited Refactoring

The agent MUST NOT:

* perform unrequested large refactor
* mix feature change with broad refactor
* change behavior without declaring it
* rename public symbols without compatibility review
* restructure architecture without approval

---

# 27. Security-Sensitive Code Policy

## 27.1 Security-Sensitive Areas

Security-sensitive code includes:

* authentication
* authorization
* session management
* token handling
* password handling
* encryption
* secrets
* input validation
* output encoding
* file upload
* command execution
* database queries
* audit logging
* AI tool execution
* prompt handling

---

## 27.2 Security-Sensitive Requirements

Security-sensitive changes MUST include:

* risk classification
* security impact review
* tests for security behavior where possible
* call-site review
* logging review
* secret exposure review
* final report with remaining risks

---

# 28. AI-Generated Code Policy

## 28.1 Core Rule

AI-generated code is untrusted until inspected and verified.

---

## 28.2 Required Review

AI-generated code MUST be reviewed for:

* hallucinated APIs
* missing imports
* incorrect assumptions
* edge-case gaps
* security flaws
* performance problems
* weak error handling
* unmaintainable abstractions
* style inconsistency
* public contract breaks

---

## 28.3 Prohibited AI Code Behavior

The AI Coding Agent MUST NOT:

* claim generated code is correct without verification
* introduce packages without checking availability
* invent project conventions
* invent config keys
* invent hidden requirements
* generate broad rewrites when a focused fix is enough

---

# 29. Code Review Checklist

Before completion, confirm:

```text
[ ] Change objective is clear.
[ ] Relevant files were inspected.
[ ] Changed files are necessary.
[ ] Change is minimal and focused.
[ ] Existing style is followed.
[ ] Public contracts are preserved or intentionally changed.
[ ] Call sites checked where needed.
[ ] Tests added or updated where behavior changed.
[ ] Tests were not weakened without evidence.
[ ] No secrets were introduced.
[ ] Error handling is safe.
[ ] Security impact was reviewed.
[ ] Data impact was reviewed.
[ ] Configuration impact was reviewed.
[ ] Generated files were handled correctly.
[ ] Dependencies were not changed unnecessarily.
[ ] Verification evidence is available.
[ ] Assumptions and risks are documented.
```

---

# 30. Code Modification Anti-Patterns

## 30.1 Broad Rewrite for Small Fix

Bad:

```text
A one-line validation issue causes the agent to rewrite the full validation module.
```

Good:

```text
Fix the specific validation path and add regression tests.
```

---

## 30.2 Test Weakening

Bad:

```text
Change strict assertion to truthy assertion to make test pass.
```

Good:

```text
Fix implementation or justify updated expected behavior with evidence.
```

---

## 30.3 Silent Exception Handling

Bad:

```text
Catch all errors and return success.
```

Good:

```text
Handle expected errors explicitly and report unexpected errors safely.
```

---

## 30.4 Accidental API Break

Bad:

```text
Rename response field without checking consumers.
```

Good:

```text
Add new field while preserving old field, document deprecation, and add contract tests.
```

---

## 30.5 Unnecessary Dependency

Bad:

```text
Add a new package for a simple operation already supported by the platform.
```

Good:

```text
Use existing platform or project utilities where appropriate.
```

---

## 30.6 Editing Generated Files Blindly

Bad:

```text
Modify generated API client directly.
```

Good:

```text
Modify OpenAPI schema and regenerate client.
```

---

## 30.7 Hidden Behavior Change

Bad:

```text
Refactor function and accidentally changes null-handling behavior.
```

Good:

```text
Preserve behavior and add tests for null-handling before refactor.
```

---

# 31. Examples

## 31.1 Example — Safe Bug Fix

Task:

Fix crash when parser receives empty input.

Acceptable modification:

```text
src/utils/parser.ts — add empty-input guard.
tests/parser.test.ts — add regression tests for empty and whitespace input.
```

Report:

```text
Behavior changed:
Previously empty input crashed. Now empty input returns [].

Verification:
Ran parser tests and all passed.
```

---

## 31.2 Example — Unsafe Modification

Task:

Fix date display bug.

Unsafe modification:

```text
Rewrote entire date utility module.
Changed timezone behavior.
Updated unrelated snapshots.
Changed date formatting in unrelated screens.
```

Why unsafe:

* scope expanded
* behavior changes hidden
* compatibility unknown
* review burden increased

---

## 31.3 Example — Public API Safe Change

Task:

Add `displayName` to user response.

Safer approach:

```text
Add optional displayName field.
Preserve existing name field.
Update API tests.
Update documentation.
Report additive public API change.
```

Unsafe approach:

```text
Replace name with displayName without deprecation.
```

---

## 31.4 Example — Security-Sensitive Change

Task:

Fix admin-only route access.

Required modification controls:

```text
Inspect authorization middleware.
Inspect protected routes.
Add tests for normal user denied.
Add tests for admin allowed.
Report high risk.
Recommend security review before deployment.
```

---

# 32. Code Modification Evidence

Final reports SHOULD include evidence such as:

```text
Files changed:
- src/auth/policy.ts — added admin role enforcement.
- tests/auth/policy.test.ts — added authorization regression tests.

Verification:
- Ran `npm test -- auth` → 16/16 passing.

Security Review:
- Authorization behavior changed.
- Missing token and role mismatch tested.
- Security review recommended before production.
```

---

# 33. Metrics

Organizations SHOULD track code modification quality using:

* unrelated file modification rate
* review rejection rate
* escaped defect rate
* test weakening incidents
* public API break incidents
* dependency drift incidents
* generated file direct edit incidents
* security regression count
* rollback frequency
* AI hallucinated API incidents
* unsupported verification claims
* average diff size by risk level
* final report completeness

---

# 34. Audit Criteria

An auditor SHOULD be able to confirm:

* change objective was documented
* relevant files were inspected
* change scope was justified
* public contracts were considered
* tests were added or updated where behavior changed
* test weakening did not occur
* security impact was reviewed
* data impact was reviewed
* dependency changes were justified
* generated files were handled correctly
* verification evidence exists
* assumptions were disclosed
* residual risks were disclosed
* final report matches actual changes

---

# 35. Relationship to Other EAIES Documents

This document builds on:

```text
Volume-III-Engineering/README.md
Volume-III-Engineering/01-Architecture-Review.md
```

It operationalizes:

```text
Volume-II-Agent-Operating-System/02-Inspect-Before-Change.md
Volume-II-Agent-Operating-System/03-Minimal-Safe-Diff.md
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
```

It is followed by:

```text
Volume-III-Engineering/03-Testing-Standard.md
Volume-III-Engineering/04-Performance-Engineering.md
```

Later volumes expand specialized controls:

```text
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-IV-Security-Risk-Compliance/03-Secret-Management.md
Volume-V-Operations/01-Deployment-Safety.md
Volume-VI-Templates-Checklists-Playbooks/02-Code-Review-Checklist.md
```

---

# 36. Summary

The Code Modification Policy ensures that code changes are deliberate, scoped, safe, compatible, tested, and auditable.

The essential rules are:

```text
Modify only what is necessary.
Preserve public contracts unless intentionally changed.
Do not weaken tests.
Do not hide failures.
Do not introduce secrets.
Do not invent APIs.
Do not edit generated files blindly.
Verify with evidence.
Report honestly.
```

AI Coding Agents and engineers must treat code modification as disciplined engineering work, not text replacement.

---

# 37. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 38. Next Document

Continue with:

```text
Volume-III-Engineering/03-Testing-Standard.md
```

This next document defines the enterprise testing standard for AI-assisted software engineering.
