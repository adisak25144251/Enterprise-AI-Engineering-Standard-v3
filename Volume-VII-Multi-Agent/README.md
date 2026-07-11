# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume VII — Multi-Agent

---

## Document Metadata

| Field             | Value                                                                                                                                                                                                                                                                                                                                                                  |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-MA-README                                                                                                                                                                                                                                                                                                                                                        |
| Document Name     | Multi-Agent Overview                                                                                                                                                                                                                                                                                                                                                   |
| Version           | 3.0 Draft                                                                                                                                                                                                                                                                                                                                                              |
| Status            | Normative                                                                                                                                                                                                                                                                                                                                                              |
| Classification    | Enterprise AI Engineering Standard                                                                                                                                                                                                                                                                                                                                     |
| Owner             | Engineering Governance Board                                                                                                                                                                                                                                                                                                                                           |
| Review Cycle      | Quarterly                                                                                                                                                                                                                                                                                                                                                              |
| Applies To        | AI Coding Agents, Multi-Agent Systems, Software Engineers, Security Engineers, DevOps, SRE, QA, Engineering Managers, Reviewers                                                                                                                                                                                                                                        |
| Related Documents | EAIES-GOV-001, EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-001, EAIES-AOS-002, EAIES-AOS-003, EAIES-AOS-004, EAIES-ENG-001, EAIES-ENG-002, EAIES-ENG-003, EAIES-ENG-004, EAIES-SRC-001, EAIES-SRC-002, EAIES-SRC-003, EAIES-SRC-004, EAIES-OPS-001, EAIES-OPS-002, EAIES-OPS-003, EAIES-OPS-004, EAIES-TCP-001, EAIES-TCP-002, EAIES-TCP-003, EAIES-TCP-004 |

---

# 1. Executive Summary

Volume VII defines the enterprise standard for using multiple AI agents in coordinated software engineering workflows.

Multi-agent engineering can improve quality when different agents specialize in planning, implementation, testing, security review, operations review, verification, and documentation.

However, multi-agent workflows also introduce risk:

* unclear ownership
* conflicting outputs
* duplicated changes
* inconsistent assumptions
* lost context
* unverifiable handoffs
* agents approving each other without evidence
* unsafe tool use
* security gaps
* hallucinated consensus
* fragmented final reports

The central rule of this volume is:

```text id="9zj8cn"
Multiple agents may collaborate, but accountability, evidence, handoff, verification, and final decision authority must remain explicit.
```

Multi-agent systems MUST NOT be treated as automatically safer merely because multiple agents were used.

A multi-agent workflow is only stronger when each agent has a defined role, clear input, controlled output, evidence requirements, and verification discipline.

---

# 2. Purpose

The purpose of Volume VII is to define how multiple AI agents should coordinate safely in enterprise software engineering.

This volume helps teams:

* assign agent roles clearly
* prevent duplicated or conflicting work
* structure agent handoffs
* separate implementation from verification
* separate security review from implementation
* preserve evidence
* avoid hallucinated agreement
* manage risk across agent workflows
* produce auditable outputs
* maintain human accountability
* improve reliability of AI-assisted engineering

Multi-agent engineering must be governed like an engineering process, not treated as an informal chat between tools.

---

# 3. Scope

This volume applies to workflows involving:

* multiple AI Coding Agents
* planner agent plus implementer agent
* implementer agent plus reviewer agent
* security review agent
* test generation agent
* verification agent
* documentation agent
* operations review agent
* architecture review agent
* multi-agent code review
* multi-agent incident analysis
* multi-agent repository migration
* multi-agent refactoring
* multi-agent release preparation
* AI agents working with human reviewers

This volume applies to:

* AI Coding Agents
* Multi-Agent Systems
* Software Engineers
* Engineering Managers
* Security Engineers
* QA Engineers
* DevOps Engineers
* SRE Teams
* Platform Engineers
* Architects
* Reviewers
* Compliance Teams
* Internal Audit Teams

---

# 4. Core Multi-Agent Philosophy

Volume VII is based on ten principles.

---

## 4.1 Role Clarity

Every agent must have a clear role.

An agent should not silently switch from planner to implementer to approver without disclosure.

---

## 4.2 Handoff Integrity

Every handoff must preserve:

* objective
* scope
* files inspected
* files changed
* assumptions
* verification evidence
* known risks
* unverified items
* next required action

---

## 4.3 Evidence Over Consensus

Agreement between agents is not evidence.

Evidence requires inspection, tests, logs, commands, scans, review notes, or documented reasoning tied to actual artifacts.

---

## 4.4 Separation of Duties

For high-risk work, implementation and verification SHOULD be separated.

An agent that writes code should not be the only agent that validates the code.

---

## 4.5 No Circular Approval

Agents MUST NOT approve each other’s work without independent review evidence.

A review agent must inspect the actual change, not merely agree with the implementer’s summary.

---

## 4.6 Human Accountability

AI agents may assist, recommend, review, and verify.

Humans remain accountable for:

* high-risk approval
* production deployment
* risk acceptance
* security exceptions
* compliance decisions
* architecture acceptance
* incident closure

---

## 4.7 Minimal Safe Coordination

Multi-agent workflows should not create unnecessary complexity.

Use multiple agents when the work benefits from specialization, parallel review, or independent verification.

Do not use multiple agents merely to create the appearance of rigor.

---

## 4.8 Shared Context Must Be Controlled

Agents must operate on consistent, current, and relevant context.

Outdated context creates contradictory work.

---

## 4.9 Security Boundaries Must Be Preserved

Agents must not expose secrets, sensitive data, credentials, or privileged tool outputs unnecessarily during handoff.

---

## 4.10 Final Synthesis Must Be Honest

The final coordinating agent must synthesize outputs honestly, including disagreements, failed checks, missing evidence, assumptions, and residual risk.

---

# 5. Volume VII Document Structure

Volume VII contains the following documents.

```text id="m43igq"
Volume-VII-Multi-Agent/
│
├── README.md
├── 01-Multi-Agent-Protocol.md
├── 02-Agent-Roles.md
├── 03-Agent-Handoff-Protocol.md
└── 04-Verification-Agent.md
```

---

# 6. Document Map

## 6.1 01-Multi-Agent-Protocol.md

Defines the enterprise protocol for coordinating multiple AI agents.

Covers:

* multi-agent workflow stages
* coordination rules
* role assignment
* task decomposition
* shared context
* conflict resolution
* evidence requirements
* final synthesis
* human escalation
* auditability

This document prevents chaotic or unverifiable multi-agent workflows.

---

## 6.2 02-Agent-Roles.md

Defines standard agent roles used in enterprise AI engineering.

Covers:

* coordinator agent
* planner agent
* architecture agent
* implementation agent
* testing agent
* security agent
* performance agent
* operations agent
* documentation agent
* verification agent
* human reviewer role

This document ensures that each agent has a clear responsibility and boundary.

---

## 6.3 03-Agent-Handoff-Protocol.md

Defines how agents transfer work safely between each other.

Covers:

* handoff format
* required handoff fields
* evidence transfer
* assumption transfer
* changed-file transfer
* risk transfer
* blocked-item transfer
* security-safe handoff
* final handoff report

This document prevents context loss and unsupported continuation.

---

## 6.4 04-Verification-Agent.md

Defines the role and responsibilities of an independent verification agent.

Covers:

* verification scope
* inspection requirements
* test review
* command evidence
* failure review
* security verification
* operational verification
* final verification decision
* limits of verification

This document ensures that verification is independent, evidence-based, and not merely a restatement of implementation claims.

---

# 7. When Volume VII Must Be Used

Volume VII MUST be used when:

* more than one AI agent participates in engineering work
* work is decomposed across specialized AI agents
* implementation and review are performed by different AI agents
* security review is delegated to a separate agent
* verification is delegated to a separate agent
* a coordinator agent synthesizes outputs from other agents
* high-risk or critical-risk work uses agent specialization
* multi-agent outputs influence production readiness
* agent handoff is required between sessions or tools
* auditability of agent collaboration is required

Volume VII SHOULD be used for complex AI-assisted engineering work even when only one AI agent is active but multiple role modes are simulated.

---

# 8. Standard Multi-Agent Lifecycle

The standard multi-agent lifecycle is:

```text id="vhvcby"
Task Intake
    ↓
Coordinator Assignment
    ↓
Risk Classification
    ↓
Role Selection
    ↓
Context Preparation
    ↓
Task Decomposition
    ↓
Agent Execution
    ↓
Agent Handoff
    ↓
Independent Verification
    ↓
Conflict Resolution
    ↓
Final Synthesis
    ↓
Human Review / Approval
    ↓
Final Report
```

Each stage must preserve evidence and disclose uncertainty.

---

# 9. Multi-Agent Risk Model

Multi-agent workflows introduce additional risk beyond normal code changes.

| Risk Area           | Description                                     |
| ------------------- | ----------------------------------------------- |
| Context Drift       | Agents use different or outdated context        |
| Conflicting Changes | Agents modify overlapping files inconsistently  |
| Verification Gap    | No agent independently checks implementation    |
| Security Leakage    | Sensitive data shared across unnecessary agents |
| Responsibility Gap  | No clear owner for final decision               |
| False Consensus     | Agents agree without evidence                   |
| Tool Risk           | Agents execute unsafe commands or changes       |
| Handoff Loss        | Critical assumptions or risks are omitted       |
| Scope Expansion     | Agents add unrelated work                       |
| Report Inflation    | Final synthesis overstates completion           |

Risk increases when:

* agents operate in parallel
* files overlap
* task is high-risk
* security controls are involved
* production deployment is involved
* agents use tools with write access
* verification is not independent
* human review is missing

---

# 10. Multi-Agent Role Categories

Volume VII uses the following agent role categories.

| Role                 | Primary Function                                                    |
| -------------------- | ------------------------------------------------------------------- |
| Coordinator Agent    | Owns workflow coordination and final synthesis                      |
| Planner Agent        | Decomposes objective and creates plan                               |
| Architecture Agent   | Reviews design, boundaries, and system impact                       |
| Implementation Agent | Makes code or configuration changes                                 |
| Testing Agent        | Designs or updates tests                                            |
| Security Agent       | Reviews security, secrets, and abuse cases                          |
| Performance Agent    | Reviews performance and scalability risk                            |
| Operations Agent     | Reviews deployment, observability, rollback, and incident readiness |
| Documentation Agent  | Updates docs and final reports                                      |
| Verification Agent   | Independently checks evidence, tests, and claims                    |
| Human Reviewer       | Provides accountable approval where required                        |

A single AI system may perform multiple roles only if each role boundary is clearly labeled.

---

# 11. Multi-Agent Coordination Rules

AI agents MUST follow these rules.

```text id="3u3ssr"
[ ] Each agent role is defined before execution.
[ ] Each agent receives clear scope.
[ ] Each agent records assumptions.
[ ] Each agent records evidence.
[ ] Each agent records files inspected.
[ ] Each agent records files changed.
[ ] Each agent records unverified items.
[ ] Handoffs are explicit.
[ ] Verification is independent where risk requires it.
[ ] Final synthesis discloses disagreements and gaps.
```

AI agents MUST NOT:

```text id="7w2vcb"
[ ] Fabricate another agent's findings.
[ ] Claim another agent verified work unless evidence exists.
[ ] Hide conflicting outputs.
[ ] Approve high-risk work without human review.
[ ] Share secrets unnecessarily.
[ ] Treat consensus as proof.
[ ] Treat role labels as evidence.
[ ] Skip final synthesis.
```

---

# 12. Handoff Requirements

Every agent handoff SHOULD include:

```text id="t59h65"
Task objective:
Role performed:
Scope:
Files inspected:
Files changed:
Evidence collected:
Tests run:
Findings:
Assumptions:
Risks:
Not verified:
Blocked items:
Recommended next step:
```

High-risk handoffs MUST include:

```text id="p9639e"
Risk level:
Security impact:
Data impact:
Deployment impact:
Rollback impact:
Human approval required:
```

---

# 13. Verification Requirements

For medium-risk work, verification SHOULD be reviewed by an agent or human not responsible for the main implementation.

For high-risk and critical-risk work, independent verification is required.

Verification must review:

* actual changed files
* relevant tests
* command results
* security impact
* risk statements
* final report claims
* unverified items

The verification agent MUST NOT simply restate the implementer’s report.

---

# 14. Conflict Resolution

Multi-agent workflows may produce conflicting findings.

Conflicts may include:

* different risk classification
* different architecture recommendation
* different security assessment
* different test adequacy assessment
* different production readiness assessment
* different rollback recommendation

When conflicts occur:

```text id="o8i0ar"
1. Record the conflict.
2. Identify evidence supporting each position.
3. Determine whether additional inspection is needed.
4. Escalate to human reviewer where risk is material.
5. Do not hide unresolved conflict in final report.
```

---

# 15. Multi-Agent Final Report Requirements

The final coordinating agent SHOULD produce a final report that includes:

```md id="dx8fcd"
## Multi-Agent Final Report

Task:
Risk level:
Agents involved:
Roles performed:
Files inspected:
Files changed:
Evidence reviewed:
Verification status:
Security review:
Operations review:
Conflicts:
Unresolved issues:
Assumptions:
Not verified:
Residual risk:
Human approval required:
Final recommendation:
```

For high-risk or critical-risk work, the report must clearly state whether human review is required.

---

# 16. Human Accountability Rules

Humans retain authority for:

```text id="8pnsya"
[ ] Production deployment approval.
[ ] High-risk security approval.
[ ] Critical-risk architecture approval.
[ ] Compliance acceptance.
[ ] Risk acceptance.
[ ] Incident closure.
[ ] Exception approval.
[ ] Secret exposure response approval.
```

AI agents may recommend, draft, summarize, and verify evidence, but they must not fabricate human decisions.

---

# 17. Multi-Agent Anti-Patterns

## 17.1 Agent Swarm Without Roles

Bad:

```text id="da5mlq"
Multiple agents work on the same problem without role boundaries.
```

Good:

```text id="5rwfkv"
Coordinator assigns planner, implementer, testing, security, and verification roles with explicit scopes.
```

---

## 17.2 Verification by Agreement

Bad:

```text id="8abfid"
Three agents agree, therefore the change is correct.
```

Good:

```text id="s05bii"
Verification agent inspected the changed files and test evidence independently.
```

---

## 17.3 Lost Handoff Context

Bad:

```text id="5pb4zx"
Next agent receives only “continue from previous work.”
```

Good:

```text id="1gr52q"
Next agent receives objective, inspected files, changed files, tests run, assumptions, risks, and not verified items.
```

---

## 17.4 Hidden Disagreement

Bad:

```text id="1sapql"
Security agent flags a risk but final report omits it.
```

Good:

```text id="qrsb29"
Final report records the security concern, current evidence, and required follow-up.
```

---

## 17.5 Agent Self-Approval

Bad:

```text id="8udhi6"
Implementation agent writes code and declares it approved.
```

Good:

```text id="tfmlqq"
Implementation agent completes work, verification agent reviews evidence, and human reviewer approves if risk requires.
```

---

## 17.6 Unsafe Context Sharing

Bad:

```text id="05gn2u"
Share raw production secrets with all agents.
```

Good:

```text id="bwfgyc"
Use secret references and redacted evidence; limit sensitive context to authorized review.
```

---

# 18. Example Multi-Agent Workflows

## 18.1 Medium-Risk Bug Fix

```text id="bziclh"
1. Coordinator Agent classifies task as Medium risk.
2. Planner Agent defines minimal fix.
3. Implementation Agent updates code.
4. Testing Agent adds regression test.
5. Verification Agent reviews diff and test results.
6. Coordinator Agent prepares final report.
```

Expected artifacts:

```text id="9vlt5p"
Final Report
Code Review Checklist
Verification notes
```

---

## 18.2 High-Risk Authorization Change

```text id="u1ojdw"
1. Coordinator Agent classifies task as High risk.
2. Architecture Agent reviews authorization layer.
3. Implementation Agent applies server-side authorization.
4. Testing Agent adds allow/deny tests.
5. Security Agent reviews access control risk.
6. Operations Agent reviews deployment and rollback.
7. Verification Agent inspects evidence independently.
8. Human Security Reviewer approves before production.
9. Coordinator Agent produces final report.
```

Expected artifacts:

```text id="6q5jfl"
Final Report
Code Review Checklist
Production Readiness Checklist
Security review evidence
Rollback notes
Human approval record
```

---

## 18.3 Critical Database Migration

```text id="lstn0f"
1. Coordinator Agent classifies task as Critical risk.
2. Architecture Agent reviews migration strategy.
3. Data Agent reviews schema and data impact.
4. Implementation Agent prepares migration.
5. Testing Agent reviews migration dry run evidence.
6. Operations Agent reviews deployment, backup, and rollback.
7. Security/Compliance Agent reviews sensitive data impact.
8. Verification Agent checks evidence and blockers.
9. Human owners approve or block production release.
10. Coordinator Agent records final readiness decision.
```

Expected artifacts:

```text id="a9usj8"
ADR
Migration review
Production Readiness Checklist
Rollback / Recovery Plan
Compliance Mapping
Final Report
Approval record
```

---

# 19. Multi-Agent Evidence Register

For high-risk and critical-risk multi-agent workflows, maintain an evidence register.

```text id="vss3t0"
Multi-Agent Evidence Register

Task:
Risk level:
Coordinator:
Agents involved:
Roles:
Inputs:
Files inspected:
Files changed:
Agent findings:
Verification evidence:
Security evidence:
Operations evidence:
Conflicts:
Unverified items:
Human approvals:
Residual risk:
Final decision:
Date:
```

Example:

```text id="88gwuy"
Task: Admin authorization policy update
Risk level: High
Coordinator: Coordinator Agent
Agents involved:
- Architecture Agent
- Implementation Agent
- Testing Agent
- Security Agent
- Verification Agent

Files changed:
- src/routes/adminReports.ts
- tests/auth.test.ts

Verification evidence:
- npm test -- auth → 16/16 passing

Security evidence:
- Non-admin denied test added
- Admin allowed test added

Conflicts:
- None

Unverified items:
- Staging validation not performed

Human approvals:
- Security review required before production

Final decision:
- Implementation complete; production deployment requires human approval.
```

---

# 20. Metrics

Organizations SHOULD track:

* multi-agent workflow count
* tasks using independent verification
* agent handoff completeness
* handoff defects
* conflicting agent findings
* unresolved conflicts
* AI self-approval incidents
* high-risk tasks without verification agent
* high-risk tasks without human review
* security findings discovered by review agents
* production readiness gaps found by operations agents
* final report correction rate
* agent role confusion incidents
* missing evidence incidents
* multi-agent cycle time
* quality improvement from multi-agent review

---

# 21. Audit Criteria

An auditor SHOULD be able to confirm:

* agent roles were defined
* task scope was documented
* handoffs were explicit
* evidence was preserved
* verification was independent where required
* conflicts were recorded
* security impact was reviewed where relevant
* operations impact was reviewed where relevant
* human approvals were recorded where required
* final report disclosed unverified items
* agents did not fabricate approval
* agents did not overclaim consensus
* sensitive data was handled safely

---

# 22. Relationship to Previous Volumes

Volume VII depends on Volume I governance:

```text id="cshaaq"
Volume-I-Governance/01-Governance-Model.md
Volume-I-Governance/02-Core-Principles.md
Volume-I-Governance/03-Engineering-Gates.md
Volume-I-Governance/04-Risk-Based-Governance.md
```

Volume VII depends on Volume II agent operating rules:

```text id="yu5bzx"
Volume-II-Agent-Operating-System/01-Agent-Workflow.md
Volume-II-Agent-Operating-System/02-Inspect-Before-Change.md
Volume-II-Agent-Operating-System/03-Minimal-Safe-Diff.md
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
```

Volume VII depends on Volume III engineering standards:

```text id="f80c7v"
Volume-III-Engineering/01-Architecture-Review.md
Volume-III-Engineering/02-Code-Modification-Policy.md
Volume-III-Engineering/03-Testing-Standard.md
Volume-III-Engineering/04-Performance-Engineering.md
```

Volume VII depends on Volume IV security, risk, and compliance standards:

```text id="gohbf6"
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-IV-Security-Risk-Compliance/02-OWASP-Checklist.md
Volume-IV-Security-Risk-Compliance/03-Secret-Management.md
Volume-IV-Security-Risk-Compliance/04-Compliance-Mapping.md
```

Volume VII depends on Volume V operations standards:

```text id="vg2nh9"
Volume-V-Operations/01-Deployment-Safety.md
Volume-V-Operations/02-Observability.md
Volume-V-Operations/03-Rollback-Plan.md
Volume-V-Operations/04-Incident-Response.md
```

Volume VII uses templates from Volume VI:

```text id="pjtiuw"
Volume-VI-Templates-Checklists-Playbooks/01-Final-Report-Template.md
Volume-VI-Templates-Checklists-Playbooks/02-Code-Review-Checklist.md
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
Volume-VI-Templates-Checklists-Playbooks/04-ADR-Template.md
```

---

# 23. Relationship to Appendix

Volume VII is supported by:

```text id="459bwe"
Appendix/Glossary.md
Appendix/Reference-Standards.md
Appendix/Prompt-Standard.md
Appendix/Audit-Guide.md
```

The Appendix provides:

* standard terminology
* reference standard alignment
* prompt requirements
* audit guidance
* evidence review practices

---

# 24. Recommended Reading Order

Read Volume VII in this order:

```text id="puv3bb"
README.md
    ↓
01-Multi-Agent-Protocol.md
    ↓
02-Agent-Roles.md
    ↓
03-Agent-Handoff-Protocol.md
    ↓
04-Verification-Agent.md
```

---

# 25. Volume VII Completion Criteria

Volume VII is complete when the following documents exist and are approved:

```text id="3n1vp1"
[ ] README.md
[ ] 01-Multi-Agent-Protocol.md
[ ] 02-Agent-Roles.md
[ ] 03-Agent-Handoff-Protocol.md
[ ] 04-Verification-Agent.md
```

Each document must include:

* purpose
* scope
* normative rules
* agent responsibilities
* handoff requirements
* evidence requirements
* risk-based controls
* anti-patterns
* examples
* metrics
* audit criteria
* revision history

---

# 26. Summary

Volume VII defines how multiple AI agents coordinate safely in enterprise software engineering.

Its core message is:

```text id="8z9g7w"
Multi-agent engineering requires clear roles, explicit handoffs, independent verification, evidence-based synthesis, and human accountability.
```

AI agents and engineering teams must:

* define roles
* preserve context
* transfer evidence
* disclose assumptions
* record conflicts
* verify independently
* protect secrets
* avoid false consensus
* maintain human approval for material risk

Multi-agent engineering is powerful only when it is governed.

Without governance, multiple agents can multiply uncertainty instead of reducing it.

---

# 27. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 28. Next Document

Continue with:

```text id="sk471e"
Volume-VII-Multi-Agent/01-Multi-Agent-Protocol.md
```

This next document defines the enterprise protocol for coordinating multiple AI agents safely across planning, implementation, review, verification, handoff, and final reporting.
