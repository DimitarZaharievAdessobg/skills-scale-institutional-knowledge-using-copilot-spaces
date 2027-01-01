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

## Engineering Leads

### Role Summary
Engineering Leads provide technical direction, resolve design trade-offs, and coordinate engineering dependencies. They establish implementation practices that support reliable, maintainable delivery.

### Responsibilities
- Define and communicate technical approaches and architectural constraints
- Resolve design trade-offs and coordinate cross-team technical dependencies
- Review implementation quality, testability, and maintainability
- Coach developers and help identify technical risks and mitigations
- Confirm technical readiness before release

### Goals
- Enable predictable, maintainable technical delivery
- Reduce avoidable design decisions and integration failures
- Build engineering capability across the team

### Typical Communication
- Work with Product Managers on feasibility, scope, and delivery trade-offs
- Work with Project Managers on technical risks, estimates, dependencies, and milestones
- Collaborate with Developers on design reviews and implementation quality
- Coordinate with QA/Testing on test strategy and with SRE/Operations on production readiness

---

## UX / Design Leads

### Role Summary
UX / Design Leads turn user needs and product intent into accessible, usable experiences. They help teams validate solutions before and after implementation.

### Responsibilities
- Lead user research, interaction design, content, and visual design
- Define accessibility and experience quality requirements
- Validate concepts with users and stakeholders
- Maintain design consistency and provide implementation guidance
- Partner with QA/Testing on user-experience acceptance criteria

### Goals
- Improve usability, accessibility, and customer satisfaction
- Reduce rework by resolving experience questions early
- Create consistent experiences across releases

### Typical Communication
- Translate customer needs with Product Managers
- Review implementation options and constraints with Developers and Engineering Leads
- Agree on experience acceptance and usability checks with QA/Testing
- Present prototypes and findings to stakeholders

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads define how project outcomes are measured and ensure teams have reliable evidence for decisions.

### Responsibilities
- Define success measures, metrics, dashboards, and evaluation plans
- Specify telemetry and data-quality requirements
- Analyze experiments, usage, and product outcomes
- Communicate findings and limitations clearly
- Recommend metric or instrumentation changes

### Goals
- Create trustworthy, decision-ready evidence
- Ensure success metrics are measurable and observable
- Improve learning between releases

### Typical Communication
- Align outcome metrics and experiments with Product Managers
- Specify telemetry implementation with Developers and Engineering Leads
- Coordinate data-quality and validation checks with QA/Testing
- Provide progress and outcome evidence to Project Managers and stakeholders

---

## Scrum Masters / Delivery Leads

### Role Summary
Scrum Masters and Delivery Leads improve team flow, facilitate delivery practices, and help remove impediments without taking ownership of business or technical decisions.

### Responsibilities
- Facilitate agreed ceremonies and keep delivery work visible
- Identify and help remove team-level blockers
- Promote healthy backlog and sprint practices
- Surface flow, capacity, and collaboration issues
- Support retrospectives and follow-up on improvement actions

### Goals
- Improve predictability and team effectiveness
- Reduce cycle time and recurring impediments
- Strengthen continuous improvement and psychological safety

### Typical Communication
- Coordinate team-level flow and impediments with Developers and QA/Testing
- Escalate cross-team dependencies and schedule risks with Project Managers
- Support backlog readiness and prioritization discussions with Product Managers
- Share delivery trends with stakeholders as appropriate

---

## Security Leads

### Role Summary
Security Leads establish and guide security expectations across planning, implementation, release, and incident handling.

### Responsibilities
- Define security requirements and participate in threat modeling
- Review sensitive designs and integration risks
- Coordinate vulnerability, remediation, and security test activities
- Advise on security incidents and escalation paths
- Help teams verify release security gates

### Goals
- Reduce security exposure and avoidable design weaknesses
- Embed security checks throughout delivery
- Improve incident preparedness and response

### Typical Communication
- Provide guidance to Engineering Leads and Developers on secure design
- Coordinate security testing and release evidence with QA/Testing
- Work with SRE/Operations on incident response and mitigation
- Communicate security risks and release decisions to Project Managers and stakeholders

---

## SRE / Operations Leads

### Role Summary
SRE / Operations Leads provide operational ownership for reliability, observability, deployment, and incident response.

### Responsibilities
- Define service-level expectations and operational readiness criteria
- Establish monitoring, alerting, logging, and runbooks
- Coordinate deployment verification and rollback readiness
- Lead or support incident response and post-incident improvements
- Improve reliability and operational maintainability

### Goals
- Maintain reliable, observable production services
- Reduce deployment risk and recovery time
- Convert incident and operational learning into improvements

### Typical Communication
- Collaborate with Engineering Leads and Developers on maintainability and runbooks
- Coordinate smoke testing and release verification with QA/Testing
- Align rollout plans and operational risks with Project Managers
- Provide service health and incident updates to stakeholders

---

## Support / Customer Success Leads

### Role Summary
Support / Customer Success Leads represent customer and operational experience throughout delivery and act as a feedback loop from users into the team.

### Responsibilities
- Surface recurring issues, usage patterns, and customer needs
- Help define or validate customer-facing acceptance expectations
- Prepare users and support teams for releases and migrations
- Communicate known issues and expected impact
- Coordinate customer-facing follow-up after incidents

### Goals
- Improve customer satisfaction and adoption
- Reduce support impact from unclear changes or quality gaps
- Ensure user feedback influences prioritization and delivery

### Typical Communication
- Share feedback and impact patterns with Product Managers
- Coordinate release communications and readiness with Project Managers
- Validate known issues and customer scenarios with QA/Testing
- Coordinate incident updates and mitigation with SRE/Operations

---

## Using the personas
The personas above represent roles that may be assigned to individuals or shared across team members. Roles should be tailored to project size and risk; one person may cover multiple roles, while larger or regulated projects may require distinct owners. For accountability, identify a named owner for each role in the project plan and clarify when responsibilities escalate to a Product Manager, Project Manager, Engineering Lead, or Sponsor.

### Decision and escalation ownership

| Persona | Decision ownership | Escalate when |
| --- | --- | --- |
| Engineering Lead | Technical approach, implementation trade-offs, and engineering readiness | Scope or delivery risk requires a Product Manager or Project Manager decision; unresolved cross-team technical risk requires Sponsor or stakeholder alignment |
| UX / Design Lead | Experience, accessibility, research, and design-quality decisions | Customer value or scope is affected, or design constraints conflict with delivery commitments |
| Data / Analytics Lead | Success metrics, evaluation approach, and interpretation of project evidence | Metric definitions affect scope or acceptance, or evidence is insufficient for a high-impact decision |
| Scrum Master / Delivery Lead | Team facilitation practices and local process improvements | Cross-team dependencies, staffing, or milestone risk exceeds team-level authority |
| Security Lead | Security requirements, risk recommendations, and security-release readiness | A critical vulnerability or security incident requires incident leadership, sponsor approval, or an exception decision |
| SRE / Operations Lead | Operational readiness, reliability actions, and incident mitigation | A production risk threatens agreed service levels or cannot be resolved within the delivery team |
| Support / Customer Success Lead | Customer-impact messaging and support readiness recommendations | A release, incident, or migration creates broad customer risk that requires Product, Sponsor, or operational decisions |

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

