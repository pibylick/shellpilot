# ShellPilot — AI assistant for Zsh in iTerm2 and cmux (Claude Code & Codex CLI)

[![Tests](https://github.com/pibylick/shellpilot/actions/workflows/tests.yml/badge.svg)](https://github.com/pibylick/shellpilot/actions/workflows/tests.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
![Platform: macOS](https://img.shields.io/badge/platform-macOS-lightgrey.svg)
![Shell: Zsh](https://img.shields.io/badge/shell-zsh-green.svg)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)

**ShellPilot is a lightweight Zsh plugin that brings an AI terminal assistant into the shell you already use.** Ask questions about your terminal pane, explain errors, fix the last failed command, or turn plain English into a shell command — right in [iTerm2](https://iterm2.com/) or [cmux](https://cmux.com/) on macOS. It works with **Claude Code** and **OpenAI Codex CLI** using your existing local login: **no extra API keys, no PTY wrapper, no extra panes**.

Suggested commands go into the editable Zsh line editor (ZLE) buffer. **ShellPilot never runs a command for you** — you review it and press Enter.

> **Status: alpha.** The code and test suite run on Linux with fake cmux, Claude Code and Codex CLI clients. End-to-end validation in real iTerm2 and cmux on macOS is still pending. Feedback and test reports are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Features

- 💬 **Ask about your terminal** — `ai <question>` streams an answer with the context of the current pane (scrollback, last command, exit code, working directory).
- 🛠️ **Fix failed commands** — `ai fix` explains the last non-zero exit and can suggest a corrected command.
- 📖 **Explain output** — `ai explain` describes the result of the last command.
- ⌨️ **Natural language to shell command** — `ai cmd <description>` or press **Ctrl+G** on text in the prompt to get one editable command.
- 🔀 **Two AI backends** — switch between Claude Code and Codex CLI per pane; each pane and backend keeps its own session.
- 🔒 **Safe by design** — the agent runs with tools disabled, cannot execute commands, and context is sanitized (ANSI/OSC stripped, common secrets masked, size limits) before it leaves your machine.
- 🪶 **Lightweight** — a thin Zsh plugin plus a small Python client with no runtime dependencies (the `iterm2` package is optional). Works with or without Oh My Zsh.

## How it works

```text
Zsh plugin (ai, Ctrl+G widget, preexec/precmd hooks)
  └─ shellpilot client (Python, one process per request, NDJSON)
       ├─ terminal adapter: cmux (CLI/socket) or iTerm2 (Python API)
       ├─ context: sanitize, mask secrets, apply size limits
       ├─ backend: Claude Code (stream-json) or Codex CLI (exec --json)
       └─ per-pane, per-backend session store
           ↓
       streamed text in the terminal / command candidate in ZLE
```

ShellPilot talks to the agents only through their structured JSON event streams. It never parses a terminal UI as a protocol. See [ARCHITECTURE.md](ARCHITECTURE.md) for details.

## Commands

| Command | What it does |
| --- | --- |
| `ai <question>` | Ask a question with the current pane as context; the answer streams in the terminal. |
| `ai cmd <description>` | Generate one shell command and put it in the next prompt for editing. |
| `ai fix` | Explain the last failed command and suggest a fix. |
| `ai explain` | Explain the result of the last command. |
| `ai new` | Start a new session of the selected backend for this pane. |
| `ai backend codex\|claude` | Select the AI backend for this pane. |
| `ai help` (also `ai -h`, `ai --help` or plain `ai`) | Show help for commands, the shortcut and the execution rules. |
| `ai doctor` | Check installed clients and terminal detection (no model request). |
| `Ctrl+G` | Replace the text in the ZLE buffer with a suggested command. |

The agent starts only when you call `ai` or press `Ctrl+G`. Shell hooks record the last command and exit code, but they never start an agent session.

## Requirements

- macOS with an interactive **Zsh** session.
- **iTerm2** (enable the Python API) or **cmux** (allow local socket access for processes started in cmux).
- **Python 3.10+**.
- **Claude Code** (`claude`) or **Codex CLI** (`codex`) installed, logged in, and on your `PATH`. ShellPilot does not install these clients.

## Installation

Install from a local checkout:

```zsh
git clone https://github.com/pibylick/shellpilot.git
cd shellpilot
python3 -m venv .venv
.venv/bin/pip install -e '.[iterm2]'
export SHELLPILOT_BIN="$PWD/.venv/bin/shellpilot"
source "$PWD/shellpilot.plugin.zsh"
ai doctor
```

For cmux only, `.venv/bin/pip install -e .` is enough; the `iterm2` package is required only for the iTerm2 adapter.

To load the plugin in every Zsh session, add these lines to `~/.zshrc`:

```zsh
export SHELLPILOT_BIN="/absolute/path/to/shellpilot/.venv/bin/shellpilot"
source "/absolute/path/to/shellpilot/shellpilot.plugin.zsh"
```

### Oh My Zsh

Symlink the checkout into your custom plugins directory and add `shellpilot` to the `plugins` list before Oh My Zsh loads:

```zsh
ln -s /absolute/path/to/shellpilot "$ZSH_CUSTOM/plugins/shellpilot"
# in ~/.zshrc
export SHELLPILOT_BIN="/absolute/path/to/shellpilot/.venv/bin/shellpilot"
plugins=(... shellpilot)
```

In both cases `SHELLPILOT_BIN` must point to the script in the Python virtual environment you created.

## Usage

```zsh
ai why is this build failing?
ai cmd find all files larger than 100 MB in my home directory
ai fix
ai explain
ai backend claude
ai new
```

Codex CLI is the default backend for a new pane. Use `ai backend claude` to switch. `ai new` drops the saved session ID of the current backend in the current pane; it does not delete the client's own history.

## Security and privacy

- **No automatic execution.** Commands go only into the editable ZLE buffer. ShellPilot does not use `eval`, `zle accept-line` or terminal "send text" to run commands.
- **Tools disabled.** Claude Code runs with `--tools ""`, MCP tools disallowed and user settings ignored. Codex CLI runs with a read-only sandbox, `approval_policy="never"`, no MCP servers and the shell tool disabled. If a backend still reports a tool event, ShellPilot aborts the turn. A system prompt alone is not treated as a security control; negative tests cover this.
- **Context on demand only.** Terminal context is read only after you call `ai`. ShellPilot stores only session IDs, the selected backend and settings, with owner-only permissions. Prompts and scrollback are not logged.
- **Sanitized context.** ANSI/OSC and control characters are stripped, size limits are applied, and common token, key and credential-URL patterns are masked.
- **Known limits.** Secret masking is pattern-based and cannot detect every format. Terminal scrollback is a combined view of output, so the last command's output is marked `combined`; separate stdout and stderr are not recovered.

Report vulnerabilities as described in [SECURITY.md](SECURITY.md).

## Current limitations

- Not yet validated end-to-end in real iTerm2 and cmux on macOS. Minimum versions of macOS and the agent clients are still to be determined.
- `codex exec --json` events are printed as they arrive; streaming can be less smooth than Claude Code text deltas.
- Only macOS, Zsh, iTerm2 and cmux are in scope for the MVP.

See [ROADMAP.md](ROADMAP.md) for acceptance criteria and the backlog.

## Development

```zsh
python3 -m unittest discover -s tests -v
```

The plugin tests need `zsh` on `PATH`. Documentation:

- [SPECIFICATION.md](SPECIFICATION.md) — behavior, internal NDJSON contract, security requirements.
- [ARCHITECTURE.md](ARCHITECTURE.md) — protocols, risks, language choice, comparison with similar projects.
- [ROADMAP.md](ROADMAP.md) — MVP scope, acceptance criteria, test strategy.
- [docs/adr](docs/adr) — architecture decision records.

## Related projects

ShellPilot was designed after a review of similar tools such as [claude-shell](https://github.com/myk-org/claude-shell), [codex-shell-assistant](https://github.com/powowbox/codex-shell-assistant), [nsh](https://github.com/fluffypony/nsh) and [shell-ai](https://github.com/Deltik/shell-ai). Its focus is per-pane context in iTerm2 and cmux, two local agent backends, and no PTY wrapper. See the comparison in [ARCHITECTURE.md](ARCHITECTURE.md#comparison-with-existing-projects).

## License

[Apache License 2.0](LICENSE).

ShellPilot is an independent project. It is not affiliated with or endorsed by Anthropic, OpenAI, iTerm2 or cmux. Claude Code and Codex are trademarks of their respective owners.
