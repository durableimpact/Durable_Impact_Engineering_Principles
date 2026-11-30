Architecture Decision Record (ADR) Template
Template ID: DI-ARCH-ADR-TPL-001
Document Owner: Chief Technology Officer (CTO)
Version: 1.0
Status: Approved Template Pending Governance Approval
Classification: Internal

---

[ADR Number] — [Decision Title]

1. Decision Metadata
   Field Value
   ADR ID ADR-[PROJECT]-[NUMBER]
   Project / System [Project or system name]
   Author [Name / Role]
   Reviewers [Relevant technical reviewers]
   Decision Authority [Approver / Authority]
   Date Created [YYYY-MM-DD]
   Date Decided [YYYY-MM-DD or Pending]
   Status [Proposed / Accepted / Rejected / Superseded / Deprecated]
   Related ADRs [References or None]
   Related Requirements / Documents [References]
2. Context and Problem Statement
   Describe the technical or business situation that requires a decision.
   Include only the information necessary to understand:
   • The problem or opportunity.
   • Relevant system requirements and constraints.
   • Existing architecture or implementation, where applicable.
   • Technical, security, operational, or business considerations.
   • Why a decision is necessary now.
   Problem / Context:
   [Describe the situation.]
3. Decision Drivers
   Identify the most important factors influencing the decision.
   Examples include:
   • Functional and non-functional requirements.
   • Security and data protection.
   • Performance and scalability.
   • Reliability and availability.
   • Maintainability and technical complexity.
   • Integration and compatibility.
   • Team expertise and operational capacity.
   • Cost, licensing, and vendor dependency.
   • Delivery timeline and business priorities.
   Primary Decision Drivers:
4. [Driver]
5. [Driver]
6. [Driver]
7. Options Considered
   Document the realistic alternatives evaluated.
   Option Description Advantages Disadvantages / Risks
   Option 1 [Description] [Advantages] [Disadvantages]
   Option 2 [Description] [Advantages] [Disadvantages]
   Option 3 [Description, if applicable] [Advantages] [Disadvantages]
   Where appropriate, include the option of retaining the existing implementation or making no change.
8. Decision
   Selected Option: [Selected option]
   Decision Statement:
   [Clearly state what has been decided and what will be implemented.]
   Rationale:
   [Explain why the selected option best addresses the decision drivers and why the alternatives were not selected.]
   The decision must be specific enough to guide implementation and subsequent technical review.
9. Consequences and Trade-offs
   Describe the expected effects of implementing the decision.
   Positive Consequences
   • [Expected benefit]
   • [Expected benefit]
   Negative Consequences and Trade-offs
   • [Accepted limitation or additional complexity]
   • [Potential operational or maintenance cost]
   Risks and Mitigations
   Risk Potential Impact Mitigation / Control Owner
   [Risk] [Impact] [Mitigation] [Owner]
   Where no material risks or negative consequences are identified, state this explicitly rather than leaving the section ambiguous.
10. Implementation Considerations
    Document the main requirements for putting the decision into practice.
    Depending on the decision, these may include:
    • Affected applications, modules, or infrastructure.
    • Required implementation steps.
    • Dependencies and integration changes.
    • Security and data-protection controls.
    • Database or data migration requirements.
    • Testing and verification requirements.
    • Deployment and operational considerations.
    • Documentation and training updates.
    Implementation Notes:
    [Describe the relevant implementation requirements.]
11. Approval and Decision Record
    Record the decision and its authorization.
    Role Name Decision / Approval Date
    Author [Name] Submitted [Date]
    Technical Reviewer [Name] [Approved / Comments] [Date]
    Decision Authority [Name] [Accepted / Rejected / Returned] [Date]
    Approval Notes:
    [Record relevant conditions, outstanding actions, or reasons for rejection.]
    An ADR must not be represented as an approved architectural decision until the required authority has accepted it.
12. Review and Future Reassessment
    Identify circumstances that may require this decision to be reviewed.
    Examples include:
    • Significant changes in business or technical requirements.
    • New security or regulatory requirements.
    • Material changes in system scale or workload.
    • Changes in technology support or vendor conditions.
    • Operational incidents revealing weaknesses in the decision.
    • A better alternative becoming technically or economically viable.
    Reassessment Triggers:
    [Specify relevant triggers or state that normal architecture review applies.]
    Next Review Date: [Date, if applicable]
13. Related References
    List relevant supporting materials.
    • Requirements documents: [References]
    • Architecture documentation: [References]
    • Security assessments: [References]
    • Technical specifications: [References]
    • Related ADRs: [References]

---

ADR Lifecycle and Usage Guidance

1. When to Create an ADR
   An ADR should be created whenever a technical decision materially affects architecture, system boundaries, long-term maintainability, security, operational behavior, or significant technology dependencies.
   Typical examples include:
   • Selecting a database technology.
   • Choosing between a monolithic and distributed architecture.
   • Introducing a new framework or major platform dependency.
   • Defining authentication or authorization architecture.
   • Establishing integration patterns between systems.
   • Selecting cloud infrastructure or deployment models.
   • Making significant data storage or migration decisions.
   • Introducing major architectural changes to an existing application.
   Routine implementation choices that do not materially affect architecture do not require separate ADRs.
2. ADR Status
   Use the following statuses:
   Status Meaning
   Proposed Decision has been documented and submitted for review.
   Accepted Decision has been formally approved.
   Rejected Proposed decision was not approved.
   Superseded A later ADR replaces the decision.
   Deprecated The decision is no longer recommended or applicable, but has not necessarily been replaced.
   An ADR must retain its decision history. Previously accepted ADRs must not be silently overwritten when architectural direction changes.
3. Approval Authority
   Approval must follow the project's classification and the applicable architecture approval requirements.
   • Tier 1 — Standard: Technical Lead or formally delegated authority.
   • Tier 2 — Sensitive: CTO or formally delegated authority.
   • Tier 3 — Critical: Explicit CTO approval.
   Security, data protection, contractual, and operational reviews must be obtained where relevant.
4. Storage and Naming Convention
   ADRs must be stored in the relevant project's documentation repository.
   A recommended directory is:
   docs/architecture/decisions/
   Use sequential numbering and descriptive filenames:
   docs/
   └── architecture/
   └── decisions/
   ├── ADR-001-database-selection.md
   ├── ADR-002-authentication-approach.md
   └── ADR-003-application-architecture.md
   Each ADR must have a unique identifier within its project.
5. Maintenance
   The Technical Lead is responsible for maintaining the project's ADR collection.
   When a decision changes:
6. Create a new ADR describing the replacement decision.
7. Reference the ADR being replaced.
8. Mark the previous ADR as Superseded.
9. Preserve both records for historical traceability.
   ADRs must remain accessible to authorized project stakeholders and must be updated when their status changes.

---

End of Template
