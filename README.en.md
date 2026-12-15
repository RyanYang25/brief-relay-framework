# BRIEF Relay Framework (BRF)

A **cross-agent, cross-platform, portable** method for relaying project context. Its core is a single BRIEF that acts as both the **entry point and the evolution engine** of a project. Combined with `@context` contract headers, it makes the "who-produces / who-consumes / what's-next" relationship explicit—so any new AI agent (WorkBuddy / Trae / Qoderwork / etc.) can pick up the project folder and take over with zero cost.

## Why this exists

- Agent platforms are switched frequently; their built-in memory doesn't interoperate.
- When a conversation is interrupted, the agent can't act on its own—context is easily lost.
- Project knowledge scattered in chats is hard to retain and reuse.

## Core mechanisms

1. **BRIEF = entry point + evolution engine**: lets a new agent onboard fast, and keeps evolving as the project progresses.
2. **`@context` contract headers**: each context file declares its role / maintainer / reader / update trigger / upstream / downstream relay.
3. **Session Resume Protocol**: whenever an agent re-takes the project, it first reads BRIEF + current, compares timestamps, then reconciles.
4. **Incremental checkpoint discipline**: write to files the moment a step finishes; worst case on interruption is losing only the last in-flight step.

## Files

| File | Description |
|------|-------------|
| `简报接力.md` | Full method specification (Chinese, current version) |
| `Brief-Relay-Framework.md` | Full method specification (English, current, synced with Chinese) |
| `template/` | Copy-paste ready starter files (Chinese) |
| `template/使用说明.md` | How to use the template (Chinese) |
| `template/en/` | English starter files (kept in sync with the Chinese template) |
| `template/en/README.md` | How to use the English template |
| `README.md` | This README's Chinese version |
| `CONTRIBUTING.md` | Contribution guide |
| `LICENSE` | MIT License |

> The specification is available in **both Chinese and English** (current version: v1.21, which also carries the v1.14–v1.20 content — v1.14 was never released separately and ships together with v1.15): `简报接力.md` (Chinese) / `Brief-Relay-Framework.md` (English). Chinese is authoritative; the English spec is kept in sync. Earlier versions are preserved via [git tags](https://github.com/RyanYang25/brief-relay-framework/tags). v1.19 allows verified switching while preventing silent drift: 23.4.1 requires four takeover checks (project identity / freshness / write authority / task state), a baseline comparison again before writing, and conflict handling that never picks a winner by file name, modification time or last writer — a target is not written while overwrite risk remains; 19.3 single-writer becomes a duty transferable per shared file and write interval; the unreadable-file branch now locates an authorized replica and verifies it before affected writes resume. v1.18 enhances two existing chapters from a read-only application review of 7 active projects: 25.4 gains a review order (matching dates can both be stale — find the latest state-change evidence, then ask what happened / what was only planned / whether the journal changed state; maintenance never refreshes business dates, missing evidence goes to UNKNOWN), and 26.3 gains path checks (a failed declared journal_dir is reported, never silently substituted; dual current.md layouts are reported as ambiguous, not resolved by modification time); the entry templates gain a current-status writing hint. v1.17 added "XXVII. Optional Check Layer, Post-release Reconciliation & Relay Acceptance" (optional read-only checks, five-source post-release reconciliation, takeover decision graph + blank-session acceptance). The full per-version history lives in the spec's version note and the git tags.

Chapter XXIX (v1.21) covers goal alignment and outcome verification. Before starting, picture the plan fully executed and ask whether the user would still meet the original problem; choose evidence by stage (a sample difference is not a decision, a reproduction under stated conditions does not generalize, an export is not readable output, a passing main path does not prove untested deployment or sync); report a partial pass as partial, and after two unsuccessful fixes under one hypothesis change the evidence and replay the failing sample plus one previously passing sample.

Chapter XXVIII (v1.20) covers interactive collaboration and evolving intent. Resume from results and feedback using the existing five journal lines. Ideas need not become commitments, and questions do not imply rollback.

## Quick start

1. Copy `template/` into your project root.
2. Open `BRIEF.md` and replace the `{placeholders}` with your real content.
3. Whenever state changes, follow the "Update SOP" at the bottom of `BRIEF.md` and update linked files together—**don't edit BRIEF.md alone**.

See `template/使用说明.md` for details.

## Design principles

- **Pure Markdown + HTML comments**—no dependency on any platform-specific capability (no YAML frontmatter, no proprietary memory, no "interruption callback").
- Copy the whole project folder to another agent platform; the new agent reads the contract header at the top of BRIEF and takes over. That is the hard requirement of this framework.

## License

MIT — see `LICENSE`.
