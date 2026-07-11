# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume V — Operations

# Chapter 2 — Observability

---

## Document Metadata

| Field             | Value                                                                                                                                                   |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-OPS-002                                                                                                                                           |
| Document Name     | Observability                                                                                                                                           |
| Version           | 3.0 Draft                                                                                                                                               |
| Status            | Normative                                                                                                                                               |
| Classification    | Enterprise Operations Standard                                                                                                                          |
| Owner             | Engineering Governance Board                                                                                                                            |
| Review Cycle      | Quarterly                                                                                                                                               |
| Applies To        | AI Coding Agents, Software Engineers, DevOps, SRE, Platform Engineers, Security Engineers, QA Engineers                                                 |
| Related Documents | EAIES-OPS-README, EAIES-OPS-001, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-004, EAIES-ENG-003, EAIES-ENG-004, EAIES-SRC-001, EAIES-SRC-002, EAIES-SRC-003 |

---

# 1. Executive Summary

This document defines the enterprise standard for observability in AI-assisted software engineering.

Observability is the ability to understand system behavior from external signals such as logs, metrics, traces, health checks, alerts, dashboards, events, and audit records.

The central rule is:

```text id="6zluad"
A production system must be observable enough to detect failure, investigate cause, measure impact, and verify recovery.
```

AI Coding Agents and engineers MUST consider observability when modifying production-relevant systems.

A change is operationally incomplete if failures cannot be detected, diagnosed, or verified after deployment.

---

# 2. Purpose

The purpose of this document is to define how logs, metrics, traces, alerts, dashboards, health checks, and operational signals must be designed and reviewed.

This standard helps prevent:

- invisible failures
- missing production signals
- unactionable alerts
- excessive alert noise
- unsafe logging of secrets
- weak incident evidence
- inability to verify deployment success
- inability to detect performance regression
- inability to diagnose failures
- unsupported claims that monitoring exists

Observability supports deployment safety, rollback, incident response, compliance, performance engineering, and production reliability.

---

# 3. Scope

This document applies to observability for:

- production applications
- staging environments
- APIs
- frontend applications
- backend services
- background jobs
- queues
- databases
- integrations
- CI/CD pipelines
- infrastructure
- security controls
- authentication systems
- authorization systems
- AI-enabled systems
- agentic workflows
- model/tool execution
- incident response
- post-deployment verification

This document applies to:

- AI Coding Agents
- Software Engineers
- DevOps Engineers
- SRE Teams
- Platform Engineers
- Security Engineers
- QA Engineers
- Technical Leads
- Incident Responders
- Engineering Managers

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword        | Meaning                                          |
| -------------- | ------------------------------------------------ |
| MUST           | Mandatory requirement                            |
| MUST NOT       | Strict prohibition                               |
| SHALL          | Enterprise-level mandatory requirement           |
| SHALL NOT      | Enterprise-level prohibition                     |
| SHOULD         | Strong recommendation                            |
| SHOULD NOT     | Strong recommendation against                    |
| MAY            | Optional practice                                |
| LOG            | Event record describing system behavior          |
| METRIC         | Numeric measurement over time                    |
| TRACE          | Distributed request or transaction path          |
| ALERT          | Notification requiring attention                 |
| DASHBOARD      | Visual operational view of system state          |
| HEALTH CHECK   | Signal indicating service ability to operate     |
| CORRELATION ID | Identifier linking related events across systems |

AI Coding Agents MUST distinguish between observed behavior, assumed behavior, unavailable signals, and unverified observability claims.

---

# 5. Definitions

## 5.1 Observability

Observability is the ability to understand system state, behavior, failure, performance, and impact from emitted signals.

Good observability helps answer:

```text id="ryzjkp"
Is the system working?
Who is affected?
What changed?
Where is the failure?
Why did it fail?
How severe is it?
Is recovery complete?
```

---

## 5.2 Log

A log is a structured or semi-structured event record.

Logs are useful for:

- debugging
- incident investigation
- audit trail
- security event review
- deployment verification
- user flow tracing

Logs MUST NOT expose secrets or sensitive data beyond approved policy.

---

## 5.3 Metric

A metric is a numeric measurement collected over time.

Metrics are useful for:

- trend analysis
- alerting
- performance monitoring
- capacity planning
- deployment comparison
- service-level tracking

Examples:

- request count
- error rate
- latency
- CPU usage
- memory usage
- queue depth
- job duration
- cache hit rate

---

## 5.4 Trace

A trace records the path of a request, transaction, or workflow across services.

Traces help identify:

- slow spans
- dependency failures
- service boundaries
- request propagation
- bottlenecks
- distributed failures

---

## 5.5 Alert

An alert is a notification that requires action or awareness.

A good alert is:

- actionable
- relevant
- routed to the right owner
- tied to user or system impact
- supported by runbook or diagnostic path

---

## 5.6 Dashboard

A dashboard is a visual operational view that helps teams monitor system health, deployment impact, performance, security, and incidents.

Dashboards should support decision-making, not merely display data.

---

## 5.7 Health Check

A health check is a signal indicating whether a service, dependency, or subsystem is functioning.

Health checks may be:

- liveness checks
- readiness checks
- dependency checks
- synthetic checks
- business transaction checks

---

# 6. Core Observability Rule

AI Coding Agents and engineers MUST follow this rule:

```text id="bmertx"
Do not deploy changes that cannot be observed when they fail.
Do not log secrets.
Do not create alerts that nobody can act on.
Do not claim monitoring exists without identifying signals.
```

Observability must be designed according to risk and operational importance.

---

# 7. Observability Principles

## 7.1 Observe What Matters

Observability should focus on user impact, system health, security, reliability, and operational correctness.

Avoid collecting meaningless signals that create noise without helping investigation.

---

## 7.2 Signals Must Be Actionable

Logs, metrics, traces, and alerts SHOULD help an operator make a decision.

Useful signals answer:

```text id="n3tvx6"
What happened?
Where did it happen?
When did it happen?
Who or what was affected?
How severe is it?
What should be checked next?
```

---

## 7.3 Protect Sensitive Data

Observability MUST NOT expose secrets, credentials, private keys, tokens, session identifiers, or sensitive personal data beyond policy.

Security-safe observability is mandatory.

---

## 7.4 Correlate Across Systems

Production systems SHOULD use correlation IDs, request IDs, trace IDs, job IDs, or event IDs to link related events.

Correlation improves incident investigation and root cause analysis.

---

## 7.5 Measure Both Success and Failure

A system should emit signals for:

- successful operations
- failed operations
- degraded operations
- retries
- timeouts
- denied access
- validation failures
- dependency failures

Only logging failures may miss important behavior.

Only logging success may hide risk.

---

## 7.6 Observe Deployment Impact

Production-relevant changes SHOULD define post-deployment signals before release.

Teams should know which dashboard, logs, metrics, and alerts indicate success or failure.

---

## 7.7 Avoid Alert Fatigue

Alerts should be tuned to meaningful action.

Too many noisy alerts reduce trust and delay response.

---

## 7.8 Evidence Over Assumption

The agent MUST NOT claim:

```text id="n39oeu"
Monitoring is complete.
Observability is good.
Logs are enough.
Alerts are configured.
No issue in production.
```

unless supported by specific evidence.

---

# 8. Observability Workflow

The standard observability workflow contains ten steps.

```text id="bi056x"
Step 1  — Identify Operationally Important Behavior
Step 2  — Define Required Signals
Step 3  — Review Existing Observability
Step 4  — Design Logs
Step 5  — Design Metrics
Step 6  — Design Traces
Step 7  — Design Alerts
Step 8  — Design Dashboards and Health Checks
Step 9  — Verify Observability
Step 10 — Report Observability Coverage and Gaps
```

Workflow diagram:

```text id="iiiyia"
Operational Behavior
    ↓
Required Signals
    ↓
Existing Observability
    ↓
Logs
    ↓
Metrics
    ↓
Traces
    ↓
Alerts
    ↓
Dashboards / Health Checks
    ↓
Verification
    ↓
Coverage / Gaps Report
```

---

# 9. Step 1 — Identify Operationally Important Behavior

## 9.1 Objective

Identify which behavior must be observable.

---

## 9.2 Operational Importance Questions

The AI Coding Agent SHOULD ask:

```text id="pz9zu4"
Does this affect production users?
Does this affect authentication?
Does this affect authorization?
Does this affect API behavior?
Does this affect data processing?
Does this affect background jobs?
Does this affect external dependencies?
Does this affect latency or throughput?
Does this affect security events?
Does this affect compliance evidence?
Does this affect deployment verification?
```

---

## 9.3 Operational Behavior Template

```text id="dmt5is"
Operational Behavior Review

Task:
Behavior affected:
User impact:
System impact:
Security impact:
Performance impact:
Data impact:
Operational risk level:
Signals required:
```

---

# 10. Step 2 — Define Required Signals

## 10.1 Objective

Define what signals are needed to understand system behavior.

---

## 10.2 Signal Categories

Required signals may include:

- logs
- metrics
- traces
- health checks
- alerts
- dashboard panels
- audit events
- synthetic checks
- security events
- deployment events
- business events

---

## 10.3 Signal Design Questions

```text id="bqocpk"
What should indicate success?
What should indicate failure?
What should indicate degradation?
What should indicate user impact?
What should indicate security impact?
What should indicate performance impact?
What should indicate rollback need?
What should be visible after deployment?
```

---

## 10.4 Required Signal Template

```text id="pktkbi"
Required Signals

Behavior:
Success signal:
Failure signal:
Latency signal:
Error signal:
Security signal:
Business signal:
Deployment verification signal:
Owner:
```

---

# 11. Step 3 — Review Existing Observability

## 11.1 Objective

Inspect existing logs, metrics, traces, alerts, dashboards, and health checks before adding or changing observability.

---

## 11.2 Existing Observability Review

Review:

- logger usage
- metric names
- trace instrumentation
- alert rules
- dashboard panels
- health endpoints
- runbooks
- incident history
- deployment verification process
- security logging
- audit logging

---

## 11.3 Existing Observability Template

```text id="60lkvz"
Existing Observability Review

Logs found:
Metrics found:
Traces found:
Alerts found:
Dashboards found:
Health checks found:
Runbooks found:
Coverage gaps:
Risk:
```

---

# 12. Step 4 — Design Logs

## 12.1 Objective

Design logs that support investigation without exposing sensitive data.

---

## 12.2 Log Requirements

Logs SHOULD include:

- timestamp
- event name
- service name
- environment
- severity level
- request ID or correlation ID
- user or subject reference where safe
- operation
- result
- error category
- duration where relevant
- safe contextual fields

---

## 12.3 Log Levels

| Level    | Use                                      |
| -------- | ---------------------------------------- |
| DEBUG    | Local or detailed diagnostic information |
| INFO     | Normal important lifecycle events        |
| WARN     | Unexpected but recoverable condition     |
| ERROR    | Failure requiring investigation          |
| CRITICAL | Severe failure requiring urgent response |

Production debug logging SHOULD be limited and controlled.

---

## 12.4 Logs Must Not Include

Logs MUST NOT include:

- passwords
- API keys
- private keys
- access tokens
- refresh tokens
- session IDs
- authorization headers
- payment secrets
- full personal data where policy prohibits
- raw sensitive request bodies
- credential-bearing URLs

---

## 12.5 Structured Log Example

```text id="4dflmq"
event=authorization_denied
service=admin-api
environment=production
request_id=req_123
user_id=user_456
resource=admin_report
reason=missing_permission
severity=warn
```

---

## 12.6 Log Design Template

```text id="uqj7gv"
Log Design

Event:
Level:
Fields:
Correlation ID:
Sensitive data reviewed:
Redaction required:
Owner:
```

---

# 13. Step 5 — Design Metrics

## 13.1 Objective

Design metrics that measure system health, performance, reliability, and business-critical behavior.

---

## 13.2 Metric Categories

Metrics SHOULD include relevant:

- request count
- error rate
- latency
- throughput
- saturation
- queue depth
- retry count
- timeout count
- job duration
- cache hit rate
- dependency latency
- database query time
- security denial count
- deployment success/failure count

---

## 13.3 Metric Naming

Metrics SHOULD use consistent naming.

Example:

```text id="70t56z"
service_request_total
service_request_duration_seconds
service_error_total
background_job_duration_seconds
authorization_denied_total
queue_depth
external_dependency_latency_seconds
```

---

## 13.4 Metric Labels

Metric labels SHOULD be bounded and safe.

Good labels:

```text id="krxxa3"
service
environment
route_template
status_code
operation
dependency
result
```

Bad labels:

```text id="wmqa5k"
raw_user_id
email
full_url_with_token
unbounded_error_message
request_body
```

---

## 13.5 Metric Design Template

```text id="1gdtk3"
Metric Design

Metric name:
Type:
Purpose:
Labels:
Cardinality risk:
Sensitive data reviewed:
Dashboard:
Alert:
Owner:
```

---

# 14. Step 6 — Design Traces

## 14.1 Objective

Use traces to understand cross-service requests, dependency latency, and distributed workflows.

---

## 14.2 Trace Requirements

Traces SHOULD capture:

- request entry point
- service boundaries
- database calls
- external service calls
- queue publish and consume
- background job execution
- errors
- retries
- timeouts
- important spans

---

## 14.3 Trace Safety

Traces MUST NOT include secrets or sensitive payloads.

Trace attributes should be bounded and safe.

---

## 14.4 Trace Design Template

```text id="25b7rk"
Trace Design

Workflow:
Entry point:
Spans:
Attributes:
Correlation:
Sensitive data reviewed:
Sampling:
Owner:
```

---

# 15. Step 7 — Design Alerts

## 15.1 Objective

Design alerts that help teams respond to meaningful problems.

---

## 15.2 Alert Requirements

Alerts SHOULD be:

- actionable
- routed to the right team
- tied to impact
- supported by dashboard or logs
- supported by runbook where needed
- tuned to reduce noise
- categorized by severity

---

## 15.3 Alert Severity

| Severity | Meaning                                                              |
| -------- | -------------------------------------------------------------------- |
| SEV1     | Critical service outage, major security incident, severe data impact |
| SEV2     | Significant user impact or degraded core function                    |
| SEV3     | Limited user impact, degraded non-critical function                  |
| SEV4     | Low-risk issue requiring follow-up                                   |
| INFO     | Informational event, not requiring immediate response                |

---

## 15.4 Alert Design Questions

```text id="b96ozp"
What condition triggers the alert?
What user or system impact does it represent?
Who receives the alert?
What should the responder do first?
What dashboard supports the alert?
What runbook supports the alert?
What is the threshold?
What is the expected noise level?
```

---

## 15.5 Alert Design Template

```text id="d6xoz7"
Alert Design

Alert name:
Condition:
Severity:
Threshold:
Duration:
Owner:
Routing:
Dashboard:
Runbook:
Expected action:
Noise risk:
```

---

# 16. Step 8 — Design Dashboards and Health Checks

## 16.1 Objective

Provide operational views and health signals that support monitoring and response.

---

## 16.2 Dashboard Requirements

Dashboards SHOULD show:

- service health
- request volume
- error rate
- latency
- dependency health
- resource usage
- queue status
- job failures
- deployment markers
- security events where relevant
- business-critical signals

---

## 16.3 Dashboard Design Template

```text id="rakpy0"
Dashboard Design

Dashboard name:
Audience:
Purpose:
Panels:
Success indicators:
Failure indicators:
Deployment markers:
Owner:
Review frequency:
```

---

## 16.4 Health Check Requirements

Health checks SHOULD distinguish:

- liveness
- readiness
- dependency availability
- degraded state
- startup completion
- migration readiness

A shallow health check that only returns `200 OK` may be insufficient for production readiness.

---

## 16.5 Health Check Template

```text id="lkg5lr"
Health Check Design

Endpoint or check:
Type:
Dependencies checked:
Failure behavior:
Used by:
Alerting:
Limitations:
Owner:
```

---

# 17. Step 9 — Verify Observability

## 17.1 Objective

Confirm that observability signals exist and work as intended.

---

## 17.2 Verification Methods

Verification may include:

- inspect logging code
- run local scenario and observe logs
- run tests that assert metrics emitted
- check dashboard exists
- check alert rule exists
- validate trace propagation
- run staging smoke test
- review production monitoring
- trigger controlled test event
- inspect CI/CD deployment marker

---

## 17.3 Observability Verification Template

```text id="auqmc1"
Observability Verification

Signal:
Verification method:
Environment:
Result:
Evidence:
Limitations:
Not verified:
Follow-up:
```

---

# 18. Step 10 — Report Observability Coverage and Gaps

## 18.1 Objective

Report what is observable, what is not observable, and what remains risky.

---

## 18.2 Standard Observability Report

```md id="51m6vs"
## Observability Review

Operational behavior:
Logs:
Metrics:
Traces:
Alerts:
Dashboard:
Health checks:
Post-deployment verification:
Security/privacy review:
Not verified:
Residual risk:
Recommended follow-up:
```

---

## 18.3 Reporting Rule

The final report MUST NOT claim complete monitoring unless the scope and evidence are specific.

Good:

```text id="vcy5eq"
Added structured logs for authorization denial and verified the logger call in unit tests. Metrics and dashboard updates were not implemented.
```

Bad:

```text id="d3j0jd"
Monitoring is complete.
```

---

# 19. Observability Requirements by Change Type

## 19.1 API Changes

API changes SHOULD consider:

- request count
- error rate
- latency
- response status distribution
- validation failures
- authorization failures
- dependency latency
- payload size where relevant

---

## 19.2 Authentication and Authorization Changes

Security-sensitive changes SHOULD consider:

- login success/failure
- token validation failure
- authorization denied
- privilege escalation attempt
- admin action
- suspicious access pattern
- audit logging
- safe correlation identifiers

---

## 19.3 Database and Migration Changes

Database changes SHOULD consider:

- migration start and finish
- migration failure
- query duration
- lock wait
- connection pool saturation
- slow query count
- row count affected
- replication lag where relevant

---

## 19.4 Background Job Changes

Background jobs SHOULD consider:

- job start
- job completion
- job failure
- job duration
- retry count
- dead letter count
- queue depth
- processing lag
- idempotency conflict

---

## 19.5 External Dependency Changes

External integrations SHOULD consider:

- dependency latency
- dependency error rate
- timeout count
- retry count
- circuit breaker state
- fallback usage
- provider rate limit events

---

## 19.6 AI System Changes

AI-enabled systems SHOULD consider:

- model request count
- model latency
- tool call count
- tool call failure rate
- rejected tool actions
- prompt injection detection where available
- redaction events
- policy violations
- human approval events
- cost-related metrics where relevant

---

# 20. Logging Policy

## 20.1 Core Rule

Logs must be useful, structured where practical, and safe.

---

## 20.2 Required Logging Areas

Systems SHOULD log:

- startup and shutdown
- configuration validation failure
- authentication failure
- authorization denial
- privileged actions
- external dependency failure
- job failure
- migration failure
- deployment events
- security-relevant events
- incident-relevant events

---

## 20.3 Logging Anti-Patterns

Bad:

```text id="lcyxac"
logger.error(error)
```

with no context.

Better:

```text id="pjolgr"
logger.error("Payment provider request failed", {
  requestId,
  provider: "payment",
  operation: "create_charge",
  reason: "timeout"
})
```

Bad:

```text id="tjefpd"
logger.info("Authorization header", req.headers.authorization)
```

Better:

```text id="ac2tva"
logger.warn("Authorization failed", {
  requestId,
  reason: "invalid_token"
})
```

---

# 21. Metrics Policy

## 21.1 Core Rule

Metrics must support operational decisions.

---

## 21.2 Required Metric Review

Before adding a metric, define:

```text id="tfzn4f"
What decision does this metric support?
Who owns it?
What is normal?
What is abnormal?
Should it alert?
Should it appear on a dashboard?
Does it contain high-cardinality or sensitive labels?
```

---

## 21.3 Metric Anti-Patterns

Avoid:

- unbounded labels
- user identifiers as labels
- raw error messages as labels
- metrics nobody reviews
- duplicate metrics with inconsistent names
- misleading metric names
- counters used as gauges
- gauges used as counters

---

# 22. Alerting Policy

## 22.1 Core Rule

Alerts must be actionable.

An alert should indicate a condition that requires awareness, investigation, or action.

---

## 22.2 Alert Quality Requirements

Good alerts include:

- condition
- severity
- owner
- routing
- threshold
- expected response
- supporting dashboard
- runbook link where applicable

---

## 22.3 Alert Anti-Patterns

Bad:

```text id="apsjl9"
Alert on every single error.
```

Better:

```text id="cd5fi5"
Alert when error rate exceeds threshold for a meaningful duration.
```

Bad:

```text id="26pj9q"
Alert sent to nobody.
```

Better:

```text id="lv24m8"
Alert routed to responsible on-call team with runbook.
```

---

# 23. Dashboard Policy

## 23.1 Core Rule

Dashboards must help users understand system state.

---

## 23.2 Dashboard Requirements

Dashboards SHOULD include:

- service overview
- user impact
- health indicators
- error rate
- latency
- throughput
- deployment markers
- dependency health
- capacity indicators
- alert status
- links to runbooks where relevant

---

## 23.3 Dashboard Anti-Patterns

Avoid:

- too many panels without purpose
- metrics without labels or explanation
- dashboards nobody owns
- dashboards not used during incidents
- dashboards that expose sensitive data
- dashboards without deployment markers

---

# 24. Health Check Policy

## 24.1 Core Rule

Health checks must represent meaningful operational state.

---

## 24.2 Health Check Types

| Type       | Purpose                                  |
| ---------- | ---------------------------------------- |
| Liveness   | Is the process alive?                    |
| Readiness  | Can the service receive traffic?         |
| Dependency | Are critical dependencies available?     |
| Startup    | Has startup completed successfully?      |
| Synthetic  | Does a user-like operation work?         |
| Business   | Is a critical business flow functioning? |

---

## 24.3 Health Check Anti-Pattern

Bad:

```text id="24up67"
Health check always returns 200 even when database is unavailable.
```

Good:

```text id="lypk7p"
Readiness check fails when critical dependency required to serve traffic is unavailable.
```

---

# 25. Correlation and Traceability Policy

## 25.1 Core Rule

Operational events SHOULD be correlated across systems.

---

## 25.2 Correlation Identifiers

Use appropriate identifiers:

- request ID
- trace ID
- correlation ID
- job ID
- message ID
- deployment ID
- incident ID
- user reference where safe
- tenant reference where safe

---

## 25.3 Correlation Requirements

Correlation IDs SHOULD be:

- generated at boundary if absent
- propagated across service calls
- included in logs
- included in traces
- included in error responses where safe
- searchable during incident investigation

---

# 26. Security and Privacy Requirements

## 26.1 Core Rule

Observability must not create new security or privacy risk.

---

## 26.2 Security Review Checklist

```text id="6z8v2z"
[ ] Logs do not include secrets.
[ ] Logs do not include raw credentials.
[ ] Metrics labels do not include sensitive data.
[ ] Traces do not include sensitive payloads.
[ ] Dashboards do not expose restricted data.
[ ] Alerts do not include secrets.
[ ] Audit logs are protected.
[ ] Access to observability data is controlled.
[ ] Retention policy is considered.
```

---

# 27. Observability by Risk Level

## 27.1 Low Risk

Examples:

- documentation update
- no runtime change
- non-operational text correction

Minimum review:

- confirm no observability impact

---

## 27.2 Medium Risk

Examples:

- isolated feature
- local bug fix
- non-critical UI behavior

Minimum review:

- basic log review
- post-deployment success/failure signal
- no sensitive logging

---

## 27.3 High Risk

Examples:

- public API change
- authorization change
- background job change
- database migration
- dependency upgrade
- external integration change

Minimum review:

- logs
- metrics
- health or smoke signal
- alert review
- dashboard or monitoring plan
- post-deployment verification
- residual observability gaps reported

---

## 27.4 Critical Risk

Examples:

- production-wide infrastructure change
- identity system migration
- payment flow change
- destructive migration
- incident remediation
- security-critical emergency fix

Minimum review:

- formal observability plan
- real-time monitoring
- alert routing
- dashboard review
- runbook or incident readiness
- post-deployment verification
- human approval
- audit evidence

---

# 28. AI Agent Observability Rules

AI Coding Agents MUST follow these rules.

```text id="oeza5g"
[ ] Do not claim monitoring exists without identifying logs, metrics, traces, alerts, or dashboards.
[ ] Do not claim production behavior is healthy without evidence.
[ ] Do not add logs that expose secrets.
[ ] Do not add high-cardinality metric labels.
[ ] Do not create alerts without owner or action.
[ ] Do not ignore observability for high-risk deployments.
[ ] Do not treat local console output as production observability.
[ ] Do not hide observability gaps.
```

---

# 29. Observability Checklist

Before completing observability-relevant work, confirm:

```text id="i3mmvq"
[ ] Operationally important behavior was identified.
[ ] Required signals were defined.
[ ] Existing observability was reviewed.
[ ] Logs were reviewed or designed.
[ ] Metrics were reviewed or designed.
[ ] Traces were reviewed or designed where relevant.
[ ] Alerts were reviewed or designed where relevant.
[ ] Dashboards were reviewed or designed where relevant.
[ ] Health checks were reviewed where relevant.
[ ] Correlation IDs were considered.
[ ] Security and privacy risk was reviewed.
[ ] Verification evidence was reported.
[ ] Observability gaps were disclosed.
```

---

# 30. Observability Anti-Patterns

## 30.1 Logging Without Context

Bad:

```text id="1g2si1"
Something failed.
```

Good:

```text id="lmz4vi"
Payment provider timeout during create_charge operation with requestId and provider name.
```

---

## 30.2 Secret in Logs

Bad:

```text id="lt8gxt"
Log full API token for debugging.
```

Good:

```text id="5a6p84"
Log token validation failure reason without the token value.
```

---

## 30.3 Metrics With Unbounded Labels

Bad:

```text id="rgpzph"
label=email
label=full_url
label=raw_error_message
```

Good:

```text id="9o45de"
label=route_template
label=status_code
label=operation
```

---

## 30.4 Alert Without Owner

Bad:

```text id="2wgpnm"
Alert fires but no team receives or owns it.
```

Good:

```text id="eiqzbf"
Alert routes to on-call service owner and links to runbook.
```

---

## 30.5 Dashboard Without Purpose

Bad:

```text id="8ezbw2"
Dashboard contains many charts no one uses.
```

Good:

```text id="k7t5yk"
Dashboard shows health, latency, error rate, dependency state, and deployment markers for release validation.
```

---

## 30.6 Observability Overclaim

Bad:

```text id="2u6k0q"
Monitoring is complete.
```

Good:

```text id="9t6ja2"
Request latency and error-rate metrics exist. No dashboard or alert was verified.
```

---

# 31. Examples

## 31.1 Example — Authorization Change

Task:

Deploy stricter admin authorization policy.

Required observability:

```text id="kul0fy"
- authorization_denied logs
- admin route 403 rate
- admin route 500 rate
- login/session validation errors
- correlation ID in auth logs
- dashboard panel for admin API error rate
- alert if 403 spike indicates misconfiguration
```

Report:

```text id="6t4gsa"
Observability Review:
- Authorization denial log event exists.
- Admin route error-rate metric exists.
- Dashboard not verified.
- Alert not configured.
- Recommend monitoring 403/500 rates during rollout.
```

---

## 31.2 Example — Background Job Change

Task:

Change invoice generation worker.

Required observability:

```text id="2po5i2"
- job started
- job completed
- job failed
- job duration
- retry count
- queue depth
- dead letter count
- external dependency failures
```

---

## 31.3 Example — Database Migration

Task:

Apply migration to large production table.

Required observability:

```text id="eellx9"
- migration start
- migration completion
- migration failure
- duration
- lock wait
- affected row count
- database error rate
- application error rate
- replication lag where relevant
```

---

## 31.4 Example — AI Tool Execution

Task:

AI agent can call approved tools.

Required observability:

```text id="chmn9r"
- tool call requested
- tool call approved
- tool call denied
- tool call executed
- tool call failed
- destructive action blocked
- policy violation detected
- human approval recorded
```

Security note:

```text id="cmw0st"
Logs must not include secrets, raw prompts containing sensitive data, or credential-bearing command arguments.
```

---

# 32. Observability Evidence Register

For high-risk and critical-risk work, maintain an Observability Evidence Register.

Template:

```text id="o9vmnl"
Observability Evidence Register

Task:
Risk level:
Operational behavior:
Logs:
Metrics:
Traces:
Alerts:
Dashboards:
Health checks:
Security/privacy review:
Verification:
Gaps:
Owner:
Date:
```

Example:

```text id="vuhyge"
Task: Admin authorization policy deployment
Risk level: High
Operational behavior: Admin route access decisions
Logs:
- authorization_denied event
Metrics:
- admin_route_error_total
- admin_route_request_duration_seconds
Alerts:
- Not configured
Dashboards:
- Not verified
Security/privacy review:
- No token values logged
Verification:
- Logger call inspected
Gaps:
- Alert and dashboard need follow-up
Owner:
- Platform Security Team
Date:
- 2026-01-01
```

---

# 33. Observability Metrics

Organizations SHOULD track:

- observability coverage by service
- critical services without dashboards
- high-risk releases without monitoring plan
- alerts without owners
- alerts without runbooks
- alert noise rate
- actionable alert rate
- mean time to detect
- mean time to diagnose
- mean time to recover
- incident evidence completeness
- sensitive data logging incidents
- missing correlation ID rate
- high-cardinality metric incidents
- dashboard usage rate
- AI unsupported observability claim rate

---

# 34. Audit Criteria

An auditor SHOULD be able to confirm:

- operationally important behavior was identified
- required signals were defined
- existing observability was reviewed
- logs were safe and useful
- metrics were bounded and meaningful
- traces were considered where relevant
- alerts were actionable and owned where required
- dashboards supported operational decisions
- health checks represented meaningful state
- correlation identifiers were considered
- security and privacy risks were reviewed
- observability verification evidence exists
- gaps were disclosed
- AI agent did not overclaim monitoring completeness

---

# 35. Relationship to Other EAIES Documents

This document builds on:

```text id="698o8o"
Volume-V-Operations/README.md
Volume-V-Operations/01-Deployment-Safety.md
```

It supports:

```text id="5w9o8n"
Volume-V-Operations/03-Rollback-Plan.md
Volume-V-Operations/04-Incident-Response.md
```

It depends on engineering and security standards from:

```text id="oxuhbs"
Volume-III-Engineering/03-Testing-Standard.md
Volume-III-Engineering/04-Performance-Engineering.md
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-IV-Security-Risk-Compliance/03-Secret-Management.md
```

It supports final reporting and readiness checklists in:

```text id="fzmjpb"
Volume-VI-Templates-Checklists-Playbooks/01-Final-Report-Template.md
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
```

---

# 36. Summary

Observability ensures that systems can be understood, monitored, diagnosed, and recovered in real operating environments.

The essential rules are:

```text id="ot72an"
Observe important behavior.
Log safely.
Measure meaningful metrics.
Trace distributed workflows where useful.
Create actionable alerts.
Use dashboards with purpose.
Use meaningful health checks.
Propagate correlation IDs.
Protect secrets and sensitive data.
Verify observability.
Disclose observability gaps.
```

AI Coding Agents and engineers must treat observability as part of production safety.

If a failure cannot be detected, diagnosed, or verified, the system is not operationally ready.

---

# 37. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 38. Next Document

Continue with:

```text id="x4zpdv"
Volume-V-Operations/03-Rollback-Plan.md
```

This next document defines the enterprise standard for rollback readiness, recovery planning, reversible changes, irreversible changes, configuration rollback, database recovery, and rollback verification.
