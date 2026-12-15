# Architecture and technical analysis

Sources as of: 2026-11-26. Python for the MVP and the `combined` scope accepted on 2026-11-26; other decisions still need agreement.

## Flow

```text
Zsh / OMZ (ai, ZLE widget, preexec/precmd)
  ├─ pane identifier + last command + exit code + cwd
  └─ shellpilot client (separate process, NDJSON)
       ├─ redaction / limits / context normalization
       ├─ cmux adapter (CLI or Socket API)
       ├─ iTerm2 adapter (small Python API bridge)
       ├─ session registry per pane and backend
       ├─ Claude Code adapter (stream-json)
       └─ Codex adapter (app-server or exec --json)
           ↓
       text_delta to the terminal / command_candidate to ZLE
```

The Zsh plugin is thin: it handles hooks, pane selection, the client call and buffer editing. The client is responsible for protocols, state, filtering and errors. No daemon in the MVP. Session IDs are keyed by the pair `(adapter:panel_id, backend)`, with a separate selected-backend value per pane. The ID life cycle after a pane is closed or restored must be checked to avoid accidentally resuming someone else's session.

## What the interfaces confirm

| Area | Confirmed capability | Limitation / conclusion for the project |
| --- | --- | --- |
| Claude Code | `claude -p --input-format stream-json --output-format stream-json --verbose`, deltas with `--include-partial-messages`; `--resume <id>`; `--tools ""` restricts built-in tools. [CLI](https://code.claude.com/docs/en/cli-reference), [streaming](https://code.claude.com/docs/en/headless) | The event type and `result` must be parsed; text must not be cut out of the TUI. `--tools` does not block MCP itself, so MCP must be cut off and covered by a negative test. Do not assume that every stdout line is a text delta. |
| Codex CLI | `codex exec --json` emits JSONL, `codex exec resume <id>` resumes a session. [CLI](https://developers.openai.com/codex/cli/reference) | `exec` starts a new process per turn. `--json` describes events but does not guarantee incremental tokens in every release. `resume --last` is not suitable for pane isolation. Tool configuration needs a version test. |
| Codex App Server | Bidirectional JSON-RPC/JSONL protocol: `initialize` → `initialized` → `thread/start`/`thread/resume` → `turn/start`, events `item/agentMessage/delta`, `turn/completed`. [Documentation](https://developers.openai.com/codex/app-server) | Best path for streaming and sessions. The client must handle server requests and explicitly refuse tool execution; it must be verified that strictly no side effects can be ensured with the available configuration. |
| cmux | CLI and a local Unix socket with JSON `method`/`params`, `--json`, surface ID from `CMUX_SURFACE_ID`; `read-screen` / `surface.read_text` are also described in the cmux repository. [API](https://cmux.com/docs/api), [CLI contract](https://github.com/manaflow-ai/cmux/blob/main/docs/cli-contract.md) | The socket can be disabled or limited to cmux child processes. Read only the assigned surface. A screen dump does not separate stdout/stderr. Cases were documented where an incorrect target parameter read the active surface: a test of the correct pane and refusal on uncertain addressing are required. [cmux issue](https://github.com/manaflow-ai/cmux/issues/12937) |
| iTerm2 | Python API: `session_id`, `async_get_line_info`, `async_get_contents`, `async_get_screen_contents`; a transaction is recommended for a consistent history read. [Session](https://iterm2.com/python-api/session.html) | The API requires enabled access/consent. Shell Integration helps track commands and CWD but does not guarantee stream separation. The adapter does not use `async_send_text` for commands. |
| Zsh / OMZ | `zle -N`, `bindkey`, `BUFFER`/`LBUFFER`, `print -z`; `preexec`/`precmd`; an external OMZ plugin can load from the custom directory. [ZLE](https://zsh.sourceforge.io/Doc/Release/Zsh-Line-Editor.html), [functions](https://zsh.sourceforge.io/Doc/Release/Functions.html), [OMZ](https://github.com/ohmyzsh/ohmyzsh/wiki/External-plugins) | Hooks must be added without overwriting existing ones. `precmd` must capture `$?` before anything else; the widget must keep the buffer on error and work in emacs/vi keymaps. The `Ctrl+G` shortcut can collide with a local binding. |

## Client language choice

| Language | Latency and distribution | JSON stream and maintenance | Assessment |
| --- | --- | --- | --- |
| Python | Interpreter start-up and `venv` add cost and installation steps; on macOS the interpreter may need separate delivery. | Standard `asyncio`/`json`, official iTerm2 package; one language for both adapters. | **Agreed MVP choice**: simplifies checking difficult integrations, no cross-language bridge. |
| Go | Low start-up cost, one binary per architecture. | Simple NDJSON and processes; iTerm2 needs a Python bridge or its own implementation of the protocol. | Good alternative once the contract is stable. |
| Rust | Low start-up cost, one artifact, memory control. | Solid libraries, more effort; iTerm2 still needs a bridge. | Sensible with a hard goal of single-file distribution. |
| TypeScript | The Node runtime and packages increase installation size; start-up cost depends on packaging. | Convenient events and JSON, but iTerm2 needs a Python bridge. | Good for a TS team, weaker for a light macOS install. |

Response latency is usually dominated by agent start-up and the network; this is a hypothesis to measure, not a benchmark result. Before release we measure median/P95 client start-up, time to first delta, RSS, adapter time, and behavior after resume on Intel and Apple Silicon. Python for the MVP is accepted; measurements can justify a change in a later ADR.

## Protocol and sessions

1. Zsh resolves `panel_key` and collects local metadata. If there is no unambiguous pane, `ai fix`/`explain` do not blindly read the active window.
2. The adapter reads a bounded text slice and marks its source and availability. The redactor removes control sequences, trims and masks secrets. It does not save raw output to disk.
3. The backend receives only explicitly built data. The parser checks the event schema and passes only answer text to the renderer; lines with unknown events are ignored or reported as a protocol error.
4. `command_candidate` is untrusted text. The client removes Markdown fences, rejects multi-line text, control characters and oversize values; Zsh inserts it for editing, never for execution.
5. The session is saved after successful completion. `ai new` removes only the mapping for the selected backend and pane. A missing session causes a new one to be created, not a resume of the "last global" one.

Codex choice: prefer the App Server once tool blocking and compatibility with the local `codex login` are confirmed; `exec --json` remains the operationally simpler variant and the comparison path. We do not propose importing tokens or configuring separate OAuth, because the goal assumes the existing local login. Every fallback must pass the same no-tool-execution test.

## Risks and feasibility gates

**Separate stdout/stderr.** The terminal renders a combined stream; Zsh hooks know the command text and status, but not the original file descriptors of the child process. Capturing through redirection, `tee`, a coprocess or a PTY changes the behavior of commands, TTY and pipes. The agreed MVP scope reports `combined`, and the separate-stream fields stay `null` without a reliable source.

**No autonomous execution.** A read-only sandbox by itself does not mean "no execution" and may not protect secrets in a readable directory. For every supported client release we test a tool-call attempt and its refusal or impossibility. If this cannot be shown, the backend stays unavailable. We do not rely only on model instructions.

**Last-output boundaries.** Scrollback can be cleared, overwritten, come from a full-screen program or a command over SSH. The adapter returns `unavailable` instead of pretending to have a complete record.

**Subscriptions and terms.** ShellPilot calls the user's unmodified local CLIs; plan, limit and login compliance must be checked at release. It does not read credential files. [Claude Code legal](https://code.claude.com/docs/en/legal-and-compliance), [Codex as a platform](https://developers.openai.com/blog/codex-as-a-platform).

## Comparison with existing projects

| Project | What it confirms / what we can learn | Difference from ShellPilot |
| --- | --- | --- |
| [myk-org/claude-shell](https://github.com/myk-org/claude-shell) | OMZ plugin and ZLE widgets, optional Kitty scrollback. | One backend, scrollback features tied to Kitty; ShellPilot targets cmux/iTerm2 and an explicit JSON stream. |
| [powowbox/codex-shell-assistant](https://github.com/powowbox/codex-shell-assistant) | Zsh without mandatory OMZ, Codex with the existing login, iTerm2 Python API and an editable command. A particularly useful model for pane-identity checks and installer tests. | Mainly Codex + iTerm2; ShellPilot targets two backends, cmux and per-pane sessions. |
| [fluffypony/nsh](https://github.com/fluffypony/nsh) | Rich context and history with local state. | Uses a PTY wrapper and separate infrastructure, which conflict with the lightweight-plugin goal. |
| [Deltik/shell-ai](https://github.com/Deltik/shell-ai) | Rust CLI, streaming, shell integrations and both local CLIs; shows that tool blocking needs explicit flags. | Broader multi-provider product; ShellPilot focuses on pane context and independent sessions. |

Using ideas does not mean copying code. Licenses and the scope of any borrowing must be checked before implementation.
