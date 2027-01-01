---
title: "Factory Reference Architecture"
type: wiki
tags: [software-factory, architecture, orchestration, isolation, event-log, merge-queue, observability]
sources:
  - raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md
  - raw/docs-warp-dev-platform-software-factory.md
  - raw/firecrawl-dev-blog-ai-software-factory.md
  - raw/agentrail-co-software-factory.md
  - raw/mastra-ai-template-factory.md
  - raw/news-ycombinator-com-item-50548660.md
  - raw/github-com-clickhouse-loom-issue-3498.md
  - raw/github-com-svg153-canvas-software-factory-issue-470.md
  - raw/youtube-SRhXgeNluIk.md
  - raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md
  - raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md
  - raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md
  - raw/youtube-tnokpn0xs8c.md
  - raw/kiro-dev-blog-software-factory-human-attention.md
  - raw/tej-as-blog-ai-software-factories-were-a-mistake.md
  - raw/addyosmani-com-blog-software-factories.md
  - raw/elsehow-cos-kit.md
  - raw/simonwillison-net-2026-feb-7-software-factory.md
  - raw/youtube-EbZHAgYglbw.md
  - raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md
  - raw/news-ycombinator-com-item-50645541.md
  - raw/github-com-lispmachinelab-lispm-issue-221.md
  - raw/piotr_minkowski-2123697657936007565.md
  - raw/piotr_minkowski-2125346335046119426.md
  - raw/piotr_minkowski-2129880619702256030.md
  - raw/galfrevn-com-articles-agent-swarm.md
  - raw/claude-dev-blog-rethinking-claude-code-best-practices.md
  - raw/jonathannen-com-principles-of-loop-engineering.md
  - raw/claude-dev-blog-our-prs-doubled-every-45-days.md
  - raw/pauldix-com-elements-of-a-software-factory.md
  - raw/varunshenoy_-2133673232460845221.md
  - raw/zachlloydtweets-2134695330205810864.md
  - raw/orca-dev-docs-activity.md
  - raw/youtube-cNn7L4-tmKs.md
  - raw/orca-dev-docs-ways-to-run.md
  - raw/orca-dev-docs-remote-servers.md
  - raw/claude-com-resources-articles-agentic-coding-is-straining-ci-heres-how-.md
  - raw/anthropic-com-research-redesigning-source-control.md
  - raw/claude-dev-blog-solving-code-review-at-anthropic.md
  - raw/bcherny-2135821781680509089.md
  - raw/noahevans-2135839857742139567.md
  - raw/news-ycombinator-com-item-51028083.md
  - raw/JakeMRuth-2137226501023998063.md
  - raw/poteto-2137749795133354178.md
  - raw/hexudong08-2138545081485590529.md
  - raw/BHolmesDev-2138680056377401591.md
source_count: 46
status: draft
last_compiled: 2027-01-01
---

# Factory Reference Architecture

Published software factories differ in vocabulary but converge on the same skeleton: work enters from a queue, a coordinator plans and assigns it under a work-in-progress (WIP) limit, stage-specialized agents run in isolated workspaces, deterministic gates and independent reviewers check the result, a merge gate binds a human (or policy) decision to the exact change, and everything is recorded in a durable log that feeds observability and the outer improvement loop. Addy Osmani's compact version is "many harnessed loops running at once, fed by a queue of work and drained through a review gate into production" [Source: raw/addyosmani-com-blog-software-factories.md]. Firecrawl's survey (a vendor blog) puts it as "five stages with a gate at each one", in which "the coding agent is the cheapest piece" [Source: raw/firecrawl-dev-blog-ai-software-factory.md].

## Component diagram

```text
 TRIGGERS                       HUMANS: set intent, answer questions,
 issues, Slack/Linear/Jira,     approve plans and exact commits
 alerts, webhooks, cron scans,        |                  ^
 PR comments, app feedback            v                  |
        |                    +--------------------------------+
        v                    | APPROVAL INBOX / QUESTION QUEUE|
 +---------------+           | status board, "what needs me?" |
 | INTAKE+TRIAGE |           +--------------------------------+
 | filter, dedup,|                    ^            |
 | size, route   |                    | escalate   | answers
 +---------------+                    |            v
        |            +---------------------------------------------+
        +----------->| COORDINATOR (foreman / planner / chief of    |
                     | staff): plan, decompose, assign, relay       |
                     | questions, watch for stalls, enforce WIP cap |
                     +---------------------------------------------+
                        |  read/write                 | dispatch
                        v                             v
          +-----------------------+   +-------------------------------+
          | WORK REPRESENTATION   |<->| STAGE WORKERS (role prompts   |
          | board, beads, task    |   | kept in files): triage, plan, |
          | DAG; claims + leases  |   | implement, QA, review,        |
          +-----------------------+   | release, monitor              |
                                      +-------------------------------+
                                                  | runs inside
                                                  v
                                 +-------------------------------------+
                                 | ISOLATION: worktree / container /   |
                                 | devbox / cloud sandbox; no write    |
                                 | creds, scoped egress and tools      |
                                 +-------------------------------------+
                                                  | proposed change
                                                  v
  fail: retry, bounded;  +---------------------------------------------+
  then escalate to a  <--| VERIFICATION GATES: lint, tests, scope      |
  human (inbox above)    | judge, fresh-context reviewer               |
                         +---------------------------------------------+
                                                  | pass
                                                  v
                         +---------------------------------------------+
                         | MERGE QUEUE / EFFECTOR: exact-SHA approval, |
                         | CI, branch protection, post-merge watch     |
                         +---------------------------------------------+
                                                  |
                                                  v
                           RELEASE --> MONITOR --> new work items (to INTAKE)

 ===========================================================================
 DURABLE STATE: append-only event log / ledger (source of truth);
   AGENTS.md, briefs, goals as small disposable orientation caches
 CONTEXT LAYER: wiki, code index, decisions (ADRs), skills, team policy
 OBSERVABILITY: traces, metrics, spend, stuck-run flags ---> OUTER LOOP
```

## Triggers and intake

Work arrives from trackers, chat and machines rather than from a person typing prompts. Warp connects Slack, Teams, GitHub, GitLab, Azure DevOps, Linear and Jira, returns results to the thread where work began, and adds webhooks and scheduled automations [Source: raw/docs-warp-dev-platform-software-factory.md]. @piotr_minkowski's Kubernetes factory starts when "a GitHub webhook hits Tekton", which pulls context and starts an agent in a pipeline [Source: raw/piotr_minkowski-2123697657936007565.md], and a CronJob scans requirement issues [Source: raw/piotr_minkowski-2125346335046119426.md]. Lauren Tan describes routines that subscribe to a Slack thread or a Sentry alert and start work [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md]; Linear's CEO routes feedback from inside his own apps into Linear triage, which starts the agent with the app's context [Source: raw/youtube-EbZHAgYglbw.md].

Intake is also a filter. Sentry's Seer scores issues for actionability before investigating, a minimal filter is an `agent-ready` label plus a query, and a dedup gate should treat "no coverage" as unknown, not as clear [Source: raw/firecrawl-dev-blog-ai-software-factory.md]. Production signals close the loop: in Paul Iusztin's eight-stage line, monitoring and incident response feed triage "as fresh input on what to build next" [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md], and Kiro's Monitor and Discover steps put follow-ups on the board next to human-filed items [Source: raw/kiro-dev-blog-software-factory-human-attention.md].

## Coordinator and planner

Nearly every system has one long-lived coordinating role. Warp's foreman sends requests to workers, relays questions and answers, and continues the same worker conversations for follow-ups [Source: raw/docs-warp-dev-platform-software-factory.md]. Grimm, the hedge fund system patio11 describes, takes a "short text message to the manager process" to add a worker [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md]. The 1,070-run Reddit setup used "one coordinating agent session handing work to subagents" [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md]; Tejas's factory had an agent called pm running a Linear board [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md]; Yegge and cos-kit use an agentic chief of staff [Source: raw/youtube-SRhXgeNluIk.md] [Source: raw/elsehow-cos-kit.md]. One HN practitioner describes the orchestrator decomposing batches into a task hierarchy, writing specs and plans, "spinning up lanes", catching worker mistakes and coordinating collisions [Source: raw/news-ycombinator-com-item-50645541.md].

Planning is treated as the highest-leverage stage. Iusztin calls it "the most important stage", run in read-only mode, human-driven, and on the strongest model, because a strong plan "makes cheap executors actually cheap" [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md]. Piotr's planning agent breaks issues down and defines dependencies, and coding agents write implementation plans before coding [Source: raw/piotr_minkowski-2125346335046119426.md]. Plan approval is usually an explicit gate: Warp's plan-review gate waits for an answer [Source: raw/docs-warp-dev-platform-software-factory.md], AgentRail runs a risk-gated plan review for medium and high risk [Source: raw/agentrail-co-software-factory.md], and Mastra separates accepting work, approving the plan and merging the PR into three independent approvals [Source: raw/firecrawl-dev-blog-ai-software-factory.md].

Galfré's small version makes the coordinator's job explicit: "The orchestrator barely writes code. It plans, writes briefs, verifies and merges". Each task starts with the cheapest model and climbs a ladder (worker, senior, principal) only after two failures with the same brief, and the brief is reviewed first "because the problem is almost always there" [Source: raw/galfrevn-com-articles-agent-swarm.md]. Anthropic's guide describes a coordinator that starts one thread per task, with a caveat: threads in its cloud projects do not read the repository's deny rules or hooks [Source: raw/claude-dev-blog-rethinking-claude-code-best-practices.md].

How much should a coordinator decide for itself? Zach Lloyd, CEO of Warp (a vendor), predicts a middle way: "rough guardrails and human-in-the-loop checkpoints, while giving agents as much room as possible". A single orchestrator that improvises invents a new process for every project, which makes results hard to track, and a rigid waterfall gets in the model's way [Source: raw/zachlloydtweets-2134695330205810864.md]. The replies are more specific about where the fixed rules belong [Source: raw/zachlloydtweets-2134695330205810864.md]:

- **At the boundaries, not the stages.** @marrowleaf lets agents plan freely, "but merging, spending and deleting follow boring fixed rules".
- **On the change, not the step.** @Hermessino_AI would pause on migrations, auth or deploy config and let the rest run.
- **In a hook, not a prompt.** @MohakBajaj5: "a prompt can be argued with, a non-zero exit can't".
- **Not in the agent's hands.** @rosemaryajukaL would let the agent rearrange the work but not choose who signs off.

These are opinions from practitioners and vendors, not results.

Another option is to have no coordinator that runs all the time. Jake Ruth, an engineer at PostHog, designed "5 loops that operate in isolation of each other" [Source: raw/JakeMRuth-2137226501023998063.md]: Ruth's own pull requests, reviews for others, new work, release checks and improvement. A tick every minute starts whatever is due [Source: raw/JakeMRuth-2137226501023998063.md; image 2137226501023998063_0.jpg]. It also queues work, for example when ten reviews arrive and there are four machines [Source: raw/JakeMRuth-2137226501023998063.md]. State is plain files that the loops write and one screen draws. Agents may read GitHub at any time, but writes go through "one door" [Source: raw/JakeMRuth-2137226501023998063.md; image 2137226501023998063_0.jpg]. The coordinator is "just an ad-hoc agent" that Ruth starts to ask about status or to change something. In a reply, Ruth says that orchestration agents are hard to keep free of "context rot" over time [Source: raw/JakeMRuth-2137226501023998063.md]. The diagram marks one loop as in real use and one as partly so [Source: raw/JakeMRuth-2137226501023998063.md; image 2137226501023998063_0.jpg].

## Work representation and WIP limits

The factory needs a structure that agents can read and update at agent speed. Options in the sources: a kanban board (Mastra calls its factory "a configurable agentic kanban board that's @-taggable in Slack" [Source: raw/news-ycombinator-com-item-50548660.md]), Yegge's beads, "an agent speed task tracker that turns into a knowledge graph" [Source: raw/youtube-SRhXgeNluIk.md], a task DAG (Canvas keeps "deterministic execution, signed contracts, DAG or WIP=1" as fixed [Source: raw/github-com-svg153-canvas-software-factory-issue-470.md]; lispm uses a lease-backed task DAG [Source: raw/github-com-lispmachinelab-lispm-issue-221.md]), and task inboxes whose claims carry leases and fences so two agents never own one task [Source: raw/github-com-clickhouse-loom-issue-3498.md]. Yegge's warning is that work behaves like a fluid that "gets stalled up in pools", so routing and stall detection matter as much as the board [Source: raw/youtube-SRhXgeNluIk.md].

WIP limits recur among practitioners: piotr runs "Max 3 issues at a time" [Source: raw/piotr_minkowski-2125346335046119426.md], Canvas holds WIP=1 [Source: raw/github-com-svg153-canvas-software-factory-issue-470.md], and Tejas capped WIP at 3 after his uncapped factory reached 70 tickets "In Progress", 65 untouched for 10 days or more [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md]. The 1,070-run author's rule is "Merge first, then start new work" [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md].

> CONTRADICTION: Kiro deliberately favors throughput over latency: "many items moving at once with nobody driving each one is the better trade" [Source: raw/kiro-dev-blog-software-factory-human-attention.md]. Tejas's 70-ticket graveyard and the WIP=1/3 rules of Canvas and piotr argue the opposite for small teams [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md] [Source: raw/github-com-svg153-canvas-software-factory-issue-470.md]. Kiro's Implement step still takes one item each time it is scheduled, which is itself a throttle.

Two more builders put numbers on the cap. Galfré runs up to four slices at a time, each with different files, because past four "verifying and merging becomes the bottleneck" [Source: raw/galfrevn-com-articles-agent-swarm.md]. Anthropic's guide suggests "three at a time at most, and not two that touch the same files", and admits that in a prompt "that limit of three is really just a request" [Source: raw/claude-dev-blog-rethinking-claude-code-best-practices.md]. The "Principles of Loop Engineering" author caps open pull requests per loop, "Stop making PRs when the queue is full", and also pauses a loop when merge conflicts pass a threshold, as a sign that loops are working on the same code [Source: raw/jonathannen-com-principles-of-loop-engineering.md].

## Stage-specialized agents

Factories assign one role per stage, each with defined inputs and outputs. Buetow builds each lifecycle step as "a single agent" with a prompt and declared inputs and outputs, forming an assembly-line graph [Source: raw/youtube-tnokpn0xs8c.md]. Warp's default blueprint covers research, triage, planning, implementation, security checks and review [Source: raw/docs-warp-dev-platform-software-factory.md]; Kiro has Discover, Triage, Design, Implement, Release, Monitor and Learn, each a scheduled worker on a shared host [Source: raw/kiro-dev-blog-software-factory-human-attention.md]. Splitting builder from checker is the most common reason for roles: Iusztin separates a software-engineer agent from a QA agent because agents have "a positive bias towards their own work" [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md]. The 1,070-run setup learned to keep "one prompt per role, kept in files", with safety rules repeated word for word, after briefs drifted between runs [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md].

## Isolation

Firecrawl lays out three rungs: git worktrees (files and branch only, good for 2 to 5 agents), containers (dependencies, network, processes) and cloud sandboxes (full isolation and concurrency), noting that worktrees "start empty" of `.env`, `node_modules` and free ports, which is what breaks "at agent four" [Source: raw/firecrawl-dev-blog-ai-software-factory.md]. Stripe boots pre-warmed devboxes in about 10 seconds [Source: raw/firecrawl-dev-blog-ai-software-factory.md]; Grimm "puts 2-100+ Claudes in a devbox" [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md]; piotr runs every agent in an OpenShell sandbox with declarative policies, one isolated sandbox pod per agent run [Source: raw/piotr_minkowski-2129880619702256030.md]; Kiro runs workers in Lambda MicroVMs [Source: raw/kiro-dev-blog-software-factory-human-attention.md]. The 1,070-run author's fix for shared-state collisions was a separate checkout, run folder and data folder for each agent, a rule that every write or delete uses an absolute path to something that agent made itself, and leftovers as "the coordinator's problem" [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md]. AgentRail's README, in which a pre-1.0 project describes itself, makes detailed claims on credentials: sandboxes hold zero forge tokens or upstream model keys, egress (outgoing network traffic) is deny-by-default, and "no single component handles untrusted input, holds write credentials, and mutates external state". Its red-team tests fake GitHub and the models, and the full loop has not yet been verified with a real GitHub App [Source: raw/agentrail-co-software-factory.md]. Piotr's diagram also claims no GitHub credentials in the agent sandbox and allow-listed egress [Source: raw/piotr_minkowski-2129880619702256030.md; image 2129880619702256030_0.jpg]. The rungs also differ in strength. By a Hacker News thread, an ordinary container shares the host's kernel, while a microVM (a small virtual machine) has its own [Source: raw/news-ycombinator-com-item-51028083.md]. [Factory Security and Governance](factory-security-and-governance.md) compares the options and says when the difference matters.

## Durable state

The recurring principle is a durable append-only log as source of truth, with everything else disposable. Firecrawl relays Anthropic's managed-agents split into a stateless brain, disposable hands (sandboxes) and a session that is "a durable append-only event log", and says the log is "the piece to build first" [Source: raw/firecrawl-dev-blog-ai-software-factory.md]. AgentRail records every transition in an append-only event log so any run can be replayed (`factory replay`) [Source: raw/agentrail-co-software-factory.md]. cos-kit keeps a lossless SQLite event log as source of truth and treats `AGENTS.md`, `goals.md` and project notes as "disposable caches" [Source: raw/elsehow-cos-kit.md]. StrongDM's cxdb stores conversation histories and tool outputs "in an immutable DAG" [Source: raw/simonwillison-net-2026-feb-7-software-factory.md]. Kiro's workers "remember nothing between runs", so everything lives on the board item or PR [Source: raw/kiro-dev-blog-software-factory-human-attention.md]. Yegge supplies the counterweight: agents write every ruling into append-only records nobody cleans, which "becomes a garbage dump" [Source: raw/youtube-SRhXgeNluIk.md]. Run provenance is a related need: 95 HN commenters asked to join runs and decisions to the commits they produced, and Loom now resolves PRs to runs via a `Loom-Run:` trailer [Source: raw/github-com-clickhouse-loom-issue-3498.md].

## Verification, merge queue and retries

Gates run cheapest first. Spotify's nested loops run deterministic verifiers, then an LLM judge that vetoes about 25% of sessions, then CI [Source: raw/firecrawl-dev-blog-ai-software-factory.md]. AgentRail re-checks every proposed commit in a fresh offline (`--network=none`) container before a human approves "the exact plan or commit SHA", and an effector, not the agent, opens and merges the PR [Source: raw/agentrail-co-software-factory.md]. Warp notes that workflow policy "does not grant merge access"; branch protection does [Source: raw/docs-warp-dev-platform-software-factory.md]. lispm adds a "verified workspace merge queue" [Source: raw/github-com-lispmachinelab-lispm-issue-221.md], and Yegge files the merge queue under the "super mechanical" bottom layer [Source: raw/youtube-SRhXgeNluIk.md]. Firecrawl warns that worktrees cannot check out one branch twice and merge queues degrade as agent throughput rises [Source: raw/firecrawl-dev-blog-ai-software-factory.md]. Detail on review layering is in [verification-and-review.md](verification-and-review.md).

Retries are bounded everywhere. Stripe caps agents at two CI runs before handing off to a human [Source: raw/firecrawl-dev-blog-ai-software-factory.md]; the 1,070-run rule is "three failed rounds of the same check means stop and hand it to a human" [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md]; Loom flags a run as stuck when the same check fails a set number of times or it goes idle [Source: raw/github-com-clickhouse-loom-issue-3498.md]; Kiro stops a step that "keeps churning" [Source: raw/kiro-dev-blog-software-factory-human-attention.md]. piotr's factory auto-retries failed runs [Source: raw/piotr_minkowski-2129880619702256030.md].

Anthropic's published pipeline separates three jobs that many factories merge into one [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md]: a review agent finds problems; a rules engine, helped by classifiers, decides who must approve; and PR Steward, which "is designed not to approve or merge anything itself", fixes conflicts and failed tests until the change can land. Teams override the central policy with nested policy files [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md]. Median time waiting for approval fell from 5 hours to 2, and from first push to production from 21 hours to 8, for its web app [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md].

### When CI and source control become the limit

Two Anthropic posts describe what broke as the number of changes grew. Both are the company's own account of an unusually large workload.

- **CI.** Jobs rose 25-fold in six months while the number of tests grew 10-fold. The service that picks which tests to run for each change needed three quick fixes, which lasted 70 days, 29 days and less than a day. The redesign took one engineer three weeks: workers that hold no state, and a journal in an in-memory data store that a small process turns into test history [Source: raw/claude-com-resources-articles-agentic-coding-is-straining-ci-heres-how-.md]. The author's advice is to assume 25 times the load within two quarters and to "Keep state out of the process from the start" [Source: raw/claude-com-resources-articles-agentic-coding-is-straining-ci-heres-how-.md].
- **Source control.** The monorepo went from about 2,500 merged changes a day in May 2026 to more than 30,000 in September. A team of seven replaced git with an in-house system in five months [Source: raw/anthropic-com-research-redesigning-source-control.md]. The authors say it is "by no means a suitable replacement for git for general use" [Source: raw/anthropic-com-research-redesigning-source-control.md].

> CONTRADICTION: The Claude Code team relies on a merge queue that re-runs every check against main with the change applied [Source: raw/claude-dev-blog-solving-code-review-at-anthropic.md]. Anthropic's source control team says "A proper merge queue, for example, doesn't make much sense at agent scale", because hundreds or thousands of changes can merge while tests run. It tests after the merge and before the deploy instead. What it gave up on is the global lock, because the same post still mentions a merge queue of its own [Source: raw/anthropic-com-research-redesigning-source-control.md]. The two posts describe different repositories: as of October, Claude Code lived in its own, separate from the monorepo [Source: raw/claude-dev-blog-solving-code-review-at-anthropic.md].

Lauren Tan's newer project gives a smaller example of a single queue, from outside Anthropic. One queue is the "Sole writer" to main. It takes batches of at most three, and changes to the core go alone [Source: raw/poteto-2137749795133354178.md; image 2137749795133354178_0.jpg]. Each batch is tested at its exact commit on Linux, macOS and Windows, and a failing batch is split until the bad commit is found [Source: raw/poteto-2137749795133354178.md; image 2137749795133354178_4.jpg]. In one week it landed 4,654 commits, with 1,058 on the busiest day and 188 in the busiest hour [Source: raw/poteto-2137749795133354178.md; image 2137749795133354178_1.png]. The figures are Tan's own.

**Compiler analysis.** Most teams are far below both of Anthropic's repositories. An ordinary merge queue is the right default, and no source here says at what rate it stops working. Copying the monorepo's design early would add work without solving a problem you have. One idea does carry over at any size: run only the tests that a change can affect, and keep that choice in code, not in a model.

## Observability

Observability is where homegrown factories hurt most. Yegge: "Observability is always really hard" [Source: raw/youtube-SRhXgeNluIk.md]. Among the needs Loom did not yet cover, the most requested in its read of 139 HN threads was "one view of every active agent" (97 people), with a stuck flag and a waiting-on-a-person state [Source: raw/github-com-clickhouse-loom-issue-3498.md]. Buetow's minimum stack is an OpenTelemetry service, trace logging of all inputs and outputs, a metrics tool, an orchestration layer and one object store reused for agents, skills, policies and traces [Source: raw/youtube-tnokpn0xs8c.md]. Warp tracks spend, efficiency, PR productivity, autonomy and adoption [Source: raw/docs-warp-dev-platform-software-factory.md]. Iusztin's "buy line" is the moment engineers you do not personally supervise run agents, when "observability, tracing, cost tracking" become someone's full-time job [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md]. How this data improves the factory is covered in [outer-loop-improving-the-factory.md](outer-loop-improving-the-factory.md).

Orca shows one answer for a small team: an inbox that collects finished turns, waiting agents and bot items, where an item that still needs an answer cannot be cleared (marked experimental) [Source: raw/orca-dev-docs-activity.md]. A single list does not reduce the load by itself: the CEO's own bot had 134 items waiting during a livestream [Source: raw/youtube-cNn7L4-tmKs.md].

## Local versus remote

> CONTRADICTION: Buetow argues factories belong in the cloud for central control and agents "that can die and get auto respawned" [Source: raw/youtube-tnokpn0xs8c.md]. Iusztin, after his overbuilt first version became undebuggable, runs only local agents in worktrees and has "never felt the need for 24/7 remote agents" [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md]. Most products support both: AgentRail scales from SQLite on a laptop to a Tailscale team to self-hosted Postgres [Source: raw/agentrail-co-software-factory.md], Mastra runs local or platform sandboxes [Source: raw/mastra-ai-template-factory.md], and Warp's Factory MCP lets a local agent send work to a factory, take it over and hand it back [Source: raw/docs-warp-dev-platform-software-factory.md].

Iusztin's design rule cuts across the debate: keep granular commands (plan, implement one task, review one step) and an end-to-end command that chains them, so a person can "step in, halt it, redirect it" [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md].

Boris Cherny, who created Claude Code, moved nearly all work to the cloud about six months ago. The reasons were practical: a laptop that had to stay open, old worktrees to clean up, and crashes from too many type checks at once [Source: raw/bcherny-2135821781680509089.md]. Anthropic sells the cloud service, and Cherny notes that many colleagues still prefer the command line [Source: raw/bcherny-2135821781680509089.md].

Orca offers four choices for where work runs: the desktop, a host over SSH, an always-on server, or a fresh cloud machine per workspace [Source: raw/orca-dev-docs-ways-to-run.md]. Its CEO links several machines and has a bot send work to the least busy one [Source: raw/youtube-cNn7L4-tmKs.md]. The Orca pages held here describe naming a machine or matching one that has the project ready, not placement by free memory. They also warn that without a memory cap "one runaway job can push the whole server into the kernel's out-of-memory killer" [Source: raw/orca-dev-docs-remote-servers.md]. Noah Evans built that kind of placement for four machines of their own. The app checks which one has the repository, the right operating system and free memory, processor time and disk space, and also which account has usage left [Source: raw/noahevans-2135839857742139567.md]. See [Persistent Bot Workspaces: Orca and What to Copy](persistent-bot-workspaces-orca.md).

Whatever starts the work has to stay awake. Ruth's tick runs on a laptop, and the diagram is frank about the result: "Mac asleep or Herdr closed: nothing runs. That cost 21 hours this weekend" [Source: raw/JakeMRuth-2137226501023998063.md; image 2137226501023998063_0.jpg]. Ruth expects to move it to a cloud at some point [Source: raw/JakeMRuth-2137226501023998063.md]. Xudong closed a terminal and lost six background subagents that were running inside it. An agent that runs in a separate server process survives a closed window, but not a reboot [Source: raw/hexudong08-2138545081485590529.md].

## The factory as files

Warp, a vendor, has an open-source format for this, the Open Factory Spec (MIT license). It describes a whole factory in Markdown and YAML files, which Ben Holmes of Warp compares to "Terraform for agents" [Source: raw/BHolmesDev-2138680056377401591.md]. **Compiler analysis.** The list of parts is a useful checklist even without the product:

| File or folder | What it holds |
|---|---|
| `factory.yaml` | Repositories, secrets, tool servers, and links to chat and task boards |
| Blueprint (inside `factory.yaml`) | Stages of work, rules for moving between them, and gates that wait for a person |
| `workers/` | A coordinator (the foreman) and specialists, each with its own sandbox and model |
| `automations/` and `webhooks/` | What starts a run: a GitHub event, a schedule or an outside service |
| `runners/` | Operating system, machine size and image |
| `skills/` | Instructions, for all workers or for one |
| `scorers/` and `benchmarks/` | How finished work is graded, and past tasks to replay when the setup changes |

The moves between stages are "natural-language rules", and agents follow them "using their own judgment" [Source: raw/BHolmesDev-2138680056377401591.md]. In a reply, rae1101x would push back on that, and wants such moves in code that the agent cannot talk its way past [Source: raw/BHolmesDev-2138680056377401591.md]. Gates are different: the format says that work pauses there for a person. **Compiler analysis.** A step that must not be skipped therefore needs a gate, a check in code or a permission.

Replies add three cautions [Source: raw/BHolmesDev-2138680056377401591.md]:

- **Pin what you tested.** imhendrya would run the test suite against the exact commit and model of the factory file, "like a lockfile", because the factory file and its tests drift apart.
- **Watch for widened access.** AlgoAnkit warns that a one-line edit that lets an agent touch more "reads as a config diff in review, not a permissions change, and it ships".
- **Ask whether it repeats.** genoneai says that the format "only pays off if the same file and model version give the same run".

## Components mapped to implementations

| Component | Systems that implement it |
|---|---|
| Triggers and intake | Warp integrations and automations [Source: raw/docs-warp-dev-platform-software-factory.md]; Mastra Work Intake from GitHub, Linear, Jira, Slack [Source: raw/mastra-ai-template-factory.md]; piotr GitHub webhook to Tekton, CronJob scans [Source: raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md]; cos-kit zero-token PR watcher [Source: raw/elsehow-cos-kit.md]; Sentry Seer scoring [Source: raw/firecrawl-dev-blog-ai-software-factory.md] |
| Coordinator | Warp foreman [Source: raw/docs-warp-dev-platform-software-factory.md]; Grimm manager process [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md]; cos-kit chief of staff [Source: raw/elsehow-cos-kit.md]; 1,070-run coordinating session [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md]; Tejas's pm agent [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md] |
| Planner and plan gate | piotr planning agent [Source: raw/piotr_minkowski-2125346335046119426.md]; Warp plan-review gate [Source: raw/docs-warp-dev-platform-software-factory.md]; AgentRail risk-gated plan review [Source: raw/agentrail-co-software-factory.md]; Iusztin's human-driven planning stage [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md] |
| Work representation | Mastra kanban [Source: raw/news-ycombinator-com-item-50548660.md]; beads [Source: raw/youtube-SRhXgeNluIk.md]; Loom leased task inboxes [Source: raw/github-com-clickhouse-loom-issue-3498.md]; lispm lease-backed task DAG [Source: raw/github-com-lispmachinelab-lispm-issue-221.md]; Kiro task board [Source: raw/kiro-dev-blog-software-factory-human-attention.md] |
| WIP limit | Canvas WIP=1 [Source: raw/github-com-svg153-canvas-software-factory-issue-470.md]; piotr max 3 [Source: raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md]; Tejas limit 3 [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md] |
| Isolation | Worktrees, containers, cloud sandboxes; Stripe devboxes [Source: raw/firecrawl-dev-blog-ai-software-factory.md]; Grimm devbox [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md]; OpenShell sandboxes [Source: raw/piotr_minkowski-2129880619702256030.md]; AgentRail credential-free sandboxes [Source: raw/agentrail-co-software-factory.md]; Kiro Lambda MicroVMs [Source: raw/kiro-dev-blog-software-factory-human-attention.md] |
| Durable state | AgentRail event log and replay [Source: raw/agentrail-co-software-factory.md]; cos-kit SQLite L2 log [Source: raw/elsehow-cos-kit.md]; StrongDM cxdb [Source: raw/simonwillison-net-2026-feb-7-software-factory.md]; Anthropic session log via Firecrawl [Source: raw/firecrawl-dev-blog-ai-software-factory.md]; Mastra Postgres with pgvector [Source: raw/mastra-ai-template-factory.md] |
| Stage workers | Warp workers and blueprints [Source: raw/docs-warp-dev-platform-software-factory.md]; Kiro seven steps [Source: raw/kiro-dev-blog-software-factory-human-attention.md]; 24 role prompts [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md]; Buetow single-agent stages [Source: raw/youtube-tnokpn0xs8c.md] |
| Verification and merge | Spotify judge, Stripe CI cap [Source: raw/firecrawl-dev-blog-ai-software-factory.md]; AgentRail offline verifier and exact-SHA approval [Source: raw/agentrail-co-software-factory.md]; lispm verified merge queue [Source: raw/github-com-lispmachinelab-lispm-issue-221.md] |
| Retries and escalation | 3 failures then human [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md]; Loom stuck flag and questions [Source: raw/github-com-clickhouse-loom-issue-3498.md]; piotr auto-retry [Source: raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md] |
| Context layer | LLM wiki, ADR log, glossary [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md]; Mastra markdown wiki with citations [Source: raw/news-ycombinator-com-item-50548660.md]; AgentRail team context records [Source: raw/agentrail-co-software-factory.md] |
| Observability | Warp Metrics, Scorers, Benchmarks [Source: raw/docs-warp-dev-platform-software-factory.md]; Loom active-runs board [Source: raw/github-com-clickhouse-loom-issue-3498.md]; Buetow OpenTelemetry and traces [Source: raw/youtube-tnokpn0xs8c.md] |

Paul Dix's list is a useful completeness check, because it starts from building blocks instead of workflow. Agents, harnesses and workflows "are only the tip of the iceberg. At the foundation you need the ability to track, validate and verify the work" [Source: raw/pauldix-com-elements-of-a-software-factory.md]. The twelve blocks are models, an agent harness, databases for factory data, code hosting, sandboxes, validation and verification tools, observability with hooks into production, a scheduler and work queue, integrations, auditing and security controls, machine interfaces (MCP, API, CLI) and user interfaces [Source: raw/pauldix-com-elements-of-a-software-factory.md]. Dix founded a database company, so the weight on factory databases comes with an interest [Source: raw/pauldix-com-elements-of-a-software-factory.md]. The table above has no row for code hosting or for user interfaces.

Long Lake's Nexus shows another packaging choice: an agent is "a short, immutable, versioned YAML file" with no business logic in it, and the model, harness and sandbox behind it can be swapped by configuration. Work passes through a durable queue, credentials sit in scoped vaults, and every run is traced [Source: raw/varunshenoy_-2133673232460845221.md]. The post is also a recruiting pitch and gives no results.

## Build order

Sources that report outcomes agree on sequencing: build gates before the fleet. Firecrawl notes Spotify's Fleetshift shipped two years before it had an agent to put in it, and advises starting with "one gate" [Source: raw/firecrawl-dev-blog-ai-software-factory.md]. Yegge thinks the mechanical layer (merge queue, CI/CD, reviews, loops) is something "Claude can build for you in an afternoon" and should not be bought [Source: raw/youtube-SRhXgeNluIk.md]; Buetow says the basics take a weekend but integration takes longer [Source: raw/youtube-tnokpn0xs8c.md]. In the redreamality summary of Lauren Tan's talk, automation on a repository that has not been locked down "amplifies garbage PRs" [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md]. Status caveat: AgentRail is pre-1.0 and its full issue-to-merged-PR loop "has not yet been verified end-to-end with a real GitHub App" [Source: raw/agentrail-co-software-factory.md].

## Sources

- [raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md](../raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md) — eight stages over a shared context layer, planning as the key stage, local worktrees, build/buy line
- [raw/docs-warp-dev-platform-software-factory.md](../raw/docs-warp-dev-platform-software-factory.md) — foreman, workers, blueprints, plan gate, definition as code, metrics (vendor docs)
- [raw/firecrawl-dev-blog-ai-software-factory.md](../raw/firecrawl-dev-blog-ai-software-factory.md) — five gated stages, isolation ladder, Stripe/Spotify/Shopify/Ramp mechanisms, session log (vendor blog)
- [raw/agentrail-co-software-factory.md](../raw/agentrail-co-software-factory.md) — Rule of Two, offline verifier, exact-SHA approval, event log replay (pre-1.0 project README)
- [raw/mastra-ai-template-factory.md](../raw/mastra-ai-template-factory.md) — intake, sandboxes, Postgres storage configuration
- [raw/news-ycombinator-com-item-50548660.md](../raw/news-ycombinator-com-item-50548660.md) — Mastra Factory as agentic kanban, durable agents, risk-based supervision
- [raw/github-com-clickhouse-loom-issue-3498.md](../raw/github-com-clickhouse-loom-issue-3498.md) — needs distilled from 139 HN threads; leases, stuck runs, provenance
- [raw/github-com-svg153-canvas-software-factory-issue-470.md](../raw/github-com-svg153-canvas-software-factory-issue-470.md) — deterministic execution, signed contracts, DAG, WIP=1
- [raw/youtube-SRhXgeNluIk.md](../raw/youtube-SRhXgeNluIk.md) — Yegge: work as fluid, beads, observability, two-layer factory (transcript)
- [raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md](../raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md) — per-agent checkouts, role prompts in files, retry cap (forum anecdote)
- [raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md](../raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md) — Grimm devbox and manager process
- [raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md](../raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md) — @piotr_minkowski's X posts (Kubernetes, Tekton, vLLM, planner, max 3, OpenShell, auto-retry)
- [raw/youtube-tnokpn0xs8c.md](../raw/youtube-tnokpn0xs8c.md) — Buetow: stage agents, infrastructure components, cloud argument (transcript)
- [raw/kiro-dev-blog-software-factory-human-attention.md](../raw/kiro-dev-blog-software-factory-human-attention.md) — stateless scheduled workers, seven steps, throughput over latency
- [raw/tej-as-blog-ai-software-factories-were-a-mistake.md](../raw/tej-as-blog-ai-software-factories-were-a-mistake.md) — uncapped WIP failure, pm agent
- [raw/addyosmani-com-blog-software-factories.md](../raw/addyosmani-com-blog-software-factories.md) — loop, harness, factory definition
- [raw/elsehow-cos-kit.md](../raw/elsehow-cos-kit.md) — event log as source of truth, disposable caches
- [raw/simonwillison-net-2026-feb-7-software-factory.md](../raw/simonwillison-net-2026-feb-7-software-factory.md) — StrongDM cxdb immutable context DAG
- [raw/youtube-EbZHAgYglbw.md](../raw/youtube-EbZHAgYglbw.md) — Linear triage as factory trigger (transcript)
- [raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md](../raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md) — routines as triggers, trust before parallelism
- [raw/news-ycombinator-com-item-50645541.md](../raw/news-ycombinator-com-item-50645541.md) — orchestrator duties described by a practitioner
- [raw/github-com-lispmachinelab-lispm-issue-221.md](../raw/github-com-lispmachinelab-lispm-issue-221.md) — lease-backed task DAG, verified merge queue
- [raw/piotr_minkowski-2123697657936007565.md](../raw/piotr_minkowski-2123697657936007565.md) — webhook to Tekton to agent pipeline, vLLM in cluster (X post)
- [raw/piotr_minkowski-2125346335046119426.md](../raw/piotr_minkowski-2125346335046119426.md) — CronJob intake, planning agent, max 3 issues (X post)
- [raw/piotr_minkowski-2129880619702256030.md](../raw/piotr_minkowski-2129880619702256030.md) — OpenShell sandbox pod per run, auto-retry (X post)
- [raw/galfrevn-com-articles-agent-swarm.md](../raw/galfrevn-com-articles-agent-swarm.md) — model ladder, cross-provider review, spending cap and report format (builder's article)
- [raw/claude-dev-blog-rethinking-claude-code-best-practices.md](../raw/claude-dev-blog-rethinking-claude-code-best-practices.md) — Claude Code team's December 2026 best-practices guide (vendor)
- [raw/jonathannen-com-principles-of-loop-engineering.md](../raw/jonathannen-com-principles-of-loop-engineering.md) — nine principles for running loops, with automerge arithmetic and cold reads (builder's article)
- [raw/claude-dev-blog-our-prs-doubled-every-45-days.md](../raw/claude-dev-blog-our-prs-doubled-every-45-days.md) — how Anthropic decides which PRs skip human review, with revert rates (vendor)
- [raw/pauldix-com-elements-of-a-software-factory.md](../raw/pauldix-com-elements-of-a-software-factory.md) — twelve building blocks of a factory (essay by a database founder)
- [raw/varunshenoy_-2133673232460845221.md](../raw/varunshenoy_-2133673232460845221.md) — Long Lake's Nexus platform for producing agents (company post)
- [raw/zachlloydtweets-2134695330205810864.md](../raw/zachlloydtweets-2134695330205810864.md) — Warp's CEO on guardrails versus agent judgment, with replies (vendor)
- [raw/orca-dev-docs-activity.md](../raw/orca-dev-docs-activity.md) — the activity inbox (vendor docs)
- [raw/youtube-cNn7L4-tmKs.md](../raw/youtube-cNn7L4-tmKs.md) — notes on the Orca CEO's livestream, from a written recap (vendor)
- [raw/orca-dev-docs-ways-to-run.md](../raw/orca-dev-docs-ways-to-run.md) — the four run modes (vendor docs)
- [raw/orca-dev-docs-remote-servers.md](../raw/orca-dev-docs-remote-servers.md) — servers and memory caps (vendor docs)
- [raw/claude-com-resources-articles-agentic-coding-is-straining-ci-heres-how-.md](../raw/claude-com-resources-articles-agentic-coding-is-straining-ci-heres-how-.md) — test selection under a 25-fold rise in CI jobs (vendor)
- [raw/anthropic-com-research-redesigning-source-control.md](../raw/anthropic-com-research-redesigning-source-control.md) — Anthropic's in-house source control and its view of merge queues (vendor)
- [raw/claude-dev-blog-solving-code-review-at-anthropic.md](../raw/claude-dev-blog-solving-code-review-at-anthropic.md) — the Claude Code team's merge queue and staged release (vendor)
- [raw/bcherny-2135821781680509089.md](../raw/bcherny-2135821781680509089.md) — Boris Cherny's reasons for working in the cloud (vendor employee)
- [raw/news-ycombinator-com-item-51028083.md](../raw/news-ycombinator-com-item-51028083.md) — how containers and microVMs differ; several commenters promote their own sandbox tools (HN thread)
- [raw/noahevans-2135839857742139567.md](../raw/noahevans-2135839857742139567.md) — placing agent jobs by free resources and account limits (X post)
- [raw/JakeMRuth-2137226501023998063.md](../raw/JakeMRuth-2137226501023998063.md) — five independent loops started by a clock, with state in plain files (X post with a diagram)
- [raw/poteto-2137749795133354178.md](../raw/poteto-2137749795133354178.md) — slides on one merge queue for a week of 4,654 commits (X post with images)
- [raw/hexudong08-2138545081485590529.md](../raw/hexudong08-2138545081485590529.md) — six subagents lost with a closed terminal (X article)
- [raw/BHolmesDev-2138680056377401591.md](../raw/BHolmesDev-2138680056377401591.md) — the Open Factory Spec, a file format for a whole factory, with objections in replies (X article by a vendor employee)

## Related

- [Getting Started Playbook: Building Your First Software Factory](getting-started-playbook.md) — the order in which to build these components
- [The Outer Loop: Improving the Factory](outer-loop-improving-the-factory.md) — what the observability layer feeds
- [HPMA Runtime Design](hpma-runtime-design.md) — the same components when agents persist for days and coordinate as swarms
- [Verification and Review](verification-and-review.md) — detail on the gate stack
- [Factory Security and Governance](factory-security-and-governance.md) — sandbox, credential and policy boundaries
- [Multi-Agent Coordination Failure Modes](multi-agent-coordination-failure-modes.md) — what breaks when isolation or handoffs are weak
- [Case Studies and Implementations](case-studies-and-implementations.md) — the systems in the table, one by one
- [What Is a Software Factory?](what-is-a-software-factory.md) — the definitions and maturity levels this architecture implements
- [Entropy, Model Churn and the Bitter Lesson](entropy-model-churn-and-the-bitter-lesson.md) — how factories rot and why scaffolding should stay disposable
- [Agent Readiness: Preparing the Codebase](agent-readiness-preparing-the-codebase.md) — how to prepare the codebase, tests and preview environments the line depends on
- [Building an AI Code Review Bot and Reducing AI Slop](ai-code-review-bot-and-slop.md) — the review stage in detail
- [Persistent Bot Workspaces: Orca and What to Copy](persistent-bot-workspaces-orca.md) — the same components in one shipping product
- [Human Attention and Approval Gates](human-attention-and-approval-gates.md) — what should reach the approval inbox, and how to keep each decision cheap

## Open Questions

- No source gives a measured comparison of WIP limits (1, 3, 4, unlimited) on throughput or rework; the evidence is anecdote and vendor practice.
- Is the coordinator best as an agent (Warp foreman, chief of staff) or as deterministic code (a DAG executor like Canvas, a Python orchestrator)? Sources do both and none compares them.
- How should the append-only log be pruned or summarized so it does not become Yegge's "garbage dump" while still allowing replay?
- At what merge rate does a merge queue stop working? Anthropic's source control team could not reproduce a queue with a global lock at its volume, more than 30,000 merges a day [Source: raw/anthropic-com-research-redesigning-source-control.md]. It gives no threshold, and Firecrawl's warning has no numbers. **Compiler analysis.** Tan reports one queue that landed 1,058 commits in a day, in batches [Source: raw/poteto-2137749795133354178.md; image 2137749795133354178_1.png], so that design still worked at that rate.
