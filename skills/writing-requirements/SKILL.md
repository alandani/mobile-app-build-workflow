---
name: writing-requirements
description: Writes requirements from a project charter or backlog: main journeys, features with user stories and acceptance criteria, a Must, Should or Later ranking, store-required features, non-functional needs and success measures; on client projects also a scope document PDF. Use when the scope of a first or later app version must be defined.
version: 0.1.0
license: MIT
compatibility: Requires pandoc for PDF export
metadata:
  author: alandani
  owner-role: Systems Analyst
  status: draft
  hermes:
    category: requirements
    tags: [requirements, user-stories, mvp-scope]
---

# Writing requirements

## When to use
- A charter or backlog is approved and the scope of the next version must be defined.
- Not for: effort estimates, design or architecture.

## Inputs
- project-charter.md and intake-brief.md
- review-themes.md and reference-board.html
- The backlog, for later versions

## Rules
- MUST write the main journeys before the features: 3 to 5 end-to-end journeys, one from the store listing to the first useful result.
- MUST give every feature a source (brief, charter, review theme or Product Owner). No source, no feature.
- MUST answer every top review theme with a feature, or mark it "not addressed" with a reason.
- Must = without it the app no longer delivers its value proposition, or a main journey breaks. MUST NOT rank a feature Must on preference alone.
- At most 5 Musts unless the Product Owner sets another cap. When more pass the test, MUST propose which move to Should.
- Store-required features go in their own list, each with the Must that triggers it and a link to the store rule. They do not count toward the cap. MUST check the current Apple and Google rules, not recall them.
- Notifications, widgets, share and deep links are features, not non-functional needs.
- Each user story is small enough to build and test on its own, with 2 to 6 acceptance criteria in Given / When / Then.
- MUST NOT estimate effort.

## Procedure
Copy this checklist and tick it off:
- [ ] 1. Copy the value proposition from charter section 2. Missing: add an open question
- [ ] 2. Write the main journeys
- [ ] 3. List features from the journeys, the review themes and the brief, each with its source
- [ ] 4. Write a user story and acceptance criteria per feature
- [ ] 5. Answer each non-functional need, or mark it not needed
- [ ] 6. Give each charter success criterion an analytics event, or mark it measured manually
- [ ] 7. Rank each feature Must, Should or Later with a one-line reason; apply the cap
- [ ] 8. List store-required features
- [ ] 9. List open questions, each naming who answers it
- [ ] 10. After approval, client project only: fill assets/scope-document.md from the approved rows, then run scripts/export_pdf.sh scope-document.md

## Output
- requirements.md, following assets/requirements.md
- Client projects, after approval: scope-document.md and scope-document.pdf

## Verification
Before finishing, check:
- [ ] Every feature has a source, a user story and acceptance criteria
- [ ] Every top review theme is answered or marked not addressed
- [ ] One journey runs from the store listing to the first useful result
- [ ] At most 5 Musts, each passing the Must test
- [ ] Every store-required feature names its trigger and links its rule
- [ ] Every non-functional need is answered or marked not needed
If a check fails, fix it and check again.

## Pitfalls
- Features listed before journeys drift into a wish list. Start from what the user does.
- An acceptance criterion that cannot fail ("works well") is not a criterion. Name the observable result.
