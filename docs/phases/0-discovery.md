# Phase 0: Discovery

Phase 0 turns a new app idea into an approved Project Charter in six Kanban cards, ending with the Product Owner's decision: go, revise or stop. All Phase 0 tasks are light (no resource booking), and no scope, design or code work starts before the decision.

## Outputs

All files are saved in the project folder.

| File | Written by | Holds |
| --- | --- | --- |
| intake-brief.md | Project Coordinator | The Product Owner's interview answers; skipped fields marked "Not answered" |
| reference-board.html | UX Researcher | Up to 5 competitors and 5 reference apps, with store screenshots and a reason for each |
| project-charter.md | Systems Analyst | The Project Charter (template in the [reference](../reference.md)); also exported to PDF on client projects |

## Steps

| # | Kanban card | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Project init | Project Coordinator | Team created from the master template with the New build skill; board and project folder ready; the Product Owner has set priority and token budget |
| 2 | Intake interview | Project Coordinator, Product Owner | The Product Owner confirms the summary; intake-brief.md saved |
| 3 | Brief check | Systems Analyst | Required fields filled; other gaps and contradictions listed as open questions |
| 4 | Market research | UX Researcher | Competitor table, review themes and reference board done, each pick with a reason and a source link; design direction, common pattern and gap named |
| 5 | Project Charter | Systems Analyst | Charter complete (2 pages plus appendix) with a recommendation |
| 6 | Discovery review | Product Owner | Decision recorded in the charter: go, revise or stop |

Cards run in order. Card 6 is a checkpoint, not a numbered gate; like gate cards, it is assigned to the Product Owner, so no bot can pass it.

## 1. Project init

- The Product Owner starts the project in Hermes Desktop. The Project Coordinator creates the team, the board with the Phase 0 cards, and the project folder.
- The Product Owner sets the project priority (used by resource booking) and the token budget (used by the weekly usage report) on the init card.

## 2. Intake interview

- The Project Coordinator asks the intake brief questions ([reference](../reference.md)) one at a time in Hermes Desktop chat, in table order.
- Fixed-choice fields come with options. Client-only fields are skipped for own products.
- At most one follow-up per vague answer. A skipped field is saved as "Not answered", never guessed.
- The interview ends with a summary; the Product Owner replies "ok" or corrects it, then the brief is saved.
- The question list is fixed, so this runs on a cheap model.

## 3. Brief check

- Required fields: project type, problem and goal, target users and markets, platforms. If one is blank, the card goes back to the Product Owner before research starts.
- Every other gap or contradiction becomes an open question in the charter. One round of questions only; anything still unanswered stays open.

## 4. Market research

- Up to 5 competitors and up to 5 reference apps. Reference apps can be from any category and are picked for a specific screen or flow. Competitors the Product Owner named in the brief come first.
- Store reviews are pulled by script, not read from store pages: google-play-scraper for Google Play, app-store-scraper or the iTunes RSS reviews feed for the App Store. If the free scripts fail, an Apify reviews scraper (pay per use) is the fallback.
- The sample is up to 100 recent 1 to 2 star reviews per competitor per store. The bot reads the sample once and groups it into themes, each with a count and one example review as evidence.
- The reference board is an HTML page built from store screenshots, not a Figma file. The Figma free plan allows 20 MCP calls a month, which are kept for Phase 2.
- Direction and gap: the bot describes each competitor's design direction from its store screenshots, using the genres in the [reference](../reference.md) as a guide, names what they all do the same way, and names one colour, character, material or moment none of them own. Detailed design rules (colours, type, spacing, motion) are left for Phase 2.
- The UX Researcher reads untrusted web content, so it cannot write to the repo or trigger pipelines.

## 5. Project Charter

- The Systems Analyst writes the charter from the intake brief, the brief check and the research, using the template in the [reference](../reference.md). Its Design direction section proposes one clear design direction, chosen by what users do in the app, and the gap to own.
- Own product: a build, pivot or drop recommendation with reasons.
- Client project: a gap list, each gap marked blocking or not, for the Product Owner to raise with the client. The charter is also exported to PDF so the Product Owner can share it.

## 6. Discovery review

| Decision | What happens |
| --- | --- |
| Go | Phase 1 cards unlock with the confirmed design direction. On a client project, only once every blocking gap is answered; the Product Owner adds the answers and the Systems Analyst updates the charter. |
| Revise | The Product Owner notes what to redo; cards 4 and 5 run again. At most two revision rounds. |
| Stop | The project closes; the charter is kept with the decision and its reason. |

## Skills

All Phase 0 skills are our own, written for this workflow. References are outside skills we borrowed ideas from, linked so the originals can be compared.

| Our skill | Bot | What it does | References | What we take from them |
| --- | --- | --- | --- | --- |
| [running-intake-interviews](../../skills/running-intake-interviews/) | Project Coordinator | Asks the intake brief questions one by one in Hermes Desktop, then saves intake-brief.md | [interview-me](https://github.com/addyosmani/agent-skills/tree/main/skills/interview-me) (addyosmani/agent-skills) | One question at a time, waiting for each answer. Not its guessing or confidence loop |
| [scouting-competitors](../../skills/scouting-competitors/) | UX Researcher | Finds up to 5 competitors on both stores, starting from the ones named in the brief | [copycat-scout](https://github.com/canhta/copycat-skills/tree/main/skills/copycat-scout) (canhta/copycat-skills) | Searching both stores through Apple's and Google's public endpoints; ranking candidates |
| [mining-store-reviews](../../skills/mining-store-reviews/) | UX Researcher | Pulls up to 100 recent 1 to 2 star reviews per competitor per store (Apify as fallback) and groups them into themes with counts | [copycat-reviews](https://github.com/canhta/copycat-skills/tree/main/skills/copycat-reviews) (canhta/copycat-skills); [competitive-brief](https://github.com/anthropics/knowledge-work-plugins/tree/main/product-management/skills/competitive-brief) (anthropics/knowledge-work-plugins) | Copycat: a script collects reviews and the bot reads only compact evidence, never raw review text. Competitive-brief: the layout for market findings |
| [building-reference-boards](../../skills/building-reference-boards/) | UX Researcher | Builds reference-board.html from store screenshots; describes each competitor's design direction, the pattern they share, and the gap to own | The Premium App Playbook (Builder Cult) | The design genres as a guide, and finding what everyone does the same before naming what nobody owns |
| [writing-project-charters](../../skills/writing-project-charters/) | Systems Analyst | Writes project-charter.md from the template; PDF export on client projects; questionnaire for blocking gaps | [project-intake-and-charter](https://github.com/piperubio/ai-agents/tree/main/skills/project-intake-and-charter) (piperubio/ai-agents); [to-questionnaire](https://github.com/mattpocock/skills/tree/main/skills/productivity/to-questionnaire) (mattpocock/skills); [ba-problem-framing](https://github.com/Guilsc/business-analysis-agents/tree/main/skills/ba-problem-framing) (Guilsc/business-analysis-agents); [risk-register-builder](https://github.com/45ck/project-management-skills/tree/main/skills/risk-register-builder) (45ck/project-management-skills) | Never inventing facts and marking gaps instead; most important question first for the client gap list; problem framing for section 2; risk plus mitigation for section 9 |
| building-new-apps (workflow skill, phase-0 file) | All Phase 0 bots | Cards, order, caps and done-when for Phase 0 | None | — |

The referenced repos are MIT-licensed, except competitive-brief (Apache-2.0).
