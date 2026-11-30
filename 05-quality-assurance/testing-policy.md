# Software Testing Policy

**Document ID:** DI-QA-TEST-001  
**Document Owner:** Chief Technology Officer (CTO)  
**Approving Authority:** Chief Technology Officer / Authorized Delegate  
**Version:** 1.0  
**Status:** Draft for Approval  
**Classification:** Internal  
**Review Cycle:** Annually, or following material changes to engineering practices or quality requirements  
**Parent Policy:** `01-governance/engineering-policy.md`

---

## 1. Purpose

This policy establishes the principles, responsibilities, and minimum requirements governing software testing and quality assurance at Durable Impact.

Its purpose is to ensure that software systems are verified against their requirements, behave reliably under expected conditions, and meet applicable functional, technical, security, and operational expectations before release.

The policy establishes a consistent approach to:

- Planning and performing software testing throughout the development lifecycle.
- Verifying functional and non-functional requirements.
- Identifying and managing defects.
- Assessing software quality and release readiness.
- Maintaining appropriate testing evidence.
- Applying risk-based testing practices.
- Improving software quality through continuous feedback.

Testing must be treated as an integral engineering activity, not as a final inspection performed immediately before deployment.

## 2. Scope

This policy applies to:

- All software applications developed or maintained by Durable Impact.
- New features, enhancements, bug fixes, and significant configuration changes.
- APIs, integrations, databases, and backend services.
- Web, mobile, desktop, and other software interfaces.
- Infrastructure and deployment configurations where verification is required.
- Third-party software and externally delivered components integrated into Durable Impact systems.
- Software developed by contractors or external development partners on behalf of Durable Impact.

It applies across the software development lifecycle, including requirements definition, design, implementation, verification, release, maintenance, and retirement.

Existing systems are included. Their testing practices must be progressively assessed and improved according to their classification, current condition, and operational risk. This policy does not automatically require legacy systems to be rewritten or subjected to identical testing processes regardless of context.

## 3. Reference Standards and Professional Guidance

Durable Impact's testing practices should be informed by recognized international software engineering and testing standards.

| Reference                                               | Relevance                                                                                   |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| ISO/IEC/IEEE 29119-1:2022                               | General concepts and terminology for software testing.                                      |
| ISO/IEC/IEEE 29119-2:2021                               | Software testing processes applicable across development lifecycle models.                  |
| ISO/IEC/IEEE 29119 series                               | Test documentation, test techniques, and related testing practices.                         |
| ISO/IEC 25010:2023                                      | Software product quality characteristics and quality evaluation.                            |
| ISTQB Certified Tester Foundation Level (CTFL) v4.0.1   | Recognized testing principles, techniques, test management, and defect management guidance. |
| ISO/IEC 25023:2016                                      | Measurement of system and software product quality.                                         |
| OWASP Application Security Verification Standard (ASVS) | Security verification requirements for web applications and services, where applicable.     |

These references provide a foundation for testing concepts, processes, and quality evaluation.

Their inclusion does not imply that Durable Impact has adopted every requirement or obtained certification against them. Applicable versions, scope, and adoption decisions must be recorded in the Engineering Standards Register.

## 4. Quality Assurance and Quality Control

Durable Impact distinguishes between quality assurance and quality control.

### 4.1 Quality Assurance

Quality assurance focuses on establishing and improving the processes, engineering practices, and controls that help prevent defects and produce reliable software.

Examples include:

- Engineering standards and development procedures.
- Requirements and architecture reviews.
- Code review practices.
- Testing policies and strategies.
- CI/CD quality controls.
- Developer guidance and continuous improvement.

### 4.2 Quality Control

Quality control focuses on evaluating software and its deliverables to determine whether they meet defined requirements and quality expectations.

Examples include:

- Functional and integration testing.
- Regression testing.
- Performance and reliability testing.
- Security verification.
- Acceptance testing.
- Defect identification and verification.

Both activities are necessary. Testing alone cannot compensate for consistently poor engineering practices, and documented processes cannot establish software quality without appropriate verification.

## 5. Software Quality Principles

All testing activities must follow these principles.

### 5.1 Testing Throughout the Lifecycle

Testing must begin as early as practical and continue throughout the development lifecycle.

Requirements, architecture, source code, integrations, deployment configurations, and operational behavior may all require verification.

### 5.2 Risk-Based Testing

Testing effort must reflect the likelihood and consequences of failure.

Critical business operations, sensitive information, security boundaries, financial transactions, and high-impact functionality require greater verification attention than low-risk components.

### 5.3 Requirements-Based Verification

Testing must establish whether the software satisfies its approved requirements and acceptance criteria.

Where possible, requirements must be traceable to relevant test cases and results.

### 5.4 Defect Prevention

Engineering teams should identify ambiguity, design weaknesses, and implementation risks early rather than relying exclusively on post-development testing.

### 5.5 Appropriate Independence

Testing should provide sufficient objectivity for the risk being assessed.

Developers may test their own work, but higher-risk systems and critical functionality require additional review or independent verification where appropriate.

### 5.6 Repeatability and Evidence

Testing must be sufficiently documented and repeatable to support review, defect investigation, and release decisions.

### 5.7 Continuous Improvement

Testing practices must evolve based on defects, production incidents, user feedback, changing requirements, and lessons learned.

### 5.8 Testing Has Limits

Testing can identify defects and provide evidence of quality, but it cannot prove that software is completely defect-free or secure under every possible condition.

Test results must therefore be interpreted within the scope, coverage, and limitations of the assessment performed.

## 6. Testing Strategy and Planning

Testing must be planned according to the system's purpose, classification, complexity, and risk.

The testing approach should be established during project planning and refined as requirements and architecture become clearer.

A test strategy or test plan should define, as appropriate:

- Testing objectives and scope.
- Relevant requirements and acceptance criteria.
- Testing levels and types.
- Test environment and configuration.
- Test data requirements.
- Testing responsibilities.
- Test design and execution approach.
- Required tools and automation.
- Defect reporting and management procedures.
- Entry and exit criteria.
- Evidence and reporting expectations.
- Relevant risks, assumptions, and limitations.

A standalone test plan is not mandatory for every small change. For straightforward work, testing scope and expectations may be documented directly in the task, feature specification, or release record.

Tier 2 and Tier 3 systems require more explicit testing planning and evidence proportionate to their risk.

## 7. Testing Levels

Testing should be organized across appropriate levels.

### 7.1 Unit or Component Testing

Unit testing verifies individual functions, methods, classes, or isolated components.

It should be used to verify:

- Business rules and calculations.
- Input validation and edge cases.
- Data transformations.
- Error handling.
- Important application logic.
- Component-level behavior.

Unit tests should be reasonably isolated, deterministic, and maintainable.

### 7.2 Integration Testing

Integration testing verifies that components, services, databases, and external dependencies interact correctly.

It should cover relevant areas such as:

- API communication.
- Database operations.
- Authentication and identity-provider integration.
- Payment and financial service integrations.
- Message queues and background processing.
- Third-party services.
- Data exchange and transaction boundaries.

Integration testing must consider failures, timeouts, invalid responses, and unexpected dependency behavior where relevant.

### 7.3 System Testing

System testing evaluates the behavior of the integrated application as a whole.

It should verify:

- End-to-end functionality.
- Business workflows.
- System requirements.
- Data integrity.
- Security-related behavior.
- Error handling.
- Relevant performance and reliability expectations.

### 7.4 Acceptance Testing

Acceptance testing determines whether the system or feature meets the agreed business and user requirements.

It may involve:

- Business owners.
- Product owners.
- Authorized users.
- Customer representatives.
- Other designated acceptance authorities.

Acceptance testing must be based on defined acceptance criteria.

Business acceptance does not replace technical verification, security approval, or production authorization.

### 7.5 Regression Testing

Regression testing verifies that changes have not adversely affected existing functionality.

It must be considered whenever changes affect:

- Existing business rules.
- Shared components.
- APIs and integration contracts.
- Database schemas or migrations.
- Authentication and authorization.
- Critical workflows.
- Previously corrected defects.

Regression scope should be based on the impact and risk of the change.

## 8. Testing Types

The following testing types should be applied where relevant.

### 8.1 Functional Testing

Verifies that application functionality behaves according to approved requirements.

### 8.2 Non-Functional Testing

Evaluates quality characteristics beyond functional correctness, including:

- Performance and responsiveness.
- Reliability and fault tolerance.
- Availability.
- Scalability.
- Usability and accessibility.
- Compatibility and portability.
- Maintainability, where measurable.
- Security.

ISO/IEC 25010:2023 provides a recognized product-quality model that may be used when defining and evaluating these characteristics.

### 8.3 Security Testing

Evaluates whether the application and its supporting components resist relevant threats and enforce security requirements.

Security testing must align with the applicable security standards, including:

- `04-security/secure-coding.md`
- `04-security/application-security.md`
- `04-security/threat-modeling.md`
- `04-security/vulnerability-management.md`
- `04-security/security-review-checklist.md`

Security testing must be proportionate to the system's classification and exposure.

### 8.4 Performance and Load Testing

Performance testing must be considered where response time, throughput, concurrency, or resource consumption materially affects system quality.

Depending on system requirements, testing may include:

- Load testing.
- Stress testing.
- Spike testing.
- Endurance testing.
- Capacity testing.

Performance expectations must be based on documented requirements or reasonable operational objectives, rather than arbitrary universal thresholds.

### 8.5 Reliability and Recovery Testing

Where system continuity is important, testing should evaluate relevant failure and recovery scenarios.

This may include:

- Service interruption.
- Database connection failures.
- External provider unavailability.
- Data recovery.
- Retry and timeout behavior.
- Backup restoration.
- Failover and recovery procedures.

### 8.6 Usability and Accessibility Testing

User-facing applications should be evaluated for usability and accessibility according to their intended users and context.

Where accessibility requirements apply, WCAG 2.2 should be considered as a recognized reference, with the applicable conformance target established from business, contractual, and legal requirements.

### 8.7 Compatibility Testing

Compatibility testing should be performed where relevant to verify behavior across supported:

- Browsers.
- Operating systems.
- Devices.
- Screen sizes.
- Software versions.
- External integration versions.

## 9. Test Design and Test Data

### 9.1 Test Design

Test cases must be designed to provide meaningful coverage of relevant requirements and risks.

Appropriate techniques may include:

- Equivalence partitioning.
- Boundary value analysis.
- Decision table testing.
- State transition testing.
- Use-case testing.
- Exploratory testing.
- Error guessing.
- Risk-based test selection.
- Statement and branch coverage analysis where appropriate.

The selected techniques must reflect the complexity and behavior of the system.

Test cases should define the expected result clearly enough to support objective evaluation.

### 9.2 Test Data

Test data must be appropriate for the intended verification and must not introduce unnecessary privacy or security exposure.

Requirements include:

- Use synthetic or anonymized data wherever practical.
- Avoid copying production personal or confidential information into non-production environments without appropriate authorization and safeguards.
- Restrict access to sensitive test data.
- Protect test credentials and secrets.
- Ensure test data supports relevant boundary and failure scenarios.
- Remove or securely dispose of temporary sensitive data when no longer required.

Production data must not be used in development or testing merely for convenience.

### 9.3 Test Environment

Testing environments should be sufficiently representative of the target system to support meaningful results.

Environment differences must be understood and documented where they could affect test validity.

Testing must consider:

- Application and dependency versions.
- Database configuration.
- Network and integration conditions.
- Authentication and authorization configuration.
- Deployment and runtime settings.
- Relevant infrastructure constraints.

Production testing that could affect real users or data must be authorized and controlled.

## 10. Defect Management

Defects identified during testing must be recorded, assessed, assigned, and tracked.

A defect record should contain, where applicable:

- Unique identifier.
- Affected application or component.
- Description of the observed behavior.
- Steps to reproduce.
- Expected and actual results.
- Environment and relevant versions.
- Supporting evidence.
- Severity and priority.
- Assigned owner.
- Current status.
- Resolution details.
- Retest results.

Defect severity and remediation priority should be distinguished.

Severity describes the technical or operational impact of the defect. Priority determines the urgency of addressing it based on business needs, risk, and release context.

Defects should follow a controlled lifecycle, such as:

**New → Triaged → Assigned → In Progress → Resolved → Retested → Closed**

Additional states may be used where appropriate, including Reopened, Deferred, Rejected, or Duplicate.

A defect must not be closed simply because a developer reports that a fix has been implemented. Appropriate verification is required.

### 10.1 Defect Prioritization

Defect prioritization must consider:

- Functional impact.
- Security implications.
- Data integrity.
- Number and type of affected users.
- Availability and operational consequences.
- Business criticality.
- Workaround availability.
- Release impact.

Critical security findings and defects presenting unacceptable operational or data-integrity risks must be escalated and must block progression where required by applicable governance standards.

### 10.2 Deferred Defects

A non-blocking defect may be deferred only when:

- Its impact is understood.
- The residual risk is acceptable.
- The decision is authorized.
- The defect remains documented.
- An owner and follow-up plan are assigned.

Deferral must not be used to bypass mandatory security, legal, contractual, or release requirements.

## 11. Test Results and Reporting

Testing results must be recorded in a manner appropriate to the scope and risk of the work.

Evidence may include:

- Test cases and execution records.
- Automated test reports.
- Manual test results.
- Defect records.
- Security assessment reports.
- Performance test results.
- Acceptance records.
- Environment and test-data information.
- Relevant logs, screenshots, and supporting artifacts.

Reports should communicate:

- What was tested.
- What was not tested.
- The test environment and relevant configuration.
- Results and coverage limitations.
- Identified defects.
- Outstanding risks.
- Any deviations from the approved test approach.
- The reviewer's conclusion or recommendation.

Testing metrics may include pass rates, defect trends, test coverage, escaped defects, and remediation progress.

Metrics must be interpreted carefully. A high pass rate or large number of test cases does not automatically demonstrate software quality.

## 12. Testing Responsibilities

### 12.1 Chief Technology Officer

The CTO oversees the testing policy and ensures that testing requirements are appropriate to system risk.

Responsibilities include:

- Establishing testing expectations.
- Ensuring testing practices align with engineering governance.
- Reviewing material quality risks.
- Ensuring Tier 3 systems receive appropriate verification.
- Resolving escalated testing and quality issues.
- Ensuring quality requirements are considered in release authorization.

### 12.2 Technical Lead

The Technical Lead is responsible for coordinating technical verification within the assigned project or system.

Responsibilities include:

- Establishing appropriate testing scope.
- Ensuring requirements are testable.
- Assigning testing responsibilities.
- Reviewing test results and defects.
- Ensuring material issues are addressed.
- Confirming that testing evidence is available before release.

### 12.3 Developers

Developers are responsible for testing the software they implement.

They must:

- Write and maintain appropriate unit and component tests.
- Verify their changes before submission for review.
- Participate in integration and regression testing.
- Correct identified defects.
- Maintain relevant test documentation.
- Avoid treating successful compilation or deployment as proof of correctness.

### 12.4 QA or Testing Personnel

Where QA or dedicated testing personnel are assigned, they should:

- Review testability and acceptance criteria.
- Develop appropriate test cases.
- Execute planned tests.
- Record and report defects.
- Verify corrections.
- Assess test coverage and outstanding risks.
- Provide objective testing conclusions.

A dedicated QA department is not required for this policy to operate.

### 12.5 Product or Business Owner

The Product or Business Owner is responsible for validating whether the delivered functionality satisfies agreed business requirements and acceptance criteria.

Business acceptance does not authorize the release of software that fails mandatory technical, security, or operational requirements.

### 12.6 External Contributors

External contributors must provide testing evidence appropriate to the contracted scope and system risk.

Durable Impact retains responsibility for technical acceptance and release authorization within its governance authority.

## 13. Testing Independence

Testing independence must be proportionate to risk.

For Tier 1 systems, developers and Technical Leads may perform most verification activities, provided the results are sufficiently reviewed.

For Tier 2 systems, important functionality and material security controls should receive additional review or verification beyond the original implementation activity where appropriate.

For Tier 3 systems, critical functionality and security-sensitive components must receive appropriate independent verification.

Independence may be achieved through:

- A separate reviewer.
- A QA or testing specialist.
- An independent security reviewer.
- A qualified external assessor.
- Another competent person not solely responsible for the implementation under review.

The organization must avoid unnecessary organizational complexity while ensuring that high-risk decisions receive meaningful scrutiny.

## 14. Testing and Release Readiness

Testing results form part of release readiness.

Before a release is considered ready:

- Applicable testing activities must be completed.
- Mandatory requirements must be verified.
- Critical and blocking defects must be resolved.
- Material security findings must be addressed or handled through authorized risk processes.
- Relevant regression testing must be completed.
- Acceptance criteria must be satisfied.
- Testing evidence must be retained.
- Outstanding limitations and residual risks must be documented.

The Definition of Done and Release Management standards establish the corresponding completion and release requirements.

Testing completion does not automatically grant production authorization.

Production authorization must follow the release authority model established in `02-development-lifecycle/release-management.md`.

## 15. Testing by System Classification

Testing depth must reflect the classification established under `01-governance/project-classification.md`.

| Classification         | Minimum testing expectations                                                                                                                                                                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tier 1 — Standard**  | Relevant unit, functional, and integration testing; appropriate code review; basic regression verification; documented results for material changes.                                                                                              |
| **Tier 2 — Sensitive** | Structured testing covering relevant functional, integration, security, and non-functional requirements; documented test results; appropriate additional review and regression coverage.                                                          |
| **Tier 3 — Critical**  | Comprehensive risk-based test strategy; broad functional and non-functional verification; security testing; appropriate independent testing; recovery and resilience verification where relevant; documented evidence and explicit CTO oversight. |

These requirements are minimum expectations. Additional testing must be performed where risks, contractual obligations, or system requirements justify it.

## 16. Legacy Systems and Existing Software

Existing systems must be assessed against this policy when they undergo material changes, are brought under engineering governance, or present significant quality concerns.

Where comprehensive testing is not immediately feasible, the Technical Lead must establish a practical improvement plan that prioritizes:

- Critical business workflows.
- Authentication and authorization.
- Data integrity.
- Financial or transactional operations.
- External integrations.
- Security-sensitive functionality.
- Previously recurring defects.
- High-impact failure scenarios.

Legacy systems must not be assumed to meet current testing expectations without evidence.

However, this policy does not mandate immediate comprehensive test coverage or automatic system replacement. Improvement must be planned according to business risk and technical feasibility.

## 17. Continuous Quality Improvement

Testing outcomes must inform ongoing engineering improvements.

Teams should periodically review:

- Recurring defect patterns.
- Production incidents and escaped defects.
- Test coverage gaps.
- Test reliability and maintenance costs.
- Repeated integration failures.
- Quality trends across releases.
- Effectiveness of existing testing practices.
- Opportunities for appropriate automation.

Root causes should be addressed where recurring defects indicate weaknesses in requirements, architecture, implementation, or development practices.

The objective is not merely to increase the number of tests but to improve the reliability, maintainability, security, and overall quality of delivered software.

## 18. Compliance and Non-Compliance

All software projects within scope must comply with the applicable requirements of this policy.

Failure to perform required testing, retain material evidence, or address unacceptable defects may constitute an engineering governance violation.

Corrective actions may include:

- Additional testing.
- Independent review.
- Defect remediation.
- Revision of requirements or implementation.
- Additional security or operational verification.
- Restriction or postponement of release.
- Formal risk escalation.

The CTO may require additional testing where the system's risk or quality condition warrants it.

## 19. Related Documents

This policy must be read alongside:

- `01-governance/engineering-policy.md`
- `01-governance/engineering-governance.md`
- `01-governance/roles-and-responsibilities.md`
- `01-governance/project-classification.md`
- `01-governance/exception-management.md`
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
- `04-security/threat-modeling.md`
- `04-security/vulnerability-management.md`
- `04-security/security-review-checklist.md`
- `05-quality-assurance/code-review.md`
- `05-quality-assurance/quality-gates.md`
- `05-quality-assurance/test-automation.md`
- `06-devops/cicd-standards.md`
- `07-production-operations/production-readiness.md`
- `07-production-operations/incident-management.md`

## 20. Document Control and Approval

This document is maintained in the Durable Impact Engineering repository. Changes must be reviewed and approved by the appropriate authority before becoming effective.

### Revision History

| Version | Date    | Description                     | Status             |
| ------- | ------- | ------------------------------- | ------------------ |
| 1.0     | Pending | Initial software testing policy | Draft for Approval |

### Approval

| Role                                       | Name    | Approval Date | Status  |
| ------------------------------------------ | ------- | ------------- | ------- |
| Chief Technology Officer                   | Pending | Pending       | Pending |
| Authorized Company Management, if required | Pending | Pending       | Pending |
