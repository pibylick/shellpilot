# Security policy

ShellPilot sends terminal context to a local AI agent CLI, so security issues matter. Examples:

- The agent can run a command, use a tool, write a file or call an MCP server.
- A suggested command is executed without the user pressing Enter.
- Context from a different terminal pane is read or sent.
- Secret masking or ANSI/OSC sanitization can be bypassed in a way that is not documented as a known limitation.

## Reporting a vulnerability

Do not open a public issue for a vulnerability. Use GitHub private vulnerability reporting:
[Report a vulnerability](https://github.com/pibylick/shellpilot/security/advisories/new).

Include the ShellPilot commit, macOS, terminal and agent CLI versions, steps to reproduce, and the impact. Do not include real secrets.

## Supported versions

ShellPilot is in alpha. Only the latest commit on `main` receives security fixes.

## Known limitations

Secret masking is pattern-based and cannot detect every secret format. Review [README.md](README.md#security-and-privacy) for the documented limits.
