# Release Checklist

| Field                   | Value                                                                                        |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| **Document Type**       | Reusable Engineering Template                                                                |
| **Template ID**         | DI-TPL-REL-001                                                                               |
| **Version**             | 1.0                                                                                          |
| **Status**              | Draft for Approval                                                                           |
| **Document Owner**      | Chief Technology Officer (CTO)                                                               |
| **Approving Authority** | According to release authorization requirements                                              |
| **Classification**      | Internal                                                                                     |
| **Effective Date**      | Upon formal approval                                                                         |
| **Parent Standard**     | `02-development-lifecycle/release-management.md`                                             |
| **Related Standards**   | Deployment Policy, CI/CD Standards, Quality Gates, Production Readiness, Security Governance |

---

# Instructions for Use

This checklist provides a structured record for assessing and authorizing a software release before it is deployed to a production environment.

It is intended to confirm that:

- The release scope and contents are known.
- Required engineering and security verification has been completed.
- The release artifact is identifiable and trustworthy.
- Configuration, infrastructure, and data changes are understood.
- Operational readiness and recovery arrangements are appropriate.
- Required approvals have been obtained.
- Deployment and post-deployment verification are planned.
- Evidence and release records are retained.

The checklist applies to application releases, API releases, infrastructure changes, database changes, configuration changes, and other production changes within Durable Impact's engineering responsibility.

## Completion Rules

1. Complete the checklist for each production release or controlled production change.
2. Record the exact application version, source commit, and release artifact.
3. Mark each applicable item as:
   - **Pass** — Requirement satisfied and evidence available.
   - **Fail** — Requirement not satisfied.
   - **N/A** — Not applicable, with justification.
   - **Pending** — Not yet completed.
4. Link supporting evidence rather than copying extensive technical records into this checklist.
5. A failed mandatory requirement prevents release progression unless a permitted formal exception exists.
6. A pending mandatory requirement must be resolved before the relevant approval.
7. Release readiness and production authorization must be recorded separately.
8. Deployment completion does not automatically mean operational acceptance.
9. Emergency releases must follow the authorized emergency change process and receive retrospective review.
10. Retain the completed checklist with the release record.

**Important:** This checklist does not replace the policies governing release management, deployment, testing, security, or production readiness. It provides evidence that their applicable requirements have been considered and satisfied.

---

# 1. Release Identification

## 1.1 General Information

| Field                         | Details                                                                   |
| ----------------------------- | ------------------------------------------------------------------------- |
| Release ID                    | [Unique release identifier]                                               |
| Project / Application         | [Name]                                                                    |
| System Owner                  | [Name / Role]                                                             |
| Business Owner                | [Name / Role]                                                             |
| Technical Lead                | [Name / Role]                                                             |
| Release Owner                 | [Name / Role]                                                             |
| Deployment Owner              | [Name / Role]                                                             |
| Release Version               | [Version / Tag]                                                           |
| Release Type                  | [Major / Minor / Patch / Hotfix / Infrastructure / Configuration / Other] |
| Project Classification        | [Tier 1 / Tier 2 / Tier 3]                                                |
| Target Environment            | Production                                                                |
| Planned Deployment Date       | [Date and time with timezone]                                             |
| Estimated Deployment Duration | [Estimate]                                                                |
| Release Status                | [Planning / Verification / Ready / Authorized / Deployed / Closed]        |

## 1.2 Source and Artifact Identification

| Field                       | Details                                     |
| --------------------------- | ------------------------------------------- |
| Repository                  | [Repository name / URL]                     |
| Source Branch               | [Branch]                                    |
| Source Commit               | [Commit SHA]                                |
| Release Tag                 | [Tag]                                       |
| Build ID                    | [CI/CD run identifier]                      |
| Artifact Name               | [Name]                                      |
| Artifact Version            | [Version]                                   |
| Artifact Location           | [Registry / Repository / Storage reference] |
| Artifact Digest             | [Cryptographic digest, where available]     |
| Build Provenance            | [Reference / N/A with reason]               |
| Previous Production Version | [Version]                                   |

The release record must identify the exact artifact intended for production deployment. Where build provenance or artifact attestations are available, reference them.

## 1.3 Release Purpose

**Release Summary:**

[Describe the purpose and principal changes.]

**Business Justification:**

[Explain the business need or reason for the release.]

**Included Changes:**

| Change / Feature ID | Description   | Related Issue / PR |
| ------------------- | ------------- | ------------------ |
| [ID]                | [Description] | [Reference]        |
| [ID]                | [Description] | [Reference]        |

**Excluded Changes:**

[Identify planned changes deliberately excluded from this release.]

**Known Limitations:**

[Document known limitations that may affect users, operations, or future changes.]

---

# 2. Release Impact and Risk Assessment

## 2.1 Change Impact

| Area                             | Affected?  | Description / Reference |
| -------------------------------- | ---------- | ----------------------- |
| Application functionality        | [Yes / No] | [Details]               |
| User interface                   | [Yes / No] | [Details]               |
| Backend services                 | [Yes / No] | [Details]               |
| APIs and integrations            | [Yes / No] | [Details]               |
| Database schema or data          | [Yes / No] | [Details]               |
| Authentication and authorization | [Yes / No] | [Details]               |
| Sensitive or personal data       | [Yes / No] | [Details]               |
| Infrastructure                   | [Yes / No] | [Details]               |
| Application configuration        | [Yes / No] | [Details]               |
| Dependencies                     | [Yes / No] | [Details]               |
| CI/CD pipeline                   | [Yes / No] | [Details]               |
| Monitoring and logging           | [Yes / No] | [Details]               |
| Backup and recovery              | [Yes / No] | [Details]               |
| External providers               | [Yes / No] | [Details]               |

## 2.2 Release Risk Assessment

**Overall Release Risk:**

[Low / Moderate / High / Critical]

**Risk Assessment Reference:**

[Risk assessment, threat model, security assessment, change record, or other reference.]

**Material Risks:**

| Risk ID | Description   | Impact   | Mitigation   | Owner   | Status   |
| ------- | ------------- | -------- | ------------ | ------- | -------- |
| RSK-001 | [Description] | [Impact] | [Mitigation] | [Owner] | [Status] |
| RSK-002 | [Description] | [Impact] | [Mitigation] | [Owner] | [Status] |

**Release Constraints:**

[Identify dependencies, business constraints, maintenance windows, provider requirements, or other limitations.]

## 2.3 Release Strategy

Select the planned deployment approach:

- [ ] Standard deployment.
- [ ] Rolling deployment.
- [ ] Blue-green deployment.
- [ ] Canary deployment.
- [ ] Feature-flag-controlled release.
- [ ] Scheduled maintenance deployment.
- [ ] Emergency deployment.
- [ ] Other: [Specify].

**Strategy Rationale:**

[Explain why the selected strategy is appropriate.]

**Expected User Impact:**

[No interruption / Limited interruption / Planned downtime / Potential service degradation / Other.]

**Communication Requirements:**

[Identify users, customers, internal teams, providers, or other stakeholders requiring notification.]

---

# 3. Requirements and Scope Verification

## 3.1 Requirements Coverage

- [ ] Release contents correspond to approved requirements and scope.
- [ ] Included features and fixes have been identified.
- [ ] Acceptance criteria have been verified.
- [ ] Out-of-scope changes have not been introduced without authorization.
- [ ] Material requirements changes have been reviewed and approved.
- [ ] Known limitations and deferred functionality are documented.
- [ ] Relevant business owner acceptance has been obtained where required.

**Requirements Reference:**

[Link to requirements baseline, project documentation, issue tracker, or acceptance records.]

## 3.2 Change Traceability

- [ ] Changes are linked to their corresponding tasks, issues, or approved change records.
- [ ] Source changes have been reviewed.
- [ ] Required code review approvals are recorded.
- [ ] Database, configuration, and infrastructure changes are included in the release scope.
- [ ] Relevant architecture decisions have been reviewed.
- [ ] Security findings and required mitigations have been addressed.
- [ ] The final release contents are traceable to the reviewed source version.

**Traceability Evidence:**

[Links to pull requests, commits, tickets, ADRs, and review records.]

---

# 4. Quality and Testing Verification

## 4.1 Testing Completion

| Test Category               | Applicable? | Result              | Evidence    |
| --------------------------- | ----------- | ------------------- | ----------- |
| Unit tests                  | [Yes / No]  | [Pass / Fail / N/A] | [Reference] |
| Integration tests           | [Yes / No]  | [Result]            | [Reference] |
| System / end-to-end tests   | [Yes / No]  | [Result]            | [Reference] |
| Functional acceptance tests | [Yes / No]  | [Result]            | [Reference] |
| Regression tests            | [Yes / No]  | [Result]            | [Reference] |
| API / contract tests        | [Yes / No]  | [Result]            | [Reference] |
| Performance / load tests    | [Yes / No]  | [Result]            | [Reference] |
| Security tests              | [Yes / No]  | [Result]            | [Reference] |
| Compatibility tests         | [Yes / No]  | [Result]            | [Reference] |
| Recovery / resilience tests | [Yes / No]  | [Result]            | [Reference] |
| User acceptance testing     | [Yes / No]  | [Result]            | [Reference] |

Testing must be proportionate to the system classification, release risk, and nature of the changes. Not every test category applies to every release.

## 4.2 Defect and Finding Review

- [ ] No unresolved blocking defects remain.
- [ ] Critical security findings have been addressed.
- [ ] High-risk findings have been addressed or formally escalated.
- [ ] Non-blocking defects have been documented.
- [ ] Accepted limitations have appropriate ownership and authorization.
- [ ] Regression risks have been assessed.
- [ ] Relevant security and quality findings have been verified after remediation.

**Outstanding Defects / Findings:**

| ID   | Description   | Severity | Disposition                      | Owner   | Reference |
| ---- | ------------- | -------- | -------------------------------- | ------- | --------- |
| [ID] | [Description] | [Level]  | [Resolved / Accepted / Deferred] | [Owner] | [Link]    |

**Disposition Rationale:**

[Explain any outstanding non-blocking issues and the authority approving their disposition.]

## 4.3 Automated Quality Gates

- [ ] Required build and compilation checks passed.
- [ ] Required linting and static analysis checks passed.
- [ ] Required automated tests passed.
- [ ] Required security scanning completed.
- [ ] Dependency and software composition checks completed where required.
- [ ] Secret scanning completed where required.
- [ ] Infrastructure or configuration validation completed where applicable.
- [ ] No mandatory quality gate was bypassed without an authorized exception.

**CI/CD Execution Reference:**

[Pipeline run URL / Identifier.]

**Failed or Bypassed Checks:**

[Document the check, reason, impact, and approved disposition. A mandatory gate cannot be bypassed merely for delivery convenience.]

---

# 5. Security and Data Protection Verification

## 5.1 Security Review

- [ ] Security impact has been assessed.
- [ ] Required security review has been completed.
- [ ] Relevant threat-model mitigations have been implemented or formally dispositioned.
- [ ] Authentication and authorization behavior has been verified where affected.
- [ ] Sensitive data handling has been reviewed.
- [ ] API and external integration security has been considered.
- [ ] Security configuration has been validated.
- [ ] Relevant vulnerability findings have been addressed or escalated.
- [ ] No known unacceptable security risk remains.
- [ ] Required security exceptions have been formally approved.

**Security Assessment Reference:**

[Link to security assessment or review.]

**Threat Model Reference:**

[Link to threat model, where applicable.]

## 5.2 Data Protection and Privacy

- [ ] Data processing changes have been identified.
- [ ] New data collection or processing has been assessed.
- [ ] Data access and authorization rules have been verified.
- [ ] Data exposure through logs, errors, exports, or APIs has been considered.
- [ ] Data retention and deletion behavior has been reviewed where affected.
- [ ] Third-party data sharing and cross-border processing have been assessed where relevant.
- [ ] Applicable privacy and contractual obligations have been considered.
- [ ] Required privacy approvals or assessments have been obtained.

**Data Protection Evidence:**

[Link to relevant assessment, requirements, or approval.]

## 5.3 Secrets and Credentials

- [ ] No production secrets are embedded in application code or release artifacts.
- [ ] Required production secrets are available through approved secret-management mechanisms.
- [ ] Production credentials are environment-specific and appropriately scoped.
- [ ] Credentials are not unnecessarily exposed to build or deployment processes.
- [ ] Credential rotation requirements have been considered where relevant.
- [ ] Access to deployment credentials is restricted to authorized identities.

## 5.4 Security Approval

| Role                      | Name   | Decision                                  | Date   | Reference   |
| ------------------------- | ------ | ----------------------------------------- | ------ | ----------- |
| Security Reviewer         | [Name] | [Approved / Conditional / Rejected / N/A] | [Date] | [Evidence]  |
| CTO / Authorized Delegate | [Name] | [Decision, where required]                | [Date] | [Reference] |

---

# 6. Build and Artifact Integrity

## 6.1 Build Verification

- [ ] The build originates from the intended reviewed source commit.
- [ ] The build completed successfully.
- [ ] The build environment and dependencies are sufficiently controlled.
- [ ] Build logs and results are retained.
- [ ] Required artifact metadata is available.
- [ ] The release artifact is uniquely identifiable.
- [ ] Artifact integrity information is recorded.
- [ ] Required signatures or provenance evidence have been verified where applicable.
- [ ] The artifact has not been modified after verification.
- [ ] The same verified artifact will be promoted through the intended environments.

**Build Evidence:**

[Pipeline execution, build log, artifact metadata, and provenance references.]

## 6.2 Artifact Verification

| Item                         | Value                      |
| ---------------------------- | -------------------------- |
| Artifact Name                | [Name]                     |
| Artifact Version             | [Version]                  |
| Artifact Digest              | [Digest]                   |
| Artifact Registry / Location | [Reference]                |
| Build Identity               | [Builder / Pipeline]       |
| Source Commit                | [SHA]                      |
| Verification Result          | [Passed / Failed / N/A]    |
| Verified By                  | [Name / Automated Process] |
| Verification Evidence        | [Reference]                |

If artifact signing, provenance, or attestation is used, verification must establish that the artifact originates from an authorized build process and corresponds to the intended release inputs.

---

# 7. Configuration, Infrastructure, and Dependency Readiness

## 7.1 Configuration

- [ ] Required production configuration has been identified.
- [ ] Environment-specific configuration is correct.
- [ ] Required environment variables and configuration schemas have been validated.
- [ ] Secrets are supplied through approved mechanisms.
- [ ] Debug or development-only settings are disabled where inappropriate.
- [ ] Security-sensitive settings have been reviewed.
- [ ] Configuration changes are documented and version-controlled where appropriate.
- [ ] No unintended environment-specific values are included in the artifact.

**Configuration Reference:**

[Link to configuration record or deployment instructions. Do not include secret values.]

## 7.2 Infrastructure

- [ ] Required infrastructure is available.
- [ ] Infrastructure changes have been reviewed and authorized.
- [ ] Infrastructure as Code changes have been validated where applicable.
- [ ] Network, DNS, TLS, and access configurations are appropriate.
- [ ] Resource capacity has been considered.
- [ ] Required infrastructure permissions are in place.
- [ ] Infrastructure monitoring is available.
- [ ] Relevant infrastructure dependencies are operational.

**Infrastructure Change Reference:**

[Link to infrastructure plan, change record, or deployment workflow.]

## 7.3 Dependencies and External Services

- [ ] Required dependencies are available and compatible.
- [ ] Dependency vulnerabilities have been assessed.
- [ ] Relevant dependency updates are documented.
- [ ] External APIs and providers are available or have a documented fallback.
- [ ] Provider credentials and permissions are correct.
- [ ] Third-party changes or service limitations have been considered.
- [ ] Required licenses and contractual conditions have been considered.
- [ ] Dependency failures and timeout behavior have been assessed where relevant.

**Dependency / Provider References:**

[Links to dependency inventory, SBOM, provider documentation, or relevant assessment.]

---

# 8. Database and Data Migration Readiness

Complete this section whenever a release changes database structure, data, or database behavior.

## 8.1 Migration Assessment

**Are database or data migrations required?**

[Yes / No]

If yes:

| Field                | Details                         |
| -------------------- | ------------------------------- |
| Migration Reference  | [ID / File / Version]           |
| Database System      | [Name]                          |
| Migration Type       | [Schema / Data / Index / Other] |
| Destructive Change?  | [Yes / No]                      |
| Backward Compatible? | [Yes / No / Partially]          |
| Expected Duration    | [Estimate]                      |
| Data Volume / Impact | [Description]                   |
| Migration Owner      | [Name]                          |

## 8.2 Migration Checklist

- [ ] Migration scripts have been reviewed.
- [ ] Migration has been tested in an appropriate non-production environment.
- [ ] Data integrity constraints have been considered.
- [ ] Transactional behavior has been assessed.
- [ ] Locking, downtime, and performance impact have been considered.
- [ ] Data transformation and validation have been tested.
- [ ] Destructive operations have appropriate safeguards.
- [ ] Required backup or recovery arrangements are available.
- [ ] Application compatibility during migration has been assessed.
- [ ] Migration execution order and dependencies are documented.
- [ ] Recovery or forward-fix procedures are documented.
- [ ] Post-migration validation is defined.

## 8.3 Migration Execution Plan

**Pre-Migration Actions:**

[Actions and prerequisites.]

**Execution Steps:**

[Ordered migration steps or linked runbook.]

**Validation Steps:**

[Checks confirming the migration succeeded and data integrity is preserved.]

**Failure Handling:**

[Recovery or corrective approach.]

**Migration Evidence:**

[Link to migration review, test results, execution log, and validation results.]

A database rollback must not be assumed to be safe or possible after data has been transformed or written. The recovery strategy must account for the actual state of the data and application.

---

# 9. Deployment and Recovery Planning

## 9.1 Deployment Plan

**Deployment Procedure:**

[Link to approved deployment instructions or runbook.]

**Deployment Owner:**

[Name / Role.]

**Planned Start:**

[Date and time with timezone.]

**Expected Completion:**

[Date and time with timezone.]

**Deployment Dependencies:**

[List prerequisites and required sequencing.]

**Maintenance Window:**

[Window / Not required, with reason.]

## 9.2 Deployment Checklist

- [ ] Deployment steps have been reviewed.
- [ ] Deployment responsibilities are assigned.
- [ ] Required access and permissions are available.
- [ ] Required environment configuration is available.
- [ ] The correct artifact has been selected.
- [ ] Required infrastructure and database changes are coordinated.
- [ ] Deployment ordering is defined.
- [ ] User or service impact has been considered.
- [ ] Deployment verification steps are defined.
- [ ] Monitoring and alerting are available during deployment.
- [ ] Relevant stakeholders have been informed.
- [ ] Required change or maintenance notifications have been issued.

## 9.3 Recovery and Rollback Plan

**Recovery Strategy:**

[Rollback / Roll-forward / Redeployment / Failover / Other.]

**Recovery Procedure:**

[Link to the recovery runbook.]

**Recovery Decision Authority:**

[Name / Role.]

**Recovery Triggers:**

[Conditions that would justify stopping, rolling back, or executing the recovery plan.]

**Recovery Dependencies:**

[Identify database state, external providers, configuration, infrastructure, and other dependencies.]

## 9.4 Recovery Checklist

- [ ] Recovery procedure is documented.
- [ ] Recovery feasibility has been assessed.
- [ ] Previous stable artifact or alternative recovery version is available where required.
- [ ] Database recovery implications are understood.
- [ ] Configuration recovery is addressed.
- [ ] Data integrity after recovery can be validated.
- [ ] External integration behavior after recovery is considered.
- [ ] Required backups are available and their suitability is understood.
- [ ] Recovery responsibilities are assigned.
- [ ] Recovery evidence and verification steps are defined.

**Important:** A successful application rollback does not necessarily reverse database migrations, external transactions, messages already processed, or third-party side effects. These must be considered separately.

---

# 10. Monitoring and Operational Readiness

## 10.1 Monitoring and Observability

- [ ] Application health checks are available.
- [ ] Relevant infrastructure health checks are available.
- [ ] Critical application metrics are monitored.
- [ ] Relevant errors and exceptions are observable.
- [ ] Security-relevant events are logged where required.
- [ ] Logs do not unnecessarily expose sensitive data.
- [ ] Alerts are configured for material service degradation.
- [ ] Monitoring can detect deployment-related failures.
- [ ] Relevant dashboards are available to operators.
- [ ] Telemetry and alert ownership are defined.

**Monitoring References:**

[Dashboard, alert, and monitoring configuration links.]

## 10.2 Operational Readiness

- [ ] Service ownership is assigned.
- [ ] Operational documentation is current.
- [ ] Relevant runbooks are available.
- [ ] Incident escalation responsibilities are defined.
- [ ] Support teams have relevant release information.
- [ ] Known issues and limitations are documented.
- [ ] Backup and recovery arrangements are understood.
- [ ] Dependencies and provider contacts are documented where relevant.
- [ ] Capacity and operational constraints are understood.
- [ ] Required handover activities are complete.

**Operational Readiness Reference:**

[Link to production readiness assessment or operational handover.]

## 10.3 User and Stakeholder Communication

- [ ] Internal stakeholders have been informed.
- [ ] User-facing release notes are prepared where required.
- [ ] Planned service interruption has been communicated where necessary.
- [ ] Support personnel have relevant information.
- [ ] External providers have been informed where required.
- [ ] Communication and escalation channels are available.

**Communication Reference:**

[Link to announcement, release notes, or communication plan.]

---

# 11. Release Readiness — Gate G6

This section determines whether the release is technically ready to proceed to production authorization.

It does not grant permission to deploy.

## 11.1 Readiness Assessment

- [ ] Release scope is confirmed.
- [ ] Required requirements and acceptance criteria are satisfied.
- [ ] Required code reviews are complete.
- [ ] Required testing and quality gates are complete.
- [ ] Blocking defects are resolved.
- [ ] Security review is complete where required.
- [ ] Required data protection considerations are addressed.
- [ ] Build and artifact integrity are verified.
- [ ] Configuration and infrastructure are ready.
- [ ] Database migration readiness is established where applicable.
- [ ] Deployment and recovery plans are documented.
- [ ] Monitoring and operational arrangements are ready.
- [ ] Required documentation and communication are complete.
- [ ] Residual risks are documented and appropriately escalated.
- [ ] Required evidence is available.

## 11.2 Readiness Decision

Select one:

- [ ] **Ready** — All applicable release readiness requirements have been satisfied.
- [ ] **Ready with Conditions** — Only explicitly permitted, documented conditions remain, with owners and required authority.
- [ ] **Not Ready** — One or more mandatory requirements remain unsatisfied.
- [ ] **Further Review Required** — Additional technical, quality, security, or operational assessment is necessary.

**Readiness Rationale:**

[Explain the decision.]

**Outstanding Conditions:**

[List conditions, owners, and references.]

## 11.3 Release Readiness Sign-Off

| Role                              | Name   | Decision   | Date   | Evidence    |
| --------------------------------- | ------ | ---------- | ------ | ----------- |
| Release Owner                     | [Name] | [Decision] | [Date] | [Reference] |
| Technical Lead                    | [Name] | [Decision] | [Date] | [Reference] |
| Security Reviewer, where required | [Name] | [Decision] | [Date] | [Reference] |
| Business Owner, where required    | [Name] | [Decision] | [Date] | [Reference] |

**Gate:** G6 — Release Readiness

Passing G6 does not authorize production deployment. The release must proceed through G7.

---

# 12. Production Authorization — Gate G7

Production authorization is a separate governance decision. The approving authority must consider the release readiness evidence, system classification, material risks, and required specialist approvals.

## 12.1 Authorization Requirements

- [ ] G6 Release Readiness has been completed.
- [ ] Applicable security and quality approvals are recorded.
- [ ] Material residual risks have been escalated.
- [ ] Required exceptions have been formally approved.
- [ ] Deployment and recovery arrangements are accepted.
- [ ] The release owner and deployment owner are identified.
- [ ] No unacceptable risk remains.
- [ ] Required authorization authority has been obtained.

## 12.2 Authorization Matrix

| Classification         | Required Production Authorization                                                                                                  |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Tier 1 — Standard**  | Technical Lead or formally delegated release owner.                                                                                |
| **Tier 2 — Sensitive** | Technical Lead or formally delegated authority after required security and quality approvals. Material risks require CTO approval. |
| **Tier 3 — Critical**  | Explicit CTO authorization following technical, security, and operational readiness reviews.                                       |

The CTO may block any release presenting unacceptable technical, security, operational, legal, or business risk within the organization's engineering responsibility.

## 12.3 Authorization Decision

Select one:

- [ ] **Authorized** — Production deployment is approved.
- [ ] **Authorized with Conditions** — Deployment is approved subject to explicitly recorded conditions within the authority's permitted scope.
- [ ] **Rejected** — Deployment is not authorized.
- [ ] **Deferred** — Authorization is postponed pending additional information or corrective action.

**Authorization Rationale:**

[Explain the decision and any conditions.]

## 12.4 Authorization Record

| Field                         | Details                       |
| ----------------------------- | ----------------------------- |
| Authorized By                 | [Name]                        |
| Role / Authority              | [Role]                        |
| Classification                | [Tier]                        |
| Decision                      | [Decision]                    |
| Authorization Date            | [Date and time with timezone] |
| Conditions                    | [Conditions / None]           |
| Evidence / Approval Reference | [Link]                        |

**Gate:** G7 — Production Authorization

No production deployment may proceed without the required authorization, except under the formally governed emergency change procedure.

---

# 13. Deployment Execution Record

Complete during or immediately after deployment.

## 13.1 Deployment Details

| Field                            | Details                                                  |
| -------------------------------- | -------------------------------------------------------- |
| Actual Deployment Date           | [Date]                                                   |
| Actual Start Time                | [Time and timezone]                                      |
| Actual Completion Time           | [Time and timezone]                                      |
| Deployment Owner                 | [Name]                                                   |
| Executing Personnel / Automation | [Names / Pipeline]                                       |
| Artifact Deployed                | [Version / Digest]                                       |
| Target Environment               | Production                                               |
| Deployment Result                | [Successful / Failed / Partially Successful / Recovered] |
| Deployment Evidence              | [Link]                                                   |

## 13.2 Execution Checklist

- [ ] Deployment was executed by authorized personnel or approved automation.
- [ ] The authorized artifact was deployed.
- [ ] Deployment steps followed the approved procedure.
- [ ] Required configuration was applied.
- [ ] Required database and infrastructure changes were executed.
- [ ] Deployment logs and evidence were retained.
- [ ] Unexpected events were recorded.
- [ ] Recovery was initiated if required.
- [ ] Actual deployment outcome was communicated.

**Execution Notes:**

[Record deviations, unexpected events, and relevant operational observations.]

## 13.3 Deployment Deviations

| Deviation ID | Description   | Impact   | Action Taken | Approved By        |
| ------------ | ------------- | -------- | ------------ | ------------------ |
| DEV-001      | [Description] | [Impact] | [Action]     | [Name / Reference] |

Any material deviation from the authorized release scope or deployment plan must be assessed and approved through the applicable change and exception processes.

---

# 14. Post-Deployment Verification

## 14.1 Technical Verification

- [ ] Application starts and operates as expected.
- [ ] Health and readiness checks pass.
- [ ] Critical user workflows function correctly.
- [ ] Relevant APIs and integrations operate correctly.
- [ ] Database connectivity and integrity are verified.
- [ ] Required background jobs and scheduled tasks operate correctly.
- [ ] Authentication and authorization function correctly.
- [ ] No critical deployment errors are observed.
- [ ] Monitoring and logging are functioning.
- [ ] Relevant performance and availability indicators are acceptable.

## 14.2 Security Verification

- [ ] Production security configuration is correct.
- [ ] No unintended public or administrative exposure has been introduced.
- [ ] Access controls operate as expected.
- [ ] Secrets and credentials are not exposed.
- [ ] Security monitoring is functioning where required.
- [ ] Relevant security-sensitive workflows have been verified.
- [ ] No new critical security issue has been identified.

## 14.3 User and Business Verification

- [ ] Released functionality behaves as expected.
- [ ] Critical business workflows have been verified.
- [ ] User-facing changes are available as intended.
- [ ] Relevant business owner acceptance has been obtained where required.
- [ ] Known limitations have been communicated.
- [ ] Support teams have confirmed readiness.

## 14.4 Verification Results

| Verification             | Expected Result | Actual Result | Evidence    | Status        |
| ------------------------ | --------------- | ------------- | ----------- | ------------- |
| Application health       | [Expected]      | [Actual]      | [Reference] | [Pass / Fail] |
| Critical workflows       | [Expected]      | [Actual]      | [Reference] | [Status]      |
| API / integration checks | [Expected]      | [Actual]      | [Reference] | [Status]      |
| Database validation      | [Expected]      | [Actual]      | [Reference] | [Status]      |
| Monitoring and alerts    | [Expected]      | [Actual]      | [Reference] | [Status]      |
| Security checks          | [Expected]      | [Actual]      | [Reference] | [Status]      |

**Post-Deployment Outcome:**

[Successful / Successful with Issues / Failed / Recovery Executed.]

**Issues Identified:**

[Describe issues and reference incidents or corrective actions.]

---

# 15. Operational Acceptance — Gate G8

Operational acceptance confirms that the system or release has been transitioned into its intended operational ownership and that the required operational arrangements are in place.

It is distinct from production authorization and does not mean that every future operational risk has been eliminated.

## 15.1 Operational Acceptance Checklist

- [ ] Production deployment outcome is verified.
- [ ] Service ownership is confirmed.
- [ ] Operational documentation is available.
- [ ] Monitoring and alerting are operational.
- [ ] Incident escalation and response arrangements are known.
- [ ] Backup and recovery arrangements are confirmed.
- [ ] Relevant runbooks and support instructions are available.
- [ ] Known issues and accepted limitations are recorded.
- [ ] Required knowledge transfer is complete.
- [ ] Required support and maintenance responsibilities are assigned.
- [ ] Relevant release records and evidence are retained.

## 15.2 Operational Acceptance Decision

Select one:

- [ ] **Accepted** — Operational ownership and applicable requirements are satisfied.
- [ ] **Accepted with Conditions** — Operational acceptance is granted subject to documented actions and ownership.
- [ ] **Not Accepted** — Material operational requirements remain unsatisfied.
- [ ] **Further Review Required** — Additional operational verification or handover is necessary.

**Acceptance Rationale:**

[Explain the decision.]

**Outstanding Operational Actions:**

| Action ID | Description   | Owner   | Target Date | Status   |
| --------- | ------------- | ------- | ----------- | -------- |
| OPS-001   | [Description] | [Owner] | [Date]      | [Status] |
| OPS-002   | [Description] | [Owner] | [Date]      | [Status] |

## 15.3 Operational Acceptance Sign-Off

| Role                                                | Name   | Decision   | Date   | Evidence    |
| --------------------------------------------------- | ------ | ---------- | ------ | ----------- |
| System / Service Owner                              | [Name] | [Decision] | [Date] | [Reference] |
| Technical Lead                                      | [Name] | [Decision] | [Date] | [Reference] |
| Operations / Infrastructure Owner, where applicable | [Name] | [Decision] | [Date] | [Reference] |

**Gate:** G8 — Operational Acceptance

---

# 16. Emergency Release Supplement

Complete this section when the release is executed through an authorized emergency change process.

Emergency release procedures may accelerate normal review and authorization activities only within the boundaries of the applicable governance requirements. They do not authorize uncontrolled production changes.

## 16.1 Emergency Information

| Field                      | Details                   |
| -------------------------- | ------------------------- |
| Emergency Release ID       | [Identifier]              |
| Related Incident           | [Incident ID / Reference] |
| Emergency Reason           | [Description]             |
| Business / Security Impact | [Impact]                  |
| Requested By               | [Name]                    |
| Authorized By              | [Name / Role]             |
| Emergency Deployment Owner | [Name]                    |
| Deployment Time            | [Date and time]           |

## 16.2 Emergency Verification

- [ ] Emergency justification is documented.
- [ ] Required emergency authority has approved the change.
- [ ] Minimum necessary scope is identified.
- [ ] Available technical and security verification has been completed.
- [ ] Deployment and recovery arrangements have been considered.
- [ ] Relevant stakeholders have been informed where feasible.
- [ ] Deployment evidence is retained.
- [ ] Deferred reviews and verification activities are recorded.
- [ ] Retrospective review is assigned.

## 16.3 Retrospective Review

| Field                      | Details          |
| -------------------------- | ---------------- |
| Retrospective Review Owner | [Name]           |
| Required Review Activities | [Activities]     |
| Target Review Date         | [Date / Trigger] |
| Findings                   | [Reference]      |
| Corrective Actions         | [Reference]      |
| Closure Approval           | [Name / Role]    |

Emergency deployment does not remove the obligation to complete deferred reviews, document decisions, and address any newly identified risks.

---

# 17. Release Closure

## 17.1 Final Release Status

Select one:

- [ ] Successfully Released and Operationally Accepted.
- [ ] Released with Documented Conditions.
- [ ] Released but Operational Acceptance Pending.
- [ ] Deployment Failed and Recovery Executed.
- [ ] Deployment Cancelled.
- [ ] Release Withdrawn.

## 17.2 Final Release Summary

**Final Version:**

[Version / Tag.]

**Final Artifact Digest:**

[Digest.]

**Actual Deployment Outcome:**

[Summary.]

**Operational Status:**

[Status.]

**Outstanding Risks or Actions:**

[References.]

**Related Incident or Problem Records:**

[References / None.]

**Lessons Learned:**

[Relevant observations and improvement opportunities.]

## 17.3 Closure Checklist

- [ ] Release record is complete.
- [ ] Final source and artifact references are recorded.
- [ ] Production authorization is retained.
- [ ] Deployment execution evidence is retained.
- [ ] Post-deployment verification is recorded.
- [ ] Operational acceptance is recorded or explicitly pending.
- [ ] Known issues and outstanding actions are tracked.
- [ ] Required stakeholders have been informed.
- [ ] Relevant documentation has been updated.
- [ ] Lessons learned or corrective actions have been captured where necessary.

## 17.4 Closure Sign-Off

| Role           | Name   | Decision           | Date   |
| -------------- | ------ | ------------------ | ------ |
| Release Owner  | [Name] | [Closed / Pending] | [Date] |
| Technical Lead | [Name] | [Decision]         | [Date] |
| System Owner   | [Name] | [Decision]         | [Date] |

---

# 18. Evidence Register

Use this register to identify the supporting records for the release.

| Evidence ID | Evidence Description                 | Evidence Location | Owner   | Status                |
| ----------- | ------------------------------------ | ----------------- | ------- | --------------------- |
| EVD-001     | Requirements and acceptance evidence | [Link]            | [Owner] | [Available / Pending] |
| EVD-002     | Code review records                  | [Link]            | [Owner] | [Status]              |
| EVD-003     | Automated test results               | [Link]            | [Owner] | [Status]              |
| EVD-004     | Security review and assessment       | [Link]            | [Owner] | [Status]              |
| EVD-005     | Build and artifact evidence          | [Link]            | [Owner] | [Status]              |
| EVD-006     | Deployment plan and execution record | [Link]            | [Owner] | [Status]              |
| EVD-007     | Database migration evidence          | [Link / N/A]      | [Owner] | [Status]              |
| EVD-008     | Recovery plan and verification       | [Link]            | [Owner] | [Status]              |
| EVD-009     | Monitoring and operational readiness | [Link]            | [Owner] | [Status]              |
| EVD-010     | Production authorization             | [Link]            | [Owner] | [Status]              |
| EVD-011     | Operational acceptance               | [Link]            | [Owner] | [Status]              |
| EVD-012     | Other supporting evidence            | [Link]            | [Owner] | [Status]              |

Evidence must be stored in approved engineering repositories with access controls appropriate to its sensitivity.

---

# 19. Document History

| Version | Date   | Author   | Change Description                  |
| ------- | ------ | -------- | ----------------------------------- |
| 1.0     | [Date] | [Author] | Initial release checklist template. |

---

# Related Engineering Documents

| Document                                                | Purpose                                                                           |
| ------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `02-development-lifecycle/release-management.md`        | Defines release lifecycle, release readiness, authorization, and release records. |
| `02-development-lifecycle/definition-of-done.md`        | Defines completion criteria for development, features, and releases.              |
| `05-quality-assurance/testing-policy.md`                | Defines testing principles and verification requirements.                         |
| `05-quality-assurance/quality-gates.md`                 | Defines mandatory engineering lifecycle gates.                                    |
| `05-quality-assurance/code-review.md`                   | Defines code review requirements.                                                 |
| `06-devops/cicd-standards.md`                           | Defines CI/CD pipeline and artifact controls.                                     |
| `06-devops/deployment-policy.md`                        | Governs production deployment.                                                    |
| `06-devops/environment-management.md`                   | Governs environment configuration and management.                                 |
| `06-devops/infrastructure-standards.md`                 | Defines infrastructure engineering requirements.                                  |
| `07-production-operations/production-readiness.md`      | Defines production readiness and operational acceptance.                          |
| `07-production-operations/monitoring.md`                | Defines monitoring and alerting requirements.                                     |
| `07-production-operations/logging-and-observability.md` | Defines telemetry and observability requirements.                                 |
| `07-production-operations/backup-and-recovery.md`       | Defines backup and restoration requirements.                                      |
| `07-production-operations/incident-management.md`       | Defines incident response and escalation.                                         |
| `01-governance/project-classification.md`               | Determines project risk classification and corresponding controls.                |
| `01-governance/exception-management.md`                 | Governs formal exceptions and risk acceptance.                                    |
| `10-templates/deployment-checklist.md`                  | Provides the detailed deployment execution checklist.                             |
| `10-templates/incident-report.md`                       | Records incidents and associated response activities.                             |

---

**End of Template**

**Template Status:** Draft for Approval

This template becomes an approved reusable engineering artifact only after formal review and approval through the applicable document governance process.
