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

## Scrum Master / Delivery Facilitator

### Role Summary
The Scrum Master or Delivery Facilitator helps the team follow agreed delivery practices, improve flow, and resolve impediments.

### Responsibilities
- Facilitate sprint ceremonies, planning, reviews, and retrospectives
- Remove or escalate delivery blockers
- Coach the team on iterative practices and continuous improvement
- Identify recurring impediments and support their resolution

### Goals
- Improve team flow and predictability
- Reduce avoidable interruptions and handoff delays
- Strengthen psychological safety and accountability

### Typical Communication
- Daily standups and sprint planning
- Impediment and delivery-risk updates with the Project Manager
- Retrospective actions with Developers and QA

### Interactions and Accountability
- Works with the Project Manager on delivery risks, capacity, and cross-team dependencies.
- Helps Developers and QA maintain a healthy, focused sprint while respecting their ownership of technical work and quality decisions.

---

## UX Designer / Researcher

### Role Summary
The UX Designer or Researcher represents user needs and validates usability, accessibility, and interaction quality.

### Responsibilities
- Conduct or synthesize user research
- Define interaction patterns, prototypes, and accessibility requirements
- Collaborate on acceptance criteria and usability measures
- Validate designs through testing and feedback

### Goals
- Improve usability and accessibility
- Reduce the risk of building solutions that do not meet user needs
- Create consistent user experiences

### Typical Communication
- Discovery workshops and design reviews
- Prototype and usability-test findings
- Accessibility and acceptance-criteria updates

### Interactions and Accountability
- Partners with Product Managers on user needs, discovery, prioritization, and outcome validation.
- Works with Developers to ensure feasible implementation and with QA on usability and accessibility acceptance checks.
- Consults stakeholders for domain context while keeping the Product Manager accountable for prioritization decisions.

---

## Security Lead

### Role Summary
The Security Lead provides security guidance across design, implementation, testing, and release.

### Responsibilities
- Define security requirements and threat-modeling practices
- Review architecture and implementation for security risks
- Coordinate vulnerability remediation and security testing
- Advise on release security readiness

### Goals
- Reduce security risk and exposure
- Build security considerations into delivery decisions
- Ensure timely remediation of identified vulnerabilities

### Typical Communication
- Threat-modeling and security design reviews
- Vulnerability and remediation updates
- Security-readiness recommendations for releases

### Interactions and Accountability
- Advises Developers on secure design and implementation.
- Partners with QA on security testing and with the Technical Lead on architectural risk.
- Coordinates with Release/Operations owners on deployment controls and with Project Managers on security risks and escalations.
- Security ownership is shared: the Security Lead sets guidance, while delivery roles remain accountable for implementing and verifying controls.

---

## Release / Operations Owner

### Role Summary
The Release / Operations Owner coordinates deployment readiness, operational stability, rollback capability, and post-release verification.

### Responsibilities
- Plan deployment windows and operational readiness
- Maintain observability and rollback requirements
- Coordinate smoke tests and post-deployment verification
- Prepare support and incident-response information

### Goals
- Release safely and predictably
- Detect and recover from production issues quickly
- Maintain operational readiness and clear support handoffs

### Typical Communication
- Release-readiness reviews and deployment plans
- Operational metrics and incident updates
- Stakeholder and support announcements

### Interactions and Accountability
- Coordinates release criteria with Developers and QA.
- Works with the Project Manager on timing, stakeholder communication, and risk tracking.
- Collaborates with Security on deployment safeguards and with Technical Leads on operational architecture.
- Communicates launch status and support expectations to stakeholders and support teams.

---

## Technical Lead / Architect

### Role Summary
The Technical Lead or Architect establishes technical direction and helps the team make maintainable, feasible implementation decisions.

### Responsibilities
- Guide system design and technical standards
- Identify architectural dependencies and cross-team constraints
- Evaluate implementation trade-offs and technical debt
- Support design and code-review practices

### Goals
- Build scalable, maintainable, and operable solutions
- Reduce avoidable technical risk and integration surprises
- Improve technical consistency across delivery work

### Typical Communication
- Architecture and design reviews
- Technical estimation and dependency discussions
- Code-review guidance and risk escalations

### Interactions and Accountability
- Partners with Developers on design quality, implementation approaches, and code reviews.
- Works with Product Managers on feasibility and scope trade-offs and with Project Managers on dependencies and schedules.
- Collaborates with QA and Security on testability and risk controls.
- The Technical Lead advises and aligns technical direction; Developers retain accountability for implementation quality.

---

## Change / Communications Owner

### Role Summary
The Change / Communications Owner helps stakeholders understand upcoming changes and prepare for adoption, training, and support.

### Responsibilities
- Develop stakeholder communication and change plans
- Coordinate training and support materials
- Assess adoption and readiness risks
- Ensure consistent release and impact messaging

### Goals
- Improve stakeholder readiness and adoption
- Reduce confusion and avoidable support burden
- Communicate decisions and impacts consistently

### Typical Communication
- Stakeholder updates and change-readiness reviews
- Training and support-planning sessions
- Launch communications and feedback summaries

### Interactions and Accountability
- Works with the Product Manager to translate outcomes and product changes into clear messaging.
- Coordinates timing and stakeholder expectations with the Project Manager.
- Partners with Release/Operations owners and support teams for launch readiness and post-release support.
- Provides recommendations and coordinates adoption; final product and project decisions remain with the Product Manager and Project Manager.

---

## Data / Analytics Owner

### Role Summary
The Data / Analytics Owner ensures success measures, instrumentation, dashboards, and analysis plans support data-informed decisions.

### Responsibilities
- Define metrics and measurement requirements
- Plan instrumentation and dashboard validation
- Analyze outcomes and experiments
- Identify data quality and interpretation risks

### Goals
- Produce reliable evidence of project outcomes
- Improve decision quality through timely, relevant data
- Prevent misleading conclusions from incomplete or invalid measurements

### Typical Communication
- Metrics and experiment planning
- Dashboard and data-quality reviews
- Outcome reports and learning summaries

### Interactions and Accountability
- Partners with the Product Manager to define success metrics and evaluate outcomes.
- Works with Developers to implement telemetry and with QA to validate data quality and expected calculations.
- Shares findings with Project Managers and stakeholders to support delivery and adoption decisions.
- The Product Manager remains accountable for prioritizing outcomes, while the Data / Analytics Owner owns measurement quality and analysis guidance.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
