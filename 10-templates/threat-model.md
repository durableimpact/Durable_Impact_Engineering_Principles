# Threat Model

| Field                   | Value                                                                                                                                                                                                                                                                                      |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Document Type**       | Reusable Engineering Template                                                                                                                                                                                                                                                              |
| **Template ID**         | DI-TPL-THM-001                                                                                                                                                                                                                                                                             |
| **Version**             | 1.0                                                                                                                                                                                                                                                                                        |
| **Status**              | Draft for Approval                                                                                                                                                                                                                                                                         |
| **Document Owner**      | Chief Technology Officer (CTO)                                                                                                                                                                                                                                                             |
| **Approving Authority** | According to project classification and security governance requirements                                                                                                                                                                                                                   |
| **Classification**      | Internal — may contain sensitive security information                                                                                                                                                                                                                                      |
| **Effective Date**      | Upon formal approval                                                                                                                                                                                                                                                                       |
| **Parent Standard**     | Threat Modeling                                                                                                                                                                                                                                                                            |
| **Related Documents**   | Project Brief, Technical Requirements, Architecture Document, Security Assessment, Security Governance, Application Security, Secure Coding, Identity and Access Management, Data Protection, Infrastructure Security, Vulnerability Management, Incident Management, Exception Management |

---

# Instructions for Use

This template provides a structured method for identifying and analyzing security threats during system design, development, deployment, and material architectural changes.

A threat model describes how a system could be attacked, misused, compromised, or exposed to harm, and identifies the measures required to reduce those risks.

It should be developed collaboratively by people who understand the system's architecture, business processes, security requirements, and operational environment.

## When to Use This Template

Create or update a threat model for:

- New applications before significant implementation.
- New or materially changed application architectures.
- New public-facing services, APIs, or integrations.
- Systems processing sensitive or business-critical information.
- Significant authentication, authorization, or privilege changes.
- New infrastructure or deployment models.
- New third-party dependencies or trust relationships.
- Material security incidents or newly identified attack paths.
- Changes that introduce significant new capabilities or abuse opportunities.

The depth of analysis must be proportionate to the system's classification and risk.

A simple application may need a concise model covering its principal components, entry points, trust boundaries, and threats. A critical application may require detailed decomposition, multiple diagrams, formal risk analysis, and independent security review.

## Threat Modeling Questions

The model should answer four fundamental questions:

1. **What are we building?** Understand the system, its assets, architecture, data flows, actors, and trust boundaries.
2. **What can go wrong?** Identify threats, attack paths, misuse scenarios, and potential consequences.
3. **What are we going to do about it?** Define mitigations, design changes, security requirements, and risk treatment decisions.
4. **Did we do a good enough job?** Validate the model, verify mitigations, and review remaining risks.

## Completion Rules

1. Define the scope and assumptions.
2. Use an architecture or data-flow representation that reflects the actual system.
3. Identify important assets, actors, entry points, components, and trust boundaries.
4. Analyze relevant threats rather than relying exclusively on generic threat lists.
5. Record the attack scenario and potential consequences for each material threat.
6. Define actionable mitigations and verification criteria.
7. Assign ownership for threats and mitigation actions.
8. Record unresolved risks and escalate them where necessary.
9. Revisit the model when material changes occur.
10. Protect threat models and supporting diagrams from unauthorized disclosure.

A threat model is not a guarantee that every possible threat has been identified. It is a structured, revisable security analysis based on the information and assumptions available at the time.

---

# 1. Threat Model Identification

## 1.1 General Information

| Field                         | Details                                        |
| ----------------------------- | ---------------------------------------------- |
| Threat Model ID               | [Unique identifier]                            |
| Project / System Name         | [Name]                                         |
| Project ID                    | [Identifier]                                   |
| System Owner                  | [Name / Role]                                  |
| Business Owner                | [Name / Role]                                  |
| Technical Lead                | [Name / Role]                                  |
| Threat Modeling Lead          | [Name / Role]                                  |
| Security Reviewer             | [Name / Role]                                  |
| Project Classification        | [Tier 1 / Tier 2 / Tier 3]                     |
| Threat Model Version          | [Version]                                      |
| Creation Date                 | [Date]                                         |
| Last Updated                  | [Date]                                         |
| Next Review                   | [Date / Trigger]                               |
| Status                        | [Draft / Under Review / Approved / Superseded] |
| Related Architecture Document | [Reference]                                    |
| Related Security Assessment   | [Reference]                                    |
| Related Requirements Document | [Reference]                                    |

## 1.2 Purpose

**Purpose of this Threat Model:**

[Explain why the model is being created or updated.]

**System or Change Being Analyzed:**

[Identify the application, component, integration, feature, infrastructure, or change.]

**Security Objectives:**

[Describe the security properties that must be preserved, such as confidentiality, integrity, availability, authentication, authorization, accountability, and privacy.]

## 1.3 Assessment Scope

**Included Components:**

[List the applications, services, APIs, databases, infrastructure, integrations, and workflows covered.]

**Excluded Components:**

[List components outside the scope and justify their exclusion.]

**Relevant Environments:**

[Development / Testing / Staging / Production / Cloud / On-premises / Other.]

**Assessment Boundaries:**

[Describe the system, organizational, infrastructure, and provider boundaries.]

**Limitations:**

[Identify missing documentation, inaccessible components, unavailable evidence, or other limitations.]

## 1.4 Threat Modeling Method

Select the method or combination of methods used.

| Method                          | Selected?  | Reason for Selection |
| ------------------------------- | ---------- | -------------------- |
| STRIDE                          | [Yes / No] | [Reason]             |
| Attack trees                    | [Yes / No] | [Reason]             |
| Misuse / abuse cases            | [Yes / No] | [Reason]             |
| LINDDUN privacy threat analysis | [Yes / No] | [Reason]             |
| PASTA                           | [Yes / No] | [Reason]             |
| Other                           | [Yes / No] | [Specify]            |

**Methodology Notes:**

[Explain how the selected method will be applied.]

No single threat modeling methodology is mandatory for every system. Select techniques that fit the system's architecture, business context, and risk.

STRIDE is a useful structured technique for technical designs. It should not replace analysis of business logic abuse, privacy harms, operational risks, or other threats that may not be adequately covered by its six categories.

---

# 2. System Overview and Architecture

## 2.1 System Description

**Business Purpose:**

[Describe what the system does and the business processes it supports.]

**Functional Overview:**

[Describe the principal functions, workflows, and capabilities.]

**Technical Overview:**

[Summarize the architecture, technology stack, hosting model, and major dependencies.]

**Deployment Model:**

[Cloud / On-premises / Hybrid / Managed hosting / Other.]

**External Dependencies:**

[List relevant third-party services, providers, APIs, and infrastructure dependencies.]

## 2.2 Architecture Diagram

**Diagram Reference:**

[Link to architecture diagram or embedded diagram.]

The diagram should represent the system sufficiently to support threat identification.

Include, where relevant:

- External users and systems.
- Frontend applications and clients.
- Backend services and application components.
- APIs and communication interfaces.
- Databases and other data stores.
- Authentication and identity services.
- Infrastructure and network components.
- External providers and integrations.
- Data flows and communication directions.
- Trust boundaries and privilege boundaries.
- Security controls at important boundaries.

For complex systems, use a high-level overview and separate detailed diagrams for components or workflows requiring deeper analysis.

The diagram must remain consistent with the architecture document or explicitly identify differences.

## 2.3 Architecture Components

| Component ID | Component   | Description   | Technology / Platform | Trust Zone | Owner   |
| ------------ | ----------- | ------------- | --------------------- | ---------- | ------- |
| CMP-001      | [Component] | [Description] | [Technology]          | [Zone]     | [Owner] |
| CMP-002      | [Component] | [Description] | [Technology]          | [Zone]     | [Owner] |
| CMP-003      | [Component] | [Description] | [Technology]          | [Zone]     | [Owner] |

Examples include:

- Browser or mobile client.
- Web frontend.
- Backend application.
- API gateway or reverse proxy.
- Authentication provider.
- Database.
- File or object storage.
- Background worker.
- Message queue.
- External payment or notification service.
- Hosting platform.
- CI/CD pipeline.
- Monitoring and logging platform.

## 2.4 Trust Zones

A trust zone represents an area where similar trust assumptions and security controls apply.

| Zone ID  | Zone Name                   | Description   | Trust Level     | Security Assumptions |
| -------- | --------------------------- | ------------- | --------------- | -------------------- |
| ZONE-001 | Public Internet             | [Description] | [Untrusted]     | [Assumptions]        |
| ZONE-002 | Application Environment     | [Description] | [Defined level] | [Assumptions]        |
| ZONE-003 | Restricted Data Environment | [Description] | [Defined level] | [Assumptions]        |
| ZONE-004 | External Provider           | [Description] | [Defined level] | [Assumptions]        |

Do not assume that an internal network, cloud environment, or third-party service is inherently trustworthy.

Document the controls required when crossing from one trust zone into another.

## 2.5 Trust Boundaries

| Boundary ID | From Zone | To Zone       | Data / Operations Crossing | Existing Controls | Potential Weakness |
| ----------- | --------- | ------------- | -------------------------- | ----------------- | ------------------ |
| TB-001      | [Source]  | [Destination] | [Data / Operation]         | [Controls]        | [Weakness]         |
| TB-002      | [Source]  | [Destination] | [Data / Operation]         | [Controls]        | [Weakness]         |

Consider:

- Public-to-application boundaries.
- Client-to-server boundaries.
- Application-to-database boundaries.
- Service-to-service boundaries.
- Administrative access boundaries.
- Application-to-provider boundaries.
- CI/CD-to-production boundaries.
- User-to-privileged-function boundaries.
- Data transfer and storage boundaries.

---

# 3. Assets and Security Objectives

## 3.1 Asset Inventory

Identify assets that may be targeted, compromised, manipulated, or exposed.

Assets may be technical, informational, operational, or business-related.

| Asset ID | Asset   | Description   | Location / Component | Owner   | Classification   |
| -------- | ------- | ------------- | -------------------- | ------- | ---------------- |
| AST-001  | [Asset] | [Description] | [Location]           | [Owner] | [Classification] |
| AST-002  | [Asset] | [Description] | [Location]           | [Owner] | [Classification] |
| AST-003  | [Asset] | [Description] | [Location]           | [Owner] | [Classification] |

Consider:

- Personal and sensitive data.
- Financial and transaction records.
- User accounts and authentication credentials.
- Administrative privileges.
- API keys, tokens, and secrets.
- Source code and intellectual property.
- Business-critical workflows.
- Application availability.
- Infrastructure and deployment resources.
- Backups and recovery assets.
- Logs and audit records.
- Third-party credentials and integrations.

## 3.2 Security Objectives

| Objective ID | Asset / Component | Security Property | Required Protection | Business Consequence if Violated |
| ------------ | ----------------- | ----------------- | ------------------- | -------------------------------- |
| OBJ-001      | [Asset]           | Confidentiality   | [Requirement]       | [Impact]                         |
| OBJ-002      | [Asset]           | Integrity         | [Requirement]       | [Impact]                         |
| OBJ-003      | [Asset]           | Availability      | [Requirement]       | [Impact]                         |
| OBJ-004      | [Asset]           | Authentication    | [Requirement]       | [Impact]                         |
| OBJ-005      | [Asset]           | Authorization     | [Requirement]       | [Impact]                         |
| OBJ-006      | [Asset]           | Accountability    | [Requirement]       | [Impact]                         |
| OBJ-007      | [Asset]           | Privacy           | [Requirement]       | [Impact]                         |

Additional security objectives may include authenticity, non-repudiation, resilience, and data minimization where relevant.

## 3.3 Sensitive Data Inventory

| Data ID  | Data Category | Description   | Classification   | Source   | Destination   | Protection Requirements |
| -------- | ------------- | ------------- | ---------------- | -------- | ------------- | ----------------------- |
| DATA-001 | [Category]    | [Description] | [Classification] | [Source] | [Destination] | [Requirements]          |
| DATA-002 | [Category]    | [Description] | [Classification] | [Source] | [Destination] | [Requirements]          |

Identify where sensitive information is:

- Collected.
- Validated.
- Processed.
- Transmitted.
- Stored.
- Cached.
- Logged.
- Exported.
- Shared with third parties.
- Backed up.
- Deleted.

Do not include actual passwords, keys, tokens, or unnecessary personal information in the threat model.

---

# 4. Actors, Entry Points, and External Dependencies

## 4.1 Actors

Actors are people, systems, or automated processes that interact with the system.

| Actor ID | Actor   | Type                       | Legitimate Capabilities | Trust Level | Security Considerations |
| -------- | ------- | -------------------------- | ----------------------- | ----------- | ----------------------- |
| ACT-001  | [Actor] | [Human / System / Service] | [Capabilities]          | [Level]     | [Considerations]        |
| ACT-002  | [Actor] | [Human / System / Service] | [Capabilities]          | [Level]     | [Considerations]        |
| ACT-003  | [Actor] | [Human / System / Service] | [Capabilities]          | [Level]     | [Considerations]        |

Potential actors include:

- Anonymous visitors.
- Registered users.
- Customers or clients.
- Administrators.
- Support personnel.
- Developers and operators.
- External service providers.
- Automated integrations.
- Background workers.
- Malicious insiders.
- External attackers.
- Compromised legitimate accounts.

An actor may be legitimate in one context and malicious or compromised in another.

## 4.2 Threat Actors and Adversary Profiles

Describe relevant adversaries without assuming that every system faces the same attacker profile.

| Threat Actor ID | Actor Profile | Motivation   | Capabilities   | Access / Opportunity | Relevant Assets |
| --------------- | ------------- | ------------ | -------------- | -------------------- | --------------- |
| TA-001          | [Profile]     | [Motivation] | [Capabilities] | [Opportunity]        | [Assets]        |
| TA-002          | [Profile]     | [Motivation] | [Capabilities] | [Opportunity]        | [Assets]        |

Consider where relevant:

- Opportunistic attackers.
- Organized cybercriminals.
- Competitors or financially motivated actors.
- Malicious insiders.
- Compromised suppliers.
- Automated bots and abuse networks.
- Attackers using stolen credentials.
- Attackers exploiting vulnerable dependencies.

Do not invent sophisticated adversaries simply to make the model appear comprehensive. Focus on plausible actors and capabilities for the system.

## 4.3 Entry Points

An entry point is an interface or mechanism through which an actor can interact with the system.

| Entry Point ID | Entry Point            | Component   | Actor   | Access Requirements | Exposed Functionality |
| -------------- | ---------------------- | ----------- | ------- | ------------------- | --------------------- |
| EP-001         | [Endpoint / Interface] | [Component] | [Actor] | [Requirements]      | [Functionality]       |
| EP-002         | [Endpoint / Interface] | [Component] | [Actor] | [Requirements]      | [Functionality]       |

Examples include:

- Web pages and forms.
- Public APIs.
- Authentication and account recovery endpoints.
- File upload endpoints.
- Administrative interfaces.
- Webhooks.
- Remote management interfaces.
- Mobile application interfaces.
- Database connections.
- Deployment and CI/CD interfaces.
- External service callbacks.

Identify the authentication, authorization, validation, and abuse-prevention controls relevant to each entry point.

## 4.4 External Dependencies

| Dependency ID | Provider / Service | Purpose   | Data Shared | Access / Privileges | Trust Assumption |
| ------------- | ------------------ | --------- | ----------- | ------------------- | ---------------- |
| DEP-001       | [Provider]         | [Purpose] | [Data]      | [Access]            | [Assumption]     |
| DEP-002       | [Provider]         | [Purpose] | [Data]      | [Access]            | [Assumption]     |

Consider the security implications of provider compromise, service unavailability, credential exposure, malicious updates, data transfers, and changes in provider behavior.

---

# 5. Data Flows and Attack Surface

## 5.1 Data Flow Register

Identify important information flows between actors, components, data stores, and external services.

| Flow ID | Source   | Destination   | Data Transmitted | Protocol / Interface | Trust Boundary | Security Controls |
| ------- | -------- | ------------- | ---------------- | -------------------- | -------------- | ----------------- |
| DF-001  | [Source] | [Destination] | [Data]           | [Protocol]           | [Boundary]     | [Controls]        |
| DF-002  | [Source] | [Destination] | [Data]           | [Protocol]           | [Boundary]     | [Controls]        |
| DF-003  | [Source] | [Destination] | [Data]           | [Protocol]           | [Boundary]     | [Controls]        |

For relevant flows, document:

- Data sensitivity.
- Authentication and authorization.
- Encryption in transit.
- Input validation and output handling.
- Data integrity requirements.
- Replay and duplication risks.
- Error handling.
- Logging and monitoring.
- Rate limiting and abuse prevention.
- Third-party access and responsibilities.

## 5.2 Data Flow Diagram

**Diagram Reference:**

[Link or embedded diagram.]

The diagram should show:

- External entities.
- Application processes.
- Data stores.
- Data flows and directions.
- Trust boundaries.
- Relevant authentication and authorization points.
- External integrations.
- Sensitive data movement.

A suitable diagramming format may include a visual diagram, Mermaid, PlantUML, or another maintainable format.

Example of a simple Mermaid representation:

```mermaid
flowchart LR
    User[External User]
    Frontend[Web Frontend]
    API[Backend API]
    Database[(Application Database)]
    Provider[External Provider]

    User --> Frontend
    Frontend --> API
    API --> Database
    API --> Provider

    subgraph Application_Environment
        Frontend
        API
        Database
    end
```

This is an illustrative example only. Replace it with the actual system architecture and explicitly mark trust boundaries and security controls.

## 5.3 Attack Surface Inventory

| Surface ID | Attack Surface | Exposed Component | Potential Attack Vector | Existing Protection | Assessment Notes |
| ---------- | -------------- | ----------------- | ----------------------- | ------------------- | ---------------- |
| AS-001     | [Surface]      | [Component]       | [Vector]                | [Protection]        | [Notes]          |
| AS-002     | [Surface]      | [Component]       | [Vector]                | [Protection]        | [Notes]          |

Consider:

- Public interfaces.
- Authentication mechanisms.
- API endpoints.
- File processing.
- Database interfaces.
- Network services.
- Administrative functions.
- Deployment pipelines.
- Third-party integrations.
- User-controlled content.
- Background jobs.
- Message queues and event handlers.
- Application configuration and secrets.

---

# 6. Security Assumptions and Constraints

## 6.1 Assumptions

An assumption is a condition believed to be true but not necessarily verified.

| Assumption ID | Assumption   | Reason   | Validation Method | Owner   | Status                              |
| ------------- | ------------ | -------- | ----------------- | ------- | ----------------------------------- |
| ASM-001       | [Assumption] | [Reason] | [Validation]      | [Owner] | [Unverified / Confirmed / Rejected] |
| ASM-002       | [Assumption] | [Reason] | [Validation]      | [Owner] | [Status]                            |

Examples:

- TLS termination is performed by the hosting platform.
- An external identity provider enforces MFA for administrative access.
- A payment provider validates transaction callbacks.
- Production database access is restricted to approved service identities.

Assumptions must be validated where their failure could materially affect security.

An unverified assumption must not be treated as an implemented security control.

## 6.2 Constraints

| Constraint ID | Constraint   | Security Impact | Mitigation / Workaround | Owner   |
| ------------- | ------------ | --------------- | ----------------------- | ------- |
| CON-001       | [Constraint] | [Impact]        | [Mitigation]            | [Owner] |
| CON-002       | [Constraint] | [Impact]        | [Mitigation]            | [Owner] |

Examples include:

- Legacy technology limitations.
- Provider restrictions.
- Budget or resource constraints.
- Regulatory or contractual restrictions.
- Limited access to external systems.
- Deployment or infrastructure limitations.

Constraints do not automatically justify accepting unacceptable risks.

## 6.3 Known Limitations

[Document limitations in architecture, tooling, testing, operational visibility, or available evidence that may affect the model's completeness.]

---

# 7. Threat Identification

## 7.1 Threat Categories

Use a structured threat identification method appropriate to the system.

Where STRIDE is selected, consider the following categories:

| Category               | Security Property Affected | Threat Description                                                                                            | Example                                                            |
| ---------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Spoofing               | Authentication             | An attacker impersonates a legitimate user, service, or system.                                               | Stolen session token used to impersonate a user.                   |
| Tampering              | Integrity                  | An attacker modifies data, messages, configurations, or system behavior without authorization.                | Unauthorized alteration of transaction records.                    |
| Repudiation            | Accountability             | An actor performs an action and can plausibly deny it because reliable evidence is unavailable or inadequate. | Privileged activity cannot be attributed to an individual account. |
| Information Disclosure | Confidentiality            | Information is exposed to unauthorized actors.                                                                | API returns another user's personal information.                   |
| Denial of Service      | Availability               | An actor prevents or degrades legitimate access to a system or resource.                                      | Resource exhaustion through abusive requests.                      |
| Elevation of Privilege | Authorization              | An actor gains privileges beyond those legitimately assigned.                                                 | A standard user obtains administrative capabilities.               |

Other relevant threat categories should be considered where necessary, including:

- Business logic abuse.
- Fraud and transaction manipulation.
- Replay and duplicate processing.
- Privacy harms.
- Supply-chain compromise.
- Misconfiguration.
- Insider misuse.
- Data destruction.
- Dependency failure.
- Unauthorized resource consumption.
- Unsafe automation or deployment behavior.

## 7.2 Threat Identification Register

| Threat ID | Threat Description | Affected Component / Flow | Threat Category | Threat Actor | Potential Impact |
| --------- | ------------------ | ------------------------- | --------------- | ------------ | ---------------- |
| THR-001   | [Threat]           | [Component / Flow]        | [Category]      | [Actor]      | [Impact]         |
| THR-002   | [Threat]           | [Component / Flow]        | [Category]      | [Actor]      | [Impact]         |
| THR-003   | [Threat]           | [Component / Flow]        | [Category]      | [Actor]      | [Impact]         |

## 7.3 Threat Discovery Prompts

Use these questions as prompts, not as a mandatory exhaustive checklist.

**Identity and Authentication**

- Can an attacker impersonate a legitimate user?
- Can authentication be bypassed or weakened?
- Can credentials, tokens, or sessions be stolen or reused?
- Can account recovery be abused?
- Can machine identities be impersonated?

**Authorization and Privileges**

- Can users access another user's data?
- Can a lower-privileged user execute privileged actions?
- Are authorization checks performed server-side?
- Can administrative operations be abused?
- Can privileges persist after access should have been revoked?

**Data and Integrity**

- Can data be read, modified, deleted, or exported without authorization?
- Can transaction values or business records be manipulated?
- Can messages or callbacks be forged or replayed?
- Can data validation be bypassed?
- Can logs or audit records be modified?

**Application and API Behavior**

- Can untrusted input trigger injection or unsafe execution?
- Can an endpoint be abused through excessive requests?
- Can file processing introduce malicious content?
- Can business workflows be executed out of order?
- Can an API expose sensitive information or unintended functionality?

**Infrastructure and Operations**

- Can infrastructure be accessed through exposed management interfaces?
- Can secrets be extracted from deployment systems?
- Can an attacker compromise a build or deployment pipeline?
- Can insecure configuration expose the system?
- Can recovery mechanisms be manipulated or disabled?

**External Dependencies**

- What happens if a provider is compromised?
- Can a third party access more data or privileges than necessary?
- Can provider callbacks be forged?
- Can dependency updates introduce malicious code?
- Can provider unavailability disrupt critical workflows?

**Privacy and Misuse**

- Can personal data be collected or exposed unnecessarily?
- Can users be tracked or identified beyond the intended purpose?
- Can legitimate functionality be abused to harm users?
- Can information be retained or transferred contrary to applicable requirements?

## 7.4 Threat Scenario Detail

For each material threat, complete the following record.

### Threat: THR-001

| Field                      | Details                    |
| -------------------------- | -------------------------- |
| Threat ID                  | THR-001                    |
| Title                      | [Short threat description] |
| Category                   | [Threat category]          |
| Affected Asset             | [AST-ID]                   |
| Affected Component         | [CMP-ID]                   |
| Affected Entry Point       | [EP-ID / None]             |
| Affected Data Flow         | [DF-ID / None]             |
| Relevant Trust Boundary    | [TB-ID / None]             |
| Threat Actor               | [TA-ID]                    |
| Related Security Objective | [OBJ-ID]                   |

**Threat Description:**

[Explain the threat in clear technical terms.]

**Attack Preconditions:**

[Describe the access, knowledge, permissions, or conditions required.]

**Attack Scenario:**

[Describe the plausible sequence of actions an attacker could take.]

**Potential Consequences:**

[Explain what could be compromised, altered, disclosed, disrupted, or misused.]

**Existing Security Controls:**

[Identify implemented controls that prevent, detect, or limit the threat.]

**Known Weaknesses:**

[Describe missing, insufficient, or unverified protections.]

**Risk Rationale:**

[Explain why the threat is relevant and how its likelihood and impact are assessed.]

**Related Evidence:**

[Reference relevant tests, architecture details, vulnerabilities, incidents, or other evidence.]

---

# 8. Threat Analysis and Risk Prioritization

## 8.1 Likelihood Assessment

Assess likelihood using the organization's approved risk methodology where one applies.

Where no more specific method is required, use the following qualitative scale:

| Level | Rating         | Description                                                                     |
| ----- | -------------- | ------------------------------------------------------------------------------- |
| 1     | Rare           | Unlikely under foreseeable conditions.                                          |
| 2     | Unlikely       | Possible but not expected in normal conditions.                                 |
| 3     | Possible       | Credible under foreseeable conditions.                                          |
| 4     | Likely         | Expected under relevant operating conditions or supported by strong indicators. |
| 5     | Almost Certain | Occurring, recurring, or highly likely under current conditions.                |

Consider:

- Attacker capability and motivation.
- Exposure and accessibility.
- Exploitability.
- Complexity of the attack path.
- Existing controls.
- Known exploitation activity.
- Relevant incidents or threat intelligence.

## 8.2 Impact Assessment

| Level | Rating     | Description                                                                                                         |
| ----- | ---------- | ------------------------------------------------------------------------------------------------------------------- |
| 1     | Negligible | Minimal operational or business consequence.                                                                        |
| 2     | Minor      | Limited disruption or loss.                                                                                         |
| 3     | Moderate   | Material impact requiring coordinated response.                                                                     |
| 4     | Major      | Significant financial, legal, privacy, operational, or reputational consequences.                                   |
| 5     | Severe     | Critical disruption, substantial compromise, severe legal consequences, or major harm to users or the organization. |

Consider confidentiality, integrity, availability, privacy, business continuity, financial loss, and legal or contractual consequences.

Do not average away a severe impact affecting a particular security objective.

## 8.3 Risk Rating

Where a qualitative score is appropriate:

\[
\text{Risk Score} = \text{Likelihood} \times \text{Impact}
\]

| Score | Risk Level | General Treatment                                                                   |
| ----: | ---------- | ----------------------------------------------------------------------------------- |
|   1–4 | Low        | Manage through normal controls and monitoring.                                      |
|   5–9 | Moderate   | Define proportionate treatment and monitor.                                         |
| 10–16 | High       | Prioritize treatment and obtain appropriate technical oversight.                    |
| 17–25 | Critical   | Escalate promptly; affected activities must not proceed where risk is unacceptable. |

This is an internal prioritization aid, not a universal cybersecurity risk metric.

Active exploitation, severe privacy impact, critical business exposure, or applicable legal requirements may require escalation regardless of the numerical score.

## 8.4 Threat Risk Register

| Threat ID | Likelihood | Impact | Inherent Risk | Existing Controls | Residual Risk | Priority   |
| --------- | ---------- | ------ | ------------- | ----------------- | ------------- | ---------- |
| THR-001   | [1–5]      | [1–5]  | [Level]       | [Controls]        | [Level]       | [Priority] |
| THR-002   | [1–5]      | [1–5]  | [Level]       | [Controls]        | [Level]       | [Priority] |

Record the reasoning for material risk ratings.

Distinguish inherent risk from residual risk. A control that is planned but not implemented must not reduce the current residual risk rating.

## 8.5 Threat Prioritization Considerations

In addition to risk ratings, consider:

- Public exposure.
- Known exploitation.
- Privileged access.
- Sensitive information.
- Critical business workflows.
- Availability of compensating controls.
- Ease of exploitation.
- Potential attack scale.
- Dependencies and cascading effects.
- Harm to users or other affected parties.

---

# 9. Mitigation and Security Requirements

Every material threat must have a documented response.

## 9.1 Threat Response Options

| Response          | Meaning                                                                                                                                                                                              |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Mitigate          | Implement controls that reduce the likelihood or impact of the threat.                                                                                                                               |
| Eliminate / Avoid | Remove the feature, component, exposure, or activity creating the threat.                                                                                                                            |
| Transfer / Share  | Allocate part of the responsibility or financial consequence through appropriate contractual or other arrangements. Underlying security responsibilities and residual risk must still be identified. |
| Accept            | Formally accept the residual risk through the applicable governance and exception-management process.                                                                                                |

Transfer does not remove the need to understand the threat or manage the remaining risk.

## 9.2 Mitigation Register

| Mitigation ID | Related Threat | Mitigation Description | Type                                  | Owner   | Priority   | Status   |
| ------------- | -------------- | ---------------------- | ------------------------------------- | ------- | ---------- | -------- |
| MIT-001       | THR-001        | [Mitigation]           | [Preventive / Detective / Corrective] | [Owner] | [Priority] | [Status] |
| MIT-002       | THR-002        | [Mitigation]           | [Type]                                | [Owner] | [Priority] | [Status] |

Mitigations may include:

- Secure architecture or design changes.
- Authentication and authorization controls.
- Input validation and output encoding.
- Encryption and key management.
- Network restrictions and segmentation.
- Rate limiting and abuse prevention.
- Secure configuration.
- Logging, monitoring, and alerting.
- Backup and recovery controls.
- Dependency or infrastructure changes.
- Operational procedures.
- Security testing and verification.

## 9.3 Mitigation Detail

### Mitigation: MIT-001

| Field                    | Details                                          |
| ------------------------ | ------------------------------------------------ |
| Mitigation ID            | MIT-001                                          |
| Related Threat           | THR-001                                          |
| Owner                    | [Name / Role]                                    |
| Implementation Component | [Component]                                      |
| Priority                 | [Critical / High / Medium / Low]                 |
| Target Date              | [Date]                                           |
| Implementation Status    | [Planned / In Progress / Implemented / Verified] |

**Mitigation Description:**

[Describe the technical or operational control.]

**Expected Outcome:**

[Explain how the control reduces the threat.]

**Implementation Requirements:**

[Identify the implementation details or reference a linked technical requirement.]

**Dependencies:**

[Identify any dependencies.]

**Verification Method:**

[Describe the test, review, or evidence needed to confirm effectiveness.]

**Verification Evidence:**

[Link to test results, code changes, configuration, or other evidence.]

**Residual Risk:**

[Describe the risk remaining after implementation.]

## 9.4 Security Requirements Derived from Threats

Threat mitigations that require implementation must be translated into actionable security requirements.

| Requirement ID | Related Threat | Security Requirement  | Acceptance Criteria | Verification Method | Owner   |
| -------------- | -------------- | --------------------- | ------------------- | ------------------- | ------- |
| SEC-001        | THR-001        | [The system shall...] | [Criteria]          | [Test / Review]     | [Owner] |
| SEC-002        | THR-002        | [The system shall...] | [Criteria]          | [Test / Review]     | [Owner] |

Requirements must be:

- Specific enough to implement.
- Testable or otherwise verifiable.
- Traceable to the threat they address.
- Assigned to an accountable owner.
- Linked to the relevant technical requirements and design decisions.

Do not leave a material mitigation as an informal recommendation without a defined owner and follow-up action.

---

# 10. Residual Risks and Acceptance

## 10.1 Residual Threat Register

| Threat ID | Original Risk | Implemented Mitigations | Residual Risk | Remaining Exposure | Status                     |
| --------- | ------------- | ----------------------- | ------------- | ------------------ | -------------------------- |
| THR-001   | [Level]       | [MIT-001]               | [Level]       | [Description]      | [Open / Accepted / Closed] |
| THR-002   | [Level]       | [MIT-002]               | [Level]       | [Description]      | [Status]                   |

## 10.2 Risks Requiring Formal Acceptance

For any threat that cannot be adequately mitigated or eliminated, document:

| Field                      | Details         |
| -------------------------- | --------------- |
| Threat ID                  | [THR-001]       |
| Risk Owner                 | [Name / Role]   |
| Residual Risk              | [Level]         |
| Reason for Acceptance      | [Justification] |
| Compensating Controls      | [Controls]      |
| Potential Consequences     | [Description]   |
| Proposed Acceptance Period | [Period]        |
| Reassessment Trigger       | [Trigger]       |
| Related Exception Record   | [Reference]     |

Formal risk acceptance must follow `01-governance/exception-management.md`.

The person requesting acceptance must not be the sole approver. Applicable legal, regulatory, and contractual obligations cannot be waived through internal risk acceptance.

A threat model records the proposed treatment and residual risk; it does not independently authorize acceptance.

---

# 11. Verification and Validation

## 11.1 Mitigation Verification Register

| Verification ID | Mitigation ID | Verification Method | Expected Result | Actual Result | Evidence    | Status                      |
| --------------- | ------------- | ------------------- | --------------- | ------------- | ----------- | --------------------------- |
| VER-001         | MIT-001       | [Method]            | [Result]        | [Result]      | [Reference] | [Pending / Passed / Failed] |
| VER-002         | MIT-002       | [Method]            | [Result]        | [Result]      | [Reference] | [Status]                    |

Possible verification methods include:

- Security-focused code review.
- Unit and integration tests.
- Authorization and access-control tests.
- Security configuration review.
- SAST and DAST.
- Dependency analysis.
- Vulnerability scanning.
- Penetration testing.
- Infrastructure security testing.
- Manual abuse-case testing.
- Operational monitoring validation.
- Recovery and incident-response exercises.

The verification method must be appropriate to the threat and mitigation.

## 11.2 Threat Model Validation

Review the model and confirm:

- [ ] The scope accurately reflects the system or change.
- [ ] The architecture diagram reflects the current design.
- [ ] Important components and dependencies are represented.
- [ ] Relevant assets and security objectives are identified.
- [ ] Entry points and attack surfaces are documented.
- [ ] Trust zones and trust boundaries are identified.
- [ ] Important data flows are represented.
- [ ] Relevant threat actors and misuse scenarios have been considered.
- [ ] Material threats have been documented and prioritized.
- [ ] Mitigations have accountable owners.
- [ ] Mitigations are translated into actionable requirements where necessary.
- [ ] Verification methods are defined.
- [ ] Residual risks are recorded.
- [ ] Required risk acceptance and exceptions are referenced.
- [ ] Assessment limitations and assumptions are documented.
- [ ] The model is stored in an appropriately restricted location.

## 11.3 Validation Participants

| Role                 | Name   | Review Focus                                   | Result   |
| -------------------- | ------ | ---------------------------------------------- | -------- |
| Technical Lead       | [Name] | Architecture and implementation accuracy       | [Result] |
| Developer / Engineer | [Name] | Application behavior and technical feasibility | [Result] |
| Security Reviewer    | [Name] | Threat completeness and mitigation adequacy    | [Result] |
| System Owner         | [Name] | System context and operational ownership       | [Result] |
| Business Owner       | [Name] | Business impact and abuse scenarios            | [Result] |
| CTO / Delegate       | [Name] | Governance and material residual risk          | [Result] |

Not every role must participate in every assessment. Participation should reflect system risk, scope, and required expertise.

---

# 12. Threat Model Conclusion

## 12.1 Summary

**System / Change Assessed:**

[Name and description.]

**Principal Threats:**

[Summarize the most material threats.]

**Principal Mitigations:**

[Summarize the most important controls and design changes.]

**Unresolved Risks:**

[Identify material residual risks.]

**Outstanding Actions:**

[Identify actions that remain open.]

**Assumptions Requiring Validation:**

[Identify material unverified assumptions.]

**Assessment Limitations:**

[Identify any limitations that affect confidence in the model.]

## 12.2 Overall Outcome

Select one:

- [ ] Threat model complete within the defined scope.
- [ ] Complete with outstanding mitigations and tracked actions.
- [ ] Further threat analysis required.
- [ ] Material unresolved threats require escalation.
- [ ] Inconclusive due to insufficient system information.

**Outcome Rationale:**

[Explain the selected outcome.]

## 12.3 Design or Release Recommendation

Where relevant, select one:

- [ ] No material threat-modeling objection identified within the assessed scope.
- [ ] Proceed subject to documented mitigations and conditions.
- [ ] Further design changes required.
- [ ] Additional security verification required.
- [ ] Do not proceed until specified material threats are addressed.
- [ ] Escalate unresolved risks for formal decision.

**Conditions and Recommendations:**

[Specify the required actions.]

Threat model completion is not equivalent to security approval, release authorization, or production readiness. Those decisions remain governed by the applicable engineering governance and release processes.

---

# 13. Threat Model Maintenance

## 13.1 Reassessment Triggers

Update the threat model when changes materially affect the system's threat exposure, including:

- New components or system boundaries.
- Changes to data flows or data classification.
- New public-facing interfaces.
- New authentication or authorization mechanisms.
- New privileged functionality.
- New external integrations or providers.
- Infrastructure or hosting changes.
- Material changes to dependencies.
- New business workflows or transaction behavior.
- Security incidents or significant vulnerabilities.
- Changes to threat intelligence relevant to the system.
- Changes in applicable legal or contractual obligations.

## 13.2 Review Schedule

| System / Component | Review Frequency or Trigger     | Responsible Owner | Next Review |
| ------------------ | ------------------------------- | ----------------- | ----------- |
| [System]           | [Risk-based interval / Trigger] | [Owner]           | [Date]      |

The review frequency must reflect the system's classification, exposure, change rate, and threat environment. Do not impose one arbitrary interval on every application.

## 13.3 Change History

| Version | Date   | Author   | Change Description    |
| ------- | ------ | -------- | --------------------- |
| 1.0     | [Date] | [Author] | Initial threat model. |

Maintain previous versions or traceable change records. Do not overwrite historical threat decisions where doing so would remove important security evidence.

---

# 14. Evidence and Document Handling

Threat models, diagrams, and attack-path descriptions may expose security-sensitive information.

Therefore:

- Store the model in an access-controlled repository.
- Restrict access according to legitimate business and technical need.
- Do not include usable credentials, secrets, private keys, or access tokens.
- Avoid including exploit details beyond what is necessary for authorized analysis and remediation.
- Protect diagrams that expose internal infrastructure or security boundaries.
- Reference detailed vulnerability evidence rather than duplicating sensitive material unnecessarily.
- Preserve decision history and relevant review records.
- Apply appropriate retention and disposal requirements.
- Obtain authorization before sharing threat models externally.

**Storage Location:**

[Approved restricted repository.]

**Access Restrictions:**

[Describe access permissions.]

**Supporting Evidence:**

[Links to diagrams, security tests, architecture records, requirements, and related assessments.]

**Distribution:**

[Authorized recipients.]

---

# 15. Related Engineering Documents

| Document                                               | Purpose                                                                |
| ------------------------------------------------------ | ---------------------------------------------------------------------- |
| `01-governance/project-classification.md`              | Determines the system's engineering risk classification.               |
| `01-governance/exception-management.md`                | Governs formal exceptions and risk acceptance.                         |
| `02-development-lifecycle/requirements-engineering.md` | Establishes requirements engineering and traceability.                 |
| `02-development-lifecycle/architecture-approval.md`    | Governs architecture approval.                                         |
| `03-architecture/architecture-principles.md`           | Establishes architecture principles.                                   |
| `03-architecture/architecture-document.md`             | Provides the system architecture documentation template.               |
| `04-security/security-governance.md`                   | Establishes security governance and responsibilities.                  |
| `04-security/application-security.md`                  | Defines application security requirements.                             |
| `04-security/secure-coding.md`                         | Defines secure implementation requirements.                            |
| `04-security/identity-and-access-management.md`        | Defines identity and access controls.                                  |
| `04-security/data-protection.md`                       | Defines data protection and privacy requirements.                      |
| `04-security/infrastructure-security.md`               | Defines infrastructure security requirements.                          |
| `04-security/vulnerability-management.md`              | Governs vulnerability identification and remediation.                  |
| `04-security/security-review-checklist.md`             | Provides a supporting security review aid.                             |
| `10-templates/security-assessment.md`                  | Consolidates security control assessment, findings, and residual risk. |
| `10-templates/technical-requirements.md`               | Records verifiable system and security requirements.                   |
| `10-templates/architecture-document.md`                | Records the system's architecture and technical design.                |
| `07-production-operations/incident-management.md`      | Governs security and operational incident response.                    |

---

**End of Template**

**Template Status:** Draft for Approval

This template becomes an approved reusable engineering artifact only after formal review and approval through the applicable document governance process.
