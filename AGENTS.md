# Guidelines for contributors and agents

The MVP implementation was started at the owner's explicit request. [SPECIFICATION.md](SPECIFICATION.md), [ARCHITECTURE.md](ARCHITECTURE.md) and [ROADMAP.md](ROADMAP.md) describe the goals and constraints. User instructions in a conversation take precedence over this document.

## Fixed product assumptions

- macOS + interactive Zsh; Oh My Zsh is optional; cmux and iTerm2 are separate adapters.
- No PTY wrapper, no extra panes, no extra API keys and no automatic command execution.
- Use JSON events to communicate with the CLIs; do not parse a text UI or rendered terminal stdout as the agent protocol.
- Model commands go only into the editable ZLE buffer. Do not use `eval`, `accept-line` or terminal-sent Enter.
- Do not promise separate stdout/stderr if the source provides only a combined screen.
- Tool restrictions and context masking need negative tests; a prompt alone is not a security control.

## Working in the repository

- Record decisions that require an architecture choice in `docs/adr`, with a status and rationale.
- Verify changeable CLI and API details in the source documentation; record the date of the check.
- Add tests for real protocol and integration boundaries, not for the mere presence of files.
- Write documentation, code comments and commit messages in English.
- Publication on GitHub was authorized by the owner; the Apache-2.0 license and the ShellPilot name were chosen. Do not copy user credentials.
