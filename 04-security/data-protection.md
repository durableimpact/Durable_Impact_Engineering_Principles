# Data Protection Standard

**Document ID:** DI-SEC-DATA-001  
**Document Owner:** Chief Technology Officer (CTO)  
**Approving Authority:** Chief Technology Officer / Authorized Company Management  
**Version:** 1.0  
**Status:** Draft for Approval  
**Classification:** Internal  
**Review Cycle:** Annually, or following material changes in data processing, applicable law, or privacy risks  
**Parent Policy:** `01-governance/engineering-policy.md`

---

## 1. Purpose

This standard establishes the minimum requirements for protecting information and personal data processed by systems developed, operated, or managed by Durable Impact SARL.

It defines how data must be governed and protected throughout its lifecycle, from collection and creation through use, storage, sharing, retention, and secure disposal.

Its objectives are to:

- Protect the confidentiality, integrity, availability, and appropriate use of information.
- Respect the privacy and rights of individuals whose personal data is processed.
- Reduce risks arising from excessive collection, unauthorized disclosure, misuse, loss, alteration, or inappropriate retention.
- Establish consistent technical and organizational safeguards.
- Support compliance with applicable legal, regulatory, and contractual obligations.
- Provide evidence of responsible data handling and accountability.

Data protection is broader than information security. Security controls protect information against threats, while privacy and data protection requirements also govern whether, why, and how information may legitimately be processed.

## 2. Scope

This standard applies to information processed by Durable Impact through:

- Software applications, websites, APIs, and digital platforms.
- Databases, file storage, backups, and data-processing services.
- Cloud infrastructure and third-party technology providers.
- Internal business systems and operational tools.
- Manual processes and records connected to company systems.
- Development, testing, staging, and production environments.

It applies to:

- Personal data relating to customers, users, employees, contractors, and other identifiable individuals.
- Confidential business information.
- Financial, transactional, operational, and technical information.
- Authentication information, identifiers, and access records.
- Data received from or shared with third parties.
- Derived, aggregated, or pseudonymized information where protection remains necessary.

The requirements apply to employees, contractors, developers, service providers, and other parties handling information within the scope of Durable Impact's responsibility.

## 3. Normative and Regulatory Basis

This standard is informed by the following recognized frameworks and legal references:

| Reference                                           | Relevance                                                                                                                   |
| --------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| ISO/IEC 27701:2025                                  | Privacy Information Management System requirements and guidance for organizations acting as PII controllers and processors. |
| ISO/IEC 29100:2024                                  | Privacy framework, terminology, actors, and privacy principles.                                                             |
| NIST Privacy Framework                              | Privacy risk identification, assessment, and treatment through enterprise risk management.                                  |
| GDPR                                                | Reference for privacy principles and data-subject rights where applicable or adopted as a relevant benchmark.               |
| Applicable national and sector-specific legislation | Binding requirements determined by the jurisdictions, sectors, and processing activities involved.                          |

The applicable legal baseline must include, where relevant, Cameroon's **Law No. 2024/017 of 23 December 2024 relating to personal data protection**, as well as other applicable laws and regulations.

Where Durable Impact processes data relating to individuals in other jurisdictions, applicable territorial and extraterritorial requirements must also be assessed.

This document does not replace legal advice or establish that Durable Impact is certified against, or fully compliant with, any referenced framework or legislation.

The CTO must ensure that material legal requirements affecting technical implementation are identified and reflected in the relevant systems and procedures, with qualified legal support where necessary.

## 4. Data Protection Principles

All processing within scope must follow the following principles.

### 4.1 Lawfulness, Fairness, and Transparency

Personal data must be processed on a valid and documented basis under applicable law.

Individuals must receive appropriate information about relevant processing activities, including the purposes, applicable rights, and other information required by law.

Data must not be processed in ways that are deceptive, unjustifiably harmful, or inconsistent with applicable obligations.

### 4.2 Purpose Limitation

Personal data must be collected for specific, legitimate, and documented purposes.

Subsequent use must remain compatible with those purposes or be supported by another valid basis under applicable law.

A system must not repurpose personal data merely because it is technically available.

### 4.3 Data Minimization

Only data reasonably necessary for the defined purpose may be collected and processed.

Systems must avoid unnecessary fields, excessive permissions, redundant copies, and indefinite accumulation of information.

Where an objective can reasonably be achieved using less identifiable or less sensitive information, that approach should be preferred.

### 4.4 Accuracy

Personal data must be sufficiently accurate and, where necessary for its purpose, kept up to date.

Applications must provide appropriate mechanisms for correcting inaccurate information where required.

### 4.5 Storage Limitation

Personal data must not be retained longer than necessary for its legitimate purpose or applicable legal, regulatory, contractual, or operational requirements.

Retention periods and disposal arrangements must be defined according to the nature and purpose of the information.

### 4.6 Integrity and Confidentiality

Information must be protected against unauthorized or unlawful access, alteration, disclosure, destruction, or loss.

Safeguards must reflect the sensitivity of the information and the potential consequences of compromise.

### 4.7 Accountability

Durable Impact must be able to demonstrate that appropriate data protection requirements have been considered and implemented.

Material processing decisions, responsibilities, risks, safeguards, and relevant approvals must be documented.

## 5. Data Classification and Handling

Information must be classified according to its sensitivity, business impact, and potential consequences of unauthorized access, modification, disclosure, or loss.

The classification must determine the appropriate handling and protection requirements.

At a minimum, the following distinctions must be considered:

- **Public:** Information intentionally approved for unrestricted public distribution.
- **Internal:** Non-public information intended for authorized internal use.
- **Confidential:** Information whose unauthorized disclosure could cause material harm to individuals, the company, or other stakeholders.
- **Restricted:** Highly sensitive information requiring stringent access, handling, and protection controls.

Personal data must receive protection appropriate to its sensitivity, even where the containing document or system has a different general classification.

Sensitive personal data, financial information, authentication secrets, and information concerning minors require additional safeguards where their nature and applicable law warrant them.

Classification must not be treated as a substitute for assessing the risks of a particular processing activity.

## 6. Data Ownership and Processing Roles

Data protection responsibilities must be clearly assigned.

### 6.1 Data and System Owners

The designated Data Owner or responsible business owner must understand:

- The purpose for which the information is collected or used.
- The information's sensitivity and business importance.
- Who requires access and why.
- Relevant retention and disposal requirements.
- Applicable business and contractual obligations.

System Owners are responsible for ensuring that the applications and infrastructure they manage implement the required safeguards.

### 6.2 Controller and Processor Responsibilities

Where personal data is involved, the parties' actual roles must be identified according to applicable law and the nature of their activities.

Depending on the processing arrangement, Durable Impact may act as:

- A data controller or equivalent responsible party when determining the purposes and essential means of processing.
- A data processor when processing personal data on behalf of another organization under its instructions.
- A joint controller or equivalent where purposes and essential means are jointly determined, where recognized by applicable law.

These roles must not be assigned solely by contract labels if the actual processing relationship indicates otherwise.

Where Durable Impact acts as a processor, processing must remain within documented and authorized instructions, subject to applicable legal obligations.

### 6.3 CTO

The CTO oversees the technical implementation of data protection requirements, including system safeguards, access controls, encryption, data lifecycle controls, and security incident coordination.

Legal interpretation, regulatory engagement, and decisions requiring formal corporate or legal authority must be referred to the appropriate company authority and qualified advisers.

## 7. Data Collection and Acquisition

Systems must collect information through authorized and transparent processes.

Before introducing a new category of personal data or materially changing how information is collected, the responsible owner must establish:

- The purpose of collection.
- The applicable lawful basis or authorization.
- The necessity of each material data category.
- The source of the information.
- The intended recipients and uses.
- Relevant retention and deletion requirements.
- Material risks to the individuals concerned.

Applications must not collect sensitive information simply because a field or integration makes it technically possible.

Where consent is the applicable basis, it must be obtained and managed in accordance with the relevant legal requirements. Consent must not be treated as a universal substitute for identifying the correct legal basis.

Information acquired from third parties must have an authorized source and a legitimate basis for its intended use.

## 8. Data Protection by Design and by Default

Data protection must be considered during requirements engineering, architecture, implementation, testing, deployment, and maintenance.

Systems must be designed to:

- Limit collection to necessary information.
- Restrict access by default.
- Separate data belonging to different users, customers, or organizations where appropriate.
- Avoid unnecessary disclosure in responses, reports, exports, and interfaces.
- Support correction, deletion, retention, and other applicable lifecycle requirements.
- Protect sensitive information in storage, transmission, processing, and backups.
- Avoid unnecessary duplication and uncontrolled data flows.
- Provide privacy-preserving configuration defaults.

Privacy requirements must be incorporated into system design rather than postponed until after implementation.

For processing likely to create significant risks to individuals, a documented privacy impact or data protection impact assessment must be considered and performed where required by applicable law or justified by the risk.

The assessment must be proportionate to the processing activity and should examine the nature, scope, context, purpose, potential harm, and available safeguards.

## 9. Data Storage and Protection

Data must be stored in approved systems and environments with protection appropriate to its classification and sensitivity.

### 9.1 Access Controls

Access to information must follow least privilege and need-to-know principles.

- Users must access only the information required for their responsibilities.
- Administrative and privileged access must be restricted.
- Access to sensitive datasets must be appropriately controlled and auditable.
- Shared accounts must be avoided where individual accountability is required.
- Access must be revoked when no longer authorized.

Detailed identity and access requirements are defined in `04-security/identity-and-access-management.md`.

### 9.2 Encryption

Encryption must be used where required by the information's sensitivity, threat exposure, applicable law, or contractual obligations.

In particular:

- Sensitive data transmitted over untrusted networks must be protected using appropriately configured secure transport.
- Sensitive stored information must be encrypted where the risk assessment or applicable requirements justify it.
- Cryptographic keys must be protected separately from the data they secure.
- Key access and lifecycle management must be restricted and controlled.
- Obsolete or weak cryptographic mechanisms must not be used.

Encryption does not replace access control, authorization, or other safeguards.

### 9.3 Data Separation

Applications processing information for multiple customers, organizations, or users must enforce appropriate logical or physical separation.

The architecture must prevent unauthorized cross-tenant or cross-user access, including through APIs, background jobs, exports, reporting, and administrative functionality.

### 9.4 Non-Production Environments

Production personal data and confidential information must not be copied into development, testing, or demonstration environments without a justified and authorized need.

Where testing requires representative data, synthetic or appropriately anonymized data should be preferred.

If production data must be used, equivalent protection must be maintained, with restricted access, controlled retention, and appropriate safeguards.

Pseudonymized data remains personal data where re-identification is reasonably possible. Anonymization must be assessed against the realistic possibility of identifying individuals, including through data combination.

## 10. Data Use and Processing

Information must only be used for authorized purposes.

Applications and processing workflows must enforce relevant restrictions at the appropriate technical and operational layers.

Developers and system owners must consider:

- Whether each processing operation is necessary for its stated purpose.
- Whether access to the information is authorized.
- Whether the information is disclosed to unintended recipients.
- Whether automated processing introduces additional risks.
- Whether derived data can reveal sensitive information.
- Whether combining datasets creates new privacy risks.
- Whether the processing remains consistent with applicable legal and contractual requirements.

Sensitive processing must not be introduced as an undocumented side effect of a feature or integration.

Where automated decision-making or profiling may materially affect individuals, additional legal and privacy assessment is required.

## 11. Data Sharing and Disclosure

Personal data and confidential information must only be disclosed to authorized recipients for legitimate and documented purposes.

Before sharing information with an external party, the responsible owner must establish:

- The purpose and scope of the disclosure.
- The recipient's role and authority.
- The categories of information being shared.
- The applicable legal and contractual basis.
- The security and confidentiality arrangements.
- Any restrictions on onward disclosure or reuse.
- Relevant retention and deletion requirements.

Data sharing must be limited to the minimum information necessary.

Contracts and data-processing agreements must address relevant responsibilities, security requirements, permitted processing, confidentiality, incident notification, assistance with applicable rights, retention, deletion, and subcontracting where appropriate.

Public disclosure, publication, and external exports must receive appropriate authorization.

## 12. International Data Transfers and Cloud Services

The use of cloud providers, international hosting, external APIs, and other cross-border services must account for the location and legal treatment of the data.

Before transferring or making personal data accessible across national borders, the responsible owner must ensure that:

- The transfer has a legitimate and documented purpose.
- The relevant parties and locations are identified.
- Applicable transfer restrictions and authorization requirements are assessed.
- Appropriate contractual and technical safeguards are established.
- Subprocessors and onward transfers are understood.
- The transfer does not violate applicable legal or contractual obligations.

Data location alone does not establish that a transfer is lawful or adequately protected.

Cloud and hosting providers must be assessed according to the information processed, their responsibilities, access arrangements, security controls, and applicable contractual terms.

The use of a third-party cloud service does not remove Durable Impact's responsibility for controls that remain within its authority.

## 13. Data Retention and Secure Disposal

Information must be retained only for as long as necessary for its documented purpose or applicable legal, regulatory, contractual, and operational requirements.

Retention arrangements must consider:

- The purpose and nature of the information.
- Applicable statutory or contractual retention periods.
- Business and operational requirements.
- Legal holds, disputes, and investigations.
- Backup and archival arrangements.
- The technical feasibility and security of deletion.

When information is no longer required, it must be securely deleted, destroyed, or irreversibly anonymized, as appropriate.

Deletion must account for relevant copies, replicas, exports, temporary files, and backups, subject to legitimate preservation requirements and technical limitations.

Where immediate removal from immutable backups is not technically feasible, the data must remain protected, unavailable for ordinary use, and expire through a controlled backup lifecycle.

Disposal of physical media and storage devices must prevent practical recovery of the information.

## 14. Data Subject Rights

Where personal data is processed, systems and processes must support the rights available to individuals under applicable law.

These may include:

- Information and transparency rights.
- Access to personal data.
- Correction or rectification of inaccurate information.
- Erasure or deletion where applicable.
- Objection to certain processing activities.
- Restriction of processing where applicable.
- Data portability where required.
- Withdrawal of consent where consent is the relevant legal basis.
- The right to lodge a complaint with the competent authority.

The exact rights, conditions, exceptions, and response deadlines depend on applicable law and must not be assumed to be identical across jurisdictions.

Systems should be designed to retrieve, correct, export, restrict, and delete relevant personal data without compromising security or the rights of other individuals.

Requests must be handled through an authorized process that verifies the requester's identity, prevents unauthorized disclosure, records the outcome, and observes applicable legal deadlines.

Where data is shared with processors or other recipients, relevant requests must be coordinated with those parties as required.

## 15. Data Breaches and Privacy Incidents

A personal data breach or suspected compromise must be reported promptly through the company's incident-management process.

Examples include:

- Unauthorized access to personal data.
- Accidental disclosure to an unintended recipient.
- Loss or theft of devices or storage containing personal data.
- Unauthorized alteration or destruction of personal information.
- Exposure of credentials enabling access to personal data.
- Misconfigured storage or services exposing information publicly.
- Compromise of a third-party service processing personal data.

The response must include appropriate containment, investigation, impact assessment, evidence preservation, remediation, and recovery.

The responsible company authority must assess whether notification to affected individuals, regulators, customers, or other parties is legally or contractually required, and ensure that any required notification occurs within the applicable timeframe.

Technical personnel must not independently decide that a breach is legally non-reportable without the appropriate assessment and authority.

Incident handling and response coordination are governed by `07-production-operations/incident-management.md`.

## 16. Third-Party Processors and Service Providers

Third parties processing information on behalf of Durable Impact must be subject to appropriate due diligence and contractual controls.

The assessment must be proportionate to the sensitivity, volume, and criticality of the information involved.

Relevant considerations include:

- The provider's security and privacy controls.
- Processing locations and international transfers.
- Subprocessor arrangements.
- Access and privileged support capabilities.
- Data retention and deletion practices.
- Incident detection and notification arrangements.
- Business continuity and data recovery.
- Contractual responsibilities and audit or assurance rights.

Third-party access must be restricted to what is necessary for the service.

Where a provider's role or processing changes materially, the relevant arrangements must be reassessed.

## 17. Data Protection in Development and Testing

Development and testing processes must not create unnecessary exposure of personal or confidential information.

The following requirements apply:

- Developers must not use real personal data in local development or testing merely for convenience.
- Synthetic or appropriately anonymized data should be preferred.
- Production database credentials must not be distributed to development environments.
- Test datasets must have defined access and retention arrangements.
- Debugging and diagnostic output must not expose sensitive records.
- Data migrations and transformations must preserve required integrity and protection controls.
- Test environments must not become uncontrolled repositories of production information.

Any justified use of production information outside production must receive appropriate authorization and safeguards based on risk and applicable obligations.

## 18. Data Protection Risk Management

Material data protection risks must be identified, assessed, treated, and monitored.

Risk assessments must consider both information security consequences and potential harm to individuals.

Relevant factors include:

- The type and sensitivity of information.
- The number and categories of individuals affected.
- The purpose and scale of processing.
- The accessibility and exposure of the information.
- The potential for identity theft, discrimination, financial loss, reputational harm, or other adverse consequences.
- The involvement of minors or other vulnerable individuals.
- The possibility of re-identification or unintended inference.
- The complexity of data flows and third-party dependencies.
- The consequences of unauthorized disclosure, alteration, or loss.

Material risks must have an assigned owner, documented treatment, and appropriate review.

Risks that exceed the authority of the responsible System Owner or Technical Lead must be escalated to the CTO and, where necessary, the appropriate company management or legal authority.

Risk acceptance must follow `01-governance/exception-management.md` and must not override applicable legal obligations.

## 19. Compliance, Evidence, and Review

Durable Impact must maintain evidence proportionate to its processing activities and obligations.

Relevant records may include:

- Documented processing purposes and data flows.
- Data classifications and ownership.
- Applicable lawful bases or processing authorizations.
- Privacy assessments and material risk decisions.
- Data-sharing and processing agreements.
- Retention and deletion arrangements.
- Access and security controls.
- Data-subject request outcomes.
- Incident and breach records.
- Third-party assessments.
- Relevant approvals and remediation decisions.

Records must be accurate, protected, accessible to authorized personnel, and retained according to applicable requirements.

The CTO must periodically review the effectiveness of technical safeguards and ensure that material data protection risks are addressed.

Where formal legal or regulatory compliance assessments are necessary, they must be performed with appropriate legal or specialist support.

## 20. Non-Compliance

Failure to comply with this standard may constitute an engineering governance violation and may expose Durable Impact, its customers, or affected individuals to legal, operational, financial, and reputational harm.

Depending on severity, corrective action may include:

- Restricting or suspending affected processing.
- Removing unnecessary data collection or access.
- Correcting insecure data flows or storage arrangements.
- Revoking access or credentials.
- Remediating technical vulnerabilities.
- Reassessing third-party arrangements.
- Conducting a privacy or security impact assessment.
- Escalating the matter through company governance and incident-management procedures.

No delivery deadline, technical convenience, or informal approval may justify processing personal data in violation of applicable legal obligations.

## 21. Related Documents

This standard must be read alongside:

- `01-governance/engineering-policy.md`
- `01-governance/engineering-governance.md`
- `01-governance/project-classification.md`
- `01-governance/exception-management.md`
- `02-development-lifecycle/requirements-engineering.md`
- `02-development-lifecycle/architecture-approval.md`
- `02-development-lifecycle/definition-of-done.md`
- `03-architecture/architecture-principles.md`
- `03-architecture/database-standards.md`
- `03-architecture/api-standards.md`
- `04-security/security-governance.md`
- `04-security/secure-coding.md`
- `04-security/application-security.md`
- `04-security/identity-and-access-management.md`
- `04-security/infrastructure-security.md`
- `04-security/threat-modeling.md`
- `04-security/vulnerability-management.md`
- `04-security/security-review-checklist.md`
- `07-production-operations/logging-and-observability.md`
- `07-production-operations/incident-management.md`
- `07-production-operations/backup-and-recovery.md`
- `09-maintenance/dependency-management.md`

## 22. Document Control and Approval

This document is maintained in the Durable Impact Engineering repository. Changes must be reviewed and approved by the appropriate authority before becoming effective.

### Revision History

| Version | Date    | Description                      | Status             |
| ------- | ------- | -------------------------------- | ------------------ |
| 1.0     | Pending | Initial data protection standard | Draft for Approval |

### Approval

| Role                                       | Name    | Approval Date | Status  |
| ------------------------------------------ | ------- | ------------- | ------- |
| Chief Technology Officer                   | Pending | Pending       | Pending |
| Authorized Company Management, if required | Pending | Pending       | Pending |
