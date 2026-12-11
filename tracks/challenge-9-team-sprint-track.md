# Challenge 9 Track: Cross-Functional Team Sprint

**Duration:** 4-6 hours (five-hour core; extended backlog is optional)

**Difficulty:** ⭐⭐⭐

**Focus:** Develop a product from ideation to production deployment with a cross-functional team using GitHub Copilot

> This track needs a team of 4-6 people from different disciplines. It does not work solo.

## Team composition

Each person takes exactly one role. The minimum viable team is 4 people.

| Role | Required | What They Do |
|------|----------|--------------|
| Product Owner | Yes | Ideation, user stories, backlog management, acceptance, demo |
| Backend Developer | Yes | API design, business logic, database, server-side tests |
| Frontend Developer | Yes | UI components, routing, styling, API integration |
| QA Engineer | Yes | Test strategy, E2E test automation, bug reporting |
| DevOps Engineer | Yes | Devcontainer config, CI/CD, environment setup |
| Business Analyst | Optional | Acceptance criteria, analytics requirements, data modeling |

One person can take more than one role. A full-stack developer could cover backend and frontend (simplify the UI scope to match), or the PO could absorb the BA role.

## Prerequisites

Each team member needs the skills for their role:

- **PO / BA:** Familiarity with GitHub (Issues, Projects, Pull Requests). No code required.
- **Backend Dev:** Experience with Node.js/Express or Python/FastAPI
- **Frontend Dev:** Experience with React, Vue, or Svelte (TypeScript preferred)
- **QA:** Familiarity with test automation frameworks (Playwright recommended)
- **DevOps:** Familiarity with CI/CD concepts and GitHub Codespaces

All participants need a GitHub account with Copilot access.

## Technology stack

The team chooses their stack together. Recommended options:

- **Backend:** Node.js with Express (or Python with FastAPI)
- **Frontend:** React with TypeScript and Vite (or Vue/Svelte)
- **Database:** SQLite for development, PostgreSQL for production (optional)
- **Testing:** Playwright for E2E, Jest or pytest for unit tests
- **Infrastructure:** GitHub Codespaces (devcontainers), GitHub Actions
- **Collaboration:** GitHub Issues, GitHub Projects, GitHub Copilot app or VS Code
- **UI review:** Impeccable, installed manually by the frontend developer

## How this track works

1. The PO prototypes the core screens with Copilot in the team repository, reviews them in a browser, and creates stories and a backlog in GitHub Issues. The merged prototype and the stories are the baseline for development. Other roles set up tooling and project scaffolding.
2. **Sprint 1** -- All roles work in parallel on their piece. Developers build core features (adapting the prototype), QA writes tests, DevOps sets up infrastructure, the PO manages the board and reviews PRs.
3. **Sprint 2** -- The team integrates, adds advanced features, fixes bugs, and starts deploying.
4. **Ship and Demo** -- Production deployment, final testing, demo, retrospective.

The PO and BA own the backlog throughout: they triage bugs, review acceptance criteria, and prepare the demo. Roles communicate through GitHub Issues.

## The Challenge: CityPulse

Build CityPulse, a civic engagement platform for a fictional city government. Residents should be able to:

- **Report local issues** (potholes, broken streetlights, graffiti, noise complaints)
- **Browse community events** (posted by the city or by residents)
- **Track report status** (submitted, acknowledged, in progress, resolved)
- **View a dashboard** with neighborhood statistics (open reports, events this week, response times)

The stakeholder brief is in [challenges/challenge-9-team-sprint/docs/stakeholder-brief.md](../challenges/challenge-9-team-sprint/docs/stakeholder-brief.md). Read it as a team before sprint planning.

**Core scope:** report submission, readable report status, and upcoming events,
with API integration and a tested demo. The dashboard, authentication, and
agentic workflows are outside the core. Azure deployment is a stretch task
unless the team prepared an environment before the session.

## Getting started

Follow the [common setup steps](getting-started.md) first (clean start, custom instructions, custom agents, custom skills), then continue below.

### Open and inspect the challenge

Go to `challenges/challenge-9-team-sprint/`. Read the [stakeholder brief](../challenges/challenge-9-team-sprint/docs/stakeholder-brief.md) as a team before Stage 1, and skim the starter scaffolding for your role before the team commits to instructions or agents.

The devcontainer is at `.devcontainer/challenge-9-team-sprint/` with Node.js LTS, Python 3.11, GitHub CLI, and Playwright.

### Install and use Impeccable

The frontend developer follows the [shared manual installation and discovery checks](getting-started.md#5-install-impeccable-when-your-track-uses-it)
after clean setup. Preflight a source file in the exported frontend. Use `shape`
for the report-submission journey in Stage 2, then review the working form and
reports list in Stage 3. Preserve the agreed prototype behavior. QA checks one
accepted improvement against the story's acceptance criteria; the dashboard
stays optional.

### Repository instructions for this track

The team shares one `.github/copilot-instructions.md`, and everyone contributes to it. At minimum include:

- The project name (CityPulse) and what it does
- The team's chosen tech stack (backend framework, frontend framework, database)
- Code conventions the team agreed on (naming, file structure, API patterns)
- Non-negotiable: build on the merged prototype and change it only through branches, pull requests, and review

Keep role-specific context in each person's agent definition.

### Suggested custom agents

Each person builds an agent for their role on top of the shared repository instructions:

- The PO and BA use a Product and Analysis Agent to draft stories, acceptance criteria, data definitions, dashboard metrics, and release notes from stakeholder input. It should follow the team's format and flag ambiguity.
- Backend and frontend developers each create an Engineering Conventions Agent for their layer. It should propose endpoints or components that follow CityPulse's API, data model, component, and styling conventions.
- QA and DevOps each create a Quality and Infrastructure Agent for their responsibility. QA uses it to review Playwright E2E coverage and page objects for working features. DevOps uses it to review devcontainers, GitHub Actions, and environment changes.

Agree on the roster during sprint planning.

### Suggested custom skills

Agree on shared workflow skills for board updates and handoffs:

- A Sprint Board Sync Skill updates issue status, links the PR, and records scope changes after each merge.
- A Discovery Handoff Skill checks the prototype against the development team's needs and records what is out of scope before Sprint 1.

Search the shared [examples guidance](getting-started.md#4-learn-from-examples-then-write-your-own) for terms like "team sprint agents", "issue sync skill", and "cross-functional instructions" before you draft your own.

---

## Tips for using Copilot on this track

- **PO:** Write a rough story first, then ask Copilot to sharpen it. Use the GitHub MCP server to batch-create Issues from your stories file.
- **Developers:** Describe the API contract or component structure in a comment before generating. The specifics (field names, status codes, prop types) matter more than length.
- **QA:** Describe the user flow you want to test, then ask for Playwright code.
- **DevOps:** State the target ("devcontainer with Node 20, Python 3.11, and PostgreSQL") and let Copilot fill in the details.
- Use project terms (reports, categories, locations) rather than generic CRUD terms in prompts.

## Resources

- [Troubleshooting Guide](../TROUBLESHOOTING.md)

---

Next: [Stages](challenge-9-team-sprint-track/stages.md)
