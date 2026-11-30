# Engineering Exception Management

**Document ID:** DI-ENG-EXC-001  
**Owner:** Chief Technology Officer (CTO)  
**Approving Authority:** CTO  
**Version:** 1.0  
**Status:** Draft for Approval  
**Classification:** Internal – Engineering Governance  
**Effective Date:** Upon formal approval  
**Review Cycle:** Annually  
**Parent Policy:** DI-ENG-POL-001 – Engineering Policy  
**Related Documents:** Engineering Governance, Roles and Responsibilities, Project Classification

---

## 1. Purpose

This document defines the process for requesting, assessing, approving, recording and reviewing exceptions to Durable Impact's mandatory engineering requirements.

Exceptions provide a controlled mechanism for addressing justified technical, operational or business constraints without compromising accountability, security or governance.

An exception is a formally authorized deviation from a specific requirement. It does not constitute a general exemption from the Engineering Policy or other applicable obligations.

## 2. Scope

This procedure applies to all projects, applications, infrastructure, engineering activities and external contributors subject to Durable Impact's engineering governance framework.

It covers temporary or, where specifically justified, longer-term deviations from approved internal engineering policies, standards and procedures.

## 3. Exception Principles

All exceptions must follow these principles:

1. **Justification:** Every exception must address a legitimate and documented need.
2. **Risk awareness:** The consequences of non-compliance must be assessed before approval.
3. **Proportionality:** The assessment and required safeguards must reflect the system's classification and the potential impact.
4. **Accountability:** Every exception must have an identifiable owner and approving authority.
5. **Time limitation:** Exceptions must have a defined expiry or review date.
6. **Traceability:** Requests, decisions, safeguards and closure evidence must be recorded.
7. **No automatic precedent:** Approval of one exception does not authorize similar deviations elsewhere.

## 4. Requirements That Cannot Be Waived Internally

An internal exception cannot authorize:

- Violation of applicable laws or binding regulatory obligations.
- Breach of contractual commitments without the necessary contractual authorization.
- Unauthorized disclosure, access or processing of information.
- Circumvention of mandatory security controls where doing so would create unacceptable risk.
- Actions outside the approving authority's delegated powers.

Where a requirement originates from law, regulation, contract or another external obligation, the appropriate legal, contractual or management authority must be consulted. The CTO cannot independently waive obligations outside the CTO's authority.

## 5. Exception Request

The Technical Lead, Project Technical Owner or relevant engineering owner may submit an exception request.

Each request must contain:

| Required Information   | Description                                                                  |
| ---------------------- | ---------------------------------------------------------------------------- |
| Request identification | Unique reference and submission date.                                        |
| Project or system      | Name and applicable classification.                                          |
| Requirement            | Exact policy, standard or control affected.                                  |
| Proposed deviation     | What cannot or will not be implemented as required.                          |
| Justification          | Why compliance is currently impractical or unsuitable.                       |
| Risk assessment        | Potential security, operational, financial, legal and business consequences. |
| Compensating controls  | Measures proposed to reduce the associated risks.                            |
| Ownership              | Person responsible for implementing and monitoring the exception.            |
| Duration               | Requested start date, expiry date and review date.                           |
| Remediation plan       | Steps and target date for achieving compliance, where applicable.            |

Incomplete requests may be returned for additional information.

## 6. Risk Assessment and Approval

The CTO evaluates each request based on:

- The importance and intent of the affected requirement.
- The system's classification and business criticality.
- The likelihood and potential impact of the resulting risk.
- The effectiveness of proposed compensating controls.
- The availability of reasonable alternatives.
- The duration and scope of the requested deviation.
- Applicable legal, contractual and security obligations.

Approval authority is determined as follows:

| Exception context                            | Approval authority                                                                                                           |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Standard internal requirement, Tier 1 system | CTO or formally delegated authority.                                                                                         |
| Requirement affecting a Tier 2 system        | CTO.                                                                                                                         |
| Requirement affecting a Tier 3 system        | CTO, following appropriate risk and security review.                                                                         |
| External legal or contractual obligation     | Relevant authorized legal, contractual or management authority, in addition to internal technical approval where applicable. |

A delegated approver must operate within the limits of their documented authority.

The person requesting an exception must not be its sole approver.

The CTO may reject any request presenting unacceptable risk, regardless of business convenience or delivery pressure.

## 7. Exception Decisions

Every request must receive one of the following decisions:

| Decision                 | Meaning                                                                            |
| ------------------------ | ---------------------------------------------------------------------------------- |
| Approved                 | The deviation is authorized subject to documented conditions.                      |
| Approved with Conditions | Authorization is granted only after specified safeguards or actions are completed. |
| Rejected                 | The deviation is not authorized.                                                   |
| Returned for Review      | Additional evidence, clarification or risk assessment is required.                 |
| Withdrawn                | The requester has withdrawn the request.                                           |

Approval must be documented. Verbal authorization alone is insufficient for a normal exception.

No deviation is authorized merely because a request has been submitted or is awaiting a decision.

## 8. Exception Conditions and Validity

Every approved exception must specify:

- Its exact scope and affected requirements.
- The approved justification and accepted residual risk.
- Required compensating controls.
- The responsible owner.
- Approval date and approving authority.
- Expiry or mandatory review date.
- Remediation obligations, where applicable.

Exceptions should be granted for the shortest reasonable period.

Unless the CTO explicitly approves otherwise with documented justification, an exception must not exceed 90 days without reassessment and renewed authorization.

An exception does not automatically renew. Continued deviation requires reassessment and approval before expiry.

## 9. Implementation and Monitoring

The assigned exception owner is responsible for ensuring that all approval conditions are implemented and maintained.

The Technical Lead or Project Technical Owner must:

- Monitor compliance with the approved conditions.
- Escalate any material change in the associated risk.
- Report control failures or unexpected consequences.
- Track remediation activities.
- Provide evidence when the exception is closed.

The CTO may require additional safeguards, suspend an exception or revoke approval if its conditions are violated or its risk becomes unacceptable.

## 10. Emergency Exceptions

An emergency may require temporary deviation from a normal engineering control to restore critical services, contain an active incident or prevent significant business harm.

In such cases:

- The deviation must be limited to what is necessary to address the emergency.
- The CTO or authorized incident decision-maker must be informed as soon as reasonably possible.
- The action, justification, affected systems and risks must be recorded.
- Appropriate compensating controls must be applied.
- A retrospective review and formal record must be completed as soon as practicable after stabilization.

Emergency authorization must not become a permanent substitute for the normal exception process.

## 11. Exception Register

The CTO must maintain a centralized record of all approved, rejected, expired and revoked exception requests.

At minimum, the register must contain:

- Exception reference.
- Project or system and classification.
- Affected requirement.
- Requester and exception owner.
- Risk assessment and decision.
- Approving authority and approval date.
- Conditions and compensating controls.
- Expiry and review dates.
- Remediation status.
- Closure, revocation or renewal details.

Access to sensitive exception records must be restricted appropriately.

## 12. Closure, Renewal and Revocation

An exception may be closed when:

- The affected requirement has been satisfied.
- The deviation is no longer necessary.
- The affected system or functionality has been retired.
- The exception has been formally revoked.

Closure must be supported by appropriate evidence.

Renewal requires a new or updated risk assessment and explicit authorization. Repeated renewals should trigger review of whether the underlying requirement, architecture or delivery approach needs to be addressed more permanently.

## 13. Non-Compliance

A deviation implemented without the required authorization constitutes non-compliance with the Engineering Policy.

Such cases must be escalated to the CTO, assessed for associated risk and addressed through appropriate corrective action.

Where necessary, the CTO may require remediation, restrict deployment, suspend access or initiate further investigation in accordance with company procedures.

## 14. Related Documents

- `01-governance/engineering-policy.md`
- `01-governance/engineering-governance.md`
- `01-governance/roles-and-responsibilities.md`
- `01-governance/project-classification.md`
- `01-governance/standards-register.md`
- `07-production-operations/incident-management.md`

## 15. Approval

This document becomes effective upon formal approval by the Chief Technology Officer.

| Approval       | Authority                | Status  |
| -------------- | ------------------------ | ------- |
| Final approval | Chief Technology Officer | Pending |

---

## Revision History

| Version | Date    | Description   | Author |
| ------- | ------- | ------------- | ------ |
| 1.0     | Pending | Initial draft | CTO    |
