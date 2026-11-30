# Project and Application Classification

**Document ID:** DI-ENG-CLASS-001  
**Document Title:** Project and Application Classification  
**Document Owner:** Chief Technology Officer (CTO)  
**Approving Authority:** Chief Technology Officer (CTO)  
**Version:** 1.0  
**Status:** Draft for Approval  
**Classification:** Internal – Engineering Governance  
**Effective Date:** Upon formal approval  
**Review Cycle:** Annual  
**Parent Policy:** DI-ENG-POL-001 – Engineering Policy  
**Related Governance Documents:**

- DI-ENG-GOV-001 – Engineering Governance
- DI-ENG-RACI-001 – Engineering Roles and Responsibilities

---

## 1. Purpose

This document establishes the classification framework used by Durable Impact SARL to assess the business importance, security exposure, operational dependency, and overall risk of software projects and applications.

Its purpose is to ensure that engineering controls, review requirements, approval authority, and operational safeguards are proportionate to the potential impact of a system failure, security incident, unauthorized change, or other adverse event.

The classification framework establishes three application tiers:

- **Tier 1 – Standard**
- **Tier 2 – Sensitive**
- **Tier 3 – Critical**

The objectives are to:

- Establish consistent criteria for classifying software projects and applications.
- Identify applications requiring enhanced technical, security, and operational controls.
- Determine the minimum governance requirements applicable to each classification.
- Establish clear responsibility for assigning, approving, and reviewing classifications.
- Ensure that inherited and externally developed applications are assessed.
- Prevent applications from being assigned an artificially low classification.
- Support risk-based planning, release authorization, security reviews, and operational readiness.
- Provide a consistent basis for prioritizing engineering remediation and investment.

Classification is a governance decision, not merely a description of an application's technical complexity.

## 2. Scope and Applicability

This document applies to all software projects and applications developed, acquired, operated, maintained, or managed under the responsibility of Durable Impact SARL.

It includes:

- Internal business applications.
- Customer-facing applications and platforms.
- Financial and payment-related systems.
- Administrative and management systems.
- Data processing and reporting platforms.
- APIs, backend services, and integrations.
- Infrastructure management applications and automation.
- Mobile and web applications.
- Third-party applications operated on behalf of Durable Impact.
- Legacy and inherited software systems.
- Material software components whose failure could affect a larger application or business service.

The classification must cover the complete application or service, including relevant backend services, databases, integrations, infrastructure, and operational dependencies.

Where a system contains components with substantially different risk profiles, those components may receive additional component-level classifications. However, the overall application classification must not be lower than the highest classification of a component whose failure or compromise could materially affect the application or its users.

## 3. Classification Principles

All classifications must follow the principles below.

### 3.1 Risk-based classification

Classification must reflect the actual and reasonably foreseeable risks associated with an application.

The assessment must consider the consequences of:

- Unauthorized access.
- Data exposure or loss.
- Data manipulation or corruption.
- Service interruption.
- Security compromise.
- Financial loss.
- Operational disruption.
- Failure of dependent systems.
- Unauthorized changes.
- Loss of critical business functionality.

### 3.2 Highest applicable risk determines classification

An application must be assigned the highest tier justified by any applicable classification criterion.

A strong performance or security characteristic in one area cannot compensate for an unacceptable risk in another.

For example, an application with relatively low technical complexity may still require Tier 3 classification if it processes critical financial transactions or controls essential business operations.

### 3.3 Business impact takes precedence over technical complexity

A simple application may be critical to business continuity, while a technically complex application may have limited operational impact.

Classification must therefore be based on business and security consequences, not simply:

- Number of features.
- Size of the codebase.
- Number of developers.
- Technology stack.
- Development budget.
- Project duration.
- Architectural complexity.

### 3.4 Classification is independent of project size

Small projects and applications must be classified using the same risk principles as large projects.

A small internal tool may qualify as Tier 1, but a small application handling sensitive information or privileged production access may require Tier 2 or Tier 3 controls.

### 3.5 Classification follows the system's actual use

The classification must reflect the application's intended and actual use, the users it serves, the data it processes, and the dependencies it supports.

A project initially classified as Tier 1 may require reclassification when new functionality, integrations, users, or data types materially increase its risk.

### 3.6 Uncertainty must not result in lower classification

Where there is insufficient information to establish the appropriate classification, the Technical Lead must document the uncertainty and obtain clarification.

Until the uncertainty is resolved, the application must be managed at the higher reasonably foreseeable risk level.

The CTO must be consulted where the uncertainty may affect Tier 3 classification or material business, security, or operational exposure.

## 4. Classification Tiers

### 4.1 Tier 1 – Standard

**Definition:** Applications with limited business impact, low sensitivity, and manageable operational or security exposure.

A Tier 1 application typically supports routine internal activities or non-critical functionality. Its failure or compromise would have limited consequences and would not materially disrupt essential business operations.

Typical characteristics:

- Limited or low-sensitivity information.
- Restricted internal user population.
- No direct control over critical financial or operational processes.
- No privileged access to critical infrastructure.
- Limited dependency on other important systems.
- Service interruption can be tolerated or worked around.
- Recovery can be performed using routine support procedures.
- Security incidents are expected to have limited impact.

Examples may include:

- Internal productivity tools.
- Basic informational websites.
- Non-sensitive administrative utilities.
- Development prototypes not connected to production systems.
- Internal tools with limited access and no critical business dependency.
- Demonstration applications using non-sensitive or synthetic data.

An application must not be classified as Tier 1 solely because it has few users or limited functionality.

### 4.2 Tier 2 – Sensitive

**Definition:** Applications whose compromise, failure, or unauthorized modification could cause significant business, financial, operational, contractual, or data-protection consequences.

Tier 2 applications generally process sensitive business information, support important business processes, serve external users, or depend on integrations and services that require stronger controls.

Typical characteristics:

- Processing of personal or confidential business information.
- Customer-facing functionality.
- Business processes with meaningful operational dependency.
- Financial information or non-critical payment-related functionality.
- Integration with external services or business partners.
- Moderate to high availability expectations.
- Significant consequences from unauthorized access or data manipulation.
- Operational recovery requiring coordinated technical intervention.

Examples may include:

- Customer management systems.
- Employee or personnel management applications containing personal information.
- Customer portals.
- Business management platforms.
- Payment-related applications that do not independently control critical financial operations.
- Applications supporting important administrative or service-delivery processes.
- Systems integrating with external business partners.
- Applications handling confidential commercial information.

Tier 2 applications require enhanced security, testing, review, and operational readiness controls.

### 4.3 Tier 3 – Critical

**Definition:** Applications whose failure, compromise, unauthorized modification, or prolonged unavailability could cause severe business disruption, major financial consequences, significant exposure of highly sensitive information, or serious consequences for essential services.

Tier 3 applications support business-critical operations, control high-impact transactions, manage highly sensitive information, or provide essential infrastructure and services.

Typical characteristics include one or more of the following:

- Direct control of critical financial transactions or high-impact financial operations.
- Essential dependency for business continuity.
- Processing or storage of highly sensitive information at a scale or in a context where compromise could cause severe consequences.
- Privileged control over production infrastructure, security systems, or critical environments.
- High-impact identity, access, or authorization services.
- Significant dependency from other critical applications.
- Failure that could cause severe financial, legal, contractual, security, or operational consequences.
- Availability requirements where prolonged interruption would materially threaten the company's operations or obligations.

Examples may include:

- Core financial transaction processing platforms.
- Systems responsible for essential payment or settlement operations.
- Critical business platforms whose unavailability would stop essential operations.
- Production identity and access management systems controlling critical company infrastructure.
- Infrastructure control systems with privileged access across multiple production applications.
- Platforms whose compromise could expose highly sensitive information with severe consequences.
- Systems supporting essential services where failure could create major contractual or operational exposure.

Tier 3 classification requires explicit CTO oversight and the strongest applicable engineering, security, release, and operational controls.

The examples above are indicative. The actual classification must be established through the documented assessment rather than by matching an application name to an example.

## 5. Classification Assessment Criteria

Every project or application must be assessed against the following dimensions.

### 5.1 Business criticality

Assess how important the application is to the company's business operations.

Consider:

- Whether the application supports an essential business function.
- Whether business operations can continue without it.
- Whether a manual or alternative process exists.
- Whether failure would prevent revenue generation or service delivery.
- Whether other applications depend on it.
- Whether its interruption could affect contractual commitments.

Classification guidance:

| Risk level | Indicators                                                                                            |
| ---------- | ----------------------------------------------------------------------------------------------------- |
| Tier 1     | Limited business dependency; interruption has minor consequences.                                     |
| Tier 2     | Supports important business activities; interruption causes significant but manageable disruption.    |
| Tier 3     | Essential to business continuity or critical service delivery; interruption causes severe disruption. |

### 5.2 Data sensitivity and confidentiality

Assess the sensitivity, volume, and consequences of unauthorized disclosure or loss of information processed by the application.

Consider:

- Whether the application stores or processes personal information.
- Whether it handles confidential business information.
- Whether it contains financial records.
- Whether it processes authentication credentials or security secrets.
- Whether it stores sensitive customer or employee information.
- Whether a breach could cause significant harm.
- Whether the application aggregates information from several systems.

Classification guidance:

| Risk level | Indicators                                                                                                                       |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Tier 1     | Public information, synthetic data, or limited low-sensitivity internal information.                                             |
| Tier 2     | Personal information, confidential business records, customer information, or financial information requiring controlled access. |
| Tier 3     | Highly sensitive information or data whose exposure, manipulation, or loss could create severe consequences.                     |

The presence of personal information must trigger an appropriate data-protection assessment. It does not automatically make every application Tier 3.

The classification must consider the nature of the information, scale of processing, access model, and potential consequences of compromise.

### 5.3 Integrity and financial impact

Assess the consequences of unauthorized modification, deletion, or corruption of application data.

Consider:

- Whether the application records financial transactions.
- Whether it calculates or distributes payments.
- Whether it controls balances, entitlements, or financial records.
- Whether inaccurate information could cause financial loss.
- Whether data corruption could be reversed.
- Whether transactions can be independently reconciled.
- Whether unauthorized changes could remain undetected.

Classification guidance:

| Risk level | Indicators                                                                                                                                          |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tier 1     | Limited impact from data changes; information can be recreated or corrected easily.                                                                 |
| Tier 2     | Incorrect data could cause meaningful financial or business consequences requiring controlled remediation.                                          |
| Tier 3     | Unauthorized or incorrect changes could cause severe financial loss, compromise critical transactions, or undermine essential financial operations. |

### 5.4 Availability and operational dependency

Assess how much the business depends on the application's continuous availability.

Consider:

- Whether the application is needed for daily operations.
- Whether downtime affects customers or external partners.
- Whether a manual alternative exists.
- Whether downtime could prevent essential services.
- Whether dependent applications would also become unavailable.
- Whether recovery requires specialized intervention.
- Whether the application has explicit availability commitments.

Classification guidance:

| Risk level | Indicators                                                                                  |
| ---------- | ------------------------------------------------------------------------------------------- |
| Tier 1     | Downtime is inconvenient but does not materially affect business operations.                |
| Tier 2     | Downtime interrupts important activities or customer services.                              |
| Tier 3     | Downtime threatens essential business continuity or causes severe operational consequences. |

### 5.5 Security exposure and attack surface

Assess the application's exposure to unauthorized access, malicious activity, and compromise.

Consider:

- Whether the application is publicly accessible.
- Whether it exposes APIs or administrative interfaces.
- Whether it processes authentication or authorization requests.
- Whether it integrates with external systems.
- Whether it has privileged access to infrastructure or other applications.
- Whether a compromise could enable lateral movement.
- Whether it is exposed to untrusted users or networks.
- Whether it controls sensitive configurations or secrets.

Classification guidance:

| Risk level | Indicators                                                                                                                                |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Tier 1     | Limited exposure and restricted access; compromise would have limited consequences.                                                       |
| Tier 2     | Internet-facing or externally integrated application with meaningful business or data exposure.                                           |
| Tier 3     | Compromise could provide control over critical infrastructure, essential services, sensitive systems, or high-impact business operations. |

Public accessibility alone does not automatically make an application Tier 3. The consequences of compromise and the application's privileges must also be considered.

### 5.6 User population and access privileges

Assess who uses the application and what level of access it provides.

Consider:

- Whether users are internal or external.
- Whether the application serves customers or business partners.
- Whether it has administrative or privileged users.
- Whether it manages access to other systems.
- Whether it allows bulk data access or modification.
- Whether compromised accounts could affect other applications.
- Whether privileged actions are monitored and auditable.

Classification guidance:

| Risk level | Indicators                                                                                                                              |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Tier 1     | Small, restricted user population with limited privileges.                                                                              |
| Tier 2     | Multiple internal or external user groups, including access to confidential information or important business functions.                |
| Tier 3     | Privileged control over critical systems, high-impact administrative functions, or broad access capable of causing severe consequences. |

### 5.7 Integration and dependency risk

Assess the consequences of failures or compromises involving connected systems and external providers.

Consider:

- Whether the application depends on third-party services.
- Whether it exchanges sensitive or important business data.
- Whether it is a central integration point.
- Whether other applications depend on its APIs or services.
- Whether a third-party failure could interrupt essential operations.
- Whether it can operate safely when a dependency becomes unavailable.
- Whether integrations permit privileged or automated actions.

Classification guidance:

| Risk level | Indicators                                                                                                         |
| ---------- | ------------------------------------------------------------------------------------------------------------------ |
| Tier 1     | Few dependencies and limited consequences from integration failure.                                                |
| Tier 2     | Important business integrations or external services with meaningful operational impact.                           |
| Tier 3     | Dependencies or integration privileges capable of disrupting critical operations or compromising critical systems. |

### 5.8 Recovery and business continuity

Assess the ability to restore the application and its data after a failure or security incident.

Consider:

- Whether backups exist and are usable.
- Whether recovery procedures are documented.
- Whether recovery has been tested.
- Whether data can be reconstructed.
- Whether recovery requires external providers.
- Whether downtime has severe business consequences.
- Whether recovery objectives are formally defined.

Classification guidance:

| Risk level | Indicators                                                                                 |
| ---------- | ------------------------------------------------------------------------------------------ |
| Tier 1     | Recovery can be performed through routine procedures without major business consequences.  |
| Tier 2     | Recovery requires coordinated technical intervention and may disrupt important operations. |
| Tier 3     | Recovery failure or prolonged restoration could cause severe business consequences.        |

### 5.9 Legal, regulatory, and contractual exposure

Assess whether the application's operation creates significant obligations or exposure under applicable legal, regulatory, contractual, or customer commitments.

Consider:

- Whether it processes information subject to specific obligations.
- Whether it supports regulated or contractually sensitive services.
- Whether its failure could breach service commitments.
- Whether unauthorized disclosure could trigger substantial consequences.
- Whether the company has specific security or availability obligations.
- Whether external partners depend on its reliability or integrity.

Classification guidance:

| Risk level | Indicators                                                                                          |
| ---------- | --------------------------------------------------------------------------------------------------- |
| Tier 1     | Limited contractual or regulatory exposure.                                                         |
| Tier 2     | Meaningful data-protection, contractual, or service obligations.                                    |
| Tier 3     | Failure or compromise could create severe legal, regulatory, contractual, or business consequences. |

The classification assessment does not replace legal or regulatory analysis. Where specialist interpretation is required, the appropriate company authority or qualified adviser must be consulted.

## 6. Classification Decision Rules

### 6.1 Minimum-tier rule

The application must receive the highest tier indicated by any applicable assessment dimension.

For example:

- If an application is Tier 1 across most dimensions but Tier 2 for data sensitivity, it must be classified Tier 2.
- If an application is Tier 2 across most dimensions but Tier 3 for business criticality, it must be classified Tier 3.
- A low overall score or average cannot be used to override an individual Tier 3 trigger.

### 6.2 Tier 3 escalation triggers

The following conditions require Tier 3 assessment and must not be treated as routine Tier 1 or Tier 2 characteristics:

- Direct control over critical financial operations.
- Essential dependency for business continuity.
- Privileged control over critical production infrastructure or security systems.
- Severe potential consequences from compromise or prolonged unavailability.
- High-impact processing of sensitive information where compromise could create severe consequences.
- Critical dependency from other Tier 3 systems.
- Any other condition that the CTO determines presents critical business, security, or operational exposure.

The presence of a trigger requires documented assessment. The CTO must approve the final Tier 3 classification.

### 6.3 Multiple classifications

An application may contain components with different risk profiles.

For example, a public-facing informational component may be relatively low-risk while its administrative backend controls sensitive records.

In such cases:

- The overall application receives the highest applicable classification.
- Components may receive additional internal risk labels where useful.
- Access, deployment, and security controls may be tailored to individual components.
- A lower-risk component must not weaken the controls protecting a higher-risk component.
- Dependencies between components must be considered in the overall assessment.

### 6.4 Classification uncertainty

Where a classification decision is uncertain:

- The Technical Lead must document the uncertainty.
- Missing information must be identified.
- Relevant business, security, and operational stakeholders must be consulted.
- The higher reasonably foreseeable tier must be applied provisionally.
- The CTO must resolve material uncertainty, particularly where Tier 3 classification may apply.

### 6.5 No automatic downgrade

An application must not be downgraded merely because:

- It has few active users.
- Its current transaction volume is low.
- It has not experienced a security incident.
- Its codebase is small.
- It has a limited development budget.
- It is operated by an external provider.
- Its current technical implementation appears simple.

A downgrade requires a documented reassessment demonstrating that the underlying risk has materially decreased.

## 7. Classification Assessment Process

### 7.1 Initial assessment

Every new project must undergo an initial classification assessment during project initiation.

The Technical Lead coordinates the assessment with input from:

- The Product Owner or Project Owner.
- Security Reviewer, where relevant.
- QA, where relevant.
- DevOps or Infrastructure Owner, where relevant.
- Other stakeholders who understand the application's business or operational impact.

The assessment must take place early enough to influence architecture, security requirements, and project planning.

### 7.2 Assessment procedure

The classification process consists of the following steps:

**Step 1 – Understand the application**

Identify:

- Business purpose.
- Intended users.
- Main functionality.
- Data processed.
- Integrations.
- Hosting and infrastructure.
- Operational dependencies.

**Step 2 – Evaluate risk dimensions**

Assess the application against the criteria in Section 5.

For each dimension, document the applicable tier and the rationale.

**Step 3 – Identify escalation triggers**

Determine whether any Tier 3 trigger applies.

**Step 4 – Determine the minimum classification**

Apply the highest-applicable-tier rule.

**Step 5 – Obtain required review and approval**

Submit the proposed classification to the appropriate authority.

**Step 6 – Record the classification**

Store the completed assessment in the approved project documentation repository.

**Step 7 – Apply the required controls**

Use the classification to determine the engineering, security, quality, release, and operational requirements.

### 7.3 Classification approval authority

The following approval model applies:

| Classification     | Assessment responsibility                                                | Approval authority                             |
| ------------------ | ------------------------------------------------------------------------ | ---------------------------------------------- |
| Tier 1 – Standard  | Technical Lead / Project Technical Owner                                 | Technical Lead or formally delegated authority |
| Tier 2 – Sensitive | Technical Lead, with relevant security and business input                | CTO or formally delegated authority            |
| Tier 3 – Critical  | Technical Lead, with required technical, security, and operational input | CTO                                            |

The CTO must be informed of material classification changes and retains authority to review or override any classification.

Tier 3 classification cannot be approved solely by an external contributor or an individual without explicit CTO authority.

### 7.4 Existing and inherited applications

Existing applications must be assessed under this framework.

The assessment should include:

- Actual application functionality.
- Existing user population.
- Data currently processed.
- Production access and privileges.
- External integrations.
- Business dependency.
- Infrastructure exposure.
- Known vulnerabilities.
- Existing recovery capabilities.
- Current operational and contractual obligations.

Where information is incomplete, the Technical Lead must record the gaps and recommend appropriate interim controls.

Existing applications must not be exempted from classification because they were developed before this framework was adopted.

### 7.5 External applications and outsourced development

Applications developed or operated by external contributors must also be classified.

The internal Technical Owner is responsible for coordinating the assessment.

The external provider may supply technical information, architecture documentation, security evidence, and operational details, but the final classification remains a Durable Impact governance decision.

## 8. Minimum Governance Requirements by Tier

The classification determines the minimum level of governance required.

The detailed implementation procedures are defined in the relevant documents within this repository.

### 8.1 Governance control matrix

| Governance area            | Tier 1 – Standard                         | Tier 2 – Sensitive                                                     | Tier 3 – Critical                                                      |
| -------------------------- | ----------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Project ownership          | Required                                  | Required                                                               | Required                                                               |
| Technical ownership        | Required                                  | Required                                                               | Required                                                               |
| Project brief              | Required                                  | Required                                                               | Required                                                               |
| Documented requirements    | Proportionate                             | Required                                                               | Required and controlled                                                |
| Architecture documentation | Basic technical overview                  | Documented architecture and key decisions                              | Detailed architecture, dependencies, and critical design decisions     |
| Architecture approval      | Technical Lead                            | Technical Lead; CTO for material decisions                             | CTO                                                                    |
| Source control             | Required                                  | Required, with controlled access                                       | Required, with stronger access and change controls                     |
| Code review                | Required                                  | Required, with independent review of material changes                  | Independent review expected for material changes                       |
| Automated testing          | Appropriate to functionality              | Appropriate functional, integration, and regression coverage           | Strong automated and regression coverage appropriate to criticality    |
| Security review            | Baseline security checks                  | Formal security review                                                 | Enhanced security assessment and review                                |
| Threat modeling            | Where relevant                            | Required for material security exposure                                | Required                                                               |
| Vulnerability management   | Required                                  | Prioritized remediation and verification                               | Enhanced prioritization, verification, and escalation                  |
| Access management          | Least privilege                           | Controlled access and review                                           | Strict privileged access controls and traceability                     |
| Data protection            | Applicable baseline controls              | Enhanced data protection controls                                      | Strongest applicable data protection controls                          |
| CI/CD and deployment       | Controlled deployment                     | Controlled deployment with review evidence                             | Strong deployment controls and traceability                            |
| Release readiness          | Required                                  | Formal readiness confirmation                                          | Formal technical, security, and operational readiness reviews          |
| Release authorization      | Technical Lead or delegated Release Owner | Technical Lead or delegated authority; CTO approval for material risks | Explicit CTO authorization                                             |
| Backup and recovery        | Appropriate backup arrangements           | Documented backup and recovery procedures                              | Documented and tested recovery arrangements appropriate to criticality |
| Monitoring and logging     | Appropriate operational monitoring        | Enhanced monitoring and relevant audit logs                            | Enhanced monitoring, security logging, and operational alerting        |
| Incident management        | Defined reporting and response path       | Documented incident handling and escalation                            | Priority incident response and CTO escalation                          |
| Technical documentation    | Required                                  | More comprehensive documentation                                       | Comprehensive and maintained documentation                             |
| Operational handover       | Required where applicable                 | Formal handover                                                        | Formal handover and operational acceptance                             |
| Maintenance planning       | Required                                  | Documented maintenance approach                                        | Controlled maintenance and continuity planning                         |
| Compliance review          | Proportionate                             | Periodic review                                                        | Enhanced and periodic oversight                                        |

These requirements represent minimum expectations. More stringent requirements may apply due to specific legal, contractual, security, or operational obligations.

### 8.2 Tier 1 requirements

Tier 1 applications must maintain sufficient engineering discipline to ensure basic reliability, security, and maintainability.

At minimum:

- A designated Project Owner and Technical Owner.
- Documented purpose and requirements appropriate to scope.
- Controlled source-code management.
- Basic architecture and implementation documentation.
- Appropriate code review.
- Functional testing.
- Baseline security controls.
- Controlled deployment.
- Appropriate backup and maintenance arrangements.
- A clear method for reporting defects and incidents.

Tier 1 does not mean uncontrolled development or exemption from engineering standards.

### 8.3 Tier 2 requirements

Tier 2 applications require enhanced governance because their failure or compromise could create significant consequences.

In addition to Tier 1 requirements:

- More comprehensive requirements and architecture documentation.
- Formal review of material technical decisions.
- Independent review of material changes wherever practicable.
- Documented security assessment.
- Security review of sensitive data and access controls.
- Appropriate integration and regression testing.
- Controlled management of production access.
- Formal release readiness verification.
- Documented backup and recovery procedures.
- Relevant monitoring and audit logging.
- Defined incident escalation arrangements.
- Documented operational ownership and handover.

Material security and technical risks must be escalated to the CTO.

### 8.4 Tier 3 requirements

Tier 3 applications require the strongest applicable governance and operational safeguards.

In addition to Tier 2 requirements:

- Explicit CTO oversight of material technical decisions.
- Detailed architecture and dependency documentation.
- Enhanced threat modeling and security assessment.
- Strong privileged access management.
- Independent review of material security-sensitive changes wherever practicable.
- Comprehensive testing appropriate to the criticality of the application.
- Enhanced deployment and change controls.
- Documented and tested backup and recovery arrangements.
- Defined recovery objectives where required by business continuity needs.
- Enhanced production monitoring and security logging.
- Formal incident escalation and response arrangements.
- Comprehensive operational documentation.
- Formal operational acceptance.
- Explicit CTO production release authorization.
- Periodic review of critical risks and control effectiveness.

The exact controls must be determined by the application's actual threat profile and operational requirements. Tier 3 does not automatically require expensive enterprise tooling where simpler controls can provide adequate assurance.

## 9. Classification and Release Authorization

Classification directly determines the authority required to authorize production releases.

The following model is mandatory and must be applied together with `01-governance/engineering-governance.md`.

| Classification     | Release authorization authority                    | Conditions                                                                                              |
| ------------------ | -------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Tier 1 – Standard  | Technical Lead or formally delegated Release Owner | Required quality and security gates must be completed.                                                  |
| Tier 2 – Sensitive | Technical Lead or formally delegated authority     | Required security and quality approvals must be obtained. Material risks require explicit CTO approval. |
| Tier 3 – Critical  | CTO                                                | Explicit CTO authorization following technical, security, and operational readiness reviews.            |

The following rules apply:

1. No release may bypass mandatory quality or security gates.
2. The CTO retains authority to block any release presenting unacceptable risk.
3. Release authorization must be documented.
4. Emergency deployments must follow the documented emergency change procedure.
5. Emergency deployments must receive retrospective review and reporting.
6. A lower-risk classification must not be used to avoid required approval authority.

A change may also require enhanced release controls even when the application retains its existing classification.

For example, a Tier 1 application undergoing a significant authentication redesign may require an enhanced security review before that change is released.

## 10. Change-Driven Reclassification

### 10.1 Reassessment triggers

Classification must be reassessed when a material change affects the application's risk profile.

Triggers include:

- Introduction of new sensitive data.
- Significant increase in the volume of personal or confidential information.
- Introduction of financial transaction functionality.
- Expansion to a substantially larger or more privileged user population.
- Introduction of public-facing functionality.
- New integrations with critical external services.
- Introduction of privileged infrastructure access.
- Changes to hosting or deployment architecture.
- Increased business dependency.
- Changes to availability or recovery expectations.
- New contractual or regulatory obligations.
- Significant security incidents.
- Major changes in the consequences of application failure.

### 10.2 Reassessment responsibility

The Technical Lead is responsible for identifying and initiating reassessment when a relevant change occurs.

The Product Owner, Security Reviewer, DevOps / Infrastructure Owner, and other relevant stakeholders must provide input where appropriate.

### 10.3 Reclassification approval

Reclassification must follow the approval model in Section 7.3.

Any proposed upgrade to Tier 3 must receive explicit CTO approval.

A downgrade must be supported by evidence that the relevant risk has materially decreased.

### 10.4 Temporary risk escalation

Where a specific change, incident, or temporary operating condition creates greater risk than the application's normal classification reflects, the Technical Lead must apply additional controls.

The CTO must be consulted where the temporary exposure could create critical consequences.

Temporary escalation of controls does not necessarily require permanent reclassification.

## 11. Classification Register

### 11.1 Central register

Durable Impact must maintain a central register of classified applications and projects.

The register should provide a consolidated view of the engineering risk profile across the application portfolio.

The register must contain, at minimum:

| Field                    | Description                                                    |
| ------------------------ | -------------------------------------------------------------- |
| Application ID           | Unique identifier for the application, where assigned.         |
| Application name         | Official application or project name.                          |
| Business purpose         | Short description of the system's purpose.                     |
| Business Owner           | Person responsible for business ownership.                     |
| Technical Owner          | Person responsible for technical ownership.                    |
| Classification           | Tier 1, Tier 2, or Tier 3.                                     |
| Classification rationale | Summary of the principal factors determining the tier.         |
| Data sensitivity         | Main categories of information processed.                      |
| External exposure        | Internal, external, or public-facing.                          |
| Critical dependencies    | Important connected systems or providers.                      |
| Hosting environment      | Main hosting or infrastructure arrangement.                    |
| Assessment date          | Date of the latest assessment.                                 |
| Approving authority      | Person or role approving the classification.                   |
| Review date              | Next planned classification review.                            |
| Outstanding risks        | Reference to material unresolved risks or assessment findings. |
| Status                   | Active, under development, suspended, or retired.              |

### 11.2 Register ownership

The CTO owns the classification register.

The Technical Lead or designated application owner is responsible for ensuring that the information for assigned applications remains accurate.

### 11.3 Register maintenance

The register must be updated when:

- A new application is initiated.
- An application is acquired or inherited.
- A classification is approved or changed.
- Technical ownership changes.
- Material risk information changes.
- An application is retired.

The register must be available to authorized personnel involved in engineering governance, security, and operational oversight.

Sensitive risk details must be maintained in appropriately restricted records rather than unnecessarily exposed in the general register.

## 12. Review and Reassessment Frequency

Classification must be reviewed at least annually.

Additional reviews must take place following material changes or incidents that may affect the risk profile.

The following minimum expectations apply:

| Classification     | Minimum review expectation                                                                                                                                    |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tier 1 – Standard  | Annual review or following material changes.                                                                                                                  |
| Tier 2 – Sensitive | Annual review, with reassessment following material changes or significant incidents.                                                                         |
| Tier 3 – Critical  | At least annual formal review, with additional reassessment following material changes, critical incidents, or significant changes in operational dependency. |

The CTO may require more frequent reviews where the risk profile justifies them.

A review must confirm that:

- The application remains appropriately classified.
- Ownership and responsibility assignments are current.
- The data and functionality remain consistent with the assessment.
- Relevant security and operational risks have been considered.
- Required controls remain appropriate.
- Material changes have been reflected in the classification register.

## 13. Non-Compliance and Classification Disputes

### 13.1 Failure to classify

An application that has not been classified must not be treated as exempt from engineering governance.

The Technical Lead must initiate an assessment and apply appropriate interim controls.

New projects must not proceed to material implementation or production deployment without the required initial classification, except where a formally authorized emergency or other justified process applies.

### 13.2 Misclassification

Where an application is found to have been assigned an unjustifiably low classification:

- The Technical Lead must document the issue.
- The classification must be reassessed.
- Appropriate interim controls must be applied.
- The classification register must be updated.
- The CTO must be informed where material risk has been underestimated.
- Remediation actions must be established where existing controls are insufficient.

### 13.3 Classification disputes

Disagreements about classification must first be discussed between the Technical Lead and relevant stakeholders.

Where agreement cannot be reached, the matter must be referred to the CTO.

The CTO has final technical authority for resolving classification disputes within the company's engineering governance framework.

### 13.4 No self-authorized downgrade

A Project Owner, developer, contractor, or external provider cannot independently downgrade an application's classification.

A downgrade requires documented reassessment and approval by the appropriate authority.

## 14. Relationship with Other Governance Controls

Classification is one input into the broader engineering governance framework.

It must be applied consistently with:

- Engineering Policy.
- Engineering Governance.
- Roles and Responsibilities.
- Security Governance.
- Architecture Approval.
- Quality Gates.
- Release Management.
- Production Readiness.
- Incident Management.
- Backup and Recovery.
- Maintenance Policy.
- Exception Management.

Classification does not replace these controls. It determines the level of rigor with which applicable controls must be implemented.

Where another company policy, legal obligation, contractual requirement, or security standard imposes stricter requirements, the stricter applicable requirement must be followed.

Any exception must follow the formal Exception Management process and cannot be used to override authority reserved to the CTO or another company authority.

## 15. Related Documents

| Document                   | Repository path                                    | Purpose                                                                   |
| -------------------------- | -------------------------------------------------- | ------------------------------------------------------------------------- |
| Engineering Policy         | `01-governance/engineering-policy.md`              | Establishes mandatory engineering requirements.                           |
| Engineering Governance     | `01-governance/engineering-governance.md`          | Defines technical authority, governance gates, and release authorization. |
| Roles and Responsibilities | `01-governance/roles-and-responsibilities.md`      | Defines role accountability and RACI assignments.                         |
| Engineering Principles     | `01-governance/engineering-principles.md`          | Establishes guiding engineering principles.                               |
| Standards Register         | `01-governance/standards-register.md`              | Maintains the inventory of engineering standards.                         |
| Exception Management       | `01-governance/exception-management.md`            | Defines the formal exception and risk acceptance process.                 |
| Security Governance        | `04-security/security-governance.md`               | Defines security controls and oversight.                                  |
| Threat Modeling            | `04-security/threat-modeling.md`                   | Defines the threat modeling approach.                                     |
| Quality Gates              | `05-quality-assurance/quality-gates.md`            | Defines quality verification requirements.                                |
| Release Management         | `02-development-lifecycle/release-management.md`   | Defines release procedures and authorization records.                     |
| Production Readiness       | `07-production-operations/production-readiness.md` | Defines production readiness and operational acceptance.                  |
| Backup and Recovery        | `07-production-operations/backup-and-recovery.md`  | Defines backup and recovery requirements.                                 |
| Incident Management        | `07-production-operations/incident-management.md`  | Defines incident response and escalation.                                 |

## 16. Approval

This document is submitted for approval by the Chief Technology Officer of Durable Impact SARL.

Upon approval:

- All new projects and applications under the company's responsibility must be classified using this framework.
- Existing applications must undergo an initial classification assessment.
- Classification decisions must be recorded in the central application register.
- Required engineering controls must be applied according to the assigned tier.
- Classification changes must follow the documented reassessment and approval process.
- External contributors must provide the information required to support classification of applications within their scope.
- The CTO will oversee implementation and compliance.

**Approving Authority:** Chief Technology Officer (CTO)  
**Approval Status:** Pending  
**Approval Date:** To be completed upon approval  
**Effective Date:** Upon formal approval

---

## Revision History

| Version | Date             | Description                                                                                                                                                                                                                | Author / Owner | Status             |
| ------- | ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | ------------------ |
| 1.0     | 27 November 2026 | Initial application and project classification framework establishing three risk tiers, assessment criteria, approval authority, governance requirements, reassessment triggers, and classification register requirements. | CTO            | Draft for Approval |
