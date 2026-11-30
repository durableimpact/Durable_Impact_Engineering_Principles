# Git Workflow

| Document Attribute      | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Document ID**         | DI-DEV-GIT-001                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Title**               | Git Workflow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Document Owner**      | Chief Technology Officer (CTO)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Approving Authority** | Chief Technology Officer (CTO)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Version**             | 1.0                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **Status**              | Draft for Approval                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Classification**      | Internal                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Effective Date**      | Upon formal approval                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **Review Cycle**        | At least annually, and following material changes to the engineering or delivery framework                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Parent Policy**       | `01-governance/engineering-policy.md`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Related Documents**   | `01-governance/engineering-governance.md`, `01-governance/roles-and-responsibilities.md`, `01-governance/project-classification.md`, `01-governance/exception-management.md`, `02-development-lifecycle/definition-of-done.md`, `02-development-lifecycle/release-management.md`, `03-architecture/application-structure.md`, `04-security/secure-coding.md`, `04-security/identity-and-access-management.md`, `05-quality-assurance/code-review.md`, `05-quality-assurance/quality-gates.md`, `05-quality-assurance/test-automation.md`, `06-devops/cicd-standards.md` |

---

## 1. Purpose

This document establishes the version control and Git collaboration standards applicable to software development and related engineering assets at Durable Impact.

Version control is a foundational engineering control. It provides a reliable history of changes, supports collaboration, enables controlled integration, and establishes traceability between source code, configuration, infrastructure, and deployed software.

The objectives of this standard are to:

- Establish consistent repository management practices.
- Protect important source code and configuration from unauthorized or unreviewed changes.
- Promote small, frequent, and controlled code integration.
- Provide traceability between changes, requirements, reviews, and releases.
- Support automated testing and CI/CD.
- Protect intellectual property, credentials, and sensitive information.
- Standardize repository structure and collaboration conventions.
- Provide reusable repository configuration and workflow assets that can be adopted by new projects.
- Reduce the effort required to establish a secure and maintainable development workflow.

The standard is designed to support both small engineering teams and larger collaborative projects without requiring unnecessary branching complexity or administrative overhead.

## 2. Scope

This standard applies to:

- Application source code.
- Frontend and backend codebases.
- APIs, libraries, and shared components.
- Database schemas and migration scripts.
- Infrastructure-as-code and deployment configurations.
- CI/CD pipeline definitions.
- Automated tests and testing utilities.
- Application configuration and non-secret environment templates.
- Technical documentation and engineering standards maintained in version control.
- Scripts and tools used to build, test, package, deploy, and operate software.

It applies to internally developed projects, existing applications brought under Durable Impact's engineering governance, and external contributors working on systems within the organization's responsibility.

The applicable controls must be proportionate to the project's classification, sensitivity, and operational risk.

## 3. Version Control Principles

All version-controlled repositories must follow these principles:

1. **Single source of truth:** Each project must have an identifiable authoritative repository or controlled set of repositories.
2. **Traceability:** Changes must be attributable to an authorized contributor and traceable through the repository history.
3. **Controlled integration:** Changes to protected branches must follow the applicable review and verification requirements.
4. **Small, focused changes:** Changes should be reasonably scoped to improve reviewability, testing, and rollback.
5. **Frequent integration:** Long-lived development branches and large integration batches should be avoided.
6. **Reproducibility:** Build scripts, relevant configuration, dependency definitions, and infrastructure definitions should be version-controlled.
7. **Security:** Repositories must not expose secrets, credentials, or unauthorized sensitive information.
8. **Recoverability:** Important repository data and history must be protected against accidental deletion, corruption, or unauthorized modification.
9. **Maintainability:** Repository structure and conventions must remain understandable and proportionate to the application.
10. **Automation:** Repetitive repository checks and integration controls should be automated where practical.

## 4. Version Control Platform and Repository Management

### 4.1 Git as the standard

Git shall be the default distributed version control system for Durable Impact software projects unless a documented technical or contractual constraint requires an alternative.

Repositories may be hosted on an approved Git platform, provided the platform supports the necessary access control, collaboration, auditability, and integration requirements.

The selection of a hosting platform must consider:

- Access control and identity integration.
- Repository visibility and confidentiality.
- Branch protection and review enforcement.
- CI/CD integration.
- Audit logs and activity traceability.
- Backup, recovery, and export capabilities.
- Availability and operational reliability.
- Licensing and cost.
- Data residency or contractual requirements where applicable.

No specific hosting provider is mandated by this standard.

### 4.2 Repository ownership

Each repository must have:

- A clearly identifiable project or system.
- An accountable technical owner.
- An appropriate access-control model.
- A defined primary branch.
- A documented development and contribution workflow.
- Relevant project documentation.
- Appropriate backup and recovery arrangements.

Repository ownership must remain within Durable Impact's governance and accountability structure, even where external developers or contractors contribute.

### 4.3 Repository visibility

Repository visibility must be selected according to the classification of its contents and the organization's confidentiality requirements.

The following principles apply:

- Private or restricted repositories should be the default for proprietary business applications and internal engineering assets unless public visibility is explicitly approved.
- Public repositories must not contain confidential business information, secrets, private customer data, or restricted operational details.
- Access must be granted only to authorized contributors.
- Repository visibility changes must be controlled and reviewed.
- Publicly accessible code must still follow the applicable security, review, and release requirements.

### 4.4 Repository boundaries

Repository boundaries should reflect meaningful system ownership, deployment boundaries, technology separation, and collaboration needs.

A project may use a monorepo or multiple repositories.

The decision must consider:

- Application architecture.
- Deployment and release independence.
- Shared code and dependencies.
- Access-control requirements.
- Build and test complexity.
- Team ownership and collaboration.
- Infrastructure and operational requirements.

Microservices or separate repositories must not be introduced merely as a repository-management preference.

For small and moderately complex applications, a well-structured single repository is often preferable to unnecessary repository fragmentation.

### 4.5 Repository initialization

New repositories should be created from an approved organization-level template or starter baseline where available.

At minimum, a new application repository should include or establish:

- A `README.md` describing the project and how to run it.
- A suitable `.gitignore`.
- A consistent `.editorconfig`.
- Appropriate `.gitattributes` where file handling requires it.
- A documented primary branch.
- Repository access controls.
- Branch protection or equivalent integration rules.
- A pull request template or equivalent contribution guidance.
- A clear location for application documentation.
- Build and test instructions.
- A mechanism for running applicable quality checks.

Additional files and configuration must be selected according to the technology stack and project requirements.

## 5. Branching Strategy

### 5.1 Default strategy

Durable Impact adopts a trunk-based development approach as the preferred default.

The primary branch is the authoritative integration branch and must represent the latest accepted state of the application.

The default primary branch name shall be:

`main`

Short-lived working branches may be used to isolate changes before integration.

The objective is to keep development close to the primary branch, minimize integration conflicts, and maintain a consistently verifiable codebase.

DORA identifies short-lived branches, frequent integration, and comprehensive automated testing as important capabilities supporting continuous delivery. This supports the adoption of trunk-based practices rather than maintaining multiple long-lived development branches.

### 5.2 Primary branch protection

The `main` branch must be protected through platform-supported branch protection rules, repository rulesets, or equivalent controls.

The baseline protection requirements are:

- Direct pushes must be restricted to authorized emergency or administrative procedures.
- Changes should be integrated through an approved pull request or equivalent controlled review process.
- Required automated checks must pass before integration.
- Required independent code review must be completed.
- Review conversations and blocking findings must be resolved.
- Force pushes and branch deletion must be prohibited under normal operation.
- Bypass permissions must be restricted and monitored.
- Required security and quality checks must not be silently disabled.

Protection settings must reflect the project's classification and delivery model.

### 5.3 Working branches

Working branches should be created from the latest relevant state of `main`.

They must:

- Address a defined change, defect, maintenance task, or technical objective.
- Contain a reasonably focused set of changes.
- Be integrated as soon as the work is sufficiently complete and verified.
- Be synchronized with the primary branch as needed.
- Be deleted after successful integration unless a documented operational reason requires retention.

Branches should ordinarily remain short-lived, ideally no longer than necessary to complete a small unit of work. A branch that remains open for an extended period must be reviewed for opportunities to split or integrate its work incrementally.

### 5.4 Branch naming

Working branches should follow a consistent naming convention.

Recommended format:

`<type>/<short-description>`

Examples:

```text
feature/user-registration
feature/payment-webhook
fix/incorrect-total-calculation
fix/session-expiration
hotfix/authentication-bypass
refactor/database-access
docs/api-documentation
chore/update-dependencies
test/payment-validation
```

Recommended branch types:

| Type        | Purpose                                                   |
| ----------- | --------------------------------------------------------- |
| `feature/`  | New functionality                                         |
| `fix/`      | Defect correction                                         |
| `hotfix/`   | Urgent production correction                              |
| `refactor/` | Internal restructuring without intended functional change |
| `docs/`     | Documentation changes                                     |
| `test/`     | Test-related changes                                      |
| `chore/`    | Maintenance and tooling                                   |
| `build/`    | Build system and dependency configuration                 |
| `ci/`       | CI/CD configuration changes                               |

Branch names must be descriptive, concise, and free of confidential information.

Issue or task identifiers may be included where a project uses a tracking system.

### 5.5 Long-lived branches

Long-lived branches such as `develop`, permanent feature branches, or parallel integration branches should not be introduced by default.

They may be justified where a project has specific release-management, vendor, regulatory, or maintenance constraints.

Any such strategy must be documented and approved by the appropriate technical authority.

Release branches may be used when maintaining multiple supported release lines or when a product's release process requires stabilization independent of ongoing development.

They must not become a substitute for frequent integration into the primary development branch.

## 6. Commit Standards

### 6.1 Commit quality

Commits should represent logical, reviewable units of work.

Each commit should:

- Have a clear and meaningful message.
- Contain only changes relevant to its stated purpose.
- Avoid unrelated formatting, generated files, or temporary artifacts.
- Preserve a coherent and understandable project history.
- Avoid introducing known broken or insecure application states where reasonably preventable.

Commits must not contain credentials, secrets, unauthorized personal information, or unrelated confidential material.

### 6.2 Commit message convention

Durable Impact recommends the Conventional Commits specification as the default commit message format.

Recommended structure:

`<type>[optional scope]: <description>`

Examples:

```text
feat(auth): add password reset workflow
fix(payments): prevent duplicate transaction processing
refactor(api): simplify request validation
docs(architecture): document service boundaries
test(users): cover account activation scenarios
chore(deps): update application dependencies
ci(github): add automated test workflow
```

Common types include:

| Type       | Meaning                        |
| ---------- | ------------------------------ |
| `feat`     | New functionality              |
| `fix`      | Defect correction              |
| `docs`     | Documentation changes          |
| `refactor` | Code restructuring             |
| `test`     | Test changes                   |
| `build`    | Build and dependency changes   |
| `ci`       | Continuous integration changes |
| `chore`    | General maintenance            |
| `perf`     | Performance improvement        |
| `revert`   | Reversal of a previous change  |

Breaking changes should be identified using the applicable Conventional Commits convention.

Commit messages should describe what changed and, where useful, why the change was necessary.

Conventional Commits is a recommended engineering convention, not an external certification requirement.

### 6.3 Commit authorship and identity

Contributors must use identifiable, authorized Git identities.

Shared contributor accounts should not be used for normal development because they weaken accountability and traceability.

Where supported and justified by risk, repositories may require signed commits or verified commit signatures.

Signature verification must not be treated as a replacement for access control, code review, or repository auditability.

## 7. Pull Requests and Change Integration

### 7.1 Pull request requirement

Changes to protected branches must follow the applicable review and integration process.

Pull requests or equivalent platform mechanisms must provide sufficient information for reviewers to understand the change.

A pull request should include:

- A descriptive title.
- The purpose and scope of the change.
- Relevant task or issue references, where available.
- A summary of implementation decisions.
- Testing performed and results.
- Relevant screenshots or other evidence for user-interface changes where useful.
- Security, database, configuration, and deployment implications where applicable.
- Known limitations or unresolved concerns.

The repository should use a standardized pull request template where the hosting platform supports it.

### 7.2 Review requirements

Pull requests must follow `05-quality-assurance/code-review.md`.

The minimum expectations include:

- Review by a qualified person independent of the author.
- Review of implementation correctness and maintainability.
- Appropriate security review for security-sensitive changes.
- Completion of required automated checks.
- Resolution or authorized disposition of blocking review findings.
- Confirmation that the final integrated change corresponds to the reviewed version.

The number and depth of reviews must reflect project classification and change risk.

A contributor must not approve their own change as the required independent review.

### 7.3 Pull request size

Changes should be sufficiently small to support effective review.

Large changes should be divided into smaller, logically related pull requests where practical.

However, changes must not be fragmented in a way that creates unsafe intermediate states, breaks dependencies, or obscures the overall implementation.

When a large change cannot reasonably be divided, the author must provide additional context, design documentation, and verification evidence appropriate to its complexity.

### 7.4 Review resolution

All blocking review comments must be resolved before integration.

Resolution may involve:

- Modifying the implementation.
- Providing additional evidence.
- Clarifying the design.
- Recording an accepted technical decision.
- Escalating a disagreement to the appropriate technical authority.

A reviewer should not mark a blocking concern as resolved solely because the author acknowledges it.

### 7.5 Merge methods

The repository owner or Technical Lead must select a consistent merge strategy.

Acceptable approaches include:

- Squash merging for a clean primary-branch history.
- Merge commits where preserving the full branch history is useful.
- Rebase-based integration where repository policy and team experience support it.

The selected approach must preserve the necessary traceability and must not bypass required review or quality controls.

A repository should avoid mixing merge strategies without a clear reason.

### 7.6 Post-merge verification

Required CI checks should run against the integrated result where practical.

A successful pull request validation does not eliminate the need to verify the resulting primary branch, particularly where integration or merge behavior may affect the final result.

The primary branch should remain in a buildable and testable state.

If an integration breaks the primary branch, the responsible team must prioritize restoration through correction or reversion.

## 8. Release and Tag Management

### 8.1 Relationship with release management

Git tags and repository releases support version identification and traceability.

The formal release lifecycle, authorization, deployment, and recovery requirements are defined in `02-development-lifecycle/release-management.md`.

A Git tag does not independently authorize production deployment.

### 8.2 Version identification

Where appropriate, projects should use Semantic Versioning:

`MAJOR.MINOR.PATCH`

The meanings are:

- **MAJOR:** Incompatible changes to the public interface or compatibility contract.
- **MINOR:** Backward-compatible functionality.
- **PATCH:** Backward-compatible defect corrections.

Projects may use a different versioning scheme where justified by their delivery model or external requirements. The selected scheme must be documented.

### 8.3 Release tags

Release tags must:

- Identify the exact source revision associated with a release.
- Follow the project's documented naming and versioning convention.
- Not be reused to identify different source revisions.
- Be created only through an authorized release process.
- Be protected against unauthorized modification or deletion where the platform supports it.

Signed tags may be required for critical systems or where release integrity requirements justify them.

### 8.4 Release records

Release records should identify:

- Release version or identifier.
- Source commit or revision.
- Included changes.
- Relevant build artifact.
- Deployment environment.
- Release authorization.
- Deployment outcome.
- Relevant verification evidence.

The level of detail must reflect the project's classification and operational requirements.

## 9. Emergency Changes and Hotfixes

Emergency changes may require expedited handling to restore service, address active security threats, or prevent material harm.

The following principles apply:

- Emergency changes must be limited to the necessary scope.
- The source revision and contributor must remain traceable.
- Appropriate review and testing must be performed to the extent reasonably possible before deployment.
- The applicable emergency release authorization must be obtained.
- The change must be integrated into the authoritative primary branch.
- Any temporary branch or release-specific correction must not remain inconsistent with the primary development line.
- Retrospective review and deferred verification must be completed and documented.
- Any remaining risk or corrective action must be tracked.

Emergency changes are governed by `02-development-lifecycle/release-management.md`.

Emergency status does not authorize arbitrary changes to repository permissions, permanent bypass of branch protection, or removal of audit evidence.

## 10. Repository Security

### 10.1 Access control

Repository access must follow least privilege.

Access permissions should be assigned according to contributor responsibilities.

Typical permission categories include:

- Read access.
- Write access.
- Review or triage permissions.
- Administrative access.

Administrative privileges must be restricted to authorized personnel.

Access must be reviewed when personnel change roles, leave a project, or cease contributing.

### 10.2 Authentication

Repository hosting accounts must use the organization's approved identity and authentication controls.

Multi-factor authentication should be required for accounts with access to private repositories, administrative functions, and sensitive engineering assets, subject to platform capabilities and the organization's identity and access management requirements.

Shared accounts and shared personal access tokens must not be used as substitutes for individual contributor identities.

### 10.3 Secrets and credentials

Secrets must never be committed to source control.

Examples include:

- API keys.
- Database passwords.
- Cloud credentials.
- Private cryptographic keys.
- Access tokens.
- Signing keys.
- Session secrets.
- Production configuration containing credentials.

Applications must use approved secret-management and environment-configuration mechanisms.

Where a secret is committed accidentally:

1. Treat it as potentially compromised.
2. Revoke or rotate the affected credential.
3. Assess potential unauthorized access or misuse.
4. Remove the exposed secret from the repository history where appropriate.
5. Review affected logs and systems.
6. Record and address the incident under the relevant security procedures.

Removing a secret from the latest commit does not make an exposed credential safe. Repository history, forks, caches, and clones may retain the original value.

### 10.4 Sensitive data

Repositories must not contain production personal data, confidential customer records, or restricted business information unless explicitly authorized and protected under the applicable data-protection requirements.

Test fixtures and sample data should use synthetic or appropriately anonymized information.

### 10.5 Automated repository security

Where supported and proportionate, repositories should enable:

- Secret scanning.
- Dependency vulnerability alerts.
- Dependency review for relevant changes.
- Code scanning or static analysis.
- Automated checks for unsafe repository configuration.
- Audit logging for repository administration and access changes.

Security tooling and findings must be managed under the applicable security and vulnerability-management standards.

### 10.6 Third-party contributors

External contributors must receive only the repository permissions necessary for their assigned work.

Contracts, statements of work, or technical specifications must establish applicable confidentiality, intellectual property, security, and repository access requirements.

External contributors must not receive unrestricted administrative access without an approved justification.

## 11. Version Control Beyond Application Source Code

Version control should cover the engineering assets necessary to understand, reproduce, verify, and maintain an application.

Where appropriate, repositories should include:

- Application source code.
- Automated tests.
- Dependency manifests and lockfiles.
- Database schema definitions and migrations.
- Build scripts.
- CI/CD workflow definitions.
- Infrastructure-as-code.
- Container definitions.
- Deployment manifests.
- Environment configuration templates.
- Operational scripts.
- Architecture and technical documentation.
- Relevant project configuration.

Sensitive runtime values and secrets must remain outside version control.

Generated files, compiled artifacts, caches, temporary files, and environment-specific outputs should generally be excluded unless a documented requirement justifies their inclusion.

Large binary assets should be managed using appropriate artifact or large-file storage mechanisms rather than unnecessarily expanding repository history.

## 12. Repository Configuration and Reusable Baseline

### 12.1 Standard repository baseline

Durable Impact should maintain a reusable repository baseline that can be adopted when initializing new software projects.

The baseline should provide preconfigured repository conventions and collaboration controls rather than requiring each project to recreate them.

The baseline should include, as applicable:

| Asset                                    | Purpose                                                                                      |
| ---------------------------------------- | -------------------------------------------------------------------------------------------- |
| `README.md` template                     | Project overview, prerequisites, setup, execution, and contribution instructions             |
| `.gitignore` templates                   | Exclude generated files, local configuration, secrets, dependencies, and temporary artifacts |
| `.editorconfig`                          | Standardize basic editor behavior and formatting conventions                                 |
| `.gitattributes`                         | Define consistent file handling, line endings, and binary-file treatment                     |
| `CONTRIBUTING.md`                        | Explain branch, commit, pull request, and review expectations                                |
| Pull request template                    | Standardize change descriptions, testing evidence, and review information                    |
| Issue templates                          | Improve consistency of bug reports and technical work requests where supported               |
| `CODEOWNERS` or equivalent               | Identify ownership and route reviews for important repository areas                          |
| Branch protection configuration guidance | Establish required integration and repository safeguards                                     |
| Commit convention guidance               | Standardize commit messages and change history                                               |
| Repository security configuration        | Establish appropriate secret detection and dependency security controls                      |
| Documentation structure                  | Provide consistent locations for architecture, operations, and development documentation     |

Platform-specific files may be provided where the organization has adopted a particular hosting platform. Equivalent controls must be documented for other platforms.

### 12.2 Technology-specific templates

The repository baseline should support technology-specific variants where appropriate.

Examples include:

- Node.js and React applications.
- Express.js backend applications.
- Python applications and APIs.
- Java and Spring applications.
- .NET applications.
- Mobile applications.
- Containerized applications.
- Infrastructure-as-code repositories.

Technology-specific templates should provide suitable `.gitignore` rules, project documentation, build and test conventions, and relevant configuration without imposing unnecessary frameworks or dependencies.

A template must not assume that every application uses the same runtime, database, hosting provider, package manager, or deployment model.

### 12.3 Reusable implementation assets

Repository templates are the first layer of a broader reusable DevOps foundation.

The DevOps framework should progressively provide reusable, version-controlled assets for:

- CI workflows.
- Build and test pipelines.
- Security scanning.
- Dependency and secret checks.
- Container build and validation.
- Environment configuration.
- Deployment workflows.
- Infrastructure provisioning.
- Monitoring and operational integration.

These assets should be centrally maintained, documented, versioned, and tested before being recommended for adoption across projects.

Where practical, application repositories should consume reusable workflow components or approved templates instead of duplicating pipeline logic.

### 12.4 Template adoption and maintenance

Reusable repository templates must:

- Have an identifiable owner.
- Be version-controlled.
- Be reviewed and tested before release.
- Document prerequisites and supported technologies.
- Identify configurable values and environment-specific assumptions.
- Avoid embedded credentials and sensitive configuration.
- Provide a clear adoption procedure.
- Be updated when security or engineering requirements change.

Projects may adapt templates to their needs, provided the resulting implementation continues to satisfy applicable mandatory standards.

The existence of a template does not automatically establish compliance. Projects remain responsible for validating their adopted configuration.

## 13. Backup, Recovery, and Repository Continuity

Repositories are important engineering and business assets and must be protected against loss or unauthorized modification.

Appropriate measures must include:

- Use of approved repository hosting services.
- Protection of administrative access.
- Backup or recoverability arrangements appropriate to project criticality.
- Retention of important release and source history.
- Periodic assessment of repository recovery capability.
- Preservation of necessary access to source code and engineering assets if a hosting provider becomes unavailable.

For critical systems, repository recovery arrangements should be included in the relevant continuity and disaster recovery planning.

A hosting provider's availability or replication mechanism must not automatically be treated as sufficient backup assurance.

## 14. Responsibilities

Responsibilities follow `01-governance/roles-and-responsibilities.md`.

### 14.1 CTO

The CTO:

- Owns this standard.
- Approves material changes to organization-wide Git workflow requirements.
- Establishes repository governance expectations.
- Resolves material repository and access-control concerns.
- Approves justified deviations within the established authority model.

### 14.2 Technical Lead or Repository Owner

The Technical Lead or designated repository owner:

- Establishes the repository's primary branch and workflow.
- Configures appropriate repository protections.
- Maintains contributor access and ownership information.
- Ensures required reviews and checks are enforced.
- Maintains repository documentation and conventions.
- Ensures repository configuration remains consistent with applicable standards.
- Coordinates adoption of approved reusable templates.

### 14.3 Developers and Contributors

Contributors:

- Use authorized repository accounts.
- Follow branch and commit conventions.
- Submit reviewable changes.
- Provide relevant testing and implementation evidence.
- Protect credentials and sensitive information.
- Address review findings.
- Avoid unauthorized changes to protected branches and repository controls.

### 14.4 DevOps or Infrastructure Owner

Where assigned, the DevOps or Infrastructure Owner:

- Supports repository integration with CI/CD.
- Maintains reusable automation and configuration assets within their responsibility.
- Supports repository security and recovery controls.
- Reviews changes to deployment and infrastructure-related repository configuration.

## 15. Compliance and Exceptions

All repositories within scope must comply with this standard and the applicable engineering, security, and release-management requirements.

Examples of non-compliance include:

- Unreviewed changes to protected branches.
- Unauthorized access or administrative privileges.
- Committing secrets or sensitive information.
- Bypassing mandatory quality checks.
- Uncontrolled changes to CI/CD or repository security configuration.
- Failure to maintain sufficient traceability for critical releases.
- Unauthorized deletion or alteration of release history.

Where a mandatory requirement cannot be met, the deviation must follow `01-governance/exception-management.md`.

Exceptions must be documented, approved by the appropriate authority, and time-bound.

## 16. Review and Continuous Improvement

The CTO is responsible for maintaining this standard.

It must be reviewed:

- At least annually.
- Following material changes to source control or repository hosting capabilities.
- Following significant security incidents involving repositories or source code.
- When delivery experience identifies recurring workflow or integration problems.
- When reusable repository templates or DevOps practices materially change.

The organization should use lessons from code review, deployment failures, security incidents, and developer experience to improve repository practices.

The objective is to maintain a secure, consistent, and efficient workflow without introducing unnecessary process complexity.

## 17. References

The following publications and guidance inform this standard. Their inclusion does not imply formal adoption, certification, or compliance with every provision.

### Engineering and delivery guidance

- **DORA — Trunk-Based Development.** Provides guidance on short-lived branches, frequent integration, small changes, and maintaining a consistently verifiable primary branch.
- **DORA — Version Control.** Provides guidance on maintaining source code, configuration, deployment scripts, infrastructure definitions, and other delivery assets in version control.
- **DORA — Continuous Delivery.** Identifies version control, automated testing, deployment automation, and related engineering capabilities that support reliable software delivery.

### Secure software development

- **NIST SP 800-218, Version 1.1 — Secure Software Development Framework (SSDF).** Provides secure software development practices, including source integrity, protection of software assets, and controlled development activities.

### Platform implementation guidance

- **Git documentation.** Provides authoritative technical guidance for Git version control operations.
- **GitHub documentation on protected branches, rulesets, and pull request standardization.** Provides implementation examples for enforcing review, status checks, ownership, and repository contribution conventions. Equivalent platform features may be used where another hosting provider is selected.

The applicable editions and adoption status of external references must be maintained in `01-governance/standards-register.md`.

---

## 18. Approval

This document is a draft and does not become an authoritative mandatory standard until formally approved.

| Approval Role            | Name            | Decision | Date    |
| ------------------------ | --------------- | -------- | ------- |
| Chief Technology Officer | To be completed | Pending  | Pending |

**Document status:** Draft for Approval
