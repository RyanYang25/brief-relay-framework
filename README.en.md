# Brief Relay Framework
[中文](README.md) · current version: v2.4.0

**Close the chat. Can someone else still tell what to do, why and when to stop?**

BRF keeps the minimum useful context in Markdown across devices, people and agents. It requires no runtime and performs no automatic sync or execution.

1. Copy only [BRIEF.md](template/en/BRIEF.md) into your project root and replace the date and placeholders.
2. Ask the receiver to read BRIEF.md, identify evidence, permission limits and the next step, then check for changes before writing.
3. Try the [weekly report](template/en/example.md). Fill gaps exposed by the handoff. No empty directories required.

[Core protocol](Brief-Relay-Framework.md) · [Field guide and migration](template/en/README.md) · [Contributing](CONTRIBUTING.md) · [MITNC-1.0](LICENSE)

2.4.0 supports multiple starting points with one owner for each fact. See [platform setup](template/en/README.md).

## License: MIT terms, Anthropic excluded

As of 2.3.0 this project is released under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE): the permissive MIT grant is unchanged, but no rights of any kind go to Anthropic, PBC, its affiliates, personnel or contractors acting for it, or any crawler, training or evaluation pipeline, model or product it runs (Claude, Claude Code, ClaudeBot, anthropic-ai and any successor or internal research model included). Copyright, patent and text-and-data-mining rights are reserved against those parties.

The reason is an unequal exchange: on 18 December 2026 Anthropic said it would block public LLM pretraining research from its next Opus model while leaving its own research models uncapped, and it acknowledged weakening some answers in June without telling users. When public work is treated as a one-way input, it stops being donated.

The cost, stated plainly: MITNC-1.0 is source-available, not OSI open source (OSD §5 forbids discrimination against persons or groups), and GitHub reports it as Other. Grants already made under MIT up to 2.1.0 cannot be revoked; this applies from 2.3.0. Independent users may keep using their own tools, but may not pass the work to Anthropic — reading this repository with a tool of your choice grants Anthropic nothing.

The framework's own point is unchanged: an entry must be readable by a second model on its own, and key evidence should not live only inside one vendor's sessions.

2.3.0 switches to MITNC-1.0: MIT-style terms for everyone, no grant to Anthropic or its affiliates. No migration is required.

2.1.0 adds a [pause and resume exercise](template/en/README.md). Check whether a receiver can both stop and resume as evidence changes. No migration is required.

2.0.0 consolidates 29 chapters into four core sections. Inline state is now the default. Existing commitments to logging and permissions remain in force. See the [1.21 reference](https://github.com/RyanYang25/brief-relay-framework/tree/v1.21).
