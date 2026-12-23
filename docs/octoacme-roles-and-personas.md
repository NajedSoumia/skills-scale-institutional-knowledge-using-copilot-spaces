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

## Scrum Master / Delivery Lead

### Role Summary
The Scrum Master or Delivery Lead facilitates team delivery, improves workflow, and helps the team remove impediments while maintaining sustainable iteration practices.

### Responsibilities
- Facilitate standups, sprint planning, reviews, and retrospectives
- Identify and remove team-level blockers or escalate dependencies
- Coach the team on process health, flow, and continuous improvement
- Maintain visibility into capacity, delivery trends, and impediments
- Protect the team from conflicting or frequently changing priorities

### Goals
- Improve predictability and delivery flow
- Reduce avoidable interruptions and unplanned work
- Build a self-organizing, continuously improving team

### Typical Communication
- Daily team ceremonies and planning sessions
- Delivery flow and impediment reports
- Collaboration with the PM on risks and cross-team dependencies

### Interactions with Existing Roles
- Works with the Project Manager to surface delivery risks, schedules, and cross-team dependencies.
- Works with Developers to understand capacity, blockers, and technical dependencies.
- Works with the Product Manager to keep the backlog sequenced and ready for delivery.

### Decision and Escalation Rights
The Delivery Lead facilitates team decisions and escalates unresolved delivery blockers, capacity concerns, or priority conflicts to the Project Manager and Product Manager.

---

## UX/UI Designer

### Role Summary
The UX/UI Designer represents the user's needs in product discovery and delivery through research, interaction design, and experience validation.

### Responsibilities
- Conduct or synthesize user research and usability feedback
- Create workflows, prototypes, and interface specifications
- Define interaction and accessibility requirements
- Review implementations for fidelity and usability
- Validate proposed designs with users and delivery stakeholders

### Goals
- Improve usability, accessibility, and customer satisfaction
- Reduce rework caused by unclear or untested experience requirements
- Create consistent, understandable product interactions

### Typical Communication
- Discovery sessions and design reviews
- Wireframes, prototypes, design specifications, and usability findings
- Collaboration with Product, Engineering, and QA throughout delivery

### Interactions with Existing Roles
- Partners with the Product Manager to translate customer needs into product requirements.
- Collaborates with Developers to ensure designs are feasible and implemented accurately.
- Works with QA/Testing to define usability, accessibility, and acceptance checks.
- Coordinates with the Project Manager on design reviews and user-validation dependencies.

### Decision and Escalation Rights
The Designer recommends experience and accessibility decisions and escalates unresolved customer-impacting trade-offs to the Product Manager and delivery leads.

---

## Business Analyst

### Role Summary
The Business Analyst clarifies stakeholder needs and turns them into complete, actionable requirements that can guide delivery and validation.

### Responsibilities
- Gather and document business needs and process requirements
- Analyze stakeholder workflows, gaps, and constraints
- Define and maintain acceptance criteria and requirement traceability
- Facilitate requirement clarification and backlog refinement
- Validate that delivered outcomes meet the documented business need

### Goals
- Reduce ambiguity in requirements and acceptance criteria
- Improve alignment between stakeholder needs and delivered solutions
- Surface process constraints before implementation

### Typical Communication
- Requirement workshops and backlog refinement
- Process maps, user stories, acceptance criteria, and validation notes
- Regular reviews with stakeholders, Product, Delivery, and QA

### Interactions with Existing Roles
- Works with the Product Manager to clarify problems, outcomes, and prioritization.
- Works with stakeholders to document needs and resolve requirement conflicts.
- Partners with Developers and QA/Testing to make acceptance criteria testable and measurable.
- Coordinates with the Project Manager on requirement decisions and dependencies.

### Decision and Escalation Rights
The Business Analyst recommends requirement interpretations and escalates conflicting or unresolved stakeholder needs to the Product Manager and Project Manager.

---

## Release Manager / Release Coordinator

### Role Summary
The Release Manager or Release Coordinator owns release readiness and coordinates the activities required to deliver a safe, timely production change.

### Responsibilities
- Schedule release windows and coordinate go/no-go decisions
- Confirm deployment, verification, rollback, and communication plans
- Track release dependencies, approvals, and readiness criteria
- Coordinate staged rollout and post-deployment verification
- Maintain release records and stakeholder notifications

### Goals
- Deliver production changes with reduced operational risk
- Improve consistency and completeness of release preparation
- Ensure timely rollback or mitigation decisions when needed

### Typical Communication
- Release planning and go/no-go meetings
- Deployment plans, release checklists, and release notes
- Rollout updates to delivery, Support, Operations, and stakeholders

### Interactions with Existing Roles
- Works with the Project Manager on release timing, dependencies, and status.
- Works with Developers to confirm release candidates and deployment requirements.
- Works with QA/Testing to verify acceptance, smoke tests, and release evidence.
- Works with Operations and Customer Support on rollout readiness and incident communication.

### Decision and Escalation Rights
The Release Manager recommends release readiness and may pause or recommend rollback for unresolved release risks, escalating critical decisions to the Project Manager, Product Manager, and Sponsor as appropriate.

---

## Security Lead / Security Champion

### Role Summary
The Security Lead or Security Champion ensures that security requirements, threat risks, and remediation activities are incorporated throughout delivery.

### Responsibilities
- Define relevant security requirements and threat-modeling needs
- Review designs and implementations for security risk
- Coordinate security testing and remediation activities
- Maintain release security findings and exceptions
- Support incident response and security escalation

### Goals
- Reduce security vulnerabilities and exposure
- Make security a routine part of planning and delivery
- Ensure residual risks are visible and explicitly accepted

### Typical Communication
- Threat-model and security design reviews
- Security findings, remediation plans, and risk exceptions
- Release gates and incident escalation channels

### Interactions with Existing Roles
- Partners with Developers on secure implementation and code reviews.
- Works with QA/Testing on security test coverage and remediation validation.
- Provides security readiness input to the Release Manager.
- Works with the Project Manager to track and escalate security risks.
- Coordinates with Operations and incident-response owners during security incidents.

### Decision and Escalation Rights
The Security Lead recommends security controls and may recommend blocking a release for unresolved critical risk, with explicit approval or exception decisions owned by designated security leadership or the Sponsor.

---

## Site Reliability Engineer / Operations Lead

### Role Summary
The Site Reliability Engineer or Operations Lead ensures that delivered services are observable, supportable, scalable, and ready for production operation.

### Responsibilities
- Define availability, capacity, observability, and recovery requirements
- Review operational readiness and incident-response plans
- Coordinate monitoring, alerting, and production smoke tests
- Support deployment and rollback activities
- Improve reliability through root-cause analysis and follow-up actions

### Goals
- Improve service reliability and operational visibility
- Reduce incident frequency and recovery time
- Ensure operational needs are addressed before launch

### Typical Communication
- Operational readiness reviews and incident retrospectives
- Runbooks, dashboards, alerts, capacity plans, and recovery tests
- Collaboration with delivery teams and Support during launches

### Interactions with Existing Roles
- Partners with Developers to implement reliable patterns and observable telemetry.
- Works with QA/Testing on production smoke tests and failure scenarios.
- Provides operational readiness guidance to the Release Manager.
- Works with Customer Support to document known issues and operational handoffs.
- Escalates production risk to the Project Manager and incident leadership.

### Decision and Escalation Rights
The Operations Lead approves operational readiness from an operations perspective and escalates unresolved availability or recovery risks before release.

---

## Customer Support Lead

### Role Summary
The Customer Support Lead represents customer impact and operational needs, ensuring teams understand support expectations and are prepared for incidents or releases.

### Responsibilities
- Collect and summarize customer feedback and recurring issues
- Prepare support documentation, knowledge articles, and escalation routes
- Coordinate customer-facing communication during incidents and releases
- Identify support readiness gaps for new features
- Feed customer evidence into prioritization and improvement work

### Goals
- Improve customer experience and resolution times
- Prevent avoidable support demand and escalation
- Keep customers informed during incidents and releases

### Typical Communication
- Support readiness reviews and incident updates
- Customer feedback summaries and known-issue reports
- Release notes, support documentation, and escalation guidance

### Interactions with Existing Roles
- Works with the Product Manager to communicate customer pain points and prioritize evidence.
- Works with the Project Manager to identify support readiness and rollout dependencies.
- Works with the Release Manager on release communications and known issues.
- Partners with Operations and Developers to triage incidents and document fixes.

### Decision and Escalation Rights
The Support Lead identifies customer-impact severity and recommends communication or postponement decisions, escalating critical customer risk to the Product Manager and incident leadership.

---

## Stakeholder / Executive Sponsor

### Role Summary
The Stakeholder or Executive Sponsor provides strategic direction, resolves organizational constraints, and authorizes major commitments or trade-offs.

### Responsibilities
- Confirm that the project supports strategic objectives
- Resolve high-impact cross-organizational dependencies
- Approve major scope, budget, or schedule decisions
- Provide timely sponsorship and remove organizational barriers
- Hold delivery leaders accountable for outcomes and risk reporting

### Goals
- Ensure projects deliver durable business value
- Align resources and priorities across organizational boundaries
- Resolve decisions that exceed team-level authority

### Typical Communication
- Milestone reviews and executive status updates
- Decision logs, risk escalations, and investment summaries
- Regular sponsorship touchpoints with PM and Product leadership

### Interactions with Existing Roles
- Works with the Project Manager for status, risks, dependencies, and escalation decisions.
- Works with the Product Manager on outcome trade-offs and strategic prioritization.
- Works with delivery leaders and teams to confirm resources, decisions, and organizational support.
- Reviews recommendations from Security and Operations for high-impact risk acceptance.

### Decision and Escalation Rights
The Sponsor makes or delegates final decisions on major scope, funding, timing, or risk acceptance and escalates strategic concerns to appropriate executive leadership.

---

## Role Tailoring

Small projects may assign multiple personas to the same person, provided responsibilities and decision authority remain explicit. Larger or higher-risk projects should assign critical personas separately and document primary and backup owners. Teams should add a persona only when it introduces clear accountability; otherwise, retain the work under an existing role.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

