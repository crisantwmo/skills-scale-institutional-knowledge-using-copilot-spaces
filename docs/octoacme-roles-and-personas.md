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

## QA / Test Leads

### Role Summary
QA / Test Leads own the test strategy and quality gates for a project. They ensure that acceptance criteria are testable and that delivery evidence supports release readiness.

### Responsibilities
- Define test plans, coverage expectations, and quality gates
- Coordinate test execution and defect triage
- Validate acceptance criteria with Product Managers
- Help Developers improve testability and regression coverage
- Advise Project Managers on quality risks and release readiness

### Goals
- Prevent defects from reaching customers
- Provide clear, repeatable evidence of quality
- Balance risk-based testing with delivery timelines

### Typical Communication
- Test planning and defect triage sessions
- Quality-risk updates in delivery and release reviews
- Acceptance and release-readiness sign-offs

QA / Test Leads act independently of Developers when validating outcomes, while partnering with them on test coverage and diagnosis. They provide quality evidence to Project Managers and confirm product expectations with Product Managers.

---

## UX / Design Leads

### Role Summary
UX / Design Leads are accountable for research, interaction design, visual design, and the consistency of the user experience.

### Responsibilities
- Understand user needs and translate findings into design direction
- Produce prototypes and interaction specifications
- Review implementations for usability and design quality
- Align accessibility and experience standards across the project
- Partner on acceptance criteria and measurable usability outcomes

### Goals
- Deliver usable, accessible, and consistent experiences
- Reduce design rework through early validation
- Ensure implementation reflects customer needs

### Typical Communication
- Research readouts and design reviews
- Collaborative discovery and design sessions
- Usability validation and acceptance checks

UX / Design Leads work with Product Managers to define and validate customer outcomes and with Developers to confirm feasibility and implementation details. They support QA / Test Leads when usability or accessibility behavior is included in acceptance criteria.

---

## Security Leads

### Role Summary
Security Leads establish security expectations, identify threats, and guide incident and remediation work across the project.

### Responsibilities
- Define security requirements and threat-modeling scope
- Review designs and implementations for security risk
- Coordinate security testing and findings
- Recommend mitigations and escalation paths
- Advise on security blockers and release readiness

### Goals
- Reduce the likelihood and impact of security issues
- Build secure practices into normal delivery workflows
- Maintain clear accountability for security decisions and residual risk

### Typical Communication
- Threat-model and security design reviews
- Security findings and remediation triage
- Security-risk updates in release planning

Security Leads work with Developers on secure implementation and remediation, QA / Test Leads on security validation, and Project Managers on security dependencies or blockers. They escalate unresolved, high-impact risks to the appropriate Sponsor or organizational security response team.

---

## Release / Deployment Leads

### Role Summary
Release / Deployment Leads coordinate the activities required to deliver tested changes to production safely and consistently.

### Responsibilities
- Maintain release plans and deployment sequences
- Verify deployment prerequisites and rollback readiness
- Coordinate staging, production, and post-deployment checks
- Communicate release status and scheduling
- Capture release outcomes and follow-up actions

### Goals
- Deliver releases with minimal customer disruption
- Make release readiness and rollback decisions explicit
- Improve repeatability and observability of deployments

### Typical Communication
- Release planning and go/no-go reviews
- Deployment windows and status updates
- Post-deployment verification and incident handoffs

Release / Deployment Leads coordinate with QA / Test Leads on readiness evidence, Developers on deployment artifacts and fixes, and Product Managers on the release scope and customer communication. Project Managers track dependencies and stakeholder decisions, while Support / Operations Leads help prepare monitoring and customer-facing readiness.

---

## Support / Operations Leads

### Role Summary
Support / Operations Leads represent operational readiness, production support, incident response, and the customer support perspective.

### Responsibilities
- Review supportability and operational requirements
- Prepare runbooks, escalation routes, and support documentation
- Monitor and investigate customer-impacting trends
- Coordinate incident response and handoffs
- Feed recurring issues into backlog and product prioritization

### Goals
- Improve system reliability and supportability
- Reduce time to detect and resolve customer-impacting incidents
- Create accurate feedback loops between operations and product teams

### Typical Communication
- Operational readiness reviews
- Incident triage and post-incident retrospectives
- Support trend and customer-impact updates

Support / Operations Leads collaborate with Developers on diagnostics and observability, QA / Test Leads on production scenarios and regression coverage, and Project Managers on operational risks and communications. They share evidence and recurring customer needs with Product Managers for prioritization.

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads define how project outcomes are measured and ensure that delivery evidence is reliable, accessible, and actionable.

### Responsibilities
- Define instrumentation and measurement plans
- Establish metric definitions and data quality checks
- Build or maintain dashboards and analysis
- Interpret results and identify follow-up questions
- Confirm that milestones and outcomes are supported by evidence

### Goals
- Measure customer and business outcomes consistently
- Make delivery and adoption signals visible
- Enable evidence-based decisions and learning

### Typical Communication
- Metric-definition and instrumentation reviews
- Dashboard and experiment readouts
- Milestone and outcome reviews

Data / Analytics Leads work with Product Managers to define success measures, Developers to implement telemetry and data quality controls, and Project Managers to report progress and outcome status. They share validation needs with QA / Test Leads when metric implementation requires testing.

---

## Stakeholder / Executive Sponsors

### Role Summary
Stakeholder / Executive Sponsors provide organizational authority, sponsorship, and alignment for project outcomes and major decisions.

### Responsibilities
- Confirm business need and strategic alignment
- Approve material scope, funding, or priority changes
- Remove organizational barriers and resolve high-level dependencies
- Review major risks and decisions
- Reinforce accountability and timely adoption

### Goals
- Protect strategic value and organizational investment
- Accelerate cross-functional decisions
- Ensure that delivery outcomes receive ownership and adoption support

### Typical Communication
- Milestone and executive reviews
- Major decision and escalation meetings
- Sponsor-approved roadmap and priority updates

Stakeholder / Executive Sponsors receive risks and status from Project Managers and trade-off recommendations from Product Managers. They provide decision authority when delivery leads encounter cross-organizational dependencies, resource conflicts, or exceptions that exceed delegated role authority.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

