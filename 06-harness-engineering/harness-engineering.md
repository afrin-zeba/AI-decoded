# Harness Engineering, Simply Explained

## What it is

**Harness engineering is building everything around an AI model so it works reliably.**

The simplest formula: **Agent = Model + Harness.** The model is the engine. The harness is the rest of the car: steering, brakes etc.

**Analogy: A new hire -** A brilliant graduate joins your team. Talent alone won't make them productive. They need an onboarding doc, access to the right tools, a code review before anything ships, and someone who updates the handbook when they repeat a mistake. That onboarding system is the harness. The graduate is the model.

## How it differs from prompt and context engineering

Each layer contains the one before it. Prompting improves one answer; harness engineering improves every future run.

| Layer | Key question | Example |
| --- | --- | --- |
| Prompt engineering | What do I tell the model? | "You are a senior Python developer. Be concise." |
| Context engineering | What does the model see? | Feeding it the right files, docs and past chat history |
| Harness engineering | What does the system prevent, check and correct? | Tests that must pass, a linter that blocks bad code, a rule file updated after each failure |

## Why it matters

**Most agents fail in production because of the system around the model, not the model itself.** The harness closes that gap.

- **Errors compound -** Agents work step by step, so a wrong turn at step 2 ruins step 5. Checks between steps catch it early.
- **Models are non-deterministic -** The same input can give different outputs. Guardrails make results consistent.
- **Fixes stick -** A better prompt helps once. A new rule or test helps forever.
- **Cheaper than switching models -** Swapping to a smarter model rarely fixes a missing test or a vague instruction file.
- **Safer -** Permissions, sandboxes and approval steps stop an agent from deleting data or sending the wrong email.
- **It scales humans -** Engineers shift from doing every task to designing the system that does the tasks.

## The parts of a harness

A harness has six parts. You don't need all of them on day one; start with the first three.

| Part | What it does | Everyday example |
| --- | --- | --- |
| Instructions | A short rule file the agent reads every time | AGENTS.md or CLAUDE.md: "Run tests before committing. Never edit /migrations." |
| Context and knowledge | Points the agent to the right docs, data and examples | A docs/ folder with architecture notes the rule file links to |
| Tools | What the agent can actually do | Search the web, run code, query a database, open a pull request |
| Guardrails | What the agent is not allowed to do | Read-only database access, no sending emails without approval, a sandbox |
| Verification | Automatic checks on the agent's output | Tests, linters, type checks, a second "reviewer" agent |
| Observability | Logs of what the agent did and why | Traces of every tool call, so you can see where a run went wrong |

## Real-life example

**A customer-support bot -** Model alone: it sometimes promises refunds it can't give. With a harness: it can only look up orders through a read-only tool, refunds above a set amount go to a human, and every reply is checked against the policy doc before sending.

## How to do it well: a step-by-step playbook

The core habit is a loop: let the agent work, catch failures automatically, then fix the system rather than the single output.

![The harness improvement loop](images/harness-improvement-loop.png)

1. **Start small and specific -** Pick one repeatable task, such as "fix failing tests" or "draft support replies". Define what "done" looks like.
2. **Write a short rule file -** Keep it under ~100 lines: goals, do's and don'ts, how to run checks. Link to deeper docs instead of pasting them in.
3. **Give only the tools it needs -** Fewer, clearer tools beat many overlapping ones. Name and describe each tool plainly.
4. **Add guardrails -** Read-only access first, a sandbox for running code, human approval for anything irreversible (payments, deletes, emails).
5. **Make success checkable by machine -** Tests, linters, schema validators, or a reviewer agent with a checklist. If a human must eyeball every result, the agent can't run on its own.
6. **Write error messages that teach -** "Import failed" helps no one. "Don't import db in ui/; use the api/ client" lets the agent fix itself.
7. **Log everything -** Record each step and tool call so you can see exactly where a run went wrong.
8. **Ratchet: turn every failure into a permanent fix -** Agent made a mistake? Add a rule, test, or guardrail so it can't happen again. This is the heart of harness engineering.
9. **Measure and prune -** Track success rate, retries and cost per task. Delete rules that no longer help; stale instructions confuse agents.

## Example: a harness inside a codebase

Copy this layout for any project. Start with AGENTS.md, tests and one check script, then add the rest as failures show you what's missing.

![Example harness folder layout](images/harness-folder-layout.png)

**Note: start smaller -** The smallest useful harness needs only:

1. AGENTS.md (or CLAUDE.md): the short rule file
2. tests/: something to check the agent's work
3. One command that runs those checks

Add the rest only when a real problem shows up:

- docs/ when AGENTS.md gets too long
- .claude/settings.json when the agent does something it shouldn't
- hooks/ and skills/ when you keep repeating yourself
- CI when others contribute

## What each file looks like: a small project

Use case: **ExpenseBuddy**, a small Python app. You give it your bank statement (a CSV file) and it tells you how much you spent each month on food, rent, travel and so on.

### AGENTS.md

The rule file the agent reads at the start of every session. Keep it under ~100 lines. Claude Code reads CLAUDE.md instead, so keep one file and have the other point to it.

```markdown
# ExpenseBuddy: agent guide

## What this is
A Python app that reads a bank statement (CSV file) and prints
how much was spent each month, by category (food, rent, travel...).

## Commands
- Set up: ./scripts/setup.sh
- Run it: python -m expensebuddy statements/nov.csv
- Before saying you're done: ./scripts/check.sh must pass

## Rules
- Store money as whole paise (int), never as float. Rs 12.50 = 1250.
- Never edit files in statements/. They are the user's real data.
- Every new category rule needs a test in tests/.

## Where to look
- How the code fits together: docs/ARCHITECTURE.md
- Naming and style: docs/CONVENTIONS.md
- Work in progress: docs/plans/
```

### docs/ARCHITECTURE.md

```markdown
# Architecture

Three steps, one file each, run in this order:

read.py        Reads the bank CSV into a list of transactions.
categorize.py  Labels each one: "SWIGGY" -> food, "UBER" -> travel.
report.py      Adds up totals per category per month and prints them.

Each step only uses the one before it. report.py never reads the CSV itself.
```

### docs/CONVENTIONS.md

```markdown
# Conventions
- Names: snake_case for files and functions (monthly_total).
- All category rules live in one dict, RULES, in categorize.py.
- Print money with format_rupees(), never by hand.
- Prefer Python's standard library. Ask before adding a new package.
```

### docs/plans/add-budget-alerts.md

One file per feature. The agent reads it to know the goal, ticks steps off as it goes, and logs decisions so the next session picks up where it left off. Finished plans can be moved to plans/done/.

```markdown
# Plan: budget alerts

Goal: warn the user when a category goes over its monthly budget.

## Steps
- [x] Add budgets.toml with a limit per category, in rupees
- [x] report.py: compare each category total with its limit
- [ ] Print "Over budget: food by Rs 1,200" at the end of the report
- [ ] Tests: under, exactly at, and over the limit

## Done when
- ./scripts/check.sh passes
- The three test cases above exist and pass

## Decisions
- 2026-11-12: budgets live in a file, not in code, so users can edit them
```

### tests/test_categorize.py

```python
from expensebuddy.categorize import categorize

def test_swiggy_is_food():
    assert categorize("SWIGGY ORDER 8842") == "food"

def test_unknown_shop_is_other():
    assert categorize("RANDOM STORE 11") == "other"
```

### scripts/setup.sh

```bash
#!/usr/bin/env bash
set -e
pip install -e ".[dev]"   # the app, plus ruff, mypy and pytest
echo "Ready. Try: python -m expensebuddy statements/sample.csv"
```

### scripts/check.sh

This lives in scripts/ because it's a command that runs things, not a test. tests/ holds the test cases; check.sh runs them along with the linter and type checker, in one step the agent and CI both use.

```bash
#!/usr/bin/env bash
# The one command the agent runs before it says "done".
set -e
ruff check .   # style and code rules
mypy src       # type errors
pytest         # every test in tests/
echo "All checks passed"
```

### .claude/settings.json

Permissions say what the agent may do alone, what needs your OK, and what is off-limits. Hooks are wired up here too.

```json
{
  "permissions": {
    "allow": ["Bash(./scripts/*)", "Bash(pytest *)", "Bash(git diff *)"],
    "ask": ["Bash(pip install *)", "Bash(git push *)"],
    "deny": ["Read(.env)", "Edit(statements/**)"]
  },
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [{ "type": "command", "command": ".claude/hooks/format.sh" }]
      }
    ]
  }
}
```

### .claude/hooks/format.sh

A hook is a small script that runs automatically at a set moment. This one tidies the formatting of every file right after the agent edits it, so style never drifts.

```bash
#!/usr/bin/env bash
# Runs after every Edit or Write. The tool call arrives as JSON on stdin.
file=$(jq -r '.tool_input.file_path')
ruff format "$file" --quiet
```

### .claude/skills/add-category/SKILL.md

A skill is a saved how-to for a task you repeat. Each skill gets its own folder; the agent loads it only when the task matches its description.

```markdown
---
name: add-category
description: Use when adding a spending category or shop rule to ExpenseBuddy.
---
# Add a category rule
1. Open src/expensebuddy/categorize.py and find the RULES dict.
2. Add the shop keyword and its category, e.g. "ZOMATO": "food".
3. Add a test in tests/test_categorize.py with a real-looking statement line.
4. Run ./scripts/check.sh and fix anything it reports.
```

### .github/workflows/ci.yml

Runs check.sh on every pull request, so nothing merges until it passes.

```yaml
name: CI
on: [pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: ./scripts/setup.sh
      - run: ./scripts/check.sh
```

### ruff.toml

The linter's settings. The custom message tells the agent how to fix the mistake, not just that it happened.

```toml
line-length = 100

[lint]
select = ["E", "F", "I", "TID"]

[lint.flake8-tidy-imports.banned-api]
"csv".msg = "Only read.py reads CSV files. Use the transactions read.py returns."

[lint.per-file-ignores]
"src/expensebuddy/read.py" = ["TID251"]
```

### .env.example

```bash
# Copy to .env and fill in. Never commit .env.
# Used to email the monthly summary to you.
SMTP_EMAIL=
SMTP_APP_PASSWORD=
```

## Common mistakes

- **One giant instruction file -** It goes stale and the agent can't tell what matters. Keep a short map plus linked docs.
- **Fixing outputs, not the system -** Correcting the same error by hand every week means the harness never improves.
- **Autonomy before checks -** Letting an agent act freely before you can verify its work invites expensive mistakes.
- **Too many tools -** Overlapping tools confuse the agent about which to use.
- **Blaming the model first -** Before switching models, ask what the agent was missing: context, a tool, or a check.

## What happens in one task

The harness files don't call each other like functions. The agent tool loads the rules at the start, the agent reads other files only when the task needs them, and scripts and hooks are what actually run.

As soon as Claude Code starts the session, it loads AGENTS.md (or CLAUDE.md) and your permissions from settings.json, before the agent reads your request or touches any code. So the rules are in place from the very first move.

![What happens in one task, step by step](images/one-task.png)
