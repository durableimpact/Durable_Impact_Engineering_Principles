# API Standards

**Document ID:** DI-ARCH-API-001  
**Document Owner:** Chief Technology Officer (CTO)  
**Approving Authority:** CTO  
**Version:** 1.0  
**Status:** Draft for Approval  
**Classification:** Internal  
**Review Cycle:** Annual, or following a material change to API architecture or integration requirements  
**Parent Documents:** Engineering Policy; Engineering Governance; Architecture Principles

---

## 1. Purpose

This document establishes the minimum standards for designing, developing, securing, documenting, and maintaining application programming interfaces (APIs) at Durable Impact SARL.

Its objectives are to ensure that APIs are consistent, secure, predictable, maintainable, and suitable for reliable communication between applications, services, and external systems.

## 2. Scope

These standards apply to:

- Public and private APIs.
- Internal application interfaces and service-to-service communication.
- REST, GraphQL, RPC, and other API styles where applicable.
- APIs provided by or consumed by Durable Impact applications.
- Webhooks and externally triggered integration endpoints.
- APIs developed or maintained by contractors and third-party providers under Durable Impact's responsibility.

Requirements must be applied proportionately to the API's exposure, data sensitivity, system classification, and business importance.

## 3. API Design Principles

All APIs must follow these principles:

1. **Consistency:** Similar operations must follow consistent naming, request, response, and error conventions.
2. **Clarity:** Endpoints and contracts must communicate their purpose and expected behavior.
3. **Security:** Authentication, authorization, validation, and data protection must be considered from the design stage.
4. **Predictability:** Consumers must be able to understand expected outcomes, status codes, and failure behavior.
5. **Backward compatibility:** Changes must avoid unnecessarily breaking existing consumers.
6. **Efficiency:** APIs should expose only the data and operations necessary for their intended use.
7. **Documentation:** API contracts and relevant operational requirements must be documented and maintained.

API design must reflect actual application requirements rather than introduce unnecessary endpoints, abstractions, or complexity.

## 4. API Architecture and Contracts

### 4.1 Interface Definition

Every API must have a clearly defined purpose and ownership.

Its design must identify, as applicable:

- Intended consumers.
- Supported operations.
- Request and response formats.
- Authentication and authorization requirements.
- Data exposed or modified.
- Expected error conditions.
- Dependencies and external integrations.
- Performance and availability expectations.

API contracts must be sufficiently precise to allow implementation, testing, and integration without relying on undocumented assumptions.

### 4.2 API Style Selection

The API style must be selected according to application and integration requirements.

- REST is generally suitable for resource-oriented HTTP interfaces.
- GraphQL may be appropriate where consumers require flexible data selection across related resources.
- RPC or equivalent interfaces may be appropriate for operation-oriented communication.
- Event-driven interfaces and webhooks may be appropriate for asynchronous notifications and integrations.

The choice must consider complexity, security, performance, interoperability, team capability, and long-term maintenance.

### 4.3 Contract Consistency

Related endpoints must use consistent conventions for:

- Resource naming.
- Request and response structures.
- Data types and formats.
- Pagination and filtering.
- Error responses.
- Authentication and authorization behavior.

Inconsistent conventions must be avoided unless a documented technical or compatibility reason justifies them.

## 5. REST API Conventions

Where REST is used, the following conventions should apply.

### 5.1 Resource Naming

- Use nouns to identify resources rather than action-oriented endpoint names.
- Prefer plural resource names where appropriate.
- Use consistent casing and URL structure.
- Represent relationships clearly.
- Avoid unnecessarily deep or complex resource paths.

Example:

`GET /api/v1/users`

`GET /api/v1/users/{userId}`

`POST /api/v1/users`

`PATCH /api/v1/users/{userId}`

`DELETE /api/v1/users/{userId}`

Action-oriented endpoints may be used where an operation does not naturally map to standard resource behavior.

### 5.2 HTTP Methods

HTTP methods must reflect the intended operation.

| Method | Intended use                                                     |
| ------ | ---------------------------------------------------------------- |
| GET    | Retrieve a resource or collection without changing server state. |
| POST   | Create a resource or initiate an operation.                      |
| PUT    | Replace a resource or its complete representation.               |
| PATCH  | Partially update a resource.                                     |
| DELETE | Remove or deactivate a resource according to the API contract.   |

Methods must be used consistently with their expected HTTP semantics.

A GET request must not trigger an operation that modifies application or business state.

### 5.3 HTTP Status Codes

APIs must return appropriate HTTP status codes.

Common examples include:

| Status          | Meaning                                                                  |
| --------------- | ------------------------------------------------------------------------ |
| 200             | Request completed successfully.                                          |
| 201             | Resource created successfully.                                           |
| 202             | Request accepted for asynchronous processing.                            |
| 204             | Request completed successfully with no response body.                    |
| 400             | Request is invalid or malformed.                                         |
| 401             | Authentication is required or invalid.                                   |
| 403             | Authenticated caller is not authorized.                                  |
| 404             | Requested resource or endpoint was not found.                            |
| 409             | Request conflicts with current resource or business state.               |
| 422             | Request is understood but fails applicable validation or business rules. |
| 429             | Rate limit exceeded.                                                     |
| 500             | Unexpected internal server error.                                        |
| 502 / 503 / 504 | Relevant upstream, availability, or gateway failure.                     |

The selected status code must accurately reflect the outcome. APIs must not return success codes for failed operations.

## 6. Request Validation and Data Handling

All incoming requests must be validated at the API boundary.

Validation should cover, as applicable:

- Required and optional fields.
- Data types and formats.
- Length and size restrictions.
- Allowed values and ranges.
- Identifier formats.
- Resource existence.
- Business-rule constraints.
- File type and upload size.
- Content type and payload structure.

Untrusted input must never be assumed valid simply because it originates from an authenticated user or another internal application.

APIs must reject invalid or unauthorized operations safely and consistently.

### 6.1 Mass Assignment and Field-Level Control

APIs must explicitly control which fields a consumer is allowed to create or modify.

- Sensitive internal fields must not be writable through unrestricted request binding.
- Ownership, roles, permissions, balances, and privileged status must not be trusted from unverified client input.
- Response fields must be limited to information the consumer is authorized to receive.
- Internal database models should not automatically become public API contracts.

### 6.2 Request Size and Content Types

APIs must define reasonable request-size limits.

- Supported content types must be explicit.
- Unsupported media types must be rejected appropriately.
- File uploads must be validated and protected.
- Excessively large or malformed payloads must not be allowed to exhaust application resources.

## 7. Authentication and Authorization

### 7.1 Authentication

Protected APIs must authenticate callers through an appropriate mechanism.

Depending on the use case, mechanisms may include:

- Secure session-based authentication.
- OAuth 2.0 and OpenID Connect.
- Secure token-based authentication.
- API keys for appropriately limited machine-to-machine use.
- Other approved enterprise or service authentication mechanisms.

Authentication mechanisms must be selected according to exposure, consumer type, sensitivity, and risk.

API keys must not be treated as a complete substitute for user authentication and authorization where individual identity and permissions are required.

### 7.2 Authorization

Authentication alone does not grant access to all API operations or resources.

APIs must enforce authorization on the server side.

- Permissions must be checked for every protected operation.
- Access to individual resources must be verified.
- Role and ownership restrictions must be enforced.
- Privileged operations must require appropriate authorization.
- Authorization decisions must not depend solely on frontend controls or client-supplied identifiers.

Where applicable, authorization should follow least-privilege principles and deny access by default.

### 7.3 Credential and Token Protection

- Credentials, API keys, and tokens must not be exposed in URLs or application logs.
- Secrets must not be committed to source control.
- Tokens must have appropriate lifetimes and revocation arrangements.
- Authentication failures must be handled without exposing sensitive implementation details.
- Production API communication must use HTTPS.

Detailed identity and access requirements are defined in the Security documentation directory.

## 8. Response Standards

API responses must be predictable and contain only the information required by the consumer.

### 8.1 Response Structure

Where a consistent JSON response envelope is appropriate, APIs may use a structure such as:

```json
{
  "data": {
    "id": "123",
    "name": "Example"
  },
  "meta": {}
}
```

For errors:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The submitted data is invalid.",
    "details": []
  }
}
```

These are illustrative structures, not mandatory universal formats. The selected response contract must remain consistent within the API.

### 8.2 Sensitive Information

Responses must not expose:

- Passwords or password hashes.
- Authentication secrets or private tokens.
- Internal infrastructure details that could facilitate attacks.
- Sensitive personal or financial information without authorization.
- Internal stack traces or unnecessary database errors.

Responses must expose only the fields required and authorized for the consumer.

### 8.3 Dates, Times, and Numeric Values

APIs must use consistent and documented representations for dates, timestamps, currencies, and numeric values.

- Timestamps should use an unambiguous standardized format, preferably ISO 8601.
- Time-zone assumptions must be explicit.
- Monetary values must preserve appropriate precision and identify their currency.
- Numeric values must not be represented inconsistently across related endpoints.

## 9. Error Handling

APIs must handle failures consistently and safely.

- Errors must return appropriate status codes and structured responses.
- Validation failures must identify the relevant issue without exposing sensitive information.
- Unexpected exceptions must be handled centrally or through an equivalent consistent mechanism.
- Internal stack traces and infrastructure details must not be returned to public consumers.
- Errors must be logged with sufficient context for authorized investigation.
- Sensitive values must not be included unnecessarily in error messages or logs.

Consumers must be able to distinguish validation errors, authorization failures, missing resources, conflicts, and unexpected server failures.

## 10. Pagination, Filtering, and Sorting

Collection endpoints must account for potentially large result sets.

Where applicable:

- Pagination must use a documented and consistent mechanism.
- Reasonable default and maximum page sizes should be defined.
- Filtering parameters must have clear meanings.
- Sorting fields and directions must be explicitly supported.
- Invalid pagination or filtering parameters must be handled predictably.

APIs must avoid returning unbounded datasets where this could create performance, availability, or data-exposure risks.

## 11. API Versioning and Compatibility

APIs must have a controlled approach to managing changes.

### 11.1 Versioning

Externally consumed or independently maintained APIs must use an explicit versioning strategy.

For versioned REST APIs, URI versioning may be used, for example:

`/api/v1/users`

The selected strategy must be documented and applied consistently.

### 11.2 Backward-Compatible Changes

Where practical, changes should preserve existing consumer behavior.

Examples of generally compatible changes include:

- Adding optional response fields.
- Adding new endpoints.
- Adding optional request parameters with safe defaults.
- Improving internal implementation without changing the contract.

Changes that remove fields, alter existing semantics, change required inputs, or modify response behavior may be breaking changes.

### 11.3 Breaking Changes and Deprecation

Breaking changes must be controlled.

- Assess affected consumers before implementation.
- Introduce a new API version where necessary.
- Communicate material changes to affected consumers.
- Define migration guidance and reasonable transition periods.
- Avoid removing a supported version without appropriate review and communication.

Where an API is exclusively internal and all consumers are controlled by the same team, coordinated changes may be appropriate, provided dependencies are identified and compatibility is verified.

## 12. Rate Limiting and Abuse Protection

APIs exposed to users, external integrations, or public networks must implement appropriate protections against excessive or abusive requests.

Depending on risk, controls may include:

- Rate limits per user, client, token, or IP address.
- Request throttling.
- Payload and upload limits.
- Abuse detection.
- Restrictions on expensive operations.
- Temporary blocking or additional verification where justified.

Rate limits must reflect the sensitivity and expected usage of the API.

When a rate limit is exceeded, the API should return HTTP 429 and provide useful retry information where appropriate.

Rate limiting must not be treated as a substitute for authentication, authorization, or secure application design.

## 13. Performance and Reliability

API design must account for performance and failure behavior.

- Avoid unnecessary database queries and excessive response payloads.
- Set appropriate timeouts for external dependencies.
- Handle upstream failures without uncontrolled propagation.
- Use asynchronous processing for operations that cannot reasonably complete within normal request-response limits.
- Consider caching only where data freshness and access restrictions permit it.
- Ensure retries do not create duplicate business operations.

Critical APIs must have appropriate monitoring and availability expectations.

## 14. Webhooks and Asynchronous Integrations

Webhook endpoints and asynchronous integration mechanisms must be designed to handle unreliable delivery and repeated events.

Where applicable:

- Verify event authenticity using approved signature or authentication mechanisms.
- Validate incoming payloads.
- Prevent unauthorized or replayed requests.
- Handle duplicate delivery through idempotent processing.
- Acknowledge events according to the provider's delivery requirements.
- Avoid performing lengthy operations synchronously when asynchronous processing is more reliable.
- Record relevant event outcomes for troubleshooting.

The system must account for delayed, duplicated, out-of-order, and failed event delivery where these conditions are possible.

## 15. API Documentation

Every API must have documentation proportionate to its exposure, complexity, and importance.

Documentation should identify:

- API purpose and ownership.
- Base URL and supported versions.
- Available endpoints or operations.
- Request and response formats.
- Authentication and authorization requirements.
- Validation rules.
- Status codes and error structures.
- Pagination, filtering, and rate-limit behavior.
- Relevant examples and integration requirements.
- Deprecation or compatibility considerations.

OpenAPI may be used for HTTP-based APIs where appropriate. Other API technologies must use suitable contract or schema documentation.

Documentation must be updated when material API behavior or contracts change.

## 16. API Testing and Review

APIs must be tested according to their functionality, exposure, and system classification.

Testing should cover relevant areas such as:

- Expected successful operations.
- Invalid and malformed requests.
- Authentication and authorization.
- Resource ownership and access restrictions.
- Data validation and integrity.
- Error handling.
- Duplicate and repeated requests.
- Rate limiting.
- Integration failures.
- Backward compatibility where applicable.

Security testing must consider common API vulnerabilities, including broken object-level authorization, broken authentication, excessive data exposure, unrestricted resource consumption, and unsafe integration behavior.

API changes must undergo the applicable code review, security review, and release approval processes.

## 17. Third-Party API Consumption

External APIs must be assessed before being integrated into production systems.

The assessment should consider:

- Provider reliability and availability.
- Authentication and credential requirements.
- Data handling and privacy implications.
- Rate limits and usage restrictions.
- Versioning and deprecation policies.
- Error and retry behavior.
- Security and contractual obligations.
- Dependency and replacement risks.

External API failures must be handled so that they do not unnecessarily compromise the stability or integrity of Durable Impact applications.

## 18. Review and Compliance

Technical Leads are responsible for ensuring that APIs under their supervision comply with these standards.

The CTO may require additional controls for public-facing, sensitive, or critical APIs.

Material deviations must follow the formal exception-management process.

APIs that expose unauthorized data, bypass required access controls, or introduce unacceptable security or operational risks must not be approved for production use until the issues are appropriately resolved.

## 19. Related Documents

This document must be read alongside:

- `01-governance/engineering-policy.md`
- `01-governance/project-classification.md`
- `01-governance/exception-management.md`
- `02-development-lifecycle/requirements-engineering.md`
- `02-development-lifecycle/architecture-approval.md`
- `02-development-lifecycle/release-management.md`
- `03-architecture/architecture-principles.md`
- `03-architecture/application-structure.md`
- `03-architecture/database-standards.md`
- `03-architecture/adr-template.md`
- `04-security/application-security.md`
- `04-security/identity-and-access-management.md`
- `04-security/secure-coding.md`
- `04-security/data-protection.md`
- `05-quality-assurance/testing-policy.md`
- `08-documentation/api-documentation.md`

## 20. Document Review and Approval

The CTO is responsible for maintaining this document and ensuring that it remains aligned with Durable Impact's engineering, security, and integration requirements.

Changes must follow the organization's document-control and approval process.

### Revision History

| Version | Date | Description   | Status             |
| ------- | ---- | ------------- | ------------------ |
| 1.0     | TBD  | Initial draft | Draft for Approval |
