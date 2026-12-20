---
name: design-mock
description: Take a TrueStrike page or screen from idea to a build-ready mock in Paper. Use for any mock, page design, layout, or UI design request.
---

# Design mock

Turns a page request into a build-ready Paper frame in six steps with three founder gates. Run the steps in order. Do not skip a gate.

Before step 1, read `DESIGN.md` at the repo root. It is the only source of design truth. Confirm the Paper MCP is connected and can see the open file; if not, stop and say so.

## Steps

1. **Shape.** Run `/impeccable shape <page>`. Present the plan: purpose, sections in order, content hierarchy, the one primary action. **Gate 1: the founder approves the plan.**
2. **Block out.** In Paper, lay out the approved sections as plain rectangles with labels, at 1280 wide. No type, no color, no art. Tell the founder to drag and resize them. **Gate 2: the founder says the layout is locked.** From here, regions keep their position and size unless the founder names one to change.
3. **Fill.** Fill each locked region with DESIGN.md components and real copy. Leave Slots empty: Bone, with their 1.5px rule. Export the frame to HTML, run `impeccable detect` on it, and fix every finding before moving on.
4. **Critique.** Run `/impeccable critique <page>`. Fix the top three findings without moving any region. Repeat at most three rounds.
5. **Audit.** Run `/impeccable audit <page>` at 1440, 768 and 390 wide. Fix what it reports.
6. **Polish.** Run `/impeccable polish <page>`. Export a screenshot and show it. **Gate 3: the founder approves. The frame is build-ready.**

## Working rules

- One change per founder request, applied exactly as stated. If a request could mean two things, ask before acting.
- Save a Paper version before each change.
- Check every result against DESIGN.md before showing it. Show only results that pass.
- Art goes in last, after Gate 3, and only approved art files, unaltered.
- When the founder corrects something DESIGN.md does not cover, propose the constraint to add to DESIGN.md.
