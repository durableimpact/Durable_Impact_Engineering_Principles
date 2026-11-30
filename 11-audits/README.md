# Audit Records

| Field                   | Value                                                                   |
| ----------------------- | ----------------------------------------------------------------------- |
| **Document ID**         | DI-AUD-README-001                                                       |
| **Document Owner**      | Chief Technology Officer (CTO)                                          |
| **Approving Authority** | CTO                                                                     |
| **Version**             | 1.0                                                                     |
| **Status**              | Draft for Approval                                                      |
| **Classification**      | Internal — Restricted where records contain sensitive information       |
| **Effective Date**      | Upon approval                                                           |
| **Review Cycle**        | At least annually and following material changes to the audit framework |
| **Parent Framework**    | Durable Impact Engineering Governance                                   |

---

## 1. Purpose

This directory contains completed engineering assessments, audit reports, remediation roadmaps, and engineering maturity reviews conducted for systems, projects, infrastructure, processes, and technical capabilities within Durable Impact's responsibility.

It provides a structured location for recording:

- What was assessed and why.
- The scope, criteria, methodology, and limitations of each assessment.
- Evidence examined and findings established.
- Identified risks, weaknesses, and improvement opportunities.
- Decisions, remediation actions, owners, and follow-up results.
- Engineering maturity observations and improvement priorities.

These records support engineering governance, risk management, technical oversight, accountability, and continuous improvement.

This directory stores **assessment records and their supporting outputs**. It does not replace the policies, standards, procedures, or templates that govern engineering activities.

## 2. Directory Structure

```text
11-audits/
│
├── README.md
│
├── assessment-reports/
│   └── Completed assessment and audit reports
│
├── remediation-roadmaps/
│   └── Plans for addressing assessment findings
│
└── maturity-reviews/
    └── Engineering capability and process maturity assessments
```

### 2.1 `assessment-reports/`

Contains formal records of completed assessments, audits, technical reviews, and evaluations.

Examples include:

- Legacy system audits.
- Application and infrastructure security assessments.
- Architecture and technical quality assessments.
- Data protection and privacy assessments.
- Production readiness or operational reviews.
- Targeted reviews of engineering processes or controls.

An assessment report should identify its scope, objectives, criteria, methodology, evidence sources, limitations, findings, risk implications, recommendations, and relevant review or approval decisions.

Assessment conclusions must distinguish verified facts from assumptions, observations, and unverified statements.

### 2.2 `remediation-roadmaps/`

Contains plans for addressing findings and improvement opportunities identified through audits, assessments, incidents, reviews, or other governance activities.

A roadmap should link each action to its originating finding or risk and identify, as applicable:

- Action identifier and description.
- Source assessment and finding reference.
- Priority and risk rationale.
- Responsible owner.
- Dependencies and required resources.
- Target date or planning period.
- Current status.
- Verification and closure evidence.

A roadmap is a controlled remediation record, not an independent authorization to accept risk or defer mandatory requirements.

Completion of an action does not automatically establish that the underlying finding has been resolved. Closure requires appropriate verification.

### 2.3 `maturity-reviews/`

Contains assessments of the maturity and effectiveness of engineering capabilities, practices, and governance processes.

Reviews may examine areas such as:

- Engineering governance and delivery practices.
- Software quality and testing.
- Application and infrastructure security.
- DevOps and deployment capabilities.
- Production operations and reliability.
- Documentation and knowledge management.
- Maintenance and technical debt management.

Each review should state the assessment model or criteria used, its version where applicable, the scope, evidence, assessment approach, findings, and improvement priorities.

Maturity ratings or scores must be interpreted in the context of the selected model and assessment scope. They are not, by themselves, evidence of certification, regulatory compliance, or security assurance.

## 3. Relationship with Engineering Standards and Templates

Audit records must be produced and maintained consistently with the applicable approved engineering documents.

Relevant references include:

| Reference                                 | Purpose                                                                  |
| ----------------------------------------- | ------------------------------------------------------------------------ |
| `01-governance/engineering-policy.md`     | Establishes the overarching engineering policy.                          |
| `01-governance/engineering-governance.md` | Defines governance, oversight, and technical authority.                  |
| `01-governance/project-classification.md` | Provides the system risk classification framework.                       |
| `01-governance/standards-register.md`     | Records controlled engineering documents and adopted external standards. |
| `01-governance/exception-management.md`   | Governs formal exceptions and risk-related deviations.                   |
| `09-maintenance/technical-debt.md`        | Governs technical debt identification and management.                    |
| `10-templates/legacy-audit.md`            | Provides the template for legacy system audits.                          |
| `10-templates/security-assessment.md`     | Provides the security assessment record template.                        |
| `10-templates/threat-model.md`            | Provides the threat modelling template.                                  |
| `10-templates/maintenance-plan.md`        | Provides the maintenance planning template.                              |
| `10-templates/incident-report.md`         | Provides the incident reporting template.                                |

The applicable template should be used or adapted when one exists. Material deviations from an established template should be documented where they affect assessment consistency or completeness.

Templates are starting points for producing records; they are not substitutes for professional assessment, evidence collection, or appropriate approval.

## 4. Assessment Governance

### 4.1 Initiation and authorization

An assessment may be initiated because of:

- A scheduled governance or assurance activity.
- A new system being brought under Durable Impact's responsibility.
- A material architectural, operational, or security change.
- A significant incident or recurring technical failure.
- A legacy system review or modernization decision.
- A management request or identified risk.
- A contractual, legal, or regulatory requirement.

The assessment should have an identified sponsor or commissioning authority, a defined purpose, and an appropriately assigned assessment owner.

The scope and depth of the assessment should be proportionate to the system's classification, business impact, exposure, complexity, and assessment objectives.

### 4.2 Assessment independence and objectivity

Assessments must be conducted objectively and supported by evidence.

Where practical, reviewers should be independent of the activities or controls being assessed. For high-risk or critical systems, additional independence and specialist review should be considered according to the applicable governance requirements.

Durable Impact does not assume that a dedicated internal audit department exists. Assessments may be conducted by appropriately qualified internal personnel or external specialists, depending on their purpose, risk, and required independence.

A person responsible for implementing a control should not present their own implementation as independently verified without a separate review or other suitable evidence.

### 4.3 Findings and risk treatment

Findings must be recorded clearly and supported by sufficient evidence.

Each finding should, where applicable, identify:

- The affected system, component, process, or control.
- The condition observed.
- The applicable requirement, criterion, or expected outcome.
- Supporting evidence and assessment limitations.
- The potential consequence and risk implications.
- Recommended corrective or improvement actions.
- An accountable owner and follow-up status.

Findings, risk ratings, and remediation priorities should follow the applicable assessment methodology and risk governance documents.

Risk acceptance must follow `01-governance/exception-management.md`. Recording a finding, assigning an action, or including a risk in a roadmap does not constitute acceptance of that risk.

## 5. Record Identification and Naming

Every formal assessment record and roadmap must have a unique identifier.

Use the following naming convention:

```text
[record-type]-[system-or-project]-[YYYY-MM-DD]-[short-description].md
```

Examples:

```text
assessment-solysce-2026-11-27-legacy-system-review.md
assessment-joyfund-2026-11-27-security-review.md
roadmap-solysce-2026-11-27-security-remediation.md
maturity-engineering-2026-11-27-devops-review.md
```

The examples illustrate the naming convention only; they do not imply that the named systems have been assessed.

Where records are stored in another format, apply the same identification principles.

Each formal record should include metadata appropriate to its type:

- Record ID and title.
- System, project, or process assessed.
- Record type and classification.
- Assessment owner and contributors.
- Commissioning or approving authority, where applicable.
- Assessment period and issue date.
- Scope and methodology.
- Applicable criteria and reference documents.
- Status and version.
- Related assessment, finding, risk, and remediation identifiers.
- Review and approval history.

Use stable identifiers for findings and remediation actions so that references remain valid when records are updated.

## 6. Record Lifecycle and Version Control

Audit records should follow a controlled lifecycle.

Suggested record statuses are:

| Status       | Meaning                                                                     |
| ------------ | --------------------------------------------------------------------------- |
| Planned      | Assessment or record has been approved for preparation but has not started. |
| In Progress  | Assessment or record preparation is underway.                               |
| Under Review | Draft findings or outputs are being reviewed.                               |
| Issued       | The report or review has been formally issued.                              |
| Superseded   | A newer record has replaced the current version or assessment.              |
| Closed       | Required follow-up and administrative closure activities are complete.      |
| Archived     | The record has been moved to an appropriate archival location or state.     |

The status of a report must not be confused with the status of its findings or remediation actions. An issued report may contain findings that remain open for an extended period.

Records should be version-controlled. Material changes to scope, findings, risk conclusions, or recommendations must be reflected in the document history.

Superseded records should be retained where required for traceability and audit history. They should not be silently overwritten or deleted.

## 7. Evidence Management and Information Protection

Audit records may contain sensitive technical and organizational information, including:

- System architecture and infrastructure details.
- Vulnerabilities, weaknesses, and attack paths.
- Network and deployment configurations.
- Security controls and access arrangements.
- Business continuity and recovery weaknesses.
- Personal or confidential business information.
- Internal risk assessments and management decisions.

Access must therefore be restricted according to the information's classification, sensitivity, and legitimate business need.

### 7.1 Access and storage

- Store records only in approved, access-controlled repositories.
- Grant access to authorized personnel on a need-to-know basis.
- Review access when responsibilities change or access is no longer required.
- Do not place sensitive audit reports in public repositories or broadly accessible project folders.
- Do not include passwords, access tokens, private keys, or other operational secrets in audit documents.
- Do not include unnecessary raw personal data, production records, or sensitive customer information.
- Use appropriately protected evidence references or restricted evidence storage where attaching the original material would create unnecessary exposure.

A sanitized summary may be prepared for broader distribution when justified and authorized. Sanitization must not expose sensitive details through screenshots, metadata, attachments, or indirect references.

### 7.2 Evidence quality and traceability

Evidence must be sufficient to support the findings and conclusions made.

Where appropriate, evidence records should identify:

- Evidence ID and description.
- Source system or document.
- Collection date and time, including time zone where relevant.
- Collector or responsible person.
- Relevant version, configuration, or assessment period.
- Storage location or controlled reference.
- Integrity or authenticity considerations.
- Access restrictions and handling requirements.

Evidence should be preserved in a manner appropriate to its sensitivity and intended use. Where evidence integrity or chain of custody is material, appropriate safeguards and handling records must be maintained.

Assessment reports should retain enough supporting information to make conclusions traceable and facilitate review or repeatability, without unnecessarily duplicating sensitive source material.

## 8. Remediation Tracking and Closure

Findings requiring action should be transferred into an appropriate remediation roadmap or controlled tracking mechanism.

Remediation owners are responsible for providing progress updates and supporting evidence. The assessment owner or another appropriately authorized reviewer should verify closure according to the nature and risk of the finding.

Closure should consider whether:

- The corrective action was implemented.
- The implementation addresses the original finding.
- Relevant testing or verification was completed.
- Residual risks and limitations were assessed.
- Supporting evidence is available.
- Required approvals or risk decisions were obtained.

Where the original issue is not fully resolved, the record must explain the remaining gap and its treatment.

Actions must not be marked as resolved solely because implementation work was reported as complete.

## 9. Retention and Archival

Audit records and supporting evidence must be retained in accordance with applicable legal, regulatory, contractual, security, privacy, and business requirements.

No universal retention period is established by this README.

Before disposal or archival, the responsible owner must consider:

- Legal or regulatory retention obligations.
- Contractual requirements.
- Active investigations, disputes, or legal holds.
- Security and incident response requirements.
- The continuing need for historical engineering and risk decisions.
- Applicable data protection and deletion requirements.

Records must be securely disposed of when authorized retention requirements have been satisfied and no applicable hold or continuing business requirement prevents disposal.

## 10. Review and Continuous Improvement

Audit outputs should inform engineering governance and improvement activities.

The CTO or delegated authority should periodically review relevant records to identify:

- Recurring weaknesses across systems or projects.
- Systemic gaps in engineering controls or processes.
- Outstanding high-risk remediation actions.
- Repeated incidents or control failures.
- Areas requiring changes to engineering standards or reusable infrastructure.
- Opportunities to improve engineering capability and maturity.

Where findings indicate that an existing policy, standard, or procedure is inadequate, the appropriate controlled document should be reviewed and updated through its normal approval process.

Audit records must not become a substitute for maintaining current engineering standards.

## 11. Responsibilities

| Role                         | Responsibility                                                                                                                                                          |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **CTO**                      | Provides technical oversight, commissions or authorizes assessments as appropriate, reviews material findings, and oversees significant remediation and risk decisions. |
| **Assessment Owner**         | Defines assessment scope, coordinates assessment activities, ensures findings are documented, and manages the assessment record.                                        |
| **Assessor / Reviewer**      | Conducts objective assessment activities, records evidence, identifies findings, and communicates limitations.                                                          |
| **System / Technical Owner** | Provides access to relevant information, validates factual system context, owns assigned remediation actions, and supplies implementation evidence.                     |
| **Remediation Owner**        | Implements assigned actions, reports progress, and provides evidence for verification.                                                                                  |
| **Record Custodian**         | Maintains appropriate storage, access, version control, and archival arrangements where this responsibility is assigned.                                                |

Responsibilities may be combined in a lean team where appropriate. Required review independence and approval authority must nevertheless be preserved.

## 12. Compliance

All personnel and external contributors handling audit records must follow the applicable engineering governance, information security, data protection, access control, and contractual requirements.

Unauthorized disclosure, alteration, destruction, or concealment of audit records must be treated as a governance and security concern and escalated through the appropriate process.

Exceptions to mandatory requirements must follow `01-governance/exception-management.md`.

## 13. References

The following references inform the approach to assessment planning, evidence, findings, and remediation:

- **NIST SP 800-53A Rev. 5, Release 5.2.0** — Assessing Security and Privacy Controls in Information Systems and Organizations. Provides a risk-tailored approach to assessment planning, evidence, findings, and remediation.
- **NIST Risk Management Framework — Assess Step** — Describes assessment outcomes, reporting, and remediation activities.
- **Durable Impact Engineering Governance Framework** — Applicable approved policies, standards, procedures, and templates in this repository.

These references provide guidance and do not imply that Durable Impact is subject to a particular regulatory framework, has adopted every referenced control, or is certified against an external standard.

---

## Document History

| Version | Date    | Description   | Author |
| ------- | ------- | ------------- | ------ |
| 1.0     | Pending | Initial draft | CTO    |

## Approval

| Role                     | Name    | Decision | Date    |
| ------------------------ | ------- | -------- | ------- |
| Chief Technology Officer | Pending | Pending  | Pending |

**This document remains a Draft for Approval. It becomes authoritative only after formal approval.**
