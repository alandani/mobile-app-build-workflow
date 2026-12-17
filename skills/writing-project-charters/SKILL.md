---
name: writing-project-charters
description: Writes a Project Charter from an intake brief and discovery research, with a recommendation; on client projects also a client questionnaire and a PDF. Use when discovery research is complete and a charter is needed for the go, revise or stop decision.
version: 0.1.0
license: MIT
compatibility: Requires pandoc for PDF export
metadata:
  author: alandani
  owner-role: Systems Analyst
  status: draft
  hermes:
    category: project-management
    tags: [project-charter, discovery, client]
---

# Writing project charters

## When to use
- Discovery research is complete and the Product Owner needs a charter to decide.
- Not for: detailed requirements or MVP scope.

## Inputs
- intake-brief.md and the brief-check notes
- competitors.md, review-themes.md, design-direction.md, reference-board.html

## Rules
- MUST NOT invent facts. Every statement traces to an input file.
- MUST put anything missing under Open questions, not into the text.
- At most 2 pages, plus the appendix. Plain language.
- Leave the decision fields in section 11 empty for the Product Owner.

## Procedure
Copy this checklist and tick it off:
- [ ] 1. Fill assets/project-charter.md, sections 1 to 11 and the appendix
- [ ] 2. Section 2: who has the problem, what blocks them, why it matters, a measurable success target (see references/problem-framing.md). No measurable target: add an open question
- [ ] 3. Section 9: 3 to 5 risks, each with likelihood, impact and mitigation
- [ ] 4. Section 11: own product, build, pivot or drop; client project, proceed or blocking gaps. Each with the finding behind it
- [ ] 5. Client project only: write client-questions.md from the blocking gaps, most important first, grouped by theme when there are more than 5
- [ ] 6. Client project only: run scripts/export_pdf.sh project-charter.md

## Output
- project-charter.md
- Client projects: project-charter.pdf and client-questions.md

## Verification
Before finishing, check:
- [ ] Every section is filled or points to an open question
- [ ] At most 2 pages, plus the appendix
- [ ] Section 11 has a recommendation, each reason naming its finding
- [ ] No statement without a source file
If a check fails, fix it and check again.

## Pitfalls
- A recommendation without evidence reads as opinion. Name the finding behind each reason.
