---
name: building-reference-boards
description: Builds an HTML reference board of competitor and reference apps from store screenshots, and describes their design direction, the pattern they share and the gap to own. Use when competitors are selected and design references are needed.
version: 0.1.0
license: MIT
compatibility: Requires Python 3 and internet access to public app store endpoints
metadata:
  author: alandani
  owner-role: UX Researcher
  status: draft
  hermes:
    category: research
    tags: [design-direction, references, screenshots]
---

# Building reference boards

## When to use
- Competitors are selected and design references are needed before design starts.
- Not for: writing design rules, colour tokens or screens.

## Inputs
- competitors.json (screenshot links)
- Up to 5 reference apps from any category, each picked for one screen or flow
- references/design-genres.md: the five genres, as a guide

## Rules
- MUST take screenshots from store data links. No manual capture.
- MUST NOT extract detailed design rules (hex colours, type sizes, spacing). That is later design work.
- The genres are a guide, not a fixed list. Propose one clear direction, chosen by what users do in the app.
- The board is internal and for learning. The design never copies any one app.

## Procedure
Copy this checklist and tick it off:
- [ ] 1. List the reference apps' store links in reference-apps.txt
- [ ] 2. Run scripts/build_board.py to render assets/board.html from competitors.json and reference-apps.txt: one card per app with screenshots, name, rating, one "take" line, one "avoid" line, store link
- [ ] 3. Describe each competitor's design direction in one line
- [ ] 4. Pattern: what all competitors do the same way, 3 to 5 bullets
- [ ] 5. Gap: one colour, character, material or moment none of them own, with the reason
- [ ] 6. Save design-direction.md from assets/design-direction.md

## Output
- reference-board.html
- design-direction.md: proposed direction with its reason, the pattern, the gap

## Verification
Before finishing, check:
- [ ] Every card has screenshots, a reason and a store link
- [ ] design-direction.md has exactly one direction and one gap, each with a reason
If a check fails, fix it and check again.

## Pitfalls
- Store screenshots are marketing, not the real app. Say so when a direction is judged from them alone.
