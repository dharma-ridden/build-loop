---
name: linear-cycle
description: "Use when the founder asks to build a project's Todo issues. Starts one cloud session per unblocked Todo issue, all at once; each builds its issue and stops at an open, reviewed PR."
---

# Linear Cycle

Build every unblocked Todo issue in a project in parallel: one cloud session per issue, each ending at an open PR reviewed with `/code-review medium`. Nothing merges without the founder.

**Announce at start:** "I'm using the linear-cycle skill to start builds for [project]'s Todo issues."

## Requirements

- Run in a session opened in the project's repo, on the founder's own request: a cloud session can only be started from the founder's turn, in the repo the session is opened in.
- The host must offer a tool that starts cloud sessions (in the Claude desktop app: `start_session` with target `cloud`). If it doesn't, stop and tell the founder.
- The repo has a cloud environment whose setup script installs its toolchain and this plugin (for TrueStrike: `truestrike`).

## One Pass

```dot
digraph pass {
    rankdir=TB;

    "List the project's Todo issues" [shape=box];
    "Ready check" [shape=diamond];
    "Comment, move to Backlog" [shape=box];
    "Open blocker?" [shape=diamond];
    "Leave in Todo for a later pass" [shape=box];
    "Start one cloud session per issue, all at once" [shape=box];
    "Comment each session's link on its issue" [shape=box];
    "Report to the founder" [shape=doublecircle];

    "List the project's Todo issues" -> "Ready check";
    "Ready check" -> "Comment, move to Backlog" [label="not ready"];
    "Ready check" -> "Open blocker?" [label="ready"];
    "Open blocker?" -> "Leave in Todo for a later pass" [label="yes"];
    "Open blocker?" -> "Start one cloud session per issue, all at once" [label="no"];
    "Start one cloud session per issue, all at once" -> "Comment each session's link on its issue";
    "Comment each session's link on its issue" -> "Report to the founder";
}
```

### Step 1: List Todo Issues

Dispatch a Haiku subagent to list the project's **Todo** issues with their description, `gitBranchName` and relations (`get_issue` with `includeRelations`). Skip issues that already have an open PR or a linked build session.

### Step 2: Ready Check

A ready issue has a **Problem Statement** and **Acceptance Criteria** with specific, testable items.

**If not ready:**
1. Comment: *"Flagged during cycle — missing [Problem Statement/Acceptance Criteria]. Needs research before building."*
2. Move it to **Backlog**

### Step 3: Drop Blocked Issues

Drop any issue blocked by an issue that is not Done. It stays in Todo; a later pass picks it up once its blocker merges.

### Step 4: Start Builds

Start one cloud session per remaining issue, all in the same turn. Name the repo's environment on every start (for TrueStrike: `truestrike`); never rely on the default, which has neither the toolchain nor this plugin. If the environment can't be named or read, stop and tell the founder. Use the build prompt below, filled in for each issue. Do not wait for one to finish before starting the next.

### Step 5: Link and Report

Comment each session's link on its issue; if the host returns only an id at start, comment the id and the session's title. Tell the founder which issues started, which were moved to Backlog, and which are waiting on a blocker.

## Build Prompt

```
Build Linear issue [ID]: [Title]. Nothing else.

1. Read the issue, its acceptance criteria and its comments (the `## Research` comment holds the findings and spec).
2. Switch from the branch this session started on to a new branch named exactly `[gitBranchName]`, cut from `main`.
3. Build it with build-loop:subagent-driven-development.
4. Run the repo's checks until they pass.
5. Run `/code-review medium` and fix the real findings.
6. Push the branch and open a PR titled `[ID] [Title]`, with `gh api` (REST) if `gh pr` fails. No "Generated with Claude Code" line in the body.
7. Stop at the open PR. Never merge.

If the issue is too large for one PR, or its acceptance criteria can't be met as written, comment why on the issue, move it to Backlog, and stop.
```

## Red Flags

**Never:**
- Start a build for an issue that isn't ready or is blocked
- Build more than one issue in a session, or combine issues in one PR
- Merge, or ask a session to merge
- Run research from the cycle: an issue that needs research goes back to Backlog
- Order work by priority

## Quick Reference

| Action | Rule |
|--------|------|
| Start a pass | Founder asks, in a session opened in the repo |
| Which issues | Todo, ready, no open blocker |
| How | One cloud session per issue, all at once, in the named environment |
| Incomplete or too large | Comment, move to Backlog |
| Session ends at | Open PR, reviewed with `/code-review medium` |
| Link | Session link commented on the issue |
| Merge | Only the founder |
