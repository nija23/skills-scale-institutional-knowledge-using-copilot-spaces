# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. Teams may assign the specialist responsibilities below to dedicated personas or to existing team members, depending on project needs.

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

## UX/UI Designer or Researcher

### Role Summary
UX/UI Designers and Researchers represent customer needs in product discovery and delivery. They lead user research, interaction design, visual design, and usability validation.

### Responsibilities
- Conduct user research and translate findings into design insights
- Create flows, prototypes, interaction patterns, and visual specifications
- Define usability criteria and validate solutions with users
- Participate in design reviews and test design implementations

### Goals
- Improve usability and customer satisfaction
- Reduce rework by resolving experience questions early
- Produce accessible, consistent designs that meet user needs

### Decision and Approval Boundaries
- Recommends experience and usability decisions, with Product Managers accountable for product trade-offs
- May approve designs within the agreed design system or escalation areas
- Escalates conflicts among customer needs, scope, and delivery constraints to the Product Manager and Project Manager

### Interactions with Existing Roles
- Works with Product Managers to turn research and requirements into prioritized solutions
- Partners with Developers on feasibility, implementation details, and design reviews
- Collaborates with QA/Testing on acceptance criteria, accessibility, and usability checks
- Provides updates to Project Managers on design dependencies and risks
- Consults Stakeholders on needs and validation while preserving customer evidence

### Typical Communication
- Research summaries and usability findings
- Wireframes, prototypes, design specifications, and design-system updates
- Design critiques, sprint planning, and acceptance reviews

---

## Tech Lead or Architect

### Role Summary
Tech Leads and Architects set technical direction and guide engineering trade-offs. They help the team deliver a maintainable, secure, and scalable solution.

### Responsibilities
- Define architecture and technical standards
- Lead solution design and code-review practices
- Identify technical dependencies and risks
- Help estimate engineering effort and resolve technical blockers
- Review significant implementation choices and promote reusable approaches

### Goals
- Maintain a sound, evolvable technical architecture
- Improve engineering quality and delivery predictability
- Balance speed, reliability, security, and maintainability

### Decision and Approval Boundaries
- Owns technical decisions within established standards and approved scope
- Recommends product trade-offs that require Product Manager or sponsor approval
- Escalates scope, capacity, or architectural risk through the Project Manager and Product Manager

### Interactions with Existing Roles
- Guides Developers on implementation and technical quality
- Works with Product Managers on feasibility, sequencing, and technical constraints
- Shares dependencies, estimates, and risks with Project Managers
- Aligns with QA/Testing on testability, integration, and operational quality
- Consults Security/Privacy and Operations/SRE personas when their expertise applies
- Briefs Stakeholders when technical decisions materially affect scope or milestones

### Typical Communication
- Technical design reviews and architecture decision records
- Engineering estimates and dependency reviews
- Code reviews and delivery-risk updates

---

## Business Analyst

### Role Summary
Business Analysts clarify business needs and workflows so that proposed solutions have complete, testable requirements.

### Responsibilities
- Elicit and analyze business needs, processes, and constraints
- Document current and target workflows and requirement sets
- Facilitate scope and priority discussions
- Define or refine acceptance criteria with delivery and QA teams
- Trace requirements and decisions to approved outcomes

### Goals
- Ensure requirements are clear, consistent, and feasible
- Reduce ambiguity and prevent scope gaps
- Improve traceability from business need to delivered capability

### Decision and Approval Boundaries
- Recommends scope interpretation and process changes
- Does not independently change approved priorities or commitments
- Escalates unresolved business decisions or conflicting requirements to the Product Manager and Stakeholders

### Interactions with Existing Roles
- Works with Stakeholders and Product Managers to refine needs and success measures
- Partners with Developers and the Tech Lead on feasibility and requirement interpretation
- Collaborates with UX/UI roles on process and experience design
- Supports QA/Testing in creating traceable acceptance criteria and test scenarios
- Keeps Project Managers informed of requirement changes and scope risks

### Typical Communication
- Requirements and process documentation
- User stories, acceptance criteria, and decision logs
- Workshops, backlog refinement, and stakeholder reviews

---

## Data and Analytics Lead

### Role Summary
Data and Analytics Leads ensure that projects collect reliable evidence and measure whether outcomes are achieved.

### Responsibilities
- Define instrumentation and analytics requirements
- Establish measurement plans and reporting expectations
- Validate data quality and interpretation
- Analyze usage and outcomes to inform product decisions
- Identify risks related to data availability, quality, or privacy

### Goals
- Produce trustworthy, actionable measurements
- Improve confidence in outcome and adoption decisions
- Prevent reporting and instrumentation gaps

### Decision and Approval Boundaries
- Owns measurement design and analytical methods within project scope
- Requires Product Manager approval for changes to success metrics or priority experiments
- Consults Security/Privacy leads on sensitive data and escalates unresolved privacy concerns

### Interactions with Existing Roles
- Partners with Product Managers to define success metrics and interpret results
- Works with Developers to specify events, data models, dashboards, and instrumentation tests
- Coordinates with QA/Testing on data validation and regression checks
- Raises measurement dependencies and risks to Project Managers
- Presents findings and limitations to Stakeholders

### Typical Communication
- Measurement plans and metric definitions
- Data-quality checks, dashboards, and analysis summaries
- Experiment, adoption, and outcome reviews

---

## Security and Privacy Lead

### Role Summary
Security and Privacy Leads advise projects on security, privacy, and compliance obligations and support proportionate risk treatment.

### Responsibilities
- Identify applicable security, privacy, and compliance requirements
- Review threat models, sensitive-data flows, controls, and mitigations
- Support security and privacy testing plans
- Escalate unresolved or high-impact risks through established incident and risk processes
- Promote secure and privacy-conscious engineering practices

### Goals
- Reduce security and privacy risk
- Support compliance and defensible risk decisions
- Embed controls early to avoid costly remediation

### Decision and Approval Boundaries
- Sets or approves security and privacy requirements that fall within policy
- Provides risk-based guidance and recommendations for unresolved trade-offs
- Escalates policy exceptions and material risks to designated owners and Sponsors

### Interactions with Existing Roles
- Consults the Tech Lead and Developers during architecture and implementation reviews
- Works with QA/Testing on security and privacy verification
- Partners with Product Managers on required scope and risk trade-offs
- Records concerns, mitigations, and approvals with the Project Manager
- Advises Data/Analytics roles on data minimization and data handling
- Uses established incident, on-call, and escalation paths for critical issues

### Typical Communication
- Threat models and privacy-impact assessments
- Security and compliance reviews
- Risk-register entries and incident communications

---

## Operations, SRE, or Support Representative

### Role Summary
Operations, SRE, and Support representatives ensure that services are supportable, observable, and ready for production use.

### Responsibilities
- Define operational readiness, monitoring, and alerting requirements
- Participate in release planning and rollback preparation
- Document support handoffs and known operational constraints
- Coordinate incident response and post-release operational follow-up
- Feed recurring support issues back into product and engineering work

### Goals
- Improve availability and operational readiness
- Reduce incident impact and mean time to recovery
- Create effective monitoring and support handoffs

### Decision and Approval Boundaries
- Recommends go-live readiness and operational acceptance
- May block release for unresolved material operational risks under agreed policy
- Escalates incidents and unresolved ownership or resource issues through Project Managers and incident leadership

### Interactions with Existing Roles
- Works with Developers and the Tech Lead on observability, deployment, and recovery
- Collaborates with QA/Testing on smoke tests and production-readiness checks
- Coordinates release windows and operational dependencies with Project Managers
- Provides risk and readiness input to Product Managers
- Shares incident patterns and customer impact with Stakeholders and support teams
- Consults Security/Privacy leads for operational security and incident coordination

### Typical Communication
- Readiness reviews and runbooks
- Monitoring and alert ownership
- Release checklists, handoffs, incident updates, and retrospectives

---

## Candidate Role Guidance

The personas above describe candidate roles rather than mandatory titles. Projects should add a role when dedicated expertise or clear accountability is needed. If a small team combines responsibilities, existing personas should explicitly record ownership for each activity and maintain clear handoffs and escalation paths.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Use the role interactions in this document to identify required participants, handoffs, approvals, and escalation paths at each project stage.

