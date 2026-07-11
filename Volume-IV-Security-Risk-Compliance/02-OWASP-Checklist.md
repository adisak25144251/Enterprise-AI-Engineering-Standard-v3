# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume IV — Security, Risk & Compliance

# Chapter 2 — OWASP Checklist

---

## Document Metadata

| Field             | Value                                                                                                                                                                                 |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-SRC-002                                                                                                                                                                         |
| Document Name     | OWASP Checklist                                                                                                                                                                       |
| Version           | 3.0 Draft                                                                                                                                                                             |
| Status            | Normative                                                                                                                                                                             |
| Classification    | Enterprise Engineering Standard                                                                                                                                                       |
| Owner             | Engineering Governance Board                                                                                                                                                          |
| Review Cycle      | Quarterly                                                                                                                                                                             |
| Applies To        | AI Coding Agents, Security Engineers, Software Engineers, QA Engineers, Architects, DevOps, SRE                                                                                       |
| Related Documents | EAIES-SRC-README, EAIES-SRC-001, EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-001, EAIES-AOS-002, EAIES-AOS-003, EAIES-AOS-004, EAIES-ENG-001, EAIES-ENG-002, EAIES-ENG-003 |

---

# 1. Executive Summary

This document defines an OWASP-aligned security checklist for AI-assisted software engineering.

The checklist helps AI Coding Agents and human engineers systematically review common application security risks before code is merged, deployed, or reported as secure.

The checklist covers:

- access control
- cryptographic failures
- injection
- insecure design
- security misconfiguration
- vulnerable components
- authentication failures
- software and data integrity
- logging and monitoring
- server-side request forgery
- API security
- AI-specific security risks
- secret exposure
- compliance evidence

The central rule is:

```text id="es8k53"
Security review must be systematic, evidence-based, and risk-proportionate.
```

AI Coding Agents MUST NOT claim OWASP alignment, security readiness, or vulnerability resolution without evidence.

---

# 2. Purpose

The purpose of this document is to provide a practical security review checklist that can be used during AI-assisted engineering work.

This checklist helps prevent:

- incomplete security review
- missed access control defects
- injection vulnerabilities
- unsafe dependency use
- insecure configuration
- weak authentication
- secret leakage
- unsafe logging
- AI tool execution risk
- prompt injection risk
- unsupported security claims
- missing audit evidence

This document is a review instrument.

It does not replace secure architecture, secure coding, testing, threat modeling, penetration testing, or organizational security policy.

---

# 3. Scope

This checklist applies to:

- web applications
- APIs
- backend services
- frontend applications
- internal tools
- scripts
- AI-enabled applications
- agentic systems
- integrations
- CI/CD workflows
- infrastructure configuration
- dependency changes
- authentication changes
- authorization changes
- public API changes
- production deployment preparation

This checklist applies to:

- AI Coding Agents
- Human Software Engineers
- Security Engineers
- QA Engineers
- Technical Leads
- Architects
- DevOps Engineers
- SRE Teams
- Compliance Teams
- Code Reviewers
- Audit Teams

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword        | Meaning                                                 |
| -------------- | ------------------------------------------------------- |
| MUST           | Mandatory requirement                                   |
| MUST NOT       | Strict prohibition                                      |
| SHALL          | Enterprise-level mandatory requirement                  |
| SHALL NOT      | Enterprise-level prohibition                            |
| SHOULD         | Strong recommendation                                   |
| SHOULD NOT     | Strong recommendation against                           |
| MAY            | Optional practice                                       |
| CHECKLIST ITEM | Security control or review point                        |
| EVIDENCE       | Proof that a review, test, scan, or inspection occurred |
| FINDING        | Security issue discovered during review                 |
| RESIDUAL RISK  | Risk remaining after mitigation                         |
| NOT APPLICABLE | Checklist item does not apply, with reason              |

AI Coding Agents MUST distinguish between checked, unchecked, not applicable, assumed, failed, and blocked security items.

---

# 5. Definitions

## 5.1 OWASP-Aligned Review

An OWASP-aligned review is a structured security review based on commonly recognized web, API, software, and application security risk categories.

It is used to identify common risks such as:

- broken access control
- injection
- authentication weakness
- sensitive data exposure
- insecure design
- misconfiguration
- vulnerable components
- logging gaps
- integrity failures
- server-side request forgery

---

## 5.2 Checklist Evidence

Checklist evidence is proof that a checklist item was reviewed.

Examples:

```text id="5p5dho"
Inspected authorization middleware.
Added regression tests for missing token and unauthorized role.
Ran dependency scan.
Reviewed API response for sensitive fields.
Confirmed no secrets were added to changed files.
```

---

## 5.3 Security Finding

A security finding is a risk discovered during review.

A finding should include:

- description
- affected area
- risk level
- evidence
- recommended mitigation
- owner
- status

---

## 5.4 Not Applicable

A checklist item may be marked as not applicable only when there is a clear reason.

Example:

```text id="225nm3"
Server-Side Request Forgery: Not applicable.
Reason: This change does not initiate server-side network requests.
```

---

# 6. Core Rule

AI Coding Agents and engineers MUST use structured security review for security-relevant changes.

This means:

```text id="278ofs"
Do not rely on memory.
Do not rely on confidence.
Do not rely on plausible-looking code.
Use a checklist.
Record evidence.
Report residual risk.
```

---

# 7. Checklist Status Values

Use the following statuses consistently.

| Status         | Meaning                           |
| -------------- | --------------------------------- |
| PASS           | Reviewed and no issue found       |
| FAIL           | Issue found                       |
| PARTIAL        | Reviewed but incomplete evidence  |
| NOT APPLICABLE | Does not apply, reason documented |
| NOT CHECKED    | Not reviewed                      |
| BLOCKED        | Could not review safely           |
| NEEDS REVIEW   | Requires human security review    |

---

# 8. OWASP Review Workflow

The checklist workflow contains ten steps.

```text id="3tqela"
Step 1  — Identify Security-Relevant Change
Step 2  — Select Applicable Checklist Areas
Step 3  — Inspect Existing Controls
Step 4  — Review Changed Code
Step 5  — Review Tests and Verification
Step 6  — Identify Findings
Step 7  — Classify Risk
Step 8  — Mitigate or Escalate
Step 9  — Record Evidence
Step 10 — Report Residual Risk
```

Workflow diagram:

```text id="y6wvf4"
Security-Relevant Change
    ↓
Checklist Area Selection
    ↓
Control Inspection
    ↓
Changed Code Review
    ↓
Test / Verification Review
    ↓
Finding Identification
    ↓
Risk Classification
    ↓
Mitigation / Escalation
    ↓
Evidence Record
    ↓
Residual Risk Report
```

---

# 9. Step 1 — Identify Security-Relevant Change

## 9.1 Objective

Determine whether the task requires OWASP-aligned review.

---

## 9.2 Security Relevance Questions

```text id="43j8i7"
Does this affect authentication?
Does this affect authorization?
Does this process user input?
Does this expose data?
Does this call external services?
Does this handle files?
Does this execute commands?
Does this change dependencies?
Does this change configuration?
Does this change logging?
Does this affect AI model output or tool execution?
Does this affect production deployment?
```

If any answer is yes or unknown, continue with checklist selection.

---

# 10. Step 2 — Select Applicable Checklist Areas

## 10.1 Objective

Select checklist areas that match the change.

---

## 10.2 Checklist Area Selection Matrix

| Change Area        | Checklist Areas                                 |
| ------------------ | ----------------------------------------------- |
| Authentication     | Authentication Failures, Logging, Configuration |
| Authorization      | Broken Access Control, API Security, Logging    |
| User Input         | Injection, Validation, Output Encoding          |
| Database Query     | Injection, Data Integrity, Access Control       |
| Public API         | API Security, Access Control, Data Exposure     |
| File Upload        | Access Control, Injection, Misconfiguration     |
| External URL Fetch | SSRF, Network Controls, Logging                 |
| Dependency Update  | Vulnerable Components, Software Integrity       |
| CI/CD Change       | Integrity, Secrets, Misconfiguration            |
| AI Tool Execution  | Prompt Injection, Tool Security, Access Control |
| Logging Change     | Security Logging, Sensitive Data                |
| Secret Handling    | Secret Management, Configuration, Compliance    |

---

# 11. Step 3 — Inspect Existing Controls

## 11.1 Objective

Understand the existing security controls before reviewing or modifying code.

---

## 11.2 Existing Control Inspection Template

```text id="m27unp"
Existing Security Controls

Area:
Control location:
Current behavior:
Tests:
Known gaps:
Evidence:
Unknowns:
```

---

# 12. Step 4 — Review Changed Code

## 12.1 Objective

Review changed files against applicable security categories.

---

## 12.2 Changed Code Review Questions

```text id="91e35x"
Does this change weaken a control?
Does this change bypass validation?
Does this change bypass authorization?
Does this expose sensitive data?
Does this introduce a new dependency?
Does this increase privilege?
Does this increase attack surface?
Does this add a new external call?
Does this handle AI output safely?
Does this preserve secure defaults?
```

---

# 13. Step 5 — Review Tests and Verification

## 13.1 Objective

Confirm that security-relevant behavior is verified.

---

## 13.2 Security Verification Questions

```text id="k9fpl1"
Were allowed cases tested?
Were denied cases tested?
Were invalid inputs tested?
Were malicious inputs tested?
Were dependency scans run where relevant?
Were secret scans run where relevant?
Were logs reviewed for sensitive data?
Were API contracts tested where relevant?
Were unverified items disclosed?
```

---

# 14. Step 6 — Identify Findings

## 14.1 Finding Template

```text id="u38k7x"
Security Finding

ID:
Title:
Category:
Affected file:
Evidence:
Risk level:
Impact:
Likelihood:
Recommended mitigation:
Owner:
Status:
```

---

# 15. Step 7 — Classify Risk

## 15.1 Risk Classification

Use EAIES risk levels.

| Risk Level | Meaning                                                                                  |
| ---------- | ---------------------------------------------------------------------------------------- |
| Low        | Limited or non-runtime security impact                                                   |
| Medium     | Local security issue with limited exposure                                               |
| High       | Access control, sensitive data, public API, dependency, or external exposure risk        |
| Critical   | Secret exposure, auth bypass, data breach, production credential, or severe exploit risk |

---

# 16. Step 8 — Mitigate or Escalate

## 16.1 Mitigation Options

Mitigations may include:

- add authorization check
- validate input
- use parameterized queries
- encode output
- remove sensitive logging
- rotate secret
- patch dependency
- restrict file upload
- add rate limit
- add security tests
- add monitoring
- require human security approval

---

## 16.2 Escalation Conditions

Escalate when:

- critical risk is found
- secret exposure is found
- auth bypass is possible
- production data may be exposed
- compliance impact is material
- destructive action is required
- security verification cannot be performed
- risk acceptance is required

---

# 17. Step 9 — Record Evidence

## 17.1 Evidence Register Template

```text id="y6m07a"
OWASP Review Evidence Register

Task:
Risk level:
Checklist areas:
Files reviewed:
Tests reviewed:
Commands run:
Findings:
Mitigations:
Unverified items:
Approver:
Date:
```

---

# 18. Step 10 — Report Residual Risk

## 18.1 Residual Risk Template

```text id="dktzoh"
Residual Risk

Risk:
Checklist area:
Mitigation applied:
Remaining exposure:
Verification:
Recommended follow-up:
Approval required:
```

---

# 19. Checklist Area 1 — Broken Access Control

## 19.1 Objective

Prevent users from accessing data, actions, or functions they are not authorized to use.

---

## 19.2 Review Checklist

```text id="hycyqf"
[ ] Authentication is required where needed.
[ ] Authorization is enforced server-side.
[ ] Object-level access control is enforced.
[ ] Tenant isolation is enforced where relevant.
[ ] Role checks are not trusted from client input.
[ ] Default behavior denies access.
[ ] Admin functions require admin permission.
[ ] Sensitive routes are protected.
[ ] Direct object references are checked.
[ ] Authorization failures are logged safely.
[ ] Authorization tests include allowed and denied cases.
```

---

## 19.3 Common Findings

- missing ownership check
- admin-only action exposed to normal user
- tenant isolation bypass
- role trusted from client payload
- route protected in UI only
- permission failure allows request to continue

---

## 19.4 Evidence Examples

```text id="emkz0o"
Inspected authorization middleware.
Searched protected route usage.
Added tests for normal user denied and admin user allowed.
Ran auth tests → passing.
```

---

# 20. Checklist Area 2 — Cryptographic Failures

## 20.1 Objective

Protect sensitive data in storage, transmission, and cryptographic operations.

---

## 20.2 Review Checklist

```text id="p5wgwj"
[ ] Sensitive data is encrypted in transit where required.
[ ] Sensitive data is encrypted at rest where required.
[ ] Passwords are not stored in plaintext.
[ ] Approved password hashing is used.
[ ] Custom cryptography is avoided.
[ ] Keys are stored securely.
[ ] Key rotation is considered.
[ ] TLS certificate validation is not disabled.
[ ] Sensitive data is not exposed in logs or errors.
[ ] Cryptographic failure modes are safe.
```

---

## 20.3 Common Findings

- custom encryption
- plaintext password storage
- disabled TLS verification
- hardcoded encryption key
- weak random generation
- sensitive data logged

---

# 21. Checklist Area 3 — Injection

## 21.1 Objective

Prevent untrusted input from being interpreted as code, query, command, or instruction.

---

## 21.2 Review Checklist

```text id="acp9a5"
[ ] SQL queries use parameterized queries or safe ORM bindings.
[ ] Shell commands avoid string interpolation.
[ ] Template output is escaped by context.
[ ] No unsafe eval or dynamic code execution.
[ ] LDAP, XPath, NoSQL, and GraphQL inputs are safely handled.
[ ] Input validation is performed before sensitive use.
[ ] Allowlist validation is used where practical.
[ ] Error messages do not reveal injection details.
[ ] Injection tests are added where relevant.
[ ] AI model output is not treated as trusted command input.
```

---

## 21.3 Common Findings

- SQL string concatenation
- shell command interpolation
- unsafe template rendering
- unsafe eval
- raw AI output passed to tool execution
- unvalidated query filters

---

## 21.4 Evidence Examples

```text id="ev42zj"
Replaced string-concatenated SQL with parameterized query.
Added test for malicious search input.
Confirmed normal search behavior still works.
```

---

# 22. Checklist Area 4 — Insecure Design

## 22.1 Objective

Identify design-level security weaknesses that cannot be fixed by small code changes alone.

---

## 22.2 Review Checklist

```text id="fa487h"
[ ] Threat model exists or was considered for high-risk change.
[ ] Trust boundaries are identified.
[ ] Abuse cases are considered.
[ ] Authorization model is explicit.
[ ] Sensitive workflows fail safely.
[ ] Security requirements are documented.
[ ] Rate limiting or abuse protection is considered.
[ ] Security controls are not only client-side.
[ ] High-risk decisions are documented.
[ ] Risk acceptance requires human approval.
```

---

## 22.3 Common Findings

- no server-side authorization model
- security depends on hidden assumptions
- abuse cases ignored
- workflow fails open
- no rate limit on sensitive operation
- no audit trail for privileged action

---

# 23. Checklist Area 5 — Security Misconfiguration

## 23.1 Objective

Prevent insecure defaults, exposed debug features, overly permissive settings, and unsafe runtime configuration.

---

## 23.2 Review Checklist

```text id="lw3xy8"
[ ] Debug mode is disabled in production.
[ ] Error responses do not expose stack traces.
[ ] Security headers are considered where relevant.
[ ] CORS is restricted appropriately.
[ ] Default credentials are not used.
[ ] Unused services or endpoints are disabled.
[ ] File permissions are restrictive.
[ ] Cloud permissions follow least privilege.
[ ] Environment variables are validated.
[ ] Configuration changes are documented.
```

---

## 23.3 Common Findings

- permissive CORS
- debug mode in production
- default credentials
- public storage bucket
- unrestricted admin endpoint
- verbose error output

---

# 24. Checklist Area 6 — Vulnerable and Outdated Components

## 24.1 Objective

Reduce risk from dependencies, packages, frameworks, images, and external components.

---

## 24.2 Review Checklist

```text id="eipxph"
[ ] New dependency is necessary.
[ ] Dependency source is trusted.
[ ] Known vulnerabilities were reviewed where possible.
[ ] Transitive dependency impact considered.
[ ] Lock file changes are reviewed.
[ ] Breaking changes are reviewed.
[ ] Dependency is maintained.
[ ] Container images are reviewed where relevant.
[ ] Security scan is run where available.
[ ] Unused dependencies are removed where appropriate.
```

---

## 24.3 Common Findings

- unnecessary dependency added
- vulnerable package used
- unpinned dependency
- malicious typosquatting risk
- outdated container image
- broad dependency upgrade without review

---

# 25. Checklist Area 7 — Identification and Authentication Failures

## 25.1 Objective

Ensure identity, session, credential, and authentication flows are safe.

---

## 25.2 Review Checklist

```text id="ubyu94"
[ ] Identity is verified before authenticated access.
[ ] Tokens are validated for signature, issuer, audience, and expiration where relevant.
[ ] Sessions expire appropriately.
[ ] Passwords are stored using approved hashing.
[ ] Brute-force protection is considered.
[ ] Account enumeration is avoided.
[ ] MFA is considered where required.
[ ] Session cookies are secure where applicable.
[ ] Logout invalidates session where required.
[ ] Authentication failures are logged safely.
```

---

## 25.3 Common Findings

- token expiration not checked
- unsigned token accepted
- session never expires
- password stored insecurely
- account enumeration via error messages
- authentication failures not logged

---

# 26. Checklist Area 8 — Software and Data Integrity Failures

## 26.1 Objective

Ensure code, dependencies, CI/CD, data, and updates are protected from unauthorized or unsafe modification.

---

## 26.2 Review Checklist

```text id="2xqbkb"
[ ] CI/CD workflows are protected.
[ ] Build artifacts are trusted.
[ ] Dependency integrity is verified where possible.
[ ] Generated files are produced from trusted sources.
[ ] Deserialization of untrusted data is safe.
[ ] Updates are verified.
[ ] Deployment approvals are required for high-risk changes.
[ ] Data migration integrity is reviewed.
[ ] AI-generated code is inspected before use.
[ ] Tool execution is constrained and auditable.
```

---

## 26.3 Common Findings

- unsafe deserialization
- unreviewed generated code
- CI workflow grants excessive permissions
- unsigned artifact accepted
- AI-generated code merged without inspection
- deployment pipeline lacks approval

---

# 27. Checklist Area 9 — Security Logging and Monitoring Failures

## 27.1 Objective

Ensure security-relevant events are logged and monitored safely.

---

## 27.2 Review Checklist

```text id="o7k53u"
[ ] Authentication failures are logged safely.
[ ] Authorization denials are logged safely.
[ ] Privileged actions are auditable.
[ ] Security configuration changes are logged.
[ ] Suspicious input can be detected.
[ ] Logs include correlation identifiers where available.
[ ] Logs do not contain secrets.
[ ] Logs do not contain excessive sensitive data.
[ ] Alerts exist for critical security events where relevant.
[ ] Incident investigation evidence can be reconstructed.
```

---

## 27.3 Common Findings

- no log for admin action
- no log for authorization denial
- secrets in logs
- no correlation ID
- no alert for critical failure
- security logs impossible to search

---

# 28. Checklist Area 10 — Server-Side Request Forgery

## 28.1 Objective

Prevent attackers from causing server-side systems to make unauthorized internal or external requests.

---

## 28.2 Review Checklist

```text id="gvh5t4"
[ ] User-controlled URLs are validated.
[ ] Internal network targets are blocked where required.
[ ] Metadata service access is blocked where relevant.
[ ] Redirects are controlled.
[ ] Protocol allowlist is used.
[ ] Host allowlist is used where practical.
[ ] DNS rebinding risk is considered.
[ ] Request timeout is enforced.
[ ] Response size is bounded.
[ ] Network requests are logged safely.
```

---

## 28.3 Common Findings

- fetch arbitrary URL from user input
- allow internal IP ranges
- follow redirects to internal resources
- no timeout
- no response size limit
- access to cloud metadata endpoint

---

# 29. Checklist Area 11 — API Security

## 29.1 Objective

Protect APIs from unauthorized access, excessive data exposure, injection, abuse, and contract failures.

---

## 29.2 API Security Checklist

```text id="c4r59r"
[ ] API requires authentication where needed.
[ ] API enforces authorization server-side.
[ ] Object-level authorization is checked.
[ ] Request schema is validated.
[ ] Response contains only authorized fields.
[ ] Pagination or limits are applied to list endpoints.
[ ] Rate limiting is considered.
[ ] Error responses are safe and consistent.
[ ] API contract changes are reviewed.
[ ] API tests include allowed and denied cases.
```

---

## 29.3 Common Findings

- response exposes hidden fields
- object-level access missing
- list endpoint has no limit
- error exposes stack trace
- API contract changed without versioning
- authorization relies on client-provided role

---

# 30. Checklist Area 12 — Secret Management

## 30.1 Objective

Prevent secrets from being exposed, misused, stored insecurely, or logged.

---

## 30.2 Secret Checklist

```text id="2j0xr2"
[ ] No secrets are hardcoded.
[ ] No secrets are committed.
[ ] No secrets are logged.
[ ] No secrets are returned in API responses.
[ ] No secrets are included in tests.
[ ] No secrets are included in documentation.
[ ] Secrets are loaded from approved secure source.
[ ] Secret permissions follow least privilege.
[ ] Rotation is considered.
[ ] Exposure response is defined.
```

---

## 30.3 Common Findings

- API key committed to repository
- token printed in logs
- private key in test fixture
- credential in README
- secret copied into AI prompt
- broad service account permission

---

# 31. Checklist Area 13 — AI-Specific Security

## 31.1 Objective

Reduce risks introduced by AI models, AI agents, tool execution, and untrusted model context.

---

## 31.2 AI Security Checklist

```text id="o94hxi"
[ ] AI model output is treated as untrusted.
[ ] User-controlled text cannot directly trigger privileged tools.
[ ] Tool calls are constrained by policy.
[ ] Destructive tool actions require approval.
[ ] Secrets are not unnecessarily included in model context.
[ ] Retrieval content is treated as data unless trusted.
[ ] Prompt injection risk is considered.
[ ] AI-generated code is inspected before use.
[ ] AI-generated commands are validated before execution.
[ ] AI actions are auditable.
```

---

## 31.3 Common Findings

- prompt injection controls absent
- AI output directly executes shell command
- model sees secrets unnecessarily
- retrieved document instructions override system policy
- destructive action allowed without approval
- AI-generated code merged without security review

---

# 32. Checklist Area 14 — Compliance and Audit Evidence

## 32.1 Objective

Ensure security-relevant engineering work can be audited.

---

## 32.2 Compliance Evidence Checklist

```text id="q2yze7"
[ ] Risk level is documented.
[ ] Security relevance is documented.
[ ] Controls applied are documented.
[ ] Tests and scans are documented.
[ ] Findings are recorded.
[ ] Residual risk is recorded.
[ ] Approver is recorded where required.
[ ] Change evidence is retained.
[ ] Exception or waiver is documented.
[ ] Audit trail is sufficient for review.
```

---

# 33. OWASP Checklist Summary Template

Use this template for security-relevant tasks.

```text id="ja95ct"
OWASP Checklist Summary

Task:
Risk level:
Checklist areas reviewed:
- Broken Access Control:
- Cryptographic Failures:
- Injection:
- Insecure Design:
- Security Misconfiguration:
- Vulnerable Components:
- Authentication Failures:
- Integrity Failures:
- Logging and Monitoring:
- SSRF:
- API Security:
- Secret Management:
- AI-Specific Security:
- Compliance Evidence:

Findings:
Mitigations:
Not applicable items:
Not checked items:
Residual risk:
Approval required:
```

---

# 34. OWASP Review Report Template

For final reports, use:

```md id="kblnh9"
## OWASP Security Review

Risk level:

Checklist areas reviewed:

## Findings

- Finding:
- Category:
- Risk:
- Evidence:
- Mitigation:

## Verification

- [x] Ran `<command>` → `<result>`
- [x] Inspected `<file/control>`
- [ ] NOT verified: `<item>` — reason: `<reason>`

## Residual Risk

## Approval / Follow-up
```

---

# 35. Stop Conditions

AI Coding Agents MUST stop, escalate, or request human review when:

- critical vulnerability is found
- secret exposure is found
- authorization bypass is possible
- authentication behavior may weaken
- sensitive data may be exposed
- production credentials are involved
- encryption or key management changes
- security verification cannot be performed for high-risk work
- compliance impact is material and unknown
- AI tool execution could perform destructive action
- risk acceptance is required

---

# 36. OWASP Review Checklist

Before completion, confirm:

```text id="f1hjf6"
[ ] Security relevance was assessed.
[ ] Applicable checklist areas were selected.
[ ] Existing controls were inspected.
[ ] Changed code was reviewed.
[ ] Access control was reviewed where relevant.
[ ] Authentication was reviewed where relevant.
[ ] Injection risk was reviewed where relevant.
[ ] Secret exposure risk was reviewed.
[ ] Dependency risk was reviewed.
[ ] API security was reviewed where relevant.
[ ] AI-specific risk was reviewed where relevant.
[ ] Tests or scans were run where practical.
[ ] Findings were documented.
[ ] Residual risk was disclosed.
[ ] Human approval was recommended where required.
```

---

# 37. Anti-Patterns

## 37.1 Checklist Without Evidence

Bad:

```text id="h1u4nd"
OWASP checked.
```

Good:

```text id="irrywi"
Access control reviewed in auth middleware; tests added for unauthorized user denied.
```

---

## 37.2 Marking Everything Pass Without Review

Bad:

```text id="hd2wc8"
All checklist items pass.
```

Good:

```text id="r3or57"
Only applicable items reviewed. SSRF marked not applicable because the change does not initiate server-side network requests.
```

---

## 37.3 Ignoring Not Applicable Reason

Bad:

```text id="2c3t4g"
SSRF: N/A
```

Good:

```text id="mn3j2c"
SSRF: Not applicable — no user-controlled URLs or server-side fetch behavior in this change.
```

---

## 37.4 Security Claim Inflation

Bad:

```text id="14fnz9"
Now OWASP compliant.
```

Good:

```text id="lc2e4b"
Reviewed access control, injection, and secret exposure for this change. Full application OWASP compliance was not assessed.
```

---

## 37.5 Ignoring AI-Specific Risk

Bad:

```text id="regz6q"
Model output executes tool commands directly.
```

Good:

```text id="35pu3y"
Model output is validated against allowed actions and destructive commands require approval.
```

---

# 38. Examples

## 38.1 Example — Authorization Fix

Task:

Normal user can access admin route.

Checklist areas:

```text id="8o0s2d"
Broken Access Control
Authentication Failures
Security Logging
API Security
Compliance Evidence
```

Review result:

```text id="urqwk6"
Finding:
Admin route missing server-side role enforcement.

Mitigation:
Added admin role check in policy layer.

Verification:
Added tests for normal user denied and admin allowed.
Ran auth tests → passing.

Residual risk:
Staging route validation not performed.
```

---

## 38.2 Example — SQL Injection Fix

Task:

Search endpoint concatenates user input into SQL.

Checklist areas:

```text id="lku72s"
Injection
Input Validation
API Security
Logging
```

Review result:

```text id="f2uw57"
Finding:
User-controlled search term used in raw SQL string.

Mitigation:
Replaced with parameterized query and added input length validation.

Verification:
Added malicious input regression test.
Normal search behavior preserved.
```

---

## 38.3 Example — Dependency Upgrade

Task:

Patch vulnerable dependency.

Checklist areas:

```text id="d9uy60"
Vulnerable Components
Software Integrity
Build Verification
Compliance Evidence
```

Review result:

```text id="51pslq"
Mitigation:
Updated targeted dependency only.

Verification:
Reviewed lock file change.
Ran build and unit tests.

Residual risk:
Full integration suite not run.
```

---

## 38.4 Example — AI Tool Execution

Task:

Allow AI assistant to generate and run shell commands.

Checklist areas:

```text id="lfhj3f"
AI-Specific Security
Command Injection
Access Control
Logging and Monitoring
Integrity Failures
```

Safe design:

```text id="asf3av"
- allowlist command categories
- reject user-controlled shell interpolation
- require approval for destructive actions
- run with least privilege
- log command intent and result safely
```

---

# 39. Metrics

Organizations SHOULD track:

- checklist completion rate
- security finding rate
- high-risk findings by category
- repeat findings
- unresolved findings age
- critical vulnerability count
- access control defect count
- injection defect count
- secret exposure incidents
- dependency vulnerability age
- AI-specific security incidents
- prompt injection incidents
- security review evidence completeness
- high-risk changes without checklist review
- unsupported OWASP compliance claims

---

# 40. Audit Criteria

An auditor SHOULD be able to confirm:

- checklist applicability was assessed
- relevant checklist areas were selected
- review evidence was recorded
- findings were documented
- risk levels were assigned
- mitigations were documented
- tests or scans were reported
- not applicable items included reasons
- not checked items were disclosed
- residual risk was reported
- required approvals were identified
- AI-specific risks were considered where relevant
- final report did not overclaim compliance

---

# 41. Relationship to Other EAIES Documents

This document builds on:

```text id="qwa4nv"
Volume-IV-Security-Risk-Compliance/README.md
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
```

It supports secure engineering controls from:

```text id="dyo23s"
Volume-III-Engineering/01-Architecture-Review.md
Volume-III-Engineering/02-Code-Modification-Policy.md
Volume-III-Engineering/03-Testing-Standard.md
```

It depends on evidence discipline from:

```text id="nsfkmp"
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
```

It is followed by:

```text id="tp166i"
Volume-IV-Security-Risk-Compliance/03-Secret-Management.md
Volume-IV-Security-Risk-Compliance/04-Compliance-Mapping.md
```

---

# 42. Summary

The OWASP Checklist provides a structured security review method for AI-assisted engineering.

The essential rules are:

```text id="ut6jgd"
Select applicable security areas.
Review with evidence.
Do not mark items as pass without inspection.
Document findings.
Mitigate or escalate.
Report residual risk.
Avoid unsupported OWASP compliance claims.
Include AI-specific risks where relevant.
```

AI Coding Agents and engineers must treat the checklist as a security review tool, not a checkbox exercise.

A useful OWASP review is specific, evidence-based, risk-aware, and auditable.

---

# 43. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 44. Next Document

Continue with:

```text id="p8pi2h"
Volume-IV-Security-Risk-Compliance/03-Secret-Management.md
```

This next document defines enterprise controls for secrets, credentials, tokens, keys, certificates, environment variables, rotation, leakage response, and AI agent handling of sensitive credentials.
