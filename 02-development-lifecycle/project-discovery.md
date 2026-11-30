# Project Discovery and Feasibility Assessment

**Document ID:** DI-SDLC-DISC-001  
**Owner:** Chief Technology Officer (CTO)  
**Approving Authority:** CTO  
**Version:** 1.0  
**Status:** Draft for Approval  
**Classification:** Internal – Engineering Governance  
**Effective Date:** Upon formal approval  
**Review Cycle:** Annually  
**Parent Document:** DI-SDLC-001 – Software Development Lifecycle  
**Related Documents:** Project Classification, Requirements Engineering, Roles and Responsibilities, Engineering Governance

---

## 1. Purpose

This document establishes the process for evaluating and preparing software projects before formal development begins.

Project discovery ensures that proposed initiatives have a sufficiently clear business purpose, realistic scope, feasible technical approach and understood risks before significant development resources are committed.

It is intended to reduce avoidable rework, unsuitable technical decisions, uncontrolled scope expansion and investment in solutions that do not adequately address the intended problem.

## 2. Scope and Applicability

This procedure applies to:

- New software products and applications.
- Major enhancements or transformations of existing systems.
- Significant integrations and automation initiatives.
- Acquisition or adoption of third-party software.
- Projects involving external development partners.

Minor maintenance tasks, routine bug fixes and low-risk changes may use a simplified discovery process, provided their impact is understood and the applicable change controls are followed.

## 3. Discovery Principles

Project discovery must be guided by the following principles:

- **Problem before solution:** Understand the underlying need before selecting technologies or designing features.
- **Evidence over assumptions:** Validate important assumptions using available data, stakeholder input or technical investigation.
- **Proportionality:** Match discovery effort to project size, complexity, uncertainty and risk.
- **Technical feasibility:** Evaluate whether the proposed solution can reasonably be delivered and maintained.
- **Early risk identification:** Identify significant security, operational, financial, legal and dependency risks before development.
- **Clear accountability:** Assign business and technical ownership from the beginning.
- **Controlled commitment:** Do not treat an initial proposal as authorization to begin full development.

## 4. Discovery Responsibilities

| Role                                     | Responsibility                                                                                        |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Product Owner / Project Owner            | Defines the business problem, intended outcomes, users and priorities.                                |
| Technical Lead / Project Technical Owner | Evaluates technical feasibility, dependencies, architecture considerations and delivery complexity.   |
| CTO                                      | Oversees technical governance, evaluates significant risks and authorizes progression where required. |
| Security Reviewer                        | Provides security and data protection input when the project warrants it.                             |
| Other stakeholders                       | Contribute relevant business, operational, legal, financial or user requirements.                     |

Roles may be combined in a lean team. However, technical approval must remain within the authority established by the governance framework.

## 5. Discovery Activities

### 5.1 Problem and Business Context

The project owner must establish:

- What problem or opportunity the project addresses.
- Why the problem matters.
- Who experiences or is affected by it.
- How it is currently handled, if applicable.
- What happens if no solution is implemented.
- What business or user outcomes are expected.

The project must have a clear justification beyond the availability or attractiveness of a particular technology.

### 5.2 Stakeholder and User Identification

Identify the principal stakeholders and intended users.

Discovery should establish, where relevant:

- Primary user groups and their needs.
- Business owners and decision-makers.
- Internal teams affected by the solution.
- External organizations or integration partners.
- Users requiring special access or permissions.
- Operational teams responsible for supporting the system.

Where direct user research is practical, relevant feedback should inform the proposed solution.

### 5.3 Proposed Solution and Scope

Define the proposed solution at a level sufficient to assess its feasibility.

This should identify:

- The intended product or system.
- Its principal capabilities.
- Initial project boundaries.
- Key workflows and interactions.
- Expected integrations.
- Important exclusions and constraints.
- Potential future capabilities that are not part of the initial delivery.

A minimum viable product (MVP) or initial delivery scope should be considered where it can reduce delivery risk and validate the solution earlier.

### 5.4 Technical Feasibility

The Technical Owner must evaluate the proposed solution against the company's technical capabilities and constraints.

Considerations include:

- Existing systems and reusable components.
- Suitable architecture and technology choices.
- Development and operational complexity.
- Infrastructure and hosting requirements.
- Data storage and integration requirements.
- Performance, availability and scalability expectations.
- Security and privacy implications.
- Required technical skills and resource availability.
- Long-term maintenance and support requirements.

Where significant uncertainty exists, a proof of concept, prototype or targeted technical investigation may be recommended before committing to full implementation.

### 5.5 Dependencies and Constraints

Identify dependencies that could affect delivery or ongoing operation, including:

- Third-party APIs and services.
- External vendors and development partners.
- Existing internal applications.
- Infrastructure and hosting providers.
- Data sources and migration requirements.
- Licensing and intellectual property considerations.
- Budget, timeline and staffing constraints.
- Legal, regulatory and contractual obligations.

Critical dependencies should have an identified owner and a reasonable mitigation approach.

### 5.6 Preliminary Risk Assessment

Identify significant risks that could affect project feasibility, delivery or operation.

At minimum, consider:

| Risk Area             | Examples                                                                   |
| --------------------- | -------------------------------------------------------------------------- |
| Business              | Unclear value, insufficient demand, changing priorities.                   |
| Technical             | Unsuitable architecture, unsupported technologies, integration complexity. |
| Security              | Unauthorized access, exposed data, vulnerable dependencies.                |
| Operational           | Insufficient support capacity, unreliable infrastructure.                  |
| Financial             | Underestimated costs, recurring service expenses.                          |
| Legal and contractual | Data protection obligations, licensing, vendor commitments.                |
| Delivery              | Inadequate resources, unrealistic timelines, external dependencies.        |

Risks should be documented with their potential impact and proposed treatment.

A detailed security assessment or threat model may be required for higher-risk projects.

### 5.7 Preliminary Project Classification

The project must receive an initial classification under `01-governance/project-classification.md`.

The classification must consider the foreseeable consequences of compromise, disruption, data exposure and operational failure.

Classification may be revised as more information becomes available during discovery or subsequent development.

## 6. Discovery Deliverable

The outcome of discovery must be recorded in a **Project Discovery Brief**.

The brief should contain:

| Section                | Required Information                                             |
| ---------------------- | ---------------------------------------------------------------- |
| Project identity       | Name, description, sponsor and proposed owners.                  |
| Problem statement      | Problem or opportunity being addressed.                          |
| Business justification | Expected value and intended outcomes.                            |
| Stakeholders and users | Principal user groups and affected parties.                      |
| Proposed solution      | High-level capabilities and approach.                            |
| Initial scope          | Included capabilities, exclusions and boundaries.                |
| Feasibility            | Preliminary technical and operational assessment.                |
| Dependencies           | Important systems, services, vendors and constraints.            |
| Risks                  | Identified risks and proposed mitigations.                       |
| Classification         | Preliminary project classification and rationale.                |
| Resources              | Estimated skills, infrastructure, budget and effort.             |
| Recommendation         | Proceed, proceed with conditions, investigate further or reject. |

The level of detail may be adjusted according to project complexity and classification.

The Project Discovery Brief becomes the basis for subsequent requirements definition and project planning.

## 7. Discovery Outcomes and Decision

At the end of discovery, the project must receive one of the following outcomes:

| Outcome                        | Meaning                                                                                     |
| ------------------------------ | ------------------------------------------------------------------------------------------- |
| Proceed                        | Sufficiently understood and feasible to enter detailed requirements and planning.           |
| Proceed with Conditions        | May progress subject to identified actions, constraints or approvals.                       |
| Further Investigation Required | Important uncertainties must be resolved before a progression decision.                     |
| Deferred                       | The project may be reconsidered later due to priorities, resources or external constraints. |
| Rejected                       | The proposal is not justified, feasible or acceptable under current conditions.             |

The decision and its rationale must be recorded.

Approval to proceed from discovery is not automatic authorization to begin production development. Requirements, architecture and the applicable lifecycle approval gates must still be satisfied.

## 8. Discovery Approval

The Product Owner or Project Owner confirms the business justification and proposed scope.

The Technical Owner confirms that the preliminary technical assessment is sufficiently complete.

The CTO or formally delegated authority reviews and authorizes progression in accordance with the project's classification, risk and governance requirements.

Tier 3 projects require CTO oversight.

Where a project presents material legal, financial or strategic commitments beyond the CTO's authority, the relevant company management approval must also be obtained.

## 9. Existing Applications and Project Transformations

For an existing application undergoing substantial redevelopment, modernization, migration or integration, discovery must include an assessment of its current state.

The assessment should consider:

- Existing functionality and business dependencies.
- Architecture and technology stack.
- Data structures and migration constraints.
- Existing integrations.
- Security weaknesses and operational risks.
- Documentation and knowledge gaps.
- Technical debt and maintenance constraints.
- Potential impact on current users and services.

A transformation project must not assume that the existing system can safely be replaced without understanding its dependencies and data responsibilities.

## 10. Transition to Requirements Engineering

Once discovery is approved, the project proceeds to requirements definition.

The discovery brief, identified stakeholders, scope, constraints, assumptions, dependencies and risks must be made available to the requirements engineering process.

Any unresolved discovery conditions must be tracked and assigned to responsible owners.

Significant changes to the business problem, scope or feasibility assumptions must trigger reassessment where necessary.

## 11. Records and Traceability

Discovery records must be retained in the relevant project repository or approved company system.

At minimum, records must include:

- Project Discovery Brief.
- Discovery decision and approval.
- Important feasibility findings.
- Preliminary classification and rationale.
- Material risks and assumptions.
- Supporting investigations or proof-of-concept results, where applicable.

Access to commercially sensitive or security-sensitive discovery information must be appropriately restricted.

## 12. Compliance and Exceptions

Project discovery is mandatory for new projects and significant initiatives.

The CTO may authorize a simplified process for low-risk work where a full discovery exercise would be disproportionate.

Any deviation from mandatory discovery requirements must follow the Engineering Exception Management procedure.

## 13. Related Documents

- `01-governance/engineering-policy.md`
- `01-governance/engineering-governance.md`
- `01-governance/roles-and-responsibilities.md`
- `01-governance/project-classification.md`
- `01-governance/exception-management.md`
- `02-development-lifecycle/software-development-lifecycle.md`
- `02-development-lifecycle/requirements-engineering.md`
- `10-templates/project-brief.md`

## 14. Approval

This document becomes effective upon formal approval by the Chief Technology Officer.

| Approval       | Authority                | Status  |
| -------------- | ------------------------ | ------- |
| Final approval | Chief Technology Officer | Pending |

---

## Revision History

| Version | Date    | Description   | Author |
| ------- | ------- | ------------- | ------ |
| 1.0     | Pending | Initial draft | CTO    |
