# Maintenance Policy

| Field                   | Value                                                                                                                                                                                                                                                                                          |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Document ID**         | DI-MNT-POL-001                                                                                                                                                                                                                                                                                 |
| **Title**               | Maintenance Policy                                                                                                                                                                                                                                                                             |
| **Document Owner**      | Chief Technology Officer (CTO)                                                                                                                                                                                                                                                                 |
| **Approving Authority** | CTO                                                                                                                                                                                                                                                                                            |
| **Version**             | 1.0                                                                                                                                                                                                                                                                                            |
| **Status**              | Draft for Approval                                                                                                                                                                                                                                                                             |
| **Classification**      | Internal                                                                                                                                                                                                                                                                                       |
| **Effective Date**      | Upon formal approval                                                                                                                                                                                                                                                                           |
| **Review Cycle**        | At least annually, and following material changes                                                                                                                                                                                                                                              |
| **Parent Policy**       | Engineering Policy                                                                                                                                                                                                                                                                             |
| **Related Documents**   | Engineering Governance, Software Development Lifecycle, Project Classification, Security Governance, Vulnerability Management, Release Management, Deployment Policy, Production Readiness, Incident Management, Backup and Recovery, Disaster Recovery, Technical Debt, Dependency Management |

---

## 1. Purpose

This policy establishes the governance and minimum engineering requirements for maintaining software systems throughout their operational life.

Maintenance is necessary to preserve the security, reliability, compatibility, performance, usability, and long-term value of software after its initial delivery.

Durable Impact shall manage maintenance as a controlled engineering activity rather than an informal sequence of fixes and updates. Maintenance work must be appropriately assessed, prioritized, implemented, verified, authorized, deployed, and documented.

The objectives are to:

- Preserve the functionality and reliability of operational systems.
- Correct defects and address vulnerabilities.
- Maintain compatibility with supported platforms, dependencies, and external services.
- Adapt systems to evolving business, technical, legal, and regulatory requirements.
- Improve maintainability and product quality over time.
- Reduce operational risks and prevent recurring failures.
- Identify and manage unsupported technologies and end-of-life components.
- Maintain sufficient technical knowledge and ownership of existing systems.
- Establish reusable maintenance processes and engineering assets.

## 2. Scope

This policy applies to maintenance activities involving:

- Applications and software products developed by Durable Impact.
- Existing and legacy systems maintained or operated by Durable Impact.
- Internal business applications and customer-facing platforms.
- APIs, integrations, background services, and supporting software components.
- Databases, application frameworks, libraries, and runtime dependencies.
- Infrastructure configuration and software-defined infrastructure where changes affect maintained systems.
- Third-party and commercial software for which Durable Impact has maintenance responsibilities or contractual control.
- Software delivered or maintained by contractors, vendors, and development partners on behalf of Durable Impact.

The policy applies throughout the operational life of a system, from initial production acceptance until formal retirement.

Maintenance requirements shall be proportionate to the system's classification, business importance, technical risk, security exposure, and contractual obligations.

### 2.1 Scope boundaries

This policy governs software maintenance. It does not replace:

- **Incident Management:** governs coordinated response to operational, security, and other incidents.
- **Vulnerability Management:** governs vulnerability identification, assessment, prioritization, remediation, and verification.
- **Deployment Policy:** governs controlled deployment of software and infrastructure changes.
- **Backup and Recovery:** governs protection and restoration of data and system assets.
- **Monitoring and Logging:** govern production monitoring, telemetry, and operational visibility.
- **Technical Debt Management:** governs identification, assessment, prioritization, and remediation of accumulated engineering compromises.
- **Dependency Management:** governs dependency inventory, evaluation, updates, and lifecycle risks.

Maintenance work shall follow these documents where applicable.

## 3. Maintenance Principles

All maintenance activities shall follow these principles:

### 3.1 Controlled change

Changes to maintained systems must be traceable, reviewed, tested, and authorized according to applicable engineering requirements.

A maintenance task must not bypass mandatory security, quality, or release controls simply because the system is already in production.

### 3.2 Risk-based prioritization

Maintenance priority shall reflect actual and reasonably foreseeable risk, business impact, security exposure, service criticality, and technical dependencies.

The age of a maintenance request or the apparent simplicity of a change shall not, by itself, determine its priority.

### 3.3 Preservation of existing functionality

Maintenance changes should preserve established system behavior unless an approved requirement explicitly changes it.

Regression testing and compatibility assessment shall be applied according to the nature and impact of the change.

### 3.4 Security and privacy preservation

Maintenance must not introduce unacceptable security or privacy risks.

Security vulnerabilities, insecure configurations, unsupported components, and changes affecting sensitive data or privileged functionality require appropriate assessment.

### 3.5 Maintainability

Maintenance should improve or preserve the ability to understand, test, modify, and operate software.

Where practical, recurring defects and systemic causes should be addressed rather than repeatedly treating symptoms.

### 3.6 Proportionality

Maintenance controls shall reflect the risk and complexity of the change.

Routine low-risk maintenance should not require the same administrative effort as changes affecting critical financial operations, sensitive information, or essential services.

### 3.7 Evidence and accountability

Maintenance decisions, implementation, verification, approvals, and relevant outcomes must be recorded sufficiently to demonstrate what changed, why it changed, who authorized it, and whether it achieved the intended result.

## 4. Categories of Maintenance

Durable Impact recognizes four principal categories of software maintenance.

A maintenance activity may belong to more than one category.

| Category       | Description                                                                                    | Examples                                                                                                                                                        |
| -------------- | ---------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Corrective** | Changes intended to correct faults discovered after delivery.                                  | Fixing incorrect calculations, application errors, broken integrations, or defects affecting user workflows.                                                    |
| **Adaptive**   | Changes intended to maintain compatibility with a changing environment.                        | Updating integrations following provider API changes, adapting to new operating system versions, or modifying software to meet changed regulatory requirements. |
| **Perfective** | Changes intended to improve existing software or its usability, performance, or functionality. | Improving an inefficient workflow, optimizing database queries, or refining existing features.                                                                  |
| **Preventive** | Changes intended to reduce the likelihood of future faults or deterioration.                   | Refactoring fragile code, updating vulnerable dependencies, replacing deprecated components, and improving automated tests.                                     |

These categories describe the purpose of maintenance. They do not replace project classification, change assessment, or release authorization.

### 4.1 Maintenance versus new development

Work that introduces substantial new capabilities, materially changes system purpose, or creates a separate product may need to be governed as a new development initiative under the Software Development Lifecycle.

The Technical Lead shall determine whether proposed work is maintenance, a material system enhancement, or a new development project. The CTO shall resolve material classification or governance disputes.

## 5. Maintenance Ownership and Responsibilities

Every maintained system must have an identifiable technical owner or formally assigned maintenance responsibility.

| Role                                 | Responsibilities                                                                                                                                              |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **CTO**                              | Owns this policy, oversees maintenance governance, resolves significant technical risks, and approves matters within the CTO's authority.                     |
| **Technical Lead / System Owner**    | Coordinates maintenance, assesses technical impact, prioritizes work with relevant stakeholders, ensures verification, and maintains technical documentation. |
| **Developer / Maintenance Engineer** | Investigates, implements, tests, documents, and supports maintenance changes.                                                                                 |
| **Product / Business Owner**         | Communicates business priorities, validates business impact, and confirms acceptance of relevant functional changes.                                          |
| **Security Reviewer**                | Reviews security-sensitive changes and relevant risks where required by system classification or change impact.                                               |
| **DevOps / Infrastructure Owner**    | Supports infrastructure, deployment, configuration, monitoring, and recovery aspects of maintenance.                                                          |
| **External Provider / Contractor**   | Performs assigned maintenance obligations in accordance with contractual requirements and applicable Durable Impact standards.                                |

One individual may hold multiple responsibilities in a lean team. However, required independent reviews and approval controls must be preserved for higher-risk changes.

External providers may perform maintenance but do not automatically assume Durable Impact's internal accountability for systems under its responsibility.

## 6. Maintenance Lifecycle

Maintenance shall follow a controlled lifecycle proportionate to the nature and risk of the work.

### 6.1 Identification and intake

Maintenance requests may originate from:

- User or customer reports.
- Monitoring alerts and operational observations.
- Incident investigations and post-incident actions.
- Security assessments and vulnerability findings.
- Dependency and platform updates.
- Vendor notifications and end-of-support announcements.
- Technical reviews and code-quality assessments.
- Business requirements and product improvement proposals.
- Legal, regulatory, or contractual changes.

Each substantive maintenance request shall be recorded in an appropriate work-tracking system or maintenance register.

The record should include, where applicable:

- Unique request or issue reference.
- Affected system and component.
- Request description and source.
- Expected outcome.
- Business or operational impact.
- Relevant security or privacy concerns.
- Initial priority and classification.
- Assigned owner.
- Dependencies and affected stakeholders.
- Current status and relevant decisions.

Minor routine tasks may use a simplified record where traceability is preserved.

### 6.2 Classification and prioritization

The Technical Lead shall assess maintenance requests according to relevant factors, including:

- Impact on customers, users, and business operations.
- Service criticality and system classification.
- Security exposure and exploitability.
- Data confidentiality, integrity, and availability.
- Legal, regulatory, and contractual obligations.
- Availability of vendor support and security updates.
- Risk of incompatibility or service disruption.
- Dependencies and potential cascading failures.
- Frequency and recurrence of the underlying problem.
- Cost and feasibility of remediation.
- Consequences of delaying the change.

Security-related maintenance shall be coordinated with the Vulnerability Management Policy.

Maintenance priority must reflect the assessed risk and business impact. A critical vulnerability or actively exploited weakness may require expedited action even where no user-facing defect has been reported.

No universal remediation deadline is established by this policy. Applicable legal, regulatory, contractual, and formally adopted security response requirements take precedence. Risk-based remediation targets may be defined separately and approved through the appropriate governance process.

### 6.3 Impact and risk assessment

Before implementation, the responsible Technical Lead shall assess the expected impact of the change.

Depending on the change, this assessment may include:

- Affected modules, services, and integrations.
- Database schema and data migration implications.
- API and client compatibility.
- Authentication, authorization, and security controls.
- Privacy and personal data processing implications.
- Performance, availability, and capacity.
- Infrastructure and environment configuration.
- External provider or third-party dependencies.
- Deployment and rollback or forward-recovery requirements.
- Monitoring and operational support implications.
- Required testing and review.
- Potential impact on existing users and customers.

Material architecture changes shall follow the Architecture Approval process.

Changes affecting personal data or its processing shall be assessed under the Data Protection requirements.

### 6.4 Planning and authorization

Maintenance work shall be planned according to its scope, urgency, complexity, and risk.

The plan should identify:

- The intended change and acceptance criteria.
- Responsible implementer and reviewer.
- Dependencies and affected components.
- Required development and test environments.
- Verification and security review requirements.
- Deployment approach and authorization.
- Data migration or recovery considerations.
- Communication requirements.
- Monitoring and post-deployment validation.

Changes requiring formal approval shall follow the applicable governance, quality, security, and release requirements.

Routine maintenance does not require a separate project approval where it is already within an approved maintenance scope and the responsible authority has the appropriate delegation.

### 6.5 Implementation

Maintenance implementation shall follow the applicable engineering standards, including:

- Secure Coding.
- Application Structure.
- Database Standards.
- API Standards.
- Code Review.
- Testing Policy.
- Quality Gates.
- Git Workflow.
- CI/CD Standards.

Changes shall be made through controlled source code or configuration management wherever applicable.

Direct production modifications should be avoided. Where an exceptional production intervention is necessary, it must be authorized, recorded, and reconciled with the maintained source of truth as soon as practicable.

Maintenance engineers must preserve the traceability between the request, implementation, review, verification, and release.

### 6.6 Verification

Maintenance changes must be verified before deployment according to their impact and risk.

Verification may include:

- Unit and component testing.
- Integration testing.
- Regression testing.
- Functional and acceptance testing.
- API and compatibility testing.
- Database migration validation.
- Security testing.
- Performance and reliability testing.
- Recovery or rollback validation.
- Configuration and deployment checks.

The verification approach shall be proportionate to the change and consistent with the Testing Policy and Definition of Done.

A change that affects a previously functioning capability must include appropriate regression consideration.

Known limitations and unresolved defects must be documented and handled according to the applicable quality and exception requirements.

### 6.7 Review and release

Maintenance changes must undergo code review and required quality or security checks before integration and release.

Deployment shall follow:

- Release Management.
- Deployment Policy.
- CI/CD Standards.
- Production Readiness requirements, where applicable.

The responsible release authority must be determined by the system classification and release authorization model.

Maintenance urgency does not automatically authorize deployment. Emergency changes shall follow the applicable emergency change and incident procedures, including retrospective review and evidence.

### 6.8 Post-maintenance validation

Following deployment, the responsible owner shall verify that:

- The intended change is present in the target environment.
- The affected functionality behaves as expected.
- Relevant integrations and dependencies remain operational.
- No unacceptable regression has been introduced.
- Monitoring and alerting remain effective.
- Data integrity has been preserved.
- Any required migration or background processing has completed successfully.
- Relevant stakeholders have been informed where necessary.

Where a change causes unexpected disruption, the responsible team shall initiate appropriate recovery or incident procedures.

### 6.9 Closure and documentation

A maintenance task may be closed when:

- The approved work has been implemented.
- Required reviews and verification have been completed.
- The change has been deployed or formally deferred/cancelled.
- Post-deployment validation has been performed where applicable.
- Relevant documentation and records have been updated.
- Remaining risks, defects, and follow-up actions have been recorded.
- The responsible owner has confirmed completion.

Closure must not be used to conceal unresolved risks or incomplete work.

## 7. Security and Patch Maintenance

Security maintenance is a mandatory component of software lifecycle management.

Durable Impact shall maintain processes for identifying, assessing, prioritizing, applying, and verifying security updates affecting its applications, dependencies, platforms, and supporting infrastructure.

### 7.1 Security update sources

Relevant sources may include:

- Software and platform vendor advisories.
- Security vulnerability databases.
- Dependency and container scanning tools.
- Infrastructure and application security assessments.
- Penetration tests and code reviews.
- Coordinated vulnerability disclosures.
- Incident investigations.
- Notifications from hosting providers and managed service providers.

### 7.2 Prioritization

Security updates shall be prioritized using contextual risk assessment, taking into account:

- Known exploitation or active exploitation.
- Vulnerability severity and exploitability.
- Internet exposure and reachable attack surface.
- Privilege and data access of the affected component.
- Availability of mitigations.
- Business criticality.
- Potential impact of applying the update.
- Availability of vendor support.

A numerical vulnerability score alone must not determine remediation priority.

### 7.3 Verification and deployment

Security updates must be verified to the extent appropriate for their risk and the affected system.

Where immediate deployment is necessary to address a significant exposure, expedited testing and release procedures may be used, provided that mandatory authorization and risk controls are maintained.

If a patch cannot be safely applied, the responsible owner must document the reason, residual risk, compensating controls, remediation plan, and approval under Exception Management.

### 7.4 Patch status and visibility

The responsible Technical Lead shall maintain sufficient visibility into:

- Outstanding security updates.
- Affected systems and components.
- Remediation ownership and status.
- Deferred updates and approved exceptions.
- Unsupported or unpatchable components.
- Verification and closure evidence.

## 8. Compatibility and Change Management

Maintenance must consider the effect of change on existing users, integrations, data, and dependent systems.

### 8.1 Backward compatibility

Changes to APIs, data formats, authentication behavior, integrations, and user-facing functionality shall be assessed for backward compatibility.

Where a breaking change is necessary, the responsible owner shall define an appropriate migration or transition approach.

Relevant consumers and stakeholders must be informed where the change affects their use of the system.

### 8.2 Database and data changes

Database maintenance must follow Database Standards.

Changes involving schema modifications, data transformations, migrations, or destructive operations must consider:

- Data integrity and consistency.
- Transactional behavior.
- Migration ordering and dependencies.
- Backup and recovery requirements.
- Compatibility between application and schema versions.
- Rollback limitations.
- Recovery through corrective or forward migration where rollback is unsafe.

A database rollback must not be assumed safe merely because an application deployment can be reversed.

### 8.3 Deprecation

Features, APIs, dependencies, or components intended for retirement should be deprecated through a controlled process.

Where applicable, the process should include:

- Identification of affected consumers.
- Technical and business justification.
- Communication of the change.
- Alternative or replacement options.
- Migration guidance.
- Transition period based on contractual and operational requirements.
- Verification that retirement will not cause unacceptable disruption.

## 9. Legacy and Unsupported Systems

Durable Impact shall maintain visibility into legacy systems and technologies that remain operational.

Legacy status alone does not automatically require replacement. However, the organization must understand and manage the risks associated with maintaining older systems.

The responsible Technical Lead shall identify, where practicable:

- Software and platform versions.
- Vendor support status.
- Critical dependencies.
- Known security vulnerabilities.
- Availability of updates and patches.
- Operational and business dependencies.
- Compatibility limitations.
- Recovery constraints.
- Replacement or migration options.

Unsupported components require a documented risk assessment.

Possible treatments include:

- Upgrade to a supported version.
- Replace the affected component.
- Isolate or restrict exposure.
- Apply compensating security controls.
- Reduce reliance on the affected functionality.
- Develop a migration or retirement plan.
- Formally accept residual risk through Exception Management where permitted.

Critical or unacceptable risks must be escalated through the appropriate governance process.

Systems that are no longer supportable or economically viable shall be evaluated for retirement under the applicable lifecycle and decommissioning requirements.

## 10. Maintenance Scheduling and Resource Planning

Maintenance shall be planned to balance system stability, business needs, security, and operational cost.

The responsible owner shall consider:

- System criticality and usage patterns.
- Customer and business impact.
- Availability of qualified maintenance personnel.
- Dependencies and external provider schedules.
- Required testing and deployment windows.
- Security exposure and urgency.
- Vendor support and licensing conditions.
- Budget and infrastructure implications.

Maintenance windows should be used where the nature of the change requires them. They are not mandatory for every maintenance activity.

Where planned maintenance may affect users or customers, appropriate notice and communication shall be provided according to business and contractual requirements.

For systems requiring ongoing maintenance commitments, ownership, resourcing, support arrangements, and maintenance responsibilities shall be established and documented.

## 11. Third-Party and Provider Maintenance

Where maintenance is performed by a third party, Durable Impact shall define relevant responsibilities through contracts, service agreements, statements of work, or technical specifications.

Depending on the system and service, agreements should address:

- Maintenance scope and ownership.
- Security update responsibilities.
- Vulnerability notification and remediation.
- Supported versions and end-of-support notification.
- Change approval and release coordination.
- Incident escalation.
- Testing and acceptance evidence.
- Access and credential management.
- Data protection obligations.
- Documentation and knowledge transfer.
- Transition and termination assistance.

Durable Impact shall assess provider maintenance arrangements according to its actual control, contractual rights, and risk exposure.

A provider's claim that a component is maintained does not replace the need to understand its support status and relevant risks.

## 12. Risk-Based Maintenance Requirements

Maintenance controls shall reflect the classification of the affected system and the nature of the proposed change.

| Classification         | Minimum maintenance expectations                                                                                                                                                                                                                                   |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Tier 1 — Standard**  | Maintain traceable work records, appropriate review and testing, controlled deployment, and relevant documentation. Simplified processes may be used for routine low-risk changes.                                                                                 |
| **Tier 2 — Sensitive** | Perform documented impact and risk assessment, appropriate regression and security verification, controlled release approval, and post-deployment validation. Material risks must be escalated.                                                                    |
| **Tier 3 — Critical**  | Apply formal maintenance planning, documented technical and operational impact assessment, appropriately independent review, comprehensive risk-based verification, explicit authorization where required, and documented recovery and post-deployment validation. |

A small change affecting a sensitive security boundary, financial transaction, or critical data flow may require enhanced controls regardless of its size.

Where a maintenance activity materially changes system architecture, classification, or business criticality, the system shall be reassessed under Project Classification.

## 13. Reusable Maintenance Infrastructure

Durable Impact shall progressively establish reusable maintenance assets to reduce repetitive work, improve consistency, and make maintenance processes easier to adopt across projects.

These assets are intended shared engineering capabilities and must be implemented, maintained, and version-controlled. Their inclusion in this policy does not imply that they are already available.

The reusable maintenance foundation should include:

| Asset                                           | Purpose                                                                                                 |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| **Maintenance Request Template**                | Standardizes intake, description, ownership, priority, and status.                                      |
| **Maintenance Impact Assessment**               | Provides a reusable structure for technical, business, security, and operational impact analysis.       |
| **Maintenance Plan Template**                   | Records scope, implementation approach, dependencies, testing, deployment, and recovery considerations. |
| **Maintenance Release Checklist**               | Supports verification of reviews, quality gates, authorization, and post-deployment checks.             |
| **Patch and Update Tracking**                   | Provides visibility into outstanding updates, affected components, owners, and remediation status.      |
| **End-of-Support Register**                     | Tracks unsupported or soon-to-be unsupported technologies and components.                               |
| **Maintenance Calendar**                        | Coordinates planned maintenance activities where scheduling is necessary.                               |
| **Standard Maintenance Runbooks**               | Provides repeatable procedures for common maintenance operations.                                       |
| **Automated Update and Verification Workflows** | Supports dependency updates, patch detection, testing, and deployment through controlled automation.    |
| **Maintenance Reporting**                       | Provides visibility into workload, risks, recurring defects, and outstanding maintenance obligations.   |

### 13.1 Implementation expectations

Reusable assets should be:

- Stored in a controlled and accessible engineering repository.
- Documented with clear usage instructions and ownership.
- Version-controlled and reviewed before adoption.
- Designed for reuse across supported technology profiles.
- Integrated with CI/CD and issue-tracking workflows where practical.
- Configurable according to system classification and project needs.
- Tested and maintained as engineering assets.

Automation must not remove required human judgment or approval for high-risk maintenance activities.

## 14. Maintenance Records and Evidence

Maintenance records must provide sufficient evidence to reconstruct significant maintenance decisions and activities.

Depending on the nature of the work, evidence may include:

- Maintenance request and issue reference.
- Impact and risk assessment.
- Approved implementation plan.
- Source control references and reviewed changes.
- Test results and security verification.
- Release and deployment records.
- Approval decisions.
- Migration and recovery evidence.
- Post-deployment validation.
- Updated technical documentation.
- Outstanding defects, risks, and exceptions.

Records shall be retained according to the Documentation Policy, applicable legal and contractual requirements, and relevant information retention rules.

Sensitive maintenance records, vulnerability details, infrastructure information, and access-related evidence must be protected against unauthorized access.

## 15. Maintenance Performance and Continuous Improvement

Durable Impact shall periodically evaluate the effectiveness of its maintenance practices.

Useful indicators may include:

- Maintenance backlog and aging.
- Recurring defects and incident causes.
- Security remediation status.
- Unsupported component exposure.
- Maintenance-related deployment failures.
- Regression defects introduced by changes.
- Time taken to address significant maintenance risks.
- Proportion of maintenance work requiring emergency intervention.
- Repeated manual maintenance tasks suitable for automation.

Metrics must be interpreted in context. They must not encourage superficial closure, unnecessary changes, or prioritization of easy tasks over important risks.

Maintenance reviews should identify systemic weaknesses, opportunities for automation, recurring technical debt, and areas requiring architectural or operational improvement.

Findings may lead to updates in engineering standards, maintenance processes, technical debt plans, or system roadmaps.

## 16. Exceptions and Non-Compliance

Exceptions to mandatory maintenance requirements must follow the Exception Management Policy.

An exception request must document:

- The requirement affected.
- The reason compliance is not currently feasible.
- The affected system and classification.
- The resulting risks and business impact.
- Compensating controls.
- Responsible owner.
- Remediation or review plan.
- Requested duration and approval.

Exceptions must be time-bound and reassessed according to the approved exception process.

This policy does not authorize the indefinite operation of unsupported or vulnerable components without appropriate risk assessment and approval.

Unauthorized maintenance changes, unreviewed production modifications, deliberate bypass of mandatory controls, or failure to address unacceptable known risks constitute non-compliance and shall be escalated through engineering governance.

## 17. Review and Policy Maintenance

The CTO shall review this policy at least annually and whenever significant changes occur in:

- Engineering governance or organizational responsibilities.
- Software development and maintenance practices.
- Security or regulatory obligations.
- Technology architecture or operational requirements.
- External standards adopted by Durable Impact.
- The organization's risk profile.

Revisions shall be version-controlled and reviewed through the applicable document approval process.

Only the approved version shall be authoritative.

## 18. References and Related Standards

The following standards and guidance inform this policy. Their inclusion does not automatically establish formal adoption, certification, or compliance with every provision.

| Reference                                                                                       | Relevance                                                                                               |
| ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| **ISO/IEC/IEEE 14764:2022 — Software Engineering: Software Life Cycle Processes — Maintenance** | Primary reference for software maintenance processes, activities, planning, and maintenance categories. |
| **ISO/IEC/IEEE 12207:2026 — Systems and Software Engineering: Software Life Cycle Processes**   | Current lifecycle framework covering software development, operation, maintenance, and disposal.        |
| **ISO/IEC 25010:2023 — Product Quality Model**                                                  | Reference model for evaluating software product quality and relevant quality characteristics.           |
| **NIST SP 800-40 Rev. 4 — Guide to Enterprise Patch Management Planning**                       | Guidance for planning, prioritizing, acquiring, installing, and verifying patches and updates.          |
| **NIST SP 800-218 v1.1 — Secure Software Development Framework (SSDF)**                         | Security practices relevant to software development and ongoing maintenance.                            |

The organization shall record any formally adopted external standards, applicable editions, scope, and deviations in the Standards Register.

---

## Approval

| Role                      | Name | Decision | Date |
| ------------------------- | ---- | -------- | ---- |
| Document Owner — CTO      |      | Pending  |      |
| Approving Authority — CTO |      | Pending  |      |

**Approval status:** Draft for Approval

This document becomes an authoritative organizational policy only after formal approval and publication in the controlled engineering repository.
