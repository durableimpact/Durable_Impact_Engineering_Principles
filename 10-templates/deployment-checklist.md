# Deployment Checklist

| Field                   | Value                                                                    |
| ----------------------- | ------------------------------------------------------------------------ |
| **Document Type**       | Reusable Engineering Template                                            |
| **Template ID**         | DI-TPL-DEP-001                                                           |
| **Version**             | 1.0                                                                      |
| **Status**              | Draft for Approval                                                       |
| **Document Owner**      | Chief Technology Officer (CTO)                                           |
| **Approving Authority** | According to applicable deployment and change authorization requirements |
| **Classification**      | Internal                                                                 |
| **Effective Date**      | Upon formal approval                                                     |
| **Parent Standard**     | `06-devops/deployment-policy.md`                                         |

---

# Instructions for Use

This checklist provides a controlled execution record for deploying application, infrastructure, database, configuration, and other technical changes into a target environment.

It is intended to ensure that deployments are:

- Authorized and traceable.
- Executed using verified release artifacts.
- Performed through controlled procedures.
- Supported by appropriate configuration and infrastructure.
- Protected by suitable recovery arrangements.
- Verified after deployment.
- Documented with sufficient evidence for audit and troubleshooting.

This template complements `10-templates/release-checklist.md`.

The distinction is important:

- **Release checklist:** Establishes whether a release is ready and authorized.
- **Deployment checklist:** Records how the authorized change is executed and verified.

## Completion Rules

1. Complete one deployment record for each controlled deployment activity.
2. Identify the exact target environment and deployment artifact.
3. Confirm the applicable production authorization before execution.
4. Assign an execution owner and identify any required supporting personnel.
5. Complete all applicable pre-deployment checks.
6. Record actual execution results, deviations, and failures.
7. Verify application and infrastructure behavior after deployment.
8. Record recovery actions if deployment fails.
9. Retain deployment logs and supporting evidence.
10. Apply the emergency deployment procedure when normal execution cannot reasonably be followed.

Use the following status values:

- **Pass:** Requirement satisfied and evidence available.
- **Fail:** Requirement not satisfied.
- **Pending:** Not yet completed.
- **N/A:** Not applicable, with justification.
- **Blocked:** Deployment must not proceed until the issue is resolved or formally authorized.

A deployment must not proceed when mandatory authorization, security, or recovery prerequisites are missing.

---

# 1. Deployment Identification

## 1.1 General Information

| Field                            | Details                                                                       |
| -------------------------------- | ----------------------------------------------------------------------------- |
| Deployment ID                    | [Unique identifier]                                                           |
| Related Release ID               | [Release identifier]                                                          |
| Project / Application            | [Name]                                                                        |
| System Owner                     | [Name / Role]                                                                 |
| Technical Lead                   | [Name / Role]                                                                 |
| Deployment Owner                 | [Name / Role]                                                                 |
| Executing Personnel / Automation | [Names / Pipeline]                                                            |
| Project Classification           | [Tier 1 / Tier 2 / Tier 3]                                                    |
| Deployment Type                  | [Application / Database / Infrastructure / Configuration / Combined / Other]  |
| Deployment Environment           | [Development / Test / Staging / Production / Other]                           |
| Deployment Strategy              | [Standard / Rolling / Blue-Green / Canary / Feature Flag / Other]             |
| Deployment Status                | [Planned / Ready / In Progress / Successful / Failed / Recovered / Cancelled] |

## 1.2 Schedule

| Field                         | Details                                     |
| ----------------------------- | ------------------------------------------- |
| Planned Start                 | [Date and time with timezone]               |
| Planned Completion            | [Date and time with timezone]               |
| Actual Start                  | [Date and time with timezone]               |
| Actual Completion             | [Date and time with timezone]               |
| Maintenance Window            | [Window / Not Required]                     |
| Expected Service Interruption | [None / Limited / Planned Downtime / Other] |
| Deployment Duration Estimate  | [Estimate]                                  |

## 1.3 Deployment Purpose

**Objective:**

[Explain what the deployment is intended to accomplish.]

**Scope:**

[Identify applications, services, infrastructure, databases, configurations, or other components being deployed.]

**Expected Outcome:**

[Describe the expected technical and operational state after deployment.]

**Out of Scope:**

[Identify changes intentionally excluded from this deployment.]

---

# 2. Authorization and Change Control

## 2.1 Required Authorization

| Authorization Item                        | Reference / Evidence          | Status   |
| ----------------------------------------- | ----------------------------- | -------- |
| Approved release record, where applicable | [Reference]                   | [Status] |
| Required production authorization         | [Reference]                   | [Status] |
| Approved change record                    | [Reference]                   | [Status] |
| Required security approval                | [Reference / N/A with reason] | [Status] |
| Required infrastructure approval          | [Reference / N/A with reason] | [Status] |
| Required database change approval         | [Reference / N/A with reason] | [Status] |
| Required business approval                | [Reference / N/A with reason] | [Status] |
| Required exception approval               | [Reference / N/A]             | [Status] |

## 2.2 Authorization Verification

- [ ] The deployment is within the approved release or change scope.
- [ ] The target environment is correct.
- [ ] The deployment owner is authorized.
- [ ] Required technical and security approvals are recorded.
- [ ] Required change authorization has been obtained.
- [ ] Any approved conditions are understood and assigned.
- [ ] No material unapproved changes have been introduced.
- [ ] The applicable deployment procedure is available.

**Authorization Decision:**

[Authorized / Not Authorized / Deferred.]

**Authorized By:**

[Name / Role.]

**Authorization Reference:**

[Link to approval record.]

**Deployment Hold Conditions:**

[Conditions that would prevent execution.]

---

# 3. Deployment Scope and Impact

## 3.1 Components Affected

| Component                | Change        | Expected Impact | Owner   |
| ------------------------ | ------------- | --------------- | ------- |
| [Application / Service]  | [Description] | [Impact]        | [Owner] |
| [Database]               | [Description] | [Impact]        | [Owner] |
| [Infrastructure]         | [Description] | [Impact]        | [Owner] |
| [Configuration]          | [Description] | [Impact]        | [Owner] |
| [Integration / Provider] | [Description] | [Impact]        | [Owner] |

## 3.2 Impact Assessment

- [ ] User impact has been assessed.
- [ ] Service availability impact has been considered.
- [ ] Database and data integrity risks have been assessed.
- [ ] External integration dependencies have been considered.
- [ ] Security and access implications have been reviewed.
- [ ] Infrastructure capacity and compatibility have been considered.
- [ ] Deployment sequencing dependencies are documented.
- [ ] Recovery implications are understood.
- [ ] Required stakeholder communication has been planned.

**Impact Summary:**

[Describe the expected impact and any operational constraints.]

## 3.3 Deployment Dependencies

| Dependency                      | Required State | Verification Method | Owner   | Status   |
| ------------------------------- | -------------- | ------------------- | ------- | -------- |
| [Database / Service / Provider] | [State]        | [Method]            | [Owner] | [Status] |
| [Dependency]                    | [State]        | [Method]            | [Owner] | [Status] |

---

# 4. Artifact and Source Verification

## 4.1 Deployment Artifact

| Field             | Details                              |
| ----------------- | ------------------------------------ |
| Artifact Name     | [Name]                               |
| Artifact Version  | [Version]                            |
| Artifact Location | [Registry / Repository / Storage]    |
| Artifact Digest   | [Digest]                             |
| Source Repository | [Repository]                         |
| Source Commit     | [Commit SHA]                         |
| Release Tag       | [Tag]                                |
| Build ID          | [Pipeline execution]                 |
| Build Provenance  | [Reference / N/A with justification] |

## 4.2 Verification Checklist

- [ ] Artifact corresponds to the approved release.
- [ ] Artifact originates from the intended source commit.
- [ ] Build completed successfully.
- [ ] Required automated quality checks passed.
- [ ] Required security scans completed.
- [ ] Artifact integrity has been verified.
- [ ] Required signatures or attestations have been verified where applicable.
- [ ] Artifact is retrieved from an approved source.
- [ ] The correct version has been selected for the target environment.
- [ ] No unauthorized modification has occurred after verification.

**Verification Evidence:**

[Link to artifact metadata, digest, build logs, provenance, and verification results.]

The deployment process should promote the same verified artifact through environments rather than rebuilding different artifacts for each environment.

---

# 5. Pre-Deployment Environment Checks

## 5.1 Environment Availability

- [ ] Target environment is available.
- [ ] Required compute and storage resources are available.
- [ ] Required network connectivity is available.
- [ ] DNS resolution is correct where applicable.
- [ ] TLS certificates are valid where applicable.
- [ ] Required infrastructure services are operational.
- [ ] Required databases and external services are reachable.
- [ ] Deployment tooling and automation are available.
- [ ] Monitoring and logging are operational.
- [ ] No unresolved environment issue prevents deployment.

## 5.2 Environment Configuration

- [ ] Environment-specific configuration has been validated.
- [ ] Required configuration variables are present.
- [ ] Configuration values meet expected schema and format requirements.
- [ ] Production-only settings are correctly applied where applicable.
- [ ] Debug and development-only features are disabled where inappropriate.
- [ ] Required secrets are available through approved secret-management mechanisms.
- [ ] Secrets are not embedded in deployment scripts, source code, or logs.
- [ ] Service identities and permissions are correctly configured.
- [ ] No unintended configuration drift has been identified.
- [ ] Configuration changes are documented.

**Configuration Reference:**

[Link to the approved configuration record. Never paste secret values into this document.]

## 5.3 Access and Permissions

- [ ] Deployment identity is authorized.
- [ ] Required permissions are scoped to the deployment task.
- [ ] Administrative access is controlled.
- [ ] Required service accounts are available.
- [ ] Access to production credentials is restricted.
- [ ] Temporary permissions have an expiry or removal plan.
- [ ] Deployment activity can be attributed to an identity.

**Access Verification Notes:**

[Describe relevant access and identity checks.]

---

# 6. Pre-Deployment Backup and Recovery Readiness

Complete this section according to the nature and risk of the deployment.

## 6.1 Backup Requirements

- [ ] Relevant data and system assets have been identified.
- [ ] Required backups are available.
- [ ] Backup integrity and suitability have been assessed.
- [ ] Required recovery points are understood.
- [ ] Backup storage is accessible to authorized recovery personnel.
- [ ] Required encryption keys and recovery credentials are available through approved mechanisms.
- [ ] Backup completion evidence is retained.
- [ ] No backup requirement has been omitted without justification.

**Backup Reference:**

[Backup identifier, timestamp, location reference, and verification evidence. Do not expose sensitive storage credentials.]

## 6.2 Recovery Readiness

- [ ] Recovery procedure is documented.
- [ ] Recovery owner is assigned.
- [ ] Recovery triggers are defined.
- [ ] Previous stable application artifact is available where needed.
- [ ] Configuration recovery is addressed.
- [ ] Database recovery implications are understood.
- [ ] External service side effects are considered.
- [ ] Recovery steps are feasible for the current environment.
- [ ] Required recovery dependencies are available.

**Recovery Plan:**

[Link to runbook or describe the recovery procedure.]

**Recovery Decision Authority:**

[Name / Role.]

**Recovery Limitations:**

[Identify limitations, dependencies, or conditions that could affect recovery.]

A backup job reporting success is not sufficient evidence that a system can be restored. Where recovery capability is material to the deployment risk, appropriate restoration evidence must be available.

---

# 7. Database and Data Deployment

Complete this section when the deployment modifies a database, data model, stored data, or data-processing behavior.

## 7.1 Database Change Identification

**Database Changes Required?**

[Yes / No]

| Field                   | Details                                         |
| ----------------------- | ----------------------------------------------- |
| Database System         | [Name / Type]                                   |
| Migration Identifier    | [ID / Version]                                  |
| Migration Type          | [Schema / Data / Index / Configuration / Other] |
| Migration File / Script | [Reference]                                     |
| Destructive Operation   | [Yes / No]                                      |
| Expected Data Impact    | [Description]                                   |
| Migration Owner         | [Name]                                          |

## 7.2 Pre-Migration Checks

- [ ] Migration scripts have been reviewed.
- [ ] Migration scripts have been tested in an appropriate environment.
- [ ] Migration order and dependencies are known.
- [ ] Database backup or recovery arrangements are suitable.
- [ ] Database permissions are appropriate.
- [ ] Transaction and locking behavior has been considered.
- [ ] Expected migration duration and service impact are understood.
- [ ] Data integrity constraints have been considered.
- [ ] Application compatibility before and after migration has been assessed.
- [ ] Recovery or forward-fix procedure is documented.

## 7.3 Migration Execution

| Step | Action   | Expected Result | Actual Result | Status   |
| ---- | -------- | --------------- | ------------- | -------- |
| 1    | [Action] | [Result]        | [Actual]      | [Status] |
| 2    | [Action] | [Result]        | [Actual]      | [Status] |
| 3    | [Action] | [Result]        | [Actual]      | [Status] |

**Execution Reference:**

[Migration logs, pipeline execution, or database change record.]

## 7.4 Post-Migration Validation

- [ ] Migration completed successfully.
- [ ] Schema version is correct.
- [ ] Expected records or data transformations are verified.
- [ ] Referential integrity is maintained.
- [ ] Application connectivity is successful.
- [ ] Critical data queries behave correctly.
- [ ] No unexpected data loss or corruption is identified.
- [ ] Migration execution evidence is retained.

**Validation Results:**

[Record actual results and relevant evidence.]

## 7.5 Database Recovery Decision

**Recovery Approach:**

[Restore backup / Forward migration / Corrective migration / Other.]

**Recovery Limitations:**

[Explain any irreversible data transformations, external side effects, or constraints.]

A database migration must not be treated as safely reversible merely because the application artifact can be rolled back.

---

# 8. Infrastructure and Configuration Deployment

Complete when infrastructure, networking, hosting, storage, container, or environment configuration is modified.

## 8.1 Infrastructure Changes

| Resource   | Change        | Deployment Method           | Verification |
| ---------- | ------------- | --------------------------- | ------------ |
| [Resource] | [Description] | [IaC / Manual / Automation] | [Method]     |
| [Resource] | [Description] | [Method]                    | [Method]     |

## 8.2 Infrastructure Checklist

- [ ] Infrastructure changes are within the approved scope.
- [ ] Infrastructure definitions are version-controlled where applicable.
- [ ] Infrastructure changes have been reviewed.
- [ ] Required plans or previews have been inspected.
- [ ] State and deployment credentials are protected.
- [ ] Resource dependencies and creation order are understood.
- [ ] Network and access policies are correct.
- [ ] TLS and DNS changes are validated where applicable.
- [ ] Resource capacity and limits have been considered.
- [ ] Monitoring and alerting are configured.
- [ ] Infrastructure drift has been assessed.
- [ ] Unintended resource destruction or replacement has been ruled out.

## 8.3 Infrastructure Execution Record

| Step | Action   | Result   | Evidence    |
| ---- | -------- | -------- | ----------- |
| 1    | [Action] | [Result] | [Reference] |
| 2    | [Action] | [Result] | [Reference] |

**Infrastructure Execution Notes:**

[Record deviations, failures, or important observations.]

---

# 9. Deployment Execution

## 9.1 Deployment Procedure

**Deployment Runbook:**

[Link to the approved procedure.]

**Execution Method:**

[CI/CD pipeline / Deployment script / Infrastructure automation / Controlled manual procedure / Other.]

**Deployment Pipeline / Job:**

[Identifier / Link.]

**Execution Owner:**

[Name / Role.]

**Supporting Personnel:**

[Names / Roles.]

## 9.2 Deployment Steps

Record the actual deployment sequence. Link to a version-controlled runbook for lengthy procedures.

| Step | Action                        | Responsible Person / Automation | Expected Outcome | Actual Outcome | Status   |
| ---- | ----------------------------- | ------------------------------- | ---------------- | -------------- | -------- |
| 1    | [Pre-deployment action]       | [Owner]                         | [Outcome]        | [Result]       | [Status] |
| 2    | [Deploy artifact]             | [Owner]                         | [Outcome]        | [Result]       | [Status] |
| 3    | [Apply configuration]         | [Owner]                         | [Outcome]        | [Result]       | [Status] |
| 4    | [Apply migrations]            | [Owner]                         | [Outcome]        | [Result]       | [Status] |
| 5    | [Restart / activate services] | [Owner]                         | [Outcome]        | [Result]       | [Status] |
| 6    | [Verify deployment]           | [Owner]                         | [Outcome]        | [Result]       | [Status] |

Add or remove steps according to the actual deployment procedure.

## 9.3 Deployment Execution Checks

- [ ] Correct target environment confirmed.
- [ ] Correct artifact confirmed.
- [ ] Required authorization confirmed.
- [ ] Deployment started by authorized personnel or automation.
- [ ] Deployment logs are available.
- [ ] Deployment sequence followed.
- [ ] Required configuration applied.
- [ ] Required migrations executed.
- [ ] Application and infrastructure changes completed.
- [ ] No unapproved scope changes occurred.
- [ ] Unexpected behavior was documented.
- [ ] Deployment completion communicated.

## 9.4 Execution Outcome

Select one:

- [ ] Successful.
- [ ] Successful with Minor Issues.
- [ ] Partially Successful.
- [ ] Failed.
- [ ] Cancelled.
- [ ] Recovery Executed.

**Execution Summary:**

[Describe the outcome.]

**Unexpected Events:**

[Record relevant issues and references.]

**Actual Deployment Completion Time:**

[Date and time with timezone.]

---

# 10. Post-Deployment Verification

## 10.1 Application Health

- [ ] Application starts successfully.
- [ ] Health checks pass.
- [ ] Readiness checks pass.
- [ ] Critical application workflows operate correctly.
- [ ] Database connectivity is successful.
- [ ] Background workers and scheduled tasks operate correctly.
- [ ] Required integrations are functioning.
- [ ] Authentication and authorization behave as expected.
- [ ] No unexpected service failures are observed.

## 10.2 Infrastructure Health

- [ ] Required infrastructure resources are healthy.
- [ ] Network connectivity is functioning.
- [ ] DNS resolution is correct.
- [ ] TLS configuration is valid.
- [ ] Storage and database services are available.
- [ ] Resource consumption is within expected operational limits.
- [ ] No critical infrastructure alerts are active.

## 10.3 Security Verification

- [ ] Production configuration is secure.
- [ ] Access restrictions are functioning.
- [ ] No unintended administrative or public exposure is identified.
- [ ] Secrets are not exposed.
- [ ] Security-relevant logging is functioning where required.
- [ ] Relevant security controls remain effective.
- [ ] No new critical security issue is identified.

## 10.4 Monitoring and Observability

- [ ] Application logs are being collected.
- [ ] Relevant metrics are available.
- [ ] Distributed traces are available where implemented.
- [ ] Dashboards reflect the deployed version.
- [ ] Relevant alerts are active.
- [ ] Monitoring can detect material service degradation.
- [ ] Telemetry collection failures have been considered.

## 10.5 Verification Results

| Verification            | Expected Result | Actual Result | Evidence    | Status   |
| ----------------------- | --------------- | ------------- | ----------- | -------- |
| Application health      | [Expected]      | [Actual]      | [Reference] | [Status] |
| Database connectivity   | [Expected]      | [Actual]      | [Reference] | [Status] |
| Critical workflows      | [Expected]      | [Actual]      | [Reference] | [Status] |
| API / integrations      | [Expected]      | [Actual]      | [Reference] | [Status] |
| Infrastructure health   | [Expected]      | [Actual]      | [Reference] | [Status] |
| Security checks         | [Expected]      | [Actual]      | [Reference] | [Status] |
| Monitoring and alerting | [Expected]      | [Actual]      | [Reference] | [Status] |

**Verification Owner:**

[Name / Role.]

**Verification Outcome:**

[Pass / Pass with Issues / Fail.]

---

# 11. Recovery and Rollback Execution

Complete this section if deployment fails, causes unacceptable degradation, or requires recovery.

## 11.1 Recovery Decision

**Was recovery required?**

[Yes / No]

If yes:

| Field                  | Details                                                     |
| ---------------------- | ----------------------------------------------------------- |
| Recovery Trigger       | [Description]                                               |
| Decision Date and Time | [Date and time]                                             |
| Decision Authority     | [Name / Role]                                               |
| Recovery Owner         | [Name / Role]                                               |
| Recovery Strategy      | [Rollback / Roll-forward / Redeployment / Failover / Other] |
| Related Incident       | [Incident ID / Reference]                                   |

## 11.2 Recovery Execution

| Step | Action   | Expected Outcome | Actual Outcome | Status   |
| ---- | -------- | ---------------- | -------------- | -------- |
| 1    | [Action] | [Outcome]        | [Result]       | [Status] |
| 2    | [Action] | [Outcome]        | [Result]       | [Status] |
| 3    | [Action] | [Outcome]        | [Result]       | [Status] |

## 11.3 Recovery Verification

- [ ] Previous or recovered application state is available.
- [ ] Database integrity is verified.
- [ ] Configuration is correct.
- [ ] External integrations are functioning.
- [ ] Critical user workflows are verified.
- [ ] Monitoring and alerting are operational.
- [ ] Data loss or inconsistency has been assessed.
- [ ] Relevant stakeholders have been informed.
- [ ] Recovery evidence has been retained.

**Recovery Outcome:**

[Successful / Partially Successful / Failed.]

**Residual Issues:**

[Describe unresolved problems.]

**Follow-up Actions:**

[Link to incident, problem, or corrective action records.]

---

# 12. Deviations and Incident Escalation

## 12.1 Deployment Deviations

| Deviation ID | Description   | Impact   | Action Taken | Authorization / Reference |
| ------------ | ------------- | -------- | ------------ | ------------------------- |
| DEV-001      | [Description] | [Impact] | [Action]     | [Reference]               |
| DEV-002      | [Description] | [Impact] | [Action]     | [Reference]               |

Deviations must be documented and handled through the applicable change, exception, or incident management process.

## 12.2 Incident Escalation

**Was an incident triggered by or discovered during deployment?**

[Yes / No]

If yes:

| Field                      | Details                         |
| -------------------------- | ------------------------------- |
| Incident ID                | [Identifier]                    |
| Incident Severity          | [SEV-1 / SEV-2 / SEV-3 / SEV-4] |
| Incident Owner / Commander | [Name]                          |
| Detection Time             | [Date and time]                 |
| Initial Impact             | [Description]                   |
| Immediate Action           | [Description]                   |
| Related Recovery Action    | [Reference]                     |
| Incident Record            | [Link]                          |

**Escalation Notes:**

[Record important decisions, communications, and actions.]

Deployment-related incidents must be managed under `07-production-operations/incident-management.md`. The deployment record should reference the incident rather than duplicating its full investigation.

---

# 13. Communication and Operational Handover

## 13.1 Deployment Communication

- [ ] Relevant stakeholders were informed of deployment start.
- [ ] Required maintenance or interruption notifications were issued.
- [ ] Deployment completion was communicated.
- [ ] Deployment failures or delays were communicated.
- [ ] Relevant users or support teams were informed of material changes.
- [ ] Required provider communications were completed.

**Communication References:**

[Links to announcements, notifications, or communication records.]

## 13.2 Operational Handover

- [ ] Deployment outcome has been communicated to the system owner.
- [ ] Relevant runbooks have been updated.
- [ ] Monitoring and alert ownership are confirmed.
- [ ] Known issues are documented.
- [ ] Outstanding operational actions have assigned owners.
- [ ] Relevant configuration and infrastructure records are updated.
- [ ] Required support personnel have received relevant information.

**Operational Handover Reference:**

[Link to the operational handover or production readiness record.]

---

# 14. Deployment Completion and Acceptance

## 14.1 Completion Checklist

- [ ] Deployment execution is complete.
- [ ] Actual artifact and version are recorded.
- [ ] Deployment outcome is verified.
- [ ] Database and infrastructure changes are verified where applicable.
- [ ] Monitoring and observability are functioning.
- [ ] Security checks are complete.
- [ ] Recovery actions, if any, are recorded.
- [ ] Deviations and incidents are linked.
- [ ] Deployment evidence is retained.
- [ ] Relevant operational handover is complete or explicitly pending.

## 14.2 Deployment Outcome

Select one:

- [ ] **Completed Successfully** — The deployment completed and verification passed.
- [ ] **Completed with Conditions** — The deployment completed, with documented non-blocking issues and assigned follow-up actions.
- [ ] **Failed** — The deployment did not achieve the intended result.
- [ ] **Recovered** — The deployment failed or caused unacceptable impact, and recovery was executed.
- [ ] **Cancelled** — The deployment was stopped before completion.

**Outcome Summary:**

[Explain the final state.]

**Outstanding Actions:**

| Action ID | Description   | Owner   | Target Date | Status   |
| --------- | ------------- | ------- | ----------- | -------- |
| ACT-001   | [Description] | [Owner] | [Date]      | [Status] |
| ACT-002   | [Description] | [Owner] | [Date]      | [Status] |

## 14.3 Deployment Sign-Off

| Role             | Name   | Decision                     | Date   | Evidence    |
| ---------------- | ------ | ---------------------------- | ------ | ----------- |
| Deployment Owner | [Name] | [Completed / Failed / Other] | [Date] | [Reference] |
| Technical Lead   | [Name] | [Accepted / Pending / Other] | [Date] | [Reference] |
| System Owner     | [Name] | [Accepted / Pending / Other] | [Date] | [Reference] |

Deployment completion is not equivalent to production authorization or formal operational acceptance. Those decisions must be recorded through their respective governance gates.

---

# 15. Evidence Register

| Evidence ID | Description                        | Location / Reference | Owner   | Status   |
| ----------- | ---------------------------------- | -------------------- | ------- | -------- |
| EVD-001     | Release and authorization record   | [Link]               | [Owner] | [Status] |
| EVD-002     | Source and artifact identity       | [Link]               | [Owner] | [Status] |
| EVD-003     | Build and artifact verification    | [Link]               | [Owner] | [Status] |
| EVD-004     | Pre-deployment checks              | [Link]               | [Owner] | [Status] |
| EVD-005     | Backup and recovery evidence       | [Link]               | [Owner] | [Status] |
| EVD-006     | Database migration evidence        | [Link / N/A]         | [Owner] | [Status] |
| EVD-007     | Infrastructure deployment evidence | [Link / N/A]         | [Owner] | [Status] |
| EVD-008     | Deployment execution logs          | [Link]               | [Owner] | [Status] |
| EVD-009     | Post-deployment verification       | [Link]               | [Owner] | [Status] |
| EVD-010     | Recovery execution evidence        | [Link / N/A]         | [Owner] | [Status] |
| EVD-011     | Incident and deviation records     | [Link / N/A]         | [Owner] | [Status] |
| EVD-012     | Operational handover               | [Link]               | [Owner] | [Status] |

Evidence must be retained in approved engineering repositories with access controls appropriate to its sensitivity.

---

# 16. Document History

| Version | Date   | Author   | Change Description                     |
| ------- | ------ | -------- | -------------------------------------- |
| 1.0     | [Date] | [Author] | Initial deployment checklist template. |

---

# Related Engineering Documents

| Document                                                | Purpose                                                         |
| ------------------------------------------------------- | --------------------------------------------------------------- |
| `06-devops/deployment-policy.md`                        | Governs deployment planning, execution, recovery, and control.  |
| `06-devops/cicd-standards.md`                           | Defines CI/CD and artifact integrity requirements.              |
| `06-devops/environment-management.md`                   | Defines environment configuration and management.               |
| `06-devops/infrastructure-standards.md`                 | Defines infrastructure engineering and deployment requirements. |
| `06-devops/git-workflow.md`                             | Defines source-control and change collaboration practices.      |
| `02-development-lifecycle/release-management.md`        | Governs release lifecycle and production authorization.         |
| `05-quality-assurance/quality-gates.md`                 | Defines mandatory engineering verification gates.               |
| `05-quality-assurance/testing-policy.md`                | Defines testing and verification requirements.                  |
| `04-security/security-governance.md`                    | Defines security oversight and responsibilities.                |
| `04-security/infrastructure-security.md`                | Defines infrastructure security requirements.                   |
| `04-security/data-protection.md`                        | Defines data protection and privacy requirements.               |
| `07-production-operations/production-readiness.md`      | Defines production readiness and operational acceptance.        |
| `07-production-operations/monitoring.md`                | Defines monitoring and alerting requirements.                   |
| `07-production-operations/logging-and-observability.md` | Defines logging, telemetry, and observability.                  |
| `07-production-operations/incident-management.md`       | Governs incident response and escalation.                       |
| `07-production-operations/backup-and-recovery.md`       | Governs backup and restoration practices.                       |
| `07-production-operations/disaster-recovery.md`         | Governs coordinated recovery of critical technology services.   |
| `01-governance/exception-management.md`                 | Governs formal exceptions and risk acceptance.                  |
| `10-templates/release-checklist.md`                     | Provides the release readiness and authorization record.        |
| `10-templates/incident-report.md`                       | Records incident investigation and response.                    |

---

**End of Template**

**Template Status:** Draft for Approval

This template becomes an approved reusable engineering artifact only after formal review and approval through the applicable document governance process.
