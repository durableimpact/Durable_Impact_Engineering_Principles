# Test Automation

| Document Attribute      | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Document ID**         | DI-QA-AUTO-001                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Title**               | Test Automation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Document Owner**      | Chief Technology Officer (CTO)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Approving Authority** | Chief Technology Officer (CTO)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Version**             | 1.0                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Status**              | Draft for Approval                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Classification**      | Internal                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **Effective Date**      | Upon formal approval                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Review Cycle**        | At least annually, and following material changes to the engineering or testing framework                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **Parent Policy**       | `01-governance/engineering-policy.md`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Related Documents**   | `01-governance/engineering-governance.md`, `01-governance/project-classification.md`, `02-development-lifecycle/definition-of-done.md`, `02-development-lifecycle/release-management.md`, `03-architecture/application-structure.md`, `03-architecture/api-standards.md`, `03-architecture/database-standards.md`, `04-security/secure-coding.md`, `04-security/application-security.md`, `04-security/vulnerability-management.md`, `05-quality-assurance/testing-policy.md`, `05-quality-assurance/code-review.md`, `05-quality-assurance/quality-gates.md`, `06-devops/cicd-standards.md` |

---

## 1. Purpose

This document establishes the standards for planning, designing, implementing, executing, maintaining, and governing automated software tests within Durable Impact.

Test automation uses software tools and scripts to execute defined test procedures, compare actual results against expected outcomes, and produce repeatable evidence about software behavior.

Its objectives are to:

- Improve the speed and consistency of software verification.
- Detect regressions and defects earlier in the development lifecycle.
- Support frequent and reliable software delivery.
- Reduce repetitive manual testing where automation provides meaningful value.
- Strengthen verification of critical business logic, integrations, security controls, and data integrity.
- Provide reliable test evidence for engineering quality gates.
- Improve confidence in changes to existing systems.
- Maintain an appropriate balance between automated testing and human-led verification.

Automation is a means of improving verification, not an independent measure of software quality. A large automated test suite does not guarantee that a system is correct, secure, usable, or fit for purpose.

## 2. Scope

This standard applies to automated testing activities involving:

- Web, mobile, desktop, and backend applications.
- APIs, integrations, and distributed components.
- Database operations, migrations, and data-processing workflows.
- Infrastructure and configuration changes where automated verification is appropriate.
- Build, deployment, and release pipelines.
- Internally developed and externally supplied software under Durable Impact's engineering responsibility.

It applies to new systems, enhancements, maintenance changes, and legacy applications as they are progressively brought under the engineering governance framework.

The depth and type of automation required must be proportionate to the system's classification, business impact, technical complexity, and risk.

This standard does not require every project to implement a comprehensive automation framework. The appropriate level of automation must be justified by the value, risk reduction, repeatability, and maintenance cost it provides.

## 3. Relationship with Testing and Engineering Governance

### 3.1 Testing policy

`05-quality-assurance/testing-policy.md` defines the overall testing framework, including test objectives, levels, types, planning, test data, defect management, and evidence.

This document establishes the additional requirements specific to automated testing.

### 3.2 Quality gates

`05-quality-assurance/quality-gates.md` defines the lifecycle decision points at which verification evidence is assessed.

Automated test results may provide evidence for:

- G3 — Development Readiness, through test environment and automation preparation.
- G4 — Quality Verification, through functional, integration, regression, and other relevant test execution.
- G5 — Security Verification, through applicable automated security checks.
- G6 — Release Readiness, through release-specific verification and build evidence.
- G8 — Operational Acceptance, through deployment verification and automated operational checks where appropriate.

Passing automated tests does not independently establish that a quality gate has passed. The applicable gate criteria, including required human reviews and risk assessments, must still be satisfied.

### 3.3 CI/CD integration

`06-devops/cicd-standards.md` governs the implementation and operation of continuous integration and delivery pipelines.

This document defines what automated tests should accomplish and how they should be governed. Pipeline implementation details, deployment workflows, and environment-specific controls belong in the relevant DevOps standards.

## 4. Automation Principles

All test automation activities shall follow these principles:

1. **Purpose-driven automation:** Automate tests where repeatability, frequency, risk reduction, or execution efficiency justifies the investment.
2. **Risk-based prioritization:** Prioritize automation for critical business functions, high-impact workflows, security controls, data integrity, and frequently changed functionality.
3. **Appropriate test levels:** Prefer testing at the lowest level that can reliably verify the intended behavior, while retaining necessary higher-level integration and end-to-end tests.
4. **Deterministic execution:** Automated tests should produce consistent results under equivalent controlled conditions.
5. **Isolation:** Tests should minimize unintended dependencies on external systems, shared state, execution order, or uncontrolled test data.
6. **Maintainability:** Test code must be understandable, reviewable, reusable where appropriate, and maintained alongside the application.
7. **Traceability:** Automated tests should be traceable to relevant requirements, risks, defects, or acceptance criteria.
8. **Fast feedback:** Frequently executed tests should provide useful results quickly enough to support the development workflow.
9. **Security:** Test automation, test environments, credentials, and test data must be protected.
10. **Complementarity:** Automated testing must complement, not eliminate, exploratory, usability, accessibility, and other forms of human-led testing.
11. **Proportionality:** The automation architecture and maintenance effort must remain appropriate to the system's scale and criticality.

## 5. Automation Strategy and Planning

### 5.1 Automation assessment

Each project must determine an appropriate test automation approach during test planning or development readiness.

The assessment should consider:

- System classification and business criticality.
- Frequency of code changes and releases.
- Complexity and stability of the functionality being tested.
- Likelihood and impact of regression defects.
- Repeatability of the test procedure.
- Availability and reliability of test environments.
- Test data requirements.
- Integration dependencies.
- Cost of developing and maintaining automated tests.
- Availability of suitable tools and technical skills.

The assessment may be documented within the project test strategy or equivalent engineering records. A separate automation strategy document is not required for every project.

### 5.2 Automation priorities

Automation should generally prioritize:

- Critical business workflows.
- Financial calculations and transaction processing.
- Authentication, authorization, and access-control behavior.
- Data validation, integrity, and persistence.
- Frequently used APIs and integrations.
- High-risk or frequently modified functionality.
- Previously reported defects that are likely to recur.
- Repeatable regression scenarios.
- Database migration and deployment verification where appropriate.

Low-value automation, unstable user-interface behavior, and tests that require disproportionate maintenance should be evaluated carefully before implementation.

### 5.3 Automation feasibility

Not every test case is suitable for automation.

Automation may be inappropriate or uneconomical where:

- The behavior changes frequently and lacks stable acceptance criteria.
- Human judgment is essential to evaluate the result.
- The scenario occurs rarely and has low impact.
- Test setup or external dependencies make execution unreliable.
- The cost of creating and maintaining the test exceeds its expected benefit.

Where automation is not justified, the project must use an appropriate alternative verification method based on risk.

## 6. Automated Test Levels and Types

Automation may be implemented across multiple test levels. The selected levels must reflect the application's architecture, risk, and testing objectives.

### 6.1 Unit and component tests

Unit and component tests verify isolated functions, methods, classes, modules, or components.

They should generally:

- Verify individual business rules and logic.
- Cover relevant normal, boundary, and invalid input conditions.
- Validate error handling and expected failure behavior.
- Avoid unnecessary dependence on external infrastructure.
- Use controlled substitutes or test doubles where appropriate.
- Execute frequently during development.

These tests are particularly valuable for business logic, calculations, validation, transformations, and other behavior that can be tested independently.

### 6.2 Integration tests

Integration tests verify interactions between components, services, databases, APIs, message brokers, and other dependencies.

They should assess relevant concerns such as:

- Data exchange and contract compatibility.
- Authentication and authorization across boundaries.
- Transaction and persistence behavior.
- Error handling and failure propagation.
- Retry and timeout behavior where applicable.
- Data consistency and idempotency.
- Dependency availability and integration assumptions.

Integration tests should use realistic dependencies where the integration behavior itself is under verification. Mocks and test doubles must not be used in ways that conceal defects in the actual integration.

### 6.3 API and contract tests

Automated API tests should verify applicable interface requirements, including:

- HTTP methods, routes, and status codes.
- Request and response structures.
- Input validation and error behavior.
- Authentication and authorization.
- Object-level access restrictions.
- Pagination, filtering, and other documented query behavior.
- Compatibility with consumers and documented API contracts.
- Idempotency and duplicate request handling where required.
- Rate limiting and other abuse protections where applicable.

Contract testing should be considered where independently developed components or services rely on agreed interface behavior.

### 6.4 End-to-end tests

End-to-end tests verify complete user or business workflows across multiple application components.

They should focus on important scenarios that cannot be adequately verified through lower-level tests alone.

Examples include:

- User registration and account activation.
- Authentication and protected operations.
- Order or payment workflows.
- Submission and approval processes.
- Critical data creation and retrieval.
- Important user journeys involving multiple integrations.

End-to-end tests should be selective. Excessive reliance on them can create slow, brittle test suites that are difficult to diagnose and maintain.

### 6.5 Regression tests

Regression tests verify that existing functionality remains correct following changes.

Regression automation should prioritize:

- Critical workflows.
- Previously defective functionality.
- Shared components and common services.
- Areas affected by recent changes.
- High-risk integration and data-processing paths.

The regression suite should evolve with the application. Obsolete, redundant, or unreliable tests must be reviewed rather than retained indefinitely.

### 6.6 Security tests

Where appropriate, automated security checks should be integrated into development and delivery workflows.

Examples include:

- Static application security testing.
- Software composition and dependency vulnerability analysis.
- Secret detection.
- Dynamic application security testing.
- Infrastructure and configuration scanning.
- Container and image vulnerability scanning.
- Automated checks for security-relevant API behavior.

Automated security testing must be aligned with `04-security/` standards.

Automated scanners do not replace threat modeling, security architecture review, manual security assessment, penetration testing where required, or vulnerability triage.

### 6.7 Performance and reliability tests

Automation may be used to assess:

- Response times and throughput.
- Resource utilization.
- Concurrent user behavior.
- Load and stress behavior.
- Capacity limitations.
- Recovery and failure handling.
- Performance regression.
- Resilience of important integrations.

Performance expectations must be derived from documented requirements, expected workloads, service commitments, or risk assessments.

This standard does not establish universal response-time, throughput, or concurrency thresholds. Each project must define relevant acceptance criteria where performance is material.

### 6.8 Database and data-related tests

Automated database testing should be considered for systems where data integrity or persistence is important.

Relevant checks may include:

- Schema and migration validation.
- Referential integrity.
- Constraints and validation rules.
- Transaction behavior.
- Data transformation and calculation correctness.
- Duplicate processing and idempotency.
- Backup and restoration verification where appropriate.
- Compatibility between application versions and database schemas.

Tests that modify data must operate on controlled test environments and must not unintentionally affect production data.

## 7. Test Automation Design and Implementation

### 7.1 Test design

Automated tests must be derived from defined requirements, acceptance criteria, business rules, identified risks, or known defects.

Test design should consider relevant techniques, including:

- Equivalence partitioning.
- Boundary value analysis.
- Decision table testing.
- State transition testing.
- Branch and condition coverage where appropriate.
- Error guessing and experience-based testing.
- Property-based or randomized testing where useful.

The selected technique must fit the behavior being tested. Not every test requires a formal test-design artifact.

### 7.2 Test code quality

Test code is software and must be subject to appropriate engineering standards.

It must:

- Follow the project's coding and naming conventions.
- Be readable and understandable.
- Avoid unnecessary duplication and excessive abstraction.
- Use clear assertions and meaningful failure messages.
- Keep setup and teardown behavior controlled.
- Avoid hidden dependencies between tests.
- Avoid unnecessary reliance on execution order.
- Be reviewed and maintained through the normal source-control workflow.

Test code should not become a separate, poorly maintained codebase.

### 7.3 Test organization

Automated tests should be organized according to the project's architecture, technology, and existing development conventions.

The organization should make it reasonably easy to identify:

- Test level and purpose.
- Related application component.
- Test data and setup requirements.
- Execution instructions.
- Dependencies and environment requirements.
- Results and failure details.

A project must not adopt an unnecessarily complex test directory structure or framework solely to conform to a preferred pattern.

### 7.4 Assertions and expected results

Tests must verify meaningful outcomes rather than merely confirm that code executes.

Assertions should evaluate the relevant behavior, including:

- Returned values and response structures.
- State changes and persistence outcomes.
- Authorization decisions.
- Error conditions.
- Side effects and integration behavior.
- Relevant business invariants.

A test that executes without an error but does not verify the intended result provides limited assurance.

### 7.5 Test independence and isolation

Tests should be designed to run reliably and independently wherever practical.

They should avoid:

- Depending on another test to create required state.
- Sharing mutable data without appropriate controls.
- Relying on uncontrolled external services.
- Using production credentials or production data without explicit authorization.
- Leaving test records or resources that affect later executions.
- Assuming a particular execution order.

Where tests require shared infrastructure, appropriate isolation, cleanup, and concurrency controls must be implemented.

## 8. Test Data and Environments

### 8.1 Test data management

Test data must be suitable for the intended test and handled according to the applicable data-protection and security requirements.

Requirements include:

- Use synthetic or appropriately anonymized data where practical.
- Do not copy production personal or confidential data into test environments without authorization and appropriate safeguards.
- Restrict access to sensitive test data.
- Avoid embedding real credentials, secrets, or personal information in test scripts and repositories.
- Ensure test data can be created, reset, and cleaned up reliably.
- Prevent tests from unintentionally modifying shared or production records.

The handling of test data must comply with `04-security/data-protection.md` and applicable legal or contractual obligations.

### 8.2 Environment management

Automated tests must execute in environments appropriate to their purpose.

Projects should define:

- Required environment configuration.
- External service dependencies.
- Test database or storage arrangements.
- Environment-specific credentials and secrets.
- Required services and infrastructure.
- Data initialization and cleanup procedures.
- Differences between test and production environments that may affect results.

Test environments should be sufficiently representative for the behavior under evaluation. Material differences must be understood and considered when interpreting results.

### 8.3 External dependencies

Where tests rely on external APIs, services, or infrastructure:

- Dependencies must be identified.
- Appropriate test endpoints or controlled substitutes should be used where available.
- Test behavior must account for timeouts, failures, and rate limits where relevant.
- External test activity must not violate provider terms or contractual restrictions.
- Uncontrolled third-party outages must not be misrepresented as application defects.

Where a mock or simulated dependency is used, its limitations must be understood. It does not prove that the real integration works.

## 9. Test Execution and CI/CD Integration

### 9.1 Execution strategy

Automated tests should be executed at appropriate points in the development and release lifecycle.

A typical execution approach may include:

| Lifecycle point                          | Appropriate automated checks                                           |
| ---------------------------------------- | ---------------------------------------------------------------------- |
| Local development                        | Relevant unit and component tests, linting, and fast checks            |
| Pull request or code review              | Required build, unit, integration, and applicable security checks      |
| Integration branch or shared environment | Broader integration and regression tests                               |
| Pre-release                              | Relevant end-to-end, security, compatibility, and non-functional tests |
| Deployment                               | Smoke tests, health checks, and deployment verification                |
| Post-deployment                          | Production-safe verification and monitoring checks                     |

This is a recommended structure, not a mandatory pipeline design for every project. Actual execution must reflect the system architecture, delivery model, risk, and available infrastructure.

### 9.2 Required checks

Where automated checks are designated as mandatory for a project or protected delivery workflow:

- They must execute under controlled conditions.
- Their results must be visible to authorized reviewers.
- Failed mandatory checks must prevent the associated workflow from being treated as successful.
- The test results must be attributable to the relevant source revision or release artifact.
- Changes to mandatory checks and their configurations must be controlled and reviewed.

A failed automated check must not be bypassed merely to complete a merge or release.

Any permitted exception or emergency override must follow the relevant governance and release-management requirements.

### 9.3 Test result reporting

Test execution should produce sufficient information to understand:

- What was tested.
- Which test suite and version were executed.
- Which application revision or artifact was tested.
- The environment and relevant configuration.
- Execution status and results.
- Failed tests and diagnostic information.
- Known limitations or skipped tests.
- Relevant timestamps and execution references.

Sensitive information, including credentials, personal data, tokens, and confidential payloads, must not be exposed in test reports or logs.

### 9.4 Test failure handling

A failed test must be investigated before its result is dismissed or bypassed.

Possible causes include:

- Application defects.
- Incorrect test expectations.
- Test data problems.
- Environment failures.
- External dependency failures.
- Automation defects.
- Timing or concurrency issues.

The responsible team must identify the cause and determine whether the test, application, environment, or infrastructure requires correction.

A test must not be changed simply to make a failing build pass without understanding the underlying reason.

## 10. Flaky and Unreliable Tests

A flaky test produces inconsistent results under conditions that should be equivalent, without a corresponding application change that explains the variation.

Flaky tests reduce confidence in automation and may conceal real defects.

The following requirements apply:

- Flaky tests must be identified and investigated.
- The cause should be addressed rather than relying indefinitely on retries.
- Tests affected by external instability must have their dependencies assessed.
- Temporarily quarantined tests must be visible, tracked, and assigned an owner.
- Quarantine must not silently remove required coverage or weaken a mandatory quality gate.
- Repeated failures must be reviewed for underlying application, environment, or test-design weaknesses.
- Test suites must be periodically reviewed for obsolete, redundant, or unreliable cases.

Retries may be used to diagnose transient failures or handle explicitly understood conditions. They must not be used to conceal persistent instability or convert unreliable tests into apparent success.

## 11. Test Automation Frameworks and Tools

### 11.1 Tool selection

Tools and frameworks must be selected according to project needs rather than vendor preference or trend.

Selection criteria should include:

- Compatibility with the application's technology stack.
- Ability to support the required test types.
- Reliability and maintainability.
- Integration with source control and CI/CD.
- Security and data-handling implications.
- Licensing and total cost of ownership.
- Community or vendor support.
- Skills available within the team.
- Portability and risk of vendor lock-in where relevant.

No particular test automation framework or commercial tool is mandated by this standard.

### 11.2 Framework complexity

Automation frameworks should remain proportionate to project size and testing requirements.

Teams should avoid:

- Unnecessary framework layers.
- Excessive wrappers around simple test operations.
- Duplicated test utilities.
- Overly generic abstractions that obscure test intent.
- Complex custom infrastructure where existing tools are sufficient.
- Multiple overlapping frameworks without a clear justification.

A simple, maintainable test suite is preferable to a sophisticated framework that the team cannot reliably operate.

### 11.3 Tool and framework maintenance

Selected tools and frameworks must be maintained to an appropriate standard.

This includes:

- Reviewing dependency updates.
- Addressing known security vulnerabilities.
- Removing unsupported or obsolete components.
- Maintaining compatibility with the application and delivery pipeline.
- Reviewing licenses and usage conditions.
- Documenting material configuration and operational requirements.

Tool dependencies must follow `09-maintenance/dependency-management.md` once that standard is adopted.

## 12. Security of Test Automation

Test automation can introduce security risks through scripts, dependencies, credentials, execution permissions, test data, and CI/CD infrastructure.

The following controls apply:

- Test scripts and frameworks must be subject to appropriate source control and code review.
- Credentials must be obtained through approved secret-management mechanisms.
- Secrets must not be hardcoded in test scripts, configuration files, logs, or test reports.
- Test execution permissions must follow least-privilege principles.
- Test environments must not have unnecessary access to production systems or sensitive data.
- Third-party testing tools and services must be assessed for relevant data-handling and security risks.
- Automated security tools must be configured and maintained appropriately.
- Security test activities must be authorized and scoped.
- Test results and artifacts must be protected according to their sensitivity.

Automation that performs destructive operations, security testing, load testing, or production interaction must have appropriate safeguards and authorization.

Detailed requirements are defined in `04-security/` and `06-devops/`.

## 13. Test Coverage and Automation Effectiveness

### 13.1 Coverage considerations

Test coverage may be measured using appropriate indicators, including:

- Requirements or acceptance-criteria coverage.
- Statement and branch coverage.
- Function or method coverage.
- API endpoint coverage.
- Business workflow coverage.
- Security control coverage.
- Risk-based scenario coverage.

Coverage metrics provide partial information about what has been exercised. They do not prove that the tests are correct, that expected behavior has been asserted, or that all relevant risks have been addressed.

No universal test coverage percentage is mandated by this standard.

Where coverage thresholds are adopted for a project or component, they must be justified by risk, architecture, and testing objectives. They must not encourage superficial tests that increase numerical coverage without meaningful verification.

### 13.2 Effectiveness indicators

The effectiveness of test automation may be evaluated through indicators such as:

- Defects detected before release.
- Defects discovered after release.
- Regression failures detected by automated tests.
- Test execution time and feedback speed.
- Flaky-test frequency and resolution.
- Test maintenance effort.
- Critical requirements with automated verification.
- Reliability of CI/CD test execution.
- Recurring defects that existing tests failed to detect.

Metrics must be interpreted in context. Teams must not optimize for test counts, coverage percentages, or pass rates at the expense of meaningful verification.

### 13.3 Continuous improvement

Automation suites should evolve with the application.

Teams should periodically:

- Review test relevance and effectiveness.
- Add regression tests for significant recurring defects.
- Remove obsolete or redundant tests.
- Improve slow or unreliable test execution.
- Review gaps in critical workflow coverage.
- Reassess automation priorities as system risks change.
- Simplify test infrastructure where complexity no longer provides value.

## 14. Risk-Based Expectations

All projects should assess the appropriate level of automation based on their classification.

| Area                        | Tier 1 — Standard                                                | Tier 2 — Sensitive                                            | Tier 3 — Critical                                                                          |
| --------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Unit and component tests    | Appropriate for important business logic and reusable components | Expected for material business logic and sensitive operations | Broad coverage of critical business logic and high-risk components                         |
| Integration tests           | Applied to relevant integrations                                 | Expected for material integrations and data flows             | Comprehensive testing of critical interfaces and dependencies                              |
| End-to-end tests            | Selected important workflows                                     | Critical user and business workflows                          | Critical end-to-end business scenarios and failure paths                                   |
| Regression tests            | Relevant regression scenarios                                    | Maintained regression suite for sensitive functionality       | Strong regression coverage of critical functions and dependencies                          |
| Security automation         | Relevant automated security checks                               | Broader security scanning and verification                    | Comprehensive automated security checks supplemented by appropriate independent assessment |
| Performance and reliability | Where justified by requirements                                  | Where material to service expectations                        | Risk-based performance, resilience, and recovery verification                              |
| CI/CD enforcement           | Appropriate mandatory checks                                     | Enforced quality and security checks for relevant changes     | Strongly controlled and traceable verification workflows                                   |

These expectations are minimum planning guidance, not an exhaustive test specification. The required test approach must be established for each system and material change.

Tier classification does not remove the need for manual or independent verification where automation cannot provide sufficient assurance.

## 15. Responsibilities

Responsibilities must follow `01-governance/roles-and-responsibilities.md`.

### 15.1 CTO

The CTO:

- Owns this standard and approves material changes.
- Provides technical direction for test automation governance.
- Ensures that automation requirements remain aligned with project classification and engineering risk.
- Reviews material exceptions and unresolved quality risks within the established authority model.
- May require additional verification where automated testing provides insufficient assurance.

### 15.2 Technical Lead or Project Technical Owner

The Technical Lead:

- Defines or coordinates the project's automation approach.
- Ensures appropriate automation is included in development planning.
- Reviews the suitability and maintainability of test frameworks.
- Ensures required automated checks are integrated into the development workflow.
- Reviews test failures and material coverage gaps.
- Ensures test evidence is available for applicable quality gates.

### 15.3 Developers

Developers:

- Implement and maintain relevant automated tests.
- Ensure changes are accompanied by appropriate verification.
- Investigate and resolve failures attributable to their changes.
- Maintain test code quality and reliability.
- Avoid bypassing mandatory checks.
- Ensure tests do not expose sensitive information or affect unauthorized systems.

### 15.4 QA or Testing Personnel

Where assigned, QA or testing personnel:

- Support test planning and automation strategy.
- Review test design and coverage.
- Assess test reliability and execution results.
- Identify gaps in automated verification.
- Coordinate appropriate manual and exploratory testing.
- Provide independent assessment where required by risk.

A dedicated QA department is not required. Testing responsibilities may be assigned to qualified team members in accordance with the governance framework.

### 15.5 DevOps or Infrastructure Owner

Where assigned, the DevOps or Infrastructure Owner:

- Supports the reliability and security of test execution infrastructure.
- Maintains relevant CI/CD integration.
- Manages environment configuration and access controls.
- Supports artifact and test-result traceability.
- Addresses infrastructure-related failures affecting automation.

## 16. Third-Party and External Contributions

External developers, vendors, and delivery partners must meet the applicable test automation requirements established for the project.

Where automation is included in an external delivery:

- Test scope and expected evidence must be defined in the relevant contractual or technical documentation.
- Test results must be sufficiently traceable to the delivered software version.
- Test scripts and relevant configuration must be provided where contractually required.
- Dependencies and execution requirements must be documented.
- Security and confidentiality requirements must be respected.
- Durable Impact retains responsibility for determining whether the delivered evidence is sufficient for internal acceptance.

External test reports do not automatically establish that a release satisfies Durable Impact's quality gates.

## 17. Existing and Legacy Systems

Legacy systems may have limited or no automated test coverage.

They are not automatically required to undergo a complete automation redesign.

When such systems are materially modified:

- Critical affected functionality should be identified.
- Existing automated tests should be assessed for relevance and reliability.
- Appropriate tests should be introduced for material new or modified behavior.
- Regression tests should be prioritized for high-risk functionality and recurring defects.
- Known gaps must be documented and considered during quality verification.
- Automation improvements should be prioritized according to risk and practical value.

Where legacy architecture makes comprehensive automation impractical, compensating verification methods must be used and documented as appropriate.

## 18. Non-Compliance

Non-compliance includes:

- Bypassing mandatory automated quality checks without authorization.
- Misrepresenting automated test results.
- Disabling required tests or pipeline controls to conceal failures.
- Using unauthorized production data or credentials in test environments.
- Deploying software despite failed mandatory verification requirements.
- Retaining known unreliable tests without tracking or appropriate disposition where they affect required quality evidence.
- Failing to address material security weaknesses in test automation infrastructure.

Non-compliance must be addressed under the applicable engineering governance, quality, security, and exception-management frameworks.

Any permitted deviation from mandatory requirements must be formally approved through `01-governance/exception-management.md`.

## 19. Review and Continuous Improvement

The CTO is responsible for maintaining this standard.

It must be reviewed:

- At least annually.
- Following material changes to the testing or engineering governance framework.
- Following significant incidents attributable to inadequate testing or automation.
- When technology or tooling changes materially affect the automation approach.
- When recurring test reliability or maintenance problems indicate that existing practices are ineffective.

Lessons learned from production defects, security findings, test failures, and delivery experience should inform improvements to automation strategy and implementation.

## 20. References

The following publications inform this standard. Their inclusion does not imply formal adoption, certification, or compliance with every provision.

### International standards

- **ISO/IEC/IEEE 29119-1:2022 — Software testing — Part 1: Concepts and definitions.** Establishes foundational software testing concepts and terminology.
- **ISO/IEC/IEEE 29119-2:2021 — Software testing — Part 2: Test processes.** Defines generic test processes that can be adapted to different software lifecycle models.
- **ISO/IEC/IEEE 29119-4:2021 — Software testing — Part 4: Test techniques.** Defines test design techniques that can be used to derive test cases and generate verification evidence.
- **ISO/IEC 25010:2023 — Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model.** Provides a product-quality model useful for identifying relevant quality characteristics and test objectives.

### Security and engineering guidance

- **NIST SP 800-218, Version 1.1 — Secure Software Development Framework (SSDF).** Provides secure software development practices that can be integrated into the software lifecycle, including practices relevant to verification and release confidence.
- **ISTQB Certified Tester Foundation Level Syllabus v4.0.1.** Provides recognized testing concepts, techniques, and guidance on adapting testing and automation to software development lifecycle models.
- **ISTQB Certified Tester Advanced Level Test Automation Engineering (CTAL-TAE) v2.0.** Provides specialized guidance on designing, implementing, and maintaining test automation solutions.

Applicable editions and adoption status of external standards must be maintained in `01-governance/standards-register.md`.

---

## 21. Approval

This document is a draft and does not become an authoritative mandatory standard until formally approved.

| Approval Role            | Name            | Decision | Date    |
| ------------------------ | --------------- | -------- | ------- |
| Chief Technology Officer | To be completed | Pending  | Pending |

**Document status:** Draft for Approval
