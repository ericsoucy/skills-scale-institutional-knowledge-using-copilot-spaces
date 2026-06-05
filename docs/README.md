# OctoAcme Project Management Docs

## Overview / Summary of Project Management Processes

OctoAcme uses a lightweight, repeatable project management approach that moves work through a clear lifecycle: initiation → planning → execution & tracking → release & deployment → close & retrospective. Work begins with a Project One-pager to capture the problem, measurable goals, stakeholders, and an initial timeline. Planning translates approved initiatives into a prioritized backlog with acceptance criteria, estimates, a Definition of Done, and a release plan.

Day-to-day execution is managed on a project board with columns like Backlog, Ready, In Progress, In Review, QA, and Done. Pull Requests should link to issues, include acceptance criteria, be kept small when possible, and pass CI (tests, linting, security scans) before merging. Releases follow pre-release and deployment checklists, include smoke tests in staging, and document rollback and post-deploy verification steps.

Roles and communication are explicit: Product Managers (PdM) define outcomes and prioritize the backlog; Project Managers (PM) coordinate delivery, schedules, risks, and stakeholder communications; Developers build and test features; QA validates acceptance criteria. The team cadence includes daily standups, weekly delivery syncs, PM+PdM alignment, demos at the end of sprints or milestones, and regular stakeholder updates. Risk management uses a Risk Register and defined escalation paths (team → PM → Product Lead → Sponsor).

## Docs Directory Contents

- [Project Management Overview](docs/octoacme-project-management-overview.md)
- [Project Initiation](docs/octoacme-project-initiation.md)
- [Project Planning](docs/octoacme-project-planning.md)
- [Execution and Tracking](docs/octoacme-execution-and-tracking.md)
- [Risks and Communication](docs/octoacme-risks-and-communication.md)
- [Release and Deployment](docs/octoacme-release-and-deployment.md)
- [Retrospective and Continuous Improvement](docs/octoacme-retrospective-and-continuous-improvement.md)
- [Roles and Personas](docs/octoacme-roles-and-personas.md)

Please update this README if new process documents are added to the docs/ folder. If you want this README to include additional navigation or a table of contents, open an issue or submit a PR using the "Add Content to Project Management Process Docs" issue template in .github/ISSUE_TEMPLATE.
