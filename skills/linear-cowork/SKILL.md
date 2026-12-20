---
name: linear-cowork
description: "Use when converting an implementation plan into Linear issues and a project, or when any skill needs to create/update Linear issues. The shared conventions and issue-creation workflow for all Linear skills."
---

# Linear Cowork

Convert implementation plans into Linear projects and issues. This skill owns the issue-creation workflow and the shared conventions that all Linear skills follow.

**Related skills:**
- **linear-superpowers:linear-cycle** — Loop through issues and execute them

## MCP Setup

Before using this skill, ensure the Linear MCP server is installed and authenticated. See `skills/linear-cowork/setup-guide.md` for detailed instructions.

## When to Use

```dot
digraph when_to_use {
    "What do you need?" [shape=diamond];
    "Create issues from a plan" [shape=box style=filled fillcolor=lightgreen];
    "Work through issues" [shape=box];

    "What do you need?" -> "Create issues from a plan" [label="have a plan"];
    "What do you need?" -> "Work through issues" [label="linear-superpowers:linear-cycle"];
}
```

## Creating Issues from Plans

**Announce at start:** "I'm using the linear-cowork skill to create Linear issues from this plan."

### The Process

```dot
digraph process {
    rankdir=TB;

    "Read plan, extract all tasks" [shape=box];
    "Haiku: Check Linear for existing project/issues" [shape=box];
    "Create or select Linear project" [shape=box];
    "Preview project + all issues to user" [shape=box];
    "User approves?" [shape=diamond];
    "Revise based on feedback" [shape=box];

    subgraph cluster_per_task {
        label="Per Task";
        "Main: Draft issue (title, description, criteria)" [shape=box];
        "Haiku: Create issue in Linear" [shape=box];
        "Mark task complete in TodoWrite" [shape=box];
    }

    "More tasks?" [shape=diamond];
    "Summary: List all created issues with IDs" [shape=box style=filled fillcolor=lightgreen];

    "Read plan, extract all tasks" -> "Haiku: Check Linear for existing project/issues";
    "Haiku: Check Linear for existing project/issues" -> "Create or select Linear project";
    "Create or select Linear project" -> "Preview project + all issues to user";
    "Preview project + all issues to user" -> "User approves?" ;
    "User approves?" -> "Revise based on feedback" [label="no"];
    "Revise based on feedback" -> "Preview project + all issues to user";
    "User approves?" -> "Main: Draft issue (title, description, criteria)" [label="yes"];
    "Main: Draft issue (title, description, criteria)" -> "Haiku: Create issue in Linear";
    "Haiku: Create issue in Linear" -> "Mark task complete in TodoWrite";
    "Mark task complete in TodoWrite" -> "More tasks?";
    "More tasks?" -> "Main: Draft issue (title, description, criteria)" [label="yes"];
    "More tasks?" -> "Summary: List all created issues with IDs" [label="no"];
}
```

## Step-by-Step

### Step 1: Load Plan and Extract Tasks

1. Read the plan file
2. Extract every task with its full text, steps, files, and acceptance criteria
3. Create a TodoWrite with all tasks
4. Note the plan's Goal, Architecture, and Tech Stack for project context

### Step 2: Check Linear Context (Haiku Subagent)

Dispatch a Haiku subagent to:
- List existing projects on the team — check if one already covers this work
- List recent issues — check for duplicates
- Get team context (team ID, members)

### Step 3: Create or Select Linear Project

Every issue belongs to a project. If a matching project exists, use it. Otherwise create one:
- **Name:** succinct and descriptive
- **Description:** at most two sentences: the problem, then the solution
- **Status:** Planned
- No target date

A new project also gets a companion `<Name> maintenance` project for issues outside its result.

Use a Haiku subagent for the API calls.

### Step 4: Preview All Issues

Before creating anything, draft and present ALL issues to the user in a single preview:

```markdown
## Linear Project: [Project Name]

### Issue 1: Add user authentication
**Status:** Backlog | **Parent:** none
**Description:**
## Problem Statement
[From plan task context]

---

### Issue 2: Add session management
...
```

**Wait for user approval before creating any issues.** The user may want to:
- Adjust titles or problem statements
- Remove, combine or nest tasks
- Add additional context

### Step 5: Create Issues (Per Task)

For each approved task, sequentially:

1. **Main model** drafts the issue content:
   - A plain title: no type prefix
   - A Problem Statement from the plan's task context and Goal
   - No Acceptance Criteria yet: they are written from research, before the issue leaves Backlog

2. **Haiku subagent** creates the issue in Linear:
   - Set title, description, project and status (Backlog); set a parent if the task is a sub-issue
   - Set no labels and no priority
   - Return the issue ID

3. Mark the task complete in TodoWrite

### Step 6: Summary

After all issues are created, present a summary:

```markdown
## Created in Linear Project: [Name]

| # | Issue ID | Title | Parent |
|---|----------|-------|--------|
| 1 | CANTRIP-42 | Add user auth | |
| 2 | CANTRIP-43 | Add sessions | CANTRIP-42 |

Project URL: [link]
```

## Issue Conventions

### Title

A plain, descriptive title. No `[Type]` prefix.

### Description Template

An issue needs a Problem Statement to be created:

```markdown
## Problem Statement
[What is wrong or missing, and for whom. Context from the plan.]

## Acceptance Criteria
```

Acceptance Criteria are left empty at creation. They are written from the research findings recorded on the issue, and the issue cannot leave Backlog without them:

```markdown
## Acceptance Criteria
- [ ] [Specific, testable]
```

### Mapping Plan Tasks to Issues

Each plan task becomes one Linear issue. The mapping:

| Plan Element | Issue Field |
|-------------|-------------|
| Task name | Title |
| Task context + plan Goal | Problem Statement |
| Task nested under another task | Sub-issue of that task's issue |

### Labels and Priority

Set neither. Order comes from blocking relations, then manual order.

### Sub-issues

Allowed. Use them when one issue's result is made of several issues, each shipping in its own PR.

### Status

All new issues start in the project's **Backlog**. An issue moves to Todo only after research and approved Acceptance Criteria.

### Out-of-scope Work

Work found outside the current issue's result becomes a Backlog issue, with a Problem Statement, in the matching `<Name> maintenance` project.

### Specs and Plans

Specs and plans live on the issue as comments, never as files in the repo.

### Branches and PRs

One issue = one branch = one PR. The branch is the issue's Linear branch name (`gitBranchName`), exactly. The PR title is `[CANTRIP-n] Issue title`.

## Subagent Strategy

| Task | Model | Why |
|------|-------|-----|
| Read from Linear (projects, issues, team) | Haiku subagent | Cheap, fast, repetitive |
| Write to Linear (create project/issues) | Haiku subagent | Simple API calls |
| Explore codebase for issue context | Explore subagent | Efficient file search |
| Draft issue content (title, description, criteria) | Main model | Requires quality writing |

**Key rules:**
- Always preview ALL issue content before submission
- Simple reads and writes go through Haiku to save context tokens
- Content that users will see must be drafted by the main model for quality
- One issue created at a time (sequential, not parallel) to maintain ordering

## Red Flags

**Never:**
- Create issues without user preview and approval
- Skip the Problem Statement
- Create issues outside Backlog, or with labels or priority
- Create duplicate issues without checking existing ones first
- Create an issue without a project
- Guess at team or project IDs — always read from Linear first
- Create all issues in parallel (ordering matters for dependencies)

## Quick Reference

| Action | Rule |
|--------|------|
| Trigger | Have a plan, want issues not code |
| Issue title | Plain, no prefix |
| Issue description | Problem Statement; Acceptance Criteria after research |
| Labels, priority | None |
| New issue status | Backlog |
| Project | Always; reuse if one matches |
| Sub-issues | Allowed |
| Preview | Required before creating any issues |
| Read/write Linear | Haiku subagent |
| Draft issue content | Main model |
