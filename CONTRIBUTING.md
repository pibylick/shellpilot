# Contributing to ShellPilot

Thank you for your interest in ShellPilot. Bug reports, macOS test reports, documentation fixes and pull requests are welcome.

## Most useful right now

ShellPilot is in alpha and has not yet been validated end-to-end on real macOS. The most valuable contribution is a test report from **iTerm2** or **cmux** on macOS with **Claude Code** or **Codex CLI**. Use the "macOS test report" issue template and include the output of `ai doctor` and the versions of macOS, Zsh, the terminal and the agent CLI.

## Development setup

```zsh
git clone https://github.com/pibylick/shellpilot.git
cd shellpilot
python3 -m venv .venv
.venv/bin/pip install -e .
python3 -m unittest discover -s tests -v
```

The plugin tests need `zsh` on `PATH`. The test suite uses fake cmux, Claude Code and Codex CLI processes, so it does not call any model.

## Rules for changes

Read [AGENTS.md](AGENTS.md) before you change behavior. In short:

- No PTY wrapper, no extra panes, no extra API keys, and no automatic command execution.
- Commands from the model go only into the editable ZLE buffer. Do not use `eval`, `accept-line` or terminal-sent Enter.
- Talk to the agent CLIs through their JSON event streams only.
- Tool restrictions and context masking need negative tests.
- Record architecture decisions in [docs/adr](docs/adr).
- Write documentation, code comments and commit messages in English.

## Pull requests

1. Create a branch from `main`.
2. Add or update tests for the behavior you change.
3. Run the full test suite and make sure it passes.
4. Describe what changed and how you tested it.

## Privacy

Do not paste API keys, tokens, credentials or private terminal output into issues or pull requests. Replace them with placeholder values.

By contributing, you agree that your contributions are licensed under the [Apache License 2.0](LICENSE).
