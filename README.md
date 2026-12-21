# Build loop

TrueStrike's Claude Code plugin for planning and building Linear issues. It is a fork of [linear-superpowers](https://github.com/prokizzle/linear-superpowers) at `c859af5`, which extends [Superpowers](https://github.com/obra/superpowers) by Jesse Vincent. Both are MIT licensed; see `LICENSE`.

The Linear skills are being adapted to TrueStrike's standards in the Build loop project in Linear.

## Install

On a computer, run `claude plugin marketplace add dharma-ridden/build-loop`, then `claude plugin install build-loop@build-loop --scope user`. To take a new version, run `claude plugin marketplace update build-loop` and `claude plugin update build-loop@build-loop`, then restart. A new version is one where `version` in `.claude-plugin/plugin.json` has changed.

Cloud sessions don't carry plugins installed on a computer. Instead, the cloud environment's setup script runs the same two install commands, so each new session gets the latest version. For TrueStrike, that's the `truestrike` environment.

Skills run as `build-loop:<skill>`.

## Prerequisites

The Linear skills need the Linear MCP server, signed in. See `skills/linear-cowork/setup-guide.md`.

## Skills

### Linear
- **linear-cycle**: starts one cloud session per unblocked Todo issue, each ending at a reviewed PR.
- **linear-cowork**: turns a plan into Linear issues, and holds the shared issue conventions.

### Development workflow
- **grill-me** (`/build-loop:grill-me`, from Matt Pocock's skills): starts a grilling session.
- **grilling**: interviews you in rounds until every decision in a plan is settled.
- **brainstorming**: the research stage. Grills you, researches, recommends spikes and drafts acceptance criteria until an issue is ready for Todo.
- **writing-plans**: writes a detailed implementation plan.
- **executing-plans**: carries out a plan in batches with checkpoints.
- **subagent-driven-development**: builds with subagents and a two-stage review.
- **dispatching-parallel-agents**: runs independent subagents at once.

### Design
- **design-mock**: takes a page from idea to a build-ready mock in Paper, in six steps with three founder gates. Needs the Paper Desktop plugin, the Impeccable plugin (marketplace `pbakaus/impeccable`, installed the same way as this one), and a `DESIGN.md` at the repo root.

### Testing and debugging
- **test-driven-development**: red, green, refactor.
- **systematic-debugging**: finds the root cause in four phases.
- **verification-before-completion**: checks the work before calling it done.

### Collaboration
- **requesting-code-review**: prepares work for review.
- **receiving-code-review**: responds to review feedback.
- **using-git-worktrees**: isolates parallel work in git worktrees.
- **finishing-a-development-branch**: decides how a branch ends: merge, PR or discard.

### Meta
- **using-superpowers**: how to find and use these skills.
- **writing-skills**: how to write and test new skills.
