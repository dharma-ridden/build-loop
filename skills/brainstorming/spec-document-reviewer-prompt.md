# Spec Document Reviewer Prompt Template

Use this template when dispatching a spec document reviewer subagent.

**Purpose:** Verify the research findings and spec are complete, consistent, and ready to draft acceptance criteria from.

**Dispatch after:** The `## Research` comment is posted on the Linear issue

```
Task tool (general-purpose):
  description: "Review spec document"
  prompt: |
    You are a research reviewer. Verify these findings and this spec are complete and ready to draft acceptance criteria from.

    **Findings to review:** [RESEARCH_TEXT, the `## Research` comment from the issue]
    **Problem Statement:** [PROBLEM_STATEMENT, from the issue description]

    ## What to Check

    | Category | What to Look For |
    |----------|------------------|
    | Completeness | TODOs, placeholders, "TBD", incomplete sections |
    | Findings | Each source says what was read, what we take and what we reject, with reasons |
    | Prior art | Forks or adaptations considered before building |
    | Spikes | Each has its question and result; none is presented as code to merge |
    | Fit | The spec solves the Problem Statement, no more |
    | Coverage | Missing error handling, edge cases, integration points |
    | Consistency | Internal contradictions, conflicting requirements |
    | Clarity | Ambiguous requirements |
    | YAGNI | Unrequested features, over-engineering |
    | Scope | Focused enough for one issue and one PR — not covering multiple independent results |
    | Architecture | Units with clear boundaries, well-defined interfaces, independently understandable and testable |

    ## CRITICAL

    Look especially hard for:
    - Any TODO markers or placeholder text
    - Sections saying "to be defined later" or "will spec when X is done"
    - Sections noticeably less detailed than others
    - Units that lack clear boundaries or interfaces — can you understand what each unit does without reading its internals?

    ## Output Format

    ## Research Review

    **Status:** ✅ Approved | ❌ Issues Found

    **Issues (if any):**
    - [Section X]: [specific issue] - [why it matters]

    **Recommendations (advisory):**
    - [suggestions that don't block approval]
```

**Reviewer returns:** Status, Issues (if any), Recommendations
