# Quality Gates

| Document Attribute      | Value                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Document ID**         | DI-QA-GATE-001                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Title**               | Quality Gates                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Document Owner**      | Chief Technology Officer (CTO)                                                                                                                                                                                                                                                                                                                                                                                         |
| **Approving Authority** | Chief Technology Officer (CTO)                                                                                                                                                                                                                                                                                                                                                                                         |
| **Version**             | 1.0                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **Status**              | Draft for Approval                                                                                                                                                                                                                                                                                                                                                                                                     |
| **Classification**      | Internal                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Effective Date**      | Upon formal approval                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Review Cycle**        | At least annually, and following material changes to the engineering governance framework                                                                                                                                                                                                                                                                                                                              |
| **Parent Policy**       | `01-governance/engineering-policy.md`                                                                                                                                                                                                                                                                                                                                                                                  |
| **Related Documents**   | `01-governance/engineering-governance.md`, `01-governance/project-classification.md`, `01-governance/exception-management.md`, `02-development-lifecycle/software-development-lifecycle.md`, `02-development-lifecycle/definition-of-done.md`, `02-development-lifecycle/release-management.md`, `04-security/security-governance.md`, `05-quality-assurance/testing-policy.md`, `05-quality-assurance/code-review.md` |

---

## 1. Purpose

This document establishes the quality gates used to assess whether software development activities and deliverables satisfy the applicable engineering, quality, security, and operational requirements before progressing through the software development lifecycle.

Quality gates provide structured decision points at which evidence is reviewed against defined entry and exit criteria. They help ensure that incomplete, unverified, insecure, or operationally unprepared changes do not progress merely because development work has been completed or a delivery deadline has been reached.

The gates are intended to:

- Establish consistent minimum quality expectations across projects.
- Detect defects, design weaknesses, and delivery risks early.
- Ensure that requirements and acceptance criteria are verified.
- Integrate testing, code review, security verification, and operational readiness into delivery.
- Provide traceable evidence for technical decisions and approvals.
- Apply controls proportionately to the risk and classification of each system.
- Support continuous delivery without introducing unnecessary administrative overhead.

Quality gates are control points, not mandatory waterfall phases. They may be applied iteratively within Agile, Kanban, incremental, or other approved delivery approaches.

## 2. Scope

This standard applies to:

- New software applications and digital products.
- Enhancements, maintenance releases, and material changes to existing systems.
- APIs, integrations, databases, infrastructure configurations, and software components.
- Internally developed and externally supplied software.
- Production releases, including emergency changes and hotfixes.
- Systems for which Durable Impact has technical, operational, contractual, or security responsibility.

The required depth of assessment depends on the system's classification, the nature of the change, its exposure, and the consequences of failure.

A minor, low-risk change does not automatically require the same evidence and review effort as a major change to a critical financial or business system. However, risk-based tailoring must not remove applicable legal, contractual, security, or other mandatory requirements.

## 3. Relationship with Engineering Governance

### 3.1 Governance gates

This document implements the quality-related requirements of the eight lifecycle gates established in `01-governance/engineering-governance.md`.

| Governance Gate | Name                     | Quality-gate relationship                                                                                       |
| --------------- | ------------------------ | --------------------------------------------------------------------------------------------------------------- |
| G1              | Project Initiation       | Establishes initial quality expectations, project classification, ownership, and acceptance approach.           |
| G2              | Architecture Approval    | Confirms that the proposed architecture can support required quality attributes and constraints.                |
| G3              | Development Readiness    | Confirms that requirements, design, environments, and development controls are sufficiently established.        |
| G4              | Quality Verification     | Confirms that implementation and testing satisfy applicable functional and non-functional requirements.         |
| G5              | Security Verification    | Confirms that required security assessments and security-related acceptance criteria have been addressed.       |
| G6              | Release Readiness        | Confirms that the release package, evidence, documentation, and operational preparations are complete.          |
| G7              | Production Authorization | Grants explicit permission to deploy to production under the applicable authorization model.                    |
| G8              | Operational Acceptance   | Confirms deployment verification, operational ownership, and handover into the supported operating environment. |

G4 and G5 are distinct control points. Quality verification does not replace security verification, and a successful security assessment does not establish that all functional and operational quality requirements have been met.

G6 determines whether a release is ready for authorization. It does not itself grant production deployment permission. G7 remains the formal production authorization decision.

### 3.2 Relationship with other standards

This document defines gate structure and minimum decision criteria. Detailed implementation requirements remain in their respective authoritative documents.

In particular:

- `testing-policy.md` defines testing principles, planning, methods, and evidence.
- `code-review.md` defines review responsibilities and review requirements.
- `secure-coding.md` defines secure implementation expectations.
- `application-security.md` defines application-level security controls.
- `release-management.md` defines release preparation, authorization, deployment, and recovery.
- `exception-management.md` defines the formal process for exceptions to mandatory requirements.

Where requirements overlap, the more specific applicable standard governs the relevant activity. This document must not be interpreted as weakening requirements established elsewhere.

## 4. Quality Gate Principles

All quality gates shall follow these principles:

1. **Evidence-based decisions:** Gate outcomes must be supported by verifiable evidence appropriate to the risk and scope of the change.
2. **Risk proportionality:** Review depth, test coverage, independence, and documentation must reflect the system's classification and change risk.
3. **Early verification:** Quality requirements should be assessed throughout development rather than deferred entirely until release.
4. **Objective criteria:** Gate decisions must be based on requirements, approved standards, identified risks, and observable results—not personal preference.
5. **Separation of responsibilities:** The person implementing a change must not be the sole independent reviewer or approver where independent review is required.
6. **Traceability:** Significant requirements, changes, defects, approvals, and test results must be traceable.
7. **No silent bypass:** A failed mandatory gate cannot be treated as passed without an authorized and documented disposition.
8. **Automation where appropriate:** Repeatable checks should be automated when practical, but automated results do not replace necessary human judgment.
9. **Continuous application:** Gates may be revisited when new information, material changes, defects, or risks invalidate previous assessments.

## 5. Gate Structure and Minimum Criteria

The following criteria establish the baseline expectations. Project-specific acceptance criteria and additional controls may be defined during discovery, requirements engineering, architecture approval, and release planning.

### 5.1 G1 — Project Initiation

**Purpose:** Establish the initial conditions for controlled engineering work.

Minimum criteria:

- The business problem, intended outcome, and project scope are sufficiently defined.
- A business owner and technical owner have been identified.
- Initial technical feasibility and significant dependencies have been considered.
- The system or project has been classified under `project-classification.md`.
- Known legal, contractual, security, privacy, and operational constraints have been identified where applicable.
- Initial quality expectations and acceptance approach have been established.
- Significant delivery risks and assumptions have been recorded.

Evidence may include:

- Approved or reviewed project brief.
- Initial requirements or scope statement.
- Project classification and rationale.
- Named owners and stakeholders.
- Initial risk and dependency records.

**Gate outcome:** Proceed, Proceed with Conditions, Further Investigation Required, Deferred, or Rejected.

The applicable authority is determined by project classification and the governance framework.

### 5.2 G2 — Architecture Approval

**Purpose:** Confirm that the proposed technical design can reasonably satisfy the system's requirements and quality expectations.

Minimum criteria:

- Architecture addresses approved business and technical requirements.
- Major components, boundaries, interfaces, and dependencies are documented sufficiently for the system's complexity.
- Security, privacy, and data protection implications have been considered.
- Data integrity, reliability, performance, scalability, and maintainability requirements have been addressed where relevant.
- Failure scenarios, recovery considerations, and operational responsibilities have been considered.
- Material architectural risks and trade-offs are recorded.
- Significant decisions are documented through Architecture Decision Records where appropriate.
- Required architecture reviews and approvals have been obtained.

Evidence may include:

- Architecture document or diagrams.
- Relevant Architecture Decision Records.
- Data-flow and integration descriptions.
- Identified architectural risks and mitigations.
- Review comments and approval records.

**Gate outcome:** Approved, Approved with Conditions, Revision Required, or Rejected.

Architecture approval authority follows `02-development-lifecycle/architecture-approval.md`.

### 5.3 G3 — Development Readiness

**Purpose:** Confirm that implementation can begin under sufficiently defined and controlled conditions.

Minimum criteria:

- Requirements and acceptance criteria are sufficiently clear for the planned development work.
- Material dependencies and integration expectations are understood.
- The development approach and relevant technical standards are identified.
- Source control and appropriate access permissions are established.
- Required development and test environments are available or planned.
- Configuration and secret-management arrangements are understood.
- Testing expectations and required quality evidence have been identified.
- Applicable security and privacy requirements have been communicated to the development team.
- External contributors, where involved, have received the applicable technical requirements and delivery expectations.

Evidence may include:

- Requirements baseline or approved backlog.
- Technical design and relevant ADRs.
- Development and test environment arrangements.
- Repository and access configuration.
- Test strategy or proportionate test plan.
- Applicable engineering and security standards.

**Gate outcome:** Ready, Ready with Conditions, or Not Ready.

Development readiness does not require every implementation detail to be finalized. Requirements and designs may evolve through controlled change management, provided material changes are assessed and approved as necessary.

### 5.4 G4 — Quality Verification

**Purpose:** Establish that the implemented change behaves as expected and satisfies applicable quality requirements.

Minimum criteria:

- Implementation is traceable to approved requirements or an authorized change.
- Required code reviews have been completed in accordance with `code-review.md`.
- Required automated and manual tests have been executed.
- Relevant functional acceptance criteria have been verified.
- Integration and regression testing have been performed where affected functionality or dependencies justify them.
- Applicable non-functional requirements have been assessed, including performance, reliability, compatibility, usability, and accessibility where relevant.
- Defects have been recorded, assessed, and dispositioned.
- No unresolved blocking defect prevents progression.
- Required documentation and test evidence are available.
- The tested version is identifiable and corresponds to the version proposed for release.

Evidence may include:

- Pull request or code review records.
- Test plans, test cases, and execution results.
- Build and test reports.
- Defect records and their dispositions.
- Acceptance test results.
- Relevant performance or reliability assessment results.
- Documentation updates.

**Gate outcome:** Passed, Passed with Conditions, or Failed.

A Passed with Conditions outcome may be used only where the remaining conditions are explicitly documented, do not invalidate mandatory requirements, and are accepted by the appropriate authority. Conditions must have an owner and a defined resolution point.

### 5.5 G5 — Security Verification

**Purpose:** Establish that required security controls have been implemented and that material security findings have been appropriately resolved or treated.

Minimum criteria:

- Security requirements applicable to the change have been identified.
- Relevant authentication, authorization, access-control, and data-protection behavior has been assessed.
- Required secure code review and security testing have been completed.
- Relevant dependency, configuration, infrastructure, and application security risks have been considered.
- Applicable threat-model findings have been addressed or formally dispositioned.
- Identified vulnerabilities and security findings have been assessed according to `vulnerability-management.md`.
- No unresolved critical security finding or unacceptable residual security risk remains.
- Any accepted residual risk follows the approved exception and risk-acceptance process.
- Security evidence is retained.

Evidence may include:

- Security review records.
- Relevant threat-model updates.
- Vulnerability scan or assessment results.
- Security test results.
- Dependency and configuration assessment results.
- Security finding dispositions and approved exceptions, where applicable.

**Gate outcome:** Passed, Passed with Conditions, or Failed.

Security verification must be proportionate to the system classification and change exposure. A small change may require only a focused security review, while a major change to a critical system may require comprehensive security testing and independent assessment.

A successful G4 quality verification does not automatically satisfy G5.

### 5.6 G6 — Release Readiness

**Purpose:** Confirm that the release package and supporting arrangements are ready to be submitted for production authorization.

Minimum criteria:

- G4 quality verification has been completed successfully.
- G5 security verification has been completed where required.
- Release scope and included changes are identifiable.
- Required approvals and unresolved conditions have been reviewed.
- Release notes or an equivalent change record are available.
- Build and deployment artifacts are identifiable and have appropriate integrity controls.
- Database migrations and other potentially destructive changes have been assessed.
- Deployment and recovery procedures are documented to a level appropriate to risk.
- Required backups or recovery arrangements have been considered and verified where applicable.
- Monitoring, logging, and operational support arrangements are in place or planned.
- Known limitations, residual risks, and accepted defects are documented.
- Required user, stakeholder, and operational communications have been considered.
- The release has a named owner.

Evidence may include:

- Release checklist and release notes.
- Test and security verification summaries.
- Artifact and version identifiers.
- Deployment and rollback or forward-recovery plans.
- Migration assessment.
- Operational readiness evidence.
- Outstanding issue and risk records.

**Gate outcome:** Ready for Authorization, Ready with Conditions, or Not Ready.

G6 confirms readiness only. It does not grant production deployment permission.

### 5.7 G7 — Production Authorization

**Purpose:** Obtain explicit permission to deploy the release into the production environment.

Minimum criteria:

- G6 release readiness has been established.
- Required quality and security gates have been satisfied.
- Material risks and unresolved conditions have been disclosed to the decision authority.
- The proposed production deployment is within the approved release scope.
- The required authorization has been recorded.

Production authorization shall follow the release authorization model established in `engineering-governance.md` and `release-management.md`:

| Classification         | Production authorization                                                                                                  |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Tier 1 — Standard**  | Technical Lead or formally delegated release owner.                                                                       |
| **Tier 2 — Sensitive** | Technical Lead or delegated authority after required security and quality approvals. Material risks require CTO approval. |
| **Tier 3 — Critical**  | Explicit CTO authorization following technical, security, and operational readiness reviews.                              |

The CTO retains authority to block a release that presents unacceptable technical, security, operational, legal, or business risk.

**Gate outcome:** Authorized, Authorized with Conditions where permitted, or Not Authorized.

No production deployment may proceed without the applicable authorization.

### 5.8 G8 — Operational Acceptance

**Purpose:** Confirm that the deployed system or change has been verified in its operational environment and that responsibility for ongoing operation is established.

Minimum criteria:

- Deployment completed within the authorized scope.
- Production smoke tests or equivalent verification have been performed.
- Critical user journeys and affected integrations have been checked where applicable.
- Monitoring, logging, alerting, and operational visibility are functioning as required.
- Operational ownership and escalation responsibilities are clear.
- Required support documentation and handover information are available.
- Known operational issues and residual risks have been recorded.
- Deployment failures or unexpected behavior have been addressed or escalated.
- Recovery procedures are available and understood by the responsible personnel where required.

Evidence may include:

- Deployment records.
- Production verification results.
- Monitoring and alerting checks.
- Operational handover documentation.
- Known issue and incident records.
- Confirmation of operational ownership.

**Gate outcome:** Accepted, Accepted with Conditions, or Not Accepted.

Operational acceptance may follow deployment by an appropriate verification period where the nature of the system requires it. Until acceptance is established, outstanding operational responsibilities must remain explicitly assigned.

Operational acceptance does not eliminate the need for ongoing monitoring, maintenance, incident management, or periodic reassessment.

## 6. Defect and Finding Disposition

### 6.1 General requirements

Defects and findings identified during verification must be recorded and assessed according to their impact, likelihood, affected functionality, security implications, and consequences for users or business operations.

A defect must not be considered resolved merely because it has been acknowledged, assigned, deferred, or excluded from the immediate release scope.

Each material finding must have an appropriate disposition, such as:

- Resolved and verified.
- Accepted as a known limitation by the authorized owner.
- Deferred to a tracked future change with an assigned owner.
- Determined not to be a defect, with supporting rationale.
- Escalated for further investigation.

### 6.2 Blocking findings

The following generally prevent a gate from passing:

- Failure of mandatory acceptance criteria.
- Defects that prevent essential functionality or materially compromise system integrity.
- Unresolved critical security vulnerabilities.
- Security or privacy risks assessed as unacceptable.
- Failed mandatory tests or required reviews.
- Missing evidence necessary to establish compliance with applicable requirements.
- Unresolved legal or contractual non-compliance.
- Unresolved data migration or recovery risks that could cause unacceptable loss or corruption.
- Any other issue that makes the proposed progression unsafe or inconsistent with approved requirements.

The severity of a finding must be assessed in context. A numerical severity score alone does not determine whether a finding is blocking.

### 6.3 Non-blocking findings

Non-blocking findings may be accepted or deferred where:

- Their impact is understood.
- The residual risk is acceptable to the appropriate authority.
- The disposition is documented.
- An owner and appropriate follow-up action are assigned.
- The decision does not violate mandatory requirements or bypass an applicable approval.

Critical security findings, unacceptable risks, and applicable legal or contractual obligations cannot be reclassified as non-blocking merely to meet a delivery target.

### 6.4 Risk acceptance and exceptions

A gate decision must not be used to create informal exceptions.

Where a proposed deviation concerns a mandatory engineering requirement, the request must follow `01-governance/exception-management.md`.

An exception must be approved by the appropriate authority before the affected requirement is treated as formally excepted. Exceptions must be documented, scoped, time-bound, and subject to review.

No exception may authorize a violation of applicable law, binding contractual obligations without the required authorization, or an unacceptable risk prohibited by the governance framework.

## 7. Risk-Based Application

Quality gates apply to all project classifications. The depth of verification and evidence must be proportionate to the risk.

| Area                     | Tier 1 — Standard                                | Tier 2 — Sensitive                                                        | Tier 3 — Critical                                                                              |
| ------------------------ | ------------------------------------------------ | ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Requirements             | Clear scope and relevant acceptance criteria     | Documented requirements with stronger traceability                        | Formal requirements baseline and traceability appropriate to criticality                       |
| Architecture             | Proportionate technical review                   | Formal architecture review and risk assessment                            | Explicit architecture approval and comprehensive risk consideration                            |
| Code review              | Qualified independent review                     | Enhanced review for material or sensitive changes                         | Formal review with appropriate independence                                                    |
| Testing                  | Relevant functional and regression testing       | Broader functional, integration, and non-functional testing as applicable | Comprehensive risk-based verification, including failure and recovery scenarios where relevant |
| Security                 | Focused security assessment based on change risk | Documented security review and applicable security testing                | Comprehensive security assessment and appropriate independent review                           |
| Release readiness        | Proportionate release checklist                  | Documented release and operational readiness evidence                     | Detailed release, security, and operational readiness evidence                                 |
| Production authorization | Technical Lead or delegated release owner        | Technical Lead/delegate, with CTO approval for material risks             | Explicit CTO authorization                                                                     |
| Operational acceptance   | Deployment verification and ownership            | Documented operational handover and verification                          | Formal operational acceptance and appropriate resilience verification                          |

The table defines minimum expectations, not an exhaustive list of controls. Specific systems may require additional controls based on their data, exposure, dependencies, legal obligations, or business impact.

A change to a Tier 3 system does not automatically require repeating every historical assessment. The review must address the affected components and any dependencies or risks materially influenced by the change.

## 8. Automation and Continuous Integration

### 8.1 Automated quality controls

Where technically feasible and proportionate, repeatable quality checks should be integrated into development and CI/CD workflows.

Examples include:

- Build and compilation checks.
- Unit and integration test execution.
- Static code analysis.
- Dependency and vulnerability scanning.
- Secret detection.
- Code formatting and linting.
- Configuration and infrastructure validation.
- Artifact integrity checks.
- Automated acceptance or regression tests.

The specific tools and implementation methods may vary by project and technology stack.

### 8.2 Human review

Automation does not replace human assessment where contextual judgment is required.

Human review remains necessary for matters such as:

- Architecture suitability.
- Business logic correctness.
- Security design and authorization assumptions.
- Data protection implications.
- Defect severity and residual risk.
- Operational readiness.
- Approval of exceptions and production releases.

### 8.3 Automated gate enforcement

Where CI/CD controls are implemented:

- Mandatory checks should fail visibly when their required conditions are not met.
- Protected branches and release workflows should enforce applicable review and verification requirements where supported.
- Results must be associated with the relevant source revision or release artifact.
- Changes to quality-gate configurations must be controlled and reviewed.
- Any manual override must be authorized, traceable, and consistent with the exception and release-management requirements.

Automation must not create a false assurance of quality. Passing automated checks establishes only that the configured checks passed; it does not prove that all system requirements or risks have been addressed.

## 9. Gate Decisions and Responsibilities

### 9.1 Decision authority

Gate ownership and approval must follow the role definitions in `01-governance/roles-and-responsibilities.md` and the project classification model.

The responsible Technical Lead coordinates gate preparation and ensures that required evidence is available. The relevant reviewers assess the evidence within their areas of responsibility. The authorized decision-maker records the outcome.

The CTO retains the technical authority established by the engineering governance framework and may require further review or prevent progression where risk is unacceptable.

### 9.2 Separation of responsibilities

Where practical, implementation and independent verification should be performed by different individuals.

For higher-risk systems and material changes:

- The author must not be the sole independent reviewer.
- Security-sensitive changes require appropriate security review.
- Critical systems require a level of review independence proportionate to their impact.
- The decision authority must not rely solely on an unverified assertion from the implementer.

In a lean team, individuals may hold multiple roles. However, role combination must not eliminate independent review or approval where required by the system's classification.

### 9.3 Gate outcomes

Each gate must result in one of the following, as applicable:

| Outcome                                           | Meaning                                                                                |
| ------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Passed / Approved                                 | Applicable criteria have been satisfied and the gate is cleared.                       |
| Passed with Conditions / Approved with Conditions | Progression is permitted subject to documented conditions and authorized acceptance.   |
| Failed / Not Ready / Revision Required            | Required criteria have not been met; corrective action is required before progression. |
| Not Authorized                                    | The required decision authority has not granted permission to proceed.                 |
| Deferred / Further Investigation Required         | Insufficient information exists for a defensible decision.                             |

The exact outcome terminology may follow the relevant gate's governing document, but the meaning and implications must remain clear.

A condition must have an owner, an expected resolution point, and an explicit indication of whether it must be resolved before deployment or may be addressed after deployment under an approved plan.

## 10. Evidence and Recordkeeping

Quality gate decisions must be supported by records sufficient to demonstrate what was reviewed, what was decided, and who was responsible.

Depending on the project and gate, records may include:

- Requirements and acceptance criteria.
- Architecture reviews and decision records.
- Code review and merge records.
- Test plans, test results, and defect reports.
- Security assessment and vulnerability findings.
- Build and artifact identifiers.
- Release checklists and deployment records.
- Operational verification and handover records.
- Gate outcomes, conditions, approvals, and exceptions.

Records should be stored in the relevant project repository, approved document management system, or engineering tracking system.

Evidence must be identifiable, accessible to authorized reviewers, and retained according to applicable documentation, security, privacy, and records-management requirements.

Sensitive security findings, credentials, personal data, and confidential operational information must not be exposed through general-purpose project records without appropriate access controls.

## 11. Emergency Changes

Emergency changes may require an accelerated gate process to restore service, address an active security threat, or prevent material harm.

The accelerated process must:

- Be limited to the scope necessary to address the emergency.
- Preserve essential security and data-integrity safeguards.
- Obtain the applicable emergency deployment authorization.
- Record the reason for the expedited process and the risks accepted.
- Retain available implementation, testing, and deployment evidence.
- Complete retrospective review and any deferred verification as soon as reasonably practicable.
- Record and track outstanding corrective actions.

Emergency status does not create a general exemption from engineering governance. The detailed process is governed by `02-development-lifecycle/release-management.md` and `01-governance/exception-management.md`.

## 12. Existing and Legacy Systems

Existing systems may not have been developed under this quality-gate framework.

They must not automatically be considered non-compliant solely because historical evidence is unavailable or because their original delivery process differed.

When such systems are materially changed, onboarded, assessed, or prepared for a significant release:

- Applicable quality requirements must be assessed.
- Known defects and risks must be documented.
- Required verification must be performed for the affected scope.
- Material security, data-integrity, and operational risks must be escalated.
- Missing historical controls should be addressed through proportionate remediation planning.

The absence of historical evidence does not remove the obligation to assess current risks before authorizing material changes or production releases.

## 13. Non-Compliance

Failure to satisfy a mandatory gate criterion constitutes non-compliance with this standard unless a valid exception has been approved through the established process.

Examples include:

- Deploying without required production authorization.
- Bypassing mandatory reviews or verification.
- Falsifying, altering, or misrepresenting test or approval evidence.
- Treating unresolved blocking findings as accepted without authority.
- Deploying an artifact materially different from the version reviewed and authorized.
- Failing to complete required retrospective reviews following emergency changes.

Non-compliance must be assessed and addressed according to the engineering governance, security governance, and exception-management frameworks.

Repeated or material non-compliance may result in additional controls, remediation requirements, suspension of deployment authority, or escalation to the CTO and relevant management authority.

## 14. Review and Continuous Improvement

The CTO is responsible for maintaining this standard.

It must be reviewed:

- At least annually.
- Following material changes to engineering governance or the SDLC.
- Following significant incidents or recurring quality failures.
- When changes in applicable standards, regulations, or contractual requirements make revision necessary.
- When operational experience demonstrates that existing gates are ineffective or disproportionate.

Quality-gate effectiveness may be assessed using relevant indicators such as:

- Defects discovered after release.
- Production incidents attributable to engineering defects.
- Escaped security vulnerabilities.
- Repeated failures at the same gate.
- Emergency changes and subsequent corrective actions.
- Incomplete or missing verification evidence.
- Time and effort required to resolve recurring quality problems.

Metrics must be interpreted in context. They should support improvement rather than encourage teams to hide defects, avoid reporting incidents, or optimize for superficial gate-passing statistics.

Changes to this standard must follow the document-control and approval requirements of the engineering governance framework.

## 15. References

The following publications inform this standard. They provide recognized frameworks and practices; their inclusion does not by itself establish formal adoption, certification, or complete compliance with every provision.

### International standards

- **ISO/IEC/IEEE 12207:2026 — Systems and software engineering — Software life cycle processes.** Provides a lifecycle framework covering software acquisition, development, operation, maintenance, quality assurance, verification, validation, and related processes.
- **ISO/IEC/IEEE 29119-1:2022 — Software testing — Part 1: Concepts and definitions.** Provides foundational concepts and terminology for software testing.
- **ISO/IEC/IEEE 29119-2:2021 — Software testing — Part 2: Test processes.** Defines generic test processes applicable across software lifecycle models.
- **ISO/IEC 25010:2023 — Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model.** Provides a product-quality model useful for identifying and evaluating relevant quality characteristics.

### Security and engineering guidance

- **NIST SP 800-218, Version 1.1 — Secure Software Development Framework (SSDF).** Provides secure software development practices that can be integrated into lifecycle and delivery processes.
- **OWASP Application Security Verification Standard (ASVS).** Provides verifiable application security requirements that can inform security verification and acceptance criteria.

The applicable editions and adoption status of external standards must be maintained in `01-governance/standards-register.md`.

---

## 16. Approval

This document is a draft and does not become an authoritative mandatory standard until formally approved.

| Approval Role            | Name            | Decision | Date    |
| ------------------------ | --------------- | -------- | ------- |
| Chief Technology Officer | To be completed | Pending  | Pending |

**Document status:** Draft for Approval
