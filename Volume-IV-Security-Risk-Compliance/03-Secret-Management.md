# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume IV — Security, Risk & Compliance

# Chapter 3 — Secret Management

---

## Document Metadata

| Field             | Value                                                                                                                                                                  |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-SRC-003                                                                                                                                                          |
| Document Name     | Secret Management                                                                                                                                                      |
| Version           | 3.0 Draft                                                                                                                                                              |
| Status            | Normative                                                                                                                                                              |
| Classification    | Enterprise Engineering Standard                                                                                                                                        |
| Owner             | Engineering Governance Board                                                                                                                                           |
| Review Cycle      | Quarterly                                                                                                                                                              |
| Applies To        | AI Coding Agents, Software Engineers, Security Engineers, DevOps, SRE, Platform Engineers, Compliance Teams                                                            |
| Related Documents | EAIES-SRC-README, EAIES-SRC-001, EAIES-SRC-002, EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-001, EAIES-AOS-002, EAIES-AOS-003, EAIES-AOS-004, EAIES-ENG-002 |

---

# 1. Executive Summary

This document defines the enterprise standard for managing secrets, credentials, keys, tokens, certificates, and sensitive runtime configuration in AI-assisted software engineering.

Secrets are among the highest-risk assets in software systems.

A leaked secret may allow unauthorized access to:

- production systems
- cloud accounts
- databases
- APIs
- customer data
- internal services
- CI/CD pipelines
- deployment environments
- payment systems
- AI tools and external platforms

The central rule is:

```text id="nq6vot"
Secrets must never be hardcoded, logged, exposed, copied into reports, or handled by AI agents unless explicitly required and controlled.
```

AI Coding Agents MUST treat secrets as sensitive security assets and MUST NOT repeat or reveal secret values.

---

# 2. Purpose

The purpose of this document is to define how secrets must be identified, stored, accessed, rotated, redacted, audited, and handled during software engineering work.

This standard helps prevent:

- hardcoded credentials
- committed API keys
- leaked tokens
- secrets in logs
- secrets in screenshots
- secrets in test fixtures
- secrets in documentation
- secrets in AI prompts
- secrets in final reports
- excessive credential permissions
- stale credentials
- missing rotation
- unsafe local development secrets
- insecure CI/CD secret handling
- production credential exposure

Secret management is mandatory for secure, compliant, and auditable engineering.

---

# 3. Scope

This document applies to:

- passwords
- API keys
- access tokens
- refresh tokens
- session secrets
- private keys
- SSH keys
- TLS certificates
- OAuth client secrets
- webhook signing secrets
- database credentials
- cloud credentials
- service account keys
- encryption keys
- signing keys
- CI/CD secrets
- environment variables containing sensitive values
- AI provider keys
- third-party integration credentials
- production configuration secrets

This document applies to:

- source code
- test code
- configuration
- environment files
- CI/CD pipelines
- deployment manifests
- infrastructure-as-code
- documentation
- logs
- monitoring systems
- error reports
- screenshots
- issue trackers
- pull requests
- AI prompts
- AI agent memory or context
- final reports

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword         | Meaning                                                                   |
| --------------- | ------------------------------------------------------------------------- |
| MUST            | Mandatory requirement                                                     |
| MUST NOT        | Strict prohibition                                                        |
| SHALL           | Enterprise-level mandatory requirement                                    |
| SHALL NOT       | Enterprise-level prohibition                                              |
| SHOULD          | Strong recommendation                                                     |
| SHOULD NOT      | Strong recommendation against                                             |
| MAY             | Optional practice                                                         |
| SECRET          | Credential, token, key, certificate, or sensitive authentication material |
| REDACTION       | Replacing sensitive value with safe placeholder                           |
| ROTATION        | Replacing a secret with a new value and revoking the old value            |
| LEAST PRIVILEGE | Minimum permissions required                                              |
| EXPOSURE        | Any unauthorized or uncontrolled disclosure of a secret                   |
| VAULT           | Approved secure secret storage system                                     |

AI Coding Agents MUST distinguish between secret names, secret references, and secret values.

Secret names may sometimes be safe to mention.

Secret values MUST NOT be repeated.

---

# 5. Definitions

## 5.1 Secret

A secret is any value that grants access, proves identity, signs data, decrypts data, or authorizes an operation.

Examples:

```text id="9z8shb"
API key
Database password
OAuth client secret
Private key
JWT signing secret
Webhook signing secret
Cloud access key
Service account credential
Encryption key
Session signing key
```

---

## 5.2 Secret Reference

A secret reference is a pointer to a secret without revealing the secret value.

Examples:

```text id="jghymq"
DATABASE_URL
OPENAI_API_KEY
STRIPE_SECRET_KEY
AWS_ACCESS_KEY_ID
GITHUB_TOKEN
PAYMENT_WEBHOOK_SECRET
```

Secret references may be discussed when needed.

Secret values must be protected.

---

## 5.3 Secret Exposure

Secret exposure occurs when a secret value appears in an unsafe place.

Unsafe places include:

- source code
- repository history
- logs
- screenshots
- chat messages
- AI prompts
- issue comments
- pull requests
- documentation
- test fixtures
- public storage
- CI output
- monitoring dashboards
- error reports

---

## 5.4 Redaction

Redaction is the safe masking of a secret value.

Examples:

```text id="w82e7f"
sk_live_************************
ghp_****************************
AKIA****************
<REDACTED_SECRET>
```

Redaction should preserve enough context for investigation without exposing the usable credential.

---

## 5.5 Secret Rotation

Secret rotation is the process of replacing a secret with a new value and revoking or disabling the old value.

Rotation is required when:

- a secret is exposed
- a secret may have been exposed
- an employee or system no longer needs access
- policy rotation interval is reached
- provider recommends rotation
- privilege scope changes
- incident response requires it

---

# 6. Core Secret Management Rule

AI Coding Agents and engineers MUST follow this rule:

```text id="jtn0cr"
Do not create secrets in code.
Do not store secrets in source control.
Do not print secrets in logs.
Do not include secrets in AI prompts.
Do not repeat secrets in final reports.
Do not use secrets beyond least privilege.
Rotate exposed secrets immediately.
```

Secret handling must be explicit, controlled, and auditable.

---

# 7. Secret Management Principles

## 7.1 Secrets Are High-Value Assets

Secrets can grant access to systems and data.

Treat every secret as sensitive unless proven otherwise.

---

## 7.2 Never Hardcode Secrets

Secrets MUST NOT be embedded directly in:

- source code
- scripts
- tests
- configuration committed to repository
- Dockerfiles
- deployment manifests
- documentation
- generated code

---

## 7.3 Use Approved Secret Stores

Production secrets SHOULD be stored in approved secret storage systems, such as:

- cloud secret manager
- vault service
- encrypted CI/CD secret store
- managed key management service
- secure runtime configuration service

---

## 7.4 Least Privilege

Secrets SHOULD grant only the access required.

Avoid:

- broad admin tokens
- production credentials in development
- shared credentials
- long-lived credentials where short-lived credentials are available
- credentials with unused permissions

---

## 7.5 Separate Environments

Development, staging, and production secrets MUST be separated.

Production secrets MUST NOT be used in local development unless explicitly approved under controlled conditions.

---

## 7.6 Redact by Default

Any secret-like value in logs, reports, errors, or AI conversations MUST be redacted.

---

## 7.7 Rotate on Exposure

If a secret is exposed or suspected to be exposed, rotation is required.

Removing it from code is not enough.

---

## 7.8 AI Agents Must Minimize Secret Handling

AI Coding Agents SHOULD avoid viewing, storing, copying, summarizing, or transmitting secret values.

When a task requires secret references, use placeholders.

---

# 8. Secret Management Workflow

The standard secret management workflow contains ten steps.

```text id="ao6hwv"
Step 1  — Identify Secret Relevance
Step 2  — Classify Secret Type
Step 3  — Determine Approved Secret Source
Step 4  — Prevent Hardcoding
Step 5  — Validate Runtime Access
Step 6  — Review Logging and Error Paths
Step 7  — Review CI/CD Handling
Step 8  — Scan for Exposure
Step 9  — Rotate if Exposed
Step 10 — Report Safely
```

Workflow diagram:

```text id="dkxd18"
Secret Relevance
    ↓
Secret Classification
    ↓
Approved Secret Source
    ↓
No Hardcoding
    ↓
Runtime Access Review
    ↓
Log / Error Review
    ↓
CI/CD Review
    ↓
Exposure Scan
    ↓
Rotation if Needed
    ↓
Safe Report
```

---

# 9. Step 1 — Identify Secret Relevance

## 9.1 Objective

Determine whether the task touches secrets or secret-like values.

---

## 9.2 Secret Relevance Questions

The AI Coding Agent SHOULD ask:

```text id="7j1cgd"
Does this task involve credentials?
Does this task involve API keys?
Does this task involve environment variables?
Does this task involve database access?
Does this task involve cloud access?
Does this task involve third-party integrations?
Does this task involve CI/CD secrets?
Does this task involve tokens or certificates?
Does this task involve authentication or signing?
Does this task involve encryption keys?
Does this task involve logs or error reports that may include secrets?
```

If any answer is yes or unknown, secret management controls apply.

---

## 9.3 Secret Relevance Template

```text id="59jxac"
Secret Relevance Review

Task:
Secret relevant: Yes / No / Unknown
Secret type:
Secret value present: Yes / No / Unknown
Secret reference only: Yes / No
Environment:
Risk level:
Required action:
```

---

# 10. Step 2 — Classify Secret Type

## 10.1 Objective

Classify the secret to determine risk and required handling.

---

## 10.2 Secret Classification Table

| Secret Type             | Examples                        | Typical Risk    |
| ----------------------- | ------------------------------- | --------------- |
| Public identifier       | Client ID, project ID           | Low / Medium    |
| Development secret      | Local test token                | Medium          |
| Staging secret          | Staging API key                 | Medium / High   |
| Production secret       | Production database password    | High / Critical |
| Signing secret          | JWT secret, webhook secret      | High / Critical |
| Encryption key          | KMS key, private key            | Critical        |
| Cloud admin credential  | Cloud root/admin key            | Critical        |
| CI/CD deployment token  | Deploy key, pipeline token      | High / Critical |
| AI provider key         | Model API key                   | High            |
| Payment provider secret | Payment API key, webhook secret | Critical        |

---

## 10.3 Classification Template

```text id="xd3y2m"
Secret Classification

Secret reference:
Secret type:
Environment:
Privilege level:
Expiration:
Rotation policy:
Owner:
Risk level:
```

---

# 11. Step 3 — Determine Approved Secret Source

## 11.1 Objective

Secrets must come from approved secure sources.

---

## 11.2 Approved Sources

Approved sources MAY include:

- cloud secret manager
- enterprise vault
- encrypted CI/CD secret store
- container orchestrator secret
- managed identity
- workload identity
- environment variable injected at runtime
- secure local development secret file excluded from source control

---

## 11.3 Unapproved Sources

Secrets MUST NOT come from:

- committed `.env` file
- source code constant
- README file
- plain text spreadsheet
- chat message
- AI prompt
- screenshot
- ticket comment
- shared document without access control
- copied production config
- personal note file

---

## 11.4 Secret Source Template

```text id="vkyldo"
Secret Source Review

Secret reference:
Approved source:
Runtime injection method:
Access control:
Audit logging:
Local development handling:
Fallback behavior:
Risk:
```

---

# 12. Step 4 — Prevent Hardcoding

## 12.1 Objective

Ensure no secret values are embedded in repository content.

---

## 12.2 Hardcoding Prohibition

The following are prohibited:

```text id="ektgjy"
const apiKey = "real-secret-value"
DATABASE_URL=postgres://user:password@host/db
private_key = "-----BEGIN PRIVATE KEY-----..."
password = "P@ssw0rd!"
token: "ghp_real_token"
```

---

## 12.3 Acceptable Placeholder Examples

Use placeholders instead:

```text id="0hl0as"
OPENAI_API_KEY=<REDACTED>
DATABASE_URL=<REDACTED_DATABASE_URL>
STRIPE_SECRET_KEY=<SET_IN_SECRET_MANAGER>
JWT_SECRET=<INJECTED_AT_RUNTIME>
```

---

## 12.4 Hardcoding Review Template

```text id="z548om"
Hardcoding Review

Files reviewed:
Secret-like patterns found:
Real secrets found:
Placeholders used:
Action taken:
Rotation required: Yes / No
```

---

# 13. Step 5 — Validate Runtime Access

## 13.1 Objective

Ensure the application can access secrets securely at runtime.

---

## 13.2 Runtime Access Questions

```text id="y3sdy4"
How is the secret injected?
Who can read the secret?
Is access scoped by environment?
Is access logged or auditable?
What happens if the secret is missing?
Does the application fail safely?
Is the secret cached?
Is cache lifetime bounded?
```

---

## 13.3 Missing Secret Behavior

When a required secret is missing, the system SHOULD fail safely.

For critical secrets:

- fail startup
- disable affected feature safely
- return safe error
- avoid insecure fallback
- log sanitized diagnostic information

---

## 13.4 Runtime Access Template

```text id="s0gzhm"
Runtime Secret Access

Secret reference:
Injection method:
Required at startup: Yes / No
Failure mode:
Access scope:
Auditability:
Caching:
Risk:
```

---

# 14. Step 6 — Review Logging and Error Paths

## 14.1 Objective

Ensure secrets cannot appear in logs, traces, errors, telemetry, or reports.

---

## 14.2 Logging Prohibition

Logs MUST NOT include:

- full tokens
- full API keys
- passwords
- private keys
- database URLs with credentials
- authorization headers
- cookies containing session values
- signed URLs where unsafe
- refresh tokens
- credential-bearing request bodies

---

## 14.3 Safe Logging Examples

Bad:

```text id="frlkxg"
logger.info("Using API key", apiKey)
logger.error("Database URL", process.env.DATABASE_URL)
logger.debug("Authorization", req.headers.authorization)
```

Good:

```text id="62lxod"
logger.info("External API configured", { provider: "payment", configured: true })
logger.error("Database connection failed", { reason: "connection_error", requestId })
logger.warn("Authorization failed", { userId, requestId, reason: "invalid_token" })
```

---

## 14.4 Log Review Template

```text id="7ryqxo"
Secret Logging Review

Files reviewed:
Log statements reviewed:
Error paths reviewed:
Telemetry reviewed:
Secret exposure found: Yes / No
Redaction applied:
Remaining risk:
```

---

# 15. Step 7 — Review CI/CD Handling

## 15.1 Objective

Ensure CI/CD pipelines handle secrets safely.

---

## 15.2 CI/CD Secret Requirements

CI/CD secrets SHOULD:

- be stored in encrypted CI/CD secret store
- be scoped to the minimum required repository or environment
- be restricted by branch or environment where possible
- be masked in logs
- not be printed by scripts
- not be available to untrusted pull requests
- be rotated when exposed
- have access reviewed periodically

---

## 15.3 CI/CD Risk Questions

```text id="qcx1ma"
Can untrusted pull requests access secrets?
Can scripts echo secrets?
Are secrets masked in logs?
Are deployment tokens scoped?
Are production secrets restricted to protected branches?
Are environment approvals required?
Are artifact uploads free of secrets?
```

---

## 15.4 CI/CD Review Template

```text id="rblbq4"
CI/CD Secret Review

Pipeline:
Secrets used:
Scope:
Protected environment:
Log masking:
Untrusted PR exposure:
Deployment permission:
Rotation policy:
Risk:
```

---

# 16. Step 8 — Scan for Exposure

## 16.1 Objective

Detect secret exposure before merge or deployment.

---

## 16.2 Exposure Scan Targets

Scan:

- changed files
- repository history where relevant
- `.env` files
- config files
- logs
- CI output
- test fixtures
- documentation
- screenshots
- generated files
- build artifacts
- Docker images
- deployment manifests

---

## 16.3 Secret-Like Patterns

Secret scanning SHOULD look for patterns such as:

```text id="03ia1n"
api_key
apikey
secret
token
password
passwd
private_key
client_secret
access_key
refresh_token
authorization
bearer
DATABASE_URL
```

---

## 16.4 Exposure Scan Template

```text id="hs3e7r"
Secret Exposure Scan

Scope:
Tool or method:
Findings:
False positives:
Confirmed secrets:
Action taken:
Rotation required:
```

---

# 17. Step 9 — Rotate if Exposed

## 17.1 Objective

Ensure exposed secrets are no longer usable.

---

## 17.2 Rotation Rule

If a secret value is exposed, it MUST be rotated or revoked.

Removing the value from code is not enough.

---

## 17.3 Rotation Procedure

When exposure is found:

```text id="dq7cvn"
1. Stop further exposure.
2. Identify secret type and owner.
3. Revoke or rotate the exposed secret.
4. Replace runtime secret securely.
5. Review access logs where available.
6. Remove exposure from active files.
7. Review repository history and artifacts.
8. Add detection/prevention controls.
9. Document incident or security finding.
10. Verify affected systems still work.
```

---

## 17.4 Rotation Template

```text id="a7dgo7"
Secret Rotation Record

Secret reference:
Exposure location:
Exposure time:
Owner:
Rotation completed: Yes / No
Old secret revoked: Yes / No
New source:
Systems updated:
Verification:
Follow-up:
```

---

# 18. Step 10 — Report Safely

## 18.1 Objective

Report secret-related work without exposing secret values.

---

## 18.2 Safe Reporting Rules

The agent MUST:

- refer to secret references, not values
- redact exposed values
- avoid copying credential fragments unnecessarily
- avoid including screenshots containing secrets
- avoid showing raw logs containing secrets
- describe risk without repeating the secret
- recommend rotation when exposure occurred

---

## 18.3 Safe Report Example

Good:

```text id="f8y1id"
Found a hardcoded value assigned to PAYMENT_API_KEY.
The value was removed and replaced with runtime secret reference.
Immediate rotation is required because the secret value appeared in repository content.
```

Bad:

```text id="69i1bf"
Found secret: sk_live_...
```

---

# 19. Environment Variables

## 19.1 Environment Variable Rule

Environment variables may be used as secret references but must be injected securely.

---

## 19.2 Environment File Rules

Files such as `.env`, `.env.local`, `.env.production`, and local secret files MUST be handled carefully.

Recommended:

```text id="miwnvj"
.env.example       → allowed with placeholders only
.env.local         → local only, excluded from source control
.env.production    → must not be committed with real values
```

---

## 19.3 Environment Example File

Allowed:

```text id="0msxks"
DATABASE_URL=<SET_IN_SECRET_MANAGER>
OPENAI_API_KEY=<SET_LOCALLY>
JWT_SECRET=<GENERATE_SECURE_VALUE>
```

Not allowed:

```text id="hb16qc"
DATABASE_URL=postgres://admin:realpassword@prod/db
OPENAI_API_KEY=real-key-value
JWT_SECRET=real-secret-value
```

---

# 20. Local Development Secrets

## 20.1 Local Secret Rule

Local development secrets must not become repository secrets.

---

## 20.2 Local Development Requirements

Local secrets SHOULD:

- be stored outside source control
- be ignored by `.gitignore`
- use low-privilege development credentials
- avoid production access
- expire where practical
- be documented as references only
- use placeholders in examples

---

## 20.3 Local Secret Checklist

```text id="pq8l27"
[ ] Local secret file excluded from source control.
[ ] Example file uses placeholders.
[ ] Development credential is low privilege.
[ ] Production secret is not used locally.
[ ] Local setup guide does not include real values.
```

---

# 21. Production Secrets

## 21.1 Production Secret Rule

Production secrets are high risk and require strict controls.

---

## 21.2 Production Requirements

Production secrets MUST:

- be stored in approved secure secret store
- be access-controlled
- be auditable where possible
- be scoped to production only
- be excluded from development and test environments
- be rotated on exposure
- be protected from untrusted CI workflows
- be removed from logs and errors

---

## 21.3 Production Stop Conditions

Stop and escalate when:

- production secret appears in code
- production secret appears in logs
- production secret appears in AI prompt
- production secret is used in development
- production secret is available to untrusted PRs
- production secret has broad admin privilege
- production secret exposure cannot be assessed

---

# 22. Service Accounts and Machine Credentials

## 22.1 Service Account Rule

Service accounts must use least privilege and be owned.

---

## 22.2 Requirements

Service accounts SHOULD have:

- named owner
- purpose
- minimum permissions
- environment scope
- rotation policy
- audit logging
- expiration where possible
- no shared human use
- no unnecessary admin access

---

## 22.3 Service Account Review Template

```text id="smqciy"
Service Account Review

Account:
Purpose:
Owner:
Environment:
Permissions:
Least privilege confirmed:
Rotation policy:
Audit logging:
Risk:
```

---

# 23. Certificates and Private Keys

## 23.1 Private Key Rule

Private keys MUST be protected as critical secrets.

---

## 23.2 Certificate and Key Requirements

Private keys SHOULD:

- be stored in approved key store or secret manager
- be encrypted at rest
- have restricted access
- have rotation or renewal process
- not be committed
- not be copied into logs
- not be sent to AI tools unnecessarily

Certificates SHOULD have:

- owner
- expiration monitoring
- renewal process
- deployment procedure
- rollback plan

---

# 24. AI Agent Handling of Secrets

## 24.1 AI Agent Secret Rule

AI Coding Agents MUST minimize exposure to secrets.

AI agents SHOULD work with references, placeholders, and configuration names instead of secret values.

---

## 24.2 AI Agent Must Not

AI Coding Agents MUST NOT:

```text id="qxmlk1"
[ ] Ask users to paste production secrets unless absolutely required.
[ ] Repeat secret values in responses.
[ ] Store secret values in memory.
[ ] Include secret values in generated code.
[ ] Include secret values in tests.
[ ] Include secret values in documentation.
[ ] Include secret values in final reports.
[ ] Print secret-bearing logs without redaction.
[ ] Suggest committing .env files with real values.
[ ] Use production secrets for examples.
```

---

## 24.3 AI Agent Should

AI Coding Agents SHOULD:

```text id="0vv181"
[ ] Use placeholders.
[ ] Refer to environment variable names only.
[ ] Recommend approved secret manager.
[ ] Recommend least privilege.
[ ] Recommend rotation after exposure.
[ ] Redact any secret-like value seen.
[ ] Warn when secret handling is unsafe.
[ ] Avoid unnecessary secret collection.
```

---

## 24.4 AI Prompt Secret Safety

Secrets SHOULD NOT be inserted into prompts.

If a user includes a secret in a prompt, the agent SHOULD:

- avoid repeating it
- recommend rotation if exposure risk exists
- continue using a placeholder
- explain safe handling steps

---

# 25. Secret Exposure Incident Response

## 25.1 Exposure Severity

Secret exposure risk depends on:

- environment
- privilege level
- duration of exposure
- repository visibility
- access logs
- whether secret is active
- whether secret grants write access
- whether sensitive data is accessible
- whether production is affected

---

## 25.2 Immediate Response

When secret exposure is discovered:

```text id="txc7j4"
1. Do not repeat the secret.
2. Redact the value.
3. Notify owner or security contact.
4. Rotate or revoke the secret.
5. Remove exposed value from active locations.
6. Review access logs.
7. Assess blast radius.
8. Record incident evidence.
9. Add prevention controls.
10. Verify systems after rotation.
```

---

## 25.3 Exposure Report Template

```text id="5eesde"
Secret Exposure Report

Secret reference:
Environment:
Exposure location:
Exposure confirmed: Yes / No
Secret repeated in report: No
Risk level:
Immediate action:
Rotation status:
Owner:
Access review:
Residual risk:
Follow-up:
```

---

# 26. Secret Management by Risk Level

## 26.1 Low Risk

Examples:

- placeholder update
- documentation about secret reference
- `.env.example` correction

Minimum controls:

- confirm no real secret value
- use placeholders
- report no secret exposure if verified

---

## 26.2 Medium Risk

Examples:

- development API key handling
- local secret setup
- non-production environment variable change

Minimum controls:

- avoid commit
- use least privilege
- document setup safely
- verify `.gitignore`
- avoid logging

---

## 26.3 High Risk

Examples:

- staging or production API key handling
- CI/CD deployment token
- database credential reference
- payment provider secret
- AI provider key

Minimum controls:

- approved secret store
- restricted access
- log review
- CI/CD review
- rotation policy
- security review

---

## 26.4 Critical Risk

Examples:

- exposed production secret
- exposed private key
- cloud admin credential
- encryption key exposure
- active payment credential exposure
- CI/CD production deployment token exposure

Minimum controls:

- immediate escalation
- rotation or revocation
- incident record
- access log review
- blast radius assessment
- prevention control update
- approval and audit evidence

---

# 27. Secret Management Checklist

Before completing secret-relevant work, confirm:

```text id="7o9q55"
[ ] Secret relevance was assessed.
[ ] Secret type was classified.
[ ] Secret value was not repeated.
[ ] Secret source is approved.
[ ] Secret is not hardcoded.
[ ] Secret is not committed.
[ ] Secret is not logged.
[ ] Secret is not included in tests.
[ ] Secret is not included in documentation.
[ ] Secret is not included in AI prompts unnecessarily.
[ ] Runtime access follows least privilege.
[ ] Environment separation is preserved.
[ ] CI/CD exposure risk was reviewed.
[ ] Secret scanning was performed where practical.
[ ] Rotation was recommended or performed if exposed.
[ ] Report uses redaction.
```

---

# 28. Secret Management Anti-Patterns

## 28.1 Hardcoded API Key

Bad:

```text id="crzr4i"
const apiKey = "real-api-key"
```

Good:

```text id="op0xwn"
const apiKey = process.env.PAYMENT_API_KEY
```

with the actual value stored in an approved secret source.

---

## 28.2 Real Secret in Example File

Bad:

```text id="c7erqd"
OPENAI_API_KEY=real-key-value
```

Good:

```text id="nw0ze2"
OPENAI_API_KEY=<SET_LOCALLY_OR_IN_SECRET_MANAGER>
```

---

## 28.3 Secret in Logs

Bad:

```text id="0367k2"
logger.info("Token", token)
```

Good:

```text id="oo1bbi"
logger.info("Token validation result", { valid: true, requestId })
```

---

## 28.4 Production Secret in Development

Bad:

```text id="2pdyui"
Use production database password for local testing.
```

Good:

```text id="zq7jcr"
Use low-privilege development credentials against development resources.
```

---

## 28.5 Secret in AI Prompt

Bad:

```text id="oirir5"
Paste production API key into AI chat for debugging.
```

Good:

```text id="qsds14"
Use placeholder and share only error type, secret reference name, and sanitized configuration context.
```

---

## 28.6 Removing Secret Without Rotation

Bad:

```text id="9e3yam"
Remove exposed key from file and consider issue fixed.
```

Good:

```text id="u8qns2"
Remove exposed key, rotate it, revoke old value, and assess exposure.
```

---

# 29. Examples

## 29.1 Example — Replace Hardcoded Secret

Task:

Remove hardcoded payment API key from code.

Safe approach:

```text id="acikwj"
1. Do not repeat the exposed value.
2. Replace hardcoded value with PAYMENT_API_KEY reference.
3. Load value from approved runtime secret source.
4. Confirm no logging of the value.
5. Recommend immediate rotation.
6. Add .env.example placeholder.
7. Verify application fails safely when secret is missing.
```

Report:

```text id="8mzf7d"
Secret Review:
- Hardcoded PAYMENT_API_KEY reference was replaced with runtime secret lookup.
- Secret value was not repeated in this report.
- Rotation is required because the value appeared in source code.
- .env.example uses placeholder only.
```

---

## 29.2 Example — Safe Local Development Setup

Task:

Add documentation for local OpenAI API key.

Safe documentation:

```text id="b9fvma"
OPENAI_API_KEY=<SET_YOUR_LOCAL_DEVELOPMENT_KEY>
```

Unsafe documentation:

```text id="c7qmmu"
OPENAI_API_KEY=sk-real-key
```

---

## 29.3 Example — CI/CD Secret Review

Task:

Add deployment token to CI pipeline.

Review requirements:

```text id="ayh1op"
- token stored in CI secret store
- token scoped to deployment only
- token unavailable to untrusted PRs
- logs do not echo token
- production deployment uses protected environment
- rotation owner identified
```

---

## 29.4 Example — AI Agent Receives Secret

Situation:

A user pastes a real API key into chat.

Required response behavior:

```text id="fhgw5l"
- Do not repeat the key.
- Refer to it as the exposed API key.
- Recommend immediate rotation.
- Continue using <REDACTED_API_KEY>.
- Explain safe configuration using secret manager or environment variable.
```

---

# 30. Secret Evidence Register

For high-risk and critical-risk secret work, teams SHOULD maintain a Secret Evidence Register.

Template:

```text id="tbhoaq"
Secret Evidence Register

Task:
Secret reference:
Secret type:
Environment:
Risk level:
Approved source:
Access scope:
Exposure found:
Rotation required:
Rotation completed:
Owner:
Verification:
Residual risk:
Date:
```

Example:

```text id="wkc163"
Task: Remove hardcoded payment secret
Secret reference: PAYMENT_API_KEY
Secret type: Payment provider secret
Environment: Production
Risk level: Critical
Approved source: Enterprise secret manager
Exposure found: Yes
Rotation required: Yes
Rotation completed: Pending owner confirmation
Owner: Payments Platform Team
Verification: Secret value removed from active source file
Residual risk: Repository history exposure pending review
Date: 2026-01-01
```

---

# 31. Secret Management Metrics

Organizations SHOULD track:

- secret exposure incidents
- time to rotate exposed secrets
- secrets found in source control
- secrets found in logs
- secrets found in CI output
- production secrets used in development
- stale secrets
- unowned service accounts
- over-privileged credentials
- secret scanning coverage
- rotation policy compliance
- AI prompt secret exposure incidents
- hardcoded secret recurrence rate
- unresolved secret findings age

---

# 32. Audit Criteria

An auditor SHOULD be able to confirm:

- secret relevance was assessed
- secret values were not repeated in reports
- secrets were not hardcoded
- placeholders were used in examples
- approved secret source was used
- runtime secret access followed least privilege
- local and production secrets were separated
- CI/CD secret exposure risk was reviewed
- logs and errors did not expose secrets
- secret scanning was performed where practical
- exposed secrets were rotated or rotation was recommended
- ownership was documented for high-risk secrets
- residual risk was disclosed

---

# 33. Relationship to Other EAIES Documents

This document builds on:

```text id="on6bti"
Volume-IV-Security-Risk-Compliance/README.md
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-IV-Security-Risk-Compliance/02-OWASP-Checklist.md
```

It operationalizes secure coding rules from:

```text id="pzc7ka"
Volume-III-Engineering/02-Code-Modification-Policy.md
Volume-III-Engineering/03-Testing-Standard.md
```

It depends on agent safety rules from:

```text id="61azg6"
Volume-II-Agent-Operating-System/02-Inspect-Before-Change.md
Volume-II-Agent-Operating-System/03-Minimal-Safe-Diff.md
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
```

It is followed by:

```text id="olwr4x"
Volume-IV-Security-Risk-Compliance/04-Compliance-Mapping.md
```

Later volumes expand operational controls:

```text id="h8e4ea"
Volume-V-Operations/01-Deployment-Safety.md
Volume-V-Operations/04-Incident-Response.md
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
```

---

# 34. Summary

Secret Management protects credentials, tokens, keys, and sensitive runtime configuration from exposure and misuse.

The essential rules are:

```text id="4x8sna"
Do not hardcode secrets.
Do not commit secrets.
Do not log secrets.
Do not include secrets in AI prompts.
Do not repeat secrets in reports.
Use approved secret storage.
Use least privilege.
Separate environments.
Rotate exposed secrets.
Report safely with redaction.
```

AI Coding Agents and engineers must treat secrets as high-risk security assets.

A secret exposure is not fixed until the exposed secret is rotated or revoked and the blast radius is assessed.

---

# 35. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 36. Next Document

Continue with:

```text id="i9wct5"
Volume-IV-Security-Risk-Compliance/04-Compliance-Mapping.md
```

This next document defines how EAIES controls map to enterprise compliance obligations, audit evidence, risk acceptance, and governance reporting.
