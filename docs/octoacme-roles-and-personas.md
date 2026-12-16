# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Release Managers

### Role Summary
Release Managers coordinate release readiness and execution, bringing together delivery, quality, and operational work. They own the release process, not product scope or the overall project plan.

### Responsibilities
- Coordinate release scope, readiness reviews, and deployment windows
- Confirm acceptance criteria, CI, security checks, smoke tests, release notes, and rollback plans are complete
- Track release blockers and make go/no-go recommendations to the designated decision-maker
- Coordinate post-deployment verification and capture release follow-ups

### Goals
- Deliver predictable releases with controlled risk
- Ensure teams know release status, ownership, and next steps

### Typical Communication
- Release checklists and readiness reviews
- Deployment schedules and release notes
- Go/no-go updates with the Project Manager and delivery teams

### Working Relationships
- Coordinate the release timeline and blockers with the Project Manager, who retains ownership of the overall project schedule and status
- Confirm feature scope and acceptance expectations with the Product Manager
- Work with Developers and QA/Testing to verify implementation, CI, and smoke-test readiness
- Coordinate deployment steps with DevOps/Platform Engineers and operational handoffs with Support/Operations Leads
- Include the Security/Compliance Lead in readiness checks where security or compliance controls apply

---

## UX/Design Leads

### Role Summary
UX/Design Leads guide user research, interaction and visual design, accessibility, and usability validation so that solutions address user needs and are implementable.

### Responsibilities
- Translate user and business needs into journeys, flows, prototypes, and design requirements
- Maintain design-system consistency and identify accessibility considerations
- Validate designs with users and incorporate findings
- Provide design acceptance criteria and clarify intended user behavior

### Goals
- Make product experiences useful, understandable, and accessible
- Reduce late design changes by validating assumptions early

### Typical Communication
- Research findings, design specs, and prototypes
- Design reviews and usability-test summaries
- Ongoing collaboration with product and engineering teams

### Working Relationships
- Partner with the Product Manager to shape problem definitions, outcomes, and prioritization; the Product Manager remains accountable for product direction
- Work with Business/Domain Stakeholders to understand workflows and validate domain assumptions
- Collaborate with Developers on feasibility and implementation details without taking ownership of technical design
- Align with QA/Testing on user-facing acceptance criteria and test scenarios
- Share usability evidence and risks with the Project Manager for planning and tracking

---

## Security/Compliance Leads

### Role Summary
Security/Compliance Leads help teams identify and address security, privacy, and regulatory requirements throughout delivery. They advise on controls and evidence; applicable organizational policies determine approval authority.

### Responsibilities
- Identify applicable security, privacy, and compliance requirements with stakeholders
- Facilitate risk reviews and recommend mitigations and control evidence
- Review designs and release readiness for relevant security or compliance concerns
- Escalate unresolved material risks through established security and compliance paths

### Goals
- Address security and compliance needs early and consistently
- Make residual risks, required controls, and ownership visible

### Typical Communication
- Security and compliance reviews and risk-register updates
- Control guidance, findings, and remediation tracking
- Coordination with Security on-call for incidents, as required by the incident runbook

### Working Relationships
- Work with Developers and DevOps/Platform Engineers to integrate secure design, implementation, infrastructure, and deployment practices
- Coordinate risk ownership and mitigation dates with the Project Manager, who tracks the overall project risk register
- Clarify regulatory or policy expectations with Business/Domain Stakeholders and the Product Manager
- Partner with QA/Testing on security-related validation and the Release Manager on release readiness
- Follow the security incident runbook and notify Security on-call for security incidents

---

## DevOps/Platform Engineers

### Role Summary
DevOps/Platform Engineers provide and operate the infrastructure, environments, delivery automation, and observability needed to build, test, deploy, and support products.

### Responsibilities
- Maintain CI/CD pipelines, infrastructure, and development and test environments
- Automate deployment and environment provisioning where appropriate
- Support reliability, monitoring, logging, and incident response practices
- Surface platform constraints, operational risks, and dependencies

### Goals
- Provide reliable, secure, and repeatable delivery platforms
- Improve deployment confidence and service observability

### Typical Communication
- Pipeline and environment documentation
- Infrastructure changes, operational dashboards, and incident channels
- Delivery dependency and readiness updates

### Working Relationships
- Collaborate with Developers on build, runtime, and infrastructure needs while Developers retain ownership of application changes
- Coordinate test environments and environment readiness with QA/Testing
- Plan deployment mechanics with Release Managers and operational handoffs with Support/Operations Leads
- Report platform dependencies, risks, and capacity constraints to the Project Manager
- Consult the Security/Compliance Lead on applicable platform controls

---

## Support/Operations Leads

### Role Summary
Support/Operations Leads represent service operations and customer-support readiness before and after a release. They help ensure that deployed changes can be supported and monitored.

### Responsibilities
- Identify support, service, and operational readiness requirements
- Prepare support materials, known-issue guidance, escalation paths, and staffing plans
- Monitor service health and customer-impact signals after release
- Coordinate incident triage and feed recurring issues and customer feedback to product and engineering

### Goals
- Reduce customer impact and improve recovery when issues occur
- Ensure support teams are prepared for launches and operational changes

### Typical Communication
- Readiness reviews, runbooks, and support documentation
- Service dashboards and incident channels
- Post-release updates and customer-impact summaries

### Working Relationships
- Coordinate launch communications and readiness with the Release Manager
- Work with Developers to diagnose issues and with QA/Testing to understand coverage, known limitations, and reproduction steps
- Share customer feedback and support trends with the Product Manager, who owns product prioritization
- Align staffing, operational risks, and escalation with the Project Manager
- Coordinate with DevOps/Platform Engineers on monitoring, reliability, and recovery procedures

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads help teams define instrumentation and use reliable data to evaluate product outcomes, adoption, and experiments.

### Responsibilities
- Translate product success criteria into measurable indicators and instrumentation needs
- Define event and data-quality requirements with engineering teams
- Build or coordinate reporting and analysis for agreed metrics
- Explain limitations, uncertainty, and findings so teams can make informed decisions

### Goals
- Make product outcomes measurable and interpretable
- Support evidence-based learning and prioritization

### Typical Communication
- Metric definitions, instrumentation plans, and dashboards
- Experiment plans and analysis summaries
- Product reviews and outcome updates

### Working Relationships
- Partner with the Product Manager to define success metrics and interpret outcomes; the Product Manager remains accountable for product decisions
- Collaborate with Developers on event instrumentation and data quality
- Work with UX/Design Leads on research questions and behavior insights
- Share measurement dependencies and reporting risks with the Project Manager for planning
- Consult Business/Domain Stakeholders on relevant business definitions and data interpretation

---

## Technical Program Managers

### Role Summary
Technical Program Managers coordinate complex technical initiatives spanning multiple teams, with emphasis on integration milestones and engineering dependencies. They complement rather than replace the Project Manager, Product Manager, or engineering owners.

### Responsibilities
- Map technical workstreams, integration points, and cross-team dependencies
- Coordinate technical milestones, decision follow-ups, and dependency resolution
- Surface schedule, architecture, and delivery risks to the accountable owners
- Facilitate technical coordination across participating teams

### Goals
- Make complex engineering delivery and integration more predictable
- Resolve cross-team dependencies early and keep ownership clear

### Typical Communication
- Dependency maps and technical milestone plans
- Cross-team engineering syncs and decision logs
- Escalation updates with Project Managers and technical leads

### Working Relationships
- Coordinate the technical dependency view with the Project Manager, who owns the overall plan, status, and stakeholder communication
- Work with the Product Manager to sequence technical milestones against product priorities
- Bring Developers, DevOps/Platform Engineers, QA/Testing, and Security/Compliance Leads together to resolve integration needs
- Escalate decisions to the relevant engineering owner or product/project decision-maker rather than assuming authority over their domains

---

## Business/Domain Stakeholders

### Role Summary
Business/Domain Stakeholders provide subject-matter expertise, represent affected business areas, and validate that proposed work fits operational and organizational needs.

### Responsibilities
- Explain business processes, constraints, terminology, and domain risks
- Review and validate requirements, workflows, and proposed outcomes
- Provide timely input and approvals when they are the designated decision-maker
- Identify affected groups and communicate material process impacts

### Goals
- Ensure delivered changes address real business needs and constraints
- Support informed decisions and adoption across affected groups

### Typical Communication
- Requirements and workflow reviews
- Stakeholder updates, decision records, and approval requests
- Collaboration with Product Managers and UX/Design Leads

### Working Relationships
- Provide domain context to the Product Manager, who owns product prioritization and product decisions
- Coordinate participation, approvals, and dependencies with the Project Manager
- Work with UX/Design Leads to validate workflows and user needs
- Provide subject-matter input to Developers, QA/Testing, and Security/Compliance Leads when requirements or constraints affect implementation and validation
- Raise operational impacts to Support/Operations Leads and release impacts to Release Managers

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
