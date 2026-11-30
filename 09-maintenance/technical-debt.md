# Technical Debt Management

| Field                   | Value                                                                                                                                                                                                                                                                             |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Document ID**         | DI-MNT-TD-001                                                                                                                                                                                                                                                                     |
| **Title**               | Technical Debt Management                                                                                                                                                                                                                                                         |
| **Document Owner**      | Chief Technology Officer (CTO)                                                                                                                                                                                                                                                    |
| **Approving Authority** | CTO                                                                                                                                                                                                                                                                               |
| **Version**             | 1.0                                                                                                                                                                                                                                                                               |
| **Status**              | Draft for Approval                                                                                                                                                                                                                                                                |
| **Classification**      | Internal                                                                                                                                                                                                                                                                          |
| **Effective Date**      | Upon formal approval                                                                                                                                                                                                                                                              |
| **Review Cycle**        | At least annually, and following material changes                                                                                                                                                                                                                                 |
| **Parent Policy**       | Engineering Policy                                                                                                                                                                                                                                                                |
| **Related Documents**   | Engineering Governance, Engineering Principles, Project Classification, Architecture Principles, Application Structure, Database Standards, Secure Coding, Vulnerability Management, Testing Policy, Code Review, Maintenance Policy, Dependency Management, Documentation Policy |

---

## 1. Purpose

This document establishes how Durable Impact identifies, records, assesses, prioritizes, accepts, monitors, and reduces technical debt across its software systems.

Technical debt arises when an implementation or engineering decision provides a short-term benefit while introducing additional future costs, constraints, risks, or maintenance effort.

Some technical compromises are deliberate and justified by delivery constraints. Others accumulate unintentionally through changing requirements, outdated technologies, insufficient testing, architectural limitations, or deferred maintenance.

Unmanaged technical debt can increase:

- Software maintenance costs.
- Defect frequency and regression risk.
- Security exposure.
- Development and delivery time.
- Infrastructure and operational complexity.
- Dependency and compatibility risks.
- Difficulty onboarding and retaining technical knowledge.
- The likelihood and cost of future system changes.

Durable Impact shall manage technical debt as an engineering and business concern, not merely as a code-quality issue.

The objectives are to:

- Establish a consistent understanding of technical debt.
- Make significant technical compromises visible and traceable.
- Assess their consequences and lifecycle costs.
- Prioritize remediation according to risk and business value.
- Prevent avoidable accumulation of new technical debt.
- Integrate debt management into normal development and maintenance work.
- Preserve the long-term maintainability, security, and reliability of systems.
- Establish reusable tools and practices for technical debt assessment and management.

## 2. Scope

This document applies to all software systems and technical assets developed, maintained, acquired, or operated under Durable Impact's responsibility.

It includes technical debt arising from:

- Software architecture and system design.
- Application code and implementation patterns.
- Database design and data management.
- APIs and system integrations.
- Automated testing and quality assurance.
- Security controls and secure engineering practices.
- Infrastructure, deployment, and configuration.
- Dependencies, frameworks, platforms, and runtime environments.
- Documentation and operational knowledge.
- Engineering processes and development tooling.

It applies to:

- New development projects.
- Existing and legacy applications.
- Internal platforms and customer-facing products.
- APIs, services, databases, and integrations.
- Cloud infrastructure and deployment systems.
- Third-party software where Durable Impact has relevant maintenance responsibilities or contractual control.
- Software delivered by contractors and external development partners.

The requirements shall be applied proportionately to system classification, business criticality, security exposure, and the consequences of unresolved debt.

## 3. Definition and Principles

### 3.1 Definition of technical debt

Technical debt is the additional future cost, risk, or constraint created by a technical decision or implementation condition that makes future development, maintenance, operation, or assurance more difficult than a reasonable alternative.

Technical debt may be deliberate or inadvertent.

**Deliberate technical debt** occurs when a team knowingly selects a less sustainable technical approach to obtain a justified short-term benefit, with an understanding of the resulting consequences.

Examples include:

- Deferring a non-critical refactoring to meet a validated delivery commitment.
- Using a temporary integration approach while a permanent provider interface is being developed.
- Accepting a known architectural limitation for an initial release with an approved improvement plan.

**Inadvertent technical debt** develops without an explicit decision to accept the resulting compromise.

Examples include:

- Accumulated complexity caused by repeated changes.
- Outdated dependencies that are no longer actively maintained.
- Missing automated tests around critical functionality.
- Poorly understood legacy components.
- Inconsistent data models introduced over time.
- Architectural constraints discovered only after the system has grown.

Both types must be assessed according to their actual consequences.

### 3.2 Technical debt is not automatically a defect

Not every imperfect implementation constitutes technical debt.

An implementation may be simple, unconventional, or different from a preferred engineering pattern without creating material future cost or risk.

A technical debt item should identify a concrete condition and explain its consequences.

Similarly, not every defect, vulnerability, maintenance request, or missing feature is technical debt. These may be separate work categories, although some can reveal or contribute to technical debt.

### 3.3 Technical debt principles

Durable Impact shall apply the following principles:

1. **Visibility:** Significant technical debt must not remain hidden in undocumented engineering compromises.
2. **Context:** Debt must be assessed in relation to the system's purpose, architecture, lifecycle, and business importance.
3. **Risk-based prioritization:** High-impact security, reliability, data integrity, and operational risks take precedence over cosmetic improvements.
4. **Business alignment:** Remediation should produce a defensible improvement in business value, delivery capability, or risk reduction.
5. **Proportionality:** The effort required to manage debt must be reasonable relative to its consequences.
6. **Prevention:** Engineering practices should reduce avoidable debt accumulation.
7. **Continuous improvement:** Debt should be addressed incrementally rather than postponed until a major rewrite becomes unavoidable.
8. **Accountability:** Significant accepted debt must have an owner and an explicit decision.
9. **Evidence:** Assessment and remediation decisions must be traceable.
10. **No automatic rewrite mandate:** Existing systems shall not be rewritten merely because they contain technical debt.

## 4. Categories of Technical Debt

Technical debt shall be categorized according to its primary source. An item may belong to multiple categories where appropriate.

| Category                             | Description                                                                                          | Examples                                                                                                                                             |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Architectural Debt**               | Limitations in system structure, boundaries, design, or architectural decisions.                     | Excessive coupling, inappropriate component boundaries, unsuitable architectural patterns, or inability to scale a critical subsystem independently. |
| **Code Debt**                        | Implementation choices that increase complexity or make software difficult to understand and modify. | Duplicated logic, fragile conditionals, excessive complexity, poor separation of concerns, or obsolete implementation patterns.                      |
| **Testing Debt**                     | Insufficient automated or documented verification that increases the cost and risk of change.        | Missing regression tests, unreliable test suites, inadequate integration testing, or unverified critical business rules.                             |
| **Data Debt**                        | Limitations in data structures, data quality, integrity, migration, or lifecycle management.         | Inconsistent schemas, duplicated records, weak integrity constraints, undocumented data transformations, or unsafe migration practices.              |
| **Security Debt**                    | Technical weaknesses or deferred security improvements that increase exposure.                       | Inadequate authorization boundaries, obsolete cryptographic practices, insecure configurations, or missing security controls.                        |
| **Infrastructure and DevOps Debt**   | Limitations in infrastructure, deployment, configuration, or operational automation.                 | Manual deployment dependencies, configuration drift, fragile scripts, missing infrastructure automation, or insufficient recovery automation.        |
| **Dependency and Platform Debt**     | Risks arising from outdated, unsupported, or unsuitable external components and platforms.           | End-of-support frameworks, obsolete runtime versions, abandoned packages, or vendor lock-in that materially limits future options.                   |
| **Documentation and Knowledge Debt** | Missing or inaccurate technical information that makes systems difficult to operate or maintain.     | Undocumented integrations, missing runbooks, unknown architectural decisions, or undocumented recovery procedures.                                   |
| **Process and Tooling Debt**         | Engineering process or tooling limitations that create recurring inefficiency or control weaknesses. | Repetitive manual quality checks, inconsistent development environments, or missing automation for routine engineering activities.                   |

The category identifies the source of the debt; it does not determine its priority or severity.

## 5. Relationship with Other Engineering Work

Technical debt management must remain distinct from related engineering activities.

| Work category                  | Primary purpose                                                                  | Relationship to technical debt                                                                                              |
| ------------------------------ | -------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Defect Management**          | Correct incorrect or unintended system behavior.                                 | A recurring defect may reveal underlying debt, but the defect and its root cause should remain distinguishable.             |
| **Vulnerability Management**   | Identify, assess, prioritize, and remediate security vulnerabilities.            | Security debt may contribute to vulnerabilities. Confirmed vulnerabilities must follow the Vulnerability Management Policy. |
| **Maintenance**                | Preserve and improve operational software.                                       | Maintenance may include debt remediation, particularly preventive and perfective work.                                      |
| **New Development**            | Deliver new or materially changed capabilities.                                  | New development may introduce debt if compromises create future costs or constraints.                                       |
| **Operational Improvement**    | Improve service reliability, efficiency, and supportability.                     | Operational weaknesses may reveal infrastructure or observability debt.                                                     |
| **Technical Debt Remediation** | Reduce the future cost or risk associated with an existing technical compromise. | This document governs its assessment and management.                                                                        |

A single issue may generate multiple linked work items. For example, a security incident may require immediate vulnerability remediation, corrective maintenance, and a separate architectural debt item to address the systemic cause.

The relevant processes must not be replaced by a generic technical debt record.

## 6. Identification and Discovery

Technical debt may be identified throughout the software lifecycle.

Sources include:

- Architecture reviews and Architecture Decision Records.
- Code reviews.
- Testing and quality assurance findings.
- Security assessments and threat modeling.
- Vulnerability and dependency scans.
- Production incidents and post-incident reviews.
- Monitoring and performance analysis.
- Database and infrastructure reviews.
- Maintenance activities.
- Developer and technical lead observations.
- Customer feedback and recurring operational difficulties.
- Third-party support and end-of-life notifications.
- Technical audits and system assessments.

### 6.1 Identification criteria

A candidate item should be recorded as technical debt when there is a reasonably identifiable technical condition that creates one or more of the following:

- Increased cost or effort for future changes.
- Greater likelihood or impact of defects.
- Increased security or privacy exposure.
- Reduced system reliability or resilience.
- Reduced performance or scalability.
- Increased operational or maintenance complexity.
- Increased dependency or vendor risk.
- Reduced ability to test or verify system behavior.
- Significant knowledge or documentation gaps.
- Constraints that materially limit future product development.

The person identifying the item should describe the condition and its consequences rather than simply stating that the implementation is poor or outdated.

### 6.2 Existing and legacy systems

When Durable Impact assumes responsibility for an existing system, the Technical Lead should assess its material technical debt.

The assessment should consider:

- Existing architecture and implementation constraints.
- Known defects and recurring operational issues.
- Dependencies and vendor support status.
- Security and privacy weaknesses.
- Test coverage and verification limitations.
- Infrastructure and deployment maturity.
- Documentation and knowledge availability.
- Known maintenance and scalability constraints.

The assessment should establish a reasonable baseline, not require an immediate comprehensive rewrite or remediation of every historical compromise.

## 7. Technical Debt Register

Significant technical debt shall be recorded in a controlled technical debt register or an equivalent issue-tracking system.

The register provides a consolidated view of known debt, ownership, risk, decisions, and remediation progress.

### 7.1 Minimum record fields

Each substantive item should include:

| Field                           | Description                                                             |
| ------------------------------- | ----------------------------------------------------------------------- |
| **Debt ID**                     | Unique identifier.                                                      |
| **System / Project**            | Affected application, service, component, or project.                   |
| **Title**                       | Concise description of the debt.                                        |
| **Category**                    | Primary technical debt category.                                        |
| **Description**                 | Technical condition and relevant context.                               |
| **Origin**                      | How the debt was identified or introduced, if known.                    |
| **Consequences**                | Expected or observed impact if left unresolved.                         |
| **Affected Components**         | Relevant modules, integrations, infrastructure, or data assets.         |
| **Risk Assessment**             | Likelihood, impact, exposure, and relevant business consequences.       |
| **Priority**                    | Agreed remediation priority.                                            |
| **Owner**                       | Person accountable for tracking the item.                               |
| **Estimated Effort**            | Reasonable remediation estimate or effort range, where possible.        |
| **Dependencies**                | Related projects, changes, or prerequisite actions.                     |
| **Treatment Decision**          | Remediate, mitigate, monitor, accept, defer, or retire.                 |
| **Target Review / Remediation** | Relevant planning date or review trigger.                               |
| **Status**                      | Current lifecycle status.                                               |
| **Related Records**             | Linked defects, incidents, vulnerabilities, ADRs, and maintenance work. |
| **Evidence**                    | Assessment findings, test results, or other supporting records.         |

Not every field must be populated immediately. Unknown information should be identified as such rather than replaced with unsupported estimates.

### 7.2 Register ownership

The Technical Lead or designated System Owner is responsible for maintaining the relevant system's debt records.

The CTO oversees the organization-wide approach and reviews material debt affecting business-critical or high-risk systems.

The register may be implemented through an issue tracker, project management system, or controlled repository. A separate software platform is not mandatory.

### 7.3 Avoiding duplicate records

Where an existing vulnerability, defect, incident, or maintenance record already contains the authoritative details of an issue, the technical debt register should reference that record rather than duplicate it unnecessarily.

Linked records must make the relationship and ownership clear.

## 8. Assessment and Prioritization

Technical debt must be assessed according to the consequences of leaving it unresolved and the expected value of addressing it.

A technically sophisticated solution is not automatically the best remediation if the cost, complexity, or risk exceeds the expected benefit.

### 8.1 Assessment dimensions

The responsible Technical Lead should consider:

**A. Business impact**

- Does the debt constrain an important business capability?
- Does it increase delivery cost or delay critical work?
- Does it affect customers or operational continuity?
- Does it prevent required product improvements?

**B. Security and privacy impact**

- Does it increase the attack surface?
- Does it weaken authentication, authorization, or data protection?
- Does it create exposure to known vulnerabilities?
- Does it affect sensitive information or regulatory obligations?

**C. Reliability and operational impact**

- Does it increase the probability of service disruption?
- Does it complicate recovery or incident response?
- Does it create recurring failures?
- Does it make system behavior difficult to observe or diagnose?

**D. Engineering impact**

- Does it increase the time required to implement changes?
- Does it make testing or code review difficult?
- Does it create fragile dependencies?
- Does it increase the probability of regressions?

**E. Lifecycle and support impact**

- Is the affected technology approaching or beyond end of support?
- Is the component difficult to replace or migrate?
- Is the required expertise becoming unavailable?
- Does the debt increase licensing, infrastructure, or maintenance costs?

**F. Remediation feasibility**

- Is there a safe and practical remediation path?
- What dependencies must be addressed first?
- Can the change be delivered incrementally?
- Does remediation introduce migration or service continuity risks?

### 8.2 Priority levels

Durable Impact shall use the following priority model for technical debt planning.

| Priority          | Meaning                                                                                                                                  | Typical treatment                                                                                                               |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **P1 — Critical** | Debt creates unacceptable or imminent risk to security, data integrity, essential operations, or major business continuity.              | Immediate escalation and risk treatment. Work must not wait for ordinary backlog prioritization where unacceptable risk exists. |
| **P2 — High**     | Debt creates significant security, reliability, operational, or delivery constraints.                                                    | Prioritize for planned remediation or approved risk reduction.                                                                  |
| **P3 — Medium**   | Debt causes recurring friction, increased maintenance effort, or meaningful limitations but does not currently create unacceptable risk. | Schedule according to roadmap, maintenance capacity, and dependencies.                                                          |
| **P4 — Low**      | Debt has limited current consequences and low foreseeable impact.                                                                        | Monitor or address opportunistically when the relevant component is changed.                                                    |

Priority is not a substitute for security severity, incident severity, or project classification.

Where a technical debt item represents an active vulnerability or unacceptable security exposure, the applicable security process and escalation requirements take precedence.

### 8.3 Remediation effort and expected value

Where useful, the Technical Lead should compare:

- Estimated remediation effort.
- Expected reduction in risk.
- Expected reduction in future maintenance cost.
- Impact on delivery speed and product evolution.
- Operational and support benefits.
- Dependencies and implementation risk.
- Cost of leaving the debt unresolved.

This assessment may be qualitative or quantitative depending on the available evidence.

A formal financial return-on-investment calculation is not required for every debt item.

### 8.4 No automatic debt elimination target

Durable Impact does not require a zero-debt codebase.

A system may retain technical debt where the compromise is understood, its consequences are acceptable, and the cost of remediation is not justified by the expected benefit.

The objective is to maintain an acceptable and understood level of technical risk—not to maximize the number of debt items closed.

## 9. Treatment and Decision Management

Each substantive technical debt item shall have an explicit treatment decision.

The available treatment options are:

### 9.1 Remediate

Correct or remove the underlying technical condition.

Examples:

- Refactor a fragile module.
- Replace an unsupported dependency.
- Introduce automated regression tests.
- Correct an unsuitable data model.
- Improve an architectural boundary.

### 9.2 Mitigate

Reduce the consequences or likelihood of the debt without fully eliminating it.

Examples:

- Isolate a legacy component.
- Restrict access to an unsupported service.
- Add monitoring around a fragile integration.
- Introduce compensating security controls.
- Establish a controlled manual recovery procedure.

Mitigation does not automatically eliminate the debt.

### 9.3 Monitor

Retain the item under observation where current risk is limited and additional evidence is needed.

Monitoring must include a relevant trigger for reassessment, such as:

- Increased usage or business criticality.
- A new vulnerability or security advisory.
- A platform or dependency support change.
- A material architecture change.
- A recurring incident or defect.
- A change in regulatory or contractual requirements.

### 9.4 Accept

A responsible authority may accept the debt where its consequences are understood and judged acceptable.

Acceptance must not be used to bypass applicable law, contractual obligations, mandatory security controls, or unacceptable risk.

Material risk acceptance must follow the Exception Management Policy where the item represents a deviation from a mandatory requirement.

### 9.5 Defer

A debt item may be deferred when remediation is justified but cannot reasonably be completed immediately.

Deferral must identify:

- Why remediation is postponed.
- The current and foreseeable consequences.
- The responsible owner.
- Interim controls, where necessary.
- The condition or planning point that triggers reassessment.

High-risk debt must not be deferred merely because it is inconvenient or outside the current development roadmap.

### 9.6 Retire

A debt item may be retired when the affected component, system, or functionality is decommissioned or replaced and the underlying condition no longer exists.

Retirement must be supported by appropriate evidence.

## 10. Approval and Risk Acceptance

Technical debt decisions must be made at an authority level appropriate to their risk and the affected system.

| Classification / Impact | Decision authority                                                                                                                                                                                               |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tier 1 — Standard**   | Technical Lead or formally delegated authority may prioritize and approve ordinary remediation or low-risk treatment decisions within delegated limits.                                                          |
| **Tier 2 — Sensitive**  | Technical Lead may manage routine remediation. Material debt acceptance, significant residual risk, or deviations from mandatory requirements require CTO approval or the applicable formal exception authority. |
| **Tier 3 — Critical**   | The CTO must oversee material debt decisions and explicitly authorize acceptance of significant residual technical risk through the applicable governance process.                                               |

The CTO may require remediation, additional controls, or escalation where the consequences of leaving debt unresolved are unacceptable.

### 10.1 Acceptance requirements

For significant accepted or deferred debt, the decision record should include:

- Description of the debt.
- Affected system and classification.
- Known and foreseeable consequences.
- Relevant security, operational, and business risks.
- Reason for acceptance or deferral.
- Compensating controls, if applicable.
- Accountable owner.
- Review trigger or reassessment date.
- Required approval.

Acceptance must not be interpreted as permanent approval.

A material change in system usage, exposure, business criticality, or threat conditions requires reassessment.

## 11. Remediation Planning and Implementation

Technical debt remediation shall be integrated into the normal engineering lifecycle.

It may be delivered through:

- Dedicated technical improvement work.
- Planned maintenance.
- Refactoring during related feature development.
- Security remediation projects.
- Infrastructure modernization.
- Dependency and platform upgrades.
- Architectural improvements.
- Database or integration modernization.
- Test automation initiatives.

### 11.1 Remediation planning

The remediation plan should identify:

- The debt items being addressed.
- Intended outcomes and acceptance criteria.
- Affected components and dependencies.
- Required technical design or architecture decisions.
- Implementation and review responsibilities.
- Testing and security verification.
- Deployment and recovery approach.
- Migration and compatibility requirements.
- Relevant documentation updates.
- Expected residual debt after completion.

### 11.2 Incremental remediation

Where feasible, large remediation efforts should be divided into controlled, verifiable increments.

Examples include:

- Replacing a legacy module behind a stable interface.
- Migrating database tables progressively.
- Introducing automated tests before refactoring critical logic.
- Updating dependencies in manageable groups.
- Extracting functionality from an excessively coupled component without rewriting the entire application.

Incremental remediation should preserve system functionality and data integrity.

### 11.3 Refactoring controls

Refactoring changes the internal structure of software without intentionally changing its externally observable behavior.

Refactoring should be supported by appropriate tests and code review.

Where a proposed refactoring also changes user-facing functionality, business rules, data behavior, or API contracts, the change must additionally follow the applicable requirements and change approval process.

### 11.4 Architecture and design decisions

Significant remediation that changes system boundaries, technology choices, integration patterns, or long-term architecture must follow Architecture Approval and relevant Architecture Decision Record requirements.

A technical debt item does not itself authorize an architectural redesign.

## 12. Preventing New Technical Debt

Durable Impact shall incorporate debt prevention into normal engineering practices.

The following controls are particularly important:

### 12.1 Requirements and architecture

- Requirements should be sufficiently clear and testable.
- Architectural decisions should consider maintainability and lifecycle implications.
- Significant compromises should be documented.
- Dependencies and integration assumptions should be understood.
- System classification and security requirements should influence design decisions.

### 12.2 Development and code quality

- Changes must follow applicable coding and application structure standards.
- Code review must identify material maintainability concerns.
- Reusable abstractions should be introduced where justified, not merely for stylistic uniformity.
- Unnecessary complexity, duplication, and coupling should be avoided.
- AI-generated code must be reviewed and validated under the same engineering requirements as other code.

### 12.3 Testing and quality

- Appropriate automated tests should be developed for important business logic and system behavior.
- Regression risks must be assessed when changing existing functionality.
- Flaky or obsolete tests should be addressed rather than ignored indefinitely.
- Quality gates must remain effective and proportionate.

### 12.4 Security

- Secure engineering practices must be applied from the beginning.
- Security weaknesses must not be intentionally introduced for delivery convenience without an authorized and documented risk decision.
- Vulnerable and unsupported dependencies must be managed under the applicable security and dependency policies.

### 12.5 Documentation and operational readiness

- Significant technical decisions should be recorded.
- Architecture, configuration, and integration documentation must remain sufficiently accurate.
- Operational runbooks and recovery information should be maintained.
- Repeated manual operational work should be evaluated for safe automation.

## 13. Integration into Development and Maintenance Planning

Technical debt shall not be managed exclusively through occasional cleanup projects.

The responsible Technical Lead should consider relevant debt when:

- Planning new features.
- Modifying existing modules.
- Performing maintenance.
- Reviewing incidents and recurring defects.
- Upgrading dependencies.
- Modernizing infrastructure.
- Preparing major releases.
- Assessing legacy systems.
- Reviewing system architecture.

Where a planned feature depends on a component with significant technical debt, the team should consider whether partial remediation is necessary before or alongside the feature.

The decision should account for the cost and risk of extending the existing implementation versus improving it.

### 13.1 Capacity allocation

Technical Leads should make material technical debt visible during roadmap and maintenance planning.

The amount of engineering capacity allocated to debt reduction shall depend on:

- System classification and criticality.
- Current debt severity.
- Business and product priorities.
- Security and operational exposure.
- Maintenance burden.
- Available resources and dependencies.

This policy does not impose a universal percentage of development capacity for technical debt remediation.

### 13.2 Roadmap integration

Significant debt should be represented in the relevant project or product roadmap when it requires planned investment.

Debt that can be addressed safely as part of related development may be incorporated into the corresponding work item, provided its remediation and verification remain identifiable.

## 14. Third-Party and Acquired Systems

Technical debt may exist in software acquired from external vendors, contractors, or previous development teams.

Where Durable Impact has responsibility for maintaining or operating such software, it shall assess material debt according to its actual control and available technical information.

Assessments may include:

- Architecture and design limitations.
- Source code quality and maintainability.
- Dependency and platform support.
- Security weaknesses.
- Testability and build reproducibility.
- Documentation and operational knowledge.
- Vendor support and replacement constraints.
- Licensing and contractual restrictions.

External providers should disclose known material technical limitations and risks where required by contract or delivery specifications.

Where source code or technical internals are unavailable, the assessment should focus on observable behavior, vendor support, security assurances, contractual commitments, and operational consequences.

## 15. Technical Debt Metrics and Reporting

Durable Impact may use technical debt indicators to understand the state of its systems and evaluate the effectiveness of remediation.

Potential indicators include:

| Indicator                                   | Purpose                                                                  |
| ------------------------------------------- | ------------------------------------------------------------------------ |
| **Open debt items by priority**             | Shows the distribution of identified debt and material risks.            |
| **High-priority debt aging**                | Identifies significant issues remaining unresolved over time.            |
| **Remediation progress**                    | Shows progress against approved debt reduction plans.                    |
| **Recurring defects associated with debt**  | Highlights debt contributing to repeated failures.                       |
| **Maintenance effort attributable to debt** | Helps understand the operational cost of existing compromises.           |
| **Unsupported component exposure**          | Tracks dependencies and platforms that may increase future risk.         |
| **Testability and automation gaps**         | Highlights areas where inadequate verification increases change risk.    |
| **Debt-related delivery constraints**       | Shows where technical limitations materially affect planned development. |

### 15.1 Interpretation of metrics

Metrics must be interpreted in context.

In particular:

- A larger register does not necessarily indicate worsening engineering quality; it may reflect improved identification and visibility.
- A lower number of open items does not necessarily indicate improvement if items have been closed without addressing their consequences.
- Code quality scores and static analysis findings are indicators, not complete measurements of technical debt.
- Estimated remediation costs are uncertain and should not be presented as precise financial liabilities without supporting analysis.
- Teams must not be incentivized to close low-impact items while ignoring significant risks.

Reporting should emphasize risk reduction, maintainability, and business outcomes rather than raw debt counts.

## 16. Reusable Technical Debt Management Infrastructure

Durable Impact shall progressively establish reusable assets to support consistent identification, assessment, tracking, and remediation of technical debt.

These assets are intended shared engineering capabilities. Their inclusion in this document does not imply that they are already implemented.

| Asset                                         | Purpose                                                                                 |
| --------------------------------------------- | --------------------------------------------------------------------------------------- |
| **Technical Debt Register Template**          | Provides a consistent record structure for identified debt.                             |
| **Technical Debt Assessment Template**        | Guides evaluation of technical condition, impact, risk, and remediation options.        |
| **Debt Prioritization Framework**             | Supports consistent prioritization across systems and projects.                         |
| **Technical Debt Decision Record**            | Records acceptance, deferral, mitigation, and remediation decisions.                    |
| **Remediation Plan Template**                 | Defines scope, implementation, verification, dependencies, and expected outcomes.       |
| **Architecture and Code Quality Review Aids** | Helps identify structural and implementation-related debt.                              |
| **Dependency and End-of-Support Reporting**   | Identifies unsupported technologies and components requiring attention.                 |
| **Automated Code and Dependency Analysis**    | Supports detection of selected code quality, dependency, and security issues.           |
| **Technical Debt Dashboard**                  | Provides visibility into priorities, ownership, remediation progress, and risk.         |
| **System Assessment Template**                | Supports baseline technical debt assessments when taking ownership of existing systems. |

### 16.1 Implementation requirements

Reusable assets should:

- Be stored in controlled, version-managed repositories.
- Have clear ownership and usage documentation.
- Integrate with existing issue-tracking and development workflows where practical.
- Support technology-neutral assessment principles.
- Permit project-specific extensions where necessary.
- Avoid forcing teams to adopt unnecessary tooling or reporting overhead.
- Be reviewed and improved as engineering practices evolve.

Automation should support engineering judgment rather than attempt to determine all technical debt decisions automatically.

## 17. Technical Debt Lifecycle and Status

Technical debt records should follow a consistent lifecycle.

| Status                  | Meaning                                                                                                           |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Identified**          | A potential debt item has been recorded but not fully assessed.                                                   |
| **Assessed**            | The condition, impact, and relevant risks have been evaluated.                                                    |
| **Accepted**            | An authorized decision has been made to retain the debt under documented conditions.                              |
| **Planned**             | Remediation or mitigation has been scheduled.                                                                     |
| **In Progress**         | Approved remediation work is underway.                                                                            |
| **Mitigated**           | The immediate consequences or exposure have been reduced, but the underlying debt remains.                        |
| **Remediated**          | The underlying technical condition has been addressed and verified.                                               |
| **Deferred**            | Remediation has been postponed with documented justification and review conditions.                               |
| **Retired**             | The affected component or condition no longer exists.                                                             |
| **Rejected / Not Debt** | Assessment determined that the item does not represent technical debt or should be handled under another process. |

Status changes should be supported by relevant evidence.

A debt item must not be marked Remediated solely because implementation work has been completed. The expected outcome must be verified.

Mitigated debt should remain visible where the underlying condition persists.

## 18. Exceptions and Non-Compliance

Any deviation from mandatory requirements associated with technical debt must follow the Exception Management Policy.

Technical debt acceptance does not independently authorize:

- Violation of applicable laws or regulations.
- Breach of contractual obligations.
- Unapproved exposure of sensitive information.
- Unacceptable security or operational risk.
- Bypassing mandatory release or quality controls.
- Unauthorized changes to production systems.

Where debt creates a material risk that cannot be resolved immediately, the responsible owner must escalate the issue and obtain the appropriate decision.

Failure to identify, document, or address significant known technical risks may constitute non-compliance with applicable engineering policies.

## 19. Review and Continuous Improvement

The CTO shall oversee the effectiveness of technical debt management across Durable Impact.

Technical Leads should periodically review material debt within their systems, especially where:

- The system's business criticality changes.
- New security or operational risks emerge.
- A significant incident occurs.
- Dependencies or platforms approach end of support.
- A major feature or architectural change is planned.
- Previously accepted compromises become more costly.
- Remediation assumptions are no longer valid.

This document shall be reviewed at least annually and updated when engineering practices, technology risks, organizational responsibilities, or adopted standards materially change.

Only the approved version shall be authoritative.

## 20. References and Related Standards

The following publications inform this document. They provide engineering frameworks and guidance rather than automatically imposing every recommendation as a Durable Impact requirement.

| Reference                                                                                     | Relevance                                                                                                                                            |
| --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ISO/IEC 25010:2023 — Systems and Software Engineering: Product Quality Model**              | Provides a quality model for evaluating software product characteristics throughout the lifecycle, including maintainability-related considerations. |
| **ISO/IEC/IEEE 12207:2026 — Systems and Software Engineering: Software Life Cycle Processes** | Provides the lifecycle framework for development, operation, maintenance, and improvement of software systems.                                       |
| **NIST SP 800-218 v1.1 — Secure Software Development Framework (SSDF)**                       | Provides secure software development practices that help prevent vulnerabilities and address their underlying causes.                                |
| **Software Engineering Institute — Managing Technical Debt: Identify Technical Debt Items**   | Provides practical guidance for identifying, recording, assessing, and managing technical debt.                                                      |

The organization shall record formally adopted external standards and guidance, including applicable editions and scope, in the Standards Register.

---

## Approval

| Role                      | Name | Decision | Date |
| ------------------------- | ---- | -------- | ---- |
| Document Owner — CTO      |      | Pending  |      |
| Approving Authority — CTO |      | Pending  |      |

**Approval status:** Draft for Approval

This document becomes an authoritative organizational standard only after formal approval and publication in the controlled engineering repository.
