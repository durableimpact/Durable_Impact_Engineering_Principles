# Threat Modeling Standard

**Document ID:** DI-SEC-THREAT-001  
**Document Owner:** Chief Technology Officer (CTO)  
**Approving Authority:** Chief Technology Officer / Authorized Delegate  
**Version:** 1.0  
**Status:** Draft for Approval  
**Classification:** Internal  
**Review Cycle:** Annually, or following material changes to threat exposure, architecture, or security requirements  
**Parent Policy:** `01-governance/engineering-policy.md`

---

## 1. Purpose

This standard establishes how security threats must be identified, analyzed, evaluated, and addressed during the design, development, and maintenance of Durable Impact's software systems.

Threat modeling is a structured process for understanding how a system could be attacked or misused, what assets and operations could be affected, and which safeguards are necessary to reduce unacceptable risks.

Its objectives are to:

- Identify security threats before they become vulnerabilities or incidents.
- Understand system attack surfaces, trust boundaries, and data flows.
- Evaluate realistic attack scenarios and their potential consequences.
- Identify appropriate preventive, detective, and corrective controls.
- Support informed architecture and security decisions.
- Maintain traceability between identified threats, mitigations, and residual risks.

Threat modeling is a preventive security engineering activity. It complements, but does not replace, secure coding, vulnerability assessment, penetration testing, security reviews, or operational monitoring.

## 2. Scope

This standard applies to:

- New software applications and digital products.
- Material changes to existing application architecture.
- APIs, integrations, and external interfaces.
- Authentication, authorization, and identity-management mechanisms.
- Systems processing sensitive, confidential, financial, or personal information.
- Cloud infrastructure, networks, containers, and deployment platforms where their design introduces material security risks.
- Third-party services and components that introduce significant trust or dependency relationships.
- High-impact background processes, automated workflows, and privileged operations.

Threat modeling must be proportionate to the system's classification, complexity, exposure, and potential impact.

## 3. Reference Methodologies and Standards

Threat-modeling activities should draw on established methodologies and security references.

| Reference             | Application                                                                                   |
| --------------------- | --------------------------------------------------------------------------------------------- |
| Microsoft STRIDE      | Structured categorization of threats affecting system components and interactions.            |
| OWASP Threat Modeling | Practical guidance for application threat modeling, attack surfaces, and security analysis.   |
| NIST SP 800-154       | Data-centric threat-modeling concepts and methodology.                                        |
| MITRE ATT&CK          | Adversary tactics and techniques for developing realistic attack scenarios.                   |
| ISO/IEC 27005         | Information security risk assessment and treatment guidance.                                  |
| NIST SP 800-30 Rev. 1 | Risk assessment methodology and analysis of threats, vulnerabilities, likelihood, and impact. |

These references provide recognized methods and guidance. Their inclusion does not imply that Durable Impact is certified against or has formally adopted every control in them.

The methodology selected for an assessment must be appropriate to the system and sufficiently documented to support review and repeatability.

## 4. Threat Modeling Principles

Threat modeling must follow these principles:

1. **System-specific analysis:** Threats must be evaluated against the actual architecture, data, functionality, and operational context.
2. **Risk-based depth:** Analysis must reflect the system's classification and potential consequences of compromise.
3. **Explicit trust boundaries:** Interactions between users, components, services, and external systems must be examined.
4. **Realistic attack scenarios:** Threats must be grounded in plausible attack paths rather than speculative lists of every imaginable weakness.
5. **Security by design:** Mitigations should be incorporated into architecture and requirements before implementation wherever practical.
6. **Traceability:** Material threats must be linked to controls, owners, and treatment decisions.
7. **Continuous reassessment:** Threat models must evolve when systems, dependencies, or threat conditions materially change.
8. **Documented residual risk:** Threats that cannot be fully mitigated must be evaluated and handled through the established risk-management process.

## 5. When Threat Modeling Is Required

Threat modeling must be considered during project discovery and architecture design.

A documented threat model is required for:

- Tier 3 — Critical systems.
- Applications processing highly sensitive information or performing high-impact operations.
- Systems with significant public exposure or privileged administrative functionality.
- Systems introducing new authentication, authorization, payment, or identity mechanisms.
- Significant integrations involving sensitive information or external trust boundaries.
- Material architecture changes that introduce new attack surfaces or substantially alter existing security assumptions.
- Systems identified by the CTO as requiring enhanced security assessment.

For Tier 2 systems, threat modeling must be performed where the system's functionality, exposure, data sensitivity, or dependencies introduce material threats. The decision to use a formal or lightweight assessment must be documented.

For Tier 1 systems, threat modeling may be lightweight or incorporated into architecture and security reviews unless specific threats justify a more formal assessment.

A system's classification does not prevent additional threat modeling where its actual risk warrants it.

## 6. Responsibilities

### 6.1 Chief Technology Officer

The CTO oversees the threat-modeling framework and ensures that significant security threats receive appropriate attention.

Responsibilities include:

- Determining when enhanced threat modeling is required.
- Reviewing material threat assessments and significant residual risks.
- Ensuring critical threats are escalated.
- Approving security decisions within the CTO's authority.
- Ensuring threat-modeling findings influence architecture and release decisions.

### 6.2 Technical Lead or System Owner

The Technical Lead or System Owner coordinates threat modeling for the relevant system.

Responsibilities include:

- Providing accurate architecture and data-flow information.
- Identifying system components and trust boundaries.
- Coordinating threat identification and analysis.
- Ensuring mitigations are assigned and tracked.
- Updating the threat model when material changes occur.

### 6.3 Developers and Technical Contributors

Developers and technical contributors participate by identifying implementation-level threats and evaluating proposed mitigations.

They must:

- Explain relevant application behavior and dependencies.
- Identify security-sensitive operations and data flows.
- Assess potential abuse of functionality.
- Implement approved mitigations.
- Report newly identified threats.

### 6.4 Security Reviewers

Where a designated Security Reviewer or independent reviewer is available, that person should challenge assumptions, evaluate threat coverage, and review material mitigations.

For Tier 3 systems, the review must provide appropriate independence from the original design and implementation decisions.

A dedicated security team is not required for the framework to operate. Responsibilities may be assigned to competent personnel, while preserving independent review where the risk warrants it.

## 7. Threat Modeling Process

Threat modeling must follow a structured process. The depth and documentation may vary, but material assessments must address the following stages.

### 7.1 Define the System and Assessment Scope

The assessment must establish:

- The system or component being analyzed.
- Its business purpose and critical functionality.
- Its classification and relevant data sensitivity.
- The boundaries of the assessment.
- The principal users and other interacting entities.
- Relevant infrastructure, integrations, and dependencies.
- Assumptions, exclusions, and known limitations.

The assessment must distinguish between components controlled by Durable Impact and those operated by external parties.

### 7.2 Identify Assets and Security Objectives

Identify the information, functionality, and resources requiring protection.

Assets may include:

- Personal and confidential information.
- Credentials, authentication tokens, and cryptographic keys.
- Financial records and transaction operations.
- Administrative functions and privileged interfaces.
- Business-critical workflows.
- Application availability and infrastructure resources.
- Audit records and security evidence.

For each relevant asset, identify the security objectives that must be preserved:

- **Confidentiality:** Prevent unauthorized disclosure.
- **Integrity:** Prevent unauthorized or unintended alteration.
- **Availability:** Preserve access to authorized users and services.
- **Authenticity:** Establish that identities, messages, and operations are genuine.
- **Accountability:** Maintain sufficient evidence of relevant actions and decisions.

Additional objectives, such as privacy, non-repudiation, and resilience, must be considered where relevant.

### 7.3 Map Architecture and Data Flows

The system's architecture must be represented sufficiently to understand its security boundaries and interactions.

The model should identify, where relevant:

- Users and external actors.
- Frontend and backend components.
- APIs and service interfaces.
- Databases and storage systems.
- Authentication and identity providers.
- External integrations and third-party services.
- Background workers and asynchronous processing.
- Administrative and operational interfaces.
- Deployment and infrastructure components.
- Data flows and trust boundaries.

Data-flow diagrams are recommended where they help explain how information moves between components.

The model must identify where data enters, is processed, stored, transformed, transmitted, and exposed.

It must also identify transitions between different trust levels, including external-to-internal communication and privileged access paths.

### 7.4 Identify Threats

Threats must be identified against relevant components, data flows, trust boundaries, and business processes.

STRIDE may be used as a structured method for identifying common threat categories:

| Category                   | Description                                               | Example                                                             |
| -------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------- |
| **Spoofing**               | Impersonating a legitimate identity or system.            | An attacker impersonates another user or service.                   |
| **Tampering**              | Unauthorized modification of data or functionality.       | A user manipulates transaction parameters or stored records.        |
| **Repudiation**            | Denying an action where adequate evidence is unavailable. | A privileged action cannot be reliably attributed to an individual. |
| **Information Disclosure** | Unauthorized exposure of information.                     | An API returns another user's confidential records.                 |
| **Denial of Service**      | Making a system or resource unavailable.                  | Repeated requests exhaust application or infrastructure resources.  |
| **Elevation of Privilege** | Obtaining permissions beyond those authorized.            | A standard user gains administrative functionality.                 |

STRIDE is a threat-identification aid, not a mandatory checklist. Not every category applies to every component, and a threat model must also consider risks arising from business logic, privacy, supply chains, operational processes, and human factors.

MITRE ATT&CK may be used to connect realistic attack scenarios to known adversary tactics and techniques where relevant.

### 7.5 Analyze Attack Scenarios

Material threats must be expressed as understandable scenarios.

A scenario should describe:

- The threat actor or source of the threat.
- The targeted asset, component, or operation.
- The relevant weakness, condition, or trust assumption.
- The potential attack path.
- The resulting security or business impact.

Threat analysis must consider both external and internal threats where relevant.

Scenarios must not assume that a system is secure merely because it is behind a firewall, uses a trusted provider, or is accessible only through an internal interface.

### 7.6 Assess Risk

Threats must be assessed according to their potential impact and likelihood.

Assessment should consider:

- The sensitivity and criticality of affected assets.
- The feasibility and complexity of exploitation.
- Exposure and accessibility of the attack surface.
- Existing safeguards and their effectiveness.
- The potential financial, operational, legal, privacy, and reputational consequences.
- Relevant threat intelligence and known exploitation patterns.

A qualitative risk assessment may use likelihood and impact categories where quantitative data is unavailable.

The assessment method must be consistent enough to support prioritization and comparison. A numerical score must not be presented as objectively precise when its underlying inputs are subjective.

Material threats must be prioritized according to their assessed risk and the consequences of exploitation.

### 7.7 Identify and Evaluate Mitigations

For each material threat, appropriate controls must be identified.

Mitigations may include:

- Removing unnecessary functionality or exposure.
- Strengthening authentication and authorization.
- Enforcing input validation and safe data handling.
- Separating trust boundaries and restricting communication.
- Encrypting sensitive information.
- Improving monitoring and detection.
- Applying rate limits and resource controls.
- Strengthening infrastructure and deployment configurations.
- Improving operational procedures and recovery arrangements.

Controls must address the identified attack scenario rather than merely demonstrate that a security feature exists.

Mitigations must be evaluated for effectiveness, feasibility, operational consequences, and potential new risks.

### 7.8 Record Residual Risk and Decisions

Threats remaining after proposed mitigations must be documented as residual risks.

Each material residual risk must have:

- An identified owner.
- An assessment of remaining impact and likelihood.
- Existing and planned safeguards.
- A treatment decision.
- Any required approval.
- A remediation or reassessment date where applicable.

Risk acceptance must follow `01-governance/exception-management.md` and the applicable authority model.

A threat model does not independently authorize acceptance of risks or production deployment.

## 8. Threat Modeling Method Selection

Durable Impact does not mandate one threat-modeling technique for all systems.

The selected method must be appropriate to the system's complexity and risk.

Examples include:

- **STRIDE:** Useful for systematic analysis of application components and data flows.
- **Data-centric threat modeling:** Useful where sensitive information and its movement through a system are the primary concerns.
- **Attack trees:** Useful for breaking down an attacker's objective into possible paths and prerequisites.
- **Attack-surface analysis:** Useful for identifying exposed interfaces, services, and trust boundaries.
- **Scenario-based analysis:** Useful for evaluating specific business workflows, integrations, and high-impact operations.

Methods may be combined when necessary.

A lightweight assessment may be sufficient for a simple system, while a complex or critical system may require diagrams, structured threat analysis, attack scenarios, risk evaluation, and independent review.

## 9. Threat Modeling Deliverables

A documented threat model must contain enough information to support technical review, mitigation tracking, and future reassessment.

Depending on complexity, the deliverable should include:

- System identification and assessment scope.
- System classification and relevant data sensitivity.
- Architecture overview and trust boundaries.
- Relevant assets and security objectives.
- Identified threats and attack scenarios.
- Risk assessments and prioritization.
- Existing and proposed mitigations.
- Residual risks and treatment decisions.
- Responsible owners and remediation status.
- Review and approval information.
- Assumptions, limitations, and reassessment triggers.

The level of documentation must remain proportionate. A small assessment should not be expanded into unnecessary paperwork, while a critical system must have sufficient detail to support meaningful independent review.

The reusable threat-model template is maintained at:

`10-templates/threat-model.md`

## 10. Mitigation Tracking and Integration with Engineering Governance

Threat-modeling findings must be integrated into the normal engineering lifecycle.

Material threats must be converted into actionable security requirements, architecture decisions, implementation tasks, or risk-treatment actions.

Where applicable:

- Architecture-level mitigations must be reflected in architecture documentation and ADRs.
- Development-level mitigations must become implementation requirements.
- Security findings must be tracked through verification and remediation.
- Unresolved material risks must be escalated before release.
- Security acceptance must follow the relevant approval authority.

Threat-modeling findings must be considered during:

- Architecture approval.
- Security verification.
- Release readiness.
- Production authorization.
- Material system changes.

Threat modeling does not replace the approval gates established in `02-development-lifecycle/architecture-approval.md` and `02-development-lifecycle/release-management.md`.

## 11. Reassessment and Maintenance

Threat models must be reviewed when material changes invalidate existing security assumptions.

Reassessment triggers include:

- New or significantly changed application functionality.
- Changes to authentication or authorization architecture.
- Introduction of new external integrations or trust relationships.
- Changes to data categories, sensitivity, or processing purposes.
- New infrastructure or hosting arrangements.
- Material changes in public exposure.
- Introduction of privileged operations or sensitive workflows.
- Significant security incidents or newly discovered attack paths.
- Major changes in relevant threat conditions.

The review may update the existing threat model or create a new assessment when the system has changed substantially.

Superseded assessments should be retained according to the applicable documentation and records-retention requirements so that significant historical security decisions remain traceable.

## 12. Existing and Legacy Systems

Existing applications must be considered for threat modeling when they are brought under the engineering governance framework, materially modified, or identified as presenting significant security risks.

Assessment must prioritize:

- Externally exposed components.
- Sensitive information and data flows.
- Authentication and authorization weaknesses.
- Privileged operations.
- Critical business workflows.
- High-impact third-party dependencies.
- Known vulnerabilities and previous security incidents.

A legacy application may initially require a current-state threat assessment before a target architecture or remediation plan can be established.

Threat modeling must not automatically require an architectural rewrite. Its purpose is to identify and prioritize security risks and practical mitigations.

## 13. Review and Approval

Threat models must be reviewed according to the system's classification and risk.

| Classification         | Review and approval expectations                                                                                                                             |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Tier 1 — Standard**  | Review by the Technical Lead or authorized delegate where a documented assessment is required.                                                               |
| **Tier 2 — Sensitive** | Documented review by the Technical Lead and appropriate security reviewer; CTO involvement for material residual risks or decisions requiring CTO authority. |
| **Tier 3 — Critical**  | Explicit CTO oversight and approval of the assessment or its material conclusions, with appropriate independent technical/security review.                   |

Approval confirms that the assessment has been reviewed and its material findings have been appropriately addressed or escalated. It does not certify that the system is free from vulnerabilities or all possible threats.

## 14. Compliance and Non-Compliance

Threat modeling must be performed when required by this standard or specifically directed by the CTO based on system risk.

Failure to perform required assessments, document material threats, or address unacceptable risks may constitute an engineering governance violation.

Corrective action may include:

- Additional threat assessment.
- Architecture revision.
- Implementation of additional safeguards.
- Security testing or independent review.
- Restriction or postponement of production deployment.
- Formal risk escalation and treatment.

Delivery pressure or project deadlines must not justify bypassing required security decisions.

## 15. Related Documents

This standard must be read alongside:

- `01-governance/engineering-policy.md`
- `01-governance/engineering-governance.md`
- `01-governance/project-classification.md`
- `01-governance/exception-management.md`
- `02-development-lifecycle/requirements-engineering.md`
- `02-development-lifecycle/architecture-approval.md`
- `02-development-lifecycle/definition-of-done.md`
- `02-development-lifecycle/release-management.md`
- `03-architecture/architecture-principles.md`
- `03-architecture/adr-template.md`
- `04-security/security-governance.md`
- `04-security/secure-coding.md`
- `04-security/application-security.md`
- `04-security/identity-and-access-management.md`
- `04-security/data-protection.md`
- `04-security/infrastructure-security.md`
- `04-security/vulnerability-management.md`
- `04-security/security-review-checklist.md`
- `07-production-operations/incident-management.md`
- `10-templates/threat-model.md`

## 16. Document Control and Approval

This document is maintained in the Durable Impact Engineering repository. Changes must be reviewed and approved by the appropriate authority before becoming effective.

### Revision History

| Version | Date    | Description                      | Status             |
| ------- | ------- | -------------------------------- | ------------------ |
| 1.0     | Pending | Initial threat modeling standard | Draft for Approval |

### Approval

| Role                                       | Name    | Approval Date | Status  |
| ------------------------------------------ | ------- | ------------- | ------- |
| Chief Technology Officer                   | Pending | Pending       | Pending |
| Authorized Company Management, if required | Pending | Pending       | Pending |
