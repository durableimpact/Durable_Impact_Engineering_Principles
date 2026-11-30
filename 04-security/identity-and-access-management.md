# Identity and Access Management Standard

**Document ID:** DI-SEC-IAM-001  
**Document Owner:** Chief Technology Officer (CTO)  
**Approving Authority:** Chief Technology Officer / Authorized Delegate  
**Version:** 1.0  
**Status:** Draft for Approval  
**Classification:** Internal  
**Review Cycle:** Annually, or following a material security incident or significant change in identity architecture  
**Parent Policy:** `01-governance/engineering-policy.md`

---

## 1. Purpose

This standard establishes the requirements for managing digital identities, authentication, authorization, and access rights across Durable Impact's technology environment.

Its objectives are to:

- Ensure that every person, service, or system accessing protected resources has an identifiable and appropriately managed identity.
- Prevent unauthorized access to company systems and information.
- Enforce least privilege and appropriate separation of duties.
- Protect authentication credentials and mechanisms.
- Ensure access is granted, modified, reviewed, and revoked in a controlled manner.
- Maintain accountability and traceability for security-relevant activities.

Identity and Access Management (IAM) is a security control function that applies throughout the lifecycle of users, systems, applications, and service identities.

## 2. Scope

This standard applies to:

- Employees, management, contractors, consultants, and external contributors.
- Customers, users, and other external identities accessing company applications.
- Administrative and privileged accounts.
- Application and service accounts.
- Automated processes, integrations, API clients, and machine identities.
- Cloud platforms, hosting services, databases, development tools, source-code repositories, and business applications.
- Production and non-production environments.
- Third-party identity providers and federated authentication services.

The requirements apply to systems owned, operated, or managed by Durable Impact, subject to its actual control and contractual responsibilities.

## 3. Reference Standards and Frameworks

This standard is informed by the following recognized references:

| Reference                | Relevant scope                                                                                                   |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| ISO/IEC 27002:2022       | Controls 5.15 Access Control, 5.16 Identity Management, 5.17 Authentication Information, and 5.18 Access Rights. |
| ISO/IEC 27001:2022       | Information security management and risk-based control governance.                                               |
| NIST SP 800-53 Rev. 5    | AC — Access Control; IA — Identification and Authentication; relevant AU and PS controls.                        |
| NIST SP 800-63-4         | Digital identity, identity proofing, authentication, authenticator management, and federation.                   |
| OWASP ASVS 5.0.0         | Application authentication, session management, and authorization verification requirements.                     |
| OWASP Cheat Sheet Series | Practical guidance for authentication, password storage, MFA, session management, and authorization.             |

These references provide the basis for this standard. Their inclusion does not imply that Durable Impact has adopted every control in full or obtained certification against any of them.

The applicable controls must be selected according to system classification, risk, business requirements, and contractual or regulatory obligations.

## 4. Identity Management Principles

All identity and access arrangements must follow these principles:

1. **Unique identification:** Every human user must have an individually attributable identity when accessing protected systems.
2. **Least privilege:** Access must be limited to the minimum permissions necessary.
3. **Default deny:** Access must not be granted unless it has been explicitly authorized.
4. **Need to know:** Access to information must reflect legitimate responsibilities and business requirements.
5. **Separation of duties:** Sensitive activities must be divided where necessary to prevent misuse, fraud, or unauthorized control.
6. **Lifecycle control:** Identities and access rights must be managed from creation through modification and eventual revocation.
7. **Strong authentication:** Authentication strength must reflect the sensitivity and risk of the resource being accessed.
8. **Accountability:** Security-relevant actions must be attributable to an individual or identifiable service identity.
9. **Periodic review:** Access must be reassessed to ensure it remains appropriate.
10. **Centralized oversight:** Identity and access arrangements must be governed consistently, even when technical administration is distributed across multiple systems.

## 5. Identity Types

Durable Impact recognizes the following identity categories.

### 5.1 Human Identities

Human identities represent employees, administrators, contractors, consultants, customers, and other individuals.

Each human identity must be uniquely attributable to its associated individual.

Where a person requires access to multiple systems, access should be linked to a consistent identity wherever technically and operationally practical.

Shared human accounts must not be used for normal individual activity.

### 5.2 Privileged Identities

Privileged identities have elevated permissions capable of administering systems, changing security configurations, managing users, accessing sensitive information, or performing other high-impact operations.

Examples include:

- System administrators.
- Database administrators.
- Cloud infrastructure administrators.
- Repository and deployment administrators.
- Application superusers.
- Security administrators.

Privileged access must receive stronger protection and monitoring than ordinary user access.

### 5.3 Service and Machine Identities

Service identities represent applications, automated processes, integrations, background workers, scheduled jobs, and other non-human entities.

They must:

- Have a documented owner and purpose.
- Be restricted to the permissions required for their function.
- Use dedicated credentials or supported workload identity mechanisms.
- Avoid unnecessary interactive login capability.
- Have credentials protected against unauthorized access.
- Be monitored according to their privileges and operational impact.
- Be revoked when the associated service or integration is retired.

Human credentials must not be embedded in automated processes as a substitute for properly managed service identities.

### 5.4 External and Federated Identities

External identities may authenticate through approved identity providers or federated services.

Federation must use appropriately secured protocols and configurations. The application must validate identity assertions, issuer, audience, signature, expiry, and other relevant security properties.

Federated authentication does not eliminate the need for application-level authorization.

## 6. Identity Lifecycle Management

Every identity must follow a controlled lifecycle.

### 6.1 Identity Creation and Provisioning

An identity must only be created when there is a legitimate business, operational, or service requirement.

Provisioning must include:

- Identification of the individual or service.
- Assignment of a unique identity.
- Definition of the intended purpose and access scope.
- Identification of the responsible owner or sponsor.
- Appropriate verification of identity or authorization.
- Assignment of the relevant roles and permissions.
- Secure initial credential or authentication setup.
- Recording of the provisioning decision where required.

Identity proofing must be proportionate to the risk and consequences of impersonation.

High-impact accounts and privileged identities require stronger verification than low-risk accounts.

Identity proofing must not involve unnecessary collection or retention of personal documents or information.

### 6.2 Identity Modification

Changes in employment, responsibilities, project assignments, organizational roles, or service functionality must trigger an access review.

When responsibilities change:

- Access no longer required must be removed.
- New access must be explicitly authorized.
- Privileges must not accumulate indefinitely.
- Changes to privileged roles must receive appropriate approval.
- Relevant access records must be updated.

Role changes must not automatically result in broader access without assessment.

### 6.3 Identity Suspension and Deprovisioning

Access must be suspended or revoked when:

- Employment or contractual engagement ends.
- A contractor or external contributor completes their assignment.
- A user no longer requires access.
- An account is compromised or suspected of compromise.
- A service or integration is retired.
- A user violates applicable security requirements.
- An authorized authority requests access termination.

For departures and other planned terminations, revocation must be coordinated with the effective termination time.

For urgent security situations, access must be suspended promptly, without waiting for routine administrative procedures.

Deprovisioning must include, where applicable:

- Disabling user accounts.
- Revoking active sessions and authentication tokens.
- Removing group and role memberships.
- Revoking API keys, certificates, and other credentials.
- Removing access to repositories, cloud platforms, databases, and third-party services.
- Transferring ownership of business-critical resources.
- Preserving records that must be retained.

Disabling an account alone may be insufficient if valid sessions, tokens, or independent credentials remain active.

## 7. Access Request and Approval

Access must be formally authorized before it is granted, except where a documented emergency procedure applies.

An access request must identify, as appropriate:

- The person or service requiring access.
- The target system or resource.
- The business or technical justification.
- The requested role or permission level.
- The duration, where temporary.
- The relevant owner or approving authority.

Approval must be provided by the appropriate System Owner, Technical Lead, or delegated authority.

Privileged access and access to Tier 2 or Tier 3 systems must receive additional scrutiny proportionate to risk.

The requester must not be the sole approver of their own privileged access.

Access administration and approval should be separated where practical. In small teams, compensating review and documented oversight must be used when full separation is not feasible.

## 8. Authentication Requirements

Authentication mechanisms must be appropriate to the identity type, system classification, and potential impact of compromise.

### 8.1 General Requirements

Applications and systems must:

- Authenticate identities before granting access to protected resources.
- Use approved authentication mechanisms and maintained implementations.
- Protect authentication information during transmission and storage.
- Prevent unauthorized credential disclosure.
- Apply appropriate protections against brute-force and credential-stuffing attacks.
- Avoid revealing whether an account exists through inconsistent authentication or recovery responses.
- Provide secure credential recovery and replacement procedures.
- Revoke compromised credentials promptly.

Authentication must be consistent across web interfaces, APIs, mobile applications, administrative interfaces, and alternative access paths.

### 8.2 Password Management

Where passwords are used:

- Passwords must never be stored in plaintext or reversibly encrypted for ordinary authentication purposes.
- Passwords must be stored using an approved adaptive password-hashing algorithm, such as Argon2id, scrypt, or an appropriately configured PBKDF2 implementation.
- Unique salts must be used for password hashes.
- Passwords must be transmitted only through protected communication channels.
- Known compromised or commonly used passwords must be blocked where supported.
- Password entry and verification attempts must be protected against automated guessing.
- Password reset tokens must be securely generated, time-limited, single-use, and invalidated after successful use.
- Default or shared passwords must not remain active in production systems.

Password length, blocklist, rate-limiting, and other verifier requirements should follow the applicable NIST SP 800-63B-4 guidance.

Arbitrary composition rules and routine forced password changes must not be imposed without a documented risk or compliance justification. Password changes must be required when compromise is suspected or confirmed, or when an applicable obligation requires them.

### 8.3 Multi-Factor Authentication

Multi-factor authentication (MFA) must be enabled for:

- Privileged and administrative accounts.
- Remote administrative access.
- Access to critical infrastructure and security management functions.
- Access to systems where applicable regulatory, contractual, or risk requirements mandate it.

MFA should also be enabled for ordinary user accounts where the system's sensitivity, exposure, or threat assessment justifies it.

Phishing-resistant authentication, such as FIDO2/WebAuthn security keys or passkeys implemented appropriately, should be preferred for privileged and high-risk access.

Where stronger methods are unavailable, an alternative MFA mechanism must be assessed for its security limitations and approved according to risk.

SMS-based authentication must not be the preferred method for privileged or high-impact accounts where stronger alternatives are available.

Recovery mechanisms must not undermine the protection provided by MFA.

### 8.4 Reauthentication

Applications must require authentication to be renewed when the risk of continued access becomes unacceptable.

Reauthentication must be considered for:

- Sensitive account or security-setting changes.
- Privilege elevation.
- High-impact financial or administrative operations.
- Changes to authentication factors.
- Recovery or credential replacement.
- Other actions with significant consequences if performed by an unauthorized person.

The frequency and conditions of reauthentication must be appropriate to the system's risk.

## 9. Authorization and Access Control

Authentication alone does not grant permission to access every resource.

Authorization must be enforced separately and consistently.

### 9.1 Access Control Models

Applications may use role-based access control (RBAC), attribute-based access control (ABAC), or another suitable model.

The chosen model must:

- Reflect actual business and operational responsibilities.
- Define permissions clearly.
- Avoid unnecessary privilege complexity.
- Support least privilege.
- Be enforceable and testable.
- Allow access rights to be reviewed and revoked.

RBAC should be used where permissions naturally align with defined roles. More contextual models may be appropriate where access depends on ownership, organization, resource attributes, or transaction context.

### 9.2 Default Deny

Access must be denied when:

- No applicable permission exists.
- The identity cannot be authenticated.
- Authorization cannot be established.
- The resource is outside the user's permitted scope.
- A required security condition cannot be satisfied.

Applications must not grant access merely because a permission check was skipped, failed, or returned an unexpected result.

### 9.3 Resource-Level Authorization

Authorization must be checked for individual resources and operations, not only at the interface or route level.

Applications must prevent users from accessing other users' data or performing actions outside their assigned permissions by manipulating identifiers, request parameters, or client-side state.

### 9.4 Periodic Access Review

Access rights must be reviewed periodically and whenever significant changes occur.

As a baseline:

- Tier 1 systems: at least annually.
- Tier 2 systems: at least every six months.
- Tier 3 systems and privileged access: at least quarterly.

Reviews must also be triggered by role changes, termination, incidents, significant system changes, and other events that may invalidate existing access.

Review outcomes must record:

- The identity and access reviewed.
- The reviewer.
- The review date.
- Access retained, modified, or revoked.
- Outstanding actions and their owners.

Where a system provides access logs or user inventories, these may support the review, but the review must evaluate whether access remains justified.

## 10. Privileged Access Management

Privileged access must be subject to enhanced controls because compromise can affect entire systems or large volumes of information.

At a minimum:

- Privileged access must be explicitly approved.
- Privileged accounts must be attributable to individual administrators wherever practical.
- Administrative accounts should be separate from ordinary daily-use accounts.
- MFA must be required.
- Privileges must be restricted to the systems and functions being administered.
- Administrative activity must be logged where technically supported.
- Privileged access must be reviewed at least quarterly.
- Temporary or elevated privileges must be removed when no longer required.
- Shared administrative credentials must be avoided.

Just-in-time or time-limited privilege elevation should be used where supported and proportionate to risk.

Administrative access to production systems must not be granted merely because an individual has development responsibilities.

## 11. Service Accounts and Machine Identity Management

Service accounts and other machine identities must be managed as security-sensitive assets.

Each must have:

- A documented business or technical purpose.
- A responsible owner.
- A defined permission scope.
- A credential or identity-management mechanism.
- A rotation, renewal, or revocation arrangement appropriate to the mechanism.
- A documented dependency on the service or application it supports.

Where supported, short-lived credentials, workload identity, managed identities, or certificate-based authentication should be preferred over long-lived static secrets.

Service identities must not be granted interactive or administrative access unless necessary and explicitly justified.

Credentials must not be reused across unrelated services or environments.

Expired, unused, orphaned, or unowned service identities must be investigated and disabled or removed.

## 12. Session and Token Management

Authentication sessions and tokens must be protected throughout their lifecycle.

Applications must:

- Use secure, unpredictable session identifiers.
- Protect session and token transmission through secure channels.
- Apply appropriate expiration and inactivity controls.
- Invalidate sessions upon logout.
- Revoke sessions and refresh tokens when compromise or account termination requires it.
- Renew sessions appropriately following authentication or privilege changes.
- Protect refresh tokens and other long-lived credentials against unauthorized access.
- Prevent session fixation and unauthorized session reuse.
- Avoid placing sensitive tokens in URLs or other unnecessarily exposed locations.

Cookie-based sessions must use appropriate security attributes, including `Secure`, `HttpOnly`, and suitable `SameSite` settings.

Token-based systems must validate token integrity, issuer, audience, expiry, and other required claims.

Session lifetime must reflect the application's sensitivity and exposure. Privileged and critical sessions require stricter controls than ordinary low-risk sessions.

## 13. Identity Federation and Single Sign-On

Where federation or Single Sign-On (SSO) is used, it must be implemented using established and appropriately secured protocols.

Depending on the architecture, these may include OpenID Connect (OIDC) or SAML 2.0.

Implementations must:

- Use trusted identity providers.
- Validate authentication responses and signed assertions.
- Verify issuer, audience, expiry, and other relevant claims.
- Protect federation configuration and signing keys.
- Define account-linking and account-provisioning rules.
- Ensure identity-provider changes do not silently grant unintended privileges.
- Provide a secure process for revoking access and terminating federated sessions.

SSO does not replace application-level authorization or access reviews.

Federation must be assessed for its impact on account recovery, availability, identity lifecycle, and dependency on the external provider.

## 14. Emergency and Break-Glass Access

Emergency access may be required when ordinary authentication or administrative processes are unavailable and immediate intervention is necessary.

Such access must:

- Be limited to genuine operational or security emergencies.
- Be protected against unauthorized use.
- Have a defined custodian or responsible owner.
- Be restricted to the minimum necessary privileges.
- Be monitored and logged where possible.
- Be reviewed immediately after use.
- Have credentials rotated or access revoked following use where appropriate.

Emergency access must not become a routine substitute for properly managed administrator accounts.

Each use must be documented, including the reason, person involved, actions performed, and subsequent review.

## 15. Separation of Duties and Shared Accounts

Access arrangements must reduce the possibility of unauthorized or fraudulent activity.

Where appropriate, responsibilities for requesting, approving, administering, and reviewing privileged access must be separated.

High-impact activities may require additional approval or independent verification.

Shared human accounts are prohibited for routine access because they undermine individual accountability.

Where a technical or operational constraint makes a shared identity unavoidable:

- Its purpose must be documented.
- Access must be restricted.
- Credential handling must be controlled.
- Individual use must be attributable through supporting records or compensating controls.
- The arrangement must be periodically reviewed and approved.

## 16. Logging and Accountability

Systems must record relevant identity and access events according to their classification and risk.

Events may include:

- Account creation, modification, suspension, and deletion.
- Authentication successes and failures.
- MFA enrollment, removal, and recovery.
- Password or credential changes.
- Privilege elevation and administrative actions.
- Role and permission changes.
- Access approval and revocation.
- Use of emergency accounts.
- Service-account and machine-identity changes.
- Rejected or suspicious access attempts.

Logs must:

- Identify the relevant user or service identity.
- Include reliable timestamps.
- Be protected against unauthorized modification or deletion.
- Be accessible only to authorized personnel.
- Avoid recording passwords, authentication secrets, or full sensitive tokens.
- Be retained according to applicable operational, legal, and contractual requirements.

Logging must support investigation without unnecessarily collecting sensitive personal information.

## 17. Third-Party and External Access

External contributors and service providers must receive access only when necessary for their assigned responsibilities.

Such access must:

- Have a documented sponsor or internal owner.
- Be limited to approved systems and resources.
- Be time-bound where appropriate.
- Use individual identities wherever technically feasible.
- Be protected by suitable authentication controls.
- Be reviewed according to risk and engagement duration.
- Be revoked promptly when the engagement ends or access is no longer required.

Third-party access to production systems, sensitive information, or privileged functions requires additional approval and oversight.

Contractual arrangements must define applicable confidentiality, security, access, and incident-reporting obligations.

## 18. Non-Production and Development Access

Development, testing, and staging environments must have access controls appropriate to the information and privileges they contain.

In particular:

- Production credentials must not be reused in non-production environments.
- Developers must not automatically receive production administrative access.
- Access to production data in non-production environments must be justified and protected.
- Privileged development tools and repositories must be restricted.
- Access to source code, deployment pipelines, and secrets must be controlled.
- Temporary access for debugging or maintenance must be revoked when no longer necessary.

Where production data is used for testing, suitable masking, anonymization, or other protective measures must be applied according to the data-protection requirements.

## 19. Access Management Records

Durable Impact must maintain records sufficient to demonstrate that identity and access controls are operating effectively.

Depending on the system, records may include:

- Identity inventories.
- User and service-account registers.
- Access requests and approvals.
- Role and permission definitions.
- Privileged access records.
- Access review results.
- Identity provisioning and deprovisioning records.
- Authentication and access logs.
- Emergency access records.
- Federation and identity-provider configurations.
- Access-related exceptions and remediation actions.

Records must be protected and retained according to applicable requirements.

The CTO may require a consolidated access register for systems where identity and access risks justify centralized oversight.

## 20. Non-Compliance and Exceptions

Failure to comply with this standard may constitute an engineering governance violation.

Material violations must be escalated to the relevant Technical Lead or CTO.

Examples include:

- Unauthorized privilege assignment.
- Unrevoked access following termination.
- Uncontrolled shared accounts.
- Exposed authentication credentials.
- Unapproved privileged access.
- Failure to remove obsolete or compromised identities.
- Unauthorized access to protected information.

Any proposed deviation from a mandatory requirement must follow `01-governance/exception-management.md`.

Exceptions must not override applicable legal, regulatory, or contractual obligations.

## 21. Related Documents

This standard must be read alongside:

- `01-governance/engineering-policy.md`
- `01-governance/engineering-governance.md`
- `01-governance/roles-and-responsibilities.md`
- `01-governance/project-classification.md`
- `01-governance/exception-management.md`
- `02-development-lifecycle/requirements-engineering.md`
- `02-development-lifecycle/definition-of-done.md`
- `03-architecture/application-structure.md`
- `03-architecture/api-standards.md`
- `03-architecture/database-standards.md`
- `04-security/security-governance.md`
- `04-security/secure-coding.md`
- `04-security/application-security.md`
- `04-security/data-protection.md`
- `04-security/infrastructure-security.md`
- `04-security/vulnerability-management.md`
- `05-quality-assurance/code-review.md`
- `07-production-operations/logging-and-observability.md`
- `07-production-operations/incident-management.md`
- `09-maintenance/dependency-management.md`

## 22. Document Control and Approval

This document is maintained in the Durable Impact Engineering repository.

Changes must be reviewed and approved by the appropriate authority before becoming effective. The Standards Register must reflect its current version and approval status.

### Revision History

| Version | Date    | Description                                     | Status             |
| ------- | ------- | ----------------------------------------------- | ------------------ |
| 1.0     | Pending | Initial identity and access management standard | Draft for Approval |

### Approval

| Role                                       | Name    | Approval Date | Status  |
| ------------------------------------------ | ------- | ------------- | ------- |
| Chief Technology Officer                   | Pending | Pending       | Pending |
| Authorized Company Management, if required | Pending | Pending       | Pending |
