# Enterprise AI Engineering Standard (EAIES) v3.0

# Appendix — Reference Standards

---

## Document Metadata

| Field             | Value                                                                                                                                   |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-APP-002                                                                                                                           |
| Document Name     | Reference Standards                                                                                                                     |
| Version           | 3.0 Draft                                                                                                                               |
| Status            | Normative                                                                                                                               |
| Classification    | Enterprise Reference Document                                                                                                           |
| Owner             | Engineering Governance Board                                                                                                            |
| Review Cycle      | Quarterly                                                                                                                               |
| Applies To        | AI Coding Agents, Software Engineers, Security Engineers, DevOps, SRE, QA, Engineering Managers, Compliance Teams, Internal Audit Teams |
| Related Documents | All EAIES v3.0 Volumes                                                                                                                  |

---

# 1. Executive Summary

This document maps the Enterprise AI Engineering Standard, or EAIES v3.0, to widely recognized software engineering, secure development, application security, operations, audit, governance, compliance, and AI risk management reference standards.

EAIES is not intended to replace external standards.

EAIES translates external standards into practical operating rules for AI-assisted software engineering.

The central rule is:

```text id="qdqcf4"
EAIES provides an internal engineering control framework that aligns with external standards but does not itself certify compliance with those standards.
```

Organizations must consult official sources, legal counsel, compliance owners, security teams, and auditors when formal certification, regulatory compliance, or contractual assurance is required.

---

# 2. Purpose

The purpose of this document is to:

* identify external standards relevant to EAIES
* show how EAIES concepts align with recognized practices
* help teams map engineering controls to audit evidence
* support secure software development
* support production operations
* support multi-agent AI engineering governance
* support compliance discussion
* reduce ambiguity in internal control mapping
* prevent unsupported compliance claims

This document is a reference and mapping guide.

It is not a certification report.

---

# 3. Scope

This document covers reference standards and frameworks related to:

* secure software development
* software engineering lifecycle
* application security
* software supply chain security
* cloud security
* DevOps and SRE practices
* IT service management
* risk management
* cybersecurity governance
* privacy and data protection
* audit and internal control
* AI risk management
* AI governance
* AI-assisted engineering

This document applies to:

* AI Coding Agents
* Software Engineering Teams
* Security Teams
* DevOps Teams
* SRE Teams
* QA Teams
* Platform Teams
* Product Teams
* Compliance Teams
* Audit Teams
* Engineering Leadership
* Governance Boards

---

# 4. Important Compliance Disclaimer

EAIES provides internal engineering standards and control language.

EAIES does not automatically provide:

* ISO certification
* SOC 2 attestation
* regulatory compliance
* legal compliance
* government authorization
* security certification
* privacy compliance
* audit acceptance
* vendor assurance acceptance
* contractual compliance

Formal compliance requires:

```text id="6qcvdb"
[ ] Official standard review.
[ ] Organization-specific control mapping.
[ ] Evidence collection.
[ ] Control owner assignment.
[ ] Gap assessment.
[ ] Independent audit where required.
[ ] Legal or compliance review where required.
[ ] Formal approval or certification process.
```

AI agents MUST NOT claim that a system is compliant with an external standard unless authorized evidence and review support that claim.

---

# 5. Reference Standard Categories

EAIES maps to the following categories.

```text id="36unqg"
1. Secure Software Development
2. Application Security
3. Software Supply Chain Security
4. Software Engineering Lifecycle
5. Testing and Verification
6. Architecture and Design Governance
7. DevOps, SRE, and Operations
8. Incident Response
9. Cybersecurity Governance
10. Risk Management
11. Privacy and Data Protection
12. Cloud Security
13. Audit and Internal Control
14. AI Risk Management
15. AI Governance
16. Multi-Agent AI Engineering
```

---

# 6. Secure Software Development References

## 6.1 NIST Secure Software Development Framework

Reference:

```text id="6p1cqz"
NIST SP 800-218
Secure Software Development Framework (SSDF)
```

EAIES alignment:

| NIST SSDF Theme               | EAIES Alignment                                              |
| ----------------------------- | ------------------------------------------------------------ |
| Prepare the Organization      | Volume I Governance, Volume II Agent Operating System        |
| Protect the Software          | Volume IV Security, Secret Management, Supply Chain Controls |
| Produce Well-Secured Software | Volume III Engineering, Volume IV Secure Coding              |
| Respond to Vulnerabilities    | Volume V Incident Response, Volume IV OWASP Checklist        |

EAIES supporting documents:

```text id="h8nx0j"
Volume-I-Governance/
Volume-II-Agent-Operating-System/
Volume-III-Engineering/
Volume-IV-Security-Risk-Compliance/
Volume-V-Operations/
```

EAIES interpretation:

```text id="fb7k34"
AI-assisted engineering must follow secure development practices, verify changes with evidence, protect secrets, review security risks, and preserve auditability.
```

---

## 6.2 NIST Minimum Standards for Developer Verification of Software

Reference:

```text id="2sg5o5"
NIST developer verification guidance
```

EAIES alignment:

| Verification Area           | EAIES Alignment                            |
| --------------------------- | ------------------------------------------ |
| Automated testing           | Volume III Testing Standard                |
| Static analysis             | Volume II Verification, Volume IV Security |
| Threat modeling             | Volume IV Secure Coding                    |
| Secrets detection           | Volume IV Secret Management                |
| Web app scanning            | Volume IV OWASP Checklist                  |
| Historical regression tests | Volume III Testing Standard                |
| Fuzzing where applicable    | Volume III Testing, Volume IV Security     |

EAIES interpretation:

```text id="mhxsk7"
AI agents must not claim verification without actual evidence. Testing, scanning, review, and inspection must be reported honestly.
```

---

# 7. Application Security References

## 7.1 OWASP Top 10

Reference:

```text id="5dw2mw"
OWASP Top 10 Web Application Security Risks
```

EAIES alignment:

| OWASP Area                      | EAIES Alignment                             |
| ------------------------------- | ------------------------------------------- |
| Access control failures         | Secure Coding, OWASP Checklist, Code Review |
| Security misconfiguration       | Deployment Safety, Configuration Review     |
| Software supply chain failures  | Dependency Review, SLSA Alignment           |
| Cryptographic failures          | Secure Coding, Secret Management            |
| Injection                       | Secure Coding, Input Validation             |
| Authentication failures         | Secure Coding, Security Review              |
| Logging and monitoring failures | Observability, Incident Response            |
| SSRF and request abuse          | Secure Coding, Threat Review                |

EAIES supporting documents:

```text id="rgzr5h"
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-IV-Security-Risk-Compliance/02-OWASP-Checklist.md
Volume-VI-Templates-Checklists-Playbooks/02-Code-Review-Checklist.md
```

EAIES interpretation:

```text id="mg1zrf"
OWASP risks must be translated into reviewable engineering controls, not treated as a checklist label without evidence.
```

---

## 7.2 OWASP ASVS

Reference:

```text id="b152f6"
OWASP Application Security Verification Standard
```

EAIES alignment:

| ASVS Control Area          | EAIES Alignment                   |
| -------------------------- | --------------------------------- |
| Architecture               | Architecture Review, ADR Template |
| Authentication             | Secure Coding, Security Checklist |
| Session management         | Secure Coding                     |
| Access control             | Secure Coding, OWASP Checklist    |
| Validation and encoding    | Secure Coding                     |
| Stored cryptography        | Secret Management                 |
| Error handling and logging | Secure Coding, Observability      |
| Data protection            | Compliance Mapping                |
| API security               | Code Review Checklist             |
| Configuration              | Deployment Safety                 |

EAIES interpretation:

```text id="1mupdd"
ASVS-style verification requires specific control review, evidence, and status reporting. AI agents must not mark security controls verified without inspection.
```

---

## 7.3 OWASP API Security Top 10

Reference:

```text id="6z7vci"
OWASP API Security Top 10
```

EAIES alignment:

| API Risk Area                  | EAIES Alignment            |
| ------------------------------ | -------------------------- |
| Object-level authorization     | Secure Coding, Code Review |
| Broken authentication          | Secure Coding              |
| Excessive data exposure        | Secure Coding, Data Review |
| Resource exhaustion            | Performance Engineering    |
| Function-level authorization   | Secure Coding              |
| Unsafe API contract changes    | Compatibility Review       |
| SSRF or external request abuse | Secure Coding              |
| Security misconfiguration      | Deployment Safety          |

EAIES interpretation:

```text id="w4k4m8"
API changes must be reviewed for authentication, authorization, input validation, output safety, compatibility, and observability.
```

---

# 8. Software Supply Chain Security References

## 8.1 SLSA

Reference:

```text id="mp6kzg"
SLSA — Supply-chain Levels for Software Artifacts
```

EAIES alignment:

| SLSA Concern                     | EAIES Alignment                          |
| -------------------------------- | ---------------------------------------- |
| Build integrity                  | Deployment Safety, Verification Evidence |
| Provenance                       | Evidence Register, Auditability          |
| Artifact integrity               | Deployment Safety                        |
| Dependency risk                  | Code Review, Secure Coding               |
| Tamper resistance                | Governance, Supply Chain Controls        |
| Reproducibility where applicable | Verification and Build Evidence          |

EAIES supporting documents:

```text id="55b713"
Volume-IV-Security-Risk-Compliance/01-Secure-Coding.md
Volume-V-Operations/01-Deployment-Safety.md
Volume-VI-Templates-Checklists-Playbooks/02-Code-Review-Checklist.md
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
```

EAIES interpretation:

```text id="ugqsl2"
AI-assisted engineering must preserve dependency, build, artifact, and deployment evidence so that software supply chain risk can be reviewed.
```

---

## 8.2 OpenSSF Scorecard

Reference:

```text id="72jesl"
OpenSSF Scorecard
```

EAIES alignment:

| Scorecard Area             | EAIES Alignment                     |
| -------------------------- | ----------------------------------- |
| Branch protection          | Governance and Change Control       |
| Code review                | Code Review Checklist               |
| Dependency update controls | Dependency Review                   |
| Security policy            | Secure Coding and Incident Response |
| Token permissions          | Secret Management                   |
| CI security                | Deployment Safety                   |
| Vulnerability review       | Security Review                     |

EAIES interpretation:

```text id="emffkd"
Repository health, dependency hygiene, and CI/CD security should be treated as part of engineering readiness.
```

---

## 8.3 SBOM Practices

Reference:

```text id="11mwf0"
Software Bill of Materials practices
```

EAIES alignment:

| SBOM Concern                    | EAIES Alignment    |
| ------------------------------- | ------------------ |
| Dependency inventory            | Dependency Review  |
| Vulnerability tracking          | Security Review    |
| Supply chain transparency       | Evidence Register  |
| Vendor and component visibility | Compliance Mapping |
| Incident response               | Incident Response  |

EAIES interpretation:

```text id="95kphv"
For high-risk systems, dependency visibility and component inventory should support security review and incident response.
```

---

# 9. Software Engineering Lifecycle References

## 9.1 ISO/IEC/IEEE 12207

Reference:

```text id="x99jel"
Software life cycle processes
```

EAIES alignment:

| Lifecycle Area           | EAIES Alignment                  |
| ------------------------ | -------------------------------- |
| Requirements             | Governance, Agent Workflow       |
| Design                   | Architecture Review              |
| Implementation           | Code Modification Policy         |
| Verification             | Evidence-Based Verification      |
| Validation               | Testing Standard                 |
| Maintenance              | Operations and Incident Response |
| Configuration management | Deployment Safety                |
| Quality assurance        | Code Review and Testing          |

EAIES interpretation:

```text id="szb84s"
AI-assisted engineering must be treated as part of the software lifecycle, not as an informal shortcut outside lifecycle controls.
```

---

## 9.2 ISO/IEC/IEEE 15288

Reference:

```text id="n1ww4v"
Systems and software engineering — system life cycle processes
```

EAIES alignment:

| System Lifecycle Area   | EAIES Alignment                     |
| ----------------------- | ----------------------------------- |
| Stakeholder needs       | Governance and Requirements Gate    |
| Architecture definition | Architecture Review                 |
| Integration             | Testing and Verification            |
| Transition              | Deployment Safety                   |
| Operation               | Observability and Incident Response |
| Maintenance             | Operations and Risk Governance      |
| Disposal                | Data and Migration Review           |

EAIES interpretation:

```text id="tdrl8i"
Large engineering systems require lifecycle-aware governance, especially when AI agents modify architecture, operations, or data flow.
```

---

# 10. Testing and Verification References

## 10.1 General Testing Practice

EAIES aligns with established testing disciplines including:

* unit testing
* integration testing
* system testing
* regression testing
* acceptance testing
* smoke testing
* exploratory testing
* security testing
* performance testing

EAIES supporting documents:

```text id="pj93v1"
Volume-III-Engineering/03-Testing-Standard.md
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
Volume-VII-Multi-Agent/04-Verification-Agent.md
```

EAIES interpretation:

```text id="vwjqg9"
Tests must verify behavior, not merely increase test count. Test claims require actual evidence.
```

---

## 10.2 Verification Evidence Standards

EAIES requires verification claims to include:

```text id="7w5rsd"
[ ] Check performed.
[ ] Method used.
[ ] Command or source.
[ ] Result.
[ ] Status.
[ ] Limitation.
[ ] Owner where relevant.
```

This supports auditability, review quality, and trustworthy AI-assisted work.

---

# 11. Architecture and Design Governance References

## 11.1 Architecture Decision Records

Reference:

```text id="w78ca7"
ADR practice
```

EAIES alignment:

| ADR Concept           | EAIES Alignment |
| --------------------- | --------------- |
| Context               | ADR Template    |
| Decision              | ADR Template    |
| Alternatives          | ADR Template    |
| Consequences          | ADR Template    |
| Superseding decisions | ADR Governance  |
| Review date           | ADR Template    |

EAIES interpretation:

```text id="kbtwwu"
Architecture decisions must preserve context, options, rationale, trade-offs, risks, and review criteria.
```

---

## 11.2 Domain-Driven Design Principles

Reference category:

```text id="b3qzwk"
Domain boundaries, bounded context, ubiquitous language
```

EAIES alignment:

| DDD Concern        | EAIES Alignment          |
| ------------------ | ------------------------ |
| Domain boundaries  | Architecture Review      |
| Bounded context    | Architecture Review      |
| Model integrity    | Code Modification Policy |
| Service boundary   | Architecture Review      |
| Shared kernel risk | Risk-Based Governance    |

EAIES interpretation:

```text id="2co6kw"
AI agents must not collapse domain boundaries or introduce shared abstractions without architecture review.
```

---

# 12. DevOps, SRE, and Operations References

## 12.1 DevOps Practices

EAIES aligns with DevOps practices such as:

* continuous integration
* continuous delivery
* deployment automation
* infrastructure as code
* automated testing
* observability
* feedback loops
* rollback readiness

EAIES supporting documents:

```text id="vny8py"
Volume-V-Operations/01-Deployment-Safety.md
Volume-V-Operations/02-Observability.md
Volume-V-Operations/03-Rollback-Plan.md
Volume-V-Operations/04-Incident-Response.md
```

EAIES interpretation:

```text id="8ccih0"
AI-assisted engineering must support safe delivery, not bypass delivery controls.
```

---

## 12.2 SRE Practices

EAIES aligns with SRE concepts such as:

* service reliability
* incident response
* monitoring
* alerting
* error budgets
* post-incident learning
* operational ownership
* rollback and recovery

EAIES interpretation:

```text id="u4kzhv"
Production safety requires observability, rollback, incident readiness, and post-deployment verification.
```

---

## 12.3 ITIL / IT Service Management Concepts

Reference category:

```text id="8z5oal"
IT service management, change enablement, incident management, problem management
```

EAIES alignment:

| ITSM Concept             | EAIES Alignment                      |
| ------------------------ | ------------------------------------ |
| Change enablement        | Deployment Safety, Engineering Gates |
| Incident management      | Incident Response                    |
| Problem management       | Post-Incident Review                 |
| Configuration management | Deployment Safety                    |
| Knowledge management     | Documentation and ADRs               |
| Service continuity       | Rollback and Recovery                |

EAIES interpretation:

```text id="6m08hg"
Operational changes require controlled release, traceability, communication, and recovery planning.
```

---

# 13. Incident Response References

## 13.1 NIST Incident Response Guidance

Reference category:

```text id="42h9yh"
NIST incident handling and response guidance
```

EAIES alignment:

| Incident Response Area | EAIES Alignment       |
| ---------------------- | --------------------- |
| Preparation            | Incident Readiness    |
| Detection and analysis | Observability         |
| Containment            | Mitigation            |
| Eradication            | Incident Response     |
| Recovery               | Rollback and Recovery |
| Post-incident activity | Post-Incident Review  |

EAIES interpretation:

```text id="w5xt61"
Engineering changes must consider incident response before production release, especially for high-risk changes.
```

---

## 13.2 Security Incident Response

EAIES requires security incidents to preserve:

```text id="ae8y0n"
[ ] Timeline.
[ ] Evidence.
[ ] Impact assessment.
[ ] Mitigation.
[ ] Recovery.
[ ] Communication.
[ ] Root cause.
[ ] Corrective actions.
```

AI agents MUST NOT hide or minimize security incidents.

---

# 14. Cybersecurity Governance References

## 14.1 NIST Cybersecurity Framework

Reference:

```text id="xmlba5"
NIST Cybersecurity Framework
```

EAIES alignment:

| CSF Function | EAIES Alignment                     |
| ------------ | ----------------------------------- |
| Govern       | Volume I Governance                 |
| Identify     | Risk-Based Governance               |
| Protect      | Secure Coding and Secret Management |
| Detect       | Observability                       |
| Respond      | Incident Response                   |
| Recover      | Rollback and Recovery               |

EAIES interpretation:

```text id="x50q7v"
EAIES transforms cybersecurity governance concepts into engineering controls for AI-assisted development.
```

---

## 14.2 CIS Controls

Reference:

```text id="x3wajs"
CIS Critical Security Controls
```

EAIES alignment:

| CIS Area                        | EAIES Alignment                    |
| ------------------------------- | ---------------------------------- |
| Inventory and control of assets | Compliance Mapping, SBOM Practices |
| Secure configuration            | Deployment Safety                  |
| Access control management       | Secure Coding                      |
| Vulnerability management        | Security Review                    |
| Audit log management            | Observability                      |
| Application software security   | Secure Coding, OWASP Checklist     |
| Incident response               | Incident Response                  |

EAIES interpretation:

```text id="4tm76e"
Security controls must be implemented as evidence-producing engineering practices.
```

---

## 14.3 ISO/IEC 27001 and 27002

Reference category:

```text id="ow61ce"
Information security management and security controls
```

EAIES alignment:

| Security Management Area     | EAIES Alignment           |
| ---------------------------- | ------------------------- |
| Governance                   | Volume I                  |
| Risk treatment               | Risk-Based Governance     |
| Access control               | Secure Coding             |
| Cryptography and secrets     | Secret Management         |
| Supplier and dependency risk | Supply Chain Security     |
| Logging and monitoring       | Observability             |
| Incident management          | Incident Response         |
| Secure development           | Secure Coding and Testing |

EAIES interpretation:

```text id="l36yk0"
EAIES can support information security control evidence, but formal ISO compliance requires organization-specific mapping and audit.
```

---

# 15. Risk Management References

## 15.1 ISO 31000

Reference category:

```text id="rayyo8"
Risk management principles and guidelines
```

EAIES alignment:

| Risk Management Area | EAIES Alignment            |
| -------------------- | -------------------------- |
| Risk identification  | Risk-Based Governance      |
| Risk analysis        | Risk Scoring Model         |
| Risk evaluation      | Engineering Gates          |
| Risk treatment       | Mitigation Patterns        |
| Risk monitoring      | Metrics and Audit Criteria |
| Risk communication   | Final Report and Handoff   |

EAIES interpretation:

```text id="3qi6ia"
Risk must be identified, classified, mitigated, disclosed, and accepted by the correct authority.
```

---

## 15.2 NIST Risk Management Framework

Reference category:

```text id="jtbwbb"
NIST Risk Management Framework
```

EAIES alignment:

| RMF Concept        | EAIES Alignment           |
| ------------------ | ------------------------- |
| Prepare            | Governance                |
| Categorize         | Risk Classification       |
| Select controls    | Engineering Gates         |
| Implement controls | Engineering Standards     |
| Assess controls    | Verification              |
| Authorize          | Human Approval            |
| Monitor            | Observability and Metrics |

EAIES interpretation:

```text id="eloi1a"
AI-assisted engineering must maintain control traceability from risk classification to evidence and approval.
```

---

# 16. Privacy and Data Protection References

## 16.1 GDPR-Style Privacy Principles

Reference category:

```text id="c7cdfp"
Privacy and personal data protection principles
```

EAIES alignment:

| Privacy Principle             | EAIES Alignment                   |
| ----------------------------- | --------------------------------- |
| Data minimization             | Secure Coding, Compliance Mapping |
| Purpose limitation            | Data Review                       |
| Integrity and confidentiality | Secure Coding, Secret Management  |
| Accountability                | Audit Criteria                    |
| Privacy by design             | Architecture Review               |
| Data subject risk             | Risk-Based Governance             |
| Breach response               | Incident Response                 |

EAIES interpretation:

```text id="d40rmb"
When changes affect personal or sensitive data, AI agents must identify data impact, logging impact, retention impact, and compliance review needs.
```

---

## 16.2 Data Protection Impact Review

EAIES requires review when changes affect:

```text id="4aed6v"
[ ] Personal data.
[ ] Sensitive data.
[ ] Data retention.
[ ] Data deletion.
[ ] Data export.
[ ] Data sharing.
[ ] Logging of user data.
[ ] Model or AI processing of user data.
```

---

# 17. Cloud Security References

## 17.1 Cloud Security Alliance Guidance

Reference category:

```text id="pu5bo2"
Cloud security governance and controls
```

EAIES alignment:

| Cloud Security Area            | EAIES Alignment                |
| ------------------------------ | ------------------------------ |
| Identity and access management | Secure Coding, Least Privilege |
| Configuration management       | Deployment Safety              |
| Logging and monitoring         | Observability                  |
| Incident response              | Incident Response              |
| Secret protection              | Secret Management              |
| Workload security              | Deployment Safety              |
| Data protection                | Compliance Mapping             |

EAIES interpretation:

```text id="ni7ba3"
Cloud changes must be reviewed for identity, secrets, configuration, observability, deployment safety, and rollback.
```

---

## 17.2 Infrastructure as Code Security

EAIES requires IaC changes to be reviewed for:

```text id="mz2ta2"
[ ] Least privilege.
[ ] Network exposure.
[ ] Secret handling.
[ ] Resource deletion risk.
[ ] Drift risk.
[ ] Environment-specific configuration.
[ ] Rollback impact.
[ ] Monitoring.
[ ] Cost impact where relevant.
```

---

# 18. Audit and Internal Control References

## 18.1 SOC 2 Trust Services Concepts

Reference category:

```text id="oe4cnd"
Security, availability, processing integrity, confidentiality, privacy
```

EAIES alignment:

| Trust Services Area  | EAIES Alignment                    |
| -------------------- | ---------------------------------- |
| Security             | Secure Coding, Secret Management   |
| Availability         | Deployment Safety, Observability   |
| Processing integrity | Testing, Verification              |
| Confidentiality      | Secret Management, Data Protection |
| Privacy              | Compliance Mapping                 |
| Change management    | Engineering Gates                  |
| Incident response    | Incident Response                  |

EAIES interpretation:

```text id="5yz32i"
EAIES artifacts can support SOC-style evidence, but formal SOC reporting requires an independent audit process.
```

---

## 18.2 Internal Audit Control Evidence

EAIES control evidence includes:

```text id="qa233u"
[ ] Final reports.
[ ] Code review records.
[ ] Test evidence.
[ ] Security review evidence.
[ ] Production readiness checklist.
[ ] ADRs.
[ ] Handoff records.
[ ] Verification reports.
[ ] Deployment evidence.
[ ] Incident records.
[ ] Approval records.
```

---

# 19. AI Risk Management References

## 19.1 NIST AI Risk Management Framework

Reference category:

```text id="n5rmn8"
AI risk management
```

EAIES alignment:

| AI RMF Concept | EAIES Alignment                |
| -------------- | ------------------------------ |
| Govern         | Volume I Governance            |
| Map            | Risk-Based Governance          |
| Measure        | Verification and Metrics       |
| Manage         | Engineering Gates and Controls |
| Transparency   | Final Reports and Handoffs     |
| Accountability | Human Review and Approval      |
| Safety         | Secure Coding and Operations   |

EAIES interpretation:

```text id="chq07z"
AI-assisted engineering must be governed, measured, verified, and accountable.
```

---

## 19.2 AI Agent Risk Areas

EAIES addresses AI-specific engineering risks including:

```text id="ew1f5q"
[ ] Hallucinated APIs.
[ ] Fabricated evidence.
[ ] Unsafe code generation.
[ ] Prompt injection.
[ ] Context poisoning.
[ ] Tool misuse.
[ ] Secret exposure.
[ ] False consensus.
[ ] Verification inflation.
[ ] Unsupported production-readiness claims.
```

---

# 20. AI Governance References

## 20.1 AI Governance Principles

EAIES aligns with common AI governance principles:

| AI Governance Principle | EAIES Alignment               |
| ----------------------- | ----------------------------- |
| Human accountability    | Governance, Multi-Agent Rules |
| Transparency            | Final Reports, Handoffs       |
| Traceability            | Evidence Registers            |
| Risk management         | Risk-Based Governance         |
| Security                | Secure Coding                 |
| Reliability             | Testing and Verification      |
| Privacy                 | Compliance Mapping            |
| Oversight               | Human Review                  |

EAIES interpretation:

```text id="qeqcu9"
AI agents must produce traceable, reviewable, and evidence-based outputs. AI-generated work must not bypass human accountability.
```

---

## 20.2 AI Agent Governance Controls

EAIES AI agent controls include:

```text id="wpsgcd"
[ ] Inspect before change.
[ ] Minimal safe diff.
[ ] Evidence-based verification.
[ ] Explicit assumptions.
[ ] Risk classification.
[ ] Security review.
[ ] Secret protection.
[ ] Human approval for material risk.
[ ] Multi-agent handoff.
[ ] Independent verification.
```

---

# 21. Multi-Agent AI Engineering References

There is no single universal external standard for multi-agent coding-agent governance that fully covers enterprise engineering workflows.

EAIES therefore defines internal controls for:

```text id="656fbr"
[ ] Agent roles.
[ ] Agent authority.
[ ] Agent boundaries.
[ ] Agent handoff.
[ ] Independent verification.
[ ] Conflict resolution.
[ ] Final synthesis.
[ ] Human accountability.
[ ] Evidence preservation.
[ ] Auditability.
```

EAIES interpretation:

```text id="plwc5h"
Multi-agent workflows should be treated as governed engineering processes with explicit roles, evidence, and escalation.
```

---

# 22. EAIES-to-Reference Standards Matrix

| EAIES Volume                                  | Primary External Alignment                                          |
| --------------------------------------------- | ------------------------------------------------------------------- |
| Volume I — Governance                         | Risk management, cybersecurity governance, AI governance            |
| Volume II — Agent Operating System            | Secure development lifecycle, AI governance, verification practices |
| Volume III — Engineering                      | Software engineering lifecycle, testing, architecture governance    |
| Volume IV — Security, Risk & Compliance       | NIST SSDF, OWASP, ASVS, CIS, ISO security controls                  |
| Volume V — Operations                         | DevOps, SRE, ITSM, incident response                                |
| Volume VI — Templates, Checklists & Playbooks | Audit evidence, internal controls, change management                |
| Volume VII — Multi-Agent                      | AI governance, separation of duties, verification, auditability     |
| Appendix                                      | Terminology, reference mapping, prompt controls, audit guide        |

---

# 23. EAIES Control-to-Standard Mapping

## 23.1 Governance Controls

| EAIES Control              | Reference Alignment                           |
| -------------------------- | --------------------------------------------- |
| Risk classification        | ISO 31000, NIST RMF, cybersecurity governance |
| Engineering gates          | Change management, SDLC governance            |
| Decision authority         | Internal control, audit governance            |
| Exception handling         | Risk acceptance, compliance management        |
| Metrics and audit criteria | Internal control and audit evidence           |

---

## 23.2 Engineering Controls

| EAIES Control           | Reference Alignment                   |
| ----------------------- | ------------------------------------- |
| Inspect before change   | Secure SDLC, code review practice     |
| Minimal safe diff       | Change management, maintainability    |
| Architecture review     | Architecture governance, ADR practice |
| Testing standard        | Verification and validation practice  |
| Performance engineering | SRE, capacity management              |

---

## 23.3 Security Controls

| EAIES Control      | Reference Alignment                 |
| ------------------ | ----------------------------------- |
| Secure coding      | NIST SSDF, OWASP, ASVS              |
| OWASP checklist    | OWASP Top 10, ASVS                  |
| Secret management  | ISO security controls, CIS Controls |
| Compliance mapping | Internal control, audit evidence    |
| Dependency review  | SLSA, OpenSSF, SBOM practices       |

---

## 23.4 Operations Controls

| EAIES Control        | Reference Alignment                 |
| -------------------- | ----------------------------------- |
| Deployment safety    | DevOps, SRE, change management      |
| Observability        | SRE, monitoring, incident detection |
| Rollback plan        | Release management, resilience      |
| Incident response    | NIST incident response, ITSM        |
| Production readiness | Change control, operational risk    |

---

## 23.5 Multi-Agent Controls

| EAIES Control       | Reference Alignment                    |
| ------------------- | -------------------------------------- |
| Role separation     | Separation of duties, internal control |
| Handoff protocol    | Knowledge transfer, audit trail        |
| Verification agent  | Independent review, quality assurance  |
| Conflict resolution | Governance escalation                  |
| Human approval      | Accountability and risk acceptance     |

---

# 24. Compliance Mapping Rules

When mapping EAIES to an external standard, follow these rules.

```text id="uo2pi4"
[ ] Identify the exact external requirement.
[ ] Identify the EAIES control that supports it.
[ ] Identify the owner.
[ ] Identify evidence required.
[ ] Identify evidence actually available.
[ ] Identify gaps.
[ ] Identify residual risk.
[ ] Identify approval or exception.
[ ] Do not claim compliance without evidence.
```

---

# 25. Compliance Mapping Template

Use this template when mapping EAIES to an external standard.

```md id="rsx52g"
# Compliance Mapping Record

## External Standard

Name:
Version:
Requirement:
Requirement summary:

## EAIES Mapping

EAIES volume:
EAIES document:
EAIES section:
EAIES control:

## Evidence

Evidence required:
Evidence available:
Evidence location:
Evidence owner:
Evidence status:

## Gap Assessment

Gaps:
Risk:
Mitigation:
Exception required:

## Decision

Control status:
- Satisfied / Partially satisfied / Not satisfied / Not applicable / Not verified

Approval required:
Owner:
Review date:
```

---

# 26. Evidence Quality Requirements

Evidence used for external mapping SHOULD be:

```text id="o5ezq3"
[ ] Relevant.
[ ] Current.
[ ] Specific.
[ ] Traceable.
[ ] Reviewable.
[ ] Owned.
[ ] Accurate.
[ ] Not fabricated.
[ ] Not overstated.
[ ] Linked to actual control operation.
```

Weak evidence examples:

```text id="vhbddu"
Looks good.
Agent says secure.
Tests should pass.
Probably compliant.
No issue found.
```

Strong evidence examples:

```text id="pmvnf7"
CI job #1234 shows unit tests passing.
Security review record identifies authorization controls reviewed.
Production readiness checklist records rollback plan.
ADR records architecture decision and approval.
Secret scan result shows no committed secrets.
```

---

# 27. AI Agent Rules for Reference Standards

AI agents MUST follow these rules.

```text id="42x5ev"
[ ] Do not claim formal compliance unless evidence and authority exist.
[ ] Do not cite external standards from memory when current version matters.
[ ] Do not fabricate certification status.
[ ] Do not fabricate audit acceptance.
[ ] Do not treat EAIES mapping as legal compliance.
[ ] Do not ignore gaps.
[ ] Do not hide exceptions.
[ ] Do not overstate evidence.
[ ] Do not claim approval without approval record.
```

AI agents SHOULD:

```text id="4fg5ce"
[ ] Identify relevant reference standards.
[ ] Explain mapping limits.
[ ] Use official sources where current version matters.
[ ] Recommend compliance owner review.
[ ] Record evidence gaps.
[ ] Use EAIES compliance mapping template.
```

---

# 28. Reference Standards Review Process

Organizations SHOULD review this reference mapping periodically.

Review triggers include:

```text id="nd8waz"
[ ] External standard updated.
[ ] Audit finding received.
[ ] Security incident occurred.
[ ] New AI engineering workflow adopted.
[ ] New compliance obligation introduced.
[ ] New production environment introduced.
[ ] New cloud or supply chain risk identified.
[ ] Repeated agent misuse of compliance language observed.
```

---

# 29. Reference Standards Anti-Patterns

## 29.1 Compliance by Mention

Bad:

```text id="hx6y7f"
This follows OWASP.
```

Good:

```text id="4qg490"
This maps to OWASP access control concerns. Evidence: server-side authorization check added and denied-case test passed.
```

---

## 29.2 Certification Overclaim

Bad:

```text id="2q8h7t"
EAIES makes us ISO 27001 compliant.
```

Good:

```text id="95nbfm"
EAIES can support evidence for selected ISO-style controls, but formal ISO compliance requires organization-specific audit and certification.
```

---

## 29.3 Outdated Reference

Bad:

```text id="qz2g9x"
Use old standard version without checking whether it remains current.
```

Good:

```text id="gpm6ej"
Check official source and record the version used in compliance mapping.
```

---

## 29.4 Evidence Inflation

Bad:

```text id="gb22bm"
Unit tests passed, therefore secure development standard satisfied.
```

Good:

```text id="4w4omd"
Unit tests support functional verification. Secure development mapping also requires security review, dependency review, secret handling, and evidence.
```

---

## 29.5 AI Compliance Fabrication

Bad:

```text id="lyashc"
AI agent states compliance approval was granted.
```

Good:

```text id="5v4sjs"
AI agent states compliance approval is required and no approval evidence was provided.
```

---

# 30. Example Mapping

## 30.1 Example — Authorization Fix to OWASP / ASVS

```md id="cu2f6e"
# Compliance Mapping Record

## External Standard

Name:
- OWASP / ASVS-style access control requirements

Requirement summary:
- Access to protected resources must be enforced server-side.

## EAIES Mapping

EAIES volume:
- Volume IV — Security, Risk & Compliance

EAIES document:
- 01-Secure-Coding.md
- 02-OWASP-Checklist.md

EAIES control:
- Authorization must be enforced server-side.
- Authorization denied tests should be added where practical.

## Evidence

Evidence required:
- Changed authorization code
- Denied-case test
- Allowed-case test
- Security review record

Evidence available:
- `src/routes/adminReports.ts`
- `tests/auth.test.ts`
- `npm test -- auth` result

Evidence status:
- Partially satisfied

## Gap Assessment

Gaps:
- Full access control audit not performed.
- Staging validation not performed.

Risk:
- Similar issue may exist in other endpoints.

Mitigation:
- Schedule broader authorization audit.

## Decision

Control status:
- Partially satisfied

Approval required:
- Security reviewer before production deployment
```

---

## 30.2 Example — Production Release to DevOps / SRE Controls

```md id="fhny5l"
# Compliance Mapping Record

## External Standard

Name:
- DevOps / SRE operational readiness practices

Requirement summary:
- Changes should be deployable, observable, reversible, and supportable.

## EAIES Mapping

EAIES volume:
- Volume V — Operations

EAIES document:
- 01-Deployment-Safety.md
- 02-Observability.md
- 03-Rollback-Plan.md

EAIES control:
- Deployment plan, observability review, rollback plan, and post-deployment verification.

## Evidence

Evidence required:
- Deployment plan
- Dashboard or metrics
- Rollback method
- Post-deployment smoke test
- Release owner approval

Evidence available:
- Production readiness checklist draft

Evidence status:
- Partially satisfied

## Gap Assessment

Gaps:
- Rollback trigger not defined.
- Dashboard not identified.

Risk:
- Failure may not be detected quickly.

Mitigation:
- Define failure indicators and rollback trigger before release.

## Decision

Control status:
- Not ready until gaps are resolved
```

---

## 30.3 Example — AI Agent Workflow to AI Governance

```md id="ej39ja"
# Compliance Mapping Record

## External Standard

Name:
- AI governance and AI risk management principles

Requirement summary:
- AI-assisted workflows should be accountable, traceable, monitored, and risk-managed.

## EAIES Mapping

EAIES volume:
- Volume II — Agent Operating System
- Volume VII — Multi-Agent

EAIES control:
- Inspect before change
- Evidence-based verification
- Agent role separation
- Human approval for material risk

## Evidence

Evidence required:
- Agent final report
- Handoff record
- Verification report
- Human approval where required

Evidence available:
- Final report
- Verification report

Evidence status:
- Partially satisfied

## Gap Assessment

Gaps:
- Human approval missing for high-risk production release.

Risk:
- AI workflow may exceed authority.

Mitigation:
- Require accountable human approval before deployment.

## Decision

Control status:
- Partially satisfied
```

---

# 31. Metrics

Organizations SHOULD track:

* number of EAIES controls mapped to external standards
* number of mapped controls with evidence
* number of partially mapped controls
* number of unmapped requirements
* number of unsupported compliance claims
* number of outdated standard references
* number of audit findings linked to missing evidence
* number of exceptions and waivers
* time to produce compliance evidence
* AI-generated compliance statement correction rate
* high-risk changes with required evidence mapping
* production releases with readiness evidence

---

# 32. Audit Criteria

An auditor SHOULD be able to confirm:

* external standard was identified
* version or reference source was recorded where relevant
* EAIES control mapping exists
* evidence is linked to actual control operation
* gaps are documented
* residual risk is recorded
* approval or exception is recorded where required
* compliance was not overclaimed
* AI agent did not fabricate evidence
* AI agent did not fabricate approval
* mapping was reviewed by appropriate owner

---

# 33. Relationship to Other EAIES Documents

This document supports all EAIES volumes:

```text id="701n6b"
Volume-I-Governance/
Volume-II-Agent-Operating-System/
Volume-III-Engineering/
Volume-IV-Security-Risk-Compliance/
Volume-V-Operations/
Volume-VI-Templates-Checklists-Playbooks/
Volume-VII-Multi-Agent/
```

It directly supports:

```text id="hbf1xt"
Volume-IV-Security-Risk-Compliance/04-Compliance-Mapping.md
Volume-VI-Templates-Checklists-Playbooks/01-Final-Report-Template.md
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
Appendix/Audit-Guide.md
```

It follows:

```text id="2fp5cs"
Appendix/Glossary.md
```

It is followed by:

```text id="i76udn"
Appendix/Prompt-Standard.md
Appendix/Audit-Guide.md
```

---

# 34. Summary

The Reference Standards appendix maps EAIES v3.0 to recognized external standards and practices across secure development, application security, software supply chain security, engineering lifecycle, operations, risk, audit, privacy, cloud security, and AI governance.

The essential rules are:

```text id="8c4m3t"
Map controls carefully.
Use official references when version matters.
Record evidence.
Disclose gaps.
Do not overclaim compliance.
Do not fabricate approval.
Do not treat EAIES as certification.
Escalate formal compliance to authorized owners.
```

EAIES helps organizations operationalize good engineering and security practices for AI-assisted software development.

Formal compliance still requires proper evidence, review, ownership, and audit.

---

# 35. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 36. Next Document

Continue with:

```text id="w92j5b"
Appendix/Prompt-Standard.md
```

This next document defines the standard prompt structure, prompt quality rules, safety constraints, evidence requirements, and anti-patterns for using AI Coding Agents under EAIES v3.0.
