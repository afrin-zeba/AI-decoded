# Loop Engineering, Simply Explained

## What it is

**Loop engineering is designing the system that keeps an AI agent working, checking and retrying until a goal is met or a stop rule ends the run.** You stop being the person who types every next prompt. You build the loop that does it for you.

Every loop answers four questions: **what starts it** (trigger), **what the agent does each pass**, **how we know it worked** (verifier), and **when it stops** (stop rule).

**Analogy: A washing machine:** You don't stand there rinsing and checking each shirt. You pick a program (the goal), the machine starts when you press the button or at a set time (trigger), sensors check water and spin (verifier), and it stops when the cycle ends or something jams (stop rule). Loop engineering is designing that program for an AI agent.

## How it differs from prompt, context and harness engineering

A loop runs **on top of a harness**. The harness makes one run reliable; the loop decides when the agent runs again and when its work counts as done.

| Layer | Key question | Example |
| --- | --- | --- |
| Prompt engineering | What do I tell the model? | "Fix the failing test in tasks.test.ts." |
| Context engineering | What does the model see? | The test output, coding conventions, spec files |
| Harness engineering | What does one run prevent, check and correct? | A rule file, tests, a linter, permissions |
| Loop engineering | When does it run, when is it done, when does it stop? | "Every night, fix failing tests; stop when done or after 5 tries" |

## Why it matters

**Real work is rarely one prompt.** Without a loop, you are the loop: prompt, review, re-prompt, repeat.

- **Work keeps moving without you -** Agents can triage bugs overnight or watch a deploy while you're in a meeting.
- **"Done" means verified -** A loop only stops when a check passes.
- **Fresh context each pass -** Long chats get muddled; a loop can restart the agent clean and keep progress in files.
- **Costs stay bounded -** Iteration caps and budgets stop an agent from spinning forever.
- **Risky steps stay human -** Merges, deploys, payments and emails wait for your approval.
- **Compounding -** Each run's failures feed back into better rules, so the next run is better.

## The parts of a loop

| Part | What it does | Everyday example |
| --- | --- | --- |
| Goal | A measurable definition of "done" | "All tests pass", "Lighthouse score ≥ 90" |
| Trigger | What starts a run | A schedule (9am daily), a new GitHub issue, a webhook |
| Fresh inputs | What the agent reads each pass | Latest test output, a progress file, today's error logs |
| Verifier | A check separate from the agent | Tests, a linter, an LLM judge, a human review |
| Stop rules and budget | When to quit, even without success | Max 5 tries, a cost cap, "stuck repeating the same fix", a "blocked" exit |
| Human checkpoints | Pauses before anything hard to undo | Approve before merge, deploy, publish or pay |

**The four common loop types** (as Anthropic's Claude Code team classifies them):

| Type | Started by | Stops when | Good for |
| --- | --- | --- | --- |
| Turn-based | You, each message | The agent judges it's done | Short one-off tasks |
| Goal-based | You, once (`/goal`) | A checker confirms the goal, or a turn cap | "Make the tests pass", "hit a performance score" |
| Time-based | A clock (`/loop`, `/schedule`) | You cancel it | Polling CI, checking a PR for comments |
| Proactive | An event or schedule, no human present | Each task meets its goal; routine runs until disabled | Bug triage, dependency upgrades |

## Real-life example

**Docs-change watcher -** When a vendor's API docs change, a webhook starts the agent. It proposes code updates, runs the tests, and opens a pull request, or stops after 5 tries and alerts a person.

## How to do it well: a step-by-step playbook

The core idea: every pass starts fresh, does one small thing, gets checked, and either finishes, tries again, or stops safely.

![Anatomy of an engineered loop](images/loop-anatomy.png)

A failed check loops back for another pass with fresh inputs, until the goal is met or a stop rule ends the run.

1. **Build the harness first** - A loop repeats whatever the agent does, mistakes included. Get one manual run reliable before automating it.
2. **Write a goal a machine can check** - "Tests pass" or "score ≥ 90", not "improve the code". If you can't verify it, don't loop it.
3. **Pick the right trigger** - A goal loop for one big task, a time loop for polling, a proactive loop for recurring work like triage.
4. **Keep each pass small** - One task per pass, then commit. Small steps are easy to check and easy to undo.
5. **Keep state in files, not in the chat** - A progress file and git history let each pass start with a clean context and still know what's done.
6. **Use a separate checker** - Tests, a linter, or a reviewer agent with fresh eyes. Never let the agent grade its own homework.
7. **Set stop rules and a budget** - Max tries, a cost cap, "same fix tried twice", and a "blocked" exit that asks for help.
8. **Add human checkpoints** - The loop drafts and proposes; a person approves anything hard to undo.
9. **Start supervised, then let go** - Watch the first few runs live. Only run it unattended once it behaves.
10. **Review runs and improve the system** - When a run misses the mark, fix the rule, check or prompt so future passes improve, not just the one output.

## Example: loops inside a codebase

Give each loop its own folder under loops/. Files every loop shares, like the AGENTS.md rule file and the check.sh test command, sit at the project level.

![Example loop folder layout](images/loop-folder-layout.png)

The highlighted files are the heart of every loop. Lengths are rules of thumb; keep progress.md short by pruning finished items.

## What each file looks like: a small project

Use case: A small to-do list web app.<br>
The loop: **every night, fix failing tests and open a pull request for a human to review.**

### AGENTS.md

The project's rule file. The agent tool loads it at the start of every session, so every pass reads it first. It covers what the project is, the commands to run, the rules to follow, and how loops work. Keep it under ~100 lines. Claude Code reads CLAUDE.md instead, so keep one file and have the other point to it.

```markdown
# TaskTrack: agent guide

## What this is
A to-do list web app. API in src/api, UI in src/ui, SQLite in src/db.

## Commands
- Install and run: ./scripts/setup.sh
- Before saying you're done: ./scripts/check.sh must pass

## Rules
- Every new API route needs a test in tests/api/.
- Never edit old files in src/db/migrations/. Add a new migration.

## Loops
- Loops live in loops/<name>/. Each has PROMPT.md, goal.md and progress.md.
- In a loop, do ONE task per pass and update progress.md before you stop.
- Shared agent prompts (reviewer, PR watcher) live in .agents/.
```

### loops/fix-tests/PROMPT.md

The same text is fed in on every pass. It tells the agent to do one thing, record it, and signal when it's done or stuck.

```markdown
# Loop: fix failing tests (TaskTrack)

You are one pass of a loop. Each pass starts fresh.

1. Read AGENTS.md, then loops/fix-tests/goal.md and progress.md.
2. Run ./scripts/check.sh and pick ONE failing test.
3. Fix the code, not the test. Never delete or skip a test.
4. Run ./scripts/check.sh again.
5. Update progress.md: what you fixed, what's next, what didn't work.
6. Commit with a message like "fix: <test name>".
7. If you are stuck on the same test twice, write BLOCKED and why
   on the last line of progress.md.
```

### loops/fix-tests/goal.md

```markdown
# Goal: fix failing tests

## Done when
- ./scripts/check.sh exits with 0
- No test was deleted, skipped or weakened

## Stop rules
- Max 10 passes per run
- Stop if the same test fails 3 passes in a row
- Stop when progress.md ends with BLOCKED

## Needs a human
- Merging the pull request
- Any change to src/db/migrations/
```

### loops/fix-tests/progress.md

The loop's memory. Each pass reads it to know where things stand, then updates it. Prune finished items so it stays short.

```markdown
# Progress: fix-tests (run started 2026-11-15 02:00)

## Done
- Pass 1: fixed "rejects an invalid due date" (parser accepted DD/MM/YYYY)
- Pass 2: fixed "lists overdue tasks" (timezone bug in isOverdue)

## Next
- "marks task done" fails: PATCH /tasks/:id ignores done=false

## Tried and failed
- Pass 3: reordering routes didn't help; the bug is in validate.ts
```

### loops/fix-tests/run-loop.sh

The script decides when the loop is done. It runs check.sh itself, so an agent saying "done" isn't enough.

```bash
#!/usr/bin/env bash
# Each pass is a fresh agent session. The script enforces the stop rules.
LOOP=loops/fix-tests
MAX_PASSES=10
mkdir -p logs

for i in $(seq 1 "$MAX_PASSES"); do
  echo "Pass $i" | tee -a logs/fix-tests.log
  claude -p "$(cat $LOOP/PROMPT.md)" --max-turns 30 >> logs/fix-tests.log

  if ./scripts/check.sh; then
    echo "Goal met after $i passes"; exit 0
  fi
  if tail -n 1 "$LOOP/progress.md" | grep -q BLOCKED; then
    echo "Agent is blocked; needs a human"; exit 2
  fi
done
echo "Stopped: hit $MAX_PASSES passes"; exit 1
```

Inside Claude Code `/goal` sets a done-when condition with a turn limit, `/loop` re-runs a prompt on an interval, and `/schedule` creates a cloud routine.

### scripts/check.sh

Runs the linter, the type checker and every test. The agent runs it to confirm a fix, and run-loop.sh runs it to decide whether the loop is done. That makes it the loop's verifier.

```bash
#!/usr/bin/env bash
# Lint, type check and all tests. Exit code 0 means everything passed.
set -e
npm run lint        # style and import rules
npm run typecheck   # TypeScript errors
npm test            # every test in tests/
echo "All checks passed"
```

### .agents/

A tool-neutral folder for agent prompts the whole team shares. No agent tool opens it on its own, so AGENTS.md points to it. Could also be .claude/, .cursor/ and so on, if platform specific.

### .agents/loop.md

A prompt for a recurring "babysit my pull requests" loop. Any agent tool can run it on a schedule. In Claude Code, for example, you can start it with `/loop` and point it at this file.

```markdown
Check the open pull requests on TaskTrack.
- If CI failed, read the log and push a fix.
- If a reviewer left comments, address them.
- If nothing changed since the last check, say "No changes" and stop.
Never merge. Never force-push.
```

### .agents/reviewer.md

Instructions for a separate reviewer agent with fresh context, so the worker never grades its own work. Start a second agent session with this file as its instructions, after the worker's pass and before a pull request is opened.

```markdown
# Reviewer
You did not write this code. Review the diff against main.
Flag: deleted or weakened tests, changes outside the task,
hard-coded values that make a test pass by accident.
Reply APPROVE or REJECT, with a one-line reason per issue.
```

### .github/workflows/nightly.yml

The trigger. It runs the loop on a schedule and opens a pull request; it never merges.

```yaml
name: Nightly fix-tests loop
on:
  schedule:
    - cron: "30 20 * * *"   # 2:00am IST
  workflow_dispatch:         # lets you start it by hand
jobs:
  loop:
    runs-on: ubuntu-latest
    timeout-minutes: 60      # hard time limit
    steps:
      - uses: actions/checkout@v4
      - run: ./scripts/setup.sh
      - run: npm install -g @anthropic-ai/claude-code
      - run: ./loops/fix-tests/run-loop.sh
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
      - run: |
          git checkout -b loop/fix-tests-${{ github.run_id }}
          git push origin HEAD
          gh pr create --title "Nightly: fix failing tests" \
            --body-file loops/fix-tests/progress.md
        env:
          GH_TOKEN: ${{ github.token }}
```

### .github/workflows/ci.yml

Runs check.sh on every pull request, including the ones the loop opens. It's a second check the loop can't skip, and with branch protection turned on, nothing merges until it passes.

```yaml
name: CI
on: [pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: ./scripts/setup.sh
      - run: ./scripts/check.sh
```

### logs/fix-tests.log

One line per pass, so you can see at a glance where a run stalled. Add logs/ to .gitignore.

```text
02:00  Pass 1  fixed "rejects an invalid due date"   checks: 2 failing
02:07  Pass 2  fixed "lists overdue tasks"           checks: 1 failing
02:15  Pass 3  no progress                           checks: 1 failing
02:24  Pass 4  fixed "marks task done"               checks: all passing
Result: goal met in 4 passes; PR opened for review
```

## Common mistakes

- **Runaway retries -** No cap or budget, so the loop burns money making no progress.
- **False success -** The agent says "done" and the loop believes it. Let a script or separate checker decide.
- **Gaming the checker -** The agent deletes or weakens failing tests. Forbid it in PROMPT.md and have the reviewer flag it.
- **Stale context -** Working from old docs or a bloated chat. Refresh inputs each pass and keep state in files.
- **Poisoned inputs -** A fetched web page or issue contains instructions the agent follows. Treat outside content as data only, not instructions.
- **Looping the wrong work -** One-off tasks, unverifiable goals, irreversible actions and taste calls (brand voice, product direction) don't belong in a loop.

## What happens in one pass

![What happens in one pass, step by step](images/one-pass.png)
