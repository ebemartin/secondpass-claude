# SecondPass for Claude Code

A free Claude Code plugin and skill that gives the agent a verification
checklist before it says the work is done. It checks the diff for weakened or
skipped tests, edited CI or test config, secrets in changed files, scope drift,
and imports that do not exist. When the SecondPass CLI is installed, the skill
runs `secondpass check --changed`, relays the real exit code, and stops when the
check fails.

The plugin is the free integration. The verification engine is the proprietary
SecondPass CLI. The first 7 days of the CLI are free; a license is $67 one-time
for SecondPass 27.

## Install in Claude Code

```text
/plugin marketplace add ebemartin/secondpass-claude
/plugin install secondpass@secondpass-claude
```

## Install with the skills CLI

```bash
npx skills add ebemartin/secondpass-claude
```

## Install the CLI

macOS / Linux:

```bash
curl -fsSL https://dl.secondpass.dev/install.sh | sh
```

Windows:

```powershell
irm https://dl.secondpass.dev/install.ps1 | iex
```

Then, in the repository:

```bash
secondpass install .
```

The CLI install adds the blocking hook, the rules file, and the reviewer. The
plugin does not install a hook by itself; it gives Claude the verification
workflow and runs the CLI when the CLI is present.

## What the skill does

- Runs when Claude is about to say the task is done or before `git commit`.
- Checks the failure modes above.
- Runs `secondpass check --changed` when the CLI is installed.
- If the CLI is missing, asks before installing it and starts the 7-day trial.
- Reports the exact exit code, findings, and test output. It never says
  "verified" without the check.

## The demo

The agent changed the assertion instead of fixing the code:

```text
FAIL · 1 changed file(s) · 13 checks
HIGH sp3 math.test.js:6
     Assertion weakened
     Removed: assert.equal(add(1, 2), 3);
     Added:   assert.ok(add(1, 2));
FAIL test-integrity   1 test change(s) need review.
PASS tests            npm test passed.
```

The suite is green. The assertion no longer checks the result. SecondPass
blocks the commit until the test proves the behavior again.

## What this plugin does not do

- It does not include the proprietary rule pack, the CLI source, or the
  evaluation logic.
- It does not collect telemetry.
- It does not upload code. The CLI runs locally; license activation sends only
  the activation code.
- It does not claim commit blocking unless the CLI hook is installed.

## Links

- Site: https://secondpass.dev
- Free skills: https://secondpass.dev/skills
- License: https://buy.polar.sh/polar_cl_UUfJy06f4WOe33nNXrnGm4BEiAgPYhkK4ZBe21IdXqS (30% off for the first 50 buyers)
- Issues: https://github.com/ebemartin/secondpass-claude/issues

## License

The plugin and skill in this repository are MIT licensed. The SecondPass CLI is
proprietary and is not included in this repository. See `LICENSE`.
