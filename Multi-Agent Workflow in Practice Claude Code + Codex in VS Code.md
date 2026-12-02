# Multi-Agent Workflow in Practice: Claude Code + Codex in VS Code

Dec 2, 2026 · @User

You plan and build with Claude Code, have Codex review the result cold, and read the diff yourself before merging, all from one VS Code window.

## The setup at a glance

One VS Code window holds everything: your files in the editor, two terminal panes for the two agents, and the Source Control panel for reading changes.

| Where in VS Code | What runs or shows there | Who acts |
| --- | --- | --- |
| Editor (center) | Project files, `AGENTS.md`, `docs/plan.md` | You read and edit; agents change files through their own tools |
| Terminal pane 1 | Claude Code (`claude`): plans and builds | You give instructions; it edits files and runs tests |
| Terminal pane 2 | Codex (`codex`): reviews, read-only | You start it after each build; it reports problems |
| Source Control (left sidebar) | Changed files and side-by-side diffs | You read the changes before committing or merging |

To open this layout:

1. Open the project folder in VS Code (`code .` from a terminal inside the folder works).
2. Open the built-in terminal with Ctrl+\` and use the split button in the terminal toolbar to get a second pane.
3. Run `claude` in the first pane. Leave the second pane for `codex` when it is time to review.

**Who has which role**

| Role | Who | Limits |
| --- | --- | --- |
| Planner and builder | Claude Code | Plans first and waits for your approval before editing |
| Reviewer | Codex | Read-only, and sees the diff without the builder's reasoning |
| Decision-maker | You | Approve the plan, triage the review, merge |

## The loop

&#91;embedded content: workflow loop · 6 steps, 3 yours\]

Claude Code plans and builds, Codex reviews, and the three shaded steps are the ones that need your judgment. A review with serious findings sends the work back to Build, then to Review again.

## A worked example, start to merge

Task: add low-stock email alerts to an inventory app. Plan on 5 to 10 minutes of your own attention in total, mostly on steps 3, 6, and 8.

| # | Step | Owner | Where in VS Code | What happens |
| --- | --- | --- | --- | --- |
| 1 | Create a branch | You | Terminal pane 1 | `git switch -c feature/low-stock-alerts` |
| 2 | Plan | Both | Terminal pane 1, Claude Code in plan mode | You type the goal. It reads the repo and proposes a plan. You correct it, and it saves `docs/plan.md` |
| 3 | Approve the plan | You | Editor, `docs/plan.md` | Check the steps, the owners, and the assumptions before anything is built |
| 4 | Build | Claude Code | Pane 1, with Source Control open | It edits files and runs tests. Changed files appear in Source Control as it works. It commits when tests pass |
| 5 | Review | Codex | Terminal pane 2 | Read-only review of the branch against the plan. It lists problems and changes nothing |
| 6 | Triage | You | Editor or notes | Mark each finding fix, ignore, or ask. Reviewers sometimes flag non-issues |
| 7 | Fix | Claude Code | Pane 1 | You paste the accepted findings. It fixes them and reruns tests |
| 8 | Read the diff | You | Source Control panel | Open each changed file's diff and compare it to the plan |
| 9 | Merge | You | Terminal or GitHub | Push, open a pull request, merge |

**What the plan should look like.** Ask Claude Code to include who does each step and what it assumed. A plan for this task might read:

```text
Plan: low-stock email alerts

Assumptions
- Alert fires once when stock crosses the threshold, not on every update (guessed)
- Owner email is already stored on the account (inferred from code)
- Existing email queue is reused, no new service (given by you)

| Step | Owner | Check |
| Add threshold column and migration | Machine | Migration runs on a copy of the database |
| Choose the default threshold | Human | You decide the number |
| Add the stock-update check and email job | Machine | New tests pass |
| Verify email wording and recipient | Human | Send one test email and read it |
```

The first prompt can be short:

```text
Goal: email the account owner when an item drops below its threshold.
Follow AGENTS.md and reuse the existing email queue. Done when tests pass.
Plan first: files, steps, risks, tests. Include an owner for each step
(human or machine) and list your assumptions. Do not edit anything yet.
```

The full set of prompts, including the review and fix prompts, is in the setup guide.

## Running a second agent in the background

Give a background chore to Codex in its own copy of the project, so it never collides with Claude Code working in the main folder. Git calls that copy a worktree.

1. In the main window's terminal, create the worktree on a new branch: `git worktree add ../myapp-codex -b chore/upgrade-date-lib`.
2. Open it in a second VS Code window: `code ../myapp-codex`.
3. In that window's terminal, run `codex` and give it a well-defined chore, such as upgrading a library and fixing all warnings.
4. Keep working with Claude Code in the first window. The two windows share Git history but never edit the same files.
5. When Codex finishes, read its diff in that window's Source Control panel, then merge the branch like any other.
6. Clean up: `git worktree remove ../myapp-codex`.

| Good background chores | Poor background chores |
| --- | --- |
| Dependency upgrades, lint cleanups, adding tests for existing code | Work that needs design decisions or your judgment |
| Tasks with a clear pass or fail check (tests, lint) | Anything touching the same files Claude Code is editing |

You still own the review. A background agent saves your attention while it works, not while you check the result.

## The files that make it work

The agents share rules and context through a few files in the repo, which is why the workflow needs no special software. The setup guide explains how to create and fill each one.

| File | Role in the workflow | When you touch it |
| --- | --- | --- |
| `AGENTS.md` | Rules both agents read every session: commands, conventions, boundaries, review guidelines | Once at the start, then whenever an agent repeats a mistake |
| `CLAUDE.md` | One line, `@AGENTS.md`, so Claude Code reads the same rules | Almost never |
| `docs/brief.md` | What you are building and why | When the goal or scope changes |
| `docs/plan.md` | The current task's plan, written by Claude Code and read by Codex | Each task, when you approve or correct it |
| `docs/decisions.md` | Past choices and the reasons | When you make a decision worth remembering |

Two optional files sit in your home folder, `~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md`. They hold personal working principles that apply to every project, such as reuse before building and always stating who does what and what was assumed.

## When something goes wrong

| Problem | Likely cause | What to do |
| --- | --- | --- |
| Claude Code builds something you did not want | The plan was vague, or you approved it without reading | Discard the branch, tighten the goal and constraints, and replan |
| Codex flags many non-issues | Review guidelines in `AGENTS.md` are too general | Make them specific, and ignore low-severity items |
| Codex approves everything | The branch is too large, or the prompt is too soft | Review smaller branches and ask for specific checks |
| Plans leave out who does what | The prompt did not ask for it | Add "include an owner for each step and list assumptions" to the planning prompt |
| Two agents overwrite each other | Both work in the same folder | Give each its own worktree and VS Code window |
| An agent ignores your rules | The rules file is missing, too long, or in the wrong place | Check the files exist at the repo root, and shorten `AGENTS.md` |
| A change breaks things after merge | Review and tests missed an edge case | Add a test for it, and add a line to `AGENTS.md` if it will recur |

The safest habit is to work on a branch. A bad run then costs you a branch deletion, not a cleanup of `main`.

## Assumptions and what is unverified

**Premises**

- You work alone, on a project in Git (GitHub optional), in VS Code with its built-in terminal.
- Claude Code and Codex are installed and signed in, as in the setup guide. Commands and flags should be confirmed with `--help` on your installed versions.
- Both tools also offer VS Code extensions, according to their documentation. This guide uses the terminal route and has not tested the extensions.

**Unverified**

- The workflow is reasoned from how each tool reads its files. It has not been run end to end here, so try it on one small task first.
- The 5 to 10 minute estimate for your own attention is a rough guess, not a measurement.
- The example plan, assumptions, and email behavior are illustrative, not from a real project.

**Principles applied**

- Reuse before building: the workflow uses plain Git and VS Code, with no extra orchestration software.
- Keep it simple: a manual loop first, with automation only after the steps feel mechanical.
- Division of labor: every step names an owner, and you make the decisions that depend on your judgment.
