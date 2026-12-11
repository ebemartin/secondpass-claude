# Privacy

This plugin and skill do not collect telemetry, do not create an account, and
do not upload source code.

The skill runs in the user's Claude Code session. It reads the repository the
user is working in and runs commands the user or the agent invokes. The
SecondPass CLI runs locally. License activation sends the activation code to
`api.secondpass.dev`; the CLI stores the signed license on the user's machine.
No file contents, paths, or project data are sent.

The plugin repository itself is a static set of Markdown and JSON files. There
is no server component in this repository.

If you have a privacy question, email hello@secondpass.dev.
