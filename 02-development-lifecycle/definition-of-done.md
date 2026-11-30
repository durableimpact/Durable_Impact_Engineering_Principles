# Definition of Done (DoD)

**Document ID:** DI-SDLC-DOD-001  
**Owner:** Chief Technology Officer (CTO)  
**Approving Authority:** CTO  
**Version:** 1.0  
**Status:** Draft for Approval  
**Classification:** Internal – Engineering Governance  
**Effective Date:** Upon formal approval  
**Review Cycle:** Annually  
**Parent Document:** DI-SDLC-001 – Software Development Lifecycle  
**Related Documents:** Requirements Engineering, Architecture Approval, Testing Policy, Code Review, Security Governance, Release Management

---

## 1. Purpose

This document establishes the minimum conditions that must be satisfied before software development work can be considered complete.

The Definition of Done (DoD) provides a consistent quality and completion standard across Durable Impact projects.

It ensures that completed work is not merely implemented but also appropriately reviewed, tested, documented and verified according to its scope and risk.

## 2. Scope and Applicability

This standard applies to:

- Individual development tasks and code changes.
- Features and functional components.
- Bug fixes and maintenance activities.
- Integrations and infrastructure changes.
- Release candidates and production releases.
- Software delivered by external development partners.

The required level of verification and evidence must reflect the nature of the work and the project's classification.

## 3. Completion Levels

Durable Impact recognizes three complementary levels of completion.

### 3.1 Development Task Completion

A development task is considered done when:

- The agreed implementation is complete.
- Applicable coding and security standards have been followed.
- Required code review has been completed.
- Relevant tests have passed.
- No unresolved blocking defect remains.
- Relevant technical documentation has been updated.
- The work has been integrated into the appropriate source-control branch or codebase.

### 3.2 Feature Completion

A feature is considered done when:

- Its approved functional requirements have been implemented.
- All associated acceptance criteria have been satisfied.
- Relevant integration and regression tests have passed.
- Applicable security and authorization requirements have been verified.
- User-facing behavior and error handling are appropriate.
- Relevant documentation and user guidance have been updated.
- Outstanding limitations have been recorded and accepted by the appropriate authority.

### 3.3 Release Completion

A release is considered complete only when:

- Required development and feature-level completion criteria are satisfied.
- Mandatory quality and security gates have been passed.
- Release readiness has been assessed.
- Required production authorization has been obtained.
- Deployment has been successfully verified.
- Operational ownership and support arrangements have been established.
- Required release and deployment records have been retained.

Release completion is governed further by `02-development-lifecycle/release-management.md`.

## 4. Universal Completion Requirements

Regardless of project methodology, completed work must satisfy the following applicable requirements.

### 4.1 Requirements and Acceptance

- Work must correspond to an approved requirement, task or authorized change.
- Acceptance criteria must be satisfied.
- Scope changes must be documented and appropriately approved.
- Known limitations must be communicated.

### 4.2 Implementation Quality

- Code must follow applicable coding conventions.
- Changes must be understandable and maintainable.
- Unnecessary duplication and complexity must be avoided.
- Errors and exceptional conditions must be handled appropriately.
- Secrets and sensitive information must not be embedded in source code.

### 4.3 Code Review and Source Control

- Changes must be committed to the appropriate version-controlled repository.
- Required peer or technical review must be completed.
- Review findings that prevent acceptance must be resolved.
- The change must not introduce unauthorized or unexplained modifications.

### 4.4 Testing and Verification

- Relevant tests must be executed successfully.
- Critical affected functionality must be verified.
- Relevant regression tests must pass.
- Known defects must be recorded and classified.
- Test failures must not be ignored or concealed.

### 4.5 Security and Data Protection

- Applicable authentication and authorization requirements must be satisfied.
- Input validation and data-handling requirements must be respected.
- Sensitive information must be appropriately protected.
- Relevant security findings must be resolved or formally treated.
- No unresolved critical security vulnerability may be accepted as ordinary completion.

### 4.6 Documentation

- Relevant technical documentation must reflect material changes.
- API, configuration and integration documentation must be updated where affected.
- Important implementation decisions must be recorded where necessary.
- Operational instructions must be updated when the change affects system operation.

## 5. Defects and Incomplete Work

Work must not be marked as done while unresolved defects prevent the agreed acceptance criteria from being satisfied.

Outstanding defects must be:

- Recorded in the approved project management system.
- Assigned an appropriate severity or priority.
- Linked to the affected feature or release where practical.
- Assigned an owner and resolution plan.

Non-blocking defects may be accepted only when their impact is understood and the appropriate authority explicitly accepts the residual risk.

Critical security findings, material data-integrity risks and other unacceptable risks must prevent completion or release until appropriately addressed.

## 6. Risk-Based Application

The Definition of Done must be applied proportionately to the project's classification.

| Area                  | Tier 1 – Standard                        | Tier 2 – Sensitive                         | Tier 3 – Critical                                         |
| --------------------- | ---------------------------------------- | ------------------------------------------ | --------------------------------------------------------- |
| Code review           | Required according to change risk        | Formal review required                     | Formal review with appropriate independence               |
| Testing               | Relevant functional and regression tests | Broader integration and regression testing | Comprehensive risk-based verification                     |
| Security              | Applicable security checks               | Documented security review                 | Enhanced security assessment and evidence                 |
| Documentation         | Relevant technical documentation         | Technical and operational documentation    | Comprehensive technical, security and operational records |
| Defect acceptance     | No blocking defects                      | No unacceptable high-impact defects        | No unresolved critical or unacceptable material defects   |
| Verification evidence | Sufficient project records               | Documented test and security evidence      | Detailed, traceable verification evidence                 |

These are minimum expectations. Additional controls may be required by the nature of a particular feature, change or risk, even where the overall application has a lower classification.

## 7. External Contributions

Software or code delivered by contractors and external development partners must satisfy the same applicable completion requirements.

Before acceptance, Durable Impact must have sufficient evidence that:

- Agreed requirements have been met.
- Code and deliverables have been reviewed.
- Relevant tests have been completed.
- Security requirements have been addressed.
- Required documentation has been supplied.
- Known defects and limitations have been disclosed.

Payment or contractual delivery milestones do not automatically constitute technical acceptance.

## 8. Evidence of Completion

Completion must be demonstrable through appropriate records.

Depending on the work, evidence may include:

- Approved requirements and acceptance criteria.
- Pull requests and code review records.
- Automated test results.
- Manual testing and verification records.
- Security review findings.
- Updated technical documentation.
- Issue or task completion records.
- Release and deployment records.

Evidence must be retained in the relevant project repository or approved company system.

A verbal declaration that work is complete is not sufficient where formal verification is required.

## 9. Exceptions

Where a completion criterion cannot reasonably be satisfied, the deviation must be assessed and authorized through the Engineering Exception Management procedure.

An exception must identify the affected criterion, justification, risk, compensating controls and responsible owner.

No individual may independently waive mandatory completion requirements.

## 10. Accountability

Developers are responsible for ensuring that their work meets the applicable completion criteria.

Technical Leads and Project Technical Owners are responsible for verifying task and feature completion.

QA and Security Reviewers must provide the verification assigned to their respective roles.

The CTO oversees compliance and retains the authority to reject work that does not meet mandatory engineering requirements.

Business acceptance does not replace technical verification or release authorization.

## 11. Related Documents

- `01-governance/engineering-policy.md`
- `01-governance/engineering-governance.md`
- `01-governance/roles-and-responsibilities.md`
- `01-governance/project-classification.md`
- `01-governance/exception-management.md`
- `02-development-lifecycle/software-development-lifecycle.md`
- `02-development-lifecycle/requirements-engineering.md`
- `02-development-lifecycle/architecture-approval.md`
- `02-development-lifecycle/release-management.md`
- `05-quality-assurance/testing-policy.md`
- `05-quality-assurance/code-review.md`
- `05-quality-assurance/quality-gates.md`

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
