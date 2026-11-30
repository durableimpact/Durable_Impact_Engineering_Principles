Durable Impact | Engineering Standards & Governance
Central repository for software engineering policies, technical standards, architecture guidelines, security requirements, development procedures, and production operations at Durable Impact SARL.
________________________________________
1. Overview
The durable-impact-engineering repository is the central reference for engineering governance and technical standards across Durable Impact SARL.
It establishes a consistent framework for how software products are conceived, designed, developed, secured, tested, deployed, documented, maintained, and operated.
The repository exists to address the challenges of maintaining multiple software products, ensuring consistency across development teams, improving the quality of inherited codebases, reducing technical risks, and establishing sustainable engineering practices.
It provides a common set of expectations and procedures that apply throughout the software development lifecycle, regardless of the technology stack, project size, or development team involved.
The objective is to ensure that every software product developed or maintained by Durable Impact meets defined standards of quality, security, reliability, maintainability, and operational readiness.
2. Objectives
The engineering framework is designed to:
•	Establish engineering governance: Define technical authority, decision-making processes, responsibilities, and accountability.
•	Standardize development practices: Ensure consistency in project organization, coding conventions, architecture, version control, and development workflows.
•	Strengthen application security: Integrate security requirements into every stage of the software development lifecycle.
•	Improve software quality: Establish testing requirements, code review procedures, quality gates, and release criteria.
•	Standardize infrastructure and deployment: Define CI/CD, environment management, deployment, and infrastructure requirements.
•	Ensure production reliability: Establish monitoring, logging, incident response, backup, and disaster recovery procedures.
•	Promote maintainability: Reduce technical debt, manage dependencies, and ensure adequate documentation and technical handover.
•	Improve accountability: Maintain traceable technical decisions, compliance assessments, exceptions, and engineering audits.
3. Scope and Applicability
This framework applies to all software products and engineering activities under Durable Impact SARL.
Its scope includes:
•	New software development projects.
•	Existing and inherited applications.
•	Internal business applications and management systems.
•	Public-facing web applications and platforms.
•	Mobile applications.
•	Backend services, APIs, and integrations.
•	Databases and data-processing systems.
•	Cloud infrastructure, hosting environments, and deployment pipelines.
•	Third-party software integrations and externally maintained solutions.
All employees, developers, technical leads, contractors, and external development partners participating in engineering activities are expected to comply with the applicable standards.
The specific requirements applicable to each project may vary according to its classification, complexity, security exposure, business importance, and operational criticality.
4. Engineering Documentation Structure
The repository is organized into eleven sections. Each section addresses a specific area of engineering governance and operations.
Directory	Purpose
01-governance/	Defines engineering authority, organizational responsibilities, policies, principles, standards, and exception management.
02-development-lifecycle/	Establishes the procedures governing software projects, from discovery and requirements gathering to architecture approval and release.
03-architecture/	Defines application architecture, structural conventions, database design, API standards, and architecture decision records.
04-security/	Establishes security governance, secure coding requirements, identity management, data protection, threat modeling, and vulnerability management.
05-quality-assurance/	Defines testing policies, code review procedures, quality gates, and automated testing requirements.
06-devops/	Establishes Git workflows, CI/CD standards, deployment procedures, environment management, and infrastructure requirements.
07-production-operations/	Defines production readiness, monitoring, logging, incident management, backup, recovery, and disaster recovery procedures.
08-documentation/	Establishes documentation standards, project documentation requirements, API documentation, and technical handover procedures.
09-maintenance/	Defines software maintenance practices, technical debt management, and dependency management.
10-templates/	Provides standardized templates and checklists for project planning, architecture, security, reviews, releases, deployments, and audits.
11-audits/	Centralizes engineering assessment reports, remediation roadmaps, and software engineering maturity reviews.
5. Engineering Authority and Governance
The engineering framework operates under the technical authority of the Chief Technology Officer (CTO).
The CTO is responsible for:
•	Establishing and maintaining engineering policies and technical standards.
•	Approving architectural decisions and significant technical changes.
•	Defining technology adoption and infrastructure guidelines.
•	Overseeing application security and engineering quality.
•	Evaluating technical risks and ensuring appropriate remediation.
•	Reviewing project compliance with established engineering requirements.
•	Approving documented exceptions to engineering standards.
•	Coordinating technical audits and engineering improvement initiatives.
Project developers and technical contributors are responsible for implementing the applicable standards within their respective areas of responsibility.
Management retains organizational and business oversight, while engineering decisions remain subject to the established technical governance framework and delegated approval processes.
6. Compliance and Enforcement
Compliance with this repository is expected across all applicable engineering projects.
Engineering standards should be incorporated into everyday development activities rather than treated as documentation requirements that are reviewed only at the end of a project.
Compliance is evaluated through mechanisms including:
•	Architecture and technical reviews.
•	Code reviews and repository inspections.
•	Security assessments.
•	Automated testing and CI/CD quality gates.
•	Deployment and production-readiness reviews.
•	Periodic technical audits.
•	Maintenance and engineering maturity assessments.
Where an existing application cannot immediately meet a particular requirement, its deficiencies must be documented, assessed, and addressed through an appropriate remediation roadmap.
Exceptions must be formally justified, assessed for risk, approved by the appropriate technical authority, and reviewed periodically. An undocumented deviation does not constitute an approved exception.
7. Existing and Legacy Applications
The framework applies to both new and existing software products.
However, inherited applications may have architectural, security, infrastructure, or maintainability deficiencies that cannot reasonably be corrected in a single development cycle.
Such applications should undergo a structured technical assessment covering, where applicable:
•	Architecture and codebase organization.
•	Authentication and authorization.
•	Data protection and database security.
•	Application vulnerabilities and dependency risks.
•	Testing coverage and software quality.
•	Deployment and infrastructure configuration.
•	Monitoring, logging, backup, and recovery.
•	Technical documentation and maintainability.
Assessment findings should be translated into prioritized remediation roadmaps based on business impact, security exposure, operational risk, and implementation feasibility.
The objective is to progressively bring existing products into alignment with the engineering framework without unnecessarily disrupting business operations.
8. Documentation Maintenance
This repository is a living engineering governance document.
Its contents must evolve alongside the organization's technology, security requirements, development practices, and operational needs.
The CTO is responsible for coordinating its maintenance and ensuring that:
•	Policies remain relevant and technically accurate.
•	Standards are reviewed when significant changes occur.
•	Outdated procedures are revised or retired.
•	New engineering requirements are formally documented.
•	Changes to standards are traceable.
•	Relevant teams are informed of significant updates.
Each document should clearly communicate its purpose, scope, requirements, responsibilities, and applicable procedures.
9. Repository Navigation
Start with the following documents when exploring the engineering framework:
Document	Recommended starting point
Engineering Policy	01-governance/engineering-policy.md
Engineering Governance	01-governance/engineering-governance.md
Engineering Principles	01-governance/engineering-principles.md
Project Classification	01-governance/project-classification.md
Software Development Lifecycle	02-development-lifecycle/software-development-lifecycle.md
Architecture Principles	03-architecture/architecture-principles.md
Security Governance	04-security/security-governance.md
Testing Policy	05-quality-assurance/testing-policy.md
Git Workflow	06-devops/git-workflow.md
Production Readiness	07-production-operations/production-readiness.md
Documentation Policy	08-documentation/documentation-policy.md
Maintenance Policy	09-maintenance/maintenance-policy.md
Project teams should also consult the relevant templates in 10-templates/ before initiating assessments, preparing technical documentation, conducting reviews, or requesting approvals.
10. Guiding Principle
Engineering at Durable Impact must be guided by the principle that software is not complete simply because it works.
A production-ready software product must also be secure, tested, documented, maintainable, reliable, and supported by an appropriate operational framework.
Every engineering decision should contribute to the long-term sustainability of the organization's technology assets and the reliability of the services delivered to its users.
________________________________________
Repository: durable-impact-engineering
Organization: Durable Impact SARL
Document Owner: Chief Technology Officer (CTO)
Classification: Internal Engineering Documentation
Status: Central Engineering Governance Reference

