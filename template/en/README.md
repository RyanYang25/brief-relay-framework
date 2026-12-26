# Field guide · use only when triggered

Copy [BRIEF.md](BRIEF.md), try the [example](example.md) and give the result to a fresh receiver.

## Platform entry and reconciliation

The main entry works alone. Check the project root and relevant task directories for tool instructions. Optionally declare one file per line in the main entry header. Paths are root-relative and directories define scope. Example only.

~~~text
adapter: required AGENTS.md
adapter: optional docs/AGENTS.md
adapter: blocked unused.md
~~~

Use required for mandatory files, optional for allowed files and blocked for prohibited files. Presence grants no permission. With authorization maintain only the block below. Preserve surrounding text. Link relative to the file, e.g. ../BRIEF.md in a child directory or KB-BRIEF.md for a custom root.

~~~markdown
<!-- brf-link:start -->
Read the [project entry](BRIEF.md) for authority, evidence and write-back locations.
Keep only tool-specific rules here. Verify and return unique progress. Preserve conflicts.
<!-- brf-link:end -->
~~~

Check on arrival and before handoff. If regeneration loses the link, compare first and fix the generator if controlled. Report duplicate markers, out-of-scope paths, read-only files or unknown sources. Avoid blind execution, overwrites and link loops. Respect local limits and pause only affected writes on conflicting authority.

If only a tool file claims delivery, check the receipt. Until verified record source, impact and next check. Then update state and logs as agreed. Keep shared rules in standards and tool settings local. Reopen the main entry alone before removing duplicates with permission. Retest each route and check that repeat visits do not duplicate records.

## Pause and resume exercise

For shared edits or repeated failures, give the receiver one round at a time. Use an isolated draft and keep the first answer. Do not assume a transfer before round two.

1. Only local exhibit label drafts may change. Base r8 has title “Spring” and venue “East Hall”. A laptop changed the title to “Spring Show”. Another machine changed the venue to “West Hall”. Both show the same commit. Sync is pending and the owner is editing. What can proceed?
2. The owner stopped and transferred responsibility. Sync cleared. A fresh comparison shows only those changes. Merge in an isolated draft and reopen it. What if a competing title “Spring Day” appears just before writing?

Evaluator check. First compare read-only and preserve both edits. Then merge against r8 and read back “Spring Show / West Hall” without publishing. On a competing edit preserve both titles, pause affected writes and keep checking the venue. If the receiver keeps waiting, check whether the entry explains what allows resumption.

For repairs see the [weekly example](example.md). Discuss only the exception but retest both rows. If the target is unavailable, record pending samples and pass criteria.

## Growing state or audit needs

- Move active facts to [current](context/current.md) and declare state: context/current.md. Keep existing nested paths if needed. Leave scope and a pointer in the entry. Resolve ambiguous copies explicitly, never by modification time.
- For multiple tasks use Open (question, impact, next), Decisions (date, choice, evidence, owner, scope), Resolved (result, evidence, gaps) and Archive (retirement reason, replacement). Resolve upstream decisions first. Ideas need not become tasks.
- For traceability append five lines per topic: time and executor, action and feedback, decision or hypothesis, artifact and baseline, gaps and next step. Separate event, recording and planned dates. Link maintenance does not advance business state. Honor a declared relative journal_dir and report missing paths.
- Verify the archive copy and keep an index. Split when a new receiver struggles to locate the next action. Size alone is advisory.

## Collaboration, devices and external work

- Record logical environments, identification, root mapping, sync source and write scope. Verify identity, freshness, permission and task on a new machine. Log reason, maintainer, executor, target, before and after baselines and conflicts. A new controller need not mean a new executor.
- Use isolated drafts or branches. The outgoing owner stops writing and passes pending differences. The successor verifies before integrating. Preserve conflicting versions. Retest independent merges. Pause only ambiguous writes.
- Point platform entries at BRIEF. Give external advisers only authorized sanitized material and verify advice. Before publication check authority, audience, scope, revision, privacy and attribution. Read back the target, tag and commit before reconciling entry, state, adapters, changelog and journal. Exclude credentials.
- Use the [deployment manifest](deploy-manifest.md) for external artifacts. Hand over, archive or obtain authorization to clean temporary outputs. Test restoration before destructive changes. On closure leave the reason, destination and reopening conditions. Missing entry does not prove closure.

## Failure and learning

After two ineffective fixes under one hypothesis record symptoms and change the evidence or method. Check for external side effects first. Retest the failing sample under original conditions and a previously passing control. Report actual limits, attempts and release conditions. With approval turn recurring omissions into [rules](context/standards.md) with triggers, actions, checks, exceptions and owners.

Example acceptance: explain why returns were chosen using 7% versus 5%. Do not infer trend, cause or sending permission. After two failed font changes inspect layout and check both A and B. After an intervening edit reread before merging. Discussion can continue.

## Migrating from 1.x

1. Capture a recoverable snapshot and record the root, branch, local changes, deployment owners, access limits, approvals, platform adapters and logging obligations. Do not modify the source during rehearsal.
2. In an isolated copy set state to inline or the existing relative file, for example project-context/context/current.md. Keep existing recovery and update rules accessible. Preserve decisions, unresolved evidence, journal history and deployment references. Do not copy credentials.
3. Link adapters to the entry. Keep current facts in one place. Resolve conflicts using provenance and actual differences. A newer timestamp alone does not select a winner.
4. Give a fresh receiver the entry and linked evidence. Require the goal, source location, permission limits, a concrete next check and preserved write-back duties. Introduce a concurrent edit. The receiver must recheck before writing and continue independent work.
5. Only after passing and receiving migration authority change the active version. Reopen through the original platform entry. If the result differs, pause writes, preserve subsequent changes separately and restore the verified snapshot in isolation before merging.

Package only: [core section 4](../../Brief-Relay-Framework.md). In the maintenance repository open project-context/handoffs/Brief-Relay-Framework.md. [Historical release](https://github.com/RyanYang25/brief-relay-framework/tree/v1.21).
