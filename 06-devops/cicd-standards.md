# CI/CD Standards

| Document Attribute      | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Document ID**         | DI-DEV-CICD-001                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| **Title**               | CI/CD Standards                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| **Document Owner**      | Chief Technology Officer (CTO)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Approving Authority** | Chief Technology Officer (CTO)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Version**             | 1.0                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **Status**              | Draft for Approval                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Classification**      | Internal                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Effective Date**      | Upon formal approval                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Review Cycle**        | At least annually, and following material changes to the engineering or DevOps framework                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Parent Policy**       | `01-governance/engineering-policy.md`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Related Documents**   | `01-governance/engineering-governance.md`, `01-governance/project-classification.md`, `01-governance/exception-management.md`, `02-development-lifecycle/release-management.md`, `03-architecture/application-structure.md`, `03-architecture/api-standards.md`, `03-architecture/database-standards.md`, `04-security/secure-coding.md`, `04-security/infrastructure-security.md`, `04-security/identity-and-access-management.md`, `04-security/vulnerability-management.md`, `05-quality-assurance/quality-gates.md`, `05-quality-assurance/test-automation.md`, `06-devops/git-workflow.md` |

---

## 1. Purpose

This document establishes the standards for Continuous Integration and Continuous Delivery/Deployment (CI/CD) across Durable Impact software projects.

CI/CD provides controlled, repeatable automation for building, verifying, packaging, securing, and delivering software. Properly implemented, it reduces manual deployment errors, improves feedback speed, strengthens software supply-chain integrity, and provides traceable evidence of how software is produced and released.

Durable Impact adopts CI/CD as a reusable engineering capability rather than expecting every project to independently implement its own build and deployment infrastructure.

The objectives of this standard are to:

- Establish consistent CI/CD requirements across projects and technologies.
- Provide reusable, secure-by-default pipeline templates and automation components.
- Reduce duplicated pipeline implementation and maintenance.
- Automate appropriate build, test, security, and deployment activities.
- Ensure software artifacts are traceable, reproducible where practical, and protected against unauthorized modification.
- Separate development, testing, staging, and production deployment permissions.
- Integrate quality and security gates into delivery workflows.
- Provide auditable evidence of builds, verification, approvals, and deployments.
- Enable reliable delivery while preserving appropriate human authorization and accountability.
- Support gradual adoption of stronger software supply-chain security controls.

The intended outcome is that a project can incorporate an approved CI/CD foundation, configure its application-specific requirements, and obtain a functioning delivery pipeline without having to design every automation component from scratch.

## 2. Scope

This standard applies to:

- All software applications developed, maintained, or operated by Durable Impact.
- Web applications, backend services, APIs, mobile applications, and other software products.
- Database and infrastructure changes delivered through automated workflows.
- Containerized and non-containerized applications.
- Build, test, packaging, artifact storage, and deployment processes.
- CI/CD platforms, runners, agents, plugins, integrations, and supporting services.
- Internal developers, contractors, external development partners, and third-party providers operating within Durable Impact's engineering responsibility.

It applies to new projects and existing applications as they are progressively brought under the engineering governance framework.

The requirements apply regardless of the selected CI/CD provider or hosting environment.

The level of automation, verification, and control must be proportionate to project classification, technical risk, business criticality, and applicable legal or contractual obligations.

## 3. CI/CD Terminology

For the purpose of this standard:

**Continuous Integration (CI):** The practice of frequently integrating code changes into a shared codebase and automatically building and verifying those changes.

**Continuous Delivery:** The practice of maintaining software in a deployable state through automated build, verification, packaging, and delivery processes. Production deployment remains subject to an explicit authorization decision where required.

**Continuous Deployment:** A delivery approach in which changes that satisfy the required controls are automatically deployed to production without a separate manual production approval for each release.

**Pipeline:** A defined sequence of automated and, where necessary, manually authorized activities used to build, verify, package, or deploy software.

**Runner or Agent:** The execution environment responsible for running pipeline jobs.

**Artifact:** A build output intended for testing, distribution, deployment, or later use. Examples include compiled applications, container images, packages, and deployment bundles.

**Artifact Promotion:** Moving the same verified artifact between environments rather than rebuilding it independently for each environment.

**Pipeline as Code:** Defining pipeline workflows and their configuration in version-controlled files.

**Build Provenance:** Verifiable information describing how, where, and from which source and dependencies a software artifact was produced.

**Software Bill of Materials (SBOM):** A structured inventory of software components and dependencies included in a software artifact.

**Reusable Workflow:** A centrally maintained pipeline workflow or component that can be invoked by multiple projects.

## 4. Governing Principles

CI/CD implementation must follow these principles:

1. **Automation by default:** Repeatable build, test, verification, and deployment activities should be automated where practical.
2. **Reusable foundations:** Projects should use approved central templates and components instead of independently rebuilding common pipeline capabilities.
3. **Security by design:** Pipeline identities, runners, credentials, artifacts, dependencies, and deployment permissions must be protected.
4. **Least privilege:** Each pipeline, job, and machine identity must have only the permissions required for its task.
5. **Immutable delivery:** Verified artifacts should be identifiable and protected from unauthorized modification.
6. **Build once, promote many:** The same verified artifact should be promoted across environments wherever technically feasible.
7. **Traceability:** Source revisions, build executions, artifacts, approvals, and deployments must be linked.
8. **Fail safely:** Failed mandatory checks must prevent progression through the affected workflow.
9. **Separation of duties:** Build execution, verification, and production authorization must have appropriate separation according to risk.
10. **Environment isolation:** Development, test, staging, and production environments must have appropriate access and configuration boundaries.
11. **Reproducibility:** Builds should use controlled dependencies, toolchains, and configurations to support repeatable results.
12. **Platform independence:** Engineering requirements must remain applicable across supported CI/CD providers.
13. **Proportionality:** Pipeline complexity and control depth must reflect system classification and delivery risk.
14. **Operational ownership:** Automated deployment must not eliminate responsibility for production monitoring, support, recovery, and maintenance.

## 5. Standard CI/CD Architecture

### 5.1 General delivery model

A standard CI/CD implementation should follow this logical sequence:

1. Source change and version-control event.
2. Pipeline initialization and controlled execution.
3. Dependency installation and validation.
4. Build and compilation.
5. Automated quality verification.
6. Automated security and supply-chain checks.
7. Artifact packaging and identification.
8. Artifact storage and integrity verification.
9. Deployment to an appropriate non-production environment.
10. Environment-specific verification.
11. Release readiness assessment.
12. Production authorization.
13. Production deployment.
14. Post-deployment verification and operational monitoring.

Not every application requires every stage. The pipeline must be adapted to the technology stack, application architecture, deployment model, and risk classification.

However, removing a stage that provides a mandatory quality, security, or governance control requires an approved alternative or formal exception where applicable.

### 5.2 Logical architecture

A typical implementation consists of the following components:

| Component                           | Responsibility                                                                             |
| ----------------------------------- | ------------------------------------------------------------------------------------------ |
| Source Control Management           | Stores source code, pipeline definitions, and version history.                             |
| CI/CD Orchestrator                  | Coordinates pipeline execution, conditions, approvals, and job dependencies.               |
| Build Runner                        | Executes controlled build and verification tasks.                                          |
| Test Infrastructure                 | Provides test environments, databases, and required dependencies.                          |
| Security Tooling                    | Performs applicable code, dependency, secret, configuration, and artifact security checks. |
| Artifact Registry                   | Stores versioned application packages, images, or other build outputs.                     |
| Configuration and Secret Management | Supplies environment-specific configuration and authorized credentials.                    |
| Deployment Automation               | Deploys approved artifacts to target environments.                                         |
| Monitoring and Logging              | Records pipeline execution and provides operational visibility.                            |
| Approval Controls                   | Enforces required technical and production authorization decisions.                        |

These components may be supplied by one platform or several integrated services. Their responsibilities and security boundaries must remain identifiable.

### 5.3 Separation of CI and CD responsibilities

CI is primarily responsible for establishing that a source revision can be built and verified.

CD is responsible for delivering an identified artifact to the appropriate environment under controlled conditions.

The distinction must be maintained even when both activities are implemented in one workflow or platform.

A successful CI run does not automatically authorize production deployment.

## 6. Reusable DevOps Infrastructure

### 6.1 Central reusable foundation

Durable Impact shall maintain a governed collection of reusable CI/CD assets to reduce duplication and establish consistent delivery practices.

These assets should be maintained centrally and made available for incorporation into application repositories.

The reusable foundation should support the organization's commonly used application stacks and deployment models without forcing all projects into one technology or hosting platform.

The foundation is expected to evolve as the organization's technology landscape and operational maturity develop.

### 6.2 Required reusable components

The central DevOps foundation should progressively provide the following components:

| Reusable component                  | Purpose                                      | Expected capability                                                                   |
| ----------------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------- |
| CI workflow templates               | Standardize integration workflows            | Build, dependency installation, linting, automated testing, and validation            |
| CD workflow templates               | Standardize deployment workflows             | Environment-specific deployment, approvals, verification, and recovery integration    |
| Application starter configurations  | Accelerate onboarding                        | Ready-to-adapt pipeline configurations for supported stacks                           |
| Build scripts                       | Standardize application builds               | Consistent commands and parameters for supported technologies                         |
| Test integration components         | Standardize test execution                   | Unit, integration, regression, and other applicable test stages                       |
| Security scanning components        | Establish baseline security checks           | Secret detection, dependency analysis, static analysis, and other applicable scanning |
| Container build templates           | Standardize container packaging              | Secure image construction, tagging, scanning, and registry publishing                 |
| Artifact management components      | Establish artifact traceability              | Versioning, metadata, integrity validation, and promotion                             |
| Deployment scripts and modules      | Standardize environment delivery             | Controlled deployment and post-deployment verification                                |
| Infrastructure automation modules   | Reduce repeated infrastructure configuration | Reusable infrastructure definitions and provisioning components                       |
| Configuration templates             | Standardize application configuration        | Environment-variable conventions and configuration validation                         |
| Operational verification components | Support post-deployment checks               | Health checks, smoke tests, and deployment status reporting                           |

The components listed above define the target reusable capability. They do not imply that every implementation already exists or is approved.

### 6.3 Supported application profiles

The reusable foundation should provide reference configurations for relevant application profiles, including:

- Node.js and JavaScript/TypeScript applications.
- React and other supported frontend applications.
- Node.js and other supported backend/API applications.
- Python applications and services.
- Java and .NET applications where used.
- Containerized applications.
- Applications deployed directly to managed hosting platforms.
- Applications using managed database and external service dependencies.

Additional profiles may be introduced as Durable Impact adopts new technologies.

A profile should provide a working baseline that can be adapted to the application's architecture rather than a rigid application structure.

### 6.4 Expected developer experience

A new project should be able to incorporate the reusable foundation through a documented setup process.

The intended onboarding process is:

1. Select the appropriate application profile.
2. Incorporate or reference the approved pipeline templates.
3. Configure project-specific build and test commands.
4. Define required environments and deployment targets.
5. Connect authorized artifact and deployment services.
6. Configure required secrets or workload identity.
7. Enable applicable quality and security checks.
8. Execute an initial pipeline and validate its results.
9. Record any justified deviations from the standard baseline.

Project teams should not need to design their own secret-management pattern, artifact versioning approach, deployment approval mechanism, or common security checks where approved reusable components already provide these capabilities.

### 6.5 Reusable asset governance

Reusable DevOps assets are controlled engineering components.

They must:

- Be maintained in an approved, version-controlled repository or equivalent managed platform.
- Have an identifiable owner.
- Include documentation explaining purpose, supported technologies, configuration inputs, permissions, and limitations.
- Be reviewed before changes are incorporated into approved versions.
- Be tested before adoption by dependent projects.
- Follow secure development and dependency management requirements.
- Maintain compatibility information.
- Use versioned releases.
- Provide a documented migration path for material breaking changes.
- Be periodically reviewed for security, reliability, and continued usefulness.

Projects should consume approved, versioned components rather than tracking an uncontrolled development branch.

Where a pipeline platform supports immutable references, reusable workflows and actions should be referenced using immutable commit or release identifiers where practical. Mutable references require additional trust and update controls.

### 6.6 Reusable infrastructure is not a bypass

Using a central template does not remove project accountability.

Each project must verify that:

- The template supports its actual application architecture.
- Required stages are enabled.
- Environment-specific configuration is correct.
- Access permissions are appropriate.
- Application-specific security and quality requirements are covered.
- The deployed artifact is the artifact that was verified and approved.

A reusable template provides a baseline, not automatic proof of project compliance.

## 7. Pipeline as Code

### 7.1 Version-controlled pipeline definitions

Pipeline configuration must be maintained as code wherever supported.

This includes:

- Workflow definitions.
- Build and test scripts.
- Deployment scripts.
- Pipeline-specific configuration.
- Infrastructure automation.
- Policy and validation rules.
- Reusable pipeline components.

Pipeline definitions must be subject to the applicable source-control, code-review, and change-management requirements.

Changes to pipeline configuration must be treated as engineering changes because they can affect the security, integrity, and deployment behavior of the application.

### 7.2 Review and protection

Pipeline definitions must receive appropriate review before being used in protected delivery workflows.

Changes affecting:

- Production deployment permissions.
- Secret access.
- Runner configuration.
- Security checks.
- Artifact publishing.
- Environment protection.
- Approval requirements.

require additional scrutiny proportionate to their impact.

Where supported, pipeline configuration changes should be protected by repository rules and required review.

### 7.3 Configuration separation

Pipeline logic should be separated from environment-specific configuration.

Environment-specific values should be provided through approved configuration mechanisms rather than duplicated or hardcoded in workflow definitions.

Sensitive configuration must be supplied through approved secret-management or workload-identity mechanisms.

### 7.4 Reusable pipeline interfaces

Reusable workflows and modules should expose clearly defined inputs and outputs.

Their interfaces should document:

- Required and optional parameters.
- Supported application profiles.
- Expected permissions.
- Secrets or identity requirements.
- Artifact inputs and outputs.
- Environment assumptions.
- Failure behavior.
- Version compatibility.

Reusable components must not silently grant consumers broader permissions than necessary.

## 8. Standard Pipeline Stages

The following stages establish the expected functional capabilities of a standard CI/CD pipeline.

### 8.1 Source validation

The pipeline should:

- Identify the source revision being processed.
- Validate the triggering event and execution context.
- Confirm that the change is eligible for the requested workflow.
- Avoid exposing protected credentials to untrusted code.
- Record relevant source and execution metadata.

Pull requests and contributions from untrusted sources must not receive production credentials or unrestricted access to privileged runners.

### 8.2 Dependency installation

Dependency installation must:

- Use the application's approved package manager.
- Respect committed lockfiles where the technology supports them.
- Validate dependency integrity through available package-manager mechanisms.
- Avoid uncontrolled installation of mutable or untrusted dependencies.
- Use approved package registries and sources.
- Consider dependency vulnerability scanning.
- Avoid exposing privileged credentials to dependency installation scripts unnecessarily.

Dependency resolution and package installation must follow the applicable dependency-management and secure-coding requirements.

### 8.3 Build and compilation

The build stage must:

- Use a controlled and documented toolchain.
- Execute the approved build process.
- Fail when mandatory build requirements are not satisfied.
- Record the source revision and relevant build metadata.
- Produce identifiable outputs.
- Avoid embedding environment-specific secrets or sensitive configuration in build outputs.
- Make build failures visible to responsible developers.

Build environments should use controlled tool versions and dependencies where practical.

### 8.4 Quality verification

Applicable quality checks should be integrated into the pipeline, including:

- Formatting and linting.
- Unit and component tests.
- Integration tests.
- API and contract tests.
- Relevant regression tests.
- Build validation.
- Application-specific acceptance checks.

The selected checks must follow `05-quality-assurance/` requirements.

The pipeline must not report successful verification when mandatory tests have been skipped, failed, or incorrectly configured.

### 8.5 Security verification

Security checks should be incorporated at appropriate points in the pipeline.

Depending on project classification and technology, these may include:

- Secret scanning.
- Static application security testing.
- Software composition analysis.
- Dependency vulnerability scanning.
- Infrastructure-as-code scanning.
- Container image scanning.
- Configuration validation.
- License and dependency policy checks where required.
- Dynamic security testing in appropriate environments.

Security findings must be evaluated under `04-security/vulnerability-management.md`.

Automated scanning is not a substitute for security architecture review, threat modeling, manual assessment, or penetration testing where required.

### 8.6 Artifact packaging

The pipeline must produce a controlled and identifiable artifact where the delivery model requires one.

Examples include:

- Compiled frontend bundles.
- Backend application packages.
- Container images.
- Executable binaries.
- Deployment archives.
- Versioned application packages.

The artifact should be associated with:

- Application or component identity.
- Source revision.
- Build identifier.
- Build time or execution reference.
- Relevant version information.
- Applicable build and verification results.

Sensitive information, development credentials, local configuration, and unnecessary build files must not be included in production artifacts.

### 8.7 Artifact publication

Artifacts intended for controlled deployment should be published to an approved registry or storage service.

The publishing process must:

- Restrict write access.
- Prevent unauthorized replacement of released artifacts.
- Apply appropriate versioning and identification.
- Preserve relevant metadata.
- Enforce access controls.
- Support integrity verification.
- Retain artifacts according to operational and retention requirements.

Production deployment must not depend on an unidentified or unverified artifact downloaded from an uncontrolled location.

### 8.8 Deployment

Deployment automation must:

- Target an explicitly identified environment.
- Use authorized deployment identities.
- Obtain configuration and secrets through approved mechanisms.
- Verify that the artifact is the intended approved version.
- Execute required pre-deployment checks.
- Apply database and infrastructure changes in a controlled sequence.
- Record deployment results.
- Support appropriate recovery procedures.
- Perform post-deployment verification.

Deployment scripts must be reviewed and tested in an appropriate non-production environment before being relied upon for production changes.

### 8.9 Post-deployment verification

Following deployment, the pipeline or associated operational process should perform appropriate verification, such as:

- Application health checks.
- Smoke tests.
- Critical API availability checks.
- Database connectivity checks.
- Essential integration checks.
- Deployment version confirmation.
- Relevant monitoring and alerting checks.

A deployment must not be considered operationally successful solely because the deployment command completed without reporting an error.

The results must contribute to G8 Operational Acceptance under the established governance model.

## 9. Build and Artifact Integrity

### 9.1 Build once, promote many

Where technically feasible, an artifact must be built and verified once, then promoted across development, staging, and production environments.

The artifact must not be independently rebuilt for production if doing so would prevent reliable identification of the relationship between the verified artifact and the deployed artifact.

Environment-specific configuration should be injected through controlled configuration mechanisms.

Where an application architecture or platform makes artifact promotion impractical, the alternative process must preserve equivalent traceability and integrity assurance.

### 9.2 Artifact immutability

Released artifacts must be protected against unauthorized modification.

Where supported:

- Use immutable or non-overwritable release identifiers.
- Restrict artifact publishing permissions.
- Separate artifact creation from deployment permissions.
- Verify artifact digests or equivalent integrity information before deployment.
- Preserve records of artifact promotion and deployment.

A mutable label such as `latest` may be useful for development workflows but must not be the sole identifier used for production release control.

### 9.3 Artifact provenance

Build processes should generate and retain provenance information sufficient to identify:

- The source revision.
- The build system and relevant execution identity.
- The build process or workflow.
- Relevant build parameters.
- The resulting artifact.
- Relevant dependency information where supported.

Durable Impact should progressively adopt the SLSA build provenance model and improve build integrity assurance according to project risk and platform capability.

Higher-assurance systems should use authenticated or signed provenance and verify it before accepting artifacts for deployment where technically feasible.

No SLSA level is automatically claimed by this standard. Any claimed level must be supported by evidence that its applicable requirements have been met.

### 9.4 Software Bill of Materials

An SBOM should be generated for software artifacts where supported and proportionate to the system's risk.

It should identify relevant direct and transitive components and be associated with the artifact or release to which it applies.

SBOMs should be retained and made available to authorized personnel for:

- Dependency visibility.
- Vulnerability impact assessment.
- Supply-chain risk analysis.
- Maintenance and remediation.
- Customer or contractual evidence where required.

An SBOM does not independently establish that software is secure or free of vulnerabilities.

## 10. CI/CD Security

### 10.1 Pipeline security as an engineering requirement

CI/CD infrastructure must be treated as a security-sensitive part of the software supply chain.

Compromise of a pipeline can allow unauthorized source modification, artifact tampering, secret theft, or production deployment.

Pipeline security must therefore be assessed alongside application and infrastructure security.

### 10.2 Pipeline identities and permissions

CI/CD platforms and their machine identities must follow least-privilege principles.

Requirements include:

- Use separate identities for distinct environments or responsibilities where appropriate.
- Avoid shared administrative credentials.
- Restrict pipeline permissions to required repositories, artifacts, and deployment targets.
- Separate build permissions from production deployment permissions.
- Review privileged pipeline identities periodically.
- Remove obsolete credentials and integrations.
- Use short-lived credentials or workload identity federation where supported.
- Avoid long-lived static cloud credentials where a safer supported mechanism exists.

A pipeline that does not need production access must not receive production credentials.

### 10.3 Secrets management

Secrets used by pipelines must:

- Be stored in approved secret-management facilities.
- Never be hardcoded in source code or pipeline definitions.
- Be scoped to the required environment and job.
- Be exposed only to authorized execution contexts.
- Be protected from logs, artifacts, and unintended output.
- Be rotated or revoked according to their risk and lifecycle.
- Be removed when no longer required.

Pull request workflows and other untrusted execution contexts must not have access to production secrets.

### 10.4 Runner and execution environment security

Pipeline runners must be configured according to their sensitivity and execution responsibilities.

Requirements include:

- Use maintained and appropriately hardened execution environments.
- Restrict runner permissions.
- Avoid unnecessary privileged execution.
- Isolate untrusted workloads from privileged deployment jobs.
- Prevent unauthorized access to runner hosts and workspaces.
- Avoid unnecessary persistence of sensitive workspace data.
- Apply appropriate patching and vulnerability management.
- Restrict network access where practical.
- Remove temporary credentials and sensitive data after execution.

Ephemeral or short-lived runners should be preferred for sensitive workflows where the platform supports them.

Self-hosted runners require explicit ownership, hardening, monitoring, and maintenance.

### 10.5 Third-party actions, plugins, and integrations

Third-party pipeline components introduce supply-chain risk.

Before adoption, integrations and reusable actions should be assessed for:

- Publisher identity and trustworthiness.
- Maintenance and security history.
- Permissions requested.
- Dependency and execution behavior.
- Data access and external communication.
- Licensing and usage conditions.
- Availability of a maintained alternative.

Unnecessary integrations should not be installed.

Where supported, third-party actions and reusable components should be pinned to immutable versions or commit identifiers, with updates managed through controlled review.

### 10.6 Untrusted code and pipeline injection

Pipeline workflows must account for the risks of executing untrusted contributions.

They must:

- Validate the source and trust level of pipeline triggers.
- Avoid exposing privileged secrets to untrusted code.
- Prevent untrusted input from being interpreted as executable commands.
- Restrict workflow permissions by default.
- Separate pull request validation from privileged deployment workflows.
- Protect sensitive pipeline configuration against unauthorized modification.
- Review changes to scripts and workflow files that execute with elevated permissions.

Pipeline authors must understand the security implications of the CI/CD platform's event and permission model.

### 10.7 Pipeline logging and auditability

CI/CD platforms must retain sufficient records to support troubleshooting, accountability, and security investigations.

Relevant records include:

- Pipeline initiation and completion.
- Source revision and triggering identity.
- Workflow and component versions.
- Job execution and result status.
- Artifact creation and publication.
- Approval decisions.
- Deployment targets and results.
- Changes to pipeline configuration.
- Privileged access and permission changes.

Logs must not expose secrets, credentials, tokens, or unnecessary sensitive application data.

Retention and access must follow applicable security, privacy, and operational requirements.

## 11. Environment Separation and Deployment Controls

### 11.1 Environment model

Projects should maintain logically separate environments appropriate to their architecture and risk.

Typical environments include:

| Environment              | Purpose                                                     |
| ------------------------ | ----------------------------------------------------------- |
| Development              | Active implementation and developer verification.           |
| Testing / QA             | Controlled functional, integration, and regression testing. |
| Staging / Pre-production | Production-like verification and release preparation.       |
| Production               | Live service delivery and business operations.              |

Not every project requires four physically separate environments. The required separation must reflect data sensitivity, access risk, deployment architecture, and operational impact.

Where environments are shared, appropriate access, configuration, and data-isolation controls must be maintained.

### 11.2 Configuration separation

Environment-specific configuration must be managed independently from application source and build artifacts.

Configuration must:

- Be identifiable by environment.
- Be reviewed and controlled.
- Avoid embedding secrets in source code or artifacts.
- Be validated before deployment.
- Be available to authorized deployment processes.
- Be documented sufficiently for maintenance and recovery.

Development and test configuration must not accidentally be used in production, or vice versa.

### 11.3 Production deployment protection

Production deployment must be protected by appropriate controls, including:

- Explicit environment targeting.
- Authorized deployment identities.
- Required quality and security verification.
- Production approval requirements.
- Restricted deployment permissions.
- Artifact identity and integrity validation.
- Deployment records.
- Recovery arrangements.

Production deployment must not be triggered solely because a source change has been merged unless the approved deployment model explicitly permits automatic deployment and all applicable authorization requirements are satisfied.

### 11.4 Deployment strategies

Projects may use deployment strategies appropriate to their architecture and operational risk.

Examples include:

- Rolling deployment.
- Blue-green deployment.
- Canary deployment.
- Feature-flag-controlled release.
- In-place deployment.
- Platform-managed deployment.
- Maintenance-window deployment.

No single strategy is mandatory for every application.

The selected strategy must consider downtime tolerance, data integrity, backward compatibility, rollback feasibility, and infrastructure constraints.

## 12. Database and Infrastructure Changes

### 12.1 Database migrations

Database changes delivered through CI/CD must be controlled and reviewed.

The pipeline or associated release process must consider:

- Migration ordering and dependencies.
- Schema compatibility.
- Data transformation and integrity.
- Destructive operations.
- Transactional behavior where supported.
- Backup and recovery requirements.
- Compatibility between application and database versions.
- Failure and retry behavior.

Production migrations must not be executed through unrestricted developer credentials or uncontrolled manual scripts.

Where appropriate, use backward-compatible migration approaches that allow application and database changes to be deployed safely in stages.

Automatic rollback of database migrations must not be assumed safe. Recovery may require a forward migration or a separately designed restoration procedure.

### 12.2 Infrastructure as Code

Infrastructure changes should be managed through version-controlled automation where practical.

Infrastructure-as-Code workflows should:

- Use approved reusable modules or templates where available.
- Separate planning or validation from execution.
- Review proposed changes before production application.
- Restrict deployment identities and permissions.
- Detect or manage configuration drift where appropriate.
- Protect state files and sensitive infrastructure metadata.
- Validate security-relevant configurations.
- Preserve change and execution records.

Infrastructure provisioning and deployment requirements are further defined in `06-devops/infrastructure-standards.md`.

### 12.3 Application and infrastructure consistency

Where application deployment depends on infrastructure configuration, the relationship between the application artifact and its required infrastructure state must be understood and controlled.

Material infrastructure changes must follow the applicable architecture, security, change-management, and release-authorization requirements.

## 13. Failure Handling and Recovery

### 13.1 Pipeline failures

A failed pipeline stage must produce a visible result and sufficient diagnostic information.

The responsible team must determine whether the failure is caused by:

- Application defects.
- Failed tests.
- Security findings.
- Build or dependency problems.
- Infrastructure or runner failure.
- Configuration errors.
- External service failures.
- Invalid pipeline configuration.

Mandatory checks must not be silently skipped or converted into success.

### 13.2 Deployment failures

Deployment automation must define appropriate failure handling.

Depending on the application and deployment model, this may include:

- Stopping further deployment stages.
- Preventing traffic from reaching an unhealthy deployment.
- Restoring the previous application version where safe.
- Executing a forward-recovery procedure.
- Restoring data or infrastructure where required.
- Escalating to the responsible operational owner.
- Initiating incident management.

### 13.3 Rollback and recovery

Deployment processes must provide an appropriate recovery approach.

The approach must consider:

- Application artifact restoration.
- Database and data compatibility.
- Infrastructure changes.
- Configuration changes.
- External integrations.
- User impact and service continuity.

A rollback mechanism must be tested or otherwise validated to a degree proportionate to system risk.

The existence of a previous artifact does not guarantee that restoring it is safe, especially where irreversible data or schema changes have occurred.

Detailed recovery requirements are defined in `07-production-operations/backup-and-recovery.md`, `07-production-operations/disaster-recovery.md`, and `02-development-lifecycle/release-management.md`.

## 14. Release Authorization and Governance

### 14.1 Pipeline success is not production authorization

A pipeline may successfully build, test, scan, package, and deploy an artifact to a non-production environment without having permission to deploy it to production.

Production authorization remains a governance decision under:

- `01-governance/engineering-governance.md`
- `02-development-lifecycle/release-management.md`
- `05-quality-assurance/quality-gates.md`

Automated evidence supports the decision but does not replace the required authority.

### 14.2 Authorization by classification

The established release authorization model applies:

| Classification         | Production authorization                                                                                                  |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Tier 1 — Standard**  | Technical Lead or formally delegated release owner.                                                                       |
| **Tier 2 — Sensitive** | Technical Lead or delegated authority after required security and quality approvals. Material risks require CTO approval. |
| **Tier 3 — Critical**  | Explicit CTO authorization following technical, security, and operational readiness reviews.                              |

The CI/CD platform must enforce the applicable approval requirements where technically supported.

### 14.3 CTO authority

The CTO may block any release that presents unacceptable technical, security, operational, legal, or business risk.

No pipeline configuration or automation rule may override this authority.

### 14.4 Emergency deployments

Emergency deployments may use an accelerated process where necessary to restore service, address a security threat, or prevent material harm.

They must:

- Be authorized under the applicable emergency procedure.
- Be restricted to the necessary scope.
- Preserve essential security and data-integrity safeguards.
- Record the reason and relevant deployment details.
- Complete retrospective review and required verification.
- Track outstanding corrective actions.

Emergency deployment must not become a routine substitute for normal release controls.

## 15. CI/CD Observability and Metrics

CI/CD systems should provide sufficient visibility into delivery performance, reliability, security, and operational effectiveness.

Relevant indicators may include:

- Pipeline execution success and failure rates.
- Build and verification duration.
- Deployment frequency.
- Change lead time.
- Change failure rate.
- Time to restore service following deployment failure.
- Security findings detected before release.
- Artifact and deployment traceability.
- Reusable template adoption.
- Frequency of manual pipeline overrides.
- Pipeline reliability and runner availability.

The four commonly used DORA delivery performance metrics—deployment frequency, lead time for changes, change failure rate, and failed deployment recovery time—may be used as a framework for evaluating delivery performance.

Metrics must be interpreted in the context of application criticality, delivery model, and team responsibilities.

They must not encourage unsafe deployment frequency, bypassing quality checks, concealing incidents, or optimizing for speed at the expense of reliability and security.

CI/CD monitoring and logging must integrate with the broader production observability and incident-management framework where appropriate.

## 16. Responsibilities

Responsibilities must follow `01-governance/roles-and-responsibilities.md`.

### 16.1 CTO

The CTO:

- Owns this standard and approves material changes.
- Establishes the CI/CD governance direction.
- Approves the central reusable DevOps foundation or delegates its maintenance.
- Determines or delegates approved platform and technology decisions.
- Reviews material pipeline security and delivery risks.
- Retains the production release authority established by engineering governance.

### 16.2 Technical Lead or Project Technical Owner

The Technical Lead:

- Ensures the project uses an appropriate CI/CD implementation.
- Selects the applicable approved templates and reusable components.
- Ensures project-specific configuration is correct.
- Ensures mandatory quality and security checks are incorporated.
- Reviews pipeline changes and material deviations.
- Ensures deployment and recovery processes are documented.
- Provides required release evidence.

### 16.3 Developers

Developers:

- Maintain application build and test configurations.
- Use approved reusable pipeline components.
- Ensure changes do not bypass mandatory controls.
- Resolve build and test failures attributable to their changes.
- Protect secrets and sensitive data.
- Maintain relevant application deployment documentation.

### 16.4 DevOps or Infrastructure Owner

Where assigned, the DevOps or Infrastructure Owner:

- Maintains CI/CD platform configuration and execution infrastructure.
- Maintains reusable workflows and deployment components.
- Implements environment and artifact access controls.
- Maintains runner and deployment security.
- Supports pipeline reliability and observability.
- Reviews platform changes and third-party integrations.
- Maintains relevant operational documentation.

A dedicated DevOps team is not required. Responsibilities may be assigned to qualified technical personnel, but ownership must remain clear.

### 16.5 Security and QA Reviewers

Where assigned, Security and QA reviewers:

- Define or assess applicable security and quality verification requirements.
- Review relevant pipeline controls.
- Assess significant findings and exceptions.
- Verify that automated evidence is sufficient for the intended gate.
- Identify weaknesses in pipeline security or verification coverage.

## 17. External Providers and Third-Party Delivery

External developers, contractors, and service providers operating CI/CD workflows within Durable Impact's responsibility must comply with applicable requirements.

Where third-party pipelines are used:

- Their ownership and operational responsibility must be clear.
- Access and permissions must be assessed.
- Build and artifact traceability must be established.
- Required quality and security evidence must be available.
- Production deployment authorization must remain consistent with Durable Impact's governance model.
- Relevant security incidents and pipeline compromise must be reported through applicable contractual and incident-management processes.
- Dependencies and third-party integrations must be assessed according to risk.

Where Durable Impact has limited control over a third-party CI/CD environment, assurance must be based on available contractual rights, technical evidence, and the actual level of control.

The use of a third-party platform does not automatically transfer Durable Impact's internal accountability for systems under its responsibility.

## 18. Existing and Legacy Systems

Existing applications may not have automated build and deployment processes.

They must not automatically be required to undergo a complete delivery infrastructure redesign.

When such systems are materially changed or prepared for significant releases:

- Current build and deployment processes should be assessed.
- Source and artifact traceability should be established.
- Appropriate automated build and verification should be introduced.
- Secrets and deployment permissions should be reviewed.
- Production deployment controls should be strengthened.
- Recovery procedures should be documented.
- Adoption of reusable pipeline components should be prioritized where practical.

Legacy systems that cannot immediately adopt the full standard must have documented risks and a proportionate remediation approach.

## 19. Exceptions

Any deviation from mandatory CI/CD requirements must follow `01-governance/exception-management.md`.

An exception request must identify:

- The affected application and environment.
- The specific requirement that cannot be satisfied.
- The reason for the deviation.
- The technical and security risks.
- Compensating controls.
- The responsible owner.
- The intended duration.
- The remediation or transition plan.

A project must not independently disable required security, quality, artifact-integrity, or production-authorization controls.

Exceptions must not waive applicable legal or contractual obligations or permit unacceptable risk.

## 20. Non-Compliance

Examples of non-compliance include:

- Deploying to production without required authorization.
- Using unapproved or uncontrolled pipeline credentials.
- Exposing production secrets to untrusted pipeline execution.
- Deploying artifacts that cannot be identified or verified.
- Bypassing mandatory quality or security checks.
- Modifying protected pipeline workflows without appropriate review.
- Using privileged runners without appropriate controls.
- Failing to retain required build, approval, or deployment evidence.
- Allowing uncontrolled third-party integrations to access sensitive CI/CD resources.
- Using manual production deployment processes to circumvent established controls.

Non-compliance must be assessed and addressed under the applicable engineering, security, and exception-management frameworks.

Material or repeated violations may result in additional restrictions, remediation requirements, suspension of deployment privileges, or escalation to the CTO and relevant management authority.

## 21. Implementation and Adoption

The CTO is responsible for coordinating adoption of this standard and establishing the reusable DevOps foundation.

Implementation should be progressive and risk-based.

The central reusable foundation should prioritize:

1. Standard build and test workflows for supported application stacks.
2. Secure CI defaults, including least-privilege workflow permissions and secret protection.
3. Reusable quality and security verification components.
4. Standard artifact packaging, identification, and storage.
5. Environment-specific deployment workflows.
6. Production approval and deployment protection.
7. Deployment verification and recovery integration.
8. Infrastructure automation and reusable modules.
9. Artifact provenance and SBOM capabilities.
10. Centralized CI/CD monitoring and auditability.

The initial implementation should favor a small, maintainable set of reusable components that cover common application needs. Additional complexity should be introduced when justified by real project requirements or risk.

The reusable foundation should be documented with setup instructions, supported application profiles, configuration examples, versioning rules, and maintenance responsibilities.

The CTO may approve technology-specific reference implementations that demonstrate compliance with this standard.

## 22. Review and Continuous Improvement

The CTO is responsible for maintaining this standard.

It must be reviewed:

- At least annually.
- Following significant CI/CD platform or infrastructure changes.
- Following material pipeline security incidents.
- When applicable standards or supply-chain security practices change.
- When repeated deployment failures indicate weaknesses in existing controls.
- When reusable infrastructure no longer meets project needs.

Lessons from build failures, deployment incidents, security assessments, pipeline performance, and developer experience should inform improvements.

Reusable components should be maintained as long-lived engineering assets, with controlled releases and clear ownership.

## 23. References

The following publications and frameworks inform this standard. Their inclusion does not imply formal adoption, certification, or compliance with every provision.

### Security and software supply-chain frameworks

- **NIST SP 800-218, Version 1.1 — Secure Software Development Framework (SSDF).** Establishes secure software development practices, including secure development environments, software component integrity, and release-related security activities.
- **OWASP CI/CD Security Cheat Sheet.** Provides practical guidance for securing CI/CD infrastructure, identities, secrets, dependencies, runners, artifacts, and pipeline execution.
- **OWASP Top 10 CI/CD Security Risks.** Identifies major CI/CD attack categories, including insufficient flow control, inadequate identity management, dependency-chain abuse, poisoned pipeline execution, credential hygiene, and artifact-integrity weaknesses.
- **SLSA — Supply-chain Levels for Software Artifacts.** Provides a framework for strengthening software build integrity and provenance.
- **in-toto Framework.** Provides mechanisms for describing and verifying software supply-chain steps and attestations.
- **OpenSSF Software Supply Chain Security guidance.** Provides practices and tools for improving open-source software supply-chain security.

### Engineering and operational guidance

- **DORA — DevOps Research and Assessment.** Provides research and delivery performance metrics for evaluating software delivery effectiveness and operational performance.
- **CIS Benchmarks.** Provides secure configuration recommendations for supported infrastructure and platform technologies where applicable.

The applicable editions, adoption status, and scope of external references must be maintained in `01-governance/standards-register.md`.

---

## 24. Approval

This document is a draft and does not become an authoritative mandatory standard until formally approved.

| Approval Role            | Name            | Decision | Date    |
| ------------------------ | --------------- | -------- | ------- |
| Chief Technology Officer | To be completed | Pending  | Pending |

**Document status:** Draft for Approval
