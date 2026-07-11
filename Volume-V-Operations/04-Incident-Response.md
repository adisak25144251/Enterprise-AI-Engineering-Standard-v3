# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume V — Operations

# Chapter 4 — Incident Response

---

## Document Metadata

| Field             | Value                                                                                                                                                                                                |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-OPS-004                                                                                                                                                                                        |
| Document Name     | Incident Response                                                                                                                                                                                    |
| Version           | 3.0 Draft                                                                                                                                                                                            |
| Status            | Normative                                                                                                                                                                                            |
| Classification    | Enterprise Operations Standard                                                                                                                                                                       |
| Owner             | Engineering Governance Board                                                                                                                                                                         |
| Review Cycle      | Quarterly                                                                                                                                                                                            |
| Applies To        | AI Coding Agents, Software Engineers, DevOps, SRE, Platform Engineers, Security Engineers, Incident Responders, Engineering Managers                                                                 |
| Related Documents | EAIES-OPS-README, EAIES-OPS-001, EAIES-OPS-002, EAIES-OPS-003, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-004, EAIES-ENG-003, EAIES-ENG-004, EAIES-SRC-001, EAIES-SRC-002, EAIES-SRC-003, EAIES-SRC-004 |

---

# 1. Executive Summary

This document defines the enterprise standard for incident response in AI-assisted software engineering and operations.

An incident is an event that disrupts, degrades, compromises, or threatens system reliability, security, data integrity, user experience, compliance, or business operations.

The central rule is:

```text id="sov7ar"
Incidents must be classified, owned, mitigated, communicated, evidenced, reviewed, and followed up systematically.
```

AI Coding Agents may assist with incident investigation, summarization, log review, hypothesis generation, timeline drafting, runbook drafting, and corrective-action planning.

AI Coding Agents MUST NOT independently declare an incident resolved, accept risk, suppress evidence, expose secrets, or make unsupported root-cause claims.

---

# 2. Purpose

The purpose of this document is to define how incidents must be detected, classified, triaged, mitigated, communicated, resolved, reviewed, and documented.

This standard helps prevent:

* delayed incident response
* unclear ownership
* missing severity classification
* weak communication
* incomplete mitigation
* unsafe emergency fixes
* missing evidence
* unsupported root-cause claims
* repeated incidents
* poor post-incident learning
* hidden customer impact
* untracked follow-up actions
* insecure handling of incident data
* AI-generated speculation treated as fact

Incident response turns operational failure into controlled response and organizational learning.

---

# 3. Scope

This document applies to incidents involving:

* service outage
* degraded service
* data corruption
* data loss
* security vulnerability
* secret exposure
* authentication failure
* authorization bypass
* performance degradation
* database failure
* deployment failure
* rollback failure
* external dependency failure
* background job failure
* queue backlog
* CI/CD failure impacting release safety
* infrastructure failure
* monitoring or alerting failure
* compliance-sensitive event
* AI agent unsafe tool execution
* AI-generated production defect
* prompt injection impacting system behavior

This document applies to:

* AI Coding Agents
* Software Engineers
* SRE Teams
* DevOps Engineers
* Platform Engineers
* Security Engineers
* Incident Commanders
* Release Managers
* Engineering Managers
* Product Owners
* Customer Support Teams
* Compliance Teams
* Internal Audit Teams

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword              | Meaning                                                                   |
| -------------------- | ------------------------------------------------------------------------- |
| MUST                 | Mandatory requirement                                                     |
| MUST NOT             | Strict prohibition                                                        |
| SHALL                | Enterprise-level mandatory requirement                                    |
| SHALL NOT            | Enterprise-level prohibition                                              |
| SHOULD               | Strong recommendation                                                     |
| SHOULD NOT           | Strong recommendation against                                             |
| MAY                  | Optional practice                                                         |
| INCIDENT             | Event that disrupts, degrades, compromises, or threatens system operation |
| SEVERITY             | Classification of incident impact and urgency                             |
| MITIGATION           | Action to reduce immediate impact                                         |
| RESOLUTION           | State where incident impact has stopped or returned to acceptable level   |
| ROOT CAUSE           | Underlying cause or contributing causes of the incident                   |
| TIMELINE             | Chronological record of incident events                                   |
| POST-INCIDENT REVIEW | Structured review after incident resolution                               |
| CORRECTIVE ACTION    | Follow-up work to prevent recurrence or reduce impact                     |

AI Coding Agents MUST distinguish between facts, evidence, hypotheses, assumptions, and unverified claims.

---

# 5. Definitions

## 5.1 Incident

An incident is an unplanned event that negatively affects or threatens:

* availability
* reliability
* security
* data integrity
* performance
* user experience
* compliance
* operational safety
* business continuity

Examples:

```text id="ow3h7d"
Production API unavailable
Payment flow failing
Authentication outage
Authorization bypass
Database migration failure
Secret exposed in logs
Background job backlog
Public API latency spike
Deployment caused high error rate
AI agent executed unsafe action
```

---

## 5.2 Incident Severity

Incident severity defines impact and urgency.

Severity helps determine:

* response priority
* escalation level
* communication cadence
* required approvals
* review depth
* evidence requirements

---

## 5.3 Mitigation

Mitigation reduces immediate impact.

Examples:

* rollback deployment
* disable feature flag
* scale service
* block malicious traffic
* rotate exposed secret
* pause queue consumer
* restore previous configuration
* apply emergency patch
* reroute traffic
* isolate affected system

Mitigation is not always final resolution.

---

## 5.4 Resolution

Resolution means the incident impact has stopped or returned to acceptable operating level.

Resolution MUST be supported by evidence such as:

* health checks
* metrics
* logs
* smoke tests
* security validation
* user flow verification
* customer impact confirmation

---

## 5.5 Root Cause

Root cause is the underlying reason or contributing reasons that allowed the incident to occur.

Root cause analysis MUST be evidence-based.

AI-generated hypotheses MUST NOT be treated as root cause without verification.

---

## 5.6 Post-Incident Review

Post-incident review is a structured review after incident resolution.

It identifies:

* what happened
* why it happened
* what worked
* what failed
* what impact occurred
* what should change
* who owns follow-up actions

---

# 6. Core Incident Response Rule

AI Coding Agents and engineering teams MUST follow this rule:

```text id="euskea"
During incidents, prioritize safety, evidence, mitigation, communication, and recovery over speculation or blame.
```

Incident response requires:

* severity classification
* incident ownership
* impact assessment
* mitigation plan
* communication
* evidence collection
* verification
* post-incident review
* corrective actions

---

# 7. Incident Response Principles

## 7.1 Safety First

The first priority is to reduce harm to users, systems, data, security, and operations.

---

## 7.2 Clear Ownership

Every incident SHOULD have an identified owner or incident commander.

Unowned incidents lead to delayed response and fragmented decisions.

---

## 7.3 Evidence Over Speculation

Incident decisions should be based on:

* logs
* metrics
* traces
* alerts
* deployment records
* configuration history
* audit events
* user reports
* test results
* system state

Hypotheses are useful but must be labeled as hypotheses.

---

## 7.4 Mitigate Before Perfect Diagnosis

During active incidents, mitigation may be more urgent than full root-cause analysis.

Root cause can be completed after impact is reduced.

---

## 7.5 Communicate Clearly

Incident communication should be timely, factual, concise, and updated as the situation changes.

Avoid overconfidence and unsupported claims.

---

## 7.6 Preserve Evidence

Incident evidence should be preserved for investigation, compliance, audit, and learning.

Do not delete logs, overwrite evidence, or hide failures.

---

## 7.7 Learn Without Blame

Post-incident review should focus on systems, controls, processes, and prevention.

Avoid personal blame.

---

## 7.8 AI Assistance Must Be Controlled

AI Coding Agents may support incident response but must not:

* expose secrets
* fabricate timelines
* overstate root cause
* declare incident resolved without evidence
* execute destructive action without authorization
* accept risk on behalf of humans

---

# 8. Incident Response Workflow

The standard incident response workflow contains ten steps.

```text id="89xs7i"
Step 1  — Detect Incident
Step 2  — Classify Severity
Step 3  — Assign Incident Roles
Step 4  — Assess Impact
Step 5  — Stabilize and Mitigate
Step 6  — Communicate Status
Step 7  — Collect and Preserve Evidence
Step 8  — Verify Resolution
Step 9  — Conduct Post-Incident Review
Step 10 — Track Corrective Actions
```

Workflow diagram:

```text id="8xcxlh"
Detection
    ↓
Severity Classification
    ↓
Role Assignment
    ↓
Impact Assessment
    ↓
Stabilization / Mitigation
    ↓
Communication
    ↓
Evidence Collection
    ↓
Resolution Verification
    ↓
Post-Incident Review
    ↓
Corrective Actions
```

---

# 9. Step 1 — Detect Incident

## 9.1 Objective

Identify that an abnormal or harmful condition exists.

---

## 9.2 Detection Sources

Incidents may be detected by:

* alerts
* dashboards
* logs
* metrics
* traces
* health checks
* synthetic checks
* customer reports
* support tickets
* security scans
* dependency advisories
* deployment failures
* error budgets
* external provider notifications
* AI agent analysis
* compliance reports

---

## 9.3 Detection Template

```text id="oi67o8"
Incident Detection

Detected by:
Detection time:
Signal:
System affected:
Initial symptom:
Initial severity estimate:
Evidence:
Reporter:
```

---

# 10. Step 2 — Classify Severity

## 10.1 Objective

Classify incident severity to determine response level.

---

## 10.2 Severity Model

| Severity | Description                                                  | Example                                          |
| -------- | ------------------------------------------------------------ | ------------------------------------------------ |
| SEV1     | Critical business, security, data, or production-wide impact | Major outage, active data breach, auth bypass    |
| SEV2     | Significant user or system impact                            | Core service degraded, major feature unavailable |
| SEV3     | Limited impact or degraded non-critical function             | Partial feature failure, limited tenant impact   |
| SEV4     | Low-risk operational issue requiring follow-up               | Minor bug, internal tooling issue                |
| INFO     | Informational event or near miss                             | Alert investigated, no active impact             |

---

## 10.3 Severity Factors

Severity should consider:

* number of users affected
* criticality of affected workflow
* duration
* data impact
* security impact
* compliance impact
* financial impact
* operational impact
* customer visibility
* availability of workaround
* likelihood of escalation

---

## 10.4 Severity Classification Template

```text id="pl18f8"
Severity Classification

Severity:
Rationale:
User impact:
Data impact:
Security impact:
Operational impact:
Compliance impact:
Workaround:
Escalation required:
```

---

# 11. Step 3 — Assign Incident Roles

## 11.1 Objective

Ensure response ownership is clear.

---

## 11.2 Recommended Roles

| Role                    | Responsibility                                                    |
| ----------------------- | ----------------------------------------------------------------- |
| Incident Commander      | Coordinates response and decisions                                |
| Technical Lead          | Leads technical investigation and mitigation                      |
| Communications Lead     | Manages internal and external updates                             |
| Scribe                  | Records timeline, decisions, and evidence                         |
| Operations Lead         | Executes deployment, rollback, infrastructure, or runtime actions |
| Security Lead           | Leads security-sensitive incident handling                        |
| Product / Business Lead | Assesses customer and business impact                             |
| Support Lead            | Coordinates customer support and ticket impact                    |

Small incidents may combine roles.

High-risk incidents SHOULD identify explicit owners.

---

## 11.3 Incident Role Template

```text id="o2ywfw"
Incident Roles

Incident Commander:
Technical Lead:
Operations Lead:
Security Lead:
Communications Lead:
Scribe:
Product / Business Lead:
Support Lead:
Escalation path:
```

---

# 12. Step 4 — Assess Impact

## 12.1 Objective

Understand who and what is affected.

---

## 12.2 Impact Assessment Questions

```text id="5bfgk2"
Which users are affected?
Which systems are affected?
Which regions or tenants are affected?
Which workflows are broken?
Is data corrupted, lost, or exposed?
Is security weakened?
Is compliance impacted?
Is revenue impacted?
Is there a workaround?
Is impact increasing or stable?
```

---

## 12.3 Impact Assessment Template

```text id="e60z3m"
Impact Assessment

Affected services:
Affected users:
Affected tenants:
Affected workflows:
Start time:
Current status:
Data impact:
Security impact:
Business impact:
Workaround:
Impact confidence:
```

---

# 13. Step 5 — Stabilize and Mitigate

## 13.1 Objective

Reduce immediate impact and prevent further harm.

---

## 13.2 Mitigation Options

Possible mitigations include:

* rollback deployment
* disable feature flag
* restore configuration
* rotate exposed secret
* block suspicious traffic
* scale service
* pause background job
* drain queue
* reroute traffic
* isolate tenant
* disable integration
* apply emergency patch
* restore from backup
* activate maintenance mode
* notify affected users

---

## 13.3 Mitigation Decision Questions

```text id="a4xydi"
What action reduces impact fastest?
What action is safest?
What are the risks of mitigation?
Can rollback worsen the problem?
Is a forward fix safer?
Is approval required?
What evidence will confirm mitigation worked?
```

---

## 13.4 Mitigation Template

```text id="y0d41v"
Mitigation Plan

Mitigation:
Reason:
Owner:
Approval required:
Risk:
Expected result:
Verification:
Rollback or recovery:
Status:
```

---

# 14. Step 6 — Communicate Status

## 14.1 Objective

Keep stakeholders informed with accurate, timely, and evidence-based updates.

---

## 14.2 Communication Principles

Incident communication SHOULD be:

* factual
* time-stamped
* concise
* impact-focused
* updated regularly
* clear about uncertainty
* clear about next action
* free of secrets and sensitive data
* aligned with legal and compliance requirements where relevant

---

## 14.3 Communication Audiences

Possible audiences include:

* incident response team
* engineering leadership
* customer support
* security team
* compliance team
* affected internal teams
* customers
* vendors
* regulators where required by authorized personnel

---

## 14.4 Incident Update Template

```text id="ip3qae"
Incident Update

Time:
Severity:
Current status:
Impact:
What changed:
Mitigation underway:
Next update:
Owner:
Unknowns:
```

---

## 14.5 Communication Rule

AI Coding Agents MAY draft communication, but human owners must approve external, legal, regulatory, or customer-facing incident statements.

---

# 15. Step 7 — Collect and Preserve Evidence

## 15.1 Objective

Preserve information needed for investigation, audit, compliance, and learning.

---

## 15.2 Evidence Sources

Evidence may include:

* logs
* metrics
* traces
* alerts
* dashboards
* deployment records
* configuration changes
* feature flag changes
* secret rotation records
* code diffs
* pull requests
* CI/CD logs
* database migration logs
* screenshots where safe
* support tickets
* customer reports
* timeline notes
* communication records
* incident channel transcript
* command output
* audit logs

---

## 15.3 Evidence Safety

Evidence MUST NOT unnecessarily expose:

* secrets
* private keys
* tokens
* passwords
* authorization headers
* personal data beyond policy
* confidential customer data
* exploit details beyond need-to-know

Sensitive evidence should be access-controlled.

---

## 15.4 Evidence Collection Template

```text id="wv42dr"
Incident Evidence Register

Evidence item:
Source:
Time range:
Owner:
Location:
Sensitive data reviewed:
Preserved: Yes / No
Limitations:
```

---

# 16. Step 8 — Verify Resolution

## 16.1 Objective

Confirm incident impact has ended or returned to acceptable level.

---

## 16.2 Resolution Verification Checks

Resolution verification may include:

```text id="db02r5"
[ ] Health checks passing.
[ ] Error rate returned to normal.
[ ] Latency returned to normal.
[ ] Traffic restored.
[ ] Failed jobs recovered.
[ ] Queue depth stable.
[ ] Database state verified.
[ ] Security control verified.
[ ] Secret rotated and old value revoked.
[ ] Customer workflow verified.
[ ] Support ticket volume normalized.
[ ] No new related alerts.
```

---

## 16.3 Resolution Template

```text id="btlvd6"
Resolution Verification

Resolution time:
Mitigation applied:
Verification checks:
Metrics reviewed:
Logs reviewed:
Remaining impact:
Known gaps:
Owner:
Confidence:
```

---

## 16.4 Resolution Rule

The agent MUST NOT claim an incident is resolved unless evidence supports that the impact has stopped or returned to acceptable operating level.

---

# 17. Step 9 — Conduct Post-Incident Review

## 17.1 Objective

Understand what happened, why it happened, and how to reduce recurrence.

---

## 17.2 Post-Incident Review Questions

```text id="ne3qa4"
What happened?
When was it detected?
How was it detected?
What was the impact?
What mitigated the incident?
What evidence supports the timeline?
What failed technically?
What failed operationally?
What controls worked?
What controls were missing?
What should be improved?
```

---

## 17.3 Post-Incident Review Template

```text id="0cqu3p"
Post-Incident Review

Incident ID:
Title:
Severity:
Start time:
Detection time:
Mitigation time:
Resolution time:
Duration:
Impact:
Root cause:
Contributing factors:
What went well:
What went poorly:
Evidence:
Corrective actions:
Owners:
Due dates:
```

---

# 18. Step 10 — Track Corrective Actions

## 18.1 Objective

Ensure lessons become concrete improvements.

---

## 18.2 Corrective Action Types

Corrective actions may include:

* bug fix
* test addition
* alert improvement
* dashboard improvement
* runbook update
* deployment gate improvement
* rollback plan improvement
* secret rotation control
* access control hardening
* dependency update
* infrastructure change
* training
* policy update
* architecture change
* automation improvement

---

## 18.3 Corrective Action Template

```text id="sgpgp1"
Corrective Action

Action:
Reason:
Owner:
Priority:
Risk reduced:
Due date:
Verification:
Status:
```

---

# 19. Incident Types and Required Controls

## 19.1 Availability Incident

Examples:

* service outage
* health check failure
* dependency outage

Required controls:

* severity classification
* impact assessment
* mitigation
* observability review
* resolution verification
* post-incident review for SEV1/SEV2

---

## 19.2 Performance Incident

Examples:

* latency spike
* throughput drop
* CPU saturation
* database slow queries

Required controls:

* baseline comparison
* performance metrics
* affected workflow analysis
* mitigation
* post-incident performance review

---

## 19.3 Security Incident

Examples:

* secret exposure
* auth bypass
* suspicious access
* vulnerability exploited

Required controls:

* security lead involvement
* evidence preservation
* containment
* secret rotation where relevant
* access log review
* compliance/legal escalation where required
* post-incident security review

---

## 19.4 Data Incident

Examples:

* data corruption
* data loss
* incorrect data exposure
* failed migration

Required controls:

* data owner involvement
* affected records assessment
* backup/recovery review
* data repair plan
* audit evidence
* compliance escalation where required

---

## 19.5 Deployment Incident

Examples:

* release caused high error rate
* migration failed
* feature flag rollout failed

Required controls:

* deployment evidence review
* rollback or recovery
* post-deployment verification
* release process improvement

---

## 19.6 AI-Specific Incident

Examples:

* AI agent executed unsafe tool action
* prompt injection influenced privileged workflow
* AI-generated code caused production failure
* model output leaked sensitive data
* AI system exposed secrets in logs

Required controls:

* AI action trace review
* prompt/input review
* tool permission review
* secret exposure review
* mitigation
* corrective controls
* human approval review

---

# 20. Incident Severity Controls

## 20.1 SEV1

Examples:

* major production outage
* active data breach
* authorization bypass affecting sensitive data
* destructive data corruption
* production-wide payment failure

Minimum controls:

* incident commander assigned
* immediate escalation
* real-time coordination
* frequent updates
* mitigation priority
* evidence preservation
* executive/security notification where required
* post-incident review
* corrective action tracking

---

## 20.2 SEV2

Examples:

* significant user impact
* degraded core workflow
* high error rate in important service
* partial regional outage

Minimum controls:

* owner assigned
* impact assessment
* mitigation plan
* communication updates
* verification of resolution
* post-incident review recommended

---

## 20.3 SEV3

Examples:

* limited customer impact
* non-critical feature degraded
* workaround available

Minimum controls:

* owner assigned
* impact documented
* mitigation or fix tracked
* resolution verified

---

## 20.4 SEV4

Examples:

* low-risk operational issue
* minor internal tool impact
* alert investigation with limited impact

Minimum controls:

* issue tracked
* owner assigned
* follow-up if recurring

---

# 21. Incident Communication Cadence

Suggested communication cadence depends on severity.

| Severity | Internal Update Cadence          | External Update                                |
| -------- | -------------------------------- | ---------------------------------------------- |
| SEV1     | Every 15–30 minutes or as agreed | Approved customer/status update where required |
| SEV2     | Every 30–60 minutes or as agreed | As required by impact                          |
| SEV3     | Periodic update until resolved   | Usually not required unless customer-facing    |
| SEV4     | As needed                        | Usually not required                           |

Communication cadence may be adjusted by incident commander.

---

# 22. Incident Timeline Standard

## 22.1 Timeline Requirements

Incident timelines SHOULD include:

* detection time
* alert time
* acknowledgement time
* escalation time
* mitigation start
* mitigation completion
* rollback time
* recovery time
* resolution time
* communication updates
* major decisions
* evidence references

---

## 22.2 Timeline Template

```text id="uab0tz"
Incident Timeline

Time:
Event:
Evidence:
Owner:
Impact:
Decision:
```

---

## 22.3 Timeline Example

```text id="eh08kf"
09:05 — Alert fired for API error rate > 10%.
09:08 — On-call acknowledged alert.
09:12 — Incident classified as SEV2.
09:18 — Recent deployment identified as likely contributor.
09:24 — Feature flag disabled.
09:31 — Error rate returned to baseline.
09:45 — Smoke tests passed.
```

---

# 23. AI Agent Incident Response Rules

AI Coding Agents MUST follow these rules.

```text id="s72i4a"
[ ] Do not claim root cause without evidence.
[ ] Do not claim incident is resolved without verification evidence.
[ ] Do not expose secrets from logs, traces, tickets, or screenshots.
[ ] Do not delete or overwrite incident evidence.
[ ] Do not execute destructive mitigation without explicit authorization.
[ ] Do not accept risk on behalf of humans.
[ ] Do not draft external incident statements as final without human approval.
[ ] Do not hide uncertainty.
[ ] Do not confuse hypothesis with fact.
[ ] Do not recommend unsafe rollback or exposed secret reuse.
```

AI Coding Agents SHOULD:

```text id="9ck4dm"
[ ] Summarize evidence.
[ ] Identify likely affected systems.
[ ] Draft incident timeline.
[ ] Identify recent changes.
[ ] Suggest safe mitigations.
[ ] Draft post-incident review.
[ ] Extract corrective actions.
[ ] Label uncertainty clearly.
[ ] Redact sensitive data.
```

---

# 24. Incident Response Checklist

During incident response, confirm:

```text id="4vxor9"
[ ] Incident detected and recorded.
[ ] Severity classified.
[ ] Incident owner assigned.
[ ] Impact assessed.
[ ] Mitigation identified.
[ ] Communication started where required.
[ ] Evidence preserved.
[ ] Security/privacy risk reviewed.
[ ] Rollback or recovery considered.
[ ] Resolution verified with evidence.
[ ] Timeline recorded.
[ ] Post-incident review scheduled where required.
[ ] Corrective actions assigned.
```

---

# 25. Incident Response Anti-Patterns

## 25.1 No Owner

Bad:

```text id="bkqrm9"
Several people investigate but nobody coordinates decisions.
```

Good:

```text id="0u4inm"
Assign incident commander or owner immediately for meaningful incidents.
```

---

## 25.2 Speculation as Root Cause

Bad:

```text id="d0ht33"
The database caused it.
```

Good:

```text id="272mmi"
Hypothesis: database lock contention contributed. Evidence needed from slow query logs and lock metrics.
```

---

## 25.3 Resolution Without Verification

Bad:

```text id="c4gufg"
We deployed a fix, so incident is resolved.
```

Good:

```text id="5sbvye"
Fix deployed; error rate returned to baseline and smoke tests passed.
```

---

## 25.4 Evidence Loss

Bad:

```text id="r4wxcb"
Delete failed logs after mitigation.
```

Good:

```text id="3y2wo5"
Preserve relevant logs, metrics, traces, and command outputs for review.
```

---

## 25.5 Secret Exposure in Incident Report

Bad:

```text id="x23b0a"
Paste exposed API key into incident report.
```

Good:

```text id="336haw"
Refer to secret reference and redact the value.
```

---

## 25.6 No Corrective Actions

Bad:

```text id="peomrv"
Incident resolved; no follow-up.
```

Good:

```text id="j3go1o"
Create corrective actions for missing alert, missing test, and deployment gate gap.
```

---

# 26. Examples

## 26.1 Example — Deployment-Caused API Error Spike

Incident:

```text id="06fl4q"
API error rate increased after deployment.
```

Response:

```text id="xk3gpm"
1. Classify severity.
2. Assign incident owner.
3. Identify recent deployment.
4. Review error metrics and logs.
5. Rollback or disable feature flag.
6. Verify error rate returns to baseline.
7. Record timeline.
8. Create corrective action for missing regression test.
```

---

## 26.2 Example — Secret Exposure Incident

Incident:

```text id="cpen7l"
Production API key appears in CI logs.
```

Response:

```text id="j1sn36"
1. Do not repeat the secret.
2. Restrict access to logs if needed.
3. Notify security owner.
4. Rotate or revoke exposed key.
5. Review CI script that printed value.
6. Verify new secret works.
7. Review access logs.
8. Add prevention control.
9. Record incident evidence.
```

---

## 26.3 Example — Database Migration Failure

Incident:

```text id="ajck0y"
Production migration failed halfway.
```

Response:

```text id="famp1t"
1. Pause dependent deployment.
2. Assess database state.
3. Determine whether rollback or recovery is safe.
4. Review backup and migration logs.
5. Apply corrective migration if approved.
6. Verify data integrity.
7. Monitor application errors.
8. Conduct post-incident review.
```

---

## 26.4 Example — AI Tool Execution Incident

Incident:

```text id="l2bd5y"
AI agent executed an unintended file modification command.
```

Response:

```text id="0l3fwh"
1. Stop further automated execution.
2. Preserve command log and file diff.
3. Identify affected files.
4. Restore from version control where safe.
5. Review tool permission boundary.
6. Add approval gate for destructive commands.
7. Document corrective action.
```

---

# 27. Incident Evidence Register

For SEV1, SEV2, security incidents, data incidents, and compliance-sensitive incidents, maintain an Incident Evidence Register.

Template:

```text id="e37y0u"
Incident Evidence Register

Incident ID:
Title:
Severity:
System:
Start time:
Detection time:
Resolution time:
Evidence items:
Logs:
Metrics:
Traces:
Deployment records:
Configuration records:
Security records:
Communication records:
Sensitive data reviewed:
Evidence location:
Owner:
Retention requirement:
```

Example:

```text id="jhmwya"
Incident ID: INC-2026-001
Title: Admin API authorization failure
Severity: SEV2
System: Admin API
Start time: 2026-01-15 09:05
Detection time: 2026-01-15 09:07
Resolution time: 2026-01-15 09:44
Evidence items:
- authorization denial logs
- admin API error metrics
- deployment record
- rollback record
- smoke test result
Sensitive data reviewed:
- No tokens included in incident summary
Owner:
- Platform Security Team
```

---

# 28. Post-Incident Review Report

Use this report for SEV1, SEV2, security incidents, data incidents, and recurring incidents.

```md id="0qpfsl"
# Post-Incident Review

## Incident Summary

## Severity

## Impact

## Timeline

## Detection

## Mitigation

## Resolution Verification

## Root Cause

## Contributing Factors

## What Went Well

## What Went Poorly

## Evidence

## Corrective Actions

## Owners and Due Dates

## Residual Risk

## Approval / Review
```

---

# 29. Incident Metrics

Organizations SHOULD track:

* incident count by severity
* mean time to detect
* mean time to acknowledge
* mean time to mitigate
* mean time to recover
* incident duration
* repeat incident count
* deployment-caused incident rate
* rollback success during incidents
* alert effectiveness
* incidents without owner
* incidents without timeline
* incidents without post-incident review
* corrective action completion rate
* corrective action overdue rate
* security incident count
* secret exposure incident count
* AI-assisted incident contribution rate
* AI-generated unsupported root-cause claim rate

---

# 30. Audit Criteria

An auditor SHOULD be able to confirm:

* incident was recorded
* severity was classified
* incident owner was assigned
* impact was assessed
* mitigation was documented
* communication occurred where required
* evidence was preserved
* sensitive data was protected
* rollback or recovery was considered
* resolution was verified
* timeline was recorded
* post-incident review was completed where required
* corrective actions were assigned and tracked
* AI-generated claims were evidence-based
* residual risk was disclosed

---

# 31. Relationship to Other EAIES Documents

This document builds on:

```text id="tbt9wh"
Volume-V-Operations/README.md
Volume-V-Operations/01-Deployment-Safety.md
Volume-V-Operations/02-Observability.md
Volume-V-Operations/03-Rollback-Plan.md
```

It depends on governance and risk controls from:

```text id="67y561"
Volume-I-Governance/03-Engineering-Gates.md
Volume-I-Governance/04-Risk-Based-Governance.md
```

It depends on verification discipline from:

```text id="rlm0gk"
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
Volume-III-Engineering/03-Testing-Standard.md
```

It depends on security, secrets, and compliance controls from:

```text id="r7zdnr"
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-IV-Security-Risk-Compliance/02-OWASP-Checklist.md
Volume-IV-Security-Risk-Compliance/03-Secret-Management.md
Volume-IV-Security-Risk-Compliance/04-Compliance-Mapping.md
```

It supports templates and audit guides in:

```text id="0skn0e"
Volume-VI-Templates-Checklists-Playbooks/01-Final-Report-Template.md
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
Appendix/Audit-Guide.md
```

---

# 32. Summary

Incident Response ensures that operational failures are handled with structure, ownership, evidence, mitigation, communication, and learning.

The essential rules are:

```text id="1ghvlt"
Detect incidents quickly.
Classify severity.
Assign ownership.
Assess impact.
Mitigate safely.
Communicate factually.
Preserve evidence.
Verify resolution.
Review root cause.
Track corrective actions.
Avoid speculation and unsupported claims.
```

AI Coding Agents and engineers must treat incidents as high-trust operational events.

A resolved incident is not merely “a fix was applied.”

A resolved incident is one where impact has been mitigated and recovery is verified with evidence.

---

# 33. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 34. Volume V Completion Note

This document completes the Operations set:

```text id="8pzw74"
Volume-V-Operations/README.md
Volume-V-Operations/01-Deployment-Safety.md
Volume-V-Operations/02-Observability.md
Volume-V-Operations/03-Rollback-Plan.md
Volume-V-Operations/04-Incident-Response.md
```

After saving this file, continue with:

```text id="wrv5h5"
Volume-VI-Templates-Checklists-Playbooks/README.md
```

Volume VI defines reusable templates, checklists, and playbooks for final reports, code review, production readiness, and architecture decision records.
