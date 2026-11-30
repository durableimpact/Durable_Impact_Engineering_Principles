# Release Management

**Document ID:** DI-SDLC-REL-001  
**Document Owner:** Chief Technology Officer (CTO)  
**Approving Authority:** CTO  
**Version:** 1.0  
**Status:** Draft for Approval  
**Classification:** Internal  
**Review Cycle:** Annual, or following a material change to the development or release process  
**Parent Documents:** Engineering Policy; Engineering Governance; Software Development Lifecycle; Definition of Done; Project Classification

---

## 1. Purpose

This document establishes the minimum requirements for planning, reviewing, authorizing, deploying, and verifying software releases at Durable Impact SARL.

Its purpose is to ensure that changes introduced into production are controlled, traceable, sufficiently tested, appropriately authorized, and recoverable in the event of failure.

## 2. Scope

This document applies to:

- New software applications and existing systems maintained by Durable Impact.
- Application updates, feature releases, bug fixes, configuration changes, and infrastructure-related changes that may affect production services.
- Internal development teams, contractors, external developers, and third-party providers delivering changes under Durable Impact's responsibility.

The level of release control must be proportionate to the system's classification and the potential impact of the change.

Routine development activities that do not affect production may follow the project's normal development workflow, provided they do not bypass applicable quality, security, or change-control requirements.

## 3. Release Management Principles

All releases must follow these principles:

1. **Controlled change:** Production changes must have an identifiable purpose, owner, and authorization.
2. **Traceability:** A release must be traceable to its source code, relevant changes, build or deployment artifact, and approval records.
3. **Verified readiness:** A release must satisfy applicable testing, security, quality, and operational requirements before authorization.
4. **Risk-based approval:** The level of review and authorization must reflect the system's classification and the change's potential impact.
5. **Recoverability:** Appropriate rollback or forward-recovery arrangements must exist before deployment.
6. **Accountability:** Each release must have an identifiable owner responsible for coordinating its delivery and verification.

## 4. Release Ownership and Responsibilities

| Role                          | Responsibility                                                                                                                 |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Release Owner                 | Coordinates release preparation, verifies required evidence, maintains release records, and oversees the release process.      |
| Technical Lead                | Confirms technical readiness, reviews implementation risks, and provides technical approval within delegated authority.        |
| Security Reviewer             | Reviews relevant security findings and confirms that applicable security requirements have been addressed.                     |
| QA / Testing Owner            | Confirms that required testing has been completed and results recorded.                                                        |
| DevOps / Infrastructure Owner | Confirms deployment arrangements, infrastructure readiness, and recovery procedures where applicable.                          |
| CTO                           | Provides technical oversight, resolves escalated risks, and authorizes releases where required by the system's classification. |
| Product / Project Owner       | Confirms business acceptance and coordinates stakeholder communication where applicable.                                       |

One individual may perform multiple roles in a lean team. However, high-risk releases must receive appropriate independent review, and the person requesting a release must not be its sole approver.

## 5. Release Lifecycle

Every production release must pass through the following stages.

### 5.1 Release Planning

Before preparing a release, the Release Owner must establish:

- The purpose and scope of the release.
- The changes, features, fixes, and affected components.
- The target environment and intended deployment window.
- The responsible technical and operational personnel.
- Dependencies, compatibility concerns, and potential service impact.
- The testing, security, approval, and recovery requirements.

Changes that materially affect approved requirements, architecture, security posture, or project classification must undergo the relevant reassessment before release.

### 5.2 Release Candidate Preparation

A release candidate must be identifiable and traceable to the relevant source code and build or deployment artifact.

The Release Owner must ensure that:

- The intended changes have been integrated into the release candidate.
- The release candidate corresponds to the version or commit intended for deployment.
- Required reviews and tests have been completed.
- Unintended or unapproved changes are excluded.
- Configuration and dependency requirements are understood.
- Relevant release documentation is prepared.

Where automated build and deployment pipelines are available, they should be used to maintain consistency and traceability.

### 5.3 Release Verification

Before a release is considered ready, the responsible owners must verify that:

- The applicable Definition of Done criteria have been satisfied.
- Required functional, integration, regression, and other relevant tests have passed.
- Code review and technical review requirements have been fulfilled.
- Relevant security findings have been assessed and addressed or formally managed.
- No unresolved defect or risk presents an unacceptable release impact.
- Required documentation and release notes are available.
- Deployment and recovery arrangements are sufficiently prepared.

A release must not proceed with unresolved critical security findings, failed mandatory quality gates, or other unacceptable risks.

Non-blocking defects may be accepted only when their impact is understood, documented, and approved by an appropriate authority.

### 5.4 Release Readiness Decision

Release readiness is the confirmation that the release has satisfied the applicable technical, quality, security, and operational preparation requirements.

It does not, by itself, authorize production deployment.

The Release Owner must ensure that the readiness decision and its supporting evidence are recorded before production authorization is requested.

### 5.5 Production Authorization

Production authorization is the formal permission to deploy a release into the production environment.

The authorization level must follow the system classification:

| Classification     | Production authorization                                                                                                       |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| Tier 1 — Standard  | Technical Lead or formally delegated release owner.                                                                            |
| Tier 2 — Sensitive | Technical Lead or delegated authority, following required security and quality approvals. Material risks require CTO approval. |
| Tier 3 — Critical  | Explicit CTO authorization following appropriate technical, security, and operational readiness reviews.                       |

The CTO retains the authority to block any release presenting unacceptable technical, security, operational, or business-continuity risk.

Business acceptance does not replace mandatory technical or security approvals.

### 5.6 Deployment and Verification

Once authorized, the release must be deployed according to the approved deployment arrangements.

The responsible technical or operational owner must verify, as applicable:

- Deployment completed successfully.
- Application services and critical integrations are functioning.
- Essential user workflows operate as expected.
- Data integrity has been preserved.
- Monitoring and logging show no unacceptable abnormal behavior.
- Any migration or configuration changes have completed correctly.

Where a release introduces significant operational risk, deployment should include enhanced monitoring and a defined observation period.

### 5.7 Release Closure

A release may be closed after deployment verification is completed and any immediate issues have been addressed or formally assigned for follow-up.

The Release Owner must ensure that the release record is complete and that relevant operational ownership has been confirmed.

## 6. Release Notes and Communication

Each production release must have a release record or release notes proportionate to its scope and risk.

The record should identify:

- Release identifier and version.
- Release date and deployment environment.
- Summary of changes and affected components.
- Relevant fixes, features, and improvements.
- Known issues and limitations.
- Important compatibility, configuration, or migration requirements.
- Relevant approvals and deployment outcome.

Stakeholders and affected users must be informed of material changes, service interruptions, or actions they need to take.

Communication requirements must reflect the release's impact and the nature of the service.

## 7. Deployment and Recovery Requirements

Before production deployment, the responsible owner must confirm that appropriate recovery arrangements exist.

Depending on the change, these may include:

- A tested or technically validated rollback procedure.
- A forward-recovery plan where rollback is unsafe or impractical.
- Verified backups or other data-protection measures.
- Database migration and schema compatibility arrangements.
- Configuration restoration procedures.
- Access to the previous stable release or deployment artifact.

The recovery approach must account for changes that cannot safely be reversed, particularly database migrations and data transformations.

A release must not rely on rollback as its only recovery mechanism where rollback could cause data loss, corruption, or inconsistency.

Detailed deployment, backup, and recovery requirements are governed by the applicable DevOps and Production Operations documents.

## 8. Emergency Releases and Hotfixes

Emergency releases may be necessary to address critical vulnerabilities, production incidents, severe defects, service outages, or urgent business risks.

They may follow an expedited process, but must not become a means of routinely bypassing governance.

An emergency release must, as far as reasonably practicable:

- Have a documented reason and identifiable owner.
- Limit changes to what is necessary to address the emergency.
- Receive authorization from the appropriate technical authority.
- Undergo proportionate testing and security review.
- Have a recovery plan appropriate to the circumstances.
- Be monitored after deployment.

Where prior review or documentation cannot reasonably be completed, the deviation and its justification must be recorded, and retrospective review must take place as soon as practicable.

Emergency deployment does not remove the requirement to document the change, assess its impact, and address any resulting technical or security risks.

## 9. Release Records and Traceability

A record must be retained for every production release.

At a minimum, it must contain:

- Release identifier and version.
- Affected application or system.
- Release owner and relevant contributors.
- Scope and summary of changes.
- Source commit, build identifier, or equivalent traceability reference where available.
- Testing and verification evidence.
- Security review outcomes where applicable.
- Release readiness decision.
- Production authorization and approver.
- Deployment date, environment, and outcome.
- Known issues and recovery actions, if any.

For Tier 2 and Tier 3 systems, release evidence must be sufficiently detailed to support subsequent technical review, incident investigation, and audit.

Records must be stored in an appropriate project or organizational repository with access controls and retention arrangements consistent with applicable documentation and data-protection requirements.

## 10. Third-Party and External Releases

Software changes delivered by contractors, development partners, or third-party providers must satisfy the applicable release requirements before being accepted into Durable Impact's production environment.

External delivery, provider approval, or completion of a contractual milestone does not automatically constitute production authorization.

Durable Impact must retain appropriate control over production acceptance and authorization where it is responsible for the affected system.

Where a provider controls deployment or operates the production environment, the applicable contractual and technical arrangements must define how release evidence, approval, deployment notification, and incident escalation are handled.

## 11. Non-Compliance

An unauthorized production release, bypass of mandatory release controls, or failure to retain required release evidence constitutes non-compliance with the engineering governance framework.

The CTO must assess the impact and determine appropriate corrective action, which may include:

- Suspending further releases.
- Reverting or correcting the affected change where appropriate.
- Conducting a technical or security review.
- Recording and managing the issue through the applicable incident or exception process.
- Updating procedures or controls to prevent recurrence.

An unauthorized change must not be legitimized retrospectively merely because it appears to have operated successfully.

## 12. Related Documents

This document must be read alongside:

- `01-governance/engineering-policy.md`
- `01-governance/engineering-governance.md`
- `01-governance/roles-and-responsibilities.md`
- `01-governance/project-classification.md`
- `01-governance/exception-management.md`
- `02-development-lifecycle/software-development-lifecycle.md`
- `02-development-lifecycle/definition-of-done.md`
- `02-development-lifecycle/architecture-approval.md`
- `06-devops/cicd-standards.md`
- `06-devops/deployment-policy.md`
- `07-production-operations/production-readiness.md`
- `07-production-operations/backup-and-recovery.md`
- `07-production-operations/incident-management.md`

## 13. Document Review and Approval

The CTO is responsible for maintaining this document and ensuring that it remains aligned with Durable Impact's engineering governance framework.

Changes to this document must follow the organization's document-control and approval process.

### Revision History

| Version | Date | Description   | Status             |
| ------- | ---- | ------------- | ------------------ |
| 1.0     | TBD  | Initial draft | Draft for Approval |
