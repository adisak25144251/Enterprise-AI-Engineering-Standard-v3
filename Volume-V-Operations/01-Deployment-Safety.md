# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume V — Operations

# Chapter 1 — Deployment Safety

---

## Document Metadata

| Field             | Value                                                                                                                                                                  |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-OPS-001                                                                                                                                                          |
| Document Name     | Deployment Safety                                                                                                                                                      |
| Version           | 3.0 Draft                                                                                                                                                              |
| Status            | Normative                                                                                                                                                              |
| Classification    | Enterprise Operations Standard                                                                                                                                         |
| Owner             | Engineering Governance Board                                                                                                                                           |
| Review Cycle      | Quarterly                                                                                                                                                              |
| Applies To        | AI Coding Agents, Software Engineers, DevOps, SRE, Platform Engineers, Release Managers, Engineering Managers                                                          |
| Related Documents | EAIES-OPS-README, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-004, EAIES-ENG-002, EAIES-ENG-003, EAIES-ENG-004, EAIES-SRC-001, EAIES-SRC-002, EAIES-SRC-003, EAIES-SRC-004 |

---

# 1. Executive Summary

This document defines the enterprise standard for safe deployment and release management in AI-assisted software engineering.

Deployment Safety ensures that software changes are released into real environments in a controlled, observable, reversible, and risk-aware manner.

AI Coding Agents and human engineers MUST NOT treat successful local tests as proof of production readiness.

The central rule is:

```text id="ufz9r4"
A deployment is safe only when risk is classified, readiness is verified, rollback is understood, and post-deployment monitoring is defined.
```

Deployment Safety applies to:

- application releases
- service releases
- infrastructure changes
- database migrations
- configuration changes
- feature flag rollouts
- CI/CD workflow changes
- dependency upgrades
- security changes
- performance-sensitive changes

---

# 2. Purpose

The purpose of this document is to define how deployments must be planned, reviewed, approved, executed, monitored, and reported.

This standard helps prevent:

- unreviewed production releases
- failed deployments
- uncontrolled configuration changes
- irreversible data damage
- missing rollback plans
- release without monitoring
- deployment of unverified code
- high-risk releases without approval
- migration sequencing failures
- security regressions in production
- silent production failures
- unsupported production-readiness claims

Deployment Safety connects engineering verification with operational reality.

---

# 3. Scope

This document applies to deployments involving:

- production environments
- staging environments
- test environments used for release validation
- CI/CD pipelines
- application services
- frontend releases
- backend releases
- database migrations
- infrastructure-as-code
- runtime configuration
- environment variables
- secrets references
- feature flags
- background jobs
- queue consumers
- scheduled tasks
- APIs
- third-party integrations
- security controls
- observability systems

This document applies to:

- AI Coding Agents
- Software Engineers
- DevOps Engineers
- SRE Teams
- Platform Engineers
- Release Managers
- Engineering Managers
- QA Teams
- Security Teams
- Product Owners
- Incident Responders

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword                      | Meaning                                                                                       |
| ---------------------------- | --------------------------------------------------------------------------------------------- |
| MUST                         | Mandatory requirement                                                                         |
| MUST NOT                     | Strict prohibition                                                                            |
| SHALL                        | Enterprise-level mandatory requirement                                                        |
| SHALL NOT                    | Enterprise-level prohibition                                                                  |
| SHOULD                       | Strong recommendation                                                                         |
| SHOULD NOT                   | Strong recommendation against                                                                 |
| MAY                          | Optional practice                                                                             |
| DEPLOYMENT                   | Release of code, configuration, infrastructure, data, or runtime behavior into an environment |
| RELEASE                      | A packaged or coordinated deployment intended to deliver change                               |
| ROLLBACK                     | Reversal of a deployment or restoration of previous safe state                                |
| READINESS                    | Verified ability to deploy safely                                                             |
| POST-DEPLOYMENT VERIFICATION | Checks performed after deployment                                                             |
| CANARY                       | Limited release to subset of users or traffic                                                 |
| FEATURE FLAG                 | Runtime control that enables or disables behavior                                             |

AI Coding Agents MUST distinguish between local readiness, staging readiness, production readiness, assumptions, unknowns, and verified operational evidence.

---

# 5. Definitions

## 5.1 Deployment

A deployment is any change applied to a runtime environment.

Examples:

- pushing application code
- changing environment variables
- applying database migration
- updating container image
- modifying infrastructure
- enabling a feature flag
- rotating production secret
- changing CI/CD workflow
- updating cloud permissions

---

## 5.2 Release

A release is a coordinated deployment intended to deliver functionality, fix defects, improve security, or change system behavior.

A release may contain one or more deployments.

---

## 5.3 Deployment Risk

Deployment risk is the possibility that a deployment causes harm.

Examples:

- outage
- data loss
- security regression
- broken API contract
- user-facing defect
- performance degradation
- failed migration
- invalid configuration
- inability to rollback
- compliance impact

---

## 5.4 Deployment Readiness

Deployment readiness means required checks, evidence, approvals, rollback plans, and monitoring are in place before deployment.

---

## 5.5 Post-Deployment Verification

Post-deployment verification is the process of confirming that the deployed change behaves correctly in the target environment.

Examples:

- health check passed
- smoke test passed
- error rate normal
- latency normal
- logs show expected behavior
- background jobs processing
- feature flag state confirmed
- migration completed successfully

---

# 6. Core Deployment Safety Rule

AI Coding Agents and engineering teams MUST follow this rule:

```text id="x9twqy"
Do not deploy blindly.
Do not deploy without risk classification.
Do not deploy without verification evidence.
Do not deploy high-risk changes without rollback planning.
Do not claim production readiness without operational review.
```

Deployment safety requires:

- risk classification
- readiness review
- verification evidence
- rollback plan
- observability
- approval where required
- post-deployment verification

---

# 7. Deployment Safety Principles

## 7.1 Risk Before Release

Every deployment SHOULD be classified by risk before release.

Risk determines:

- required checks
- approval level
- rollout strategy
- monitoring depth
- rollback readiness
- communication requirements

---

## 7.2 Verify Before Deploying

Deployment should occur only after relevant pre-deployment checks have passed or exceptions have been approved.

Pre-deployment verification may include:

- tests
- build
- lint
- type-check
- security scan
- migration dry run
- dependency review
- staging validation
- configuration validation
- rollback review

---

## 7.3 Deploy Small When Possible

Smaller deployments are easier to review, monitor, and rollback.

Avoid mixing:

- feature change
- migration
- dependency upgrade
- infrastructure change
- security change
- broad refactor

unless the release plan explicitly controls the combined risk.

---

## 7.4 Prefer Progressive Delivery

Where risk is meaningful, progressive delivery SHOULD be considered.

Examples:

- feature flag
- canary release
- blue-green deployment
- staged rollout
- dark launch
- percentage rollout
- internal-only release

---

## 7.5 Rollback Before Release

Rollback strategy must be understood before deployment.

For irreversible changes, a recovery plan is required.

---

## 7.6 Observe During and After Deployment

Deployments must be monitored with relevant signals.

Useful signals include:

- health checks
- error rates
- latency
- throughput
- logs
- traces
- queue depth
- job failures
- database metrics
- security events

---

## 7.7 Human Approval for High Risk

AI Coding Agents MUST NOT independently approve high-risk or critical-risk deployments.

Human approval is required when operational, security, data, or compliance risk is material.

---

# 8. Deployment Safety Workflow

The deployment safety workflow contains ten steps.

```text id="vl7yu0"
Step 1  — Identify Deployment Scope
Step 2  — Classify Deployment Risk
Step 3  — Review Pre-Deployment Verification
Step 4  — Review Configuration and Secrets
Step 5  — Review Data and Migration Impact
Step 6  — Select Rollout Strategy
Step 7  — Confirm Rollback or Recovery Plan
Step 8  — Confirm Observability and Alerts
Step 9  — Execute Deployment With Controls
Step 10 — Perform Post-Deployment Verification
```

Workflow diagram:

```text id="ua8qy8"
Deployment Scope
    ↓
Risk Classification
    ↓
Pre-Deployment Verification
    ↓
Configuration / Secrets Review
    ↓
Data / Migration Review
    ↓
Rollout Strategy
    ↓
Rollback / Recovery Plan
    ↓
Observability / Alerts
    ↓
Controlled Deployment
    ↓
Post-Deployment Verification
```

---

# 9. Step 1 — Identify Deployment Scope

## 9.1 Objective

Define exactly what will be deployed and what systems are affected.

---

## 9.2 Deployment Scope Questions

The AI Coding Agent or release owner SHOULD answer:

```text id="lp2ykw"
What is being deployed?
Which services are affected?
Which users are affected?
Which environments are affected?
Is this code, config, data, infrastructure, or secret change?
Does this affect public behavior?
Does this affect security behavior?
Does this affect data or migrations?
Does this require coordination with other teams?
```

---

## 9.3 Deployment Scope Template

```text id="m52hv1"
Deployment Scope

Change:
Release version:
Environment:
Services affected:
Users affected:
Systems affected:
Code change: Yes / No
Configuration change: Yes / No
Database change: Yes / No
Security change: Yes / No
Infrastructure change: Yes / No
Dependencies:
Owner:
```

---

# 10. Step 2 — Classify Deployment Risk

## 10.1 Objective

Determine the risk level of deployment.

---

## 10.2 Deployment Risk Levels

| Risk Level | Description                                                                           |
| ---------- | ------------------------------------------------------------------------------------- |
| Low        | No runtime behavior change or limited non-production impact                           |
| Medium     | Limited production behavior change with clear rollback                                |
| High       | User-facing, security-sensitive, data-sensitive, or multi-system impact               |
| Critical   | Irreversible, destructive, high-traffic, security-critical, or production-wide impact |

---

## 10.3 Risk Factors

Risk increases when deployment involves:

- public API change
- authentication change
- authorization change
- database migration
- irreversible data transformation
- production secret rotation
- dependency upgrade
- infrastructure change
- high-traffic endpoint
- background job system
- payment system
- compliance-sensitive data
- weak rollback path
- weak observability
- incomplete testing
- unclear ownership

---

## 10.4 Deployment Risk Template

```text id="b9mrpj"
Deployment Risk Classification

Risk level:
Risk rationale:
User impact:
Data impact:
Security impact:
Operational impact:
Rollback complexity:
Observability readiness:
Approval required:
```

---

# 11. Step 3 — Review Pre-Deployment Verification

## 11.1 Objective

Confirm that appropriate verification has been performed before deployment.

---

## 11.2 Verification Checklist

Pre-deployment verification SHOULD include relevant checks:

```text id="m83xwl"
[ ] Build passed.
[ ] Unit tests passed.
[ ] Integration tests passed where relevant.
[ ] End-to-end tests passed where relevant.
[ ] Lint passed where relevant.
[ ] Type-check passed where relevant.
[ ] Security scan passed where relevant.
[ ] Dependency review completed where relevant.
[ ] Migration dry run completed where relevant.
[ ] Staging validation completed where relevant.
[ ] Manual smoke test completed where relevant.
```

---

## 11.3 Verification Evidence Template

```text id="yy7c6v"
Pre-Deployment Verification

Command or check:
Purpose:
Environment:
Result:
Failures:
Not verified:
Reason:
Required follow-up:
```

---

# 12. Step 4 — Review Configuration and Secrets

## 12.1 Objective

Ensure runtime configuration and secret references are safe and ready.

---

## 12.2 Configuration Review Questions

```text id="y2pvto"
Are required environment variables present?
Are default values safe?
Are feature flags configured correctly?
Are configuration values environment-specific?
Are old and new values documented where needed?
Can configuration be rolled back?
Is configuration validated at startup?
```

---

## 12.3 Secret Review Questions

```text id="zah2zj"
Are secrets stored in approved secret manager?
Are secret values excluded from logs?
Are secret references correct?
Are permissions least privilege?
Are production secrets protected from untrusted workflows?
Is rotation required?
Was any secret exposed during deployment preparation?
```

---

## 12.4 Configuration and Secret Template

```text id="iym9kq"
Configuration and Secret Review

Configuration changed:
Secret references changed:
Approved secret source:
Environment:
Validation:
Rollback value:
Exposure risk:
Owner:
```

---

# 13. Step 5 — Review Data and Migration Impact

## 13.1 Objective

Ensure data and database changes are safe, sequenced, and recoverable.

---

## 13.2 Data Impact Questions

```text id="tjytkn"
Does this change database schema?
Does this change data meaning?
Does this transform existing data?
Does this delete data?
Does this require backfill?
Does this require downtime?
Can old code run with new schema?
Can new code run with old schema?
Is rollback possible?
Is backup required?
```

---

## 13.3 Migration Safety Requirements

Database migrations SHOULD be:

- backward-compatible where possible
- tested before production
- reviewed for performance
- reviewed for locks
- reviewed for rollback or recovery
- sequenced safely with application code
- monitored during execution
- verified after completion

---

## 13.4 Migration Template

```text id="tdx2ja"
Migration Review

Migration type:
Backward compatible: Yes / No
Data destructive: Yes / No
Large table impact:
Lock risk:
Downtime required:
Backup required:
Rollback possible:
Recovery plan:
Verification:
Approval required:
```

---

# 14. Step 6 — Select Rollout Strategy

## 14.1 Objective

Choose a release strategy appropriate to risk.

---

## 14.2 Rollout Strategies

| Strategy              | Use Case                                          |
| --------------------- | ------------------------------------------------- |
| Direct Deployment     | Low-risk changes with easy rollback               |
| Feature Flag          | Behavior can be enabled or disabled at runtime    |
| Canary Release        | Limited traffic exposure before full rollout      |
| Blue-Green Deployment | Switch traffic between two environments           |
| Rolling Deployment    | Gradual replacement of instances                  |
| Dark Launch           | Deploy hidden functionality without user exposure |
| Internal Release      | Expose only to internal users first               |
| Staged Rollout        | Release by region, tenant, cohort, or percentage  |
| Manual Release        | High-control release requiring operator decision  |

---

## 14.3 Rollout Strategy Template

```text id="wld5l2"
Rollout Strategy

Selected strategy:
Reason:
Initial exposure:
Expansion criteria:
Stop criteria:
Rollback trigger:
Owner:
Monitoring:
```

---

# 15. Step 7 — Confirm Rollback or Recovery Plan

## 15.1 Objective

Ensure the team can restore safe operation if deployment fails.

---

## 15.2 Rollback Questions

```text id="w5s54p"
Can code be rolled back?
Can configuration be rolled back?
Can feature flag disable the change?
Can database change be rolled back?
Can data be restored?
What is irreversible?
Who performs rollback?
How long does rollback take?
How is rollback verified?
```

---

## 15.3 Rollback Plan Template

```text id="rafryj"
Rollback Plan

Rollback method:
Rollback owner:
Rollback trigger:
Steps:
Estimated time:
Data risk:
Configuration rollback:
Verification after rollback:
Limitations:
```

---

## 15.4 Recovery Plan Requirement

If rollback is not possible, recovery planning is mandatory.

Recovery may include:

- restore from backup
- forward fix
- disable feature
- isolate affected service
- pause background job
- revert configuration
- block traffic
- run corrective migration

---

# 16. Step 8 — Confirm Observability and Alerts

## 16.1 Objective

Ensure the deployment can be monitored during and after release.

---

## 16.2 Observability Requirements

Deployment SHOULD have visibility into:

- health checks
- error rate
- latency
- throughput
- logs
- traces
- resource usage
- queue depth
- job failures
- database errors
- security events
- business-critical metrics

---

## 16.3 Alert Review Questions

```text id="byj5sq"
What alerts may fire?
Are alerts actionable?
Who receives alerts?
What dashboard should be watched?
What metric indicates success?
What metric indicates failure?
Are logs safe and redacted?
Are correlation IDs available?
```

---

## 16.4 Observability Template

```text id="xv4q7q"
Deployment Observability

Health check:
Logs:
Metrics:
Traces:
Dashboard:
Alerts:
Success indicators:
Failure indicators:
Owner:
```

---

# 17. Step 9 — Execute Deployment With Controls

## 17.1 Objective

Deploy using the approved plan and required controls.

---

## 17.2 Execution Rules

Deployment execution SHOULD:

- follow approved release plan
- use controlled credentials
- avoid manual undocumented changes
- record deployment time
- record deployed version
- record operator or automation identity
- monitor during release
- pause or rollback when stop criteria are met
- preserve logs and deployment evidence

---

## 17.3 Deployment Execution Template

```text id="oy3o5m"
Deployment Execution Record

Deployment:
Environment:
Version:
Start time:
End time:
Operator:
Automation:
Result:
Issues:
Rollback triggered: Yes / No
Evidence location:
```

---

# 18. Step 10 — Perform Post-Deployment Verification

## 18.1 Objective

Confirm deployment succeeded in the target environment.

---

## 18.2 Post-Deployment Verification Checks

Post-deployment verification MAY include:

```text id="f00ejg"
[ ] Service health check passed.
[ ] Smoke test passed.
[ ] Key user flow works.
[ ] Error rate normal.
[ ] Latency normal.
[ ] Logs show expected behavior.
[ ] Metrics show expected behavior.
[ ] Background jobs running.
[ ] Queue depth stable.
[ ] Database migration completed.
[ ] Feature flag state confirmed.
[ ] Security events normal.
[ ] Rollback not required.
```

---

## 18.3 Post-Deployment Verification Template

```text id="oaqflq"
Post-Deployment Verification

Environment:
Version:
Checks performed:
Results:
Metrics reviewed:
Logs reviewed:
Failures:
Rollback required: Yes / No
Owner:
Time:
```

---

# 19. Deployment Gates

Deployment gates are checkpoints that must be satisfied before release.

| Gate                   | Objective                                 |
| ---------------------- | ----------------------------------------- |
| Gate 1 — Scope         | Confirm what is being deployed            |
| Gate 2 — Risk          | Classify deployment risk                  |
| Gate 3 — Verification  | Confirm tests and checks                  |
| Gate 4 — Configuration | Confirm runtime config and secrets        |
| Gate 5 — Data          | Confirm migration and data safety         |
| Gate 6 — Rollout       | Confirm rollout strategy                  |
| Gate 7 — Rollback      | Confirm rollback or recovery              |
| Gate 8 — Observability | Confirm monitoring and alerts             |
| Gate 9 — Approval      | Confirm required human approval           |
| Gate 10 — Post-Deploy  | Confirm production behavior after release |

---

# 20. Deployment Risk Controls by Level

## 20.1 Low Risk

Examples:

- documentation-only release
- non-runtime comment change
- minor internal tool copy update

Minimum controls:

- confirm no runtime behavior change
- confirm no deployment impact
- concise report

---

## 20.2 Medium Risk

Examples:

- small feature release
- isolated bug fix
- non-sensitive configuration change
- feature behind flag

Minimum controls:

- targeted tests
- build verification
- rollback method
- basic monitoring
- post-deployment smoke check

---

## 20.3 High Risk

Examples:

- public API behavior change
- authentication or authorization change
- production configuration change
- dependency upgrade
- background job logic change
- database schema change

Minimum controls:

- full risk classification
- relevant test evidence
- staging validation where possible
- deployment plan
- rollback plan
- observability review
- human approval
- post-deployment verification

---

## 20.4 Critical Risk

Examples:

- destructive migration
- irreversible data transformation
- production-wide infrastructure change
- secret exposure response
- identity system migration
- payment system release
- security-critical emergency fix

Minimum controls:

- formal deployment plan
- formal approval
- rollback or recovery plan
- backup or restoration plan where applicable
- incident readiness
- real-time monitoring
- communication plan
- post-deployment verification
- audit evidence

---

# 21. Feature Flag Deployment Policy

## 21.1 Objective

Use feature flags to reduce deployment risk where appropriate.

---

## 21.2 Feature Flag Requirements

Feature flags SHOULD have:

- clear owner
- clear purpose
- default state
- rollout plan
- rollback behavior
- expiration or cleanup plan
- monitoring
- documentation
- safe fallback

---

## 21.3 Feature Flag Risks

Feature flags can create risk when:

- flags are permanent
- flag logic is complex
- old behavior is not tested
- new behavior is not tested
- flags control security behavior unsafely
- flags are enabled accidentally
- flag state differs across environments

---

## 21.4 Feature Flag Template

```text id="syabck"
Feature Flag Review

Flag name:
Purpose:
Default state:
Owner:
Rollout plan:
Rollback behavior:
Monitoring:
Expiration:
Cleanup plan:
Risk:
```

---

# 22. Configuration Deployment Policy

## 22.1 Objective

Configuration changes must be reviewed as operational changes.

---

## 22.2 Configuration Requirements

Configuration changes SHOULD document:

- old value
- new value
- environment
- reason
- owner
- validation
- rollback value
- deployment timing
- risk
- approval where required

---

## 22.3 Unsafe Configuration Examples

Unsafe examples include:

- disabling authentication
- enabling debug mode in production
- opening CORS broadly
- changing database URL without verification
- changing queue concurrency without monitoring
- disabling TLS validation
- changing secret reference without rotation review

---

# 23. Dependency Deployment Policy

## 23.1 Objective

Dependency changes must be deployed with compatibility and security review.

---

## 23.2 Dependency Deployment Requirements

Dependency releases SHOULD include:

- dependency change rationale
- breaking change review
- security review
- build verification
- test verification
- lock file review
- rollback approach
- production monitoring

---

# 24. Emergency Deployment Policy

## 24.1 Objective

Allow urgent changes while preserving minimum safety.

---

## 24.2 Emergency Deployment Examples

Emergency deployment may be required for:

- active security vulnerability
- production outage
- data corruption risk
- critical customer-impacting defect
- secret exposure
- compliance-critical remediation

---

## 24.3 Emergency Minimum Controls

Even during emergency, teams SHOULD preserve:

```text id="j1pz6g"
[ ] Risk owner identified.
[ ] Change scope documented.
[ ] Critical verification performed where possible.
[ ] Rollback or recovery considered.
[ ] Monitoring defined.
[ ] Approval or incident commander authorization recorded.
[ ] Post-deployment verification performed.
[ ] Follow-up review scheduled.
```

---

## 24.4 Emergency Anti-Pattern

Bad:

```text id="q26h8m"
Deploy unknown change directly to production with no record because it is urgent.
```

Good:

```text id="3nltxq"
Deploy minimal fix with incident commander approval, record evidence, monitor production, and complete post-incident review.
```

---

# 25. AI Agent Deployment Rules

AI Coding Agents MUST follow these rules.

```text id="ergrzi"
[ ] Do not claim deployment is safe without deployment review.
[ ] Do not claim production readiness from local tests alone.
[ ] Do not recommend high-risk deployment without rollback review.
[ ] Do not hide failed pre-deployment checks.
[ ] Do not ignore configuration and secret impact.
[ ] Do not approve deployment on behalf of humans.
[ ] Do not perform destructive deployment actions without explicit authorization.
[ ] Do not expose secrets in deployment reports.
[ ] Do not claim post-deployment success without evidence.
```

---

# 26. Deployment Safety Checklist

Before completing deployment-relevant work, confirm:

```text id="v3vknl"
[ ] Deployment scope identified.
[ ] Deployment risk classified.
[ ] Pre-deployment verification reviewed.
[ ] Configuration impact reviewed.
[ ] Secret impact reviewed.
[ ] Data and migration impact reviewed.
[ ] Rollout strategy selected.
[ ] Rollback or recovery plan confirmed.
[ ] Observability and alerts reviewed.
[ ] Required approvals identified.
[ ] Post-deployment verification defined.
[ ] Residual deployment risk disclosed.
```

---

# 27. Deployment Anti-Patterns

## 27.1 Local Tests Equal Production Ready

Bad:

```text id="ug88tg"
All local tests pass, so this is production-ready.
```

Good:

```text id="a19tde"
Local tests passed. Production readiness still requires deployment, rollback, and observability review.
```

---

## 27.2 Deployment Without Rollback

Bad:

```text id="j1z6mv"
Deploy schema change without rollback or recovery plan.
```

Good:

```text id="oxthd0"
Define migration sequence, backup, recovery, and post-migration verification before release.
```

---

## 27.3 Hidden Configuration Change

Bad:

```text id="ub7zt9"
Change production environment variable manually without record.
```

Good:

```text id="jkcmiw"
Record old value, new value, owner, reason, rollback value, and validation result.
```

---

## 27.4 No Post-Deployment Verification

Bad:

```text id="nzm53i"
Deploy and assume success because pipeline completed.
```

Good:

```text id="e9j3c4"
Confirm service health, smoke tests, logs, metrics, and error rates after deployment.
```

---

## 27.5 Uncontrolled Migration

Bad:

```text id="kw93vk"
Run destructive migration during peak traffic without backup or approval.
```

Good:

```text id="spwuu1"
Schedule migration, verify backup, assess locks, approve risk, monitor execution, and validate results.
```

---

# 28. Examples

## 28.1 Example — Medium-Risk Feature Flag Release

Task:

Release new dashboard filter behind a feature flag.

Deployment review:

```text id="qs9nhm"
Risk level: Medium
Rollout strategy: Feature flag
Pre-deployment verification: Component tests and API tests passed
Rollback: Disable feature flag
Observability: Monitor dashboard error rate and filter usage
Post-deployment verification: Smoke test dashboard filter
```

---

## 28.2 Example — High-Risk Authorization Deployment

Task:

Deploy change to admin authorization policy.

Deployment review:

```text id="mg7vll"
Risk level: High
Security impact: Authorization behavior changes
Verification: Missing token, normal user denied, admin allowed tests passed
Rollout strategy: Deploy during monitored window
Rollback: Revert policy change
Observability: Authorization denial logs and admin route error rate
Approval: Security review recommended before production
```

---

## 28.3 Example — Critical Database Migration

Task:

Remove deprecated column from production table.

Deployment review:

```text id="odfpht"
Risk level: Critical
Data impact: Destructive schema change
Required controls:
- confirm column unused
- backup production data
- deploy code that no longer reads column
- verify old/new compatibility
- schedule migration
- define recovery plan
- obtain approval
- monitor migration
```

---

## 28.4 Example — Emergency Security Fix

Task:

Patch active authentication bypass.

Deployment review:

```text id="t7107m"
Risk level: Critical
Emergency release: Yes
Minimum controls:
- incident commander approval
- targeted auth regression tests
- rollback plan
- real-time monitoring
- post-deployment verification
- post-incident review
```

---

# 29. Deployment Evidence Register

For high-risk and critical-risk deployments, maintain a Deployment Evidence Register.

Template:

```text id="m239q0"
Deployment Evidence Register

Task:
Release:
Environment:
Risk level:
Scope:
Pre-deployment checks:
Configuration review:
Secret review:
Migration review:
Rollout strategy:
Rollback plan:
Observability:
Approvals:
Deployment result:
Post-deployment verification:
Residual risk:
Date:
Owner:
```

Example:

```text id="ml8n66"
Task: Admin authorization policy release
Release: 2026.01.15-auth-policy
Environment: Production
Risk level: High
Scope: Authorization policy service
Pre-deployment checks:
- npm test -- auth → 16/16 passing
Secret review:
- No secret change
Migration review:
- No migration
Rollout strategy:
- Monitored deployment window
Rollback plan:
- Revert policy service version
Observability:
- Admin route 403/500 rates
Approvals:
- Security review required
Post-deployment verification:
- Pending production smoke test
Residual risk:
- Staging-only validation completed
Owner:
- Platform Security Team
```

---

# 30. Deployment Metrics

Organizations SHOULD track:

- deployment frequency
- deployment success rate
- deployment failure rate
- rollback frequency
- change failure rate
- post-deployment incident count
- deployment lead time
- deployment duration
- failed migration count
- emergency deployment count
- high-risk deployment approval rate
- feature flag cleanup rate
- post-deployment verification completion rate
- unauthorized deployment incidents
- AI unsupported production-readiness claims

---

# 31. Audit Criteria

An auditor SHOULD be able to confirm:

- deployment scope was documented
- deployment risk was classified
- pre-deployment verification was reviewed
- configuration and secrets were reviewed
- data and migration impact was reviewed
- rollout strategy was selected
- rollback or recovery plan existed
- observability and alerting were considered
- approvals were recorded where required
- deployment execution evidence exists
- post-deployment verification was performed or limitations were disclosed
- residual risk was disclosed
- AI agent did not overclaim production readiness

---

# 32. Relationship to Other EAIES Documents

This document builds on:

```text id="j8krmm"
Volume-V-Operations/README.md
```

It depends on governance from:

```text id="txty80"
Volume-I-Governance/03-Engineering-Gates.md
Volume-I-Governance/04-Risk-Based-Governance.md
```

It depends on engineering verification from:

```text id="q6z3cc"
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
Volume-III-Engineering/03-Testing-Standard.md
```

It depends on security and compliance controls from:

```text id="u9y4qk"
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-IV-Security-Risk-Compliance/03-Secret-Management.md
Volume-IV-Security-Risk-Compliance/04-Compliance-Mapping.md
```

It is followed by:

```text id="z60x72"
Volume-V-Operations/02-Observability.md
Volume-V-Operations/03-Rollback-Plan.md
Volume-V-Operations/04-Incident-Response.md
```

---

# 33. Summary

Deployment Safety ensures that software changes are released with control, evidence, monitoring, and recovery options.

The essential rules are:

```text id="sne3q0"
Classify deployment risk.
Verify before deployment.
Review configuration and secrets.
Review data and migration impact.
Choose a rollout strategy.
Confirm rollback or recovery.
Define observability.
Obtain approval where required.
Verify after deployment.
Avoid unsupported production-readiness claims.
```

AI Coding Agents and engineers must treat deployment as an operational risk event.

A change is not production-ready merely because the code was generated, reviewed, or tested locally.

Production readiness requires operational evidence.

---

# 34. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 35. Next Document

Continue with:

```text id="pi3b89"
Volume-V-Operations/02-Observability.md
```

This next document defines the enterprise standard for logs, metrics, traces, alerts, dashboards, health checks, correlation IDs, and operational visibility.
