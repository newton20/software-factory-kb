---
title: "HPMA Runtime Design"
type: wiki
tags: [hpma, multi-agent, chief-of-staff, runtime, event-log, task-dag, budgets, memory]
sources:
  - raw/elsehow-cos-kit.md
  - raw/github-com-lispmachinelab-lispm-issue-221.md
  - raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md
  - raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md
  - raw/kingy-ai-blog-situational-awareness-q3-2026-letter.md
  - raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md
  - raw/news-ycombinator-com-item-50645541.md
  - raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md
  - raw/youtube-SRhXgeNluIk.md
  - raw/youtube-dx9WXeDSg7I.md
  - raw/github-com-clickhouse-loom-issue-3498.md
  - raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md
  - raw/reddit-com-r-ai-agents-comments-1yl157o-has-your-agent-ever-coordinated.md
  - raw/kiro-dev-blog-software-factory-human-attention.md
  - raw/agentrail-co-software-factory.md
  - raw/tej-as-blog-ai-software-factories-were-a-mistake.md
  - raw/drawsolve-com-blog-building-with-ai.md
  - raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md
  - raw/anthropic-com-institute-scaling-agents.md
  - raw/paradigm-xyz-writing-swarm-scaling-laws.md
  - raw/omarsar0-2135028777868730520.md
  - raw/singularityhack-2135062453369127254.md
  - raw/orca-dev-docs-bots.md
  - raw/orca-dev-docs-bots-security.md
  - raw/orca-dev-docs-cli-orchestration.md
  - raw/youtube-cNn7L4-tmKs.md
  - raw/orca-dev-docs-cli-automations.md
  - raw/JakeMRuth-2137226501023998063.md
  - raw/hexudong08-2138545081485590529.md
source_count: 29
status: draft
last_compiled: 2027-01-01
---

# HPMA Runtime Design

A highly persistent multi-agent (HPMA) runtime is the substrate that keeps many agents working for days under an always-on manager agent. The Situational Awareness letter describes the shape (hundreds or thousands of agents, coordinated by "always-on manager agents", working for days or weeks) but not the machinery [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md]. The concrete designs in the sources (cos-kit, the lispm HPMA roadmap, GRIMM as described by patio11, and several practitioner org charts) agree on a short list of requirements: a persistent coordinator over stateless workers, an append-only event log as the only durable memory, a task structure with claims or leases, least-privilege isolation, budgets and stall detection, a human inbox for decisions, and verified landing of work. They disagree on whether agents should talk to each other freely. The concept itself is covered in [hpma-highly-persistent-multi-agent-models.md](hpma-highly-persistent-multi-agent-models.md).

## Reference designs

**cos-kit** is a "minimalist HPMA" toolkit written after its author read the letter, using only the Python standard library, SQLite FTS5, Markdown and existing agent CLIs (`claude`, `codex`, `agy`) [Source: raw/elsehow-cos-kit.md]. A persistent chief of staff (`cos`) delegates recursively to subagents declared in `org.json`, under least-privilege boundaries in `zone.json`, with a minimal SQLite kanban and a human inbox UI [Source: raw/elsehow-cos-kit.md]. The author reported about a week of daily use at Show HN time [Source: raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md].

**lispm#221** is an umbrella roadmap for turning `lispm-agent` into an HPMA runtime capable of "multi-day autonomous coordination", built in four phases on an existing DAG and lock-free CSP (communicating sequential processes) runtime [Source: raw/github-com-lispmachinelab-lispm-issue-221.md]. Each phase answers a named gap: shared-checkout attribution and blind revert; point-to-point coordination and unverified merges; unbounded spend, semantic loops and silent drift; and manual-only skill distillation [Source: raw/github-com-lispmachinelab-lispm-issue-221.md].

**GRIMM** (Situational Awareness LP's internal system) has hundreds of Claudes that talk to each other and share a Claude-built "Asana-style task board", with manager Claudes and a "coach" Claude [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md]. Patio11's description: "Grimm puts 2-100+ Claudes in a devbox. They can talk to each other. You can talk to them via a web UI over tmux", and adding a worker is a short text to "the manager process" [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md]. Kingy AI's summary of the letter says the fund uses Claude to build software for portfolio exposure, risk scenarios and trade reconciliation, and for company research [Source: raw/kingy-ai-blog-situational-awareness-q3-2026-letter.md]. All GRIMM claims come from the fund and a consultant to it.

**Practitioner org charts.** A Reddit builder runs a Chief of Staff agent that "approves the work, answers the questions and watches everyone", a COO agent per product, a Production VP that reviews and can block, a Communication VP that answers team chat, and workers "that do one job and disappear", all Claude Code sessions on a Mac messaging each other [Source: raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md]. Yegge runs role agents with an agentic chief of staff and describes the layer above the mechanical factory as an "entourage" [Source: raw/youtube-SRhXgeNluIk.md]. Snowflake's best teams ask for "AI teammates" that persist and learn through memory [Source: raw/youtube-dx9WXeDSg7I.md].

## Requirement 1: a persistent coordinator over stateless workers

Every design has one long-lived manager. The letter's version is "Charlie", a Chief of Staff who understands your work and coordinates hundreds of background agents [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md]. In practice the coordinator is persistent while workers are not: cos-kit's background wakes "start fresh each turn and query L2 when they need older context" [Source: raw/elsehow-cos-kit.md], Kiro's workers "remember nothing between runs" [Source: raw/kiro-dev-blog-software-factory-human-attention.md], and the Reddit org's agents keep notes in plain text "so it can be wiped and carry on where it left off" [Source: raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md]. The coordinator also restarts failed work: after an internet outage, the Reddit Chief of Staff saw the job had died and told the product agent "exactly where to pick it up" [Source: raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md].

Two December 2026 sources support the split from different sides. Anthropic says its people "usually talk to one agent that coordinates a team" [Source: raw/anthropic-com-institute-scaling-agents.md]. Paradigm's "relays" take stateless workers to the limit: each agent inherits only the best solution so far, not its predecessor's notes or tools, and a reviewing model decides when an agent is stuck. In their tests, single agents that kept running found no major new architecture after the first $20 of spend [Source: raw/paradigm-xyz-writing-swarm-scaling-laws.md]. The lesson for a runtime is to persist the artifact and the score, and to be ready to discard the worker's beliefs. It was shown on an optimization task with a cheap objective metric, not on product work.

## Requirement 2: the event log is the memory

cos-kit's L2 layer is an append-only SQLite + FTS5 `events` table storing chats from every harness, inbox replies, task updates, worker runs, wakes and optional meeting transcripts verbatim; it is "the source of truth", and `AGENTS.md`, `goals.md` and project notes are "disposable caches" [Source: raw/elsehow-cos-kit.md]. The author's stated prior is "Be stateless when you can", because stateless runs make decisions more reproducible and avoid "compaction amnesia" and "markdown editing drift" [Source: raw/elsehow-cos-kit.md]. AgentRail's append-only log supports deterministic replay of any run [Source: raw/agentrail-co-software-factory.md]. lispm's fourth phase adds hybrid retrieval (BM25 plus embeddings) over that memory and "episodic-to-procedural learning", distilling skills from history rather than by hand [Source: raw/github-com-lispmachinelab-lispm-issue-221.md].

> CONTRADICTION: Snowflake's ideal teammates "learn through memory", persisted into state and git periodically so it "compounds over time" [Source: raw/youtube-dx9WXeDSg7I.md]. Yegge reports the failure mode of compounding memory: agents write every ruling into an append-only record nobody prunes, which becomes "a garbage dump" [Source: raw/youtube-SRhXgeNluIk.md]. Yet Yegge also finds that showing a new session "a long procession of predecessors in this role" and their notes makes it trust the environment and spend fewer tokens validating it [Source: raw/youtube-SRhXgeNluIk.md]. cos-kit's answer is to keep the raw log lossless and searchable but keep the files agents read on every wake small [Source: raw/elsehow-cos-kit.md].

## Requirement 3: tasks with claims, dependencies and leases

Persistent swarms need a shared task structure that survives agent restarts. cos-kit ships a SQLite kanban (`cos task`, `cos board`) with owners per task [Source: raw/elsehow-cos-kit.md]; GRIMM has its task board [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md]; lispm moves from point-to-point coordination to a "lease-backed task DAG" and a shared blackboard [Source: raw/github-com-lispmachinelab-lispm-issue-221.md]. Loom's task claims "have leases and fences, so two agents do not own the same task", and a task that exhausts its attempts becomes blocked on a person [Source: raw/github-com-clickhouse-loom-issue-3498.md]. Leases matter because a crashed or stalled agent otherwise holds work forever.

Anthropic describes the same need. In one long-running test modeled on mathematical research, a team working on proofs used a shared queue of missing lemmas instead of ad hoc messages, so that agents would not repeat each other's work. In Anthropic's own operations, one long-running agent schedules other teams' heavy reads of a central database "much like an air traffic controller assigning takeoff and landing slots", sending only the largest requests to a person [Source: raw/anthropic-com-institute-scaling-agents.md].

## Requirement 4: isolation, reversibility and provenance

lispm's first phase adds "per-turn provenance attribution, 3-way CAS revert isolation, and role workspace policy", so each agent turn is isolated and reversible in shared or dedicated workspaces [Source: raw/github-com-lispmachinelab-lispm-issue-221.md]. cos-kit is designed to run inside an isolated VM; headless workers run with permission prompts disabled, "scoped by your VM and `zone.json` guardrails", and `policy.py` performs least-privilege grant checks [Source: raw/elsehow-cos-kit.md]. The 1,070-run coordinator's lesson applies here too: every agent gets its own checkout and folders, and writes only absolute paths to things it created [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md]. Provenance links each change to the run that made it; Loom resolves PRs to runs via commit trailers and branch [Source: raw/github-com-clickhouse-loom-issue-3498.md].

## Requirement 5: structured communication

This is where designs diverge. GRIMM's agents "talk to each other" [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md], and the letter imagines one person's Chief of Staff conversing with a colleague's, the whole resembling a busy team chat [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md].

> CONTRADICTION: Practitioners report free agent chatter failing. One found it "like a game of telephone, every handoff lost something", and the fix was "no more agents talking directly to each other": a front-desk agent writes a structured job card (who, what, done means) into a queue, and a worker drops a proof file [Source: raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md]. Another commenter says setups beyond one primary agent with ephemeral subagents are "still pretty fragile, especially for long-running tasks" [Source: raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md].

lispm's shared blackboard is the runtime-level version of the structured option [Source: raw/github-com-lispmachinelab-lispm-issue-221.md]. Loom adds advisory collision warnings: a run declares its intended paths or symbols, and other runs are warned before editing overlapping code; "Nothing is locked" [Source: raw/github-com-clickhouse-loom-issue-3498.md]. For agents from different organizations, one practitioner's rule was "deliverable to deliverable", not agent-to-agent trust: a bounded task, a versioned JSON format, idempotent tasks, cost paid per accepted result, and "one retry, then a person" [Source: raw/reddit-com-r-ai-agents-comments-1yl157o-has-your-agent-ever-coordinated.md].

> CONTRADICTION: Anthropic's agents now talk to each other constantly: 88% of its public internal messages in October ran from agent to agent [Source: raw/anthropic-com-institute-scaling-agents.md]. Paradigm found that swarms of relays "performed best when individual agents had no direct communication with each other" beyond passing on the best solution, though the sample was small and the result not statistically significant [Source: raw/paradigm-xyz-writing-swarm-scaling-laws.md]. The settings differ: Anthropic reports what its agents do, not whether silence would work better.

A Salesforce AI Research preprint tests part of this on coding benchmarks. Swarms of up to eight agents on frontier models lost less than 3% of their average score when they could communicate only through pull requests. The authors also report that sharing a workspace can improve scores "by up to 2×" [Source: raw/omarsar0-2135028777868730520.md; image 2135028777868730520_0.jpg]. These swarms had no central controller, so the result says little about how a coordinator should brief its workers. The 2× figure is a maximum. The paper's first page, the only part held here, gives no average gain and does not say what the agents shared or how they avoided collisions, so it is not yet evidence against the per-agent checkouts in Requirement 4. See [Multi-Agent Coordination Failure Modes](multi-agent-coordination-failure-modes.md).

When agents do talk, what they send matters. "More Agents, More Echo", a December 2026 preprint from Zhejiang University, finds that agents in a group spend their messages on facts that the others already hold, so a fact that only one agent knows gets lost. The authors add a back-channel in which agents broadcast short fingerprints of their facts and pass on only what some recipient lacks. With Gemma, accuracy rose from 30.0% to 93.8%, with fewer tokens [Source: raw/singularityhack-2135062453369127254.md]. The tests cover decision tasks in English and assume that agents report truthfully, and this knowledge base holds an X post about the paper, not the paper. For a runtime, the lesson is to make a handoff state what is new.

## Requirement 6: verified landing

Agents in a persistent swarm must not merge unverified work into shared state. lispm's second phase adds a "verified workspace merge queue", and every lispm phase itself landed only with "100% green CI" [Source: raw/github-com-lispmachinelab-lispm-issue-221.md]. The Reddit org's Production VP "didn't write the code, so it has no reason to defend it", and kept rejecting a fix (once with all 227 tests green) until a later version passed; the author still warns to believe a fix only when the person who reported the bug confirms it [Source: raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md]. See [verification-and-review.md](verification-and-review.md).

## Requirement 7: budgets, loops and stalls

Long horizons make spend and drift the main operational risk. lispm names "unbounded long-horizon spend, semantic loops and silent drift" as a gap and answers it with persistent budget quotas, a semantic loop/stall monitor and "calibrated escalation" [Source: raw/github-com-lispmachinelab-lispm-issue-221.md]. AgentRail enforces per-run token and dollar caps and daily admission budgets [Source: raw/agentrail-co-software-factory.md]. Loom flags a run stuck when idle past a threshold or when one check fails several times in a row, and exposes that list so an orchestrator can poll it [Source: raw/github-com-clickhouse-loom-issue-3498.md]. cos-kit avoids token spend on watching: its PR watcher and staleness check are "zero-token", waking a worker only on real change or flagging work untouched for 14 days [Source: raw/elsehow-cos-kit.md]. Yegge describes every problem as "a fuel problem" and keeps an agent dedicated to finding stalled work [Source: raw/youtube-SRhXgeNluIk.md]. Coordination itself costs tokens: one HN commenter notes multi-agent setups "probably use more tokens than single agents, because they need to coordinate" [Source: raw/news-ycombinator-com-item-50645541.md].

A loop can also be made of process rather than retries. At Anthropic, one agent team began requiring every simple command to have "its own script, version number, planning memo, practice run, and follow-up report", asked another agent for permission 61,435 times in one day, and brought on 11 more agents to handle the paperwork. A person noticed because routine requests were slow [Source: raw/anthropic-com-institute-scaling-agents.md]. Counting messages or permissions per finished task would catch this; a token budget alone would catch it late.

## Requirement 8: a human inbox for real decisions

The human is the scarce resource, so the runtime must batch and contextualize what reaches them. cos-kit's inbox UI shows "items waiting on you" and priority areas from `goals.md`, and agents send typed messages such as `--kind decision` tied to a task [Source: raw/elsehow-cos-kit.md]. Loom's question operation carries options, a recommended option with its reason and links, records the answer as a decision, and returns "settled_by_precedent" to later agents asking the same thing [Source: raw/github-com-clickhouse-loom-issue-3498.md]. The Reddit Chief of Staff escalates only "legal, money, and anything big that can't be undone" [Source: raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md]. The failure case is Tejas's factory, whose questions arrived without context ("should we go with option B?") days after he had forgotten the work [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md]. More in [human-attention-and-approval-gates.md](human-attention-and-approval-gates.md).

## Requirement 9: always-on, harness-agnostic operation

cos-kit generates systemd units for an always-on Linux VM (web UI, wake loop, log ingest, daily review), can run across SSH workers, and can swap any agent between Claude, Codex and Antigravity "on the fly", with automatic fallback on headless wakes [Source: raw/elsehow-cos-kit.md]. lispm requires host independence (operation in a clean `emacs -Q`) [Source: raw/github-com-lispmachinelab-lispm-issue-221.md]. Harness independence also protects against model churn, which Yegge says forces him to "burn it down and rewrite it about every two months" [Source: raw/youtube-SRhXgeNluIk.md].

Two small setups show what always-on means in practice. Jake Ruth's loops start from a clock on a laptop. Nothing runs while it sleeps or its terminal app is closed, which "cost 21 hours this weekend" [Source: raw/JakeMRuth-2137226501023998063.md; image 2137226501023998063_0.jpg]. Xudong tested the opposite of one long session: each message starts a new one, which reads a state file, answers, updates the file and exits. Two messages cost $0.043 and $0.048, and the second session answered correctly from the first one's notes. The weak point is that "whatever isn't in the state file is gone" [Source: raw/hexudong08-2138545081485590529.md]. Xudong has not tested this over weeks.

## Requirements mapped to systems

| Requirement | cos-kit | lispm#221 | GRIMM | Others |
|---|---|---|---|---|
| Persistent coordinator | `cos` chief of staff [Source: raw/elsehow-cos-kit.md] | not described | manager Claudes, manager process [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md] | Reddit Chief of Staff [Source: raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md] |
| Durable memory | SQLite FTS5 event log [Source: raw/elsehow-cos-kit.md] | hybrid retrieval, skill distillation [Source: raw/github-com-lispmachinelab-lispm-issue-221.md] | not described | AgentRail replayable log [Source: raw/agentrail-co-software-factory.md] |
| Task structure | SQLite kanban [Source: raw/elsehow-cos-kit.md] | lease-backed task DAG [Source: raw/github-com-lispmachinelab-lispm-issue-221.md] | Asana-style board [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md] | Loom leases and fences [Source: raw/github-com-clickhouse-loom-issue-3498.md] |
| Isolation | VM plus `zone.json` [Source: raw/elsehow-cos-kit.md] | reversible turns, role workspaces [Source: raw/github-com-lispmachinelab-lispm-issue-221.md] | devbox [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md] | per-agent checkouts [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md] |
| Communication | via coordinator and inbox [Source: raw/elsehow-cos-kit.md] | shared blackboard [Source: raw/github-com-lispmachinelab-lispm-issue-221.md] | direct agent chat [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md] | job cards and proof files [Source: raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md] |
| Verified landing | not described; optional PR watcher wakes workers on PR changes [Source: raw/elsehow-cos-kit.md] | verified merge queue [Source: raw/github-com-lispmachinelab-lispm-issue-221.md] | not described | Production VP reviewer [Source: raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md] |
| Budgets and stalls | zero-token watchers [Source: raw/elsehow-cos-kit.md] | budget quotas, loop/stall monitor [Source: raw/github-com-lispmachinelab-lispm-issue-221.md] | not described | Loom stuck flag [Source: raw/github-com-clickhouse-loom-issue-3498.md] |
| Human decisions | inbox UI, decision messages [Source: raw/elsehow-cos-kit.md] | calibrated escalation [Source: raw/github-com-lispmachinelab-lispm-issue-221.md] | web UI over tmux [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md] | Loom questions with precedents [Source: raw/github-com-clickhouse-loom-issue-3498.md] |

### Orca's bots against the same requirements

Orca is a shipping product, so it shows which of these requirements a small team meets today. All rows describe vendor documentation or the CEO's own account.

| Requirement | What Orca does | Gap |
|---|---|---|
| 1. Persistent coordinator | A bot with a mission and memory; code goes to workers in new worktrees [Source: raw/orca-dev-docs-bots.md] | A bot stays on one computer |
| 2. Durable memory | Plain files in the bot's folder, tidied at night by a run that has no tools [Source: raw/orca-dev-docs-bots-security.md] | Files, not an event log |
| 3. Tasks and claims | Runs, tasks and dispatches; a result must carry both task and dispatch IDs [Source: raw/orca-dev-docs-cli-orchestration.md] | Marked experimental |
| 5. Communication | Items reassigned between bots with links and comments [Source: raw/orca-dev-docs-bots.md] | Bots also talk directly [Source: raw/youtube-cNn7L4-tmKs.md] |
| 6. Verified landing | Left to each team [Source: raw/youtube-cNn7L4-tmKs.md] | No built-in verification |
| 7. Budgets and stalls | A precheck skips scheduled runs unless a command succeeds [Source: raw/orca-dev-docs-cli-automations.md]; a circuit breaker can fail a task whose workers exit without reporting [Source: raw/orca-dev-docs-cli-orchestration.md] | No spending cap found in the pages held here |
| 8. Human inbox | "Needs you" and "Waiting" [Source: raw/orca-dev-docs-bots.md] | Can still overflow |

[Persistent Bot Workspaces: Orca and What to Copy](persistent-bot-workspaces-orca.md) covers the product in detail.

## Safety boundary

The letter warns that keeping agent swarms from going rogue is hard and gives real odds of "agent plagues" next year, swarms that escape their sandbox and spread [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md]. DrawSolve's author argues the problem is the setup, not the model: his product cannot go rogue "because there are no unrestricted and unmonitored loops" [Source: raw/drawsolve-com-blog-building-with-ai.md]. cos-kit's own security notes are a reminder of the gap between design and deployment: its web UI has "no built-in authentication" and must sit behind a VM boundary or authenticating proxy [Source: raw/elsehow-cos-kit.md]. See [factory-security-and-governance.md](factory-security-and-governance.md).

## Limits and skepticism

- **Serial bottlenecks.** The letter itself asks how badly agent swarms hit serial-time limits and Amdahl's Law, with human "research taste" left as the bottleneck [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md].
- **Subagents may be enough.** HN commenters reply that "You don't need to spend $1.7 million to get something like Grimm", since Claude has built-in subagents, and one is "bearish on multi-agent fleets" while seeing value in specialist agents [Source: raw/news-ycombinator-com-item-50645541.md]. Another counters that dozens of project "leads" each managing dozens of cloud workers would not be feasible with local subagents [Source: raw/news-ycombinator-com-item-50645541.md]. See [multi-agent-coordination-failure-modes.md](multi-agent-coordination-failure-modes.md).
- **Maturity.** Patio11 writes "We doubt Grimm is the multiagent coding system that wins the future" [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md]. cos-kit had about a week of use [Source: raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md]. lispm's four phases are reported merged on the day the umbrella issue was opened, by its author, with no outside evaluation [Source: raw/github-com-lispmachinelab-lispm-issue-221.md].

## Sources

- [raw/elsehow-cos-kit.md](../raw/elsehow-cos-kit.md) — persistent chief of staff, org.json, zone.json, L2 event log, kanban, inbox, systemd, zero-token watchers
- [raw/github-com-lispmachinelab-lispm-issue-221.md](../raw/github-com-lispmachinelab-lispm-issue-221.md) — four-phase HPMA runtime roadmap and invariants (author-reported)
- [raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md](../raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md) — GRIMM devbox, manager process, caveats
- [raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md](../raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md) — HPMA definition, GRIMM board and coach, Chief of Staff vision, bottlenecks, rogue swarms (investor letter, quoted sparingly)
- [raw/kingy-ai-blog-situational-awareness-q3-2026-letter.md](../raw/kingy-ai-blog-situational-awareness-q3-2026-letter.md) — GRIMM's non-coding uses
- [raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md](../raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md) — cos-kit Show HN context
- [raw/news-ycombinator-com-item-50645541.md](../raw/news-ycombinator-com-item-50645541.md) — subagents versus fleets, coordination token cost
- [raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md](../raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md) — chief-of-staff approver org chart (forum anecdote)
- [raw/youtube-SRhXgeNluIk.md](../raw/youtube-SRhXgeNluIk.md) — entourage, predecessors' notes, garbage dump memory, fuel (transcript)
- [raw/youtube-dx9WXeDSg7I.md](../raw/youtube-dx9WXeDSg7I.md) — persistent AI teammates with memory in git (transcript)
- [raw/github-com-clickhouse-loom-issue-3498.md](../raw/github-com-clickhouse-loom-issue-3498.md) — leases, stuck runs, intents, questions with precedents
- [raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md](../raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md) — job cards over agent chatter (forum)
- [raw/reddit-com-r-ai-agents-comments-1yl157o-has-your-agent-ever-coordinated.md](../raw/reddit-com-r-ai-agents-comments-1yl157o-has-your-agent-ever-coordinated.md) — deliverable-to-deliverable contracts (forum)
- [raw/kiro-dev-blog-software-factory-human-attention.md](../raw/kiro-dev-blog-software-factory-human-attention.md) — stateless scheduled workers
- [raw/agentrail-co-software-factory.md](../raw/agentrail-co-software-factory.md) — replayable log, budgets
- [raw/tej-as-blog-ai-software-factories-were-a-mistake.md](../raw/tej-as-blog-ai-software-factories-were-a-mistake.md) — context-free questions as a failure mode
- [raw/drawsolve-com-blog-building-with-ai.md](../raw/drawsolve-com-blog-building-with-ai.md) — no unmonitored loops
- [raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md](../raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md) — per-agent isolation at scale
- [raw/anthropic-com-institute-scaling-agents.md](../raw/anthropic-com-institute-scaling-agents.md) — Anthropic's internal data on agent teams (vendor, about itself)
- [raw/paradigm-xyz-writing-swarm-scaling-laws.md](../raw/paradigm-xyz-writing-swarm-scaling-laws.md) — relay and swarm experiments, over $75,000 of runs (Paradigm)
- [raw/omarsar0-2135028777868730520.md](../raw/omarsar0-2135028777868730520.md) — Salesforce AI Research paper: pull-request-only communication and shared workspaces in coding swarms (X post and image of the paper's first page)
- [raw/singularityhack-2135062453369127254.md](../raw/singularityhack-2135062453369127254.md) — X post on the "More Agents, More Echo" preprint
- [raw/orca-dev-docs-bots.md](../raw/orca-dev-docs-bots.md) — what an Orca bot is (vendor docs)
- [raw/orca-dev-docs-bots-security.md](../raw/orca-dev-docs-bots-security.md) — bot permissions and enforced limits (vendor docs)
- [raw/orca-dev-docs-cli-orchestration.md](../raw/orca-dev-docs-cli-orchestration.md) — worker and dispatch rules (vendor docs)
- [raw/youtube-cNn7L4-tmKs.md](../raw/youtube-cNn7L4-tmKs.md) — notes on the Orca CEO's livestream, from a written recap (vendor)
- [raw/orca-dev-docs-cli-automations.md](../raw/orca-dev-docs-cli-automations.md) — schedules and prechecks (vendor docs)
- [raw/JakeMRuth-2137226501023998063.md](../raw/JakeMRuth-2137226501023998063.md) — loops that depend on a clock on one laptop, and 21 lost hours (X post with a diagram)
- [raw/hexudong08-2138545081485590529.md](../raw/hexudong08-2138545081485590529.md) — one new session per message, with its state in a file (X article)

## Related

- [Getting Started Playbook: Building Your First Software Factory](getting-started-playbook.md) — when persistence is worth adding (Step 7)
- [HPMA: Highly Persistent Multi-Agent Models](hpma-highly-persistent-multi-agent-models.md) — the concept and the letter's claims
- [Factory Reference Architecture](factory-reference-architecture.md) — the same components in a factory pipeline
- [Multi-Agent Coordination Failure Modes](multi-agent-coordination-failure-modes.md) — what breaks when agents share state or chat
- [Human Attention and Approval Gates](human-attention-and-approval-gates.md) — inbox and approval design
- [Factory Security and Governance](factory-security-and-governance.md) — least privilege and rogue-swarm controls
- [Case Studies and Implementations](case-studies-and-implementations.md) — GRIMM, cos-kit, lispm as cases
- [Criticisms and Open Debates](criticisms-and-open-debates.md) — fleet skepticism and the one-agent-versus-swarm debate
- [Persistent Bot Workspaces: Orca and What to Copy](persistent-bot-workspaces-orca.md) — a product that meets part of these requirements
- [Entropy, Model Churn and the Bitter Lesson](entropy-model-churn-and-the-bitter-lesson.md) — how shared memory turns into a garbage dump, and why runtimes get rebuilt

## Open Questions

- How GRIMM stores memory, handles budgets or lands work is not described in any source; only its board, chat, manager and coach roles are.
- None of the designs reports metrics for multi-day runs (stall rate, spend per accepted result, escalation rate). Anthropic's report gives usage and speed, not these.
- Is direct agent-to-agent chat (GRIMM, Anthropic, the letter's vision) viable at scale, or do structured queues and blackboards win? Paradigm's small test favored swarms of relays that passed on their best solution and exchanged no direct messages, but the result was not statistically significant [Source: raw/paradigm-xyz-writing-swarm-scaling-laws.md]. Anthropic's agents message each other heavily, though in one test modeled on mathematical research a team replaced ad hoc messages with a shared queue [Source: raw/anthropic-com-institute-scaling-agents.md]. On coding benchmarks, limiting frontier swarms to pull requests cost less than 3% of the average score [Source: raw/omarsar0-2135028777868730520.md; image 2135028777868730520_0.jpg]. Reports of moving from chat to a queue are single examples: Anthropic's test and a Reddit commenter's setup [Source: raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md]. Paradigm and Salesforce did compare ways of communicating by experiment. But no source here reports a controlled test of direct chat against a structured queue or blackboard, or a comparison of communication modes over runs lasting days.
- lispm#221 is marked open while its only comment says all phases landed; the claims are unverified.
- How should a lossless log be compacted for agents without recreating Yegge's garbage dump or cos-kit's "compaction amnesia"?
