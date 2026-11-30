Application Security Standard
Document ID: DI-SEC-APP-001
Document Owner: Chief Technology Officer (CTO)
Approving Authority: Chief Technology Officer / Authorized Delegate
Version: 1.0
Status: Draft for Approval
Classification: Internal
Review Cycle: Annually, or following a material security incident or significant change in application architecture or threat landscape
Parent Policy: 01-governance/engineering-policy.md

---

1. Purpose
   This standard defines the minimum security requirements for the design, implementation, deployment, and operation of applications developed, acquired, or managed by Durable Impact SARL.
   It aims to protect applications against unauthorized access, data exposure, manipulation, service disruption, abuse, and other threats arising from application functionality, architecture, integrations, and runtime behavior.
   The standard applies to the application as a complete system, not only to individual code components.
2. Scope
   This standard applies to:
   • Web applications and websites.
   • Mobile and desktop applications.
   • Backend services and APIs.
   • Administrative interfaces and internal business applications.
   • Authentication, authorization, and session-management flows.
   • Applications integrating with external platforms or services.
   • Applications developed by third parties on behalf of Durable Impact.
   • Existing applications undergoing security assessment, material modification, or operational transfer.
   The requirements apply across development, testing, staging, and production environments, proportionate to the risk and purpose of each environment.
3. Application Security Principles
   Applications must be designed and maintained according to the following principles:
4. Secure by design: Security requirements must influence architecture and functionality from the beginning.
5. Minimize attack surface: Exposed functionality, interfaces, permissions, and dependencies must be limited to what is necessary.
6. Establish trust boundaries: Applications must distinguish trusted components from users, external systems, and untrusted inputs.
7. Enforce authorization consistently: Every protected action and resource must have appropriate access controls.
8. Protect data throughout its lifecycle: Information must be protected during collection, processing, transmission, storage, and disposal.
9. Assume external inputs are untrusted: Requests, files, integrations, and client-provided information must be validated.
10. Fail securely: Errors, service failures, and unexpected conditions must not create unauthorized access or unsafe application states.
11. Maintain visibility: Security-relevant activity and failures must be observable and appropriately recorded.
12. Application Classification and Security Requirements
    Application security requirements must reflect the system's classification under 01-governance/project-classification.md.
    Classification Application security expectations
    Tier 1 — Standard Baseline protection of interfaces, data, authentication where applicable, and application functionality.
    Tier 2 — Sensitive More extensive access-control validation, security testing, data protection, abuse prevention, and documented security review.
    Tier 3 — Critical Comprehensive application security assessment, detailed threat analysis, stronger protection and monitoring, appropriate independent review, and explicit CTO oversight.
    A system may require additional controls based on its exposure, functionality, data sensitivity, or specific threat scenarios, even when its classification would not ordinarily require them.
13. Application Architecture and Attack Surface
    Application architecture must identify the main components, interfaces, dependencies, and trust boundaries that could affect security.
    The design review must consider, where applicable:
    • Public and private application endpoints.
    • User-facing and administrative interfaces.
    • Backend services and internal APIs.
    • Databases and persistent storage.
    • Authentication and identity providers.
    • External APIs, webhooks, and integrations.
    • File upload and download mechanisms.
    • Background workers, scheduled jobs, and message queues.
    • Administrative and operational access paths.
    • Third-party scripts, packages, and embedded services.
    Only necessary interfaces and functionality should be exposed.
    Administrative interfaces, internal services, debugging endpoints, and management functionality must not be publicly accessible without appropriate justification and protection.
    Unnecessary endpoints, sample routes, test interfaces, default accounts, and unused application functionality must be removed or disabled before production deployment.
14. Authentication and Session Security
    Applications that require user identity must implement authentication using approved mechanisms.
    At a minimum:
    • Authentication must be enforced by trusted application or identity services.
    • Credentials and authentication tokens must be protected against unauthorized access.
    • Session identifiers must be sufficiently unpredictable and protected in transit and storage.
    • Session identifiers must be renewed after authentication and relevant privilege changes where appropriate.
    • Sessions must expire according to the application's risk and business requirements.
    • Logout must invalidate the relevant session or authentication state.
    • Password recovery and account verification flows must resist abuse and unauthorized account takeover.
    • Authentication failures must not unnecessarily disclose whether an account exists or other sensitive account details.
    • Multi-factor authentication should be required for privileged accounts and systems where the risk warrants it.
    Authentication controls must be consistent across application interfaces and APIs.
    Detailed requirements are defined in 04-security/identity-and-access-management.md.
15. Authorization and Access Control
    Authorization must be enforced for every protected resource, operation, and administrative function.
    Applications must:
    • Apply role-based, attribute-based, or other suitable permission models according to their complexity.
    • Enforce authorization on the server side.
    • Verify resource ownership and access rights for each relevant request.
    • Prevent privilege escalation and unauthorized administrative actions.
    • Deny access by default when permissions cannot be established.
    • Restrict access to sensitive records and operations according to least privilege.
    • Apply consistent authorization rules across web interfaces, APIs, background jobs, and integrations.
    • Revalidate permissions where access or privilege changes may affect an ongoing session or operation.
    Applications must be protected against insecure direct object references and similar weaknesses where users manipulate identifiers or request parameters to access resources outside their permissions.
    Critical authorization rules must be tested explicitly, including attempts to access another user's resources and perform unauthorized actions.
16. Web Application Security
    Web applications must implement appropriate browser and transport protections.
    Depending on architecture and exposure, controls must include:
    • HTTPS for production application traffic.
    • Secure cookie attributes, including Secure, HttpOnly, and appropriate SameSite settings where cookies are used.
    • Cross-Site Request Forgery protection for relevant state-changing requests.
    • Appropriate Content Security Policy.
    • Protection against clickjacking through suitable framing restrictions.
    • Appropriate content-type and browser security headers.
    • Safe handling of redirects and externally supplied URLs.
    • Prevention of unsafe cross-origin access through restrictive Cross-Origin Resource Sharing configuration.
    • Appropriate cache controls for sensitive or authenticated responses.
    Security headers and browser protections must be configured according to the application's actual requirements. Overly permissive settings must not be adopted merely to simplify integration.
    Applications must not expose sensitive information through browser storage, URLs, cached responses, source maps, or client-side configuration.
17. API and Service Security
    Application APIs and internal service interfaces must be protected according to their exposure and sensitivity.
    Requirements include:
    • Authentication for protected endpoints.
    • Authorization at the resource and operation level.
    • Server-side validation of all requests.
    • Appropriate request size, rate, and complexity limits.
    • Protection against injection, mass assignment, and unauthorized property modification.
    • Safe error responses that do not disclose internal details.
    • Secure handling of API credentials and tokens.
    • Appropriate pagination and resource-consumption controls.
    • Protection against replay and duplicate processing where relevant.
    • Restriction of cross-origin access to trusted origins where applicable.
    Internal APIs must not automatically be trusted solely because they are not publicly exposed. Their callers and permissions must be validated according to the trust boundary.
    API design and interface conventions are defined in 03-architecture/api-standards.md.
18. Application Business Logic Security
    Applications must protect business rules and critical workflows against manipulation and abuse.
    Developers and reviewers must consider whether users can:
    • Bypass required workflow steps.
    • Modify prices, balances, fees, quantities, roles, or other protected values.
    • Repeat operations that should only occur once.
    • Submit requests in an unintended order.
    • Exploit concurrent requests or timing conditions.
    • Manipulate identifiers or references to affect another user's records.
    • Trigger unauthorized refunds, approvals, transfers, or state changes.
    • Abuse promotions, verification mechanisms, quotas, or other business controls.
    Business-critical decisions must be enforced by trusted backend logic, not by frontend calculations or client-submitted values.
    Applications handling financial transactions, payments, account balances, or other high-impact operations must implement appropriate transaction integrity, authorization, idempotency, reconciliation, and auditability controls.
19. Data Protection Within Applications
    Applications must handle information according to its sensitivity and intended purpose.
    At a minimum:
    • Collect only information necessary for legitimate application functionality.
    • Restrict access to personal, confidential, and business-sensitive data.
    • Avoid returning unnecessary fields in API responses.
    • Prevent unauthorized disclosure through search, filtering, exports, and reporting features.
    • Protect sensitive information in application caches and temporary storage.
    • Avoid exposing sensitive values through URLs, browser history, or client-side logs.
    • Apply suitable encryption and transport protection.
    • Ensure deletion, retention, and data export mechanisms are appropriately controlled.
    Applications must not rely solely on database access controls to protect information. Application-level access decisions must also be enforced.
    Detailed data-handling requirements are defined in 04-security/data-protection.md.
20. Abuse Prevention and Resource Protection
    Applications exposed to users or external systems must include proportionate protections against abuse.
    Depending on functionality and risk, controls may include:
    • Rate limiting and request throttling.
    • Protection against automated account creation and credential attacks.
    • Limits on login attempts and sensitive account operations.
    • Request and upload size restrictions.
    • Protection against excessive computational or database operations.
    • Abuse detection for sensitive workflows.
    • Appropriate CAPTCHA or other challenge mechanisms where justified.
    • Restrictions on repeated verification, recovery, or transaction requests.
    • Resource quotas for expensive or privileged operations.
    Controls must be designed to reduce abuse without unnecessarily preventing legitimate use.
    Applications must also handle dependency failures, traffic spikes, and unexpected input volumes without creating avoidable security or availability weaknesses.
21. File, Content, and Media Security
    Applications that accept or serve files and user-generated content must implement suitable protections.
    Requirements include:
    • Validating uploaded content on the server.
    • Restricting file types, sizes, and processing operations.
    • Preventing unauthorized access to private files.
    • Preventing execution of uploaded files.
    • Using safe file storage and retrieval mechanisms.
    • Protecting against malicious or malformed content.
    • Applying appropriate controls to file previews, document conversion, and media processing.
    • Preventing unauthorized modification or replacement of stored content.
    Publicly accessible content must be separated from private application data where practical.
22. External Integrations and Third-Party Components
    Applications integrating with external systems must treat those integrations as potential security boundaries.
    The application owner must ensure that:
    • External services are authenticated appropriately.
    • Credentials and tokens are protected and scoped.
    • Data exchanged with external systems is validated.
    • Webhook authenticity is verified.
    • External service failures do not bypass critical business rules.
    • Sensitive data is shared only when necessary and authorized.
    • Third-party scripts and embedded components are assessed according to their access and impact.
    • Integration permissions are reviewed periodically where appropriate.
    Applications must not expose internal credentials or privileged access to third-party components unnecessarily.
23. Security Logging and Monitoring
    Applications must generate sufficient security-relevant records to support detection, investigation, and accountability.
    Depending on the system, relevant events include:
    • Authentication successes and failures.
    • Privileged access and administrative actions.
    • Permission and role changes.
    • Sensitive account changes.
    • Access to critical or restricted information.
    • Security policy violations.
    • Repeated suspicious requests.
    • Critical transaction or workflow events.
    • Application security failures.
    Logs must not contain passwords, authentication tokens, private keys, or unnecessary sensitive personal information.
    Monitoring must be proportionate to the application's classification and operational risk.
    Detailed logging and observability requirements are defined in 07-production-operations/logging-and-observability.md.
24. Security Testing and Assessment
    Applications must undergo security verification appropriate to their risk before production release and following material security changes.
    Testing may include:
    • Authentication and session testing.
    • Authorization and access-control testing.
    • Input validation and injection testing.
    • Cross-site scripting and CSRF testing.
    • API security testing.
    • File upload and processing tests.
    • Business logic abuse testing.
    • Dependency and configuration assessments.
    • Automated vulnerability scanning.
    • Manual security testing or penetration testing where justified.
    Tier 2 and Tier 3 applications require more extensive documented security verification than standard applications.
    Tier 3 applications must receive an appropriate security assessment and review before production authorization. The depth and independence of the assessment must reflect the system's risk.
    Critical findings and unacceptable security risks must be resolved before release. Other findings must be tracked and treated according to the vulnerability-management and exception-management processes.
25. Production Security Requirements
    Before production deployment, the application owner and relevant technical personnel must confirm that:
    • Unnecessary test and debug functionality is disabled.
    • Default credentials and accounts have been removed or secured.
    • Production secrets are configured securely.
    • Authentication and authorization controls are active.
    • Sensitive endpoints and administrative functions are protected.
    • HTTPS and relevant browser protections are configured where applicable.
    • Security-relevant logging is enabled.
    • Required security testing has been completed.
    • Critical findings have been resolved.
    • Remaining material risks have documented treatment and approval where permitted.
    Production authorization must follow 02-development-lifecycle/release-management.md.
26. Existing Applications and Remediation
    Existing applications must be assessed against this standard when they are onboarded into Durable Impact's governance framework, undergo material changes, or present significant security concerns.
    Remediation must be risk-based.
    • Critical and actively exploited weaknesses require immediate escalation and appropriate containment.
    • High-risk issues must receive priority remediation.
    • Lower-risk improvements may be incorporated into planned maintenance.
    • Material residual risks must be documented and escalated.
    • Formal exceptions must follow 01-governance/exception-management.md.
    Existing applications are not automatically required to undergo architectural rewrites. Security improvements must focus on reducing actual exposure and risk.
27. Responsibilities and Compliance
    The CTO oversees application security governance and determines whether additional security assessment or controls are required.
    Technical Leads and System Owners are responsible for implementing and maintaining the relevant application controls.
    Developers must follow this standard during implementation and modification. Reviewers must assess security-relevant changes as part of the applicable review process.
    External contributors must satisfy the applicable requirements defined by their engagement.
    Failure to comply may result in corrective action, additional review, restricted deployment, or escalation under the company's engineering governance framework.
28. Related Documents
    This standard must be read alongside:
    • 01-governance/engineering-policy.md
    • 01-governance/project-classification.md
    • 01-governance/exception-management.md
    • 02-development-lifecycle/architecture-approval.md
    • 02-development-lifecycle/definition-of-done.md
    • 02-development-lifecycle/release-management.md
    • 03-architecture/architecture-principles.md
    • 03-architecture/database-standards.md
    • 03-architecture/api-standards.md
    • 04-security/security-governance.md
    • 04-security/secure-coding.md
    • 04-security/identity-and-access-management.md
    • 04-security/data-protection.md
    • 04-security/threat-modeling.md
    • 04-security/vulnerability-management.md
    • 04-security/security-review-checklist.md
    • 05-quality-assurance/testing-policy.md
    • 05-quality-assurance/code-review.md
    • 07-production-operations/logging-and-observability.md
    • 07-production-operations/incident-management.md
29. Document Control and Approval
    This document is maintained in the Durable Impact Engineering repository. Changes must be reviewed and approved by the appropriate authority before becoming effective.
    Revision History
    Version Date Description Status
    1.0 Pending Initial application security standard Draft for Approval
    Approval
    Role Name Approval Date Status
    Chief Technology Officer Pending Pending Pending
    Authorized Company Management, if required Pending Pending Pending
