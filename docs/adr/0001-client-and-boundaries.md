# ADR 0001: Plugin boundaries and client choice

Status: **partly accepted** — Python and `combined` for the MVP are agreed; the rest of the architecture remains a proposal.
Date: 2026-11-26

## Context

ShellPilot must work in Zsh without changing the terminal and without a PTY wrapper. The iTerm2 integration has an official Python library; cmux has a CLI and a Unix socket. Both backends provide structured JSON events, but they differ in sessions and permissions.

## Proposal

A thin Zsh plugin collects shell metadata and edits ZLE. A separate Python client is responsible for both terminal adapters, both backends, redaction and session state. Internal communication is versioned NDJSON. There is no daemon.

The Codex App Server is the preferred path if a test confirms full tool blocking with the existing local login; `codex exec --json` is the comparison variant. Claude Code uses `stream-json`. A release must not claim separate stdout/stderr based on scrollback.

## Alternatives

- Go or Rust as the main client reduce installation dependencies and start-up time, but need a Python bridge to the official iTerm2 API or maintenance of a custom protocol implementation.
- TypeScript makes event handling easier, but needs a runtime and also an iTerm2 bridge.
- A PTY wrapper would give a fuller output record, but violates a core product requirement.

## Consequences and conditions for change

Python needs a controlled installation method and latency measurement. If P95 or distribution turns out to be unacceptable, we return to the language choice. If no Codex CLI configuration can guarantee the absence of autonomous tools, the backend stays disabled until this is solved. The MVP scope for separate streams is agreed: `combined` with explicit unavailability of stdout/stderr. Any capture of separate streams needs a separate decision and ADR.
