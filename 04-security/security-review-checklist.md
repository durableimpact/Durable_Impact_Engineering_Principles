# Security Review Checklist

**Document ID:** DI-SEC-REVIEW-001  
**Document Owner:** Chief Technology Officer (CTO)  
**Approving Authority:** Chief Technology Officer / Authorized Delegate  
**Version:** 1.0  
**Status:** Draft for Approval  
**Classification:** Internal  
**Review Cycle:** Annually, or following material changes to the security framework  
**Parent Policy:** `01-governance/engineering-policy.md`

---

## 1. Purpose

This checklist provides a structured method for reviewing the security posture of applications, infrastructure, integrations, and technology systems under Durable Impact's responsibility.

It supports security assessments during:

- Architecture and design reviews.
- Development and implementation reviews.
- Pre-release security verification.
- Material system changes.
- Periodic security assessments.
- Production security reviews.
- Third-party technology assessments.

Its purpose is to help reviewers determine whether relevant security requirements have been implemented, whether sufficient evidence exists, and whether identified risks have been appropriately addressed.

This checklist is an assessment aid. It does not replace the detailed requirements established by the engineering and security standards.

## 2. Scope and Application

This checklist applies to:

- Web, mobile, desktop, and backend applications.
- APIs and external integrations.
- Databases and data-processing systems.
- Cloud and infrastructure environments.
- Identity and access-management mechanisms.
- Development and deployment pipelines.
- Third-party systems and services where relevant.

The checklist must be tailored to the system under review.

Not every control applies to every system. Reviewers must assess applicability based on:

- System classification.
- Architecture and technology.
- Data sensitivity.
- Exposure and accessibility.
- Business functionality.
- Threat model and identified risks.
- Applicable legal and contractual requirements.

For web application verification, OWASP Application Security Verification Standard (ASVS) should be used as a technical reference where appropriate.

The applicable ASVS version and verification level should be identified in the review record. The current stable reference identified for this document is ASVS 5.0.0.

## 3. Review Status Definitions

Each applicable checklist item must receive one of the following statuses:

| Status                   | Meaning                                                                                              |
| ------------------------ | ---------------------------------------------------------------------------------------------------- |
| **Pass**                 | The requirement is implemented and sufficient evidence supports the conclusion.                      |
| **Fail**                 | The requirement is not implemented, is ineffective, or does not meet the applicable standard.        |
| **Partial**              | Some elements are implemented, but the requirement is not fully satisfied.                           |
| **Not Applicable (N/A)** | The requirement does not apply to the system, with a documented justification where material.        |
| **Not Verified (N/V)**   | The reviewer could not obtain sufficient evidence to establish whether the requirement is satisfied. |

A requirement must not be marked Pass merely because its implementation is claimed by a developer, vendor, or system owner.

Where verification is necessary, reviewers should examine implementation evidence, configuration, documentation, test results, logs, or other appropriate artifacts.

A Not Verified result must not be interpreted as evidence that the control is effective.

## 4. Review Information

Complete the following information before conducting the review.

| Field                 | Details                                                            |
| --------------------- | ------------------------------------------------------------------ |
| Review Reference      | Unique assessment identifier                                       |
| System / Application  | Name of the system under review                                    |
| System Owner          | Responsible system or business owner                               |
| Technical Lead        | Responsible technical authority                                    |
| Reviewer(s)           | Individuals conducting the assessment                              |
| Review Date           | Date of assessment                                                 |
| Review Type           | Architecture / Development / Release / Periodic / Incident / Other |
| System Classification | Tier 1 / Tier 2 / Tier 3                                           |
| Environment           | Development / Testing / Staging / Production / Other               |
| Technology Stack      | Relevant application and infrastructure technologies               |
| Data Classification   | Relevant data categories and sensitivity                           |
| Assessment Scope      | Components and boundaries covered                                  |
| Reference Standards   | Applicable internal and external standards                         |
| Previous Review       | Reference to the previous assessment, if applicable                |

## 5. Security Review Checklist

### 5.1 Governance and Security Ownership

| ID     | Review Question                                                                  | Expected Evidence                                       |
| ------ | -------------------------------------------------------------------------------- | ------------------------------------------------------- |
| GOV-01 | Is the system assigned an accountable owner?                                     | System register or ownership record.                    |
| GOV-02 | Has the system been classified according to the project classification standard? | Classification record and rationale.                    |
| GOV-03 | Are security responsibilities assigned to appropriate personnel?                 | Project roles or responsibility records.                |
| GOV-04 | Are applicable security requirements identified and documented?                  | Requirements and security documentation.                |
| GOV-05 | Have relevant security risks and exceptions been recorded?                       | Risk register and approved exception records.           |
| GOV-06 | Are applicable third-party security responsibilities understood?                 | Contracts, service agreements, or provider assessments. |

### 5.2 Architecture and Threat Management

| ID     | Review Question                                                                           | Expected Evidence                                  |
| ------ | ----------------------------------------------------------------------------------------- | -------------------------------------------------- |
| ARC-01 | Is the system architecture documented sufficiently to understand its security boundaries? | Architecture diagrams and technical documentation. |
| ARC-02 | Have trust boundaries and external interfaces been identified?                            | Architecture diagrams and data-flow documentation. |
| ARC-03 | Have material threats and attack scenarios been assessed?                                 | Threat model or documented security assessment.    |
| ARC-04 | Are identified security threats linked to mitigations or treatment decisions?             | Threat register, remediation tasks, or ADRs.       |
| ARC-05 | Have architecture decisions with significant security consequences been documented?       | Architecture Decision Records.                     |
| ARC-06 | Have external dependencies and integration risks been assessed?                           | Dependency inventory and integration assessments.  |
| ARC-07 | Are unnecessary components, interfaces, and services excluded or disabled?                | Architecture and configuration review.             |
| ARC-08 | Have material architectural changes triggered appropriate security reassessment?          | Change records and updated assessments.            |

### 5.3 Identity and Access Management

| ID     | Review Question                                                                                         | Expected Evidence                                    |
| ------ | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| IAM-01 | Are users and service identities uniquely identifiable where required?                                  | Identity configuration and account records.          |
| IAM-02 | Are authentication mechanisms appropriate to the system's risk?                                         | Authentication design and test results.              |
| IAM-03 | Is multi-factor authentication implemented for privileged or otherwise high-risk access where required? | Identity-provider configuration and access policies. |
| IAM-04 | Are authorization decisions enforced server-side or at the appropriate trusted enforcement point?       | Code review and authorization tests.                 |
| IAM-05 | Are access permissions based on least privilege and defined responsibilities?                           | Role and permission definitions.                     |
| IAM-06 | Are privileged accounts appropriately restricted and protected?                                         | Privileged access configuration.                     |
| IAM-07 | Are account provisioning, modification, suspension, and revocation controlled?                          | Account lifecycle procedures and records.            |
| IAM-08 | Are session management and token-handling mechanisms secure?                                            | Configuration and session-security tests.            |
| IAM-09 | Are service accounts and machine identities protected against unauthorized use?                         | Service identity inventory and credential controls.  |
| IAM-10 | Are access rights reviewed at appropriate intervals and after relevant personnel or role changes?       | Access review records.                               |

### 5.4 Application Security

| ID     | Review Question                                                                                                | Expected Evidence                                  |
| ------ | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| APP-01 | Is input validated according to expected data types, formats, and business rules?                              | Source code and validation tests.                  |
| APP-02 | Are database queries and other interpreters protected against injection?                                       | Code review and security testing.                  |
| APP-03 | Is output encoded appropriately for its execution context?                                                     | Source code and XSS testing.                       |
| APP-04 | Are file uploads and downloads appropriately validated and controlled?                                         | Upload configuration and security tests.           |
| APP-05 | Are sensitive operations protected against unauthorized invocation?                                            | Authorization tests and workflow review.           |
| APP-06 | Are business logic and transaction workflows protected against manipulation?                                   | Abuse-case analysis and functional security tests. |
| APP-07 | Are application errors handled without exposing sensitive internal information?                                | Error-handling implementation and test results.    |
| APP-08 | Are security-relevant browser protections configured where applicable?                                         | Security headers and browser-security tests.       |
| APP-09 | Are APIs protected against unauthorized access and object-level authorization failures?                        | API authorization tests.                           |
| APP-10 | Are rate limits or abuse-prevention mechanisms applied to relevant endpoints and operations?                   | API configuration and abuse testing.               |
| APP-11 | Are redirects, cross-origin requests, and external resource loading appropriately restricted?                  | Application and browser configuration.             |
| APP-12 | Are sensitive application operations protected against replay, duplication, or race conditions where relevant? | Transaction design and testing.                    |

### 5.5 Data Protection and Privacy

| ID     | Review Question                                                                              | Expected Evidence                                           |
| ------ | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| DAT-01 | Are data categories and sensitivity levels identified?                                       | Data inventory and classification records.                  |
| DAT-02 | Is personal information collected and processed for defined, legitimate purposes?            | Requirements, privacy documentation, and data-flow records. |
| DAT-03 | Is data collection limited to what is necessary?                                             | Data model and collection forms.                            |
| DAT-04 | Are sensitive data stores and transmission channels appropriately protected?                 | Encryption configuration and transport-security tests.      |
| DAT-05 | Is access to sensitive information restricted to authorized identities?                      | Access-control configuration and test results.              |
| DAT-06 | Are sensitive values excluded from unnecessary logs, error messages, and analytics?          | Logging configuration and sample records.                   |
| DAT-07 | Are non-production environments protected against inappropriate exposure of production data? | Environment configuration and test-data practices.          |
| DAT-08 | Are retention, deletion, and disposal requirements defined and implemented?                  | Retention policy and deletion procedures.                   |
| DAT-09 | Are third-party data disclosures and cross-border transfers assessed where applicable?       | Provider agreements and transfer assessments.               |
| DAT-10 | Are relevant privacy rights and requests supported through appropriate procedures?           | Data subject request process and operational records.       |
| DAT-11 | Are backup copies and exported data protected appropriately?                                 | Backup configuration and access controls.                   |

### 5.6 Database and Storage Security

| ID    | Review Question                                                                              | Expected Evidence                                |
| ----- | -------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| DB-01 | Are database accounts and privileges appropriately restricted?                               | Database roles and permissions.                  |
| DB-02 | Are credentials and database connection details protected?                                   | Secret-management configuration.                 |
| DB-03 | Are database operations protected against injection and unauthorized manipulation?           | Query implementation and security tests.         |
| DB-04 | Are transactional operations used where necessary to preserve data integrity?                | Transaction design and test results.             |
| DB-05 | Are critical data modifications attributable and auditable where required?                   | Audit records and database controls.             |
| DB-06 | Are database services and storage systems appropriately isolated from unauthorized networks? | Network configuration and access rules.          |
| DB-07 | Are schema changes and migrations controlled and reviewed?                                   | Migration history and deployment records.        |
| DB-08 | Are backup and recovery arrangements appropriate to the system's risk?                       | Backup configuration and recovery test evidence. |

### 5.7 Infrastructure and Environment Security

| ID     | Review Question                                                                             | Expected Evidence                                            |
| ------ | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| INF-01 | Are infrastructure assets and relevant technology components identified?                    | Asset inventory.                                             |
| INF-02 | Are operating systems and infrastructure components supported and appropriately maintained? | Version inventory and update records.                        |
| INF-03 | Are unnecessary services, ports, and administrative interfaces disabled or restricted?      | Configuration and network assessment.                        |
| INF-04 | Are network boundaries and communication paths appropriately controlled?                    | Network diagrams and access rules.                           |
| INF-05 | Are development, testing, staging, and production environments appropriately separated?     | Environment architecture and configuration.                  |
| INF-06 | Are administrative and remote-access mechanisms appropriately secured?                      | Access configuration and authentication evidence.            |
| INF-07 | Are cloud and hosting security responsibilities understood and assigned?                    | Shared-responsibility assessment and provider documentation. |
| INF-08 | Are infrastructure configurations reviewed for known security weaknesses?                   | Hardening records and configuration assessment results.      |
| INF-09 | Are secrets and cryptographic keys protected and managed appropriately?                     | Secret-management and key-management configuration.          |
| INF-10 | Are infrastructure changes controlled and traceable?                                        | Change records and infrastructure deployment history.        |
| INF-11 | Are relevant infrastructure security events monitored?                                      | Logging and monitoring configuration.                        |

### 5.8 Secure Development and Supply Chain

| ID    | Review Question                                                                                | Expected Evidence                                 |
| ----- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| SD-01 | Are source code repositories and development systems access-controlled?                        | Repository permissions and access records.        |
| SD-02 | Are code changes reviewed according to the applicable development standards?                   | Pull requests or code review records.             |
| SD-03 | Are secure coding requirements applied to relevant components?                                 | Code review and security test evidence.           |
| SD-04 | Are dependencies inventoried and assessed for known vulnerabilities?                           | Dependency scan or software inventory.            |
| SD-05 | Are unmaintained or unsupported dependencies identified and addressed?                         | Dependency maintenance records.                   |
| SD-06 | Are secrets and credentials prevented from being committed to source control?                  | Secret-scanning results and repository controls.  |
| SD-07 | Are build and deployment processes protected against unauthorized modification?                | CI/CD permissions and pipeline configuration.     |
| SD-08 | Are build artifacts and deployment sources sufficiently traceable?                             | Build records and artifact provenance.            |
| SD-09 | Are third-party libraries and external components obtained from trustworthy sources?           | Dependency configuration and source verification. |
| SD-10 | Are security tests incorporated into the development and delivery lifecycle where appropriate? | CI/CD configuration and test reports.             |

### 5.9 Logging, Monitoring, and Incident Preparedness

| ID     | Review Question                                                                                         | Expected Evidence                               |
| ------ | ------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| LOG-01 | Are relevant security events recorded?                                                                  | Logging configuration and sample records.       |
| LOG-02 | Can security-relevant actions be attributed to identifiable users or service identities where required? | Audit records and identity correlation.         |
| LOG-03 | Are logs protected against unauthorized access and modification?                                        | Logging permissions and storage configuration.  |
| LOG-04 | Are logs monitored or reviewed for relevant security indicators?                                        | Monitoring rules and review records.            |
| LOG-05 | Are alerts defined for material security events?                                                        | Alert configuration and notification tests.     |
| LOG-06 | Are incident reporting and escalation procedures documented?                                            | Incident-management procedure.                  |
| LOG-07 | Can relevant security evidence be preserved during an incident?                                         | Evidence-handling and log-retention procedures. |
| LOG-08 | Are incident response and recovery responsibilities assigned?                                           | Incident response arrangements.                 |

### 5.10 Vulnerability Management and Security Testing

| ID     | Review Question                                                                    | Expected Evidence                                              |
| ------ | ---------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| VUL-01 | Have relevant vulnerability assessments been performed?                            | Security scan or assessment reports.                           |
| VUL-02 | Have findings been validated and prioritized according to risk?                    | Vulnerability records and risk assessments.                    |
| VUL-03 | Are critical and high-priority vulnerabilities addressed or formally escalated?    | Remediation records and exception approvals.                   |
| VUL-04 | Have security fixes been verified after implementation?                            | Retest results or verification evidence.                       |
| VUL-05 | Have relevant application security tests been performed?                           | SAST, DAST, SCA, manual testing, or other appropriate reports. |
| VUL-06 | Has penetration testing been considered where justified by system risk?            | Security assessment decision or penetration-test report.       |
| VUL-07 | Are unsupported or end-of-life components identified and addressed?                | Asset and dependency inventory.                                |
| VUL-08 | Are vulnerability exceptions documented and approved through the proper authority? | Approved exception records.                                    |

### 5.11 Availability, Resilience, and Recovery

| ID     | Review Question                                                                            | Expected Evidence                            |
| ------ | ------------------------------------------------------------------------------------------ | -------------------------------------------- |
| RES-01 | Have availability and resilience requirements been identified?                             | Requirements and architecture documentation. |
| RES-02 | Are critical services protected against foreseeable resource exhaustion or abuse?          | Capacity controls and testing.               |
| RES-03 | Are backup arrangements appropriate to the criticality of the system?                      | Backup policy and execution records.         |
| RES-04 | Has restoration or recovery been tested where required?                                    | Recovery test results.                       |
| RES-05 | Are critical dependencies and failure scenarios understood?                                | Architecture and continuity assessments.     |
| RES-06 | Are security incidents and service disruptions covered by appropriate response procedures? | Incident and continuity plans.               |
| RES-07 | Are recovery objectives defined where required by business impact?                         | Approved recovery objectives.                |

### 5.12 Release and Production Readiness

| ID     | Review Question                                                                                     | Expected Evidence                                        |
| ------ | --------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| REL-01 | Have applicable security requirements been verified before release?                                 | Security verification results.                           |
| REL-02 | Have unresolved security findings been reviewed and appropriately treated?                          | Vulnerability and risk records.                          |
| REL-03 | Have required architecture, security, and quality approvals been obtained?                          | Approval records.                                        |
| REL-04 | Are production secrets and environment-specific configurations handled securely?                    | Deployment configuration and secret-management evidence. |
| REL-05 | Are production access permissions restricted to authorized personnel?                               | Production access records.                               |
| REL-06 | Are deployment and rollback or recovery arrangements appropriate?                                   | Deployment and recovery procedures.                      |
| REL-07 | Are monitoring and incident response mechanisms ready for production operation?                     | Operational readiness evidence.                          |
| REL-08 | Has production authorization been granted by the correct authority for the system's classification? | Release authorization record.                            |
| REL-09 | Are relevant security decisions and release evidence retained?                                      | Release records and documentation.                       |

## 6. Review Depth by System Classification

The checklist must be applied according to the system's classification.

| Classification         | Minimum review expectations                                                                                                                                                                                        |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Tier 1 — Standard**  | Focused review of applicable controls, secure implementation, access, data handling, vulnerabilities, and release readiness.                                                                                       |
| **Tier 2 — Sensitive** | Documented review covering relevant architecture, identity, data protection, application security, infrastructure, vulnerability management, and operational controls. Evidence must support material conclusions. |
| **Tier 3 — Critical**  | Comprehensive security assessment covering relevant checklist domains, threat-model validation, appropriate security testing, independent review, remediation verification, and explicit CTO oversight.            |

These are minimum review expectations, not restrictions on performing additional assessments.

A lower-tier system may require enhanced review where its actual exposure or risk warrants it.

## 7. Findings and Risk Classification

Every material finding must be documented and assigned an appropriate priority.

Findings should be classified using the following categories:

| Priority        | Description                                                                                                                                    | Expected response                                                                                                                                                    |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Critical**    | A condition presenting an immediate or unacceptable risk of severe compromise, major data exposure, or loss of control over a critical system. | Immediate escalation. Release or continued operation must be blocked or restricted unless an authorized emergency risk decision is made under applicable governance. |
| **High**        | A significant security weakness with a credible path to material compromise or business impact.                                                | Expedited remediation or approved risk treatment before release, as appropriate to the exposure.                                                                     |
| **Medium**      | A meaningful weakness requiring corrective action but not presenting an immediate unacceptable risk under current conditions.                  | Assigned remediation with an approved target date.                                                                                                                   |
| **Low**         | A limited security weakness or improvement opportunity.                                                                                        | Planned corrective action or documented treatment.                                                                                                                   |
| **Observation** | A concern, design improvement, or control maturity opportunity without an established material security weakness.                              | Review and address where appropriate.                                                                                                                                |

Finding priority must consider actual risk, not simply the technical severity of an individual test result.

A finding must not be downgraded solely to facilitate release approval.

## 8. Findings Register

All material findings must be recorded in a findings register.

The following fields should be captured:

| Field               | Description                                                     |
| ------------------- | --------------------------------------------------------------- |
| Finding ID          | Unique identifier.                                              |
| Checklist Reference | Related checklist item or requirement.                          |
| Description         | Clear explanation of the identified condition.                  |
| Affected Asset      | Application, service, infrastructure, or component.             |
| Evidence            | Relevant test results, configuration, records, or observations. |
| Priority            | Critical / High / Medium / Low / Observation.                   |
| Risk and Impact     | Potential security and business consequences.                   |
| Recommendation      | Proposed corrective or risk-reduction action.                   |
| Owner               | Person accountable for addressing the finding.                  |
| Target Date         | Agreed remediation or review date.                              |
| Status              | Open / In Progress / Remediated / Accepted / Closed.            |
| Verification        | Evidence and outcome of remediation verification.               |
| Exception Reference | Approved exception identifier, where applicable.                |

A finding must not be closed merely because a corrective action has been planned or implemented. Closure requires appropriate verification or an explicitly authorized alternative treatment decision.

## 9. Review Outcome

At the conclusion of the assessment, the reviewer must issue one of the following outcomes:

### 9.1 Approved

The applicable security requirements have been sufficiently verified, and no unresolved unacceptable security risks prevent progression.

### 9.2 Approved with Conditions

The system may progress subject to clearly documented conditions, assigned owners, target dates, and appropriate approval authority.

Conditions must not be used to bypass mandatory security or legal requirements.

### 9.3 Remediation Required

Material security weaknesses require correction and verification before the relevant approval can be granted.

### 9.4 Rejected

The system or proposed change presents unacceptable security risks or fails mandatory requirements that cannot be appropriately resolved under the current proposal.

### 9.5 Further Assessment Required

Available evidence is insufficient to reach a defensible conclusion. Additional testing, documentation, or independent review is required.

The review outcome is a security assessment recommendation. It does not independently replace architecture approval, release readiness, or production authorization.

## 10. Review Approval and Authority

Review and approval must follow the established engineering governance and project classification requirements.

| Classification         | Review and approval expectations                                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Tier 1 — Standard**  | Technical Lead or formally delegated authority.                                                                          |
| **Tier 2 — Sensitive** | Technical Lead and appropriate security review; CTO involvement for material risks or decisions requiring CTO authority. |
| **Tier 3 — Critical**  | Explicit CTO oversight and authorization, supported by appropriate technical and independent security review.            |

The CTO retains authority to block a release or require additional review where unacceptable security risk exists.

The individual responsible for implementing a security control should not be the sole reviewer of its effectiveness where independent verification is warranted.

## 11. Evidence and Recordkeeping

Security review evidence must be sufficient to demonstrate what was assessed, how conclusions were reached, and what corrective actions were required.

Relevant evidence may include:

- Architecture and data-flow diagrams.
- Threat models.
- Security requirements.
- Code review records.
- Automated security test results.
- Manual security assessment reports.
- Configuration and access-control records.
- Vulnerability reports.
- Remediation and verification evidence.
- Approved risk exceptions.
- Release and production authorization records.

Evidence must be stored in an appropriate controlled location and protected against unauthorized access or modification.

Security review records may contain sensitive technical information. Access must therefore be restricted according to their classification and operational sensitivity.

## 12. Limitations and Proper Use

This checklist is not:

- A guarantee that a system is secure.
- A substitute for penetration testing or specialized security assessments.
- A replacement for the detailed requirements of internal security standards.
- A complete reproduction of OWASP ASVS or another external standard.
- A certification or compliance declaration.
- An automatic release authorization.

A completed checklist provides structured evidence of a review performed within a defined scope and at a particular point in time.

Security assurance depends on the quality of the assessment, the relevance of the evidence, the effectiveness of controls, and the continued maintenance of the system.

## 13. Related Documents

This checklist must be used alongside:

- `01-governance/engineering-policy.md`
- `01-governance/engineering-governance.md`
- `01-governance/project-classification.md`
- `01-governance/exception-management.md`
- `02-development-lifecycle/architecture-approval.md`
- `02-development-lifecycle/definition-of-done.md`
- `02-development-lifecycle/release-management.md`
- `03-architecture/architecture-principles.md`
- `03-architecture/application-structure.md`
- `03-architecture/database-standards.md`
- `03-architecture/api-standards.md`
- `04-security/security-governance.md`
- `04-security/secure-coding.md`
- `04-security/application-security.md`
- `04-security/identity-and-access-management.md`
- `04-security/data-protection.md`
- `04-security/infrastructure-security.md`
- `04-security/threat-modeling.md`
- `04-security/vulnerability-management.md`
- `06-devops/cicd-standards.md`
- `06-devops/infrastructure-standards.md`
- `07-production-operations/production-readiness.md`
- `07-production-operations/logging-and-observability.md`
- `07-production-operations/incident-management.md`
- `07-production-operations/backup-and-recovery.md`

## 14. Document Control and Approval

This document is maintained in the Durable Impact Engineering repository. Changes must be reviewed and approved by the appropriate authority before becoming effective.

### Revision History

| Version | Date | Description | Status |
| ------- | ---- | ----------- | ------ |

| 1.0
