# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume II — AI Agent Operating System

# Chapter 2 — Inspect Before Change

---

## Document Metadata

| Field             | Value                                                                        |
| ----------------- | ---------------------------------------------------------------------------- |
| Document ID       | EAIES-AOS-002                                                                |
| Document Name     | Inspect Before Change                                                        |
| Version           | 3.0 Draft                                                                    |
| Status            | Normative                                                                    |
| Classification    | Enterprise Engineering Standard                                              |
| Owner             | Engineering Governance Board                                                 |
| Review Cycle      | Quarterly                                                                    |
| Applies To        | AI Coding Agents, Human Engineers, Engineering Teams                         |
| Related Documents | EAIES-AOS-README, EAIES-AOS-001, EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004 |

---

# 1. Executive Summary

This document defines the mandatory inspection standard that an AI Coding Agent MUST follow before changing code, tests, configuration, infrastructure, or documentation inside a repository.

The purpose of inspection is to prevent unsafe, guess-based engineering.

An AI Coding Agent must not edit files based only on:

- filenames
- assumptions
- prior memory
- general framework knowledge
- plausible guesses
- incomplete search results
- generated reasoning without repository evidence

The central rule is:

```text
Read before editing.
Search before changing shared logic.
Verify before claiming completion.
```

This standard ensures that every change begins with evidence.

---

# 2. Purpose

The purpose of this document is to define a repeatable inspection process for AI-assisted engineering work.

Inspection helps the AI Coding Agent:

- understand repository structure
- identify project tooling
- locate relevant code
- understand existing patterns
- discover tests
- detect call sites
- identify dependencies
- identify public interfaces
- detect hidden risks
- estimate blast radius
- avoid unrelated changes
- avoid hallucinated APIs
- avoid unsafe implementation plans

Inspection is not optional for non-trivial code tasks.

---

# 3. Scope

This document applies whenever an AI Coding Agent is asked to:

- edit an existing repository
- modify existing code
- add production-intended code
- change tests
- update build tooling
- modify CI/CD
- change deployment configuration
- update infrastructure configuration
- modify database logic
- change authentication or authorization
- change shared utilities
- change public APIs
- refactor code
- debug a failing system
- review or verify a code change

This document applies to all programming languages, frameworks, package managers, and repository structures.

A lightweight inspection may be used for isolated snippet-only tasks with no repository context.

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

AI Coding Agents MUST clearly distinguish between inspected facts, assumptions, unknowns, and blocked items.

---

# 5. Core Rule

The AI Coding Agent MUST inspect before changing.

This means:

```text
No file edit before relevant file reading.
No shared logic edit before call-site search.
No API change before contract inspection.
No database change before data impact review.
No security change before security impact review.
No completion claim before verification evidence.
```

---

# 6. Definitions

## 6.1 Inspection

Inspection is the deliberate review of repository evidence before making changes.

Inspection may include:

- listing repository structure
- reading configuration files
- searching symbols
- reading source code
- reading tests
- checking call sites
- reviewing CI/CD files
- reviewing dependency files
- reviewing documentation
- reviewing error logs
- reviewing deployment configuration

---

## 6.2 Repository Evidence

Repository evidence is information found inside the actual project.

Examples:

- source code
- tests
- configuration files
- package manager files
- lock files
- CI workflows
- Docker files
- environment examples
- migration files
- README files
- architecture docs
- comments
- scripts
- generated schemas
- type definitions

---

## 6.3 Relevant File

A relevant file is any file that may directly or indirectly affect the requested task.

Relevant files may include:

- source files
- test files
- configuration files
- schema files
- route files
- service files
- utility files
- documentation files
- CI/CD files
- deployment files
- environment files

---

## 6.4 Call Site

A call site is any location where a function, class, route, API, component, hook, command, query, or utility is used.

Call-site inspection is mandatory when changing shared logic.

---

## 6.5 Hidden Dependency

A hidden dependency is a relationship not obvious from filenames alone.

Examples:

- global state
- implicit initialization order
- framework conventions
- environment variables
- database triggers
- generated files
- monkey patches
- side-effect imports
- runtime configuration
- external service assumptions

---

# 7. Inspection Principles

## 7.1 Evidence Comes First

The AI Coding Agent MUST use repository evidence before implementation.

The agent MUST NOT rely only on:

- memory of common frameworks
- expected file conventions
- typical folder names
- assumptions from similar projects
- guessed APIs
- unverified package availability

---

## 7.2 Read the Actual Code

The AI Coding Agent MUST read the actual code it plans to edit.

Search results are useful for discovery but are not enough.

---

## 7.3 Search by Symbols, Not Only Filenames

The AI Coding Agent SHOULD search for:

- function names
- class names
- component names
- route names
- API endpoint names
- error messages
- environment variable names
- database table names
- configuration keys
- test names
- domain terms

Filenames alone may miss relevant behavior.

---

## 7.4 Inspect Tests Before Changing Behavior

Before changing behavior, the agent SHOULD inspect existing tests.

The agent should determine:

- whether behavior is already tested
- what assumptions tests encode
- what edge cases are covered
- what tests need updating
- what new tests should be added

---

## 7.5 Inspect Configuration Before Running Commands

Before running project commands, the agent SHOULD inspect configuration files to identify:

- package manager
- scripts
- test framework
- lint command
- build command
- type-check command
- runtime assumptions

---

## 7.6 Inspect Before Refactoring

Before refactoring, the agent MUST understand:

- current behavior
- call sites
- test coverage
- public interfaces
- deployment impact
- compatibility requirements

Refactoring without inspection is prohibited.

---

# 8. Inspection Workflow Overview

The standard inspection workflow contains ten steps.

```text
Step 1  — Inspect Repository Structure
Step 2  — Identify Project Tooling
Step 3  — Identify Build, Test, Lint, and Type-Check Commands
Step 4  — Locate Relevant Code
Step 5  — Read Actual Relevant Files
Step 6  — Inspect Existing Tests
Step 7  — Search Call Sites
Step 8  — Map Dependencies
Step 9  — Identify Hidden Risks
Step 10 — Produce Inspection Summary
```

Workflow diagram:

```text
Repository Structure
    ↓
Project Tooling
    ↓
Build/Test/Lint Commands
    ↓
Relevant Code Search
    ↓
Actual File Reading
    ↓
Test Inspection
    ↓
Call-Site Search
    ↓
Dependency Mapping
    ↓
Hidden Risk Discovery
    ↓
Inspection Summary
```

---

# 9. Step 1 — Inspect Repository Structure

## 9.1 Objective

The AI Coding Agent must understand the repository layout before modifying files.

---

## 9.2 Required Checks

The agent SHOULD inspect the top-level and second-level structure.

Look for:

```text
src/
app/
lib/
server/
client/
api/
routes/
components/
pages/
services/
domain/
models/
repositories/
utils/
tests/
test/
spec/
__tests__/
docs/
scripts/
config/
infra/
migrations/
.github/
```

---

## 9.3 Questions to Answer

The agent SHOULD answer:

```text
What kind of project is this?
Where is the main source code?
Where are tests located?
Where is configuration located?
Where is deployment or infrastructure code located?
Where are scripts located?
Where are documentation files located?
```

---

## 9.4 Inspection Output Template

```text
Repository Structure Inspection

Project type:
Main source directories:
Test directories:
Configuration directories:
Infrastructure directories:
Documentation directories:
Notable files:
Unknowns:
```

---

# 10. Step 2 — Identify Project Tooling

## 10.1 Objective

The AI Coding Agent must identify how the project is built, tested, linted, formatted, and executed.

---

## 10.2 Common Tooling Files

Inspect relevant files such as:

```text
package.json
pnpm-lock.yaml
yarn.lock
package-lock.json
pyproject.toml
requirements.txt
Pipfile
poetry.lock
go.mod
go.sum
Cargo.toml
Cargo.lock
pom.xml
build.gradle
settings.gradle
composer.json
Gemfile
Makefile
Dockerfile
docker-compose.yml
tsconfig.json
jsconfig.json
vite.config.ts
next.config.js
nuxt.config.ts
jest.config.js
vitest.config.ts
pytest.ini
tox.ini
.eslintrc
eslint.config.js
.prettierrc
.prettierignore
ruff.toml
mypy.ini
.github/workflows/
```

---

## 10.3 Package Manager Detection

The agent SHOULD determine the package manager from lock files and configuration.

Examples:

| Evidence          | Likely Package Manager |
| ----------------- | ---------------------- |
| package-lock.json | npm                    |
| pnpm-lock.yaml    | pnpm                   |
| yarn.lock         | yarn                   |
| poetry.lock       | Poetry                 |
| Pipfile.lock      | Pipenv                 |
| go.mod            | Go modules             |
| Cargo.lock        | Cargo                  |
| pom.xml           | Maven                  |
| build.gradle      | Gradle                 |

---

## 10.4 Tooling Output Template

```text
Tooling Inspection

Language:
Framework:
Package manager:
Build tool:
Test framework:
Lint tool:
Formatter:
Type checker:
CI system:
Container tooling:
Unknowns:
```

---

# 11. Step 3 — Identify Build, Test, Lint, and Type-Check Commands

## 11.1 Objective

The AI Coding Agent must identify real commands from the repository instead of inventing commands.

---

## 11.2 Required Command Discovery

The agent SHOULD inspect scripts and documentation to find:

- install command
- development command
- build command
- test command
- targeted test command
- lint command
- type-check command
- format check command
- security scan command
- CI command

---

## 11.3 Command Sources

Look in:

```text
package.json scripts
Makefile
README.md
CONTRIBUTING.md
pyproject.toml
tox.ini
pytest.ini
.github/workflows/*
Dockerfile
docker-compose.yml
scripts/*
```

---

## 11.4 Prohibited Behavior

The agent MUST NOT invent commands when repository evidence is available.

Bad:

```text
Assuming npm test exists without checking package.json.
```

Better:

```text
Checked package.json and found "test": "vitest run".
```

---

## 11.5 Command Discovery Template

```text
Command Discovery

Install command:
Build command:
Test command:
Targeted test command:
Lint command:
Type-check command:
Format check command:
CI command:
Source of command evidence:
Unknown commands:
```

---

# 12. Step 4 — Locate Relevant Code

## 12.1 Objective

The AI Coding Agent must find the actual code relevant to the requested task.

---

## 12.2 Search Targets

Search by:

```text
User-provided symbol
Function name
Class name
Component name
Route name
API endpoint
Database table
Environment variable
Error message
Log message
Configuration key
Feature name
Domain term
Test name
```

---

## 12.3 Search Strategy

The agent SHOULD use multiple search approaches:

1. exact symbol search
2. case-insensitive keyword search
3. route or endpoint search
4. test search
5. configuration search
6. error message search
7. dependency usage search
8. related domain terminology search

---

## 12.4 Relevant Code Output Template

```text
Relevant Code Discovery

Search terms used:
Files found:
Files inspected:
Likely primary file:
Likely test file:
Related configuration:
Related documentation:
Unknowns:
```

---

# 13. Step 5 — Read Actual Relevant Files

## 13.1 Objective

The AI Coding Agent must read the files it plans to edit.

---

## 13.2 Required Reading

Before editing, read:

- target source file
- related test file
- directly related configuration file
- relevant call sites
- similar implementation pattern if available

---

## 13.3 What to Look For

When reading files, identify:

```text
Current behavior
Expected behavior
Inputs
Outputs
Side effects
Error handling
Validation
Dependencies
Public interfaces
State mutation
Async behavior
Configuration usage
Security controls
Test coverage
```

---

## 13.4 Prohibited Behavior

The agent MUST NOT:

- edit a file it has not inspected
- delete code it does not understand
- change behavior it cannot describe
- change public signatures without checking call sites
- assume generated code should be edited directly without checking generation source

---

## 13.5 File Reading Output Template

```text
File Reading Summary

File:
Purpose:
Current behavior:
Relevant functions/classes:
Inputs:
Outputs:
Dependencies:
Side effects:
Tests:
Risks:
```

---

# 14. Step 6 — Inspect Existing Tests

## 14.1 Objective

The AI Coding Agent must understand how behavior is currently tested.

---

## 14.2 Required Checks

The agent SHOULD determine:

1. Are there tests for this behavior?
2. Where are they located?
3. What cases are covered?
4. What cases are missing?
5. Are tests unit, integration, or end-to-end?
6. Do tests encode current business rules?
7. Will tests need updating?
8. Should new tests be added?
9. Are there snapshot tests?
10. Are tests deterministic or flaky?

---

## 14.3 Test Discovery Targets

Search for:

```text
Function name
Class name
Component name
Route name
API endpoint
Expected output
Error message
Feature keyword
Test describe block
Fixture name
Mock name
```

---

## 14.4 Test Inspection Template

```text
Test Inspection

Existing tests found: Yes / No
Test files:
Test framework:
Covered cases:
Missing cases:
Tests to update:
Tests to add:
Test command:
Unknowns:
```

---

# 15. Step 7 — Search Call Sites

## 15.1 Objective

The AI Coding Agent must understand who uses the code before changing shared logic.

---

## 15.2 When Call-Site Search Is Mandatory

Call-site search is mandatory when changing:

- public functions
- exported classes
- shared utilities
- middleware
- hooks
- components reused across pages
- API routes
- service methods
- repository methods
- serializers
- validators
- database access logic
- authentication logic
- authorization logic
- configuration keys
- environment variables
- event names
- queue names
- job handlers

---

## 15.3 Call-Site Search Questions

The agent MUST ask:

```text
Who calls this?
Who imports this?
Who depends on this output?
Who depends on this side effect?
Who depends on this error behavior?
Who depends on this data format?
Who depends on this timing?
Who depends on this configuration?
```

---

## 15.4 Call-Site Output Template

```text
Call-Site Inspection

Symbol:
Call sites found:
Call sites inspected:
Public API: Yes / No
Shared utility: Yes / No
Behavior depended upon:
Compatibility concerns:
Unknown call sites:
```

---

# 16. Step 8 — Map Dependencies

## 16.1 Objective

The AI Coding Agent must identify dependencies that affect implementation safety.

---

## 16.2 Dependency Types

Map relevant:

- imports
- exports
- packages
- framework APIs
- runtime environment
- environment variables
- database tables
- database migrations
- queues
- caches
- storage buckets
- file system paths
- external APIs
- authentication providers
- authorization policies
- feature flags
- secrets
- generated code
- schemas
- CLI commands
- CI/CD workflows

---

## 16.3 Dependency Risk Questions

The agent SHOULD ask:

```text
Is this dependency stable?
Is this dependency optional?
Can this dependency fail?
Is this dependency mocked in tests?
Is this dependency external?
Does this dependency require credentials?
Does this dependency affect production?
Does this dependency have version constraints?
Does this dependency introduce security risk?
```

---

## 16.4 Dependency Mapping Template

```text
Dependency Mapping

Internal dependencies:
External dependencies:
Environment variables:
Database dependencies:
Network dependencies:
File system dependencies:
Security dependencies:
CI/CD dependencies:
Generated dependencies:
Risk notes:
```

---

# 17. Step 9 — Identify Hidden Risks

## 17.1 Objective

The AI Coding Agent must identify risk that may not be obvious from the immediate code.

---

## 17.2 Hidden Risk Checklist

Look for:

```text
Global state
Singletons
Implicit initialization order
Side-effect imports
Magic strings
Magic numbers
Environment-dependent behavior
Timezone assumptions
Locale assumptions
Race conditions
Async ordering
Unbounded loops
N+1 queries
Caching assumptions
Serialization assumptions
Backward compatibility requirements
Database migration assumptions
Feature flag assumptions
Production-only behavior
Test-only behavior
Generated code
Silent exception handling
Sensitive logging
Authorization bypass paths
```

---

## 17.3 Hidden Risk Output Template

```text
Hidden Risk Inspection

Potential hidden risks:
Evidence:
Impact:
Likelihood:
Mitigation:
Unknowns:
```

---

# 18. Step 10 — Produce Inspection Summary

## 18.1 Objective

Before implementation, the AI Coding Agent SHOULD produce an inspection summary internally or in a user-visible plan when appropriate.

---

## 18.2 Inspection Summary Template

```text
Inspection Summary

Task:
Repository type:
Relevant files inspected:
Relevant tests inspected:
Call sites inspected:
Tooling identified:
Risk level:
Blast radius:
Key findings:
Assumptions:
Unknowns:
Implementation recommendation:
Verification plan:
```

---

## 18.3 Pass Criteria

Inspection is complete when the agent can accurately state:

- what needs to change
- where it needs to change
- why that location is correct
- what may be affected
- what tests exist
- what verification is possible
- what risks remain

---

# 19. Inspection Depth by Risk Level

Inspection depth depends on risk.

---

## 19.1 Low-Risk Inspection

Use for:

- typo fixes
- simple documentation edits
- comment clarification
- isolated formatting fix

Minimum inspection:

- inspect target file
- verify change is isolated
- report no production impact if true

---

## 19.2 Medium-Risk Inspection

Use for:

- isolated behavior changes
- validation updates
- local helper changes
- component behavior changes

Minimum inspection:

- repository structure
- relevant source file
- relevant tests
- related call sites where needed
- risk classification
- verification command discovery

---

## 19.3 High-Risk Inspection

Use for:

- shared logic
- public APIs
- authentication
- authorization
- database logic
- background jobs
- CI/CD
- infrastructure
- dependency upgrades

Minimum inspection:

- full relevant module inspection
- call-site search
- tests and regression coverage
- architecture impact
- security impact
- data impact
- deployment impact
- rollback considerations

---

## 19.4 Critical-Risk Inspection

Use for:

- destructive migration
- mass data update
- secrets management
- production infrastructure
- permission model changes
- emergency hotfixes

Minimum inspection:

- full blast radius review
- formal risk classification
- owner identification
- approval requirement
- rollback or recovery plan
- backup or staging evidence where available
- incident readiness
- audit evidence plan

---

# 20. Inspection Checklists

## 20.1 General Inspection Checklist

```text
[ ] I inspected repository structure.
[ ] I identified project language/framework.
[ ] I identified package manager.
[ ] I identified build/test/lint/type-check commands where available.
[ ] I searched for relevant symbols.
[ ] I searched for relevant tests.
[ ] I read the actual files before editing.
[ ] I checked call sites where shared logic is involved.
[ ] I identified dependencies.
[ ] I identified public API impact.
[ ] I identified data impact.
[ ] I identified security impact.
[ ] I identified deployment impact.
[ ] I classified risk.
[ ] I documented assumptions.
[ ] I documented unknowns.
```

---

## 20.2 Source Code Inspection Checklist

```text
[ ] Current behavior understood.
[ ] Inputs identified.
[ ] Outputs identified.
[ ] Side effects identified.
[ ] Error handling identified.
[ ] Validation identified.
[ ] State mutation identified.
[ ] Async behavior identified.
[ ] External calls identified.
[ ] Security controls identified.
[ ] Tests identified.
[ ] Edge cases identified.
```

---

## 20.3 Test Inspection Checklist

```text
[ ] Existing tests found or confirmed missing.
[ ] Test framework identified.
[ ] Relevant test files inspected.
[ ] Covered cases identified.
[ ] Missing cases identified.
[ ] Regression test opportunity identified.
[ ] Edge case tests considered.
[ ] Test command identified.
```

---

## 20.4 Configuration Inspection Checklist

```text
[ ] Package scripts inspected.
[ ] Build configuration inspected.
[ ] Test configuration inspected.
[ ] Lint configuration inspected.
[ ] Type-check configuration inspected.
[ ] Format configuration inspected.
[ ] CI workflow inspected where relevant.
[ ] Environment example inspected where relevant.
[ ] Deployment config inspected where relevant.
```

---

## 20.5 Security Inspection Checklist

```text
[ ] Authentication impact considered.
[ ] Authorization impact considered.
[ ] Input validation considered.
[ ] Output encoding considered.
[ ] Secret exposure risk considered.
[ ] Sensitive logging risk considered.
[ ] Dependency risk considered.
[ ] Command execution risk considered.
[ ] File path risk considered.
[ ] Database injection risk considered.
[ ] Prompt injection risk considered where AI features exist.
```

---

# 21. Stop Conditions During Inspection

The AI Coding Agent MUST stop, escalate, or request clarification when:

- relevant files cannot be identified
- actual code cannot be inspected
- public API impact is unknown and material
- data impact is unknown and material
- security impact is unknown and material
- production impact is unknown and material
- destructive action is required
- credentials are required
- authorization behavior may change
- rollback path is unknown for high-risk change
- tests cannot be found for high-risk behavior
- the repository structure contradicts assumptions
- the user request conflicts with governance standards

---

# 22. Inspection Anti-Patterns

## 22.1 Filename Guessing

Bad:

```text
Editing auth.ts because the filename sounds relevant.
```

Good:

```text
Search authentication middleware usage, inspect route protection, inspect tests, then edit the confirmed file.
```

---

## 22.2 Search Without Reading

Bad:

```text
Search finds function name, agent edits without reading context.
```

Good:

```text
Search finds function name, agent opens the file, reads inputs, outputs, side effects, tests, and call sites.
```

---

## 22.3 Ignoring Tests

Bad:

```text
Changing behavior without checking tests.
```

Good:

```text
Inspect existing tests, update or add tests for changed behavior.
```

---

## 22.4 Inventing Tooling

Bad:

```text
Running npm test without checking whether the project uses npm, pnpm, yarn, or another tool.
```

Good:

```text
Inspect package manager files and scripts before choosing commands.
```

---

## 22.5 Ignoring Call Sites

Bad:

```text
Changing exported utility function without checking callers.
```

Good:

```text
Search references, inspect callers, preserve compatibility or update all affected usage.
```

---

## 22.6 Assuming Framework Defaults

Bad:

```text
Assuming Next.js, Django, Express, or Rails behavior without checking project configuration.
```

Good:

```text
Inspect actual framework version, config, and existing usage patterns.
```

---

## 22.7 Editing Generated Code Directly

Bad:

```text
Editing generated schema output without checking source generator.
```

Good:

```text
Identify generation source, update source definition, regenerate output if appropriate.
```

---

## 22.8 Ignoring Hidden Runtime Configuration

Bad:

```text
Changing behavior without checking environment variables or deployment configuration.
```

Good:

```text
Inspect env examples, config loaders, CI/CD, and deployment files where relevant.
```

---

# 23. Examples

## 23.1 Example — Safe Inspection for Bug Fix

Task:

Fix crash when input is empty.

Safe inspection:

```text
1. Inspect repository structure.
2. Identify test framework.
3. Search parseUserInput.
4. Read parser implementation.
5. Search parseUserInput call sites.
6. Inspect parser tests.
7. Compare similar parseAdminInput behavior.
8. Classify risk as medium.
9. Plan empty-input guard and tests.
```

Inspection summary:

```text
Relevant files:
src/utils/parser.ts
tests/parser.test.ts

Call sites:
src/api/users.ts
src/admin/import.ts

Existing behavior:
empty string throws during split operation

Assumption:
empty input should return [] because parseAdminInput behaves that way

Verification plan:
npm test -- parser
```

---

## 23.2 Example — Unsafe Inspection for Authentication Change

Unsafe behavior:

```text
1. Search auth.
2. Edit first auth file found.
3. Do not inspect routes.
4. Do not inspect role tests.
5. Claim fixed.
```

Why unsafe:

- authentication is high risk
- call sites not inspected
- authorization impact unknown
- tests not inspected
- production impact unknown

Safe behavior:

```text
1. Inspect auth middleware.
2. Inspect protected routes.
3. Inspect role and permission model.
4. Inspect auth tests.
5. Search all middleware usage.
6. Classify as high risk.
7. Add regression tests.
8. Require security review before production.
```

---

## 23.3 Example — Safe Inspection for Dependency Upgrade

Task:

Upgrade a validation library.

Safe inspection:

```text
1. Inspect package manager and lock file.
2. Search validation library imports.
3. Inspect usage patterns.
4. Inspect tests around validation.
5. Review changelog where available.
6. Identify breaking changes.
7. Classify risk.
8. Plan upgrade and tests.
```

Important:

Dependency upgrades may look small but have broad blast radius.

---

# 24. Inspection Evidence

For medium-risk or higher tasks, the final report SHOULD include inspection evidence.

Example:

```text
Inspection:
- Inspected package.json and confirmed project uses pnpm with vitest.
- Inspected src/utils/parser.ts before editing.
- Searched parseUserInput call sites and found two callers.
- Inspected tests/parser.test.ts and added empty-input regression tests.
```

For high-risk tasks, include more detail:

```text
Architecture / Blast Radius:
- Authentication middleware is used by all protected API routes.
- Authorization role checks are centralized in src/auth/roles.ts.
- Public API behavior may be affected for unauthorized requests.
```

---

# 25. Inspection Metrics

Organizations SHOULD track inspection quality.

Useful metrics include:

- percentage of AI tasks with inspected relevant files
- percentage of shared logic changes with call-site review
- percentage of behavior changes with test inspection
- number of hallucinated file/API incidents
- number of unrelated file modifications
- number of missed dependencies
- number of review comments caused by inadequate inspection
- number of production incidents linked to insufficient inspection
- average risk classification accuracy
- final report evidence completeness score

---

# 26. Audit Criteria

An auditor SHOULD be able to confirm:

- repository structure was inspected
- project tooling was identified
- relevant files were searched
- actual target files were read
- tests were inspected where behavior changed
- call sites were inspected where shared logic changed
- dependencies were considered
- hidden risks were considered
- risk level was classified
- assumptions were disclosed
- unknowns were disclosed
- implementation plan followed inspection findings
- final report did not claim unsupported certainty

---

# 27. Relationship to Other EAIES Documents

This document expands the workflow defined in:

```text
Volume-II-Agent-Operating-System/01-Agent-Workflow.md
```

It operationalizes the governance principles defined in:

```text
Volume-I-Governance/02-Core-Principles.md
Volume-I-Governance/03-Engineering-Gates.md
Volume-I-Governance/04-Risk-Based-Governance.md
```

It is followed by:

```text
Volume-II-Agent-Operating-System/03-Minimal-Safe-Diff.md
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
```

Later volumes provide specialized standards for:

```text
Architecture Review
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

# 28. Summary

The Inspect Before Change standard ensures that AI Coding Agents do not make unsafe edits based on guesses.

The core rules are:

```text
Inspect repository structure.
Identify tooling.
Find real commands.
Search relevant symbols.
Read actual files.
Inspect tests.
Check call sites.
Map dependencies.
Identify hidden risks.
Only then plan changes.
```

The shortest version of this standard is:

```text
Do not edit what you have not inspected.
Do not change shared logic without checking callers.
Do not claim certainty without evidence.
```

---

# 29. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 30. Next Document

Continue with:

```text
Volume-II-Agent-Operating-System/03-Minimal-Safe-Diff.md
```

This next document defines how AI Coding Agents must design and implement the smallest safe change that satisfies the task objective.
