# OctoAcme Project Management Docs

## Overview / Summary of Project Management Processes
OctoAcme uses a lightweight, structured approach to move work from idea to production. Projects begin with a concise Project One-pager to validate the problem, define measurable success metrics, and align stakeholders. Once approved, teams perform planning activities to build a prioritized backlog, estimate work, and create a release plan with a clear Definition of Done.

Execution follows an explicit board workflow (Backlog → Ready → In Progress → In Review → QA → Done) and encourages small, reviewable pull requests that run automated tests and linters in CI before review. Releases are categorized (patch, minor, major) and require pre-release checks such as smoke tests, rollback plans, and release notes. Retrospectives and continuous improvement convert lessons into tracked action items.

Roles and responsibilities are defined so ownership is clear: Product Managers set outcomes and success metrics, Project Managers coordinate delivery and risks, Developers implement and test code, and QA validates acceptance criteria and runs test plans. Communication is regular and intentional — daily standups, weekly delivery syncs, PM–PdM alignment, and stakeholder updates — with templates for weekly status and incident communications.

## Docs Directory Contents
- [Project Management Overview](docs/octoacme-project-management-overview.md)
- [Project Initiation](docs/octoacme-project-initiation.md)
- [Project Planning](docs/octoacme-project-planning.md)
- [Execution and Tracking](docs/octoacme-execution-and-tracking.md)
- [Risks and Communication](docs/octoacme-risks-and-communication.md)
- [Release and Deployment](docs/octoacme-release-and-deployment.md)
- [Retrospective and Continuous Improvement](docs/octoacme-retrospective-and-continuous-improvement.md)
- [Roles and Personas](docs/octoacme-roles-and-personas.md)

## How to Propose Changes
To suggest updates or add new content, open an issue using the "Add Content to Project Management Process Docs" template: .github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml. For small edits you can open a pull request; for larger changes follow the template and include acceptance criteria and a brief rationale.

(Related issue: #2)