# Phase 1: Requirements and MVP scope

Phase 1 turns the approved Project Charter into an approved MVP scope in four Kanban cards, ending with the Product Owner’s decision at Gate 1: approve, revise or stop. All Phase 1 tasks are light (no resource booking), and no design or architecture work starts before Gate 1.

## Outputs

All files are saved in the project folder.

| File | Written by | Holds |
| --- | --- | --- |
| requirements.md | Systems Analyst | Value proposition, main journeys, features with user stories and acceptance criteria, ranking, store-required features, non-functional needs and success measures (template in the [reference](../reference.md)) |
| scope-document.pdf | Systems Analyst | Client projects only: the client-facing export of the approved scope |

## Steps

| # | Kanban card | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Requirements draft | Systems Analyst | Main journeys written first; every feature has a source, a user story and acceptance criteria; every top review theme is answered or marked not addressed; each non-functional need is answered or marked not needed |
| 2 | Scope ranking | Systems Analyst | Every feature ranked Must, Should or Later with a reason; at most 5 Musts; store-required features listed |
| 3 | Gate 1: MVP scope | Product Owner | Decision recorded in requirements.md: approve, revise or stop |
| 4 | Store accounts | Product Owner | Play Console and Apple developer accounts registered or confirmed |

Cards 1 to 3 run in order. Card 3 is a gate card assigned to the Product Owner, so no bot can pass it. Card 4 opens after Gate 1, runs alongside Phases 2 and 3, and blocks only Phase 5.

## 1. Requirements draft

- The Systems Analyst reads the intake brief, the Project Charter (value proposition, scope, review themes, design direction, open questions) and the reference board.
- Main journeys come first: 3 to 5 end-to-end journeys, one of them from the store listing through install and onboarding to the first useful result. Features are derived from the journeys and the top review themes. The Phase 2 prototype and the QA end-to-end tests are built from these journeys.
- Every feature names its source: brief, charter, a review theme or the Product Owner. A feature with no source is not added.
- Every top review theme is answered by a feature or marked “not addressed”, with a reason.
- Platform features (notifications, widgets, share, deep links) are feature rows, not non-functional needs.
- Each charter success criterion gets an analytics event, or is marked “measured manually”.
- Gaps become questions to the Product Owner. One round only; anything still unanswered stays open.

## 2. Scope ranking

- Must test: a feature is Must only if, without it, the app no longer delivers its value proposition or a main journey breaks. Preference alone never makes a feature Must.
- At most 5 Musts in version 1. If more pass the test, the Systems Analyst proposes which move to Should; later versions add more from the backlog.
- Store-required features (for example account deletion when the app has accounts) go in their own list, marked “Required for store approval”, each with the Must that triggers it and a link to the store rule. They are checked against the current Apple and Google rules at the time of writing and do not count toward the 5 Musts.
- No effort estimates: the Software Architect sizes the scope in Phase 3.

## 3. Gate 1: MVP scope

| Decision | What happens |
| --- | --- |
| Approve | The Must and store-required rows are version 1. Phase 2 and 3 cards unlock and card 4 opens. The Project Coordinator logs Should and Later rows to the backlog. On a client project, the Systems Analyst exports scope-document.pdf. |
| Revise | The Product Owner notes what to change; card 2 runs again, or card 1 if features are missing. At most two revision rounds. |
| Stop | The project closes; requirements.md is kept with the decision and its reason. |

The scope document holds what is in scope (Musts and store-required features, with acceptance criteria), what is out of scope or later, assumptions, non-functional needs and open questions. Sources and ranking reasons stay internal. The Product Owner gets it signed with the Statement of Work, outside the gate.

## 4. Store accounts

- The Product Owner registers or confirms the Play Console and Apple developer accounts right after Gate 1, since verification can take days.

## Skills

All Phase 1 skills are our own, written for this workflow. References are outside skills we borrowed ideas from, linked so the originals can be compared.

| Our skill | Bot | What it does | References | What we take from them |
| --- | --- | --- | --- | --- |
| [writing-requirements](../../skills/writing-requirements/) | Systems Analyst | Writes requirements.md: journeys, features, stories, acceptance criteria, ranking, store-required features, non-functional needs; the scope document PDF on client projects | [user-stories](https://github.com/phuryn/pm-skills/tree/main/pm-execution/skills/user-stories) (phuryn/pm-skills); [moscow-prioritization](https://github.com/pantheon-org/tekhne/tree/main/skills/project-mgmt/issue-tracker-toolkit/moscow-prioritization) (pantheon-org/tekhne); [write-spec](https://github.com/anthropics/knowledge-work-plugins/tree/main/product-management/skills/write-spec) (anthropics/knowledge-work-plugins); [founder-board](https://github.com/Jakeschincariol/founder-skill/tree/main/skills/founder-board) and [founder-offer](https://github.com/Jakeschincariol/founder-skill/tree/main/skills/founder-offer) (Jakeschincariol/founder-skill) | User-stories: INVEST and testable acceptance criteria. Moscow-prioritization: Must means the release fails without it; preference alone is never Must. Write-spec: out-of-scope items with a reason; open questions naming who answers. Founder-board: start from the experience and cut to the core (Product lens). Founder-offer: every top objection gets an answer, used for review themes |
| building-new-apps (workflow skill, phase-1 file) | All Phase 1 bots | Cards, order, cap and done-when for Phase 1 | None | — |

The referenced repos are MIT-licensed, except write-spec (Apache-2.0).
