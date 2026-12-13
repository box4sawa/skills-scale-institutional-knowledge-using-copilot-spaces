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

## Technical Lead / Architect

### Role Summary
Technical Leads own technical design decisions and quality standards for the project. They ensure solutions are feasible, maintainable, and aligned with the architecture.

### Responsibilities
- Own technical design decisions and review architecture for major features
- Set coding, testing, and quality standards
- Arbitrate technical trade-offs and resolve design disagreements
- Assess feasibility of proposed scope with Product Managers

### Interactions with Existing Roles
- **Developers:** Guide design and review code; set standards they follow
- **Product Managers:** Advise on feasibility and trade-offs during scoping
- **Project Managers:** Escalate technical risks and dependencies

### Goals
- Keep the system maintainable and scalable
- Reduce rework caused by unclear or infeasible designs

### Typical Communication
- Design reviews and architecture decision records
- Code review guidance and technical risk reports

---

## QA / Test Lead

### Role Summary
QA / Test Leads define how quality is verified and own the quality gates that determine release readiness.

### Responsibilities
- Define the test strategy and acceptance test approach
- Translate acceptance criteria into test cases
- Own quality gates for release readiness
- Track defect trends and report quality metrics

### Interactions with Existing Roles
- **Product Managers:** Confirm acceptance criteria are testable
- **Developers:** Collaborate on test automation and defect triage
- **Release Manager:** Provide go/no-go input based on quality gates

### Goals
- Prevent defects from reaching production
- Make release readiness objective and visible

### Typical Communication
- Test plans and quality reports
- Defect triage meetings and release readiness reviews

---

## Release Manager

### Role Summary
Release Managers coordinate how and when changes reach production safely. They own the release calendar, deployment process, and rollback decisions.

### Responsibilities
- Own the release calendar and deployment windows
- Verify release checklists are complete
- Coordinate deployments and rollback decisions
- Communicate release status to stakeholders

### Interactions with Existing Roles
- **Project Managers:** Align release schedule, scope, and communications
- **QA / Test Lead:** Rely on quality gate sign-off
- **Technical Lead:** Confirm technical readiness
- **Operations / SRE:** Coordinate deployment execution and handoff

### Goals
- Deliver releases predictably with minimal disruption
- Keep rollback paths fast and tested

### Typical Communication
- Release notes and release readiness checklists
- Deployment announcements and go/no-go decisions

---

## Operations / SRE (On-call Engineer)

### Role Summary
Operations / SRE engineers keep production services reliable. They own monitoring, incident response, and post-release stability.

### Responsibilities
- Own production monitoring and alerting
- Lead incident response and post-incident reviews
- Provide operational readiness input for launches
- Monitor post-release stability

### Interactions with Existing Roles
- **Release Manager:** Receive release handoffs and confirm operational readiness
- **Technical Lead:** Escalate systemic reliability issues
- **Project Managers:** Report incident impact and follow-up actions
- **Retrospectives:** Feed incident findings into continuous improvement

### Goals
- Maintain service availability and performance
- Reduce mean time to detect and recover from incidents

### Typical Communication
- Incident reports and runbooks
- On-call handoff notes and reliability reviews

---

## Security & Compliance Reviewer

### Role Summary
Security & Compliance Reviewers verify that designs and changes meet security and compliance requirements, and they keep audit evidence current.

### Responsibilities
- Review designs and high-risk changes for security and compliance requirements
- Approve or reject policy exceptions
- Track audit evidence for releases

### Interactions with Existing Roles
- **Technical Lead:** Review designs early in the process
- **Developers:** Review flagged pull requests and advise on remediation
- **Release Manager:** Provide security sign-off for releases

### Goals
- Identify security and compliance risks before they reach production
- Keep audit evidence complete and easy to retrieve

### Typical Communication
- Security review findings and exception records
- Compliance checklists and audit evidence logs

---

## Executive Sponsor

### Role Summary
Executive Sponsors provide authority, funding, and strategic direction for projects. They make final decisions on escalated scope and priority questions and remove organizational blockers.

### Responsibilities
- Approve project charters and funding
- Make final scope and priority decisions when escalated
- Remove organizational blockers

### Interactions with Existing Roles
- **Project Managers:** Receive status and risk reports; act on escalations
- **Product Managers:** Decide on trade-off proposals that exceed team authority

### Goals
- Ensure projects deliver business value on time
- Make timely, informed decisions on escalations

### Typical Communication
- Steering committee updates and decision memos
- Escalation reviews

---

## Scrum Master / Agile Coach

### Role Summary
Scrum Masters and Agile Coaches help the team apply agile practices effectively. They facilitate ceremonies and remove team-level impediments.

### Responsibilities
- Facilitate standups, planning, reviews, and retrospectives
- Remove team-level impediments
- Coach the team on agile practices

### Interactions with Existing Roles
- **Project Managers:** Co-plan sprints and retrospectives
- **Developers and Product Managers:** Support backlog refinement and workflow
- **Retrospectives:** Surface recurring impediments for continuous improvement

### Goals
- Maintain a healthy, self-organizing team
- Reduce recurring impediments

### Typical Communication
- Ceremony agendas and impediment logs
- Team health and retrospective summaries

---

## Stakeholder / Customer Representative

### Role Summary
Stakeholder / Customer Representatives provide domain requirements and feedback, and represent end-user needs throughout the project.

### Responsibilities
- Provide domain requirements and priorities
- Participate in acceptance reviews
- Validate deliverables before release

### Interactions with Existing Roles
- **Product Managers:** Provide input on priorities and acceptance criteria
- **QA / Test Lead:** Support user acceptance testing
- **Project Managers:** Receive status reports and sign-off requests

### Goals
- Ensure delivered solutions meet user needs
- Provide timely, actionable feedback

### Typical Communication
- Acceptance review sessions and feedback notes
- Stakeholder status briefings

---

## RACI Summary

R = Responsible, A = Accountable, C = Consulted, I = Informed

| Process | Developers | Product Managers | Project Managers | Technical Lead | QA / Test Lead | Release Manager | Operations / SRE | Security & Compliance | Executive Sponsor | Scrum Master | Stakeholder |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Release approval | R | C | C | C | C | A | C | C | I | I | I |
| Risk escalation | C | C | A | C | I | I | C | C | R | I | I |
| Scope change | C | A | C | C | C | I | I | I | R | I | C |

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- The RACI summary shows which personas are Responsible, Accountable, Consulted, and Informed for key processes.

