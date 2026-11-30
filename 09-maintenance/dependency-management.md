# Dependency Management Standard

| Field                   | Value                                                                                                                                                                                                                                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Document ID**         | DI-MNT-DEP-001                                                                                                                                                                                                                                                                                                     |
| **Title**               | Dependency Management Standard                                                                                                                                                                                                                                                                                     |
| **Document Owner**      | Chief Technology Officer (CTO)                                                                                                                                                                                                                                                                                     |
| **Approving Authority** | CTO                                                                                                                                                                                                                                                                                                                |
| **Version**             | 1.0                                                                                                                                                                                                                                                                                                                |
| **Status**              | Draft for Approval                                                                                                                                                                                                                                                                                                 |
| **Classification**      | Internal                                                                                                                                                                                                                                                                                                           |
| **Effective Date**      | Upon formal approval                                                                                                                                                                                                                                                                                               |
| **Review Cycle**        | At least annually, and following material changes                                                                                                                                                                                                                                                                  |
| **Parent Policy**       | Engineering Policy                                                                                                                                                                                                                                                                                                 |
| **Related Documents**   | Engineering Governance, Project Classification, Architecture Principles, Application Structure, Secure Coding, Application Security, Infrastructure Security, Vulnerability Management, Testing Policy, Code Review, Git Workflow, CI/CD Standards, Maintenance Policy, Technical Debt Management, Data Protection |

---

## 1. Purpose

This standard establishes requirements for selecting, evaluating, introducing, tracking, updating, securing, and removing software dependencies used in systems developed, maintained, acquired, or operated by Durable Impact.

Modern applications rely on external software components, including open-source packages, commercial libraries, frameworks, runtime environments, container images, build tools, plugins, and managed services.

These dependencies can introduce risks that are not fully controlled by the application development team.

Examples include:

- Known or undisclosed security vulnerabilities.
- Malicious or compromised packages.
- Abandoned or unsupported software.
- Incompatible or unstable updates.
- License restrictions and intellectual property concerns.
- Unreliable or compromised distribution infrastructure.
- Uncontrolled transitive dependencies.
- Dependency confusion and package substitution attacks.
- Supply-chain compromises affecting development or build environments.
- Vendor lock-in and unexpected maintenance costs.

The objectives of this standard are to:

- Establish controlled dependency selection and adoption.
- Maintain visibility into software components used by applications.
- Reduce exposure to vulnerable, malicious, unsupported, or unsuitable dependencies.
- Establish consistent dependency inventory and monitoring practices.
- Manage open-source and commercial software licensing obligations.
- Integrate dependency security into development and CI/CD.
- Improve software supply-chain integrity and traceability.
- Enable timely and controlled dependency updates.
- Provide reusable dependency management infrastructure that can be incorporated into projects.

## 2. Scope

This standard applies to dependencies used throughout the software lifecycle, including development, build, test, deployment, and production operation.

It covers:

### 2.1 Application dependencies

- Open-source libraries and packages.
- Commercial software libraries and SDKs.
- Frameworks and plugins.
- Frontend and backend packages.
- Direct and transitive dependencies.
- Runtime libraries and modules.
- Development and testing dependencies.

### 2.2 Build and delivery dependencies

- Build tools and compilers.
- Package managers.
- Build plugins and extensions.
- CI/CD actions, plugins, and reusable workflows.
- Container base images.
- Build containers and toolchains.
- Deployment utilities and scripts.
- Infrastructure-as-Code providers and modules.

### 2.3 Infrastructure and platform dependencies

- Operating system packages.
- Runtime environments.
- Database engines and drivers.
- Container images.
- Server and platform components.
- External APIs and managed software services.
- Third-party services that are material to application functionality or operations.

### 2.4 External and acquired software

The standard applies to third-party software where Durable Impact has responsibility for selecting, maintaining, integrating, securing, or operating the relevant component.

Where software is externally controlled, requirements shall be applied according to contractual rights, technical visibility, and actual control.

## 3. Dependency Management Principles

All dependency management activities shall follow these principles.

### 3.1 Explicit dependency ownership

Every material dependency must have an identifiable purpose and an accountable system or technical owner.

Dependencies must not be introduced without understanding why they are needed and what functionality they provide.

### 3.2 Minimize unnecessary dependencies

Teams should prefer the smallest reasonable dependency footprint.

A dependency should not be introduced merely because it is convenient when existing platform capabilities or simpler internal implementations are sufficient.

However, avoiding dependencies must not result in unnecessary custom implementations of complex, security-sensitive, or well-established functionality.

### 3.3 Trust and provenance

Dependencies must be obtained from appropriate and verifiable sources.

Teams should consider the publisher, distribution channel, integrity information, maintenance history, and trustworthiness of the component.

### 3.4 Lifecycle awareness

Dependencies must be evaluated throughout their lifecycle, including support status, release activity, compatibility, security updates, and retirement.

### 3.5 Reproducibility and traceability

The dependency versions used to build and release an application must be sufficiently controlled to support reliable builds, investigation, and recovery.

### 3.6 Continuous monitoring

Dependency risks may emerge after adoption. Initial approval does not constitute permanent approval.

Dependencies must be reassessed when material security, licensing, maintenance, compatibility, or supply-chain concerns arise.

### 3.7 Risk-based controls

The depth of dependency assessment and monitoring shall reflect system classification, dependency privileges, exposure, business criticality, and the consequences of compromise.

## 4. Dependency Identification and Inventory

Durable Impact shall maintain sufficient visibility into dependencies used by its software systems.

### 4.1 Direct and transitive dependencies

A **direct dependency** is explicitly declared by the application or project.

A **transitive dependency** is introduced indirectly through another dependency.

Both may affect application security, functionality, licensing, and operational behavior.

Teams must not assume that reviewing only explicitly declared packages provides adequate visibility.

### 4.2 Dependency inventory

Each maintained system should have a dependency inventory appropriate to its classification and technical complexity.

The inventory should identify, where available:

- Component or package name.
- Version or version range.
- Package ecosystem.
- Direct or transitive status.
- Source repository or distribution registry.
- Publisher or maintainer.
- License information.
- Component purpose and usage.
- Support and maintenance status.
- Known vulnerabilities.
- Relevant system or application.
- Dependency owner or responsible team.
- Update or replacement considerations.

The inventory should include relevant build-time and runtime components, not only application libraries.

### 4.3 Dependency manifests and lockfiles

Projects using package managers should maintain the relevant dependency manifests and lockfiles where supported and appropriate.

These files should:

- Be version-controlled.
- Reflect the intended dependency state.
- Support reproducible or sufficiently deterministic dependency resolution.
- Be updated through reviewed changes.
- Avoid unverified manual alterations.
- Be consistent with the package manager and project configuration.

Lockfiles must not be treated as evidence that dependencies are safe. They control dependency resolution but do not establish security, integrity, or license compliance.

### 4.4 Software Bill of Materials

A Software Bill of Materials (SBOM) is a structured inventory of software components included in a software product or release.

Durable Impact shall progressively adopt SBOM generation and management according to system classification, customer or contractual requirements, supply-chain risk, and technical feasibility.

An SBOM should capture relevant information such as:

- Component name and version.
- Supplier or publisher, where known.
- Unique component identifiers where available.
- Dependency relationships.
- Package or source references.
- License information where available.
- Component origin and relevant build information.
- SBOM creation details and associated product or release.

Where suitable, SBOMs should use recognized machine-readable formats such as:

- **CycloneDX**
- **SPDX**

The format should be selected according to interoperability, tooling, customer requirements, and intended use.

### 4.5 SBOM lifecycle

For systems where SBOMs are required, they should be:

- Generated from the actual build or release inputs where technically feasible.
- Associated with the relevant product version or release.
- Stored in a controlled location.
- Updated when material dependency changes occur.
- Available for vulnerability and supply-chain impact analysis.
- Protected against unauthorized modification.
- Retained according to applicable documentation and contractual requirements.

A retrospectively generated SBOM may not accurately represent the exact components used to build an earlier release. Its limitations must be understood and documented.

SBOMs improve visibility but do not prove that software is secure, free of vulnerabilities, or free of malicious components.

## 5. Dependency Selection and Approval

Dependencies must be evaluated before adoption according to their purpose, suitability, and risk.

### 5.1 Functional and technical suitability

The selecting engineer or Technical Lead should assess:

- Whether the dependency addresses a genuine requirement.
- Compatibility with the existing technology stack.
- Maintenance activity and release history.
- Documentation quality.
- Stability and maturity.
- Community or vendor support.
- Integration complexity.
- Performance and resource implications.
- Compatibility with existing dependencies.
- Availability of reasonable alternatives.
- Long-term maintenance implications.

A dependency should not be adopted solely because it is popular or widely used.

### 5.2 Security suitability

Security evaluation should consider:

- Known vulnerabilities.
- Security maintenance history.
- Publisher and repository trustworthiness.
- Release and distribution practices.
- Dependency privileges and access.
- Exposure to untrusted inputs.
- Ability to obtain security updates.
- Availability of security advisories.
- Relevant security certifications or assurance evidence where applicable and verifiable.

For sensitive or critical applications, additional supplier or component assurance may be required.

### 5.3 Maintenance and support

Teams should determine whether the dependency is:

- Actively maintained.
- Supported by a credible vendor or community.
- Compatible with the intended runtime and platform.
- Subject to a published support lifecycle.
- Approaching end of support.
- Replaceable if maintenance ceases.

Abandoned or unsupported dependencies should not be introduced into critical systems without an appropriate risk assessment and authorized justification.

### 5.4 Licensing and legal suitability

Open-source and commercial dependencies must be evaluated for applicable licensing and contractual obligations.

The assessment should consider:

- License type and terms.
- Attribution and notice requirements.
- Redistribution conditions.
- Source code disclosure or reciprocal licensing obligations.
- Patent-related provisions where relevant.
- Commercial restrictions.
- Usage limitations.
- Compatibility with the application's distribution model.
- Third-party contractual obligations.

Unclear, conflicting, or potentially restrictive licensing conditions must be escalated for appropriate legal or management review.

Developers must not assume that publicly available software is free of licensing obligations.

### 5.5 Dependency approval

Routine, low-risk dependencies may be approved by the Technical Lead within delegated authority.

Dependencies introducing significant security, legal, architectural, licensing, or supply-chain risks require escalation to the CTO and other appropriate authorities.

A dependency that violates a mandatory security or legal requirement must not be adopted through ordinary technical approval.

### 5.6 Dependency alternatives

Where practical, teams should compare reasonable alternatives before introducing a material dependency.

The comparison should consider total lifecycle cost, supportability, security, compatibility, licensing, and replacement feasibility.

The purpose is not to require extensive procurement analysis for every small package, but to avoid avoidable reliance on unsuitable or unnecessarily complex components.

## 6. Approved Dependency Sources and Supply-Chain Integrity

Dependencies should be obtained from trustworthy and appropriate distribution sources.

### 6.1 Package registries and repositories

Teams should use recognized package registries and official vendor repositories where appropriate.

Examples include:

- npm.
- PyPI.
- Maven Central.
- NuGet.
- RubyGems.
- Official container registries.
- Official vendor package repositories.

The registry selected must be appropriate for the package ecosystem and the project's trust requirements.

### 6.2 Source verification

Before introducing or updating a material dependency, teams should verify:

- Package identity.
- Publisher or maintainer.
- Expected repository or distribution source.
- Version and release information.
- Integrity metadata, where supported.
- Relevant security advisories.
- Potential package name confusion or impersonation.

Packages with suspicious naming, unexpected ownership changes, unexplained releases, or questionable distribution history require additional scrutiny.

### 6.3 Dependency confusion and substitution

Projects must be configured to reduce the risk of dependency confusion, package substitution, and accidental retrieval from untrusted registries.

Where private packages are used, package manager configuration should ensure that private package names resolve through the intended private registry.

Teams should avoid ambiguous registry configurations and unnecessary reliance on uncontrolled package sources.

### 6.4 Integrity verification

Where supported, package managers and build systems should use integrity verification mechanisms such as:

- Cryptographic package checksums.
- Lockfile integrity fields.
- Signed packages or release artifacts.
- Verified repository metadata.
- Trusted build and artifact provenance.

Verification methods should be appropriate to the ecosystem and available tooling.

A checksum alone does not establish that a package is trustworthy if the expected checksum itself comes from an untrusted source.

### 6.5 Private registries and internal mirrors

Private package registries or controlled mirrors may be used where they materially improve:

- Availability.
- Access control.
- Dependency caching.
- Supply-chain visibility.
- Policy enforcement.
- Reproducibility.
- Control over external package sources.

They are not mandatory for every project. Adoption should reflect the organization's scale, infrastructure capabilities, and risk profile.

Where used, private registries must be protected through appropriate access controls, integrity verification, and maintenance procedures.

## 7. Dependency Security and Vulnerability Management

Dependency security must be integrated into the software security lifecycle.

### 7.1 Vulnerability identification

Dependencies should be assessed for known vulnerabilities using appropriate sources and tools.

Sources may include:

- National Vulnerability Database (NVD).
- CVE records.
- Vendor security advisories.
- Package ecosystem advisories.
- GitHub Security Advisories.
- OSV (Open Source Vulnerabilities).
- CISA Known Exploited Vulnerabilities Catalog.
- Relevant security research and coordinated disclosures.

The selection of sources should reflect the technologies and ecosystems used.

### 7.2 Software Composition Analysis

Software Composition Analysis (SCA) should be used where appropriate to identify dependencies and assess known vulnerability and licensing risks.

SCA tools may provide:

- Dependency discovery.
- Vulnerability matching.
- License identification.
- Transitive dependency analysis.
- SBOM generation.
- Policy and reporting capabilities.

Examples of possible tools include:

- OWASP Dependency-Check.
- Ecosystem-native audit tools.
- OSV-Scanner.
- Dependency analysis features in source control platforms.
- Commercial SCA platforms.

Tool selection shall be based on coverage, accuracy, maintainability, integration, cost, and risk.

No single SCA tool should be assumed to identify every vulnerable or malicious component.

### 7.3 Vulnerability assessment

A reported dependency vulnerability must be evaluated in context.

The assessment should consider:

- Affected component and version.
- Vulnerability severity.
- Exploitability.
- Whether the vulnerable functionality is present and reachable.
- Application exposure.
- Dependency usage and configuration.
- Available mitigations.
- Availability of a fixed version.
- Potential impact of updating the component.

A vulnerability score alone must not determine remediation priority.

### 7.4 Remediation

Confirmed vulnerabilities shall be managed under the Vulnerability Management Policy.

Possible treatment options include:

- Upgrade to a fixed version.
- Replace the affected dependency.
- Remove the vulnerable component.
- Apply a vendor-supported mitigation.
- Disable or restrict affected functionality.
- Isolate the affected component.
- Implement another documented compensating control.

Where a vulnerable dependency cannot be updated immediately, the responsible owner must document the residual risk, treatment plan, and approval required.

### 7.5 False positives and disputed findings

SCA findings may be inaccurate because of incomplete component identification, vulnerability matching, version interpretation, or applicability.

A finding may be classified as a false positive or not applicable only when supported by a reasonable technical assessment.

The decision and supporting evidence must be recorded.

False-positive suppression must not be used to conceal unresolved vulnerabilities or create permanent blind spots in security monitoring.

## 8. Dependency Updates and Version Management

Dependencies must be maintained in a controlled manner.

### 8.1 Update sources

Updates may be required because of:

- Security advisories.
- New stable releases.
- Bug fixes.
- Compatibility requirements.
- End-of-support notices.
- License changes.
- Performance or reliability improvements.
- Required platform upgrades.

### 8.2 Update strategy

Dependency updates should be planned according to their risk and impact.

Teams should consider:

- Current and target versions.
- Breaking changes.
- Compatibility with the application and other dependencies.
- Migration requirements.
- Security fixes.
- Support lifecycle.
- Required regression testing.
- Recovery options.

### 8.3 Version control

Where supported, dependency version constraints should be explicit and appropriate to the ecosystem.

Applications should avoid uncontrolled version resolution that may cause unexpected changes between builds.

Lockfiles should be used where supported and suitable.

Pinning exact versions can improve reproducibility but must not become a reason to ignore security updates or remain indefinitely on unsupported releases.

### 8.4 Automated dependency updates

Automated update tools may be used to propose dependency updates and create reviewable changes.

Examples include:

- Dependabot.
- Renovate.
- Ecosystem-native update tools.
- Package manager update automation.

Automated updates must not automatically bypass required review, testing, security verification, or release authorization.

High-impact updates should receive additional scrutiny.

### 8.5 Update verification

Dependency updates must be verified through appropriate checks, including:

- Successful dependency resolution and installation.
- Build validation.
- Unit and integration tests.
- Relevant regression tests.
- Security and vulnerability scans.
- License and policy checks where applicable.
- Runtime or compatibility verification.
- Deployment and operational validation when necessary.

The depth of verification shall reflect the dependency's role and the consequences of failure.

### 8.6 Emergency dependency updates

Where a dependency creates an urgent and unacceptable security exposure, expedited remediation may be necessary.

Emergency updates must follow applicable vulnerability, incident, release, and deployment processes.

Urgency does not eliminate the need for evidence, authorization, and post-deployment verification.

## 9. Dependency Lifecycle and End-of-Support Management

Durable Impact shall maintain awareness of the support lifecycle of material dependencies.

### 9.1 Lifecycle monitoring

The responsible Technical Lead should monitor relevant:

- Framework support schedules.
- Runtime and language versions.
- Library maintenance status.
- Vendor security support periods.
- End-of-life announcements.
- Deprecation notices.
- Registry or distribution changes.

### 9.2 Unsupported dependencies

A dependency that is no longer maintained or supported presents additional risk, especially when it is exposed to untrusted inputs or used in a critical system.

The responsible owner must assess:

- Security exposure.
- Functional importance.
- Availability of replacement components.
- Upgrade and migration complexity.
- Compatibility constraints.
- Operational consequences.
- Compensating controls.
- Retirement feasibility.

Unsupported dependencies should be upgraded, replaced, isolated, or otherwise treated according to their risk.

Retention of a materially risky unsupported dependency requires documented justification and appropriate approval.

### 9.3 Dependency replacement and removal

Before replacing or removing a dependency, teams must consider:

- Functionality provided by the component.
- Direct and transitive consumers.
- API and data compatibility.
- Licensing obligations.
- Configuration and deployment dependencies.
- Required migration.
- Potential regressions.
- Removal of unused or obsolete package references.

After removal, the project should be checked for residual references, unnecessary permissions, obsolete configuration, and unused transitive components.

## 10. Open-Source Software Governance

Open-source software is an important source of reusable functionality and engineering innovation.

Durable Impact may use open-source software where its technical, security, licensing, and maintenance characteristics are suitable.

### 10.1 Adoption requirements

Open-source components must be evaluated according to:

- License and applicable obligations.
- Repository and publisher credibility.
- Maintenance activity.
- Security history.
- Release practices.
- Dependency footprint.
- Compatibility and stability.
- Suitability for the intended application.

### 10.2 License compliance

Projects must retain appropriate license and copyright notices where required.

Where software is distributed, modified, embedded, or combined with other components, applicable license obligations must be assessed.

Dependencies with unclear or incompatible licensing conditions must be escalated before adoption or distribution.

### 10.3 License inventory

For systems with material open-source dependencies, license information should be included in the dependency inventory or generated SBOM where available.

Where customer contracts, distribution models, or applicable laws require additional license reporting, those obligations must be followed.

### 10.4 Contributing to open source

Contributions to external open-source projects on behalf of Durable Impact must follow appropriate authorization and intellectual property requirements.

Employees and contractors must not disclose confidential code, customer information, proprietary material, or security-sensitive information through public repositories without authorization.

## 11. Commercial and Proprietary Dependencies

Commercial software dependencies require additional consideration of contractual and supplier-related risks.

The assessment should include, where relevant:

- License terms and restrictions.
- Subscription and renewal conditions.
- Usage and distribution limits.
- Support commitments.
- Security update commitments.
- Vendor vulnerability disclosure practices.
- Data processing and privacy obligations.
- Availability and service continuity.
- Exit and replacement options.
- Contract termination consequences.
- Financial and licensing exposure.

Material dependencies on commercial services should be evaluated for concentration risk and vendor lock-in.

Supplier assurance and contractual obligations shall be managed according to applicable procurement, legal, security, and governance processes.

## 12. Dependency Management in Development and CI/CD

Dependency management must be integrated into development and delivery workflows.

### 12.1 Development requirements

Projects should:

- Maintain dependency manifests and lockfiles.
- Use approved or otherwise appropriate package sources.
- Avoid unnecessary dependency installation.
- Keep development and runtime dependencies distinguishable where the ecosystem supports it.
- Use reproducible or sufficiently controlled installation procedures.
- Avoid committing credentials or registry tokens.
- Review material dependency changes.
- Remove unused dependencies when practical.

### 12.2 CI/CD integration

CI/CD pipelines should progressively incorporate automated dependency controls appropriate to system classification.

Possible pipeline checks include:

- Dependency installation and lockfile validation.
- Dependency vulnerability scanning.
- License policy checks.
- Dependency inventory or SBOM generation.
- Container image scanning.
- Build integrity and artifact provenance checks.
- Detection of prohibited or unsupported dependencies.

Pipeline policies should define which findings block a build, require review, or generate a tracked warning.

Blocking criteria must be based on risk and formally established policy rather than arbitrary universal severity thresholds.

### 12.3 Build environment security

Build agents and development tooling are part of the software supply chain.

They must be protected through appropriate controls, including:

- Restricted build permissions.
- Controlled package sources.
- Secure credentials and tokens.
- Isolated build execution where appropriate.
- Trusted build images and tools.
- Controlled CI/CD workflow changes.
- Protection of build artifacts and caches.
- Monitoring of suspicious package or build activity.

### 12.4 Artifact and dependency traceability

Where practical, released artifacts should be traceable to:

- Source code revision.
- Dependency lockfiles and manifests.
- Build pipeline and toolchain.
- Build configuration.
- Relevant dependency inventory or SBOM.
- Build and release evidence.

For systems requiring stronger supply-chain assurance, artifact provenance and signing should be considered.

## 13. Dependency Risk Classification

Dependency controls shall be proportionate to the risk of the affected system and the dependency itself.

| Classification         | Minimum expectations                                                                                                                                                                                                                                                                                              |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tier 1 — Standard**  | Maintain dependency manifests and appropriate lockfiles; review material additions and updates; monitor relevant vulnerabilities; use suitable sources; perform appropriate testing.                                                                                                                              |
| **Tier 2 — Sensitive** | Maintain a more complete dependency inventory, including relevant transitive components; integrate SCA into development or CI/CD; assess licensing and support status; retain appropriate remediation and update evidence; generate SBOMs where justified by risk or contractual requirements.                    |
| **Tier 3 — Critical**  | Apply enhanced dependency provenance and supply-chain assessment; maintain release-relevant dependency visibility and SBOM capability; perform risk-based automated vulnerability and license checks; assess material suppliers and high-impact components; retain stronger update, review, and release evidence. |

A dependency that has privileged access, handles sensitive data, processes untrusted inputs, or is essential to a critical service may require enhanced controls regardless of the system's overall classification.

The CTO may require additional controls where dependency risk warrants them.

## 14. Dependency Exceptions and Risk Acceptance

Exceptions to mandatory dependency requirements must follow the Exception Management Policy.

Examples include:

- Temporary use of an unsupported dependency.
- Use of a component with a known unresolved vulnerability.
- Adoption of a dependency with unresolved licensing concerns.
- Inability to generate a required SBOM.
- Temporary reliance on an unverified or restricted distribution source.

An exception request must document:

- Affected system and dependency.
- Applicable requirement.
- Reason for deviation.
- Security, legal, operational, and business implications.
- Compensating controls.
- Responsible owner.
- Remediation or replacement plan.
- Requested duration.
- Required approval.

No exception may authorize violation of applicable law, contractual obligations, or unacceptable security risk.

Where the issue involves legal or intellectual property uncertainty, appropriate legal or management review must be obtained in addition to internal technical approval where applicable.

## 15. Reusable Dependency Management Infrastructure

Durable Impact shall progressively establish reusable dependency management capabilities to reduce manual work and improve consistency across projects.

These assets are intended shared engineering capabilities. Their inclusion does not imply that they are already implemented.

| Asset                                          | Purpose                                                                                                                         |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Dependency Management Starter Template**     | Provides baseline manifests, lockfile conventions, package configuration, and usage guidance for supported technology profiles. |
| **Dependency Inventory Template**              | Standardizes dependency identification, ownership, source, version, and lifecycle information.                                  |
| **SBOM Generation Workflow**                   | Generates release-associated dependency inventories in supported machine-readable formats.                                      |
| **SCA Pipeline Integration**                   | Provides reusable vulnerability and license scanning stages for CI/CD.                                                          |
| **Automated Update Workflow**                  | Creates controlled dependency update proposals and reviewable changes.                                                          |
| **Dependency Policy Configuration**            | Provides reusable rules for prohibited packages, licensing restrictions, and risk-based pipeline findings.                      |
| **Package Registry Configuration**             | Provides secure configuration examples for public and private package sources.                                                  |
| **Container Image Dependency Scanning**        | Supports analysis of base images and installed packages.                                                                        |
| **End-of-Support Monitoring**                  | Tracks dependency lifecycle and unsupported component exposure.                                                                 |
| **Dependency Dashboard**                       | Provides visibility into vulnerability findings, update status, and component ownership.                                        |
| **Build Provenance and Artifact Verification** | Supports traceability and integrity verification for released software artifacts.                                               |

### 15.1 Supported technology profiles

Where Durable Impact maintains recurring technology stacks, it should provide reusable dependency configuration profiles.

Examples may include:

- JavaScript and TypeScript applications.
- Python applications.
- Java and JVM-based applications.
- .NET applications.
- Containerized web applications.
- Infrastructure-as-Code repositories.

Each profile should provide appropriate ecosystem-specific configuration rather than forcing identical dependency management mechanisms across different technologies.

### 15.2 Implementation requirements

Reusable dependency assets should:

- Be version-controlled.
- Have documented owners and supported versions.
- Be tested before widespread adoption.
- Integrate with existing development and CI/CD workflows.
- Support controlled customization.
- Avoid exposing secrets or internal registry credentials.
- Be maintained as shared engineering infrastructure.
- Be reviewed when package ecosystems or security practices change.

Where practical, project teams should be able to adopt the baseline by incorporating maintained templates and workflows rather than implementing dependency controls independently.

## 16. Monitoring, Reporting, and Evidence

Technical Leads shall maintain sufficient visibility into material dependency risks.

Useful indicators include:

- Number and type of dependencies in maintained systems.
- Outstanding vulnerable dependencies.
- High-risk findings awaiting remediation.
- Unsupported or abandoned components.
- Dependency update backlog.
- License review status.
- SBOM generation and availability for relevant releases.
- Dependency-related build or deployment failures.
- Time taken to address significant dependency risks.
- Components with limited or uncertain provenance.

These indicators should support risk management and improvement, not encourage superficial closure or unnecessary dependency replacement.

Evidence may include:

- Dependency manifests and lockfiles.
- SCA reports.
- SBOMs.
- License inventories.
- Dependency approval records.
- Update pull requests and code reviews.
- Vulnerability remediation evidence.
- Build and artifact provenance records.
- Exception and risk acceptance records.
- End-of-support assessments.

Evidence must be protected according to its classification and applicable security and documentation requirements.

## 17. Roles and Responsibilities

| Role                               | Responsibilities                                                                                                               |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **CTO**                            | Owns this standard, approves material dependency risks within authority, and oversees supply-chain governance.                 |
| **Technical Lead / System Owner**  | Ensures dependency inventory, selection, updates, and risk management are maintained for assigned systems.                     |
| **Developer**                      | Uses appropriate dependencies, reviews additions and updates, maintains manifests and lockfiles, and reports identified risks. |
| **Security Reviewer**              | Supports vulnerability, provenance, and supply-chain risk assessment where required.                                           |
| **DevOps / Infrastructure Owner**  | Maintains relevant registry, CI/CD, build environment, scanning, and artifact controls.                                        |
| **Business / Product Owner**       | Supports decisions involving material commercial, operational, or contractual implications.                                    |
| **External Provider / Contractor** | Complies with applicable dependency, licensing, security, and reporting requirements within its contractual scope.             |

Responsibility may be combined in a lean team, but material security, legal, and risk acceptance decisions must be escalated to the appropriate authority.

## 18. Review and Continuous Improvement

This standard shall be reviewed at least annually and whenever significant changes occur in:

- Supported application technology stacks.
- Package ecosystems or distribution mechanisms.
- Security threats affecting software supply chains.
- Dependency management tooling.
- Legal or licensing obligations.
- External standards adopted by Durable Impact.
- Organizational responsibilities or risk classification.

Lessons from vulnerability incidents, supply-chain compromises, dependency failures, and maintenance activities shall inform improvements to the standard and its reusable implementation assets.

Only the approved version shall be authoritative.

## 19. References and Related Standards

The following standards and guidance inform this document. Their inclusion does not automatically establish formal adoption, certification, or compliance with every provision.

| Reference                                                                                                                | Relevance                                                                                                                                                       |
| ------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **NIST SP 800-161 Rev. 1 Update 1 — Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations** | Provides a risk-based framework for identifying, assessing, and mitigating cybersecurity risks associated with technology suppliers and software supply chains. |
| **NIST SP 800-218 v1.1 — Secure Software Development Framework (SSDF)**                                                  | Provides secure development practices relevant to third-party components, software integrity, and supply-chain risk reduction.                                  |
| **ISO/IEC 5230:2020 — OpenChain Specification**                                                                          | Provides requirements for establishing a quality open-source license compliance program.                                                                        |
| **OWASP Developer Guide — Software Dependencies**                                                                        | Provides practical guidance on dependency visibility, SCA, and SBOMs.                                                                                           |
| **OWASP Dependency-Check**                                                                                               | Provides an example of an SCA tool for identifying dependencies and checking known publicly disclosed vulnerabilities.                                          |
| **CycloneDX and SPDX specifications**                                                                                    | Provide recognized formats for representing software component and SBOM information.                                                                            |

The organization shall record formally adopted external standards and guidance, including applicable editions, scope, and deviations, in the Standards Register.

---

## Approval

| Role                      | Name | Decision | Date |
| ------------------------- | ---- | -------- | ---- |
| Document Owner — CTO      |      | Pending  |      |
| Approving Authority — CTO |      | Pending  |      |

**Approval status:** Draft for Approval

This document becomes an authoritative organizational standard only after formal approval and publication in the controlled engineering repository.
