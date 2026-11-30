# Infrastructure Security Standard

**Document ID:** DI-SEC-INFRA-001  
**Document Owner:** Chief Technology Officer (CTO)  
**Approving Authority:** Chief Technology Officer / Authorized Company Management  
**Version:** 1.0  
**Status:** Draft for Approval  
**Classification:** Internal  
**Review Cycle:** Annually, or following a material infrastructure change or security incident  
**Parent Policy:** `01-governance/engineering-policy.md`

---

## 1. Purpose

This standard establishes the minimum security requirements for infrastructure used to develop, deploy, host, connect, store, and operate Durable Impact's software systems.

It aims to protect infrastructure against unauthorized access, compromise, misconfiguration, data exposure, service disruption, and misuse.

The standard defines security expectations for infrastructure design, provisioning, configuration, administration, monitoring, maintenance, and decommissioning.

## 2. Scope

This standard applies to infrastructure that Durable Impact owns, operates, administers, or is responsible for securing, including:

- Cloud platforms and hosted infrastructure.
- Physical and virtual servers.
- Operating systems and runtime environments.
- Networks, firewalls, gateways, and remote-access mechanisms.
- Containers, container images, and orchestration platforms.
- Databases, storage systems, and backup infrastructure.
- Domain names, DNS, certificates, and network-facing services.
- Deployment systems, CI/CD runners, and infrastructure automation.
- Monitoring, logging, and security-management services.
- Development, testing, staging, and production environments.

It also applies to third-party infrastructure and managed services to the extent of Durable Impact's contractual responsibilities and actual control.

## 3. Standards and Reference Frameworks

Infrastructure security practices must be informed by relevant, recognized standards and guidance, including:

| Reference                           | Application                                                                                 |
| ----------------------------------- | ------------------------------------------------------------------------------------------- |
| ISO/IEC 27001:2022                  | Information security management requirements and governance.                                |
| ISO/IEC 27002:2022                  | Information security controls and implementation guidance.                                  |
| NIST SP 800-53 Rev. 5               | Security and privacy controls for information systems and organizations.                    |
| NIST SP 800-190                     | Container security guidance.                                                                |
| CIS Critical Security Controls v8.1 | Prioritized safeguards for enterprise security.                                             |
| CIS Benchmarks                      | Secure configuration guidance for supported operating systems, platforms, and technologies. |
| NIST SP 800-207                     | Zero Trust Architecture principles where applicable.                                        |

The applicable reference must be selected according to the technology, risk, and purpose of the infrastructure.

These references provide guidance and do not imply that Durable Impact has adopted every control, achieved certification, or undergone independent compliance assessment.

## 4. Infrastructure Security Principles

Infrastructure must be designed and operated according to the following principles:

1. **Secure configuration:** Systems must use secure configurations appropriate to their purpose and exposure.
2. **Least privilege:** Administrative and service permissions must be limited to necessary operations.
3. **Defense in depth:** Important systems must use complementary safeguards rather than rely on a single protective mechanism.
4. **Minimized exposure:** Unnecessary services, ports, interfaces, accounts, and permissions must be removed or disabled.
5. **Environment separation:** Production must be protected from development and testing environments.
6. **Controlled change:** Infrastructure modifications must be authorized, traceable, and verifiable.
7. **Continuous maintenance:** Systems must receive appropriate security updates and configuration reviews.
8. **Resilience:** Infrastructure must be designed to withstand, detect, and recover from reasonably foreseeable failures and attacks.
9. **Shared responsibility:** Cloud and managed-service responsibilities must be understood and implemented by the appropriate parties.
10. **Evidence and accountability:** Material infrastructure security decisions and changes must be documented.

## 5. Infrastructure Ownership and Responsibility

Every production infrastructure environment and material infrastructure component must have an identifiable responsible owner.

The owner is responsible for ensuring that:

- The infrastructure has an identified purpose and accountable technical owner.
- Its security responsibilities are understood.
- Administrative access is appropriately restricted.
- Secure configuration and maintenance are performed.
- Relevant security findings are addressed.
- Monitoring and recovery arrangements are appropriate.
- Infrastructure changes are documented and controlled.

The CTO provides overall technical security oversight and approves infrastructure decisions requiring CTO-level authority.

Infrastructure administration may be delegated to qualified personnel or service providers. Delegation does not remove Durable Impact's accountability for responsibilities it retains.

## 6. Infrastructure Inventory and Asset Management

Infrastructure assets must be identifiable and sufficiently documented to support security oversight, maintenance, incident response, and recovery.

The inventory should cover, where applicable:

- Servers and virtual machines.
- Cloud accounts, subscriptions, projects, and services.
- Network components and externally exposed endpoints.
- Databases and storage resources.
- Container registries and orchestration environments.
- Deployment and automation systems.
- Domains, DNS zones, and certificates.
- Administrative identities and service accounts.
- Critical third-party infrastructure dependencies.

For material assets, records should identify ownership, purpose, environment, classification, exposure, dependencies, provider, and operational status.

Unmanaged or abandoned infrastructure must be identified and appropriately secured, transferred, or decommissioned.

## 7. Secure Configuration and System Hardening

Infrastructure must be configured according to secure baselines appropriate to the operating system, platform, service, and operational requirements.

At a minimum:

- Unnecessary services, software, ports, and protocols must be disabled or removed.
- Default credentials and insecure default accounts must be changed, disabled, or otherwise secured.
- Administrative interfaces must not be exposed unnecessarily.
- Unused accounts and privileges must be removed.
- Secure authentication and authorization mechanisms must be enforced.
- Configuration changes must not introduce avoidable security weaknesses.
- Debugging and development features must not remain enabled in production without justification.
- Security-relevant configurations must be protected against unauthorized modification.

Recognized CIS Benchmarks or equivalent vendor security guidance should be used where appropriate.

Where a baseline cannot be fully applied due to operational constraints, the deviation must be assessed, documented, and treated according to the exception-management process where necessary.

## 8. Network Security

Networks must be designed to restrict unauthorized communication and reduce unnecessary exposure.

Requirements include:

- Network access must be limited to required services and trusted communication paths.
- Inbound and outbound traffic must be controlled according to system purpose and risk.
- Publicly exposed services must be identified and justified.
- Administrative access must use appropriately secured management channels.
- Sensitive infrastructure should be segmented from less trusted environments where the architecture and risk justify it.
- Databases, internal services, and management interfaces must not be exposed publicly without an approved and adequately protected requirement.
- Network security controls must prevent unauthorized access between environments and system components.
- Network changes affecting security boundaries must be reviewed and authorized.

Firewalls, security groups, network access controls, private networking, gateways, and equivalent mechanisms must be configured according to the infrastructure architecture.

Network segmentation should be based on actual trust boundaries and security requirements rather than arbitrary network complexity.

## 9. Remote and Administrative Access

Remote administration must use secure, authenticated, and controlled access mechanisms.

Administrative access must:

- Be granted only to authorized individuals or services.
- Follow least-privilege principles.
- Use strong authentication appropriate to the risk.
- Require multi-factor authentication for privileged access where supported and appropriate.
- Avoid shared administrative accounts where individual accountability is required.
- Use secure protocols and protected management channels.
- Be revoked promptly when no longer required.
- Be logged sufficiently to support accountability and investigation.

Privileged credentials, administrative keys, and access tokens must be protected against unauthorized disclosure.

Emergency or break-glass access must be restricted, protected, documented, and reviewed after use.

Detailed identity, authentication, and privileged-access requirements are defined in `04-security/identity-and-access-management.md`.

## 10. Cloud and Managed-Service Security

Cloud and managed-service infrastructure must be secured according to the shared-responsibility model applicable to each service.

Before using or materially expanding a cloud service, the responsible owner must understand:

- Which security controls are provided by the service provider.
- Which controls remain the responsibility of Durable Impact.
- The provider's administrative access and support arrangements.
- Data storage and processing locations.
- Identity and access-management capabilities.
- Logging, monitoring, and incident-notification capabilities.
- Backup, recovery, and service continuity arrangements.
- Relevant contractual and regulatory obligations.

Cloud resources must be configured to prevent unintended public exposure and unauthorized access.

Administrative access to cloud accounts, subscriptions, and projects must be restricted and monitored appropriately.

Security-sensitive cloud configuration must not rely solely on provider defaults without assessing their suitability.

## 11. Operating System and Platform Security

Operating systems, virtualization platforms, and infrastructure services must be maintained in supported and appropriately secured configurations.

Requirements include:

- Use supported operating system and platform versions.
- Apply security patches according to risk and urgency.
- Remove unnecessary packages, services, and administrative utilities.
- Restrict privileged operating-system access.
- Protect system configuration and critical files.
- Configure appropriate host-level security controls.
- Monitor relevant security events.
- Maintain secure time synchronization where required for authentication, logging, and incident investigation.
- Plan migration or compensating safeguards for unsupported systems.

End-of-life software and platforms must not remain in production without a documented risk assessment, appropriate compensating measures, and an approved remediation or migration plan.

## 12. Container and Orchestration Security

Where containers or orchestration platforms are used, their security must be addressed throughout image creation, distribution, deployment, and operation.

At a minimum:

- Container images must originate from trusted sources.
- Images must be maintained and assessed for known vulnerabilities.
- Unnecessary packages and tools should be excluded from production images.
- Containers should run with the least privileges required.
- Privileged container execution must be avoided unless justified.
- Sensitive configuration and secrets must not be embedded in images.
- Container registries must have appropriate access controls.
- Runtime access between containers and host systems must be restricted.
- Network communication must be limited according to application requirements.
- Orchestration control planes and management interfaces must be protected.
- Container lifecycle and image update practices must be defined.

Where Kubernetes or another orchestration platform is used, the relevant vendor security guidance and recognized hardening recommendations must inform configuration.

Container security must be assessed in the context of the entire platform, including hosts, registries, networks, secrets, and deployment processes.

## 13. Infrastructure as Code and Automation

Infrastructure provisioned or managed through code and automation must follow the same security and change-control requirements as manually managed infrastructure.

Requirements include:

- Infrastructure definitions must be maintained in controlled version repositories.
- Changes must receive appropriate review before production application.
- Secrets must not be embedded in infrastructure definitions or committed to source control.
- Privileges granted to automation must be restricted to required operations.
- Automated deployment credentials must be protected and appropriately scoped.
- Configuration drift must be identified and assessed where relevant.
- Infrastructure changes must be traceable to their source and authorization.
- Destructive or high-impact changes must include appropriate validation and recovery considerations.

Automation must not bypass security approval or introduce uncontrolled production changes.

## 14. Secrets and Key Management

Infrastructure secrets include administrative credentials, API keys, database passwords, private keys, certificates, service tokens, and cryptographic keys.

They must be:

- Stored using appropriately protected secret-management mechanisms.
- Accessible only to authorized users and services.
- Excluded from source repositories, container images, logs, and public configuration.
- Rotated or revoked when exposure is suspected or confirmed.
- Managed through controlled provisioning and decommissioning processes.
- Protected against unauthorized modification or extraction.

Cryptographic keys must have appropriate ownership, access restrictions, backup or recovery arrangements where necessary, and lifecycle management.

The security of a secret-management solution must be assessed according to the sensitivity and operational importance of the secrets it protects.

## 15. Environment Separation

Development, testing, staging, and production environments must be separated to prevent unauthorized access, accidental changes, and unintended data exposure.

The degree of separation must reflect system classification and operational risk.

At a minimum:

- Production access must be restricted to authorized personnel.
- Development and testing credentials must not grant unnecessary production privileges.
- Production secrets must not be reused indiscriminately across environments.
- Network and access boundaries must prevent unauthorized movement between environments.
- Production data must not be copied into non-production environments without appropriate authorization and protection.
- Production deployments must follow controlled release and deployment processes.
- Non-production systems must not be permitted to weaken production security through shared credentials or unrestricted trust relationships.

Logical separation may be sufficient for some systems, while higher-risk environments may require stronger account, network, or infrastructure isolation.

## 16. Vulnerability and Patch Management

Infrastructure vulnerabilities must be identified, assessed, prioritized, and remediated according to their severity and operational impact.

Sources of vulnerability information may include:

- Vendor security advisories.
- Operating system and package security updates.
- Infrastructure and configuration assessments.
- Vulnerability scanning.
- Cloud-provider security findings.
- Penetration tests and security reviews.
- Threat intelligence and incident findings.

Remediation priority must consider exploitability, exposure, severity, available mitigations, and the criticality of affected systems.

Critical or actively exploited vulnerabilities affecting exposed or critical infrastructure require immediate escalation and appropriate containment or remediation.

Where immediate remediation is not possible, compensating controls and an approved remediation plan must be documented.

Detailed vulnerability lifecycle requirements are defined in `04-security/vulnerability-management.md`.

## 17. Infrastructure Monitoring and Logging

Infrastructure must generate sufficient security and operational telemetry to detect relevant threats, investigate failures, and support accountability.

Depending on system classification and risk, monitoring should cover:

- Administrative authentication and access.
- Privileged operations.
- Configuration and permission changes.
- Network security events.
- Service availability and unexpected behavior.
- Resource and capacity anomalies.
- Security alerts from cloud and infrastructure providers.
- Relevant host, container, and platform events.

Logs must be protected against unauthorized access, modification, and deletion.

Sensitive credentials and unnecessary personal information must not be recorded.

Monitoring must be proportionate to infrastructure criticality and supported by defined escalation and response arrangements.

Detailed observability and incident requirements are defined in:

- `07-production-operations/monitoring.md`
- `07-production-operations/logging-and-observability.md`
- `07-production-operations/incident-management.md`

## 18. Infrastructure Resilience and Recovery

Infrastructure must be designed to support availability and recovery requirements appropriate to the system's criticality.

The design must consider:

- Hardware, platform, and service failures.
- Loss of network connectivity.
- Provider outages and service termination.
- Unauthorized changes and infrastructure compromise.
- Data corruption and accidental deletion.
- Failure of critical dependencies.
- Recovery of administrative access and infrastructure configuration.

Backups, recovery mechanisms, and continuity arrangements must be appropriate to the system's recovery objectives.

Backup protection must include safeguards against unauthorized access, modification, and deletion.

Backup and recovery requirements are defined in `07-production-operations/backup-and-recovery.md` and `07-production-operations/disaster-recovery.md`.

## 19. Infrastructure Change and Configuration Management

Infrastructure changes must be controlled according to their security and operational impact.

Material changes to network exposure, identity configuration, production access, security controls, storage, hosting, or critical dependencies must receive appropriate review before implementation.

Change records should identify:

- The affected infrastructure.
- The purpose and scope of the change.
- The responsible owner.
- Security and operational implications.
- Required approvals.
- Validation and recovery considerations.
- Implementation outcome.

Emergency changes may follow the approved emergency change process, with appropriate retrospective review and evidence.

Configuration drift, unauthorized changes, and unexplained deviations from approved configurations must be investigated.

## 20. Third-Party Infrastructure and Shared Responsibility

Where infrastructure is operated by external providers, Durable Impact must understand and manage the security responsibilities it retains.

Provider selection and ongoing use must consider:

- Security capabilities and relevant assurance evidence.
- Data protection and processing arrangements.
- Administrative access and support mechanisms.
- Vulnerability and patch-management responsibilities.
- Incident notification and cooperation.
- Backup, recovery, and availability commitments.
- Subcontracting and service dependencies.
- Exit, migration, and data retrieval arrangements.

Provider security claims must be assessed according to their scope, relevance, and supporting evidence.

A provider's certifications or compliance statements must not be treated as proof that Durable Impact's own environment is adequately configured or secure.

## 21. Infrastructure Decommissioning

Infrastructure that is no longer required must be securely decommissioned.

Decommissioning must consider:

- Removal of unnecessary public exposure and network access.
- Revocation of administrative credentials, keys, certificates, and service accounts.
- Secure disposal or sanitization of storage media and retained data.
- Removal of DNS records and obsolete endpoints.
- Deactivation of cloud resources, subscriptions, and integrations.
- Preservation of records subject to retention requirements.
- Transfer or closure of operational ownership.
- Verification that dependent systems remain functional and secure.

Decommissioning must not leave unmanaged resources, active credentials, or publicly accessible services behind.

## 22. Risk Management and Exceptions

Infrastructure security risks must be assessed according to the classification and operational importance of the affected system.

Material risks must have an identified owner, documented treatment, and appropriate escalation.

Any deviation from a mandatory infrastructure security requirement must follow:

`01-governance/exception-management.md`

Exceptions must be justified, time-bound, supported by appropriate compensating controls, and approved by the authority defined in the governance framework.

No exception may override applicable legal, regulatory, or contractual obligations without the necessary lawful authorization.

## 23. Compliance and Assurance

Infrastructure security must be subject to appropriate verification and oversight.

Assurance activities may include:

- Secure configuration reviews.
- Infrastructure and cloud security assessments.
- Vulnerability scanning.
- Access and privilege reviews.
- Network exposure assessments.
- Container and image assessments.
- Infrastructure-as-code reviews.
- Independent security testing where justified.
- Provider assurance reviews.

The scope and frequency of assurance activities must reflect the infrastructure's classification, exposure, complexity, and risk.

Material findings must be documented, assigned, tracked, and resolved or formally treated.

## 24. Non-Compliance

Failure to comply with this standard may constitute an engineering governance violation.

Depending on severity, corrective action may include:

- Restricting or disabling exposed services.
- Revoking compromised or unnecessary access.
- Reconfiguring affected infrastructure.
- Applying security updates.
- Isolating compromised systems.
- Conducting additional security assessment.
- Replacing unsupported or insecure components.
- Implementing approved compensating controls.
- Escalating incidents or material risks to the CTO.

Production infrastructure must not knowingly remain exposed to unacceptable risk solely for reasons of convenience or delivery pressure.

## 25. Related Documents

This standard must be read alongside:

- `01-governance/engineering-policy.md`
- `01-governance/engineering-governance.md`
- `01-governance/project-classification.md`
- `01-governance/exception-management.md`
- `02-development-lifecycle/architecture-approval.md`
- `02-development-lifecycle/release-management.md`
- `03-architecture/architecture-principles.md`
- `03-architecture/application-structure.md`
- `03-architecture/database-standards.md`
- `04-security/security-governance.md`
- `04-security/secure-coding.md`
- `04-security/application-security.md`
- `04-security/identity-and-access-management.md`
- `04-security/data-protection.md`
- `04-security/threat-modeling.md`
- `04-security/vulnerability-management.md`
- `04-security/security-review-checklist.md`
- `06-devops/git-workflow.md`
- `06-devops/cicd-standards.md`
- `06-devops/deployment-policy.md`
- `06-devops/environment-management.md`
- `06-devops/infrastructure-standards.md`
- `07-production-operations/production-readiness.md`
- `07-production-operations/monitoring.md`
- `07-production-operations/logging-and-observability.md`
- `07-production-operations/incident-management.md`
- `07-production-operations/backup-and-recovery.md`
- `07-production-operations/disaster-recovery.md`

## 26. Document Control and Approval

This document is maintained in the Durable Impact Engineering repository. Changes must be reviewed and approved by the appropriate authority before becoming effective.

### Revision History

| Version | Date    | Description                              | Status             |
| ------- | ------- | ---------------------------------------- | ------------------ |
| 1.0     | Pending | Initial infrastructure security standard | Draft for Approval |

### Approval

| Role                                       | Name    | Approval Date | Status  |
| ------------------------------------------ | ------- | ------------- | ------- |
| Chief Technology Officer                   | Pending | Pending       | Pending |
| Authorized Company Management, if required | Pending | Pending       | Pending |
