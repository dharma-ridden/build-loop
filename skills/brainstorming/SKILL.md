---
name: brainstorming
description: "You MUST use this before any creative work - creating features, building components, adding functionality, or modifying behavior. The research stage for a Linear issue in Backlog: grills the founder, researches prior art and docs, recommends spikes, designs, and drafts acceptance criteria until the issue is ready for Todo."
---

# Research Stage

Take a Linear issue in Backlog to Todo: grill the founder, research, run approved spikes, design, and write acceptance criteria from the findings.

<HARD-GATE>
Do NOT invoke any implementation skill, write any production code, scaffold any project, or take any implementation action until the founder has approved the acceptance criteria and the issue is in Todo. Spikes are the only code allowed, and only once approved. This applies to EVERY issue regardless of perceived simplicity.
</HARD-GATE>

## Anti-Pattern: "This Is Too Simple To Need Research"

Every issue goes through this process. A config change, a one-line fix, a fork of existing code — all of them. "Simple" issues are where unexamined assumptions cause the most wasted work. The findings can be short (a few lines for truly simple issues), but you MUST record them and get the acceptance criteria approved.

## Checklist

You MUST create a task for each of these items and complete them in order:

1. **Read the issue** — its Problem Statement, project and relations. If there is no issue, create one in Backlog first (linear-superpowers:linear-cowork)
2. **Grill** — invoke linear-superpowers:grilling until the founder confirms a shared understanding
3. **Research** — prior art, primary documentation, secondary documentation
4. **Recommend spikes** — for founder approval or discussion; run only the approved ones
5. **Offer visual companion** (if the design will involve visual questions) — its own message. See the Visual Companion section below.
6. **Propose 2-3 approaches, then present the design** — get approval after each section
7. **Post findings** — a `## Research` comment on the issue
8. **Draft acceptance criteria** — the founder approves, then write them into the issue and move it to Todo

## Process Flow

```dot
digraph research {
    "Read the issue" [shape=box];
    "Grill (linear-superpowers:grilling)" [shape=box];
    "Research prior art and docs" [shape=box];
    "Recommend spikes" [shape=box];
    "Founder approves spikes?" [shape=diamond];
    "Run approved spikes" [shape=box];
    "Propose approaches, present design" [shape=box];
    "Founder approves design?" [shape=diamond];
    "Post findings on the issue" [shape=box];
    "Draft acceptance criteria" [shape=box];
    "Founder approves criteria?" [shape=diamond];
    "Write criteria into issue, move to Todo" [shape=doublecircle];

    "Read the issue" -> "Grill (linear-superpowers:grilling)";
    "Grill (linear-superpowers:grilling)" -> "Research prior art and docs";
    "Research prior art and docs" -> "Recommend spikes";
    "Recommend spikes" -> "Founder approves spikes?";
    "Founder approves spikes?" -> "Run approved spikes" [label="some or all"];
    "Founder approves spikes?" -> "Propose approaches, present design" [label="none needed"];
    "Run approved spikes" -> "Propose approaches, present design";
    "Propose approaches, present design" -> "Founder approves design?";
    "Founder approves design?" -> "Propose approaches, present design" [label="no, revise"];
    "Founder approves design?" -> "Post findings on the issue" [label="yes"];
    "Post findings on the issue" -> "Draft acceptance criteria";
    "Draft acceptance criteria" -> "Founder approves criteria?";
    "Founder approves criteria?" -> "Draft acceptance criteria" [label="no, revise"];
    "Founder approves criteria?" -> "Write criteria into issue, move to Todo" [label="yes"];
}
```

**The terminal state is the issue in Todo.** Do NOT invoke writing-plans or any implementation skill from here. Planning and building happen later, from the issue.

## The Process

**Reading the issue:**

- Read the issue from Linear: Problem Statement, project, parent, blocking relations, and any earlier comments
- Check the project's prior-art document, if it has one
- Before going further, assess scope: if the issue covers several independent results, propose splitting it into sibling issues or sub-issues (linear-superpowers:linear-cowork) and research the first one

**Grilling:**

- Invoke **linear-superpowers:grilling**. It asks in rounds, gives a recommended answer for each question, and looks facts up itself
- Do not move on until the founder confirms a shared understanding

**Researching:**

- **Prior art:** existing tools, libraries and repos that solve this or part of it. Prefer forking or adapting over building
- **Primary documentation:** the specs, official docs and source code of what we depend on
- **Secondary documentation:** articles, issues, discussions and examples
- Dispatch subagents with fresh context for broad searches; read the sources yourself before relying on them
- For each source, note what we take and what we reject, with the reason
- Prior art that spans the whole project goes in one Linear document attached to the project, not on each issue

**Recommending spikes:**

- A spike is throwaway code that answers one question research could not
- Recommend each spike with the question it answers and what it would change in the design
- The founder approves, changes or rejects each one. Run only the approved ones
- Record each spike's result on the issue. Spikes are never merged: the build rewrites what they prove

**Exploring approaches:**

- Propose 2-3 different approaches with trade-offs, grounded in the findings
- Lead with your recommended option and explain why

**Presenting the design:**

- Present the design once the approach is chosen
- Scale each section to its complexity: a few sentences if straightforward, up to 200-300 words if nuanced
- Ask after each section whether it looks right so far
- Cover: architecture, components, data flow, error handling, testing

**Design for isolation and clarity:**

- Break the system into smaller units that each have one clear purpose, communicate through well-defined interfaces, and can be understood and tested independently
- For each unit, you should be able to answer: what does it do, how do you use it, and what does it depend on?
- Can someone understand what a unit does without reading its internals? Can you change the internals without breaking consumers? If not, the boundaries need work.
- Smaller, well-bounded units are also easier for you to work with - you reason better about code you can hold in context at once, and your edits are more reliable when files are focused. When a file grows large, that's often a signal that it's doing too much.

**Working in existing codebases:**

- Explore the current structure before proposing changes. Follow existing patterns.
- Where existing code has problems that affect the work (e.g., a file that's grown too large, unclear boundaries, tangled responsibilities), include targeted improvements as part of the design - the way a good developer improves code they're working in.
- Don't propose unrelated refactoring. Stay focused on what serves the current goal.

**Capturing out-of-scope work:**

- During brainstorming, you will often discover work that is related but out of scope for the current design — pre-existing bugs, tech debt, improvements to adjacent systems, ideas for future features.
- Do NOT ignore or defer these silently. Create Linear backlog issues for each item using a Haiku subagent via the Linear MCP.
- Give each a plain title and a Problem Statement, in **Backlog**, in the matching `<Name> maintenance` project. Set no labels or priority (see linear-superpowers:linear-cowork).
- Briefly mention to the user what you captured: *"I noticed X is also affected — I've added a backlog issue for it so it doesn't get lost."*
- This ensures nothing discovered during brainstorming is lost, even if it's not part of the current work.

## After the Design

**Findings:**

Post a comment on the issue, headed `## Research`, with:
- **Read:** the sources, with links and versions
- **Take:** what we use from each, and why
- **Reject:** what we leave, and why
- **Spikes:** each approved spike's question and result
- **Spec:** the approved design

Use elements-of-style:writing-clearly-and-concisely skill if available. Never write findings or the spec to a file in the repo.

**Review Loop:**
After posting the findings:

1. Dispatch the spec-document-reviewer subagent (see spec-document-reviewer-prompt.md)
2. If Issues Found: fix, re-dispatch, repeat until Approved
3. If loop exceeds 5 iterations, surface to the founder for guidance

**Acceptance criteria:**

- Draft them from the findings: specific and testable, each traceable to something read, decided or proven by a spike
- Show the draft to the founder. Revise until approved
- Write the approved criteria into the issue description, under `## Acceptance Criteria`
- Move the issue to **Todo**. It is now ready to build

## Key Principles

- **Grill first** - Settle the founder's decisions before researching
- **Find facts yourself** - Never ask the founder what you can look up
- **Fork before build** - Prior art first; build only what nothing covers
- **Spikes need approval** - Recommend them; run only what the founder approves
- **YAGNI ruthlessly** - Remove unnecessary features from all designs
- **Criteria come from findings** - Never write acceptance criteria before the research that earns them

## Visual Companion

A browser-based companion for showing mockups, diagrams, and visual options during research. Available as a tool — not a mode. Accepting the companion means it's available for questions that benefit from visual treatment; it does NOT mean every question goes through the browser.

**Offering the companion:** When you anticipate that upcoming questions will involve visual content (mockups, layouts, diagrams), offer it once for consent:
> "Some of what we're working on might be easier to explain if I can show it to you in a web browser. I can put together mockups, diagrams, comparisons, and other visuals as we go. This feature is still new and can be token-intensive. Want to try it? (Requires opening a local URL)"

**This offer MUST be its own message.** Do not combine it with clarifying questions, context summaries, or any other content. The message should contain ONLY the offer above and nothing else. Wait for the user's response before continuing. If they decline, proceed with text only.

**Per-question decision:** Even after the user accepts, decide FOR EACH QUESTION whether to use the browser or the terminal. The test: **would the user understand this better by seeing it than reading it?**

- **Use the browser** for content that IS visual — mockups, wireframes, layout comparisons, architecture diagrams, side-by-side visual designs
- **Use the terminal** for content that is text — requirements questions, conceptual choices, tradeoff lists, A/B/C/D text options, scope decisions

A question about a UI topic is not automatically a visual question. "What does personality mean in this context?" is a conceptual question — use the terminal. "Which wizard layout works better?" is a visual question — use the browser.

If they agree to the companion, read the detailed guide before proceeding:
`skills/brainstorming/visual-companion.md`
