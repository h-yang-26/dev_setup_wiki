# Claude Code + Codex Workflow: Setup Guide

Nov 25, 2026 · @User

## Overview

Use Claude Code as the builder and Codex as the independent reviewer, with files in your repo as the only handoff between them. Setup takes about 30 minutes.

Both tools are terminal agents that read your repo, edit files, and run commands. Keeping them separate means the reviewer never sees the builder's reasoning, so it judges the diff cold and catches mistakes the builder is blind to.

| Role | Tool | Access | When it runs |
| --- | --- | --- | --- |
| Planner and builder | Claude Code | Reads and writes files | Interactive, while you watch |
| Reviewer | Codex | Read-only | After each build, on the diff |
| Background worker (optional) | Codex | Writes, on its own branch | Well-defined chores you hand off |

The loop is plan, approve, build, review, fix, merge. Section 3 walks through it.

## 1. Install and sign in

Install both CLIs, sign in once each, and confirm each can read a repo. You need Git, a paid Claude plan (or a Claude Console account) for Claude Code, and a ChatGPT plan with Codex access (or an OpenAI API key) for Codex.

**Claude Code**

```bash
# macOS / Linux (recommended native installer)
curl -fsSL https://claude.ai/install.sh | bash

# or Homebrew
brew install --cask claude-code

# older route, needs Node.js
npm install -g @anthropic-ai/claude-code
```

On Windows, use the PowerShell installer from the Claude Code quickstart. Then run `claude` inside any project folder and sign in with `/login`.

**Codex CLI**

```bash
npm install -g @openai/codex
codex
```

The first run asks you to sign in with your ChatGPT account or an API key. On Windows, use WSL2 or the Windows sandbox setup described in the Codex docs.

**Smoke test (2 minutes)**

1. `cd` into a small repo you know well.
2. Run `claude -p "What does this repo do? List the main entry points."` and check the answer against what you know.
3. Run `codex exec "What does this repo do? List the main entry points."` and compare.

Both should answer correctly without editing anything. If either fails to sign in, fix that before moving on.

## 2. Give both agents the same rules

Write your project rules once in `AGENTS.md`, and have `CLAUDE.md` point to it. Codex reads `AGENTS.md` natively: first `~/.codex/AGENTS.md`, then the repo root, then the current folder, with a combined cap of 32 KiB. Claude Code reads `CLAUDE.md` and can import another file with an `@` path.

1. In the repo root, create `AGENTS.md` (the `/init` command in either tool drafts one from your code).
2. Create `CLAUDE.md` containing one line: `@AGENTS.md`.
3. Commit both files so every branch and worktree has them.

Keep `AGENTS.md` short and specific. A good starting template:

```markdown
# Project rules

## Commands
- Install: <your install command>
- Test: <your test command>
- Lint: <your lint command>

## Conventions
- <language/framework version, formatting rules>
- <where new code goes, naming patterns>

## Boundaries
- Never edit generated files or anything under <folder>.
- Never commit secrets or .env files.
- Ask before adding a new dependency.

## Review guidelines
- Flag missing tests, unhandled errors, and edge cases (empty, null, concurrent).
- Flag security issues and changes outside the stated task.
```

The "Review guidelines" block is what makes Codex a useful reviewer: it tells the reviewer what you care about before it reads a line of the diff.

Also add a `docs/plan.md` convention: the plan Claude Code writes goes there, so Codex can read the intent as well as the diff.

### Recommended file structure

```text
myapp/
├── AGENTS.md              # shared rules, the source of truth
├── CLAUDE.md              # one line: @AGENTS.md
├── docs/
│   ├── plan.md            # the current task's plan (Claude Code writes it)
│   ├── architecture.md    # optional: how the system fits together
│   └── decisions.md       # optional: past choices and why
├── src/
│   └── payments/
│       └── AGENTS.md      # optional: rules for this folder only
└── tests/
```

Keep the root `AGENTS.md` short and have it point to the longer docs, such as "see `docs/architecture.md` for the data flow". Agents load the main file every session, so detail belongs in `docs/`, where they open it only when needed.

**Where each piece lives**

| Piece | Where it lives |
| --- | --- |
| `AGENTS.md`, `CLAUDE.md`, `docs/` | Inside each project repo. Agents read them from the repo they are working in. |
| Claude Code and Codex | Installed once on your machine. |
| Starter kit (templates and prompts) | One private template repo on GitHub. Click "Use this template" for each new project, then fill in the commands and conventions. |
| The automation script (section 6) | A small separate repo or a `~/tools` folder, pointed at any project by path. Do not copy it into each project. |
| Personal preferences (optional) | `~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md` in your home folder. |

The two home-folder files are optional. They hold rules about you, such as "be concise", and apply in every project. They are never committed or shared. Skip them at first, and add them once you notice you repeat the same instruction in every project. If a personal file and a project file conflict, the project file generally takes priority.

### What goes in AGENTS.md, and why

Think of `AGENTS.md` as a briefing for a new teammate who forgets everything each morning. The agent reads it at the start of every session. Include only what it cannot work out from the code itself.

| Section | What it means | Example |
| --- | --- | --- |
| Commands | The exact commands to install, test, lint, and run | `Test: pytest -q` |
| Conventions | Choices that differ from defaults | "Python 3.12, type hints required, Black formatting" |
| Structure | Where things live, if not obvious | "API routes go in `src/api/`, never in `src/utils/`" |
| Boundaries | Things it must never do | "Never edit `migrations/`. Never read or print `.env`. Ask before adding a dependency." |
| Gotchas | Traps that cost time before | "Tests need Postgres running first" |
| Definition of done | What finished means | "All tests pass and new code has tests" |
| Review guidelines | What the reviewer should check | "Flag unhandled errors, missing tests, changes outside the task" |

**Rules for writing it**

- **Test each line.** Ask whether the agent would get it wrong without that line. If not, delete it.
- **Be specific.** "Write clean code" does nothing. "Use early returns, no nesting deeper than 2 levels" does.
- **Stay short.** Under about 100 lines is a good target. Codex also silently drops instructions past a combined 32 KiB.
- **Grow it from mistakes.** When an agent makes the same mistake twice, add one line.
- **Keep secrets out.** The file is committed to the repo, so never put keys or passwords in it.

## 3. The daily loop

Every task follows the same six steps. Budget 5 to 10 minutes of your own attention per task, mostly on steps 2 and 5.

1. **Branch.** Start from a clean `main` and create a branch: `git switch -c feature/low-stock-alerts`.
2. **Plan (Claude Code, plan mode).** Run `claude`, press Shift+Tab until plan mode shows (or start with `claude --permission-mode plan`), and describe the goal, the constraints, and how success is verified. Read the plan, correct it, then have Claude Code save it to `docs/plan.md` before you approve.
3. **Build (Claude Code).** Approve the plan and let it edit and run the tests. Skim the diffs as they appear and redirect if it drifts. Commit when tests pass.
4. **Review (Codex, read-only).** In a second terminal on the same branch, run `codex` (or `codex exec --sandbox read-only "<review prompt>"`) and use the review prompt from section 4. Codex reads the diff against `main` and `docs/plan.md` and reports problems without changing code.
5. **Triage.** Read the findings yourself. Reviewers sometimes flag non-issues, so mark each one fix, ignore, or ask.
6. **Fix and merge.** Paste the accepted findings into Claude Code ("Fix 1 and 2, and add a test for 3"), rerun tests, and merge. If the fixes were large, run step 4 once more.

**Running two agents at once.** Two agents editing the same folder will collide. For parallel work, give each its own checkout with a Git worktree:

```bash
git worktree add ../myapp-codex -b chore/upgrade-date-lib
cd ../myapp-codex && codex
```

Use this for background chores you hand to Codex (a dependency upgrade, a lint cleanup) while Claude Code works on the feature in the main folder. Remove it afterwards with `git worktree remove ../myapp-codex`.

## 4. Copy-paste prompts

Good prompts state the goal, the limits, and how to check success. Replace the angle-bracket parts.

**Planning prompt (Claude Code, plan mode)**

```text
Goal: <what to build, in one or two sentences>.
Constraints: follow AGENTS.md; reuse existing patterns; no new dependencies.
Done when: <tests pass / behavior X works>.
Explore the relevant code first, then propose a plan: files to change,
step order, risks, and the tests you will add. Do not edit anything yet.
When I approve, save the plan to docs/plan.md.
```

**Build prompt (Claude Code, after you approve the plan)**

```text
Implement docs/plan.md step by step. Run the tests after each step.
Stop and ask if a step needs something the plan did not cover.
Do not change files outside the plan.
```

**Review prompt (Codex, read-only)**

```text
Review the changes on this branch against main, using docs/plan.md as
the intended behavior. Do not modify any files.
Check for: bugs, missed edge cases (empty, null, concurrent, large input),
security issues, missing tests, and changes outside the plan.
For each finding give: severity (high/medium/low), file and line,
what is wrong, and a suggested fix. If you find nothing serious, say so.
```

**Fix prompt (back in Claude Code)**

```text
A reviewer found these issues. Fix items <1 and 2>, add a test for <3>,
and skip <4> because <reason>. Rerun all tests and show the result.
```

**Background chore prompt (Codex, in its own worktree)**

```text
Task: <well-defined chore, for example: upgrade library X and fix all
deprecation warnings>. Follow AGENTS.md. Run the full test suite.
Commit in small steps and summarize what changed and what you could not fix.
```

## 5. Permissions and safety

Give each agent the least access its job needs. The reviewer should never be able to write, and neither agent should touch secrets.

| Agent | Setting | What it does |
| --- | --- | --- |
| Codex reviewer | `--sandbox read-only` | Can read the repo, cannot edit files. This is the default for `codex exec`. |
| Codex background worker | `--sandbox workspace-write` | Can edit inside the project folder only. Keep it in its own worktree. |
| Claude Code planner | `--permission-mode plan` | Read-only research and planning. |
| Claude Code builder | default prompts, or `acceptEdits` | Asks before risky actions, or auto-accepts file edits only. |

**Rules to keep**

- Avoid the "skip all permissions" and "full access" options (`--dangerously-skip-permissions` in Claude Code, `danger-full-access` in Codex) on any machine that holds personal data or credentials.
- Keep secrets out of the repo. Put `.env` files in `.gitignore` and add "never read or print `.env`" to the Boundaries section of `AGENTS.md`.
- Work on a branch, never directly on `main`, so a bad run is one `git switch` away from being discarded.
- Review every diff before merging, even when Codex approves it. The reviewer reduces mistakes, and you remain the final check.
- Treat web pages, issues, and files the agents read as untrusted input. Text inside them can try to steer an agent.
- Run `claude --help` and `codex --help` after upgrades. Flag names and approval options change between versions.

## 6. Optional: automate the loop

Run the loop by hand until the handoffs feel mechanical (about five tasks), then wrap it in a script. Both tools have a non-interactive mode: `claude -p "<prompt>"` and `codex exec "<prompt>"`. A short Python script can call them in order, with you approving the plan and a cap on revision rounds.

This is a starting sketch, not a finished tool. Test it on a throwaway repo first, and confirm each flag with `--help` for your installed versions.

```python
import json, subprocess, sys

REPO = "."          # run from the repo root, on a feature branch
MAX_ROUNDS = 2      # cap on build-review cycles

def run(cmd):
    r = subprocess.run(cmd, cwd=REPO, capture_output=True, text=True)
    if r.returncode != 0:
        sys.exit(f"{cmd[0]} failed:\n{r.stderr}")
    return r.stdout.strip()

def plan(goal):
    return run(["claude", "-p",
                f"Plan only, do not edit. Goal: {goal}. List files, steps, risks, tests.",
                "--permission-mode", "plan"])

def build(instructions):
    return run(["claude", "-p", instructions,
                "--permission-mode", "acceptEdits", "--max-turns", "30"])

REVIEW_PROMPT = (
    "Review the changes on this branch against main. Do not modify files. "
    "Reply with JSON only: {\"verdict\": \"pass\" or \"fail\", "
    "\"issues\": [{\"severity\": \"...\", \"file\": \"...\", \"problem\": \"...\"}]}"
)

def review():
    out = run(["codex", "exec", "--sandbox", "read-only", REVIEW_PROMPT])
    try:
        return json.loads(out.strip().strip("`").removeprefix("json").strip())
    except json.JSONDecodeError:
        return {"verdict": "fail", "issues": [{"problem": "unparseable review: " + out[:500]}]}

goal = input("Goal: ")
the_plan = plan(goal)
print(the_plan)
if input("Approve plan? [y/N] ").lower() != "y":
    sys.exit("Stopped before any edits.")

build(f"Implement this plan, run the tests, and commit when they pass:\n{the_plan}")
for round_no in range(MAX_ROUNDS):
    result = review()
    print(json.dumps(result, indent=2))
    if result["verdict"] == "pass":
        sys.exit("Review passed. Read the diff, then merge.")
    build("Fix these review issues, rerun tests, commit:\n" + json.dumps(result["issues"]))
sys.exit("Still failing after the revision cap. Human review needed.")
```

Why it is built this way:

- The script is plain code, not an AI, so the order, the retry cap, and the stop conditions are the same every run.
- The planner and reviewer cannot write files. Only the builder can.
- The plan needs your approval before any edit happens.
- A review that cannot be parsed counts as a failure, so a broken reviewer never silently passes work.
- Each call starts fresh, so state travels through the repo and the printed plan, not through memory.

## 7. Troubleshooting and when to change the setup

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Reviewer flags many non-issues | Review guidelines too vague | Tighten the Review guidelines in `AGENTS.md`; ignore low-severity items |
| Reviewer approves everything | Prompt too soft, or diff too large | Ask for specific checks (edge cases, tests); review smaller branches |
| Codex ignores your rules | `AGENTS.md` over the 32 KiB cap or in the wrong folder | Shorten it and keep it at the repo root |
| Claude Code ignores your rules | `CLAUDE.md` missing or the `@AGENTS.md` import is wrong | Check that `CLAUDE.md` exists at the repo root with `@AGENTS.md` on its own line |
| Two agents overwrite each other | Same folder | Give each its own Git worktree |
| Script's build step stalls or cannot run tests | `acceptEdits` does not approve shell commands | Allow the specific test command with `--allowedTools` (see the Claude Code headless docs) |
| Rate limits hit mid-task | Usage allowance on one plan | Move chores to the other tool, or split work into smaller tasks |
| Plan ignored during build | Plan was not saved | Save it to `docs/plan.md` and reference it in the build prompt |

**Change the setup when** you keep paying for a tool you rarely use (drop to one), when you repeat the same loop often (automate it, section 6), or when a single task fits one agent plus your own review (skip the second agent for that task).

## Sources

- [Claude Code quickstart](https://code.claude.com/docs/en/quickstart.md)
- [Claude Code headless mode (`claude -p`)](https://code.claude.com/docs/en/headless.md)
- [Codex CLI documentation](https://developers.openai.com/codex/cli/)
- [Codex CLI setup guide (install, config, AGENTS.md)](https://dev.to/owen_fox/how-to-install-codex-cli-the-complete-official-setup-guide-32le)
- [Codex CLI: sandbox modes and `codex exec`](https://www.testmuai.com/blog/codex-cli/)
- [Claude Code CLI flags cheatsheet](https://dimitrisoikonomou.github.io/claude-code-cheatsheet/)

Commands and flags were checked against these pages on 2026-11-25. Several are community summaries, so confirm each flag with `--help` on your installed versions.
