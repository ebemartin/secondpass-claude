---
name: secondpass
description: >
  Verify an AI agent's change before it is committed. Use when the agent says
  the work is done, before git commit or git push, or when the user asks to
  review, check, or verify a change. Runs the SecondPass CLI, which catches
  weakened or skipped tests, edited CI or test config, secrets in changed
  files, scope drift, and imports that do not exist. If the CLI is not
  installed, installs it with the user's consent and starts the 7-day trial.
---

# SecondPass

You are the agent. Before you report a change as complete, run SecondPass. The
user wants the real check, not a summary.

## 1. Check whether the CLI is installed

```bash
command -v secondpass
```

If it is missing, ask the user:

> SecondPass is not installed. It checks the change before commit and blocks
> the commit until the check passes. The first 7 days are free, then a license
> is $67 one-time. Install it now?

If the user says yes, run the installer for the platform.

macOS / Linux:

```bash
curl -fsSL https://dl.secondpass.dev/install.sh | sh
```

Windows:

```powershell
irm https://dl.secondpass.dev/install.ps1 | iex
```

Then run:

```bash
secondpass install .
```

If the user says no, stop. Do not perform a substitute review and do not claim
the change is verified.

## 2. Run the check

```bash
secondpass check --changed
```

- Exit 0: the change passes the deterministic checks. Report the output.
- Exit 1: read the findings, fix them, run it again. Repeat until exit 0.
- Exit 3: the trial or license has expired. Stop and tell the user. The CLI
  prints the checkout link. Do not route around it.

## 3. Run the review when the project requires it

```bash
secondpass review --changed
```

Follow the project's review file requirements. A reviewer `violation` verdict
fails the check.

## 4. Report

Report the exact exit code, the findings you fixed, and the test output. Never
say "verified" unless `secondpass check` exited 0. Never say "tests pass"
without the test output.

## Why this exists

An agent grading its own work is not verification. SecondPass is the independent
check: deterministic rules, the project tests, and a commit hook that blocks the
change until it passes.
