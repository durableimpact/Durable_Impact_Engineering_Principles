# Engineering Governance

**Document ID:** DI-ENG-GOV-001  
**Document Title:** Engineering Governance  
**Document Owner:** Chief Technology Officer (CTO)  
**Approving Authority:** Chief Technology Officer (CTO)  
**Version:** 1.0  
**Status:** Draft for Approval  
**Classification:** Internal – Engineering Governance  
**Effective Date:** Upon formal approval  
**Review Cycle:** Annual  
**Parent Policy:** DI-ENG-POL-001 – Engineering Policy

---

## 1. Purpose

This document establishes the governance structure, decision-making authority, approval requirements, oversight mechanisms, and accountability arrangements applicable to software engineering activities at Durable Impact SARL.

It translates the principles and mandatory requirements established in the Engineering Policy into an operational governance model.

Its objectives are to:

- Establish clear ownership and accountability for technical decisions and engineering outcomes.
- Define who may propose, review, approve, implement, and authorize engineering activities.
- Ensure that projects follow consistent governance controls throughout their lifecycle.
- Establish appropriate technical, security, quality, and operational approval gates.
- Define how engineering risks, exceptions, and disagreements are escalated.
- Ensure that external contributors and third-party development engagements remain subject to appropriate technical oversight.
- Provide evidence that engineering decisions and approvals have been properly made.

This document applies the principle of centralized technical accountability under the CTO, supported by delegated responsibilities and proportionate controls.

## 2. Governance Model

### 2.1 CTO-led governance

Durable Impact adopts a CTO-led engineering governance model.

The CTO is the principal technical authority responsible for establishing, maintaining, and overseeing the company's engineering standards and practices.

The CTO is accountable for:

- Defining the company's engineering direction and technical standards.
- Establishing and maintaining engineering governance requirements.
- Approving significant architectural and technical decisions.
- Ensuring that security, quality, and operational risks receive appropriate attention.
- Authorizing releases for applications classified as Tier 3 – Critical.
- Reviewing material technical risks and significant exceptions.
- Monitoring compliance with the Engineering Policy and associated standards.
- Ensuring that engineering practices remain aligned with business objectives and operational capabilities.

The CTO may delegate defined responsibilities to qualified personnel. Delegation does not automatically transfer the CTO's overall accountability or override approval requirements explicitly reserved for the CTO.

### 2.2 Delegated execution

Engineering activities may be performed by internal employees, project teams, contractors, development partners, or other authorized contributors.

Responsibilities may be delegated according to competence, project requirements, and risk classification.

Delegation must be sufficiently clear to establish:

- The person or role responsible for performing the activity.
- The person or role accountable for its outcome.
- The required reviewers and approvers.
- The evidence that must be retained.
- Any limitations on the delegated authority.

Delegated authority must be documented where it affects a formal approval, release authorization, security decision, or other material governance activity.

### 2.3 Proportional governance

Governance controls must be proportionate to the business importance, security exposure, technical complexity, and operational risk of the application.

A small project must not be burdened with unnecessary organizational complexity. However, project size does not exempt an application from mandatory security, quality, documentation, and release controls.

Where a team is small and multiple responsibilities are performed by the same individual, compensating controls must be applied when necessary to preserve the integrity of critical decisions.

## 3. Engineering Roles and Responsibilities

The following roles define the principal responsibilities within the engineering governance model.

These are functional roles and do not necessarily require separate employees or formal job titles. One individual may occupy multiple roles where appropriate.

### 3.1 Chief Technology Officer (CTO)

The CTO is the principal technical authority and owner of the engineering governance framework.

Responsibilities include:

- Maintaining the Engineering Policy and associated governance documents.
- Establishing technical standards and engineering priorities.
- Approving significant architecture and technology choices.
- Resolving material technical disagreements.
- Reviewing significant security and operational risks.
- Approving or rejecting material exceptions to engineering requirements.
- Authorizing Tier 3 – Critical releases.
- Retaining the authority to block any release that presents unacceptable technical, security, or operational risk.
- Monitoring engineering compliance and initiating corrective action where necessary.

The CTO may delegate specific reviews and approvals, except where this framework explicitly requires direct CTO authorization.

### 3.2 Product Owner / Project Owner

The Product Owner or Project Owner represents the business objectives and operational needs of a project.

Responsibilities include:

- Defining business objectives and expected outcomes.
- Providing and validating business requirements.
- Prioritizing features and business needs.
- Identifying relevant stakeholders and operational constraints.
- Reviewing proposed solutions from a business perspective.
- Confirming that delivered functionality meets agreed business requirements.
- Coordinating business acceptance and user feedback.
- Communicating changes in scope, priorities, and expected delivery.

The Product Owner may accept business functionality but cannot independently waive mandatory engineering, security, or operational requirements.

Business acceptance does not constitute technical approval or release authorization.

### 3.3 Technical Lead / Project Technical Owner

The Technical Lead is responsible for the technical direction and day-to-day engineering coordination of an assigned project or application.

Responsibilities include:

- Translating approved requirements into technical implementation plans.
- Coordinating developers and other technical contributors.
- Ensuring compliance with approved architecture and engineering standards.
- Reviewing technical designs and implementation decisions.
- Coordinating code reviews and technical testing.
- Monitoring technical debt and implementation risks.
- Ensuring that technical documentation is maintained.
- Coordinating release preparation and technical readiness reviews.
- Authorizing Tier 1 releases and eligible Tier 2 releases within delegated authority.
- Escalating material technical risks and decisions to the CTO.

Where no separate Technical Lead is appointed, the CTO or another formally designated individual assumes these responsibilities.

### 3.4 Developer / Software Engineer

Developers and Software Engineers are responsible for implementing, testing, reviewing, and maintaining software in accordance with approved requirements and engineering standards.

Responsibilities include:

- Implementing assigned functionality.
- Following secure coding and development standards.
- Maintaining appropriate source control practices.
- Writing and maintaining relevant tests.
- Participating in code reviews.
- Documenting material implementation decisions.
- Reporting defects, vulnerabilities, and technical risks.
- Avoiding unauthorized production changes.
- Supporting maintenance and incident resolution.

Developers must not independently approve their own work where an independent review or approval is required by the applicable project controls.

### 3.5 Security Reviewer

The Security Reviewer evaluates security implications of systems, changes, and releases.

Responsibilities include:

- Reviewing security-sensitive designs and implementations.
- Evaluating authentication, authorization, and access-control mechanisms.
- Reviewing data protection and security configurations.
- Assessing vulnerabilities and security findings.
- Supporting threat modeling and security assessments.
- Verifying remediation of identified security issues.
- Providing security recommendations and approval evidence.
- Escalating critical vulnerabilities and unacceptable security risks.

The Security Reviewer may be an internal specialist, a qualified delegated engineer, or an appropriately engaged external security professional.

For high-risk applications, security review should be independent of the person primarily responsible for implementing the relevant change, wherever practicable.

### 3.6 Quality Assurance (QA)

The QA role is responsible for verifying that software meets agreed functional and non-functional quality requirements.

Responsibilities include:

- Reviewing test requirements and acceptance criteria.
- Preparing or coordinating test cases.
- Performing or coordinating functional and regression testing.
- Verifying defect resolution.
- Recording test outcomes and unresolved defects.
- Supporting release readiness assessments.
- Confirming that required quality evidence is available.

Where a dedicated QA resource is unavailable, testing responsibilities may be assigned to qualified team members. Higher-risk changes should receive independent verification wherever practicable.

### 3.7 DevOps / Infrastructure Owner

The DevOps or Infrastructure Owner is responsible for the technical environments and operational mechanisms used to build, deploy, host, and maintain applications.

Responsibilities include:

- Managing development, testing, staging, and production environments.
- Maintaining deployment and CI/CD processes.
- Managing infrastructure configurations.
- Implementing appropriate access controls.
- Supporting monitoring, logging, and observability.
- Managing backup and recovery mechanisms.
- Supporting controlled releases and rollback procedures.
- Maintaining infrastructure and deployment documentation.
- Reporting infrastructure risks and incidents.

Production access and deployment permissions must be restricted to authorized personnel.

### 3.8 External Contributors

External contributors include contractors, consultants, outsourced developers, development agencies, and other third parties engaged to perform engineering work.

Responsibilities include:

- Complying with applicable Durable Impact engineering and security requirements.
- Following approved technical specifications and architecture decisions.
- Using authorized repositories, environments, and access mechanisms.
- Maintaining appropriate implementation and testing documentation.
- Reporting vulnerabilities, incidents, and material technical risks.
- Supporting code reviews, technical assessments, and handovers.
- Transferring agreed deliverables, source code, credentials, and documentation through approved channels.

External contributors do not acquire independent authority to approve company-wide technical standards, waive mandatory controls, or authorize production releases unless explicitly delegated in writing.

Every externally developed application or material component must have an internal Technical Owner designated by Durable Impact.

## 4. Technical Decision-Making Authority

### 4.1 General authority

Technical decisions must be made by individuals with appropriate competence and authority.

The level of approval required depends on the potential impact of the decision.

Routine implementation decisions may be made by developers within approved requirements and architecture.

Material decisions must be reviewed by the Technical Lead or escalated to the CTO where they affect architecture, security, infrastructure, data integrity, or significant operational risk.

### 4.2 Decisions reserved for the CTO

Unless explicitly delegated in writing, the following decisions require CTO approval:

- Establishment or modification of company-wide engineering standards.
- Approval of material architectural changes affecting critical systems.
- Selection or replacement of major technologies where the decision has significant long-term implications.
- Acceptance of material technical risks.
- Approval of exceptions to mandatory engineering requirements.
- Resolution of significant technical disagreements.
- Approval of Tier 3 – Critical production releases.
- Decisions that materially affect the company's technical security posture.

The CTO may consult Product Owners, Technical Leads, security specialists, management, or external experts before making a decision.

### 4.3 Business versus technical authority

Business stakeholders determine business priorities and objectives within their authority.

Technical authorities determine whether proposed solutions meet applicable engineering requirements.

A business stakeholder cannot require a technical team to bypass mandatory security, quality, or release controls merely to meet a delivery deadline.

Where business urgency conflicts with technical readiness, the conflict must be escalated and resolved through the applicable governance process.

### 4.4 Recording technical decisions

Material technical decisions must be documented.

Depending on the nature of the decision, documentation may include:

- Architecture Decision Records (ADRs).
- Technical design documents.
- Security assessment reports.
- Change records.
- Project approval records.
- Risk acceptance records.
- Release authorization records.

The documentation must identify the decision, its rationale, relevant alternatives, risks, approving authority, and date.

## 5. Project and Application Governance

### 5.1 Assignment of ownership

Every software project or application under Durable Impact's responsibility must have:

- A designated business or Project Owner.
- A designated Technical Owner.
- An identified support or operational responsibility.
- An assigned risk classification.
- A documented repository or approved source-code location.
- An identifiable development and maintenance responsibility.

One individual may perform multiple roles in a lean team, provided accountability remains clear.

### 5.2 Project initiation

Before significant development begins, the project must have an appropriately documented initiation record.

At minimum, the record should identify:

- Project purpose and business objectives.
- Scope and principal requirements.
- Stakeholders and intended users.
- Project Owner and Technical Owner.
- Initial technical approach.
- Data and security considerations.
- Dependencies and external services.
- Initial risk classification.
- Expected delivery and operational requirements.

The level of detail should be proportionate to project complexity and risk.

### 5.3 Existing applications

Applications inherited, acquired, or developed before the adoption of this framework remain within its scope.

Their governance must be established through a proportionate assessment covering, at minimum:

- Ownership and technical responsibility.
- Architecture and technology stack.
- Source-code availability and repository control.
- Security posture and known vulnerabilities.
- Data handling and access controls.
- Deployment and infrastructure arrangements.
- Testing and quality assurance.
- Documentation and operational readiness.
- Backup, recovery, and maintenance arrangements.

Identified gaps must be recorded and prioritized according to risk.

The adoption of this framework does not automatically require a complete rewrite or immediate remediation of every legacy issue. Critical risks and vulnerabilities must receive priority, and remediation must be tracked through an appropriate plan.

### 5.4 Project classification

Every project or application must be assigned an engineering risk classification in accordance with `01-governance/project-classification.md`.

The classification determines the level of review, evidence, approval, and operational control required.

The classification must be reviewed when material changes occur, including changes to:

- Data sensitivity.
- User population or access privileges.
- Business criticality.
- Financial or operational impact.
- External integrations.
- Hosting or infrastructure exposure.
- Regulatory or contractual obligations.

Release authorization requirements are defined in Section 6.7 of this document.

## 6. Engineering Approval Gates

Projects must pass applicable approval gates before progressing to the next material stage of the engineering lifecycle.

Approval gates are control points. They are not intended to create unnecessary bureaucracy, but to ensure that material risks are identified and addressed before they become more expensive or difficult to correct.

### 6.1 G1 – Project Initiation

**Objective:** Confirm that the project has a defined purpose, ownership, scope, and initial governance arrangement.

Minimum requirements:

- Business objectives and initial requirements are documented.
- Project Owner and Technical Owner are identified.
- Initial project classification is established.
- Key stakeholders and dependencies are identified.
- Initial technical and operational considerations are recorded.

**Approval:** Project Owner confirms business initiation; Technical Lead or CTO confirms technical ownership and initial governance arrangements.

**Evidence:** Project brief or equivalent initiation record.

### 6.2 G2 – Architecture Approval

**Objective:** Confirm that the proposed architecture is appropriate for the project's requirements and risk profile.

Minimum requirements:

- Proposed architecture is documented.
- Major technology choices are justified.
- Data storage and integration approaches are identified.
- Security and access-control considerations are addressed.
- Infrastructure and deployment implications are understood.
- Significant technical risks and dependencies are documented.

**Approval:** Technical Lead for routine projects; CTO for material, high-impact, or Tier 3 architectural decisions.

**Evidence:** Architecture document, diagrams, ADRs, and relevant risk assessments.

### 6.3 G3 – Development Readiness

**Objective:** Confirm that the project is ready for controlled implementation.

Minimum requirements:

- Requirements and acceptance criteria are sufficiently defined.
- Source-code repository and access permissions are established.
- Development environment is available.
- Coding and security standards are communicated.
- Development and review workflow is established.
- Relevant testing expectations are defined.

**Approval:** Technical Lead or formally designated Project Technical Owner.

**Evidence:** Requirements, repository configuration, development workflow, and readiness checklist.

### 6.4 G4 – Quality Verification

**Objective:** Confirm that the implementation has undergone appropriate quality verification.

Minimum requirements:

- Required functional tests have been completed.
- Relevant regression tests have been performed.
- Code review requirements have been satisfied.
- Critical defects have been resolved.
- Remaining defects and limitations are documented.
- Acceptance criteria have been evaluated.

**Approval:** QA or designated reviewer, with Technical Lead confirmation of technical readiness.

**Evidence:** Test results, code review records, defect reports, and acceptance evidence.

### 6.5 G5 – Security Verification

**Objective:** Confirm that applicable security requirements have been addressed before release.

Minimum requirements:

- Relevant security controls have been reviewed.
- Authentication and authorization behavior has been evaluated.
- Sensitive data handling has been assessed.
- Relevant vulnerabilities have been identified and addressed.
- Security findings have been recorded and classified.
- Unresolved risks have been escalated through the appropriate process.

**Approval:** Security Reviewer or formally designated qualified reviewer. Material security risks require CTO review and decision.

**Evidence:** Security checklist, assessment results, vulnerability reports, remediation records, and risk decisions.

The depth of verification must reflect the application's risk classification and the nature of the change.

### 6.6 G6 – Release Readiness

**Objective:** Confirm that the application or change is ready for controlled deployment.

Minimum requirements:

- Applicable quality and security gates have been completed.
- Release scope and version are identified.
- Deployment procedure is documented.
- Environment and configuration requirements are verified.
- Database migrations and data-impacting changes are reviewed.
- Backup and rollback arrangements are established where applicable.
- Monitoring and operational support arrangements are available.
- Outstanding risks and limitations are documented.
- Required business acceptance has been obtained.

**Approval:** Technical Lead, with required QA, security, and operational confirmations.

**Evidence:** Release checklist, test results, security evidence, deployment plan, rollback plan, and business acceptance record where applicable.

Passing G6 does not itself authorize deployment. Production authorization must follow Section 6.7.

### 6.7 G7 – Production Authorization

**Objective:** Ensure that production deployments are explicitly authorized by a person with the appropriate authority for the application's risk classification.

Production release authorization follows a mandatory risk-based model.

| Application classification | Release authorization authority                    | Required conditions                                                                                                    |
| -------------------------- | -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **Tier 1 – Standard**      | Technical Lead or formally delegated Release Owner | Required quality and security gates must be completed, and release readiness must be confirmed.                        |
| **Tier 2 – Sensitive**     | Technical Lead or formally delegated authority     | Required security and quality approvals must be obtained. Material risks require explicit CTO approval before release. |
| **Tier 3 – Critical**      | Chief Technology Officer (CTO)                     | Explicit CTO authorization is mandatory following technical, security, and operational readiness reviews.              |

The following rules apply to every classification:

1. **Mandatory gates cannot be bypassed.** No release may proceed without satisfying the applicable mandatory quality and security requirements.
2. **CTO retains veto authority.** The CTO may block any release presenting unacceptable technical, security, data-protection, or operational risk, regardless of the assigned classification or delegated release authority.
3. **Authorization must be recorded.** The release record must identify the application, version or change, classification, authorizing person, authorization date, and relevant readiness evidence.
4. **Delegation must be explicit.** A person exercising delegated release authority must have been formally designated for that responsibility.
5. **Business acceptance is not release authorization.** Approval by a Product Owner or business stakeholder cannot replace the required technical and security authorization.
6. **Unresolved material risks must be escalated.** They cannot be silently accepted by a release owner who lacks the required authority.

**Emergency deployments**

Emergency deployments may follow an expedited change process when necessary to restore service, contain an incident, or address an urgent security or operational threat.

However:

- The deployment must be limited to what is necessary to address the emergency.
- The responsible technical authority must be informed and the applicable authorization obtained as circumstances permit.
- The reason, scope, affected systems, and actions taken must be recorded.
- The deployment must receive retrospective technical and security review.
- Necessary testing, documentation, and corrective actions must be completed after stabilization.
- The CTO must be informed of material emergency deployments and associated risks.

Emergency procedures are not a general alternative to normal release governance.

**Evidence:** Release authorization record, completed release checklist, deployment record, and any applicable emergency change record.

### 6.8 G8 – Operational Acceptance

**Objective:** Confirm that the application or release has been appropriately handed over for production operation and maintenance.

Minimum requirements:

- Production deployment has been verified.
- Monitoring and logging are functioning as required.
- Operational documentation is available.
- Backup and recovery arrangements are confirmed where applicable.
- Support ownership and escalation paths are defined.
- Known operational risks and limitations are recorded.
- Required technical handover has been completed.

**Approval:** Technical Lead and designated Operational Owner, with CTO oversight for critical applications.

**Evidence:** Operational readiness checklist, deployment verification, monitoring evidence, and handover documentation.

## 7. Review and Approval Requirements

### 7.1 General review principles

Reviews and approvals must be appropriate to the nature and risk of the activity.

The person performing work must not be the sole reviewer and approver of that same work where independent review is required.

For low-risk work in a small team, a proportionate review may be sufficient. For critical systems, material security changes, and high-impact releases, stronger separation of duties must be applied wherever practicable.

### 7.2 Code review

Code changes must undergo review in accordance with the company's Code Review Standard.

Reviews should consider:

- Correctness and maintainability.
- Compliance with approved architecture.
- Security implications.
- Error handling and data integrity.
- Performance and reliability where relevant.
- Test coverage and test results.
- Documentation requirements.
- Unintended side effects.

Changes must not be merged into protected production branches or released through uncontrolled processes where applicable review requirements remain outstanding.

### 7.3 Architecture review

Architecture reviews are required when decisions materially affect:

- System structure or major components.
- Data models or data ownership.
- External integrations.
- Authentication or authorization mechanisms.
- Infrastructure and hosting.
- Scalability, availability, or resilience.
- Security boundaries.
- Long-term maintainability.

The Technical Lead coordinates routine architecture reviews. Material decisions must be escalated to the CTO.

### 7.4 Security review

Security reviews must be performed at a depth proportionate to the application's risk and the nature of the proposed change.

Security approval does not eliminate the responsibility of developers and technical owners to follow secure engineering practices.

### 7.5 Approval evidence

Approvals must be traceable.

Acceptable evidence may include:

- Recorded approvals in the project management system.
- Pull request approvals.
- Signed review records.
- Approved release checklists.
- Architecture decision records.
- Security assessment records.
- Formal written authorization.

Verbal approval alone is insufficient for material decisions. Where an emergency makes immediate written documentation impractical, the decision must be recorded retrospectively as soon as reasonably possible.

## 8. Security and Risk Escalation

### 8.1 General risk escalation

Any team member, contractor, or authorized contributor who identifies a material technical, security, data, or operational risk must report it to the Technical Lead or designated technical authority.

Risks must not be ignored, concealed, or left undocumented merely because they may delay delivery.

### 8.2 Critical security findings

Critical vulnerabilities, suspected compromise, unauthorized access, exposure of sensitive information, or other severe security incidents must be escalated immediately to the CTO and relevant operational or security personnel.

Where an incident is active, containment and incident-response procedures must take priority over routine project activities.

### 8.3 High-impact technical risks

Risks that may materially affect availability, data integrity, financial operations, business continuity, or security must be escalated to the CTO.

Examples include:

- Uncontrolled production access.
- Loss or corruption of important business data.
- Unreliable backup or recovery arrangements.
- Critical infrastructure failures.
- Significant architectural weaknesses.
- Unsupported or severely vulnerable dependencies.
- Uncontrolled external integrations.

### 8.4 Risk documentation

Material risks must be recorded with:

- A description of the risk.
- Affected application or component.
- Potential impact and likelihood.
- Existing controls.
- Proposed remediation or mitigation.
- Responsible owner.
- Target resolution date.
- Current status.
- Acceptance authority, where applicable.

### 8.5 Risk acceptance

Risk acceptance must follow the Exception Management and Risk Acceptance procedure.

No individual may accept a risk beyond their delegated authority.

Risks involving mandatory security requirements, critical applications, or material business exposure must be escalated to the CTO.

## 9. Change Governance

### 9.1 Controlled changes

Changes to software, architecture, infrastructure, configurations, databases, and production environments must be controlled according to their potential impact.

Changes must be traceable to an identifiable request, issue, incident, or approved engineering activity.

### 9.2 Change assessment

Before implementation or deployment, material changes must be assessed for:

- Functional impact.
- Architectural impact.
- Security implications.
- Data integrity and migration requirements.
- Infrastructure and configuration implications.
- Compatibility and integration risks.
- Testing requirements.
- Deployment and rollback considerations.

### 9.3 Change approval

Routine changes may be approved by the Technical Lead within delegated authority.

Changes affecting critical architecture, security boundaries, sensitive data, or production infrastructure must receive the appropriate additional review and approval.

Changes requiring production deployment must also comply with Section 6.7.

### 9.4 Emergency changes

Emergency changes must be restricted to the minimum necessary intervention.

The responsible technical authority must ensure that:

- The reason for the emergency is documented.
- The affected system and expected impact are identified.
- Appropriate authorization is obtained as circumstances permit.
- Actions and modifications are recorded.
- Post-deployment verification is performed.
- A retrospective review is completed.

Emergency changes must not become an informal route for bypassing normal engineering controls.

## 10. External Contributor Governance

### 10.1 Applicability

External contributors performing software development, infrastructure management, security assessments, maintenance, or other technical services on behalf of Durable Impact must comply with applicable engineering governance requirements.

### 10.2 Contractual incorporation

Applicable standards and obligations must be incorporated into the relevant contractual or engagement documents.

These may include:

- Service agreements.
- Contracts.
- Statements of Work (SOWs).
- Technical specifications.
- Security schedules.
- Project delivery requirements.
- Confidentiality and data-protection commitments.

The engagement documents should clearly define deliverables, ownership, access, security responsibilities, documentation, testing, acceptance, and handover requirements.

### 10.3 Internal technical ownership

Every externally developed application or material software component must have an internal Durable Impact Technical Owner.

The Technical Owner is responsible for coordinating technical oversight, reviewing deliverables, ensuring required evidence is obtained, and escalating issues.

### 10.4 Acceptance of external deliverables

External deliverables must not be accepted solely on the basis that they have been delivered or demonstrated.

Acceptance must consider, as applicable:

- Source-code availability and ownership rights.
- Architecture and implementation quality.
- Security requirements.
- Test results.
- Documentation.
- Deployment and operational readiness.
- Dependency and licensing considerations.
- Handover and maintenance arrangements.

### 10.5 Third-party services and platforms

Third-party services must be evaluated according to their importance, data access, operational role, and the degree of control Durable Impact can exercise.

Where a third-party provider limits direct control, Durable Impact must assess available contractual, technical, and operational safeguards.

The absence of direct control does not eliminate the need to understand and manage the associated risk.

### 10.6 Access termination and handover

Upon completion or termination of an engagement:

- Unnecessary access must be revoked.
- Credentials and secrets must be rotated where appropriate.
- Source code and agreed deliverables must be transferred.
- Required documentation must be handed over.
- Outstanding vulnerabilities and known limitations must be disclosed.
- Relevant infrastructure and operational responsibilities must be reassigned.

## 11. Engineering Compliance Oversight

### 11.1 Compliance responsibility

The CTO is responsible for overseeing compliance with this document and the broader Engineering Policy.

Compliance monitoring may be delegated to Technical Leads, project owners, security reviewers, QA personnel, or other qualified individuals.

### 11.2 Compliance evidence

Engineering teams must maintain sufficient evidence to demonstrate that applicable requirements have been followed.

Evidence may include:

- Project initiation records.
- Requirements and acceptance criteria.
- Architecture documents and ADRs.
- Repository and access-control records.
- Code review records.
- Automated and manual test results.
- Security assessments.
- Release and deployment approvals.
- Incident reports.
- Operational documentation.
- Exception and risk acceptance records.

The required evidence must be proportionate to project classification and risk.

### 11.3 Compliance reviews

The CTO or a designated reviewer may conduct engineering compliance reviews.

Reviews may examine:

- Adherence to engineering standards.
- Project and application ownership.
- Security and quality controls.
- Source-code and access management.
- Release authorization practices.
- Documentation completeness.
- Production operations and maintenance.
- External contributor compliance.
- Outstanding exceptions and remediation actions.

### 11.4 Corrective actions

Where non-compliance is identified, the responsible Technical Owner must propose and implement appropriate corrective actions.

Each material finding should have:

- A description.
- A risk classification or priority.
- An assigned owner.
- A remediation action.
- A target completion date.
- A verification method.
- A recorded closure decision.

Critical risks must be escalated without waiting for routine review cycles.

### 11.5 Reporting

The CTO may maintain an engineering governance overview covering:

- Application and project inventory.
- Project classifications.
- Approval and compliance status.
- Significant security and technical risks.
- Open exceptions.
- Critical defects and vulnerabilities.
- Production incidents.
- Remediation progress.
- Outstanding technical debt.

Reporting frequency and detail may be adjusted according to company needs and operational maturity.

## 12. Conflict Resolution and Escalation

### 12.1 Technical disagreements

Technical disagreements should first be addressed by the individuals directly involved.

Where agreement cannot be reached, the matter must be escalated to the Technical Lead or Project Technical Owner.

Material disagreements involving architecture, security, data integrity, or operational risk must be referred to the CTO.

### 12.2 Business and technical conflicts

Where a business request conflicts with mandatory engineering requirements, the Technical Lead must explain the relevant risks and propose a compliant alternative.

If the conflict remains unresolved, it must be escalated to the CTO and relevant business authority.

Business urgency does not automatically justify bypassing mandatory technical controls.

### 12.3 Final technical authority

The CTO is the final technical decision-making authority within the CTO's organizational mandate.

Where a decision has financial, contractual, legal, or organizational implications beyond the CTO's delegated powers, the relevant company management authority must be consulted or must provide the required approval.

### 12.4 Disagreement with a decision

A person who disagrees with a technical decision may request reconsideration by presenting relevant evidence, risks, and alternatives.

The decision and its rationale must be documented where material.

No contributor may independently disregard an authorized governance decision.

## 13. Governance Documentation and Record Keeping

### 13.1 Authoritative records

Engineering governance records must be maintained in approved company repositories or systems.

The authoritative version of governance documents is the version-controlled Markdown source maintained in the engineering governance repository, unless another controlled system is formally designated.

### 13.2 Required records

Records must be maintained as applicable for:

- Project initiation and ownership.
- Project classification.
- Requirements and acceptance criteria.
- Architecture and technical decisions.
- Security assessments and findings.
- Code reviews and testing.
- Release readiness and authorization.
- Production changes.
- Incidents and remediation.
- Exceptions and risk acceptance.
- External contributor deliverables and handovers.
- Compliance reviews and audit findings.

### 13.3 Traceability

Material decisions and approvals must be traceable to the relevant project, application, release, or change.

Records should identify the responsible and approving persons, decision date, scope, and supporting evidence.

### 13.4 Confidentiality and access

Access to governance records must be controlled according to their sensitivity.

Audit reports, vulnerability details, security assessments, credentials, and infrastructure-sensitive information must receive appropriate access restrictions.

Records must not be exposed to external contributors or unauthorized personnel merely because they have access to a project repository.

### 13.5 Retention

Governance records must be retained for a period consistent with applicable contractual, legal, regulatory, and company requirements.

Where no specific retention period has been established, the CTO may define an appropriate period in coordination with the relevant company authority.

## 14. Governance Effectiveness

### 14.1 Continuous improvement

Engineering governance must evolve as the company's projects, technologies, risks, and operational maturity change.

The CTO is responsible for periodically evaluating whether the governance model remains practical and effective.

### 14.2 Effectiveness indicators

The CTO may use indicators such as:

- Percentage of applications with designated Technical Owners.
- Percentage of projects with documented classification.
- Compliance with required approval gates.
- Completion rate of code reviews and required testing.
- Number and severity of unresolved security findings.
- Number of unauthorized or unrecorded production changes.
- Release failure and rollback rates.
- Incident frequency and resolution performance.
- Documentation and handover completeness.
- Age and remediation status of material technical debt.
- Number and age of open governance exceptions.

These indicators should support meaningful oversight rather than create reporting activity without operational value.

### 14.3 Governance review

A formal review of this document must take place at least annually, or earlier where significant changes occur.

Review triggers include:

- Material changes to the company's engineering structure.
- Introduction of substantially different technologies or delivery models.
- Significant security or operational incidents.
- Changes to applicable legal or contractual obligations.
- Repeated governance failures.
- Lessons learned from audits or project assessments.

## 15. Related Documents

This document must be read together with the following governance documents, as they become available and are approved:

| Document                       | Repository path                                              | Purpose                                                                            |
| ------------------------------ | ------------------------------------------------------------ | ---------------------------------------------------------------------------------- |
| Engineering Policy             | `01-governance/engineering-policy.md`                        | Establishes the company's overarching engineering requirements and authority.      |
| Roles and Responsibilities     | `01-governance/roles-and-responsibilities.md`                | Defines detailed role ownership and the RACI accountability matrix.                |
| Project Classification         | `01-governance/project-classification.md`                    | Defines risk tiers and classification criteria.                                    |
| Engineering Principles         | `01-governance/engineering-principles.md`                    | Establishes guiding engineering principles.                                        |
| Standards Register             | `01-governance/standards-register.md`                        | Maintains the inventory of applicable engineering standards and documents.         |
| Exception Management           | `01-governance/exception-management.md`                      | Defines the process for requesting, reviewing, approving, and tracking exceptions. |
| Software Development Lifecycle | `02-development-lifecycle/software-development-lifecycle.md` | Defines the controlled software delivery lifecycle.                                |
| Architecture Approval          | `02-development-lifecycle/architecture-approval.md`          | Defines architecture review and approval procedures.                               |
| Release Management             | `02-development-lifecycle/release-management.md`             | Defines detailed release and change-management procedures.                         |
| Quality Gates                  | `05-quality-assurance/quality-gates.md`                      | Defines mandatory quality verification requirements.                               |
| Security Governance            | `04-security/security-governance.md`                         | Establishes security governance requirements.                                      |
| Production Readiness           | `07-production-operations/production-readiness.md`           | Defines production readiness and operational acceptance requirements.              |

Where a related document establishes a more detailed procedure, that document must be applied consistently with this governance framework and the Engineering Policy.

In case of conflict, the Engineering Policy takes precedence over this document, and this document takes precedence over subordinate procedures and implementation guidance, unless a higher company authority establishes otherwise.

## 16. Approval

This document is submitted for approval by the Chief Technology Officer of Durable Impact SARL.

Upon approval:

- The document becomes an applicable engineering governance standard.
- Relevant engineering personnel and project owners must comply with its requirements.
- Applicable external contributor engagements must incorporate the relevant requirements.
- Existing applications must be assessed and brought into alignment through proportionate remediation plans.
- Subsequent revisions must follow the company's document-control and approval process.

**Approving Authority:** Chief Technology Officer (CTO)  
**Approval Status:** Pending  
**Approval Date:** To be completed upon approval  
**Effective Date:** Upon formal approval

---

## Revision History

| Version | Date             | Description                                                                                                                                                                                       | Author / Owner | Status             |
| ------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | ------------------ |
| 1.0     | 27 November 2026 | Initial governance framework defining engineering roles, decision-making authority, approval gates, release authorization, escalation, external contributor oversight, and compliance monitoring. | CTO            | Draft for Approval |
