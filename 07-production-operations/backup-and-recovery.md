# Backup and Recovery Standard

| Field                   | Value                                                                                                                                                                 |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Document ID**         | DI-OPS-BKR-001                                                                                                                                                        |
| **Title**               | Backup and Recovery Standard                                                                                                                                          |
| **Document Owner**      | Chief Technology Officer (CTO)                                                                                                                                        |
| **Approving Authority** | CTO                                                                                                                                                                   |
| **Version**             | 1.0                                                                                                                                                                   |
| **Status**              | Draft for Approval                                                                                                                                                    |
| **Classification**      | Internal                                                                                                                                                              |
| **Review Cycle**        | At least annually, and following significant incidents, recovery tests, or material changes to the infrastructure                                                     |
| **Parent Policy**       | Engineering Policy                                                                                                                                                    |
| **Related Documents**   | Incident Management, Disaster Recovery, Production Readiness, Infrastructure Security, Data Protection, Database Standards, Deployment Policy, Environment Management |

---

## 1. Purpose

This standard establishes requirements for protecting application data and supporting systems through reliable backup, restoration, and recovery capabilities.

Its objectives are to:

- Prevent permanent data loss resulting from accidental deletion, corruption, system failures, cyberattacks, or infrastructure disruptions.
- Ensure that critical application data and configurations can be restored within business-accepted recovery objectives.
- Protect backups against unauthorized access, modification, deletion, and compromise.
- Establish consistent backup planning, execution, monitoring, retention, and restoration practices.
- Ensure that backups are tested and demonstrably recoverable rather than merely assumed to be usable.
- Provide reusable backup and recovery infrastructure that can be incorporated into applications without independently engineering every component.
- Integrate technical recovery with incident management, disaster recovery, and business continuity arrangements.

A backup capability shall be considered effective only when the organization has reasonable evidence that the required data can be restored and that the restored system can resume its intended operation.

## 2. Scope

This standard applies to information and technology assets under Durable Impact's responsibility, including:

- Application databases and persistent business data.
- File storage, object storage, and uploaded content.
- Application configuration and deployment-related assets.
- Source code and infrastructure-as-code repositories.
- Infrastructure configuration and system images where appropriate.
- Virtual machines, persistent volumes, and other recoverable infrastructure assets.
- Critical operational records and application-generated business data.
- Backup repositories and supporting backup infrastructure.
- Third-party services and SaaS platforms where Durable Impact has responsibility for, or contractual rights to obtain, recoverable data.

It applies to production systems and, where justified by risk or business need, non-production environments.

The depth and frequency of backup protection shall reflect system classification, data criticality, recovery requirements, and applicable legal or contractual obligations.

## 3. Backup and Recovery Principles

All backup and recovery implementations shall follow these principles:

1. **Recoverability:** Backups must be capable of restoring the required information and services.
2. **Business alignment:** Backup and recovery objectives must reflect actual business needs and operational dependencies.
3. **Consistency:** Backups must preserve data integrity and, where necessary, transactional consistency.
4. **Isolation:** Backup copies must be protected from compromise of the systems they are intended to recover.
5. **Confidentiality:** Backup information must receive protection appropriate to the sensitivity of the original data.
6. **Integrity:** Backup copies must be protected against unauthorized modification and corruption.
7. **Verification:** Backup execution and restoration must be verified through appropriate technical checks and recovery tests.
8. **Automation:** Routine backup operations should use repeatable, maintainable, and monitored automation.
9. **Proportionality:** Backup complexity and recovery investment must be appropriate to system criticality and risk.
10. **Accountability:** Each production system must have an identifiable owner responsible for its backup and recovery arrangements.

## 4. Terminology

### 4.1 Backup

A backup is a recoverable copy of data, application assets, or system information maintained separately from the primary operational copy for restoration purposes.

### 4.2 Restoration

Restoration is the process of retrieving and reconstituting data, configuration, or system components from a backup.

### 4.3 Recovery

Recovery is the broader process of returning an affected application, service, or business capability to an acceptable operating state.

Recovery may involve restoring backups, rebuilding infrastructure, redeploying applications, validating data, and reconnecting dependencies.

### 4.4 Recovery Point Objective (RPO)

RPO is the maximum acceptable period of data loss measured backward from a disruption.

It determines how far back in time recovered data may need to be available.

For example, an RPO of four hours means the recovery strategy should be capable of limiting data loss to no more than the agreed four-hour period under the defined recovery scenario.

### 4.5 Recovery Time Objective (RTO)

RTO is the target duration within which a system or service must be restored after a disruption.

It shall be defined in relation to the business impact and recovery strategy, not assumed from the technical speed of a backup tool.

### 4.6 Recovery Consistency

Recovery consistency refers to whether restored information represents a valid and coherent state across relevant data stores, transactions, files, and application components.

### 4.7 Point-in-Time Recovery

Point-in-time recovery allows a system or database to be restored to a selected point within an available recovery window, using suitable backups and transaction or change logs.

### 4.8 Replication

Replication maintains copies of data or systems across locations or environments, often to support availability or failover.

Replication is not, by itself, a backup because deletion, corruption, or malicious changes may propagate to replicated copies.

## 5. Backup Planning and Ownership

### 5.1 System Ownership

Every production system shall have an identified technical owner responsible for ensuring that appropriate backup and recovery arrangements are defined and maintained.

The owner shall ensure that:

- Relevant data and system assets are identified.
- Business recovery requirements are understood.
- Backup methods are selected appropriately.
- Backup schedules and retention requirements are documented.
- Backup execution is monitored.
- Restoration procedures are available.
- Recovery tests are performed at a level appropriate to risk.
- Backup failures and recovery gaps are escalated.

Backup responsibilities may be delegated to infrastructure teams or service providers, but internal accountability shall remain assigned.

### 5.2 Backup Scope

The backup scope shall be based on an inventory of recoverable assets and their importance.

Depending on the system, this may include:

- Primary application databases.
- Database transaction logs or equivalent change records.
- Uploaded documents, images, and media.
- Object and file storage.
- Critical application-generated files.
- Configuration required to rebuild services.
- Infrastructure-as-code and deployment definitions.
- Application source code and required build assets.
- Certificates, keys, and other recovery-critical material, handled through appropriate secure key-management arrangements.
- Critical business and operational records.

Not every system component needs to be backed up in the same manner. Stateless application instances, for example, may be rebuilt from trusted source code and infrastructure definitions rather than restored as full machine images.

The backup plan shall distinguish between:

- Data that must be restored.
- Infrastructure that can be recreated.
- Software that can be redeployed.
- Configuration that must be recovered.
- External dependencies that must be re-established.

### 5.3 Business Recovery Requirements

Backup and recovery planning shall consider the business impact of losing or disrupting the system.

For systems with material business importance, the system owner shall establish or obtain agreement on:

- Required recovery point objective.
- Required recovery time objective.
- Maximum tolerable disruption or downtime, where defined by the business.
- Priority of the system relative to other dependencies.
- Critical data and processing requirements.
- Acceptable recovery alternatives.
- Relevant legal, contractual, and regulatory requirements.

These objectives shall be documented and approved by the appropriate business and technical authorities.

Technical feasibility shall be assessed before recovery objectives are accepted. A target that cannot be achieved by the available infrastructure, provider capabilities, staffing, or budget shall not be represented as an assured capability.

## 6. Backup Strategy and Methods

### 6.1 Backup Method Selection

The backup method shall reflect the nature of the asset, recovery objectives, platform capabilities, and operational risk.

Suitable methods may include:

| Method                                  | Description                                                          | Typical Use                                                 |
| --------------------------------------- | -------------------------------------------------------------------- | ----------------------------------------------------------- |
| Full Backup                             | Copies the complete selected data set.                               | Baseline backups and periodic complete recovery points.     |
| Incremental Backup                      | Copies changes since a previous backup.                              | Reducing storage and transfer requirements.                 |
| Differential Backup                     | Copies changes since the last full backup.                           | Balancing recovery complexity and backup volume.            |
| Database-Native Backup                  | Uses database-supported backup and recovery mechanisms.              | Relational and non-relational databases.                    |
| Transaction Log Backup                  | Captures database transaction or change logs.                        | Point-in-time recovery where supported.                     |
| Snapshot                                | Captures a point-in-time representation of storage or a system.      | Rapid restoration of supported storage or infrastructure.   |
| File/Object Versioning                  | Maintains recoverable versions of files or objects.                  | Recovering from accidental overwrites or deletions.         |
| System Image                            | Captures a system or machine image.                                  | Rebuilding supported infrastructure or system environments. |
| Configuration and Infrastructure Backup | Preserves deployment, infrastructure, and configuration definitions. | Reconstructing environments and services.                   |

The selected method shall be documented with its recovery assumptions and limitations.

### 6.2 Backup Frequency

Backup frequency shall be determined by the approved RPO, rate of data change, system criticality, technical capabilities, and recovery requirements.

A system with a strict recovery point objective may require continuous data protection, transaction-log shipping, frequent snapshots, or another mechanism beyond periodic full backups.

A system with less demanding recovery needs may use less frequent backups.

No single backup frequency is mandated for all systems.

The chosen schedule must provide sufficient recovery points to satisfy the agreed objectives under the intended recovery scenarios.

### 6.3 Backup Types and Coverage

The backup strategy should consider the following:

- Full or baseline backups.
- Incremental or differential backups where appropriate.
- Database-native recovery mechanisms.
- Transaction-log or point-in-time recovery where supported.
- File and object versioning where useful.
- Infrastructure and configuration recovery.
- Separate protection for critical operational and business records.

The selected combination shall be evaluated for recovery complexity, dependencies, integrity, and operational suitability.

### 6.4 Database Backup Requirements

Database backup strategies shall comply with `03-architecture/database-standards.md` and the capabilities of the selected database technology.

They shall address:

- Schema and data recovery.
- Transaction consistency.
- Database-native backup mechanisms.
- Point-in-time recovery where required and supported.
- Transaction-log or equivalent change-log protection.
- Referential and relational integrity.
- Recovery of indexes, constraints, and database objects where necessary.
- Database version and compatibility considerations.
- Encryption and access restrictions.
- Backup restoration into a controlled environment.

For applications that use multiple databases or separate data stores, the recovery procedure shall account for consistency between them.

A database backup that restores successfully but leaves related application data inconsistent shall not be considered a complete recovery.

### 6.5 Application File and Object Storage

Persistent files and object storage shall be included in the backup strategy where they contain business or operational information that cannot be recreated reliably.

The strategy may use:

- Object versioning.
- Replication to an independent recovery location.
- Periodic object backups or exports.
- Storage snapshots.
- Provider-supported recovery capabilities.

The selected mechanism shall account for accidental deletion, overwrite, unauthorized modification, and malicious deletion.

Application metadata and database references associated with files shall be recoverable in a consistent manner.

### 6.6 Application and Infrastructure Recovery Assets

Systems shall maintain the assets needed to rebuild or redeploy application and infrastructure components.

These may include:

- Source code repositories.
- Infrastructure-as-code definitions.
- Deployment workflows.
- Application configuration templates.
- Container images or reproducible build instructions.
- Dependency and package manifests.
- Database migration history.
- System configuration and provisioning definitions.
- Required licensing and deployment information.

Where practical, application and infrastructure recovery should use version-controlled, reproducible definitions rather than relying exclusively on machine-level backups.

Secrets and cryptographic keys shall not be copied into ordinary backup archives without appropriate protection and authorization. Recovery procedures must nevertheless account for the secure availability and restoration of required secrets and keys.

## 7. Backup Isolation and Protection

### 7.1 Separation from Production

Backup copies shall be protected against compromise or failure of the primary production environment.

Where risk justifies it, backups should use a separate account, storage boundary, administrative domain, or recovery environment.

Production administrators should not automatically have unrestricted authority to delete or modify all backup copies.

The level of separation shall reflect the threat model, system classification, and available infrastructure.

### 7.2 Offline and Immutable Copies

For critical or sensitive systems, the backup strategy shall consider maintaining offline, isolated, or immutable backup copies.

These measures reduce the risk that ransomware, compromised credentials, or malicious administrators can destroy both primary data and its recovery copies.

Immutable storage shall use appropriate retention locks or equivalent protections where supported and justified.

Immutability must be configured carefully to avoid unauthorized retention, uncontrolled costs, or inability to comply with lawful deletion requirements.

### 7.3 Encryption

Backups containing confidential, personal, financial, authentication, or otherwise sensitive information shall be protected using appropriate encryption.

Encryption shall cover storage and, where applicable, transmission between the source and backup destination.

Key management shall address:

- Authorized key access.
- Secure key storage.
- Key rotation where appropriate.
- Recovery access to required keys.
- Separation of key-management permissions from ordinary backup administration.
- Protection against accidental loss or unauthorized destruction of keys.

A backup that cannot be decrypted during recovery is not a usable backup.

### 7.4 Access Control

Access to backup systems and repositories shall follow least-privilege principles.

Controls should include:

- Unique identities for backup services and administrators.
- Scoped permissions.
- Strong authentication and privileged-access protection.
- Restricted backup deletion and retention changes.
- Logging of administrative and destructive operations.
- Periodic access review.
- Separation of duties where justified by risk.

Service identities used for backups shall have only the permissions necessary to perform their assigned tasks.

### 7.5 Integrity Protection

Backup repositories and backup workflows shall use appropriate mechanisms to detect corruption or unauthorized modification.

These may include:

- Checksums or cryptographic hashes.
- Storage integrity verification.
- Backup validation reports.
- Repository integrity checks.
- Immutable or versioned storage.
- Audit records for backup administration.

Integrity verification shall be incorporated into the backup and restoration process where technically supported.

### 7.6 Backup Location and Geographic Considerations

Backup locations shall be selected based on recovery requirements, infrastructure dependencies, data-protection obligations, and geographic risk.

For systems where a regional outage or site-level disruption could affect both production and backups, an appropriately independent recovery location should be considered.

Cross-border backup storage and transfers shall comply with applicable legal, regulatory, contractual, and data-protection requirements.

## 8. Retention and Lifecycle Management

### 8.1 Retention Requirements

Backup retention shall be defined according to:

- Legal and regulatory obligations.
- Contractual commitments.
- Business recovery requirements.
- Data classification and sensitivity.
- Security investigation needs.
- Operational and historical recovery requirements.
- Storage costs and technical constraints.

No universal retention duration is imposed by this standard.

The system owner shall ensure that retention requirements are documented and implemented.

### 8.2 Retention Policy Design

A backup retention policy may define different retention periods for:

- Frequent operational recovery points.
- Daily or equivalent backups.
- Weekly or equivalent backups.
- Monthly or periodic archives.
- Long-term business or compliance records.
- Special recovery copies retained for approved purposes.

These categories are examples, not mandatory schedules.

Retention shall provide sufficient recovery history without creating unnecessary data accumulation.

### 8.3 Secure Deletion

Expired backups shall be disposed of using methods appropriate to the storage technology and data sensitivity.

Deletion processes shall account for:

- Backup copies and replicas.
- Version histories.
- Immutable retention locks.
- Encryption keys and cryptographic erasure where applicable.
- Provider-specific deletion behavior.
- Legal holds and preservation requirements.

Deletion shall not be performed in a manner that unintentionally destroys recovery copies still required by an approved retention or investigation obligation.

### 8.4 Legal Holds and Investigations

Where a backup may contain evidence relevant to an incident, investigation, dispute, or legal obligation, ordinary deletion schedules may need to be suspended.

Preservation decisions shall be coordinated with the appropriate authorized legal, security, and business authorities.

## 9. Backup Execution and Monitoring

### 9.1 Automated Backup Execution

Backup operations should be automated wherever practical.

Automation shall use documented schedules, configuration, service identities, and recovery destinations.

Manual backup operations may be used where justified, but shall be documented and verified.

### 9.2 Backup Job Monitoring

Backup operations shall be monitored to identify:

- Successful completion.
- Failed or incomplete backups.
- Missed backup schedules.
- Abnormal execution duration.
- Storage capacity issues.
- Integrity-check failures.
- Repository or destination unavailability.
- Encryption or authentication failures.
- Retention and lifecycle-policy errors.

A backup job reporting success shall not, by itself, prove that the resulting data is recoverable.

### 9.3 Failure Handling

Backup failures affecting required recovery points shall be investigated and resolved according to their risk.

The responsible owner shall assess:

- Whether the latest valid recovery point remains available.
- Whether the approved RPO is at risk.
- Whether an alternative backup method is required.
- Whether temporary compensating measures are necessary.
- Whether the issue requires incident escalation.

Repeated or unresolved backup failures shall be escalated to the CTO or delegated authority according to their impact.

### 9.4 Capacity and Resource Management

Backup infrastructure shall be monitored for capacity and performance constraints.

Backup operations shall be designed to avoid unacceptable impact on production workloads.

Storage consumption, transfer volumes, processing overhead, and provider costs should be reviewed periodically.

## 10. Restoration and Recovery Procedures

### 10.1 General Requirements

Every production system shall have a documented recovery procedure appropriate to its classification and complexity.

The procedure shall describe how to restore required data and services from available recovery sources.

It shall identify:

- Recovery prerequisites.
- Authorized recovery personnel.
- Backup sources and locations.
- Required credentials and encryption keys.
- Restoration sequence.
- Dependency requirements.
- Data integrity checks.
- Application and infrastructure redeployment steps.
- Post-restoration validation.
- Escalation and communication procedures.

### 10.2 Recovery Authorization

Restoration activities shall be performed by authorized personnel.

Recovery decisions involving data overwrite, irreversible restoration, or significant business impact shall receive appropriate authorization.

Where a recovery is initiated during a declared incident, the decision authority shall follow `incident-management.md`.

### 10.3 Recovery Environment

Where possible, restoration should first be performed in an isolated or controlled environment.

This is particularly important when:

- Ransomware or malware is suspected.
- Data integrity is uncertain.
- A backup may contain compromised software or configuration.
- The recovery source has not been validated.
- Restoring directly to production could overwrite valid data.

A restored system shall not be connected to production or exposed to users until the responsible authority has established that it is sufficiently trustworthy and functional.

### 10.4 Recovery Sequence

The recovery sequence shall account for dependencies between infrastructure, applications, databases, and external services.

A typical recovery sequence may include:

1. Confirm the incident scope and recovery objective.
2. Establish a trusted recovery environment.
3. Verify the selected backup and required recovery materials.
4. Rebuild or prepare infrastructure.
5. Restore databases and persistent storage.
6. Apply transaction logs or other changes needed to reach the selected recovery point.
7. Deploy application components and configuration.
8. Re-establish required secrets, identities, and external integrations.
9. Validate data integrity and application functionality.
10. Verify security controls and operational monitoring.
11. Obtain authorization to resume normal service.
12. Record recovery results and outstanding limitations.

The actual sequence shall be adapted to the system architecture.

### 10.5 Data Integrity Verification

Restored data shall be validated before normal operation resumes.

Depending on the application, verification may include:

- Database consistency checks.
- Referential integrity validation.
- Transaction reconciliation.
- File and object integrity checks.
- Record-count comparisons.
- Application-level validation.
- Business-process verification.
- Checks for missing or duplicated transactions.
- Confirmation that required migration and schema versions are compatible.

For financial, transactional, or otherwise critical systems, appropriate reconciliation with authoritative business records shall be performed.

### 10.6 Recovery Completion

Recovery shall be considered complete only when the system has reached an acceptable operating state.

The responsible technical owner shall confirm that:

- Required services are available.
- Recovered data is sufficiently complete and consistent.
- Security controls are functioning.
- Critical dependencies are operational.
- Relevant monitoring and alerting are active.
- Known limitations are documented.
- Required business validation has been obtained.

Production authorization and operational acceptance shall follow the applicable release and production-readiness governance.

## 11. Recovery Objectives and Testing

### 11.1 Recovery Objective Validation

RPO and RTO shall be reviewed against the actual capabilities of the backup and recovery architecture.

For each relevant production system, the owner should be able to explain:

- Which recovery points are available.
- The maximum expected data loss under the selected recovery scenario.
- The steps and dependencies required for restoration.
- The estimated time required to restore service.
- The assumptions and limitations affecting those estimates.

RTO shall include relevant preparation, infrastructure provisioning, data restoration, validation, and service reactivation activities—not merely the time required for a backup tool to copy data.

### 11.2 Restoration Testing

Backups shall be tested through actual restoration exercises.

Testing should verify:

- The backup can be accessed.
- Required decryption keys are available.
- Data can be restored.
- Restored data is internally consistent.
- Applications can use the restored data.
- Required configurations and dependencies can be recovered.
- The recovery procedure is sufficiently complete.
- The resulting recovery point and duration are consistent with approved objectives.

A backup dashboard or successful job notification is not a substitute for restoration testing.

### 11.3 Testing Frequency

Restoration testing shall be scheduled according to system criticality, backup change frequency, risk, and recovery requirements.

Critical systems shall receive more comprehensive and frequent recovery verification than low-impact systems.

Testing shall also be triggered when material changes occur in:

- Database technology or schema.
- Backup architecture or storage provider.
- Encryption or key-management arrangements.
- Infrastructure or deployment architecture.
- Recovery procedures.
- Critical external dependencies.

### 11.4 Test Environments and Safety

Restoration tests should use isolated test environments where practical.

Test procedures shall avoid:

- Overwriting production data.
- Sending unintended notifications or transactions.
- Exposing restored personal or confidential data.
- Triggering unintended external integrations.
- Compromising production infrastructure.

Test data shall remain subject to applicable data-protection requirements.

### 11.5 Test Evidence

Each significant restoration test shall record:

- System and recovery scope.
- Test date and responsible personnel.
- Backup source and recovery point.
- Restoration procedure used.
- Integrity and functional verification results.
- Actual recovery duration.
- Observed data loss, if any.
- Deviations from approved recovery objectives.
- Problems encountered.
- Corrective actions and owners.

Failed restoration tests shall be treated as recovery weaknesses requiring remediation, not as successful exercises merely because the procedure was attempted.

## 12. Cloud, Managed Services, and Third-Party Responsibilities

### 12.1 Shared Responsibility

Where infrastructure, databases, storage, or applications are provided by third parties, backup responsibility shall be determined from the actual service arrangement.

The organization shall not assume that a provider's standard service automatically provides sufficient backup, retention, point-in-time recovery, or restoration guarantees.

### 12.2 Provider Assessment

The system owner shall assess relevant provider capabilities, including:

- Backup availability and scope.
- Retention and deletion behavior.
- Restoration mechanisms.
- Geographic storage and recovery options.
- Access control and encryption.
- Backup isolation and immutability.
- Recovery service commitments.
- Data export and portability.
- Provider incident notification and support.
- Contractual responsibilities and limitations.

### 12.3 Independent Recovery Capability

Where provider-native backup capabilities are insufficient for the system's risk or recovery objectives, an independent backup or export mechanism shall be considered.

This may include:

- Scheduled exports.
- Separate backup storage.
- Independent object storage copies.
- Database-native backups outside the primary service boundary.
- Infrastructure and configuration reconstruction assets.

The appropriate design shall balance resilience, cost, data protection, and operational complexity.

### 12.4 SaaS Applications

For business-critical SaaS applications, the organization shall assess whether provider-native retention and recovery capabilities are sufficient.

Where data loss or provider failure would create unacceptable impact, independent export or backup arrangements should be established where technically and contractually feasible.

## 13. Security and Privacy Requirements

Backup and recovery operations shall comply with:

- `04-security/data-protection.md`
- `04-security/infrastructure-security.md`
- `04-security/identity-and-access-management.md`
- `04-security/security-governance.md`

Specific requirements include:

- Backups shall inherit appropriate data classification and protection requirements from their source information.
- Backup repositories shall not be publicly accessible unless a specific architecture has been reviewed and explicitly authorized.
- Credentials and cryptographic keys shall be protected separately from ordinary backup data.
- Backup administration shall be restricted and auditable.
- Production data restored into non-production environments shall remain protected under applicable data-protection requirements.
- Sensitive backup copies shall not be shared through unauthorized channels.
- Backup storage and cross-border transfers shall comply with applicable legal and contractual obligations.
- Recovery procedures shall account for compromised credentials and potentially malicious backup content.

## 14. Incident and Disaster Recovery Integration

Backup and recovery activities shall integrate with the incident and disaster recovery processes.

### 14.1 Incident Response

During an incident, backup availability and integrity shall be assessed before restoration.

Where compromise is suspected, the response team shall consider whether backups may also have been affected.

Restoration shall use recovery sources that have been verified as sufficiently trustworthy.

### 14.2 Disaster Recovery

Backup and recovery provide essential capabilities for disaster recovery but do not constitute a complete disaster recovery strategy.

Disaster recovery may additionally require:

- Alternative infrastructure or hosting.
- Network and DNS recovery.
- Identity and access recovery.
- Application redeployment.
- External provider coordination.
- Business continuity arrangements.
- Recovery prioritization and coordinated service restoration.

Detailed disaster recovery planning is governed by `07-production-operations/disaster-recovery.md`.

## 15. Reusable Backup and Recovery Infrastructure

Durable Impact shall progressively establish reusable backup and recovery foundations that can be incorporated into new and existing applications.

The objective is to provide tested implementation patterns, templates, configuration, and automation rather than requiring each project to independently build backup and recovery mechanisms.

These capabilities are intended shared infrastructure assets. Their availability and maturity shall be tracked rather than assumed.

### 15.1 Standard Backup Profiles

Reusable backup profiles should be developed for common application architectures.

| Component           | Reusable Backup Foundation                                                                                                                  |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Relational Database | Database-native backup configuration, transaction-log or point-in-time recovery where supported, integrity checks, and restoration scripts. |
| NoSQL Database      | Provider- or engine-supported backup configuration, consistency controls, export mechanisms, and restore procedures.                        |
| File/Object Storage | Versioning, retention policies, independent copies, and recovery configuration.                                                             |
| Backend/API         | Recovery configuration, deployment assets, required persistent files, and application reconstruction instructions.                          |
| Background Workers  | Job-state recovery where required, queue configuration, and safe reprocessing procedures.                                                   |
| Infrastructure      | Version-controlled infrastructure-as-code, configuration templates, and reproducible provisioning workflows.                                |
| Secrets and Keys    | Secure key-management and credential-recovery procedures.                                                                                   |

Profiles shall be adapted to the selected technology and system classification.

### 15.2 Database Backup Modules

Reusable database modules should provide, where appropriate:

- Backup schedule configuration.
- Database-specific backup commands or provider integrations.
- Secure destination configuration.
- Encryption settings.
- Retention and lifecycle policies.
- Transaction-log or point-in-time recovery configuration.
- Backup integrity checks.
- Restoration scripts.
- Recovery documentation.
- Job status and failure reporting.

Modules shall not assume that database engines share identical backup and restoration behavior.

### 15.3 Object and File Storage Modules

Reusable storage configurations should support:

- Versioning where appropriate.
- Lifecycle and retention rules.
- Independent backup destinations.
- Restricted backup deletion.
- Encryption.
- Integrity verification.
- Recovery and export procedures.

### 15.4 Backup Orchestration

Where appropriate, shared automation should support:

- Scheduled execution.
- Dependency-aware backup ordering.
- Job status reporting.
- Retry and failure handling.
- Backup verification.
- Retention enforcement.
- Storage capacity checks.
- Notifications and escalation.
- Recovery-point inventory.

Backup orchestration shall not silently treat partial or failed backups as valid recovery points.

### 15.5 Recovery Automation

Reusable recovery automation should provide controlled procedures for:

- Provisioning recovery infrastructure.
- Retrieving selected backups.
- Restoring supported databases and storage.
- Applying required configuration.
- Deploying application components.
- Running data-integrity checks.
- Performing health and readiness verification.
- Recording recovery outcomes.

Destructive restoration actions shall require appropriate authorization and safeguards.

### 15.6 Recovery Documentation Templates

The shared framework should include reusable templates for:

- Backup inventory and coverage.
- Backup and retention policy.
- System recovery objectives.
- Recovery runbooks.
- Restoration test reports.
- Recovery dependency maps.
- Backup failure records.
- Recovery validation evidence.

### 15.7 CI/CD and Infrastructure-as-Code Integration

Backup and recovery configuration should be version-controlled where appropriate.

Infrastructure-as-code and CI/CD workflows should support:

- Review of backup configuration changes.
- Validation of retention and storage settings.
- Detection of missing backup resources.
- Secure management of credentials and keys.
- Controlled deployment of backup modules.
- Configuration drift detection where supported.
- Evidence of backup infrastructure deployment.

Backup configuration changes that materially weaken protection or retention shall receive appropriate review and approval.

### 15.8 Reusable Asset Governance

Reusable backup and recovery assets shall:

- Be maintained in version control.
- Have documented prerequisites and supported platforms.
- Use secure defaults.
- Be tested before production adoption.
- Have documented recovery procedures.
- Support controlled upgrades.
- Avoid hard-coded credentials.
- Have an assigned maintainer.
- Be reviewed following significant incidents or technology changes.

## 16. Risk-Based Requirements

Backup and recovery capabilities shall reflect the system classification defined in `01-governance/project-classification.md`.

| Area                   | Tier 1 — Standard                                                         | Tier 2 — Sensitive                                                              | Tier 3 — Critical                                                                             |
| ---------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Backup coverage        | Required persistent business data and configuration.                      | Comprehensive application data and critical dependencies.                       | Comprehensive recovery coverage for critical data, systems, and dependencies.                 |
| Backup automation      | Automated where practical; controlled manual processes may be acceptable. | Automated execution with monitoring and failure escalation.                     | Automated and resilient execution with stronger failure detection and verification.           |
| Backup isolation       | Appropriate separation from primary operational data.                     | Separate storage or administrative boundaries where justified.                  | Strong isolation, with offline or immutable copies where appropriate to the threat model.     |
| Encryption             | Protection appropriate to data sensitivity.                               | Explicit encryption and key-management controls for sensitive backups.          | Stronger segregation and controlled key recovery and administration.                          |
| Recovery objectives    | Documented recovery expectations appropriate to business impact.          | Approved RPO and RTO where required by business impact.                         | Explicit, approved, and technically validated recovery objectives.                            |
| Restoration testing    | Periodic restoration verification appropriate to risk.                    | Documented restoration tests covering relevant application and data components. | Comprehensive recovery exercises, including critical dependencies and integrity verification. |
| Recovery documentation | Documented restoration procedure.                                         | Detailed recovery runbook and ownership.                                        | Coordinated recovery procedures and defined decision authority.                               |
| Evidence               | Backup status and relevant test records.                                  | Documented execution, retention, and restoration evidence.                      | Detailed recovery evidence and formal review of material test failures.                       |

These requirements are minimum expectations. More stringent requirements may be necessary due to business impact, law, contracts, data sensitivity, or specific threats.

## 17. Responsibilities

| Role                                          | Responsibility                                                                                                     |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| CTO                                           | Owns this standard, oversees recovery governance, and approves significant exceptions and material risk decisions. |
| Technical Lead / System Owner                 | Defines system backup requirements, recovery objectives, ownership, and validation.                                |
| DevOps / Infrastructure Owner                 | Implements and maintains backup infrastructure, automation, access controls, monitoring, and recovery tooling.     |
| Database Administrator / Technical Specialist | Implements and validates database-specific backup and restoration procedures where applicable.                     |
| Developer                                     | Ensures application data, migrations, persistent storage, and configuration can be recovered consistently.         |
| Business / Data Owner                         | Defines business recovery priorities, data criticality, and relevant retention requirements.                       |
| Security Reviewer                             | Reviews backup protection, access, isolation, and integrity controls where required.                               |
| External Provider                             | Performs agreed backup and recovery responsibilities under applicable contractual arrangements.                    |

Roles may be combined in a lean team, provided that responsibilities remain explicit and appropriate independent review is preserved for higher-risk systems.

## 18. Records and Evidence

The following records shall be maintained as appropriate to system risk:

- Backup scope and inventory.
- Approved backup and retention configuration.
- RPO and RTO requirements.
- Backup execution and failure records.
- Backup integrity verification results.
- Access and administrative activity records.
- Restoration test reports.
- Recovery runbooks.
- Recovery incident records.
- Corrective actions and remediation evidence.
- Relevant provider assurances and contractual commitments.

Records shall be stored in appropriately protected repositories and retained according to applicable legal, contractual, security, and operational requirements.

## 19. Exceptions and Non-Compliance

Any deviation from mandatory requirements shall follow `01-governance/exception-management.md`.

An exception request shall identify:

- The affected system and classification.
- The backup or recovery requirement that cannot be met.
- The technical or business reason.
- The resulting data-loss, security, privacy, and operational risks.
- Compensating controls.
- The responsible owner.
- The remediation or reassessment plan.

Applicable legal, regulatory, and contractual obligations cannot be waived through an internal technical exception.

Failure to maintain required backup protection, investigate repeated backup failures, or validate critical recovery capabilities shall be treated as non-compliance and escalated according to engineering governance.

## 20. Review and Continuous Improvement

This standard shall be reviewed at least annually and following:

- Significant data-loss or recovery incidents.
- Failed or materially incomplete restoration tests.
- Major infrastructure or database changes.
- Changes to backup providers or storage architecture.
- Changes to business recovery objectives.
- Significant security or privacy findings.
- Changes in applicable legal or contractual requirements.

Lessons from recovery exercises and incidents shall inform improvements to backup architecture, automation, recovery procedures, and shared DevOps foundations.

## 21. References and Standards

The following references inform this standard. Their inclusion does not imply certification, full compliance, or automatic adoption of every provision.

| Reference                                                                          | Relevance                                                                                                                            |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| ISO/IEC 27031:2025 — Cybersecurity: ICT Readiness for Business Continuity          | Current guidance on preparing ICT capabilities to support business continuity and recovery.                                          |
| ISO 22301:2019 — Security and Resilience: Business Continuity Management Systems   | Business continuity management requirements, including preparedness, recovery, and continual improvement.                            |
| NIST SP 800-34 Rev. 1 — Contingency Planning Guide for Federal Information Systems | Guidance on contingency planning, recovery strategies, restoration procedures, and recovery testing.                                 |
| NIST SP 800-209 — Security Guidelines for Storage Infrastructure                   | Storage security, access control, isolation, encryption, integrity, and restoration assurance.                                       |
| CISA #StopRansomware Guide                                                         | Practical recommendations for offline and encrypted backups, restoration testing, and protecting recovery copies against ransomware. |
| NIST SP 800-53 Rev. 5 — Contingency Planning (CP) family                           | Security controls addressing contingency planning, backup, recovery, and testing.                                                    |

The CTO shall determine which external references are formally adopted and record their applicable versions and scope in `01-governance/standards-register.md`.

## 22. Approval

This document remains a draft until formally approved by the designated authority.

| Approval Field | Value                        |
| -------------- | ---------------------------- |
| Prepared By    | CTO / Engineering Governance |
| Reviewed By    | Pending                      |
| Approved By    | Pending                      |
| Approval Date  | Pending                      |
| Effective Date | Pending                      |
| Version        | 1.0                          |
| Status         | Draft for Approval           |
