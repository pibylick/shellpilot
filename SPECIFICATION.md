# Functional and technical specification

Sources reviewed: 2026-11-26. Status: MVP implementation started with the owner's approval; the Python client, `combined` output, both terminals, CLI detection and the ShellPilot name are agreed. License: Apache-2.0.

## 1. Goal and scope

A macOS user working in interactive Zsh can ask for an explanation or a command without leaving the current cmux or iTerm2 pane. ShellPilot uses the authentication of the existing local clients. It does not ship its own terminal emulator, does not wrap the session in a PTY, does not open an extra pane, does not ask for an API key, and does not execute model suggestions.

Initial release: macOS, Zsh, **both cmux and iTerm2**. Oh My Zsh is optional; the Zsh script must work after `source` without OMZ. Other shells and terminals are out of MVP scope. ShellPilot detects the local CLIs and gives diagnostics when they are missing; it does not install Codex CLI or Claude Code.

## 2. Glossary and context sources

`panel_key` is a stable identifier of the active terminal surface: the surface ID for cmux, the `session_id` for iTerm2. The key has an adapter prefix. When it cannot be confirmed, an operation that needs pane context fails; data is never read from another pane.

`last_command` and `exit_code` come from Zsh hooks (`preexec`, `precmd`) in the same shell. `cwd` comes from the current Zsh process. `scrollback` is a bounded sample of screen text from the terminal adapter. `output` is the slice of the last command's result if the adapter can determine its boundaries; otherwise its status is `unavailable`. Screen text has `stream: combined` because it does not keep the identity of stdout/stderr. The `stdout`/`stderr` fields can have a value only with a confirmed source of separated streams; otherwise they are `null`, never guessed.

Limit configuration (proposal): max. 200 lines and 32 KiB of scrollback, 16 KiB of last-command output, trimmed from the oldest data; limits apply after secret redaction and removal of control sequences. Empty or unavailable data must be marked explicitly in the request.

## 3. Behavior

The agent starts only on a deliberate call of `ai` or the `Ctrl+G` widget. Zsh hooks collect metadata about the last command but do not start an agent session. `Ctrl+G` only generates a command; other tasks use the `ai` commands.

| Case | Expected result |
| --- | --- |
| `ai <question>` | The answer text streams in the same terminal; pane context is attached after filtering. No question shows help. |
| `ai cmd <description>` | One command suggestion, without Markdown and without a trailing Enter, placed in the editable ZLE buffer. Multi-line or ambiguous answers cause an explicit error or require manual choice; they are not executed. |
| `ai fix` | If the last exit code is non-zero, an explanation of the error and an optional command suggestion. If there is no reliable last command or result, a diagnostic message without guessing. |
| `ai explain` | An explanation of the last result with a context-quality indicator; does not change the buffer. |
| `ai new` | Removes the local link between the selected backend session and the current pane; does not delete the agent client's history. |
| `ai backend ...` | Changes the backend of the current pane. Each backend keeps its own session ID; switching does not mix histories. |
| `ai`, `ai help`, `ai -h`, `ai --help` | Shows local help with descriptions of the commands and shortcut; does not start the agent. |
| `ai doctor` | Checks local clients and terminal detection without a model request. |
| `Ctrl+G` | In interactive ZLE uses the current buffer as the description and keeps it on cancel or error; on success inserts the suggestion without `accept-line`. |

`ai cmd` called as a regular Zsh command no longer has an active ZLE buffer. Proposal: when done, return the suggestion with `print -z` so that it appears in the next prompt; the `Ctrl+G` widget inserts directly into `BUFFER`. Both paths must be verified in interactive Zsh. Do not use `eval` or `zle accept-line`, do not append a newline to the injected buffer, and do not call terminal `send_text` to run commands.

Streaming means incremental display of the answer from JSON events, with `Ctrl+C` interruption, without rendering raw JSON or tool events. When the backend fails or the session is incomplete, the interface shows a status and does not save a broken session ID.

## 4. Internal contract (proposal)

The plugin calls an independent `shellpilot` client. The backend communicates only through JSON events. The client's default output is NDJSON: `text_delta`, `command_candidate`, `session`, `backend`, `doctor`, `error`, `done`. Every record has `schema_version: 1`, `request_id` and `type`; `done` contains `ok` and the completion reason, also on error. Zsh uses the presentation modes `--format text` and `--format candidate` to pass plain text to the terminal or a validated single-line command to ZLE. These modes do not parse the agents' text UI. The process stderr is used only for client diagnostics.

The context passed to the backend has the fields `panel_key`, `cwd`, `last_command`, `exit_code`, `scrollback`, `last_output`, `stdout`, `stderr`, `availability`, and data ranges/sources. Text fields are untrusted data. Secrets are masked before the request is built; the user gets a warning when the filter may have missed sensitive material. Pattern-based masking alone does not guarantee detection of all secrets.

## 5. Security and privacy

- The ban on agent execution is a property of the launch configuration, not of the prompt. For Claude Code, restrict built-in tools (`--tools ""`) and exclude MCP; for Codex, confirm on the supported version that tools are effectively disabled and the mode is read-only, or refuse to start. User settings must not restore tools.
- Context is collected only after a deliberate `ai` call; full output is not recorded continuously. Only session IDs, the backend and settings are persisted locally, with owner-only permissions. Prompts and scrollback do not go to ShellPilot logs.
- Pre-send filter: removal of ANSI/OSC and control characters, size limits, masking of token/key patterns and URLs with credentials, optional exclusion of all context. Prompt injection in command output is treated as data; it cannot change client permissions.
- `Ctrl+C` ends the client and the child backend process. The session ID is saved atomically only after a valid protocol response is confirmed.
- No "zero leak" promise: a secret in a non-standard format can bypass masking. A test with sample secrets and an explicit description of this limitation in the release README are required.

## 6. Open decisions

Agreed: the MVP uses `combined` and explicit `null` for separated streams. Without a PTY wrapper or interference with command execution, separate stdout/stderr cannot be recovered from the scrollback of an arbitrary session.

Also agreed: both terminals from the first release, local CLI detection only, and the ShellPilot name (`shellpilot` as the repository name).

1. Minimum macOS/Zsh/client versions: to be set after trials on real macOS.
2. Further development of the NDJSON contract and the `Ctrl+G` collision policy: to be refined before a stable release.

## 7. Sources

- [Claude Code CLI](https://code.claude.com/docs/en/cli-reference), [programmatic streaming](https://code.claude.com/docs/en/headless).
- [Codex CLI](https://developers.openai.com/codex/cli/reference), [Codex App Server](https://developers.openai.com/codex/app-server).
- [cmux CLI and Socket API](https://cmux.com/docs/api).
- [iTerm2 Python API Session](https://iterm2.com/python-api/session.html), [Shell Integration](https://iterm2.com/documentation-shell-integration.html).
- [Zsh Line Editor](https://zsh.sourceforge.io/Doc/Release/Zsh-Line-Editor.html), [Zsh hook functions](https://zsh.sourceforge.io/Doc/Release/Functions.html), [Oh My Zsh external plugins](https://github.com/ohmyzsh/ohmyzsh/wiki/External-plugins).
