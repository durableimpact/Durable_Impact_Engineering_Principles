# Software Development Lifecycle (SDLC)

**Document ID:** DI-SDLC-001  
**Owner:** Chief Technology Officer (CTO)  
**Approving Authority:** CTO  
**Version:** 1.0  
**Status:** Draft for Approval  
**Classification:** Internal – Engineering Governance  
**Effective Date:** Upon formal approval  
**Review Cycle:** Annually  
**Parent Policy:** DI-ENG-POL-001 – Engineering Policy  
**Related Documents:** Engineering Governance, Roles and Responsibilities, Project Classification, Engineering Principles

---

## 1. Purpose

This document defines the standard Software Development Lifecycle (SDLC) adopted by Durable Impact SARL.

It establishes a consistent framework for initiating, planning, designing, developing, verifying, deploying and maintaining software systems.

The SDLC ensures that software delivery is controlled, traceable, secure and aligned with business objectives throughout the system's lifecycle.

## 2. Scope and Applicability

This lifecycle applies to:

- New software projects and applications.
- Significant enhancements or modifications to existing systems.
- Maintenance, upgrades and corrective development.
- Software acquired from or developed by external providers.
- Integrations and material changes to third-party systems under Durable Impact's responsibility.

Existing applications are not exempt. Their current state must be assessed, and appropriate lifecycle controls must be progressively established.

The depth of documentation, verification and approval required at each stage must reflect the project's classification, complexity and risk.

## 3. Lifecycle Model

Durable Impact adopts a **controlled, iterative and risk-based SDLC**.

Projects may use Agile, Scrum, Kanban, incremental delivery or another suitable development approach. However, the use of an agile methodology does not remove mandatory governance, security, quality or release requirements.

The standard lifecycle consists of the following phases:

1. Initiation and Discovery
2. Requirements Definition
3. Architecture and Technical Design
4. Development and Implementation
5. Verification and Quality Assurance
6. Security Assessment
7. Release Preparation and Authorization
8. Deployment and Operational Acceptance
9. Maintenance and Continuous Improvement
10. Retirement and Decommissioning

These phases represent the required lifecycle activities, not necessarily strictly sequential project stages. Iteration and feedback between phases are permitted and encouraged.

## 4. Lifecycle Phases

### 4.1 Initiation and Discovery

**Objective:** Establish the business need, project ownership, scope and initial feasibility.

Key activities:

- Identify the business problem or opportunity.
- Define expected outcomes and intended users.
- Identify the Product Owner and Technical Owner.
- Establish preliminary scope, constraints and dependencies.
- Assess feasibility, resources and major risks.
- Assign an initial project classification.

**Expected outputs:**

- Project brief or equivalent initiation record.
- Identified business and technical owners.
- Initial scope and objectives.
- Preliminary risk assessment.
- Initial project classification.

**Control point:** Project initiation approval under governance Gate G1.

### 4.2 Requirements Definition

**Objective:** Translate business needs into clear, testable and prioritized requirements.

Key activities:

- Define functional and non-functional requirements.
- Identify user roles, workflows and business rules.
- Establish performance, availability, security and data requirements where relevant.
- Identify integrations and external dependencies.
- Define acceptance criteria.
- Identify constraints and assumptions.

**Expected outputs:**

- Requirements specification or equivalent backlog.
- Prioritized functional and non-functional requirements.
- Acceptance criteria.
- Identified dependencies and constraints.

Requirements must be sufficiently clear to guide architecture, implementation and verification.

### 4.3 Architecture and Technical Design

**Objective:** Establish the technical structure and design decisions necessary to implement the system safely and maintainably.

Key activities:

- Select appropriate technologies and architectural patterns.
- Define application components and their responsibilities.
- Design data structures, storage and interfaces.
- Identify security and privacy considerations.
- Assess scalability, reliability and integration requirements.
- Document significant technical decisions.
- Identify architectural risks and constraints.

**Expected outputs:**

- Architecture or technical design documentation proportionate to project risk.
- Key architectural decisions and ADRs where appropriate.
- Preliminary data and interface designs.
- Identified security and operational considerations.

**Control point:** Architecture approval under governance Gate G2.

### 4.4 Development and Implementation

**Objective:** Implement the approved requirements and technical design.

Key activities:

- Configure the development environment and source control.
- Implement application functionality.
- Follow applicable coding and security standards.
- Perform appropriate unit and integration testing.
- Conduct code reviews.
- Manage dependencies and configuration.
- Record material changes and technical decisions.

**Expected outputs:**

- Version-controlled source code.
- Implemented functionality.
- Relevant automated tests.
- Code review records.
- Updated technical documentation where necessary.

**Control point:** Development readiness under governance Gate G3, followed by continuous implementation and review controls.

### 4.5 Verification and Quality Assurance

**Objective:** Confirm that the implementation satisfies its requirements and is sufficiently reliable for release consideration.

Key activities:

- Execute relevant functional and non-functional tests.
- Verify acceptance criteria.
- Perform integration and regression testing.
- Assess performance and reliability where required.
- Identify, classify and resolve defects.
- Record test results and unresolved limitations.

**Expected outputs:**

- Test results and verification evidence.
- Defect records and resolution status.
- Requirements-to-test traceability where appropriate.
- Quality assessment and outstanding-risk summary.

**Control point:** Quality verification under governance Gate G4.

### 4.6 Security Assessment

**Objective:** Evaluate whether the system meets applicable security and data protection requirements before release.

Key activities:

- Review security-sensitive implementation areas.
- Verify authentication, authorization and access controls.
- Assess data protection and secrets management.
- Evaluate relevant vulnerabilities and security findings.
- Perform threat modeling or additional security testing where required by risk.
- Confirm remediation or formally authorized treatment of identified risks.

**Expected outputs:**

- Security review or assessment results.
- Vulnerability and remediation records.
- Evidence of required security controls.
- Documented residual risks and their disposition.

**Control point:** Security verification under governance Gate G5.

### 4.7 Release Preparation and Authorization

**Objective:** Confirm that the software, its dependencies and its operational arrangements are ready for production deployment.

Key activities:

- Confirm completion of required development and verification activities.
- Review outstanding defects and risks.
- Confirm deployment and rollback arrangements.
- Verify configuration and environment readiness.
- Confirm backup and recovery arrangements where applicable.
- Prepare release notes and deployment instructions.
- Obtain the required release approvals.

**Expected outputs:**

- Release candidate or approved build.
- Release checklist and supporting evidence.
- Deployment and rollback plan.
- Outstanding-risk assessment.
- Release authorization record.

**Control point:** Release readiness under G6 and production authorization under G7.

Release authorization must follow the risk-based authority model defined in `engineering-governance.md`.

### 4.8 Deployment and Operational Acceptance

**Objective:** Deploy the approved release and establish controlled operational responsibility.

Key activities:

- Deploy through approved procedures.
- Verify deployment integrity and application functionality.
- Monitor initial operation.
- Confirm access, logging, monitoring and alerting arrangements.
- Validate integrations and critical business workflows.
- Communicate relevant changes to affected stakeholders.
- Complete operational handover.

**Expected outputs:**

- Deployment record.
- Post-deployment verification results.
- Updated operational documentation.
- Monitoring and support arrangements.
- Operational acceptance record.

**Control point:** Operational acceptance under governance Gate G8.

### 4.9 Maintenance and Continuous Improvement

**Objective:** Preserve the security, reliability and usefulness of software throughout its operational life.

Key activities:

- Monitor system health and performance.
- Address defects and incidents.
- Apply security updates and dependency maintenance.
- Manage technical debt.
- Implement approved enhancements.
- Review system risks and documentation.
- Reassess classification when material changes occur.

**Expected outputs:**

- Maintenance and change records.
- Updated software and dependencies.
- Incident and problem records where applicable.
- Updated documentation.
- Risk and technical debt records.

Maintenance must follow the applicable change, security, testing and release controls.

### 4.10 Retirement and Decommissioning

**Objective:** Retire systems safely when they are no longer required or supported.

Key activities:

- Obtain authorization for retirement.
- Identify affected users, integrations and business processes.
- Plan data retention, migration, archival or deletion.
- Revoke credentials, access and service permissions.
- Remove infrastructure and recurring dependencies where appropriate.
- Preserve required records and documentation.
- Confirm completion of decommissioning activities.

**Expected outputs:**

- Approved retirement plan.
- Data disposition record.
- Access and infrastructure decommissioning evidence.
- Final system status and closure record.

Retirement must respect applicable legal, contractual, security and data-retention obligations.

## 5. Lifecycle Governance and Approval Gates

The lifecycle operates under the approval framework defined in `01-governance/engineering-governance.md`.

| Gate | Lifecycle stage          | Required outcome                                                                      |
| ---- | ------------------------ | ------------------------------------------------------------------------------------- |
| G1   | Initiation               | Project ownership, objectives, scope and initial classification established.          |
| G2   | Architecture             | Technical approach reviewed and approved where required.                              |
| G3   | Development Readiness    | Requirements, design and development arrangements sufficiently established.           |
| G4   | Quality Verification     | Required quality checks completed and evidence available.                             |
| G5   | Security Verification    | Applicable security requirements assessed and findings addressed or formally treated. |
| G6   | Release Readiness        | Release package, deployment arrangements and readiness evidence reviewed.             |
| G7   | Production Authorization | Release explicitly authorized by the appropriate authority.                           |
| G8   | Operational Acceptance   | Production operation and ownership formally established.                              |

Not every gate requires a separate meeting or lengthy approval document. Evidence may be maintained through project management records, pull requests, CI/CD results, checklists or other approved systems.

The required controls must nevertheless be demonstrably satisfied.

## 6. Iteration and Change Management

Projects may revisit earlier lifecycle activities when requirements, architecture, implementation or risks change.

Material changes must be assessed for their impact on:

- Business requirements and acceptance criteria.
- Architecture and technical decisions.
- Security and data protection.
- Project classification.
- Testing and verification scope.
- Deployment and operational readiness.

Changes must follow the applicable change management and approval requirements.

A previously approved project stage does not automatically authorize subsequent changes that materially alter its approved scope or risk.

## 7. Existing and Legacy Applications

Applications already in operation when this lifecycle is adopted must be brought progressively under the framework.

The assigned Technical Owner must coordinate an assessment of:

- Current architecture and technology stack.
- Requirements and available documentation.
- Security posture and known vulnerabilities.
- Testing and deployment practices.
- Operational ownership and dependencies.
- Outstanding technical debt and risks.

Remediation must be prioritized according to business impact, security exposure and system classification.

Adoption of this lifecycle does not automatically require rewriting or replacing existing systems.

## 8. External Development and Acquired Software

Software developed by contractors, purchased from vendors or delivered through development partners remains subject to appropriate Durable Impact governance.

Before acceptance or production use, the company must establish sufficient evidence of:

- Functional and contractual compliance.
- Technical ownership and maintainability.
- Security and data protection controls.
- Quality and verification results.
- Deployment and operational arrangements.
- Documentation and handover requirements.

External delivery does not remove the need for internal technical review and acceptance.

Applicable requirements must be incorporated into relevant contracts, statements of work or technical specifications.

## 9. Required Lifecycle Evidence

Each project must retain evidence proportionate to its classification and complexity.

At minimum, project records should establish:

- Project purpose, scope and ownership.
- Requirements and acceptance criteria.
- Technical design and significant decisions.
- Development and code review history.
- Quality and security verification results.
- Release approvals and deployment records.
- Operational ownership and maintenance arrangements.
- Material changes, risks and exceptions.

The relevant project repository or approved company system should serve as the source of truth for these records.

## 10. Compliance and Accountability

The CTO oversees compliance with this lifecycle.

Technical Leads and Project Technical Owners are responsible for coordinating its application within their projects.

Developers, QA personnel, security reviewers, DevOps personnel and external contributors must fulfil their assigned responsibilities.

Projects must not bypass mandatory approval gates or release controls because of delivery deadlines or the choice of development methodology.

Any required deviation must follow the Engineering Exception Management procedure.

## 11. Related Documents

- `01-governance/engineering-policy.md`
- `01-governance/engineering-governance.md`
- `01-governance/roles-and-responsibilities.md`
- `01-governance/project-classification.md`
- `01-governance/engineering-principles.md`
- `01-governance/exception-management.md`
- `02-development-lifecycle/project-discovery.md`
- `02-development-lifecycle/requirements-engineering.md`
- `02-development-lifecycle/architecture-approval.md`
- `02-development-lifecycle/definition-of-done.md`
- `02-development-lifecycle/release-management.md`

## 12. Approval

This document becomes effective upon formal approval by the Chief Technology Officer.

| Approval       | Authority                | Status  |
| -------------- | ------------------------ | ------- |
| Final approval | Chief Technology Officer | Pending |

---

## Revision History

| Version | Date    | Description   | Author |
| ------- | ------- | ------------- | ------ |
| 1.0     | Pending | Initial draft | CTO    |
