# Secure Coding Standard

**Document ID:** DI-SEC-CODE-001  
**Document Owner:** Chief Technology Officer (CTO)  
**Approving Authority:** Chief Technology Officer / Authorized Delegate  
**Version:** 1.0  
**Status:** Draft for Approval  
**Classification:** Internal  
**Review Cycle:** Annually, or following a material security event or significant change in technology or threat landscape  
**Parent Policy:** `01-governance/engineering-policy.md`

---

## 1. Purpose

This standard defines the minimum secure coding requirements for software developed, modified, or maintained by Durable Impact SARL.

Its objective is to reduce vulnerabilities caused by insecure implementation practices and ensure that security is considered throughout development, code review, testing, and maintenance.

These requirements apply regardless of programming language, framework, architecture, or deployment platform.

## 2. Scope

This standard applies to:

- Backend, frontend, mobile, and desktop application code.
- APIs, integrations, webhooks, and background processing.
- Database access and data-processing logic.
- Authentication, authorization, and session-management functionality.
- Infrastructure and automation scripts that affect application security.
- Third-party code and dependencies incorporated into company systems.
- Developers, technical leads, contractors, and external contributors.

It applies to new development, bug fixes, feature changes, refactoring, and security remediation.

## 3. General Secure Coding Requirements

All code must be developed according to the following principles:

1. **Validate untrusted input:** Never assume that data received from users, external services, files, or other systems is safe.
2. **Enforce server-side security:** Security decisions must be enforced by trusted backend or platform controls, not solely by frontend behavior.
3. **Apply least privilege:** Code and service components must operate with only the permissions they require.
4. **Protect sensitive information:** Credentials, tokens, personal data, and confidential information must not be unnecessarily exposed, logged, or transmitted.
5. **Fail securely:** Errors and unexpected conditions must not expose sensitive details or bypass security controls.
6. **Use established security mechanisms:** Prefer maintained, well-reviewed framework and library capabilities over custom security implementations.
7. **Keep dependencies controlled:** Use trusted, maintained dependencies and address known vulnerabilities.
8. **Make security testable:** Security-relevant behavior must be covered by appropriate tests and review.

Developers must not introduce known insecure practices merely to accelerate delivery.

## 4. Input Validation and Data Handling

All untrusted input must be validated before it is used in application logic, database operations, file processing, or external integrations.

### 4.1 Validation Requirements

Developers must:

- Validate data types, formats, lengths, ranges, and allowed values.
- Enforce required fields and reject invalid or unexpected values.
- Apply server-side validation even when client-side validation exists.
- Use allowlists where practical, especially for structured or restricted inputs.
- Normalize data consistently where required.
- Reject malformed requests and unexpected content types.
- Apply reasonable request and upload size limits.

Validation must be appropriate to the context. Sanitization alone must not be treated as a substitute for validation or safe output handling.

### 4.2 Data Trust Boundaries

Data received from external APIs, imported files, webhooks, queues, databases, and other internal services must be treated according to its trust level.

Data originating from another system must not automatically be considered safe merely because it is not directly submitted through a user interface.

## 5. Injection Prevention

Developers must prevent untrusted data from being interpreted as executable commands, queries, or markup.

At a minimum:

- Use parameterized queries or safe ORM query mechanisms for database access.
- Do not construct SQL queries through unsafe string concatenation.
- Avoid passing untrusted input directly to operating-system commands or shell execution.
- Use safe APIs and context-appropriate output encoding when generating HTML, JavaScript, SQL, or other interpretable content.
- Avoid unsafe dynamic evaluation and execution of user-controlled content.
- Validate and constrain file paths, URLs, and other values used in system operations.
- Apply safe serialization and deserialization practices.

Where a framework provides a safe abstraction, developers should use it rather than implementing custom escaping or parsing logic.

## 6. Authentication and Authorization

Authentication establishes identity; authorization determines what an authenticated identity may do. Both must be enforced appropriately.

Developers must:

- Use approved authentication mechanisms and established libraries.
- Enforce authorization on the server side for every protected operation.
- Verify permissions against the requested resource and action.
- Prevent users from accessing or modifying resources belonging to other users without authorization.
- Apply role and permission checks consistently across APIs and application interfaces.
- Protect session identifiers, authentication tokens, and recovery mechanisms.
- Ensure logout, session expiration, and credential revocation behave appropriately.
- Avoid relying on frontend visibility, hidden controls, or client-provided role information as proof of authorization.

Authentication and access-management requirements are detailed in `04-security/identity-and-access-management.md`.

## 7. Passwords, Credentials, and Secrets

Credentials and secrets must be handled securely throughout development and deployment.

Developers must:

- Never store plaintext passwords.
- Use approved password-hashing algorithms and established authentication libraries.
- Never hardcode production credentials, API keys, private keys, or access tokens in source code.
- Store secrets using approved environment configuration or secret-management mechanisms.
- Never commit secrets to source control, including private repositories.
- Avoid exposing secrets in application responses, logs, error messages, screenshots, or documentation.
- Restrict access to secrets according to least privilege.
- Rotate or revoke credentials when exposure is suspected or confirmed.

If a secret is accidentally committed or exposed, deleting it from the latest commit is insufficient. The credential must be treated as compromised and appropriately revoked or rotated, with the exposure assessed.

## 8. Output Encoding and Cross-Site Scripting

Applications that render or return untrusted data must prevent that data from being interpreted as executable content.

Developers must:

- Use framework-supported output escaping.
- Apply context-appropriate encoding for HTML, attributes, URLs, JavaScript, and other output contexts.
- Avoid unsafe HTML rendering mechanisms unless the content has been appropriately sanitized and the use case justified.
- Sanitize rich text or user-generated HTML with a maintained, appropriate sanitization library.
- Avoid constructing executable scripts from untrusted values.
- Apply an appropriate Content Security Policy where required by the application security assessment.

Encoding and sanitization must be appropriate to the output context; one generic sanitization function must not be assumed to protect every context.

## 9. File Uploads and File Processing

Applications that accept, store, or process files must implement controls appropriate to the risk.

Developers must:

- Validate file type and size using server-side checks.
- Avoid trusting filenames, extensions, or client-provided MIME types as proof of file content.
- Generate safe storage names rather than relying on user-supplied paths.
- Prevent directory traversal and unauthorized file access.
- Store uploaded files outside publicly executable locations where practical.
- Restrict file access through appropriate authorization controls.
- Apply malware scanning or additional inspection where the risk warrants it.
- Avoid executing uploaded content.
- Define appropriate retention and deletion behavior.

File-processing components must be reviewed for risks arising from malformed or specially crafted files.

## 10. Error Handling and Logging

Applications must handle errors without disclosing sensitive implementation details or weakening security controls.

Developers must:

- Return appropriate error responses without exposing stack traces, secrets, database details, internal paths, or infrastructure configuration to users.
- Record sufficient diagnostic information for authorized troubleshooting.
- Avoid logging passwords, authentication tokens, private keys, or unnecessary personal or confidential information.
- Use structured and consistent logging where appropriate.
- Ensure security-relevant failures are logged when necessary.
- Avoid suppressing errors in ways that conceal security failures or data corruption.
- Ensure error handling does not accidentally bypass authentication, authorization, or validation.

Detailed logging and monitoring requirements are defined in `07-production-operations/logging-and-observability.md`.

## 11. Cryptography and Sensitive Data

Developers must use established cryptographic libraries and approved mechanisms when protecting sensitive information.

They must:

- Use current, recognized cryptographic algorithms and appropriate configurations.
- Avoid designing proprietary encryption or authentication algorithms.
- Never embed cryptographic keys in source code.
- Protect keys separately from the data they protect.
- Use secure transport mechanisms for sensitive communications.
- Apply password hashing rather than reversible encryption for stored authentication passwords.
- Avoid weak, deprecated, or obsolete cryptographic mechanisms.
- Ensure random values used for security purposes are generated using cryptographically secure random-number generators.

The choice of encryption, retention, and other data-protection controls must follow `04-security/data-protection.md`.

## 12. Dependencies and Third-Party Code

External libraries, frameworks, packages, and code must be evaluated and maintained with security in mind.

Developers must:

- Prefer maintained and reputable dependencies.
- Use official or trusted package registries and repositories.
- Avoid unnecessary dependencies.
- Review dependency permissions, behavior, and relevance.
- Keep dependencies updated according to risk and maintenance requirements.
- Address known vulnerabilities according to the vulnerability-management process.
- Avoid using abandoned or unsupported packages in security-sensitive functionality without documented assessment and approval.
- Review significant dependency changes before introducing them into production systems.

Dependency management and vulnerability remediation requirements are detailed in `04-security/vulnerability-management.md` and `09-maintenance/dependency-management.md`.

## 13. API and Integration Security

Code implementing APIs, webhooks, and external integrations must:

- Authenticate and authorize protected operations.
- Validate request payloads and enforce appropriate limits.
- Prevent unauthorized access to individual resources.
- Avoid exposing internal implementation details or sensitive data in responses.
- Apply rate limiting or abuse protection where appropriate.
- Verify webhook authenticity using appropriate mechanisms.
- Prevent replay or duplicate processing where relevant.
- Use secure transport for sensitive communications.
- Handle external service failures safely.
- Avoid trusting external responses without appropriate validation.

Detailed interface requirements are defined in `03-architecture/api-standards.md`.

## 14. Concurrency, Transactions, and Data Integrity

Security also includes protecting the integrity and consistency of application data.

Developers must:

- Use database transactions where multiple operations must succeed or fail together.
- Enforce critical business rules at the appropriate trusted layer.
- Prevent unauthorized or unintended state transitions.
- Handle concurrent operations safely where they could cause inconsistent results.
- Implement idempotency where duplicate requests or retries could produce harmful effects.
- Validate ownership and permissions before modifying or deleting records.
- Avoid relying solely on frontend restrictions to protect business-critical data.

Database-specific requirements are defined in `03-architecture/database-standards.md`.

## 15. Frontend Security

Frontend code must not be treated as a trusted security boundary.

Developers must:

- Avoid embedding secrets or privileged credentials in client-side bundles.
- Avoid storing sensitive authentication material in insecure client-side storage.
- Prevent unsafe rendering of user-controlled content.
- Use secure communication with backend services.
- Avoid exposing internal information through source maps, debug interfaces, or client-side configuration where inappropriate.
- Ensure security controls are enforced by backend services.
- Apply appropriate browser security mechanisms and policies where relevant.

Frontend behavior may improve usability but must never be the sole enforcement mechanism for access control or other critical security requirements.

## 16. Code Review and Security Verification

Security-sensitive code must receive appropriate review before integration or release.

Reviewers must consider, where relevant:

- Input validation and trust boundaries.
- Authentication and authorization.
- Injection and output-encoding risks.
- Secrets and sensitive data exposure.
- File handling and external integrations.
- Error handling and logging.
- Dependency changes.
- Cryptographic operations.
- Data integrity and transaction behavior.
- Security regression risks.

Automated static analysis, dependency scanning, and security testing should be used where practical and proportionate to system classification.

Security findings must be recorded and tracked. Critical vulnerabilities and unacceptable security risks must block release.

Code review requirements are further defined in `05-quality-assurance/code-review.md`, while security verification requirements are addressed in the relevant security review and vulnerability-management documents.

## 17. Legacy Code and Security Remediation

Existing systems may contain code that does not fully satisfy this standard.

Such systems must be assessed and remediated according to their risk, exposure, and business importance.

- Critical and actively exploitable weaknesses must receive immediate attention and escalation.
- High-risk weaknesses must be prioritized for remediation.
- Lower-risk weaknesses may be addressed through planned maintenance.
- Temporary compensating controls must be documented where direct remediation cannot be completed immediately.
- Material deviations must follow the formal exception-management process where an exception is necessary.

This standard does not require automatic rewriting or restructuring of existing applications. Remediation must prioritize actual security risks rather than stylistic conformity.

## 18. Non-Compliance

Failure to comply with this standard may constitute an engineering governance violation.

Material violations must be reported to the relevant Technical Lead or CTO and may require:

- Corrective code changes.
- Additional security testing.
- Restricted deployment or access.
- Credential revocation or rotation.
- Formal risk assessment.
- An approved exception where permitted.
- Escalation under applicable company procedures or contractual arrangements.

No delivery deadline, business preference, or individual approval may justify knowingly introducing an unacceptable security risk.

## 19. Related Documents

This standard must be read alongside:

- `01-governance/engineering-policy.md`
- `01-governance/engineering-governance.md`
- `01-governance/project-classification.md`
- `01-governance/exception-management.md`
- `02-development-lifecycle/definition-of-done.md`
- `03-architecture/application-structure.md`
- `03-architecture/database-standards.md`
- `03-architecture/api-standards.md`
- `04-security/security-governance.md`
- `04-security/application-security.md`
- `04-security/identity-and-access-management.md`
- `04-security/data-protection.md`
- `04-security/vulnerability-management.md`
- `05-quality-assurance/code-review.md`
- `07-production-operations/logging-and-observability.md`
- `09-maintenance/dependency-management.md`

## 20. Document Control and Approval

This document is maintained in the Durable Impact Engineering repository. Changes must be reviewed and approved by the appropriate authority before becoming effective.

### Revision History

| Version | Date    | Description                    | Status             |
| ------- | ------- | ------------------------------ | ------------------ |
| 1.0     | Pending | Initial secure coding standard | Draft for Approval |

### Approval

| Role                                       | Name    | Approval Date | Status  |
| ------------------------------------------ | ------- | ------------- | ------- |
| Chief Technology Officer                   | Pending | Pending       | Pending |
| Authorized Company Management, if required | Pending | Pending       | Pending |
