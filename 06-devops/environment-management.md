# Environment Management Standard

| Document Attribute      | Value                                                                                                                                                                                                                                                                           |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Document ID**         | DI-DEV-ENV-001                                                                                                                                                                                                                                                                  |
| **Title**               | Environment Management Standard                                                                                                                                                                                                                                                 |
| **Owner**               | Chief Technology Officer (CTO)                                                                                                                                                                                                                                                  |
| **Approving Authority** | CTO                                                                                                                                                                                                                                                                             |
| **Version**             | 1.0                                                                                                                                                                                                                                                                             |
| **Status**              | Draft for Approval                                                                                                                                                                                                                                                              |
| **Classification**      | Internal                                                                                                                                                                                                                                                                        |
| **Effective Date**      | Upon approval                                                                                                                                                                                                                                                                   |
| **Review Cycle**        | At least annually, and following material changes                                                                                                                                                                                                                               |
| **Parent Policy**       | `01-governance/engineering-policy.md`                                                                                                                                                                                                                                           |
| **Related Documents**   | `04-security/identity-and-access-management.md`; `04-security/data-protection.md`; `04-security/infrastructure-security.md`; `06-devops/cicd-standards.md`; `06-devops/deployment-policy.md`; `06-devops/infrastructure-standards.md`; `07-production-operations/monitoring.md` |

---

## 1. Purpose

This standard establishes how software development, testing, staging, and production environments are designed, provisioned, configured, secured, accessed, maintained, and decommissioned across Durable Impact projects.

Its objectives are to:

- Maintain appropriate separation between development, testing, staging, and production activities.
- Reduce configuration errors and prevent unintended changes to production systems.
- Protect application data, credentials, infrastructure, and deployment processes.
- Promote repeatable and automated environment provisioning.
- Ensure that applications behave consistently across deployment environments.
- Establish reusable environment-management foundations that can be incorporated into new and existing applications.
- Support reliable delivery without introducing unnecessary infrastructure complexity or operational overhead.

This standard defines the required practices. The reusable modules, templates, workflows, and reference configurations described in this document are capabilities to be developed, maintained, and adopted; their inclusion does not imply that every component is already implemented.

## 2. Scope

This standard applies to:

- All software applications and services developed, operated, or maintained by Durable Impact.
- Development, testing, staging, production, and temporary environments.
- Cloud-hosted, on-premises, hybrid, containerized, and managed-platform deployments.
- Databases, storage services, messaging systems, APIs, background workers, and supporting infrastructure.
- CI/CD systems and deployment environments.
- Internal developers, technical leads, infrastructure operators, contractors, and external development partners with relevant responsibilities.

The requirements apply proportionately according to the system's classification, sensitivity, exposure, operational importance, and risk.

Third-party platforms must be assessed according to Durable Impact's actual control, available configuration options, contractual rights, and shared-responsibility arrangements.

## 3. Governing Principles

Environment management shall follow these principles:

1. **Separation of concerns:** Development activities and production operations must be appropriately separated.
2. **Security by design:** Environment boundaries, identities, credentials, networks, and data handling must be designed to reduce unauthorized access and unintended exposure.
3. **Configuration outside application code:** Values that vary between deployments must be managed separately from application logic.
4. **Repeatability:** Environments should be provisioned and configured through documented, version-controlled, and preferably automated processes.
5. **Controlled promotion:** The same verified application artifact should progress through deployment environments wherever technically feasible.
6. **Least privilege:** Users, services, and automation must receive only the permissions necessary for their responsibilities.
7. **Data protection:** Non-production environments must not become uncontrolled copies of production data.
8. **Observable operation:** Environment health, configuration changes, access, and relevant failures must be observable.
9. **Lifecycle accountability:** Every managed environment must have an identifiable owner and a defined operational purpose.
10. **Proportionality:** Environment architecture and controls must reflect actual risk and business requirements rather than impose unnecessary infrastructure complexity.

## 4. Environment Types and Strategy

### 4.1 Standard Environment Types

Projects should use the following environment types where relevant:

| Environment              | Purpose                                                                       | Typical Characteristics                                                                                      |
| ------------------------ | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Development              | Active implementation and local development                                   | Frequently changed; may use local services, development data, and isolated resources                         |
| Testing / QA             | Functional, integration, regression, and other verification activities        | Controlled test configuration and datasets; supports repeatable testing                                      |
| Staging / Pre-production | Verification of release candidates under production-representative conditions | Restricted changes; production-like configuration and architecture where practical                           |
| Production               | Delivery of services to actual users and business operations                  | Highest operational control, restricted access, monitoring, backup, and recovery requirements                |
| Preview / Ephemeral      | Temporary validation of a branch, pull request, feature, or isolated change   | Automatically provisioned where practical, access-restricted, and subject to automatic or controlled cleanup |

Not every project requires every environment type. The Technical Lead shall determine the appropriate arrangement based on complexity, risk, release frequency, and operational needs.

For a small application, development, testing, and staging may be implemented through lightweight configurations or shared infrastructure, provided that security boundaries, data separation, and production safeguards remain effective.

### 4.2 Environment Separation

Environments must be separated sufficiently to prevent unintended access, data exposure, or operational interference.

Separation may be implemented through:

- Separate cloud accounts, subscriptions, projects, or resource groups.
- Separate infrastructure instances or deployment targets.
- Network segmentation and access-control rules.
- Separate databases, schemas, storage locations, or service instances.
- Environment-specific service identities and credentials.
- Independent configuration and secret-management boundaries.
- Separate CI/CD deployment permissions and approval controls.

Logical separation may be sufficient for lower-risk systems where the implementation provides effective isolation. Higher-risk systems may require stronger physical or administrative separation.

Production must not share unrestricted administrative access, credentials, or mutable resources with development and testing environments.

Where shared infrastructure is unavoidable, the Technical Lead must document the arrangement, identify the resulting risks, and implement appropriate compensating controls.

### 4.3 Environment Inventory

Each managed application must maintain an environment inventory appropriate to its classification.

At minimum, the inventory should identify:

- Application or system name.
- Environment name and purpose.
- Environment owner or responsible Technical Lead.
- Hosting platform and relevant resource identifiers.
- Application version or deployment reference.
- Associated databases, storage, and external services.
- Configuration and secret-management locations, without recording secret values.
- Access and deployment mechanisms.
- Network exposure and relevant security boundaries.
- Monitoring and backup arrangements, where applicable.
- Creation, review, and decommissioning status.

The inventory may be maintained in project documentation, infrastructure-as-code repositories, a configuration-management system, or another controlled register.

Unmanaged environments and abandoned deployment resources should be identified and addressed.

## 5. Configuration Management

### 5.1 Separation of Configuration and Code

Application configuration that varies between environments must be separated from application source code.

Examples include:

- Database connection endpoints.
- External API endpoints.
- Service URLs and canonical hostnames.
- Storage locations and bucket identifiers.
- Feature flags and environment-specific behavior.
- Email, messaging, and notification provider settings.
- Logging levels and operational parameters.
- Integration identifiers and non-secret service settings.

Configuration should be provided through an appropriate external configuration mechanism, such as environment variables, platform configuration services, or controlled configuration files.

Environment variables are a useful portable convention, but they are not a substitute for secure secret storage or access control.

The Twelve-Factor App configuration principle may be used as implementation guidance: deployment-specific configuration should be independently managed rather than embedded in application code. Its recommendations should be adapted to the application's architecture and security requirements.

### 5.2 Configuration Standards

Projects must:

- Define required configuration values and their expected formats.
- Validate mandatory configuration during application startup or deployment.
- Fail safely and clearly when critical configuration is missing or invalid.
- Avoid silently substituting insecure or unintended defaults.
- Document configuration variables and their purpose.
- Maintain a safe example configuration file, such as `.env.example`, containing placeholder values only.
- Ensure configuration changes are controlled and traceable.
- Prevent sensitive configuration from appearing in application logs, error messages, build artifacts, or public endpoints.

Environment-specific configuration must not be used to bypass application security controls.

### 5.3 Configuration Consistency

Configuration must be consistent with the intended behavior of each environment.

Differences between environments should be explicit and documented where they materially affect:

- Security controls.
- Authentication and authorization.
- Network connectivity.
- Data retention or processing.
- External integrations.
- Application behavior.
- Performance and reliability.
- Monitoring and alerting.

Staging should approximate production behavior sufficiently to make release verification meaningful.

Exact infrastructure parity is not universally required. Differences must, however, be understood and must not invalidate the tests or assurance activities being performed.

## 6. Secrets and Credentials

Secrets must be managed according to `04-security/identity-and-access-management.md`, `04-security/infrastructure-security.md`, and applicable CI/CD security requirements.

At minimum:

- Passwords, API keys, private keys, database credentials, access tokens, and signing secrets must not be committed to source control.
- Secrets must not be embedded in application source code, container images, public build artifacts, or client-side bundles.
- Production secrets must be separate from development and testing secrets.
- Environment-specific service identities and credentials must be used wherever supported.
- Credentials must be scoped to the minimum permissions and resources required.
- Secrets must be supplied through approved secret-management or secure platform-injection mechanisms.
- Secret access must be restricted and auditable where supported.
- Exposed or suspected-compromised credentials must be revoked or rotated in accordance with the incident and credential-management procedures.
- CI/CD logs and application logs must not disclose secret values.

A developer's local environment may use a local secrets mechanism, but real production credentials must not be distributed simply for convenience.

Where a platform cannot provide a dedicated secret manager, an appropriately protected alternative must be documented and approved according to risk.

## 7. Identity and Access Control

Access to environments must follow least-privilege and separation-of-duties principles.

### 7.1 General Requirements

- Every person accessing a managed environment must use an identifiable account.
- Shared human administrator accounts should not be used.
- Privileged access must be restricted to authorized personnel.
- Multi-factor authentication must be enabled for privileged and production access where supported.
- Service accounts and automation identities must be distinct from ordinary user identities.
- Access must be removed when no longer required.
- Access must be reviewed periodically, with frequency proportionate to environment sensitivity and risk.
- Production access must be more restrictive than ordinary development access.

### 7.2 Production Access

Production access must be limited to personnel with a legitimate operational responsibility.

Where practical:

- Developers should not have unrestricted direct production database or infrastructure access.
- Routine application deployments should be performed through controlled deployment workflows.
- Administrative access should use dedicated privileged identities.
- Direct production changes should be logged and subject to change control.
- Emergency access should be time-limited, justified, and reviewed afterward.

Access requirements for individual environments must be documented and consistent with the Identity and Access Management Standard.

### 7.3 Automation Access

CI/CD systems and deployment automation must use dedicated identities rather than personal credentials.

Automation permissions must be scoped to the relevant environment and operation. A pipeline authorized to deploy to development must not automatically receive production administration privileges.

Where supported, short-lived credentials or workload identity mechanisms should be preferred over long-lived static credentials.

## 8. Data Management Across Environments

Environment separation must include data protection.

### 8.1 Non-production Data

Production data must not be copied into development, testing, staging, or preview environments by default.

Where production-derived data is genuinely required:

- The business and technical purpose must be documented.
- The data owner or authorized decision-maker must approve the use.
- Applicable privacy, contractual, and legal requirements must be assessed.
- Data must be minimized and de-identified or anonymized where appropriate.
- Access must be restricted.
- Storage, transfer, and deletion must be controlled.
- The residual risks must be assessed and addressed.

Pseudonymized data remains personal data where the individual can still be identified using additional information. It must therefore continue to receive appropriate protection.

### 8.2 Test Data

Projects should use synthetic, generated, anonymized, or otherwise appropriately controlled test data.

Test datasets must:

- Be relevant to the scenarios being tested.
- Avoid unnecessary sensitive information.
- Be protected against unauthorized access.
- Be reset, retained, or deleted according to their purpose and applicable requirements.
- Not contain production credentials or active authentication tokens.

### 8.3 Environment Data Boundaries

Development and testing environments must not unintentionally:

- Send real customer notifications.
- Trigger real financial transactions.
- Modify production records.
- Access production storage or databases.
- Invoke external services with real business consequences.

Where integration testing requires interaction with external services, sandbox or test accounts should be used where available.

Production integrations must be enabled only in the intended production environment and protected through appropriate credentials and access controls.

Further requirements are defined in `04-security/data-protection.md`.

## 9. Infrastructure Provisioning and Configuration

### 9.1 Infrastructure as Code

Infrastructure that can reasonably be managed through code should be defined using version-controlled infrastructure-as-code (IaC) or equivalent declarative configuration.

IaC should be used to provision and manage relevant resources, including:

- Application hosting and runtime infrastructure.
- Network and access-control configuration.
- Databases and storage services.
- DNS and TLS-related resources.
- Monitoring and logging integrations.
- Background processing and messaging resources.
- Environment-specific resource policies.

Infrastructure definitions must:

- Be stored in controlled repositories.
- Be reviewed before application to shared or production environments.
- Avoid hardcoded credentials and sensitive values.
- Use appropriately restricted execution identities.
- Protect infrastructure state and other sensitive provisioning data.
- Support repeatable provisioning and controlled changes.
- Include appropriate validation and security checks.
- Be maintained as part of the system's technical documentation.

Production infrastructure must not be modified through undocumented manual changes where a controlled IaC process is reasonably available.

### 9.2 Environment Provisioning

Environment provisioning should be automated wherever practical.

Provisioning workflows should define:

- Required infrastructure resources.
- Runtime and platform configuration.
- Network and access boundaries.
- Environment-specific settings.
- Secret references and identity permissions.
- Health checks and monitoring integration.
- Required backup and recovery configuration.
- Resource ownership and cost allocation information.

Provisioning must be repeatable and should produce consistent results for equivalent inputs.

Manual provisioning may be used where automation is not justified or technically available, provided that the procedure is documented, reviewed, and traceable.

### 9.3 Infrastructure Drift

The deployed infrastructure should remain consistent with its approved configuration.

Material differences between the intended and actual infrastructure state must be identified and assessed.

Unauthorized or unexplained drift must be investigated and corrected or formally accepted through the applicable exception process.

Drift detection may use IaC plan comparisons, platform configuration monitoring, policy checks, or other suitable mechanisms.

## 10. Environment Promotion and Deployment Integration

Environment management must integrate with the CI/CD and deployment standards.

### 10.1 Artifact Promotion

Where technically feasible, the same verified build artifact must be promoted through the required environments rather than independently rebuilding different artifacts for each environment.

Environment-specific behavior should be supplied through controlled configuration.

Artifacts must be identifiable and traceable to their source revision and build process.

Any necessary environment-specific build variation must be documented and must not undermine artifact integrity or release verification.

### 10.2 Promotion Controls

Promotion between environments must follow the applicable quality gates and deployment authorization requirements.

Examples include:

- Development to testing after successful build and initial verification.
- Testing to staging after required functional, integration, and security checks.
- Staging to production after release readiness and the required production authorization.

Promotion must not bypass mandatory approvals, security requirements, or release controls.

The specific deployment strategy, authorization model, and emergency deployment process are governed by `06-devops/deployment-policy.md`.

### 10.3 Environment-Specific Deployment Permissions

Deployment workflows must target explicitly identified environments.

A deployment to production must not occur merely because a branch, tag, or pipeline has changed unless the applicable authorization and safeguards are satisfied.

Production deployment permissions and approval controls must be protected from unauthorized modification or bypass.

## 11. Preview and Ephemeral Environments

Temporary environments may be used to support pull-request validation, feature testing, demonstrations, integration testing, and isolated development activities.

They must:

- Have a defined purpose and owner.
- Be isolated from production resources and credentials.
- Use synthetic or appropriately controlled data.
- Apply access restrictions appropriate to their exposure.
- Avoid unrestricted public access to unfinished or sensitive functionality.
- Have resource and cost limits appropriate to their purpose.
- Be automatically expired or subject to a defined cleanup process.
- Have associated secrets, temporary accounts, storage, and infrastructure removed or revoked during cleanup.

Publicly accessible preview environments must receive appropriate authentication or other access restrictions where their contents, functionality, or connected resources could create security or privacy risks.

Temporary environments must not become permanent unmanaged production substitutes.

## 12. Environment Security and Hardening

Environment configurations must follow the applicable security standards and infrastructure hardening requirements.

At minimum:

- Default credentials and unnecessary default services must be removed or secured.
- Unnecessary ports, services, and network exposure must be restricted.
- Administrative interfaces must not be publicly exposed without appropriate protection.
- TLS must be used for sensitive communications over untrusted networks.
- Operating systems, runtimes, containers, and supporting components must be maintained and patched.
- Container images and deployment dependencies must be obtained from trusted sources and assessed according to risk.
- Environment access and material configuration changes must be logged where supported.
- Security controls must not be disabled in production for convenience.
- Development and testing environments must not become weaker paths into production infrastructure.

Environment-specific security controls must be consistent with `04-security/infrastructure-security.md`, `04-security/application-security.md`, and `04-security/vulnerability-management.md`.

## 13. Monitoring and Health Management

Environments must have monitoring proportionate to their operational purpose and risk.

Production environments must have sufficient visibility to detect relevant service failures, resource exhaustion, security events, and abnormal operational behavior.

Where applicable, environment monitoring should cover:

- Application availability and health.
- Infrastructure and runtime status.
- Database and storage availability.
- Resource utilization.
- Deployment and configuration changes.
- Relevant authentication and access events.
- Background job and integration failures.
- Backup and recovery status.

Health and readiness checks should be implemented where appropriate to verify that an application and its dependencies can serve their intended functions.

Development and temporary environments may use lighter monitoring, provided that failures affecting shared infrastructure, security, or delivery are still detectable.

Detailed requirements are defined in `07-production-operations/monitoring.md` and `07-production-operations/logging-and-observability.md`.

## 14. Environment Lifecycle Management

Every environment must have a defined lifecycle.

### 14.1 Creation

Before an environment is created, its purpose, owner, classification, access requirements, data requirements, and operational dependencies should be identified.

Shared or production environments must be provisioned through an approved process.

### 14.2 Changes

Material changes to environment configuration, infrastructure, access, network exposure, or connected services must be controlled and traceable.

Changes that affect production must follow the applicable change and deployment authorization requirements.

### 14.3 Review

Environment owners must periodically assess whether environments remain necessary, secure, correctly configured, and appropriately resourced.

Review frequency should reflect environment criticality, exposure, and the rate of change.

### 14.4 Decommissioning

An environment must be decommissioned when it is no longer required.

Decommissioning must consider:

- Application and service dependencies.
- Data retention and deletion requirements.
- Credential revocation.
- Access removal.
- Infrastructure and resource termination.
- DNS, certificates, network rules, and integrations.
- Backup and recovery obligations.
- Relevant audit and operational records.
- Cost and resource cleanup.

Production decommissioning must follow the applicable system retirement and data-protection requirements.

## 15. Resource and Cost Management

Environment design must account for resource utilization and operating cost.

Projects should:

- Assign ownership to provisioned resources.
- Use meaningful resource names and tags where supported.
- Avoid unnecessary duplication of expensive infrastructure.
- Establish resource limits where appropriate.
- Monitor material usage and cost trends.
- Remove abandoned or expired resources.
- Apply appropriate schedules or automatic shutdown to non-production resources where feasible.
- Assess cost implications before introducing new persistent environments.

Cost optimization must not weaken mandatory security, backup, availability, or recovery controls.

## 16. Reusable Environment Infrastructure

Durable Impact shall establish and maintain reusable environment-management assets to reduce repeated implementation work, improve consistency, and accelerate the onboarding of web applications.

These assets should be version-controlled, documented, tested, and maintained as shared engineering capabilities.

They should provide usable starting points rather than force every project to design its environment-management process from scratch.

### 16.1 Standard Environment Profiles

Reusable profiles should be maintained for common application architectures, including where applicable:

- Frontend web applications.
- Backend/API services.
- Full-stack web applications.
- Applications with relational or non-relational databases.
- Applications using background workers or scheduled jobs.
- Applications integrating object storage or external APIs.

Each profile should define its expected environment components, configuration inputs, access boundaries, deployment integration, health checks, and operational requirements.

Profiles should be adaptable to the project's technology stack and classification.

### 16.2 Reusable Components

The shared environment foundation should progressively include:

| Reusable Asset                     | Expected Capability                                                                              |
| ---------------------------------- | ------------------------------------------------------------------------------------------------ |
| Environment configuration template | Documented configuration variables and safe example files                                        |
| Configuration validation           | Startup or deployment checks for required values and valid configuration                         |
| Secret-injection pattern           | Standard method for retrieving secrets without embedding them in code                            |
| Environment bootstrap templates    | Repeatable creation of development, testing, staging, and production resources                   |
| IaC modules                        | Reusable definitions for common hosting, networking, databases, storage, and supporting services |
| CI/CD environment mappings         | Consistent environment targeting, configuration injection, and promotion controls                |
| Access-control templates           | Baseline roles and permissions for users and automation                                          |
| Health-check templates             | Standard readiness and liveness checks where supported                                           |
| Monitoring integration             | Reusable logging, metrics, alerting, and health-monitoring configuration                         |
| Data setup utilities               | Safe test-data generation, initialization, reset, and cleanup mechanisms                         |
| Preview environment workflow       | Creation, access restriction, expiry, and teardown of temporary environments                     |
| Resource cleanup workflow          | Identification and removal of abandoned or expired resources                                     |
| Environment documentation template | Standard inventory and operational information for each environment                              |

### 16.3 Web Application Starter Integration

Where practical, new web application starter templates should include:

- A documented environment configuration schema.
- A safe `.env.example` file.
- Configuration validation.
- Clear separation of development and production settings.
- Secure secret-injection guidance.
- Health and readiness endpoints where appropriate.
- Structured application logging configuration.
- Database migration integration where applicable.
- CI/CD environment mapping.
- Deployment and environment bootstrap documentation.
- A basic environment inventory template.

These foundations should be designed so that a project can adopt them with limited configuration rather than having to recreate environment-management logic for every application.

### 16.4 Asset Ownership and Maintenance

The CTO or delegated DevOps/Infrastructure Owner is responsible for the shared environment-management framework.

Reusable assets must:

- Have identifiable owners and supported versions.
- Be reviewed and tested before adoption.
- Document prerequisites, configuration inputs, limitations, and usage.
- Avoid exposing credentials or environment-specific sensitive information.
- Be updated when relevant security or platform requirements change.
- Provide a controlled approach to upgrades and breaking changes.

Projects may use alternatives where justified, but deviations from mandatory requirements remain subject to the applicable governance and exception process.

## 17. Environment Management by Classification

The following table establishes minimum expectations. Additional controls may be required based on specific risks.

| Area                   | Tier 1 — Standard                                 | Tier 2 — Sensitive                                               | Tier 3 — Critical                                                                     |
| ---------------------- | ------------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Environment separation | Appropriate logical separation                    | Strong separation of production and non-production resources     | Strong isolation and independently controlled production boundaries where justified   |
| Access                 | Restricted to authorized users                    | Role-based access and stronger privileged-access controls        | Strictly controlled privileged access and enhanced review                             |
| Secrets                | No hardcoded secrets; environment-specific values | Dedicated secret-management controls where feasible              | Strongly restricted, auditable secret access and rotation capability                  |
| Data                   | Controlled test data                              | Minimized or de-identified data; approved exceptions             | Strict data isolation and documented handling controls                                |
| Provisioning           | Documented, repeatable process                    | IaC or equivalent controlled automation expected where practical | Reviewed and controlled IaC or equivalent provisioning with stronger change assurance |
| Configuration          | Documented and validated                          | Controlled changes and configuration review                      | Strong change traceability and drift monitoring                                       |
| Promotion              | Required quality and deployment controls          | Additional security and release verification                     | Explicit release authorization and enhanced production safeguards                     |
| Monitoring             | Appropriate operational visibility                | Security and operational monitoring                              | Enhanced monitoring, alerting, and recovery visibility                                |
| Temporary environments | Controlled and cleaned up                         | Strong access and data restrictions                              | Explicitly approved where they introduce material risk                                |

The classification and associated requirements are governed by `01-governance/project-classification.md`.

## 18. Roles and Responsibilities

| Role                          | Responsibility                                                                                                                   |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| CTO                           | Owns this standard, approves material deviations, and provides technical oversight for higher-risk environments                  |
| Technical Lead / System Owner | Defines the environment strategy, ensures implementation, maintains the inventory, and oversees compliance                       |
| DevOps / Infrastructure Owner | Provisions, configures, secures, monitors, and maintains environments and reusable infrastructure assets                         |
| Developer                     | Uses approved configurations, protects credentials, follows environment boundaries, and reports configuration or security issues |
| Security Reviewer             | Reviews environment-related security risks and controls where required by classification or material change                      |
| Product / Business Owner      | Confirms operational needs, data-use purposes, and business acceptance where applicable                                          |
| External Contributor          | Follows applicable environment requirements and uses only authorized resources and access mechanisms                             |

Responsibilities may be combined in a lean team, provided that required review, approval, and accountability are preserved.

## 19. Exceptions and Non-compliance

Exceptions must be managed through `01-governance/exception-management.md`.

An exception request must identify:

- The affected application and environment.
- The requirement that cannot be met.
- The technical or operational justification.
- The risks created by the deviation.
- Compensating controls.
- The responsible owner.
- The proposed duration and remediation plan.

Exceptions must not authorize violations of applicable law, binding contractual obligations, or other non-waivable requirements.

Unapproved environment configurations, uncontrolled production access, exposed credentials, unauthorized data copying, and unmanaged production changes constitute non-compliance and must be assessed and addressed according to their risk.

## 20. Evidence and Records

Projects must retain sufficient evidence to demonstrate that environment-management requirements have been implemented.

Evidence may include:

- Environment inventories and architecture diagrams.
- Infrastructure-as-code repositories and reviewed changes.
- Configuration schemas and safe example files.
- Access-control records and access reviews.
- Secret-management configuration evidence without secret values.
- Deployment and environment-promotion records.
- Environment provisioning and teardown records.
- Configuration and infrastructure drift reports.
- Data-handling approvals where applicable.
- Monitoring and health-check configuration.
- Approved exceptions and remediation records.

Evidence must be stored in appropriate controlled repositories or systems and protected against unauthorized modification or disclosure.

## 21. Review and Continuous Improvement

The CTO shall review this standard at least annually and whenever material changes occur in:

- Infrastructure platforms or hosting architecture.
- Security threats or applicable regulatory requirements.
- CI/CD and deployment practices.
- Environment architecture or operational responsibilities.
- Reusable environment-management capabilities.

Feedback from deployments, incidents, audits, environment failures, and infrastructure changes should inform improvements to the standard and its reusable assets.

## 22. Related Documents

This standard must be read alongside:

- `01-governance/engineering-policy.md`
- `01-governance/engineering-governance.md`
- `01-governance/project-classification.md`
- `01-governance/exception-management.md`
- `04-security/identity-and-access-management.md`
- `04-security/data-protection.md`
- `04-security/infrastructure-security.md`
- `04-security/vulnerability-management.md`
- `06-devops/cicd-standards.md`
- `06-devops/deployment-policy.md`
- `06-devops/infrastructure-standards.md`
- `07-production-operations/production-readiness.md`
- `07-production-operations/monitoring.md`
- `07-production-operations/logging-and-observability.md`
- `07-production-operations/backup-and-recovery.md`

## 23. Approval

This document becomes an authoritative Durable Impact engineering standard only after formal approval by the designated authority.

| Approval Field      | Record                   |
| ------------------- | ------------------------ |
| Approving Authority | Chief Technology Officer |
| Approved By         | Pending                  |
| Approval Date       | Pending                  |
| Effective Date      | Pending                  |
| Version             | 1.0                      |
| Status              | Draft for Approval       |
