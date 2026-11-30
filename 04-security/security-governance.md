Security Governance
Document ID: DI-SEC-GOV-001
Document Owner: Chief Technology Officer (CTO)
Approving Authority: Chief Technology Officer / Authorized Company Management
Version: 1.0
Status: Draft for Approval
Classification: Internal
Review Cycle: Annually, or following a material security event or organizational change
Parent Policy: 01-governance/engineering-policy.md

---

1. Purpose
   This document establishes the security governance framework for software systems, applications, infrastructure, data, and technology services developed, operated, maintained, or managed by Durable Impact SARL.
   Its purpose is to ensure that security risks are identified, assessed, managed, monitored, and escalated throughout the technology lifecycle.
   Security is a shared responsibility. The CTO provides technical security oversight, while individuals responsible for development, operations, projects, data, and third-party services implement and maintain the controls applicable to their responsibilities.
2. Scope
   This framework applies to:
   • All software applications and digital products owned or managed by Durable Impact.
   • Development, testing, staging, and production environments.
   • Databases, APIs, infrastructure, cloud services, networks, and integrations.
   • Company data, customer data, employee information, credentials, and other information assets.
   • Employees, contractors, consultants, developers, and external technology providers with access to company systems or information.
   • Third-party platforms and services to the extent that Durable Impact has responsibility, control, or contractual authority over their use.
   Security obligations must be reflected in applicable contracts, statements of work, technical specifications, or other binding arrangements with external contributors.
3. Security Governance Principles
   Durable Impact adopts the following principles:
4. Security by design: Security requirements must be considered during project discovery, requirements definition, architecture, development, and deployment.
5. Risk-based protection: Security controls must reflect the sensitivity, criticality, exposure, and potential impact of each system.
6. Least privilege: Access must be limited to what is necessary for an individual's responsibilities.
7. Defense in depth: Critical systems must not depend on a single security control where additional safeguards are reasonably necessary.
8. Accountability: Every system and significant information asset must have an identifiable owner.
9. Continuous oversight: Security risks must be reviewed throughout the system lifecycle, not only before release.
10. Evidence and traceability: Material security decisions, reviews, approvals, exceptions, and incidents must be documented.
11. Continuous improvement: Security controls must evolve in response to emerging threats, incidents, vulnerabilities, and operational changes.
12. Security Governance and Responsibilities
    4.1 Chief Technology Officer
    The CTO is the principal technical authority responsible for security governance across Durable Impact's technology environment.
    The CTO shall:
    • Establish and maintain the technical security framework and supporting standards.
    • Ensure security requirements are integrated into the SDLC and architecture governance.
    • Oversee the identification and treatment of significant technical security risks.
    • Approve security exceptions within the limits of the company's authority and applicable obligations.
    • Review and authorize security decisions requiring CTO-level approval.
    • Ensure critical security findings are escalated and addressed.
    • Coordinate technical security response with the relevant business and operational stakeholders.
    • Monitor the effectiveness of security controls and initiate improvements.
    The CTO may delegate operational security responsibilities or technical reviews to competent personnel. Delegation does not automatically transfer overall accountability.
    4.2 Technical Leads and System Owners
    Technical Leads and designated System Owners are responsible for security within the systems under their supervision.
    They shall:
    • Apply the approved security standards and controls.
    • Identify and communicate security risks.
    • Ensure appropriate security reviews and testing are performed.
    • Maintain awareness of system dependencies, access arrangements, and vulnerabilities.
    • Ensure identified security findings are tracked through resolution or formally approved risk treatment.
    • Escalate material risks and suspected incidents to the CTO.
    4.3 Developers and Technical Contributors
    Developers and technical contributors shall:
    • Follow secure coding and application security requirements.
    • Protect credentials, secrets, and sensitive information.
    • Validate inputs and enforce appropriate authorization controls.
    • Avoid introducing known vulnerable or unsafe dependencies without appropriate assessment.
    • Report suspected vulnerabilities, exposures, and security incidents promptly.
    • Provide evidence of required security testing and remediation.
    4.4 Business and Data Owners
    Business Owners and designated Data Owners shall:
    • Identify business and operational consequences of security failures.
    • Define the sensitivity and intended use of business information.
    • Confirm applicable business, contractual, and data-handling requirements.
    • Participate in security risk decisions where business impact or data ownership is involved.
    • Support appropriate remediation and incident-response decisions.
    Business acceptance of a risk does not replace required technical security approval or authorize a violation of applicable law or contractual obligations.
    4.5 External Service Providers
    External providers must comply with the security obligations applicable to their engagement.
    Depending on the service and risk level, Durable Impact may require:
    • Evidence of relevant security controls.
    • Secure development and deployment practices.
    • Appropriate access restrictions.
    • Vulnerability and incident notification.
    • Data protection and confidentiality commitments.
    • Security documentation and cooperation during assessments or investigations.
    Third-party involvement does not remove Durable Impact's accountability for responsibilities it retains.
13. Risk-Based Security Management
    Security requirements must be proportionate to the classification of the system, as defined in 01-governance/project-classification.md.
    Classification Minimum governance expectations
    Tier 1 — Standard Appropriate baseline security controls, secure development practices, access restrictions, and relevant security verification.
    Tier 2 — Sensitive Documented security considerations, more formal security reviews, stronger access and data protection controls, and tracked risk treatment.
    Tier 3 — Critical Explicit CTO oversight, comprehensive risk-based security assessment, appropriate independent review, documented security decisions, and formal authorization before production release.
    The classification of a system must be reassessed when material changes affect its data, exposure, architecture, dependencies, or operational importance.
    Security requirements must also account for specific threats or obligations that may justify stronger controls than the system's classification would ordinarily require.
14. Security Across the Development Lifecycle
    Security must be integrated into the established Software Development Lifecycle.
    At a minimum:
    • Discovery: Identify preliminary security, privacy, regulatory, and third-party risks.
    • Requirements: Define applicable security and data protection requirements.
    • Architecture: Evaluate trust boundaries, access, data flows, integrations, and major security risks.
    • Development: Apply secure coding, dependency management, and access control standards.
    • Verification: Perform appropriate security testing and review.
    • Release: Confirm that material security findings are resolved or formally treated before authorization.
    • Operations: Monitor systems, manage vulnerabilities, review access, and respond to incidents.
    • Retirement: Securely revoke access, preserve required records, and dispose of data and assets appropriately.
    The detailed requirements are defined in the relevant documents within this security framework and the development lifecycle.
15. Security Risk Assessment and Treatment
    Security risks must be identified and evaluated according to their potential impact and likelihood, considering factors such as:
    • Confidentiality, integrity, and availability of information and systems.
    • Exposure to unauthorized access or manipulation.
    • Financial, operational, legal, contractual, and reputational consequences.
    • Exploitable vulnerabilities and relevant threat scenarios.
    • Dependencies on external systems and service providers.
    Each material security risk must have:
    • A description of the risk and affected system or asset.
    • An assessment of potential impact and likelihood.
    • A designated risk owner.
    • A treatment decision.
    • Appropriate mitigation measures and target dates, where applicable.
    • A record of residual risk and approval where acceptance is permitted.
    Risk treatment may include mitigation, avoidance, transfer, or acceptance.
    Risks that cannot be adequately addressed within the authority of the responsible Technical Lead must be escalated to the CTO.
    Unacceptable security risks must block the relevant release or activity until adequately addressed or otherwise resolved through a lawful and authorized decision.
16. Security Reviews and Approval
    Security reviews must be performed at appropriate stages of the lifecycle and before material changes to systems where security risks may be affected.
    The depth of review must reflect the system's classification, complexity, exposure, and potential impact.
    Security review may include:
    • Architecture and design security assessment.
    • Access control and authorization review.
    • Code and dependency security review.
    • Vulnerability assessment and security testing.
    • Infrastructure and configuration review.
    • Data protection assessment.
    • Third-party security assessment.
    Security review outcomes must be documented, including findings, severity, remediation status, and any residual risks.
    Security approval is distinct from business acceptance and release authorization. A successful security review does not independently authorize production deployment.
    Release decisions remain subject to 02-development-lifecycle/release-management.md and the applicable governance approval requirements.
17. Security Findings and Escalation
    Security findings must be recorded, assessed, prioritized, assigned, and tracked until resolution or formally approved treatment.
    The following require prompt escalation to the CTO:
    • Suspected unauthorized access to company systems or information.
    • Exposure, theft, or suspected compromise of credentials or secrets.
    • Confirmed or suspected data breaches.
    • Critical or actively exploited vulnerabilities.
    • Material security weaknesses affecting production systems.
    • Security failures involving critical third-party services.
    • Any event presenting a potentially severe business, legal, operational, or reputational impact.
    Personnel must not conceal, independently dismiss, or delay reporting material security concerns.
    Suspected security incidents must be handled under the applicable incident-management process. Technical containment and investigation must be coordinated with the relevant business and operational stakeholders.
18. Security Exceptions
    Any proposed deviation from a mandatory security requirement must follow:
    01-governance/exception-management.md
    Security exceptions must be documented, justified, risk-assessed, time-bound, and approved by the appropriate authority.
    No internal exception may authorize conduct that violates applicable law, binding regulatory obligations, or contractual commitments without the necessary lawful authorization.
    Exceptions must not be used as a substitute for correcting recurring security weaknesses or avoiding reasonable security controls.
19. Third-Party and Shared-Responsibility Security
    Third-party platforms, hosting providers, cloud services, APIs, and software dependencies introduce risks that must be considered during selection, integration, and ongoing use.
    Before adopting or materially expanding reliance on a third-party service, the responsible owner must consider:
    • The sensitivity and volume of information involved.
    • The provider's security responsibilities and available assurances.
    • Access permissions and authentication arrangements.
    • Data storage, processing, transfer, retention, and deletion.
    • Availability, recovery, and service continuity.
    • Vulnerability and incident notification arrangements.
    • Contractual and regulatory obligations.
    • The consequences of provider failure or service termination.
    Security responsibilities must be understood and documented. Reliance on a provider's security assurances does not remove controls that Durable Impact must implement within its own environment.
20. Security Records and Reporting
    Durable Impact must maintain appropriate records to demonstrate the operation of its security governance framework.
    Depending on system classification and risk, records may include:
    • System classifications and security assessments.
    • Security requirements and architecture reviews.
    • Threat models and risk registers.
    • Security testing results and remediation records.
    • Access reviews and privileged-access approvals.
    • Security exceptions and risk acceptance decisions.
    • Vulnerability assessments and remediation status.
    • Security incidents and lessons learned.
    • Third-party security assessments.
    • Relevant security approvals and audit findings.
    Security records must be protected against unauthorized access or modification and retained in accordance with applicable retention requirements.
    The CTO must periodically review significant security risks, unresolved findings, recurring weaknesses, and the overall effectiveness of the framework.
21. Compliance and Assurance
    Systems and contributors within scope must comply with this framework and the applicable supporting security standards.
    Security assurance may be performed through:
    • Internal technical reviews.
    • Security testing and assessments.
    • Compliance reviews.
    • Third-party assessments.
    • Internal or external audits.
    • Reviews following incidents or significant system changes.
    Where external standards or frameworks are adopted, their scope and applicable versions must be recorded in the Standards Register.
    Referencing a standard does not constitute certification or establish compliance with it. Any compliance or certification claim must be supported by appropriate evidence and authorization.
22. Review and Continuous Improvement
    The CTO shall review this document at least annually and whenever significant changes occur to:
    • The company's technology environment.
    • Security responsibilities or organizational structure.
    • Applicable legal, regulatory, or contractual obligations.
    • The threat environment or material security risks.
    • The security governance framework.
    Lessons from incidents, audits, vulnerabilities, and operational experience must inform updates to security controls and supporting documentation.
23. Related Documents
    This document must be read alongside:
    • 01-governance/engineering-policy.md
    • 01-governance/engineering-governance.md
    • 01-governance/roles-and-responsibilities.md
    • 01-governance/project-classification.md
    • 01-governance/exception-management.md
    • 02-development-lifecycle/software-development-lifecycle.md
    • 02-development-lifecycle/architecture-approval.md
    • 02-development-lifecycle/definition-of-done.md
    • 02-development-lifecycle/release-management.md
    Supporting security standards:
    • 04-security/secure-coding.md
    • 04-security/application-security.md
    • 04-security/identity-and-access-management.md
    • 04-security/data-protection.md
    • 04-security/infrastructure-security.md
    • 04-security/threat-modeling.md
    • 04-security/vulnerability-management.md
    • 04-security/security-review-checklist.md
    Operational incident procedures are defined in 07-production-operations/incident-management.md.
24. Document Control and Approval
    This document is controlled through the Durable Impact Engineering repository.
    Changes must be reviewed and approved by the appropriate authority before becoming effective. The Standards Register must reflect its current version and approval status.
    Revision History
    Version Date Description Status
    1.0 Pending Initial security governance framework Draft for Approval
    Approval
    Role Name Approval Date Status
    Chief Technology Officer Pending Pending Pending
    Authorized Company Management, if required Pending Pending Pending
