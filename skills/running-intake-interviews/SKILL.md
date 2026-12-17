---
name: running-intake-interviews
description: Interviews the Product Owner one question at a time in chat to fill a project intake brief, then saves it as intake-brief.md. Use when a new project needs its intake brief.
version: 0.1.0
license: MIT
metadata:
  author: alandani
  owner-role: Project Coordinator
  status: draft
  hermes:
    category: project-management
    tags: [intake, interview, project-init]
---

# Running intake interviews

## When to use
- A new project needs its intake brief.
- Not for: requirements or scope work after the brief exists.

## Inputs
- references/intake-fields.md: fields, required fields, fixed options
- Project folder path from the card

## Rules
- MUST ask one question per message and wait for the answer.
- MUST record a skipped field as "Not answered". Never guess or fill in.
- Ask fields in list order. Skip client-only fields for own products.
- Offer the options for fixed-choice fields.
- One follow-up at most for a vague answer, then move on.
- Collect answers only. Give no opinion on the idea.

## Procedure
Copy this checklist and tick it off:
- [ ] 1. Say in one line what the interview is for and how many questions it has
- [ ] 2. Ask each field
- [ ] 3. Show all answers as one summary table
- [ ] 4. Apply corrections until the Product Owner replies "ok"
- [ ] 5. Save intake-brief.md from assets/intake-brief.md

## Output
intake-brief.md, following assets/intake-brief.md.

## Verification
Before finishing, check:
- [ ] Every field is present
- [ ] No required field is "Not answered". If one is, flag it on the card; research does not start

## Pitfalls
- Two questions in one message usually get one answer. Keep to one.
