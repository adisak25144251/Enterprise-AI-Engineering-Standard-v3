# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume IV — Security, Risk & Compliance

# Chapter 1 — Secure Coding

---

## Document Metadata

| Field             | Value                                                                                                                                                                                 |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-SRC-001                                                                                                                                                                         |
| Document Name     | Secure Coding                                                                                                                                                                         |
| Version           | 3.0 Draft                                                                                                                                                                             |
| Status            | Normative                                                                                                                                                                             |
| Classification    | Enterprise Engineering Standard                                                                                                                                                       |
| Owner             | Engineering Governance Board                                                                                                                                                          |
| Review Cycle      | Quarterly                                                                                                                                                                             |
| Applies To        | AI Coding Agents, Software Engineers, Security Engineers, QA Engineers, DevOps, SRE                                                                                                   |
| Related Documents | EAIES-SRC-README, EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-001, EAIES-AOS-002, EAIES-AOS-003, EAIES-AOS-004, EAIES-ENG-001, EAIES-ENG-002, EAIES-ENG-003, EAIES-ENG-004 |

---

# 1. Executive Summary

This document defines the enterprise secure coding standard for AI-assisted software engineering.

Secure Coding ensures that software is written, modified, tested, reviewed, and reported in a way that protects users, systems, data, credentials, infrastructure, and business operations.

AI Coding Agents MUST treat all generated and modified code as untrusted until inspected and verified.

The central rule is:

```text id="z1b5xz"
Write code that fails safely, validates untrusted input, protects secrets, enforces authorization, and avoids unsupported security claims.
```

Secure coding is mandatory for production-intended software.

---

# 2. Purpose

The purpose of this document is to define practical secure coding requirements for AI Coding Agents and engineering teams.

This standard helps prevent:

- broken access control
- authentication weakness
- authorization bypass
- injection vulnerabilities
- insecure file handling
- unsafe command execution
- sensitive data leakage
- secret exposure
- insecure logging
- unsafe dependency use
- insecure error handling
- weak validation
- unsafe AI tool execution
- prompt injection risk
- insecure defaults
- unsupported security claims

Secure coding must be applied during implementation, not only after code is complete.

---

# 3. Scope

This document applies to code and configuration involving:

- authentication
- authorization
- access control
- session handling
- token handling
- password handling
- input validation
- output encoding
- database queries
- file upload
- file paths
- command execution
- API security
- secrets
- encryption
- logging
- telemetry
- error handling
- dependency usage
- external service calls
- AI model inputs and outputs
- AI tool execution
- generated code
- production configuration

This document applies across all programming languages, frameworks, runtimes, deployment models, repositories, and AI Coding Agent platforms.

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword           | Meaning                                                                             |
| ----------------- | ----------------------------------------------------------------------------------- |
| MUST              | Mandatory requirement                                                               |
| MUST NOT          | Strict prohibition                                                                  |
| SHALL             | Enterprise-level mandatory requirement                                              |
| SHALL NOT         | Enterprise-level prohibition                                                        |
| SHOULD            | Strong recommendation                                                               |
| SHOULD NOT        | Strong recommendation against                                                       |
| MAY               | Optional practice                                                                   |
| UNTRUSTED INPUT   | Data from users, external systems, files, model output, logs, or network sources    |
| SECRET            | Credential, key, token, password, certificate, or sensitive authentication material |
| FAIL CLOSED       | Deny or stop operation when security state is uncertain                             |
| LEAST PRIVILEGE   | Minimum access required for the task                                                |
| SECURITY EVIDENCE | Test, scan, inspection, or review evidence supporting a security claim              |

AI Coding Agents MUST distinguish between verified security facts, assumptions, unknowns, and residual risks.

---

# 5. Definitions

## 5.1 Secure Coding

Secure Coding is the practice of designing and writing software that resists misuse, attack, accidental exposure, and unauthorized behavior.

It includes:

- validating input
- encoding output
- enforcing authentication
- enforcing authorization
- protecting secrets
- preventing injection
- handling errors safely
- logging safely
- using dependencies safely
- testing security behavior

---

## 5.2 Untrusted Input

Untrusted input is any data that may be controlled by a user, external system, AI model, file, network call, environment, or dependency.

Examples:

- HTTP request body
- query string
- headers
- cookies
- uploaded files
- form fields
- database content from external source
- webhook payload
- external API response
- log file content
- AI model output
- repository comments from untrusted source

Untrusted input MUST be validated before use in sensitive operations.

---

## 5.3 Sensitive Data

Sensitive data includes information that requires protection.

Examples:

- passwords
- tokens
- API keys
- private keys
- session IDs
- personal data
- payment data
- health data
- government identifiers
- internal security logs
- confidential business data
- customer records
- credentials
- authorization headers

Sensitive data MUST be protected in storage, transmission, logs, errors, tests, and AI interactions.

---

## 5.4 Security Control

A security control is a mechanism that reduces security risk.

Examples:

- authentication
- authorization
- input validation
- output encoding
- parameterized queries
- rate limiting
- encryption
- secret management
- audit logging
- dependency scanning
- least privilege
- secure defaults

---

## 5.5 Security Regression

A security regression is any change that weakens a security property.

Examples:

- removing authorization check
- logging tokens
- accepting invalid input
- disabling TLS verification
- weakening password requirements
- exposing internal error details
- allowing unrestricted file upload
- replacing parameterized query with string concatenation

Security regressions are high risk by default.

---

# 6. Core Secure Coding Rule

AI Coding Agents and engineers MUST follow this rule:

```text id="rh9h3l"
Never trust input.
Never expose secrets.
Never bypass authorization.
Never hide security failures.
Never claim security without evidence.
```

Every security-relevant change MUST be inspected, risk-classified, tested where practical, and reported honestly.

---

# 7. Secure Coding Principles

## 7.1 Secure by Default

Default behavior SHOULD be safe.

Examples:

- deny by default
- private by default
- least privilege by default
- no debug exposure by default
- no sensitive logging by default
- no open network access by default

---

## 7.2 Fail Closed

When security state is uncertain, the system SHOULD deny or stop the action.

Examples:

- invalid token means deny
- unknown role means deny
- missing permission means deny
- malformed authorization context means deny
- failed policy lookup means deny unless explicitly safe otherwise

---

## 7.3 Validate at Trust Boundaries

Validation MUST occur when data crosses a trust boundary.

Trust boundaries include:

- client to server
- public API to internal service
- external webhook to application
- uploaded file to processing logic
- AI model output to tool execution
- unauthenticated user to authenticated service
- low-privilege role to privileged operation

---

## 7.4 Enforce Authorization Server-Side

Client-side checks are not security controls by themselves.

Authorization MUST be enforced in trusted backend, policy, middleware, or service layers.

---

## 7.5 Protect Secrets Everywhere

Secrets MUST NOT be hardcoded, logged, exposed in error messages, stored in source control, or returned to clients.

---

## 7.6 Use Proven Security Mechanisms

Prefer established libraries, frameworks, and platform controls.

Avoid custom cryptography, custom authentication protocols, and custom password storage.

---

## 7.7 Make Security Observable

Security-relevant behavior SHOULD be auditable.

Logs should capture useful security events without exposing sensitive data.

---

## 7.8 Test Security Behavior

Security behavior SHOULD be tested where practical.

Tests should verify both allowed and denied cases.

---

# 8. Secure Coding Workflow

The secure coding workflow contains ten steps.

```text id="80xb12"
Step 1  — Identify Security Relevance
Step 2  — Identify Trust Boundaries
Step 3  — Classify Security Risk
Step 4  — Inspect Existing Security Controls
Step 5  — Design Safe Implementation
Step 6  — Implement Minimal Secure Change
Step 7  — Add Security Tests
Step 8  — Review Secrets and Sensitive Data
Step 9  — Verify Security Evidence
Step 10 — Report Residual Risk
```

Workflow diagram:

```text id="yb8d88"
Security Relevance
    ↓
Trust Boundaries
    ↓
Risk Classification
    ↓
Existing Controls
    ↓
Safe Design
    ↓
Secure Implementation
    ↓
Security Tests
    ↓
Secret / Data Review
    ↓
Verification Evidence
    ↓
Residual Risk Report
```

---

# 9. Step 1 — Identify Security Relevance

## 9.1 Objective

Determine whether the task affects security.

---

## 9.2 Security Relevance Questions

The AI Coding Agent SHOULD ask:

```text id="dnsdd2"
Does this affect authentication?
Does this affect authorization?
Does this affect user roles or permissions?
Does this process untrusted input?
Does this write to a database?
Does this execute commands?
Does this handle files?
Does this call external services?
Does this handle secrets?
Does this log sensitive data?
Does this expose data to users?
Does this use AI model output for actions?
Does this affect compliance-sensitive data?
```

If any answer is yes or unknown, security review is required.

---

## 9.3 Security Relevance Template

```text id="9sxc4g"
Security Relevance Review

Task:
Security relevant: Yes / No / Unknown
Affected area:
Trust boundary:
Sensitive data involved:
Authentication impact:
Authorization impact:
Secret impact:
Security risk level:
```

---

# 10. Step 2 — Identify Trust Boundaries

## 10.1 Objective

Identify where untrusted input enters and where privileged actions occur.

---

## 10.2 Common Trust Boundaries

Trust boundaries include:

- browser to server
- mobile app to API
- public API to internal service
- webhook to backend
- file upload to parser
- user prompt to AI model
- AI model output to tool call
- application to database
- application to shell command
- service to cloud API
- user role to admin operation

---

## 10.3 Trust Boundary Questions

```text id="9kxcdw"
Who controls this input?
Is the source authenticated?
Is the source authorized?
What validation exists?
What privileged operation follows?
Can this input affect a database query?
Can this input affect file paths?
Can this input affect command execution?
Can this input affect tool execution?
Can this input affect another user’s data?
```

---

## 10.4 Trust Boundary Template

```text id="mownfo"
Trust Boundary Review

Boundary:
Input source:
Input trusted: Yes / No
Validation location:
Privileged operation:
Security control:
Risk:
```

---

# 11. Step 3 — Classify Security Risk

## 11.1 Objective

Classify security risk before implementation.

---

## 11.2 Security Risk Levels

| Risk Level | Description                                                                                           |
| ---------- | ----------------------------------------------------------------------------------------------------- |
| Low        | No runtime security impact or documentation-only                                                      |
| Medium     | Local validation or limited security improvement                                                      |
| High       | Access control, sensitive data, public API, dependency, or file handling impact                       |
| Critical   | Secret exposure, production credential risk, encryption/key management, auth bypass, data breach risk |

---

## 11.3 Security Risk Template

```text id="xkcdhp"
Security Risk Classification

Risk level:
Risk rationale:
Potential attacker:
Potential impact:
Sensitive data:
Exploitability:
Existing controls:
Required review:
Required tests:
```

---

# 12. Step 4 — Inspect Existing Security Controls

## 12.1 Objective

Understand existing security controls before modifying security-relevant code.

---

## 12.2 Controls to Inspect

Inspect:

- authentication middleware
- authorization policy
- role mapping
- permission checks
- input validators
- output encoders
- database query builders
- file upload handlers
- command execution wrappers
- secret loaders
- logging utilities
- error handlers
- dependency configuration
- security tests
- audit logs
- CI security checks

---

## 12.3 Inspection Template

```text id="rx7rxj"
Existing Security Controls

Control:
Location:
Current behavior:
Call sites:
Tests:
Known gaps:
Risk:
```

---

# 13. Step 5 — Design Safe Implementation

## 13.1 Objective

Design the smallest secure approach that satisfies the task.

---

## 13.2 Safe Design Questions

```text id="0e99i1"
Can this fail closed?
Can this preserve least privilege?
Can this validate input before use?
Can this avoid sensitive logging?
Can this avoid new secrets?
Can this preserve backward compatibility?
Can this be tested?
Can this be rolled back?
```

---

## 13.3 Secure Design Template

```text id="cjc0zk"
Secure Design

Selected approach:
Security controls used:
Rejected alternatives:
Reason:
Least privilege:
Failure mode:
Test plan:
Residual risk:
```

---

# 14. Step 6 — Implement Minimal Secure Change

## 14.1 Objective

Implement security-relevant changes with minimal safe diff discipline.

---

## 14.2 Implementation Rules

The agent MUST:

- change only necessary files
- preserve existing security controls
- avoid broad auth rewrites unless approved
- avoid hardcoded secrets
- avoid unsafe defaults
- avoid silent security failures
- avoid bypassing validation
- avoid weakening authorization
- avoid logging sensitive data
- avoid inventing security APIs
- add tests where behavior changes

---

## 14.3 Security-Sensitive Diff Rule

Security-sensitive diffs SHOULD be small, reviewable, and evidence-backed.

A small authorization change can have large blast radius.

---

# 15. Step 7 — Add Security Tests

## 15.1 Objective

Security behavior should be verified with tests where practical.

---

## 15.2 Recommended Security Test Cases

Test relevant cases:

```text id="y88j74"
missing token denied
invalid token denied
expired token denied
unauthenticated user denied
unauthorized role denied
authorized role allowed
object owner allowed
non-owner denied
tenant isolation enforced
invalid input rejected
malicious input rejected
path traversal rejected
SQL injection attempt rejected
command injection attempt rejected
oversized file rejected
unsupported file type rejected
sensitive data not returned
```

---

## 15.3 Security Test Template

```text id="psgx57"
Security Test Plan

Security behavior:
Allowed cases:
Denied cases:
Invalid input cases:
Sensitive data cases:
Regression cases:
Test command:
```

---

# 16. Step 8 — Review Secrets and Sensitive Data

## 16.1 Objective

Ensure the change does not expose secrets or sensitive data.

---

## 16.2 Secret Review Checklist

```text id="8tc8fu"
[ ] No secrets hardcoded.
[ ] No secrets committed.
[ ] No secrets logged.
[ ] No secrets returned to clients.
[ ] No secrets included in error messages.
[ ] No secrets copied into tests.
[ ] No secrets copied into documentation.
[ ] Secret access follows least privilege.
[ ] Secret source is approved.
```

---

## 16.3 Sensitive Data Review Checklist

```text id="v26aiy"
[ ] Sensitive data classification considered.
[ ] Logs do not expose sensitive data.
[ ] Error messages do not expose sensitive data.
[ ] API responses expose only authorized data.
[ ] Test data does not contain real personal data.
[ ] AI model context does not unnecessarily include sensitive data.
[ ] Data retention and audit requirements considered where relevant.
```

---

# 17. Step 9 — Verify Security Evidence

## 17.1 Objective

Verify security-relevant claims with evidence.

---

## 17.2 Security Verification Sources

Evidence may include:

- unit tests
- integration tests
- authorization tests
- validation tests
- security scan
- dependency scan
- static analysis
- manual code review
- call-site review
- secret scan
- log review
- configuration review
- CI security job
- staging validation

---

## 17.3 Security Verification Template

```text id="c0onog"
Security Verification

Checks performed:
Commands run:
Results:
Security tests:
Static review:
Secret review:
Dependency review:
Failures:
Not verified:
Reason:
```

---

# 18. Step 10 — Report Residual Risk

## 18.1 Objective

Report remaining security risk honestly.

---

## 18.2 Residual Risk Template

```text id="96x24y"
Residual Security Risk

Risk:
Impact:
Likelihood:
Mitigation applied:
Remaining exposure:
Recommended follow-up:
Approval required:
```

---

## 18.3 Reporting Rule

The agent MUST NOT report “secure” unless the security scope and verification evidence are clearly stated.

Better:

```text id="3y2vwf"
Authorization regression tests were added and passed for missing token, normal user, and admin user. Staging validation was not performed.
```

---

# 19. Authentication Requirements

## 19.1 Authentication Rule

Authentication logic MUST verify identity before granting access to authenticated operations.

---

## 19.2 Required Considerations

Authentication changes MUST consider:

- credential verification
- token validation
- token expiration
- session expiration
- replay risk
- brute-force risk
- account lockout behavior
- password storage
- multi-factor authentication where applicable
- error message safety
- audit logging
- secure session cookies
- CSRF risk where relevant

---

## 19.3 Authentication Anti-Patterns

Bad:

```text id="i5p0pg"
Accept token without verifying signature or expiration.
```

Bad:

```text id="9xcggg"
Return different detailed errors for invalid username and invalid password.
```

Good:

```text id="g9mtmn"
Validate token signature, issuer, audience, expiration, and fail closed.
```

---

# 20. Authorization Requirements

## 20.1 Authorization Rule

Authorization MUST be enforced before privileged actions.

Authentication proves identity.

Authorization proves permission.

---

## 20.2 Required Authorization Checks

Authorization should consider:

- role
- permission
- ownership
- tenant
- object-level access
- resource state
- operation type
- policy version
- default deny behavior

---

## 20.3 Authorization Test Cases

Recommended cases:

```text id="v1530e"
unauthenticated denied
authenticated but unauthorized denied
wrong role denied
wrong tenant denied
non-owner denied
valid owner allowed
valid admin allowed
missing policy fails closed
```

---

## 20.4 Authorization Anti-Patterns

Bad:

```text id="aqwnwv"
Check role only in frontend.
```

Bad:

```text id="f2y8pj"
Allow access when permission service fails.
```

Good:

```text id="il5jc8"
Enforce authorization in backend policy layer and fail closed.
```

---

# 21. Input Validation Requirements

## 21.1 Input Validation Rule

Untrusted input MUST be validated before use in security-sensitive operations.

---

## 21.2 Validation Dimensions

Validate:

- type
- length
- format
- range
- allowed values
- required fields
- unexpected fields
- encoding
- nesting depth
- file size
- file type
- schema
- business constraints

---

## 21.3 Validation Anti-Patterns

Bad:

```text id="opw6zy"
Assume client-side validation is enough.
```

Bad:

```text id="k9svi3"
Pass raw input directly into database query or shell command.
```

Good:

```text id="mfp7rq"
Validate on the server using an explicit schema before processing.
```

---

# 22. Output Encoding Requirements

## 22.1 Output Encoding Rule

Output MUST be encoded or escaped for the context where it is used.

---

## 22.2 Encoding Contexts

Review output used in:

- HTML
- JavaScript
- CSS
- URL
- SQL
- shell
- JSON
- XML
- logs
- markdown
- templates

---

## 22.3 Output Encoding Anti-Pattern

Bad:

```text id="om9k2a"
Render user input directly into HTML.
```

Good:

```text id="6i7f9l"
Use framework-safe rendering or context-appropriate escaping.
```

---

# 23. Injection Prevention

## 23.1 Injection Rule

Untrusted input MUST NOT be concatenated into executable contexts.

Executable contexts include:

- SQL
- shell commands
- template engines
- LDAP
- XPath
- NoSQL queries
- GraphQL dynamic queries
- code evaluation
- AI tool instructions

---

## 23.2 Required Practices

Use:

- parameterized queries
- safe ORM bindings
- allowlists
- strict schemas
- context-specific escaping
- command argument arrays
- safe libraries
- no direct evaluation of untrusted strings

---

## 23.3 SQL Injection Anti-Pattern

Bad:

```text id="evp9ga"
query("SELECT * FROM users WHERE email = '" + email + "'")
```

Good:

```text id="21tyxf"
query("SELECT * FROM users WHERE email = ?", [email])
```

---

## 23.4 Command Injection Anti-Pattern

Bad:

```text id="2nl96w"
exec("convert " + filename)
```

Good:

```text id="npl7lj"
Use safe argument passing, validate filename, and avoid shell interpolation.
```

---

# 24. File Upload and File Path Requirements

## 24.1 File Handling Rule

File uploads and file paths are high-risk by default when exposed to users.

---

## 24.2 File Upload Controls

File upload handling SHOULD include:

- file size limit
- file type validation
- content validation
- filename sanitization
- storage outside executable path
- malware scanning where required
- access control
- safe download headers
- audit logging
- retention policy

---

## 24.3 File Path Controls

File path handling MUST prevent:

- path traversal
- arbitrary file read
- arbitrary file write
- overwriting sensitive files
- execution of uploaded files
- exposure of internal paths

---

## 24.4 Path Traversal Anti-Pattern

Bad:

```text id="4x1uqs"
readFile("/uploads/" + userFilename)
```

Good:

```text id="l5e7md"
Resolve against approved base directory, normalize path, and reject paths outside the base.
```

---

# 25. Error Handling Requirements

## 25.1 Error Handling Rule

Errors must be handled safely without hiding failures or exposing sensitive details.

---

## 25.2 Required Practices

Errors SHOULD:

- fail safely
- preserve diagnostic context internally
- avoid exposing stack traces to users
- avoid exposing secrets
- avoid exposing sensitive data
- produce consistent client responses
- be logged safely
- support incident investigation

---

## 25.3 Error Handling Anti-Patterns

Bad:

```text id="zl29t1"
catch error and allow request to continue
```

Bad:

```text id="g5p65s"
return stack trace and database error to client
```

Good:

```text id="mxaojj"
Log sanitized internal error and return safe client error.
```

---

# 26. Logging Requirements

## 26.1 Logging Rule

Logs must be useful for investigation but safe for users, systems, and compliance.

---

## 26.2 Do Not Log

Logs MUST NOT include:

- passwords
- tokens
- API keys
- private keys
- authorization headers
- session IDs
- full payment data
- raw personal data beyond policy
- sensitive files
- secret environment variables

---

## 26.3 Recommended Security Logs

Security logs SHOULD include:

- authentication success/failure
- authorization denial
- permission change
- suspicious input
- rate limit trigger
- secret rotation event
- admin action
- security configuration change

Logs should include correlation identifiers where available.

---

# 27. Secret Handling Requirements

## 27.1 Secret Rule

Secrets MUST be stored and accessed only through approved secure mechanisms.

---

## 27.2 Secret Handling Requirements

Secrets SHOULD be:

- stored in secret manager or secure runtime configuration
- rotated according to policy
- scoped by least privilege
- excluded from logs
- excluded from source control
- excluded from test fixtures
- excluded from AI prompts unless explicitly necessary and approved

---

## 27.3 Secret Exposure Response

If a secret is exposed, the agent MUST report it and recommend:

```text id="1wm1xj"
1. Revoke or rotate the secret.
2. Remove exposure from code/logs/history where possible.
3. Investigate access.
4. Record incident evidence.
5. Update controls to prevent recurrence.
```

Detailed controls are defined in:

```text id="xoqtls"
Volume-IV-Security-Risk-Compliance/03-Secret-Management.md
```

---

# 28. Dependency Security Requirements

## 28.1 Dependency Rule

Dependencies MUST be treated as supply chain risk.

---

## 28.2 Dependency Review

Before adding or updating dependencies, review:

- necessity
- package reputation
- version
- known vulnerabilities
- transitive dependencies
- license risk
- maintenance status
- breaking changes
- package source
- lock file impact

---

## 28.3 Dependency Anti-Patterns

Bad:

```text id="82xx7t"
Add a large new dependency for a simple utility function.
```

Bad:

```text id="2q8cij"
Upgrade all packages without reviewing breaking changes.
```

Good:

```text id="hsrs5t"
Use existing dependency where appropriate or add targeted dependency with review evidence.
```

---

# 29. Cryptography Requirements

## 29.1 Cryptography Rule

Do not implement custom cryptography.

Use approved, well-maintained cryptographic libraries and platform services.

---

## 29.2 Required Practices

Cryptographic code MUST consider:

- approved algorithms
- secure random generation
- key storage
- key rotation
- encryption at rest
- encryption in transit
- password hashing
- certificate validation
- replay protection
- downgrade protection

---

## 29.3 Cryptography Anti-Patterns

Bad:

```text id="t3wgnd"
Write custom encryption algorithm.
```

Bad:

```text id="4934jh"
Store passwords with plain hashing without salt and work factor.
```

Good:

```text id="0yhniu"
Use approved password hashing and managed key storage.
```

---

# 30. API Security Requirements

## 30.1 API Security Rule

APIs MUST enforce authentication, authorization, validation, rate control, and safe error behavior according to risk.

---

## 30.2 API Security Checklist

```text id="eymat1"
[ ] Authentication required where needed.
[ ] Authorization enforced server-side.
[ ] Input schema validated.
[ ] Output exposes only authorized data.
[ ] Rate limiting considered.
[ ] Error messages are safe.
[ ] Sensitive fields excluded.
[ ] Pagination or limits applied.
[ ] Audit logging considered.
[ ] Contract tests added where relevant.
```

---

# 31. AI-Specific Secure Coding Requirements

## 31.1 AI Output Rule

AI model output MUST be treated as untrusted input.

AI output MUST NOT directly control privileged actions without validation and policy checks.

---

## 31.2 Prompt Injection Controls

When AI processes untrusted content, controls SHOULD include:

- instruction/data separation
- tool permission boundaries
- allowlisted actions
- human approval for destructive actions
- validation of model-proposed commands
- redaction of sensitive data
- output filtering where appropriate
- audit logging

---

## 31.3 AI Tool Execution Rule

AI tool execution must follow least privilege.

The system SHOULD restrict:

- file access
- shell commands
- network access
- database writes
- email sending
- deployment actions
- credential access

---

## 31.4 AI Security Anti-Pattern

Bad:

```text id="e6jzq5"
Execute shell command generated from user-controlled prompt without validation.
```

Good:

```text id="ow2a5d"
Validate command against allowlist, require approval for risky action, and execute with least privilege.
```

---

# 32. Secure Coding Requirements by Risk Level

## 32.1 Low Risk

Examples:

- security documentation correction
- comment clarification
- non-runtime checklist update

Minimum controls:

- confirm no runtime security impact
- report no behavior change if true

---

## 32.2 Medium Risk

Examples:

- local validation improvement
- safe error message update
- non-sensitive logging change

Minimum controls:

- inspect relevant code
- validate trust boundary
- add tests where practical
- report verification

---

## 32.3 High Risk

Examples:

- authorization change
- authentication middleware change
- file upload change
- public API security behavior
- dependency security update

Minimum controls:

- security risk classification
- call-site review
- security tests
- compatibility review
- residual risk report
- human review recommendation

---

## 32.4 Critical Risk

Examples:

- secret exposure
- encryption/key management change
- production credential rotation
- auth system migration
- data breach risk
- destructive security migration

Minimum controls:

- formal security review
- incident or risk owner identification
- approval record
- rollback or recovery plan
- audit evidence
- post-change verification plan

---

# 33. Secure Coding Checklist

Before completing security-relevant work, confirm:

```text id="l971ws"
[ ] Security relevance assessed.
[ ] Trust boundaries identified.
[ ] Risk level classified.
[ ] Existing security controls inspected.
[ ] Authentication impact reviewed.
[ ] Authorization impact reviewed.
[ ] Input validation reviewed.
[ ] Output encoding reviewed.
[ ] Injection risk reviewed.
[ ] File handling risk reviewed.
[ ] Command execution risk reviewed.
[ ] Secret exposure risk reviewed.
[ ] Sensitive logging risk reviewed.
[ ] Dependency risk reviewed.
[ ] AI-specific risk reviewed where relevant.
[ ] Security tests added or updated where practical.
[ ] Verification evidence reported.
[ ] Residual risk disclosed.
```

---

# 34. Secure Coding Anti-Patterns

## 34.1 Missing Authorization

Bad:

```text id="ruj0pb"
Endpoint checks login but not whether the user owns the resource.
```

Good:

```text id="0pl79z"
Endpoint checks identity, role, ownership, and tenant before returning data.
```

---

## 34.2 Trusting Client Input

Bad:

```text id="1gdfpi"
Client sends isAdmin=true and server accepts it.
```

Good:

```text id="g0fib7"
Server derives permissions from trusted identity and policy source.
```

---

## 34.3 Logging Credentials

Bad:

```text id="4y0ob3"
logger.info({ authorizationHeader })
```

Good:

```text id="ob5e2h"
logger.info({ userId, requestId, authResult })
```

---

## 34.4 Weak Error Security

Bad:

```text id="m6ss1s"
Return database stack trace to public API caller.
```

Good:

```text id="gk7cql"
Return safe error code while logging sanitized diagnostic details internally.
```

---

## 34.5 Unsafe AI Tool Use

Bad:

```text id="bddicg"
Model reads untrusted text and executes any command it suggests.
```

Good:

```text id="xi24e4"
Model output is validated, constrained, and approved before tool execution.
```

---

# 35. Examples

## 35.1 Example — Authorization Fix

Task:

Normal users can access an admin-only route.

Secure approach:

```text id="dfj56s"
1. Inspect route protection.
2. Inspect authorization middleware.
3. Inspect role policy.
4. Search protected route call sites.
5. Add tests for normal user denied and admin allowed.
6. Verify tests.
7. Report high security risk and residual deployment risk.
```

Report example:

```text id="qgezfp"
Security Review:
- Authorization impact: High
- Added admin role enforcement in policy layer.
- Added regression tests for normal user denied and admin allowed.
- Staging validation not performed.
- Security review recommended before production.
```

---

## 35.2 Example — SQL Injection Prevention

Task:

User search endpoint builds SQL from query string.

Secure approach:

```text id="h4z7m9"
1. Treat query string as untrusted input.
2. Validate length and format.
3. Use parameterized query.
4. Add injection attempt test.
5. Verify normal search still works.
```

---

## 35.3 Example — File Upload Safety

Task:

Allow users to upload profile images.

Secure controls:

```text id="qvb3ng"
- file size limit
- allowed MIME type and extension validation
- content validation where practical
- random server-side filename
- storage outside executable path
- access control on retrieval
- safe error messages
- malware scanning if required by policy
```

---

## 35.4 Example — Secret Exposure

Task:

A hardcoded API key is found in repository.

Required response:

```text id="j5wyx1"
1. Do not repeat the secret in the report.
2. Remove the hardcoded secret.
3. Load secret from approved secret source.
4. Recommend immediate rotation.
5. Review logs and history where relevant.
6. Add secret scanning if missing.
```

---

# 36. Security Evidence Register

For high-risk and critical-risk work, teams SHOULD maintain a Security Evidence Register.

Template:

```text id="3fq2kk"
Security Evidence Register

Task:
Risk level:
Security area:
Controls changed:
Tests added:
Commands run:
Results:
Secret review:
Dependency review:
Residual risk:
Approver:
Date:
```

Example:

```text id="7ofj2d"
Task: Admin route authorization fix
Risk level: High
Security area: Authorization
Controls changed:
- Admin role enforcement added
Tests added:
- normal user denied
- admin user allowed
Commands run:
- npm test -- auth
Results:
- 16/16 passing
Residual risk:
- Staging route validation not performed
Approver:
- Security review required before deployment
Date:
- 2026-01-01
```

---

# 37. Secure Coding Metrics

Organizations SHOULD track:

- security defects found in review
- security regressions
- authorization defect count
- authentication defect count
- injection defect count
- secret exposure incidents
- sensitive logging incidents
- vulnerable dependency age
- security test coverage
- security review completion rate
- high-risk changes without review
- AI-generated security defect rate
- unsupported security claims
- mean time to remediate security findings

---

# 38. Audit Criteria

An auditor SHOULD be able to confirm:

- security relevance was assessed
- trust boundaries were identified
- risk level was classified
- existing controls were inspected
- authentication impact was reviewed
- authorization impact was reviewed
- input validation was reviewed
- output encoding was reviewed
- injection risk was reviewed
- secrets were protected
- sensitive logging was avoided
- security tests were added or updated where practical
- verification evidence exists
- residual risk was disclosed
- high-risk work had appropriate review recommendation
- no unsupported security claims were made

---

# 39. Relationship to Other EAIES Documents

This document builds on:

```text id="8jk10p"
Volume-IV-Security-Risk-Compliance/README.md
```

It operationalizes:

```text id="vnr3b6"
Volume-III-Engineering/01-Architecture-Review.md
Volume-III-Engineering/02-Code-Modification-Policy.md
Volume-III-Engineering/03-Testing-Standard.md
```

It depends on AI Agent operating discipline from:

```text id="7h22af"
Volume-II-Agent-Operating-System/02-Inspect-Before-Change.md
Volume-II-Agent-Operating-System/03-Minimal-Safe-Diff.md
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
```

It is followed by:

```text id="hl71n3"
Volume-IV-Security-Risk-Compliance/02-OWASP-Checklist.md
Volume-IV-Security-Risk-Compliance/03-Secret-Management.md
Volume-IV-Security-Risk-Compliance/04-Compliance-Mapping.md
```

---

# 40. Summary

Secure Coding ensures that AI-assisted engineering work protects users, systems, data, credentials, and operations.

The essential rules are:

```text id="u2vseh"
Validate untrusted input.
Encode output by context.
Enforce authorization server-side.
Protect secrets.
Prevent injection.
Handle files safely.
Execute commands safely.
Log safely.
Use dependencies carefully.
Treat AI output as untrusted.
Verify security behavior with evidence.
Report residual risk honestly.
```

AI Coding Agents MUST NOT rely on plausible-looking code for security.

Secure code must be inspected, tested, verified, and auditable.

---

# 41. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 42. Next Document

Continue with:

```text id="sn4mt7"
Volume-IV-Security-Risk-Compliance/02-OWASP-Checklist.md
```

This next document defines the OWASP-aligned security checklist for AI-assisted software engineering review and audit.
