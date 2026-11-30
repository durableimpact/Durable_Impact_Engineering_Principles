# Deployment Policy

| Document Attribute      | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Document ID**         | DI-DEV-DEP-001                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Title**               | Deployment Policy                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Document Owner**      | Chief Technology Officer (CTO)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Approving Authority** | Chief Technology Officer (CTO)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Version**             | 1.0                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Status**              | Draft for Approval                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Classification**      | Internal                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **Effective Date**      | Upon formal approval                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Review Cycle**        | At least annually, and following material changes to deployment architecture, engineering governance, or operational requirements                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Parent Policy**       | `01-governance/engineering-policy.md`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Related Documents**   | `01-governance/engineering-governance.md`, `01-governance/project-classification.md`, `01-governance/exception-management.md`, `02-development-lifecycle/release-management.md`, `03-architecture/architecture-principles.md`, `03-architecture/database-standards.md`, `04-security/infrastructure-security.md`, `04-security/identity-and-access-management.md`, `04-security/data-protection.md`, `05-quality-assurance/quality-gates.md`, `06-devops/git-workflow.md`, `06-devops/cicd-standards.md`, `06-devops/environment-management.md`, `06-devops/infrastructure-standards.md`, `07-production-operations/production-readiness.md`, `07-production-operations/monitoring.md`, `07-production-operations/backup-and-recovery.md`, `07-production-operations/incident-management.md` |

---

## 1. Purpose

This policy establishes the requirements governing deployment of software, application components, database changes, infrastructure configurations, and related technical assets across Durable Impact environments.

Deployment is a controlled engineering activity that introduces a software or configuration change into a target environment. It can affect service availability, data integrity, security, performance, and business continuity. Deployment activities must therefore be planned, authorized, executed, verified, and documented according to their associated risks.

The objectives of this policy are to:

- Establish consistent deployment practices across Durable Impact projects.
- Protect production environments against unauthorized or uncontrolled changes.
- Ensure that only verified and authorized software artifacts are deployed.
- Standardize deployment preparation, execution, verification, and recovery.
- Promote automated, repeatable, and auditable deployment processes.
- Provide reusable deployment infrastructure and procedures.
- Reduce service disruption and deployment-related incidents.
- Protect application data and infrastructure during changes.
- Ensure clear ownership of deployment decisions and operational outcomes.
- Support appropriate deployment strategies for different application architectures and risk levels.

Durable Impact shall favor controlled automation and reusable deployment components over undocumented, repetitive manual deployment procedures.

## 2. Scope

This policy applies to deployments involving:

- Web applications and frontend assets.
- Backend services, APIs, and application components.
- Mobile and desktop application releases where deployment is managed by Durable Impact.
- Database schemas, migrations, and data-processing components.
- Infrastructure and configuration changes.
- Container images and application packages.
- Server, cloud, and managed hosting environments.
- Third-party components and integrations where deployment is within Durable Impact's responsibility.
- Production hotfixes, security patches, and emergency changes.

It applies to new and existing systems, including legacy applications progressively brought under the engineering governance framework.

All internal personnel and external contributors involved in deployment activities must comply with the applicable requirements.

The depth of deployment controls must reflect the system's classification, deployment scope, operational impact, data sensitivity, and recovery requirements.

## 3. Relationship with Other Engineering Standards

This policy governs deployment execution and control. It does not replace the wider engineering lifecycle, release-management, or CI/CD standards.

The following distinctions apply:

| Document                                           | Primary responsibility                                                              |
| -------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `02-development-lifecycle/release-management.md`   | Governs release preparation, readiness, authorization, and release records.         |
| `05-quality-assurance/quality-gates.md`            | Defines the verification and approval gates that must be satisfied.                 |
| `06-devops/cicd-standards.md`                      | Defines CI/CD architecture, automation, artifact management, and pipeline security. |
| `06-devops/environment-management.md`              | Defines environment configuration, separation, and management.                      |
| `06-devops/infrastructure-standards.md`            | Defines infrastructure provisioning, configuration, and operational controls.       |
| `07-production-operations/production-readiness.md` | Defines readiness for operating a system in production.                             |
| `07-production-operations/backup-and-recovery.md`  | Defines backup, restoration, and recovery requirements.                             |
| `07-production-operations/incident-management.md`  | Governs incident response and coordination.                                         |

A deployment must satisfy all applicable requirements across these documents.

Where a deployment-specific requirement conflicts with a more specific security, quality, or governance requirement, the applicable authoritative requirement takes precedence.

## 4. Deployment Principles

All deployment activities must follow these principles:

1. **Authorization before execution:** Production changes require the applicable authorization before deployment begins.
2. **Verified artifacts:** Only identifiable artifacts that have satisfied applicable verification requirements may be deployed.
3. **Controlled change:** Deployment scope, timing, target environment, and expected impact must be understood.
4. **Automation by default:** Repeatable deployment tasks should use approved automation where practical.
5. **Least privilege:** Deployment identities and personnel must have only the permissions required for their responsibilities.
6. **Environment separation:** Production and non-production environments must have appropriate access and configuration boundaries.
7. **Artifact consistency:** The artifact verified during release preparation should be the artifact deployed to production.
8. **Small and reversible changes:** Deployments should be limited to a manageable scope, with recovery options appropriate to risk.
9. **Data protection:** Deployment activities must preserve confidentiality, integrity, and availability of application data.
10. **Observability:** Deployment outcomes must be verifiable through relevant logs, metrics, health checks, and operational signals.
11. **Accountability:** Every production deployment must have an identifiable owner and authorization record.
12. **Evidence:** Material deployment actions and decisions must be traceable.
13. **Continuous improvement:** Deployment failures and incidents must inform improvements to deployment procedures and automation.

## 5. Deployment Environments

### 5.1 Environment model

Projects should use logically separated environments appropriate to their architecture and risk.

Typical environments include:

| Environment              | Purpose                                                                        | Deployment expectations                                                                 |
| ------------------------ | ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------- |
| Development              | Supports implementation and developer verification.                            | Frequent deployment of development changes under appropriate access controls.           |
| Testing / QA             | Supports controlled functional, integration, regression, and security testing. | Deploy identifiable test candidates and maintain suitable test data and configuration.  |
| Staging / Pre-production | Provides a production-like environment for final verification.                 | Deploy release candidates using controlled procedures and representative configuration. |
| Production               | Delivers live services to users and business operations.                       | Deploy only authorized artifacts under applicable production controls.                  |

Not every application requires four physically independent environments. The required separation must reflect application architecture, data sensitivity, deployment risk, and available infrastructure.

Where environments share infrastructure, appropriate access, network, configuration, and data-isolation controls must be established.

### 5.2 Environment-specific configuration

Application artifacts should remain independent of environment-specific configuration wherever technically feasible.

Environment-specific configuration must:

- Be managed through approved configuration mechanisms.
- Be identifiable and controlled.
- Be protected against unauthorized modification.
- Be validated before deployment.
- Avoid embedding secrets in source code or build artifacts.
- Be available only to authorized deployment processes.
- Be documented sufficiently for maintenance and recovery.

A deployment must not unintentionally replace production configuration with development or staging values.

### 5.3 Environment access

Access to deployment environments must follow least-privilege principles.

Production access must be more restricted than development access, particularly for systems classified as Tier 2 or Tier 3.

Requirements include:

- Individual accountability for human access.
- Appropriate authentication and authorization.
- Controlled machine identities for automated deployments.
- Restricted administrative permissions.
- Periodic review of access rights.
- Prompt removal of obsolete access.
- Logging of relevant privileged activities.

Production access must not be shared through undocumented accounts or informal credential exchange.

## 6. Deployment Planning

### 6.1 Deployment scope

Every material deployment must have a defined scope.

The scope should identify:

- Application or system.
- Release or change identifier.
- Artifact or version to be deployed.
- Target environment.
- Components affected.
- Database or infrastructure changes.
- Dependencies and external integrations.
- Expected user or operational impact.
- Deployment owner.
- Required verification.
- Recovery approach.

Routine low-risk deployments may use a simplified record when the relevant information is already captured by the approved CI/CD and release-management systems.

### 6.2 Deployment risk assessment

Deployment planning must consider risks that may arise from the change or its execution.

Relevant considerations include:

- System classification.
- Service availability requirements.
- User impact and business criticality.
- Scope and complexity of the change.
- Data migration and integrity risks.
- Infrastructure and configuration changes.
- Dependency compatibility.
- Security implications.
- External service dependencies.
- Recovery feasibility.
- Deployment timing and operational capacity.

Higher-risk deployments require more detailed preparation and review.

A deployment involving a critical database migration or a change to authentication infrastructure, for example, requires more extensive risk consideration than a routine static frontend update.

### 6.3 Deployment timing

Deployment timing must consider operational impact and business needs.

For material or high-risk production changes, the responsible owner should consider:

- Expected user activity.
- Availability of technical support.
- Availability of required business stakeholders.
- Monitoring and incident-response coverage.
- External provider availability.
- Data-processing schedules.
- Maintenance windows or contractual commitments.

A deployment outside normal operating hours is not automatically safer. Timing must reflect the system's actual operational patterns and the ability to detect and respond to failures.

### 6.4 Deployment communication

Where a deployment may materially affect users, business operations, integrations, or service availability, relevant stakeholders must receive appropriate communication.

Communication may include:

- Planned deployment window.
- Expected service interruption or degradation.
- Affected functionality.
- Required user action.
- Known limitations.
- Completion or failure notification.

The level of communication must be proportionate to the expected impact and applicable contractual obligations.

## 7. Deployment Prerequisites

Before a production deployment, the responsible release owner must ensure that the following conditions are satisfied.

### 7.1 Release and verification

- The release scope is identified.
- Required quality gates have been passed.
- Required security verification has been completed.
- Blocking findings have been resolved or handled through an authorized process where permitted.
- Required code reviews and approvals are complete.
- The deployed artifact corresponds to the verified release candidate.
- Required release documentation is available.

### 7.2 Technical readiness

- Target environment and configuration are identified.
- Deployment dependencies are available.
- Database and infrastructure changes have been reviewed.
- Required credentials and deployment identities are available through approved mechanisms.
- Deployment procedures are documented and validated.
- Required monitoring and health checks are available.
- Deployment capacity and operational support are sufficient.

### 7.3 Recovery readiness

- An appropriate rollback or forward-recovery approach is defined.
- Relevant backups or recovery arrangements have been assessed.
- Data migration risks are understood.
- Recovery dependencies and responsibilities are clear.
- Required recovery procedures have been tested or otherwise validated to a degree proportionate to risk.

### 7.4 Authorization

- The applicable production authorization has been granted.
- The authorization is traceable to the release and target environment.
- Any conditions attached to authorization have been reviewed.
- No material change has invalidated the basis of approval.

If any mandatory prerequisite is not satisfied, the deployment must not proceed unless a valid exception or emergency authorization applies under the established governance framework.

## 8. Deployment Authorization

### 8.1 Separation of readiness and authorization

Deployment readiness and production authorization are distinct decisions.

Release readiness establishes that the release has satisfied the required technical, quality, security, and operational preparation.

Production authorization grants permission to introduce that release into the production environment.

A successful CI/CD pipeline, completed staging deployment, or positive technical assessment does not automatically authorize production deployment.

### 8.2 Authorization by classification

The established engineering governance model applies:

| Classification         | Production deployment authorization                                                                                       |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Tier 1 — Standard**  | Technical Lead or formally delegated release owner.                                                                       |
| **Tier 2 — Sensitive** | Technical Lead or delegated authority after required security and quality approvals. Material risks require CTO approval. |
| **Tier 3 — Critical**  | Explicit CTO authorization following technical, security, and operational readiness reviews.                              |

The authorization decision must be recorded in the approved release or change-management system.

### 8.3 Authorization scope

Authorization applies to the identified release, artifact, environment, and deployment scope.

If material changes occur after approval, including changes to the artifact, migration plan, target environment, or deployment procedure, the release owner must assess whether the existing authorization remains valid.

A materially different release must not be deployed under an approval that no longer accurately describes the change.

### 8.4 CTO authority

The CTO retains authority to:

- Block a production deployment presenting unacceptable risk.
- Require additional verification.
- Require a revised deployment or recovery plan.
- Escalate material risks to the relevant management authority.
- Suspend deployment privileges where necessary to protect systems.

No automated deployment rule or delegated authority may override a decision to block a release on unacceptable-risk grounds.

## 9. Deployment Methods and Strategies

Deployment strategy must be selected according to application architecture, infrastructure capability, availability requirements, and recovery risk.

### 9.1 Standard deployment

A standard deployment replaces or updates an existing application version using an approved deployment procedure.

It may be appropriate for systems where:

- The deployment is relatively small.
- Downtime is acceptable or sufficiently limited.
- The environment supports a controlled update.
- Recovery can be performed safely.
- The operational impact is understood.

The procedure must account for service interruption, compatibility, and verification.

### 9.2 Rolling deployment

A rolling deployment updates application instances progressively rather than replacing all instances simultaneously.

It may reduce service interruption and limit the impact of deployment failures.

The implementation must consider:

- Compatibility between old and new application versions.
- Shared database and cache behavior.
- Load balancing and traffic routing.
- Instance health.
- Deployment ordering.
- Capacity during transition.

Rolling deployment is unsuitable where temporary coexistence of application versions creates unacceptable data or behavioral inconsistency.

### 9.3 Blue-green deployment

Blue-green deployment maintains two production-capable environments or application versions.

The new version is prepared and verified separately before traffic is switched.

This approach can provide a relatively fast traffic reversal, but it requires suitable infrastructure capacity and careful handling of shared state, sessions, databases, and external integrations.

A traffic switch must be controlled and verified.

### 9.4 Canary deployment

A canary deployment introduces a new version to a limited and controlled portion of production traffic before broader rollout.

It may be used where:

- The application supports traffic segmentation.
- Relevant monitoring is available.
- The canary population is meaningful for the behavior being evaluated.
- The change can be isolated sufficiently to limit impact.
- A clear stop or recovery decision can be made.

Canary evaluation should use relevant service and application indicators, such as error rates, latency, resource utilization, and critical workflow behavior.

The canary's size and observation period must be appropriate to the system's traffic patterns and risks. No universal percentage or duration is imposed by this policy.

A failed canary must halt progression and trigger investigation or recovery.

### 9.5 Feature-flag-controlled deployment

Feature flags may separate software deployment from feature activation.

They can allow code to be deployed without immediately exposing new behavior to all users.

Feature flags must:

- Have identifiable owners.
- Have documented purpose and intended behavior.
- Be protected against unauthorized changes.
- Be evaluated for security and data-access implications.
- Have appropriate default behavior.
- Be reviewed and removed when no longer required.

Feature flags must not be used to conceal incomplete security controls or bypass required release authorization.

### 9.6 Maintenance-window deployment

Some systems require planned maintenance windows because of architecture, hosting limitations, data processing, or business requirements.

The deployment must include:

- Approved maintenance scope and timing.
- Stakeholder communication.
- Service interruption expectations.
- Data protection and recovery considerations.
- Verification and service restoration criteria.

Maintenance windows must not become a substitute for addressing avoidable deployment weaknesses.

### 9.7 Strategy selection

No deployment strategy is mandatory for every application.

The selected method must be documented where its operational impact or complexity justifies it. The choice must consider service availability, data integrity, compatibility, cost, and recovery feasibility.

## 10. Deployment Execution

### 10.1 Automated deployment

Approved CI/CD workflows should be used for repeatable deployments.

Automated deployment processes must:

- Target the intended environment explicitly.
- Use authorized identities.
- Retrieve configuration and secrets securely.
- Verify the intended artifact and version.
- Execute required pre-deployment checks.
- Record deployment execution and results.
- Perform required post-deployment checks.
- Fail safely when mandatory conditions are not satisfied.

Manual deployment may be used where automation is unavailable, unsuitable, or impractical, provided that the procedure is controlled, authorized, documented, and proportionate to risk.

### 10.2 Artifact verification

Before deployment, the responsible process must establish that the artifact is the intended release candidate.

Verification should include, where supported:

- Artifact name and version.
- Source revision or release identifier.
- Build execution reference.
- Artifact digest or equivalent integrity information.
- Associated verification results.
- Relevant provenance information.

Production deployment must not rely solely on an ambiguous mutable artifact label.

### 10.3 Build consistency

The artifact deployed to production should be the same artifact that passed the applicable release verification.

Rebuilding the application independently for production introduces avoidable uncertainty and should be avoided unless the delivery model requires it.

Where environment-specific behavior is necessary, configuration should be injected through approved mechanisms rather than altering the verified artifact.

### 10.4 Execution control

Deployment execution must be restricted to authorized personnel and automation identities.

Production deployment procedures must not:

- Expose credentials in commands, logs, or scripts.
- Use unauthorized personal accounts.
- Disable security controls without authorization.
- Modify unrelated production resources.
- Perform undocumented destructive operations.
- Bypass required verification or approval.

Material deviations from the approved deployment plan require reassessment before continuing.

## 11. Database and Data Migrations

Database changes require particular care because application rollback does not necessarily reverse data changes safely.

### 11.1 Migration preparation

Before deployment, database migrations must be assessed for:

- Schema compatibility.
- Data integrity.
- Referential constraints.
- Transaction behavior.
- Data transformation correctness.
- Potential data loss.
- Execution duration and locking impact.
- Application-version compatibility.
- Backup and recovery implications.

Destructive migrations require explicit review and an appropriate recovery strategy.

### 11.2 Backward-compatible changes

Where feasible, use staged migration approaches that allow old and new application versions to coexist safely.

For example:

1. Introduce compatible database structures.
2. Deploy application code that supports the required transition.
3. Migrate or backfill data.
4. Verify data consistency and application behavior.
5. Remove obsolete structures only after compatibility and recovery risks have been addressed.

This approach may be adapted to the database technology and application architecture.

### 11.3 Migration execution

Production migrations must:

- Be version-controlled.
- Have an identifiable execution owner or automation identity.
- Follow the approved release scope.
- Be executed through controlled procedures.
- Produce execution evidence.
- Be verified after execution.
- Have an appropriate failure and recovery approach.

Developers must not execute unrestricted production migrations through informal personal access.

### 11.4 Migration failure

If a migration fails:

- Stop further dependent deployment steps where appropriate.
- Determine whether partial changes were applied.
- Assess data integrity and application compatibility.
- Avoid blind retries where the migration may not be idempotent.
- Follow the documented recovery procedure.
- Escalate material data-integrity or availability risks.

Restoring an earlier database state may require backup restoration or a corrective forward migration rather than a simple rollback.

## 12. Configuration and Infrastructure Changes

### 12.1 Configuration changes

Configuration changes can materially affect application behavior and security.

They must be:

- Version-controlled or otherwise managed through an approved configuration process.
- Reviewed according to risk.
- Applied to the intended environment.
- Validated before or during deployment.
- Traceable to an authorized change.
- Recoverable where configuration rollback is necessary.

Sensitive configuration and secrets must be managed according to security and environment-management requirements.

### 12.2 Infrastructure changes

Infrastructure changes must follow the applicable architecture and infrastructure standards.

Where Infrastructure as Code is used:

- Changes must be reviewed.
- Proposed changes should be validated or planned before execution.
- Production application must be authorized.
- State and credentials must be protected.
- Execution results must be retained.
- Configuration drift and unexpected changes must be assessed.

Infrastructure changes that materially affect security boundaries, availability, or system architecture require appropriate technical and security review.

### 12.3 External services

Deployments that depend on external services must consider:

- API and contract compatibility.
- Credentials and service identities.
- Network and connectivity requirements.
- Provider availability.
- Rate limits and usage constraints.
- Data-sharing implications.
- Failure and recovery behavior.

External dependencies must not be assumed available merely because they worked in a development environment.

## 13. Post-Deployment Verification

### 13.1 Verification requirements

Every production deployment must receive appropriate post-deployment verification.

The scope depends on the nature and risk of the change.

Verification should include relevant checks such as:

- Application startup and health.
- Service and endpoint availability.
- Database connectivity.
- Critical business workflows.
- Authentication and authorization behavior.
- External integration connectivity.
- Error rates and relevant performance indicators.
- Correct deployed version or artifact identity.
- Monitoring and alerting functionality.

### 13.2 Verification failure

If post-deployment verification identifies a material failure:

- Stop further rollout where possible.
- Assess user and business impact.
- Notify the responsible technical and operational owners.
- Determine whether recovery, rollback, or forward correction is appropriate.
- Initiate incident management where required.
- Preserve relevant deployment and diagnostic evidence.

The release must not be marked successful solely because the deployment platform reported completion.

### 13.3 Operational acceptance

Deployment completion and operational acceptance are distinct.

G8 Operational Acceptance must establish that:

- The deployed system behaves as expected.
- Operational visibility is available.
- Ownership and escalation responsibilities are clear.
- Required handover information is available.
- Outstanding issues and risks are recorded.
- The system can be supported under its operational requirements.

For high-risk systems, operational acceptance may require additional verification or observation before the change is considered fully accepted.

## 14. Rollback and Forward Recovery

### 14.1 Recovery planning

Every material production deployment must have an appropriate recovery approach.

The approach must consider:

- Previous application artifacts.
- Configuration changes.
- Infrastructure modifications.
- Database migrations.
- External integrations.
- Data consistency.
- User sessions and in-flight transactions.
- Service availability and recovery objectives.

The recovery approach must be realistic for the actual architecture and state of the system.

### 14.2 Rollback

Rollback restores a previously known state or version.

It may be appropriate when:

- The previous version remains compatible with the current data and infrastructure.
- The change can be safely reversed.
- No irreversible data transformation has occurred.
- The previous version is available and identifiable.
- The recovery process has been validated.

Rollback must not be assumed safe simply because an earlier artifact exists.

### 14.3 Forward recovery

Forward recovery introduces a corrective change to restore acceptable system behavior without returning to the previous state.

It may be necessary where:

- Database migrations cannot safely be reversed.
- Data has already been transformed or processed.
- External systems have accepted irreversible changes.
- A previous application version is no longer compatible.
- Restoring the previous state would create greater risk.

The recovery decision must be based on data integrity, service continuity, and overall risk.

### 14.4 Recovery authorization

Recovery activities must follow the applicable incident, emergency change, and operational procedures.

Where immediate action is necessary to protect users, data, or service continuity, the emergency process may be used.

All recovery actions must be documented and reviewed after the incident.

## 15. Emergency Deployments and Hotfixes

Emergency deployments may be necessary to:

- Restore an unavailable or degraded service.
- Address an actively exploited vulnerability.
- Prevent material data loss or corruption.
- Correct a critical production defect.
- Prevent significant business or user harm.

Emergency deployment must be limited to the scope necessary to address the immediate issue.

The process must:

- Record the reason for urgency.
- Identify the affected system and change.
- Obtain the applicable emergency authorization.
- Preserve essential security and data-integrity controls.
- Use an identifiable artifact or controlled change.
- Perform available verification before deployment.
- Record deployment execution and outcome.
- Perform retrospective review and any deferred verification.
- Track outstanding remediation.

Emergency status does not create unrestricted authority to bypass engineering governance.

The detailed emergency release process is governed by `02-development-lifecycle/release-management.md` and `01-governance/exception-management.md`.

## 16. Deployment Evidence and Recordkeeping

Material deployment activities must produce records sufficient to establish what was deployed, where, when, by whom, under which authorization, and with what outcome.

Records should include, as applicable:

- Application and environment identity.
- Release or change identifier.
- Artifact version and integrity information.
- Source revision or build reference.
- Deployment owner and execution identity.
- Authorization record.
- Deployment start and completion information.
- Relevant configuration or migration changes.
- Verification results.
- Recovery actions, if any.
- Known issues and outstanding conditions.

Evidence should be retained in the approved CI/CD platform, release-management system, project repository, or other authorized recordkeeping system.

Access to deployment records must reflect their sensitivity.

Logs and records must not expose credentials, tokens, private keys, or unnecessary personal or confidential information.

Retention must follow applicable legal, contractual, security, and operational requirements rather than an arbitrary universal period.

## 17. Reusable Deployment Infrastructure

### 17.1 Central deployment foundation

Durable Impact should maintain reusable deployment components as part of its central DevOps foundation.

These components should enable projects to adopt consistent deployment practices without independently implementing common deployment mechanisms.

The reusable foundation should progressively provide:

| Component                           | Purpose                                                           |
| ----------------------------------- | ----------------------------------------------------------------- |
| Application deployment templates    | Standard deployment workflows for supported application profiles. |
| Environment configuration templates | Consistent and validated environment configuration.               |
| Artifact promotion workflows        | Controlled promotion of verified artifacts between environments.  |
| Deployment scripts and modules      | Reusable deployment and release operations.                       |
| Health-check components             | Standard application and service verification.                    |
| Smoke-test components               | Automated post-deployment checks for critical functionality.      |
| Database migration workflows        | Controlled execution and verification of database changes.        |
| Infrastructure deployment modules   | Reusable infrastructure provisioning and change execution.        |
| Approval integrations               | Enforce environment-specific authorization requirements.          |
| Recovery procedures                 | Reusable rollback or forward-recovery patterns where applicable.  |
| Deployment notification components  | Communicate deployment status and relevant outcomes.              |
| Deployment evidence collection      | Capture release, artifact, authorization, and execution records.  |

These components define the intended reusable capability; they do not imply that every component has already been implemented.

### 17.2 Supported deployment profiles

The central foundation should provide adaptable deployment patterns for relevant hosting models, including:

- Managed frontend hosting.
- Managed backend and application hosting.
- Virtual machines and conventional server environments.
- Container-based deployment.
- Cloud-managed application platforms.
- Static web application deployment.
- Applications using managed databases and external services.

Technology-specific implementations may differ, but must satisfy this policy's common deployment requirements.

### 17.3 Reusable component governance

Deployment templates and scripts must:

- Be version-controlled.
- Have clear ownership.
- Be reviewed before release.
- Document required inputs, permissions, and assumptions.
- Use secure defaults.
- Be tested in appropriate environments.
- Support controlled versioning and updates.
- Provide migration guidance for breaking changes.
- Avoid hardcoded credentials or environment-specific secrets.
- Be maintained as shared engineering assets.

Projects should use approved versions and avoid uncontrolled modifications to centrally managed deployment logic.

### 17.4 Project onboarding

A project adopting the deployment foundation should be able to:

1. Select the appropriate application and hosting profile.
2. Incorporate the approved deployment workflow.
3. Configure the target environments.
4. Connect authorized deployment identities.
5. Configure application-specific variables and secrets.
6. Define health checks and smoke tests.
7. Configure any required database or infrastructure migration steps.
8. Integrate production approval controls.
9. Validate deployment and recovery behavior in non-production.
10. Document project-specific deviations and limitations.

The goal is to make safe deployment the default path rather than requiring every team to design its own deployment infrastructure.

## 18. Responsibilities

Responsibilities must follow `01-governance/roles-and-responsibilities.md`.

### 18.1 CTO

The CTO:

- Owns this policy and approves material changes.
- Establishes deployment governance requirements.
- Retains production authorization for Tier 3 systems and other cases requiring CTO approval.
- May block deployments presenting unacceptable risk.
- Approves or delegates ownership of the reusable deployment foundation.
- Reviews material deployment incidents and systemic weaknesses.

### 18.2 Technical Lead or Project Technical Owner

The Technical Lead:

- Ensures deployment plans are technically appropriate.
- Confirms required verification and release prerequisites.
- Reviews deployment and recovery procedures.
- Ensures environment configuration is correct.
- Coordinates deployment evidence.
- Grants production authorization within delegated authority.
- Ensures material deployment risks are escalated.

### 18.3 Developers

Developers:

- Prepare application changes for controlled deployment.
- Maintain relevant deployment and migration scripts.
- Support verification and troubleshooting.
- Avoid unauthorized production changes.
- Protect application configuration and secrets.
- Document technical limitations and deployment dependencies.

### 18.4 DevOps or Infrastructure Owner

Where assigned, the DevOps or Infrastructure Owner:

- Maintains deployment automation and supporting infrastructure.
- Ensures deployment identities and permissions are appropriately controlled.
- Maintains environment configuration and deployment tooling.
- Supports artifact integrity and deployment traceability.
- Maintains reusable deployment components.
- Supports recovery and post-deployment verification.

### 18.5 Operational Owner

The Operational Owner:

- Confirms operational readiness requirements.
- Ensures monitoring and support arrangements are available.
- Reviews deployment impact on service operations.
- Coordinates operational verification and handover.
- Escalates incidents and unresolved operational risks.

A dedicated operations team is not required. Responsibilities may be combined where appropriate, provided ownership and required review independence are preserved.

## 19. Third-Party and External Deployment

External providers and contractors performing deployment activities must comply with applicable Durable Impact requirements.

Where external deployment services are used:

- Responsibility for deployment execution must be defined.
- Production access must be controlled.
- Deployment authorization must remain consistent with the established governance model.
- Artifacts and deployed versions must be traceable.
- Required verification evidence must be available.
- Relevant changes and deployment incidents must be reported.
- Recovery arrangements must be understood.
- Contractual and security obligations must be respected.

Where Durable Impact has limited direct control over a provider's deployment environment, appropriate assurance must be established through available technical evidence, contractual rights, and risk assessment.

External provider deployment completion does not automatically establish internal production authorization or operational acceptance.

## 20. Existing and Legacy Systems

Existing systems may use manual deployment procedures, provider-managed deployment, or other processes that differ from this standard.

They must not automatically be required to undergo a complete deployment redesign.

When such systems are materially changed or prepared for significant releases:

- Existing deployment procedures should be documented and assessed.
- Production access should be reviewed.
- Artifact and version identification should be established.
- Deployment authorization should be enforced.
- Relevant database and configuration risks should be assessed.
- Recovery procedures should be documented.
- Appropriate automation should be introduced progressively.

Where full automation is impractical, controlled manual procedures may remain in use, provided that the required authorization, security, verification, and evidence controls are satisfied.

## 21. Exceptions

Any deviation from mandatory deployment requirements must follow `01-governance/exception-management.md`.

An exception request must identify:

- The affected application and environment.
- The requirement that cannot be met.
- The reason for the deviation.
- The deployment and operational risks.
- Compensating controls.
- The responsible owner.
- The duration of the exception.
- The remediation or transition plan.

Exceptions must be approved by the appropriate authority before the deviation is treated as authorized.

An exception cannot waive applicable legal or contractual obligations or permit unacceptable risk.

## 22. Non-Compliance

Examples of non-compliance include:

- Deploying to production without the required authorization.
- Deploying an unverified or unidentified artifact.
- Modifying production systems through unauthorized access.
- Bypassing mandatory quality or security gates.
- Executing uncontrolled destructive database migrations.
- Exposing production credentials during deployment.
- Failing to maintain required deployment records.
- Using undocumented recovery procedures that introduce unacceptable risk.
- Circumventing environment protection or approval controls.
- Allowing external providers to deploy without appropriate access and authorization controls.

Non-compliance must be addressed through the applicable engineering governance, security governance, incident-management, and exception-management processes.

Material or repeated violations may result in additional restrictions, remediation requirements, suspension of deployment privileges, or escalation to the CTO and relevant management authority.

## 23. Review and Continuous Improvement

The CTO is responsible for maintaining this policy.

It must be reviewed:

- At least annually.
- Following material changes to deployment architecture or hosting platforms.
- Following significant deployment failures or production incidents.
- When changes to external standards or contractual requirements make revision necessary.
- When recurring deployment problems demonstrate weaknesses in existing procedures.
- When reusable deployment infrastructure requires material changes.

Deployment effectiveness may be evaluated through relevant indicators, including:

- Deployment success and failure rates.
- Change failure rate.
- Time required to restore service after deployment failures.
- Frequency of emergency deployments.
- Deployment-related incidents.
- Recovery procedure effectiveness.
- Frequency of unauthorized or manual production changes.
- Completeness of deployment evidence.
- Reusable deployment component adoption.

Metrics should support safer, more predictable delivery rather than encourage unnecessary deployment frequency or reduced verification.

## 24. References

The following standards and publications inform this policy. Their inclusion does not imply formal adoption, certification, or compliance with every provision.

### Security and engineering frameworks

- **NIST SP 800-218, Version 1.1 — Secure Software Development Framework (SSDF).** Provides secure software development practices relevant to protecting software release processes and reducing vulnerabilities in released software.
- **NIST SP 800-53, Revision 5 — Security and Privacy Controls for Information Systems and Organizations.** Provides a control framework with relevant requirements for configuration management, access control, change control, auditability, and system integrity.
- **SLSA — Supply-chain Levels for Software Artifacts.** Provides a framework for improving build integrity and artifact provenance.

### Operational and deployment guidance

- **Google Site Reliability Engineering — Reliable Product Launches.** Provides practical guidance on staged rollout, canary deployment, monitoring, and deployment risk reduction.
- **Google SRE Workbook — Canarying Releases.** Provides practical methods for evaluating staged deployments through representative traffic and relevant service indicators.
- **Google SRE — Release Engineering.** Provides guidance on automated, reproducible, and maintainable release processes.

Applicable editions and adoption status of external references must be maintained in `01-governance/standards-register.md`.

---

## 25. Approval

This document is a draft and does not become an authoritative mandatory policy until formally approved.

| Approval Role            | Name            | Decision | Date    |
| ------------------------ | --------------- | -------- | ------- |
| Chief Technology Officer | To be completed | Pending  | Pending |

**Document status:** Draft for Approval
