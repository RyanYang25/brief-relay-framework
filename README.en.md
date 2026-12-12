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

> The specification is available in **both Chinese and English** (current version: v1.17, which also carries the v1.14–v1.16 content — v1.14 was never released separately and ships together with v1.15): `简报接力.md` (Chinese) / `Brief-Relay-Framework.md` (English). Chinese is authoritative; the English spec is kept in sync. Earlier versions are preserved via [git tags](https://github.com/RyanYang25/brief-relay-framework/tags). v1.17 adds "XXVII. Optional Check Layer, Post-release Reconciliation & Relay Acceptance" — an optional read-only check layer (the spec stands without any tool and tools never ship in the public package; desensitization / Chinese-English consistency / release-record lint machine checks that only report, never write, with the manual pass as the baseline), post-release reconciliation (five-source consistency across remote tag / remote main / BRIEF stage / current Resolved / platform-entry derived views; readback verification is part of the release action, failed remote reads are marked unverified, CDN cache lag is not judged a release failure), and relay acceptance (a takeover decision graph with four scenario SOPs + five blank-session acceptance questions, the receiver-side mirror of the hander-side five questions). v1.16 added "XXVI. System Patrol & Project Lifecycle" (system patrol, admission tiers & birth check, entry-variant registration, closure & migration). The full per-version history lives in the spec's version note and the git tags.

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
