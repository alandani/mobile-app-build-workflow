# Skills

Every skill in this workflow follows one template, based on the open Agent Skills specification, Anthropic's skill authoring guide and the Hermes skills docs. Each folder holds one skill's SKILL.md and README.md. Skills are drafts until their phase runs in Hermes; scripts and evals are added then.

## Template

**Folder**

```
skill-name/
├── SKILL.md        # what the bot reads
├── README.md       # for people: purpose, references, change log (not loaded by the bot)
├── references/     # loaded only when SKILL.md points to them
├── assets/         # output templates
├── scripts/        # mechanical work
└── evals/          # at least 3 test scenarios
```

**SKILL.md**

```markdown
---
name: verb-ing-object
description: Third person. What the skill does, then "Use when ...". At most 1,024 characters.
version: 0.1.0
license: MIT
compatibility: Only if the skill needs specific tools or network access
metadata:
  author: alandani
  owner-role: Bot role that uses it
  status: draft
  hermes:
    category: research
    tags: [tag-one, tag-two]
---

# Title

## When to use
- The situation that triggers it.
- Not for: the nearest case it does not cover.

## Inputs
- Files or data the skill needs.

## Rules
- MUST / MUST NOT for hard rules; plain wording for guidance.

## Procedure
Copy this checklist and tick it off:
- [ ] 1. Step
- [ ] 2. Step

## Output
Files produced, following a template in assets/.

## Verification
- Check, fix, check again. Finish only when it passes.

## Pitfalls
- General lessons with a short reason. No incident stories, dates or ticket numbers.
```

**README.md:** purpose (one paragraph), owner role, references (each with a link and what was taken from it), change log.

**House rules**

- Names use the -ing form (running-intake-interviews), lowercase with hyphens, matching the folder name.
- Roles only, never personal names (Product Owner, UX Researcher), so the skills can be handed to anyone.
- Task skills never name a workflow or phase, so any bot doing that job can load them.
- SKILL.md body about 150 lines at most; longer material goes to references/, linked directly from SKILL.md.
- Only what the model does not already know. One term per concept. No dated information.
- Scripts only for fetching data, producing files, or anything that must be identical every time; they handle their own errors and every fixed number has a stated reason. Output checks are a checklist in Verification, unless a check is too long or error-prone to do by reading.
- At least three test scenarios in evals/, written before the instructions, run on every model the bots use.
- References to outside skills go in README.md, not SKILL.md, so they cost the bot no tokens.

Sources: [Agent Skills specification](https://agentskills.io/specification), [Skill authoring best practices (Anthropic)](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices), [Hermes skills docs](https://hermesagent.com/docs/user-guide/features/skills).

## Skills

| Skill | Owner role | First used |
| --- | --- | --- |
| [running-intake-interviews](running-intake-interviews/) | Project Coordinator | Phase 0, card 2 |
| [scouting-competitors](scouting-competitors/) | UX Researcher | Phase 0, card 4 |
| [mining-store-reviews](mining-store-reviews/) | UX Researcher | Phase 0, card 4 |
| [building-reference-boards](building-reference-boards/) | UX Researcher | Phase 0, card 4 |
| [writing-project-charters](writing-project-charters/) | Systems Analyst | Phase 0, card 5 |
| [writing-requirements](writing-requirements/) | Systems Analyst | Phase 1, card 1 |

The workflow skill (building-new-apps) is not drafted here: its steps are the [phase docs](../docs/phases/).
