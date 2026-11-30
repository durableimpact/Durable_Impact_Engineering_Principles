# Incident Management Standard

| Field                   | Value                                                                                                                                                                                   |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Document ID**         | DI-OPS-INC-001                                                                                                                                                                          |
| **Title**               | Incident Management Standard                                                                                                                                                            |
| **Document Owner**      | Chief Technology Officer (CTO)                                                                                                                                                          |
| **Approving Authority** | CTO                                                                                                                                                                                     |
| **Version**             | 1.0                                                                                                                                                                                     |
| **Status**              | Draft for Approval                                                                                                                                                                      |
| **Classification**      | Internal                                                                                                                                                                                |
| **Review Cycle**        | At least annually, and following significant incidents or material changes to the operational environment                                                                               |
| **Parent Policy**       | Engineering Policy                                                                                                                                                                      |
| **Related Documents**   | Security Governance, Vulnerability Management, Monitoring, Logging and Observability, Production Readiness, Backup and Recovery, Disaster Recovery, Data Protection, Release Management |

---

## 1. Purpose

This standard establishes a consistent approach to identifying, reporting, assessing, coordinating, resolving, and learning from incidents affecting systems and services under Durable Impact's responsibility.

Its objectives are to:

- Minimize the operational, financial, security, legal, and reputational impact of incidents.
- Establish clear responsibilities and decision-making authority during incident response.
- Ensure incidents are detected, reported, assessed, and escalated appropriately.
- Restore affected services and business operations safely.
- Protect information, preserve relevant evidence, and support investigations.
- Coordinate technical response with business, security, privacy, legal, and external stakeholders where necessary.
- Establish repeatable response procedures and reusable incident-management capabilities.
- Identify root causes and implement corrective actions to reduce recurrence.

Incident management shall be treated as an ongoing organizational capability rather than an activity initiated only after a major failure.

## 2. Scope

This standard applies to:

- Production applications, APIs, databases, and supporting services.
- Cloud infrastructure, hosting environments, networks, and deployment platforms.
- Business-critical integrations and third-party services.
- Information assets and data processed or stored by systems under Durable Impact's responsibility.
- Development and testing environments where an event creates material security, privacy, operational, or business risk.
- Employees, contractors, development partners, and service providers with incident-management responsibilities.

The standard covers both technology-related and business-impacting incidents where they affect systems or services within scope.

External service providers shall be managed according to applicable contracts, service agreements, and the organization's actual authority over the affected service.

## 3. Incident Management Principles

Incident response shall follow these principles:

1. **Protect people and business interests:** Prioritize safety, critical business operations, and the prevention of material harm.
2. **Act promptly:** Report and assess suspected incidents without waiting for complete technical certainty.
3. **Establish accountability:** Assign an incident lead and clearly identify decision authority.
4. **Contain before damage escalates:** Take proportionate action to limit ongoing impact.
5. **Preserve evidence:** Avoid unnecessary destruction or alteration of information needed for investigation.
6. **Protect information:** Maintain confidentiality and integrity throughout response activities.
7. **Coordinate response:** Ensure technical and business decisions are aligned.
8. **Recover safely:** Restore services only when recovery conditions are understood and appropriate controls are in place.
9. **Communicate responsibly:** Provide accurate, authorized, and timely information to relevant stakeholders.
10. **Learn and improve:** Convert incident findings into measurable corrective actions.

Response activities may be iterative. Investigation, containment, recovery, and communication may overlap depending on the nature and urgency of the incident.

## 4. Terminology

### 4.1 Event

An event is an observable occurrence involving a system, service, user, infrastructure component, or business process.

Examples include an application error, failed login, unusual network activity, service restart, or database connection failure.

An event does not necessarily indicate an incident.

### 4.2 Incident

An incident is an event, or series of related events, that has caused or threatens to cause an unacceptable impact on the confidentiality, integrity, availability, safety, or proper operation of a system, service, information asset, or business process.

### 4.3 Security Incident

A security incident is an incident involving an actual or reasonably suspected compromise of information security, including unauthorized access, disclosure, alteration, destruction, or disruption.

### 4.4 Privacy Incident

A privacy incident involves an actual or reasonably suspected event affecting personal data or the rights and interests of individuals in connection with its processing.

A privacy incident may also constitute a security incident, but the two classifications are not identical.

### 4.5 Major Incident

A major incident is an incident whose actual or reasonably foreseeable impact requires elevated coordination, decision-making authority, and organizational attention.

### 4.6 Incident Commander

The Incident Commander is the person assigned to coordinate the response, maintain situational awareness, organize activities, and ensure decisions and actions are documented.

The role does not automatically confer authority to make every business, legal, security, or infrastructure decision. Those powers remain subject to delegated authority.

### 4.7 Root Cause

Root cause refers to an underlying condition or combination of conditions that contributed to an incident. It may involve technical defects, process failures, configuration errors, human actions, supplier failures, or systemic weaknesses.

## 5. Incident Categories

Incidents shall be classified according to their nature. More than one category may apply.

| Category                            | Examples                                                                                           |
| ----------------------------------- | -------------------------------------------------------------------------------------------------- |
| Availability and Service Disruption | Application outage, API unavailability, infrastructure failure, denial-of-service activity.        |
| Security Compromise                 | Unauthorized access, account compromise, malware, exploitation, privilege abuse.                   |
| Data Integrity and Loss             | Corrupted records, accidental deletion, failed migration, unauthorized modification, data loss.    |
| Privacy and Data Exposure           | Personal data disclosure, unauthorized export, misdirected information, exposed backups.           |
| Infrastructure and Platform         | Cloud outage, server compromise, network failure, storage exhaustion.                              |
| Application and Software            | Critical application defect, failed deployment, widespread processing errors.                      |
| Third-Party and Supply Chain        | Compromised dependency, provider outage, supplier security incident, integration failure.          |
| Business Process                    | Failed critical workflow, payment-processing disruption, incorrect business processing.            |
| Physical or Environmental           | Loss of access to facilities, physical damage to infrastructure, power or connectivity disruption. |

The category identifies the nature of the incident. Severity shall be assessed separately.

## 6. Incident Severity and Prioritization

### 6.1 Severity Assessment

Incidents shall be assigned a severity level based on actual and reasonably foreseeable impact.

Assessment shall consider:

- Number and type of affected users or customers.
- Business services and processes affected.
- Duration and extent of disruption.
- Confidentiality, integrity, and availability impact.
- Sensitivity and volume of affected information.
- Potential financial or contractual consequences.
- Legal or regulatory implications.
- Security compromise and potential attacker access.
- Dependencies and downstream services.
- Availability of safe workarounds.
- Potential for impact to escalate.

The highest reasonably applicable impact dimension shall guide severity. An incident shall not be classified as low merely because its full impact has not yet been established.

### 6.2 Severity Levels

| Severity             | Description                                                                                                                                                                                                                                                                | Typical Examples                                                                                                                            |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **SEV-1 — Critical** | Severe or widespread impact requiring immediate senior coordination. Critical business services are unavailable or materially compromised, sensitive information may be exposed at significant scale, or there is an immediate and serious security or operational threat. | Critical production outage, confirmed major data breach, ransomware affecting essential services, compromise of privileged infrastructure.  |
| **SEV-2 — High**     | Significant impact affecting important services, users, data, or business operations. Rapid coordinated response is required to prevent further harm.                                                                                                                      | Major application degradation, confirmed unauthorized access to sensitive systems, substantial data corruption, serious third-party outage. |
| **SEV-3 — Moderate** | Limited but material impact affecting a component, subset of users, or non-critical process. Response can be managed by the responsible technical team with appropriate oversight.                                                                                         | Localized service failure, contained security event, recoverable data inconsistency, limited integration disruption.                        |
| **SEV-4 — Low**      | Minor impact with limited operational consequences and no indication of significant security, privacy, or data-integrity compromise.                                                                                                                                       | Isolated non-critical defect, minor service interruption, low-impact operational anomaly.                                                   |

These levels provide a common prioritization model. They do not prescribe universal response deadlines or service-level commitments.

Applicable contractual, legal, and regulatory reporting or response requirements shall be handled separately and take precedence where they impose stricter obligations.

### 6.3 Reassessment

Severity shall be reassessed when new information becomes available.

An incident may be escalated or downgraded when its scope, impact, or likelihood of further harm changes.

Downgrading shall be documented with its rationale.

## 7. Incident Reporting and Detection

### 7.1 Reporting Sources

Incidents may be identified through:

- Automated monitoring and security detection.
- Application, infrastructure, and database alerts.
- User, employee, or customer reports.
- Internal technical investigations.
- Vulnerability disclosures.
- Third-party or hosting-provider notifications.
- External security researchers or other trusted sources.
- Business process failures or operational reviews.

### 7.2 Reporting Expectations

Anyone who becomes aware of a suspected incident shall report it through the designated incident-reporting channel or directly to the responsible technical authority.

Reports should include, where available:

- What happened or was observed.
- When it occurred or was first detected.
- Affected systems or services.
- Known or suspected impact.
- Relevant logs, screenshots, alerts, or other evidence.
- Actions already taken.
- The reporting person's contact details.

Reports shall not be delayed merely because the reporter cannot establish the root cause or confirm that an incident has occurred.

### 7.3 Initial Handling

The receiving person shall ensure that a credible report is assessed and routed to the appropriate technical or operational owner.

Where there is a reasonable possibility of material harm, the matter shall be escalated for incident assessment.

A suspected incident may be tracked as an investigation until enough information is available to determine whether it should be formally declared.

### 7.4 No Retaliation for Good-Faith Reporting

Personnel shall be encouraged to report suspected incidents promptly and in good faith.

Reporting an incident, including one caused by an unintentional mistake, shall not by itself be treated as evidence of misconduct.

## 8. Incident Response Lifecycle

Durable Impact shall maintain a repeatable incident response process aligned with recognized incident-management practices.

The lifecycle consists of the following activities:

1. Preparation and readiness.
2. Detection and reporting.
3. Triage, assessment, and declaration.
4. Coordination and containment.
5. Investigation and eradication.
6. Recovery and validation.
7. Closure and lessons learned.

These activities are not necessarily strictly sequential. Some may be performed concurrently or repeated as the incident evolves.

### 8.1 Preparation and Readiness

Before incidents occur, systems and teams shall establish appropriate response capabilities.

Preparation should include:

- Named technical and operational owners.
- Defined escalation and decision authority.
- Reliable incident-reporting channels.
- Access to relevant logs, monitoring, and diagnostic information.
- Backup and recovery procedures.
- Contact information for critical suppliers and service providers.
- Secure communication channels for incident coordination.
- Documented procedures for high-impact or recurring scenarios.
- Appropriate access to emergency credentials and recovery capabilities.
- Incident records and evidence-handling procedures.

Preparation requirements shall reflect the system's classification and operational dependencies.

### 8.2 Detection and Reporting

Relevant events shall be identified through monitoring, security controls, operational reporting, and other available sources.

Detection shall be followed by an appropriate assessment rather than an automatic assumption that every alert represents a confirmed incident.

The reporting and initial assessment process shall preserve the information needed to establish what happened and when.

### 8.3 Triage, Assessment, and Declaration

The responsible technical authority shall assess the reported event to determine:

- Whether an incident has occurred or is reasonably suspected.
- The affected assets and services.
- The incident category.
- Actual and potential impact.
- Initial severity.
- Whether immediate containment is necessary.
- Whether privacy, security, legal, or contractual escalation is required.
- Whether external assistance is needed.

When an incident is declared, an incident record shall be created and an Incident Commander assigned.

For SEV-1 and SEV-2 incidents, formal coordination shall be established promptly. Where no dedicated response team exists, the CTO or delegated authority shall assign suitable personnel.

### 8.4 Coordination and Containment

The response team shall take proportionate measures to limit the impact and prevent further damage.

Possible containment actions include:

- Isolating affected infrastructure.
- Disabling compromised accounts or credentials.
- Revoking sessions, tokens, or keys.
- Restricting network or application access.
- Disabling vulnerable functionality.
- Suspending affected integrations.
- Applying emergency configuration changes.
- Temporarily taking affected services offline.
- Restricting access to affected data or systems.

Containment decisions shall consider operational consequences, evidence preservation, dependencies, and recovery requirements.

Actions with significant business impact or irreversible consequences shall be approved by the appropriate authority unless immediate action is necessary to prevent imminent serious harm and the responder has delegated emergency authority.

Where urgent action is taken, the decision, rationale, scope, and outcome shall be documented and escalated as soon as practicable.

### 8.5 Investigation and Eradication

The response team shall investigate the incident to understand its cause, scope, impact, and persistence.

Investigation may include:

- Reviewing application and infrastructure logs.
- Examining security and authentication records.
- Identifying affected users, accounts, systems, and data.
- Reviewing recent code, configuration, and deployment changes.
- Examining dependencies and third-party notifications.
- Identifying exploited vulnerabilities or misconfigurations.
- Determining whether unauthorized access or data exfiltration occurred.
- Identifying persistence mechanisms or compromised credentials.
- Assessing the integrity of affected systems and records.

Eradication actions may include:

- Removing malicious software or unauthorized access mechanisms.
- Patching exploited vulnerabilities.
- Correcting insecure configurations.
- Rotating or revoking compromised credentials.
- Rebuilding affected systems from trusted sources.
- Removing unauthorized accounts, keys, or integrations.
- Correcting defective application or infrastructure changes.

Investigation findings shall distinguish confirmed facts from assumptions and unresolved questions.

### 8.6 Recovery and Validation

Recovery shall restore affected services and systems to a trustworthy operating state.

Recovery activities may include:

- Restoring data from verified backups.
- Redeploying known-good application versions.
- Rebuilding compromised infrastructure.
- Applying corrected configurations.
- Revalidating database integrity.
- Reconnecting integrations.
- Restoring accounts and permissions.
- Monitoring for recurring or residual malicious activity.

Before restoring normal operations, the responsible technical authority shall establish that:

- The immediate cause or threat has been sufficiently addressed.
- Restored systems are operating as intended.
- Relevant security controls are effective.
- Data integrity has been assessed.
- Required dependencies are available.
- Recovery does not reintroduce the original vulnerability or compromise.
- Appropriate monitoring and escalation are in place.

Recovery shall follow the applicable backup, disaster recovery, deployment, and production-readiness requirements.

### 8.7 Closure and Lessons Learned

An incident may be closed when:

- Immediate response actions are complete.
- Affected services have been restored or an accepted alternative is in operation.
- Outstanding risks have been documented and assigned.
- Required stakeholders have been informed.
- Relevant evidence and incident records have been retained.
- Corrective actions have been created and assigned.
- Required legal, privacy, contractual, and security follow-up has been initiated.

Closure does not require every long-term corrective action to be completed. Those actions shall remain tracked until resolved or formally accepted through the appropriate governance process.

## 9. Incident Roles and Decision Authority

### 9.1 CTO

The CTO is the primary technical authority for incident management.

Responsibilities include:

- Providing overall technical oversight.
- Assigning or approving incident leadership.
- Authorizing significant containment and recovery decisions within delegated authority.
- Escalating incidents with major business, security, or legal implications.
- Coordinating specialist support.
- Ensuring significant incidents receive appropriate review.
- Approving closure of incidents requiring CTO oversight.
- Ensuring lessons learned are incorporated into engineering controls.

### 9.2 Incident Commander

The Incident Commander coordinates the response.

Responsibilities include:

- Establishing the incident record and maintaining situational awareness.
- Coordinating investigation and response tasks.
- Assigning responsibilities.
- Maintaining an incident timeline.
- Ensuring decisions and actions are recorded.
- Escalating decisions outside delegated authority.
- Coordinating internal status updates.
- Tracking containment, recovery, and closure conditions.

For a small incident, the technical owner may also act as Incident Commander.

For major incidents, coordination should be separated from individual technical investigation tasks where personnel capacity allows.

### 9.3 Technical Response Lead

The Technical Response Lead coordinates technical investigation and remediation.

Responsibilities include:

- Assessing affected components.
- Directing technical containment and eradication.
- Coordinating application, infrastructure, and database specialists.
- Advising on service recovery.
- Verifying technical restoration.
- Recording technical findings and residual risks.

### 9.4 Business or Service Owner

The Business or Service Owner shall:

- Assess the business impact.
- Identify affected business processes and stakeholders.
- Advise on service priorities and acceptable workarounds.
- Coordinate relevant business communications.
- Confirm business readiness to resume affected operations.

Business acceptance does not override mandatory security, privacy, or technical recovery requirements.

### 9.5 Security and Privacy Responsibilities

Where a security or privacy incident is suspected:

- The CTO or designated security authority shall coordinate the security assessment.
- The relevant data or business owner shall provide information about affected data and processing activities.
- Appropriate legal or privacy expertise shall be consulted where required.
- Evidence and relevant records shall be preserved.
- Notification obligations shall be assessed under applicable law and contractual requirements.

The organization does not assume the existence of a dedicated Security Operations Center, CISO, or Data Protection Officer. Responsibilities shall be assigned to appropriately qualified internal personnel or external specialists as necessary.

### 9.6 External Providers and Specialists

External hosting providers, security specialists, forensic investigators, legal advisers, and other suppliers may support incident response.

Their participation shall not remove Durable Impact's accountability for decisions within its own authority.

## 10. Decision Authority and Escalation

### 10.1 Operational Decisions

Incident responders may perform routine diagnostic and corrective activities within their assigned responsibilities and approved operational procedures.

Decisions that materially affect business operations, security posture, customer access, data integrity, or legal obligations shall be escalated to the appropriate authority.

### 10.2 Significant Actions

The following actions require appropriate authorization:

- Suspending a critical business service.
- Disconnecting or isolating critical infrastructure.
- Disabling major authentication or payment functionality.
- Performing destructive recovery or data restoration.
- Deleting or modifying potentially relevant evidence.
- Making external statements about a significant security or privacy incident.
- Notifying regulators, customers, law enforcement, or other external authorities where authorization is required.

The CTO or formally delegated authority shall approve technical actions within their authority. Business, legal, regulatory, and external communications decisions shall involve the relevant authorized organizational authority.

### 10.3 Emergency Authority

Where immediate action is necessary to prevent imminent serious harm, an appropriately authorized responder may take proportionate emergency action within their delegated authority.

The responder shall:

- Limit the action to what is reasonably necessary.
- Preserve evidence where feasible.
- Notify the CTO or designated authority as soon as practicable.
- Document the reason, action, scope, and outcome.
- Participate in retrospective review.

Emergency action does not create a general exemption from approval, documentation, or security requirements.

### 10.4 Escalation Triggers

Immediate escalation to the CTO or designated senior authority is required where an incident:

- Is classified SEV-1 or SEV-2.
- Involves suspected compromise of privileged accounts or critical infrastructure.
- May involve unauthorized disclosure or loss of sensitive personal or business data.
- Affects critical financial or business operations.
- Has potential legal, regulatory, or contractual reporting implications.
- Involves a significant third-party security or service failure.
- Cannot be contained within the authority or capability of the assigned team.
- Presents a material risk of escalating harm.

## 11. Incident Communication

### 11.1 Internal Communication

The Incident Commander shall ensure that relevant stakeholders receive information appropriate to their responsibilities.

Updates should communicate:

- Incident identifier and current severity.
- Known affected services and users.
- Current impact and operational status.
- Confirmed facts and unresolved questions.
- Containment and recovery actions.
- Required decisions or assistance.
- Next planned update or review point.

Updates shall avoid presenting unverified assumptions as established facts.

### 11.2 Customer and User Communication

Where users or customers are affected, communication shall be coordinated with the appropriate business and organizational authority.

Messages should be accurate, understandable, and limited to information that is authorized for disclosure.

Technical speculation, sensitive investigation details, credentials, and information that could increase security risk shall not be disclosed.

### 11.3 External and Regulatory Communication

Notifications to regulators, law enforcement, affected individuals, contractual partners, or the public shall be assessed and coordinated with the appropriate legal, privacy, business, and organizational authorities.

Applicable notification requirements shall be determined from the actual jurisdiction, data-processing activity, contractual commitments, and incident circumstances.

This standard does not establish universal notification deadlines or replace legal advice.

### 11.4 Communication Channels

For major incidents, responders shall use an appropriate communication channel that remains available and trustworthy during the incident.

If normal corporate systems may be compromised, an alternative secure channel shall be used.

Sensitive incident details shall not be shared through public or unauthorized communication channels.

## 12. Evidence Handling and Investigation Records

### 12.1 Evidence Preservation

Relevant evidence shall be preserved where an incident may involve security compromise, privacy violations, legal exposure, financial loss, or disputed transactions.

Evidence may include:

- Application and infrastructure logs.
- Authentication and access records.
- Database and transaction records.
- System snapshots and forensic images.
- Network and security monitoring records.
- Deployment and configuration history.
- Relevant communications and notifications.
- Screenshots and documented observations.

### 12.2 Evidence Integrity

Where evidence may be used for forensic, legal, regulatory, or contractual purposes, appropriate integrity and handling procedures shall be followed.

These may include:

- Recording the source and description of evidence.
- Recording the date and time of collection.
- Identifying the person who collected it.
- Recording collection methods and relevant tools.
- Preserving original evidence where feasible.
- Restricting access to authorized personnel.
- Recording transfers, copies, and transformations.
- Using integrity verification methods where appropriate.

Evidence collection shall not unnecessarily disrupt containment or recovery.

### 12.3 Chain of Custody

Where formal forensic or legal proceedings may be involved, evidence handling shall maintain an appropriate chain of custody.

If the organization lacks the expertise or capability to preserve evidence reliably, qualified external assistance shall be considered.

### 12.4 Incident Record

Every declared incident shall have a documented record containing, at minimum:

- Incident identifier.
- Date and time reported, detected, and declared, where known.
- Reporter and responsible owner.
- Incident category and severity.
- Affected systems, services, and data.
- Incident Commander and assigned responders.
- Timeline of significant events.
- Actions, decisions, and approvals.
- Known impact and affected stakeholders.
- Evidence references.
- Containment and recovery results.
- Communication and notification records.
- Closure decision.
- Lessons learned and corrective actions.

Incident records shall be protected according to their sensitivity and retained in accordance with applicable legal, contractual, security, and records-management requirements.

## 13. Incident-Specific Playbooks

Durable Impact shall progressively establish reusable response playbooks for recurring or high-impact scenarios.

A playbook shall provide actionable guidance for a specific incident type. It shall complement, not replace, this standard or the relevant technical recovery procedures.

Priority playbooks should include:

| Scenario                                  | Typical Response Focus                                                                                                                        |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Compromised User or Administrator Account | Disable or restrict access, revoke sessions and credentials, investigate activity, and restore trusted access.                                |
| Suspected Data Breach                     | Contain exposure, establish affected data and individuals, preserve evidence, assess notification obligations, and coordinate communications. |
| Ransomware or Malware                     | Isolate affected systems, preserve evidence, identify scope, eradicate malicious activity, and recover from trusted sources.                  |
| Production Outage                         | Establish impact, identify failure domain, stabilize service, restore functionality, and verify recovery.                                     |
| Database Corruption or Data Loss          | Stop further corruption, preserve evidence, assess transaction integrity, and execute controlled recovery.                                    |
| Compromised Deployment or Supply Chain    | Assess affected versions and dependencies, isolate compromised artifacts or credentials, rebuild trusted releases, and investigate exposure.  |
| Denial-of-Service or Abuse                | Identify attack patterns, apply proportionate traffic controls, protect critical services, and coordinate provider support.                   |
| Third-Party Service Incident              | Establish provider impact, assess data and dependency exposure, activate workarounds, and coordinate recovery.                                |
| Lost or Exposed Credentials               | Revoke affected credentials, identify access scope, rotate dependent secrets, and investigate unauthorized activity.                          |

Each playbook should identify:

- Triggering conditions.
- Initial assessment steps.
- Relevant owners and escalation paths.
- Immediate containment actions.
- Evidence to preserve.
- Investigation requirements.
- Recovery prerequisites.
- Communication considerations.
- Closure and post-incident requirements.

Playbooks shall be reviewed following relevant incidents, significant architecture changes, or changes to the underlying threat environment.

## 14. Third-Party and Supplier Incidents

Where a third-party provider reports or experiences an incident affecting Durable Impact systems, data, or services, the responsible owner shall:

- Establish the provider's reported scope and impact.
- Identify affected services, integrations, data, and dependencies.
- Obtain relevant status updates and technical findings.
- Assess contractual notification and cooperation requirements.
- Determine whether additional internal containment is necessary.
- Assess business continuity and alternative service options.
- Track provider remediation and recovery evidence.
- Evaluate residual risks before resuming normal operations.

Where appropriate, Durable Impact shall coordinate its response with the provider's incident-response team.

Third-party assurances shall not be accepted as a substitute for assessing the actual impact on Durable Impact's own systems and obligations.

## 15. Business Continuity and Disaster Recovery

Incident response shall coordinate with business continuity, backup, and disaster recovery arrangements where service disruption or data loss requires them.

The responsible authority shall determine whether:

- Existing operational workarounds are sufficient.
- A business continuity procedure should be activated.
- Backup restoration is necessary.
- Disaster recovery procedures should be invoked.
- Alternative infrastructure or service providers are required.
- Recovery objectives need to be reassessed.

Recovery shall follow:

- `07-production-operations/backup-and-recovery.md`
- `07-production-operations/disaster-recovery.md`
- `07-production-operations/production-readiness.md`

Incident closure shall not be treated as proof that all business continuity or disaster recovery obligations have been satisfied.

## 16. Post-Incident Review

### 16.1 Review Requirement

Significant incidents shall receive a post-incident review.

The review should be proportionate to the severity, complexity, and impact of the incident.

SEV-1 and SEV-2 incidents shall receive a formal review under CTO oversight.

A review may also be required for recurring lower-severity incidents, incidents revealing systemic weaknesses, or incidents involving significant security, privacy, or data-integrity concerns.

### 16.2 Review Objectives

The review shall establish:

- What happened.
- How the incident was detected.
- What systems, services, users, and data were affected.
- How the incident developed over time.
- Which controls worked and which failed.
- Whether escalation and decision-making were effective.
- Whether containment and recovery were appropriate.
- Whether evidence and communication were handled adequately.
- What technical, organizational, or process changes are necessary.

### 16.3 Root Cause and Contributing Factors

The review shall identify the root cause where reasonably possible and document relevant contributing factors.

Investigation should consider systemic and technical conditions rather than defaulting to individual blame.

Potential contributing factors include:

- Design or implementation defects.
- Inadequate testing.
- Misconfiguration.
- Access-control weaknesses.
- Insufficient monitoring or alerting.
- Incomplete documentation.
- Deployment or change-management failures.
- Supplier or dependency failures.
- Inadequate capacity or resilience.
- Gaps in training or operational procedures.

Where the root cause remains uncertain, that uncertainty shall be documented rather than replaced with an unsupported conclusion.

### 16.4 Corrective and Preventive Actions

Findings shall be converted into tracked actions with:

- A clear description.
- A responsible owner.
- Priority based on risk.
- An expected completion or review date.
- Relevant dependencies.
- Verification or acceptance criteria.

Actions may include code changes, architecture improvements, security controls, infrastructure changes, process updates, monitoring enhancements, training, or supplier remediation.

Unresolved high risks shall be escalated through the relevant risk and exception-management processes.

### 16.5 Blameless Review

Post-incident reviews should focus on understanding system behavior, decisions, conditions, and control effectiveness.

The objective is to improve reliability and prevent recurrence, not to discourage honest reporting or hide accountability for deliberate misconduct.

## 17. Testing and Exercising Incident Response

Incident-management procedures shall be exercised periodically in a manner appropriate to system risk and organizational capacity.

Exercises may include:

- Tabletop incident scenarios.
- Backup and recovery exercises.
- Simulated production outages.
- Credential compromise scenarios.
- Security incident simulations.
- Third-party outage scenarios.
- Communication and escalation exercises.
- Restoration and failover testing.

Exercises should verify that:

- Relevant personnel understand their responsibilities.
- Escalation paths are usable.
- Decision authority is clear.
- Required evidence can be accessed.
- Communication channels remain available.
- Recovery procedures are sufficiently documented.
- Identified weaknesses result in corrective actions.

Testing shall be conducted safely and shall not create unnecessary production risk.

Exercise outcomes shall be recorded and used to improve incident procedures and supporting infrastructure.

## 18. Incident Management Metrics

The organization should use incident-management metrics to assess response effectiveness and identify improvement opportunities.

Relevant measures may include:

- Number and severity of incidents.
- Incident categories and recurring causes.
- Time from detection to acknowledgement.
- Time from detection to incident declaration.
- Time to containment.
- Time to service restoration.
- Time to resolve corrective actions.
- Recurrence rates.
- Percentage of significant incidents receiving post-incident reviews.
- Effectiveness of recovery and response exercises.
- Detection and telemetry gaps identified during incidents.

Metrics shall be interpreted in context.

Response-time measures shall not encourage premature closure, concealment, or unsafe recovery decisions. The objective is to improve outcomes, not merely optimize numerical targets.

## 19. Reusable Incident Management Infrastructure

Durable Impact shall progressively establish reusable incident-management assets that can be incorporated into applications and operational environments.

These assets should reduce the need for each project to independently design incident records, escalation workflows, response templates, and recovery coordination mechanisms.

### 19.1 Standard Incident Record Template

A reusable incident record should provide:

- Incident identifier.
- Classification and severity.
- Reporting and declaration timestamps.
- Affected systems and business services.
- Incident Commander and response participants.
- Status and current impact.
- Timeline of actions and decisions.
- Evidence references.
- Stakeholder communications.
- Recovery and closure information.
- Corrective actions.

### 19.2 Incident Reporting Mechanism

Where appropriate, reusable application and operational foundations should provide a consistent way to report incidents.

This may include:

- An internal reporting form or workflow.
- A dedicated incident mailbox or communication channel.
- Integration with the organization's task or issue-management platform.
- Automated creation of incident records from designated monitoring alerts.
- Secure routing to the responsible technical owner.

Automated alert creation shall not automatically classify every alert as a confirmed incident.

### 19.3 Incident Coordination Templates

Reusable coordination assets should include:

- Incident status update templates.
- Incident timeline templates.
- Decision and approval logs.
- Technical investigation notes.
- Stakeholder communication templates.
- Evidence registers.
- Post-incident review templates.
- Corrective-action tracking.

### 19.4 Operational Response Playbooks

The shared DevOps and operations foundation should progressively provide tested playbooks for common scenarios.

Where technically appropriate, reusable automation may support:

- Service health verification.
- Deployment rollback or recovery.
- Credential revocation and rotation workflows.
- Infrastructure isolation.
- Backup restoration procedures.
- Dependency health checks.
- Incident notification and escalation.
- Evidence collection.

Automation shall not perform destructive or business-critical actions without appropriate authorization and safeguards.

### 19.5 Monitoring and Incident Workflow Integration

The observability and monitoring foundations should support:

- Alert-to-incident correlation.
- Relevant service and environment identification.
- Links to diagnostic logs, metrics, and traces.
- Relevant deployment and change history.
- Escalation routing.
- Incident status tracking.
- Post-incident evidence collection.

### 19.6 Asset Governance

Reusable incident-management assets shall be:

- Version-controlled.
- Documented and maintained.
- Reviewed for security and privacy implications.
- Tested before operational use.
- Adaptable to system classification and deployment architecture.
- Assigned an owner.
- Updated based on incident findings and exercises.

The existence of this standard does not imply that every reusable asset or automation capability has already been implemented.

## 20. Risk-Based Incident Management Requirements

The depth of incident-management capability shall reflect the classification defined in `project-classification.md`.

| Area                    | Tier 1 — Standard                              | Tier 2 — Sensitive                                        | Tier 3 — Critical                                                                      |
| ----------------------- | ---------------------------------------------- | --------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Incident ownership      | Named technical owner.                         | Named technical owner and defined escalation.             | Explicit incident leadership and senior oversight.                                     |
| Reporting and detection | Usable reporting path and relevant monitoring. | Documented reporting and security escalation.             | Reliable detection and coordinated escalation for critical events.                     |
| Response procedures     | Basic incident handling and recovery guidance. | Documented response procedures for significant scenarios. | Defined and tested playbooks for critical failure and compromise scenarios.            |
| Evidence                | Relevant diagnostic records retained.          | Controlled evidence collection and incident records.      | Stronger evidence integrity, access control, and investigation support.                |
| Recovery                | Documented recovery approach.                  | Verified recovery procedures appropriate to service risk. | Tested recovery and continuity procedures aligned with critical business requirements. |
| Communication           | Relevant owner and stakeholder notification.   | Defined stakeholder escalation.                           | Coordinated technical, business, and external communication arrangements.              |
| Post-incident review    | Review recurring or material incidents.        | Formal review of significant incidents.                   | Formal CTO-overseen review of significant incidents and tracked corrective actions.    |
| Exercises               | Appropriate basic response verification.       | Periodic scenario or recovery exercises.                  | More comprehensive exercises covering critical dependencies and recovery.              |

These are minimum expectations. Additional requirements may arise from contracts, law, threat models, business continuity obligations, or the nature of the affected system.

## 21. Incident Closure and Records Management

Every declared incident shall have a documented closure decision.

The closure record shall identify:

- Final severity and incident category.
- Confirmed scope and impact.
- Affected systems and services.
- Actions taken.
- Recovery outcome.
- Outstanding risks.
- Required follow-up actions.
- Post-incident review status.
- Closure authority and date.

Incident records, evidence, communications, and review documents shall be stored in appropriately protected repositories.

Access and retention shall reflect their sensitivity and applicable legal, regulatory, contractual, and operational requirements.

Sensitive security and forensic records shall not be placed in unrestricted project documentation or public repositories.

## 22. Exceptions and Non-Compliance

Any deviation from mandatory requirements shall follow `01-governance/exception-management.md`.

An exception request shall identify:

- The affected system and classification.
- The requirement that cannot be met.
- The reason for the deviation.
- The resulting operational, security, privacy, or business risk.
- Compensating controls.
- The responsible owner.
- The proposed remediation or review date.

Applicable legal, regulatory, and contractual obligations cannot be waived through an internal technical exception.

Failure to report, escalate, document, or appropriately manage incidents may constitute non-compliance and shall be addressed through the relevant governance process.

## 23. Review and Continuous Improvement

This standard shall be reviewed at least annually and whenever material changes occur in:

- The organization's technology or operational environment.
- Incident response responsibilities or organizational structure.
- Security and privacy obligations.
- Critical suppliers and infrastructure dependencies.
- Incident findings or recovery exercises.
- Applicable legal, regulatory, or contractual requirements.

Significant incidents and exercises shall inform improvements to this standard, supporting playbooks, reusable DevOps capabilities, and operational procedures.

## 24. References and Standards

The following references inform this standard. Their inclusion does not imply certification, full compliance, or automatic adoption of every provision.

| Reference                                                                                                             | Relevance                                                                                                                                             |
| --------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| NIST SP 800-61 Rev. 3 (2025) — Incident Response Recommendations and Considerations for Cybersecurity Risk Management | Integrates incident response into the NIST Cybersecurity Framework 2.0 and provides current incident-response guidance.                               |
| ISO/IEC 27035-1:2023 — Information Security Incident Management, Part 1: Principles and Process                       | Establishes incident-management concepts, principles, and processes for preparation, detection, reporting, assessment, response, and lessons learned. |
| ISO/IEC 27035 series                                                                                                  | Additional guidance on information security incident management and incident response activities.                                                     |
| NIST Cybersecurity Framework 2.0                                                                                      | Provides the broader cybersecurity risk-management structure within which incident response operates.                                                 |
| NIST SP 800-184 — Guide for Cybersecurity Event Recovery                                                              | Provides guidance on planning, prioritizing, and improving cybersecurity recovery.                                                                    |
| CISA Cybersecurity Incident and Vulnerability Response Playbooks                                                      | Provides practical examples of structured response activities and operational playbooks.                                                              |

The CTO shall determine which external references are formally adopted and record their applicable versions and scope in `01-governance/standards-register.md`.

## 25. Approval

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
