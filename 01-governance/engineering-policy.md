# DURABLE IMPACT ENGINEERING POLICY

**Document ID:** DI-ENG-POL-001  
**Document Owner:** Chief Technology Officer (CTO)  
**Approving Authority:** Chief Technology Officer (CTO)  
**Version:** 1.0  
**Status:** Draft for approval  
**Classification:** Internal – Engineering Governance  
**Effective Date:** Upon formal approval  
**Review Cycle:** At least annually  
**Applies To:** All software systems and engineering activities within the scope of Durable Impact

---

## 1. POLICY STATEMENT

Durable Impact SARL recognizes software as a critical organizational asset and establishes this Engineering Policy to govern how software systems are conceived, designed, developed, acquired, secured, deployed, operated and maintained.

The company requires all software engineering activities under its responsibility to follow disciplined, secure, documented, maintainable and verifiable engineering practices.

Software must not be considered satisfactory solely because it performs its immediate functional requirements. It must also meet appropriate standards of security, reliability, quality, maintainability, operational readiness and technical accountability.

This policy establishes the mandatory foundation for engineering governance across Durable Impact. It is supported by specialized engineering standards, procedures, technical guidelines, templates and assessment mechanisms maintained within the Durable Impact Engineering repository.

Compliance with this policy is mandatory for all personnel and external contributors within its scope.

## 2. PURPOSE AND OBJECTIVES

The purpose of this policy is to establish a consistent engineering governance framework that protects the company's software assets, improves delivery quality, reduces technical and operational risks, and supports sustainable technological growth.

The policy has the following objectives:

1. **Engineering consistency:** Establish common engineering expectations across projects, teams, applications and development partners.

2. **Security assurance:** Ensure that security is integrated into software requirements, architecture, development, testing, deployment and maintenance.

3. **Software quality:** Promote reliable, testable, understandable and maintainable software systems.

4. **Technical accountability:** Establish clear ownership, responsibilities, approval authority and accountability for engineering decisions.

5. **Operational reliability:** Ensure that software systems are appropriately prepared for production, monitored, maintained and recoverable.

6. **Risk management:** Identify, assess, document and address technical, security, operational and business risks.

7. **Knowledge continuity:** Reduce dependence on undocumented knowledge held by individual developers through appropriate documentation and technical handover.

8. **Continuous improvement:** Establish mechanisms for assessing engineering maturity, identifying weaknesses and improving engineering practices over time.

## 3. SCOPE AND APPLICABILITY

### 3.1 Organizational scope

This policy applies to all departments, teams, personnel and authorized contributors involved in software-related activities under the responsibility of Durable Impact.

It applies regardless of:

- The department or business unit sponsoring the application.
- The development team or individual responsible for implementation.
- The technology stack or programming language.
- The hosting environment or infrastructure provider.
- Whether development is performed internally or externally.
- Whether the application is newly developed, inherited, acquired or already operational.

### 3.2 Technical scope

This policy covers, without limitation:

- Web, mobile and desktop applications.
- Public-facing websites and digital platforms.
- Backend systems and application services.
- APIs and third-party integrations.
- Databases and data-processing systems.
- Financial and transaction-processing applications.
- Internal management and administrative systems.
- Automation tools, scheduled jobs and background services.
- Cloud-hosted and on-premises software.
- Third-party software and externally delivered solutions used in company operations.

### 3.3 Lifecycle scope

The policy applies throughout the software lifecycle:

1. Project initiation and discovery.
2. Requirements definition and validation.
3. Architecture and technical design.
4. Development and implementation.
5. Code review and quality assurance.
6. Security assessment and verification.
7. Build and release preparation.
8. Deployment and production acceptance.
9. Monitoring and operational management.
10. Maintenance, improvement, migration and retirement.

No stage is exempt from applicable engineering governance requirements.

### 3.4 Existing applications

Applications already in existence when this policy becomes effective are included in its scope.

Their current state does not automatically constitute a violation merely because they were developed under different practices. However, they must be assessed against the applicable requirements, and identified risks and deficiencies must be documented and addressed through a prioritized remediation plan.

Existing applications must not be automatically rewritten solely to achieve formal conformity with the policy. Remediation decisions must consider business value, security exposure, operational risk, technical feasibility and maintenance cost.

## 4. PERSONS AND ENTITIES BOUND BY THIS POLICY

This policy applies to the following categories.

### 4.1 Internal personnel

All employees, technical personnel, project teams and other authorized individuals involved in the development, administration, maintenance or operation of company software must comply with the requirements applicable to their responsibilities.

### 4.2 Contractors and consultants

External developers, software engineers, consultants, technical specialists and other contractors engaged in software-related work for Durable Impact must comply with the applicable requirements of this policy.

Their obligations must be communicated and incorporated into relevant contractual instruments, statements of work, technical specifications or other binding engagement documents.

### 4.3 Development partners and service providers

Development partners and service providers delivering, hosting, integrating, maintaining or managing software for Durable Impact must be subject to appropriate engineering and security requirements.

Where a provider cannot reasonably comply with a particular requirement because of its service model, architecture or contractual limitations, the responsible technical owner must document the limitation and assess the associated risk.

### 4.4 Third-party software and platforms

Where Durable Impact uses software, services or platforms developed and operated by third parties, the company must apply reasonable governance over their selection, configuration, integration, access, security and ongoing use.

The degree of direct enforcement will depend on the company's contractual rights and technical control over the third-party solution.

## 5. FUNDAMENTAL ENGINEERING REQUIREMENTS

All in-scope software projects and systems must comply with the following foundational requirements.

### 5.1 Defined ownership

Every application must have an identifiable business owner and a designated technical owner.

The responsible owners must be known to the CTO or the designated governance authority.

### 5.2 Documented requirements

Software projects must have documented requirements proportionate to their size and complexity.

Requirements must provide a reasonable basis for architecture, implementation, testing and acceptance.

### 5.3 Approved technical architecture

Significant applications and systems must have an appropriate documented architecture.

Architecture decisions with material implications for security, scalability, reliability, cost or long-term maintainability must receive the required review and approval.

### 5.4 Secure engineering

Security must be integrated into applicable requirements, architecture, implementation, testing, deployment and maintenance activities.

Critical security weaknesses must not be knowingly introduced into production without an explicitly authorized and documented risk decision.

### 5.5 Controlled source code

Production software source code must be maintained in an authorized and controlled repository or equivalent source-control system.

Access must be managed according to business responsibilities and the principle of least privilege.

### 5.6 Quality assurance

Software changes must undergo appropriate verification before production release.

The required testing and review depth must be determined by the application's risk, complexity and impact.

### 5.7 Controlled deployment

Production deployments must follow documented and repeatable procedures with appropriate authorization, traceability, verification and recovery considerations.

### 5.8 Production oversight

Operational systems must have appropriate ownership, monitoring, logging, incident-management and maintenance arrangements.

### 5.9 Technical documentation

Documentation necessary to understand, operate, maintain, secure and transfer responsibility for an application must be maintained and updated as the system changes.

### 5.10 Ongoing maintenance

Applications must receive appropriate maintenance, including vulnerability remediation, dependency management, technical debt assessment and lifecycle support.

Detailed implementation requirements are defined in the relevant domain-specific standards.

## 6. ENGINEERING GOVERNANCE PRINCIPLES

Durable Impact adopts the following principles as the foundation of its engineering decisions.

### 6.1 Security by design

Security must be considered from project discovery and architecture through production operation.

### 6.2 Maintainability by design

Software must be designed and implemented so that authorized personnel can reasonably understand, troubleshoot, modify and extend it.

### 6.3 Simplicity and proportionality

Technical solutions should address actual requirements without introducing unnecessary architectural, operational or maintenance complexity.

### 6.4 Appropriate architecture

Architecture and technology choices must be justified by the application's functional and non-functional requirements, risk profile, operational environment and expected evolution.

### 6.5 Reliability and resilience

Systems must be designed and operated with appropriate consideration for failures, recovery, data integrity and continuity of service.

### 6.6 Traceability and accountability

Significant engineering decisions, code changes, approvals, releases and risk acceptances must be traceable where applicable.

### 6.7 Evidence-based compliance

Compliance must be supported by appropriate technical or documentary evidence.

### 6.8 Continuous improvement

Engineering standards and practices must evolve in response to lessons learned, technical developments, operational experience and changing risk conditions.

## 7. RISK-BASED APPLICATION OF REQUIREMENTS

All applications are subject to the applicable baseline requirements established by this framework.

Additional controls must be determined by the application's classification and risk profile.

The classification process must consider:

- Data sensitivity and confidentiality.
- Authentication and authorization requirements.
- Public exposure and attack surface.
- Financial or operational impact.
- Transaction volume and business criticality.
- Availability and recovery requirements.
- External integrations and dependencies.
- Applicable contractual and regulatory obligations.

Applications must be classified according to the project-classification standard maintained in `01-governance/project-classification.md`.

Higher-risk applications may require enhanced architecture reviews, threat modelling, independent security assessments, more extensive testing, stricter release approvals and additional operational safeguards.

Risk classification must not be used to waive baseline requirements without an approved exception.

## 8. ENGINEERING LIFECYCLE AND CONTROL

Software projects must follow the company's approved development lifecycle.

The lifecycle must provide appropriate controls for:

- Project discovery and requirements.
- Architecture and design approval.
- Development readiness.
- Implementation and code review.
- Testing and quality assurance.
- Security verification.
- Release readiness.
- Production deployment and acceptance.
- Operational monitoring.
- Maintenance and continuous improvement.

Projects must satisfy applicable approval gates before progressing to controlled stages of the lifecycle.

The detailed lifecycle and approval requirements are maintained in `02-development-lifecycle/`.

## 9. GOVERNANCE AUTHORITY

### 9.1 Chief Technology Officer

The Chief Technology Officer is the owner of this policy and the principal technical governance authority within Durable Impact.

The CTO is responsible for:

- Establishing and maintaining engineering governance.
- Approving company-wide engineering policies and standards.
- Defining technical approval and escalation requirements.
- Ensuring that software projects are appropriately governed.
- Assigning and delegating engineering responsibilities.
- Approving or rejecting material technical exceptions within the company's authority structure.
- Commissioning technical and security assessments.
- Reviewing engineering compliance and maturity.
- Approving revisions to this policy.

### 9.2 Delegated technical authority

The CTO may delegate defined responsibilities to technical leads, project technical owners, security reviewers, QA personnel, infrastructure engineers and other qualified personnel.

Delegation must identify the scope of authority and any applicable limitations.

Delegation does not remove the CTO's responsibility for maintaining the overall governance framework.

### 9.3 Project and application ownership

Every project and operational application must have identifiable ownership.

Project and application owners are responsible for ensuring that applicable engineering requirements are incorporated into their work and that unresolved risks are escalated appropriately.

Detailed roles, responsibilities and approval boundaries are defined in `01-governance/engineering-governance.md` and `01-governance/roles-and-responsibilities.md`.

## 10. COMPLIANCE AND ENFORCEMENT

Compliance with this policy is mandatory.

The company may verify compliance through:

- Project and architecture reviews.
- Code and repository assessments.
- Automated quality and security checks.
- Testing and release evidence.
- Infrastructure and deployment reviews.
- Production-readiness assessments.
- Technical audits.
- Periodic application compliance assessments.

Project teams and external contributors must provide reasonable evidence of compliance when requested by the CTO or an authorized reviewer.

Non-compliance must be documented and evaluated according to its severity, impact and associated risk.

Depending on the circumstances, corrective actions may include:

- Required remediation before further development or release.
- Additional technical or security review.
- Restriction of production access.
- Suspension or rejection of a deployment.
- A formal remediation roadmap.
- Contractual corrective measures for external contributors.
- Formal exception and risk-acceptance procedures where justified.

No individual or project team may independently waive a mandatory company requirement.

## 11. EXCEPTIONS AND RISK ACCEPTANCE

Exceptions to mandatory requirements are permitted only through the formal exception-management process.

A request for exception must include:

- The specific requirement concerned.
- The reason compliance is not currently feasible or appropriate.
- The affected application, project or activity.
- The risks created by the deviation.
- Proposed compensating controls.
- The responsible risk owner.
- The requested duration.
- A remediation or reassessment plan, where applicable.

Exceptions must be approved by the authorized governance authority before they are treated as accepted deviations.

Exceptions must be time-bound, documented and periodically reviewed.

An exception does not permanently remove a requirement from the company's engineering baseline.

Detailed procedures are established in `01-governance/exception-management.md`.

## 12. EXTERNAL STANDARDS AND REGULATORY OBLIGATIONS

This policy operates alongside applicable laws, regulations, contractual commitments and recognized engineering and security standards.

Where a binding legal, regulatory or contractual obligation imposes stricter requirements, the applicable stricter obligation must be observed.

The company may adopt relevant guidance from recognized frameworks, including OWASP, NIST and ISO/IEC standards, as appropriate to its systems and operational environment.

References to external frameworks do not, by themselves, constitute a claim of certification or formal compliance.

The CTO determines which external references are adopted as company requirements and records their application in the relevant technical standards.

## 13. ADOPTION AND TRANSITION

This policy establishes the engineering governance baseline for both new and existing applications.

### 13.1 New projects

New projects must incorporate applicable requirements from the beginning of their lifecycle.

Project owners must ensure that relevant engineering standards, templates and approval procedures are identified before implementation progresses.

### 13.2 Existing projects and applications

Existing applications must be progressively assessed against the applicable engineering standards.

Each assessed application should have:

- A designated technical owner.
- A documented current-state assessment.
- An identified risk profile.
- A record of significant deficiencies.
- A prioritized remediation roadmap.
- Appropriate interim safeguards.
- Target dates and responsible personnel.

Critical security and operational risks must receive priority regardless of the application's age or maturity.

### 13.3 External engagements

New software development and maintenance engagements must incorporate applicable engineering obligations into their contractual or technical documentation.

Existing engagements should be reviewed and brought into alignment at an appropriate contractual or operational opportunity, subject to legal and commercial considerations.

### 13.4 Implementation oversight

The CTO is responsible for coordinating the adoption of this policy and establishing reasonable implementation priorities.

## 14. DOCUMENT CONTROL AND REVIEW

This policy is a controlled company governance document.

The CTO is responsible for its maintenance, review and approval.

The policy must be reviewed at least annually and whenever significant changes in the company's business, technology environment, risk exposure or applicable obligations make revision necessary.

Changes to approved versions must be documented in the repository's version history.

Draft revisions do not replace the currently approved policy until formally authorized.

The current approved version must be identifiable to all relevant personnel and contributors.

## 15. RELATED DOCUMENTS

This policy is supported by the following documents within the Durable Impact Engineering repository:

| Document                       | Location                                                     |
| ------------------------------ | ------------------------------------------------------------ |
| Engineering Governance         | `01-governance/engineering-governance.md`                    |
| Roles and Responsibilities     | `01-governance/roles-and-responsibilities.md`                |
| Project Classification         | `01-governance/project-classification.md`                    |
| Engineering Principles         | `01-governance/engineering-principles.md`                    |
| Standards Register             | `01-governance/standards-register.md`                        |
| Exception Management           | `01-governance/exception-management.md`                      |
| Software Development Lifecycle | `02-development-lifecycle/software-development-lifecycle.md` |
| Architecture Principles        | `03-architecture/architecture-principles.md`                 |
| Security Governance            | `04-security/security-governance.md`                         |
| Testing Policy                 | `05-quality-assurance/testing-policy.md`                     |
| Deployment Policy              | `06-devops/deployment-policy.md`                             |
| Documentation Policy           | `08-documentation/documentation-policy.md`                   |
| Maintenance Policy             | `09-maintenance/maintenance-policy.md`                       |

## 16. APPROVAL

This policy becomes effective upon formal approval by the Chief Technology Officer.

**Document:** DI-ENG-POL-001 — Durable Impact Engineering Policy

**Policy Owner:** Chief Technology Officer

**Approving Authority:** Chief Technology Officer

**Approved By:** **************\_\_**************

**Signature:** ****************\_****************

**Approval Date:** **************\_**************

**Effective Date:** **************\_**************

---

## DOCUMENT REVISION HISTORY

| Version | Date    | Description          | Status             |
| ------- | ------- | -------------------- | ------------------ |
| 1.0     | Pending | Initial policy draft | Draft for approval |
