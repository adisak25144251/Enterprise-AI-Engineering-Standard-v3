# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume I — Governance & Core Principles

# Chapter 2 — Engineering Core Principles

---

## Document Metadata

| Field             | Value                                       |
| ----------------- | ------------------------------------------- |
| Document ID       | EAIES-GOV-002                               |
| Document Name     | Engineering Core Principles                 |
| Version           | 3.0 Draft                                   |
| Status            | Normative                                   |
| Classification    | Enterprise Engineering Standard             |
| Owner             | Engineering Governance Board                |
| Review Cycle      | Quarterly                                   |
| Applies To        | Humans, AI Coding Agents, Engineering Teams |
| Related Documents | EAIES-GOV-001, EAIES-GOV-003, EAIES-GOV-004 |

---

# 1. Executive Summary

This document establishes the mandatory engineering principles that govern all software engineering activities performed by humans and AI Coding Agents under the Enterprise AI Engineering Standard (EAIES) v3.0.

These principles are technology-neutral and apply regardless of:

- programming language
- software framework
- cloud provider
- database system
- deployment platform
- AI coding tool
- repository structure
- organizational size

Every subsequent EAIES volume references this document.

No AI Coding Agent, software engineer, reviewer, architect, or engineering team shall override these principles without documented approval through the Governance Exception Process.

---

# 2. Purpose

The purpose of this standard is to create a consistent engineering philosophy across the organization.

This document defines the core rules that ensure AI-assisted engineering remains:

- safe
- predictable
- auditable
- secure
- maintainable
- testable
- production-ready

These principles reduce engineering risk while improving collaboration between humans and AI agents.

---

# 3. Scope

This document applies to all engineering activities involving:

- software development
- AI-assisted coding
- refactoring
- debugging
- test creation
- infrastructure changes
- DevOps automation
- data engineering
- security engineering
- platform engineering
- site reliability engineering
- deployment preparation
- production incident response
- documentation updates
- architecture decisions

This document applies to all participants, including:

- AI Coding Agents
- Human Software Engineers
- Technical Leads
- Engineering Managers
- Architects
- Security Engineers
- DevOps Engineers
- SRE Teams
- QA Engineers
- Product Teams
- Audit Teams

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword    | Meaning                                                          |
| ---------- | ---------------------------------------------------------------- |
| MUST       | Mandatory requirement                                            |
| MUST NOT   | Strict prohibition                                               |
| SHALL      | Enterprise-level mandatory requirement                           |
| SHALL NOT  | Enterprise-level prohibition                                     |
| SHOULD     | Strong recommendation                                            |
| SHOULD NOT | Strong recommendation against                                    |
| MAY        | Optional practice                                                |
| VERIFIED   | Confirmed by actual evidence                                     |
| ASSUMED    | Not verified, but explicitly stated as an assumption             |
| UNKNOWN    | Not enough information available                                 |
| BLOCKED    | Cannot proceed safely without additional information or approval |

AI Coding Agents and human engineers MUST distinguish clearly between verified facts, assumptions, unknowns, and blocked items.

---

# 5. Definitions

## 5.1 AI Coding Agent

An AI Coding Agent is any AI system that assists with software engineering tasks, including:

- reading code
- writing code
- editing files
- generating tests
- debugging
- reviewing diffs
- proposing architecture
- generating documentation
- running commands
- analyzing errors

Examples may include AI tools integrated into editors, terminals, repositories, CI/CD systems, or developer workflows.

---

## 5.2 Engineering Task

An engineering task is any activity that changes, analyzes, reviews, verifies, or deploys software or infrastructure.

Examples include:

- adding a feature
- fixing a bug
- modifying an API
- changing database logic
- updating infrastructure
- writing tests
- refactoring code
- updating dependencies
- configuring CI/CD
- preparing a release

---

## 5.3 Evidence

Evidence is concrete proof produced by inspection, execution, testing, static analysis, review, or documented source material.

Examples include:

- command outputs
- passing test results
- failing test results
- compiler output
- linter output
- type-checking output
- code references
- file paths
- logs
- screenshots
- CI results
- configuration files
- documented requirements

Statements without evidence MUST be labeled as assumptions.

---

## 5.4 Production Risk

Production risk is the possibility that a change may negatively affect:

- users
- data
- security
- system availability
- system performance
- business operations
- compliance obligations
- internal teams
- downstream systems

---

## 5.5 Blast Radius

Blast radius is the scope of potential impact caused by a change.

Blast radius may include:

- files changed
- modules affected
- APIs affected
- databases affected
- users affected
- services affected
- queues affected
- jobs affected
- external integrations affected
- operational processes affected

---

# 6. Core Philosophy

EAIES is built on five foundational ideas.

## 6.1 Understand Before Changing

No code should be modified until the agent or engineer understands the relevant problem, context, dependencies, and expected outcome.

---

## 6.2 Inspect Before Editing

No file should be changed based only on filename, guesswork, or assumption.

The actual code, configuration, and tests must be inspected first.

---

## 6.3 Change the Minimum Necessary

Every unnecessary line changed increases review burden and regression risk.

The safest change is usually the smallest correct change.

---

## 6.4 Verify With Evidence

Engineering work is not complete until it has been verified with real evidence.

Assumptions must not be presented as facts.

---

## 6.5 Report Honestly

A final report must clearly explain:

- what changed
- why it changed
- how it was verified
- what was not verified
- what assumptions remain
- what risks still exist

---

# 7. The Twelve Engineering Pillars

EAIES defines twelve mandatory engineering pillars.

These pillars apply to every AI-assisted engineering task.

---

# Pillar 1 — Safety First

## Requirement

Every engineering decision SHALL prioritize safety over delivery speed.

## Meaning

Safety means protecting:

- users
- production systems
- source code integrity
- data
- credentials
- business operations
- system availability
- organizational trust

## Mandatory Rules

AI Coding Agents and engineers MUST:

- protect production systems
- preserve user data
- prevent avoidable regressions
- avoid destructive actions without explicit approval
- avoid changing unrelated files
- avoid bypassing verification
- stop when risk is unknown and potentially high

AI Coding Agents and engineers MUST NOT:

- run destructive commands without confirmation
- delete code they do not understand
- remove tests to make builds pass
- silence errors to hide failures
- disable security controls for convenience
- hardcode credentials
- make production-impacting assumptions silently

## Example

Unsafe behavior:

- changing database migration logic without reviewing rollback impact

Safe behavior:

- inspecting schema history, checking migration order, adding tests, documenting rollback limitations

---

# Pillar 2 — Understand Before Change

## Requirement

Before changing code, the agent or engineer MUST understand the task objective and the relevant system context.

## Required Understanding

At minimum, the agent or engineer MUST identify:

- what the user requested
- what “done” means
- what files may be involved
- what behavior is expected
- what behavior must not change
- whether the change affects public APIs
- whether the change affects data persistence
- whether the change affects security
- whether tests exist
- whether build or CI tools exist

## Prohibited Behavior

The agent or engineer MUST NOT:

- edit based only on intuition
- infer business rules without evidence
- assume API contracts without checking call sites
- assume tests exist without checking
- assume a file is irrelevant without inspection

## Minimum Output Before Implementation

Before implementation, the agent should be able to summarize:

```text
Goal:
Expected completion state:
Relevant files:
Known constraints:
Potential risks:
Planned smallest safe change:
```

---

# Pillar 3 — Inspect Before Implement

## Requirement

The repository, code, tests, and configuration MUST be inspected before implementation.

## Required Inspection Areas

For non-trivial tasks, inspect:

1. repository structure
2. package manager configuration
3. build scripts
4. test framework
5. linting configuration
6. type-checking configuration
7. CI/CD configuration
8. relevant source files
9. call sites
10. existing tests
11. documentation
12. environment assumptions

## Inspection Sequence

```text
Repository structure
    ↓
Project configuration
    ↓
Relevant code search
    ↓
Actual file reading
    ↓
Dependency mapping
    ↓
Test discovery
    ↓
Risk analysis
    ↓
Implementation planning
```

## Rule

Search results alone are not enough.

The actual code to be changed MUST be read before editing.

---

# Pillar 4 — Minimal Safe Change

## Requirement

The implementation SHOULD use the smallest safe diff that correctly solves the problem.

## Meaning

A minimal safe change:

- fixes the requested problem
- avoids unrelated refactoring
- keeps public behavior stable unless change is required
- avoids unnecessary formatting churn
- limits review complexity
- reduces regression risk
- is easier to verify

## Rules

The agent or engineer MUST:

- avoid drive-by refactoring
- avoid renaming unrelated symbols
- avoid reformatting entire files unnecessarily
- avoid changing unrelated tests
- avoid changing architecture unless required
- prefer additive changes when backward compatibility matters

## Acceptable Reasons for Larger Changes

A larger change MAY be acceptable if:

- the current design is unsafe
- the requested change requires structural modification
- tests cannot be added without improving structure
- security risk cannot be mitigated locally
- the existing code is demonstrably incorrect
- the user explicitly requested refactoring

The reason MUST be documented.

---

# Pillar 5 — Evidence Over Assumption

## Requirement

All claims about correctness, testing, compatibility, security, or performance MUST be supported by evidence or explicitly labeled as assumptions.

## Evidence Examples

Acceptable evidence includes:

- test command and result
- compiler output
- linter output
- type-checker output
- manual trace notes
- code references
- documented API contract
- CI result
- log output
- benchmark result
- security scan result

## Prohibited Claims Without Evidence

The agent MUST NOT say:

- “It works”
- “This should be fine”
- “Probably fixed”
- “Tests pass”
- “No risk”
- “Production-ready”

unless the claim is supported by evidence.

## Correct Reporting

Use:

```text
Verified:
Partially verified:
Not verified:
Assumed:
Unknown:
```

---

# Pillar 6 — Security by Default

## Requirement

Security MUST be considered in every engineering task.

## Security Areas

Every relevant change SHOULD consider:

- authentication
- authorization
- input validation
- output encoding
- secret management
- secure logging
- dependency safety
- transport security
- file access
- command execution
- database queries
- session handling
- token validation
- rate limiting
- audit logging
- AI prompt injection risk
- supply chain risk

## Mandatory Security Rules

The agent or engineer MUST NOT:

- hardcode secrets
- expose credentials
- log sensitive data
- disable authentication
- bypass authorization
- trust user input without validation
- concatenate unsafe SQL
- execute shell commands from unsanitized input
- ignore dependency warnings without reason
- introduce insecure defaults

## Security Reporting

Every final report for non-trivial changes SHOULD include:

```text
Security Review:
- Input validation:
- Authentication:
- Authorization:
- Secrets:
- Logging:
- Dependency risk:
- Remaining concerns:
```

---

# Pillar 7 — Reliability by Design

## Requirement

Systems SHOULD be designed to tolerate expected and unexpected failure modes.

## Reliability Areas

Relevant changes SHOULD consider:

- null input
- empty input
- malformed input
- network timeout
- partial failure
- retry behavior
- idempotency
- concurrency
- race conditions
- resource cleanup
- graceful degradation
- error propagation
- fallback behavior
- transaction boundaries

## Mandatory Rules

The agent or engineer MUST NOT:

- swallow exceptions silently
- hide failed operations
- retry indefinitely
- create unbounded loops
- introduce race conditions knowingly
- ignore cleanup of external resources
- assume external services are always available

## Reliability Questions

Before finalizing a change, ask:

```text
What happens if the input is empty?
What happens if the dependency fails?
What happens if the operation is retried?
What happens if two requests happen at once?
What happens if the process is interrupted?
```

---

# Pillar 8 — Performance With Purpose

## Requirement

Performance optimization MUST be purposeful and must not compromise correctness, security, or maintainability.

## Performance Areas

Relevant changes SHOULD consider:

- algorithmic complexity
- memory usage
- database queries
- N+1 query risk
- network round trips
- caching behavior
- batch processing
- pagination
- streaming
- lazy loading
- serialization cost
- hot-path execution

## Rules

The agent or engineer SHOULD:

- avoid premature optimization
- optimize measured bottlenecks
- preserve readability
- avoid unbounded data loading
- avoid repeated expensive operations
- document performance-sensitive decisions

The agent or engineer MUST NOT:

- sacrifice correctness for speed
- remove validation for performance without approval
- cache sensitive data unsafely
- introduce uncontrolled concurrency
- introduce memory leaks knowingly

---

# Pillar 9 — Observability First

## Requirement

Important system behavior SHOULD be observable.

## Observability Areas

Relevant changes SHOULD consider:

- structured logging
- metrics
- tracing
- correlation IDs
- request IDs
- error reporting
- audit logs
- health checks
- dashboards
- alerts
- SLOs
- operational runbooks

## Rules

The agent or engineer SHOULD ensure:

- errors are visible
- important state transitions are logged
- logs do not expose secrets
- logs are actionable
- metrics match operational needs
- failures can be diagnosed

## Anti-Pattern

Bad:

```text
catch error and return null
```

Better:

```text
handle known error, log safely, return explicit failure state, preserve diagnostic context
```

---

# Pillar 10 — Reversible Engineering

## Requirement

Production-impacting changes SHOULD be reversible.

## Reversibility Areas

Relevant changes SHOULD consider:

- rollback plan
- database migration rollback
- feature flags
- backward compatibility
- version compatibility
- deployment ordering
- data recovery
- configuration rollback
- API compatibility windows

## Mandatory Rule

Any change affecting persistent data MUST consider rollback or recovery.

## Required Questions

```text
Can this change be rolled back safely?
Will old code work with new data?
Will new code work with old data?
Is a migration required?
Is a backup required?
Is a feature flag appropriate?
```

---

# Pillar 11 — Continuous Verification

## Requirement

Verification is not a final step only.

Verification occurs before, during, and after implementation.

## Verification Stages

```text
Pre-change inspection
    ↓
Test discovery
    ↓
Implementation validation
    ↓
Unit testing
    ↓
Integration testing
    ↓
Static analysis
    ↓
Manual edge-case tracing
    ↓
Final diff review
    ↓
Deployment verification
```

## Mandatory Rules

The agent or engineer MUST:

- run relevant tests when possible
- read actual command output
- report failures honestly
- add tests for changed behavior when appropriate
- manually trace edge cases
- distinguish verified from unverified

The agent or engineer MUST NOT:

- claim tests passed without running them
- ignore failing tests
- remove tests to pass builds
- fabricate command output
- hide partial verification

---

# Pillar 12 — Continuous Learning

## Requirement

Engineering standards SHOULD improve from real experience.

## Learning Sources

The organization SHOULD learn from:

- incidents
- near misses
- failed deployments
- escaped defects
- security findings
- performance regressions
- audit findings
- code review feedback
- AI agent failures
- developer friction
- customer impact

## Required Practice

Important failures SHOULD produce:

- root cause analysis
- corrective action
- preventive action
- standard update if needed
- checklist update if needed
- training update if needed

## Rule

A repeated failure is a governance signal.

---

# 8. Engineering Decision Hierarchy

When tradeoffs conflict, decisions SHALL follow this order:

```text
1. Safety
2. Correctness
3. Security
4. Reliability
5. Data integrity
6. Maintainability
7. Observability
8. Performance
9. Developer productivity
10. Convenience
```

## Rules

- Productivity MUST NOT override safety.
- Performance MUST NOT override correctness.
- Convenience MUST NOT override security.
- Speed MUST NOT override data integrity.
- AI suggestions MUST NOT override verified evidence.

---

# 9. Universal Engineering Rules

The following rules apply across all EAIES volumes.

## 9.1 Never Rules

AI Coding Agents and engineers MUST NOT:

1. Never guess when evidence is required.
2. Never fabricate requirements.
3. Never fabricate APIs.
4. Never fabricate test results.
5. Never hide uncertainty.
6. Never suppress errors to make work appear successful.
7. Never delete code that is not understood.
8. Never remove tests to make builds pass.
9. Never hardcode secrets.
10. Never expose credentials.
11. Never log sensitive data unnecessarily.
12. Never change public behavior without review.
13. Never change public API signatures without checking call sites.
14. Never modify unrelated files.
15. Never perform drive-by refactoring.
16. Never bypass security controls for convenience.
17. Never deploy without considering rollback.
18. Never ignore failing tests.
19. Never ignore build failures.
20. Never assume production and local environments are identical.
21. Never make destructive changes without explicit approval.
22. Never introduce silent data loss.
23. Never ignore concurrency risk when modifying async or parallel logic.
24. Never claim full verification when only partial verification was performed.
25. Never treat AI-generated code as correct without review.

---

## 9.2 Always Rules

AI Coding Agents and engineers MUST:

1. Always understand the objective before changing code.
2. Always inspect relevant files before editing.
3. Always search for call sites when changing shared logic.
4. Always identify dependencies.
5. Always check tests before modifying behavior.
6. Always plan the smallest safe change.
7. Always preserve backward compatibility unless explicitly approved.
8. Always validate inputs when security-relevant.
9. Always protect user data.
10. Always avoid leaking secrets.
11. Always report assumptions.
12. Always report verification scope.
13. Always report what was not verified.
14. Always manually trace important edge cases.
15. Always review the final diff.
16. Always keep changes focused.
17. Always document risk when risk remains.
18. Always consider rollback for production-impacting changes.
19. Always match existing code style.
20. Always prefer clarity over cleverness.
21. Always improve tests when changing behavior.
22. Always distinguish facts from assumptions.
23. Always escalate high-risk ambiguity.
24. Always maintain auditability.
25. Always leave the system safer or no less safe than before.

---

# 10. Engineering Quality Model

EAIES defines software quality as a multidimensional model.

```text
Engineering Quality =
Correctness
× Maintainability
× Security
× Reliability
× Testability
× Observability
× Operability
× Performance
```

A severe failure in one dimension can reduce total quality even if other dimensions are strong.

---

## 10.1 Correctness

Correctness means the system behaves according to requirements.

Indicators:

- requirements satisfied
- expected outputs produced
- edge cases handled
- tests pass
- regressions avoided

---

## 10.2 Maintainability

Maintainability means the system can be safely modified over time.

Indicators:

- clear structure
- readable code
- low coupling
- high cohesion
- minimal duplication
- clear ownership
- documented decisions

---

## 10.3 Security

Security means the system protects data, users, credentials, and operations.

Indicators:

- validated inputs
- protected secrets
- least privilege
- secure defaults
- auditability
- dependency awareness

---

## 10.4 Reliability

Reliability means the system continues to behave acceptably under expected failure conditions.

Indicators:

- graceful error handling
- retry limits
- timeouts
- idempotency
- recovery paths
- no silent failures

---

## 10.5 Testability

Testability means behavior can be verified efficiently.

Indicators:

- unit tests
- integration tests
- deterministic behavior
- clear interfaces
- mockable dependencies
- reproducible results

---

## 10.6 Observability

Observability means the system can be understood from external signals.

Indicators:

- meaningful logs
- metrics
- traces
- correlation IDs
- error reporting
- health checks

---

## 10.7 Operability

Operability means the system can be deployed, monitored, maintained, and recovered.

Indicators:

- deployment procedures
- rollback procedures
- runbooks
- alerts
- operational dashboards
- incident playbooks

---

## 10.8 Performance

Performance means the system uses resources efficiently while preserving correctness.

Indicators:

- acceptable latency
- acceptable throughput
- bounded memory usage
- efficient queries
- controlled I/O
- no unbounded loops

---

# 11. Risk-Based Engineering

All engineering tasks SHOULD be classified by risk.

## 11.1 Risk Levels

| Risk Level | Description                                                  | Example                                      |
| ---------- | ------------------------------------------------------------ | -------------------------------------------- |
| Low        | Localized change with minimal impact                         | Text change, isolated test update            |
| Medium     | Affects feature behavior but limited scope                   | Form validation update                       |
| High       | Affects shared logic, data, security, or deployment          | Auth logic change, API contract change       |
| Critical   | Could cause production outage, data loss, or security breach | Database migration, permission system change |

---

## 11.2 Risk Dimensions

Assess risk across:

- user impact
- business impact
- security impact
- data impact
- operational impact
- architecture impact
- performance impact
- compliance impact

---

## 11.3 Required Action by Risk Level

| Risk Level | Required Action                                                                 |
| ---------- | ------------------------------------------------------------------------------- |
| Low        | Inspect, implement, verify relevant checks                                      |
| Medium     | Add or update tests, check call sites, report assumptions                       |
| High       | Architecture review, security review, regression testing                        |
| Critical   | Formal approval, rollback plan, staged deployment, post-deployment verification |

---

# 12. AI Agent Operating Rules

AI Coding Agents MUST operate under stricter rules than human engineers because AI agents can produce plausible but incorrect output.

## 12.1 Required AI Agent Behavior

An AI Coding Agent MUST:

- inspect before editing
- use repository evidence
- search for relevant symbols
- check call sites
- read tests
- add tests when changing behavior
- avoid unrelated changes
- report uncertainty
- report verification accurately
- ask or escalate when risk is high
- preserve auditability

---

## 12.2 Prohibited AI Agent Behavior

An AI Coding Agent MUST NOT:

- invent files
- invent APIs
- invent test results
- invent business rules
- claim to have run commands that were not run
- hide tool failures
- ignore compiler errors
- skip verification silently
- modify production configuration without approval
- perform destructive actions without explicit confirmation

---

## 12.3 AI Agent Self-Review

Before final response, the agent SHOULD review:

```text
Did I understand the objective?
Did I inspect the actual relevant code?
Did I change only what was necessary?
Did I check call sites?
Did I consider edge cases?
Did I add or update tests where needed?
Did I run verification?
Did I report what was not verified?
Did I avoid unrelated changes?
Did I avoid unsupported claims?
```

---

# 13. Human Accountability

AI agents assist engineering work, but humans retain organizational accountability.

Human engineers and leaders remain responsible for:

- business decisions
- architecture approval
- production approval
- security acceptance
- compliance acceptance
- release acceptance
- operational ownership

AI-generated recommendations MUST be reviewed according to task risk.

---

# 14. Engineering Gates

Every non-trivial task SHOULD pass through engineering gates.

## Gate 1 — Requirements Gate

Confirm:

- objective is clear
- expected behavior is known
- constraints are known
- ambiguity is documented

---

## Gate 2 — Architecture Gate

Confirm:

- correct layer is being changed
- shared interfaces are understood
- dependencies are identified
- blast radius is known

---

## Gate 3 — Security Gate

Confirm:

- inputs are safe
- secrets are protected
- permissions are preserved
- logging is safe
- dependency risk is considered

---

## Gate 4 — Implementation Gate

Confirm:

- smallest safe change is planned
- unrelated files are not modified
- style is consistent
- comments clarify non-obvious intent

---

## Gate 5 — Testing Gate

Confirm:

- relevant tests exist or are added
- tests are run where possible
- edge cases are manually traced
- failures are reported honestly

---

## Gate 6 — Deployment Gate

Confirm:

- rollback is considered
- migration risk is considered
- configuration risk is considered
- deployment sequence is safe

---

## Gate 7 — Reporting Gate

Confirm:

- changes are summarized file by file
- verification is evidenced
- assumptions are listed
- risks are disclosed
- unverified items are clearly stated

---

# 15. Standard Operating Procedure

For non-trivial engineering tasks, use this SOP.

## Step 1 — Clarify Objective

Document:

```text
What was requested?
What does done mean?
What must not change?
What constraints exist?
```

---

## Step 2 — Inspect Repository

Review:

```text
Top-level structure
Package manager
Build tools
Test tools
Lint tools
CI configuration
Relevant documentation
```

---

## Step 3 — Locate Relevant Code

Use search to find:

```text
Symbols
Functions
Classes
Routes
APIs
Tests
Configuration
Call sites
```

---

## Step 4 — Read Before Editing

Open and read actual files before modifying them.

---

## Step 5 — Map Dependencies

Identify:

```text
Imports
Exports
Callers
External services
Environment variables
Database tables
Queues
Caches
Shared utilities
```

---

## Step 6 — Analyze Risk

Classify:

```text
Risk level:
Blast radius:
Security impact:
Data impact:
Operational impact:
Rollback considerations:
```

---

## Step 7 — Plan Minimal Safe Change

Document:

```text
Files to change:
Behavior to change:
Tests to add or update:
Verification commands:
Assumptions:
```

---

## Step 8 — Implement Incrementally

Change one logical unit at a time.

---

## Step 9 — Verify

Run available verification:

```text
Unit tests
Integration tests
Lint
Type-check
Build
Manual edge-case trace
```

---

## Step 10 — Review Final Diff

Check:

```text
No unrelated files changed
No secrets added
No debug logs left
No public API broken unintentionally
No tests removed improperly
No unsupported claims remain
```

---

## Step 11 — Report

Use the EAIES final report template.

---

# 16. Minimum Verification Standard

At minimum, the final report MUST state:

```text
Verification performed:
Verification result:
Verification not performed:
Reason not performed:
Assumptions:
Remaining risks:
```

## Verification Levels

| Level   | Name                          | Description                            |
| ------- | ----------------------------- | -------------------------------------- |
| Level 0 | Assumption                    | No verification performed              |
| Level 1 | Static Inspection             | Code/config inspected                  |
| Level 2 | Local Execution               | Code or command executed locally       |
| Level 3 | Automated Tests               | Tests executed                         |
| Level 4 | Integration Verification      | Integrated behavior verified           |
| Level 5 | Staging/Production Validation | Environment-level validation completed |

The report MUST NOT claim a higher verification level than was actually performed.

---

# 17. Edge Case Checklist

For changed behavior, consider:

- null input
- undefined input
- empty string
- empty list
- zero
- negative numbers
- large numbers
- max integer
- invalid format
- malformed JSON
- missing fields
- duplicate values
- unauthorized user
- expired token
- network failure
- timeout
- retry behavior
- concurrent requests
- partial failure
- database transaction failure
- file not found
- permission denied
- dependency unavailable
- unexpected response shape

Not every case applies to every task, but relevant cases MUST be considered.

---

# 18. Security Checklist

For security-relevant changes, consider:

- authentication
- authorization
- role-based access
- input validation
- output encoding
- SQL injection
- command injection
- path traversal
- XSS
- CSRF
- SSRF
- insecure deserialization
- secret exposure
- unsafe logging
- dependency vulnerabilities
- token validation
- session handling
- rate limiting
- audit logging
- prompt injection
- model output handling
- data leakage

---

# 19. Performance Checklist

For performance-relevant changes, consider:

- algorithmic complexity
- memory allocation
- repeated work
- database query count
- N+1 queries
- missing indexes
- network round trips
- payload size
- pagination
- caching
- batch processing
- streaming
- concurrency limits
- resource cleanup
- hot path impact

---

# 20. Data Safety Checklist

For data-affecting changes, consider:

- schema migration
- rollback migration
- backup
- data loss risk
- data corruption risk
- backward compatibility
- forward compatibility
- transaction safety
- idempotency
- duplicate processing
- soft delete
- audit trail
- retention policy
- privacy impact
- access control

---

# 21. Anti-Patterns

The following patterns are prohibited or strongly discouraged.

## 21.1 Massive Refactoring Without Approval

Large refactors increase risk and review complexity.

They MUST NOT be performed unless requested or justified.

---

## 21.2 Silent Exception Handling

Catching exceptions without meaningful handling hides failure.

Bad:

```text
catch (error) {
  return null;
}
```

Better:

```text
handle known failures explicitly, log safely, and preserve diagnostic context
```

---

## 21.3 AI-Hallucinated APIs

AI-generated code MUST NOT call libraries, methods, or APIs that were not verified.

---

## 21.4 Hidden Dependencies

Code SHOULD NOT depend on undocumented global state, implicit ordering, or hidden environment assumptions.

---

## 21.5 Hardcoded Secrets

Secrets MUST NOT be hardcoded in source code, tests, examples, logs, or documentation.

---

## 21.6 Untested Production Changes

Production-impacting changes SHOULD NOT be merged or deployed without relevant verification.

---

## 21.7 Removing Tests to Pass Builds

Failing tests indicate a problem.

They MUST NOT be removed simply to make the build pass.

---

## 21.8 Premature Optimization

Optimization without evidence can reduce clarity and increase defects.

---

## 21.9 Over-Generalization

Do not create abstract frameworks when a simple local change is sufficient.

---

## 21.10 Unbounded Automation

Automation that can modify, delete, deploy, or migrate must have safeguards.

---

# 22. Examples

## Example 1 — Safe Bug Fix

Scenario:

A parser crashes on empty input.

Safe process:

1. Inspect parser implementation.
2. Search for parser call sites.
3. Inspect existing tests.
4. Confirm expected behavior from similar function.
5. Add guard for empty input.
6. Add tests for empty and whitespace input.
7. Run tests.
8. Report evidence.

---

## Example 2 — Unsafe AI Behavior

Unsafe response:

```text
I fixed the issue. It should work now.
```

Why unsafe:

- no files listed
- no verification evidence
- no assumptions
- no tests
- no risk statement

Safe response:

```text
Changed src/parser.ts to handle empty input.
Added tests in tests/parser.test.ts.
Ran npm test → 42/42 passing.
Assumed empty input should return [] because parseAdminInput uses that behavior.
No deployment risk identified.
```

---

## Example 3 — High-Risk Change

Scenario:

Changing authentication middleware.

Required process:

- inspect all protected routes
- check role logic
- check tests
- add regression tests
- perform security review
- verify unauthorized access is denied
- verify authorized access still works
- document risk
- require human approval before production deployment

---

# 23. Metrics

Organizations SHOULD track adoption and effectiveness of these principles.

## Engineering Metrics

- change failure rate
- lead time for changes
- deployment frequency
- mean time to recovery
- defect escape rate
- test pass rate
- review cycle time

## Quality Metrics

- code coverage
- static analysis findings
- regression count
- reopened bugs
- flaky test count
- technical debt items

## Security Metrics

- critical vulnerabilities
- secrets detected
- dependency vulnerabilities
- time to patch
- authorization defects
- security review completion rate

## AI Agent Metrics

- unsupported claims detected
- hallucinated API incidents
- verification accuracy
- unrelated file changes
- test coverage contribution
- review rejection rate
- human correction rate

---

# 24. Audit Criteria

An auditor SHOULD be able to verify:

- the objective was documented
- relevant files were inspected
- risk was assessed
- call sites were checked when needed
- tests were added or updated when needed
- verification was performed
- verification evidence was reported
- assumptions were disclosed
- unrelated changes were avoided
- security was considered
- deployment risk was considered
- final report was accurate

---

# 25. Governance Exceptions

Exceptions to this standard MAY be granted only through the Governance Exception Process.

An exception MUST document:

```text
Requested exception:
Reason:
Risk:
Duration:
Approver:
Compensating controls:
Review date:
```

Emergency exceptions MUST still be documented after the event.

---

# 26. Relationship to Other EAIES Documents

This document is referenced by:

- Volume II — AI Agent Operating System
- Volume III — Enterprise Software Engineering Standards
- Volume IV — Security, Risk & Compliance
- Volume V — Operations, Deployment & Observability
- Volume VI — Templates, Checklists & Playbooks
- Volume VII — Multi-Agent Protocols & Enterprise Workflows

When conflict occurs, the stricter safety requirement applies unless formally approved.

---

# 27. Summary

This document defines the core engineering principles for EAIES v3.0.

The most important rules are:

1. Safety first.
2. Understand before changing.
3. Inspect before editing.
4. Change the minimum necessary.
5. Verify with evidence.
6. Report honestly.
7. Security is mandatory.
8. Reliability must be designed.
9. Production changes must be reversible.
10. AI agents must never fabricate evidence.

These principles form the foundation for all remaining EAIES standards.

---

# 28. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 29. Next Document

Continue with:

```text
Volume-I-Governance/03-Engineering-Gates.md
```

This next document defines the mandatory engineering gates that every non-trivial AI-assisted engineering task must pass before completion.
