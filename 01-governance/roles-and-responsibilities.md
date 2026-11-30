# Engineering Roles and Responsibilities

**Document ID:** DI-ENG-RACI-001  
**Document Title:** Engineering Roles and Responsibilities  
**Document Owner:** Chief Technology Officer (CTO)  
**Approving Authority:** Chief Technology Officer (CTO)  
**Version:** 1.0  
**Status:** Draft for Approval  
**Classification:** Internal – Engineering Governance  
**Effective Date:** Upon formal approval  
**Review Cycle:** Annual  
**Parent Policy:** DI-ENG-POL-001 – Engineering Policy  
**Related Governance Document:** DI-ENG-GOV-001 – Engineering Governance

---

## 1. Purpose

This document defines the roles, responsibilities, accountability boundaries, and working relationships applicable to software engineering activities at Durable Impact SARL.

It establishes a consistent responsibility model for all software projects and applications under the company's responsibility, regardless of whether they are developed internally, by contractors, through development partnerships, or through third-party providers.

Its objectives are to:

- Establish clear ownership of engineering activities and deliverables.
- Define the responsibilities and authority of each engineering role.
- Prevent ambiguity, duplication, and gaps in accountability.
- Establish a consistent method for assigning responsibility through a RACI matrix.
- Clarify technical, business, security, quality, and operational approval boundaries.
- Define how responsibilities may be combined in lean teams.
- Establish appropriate separation of duties for sensitive and critical systems.
- Ensure that external contributors remain subject to internal technical accountability.

This document must be applied together with the Engineering Policy and Engineering Governance documents.

## 2. Scope and Applicability

This document applies to:

- All new software development projects.
- Existing and inherited applications.
- Internal software engineering teams.
- Contractors and outsourced development teams.
- Development partners and technical consultants.
- Personnel responsible for architecture, security, QA, infrastructure, deployment, and production operations.
- Third-party systems and integrations for which Durable Impact has engineering or operational responsibility.

The responsibilities defined here apply throughout the software development and operational lifecycle, from project initiation to retirement.

The RACI matrix defines functional responsibilities, not necessarily separate organizational positions. A person may occupy multiple roles, provided that accountability and required approval controls remain effective.

## 3. RACI Methodology

Durable Impact uses the RACI model to clarify responsibility for engineering activities.

| Designation         | Meaning           | Description                                                                                                                        |
| ------------------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **R – Responsible** | Performs the work | The role or individual that executes the activity or produces the required deliverable.                                            |
| **A – Accountable** | Owns the outcome  | The role ultimately answerable for the activity's completion and correctness, including ensuring that required decisions are made. |
| **C – Consulted**   | Provides input    | A role whose advice or expertise must be sought before the activity or decision is finalized.                                      |
| **I – Informed**    | Receives updates  | A role that must be kept aware of decisions, progress, or outcomes.                                                                |

### 3.1 RACI assignment rules

The following rules apply:

1. Every activity must have an identifiable accountable role.
2. Each activity should have exactly one Accountable (A) role wherever practicable.
3. One or more roles may be Responsible (R), depending on the work involved.
4. Consulted (C) roles must be engaged before a decision where their input is relevant.
5. Informed (I) roles must receive appropriate updates without necessarily participating in the decision.
6. An Accountable role may also be Responsible where the same individual performs and owns the activity.
7. RACI assignments do not independently grant authority to approve exceptions, accept risks, or authorize releases where another governance document reserves that authority.
8. Mandatory approvals remain governed by the Engineering Governance document and applicable subordinate standards.

### 3.2 Interpretation of accountability

Accountability means ownership of the outcome. It does not necessarily mean that the accountable person personally performs the work.

For example, a Technical Lead may be accountable for the technical quality of a deliverable while developers perform the implementation and testing.

Similarly, a Product Owner may be accountable for business requirements while the Technical Lead is accountable for the technical solution.

Business accountability and technical accountability must not be confused.

## 4. Defined Engineering Roles

### 4.1 Chief Technology Officer (CTO)

**Role:** Principal technical authority and owner of engineering governance.

The CTO establishes the company's engineering direction, maintains the governance framework, and oversees compliance with engineering requirements.

Key responsibilities:

- Own and maintain the engineering governance framework.
- Establish company-wide engineering standards and policies.
- Define technical direction and strategic technology priorities.
- Approve material architectural and technical decisions.
- Review significant security, infrastructure, and operational risks.
- Approve material exceptions and risk acceptance within the CTO's authority.
- Authorize production releases for Tier 3 – Critical applications.
- Retain authority to block any release presenting unacceptable risk.
- Resolve material technical disagreements.
- Oversee engineering compliance, audits, and remediation.
- Ensure appropriate technical ownership across the application portfolio.
- Report significant engineering risks and governance matters to company management.

The CTO may delegate specific technical responsibilities, but such delegation must not contradict authority explicitly reserved to the CTO.

### 4.2 Product Owner / Project Owner

**Role:** Business owner of a project, product, or application.

The Product Owner represents the business objectives and intended value of the system.

Key responsibilities:

- Define business objectives and expected outcomes.
- Identify stakeholders and user needs.
- Define and prioritize business requirements.
- Establish business acceptance criteria.
- Validate delivered functionality against agreed requirements.
- Coordinate business acceptance and user feedback.
- Communicate changes in scope and priorities.
- Participate in project planning and delivery reviews.
- Identify business and operational constraints.
- Confirm business readiness for adoption or use.

The Product Owner does not have independent authority to waive mandatory technical, security, or quality controls.

### 4.3 Technical Lead / Project Technical Owner

**Role:** Technical owner of an assigned project or application.

The Technical Lead coordinates technical execution and ensures that the solution follows approved engineering requirements.

Key responsibilities:

- Translate requirements into technical implementation plans.
- Coordinate developers and technical contributors.
- Maintain technical ownership of the application.
- Ensure adherence to approved architecture and standards.
- Coordinate technical reviews and code quality.
- Oversee testing and defect resolution.
- Track technical risks and technical debt.
- Ensure technical documentation is maintained.
- Coordinate security and operational reviews.
- Prepare and assess release readiness.
- Exercise delegated release authorization for eligible classifications.
- Escalate material technical risks and decisions to the CTO.
- Coordinate technical handover and maintenance.

The Technical Lead is the primary point of technical accountability for the assigned application unless another arrangement is formally established.

### 4.4 Developer / Software Engineer

**Role:** Implementation and maintenance of software components.

Key responsibilities:

- Implement assigned requirements and technical specifications.
- Follow approved architecture and coding standards.
- Apply secure coding practices.
- Maintain source-code quality and traceability.
- Write and maintain automated or manual tests as applicable.
- Participate in code reviews.
- Document relevant implementation decisions.
- Report defects, vulnerabilities, and technical risks.
- Support deployment and troubleshooting.
- Participate in maintenance and incident resolution.
- Avoid unauthorized changes to production systems.

Developers are responsible for the quality of their contributions, even when a Technical Lead or reviewer is accountable for the overall deliverable.

### 4.5 Security Reviewer

**Role:** Review and assessment of security risks and controls.

Key responsibilities:

- Review security-sensitive architecture and changes.
- Assess authentication and authorization controls.
- Evaluate data protection and security configurations.
- Support threat modeling and security assessments.
- Review vulnerability findings and remediation.
- Assess security implications of external integrations.
- Provide security recommendations and review evidence.
- Escalate critical security findings.
- Confirm completion of required security verification.

The Security Reviewer may be an internal specialist, a qualified delegated engineer, or an appropriately engaged external professional.

For critical or sensitive systems, the review should be independent of the primary implementation responsibility wherever practicable.

### 4.6 Quality Assurance (QA)

**Role:** Verification of software quality and compliance with defined acceptance criteria.

Key responsibilities:

- Review test requirements and acceptance criteria.
- Prepare or coordinate test plans and cases.
- Perform functional and regression testing.
- Verify defect resolution.
- Assess test results and outstanding defects.
- Support quality gate reviews.
- Maintain test evidence.
- Report quality risks and release limitations.

Where a dedicated QA resource is unavailable, the Technical Lead may assign testing responsibilities to qualified team members, with independent verification applied where risk warrants it.

### 4.7 DevOps / Infrastructure Owner

**Role:** Ownership of development, deployment, hosting, and infrastructure operations.

Key responsibilities:

- Manage development, testing, staging, and production environments.
- Maintain CI/CD pipelines and deployment mechanisms.
- Manage infrastructure configurations.
- Implement infrastructure access controls.
- Maintain environment and deployment documentation.
- Support monitoring, logging, and observability.
- Manage backup and recovery arrangements.
- Support production releases and rollback procedures.
- Report infrastructure vulnerabilities and operational risks.
- Support incident response and recovery.

Production access must be restricted to authorized personnel and governed by the relevant security and access-management requirements.

### 4.8 External Contributor

**Role:** External delivery of software, technical services, or engineering expertise.

External contributors include contractors, consultants, development agencies, outsourced teams, and other third-party technical providers.

Key responsibilities:

- Comply with applicable Durable Impact engineering standards.
- Follow approved technical specifications and architecture decisions.
- Use authorized repositories and environments.
- Implement and test assigned deliverables.
- Provide source code, documentation, and required evidence.
- Participate in technical reviews and acceptance processes.
- Report defects, vulnerabilities, and incidents.
- Support handover and knowledge transfer.
- Comply with contractual security, confidentiality, and data-protection obligations.

External contributors are accountable for their contractual deliverables but do not replace the internal accountability of Durable Impact's designated Project Owner or Technical Owner.

## 5. Role Assignment and Combination

### 5.1 Assignment requirements

Every project or application must have identifiable responsibility for:

- Business ownership.
- Technical ownership.
- Software implementation.
- Security review.
- Quality verification.
- Deployment and infrastructure.
- Production support and maintenance.

Not every responsibility requires a dedicated employee. The CTO may formally assign multiple responsibilities to one person based on project size, complexity, available expertise, and risk.

### 5.2 Combining roles

The following combinations may be appropriate in a lean engineering team:

- CTO and Technical Lead.
- Technical Lead and Developer.
- Technical Lead and DevOps / Infrastructure Owner.
- Developer and QA.
- Technical Lead and QA for low-risk projects.
- Security Reviewer and Technical Lead for routine, low-risk reviews where no material conflict exists.

Role combination must not be used to eliminate mandatory independent reviews or approvals.

### 5.3 Separation of duties

For Tier 2 – Sensitive and Tier 3 – Critical applications, greater separation of duties is expected.

Where practicable:

- The author of a material code change should not be its sole reviewer.
- Security-sensitive changes should receive review independent of the primary implementer.
- Production deployment authorization should be exercised by an authorized person other than the implementer where practical.
- Critical release readiness should receive technical, security, and operational review.
- Material risk acceptance must be performed by the authority designated in the governance framework.

Where full separation is not possible, compensating controls must be documented. These may include additional CTO review, independent external assessment, enhanced automated testing, or retrospective verification.

### 5.4 Formal designation

The CTO or an authorized delegate must ensure that project roles are assigned and recorded.

Assignments may be documented in:

- Project briefs.
- Project governance records.
- Technical ownership registers.
- Project management systems.
- Approved Statements of Work.
- Other controlled project records.

Changes in ownership must be communicated to relevant stakeholders and reflected in the applicable records.

## 6. RACI Responsibility Matrix

### 6.1 Matrix conventions

The following abbreviations are used:

| Abbreviation | Role                                     |
| ------------ | ---------------------------------------- |
| **CTO**      | Chief Technology Officer                 |
| **PO**       | Product Owner / Project Owner            |
| **TL**       | Technical Lead / Project Technical Owner |
| **DEV**      | Developer / Software Engineer            |
| **SEC**      | Security Reviewer                        |
| **QA**       | Quality Assurance                        |
| **OPS**      | DevOps / Infrastructure Owner            |
| **EXT**      | External Contributor                     |

The matrix describes the default allocation of responsibilities. Project-specific assignments may be documented where the nature of a project requires a different arrangement, provided that the change does not conflict with mandatory governance authority.

### 6.2 Governance and project initiation

| Activity                                     | CTO | PO  | TL  | DEV | SEC | QA  | OPS | EXT |
| -------------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
| Establish engineering policies and standards | A/R | I   | C   | I   | C   | C   | C   | I   |
| Maintain engineering governance framework    | A/R | I   | C   | I   | C   | C   | C   | I   |
| Define business objectives                   | C   | A/R | C   | I   | I   | I   | I   | I   |
| Identify project stakeholders                | C   | A/R | C   | I   | I   | I   | I   | I   |
| Define project scope and priorities          | C   | A/R | C   | I   | I   | I   | I   | I   |
| Prepare project brief                        | C   | A   | R   | I   | C   | C   | C   | C   |
| Assign technical ownership                   | A   | C   | R   | I   | I   | I   | I   | I   |
| Classify project risk                        | A   | C   | R   | I   | C   | C   | C   | I   |
| Establish project responsibilities           | A   | C   | R   | I   | C   | C   | C   | I   |
| Approve project initiation                   | C   | A   | R   | I   | I   | I   | I   | I   |

### 6.3 Requirements and architecture

| Activity                                  | CTO | PO  | TL  | DEV | SEC | QA  | OPS | EXT |
| ----------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
| Gather business requirements              | I   | A/R | C   | C   | I   | C   | I   | C   |
| Define functional requirements            | I   | A   | R   | C   | I   | C   | I   | C   |
| Define technical requirements             | C   | C   | A/R | C   | C   | C   | C   | C   |
| Define acceptance criteria                | I   | A   | R   | C   | I   | C   | I   | C   |
| Prepare architecture proposal             | C   | I   | A/R | C   | C   | I   | C   | C   |
| Approve routine architecture              | C   | I   | A/R | I   | C   | I   | C   | I   |
| Approve material or critical architecture | A   | C   | R   | I   | C   | I   | C   | I   |
| Record architecture decisions             | C   | I   | A   | R   | C   | I   | C   | C   |
| Assess technical dependencies             | C   | I   | A   | R   | C   | I   | C   | C   |
| Review data architecture                  | C   | C   | A   | R   | C   | I   | C   | C   |
| Review integration architecture           | C   | C   | A   | R   | C   | I   | C   | C   |
| Review infrastructure architecture        | C   | I   | A   | C   | C   | I   | R   | C   |

### 6.4 Development and code management

| Activity                            | CTO | PO  | TL  | DEV | SEC | QA  | OPS | EXT |
| ----------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
| Establish development workflow      | C   | I   | A/R | C   | C   | C   | C   | I   |
| Configure source-code repositories  | I   | I   | A   | R   | C   | I   | C   | C   |
| Implement application functionality | I   | C   | A   | R   | C   | C   | I   | R   |
| Apply coding standards              | I   | I   | A   | R   | C   | I   | I   | R   |
| Apply secure coding practices       | I   | I   | A   | R   | C   | I   | I   | R   |
| Perform code reviews                | I   | I   | A   | R   | C   | I   | I   | R   |
| Approve material technical changes  | A   | I   | R   | C   | C   | I   | C   | I   |
| Manage dependencies                 | C   | I   | A   | R   | C   | I   | C   | R   |
| Maintain technical documentation    | I   | I   | A   | R   | C   | I   | C   | R   |
| Track technical debt                | C   | I   | A   | R   | C   | I   | C   | C   |

### 6.5 Security and risk management

| Activity                                | CTO | PO  | TL  | DEV | SEC | QA  | OPS | EXT |
| --------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
| Establish security governance           | A/R | I   | C   | I   | C   | I   | C   | I   |
| Conduct threat modeling                 | C   | I   | A   | R   | R   | I   | C   | C   |
| Review security architecture            | C   | I   | A   | C   | R   | I   | C   | C   |
| Review authentication and authorization | I   | I   | A   | R   | R   | C   | C   | C   |
| Assess data protection controls         | C   | C   | A   | R   | R   | I   | C   | C   |
| Conduct vulnerability assessment        | I   | I   | A   | R   | R   | C   | C   | C   |
| Remediate identified vulnerabilities    | I   | I   | A   | R   | C   | C   | C   | R   |
| Verify security remediation             | I   | I   | A   | R   | R   | C   | C   | C   |
| Escalate critical security findings     | I   | I   | R   | R   | A   | I   | R   | R   |
| Review material security risks          | A   | C   | R   | I   | R   | I   | C   | I   |
| Approve material risk acceptance        | A   | C   | R   | I   | C   | I   | C   | I   |
| Manage security incidents               | A   | I   | R   | C   | R   | I   | R   | C   |

### 6.6 Quality assurance and verification

| Activity                            | CTO | PO  | TL  | DEV | SEC | QA  | OPS | EXT |
| ----------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
| Establish testing expectations      | C   | C   | A   | R   | C   | R   | I   | C   |
| Prepare test plans                  | I   | C   | A   | C   | C   | R   | I   | C   |
| Prepare test cases                  | I   | C   | A   | C   | C   | R   | I   | C   |
| Perform unit testing                | I   | I   | A   | R   | C   | C   | I   | R   |
| Perform integration testing         | I   | I   | A   | R   | C   | R   | C   | R   |
| Perform functional testing          | I   | C   | A   | C   | I   | R   | I   | R   |
| Perform regression testing          | I   | I   | A   | C   | C   | R   | I   | R   |
| Verify defect resolution            | I   | I   | A   | R   | C   | R   | I   | R   |
| Record and classify defects         | I   | C   | A   | R   | C   | R   | I   | R   |
| Confirm technical quality readiness | C   | I   | A/R | C   | C   | R   | C   | I   |
| Confirm business acceptance         | I   | A/R | C   | I   | I   | C   | I   | I   |

### 6.7 Deployment and release management

| Activity                                | CTO | PO  | TL  | DEV | SEC | QA  | OPS | EXT |
| --------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
| Prepare release plan                    | I   | C   | A/R | C   | C   | C   | R   | C   |
| Prepare deployment procedure            | I   | I   | A   | R   | C   | I   | R   | C   |
| Verify deployment configuration         | I   | I   | A   | C   | C   | I   | R   | C   |
| Verify backup and rollback arrangements | I   | I   | A   | C   | C   | I   | R   | I   |
| Confirm quality gate completion         | I   | I   | A   | C   | I   | R   | C   | I   |
| Confirm security gate completion        | I   | I   | A   | C   | R   | I   | C   | I   |
| Confirm operational readiness           | I   | I   | A   | C   | C   | C   | R   | I   |
| Authorize Tier 1 release                | I   | I   | A/R | I   | C   | C   | C   | I   |
| Authorize Tier 2 release                | C\* | I   | A/R | I   | C   | C   | C   | I   |
| Authorize Tier 3 release                | A   | I   | R   | I   | C   | C   | C   | I   |
| Execute production deployment           | I   | I   | A   | C   | I   | I   | R   | C   |
| Verify production deployment            | I   | I   | A   | C   | C   | C   | R   | C   |
| Perform post-release validation         | I   | C   | A   | R   | C   | R   | R   | C   |
| Record release authorization            | C   | I   | A/R | I   | C   | C   | C   | I   |

\* For Tier 2 releases, material risks require explicit CTO approval before deployment. The Technical Lead or formally delegated authority may authorize the release only after the required approvals and conditions have been satisfied.

**Important:** The RACI assignments above do not replace the release authorization rules in `01-governance/engineering-governance.md`. The classification-based authorization authority remains mandatory.

### 6.8 Infrastructure and production operations

| Activity                           | CTO | PO  | TL  | DEV | SEC | QA  | OPS | EXT |
| ---------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
| Establish infrastructure standards | A   | I   | C   | I   | C   | I   | R   | I   |
| Manage development environments    | I   | I   | A   | C   | C   | I   | R   | C   |
| Manage staging environments        | I   | I   | A   | C   | C   | C   | R   | C   |
| Manage production environments     | C   | I   | A   | I   | C   | I   | R   | C   |
| Manage production access           | C   | I   | A   | I   | C   | I   | R   | I   |
| Configure monitoring and logging   | I   | I   | A   | C   | C   | I   | R   | C   |
| Manage backups                     | I   | I   | A   | I   | C   | I   | R   | C   |
| Test recovery arrangements         | C   | I   | A   | C   | C   | I   | R   | C   |
| Manage production incidents        | A   | I   | R   | C   | C   | I   | R   | C   |
| Investigate technical incidents    | I   | I   | A   | R   | C   | C   | R   | C   |
| Implement incident remediation     | I   | I   | A   | R   | C   | C   | R   | R   |
| Maintain operational documentation | I   | I   | A   | C   | C   | I   | R   | C   |
| Coordinate technical handover      | I   | I   | A   | R   | C   | C   | R   | R   |

### 6.9 Maintenance and lifecycle management

| Activity                               | CTO | PO  | TL  | DEV | SEC | QA  | OPS | EXT |
| -------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
| Establish maintenance priorities       | C   | A   | R   | C   | C   | C   | C   | I   |
| Plan routine maintenance               | I   | C   | A/R | C   | C   | C   | C   | C   |
| Manage technical debt                  | C   | I   | A   | R   | C   | I   | C   | C   |
| Review dependency health               | I   | I   | A   | R   | C   | I   | C   | R   |
| Coordinate security updates            | I   | I   | A   | R   | C   | C   | R   | R   |
| Monitor application health             | I   | I   | A   | C   | C   | I   | R   | C   |
| Plan major upgrades                    | A   | C   | R   | C   | C   | C   | C   | C   |
| Plan application retirement            | A   | C   | R   | C   | C   | I   | C   | I   |
| Approve technical handover             | C   | I   | A   | R   | C   | C   | R   | R   |
| Maintain application ownership records | A   | I   | R   | I   | I   | I   | C   | I   |

### 6.10 Compliance, audit, and external engagements

| Activity                               | CTO | PO  | TL  | DEV | SEC | QA  | OPS | EXT |
| -------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
| Monitor engineering compliance         | A   | I   | R   | I   | C   | C   | C   | I   |
| Conduct engineering reviews            | A   | I   | R   | C   | C   | C   | C   | I   |
| Maintain compliance evidence           | A   | I   | R   | R   | R   | R   | R   | R   |
| Track remediation actions              | A   | I   | R   | R   | C   | C   | C   | C   |
| Approve engineering exceptions         | A   | C   | R   | I   | C   | I   | C   | I   |
| Define external technical requirements | A   | C   | R   | I   | C   | C   | C   | I   |
| Review external deliverables           | C   | C   | A   | R   | C   | R   | C   | R   |
| Accept external technical deliverables | C   | C   | A   | C   | C   | C   | C   | R   |
| Coordinate external technical handover | I   | I   | A   | R   | C   | C   | R   | R   |
| Review external contributor access     | C   | I   | A   | I   | C   | I   | R   | I   |
| Revoke access after engagement         | I   | I   | A   | I   | C   | I   | R   | I   |

## 7. Approval and Accountability Boundaries

### 7.1 Business approval

The Product Owner or Project Owner is accountable for business requirements, priorities, and business acceptance.

This authority does not extend to technical risk acceptance, security exceptions, or production release authorization unless a separate and explicit delegation applies.

### 7.2 Technical approval

The Technical Lead is accountable for routine technical execution and the technical quality of assigned projects.

The CTO retains final technical authority over material technical decisions and matters reserved to the CTO by the Engineering Policy or Engineering Governance document.

### 7.3 Security approval

The Security Reviewer provides security assessment and verification.

Security approval must be supported by appropriate evidence. Material security risks must be escalated to the CTO.

A security review does not automatically authorize a release.

### 7.4 Quality approval

QA is responsible for verifying software quality against applicable test requirements and acceptance criteria.

The Technical Lead remains accountable for ensuring that the project satisfies applicable technical quality requirements.

### 7.5 Release authorization

Production release authorization is governed by the application classification:

- **Tier 1 – Standard:** Technical Lead or formally delegated Release Owner.
- **Tier 2 – Sensitive:** Technical Lead or formally delegated authority after required quality and security approvals. Material risks require CTO approval.
- **Tier 3 – Critical:** Explicit CTO authorization following technical, security, and operational readiness reviews.

No release may bypass mandatory quality or security gates.

The CTO retains authority to block any release presenting unacceptable risk.

Emergency deployments must follow the documented emergency change procedure and receive retrospective review and reporting.

### 7.6 Exception approval

Exceptions to mandatory engineering requirements must follow the formal Exception Management procedure.

The person requesting an exception cannot approve their own request.

The CTO is the approval authority for material engineering exceptions within the CTO's mandate. Matters exceeding that mandate must be referred to the relevant company management authority.

## 8. External Contributor Accountability

### 8.1 Internal ownership

Every externally developed application or material component must have a designated internal Technical Owner.

The internal Technical Owner remains responsible for ensuring that the deliverable is technically assessed and accepted in accordance with company requirements.

### 8.2 Contractual responsibilities

The Project Owner and CTO, or their authorized representatives, must ensure that relevant engineering obligations are reflected in the applicable contract, Statement of Work, or technical specification.

These obligations should address:

- Scope and deliverables.
- Technical standards.
- Security requirements.
- Source-code ownership and access.
- Documentation.
- Testing and acceptance.
- Data protection and confidentiality.
- Incident notification.
- Maintenance and support.
- Handover and termination requirements.

### 8.3 Limits of external authority

External contributors may perform assigned technical activities and provide recommendations.

They cannot independently:

- Approve company-wide engineering standards.
- Accept material company technical risks.
- Waive mandatory security controls.
- Authorize production releases on behalf of Durable Impact without formal delegation.
- Change approved architecture outside their authorized scope.
- Grant themselves or others production access.

### 8.4 Deliverable acceptance

External deliverables must be reviewed by the designated internal Technical Owner and relevant reviewers.

Acceptance must be supported by the applicable technical, security, quality, and documentation evidence.

Contractual delivery alone does not establish technical acceptance.

## 9. Responsibility Assignment at Project Level

### 9.1 Project responsibility record

At project initiation, the Technical Lead must ensure that the project has an identifiable responsibility record.

At minimum, it must contain:

| Responsibility                             | Assigned person or role              |
| ------------------------------------------ | ------------------------------------ |
| Business / Project Owner                   | To be assigned                       |
| Technical Owner                            | To be assigned                       |
| Development responsibility                 | To be assigned                       |
| Security review responsibility             | To be assigned                       |
| Quality assurance responsibility           | To be assigned                       |
| Infrastructure / Operations responsibility | To be assigned                       |
| Release authorization authority            | Determined by project classification |
| Production support responsibility          | To be assigned                       |

The same person may occupy multiple roles, but each responsibility must remain explicitly identified.

### 9.2 Changes to assignments

Changes in project ownership or role assignments must be recorded.

The outgoing and incoming responsible individuals must coordinate the transfer of:

- Technical knowledge.
- Repository and environment access.
- Outstanding work and defects.
- Known risks and vulnerabilities.
- Operational responsibilities.
- Relevant documentation and credentials through approved secure channels.

### 9.3 Responsibility gaps

If a project lacks a qualified person for a required responsibility, the Technical Lead must escalate the gap to the CTO.

The CTO must determine whether the responsibility can be delegated, combined with another role under compensating controls, or supported through an external resource.

A missing role must not be treated as an exemption from the corresponding engineering requirement.

## 10. Responsibility and Performance Expectations

All individuals participating in engineering activities are expected to:

- Understand their assigned responsibilities.
- Work within their authority.
- Follow applicable engineering standards.
- Communicate material risks promptly.
- Maintain accurate and relevant records.
- Cooperate with technical and security reviews.
- Avoid unauthorized changes and approvals.
- Escalate responsibility gaps or conflicts.
- Support knowledge transfer and continuity.

Technical Leads are expected to actively coordinate the work of assigned contributors and ensure that required reviews and approvals take place.

The CTO is responsible for addressing persistent gaps in accountability, role performance, or governance compliance.

## 11. Related Documents

This document must be read together with:

| Document                       | Repository path                                              | Relationship                                                                  |
| ------------------------------ | ------------------------------------------------------------ | ----------------------------------------------------------------------------- |
| Engineering Policy             | `01-governance/engineering-policy.md`                        | Establishes mandatory engineering requirements and authority.                 |
| Engineering Governance         | `01-governance/engineering-governance.md`                    | Defines governance structures, approval gates, and decision-making authority. |
| Project Classification         | `01-governance/project-classification.md`                    | Establishes application risk tiers and associated controls.                   |
| Engineering Principles         | `01-governance/engineering-principles.md`                    | Defines the principles guiding engineering decisions.                         |
| Standards Register             | `01-governance/standards-register.md`                        | Maintains the inventory of applicable standards.                              |
| Exception Management           | `01-governance/exception-management.md`                      | Defines exception and risk acceptance procedures.                             |
| Software Development Lifecycle | `02-development-lifecycle/software-development-lifecycle.md` | Defines engineering lifecycle activities.                                     |
| Architecture Approval          | `02-development-lifecycle/architecture-approval.md`          | Defines architecture review and approval requirements.                        |
| Release Management             | `02-development-lifecycle/release-management.md`             | Defines detailed release authorization and deployment procedures.             |
| Code Review                    | `05-quality-assurance/code-review.md`                        | Defines code review responsibilities and requirements.                        |
| Security Governance            | `04-security/security-governance.md`                         | Defines security responsibilities and controls.                               |
| Production Readiness           | `07-production-operations/production-readiness.md`           | Defines operational acceptance requirements.                                  |
| Technical Handover             | `08-documentation/technical-handover.md`                     | Defines handover responsibilities and deliverables.                           |

Where a more detailed subordinate document defines a specific activity, it must be applied consistently with the Engineering Policy and Engineering Governance document.

## 12. Approval

This document is submitted for approval by the Chief Technology Officer of Durable Impact SARL.

Upon approval:

- The responsibility model becomes applicable to all engineering projects and applications under the company's responsibility.
- Project Owners and Technical Owners must ensure that project-level responsibilities are assigned.
- Engineering contributors must operate within their assigned responsibilities and authority.
- External engagements must incorporate applicable responsibility and accountability requirements.
- Project-specific RACI adjustments may be made where justified, provided that mandatory governance authority is preserved.
- Changes to this document must follow the established document-control process.

**Approving Authority:** Chief Technology Officer (CTO)  
**Approval Status:** Pending  
**Approval Date:** To be completed upon approval  
**Effective Date:** Upon formal approval

---

## Revision History

| Version | Date             | Description                                                                                                                                                                           | Author / Owner | Status             |
| ------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | ------------------ |
| 1.0     | 27 November 2026 | Initial responsibility framework defining engineering roles, RACI assignments, approval boundaries, role combinations, separation of duties, and external contributor accountability. | CTO            | Draft for Approval |
