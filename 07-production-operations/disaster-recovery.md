# Disaster Recovery Standard

| Field                   | Value                                                                                                                                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Document ID**         | DI-OPS-DR-001                                                                                                                                                                               |
| **Title**               | Disaster Recovery Standard                                                                                                                                                                  |
| **Document Owner**      | Chief Technology Officer (CTO)                                                                                                                                                              |
| **Approving Authority** | CTO                                                                                                                                                                                         |
| **Version**             | 1.0                                                                                                                                                                                         |
| **Status**              | Draft for Approval                                                                                                                                                                          |
| **Classification**      | Internal                                                                                                                                                                                    |
| **Review Cycle**        | At least annually, and following major disruptions, recovery exercises, or material infrastructure changes                                                                                  |
| **Parent Policy**       | Engineering Policy                                                                                                                                                                          |
| **Related Documents**   | Incident Management, Backup and Recovery, Production Readiness, Monitoring, Logging and Observability, Infrastructure Security, Data Protection, Release Management, Environment Management |

---

## 1. Purpose

This standard establishes the requirements for planning, coordinating, executing, and validating disaster recovery for technology systems and services under Durable Impact's responsibility.

Its objectives are to:

- Restore critical technology services following major disruptions.
- Reduce the impact of infrastructure failures, cyberattacks, environmental events, provider outages, and other significant disruptions.
- Establish recovery priorities based on business impact and service dependencies.
- Define disaster recovery responsibilities, decision authority, and escalation arrangements.
- Ensure that recovery strategies are technically feasible, documented, and tested.
- Coordinate infrastructure recovery with application, database, identity, network, and third-party service restoration.
- Establish controlled failover, recovery, and failback procedures.
- Provide reusable disaster recovery foundations that can be incorporated into applications and infrastructure.
- Improve organizational resilience through exercises, evidence, and continuous improvement.

Disaster recovery shall be treated as a planned operational capability. It must not depend exclusively on the availability of particular individuals, undocumented procedures, or assumptions about cloud-provider resilience.

## 2. Scope

This standard applies to:

- Production applications and business-critical services.
- Hosting infrastructure, cloud environments, servers, and networks.
- Databases, persistent storage, and application data.
- Identity, authentication, and access-management services.
- DNS, certificates, routing, and connectivity dependencies.
- CI/CD systems and infrastructure provisioning capabilities where required for recovery.
- Critical third-party services and external integrations.
- Recovery environments and alternate infrastructure.
- Employees, contractors, and providers with assigned disaster recovery responsibilities.

It covers major disruptions that require coordinated restoration of technology services, whether the disruption originates from infrastructure failure, cyberattack, data loss, environmental events, provider failure, or another cause.

This standard focuses on technology disaster recovery. It does not independently establish a complete organization-wide Business Continuity Management System (BCMS). Business continuity arrangements, including alternative staffing, facilities, manual operations, and organizational crisis management, should be coordinated with the relevant business authorities.

## 3. Relationship with Other Standards

Disaster recovery is part of the broader operational resilience framework.

| Document                       | Responsibility                                                                                         |
| ------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `incident-management.md`       | Governs incident declaration, response coordination, containment, investigation, and incident closure. |
| `backup-and-recovery.md`       | Governs backup protection, restoration, retention, and recovery of data and system components.         |
| `production-readiness.md`      | Establishes production readiness and operational acceptance requirements.                              |
| `monitoring.md`                | Defines service monitoring, health indicators, alerting, and detection.                                |
| `logging-and-observability.md` | Establishes telemetry, diagnostic information, and investigation support.                              |
| `infrastructure-security.md`   | Defines infrastructure security and protection requirements.                                           |
| `deployment-policy.md`         | Governs deployment and controlled restoration of application releases.                                 |
| `environment-management.md`    | Defines environment provisioning, configuration, separation, and management.                           |

Disaster recovery coordinates these capabilities to restore services as a functioning whole.

A backup is not a disaster recovery plan, and the existence of a secondary infrastructure environment does not by itself demonstrate that a service can be recovered.

## 4. Terminology

### 4.1 Disaster

A disaster is a major disruptive event that significantly affects the availability, integrity, or operation of technology services and requires coordinated recovery beyond routine operational procedures.

Examples include:

- Major hosting or infrastructure failure.
- Destruction or unavailability of a primary operating environment.
- Ransomware or widespread infrastructure compromise.
- Significant data corruption or loss.
- Regional cloud or connectivity disruption.
- Critical third-party service failure.
- Physical or environmental damage affecting essential infrastructure.

### 4.2 Disaster Recovery (DR)

Disaster recovery is the coordinated process of restoring technology infrastructure, applications, data, and supporting services following a major disruption.

### 4.3 Business Continuity

Business continuity concerns the ability of the organization to continue delivering essential products and services during and after disruption.

Technology disaster recovery supports business continuity but does not replace it.

### 4.4 Recovery Point Objective (RPO)

RPO defines the maximum acceptable period of data loss measured backward from a disruption.

It is established through business and technical recovery requirements and implemented through the backup and data-protection strategy.

### 4.5 Recovery Time Objective (RTO)

RTO defines the target duration within which a system or service should be restored following disruption.

It includes relevant infrastructure preparation, restoration, validation, and service reactivation activities.

### 4.6 Minimum Business Continuity Objective (MBCO)

MBCO describes the minimum acceptable level of service or operational capability required during a disruption.

For example, a business may accept a limited service that supports essential transactions while non-critical functionality remains unavailable.

### 4.7 Failover

Failover is the controlled transfer of service operation from a primary environment or component to an alternative environment or component.

### 4.8 Failback

Failback is the controlled transfer of service operation from a recovery environment back to the intended primary environment after the original disruption has been addressed.

### 4.9 Recovery Environment

A recovery environment is the infrastructure, platform, or location used to restore or operate services when the primary environment is unavailable or unsuitable.

## 5. Disaster Recovery Principles

All disaster recovery arrangements shall follow these principles:

1. **Business-driven priorities:** Recovery order shall reflect business impact and service criticality.
2. **Dependency awareness:** Services shall be recovered with consideration for the infrastructure and systems they depend on.
3. **Defined authority:** Disaster declaration, failover, restoration, and failback decisions shall have identifiable decision owners.
4. **Technical feasibility:** Recovery objectives shall be supported by actual infrastructure and tested procedures.
5. **Security preservation:** Recovery shall not reintroduce compromised systems, insecure configurations, or unauthorized access.
6. **Data integrity:** Recovered systems shall be validated before normal operations resume.
7. **Controlled execution:** Recovery actions shall follow documented procedures and appropriate approval.
8. **Resilience through preparation:** Recovery capability shall be designed and tested before a disaster occurs.
9. **Proportionality:** Recovery architecture shall reflect system classification, business impact, and available resources.
10. **Continuous improvement:** Exercises, failures, and real incidents shall inform improvements to recovery plans and infrastructure.

## 6. Business Impact and Recovery Requirements

### 6.1 Business Impact Assessment

Systems requiring formal disaster recovery arrangements shall undergo an appropriate business impact assessment.

The assessment shall identify:

- Business services supported by the system.
- Critical business processes and stakeholders.
- Consequences of system unavailability.
- Consequences of data loss or corruption.
- Dependencies on other internal and external services.
- Maximum tolerable disruption where defined by the business.
- Minimum acceptable operating capability during disruption.
- Recovery priorities.
- Legal, regulatory, and contractual requirements.
- Financial, operational, reputational, and customer impacts.

The assessment shall consider more than application availability. A system may be technically operational but unable to support its business purpose because a critical dependency is unavailable.

### 6.2 Service Criticality

Each production system shall have a documented recovery priority based on its business importance and dependencies.

The recovery priority should consider:

- Criticality of supported business processes.
- Number and type of affected users.
- Data sensitivity and integrity requirements.
- Financial and contractual consequences.
- Dependency relationships.
- Available workarounds.
- Expected duration and impact of disruption.

The highest reasonably foreseeable impact shall guide the recovery strategy.

### 6.3 Recovery Objectives

For systems with material business impact, the system owner shall define and obtain approval for:

- RTO.
- RPO.
- Minimum acceptable operating capability, where applicable.
- Recovery priority.
- Relevant recovery scenarios.
- Dependencies and assumptions.

Objectives shall be agreed between the business owner and technical owner, with CTO oversight according to system classification.

Recovery targets shall be realistic and supported by technical capability, provider commitments, staffing, and available resources.

The organization shall not advertise or contractually commit to recovery capabilities that have not been adequately assessed.

### 6.4 Recovery Objective Validation

Recovery objectives shall be validated against:

- Available backup and replication mechanisms.
- Infrastructure provisioning time.
- Application deployment requirements.
- Database restoration or synchronization time.
- Network, DNS, and identity dependencies.
- External service availability.
- Personnel and supplier availability.
- Testing results.

Where an objective cannot be achieved, the gap shall be documented and escalated for a decision on risk treatment, architecture improvement, or business acceptance.

## 7. Disaster Recovery Strategy

### 7.1 Strategy Selection

The recovery strategy shall be selected based on system classification, business impact, RTO, RPO, architecture, operational complexity, and cost.

Possible strategies include:

| Strategy                            | Description                                                                                                       | Typical Consideration                                                                            |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Backup and Restore                  | Rebuild the service and restore data from protected backups.                                                      | Appropriate where longer recovery times are acceptable.                                          |
| Rebuild from Infrastructure as Code | Recreate infrastructure using version-controlled definitions, then restore data and deploy applications.          | Useful for reproducible cloud and infrastructure environments.                                   |
| Pilot Light                         | Maintain essential infrastructure or data services in a minimal recovery state, expanding capacity when required. | Suitable where faster recovery is needed without maintaining full duplicate capacity.            |
| Warm Standby                        | Maintain a partially operational alternative environment that can be scaled or activated during disruption.       | Suitable for systems requiring shorter recovery times.                                           |
| Hot Standby                         | Maintain an alternative environment ready to assume service operation with limited activation work.               | Suitable for critical services with demanding recovery objectives.                               |
| Active-Active                       | Operate multiple environments or locations concurrently.                                                          | Suitable only where architecture, consistency, and operational maturity justify the complexity.  |
| Alternative Provider or Hosting     | Rebuild or migrate service operation to an alternative provider or platform.                                      | Useful where primary-provider dependency presents unacceptable risk and portability is feasible. |
| Manual or Degraded Operation        | Temporarily maintain essential business functions through approved alternative processes.                         | Requires business ownership and controlled reconciliation when normal systems return.            |

No strategy is mandatory for every system.

The chosen strategy shall be documented with its assumptions, limitations, costs, dependencies, and recovery evidence.

### 7.2 Recovery Environment Independence

Where a separate recovery environment is required, its independence from the primary environment shall be assessed.

Considerations include:

- Separate administrative or cloud accounts.
- Independent credentials and access controls.
- Separate network or infrastructure failure domains.
- Independent backup repositories.
- Alternative regional or geographic locations where appropriate.
- Protection against shared provider or dependency failures.
- Availability of required recovery tooling.

A secondary environment that shares all critical failure dependencies with the primary environment may not provide meaningful disaster recovery protection.

### 7.3 Recovery Architecture

The architecture shall identify which components are:

- Recreated through automation.
- Restored from backups.
- Replicated from the primary environment.
- Retrieved from external providers.
- Reconfigured manually.
- Temporarily replaced by alternative services.

The architecture shall also identify the expected consistency and synchronization behavior between primary and recovery environments.

### 7.4 Avoiding Unnecessary Complexity

Disaster recovery architecture shall be proportionate to actual business risk.

A small application may achieve sufficient recovery capability through reliable backups, infrastructure-as-code, documented provisioning, and tested restoration.

A highly critical service may require geographically independent recovery environments, automated failover, or stronger replication mechanisms.

High availability, redundancy, replication, and disaster recovery are related but distinct capabilities. The design shall not assume that one automatically provides the others.

## 8. Recovery Planning and Documentation

### 8.1 Disaster Recovery Plan

Systems requiring formal disaster recovery arrangements shall maintain a documented recovery plan.

The plan shall include:

- System identity and business purpose.
- System owner and technical owner.
- Recovery classification and priority.
- Approved RTO and RPO.
- Recovery scenarios and assumptions.
- Primary and recovery environment details.
- Architecture and dependency information.
- Backup and data restoration references.
- Infrastructure provisioning procedures.
- Application deployment procedures.
- Network, DNS, and identity recovery requirements.
- Third-party dependencies and contact information.
- Recovery roles and decision authority.
- Communication and escalation arrangements.
- Validation and service resumption criteria.
- Failback procedure.
- Known limitations and residual risks.

The plan shall be accessible to authorized recovery personnel even if the primary production environment or normal collaboration systems are unavailable.

### 8.2 Recovery Runbooks

Each significant recovery scenario should have an actionable runbook.

A runbook shall provide ordered steps rather than only high-level descriptions.

Where relevant, it should identify:

- Preconditions and authorization requirements.
- Required tools and access.
- Commands or automation to execute.
- Expected outputs and verification steps.
- Failure conditions and escalation.
- Recovery checkpoints.
- Evidence to record.
- Conditions for proceeding to the next step.

Commands and scripts shall be maintained in controlled repositories where appropriate. Sensitive credentials shall not be embedded in documentation.

### 8.3 Dependency Mapping

Recovery planning shall identify dependencies required to restore a service.

These may include:

- Compute and hosting infrastructure.
- Databases and persistent storage.
- DNS and domain registration.
- TLS certificates and certificate authorities.
- Identity providers and authentication services.
- Secrets and key-management services.
- Network connectivity and firewall rules.
- Container registries and artifact repositories.
- CI/CD and infrastructure provisioning systems.
- External APIs and SaaS platforms.
- Payment, messaging, email, and other business integrations.

The dependency map shall identify critical dependencies, their owners, and available alternatives where relevant.

### 8.4 Documentation Availability

Recovery documentation shall be protected against loss or unavailability of the primary system.

Authorized personnel shall be able to retrieve the necessary plans, recovery instructions, and supplier contacts during a disruption.

For critical systems, a protected secondary copy or alternative access method should be maintained.

## 9. Disaster Declaration and Activation

### 9.1 Declaration Criteria

A disaster recovery plan may be activated when normal operational and incident-response procedures are insufficient to restore the affected service within acceptable business limits.

Activation may be considered when:

- A primary hosting environment is unavailable for a significant or uncertain duration.
- Critical infrastructure is destroyed, compromised, or inaccessible.
- A major cyberattack makes normal production systems unsafe to operate.
- Data loss or corruption requires restoration of an alternative environment.
- A critical supplier cannot restore an essential service within acceptable limits.
- A regional or facility-level disruption affects essential technology services.
- The current environment cannot be trusted or safely recovered in place.

The presence of a major incident does not automatically require disaster recovery activation. The decision shall consider whether an alternative recovery strategy is necessary.

### 9.2 Declaration Authority

The CTO is the primary authority for declaring a technology disaster and authorizing activation of disaster recovery arrangements.

The CTO may formally delegate this authority to an appropriately qualified technical or operational authority.

For Tier 3 systems, disaster declaration and recovery activation require explicit CTO authorization unless immediate action is necessary to prevent imminent serious harm and an emergency authority has been delegated.

Where urgent action is taken under emergency authority, the CTO shall be informed as soon as practicable and the decision documented.

### 9.3 Activation Record

Disaster recovery activation shall be documented with:

- Reason for activation.
- Affected systems and services.
- Incident or disaster reference.
- Current impact and known risks.
- Declaring authority.
- Recovery strategy selected.
- Recovery objectives.
- Assigned recovery lead.
- Initial actions and priorities.

### 9.4 Coordination with Incident Management

Disaster recovery shall operate under or alongside the incident-management process.

The Incident Commander and Recovery Lead shall coordinate their activities.

Incident management remains responsible for overall incident coordination, containment, and investigation. The Recovery Lead coordinates execution of the approved disaster recovery plan.

For a major disaster, the CTO may assign separate personnel to incident command, technical recovery, and business coordination where resources permit.

## 10. Disaster Recovery Execution

### 10.1 Initial Assessment

Following activation, the response team shall establish:

- The extent of the disruption.
- The affected systems and infrastructure.
- Whether the primary environment is safe and recoverable.
- The status of backups and recovery assets.
- Available recovery environments.
- Critical dependencies and external provider status.
- Expected recovery requirements.
- Risks associated with failover or rebuilding.

The recovery strategy shall be adjusted if the original assumptions are no longer valid.

### 10.2 Recovery Prioritization

Systems shall be recovered according to documented business priorities and dependency relationships.

A typical priority sequence may be:

1. Essential recovery access, administrative identities, and security controls.
2. Core infrastructure, networking, DNS, and connectivity.
3. Required secrets, key-management, and identity services.
4. Critical databases and persistent storage.
5. Core backend and application services.
6. Essential external integrations.
7. User-facing interfaces and dependent services.
8. Non-critical functionality and secondary services.

The actual sequence shall follow the architecture. Some components may need to be recovered together to maintain data consistency or service integrity.

### 10.3 Recovery Environment Preparation

Before restoring or activating services, the recovery environment shall be assessed for:

- Infrastructure readiness.
- Access-control configuration.
- Network security.
- Required software and dependencies.
- Available storage and compute capacity.
- Secrets and encryption key availability.
- Monitoring and logging capability.
- Backup access and integrity.
- External connectivity.

The recovery environment shall not inherit compromised configurations or credentials without validation.

### 10.4 Infrastructure Restoration

Infrastructure shall be restored or provisioned using approved infrastructure-as-code, documented procedures, or controlled manual processes.

Where possible, recovery shall use reproducible and version-controlled configurations.

Infrastructure restoration shall include relevant:

- Compute resources.
- Storage.
- Network and firewall configuration.
- DNS and routing.
- Identity and access controls.
- Certificates and TLS configuration.
- Runtime environments.
- Supporting platform services.

Configuration shall be reviewed to ensure that security controls remain effective.

### 10.5 Application and Data Restoration

Application and data recovery shall follow the approved backup and recovery procedures.

The team shall:

- Restore or synchronize required data.
- Deploy known-good application versions.
- Apply compatible configuration.
- Verify database and file consistency.
- Restore required integrations.
- Validate application functionality.
- Confirm that no known compromised artifacts or configurations are reintroduced.

### 10.6 Failover

Failover may be performed where the selected recovery strategy supports operation from an alternative environment.

Before failover, the responsible authority shall assess:

- Readiness of the target environment.
- Data synchronization status.
- Risk of split-brain operation or conflicting writes.
- DNS and routing implications.
- External integration behavior.
- User and customer impact.
- Security and monitoring readiness.
- Conditions for reversing the change.

Automated failover may be used where it has been appropriately designed and tested.

Automatic failover shall not be assumed safe for all architectures, especially where database consistency, transactional integrity, or security compromise is involved.

### 10.7 Degraded Service Operation

Where full restoration is not immediately possible, an approved minimum service may be activated.

Degraded operation shall define:

- Available functionality.
- Unavailable functionality.
- Operational limitations.
- Data consistency and reconciliation requirements.
- Security controls that remain mandatory.
- Communication to affected users and stakeholders.
- Conditions for returning to full service.

Business owners shall approve relevant business workarounds.

Business acceptance shall not override mandatory security, legal, or data-integrity requirements.

## 11. Recovery Validation and Service Resumption

### 11.1 Technical Validation

Before normal service is resumed, the Recovery Lead shall ensure that relevant validation has been completed.

Validation should include:

- Infrastructure and network availability.
- Application health and readiness.
- Database consistency.
- File and object integrity.
- Authentication and authorization.
- Critical integrations.
- Security configuration.
- Monitoring, logging, and alerting.
- Performance and capacity appropriate to the recovery environment.
- Required business transactions or workflows.

### 11.2 Security Validation

Where the disruption involved compromise or suspected malicious activity, the recovery environment shall be assessed for residual threats.

This may include:

- Rebuilding from trusted images or artifacts.
- Rotating compromised credentials and secrets.
- Removing unauthorized accounts or persistence mechanisms.
- Revalidating privileged access.
- Applying relevant security patches.
- Reviewing network exposure.
- Verifying security logging and monitoring.

A recovered system shall not be considered trustworthy solely because it is technically operational.

### 11.3 Business Validation

The Business or Service Owner shall confirm that essential business processes can operate at the required level.

Where relevant, this may include transaction reconciliation, data completeness checks, and validation of customer-facing workflows.

### 11.4 Authorization to Resume Normal Operations

The Recovery Lead shall provide technical evidence that recovery requirements have been met.

The CTO or formally delegated authority shall authorize normal service resumption according to system classification and applicable release governance.

For Tier 3 systems, explicit CTO authorization is required.

Where service resumes in a limited or degraded mode, the remaining limitations and accepted risks shall be documented.

### 11.5 Recovery Record

The recovery record shall include:

- Activation and decision timestamps.
- Recovery strategy used.
- Systems and components restored.
- Backup or replication sources used.
- Actual recovery duration.
- Actual recovery point and any data loss.
- Validation results.
- Outstanding issues.
- Authorization to resume service.
- Relevant evidence and follow-up actions.

## 12. Failback and Return to Normal Operations

### 12.1 Failback Planning

Where a recovery environment has temporarily assumed service operation, a controlled failback plan shall be established before returning to the primary environment.

Failback shall not be performed automatically merely because the original environment becomes available.

The decision shall consider:

- Whether the original cause of disruption has been resolved.
- Whether the primary environment is secure and trustworthy.
- Whether data can be synchronized safely.
- Whether changes made during recovery can be preserved.
- Whether service interruption is required.
- Whether DNS, routing, certificates, or integrations must change.
- Whether the original environment has sufficient capacity.
- Whether rollback to the recovery environment remains possible.

### 12.2 Data Synchronization

Before failback, data synchronization and consistency shall be assessed.

The procedure shall prevent:

- Loss of transactions created during recovery operation.
- Conflicting writes.
- Duplicate processing.
- Inconsistent database and file states.
- Unintended overwrite of newer data.

Where the application handles financial or other critical transactions, reconciliation shall be performed as required.

### 12.3 Failback Authorization

Failback shall require authorization from the responsible technical authority and the relevant business owner where business operations are affected.

For Tier 3 systems, explicit CTO authorization is required.

### 12.4 Post-Failback Validation

After failback, the team shall verify:

- Primary environment functionality.
- Data consistency.
- Application and infrastructure health.
- Security controls.
- External integrations.
- Monitoring and alerting.
- Normal operational ownership.
- Backup and recovery protection.

The temporary recovery environment shall remain available until the responsible authority determines that it is no longer required and its decommissioning is safe.

## 13. Third-Party and Cloud Provider Dependencies

### 13.1 Provider Dependency Assessment

Disaster recovery planning shall identify critical third-party dependencies, including:

- Cloud hosting and compute providers.
- Database and storage providers.
- DNS and domain providers.
- Identity and authentication providers.
- Network and connectivity providers.
- Payment and financial service providers.
- Email, messaging, and communication platforms.
- Critical SaaS and business platforms.

### 13.2 Shared Responsibility

The organization shall understand which recovery responsibilities belong to the provider and which remain with Durable Impact.

Provider availability, redundancy, and backup features shall not automatically be treated as sufficient disaster recovery capability.

Relevant contractual commitments, service documentation, and recovery limitations shall be reviewed.

### 13.3 Provider Outage Response

Where a critical provider is unavailable, the responsible owner shall assess:

- Provider-reported incident scope.
- Expected restoration information.
- Impact on dependent services.
- Availability of alternative providers or infrastructure.
- Data portability and export capabilities.
- Identity, networking, and configuration dependencies.
- Whether the current recovery strategy remains feasible.

Migration to an alternative provider shall be considered only where technically and commercially justified. It shall not be assumed that every system can be moved immediately without data, compatibility, or contractual constraints.

### 13.4 Provider Recovery Evidence

For critical provider dependencies, relevant evidence may include:

- Documented provider recovery capabilities.
- Contractual recovery commitments.
- Service availability arrangements.
- Provider incident notifications.
- Data export and portability procedures.
- Results of relevant recovery tests.

## 14. Security and Privacy During Disaster Recovery

Disaster recovery activities shall comply with the organization's security and data-protection standards.

Specific requirements include:

- Recovery infrastructure shall use approved security configurations.
- Emergency access shall be controlled and documented.
- Credentials and keys shall be retrieved through approved secure mechanisms.
- Recovery environments shall not expose sensitive services unnecessarily.
- Backups and replicated data shall retain appropriate protection.
- Personal and confidential data shall remain protected during restoration and testing.
- Temporary recovery infrastructure shall be secured and monitored.
- Untrusted software, images, and configurations shall not be reintroduced.
- Access permissions shall be reviewed after recovery.
- Temporary credentials and emergency access arrangements shall be revoked or normalized when no longer required.

Disaster conditions do not create a general exemption from security and privacy requirements.

## 15. Disaster Recovery Testing and Exercises

### 15.1 Testing Objectives

Disaster recovery arrangements shall be tested to establish whether the organization can execute the documented recovery strategy.

Testing shall evaluate:

- Whether the recovery plan is complete and accessible.
- Whether assigned personnel understand their responsibilities.
- Whether recovery infrastructure can be provisioned or activated.
- Whether required backups and dependencies are available.
- Whether systems can be restored in the intended sequence.
- Whether RTO and RPO targets are achievable.
- Whether security controls remain effective.
- Whether communication and decision-making work as expected.
- Whether failback can be completed safely.

### 15.2 Exercise Types

Testing may include:

| Exercise Type             | Description                                                                                                    |
| ------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Plan Review               | Review the recovery plan, contacts, assumptions, and dependencies without executing technical changes.         |
| Tabletop Exercise         | Walk through a disaster scenario and evaluate decisions, coordination, and procedures.                         |
| Technical Component Test  | Test selected recovery components, such as database restoration, infrastructure provisioning, or DNS recovery. |
| Partial Recovery Exercise | Restore selected application components or dependencies in an isolated environment.                            |
| Full Recovery Exercise    | Execute a coordinated recovery of the system or service within a controlled scope.                             |
| Failover Exercise         | Validate transfer of service to an alternative environment.                                                    |
| Failback Exercise         | Validate safe return from the recovery environment to the intended primary environment.                        |

The selected exercise type shall reflect system criticality, architecture, cost, and operational risk.

### 15.3 Exercise Frequency

Testing frequency shall be determined by system classification, business requirements, architecture changes, and recovery risk.

Tier 3 systems shall undergo comprehensive recovery exercises at an interval approved by the CTO and appropriate to their criticality.

Tier 1 and Tier 2 systems shall receive proportionate exercises that provide reasonable assurance of recovery capability.

Exercises shall also be conducted after material changes to:

- Infrastructure architecture.
- Recovery locations or providers.
- Database and storage technology.
- Identity and network dependencies.
- Recovery objectives.
- Recovery procedures.
- Critical application dependencies.

### 15.4 Exercise Safety

Recovery exercises shall be planned to avoid unintended production impact.

Where production failover or live recovery testing is necessary, it shall require explicit authorization, risk assessment, communication, and a defined termination or rollback procedure.

Testing shall not expose production data or credentials unnecessarily.

### 15.5 Exercise Evidence

Each significant exercise shall document:

- Scenario and scope.
- Systems and dependencies involved.
- Participants and assigned roles.
- Recovery strategy tested.
- Start and completion times.
- Recovery points and data consistency results.
- Actual recovery duration.
- Deviations from approved objectives.
- Problems and decisions.
- Lessons learned.
- Corrective actions and owners.

Failed or incomplete exercises shall result in tracked remediation actions.

## 16. Reusable Disaster Recovery Infrastructure

Durable Impact shall progressively establish reusable disaster recovery infrastructure that can be incorporated into applications and technology environments.

The objective is to provide implementation-ready foundations, automation, templates, and procedures rather than requiring every project to independently design a complete recovery framework.

These assets represent intended shared capabilities. Their implementation and maturity shall be tracked rather than assumed.

### 16.1 Standard Recovery Architecture Templates

Reusable architecture templates should cover common web application configurations, including:

- Frontend application hosting.
- Backend/API services.
- Relational and non-relational databases.
- Object and file storage.
- Background workers and queues.
- Identity and authentication dependencies.
- DNS and TLS.
- Monitoring and logging.
- External service integrations.

Each template should identify primary and recovery components, dependencies, recovery assumptions, and required configuration.

### 16.2 Infrastructure-as-Code Recovery Modules

Reusable infrastructure modules should support, where appropriate:

- Recovery environment provisioning.
- Network and firewall configuration.
- Compute and runtime resources.
- Database and storage services.
- DNS and routing.
- TLS and certificate configuration.
- Identity and access configuration.
- Monitoring and telemetry.
- Recovery-specific environment variables and configuration.

Modules shall be version-controlled, reviewed, documented, and tested.

### 16.3 Environment Provisioning and Activation

Reusable workflows should support:

- Creation of recovery environments.
- Configuration of environment-specific resources.
- Secure retrieval of required secrets.
- Controlled deployment of application artifacts.
- Database and storage restoration.
- Health and readiness checks.
- Recovery environment validation.
- Controlled activation and deactivation.

Recovery provisioning should use the same approved infrastructure definitions as normal deployment where practical, with controlled differences for recovery capacity and configuration.

### 16.4 Recovery Orchestration

Where appropriate, reusable orchestration workflows should support:

- Dependency-aware recovery sequencing.
- Recovery status tracking.
- Approval checkpoints.
- Backup and replication verification.
- Infrastructure provisioning.
- Application deployment.
- Data restoration.
- Health and integrity checks.
- Evidence collection.
- Recovery completion reporting.

Automation shall not independently execute destructive or business-critical actions without appropriate authorization and safeguards.

### 16.5 Failover and Failback Modules

Where the architecture supports automated failover, reusable components may provide:

- Health and readiness validation.
- Traffic or routing changes.
- DNS updates.
- Database promotion or replication management.
- External integration switching.
- Controlled service activation.
- Failback preparation and verification.

Failover and failback automation shall be tested against split-brain conditions, stale data, conflicting writes, and partial recovery scenarios where relevant.

### 16.6 Recovery Plan Templates

The shared framework should include reusable templates for:

- System recovery plan.
- Business impact and recovery requirements.
- Recovery dependency map.
- Recovery runbook.
- Disaster activation record.
- Recovery execution log.
- Failover and failback checklist.
- Disaster recovery exercise report.
- Recovery gap and remediation register.

### 16.7 CI/CD and Artifact Recovery

The recovery framework should ensure that required application artifacts and deployment assets remain accessible during a primary infrastructure disruption.

This may require:

- Protected source code repositories.
- Independent access to critical build and deployment definitions.
- Versioned infrastructure-as-code.
- Reproducible build processes.
- Protected artifact registries or alternative artifact retrieval.
- Secure access to package and dependency sources.
- Documented recovery of CI/CD credentials and service identities.

Where possible, recovery should deploy verified artifacts rather than relying on an untested rebuild during a disaster.

### 16.8 Recovery Capability Governance

Reusable recovery assets shall:

- Have an assigned owner.
- Be version-controlled.
- Include supported platform and technology information.
- Use secure defaults.
- Be tested before production use.
- Include operational documentation.
- Support controlled upgrades.
- Have documented limitations.
- Be reviewed following relevant incidents and exercises.

## 17. Recovery Performance and Reporting

The organization should assess disaster recovery effectiveness using relevant measures.

Possible measures include:

- Percentage of critical systems with documented recovery plans.
- Percentage of critical dependencies with identified recovery arrangements.
- Recovery exercises completed against plan.
- Actual versus approved RTO.
- Actual versus approved RPO.
- Number and severity of recovery test failures.
- Number of unresolved recovery gaps.
- Time required to provision recovery infrastructure.
- Successful completion of failover and failback exercises.
- Corrective-action completion and recurrence.

Metrics shall be interpreted in context.

A recovery target achieved in a limited exercise does not necessarily prove that the same result can be achieved under a real disaster with unavailable personnel, providers, or supporting infrastructure.

## 18. Responsibilities

| Role                          | Responsibility                                                                                                                                 |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| CTO                           | Owns this standard, oversees disaster recovery governance, approves Tier 3 recovery activation, and authorizes significant recovery decisions. |
| Business / Service Owner      | Defines business priorities, acceptable degraded operation, and recovery requirements.                                                         |
| Technical Lead / System Owner | Maintains the system recovery plan, architecture dependencies, and technical recovery readiness.                                               |
| Recovery Lead                 | Coordinates recovery execution, tracks progress, and validates recovery completion.                                                            |
| Incident Commander            | Coordinates the overall incident and ensures recovery activities remain aligned with incident response.                                        |
| DevOps / Infrastructure Owner | Maintains recovery infrastructure, provisioning automation, infrastructure configuration, and operational tooling.                             |
| Developer                     | Supports application restoration, deployment, data integrity, and application-level validation.                                                |
| Database Specialist           | Supports database restoration, replication, consistency, and transaction validation where applicable.                                          |
| Security Reviewer             | Reviews security implications of recovery, compromised environments, access, and restoration controls where required.                          |
| External Provider             | Performs agreed recovery responsibilities under applicable service and contractual arrangements.                                               |

Roles may be combined in a lean team, provided that accountability remains clear and appropriate review and authorization are preserved for critical systems.

## 19. Risk-Based Requirements

Disaster recovery capabilities shall reflect the classification defined in `01-governance/project-classification.md`.

| Area                  | Tier 1 — Standard                                  | Tier 2 — Sensitive                                              | Tier 3 — Critical                                                                                        |
| --------------------- | -------------------------------------------------- | --------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Recovery planning     | Documented recovery approach.                      | Formal recovery plan covering critical dependencies.            | Comprehensive recovery plan with coordinated technical and business priorities.                          |
| Recovery objectives   | Appropriate recovery expectations.                 | Approved RTO and RPO where required.                            | Explicit, approved, and technically validated RTO, RPO, and minimum service objectives where applicable. |
| Recovery architecture | Backup and restore or reproducible rebuild.        | Documented alternative recovery capability appropriate to risk. | Stronger independent recovery capability aligned with critical service requirements.                     |
| Dependency management | Major dependencies identified.                     | Critical dependencies documented and assessed.                  | Critical dependency map with recovery alternatives or documented limitations.                            |
| Failover              | Controlled manual restoration where appropriate.   | Defined failover procedure where required.                      | Tested failover strategy where required by recovery objectives.                                          |
| Security              | Appropriate protection of recovery infrastructure. | Documented security validation and access controls.             | Stronger segregation, integrity validation, and recovery security oversight.                             |
| Exercises             | Proportionate recovery verification.               | Periodic technical and coordination exercises.                  | Comprehensive recovery exercises covering critical dependencies and recovery objectives.                 |
| Authorization         | Technical owner or delegated authority.            | Appropriate technical and CTO escalation.                       | Explicit CTO authorization for disaster activation and return to normal operations.                      |
| Evidence              | Recovery procedures and test records.              | Documented execution and exercise evidence.                     | Detailed recovery evidence, formal review, and tracked remediation.                                      |

These requirements are minimum expectations. Additional controls may be necessary due to business impact, contracts, legal obligations, security threats, or technical dependencies.

## 20. Documentation and Records

The following records shall be maintained according to system risk:

- Business impact assessment or equivalent recovery justification.
- System recovery classification and priority.
- Approved recovery objectives.
- Disaster recovery plan.
- Architecture and dependency maps.
- Recovery runbooks.
- Provider recovery information and commitments.
- Recovery environment configuration.
- Recovery exercise reports.
- Failover and failback records.
- Disaster activation and closure records.
- Recovery performance results.
- Outstanding risks and corrective actions.

Recovery documentation and evidence shall be stored in protected repositories and remain accessible to authorized personnel during a primary environment disruption.

## 21. Exceptions and Non-Compliance

Any deviation from mandatory requirements shall follow `01-governance/exception-management.md`.

An exception request shall identify:

- The affected system and classification.
- The disaster recovery requirement that cannot be met.
- The technical or business reason.
- The resulting continuity, security, data-integrity, and operational risks.
- Compensating measures.
- The responsible owner.
- The remediation or reassessment plan.

Applicable legal, regulatory, and contractual obligations cannot be waived through an internal technical exception.

Unapproved deviations, unsupported recovery commitments, and failure to maintain required recovery capabilities shall be addressed through the relevant engineering governance process.

## 22. Review and Continuous Improvement

This standard shall be reviewed at least annually and following:

- Significant technology or infrastructure changes.
- Major incidents or disasters.
- Failed recovery exercises.
- Changes to critical business services.
- Changes in hosting or third-party dependencies.
- Material changes to recovery objectives.
- Significant security or data-protection findings.
- Changes to applicable legal, regulatory, or contractual requirements.

Lessons learned shall be incorporated into recovery architecture, automation, documentation, training, and shared DevOps capabilities.

## 23. References and Standards

The following references inform this standard. Their inclusion does not imply certification, full compliance, or automatic adoption of every provision.

| Reference                                                                                                           | Relevance                                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| ISO/IEC 27031:2025 — Cybersecurity: Information and Communication Technology Readiness for Business Continuity      | Current guidance on ICT readiness, recovery capabilities, RTO, RPO, and alignment between technology recovery and business continuity. |
| ISO 22301:2019 — Security and Resilience: Business Continuity Management Systems                                    | Requirements for establishing and improving an organizational business continuity management system.                                   |
| ISO 22313:2020 — Security and Resilience: Business Continuity Management Systems — Guidance on the Use of ISO 22301 | Guidance for applying business continuity management practices proportionately across organizations.                                   |
| NIST SP 800-34 Rev. 1 — Contingency Planning Guide for Federal Information Systems                                  | Guidance on impact assessment, recovery strategies, contingency plans, exercises, and plan maintenance.                                |
| NIST SP 800-184 — Guide for Cybersecurity Event Recovery                                                            | Guidance on recovery planning, prioritization, playbooks, testing, and continuous improvement following cybersecurity events.          |
| NIST SP 800-53 Rev. 5 — Contingency Planning (CP) family                                                            | Security controls for contingency planning, recovery, alternate processing, and testing.                                               |

The CTO shall determine which external references are formally adopted and record their applicable versions and scope in `01-governance/standards-register.md`.

## 24. Approval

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
