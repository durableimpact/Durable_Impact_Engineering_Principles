# Monitoring Standard

| Document Attribute      | Value                                                                                                                                                                                                                                                                                   |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Document ID**         | DI-OPS-MON-001                                                                                                                                                                                                                                                                          |
| **Title**               | Monitoring Standard                                                                                                                                                                                                                                                                     |
| **Owner**               | Chief Technology Officer (CTO)                                                                                                                                                                                                                                                          |
| **Approving Authority** | CTO                                                                                                                                                                                                                                                                                     |
| **Version**             | 1.0                                                                                                                                                                                                                                                                                     |
| **Status**              | Draft for Approval                                                                                                                                                                                                                                                                      |
| **Classification**      | Internal                                                                                                                                                                                                                                                                                |
| **Effective Date**      | Upon approval                                                                                                                                                                                                                                                                           |
| **Review Cycle**        | At least annually, and following material changes                                                                                                                                                                                                                                       |
| **Parent Policy**       | `01-governance/engineering-policy.md`                                                                                                                                                                                                                                                   |
| **Related Documents**   | `04-security/security-governance.md`; `04-security/infrastructure-security.md`; `06-devops/infrastructure-standards.md`; `07-production-operations/production-readiness.md`; `07-production-operations/logging-and-observability.md`; `07-production-operations/incident-management.md` |

---

## 1. Purpose

This standard establishes the requirements for monitoring applications, infrastructure, services, and supporting systems operated or managed by Durable Impact.

Its objectives are to:

- Provide continuous visibility into the health and performance of production systems.
- Detect service degradation, failures, and abnormal behavior in a timely manner.
- Identify infrastructure and application capacity constraints before they cause significant disruption.
- Support incident detection, investigation, diagnosis, and resolution.
- Monitor relevant security events and the effectiveness of important security controls.
- Establish meaningful alerting and escalation practices.
- Provide consistent monitoring foundations that can be reused across applications.
- Support operational decisions through reliable and actionable monitoring data.

Monitoring must provide more than raw telemetry collection. It must help responsible personnel understand the condition of a system, recognize when intervention is required, and take appropriate action.

## 2. Scope

This standard applies to:

- Production applications and services.
- Application runtimes and infrastructure.
- Databases, storage, and messaging services.
- APIs and external integrations.
- Background workers and scheduled jobs.
- Network and connectivity components.
- Deployment and CI/CD infrastructure where operationally relevant.
- Security-relevant system activities.
- Monitoring platforms, collectors, alerting systems, and dashboards.
- Third-party services where monitoring information is available and relevant to Durable Impact's responsibilities.

Monitoring requirements apply proportionately according to system classification, business impact, security sensitivity, availability requirements, and operational complexity.

Development and testing environments may use reduced monitoring, provided that relevant failures affecting shared infrastructure, security, or delivery remain detectable.

## 3. Governing Principles

Monitoring must follow these principles:

1. **Actionable visibility:** Monitoring must produce information that supports operational decisions or investigation.
2. **User and business impact:** Monitoring should prioritize service conditions that affect users and important business processes.
3. **Early detection:** Relevant failures and degradation should be detected before they cause unacceptable impact where reasonably possible.
4. **Signal quality:** Alerts must be meaningful, appropriately prioritized, and routed to responsible personnel.
5. **Contextual diagnosis:** Monitoring data should help identify the affected service, environment, dependency, and relevant failure context.
6. **Security and privacy:** Monitoring must protect telemetry and avoid unnecessary collection or exposure of sensitive information.
7. **Reliability of monitoring itself:** Monitoring systems must be sufficiently reliable to provide confidence in the signals they generate.
8. **Proportionality:** Monitoring depth and complexity must reflect actual risk and operational requirements.
9. **Automation:** Reusable instrumentation, dashboards, alerts, and monitoring configuration should be maintained to reduce repetitive implementation work.
10. **Continuous improvement:** Monitoring must evolve based on incidents, operational experience, and changes in system architecture.

## 4. Monitoring Strategy

### 4.1 Monitoring Objectives

Every production system must have monitoring appropriate to its operational purpose.

The monitoring strategy should establish:

- What must be monitored.
- Why each monitored condition matters.
- Which signals indicate normal or abnormal behavior.
- Which conditions require notification or intervention.
- Who is responsible for responding.
- How monitoring data supports diagnosis and recovery.
- How monitoring coverage and effectiveness are assessed.

Monitoring should prioritize critical user journeys, business processes, service dependencies, and failure conditions.

### 4.2 Monitoring Scope

The monitoring scope should consider four primary areas:

| Area                      | Purpose                                                                  | Examples                                                                        |
| ------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| Application monitoring    | Understand application behavior and service health                       | Request latency, errors, throughput, failed workflows                           |
| Infrastructure monitoring | Understand resource health and infrastructure availability               | CPU, memory, storage, network, runtime availability                             |
| Dependency monitoring     | Identify failures in connected services and components                   | Database availability, API failures, queue delays, external provider outages    |
| Security monitoring       | Detect suspicious or unauthorized activity and relevant control failures | Authentication anomalies, privilege changes, suspicious access, security events |

The monitoring strategy must reflect the actual architecture. A simple application may require only a small set of meaningful indicators, while a distributed or critical service may require broader monitoring coverage.

### 4.3 Monitoring and Observability

Monitoring and observability are related but distinct.

- **Monitoring** evaluates known conditions and identifies when a system requires attention.
- **Observability** provides the information needed to investigate and understand system behavior, including conditions that were not anticipated in advance.

Monitoring must therefore be supported by appropriate logs, metrics, traces, events, and other diagnostic information.

The detailed instrumentation, telemetry structure, and logging requirements are defined in `07-production-operations/logging-and-observability.md`.

## 5. Monitoring Signals

Monitoring should use appropriate telemetry signals based on the system architecture and operational requirements.

### 5.1 Metrics

Metrics are numerical measurements collected over time.

Examples include:

- Request count and throughput.
- Response-time distributions.
- Error rates.
- CPU and memory utilization.
- Database connections and query performance.
- Storage capacity and usage.
- Queue depth and processing delay.
- Background job success and failure rates.
- Network traffic and latency.
- Availability and health-check results.

Metrics should use meaningful names, units, dimensions, and aggregation methods.

Where applicable, latency should be measured using distributions or percentiles rather than relying exclusively on averages, which can conceal significant slow requests.

Metrics must avoid uncontrolled high-cardinality labels that could create excessive storage, processing, or cost.

### 5.2 Logs

Logs provide records of application, infrastructure, and security-related events.

Monitoring systems may use logs to identify:

- Application errors.
- Authentication failures.
- Failed transactions.
- Configuration changes.
- Infrastructure failures.
- Background processing errors.
- Security-relevant activity.
- Operational events.

Logs must be structured and contextualized where practical.

They must not unnecessarily expose credentials, authentication tokens, payment information, personal data, or other sensitive content.

Detailed logging requirements are defined in `07-production-operations/logging-and-observability.md`.

### 5.3 Distributed Traces

Distributed tracing should be used where application requests or business operations pass through multiple services or dependencies and where tracing provides meaningful diagnostic value.

Traces should help identify:

- Request execution paths.
- Slow or failing dependencies.
- Service-to-service latency.
- Failed operations.
- Bottlenecks across distributed components.

Trace context should be propagated across relevant service boundaries where supported.

Sensitive information must not be placed in trace attributes or baggage without an appropriate purpose and protection.

### 5.4 Events

Operational and security events may provide important context that is not adequately represented by metrics alone.

Examples include:

- Application startup and shutdown.
- Deployment completion.
- Configuration changes.
- Database migration completion or failure.
- Certificate renewal or expiration.
- Backup completion or failure.
- Privileged access changes.
- Service dependency changes.
- Security control failures.

Events should be timestamped, attributable to their source, and retained according to their operational and security purpose.

## 6. Service Health and Key Indicators

### 6.1 Service Health

Production systems must define suitable indicators of service health.

These should reflect whether the system is performing its intended function rather than merely whether a process or server is running.

Examples include:

- Successful completion of important user workflows.
- Availability of critical application endpoints.
- Successful database operations.
- Successful processing of important background jobs.
- Availability of essential integrations.
- Completion of business-critical transactions.

Health checks should distinguish between:

- **Liveness:** Whether the application process is functioning sufficiently to continue running.
- **Readiness:** Whether the application is prepared to receive work.
- **Dependency health:** Whether critical external or internal dependencies are functioning.

A dependency failure should not automatically trigger unnecessary application restarts where restarting cannot resolve the underlying condition.

### 6.2 The Four Golden Signals

For user-facing services, monitoring should consider the four widely used service-level signals:

| Signal     | Meaning                                                   | Example                                           |
| ---------- | --------------------------------------------------------- | ------------------------------------------------- |
| Latency    | Time required to process a request                        | API response-time percentiles                     |
| Traffic    | Demand placed on the system                               | Requests per second                               |
| Errors     | Rate of unsuccessful operations                           | HTTP error rate or failed transactions            |
| Saturation | How close the system is to exhausting available resources | CPU, memory, database connections, queue capacity |

These signals provide a practical starting point for monitoring web applications and APIs.

They should be supplemented with business-specific indicators where necessary.

### 6.3 Business and Functional Indicators

For systems supporting important business processes, monitoring should include relevant business-level indicators.

Examples include:

- Failed payment or transaction processing.
- Unprocessed orders or requests.
- Delayed background workflows.
- Failed notification delivery.
- Unusual transaction failure rates.
- Incomplete scheduled processing.
- Unexpected drops in successful user operations.

Business indicators must be selected according to actual application requirements. Monitoring must not collect sensitive business data unnecessarily.

## 7. Service Level Indicators and Objectives

### 7.1 Service Level Indicators

A Service Level Indicator (SLI) is a measurable indicator of a service's reliability or performance.

Examples include:

- Successful request ratio.
- Request latency.
- Availability.
- Successful background job completion.
- Data processing delay.
- Transaction completion rate.

Where service-level objectives are required, SLIs must be clearly defined, consistently measured, and relevant to user or business impact.

### 7.2 Service Level Objectives

A Service Level Objective (SLO) defines a target for an SLI over a specified measurement period.

SLOs should be established where justified by:

- Business criticality.
- User expectations.
- Contractual requirements.
- Availability requirements.
- Operational maturity.
- Cost and reliability trade-offs.

SLO targets must be realistic and supported by the system's architecture and operational capacity.

They should not be selected arbitrarily or copied from unrelated applications.

### 7.3 Service Level Agreements

A Service Level Agreement (SLA) is a contractual commitment to a customer or business partner.

Internal SLOs and operational targets do not automatically constitute contractual SLAs.

Where an SLA exists, monitoring should provide sufficient evidence to assess performance against the relevant contractual terms.

### 7.4 Error Budgets

For services operating under defined SLOs, error budgets may be used to guide reliability decisions.

An error budget represents the permitted level of unreliability within the SLO measurement period.

Where appropriate, error-budget consumption should inform:

- Release and deployment risk.
- Reliability improvement priorities.
- Operational investment.
- Decisions to reduce risky changes.
- Capacity and resilience planning.

Error budgets are an operational management technique, not a mandatory requirement for every application.

## 8. Alerting and Notification

### 8.1 Alerting Objectives

Alerts must notify responsible personnel when a condition requires investigation or intervention.

An alert should be generated when:

- A service is unavailable or materially degraded.
- An important business operation is failing.
- A security-relevant event requires attention.
- A resource condition threatens service continuity.
- A critical dependency is unavailable.
- A scheduled process fails in a way that creates material impact.
- A backup, recovery, or monitoring control fails in a consequential way.

Alerts should prioritize user and business impact rather than notify personnel about every internal technical anomaly.

### 8.2 Alert Quality

Every operational alert should be:

- Actionable.
- Understandable.
- Associated with an identifiable system or component.
- Assigned an appropriate severity.
- Routed to a responsible person or team.
- Supported by sufficient diagnostic context.
- Linked to a relevant dashboard, investigation procedure, or runbook where available.

Alerts that repeatedly generate no useful action should be reviewed and corrected, consolidated, downgraded, or removed.

### 8.3 Alert Severity

The following severity model should be used consistently:

| Severity            | Meaning                                                                                                 | Expected Handling                                                  |
| ------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Critical            | Confirmed or highly likely severe service disruption, major security event, or critical business impact | Immediate escalation through the defined incident response process |
| High                | Significant service degradation, important component failure, or substantial operational risk           | Prompt investigation and escalation according to impact            |
| Medium              | Limited degradation, emerging capacity issue, or condition requiring timely investigation               | Assigned investigation and tracked resolution                      |
| Low / Informational | Operational information or non-urgent condition                                                         | Dashboard visibility or routine review                             |

Severity must reflect actual impact and urgency, not simply the technical component that generated the alert.

### 8.4 Alert Routing

Alert routing must identify where notifications are delivered and who is responsible for responding.

Possible channels include:

- Email.
- Team communication platforms.
- Incident management platforms.
- On-call notification services.
- Automated escalation workflows.

Critical alerts must not depend exclusively on a notification channel that is itself part of the affected service without an alternative escalation mechanism.

Notification channels must be tested periodically.

### 8.5 Alert Noise and Deduplication

Monitoring systems should prevent alert fatigue through:

- Sensible thresholds.
- Evaluation windows appropriate to the signal.
- Deduplication of repeated notifications.
- Grouping related alerts.
- Suppression of dependent alerts where appropriate.
- Maintenance windows and controlled silencing.
- Clear resolution notifications.

Alert suppression must not conceal critical security or operational events without an approved reason and appropriate visibility.

### 8.6 Alert Ownership

Every actionable alert must have an identifiable owner or responsible escalation path.

Alerts without ownership, investigation procedures, or meaningful operational purpose should not be treated as effective monitoring.

## 9. Infrastructure and Platform Monitoring

Infrastructure monitoring must cover the resources necessary to operate the application reliably.

Depending on the hosting architecture, monitoring should include:

### 9.1 Compute and Runtime

- CPU utilization.
- Memory utilization.
- Process health.
- Runtime errors.
- Instance availability.
- Resource exhaustion.
- Restart frequency.
- Container health and resource limits where applicable.

### 9.2 Storage

- Available capacity.
- Utilization trends.
- I/O performance.
- Storage availability.
- Failed operations.
- Relevant access and integrity events.

### 9.3 Database

- Availability and connectivity.
- Connection utilization.
- Query performance.
- Transaction failures.
- Replication health where applicable.
- Storage capacity.
- Locking and contention.
- Backup status.

### 9.4 Network

- Connectivity.
- Latency.
- Packet loss where measurable.
- Traffic volume.
- Connection failures.
- Network resource saturation.
- Unexpected exposure or configuration changes where monitoring is supported.

### 9.5 Containers and Orchestration

Where applicable:

- Container availability.
- Restart counts.
- Resource utilization.
- Image and deployment status.
- Scheduling failures.
- Orchestration health.
- Network and storage integration failures.

Monitoring must focus on operationally meaningful indicators rather than collecting every available infrastructure metric without a defined purpose.

## 10. Application and Dependency Monitoring

Application monitoring should provide visibility into how the system behaves from the perspective of its users and dependent services.

It should cover, where relevant:

- Request throughput and response latency.
- Application errors and exceptions.
- Authentication and authorization failures.
- Important business workflow completion.
- Database interaction failures.
- External API availability and latency.
- Queue processing and background jobs.
- Scheduled task execution.
- File processing and storage operations.
- Integration retries and failures.

Critical dependencies must be identified and monitored.

Where a third-party provider does not expose sufficient monitoring capabilities, the application should use appropriate external health checks or synthetic monitoring where feasible.

External dependency failures must be distinguishable from failures originating within the application.

## 11. Security Monitoring

Security monitoring must be coordinated with the Security Governance Standard and applicable security controls.

Relevant monitoring may include:

- Repeated authentication failures.
- Suspicious account activity.
- Privileged access and role changes.
- Unexpected administrative operations.
- Unusual access patterns.
- Unauthorized configuration changes.
- Security control failures.
- Suspicious API activity.
- Unexpected data access or export.
- Infrastructure and network security events.
- Critical application security exceptions.

Security monitoring must be designed according to the system's threat model, data sensitivity, and classification.

Where a security event indicates a possible compromise, it must be escalated through the applicable incident management and security incident procedures.

Monitoring data must not be treated as proof that a system is secure merely because no alerts have been generated.

## 12. Synthetic and External Monitoring

Synthetic monitoring should be used where it provides meaningful assurance of service availability or critical user-facing behavior.

Synthetic checks simulate requests or user actions to validate service functionality from a defined monitoring location or perspective.

Examples include:

- Checking public application availability.
- Verifying API endpoint responses.
- Testing authentication availability using controlled test accounts.
- Validating important user journeys.
- Confirming external integration availability.
- Checking DNS and TLS configuration.

Synthetic monitoring must:

- Use controlled test identities and data.
- Avoid creating real financial or business transactions unless explicitly designed and authorized.
- Avoid exposing production credentials.
- Be distinguishable from genuine user activity.
- Avoid excessive request volume or unintended service impact.

External monitoring should be considered for important public services because internal monitoring may fail or become inaccessible during a broader infrastructure outage.

## 13. Monitoring Platform Reliability

Monitoring infrastructure is itself a dependency and must be managed accordingly.

Where monitoring is important to production operation, its availability and correct functioning must be monitored.

This may include:

- Collector and agent availability.
- Telemetry ingestion failures.
- Missing or delayed metrics.
- Log forwarding failures.
- Trace collection and export failures.
- Alert evaluation failures.
- Notification delivery failures.
- Dashboard and monitoring backend availability.
- Monitoring storage capacity.

Monitoring coverage must be reviewed to identify important services or resources that have stopped reporting.

Where appropriate, independent health checks should verify that critical alerts can reach their intended recipients.

A monitoring platform that silently stops receiving data must not create a false impression that the monitored systems are healthy.

## 14. Monitoring Dashboards

Dashboards should present operational information in a way that supports understanding and investigation.

A dashboard should have a defined purpose and intended audience.

### 14.1 Service Overview Dashboard

Where appropriate, a service overview dashboard should display:

- Current service availability.
- Request volume.
- Latency.
- Error rates.
- Resource saturation.
- Critical dependency health.
- Active alerts.
- Recent deployments or material changes.

### 14.2 Infrastructure Dashboard

An infrastructure dashboard may include:

- Compute and memory utilization.
- Storage capacity.
- Database health.
- Network performance.
- Runtime and container status.
- Infrastructure alerts.
- Resource trends.

### 14.3 Business Operations Dashboard

Where useful, business dashboards may display important operational indicators such as:

- Transaction success and failure.
- Processing delays.
- Queue backlog.
- Failed scheduled jobs.
- Important workflow completion rates.

Business dashboards must not expose sensitive information to unauthorized users.

### 14.4 Security Dashboard

Security dashboards may present:

- Authentication anomalies.
- Privileged access activity.
- Security alert status.
- Vulnerability and patch status where integrated.
- Security control failures.
- Relevant incident trends.

Security dashboards must be accessible only to appropriately authorized personnel.

## 15. Monitoring Data Protection and Retention

Monitoring data may contain sensitive operational, personal, or security-related information.

It must be protected according to its classification and intended purpose.

### 15.1 Data Minimization

Monitoring must collect only the information reasonably necessary for operational, security, and diagnostic purposes.

The following must not be exposed unnecessarily:

- Passwords.
- API keys.
- Access tokens.
- Private keys.
- Full payment credentials.
- Unnecessary personal information.
- Sensitive request or response payloads.
- Confidential business information.

Sensitive fields must be excluded, masked, or otherwise protected before telemetry is exported wherever appropriate.

### 15.2 Access Control

Access to monitoring systems, logs, traces, dashboards, and alerting configuration must be restricted according to role and responsibility.

Privileged monitoring access must be controlled and auditable where supported.

Security-sensitive telemetry must not be made broadly available simply because it is operational data.

### 15.3 Retention

Monitoring data retention must reflect:

- Operational investigation requirements.
- Security monitoring needs.
- Legal and contractual obligations.
- Data sensitivity.
- Storage and processing cost.
- Incident investigation requirements.

No universal retention period is imposed by this standard.

Retention periods must be defined according to the relevant data category and applicable policies.

### 15.4 Integrity and Availability

Monitoring records used for security investigations or audit evidence must receive appropriate integrity and access protections.

Critical monitoring data should be protected against unauthorized deletion or modification.

Where monitoring is essential to incident response, its availability must be considered in operational and recovery planning.

## 16. Monitoring Implementation and Automation

Monitoring should be integrated into the application development and infrastructure lifecycle rather than introduced only after deployment.

New production systems must include appropriate monitoring as part of their production-readiness requirements.

### 16.1 Instrumentation

Applications and infrastructure should provide monitoring through suitable instrumentation.

Instrumentation should be:

- Consistent across relevant services.
- Appropriate to the technology stack.
- Lightweight enough to avoid materially degrading application performance.
- Configurable by environment.
- Secure against sensitive data exposure.
- Documented and testable.

OpenTelemetry may be adopted as a vendor-neutral instrumentation framework for generating and exporting metrics, logs, and traces.

Adoption of OpenTelemetry is recommended where it provides meaningful interoperability and consistency, but is not mandatory for every project.

### 16.2 Reusable Monitoring Foundation

Durable Impact should progressively maintain reusable monitoring assets that can be integrated into new applications.

These assets should reduce the amount of monitoring logic and configuration each project must implement independently.

| Reusable Asset                      | Expected Capability                                                            |
| ----------------------------------- | ------------------------------------------------------------------------------ |
| Application instrumentation starter | Standard setup for application metrics and telemetry                           |
| Health-check template               | Consistent liveness, readiness, and dependency health patterns                 |
| Metrics conventions                 | Common naming, units, and labels for application and infrastructure metrics    |
| Logging integration                 | Standard connection to the approved logging and observability foundation       |
| Trace integration                   | Reusable distributed tracing configuration where appropriate                   |
| Dashboard templates                 | Standard application, API, database, and infrastructure dashboards             |
| Alert rule templates                | Reusable alerts for availability, errors, latency, and resource saturation     |
| Notification integration            | Standard routing to approved communication or incident channels                |
| Synthetic monitoring templates      | Reusable endpoint and critical workflow checks                                 |
| Monitoring configuration validation | Checks for required instrumentation, alert rules, and dashboard configuration  |
| Monitoring onboarding documentation | Instructions for connecting an application to the shared monitoring foundation |

### 16.3 Standard Web Application Monitoring Profile

Where practical, a new web application should be able to adopt a standard monitoring profile containing:

- Application health checks.
- Request count, latency, and error metrics.
- Runtime and resource monitoring.
- Database connection and availability monitoring.
- External dependency monitoring where relevant.
- Structured error logging.
- Trace correlation where appropriate.
- Basic service dashboard.
- Essential operational alerts.
- Environment identification.
- Monitoring configuration documentation.

The profile should be configurable and should not require a particular cloud provider or observability vendor.

### 16.4 Monitoring as Code

Monitoring configuration should be maintained as code wherever practical.

This may include:

- Alert definitions.
- Dashboard definitions.
- Instrumentation configuration.
- Synthetic monitoring definitions.
- Monitoring-agent configuration.
- Service discovery configuration.
- Notification routing.
- Monitoring infrastructure definitions.

Monitoring configuration must be version-controlled and reviewed according to the applicable engineering and security requirements.

Changes to production alerting and monitoring must be controlled to prevent accidental removal or weakening of important operational visibility.

### 16.5 Monitoring Integration in CI/CD

CI/CD pipelines should support monitoring-related validation where appropriate.

Examples include:

- Validating configuration syntax.
- Checking required health endpoints.
- Verifying monitoring instrumentation.
- Testing alert definitions.
- Ensuring required service metadata is available.
- Validating dashboard and monitoring configuration.
- Confirming deployment monitoring hooks.

Monitoring integration must not expose production telemetry or credentials to unauthorized pipeline jobs.

## 17. Monitoring by Project Classification

The following table defines minimum monitoring expectations by classification.

| Area                   | Tier 1 — Standard                           | Tier 2 — Sensitive                                         | Tier 3 — Critical                                                      |
| ---------------------- | ------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------------------- |
| Application health     | Essential availability and error monitoring | Broader service and workflow monitoring                    | Enhanced service and critical workflow monitoring                      |
| Infrastructure         | Relevant resource monitoring                | Resource, dependency, and capacity monitoring              | Enhanced infrastructure and failure-domain visibility                  |
| Alerting               | Actionable operational alerts               | Prioritized alerts with defined escalation                 | Critical alert routing and escalation arrangements                     |
| Security               | Relevant security event visibility          | Enhanced monitoring of access and security events          | Enhanced security monitoring and investigation capability              |
| Dependencies           | Monitor critical dependencies               | Monitor important internal and external dependencies       | Monitor critical dependencies and failure conditions                   |
| Dashboards             | Essential service visibility                | Application and infrastructure dashboards                  | Operational and security dashboards as appropriate                     |
| Synthetic checks       | Where useful                                | Expected for important user-facing services where feasible | Required for critical user-facing workflows where technically feasible |
| Monitoring reliability | Basic verification                          | Monitoring pipeline health checks                          | Independent monitoring assurance where justified                       |
| Evidence               | Relevant operational records                | Monitoring configuration and alert records                 | Comprehensive monitoring and escalation evidence                       |

Classification requirements may be increased where the system's actual risks require stronger controls.

## 18. Roles and Responsibilities

| Role                          | Responsibility                                                                                               |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------ |
| CTO                           | Owns this standard and oversees monitoring governance for higher-risk systems                                |
| Technical Lead / System Owner | Defines monitoring requirements and ensures application monitoring is implemented                            |
| DevOps / Infrastructure Owner | Maintains monitoring infrastructure, integrations, dashboards, and alerting configuration                    |
| Developer                     | Implements application instrumentation and corrects monitoring-related defects                               |
| Security Reviewer             | Reviews security monitoring requirements and relevant telemetry risks                                        |
| Operations / Support Owner    | Reviews operational alerts and coordinates investigation and escalation                                      |
| Business Owner                | Identifies critical business processes and service-impact indicators                                         |
| External Provider             | Supplies relevant monitoring information and service notifications according to contractual responsibilities |

Responsibilities may be combined in a lean team, provided that ownership and escalation remain clear.

## 19. Review and Continuous Improvement

Monitoring effectiveness must be reviewed periodically and following significant incidents or system changes.

Reviews should consider:

- Whether important service failures were detected.
- Whether alerts were actionable and correctly prioritized.
- Whether monitoring generated excessive noise.
- Whether important dependencies were monitored.
- Whether dashboards supported effective diagnosis.
- Whether monitoring data was complete and reliable.
- Whether telemetry collection created unnecessary cost or performance overhead.
- Whether sensitive information was exposed.
- Whether monitoring coverage remains appropriate to system classification.

Incident reviews should identify monitoring gaps and assign corrective actions where appropriate.

The CTO or delegated technical authority shall review this standard at least annually and following material changes in operational or security requirements.

## 20. Exceptions and Non-compliance

Exceptions must follow `01-governance/exception-management.md`.

An exception request must identify:

- The affected system and monitoring requirement.
- The reason the requirement cannot be met.
- The operational or security risks.
- Available compensating controls.
- Responsible owner.
- Remediation plan and target date.

Exceptions must not authorize violations of applicable law, binding contractual obligations, or other non-waivable requirements.

Unmonitored critical services, ineffective alert routing, unauthorized access to telemetry, and deliberate disabling of required monitoring controls constitute non-compliance and must be assessed according to risk.

## 21. Evidence and Records

Projects must retain relevant evidence demonstrating that required monitoring capabilities are implemented and maintained.

Evidence may include:

- Monitoring architecture and coverage documentation.
- Instrumentation configuration.
- Metrics and service indicator definitions.
- Dashboard definitions.
- Alert rules and notification routing.
- Synthetic monitoring configuration.
- Monitoring integration test results.
- Access-control records.
- Monitoring availability and pipeline health records.
- Relevant alert and incident history.
- Monitoring reviews and remediation actions.
- Approved exceptions.

Evidence must be stored in controlled repositories or systems and protected against unauthorized access or modification.

## 22. Related Documents

This standard must be read alongside:

- `01-governance/engineering-policy.md`
- `01-governance/project-classification.md`
- `01-governance/exception-management.md`
- `04-security/security-governance.md`
- `04-security/infrastructure-security.md`
- `04-security/application-security.md`
- `04-security/vulnerability-management.md`
- `05-quality-assurance/testing-policy.md`
- `06-devops/cicd-standards.md`
- `06-devops/environment-management.md`
- `06-devops/infrastructure-standards.md`
- `07-production-operations/production-readiness.md`
- `07-production-operations/logging-and-observability.md`
- `07-production-operations/incident-management.md`
- `07-production-operations/backup-and-recovery.md`

## 23. Approval

This document becomes an authoritative Durable Impact engineering standard only after formal approval by the designated authority.

| Approval Field      | Record                   |
| ------------------- | ------------------------ |
| Approving Authority | Chief Technology Officer |
| Approved By         | Pending                  |
| Approval Date       | Pending                  |
| Effective Date      | Pending                  |
| Version             | 1.0                      |
| Status              | Draft for Approval       |
