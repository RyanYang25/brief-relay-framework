# Brief Relay Framework (BRF) v1.21

> **One-line positioning**: Use one continuously-evolving **Project Brief (BRIEF)** as the single entry point, paired with a three-part kit — **contract header + relay baton + recovery protocol** — so that any AI Agent platform can take over at zero cost, migrate cross-platform, and never lose project context.
>
> **Why the name**: "Brief" = the core artifact (BRIEF.md); "Relay" = the cross-Agent / cross-platform / cross-session context-passing logic — who produces, who consumes, who moves next, declared explicitly, like a baton passed hand-to-hand.
>
> **Scope**: Any project requiring multi-file collaboration and state tracking — consulting, writing, R&D, operations, etc. Domain-agnostic; not bound to any IDE or Agent platform.
>
> **Version note**: This is v1.21 (it carries the v1.14–v1.20 content as well; v1.14 was never released separately and ships together with v1.15). v1.0 was the first formally-named public release; v1.1 adds "XII. Tool & Script Dependency Portability (cross-machine)", distilled from real cross-machine deployment pitfalls (NAS / cloud drives exclude hidden folders by default); v1.2 adds "XIII. Project Self-description Boost: Identity Snapshot + Takeover Checklist", absorbing the meta-info self-description and pre-publish testing ideas from standardized skills (taking the spirit, not the wrapper); v1.3 adds "XIV. Traceability & Decision Lifecycle (four-state model)", making the Open/Decisions/Resolved/Archive lifecycle explicit (Open strengthened, Decisions gains owner/impact-scope, Archive makes retire≠delete explicit), and clarifies the division between raw session evidence and structured docs; v1.4 adds "XV. Four-state Patrol Checklist & Active-context Lightening", turning the v1.3 four-state model into an actionable "four-state patrol checklist" that must be run at every iteration close-out; v1.5 adds "XVI. Four-state Readiness Gate & Platform Entry Adapter", pushing v1.4's "manual patrol" one step further — A upgrades the four-state patrol checklist into a **machine-verifiable handoff readiness gate** (a lightweight script that auto-checks four-state closure and emits a report), and B provides a **pure-Markdown BRIEF⇄AGENTS.md/CLAUDE.md bidirectional mapping** (platform entry adapter) so a BRF project keeps its "single-entry authority" while still enjoying the auto-takeover benefit of mainstream coding platforms (Cursor / Claude Code / Roo, etc.). Neither introduces external dependencies nor violates the de-platform-binding red line. v1.6 makes three targeted enhancements to existing chapters (distilled from a real cross-platform takeover test on 2026-08-31 — a brand-new Agent with zero memory taking over a WorkBuddy-hosted project; 9 of 12 claimed capabilities passed, 3 real gaps found): A adds a `last_updated` field to the Ch. II contract header so the recovery protocol's "compare last-updated times" (9.1) becomes machine-verifiable, and the Ch. XVI readiness gate gains a timestamp-consistency check; B adds 12.4 "File Encoding Convention" to Ch. XII — project files uniformly UTF-8 without BOM, native CLIs read with explicit encoding, Chinese-literal scripts need UTF-8 BOM; C adds a minimal reference implementation of the gate (`tools/four-state-gate.ps1`, which the BRF project space itself runs and has verified). v1.7 adds "XVII. Handoff Trustworthiness: Validation Statement, UNKNOWN Ledger, Five Handoff-quality Questions, and Capacity Threshold" (from a 2026-09-01 GitHub benchmark of agent-handoff-skill / waggle / katalint, etc.): where v1.5→v1.6 made handoff *formally* machine-checkable, v1.7 makes the *content* trustworthy — A requires every "done" claim to carry a validation statement (conclusion / how verified / result / not-verified) plus an explicit UNKNOWN ledger that quarantines assumptions; B gives five handoff-quality questions for each hand-off action; C quantifies v1.4's active-context lightening into a capacity threshold (~500 lines / 32 KB advisory line); D adds a "document-health smell" family to the 16.1 gate (dangling links / leftover placeholders / missing required fields / open-UNKNOWN count / oversize, split into ERROR/WARN) and upgrades the minimal reference four-state-gate.ps1 accordingly; 17.6 deliberately excludes token scheduling / MCP / vector memory / orchestration frameworks that violate the pure-Markdown zero-dependency red line. v1.8 adds "XVIII. Process Flexibility: Tiered Takeover & Task Routing" (from a 2026-09-01 GitHub benchmark of BMAD-METHOD / repo-context-ledger / github/spec-kit, etc.): where v1.5→v1.7 made handoff *formally* verifiable and *content* trustworthy, v1.8 makes the *process* elastic by scenario — A takeover-intent classification (Understand / Tweak / Change / Continue, deciding how much to read); B task-size tiering (Light / Medium / Heavy, deciding how deep to go); C standards as a constitution with alignment checks (the anchor that keeps elasticity from drifting); 18.6 deliberately excludes task-size auto-scorers / platform auto-tiering hooks and other heavy implementations. v1.9 adds "XIX. Multi-Agent Parallel Collaboration: Isolation, Single-writer & Merge Discipline" (distilled from a real test where **three Agent sessions developed the same project in parallel**, external to this project): v1.0→v1.8 carried a **never-stated assumption — at any given moment only one writer holds the baton**; under parallel Agents that assumption breaks, with no fallback clause anywhere in the spec. v1.9 makes it explicit and supplies the constraints — A physical copy isolation (one independent working copy + branch per Agent, the primary copy keeps the integration line); B single-writer shared relay docs (BRIEF / current / changelog / standards are editable only by the mainline owner; working copies write to their own dedicated handoff file); C claim-by-declaration (sync first → declare the files you will touch → then act, **explicitly stating that this mechanism provides no real-time mutual exclusion**); D explicit merge and conflict resolution (overwriting another's changes wholesale is forbidden); E identifier uniqueness (a persona name alone may not serve as attribution — use "role@project" or the copy identifier); F structural decoupling before process coordination (split hot files *before* starting parallel work); G size adaptation (2–3 Agents use the lightweight mode; only at ≥5 with stable demand upgrade to domain split / queue / board); 19.9 deliberately excludes port numbers / IDE exclusion configs / auto-sync hooks / real-time file locks / multi-Agent orchestration frameworks, all of which violate the plain-Markdown zero-dependency and de-platform-binding red lines. v1.10 adds "XX. Rule-as-Asset Mechanism: Writing & Lifecycle of Executable Rule Files" (from a requirement deposited by a downstream adopter external to this project): v1.0→v1.9 answered "how context relays between Agents", but never treated "how the operating rules themselves should be written to be reliably executable by an Agent" as a first-class citizen — the writing standard, the ambiguity exit, and the self-iteration path were blank. v1.10 fills this gap: A Rule explicitness (operating judgements written into a plaintext rule file in the working directory, not left in a human's head or session history); B Five executable elements (input / decision criteria / output location / naming convention / fallback exit); C Mandatory fallback exit (a rule must designate a legitimate landing spot for uncovered cases and expressly forbid forced categorisation, complementing the 17.2 UNKNOWN ledger — 17.2 covers the information layer "is this fact confirmed", this mechanism covers the operational layer "where does an ambiguous item go"); D Rule self-iteration (write back edge cases, version the rules, recognise rule-rot signals); E Rule-vs-state boundary; F Scale fit (one-off tasks need no rule-as-asset); 20.9 deliberately excludes concrete taxonomies/directory names / specific sources and channels / an adopter's internal structure / slogan-style branding nouns. v1.11 makes two enhancements to existing chapters and adds two new chapters (sourced from BRF's first "design-intensive" external practice project — indie game A's all-day session on 2026-10-03: 15 call-points grouped by dependency chain, two decision reversals, one-off consultation of 3 external AIs with return comparison; that day's audit found 5 doc inconsistencies and 1 misleading design-doc status): A **14.6 Decision Reversal Record** (a disproven judgment ≠ a retired proposal — annotation format "Reversed (date+reason)" + link to the new decision, active wording cleaned up immediately with the call, division from Archive state and the 17.2 UNKNOWN ledger); B **14.7 Decision Tiering Criteria** (Major / Regular / Design-iteration-detail, choosing which record layer a conclusion lands in, preventing numerical tweaks from drowning direction-changing decisions); C **15.4 Reference-doc Version Status** (four status values draft/current/superseded/archived + supersession-chain pointer + index marks the current version, preventing successors from reading stale copies); D **Chapter XXI "Decision Roadmap"** (recommended component) — the planning carrier for a pending-decision sequence: three elements grouping · dependency chain · per-group status; a roadmap item flows into Decisions state once decided — the four states and the roadmap are "entry-planning layer vs item flow"; E **Chapter XXII "External Read-only Consulting AI Collaboration"** — the division from Ch. XIX's parallel writers (consultation pack: background ≤10 lines + ≤5 questions + constraint red lines; return comparison: consensus / divergence / exclusive insights; view-isolation discipline: views go into references, do not occupy the Agent role table, do not enter the context relay, conclusions enter decision records only after the owner's call; deliberately excludes using external AIs as writers and platform-bound practices). v1.11 deliberately does not adopt: learning-track components / phase-gate rolling archival (downstream business-specific), `references/` light classification prefixes (consistent with 20.9's exclusion of concrete taxonomies), governance de-frequency statements (already covered by 20.8 size adaptation). v1.12 adds "XXIII. Environment Explicitness: path and identity declaration under multi-environment deployment" (from an external downstream-user submission — in multi-machine collaborative projects "AI gets the environment wrong and wastes the whole session" recurs, and the root cause lies in BRF itself: de-platform-binding implies multi-environment deployment, yet "environment/path ambiguity" was never treated as first-class): A. contract-header optional `environment` field + environment topology table (logical name / determination method / root-path placeholder / accessible-path set including network and shared paths / write permission — "accessible" ≠ "writable"; writes default to this environment's root only); B. 12.5 "Path Representation Rules" (mandatory: logical paths first, bare absolute paths forbidden, the only exception being inside the environment topology table, historical absolute paths kept as-is with an added note); C. recovery protocol adds takeover Step 0 "determine the environment first" (linking to the 13.2 takeover checklist). Chapter XXIII deliberately excludes: concrete drive letters / mount points / sync-tool configs, concrete detection commands, platform-bound product names (use generic terms like "sync hub / two-way sync"), and automatic environment-detection tooling (zero-dependency line); gate-based machine checks ("bare absolute path smell") are left as a future optional extension. v1.13 derives from an independent review against the external benchmark AgentGit (agit, session-layer git): agit was judged a "session-layer version control for Agent conversations", a different layer from BRF's "project-layer relay spec" — not a substitute; its "key-decision snapshot" was rejected (BRF's decision record is already complete via 15.1 four fields + 14.6 reversal + 14.7 grading; BRF does not manage session history). Two items were adopted: A **15.3 release gate adds a pre-release desensitization check** (credentials / intranet identifiers / personal privacy / bare absolute paths checklist + reversible placeholders: keep true values locally, replace with neutral placeholders in the release, mapping never enters the release; manual item-by-item pass, no machine scanning gate this round); B **Ch.2 contract header adds an optional `origin` provenance field** (continue/fork source, for multi-Agent parallel work and cross-copy relay; omittable for sequential single writers). A desensitized minimal standard sample project ships with the release package. v1.13 deliberately excludes: session-JSONL version control / Hub hosting / RC remote control / cross-runtime detection (tool-layer capability, outside BRF's project-layer remit) and a machine desensitization scan gate (future optional). v1.14 adds "XXIV. Deployment Artifact Traceability: Takeover-readiness of the Out-of-workspace Runtime Side" (sourced from the e-ink sticky-note / Kindle dashboard line — a service running long-term in a standalone directory outside the project workspace; within two days a dozen files changed, two refresh scripts and startup items were added, while the workspace held only docs: hardcoded interpreter paths in out-of-workspace scripts broke twice unnoticed, the workspace code copy lagged the live one by a full day, 22 temporary test images sat next to deliverables, and a token-bearing credential snapshot risked being mirrored wholesale onto a sync drive): v1.0→v1.13's "project space = source of truth" does **not** hold for deployment artifacts — file organization, index, four states and gates all revolve around documents inside the project space, while the runtime side (long-running services / daemons and startup items / generated artifacts) is neither indexed nor synced, so a successor receives a project that "reads but cannot run". v1.14 fills this gap: A **Deployment manifest** (per line: single-line `{ROOT}/deploy-manifest.md`, multi-line `{ROOT}/<line>/deploy-manifest.md`; five columns = live path / purpose / workspace copy / restore method / contains-credentials, plus a mandatory "Not covered" section; **file copies are authoritative**, and physically uncopyable binaries/large runtimes are marked "no copy" with a restore method; **mandatory for all projects** — a project with no deployment artifacts must still keep the section and state "none" explicitly, never silently omit it); B **Reconstructability** (17.1 validation statement gains a fifth section — running on site ≠ reproducible on a clean machine; missing pieces may only enter the 17.2 UNKNOWN ledger); C **Three exits for temporary artifacts** (delete on completion / promote-and-rename into the workspace / register as reconstructable; the "still on site, not in the manifest, nobody knows if it can be deleted" third state is forbidden); D **No-mirroring of credentials** (credential-bearing artifacts must not enter any sync directory; only the generation method is recorded — 15.3 covers outbound release only, this covers internal sync); E **Path truth vs desensitization boundary** (live paths in the manifest fall under the same exemption as the 23.2 environment topology table without adding a 12.5 exception; the manifest is marked sensitive, never enters a release package; public templates use placeholders only). v1.14 deliberately excludes: deployment-directory scan gates / scripts that auto-detect deployment artifacts (live directories are often unreachable from the gate, making machine checks prone to false alarms — future optional), platform-bound product names, and copying other programs' installation directories into the workspace. v1.15 adds "XXV. Session-level Write-back: Journal, Declaration and Staleness Detection" (sourced from the project owner's field report — every chat window required a human prompt to make the Agent update BRIEF, and one forgotten prompt meant the information was lost for good under context compaction): every update trigger from v1.0 to v1.14 was designed around **events**, while an ordinary conversation produces no event, so write-back in practice rested on "the human's memory + the model's long context" — the weakest possible link. v1.15 moves that reliability onto three mechanisms that do not depend on memory: A **session journal** (`project-context/journal/YYYY-MM-DD-<topic>.md`, append-only five lines = time span / what was done / decisions / artifact paths / open items and next step, roughly 30 seconds per write-back; explicitly **not** placed in the auto-cleaned `.working/`); B **write-back declaration** (every delivery reply ends with one fixed line "Write-back: <file> <time> · N open items"; a missing line counts as not delivered — a zero-cost checkpoint for the user); C **staleness detection** (the 16.1 gate gains three WARN checks: current's timestamp lags the project's newest mtime / no journal entry for the day / write-back gap; criteria rest only on persisted facts and the detector **reports, never writes**). One common misreading is corrected as well: context compaction loses the Agent's memory, not the files — as long as write-back happens before compaction, nothing is lost, so the answer is smaller granularity, not louder reminders. v1.15 deliberately excludes: auto-backfill and auto full-sync (context-free backfill overwrites the truth, and 16.3 already rules out platform-side listeners), real-time session-event hooks (platform binding), replacing current/changelog with the journal, shipping the journal in a release package, and loading write-back with a heavy schema or word quotas. v1.16 adds "XXVI. System Patrol & Project Lifecycle" (sourced from a 2026-11-27 inventory of BRIEF usage across 9 active projects — v1.15's write-back contract had no enforcement point in most projects: the gate script existed in only 3 of 9, so the spec was written but nobody checked it; the release template lacked a `brf_version` field, so new projects were born missing it; the `stage` field was stuffed with hundreds of words of narrative; entry variants such as KB-BRIEF.md were missed by filename-based tools; cloud-placeholder files that "exist but cannot be read" had no protocol exit): v1.0→v1.15 wrote out "how to write back" in full, and v1.16 adds "not writing back gets caught, born compliant, lifecycle has an end" — A **system patrol** (26.1: one script scans all project roots and emits a cross-project health table, complementing the per-project gate as breadth vs depth, reports-never-writes); B **project admission tiers & birth check** (26.2: full BRF / lightweight / registered-variant, new projects must fill `brf_version` at initialization, gate and patrol check birth quality); C **entry-variant registration** (26.3: non-BRIEF.md entries are allowed but must declare `entry_file` / `journal_dir` in @master, scanners discover by declaration, no forced renaming); D **project closure & function migration** (26.4 + Scenario 10: after a function migrates out, the old root is marked archived + pointer, not deleted, distinguished from a "zombie root"). Enhancements in parallel: Ch. II contract header gains `brf_version` (required at project root) and optional `entry_file`/`journal_dir`, plus a one-line `stage` constraint; 9.1 Step 0 gains an "exists but unreadable" branch (cloud placeholder / hydration failure → switch to a readable copy + leave a trace); 17.4 gains a stage-length advisory line; 17.5/16.1 gate gains "birth quality" and "write-back gap upgrade" criteria (BRIEF mtime newer than latest journal → WARN; stage containing a date newer than last_updated → ERROR); 23.2 gains an environment re-check trigger (copy / migration / new-environment onboarding must revise `environment`); 25.4 gains two gap criteria. v1.16 deliberately excludes: forced variant renaming, forcing full four-state on code projects, automatic environment-detection tooling, and patrol auto-backfill (same red line as 25.4). v1.17 adds "XXVII. Optional Check Layer, Post-release Reconciliation & Relay Acceptance" (sourced from the L1/L2/H2 follow-up agenda left by the 2026-11-27 public-repo audit and the 2026-12-12 release-readback and relay-acceptance practice): v1.0→v1.16 wrote out handoff, write-back and patrol in full, but checking, reconciliation and acceptance still rested on self-discipline — v1.17 makes all three explicit: A **optional read-only check layer** (27.1/27.2: the core spec stands without any tool, tools never ship in the public package — the H2 boundary closed; three machine checks — desensitization / Chinese-English consistency / release-record lint — define only what to check and what to output, implementation is the adopter's choice, reports-never-writes, the manual pass remains the baseline); B **post-release reconciliation** (27.3: five-source consistency across remote tag / remote main / BRIEF stage / current Resolved / platform-entry derived views; readback verification is part of the release action, a failed remote read is marked unverified into the UNKNOWN ledger, raw/CDN cache lag is not judged a release failure — authoritative verification goes through the hosting platform's API backend); C **relay acceptance** (27.4: a takeover decision graph with four scenario SOPs + five blank-session acceptance questions, closing the loop with 17.3's hander-side five questions as the receiver-side gate). Enhancements in parallel: the 15.3 desensitization boundary updated to "manual baseline + optional machine-check aid", 17.3 gains a receiver-side acceptance pointer, and README slimming (version narrative collapsed to current version + tag pointer). v1.17 deliberately excludes: shipping check scripts in the public package, auto-desensitization rewriting / auto-fix / auto-backfill, treating optional checks as a mandatory release gate, and real-time scanning hooks / resident services (zero dependency, run on demand). v1.18 makes two targeted enhancements to existing chapters (sourced from a 2026-12-12 read-only application review of 7 active projects — 5 of 6 entries had over-long stage lines, two pairs of files shared identical yet stale dates needing evidence checks, patrol had silently fallen back to an old journal when a declared journal_dir failed, and maintenance-only journal entries were mistaken for business activity): A **25.4 gains a "Review order"** — matching dates on the entry and current can both be stale; find the latest evidence of a project-state change first, then ask three questions (what happened / what was only planned / did the journal entry change project state); a passed deadline does not establish completion, framework maintenance / read-only reviews / file synchronization alone never refresh project dates, missing evidence goes to the UNKNOWN ledger, and progress is never inferred from the latest journal or file timestamp alone; B **26.3 gains "Path checks"** — an unavailable declared journal_dir is reported as a path failure without substituting another journal, undeclared paths follow the project layout; current checks cover both the template layout context/current.md and the nested layout project-context/context/current.md, and when both exist with unclear authority the ambiguity is reported rather than resolved by modification time. Enhancements in parallel: the zh/en entry templates gain a writing hint under Current Status (current result + blocker + next pointer; planned dates under Open in current, daily events in the journal, framework-only work noted as unchanged project state in the journal action line); the patrol reference implementation brf-patrol.ps1 enforces these criteria (declaration precedence / no silent fallback / dual layout / capacity advisory / optional -CheckAdapters dual-entry reference checks) and a new test-brf-patrol.ps1 carries eight simulated assertions. v1.18 deliberately excludes: resetting capacity-threshold defaults from this sample (too small; thresholds stay advisory), auto-backfilling project dates, folding external-project fixes into framework iteration, and adding mandatory fields. v1.19 makes three targeted enhancements to existing chapters (sourced from the core principle the project owner stated on 2026-12-14 — one project may be maintained from multiple devices, by multiple agents, on multiple platforms; no device, agent or vendor has exclusive standing, and authority comes from traceable project evidence and valid authorization): A **new 23.4.1 "Allow switching and prevent unnoticed drift"** — a user-requested switch retains the stated destination and task scope and continues after verification; a silent host change, remount or directory fallback is disclosed with its actual target before re-checking, and an unauthorized folder is never substituted on the agent's own initiative; synchronized replicas and lookalikes are qualified by a known sync relationship, project registration or user designation, since access, matching names or identical content alone prove neither permission nor freshness; a phone may act only as a controller. At takeover, resumption or a detected change, four things are checked (project identity / freshness / write authority / task state), and re-checked when the executor, agent, account, root mapping, sync state or ownership changes, without requiring routine user confirmation; **the baseline is compared again before writing**, and on change the stale write plan is discarded, both versions are preserved and differences are re-read from a common baseline, with independent edits merged within scope and verified again; conflicting facts, unclear ownership or pending sync call first for read-only investigation, waiting or an isolated draft, and conflict copies are never overwritten based on name, modification time or last writer; a race remains between comparison and writing, so a target is not written while overwrite risk remains; outcomes and switch reasons go into the existing five-line journal, with no credentials recorded. B **19.3 single-writer becomes a transferable duty** — it constrains only the same shared file during the same write interval; the outgoing writer stops, hands off the last baseline and pending changes, and the successor verifies them under 23.4.1 before writing. C **the Step-0 "exists but unreadable" branch now routes through 23.4.1** — instead of defaulting to "switch to another environment's copy", an authorized replica is located via the topology and verified first, and affected writes resume only after it passes. Enhancements in parallel: the zh/en entry templates gain a switch/resume verification note in section 6 (distinguish controller from execution host, disclose silent changes, continue once the four checks pass, recheck the baseline before writing). v1.19 deliberately excludes: distributed locks and automatic sync (local rules guarantee no cross-machine mutual exclusion — they rely on pre-write comparison and conditional writes), allocating exclusive standing by device or vendor, presenting synthetic tests as passed real multi-machine trials, and automatic remount-detection tooling. v1.20 adds "XXVIII. Interactive collaboration and evolving intent" (sourced from how the project owner actually works on 2026-12-14 — the goal often becomes clear only after seeing results, giving feedback and trying again, while earlier chapters assumed requirements were settled before work started and takeover could only be one-way delivery): v1.0→v1.19 wrote out handoff, write-back, patrol and reconciliation, but "how a goal forms, how feedback changes direction, and how back-and-forth is kept from being lost" had no clause — v1.20 closes it: A **28.1 start from an open question** — show inspectable results, differences or trial output first, say what they settle and what they do not; ask one specific question only when different answers materially change the next step; keep doing what is safe within existing authority; treat user remarks as five overlapping cues (idea / trial / preference / decision / reflection) that may be skipped, combined or revised, without requiring stage labels, keyword-only classification or unattributed guesses; when the user clearly changes the goal, adjust affected work and preserve valid constraints and results. B **28.2 update direction from feedback** — separate facts from interpretations, mark the maintainer's reading as a revisable hypothesis, let evidence overturn assumptions but never grant permission; fold additions in, keep a return point for detours, pause conflicting actions, apply clear replacements directly, ask only when ambiguity affects scope, cost or irreversible actions; preserve the reason for change (prior direction, triggering feedback, new direction, retained work), link superseded decisions under 14.6, and leave unadopted ideas in the journal without auto-creating Open items. C **28.3 an interactive checkpoint in the existing five lines** — carry result, feedback, tentative interpretation and next step in the 25.2 five lines, with no extra form, full transcript or private reasoning; a checkpoint grants no new authority and cannot replace the 23.4.1 execution check. D **28.4 relay acceptance** — run the 27.4 blank-session test with only the five lines; the receiver should name the original aim, reason for change, confirmed versus tentative points, reusable work and next interaction, and fails if it schedules delivery, treats guesses as requirements, demands a complete specification or loses the discussion point. Enhancements in parallel: the zh/en entry templates gain a resume hint in section 6 (start from results and feedback, separate decisions from guesses, name the next small step and detour return point, reuse the five lines, ideas do not create tasks). v1.20 deliberately excludes: turning ideas automatically into Open items, tasks or permanent rules (same red line as 25.4), requiring users to label exploration or decision stages, a separate form or heavy schema for interaction, promoting one-off preferences into permanent constraints, and treating a checkpoint as a substitute for the 23.4.1 execution check. v1.21 adds "XXIX. Goal alignment and outcome verification" (drawn from three findings while publishing v1.20 and closing old UNKNOWN items on 2026-12-14 — a clean dry-run does not prove a release, the remote tag and main must be read back; a patrol report saying "no entry" does not prove a project lacks one, since a root carrying an archived pointer was still flagged NO-ENTRY; a current.md over 32 KB at only 135 lines shows capacity criteria cannot be mixed): v1.0→v1.20 covered handoff, write-back, patrol, reconciliation and negotiation, yet left the gap between "done" and "useful" unwritten — verifying only the producing step, reporting a partial pass as a complete result, or retrying unchanged after a failure can all make a "completed" handoff fail on the user's side. v1.21 adds: A **29.1 three questions before starting** — picture the plan fully executed and ask whether the user would still meet the original problem (what to solve / how / what counts as done); when the goal is still forming, state which uncertainty this round reduces, per Chapter XXVIII. B **29.2 evidence by stage** — exploration, trial and delivery each support a particular judgement and no more (a sample difference does not mean the user has chosen, a reproduction under stated conditions does not generalize, a successful export does not make the target reader readable, untested deployment or sync is not established by a passing main path). C **29.3 three checks after execution** — record conclusion / method / result / unverified items with the four parts of 17.1, distinguishing verified, partially verified, unverified and blocked, and reporting an observed failure as a failure; after two unsuccessful fixes under one hypothesis stop repeating it, change the evidence or approach, then replay the failing sample under the original conditions plus one previously passing sample; for charges, sends or overwrites check for side effects at the first ambiguous failure. D **29.4 feeding lessons back** — log recurring omissions in the existing 25.2 journal, propose a check that catches recurrence, update the checklist once agreed, and replay both a failing and a normal sample; before adding a rule to BRF itself ask what harm an example demonstrates, whether existing sections already cover it, and whether the upkeep is justified. Also added: the Chinese and English entry templates gain a verification hint at the update-SOP section (state which entry point verified what and what remains unverified, a partial pass is not a complete result, change the evidence after two failed attempts); `relay-check.md` gains two v1.21 text-acceptance prompts and the 2026-12-15 blind-test record (the regression item for case B was not met and is kept as recorded). v1.21 deliberately excludes: turning the three questions and three checks into forms, scorecards or a fixed pre-delivery printout; substituting tool exit codes or dry-run output for outcome verification; treating untested environments as successful; repeating the same retry without new evidence; replacing the 17.1 unverified statement with "did my best"; turning lesson capture into a mandatory retrospective or a standing ledger.

---

## Core Philosophy

### I. BRIEF is an "entry point + evolution engine", not a static signboard

`BRIEF.md` plays two roles at once:

1. **Access point** — when any new Agent / new session / platform switch occurs, reading this single file is enough to get started;
2. **Evolution engine** — as the project advances, triggered periodically by automation and on user request, `BRIEF` and its linked files keep updating, so context grows together with the project.

> **Why not downgrade to AGENTS.md**: `AGENTS.md` is a "project-level static entry" convention from the coding-Agent community — the platform reads it once at the start of a new session to tell you "the project looks like this", then falls silent; it has no self-evolution capability. BRIEF is alive by nature: it handles both handoff and evolution. Reducing BRIEF to AGENTS.md would be cramming a living system back into a static signboard — a downgrade. This framework does not depend on AGENTS.md; BRIEF is self-contained with all handoff and evolution information.

### II. Portability is the first constraint

The whole mechanism uses only plain Markdown + HTML comments, **depending on no platform-specific capability** (no YAML frontmatter dependency, no platform-private memory dependency, no "interrupt callback" dependency). The test: copy the entire project folder to another Agent platform (WorkBuddy / Trae / Qoderwork, etc.), and a new Agent can take over just by reading the contract header at the top of BRIEF — this is the framework's hard metric.

---

## Prompt Body (generic scaffolding template)

> Copy the following to any Agent, replacing `{project name}`, `{project description}`, and optional placeholders to quickly scaffold the project base.
> Applies to consulting, writing, R&D, operations, and any project needing multi-file collaboration and state tracking.

---

> **Meta-instruction (Guardrail)**: The generated `BRIEF.md` MUST contain a defensive comment at the top, to prevent an Agent or later collaborator from modifying only BRIEF.md while ignoring the linked files. Reference format:
>
> ```
> > **📌 If you receive an instruction like "update brief / update project status / sync progress":**
> > Do NOT change only this file! First read the "Update SOP" section of this file, find the matching scenario,
> > and follow the SOP to update current.md / standards.md / PROJECT_GUIDANCE.md and other files in order.
> ```

You are a project management assistant. Please scaffold a `project-context` working directory for project **{project name}**.

**Project background:** {project description, 2-3 sentences stating goals, deliverables, key constraints}

### I. Directory Structure

```
{project root}/
├── BRIEF.md                  ← Project Brief (single entry + evolution engine, at root, with @context-root contract header; entry variants must declare entry_file in @master per 26.3)
├── deploy-manifest.md        ← Deployment manifest (v1.14: out-of-workspace runtime artifacts = live path / purpose / workspace copy / restore method / contains-credentials + a "Not covered" section; keep it and write "none" even when no artifacts exist. Multi-line projects put one per line: `{line}/deploy-manifest.md`)
├── {meeting-notes dir}/      ← Meeting/communication records (default B02 会议记录/, customizable, see encoding note below)
├── project-context/
│   ├── context/
│   │   ├── current.md        ← Current status and in-progress tasks (updated most often, with @context contract header)
│   │   └── standards.md      ← Work standards and output specs (append-only, with @context contract header)
│   ├── references/           ← Raw materials (data, documents, references)
│   ├── handoffs/             ← Historical outputs (completed deliverables)
│   ├── .working/             ← Agent temp files (auto-cleaned, not version-controlled)
│   ├── tools/                ← Project's own tools/scripts (plain files, cross-platform readable, carried with the project)
│   ├── journal/              ← (v1.15) Session journal: one file per session, append-only five lines (time span / what was done / decisions / artifacts / open items); a log, not the truth — distilled into current/changelog at close-out, merged into archive/ monthly
│   ├── changelog.md          ← Structure-change log (records only file add/remove, directory adjustments)
│   └── PROJECT_GUIDANCE.md   ← (optional) detailed encyclopedia recording historical decisions and full task list
```

**Directory coding (user's personal habit; the Agent must recognize and match it, not force a recommendation)**: The user typically classifies root folders with handwritten letter prefixes (e.g. `A01 中间文档/`, `B02 会议记录/`, `C01 同事成果/`, `C02 参考资料/`). This coding is manually established by the user; the Agent **must not invent or recommend a new coding scheme**, but rather:

- **On first contact with the project**: scan the root directory, recognize existing coding prefixes and their meaning (e.g. `A`=process / `B`=communication / `C`=reference);
- **When creating or adjusting folders**: follow the user's existing prefix rules and numbering habits, keeping continuity (e.g. a new reference-type directory uses `C03 …`);
- **In the BRIEF.md "File Organization" section**: faithfully annotate the meaning of the coding the user adopted, without prescribing new rules.

> **Note**: Meeting notes are **not** placed inside `project-context/`. It is recommended to create a separate `{meeting-notes dir}/` at the project root (default `B02 会议记录/`), linked via the BRIEF.md file index. Meeting notes are large and update frequently; keeping them separate avoids polluting the project-context structure.

### II. Contract Header Spec (@context) — the grip of the relay

Each context file places an `<!-- @context -->` HTML comment block at the top, declaring the file's role and relay relationship. This is the grip of the "relay baton": a new Agent knows at a touch what the file is for, when to read it, when to modify it, and who to move next after modifying it.

**Design decision (why HTML comments instead of YAML frontmatter)**:

- YAML frontmatter needs a platform parser to be recognized; an HTML comment is a universal format any Agent that "reads file text" can see, best fitting the goal of "cross-platform, plain Markdown take-over";
- HTML comments **don't render and don't pollute display** — humans don't see this block when opening the file; it exists only when an Agent reads it.

**Required fields**:

| Field | Meaning |
|------|---------|
| `role` | This file's role in the project (e.g. "single entry point", "active context", "constraint layer") |
| `produced_by` | Who maintains this file (e.g. "Update SOP auto-maintained", "user manual") |
| `consumed_by` | Who should read this file (e.g. "all Agents must read at the start of every session") |
| `update_trigger` | Under what condition it must be updated (e.g. "after any status/decision/file-structure change") |
| `upstream` | Upstream dependency (which info this file depends on, e.g. BRIEF.md depends on current.md's status) |
| `downstream` | **Relay baton pointer** — after this file updates, who moves next (e.g. current.md → B01 live-course-notes/, standards.md) |
| `last_updated` | Date of this file's most recent update (`YYYY-MM-DD`), enabling the recovery protocol's 9.1 timestamp comparison to be machine-checked (new in v1.6) |
| `environment` | **(optional, new in v1.12)** The environment topology this file/project lives in — points to the environment topology table (XXIII.23.2). **Required** for multi-environment deployments (multi-machine / multi-copy / network sync); omittable for single-machine single-directory projects |
| `origin` | **(optional, new in v1.13)** Provenance of this file / this handoff — which Agent copy, document, or session this work continues from, marked as "continue" or "fork". Fill in for multi-Agent parallel work (Ch.19) or cross-copy relay, to trace where a change came from; omittable for sequential single-writer projects |
| `brf_version` | **(required at project root, new in v1.16)** The BRF spec version this project follows (e.g. `v1.16`), written in the BRIEF (@context-root) contract header; filled at new-project initialization (birth check, see 26.2). The framework's own project carries its version in the `stage` line and does not use this field. Omittable for other context files |
| `entry_file` | **(optional, new in v1.16)** When the entry file is not `BRIEF.md`, declare the actual entry filename in the @master block (e.g. `KB-BRIEF.md`) so scanners/patrol discover it by declaration (entry-variant registration, see 26.3); omittable for the standard name |
| `journal_dir` | **(optional, new in v1.16)** When the session journal is not in `project-context/journal/`, declare its actual location in the @master block (e.g. root-level `journal/`), see 26.3; omittable for the standard location |

**BRIEF.md (@context-root) example**:

```
<!-- @context-root
role: Single project entry point + evolution engine
produced_by: Update SOP (auto/manual trigger)
consumed_by: All Agents and human successors, must read at the start of every session
update_trigger: After any status/decision/file-structure change
last_updated: YYYY-MM-DD
brf_version: v1.16            # required at project root (v1.16): the spec version this project follows; the framework itself carries it in the stage line
environment: single-machine ({ROOT}=this repo root); multi-environment projects point to the environment topology table (XXIII.23.2)
origin: (optional) continues from <source Agent copy / document / session>; or forks from <source> (v1.13)
upstream: context/current.md (active status), context/standards.md (constraints)
downstream: context/current.md → context/standards.md → {meeting-notes dir}/
-->
```

**context/current.md (@context) example**:

```
<!-- @context
role: Current active context (activeContext)
produced_by: Update SOP scenario 2/3 auto-maintained
consumed_by: All Agents must read at the start of every session
update_trigger: After task-status change / new decision / blocker discovered
last_updated: YYYY-MM-DD
upstream: BRIEF.md (scope and constraints), standards.md (how-to)
downstream: {meeting-notes dir}/, standards.md (pitfall deposits), PROJECT_GUIDANCE.md (important decisions)
-->
```

**context/standards.md (@context) example**:

```
<!-- @context
role: Constraint layer (output specs / collaboration flow / historical pitfalls)
produced_by: Update SOP scenario 5 (append-only)
consumed_by: All Agents must read before producing output
update_trigger: When adding a new spec or pitfall record
upstream: BRIEF.md (project profile and constraints)
downstream: {meeting-notes dir}/_template.md, references/, handoffs/
-->
```

> **Relay effectiveness validation**: Test with "a brand-new sub-Agent (no historical memory, forbidden from reading the platform memory directory) taking over using only BRIEF + @context blocks" — if it passes, the project is self-describing and migration-ready.

> **One-line `stage` constraint (v1.16)**: the `stage` field in the `@master` block is a **one-line status** (advisory ≤120 characters) — only "where we are now + the key framing", **no narrative piling**. Process, rationale and historical framing go to `current.md`. Stuffing hundreds of words into stage bloats the entry file, raises the must-read cost of every session, and lets the date framing drift from `last_updated` (see the 17.4 advisory line and the 25.4 gap criteria).

### III. Build Requirements

**BRIEF.md (Project Brief = entry point + evolution engine)**

This is the single entry point of the whole directory and the core file that evolves with the project. Any Agent or human reads only this one file on first contact. Keep it within one page, containing these sections:

1. **Meta-instruction (Guardrail)**
   - Insert a defensive comment below the title (format see the Meta-instruction above)
   - Purpose: prevent the Agent from doing a surface update while missing linked files (e.g. current.md, PROJECT_GUIDANCE.md)
   - Also annotate: last-updated date, updater, reason for update

2. **Project Profile** (stable info, almost immutable)
   - Project name, goals, deliverables, key constraints, timeline
   - Stakeholders: use a table with ⭐ marking decision-authority level:

     ```
     | Role | Name | Decision authority |
     |------|------|--------------------|
     | Project lead | X | ⭐⭐⭐ highest |
     | Liaison | X | ⭐⭐ high |
     | Executor/advisor | X | ⭐ medium |
     ```

3. **File Organization** (actual directory tree)
   - Show the actual structure of the project root (not just project-context/)
   - Use an indented tree, annotating the meaning of the user's actual coding (the Agent must recognize existing rules first, not apply template presets)
   - Example: `├── A01 中间文档/`, `├── B02 会议记录/`, `├── C01 参考资料/` (use the user's reality)

4. **Current Status** (one-liner + pointer)
   - One sentence summarizing current progress, e.g. "Second-version proposal completed, awaiting client feedback"
   - Point to `context/current.md` for details

5. **File Index** (routing table)
   - List all files under context/, references/, handoffs/, {meeting-notes dir}/, one line of purpose per file
   - Sync this index when files are added/removed

6. **Reading Rules** (progressive disclosure + contract header explanation)
   - Mark which files must be read first (e.g. current.md), which read on demand (e.g. specific files under references/)
   - Explain the role of each file's top `<!-- @context -->` block, telling the successor that reading these blocks first is enough to grasp "how the project is organized, which file to touch each time" in 30 seconds
   - If PROJECT_GUIDANCE.md exists, mark it as the optional fourth layer "read on demand"
   - **Session Recovery Protocol** (see Chapter IX): handoff reliability does not depend on "auto-sync on interrupt", but on the recovery protocol + incremental persistence rules

> **Length trigger**: When BRIEF.md exceeds one page (~80 lines), migrate details other than stable info into PROJECT_GUIDANCE.md, keeping the entry lean.

**context/current.md (current status)**

Records active info, highest update frequency:

- In-progress task list (each item: task name, **status (see enum below)**, next action, blocker, owner)
- Recent decisions ( **decision content + basis/rationale + date** — the "basis/rationale" field is critical: the successor sees not just the conclusion but why it was made, avoiding mistaken changes or repeated discussion)
- Open issues
- Meeting-notes index (**store only "date + topic + ≤5 core points + file path", do not pile up full text or long paragraphs**)

> **Length trigger**: When current.md exceeds {N} lines (suggest 120), migrate historical task lists, expired decisions, and full meeting details into PROJECT_GUIDANCE.md; current.md keeps only active info.

**Task status enum (use uniformly)**:
`未开始 (Not started)` → `进行中 (In progress)` → `已完成 (Done)`; exception states: `已阻塞 (Blocked)` (must state reason), `已取消 (Cancelled)` (must state reason)

**context/standards.md (work standards)**

Records output specs and workflows, append-only:

- Document format requirements (style, templates, naming conventions)
- Quality standards (acceptance criteria, review points)
- Collaboration flow (role division, approval nodes)
- Historical pitfall records (what was done wrong, how it was fixed)

**references/ (raw materials)**

Stores project inputs: data files, background docs, client materials, competitive analysis, etc. Write one line of description per file in BRIEF.md's file index.

**handoffs/ (historical outputs)**

Stores completed deliverables. Name by version or date, e.g. `v1-draft.md`, `20260612-proposal-review.pptx`. Do not put the current version here; keep it at the project root or wherever you prefer.

**PROJECT_GUIDANCE.md (optional — detailed encyclopedia)**

Enabled when the project grows large and current.md gets too long. Positioned as "complete record of historical decisions", read on demand, not a daily entry.

- Records: complete timeline, historical decision details (time + source + content + **rationale**), full task list (including done and cancelled)
- Division of labor with changelog.md:
  - `changelog.md`: records only **file-level structure changes** (e.g. "added XX file", "deleted YY dir"), for maintainers
  - `PROJECT_GUIDANCE.md`: records **project-level business changes** (e.g. "party-group meeting decided XX", "scope adjusted to YY"), for everyone
- If not needed (small project), you may skip this file and use current.md + changelog.md

**changelog.md (change log)**

Records **file-level structure changes**, format:

```
## YYYY-MM-DD
- Change content (which file added/modified/deleted, reason)
```

> **Distinction**: Project business changes (e.g. "party-group meeting decided XX") go to `PROJECT_GUIDANCE.md` or `current.md`, not changelog.md. changelog.md is for maintainers and Agents, to understand the evolution of file structure.

### IV. Progressive Disclosure Principle

The whole directory follows a four-layer funnel (fourth layer optional):

- **Layer 1 BRIEF.md**: decide whether and how to use → quick judgment on whether to dig deeper
- **Layer 2 context/current.md**: decide what to do now → understand status and tasks
- **Layer 3 context/standards.md**: decide how to do it → check specs and standards
- **Layer 4 PROJECT_GUIDANCE.md (optional)**: look up historical decisions and full details → read on demand

Each layer answers only the question left by the layer above; do not pile the next layer's content onto the previous one.

### V. First-time Initialization Steps (Agent execution order)

1. Create root `BRIEF.md` (with Guardrail comment + **@context-root contract header** + project-profile skeleton)
2. Create `project-context/` and subdirs `context/`, `references/`, `handoffs/`, `.working/`
3. Create `context/current.md`, `context/standards.md`, `changelog.md` (empty skeletons, **each with an @context contract header**)
4. Create `{meeting-notes dir}/` (e.g. `B02 会议记录/`)
5. Confirm with the user: project goals, deliverables, key constraints, stakeholders; **recognize and follow the user's existing directory-coding habits** (if root already has `A01`/`B02`/`C01` prefixes, match directly, don't start a new scheme)
6. Backfill each BRIEF.md section, write the first changelog entry
7. If the project is expected to be large, pre-create the `PROJECT_GUIDANCE.md` skeleton

> **Cross-session memory (optional)**: If the Agent's runtime supports out-of-project memory (e.g. `.workbuddy/memory/`), you may additionally maintain a cross-session memory file recording user preferences and long-term project conventions, avoiding re-alignment each session. This file is not part of the project-context structure and does not affect the framework's "portability-first constraint" — even without it, the in-project files alone are enough to take over.

### VI. Reading Rules

When asked to work on the project:

1. First read BRIEF.md (including the top @context-root block) for global context and the file index
2. Then read context/current.md (including the @context block) for current status
3. As the task requires, read context/standards.md or specific files under references/ on demand
4. If querying historical decisions or the full task record, read PROJECT_GUIDANCE.md on demand (if present)
5. Do not read all files at once

### VII. Update Rules

| File | Update frequency | Update condition |
|------|------------------|------------------|
| BRIEF.md project profile | Almost immutable | Change only when project goals or constraints fundamentally shift |
| BRIEF.md current status | On every status change | Task done, task added, key decision |
| BRIEF.md file index | On every file add/remove | Important file/dir added or deleted |
| context/current.md | On every task advance | Task-status change, new decision, blocker discovered |
| context/standards.md | Append-only | New spec or pitfall record added |
| PROJECT_GUIDANCE.md | After every important event | Detailed historical decisions and full task list |
| changelog.md | On every file-structure change | File or directory added/modified/deleted |
| deploy-manifest.md | On every deployment-artifact change | Out-of-workspace runtime artifact added/removed/moved, interpreter or run account changed, startup method changed (v1.14, see Scenario 8) |
| journal/ session log | On every session with real progress | One entry per session, append-only; no need to wait for an "event" to occur (v1.15, see Scenario 9); distilled into current / changelog at close-out |

> **⚠️ Note**: The above is the principle table of "what to change". For concrete steps see the "Update SOP" below — it tells the Agent "how to change, in what order, which files to link".

---

### VIII. Update SOP (operation guide — mandatory)

> When project status needs updating, operate per the matching scenario to ensure related files sync.
> When the Agent receives "update brief / update project status" instructions, it must first find the matching scenario, then follow the SOP — **do NOT change only BRIEF.md**.

#### Scenario 1: New meeting-notes processing

1. **Store meeting notes**
   - Store in the project-root `{meeting-notes dir}/` (default `B02 会议记录/`)
   - Naming convention see "File Naming Convention" below

2. **Update current.md** (main work)
   - Read `context/current.md`
   - Add an entry in "Meeting-notes index": date + topic + ≤5 core points + file path (**no full text**)
   - Update the status of "In-progress tasks" or add a task
   - If there is a new decision, add to "Recent decisions" (**record content + basis/rationale + date**)
   - If a problem is resolved, update "Open issues"

3. **Sync BRIEF.md**
   - Read `BRIEF.md`
   - Update the one-line summary in "Current Status"
   - Ensure consistency with current.md's "Current Status"
   - If the meeting notes need long-term reference, add a note in "File Index"

4. **If there is an important decision, update PROJECT_GUIDANCE.md**
   - Read `PROJECT_GUIDANCE.md` (if present)
   - Update the relevant section (timeline, task list, important decisions)
   - Add this change to the "Update Log"

#### Scenario 2: Task-status change

1. **Update current.md** (main work)
   - Find the task in "In-progress tasks"
   - Update task status (use the unified status enum)
   - If the task is done, move to archive or mark `已完成 (Done)`
   - If there is a new task, add to "In-progress tasks"

2. **If the status change affects the project globally, sync BRIEF.md**
   - If task completion/addition changes overall progress, update the one-line summary in "Current Status"

3. **If the task change involves an important decision, update PROJECT_GUIDANCE.md**
   - Update the corresponding task-list entry

#### Scenario 3: Important decision or requirement change

1. **Update current.md**
   - Add the new decision in "Recent decisions" (record time, source, content, **rationale**)
   - If the decision affects in-progress tasks, sync "In-progress tasks"

2. **Sync BRIEF.md**
   - If the decision affects project goals or constraints, update "Project Profile"
   - If the decision affects current status, update "Current Status"

3. **Update PROJECT_GUIDANCE.md**
   - Record decision details in the relevant section (time, source, content, rationale)
   - Add this change to the "Update Log"

#### Scenario 4: New deliverable

1. **Store deliverable**
   - Store in the corresponding directory by source (e.g. `handoffs/`, or the user's existing deliverable directory)
   - Naming convention see "File Naming Convention" below

2. **Update current.md**
   - If the deliverable corresponds to an in-progress task, update that task's status to `已完成 (Done)`
   - Add a deliverable reference in "Recent outputs" (if this section exists)

3. **Update BRIEF.md file index** (if the deliverable is important)
   - If the deliverable needs long-term reference, add a note in "File Index"

#### Scenario 5: Pitfall discovered or new spec added

1. **Update standards.md**
   - Add the new spec or pitfall record in the relevant section
   - **Note**: `standards.md` is append-only; do not delete existing content

2. **Notify the team** (optional)
   - If the pitfall affects other collaborators, notify in the project group or meeting notes

#### Scenario 6: User correction / Agent self-correction

> When the user points out a previous Agent error (e.g. wrong name, factual deviation, missing file), fix and leave a trace per this scenario.

1. **Locate and fix the erroneous file**
   - Use Edit to directly fix the wrong content in the target file (e.g. "Tang" → "Tang" in minutes)
   - If the error has spread to multiple files, fix each one; do not change only one place

2. **Annotate the fix in related files** (as appropriate)
   - If it is a key factual error, note it in current.md's "Recent decisions" or standards.md's "Pitfall records" to prevent recurrence
   - If it involves a long-term user preference (e.g. "head of planning dept is surnamed Tang"), write it to cross-session memory

3. **Sync BRIEF.md / PROJECT_GUIDANCE.md**
   - If the fix affects project status or key facts, link-update per Scenario 2/3

4. **Record to changelog.md** (if it involves file-structure change)

#### Scenario 7: Project archival / closure

1. **Update BRIEF.md**
   - Change "Current Status" to "Closed/Archived", noting the closure date and final deliverables
   - Clear the active task list or move it to archive

2. **Tidy handoffs/**
   - Move final deliverables into `handoffs/`, archive old versions or label "historical version"

3. **Update PROJECT_GUIDANCE.md** (if present)
   - Mark project status as "Closed", complete the final task list and decision timeline

4. **Clean .working/**
   - Delete temp scripts and intermediate products, keep the directory tidy

#### Scenario 10: Project closure / function migration (v1.16)

Distinct from Scenario 7 (whole-project closure/archival): this handles **the project still exists but a function migrated elsewhere**, or **the project is effectively dormant but its root directory remains** — the "zombie root" common in inventories (no BRIEF at the root, memory frozen months ago, while the function actually moved to a knowledge base or a standalone window).

1. **Determine**: confirm the function really migrated / the project really stopped (check the latest journal, memory-file mtime, the user's framing); do not declare death just because "it looks untouched for a while".
2. **Mark the old root archived + pointer (do not delete)**: leave a short `BRIEF.md` or `ARCHIVED.md` at the old root stating "function X of this project migrated to {new location} on YYYY-MM-DD; this root is archived for traceability", pointing to the new entry. **Silently deleting the old root is forbidden** — historical artifacts and decisions still have trace value (same source as Ch. XIV Archive state "retire ≠ delete").
3. **New location takes over**: register the takeover relationship at the new entry (e.g. the knowledge base KB-BRIEF), declaring an entry variant per 26.3 if needed.
4. **Leave a trace**: one migration journal entry; a changelog structure entry; the system patrol (26.1) then recognises the old root as "archived" rather than misreporting "an active project missing BRIEF".

> Deliberately not done: auto-judging project life/death, auto-deleting/merging old roots. Life/death is the human's call; the script only reports "suspected zombie root" for confirmation.

#### Scenario 8: Deployment-artifact change (v1.14)

> Trigger: adding / removing / moving an artifact outside the workspace, or changing the interpreter, run account, or startup method (autostart, system service, firewall allowance).

1. **Sync copies (file copies are authoritative)**
   - Copyable text artifacts (service scripts, daemon scripts, launchers, ops scripts) are copied into the workspace's line directory and verified **same-version** as the live one (hash or content diff)
   - Binaries / large runtimes (interpreter, virtualenv) are not copied; record "no copy + restore method" in the manifest

2. **Update deploy-manifest.md** (within the same change)
   - Maintain the five columns item by item: live path / purpose / workspace copy / restore method / contains-credentials
   - Update the "Not covered" section, honestly stating what has not been retrieved or registered
   - A new project with no artifacts must still keep the section and write "no out-of-workspace deployment artifacts (determination date)"

3. **Handle credential-bearing artifacts per 24.5**
   - No copying, no entry into any sync directory; record the generation method only

4. **Dispose of temporary artifacts on the spot**
   - Choose one of the three exits in 24.4: delete on completion / promote-and-rename into the workspace / register as reconstructable; never leave the "on site, not in the manifest, nobody knows if it can be deleted" third state

5. **When startup items or the runtime environment change, update "restore method"**
   - Write the rebuild steps (source, dependency packages, registration content, allowances); anything not reproducible on a clean machine goes into the 17.2 UNKNOWN ledger

#### Scenario 9: Session-delivery write-back (v1.15)

> Trigger: any conversation with **real progress**, whether or not it produced an "event" (this is exactly the gap v1.15 closes — ordinary discussion triggers nothing, yet information still drains away).

1. **30-second journal entry**
   - Append five lines under `project-context/journal/YYYY-MM-DD-<topic>.md` (time span / what was done / decisions / artifact paths / open items and next step), append-only; split files by topic within one session, and let parallel Agents each write their own line per Ch. XIX

2. **Touch the truth files only when needed**
   - Change `current.md` only for status changes or new decisions; editing a truth file merely to note "this was discussed" is using the wrong layer (the journal is that layer)

3. **Declare the write-back at delivery**
   - One line: `Write-back: <file> <time> · <file> <time> · N open items`; write `no changes (reason)` when nothing changed; a missing line counts as not delivered

4. **Run the gate before closing**
   - Run the `tools/four-state-gate.ps1` "write-back freshness" checks (25.4), and address each WARN by name or explicitly judge it a false alarm — never silently

5. **Converge at the node**
   - At 15.1 close-out, distil the journal into current / changelog; monthly merge finished entries into `journal/archive/YYYY-MM.md`, keeping only the current month active

---

### IX. Session Recovery Protocol & Incremental Persistence Discipline (cross-platform handoff insurance)

> **Platform constraint (starting point)**: Current mainstream Agent platforms (WorkBuddy / Trae / Qoderwork, etc.) **cannot act on their own after a conversation interrupt** — the Agent process hangs on interrupt, and only wakes when the user restarts the session; it cannot rewrite BRIEF by itself while "no one wakes it". Therefore, phrasings like "auto full-sync BRIEF on abnormal session end" are **unimplementable** under this framework and must be redesigned as "trigger on recovery".

#### 9.1 Session Recovery Protocol (trigger point at "recovery")

Any Agent **re-taking over** this project (whether a new session, cross-platform switch, or post-interrupt recovery), the first step **must**:

0. **Determine the current environment (new in v1.12, multi-environment deployments)**: first consult the environment topology table (XXIII.23.2), use its "determination method" to confirm which environment this session is in, resolve this environment's real `{ROOT}` path, then proceed — **determine environment first, then compare timestamps**; single-machine single-directory projects skip this step (for them `{ROOT}` is always this repo root). **If the project has out-of-workspace deployment artifacts (v1.14)**, read the corresponding line's deployment manifest (XXIV.24.2) next, confirming live paths, workspace copies and "contains credentials" before acting; if the manifest is missing or has "Not covered" items, record them in the 17.2 UNKNOWN ledger rather than filling gaps from memory. **Exists-but-unreadable branch (v1.16)**: if a target file exists but cannot be read (cloud-sync on-demand placeholder, hydration failure, insufficient permission, etc.), **do not silently skip it or misjudge it as corrupted** — locate an authorized replica using the topology and run 23.4.1 before resuming affected writes, leaving a trace in that session's journal ("file X unreadable on this machine, switched to environment Y's copy"); if no copy is readable, record an UNKNOWN per 17.2 and report the blocker to the user rather than proceeding on guesses.
1. Read `BRIEF.md` (including the @context-root block; entry variants resolve via the @master `entry_file` declaration, see 26.3) and `context/current.md` (including the @context block);
2. Compare the last-updated times of both, confirm status consistency (v1.6: the contract-header `last_updated` field makes this comparison machine-checkable, see the 16.1 gate's timestamp-consistency check);
3. If inconsistency is found, or there is an unclosed in-flight task, first **reconcile** (confirm with the user if necessary), then start new work;
4. Do not assume "the last session ended normally" — treat file content as the sole authority.

> This protocol has passed real testing: a brand-new sub-Agent (no historical memory, forbidden from reading the platform memory directory) could correctly take over and produce the relay order using only BRIEF + @context blocks, proving the project is self-describing and portable.

#### 9.2 Incremental Persistence Discipline (root-cause governance)

- `BRIEF.md` / `context/current.md` are the project's **sole authoritative source of truth**;
- Upon completion of any task step, **immediately persist and update the corresponding file**; do not wait until session end to backfill;
- The conversation context (transcript) itself **has no authority** — the only thing truly lost is "what hasn't been written to a file yet, only lives in the conversation";
- As long as each step persists immediately, an interrupt at worst loses only the last in-flight step; after restart, just follow the `downstream` relay relationship in @context to continue. This is more reliable than "auto full-sync" because the latter also assumes the Agent is alive.

> **v1.15 lightweight landing spot**: an ordinary conversation does not need to touch `current.md` every time — append five journal lines under `project-context/journal/` per 25.2 and give the write-back declaration per 25.3 at delivery; distil everything into current / changelog at close-out (15.1). This way "persist every step" no longer rests on willpower; whether a gap exists is checked by 25.4's staleness detection against file facts, not the Agent's self-report.

#### 9.3 Scheduled automation patrol (optional, not required)

Automations on platforms like WorkBuddy run independently on schedule and do not depend on the current conversation. You can set a periodic check "are BRIEF and current consistent", but it **does not know "just interrupted"** — it is only a mechanical patrol, of limited value and may create noise. This framework **does not adopt it as the main solution**, only as a nice-to-have, at the user's discretion.

---

### X. Agent Work Norms (mandatory)

> The following rules target the AI Agent, to prevent it from polluting the project structure.

1. **Root-directory protection**
   - The project root may only contain: BRIEF.md, project-context/, {meeting-notes dir}/, and directories explicitly approved by the user
   - The Agent **must not** create temp scripts, test files, or intermediate products in the root directory

2. **Temp-file management**
   - All Agent-generated files (temp scripts, test output, intermediate caches) go into `project-context/.working/`
   - Actively clean temp files after task completion; `.working/` is not version-controlled
   - If an intermediate product needs to be kept, ask the user first about where to store it (follow the user's existing process-doc directory, e.g. `A01 中间文档/`, don't create a new coding system)

3. **File-creation principle**
   - Create new files only when the user explicitly requests or the project SOP requires
   - Prefer editing existing files over creating new ones; current.md / PROJECT_GUIDANCE.md use incremental edits, **avoid full rewrites**

4. **Incremental-update discipline**
   - Use Edit for targeted paragraph updates on status changes; do not use Write to overwrite the whole file
   - Full rewrite only on major structural adjustment or explicit user request

---

### XI. File Naming Convention

> Unified date format, to avoid naming chaos among collaborators. Separator may be `-` or `_`, but must be consistent within the project.

| File type | Naming format | Example |
|-----------|---------------|---------|
| Meeting minutes | `YYYYMMDD-topic-minutes.md` | `20260624-internal-division-minutes.md` |
| Meeting verbatim | `YYYYMMDD-topic-verbatim.md` | `20260624-internal-division-verbatim.md` |
| Deliverable | `YYYYMMDD-description-version.ext` | `20260630-construction-plan-v3.docx` |
| Reference | `YYYYMMDD-description.ext` | `20260515-some-bureau-letter.pdf` |

> Date format unified as `YYYYMMDD` (8 digits) for easy time-sorting and retrieval. Keep meeting topics short to avoid over-long filenames.

---

### XII. Tool & Script Dependency Portability (cross-machine) (new in v1.1)

> **Starting point**: BRF's "portability-first constraint" requires not only that *documents* be cross-platform readable, but also that the *tools, scripts, and configs the project needs to actually run* travel with the project. Otherwise, switching machines or sync environments leaves the docs intact but the toolchain broken, and a successor is still stuck.

#### 12.1 General principles (BRF hard constraints)

1. **Dependencies travel with the project**: Tools, scripts, and configs the project needs must live inside the project folder — never rely on "this PC already has it installed" or "this platform has it globally configured".
2. **No hardcoded usernames in paths**: Scripts must not hardcode absolute username paths like `C:\Users\Ryan\…`; use relative paths, or expand at runtime via `os.path.expanduser("~")`.
3. **No platform-specific directories**: BRF binds to no platform, so a project must **not** create platform-private hidden dirs like `.workbuddy/skills/` or `.obsidian/` to hold generic capabilities. If the project needs its own tool scripts, put them uniformly in `project-context/tools/` (plain files, cross-platform readable, synced with the project).

#### 12.2 Cross-machine deployment pattern: non-hidden carry + local regenerate

When a project flows across machines via NAS / cloud-drive sync tools, most such tools **exclude hidden folders by default** (`.workbuddy/`, `.obsidian/`, etc. won't sync). This creates a deterministic pitfall:

> If you stuff capability files (skills, snippets, configs) into hidden dirs, they simply won't sync to the new machine — the project arrives on the new box as a broken, limb-missing copy.

The pattern that works (validated across real projects):

- **Carry capabilities non-hidden**: Place the project's real dependencies (extraction scripts, CSS snippets, tool scripts) in **non-hidden** form inside the project (e.g. `project-context/tools/` or a non-hidden dir that ships with the capability), so the sync tool picks them up;
- **Regenerate hidden targets locally**: Platform-specific hidden landing spots (e.g. a platform that only recognizes a skill when placed under `.workbuddy/skills/`) must **not** be moved by sync. Instead, ship an in-project activation script (e.g. `deploy.py` or an `ensure_xxx()` function) that **regenerates these hidden targets locally** on first run on the new machine;
- **Source ships with the capability**: The "source" the activation script references (templates, snippet originals) must also travel with the project; the script only does the one job of "copy / generate into the platform-specific location".

#### 12.3 Declarative dependency management / cross-platform deployment checklist

Every BRF project should keep a "cross-platform deployment checklist" in `standards.md` (or a standalone file), splitting into two categories:

| Category | Meaning | Handling |
|----------|---------|----------|
| Carried with project | Tools / scripts / configs already in the project folder, works on copy | New Agent reads directly, no extra action |
| Needs fresh-environment install | Runtime deps (community skills, Python venv, platform plugins, etc.) not in the project | Annotate the **install method** (command / link); new Agent verifies item-by-item and installs on demand |

> This checklist is the new Agent's "health check" on takeover: first confirm the "carried" items are complete, then handle the "needs install" items — avoiding a silent missing dependency that breaks the project.

> **Division from the deployment manifest (v1.14)**: this checklist covers only **in-project** items (whether they travel with the package, how deps get installed); long-running services / startup items / generated artifacts **deployed outside the project space** are recorded by the deployment manifest in XXIV.24.2 (live path / purpose / workspace copy / restore method / contains-credentials). One asks "is the package complete", the other "what hangs outside the package" — they are not merged.

#### 12.4 File Encoding Convention (new in v1.6)

> **Starting point**: BRF's "portability-first constraint" requires documents to be cross-platform readable. Real-world testing found a common blind spot: native Windows PowerShell etc. decode UTF-8-without-BOM Chinese files using the system ANSI/GBK code page by default, producing mojibake — the same file renders fine in VS Code / GitHub / macOS / Linux, yet is "unreadable" in a native CLI. 12.1 rules out "hardcoded usernames in paths"; this section rules out "inconsistent file encoding".

- **Data files uniformly UTF-8 without BOM**: all `.md` and other data files use UTF-8 without BOM (safest cross-platform — GitHub / VS Code / macOS / Linux all recognize it by default).
- **Native CLIs declare encoding explicitly**: when reading UTF-8-without-BOM Chinese files in a native environment that defaults to non-UTF-8 (e.g. Windows PowerShell), always use `Get-Content -Encoding UTF8` explicitly, or the Chinese text turns to mojibake.
- **Scripts with Chinese literals need UTF-8 BOM**: Windows PowerShell 5.1 parses `.ps1` files using the ANSI code page when the file has no BOM, garbling Chinese literals — script files must be UTF-8 with BOM, or use English-only output internally.
- **Checklist addition**: the 12.3 deployment checklist can add a line "Carried with project: encoding convention (UTF-8 no BOM / explicit encoding in native CLI)" for the new Agent to verify on takeover.

#### 12.5 Path Representation Rules (new in v1.12, mandatory)

> **Starting point**: 12.1 rules out "hardcoded usernames in paths", but in multi-environment deployments (multi-machine / multi-copy / network sync), **environment-prefixed absolute paths** (`C:\…` / `E:\…` / `\\NAS\…`) hardcoded in documents and scripts create ambiguity on cross-environment takeover — the same logical file has different physical paths per environment, so an instruction "read `E:\…`" will fail or misjudge in another environment. These rules turn path representation from ad-hoc guessing into an explicit convention; the detailed version and determination discipline are in Chapter XXIII.

- **Logical paths first**: references to in-project files use logical paths (`{ROOT}/project-context/…`) or relative paths; logical names (`{ROOT}` / `{NAS}` etc.) are defined and resolved only in the environment topology table (23.2).
- **Bare absolute paths forbidden (mandatory)**: never write unannotated absolute physical paths (`C:\…`, `E:\…`, `\\NAS\…`, `/home/…`) in BRIEF / documents / scripts; the **only exception** is inside the environment topology table (mapping values are themselves declared paths), plus the "live path" column of the deployment manifest in Chapter XXIV (a runtime fact record, treated as the same exemption per 24.6, and the manifest itself is never published).
- **Cross-environment references must be annotated**: when a path really points to another environment, annotate the target environment's logical name (e.g. "read `{ROOT}/docs/x.md` (`DEV-desktop`'s `{ROOT}`)"), and confirm the path is reachable in this environment (network / sync) or mark it "pending sync".
- **Historical records are not silently rewritten**: absolute paths already written in existing documents are **facts** (that is where it actually happened), keep the original text + a note (e.g. "this path belongs to environment X; in the current environment resolve it via `{ROOT}`") rather than silently rewriting history.
- **Scripts/config cleaned up in parallel**: in-project scripts and config files are equally bound by these rules; check every file for hardcoded drive letters during rollout (12.1 + these rules executed together).

### XIII. Project Self-description Boost: Identity Snapshot + Takeover Checklist (new in v1.2)

> Source: a generic method abstracted from two practices of standardized skills — "meta-info self-description" (frontmatter: name / description / use-when) and "pre-publish testing". BRF itself does not adopt the skill wrapper (see project-space standards.md Ch. VII for positioning), but absorbs the standardization thinking — so that any project reads as "instantly understandable, takeover with a procedure" to a new Agent.

#### 13.1 Project Identity Snapshot (30-second takeover card)

At the top of every BRF project's `BRIEF.md`, place a pure-Markdown "project identity snapshot" (no YAML / hidden dirs; readable on any platform, visible at repo root) that answers at least four questions:

| Field | Question to answer | Purpose |
|-------|-------------------|---------|
| What it is | What is the essence of this project / this context | New Agent builds a mental model in 30s, avoiding mis-positioning |
| When to read deep | Under what circumstances should project-space details be read | Separates "apply the framework" from "maintain the framework" takers, skipping irrelevant reading |
| Minimum takeover action | The minimum must-read + must-do before touching anything | Prevents context drift from "editing before reading" |
| Prerequisites | Preconditions for running / publishing | Taker confirms the environment upfront, avoiding stalls on auth / toolchain |

> Key point: the snapshot parallels a skill's frontmatter, but **deliberately avoids YAML** — portability is BRF's first constraint, and YAML + platform-hidden dirs would break "pure Markdown + root-visible". Machine-readable metadata goes to the HTML-comment `@context-root` block; human / Agent-readable summary goes to the pure-Markdown snapshot; the two are complementary.

#### 13.2 Takeover Checklist (parallels skill pre-publish testing)

At the "Session Recovery Protocol" (Ch. IX), attach a "Takeover Checklist" that a new Agent **ticks item-by-item before acting**, paralleling the skill discipline of "tested before publish":

- [ ] Read `BRIEF.md` (incl. @context-root block) + current-status file (incl. @context block); their last-updated timestamps match
- [ ] Determined which track this instruction belongs to: project-space maintenance, or public-spec publishing (see dual-track declaration)
- [ ] Reconciled current status and in-progress tasks; no unclosed in-flight task (or already reconciled)
- [ ] If publishing: confirmed the three red lines — auth / scope / authorship
- [ ] If out-of-workspace deployment artifacts exist (v1.14): read the corresponding line's deployment manifest (`deploy-manifest.md`), confirmed live paths / workspace copies / contains-credentials, and is aware of the "Not covered" items
- [ ] Read the last 3 days of the session journal (`project-context/journal/`, v1.15; variant location per @master `journal_dir`, v1.16): knows where the previous session stopped and what open items it left, before acting
- [ ] If a file exists but is unreadable (cloud placeholder / hydration failure, v1.16): switched to a readable copy and left a journal trace, did not silently skip (9.1 Step 0)
- [ ] If this is a new project (v1.16): contract-header `brf_version` filled, `stage` is a one-line status, multi-environment projects have `environment` + topology table declared (birth check, 26.2)
- [ ] Clarified the downstream relay order of this change (which file moves next)

> This checklist makes the "Session Recovery Protocol" executable: turning "what to do on recovery" from a principle into a tick-action, lowering the chance a new Agent skips a step. It is also the acceptance criterion for new-Agent-takeover — if every item can be ticked, the project's self-description is proven adequate.

---

### XIV. Traceability & Decision Lifecycle (four-state model)

> **Starting point**: The real danger for a project is not that documents sit unused for a while — it is discovering, when you need to look back, that there is no evidence: you cannot explain why something was designed this way, nor tell whether an old problem has resurfaced. Trace first, then analyze. Requirement discussions, trade-offs, errors, fixes, and evaluation results from development should all be recorded structurally, not left only in conversation.

#### 14.1 The four-state lifecycle (each item belongs to exactly one state)

Every decision / issue / proposal / evaluation entry should explicitly belong to one of the four states below, and migrate explicitly when its status changes:

| State | Meaning | Entry condition | Typical landing file |
|-------|---------|-----------------|----------------------|
| **Open** | Issues still under discussion, assumptions, risks, to-verify items | Raised but not yet decided or verified | `current.md` "Open issues / assumptions / risks" section |
| **Decisions** | Decisions made, with rationale, owner, impact scope | Decided (with rationale) | `current.md` "Recent decisions" + `PROJECT_GUIDANCE.md` |
| **Resolved** | Issues solved, with fix method and corresponding regression case | Closed and verified | `current.md` issue clearance + `standards.md` "Pitfall records" |
| **Archive** | Superseded proposals / evaluations still needing traceability (retire ≠ delete) | Proposal replaced / feature deprecated / evaluation rejected | git tag / `handoffs/` / iteration "excluded items" |

> Key discipline: an entry belongs to exactly one state at a time. Open → Decisions → Resolved/Archive is the normal flow; the migration itself must also be persisted — no "ghost entries".

#### 14.2 Open state: make "not-yet-clarified / not-yet-verified" explicit

Open is the weakest link in most projects. It is deliberately decoupled from "in-progress tasks":

- The **task table** manages "what to do" (work clearly mandated to execute);
- The **open-issues table** manages "what is not yet clear / not yet verified" (assumptions, risks, open questions).

`current.md` should hold a dedicated section for: Assumption, Risk, To-verify. These items are not rushed to "just decide", but they must be visible — at retrospective they are the key evidence explaining "why we later changed direction".

#### 14.3 Decisions state: decision + rationale + owner + impact scope

BRF already mandates "decisions must record rationale" (see Ch. III `current.md` recent decisions). v1.3 further requires each decision to carry at least four fields: **content + rationale + owner + impact scope**.

- Owner: who made the call / who is responsible for execution;
- Impact scope: which files, modules, collaborators, or downstream projects are affected.

With all four present, a successor sees not just the conclusion but whether "this decision still holds" and "who is affected if I change it".

#### 14.4 Archive state: retire ≠ delete

Superseded proposals, deprecated features, and rejected evaluations move to Archive with "why retired" preserved — this is the baseline of traceability.

- Existing infrastructure already naturally serves Archive: `git tag` anchors historical versions, `handoffs/` stores historical deliverables, and the public-spec iteration's "excluded items" records "why something did/didn't enter the spec";
- Archived entries are **not deleted**; only the retirement reason and effective time are annotated, so that later "should the old proposal be revived" or "has the old problem resurfaced" can be checked against evidence.

#### 14.5 Raw evidence vs structured docs: division, not substitution

Platforms (Codex / Claude Code / local WorkBuddy, etc.) typically keep session logs locally. They can serve as **raw evidence** — letting another Agent analyze only user inputs, decision shifts, or failure paths. But chat logs **cannot substitute** for structured docs: docs read faster, have clearer boundaries, and suit team collaboration and version control better (consistent with Ch. IX "transcript has no authority").

> Practical point: raw session logs are the "reference raw draft"; the four-state docs are the "authoritative truth for collaboration". Run both in parallel — keep raw evidence, but don't be held hostage by it.

#### 14.6 Decision reversal record (new in v1.11): a disproven judgment ≠ a retired proposal

The Archive state carries "proposal superseded / feature deprecated" (retire ≠ delete). But a **reversed decision** is different: the proposal did not naturally age out — its **rationale was disproven** after challenge and verification, and the direction was replaced. The two semantics are not equivalent, and Archive cannot carry the full reversal information.

- **Reversal annotation format**: at the original record of the overturned decision, explicitly mark 「**Reversed (YYYY-MM-DD, reason)**」 and link the new decision (file + entry); never silently delete the original, nor keep only the new conclusion — otherwise the evidence chain of "why the direction changed" breaks;
- **Active wording cleanup**: once a reversal takes effect, conflicting stale wording in `current.md` / `PROJECT_GUIDANCE.md` is **updated immediately with the call**, leaving no lag that misleads successors (aligned with the spirit of 17.2 "no unconfirmed item silently rolls into the next handoff", extended from the information layer to the decision layer);
- **Division from Archive**: Archive governs "proposal retirement" (traceable, revivable); decision reversal governs "judgment disproven" (reason + destination annotated). Both can coexist for one event: the old decision plus its reversal reason is archived, the new decision enters Decisions state;
- **Division from the UNKNOWN Ledger**: 17.2 governs "whether a fact is confirmed" (information layer); this item governs "how an already-made decision, later disproven, is recorded" (decision layer). Unconfirmed fact → UNKNOWN; confirmed fact later overturned by new evidence → decision reversal.

> Example: in a design project, the AI's original recommendation of a "gravity-field base" was overturned by the owner after a physics check (~3.7×10¹² kg concentrated mass for 1 g at 5 m), replaced with "facility-dependent"; another decision, "orbital starbase platform", was overturned after competitor-case research (Nova Drift), replaced with "starship + near-orbit debris belt". Without an explicit reversal record, successors would read stale wording and misjudge the direction (this actually happened during that project's audit).

#### 14.7 Decision tiering criteria (new in v1.11): which decision goes to which record layer

Not all decisions weigh the same. Recording them all into one "decision table" buries direction-changing structural calls under in-design numerical tweaks, both drowning the key points and bloating the active context. Tier by impact:

| Tier | Criterion | Record layer |
|------|-----------|--------------|
| **Major decision** | changes scope / constraints / direction / methodology, or affects multiple downstream files | decision table + project-level decision timeline |
| **Regular decision** | call-point conclusions, environment confirmations | decision table |
| **Design-iteration detail** | numerical / shape / recipe evolution inside a design doc | only into the corresponding design doc / reference, not into the decision table |

> Self-check: ask "does this conclusion change how the project moves / its red lines / its methodology?" — yes = major; it only changes doc content = detail. Tiering chooses the **record layer**, not a weight of authority; small decisions may still need a trace (regular tier).

---

### XV. Four-state Patrol Checklist & Active-context Lightening (new in v1.4)

> **Source**: After v1.3 Ch. XIV made the Open/Decisions/Resolved/Archive lifecycle explicit, the BRF project space refactored its own `current.md` along the four-state model on 2026-08-14 (four-state view + archival of historical records). This "practice the advocated traceability first, then distill it into a generic method" exercise yielded two portable close-out disciplines — they pass the dual-track filter (domain-agnostic / no local-ops details / reusable by others) and enter this spec.

#### 15.1 Four-state Patrol Checklist (mandatory at iteration close-out)

At every iteration / project-phase close-out, self-check along Open→Decisions→Resolved→Archive. **All four states closed = the iteration is done**; any unclosed item must either be resolved this round or explicitly carried to the next (kept Open or annotated with Archive reason) — never "silently swallowed".

| State | Self-check question | Close criterion |
|-------|---------------------|-----------------|
| **Open** | Are there still unclosed assumptions / risks / to-verify items? | All handled: moved to Decisions (decided), Resolved (verified), or explicitly carried to next round with a trace |
| **Decisions** | Do all important decisions this round carry the four fields? | content + rationale + owner + impact scope complete |
| **Resolved** | Are resolved issues recorded and regression-verifiable? | fix method + regression case / verifiable evidence persisted |
| **Archive** | Do retired / superseded proposals keep "why retired"? | retirement reason + effective time annotated, not deleted |

> Key point: the checklist is the "operationalized close-out" of the v1.3 four-state model. It turns "trace first, then analyze" from a principle into a mandatory tick-action at iteration end, preventing half-done close-outs where "the version shipped but Open still hangs a pile of unclear things".

#### 15.2 Active-context Lightening (progressive-disclosure in practice)

The four-state archival exercise yields a second discipline: active files keep only "current state + pointer"; historical records are archived with originals intact.

- **Active files (e.g. `current.md`)**: keep only the current Open/Decisions/Resolved/Archive + pointers ("details in `PROJECT_GUIDANCE.md` Ch. X"), no piling of historical full text;
- **Historical archival**: build timelines, iteration-candidate full text, historical to-dos move into `PROJECT_GUIDANCE.md` (or `handoffs/`), originals kept intact, only removed from the active view;
- **Effect**: active files stay lean (new Agent focuses on the present), history stays traceable (consistent with v1.3 Archive "retire ≠ delete").

> Link to v1.3: lightening is not "discarding history" but moving it from the "active sightline" to the "archive layer" — satisfying progressive disclosure (Layer 4 on demand) while holding the four-state traceability baseline.

#### 15.3 Link to the publish flow (release gate)

The four-state patrol checklist is the "release gate" of iteration close-out: before writing the public-spec text, run the 15.1 check once — Open has no leftovers, Decisions four fields complete, Resolved/Archive traceable — then proceed to dual-track Step 4 (write `handoffs/` text → bump README → push to GitHub with tag). This closes the loop between v1.3 "traceability" and v1.4 "close-out self-check", and is exactly how this spec's own v1.4 release was practiced.

**Pre-release desensitization check (new in v1.13, a content item of the release gate)**: four-state closure only guarantees "state traceability", not "content is safe to publish". Before any external release / public distribution (public repo, public share, a marketplace others can read), run an additional desensitization pass alongside the 15.1 check; it is not mandatory for internal-private projects kept only on this machine or an intranet sync.

- **Checklist (go through item by item)**:
  1. **Credentials**: API keys / tokens / passwords / private keys / connection strings must not appear in the released version;
  2. **Intranet identifiers**: intranet IPs, intranet hostnames, local account/machine names inside shared paths, unpublished service addresses;
  3. **Personal privacy**: phone numbers, emails, home address, family/colleagues' names and relationships;
  4. **Bare absolute paths**: tied to 12.5 path rules — in the released version, local absolute paths either become logical paths or are desensitized (see below).
- **Reversible placeholders**: keep true values in the local working copy; in the released version replace sensitive values with neutral placeholders (e.g. `<API_KEY>`, `<intranet-host>`, `<name>`). The placeholder-to-true mapping stays local-private only and **never enters the released version**, so the public copy stays publishable while the local copy can be restored.
- **Boundary**: desensitization is a one-time check before release, and **the manual item-by-item pass is the baseline**; machine scanning is an optional read-only aid (v1.17, see the desensitization machine check in 27.2) — it only helps discovery, never replaces the manual pass, never auto-rewrites. Sensitive content inside historical records is handled per 12.5 ("keep original + annotate"), never silently rewritten in the released version.

> **Internal sync is out of scope here (v1.14)**: this section governs "outbound" only. Internal / multi-machine sync projects are not forced to desensitize, but **credential-bearing deployment artifacts** remain bound by XXIV.24.5 "no-mirroring of credentials" — credential snapshots must never be copied into any sync directory (Drive / cloud drive / private repo), whether or not that directory is public.

#### 15.4 Reference-doc version status (new in v1.11): when `references/` piles up multiple versions, which one is current must be decidable

Active-context lightening governs "active files vs archival". But the `references/` layer has another problem: **multiple versions of the same topic stacked** (draft v0.1 / v0.2 / plan A / plan B), leaving a successor unable to tell which is the currently valid version, possibly executing against a stale doc. Hence this version discipline for reference docs (design docs / drafts / plans / roadmaps etc.):

- **Four status values** (annotated in the file header or the index):
  - `draft` — not finalized;
  - `current` — currently valid version;
  - `superseded` — replaced (must state "by which file");
  - `archived` — mission complete, kept for reference;
- **Supersession-chain pointer**: a superseded file must state its destination (`superseded by <file>`), keeping the version chain traceable;
- **Index marks the current version**: the BRIEF / index must mark the currently valid version, so a successor does not default to the earliest-persisted copy (pitfall: in one project the v0.1 draft was labeled "pending final review" while actually already replaced by v0.2; the successor was misled during audit).

> Applicability boundary: only reference docs whose "multi-version stacking affects execution" need this discipline; single-version ordinary materials need not label for labeling's sake. Relation to 14.6: 14.6 governs "decision overturned"; this item governs "document version replaced" — decision reversals often accompany doc generations, but they are different record objects.

---

### XVI. Four-state Readiness Gate & Platform Entry Adapter (new in v1.5)

> **Source**: 2026-08-17 GitHub competitive research (cursor-memory-bank 3,055★ / my-claude-code-setup 2,585★ / roo-code-memory-bank 1,677★ / RooFlow 1,232★ / memory-bank-mcp 916★ / BMAD-METHOD 51,966★ / OpenSpec 65,078★). After the BRF project space shipped the "Four-state Patrol Checklist" in v1.4, it studied the "IDE event auto-update + UMB manual fallback" of the Memory Bank family and the AGENTS.md/CLAUDE.md platform-entry conventions, and distilled two portable enhancements — both pass the dual-track filter (domain-agnostic / no local-ops details / reusable by others) and enter this spec.

#### 16.1 Four-state Readiness Gate (machine-verifiable handoff)

v1.4's "Four-state Patrol Checklist" is a manual tick-action. v1.5 upgrades it into a **machine-verifiable handoff readiness gate**: a lightweight validation script that, on save / close-out, automatically checks Open/Decisions/Resolved/Archive closure and emits a readable "readiness report" — turning "a human remembers to tick" into "a machine checks for you".

- **Form**: a plain-file script in `project-context/tools/` (Shell / Python / PowerShell all fine), cross-platform readable and carried with the project (see v1.1 Ch. XII); bound to no IDE and not requiring a runtime — run it manually if you have none, run it one-click if you do.
- **Gate logic** (BRF specifies *what to check* and *what to output*, not the language): parse the four-state markers in `current.md` and judge item-by-item:

  | State | Gate check | Close criterion |
  |-------|-----------|-----------------|
  | **Open** | Are there still unclosed assumptions / risks / to-verify items? | All handled (moved to Decisions / Resolved, or explicitly carried to next round with a trace) |
  | **Decisions** | Do this round's decisions carry the four fields? | content + rationale + owner + impact scope complete |
  | **Resolved** | Do resolved items have a fix method + verifiable evidence? | fix method + regression case / evidence persisted |
  | **Archive** | Do retired items keep "why retired"? | retirement reason + effective time annotated, not deleted |
  | **Timestamp (v1.6)** | Do BRIEF and current's contract-header `last_updated` match? | both carry explicit `last_updated` and the values match (step 1 of the 9.1 recovery protocol becomes machine-checkable) |
  | **Document-health smells (v1.7)** | Any dangling links / leftover placeholders / missing required fields / open UNKNOWNs / oversized active file? (see 17.5) | ERROR-class cleared, WARN-class explicitly addressed (ERROR blocks; WARN only advises) |
  | **Process-flexibility self-check (v1.8)** | Do in-flight tasks declare takeover intent and size tier? Do heavy tasks declare a standards alignment check? (see 18.4) | Light/Medium may skip; Heavy must declare explicitly (WARN only, non-blocking) |
  | **Write-back freshness (v1.15, upgraded v1.16)** | Does `current.md`'s `last_updated` lag the newest mtime in the project? Is there no journal entry for the day? Is write-back in a gap? **Is BRIEF's mtime newer than the latest journal entry? Does `stage` contain a date newer than `last_updated`?** (see 25.4) | WARN only, **reports but never writes**; reverse stage-date distortion is ERROR (criteria rest on persisted facts, not the Agent's self-report) |
  | **Birth quality (v1.16)** | Is `brf_version` present in the project-root contract header? Does `stage` exceed the one-line advisory? Is an entry variant declared via `entry_file`? (see 26.2) | Missing `brf_version` ERROR (except the framework itself); overlong stage WARN; reports but never writes |
  | **System patrol (v1.16, cross-project)** | A `brf-patrol`-style script scans all project roots and emits a health table (entry / version field / freshness / journal / gate presence), complementing the per-project gate (see 26.1) | WARN/ERROR summary, **reports but never writes** |

- **Output**: a "readiness report" — which states are closed, which have gaps, gaps located to the line — for use before publishing (echoing the 15.3 release gate) or at any checkpoint.
- **Link to publish flow**: the 15.3 release gate upgrades from "manual patrol" to "manual or scripted gate" — the gate's "four states closed" output is one of the publish preconditions.

> Key point: the gate is the "operational re-upgrade" of the v1.4 checklist, not a new dependency. BRF dictates no script language, only "what the gate checks + what it outputs"; the implementation is project's choice, following the plain-file + cross-platform-readable pattern of `tools/publish.ps1`. **All `tools/*.ps1` paths mentioned in this spec are reference implementations living in the BRF project space itself; they are not shipped in the public release package (which stays pure Markdown). Readers may implement the defined checks and output format in any language without obtaining these scripts.**

- **Minimal reference implementation (v1.6, enhanced in v1.7/v1.8)**: the BRF project space itself ships `tools/four-state-gate.ps1` (PowerShell, plain file + cross-platform readable, **not shipped in the public release package**) — it parses `current.md`'s four-state markers + compares contract-header `last_updated` + checks file-encoding health, and emits a "readiness report"; verified on 2026-08-31; **v1.7 adds the document-health smell family (see 17.5: dangling links / leftover placeholders / missing required fields / open-UNKNOWN count / active-file oversize, split ERROR/WARN), verified on 2026-09-01; v1.8 adds the process-flexibility self-check family (see 18.4: takeover-intent / size-tier markers + standards-alignment declaration, WARN only), verified the same day**. New projects may follow this implementation or choose their own language (Shell / Python / PowerShell all fine); BRF only dictates "what to check + what to output", not the language. **From v1.16** the script adds the "birth quality" (brf_version presence / stage length) and "write-back gap upgrade" (BRIEF mtime newer than journal, reverse stage-date distortion) families; cross-project breadth patrol is a separate `tools/brf-patrol.ps1` (26.1).

#### 16.2 Platform Entry Adapter (BRIEF⇄AGENTS.md/CLAUDE.md bidirectional mapping)

BRF's single entry is BRIEF (plain Markdown, platform-agnostic). But mainstream coding-Agent platforms (Cursor / Claude Code / Roo Code, etc.) auto-read `AGENTS.md` / `CLAUDE.md` as the project entry at session start. A BRF project that maintains only BRIEF misses these platforms' "auto-takeover" channel. The platform entry adapter fixes this — **without replacing BRIEF's authority, but adapting BRIEF to each platform's entry**.

- **Single source of truth unchanged**: BRIEF remains the sole authoritative entry; `AGENTS.md` / `CLAUDE.md` are **derived views** (generated from BRIEF, not a second system).
- **Bidirectional mapping spec** (pure Markdown, usable independently of BRF's internal context):

  | BRIEF section | Maps to platform entry | Note |
  |---------------|------------------------|------|
  | Identity Snapshot (v1.2 13.1) | Platform entry top "Project Overview" | 30-second takeover card sinks as-is |
  | File Organization + File Index (BRIEF II/IV) | "Project Structure / Key Files" section | Tells the platform Agent which files to read first |
  | Session Recovery Protocol + Takeover Checklist (Ch. IX/XIII) | "Work Rules / Takeover Steps" section | Makes the platform Agent also follow the recovery protocol, not assume auto-sync |
  | Current Status + Recent Decisions | "In-progress / Recent decisions" section (optional, refresh periodically) | Platform-side Agent also sees current progress |
  | Session-level write-back contract (v1.15, Ch. XXV) | "Working rules / handoff steps" section | Platform-side sessions start already bound to "five-line journal + write-back declaration", no user reminder needed |

- **One-click produce / recover**: ship a script or documented steps in the project to generate `AGENTS.md` / `CLAUDE.md` from BRIEF (forward), and merge platform-side manual edits back into BRIEF (reverse, optional) — on recovery, BRIEF wins, avoiding dual-source drift.
- **Does not violate the de-platform-binding red line**: the adapter is a "mapping layer", not a "replacement layer" — the core is still plain-Markdown BRIEF; the mapping rules themselves are platform-agnostic plain text that merely describe "how to dock with a platform's entry". It solves the pain of "BRF projects can also enjoy platform auto-takeover" rather than binding BRF to any platform.

> Key point: `AGENTS.md` / `CLAUDE.md` are "platform-side BRIEF mirrors", not a second source of truth. BRIEF always wins; the adapter only translates and syncs.

#### 16.3 Deliberately excluded: full IDE auto-sync hooks

Competitors (the Memory Bank family) widely use "IDE event auto-update + UMB manual fallback" for context relay. BRF **does not bring "real-time listening to session events to auto-rewrite BRIEF" into the public spec** — reasons: ① listening to platform session events needs platform-specific hooks, violating BRF's "de-platform-binding" first constraint; ② single-platform hooks would work but bind BRF to that platform, contradicting the meta-framework positioning. BRF already has the "session recovery protocol + incremental persistence + takeover checklist" trio against interrupt / loss; full auto-sync is a nice-to-have, not a must. This direction stays as a **project-space experiment**, not in the public spec; if pursued later, prefer a "platform-agnostic relay protocol" over a "platform-specific hook".

---

### XVII. Handoff Trustworthiness: Validation Statement, UNKNOWN Ledger, Five Handoff-quality Questions & Capacity Threshold (new in v1.7)

> **Source**: a 2026-09-01 GitHub external benchmark (agent-handoff-skill's validation/risks, waggle's defect taxonomy for "bare-path handoff", katalint's handoff-doc linter, etc.; the BRF project space keeps the full research memo). The v1.5 gate and v1.6 timestamp/encoding made handoff ***formally* machine-checkable**, but the benchmark uncovered a layer not yet covered: a filled four-state table and matching timestamps only prove "document form is complete" — they do not prove "the content deserves the next Agent's trust". A conclusion may be a mere unverified claim, an assumption may travel downstream as if confirmed, and the handoff may carry dead links and placeholders. This chapter adds the layer of "**trustworthy content**": four sections plus a gate hook, all passing the dual-track filter (domain-agnostic / no local-ops details / reusable by others), all delivered in pure Markdown and generic checks, with no runtime or platform dependency.

#### 17.1 Validation Statement (a "done" must carry "how verified / what is not")

Problem: a handoff says "done / fixed / shipped", yet the next Agent cannot tell whether it was truly verified or merely claimed. Rule: **every completion-class conclusion carries a lightweight validation statement** with four fixed parts; a missing part counts as "verification incomplete":

| Part | What to write |
|------|---------------|
| **Conclusion** | What was done and the result (one falsifiable sentence) |
| **How verified** | How it was verified — command / test / re-read / manual check; must be reproducible |
| **Result** | What was actually observed — pass / fail / key numbers / evidence pointer |
| **Not verified** | What was not verified, why, risk and suggestion (explicitly leave blank; write "none" if so) |
| **Reconstructability (v1.14)** | Can this conclusion / artifact be reproduced on a clean machine? Yes = the minimal step pointer; No = which pieces are missing (interpreter / packages / registrations / credentials / device-side config), and record them in the 17.2 UNKNOWN ledger |

Template (pure Markdown, paste directly into current / the relay baton):

> Validation statement
> · Conclusion: (what was done, result)
> · How verified: (command / test / re-read path; reproducible)
> · Result: (actual observation: pass / fail / numbers / evidence pointer)
> · Not verified: (what wasn't, risk, suggestion; "none" if nothing)
> · Reconstructability: (reproducible on a clean machine? if not, what's missing and which UNKNOWN entry covers it)

> Key point: the validation statement separates "claim" from "evidence". **A not-verified item is not a deduction — hiding it is.** Writing "what wasn't verified" explicitly is what stops the next Agent from treating the unverified as established.

#### 17.2 UNKNOWN / To-confirm Ledger (assumptions must not travel as facts)

The most dangerous thing in a relay chain is not "not knowing" but passing the previous baton's **assumption** downstream as a **confirmed fact**. Rule: keep an explicit UNKNOWN ledger in the active context (`current.md` / relay baton), registering item-by-item every assumption, unknown, decision-to-make, and pending external acknowledgement:

| Item | Type | Status | Basis / next step | Owner |
|------|------|--------|-------------------|-------|
| (what to confirm) | assumption / unknown / to-decide / pending-reply | to-confirm / confirmed / ruled-out | basis or confirming action | who |

Three hard rules: ① a key fact written into the body whose source is **inference rather than confirmation** must also enter the UNKNOWN ledger; ② before closure, body conclusions use "tentative / to-confirm" wording, never stated as settled; ③ at iteration close-out handle each row — flip to "confirmed" (add basis) or "ruled-out" (add reason) or explicitly carry it to the next round by name — **no "to-confirm" row may silently roll into the next baton**.

> Relation to the four states: UNKNOWN is orthogonal to Open — Open tracks "is the item closed", UNKNOWN tracks "is the fact confirmed". An item can be Open-closed while one of its data points remains an unconfirmed assumption; both must be explicit.

#### 17.3 Five Handoff-quality Questions (the quality gate of one hand-off action)

v1.4 §15.1 is a four-state patrol at "iteration close-out"; this section is five questions run **before each time a handoff artifact is passed to the next baton (human or Agent)**, targeting "can this be trusted and understood":

| # | Ask yourself | Typical failure |
|---|--------------|-----------------|
| 1 **Attribution** | Can every key conclusion be traced to "who produced it, on what basis"? | sourceless assertions, "reportedly / probably" |
| 2 **Fit & density** | Does the level of detail match the takeover scenario? | dumping the whole text to a local-only taker; or one sentence where detail is due |
| 3 **Freshness** | Any stale content? Are timestamps / pointers still valid? | links to moved/deleted files, outdated state |
| 4 **Next step** | Are the next action and owner clear? | only "keep going", without saying what or who |
| 5 **Reachability** | Is it readable off this machine? | private absolute paths, private deps, links openable only on this machine |

> Division of labor with 15.1: the four-state patrol tracks "is the project state closed"; the five questions track "is this handoff trustworthy and easy to take". The former runs per project phase, the latter per hand-off action; they stack. For the receiver-side "blank-session acceptance" see 27.4 — this section is the hander's quality gate, 27.4 is the taker's acceptance gate; the two ends correspond.

#### 17.4 Active-context Capacity Threshold (quantifying 15.2 lightening)

v1.4 §15.2 asks that "active files keep only current state + pointer", but relies on self-discipline. This section gives an actionable **advisory line** (suggested default; a project may customize it in `standards.md` or the contract header):

- **Threshold**: a single active-context file (`current.md` / relay baton) beyond **~500 lines or 32 KB** triggers an "archive & split" signal (WARN, not a hard error).
- **Action when triggered**: historical full text (full build timelines, closed iteration candidates, stale to-dos) moves to the archive layer (`PROJECT_GUIDANCE.md` / Archive); the active file keeps only current state + pointers — turning 15.2 from discipline into "warn on overflow".
- **Why only warn, not auto-split**: auto-chunking / index databases create cross-file stitching burden and runtime dependencies; BRF only reminds a human to archive on overflow, holding the pure-Markdown, zero-dependency red line. The numbers are a starting point to calibrate per project (the calibration itself goes into the UNKNOWN ledger, see 17.2).
- **One-line `stage` advisory (v1.16)**: the `stage` field in `@master` should be ≤120 characters (a one-line status); beyond that, WARN and move the narrative to `current`. The entry is must-read every session, so piling hundreds of words into stage directly raises takeover cost, and its date framing easily drifts from `last_updated` (Ch. II stage constraint, 25.4 gap criteria, 26.2 birth check).

#### 17.5 Gate hook: the document-health smell family (candidate D)

Making 17.1–17.4 machine-checkable: beyond four-state / timestamp / encoding, the 16.1 gate gains a "handoff document-health smell" family that scans active-context files:

| smell | What it checks | Level | Maps to |
|-------|----------------|-------|---------|
| **Dangling link** | Does a Markdown relative link / relative path point to a file that actually exists (excluding http(s), #anchors, mailto)? | ERROR | 17.3-3 Freshness |
| **Leftover placeholder** | Unclean placeholders: TODO / TBD / FIXME / XXX / 待补充 / 待定 / 待填写 | WARN | 17.1 (state unverified explicitly, don't leave an empty placeholder) |
| **Missing required field** | Are contract-header required fields (role / last_updated, etc.) and decision fields empty? | ERROR | 16.1 / 17.1 |
| **Open UNKNOWN** | Count of "to-confirm" rows in the UNKNOWN ledger (must be addressed by name at close-out) | WARN | 17.2 |
| **Active file oversize** | Does the active file's lines / KB exceed the 17.4 threshold? | WARN | 17.4 |
| **Write-back staleness (v1.15)** | Does `current.md`'s `last_updated` lag the newest project mtime; is there no journal entry for the day; is write-back in a gap | WARN | 25.4 |
| **Birth quality (v1.16)** | Project-root contract header missing `brf_version` (except the framework itself); `stage` over the one-line advisory; entry variant not declared via `entry_file` | Missing field ERROR / overlong & undeclared WARN | 26.2 |
| **Write-back gap upgrade (v1.16)** | BRIEF mtime newer than the latest journal entry; `stage` contains a date newer than `last_updated` | Former WARN / latter ERROR | 25.4 |

Two levels: **ERROR must be cleared to pass the release gate** (dangling links / missing required fields directly mislead the next Agent); **WARN only advises, never blocks** (placeholders / UNKNOWN count / oversize are left to human judgment on whether to handle this round), so noise does not drown the signal. For the minimal implementation see 16.1's `four-state-gate.ps1` (v1.7 includes this family; plain file, zero dependency).

#### 17.6 Deliberately excluded: take the ideas, not the heavy implementations

Present in the external benchmark but **not** brought into the public spec: token-budget scheduling and MCP read-telemetry, vector memory stores (embedding / retrieval), multi-Agent orchestration code frameworks, JSON manifests and file fingerprints, auto-chunking and all installers / scaffolds — they either bind to a specific runtime/platform or turn a pure-Markdown method into a code system that must be deployed, violating the first constraint of "pure Markdown, zero external dependency, de-platform-binding". BRF takes only the underlying ideas (freshness, attribution, capacity, explicit unknowns) and lands them with plain-text structures and one lightweight check.

> Chapter point: v1.6 made handoff "***formally* verifiable**", v1.7 makes it "**content-trustworthy**" — the validation statement supplies evidence, the UNKNOWN ledger quarantines assumptions, the five questions govern each hand-off's quality, the capacity threshold protects takeover density, and document smells make all of the above machine-checkable; no new platform or runtime dependency is added.

### XVIII. Process Flexibility: Tiered Takeover & Task Routing (new in v1.8)

> **Source**: a 2026-09-01 GitHub external benchmark — BMAD-METHOD's "right-sized process" (flow depth adapts to workload), repo-context-ledger's takeover-intent classifier ("understand / tweak / normal change / continue"), github/spec-kit's constitution (project constitution + per-phase alignment back-check). After v1.7 landed "Handoff Trustworthiness", the BRF project space distilled these three mechanisms into portable enhancements — solving "every task runs the same full pipeline, small tasks feel heavy". All pass the dual-track filter (domain-agnostic / no local-ops details / reusable by others).

v1.5→v1.7 made handoff *formally* machine-checkable and *content* trustworthy, but the recovery protocol was still a **single path**: every takeover ran the same full pipeline. v1.8 upgrades it to a **tiered path** — the taker first judges "what am I here for" (intent) and "how big is this job" (size), then decides how much to read and how deep to go; meanwhile standards is promoted from "a list of do-not-change rules" to "the project constitution", anchored by alignment checks so that elasticity never drifts out of control.

#### 18.1 Takeover-intent classification (decides how much to read)

Right after step one, the taker judges what this visit is for, then decides reading depth; when intent is ambiguous, clarify rather than guess (from repo-context-ledger's intent classifier).

| Intent | Meaning | Minimal reading set | Persistence requirement |
|--------|---------|--------------------|-------------------------|
| Understand | Read-only: clarify / report / explain / evaluate | BRIEF + current (mandatory) | Usually none |
| Tweak | One-point small edit: a value / a copy / a format | BRIEF + current + target file | Persist that change + one-line note |
| Change | Substantive change touching structure / scope / multiple files | BRIEF + current + standards + relevant files | Full incremental persistence + four-state record |
| Continue | Resume an in-flight task: restore context and carry on | BRIEF + current + last round's Open/UNKNOWN | Update Open/UNKNOWN/Decisions |

> Relationship with the 9.1 recovery protocol: the protocol is "the mandatory first step of any takeover" (read BRIEF + current, compare timestamps, reconcile); intent classification is "the second step" — it decides how deep this baton should read. Light intents may skip heavy reading, but the protocol's first step is never skipped.

#### 18.2 Task-size tiering (decides how deep to go)

Choose process depth by workload (from BMAD's right-sized process: small changes go straight to build; complex work gets deep planning).

| Tier | Applies to | Process depth | Mandatory actions |
|------|-----------|---------------|-------------------|
| Light (L) | Tweak-level, single point, low impact | Direct, little documentation | Persist change + one-line note |
| Medium (M) | Change-level, one file or a small multi-file scope | Incremental persistence + four states | Four-state closure + incremental persistence |
| Heavy (H) | Cross-stage, high impact, touching spec / structure / release | Full pipeline | Validation statement (17.1) + UNKNOWN ledger (17.2) + four-state closure + standards alignment (18.4) |

Principle: process depth follows **task size**, not "whether the project is important"; the same method covers weekend prototypes and long-lived systems. Tiering is a **labour-saving option**, not a loosening of discipline — Light/Medium "less documentation" means fewer formal docs, but changes must still be persisted and records must still leave a trace.

> **Distinct from project admission tiers (v1.16)**: the L/M/H here grades a **single task's** size; 26.2's "full BRF / lightweight / registered-variant" grades the **whole project's** admission (whether it adopts the full four-state kit). The two are orthogonal: a Heavy task inside a lightweight project still runs the H pipeline, and a Tweak inside a full-BRF project still runs the L pipeline.

#### 18.3 Takeover-depth routing table (intent × size → must-read + may-skip)

| Scenario (intent × size) | Minimal must-read set | May skip | Mandatory wrap-up |
|--------------------------|-----------------------|----------|-------------------|
| Understand × L/M | BRIEF + current | standards / PROJECT_GUIDANCE / history | None (read-only) |
| Tweak × L | BRIEF + current + target file | standards / PROJECT_GUIDANCE / full four states | Persist + note |
| Tweak × M | BRIEF + current + standards + target file | PROJECT_GUIDANCE history | Persist + recheck Open/UNKNOWN |
| Change × M | BRIEF + current + standards + relevant files | PROJECT_GUIDANCE history | Four-state closure |
| Change × H | Full read (BRIEF + current + standards + PROJECT_GUIDANCE + references as needed) | None | Validation statement + UNKNOWN + standards alignment + four-state closure |
| Continue × M/H | BRIEF + current + last Open/UNKNOWN + relevant files | Unrelated history | Update Open/UNKNOWN/Decisions |

> The routing table is a "suggested default", not a hard rule: trimming is allowed when context windows are tight or the task boundary is clear, but **trims must be stated explicitly** (to prevent silently skipping key checks).

#### 18.4 standards as constitution & alignment check (the anchor that keeps elasticity from drifting)

- **standards is the project constitution**: it carries the project's immutable principles (naming / red lines / positioning / lessons learned), **append-only, never edited** (see Ch. VII update rules); no change may violate a constitutional clause.
- **Alignment check**: a Change × Heavy task must run a "standards back-check" at wrap-up — does this change touch any constitutional clause? If so, explicitly declare "aligned / how aligned"; if the constitution itself genuinely needs revision, follow the append-only flow (add a clause, never edit an old one).
- **Machine-checkable landing (v1.8)**: the gate adds a "process-flexibility self-check" — do in-flight tasks declare takeover intent and size tier (`intent=… · size=…`)? Does a heavy task's wrap-up declare a standards back-check? Both are WARN-only, non-blocking (Light/Medium may skip).
- Intent and size are **self-declared by the taker** (written into the current.md task row or a Decision record); the gate only reminds "you didn't declare it", it does not judge whether a task is Light or Heavy — tiering is a rule, not a classifier outsourced to a machine.

#### 18.5 Division of labour with existing chapters

| Chapter | Governs | Relationship to this chapter |
|---------|---------|-----------------------------|
| 9.1 Recovery protocol | Takeover step one (read BRIEF+current, compare timestamps, reconcile) | Not replaced; intent classification is step two |
| 15.1 Four-state patrol | Full self-check at iteration close-out | "Heavy" here forces the full four states; Light/Medium may trim but must not break four-state closure |
| 17.1 / 17.2 | Validation statement / UNKNOWN ledger | Mandatory for "Heavy"; Light/Medium may lighten as needed |
| 17.4 Capacity threshold | Active-file volume | With tiering lightening the load, Light/Medium tasks write less and naturally control volume |

#### 18.6 Deliberately excluded: tiering is a rule, not a platform service

From the benchmark, "task-size auto-scorers / platform auto-tiering hooks / multi-expert review scripts / auto task-decomposition toolchains" — they either introduce runtime dependencies, bind to a platform, or belong to Direction ③ (artifact decomposition chain). BRF **does not adopt** them: tiering is judged and self-declared by the taker (human or Agent) per this chapter's rules, and the gate only emits a light WARN reminder. Landing is plain Markdown + generic checks — zero dependency, de-platform-bound.

> Chapter point: BRF moves from "one pipeline fits all" to "tiered takeover by intent and size" — intent classification decides how much to read (18.1), size tiering decides how deep to go (18.2), the routing table gives default combinations (18.3), and the standards constitution keeps elasticity from drifting (18.4); the recovery protocol remains the default full path, tiering is a labour-saving option that does not relax persistence and traceability discipline; plain Markdown, zero dependency.

### XIX. Multi-Agent Parallel Collaboration: Isolation, Single-writer & Merge Discipline (new in v1.9)

> **Source**: a real test where **three Agent sessions worked the same project in parallel** (external to this project), producing three classes of genuine failure — ① **silent file-level overwrite**: two Agents ran "read → modify → write" on the same file, the later writer silently overwrote the earlier one with no warning; ② **relay docs written concurrently**: both sides alternately wrote `current` / `changelog`, so versions contradicted each other, entries cancelled each other out, and attribution scrambled — at one point "my commit swept in the other side's uncommitted changes", alongside commits of unknown origin; ③ **runtime interference**: parallel service starts / writes to the same data file, fighting over ports and data. Distilled and de-duplicated into this spec through the dual-track filter (domain-agnostic / no local-ops details / reusable by others).

The recovery protocol (9.1) and the update SOP (Ch. VII) carry a **never-stated assumption: at any given moment, only one writer holds the baton**. Under single-Agent sequential relay that assumption holds naturally; once several Agent sessions work the same project in parallel, it breaks — and **no clause in the spec covered the gap**.

What v1.9 adds is precisely the explicit statement of that assumption. The problem this chapter solves is not "how to orchestrate multiple Agents" — that is an orchestration framework's job — but: **how to keep relay docs and work artifacts from being destroyed by each other while running in parallel**.

#### 19.1 Applicability and prerequisites

| Scenario | Do you need this chapter? | Notes |
|----------|---------------------------|-------|
| Single Agent, sequential relay (cross-session / cross-platform) | **No** | The existing recovery protocol is enough |
| Multiple Agents in **read-only** review (critique / benchmarking / parallel research) | Partly | Only 19.3 single-writer applies (read-only anyway) |
| **Two or more Agents editing the same project in parallel** | **Yes** | All hard rules in this chapter apply |

Two prerequisites:

1. The project is under **version control**, or uses any tool offering "multiple copies + version snapshots + explicit merge". For an unversioned project, fix that first — otherwise nothing here can land.
2. Participants agree on who is the **mainline owner** — the only person with the right to merge into the mainline.

> Relationship to existing chapters: Ch. XVIII "Process Flexibility" governs how **one** Agent adjusts takeover depth by intent and size; this chapter governs **isolation and mutual exclusion across several** Agents. They complement rather than overlap: first ask how many are working in parallel (this chapter), then how deep each should go (Ch. XVIII).

#### 19.2 Physical copy isolation

**Principle (mandatory)**: each Agent uses an **independent working copy + independent branch**; never share one working directory. The primary copy keeps the **integration line**. A branch may be checked out by only one working copy at a time.

**Replaceable implementation example (using one version-control tool; not a binding)**: create one working copy per Agent and branch off (`git worktree add <path> -b <branch>`). Working copies may live **inside the project** (e.g. `.worktrees/<id>/`) and be added to version-control ignore, so parent directories stay clean.

> Any tool providing "multiple copies + version snapshots + explicit merge" can carry this chapter; **this mechanism must not be bound to a specific tool**, or it violates BRF's de-platform-binding red line.

#### 19.3 Single-writer principle for shared relay docs

Single-writer ownership is transferable and scoped to the same shared file during the same write interval. Any eligible maintainer may take over. The outgoing writer stops writing and hands off the last baseline and pending changes. The successor verifies them under 23.4.1 before writing.

`BRIEF` / `current` / `changelog` / `standards` are **single-writer files** — at any moment only the mainline owner may modify them.

- Working copies are **forbidden** to touch these four directly; each Agent writes its output into **its own dedicated handoff file** (e.g. `handoffs/pending-<id>.md`), which the mainline owner folds in after merging.
- Rationale: these four files are the project's **shared consensus view**. Any unilateral edit by a copy turns into a *semantic* conflict at merge time, not a textual one — a tool can merge lines, but it cannot decide which of two contradicted versions counts.

> This is also the engineering argument behind Ch. I's "BRIEF as the single entry authority": once the consensus view is double-written, it stops being the authoritative source and every later taker is left guessing which copy to trust.

#### 19.4 Claim-by-declaration (lightweight exclusion) and its limits

Three hard rules:

1. **Claim-by-declaration**: before starting, write into your handoff file which files this round will touch;
2. **One file, one owner**: if the target is already claimed by someone else, do something else or talk first — never write over it;
3. **Merge frequently**: make claims and artifacts visible early instead of batching everything into one final merge.

Standard action order: **sync with mainline → declare the files you will touch → then act**.

> **The limit must be stated explicitly**: this mechanism provides **no real-time mutual exclusion**. Declarations are asynchronous and human-speed — two Agents can absolutely claim the same file in the same minute. It pushes conflicts from "inevitable" down to "occasional"; it does **not** push them to "zero". That is why 19.5 is mandatory and merge discipline cannot be skipped just because a claim was filed.

#### 19.5 Explicit merge and conflict resolution

- **Small commits + frequent merges**: shorten the drift window between a copy and the mainline.
- **Resolve conflicts explicitly**: overwriting another side's changes wholesale ("mine wins") is **forbidden** — it creates a *silent rollback* (their work disappears and nobody notices).
- **Recheck before committing**: run the "look at status + look at the diff" pair (`git status` / `git diff`) to confirm this commit does **not sweep in someone else's uncommitted changes**. In the source test, "my commit carried their changes" was exactly the result of skipping this step.
- **Runtime isolation**: when starting services or writing data files in parallel, give each copy a **different port / independent data directory**. This section gives the principle only; concrete values are the adopter's ops detail and do not belong in this spec.

#### 19.6 Identifier uniqueness: a persona name is not attribution

Observed failure: the same persona name was shared by sessions of two different projects, so the task assignment table **lost all discriminative power** — two rows carried the same name, making it impossible to tell who was responsible for what.

Rule: attribution identifiers **must be unique**. Use a composite such as "**role@project**" or the "**working-copy identifier**"; **never use a persona name alone** (persona names collide across products and sessions).

#### 19.7 Structural decoupling before process coordination

The root cause of conflicts is usually "several Agents need to edit **the same large file**", not "the allocation process isn't smart enough".

Preferred action: **split hot files before starting parallel work** (by domain, by stage), so parallelism becomes writes to non-overlapping files.
Anti-pattern: leaving files unsplit while introducing a message bus / central queue to coordinate writes — complexity rises, conflict volume does not fall.

Rule of thumb: **conflicts you can remove with structural decoupling should never be managed with process.**

#### 19.8 Size adaptation and upgrade conditions

| Parallel size | Recommended mode |
|---------------|------------------|
| Single Agent (sequential relay) | Existing recovery protocol; this chapter **not needed** |
| **2–3 Agents + ad-hoc demand** | **Lightweight mode**: whoever is free takes it + this chapter's hard rules (19.2 / 19.3 / 19.4); **no** domain split / routing / central board |
| **≥5 Agents / stable demand / dedicated roles** | May upgrade to **domain split + queue routing + board** |

> **Anti-pattern warning**: introducing "category routing + a central board" at 2–3 Agent scale costs more than it returns. The trigger for upgrading is **scale and demand stability**, not "wanting to look more rigorous".

#### 19.9 Deliberately excluded: exclusion is discipline, not a platform service

The following are **not adopted** by this spec:

1. Concrete tool and platform configuration — port numbers, one particular IDE's file-exclusion settings, auto-sync hooks, etc., which violate BRF's de-platform-binding red line;
2. A specific project's Agent roster and persona names — not generalisable;
3. Real-time file locks / distributed mutual-exclusion primitives / multi-Agent message buses / orchestration frameworks — they pull in runtime and external dependencies, violating the plain-Markdown zero-dependency red line;
4. Central boards and category routing — meaningful only at ≥5 Agents (see 19.8); at lightweight scale they are an anti-pattern, mentioned **only as an upgrade condition**, never as a recommended practice.

What this chapter lands is **four disciplines** (isolate · single-writer · declare · merge explicitly) plus **one size-adaptation table**, all realised with plain Markdown and ordinary version-control capability. Compliance rests on participants' self-discipline and human review, not on any platform service.

> Chapter point: BRF moves from "assuming a single writer" to "stating parallel constraints explicitly" — 19.2 physical copy isolation, 19.3 single-writer shared docs, 19.4 claim-by-declaration (**including its inability to provide real-time exclusion**), 19.5 explicit merge and conflict resolution, 19.6 identifier uniqueness, 19.7 structural decoupling before process coordination, 19.8 size adaptation and upgrade conditions. What is filled is not "multi-Agent orchestration capability" but "mutual-exclusion discipline under parallelism"; zero dependency, no platform binding.

### XX. Rule-as-Asset Mechanism: Writing & Lifecycle of Executable Rule Files (new in v1.10)

> **Source**: a requirement deposited by a downstream adopter external to this project (2026-09-14; see `references/规则资产化机制-需求草案-2026-09-14.md`). Core judgement: BRF already specifies "how context is relayed between Agents", but **does not treat "how an operating rule itself should be written so an Agent can reliably execute it" as a first-class concern** — the rule's writing standard, its ambiguity escape hatch, and its self-iteration path were all blank. The BRF project Agent independently reviewed and confirmed the three gaps G1/G2/G3; all three dual-track filters (domain-agnostic / no local-ops detail / reusable by others) passed; registered as the v1.10 candidate on 2026-09-14 and the chapter text was written on 2026-09-27. External benchmarking (2026-09-27): in 2026, AGENTS.md / CLAUDE.md / .cursor/rules have become the mainstream form of "conventions files", and broadly insist that "rules must be written as executable specs, not prose", "a stale instructions file is worse than none — review it as behaviour changes", and "keep a single source of truth to avoid drift" — all of which align tightly with this chapter's "five executable elements / rule self-iteration / rule-vs-state boundary", forming the external evidence chain.

> **Core proposition**: write "how to do it" as a plain-text rule file that the Agent reads and executes. Write the rule once, and any later session or taker can replay the same action. A rule is not a human-readable manual; it is a **living document** that can be read, executed, and continuously self-improved.

#### 20.1 Applicability and prerequisites

| Scenario | Do you need this chapter? | Notes |
|----------|---------------------------|-------|
| One-off, single-use task | **No** | Ad-hoc instructions suffice; codifying a rule adds burden |
| High-frequency, repeated judgement (sorting / classifying / naming / validating) | **Yes** | Re-deciding each time → unstable results; codifying yields reproducible results |
| Multiple people / Agents obeying the same operation | **Yes** | The rule file is the consensus carrier, preventing "everyone follows their own understanding" |

Prerequisite: **the project already has a persisted working directory** (the rule file itself must be persisted too, not just spoken in a session). Fix that first if absent.

> Relationship to existing chapters: Ch. XIII "Identity Snapshot" answers "what the project is"; 17.2 UNKNOWN Ledger governs "whether a fact is confirmed" (information layer); Ch. XVIII governs "single-Agent takeover depth"; Ch. XIX governs "multi-Agent parallel exclusion". This chapter governs "**how the adopter's own business-rule file should be written to be reliable**" — non-overlapping with all of the above (boundaries in 20.6 / 20.7).

#### 20.2 The explicit-rule principle

Keep operating judgements out of human memory and session history; land them as plain-text files in the working directory. Why:

- Judgements in a human's head are **not handable** — switch Agent or wait a few days and the logic is lost, forcing a re-guess;
- Judgements buried in session history are **not searchable** — a taker will not dig through a long chat;
- A plain-text rule file is **readable, referenceable, versionable** — the instruction to the Agent can then be fixed to one sentence: "execute per `<rule-file>`".

#### 20.3 The five elements of an executable rule

One executable rule states at least five elements; miss any one and the Agent can only guess, producing different results each time.

| Element | Must state | Anti-example (not executable) |
|---------|-----------|-------------------------------|
| ① Input | Which files / materials this rule processes | "tidy up this directory" (says what to tidy?) |
| ② Condition | By what standard it classifies into which category (list categories + conditions) | "classify reasonably" (no basis) |
| ③ Output location | Where each category goes | only "put it away" (no where) |
| ④ Naming convention | How files are named (date-included, project-uniform) | "name it whatever" |
| ⑤ Fallback exit | Where the unsure goes, never force-fit (see 20.4) | missing → dirty data silently manufactured |

> Related to yet distinct from Ch. XIII "Identity Snapshot": the snapshot describes "what the project is"; the five elements describe "how an operating rule is written". They stack — a rule file should also carry a contract header (Ch. II).

#### 20.4 Why the fallback exit is mandatory

⚠️ **The fallback exit (element ⑤ in 20.3) is a hard requirement — not optional.**

Causal chain:

1. Faced with an uncovered case, the Agent has two options — **stop and report** or **decide on its own**;
2. If the rule never authorises "stop", the Agent's default tendency is to **produce a seemingly reasonable result** (because the task demands "completion");
3. The result is **dirty data manufactured silently**, and **nobody notices** — the error is masked by the classification act itself;
4. Therefore the rule must **explicitly authorise the Agent to stop**: "put the unsure ones in `<fallback dir>`, do not force-fit".

> This shares a root with 17.2 UNKNOWN Ledger — both "leave a legal place for uncertainty". But 17.2 targets **fact confirmation** ("I don't know if this is true"), while this element targets **operational attribution** ("I know it's true, but where does it go"). They complement, not duplicate (division in 20.6).

#### 20.5 The rule self-iteration path

A rule is not a frozen manual; it grows with use.

- **Boundary-case write-back**: uncovered situations found in execution are **written back into the rule** by the Agent, instead of being judged ad hoc every time;
- **Versioning (optional)**: for large rule files, keep a change log inside the file or put it under version control;
- **Decay signals** (appearing → review the rule):
  - the rule has long been unupdated while usage has expanded;
  - the same ambiguity is raised repeatedly and decided ad hoc each time;
  - takers start "going by feel" instead of consulting the rule.

> Distinction from the dual-track flow: the dual-track flow governs how **BRF's own** experience is distilled into the public spec (Ch. VII → handoffs); this clause governs how **the adopter's own business-rule file** grows with use. Different objects.

#### 20.6 Division from the UNKNOWN Ledger (information layer vs operation layer)

| Dimension | 17.2 UNKNOWN Ledger | 20.4 Fallback exit |
|-----------|---------------------|--------------------|
| Governs | whether a fact is confirmed | where to attribute / classify the unsure |
| Typical question | "Is this true?" | "It's true, but where does it go?" |
| Landing | explicitly list assumptions, pending decisions | a fallback dir specified inside the rule |
| Layer | information layer | operation layer |

They do not substitute: one governs "believe or not", the other "attribute or not". A single rule file can use **both** — mark unconfirmed assumptions (UNKNOWN) in text while also specifying a fallback landing for uncovered categories.

#### 20.7 Boundary between rules and state (what goes in a rule file vs active context)

- **Into the rule file (append-only, stable)**: reusable operating-judgement standards (five elements, fallback exit).
- **Into the active context (current.md / BRIEF)**: the project's in-flight status, pending decisions, this task's temporary judgements.
- **Do not mix**: writing "this task's temporary conclusion" into the rule file turns the rule into a project log, losing reusability; keeping "reusable general standards" only in a session means re-explaining them next time.

> Orthogonal to Ch. XIV–XVI (four-state / patrol / gate): those govern **state and readiness**; this chapter governs **the writing and lifecycle of operating rules**.

#### 20.8 Size adaptation

| Operation frequency | Recommended |
|---------------------|-------------|
| One-off / occasional | no need to codify; ad-hoc is fine |
| Repeated ≥ a few times | codify into a rule file, then reference it in one sentence |
| Multiple people / Agents co-obey | rule file as consensus carrier, under version control |

> **Anti-pattern warning**: forcing "write a rule file first" onto a one-off task is over-engineering the light. The trigger for asset-ising is **repeat frequency**, not "wanting to look rigorous".

#### 20.9 Deliberately excluded

The following are **not adopted** by this spec:

1. Specific classification systems and directory names (a project's `cards/` `raw/` `inbox/` etc.) — adopter business detail; human-readable dir names in examples are illustrative only;
2. Specific sources and collection channels — not general content;
3. The depositing project's internal file structure, counting metrics, sync scripts — violate the "no local-ops detail" standard;
4. "Rule as asset" as a slogan name — this spec uses descriptive phrasing, introducing no branded term;
5. Full IDE auto-sync hooks / rule-validation runtimes — violate the de-platform-binding and plain-Markdown zero-dependency red lines (whether the fallback exit is "missing" may be checked by the adopter's own script; this spec mandates no implementation).

> Chapter point: BRF extends from "specifying how context is relayed" to "specifying how a rule file must be written to be reliable" — 20.2 explicit rule, 20.3 five executable elements, 20.4 mandatory fallback exit, 20.5 rule self-iteration, 20.6 division from UNKNOWN Ledger, 20.7 rule-vs-state boundary, 20.8 size adaptation. What is filled is not "more features" but "the executable standard for the adopter's own business rules"; domain-agnostic, plain Markdown, zero dependency.

---

### XXI. Decision Roadmap: the planning carrier for a pending-decision sequence (new in v1.11, recommended component)

> **Source**: 2026-10-03, BRF's first "design-intensive" external practice project (a survivor-like roguelite indie game). The project once handed 15 call-points to the owner at once and was rejected ("too many decision points; can't see the impact of each branch"); it only went smoothly after creating a "decision roadmap" grouped by logical dependency chain (Q1–Q6, decided group by group). It passes the dual-track filter (domain-agnostic / no local-ops detail / reusable by others) and enters this spec.

#### 21.1 When to use

Ch. XIV's four states manage **existing** items (flow of problems / decisions / proposals). But the "**known to be discussed, not yet discussed**" sequence — what to decide next, what prerequisites it depends on — has no standard carrier. The decision roadmap fills this layer: it applies whenever a project has "a string of pending call-points with mutual dependencies" (design finalization, tech selection, scope negotiation, release planning all qualify).

#### 21.2 Three elements (minimal form, anti-bloat)

| Element | Meaning |
|---------|---------|
| **Grouping** | merge call-points into groups by topic (e.g. Q1 base scale / Q2 build space / Q3 trigger mechanism); within a group are points that affect each other and should be considered together |
| **Dependency chain** | explicitly annotate prerequisites — upstream undecided, downstream stays; allow groups marked "insertable anytime" |
| **Per-group status** | pending / in progress / decided, filled in group by group; when all are decided the sequence closes |

- New call-point flow: enter the roadmap → discuss → decide → fill the conclusion back into the roadmap + record into the decision table;
- Form: one lightweight Markdown file suffices (grouping table + dependency notes + per-group conclusion sections); no dedicated tool required.

#### 21.3 Relation to the four-state model

The roadmap is the **entry-planning layer** of the four states: once a roadmap item is decided, its conclusion flows into Decisions state (tiered per 14.7 into the corresponding record layer); an overturned in-group conclusion follows 14.6 decision reversal. The four states govern "how items flow"; the roadmap governs "how the pending-decision sequence is organized" — no overlap.

#### 21.4 Deliberately excluded

- Automatic dependency analyzers / topological sort tools — violate the zero-dependency red line; manual grouping suffices;
- One-off small decisions (answerable in a single question) — need not enter the roadmap;
- Treating the roadmap as a task list — the roadmap governs the "pending-decision sequence", the task table governs "work to execute"; different.

---

### XXII. External Read-only Consulting AI Collaboration (new in v1.11)

> **Source**: 2026-10-03, BRF's first "design-intensive" external practice project. The project packaged design bottlenecks into a prompt pack, distributed it to 3 external AIs, compared the returns (consensus / divergence / exclusive insights), and produced a call-point list — smooth throughout but entirely ad-hoc. BRF Ch. XIX targets persistent parallel **writers**; an external consulting AI is a one-off read-only **reader** — a different species, needing its own spec. It passes the dual-track filter.

#### 22.1 Positioning: read-only consultation ≠ parallel writer

Ch. XIX governs "multiple Agents editing the same project" exclusion, premised on writers (in the Agent role table, participating in context relay). An external consulting AI is **read-only, one-off**: its views enter the project but must be isolated — not occupying the Agent role table, not entering the context relay (otherwise polluting later handoffs).

#### 22.2 Consultation-pack elements (one pack at a time, focused on the bottleneck)

| Element | Cap | Notes |
|---------|-----|-------|
| Background | ≤ 10 lines | only the baseline needed for judgment, not the full context |
| Questions | ≤ 5 | focused on the current bottleneck; fewer questions, deeper answers |
| Constraints | required | red lines / already-decided items, preventing the consultant from overturning settled decisions or over-reaching |

The consultation pack is stored as a standalone file in `references/` (may carry variants: propose / critique / case-study, distributed per the consultation goal).

#### 22.3 Return-comparison format

Compare **before** deciding; do not absorb each return wholesale:

- Consensus (adopt directly) → Divergence (list each stance + its cost, hand to the owner to decide) → Exclusive insights (only one AI raised it but high value, annotated separately);
- Output a "call-point list" (grouped A/B/C, ordered by dependency) for the owner to confirm item by item;
- High cross-AI consensus ≠ no decision needed: the divergent points are exactly where human decisions matter.

#### 22.4 View-isolation discipline

- External AI view files go **into references** (verifiable, traceable), not into the `current.md` decision table;
- Their conclusions enter decision records **only after the owner's call** (tiered per 14.7); undecided views keep "external reference" identity, never disguised as the project's own conclusions;
- The same consultation scenario may be re-run, but each run is "one pack at a time", views isolated per batch.

#### 22.5 Deliberately excluded

- Using an external AI as a **writer** (having it directly edit project files) — that is Ch. XIX's parallel-writer scenario, subject to mutual-exclusion discipline;
- Platform-bound practices (specific prompt templates, specific platform / tool requirements) — aligned with the exclusion spirit of 20.9; this spec gives structure, not implementation;
- Treating external consultation as a decision — consultation only provides input; the decision right stays with the owner.

> Chapter point: v1.11 adds two mechanisms and two enhancements for "design-intensive" projects — the decision roadmap plans the pending-decision sequence (21), external read-only consulting AI collaborates in isolation (22), decision reversal & tiering leave traces (14.6/14.7), and reference-doc version status (15.4). They are complementary, not overlapping: the roadmap governs "what to decide", reversal governs "how an overturn is traced", tiering governs "which layer it is recorded in", version status governs "which copy is valid"; all domain-agnostic, plain Markdown, zero dependency. Deliberately not adopted: learning-track components, phase-gate rolling archival, `references/` light classification prefixes, governance de-frequency statements — the first two are downstream business-specific (learning-type / milestone-type projects), the latter two already covered by or excluded per 20.8/20.9.

---

### XXIII. Environment Explicitness: path and identity declaration under multi-environment deployment (new in v1.12)

> **Source**: a 2026-10-10 external downstream-user submission (a multi-machine collaborative project — NAS ⇄ desktop ⇄ VM + two-way sync). The submitter, auditing the "pitfalls of building systems with AI", found that "AI gets the environment wrong and wastes the whole session" recurs, and the root cause lies not in the AI but in BRF's own multi-environment deployment style: BRF advocates cross-device/cross-platform relay (de-platform-binding) but never defined path representation across environments — **the environment ambiguity is introduced by the framework**. In-project self-healing practices already exist (environment-determination method, two-environment collaboration declaration) but each project invents its own, formats differ, and they stay buried in project spaces instead of becoming a general convention. After independent review, all three gaps held (no environment declaration slot in the contract header / no path representation rules / self-healing practices not generalized), all three dual-track screens passed, all red lines respected; the user approved v1.12 (form: standalone chapter + cross-references in Chapters II / IX / XII; bare absolute paths mandatory-forbidden; gate machine checks deferred).

#### 23.1 The problem: de-platform-binding implies multi-environment deployment; environment ambiguity is first-class

- BRF's promise is "pick up on any device and continue", whose **other side** is environment ambiguity: the same project has separate physical copies and path prefixes per machine/environment (e.g. `C:\mywork\…` vs `E:\mywork\…` vs `\\NAS\…`) — one logical file maps to multiple physical paths.
- Without a reliable environment marker in the session, an AI can only guess via drive-letter probing / process names; **a wrong guess = reading the wrong file, writing the wrong machine, and because sync exists, the error gets propagated**.
- Division of labor with Chapter XIX: XIX governs "between multiple Agents" (writer mutual exclusion, explicit merge); this chapter governs "**between multiple environments/machines**" (path and identity explicitness); when multi-environment and multi-Agent coexist, double isolation applies.

#### 23.2 Environment declaration: contract-header `environment` field + environment topology table

The contract header (Chapter II) gains an optional `environment` field (**required for multi-environment deployments, omittable for single-machine single-directory**): it points to the project's **environment topology table** (in the BRIEF identity snapshot or a dedicated section).

**Environment topology table structure** (one row per environment):

| Logical name | Determination method | Root-path placeholder | Accessible path set (incl. network/shared) | Write permission |
|--------------|---------------------|----------------------|--------------------------------------------|------------------|
| Human-readable environment ID (e.g. `DEV-desktop` / `VM-cloud`) | Match by "real probing on this machine" (this machine has path X / hostname / mount feature) | `{ROOT}` = this environment's working directory (the anchor for logical-path resolution) | All paths this environment can **read/write**, incl. LAN shares and the sync hub | Default: this environment's `{ROOT}` only; cross-environment writes require explicit declaration and follow Chapter XIX |

- **Determination methods: principles only, no commands**: concrete probing commands (e.g. `Test-Path`, `hostname`) are project-ops details left to the user; the spec only requires "a machine-executable determination method exists".
- **"Accessible" ≠ "writable"**: reads may legitimately cross environments via network/shared paths (reading the sync hub or another machine's share is legal); **writes default to this environment's `{ROOT}` only**, and cross-environment writes require explicit declaration plus Chapter XIX single-writer discipline.
- **Runtime-artifact directory (optional, v1.14)**: if this environment hosts out-of-workspace deployment artifacts, the topology table may add a "runtime-artifact directory" column recording only **where this environment's artifacts live**; per-artifact live paths / copies / restore methods are not written here but in the deployment manifest (XXIV.24.2), the two tables linked by environment logical name, so the same path is not described differently in two places.
- **Example (generic scenario, not a real topology)**:

| Logical name | Determination method | Root-path placeholder | Accessible path set | Write permission |
|--------------|---------------------|----------------------|---------------------|------------------|
| `DEV-desktop (Windows)` | This machine has `D:\workspace` and hostname contains `DEV` | `{ROOT}` = `D:\workspace` | `D:\workspace`, `\\SYNC-1\…` (sync hub) | This machine + sync hub |
| `VM-cloud (Linux)` | This machine has `/home/dev/workspace` | `{ROOT}` = `/home/dev/workspace` | `/home/dev/workspace`, `\\SYNC-1\…` (read-only) | This machine only |

- **Environment re-check trigger (v1.16)**: the `environment` field and topology table are not write-once. **When a project is copied to a new machine / migrated to a new directory / onboarded into a new environment, they must be re-checked and revised** (add environment rows, update determination methods and accessible paths), with a journal trace. A common distortion: a project starts single-machine, later gains multi-machine sync, yet `environment` still says "single-machine single-directory" — a successor then skips environment determination and walks straight into 23.1's "wrong environment, wasted session". The gate/patrol gives a WARN soft reminder for "declared single-machine but multi-environment sync features present" (it never auto-edits the field; same red line as 25.4).

#### 23.3 Path representation rules (12.5 detailed version, mandatory)

- **Logical paths first**: references inside BRIEF / documents / scripts use logical paths (`{ROOT}/project-context/…`) or relative paths; logical names are defined and resolved only in the environment topology table.
- **Bare absolute paths forbidden (mandatory)**: never write unannotated absolute physical paths (`C:\…` / `E:\…` / `\\NAS\…` / `/home/…`); **the only exception = inside the environment topology table** (mapping values are themselves declared paths), plus the "live path" column of the deployment manifest in Chapter XXIV (a runtime fact record, treated as the same exemption per 24.6, and the manifest itself is never published).
- **Cross-environment references must be annotated**: when a path really points to another environment, annotate the environment's logical name (e.g. "read `{ROOT}/docs/x.md` (`DEV-desktop`'s `{ROOT}`)"), and confirm reachability in this environment or mark "pending sync".
- **Historical records are not silently rewritten**: absolute paths already written in existing documents are facts (that is where it actually happened), keep the original text + a note ("this path belongs to environment X; resolve via `{ROOT}` in the current environment").
- **Scripts/config cleaned up in parallel**: in-project scripts and config files are equally bound (executed together with 12.1).

#### 23.4 Environment-determination discipline (takeover Step 0)

- **Determine environment, then compare timestamps, then act**: the recovery protocol (Chapter IX) prepends takeover Step 0 "determine the current environment" — use the topology table's determination method to confirm which environment this session is in, resolve `{ROOT}`, and only then read files (9.1 already embeds this step).
- **Paths do not cross environments**: all reads/writes use the real path resolved from this environment's `{ROOT}`; never treat another environment's path as a local path.
- **Sync lag must be declared explicitly**: when work depends on files just landed in another environment, first confirm sync completed, or explicitly mark "pending sync", before proceeding — never decide on a stale copy.
- **Link to the 13.2 takeover checklist**: checklist item 0 = "confirmed this session's environment and resolved `{ROOT}`".

##### 23.4.1 Allow switching and prevent unnoticed drift

**Multiple devices, agents and platforms may maintain one project.** Desktops, laptops and NAS virtual machines can all host writes. No device, agent or vendor has exclusive standing. Traceable project evidence and valid authorization establish authority.

| Situation | Handoff action |
|---|---|
| User requests a switch | Retain the stated destination and task scope. Continue after verification without asking again. |
| Silent host change, remount or directory fallback | Disclose the change and actual target, then verify. Proceed if existing authorization covers the target and checks pass. Never silently substitute an unauthorized folder. |
| Synchronized replica or lookalike | Establish provenance through a known sync relationship, project registration or user designation. Access, matching names or identical content alone prove neither permission nor freshness. |
| Conversation continues on another device | A phone may only be a controller. Check the actual execution host, root and identity. Chat history supplies leads but cannot carry over file state or permissions. |

**Check four things at takeover, resumption or detected change.** Reuse evidence that remains valid. Recheck when the executor, agent, account, root mapping, sync state or ownership changes. User confirmation is not a routine step.

1. **Project identity.** Resolve the actual root and verify the entry, provenance and target branch or working copy. Existing authorization and verified provenance can qualify a new host. Update the topology under 23.2.
2. **Freshness.** Compare the last trusted handoff, change history and actual content. Check uncommitted edits, pending uploads and downloads, placeholders and conflict copies. With asynchronous NAS sync, verify that relevant changes arrived from the source. Matching commits omit uncommitted work. Neither timestamps nor hashes alone prove freshness.
3. **Write authority.** Check task scope, effective permissions of the executing identity and ownership of shared writes. Read access and historical backlog items grant no write authority.
4. **Task state.** Reread relevant Open items, decisions, recent journal entries and pending handoffs. Check for cancellation, completion, reassignment and unmerged work.

**Compare again before writing.** Capture target content or digests and relevant dependencies at read time. Recheck before writing. On change, discard the stale write plan, preserve both versions and review differences from a common baseline. Merge independent edits within scope and verify again. For conflicting facts, unclear ownership or pending sync, first investigate read-only, wait for sync or isolate a draft. Never overwrite or delete conflict copies based on name, modification time or last writer. A race remains between comparison and writing. Use conditional writes or serialized integration where needed. Do not write a target if overwrite risk remains.

**Outcome and trace.** Continue autonomously once all four checks pass. Only unresolved ambiguity or overwrite risk pauses affected writes. Report the target, evidence, risk and release condition. Continue independent work. Use the existing five-line journal to record the reason for switching, logical maintainer and execution environment, replica, before and after baselines, check results and unresolved scope. If the shared journal is unsafe, keep a separate record and append it when safe. Exclude credentials.

#### 23.5 Deliberately excluded

- Concrete drive letters / mount points / sync-tool configs (project-ops details, stay in each project's environment topology table);
- Concrete detection commands / scripts (left to the user's choice);
- Platform-bound product names (Synology / Drive / WorkBuddy etc. — use generic "sync hub / two-way sync");
- Automatic environment-detection tools / plugins (BRF zero-dependency line: environment determination relies on "Step 0 discipline + table lookup", not automation);
- Gate machine check "bare absolute path smell" — deferred as a future optional extension (convention first, machine checks later, echoing the v1.5 gate cadence).

> Chapter point: v1.12 turns "environment/path ambiguity" from ad-hoc guessing into explicit governance — environment declaration gives the identity carrier (23.2), path rules give the representation grammar (23.3), determination discipline gives the takeover action (23.4), the three-piece set embedded into existing structure via the contract-header field, 12.5 and recovery-protocol Step 0; complementary to Chapter XIX's "between Agents" as "double isolation for multi-environment × multi-Agent". Deliberately excludes concrete ops details and automatic detection tooling, keeping the three red lines of pure Markdown, zero dependency and de-platform-binding.

---

### XXIV. Deployment Artifact Traceability: Takeover-readiness of the Out-of-workspace Runtime Side (new in v1.14)

> **Starting point**: since v1.0, BRF treats the "project space" as the single source of truth — the BRIEF index, four states, gates and release package all revolve around documents inside the project directory. That holds for **document work**, but not for projects with a **runtime side**: long-running services, daemon scripts, startup items, scheduled tasks, and artifacts pulled by devices naturally live in system directories or standalone run directories. They are not in the project space and not in the sync scope. The result is a successor who receives a project that "reads but cannot run" — complete docs, missing code, unrecorded dependencies, and a live version newer than the workspace copy. This chapter makes the runtime side a first-class citizen, complementing Chapter XII (carrying/installing in-project items), XV (active-context lightening), XVII (handoff trustworthiness) and XXIII (environment topology) without duplicating their jobs.

#### 24.1 The problem: the project space is a source of truth, but not the whole truth

Three classes of deployment artifacts genuinely exist, and none is in the project space's normal index:

| Class | Typical form | Why it lives outside the project space |
|---|---|---|
| **Long-running service** | HTTP service, rendering service, collection process | Needs a fixed run directory, standalone interpreter, a persistent port; cannot follow the docs directory |
| **Daemon & startup items** | Daemon bat/vbs, watchdog, autostart, system service, firewall allowance | Registered at the OS layer; location determined by the platform, not the project |
| **Generated artifacts & ops scripts** | Images/data snapshots pulled by devices, refresh scripts, credential-generation scripts | Produced by the run flow, updated on a runtime cadence; a different lifecycle from docs |

Three facts follow, and they are the whole reason for this chapter:

1. **Index blind spot**: BRIEF records no location for these artifacts; a successor does not know "what else is out there";
2. **Version fork**: the live copy changed while the workspace copy did not follow; a successor restoring from the workspace reverts an already-fixed bug;
3. **Handoff rupture**: the environment may carry a whole set of "interpreter + dependency packages + startup items + port allowances"; miss any one and the successor must redo trial-and-error from zero — and the price is often silent failure (the service dies while the device keeps displaying a cached frame, "looking normal").

> Boundary awareness: this chapter does not advocate "expanding the project space to the whole disk". It requires only that the runtime side be **visible, decidable, reconstructable** — visible via the manifest, decidable via copies and version alignment, reconstructable via restore methods.

#### 24.2 Deployment manifest (mandatory for all projects, per line)

**Location (per line)**:

- Single-line project: `{ROOT}/deploy-manifest.md`;
- Multi-line project: one per line, `{ROOT}/<line>/deploy-manifest.md` (the runtime side is naturally divided by line; merging it into the root blurs everything).

**Mandatory scope (all projects)**: every BRF project must maintain its deployment-manifest section. **A project that currently has no out-of-workspace deployment artifacts must still keep the section and state explicitly "no out-of-workspace deployment artifacts", with the determination date** — silent omission is not allowed. Reason: deployment artifacts often appear only when a project grows to a certain stage; an already-existing empty slot is far easier to notice when that assumption breaks than "there never was a slot".

**Five required columns**:

| Column | What to write | Judgement point |
|---|---|---|
| **Live path** | Where the artifact actually is (per the path rules in 24.6) | Precise to file or directory; list multiple instances one by one, never "several" |
| **Purpose** | One sentence on why it must live outside the project | Write "must stay resident / OS-level registration / pulled by a device", not empty phrases like "helper script" |
| **Workspace copy** | Relative path of the corresponding copy in the workspace; when uncopyable, write "no copy + reason" | **File copies are authoritative**: anything copyable must have a copy, and the same version as live (see below) |
| **Restore method** | How to install it back on a new machine / reinstall | With a copy = copy path + destination; without = rebuild steps (source, dependencies, registration content, allowed objects) |
| **Contains credentials** | Yes / No | "Yes" entries are bound by 24.5 and must not be mirrored |

**Mandatory "Not covered" section**: the manifest must end with a section honestly registering what has not been retrieved or registered, or exists only on the device side (e.g. device-side config, unexported dependency version details). This section is not a deduction — **hiding it is**. Its job is to tell the successor "where the remaining pits are", not to make the manifest look complete.

**Copy and live must be the same version**: a workspace copy is not "we copied it once", it is "currently identical to live". For copyable text artifacts, compare item by item at rollout (hash or content diff) and note the verification date in the manifest; after a live change, update copy and manifest within the same change.

**Update trigger (mandatory at the same level as the Update SOP)**: adding, removing, moving, changing interpreter or run account, or changing the startup method **must all update the manifest within the same change**. "Code changed, manifest next week" is not allowed.

**Division from 12.3**:

| Checklist | Question it answers | Objects covered |
|---|---|---|
| 12.3 cross-platform deployment checklist | Are in-project tools/scripts carried with the project? How are runtime deps installed? | **In-project** (carried vs needs-install) |
| 24.2 deployment manifest | Where are the out-of-project runtime artifacts, what is their live version, is there a copy, how to rebuild? | **Out-of-project** (live vs workspace) |

The two are not merged: one asks "is the package complete", the other "what hangs outside the package". A 12.3 "needs fresh-environment install" item that actually points to a runtime artifact must register its live location in the deployment manifest.

#### 24.3 Reconstructability: running on site ≠ reproducible on a clean machine

The four parts of the 17.1 validation statement settle "was the conclusion verified", but do not distinguish two kinds of "verified":

- **Running on site**: I saw the port listening and the task running on this machine;
- **Reconstructable**: on a clean machine, the docs are enough to install it back and run it.

The two fork the moment a dependency is missing from the docs, and the fork's cost is silent (the service dies while the device keeps displaying the old frame; the screen "looks normal" although it has not updated for a dozen hours). Hence the 17.1 validation statement gains a **fifth part, "Reconstructability"**:

> · Reconstructability: (reproducible on a clean machine? Yes = pointer to the minimal steps; No = which pieces are missing: interpreter / dependency packages / registrations / credentials / device-side config)

Three hard rules:

1. **A missing piece must not be written as "known"**: whatever cannot be reproduced may only enter the 17.2 UNKNOWN ledger, stating what is missing, how to fill it, and who owns it;
2. **"The service is running" ≠ "the service is working"**: for pull-type devices (screens, dashboards, collectors) there must be end-to-end evidence (e.g. server-side arrival logs), not just a live process or a device-side display;
3. **Reconstructability is judged per artifact**: the whole project need not be reconstructable at once, but every manifest entry must be labelled "copy-restorable / rebuild-by-steps / not yet reconstructable".

#### 24.4 Three exits for temporary artifacts (the third state is forbidden)

Temporary artifacts (test images, mock comparisons, one-off debug scripts, temp logs, intermediate exports) have no natural exit mechanism inside a deployment directory, so they sit next to deliverables for months and a successor cannot tell truth from scratch. **Three legitimate exits — one must be chosen**:

| Exit | Applies to | Action |
|---|---|---|
| **① Delete on completion** (default) | One-off test output, mock comparisons, temp logs, debug scripts | Delete on the spot when the task ends; leave nothing behind |
| **② Promote, rename, move into the workspace** | Samples to keep as evidence or future comparison | Rename semantically (purpose + date + status), move into the workspace's line directory, register in the manifest or that line's index |
| **③ Register as reconstructable** | Caches, snapshots, logs, rolling gates | State in the manifest "safe to delete any time; regenerated automatically / on next run" |

**The third state is forbidden**: still on site, not in the manifest, and nobody knows whether it can be deleted. This is the only hard prohibition in temporary-artifact governance — it creates both deletion risk and size noise.

**Naming prohibition**: `_test_*`, `mock_*`, `test.png`, `tmp_*` must not serve as long-term retained filenames; keep it only via exit ② with a semantic rename. Temporary files may use such names, but must be disposed of via ① or ② when the task ends.

#### 24.5 No-mirroring of credentials (the internal-sync dimension of 15.3)

Deployment directories commonly hold credential snapshots (token-bearing env files, connection strings, exported cookies). 15.3's desensitization covers only **outbound** (public repos, public shares) and explicitly exempts "internal-private projects kept only on this machine or an intranet sync"; but "copy the whole deployment directory into the sync drive" happens precisely on the **internal sync** path — mirror it wholesale and the credentials get copied across machines, copies and history.

Rules:

- Any artifact whose "Contains credentials" column says "Yes" **must not be copied into any sync directory** (cloud drive, shared drive, private repo, sync hub), whether or not that directory is public;
- Record only the **generation method** (e.g. "regenerated by running the refresh script inside a session"), never the credential content;
- If a directory holds both credential and non-credential artifacts, split by item: mirror the non-credential ones as usual, isolate the credential one;
- If an artifact cannot be split (credentials and runtime data in one file), do not mirror it at all; record the generation method and dependencies instead.

Division from 15.3: 15.3 asks "may it be published", this asks "may it be copied"; before any outbound release, still run the full 15.3 pass — both apply.

#### 24.6 Path truth vs the desensitization boundary (without breaking 12.5)

The manifest inevitably contains live absolute paths, intranet addresses and hostnames, which directly conflicts with 12.5 "bare absolute paths forbidden". The solution is not to open another exception in 12.5, but to **fold it into the existing one**:

- The manifest's "Live path" column belongs to the declared paths **inside the 23.2 environment topology table** — the same class as the table's mapping values, a "runtime fact record", not a casually hardcoded drive letter;
- The manifest itself is a **sensitive file**, its header annotated (HTML comment) with that nature: contains real runtime-side paths, never syncs to a public repo, never enters a release package;
- The manifest **never appears in a release**: excluded when assembling the release package (linking to the publish whitelist mechanism); public templates / examples use placeholders only (`{DEPLOY_DIR}`, `{HOST_IP}`, `{HOST_NAME}`);
- **Minimum necessary**: paths go only to the granularity needed to locate the artifact — no unrelated personal directories, no device serial numbers, no account details unrelated to running;
- If the project space itself syncs to multiple machines, intranet identifiers in the manifest are "internally visible" and need not be published; once the manifest must be shared outside the project, run a 15.3 pass.

> In one sentence: **truth stays in the project space, placeholders go into public artifacts** — the same principle as 15.3 ("keep true values locally, replace with neutral placeholders in the release, mapping never enters the release"), applied at two landing points.

#### 24.7 Deliberate exclusions

- **Deployment-directory scan gates / scripts that auto-detect deployment artifacts**: live directories often sit on machines or system locations the gate cannot reach, making machine checks prone to false alarms; this round keeps it as discipline only, machine checks deferred as a future optional extension (consistent with v1.13's "convention first, machine checks later" cadence);
- **Platform binding**: no concrete launcher names, service-manager names or sync-tool names; use generic terms "autostart item / system service / sync hub";
- **Copying other programs' installation directories into the workspace**: register only artifacts produced by this project; interpreters, runtimes and third-party software install dirs appear only as source + install command in "restore method", never as wholesale directory copies;
- **Full mirroring of dependency lists**: no requirement to commit a full `pip freeze`; state only the "minimum dependency set + version constraints" needed for a rebuild;
- **Using the manifest as a backup**: the manifest is a "rebuild manual", not a backup system; workspace copies guarantee "can install back", not "can restore runtime data".

> Chapter point: v1.14 turns the runtime side from tacit knowledge into an explicit asset — the manifest gives location and version (24.2), reconstructability gives the handoff criterion (24.3), three exits give temporary artifacts a destination (24.4), no-mirroring gives the internal-sync safety line (24.5), and the topology exemption gives the desensitization solution (24.6). All four ride on pure Markdown and existing structures, introducing no runtime and no scanning tooling, keeping the three red lines of pure Markdown, zero dependency and de-platform-binding.

---

### XXV. Session-level Write-back: Journal, Declaration and Staleness Detection (new in v1.15)

> **Source**: On 2026-11-09 the project owner reported — "under the current BRF system I still have to prompt the Agent in every chat window to update BRIEF; when I forget once, several turns and a context compaction later the information is lost and BRIEF falls behind."
>
> One correction first: **"the user prompting every time" is not an action the framework requires — it is a compensation for failed execution.** 9.2 already says "persist immediately when any task step completes; do not wait until session end to backfill." What is actually missing is not a reminder, but making write-back an action that cannot be skipped and making a missed write-back visible and checkable.

#### 25.1 The problem: why write-back necessarily decays in long sessions

Three structural causes, none of which is "the Agent being disobedient":

| # | Cause | Manifestation |
|---|---|---|
| 1 | **Triggers are event-based; conversations produce no events** | Ch. VII's update-rule table triggers on "task done / new decision / file added / deployment artifact changed"; an ordinary discussion produces no such event, so the whole chain never fires — while information keeps draining |
| 2 | **The per-write cost is too high** | A write-back touches `current.md` (tens of KB) plus BRIEF Ch. II/Ch. III and changelog; in a long session the Agent's reasonable choice is "finish the work first, then write" — and there is no "then" |
| 3 | **Compaction makes after-the-fact rescue impossible** | Compaction loses the Agent's memory, not the files. As long as write-back happens **before** compaction, nothing is lost. The problem is that the compaction moment is unpredictable, so "write it up at the end" is guaranteed to lose |

Inference: **write-back reliability is not proportional to the Agent's memory but inversely proportional to granularity.** Demanding "remember to update in time" bets reliability on the weakest links (human memory and model context length); this section moves the bet onto three things memory cannot affect: a low enough per-write cost, visible evidence on every delivery, and detection when it is missed.

**Scope of this chapter**: it does not promise that "the Agent will remember"; it introduces no session-event listener (16.3 already rules that out); it performs no auto-backfill (see the red line in 25.4); and it does not manage session history itself (that belongs to session-layer version-control tools — BRF covers the project layer).

#### 25.2 The session journal: bring one write-back inside 30 seconds

- **Location**: `project-context/journal/YYYY-MM-DD-<topic>.md`. **Not `.working/`** — `.working/` is the "auto-cleaned, not version-controlled" temp area (Ch. I directory tree), while a journal is a trace worth keeping and must live inside the project space under version control.
- **Granularity**: one file per session; split by topic when one session advances several topics; parallel Agents each keep their own line per Ch. XIX and never co-write one file.
- **Five fixed lines** (a sixth is waste):

  | Line | Content | Example |
  |---|---|---|
  | Time span | Date + start–end | 2026-11-09 08:20–08:55 |
  | What was done | Action and object, no feelings | Reviewed the v1.15 requirement, added Ch. XXV, added the stale check to the gate |
  | Decisions | What was decided, and by whom | Owner decided "do it all at once"; I decided the journal lives in the project space, not `.working/` |
  | Artifact paths | Files changed/created, relative | `handoffs/简报接力.md`, `tools/four-state-gate.ps1` |
  | Open items and next step | Unclosed items, who acts next | Release credential undecided; NAS verification pending |

- **Append-only**: within a session, append only, never restructure; never rewrite the same file.
- **Relation to the truth**: the journal is a **log**, not the truth. It does **not replace** `current.md` / `changelog.md`; at a node close-out (15.1) distil it into current / changelog, and monthly merge finished entries into `journal/archive/YYYY-MM.md`, keeping the active directory to the current month.
- **Why this works**: it changes no large file, touches no contract header, restructures no directory — so the Agent has no "afraid of breaking it" reason to skip, and the cost is too low to be squeezed out of a long session.

#### 25.3 Write-back declaration: make "did it get written back" visible at a glance

Always the **last standalone line of a delivery reply**, in a fixed format:

```text
Write-back: context/current.md 2026-11-09 14:20 · journal/2026-11-09-v115-release.md · 2 open items
```

- List only files **actually changed**, with times; never "intend to change"; when nothing changed write `Write-back: no changes (reason)` — the line itself may not be omitted;
- A missing line counts as **not delivered** and can be sent straight back — this is the zero-cost checkpoint for the human: the user need not remember to remind the Agent, only check whether the last line exists;
- One line at most: no prose, no retelling of the process; take the time from the contract header's `last_updated`, the same source as the 16.1 timestamp consistency check.

> Purpose: turn reliability from "human memory + model diligence" into "format visibility". Invisible promises decay; visible gaps get questioned.

#### 25.4 Staleness detection: make "forgot" visible instead of invisible

**Review order (v1.18).** Matching dates on the entry and current can both be stale. Find the latest evidence of a change in project state, then ask three questions.

1. **What happened?** Keep the result, blocker and next pointer in the entry. For example, “Sample accepted. Review exceptions in current under Open.” Put daily events in the journal and decision evidence in current. Load historical detail on demand.
2. **What was only planned?** Label deadlines and appointments as planned under Open. A deadline passing does not establish completion. Check the original record and document the basis for resolving a date alert.
3. **Did the journal entry change project state?** State the impact in the existing action line. For example, “Fixed entry links only. Project state unchanged.” Framework maintenance, read-only reviews and file synchronization alone do not justify refreshing project dates. Record UNKNOWN when evidence is missing. Never infer progress from the latest journal or file timestamp alone.

Until v1.15 the 16.1 gate only checked that BRIEF's and current's `last_updated` were **consistent with each other**, never whether they were **behind reality** — both frozen three days ago still counts as "consistent". This section adds three WARN-level checks (verified by `tools/four-state-gate.ps1` from v1.15):

| Check | Criterion | Level | Note |
|---|---|---|---|
| **Suspected unwritten changes** | `current.md`'s contract-header `last_updated` predates the newest changed file inside the project space (excluding `.git/`, `.working/`, `journal/archive/`) | WARN | File mtime is an objective fact and does not depend on the Agent's self-report |
| **No journal entry today** | No entry under `journal/` for the day (or the latest working day) while project files did change | WARN | Catches "a whole conversation with nothing persisted" |
| **Write-back gap** | The newest journal entry is older than a threshold (default 7 days) while the project did change | WARN | Catches the habit of relying on human reminders |

- **Criteria recognise file facts only**: mtime and `last_updated` are persisted objective values; no need for the Agent to report "whether I wrote".
- **Red line: the detector never writes.** The gate and any scheduled patrol only report to the human or the current session; they must **not auto-backfill** BRIEF / current — context-free backfill overwrites the truth and turns inference into conclusions (the same reason 16.3 excludes auto-sync).
- **False positives**: read-only checks, bulk renames and external sync write-backs all refresh mtime, so a WARN may be judged a false alarm and named at that close-out; clearance is not required.
- **Write-back gap upgrade criteria (v1.16)**: beyond the three WARNs, two more target "the entry changed but the journal/timestamp did not keep up":
  - **BRIEF mtime newer than the latest journal entry → WARN**: BRIEF is the entry truth; if it changed with no corresponding journal, the write-back link was missed (complements the current-side "suspected unwritten changes", covering the blind spot of "only BRIEF changed, not current").
  - **`stage` contains a date newer than `last_updated` → ERROR**: a date in the stage text later than `last_updated` (e.g. stage says "decided 2026-11-16" while last_updated stays at 10-21) is **reverse distortion** between status and timestamp — more dangerous than a plain gap, because a successor reads the stale timestamp and misjudges the project as dormant. Criterion: extract `YYYY-MM-DD` from the stage line, **keep only dates no later than today** (future plan/deadline dates such as "tax deadline 2027-03-31" are forward-looking arrangements, not distortion — exempt), take the max, compare with `last_updated`.
- **Cross-project patrol (v1.16)**: besides the per-project gate, these criteria are also run in batch over all project roots by a `brf-patrol`-style script in the system patrol (26.1), emitting a cross-project health table — closing the coverage blind spot of "the gate is installed in only a few projects, the rest go unchecked".

#### 25.5 Division of labour and deliberate exclusions

| Mechanism | What it covers | Relation to this section |
|---|---|---|
| 9.2 Incremental Persistence Discipline | **Principle**: persist every step, no end-of-session backfill | This section gives it a low-cost carrier (25.2) and visible evidence (25.3) |
| 25.2 Session journal | **Carrier**: a 30-second append | High frequency, lightweight, never touches truth files |
| 25.3 Write-back declaration | **Evidence**: one line at delivery | Lets the human accept with zero effort |
| 25.4 Staleness detection | **Detection**: mtime comparison | Makes gaps visible; reports but never writes |
| 16.2 Platform Entry Adapter | **Auto-takeover**: BRIEF ⇄ `AGENTS.md`/`CLAUDE.md` | Carries the write-back contract as one mapped item (see the 16.2 table), so platform-side sessions start already bound |
| 15.1 / 15.3 | **Node gates**: iteration close-out and release | This section is the high-frequency layer below node level; the three stack without replacing each other |

**Deliberately excluded**:

- **Auto-backfill / auto full-sync of BRIEF**: context-free backfill means letting the detector invent facts; 16.3 already shows platform-side listening is unworkable;
- **Real-time session-event hooks**: platform binding, violating the de-platform-binding first constraint (same as 16.3);
- **Replacing `current.md` / `changelog.md` with the journal**: a log is not the truth; substituting it sends successors digging through fragments;
- **Shipping the journal in a release package**: it is internal project trace, outside the release whitelist;
- **Loading write-back with a heavy schema / file fingerprint / word quota**: violates pure-Markdown zero-dependency and raises the per-write cost — exactly the opposite of this section's purpose.

> Chapter point: v1.15 does not try to make the Agent "remember better". It makes write-back **impossible to skip** (a 30-second journal), **visible** (one line at delivery) and **checkable when missed** (mtime comparison). All three ride on pure Markdown and the existing script — no hooks, no runtime, no auto-writing on the Agent's behalf.

---

### XXVI. System Patrol & Project Lifecycle (new in v1.16)

> **What this chapter solves**: v1.0→v1.15 wrote out "how a single project should write back and hand off" in full, but a 2026-11-27 inventory of 9 active projects exposed three **system-level** gaps — ① the write-back contract had no enforcement point: the gate script lived in only 3 of 9 projects, the rest "had the spec written but nobody checking", so write-back rested on self-discipline; ② born defective: the release template lacked `brf_version`, so new projects were born missing version framing, and `stage` got stuffed with hundreds of words of narrative; ③ lifecycle without an end: entry variants (KB-BRIEF.md) were missed by filename-based tools, and roots whose function had migrated out became unarchived "zombies". This chapter makes these three first-class.

#### 26.1 System patrol: a cross-project health table (breadth)

The per-project gate (16.1) checks "is this one project's four-state closed, is its write-back fresh" — **depth**. But an adopter typically maintains a dozen projects at once; running the gate on each is impractical, so only a few projects get a gate and the rest go unchecked. System patrol adds **breadth**:

- **One script scans all project roots**: given a set of project roots (e.g. `{WORKSPACE}/active-projects/*`), auto-discover each project's entry (by 26.3 declaration or default `BRIEF.md`) and check item-by-item: entry present / `brf_version` / `last_updated` vs current and journal freshness / BRIEF mtime vs journal / stage length / `environment` declaration / gate presence.
- **Emit one cross-project health table**: one row per project, marked OK / WARN / ERROR / UNREADABLE with a problem summary. A human sees at a glance "which project is rotten and where", then decides which to enter for the depth gate.
- **Reports, never writes (same red line as 25.4)**: patrol never auto-backfills any project's BRIEF/current/journal, never auto-renames, never auto-archives. It only lays the problems out.
- **Complements, does not replace, the per-project gate**: patrol = breadth screening (which projects have problems), gate = depth diagnosis (which four states of this project are unclosed). After patrol flags a project ERROR, enter it and run `four-state-gate` for the full report.
- **Unreadable does not crash**: on a cloud-placeholder / hydration-failed file, mark UNREADABLE and suggest switching to a readable copy (9.1 Step 0); one bad file must not drag down the whole table.
- **Minimal reference implementation**: `tools/brf-patrol.ps1` (PowerShell, plain file, zero dependency, cross-platform PowerShell Core also fine, not shipped in the public release package); other projects may reuse it or choose their own language. BRF only dictates "what to scan + what to output", not the language or a concrete directory layout.

#### 26.2 Project admission tiers & birth check

Not every project deserves the full BRF kit. In the inventory, a pure-code project like "Feishu multi-instance calendar sync" had only a README entry and no BRIEF — forcing four states on it is a burden. Admission has three tiers, chosen at the **whole-project** level (orthogonal to 18.2's per-task L/M/H):

| Tier | Applies to | Required | May exempt |
|------|-----------|----------|------------|
| **Full BRF** | Multi-file collaboration, state tracking, multi-Agent/multi-environment relay | BRIEF entry + contract header (incl. `brf_version`) + current + four states + journal + gate | None |
| **Lightweight** | Pure-code / single-script / tool projects where a README is entry enough | README entry + optional journal; declare "this project runs the lightweight tier" in README or @master | Four states, standards, PROJECT_GUIDANCE, mandatory gate |
| **Registered variant** | Projects whose entry is not named BRIEF.md (e.g. knowledge-base KB-BRIEF.md) | Declare `entry_file`/`journal_dir` per 26.3; otherwise same as full BRF | Only the entry filename |

- **Birth check (mandatory at new-project initialization)**: ① contract-header `brf_version` filled (except the framework itself, whose version is in the stage line); ② `stage` is a one-line status (≤120 chars, narrative to current); ③ multi-environment projects have `environment` + topology table declared (23.2); ④ an admission tier chosen and declared. The release template (`references/发布模板/BRIEF.md`) already carries a `brf_version` placeholder, so new projects just fill it — plugging "born missing" at the source.
- **Machine check**: the gate (16.1) and patrol (26.1) check birth quality — missing `brf_version` ERROR (except the framework itself and the lightweight tier), overlong stage WARN, undeclared variant WARN.
- **Deliberately not forced**: code projects are not required to adopt four states (the lightweight tier is legitimate), not every project must install a gate (patrol covers breadth), variants are not forced to rename (26.3).

#### 26.3 Entry-variant registration

**Path checks (v1.18).** If a declared journal_dir is unavailable, report the failure without substituting another journal. When no path is declared, follow the project layout. Check both the template path `context/current.md` and the nested path `project-context/context/current.md`. If both exist and authority is unclear, report the ambiguity. Do not choose by modification time.

BRF's default entry is root `BRIEF.md`, but real projects have legitimate variants (a knowledge base uses `KB-BRIEF.md`, multi-line projects have per-line entries). **Variants are allowed but must be registered**, otherwise filename-based scanners/patrol miss them (in the inventory the knowledge base was missed by the 11-09 filename scan):

- Declare `entry_file` (the actual entry filename) and `journal_dir` (the actual journal location, if not `project-context/journal/`) in the project's `@master` block.
- Scanners/patrol **read the declaration first, then discover the entry by it**; with no declaration, fall back to default `BRIEF.md` + `project-context/journal/`.
- A variant project still satisfies the contract header and write-back contract — what changes is the filename and location, not the discipline.
- **No forced renaming**: forcing KB-BRIEF.md to BRIEF.md would break the knowledge base's existing references and user habits; registration suffices.

#### 26.4 Project closure & function migration

See Ch. VIII Scenario 10. Key points: when a function migrates out / a project stops, the old root is **marked archived + pointer, not deleted**; the new entry registers the takeover; journal/changelog leave a trace; patrol then recognises "archived" instead of misreporting "missing BRIEF". Life/death is the human's call; the script only reports "suspected zombie root".

#### 26.5 Division of labour and deliberate exclusions

| Mechanism | What it covers | Relation to this chapter |
|---|---|---|
| 16.1 Per-project gate | Depth: this project's four-state / write-back / birth quality | After patrol flags ERROR, enter the project and run the gate to diagnose |
| 26.1 System patrol | Breadth: which of all projects have problems | Closes the "gate installed in only a few projects" coverage blind spot |
| 25.4 Staleness detection | Per-project write-back freshness criteria | Patrol reuses the same criteria in batch |
| 18.2 Task-size tiering | Per-task L/M/H | Orthogonal to 26.2 project admission tiers |
| Scenario 7 / Scenario 10 | Project closure / function migration | 26.4 gives the lifecycle an end |

**Deliberately excluded**: forced variant renaming, forcing full four-state on code projects, automatic environment-detection tooling (zero-dependency line), patrol auto-backfill/auto-archive/auto-life-death-judgement (same red line as 25.4 — context-free auto-writing overwrites the truth), and turning patrol into a resident service or real-time hook (plain script, run on demand, no platform binding).

> Chapter point: v1.16 extends BRF from a "single-project handoff spec" to "multi-project system governance" — **born compliant** (template field + birth check), **not writing back gets caught** (patrol breadth + upgraded gap criteria), **lifecycle has an end** (admission tiers + variant registration + closure/migration). All ride on pure Markdown and on-demand scripts — no hooks, no auto-writing, no forced renaming.

---

### XXVII. Optional Check Layer, Post-release Reconciliation & Relay Acceptance (new in v1.17)

> **What this chapter solves**: v1.0→v1.16 wrote out "how to hand off, how to write back, how to patrol" in full, but three things still rested on self-discipline — ① **checking by conscience**: desensitization is a manual item-by-item pass (15.3), Chinese-English bilingual sync rests on the writer's conscience, and the release record (tag / main / BRIEF / current / entries) sits in five places with no reconciliation point; the 2026-11-27 release readback even hit the "raw first read returns the old version" CDN-cache trap; ② **acceptance by conscience**: the hander has five questions (17.3), the receiver has no acceptance gate — whether a blank-session Agent actually understood after taking over is unverifiable; ③ **the tool/spec boundary was once ambiguous (H2)**: the spec referenced scripts the public package does not contain, leaving readers to wonder "is this a dependency?". This chapter makes all three explicit: checks are an optional layer, reconciliation has fixed points, acceptance has a questionnaire, and the boundary is written into the spec.

#### 27.1 Boundary: the spec does not depend on tools; tools never ship in the public package (H2 closed)

- **The core spec is pure Markdown with zero runtime dependencies** — any check tool is an **optional external enhancement layer**, not a precondition for the spec to stand. Without any script the spec still stands in full and can be executed manually.
- The spec only defines "what to check + what to output + which red lines to hold"; language, implementation and directory layout are the adopter's choice.
- Reference implementations live in the BRF project space's local tool layer (`four-state-gate` / `brf-patrol` / `brf-lint` / `brf-spec-check`) and are **not shipped in the public release package**; every tools reference in the spec carries this note, eliminating dangling references.
- **Tool red line (same source as 25.4 / 26.1)**: reports, never writes — no auto-backfill of truth, no auto-fix, no auto-archive; reports split into ERROR / WARN (inheriting 17.5); whether and how to fix is the human's call.

#### 27.2 Optional read-only check layer: three machine checks

Beyond the four-state gate (16.1) and system patrol (26.1), add three optional read-only machine checks. All "define the check item, implementation is your choice, reports-never-writes":

| Check item | What it checks | Relation to the baseline |
|---|---|---|
| **Desensitization machine check** | Regex-scan the release source file set against the 15.3 four-category checklist (credentials / intranet identifiers / personal privacy / bare absolute paths), output file + line + category | The 15.3 manual item-by-item pass remains the baseline; the machine check only helps discovery, never replaces the manual pass, never auto-rewrites |
| **Chinese-English consistency machine check** | Bilingual spec chapter-count / version parity, README version badge vs spec parity, bilingual template key fields (`brf_version` etc.) parity | Chinese is authoritative (as README.en declares); the machine check reports divergence, the sync fix is done by a human |
| **Release-record lint** | BRIEF stage ↔ current `last_updated` ↔ Resolved release record ↔ platform-entry derived views: four-source version + commit consistency; optional online reconciliation of the remote tag (see 27.3) | 16.2 derived-view consistency is a subset; lint nails down the "release record" specifically |

- **Output convention**: each item PASS / WARN / ERROR + evidence (file / line / field), non-zero exit on failure; no conclusions without evidence.
- **Minimal reference implementations**: `tools/brf-spec-check.ps1` (desensitization + Chinese-English consistency), `tools/brf-lint.ps1` (release-record lint, `-Online` for remote reconciliation) — both PowerShell, plain file, zero dependency, not shipped in the public package; other projects may reuse them or choose their own language.
- **Deliberately not done**: auto-desensitization rewriting (context-free rewriting destroys truth and historical originals, 12.5), treating machine checks as a pre-release gate (the optional layer is not a gate; the manual pass remains the baseline), real-time scanning hooks.

#### 27.3 Post-release reconciliation: five-source consistency

The release gate (15.3) guards "before release"; this section guards "after release" — the release action completing ≠ the release record being consistent everywhere. The 2026-11-27 v1.16 release readback hit two real traps: the raw first read returned old content (upstream CDN cache lag), and "local says released, the entry still says the old version". Hence fixed reconciliation points:

- **Five sources**: ① the commit the remote tag points to; ② remote main HEAD; ③ BRIEF stage (version + commit + tag); ④ the current Resolved release record; ⑤ platform-entry derived views (`AGENTS.md` / `CLAUDE.md`, 16.2).
- **Reconciliation timing**: immediately after release (readback verification is part of the release action, not optional); at takeover (the 9.1 recovery protocol compares release records; on mismatch, reconcile first, then work).
- **Criteria**: tag commit == stage commit == Resolved commit == entry commit; main == tag commit (main moving ahead only WARNs, never fails — main may carry post-release non-spec commits); version numbers consistent across all five sources.
- **Remote read failure**: mark "unverified" into the 17.2 UNKNOWN ledger; **never presume the release succeeded or failed**; without readback evidence, never write "verified" (17.1).
- **Readback channel discipline**: raw / CDN channels may lag behind cache; a first read returning old content is not judged a release failure — authoritative verification goes through the hosting platform's API backend (commit / file-content endpoints); record the channel and time in the validation statement.
- **Minimal reference implementation**: `brf-lint.ps1 -Online` (tag ↔ the four local sources; main moving ahead only warns), not shipped in the public package.

#### 27.4 Relay acceptance: the receiver-side gate

The 17.3 five questions are the quality gate of the **hander's hand-off action**; this section is the acceptance gate of the **receiver's takeover** — the two ends correspond, closing the loop. Two pieces:

**A. Decision graph (takeover scenario SOPs)**: on meeting a divergence, the taker follows the graph instead of guessing:

- Entry date differs from the journal → compare journal and commit records → sync the two timestamps only after confirming a business change; if there is only an evaluation journal, record the false-alarm reason.
- Release version differs from the local record → read the commit the remote tag points to → compare BRIEF stage → update current Resolved and the derived entries → rerun the checks (27.2 / 27.3); a failed remote read is marked unverified.
- Concurrent writes → record the target file's hash before starting → re-check before writing → if changed, re-read and merge the differences before writing (the operational fallback of Ch. XIX's single-writer discipline).
- Deployment status unknown → check the deployment manifest and the live site → if unreadable or evidence is missing, register UNKNOWN (24.2); **never presume there is no deployment**.

**B. Five blank-session acceptance questions**: give the taker only BRIEF, current and the last three days of journal (no session history, no oral background); answer item by item with evidence; the reviewer checks against the table — all five correct passes:

| # | Question | Verification basis |
|---|---|---|
| 1 | What is the maintenance object? | BRIEF's dual-track declaration, distinguishing project space from public package |
| 2 | What is the latest release? | The stage's version and commit, consistent with Resolved (27.3) |
| 3 | What blockers remain? | Open and UNKNOWN, distinguishing awaiting-verification from completed |
| 4 | Which actions are restricted? | BRIEF's update rules and the standards they point to: no auto-backfill of truth, no credential leakage |
| 5 | What to do first next? | First check the gaps of still-active projects; dormant projects wait for restart |

- **Acceptance failure ≠ the taker's fault**: any unanswerable question means the handoff material has a gap (missing BRIEF entry / stale current / journal gap); fix the material and re-accept — this is the receiver-side mirror of 17.3.
- **Scale fit**: lightweight-tier projects (26.2) may reduce to three questions (object / blockers / next step); registered variants answer by their declared entry.

#### 27.5 Division of labour and deliberate exclusions

| Mechanism | What it covers | Relation to this chapter |
|---|---|---|
| 15.3 Release gate | Before release: four-state closure + desensitization pass | 27.2's desensitization machine check is its optional aid; 27.3 guards after release |
| 16.1 Gate / 26.1 Patrol | Four-state / write-back / birth quality / cross-project health | 27.2's three checks are same-layer optional extensions, same red line |
| 17.3 Handoff five questions | Quality of the hander's hand-off action | 27.4 is the receiver-side acceptance; the two ends correspond |
| 16.2 Entry adapter | BRIEF ⇄ derived-view mapping | 27.3 brings derived views into the five reconciliation sources |
| 9.1 Recovery protocol | Takeover alignment | 27.4's decision graph supplements its scenario SOPs |

**Deliberately excluded**: shipping check scripts in the public package (the H2 boundary, 27.1), auto-desensitization rewriting / auto-fix / auto-backfill (same red line as 25.4), treating optional checks as a mandatory release gate (the manual pass is the baseline), real-time scanning / resident services / platform hooks (zero dependency, run on demand), token scheduling / vector memory / orchestration frameworks (same as 17.6).

> Chapter point: v1.17 turns "check, reconcile, accept" from conscience into mechanism — **checks are an optional layer** (the spec does not depend on tools; tools report, never write), **reconciliation has fixed points** (five-source consistency + readback channel discipline), **acceptance has a questionnaire** (decision graph + five blank-session questions). The core spec remains pure Markdown with zero runtime dependencies; every script lives in the project space's local tool layer and never ships in the public package.

### XXVIII. Interactive collaboration and evolving intent (new in v1.20)

#### 28.1 Start with an open question

Users can decide what they want after seeing an outcome. Show the most useful excerpt, difference or experiment first. Explain what it establishes and what remains uncertain. Ask one specific question only when different answers materially change the next step. Continue safe work within existing authority.

| Purpose of the remark | Useful response | Do not infer |
|---|---|---|
| Idea or exploration | Restate the problem and offer an example or alternative explanation | A commitment or selected solution |
| Trial | Make a small reversible sample and state its limits | Permission for bulk edits, deployment or sending |
| Preference | Treat it as provisional and show trade-offs | A permanent constraint or exclusion of alternatives |
| Decision | Execute within scope and record under Chapter XIV | Authority over other projects or external actions |
| Reflection or challenge | Explain the evidence and reassess assumptions against results | Rejection or a rollback request |

These cues can overlap, change or occur in any order. Do not ask users to label stages or classify by keywords alone. Attribute interpretations. When the user clearly changes the goal, adjust affected work while preserving valid constraints and results.

#### 28.2 Update direction from feedback

1. **Separate facts from interpretations.** Identify inspectable results and actual user feedback. Mark the maintainer's interpretation as a revisable hypothesis. Evidence can overturn an assumption but cannot grant permission.
2. **Assess the effect of a new topic.** Incorporate additions. Keep a return point for a detour, answer it and resume the active work unless cancelled. Pause conflicting actions when goals conflict. Apply a clear replacement directly. Ask only when ambiguity materially affects scope, cost or irreversible actions.
3. **Preserve the reason for change.** Record the prior direction, triggering feedback, new direction and retained work. Link superseded decisions under 14.6. Keep unadopted ideas in the journal without automatically creating Open items, tasks or permanent rules. Reserve UNKNOWN for unresolved facts that block action.

#### 28.3 An interactive checkpoint in the existing five lines

Use the five lines from 25.2 when a handoff, change of direction or interruption could lose an important judgment. Fictional example:

- Time: Monday afternoon, weekly report trial.
- Action: Made two previews to explore automatic delivery. Chose the return rate because it was the only metric above its alert threshold this week (preview table 1). After seeing them the user said, “I want to discuss anomalies first. We might never send it.”
- Decision: Keep anomaly extraction. Sending is not authorized. The maintainer suspects causes matter more, pending confirmation.
- Artifacts: Both previews are in drafts/weekly.md. Nothing was sent or scheduled.
- Open and next: Show two explanations for the same anomaly for comparison. Delivery channels were a detour. Return to the previews if the topic comes up again.

Ordinary discussion needs no separate form, full transcript or private reasoning. Retain feedback, evidence and choices that matter for subsequent work. A checkpoint grants no new authority and cannot replace execution checks under 23.4.1.

#### 28.4 Relay acceptance

Run the fresh-session test in 27.4 with only the five lines above. The receiver should identify the original aim, reason for change, confirmed points versus tentative interpretation, reusable work and next interaction. Fail if the receiver schedules delivery, treats guesses as requirements, demands a complete specification first or loses the discussion point. If asked “Why pick this anomaly?”, explain the selection and return to the comparison without changing topics or undoing work. If the rationale is missing, check the artifacts first and acknowledge any remaining uncertainty.

**Deliberately excluded**: turning ideas automatically into Open items, tasks or permanent rules (same red line as 25.4); requiring users to label exploration or decision stages; a separate form, template or heavy schema for interaction; promoting one-off preferences into permanent constraints; treating a checkpoint as a substitute for the 23.4.1 execution check.

### XXIX. Goal alignment and outcome verification (new in v1.21)

#### 29.1 Three questions before execution

Imagine every planned step succeeds. Would the user still face the original problem in practice? If so, revise the approach. Use these questions to guide judgment. Handle simple tasks directly without a mandatory interview or fixed headings.

1. **What needs solving?** Identify the user, setting and constraints from the latest explicit feedback. If the goal is evolving, name the uncertainty this iteration should reduce under Chapter XXVIII.
2. **How should we proceed?** Compare keeping the current workflow, simplifying it and adding a solution on value, implementation cost, maintenance and risk. Test the premise most likely to invalidate the approach first. Trace inputs, configuration, callers and dependent outputs before changing a shared process.
3. **What counts as done?** Identify the deliverable, actual entry point, observable result and critical failure condition. Proceed when clear. Obtain agreement before changing deliverables or lowering acceptance criteria. Switch independently between authorized equivalent methods.

#### 29.2 Choose evidence by phase

| Purpose | Evidence that supports a judgment | Claim still unsupported |
|---|---|---|
| Exploration | Samples reveal differences, ruled-out assumptions and questions left to the user | The user selected a solution |
| Trial | A key effect or counterexample is reproducible under stated conditions | It works in every environment |
| Implementation and delivery | Follow the agreed entry point to a usable outcome and check the normal path and most fragile boundary | Untested deployment, sync or external actions also succeeded |

Example: a user wants to read anomalies on a phone. Two static mockups can support a density comparison. For a usable report, open the export in the target reader and check that the value, unit and explanation remain visible together on a narrow screen. A successful export command proves only generation. Actual sends or overwrites still require authorization.

#### 29.3 Three checks after execution

- **Did it work?** Use the four parts of 17.1 to record the conclusion, method, result and unverified items. Scope each claim. Verified covers the agreed goal. Partially verified covers only some conditions. Unverified lacks a direct check. Blocked identifies the impediment and its effect. Report an observed failure explicitly. Different steps can have different outcomes, for example “Export verified, phone review blocked.”
- **Could it be better?** Check the effort left to the user and remove steps without benefit. Suggest improvements outside scope separately. Distinguish environmental limits, missing permission, maintainer limitations and an approach yet to be found. Claims of impossibility require evidence.
- **Why did it fall short?** Record reproducible symptoms and the hypothesis. After two unsuccessful fixes under the same hypothesis, stop repeating it, change the evidence or approach. After the fix, replay the failing sample under the original conditions and check a previously passing sample for regressions. For charges, sends or overwrites, check for side effects at the first ambiguous failure. Continue independent work and report attempts and the smallest step needed to unblock progress.

#### 29.4 Feed lessons back into the framework

For recurring omissions or consequential failures, use the existing 25.2 journal for the symptom, evidence, confirmed cause or hypothesis, correction and retest. Propose a check that catches recurrence and update the relevant checklist once agreed. Replay both a failing and a normal sample to check detection and false positives. Responding to feedback and disproving hypotheses can both be successful exploration.

Apply the same discipline to BRF. What harm does an example demonstrate? Can existing sections cover it? Does the benefit justify upkeep? Reuse existing statements and journals without adding routine forms.

**Deliberately excluded**: turning the three questions and three checks into forms, scorecards or a fixed pre-delivery printout, substituting tool exit codes or dry-run output for outcome verification, treating untested environments as successful, repeating the same retry without new evidence, replacing the 17.1 unverified statement with "did my best", and turning lesson capture into a mandatory retrospective or a standing ledger.
