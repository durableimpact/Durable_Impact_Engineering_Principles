# Code Review Record

| Field                   | Value                                                       |
| ----------------------- | ----------------------------------------------------------- |
| **Document Type**       | Reusable Engineering Template                               |
| **Template ID**         | DI-TPL-CR-001                                               |
| **Version**             | 1.0                                                         |
| **Status**              | Draft for Approval                                          |
| **Document Owner**      | Chief Technology Officer (CTO)                              |
| **Approving Authority** | According to applicable engineering governance requirements |
| **Classification**      | Internal                                                    |
| **Effective Date**      | Upon formal approval                                        |
| **Parent Standard**     | `05-quality-assurance/code-review.md`                       |

---

# Instructions for Use

This template records the review of a code change submitted through a pull request, merge request, or another controlled source-code integration process.

It provides evidence of:

- What change was reviewed and why.
- Which requirements and components were affected.
- Who performed the review.
- Which technical, quality, and security concerns were identified.
- How findings were resolved.
- Whether the reviewed change was approved for integration.

The level of detail should be proportionate to the change's complexity and risk.

For routine, low-risk changes, complete the identification, scope, relevant checklist items, findings, and decision sections. For security-sensitive or high-risk changes, complete the relevant technical and security analysis in greater detail.

**This template records a review; it does not replace the mandatory review process or approval authority defined in `05-quality-assurance/code-review.md`.**

## Completion Rules

1. Every review must identify the exact change being reviewed.
2. The reviewer must be sufficiently familiar with the affected technology and requirements.
3. The author cannot act as the independent reviewer of their own change.
4. Findings must be actionable and traceable.
5. Blocking findings must be resolved before approval.
6. Required automated checks must be completed according to the applicable quality gates.
7. The final integrated version must correspond to the reviewed version.
8. Material changes made after approval require appropriate re-review.
9. Review evidence must be retained in the source-control or approved engineering record system.

---

# 1. Review Identification

## 1.1 Change Information

| Field                        | Details                                                                                                       |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Review ID                    | [Unique identifier]                                                                                           |
| Project / Application        | [Name]                                                                                                        |
| Repository                   | [Repository name / URL]                                                                                       |
| Pull Request / Merge Request | [ID and link]                                                                                                 |
| Change Title                 | [Title]                                                                                                       |
| Author                       | [Name]                                                                                                        |
| Reviewer(s)                  | [Name(s)]                                                                                                     |
| Technical Lead               | [Name]                                                                                                        |
| Project Classification       | [Tier 1 / Tier 2 / Tier 3]                                                                                    |
| Change Type                  | [Feature / Bug Fix / Refactoring / Security Fix / Dependency Update / Infrastructure / Configuration / Other] |
| Review Date                  | [Date]                                                                                                        |
| Review Status                | [In Progress / Changes Requested / Approved / Closed]                                                         |

## 1.2 Version and Source Control References

| Field                       | Value                        |
| --------------------------- | ---------------------------- |
| Source Branch               | [Branch]                     |
| Target Branch               | [Branch]                     |
| Base Commit                 | [Commit SHA]                 |
| Reviewed Commit             | [Commit SHA]                 |
| Final Integrated Commit     | [Commit SHA, when available] |
| Release / Version Reference | [Version, if applicable]     |
| Related Issue / Task        | [Reference]                  |

The reviewed commit must identify the precise version examined by the reviewer. If additional commits materially change the implementation after review, the affected changes must be reviewed again.

## 1.3 Change Summary

**Purpose of the Change:**

[Explain the problem being solved or capability being introduced.]

**Expected Behavior:**

[Describe the intended behavior after the change.]

**Reason for Change:**

[Business requirement, defect, security finding, maintenance activity, technical debt, or other reason.]

**Scope of Change:**

[Summarize affected functionality, components, modules, APIs, databases, infrastructure, or integrations.]

**Out of Scope:**

[Identify related areas that are not being changed, if relevant.]

---

# 2. Change Impact Assessment

## 2.1 Affected Components

| Component   | Change Description | Impact   | Criticality |
| ----------- | ------------------ | -------- | ----------- |
| [Component] | [Description]      | [Impact] | [Level]     |
| [Component] | [Description]      | [Impact] | [Level]     |

## 2.2 Change Risk Indicators

Mark each applicable item.

| Indicator                                      | Yes / No / N/A | Notes   |
| ---------------------------------------------- | -------------- | ------- |
| New or modified authentication logic           | [ ]            | [Notes] |
| New or modified authorization logic            | [ ]            | [Notes] |
| Sensitive data processing or access            | [ ]            | [Notes] |
| Database schema or data migration              | [ ]            | [Notes] |
| Public API or external interface               | [ ]            | [Notes] |
| Third-party integration                        | [ ]            | [Notes] |
| Cryptographic implementation                   | [ ]            | [Notes] |
| File upload or file processing                 | [ ]            | [Notes] |
| Payment or financial transaction logic         | [ ]            | [Notes] |
| Privileged administrative functionality        | [ ]            | [Notes] |
| Infrastructure or deployment configuration     | [ ]            | [Notes] |
| CI/CD pipeline or build process                | [ ]            | [Notes] |
| Dependency addition, removal, or upgrade       | [ ]            | [Notes] |
| Concurrency or transaction behavior            | [ ]            | [Notes] |
| Security finding remediation                   | [ ]            | [Notes] |
| Material architecture or trust-boundary change | [ ]            | [Notes] |
| AI-generated or AI-assisted implementation     | [ ]            | [Notes] |
| Other significant risk                         | [ ]            | [Notes] |

**Overall Change Risk:**

[Low / Moderate / High / Critical]

**Risk Assessment Rationale:**

[Explain the classification and identify any areas requiring enhanced review.]

A small change can still be security-sensitive. Review depth must reflect the consequences and exposure of the affected functionality, not merely the number of lines changed.

## 2.3 Required Review Participants

| Review Role                    | Required?  | Assigned Reviewer | Completed? |
| ------------------------------ | ---------- | ----------------- | ---------- |
| Independent Code Reviewer      | [Yes / No] | [Name]            | [Yes / No] |
| Technical Lead Review          | [Yes / No] | [Name]            | [Yes / No] |
| Security Review                | [Yes / No] | [Name]            | [Yes / No] |
| Database / Data Review         | [Yes / No] | [Name]            | [Yes / No] |
| Infrastructure / DevOps Review | [Yes / No] | [Name]            | [Yes / No] |
| Other Specialist Review        | [Yes / No] | [Name]            | [Yes / No] |

**Reason for Additional Review:**

[Explain why specialist or independent review is required, or why an optional review is not applicable.]

---

# 3. Requirements and Design Traceability

## 3.1 Related Requirements

| Requirement ID                         | Requirement Description | Change Coverage                                        | Verification Reference |
| -------------------------------------- | ----------------------- | ------------------------------------------------------ | ---------------------- |
| [FR / NFR / SEC / DATA / INT / OPS ID] | [Description]           | [Implemented / Partially Implemented / Not Applicable] | [Test / Evidence]      |
| [ID]                                   | [Description]           | [Status]                                               | [Reference]            |

## 3.2 Related Technical Decisions

| Reference                     | Description                       | Impact on the Change |
| ----------------------------- | --------------------------------- | -------------------- |
| [ADR / Architecture Document] | [Decision or design reference]    | [Impact]             |
| [Threat Model]                | [Relevant threat or mitigation]   | [Impact]             |
| [Security Assessment]         | [Relevant finding or requirement] | [Impact]             |

## 3.3 Design Consistency

- [ ] The change is consistent with the approved architecture.
- [ ] The implementation respects established application structure and module boundaries.
- [ ] Dependencies and coupling are justified.
- [ ] Existing interfaces and compatibility expectations are respected.
- [ ] Relevant architecture decisions have been considered.
- [ ] Material design changes have been escalated for appropriate review.

**Design Review Notes:**

[Record material observations, deviations, or required architectural follow-up.]

---

# 4. Technical Review Checklist

Mark each item as **Pass**, **Finding**, **Not Applicable**, or **Not Verified**. Explain material exceptions and unresolved items.

## 4.1 Correctness and Functional Behavior

| Review Item                                                  | Result   | Notes / Finding Reference |
| ------------------------------------------------------------ | -------- | ------------------------- |
| Implementation matches the stated requirements.              | [Status] | [Notes]                   |
| Business rules are correctly enforced.                       | [Status] | [Notes]                   |
| Expected and boundary conditions are handled.                | [Status] | [Notes]                   |
| Invalid and unexpected inputs are handled safely.            | [Status] | [Notes]                   |
| Error and failure paths behave correctly.                    | [Status] | [Notes]                   |
| No unrelated behavior has been unintentionally changed.      | [Status] | [Notes]                   |
| Backward compatibility has been considered where applicable. | [Status] | [Notes]                   |

## 4.2 Code Quality and Maintainability

| Review Item                                                   | Result   | Notes / Finding Reference |
| ------------------------------------------------------------- | -------- | ------------------------- |
| Code is understandable and appropriately structured.          | [Status] | [Notes]                   |
| Functions, modules, and classes have clear responsibilities.  | [Status] | [Notes]                   |
| Abstractions and dependencies are justified.                  | [Status] | [Notes]                   |
| Naming and conventions are consistent.                        | [Status] | [Notes]                   |
| Duplication and unnecessary complexity are avoided.           | [Status] | [Notes]                   |
| Temporary workarounds and limitations are documented.         | [Status] | [Notes]                   |
| Existing code and interfaces are not unnecessarily disrupted. | [Status] | [Notes]                   |

## 4.3 Security

| Review Item                                                              | Result   | Notes / Finding Reference |
| ------------------------------------------------------------------------ | -------- | ------------------------- |
| Server-side input validation is implemented where required.              | [Status] | [Notes]                   |
| Injection and unsafe input-processing risks are addressed.               | [Status] | [Notes]                   |
| Authentication behavior is correct where applicable.                     | [Status] | [Notes]                   |
| Authorization is enforced at the appropriate server-side boundaries.     | [Status] | [Notes]                   |
| Sensitive data is protected against unauthorized access or exposure.     | [Status] | [Notes]                   |
| Secrets and credentials are not exposed in source code or logs.          | [Status] | [Notes]                   |
| Errors do not disclose unnecessary sensitive information.                | [Status] | [Notes]                   |
| File handling and external inputs are safely processed where applicable. | [Status] | [Notes]                   |
| Security-relevant events are handled and logged appropriately.           | [Status] | [Notes]                   |
| Relevant threats and existing security findings have been considered.    | [Status] | [Notes]                   |
| No obvious security regression has been introduced.                      | [Status] | [Notes]                   |

## 4.4 Data and Database Integrity

| Review Item                                                           | Result   | Notes / Finding Reference |
| --------------------------------------------------------------------- | -------- | ------------------------- |
| Data validation and integrity constraints are respected.              | [Status] | [Notes]                   |
| Database operations use safe query construction.                      | [Status] | [Notes]                   |
| Transactions are used where consistency requires them.                | [Status] | [Notes]                   |
| Concurrent operations and race conditions are considered.             | [Status] | [Notes]                   |
| Idempotency is implemented where duplicate processing is possible.    | [Status] | [Notes]                   |
| Data migrations are safe and compatible with the deployment approach. | [Status] | [Notes]                   |
| Destructive operations have appropriate safeguards.                   | [Status] | [Notes]                   |
| Sensitive data is not unnecessarily copied or exposed.                | [Status] | [Notes]                   |

## 4.5 Performance and Reliability

| Review Item                                                        | Result   | Notes / Finding Reference |
| ------------------------------------------------------------------ | -------- | ------------------------- |
| No unreasonable resource consumption is introduced.                | [Status] | [Notes]                   |
| Relevant query and processing efficiency has been considered.      | [Status] | [Notes]                   |
| External service failures are handled appropriately.               | [Status] | [Notes]                   |
| Timeouts, retries, and failure behavior are appropriate.           | [Status] | [Notes]                   |
| Background processing and asynchronous behavior are safe.          | [Status] | [Notes]                   |
| Resource limits and abuse scenarios are considered where relevant. | [Status] | [Notes]                   |

## 4.6 Testing and Verification

| Review Item                                                | Result   | Notes / Finding Reference |
| ---------------------------------------------------------- | -------- | ------------------------- |
| Relevant tests have been added or updated.                 | [Status] | [Notes]                   |
| Existing tests remain valid.                               | [Status] | [Notes]                   |
| Boundary and failure conditions are tested where relevant. | [Status] | [Notes]                   |
| Security-related behavior is covered by appropriate tests. | [Status] | [Notes]                   |
| Regression risks have been considered.                     | [Status] | [Notes]                   |
| Test results correspond to the reviewed implementation.    | [Status] | [Notes]                   |

## 4.7 Configuration and Documentation

| Review Item                                                      | Result   | Notes / Finding Reference |
| ---------------------------------------------------------------- | -------- | ------------------------- |
| Configuration changes are appropriate and documented.            | [Status] | [Notes]                   |
| Environment-specific values are handled safely.                  | [Status] | [Notes]                   |
| No production secrets or credentials are committed.              | [Status] | [Notes]                   |
| Relevant API or technical documentation is updated.              | [Status] | [Notes]                   |
| Operational or deployment documentation is updated where needed. | [Status] | [Notes]                   |
| Dependencies and licenses have been considered where relevant.   | [Status] | [Notes]                   |

## 4.8 Review Summary

**Technical Review Observations:**

[Summarize significant findings, design concerns, or areas that require follow-up.]

**Areas Not Verified:**

[Identify any areas that could not be reviewed and explain why.]

---

# 5. Security-Sensitive Change Review

Complete this section whenever the change affects authentication, authorization, sensitive data, cryptography, public interfaces, trust boundaries, privileged functionality, infrastructure security, or another material security control.

## 5.1 Security Review Scope

| Area                                      | Applicable? | Review Notes |
| ----------------------------------------- | ----------- | ------------ |
| Authentication and session management     | [Yes / No]  | [Notes]      |
| Authorization and privilege enforcement   | [Yes / No]  | [Notes]      |
| Input validation and injection prevention | [Yes / No]  | [Notes]      |
| Data protection and privacy               | [Yes / No]  | [Notes]      |
| Cryptography and secret management        | [Yes / No]  | [Notes]      |
| API and integration security              | [Yes / No]  | [Notes]      |
| File processing and storage               | [Yes / No]  | [Notes]      |
| Business logic and transaction integrity  | [Yes / No]  | [Notes]      |
| Infrastructure and configuration security | [Yes / No]  | [Notes]      |
| Logging and auditability                  | [Yes / No]  | [Notes]      |
| Threat-model mitigations                  | [Yes / No]  | [Notes]      |
| Other                                     | [Yes / No]  | [Notes]      |

## 5.2 Security Review Questions

- [ ] Are authorization decisions enforced on the server?
- [ ] Can the change expose data or functionality to unauthorized users?
- [ ] Can a user manipulate identifiers, roles, permissions, or transaction values?
- [ ] Can untrusted input reach sensitive operations without appropriate validation?
- [ ] Are secrets, credentials, or sensitive information protected?
- [ ] Can the change create a new attack path or weaken an existing control?
- [ ] Are external service responses and callbacks appropriately verified?
- [ ] Are relevant security requirements and threat mitigations satisfied?
- [ ] Are security-relevant failure conditions handled appropriately?
- [ ] Have relevant security tests or specialist reviews been completed?

**Security Review Findings:**

[Describe findings or reference the finding register.]

**Security Reviewer Conclusion:**

[Record the reviewer's conclusion and any conditions.]

---

# 6. Automated Checks and Test Evidence

## 6.1 Automated Verification Results

| Check                                      | Required?  | Result                  | Evidence / Link |
| ------------------------------------------ | ---------- | ----------------------- | --------------- |
| Build / Compilation                        | [Yes / No] | [Passed / Failed / N/A] | [Reference]     |
| Unit Tests                                 | [Yes / No] | [Passed / Failed / N/A] | [Reference]     |
| Integration Tests                          | [Yes / No] | [Passed / Failed / N/A] | [Reference]     |
| Regression Tests                           | [Yes / No] | [Passed / Failed / N/A] | [Reference]     |
| Linting / Formatting                       | [Yes / No] | [Passed / Failed / N/A] | [Reference]     |
| Static Application Security Testing        | [Yes / No] | [Passed / Failed / N/A] | [Reference]     |
| Software Composition / Dependency Analysis | [Yes / No] | [Passed / Failed / N/A] | [Reference]     |
| Secret Scanning                            | [Yes / No] | [Passed / Failed / N/A] | [Reference]     |
| Infrastructure / Configuration Validation  | [Yes / No] | [Passed / Failed / N/A] | [Reference]     |
| Other                                      | [Yes / No] | [Result]                | [Reference]     |

**Failed or Skipped Checks:**

[Identify failed or skipped checks, explain the reason, and reference any approved exception or follow-up action.]

A successful automated check does not replace human review. Likewise, human approval does not override mandatory automated quality or security gates.

## 6.2 Manual Verification

| Test / Verification | Expected Result | Actual Result | Evidence    | Status                      |
| ------------------- | --------------- | ------------- | ----------- | --------------------------- |
| [Test]              | [Expected]      | [Actual]      | [Reference] | [Passed / Failed / Pending] |
| [Test]              | [Expected]      | [Actual]      | [Reference] | [Status]                    |

## 6.3 Test Environment

| Field                     | Details                                      |
| ------------------------- | -------------------------------------------- |
| Environment               | [Development / Test / Staging / Other]       |
| Application Version       | [Version]                                    |
| Database / Schema Version | [Version]                                    |
| Test Data                 | [Description; do not include sensitive data] |
| Test Date                 | [Date]                                       |
| Test Owner                | [Name]                                       |

---

# 7. Review Findings

Record substantive defects, security concerns, design issues, missing requirements, and other actionable observations.

Minor stylistic preferences that do not affect correctness, maintainability, security, or established conventions should not be treated as blocking findings.

## 7.1 Finding Register

| Finding ID | Description   | Category                                                       | Severity / Priority | Location                  | Status                       |
| ---------- | ------------- | -------------------------------------------------------------- | ------------------- | ------------------------- | ---------------------------- |
| CRF-001    | [Description] | [Functional / Security / Quality / Data / Performance / Other] | [Level]             | [File / Line / Component] | [Open / Resolved / Accepted] |
| CRF-002    | [Description] | [Category]                                                     | [Level]             | [Location]                | [Status]                     |

## 7.2 Finding Detail

### Finding: CRF-001

| Field               | Details                                               |
| ------------------- | ----------------------------------------------------- |
| Finding ID          | CRF-001                                               |
| Title               | [Short description]                                   |
| Category            | [Category]                                            |
| Severity / Priority | [Level according to applicable policy]                |
| Location            | [File, function, line, or component]                  |
| Related Requirement | [Requirement ID / None]                               |
| Related Threat      | [Threat ID / None]                                    |
| Assigned Owner      | [Name]                                                |
| Status              | [Open / In Progress / Resolved / Accepted / Deferred] |

**Description:**

[Explain the issue and why it matters.]

**Expected Behavior:**

[Describe the required behavior.]

**Observed Behavior:**

[Describe the current behavior.]

**Impact:**

[Explain the functional, security, operational, or maintainability impact.]

**Required Action:**

[Describe the correction or decision required.]

**Resolution Reference:**

[Link to the corrective commit, issue, or discussion.]

**Verification:**

[Describe how the resolution was verified.]

**Reviewer Confirmation:**

[Name and date.]

## 7.3 Finding Resolution Summary

| Finding ID | Resolution    | Verification Evidence | Reviewer Confirmed |
| ---------- | ------------- | --------------------- | ------------------ |
| CRF-001    | [Description] | [Reference]           | [Yes / No]         |
| CRF-002    | [Description] | [Reference]           | [Yes / No]         |

**Outstanding Findings:**

[List unresolved findings.]

**Accepted or Deferred Findings:**

[List findings with the applicable authorization and tracking references.]

An unresolved finding must not be treated as resolved simply because the author has responded to a review comment. Resolution requires an appropriate corrective change, verification, or formally authorized disposition.

Blocking findings and unacceptable security risks prevent approval for integration. Non-blocking findings may remain open only where the applicable authority explicitly permits the disposition and residual risk is understood.

---

# 8. Author Response and Change Verification

## 8.1 Author Response

| Finding ID | Author Response | Corrective Action | Commit / Reference |
| ---------- | --------------- | ----------------- | ------------------ |
| CRF-001    | [Response]      | [Action]          | [Reference]        |
| CRF-002    | [Response]      | [Action]          | [Reference]        |

## 8.2 Changes After Review

**Were additional commits introduced after the review?**

[Yes / No]

If yes:

| Commit | Change Description | Re-review Required? | Re-review Reference |
| ------ | ------------------ | ------------------- | ------------------- |
| [SHA]  | [Description]      | [Yes / No]          | [Reference]         |

**Re-review Notes:**

[Describe the additional review performed and any changes to the original decision.]

## 8.3 Final Version Confirmation

- [ ] The final change corresponds to the reviewed implementation.
- [ ] Required corrective actions have been verified.
- [ ] Blocking findings are resolved.
- [ ] Required automated checks have passed.
- [ ] Required specialist reviews have been completed.
- [ ] No unreviewed material changes remain.

**Final Commit SHA:**

[Commit reference.]

---

# 9. Review Decision

## 9.1 Review Outcome

Select one:

- [ ] **Approved** — The change satisfies applicable review requirements and may proceed to the next authorized integration or release step.
- [ ] **Approved with Conditions** — The change may proceed subject to explicitly documented conditions and authorized dispositions.
- [ ] **Changes Requested** — Corrections or further evidence are required before approval.
- [ ] **Rejected** — The proposed implementation is not acceptable.
- [ ] **Withdrawn** — The change has been withdrawn from review.

**Decision Rationale:**

[Explain the decision.]

**Conditions / Outstanding Actions:**

[List conditions and responsible owners.]

## 9.2 Review Approval

| Role                                 | Name   | Decision   | Date   | Evidence / Reference |
| ------------------------------------ | ------ | ---------- | ------ | -------------------- |
| Independent Reviewer                 | [Name] | [Decision] | [Date] | [Reference]          |
| Security Reviewer, where required    | [Name] | [Decision] | [Date] | [Reference]          |
| Technical Lead / Authorized Approver | [Name] | [Decision] | [Date] | [Reference]          |

Approval must follow the authority and independence requirements in `05-quality-assurance/code-review.md` and `01-governance/roles-and-responsibilities.md`.

The author cannot approve their own change as the independent review.

## 9.3 Integration Confirmation

| Field                     | Details                           |
| ------------------------- | --------------------------------- |
| Integration Authorized By | [Name / Role]                     |
| Integration Date          | [Date]                            |
| Integrated Commit         | [Commit SHA]                      |
| Target Branch             | [Branch]                          |
| Integration Method        | [Merge / Squash / Rebase / Other] |
| CI/CD Reference           | [Link]                            |

Code review approval is not production release authorization. Integration, release readiness, production authorization, and operational acceptance remain separate governance decisions.

---

# 10. Special Review Considerations

Complete this section when relevant.

## 10.1 AI-Generated or AI-Assisted Code

**Was AI used to generate, modify, explain, or review the code?**

[Yes / No]

If yes:

| Field                    | Details                                 |
| ------------------------ | --------------------------------------- |
| Tool / Service           | [Name, where disclosure is appropriate] |
| Purpose                  | [Description]                           |
| Scope of AI Contribution | [Description]                           |
| Human Author Responsible | [Name]                                  |
| Verification Performed   | [Tests / Review / Other]                |

Confirm:

- [ ] The author understands the implementation and remains accountable for it.
- [ ] The code has been reviewed for correctness and security.
- [ ] Generated code has not been accepted solely because it appears plausible or passes compilation.
- [ ] Dependencies, licenses, and provenance have been considered where relevant.
- [ ] Confidential or sensitive information was not submitted to an external AI service without authorization.
- [ ] Relevant tests and security checks have been performed.

**Additional Notes:**

[Record relevant considerations.]

AI-assisted development does not reduce review, testing, security, or accountability requirements.

## 10.2 Emergency Change

**Is this an emergency change?**

[Yes / No]

If yes:

| Field                         | Details          |
| ----------------------------- | ---------------- |
| Emergency Reason              | [Description]    |
| Incident / Change Reference   | [Reference]      |
| Authorized By                 | [Name / Role]    |
| Expedited Review Scope        | [Description]    |
| Deferred Review Activities    | [Description]    |
| Retrospective Review Required | [Yes / No]       |
| Retrospective Review Owner    | [Name]           |
| Target Completion             | [Date / Trigger] |

Emergency changes may follow an authorized accelerated review procedure, but must retain appropriate evidence and receive the required retrospective review.

## 10.3 External Contributor Change

**Was the change submitted by an external contributor or provider?**

[Yes / No]

If yes:

| Field                        | Details       |
| ---------------------------- | ------------- |
| External Organization        | [Name]        |
| Contributor                  | [Name / Role] |
| Contract / Statement of Work | [Reference]   |
| Internal Technical Owner     | [Name]        |
| Required Acceptance Evidence | [Reference]   |

External delivery does not replace Durable Impact's internal review and acceptance responsibilities.

---

# 11. Review Closure and Records

## 11.1 Closure Checklist

- [ ] Change identity and commit references are recorded.
- [ ] Review scope and impact are documented.
- [ ] Required independent review is complete.
- [ ] Required security and specialist reviews are complete.
- [ ] Relevant checklist sections are completed.
- [ ] Findings have been resolved or formally dispositioned.
- [ ] Required tests and automated checks have evidence.
- [ ] Final integrated version is identified.
- [ ] Approval decision and authority are recorded.
- [ ] Outstanding actions have owners and tracking references.
- [ ] Review evidence is retained in the approved engineering repository.

## 11.2 Evidence Location

| Evidence Type                | Location / Reference |
| ---------------------------- | -------------------- |
| Pull Request / Merge Request | [Link]               |
| Source Commit                | [SHA]                |
| Automated Check Results      | [Link]               |
| Test Results                 | [Link]               |
| Security Review              | [Link]               |
| Findings / Issues            | [Link]               |
| Approval Record              | [Link]               |
| Other Supporting Evidence    | [Link]               |

## 11.3 Review Closure

| Field                  | Details                                   |
| ---------------------- | ----------------------------------------- |
| Review Closed By       | [Name / Role]                             |
| Closure Date           | [Date]                                    |
| Final Review Status    | [Approved / Rejected / Withdrawn / Other] |
| Outstanding Actions    | [References / None]                       |
| Related Release Record | [Reference / Not Applicable]              |

---

# 12. Document History

| Version | Date   | Author   | Change Description            |
| ------- | ------ | -------- | ----------------------------- |
| 1.0     | [Date] | [Author] | Initial code review template. |

---

# Related Documents

| Document                                      | Purpose                                                               |
| --------------------------------------------- | --------------------------------------------------------------------- |
| `05-quality-assurance/code-review.md`         | Governs code review principles, workflow, independence, and approval. |
| `05-quality-assurance/testing-policy.md`      | Defines testing requirements and verification principles.             |
| `05-quality-assurance/quality-gates.md`       | Defines mandatory engineering lifecycle exit criteria.                |
| `05-quality-assurance/test-automation.md`     | Defines automated testing practices.                                  |
| `04-security/secure-coding.md`                | Defines secure implementation requirements.                           |
| `04-security/application-security.md`         | Defines application security controls.                                |
| `04-security/security-review-checklist.md`    | Provides supporting security review prompts.                          |
| `03-architecture/architecture-principles.md`  | Establishes architecture principles.                                  |
| `03-architecture/api-standards.md`            | Defines API design and security requirements.                         |
| `03-architecture/database-standards.md`       | Defines database engineering requirements.                            |
| `06-devops/cicd-standards.md`                 | Defines CI/CD pipeline and automated verification requirements.       |
| `06-devops/git-workflow.md`                   | Defines source-control and collaboration practices.                   |
| `01-governance/roles-and-responsibilities.md` | Defines review and approval responsibilities.                         |
| `01-governance/exception-management.md`       | Governs formal exceptions and risk acceptance.                        |
| `10-templates/security-assessment.md`         | Records broader security assessment findings and risk treatment.      |
| `10-templates/threat-model.md`                | Records threats, attack paths, and security mitigations.              |

---

**End of Template**

**Template Status:** Draft for Approval

This template becomes an approved reusable engineering artifact only after formal review and approval through the applicable document governance process.
