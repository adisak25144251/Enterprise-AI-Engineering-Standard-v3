# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume V — Operations

# Chapter 3 — Rollback Plan

---

## Document Metadata

| Field             | Value                                                                                                                                                                  |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-OPS-003                                                                                                                                                          |
| Document Name     | Rollback Plan                                                                                                                                                          |
| Version           | 3.0 Draft                                                                                                                                                              |
| Status            | Normative                                                                                                                                                              |
| Classification    | Enterprise Operations Standard                                                                                                                                         |
| Owner             | Engineering Governance Board                                                                                                                                           |
| Review Cycle      | Quarterly                                                                                                                                                              |
| Applies To        | AI Coding Agents, Software Engineers, DevOps, SRE, Platform Engineers, Release Managers, Incident Responders                                                           |
| Related Documents | EAIES-OPS-README, EAIES-OPS-001, EAIES-OPS-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-004, EAIES-ENG-002, EAIES-ENG-003, EAIES-SRC-001, EAIES-SRC-003, EAIES-SRC-004 |

---

# 1. Executive Summary

This document defines the enterprise standard for rollback planning, recovery planning, and safe reversal of operational changes in AI-assisted software engineering.

A rollback plan explains how a team can restore a known safe state when a deployment, configuration change, migration, feature release, dependency upgrade, infrastructure change, or security change causes unacceptable impact.

The central rule is:

```text id="b4xz7k"
A high-risk change must not be released unless rollback or recovery has been considered before deployment.
```

AI Coding Agents and human engineers MUST NOT claim that a change is reversible unless the rollback path, limitations, data impact, verification method, and ownership are clearly understood.

Rollback planning is part of production safety, not an afterthought.

---

# 2. Purpose

The purpose of this document is to define how rollback and recovery plans must be created, reviewed, verified, executed, and reported.

This standard helps prevent:

- failed releases with no recovery path
- irreversible data damage
- unsafe database rollback
- configuration drift
- hidden dependency on new code
- broken old-code/new-schema compatibility
- incomplete restoration
- rollback that worsens an incident
- unverified recovery claims
- missing rollback ownership
- lack of audit evidence during incidents

Rollback planning improves confidence in deployment safety and incident response.

---

# 3. Scope

This document applies to rollback and recovery planning for:

- application deployments
- frontend releases
- backend releases
- API changes
- public contract changes
- database migrations
- data backfills
- configuration changes
- secret rotations
- infrastructure changes
- dependency upgrades
- feature flag rollouts
- background job changes
- queue consumer changes
- scheduled tasks
- CI/CD changes
- security fixes
- emergency deployments
- production incidents

This document applies to:

- AI Coding Agents
- Software Engineers
- DevOps Engineers
- SRE Teams
- Platform Engineers
- Release Managers
- Security Engineers
- Incident Responders
- Engineering Managers
- Product Owners
- Change Approvers

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword             | Meaning                                                                                    |
| ------------------- | ------------------------------------------------------------------------------------------ |
| MUST                | Mandatory requirement                                                                      |
| MUST NOT            | Strict prohibition                                                                         |
| SHALL               | Enterprise-level mandatory requirement                                                     |
| SHALL NOT           | Enterprise-level prohibition                                                               |
| SHOULD              | Strong recommendation                                                                      |
| SHOULD NOT          | Strong recommendation against                                                              |
| MAY                 | Optional practice                                                                          |
| ROLLBACK            | Reverting code, configuration, data, or infrastructure to a prior known safe state         |
| RECOVERY            | Restoring safe operation when direct rollback is impossible or unsafe                      |
| FORWARD FIX         | Applying a new corrective change instead of reverting                                      |
| REVERSIBLE CHANGE   | A change that can be safely undone                                                         |
| IRREVERSIBLE CHANGE | A change that cannot be fully undone without data loss, manual repair, or recovery process |
| ROLLBACK TRIGGER    | Condition that initiates rollback                                                          |
| SAFE STATE          | Known acceptable operational condition                                                     |

AI Coding Agents MUST distinguish between rollback, recovery, forward fix, mitigation, and unsupported assumptions.

---

# 5. Definitions

## 5.1 Rollback

Rollback is the act of returning a system to a previous known safe state.

Examples:

- revert application version
- disable feature flag
- restore previous configuration
- redeploy previous container image
- revert infrastructure change
- restore previous routing
- roll back a migration if safe

---

## 5.2 Recovery

Recovery is the process of restoring acceptable operation when direct rollback is unavailable, unsafe, or incomplete.

Examples:

- restore database from backup
- apply corrective migration
- rebuild corrupted index
- pause background jobs
- reprocess failed messages
- rotate compromised secret
- isolate affected service
- apply forward fix

---

## 5.3 Forward Fix

A forward fix is a new change applied to correct a failed deployment without reverting the original change.

Forward fixes may be appropriate when:

- rollback is impossible
- rollback would cause greater harm
- data has already migrated forward
- dependency version cannot be safely downgraded
- security fix must remain in place
- fast targeted correction is safer than full rollback

Forward fixes require risk review.

---

## 5.4 Reversible Change

A reversible change can be undone safely with low operational risk.

Examples:

- disable feature flag
- revert application code
- restore prior configuration value
- remove newly added non-critical UI element
- redeploy previous artifact

---

## 5.5 Irreversible Change

An irreversible change cannot be undone safely without special recovery actions.

Examples:

- destructive database migration
- data deletion
- data transformation without backup
- encryption key rotation without old key retention
- irreversible external API operation
- permanent account deletion
- payment capture
- email sent to users
- public notification

Irreversible changes require stronger controls.

---

# 6. Core Rollback Rule

AI Coding Agents and engineering teams MUST follow this rule:

```text id="y8yib2"
Do not release high-risk changes without rollback or recovery review.
Do not claim rollback is possible without a tested or reasoned rollback path.
Do not treat database rollback as safe by default.
Do not hide irreversible risk.
```

Rollback planning must define:

- what can be reverted
- what cannot be reverted
- who performs rollback
- what triggers rollback
- how rollback is executed
- how rollback is verified
- what residual risk remains

---

# 7. Rollback Planning Principles

## 7.1 Plan Before Deployment

Rollback planning MUST occur before deployment for high-risk and critical-risk changes.

Planning after production failure is too late.

---

## 7.2 Prefer Reversible Changes

Engineering teams SHOULD prefer changes that can be safely reversed.

Examples:

- additive database changes
- feature flags
- backward-compatible APIs
- staged rollouts
- configuration toggles
- dual-write with verification
- read-path migration before write-path migration

---

## 7.3 Separate Code and Data Risk

Code can often be redeployed.

Data may not be easily restored.

Rollback plans MUST separately consider:

- code rollback
- configuration rollback
- database rollback
- data recovery
- external side effects
- user-visible impact

---

## 7.4 Rollback Must Be Verifiable

Rollback is not complete until safe operation is verified.

Verification may include:

- health checks
- smoke tests
- metrics review
- logs review
- data integrity checks
- user flow checks
- background job checks
- security checks

---

## 7.5 Rollback Must Not Create Greater Harm

Rollback may be unsafe when:

- new data format is incompatible with old code
- migration changed data irreversibly
- external systems already processed events
- security patch must remain
- old version has known critical vulnerability
- users have already acted on new behavior

In these cases, recovery or forward fix may be safer.

---

## 7.6 Ownership Must Be Clear

A rollback plan MUST identify who can authorize and execute rollback.

For critical changes, an incident commander, release owner, or operations owner should be identified.

---

## 7.7 Evidence Over Assumption

AI Coding Agents MUST NOT claim:

```text id="vzyi2h"
Rollback is easy.
Rollback is safe.
We can revert if needed.
Recovery is covered.
```

unless the rollback or recovery path is specific and reviewed.

---

# 8. Rollback Planning Workflow

The standard rollback planning workflow contains ten steps.

```text id="m1pm75"
Step 1  — Identify Rollback Scope
Step 2  — Classify Reversibility
Step 3  — Identify Rollback Triggers
Step 4  — Define Rollback Method
Step 5  — Review Data and Migration Risk
Step 6  — Review Configuration and Secret Risk
Step 7  — Define Recovery Plan if Rollback Is Unsafe
Step 8  — Verify Rollback Readiness
Step 9  — Execute Rollback if Triggered
Step 10 — Verify Recovery and Report Evidence
```

Workflow diagram:

```text id="i9b0uw"
Rollback Scope
    ↓
Reversibility
    ↓
Triggers
    ↓
Rollback Method
    ↓
Data / Migration Risk
    ↓
Configuration / Secret Risk
    ↓
Recovery Plan
    ↓
Readiness Verification
    ↓
Rollback Execution
    ↓
Recovery Verification
```

---

# 9. Step 1 — Identify Rollback Scope

## 9.1 Objective

Define exactly what must be reversed if the change fails.

---

## 9.2 Rollback Scope Questions

```text id="n2px7f"
What changed?
Was code deployed?
Was configuration changed?
Was database schema changed?
Was data transformed?
Was infrastructure changed?
Was a feature flag enabled?
Were secrets rotated?
Were external systems called?
Were messages sent or jobs processed?
What users or systems are affected?
```

---

## 9.3 Rollback Scope Template

```text id="n7yx6v"
Rollback Scope

Task:
Release:
Environment:
Code change:
Configuration change:
Database change:
Data change:
Infrastructure change:
Secret change:
External side effect:
Affected systems:
Affected users:
Owner:
```

---

# 10. Step 2 — Classify Reversibility

## 10.1 Objective

Determine whether the change can be rolled back directly, partially, or not at all.

---

## 10.2 Reversibility Categories

| Category                | Meaning                                                                  |
| ----------------------- | ------------------------------------------------------------------------ |
| Fully Reversible        | Change can be safely restored to previous state                          |
| Mostly Reversible       | Main behavior can be reverted but minor side effects remain              |
| Partially Reversible    | Some components can be reverted; data or external side effects remain    |
| Not Directly Reversible | Requires recovery, repair, or forward fix                                |
| Irreversible            | Cannot be undone without loss, external intervention, or formal recovery |

---

## 10.3 Reversibility Template

```text id="jm7sf0"
Reversibility Classification

Change:
Reversibility:
Reason:
Rollback limitations:
Data risk:
External side effects:
Recovery required:
Approval required:
```

---

# 11. Step 3 — Identify Rollback Triggers

## 11.1 Objective

Define objective conditions that trigger rollback or recovery.

---

## 11.2 Rollback Trigger Examples

Rollback may be triggered by:

- deployment failure
- health check failure
- smoke test failure
- elevated error rate
- latency regression
- authorization failures
- authentication failures
- data corruption signal
- queue backlog
- job failure spike
- customer-impacting defect
- security alert
- failed migration
- abnormal logs
- operator decision
- incident commander decision

---

## 11.3 Rollback Trigger Template

```text id="qlnkhs"
Rollback Triggers

Trigger:
Metric or signal:
Threshold:
Observation window:
Decision owner:
Action:
Escalation:
```

---

# 12. Step 4 — Define Rollback Method

## 12.1 Objective

Define the concrete rollback steps.

---

## 12.2 Rollback Methods

Common rollback methods include:

- redeploy previous artifact
- revert commit
- restore previous container image
- disable feature flag
- restore configuration value
- revert infrastructure change
- stop background job
- pause queue consumer
- route traffic to previous environment
- restore database backup
- apply corrective migration
- rotate secret again
- remove bad dependency version

---

## 12.3 Rollback Method Template

```text id="lumijx"
Rollback Method

Method:
Owner:
Authorization required:
Step 1:
Step 2:
Step 3:
Estimated time:
Required tools:
Expected result:
Verification:
Limitations:
```

---

# 13. Step 5 — Review Data and Migration Risk

## 13.1 Objective

Determine whether data changes affect rollback safety.

---

## 13.2 Data Risk Questions

```text id="qoaluv"
Was data deleted?
Was data transformed?
Was schema changed?
Can old code read new schema?
Can new code read old schema?
Was a backfill performed?
Can backfill be reversed?
Was a backup taken?
Can backup be restored?
What data may be inconsistent after rollback?
```

---

## 13.3 Migration Rollback Rules

Database rollback MUST NOT be assumed safe.

Before rollback, review:

- migration type
- data loss risk
- compatibility with old code
- lock risk
- backup availability
- recovery time
- transaction scope
- replication impact
- dependent services
- migration history integrity

---

## 13.4 Safe Migration Pattern

Prefer expand-and-contract migration:

```text id="fgzsyp"
1. Add new schema without breaking old code.
2. Deploy code compatible with old and new schema.
3. Backfill data safely.
4. Switch reads/writes gradually.
5. Verify.
6. Remove old schema only after safe window.
```

This pattern improves rollback safety.

---

## 13.5 Data and Migration Template

```text id="71pzdv"
Data and Migration Rollback Review

Migration:
Data destructive: Yes / No
Backward compatible: Yes / No
Old code compatible with new schema: Yes / No / Unknown
Backup available: Yes / No
Restore tested: Yes / No
Rollback migration available: Yes / No
Recovery plan:
Residual risk:
```

---

# 14. Step 6 — Review Configuration and Secret Risk

## 14.1 Objective

Determine whether configuration or secret changes affect rollback.

---

## 14.2 Configuration Rollback Questions

```text id="520e63"
What configuration changed?
What was the previous value?
What is the rollback value?
Who can change it?
Is change audited?
Does rollback require service restart?
Does rollback affect multiple environments?
Can the system validate the restored value?
```

---

## 14.3 Secret Rollback Questions

```text id="oa27lq"
Was a secret rotated?
Was old secret revoked?
Can old secret be safely restored?
Would restoring old secret reintroduce exposure?
Do dependent systems use the new secret?
Is dual-secret support available?
Was rotation verified?
```

---

## 14.4 Secret Rollback Rule

If a secret was rotated because of exposure, rollback to the exposed secret is prohibited unless explicitly approved by security leadership under emergency conditions.

Usually, recovery requires correcting the new secret integration, not restoring the compromised secret.

---

## 14.5 Configuration and Secret Template

```text id="w6xhiu"
Configuration / Secret Rollback Review

Configuration changed:
Previous value documented:
Rollback value:
Secret changed:
Old secret revoked:
Rollback to old secret allowed: Yes / No
Recovery method:
Owner:
Risk:
```

---

# 15. Step 7 — Define Recovery Plan if Rollback Is Unsafe

## 15.1 Objective

Create a recovery plan when direct rollback is impossible, incomplete, or unsafe.

---

## 15.2 Recovery Options

Recovery may include:

- forward fix
- disable feature
- apply corrective migration
- restore from backup
- reprocess data
- isolate affected tenant
- pause queue
- drain queue
- replay events
- rotate credentials
- switch provider
- reroute traffic
- scale capacity
- block affected operation
- manual data repair

---

## 15.3 Recovery Plan Template

```text id="g2b1jo"
Recovery Plan

Why rollback is unsafe:
Recovery method:
Owner:
Steps:
Expected result:
Data repair needed:
Customer impact:
Verification:
Approval required:
Residual risk:
```

---

# 16. Step 8 — Verify Rollback Readiness

## 16.1 Objective

Confirm that rollback can be performed if needed.

---

## 16.2 Rollback Readiness Checks

```text id="e2pruo"
[ ] Previous artifact exists.
[ ] Previous configuration values are known.
[ ] Feature flag can disable change.
[ ] Rollback owner identified.
[ ] Rollback permission available.
[ ] Rollback steps documented.
[ ] Data risk reviewed.
[ ] Migration recovery reviewed.
[ ] Observability signals identified.
[ ] Post-rollback verification defined.
```

---

## 16.3 Rollback Readiness Template

```text id="231xmp"
Rollback Readiness Review

Ready: Yes / No / Partial
Previous version available:
Rollback steps documented:
Rollback permissions verified:
Data recovery ready:
Monitoring ready:
Verification defined:
Limitations:
Approval required:
```

---

# 17. Step 9 — Execute Rollback if Triggered

## 17.1 Objective

Perform rollback safely when trigger conditions are met.

---

## 17.2 Execution Rules

Rollback execution SHOULD:

- be authorized by appropriate owner
- follow documented steps
- preserve evidence
- communicate status
- avoid uncontrolled manual changes
- monitor impact
- stop if rollback causes greater harm
- escalate if recovery is needed

---

## 17.3 Rollback Execution Template

```text id="s0rmeo"
Rollback Execution Record

Trigger:
Decision owner:
Start time:
End time:
Steps performed:
Systems affected:
Result:
Issues:
Recovery needed:
Evidence location:
```

---

# 18. Step 10 — Verify Recovery and Report Evidence

## 18.1 Objective

Confirm that rollback or recovery restored acceptable operation.

---

## 18.2 Post-Rollback Verification

Verification SHOULD include:

```text id="2c3n28"
[ ] Health checks passing.
[ ] Smoke tests passing.
[ ] Error rate normal.
[ ] Latency normal.
[ ] Logs show expected behavior.
[ ] Queue depth stable.
[ ] Background jobs stable.
[ ] Database state verified.
[ ] Security behavior verified.
[ ] Customer impact stopped or reduced.
```

---

## 18.3 Post-Rollback Verification Template

```text id="tb42p8"
Post-Rollback Verification

Environment:
Version or state:
Checks performed:
Metrics reviewed:
Logs reviewed:
Data reviewed:
Result:
Remaining issues:
Owner:
Time:
```

---

# 19. Rollback Strategy by Change Type

## 19.1 Application Code Change

Rollback options:

- redeploy previous version
- revert commit
- disable feature flag
- route traffic to previous environment

Review:

- old version availability
- compatibility with current data
- dependency compatibility
- configuration compatibility

---

## 19.2 Configuration Change

Rollback options:

- restore previous value
- disable config flag
- redeploy previous configuration
- restart service if required

Review:

- previous value
- propagation delay
- environment scope
- validation
- audit record

---

## 19.3 Database Migration

Rollback options:

- backward-compatible rollback migration
- restore backup
- apply corrective migration
- forward fix
- dual-write correction
- data repair

Review:

- data loss risk
- old/new code compatibility
- backup freshness
- restore time objective
- lock and downtime risk

---

## 19.4 Feature Flag Rollout

Rollback options:

- disable flag
- reduce rollout percentage
- restrict to internal users
- remove affected cohort
- pause experiment

Review:

- flag owner
- default value
- propagation time
- effect on user sessions
- old path compatibility

---

## 19.5 Dependency Upgrade

Rollback options:

- restore previous dependency version
- restore previous lock file
- redeploy previous artifact
- disable dependent feature

Review:

- transitive dependency changes
- build compatibility
- security impact of downgrade
- data compatibility

---

## 19.6 Secret Rotation

Recovery options:

- fix new secret reference
- re-rotate secret
- update dependent systems
- use dual-secret window if safe
- revoke compromised secret

Review:

- never restore exposed secret without security approval
- dependent service readiness
- rotation verification
- audit evidence

---

## 19.7 Infrastructure Change

Rollback options:

- revert infrastructure-as-code
- restore previous resource configuration
- route traffic back
- scale previous capacity
- restore network policy
- reattach previous storage where safe

Review:

- stateful resource impact
- provider propagation delay
- dependency impact
- access control impact

---

# 20. Rollback Risk by Level

## 20.1 Low Risk

Examples:

- documentation deployment
- non-runtime metadata change
- internal comment update

Minimum rollback review:

- confirm no operational rollback required

---

## 20.2 Medium Risk

Examples:

- feature behind flag
- isolated bug fix
- non-critical configuration

Minimum rollback review:

- previous version or flag rollback
- basic verification
- owner identified

---

## 20.3 High Risk

Examples:

- public API change
- authorization change
- background job change
- database schema change
- production configuration change

Minimum rollback review:

- documented rollback method
- data impact review
- observability review
- post-rollback verification
- human approval recommendation

---

## 20.4 Critical Risk

Examples:

- destructive migration
- production secret exposure
- identity system migration
- payment flow change
- irreversible data transformation
- production-wide infrastructure change

Minimum rollback/recovery review:

- formal rollback or recovery plan
- backup or restore plan where applicable
- approval record
- incident readiness
- real-time monitoring
- post-recovery verification
- audit evidence

---

# 21. Rollback and Observability

Rollback depends on observability.

Teams must know:

```text id="mgwwn7"
When rollback is needed.
Whether rollback is working.
Whether rollback restored safe operation.
Whether residual damage remains.
```

Rollback plans SHOULD identify:

- dashboard
- metrics
- logs
- alerts
- health checks
- smoke tests
- business signals

---

# 22. Rollback and Incident Response

Rollback may occur during an incident.

Incident response must record:

- detection time
- decision time
- rollback trigger
- rollback owner
- rollback steps
- verification results
- unresolved impact
- follow-up actions

If rollback fails, recovery and escalation are required.

---

# 23. AI Agent Rollback Rules

AI Coding Agents MUST follow these rules.

```text id="u42ulu"
[ ] Do not claim rollback is possible without reviewing data and configuration impact.
[ ] Do not recommend database rollback casually.
[ ] Do not recommend restoring exposed secrets.
[ ] Do not hide irreversible change risk.
[ ] Do not claim recovery succeeded without verification evidence.
[ ] Do not approve rollback for high-risk systems on behalf of humans.
[ ] Do not execute destructive rollback actions without explicit authorization.
[ ] Do not omit residual risk after rollback.
```

---

# 24. Rollback Plan Checklist

Before completing rollback-relevant work, confirm:

```text id="dvw0uv"
[ ] Rollback scope identified.
[ ] Reversibility classified.
[ ] Rollback triggers defined.
[ ] Rollback method documented.
[ ] Data and migration risk reviewed.
[ ] Configuration rollback reviewed.
[ ] Secret rollback risk reviewed.
[ ] Recovery plan defined if rollback is unsafe.
[ ] Rollback owner identified.
[ ] Required approval identified.
[ ] Observability signals identified.
[ ] Post-rollback verification defined.
[ ] Residual risk disclosed.
```

---

# 25. Rollback Anti-Patterns

## 25.1 “Just Revert” Assumption

Bad:

```text id="uydfg2"
If anything fails, just revert the commit.
```

Good:

```text id="ylwbrf"
Revert code only after confirming schema, configuration, dependency, and data compatibility.
```

---

## 25.2 Database Rollback Without Data Review

Bad:

```text id="xsfyem"
Rollback destructive migration without checking data loss.
```

Good:

```text id="80bxqn"
Use backup, compatibility review, and recovery plan before database rollback.
```

---

## 25.3 Restore Exposed Secret

Bad:

```text id="e7jsbd"
Rollback secret rotation by restoring leaked token.
```

Good:

```text id="44uexk"
Fix new secret integration or rotate again; do not reuse exposed secret.
```

---

## 25.4 No Verification After Rollback

Bad:

```text id="lhgx3v"
Rollback completed, assume system recovered.
```

Good:

```text id="dpdvy8"
Run health checks, smoke tests, metrics review, logs review, and data validation where relevant.
```

---

## 25.5 Rollback Owner Unknown

Bad:

```text id="3tij1m"
Everyone assumes someone else can rollback.
```

Good:

```text id="r1gb3t"
Identify rollback owner, approver, required access, and escalation path before deployment.
```

---

# 26. Examples

## 26.1 Example — Feature Flag Rollback

Task:

Release new dashboard experience behind feature flag.

Rollback plan:

```text id="ksscx4"
Rollback trigger:
- dashboard error rate exceeds threshold
- user complaints spike
- smoke test fails

Rollback method:
- disable DASHBOARD_V2_ENABLED
- verify old dashboard loads
- monitor dashboard error rate

Verification:
- smoke test old dashboard
- confirm logs show v1 path
- monitor 30 minutes
```

---

## 26.2 Example — Authorization Change Rollback

Task:

Deploy stricter admin authorization policy.

Rollback review:

```text id="zr960w"
Rollback method:
- redeploy previous policy version

Risk:
- rollback may reintroduce authorization weakness

Recovery alternative:
- apply forward fix if new policy blocks valid admins but old policy is insecure

Verification:
- normal user denied
- admin user allowed
- auth denial logs normal
```

---

## 26.3 Example — Database Migration Recovery

Task:

Rename column in production table.

Safer plan:

```text id="s4x3n0"
1. Add new column.
2. Deploy code that writes both old and new columns.
3. Backfill new column.
4. Switch reads to new column.
5. Verify.
6. Remove old column only after safe window.
```

Rollback advantage:

```text id="4nyd1g"
Old code can continue reading old column during early phases.
```

---

## 26.4 Example — Secret Rotation Recovery

Task:

Rotate production payment provider secret.

Recovery plan:

```text id="uvpjjl"
If new secret fails:
- do not restore exposed old secret
- verify new secret value in secret manager
- verify deployment references correct secret version
- reissue new secret if needed
- restart affected services
- test payment provider connectivity
```

---

# 27. Rollback Evidence Register

For high-risk and critical-risk changes, maintain a Rollback Evidence Register.

Template:

```text id="0zzhl6"
Rollback Evidence Register

Task:
Release:
Environment:
Risk level:
Rollback scope:
Reversibility:
Rollback triggers:
Rollback method:
Data risk:
Configuration risk:
Secret risk:
Recovery plan:
Owner:
Approval:
Verification:
Residual risk:
Date:
```

Example:

```text id="el0kdj"
Task: Admin authorization policy release
Release: 2026.01.15-auth-policy
Environment: Production
Risk level: High
Rollback scope: Authorization policy service
Reversibility: Partially reversible
Rollback method: Redeploy previous policy version
Data risk: None
Security risk: Old policy may reintroduce weaker authorization behavior
Recovery plan: Prefer forward fix if rollback would reopen vulnerability
Owner: Platform Security Team
Approval: Security approval required
Verification:
- Admin route tests
- Authorization denial metrics
Residual risk:
- Production smoke test pending
Date:
- 2026-01-01
```

---

# 28. Rollback Metrics

Organizations SHOULD track:

- rollback frequency
- rollback success rate
- rollback duration
- mean time to rollback
- failed rollback count
- rollback-related incidents
- changes without rollback plan
- high-risk changes with rollback plan
- irreversible changes without approval
- database migrations with recovery plan
- configuration rollback failures
- feature flag rollback usage
- post-rollback verification completion
- AI unsupported rollback claim rate

---

# 29. Audit Criteria

An auditor SHOULD be able to confirm:

- rollback scope was documented
- reversibility was classified
- rollback triggers were defined
- rollback method was documented
- data and migration risk was reviewed
- configuration rollback was reviewed
- secret rollback risk was reviewed
- recovery plan existed where rollback was unsafe
- rollback owner was identified
- approval was recorded where required
- observability signals were identified
- post-rollback verification was defined
- residual risk was disclosed
- AI agent did not overclaim rollback safety

---

# 30. Relationship to Other EAIES Documents

This document builds on:

```text id="qfl0zq"
Volume-V-Operations/README.md
Volume-V-Operations/01-Deployment-Safety.md
Volume-V-Operations/02-Observability.md
```

It depends on engineering and verification standards from:

```text id="or8kck"
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
Volume-III-Engineering/02-Code-Modification-Policy.md
Volume-III-Engineering/03-Testing-Standard.md
```

It depends on security and secret controls from:

```text id="b869mu"
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-IV-Security-Risk-Compliance/03-Secret-Management.md
Volume-IV-Security-Risk-Compliance/04-Compliance-Mapping.md
```

It is followed by:

```text id="fr687x"
Volume-V-Operations/04-Incident-Response.md
```

It supports templates and checklists in:

```text id="l6yt5u"
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
Appendix/Audit-Guide.md
```

---

# 31. Summary

Rollback planning ensures that teams can restore safe operation when changes fail.

The essential rules are:

```text id="5s3w7u"
Plan rollback before deployment.
Classify reversibility.
Define rollback triggers.
Document rollback steps.
Review data and migration risk.
Review configuration and secret risk.
Use recovery when rollback is unsafe.
Verify after rollback.
Disclose residual risk.
Avoid unsupported rollback claims.
```

AI Coding Agents and engineers must treat rollback as a required operational safety control for high-risk and critical-risk changes.

A rollback plan is only useful when it is specific, owned, executable, observable, and verifiable.

---

# 32. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 33. Next Document

Continue with:

```text id="pw7nsf"
Volume-V-Operations/04-Incident-Response.md
```

This next document defines the enterprise standard for incident classification, response roles, triage, mitigation, communication, evidence collection, root cause analysis, and post-incident review.
