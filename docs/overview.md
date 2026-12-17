# Overview

New mobile apps (Android and iOS) go from an intake brief to a store launch in six phases with four approval gates, built by a bot team per project running on Hermes Agent. No code is written until the MVP scope, the design and the architecture are all approved.

- [Overview](#overview)
- [Team](#team)
- [Phases and gates](#phases-and-gates)
- [Phase details](#phase-details)
  - [Phase 0: Discovery](#phase-0-discovery)
  - [Phase 1: Requirements and MVP scope](#phase-1-requirements-and-mvp-scope)
  - [Phase 2: Design](#phase-2-design)
  - [Phase 3: Architecture, stack and setup](#phase-3-architecture-stack-and-setup)
  - [Phase 4: Build](#phase-4-build)
  - [Phase 5: Store launch](#phase-5-store-launch)
- [Change management](#change-management)
- [How Hermes runs it](#how-hermes-runs-it)
- [Security and automation](#security-and-automation)
- [Resources and cost](#resources-and-cost)
- [Open questions](#open-questions)

## Overview

The workflow takes a new app idea from an intake brief to a live app in the Play Store and App Store. Bots do the work; the Product Owner approves every gate.

**Project types**

- **Own product:** discovery checks the idea is worth building.
- **Client project:** discovery checks the client's brief and lists gaps. The Product Owner handles the client directly, including the Statement of Work; the client is not part of the gates.

The type is the first question of the intake interview at project init.

**Roles**

- **Product Owner:** also acts as Project Manager and Release Manager. Approves all gates and change requests.
- **Bot team:** up to 13 bots per project, depending on its platforms and architecture, each with one job (see Team).
- **Hermes Agent:** runs the bots and the project board (see How Hermes runs it).

**Principles**

- No assumptions. Every project starts from the intake brief; gaps become questions to the Product Owner.
- One bot, one job. Each bot is named after a real job title.
- Bots propose; the Product Owner decides at the gates.
- MVP first. Version 1 holds only the approved must-haves; everything else goes to the backlog.
- Architecture follows scope. The backend approach (none, hosted or custom API) is chosen per project at Gate 3.
- Later versions never break users already on an earlier version.

## Team

Bots are reusable across workflows; each project team loads the New build workflow skill (see How Hermes runs it). Each project gets its own team; a bot joins only when the project needs its job.

| Bot | Job in a new build | Joins |
| --- | --- | --- |
| Project Coordinator | Sets up the board, runs the intake interview, writes status reports, chases blockers, logs change requests. Makes no decisions. | Always |
| Systems Analyst | Writes the Project Charter; turns it into requirements and the MVP scope; drafts store privacy answers; keeps the repo map | Always |
| UX Researcher | Target users, competitor apps and their store reviews, reference apps and the reference board; store keywords at launch | Always |
| UI/UX Designer | User flows, design system, Figma screens and prototype; store screenshots | Always |
| Software Architect | Proposes architecture, stack and backend approach | Always |
| Android Engineer | Builds the Android app | If the project has Android |
| iOS Engineer | Builds the iOS app | If the project has iOS |
| Backend Engineer | Builds the API or sets up the hosted backend | If Gate 3 approves a backend |
| Database Engineer | Designs the data model and runs schema changes | If Gate 3 approves a server database |
| Code Reviewer | Reviews every PR | Always |
| Test Engineer | Writes and runs tests on every PR | Always |
| QA Engineer | Full checks before each release | Always |
| DevOps Engineer | Project setup, environments, CI/CD, signing, store submission, resource booking | Always |

If a project goes cross-platform at Gate 3, one Mobile Engineer replaces the Android and iOS Engineers.

There is no design reviewer bot: the Product Owner reviews designs at Gate 2 using the design checklist in the [reference](reference.md).

## Phases and gates

![Phases and gates](images/phases-and-gates.png)

After Gate 1, design (Phase 2) and architecture (Phase 3) run in parallel. The build starts only when Gates 2 and 3 are both passed, and the project setup builds in CI.

## Phase details

Each phase is kept at a summary level; details are agreed phase by phase.

### Phase 0: Discovery

- **Starts with project init:** the Project Coordinator sets up the board and runs the intake interview in Hermes Desktop; the answers are saved as the intake brief ([reference](reference.md)).
- **Who:** Project Coordinator, Systems Analyst, UX Researcher
- **Does:** own product: checks the idea against the market and competitors. Client project: checks the client's brief and lists gaps for the Product Owner to raise with the client. Both: competitor apps and their store reviews, reference apps.
- **Output:** Project Charter (template in the [reference](reference.md)) and reference board.
- **Checkpoint: Discovery review.** The Product Owner decides go, revise or stop. Details: [Phase 0: Discovery](phases/0-discovery.md)

### Phase 1: Requirements and MVP scope

- **Who:** Systems Analyst
- **Does:** writes the main journeys first, then turns the charter into features and user stories with acceptance criteria. Ranks each feature Must, Should or Later, with at most 5 Musts in version 1; store-required features are listed separately.
- **Output:** requirements.md, using the template in the [reference](reference.md); on client projects, also a scope document PDF.
- **Gate 1: MVP scope.** The Product Owner approves, revises or stops. Store developer accounts are registered or confirmed by the Product Owner right after, since verification can take days. Details: [Phase 1: Requirements and MVP scope](phases/1-requirements-mvp-scope.md)

### Phase 2: Design

- **Who:** UI/UX Designer
- **Does:** user flows, one design system adapted per platform (Material Design for Android, Human Interface Guidelines for iOS), Design A/B/C for key screens, then the full screens and a prototype.
- **Output:** approved Figma design.
- **Gate 2: Design.** The Product Owner reviews with the design checklist.

### Phase 3: Architecture, stack and setup

- **Who:** Software Architect, Database Engineer (if a server database is proposed), DevOps Engineer
- **Does:** proposes the architecture, the stack, the backend approach and the data model for the MVP scope. Runs alongside Phase 2. After Gate 3, the DevOps Engineer sets up the repo, CI, environments and app signing.
- **Output:** architecture proposal using the template in the [reference](reference.md); an empty project that builds in CI.
- **Gate 3: Architecture.** Coding unlocks only when Gates 2 and 3 are both passed.

### Phase 4: Build

- **Who:** Backend Engineer (if any, backend first), Android and iOS Engineers (or one Mobile Engineer if cross-platform), Code Reviewer, Test Engineer
- **Does:** builds the MVP one feature at a time, in the order of the approved scope, with tests written alongside each feature.
- **Output:** reviewed, tested PRs and internal builds.
- **Per-PR check:** tests pass, Code Reviewer approves, the Product Owner merges.

### Phase 5: Store launch

- **Who:** QA Engineer, DevOps Engineer, Systems Analyst, UX Researcher, UI/UX Designer
- **Does:** QA runs the full checks; the team prepares the store listing, privacy policy and store privacy forms; closed testing; submission for store review; staged rollout. The backend (if any) goes live before the app.
- **Output:** the app live in the Play Store and App Store, following the store launch checklist.
- **Gate 4: Go/no-go.** The Product Owner decides.

## Change management

Ideas, bugs and requests can come from anyone at any phase, so change management runs across the whole workflow, not as a final phase.

- **One backlog.** The Project Coordinator logs every item with its source (who, which phase), type (bug, improvement, new feature) and what it affects (scope, design, app, backend).
- **The Product Owner triages** the backlog at a fixed rhythm: accept, later, or reject.

| When | What can go in |
| --- | --- |
| Before Gate 1 (scope open) | Any idea can go into the scope work |
| Gate 1 to Gate 2 (design open) | Ideas that fit the approved scope go into the design; new features go to later |
| After Gate 2 (design frozen) | Only bugs and small fixes, each as a change request the Product Owner approves; bigger changes wait for the next version |
| After launch | The backlog feeds the next version, which starts at the phase the change needs (a new feature starts at Phase 1, a UI tweak at Phase 2) |

## How Hermes runs it

These docs are the rulebook; Hermes Agent is the engine that follows it.

- **Each role is a Hermes Bot** with its own SOUL.md (role and standing rules), model, skills and tools. Shared rules (coding guidelines, gate rules) and platform checklists are skills.
- **One bot set for every workflow.** A bot's SOUL.md never names a workflow. The workflow steps are a skill that the project team loads at project init, so improving a bot improves it for every workflow.
- **Skills in three layers.** Each bot has its SOUL.md; the workflow skill holds one file per phase, loaded only when that phase runs; task skills are our own, each listing the outside skills it was based on.
- **One team per project, from one master template.** A master definition of each role is kept once; each new project gets a fresh team from it, so projects never share memory or context. Role improvements are made in the master and pushed to project teams.
- **One Kanban board per project.** Cards follow the phase order through dependencies. Each card has one assignee. Gate cards are assigned to the Product Owner, so no bot can pass a gate. Boards are isolated: a project's bots only see their own board.
- **Board setup, the intake brief and reports** are handled by the Project Coordinator from the workflow template.

**Limits when running projects in parallel**

- Machine resources: Hermes caps tasks running at once based on RAM; mobile builds are heavy, and iOS builds need macOS.
- Token cost grows with each active project.
- Gate approvals queue up with the Product Owner; a fixed review rhythm (for example daily) keeps work moving.

## Security and automation

Operations are fully automated, but bots never touch production directly: bots write code and trigger pipelines, and the CI/CD pipeline executes under fixed rules. Production credentials (backend, database, Play Console, App Store Connect, app signing keys) live only in the pipeline's secret store.

| Risk | Examples | How it runs |
| --- | --- | --- |
| Low | Staging deploys, test runs, internal and TestFlight builds | Fully automatic |
| Medium | Production backend deploy, staged app rollout | Automatic with guardrails: small rollout first, automatic rollback if errors or crashes rise |
| High (irreversible) | Deleting database columns, tables or data; changing credentials, permissions or signing keys | Never automatic: runs only after one tap of approval from the Product Owner |

**Guardrails**

- Each bot gets only the tools its job needs; bots that read untrusted content (web, reviews) cannot trigger pipelines or write to the repo.
- Bots run in sandboxed environments, not on production servers.
- App signing keys and certificates are created once at setup and stored only in the secret store; no bot can read them.
- The pipeline takes an automatic backup before every production schema change.
- Merges and deploys require passing checks; every pipeline run is logged.
- Short-lived credentials are used where the platform supports them.

## Resources and cost

Every phase is designed to share heavy resources fairly, spend tokens only where judgment matters, and reject slop. Details are in the [reference](reference.md).

**Shared resources**

- Tasks are marked heavy (Android emulator, iOS simulator, end-to-end tests, device matrix, full builds) or light (research, design, proposals, review, reports). Light tasks run freely; heavy tasks queue.
- Each heavy resource is booked through resource booking: a lock shared across all projects, run by a script with no AI model, owned by the DevOps Engineer. A bot that finds it busy moves its card to blocked until the lock is free.
- Heavy runs go to CI and cloud device testing where possible, so the local machine stays free. macOS CI runners cost more, so heavy iOS runs are kept to before release where possible.
- When projects compete for a resource, the project priority set by the Product Owner decides the order.

**Token efficiency and quality**

- Strong models only for judgment roles (Software Architect, UI/UX Designer, Code Reviewer); cheaper models for routine work.
- One card, one outcome, with acceptance criteria and linked inputs.
- Fixed output templates with length limits; every output shows evidence (file paths, test results, links).
- Once code exists, the Systems Analyst's repo map is read instead of rescanning the codebase.
- Linters, formatters and tests do mechanical checks; bots only act on failures.
- At most two revision rounds per card, then it escalates to the Product Owner.
- Each project has a token budget; the Project Coordinator reports usage per bot every week.

## Open questions

Parked until the phase-by-phase discussion.

- [ ] Pilot project: which new app goes first?
- [ ] Hermes setup: where Hermes runs, and which models each bot uses
- [ ] Client projects: is the app published under the client's developer account or the agency’s?
- [ ] Design system: one shared base design system reused across new apps, or a fresh one per project?
- [ ] Planning and reporting beyond the Hermes board (sprints, roadmap): needed, and in which tool?
- [ ] Figma free plan: 20 MCP calls a month. How does Phase 2 design work within that, or is a paid seat needed?
- [ ] Phase 2: should the UI/UX Designer pull design rules from competitor screens and write one design.md (design direction, gap, colour tokens, type, spacing, radius, motion, voice, and the empty, error and success screens) that every build card reads first?
- [ ] Gate 2: merge the Premium App Playbook's cheap test into the design checklist in the [reference](reference.md)?
- [ ] Phase 2: test the Figma prototype with about 5 target users before Gate 2 on own products?
