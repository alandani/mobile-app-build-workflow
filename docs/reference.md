# Reference

Detailed forms, templates and checklists used by the workflow in the [overview](overview.md) and the phase docs.

- [Intake brief](#intake-brief)
- [Project Charter](#project-charter)
- [Design genres](#design-genres)
- [Requirements and MVP scope](#requirements-and-mvp-scope)
- [Architecture and stack proposal](#architecture-and-stack-proposal)
- [Gate 2 design checklist](#gate-2-design-checklist)
- [Testing details](#testing-details)
- [Store launch checklist](#store-launch-checklist)
- [Resources and cost details](#resources-and-cost-details)

## Intake brief

The Project Coordinator asks these questions one at a time in the intake interview (Hermes Desktop chat) and saves the answers as intake-brief.md. Required fields must be answered before research starts; anything else left blank becomes a question, not an assumption.

| Field | What to fill in | Required |
| --- | --- | --- |
| Project type | Client project or own product | Yes |
| Working name | Name used for the board, folder and repo |  |
| Client (client projects only) | Client name and contact person |  |
| Source material | Client brief, documents and links |  |
| Problem and goal | What the app solves, and measurable success | Yes |
| Target users and markets | Who uses it, and in which countries or languages | Yes |
| Platforms | Android, iOS or both | Yes |
| Must-have ideas | First list of features; Phase 1 refines it |  |
| Known competitors or reference apps | Apps the Product Owner already knows; optional |  |
| Constraints | Deadline, budget, systems the app must connect to |  |
| Existing assets | Brand, designs, domain, store developer accounts |  |
| Sensitive data | Personal data, payments, health, location, or none |  |
| Monetisation | Free, paid, subscription, ads, or not decided |  |

## Project Charter

The Systems Analyst writes this at the end of Phase 0 as project-charter.md: 2 pages at most, plus the appendix. On client projects it is also exported to PDF. The Product Owner records the decision in section 11.

| # | Section | Content |
| --- | --- | --- |
| 1 | Summary | Name, type, client (if any), platforms, version, date |
| 2 | Problem and goal | The problem, a one-sentence value proposition, and measurable success criteria |
| 3 | Target users and markets | Who, where, which languages |
| 4 | High-level scope | Must-have ideas and what is out; Phase 1 finalises it |
| 5 | Market findings | Competitors, review themes with counts, how the app will differ; link to the reference board |
| 6 | Design direction | Proposed direction (a reference genre, a variation or its own) with the reason (what users do in the app), the pattern competitors share, and the gap to own |
| 7 | Constraints | Deadline, budget, systems the app must connect to |
| 8 | Open questions | Everything unanswered; on client projects, each marked blocking or not |
| 9 | Risks | Top 3 to 5, each with a mitigation |
| 10 | Roles | Product Owner as approver, and the bots expected to join |
| 11 | Recommendation and decision | Own product: build, pivot or drop; client project: proceed or blocking gaps. Then the Product Owner's decision and date |
| A | Appendix | Competitor table and review-theme evidence |

## Design genres

The five genres below are a reference, not a fixed list. A project can follow one, adapt one, or take its own direction, as long as it is one clear direction chosen by what users do in the app, not by taste; mixing several brings back the generic look. The UX Researcher proposes the direction in Phase 0; the UI/UX Designer turns it into the design language in Phase 2.

| Genre | Fits apps people open to | Typical traits | How it stands out |
| --- | --- | --- | --- |
| Quiet | Finish a task (tools, finance, planning, travel) | Calm neutral palette with one accent; hierarchy carried by type; generous space | One memorable moment worth sharing |
| Character | Return every day (habits, learning, wellness, kids) | A mascot with feelings; soft rounded shapes; one strong brand colour; rewarding celebrations | The mascot does real work in the app, not decoration |
| Atmosphere | Enter a mood (sleep, meditation, focus) | Immersive imagery; soft or dark palette; slow motion; little text; sound | A signature material or object of its own |
| Data | Follow their life in numbers (fitness, health, sleep, money) | A single key number per screen; colour with meaning; visual gauges over tables | Every number explained in plain words |
| Loud | Show their taste (social, events, dating, creators) | Oversized type; user content as the main visual; personal themes; playful copy | Bold surfaces held together by a strict grid |

Adapted from The Premium App Playbook (Builder Cult), a paid book; the wording here is our own.

## Requirements and MVP scope

The Systems Analyst fills this in at Phase 1 as requirements.md, from the intake brief and the Project Charter. The Product Owner approves the Must and store-required rows at Gate 1; Should and Later rows go to the backlog.

**Value proposition:** one sentence, copied from charter section 2.

**Main journeys** (3 to 5, written before the features; one runs from the store listing to the first useful result)

| Journey | Steps | Features used |
| --- | --- | --- |
|  |  |  |

**Features**

| Feature | User story | Acceptance criteria | Priority and reason | Source |
| --- | --- | --- | --- | --- |
|  | As a \[user\], I want \[action\] so that \[benefit\] | Given / When / Then | Must, Should or Later, with a one-line reason | Brief, charter, review theme or Product Owner |

Must test: without it, the app no longer delivers its value proposition or a main journey breaks. At most 5 Musts in version 1.

**Store-required features** (marked Required for store approval; outside the 5 Musts)

| Feature | Triggered by | Store rule |
| --- | --- | --- |
|  | The Must that needs it | Link to the current Apple or Google rule |

**Review themes:** each top theme from the charter, with the feature that answers it, or “not addressed” and the reason.

**Non-functional needs** (each answered or marked not needed)

- Privacy and data stored (what, where, for how long)
- Sign-in and accounts
- Offline use
- Languages and regions
- Minimum Android and iOS versions
- Accessibility
- Analytics and crash reporting

**Success measures**

| Success criterion (charter section 2) | Analytics event, or measured manually |
| --- | --- |
|  |  |

**Open questions:** each names who answers it.

**Scope document (client projects):** exported to PDF after Gate 1. Holds what is in scope (Musts and store-required features, with acceptance criteria), what is out of scope or later, assumptions, non-functional needs and open questions. Sources and ranking reasons stay internal.

## Architecture and stack proposal

The Software Architect fills this in at Phase 3, using the approved MVP scope as evidence. Library and tool versions are checked at the time of writing, not recalled.

**Backend approach**

| Option | When it fits | Main risk |
| --- | --- | --- |
| No backend | Data stays on the phone; no accounts, sync or sharing between users | Hard to add sync or accounts later |
| Hosted backend service | Standard needs (accounts, database, storage, notifications) with little custom logic | Vendor lock-in; cost grows with users |
| Custom API and database | Custom business logic, integrations, or data the team must fully control | More to build, host and maintain |

**App approach**

| Option | When it fits | Main risk |
| --- | --- | --- |
| Native per platform | One platform only, or heavy use of platform-specific features | Two codebases when both platforms are needed |
| Cross-platform | Both platforms with mostly shared screens and logic | Platform-specific features and performance |

**Stack**

| Layer | Proposed | Reason | Risk | Alternative considered |
| --- | --- | --- | --- | --- |
| Language |  |  |  |  |
| UI |  |  |  |  |
| Architecture |  |  |  |  |
| Data storage |  |  |  |  |
| Networking / backend |  |  |  |  |
| Build and CI |  |  |  |  |

The proposal states the recommended option, the evidence from the MVP scope, the effort for each option, and what each option rules out later.

## Gate 2 design checklist

The Product Owner uses this to review the Figma design before approving Gate 2.

- [ ] Every Must feature from Gate 1 has a screen and a flow
- [ ] Text and icons have enough contrast in light and dark mode
- [ ] Tap targets are large enough to hit easily
- [ ] Spacing, colours and type follow the design system on every screen
- [ ] Platform conventions are followed: Material Design on Android, Human Interface Guidelines on iOS (navigation, back behaviour, system controls)
- [ ] Empty, loading and error states are designed
- [ ] Screens still work with large system font
- [ ] First-run experience is designed (onboarding, permission requests, sign-in if any)
- [ ] The prototype covers the main user journeys end to end
- [ ] Ideas from the reference board that were used are recorded

## Testing details

Testing is split between two bots: fast checks on every PR, full checks before each release. Tools listed are candidates; the final choice follows the stack approved at Gate 3.

**Test Engineer: every PR**

| Check | App | Backend (if any) |
| --- | --- | --- |
| Unit tests | Logic and data layer | Endpoints and business logic |
| Screen and visual checks | Screen UI tests; screenshot comparison against approved designs | — |
| Acceptance tests | The feature's acceptance criteria from the MVP scope | The feature's acceptance criteria from the MVP scope |
| Contract checks | — | Responses match what each released app version expects |
| Schema changes | — | Run against sample data |

A failing check blocks the merge. Every bug found later gets a new test here.

**QA Engineer: before each release**

| Check | Purpose | Candidate tools |
| --- | --- | --- |
| End-to-end flows | Real user journeys, tapping through the app | Maestro |
| Upgrade test (from version 2 on) | The previous version with data updates to the new version | Maestro flow |
| Device matrix | Different phones and OS versions (Android and iOS) | Firebase Test Lab |
| Accessibility | Contrast, tap targets, screen reader labels | Accessibility Scanner (Android), Accessibility Inspector (iOS) |
| Real users | Closed testing before public rollout | Play Console testing tracks, TestFlight |

**Scenarios:** the QA Engineer writes Given / When / Then scenarios from the approved flows, covering the happy path, edge cases (empty data, long text, rotation, dark mode) and failures (no network, permission denied, app killed in the background).

## Store launch checklist

The DevOps Engineer runs this at Phase 5 with the QA Engineer. Store rules change often, so current Play Console and App Store requirements are checked at launch time, not recalled.

**Accounts and identity**

- [ ] Play Console and Apple developer accounts verified (registered by the Product Owner after Gate 1)
- [ ] Android package name and iOS bundle ID fixed; they cannot change after launch
- [ ] Signing keys and certificates created and stored only in the pipeline's secret store

**Listing**

- [ ] App name, short and full description, keywords (UX Researcher)
- [ ] Icon and screenshots for each required device size (UI/UX Designer)
- [ ] Category, content rating questionnaire, contact details

**Privacy and permissions**

- [ ] Privacy policy published at a public URL
- [ ] Play Console data safety form and App Store privacy details match what the app really collects (drafted by the Systems Analyst, confirmed by the Product Owner)
- [ ] Every permission the app asks for is needed and explained to the user

**Release**

- [ ] Backend (if any) live and monitored before the app is submitted
- [ ] Closed testing done (Play Console testing track, TestFlight)
- [ ] Time allowed for store review
- [ ] Staged rollout plan, with crash and error monitoring and a halt rule

## Resources and cost details

**Heavy and light tasks**

| Class | Tasks | How they run |
| --- | --- | --- |
| Heavy | Android emulator and iOS simulator runs, end-to-end tests, device matrix, full builds (iOS builds need macOS) | Queued; need a booked resource; sent to CI or cloud where possible |
| Light | Research, design, proposals, code review, reports, logging | Run in parallel within Hermes's task caps |

**Booking rule for a heavy resource**

1. Before starting, the bot books the resource (shared lock across all projects).
2. If it is busy, the bot moves its card to blocked with "waiting for \<resource>" and stops; it does not poll.
3. When the lock is free, the card returns to ready; higher-priority projects go first.
4. On release: when a run ends, success or failure, the bot calls the booking script, which frees the lock and unblocks the next waiting card by priority.
5. Auto-release: a scheduled system job (no AI model) checks every few minutes whether the card holding the lock is still running; if it was reclaimed, failed or passed the time limit, the script frees the lock.

**Output rules for every bot**

- Fixed sections and a length limit per output type; full templates are set during the phase-by-phase discussion.
- Evidence for every claim: file paths, test results, screenshots or links.
- No filler: no restating the task, no unrequested extras.
- A handoff summary of a few lines at the end, for the next bot's context.

**Weekly usage report (Project Coordinator)**

| Field | Content |
| --- | --- |
| Budget | Tokens used this week and to date, against the project budget |
| By bot | Usage per bot, highest first |
| Flags | Cards that hit the two-revision limit; bots over their expected usage |
| Suggestion | Where a cheaper model or smaller cards could cut cost |
