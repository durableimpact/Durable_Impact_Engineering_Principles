# Code Review Standard

**Document ID:** DI-QA-CR-001  
**Document Owner:** Chief Technology Officer (CTO)  
**Approving Authority:** Chief Technology Officer / Authorized Delegate  
**Version:** 1.0  
**Status:** Draft for Approval  
**Classification:** Internal  
**Review Cycle:** Annually, or following material changes to engineering practices  
**Parent Policy:** `01-governance/engineering-policy.md`

---

## 1. Purpose

This standard establishes the requirements and practices governing source code review at Durable Impact.

Code review is a systematic examination of proposed code changes by a qualified person other than the author, intended to identify defects, improve maintainability, verify engineering standards, and reduce security and operational risks before changes are integrated into a shared codebase.

Its objectives are to:

- Improve correctness and reliability.
- Identify implementation defects before they reach production.
- Detect security weaknesses and unsafe coding practices.
- Maintain consistency with approved architecture and engineering standards.
- Improve readability and long-term maintainability.
- Verify that appropriate tests and documentation accompany changes.
- Encourage knowledge sharing and collective ownership of software systems.

Code review is a mandatory engineering quality control for changes to maintained application source code, subject to the exceptions and proportionality provisions established in this standard.

## 2. Scope

This standard applies to code changes involving:

- Application source code.
- Backend services and APIs.
- Frontend and mobile application code.
- Database queries, schema definitions, and migrations.
- Authentication and authorization mechanisms.
- Infrastructure as Code and deployment scripts.
- CI/CD pipeline definitions.
- Security configurations and application settings.
- Automated tests and test infrastructure.
- Scripts, utilities, and background processing.
- Third-party integrations and custom extensions.

It applies to code developed internally and to externally delivered code incorporated into Durable Impact systems.

The standard applies to all relevant code changes, including new features, defect corrections, refactoring, dependency-related changes, and maintenance work.

Generated files, machine-produced artifacts, and purely non-executable content may be handled differently where their generation process and source changes have been appropriately reviewed.

## 3. Reference Standards and Guidance

Code review practices should be informed by the following recognized standards and engineering guidance.

| Reference                                               | Relevance                                                                                                          |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| ISO/IEC/IEEE 12207:2026                                 | Software lifecycle processes, including verification, review, and engineering quality activities.                  |
| NIST SP 800-218 (SSDF)                                  | Secure software development practices, including code review and security verification activities.                 |
| OWASP Secure Code Review guidance                       | Identification of application security weaknesses through manual source-code examination.                          |
| OWASP Application Security Verification Standard (ASVS) | Testable application-security requirements that can inform code review.                                            |
| Google Engineering Practices — Code Review              | Practical guidance on review quality, maintainability, reviewer responsibilities, and efficient change evaluation. |
| CWE                                                     | Common Weakness Enumeration for understanding and identifying classes of software weaknesses.                      |

These references provide recognized principles and practical guidance. They do not imply certification or automatic adoption of every recommendation.

Applicable versions and adopted requirements must be maintained in the Engineering Standards Register.

## 4. Code Review Principles

All code reviews must follow these principles.

### 4.1 Independent Examination

A change must be examined by someone other than its author before integration into a protected shared codebase.

The reviewer must have sufficient technical understanding to evaluate the relevant change.

### 4.2 Correctness Before Preference

Reviews must prioritize correctness, security, reliability, and maintainability over personal coding preferences.

A reviewer should not block a technically sound change solely because they would have implemented it differently.

### 4.3 Maintainability

Code should remain understandable and reasonably easy to modify by future maintainers.

Reviewers should consider clarity, naming, complexity, coupling, consistency, and unnecessary abstractions.

### 4.4 Security by Design

Security implications must be considered during review, particularly when changes affect authentication, authorization, data handling, external interfaces, privileged operations, or trust boundaries.

### 4.5 Proportionality

Review depth must reflect the complexity, impact, and risk of the change.

A small documentation correction does not require the same scrutiny as a change to payment processing or access-control mechanisms.

### 4.6 Constructive Collaboration

Code review must support engineering quality and knowledge sharing.

Feedback should be specific, respectful, technically justified, and focused on improving the implementation.

### 4.7 Traceability

Material changes and their review outcomes must be traceable through the applicable version-control and project-management records.

## 5. Code Review Workflow

Code changes must follow a controlled review process before integration.

The recommended workflow is:

1. **Prepare the change:** The author implements and locally verifies the change.
2. **Submit for review:** The author creates a pull request, merge request, or equivalent review record.
3. **Provide context:** The author explains the purpose, scope, relevant requirements, and potential impact.
4. **Review the change:** The reviewer examines the implementation and supporting evidence.
5. **Record findings:** Review comments and required corrections are documented.
6. **Address feedback:** The author resolves blocking findings and responds to relevant comments.
7. **Verify corrections:** The reviewer or appropriate testing process verifies material changes.
8. **Approve:** The reviewer approves the change when applicable requirements are satisfied.
9. **Integrate:** The change is merged through the authorized repository workflow.

A review must evaluate the final version of the proposed change, including material modifications made after an earlier approval.

Approval of an earlier version does not automatically approve subsequent changes.

## 6. Author Responsibilities

The author is responsible for submitting a reviewable change.

Before requesting review, the author must:

- Ensure the change addresses an identified requirement, task, or approved technical objective.
- Follow applicable architecture and coding standards.
- Verify the change locally to an appropriate extent.
- Include relevant automated tests or explain why additional tests are unnecessary.
- Review their own changes for obvious errors.
- Remove unrelated modifications and unnecessary files.
- Avoid committing secrets, credentials, or sensitive information.
- Update relevant documentation where behavior, configuration, or interfaces change.
- Identify material security, data, performance, and operational implications.
- Provide sufficient context for the reviewer.

The author should keep changes reasonably focused and understandable.

Large changes should be divided into smaller reviewable units where technically practical. However, changes must not be fragmented in a way that hides dependencies, prevents meaningful review, or leaves the system in an unsafe intermediate state.

### 6.1 Review Request Information

A review request should contain:

- A clear title and description.
- The purpose and scope of the change.
- Related requirement, issue, or task references.
- Relevant architectural decisions where applicable.
- Summary of implementation changes.
- Tests performed and their results.
- Known limitations or outstanding concerns.
- Relevant screenshots, logs, or evidence where useful.

## 7. Reviewer Responsibilities

The reviewer is responsible for assessing whether the proposed change meets applicable engineering requirements.

The reviewer must:

- Understand the purpose and relevant context of the change.
- Examine the implementation sufficiently to assess its behavior.
- Identify defects, security concerns, and maintainability problems.
- Evaluate whether appropriate tests have been provided.
- Consider the effect on existing functionality and system architecture.
- Identify missing documentation where necessary.
- Record material concerns clearly.
- Approve only when applicable requirements have been satisfied.

Reviewers must not approve changes they have not examined sufficiently or do not understand.

Where a change involves a specialized area beyond the reviewer's competence, additional review by a qualified person must be obtained.

Examples include cryptography, complex authorization mechanisms, concurrency, financial transactions, privacy-sensitive processing, and critical infrastructure changes.

## 8. Code Review Areas

The depth of review must reflect the nature of the change. The following areas provide the principal review considerations.

### 8.1 Correctness and Functional Behavior

Reviewers should assess:

- Whether the implementation satisfies its intended requirements.
- Whether business rules are implemented correctly.
- Whether edge cases and failure conditions are handled.
- Whether data transformations and calculations are correct.
- Whether state changes occur in the expected order.
- Whether error handling is appropriate.
- Whether the change introduces regressions.

### 8.2 Architecture and Design

Reviewers should assess:

- Consistency with approved architecture.
- Appropriate separation of responsibilities.
- Dependency direction and coupling.
- Interface and contract compatibility.
- Appropriate use of existing components.
- Avoidance of unnecessary complexity.
- Whether the change introduces architectural decisions requiring documentation or approval.

The review should favor simple, maintainable solutions over unnecessary layers, abstractions, or design patterns.

### 8.3 Readability and Maintainability

Reviewers should assess:

- Clarity of naming.
- Logical organization.
- Understandable control flow.
- Appropriate function and module responsibilities.
- Consistency with project conventions.
- Avoidance of unnecessary duplication.
- Appropriate comments and documentation.
- Ease of future modification and troubleshooting.

Comments should generally explain reasoning, constraints, or non-obvious behavior rather than merely restate what the code already expresses.

### 8.4 Security

Security-sensitive changes require particular scrutiny.

Reviewers should consider:

- Input validation and injection prevention.
- Authentication and session management.
- Authorization and object-level access control.
- Secure handling of credentials and secrets.
- Sensitive data exposure.
- Cryptographic implementation and configuration.
- File upload and download handling.
- API security and request validation.
- Logging and error disclosure.
- External dependencies and trust boundaries.
- Abuse prevention and rate limiting.
- Compliance with applicable threat-model mitigations.

A code review does not replace specialized security testing where required.

### 8.5 Data Integrity and Database Operations

Reviewers should assess:

- Correctness of data models and relationships.
- Transaction boundaries.
- Concurrency and race conditions.
- Data validation and integrity constraints.
- Migration safety and reversibility.
- Query security and performance.
- Idempotency where relevant.
- Preservation of existing data.
- Appropriate handling of failures and partial operations.

Changes involving destructive migrations or critical data operations require additional scrutiny.

### 8.6 Performance and Resource Management

Reviewers should consider:

- Inefficient algorithms or queries.
- Unnecessary network requests.
- Excessive database operations.
- Memory and resource consumption.
- Potential blocking operations.
- Unbounded processing or uncontrolled concurrency.
- Caching correctness.
- Potential denial-of-service conditions.

Optimization should be based on meaningful performance considerations rather than premature complexity.

### 8.7 Testing

Reviewers must assess whether:

- Tests cover the relevant behavior.
- Important edge cases are considered.
- Tests verify meaningful outcomes.
- Regression risks are addressed.
- Test data and test environments are appropriate.
- Tests are reliable and maintainable.
- Test results are available where required.

Tests should not be accepted merely because they execute successfully. Their assertions and coverage must be meaningful.

### 8.8 Documentation and Configuration

Reviewers should consider whether changes require updates to:

- API documentation.
- Technical documentation.
- User-facing instructions.
- Environment configuration.
- Database migration instructions.
- Deployment procedures.
- Operational guidance.
- Architecture Decision Records.

Configuration changes must be examined for security, compatibility, and deployment implications.

## 9. Security-Sensitive Changes

Some changes require enhanced security review regardless of their overall size.

Examples include modifications to:

- Authentication and identity management.
- Authorization and permission enforcement.
- Session handling and token validation.
- Cryptographic operations.
- Payment and financial transaction logic.
- Personal or sensitive data processing.
- Publicly exposed APIs.
- File handling and deserialization.
- Administrative and privileged functionality.
- Security controls and audit mechanisms.
- External integrations involving sensitive data.
- Deployment and infrastructure security boundaries.

For such changes:

1. The reviewer must have relevant security knowledge.
2. The review must consider applicable threat models and security requirements.
3. Material security implications must be documented.
4. Additional security testing must be performed where warranted.
5. Unresolved critical security concerns must block integration or release as applicable.

Where independent security review is required by the system's classification, ordinary peer approval alone is insufficient.

## 10. Review Findings and Feedback

Review findings must be clear and actionable.

Comments should identify:

- The relevant code or design issue.
- Why it matters.
- The potential consequence.
- A suggested correction or direction where useful.
- Whether the issue blocks approval.

Review comments should be categorized as follows:

### 10.1 Blocking Findings

Blocking findings identify issues that must be resolved before approval.

Examples include:

- Incorrect business logic.
- Security vulnerabilities.
- Unauthorized access paths.
- Data integrity risks.
- Broken critical functionality.
- Unsafe migrations.
- Missing mandatory verification.
- Material violations of approved architecture or requirements.

### 10.2 Non-Blocking Findings

Non-blocking findings identify improvements that do not prevent integration.

Examples include:

- Minor readability improvements.
- Non-critical naming suggestions.
- Optional refactoring opportunities.
- Documentation improvements that are not required for the current change.

Non-blocking feedback may be addressed in the current change or recorded for future work, depending on its importance.

Reviewers must avoid turning subjective preferences into mandatory corrections.

### 10.3 Disagreements

Where an author and reviewer disagree:

- Both parties should explain their technical reasoning.
- The discussion should focus on requirements, evidence, and engineering consequences.
- The Technical Lead should resolve disagreements within their authority.
- Material architectural, security, or risk decisions must be escalated to the appropriate authority.

A disagreement must not be resolved by silently ignoring a material security or quality concern.

## 11. Approval and Integration Requirements

Changes to maintained application source code must receive at least one qualified review approval before integration into the protected shared codebase.

The following conditions apply:

- Authors must not approve their own changes as the independent review.
- Required automated checks must pass.
- Blocking review findings must be resolved.
- Material reviewer concerns must be addressed.
- Required additional technical or security approvals must be obtained.
- The final integrated change must correspond to the reviewed version.

Repositories should enforce these requirements through branch protection or equivalent version-control controls where supported.

The Technical Lead is responsible for ensuring that the repository workflow supports this standard.

A reviewer approval does not replace testing, security verification, architecture approval, or release authorization.

## 12. Review Independence and System Classification

Review independence and depth must reflect the system's classification.

| Classification         | Minimum expectations                                                                                                                                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Tier 1 — Standard**  | At least one qualified reviewer independent of the author. Standard technical review and applicable automated checks.                                                                                        |
| **Tier 2 — Sensitive** | Qualified peer review, with additional technical or security review for material sensitive changes.                                                                                                          |
| **Tier 3 — Critical**  | Formal review with appropriate independence, qualified technical assessment, and additional security review where applicable. Material decisions require CTO oversight according to governance requirements. |

For Tier 3 systems, critical changes must not rely solely on review by the individual who implemented them.

The reviewer must be sufficiently independent to challenge the implementation and evaluate its consequences objectively.

Reviewers may be internal personnel or qualified external specialists where appropriate.

## 13. Review of Different Change Types

### 13.1 Bug Fixes

Bug fixes must be reviewed for:

- Correct identification of the root cause.
- Correctness of the proposed fix.
- Regression risk.
- Appropriate tests demonstrating the defect and its correction.
- Potential impact on related functionality.

### 13.2 New Features

Feature reviews must consider:

- Approved requirements and acceptance criteria.
- Architecture and interface consistency.
- Security and data handling.
- Functional completeness.
- Testing and documentation.
- Compatibility with existing behavior.

### 13.3 Refactoring

Refactoring reviews must establish that:

- Intended behavior remains unchanged unless explicitly approved.
- Relevant regression tests are available.
- The refactoring improves or preserves maintainability.
- Unrelated functionality is not unintentionally modified.
- Architectural consequences are understood.

### 13.4 Database and Migration Changes

Database changes require particular attention to:

- Data preservation.
- Schema compatibility.
- Migration sequencing.
- Transaction safety.
- Rollback or recovery considerations.
- Production data impact.
- Performance implications.

Destructive changes must not be approved without appropriate safeguards and authorization.

### 13.5 Infrastructure and Pipeline Changes

Infrastructure and pipeline changes must be reviewed for:

- Access-control implications.
- Secret exposure.
- Environment separation.
- Deployment integrity.
- Network exposure.
- Configuration security.
- Recovery and operational consequences.

Relevant infrastructure and DevOps standards apply.

### 13.6 Emergency Changes

Emergency changes may use an accelerated review process where necessary to restore service or address an immediate security risk.

However:

- The reason for emergency handling must be documented.
- The change must receive appropriate technical verification.
- Security and operational risks must be considered.
- Required review must occur as soon as reasonably practicable.
- Retrospective review and evidence must be retained.
- Emergency changes must follow the applicable incident and emergency change procedures.

Emergency handling must not become a routine method for bypassing review requirements.

## 14. AI-Assisted and Automatically Generated Code

Code produced or materially modified using AI-assisted development tools, code generators, or automated agents is subject to the same review requirements as manually written code.

The author remains responsible for the submitted change.

Reviewers must not assume that generated code is correct, secure, maintainable, or consistent with the approved architecture merely because it was produced by an automated tool.

Where applicable, review should consider:

- Correctness and completeness.
- Security vulnerabilities.
- Licensing and dependency implications.
- Inappropriate or unnecessary generated complexity.
- Data exposure through development tools.
- Test quality and reliability.
- Compatibility with existing systems.

Sensitive source code, credentials, personal information, or confidential business data must not be submitted to external AI tools unless their use is authorized and complies with applicable data-protection and security requirements.

## 15. Review Records and Evidence

Code review records must be retained through the repository or another approved engineering record system.

Records should provide:

- Change identifier.
- Author.
- Reviewer or reviewers.
- Description of the change.
- Review comments and decisions.
- Approval status.
- Relevant automated check results.
- Resolution of blocking findings.
- Additional approvals where required.
- Integration reference and date.

Records must be sufficiently complete to support technical investigation, audit, and accountability.

Review evidence must be protected against unauthorized alteration or deletion according to applicable recordkeeping requirements.

## 16. Review Efficiency and Continuous Improvement

Code review should improve codebase health without creating unnecessary delivery delays.

Teams should:

- Submit reasonably focused changes.
- Provide sufficient context.
- Avoid unnecessary review complexity.
- Use automated formatting, linting, and testing to reduce repetitive manual checks.
- Prioritize substantive correctness and security concerns.
- Provide timely and constructive feedback.
- Identify recurring review findings and address their root causes.

Review turnaround expectations should be established according to team capacity and delivery needs rather than imposing arbitrary universal deadlines.

Repeated defects or recurring review findings should inform improvements to coding standards, architecture, developer guidance, and test automation.

## 17. Compliance and Non-Compliance

All applicable code changes must follow this standard.

Unreviewed integration of changes, unauthorized self-approval, or bypassing mandatory review requirements may constitute an engineering governance violation.

Corrective action may include:

- Additional review.
- Reversion or correction of the affected change.
- Security or quality reassessment.
- Additional testing.
- Review workflow improvements.
- Formal risk escalation.
- Restriction of integration privileges where justified.

The CTO may require enhanced review controls for systems or changes presenting unacceptable risks.

## 18. Related Documents

This standard must be read alongside:

- `01-governance/engineering-policy.md`
- `01-governance/engineering-governance.md`
- `01-governance/roles-and-responsibilities.md`
- `01-governance/project-classification.md`
- `01-governance/exception-management.md`
- `02-development-lifecycle/software-development-lifecycle.md`
- `02-development-lifecycle/requirements-engineering.md`
- `02-development-lifecycle/definition-of-done.md`
- `02-development-lifecycle/release-management.md`
- `03-architecture/architecture-principles.md`
- `03-architecture/application-structure.md`
- `03-architecture/database-standards.md`
- `03-architecture/api-standards.md`
- `04-security/security-governance.md`
- `04-security/secure-coding.md`
- `04-security/application-security.md`
- `04-security/identity-and-access-management.md`
- `04-security/threat-modeling.md`
- `04-security/vulnerability-management.md`
- `04-security/security-review-checklist.md`
- `05-quality-assurance/testing-policy.md`
- `05-quality-assurance/quality-gates.md`
- `05-quality-assurance/test-automation.md`
- `06-devops/git-workflow.md`
- `06-devops/cicd-standards.md`
- `09-maintenance/technical-debt.md`

## 19. Document Control and Approval

This document is maintained in the Durable Impact Engineering repository. Changes must be reviewed and approved by the appropriate authority before becoming effective.

### Revision History

| Version | Date    | Description                  | Status             |
| ------- | ------- | ---------------------------- | ------------------ |
| 1.0     | Pending | Initial code review standard | Draft for Approval |

### Approval

| Role                                       | Name    | Approval Date | Status  |
| ------------------------------------------ | ------- | ------------- | ------- |
| Chief Technology Officer                   | Pending | Pending       | Pending |
| Authorized Company Management, if required | Pending | Pending       | Pending |
