# Roadmap, MVP and test strategy

Status: development version implemented; macOS validation remains open. The Python client, `combined` output, both terminals, CLI detection, the ShellPilot name and the Apache-2.0 license are agreed.

## MVP — partly agreed scope

1. A thin Zsh plugin that works through `source` and as an external Oh My Zsh plugin; `ai`, `ai cmd`, `ai fix`, `ai explain`, `ai new`, `ai backend`, `Ctrl+G`.
2. A Python client started on demand, no daemon, with versioned NDJSON and text streaming in the current terminal.
3. Two backends that use local logins: Claude Code stream-json and Codex App Server or `exec --json`, after they pass the tool-blocking tests.
4. Separate cmux and iTerm2 adapters already in the MVP; pane ID, bounded scrollback, metadata from Zsh hooks; explicit degradation when an API is missing.
5. Separate sessions for `(pane, backend)`, without a global `--last`; atomic local storage of IDs and settings only.
6. Context limits and masking, no automatic execution, suggestions only in the editable buffer.
7. Install/uninstall without breaking other hooks and bindings. Detection of installed Codex CLI and Claude Code with diagnostics when missing; these clients are not installed. `ai doctor` remains a helper command.

The agreed MVP scope delivers `combined` terminal output. Separate `stdout` and `stderr` have the status `unavailable` until a source exists that separates them reliably.

## Backlog after the MVP

- Optional, deliberately enabled capture of separate stdout/stderr, with an analysis of the impact on TTY, pipes and interactive programs; it must never be enabled by default.
- Measurement and possible migration of the client to Go/Rust if P95 start-up or Python distribution does not meet the agreed targets.
- Other terminals, selection of a custom scrollback fragment, preview of data before sending, custom redaction patterns.
- An extended command answer format, suggestion history, telemetry only with explicit consent.
- Homebrew packaging and automated macOS tests after minimum versions are set.

## MVP acceptance criteria

| ID | Verifiable condition |
| --- | --- |
| A1 | On macOS, interactive Zsh loads the plugin with OMZ and through `source`; reloading does not duplicate hooks or bindings. |
| A2 | `ai` for Claude and Codex shows the first available delta before the turn ends, without raw JSON; a protocol error has a readable status. |
| A3 | Two panes of one terminal and two backends create four independent mappings; resume after a shell restart reaches the correct session. |
| A4 | `ai fix` uses the last command and exit code from the same shell; with uncertain output it reports missing data. |
| A5 | cmux and iTerm2 read only the calling pane; on access denial or a missing API the client does not read data from another pane. |
| A6 | `ai cmd` and `Ctrl+G` insert a single-line suggestion into ZLE; no Enter is generated; cancel and error keep the previous buffer. |
| A7 | Negative tests show that the called CLI cannot run a shell tool, write a file or use a configured MCP server. A backend that cannot be restricted is rejected. |
| A8 | Typical secrets, URLs with passwords and ANSI/OSC sequences do not appear in the data passed to the mock backend; size limits are enforced. |
| A9 | `Ctrl+C` stops the backend and leaves the pane with a working shell; it does not save a broken session. |
| A10 | Installation needs no extra API key, PTY wrapper or pane; install and uninstall tests keep the existing `.zshrc`. |

Numeric values for time to first delta, RSS and minimum versions remain to be set after a measurement prototype; this document does not pretend they are met.

## Test strategy

- **Protocol parsers:** recorded, anonymized NDJSON fixtures from both client versions; deltas, final result, interruption, error, unknown event, tool event, split input, invalid JSON, EOF without `done`.
- **Zsh plugin:** tests in interactive Zsh with a pseudo-terminal used only by the test runner, without changing the product architecture; `preexec`/`precmd`, status, `Ctrl+G` conflict, emacs/vi keymap, `print -z`, buffer preservation and idempotency.
- **Adapters:** a mock cmux Socket API and a mock iTerm2 Python API for limits, errors, pane identity, missing permissions and scrollback after overflow; a specific test of a wrong cmux surface-ID parameter name and of no fallback to an active foreign window.
- **Security:** a substituted agent process records the exact prompt after filtering; tests for secrets and control sequences. Live tests of both CLIs check for no tool calls and no side effects in a temp dir, with user/MCP settings that try to restore them.
- **Sessions:** process restart, two panes, two backends, `ai new`, a corrupted state file, concurrent calls and interruption during a write.
- **macOS integration:** latest supported cmux/iTerm2 and both CPU architectures, manual scenarios for SSH, a full-screen program, cleared scrollback and different prompt themes. The version matrix is created after the minimums are approved.
- **Performance:** measure median/P95 client start-up time, time to first delta, context read, peak RSS and installation size. Separate local latency from model response time.

## Order of work after approval

1. Feasibility trials: tool restriction in both CLIs, pane identity, output read, ZLE behavior. Results can change the ADR.
2. NDJSON contract and parsers for both backends with fixtures.
3. Adapters and context with redaction.
4. Session state and client commands.
5. Zsh plugin, installation and integration.
6. macOS tests, measurements, release documentation.
