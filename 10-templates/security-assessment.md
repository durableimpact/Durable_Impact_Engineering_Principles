# Security Assessment

| Field                   | Value                                                                                                                                                                                                                                                                                                             |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Document Type**       | Reusable Engineering Template                                                                                                                                                                                                                                                                                     |
| **Template ID**         | DI-TPL-SEC-001                                                                                                                                                                                                                                                                                                    |
| **Version**             | 1.0                                                                                                                                                                                                                                                                                                               |
| **Status**              | Draft for Approval                                                                                                                                                                                                                                                                                                |
| **Document Owner**      | Chief Technology Officer (CTO)                                                                                                                                                                                                                                                                                    |
| **Approving Authority** | According to project classification and security governance requirements                                                                                                                                                                                                                                          |
| **Classification**      | Internal — may contain sensitive security information                                                                                                                                                                                                                                                             |
| **Effective Date**      | Upon formal approval                                                                                                                                                                                                                                                                                              |
| **Parent Standard**     | Security Governance                                                                                                                                                                                                                                                                                               |
| **Related Documents**   | Project Brief, Project Classification, Security Governance, Application Security, Secure Coding, Identity and Access Management, Data Protection, Infrastructure Security, Threat Modeling, Vulnerability Management, Security Review Checklist, Architecture Document, Incident Management, Exception Management |

---

# Instructions for Use

This template provides a structured method for assessing the security posture of a software application, system, infrastructure environment, integration, or significant technical change.

It is intended to help Durable Impact:

- Understand the system's security context and exposure.
- Identify relevant threats, vulnerabilities, and security risks.
- Evaluate the design and effectiveness of existing security controls.
- Record security weaknesses and evidence.
- Determine inherent and residual risk.
- Define remediation and risk treatment actions.
- Support architecture reviews, security verification, production readiness, and ongoing assurance.

Use this template for:

- New applications before significant implementation or production deployment.
- Existing applications undergoing security assessment.
- Major changes to application architecture, infrastructure, data processing, or integrations.
- Systems handling sensitive, financial, personal, or business-critical information.
- Significant security incidents or material changes in threat exposure.
- Third-party systems for which Durable Impact has relevant assessment rights or responsibilities.

The assessment must be proportionate to the system's classification, exposure, data sensitivity, business impact, and applicable obligations.

A simplified assessment may be appropriate for low-risk changes. A more comprehensive assessment is expected for sensitive and critical systems.

## Completion Rules

1. Define the assessment scope before evaluating controls.
2. Use current, reliable evidence wherever possible.
3. Distinguish implemented controls from planned or assumed controls.
4. Identify the threats and risks relevant to the actual system.
5. Evaluate control effectiveness rather than merely recording control existence.
6. Record both inherent and residual risk.
7. Assign owners and target dates to remediation actions.
8. Identify risks requiring formal acceptance or escalation.
9. Protect the assessment and its supporting evidence from unauthorized access.
10. Reassess when material changes or security events invalidate previous conclusions.

**Important:** A completed assessment is not proof that a system is secure, certified, or free from vulnerabilities. It records the security posture and known risks based on the scope, evidence, methods, and assessment date.

An assessment does not replace penetration testing, vulnerability scanning, threat modeling, code review, compliance audits, or formal risk acceptance where those activities are independently required.

---

# 1. Assessment Identification and Control

## 1.1 Assessment Information

| Field                         | Details                                                              |
| ----------------------------- | -------------------------------------------------------------------- |
| Assessment ID                 | [Unique assessment identifier]                                       |
| Project / System Name         | [Name]                                                               |
| Project ID                    | [Identifier]                                                         |
| System Owner                  | [Name / Role]                                                        |
| Business Owner                | [Name / Role]                                                        |
| Technical Lead                | [Name / Role]                                                        |
| Assessment Lead               | [Name / Role]                                                        |
| Security Reviewer             | [Name / Role]                                                        |
| Project Classification        | [Tier 1 / Tier 2 / Tier 3]                                           |
| Assessment Type               | [Initial / Periodic / Change-driven / Incident-driven / Third-party] |
| Assessment Version            | [Version]                                                            |
| Assessment Start Date         | [Date]                                                               |
| Assessment Completion Date    | [Date]                                                               |
| Assessment Status             | [Draft / In Progress / Under Review / Completed / Superseded]        |
| Related Architecture Document | [Reference]                                                          |
| Related Threat Model          | [Reference / Not Applicable]                                         |
| Previous Assessment           | [Reference / Not Applicable]                                         |

## 1.2 Assessment Purpose

Select or describe the reason for this assessment:

- [ ] Initial security assessment.
- [ ] Pre-production security assessment.
- [ ] Periodic security review.
- [ ] Major architectural or infrastructure change.
- [ ] New integration or external service.
- [ ] New data processing activity.
- [ ] Security incident or significant vulnerability.
- [ ] Third-party security assessment.
- [ ] Compliance or contractual requirement.
- [ ] Other: [Specify].

**Assessment Objective:**

[Describe what the assessment is intended to establish.]

## 1.3 Assessment Scope

**Systems and Components Included:**

[Identify the applications, services, APIs, databases, infrastructure, environments, integrations, and other assets included.]

**Excluded Components:**

[Identify components outside the assessment boundary and explain why they are excluded.]

**Assessment Boundaries:**

[Describe technical, organizational, geographical, and provider boundaries relevant to the assessment.]

**Assessment Limitations:**

[Identify unavailable evidence, inaccessible environments, testing restrictions, unverified assumptions, and other limitations.]

## 1.4 Assessment Approach

Describe the assessment methods used.

Possible methods include:

- Documentation and configuration review.
- Architecture and design review.
- Threat modeling.
- Security control inspection.
- Source code review.
- Static Application Security Testing (SAST).
- Dynamic Application Security Testing (DAST).
- Software Composition Analysis (SCA).
- Infrastructure and configuration assessment.
- Vulnerability scanning.
- Penetration testing.
- Access control and identity review.
- Interviews with system and operational owners.
- Review of previous incidents and security findings.
- Review of third-party assurance evidence.

| Method                 | Applied?         | Scope   | Tool / Evidence Reference | Limitations   |
| ---------------------- | ---------------- | ------- | ------------------------- | ------------- |
| Architecture review    | [Yes / No / N/A] | [Scope] | [Reference]               | [Limitations] |
| Threat modeling        | [Yes / No / N/A] | [Scope] | [Reference]               | [Limitations] |
| Code review            | [Yes / No / N/A] | [Scope] | [Reference]               | [Limitations] |
| Vulnerability scanning | [Yes / No / N/A] | [Scope] | [Reference]               | [Limitations] |
| Penetration testing    | [Yes / No / N/A] | [Scope] | [Reference]               | [Limitations] |
| Configuration review   | [Yes / No / N/A] | [Scope] | [Reference]               | [Limitations] |
| Access review          | [Yes / No / N/A] | [Scope] | [Reference]               | [Limitations] |
| Other                  | [Yes / No / N/A] | [Scope] | [Reference]               | [Limitations] |

A method marked Not Applicable must have a reasonable justification where it would otherwise be expected for the system's risk level.

---

# 2. System Context and Security Profile

## 2.1 System Overview

**System Purpose:**

[Describe the system's business purpose and principal functions.]

**Architecture Summary:**

[Summarize the application architecture, infrastructure, major components, and external dependencies.]

**Deployment Model:**

[On-premises / Cloud / Managed hosting / Hybrid / Other.]

**Lifecycle Stage:**

[Discovery / Development / Testing / Staging / Production / Maintenance / Retirement.]

## 2.2 System Components and Assets

Identify assets that require protection.

| Asset ID | Asset               | Description   | Owner   | Environment   | Importance |
| -------- | ------------------- | ------------- | ------- | ------------- | ---------- |
| AST-001  | [Application]       | [Description] | [Owner] | [Environment] | [Level]    |
| AST-002  | [Database]          | [Description] | [Owner] | [Environment] | [Level]    |
| AST-003  | [API / Integration] | [Description] | [Owner] | [Environment] | [Level]    |
| AST-004  | [Infrastructure]    | [Description] | [Owner] | [Environment] | [Level]    |

Include relevant:

- Application components.
- Databases and data stores.
- APIs and integration endpoints.
- User and administrator accounts.
- Service accounts and credentials.
- Infrastructure and network resources.
- Source code and build pipelines.
- Deployment artifacts.
- Backup and recovery resources.
- Logging and monitoring systems.
- External services and providers.
- Business processes dependent on the system.

## 2.3 Data Classification and Sensitivity

| Data Category         | Description   | Classification   | Processing Purpose | Protection Requirements |
| --------------------- | ------------- | ---------------- | ------------------ | ----------------------- |
| [Personal data]       | [Description] | [Classification] | [Purpose]          | [Requirements]          |
| [Financial data]      | [Description] | [Classification] | [Purpose]          | [Requirements]          |
| [Business data]       | [Description] | [Classification] | [Purpose]          | [Requirements]          |
| [Authentication data] | [Description] | [Classification] | [Purpose]          | [Requirements]          |

Identify:

- Personal and sensitive personal data.
- Financial and transaction data.
- Authentication credentials and secrets.
- Confidential business information.
- Intellectual property.
- Operational and security information.
- Data received from third parties.
- Data transferred outside the system or jurisdiction.

Refer to the Data Protection standard for detailed classification, processing, and privacy requirements.

## 2.4 Business Criticality and Impact

Describe the consequences of compromise, unauthorized disclosure, alteration, or unavailability.

| Impact Area        | Potential Consequence | Impact Level                     | Rationale |
| ------------------ | --------------------- | -------------------------------- | --------- |
| Confidentiality    | [Consequence]         | [Low / Medium / High / Critical] | [Reason]  |
| Integrity          | [Consequence]         | [Level]                          | [Reason]  |
| Availability       | [Consequence]         | [Level]                          | [Reason]  |
| Financial          | [Consequence]         | [Level]                          | [Reason]  |
| Legal / Regulatory | [Consequence]         | [Level]                          | [Reason]  |
| Operational        | [Consequence]         | [Level]                          | [Reason]  |
| Reputational       | [Consequence]         | [Level]                          | [Reason]  |
| User / Customer    | [Consequence]         | [Level]                          | [Reason]  |

## 2.5 Exposure Profile

| Exposure Area                | Description        | Applicable? | Notes   |
| ---------------------------- | ------------------ | ----------- | ------- |
| Public internet access       | [Public endpoints] | [Yes / No]  | [Notes] |
| External APIs                | [Interfaces]       | [Yes / No]  | [Notes] |
| Remote administrative access | [Access paths]     | [Yes / No]  | [Notes] |
| Third-party services         | [Providers]        | [Yes / No]  | [Notes] |
| Mobile clients               | [Applications]     | [Yes / No]  | [Notes] |
| Internal network access      | [Network exposure] | [Yes / No]  | [Notes] |
| Sensitive data processing    | [Data categories]  | [Yes / No]  | [Notes] |
| Privileged operations        | [Capabilities]     | [Yes / No]  | [Notes] |

## 2.6 Assessment Dependencies

Identify external parties or resources whose cooperation is required.

| Dependency             | Responsible Party | Required Information / Access | Status   |
| ---------------------- | ----------------- | ----------------------------- | -------- |
| [Hosting provider]     | [Owner]           | [Information]                 | [Status] |
| [Application team]     | [Owner]           | [Information]                 | [Status] |
| [Third-party provider] | [Owner]           | [Information]                 | [Status] |

---

# 3. Assessment Criteria and Risk Methodology

This section establishes the method used to evaluate risks and control effectiveness.

The same method should be applied consistently within an assessment. If a different methodology is required by a contractual, regulatory, or adopted standard, document the applicable method and its relationship to this assessment.

## 3.1 Risk Assessment Model

Assess each identified risk by considering:

1. The relevant asset, business process, or security objective.
2. The threat source or threat event.
3. The vulnerability, weakness, or exposure that could be exploited.
4. The likelihood of the event occurring under the stated conditions.
5. The potential impact if it occurs.
6. The existing controls and their demonstrated effectiveness.
7. The remaining exposure after those controls are considered.

Distinguish the following:

| Risk Concept          | Meaning                                                                                  |
| --------------------- | ---------------------------------------------------------------------------------------- |
| Inherent Risk         | Risk before considering the effectiveness of existing controls.                          |
| Existing Controls     | Controls that are actually implemented and relevant to the risk.                         |
| Control Effectiveness | Evidence-based assessment of how well those controls prevent, detect, or limit the risk. |
| Residual Risk         | Risk remaining after considering the effectiveness of existing controls.                 |
| Target Risk           | Expected risk level after planned remediation or additional treatment.                   |

A planned control must not be counted as an implemented control.

A policy or documented procedure alone does not establish that a technical or operational control is functioning effectively.

## 3.2 Likelihood Scale

Use the following qualitative scale where a more detailed quantitative model is not justified.

| Level | Rating         | Description                                                                                          |
| ----- | -------------- | ---------------------------------------------------------------------------------------------------- |
| 1     | Rare           | The event is considered unlikely under current conditions, with limited supporting indicators.       |
| 2     | Unlikely       | The event is possible but not expected in normal circumstances.                                      |
| 3     | Possible       | The event is credible and could occur under foreseeable conditions.                                  |
| 4     | Likely         | The event is expected to occur in relevant operating conditions or has strong supporting indicators. |
| 5     | Almost Certain | The event is occurring, recurring, or highly likely under current conditions.                        |

Likelihood should consider:

- Exposure and accessibility.
- Threat actor capability and motivation.
- Exploitability.
- Existing security controls.
- Known exploitation activity.
- System complexity and attack surface.
- Historical incidents and observed events.
- Relevant threat intelligence.

## 3.3 Impact Scale

| Level | Rating     | Description                                                                                                                       |
| ----- | ---------- | --------------------------------------------------------------------------------------------------------------------------------- |
| 1     | Negligible | Minimal effect, limited disruption, or insignificant loss.                                                                        |
| 2     | Minor      | Limited operational or business impact that can be addressed through routine response.                                            |
| 3     | Moderate   | Material disruption, loss, or exposure requiring coordinated remediation.                                                         |
| 4     | Major      | Significant financial, operational, legal, privacy, or reputational consequences.                                                 |
| 5     | Severe     | Critical business disruption, substantial data compromise, severe legal consequences, or major harm to users or the organization. |

Impact must consider the most relevant consequences, including confidentiality, integrity, availability, financial loss, privacy, legal exposure, and business continuity.

Do not average materially different impacts in a way that hides a severe consequence.

## 3.4 Risk Rating Matrix

For consistent qualitative prioritization, use:

\[
\text{Risk Score} = \text{Likelihood} \times \text{Impact}
\]

| Score | Risk Level | Indicative Treatment                                                                   |
| ----: | ---------- | -------------------------------------------------------------------------------------- |
|   1–4 | Low        | Manage through normal controls and routine monitoring.                                 |
|   5–9 | Moderate   | Define appropriate treatment and monitor the risk.                                     |
| 10–16 | High       | Prioritize treatment and obtain appropriate technical oversight.                       |
| 17–25 | Critical   | Escalate promptly; do not proceed with affected activities where risk is unacceptable. |

This matrix is an internal qualitative prioritization aid, not a universal measurement of cybersecurity risk.

A critical vulnerability, known active exploitation, serious legal obligation, or unacceptable threat to users must not be downgraded solely because a numerical score is lower.

The assessment lead must document the reasoning behind material ratings.

## 3.5 Control Effectiveness Scale

| Rating              | Meaning                                                                                 | Evidence Expectation                                           |
| ------------------- | --------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Effective           | Control is implemented, appropriately designed, and supported by evidence of operation. | Relevant test, configuration, record, or operational evidence. |
| Partially Effective | Control exists but has material gaps, inconsistent operation, or incomplete coverage.   | Evidence of implementation and identified deficiencies.        |
| Ineffective         | Control is absent, incorrectly designed, bypassable, or not operating as intended.      | Evidence of failure, weakness, or absence.                     |
| Not Verified        | Available evidence is insufficient to establish effectiveness.                          | Evidence gap and required validation identified.               |
| Not Applicable      | Control does not apply to the assessed system or scope.                                 | Documented justification.                                      |

Do not treat Not Verified as equivalent to Effective.

---

# 4. Security Governance and Accountability

## 4.1 Assessment Participants

| Role                              | Name   | Responsibility                                                                                     |
| --------------------------------- | ------ | -------------------------------------------------------------------------------------------------- |
| CTO                               | [Name] | Technical and security authority; risk escalation and approval within governance responsibilities. |
| System Owner                      | [Name] | System information, control ownership, remediation coordination.                                   |
| Technical Lead                    | [Name] | Technical architecture, implementation, and remediation feasibility.                               |
| Assessment Lead                   | [Name] | Assessment coordination, evidence review, and findings.                                            |
| Security Reviewer                 | [Name] | Security analysis and control evaluation.                                                          |
| Business Owner                    | [Name] | Business impact and operational context.                                                           |
| Data / Privacy Owner              | [Name] | Data sensitivity and privacy obligations.                                                          |
| Infrastructure / Operations Owner | [Name] | Infrastructure, operational, and recovery controls.                                                |
| External Provider                 | [Name] | Evidence and responsibilities within contractual scope.                                            |

Roles may be combined in a lean team where appropriate.

However, the person responsible for implementing a control or remediation should not be the sole independent reviewer of its effectiveness when independent review is warranted by the system's risk.

## 4.2 Responsibility Boundaries

Identify which security responsibilities belong to:

- Durable Impact.
- The application owner.
- The development team.
- Infrastructure and hosting providers.
- Third-party service providers.
- Customers or system users.
- Other contractual parties.

| Security Responsibility | Responsible Party | Evidence / Contract Reference |
| ----------------------- | ----------------- | ----------------------------- |
| Application security    | [Party]           | [Reference]                   |
| Infrastructure security | [Party]           | [Reference]                   |
| Identity management     | [Party]           | [Reference]                   |
| Data protection         | [Party]           | [Reference]                   |
| Incident notification   | [Party]           | [Reference]                   |
| Backup and recovery     | [Party]           | [Reference]                   |

---

# 5. Security Control Assessment

Assess controls according to their relevance to the system's architecture, exposure, classification, and data.

Use the following register to identify applicable controls, evaluate their implementation, and record supporting evidence.

A control category may contain multiple individual controls. Material controls should be assessed separately rather than receiving one broad rating that conceals gaps.

## 5.1 Control Assessment Register

| Control ID | Security Domain         | Control Objective / Requirement | Implementation Status                      | Effectiveness | Evidence Reference | Finding ID          |
| ---------- | ----------------------- | ------------------------------- | ------------------------------------------ | ------------- | ------------------ | ------------------- |
| CTRL-001   | Identity and Access     | [Objective]                     | [Implemented / Partial / Planned / Absent] | [Rating]      | [Reference]        | [Finding ID / None] |
| CTRL-002   | Data Protection         | [Objective]                     | [Status]                                   | [Rating]      | [Reference]        | [Finding ID / None] |
| CTRL-003   | Application Security    | [Objective]                     | [Status]                                   | [Rating]      | [Reference]        | [Finding ID / None] |
| CTRL-004   | Infrastructure Security | [Objective]                     | [Status]                                   | [Rating]      | [Reference]        | [Finding ID / None] |

## 5.2 Identity and Access Management

Assess the following where applicable:

- Identity provisioning and deprovisioning.
- Authentication mechanisms.
- Multi-factor authentication for relevant access.
- Password and credential handling.
- Session and token management.
- Authorization and permission enforcement.
- Role and privilege separation.
- Administrative access.
- Service accounts and machine identities.
- Access reviews.
- Failed authentication and account abuse protections.
- Account recovery procedures.
- Third-party and contractor access.

**Assessment Notes:**

[Describe the implementation and identified gaps.]

**Evidence:**

[Reference access policies, configuration, test results, or review records.]

## 5.3 Application Security

Assess:

- Input validation.
- Injection prevention.
- Output encoding.
- Cross-site scripting protections.
- Cross-site request forgery protections where applicable.
- Server-side authorization.
- Object-level access controls.
- Business logic security.
- Secure error handling.
- File upload and download controls.
- API security.
- Session management.
- Security headers and browser protections.
- Rate limiting and abuse prevention.
- Secure configuration.
- Security testing and code review.

For web applications, OWASP ASVS may be adopted as a structured verification baseline. Record the exact version and selected verification scope. Do not claim ASVS compliance solely because a checklist was consulted.

## 5.4 Data Protection and Privacy

Assess:

- Data classification and ownership.
- Data minimization.
- Purpose limitation.
- Access restrictions.
- Encryption and other appropriate safeguards.
- Secure data transmission.
- Sensitive data exposure.
- Data segregation.
- Data retention and deletion.
- Non-production data handling.
- Backup protection.
- Data export and transfer.
- Privacy-related logging restrictions.
- Third-party data processing.
- Data subject rights where applicable.
- Breach response arrangements.

**Assessment Notes:**

[Describe the implementation and gaps.]

## 5.5 Infrastructure and Network Security

Assess:

- Infrastructure inventory.
- Secure configuration and hardening.
- Network segmentation and exposure.
- Firewall and access rules.
- Remote administrative access.
- Operating system and runtime security.
- Cloud security responsibilities.
- Container and orchestration security where applicable.
- Secrets and key management.
- Environment isolation.
- Infrastructure as Code security.
- Patch and vulnerability management.
- Backup and recovery controls.
- Infrastructure monitoring.
- Decommissioning and resource cleanup.

## 5.6 Secure Development and Software Supply Chain

Assess:

- Secure development practices.
- Code review.
- Branch and repository protection.
- CI/CD pipeline permissions.
- Build environment security.
- Dependency inventory and vulnerability analysis.
- Software composition and licensing review.
- Secret scanning.
- Static and dynamic security testing.
- Artifact integrity and provenance where required.
- Deployment approvals.
- Protection of source code and build credentials.
- AI-assisted development risks where relevant.

## 5.7 Logging, Monitoring, and Detection

Assess:

- Security event identification.
- Authentication and authorization event logging.
- Privileged activity logging.
- Detection of suspicious behavior.
- Application and infrastructure monitoring.
- Log access restrictions.
- Sensitive information redaction.
- Log integrity and retention.
- Alerting and escalation.
- Incident investigation capability.
- Monitoring of third-party dependencies.
- Detection of monitoring failures.

## 5.8 Operational Security and Resilience

Assess:

- Incident response arrangements.
- Vulnerability management.
- Security patching.
- Backup protection and restoration.
- Disaster recovery.
- Business continuity dependencies.
- Configuration and change management.
- Operational ownership.
- Third-party incident coordination.
- Security awareness and administrative procedures where applicable.

## 5.9 Third-Party and External Service Security

Assess:

- Provider security responsibilities.
- Provider access to system data.
- Contractual security commitments.
- Provider authentication and access controls.
- Data processing and transfer arrangements.
- Provider vulnerability management.
- Incident notification arrangements.
- Subprocessor dependencies.
- Availability and recovery commitments.
- Data return and deletion on termination.
- Exit and migration options.
- Available assurance reports and evidence.

---

# 6. Threat and Risk Assessment

This section records the security risks identified during the assessment.

Where a separate threat model exists, reference it and record the risks requiring treatment rather than duplicating the complete threat analysis.

## 6.1 Threat Sources

Identify relevant threat sources.

| Threat Source                      | Description   | Relevant Capabilities | Applicability    |
| ---------------------------------- | ------------- | --------------------- | ---------------- |
| External attackers                 | [Description] | [Capabilities]        | [Yes / No / TBD] |
| Malicious insiders                 | [Description] | [Capabilities]        | [Yes / No / TBD] |
| Compromised accounts               | [Description] | [Capabilities]        | [Yes / No / TBD] |
| Malicious or compromised suppliers | [Description] | [Capabilities]        | [Yes / No / TBD] |
| Accidental user actions            | [Description] | [Capabilities]        | [Yes / No / TBD] |
| Infrastructure compromise          | [Description] | [Capabilities]        | [Yes / No / TBD] |
| Automated abuse                    | [Description] | [Capabilities]        | [Yes / No / TBD] |

## 6.2 Risk Register

Assign each risk a unique identifier.

| Field                    | Details                                   |
| ------------------------ | ----------------------------------------- |
| Risk ID                  | RSK-001                                   |
| Risk Title               | [Short description]                       |
| Affected Asset           | [Asset ID]                                |
| Threat Source            | [Threat source]                           |
| Threat Event             | [What could happen]                       |
| Vulnerability / Weakness | [Enabling weakness]                       |
| Attack Path / Scenario   | [How the event could occur]               |
| Potential Consequence    | [Business and technical impact]           |
| Existing Controls        | [Relevant implemented controls]           |
| Control Effectiveness    | [Rating]                                  |
| Inherent Likelihood      | [1–5]                                     |
| Inherent Impact          | [1–5]                                     |
| Inherent Risk Score      | [Calculated score]                        |
| Residual Likelihood      | [1–5]                                     |
| Residual Impact          | [1–5]                                     |
| Residual Risk Score      | [Calculated score]                        |
| Risk Owner               | [Name / Role]                             |
| Treatment Decision       | [Mitigate / Avoid / Transfer / Accept]    |
| Status                   | [Open / In Treatment / Accepted / Closed] |

## 6.3 Risk Scenario Description

For significant risks, document the scenario in detail.

**Risk ID:** RSK-001

**Scenario:**

[Describe the threat actor or event, the weakness being exploited, the affected asset, and the expected consequences.]

**Attack Path:**

[Describe the plausible sequence of events.]

**Existing Controls:**

[Identify the controls currently implemented and the evidence supporting their effectiveness.]

**Risk Analysis:**

[Explain likelihood, impact, assumptions, and rating rationale.]

**Potential Business Consequences:**

[Describe relevant operational, financial, legal, privacy, reputational, or user impacts.]

**Residual Exposure:**

[Explain what remains possible despite existing controls.]

## 6.4 Risk Prioritization

| Risk ID | Risk Title | Inherent Level | Residual Level | Treatment Priority | Owner   |
| ------- | ---------- | -------------- | -------------- | ------------------ | ------- |
| RSK-001 | [Risk]     | [Level]        | [Level]        | [Priority]         | [Owner] |
| RSK-002 | [Risk]     | [Level]        | [Level]        | [Priority]         | [Owner] |

Risk priority should reflect more than the numerical score.

Consider:

- Active exploitation.
- Exposure to the public internet.
- Privileged access.
- Sensitive data exposure.
- Critical business operations.
- Legal and contractual obligations.
- Ease of exploitation.
- Availability of effective mitigations.
- Potential impact on users and third parties.

---

# 7. Security Findings

A finding records an identified weakness, control deficiency, vulnerability, or non-conformity supported by assessment evidence.

Not every risk is necessarily a confirmed technical finding. For example, uncertainty about a provider's control may create a risk or evidence gap without proving that the provider's system is vulnerable.

## 7.1 Finding Classification

Use the following severity categories:

| Severity      | Description                                                                                                                                                 |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Critical      | A weakness with the potential for severe compromise or impact, such as major unauthorized access, critical data compromise, or control of critical systems. |
| High          | A weakness that could result in significant compromise, sensitive data exposure, privilege escalation, or material business disruption.                     |
| Medium        | A weakness with meaningful but more limited impact, exploitability, or exposure.                                                                            |
| Low           | A weakness with limited direct impact or constrained exploitability that should still be addressed appropriately.                                           |
| Informational | An observation, improvement opportunity, or condition that does not currently represent a confirmed vulnerability.                                          |

Severity must be based on the actual system context, exploitability, exposure, business impact, and available evidence.

CVSS may support technical vulnerability severity assessment, but must not be used as the sole measure of organizational risk.

## 7.2 Finding Register

| Finding ID | Title     | Affected Asset | Severity   | Evidence Reference | Status |
| ---------- | --------- | -------------- | ---------- | ------------------ | ------ |
| FIND-001   | [Finding] | [Asset]        | [Severity] | [Evidence]         | [Open] |
| FIND-002   | [Finding] | [Asset]        | [Severity] | [Evidence]         | [Open] |

## 7.3 Finding Detail

### Finding: FIND-001

| Field                | Details                                                                  |
| -------------------- | ------------------------------------------------------------------------ |
| Finding ID           | FIND-001                                                                 |
| Title                | [Finding title]                                                          |
| Severity             | [Critical / High / Medium / Low / Informational]                         |
| Category             | [Application / Infrastructure / Identity / Data / Process / Third Party] |
| Affected Component   | [Component]                                                              |
| Affected Environment | [Environment]                                                            |
| Related Risk         | [RSK-001]                                                                |
| Related Control      | [CTRL-001]                                                               |
| Discovery Method     | [Review / Scan / Test / Inspection / Other]                              |
| Discovery Date       | [Date]                                                                   |
| Finding Owner        | [Name / Role]                                                            |

**Description:**

[Explain the weakness clearly and factually.]

**Evidence:**

[Reference relevant configuration, test output, logs, screenshots, code references, or other supporting material. Avoid placing sensitive credentials or unnecessary personal data in the report.]

**Security Impact:**

[Explain what an attacker or unauthorized user could achieve.]

**Exploitability and Exposure:**

[Describe access requirements, affected interfaces, attack conditions, and relevant constraints.]

**Recommended Remediation:**

[Describe the corrective action or mitigation.]

**Verification Method:**

[Explain how remediation will be validated.]

**Status:**

[Open / In Progress / Remediated / Pending Verification / Accepted / Closed.]

## 7.4 Finding Severity and Risk Relationship

Finding severity and risk level are related but not interchangeable.

For example:

- A technically severe vulnerability on an isolated, non-production system may have a different organizational risk from the same vulnerability on a public production system.
- A moderate technical weakness affecting a critical financial workflow may have a high business impact.
- A missing control may represent a significant risk even when no exploitable vulnerability has yet been demonstrated.

Document the reasoning when finding severity and residual risk level differ materially.

---

# 8. Security Testing and Verification Evidence

## 8.1 Security Testing Summary

| Test / Review       | Scope   | Date   | Performed By   | Result   | Evidence    |
| ------------------- | ------- | ------ | -------------- | -------- | ----------- |
| Vulnerability scan  | [Scope] | [Date] | [Owner / Tool] | [Result] | [Reference] |
| SAST                | [Scope] | [Date] | [Owner / Tool] | [Result] | [Reference] |
| DAST                | [Scope] | [Date] | [Owner / Tool] | [Result] | [Reference] |
| Dependency analysis | [Scope] | [Date] | [Owner / Tool] | [Result] | [Reference] |
| Penetration test    | [Scope] | [Date] | [Owner]        | [Result] | [Reference] |
| Manual review       | [Scope] | [Date] | [Owner]        | [Result] | [Reference] |

## 8.2 Test Limitations

Document:

- Components not tested.
- Environments not available.
- Credentials or permissions not provided.
- Testing restrictions.
- Inaccessible third-party services.
- Known limitations of automated tools.
- Areas requiring specialist testing.
- Tests that were planned but not performed.

A clean automated scan does not establish the absence of vulnerabilities.

## 8.3 Verification Evidence Register

| Evidence ID | Description | Source   | Collection Date | Relevant Finding / Control | Storage Reference |
| ----------- | ----------- | -------- | --------------- | -------------------------- | ----------------- |
| EVD-001     | [Evidence]  | [Source] | [Date]          | [ID]                       | [Reference]       |
| EVD-002     | [Evidence]  | [Source] | [Date]          | [ID]                       | [Reference]       |

Evidence should be:

- Relevant to the control or finding being assessed.
- Sufficient to support the conclusion.
- Current enough for the assessment purpose.
- Traceable to its source.
- Protected against unauthorized modification or disclosure.
- Collected in a manner that respects privacy, confidentiality, and contractual restrictions.

---

# 9. Remediation and Risk Treatment Plan

Identified risks must have an explicit treatment decision and an accountable owner.

## 9.1 Treatment Options

| Treatment        | Meaning                                                                                                                                                                                                      |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Mitigate         | Implement or improve controls to reduce likelihood, impact, or both.                                                                                                                                         |
| Avoid            | Remove the activity, exposure, or condition creating the risk.                                                                                                                                               |
| Transfer / Share | Allocate or share part of the financial or operational consequence through appropriate contractual or insurance arrangements. This does not eliminate underlying accountability or all security obligations. |
| Accept           | Formally accept the remaining risk through the applicable authority and exception-management process.                                                                                                        |

## 9.2 Remediation Register

| Action ID | Related Risk / Finding | Remediation Action | Priority   | Owner   | Target Date | Status |
| --------- | ---------------------- | ------------------ | ---------- | ------- | ----------- | ------ |
| ACT-001   | [RSK-001 / FIND-001]   | [Action]           | [Priority] | [Owner] | [Date]      | [Open] |
| ACT-002   | [RSK-002 / FIND-002]   | [Action]           | [Priority] | [Owner] | [Date]      | [Open] |

## 9.3 Remediation Detail

### Action: ACT-001

| Field              | Details                          |
| ------------------ | -------------------------------- |
| Action ID          | ACT-001                          |
| Related Finding    | [FIND-001]                       |
| Related Risk       | [RSK-001]                        |
| Remediation Owner  | [Name / Role]                    |
| Priority           | [Critical / High / Medium / Low] |
| Target Completion  | [Date]                           |
| Dependencies       | [Dependencies]                   |
| Required Resources | [Resources]                      |

**Remediation Description:**

[Describe the required change.]

**Expected Security Outcome:**

[Explain how the action reduces the identified risk.]

**Implementation Reference:**

[Issue / Pull Request / Change Record / Other.]

**Verification Criteria:**

[Define the evidence required to demonstrate that the action is effective.]

**Verification Result:**

[Pending / Passed / Failed.]

## 9.4 Remediation Prioritization

Prioritize actions using:

- Risk severity and residual exposure.
- Active exploitation or known attack activity.
- Sensitive data or privileged access implications.
- Business and operational criticality.
- Legal and contractual obligations.
- Exploitability and exposure.
- Availability of effective mitigation.
- Dependencies and remediation complexity.

Do not use arbitrary universal remediation deadlines.

Where a formal vulnerability management policy defines response expectations, apply those requirements. Where it does not, establish justified target dates based on risk and operational constraints.

## 9.5 Remediation Verification

An action is not complete merely because an implementation task has been closed.

Verification must establish that:

1. The intended corrective action has been implemented.
2. The original weakness has been addressed.
3. Relevant regression or security tests have passed.
4. The evidence corresponds to the final implementation.
5. Remaining exposure has been reassessed.
6. Any additional risks have been recorded.

The person implementing a high-risk remediation should not be its sole independent verifier where separate review is warranted.

---

# 10. Residual Risk and Risk Acceptance

## 10.1 Residual Risk Summary

| Risk ID | Original Risk | Existing Controls | Additional Treatment | Residual Level | Status                     |
| ------- | ------------- | ----------------- | -------------------- | -------------- | -------------------------- |
| RSK-001 | [Description] | [Controls]        | [Actions]            | [Level]        | [Open / Accepted / Closed] |

## 10.2 Risks Requiring Acceptance

For any risk proposed for acceptance, document:

| Field                      | Details                                 |
| -------------------------- | --------------------------------------- |
| Risk ID                    | [RSK-001]                               |
| Risk Description           | [Description]                           |
| Affected System            | [System]                                |
| Residual Risk Level        | [Level]                                 |
| Reason for Acceptance      | [Justification]                         |
| Compensating Controls      | [Controls]                              |
| Consequences               | [Potential impact]                      |
| Risk Owner                 | [Name / Role]                           |
| Proposed Acceptance Period | [Period]                                |
| Remediation Plan           | [Plan / Not Planned with Justification] |
| Review Date                | [Date]                                  |

## 10.3 Risk Acceptance Authority

Risk acceptance must follow the organization's governance and exception-management requirements.

The following principles apply:

- The requester must not be the sole approver of the risk.
- Acceptance must be informed by the documented impact and residual exposure.
- The approver must have authority over the affected risk.
- Security and technical review must be obtained where appropriate.
- Legal, regulatory, and contractual obligations cannot be waived through internal risk acceptance.
- Acceptance must be time-bound or subject to a defined reassessment trigger.
- Compensating controls and remediation conditions must be recorded.
- Material changes invalidate previous acceptance where they alter the underlying risk.

**A security assessment does not itself constitute risk acceptance.**

## 10.4 Risk Acceptance Record

| Field                | Details                                          |
| -------------------- | ------------------------------------------------ |
| Acceptance ID        | [Identifier]                                     |
| Risk ID              | [RSK-001]                                        |
| Risk Owner           | [Name / Role]                                    |
| Approving Authority  | [Name / Role]                                    |
| Decision             | [Approved / Rejected / Approved with Conditions] |
| Decision Date        | [Date]                                           |
| Conditions           | [Conditions]                                     |
| Expiry / Review Date | [Date]                                           |
| Exception Record     | [Reference]                                      |

---

# 11. Overall Security Assessment Conclusion

## 11.1 Security Posture Summary

Summarize the overall security posture based on the evidence and scope of the assessment.

**Assessment Summary:**

[Describe the system's principal security strengths, weaknesses, and material exposure.]

**Key Strengths:**

- [Strength]
- [Strength]

**Material Weaknesses:**

- [Weakness]
- [Weakness]

**Unresolved Risks:**

- [Risk]
- [Risk]

**Evidence Limitations:**

[Describe limitations affecting confidence in the assessment.]

## 11.2 Assessment Outcome

Select one:

- [ ] Satisfactory within the assessed scope.
- [ ] Satisfactory with conditions and tracked remediation.
- [ ] Further security work required before the relevant approval.
- [ ] Unsatisfactory — material risks remain unresolved.
- [ ] Inconclusive — insufficient evidence to reach a reliable conclusion.

The outcome must be supported by the findings and risk register.

A Satisfactory outcome does not mean the system is free of vulnerabilities or that all security risks have been eliminated.

## 11.3 Production or Change Readiness Recommendation

Where the assessment supports a production release or significant change, record the security recommendation separately from release authorization.

- [ ] No material security objection identified within the assessed scope.
- [ ] Proceed subject to documented conditions.
- [ ] Further security verification required.
- [ ] Do not proceed until specified critical risks are addressed.
- [ ] Escalate for formal risk decision.

**Conditions:**

[Specify any outstanding requirements, controls, verification, or approvals.]

**Recommendation Rationale:**

[Explain the conclusion.]

The security assessment provides input to release readiness and production authorization. It does not independently authorize a deployment.

---

# 12. Review and Approval

## 12.1 Assessment Review

| Review Area                      | Reviewer | Result              | Comments   |
| -------------------------------- | -------- | ------------------- | ---------- |
| Assessment scope and methodology | [Name]   | [Pass / Fail / N/A] | [Comments] |
| System and data classification   | [Name]   | [Pass / Fail / N/A] | [Comments] |
| Control evaluation               | [Name]   | [Pass / Fail / N/A] | [Comments] |
| Risk assessment                  | [Name]   | [Pass / Fail / N/A] | [Comments] |
| Findings and evidence            | [Name]   | [Pass / Fail / N/A] | [Comments] |
| Remediation actions              | [Name]   | [Pass / Fail / N/A] | [Comments] |
| Residual risk                    | [Name]   | [Pass / Fail / N/A] | [Comments] |
| Assessment conclusion            | [Name]   | [Pass / Fail / N/A] | [Comments] |

## 12.2 Approval Record

| Role                               | Name   | Decision                            | Date   | Comments   |
| ---------------------------------- | ------ | ----------------------------------- | ------ | ---------- |
| Assessment Lead                    | [Name] | [Reviewed]                          | [Date] | [Comments] |
| Technical Lead                     | [Name] | [Reviewed]                          | [Date] | [Comments] |
| System Owner                       | [Name] | [Acknowledged]                      | [Date] | [Comments] |
| Security Authority / CTO           | [Name] | [Approved / Rejected / Conditional] | [Date] | [Comments] |
| Business / Risk Owner, if required | [Name] | [Decision]                          | [Date] | [Comments] |

Approval confirms that the assessment has been reviewed and its conclusions are acknowledged within the stated scope.

It does not automatically approve unresolved risks, exceptions, or production deployment.

---

# 13. Follow-up and Continuous Assessment

## 13.1 Reassessment Triggers

Reassessment should occur when material changes affect the system's security posture, including:

- Significant architecture or infrastructure changes.
- New public-facing endpoints.
- New integrations or third-party providers.
- Changes in identity or authorization mechanisms.
- New categories of sensitive data.
- Significant changes in data processing or transfers.
- Major dependency or technology changes.
- New critical vulnerabilities or active exploitation.
- Security incidents.
- Changes in applicable legal or contractual obligations.
- Significant changes in hosting or operational responsibilities.

## 13.2 Reassessment Schedule

| Assessment Scope     | Review Frequency / Trigger      | Responsible Owner | Next Review |
| -------------------- | ------------------------------- | ----------------- | ----------- |
| [System / Component] | [Risk-based interval / Trigger] | [Owner]           | [Date]      |

Do not use one universal review frequency for every application. The frequency must reflect risk, change rate, exposure, obligations, and the system's operational context.

## 13.3 Follow-up Register

| Follow-up ID | Action / Risk | Responsible Owner | Target Date | Status   | Evidence    |
| ------------ | ------------- | ----------------- | ----------- | -------- | ----------- |
| FUP-001      | [Action]      | [Owner]           | [Date]      | [Status] | [Reference] |

---

# 14. Evidence and Document Handling

Security assessment records may reveal vulnerabilities, infrastructure details, access paths, security configurations, and other information that could facilitate attacks if disclosed.

Therefore:

- Store completed assessments in an access-controlled location.
- Limit access to people with a legitimate business or technical need.
- Do not include passwords, API keys, private keys, tokens, or other usable secrets.
- Redact sensitive personal information that is not necessary for the assessment.
- Store detailed test output separately where it contains sensitive technical information.
- Preserve evidence integrity and traceability.
- Apply appropriate retention and disposal requirements.
- Restrict external distribution unless authorized.
- Record material disclosures and transfers where required.

**Evidence Storage Location:**

[Approved repository / restricted location.]

**Access Restrictions:**

[Describe access limitations.]

**Retention Reference:**

[Applicable records management or contractual requirement.]

**Distribution:**

[Authorized recipients.]

---

# 15. Assessment Change History

| Version | Date   | Author   | Description                  |
| ------- | ------ | -------- | ---------------------------- |
| 1.0     | [Date] | [Author] | Initial security assessment. |

Material changes to scope, risk ratings, findings, remediation decisions, and acceptance records must be documented.

---

# 16. Related Engineering Documents

| Document                                               | Purpose                                                  |
| ------------------------------------------------------ | -------------------------------------------------------- |
| `01-governance/project-classification.md`              | Determines the system's risk classification.             |
| `01-governance/exception-management.md`                | Governs formal exceptions and risk-related deviations.   |
| `02-development-lifecycle/requirements-engineering.md` | Establishes requirements engineering.                    |
| `02-development-lifecycle/architecture-approval.md`    | Governs architecture approval.                           |
| `03-architecture/architecture-principles.md`           | Establishes architecture principles.                     |
| `03-architecture/architecture-document.md`             | Provides the architecture description template.          |
| `04-security/security-governance.md`                   | Establishes security governance.                         |
| `04-security/secure-coding.md`                         | Defines secure coding requirements.                      |
| `04-security/application-security.md`                  | Defines application security requirements.               |
| `04-security/identity-and-access-management.md`        | Defines identity and access requirements.                |
| `04-security/data-protection.md`                       | Defines data protection requirements.                    |
| `04-security/infrastructure-security.md`               | Defines infrastructure security requirements.            |
| `04-security/threat-modeling.md`                       | Defines threat modeling practices.                       |
| `04-security/vulnerability-management.md`              | Defines vulnerability handling and remediation.          |
| `04-security/security-review-checklist.md`             | Provides a supporting security review checklist.         |
| `07-production-operations/incident-management.md`      | Defines incident management.                             |
| `09-maintenance/dependency-management.md`              | Defines dependency and software supply-chain management. |
| `10-templates/threat-model.md`                         | Provides the threat modeling template.                   |
| `10-templates/architecture-document.md`                | Provides the architecture documentation template.        |

---

**End of Template**

**Template Status:** Draft for Approval

This template becomes an approved reusable engineering artifact only after formal review and approval through the applicable document governance process.
