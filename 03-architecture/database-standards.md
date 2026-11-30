# Database Standards

**Document ID:** DI-ARCH-DB-001  
**Document Owner:** Chief Technology Officer (CTO)  
**Approving Authority:** CTO  
**Version:** 1.0  
**Status:** Draft for Approval  
**Classification:** Internal  
**Review Cycle:** Annual, or following a material change to database architecture or security requirements  
**Parent Documents:** Engineering Policy; Engineering Governance; Architecture Principles

---

## 1. Purpose

This document establishes the minimum standards for database design, implementation, access, maintenance, and management across Durable Impact SARL software systems.

Its objectives are to protect data integrity, maintain security, support reliable application behavior, and ensure that databases remain maintainable and recoverable throughout their lifecycle.

## 2. Scope

These standards apply to:

- Relational and non-relational databases.
- New and existing application databases.
- Database schemas, tables, collections, indexes, views, and stored procedures.
- Database access through applications, scripts, administrative tools, and integrations.
- Database migrations, backups, restoration, and production maintenance.
- Internally managed and externally hosted database services.

All employees, developers, contractors, and providers operating within Durable Impact's technical responsibility must comply with applicable requirements.

Controls must be proportionate to the sensitivity and criticality of the data and the system's classification.

## 3. Database Technology Selection

Database technologies must be selected according to actual application requirements.

Evaluation should consider:

- Data structure and relationships.
- Transactional and consistency requirements.
- Expected workload and query patterns.
- Performance and scalability.
- Security and access-control capabilities.
- Backup, recovery, and availability requirements.
- Operational complexity and team expertise.
- Hosting, licensing, and long-term maintenance costs.
- Integration and migration constraints.

Relational databases should generally be preferred when structured relationships, referential integrity, and transactional consistency are central to the application.

Document, key-value, graph, and other specialized databases may be used where their capabilities provide a justified advantage.

The use of multiple database technologies within one application must have a documented architectural justification where it introduces material operational or consistency complexity.

## 4. Database Design and Data Modeling

### 4.1 Schema and Data Organization

Database schemas and data structures must reflect the application's domain and business requirements.

- Entities, tables, collections, and fields must have clear meanings.
- Relationships and ownership must be identifiable.
- Data types must be appropriate for the values being stored.
- Required and optional fields must be defined deliberately.
- Constraints must be used to prevent invalid data where supported.
- Naming conventions must be consistent within each database.

Database design must avoid unnecessary duplication, ambiguous fields, and structures that make data ownership difficult to establish.

### 4.2 Normalization and Denormalization

Relational data should be normalized sufficiently to reduce unnecessary duplication and update anomalies.

Denormalization is acceptable where justified by performance, reporting, or application requirements.

Any material denormalization must account for:

- The authoritative source of the data.
- Synchronization and update responsibilities.
- Consistency risks.
- Failure and recovery behavior.

### 4.3 Relationships and Referential Integrity

Where relationships exist, their integrity must be protected.

- Foreign keys and equivalent database constraints should be used where supported and appropriate.
- Referential relationships must be enforced at a reliable boundary.
- Deletion and update behavior must be explicitly considered.
- Cascading operations must not create unintended data loss.
- Orphaned or inconsistent records must be prevented or detected.

Applications must not rely exclusively on frontend validation to preserve database integrity.

### 4.4 Primary Keys and Identifiers

Every persistent record must have a reliable identifier or an equivalent mechanism for identifying it.

Identifiers must be:

- Unique within their intended scope.
- Stable throughout the record's lifecycle.
- Appropriate to the database technology.
- Consistent with the application's integration and data-access requirements.

Predictable identifiers must not be treated as authorization controls or as proof that a user is entitled to access a record.

## 5. Data Integrity and Validation

Data integrity is a mandatory architectural requirement.

- Critical business rules must be enforced at appropriate backend or domain boundaries.
- Database constraints should protect essential invariants where technically feasible.
- Required fields, uniqueness, valid ranges, and relationships must be enforced appropriately.
- Invalid or incomplete data must not be silently accepted where it could compromise business operations.
- Data transformations and imports must include validation and error-handling procedures.

Validation should occur at multiple appropriate boundaries, but database constraints and application validation must serve complementary purposes rather than substitute for one another.

## 6. Transactions and Concurrency

Database operations must preserve the consistency of business-critical operations.

### 6.1 Transaction Management

Transactions must be used when multiple database operations must succeed or fail as a single logical unit.

Developers must:

- Define appropriate transaction boundaries.
- Commit only when required operations have succeeded.
- Roll back failed or incomplete operations where supported.
- Avoid unnecessarily long-running transactions.
- Handle transaction failures explicitly.
- Avoid exposing partially completed business operations as successful.

### 6.2 Concurrency Control

Applications must account for concurrent operations that may modify the same data.

Depending on the database and use case, appropriate mechanisms may include:

- Database locking.
- Optimistic concurrency control.
- Unique constraints.
- Atomic updates.
- Version checks.
- Isolation-level configuration.

The selected approach must prevent unacceptable lost updates, duplicate operations, and inconsistent state.

### 6.3 Idempotency and Duplicate Operations

Operations that may be retried, repeated, or triggered by external systems must be designed to prevent unintended duplicate effects.

This is particularly important for:

- Financial transactions.
- Payment processing.
- Account creation and registration.
- Order or booking workflows.
- Background jobs and asynchronous processing.
- External callbacks and webhook handling.

Where appropriate, applications must use idempotency keys, unique operation identifiers, database constraints, or equivalent controls.

## 7. Database Access and Security

### 7.1 Least Privilege

Database access must follow least-privilege principles.

- Applications must use dedicated database accounts appropriate to their responsibilities.
- Administrative access must be restricted to authorized personnel.
- Read-only operations should use restricted permissions where appropriate.
- Application accounts must not receive unnecessary administrative or schema-management privileges.
- Credentials must not be shared unnecessarily across unrelated applications or environments.

### 7.2 Authentication and Credentials

Database credentials must be securely managed.

- Credentials must not be committed to source control.
- Secrets must be stored using approved secret-management mechanisms or protected environment configuration.
- Default credentials must be changed before production use.
- Credentials must be rotated when compromise is suspected or when required by applicable security policy.
- Access must be revoked when no longer required.

### 7.3 Encryption and Network Security

Database connections must be protected against unauthorized interception.

- Encryption in transit must be enabled for production database connections where supported.
- Database services must not be unnecessarily exposed to public networks.
- Network access must be restricted to approved application environments and authorized administrative sources.
- Encryption at rest must be enabled where supported and appropriate to the data sensitivity and risk.
- Sensitive backups and database exports must receive equivalent protection.

### 7.4 Query Security

Database queries must be constructed securely.

- Parameterized queries or equivalent safe mechanisms must be used for untrusted input.
- Unsafe dynamic query construction must be avoided.
- ORM usage does not eliminate the need for secure query design.
- Database errors and internal query details must not be unnecessarily exposed to users.
- Administrative and bulk data operations must be appropriately restricted.

### 7.5 Sensitive Data

Sensitive personal, financial, authentication, and business data must receive appropriate protection.

- Collect and retain only data required for legitimate purposes.
- Restrict access according to business need.
- Apply appropriate encryption, masking, tokenization, or other protective controls where necessary.
- Avoid storing passwords in plaintext; password credentials must use appropriate password hashing mechanisms.
- Prevent sensitive data from appearing unnecessarily in logs, development datasets, and diagnostic exports.

Detailed data classification, privacy, retention, and security requirements are governed by the applicable Security documents.

## 8. Database Migrations and Schema Changes

Database schema changes must be controlled, reviewed, and traceable.

### 8.1 Migration Management

- Schema changes must be managed through version-controlled migration scripts or an equivalent controlled mechanism.
- Migrations must be reviewed and tested before production execution.
- Migration history must be retained.
- Production schema changes must not rely on undocumented manual modifications.
- The database schema and application version must remain compatible throughout deployment.

### 8.2 Migration Safety

Before applying a production migration, the responsible owner must assess:

- Expected data impact.
- Potential downtime or service interruption.
- Locking and performance implications.
- Compatibility with the currently deployed application.
- Backup and recovery requirements.
- Whether the migration is reversible.
- The consequences of partial execution or failure.

Destructive changes, including dropping columns, deleting records, or changing data formats, require particular care and explicit review.

Where necessary, use staged migrations that preserve compatibility between application versions.

### 8.3 Migration Approval

Database changes must follow the applicable code review, architecture, security, and release approval requirements.

Changes that materially affect data architecture, integrity, security, or recovery arrangements must receive appropriate technical review before implementation.

Production migration authorization follows the system's classification and release-management requirements.

## 9. Query Performance and Database Optimization

Database performance must be evaluated using actual workload requirements and observed behavior.

- Queries must retrieve only the data required.
- Appropriate indexes should be created for frequently used queries and access patterns.
- Indexes must be evaluated for their storage and write-performance costs.
- Expensive queries must be identified and optimized.
- Pagination or equivalent controlled retrieval must be used for potentially large result sets.
- Connection usage and pooling must be managed appropriately.
- Database performance must be monitored for critical production systems.

Optimization must be evidence-based. Unnecessary indexes, premature caching, and complex query structures should be avoided.

## 10. Backup, Recovery, and Availability

Databases must have backup and recovery arrangements appropriate to their classification and business importance.

- Production data must be backed up according to defined recovery requirements.
- Backup schedules and retention must be documented.
- Backups must be protected against unauthorized access and modification.
- Restoration procedures must be documented and tested periodically.
- Recovery objectives must be established for systems where downtime or data loss would materially affect operations.
- Replication must not be treated as a substitute for independent backups.

Critical databases must have recovery arrangements proportionate to the consequences of failure or data loss.

Detailed requirements are defined in:

- `07-production-operations/backup-and-recovery.md`
- `07-production-operations/disaster-recovery.md`

## 11. Data Environments and Non-Production Access

Development, testing, staging, and production data must be appropriately separated.

- Production credentials and database access must not be reused indiscriminately in non-production environments.
- Production data must not be copied into development or testing environments without appropriate authorization and protection.
- Synthetic, anonymized, or masked datasets should be preferred for non-production testing.
- Access to production data must be restricted and justified.
- Non-production environments must not unintentionally affect production databases.

Any authorized production-data export must follow applicable security, privacy, and data-handling requirements.

## 12. Database Monitoring and Maintenance

Production databases must be monitored and maintained according to their operational importance.

Monitoring should cover relevant indicators such as:

- Availability and connection failures.
- Query performance and resource consumption.
- Storage capacity.
- Replication health where applicable.
- Backup completion and failures.
- Database errors and abnormal activity.
- Unusual access patterns or potential security events.

Maintenance activities may include index management, database upgrades, patching, storage management, and configuration reviews.

Changes that could affect availability, integrity, or security must follow applicable change and release controls.

## 13. Data Retention and Deletion

Data must not be retained indefinitely without a legitimate business, legal, or operational reason.

- Retention requirements must be identified for relevant data categories.
- Data must be deleted or anonymized when retention is no longer justified, subject to applicable legal and contractual obligations.
- Deletion procedures must account for related records, backups, replicas, and downstream systems.
- Soft deletion must not be treated as permanent data removal.
- Data deletion must preserve required auditability without unnecessarily retaining the deleted sensitive information.

Applicable legal and contractual retention obligations take precedence over general deletion practices.

## 14. Existing and Legacy Databases

Existing databases must be assessed according to their business importance, data sensitivity, security posture, and technical condition.

Assessment should consider:

- Database technology and version.
- Schema quality and data integrity.
- Access controls and credential management.
- Backup and restoration capability.
- Performance and availability.
- Migration history and undocumented changes.
- Dependencies and integration risks.

Remediation must be prioritized according to risk and available resources.

Existing databases are not automatically required to be migrated or redesigned solely to conform to a preferred technology or schema style.

## 15. Third-Party Database Services

Externally hosted database services must be assessed before adoption and periodically where appropriate.

The assessment should consider:

- Provider security and access controls.
- Data location and applicable jurisdiction.
- Availability and service continuity.
- Backup and recovery capabilities.
- Encryption and data protection.
- Provider dependencies and portability.
- Contractual responsibilities and data ownership.
- Exit and migration arrangements.

Use of a managed database service does not transfer Durable Impact's responsibility for appropriate application-level security, data governance, and access control.

## 16. Review and Compliance

Technical Leads are responsible for ensuring that database implementations follow these standards.

Code and architecture reviews should assess relevant database design, access, transaction, migration, and performance concerns.

The CTO may require additional controls for sensitive or critical systems.

Material deviations must follow the formal exception-management process. Unapproved changes to production database structures or access controls constitute non-compliance.

## 17. Related Documents

This document must be read alongside:

- `01-governance/engineering-policy.md`
- `01-governance/project-classification.md`
- `01-governance/exception-management.md`
- `02-development-lifecycle/requirements-engineering.md`
- `02-development-lifecycle/architecture-approval.md`
- `02-development-lifecycle/release-management.md`
- `03-architecture/architecture-principles.md`
- `03-architecture/application-structure.md`
- `03-architecture/api-standards.md`
- `03-architecture/adr-template.md`
- `04-security/data-protection.md`
- `04-security/identity-and-access-management.md`
- `04-security/secure-coding.md`
- `07-production-operations/backup-and-recovery.md`
- `07-production-operations/disaster-recovery.md`
- `07-production-operations/monitoring.md`

## 18. Document Review and Approval

The CTO is responsible for maintaining this document and ensuring that it remains aligned with Durable Impact's engineering, security, and operational requirements.

Changes must follow the organization's document-control and approval process.

### Revision History

| Version | Date | Description   | Status             |
| ------- | ---- | ------------- | ------------------ |
| 1.0     | TBD  | Initial draft | Draft for Approval |
