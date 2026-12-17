# Mobile App Build Workflow

A team of AI bots that takes a new mobile app (Android and iOS) from an idea to a store launch, with a human Product Owner approving every gate. It runs on [Hermes Agent](https://hermesagent.com): each bot has one job, named after a real job title, and each project gets its own team and Kanban board.

No code is written until the MVP scope, the design and the architecture are all approved.

![Phases and gates](docs/images/phases-and-gates.png)

## Status

The workflow is designed phase by phase. A phase appears here once it is agreed.

| Phase | What it produces | Status |
| --- | --- | --- |
| [0. Discovery](docs/phases/0-discovery.md) | Intake brief, reference board, Project Charter | Agreed |
| [1. Requirements and MVP scope](docs/phases/1-requirements-mvp-scope.md) | requirements.md, approved at Gate 1 | Agreed |
| 2. Design | Figma design, approved at Gate 2 | Not started |
| 3. Architecture, stack and setup | Architecture proposal, approved at Gate 3 | Not started |
| 4. Build | Reviewed, tested PRs | Not started |
| 5. Store launch | App live in both stores, Gate 4 go/no-go | Not started |

Skills are drafts: their SKILL.md and README.md are written; scripts and evals are added when each phase first runs in Hermes. See [CHANGELOG.md](CHANGELOG.md).

## What it shows

- **Human-in-the-loop agents.** Bots propose; only the Product Owner passes a gate. Gate cards are assigned to a person, so no bot can approve its own work.
- **Safe automation.** Bots never touch production: they write code and trigger pipelines, credentials live only in the pipeline's secret store, and irreversible steps need one tap of approval. See [Security and automation](docs/overview.md#security-and-automation).
- **Cost control.** Strong models only for judgment roles, small cards with acceptance criteria, scripts for mechanical work, a shared lock for heavy resources, and a weekly token report per bot. See [Resources and cost](docs/overview.md#resources-and-cost).
- **Reusable skills.** Every skill follows the open [Agent Skills specification](https://agentskills.io/specification), names roles instead of people, and links the outside skills it learned from.

## Repository layout

```
docs/
  overview.md          principles, team, phases and gates, change management, security, cost
  phases/              one file per agreed phase: Kanban cards, outputs, decisions
  reference.md         intake brief, Project Charter, design genres, templates, checklists
skills/
  README.md            skill template and house rules
  <skill-name>/        SKILL.md (what the bot reads) and README.md (purpose, references, change log)
```

Bot definitions (SOUL.md per role) and Hermes team and board templates are added as the phases that need them are agreed.

## Start here

1. [Overview](docs/overview.md): how the team, gates and safeguards fit together.
2. [Phase 0: Discovery](docs/phases/0-discovery.md): a phase in full detail.
3. [running-intake-interviews](skills/running-intake-interviews/SKILL.md): a skill in full.

## License

[MIT](LICENSE). Outside skills and sources are credited in each skill's README.

## Author

Built by Rizki ([@alandani](https://github.com/alandani)).
