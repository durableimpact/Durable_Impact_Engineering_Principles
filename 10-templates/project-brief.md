# Project Brief

> **Document Type:** Reusable Project Template  
> **Template ID:** DI-TPL-PROJ-001  
> **Version:** 1.0  
> **Status:** Draft for Approval  
> **Document Owner:** Chief Technology Officer (CTO)  
> **Related Standards:** Project Discovery, Requirements Engineering, Project Classification, Architecture Approval, Software Development Lifecycle

---

## Instructions for Use

This template establishes the initial project brief for a proposed software project, system enhancement, modernization initiative, or substantial technical change.

It provides a structured way to determine:

- What problem or opportunity the project addresses.
- Why the work is necessary.
- Who the intended users and stakeholders are.
- What the proposed solution should achieve.
- What is included and excluded from the initial scope.
- Whether the project is technically and operationally feasible.
- What major dependencies, risks, and constraints exist.
- What level of engineering governance is required.
- Whether the project should proceed to detailed requirements and architecture work.

### Completion guidance

1. Complete the sections relevant to the proposed initiative.
2. Use **TBD** where information is not yet available.
3. Distinguish confirmed facts from assumptions and proposals.
4. Avoid prematurely committing to technical solutions before feasibility and architecture assessment.
5. Identify unresolved questions and assign owners where possible.
6. Apply the project's classification according to the Project Classification standard.
7. Obtain the required discovery and initiation decisions before proceeding.

For small, low-risk initiatives, the Technical Lead may use a proportionate version of this template, provided that essential business justification, scope, ownership, risks, and authorization remain documented.

**Do not interpret completion of this template as approval to begin unrestricted development or deploy to production.** Subsequent lifecycle gates and approvals remain applicable.

---

# 1. Project Identification

| Field                          | Details                                                                                           |
| ------------------------------ | ------------------------------------------------------------------------------------------------- |
| Project Name                   | [Enter project name]                                                                              |
| Project ID                     | [Unique project identifier]                                                                       |
| Project Type                   | [New Application / Existing System Enhancement / Modernization / Integration / Migration / Other] |
| Project Sponsor                | [Name / Role]                                                                                     |
| Business Owner                 | [Name / Role]                                                                                     |
| Project Manager / Coordinator  | [Name / Role / If applicable]                                                                     |
| Technical Lead                 | [Name / Role]                                                                                     |
| Proposed Start Date            | [Date / TBD]                                                                                      |
| Target Completion Date         | [Date / TBD]                                                                                      |
| Current Status                 | [Proposed / Under Discovery / Further Investigation / Approved to Proceed / Deferred / Rejected]  |
| Confidentiality Classification | [Internal / Confidential / Restricted, according to applicable classification policy]             |
| Project Classification         | [Tier 1 / Tier 2 / Tier 3 / Pending Assessment]                                                   |
| Related System                 | [Existing system name / Not applicable]                                                           |
| Related Documents              | [Links to relevant documents, proposals, or records]                                              |

## 1.1 Project Summary

Provide a concise description of the proposed initiative.

**Summary:**

[Describe the proposed project in approximately one to three paragraphs.]

## 1.2 Project Context

Explain the circumstances that led to the proposal.

Consider:

- Business strategy or operational objectives.
- Existing system limitations.
- Customer or user needs.
- Identified inefficiencies or recurring problems.
- Regulatory or contractual requirements.
- Security, reliability, or infrastructure concerns.
- Opportunities for new products or services.

**Context:**

[Describe the relevant background.]

---

# 2. Business Problem or Opportunity

## 2.1 Problem Statement

Describe the specific problem the project intends to solve.

A good problem statement should explain:

- What is currently happening?
- Who is affected?
- Why is the current situation inadequate?
- What are the consequences of not addressing it?

**Problem Statement:**

[Describe the problem clearly and objectively.]

## 2.2 Opportunity Statement

If the project is primarily an opportunity rather than a response to an existing problem, explain the intended value.

**Opportunity:**

[Describe the opportunity and why it is relevant.]

## 2.3 Evidence and Supporting Information

Identify evidence supporting the problem or opportunity.

| Evidence                              | Source   | Date / Period | Relevance |
| ------------------------------------- | -------- | ------------- | --------- |
| [Example: Customer complaints]        | [Source] | [Date]        | [Impact]  |
| [Example: Operational inefficiency]   | [Source] | [Date]        | [Impact]  |
| [Example: Existing system limitation] | [Source] | [Date]        | [Impact]  |

Where reliable quantitative evidence is available, include it. Avoid presenting assumptions or estimates as verified facts.

## 2.4 Consequences of Inaction

Describe what may happen if the project is not undertaken.

[Document expected business, operational, technical, security, legal, or customer consequences.]

---

# 3. Objectives and Expected Outcomes

## 3.1 Project Objectives

List the primary objectives.

| ID     | Objective   | Priority                | Intended Outcome   |
| ------ | ----------- | ----------------------- | ------------------ |
| OBJ-01 | [Objective] | [Must / Should / Could] | [Expected outcome] |
| OBJ-02 | [Objective] | [Must / Should / Could] | [Expected outcome] |
| OBJ-03 | [Objective] | [Must / Should / Could] | [Expected outcome] |

Objectives should describe outcomes rather than prematurely prescribing implementation details.

## 3.2 Success Criteria

Define how the organization will determine whether the project has achieved its intended objectives.

| Success Criterion | Measurement Method        | Target / Expected Result | Validation Owner |
| ----------------- | ------------------------- | ------------------------ | ---------------- |
| [Criterion]       | [How it will be measured] | [Target / TBD]           | [Owner]          |
| [Criterion]       | [How it will be measured] | [Target / TBD]           | [Owner]          |

Where a numerical target cannot yet be justified, record the measurement approach and identify when the target will be established.

## 3.3 Expected Benefits

Identify anticipated benefits.

- [ ] Improved operational efficiency.
- [ ] Improved customer or user experience.
- [ ] Increased revenue or business opportunities.
- [ ] Reduced operational cost.
- [ ] Improved data quality and integrity.
- [ ] Improved security or compliance.
- [ ] Improved reliability or availability.
- [ ] Reduced technical debt.
- [ ] Improved scalability or performance.
- [ ] Other: [Specify].

**Benefit Description:**

[Explain the expected benefits and their intended recipients.]

## 3.4 Benefit Realization

Where appropriate, identify who will assess whether expected benefits have been achieved and when that assessment should occur.

| Benefit   | Responsible Owner | Expected Assessment Point | Evidence   |
| --------- | ----------------- | ------------------------- | ---------- |
| [Benefit] | [Owner]           | [Date / Milestone]        | [Evidence] |

---

# 4. Stakeholders and Users

## 4.1 Stakeholder Identification

Identify individuals or groups with an interest in, influence over, or responsibility for the project.

| Stakeholder / Group | Role or Interest | Responsibilities / Expectations | Influence             |
| ------------------- | ---------------- | ------------------------------- | --------------------- |
| [Stakeholder]       | [Interest]       | [Responsibilities]              | [High / Medium / Low] |
| [Stakeholder]       | [Interest]       | [Responsibilities]              | [High / Medium / Low] |

## 4.2 Intended Users

Describe the expected users of the proposed system or capability.

| User Group   | Description   | Main Needs | Access / Interaction   |
| ------------ | ------------- | ---------- | ---------------------- |
| [User group] | [Description] | [Needs]    | [Expected interaction] |

Consider:

- Internal employees.
- Administrators and privileged operators.
- Customers and external users.
- Business partners.
- Third-party service providers.
- Automated systems and service accounts.

## 4.3 Stakeholder Responsibilities

Identify the initial ownership structure.

| Responsibility                     | Assigned Person / Role |
| ---------------------------------- | ---------------------- |
| Business sponsorship               | [Name / Role]          |
| Business requirements              | [Name / Role]          |
| Product or functional decisions    | [Name / Role]          |
| Technical ownership                | [Name / Role]          |
| Security oversight, where required | [Name / Role]          |
| Quality verification               | [Name / Role]          |
| Infrastructure and operations      | [Name / Role]          |
| Business acceptance                | [Name / Role]          |

Responsibilities may be combined where appropriate, subject to the Roles and Responsibilities standard and applicable independent review requirements.

---

# 5. Proposed Solution and Scope

## 5.1 Proposed Solution Overview

Describe the proposed solution at a conceptual level.

Focus on what the solution should do and how it is expected to address the identified problem.

Do not treat an initial proposal as an approved architecture.

**Proposed Solution:**

[Describe the proposed product, system, service, or technical change.]

## 5.2 Scope

### In Scope

List the capabilities, components, processes, or outcomes included in the proposed initiative.

| ID       | Scope Item | Description   | Priority                |
| -------- | ---------- | ------------- | ----------------------- |
| SCOPE-01 | [Item]     | [Description] | [Must / Should / Could] |
| SCOPE-02 | [Item]     | [Description] | [Must / Should / Could] |

### Out of Scope

Identify explicitly excluded capabilities or activities.

| ID     | Excluded Item | Reason / Clarification |
| ------ | ------------- | ---------------------- |
| OUT-01 | [Item]        | [Reason]               |
| OUT-02 | [Item]        | [Reason]               |

### Scope Boundaries

Clarify any relevant boundaries concerning:

- Organizational units.
- Geographic coverage.
- User populations.
- Products or services.
- Existing applications.
- Data ownership.
- Third-party systems.
- Infrastructure and hosting.
- Operational responsibilities.

**Scope Boundaries:**

[Describe relevant limitations and boundaries.]

## 5.3 Initial Functional Capabilities

List the major capabilities the proposed solution is expected to provide.

| Capability ID | Capability   | Description   | Priority                |
| ------------- | ------------ | ------------- | ----------------------- |
| CAP-01        | [Capability] | [Description] | [Must / Should / Could] |
| CAP-02        | [Capability] | [Description] | [Must / Should / Could] |

These are preliminary capabilities, not necessarily complete or approved functional requirements.

Detailed requirements shall be documented during Requirements Engineering.

## 5.4 High-Level User Workflows

Describe the principal user journeys or business processes the solution must support.

**Workflow 1: [Name]**

[Describe the user or business process at a high level.]

**Workflow 2: [Name]**

[Describe the user or business process at a high level.]

Additional workflows may be documented where necessary.

---

# 6. Data and Information Considerations

Identify the principal data requirements and potential data protection implications.

## 6.1 Data Categories

| Data Category | Description   | Source   | Expected Use |
| ------------- | ------------- | -------- | ------------ |
| [Category]    | [Description] | [Source] | [Purpose]    |

Consider:

- Personal data.
- Financial and transactional data.
- Authentication and identity information.
- Business and operational records.
- Customer and employee information.
- Confidential commercial information.
- Public information.
- System-generated logs and telemetry.

## 6.2 Data Ownership and Responsibility

| Data / Information Asset | Owner / Responsible Party | Source System | Notes   |
| ------------------------ | ------------------------- | ------------- | ------- |
| [Asset]                  | [Owner]                   | [Source]      | [Notes] |

## 6.3 Preliminary Data Protection Assessment

| Question                                               | Assessment                    |
| ------------------------------------------------------ | ----------------------------- |
| Will the system process personal data?                 | [Yes / No / Unknown]          |
| Will sensitive or restricted information be processed? | [Yes / No / Unknown]          |
| Will financial or payment data be processed?           | [Yes / No / Unknown]          |
| Will information be shared with third parties?         | [Yes / No / Unknown]          |
| Will data be transferred across borders?               | [Yes / No / Unknown]          |
| Are retention or deletion requirements known?          | [Yes / No / Unknown]          |
| Are data protection or privacy assessments required?   | [Yes / No / To Be Determined] |

**Additional Notes:**

[Describe known data protection concerns, assumptions, or unresolved questions.]

This preliminary assessment does not replace a formal privacy or data protection assessment where required.

---

# 7. Technical Feasibility and Constraints

## 7.1 Preliminary Technical Assessment

Identify relevant technical considerations without prematurely committing to an implementation.

| Area                               | Preliminary Assessment       | Notes / Unknowns |
| ---------------------------------- | ---------------------------- | ---------------- |
| Existing technology stack          | [Known / Proposed / Unknown] | [Details]        |
| Application architecture           | [Known / Proposed / Unknown] | [Details]        |
| Database requirements              | [Known / Proposed / Unknown] | [Details]        |
| API and integration requirements   | [Known / Proposed / Unknown] | [Details]        |
| Hosting and infrastructure         | [Known / Proposed / Unknown] | [Details]        |
| Authentication and access control  | [Known / Proposed / Unknown] | [Details]        |
| Security requirements              | [Known / Proposed / Unknown] | [Details]        |
| Performance and scalability        | [Known / Proposed / Unknown] | [Details]        |
| Monitoring and operational support | [Known / Proposed / Unknown] | [Details]        |
| Backup and recovery                | [Known / Proposed / Unknown] | [Details]        |

## 7.2 Existing Systems and Integration

Identify systems that may need to interact with the proposed solution.

| System / Service | Purpose   | Integration Type                | Owner / Provider |
| ---------------- | --------- | ------------------------------- | ---------------- |
| [System]         | [Purpose] | [API / Database / File / Other] | [Owner]          |

## 7.3 Technical Constraints

Identify known constraints, such as:

- Existing infrastructure.
- Technology or platform restrictions.
- Legacy system dependencies.
- Integration limitations.
- Data migration requirements.
- Availability of technical expertise.
- Licensing restrictions.
- Hosting or network constraints.
- Vendor or provider dependencies.

**Constraints:**

[Document known constraints and their implications.]

## 7.4 Technical Feasibility Assessment

Select the preliminary assessment:

- [ ] Feasible with currently available capabilities.
- [ ] Feasible with additional resources or technical work.
- [ ] Feasible subject to further investigation.
- [ ] Significant technical uncertainty exists.
- [ ] Currently not considered technically feasible.

**Assessment and Rationale:**

[Explain the conclusion and identify any required investigation.]

---

# 8. Security, Privacy, and Compliance Considerations

Identify the preliminary security and compliance requirements.

## 8.1 Security Considerations

| Area                             | Preliminary Assessment / Requirement     |
| -------------------------------- | ---------------------------------------- |
| Authentication                   | [Requirements / Unknown]                 |
| Authorization and access control | [Requirements / Unknown]                 |
| Privileged access                | [Requirements / Unknown]                 |
| Data confidentiality             | [Requirements / Unknown]                 |
| Data integrity                   | [Requirements / Unknown]                 |
| Application exposure             | [Public / Internal / Restricted / Other] |
| External integrations            | [Known / Unknown]                        |
| Security monitoring              | [Requirements / Unknown]                 |
| Vulnerability management         | [Requirements / Unknown]                 |
| Incident response                | [Requirements / Unknown]                 |

## 8.2 Privacy and Regulatory Considerations

Identify relevant:

- Data protection obligations.
- Sector-specific regulatory requirements.
- Contractual security requirements.
- Data residency or cross-border transfer constraints.
- Customer privacy commitments.
- Records retention requirements.
- Applicable intellectual property and licensing obligations.

**Relevant Requirements:**

[Document known requirements and unresolved legal or compliance questions.]

## 8.3 Preliminary Security and Privacy Review

- [ ] No material concerns identified at this stage.
- [ ] Security assessment required.
- [ ] Threat modeling may be required.
- [ ] Data protection assessment may be required.
- [ ] Third-party security assessment may be required.
- [ ] Additional legal or regulatory review required.
- [ ] Further investigation required.

This section is preliminary. Detailed assessments must follow the relevant security and data protection standards.

---

# 9. Preliminary Project Classification

Every project shall be assessed under the Project Classification standard.

## 9.1 Proposed Classification

- [ ] Tier 1 — Standard.
- [ ] Tier 2 — Sensitive.
- [ ] Tier 3 — Critical.
- [ ] Pending assessment.

**Proposed Classification:** [Tier]

**Assessment Owner:** [Name / Role]

**Approval Authority:** [According to Project Classification]

## 9.2 Classification Rationale

Document the principal factors determining the proposed tier.

Consider:

- Business and operational criticality.
- Data sensitivity.
- Security exposure.
- Financial or transactional impact.
- Service availability requirements.
- Privileged access and infrastructure control.
- Third-party and integration dependencies.
- Potential consequences of compromise or disruption.

**Rationale:**

[Explain the classification and relevant evidence.]

## 9.3 Classification Review

- [ ] Classification has been reviewed.
- [ ] Additional information is required.
- [ ] CTO review is required.
- [ ] Classification will be reassessed after discovery.

The highest applicable risk dimension determines the classification. Risk factors must not be averaged to obtain a lower tier.

---

# 10. Preliminary Risks, Assumptions, Issues, and Dependencies

## 10.1 Risks

Record significant risks already identified.

| Risk ID | Risk Description | Likelihood                      | Impact                          | Proposed Treatment | Owner   |
| ------- | ---------------- | ------------------------------- | ------------------------------- | ------------------ | ------- |
| RISK-01 | [Risk]           | [Low / Medium / High / Unknown] | [Low / Medium / High / Unknown] | [Treatment]        | [Owner] |
| RISK-02 | [Risk]           | [Low / Medium / High / Unknown] | [Low / Medium / High / Unknown] | [Treatment]        | [Owner] |

Risks should describe uncertain events or conditions and their potential consequences.

## 10.2 Assumptions

Record assumptions that currently support the proposal.

| Assumption ID | Assumption   | Validation Method | Owner   | Status                           |
| ------------- | ------------ | ----------------- | ------- | -------------------------------- |
| ASM-01        | [Assumption] | [How to validate] | [Owner] | [Open / Validated / Invalidated] |

Assumptions must not be presented as established facts.

## 10.3 Issues

Record known problems that already exist.

| Issue ID | Description | Impact   | Proposed Action | Owner   |
| -------- | ----------- | -------- | --------------- | ------- |
| ISS-01   | [Issue]     | [Impact] | [Action]        | [Owner] |

## 10.4 Dependencies

Identify resources, services, decisions, or external conditions required for project success.

| Dependency ID | Dependency   | Type                                         | Responsible Party | Status   |
| ------------- | ------------ | -------------------------------------------- | ----------------- | -------- |
| DEP-01        | [Dependency] | [Internal / External / Technical / Business] | [Owner]           | [Status] |

## 10.5 Unresolved Questions

| Question ID | Question   | Why It Matters | Owner   | Required By        |
| ----------- | ---------- | -------------- | ------- | ------------------ |
| Q-01        | [Question] | [Impact]       | [Owner] | [Date / Milestone] |

---

# 11. Resources, Budget, and Delivery Considerations

## 11.1 Preliminary Resource Requirements

Identify the resources likely to be required.

| Resource           | Description                  | Availability                     | Notes   |
| ------------------ | ---------------------------- | -------------------------------- | ------- |
| Engineering        | [Skills / Personnel]         | [Available / Required / Unknown] | [Notes] |
| Product / Business | [Stakeholder involvement]    | [Available / Required / Unknown] | [Notes] |
| Security           | [Review / Assessment]        | [Available / Required / Unknown] | [Notes] |
| Infrastructure     | [Hosting / Tools / Services] | [Available / Required / Unknown] | [Notes] |
| External Expertise | [Consultants / Providers]    | [Available / Required / Unknown] | [Notes] |

## 11.2 Preliminary Cost Considerations

| Cost Category              | Estimate         | Basis / Assumption |
| -------------------------- | ---------------- | ------------------ |
| Development                | [Estimate / TBD] | [Basis]            |
| Infrastructure and hosting | [Estimate / TBD] | [Basis]            |
| Software licensing         | [Estimate / TBD] | [Basis]            |
| Third-party services       | [Estimate / TBD] | [Basis]            |
| Security and compliance    | [Estimate / TBD] | [Basis]            |
| Maintenance and operations | [Estimate / TBD] | [Basis]            |
| Other                      | [Estimate / TBD] | [Basis]            |

Estimates must identify their assumptions and limitations. Preliminary figures must not be interpreted as approved budgets.

## 11.3 Delivery Considerations

Identify known delivery constraints:

- Target business milestones.
- External commitments.
- Resource availability.
- Required integrations.
- Procurement or vendor lead times.
- Regulatory or contractual deadlines.
- Migration or transition constraints.

**Delivery Notes:**

[Describe relevant constraints and dependencies.]

---

# 12. Preliminary Delivery Approach

## 12.1 Proposed Delivery Model

- [ ] Agile / Iterative.
- [ ] Incremental.
- [ ] Kanban.
- [ ] Waterfall / Sequential.
- [ ] Hybrid.
- [ ] To be determined.

**Rationale:**

[Explain the proposed approach or why further assessment is necessary.]

The selected delivery method must support the required engineering controls and evidence. No methodology removes the need for architecture, security, quality, and release approvals.

## 12.2 Initial Milestones

| Milestone                | Expected Outcome | Target Date  | Owner   |
| ------------------------ | ---------------- | ------------ | ------- |
| Discovery completion     | [Outcome]        | [Date / TBD] | [Owner] |
| Requirements baseline    | [Outcome]        | [Date / TBD] | [Owner] |
| Architecture approval    | [Outcome]        | [Date / TBD] | [Owner] |
| Development completion   | [Outcome]        | [Date / TBD] | [Owner] |
| Verification completion  | [Outcome]        | [Date / TBD] | [Owner] |
| Release readiness        | [Outcome]        | [Date / TBD] | [Owner] |
| Production authorization | [Outcome]        | [Date / TBD] | [Owner] |
| Operational acceptance   | [Outcome]        | [Date / TBD] | [Owner] |

These milestones are preliminary planning references. Actual lifecycle gates and release authorization shall follow the applicable governance requirements.

---

# 13. Discovery Assessment

This section summarizes the outcome of the initial discovery activity.

## 13.1 Feasibility Summary

| Assessment Area                   | Result                                                          | Notes   |
| --------------------------------- | --------------------------------------------------------------- | ------- |
| Business justification            | [Positive / Conditional / Unclear]                              | [Notes] |
| Technical feasibility             | [Positive / Conditional / Unclear]                              | [Notes] |
| Operational feasibility           | [Positive / Conditional / Unclear]                              | [Notes] |
| Resource feasibility              | [Positive / Conditional / Unclear]                              | [Notes] |
| Security and privacy feasibility  | [Positive / Conditional / Unclear]                              | [Notes] |
| Legal and contractual feasibility | [Positive / Conditional / Unclear]                              | [Notes] |
| Overall feasibility               | [Feasible / Conditional / Further Investigation / Not Feasible] | [Notes] |

## 13.2 Outstanding Investigation

Identify what must be resolved before proceeding.

| Item   | Required Investigation | Owner   | Expected Outcome |
| ------ | ---------------------- | ------- | ---------------- |
| [Item] | [Investigation]        | [Owner] | [Outcome]        |

## 13.3 Recommended Next Steps

- [ ] Proceed to detailed requirements engineering.
- [ ] Proceed to architecture assessment.
- [ ] Conduct additional technical investigation.
- [ ] Conduct security or privacy assessment.
- [ ] Conduct business or financial feasibility analysis.
- [ ] Obtain stakeholder or contractual clarification.
- [ ] Reassess project classification.
- [ ] Defer the initiative.
- [ ] Reject the proposal.

**Recommendation:**

[Document the recommended next step and its justification.]

---

# 14. Discovery Decision and Authorization

The discovery outcome must be recorded by the appropriate authority.

## 14.1 Decision

Select one outcome:

- [ ] **Proceed:** Discovery supports moving to the next approved lifecycle activity.
- [ ] **Proceed with Conditions:** Progression is permitted subject to documented conditions.
- [ ] **Further Investigation Required:** Material uncertainty remains and must be resolved before progression.
- [ ] **Deferred:** The initiative is postponed pending a future decision or change in circumstances.
- [ ] **Rejected:** The proposal will not proceed.

## 14.2 Conditions and Actions

| Condition / Action | Responsible Owner | Due Date | Completion Evidence |
| ------------------ | ----------------- | -------- | ------------------- |
| [Condition]        | [Owner]           | [Date]   | [Evidence]          |

## 14.3 Decision Record

| Field                   | Details               |
| ----------------------- | --------------------- |
| Decision Authority      | [Name / Role]         |
| Decision Date           | [Date]                |
| Decision                | [Selected Outcome]    |
| Approved Scope          | [Scope / Limitations] |
| Approved Classification | [Tier]                |
| Conditions              | [Conditions / None]   |
| Related Approval Record | [Reference / Link]    |

**Important:** Approval to proceed from discovery is not approval of the final architecture, unrestricted development, production release, or production deployment.

Subsequent approval gates remain applicable.

---

# 15. Document Review and Acknowledgment

The following individuals have reviewed the project brief within their respective responsibilities.

| Role                           | Reviewer | Review Outcome                  | Date   |
| ------------------------------ | -------- | ------------------------------- | ------ |
| Business Owner                 | [Name]   | [Accepted / Comments / Pending] | [Date] |
| Technical Lead                 | [Name]   | [Accepted / Comments / Pending] | [Date] |
| Project Sponsor                | [Name]   | [Accepted / Comments / Pending] | [Date] |
| Security Reviewer, if required | [Name]   | [Accepted / Comments / Pending] | [Date] |
| CTO / Authorized Authority     | [Name]   | [Decision / Pending]            | [Date] |

---

# 16. Change History

| Version | Date   | Author   | Description            |
| ------- | ------ | -------- | ---------------------- |
| 1.0     | [Date] | [Author] | Initial project brief. |

Changes to an approved project brief must be recorded when they materially affect the business justification, scope, objectives, classification, risk profile, delivery assumptions, or authorization decision.

---

# 17. Related Engineering Documents

Use the following documents as the project progresses:

| Document                                                     | Purpose                                                       |
| ------------------------------------------------------------ | ------------------------------------------------------------- |
| `01-governance/project-classification.md`                    | Determines the engineering risk tier and applicable controls. |
| `02-development-lifecycle/project-discovery.md`              | Defines the discovery process and progression decisions.      |
| `02-development-lifecycle/requirements-engineering.md`       | Establishes detailed and testable requirements.               |
| `02-development-lifecycle/architecture-approval.md`          | Governs architecture review and approval.                     |
| `02-development-lifecycle/software-development-lifecycle.md` | Defines the end-to-end software lifecycle.                    |
| `03-architecture/architecture-principles.md`                 | Provides architecture design principles.                      |
| `04-security/security-governance.md`                         | Establishes security governance.                              |
| `04-security/threat-modeling.md`                             | Supports systematic threat identification and assessment.     |
| `04-security/data-protection.md`                             | Governs data protection and privacy requirements.             |
| `10-templates/technical-requirements.md`                     | Provides a reusable technical requirements template.          |
| `10-templates/architecture-document.md`                      | Provides a reusable architecture documentation template.      |

---

**End of Template**

**Template Status:** Draft for Approval

This template becomes an approved reusable engineering artifact only after formal review and approval through the applicable document governance process.
