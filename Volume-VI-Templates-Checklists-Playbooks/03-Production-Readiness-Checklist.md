# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume VI — Templates, Checklists & Playbooks

# Chapter 3 — Production Readiness Checklist

---

## Document Metadata

| Field             | Value                                                                                                                                                                                                                                             |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-TCP-003                                                                                                                                                                                                                                     |
| Document Name     | Production Readiness Checklist                                                                                                                                                                                                                    |
| Version           | 3.0 Draft                                                                                                                                                                                                                                         |
| Status            | Normative                                                                                                                                                                                                                                         |
| Classification    | Enterprise Operations Checklist                                                                                                                                                                                                                   |
| Owner             | Engineering Governance Board                                                                                                                                                                                                                      |
| Review Cycle      | Quarterly                                                                                                                                                                                                                                         |
| Applies To        | AI Coding Agents, Software Engineers, DevOps, SRE, Platform Engineers, Security Engineers, QA Engineers, Release Managers, Engineering Managers                                                                                                   |
| Related Documents | EAIES-TCP-README, EAIES-TCP-001, EAIES-TCP-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-004, EAIES-ENG-003, EAIES-ENG-004, EAIES-SRC-001, EAIES-SRC-002, EAIES-SRC-003, EAIES-SRC-004, EAIES-OPS-001, EAIES-OPS-002, EAIES-OPS-003, EAIES-OPS-004 |

---

# 1. Executive Summary

This document defines the enterprise checklist for determining whether a software change is ready for production deployment.

Production readiness is not the same as code completion.

Production readiness requires evidence that a change can be deployed safely, monitored effectively, rolled back or recovered if needed, and supported during operational incidents.

The central rule is:

```text id="w3bnxm"
A change is production-ready only when engineering, security, verification, deployment, observability, rollback, and incident readiness have been reviewed according to risk.
```

AI Coding Agents MUST NOT claim that a change is production-ready based only on generated code, local reasoning, or partial test results.

---

# 2. Purpose

The purpose of this checklist is to help teams assess whether a change is safe to release into production.

This checklist helps prevent:

- premature production deployment
- deployment without rollback
- deployment without monitoring
- deployment with unverified security impact
- deployment with missing test evidence
- deployment with unsafe configuration
- deployment with exposed secrets
- deployment with migration risk
- deployment without ownership
- deployment without post-release verification
- unsupported production-readiness claims

Production readiness is an operational control.

---

# 3. Scope

This checklist applies to:

- application deployments
- frontend deployments
- backend deployments
- API changes
- database migrations
- infrastructure changes
- CI/CD changes
- configuration changes
- secret rotations
- dependency upgrades
- security fixes
- AI system changes
- background job changes
- queue processing changes
- public behavior changes
- compliance-sensitive changes
- high-risk or critical-risk releases

This checklist applies to:

- AI Coding Agents
- Software Engineers
- DevOps Engineers
- SRE Teams
- Platform Engineers
- Security Engineers
- QA Engineers
- Release Managers
- Product Owners
- Engineering Managers
- Compliance Teams
- Internal Audit Teams

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword           | Meaning                                                       |
| ----------------- | ------------------------------------------------------------- |
| MUST              | Mandatory requirement                                         |
| MUST NOT          | Strict prohibition                                            |
| SHOULD            | Strong recommendation                                         |
| SHOULD NOT        | Strong recommendation against                                 |
| MAY               | Optional practice                                             |
| PASS              | Reviewed and acceptable                                       |
| FAIL              | Reviewed and unacceptable                                     |
| PARTIAL           | Reviewed but incomplete                                       |
| NOT VERIFIED      | Not checked                                                   |
| NOT APPLICABLE    | Does not apply, with reason                                   |
| BLOCKED           | Cannot proceed due to missing information or unresolved issue |
| APPROVAL REQUIRED | Human approval required before production deployment          |

AI Coding Agents MUST clearly distinguish readiness evidence from assumptions.

---

# 5. Definitions

## 5.1 Production Readiness

Production readiness means a change has sufficient evidence and controls to be deployed to production within its risk level.

Production readiness includes:

- engineering correctness
- verification evidence
- security review
- performance review
- compatibility review
- deployment safety
- observability
- rollback or recovery
- incident readiness
- approvals
- residual risk disclosure

---

## 5.2 Production Readiness Evidence

Production readiness evidence is proof that relevant checks were completed.

Examples:

```text id="x4zj2l"
Build passed
Unit tests passed
Security review completed
Secret scan completed
Migration dry run completed
Rollback plan reviewed
Dashboard identified
Post-deployment smoke test defined
Approval recorded
```

---

## 5.3 Release Blocker

A release blocker is an issue that prevents safe deployment.

Examples:

- failing critical tests
- unresolved security issue
- missing rollback plan for high-risk change
- unreviewed destructive migration
- exposed production secret
- missing approval for critical change
- unknown data impact
- inability to verify deployment success

---

## 5.4 Residual Risk

Residual risk is risk remaining after controls are applied.

Residual risk must be disclosed and accepted by authorized humans when material.

---

# 6. Core Production Readiness Rule

AI Coding Agents and engineering teams MUST follow this rule:

```text id="w1r2sz"
Do not claim production readiness without evidence.
Do not hide failed checks.
Do not ignore rollback.
Do not ignore observability.
Do not ignore security.
Do not ignore residual risk.
```

Production readiness is a risk-based decision.

---

# 7. Production Readiness Principles

## 7.1 Readiness Is Evidence-Based

Readiness claims require evidence.

Bad:

```text id="u51abd"
Ready to deploy.
```

Good:

```text id="o4p2r4"
Build passed, targeted tests passed, rollback plan reviewed, and post-deployment smoke test defined. Security review is still required before production.
```

---

## 7.2 Readiness Depends on Risk

Low-risk documentation updates require fewer controls than authentication changes, database migrations, or production secret rotations.

---

## 7.3 Local Success Is Not Production Readiness

Local tests may support readiness, but they do not prove:

- deployment safety
- environment compatibility
- runtime configuration correctness
- production observability
- rollback viability
- incident readiness

---

## 7.4 Security Must Be Explicit

Security-sensitive changes require explicit security review.

If security impact is unknown, readiness is incomplete.

---

## 7.5 Rollback Must Be Known

A high-risk release should not proceed unless rollback or recovery is understood.

---

## 7.6 Observability Must Support Verification

Teams must know how to detect whether the release is working or failing after deployment.

---

## 7.7 Human Approval Is Required for Material Risk

AI Coding Agents MUST NOT approve production deployment for high-risk or critical-risk changes.

---

# 8. Production Readiness Workflow

The standard readiness workflow contains twelve steps.

```text id="slhkiw"
Step 1  — Confirm Release Scope
Step 2  — Classify Production Risk
Step 3  — Review Engineering Completion
Step 4  — Review Verification Evidence
Step 5  — Review Security and Compliance
Step 6  — Review Performance and Scalability
Step 7  — Review Compatibility
Step 8  — Review Configuration and Secrets
Step 9  — Review Data and Migration Safety
Step 10 — Review Deployment Plan
Step 11 — Review Observability and Rollback
Step 12 — Record Readiness Decision
```

Workflow diagram:

```text id="bqgk7o"
Release Scope
    ↓
Risk Classification
    ↓
Engineering Completion
    ↓
Verification Evidence
    ↓
Security / Compliance
    ↓
Performance / Compatibility
    ↓
Configuration / Secrets
    ↓
Data / Migration
    ↓
Deployment Plan
    ↓
Observability / Rollback
    ↓
Readiness Decision
```

---

# 9. Step 1 — Confirm Release Scope

## 9.1 Objective

Confirm exactly what is being prepared for production.

---

## 9.2 Checklist

```text id="v4pzjp"
[ ] Release objective is clear.
[ ] Release version or change identifier is known.
[ ] Services affected are identified.
[ ] User groups affected are identified.
[ ] Environments affected are identified.
[ ] Code changes are listed.
[ ] Configuration changes are listed.
[ ] Database changes are listed.
[ ] Infrastructure changes are listed.
[ ] Secret changes are listed.
[ ] External dependency changes are listed.
```

---

## 9.3 Release Scope Template

```text id="pww8pg"
Release Scope

Release name:
Change identifier:
Environment:
Services affected:
Users affected:
Systems affected:
Code changes:
Configuration changes:
Database changes:
Infrastructure changes:
Secret changes:
External dependencies:
Release owner:
```

---

# 10. Step 2 — Classify Production Risk

## 10.1 Objective

Determine the operational risk level of the production release.

---

## 10.2 Risk Level Checklist

```text id="ne9tii"
[ ] User impact reviewed.
[ ] Data impact reviewed.
[ ] Security impact reviewed.
[ ] Compliance impact reviewed.
[ ] Operational impact reviewed.
[ ] Performance impact reviewed.
[ ] Rollback complexity reviewed.
[ ] Observability readiness reviewed.
[ ] Risk level assigned.
```

---

## 10.3 Risk Level Template

```text id="af2box"
Production Risk Classification

Risk level:
Risk rationale:
User impact:
Data impact:
Security impact:
Compliance impact:
Operational impact:
Rollback complexity:
Required approval:
```

---

# 11. Step 3 — Review Engineering Completion

## 11.1 Objective

Confirm the engineering work is complete within the defined scope.

---

## 11.2 Checklist

```text id="lq6tav"
[ ] Requested behavior implemented.
[ ] Code change is scoped and reviewable.
[ ] No unrelated refactoring included.
[ ] Architecture impact reviewed.
[ ] Public contracts preserved or intentionally changed.
[ ] Error handling reviewed.
[ ] Edge cases considered.
[ ] Documentation updated where required.
[ ] Final report completed.
[ ] Code review completed or scheduled.
```

---

## 11.3 Engineering Completion Template

```text id="jeie1d"
Engineering Completion

Implementation status:
Architecture review:
Code review:
Documentation:
Known gaps:
Owner:
```

---

# 12. Step 4 — Review Verification Evidence

## 12.1 Objective

Confirm relevant tests and checks were performed.

---

## 12.2 Verification Checklist

```text id="f3ppq2"
[ ] Build passed.
[ ] Unit tests passed.
[ ] Integration tests passed where relevant.
[ ] End-to-end tests passed where relevant.
[ ] Lint passed where relevant.
[ ] Type-check passed where relevant.
[ ] Regression tests added for bug fixes where practical.
[ ] Manual smoke tests defined where relevant.
[ ] Failed tests disclosed.
[ ] Tests not run disclosed.
[ ] Verification evidence recorded.
```

---

## 12.3 Verification Evidence Template

```text id="lc3t4j"
Verification Evidence

Check:
Command or method:
Environment:
Result:
Status:
Evidence location:
Limitations:
Owner:
```

---

# 13. Step 5 — Review Security and Compliance

## 13.1 Objective

Confirm security and compliance risks are understood and controlled.

---

## 13.2 Security Checklist

```text id="i33pay"
[ ] Authentication impact reviewed.
[ ] Authorization impact reviewed.
[ ] Input validation reviewed.
[ ] Output encoding reviewed.
[ ] Injection risk reviewed.
[ ] Secrets reviewed.
[ ] Sensitive logging reviewed.
[ ] Dependency security reviewed.
[ ] Security tests added where practical.
[ ] OWASP checklist completed where relevant.
[ ] Secret scan completed where practical.
[ ] Residual security risk disclosed.
```

---

## 13.3 Compliance Checklist

```text id="ek3pok"
[ ] Compliance relevance assessed.
[ ] Data protection impact reviewed where relevant.
[ ] Audit logging reviewed where relevant.
[ ] Evidence requirements identified.
[ ] Required approvals identified.
[ ] Exceptions documented where relevant.
[ ] Risk acceptance required where relevant.
```

---

## 13.4 Security and Compliance Template

```text id="wghick"
Security and Compliance Review

Security relevant:
Compliance relevant:
Security checks:
Compliance checks:
Findings:
Residual risk:
Approval required:
Owner:
```

---

# 14. Step 6 — Review Performance and Scalability

## 14.1 Objective

Confirm the release does not introduce unacceptable performance or capacity risk.

---

## 14.2 Checklist

```text id="b1suvc"
[ ] Hot paths reviewed.
[ ] Algorithmic complexity reviewed.
[ ] Database query impact reviewed.
[ ] Network call impact reviewed.
[ ] Resource usage reviewed.
[ ] Caching impact reviewed.
[ ] Background job impact reviewed.
[ ] Queue impact reviewed.
[ ] Frontend bundle impact reviewed where relevant.
[ ] Load or performance test completed where required.
[ ] Performance risk disclosed.
```

---

## 14.3 Performance Template

```text id="g6aex6"
Performance Readiness

Performance relevant:
Hot path affected:
Expected impact:
Evidence:
Not measured:
Residual risk:
Owner:
```

---

# 15. Step 7 — Review Compatibility

## 15.1 Objective

Confirm the release will not unintentionally break consumers, contracts, or data compatibility.

---

## 15.2 Checklist

```text id="ktxgrw"
[ ] Public API compatibility reviewed.
[ ] Frontend-backend compatibility reviewed.
[ ] Database schema compatibility reviewed.
[ ] Event contract compatibility reviewed.
[ ] Configuration compatibility reviewed.
[ ] File format compatibility reviewed where relevant.
[ ] External integration compatibility reviewed.
[ ] Versioning strategy defined where needed.
[ ] Migration sequencing reviewed where needed.
[ ] Backward compatibility risk disclosed.
```

---

## 15.3 Compatibility Template

```text id="d3xgox"
Compatibility Readiness

Compatibility relevant:
Public contract impact:
Backward compatibility:
External consumer impact:
Migration sequencing:
Residual risk:
Owner:
```

---

# 16. Step 8 — Review Configuration and Secrets

## 16.1 Objective

Confirm runtime configuration and secrets are safe for production.

---

## 16.2 Configuration Checklist

```text id="e1dyc5"
[ ] Required environment variables are defined.
[ ] Configuration values are environment-specific.
[ ] Defaults are safe.
[ ] Production values are controlled.
[ ] Configuration validation exists where relevant.
[ ] Previous values are known where rollback matters.
[ ] Configuration change is documented.
[ ] Configuration owner identified.
```

---

## 16.3 Secret Checklist

```text id="egopih"
[ ] No secrets are hardcoded.
[ ] No secrets are committed.
[ ] No secrets are logged.
[ ] Secret references are correct.
[ ] Approved secret store is used.
[ ] Secret permissions follow least privilege.
[ ] Secret rotation reviewed where relevant.
[ ] Production secrets are protected from untrusted workflows.
[ ] Secret exposure risk reviewed.
```

---

## 16.4 Configuration and Secrets Template

```text id="v8cxcn"
Configuration and Secrets Readiness

Configuration changed:
Secret references changed:
Approved secret source:
Validation:
Rollback value:
Exposure risk:
Owner:
```

---

# 17. Step 9 — Review Data and Migration Safety

## 17.1 Objective

Confirm database and data changes are safe, sequenced, and recoverable.

---

## 17.2 Data Checklist

```text id="d5i61k"
[ ] Data impact assessed.
[ ] Data deletion reviewed.
[ ] Data transformation reviewed.
[ ] Backfill reviewed.
[ ] Data integrity checks defined.
[ ] Backup requirement reviewed.
[ ] Recovery plan reviewed.
[ ] Personal or sensitive data impact reviewed.
```

---

## 17.3 Migration Checklist

```text id="a42s3w"
[ ] Migration is necessary.
[ ] Migration is backward-compatible where possible.
[ ] Old code/new schema compatibility reviewed.
[ ] New code/old schema compatibility reviewed.
[ ] Lock risk reviewed.
[ ] Large table impact reviewed.
[ ] Migration dry run completed where practical.
[ ] Rollback or recovery plan defined.
[ ] Migration monitoring defined.
[ ] Approval required for destructive migration.
```

---

## 17.4 Data and Migration Template

```text id="ob5tqs"
Data and Migration Readiness

Data impact:
Migration required:
Migration type:
Backward compatible:
Destructive:
Backup required:
Dry run:
Rollback possible:
Recovery plan:
Residual risk:
Owner:
```

---

# 18. Step 10 — Review Deployment Plan

## 18.1 Objective

Confirm deployment execution is planned and controlled.

---

## 18.2 Deployment Checklist

```text id="h2siw2"
[ ] Deployment owner identified.
[ ] Deployment window defined where required.
[ ] Rollout strategy selected.
[ ] Deployment steps documented.
[ ] CI/CD pipeline ready.
[ ] Required approvals identified.
[ ] Release communication planned where required.
[ ] Stop conditions defined.
[ ] Post-deployment verification defined.
[ ] Deployment evidence location identified.
```

---

## 18.3 Rollout Strategy Checklist

```text id="b2eir7"
[ ] Direct deployment appropriate for risk level.
[ ] Feature flag considered where relevant.
[ ] Canary rollout considered where relevant.
[ ] Blue-green deployment considered where relevant.
[ ] Staged rollout considered where relevant.
[ ] Internal rollout considered where relevant.
[ ] Rollout expansion criteria defined.
[ ] Rollout stop criteria defined.
```

---

## 18.4 Deployment Plan Template

```text id="x2a5fh"
Deployment Plan

Deployment owner:
Environment:
Release window:
Strategy:
Steps:
Approvals:
Stop criteria:
Post-deployment verification:
Communication:
Evidence location:
```

---

# 19. Step 11 — Review Observability and Rollback

## 19.1 Objective

Confirm the release can be monitored and reversed or recovered if needed.

---

## 19.2 Observability Checklist

```text id="rmvlf3"
[ ] Relevant logs identified.
[ ] Relevant metrics identified.
[ ] Relevant traces identified where applicable.
[ ] Dashboard identified.
[ ] Alerts reviewed where applicable.
[ ] Health checks reviewed.
[ ] Correlation IDs reviewed where relevant.
[ ] Success indicators defined.
[ ] Failure indicators defined.
[ ] Sensitive data logging reviewed.
```

---

## 19.3 Rollback Checklist

```text id="szxbqu"
[ ] Rollback scope identified.
[ ] Reversibility classified.
[ ] Rollback method documented.
[ ] Rollback owner identified.
[ ] Rollback trigger defined.
[ ] Data rollback risk reviewed.
[ ] Configuration rollback reviewed.
[ ] Secret rollback reviewed.
[ ] Recovery plan defined if rollback is unsafe.
[ ] Post-rollback verification defined.
```

---

## 19.4 Incident Readiness Checklist

```text id="gikss6"
[ ] Expected failure modes identified.
[ ] Incident owner or escalation path known.
[ ] Runbook identified where relevant.
[ ] Communication path known where relevant.
[ ] Evidence to collect identified.
[ ] Security incident path known where relevant.
[ ] Customer support impact considered where relevant.
```

---

# 20. Step 12 — Record Readiness Decision

## 20.1 Objective

Record whether the release is ready, blocked, or requires further review.

---

## 20.2 Readiness Decision Values

| Decision              | Meaning                                                   |
| --------------------- | --------------------------------------------------------- |
| READY                 | Ready for production within reviewed scope                |
| READY WITH CONDITIONS | May proceed if listed conditions are satisfied            |
| NOT READY             | Must not deploy until blockers are resolved               |
| BLOCKED               | Readiness cannot be determined due to missing information |
| APPROVAL REQUIRED     | Human approval required before proceeding                 |

---

## 20.3 Readiness Decision Template

```text id="y2nblv"
Production Readiness Decision

Decision:
Risk level:
Scope reviewed:
Evidence reviewed:
Blocking issues:
Conditions:
Approvals required:
Residual risk:
Owner:
Date:
```

---

# 21. Master Production Readiness Checklist

Use this checklist for production-impacting work.

```text id="nmg8zx"
[ ] Release scope confirmed.
[ ] Production risk classified.
[ ] Engineering completion reviewed.
[ ] Code review completed or scheduled.
[ ] Verification evidence reviewed.
[ ] Failed checks disclosed.
[ ] Not verified checks disclosed.
[ ] Security review completed where relevant.
[ ] Compliance review completed where relevant.
[ ] Performance reviewed where relevant.
[ ] Compatibility reviewed where relevant.
[ ] Configuration reviewed.
[ ] Secrets reviewed.
[ ] Data and migration safety reviewed.
[ ] Deployment plan defined.
[ ] Rollout strategy selected.
[ ] Observability defined.
[ ] Rollback or recovery plan defined.
[ ] Incident readiness considered.
[ ] Required approvals identified.
[ ] Residual risk disclosed.
[ ] Readiness decision recorded.
```

---

# 22. Production Readiness by Risk Level

## 22.1 Low Risk

Examples:

- documentation update
- non-runtime metadata change
- internal comment correction

Minimum readiness:

```text id="f5s70m"
[ ] No runtime impact confirmed.
[ ] No security impact confirmed.
[ ] No deployment risk identified.
[ ] Final report completed.
```

---

## 22.2 Medium Risk

Examples:

- isolated bug fix
- small feature behind flag
- non-critical UI change
- non-sensitive configuration update

Minimum readiness:

```text id="zgwgjs"
[ ] Targeted verification passed.
[ ] Code review completed.
[ ] Basic deployment impact reviewed.
[ ] Rollback method identified.
[ ] Post-deployment smoke check defined.
[ ] Residual risk disclosed.
```

---

## 22.3 High Risk

Examples:

- public API change
- authentication change
- authorization change
- database schema change
- background job change
- dependency upgrade
- production configuration change

Minimum readiness:

```text id="i8l9vj"
[ ] Full readiness checklist completed.
[ ] Security review completed.
[ ] Relevant tests passed.
[ ] Staging validation completed where practical.
[ ] Rollback or recovery plan reviewed.
[ ] Observability reviewed.
[ ] Human approval required.
[ ] Residual risk recorded.
```

---

## 22.4 Critical Risk

Examples:

- destructive migration
- production secret exposure response
- identity system migration
- payment system release
- security-critical emergency fix
- production-wide infrastructure change

Minimum readiness:

```text id="fg8sg6"
[ ] Formal release plan completed.
[ ] Formal approval recorded.
[ ] Security and compliance review completed.
[ ] Backup or recovery plan reviewed where applicable.
[ ] Real-time monitoring defined.
[ ] Incident readiness confirmed.
[ ] Rollback or recovery plan approved.
[ ] Communication plan defined.
[ ] Audit evidence retained.
```

AI Coding Agents MUST NOT independently mark critical-risk changes as ready for production.

---

# 23. Release Blockers

The following conditions SHOULD block production release unless formally waived by authorized humans.

```text id="e1yzhh"
[ ] Critical tests failing.
[ ] Build failing.
[ ] Security finding unresolved.
[ ] Secret exposure unresolved.
[ ] Unknown data impact.
[ ] Destructive migration without recovery plan.
[ ] High-risk change without rollback review.
[ ] No observability for critical path.
[ ] Required approval missing.
[ ] Production configuration unknown.
[ ] Compliance exception unapproved.
[ ] Incident readiness missing for critical release.
```

---

# 24. Production Readiness Report Template

Use this template to record readiness.

```md id="be6io6"
# Production Readiness Report

## 1. Release Summary

Release:
Environment:
Owner:
Risk level:
Decision:

## 2. Scope

Services affected:
Users affected:
Systems affected:
Change types:

## 3. Verification Evidence

| Check | Result | Evidence | Status |
| ----- | ------ | -------- | ------ |
|       |        |          |        |

## 4. Security and Compliance

Security relevant:
Compliance relevant:
Findings:
Approvals:

## 5. Configuration and Secrets

Configuration changes:
Secret changes:
Secret source:
Exposure risk:

## 6. Data and Migration

Data impact:
Migration required:
Backup:
Rollback / recovery:

## 7. Deployment Plan

Strategy:
Steps:
Window:
Stop criteria:
Communication:

## 8. Observability

Logs:
Metrics:
Traces:
Dashboard:
Alerts:
Health checks:
Success indicators:
Failure indicators:

## 9. Rollback / Recovery

Rollback method:
Rollback owner:
Rollback trigger:
Recovery plan:
Verification after rollback:

## 10. Incident Readiness

Failure modes:
Escalation path:
Runbook:
Evidence to collect:

## 11. Residual Risk

| Risk | Level | Owner | Mitigation |
| ---- | ----- | ----- | ---------- |
|      |       |       |            |

## 12. Readiness Decision

Decision:
Conditions:
Approvals required:
Not verified:
Next steps:
```

---

# 25. AI Agent Production Readiness Rules

AI Coding Agents MUST follow these rules.

```text id="ro89xa"
[ ] Do not claim production-ready from local tests alone.
[ ] Do not mark readiness items PASS without evidence.
[ ] Do not hide failed checks.
[ ] Do not hide not verified items.
[ ] Do not approve high-risk deployment on behalf of humans.
[ ] Do not ignore security impact.
[ ] Do not ignore rollback impact.
[ ] Do not ignore observability gaps.
[ ] Do not ignore secret exposure risk.
[ ] Do not claim human approval unless explicitly provided.
```

AI Coding Agents SHOULD:

```text id="r46v7i"
[ ] Recommend missing checks.
[ ] Identify release blockers.
[ ] Identify residual risk.
[ ] Label assumptions clearly.
[ ] Recommend human review for high-risk releases.
[ ] Preserve auditability.
```

---

# 26. Production Readiness Anti-Patterns

## 26.1 Tests Passed Equals Ready

Bad:

```text id="bjl6cf"
Unit tests passed, so this is ready for production.
```

Good:

```text id="d31wb2"
Unit tests passed. Production readiness still requires deployment, rollback, observability, and security review.
```

---

## 26.2 Missing Rollback

Bad:

```text id="tyfmtk"
Deploy first, figure out rollback if something breaks.
```

Good:

```text id="b1b3ij"
Define rollback trigger, rollback method, owner, and post-rollback verification before release.
```

---

## 26.3 Invisible Release

Bad:

```text id="h5sj7x"
Release important background job change without metrics or logs.
```

Good:

```text id="tkhqou"
Define job duration, failure count, retry count, queue depth, and alerting before production rollout.
```

---

## 26.4 Secret Risk Ignored

Bad:

```text id="i7184l"
Update production secret reference without reviewing source, permissions, or rotation.
```

Good:

```text id="yuv2sg"
Confirm approved secret store, least privilege, correct reference, no logging, and rotation status.
```

---

## 26.5 Destructive Migration Without Recovery

Bad:

```text id="kduuyv"
Drop column in production without backup or compatibility review.
```

Good:

```text id="o6xk22"
Use expand-and-contract migration, verify compatibility, back up data, and define recovery plan.
```

---

## 26.6 Fake Approval

Bad:

```text id="pafpag"
Approved for production.
```

Good:

```text id="pbnjr2"
Human approval was not provided. Production deployment requires release owner approval.
```

---

# 27. Examples

## 27.1 Example — Medium-Risk Feature Release

```text id="dbr80s"
Release:
- New dashboard filter behind feature flag

Risk:
- Medium

Readiness:
- Component tests passed
- API tests passed
- Feature flag rollback available
- Dashboard error-rate monitoring identified
- Post-deployment smoke test defined

Decision:
- READY WITH CONDITIONS

Condition:
- Enable first for internal users only
```

---

## 27.2 Example — High-Risk Authorization Change

```text id="lumtzd"
Release:
- Admin authorization policy change

Risk:
- High

Readiness:
- Auth tests passed
- Non-admin denied test added
- Admin allowed test added
- Security review recommended
- Rollback plan defined
- Authorization denial logs identified

Decision:
- APPROVAL REQUIRED

Condition:
- Security team review before production deployment
```

---

## 27.3 Example — Critical Database Migration

```text id="i9ittk"
Release:
- Remove deprecated production table column

Risk:
- Critical

Readiness:
- Not ready

Blockers:
- Destructive migration
- No backup evidence
- No old-code/new-schema compatibility evidence
- No recovery plan
- No approval

Decision:
- NOT READY
```

---

## 27.4 Example — Secret Rotation Release

```text id="vkielr"
Release:
- Rotate production payment provider secret

Risk:
- High / Critical

Readiness:
- Approved secret store confirmed
- New secret reference configured
- Old secret revocation plan defined
- Connectivity test planned
- Rollback to exposed secret prohibited
- Recovery plan defined

Decision:
- READY WITH CONDITIONS

Condition:
- Security owner must confirm rotation and revocation evidence
```

---

# 28. Production Readiness Evidence Register

For high-risk and critical-risk releases, maintain a readiness evidence register.

```text id="v5e1wq"
Production Readiness Evidence Register

Release:
Environment:
Risk level:
Owner:
Verification evidence:
Security evidence:
Compliance evidence:
Performance evidence:
Compatibility evidence:
Configuration evidence:
Secret evidence:
Migration evidence:
Deployment evidence:
Observability evidence:
Rollback evidence:
Incident readiness evidence:
Approvals:
Residual risk:
Decision:
Date:
```

Example:

```text id="nzqtl3"
Release: 2026.01.15-admin-auth
Environment: Production
Risk level: High
Owner: Platform Security Team

Verification evidence:
- npm test -- auth → 16/16 passing

Security evidence:
- Authorization review completed for admin route

Observability evidence:
- Authorization denial logs identified
- Admin API error-rate metric identified

Rollback evidence:
- Redeploy previous policy service version

Approvals:
- Security review required before production

Residual risk:
- Staging validation pending

Decision:
- APPROVAL REQUIRED
```

---

# 29. Metrics

Organizations SHOULD track:

- production readiness checklist completion rate
- high-risk releases with full checklist
- releases blocked by readiness review
- releases with missing rollback plan
- releases with missing observability
- releases with missing approval
- post-deployment incident rate
- change failure rate
- rollback frequency
- readiness exceptions
- unsupported production-readiness claims
- AI-generated readiness correction rate
- critical releases with audit evidence
- production releases with not verified items

---

# 30. Audit Criteria

An auditor SHOULD be able to confirm:

- release scope was documented
- production risk was classified
- engineering completion was reviewed
- verification evidence was recorded
- security review was performed where relevant
- compliance review was performed where relevant
- performance and compatibility were reviewed where relevant
- configuration and secrets were reviewed
- data and migration safety were reviewed
- deployment plan was defined
- observability was defined
- rollback or recovery was defined
- incident readiness was considered
- required approvals were recorded
- residual risk was disclosed
- AI agent did not independently approve high-risk production deployment

---

# 31. Relationship to Other EAIES Documents

This document builds on:

```text id="aw700y"
Volume-VI-Templates-Checklists-Playbooks/README.md
Volume-VI-Templates-Checklists-Playbooks/01-Final-Report-Template.md
Volume-VI-Templates-Checklists-Playbooks/02-Code-Review-Checklist.md
```

It operationalizes deployment standards from:

```text id="h9fmvk"
Volume-V-Operations/01-Deployment-Safety.md
Volume-V-Operations/02-Observability.md
Volume-V-Operations/03-Rollback-Plan.md
Volume-V-Operations/04-Incident-Response.md
```

It depends on engineering standards from:

```text id="yv57hu"
Volume-III-Engineering/02-Code-Modification-Policy.md
Volume-III-Engineering/03-Testing-Standard.md
Volume-III-Engineering/04-Performance-Engineering.md
```

It depends on security and compliance standards from:

```text id="mcifxg"
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-IV-Security-Risk-Compliance/02-OWASP-Checklist.md
Volume-IV-Security-Risk-Compliance/03-Secret-Management.md
Volume-IV-Security-Risk-Compliance/04-Compliance-Mapping.md
```

It is followed by:

```text id="mb7ttw"
Volume-VI-Templates-Checklists-Playbooks/04-ADR-Template.md
```

---

# 32. Summary

The Production Readiness Checklist ensures that a change is evaluated before deployment into real operating environments.

The essential rules are:

```text id="x4y4sb"
Confirm release scope.
Classify production risk.
Review engineering completion.
Review verification evidence.
Review security and compliance.
Review performance and compatibility.
Review configuration and secrets.
Review data and migration safety.
Define deployment plan.
Define observability.
Define rollback or recovery.
Consider incident readiness.
Record readiness decision.
```

A change is not production-ready merely because the code is complete.

Production readiness requires evidence, operational controls, and accountable review.

---

# 33. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 34. Next Document

Continue with:

```text id="v4e28p"
Volume-VI-Templates-Checklists-Playbooks/04-ADR-Template.md
```

This next document defines the Architecture Decision Record template for capturing significant technical decisions.
