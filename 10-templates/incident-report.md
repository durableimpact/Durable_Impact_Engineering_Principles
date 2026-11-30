# Incident Report

| Field                   | Value                                                                    |
| ----------------------- | ------------------------------------------------------------------------ |
| **Document Type**       | Reusable Engineering Template                                            |
| **Template ID**         | DI-TPL-INC-001                                                           |
| **Version**             | 1.0                                                                      |
| **Status**              | Draft for Approval                                                       |
| **Document Owner**      | Chief Technology Officer (CTO)                                           |
| **Approving Authority** | According to applicable incident governance and organizational authority |
| **Classification**      | Internal — May Contain Confidential or Sensitive Information             |
| **Effective Date**      | Upon formal approval                                                     |
| **Parent Standard**     | `07-production-operations/incident-management.md`                        |

---

# Instructions for Use

This template records the investigation, response, recovery, and review of an incident affecting Durable Impact or a system under its responsibility.

It applies to incidents involving:

- Application or service outages.
- Infrastructure and network failures.
- Cybersecurity events and confirmed security incidents.
- Unauthorized access or disclosure.
- Personal data breaches and other privacy incidents.
- Data loss, corruption, or integrity failures.
- Third-party service or supplier disruptions.
- Deployment and change-related failures.
- Other events with material operational, financial, legal, security, or reputational consequences.

Use this report for incidents that require formal documentation under the incident management process. Minor operational events may be recorded using a lighter-weight record where permitted by the incident management standard.

## Completion principles

1. Create an incident record as early as reasonably practicable after an incident is declared.
2. Record facts separately from assumptions, hypotheses, and conclusions.
3. Maintain a chronological timeline of significant events, actions, and decisions.
4. Record the source of important findings and preserve supporting evidence.
5. Update the report as the investigation develops.
6. Restrict access according to the sensitivity of the information.
7. Record unresolved questions and uncertainty rather than presenting assumptions as established facts.
8. Link related incident, change, vulnerability, deployment, and risk records.
9. Complete the lessons-learned and corrective-action sections following stabilization and investigation.
10. Do not include passwords, access tokens, private keys, or other live credentials in this report.

The incident report is a consolidated record. It does not replace detailed forensic records, technical logs, legal assessments, privacy assessments, or evidence repositories.

## Information status

Use the following labels where relevant:

- **Confirmed:** Supported by reliable evidence.
- **Probable:** Strongly supported but not conclusively established.
- **Suspected:** Plausible but requires investigation.
- **Unknown:** Not yet established.
- **Disputed:** Conflicting evidence or interpretations exist.

---

# 1. Incident Identification

## 1.1 General Information

| Field                     | Details                                                                               |
| ------------------------- | ------------------------------------------------------------------------------------- |
| Incident ID               | [Unique incident identifier]                                                          |
| Incident Title            | [Short descriptive title]                                                             |
| Incident Category         | [Operational / Security / Privacy / Infrastructure / Data / Third Party / Other]      |
| Incident Severity         | [SEV-1 / SEV-2 / SEV-3 / SEV-4]                                                       |
| Incident Status           | [Reported / Under Assessment / Declared / Contained / Recovering / Resolved / Closed] |
| Date and Time Detected    | [Date, time, timezone]                                                                |
| Date and Time Declared    | [Date, time, timezone]                                                                |
| Date and Time Resolved    | [Date, time, timezone / Pending]                                                      |
| Reporting Source          | [Monitoring / Employee / Customer / Provider / Other]                                 |
| Affected Project / System | [Name]                                                                                |
| System Classification     | [Tier 1 / Tier 2 / Tier 3]                                                            |
| Business Owner            | [Name / Role]                                                                         |
| Technical Owner           | [Name / Role]                                                                         |
| Incident Commander        | [Name / Role]                                                                         |
| Primary Incident Record   | [Link]                                                                                |
| Related Records           | [Links]                                                                               |

## 1.2 Incident Summary

**Short Description:**

[Summarize what happened, when it happened, and which system or business function was affected.]

**Initial Understanding:**

[Describe what was known when the incident was reported or declared.]

**Current Understanding:**

[Describe the latest confirmed understanding. Update this section as the investigation progresses.]

**Current Impact:**

[Summarize operational, security, data, financial, user, or other impact.]

**Current Status:**

[Describe whether the incident is active, contained, recovering, resolved, or awaiting further investigation.]

---

# 2. Incident Classification and Severity

## 2.1 Incident Category

Select all applicable categories:

- [ ] Application or software failure.
- [ ] Infrastructure or hosting failure.
- [ ] Network or connectivity failure.
- [ ] Database or data integrity failure.
- [ ] Data loss or accidental deletion.
- [ ] Cybersecurity attack or compromise.
- [ ] Unauthorized access or privilege misuse.
- [ ] Malware or malicious code.
- [ ] Denial of service or resource exhaustion.
- [ ] Personal data breach or privacy incident.
- [ ] Third-party or supplier incident.
- [ ] Deployment or configuration failure.
- [ ] Human error or process failure.
- [ ] Physical or environmental disruption.
- [ ] Other: [Specify].

## 2.2 Severity Assessment

Use the severity model established in `07-production-operations/incident-management.md`.

| Severity             | General Meaning                                                                                                                          |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **SEV-1 — Critical** | Severe or widespread impact, critical service disruption, major compromise, or substantial risk to people, data, or business operations. |
| **SEV-2 — High**     | Significant service degradation, material security or data impact, or serious disruption requiring coordinated response.                 |
| **SEV-3 — Moderate** | Limited but meaningful impact requiring investigation and corrective action.                                                             |
| **SEV-4 — Low**      | Minor, contained impact with limited operational consequences.                                                                           |

Severity must reflect actual and reasonably foreseeable impact, not simply the technical complexity of the incident.

## 2.3 Impact Dimensions

| Dimension                 | Assessment                                        | Explanation / Evidence |
| ------------------------- | ------------------------------------------------- | ---------------------- |
| Service Availability      | [None / Limited / Significant / Severe / Unknown] | [Details]              |
| Data Confidentiality      | [None / Limited / Significant / Severe / Unknown] | [Details]              |
| Data Integrity            | [None / Limited / Significant / Severe / Unknown] | [Details]              |
| Data Availability         | [None / Limited / Significant / Severe / Unknown] | [Details]              |
| Privacy                   | [None / Limited / Significant / Severe / Unknown] | [Details]              |
| Financial Impact          | [None / Limited / Significant / Severe / Unknown] | [Details]              |
| Legal / Regulatory Impact | [None / Limited / Significant / Severe / Unknown] | [Details]              |
| Customer / User Impact    | [None / Limited / Significant / Severe / Unknown] | [Details]              |
| Reputational Impact       | [None / Limited / Significant / Severe / Unknown] | [Details]              |
| Third-Party Impact        | [None / Limited / Significant / Severe / Unknown] | [Details]              |

## 2.4 Severity Decision

**Initial Severity:** [Level]

**Current Severity:** [Level]

**Severity Rationale:**

[Explain the factors supporting the classification.]

**Severity Changes:**

[Record any change in severity, when it occurred, who made the decision, and why.]

**Escalation Required:**

[Yes / No]

**Escalation Reference:**

[Link to escalation record or communication.]

---

# 3. Detection and Initial Reporting

## 3.1 Detection Details

| Field                      | Details                                                                                        |
| -------------------------- | ---------------------------------------------------------------------------------------------- |
| Detection Date and Time    | [Date, time, timezone]                                                                         |
| Detection Method           | [Monitoring / User Report / Security Alert / Provider Notification / Manual Discovery / Other] |
| Reporting Person or System | [Name / System / Confidential Reference]                                                       |
| First Affected Component   | [Component / Unknown]                                                                          |
| Initial Symptoms           | [Description]                                                                                  |
| Initial Evidence           | [Log / Alert / Screenshot / Report / Other]                                                    |
| Detection Reference        | [Link]                                                                                         |

The identity of a reporting individual may be restricted where confidentiality, privacy, or protection against retaliation requires it.

## 3.2 Initial Report

**What was observed?**

[Describe the initial symptoms or suspicious activity.]

**When was it first observed?**

[Date, time, timezone.]

**Who or what reported it?**

[Reporting source.]

**What systems or services appeared affected?**

[Initial scope.]

**What immediate action was taken?**

[Describe actions taken before formal incident coordination.]

**What remains unknown?**

[Identify unanswered questions.]

## 3.3 Initial Triage

- [ ] Report reviewed.
- [ ] Event assessed for incident declaration.
- [ ] Initial category assigned.
- [ ] Initial severity assessed.
- [ ] Incident owner or coordinator assigned.
- [ ] Relevant technical owners notified.
- [ ] Evidence preservation considered.
- [ ] Potential security or privacy implications considered.
- [ ] Required escalation completed.
- [ ] Incident record created.

**Triage Decision:**

[Incident Declared / Monitoring Only / Rejected as Incident / Further Investigation Required.]

**Decision Authority:**

[Name / Role.]

**Decision Rationale:**

[Explanation.]

---

# 4. Scope and Affected Assets

## 4.1 Affected Systems and Assets

| Asset / Component       | Environment   | Owner              | Impact   | Status                                       |
| ----------------------- | ------------- | ------------------ | -------- | -------------------------------------------- |
| [Application / Service] | [Environment] | [Owner]            | [Impact] | [Affected / Under Investigation / Recovered] |
| [Database]              | [Environment] | [Owner]            | [Impact] | [Status]                                     |
| [Infrastructure]        | [Environment] | [Owner]            | [Impact] | [Status]                                     |
| [Third-Party Service]   | [Environment] | [Provider / Owner] | [Impact] | [Status]                                     |

## 4.2 Scope Assessment

**Confirmed Affected Systems:**

[List systems for which impact has been confirmed.]

**Potentially Affected Systems:**

[List systems requiring further investigation.]

**Systems Assessed and Ruled Out:**

[List systems assessed but not found to be affected, including the basis for exclusion.]

**Affected Users or Stakeholders:**

[Describe affected user groups or stakeholders.]

**Estimated Number of Affected Users or Records:**

[Provide an estimate only where supported by evidence. State the method and uncertainty.]

**Geographic or Business Scope:**

[Describe relevant scope.]

## 4.3 Scope Limitations

[Document unavailable logs, incomplete telemetry, inaccessible systems, provider limitations, or other factors that prevent definitive scope determination.]

---

# 5. Incident Timeline

Record significant events from initial detection through resolution and closure.

Use a consistent timezone. UTC is recommended for correlating events across systems and providers. Preserve original timestamps where conversion could affect evidence interpretation.

| Timestamp       | Event / Observation / Decision | Actor or Source   | Impact / Significance | Evidence Reference |
| --------------- | ------------------------------ | ----------------- | --------------------- | ------------------ |
| [Date and time] | [Event]                        | [Person / System] | [Impact]              | [Reference]        |
| [Date and time] | [Detection]                    | [Source]          | [Impact]              | [Reference]        |
| [Date and time] | [Incident declared]            | [Authority]       | [Impact]              | [Reference]        |
| [Date and time] | [Containment action]           | [Owner]           | [Result]              | [Reference]        |
| [Date and time] | [Recovery action]              | [Owner]           | [Result]              | [Reference]        |
| [Date and time] | [Resolution]                   | [Owner]           | [Result]              | [Reference]        |

Include, where applicable:

- First known occurrence.
- First detection.
- Incident declaration.
- Severity changes.
- Escalation and stakeholder notifications.
- Important investigative findings.
- Containment decisions.
- Recovery and restoration actions.
- Service validation.
- Resolution and closure decisions.

Do not alter earlier timeline entries to conceal mistakes or uncertainty. Add corrections as new entries with references to the original record.

---

# 6. Investigation and Technical Analysis

## 6.1 Investigation Objectives

[Describe what the investigation must establish.]

Typical objectives include:

- Determine what happened.
- Establish the incident's scope and duration.
- Identify affected systems, data, and stakeholders.
- Determine the failure mechanism or attack path where possible.
- Establish whether unauthorized access or data exposure occurred.
- Identify contributing technical and organizational factors.
- Determine whether the incident is ongoing.
- Identify containment and recovery requirements.
- Establish remaining uncertainty and risks.

## 6.2 Findings Register

| Finding ID | Finding       | Evidence    | Confidence                         | Status                        |
| ---------- | ------------- | ----------- | ---------------------------------- | ----------------------------- |
| FIND-001   | [Description] | [Reference] | [Confirmed / Probable / Suspected] | [Open / Validated / Rejected] |
| FIND-002   | [Description] | [Reference] | [Confidence]                       | [Status]                      |

## 6.3 Technical Analysis

**Observed Behavior:**

[Describe the system behavior, failure symptoms, suspicious activity, or operational anomaly.]

**Technical Investigation:**

[Summarize relevant logs, traces, metrics, configuration, code, infrastructure, database, and provider investigations.]

**Failure Mechanism or Attack Path:**

[Describe the established or suspected mechanism.]

**Affected Components:**

[Identify relevant components and their relationships.]

**Persistence or Recurrence Risk:**

[Describe whether the incident could recur or whether unauthorized access may remain.]

**Investigation Limitations:**

[Document missing evidence, telemetry gaps, inaccessible systems, or unresolved questions.]

## 6.4 Root Cause and Contributing Factors

**Root Cause:**

[Describe the underlying cause if established. If not established, state that it remains under investigation.]

**Contributing Factors:**

[List technical, process, organizational, environmental, or third-party factors that contributed.]

**Control Failures or Gaps:**

[Identify controls that were absent, ineffective, misconfigured, or bypassed.]

**Detection Gaps:**

[Explain why the incident was not detected earlier, where relevant.]

**Why Existing Safeguards Were Insufficient:**

[Describe the relevant weaknesses without assigning unsupported blame.]

Do not label the first observed symptom as the root cause without supporting analysis. Where several causes interact, record them separately.

---

# 7. Incident Response Actions

## 7.1 Response Summary

[Summarize the response strategy, coordination arrangements, and significant decisions.]

## 7.2 Containment

**Containment Objective:**

[Describe what needed to be isolated, restricted, disabled, or protected.]

| Action ID | Action   | Owner   | Start Time | Completion Time | Result   | Evidence    |
| --------- | -------- | ------- | ---------- | --------------- | -------- | ----------- |
| CON-001   | [Action] | [Owner] | [Time]     | [Time]          | [Result] | [Reference] |
| CON-002   | [Action] | [Owner] | [Time]     | [Time]          | [Result] | [Reference] |

Examples include:

- Isolating affected infrastructure.
- Restricting compromised accounts or credentials.
- Disabling affected integrations.
- Blocking malicious traffic.
- Suspending vulnerable functionality.
- Preserving affected systems for investigation.
- Applying temporary operational safeguards.

**Containment Status:**

[Complete / Partial / Ongoing / Not Required.]

## 7.3 Eradication and Remediation

| Action ID | Remediation Action | Owner   | Verification Method | Status   | Evidence    |
| --------- | ------------------ | ------- | ------------------- | -------- | ----------- |
| REM-001   | [Action]           | [Owner] | [Method]            | [Status] | [Reference] |
| REM-002   | [Action]           | [Owner] | [Method]            | [Status] | [Reference] |

Examples:

- Removing malicious code or unauthorized access.
- Correcting vulnerable configurations.
- Patching affected components.
- Rotating compromised credentials.
- Correcting faulty application logic.
- Removing unauthorized infrastructure or accounts.
- Correcting data integrity problems.

**Eradication Verification:**

[Describe how the team established that the threat or failure condition was removed.]

## 7.4 Response Decisions

| Decision ID | Decision   | Decision Authority | Rationale   | Date and Time | Evidence    |
| ----------- | ---------- | ------------------ | ----------- | ------------- | ----------- |
| DEC-001     | [Decision] | [Name / Role]      | [Rationale] | [Timestamp]   | [Reference] |
| DEC-002     | [Decision] | [Name / Role]      | [Rationale] | [Timestamp]   | [Reference] |

Record decisions involving:

- Service shutdown or isolation.
- Credential revocation.
- Emergency deployment.
- Data restoration.
- Provider escalation.
- Customer or stakeholder communication.
- Regulatory or legal escalation.
- Activation of disaster recovery.
- Acceptance of temporary operational limitations.

---

# 8. Recovery and Service Restoration

## 8.1 Recovery Strategy

**Recovery Objective:**

[Describe the required restored state.]

**Recovery Method:**

[Rollback / Forward Fix / Backup Restoration / Failover / Redeployment / Provider Recovery / Other.]

**Recovery Owner:**

[Name / Role.]

**Recovery Plan Reference:**

[Link.]

## 8.2 Recovery Actions

| Action ID | Recovery Action | Owner   | Start Time | Completion Time | Result   | Evidence    |
| --------- | --------------- | ------- | ---------- | --------------- | -------- | ----------- |
| REC-001   | [Action]        | [Owner] | [Time]     | [Time]          | [Result] | [Reference] |
| REC-002   | [Action]        | [Owner] | [Time]     | [Time]          | [Result] | [Reference] |

## 8.3 Restoration Verification

- [ ] Affected services are restored or an approved alternative is operational.
- [ ] Application health is verified.
- [ ] Database integrity is verified.
- [ ] Data completeness and consistency are assessed.
- [ ] Authentication and authorization are functioning.
- [ ] Critical business workflows are tested.
- [ ] External integrations are verified.
- [ ] Security controls are restored or strengthened.
- [ ] Monitoring and alerting are operational.
- [ ] Relevant stakeholders are informed.
- [ ] Remaining limitations are documented.

**Restoration Results:**

[Describe the actual restored state.]

**Residual Risk:**

[Describe risks that remain after restoration.]

**Recovery Decision:**

[Service Restored / Partially Restored / Alternative Operation / Recovery Ongoing.]

**Recovery Approval or Acceptance:**

[Name / Role / Reference.]

---

# 9. Security and Privacy Assessment

Complete this section when the incident involves or may involve security, unauthorized access, personal data, confidential information, or other protected information.

## 9.1 Security Assessment

**Was a cybersecurity incident confirmed?**

[Yes / No / Under Investigation.]

**Security Incident Type:**

[Unauthorized access / Malware / Credential compromise / Data exfiltration / Exploitation / Denial of Service / Other.]

**Affected Security Properties:**

- [ ] Confidentiality.
- [ ] Integrity.
- [ ] Availability.
- [ ] Authenticity.
- [ ] Accountability.
- [ ] Other: [Specify].

**Compromised or Potentially Compromised Assets:**

[Describe.]

**Threat Actor or Source:**

[Known / Suspected / Unknown. Do not make unsupported attribution claims.]

**Security Assessment Reference:**

[Link to investigation, vulnerability, or security assessment.]

## 9.2 Privacy and Personal Data Assessment

**Could personal data be involved?**

[Yes / No / Unknown.]

**Was a personal data breach confirmed?**

[Yes / No / Under Investigation.]

**Potentially Affected Data Categories:**

[Describe categories without unnecessarily reproducing personal information.]

**Potentially Affected Individuals:**

[Describe categories or estimated scope where supported.]

**Potential Processing Activities:**

[Identify relevant systems and processing activities.]

**Controller / Processor Considerations:**

[Identify relevant organizational and contractual roles, where established.]

**Data Access, Disclosure, Loss, or Alteration:**

[Describe what occurred or remains under investigation.]

**Privacy Assessment Owner:**

[Name / Role.]

**Privacy Assessment Reference:**

[Link.]

## 9.3 Legal, Regulatory, and Contractual Assessment

- [ ] Applicable legal obligations have been identified.
- [ ] Relevant contractual notification obligations have been reviewed.
- [ ] Required legal or privacy advice has been obtained where appropriate.
- [ ] Potential regulatory notification requirements have been assessed.
- [ ] Potential data-subject or customer communication obligations have been assessed.
- [ ] Evidence preservation requirements have been considered.
- [ ] Required decisions and deadlines are recorded by the responsible authority.

**Obligations and Decisions:**

| Obligation / Requirement | Applicability                                | Responsible Owner | Required Action / Deadline | Status   | Evidence    |
| ------------------------ | -------------------------------------------- | ----------------- | -------------------------- | -------- | ----------- |
| [Requirement]            | [Applicable / Not Applicable / Under Review] | [Owner]           | [Action / Date]            | [Status] | [Reference] |

Notification deadlines must be determined from the applicable law, regulatory requirements, and contractual obligations. This template does not establish universal legal notification periods.

**External Notification Decision:**

[Required / Not Required / Pending Assessment.]

**Decision Authority:**

[Authorized person or role.]

**Notification Records:**

[Links to approved communications and submission evidence.]

---

# 10. Evidence and Investigation Records

## 10.1 Evidence Register

| Evidence ID | Description                   | Source / System | Collection Date and Time | Collected By | Storage Reference |
| ----------- | ----------------------------- | --------------- | ------------------------ | ------------ | ----------------- |
| EVD-001     | [Log / Record / Image / File] | [Source]        | [Timestamp]              | [Name]       | [Reference]       |
| EVD-002     | [Description]                 | [Source]        | [Timestamp]              | [Name]       | [Reference]       |
| EVD-003     | [Description]                 | [Source]        | [Timestamp]              | [Name]       | [Reference]       |

## 10.2 Evidence Handling

For evidence that may be relevant to security investigations, legal proceedings, regulatory inquiries, or contractual disputes:

- [ ] Source and collection method are recorded.
- [ ] Collection date and time are recorded.
- [ ] Collector identity is recorded.
- [ ] Original evidence is preserved where appropriate.
- [ ] Integrity verification is performed where appropriate.
- [ ] Access to evidence is restricted.
- [ ] Evidence transfers are documented.
- [ ] Retention and disposal requirements are identified.
- [ ] Chain-of-custody records are maintained where required.

**Evidence Integrity Notes:**

[Describe relevant verification methods and limitations.]

**Evidence Repository:**

[Restricted location or reference.]

Do not attach sensitive forensic material directly to a broadly accessible incident report. Store it in an appropriately protected evidence repository and reference it here.

## 10.3 Investigation Records

| Record                  | Description   | Location    |
| ----------------------- | ------------- | ----------- |
| Technical logs          | [Description] | [Reference] |
| Monitoring alerts       | [Description] | [Reference] |
| Screenshots / captures  | [Description] | [Reference] |
| Forensic analysis       | [Description] | [Reference] |
| Provider communications | [Description] | [Reference] |
| Investigation notes     | [Description] | [Reference] |

---

# 11. Communication and Stakeholder Management

## 11.1 Communication Log

| Date and Time | Recipient / Stakeholder | Communication Type                                       | Message Summary | Authorized By | Evidence    |
| ------------- | ----------------------- | -------------------------------------------------------- | --------------- | ------------- | ----------- |
| [Timestamp]   | [Stakeholder]           | [Internal / External / Customer / Provider / Regulatory] | [Summary]       | [Name]        | [Reference] |
| [Timestamp]   | [Stakeholder]           | [Type]                                                   | [Summary]       | [Name]        | [Reference] |

## 11.2 Stakeholder Groups

- [ ] CTO / Technical Authority.
- [ ] Incident Commander.
- [ ] Technical Response Team.
- [ ] System Owner.
- [ ] Business Owner.
- [ ] Security / Privacy Responsible Person.
- [ ] Affected employees or contractors.
- [ ] Customers or users.
- [ ] Third-party provider.
- [ ] Legal or compliance adviser.
- [ ] Regulatory authority, where applicable.
- [ ] Other: [Specify].

## 11.3 Communication Decisions

**Internal Communication Summary:**

[Describe internal updates and coordination.]

**External Communication Summary:**

[Describe approved external communications.]

**Customer / User Communication:**

[Describe what was communicated, to whom, and when, where applicable.]

**Communication Owner:**

[Name / Role.]

**Public Communication Authorized By:**

[Name / Role / N/A.]

Only authorized and appropriately prepared personnel should issue external statements about an incident. Communication should be accurate, coordinated, and consistent with applicable confidentiality, legal, and contractual requirements.

---

# 12. Third-Party and Supplier Involvement

Complete when an external provider, supplier, contractor, hosting platform, or integration contributed to or was affected by the incident.

| Field                      | Details                   |
| -------------------------- | ------------------------- |
| Third Party                | [Organization / Provider] |
| Service Affected           | [Service]                 |
| Contract / SLA Reference   | [Reference]               |
| Provider Incident ID       | [Identifier]              |
| Provider Contact           | [Authorized contact]      |
| Notification Date and Time | [Timestamp]               |
| Provider Response          | [Summary]                 |
| Provider Recovery Status   | [Status]                  |

**Third-Party Impact:**

[Describe the provider's role and the impact on Durable Impact or its users.]

**Provider Actions:**

[Describe actions taken by the provider.]

**Shared Responsibility Considerations:**

[Identify which responsibilities belong to Durable Impact and which belong to the provider.]

**Outstanding Provider Actions:**

[Describe unresolved actions and assigned owners.]

---

# 13. Resolution and Incident Closure

## 13.1 Resolution Assessment

- [ ] Incident cause or failure mechanism is sufficiently understood, or remaining uncertainty is documented.
- [ ] Immediate threat or failure condition is contained.
- [ ] Required remediation is completed or formally tracked.
- [ ] Affected services are restored or an approved alternative is in place.
- [ ] Data integrity and availability have been assessed.
- [ ] Security and privacy implications have been assessed where relevant.
- [ ] Stakeholder communication is complete or assigned.
- [ ] Evidence is retained.
- [ ] Outstanding risks are recorded.
- [ ] Corrective actions have owners.
- [ ] Relevant operational documentation is updated.

## 13.2 Resolution Summary

**Resolution Date and Time:**

[Date, time, timezone.]

**Resolution Description:**

[Describe how the incident was resolved.]

**Service State:**

[Normal / Degraded / Alternative Operation / Under Monitoring.]

**Outstanding Risks or Limitations:**

[Describe.]

**Follow-up Investigation Required:**

[Yes / No. If yes, reference the follow-up record.]

## 13.3 Closure Decision

**Closure Recommendation:**

[Close / Keep Open / Close with Follow-up Actions.]

**Decision Authority:**

[Name / Role.]

**Decision Rationale:**

[Explanation.]

**Closure Date:**

[Date.]

An incident may be operationally resolved while investigation or corrective actions remain open. Closure must not silently discard unresolved risks, legal obligations, or follow-up responsibilities.

---

# 14. Post-Incident Review and Lessons Learned

Complete after the incident has been stabilized and sufficient information is available. For significant incidents, conduct a structured review with the relevant technical and business stakeholders.

## 14.1 Review Information

| Field                  | Details                          |
| ---------------------- | -------------------------------- |
| Review Date            | [Date]                           |
| Review Facilitator     | [Name / Role]                    |
| Participants           | [Names / Roles]                  |
| Incident ID            | [Reference]                      |
| Review Status          | [Planned / Completed / Deferred] |
| Related Review Records | [Links]                          |

## 14.2 Review Questions

### What Happened?

[Provide a concise factual narrative.]

### What Worked Well?

[Identify effective controls, decisions, tools, communications, or response practices.]

### What Did Not Work Well?

[Identify delays, failures, missing controls, unclear ownership, or ineffective procedures.]

### What Was Unexpected?

[Describe findings that were not anticipated.]

### What Could Have Reduced the Impact?

[Identify preventive, detective, response, and recovery improvements.]

### What Should Be Changed?

[Identify improvements to architecture, code, infrastructure, security, operations, governance, training, or supplier arrangements.]

### Were Existing Procedures Effective?

[Assess the incident response process, relevant runbooks, escalation paths, communication, and recovery procedures.]

## 14.3 Root Cause Review

**Primary Root Cause:**

[Confirmed cause or unresolved status.]

**Contributing Factors:**

[List.]

**Control Gaps:**

[List.]

**Detection and Response Gaps:**

[List.]

**Organizational or Process Improvements:**

[List.]

## 14.4 Lessons Learned

| Lesson ID | Lesson        | Improvement Area                                       | Priority   | Proposed Action |
| --------- | ------------- | ------------------------------------------------------ | ---------- | --------------- |
| LES-001   | [Description] | [Technical / Security / Process / Operational / Other] | [Priority] | [Action]        |
| LES-002   | [Description] | [Area]                                                 | [Priority] | [Action]        |

The review should focus on learning and improving the system of work. It should not default to individual blame. Any separate investigation into intentional misconduct or policy violations should follow the appropriate organizational process.

---

# 15. Corrective and Preventive Action Register

Corrective actions should address the causes and contributing factors, not merely the visible symptoms.

| Action ID | Action Description | Type                                    | Priority   | Owner   | Target Date | Verification Method | Status   |
| --------- | ------------------ | --------------------------------------- | ---------- | ------- | ----------- | ------------------- | -------- |
| CAPA-001  | [Action]           | [Corrective / Preventive / Improvement] | [Priority] | [Owner] | [Date]      | [Method]            | [Status] |
| CAPA-002  | [Action]           | [Type]                                  | [Priority] | [Owner] | [Date]      | [Method]            | [Status] |

Possible action categories:

- Code correction.
- Architecture improvement.
- Infrastructure hardening.
- Security control improvement.
- Monitoring and detection enhancement.
- Backup or recovery improvement.
- Process or governance change.
- Documentation or runbook update.
- Access and identity control improvement.
- Supplier or contract action.
- Staff training or awareness.
- Testing and automation improvement.

## 15.1 Action Verification

For completed actions:

| Action ID | Completion Evidence | Verification Result                                       | Verified By | Verification Date |
| --------- | ------------------- | --------------------------------------------------------- | ----------- | ----------------- |
| CAPA-001  | [Reference]         | [Effective / Partially Effective / Ineffective / Pending] | [Name]      | [Date]            |
| CAPA-002  | [Reference]         | [Result]                                                  | [Name]      | [Date]            |

**Residual Risk:**

[Describe risks remaining after corrective actions.]

**Escalation Required:**

[Yes / No.]

**Risk or Exception Reference:**

[Link to the applicable risk or exception record.]

Corrective actions must be tracked to completion through the relevant project, maintenance, security, or risk management process. Closing the incident does not automatically close its corrective actions.

---

# 16. Metrics and Impact Summary

Capture useful incident metrics where reliable data is available.

| Metric                         | Value                 | Notes    |
| ------------------------------ | --------------------- | -------- |
| Time of First Known Occurrence | [Timestamp / Unknown] | [Basis]  |
| Time of Detection              | [Timestamp]           | [Basis]  |
| Time of Incident Declaration   | [Timestamp]           | [Basis]  |
| Time of Containment            | [Timestamp / N/A]     | [Basis]  |
| Time of Service Restoration    | [Timestamp / N/A]     | [Basis]  |
| Time of Resolution             | [Timestamp]           | [Basis]  |
| Estimated Service Interruption | [Duration / N/A]      | [Scope]  |
| Estimated Affected Users       | [Number / Unknown]    | [Method] |
| Estimated Affected Records     | [Number / Unknown]    | [Method] |
| Financial Impact               | [Estimate / Unknown]  | [Basis]  |

Where appropriate, calculate:

- **Mean Time to Detect (MTTD):** Time between the estimated incident occurrence and detection.
- **Mean Time to Acknowledge (MTTA):** Time between incident reporting or alerting and acknowledgment by the responsible responder.
- **Mean Time to Recover (MTTR):** Time required to restore the affected service or capability, using a clearly stated definition.

Metric definitions must remain consistent across reports. Estimates should be identified as estimates, and unavailable values should be marked unknown rather than invented.

---

# 17. Final Review and Approval

## 17.1 Review Checklist

- [ ] Incident record is complete to the extent reasonably possible.
- [ ] Findings are supported by evidence or clearly marked as uncertain.
- [ ] Timeline is sufficiently detailed.
- [ ] Impact and scope have been assessed.
- [ ] Root cause and contributing factors are documented or identified as unresolved.
- [ ] Response and recovery actions are recorded.
- [ ] Security and privacy implications have been assessed where applicable.
- [ ] Legal and contractual obligations have been considered.
- [ ] Stakeholder communication is documented.
- [ ] Evidence is stored appropriately.
- [ ] Lessons learned are recorded.
- [ ] Corrective actions have owners.
- [ ] Residual risks are documented and escalated where necessary.
- [ ] Required follow-up records are linked.

## 17.2 Review and Acknowledgment

| Role                                  | Name   | Decision / Acknowledgment       | Date   | Reference   |
| ------------------------------------- | ------ | ------------------------------- | ------ | ----------- |
| Incident Commander                    | [Name] | [Reviewed / Pending]            | [Date] | [Reference] |
| Technical Lead                        | [Name] | [Reviewed / Pending]            | [Date] | [Reference] |
| System Owner                          | [Name] | [Reviewed / Pending]            | [Date] | [Reference] |
| Business Owner                        | [Name] | [Reviewed / Pending / N/A]      | [Date] | [Reference] |
| Security / Privacy Responsible Person | [Name] | [Reviewed / Pending / N/A]      | [Date] | [Reference] |
| CTO / Authorized Authority            | [Name] | [Accepted / Returned / Pending] | [Date] | [Reference] |

**Final Incident Status:**

[Closed / Closed with Follow-up Actions / Open.]

**Final Review Notes:**

[Comments or outstanding matters.]

---

# 18. Document History

| Version | Date   | Author   | Change Description                |
| ------- | ------ | -------- | --------------------------------- |
| 1.0     | [Date] | [Author] | Initial incident report template. |

---

# Related Engineering Documents

| Document                                                | Purpose                                                                   |
| ------------------------------------------------------- | ------------------------------------------------------------------------- |
| `07-production-operations/incident-management.md`       | Governs incident declaration, response, escalation, recovery, and review. |
| `07-production-operations/monitoring.md`                | Defines monitoring and alerting requirements.                             |
| `07-production-operations/logging-and-observability.md` | Defines logging, telemetry, and observability practices.                  |
| `07-production-operations/backup-and-recovery.md`       | Governs backup and restoration activities.                                |
| `07-production-operations/disaster-recovery.md`         | Governs coordinated recovery of critical technology services.             |
| `07-production-operations/production-readiness.md`      | Defines production readiness and operational acceptance.                  |
| `04-security/security-governance.md`                    | Defines security governance and accountability.                           |
| `04-security/vulnerability-management.md`               | Governs vulnerability identification, prioritization, and remediation.    |
| `04-security/threat-modeling.md`                        | Supports threat identification and analysis.                              |
| `04-security/data-protection.md`                        | Defines data protection and privacy requirements.                         |
| `09-maintenance/maintenance-policy.md`                  | Governs corrective and preventive system maintenance.                     |
| `09-maintenance/technical-debt.md`                      | Records and prioritizes technical debt.                                   |
| `01-governance/exception-management.md`                 | Governs formal exceptions and risk acceptance.                            |
| `10-templates/security-assessment.md`                   | Provides a structured security assessment record.                         |
| `10-templates/threat-model.md`                          | Provides a structured threat model.                                       |
| `10-templates/maintenance-plan.md`                      | Provides a maintenance planning record.                                   |

---

**End of Template**

**Template Status:** Draft for Approval

This template becomes an approved reusable engineering artifact only after formal review and approval through the applicable document governance process.
