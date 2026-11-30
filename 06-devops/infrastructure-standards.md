# Infrastructure Standards

| Document Attribute      | Value                                                                                                                                                                                                                                                 |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Document ID**         | DI-DEV-INFRA-001                                                                                                                                                                                                                                      |
| **Title**               | Infrastructure Standards                                                                                                                                                                                                                              |
| **Owner**               | Chief Technology Officer (CTO)                                                                                                                                                                                                                        |
| **Approving Authority** | CTO                                                                                                                                                                                                                                                   |
| **Version**             | 1.0                                                                                                                                                                                                                                                   |
| **Status**              | Draft for Approval                                                                                                                                                                                                                                    |
| **Classification**      | Internal                                                                                                                                                                                                                                              |
| **Effective Date**      | Upon approval                                                                                                                                                                                                                                         |
| **Review Cycle**        | At least annually, and following material changes                                                                                                                                                                                                     |
| **Parent Policy**       | `01-governance/engineering-policy.md`                                                                                                                                                                                                                 |
| **Related Documents**   | `04-security/infrastructure-security.md`; `04-security/identity-and-access-management.md`; `06-devops/cicd-standards.md`; `06-devops/environment-management.md`; `06-devops/deployment-policy.md`; `07-production-operations/production-readiness.md` |

---

## 1. Purpose

This standard establishes the baseline requirements for designing, selecting, provisioning, configuring, securing, operating, and maintaining infrastructure supporting Durable Impact software systems.

Its objectives are to:

- Establish consistent infrastructure engineering practices across projects.
- Provide reusable infrastructure components and implementation-ready foundations for web applications and other software systems.
- Reduce duplicated infrastructure development and configuration effort.
- Improve security, reliability, scalability, maintainability, and operational visibility.
- Standardize infrastructure provisioning and management through automation where practical.
- Ensure infrastructure decisions are documented, reviewable, and proportionate to system requirements.
- Reduce dependence on undocumented manual configuration and individual technical knowledge.
- Support repeatable application deployment across different hosting platforms.

This document defines the standards and reusable capabilities Durable Impact intends to establish and maintain. It does not imply that every described module, template, or automation workflow has already been implemented.

## 2. Scope

This standard applies to infrastructure that Durable Impact develops, provisions, manages, or operates, including:

- Cloud infrastructure and hosting platforms.
- Virtual machines and compute instances.
- Application runtimes and managed application platforms.
- Container infrastructure and orchestration platforms.
- Network infrastructure and connectivity.
- Databases, storage, and data-processing infrastructure.
- DNS, TLS certificates, and traffic management.
- Messaging systems, queues, and background-processing infrastructure.
- Build and deployment infrastructure.
- Monitoring, logging, backup, and recovery infrastructure.
- Infrastructure-as-Code (IaC), provisioning scripts, and configuration-management assets.
- Third-party infrastructure services and managed platforms.

The requirements apply to new infrastructure and material changes to existing infrastructure.

Existing systems must be assessed and progressively aligned according to risk and feasibility. This standard does not require automatic replacement of functioning infrastructure solely to adopt a preferred technology or architecture.

## 3. Infrastructure Engineering Principles

Infrastructure decisions must follow these principles:

### 3.1 Business and Technical Alignment

Infrastructure must support documented business, functional, security, and operational requirements.

Technology selection must be justified by actual needs rather than popularity or unnecessary technical complexity.

### 3.2 Simplicity and Maintainability

Infrastructure should be as simple as reasonably possible while satisfying required reliability, security, and scalability objectives.

Projects should avoid introducing unnecessary servers, clusters, services, networks, databases, orchestration platforms, or infrastructure layers.

### 3.3 Automation and Repeatability

Infrastructure should be provisioned and managed through version-controlled automation wherever practical.

Manual configuration must not become the undocumented source of truth for important infrastructure.

### 3.4 Security by Design

Security must be incorporated into infrastructure architecture, provisioning, configuration, access, networking, monitoring, and maintenance.

### 3.5 Resilience and Recoverability

Infrastructure must be designed according to the system's availability requirements, failure impact, and recovery objectives.

### 3.6 Portability and Interoperability

Where practical, infrastructure definitions and application deployment processes should minimize unnecessary dependency on proprietary platform features.

Portability must be balanced against the benefits of managed services and the actual cost of abstraction.

### 3.7 Observability

Infrastructure must provide sufficient operational visibility to detect failures, abnormal resource consumption, security events, and capacity constraints.

### 3.8 Cost Awareness

Infrastructure must be proportionate to the system's workload, business value, operational requirements, and available resources.

Cost reduction must not undermine mandatory security, data protection, or recovery requirements.

## 4. Infrastructure Architecture and Selection

### 4.1 Technology Selection

Infrastructure technologies must be selected based on:

- Functional and non-functional requirements.
- Security and privacy requirements.
- Availability and recovery requirements.
- Expected workload and performance.
- Team expertise and operational capability.
- Integration requirements.
- Hosting and licensing costs.
- Vendor dependency and exit considerations.
- Maintenance and support requirements.
- Long-term suitability.

A technology must not be introduced solely because it is fashionable or because it is used by another project.

### 4.2 Hosting Models

Durable Impact may use:

- Managed application hosting platforms.
- Platform-as-a-Service (PaaS).
- Infrastructure-as-a-Service (IaaS).
- Container-based hosting.
- Virtual private servers.
- Managed cloud services.
- On-premises infrastructure.
- Hybrid infrastructure.

No single hosting model is mandatory for every project.

The selected model must provide sufficient control over the security, availability, performance, data protection, and operational requirements of the application.

### 4.3 Architecture Documentation

Infrastructure architecture must be documented at a level proportionate to system complexity and risk.

Relevant documentation should identify:

- Hosting model and infrastructure provider.
- Application runtime and compute resources.
- Network boundaries and external exposure.
- Databases and storage services.
- External dependencies and integrations.
- Identity and access mechanisms.
- Deployment and automation architecture.
- Monitoring and logging.
- Backup and recovery arrangements.
- Relevant infrastructure limitations and failure dependencies.

Material infrastructure decisions must follow the Architecture Approval Standard and, where appropriate, be recorded in an Architecture Decision Record.

## 5. Infrastructure Inventory and Ownership

All material infrastructure resources must have identifiable ownership.

An infrastructure inventory should capture, where applicable:

- Resource name and unique identifier.
- Associated application or service.
- Hosting provider and account or project.
- Environment.
- Resource type and purpose.
- Responsible owner.
- Region or location.
- Network exposure.
- Data sensitivity.
- Dependencies.
- Provisioning method or IaC repository.
- Operational status.
- Relevant backup and monitoring arrangements.
- Creation and decommissioning information.

Resources that store, process, or provide access to sensitive or critical data must be identifiable and appropriately protected.

Unmanaged, unauthorized, abandoned, or unidentified infrastructure must be investigated and addressed according to risk.

## 6. Compute and Application Runtime

### 6.1 Compute Selection

Compute resources must be selected according to application workload, expected traffic, performance, availability, and cost requirements.

Supported approaches may include:

- Managed application runtimes.
- Virtual machines.
- Containers.
- Serverless functions.
- Managed container platforms.
- Other suitable execution environments.

Projects should prefer managed infrastructure when it materially reduces operational complexity without introducing unacceptable security, reliability, or vendor risks.

### 6.2 Runtime Configuration

Runtime configurations must:

- Use supported and maintained runtime versions.
- Avoid unnecessary system packages and services.
- Apply secure configuration baselines.
- Separate environment-specific configuration from application code.
- Use appropriate resource limits and execution permissions.
- Support health and readiness checks where applicable.
- Provide sufficient operational logging.
- Be documented and reproducible.

Runtime versions and platform dependencies must be tracked and updated through controlled maintenance processes.

### 6.3 Resource Limits

Applications and services must have resource allocations appropriate to their expected workload.

Where supported, resource controls should cover:

- CPU.
- Memory.
- Storage.
- Process and connection limits.
- Network throughput.
- Request concurrency.
- Background job execution.

Resource limits should prevent one component from consuming disproportionate resources and destabilizing shared infrastructure.

### 6.4 High Availability

High-availability architecture must be introduced when justified by business continuity and availability requirements.

Possible mechanisms include:

- Multiple application instances.
- Health-based traffic routing.
- Redundant infrastructure components.
- Managed database availability features.
- Geographic or regional redundancy.
- Queue-based workload decoupling.

High availability must not be assumed merely because infrastructure is hosted in a cloud platform. Actual failure dependencies and recovery behavior must be understood.

## 7. Network Infrastructure

Network architecture must support secure communication while minimizing unnecessary exposure.

### 7.1 Network Design

Infrastructure networks should be designed around:

- Clearly defined network boundaries.
- Restricted inbound and outbound communication.
- Separation of public-facing and internal resources where appropriate.
- Controlled administrative access.
- Secure service-to-service communication.
- Documented external connectivity.
- Appropriate protection for sensitive infrastructure.

### 7.2 Public Exposure

Only services that require public accessibility should be exposed to the internet.

Administrative interfaces, databases, internal services, management endpoints, and infrastructure control interfaces must not be publicly accessible without a justified requirement and appropriate security controls.

Where public access is necessary, suitable protections must be applied, including authentication, authorization, network restrictions, rate limiting, and monitoring as appropriate.

### 7.3 Network Segmentation

Network segmentation should be used where it meaningfully reduces the impact of compromise or unauthorized access.

Possible segmentation boundaries include:

- Public application entry points.
- Application runtime components.
- Databases and data services.
- Administrative infrastructure.
- Build and deployment infrastructure.
- Monitoring and management systems.

Segmentation complexity must be proportionate to system risk and operational capacity.

### 7.4 Traffic Protection

Sensitive communications over untrusted networks must use appropriate transport protection.

TLS certificates and configurations must be maintained, and expired or invalid certificates must be addressed promptly.

Internal communication security must also be assessed where sensitive data or privileged operations are involved.

## 8. Database and Storage Infrastructure

Database and storage infrastructure must comply with `03-architecture/database-standards.md` and applicable security and data-protection requirements.

### 8.1 Database Infrastructure

Database infrastructure must:

- Use supported database versions.
- Restrict network and administrative access.
- Use dedicated identities and appropriately scoped permissions.
- Protect credentials and connection information.
- Provide backup and recovery mechanisms appropriate to risk.
- Support controlled schema and data migrations.
- Enable relevant monitoring and audit capabilities.
- Avoid unnecessary exposure to public networks.
- Document dependencies and recovery procedures.

Managed database services may be preferred when they provide appropriate security, maintenance, availability, and recovery capabilities.

### 8.2 Storage Infrastructure

Storage services must be selected and configured according to the type of data they hold and how that data is accessed.

Examples include:

- Relational and non-relational databases.
- Object storage.
- File storage.
- Block storage.
- Application-generated temporary storage.
- Backup storage.
- Log and archive storage.

Access permissions must be restricted to authorized users and services.

Public access must be disabled by default unless the storage resource is intentionally designed to serve public content and has been reviewed accordingly.

### 8.3 Storage Protection

Storage infrastructure must address:

- Data confidentiality and integrity.
- Encryption where appropriate to data sensitivity and risk.
- Access control.
- Backup and recovery.
- Retention and deletion.
- Storage capacity and performance.
- Data residency and contractual requirements where applicable.

Backup storage must be protected against unauthorized modification and deletion.

## 9. Container Infrastructure

Containers may be used to package and deploy applications where they provide a practical benefit.

They are not mandatory for every application.

Where containers are used, the following requirements apply.

### 9.1 Container Images

Container images must:

- Use trusted and maintained base images.
- Avoid unnecessary packages and utilities.
- Exclude credentials and sensitive configuration.
- Be scanned for known vulnerabilities according to risk.
- Be built through controlled processes.
- Be identifiable and traceable to their source.
- Be updated when relevant vulnerabilities or unsupported components are identified.

Projects should use specific image versions or immutable image digests for controlled deployments rather than relying exclusively on mutable tags such as `latest`.

### 9.2 Container Runtime

Container runtime configurations should:

- Run processes with the least privileges necessary.
- Avoid privileged execution unless explicitly justified.
- Restrict unnecessary capabilities.
- Use appropriate filesystem permissions.
- Avoid unnecessary host filesystem and socket access.
- Apply CPU and memory limits where supported.
- Restrict network access according to service requirements.
- Keep secrets outside container images.
- Provide appropriate health checks and logging.

### 9.3 Orchestration

Container orchestration platforms should only be introduced where the application complexity, deployment requirements, scaling needs, or operational model justify them.

Where orchestration is used, access control, workload isolation, network policy, secrets, resource limits, logging, monitoring, and cluster maintenance must be addressed.

A standalone container runtime or managed application platform may be more appropriate for smaller applications.

### 9.4 Container Security Reference

Container security should be informed by recognized guidance, including NIST SP 800-190 and applicable vendor security recommendations.

## 10. Infrastructure as Code

### 10.1 General Requirement

Infrastructure that can reasonably be represented as code should be managed through Infrastructure as Code or an equivalent controlled, repeatable configuration mechanism.

IaC may use declarative or imperative approaches depending on the infrastructure platform and use case.

Examples include:

- Terraform or OpenTofu.
- Cloud-provider infrastructure templates.
- Ansible.
- Container and orchestration manifests.
- Platform-specific deployment definitions.
- Version-controlled provisioning scripts.

No specific tool is mandatory across all projects.

### 10.2 IaC Standards

Infrastructure definitions must:

- Be stored in version control.
- Follow the applicable Git workflow.
- Be reviewed before material changes are applied.
- Use parameterized and reusable configurations where appropriate.
- Avoid embedding secrets.
- Apply least-privilege execution permissions.
- Support controlled environment-specific configuration.
- Include documentation for inputs, outputs, dependencies, and limitations.
- Be validated before application.
- Support traceability between changes and deployed infrastructure.

### 10.3 IaC State Management

Where an IaC tool maintains state, state files and associated metadata must be protected.

At minimum:

- State must not be publicly accessible.
- Access must be restricted to authorized identities.
- Sensitive state must receive appropriate protection.
- Concurrent state modifications must be controlled.
- State backups or recovery mechanisms must be available where required.
- State changes must be handled through the supported workflow of the selected tool.

State files must be treated as potentially sensitive even when configuration files contain no explicit credentials.

### 10.4 IaC Validation and Security

Infrastructure definitions should be assessed before deployment using appropriate validation mechanisms.

Depending on the technology, these may include:

- Syntax and formatting validation.
- Static analysis.
- Security misconfiguration scanning.
- Policy-as-code checks.
- Dependency and module checks.
- Secret detection.
- Container and image scanning.
- Plan or change review.

High-risk infrastructure changes must receive appropriate human review even when automated validation succeeds.

### 10.5 Infrastructure Drift

Actual infrastructure state should be periodically compared with its approved definition.

Unauthorized or unexplained differences must be investigated.

Where infrastructure is intentionally modified outside IaC, the approved configuration should be reconciled so that the documented state remains accurate.

## 11. Infrastructure Security Baseline

All infrastructure must comply with the applicable requirements in `04-security/infrastructure-security.md`.

The infrastructure baseline must address:

- Secure default configuration.
- Supported operating systems and runtimes.
- Removal or disabling of unnecessary services.
- Restricted administrative access.
- Secure authentication and authorization.
- Network exposure and segmentation.
- Secrets and key management.
- Security patching and vulnerability management.
- Logging and monitoring.
- Backup and recovery.
- Secure decommissioning.
- Third-party and supply-chain risks.

Security controls must be applied according to infrastructure purpose, system classification, exposure, and risk.

Where recognized configuration baselines are available, such as relevant CIS Benchmarks or vendor hardening guidance, they should be used as implementation references where appropriate.

Deviations must be assessed and documented when they materially affect security.

## 12. DNS, TLS, and Traffic Management

### 12.1 DNS

DNS infrastructure must be managed through authorized accounts and controlled configuration.

Projects must:

- Identify domain and DNS ownership.
- Restrict access to DNS management.
- Document critical records and dependencies.
- Avoid unauthorized or unexplained record changes.
- Protect domain registration and renewal processes.
- Remove obsolete records when no longer required.
- Apply appropriate DNS security mechanisms where justified.

DNS changes affecting production services must follow the applicable change and deployment controls.

### 12.2 TLS Certificates

Public-facing services that process or transmit sensitive information must use valid TLS protection.

Certificate management must include:

- Controlled issuance.
- Secure private-key handling.
- Renewal and expiration monitoring.
- Appropriate certificate deployment.
- Revocation or replacement when compromised.
- Verification that deployed certificates match intended service identities.

Automated certificate issuance and renewal should be used where supported and appropriate.

### 12.3 Traffic Management

Load balancers, reverse proxies, gateways, and other traffic-management components must be configured according to their purpose.

Where applicable, configurations should address:

- Secure protocol handling.
- Request size and timeout limits.
- Health-based routing.
- Access restrictions.
- Rate limiting.
- Relevant request logging.
- Protection of internal service endpoints.

## 13. Infrastructure Automation and Reusable Modules

Durable Impact shall progressively establish a shared infrastructure foundation that can be incorporated into applications and projects with minimal repeated implementation.

The objective is to provide practical, tested, reusable infrastructure capabilities rather than only documenting theoretical standards.

### 13.1 Shared Infrastructure Foundation

The shared foundation should provide reusable components for common application requirements.

| Infrastructure Capability | Expected Reusable Asset                                           |
| ------------------------- | ----------------------------------------------------------------- |
| Application hosting       | Standard runtime and application-hosting modules                  |
| Networking                | Network, routing, firewall, and access-control templates          |
| Database                  | Managed database provisioning and secure configuration modules    |
| Storage                   | Object and file storage provisioning modules                      |
| DNS and TLS               | Domain, DNS record, and certificate-management templates          |
| Containerization          | Standard Dockerfile patterns and container runtime configurations |
| Reverse proxy / gateway   | Reusable traffic-routing and secure proxy configurations          |
| Background processing     | Worker and scheduled-job infrastructure patterns                  |
| Monitoring                | Standard infrastructure metrics, alerts, and health checks        |
| Logging                   | Centralized log forwarding and structured logging integration     |
| Backup                    | Backup configuration and verification workflows                   |
| Secrets                   | Secure secret-injection and identity integration patterns         |
| IaC                       | Reusable modules, project structures, and validation workflows    |
| Cost management           | Resource tagging, usage visibility, and cleanup automation        |

These components should be designed to work independently where practical and be composable into complete application infrastructure.

### 13.2 Standard Application Infrastructure Profiles

The shared foundation should include reference profiles for common application architectures.

Examples:

**Profile A — Standard Web Application**

- Frontend hosting.
- Backend/API runtime where applicable.
- Database connection and provisioning.
- DNS and TLS.
- Environment configuration.
- Application health checks.
- Basic monitoring and logging.
- Deployment integration.

**Profile B — Containerized Web Application**

- Container image build and registry integration.
- Application runtime or container hosting.
- Environment configuration and secret injection.
- Network and ingress configuration.
- Database and storage integration.
- Health checks and resource limits.
- Monitoring and logging.
- Deployment and recovery integration.

**Profile C — Web Application with Background Processing**

- Frontend and API infrastructure.
- Background worker runtime.
- Queue or messaging service where required.
- Database and storage.
- Worker health and failure monitoring.
- Retry and dead-letter handling where supported.
- Deployment and configuration integration.

**Profile D — Higher-Criticality Application**

- Stronger environment and infrastructure isolation.
- Controlled administrative access.
- Enhanced monitoring and audit capabilities.
- Appropriate redundancy.
- Backup and recovery mechanisms.
- More rigorous infrastructure change review.
- Documented recovery and operational procedures.

These are reference patterns, not mandatory architectures. Projects must select and adapt the profile that best matches their requirements.

### 13.3 Reusable Module Requirements

Each reusable module should include:

- Clear purpose and supported use cases.
- Supported inputs and configuration variables.
- Outputs and resource dependencies.
- Security assumptions and permissions.
- Required prerequisites.
- Versioning and compatibility information.
- Usage documentation and examples.
- Validation and test procedures.
- Known limitations.
- Upgrade and migration considerations.

Modules must not conceal significant infrastructure behavior or create uncontrolled resources.

### 13.4 Starter Infrastructure for New Applications

Where practical, new web application starter templates should provide:

- A documented infrastructure directory structure.
- Environment configuration examples.
- Basic application hosting definitions.
- Database and storage integration patterns where applicable.
- Secure deployment configuration.
- CI/CD integration.
- Health-check and monitoring integration.
- Logging configuration.
- Infrastructure validation workflows.
- Deployment and recovery documentation.

The starter foundation should allow a project to supply its application-specific parameters and deploy a usable baseline without recreating every infrastructure component.

### 13.5 Reusable Asset Governance

Reusable infrastructure assets must be maintained as shared engineering components.

The CTO or delegated Infrastructure Owner shall oversee:

- Ownership and maintenance.
- Versioning and release management.
- Security review.
- Compatibility and testing.
- Documentation.
- Deprecation and replacement.
- Adoption guidance.

Projects may extend or replace reusable components where justified, but must continue to meet mandatory infrastructure requirements.

## 14. Infrastructure CI/CD Integration

Infrastructure changes must be integrated into controlled delivery processes.

Where practical, infrastructure pipelines should support:

1. Source control and change traceability.
2. Formatting and syntax validation.
3. Static analysis and security checks.
4. Dependency and module validation.
5. Infrastructure plan or equivalent change preview.
6. Human review and required authorization.
7. Controlled execution.
8. Post-deployment verification.
9. Evidence and audit-record generation.

Infrastructure pipelines must use dedicated identities and appropriately restricted permissions.

A pipeline that can modify production infrastructure must receive only the privileges required for its intended operations.

Production infrastructure changes must not be executed through unreviewed developer workstations or unrestricted personal credentials as the normal operating model.

Detailed pipeline requirements are defined in `06-devops/cicd-standards.md`.

## 15. Infrastructure Monitoring and Operational Management

Infrastructure must provide sufficient operational visibility to support its intended service level.

Monitoring should cover, where applicable:

- Compute utilization and availability.
- Memory and storage capacity.
- Network performance and connectivity.
- Database health and capacity.
- Application runtime status.
- Container and orchestration health.
- Queue and background-worker behavior.
- Certificate expiration.
- Backup execution and verification.
- Infrastructure changes and relevant access events.

Alerts must be meaningful, actionable, and routed to responsible personnel.

Infrastructure monitoring should distinguish between symptoms, underlying resource failures, and application-level failures where possible.

Detailed operational requirements are defined in `07-production-operations/monitoring.md` and `07-production-operations/logging-and-observability.md`.

## 16. Backup and Recovery Infrastructure

Infrastructure design must account for backup and recovery requirements.

Where applicable:

- Critical databases and storage must have defined backup arrangements.
- Backup storage must be protected against unauthorized access and modification.
- Backup schedules must reflect business recovery requirements.
- Restoration must be tested periodically according to risk.
- Backup failures must be detectable.
- Recovery dependencies must be documented.
- Backup and recovery arrangements must be reviewed following material infrastructure changes.

Replication and high availability must not be treated as substitutes for independent backups.

Specific recovery objectives, procedures, testing, and retention requirements are governed by `07-production-operations/backup-and-recovery.md` and `07-production-operations/disaster-recovery.md`.

## 17. Infrastructure Change Management

Infrastructure changes must be controlled according to their potential impact.

Examples of material changes include:

- Network architecture modifications.
- Database engine or configuration changes.
- Hosting platform migrations.
- Compute and runtime changes.
- Access-control and identity changes.
- DNS and TLS changes.
- Storage architecture changes.
- Security configuration changes.
- Infrastructure module upgrades.
- Backup and recovery changes.

Changes must be assessed for security, reliability, compatibility, availability, cost, and recovery implications.

Production infrastructure changes must follow the deployment and change-authorization requirements.

Emergency infrastructure changes may use an accelerated process where necessary to address an incident or urgent risk, but must be documented and reviewed retrospectively.

## 18. Third-party Infrastructure and Managed Services

Third-party infrastructure and managed services must be assessed according to their purpose, sensitivity, criticality, and contractual arrangements.

Assessment should consider:

- Provider reliability and service history.
- Security and privacy capabilities.
- Data location and processing.
- Access-control mechanisms.
- Backup and recovery responsibilities.
- Service availability and support.
- Integration and interoperability.
- Contractual obligations.
- Vendor dependency and exit options.
- Shared-responsibility boundaries.

Durable Impact must understand which security and operational responsibilities remain with the provider and which remain with the organization.

Provider claims, certifications, or compliance statements must not be treated as automatic evidence that the application's own implementation is secure or compliant.

## 19. Infrastructure Standards by Classification

The following establishes minimum expectations by project classification.

| Area           | Tier 1 — Standard                             | Tier 2 — Sensitive                                               | Tier 3 — Critical                                            |
| -------------- | --------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------ |
| Architecture   | Documented as appropriate                     | Formal architecture review                                       | Formal architecture approval and enhanced review             |
| Provisioning   | Repeatable process                            | IaC or equivalent controlled automation expected where practical | Reviewed and controlled automated provisioning               |
| Access         | Restricted access                             | Role-based and privileged access controls                        | Strict privileged access and enhanced auditability           |
| Network        | Appropriate exposure restrictions             | Stronger segmentation where justified                            | Strong isolation and controlled connectivity                 |
| Compute        | Supported runtime and configuration           | Hardened runtime and resource controls                           | Hardened and resilient runtime architecture                  |
| Data services  | Restricted access and appropriate backups     | Enhanced data protection and recovery                            | Strong data isolation, recovery, and integrity controls      |
| Monitoring     | Appropriate health monitoring                 | Security and operational monitoring                              | Enhanced monitoring and alerting                             |
| Change control | Controlled material changes                   | Formal review and traceability                                   | Enhanced review and explicit authorization where required    |
| Recovery       | Appropriate backup and restoration capability | Documented recovery procedures and testing                       | Defined recovery objectives and tested recovery arrangements |
| Evidence       | Relevant technical records                    | Formal configuration and approval records                        | Comprehensive infrastructure and operational evidence        |

The highest applicable risk classification determines the controls required. Additional controls may be necessary where specific infrastructure risks warrant them.

## 20. Roles and Responsibilities

| Role                             | Responsibility                                                                                                                               |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| CTO                              | Owns this standard, approves material infrastructure decisions according to classification, and oversees the shared infrastructure framework |
| Technical Lead / System Owner    | Defines infrastructure requirements, validates technical suitability, and ensures project compliance                                         |
| DevOps / Infrastructure Owner    | Designs, provisions, secures, automates, monitors, and maintains infrastructure                                                              |
| Developer                        | Follows infrastructure and deployment requirements and avoids unauthorized infrastructure changes                                            |
| Security Reviewer                | Assesses relevant infrastructure security risks and controls                                                                                 |
| Product / Business Owner         | Confirms business requirements, availability expectations, and operational constraints                                                       |
| External Infrastructure Provider | Delivers contracted infrastructure services and provides relevant operational and security information                                       |
| External Contributor             | Uses authorized infrastructure and follows applicable engineering and security requirements                                                  |

Responsibilities may be combined in a lean team, provided that accountability and required independent reviews are preserved.

## 21. Exceptions and Non-compliance

Exceptions must follow `01-governance/exception-management.md`.

An exception request must identify:

- The affected system and infrastructure component.
- The requirement that cannot be met.
- The technical or operational justification.
- The associated risks.
- Compensating controls.
- Responsible owner.
- Duration and remediation plan.

Exceptions must not authorize violations of applicable law, binding contractual obligations, or other non-waivable requirements.

Unapproved infrastructure, uncontrolled privileged access, exposed sensitive resources, unreviewed production changes, and undocumented critical infrastructure dependencies constitute non-compliance and must be assessed and addressed according to risk.

## 22. Evidence and Records

Projects must maintain evidence sufficient to demonstrate infrastructure governance and operational control.

Relevant records may include:

- Infrastructure architecture diagrams.
- Resource inventories.
- IaC repositories and reviewed changes.
- Infrastructure provisioning and deployment records.
- Security and configuration scan results.
- Access-control records.
- Network and exposure configurations.
- Container image and dependency assessment results.
- Backup and recovery evidence.
- Monitoring and alerting configuration.
- Infrastructure change approvals.
- Third-party service assessments.
- Approved exceptions and remediation records.

Evidence must be stored in appropriate controlled repositories and protected against unauthorized access or modification.

## 23. Review and Continuous Improvement

The CTO shall review this standard at least annually and following material changes in:

- Infrastructure architecture or hosting strategy.
- Security threats and relevant standards.
- Technology platforms and supported runtimes.
- Operational requirements.
- Third-party infrastructure dependencies.
- Reusable infrastructure capabilities.

Infrastructure incidents, audits, performance issues, deployment failures, and operational feedback should inform improvements to this standard and the shared infrastructure foundation.

## 24. Related Documents

This standard must be read alongside:

- `01-governance/engineering-policy.md`
- `01-governance/engineering-governance.md`
- `01-governance/project-classification.md`
- `01-governance/exception-management.md`
- `03-architecture/architecture-principles.md`
- `03-architecture/application-structure.md`
- `03-architecture/database-standards.md`
- `04-security/infrastructure-security.md`
- `04-security/identity-and-access-management.md`
- `04-security/vulnerability-management.md`
- `06-devops/git-workflow.md`
- `06-devops/cicd-standards.md`
- `06-devops/deployment-policy.md`
- `06-devops/environment-management.md`
- `07-production-operations/production-readiness.md`
- `07-production-operations/monitoring.md`
- `07-production-operations/backup-and-recovery.md`
- `07-production-operations/disaster-recovery.md`

## 25. Approval

This document becomes an authoritative Durable Impact engineering standard only after formal approval by the designated authority.

| Approval Field      | Record                   |
| ------------------- | ------------------------ |
| Approving Authority | Chief Technology Officer |
| Approved By         | Pending                  |
| Approval Date       | Pending                  |
| Effective Date      | Pending                  |
| Version             | 1.0                      |
| Status              | Draft for Approval       |
