# Legacy System Audit

| Field                   | Value                                                                             |
| ----------------------- | --------------------------------------------------------------------------------- |
| **Document Type**       | Reusable Engineering Assessment Template                                          |
| **Template ID**         | DI-TPL-LEG-001                                                                    |
| **Version**             | 1.0                                                                               |
| **Status**              | Draft for Approval                                                                |
| **Document Owner**      | Chief Technology Officer (CTO)                                                    |
| **Approving Authority** | According to applicable engineering governance                                    |
| **Classification**      | Internal — May Contain Confidential or Sensitive Technical Information            |
| **Effective Date**      | Upon formal approval                                                              |
| **Related Standards**   | `01-governance/project-classification.md`, `09-maintenance/maintenance-policy.md` |

---

# Instructions for Use

This template provides a structured method for assessing an existing or inherited technology system whose architecture, implementation, dependencies, support arrangements, security posture, or operational practices may require investigation.

It is intended for systems that are:

- Inherited from previous developers, teams, or external providers.
- Poorly documented or difficult to maintain.
- Built on outdated or unsupported technologies.
- Experiencing recurring defects, outages, or security problems.
- Difficult to extend, integrate, or scale.
- Dependent on undocumented configurations or individual technical knowledge.
- Candidates for modernization, migration, replacement, or retirement.
- Required to remain operational despite known technical limitations.

A system is not necessarily unacceptable merely because it is old, uses an older technology, or differs from current architectural preferences. The audit must assess its actual business value, technical condition, operational performance, security exposure, supportability, and cost of continued ownership.

**The purpose is to establish an evidence-based decision, not to justify an automatic rewrite.**

## Assessment principles

1. Base findings on evidence wherever reasonably possible.
2. Distinguish verified facts from assumptions and unverified statements.
3. Assess the system in its actual operating context.
4. Identify business dependencies and consequences before recommending changes.
5. Assess security, data protection, reliability, maintainability, and operational risks.
6. Identify what is unknown and what further investigation is necessary.
7. Consider incremental remediation alongside migration, replacement, and retirement.
8. Prioritize findings by risk and business impact rather than technical preference.
9. Assign owners to recommendations and remediation actions.
10. Record the decision authority and any accepted residual risks.

## Assessment status values

- **Verified:** Supported by sufficient evidence.
- **Partially Verified:** Some evidence exists, but the conclusion is incomplete.
- **Unverified:** Not independently confirmed.
- **Not Assessed:** Outside the current assessment scope.
- **Not Applicable:** Does not apply, with justification.
- **Blocked:** Assessment could not proceed because of an identified constraint.

Where a system cannot be inspected sufficiently, record the limitation. Do not interpret missing evidence as proof that a control or capability exists.

---

# 1. Audit Identification

## 1.1 General Information

| Field                         | Details                                                   |
| ----------------------------- | --------------------------------------------------------- |
| Audit ID                      | [Unique identifier]                                       |
| System / Application Name     | [Name]                                                    |
| Project / Business Unit       | [Name]                                                    |
| System Owner                  | [Name / Role]                                             |
| Business Owner                | [Name / Role]                                             |
| Technical Owner               | [Name / Role / Unknown]                                   |
| Original Developer / Provider | [Name / Organization / Unknown]                           |
| Current Maintainer            | [Name / Team / Provider]                                  |
| Audit Lead                    | [Name / Role]                                             |
| Assessment Team               | [Names / Roles]                                           |
| System Classification         | [Tier 1 / Tier 2 / Tier 3 / Pending]                      |
| Audit Start Date              | [Date]                                                    |
| Audit Completion Date         | [Date / Pending]                                          |
| Assessment Scope              | [Full System / Selected Components / Specific Risk Areas] |
| Audit Status                  | [Planned / In Progress / Completed / Deferred]            |
| Related Project / Change      | [Reference]                                               |

## 1.2 Reason for Assessment

Select all applicable reasons:

- [ ] System inherited from another developer or provider.
- [ ] Incomplete or missing technical documentation.
- [ ] Unknown architecture or technology dependencies.
- [ ] Unsupported software, frameworks, or infrastructure.
- [ ] Recurring incidents or operational instability.
- [ ] Security vulnerabilities or suspected compromise.
- [ ] Data integrity or migration concerns.
- [ ] High maintenance cost or technical debt.
- [ ] Performance or scalability limitations.
- [ ] Difficulty implementing new requirements.
- [ ] Provider or maintainer dependency.
- [ ] Planned modernization or migration.
- [ ] Planned acquisition or integration.
- [ ] Preparation for operational handover.
- [ ] Other: [Specify].

**Assessment Trigger:**

[Explain why the audit was initiated.]

**Expected Decision:**

[Describe the decision the assessment is intended to support.]

---

# 2. System Overview and Business Context

## 2.1 System Description

**System Purpose:**

[Explain what the system does and the business problem it addresses.]

**Business Capabilities Supported:**

[List the business processes, services, or operations that depend on the system.]

**Primary Users:**

[Identify user groups and their roles.]

**Business Owner:**

[Name / Role.]

**Business Importance:**

[Explain the consequences if the system becomes unavailable, unreliable, compromised, or unsupported.]

**Current Operational Status:**

[Production / Staging / Development / Partially Operational / Dormant / Unknown.]

## 2.2 Business Context

| Area                             | Assessment               |
| -------------------------------- | ------------------------ |
| Business Value                   | [Description]            |
| Current Usage                    | [Description / Evidence] |
| User Adoption                    | [Description / Evidence] |
| Business Criticality             | [Assessment]             |
| Operational Dependencies         | [Description]            |
| Regulatory / Contractual Context | [Description]            |
| Strategic Relevance              | [Description]            |
| Future Business Requirements     | [Description]            |

## 2.3 Business Continuity Considerations

**Consequences of System Failure:**

[Describe operational, financial, customer, legal, and reputational consequences.]

**Alternative Processes:**

[Identify manual procedures, alternative systems, or workarounds.]

**Maximum Tolerable Disruption:**

[Business-owner assessment or reference to business impact analysis.]

**Recovery Expectations:**

[Reference approved RTO/RPO requirements where available. Do not invent values.]

**Business Owner Assessment:**

[Summarize the business owner's view of the system's current condition and future relevance.]

---

# 3. Audit Scope and Methodology

## 3.1 Scope Definition

**Included Components:**

[List applications, services, databases, infrastructure, integrations, repositories, and operational processes included in the assessment.]

**Excluded Components:**

[List exclusions and explain why they are outside scope.]

**Assessment Boundaries:**

[Define systems, environments, data, providers, and organizational responsibilities covered.]

## 3.2 Assessment Areas

- [ ] Business purpose and ownership.
- [ ] System inventory and architecture.
- [ ] Source code and repository condition.
- [ ] Technology stack and support lifecycle.
- [ ] Application design and maintainability.
- [ ] Database and data architecture.
- [ ] API and integration dependencies.
- [ ] Identity and access management.
- [ ] Application and infrastructure security.
- [ ] Privacy and data protection.
- [ ] Infrastructure and hosting.
- [ ] CI/CD and deployment practices.
- [ ] Testing and quality assurance.
- [ ] Monitoring and observability.
- [ ] Incident and problem history.
- [ ] Backup and recovery.
- [ ] Documentation and knowledge transfer.
- [ ] Licensing and third-party obligations.
- [ ] Maintenance cost and resource requirements.
- [ ] Migration and retirement feasibility.

## 3.3 Assessment Methods

Select the methods actually used:

- [ ] Documentation review.
- [ ] Repository and source-code inspection.
- [ ] Architecture and configuration review.
- [ ] Database schema and data-flow inspection.
- [ ] Dependency and software inventory analysis.
- [ ] Static code analysis.
- [ ] Software composition analysis.
- [ ] Vulnerability scanning.
- [ ] Configuration and infrastructure review.
- [ ] Deployment pipeline review.
- [ ] Testing and execution of selected workflows.
- [ ] Log and monitoring review.
- [ ] Backup and restoration evidence review.
- [ ] Stakeholder and developer interviews.
- [ ] Provider and contract review.
- [ ] Operational observation.
- [ ] Other: [Specify].

**Tools Used:**

[List tools, versions where relevant, and assessment purpose.]

**Assessment Constraints:**

[Document unavailable repositories, inaccessible environments, missing credentials, incomplete logs, provider restrictions, time constraints, or other limitations.]

## 3.4 Methodology and Assurance Limitations

**Assessment Approach:**

[Explain how findings were identified, validated, and prioritized.]

**Sampling Approach:**

[Describe any sampling of source code, configurations, records, environments, or workflows.]

**Areas Not Independently Tested:**

[List areas where conclusions rely on documentation, stakeholder statements, or indirect evidence.]

**Assurance Limitations:**

[Explain what this audit does not establish. For example, a source-code review does not prove production security, and a vulnerability scan does not establish the absence of vulnerabilities.]

This assessment is not automatically a penetration test, formal certification, legal compliance audit, or guarantee that the system is secure.

---

# 4. System Inventory and Technical Discovery

## 4.1 Application and Service Inventory

| Component          | Description   | Technology / Version  | Environment   | Owner   | Support Status |
| ------------------ | ------------- | --------------------- | ------------- | ------- | -------------- |
| Frontend           | [Description] | [Technology]          | [Environment] | [Owner] | [Status]       |
| Backend / API      | [Description] | [Technology]          | [Environment] | [Owner] | [Status]       |
| Database           | [Description] | [Technology]          | [Environment] | [Owner] | [Status]       |
| Background Workers | [Description] | [Technology]          | [Environment] | [Owner] | [Status]       |
| Infrastructure     | [Description] | [Platform]            | [Environment] | [Owner] | [Status]       |
| Integrations       | [Description] | [Provider / Protocol] | [Environment] | [Owner] | [Status]       |
| Other              | [Description] | [Technology]          | [Environment] | [Owner] | [Status]       |

## 4.2 Technology Stack

| Technology                 | Purpose   | Current Version | Support Status | Upgrade Constraints | Evidence    |
| -------------------------- | --------- | --------------- | -------------- | ------------------- | ----------- |
| Programming language       | [Purpose] | [Version]       | [Status]       | [Constraints]       | [Reference] |
| Framework                  | [Purpose] | [Version]       | [Status]       | [Constraints]       | [Reference] |
| Runtime                    | [Purpose] | [Version]       | [Status]       | [Constraints]       | [Reference] |
| Database                   | [Purpose] | [Version]       | [Status]       | [Constraints]       | [Reference] |
| Operating system           | [Purpose] | [Version]       | [Status]       | [Constraints]       | [Reference] |
| Build / deployment tooling | [Purpose] | [Version]       | [Status]       | [Constraints]       | [Reference] |

## 4.3 Source Code and Repository Assessment

- [ ] Source repository is identified.
- [ ] Repository access is available to authorized maintainers.
- [ ] Branch and collaboration practices are understood.
- [ ] Current production version can be identified.
- [ ] Build instructions are available.
- [ ] Dependencies and lockfiles are available.
- [ ] Environment configuration requirements are documented.
- [ ] Database migrations are identifiable.
- [ ] Deployment scripts or workflows are available.
- [ ] Repository history is accessible.
- [ ] Source code ownership and licensing are understood.
- [ ] Required external services and credentials are identified without exposing secret values.
- [ ] Build and deployment reproducibility has been assessed.

**Repository Reference:**

[Repository location.]

**Production Commit / Version:**

[Commit SHA, release tag, or unknown.]

**Build Reproducibility:**

[Verified / Partially Verified / Unverified.]

**Repository Findings:**

[Summarize findings.]

## 4.4 System Architecture Discovery

**Architecture Overview:**

[Describe the discovered architecture.]

**Known Components and Boundaries:**

[List modules, services, subsystems, and their responsibilities.]

**Deployment Model:**

[Describe hosting, runtime, deployment topology, and environment separation.]

**Trust Boundaries:**

[Identify security boundaries and privileged interfaces.]

**Data Flows:**

[Describe major data flows and storage locations.]

**External Dependencies:**

[List third-party services, APIs, identity providers, payment systems, and other integrations.]

**Architecture Documentation Status:**

[Current / Partial / Missing / Unverified.]

**Architecture Reference:**

[Link to existing or newly prepared architecture documentation.]

---

# 5. Application Structure and Code Quality

## 5.1 Codebase Assessment

Assess the codebase against the applicable engineering standards.

| Assessment Area            | Findings   | Evidence    | Status   |
| -------------------------- | ---------- | ----------- | -------- |
| Separation of concerns     | [Findings] | [Reference] | [Status] |
| Module boundaries          | [Findings] | [Reference] | [Status] |
| Dependency direction       | [Findings] | [Reference] | [Status] |
| Error handling             | [Findings] | [Reference] | [Status] |
| Input validation           | [Findings] | [Reference] | [Status] |
| Configuration management   | [Findings] | [Reference] | [Status] |
| Secrets management         | [Findings] | [Reference] | [Status] |
| Naming and consistency     | [Findings] | [Reference] | [Status] |
| Reuse and duplication      | [Findings] | [Reference] | [Status] |
| Documentation and comments | [Findings] | [Reference] | [Status] |
| Testing structure          | [Findings] | [Reference] | [Status] |
| Maintainability            | [Findings] | [Reference] | [Status] |

## 5.2 Code Quality Findings

**Positive Practices:**

[Identify maintainable, well-structured, or well-tested areas.]

**Structural Problems:**

[Identify excessive coupling, unclear responsibilities, duplicated logic, fragile abstractions, or other relevant problems.]

**Critical Code Risks:**

[Identify code defects or design weaknesses that could materially affect security, data integrity, availability, or maintainability.]

**Technical Debt Reference:**

[Link to the technical debt register or assessment.]

## 5.3 Development Practices

- [ ] Source control is used consistently.
- [ ] Changes are reviewed before integration.
- [ ] Automated quality checks exist.
- [ ] Tests are maintained.
- [ ] Development and production environments are separated.
- [ ] Build and deployment processes are documented.
- [ ] Configuration is controlled.
- [ ] Secrets are not stored in source code.
- [ ] Technical decisions are documented where significant.
- [ ] Development ownership is established.

**Development Process Findings:**

[Summarize the observed development practices and gaps.]

---

# 6. Database and Data Assessment

## 6.1 Database Inventory

| Database / Data Store | Technology   | Purpose   | Data Sensitivity | Owner   | Environment   |
| --------------------- | ------------ | --------- | ---------------- | ------- | ------------- |
| [Database]            | [Technology] | [Purpose] | [Classification] | [Owner] | [Environment] |
| [Storage]             | [Technology] | [Purpose] | [Classification] | [Owner] | [Environment] |

## 6.2 Data Architecture

- [ ] Data entities and relationships are understood.
- [ ] Schema definitions are available.
- [ ] Database migrations are maintained.
- [ ] Data ownership is established.
- [ ] Referential integrity is enforced where appropriate.
- [ ] Transaction boundaries are understood.
- [ ] Concurrency and consistency behavior have been assessed.
- [ ] Sensitive data is identified.
- [ ] Data retention and deletion requirements are known.
- [ ] Data exports and imports are controlled.
- [ ] Data lineage and important transformations are understood.
- [ ] Backup and restoration arrangements are documented.

## 6.3 Data Integrity and Recovery

**Data Integrity Risks:**

[Describe risks involving corruption, duplication, inconsistent state, loss, or unauthorized modification.]

**Migration Risks:**

[Describe schema changes, data transformations, legacy formats, and compatibility concerns.]

**Backup Status:**

[Verified / Partially Verified / Unverified / Not Assessed.]

**Restoration Evidence:**

[Reference actual restoration tests where available.]

**Recovery Dependencies:**

[Identify databases, object storage, queues, identity systems, encryption keys, and other required dependencies.]

## 6.4 Privacy and Data Protection

- [ ] Personal data processing is identified.
- [ ] Data classification is documented.
- [ ] Collection and processing purposes are understood.
- [ ] Access to sensitive data is controlled.
- [ ] Data protection measures are assessed.
- [ ] Retention and deletion practices are understood.
- [ ] Non-production data handling is assessed.
- [ ] Third-party data sharing is documented.
- [ ] Applicable legal and contractual obligations are identified.

**Privacy Findings:**

[Describe gaps and supporting evidence.]

**Data Protection Assessment Reference:**

[Link.]

---

# 7. Security Assessment

This section records the security condition of the legacy system. It does not replace the formal security assessment or vulnerability management processes.

## 7.1 Security Governance and Ownership

- [ ] System security owner is identified.
- [ ] Security responsibilities are assigned.
- [ ] System classification is established.
- [ ] Security documentation exists.
- [ ] Security risks are tracked.
- [ ] Security exceptions are documented.
- [ ] External providers' responsibilities are understood.

**Findings:**

[Describe.]

## 7.2 Identity and Access Management

- [ ] Authentication mechanisms are identified.
- [ ] Authorization and role definitions are understood.
- [ ] Privileged access is controlled.
- [ ] Service accounts are identified.
- [ ] Credential storage is assessed.
- [ ] Account lifecycle processes are understood.
- [ ] Access to production systems is restricted.
- [ ] Relevant access logs are available.
- [ ] Default or dormant accounts are assessed.

**Findings:**

[Describe access-control weaknesses and evidence.]

## 7.3 Application and Infrastructure Security

| Security Area            | Assessment | Evidence    | Risk / Finding |
| ------------------------ | ---------- | ----------- | -------------- |
| Authentication           | [Result]   | [Reference] | [Finding]      |
| Authorization            | [Result]   | [Reference] | [Finding]      |
| Input validation         | [Result]   | [Reference] | [Finding]      |
| Injection protection     | [Result]   | [Reference] | [Finding]      |
| Session management       | [Result]   | [Reference] | [Finding]      |
| API security             | [Result]   | [Reference] | [Finding]      |
| Secrets management       | [Result]   | [Reference] | [Finding]      |
| Transport security       | [Result]   | [Reference] | [Finding]      |
| Data protection          | [Result]   | [Reference] | [Finding]      |
| Infrastructure hardening | [Result]   | [Reference] | [Finding]      |
| Security logging         | [Result]   | [Reference] | [Finding]      |
| Dependency security      | [Result]   | [Reference] | [Finding]      |
| Backup protection        | [Result]   | [Reference] | [Finding]      |

## 7.4 Vulnerability and Exposure Assessment

**Known Vulnerabilities:**

[List confirmed findings and references.]

**Unsupported or End-of-Life Components:**

[List affected components.]

**Public Exposure:**

[Describe internet-facing services, administrative interfaces, exposed ports, and external dependencies.]

**Known Exploitation or Compromise:**

[Confirmed / Suspected / No Evidence Identified / Not Assessed.]

**Vulnerability Assessment Reference:**

[Link to scan or assessment results.]

## 7.5 Security Conclusion

**Overall Security Condition:**

[Summarize the observed security posture.]

**Critical Security Findings:**

[List findings requiring immediate attention.]

**Compensating Controls:**

[Identify existing or proposed controls.]

**Residual Security Risks:**

[Describe remaining risks.]

**Required Escalation:**

[Identify the appropriate technical or security authority.]

---

# 8. Infrastructure and Operational Assessment

## 8.1 Hosting and Infrastructure

| Area                | Current State | Support Status | Findings   | Evidence    |
| ------------------- | ------------- | -------------- | ---------- | ----------- |
| Hosting provider    | [Details]     | [Status]       | [Findings] | [Reference] |
| Compute / runtime   | [Details]     | [Status]       | [Findings] | [Reference] |
| Operating system    | [Details]     | [Status]       | [Findings] | [Reference] |
| Network             | [Details]     | [Status]       | [Findings] | [Reference] |
| Database hosting    | [Details]     | [Status]       | [Findings] | [Reference] |
| Storage             | [Details]     | [Status]       | [Findings] | [Reference] |
| DNS / TLS           | [Details]     | [Status]       | [Findings] | [Reference] |
| Deployment platform | [Details]     | [Status]       | [Findings] | [Reference] |

## 8.2 Deployment and Configuration

- [ ] Deployment process is documented.
- [ ] Deployment access is controlled.
- [ ] Build artifacts can be identified.
- [ ] Environment-specific configuration is understood.
- [ ] Secrets are managed securely.
- [ ] Database migration procedures exist.
- [ ] Recovery procedures are documented.
- [ ] Infrastructure changes are traceable.
- [ ] Deployment failures can be detected.
- [ ] Production changes are recorded.

**Deployment Findings:**

[Describe weaknesses and dependencies.]

## 8.3 Monitoring and Observability

- [ ] Application health is monitored.
- [ ] Infrastructure health is monitored.
- [ ] Relevant logs are available.
- [ ] Errors and exceptions are recorded.
- [ ] Security events are monitored where required.
- [ ] Alert ownership is established.
- [ ] Monitoring failures can be detected.
- [ ] Logs are protected from unauthorized access.
- [ ] Sensitive information is not unnecessarily exposed in telemetry.

**Monitoring Findings:**

[Describe.]

## 8.4 Incident History

| Incident ID | Date   | Description   | Impact   | Root Cause / Status | Corrective Action |
| ----------- | ------ | ------------- | -------- | ------------------- | ----------------- |
| INC-001     | [Date] | [Description] | [Impact] | [Cause / Unknown]   | [Action]          |
| INC-002     | [Date] | [Description] | [Impact] | [Cause / Unknown]   | [Action]          |

**Recurring Failure Patterns:**

[Describe recurring incidents or operational problems.]

**Incident Records:**

[Links.]

## 8.5 Backup, Recovery, and Continuity

- [ ] Backup scope is documented.
- [ ] Backup execution is monitored.
- [ ] Backup storage is appropriately protected.
- [ ] Restoration has been tested.
- [ ] Recovery procedures are documented.
- [ ] Recovery ownership is assigned.
- [ ] Dependencies required for recovery are identified.
- [ ] Business recovery expectations are known.
- [ ] Disaster recovery arrangements are assessed where applicable.

**Recovery Findings:**

[Describe weaknesses and supporting evidence.]

**Recovery Assessment Reference:**

[Link.]

---

# 9. Dependencies, Licensing, and Third-Party Assessment

## 9.1 Dependency Inventory

| Dependency          | Version   | Purpose   | Support Status | Security Status | Upgrade / Replacement Constraint |
| ------------------- | --------- | --------- | -------------- | --------------- | -------------------------------- |
| [Package / Service] | [Version] | [Purpose] | [Status]       | [Status]        | [Constraint]                     |
| [Package / Service] | [Version] | [Purpose] | [Status]       | [Status]        | [Constraint]                     |

## 9.2 Dependency Risks

- [ ] Direct dependencies are inventoried.
- [ ] Transitive dependencies are understood where practical.
- [ ] Unsupported packages are identified.
- [ ] Known vulnerabilities are assessed.
- [ ] Package sources are understood.
- [ ] Lockfiles or equivalent dependency records exist.
- [ ] License obligations are understood.
- [ ] Replacement or upgrade constraints are documented.

**Software Bill of Materials:**

[Available / Not Available / Not Applicable.]

**Dependency Assessment Reference:**

[Link.]

## 9.3 Third-Party and Provider Dependencies

| Provider / Supplier | Service   | Contract / Support Status | Business Criticality | Exit / Replacement Options |
| ------------------- | --------- | ------------------------- | -------------------- | -------------------------- |
| [Provider]          | [Service] | [Status]                  | [Assessment]         | [Options]                  |
| [Provider]          | [Service] | [Status]                  | [Assessment]         | [Options]                  |

**Provider Lock-in Risks:**

[Describe proprietary interfaces, data formats, hosting dependencies, licensing constraints, and migration barriers.]

**Third-Party Risk Assessment:**

[Link.]

## 9.4 Licensing and Ownership

- [ ] Software ownership is understood.
- [ ] Source-code access and rights are verified.
- [ ] Open-source license obligations are identified.
- [ ] Commercial licenses are documented.
- [ ] Provider contracts are available.
- [ ] Data ownership and export rights are understood.
- [ ] Intellectual property transfer or assignment is verified where applicable.
- [ ] Restrictions on modification or redistribution are understood.

**Ownership or Licensing Concerns:**

[Describe unresolved legal or contractual issues.]

Legal interpretation and ownership disputes should be referred to the appropriate authorized adviser or decision-maker.

---

# 10. Documentation and Knowledge Assessment

## 10.1 Documentation Inventory

| Documentation Area        | Available            | Current  | Verified | Reference / Notes |
| ------------------------- | -------------------- | -------- | -------- | ----------------- |
| Business requirements     | [Yes / No / Partial] | [Status] | [Status] | [Reference]       |
| Architecture              | [Yes / No / Partial] | [Status] | [Status] | [Reference]       |
| Database design           | [Yes / No / Partial] | [Status] | [Status] | [Reference]       |
| API documentation         | [Yes / No / Partial] | [Status] | [Status] | [Reference]       |
| Development setup         | [Yes / No / Partial] | [Status] | [Status] | [Reference]       |
| Deployment procedures     | [Yes / No / Partial] | [Status] | [Status] | [Reference]       |
| Environment configuration | [Yes / No / Partial] | [Status] | [Status] | [Reference]       |
| Security documentation    | [Yes / No / Partial] | [Status] | [Status] | [Reference]       |
| Operations runbooks       | [Yes / No / Partial] | [Status] | [Status] | [Reference]       |
| Backup and recovery       | [Yes / No / Partial] | [Status] | [Status] | [Reference]       |
| Maintenance history       | [Yes / No / Partial] | [Status] | [Status] | [Reference]       |
| Known issues              | [Yes / No / Partial] | [Status] | [Status] | [Reference]       |

## 10.2 Knowledge Concentration

**Key Technical Knowledge Holders:**

[Identify roles or individuals who possess essential system knowledge.]

**Undocumented Critical Knowledge:**

[Describe operational steps, business rules, integrations, or configuration details known only through individual experience.]

**Single-Person Dependency:**

[Describe any material dependency on one individual or external provider.]

**Knowledge Transfer Requirements:**

[List the knowledge that must be documented or transferred.]

## 10.3 Documentation and Handover Findings

[Summarize missing, outdated, contradictory, or unverifiable documentation.]

**Required Documentation Actions:**

[Identify the documents, runbooks, and architecture records that should be created or updated.]

---

# 11. Maintainability and Technical Debt Assessment

## 11.1 Maintainability Assessment

| Dimension                  | Findings   | Business / Technical Consequence | Evidence    |
| -------------------------- | ---------- | -------------------------------- | ----------- |
| Code complexity            | [Findings] | [Consequence]                    | [Reference] |
| Architectural coupling     | [Findings] | [Consequence]                    | [Reference] |
| Documentation quality      | [Findings] | [Consequence]                    | [Reference] |
| Testability                | [Findings] | [Consequence]                    | [Reference] |
| Dependency management      | [Findings] | [Consequence]                    | [Reference] |
| Build and deployment       | [Findings] | [Consequence]                    | [Reference] |
| Observability              | [Findings] | [Consequence]                    | [Reference] |
| Operational supportability | [Findings] | [Consequence]                    | [Reference] |
| Skills availability        | [Findings] | [Consequence]                    | [Reference] |

## 11.2 Technical Debt Inventory

| Debt ID | Description   | Category                                                              | Impact   | Remediation Complexity | Priority   |
| ------- | ------------- | --------------------------------------------------------------------- | -------- | ---------------------- | ---------- |
| TD-001  | [Description] | [Architecture / Code / Test / Documentation / Infrastructure / Other] | [Impact] | [Assessment]           | [Priority] |
| TD-002  | [Description] | [Category]                                                            | [Impact] | [Assessment]           | [Priority] |

**Technical Debt Register:**

[Link.]

## 11.3 Maintenance Cost and Effort

**Current Maintenance Effort:**

[Estimate or describe the effort required to maintain the system.]

**Recurring Maintenance Problems:**

[Describe.]

**Specialist Skills Required:**

[List skills or expertise required.]

**Availability of Skills:**

[Available / Limited / External Dependency / Unknown.]

**Maintenance Cost Evidence:**

[Available financial or effort data.]

Avoid assigning arbitrary technical-debt scores or treating all complexity as harmful. Prioritize debt according to its effect on security, reliability, change risk, delivery effort, and long-term ownership cost.

---

# 12. Findings and Risk Register

## 12.1 Finding Classification

Classify findings according to their nature:

- **Critical:** An issue presenting an immediate or potentially severe threat to critical operations, security, data integrity, or legal obligations. Requires immediate escalation.
- **High:** A material weakness requiring prioritized treatment.
- **Medium:** A meaningful weakness that should be addressed through planned remediation.
- **Low:** A limited issue or improvement opportunity that can be scheduled proportionately.
- **Informational:** An observation or recommendation that does not independently represent a material risk.

Finding severity and overall system risk are related but distinct. A system may contain several medium findings that collectively produce significant risk.

## 12.2 Consolidated Findings Register

| Finding ID | Area   | Finding Description | Evidence    | Severity   | Business / Technical Impact | Owner   |
| ---------- | ------ | ------------------- | ----------- | ---------- | --------------------------- | ------- |
| LEG-001    | [Area] | [Description]       | [Reference] | [Severity] | [Impact]                    | [Owner] |
| LEG-002    | [Area] | [Description]       | [Reference] | [Severity] | [Impact]                    | [Owner] |
| LEG-003    | [Area] | [Description]       | [Reference] | [Severity] | [Impact]                    | [Owner] |

## 12.3 Risk Assessment

| Risk ID  | Risk Description | Likelihood   | Impact       | Existing Controls | Residual Risk | Treatment |
| -------- | ---------------- | ------------ | ------------ | ----------------- | ------------- | --------- |
| RISK-001 | [Description]    | [Assessment] | [Assessment] | [Controls]        | [Assessment]  | [Action]  |
| RISK-002 | [Description]    | [Assessment] | [Assessment] | [Controls]        | [Assessment]  | [Action]  |

**Risk Assessment Method:**

[Reference the organization's approved risk assessment methodology.]

**Overall System Risk:**

[Low / Moderate / High / Critical / Requires Further Assessment.]

**Risk Rationale:**

[Explain the conclusion, including major risk interactions and uncertainties.]

**Residual Risks Requiring Authority:**

[List risks requiring formal treatment, escalation, or acceptance.]

---

# 13. Modernization and Remediation Options

The assessment must consider more than one viable path where the system's condition and business context justify alternatives.

## 13.1 Strategic Options

Select and assess the applicable options.

| Option                    | Description                                                                                      | Potential Benefits                                                  | Main Risks / Constraints                                 | Applicability |
| ------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------- | -------------------------------------------------------- | ------------- |
| Retain                    | Continue operating the existing system with appropriate controls and maintenance.                | Preserves existing functionality and avoids unnecessary transition. | Ongoing supportability and risk exposure.                | [Assessment]  |
| Stabilize and Remediate   | Correct critical defects, vulnerabilities, and operational weaknesses without broad redesign.    | Reduces immediate risk while preserving the system.                 | May not resolve deeper architectural limitations.        | [Assessment]  |
| Incremental Modernization | Improve selected components, modules, or capabilities progressively.                             | Reduces risk through controlled change and staged investment.       | Requires clear boundaries and compatibility management.  | [Assessment]  |
| Rehost / Replatform       | Move the system to a different hosting or runtime environment with limited application redesign. | May improve infrastructure supportability and operations.           | Compatibility, cost, and migration risks.                | [Assessment]  |
| Refactor / Re-architect   | Restructure parts or all of the system to improve maintainability or capabilities.               | Addresses deeper design limitations.                                | Significant engineering effort and regression risk.      | [Assessment]  |
| Replace                   | Implement a different system and transition users and data.                                      | May provide better long-term capabilities and support.              | Migration, procurement, integration, and adoption risks. | [Assessment]  |
| Retire                    | Decommission the system and migrate or discontinue its business capabilities.                    | Removes ongoing maintenance and exposure.                           | Data retention, continuity, and dependency risks.        | [Assessment]  |

## 13.2 Option Evaluation

Evaluate each viable option using the following considerations:

- Business continuity and user impact.
- Security and privacy risk.
- Technical feasibility.
- Data migration and integrity.
- Implementation complexity.
- Delivery time and resource availability.
- Ongoing maintenance and support cost.
- Vendor and technology dependency.
- Integration and compatibility.
- Reversibility and migration risk.
- Legal, contractual, and licensing obligations.
- Long-term business and technical strategy.

| Evaluation Criterion      | Option A     | Option B     | Option C     |
| ------------------------- | ------------ | ------------ | ------------ |
| Business suitability      | [Assessment] | [Assessment] | [Assessment] |
| Security and privacy      | [Assessment] | [Assessment] | [Assessment] |
| Technical feasibility     | [Assessment] | [Assessment] | [Assessment] |
| Migration complexity      | [Assessment] | [Assessment] | [Assessment] |
| Estimated investment      | [Estimate]   | [Estimate]   | [Estimate]   |
| Operational impact        | [Assessment] | [Assessment] | [Assessment] |
| Long-term maintainability | [Assessment] | [Assessment] | [Assessment] |
| Overall suitability       | [Assessment] | [Assessment] | [Assessment] |

**Evaluation Assumptions:**

[Describe assumptions and estimation limitations.]

## 13.3 Recommended Strategy

**Recommended Option:**

[Retain / Stabilize and Remediate / Incremental Modernization / Rehost / Refactor / Replace / Retire / Combined Approach.]

**Recommendation Rationale:**

[Explain why this option provides the most appropriate balance of risk, business value, cost, feasibility, and maintainability.]

**Alternatives Rejected:**

[Identify alternatives considered and explain why they were not selected.]

**Conditions for Recommendation:**

[Describe prerequisites, dependencies, approvals, and unresolved questions.]

**Recommended Implementation Approach:**

[Describe proposed phases and transition strategy.]

---

# 14. Remediation Roadmap

## 14.1 Prioritized Remediation Plan

| Action ID | Finding / Risk Reference | Remediation Action | Priority   | Owner   | Dependencies | Target Period | Status   |
| --------- | ------------------------ | ------------------ | ---------- | ------- | ------------ | ------------- | -------- |
| REM-001   | [Finding ID]             | [Action]           | [Priority] | [Owner] | [Dependency] | [Period]      | [Status] |
| REM-002   | [Finding ID]             | [Action]           | [Priority] | [Owner] | [Dependency] | [Period]      | [Status] |
| REM-003   | [Finding ID]             | [Action]           | [Priority] | [Owner] | [Dependency] | [Period]      | [Status] |

## 14.2 Suggested Remediation Phases

Use phases only where appropriate to the system and selected strategy.

### Phase 1 — Immediate Risk Reduction

Typical activities:

- Address critical security and operational exposures.
- Restrict unnecessary access.
- Secure sensitive credentials.
- Establish reliable backups and restoration evidence.
- Correct high-impact data integrity problems.
- Document critical deployment and recovery procedures.
- Introduce essential monitoring where missing.

### Phase 2 — Stabilization and Knowledge Recovery

Typical activities:

- Reconstruct architecture and dependency documentation.
- Establish reliable build and deployment procedures.
- Inventory databases, integrations, and external services.
- Address recurring defects.
- Establish maintainable source-control and review practices.
- Improve test coverage around critical business workflows.
- Identify unsupported technologies and upgrade constraints.

### Phase 3 — Structural Improvement

Typical activities:

- Refactor high-risk modules.
- Improve architecture and module boundaries.
- Upgrade or replace problematic dependencies.
- Improve database design and migration processes.
- Strengthen automation, testing, and observability.
- Reduce critical technical debt.

### Phase 4 — Strategic Modernization or Retirement

Typical activities:

- Execute approved migration or replacement.
- Transition data and integrations.
- Validate business and technical equivalence.
- Decommission obsolete infrastructure and access.
- Preserve required records and historical data.
- Confirm operational ownership of the resulting system.

The phases above are illustrative. The audit team should tailor the roadmap to the actual findings and avoid imposing a modernization program where targeted maintenance is sufficient.

## 14.3 Roadmap Dependencies

| Dependency   | Required Before  | Responsible Owner | Status   | Notes     |
| ------------ | ---------------- | ----------------- | -------- | --------- |
| [Dependency] | [Action / Phase] | [Owner]           | [Status] | [Details] |
| [Dependency] | [Action / Phase] | [Owner]           | [Status] | [Details] |

## 14.4 Resource and Budget Estimates

| Resource / Cost Category        | Estimate   | Assumptions   | Owner   |
| ------------------------------- | ---------- | ------------- | ------- |
| Engineering effort              | [Estimate] | [Assumptions] | [Owner] |
| Infrastructure                  | [Estimate] | [Assumptions] | [Owner] |
| Software and licensing          | [Estimate] | [Assumptions] | [Owner] |
| External services               | [Estimate] | [Assumptions] | [Owner] |
| Data migration                  | [Estimate] | [Assumptions] | [Owner] |
| Testing and validation          | [Estimate] | [Assumptions] | [Owner] |
| Training and knowledge transfer | [Estimate] | [Assumptions] | [Owner] |
| Other                           | [Estimate] | [Assumptions] | [Owner] |

Estimates must state their confidence and assumptions. Where insufficient information exists, record the estimate as provisional or defer it pending further discovery.

---

# 15. Interim Controls and Continued Operation

Complete this section when the recommendation involves continued operation before remediation, migration, or retirement.

## 15.1 Continued Operation Decision

**Is continued operation recommended?**

[Yes / No / Conditional / Further Assessment Required.]

**Business Justification:**

[Explain why the system must continue operating.]

**Authorized Decision Maker:**

[Name / Role.]

**Decision Reference:**

[Link.]

## 15.2 Interim Risk Controls

| Risk / Finding | Interim Control | Monitoring / Assurance | Owner   | Review Trigger |
| -------------- | --------------- | ---------------------- | ------- | -------------- |
| [Risk]         | [Control]       | [Method]               | [Owner] | [Trigger]      |
| [Risk]         | [Control]       | [Method]               | [Owner] | [Trigger]      |

Possible interim controls include:

- Restricting access to vulnerable or unsupported components.
- Isolating legacy systems from unnecessary network exposure.
- Applying compensating security controls.
- Increasing monitoring and alerting.
- Limiting privileged operations.
- Maintaining verified backups and recovery procedures.
- Restricting changes to controlled maintenance windows where appropriate.
- Documenting known limitations and operational workarounds.
- Establishing manual review or verification for critical workflows.

Interim controls do not automatically make an unacceptable risk acceptable. Residual risks requiring formal acceptance must follow `01-governance/exception-management.md`.

## 15.3 Continued Operation Conditions

**Conditions:**

[List required controls, limitations, and responsibilities.]

**Outstanding High-Risk Findings:**

[List.]

**Reassessment Trigger:**

[Specify events or changes that require an earlier review.]

**Review Authority:**

[Name / Role.]

---

# 16. Migration, Replacement, or Retirement Planning

Complete this section when the recommended strategy includes migration, replacement, or decommissioning.

## 16.1 Migration Assessment

**Target System / Platform:**

[Name or proposed destination.]

**Migration Scope:**

[Identify applications, data, users, integrations, and infrastructure to be transitioned.]

**Migration Strategy:**

[Big-bang / Phased / Parallel Operation / Incremental / Other.]

**Compatibility Requirements:**

[Describe data, API, identity, workflow, and integration compatibility.]

**Data Migration Requirements:**

[Describe extraction, transformation, validation, reconciliation, and retention requirements.]

**Cutover Strategy:**

[Describe transition approach and operational coordination.]

**Rollback / Forward Recovery Strategy:**

[Describe recovery arrangements and limitations.]

## 16.2 Migration Risk Register

| Risk ID | Migration Risk | Impact   | Mitigation   | Owner   |
| ------- | -------------- | -------- | ------------ | ------- |
| MIG-001 | [Description]  | [Impact] | [Mitigation] | [Owner] |
| MIG-002 | [Description]  | [Impact] | [Mitigation] | [Owner] |

## 16.3 Decommissioning Requirements

- [ ] Business owner confirms that the system is no longer required.
- [ ] Replacement or alternative processes are operational where needed.
- [ ] Data retention and legal hold requirements are addressed.
- [ ] Required data exports and archives are validated.
- [ ] External integrations are disconnected safely.
- [ ] Credentials and service accounts are revoked.
- [ ] DNS, network access, and public endpoints are removed where appropriate.
- [ ] Infrastructure and storage resources are decommissioned.
- [ ] Software licenses and provider contracts are addressed.
- [ ] Required records and audit evidence are preserved.
- [ ] Monitoring and alerting are updated.
- [ ] Decommissioning completion is verified and approved.

**Decommissioning Owner:**

[Name / Role.]

**Decommissioning Approval:**

[Reference.]

**Final Verification Evidence:**

[Link.]

---

# 17. Overall Audit Conclusion

## 17.1 System Condition Summary

| Assessment Area             | Overall Result | Key Concern |
| --------------------------- | -------------- | ----------- |
| Business suitability        | [Assessment]   | [Concern]   |
| Architecture                | [Assessment]   | [Concern]   |
| Code quality                | [Assessment]   | [Concern]   |
| Technology supportability   | [Assessment]   | [Concern]   |
| Database and data integrity | [Assessment]   | [Concern]   |
| Security                    | [Assessment]   | [Concern]   |
| Privacy and data protection | [Assessment]   | [Concern]   |
| Infrastructure              | [Assessment]   | [Concern]   |
| Deployment and operations   | [Assessment]   | [Concern]   |
| Monitoring and recovery     | [Assessment]   | [Concern]   |
| Documentation and ownership | [Assessment]   | [Concern]   |
| Maintainability             | [Assessment]   | [Concern]   |
| Third-party dependencies    | [Assessment]   | [Concern]   |

## 17.2 Overall Assessment

**Overall System Condition:**

[Acceptable / Acceptable with Remediation / High Risk / Critical Risk / Insufficient Evidence.]

**Business Suitability:**

[Assessment.]

**Technical Suitability:**

[Assessment.]

**Security and Operational Suitability:**

[Assessment.]

**Maintainability and Supportability:**

[Assessment.]

**Assessment Confidence:**

[High / Moderate / Limited.]

**Confidence Rationale:**

[Explain evidence quality, assessment coverage, and unresolved limitations.]

## 17.3 Final Recommendation

Select one primary recommendation:

- [ ] Continue operation under existing maintenance arrangements.
- [ ] Continue operation with prioritized remediation.
- [ ] Stabilize the system before further development.
- [ ] Modernize incrementally.
- [ ] Rehost or replatform.
- [ ] Refactor or re-architect.
- [ ] Replace with another system.
- [ ] Retire and decommission.
- [ ] Conduct further assessment before deciding.

**Final Recommendation:**

[Provide a concise recommendation.]

**Key Reasons:**

1. [Reason.]
2. [Reason.]
3. [Reason.]

**Immediate Actions Required:**

[List actions that should not wait for the broader roadmap.]

**Decision Dependencies:**

[Identify unresolved business, technical, legal, financial, or provider decisions.]

---

# 18. Review, Decision, and Approval

## 18.1 Review Checklist

- [ ] Assessment scope is clearly documented.
- [ ] System ownership and business purpose are established or gaps are recorded.
- [ ] Technical inventory is sufficiently complete for the assessment scope.
- [ ] Findings are supported by evidence or clearly marked as unverified.
- [ ] Security and privacy implications are assessed.
- [ ] Business and operational dependencies are considered.
- [ ] Major risks are documented.
- [ ] Modernization alternatives are evaluated.
- [ ] The recommendation is proportionate to the findings.
- [ ] Remediation actions have owners.
- [ ] Residual risks are documented.
- [ ] Continued operation conditions are defined where necessary.
- [ ] Required escalation and approvals are identified.
- [ ] Evidence and supporting records are stored appropriately.

## 18.2 Assessment Review

| Role                        | Name   | Review Result               | Date   | Reference   |
| --------------------------- | ------ | --------------------------- | ------ | ----------- |
| Audit Lead                  | [Name] | [Reviewed / Returned]       | [Date] | [Reference] |
| Technical Lead              | [Name] | [Reviewed / Returned]       | [Date] | [Reference] |
| System Owner                | [Name] | [Reviewed / Returned]       | [Date] | [Reference] |
| Business Owner              | [Name] | [Reviewed / Returned]       | [Date] | [Reference] |
| Security Responsible Person | [Name] | [Reviewed / Returned / N/A] | [Date] | [Reference] |

## 18.3 Management Decision

**Decision:**

[Accept Recommendation / Accept with Conditions / Request Further Assessment / Reject Recommendation.]

**Decision Authority:**

[Name / Role.]

**Decision Rationale:**

[Explain the decision.]

**Approved Strategy:**

[Retain / Remediate / Modernize / Rehost / Refactor / Replace / Retire / Other.]

**Conditions and Constraints:**

[Record conditions, funding dependencies, risk controls, and required approvals.]

**Residual Risk Acceptance Reference:**

[Link to formally approved risk acceptance, where applicable.]

**Decision Date:**

[Date.]

A technical audit recommendation does not itself authorize production changes, accept residual risk, approve expenditure, or authorize decommissioning. Those decisions must follow the applicable governance and business approval processes.

---

# 19. Evidence Register

| Evidence ID | Description                      | Source   | Collection Date | Assessment Area | Storage Reference |
| ----------- | -------------------------------- | -------- | --------------- | --------------- | ----------------- |
| EVD-001     | [Repository / Source Code]       | [Source] | [Date]          | [Area]          | [Reference]       |
| EVD-002     | [Architecture / Configuration]   | [Source] | [Date]          | [Area]          | [Reference]       |
| EVD-003     | [Database / Data]                | [Source] | [Date]          | [Area]          | [Reference]       |
| EVD-004     | [Security Assessment]            | [Source] | [Date]          | [Area]          | [Reference]       |
| EVD-005     | [Infrastructure / Deployment]    | [Source] | [Date]          | [Area]          | [Reference]       |
| EVD-006     | [Incident / Operational Records] | [Source] | [Date]          | [Area]          | [Reference]       |
| EVD-007     | [Documentation / Interviews]     | [Source] | [Date]          | [Area]          | [Reference]       |
| EVD-008     | [Other]                          | [Source] | [Date]          | [Area]          | [Reference]       |

Evidence must be stored in approved repositories with access controls appropriate to its sensitivity. Avoid including credentials, private keys, personal data, or sensitive production data directly in the audit report.

---

# 20. Document History

| Version | Date   | Author   | Change Description                    |
| ------- | ------ | -------- | ------------------------------------- |
| 1.0     | [Date] | [Author] | Initial legacy system audit template. |

---

# Related Engineering Documents

| Document                                               | Purpose                                                               |
| ------------------------------------------------------ | --------------------------------------------------------------------- |
| `01-governance/project-classification.md`              | Defines system classification and risk-based governance requirements. |
| `01-governance/exception-management.md`                | Governs formal exceptions and residual risk acceptance.               |
| `02-development-lifecycle/requirements-engineering.md` | Defines requirements assessment and traceability.                     |
| `03-architecture/architecture-principles.md`           | Defines architecture evaluation principles.                           |
| `03-architecture/application-structure.md`             | Defines application organization and maintainability expectations.    |
| `03-architecture/database-standards.md`                | Defines database engineering requirements.                            |
| `03-architecture/api-standards.md`                     | Defines API engineering and integration requirements.                 |
| `04-security/security-governance.md`                   | Defines security responsibilities and oversight.                      |
| `04-security/application-security.md`                  | Defines application security requirements.                            |
| `04-security/infrastructure-security.md`               | Defines infrastructure security requirements.                         |
| `04-security/data-protection.md`                       | Defines data protection and privacy requirements.                     |
| `04-security/vulnerability-management.md`              | Governs vulnerability identification and remediation.                 |
| `04-security/threat-modeling.md`                       | Supports threat identification and analysis.                          |
| `05-quality-assurance/testing-policy.md`               | Defines testing and verification requirements.                        |
| `05-quality-assurance/code-review.md`                  | Defines code review requirements.                                     |
| `06-devops/git-workflow.md`                            | Defines source-control practices.                                     |
| `06-devops/cicd-standards.md`                          | Defines CI/CD and automation requirements.                            |
| `06-devops/deployment-policy.md`                       | Governs deployment and recovery practices.                            |
| `06-devops/environment-management.md`                  | Defines environment management requirements.                          |
| `06-devops/infrastructure-standards.md`                | Defines infrastructure engineering requirements.                      |
| `07-production-operations/production-readiness.md`     | Defines production readiness and operational acceptance.              |
| `07-production-operations/incident-management.md`      | Governs incident response and follow-up.                              |
| `07-production-operations/backup-and-recovery.md`      | Governs backup and restoration.                                       |
| `07-production-operations/disaster-recovery.md`        | Governs coordinated technology disaster recovery.                     |
| `08-documentation/documentation-policy.md`             | Defines documentation governance.                                     |
| `08-documentation/technical-handover.md`               | Defines technical handover requirements.                              |
| `09-maintenance/maintenance-policy.md`                 | Governs system maintenance.                                           |
| `09-maintenance/technical-debt.md`                     | Defines technical debt identification and management.                 |
| `09-maintenance/dependency-management.md`              | Defines dependency inventory and lifecycle management.                |
| `10-templates/security-assessment.md`                  | Provides a structured security assessment record.                     |
| `10-templates/maintenance-plan.md`                     | Provides a structured maintenance plan.                               |
| `10-templates/architecture-document.md`                | Provides a reusable architecture documentation structure.             |
| `10-templates/technical-handover.md`                   | Provides the technical handover process and record.                   |

---

**End of Template**

**Template Status:** Draft for Approval

This template becomes an approved reusable engineering artifact only after formal review and approval through the applicable document governance process.
