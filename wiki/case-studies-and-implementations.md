---
title: "Case Studies and Implementations"
type: wiki
tags: [software-factory, hpma, case-studies, implementations, grimm, gas-town, strongdm]
sources:
  - raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md
  - raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md
  - raw/youtube-SRhXgeNluIk.md
  - raw/tej-as-blog-ai-software-factories-were-a-mistake.md
  - raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md
  - raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md
  - raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md
  - raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md
  - raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md
  - raw/simonwillison-net-2026-feb-7-software-factory.md
  - raw/youtube-dx9WXeDSg7I.md
  - raw/mastra-ai-template-factory.md
  - raw/news-ycombinator-com-item-50548660.md
  - raw/youtube-EbZHAgYglbw.md
  - raw/kiro-dev-blog-software-factory-human-attention.md
  - raw/docs-warp-dev-platform-software-factory.md
  - raw/agentrail-co-software-factory.md
  - raw/elsehow-cos-kit.md
  - raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md
  - raw/github-com-lispmachinelab-lispm-issue-221.md
  - raw/github-com-svg153-canvas-software-factory-issue-470.md
  - raw/github-com-clickhouse-loom-issue-3498.md
  - raw/news-ycombinator-com-item-50645541.md
  - raw/firecrawl-dev-blog-ai-software-factory.md
  - raw/piotr_minkowski-2123697657936007565.md
  - raw/piotr_minkowski-2125346335046119426.md
  - raw/piotr_minkowski-2129880619702256030.md
  - raw/TheCoderBtw-2125272904233525667.md
  - raw/jonathannen-com-principles-of-loop-engineering.md
  - raw/news-ycombinator-com-item-50903585.md
  - raw/galfrevn-com-articles-agent-swarm.md
  - raw/hkarthik-2133617899084685604.md
  - raw/claude-dev-blog-our-prs-doubled-every-45-days.md
  - raw/anthropic-com-institute-scaling-agents.md
  - raw/claude-dev-blog-rethinking-claude-code-best-practices.md
  - raw/UberEng-2133247173173408237.md
  - raw/jmwind-2133007274528379291.md
  - raw/varunshenoy_-2133673232460845221.md
  - raw/antigravity-2133353958206845109.md
  - raw/youtube-cNn7L4-tmKs.md
  - raw/sunyuzheng-2134418570889351257.md
  - raw/DunNewtonLiu-2123662682910015582.md
  - raw/claude-dev-blog-solving-code-review-at-anthropic.md
  - raw/claude-dev-blog-how-the-claude-code-team-thinks-about-verification.md
  - raw/anthropic-com-research-redesigning-source-control.md
  - raw/claude-com-resources-articles-agentic-coding-is-straining-ci-heres-how-.md
  - raw/warpdotdev-2135441975000314037.md
  - raw/noahevans-2135839857742139567.md
  - raw/JakeMRuth-2137226501023998063.md
  - raw/JakeMRuth-2138697964323319870.md
  - raw/kuanyu-2137904469585400292.md
  - raw/poteto-2137749795133354178.md
  - raw/andyasprou-2137651080490029127.md
  - raw/BHolmesDev-2138680056377401591.md
  - raw/news-ycombinator-com-item-51080911.md
source_count: 55
status: draft
last_compiled: 2027-01-01
---

# Case Studies and Implementations

**Compiler analysis.** This catalog covers many, but not all, of the software factories and HPMA (highly persistent multi-agent) systems named in the raw sources: what each is, how it works, what numbers it reports, and what it teaches. Almost all evidence is self-reported by builders or vendors; none is independently audited. Across very different setups the same lessons recur:

- Human attention and review become the bottleneck [Source: raw/youtube-SRhXgeNluIk.md] [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md].
- Verification has to be independent of the agent that did the work [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md] [Source: raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md].
- Work in progress needs a cap [Source: raw/piotr_minkowski-2125346335046119426.md] [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md].
- Durable state belongs in files, logs or a task board rather than in agent context [Source: raw/elsehow-cos-kit.md] [Source: raw/kiro-dev-blog-software-factory-human-attention.md].
- An agent's "done" is a claim to be checked [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md] [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md].

## At a glance

| Case | Kind | Headline number (self-reported) | Evidence type |
|---|---|---|---|
| GRIMM | Fund's internal HPMA system | 42 PRs for $823 in a day | Essay by user; investor letter |
| Gas Town / Wheelhouse | Personal factory | 50 to 100 features a day | Conference talk transcript |
| Daiku factory | Solo startup factory | 70 tickets "In Progress", 65 of them untouched for 10 or more days | Builder's postmortem |
| Squid | Solo factory | First version abandoned | Builder's article |
| Kubernetes factory | Personal factory | At most 3 task issues created by its scheduled requirements agent open at a time [Source: raw/piotr_minkowski-2125346335046119426.md; image 2125346335046119426_0.jpg] | X posts |
| Pyn (Principles of Loop Engineering) | Company running a product through loops | 100 changes merged in a day, 23 by automerge | Builder's article |
| Integrations factory (ttul) | Company-internal factory | Over $100,000 a month at API prices | HN comments |
| Model ladder swarm (Valentin Galfré) | One orchestrator session | Over 200 PRs merged in a day | Builder's article |
| Issue triage app (Noah Evans) | Personal factory | 191 jobs done and 37 PRs merged in 20 hours | X post and screenshot |
| Engineering cockpit (Jake Ruth) | Personal factory | One of five loops in full use | X post and diagram |
| Invoice matching (Kuan Yu) | Client project, failed and rebuilt | 15 of 30 hard sets cleared with no false match; a vision agent cleared 6 | Builder's article |
| 1,070-run coordinator | One orchestrator session | About 1,070 runs in six weeks | Reddit post |
| Chief of Staff approver | Agent org chart | Bug to production in about two hours | Reddit post |
| Orbi | Open-source engine | Audit flagged about 34% of 5,087 hosted-product tests for testing internals, 29% without one benign pattern (a rough size) | Reddit post |
| StrongDM | Dark factory | $1,000 tokens/day per engineer target | Company rules via Simon Willison |
| Snowflake | Enterprise rollout | Code up 100% or more | Podcast transcript |
| Mastra Factory | Open-source product | 238 agent PRs merged in a week | Show HN launch |
| Linear | Triggered automations | None given | Podcast transcript |
| Factory (Matan Grinberg) | Vendor | 70% AI-written in parts (chapter title) | Podcast excerpt |
| Kiro | Team factory | About 85% of open board items already have a pull request | Vendor engineering blog |
| Anthropic | Internal line for the Claude Code CLI and the Claude apps | 38,876 changes merged in a week; about a third with no human review, where policy allows | Vendor write-ups about itself |
| Uber | Enterprise rollout and model benchmark | Over 70% of PRs attributed to agents | Company engineering post |
| Shopify | Enterprise rollout | Bad and worst incidents per 10,000 PRs falling as PRs rise | Chart in an X post |
| Long Lake Nexus | Platform that produces agents | Draft quotes in minutes instead of hours (company claim, no measurements) | Company post |
| Orca (Stably AI) | Five-person product team with shared bots | About 100 agents, down from about 400 in September | CEO's livestream (notes); vendor docs |
| Grok Bot team (Lauren Tan) | Product team with a locked-down codebase | About 11,000 PRs in a month, about 0.5% reverted | Third-party recap of a talk |
| Unreleased project (Lauren Tan) | One person, four others and cloud agents | 4,654 commits in a week, one reverted | Slides in an X post |
| Polaris | Vendor that runs on its own product | Over 4,000 PRs a month; 22 drafted checks cut to 8 after a replay | Vendor X post |
| Google Antigravity | Agent swarms for science | 63 merged PRs across 9 simulation engines | Vendor X post |
| Warp Factories | Commercial platform | None given | Product docs |
| agentrail Software Factory | Open-source control plane | Not yet verified end to end | README |
| cos-kit, lispm | HPMA toolkits | About a week of use (cos-kit); roadmap merged, by the author's own statement (lispm) | Show HN post; GitHub issue |
| canvas-software-factory, ClickHouse Loom | Research artifacts | None given (canvas, a research plan); 139 HN threads, 18,598 comments (Loom) | GitHub issues |

## Personal and small-team factories

### GRIMM (Situational Awareness LP, via Patrick McKenzie)

**Setup.** McKenzie, who consults for the fund, describes Grimm as its internal orchestrator: "2-100+ Claudes in a devbox" that talk to each other and to the user through a web UI over tmux. **Mechanism.** You add a worker by texting the manager process; standing instructions are plain-text documents the agents can write themselves (for example, batch small fixes every few hours), and the tool assumes nothing about CI/CD or review norms [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md]. The fund's letter adds a Claude-built Asana-style task board, manager Claudes and a "coach" Claude [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md]. **Numbers.** McKenzie shipped 42 PRs in about a day on an unfamiliar system (8,600 lines, 161 files, $823 of inference) and cut deploy latency by 80%. Grimm's lead engineer spent $1.7M on inference in October. **Lessons.** He chose from a ranked menu of agent analyses rather than writing code, doubts Grimm is the design that wins, and argues trust needs finance-style controls [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md]. Hacker News readers corrected his Stripe figure and questioned his tie to the fund [Source: raw/news-ycombinator-com-item-50645541.md]. See [HPMA](hpma-highly-persistent-multi-agent-models.md).

### Gas Town and Wheelhouse (Steve Yegge)

**Setup.** Yegge launched Gas Town on 1 January as an orchestrator to have "Claude to run Claude"; earlier orchestrators that tried to make models smarter failed ("I was fighting the bitter lesson"), but produced beads, an agent-speed task tracker that becomes a knowledge graph. In June he built Wheelhouse to develop Wyvern, a game he has run since 2001. **Mechanism.** About 20 named agents (Aesop's fable animals) with roles, including an agentic chief of staff, a community lead who talks to players on Discord, and an agent that hunts for stalled work. **Numbers (auto-captions, may be wrong).** 50 to 100 features a day, "60 years" of a 100-year backlog in four months, 22 Claude Max accounts, about $5,000 a month on inference plus $5,000 on cloud. **Lessons.** Each model generation builds something slightly too big for itself, so he rewrites the factory about every two months; append-only agent notes become a "garbage dump"; scolded agents "over-fence" until no work is allowed; players asked him to slow down. The mechanical layer is easy; leading the agent "entourage" is hard. "The more agents I deploy, the more humans I need" [Source: raw/youtube-SRhXgeNluIk.md].

### Daiku factory (Tejas Kumar)

**Setup.** From 13 October a "pm" agent ran Daiku's Linear board and handed tickets to as many coding agents as his token quota allowed. **Numbers.** The board reached 1,149 tickets in eight weeks; on 4 December, 70 tickets were "In Progress" and 65 had not been touched in 10 or more days. An "Owner decision" label (options plus a recommendation) got 19 of 21 decisions made, most within a few days, but no ticket used it after 14 October, while the board grew by more than 700 tickets. **Lessons.** The factory fails "at the point where the agents need a person": context-free questions, unclear status, reversible decisions escalated as if irreversible, and no felt progress. Kumar calls the factory a mistake, has stopped running it and is back to using an agent as a tool. The new rules: build one thing at a time and test it before the next one starts, keep a work-in-progress (WIP) limit of 3, let agents decide two-way doors (choices that can be undone), make every question carry options and blockers, and remember that "A ticket an agent closed is a claim" [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md].

### Squid (Paul Iusztin)

His first version chased full autonomy (remote workflows, parallel agents, one grand pipeline) and was "so overbuilt I stopped using it" because he could not debug, halt or redirect it mid-run. The rebuild offers granular commands (grill the plan, implement one task, review one step) plus an optional end-to-end chain, runs local agents in git worktrees, and keeps planning human-driven: "The bottleneck is me, and that's by design" [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md].

### Kubernetes factory (@piotr_minkowski)

Piotr Mińkowski describes the factory in three X posts and publishes the code (`piomin/ai-software-factory`, plus a showcase repo). Opening an issue or reviewing a PR fires a GitHub webhook at Tekton, which "pulls the context and starts an agent in a pipeline"; the agent talks to a vLLM model "in the same cluster" [Source: raw/piotr_minkowski-2123697657936007565.md]. Four days later he added intake and pacing: a CronJob scans requirements issues, a planning agent "breaks them down and defines deps", the limit is "Max 3 issues at a time", and coding agents write implementation plans before coding [Source: raw/piotr_minkowski-2125346335046119426.md]. The diagram puts that limit on the task issues that the scheduled requirements agent creates. GitHub issues, comments and PR reviews can also start work directly [Source: raw/piotr_minkowski-2125346335046119426.md; image 2125346335046119426_0.jpg]. In a reply Mińkowski called three a starting value that should be increased after first tests [Source: raw/piotr_minkowski-2125346335046119426.md]. By December every agent ran "in an OpenShell sandbox with declarative policies", one isolated sandbox pod per agent run (OpenShell plus the Kubernetes Agent Sandbox), and failed runs auto-retry [Source: raw/piotr_minkowski-2129880619702256030.md]. In the replies, one reader said a model in the cluster with "nothing going out except calls to GitHub" suits shops that won't send their code to a model API [Source: raw/piotr_minkowski-2123697657936007565.md], and another asked how conflicts are resolved when two of the three parallel tasks touch overlapping files. Mińkowski answered that for now they resolve such conflicts themselves or instruct the agent during PR review [Source: raw/piotr_minkowski-2125346335046119426.md]. The posts show the design, not results: they give no throughput, merge or failure figures.

### Factory-floor UI (@TheCoderBtw)

A solo builder took up @poteto's line that "agent UIs of the future will look like Factorio" and built World Canvas v1 for a hackathon project: a design for a live map across several repos instead of chat tabs, with each part of a repo drawn as a flat machine that stays "gray at rest so color only appears for active agents, waits, and clashes", joined by belts [Source: raw/TheCoderBtw-2125272904233525667.md]. In the screenshots the machines have names such as Price Engine and Payout Router, and agent work shows up as colored zones, lines and tags laid over them [Source: raw/TheCoderBtw-2125272904233525667.md; image 2125272904233525667_1.jpg]. The version shown is "just an mjs UI render", not yet wired up; the layout was tried with up to 34 machines in one repo. The builder first went 3D, "the worst decision I made", until an engineer from Factory (the company) pulled them back to 2D, and says poteto's /reframe skill finally got agents to understand the look they wanted [Source: raw/TheCoderBtw-2125272904233525667.md]. It is a first version of an interface, with no usage data.

### The 1,070-run coordinator (Reddit)

For six weeks one coordinating session handed work to subagents (builders, bug fixers, reviewers, VM testers, screenshot takers) on an open-source app. What broke, in order: shared state (a shared temp file swapped two PR descriptions; one agent's cleanup deleted another's live folder), drifting briefs, agents claiming "Verified" for tests that never ran, throughput mistaken for progress, near-duplicate sibling outputs, and retries hiding real bugs. Fixes: a checkout and folders per agent, one prompt file per role with safety rules repeated verbatim, every report treated as a claim, "Merge first, then start new work," and three failed rounds escalate to a human. Commenters questioned the claimed 22k-star project [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md].

### Chief of Staff approver (Reddit)

The builder gave the "Approve" button to an agent: a Chief of Staff approves and unblocks, a COO agent per product hands out work, a "Production VP" that did not write the code can block it, and one-job workers disappear afterward, all Claude Code sessions keeping notes in plain text so they can be wiped and resumed. A fix for a bug reported at 7:13 was rejected at least three times (once despite 227 of 227 tests passing) and shipped at 9:00 with 946 of 946 green. Legal, money and irreversible decisions still go to the human. Three days later the same setup falsely reported a fix as live: "Believe it when the person who reported it says so" [Source: raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md].

### Orbi

One agent turns a GitHub issue into code and tests, a second reviews, and the change merges when review and CI pass; by git blame, the coding agent last touched about 87% of the hosted product's `it(...)` lines, the lines that declare a test. Three read-only Codex sessions audited the tests against a six-category rubric and a script did the counting: 34% of 5,087 test cases (29% after excluding one benign pattern) assert implementation details. The author calls this a rough size: a person checked only five flagged tests and no unflagged ones. A separate agent also classified 60 random tests without seeing the audit's answers. It was unsure about 3 and agreed with the audit on 46 of the other 57. In 10 of the 11 disagreements it saw an implementation check where the audit had not, so the author thinks the figure is probably low, but notes that agreement between two models does not prove either right. The causes looked like the team's own setup more than the model: tickets worded as implementation criteria, a vague AGENTS.md, and one-off refactor checks kept as permanent tests [Source: raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md]. See [Verification and Review](verification-and-review.md). In a December reply that promotes the project, its builder says that work starts when an issue gets the label `ai-ready`, that the rules live in the repository and are reviewed like any other change, and that Orbi delivers its own repository: "1,088 merged PRs, all public" [Source: raw/warpdotdev-2135441975000314037.md]. That counts output, not quality.

### Pyn (Principles of Loop Engineering)

The author of "Principles of Loop Engineering" works on the product at Pyn and distills nine rules for running it through loops, among them: stop making pull requests when the queue is full, give each output one owner, give each loop one measurable purpose, and make sure some loop can delete code [Source: raw/jonathannen-com-principles-of-loop-engineering.md]. On one day 100 changes merged, 23 by automerge and 77 by hand. Support documentation, patching and customer-reported bugs run without the author, who spends "half of every day" on the harness [Source: raw/jonathannen-com-principles-of-loop-engineering.md]. The Hacker News thread (583 points) was split: one commenter called the article "recycled ideas bolted together", while others found the checklist useful [Source: raw/news-ycombinator-com-item-50903585.md].

### Integrations factory (ttul, Hacker News)

ttul has been building a factory since early October at a mature infrastructure SaaS company, to deliver more than 100 external integrations from tickets to pull requests. The account is unusually frank: "I spend most of my time battling a billion edge cases that kept stopping production along the way" [Source: raw/news-ycombinator-com-item-50903585.md]. It adds: "I suspect that it is currently slower to use my system to create PRs than it is to just use Claude Code on your desktop and manually shepherd the work along". The part that works is self-repair from metrics, logs and Slack. Model providers objected to a factory running on subsidized developer plans; API prices would exceed $100,000 a month [Source: raw/news-ycombinator-com-item-50903585.md].

### Model ladder swarm (Valentin Galfré)

One orchestrator session plans, writes briefs, verifies and merges. Workers on cheap models write code in separate worktrees, up to four slices at a time, and a task climbs to a stronger model only after repeated failure. The reviewer is always from another provider and can only read. A ledger stops new runs at 25 dollars per repository [Source: raw/galfrevn-com-articles-agent-swarm.md]. The code is public (flint, MIT). The headline of over 200 pull requests in a day comes with no defect or rework figures.

### A factory on autopilot (Karthik Hariharan)

Hariharan gave each agent its own email, Linear and GitHub accounts and kept a manual approval step for production. Six months on: "The existence of the tickets and PRs feels vestigial", and approvals happen without reading the code [Source: raw/hkarthik-2133617899084685604.md]. Hariharan may remove some of those steps. In a reply they say a main agent checks the changes and sends screenshots when something looks off [Source: raw/hkarthik-2133617899084685604.md]. It is a closed-beta side project with no incident data.

### Issue triage app (Noah Evans)

Evans works on more than ten projects and let coding agents file issues as they learned each codebase. With 492 open, Evans had Opus 5.6 build a web app to sort and run them [Source: raw/noahevans-2135839857742139567.md]. It works in four steps [Source: raw/noahevans-2135839857742139567.md]:

1. **Sort.** Every 10 minutes the app collects new issues from the projects in T3 Code, the tool that runs the agents. Sonnet 5.6 classifies each one, recommends whether to do it and scores its difficulty from 1 to 10.
2. **Approve.** Evans approves issues in batches. Nothing starts before that.
3. **Place.** The app picks one of four machines by whether it has the repository, the right operating system and free memory, processor time and disk space. It matches the model to the difficulty, and prefers accounts whose usage limits reset soon.
4. **Run.** An orchestrator on Gemini Neon groups related issues, starts a thread for each in its own worktree and watches them. It helps a stuck thread or hands it to a stronger model. It sends a message when the work is done or needs an answer.

After 20 hours Evans reports "191 jobs done, up to 30 agents running at once, and 37 PRs merged across 10 repos" [Source: raw/noahevans-2135839857742139567.md]. These are self-reported figures from less than a day, with no defect or cost data. Evans may publish the code.

**Compiler analysis.** 37 of 191 is about 19%. A reply calls this the merge rate and asks why the rest were rejected [Source: raw/noahevans-2135839857742139567.md]. The post does not say that they were. One pull request can cover several grouped issues, some may still be open, and some jobs may not end in one. Evans had not answered when the post was saved.

[Human Attention and Approval Gates](human-attention-and-approval-gates.md) covers how the app divided the issues between agents and Evans.

### Engineering cockpit (Jake Ruth)

Jake Ruth, a product engineer at PostHog, calls the aim of a fully automated factory "just a trap", unless the product is very generic. Ruth's aim is "creating a feed of only actionable/tasteful decisions, and automating the rest" [Source: raw/JakeMRuth-2137226501023998063.md]. Five separate loops start from a one-minute tick on a laptop. They use agents from three vendors, and a dev box for most units of work [Source: raw/JakeMRuth-2137226501023998063.md; image 2137226501023998063_0.jpg]. Only the loop for Ruth's own pull requests is in full use, and the one for reviewing others is partly so [Source: raw/JakeMRuth-2137226501023998063.md; image 2137226501023998063_0.jpg]. For a first factory, Ruth suggests a single flow, such as a code review loop or a release checker [Source: raw/JakeMRuth-2138697964323319870.md]. The posts give a design and no results. [Factory Reference Architecture](factory-reference-architecture.md) has more on the design.

### Invoice matching (Kuan Yu)

This is a failure and then a rebuild. Kuan Yu spent two months, six rebuilds and more than $5,000 in tokens on software that matches supplier invoices with orders and deliveries. A real 50-page scan still matched no sets [Source: raw/kuanyu-2137904469585400292.md]. A product manager then worked out the right answers by hand from the paper and printed the app's 45 rules and went through the failures one by one. Kuan Yu "literally could not explain how my own software worked without opening Claude" [Source: raw/kuanyu-2137904469585400292.md].

In the version that worked, models only read the documents, and plain code makes every decision about money. On 30 hard sets it cleared 15 with no false match. A vision agent that cost $13.10 cleared 6 [Source: raw/kuanyu-2137904469585400292.md]. Afterward, 43 agents from three vendors got the written notes but no source code. In six hours they rebuilt 30 of 33 product claims on sample invoices, "And they rebuilt 0% of what a customer actually pays for". Their text recognition matched no sets, and they had to guess 15 rules about money that only an operations lead can answer [Source: raw/kuanyu-2137904469585400292.md]. All figures are the author's own.

## Company factories

### StrongDM

A three-person team formed in July 2025 adopted the rules "Code must not be written by humans" and "Code must not be reviewed by humans," plus a target of $1,000 in tokens per engineer per day (about $20,000 a month, which Simon Willison questions). Correctness comes from scenarios stored outside the codebase like a holdout set, scored as "satisfaction" across trajectories, and run against a Digital Twin Universe of agent-built clones of Okta, Jira, Slack and Google Docs, Drive and Sheets. They released Attractor, a coding agent published as spec files only. The software they build manages user permissions, a demanding test for unreviewed code [Source: raw/simonwillison-net-2026-feb-7-software-factory.md].

### Snowflake

Vivek Raghunathan describes a four-step journey (inner loop, release, product process, org structure) for a 2,500-person engineering organization, rolled out through quarterly "focus weeks." The current push is "AI factories," where engineers supervise rather than write code: one engineer spends $10,000 of tokens on performance and compiler-translation problems, and teams add persistent AI teammates whose memory is saved to state and git. Code is up 100% or more, and review, verification and CI became bottlenecks (he says his peers' CI systems are falling over), so CI cost per PR has to drop. He expects the whole organization to work this way within about six months [Source: raw/youtube-dx9WXeDSg7I.md].

### Mastra Factory

Mastra calls its factory "a configurable agentic kanban board that's @-taggable in Slack," built on durable agents, conversational memory, a cited markdown wiki, signals from PR comments and a cloud sandbox. In one week it opened and merged 238 PRs alongside 630 human PRs. Lessons from launch: the team mostly drives it from Slack, skips the planning stage more often (triage straight to build), automates low-risk items more, and closed the repo to outside PRs in favor of detailed issue repros [Source: raw/news-ycombinator-com-item-50548660.md]. The template turns GitHub, Linear or Jira issues into plans, implementations and reviewed PRs, with Postgres storage and pluggable sandboxes [Source: raw/mastra-ai-template-factory.md].

### Linear's triage automations

Karri Saarinen runs a "personal software factory": feedback sent from inside his apps goes into Linear triage, where an automation starts work with the context already in Linear; changes can auto-merge, but he reviews results later, when he has time. Beyond his own apps, his examples are one automation per kind of work (bug fixing, a maintenance loop, removing unused feature flags while notifying the owner) rather than a general factory [Source: raw/youtube-EbZHAgYglbw.md].

### Factory (Matan Grinberg)

Only a short auto-caption excerpt exists. Grinberg argues every piece of software will probably need rewriting, at least in parts, within 6 to 12 months and that remediation cycle time must change; the host calls Factory a $5 billion company; a chapter title says 70% of code is AI-written in parts of Factory; and he says context rot hurts more "the worse your software factory is" [Source: raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md]. Factory.ai pitches "a self-improving system" for the software lifecycle, with its Droid agent and AutoWiki [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md].

### Kiro

The Kiro agent team turns task-board items into released changes through scheduled workers on a shared host: Discover, Triage, Design, Implement, Release, Monitor, plus a Learn step that reads every human correction on board items and PRs and proposes skill changes. The process is published as an open-source "Manual" that teams instantiate [Source: raw/kiro-dev-blog-software-factory-human-attention.md]. The team, a vendor describing its own factory, says about 85% of the open items on its board already have a pull request, but nothing ships without a person's review. It says 14% of open items wait on a decision the factory flagged for a person, and more than twice as many wait on a required review. So far the factory takes one-off tasks and bugs, not larger features that must first be designed and broken down [Source: raw/kiro-dev-blog-software-factory-human-attention.md]. See [Human Attention and Approval Gates](human-attention-and-approval-gates.md).

### Anthropic

Anthropic describes its own line in three pieces from December 2026. Merged changes a week across Claude Code and its apps rose from 3,099 in early June to 38,876 in November [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md]. A review agent, a policy engine with classifiers and a merge helper now handle most of the path, and about a third of changes land with no human review, where policy allows [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md]. The company also reports about 43,000 agents running at once [Source: raw/anthropic-com-institute-scaling-agents.md], and its Claude Code team published the setup it recommends to others [Source: raw/claude-dev-blog-rethinking-claude-code-best-practices.md]. All three are the vendor's own account, and two of them promote products it sells. Details: [human-attention-and-approval-gates.md](human-attention-and-approval-gates.md) for the review policy and [hpma-highly-persistent-multi-agent-models.md](hpma-highly-persistent-multi-agent-models.md) for the agent teams.

Earlier posts fill in the parts, again in the company's own words. About 90% of Claude Code's code is written by Claude [Source: raw/claude-dev-blog-how-the-claude-code-team-thinks-about-verification.md], against 80% across Anthropic [Source: raw/claude-com-resources-articles-agentic-coding-is-straining-ci-heres-how-.md]. A typical change to Claude Code goes through verification, AI review, security review, CI, approval by risk and a merge queue [Source: raw/claude-dev-blog-solving-code-review-at-anthropic.md]. From June to September, merged changes to "Claude Code's codebase" more than doubled while the share reverted fell by more than 40% [Source: raw/claude-dev-blog-solving-code-review-at-anthropic.md]. The December post counts the apps as well and shows a larger rise and a larger fall for the same months [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md]. The posts do not reconcile the two. The separate monorepo merged more than 30,000 changes a day in September, and has its own source control system [Source: raw/anthropic-com-research-redesigning-source-control.md]. The service that picks which tests CI runs had to be redesigned after a 25-fold rise in jobs [Source: raw/claude-com-resources-articles-agentic-coding-is-straining-ci-heres-how-.md]. The company calls itself unusual: its "ability to spend tokens for internal use far exceeds what any other business would realistically want to spend" [Source: raw/anthropic-com-research-redesigning-source-control.md]. Details: [the review bot article](ai-code-review-bot-and-slop.md) and [the architecture article](factory-reference-architecture.md).

**Compiler analysis.** Do not mix the two volumes. The 38,876 a week covers Claude Code and its apps [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md], and the 30,000 a day covers the monorepo [Source: raw/anthropic-com-research-redesigning-source-control.md].

### Uber

Uber attributes more than 70% of its pull requests to local or cloud coding agents and chooses models with its own benchmark: 1,075 tasks replayed from merged changes in three monorepos, 19 models, four vendors. In results dated 7 November, seven models tied for first on its Go code while cost per task varied more than fivefold. A reply says Uber's blog has since moved to eleven tied models, with results dated 15 December [Source: raw/UberEng-2133247173173408237.md]. The post says that engineers review the results of its managed agents, and that pull requests without a human review comment were left out of the benchmark. It gives little detail on routine review and no production failure rate [Source: raw/UberEng-2133247173173408237.md].

### Shopify

Jean-Michel Lemieux posted a chart of pull requests merged a week at Shopify against bad and worst incidents per 10,000 of them (4-week rolling), with the first rising and the second falling: "I've spent 35 years in software dreaming of this graph". In a reply Lemieux describes an in-house review tool that does "a v1 of risk / complexity trained on past year of incidents", without saying it caused the fall [Source: raw/jmwind-2133007274528379291.md; image 2133007274528379291_0.jpg]. Commenters note that splitting work into smaller pull requests lowers the ratio by itself. There is no accompanying write-up here.

### Long Lake (Nexus)

Long Lake buys and runs services businesses, and its Nexus platform turns out agents for them from shared parts: versioned YAML definitions, swappable models and harnesses, scoped credentials, queues and traces [Source: raw/varunshenoy_-2133673232460845221.md]. Examples in production include reviewing architectural drawings and processing invoices. The post claims draft quotes in minutes instead of hours and new staff productive in their first week instead of their first quarter, but gives no measurements, and it doubles as recruiting [Source: raw/varunshenoy_-2133673232460845221.md].

### Orca (Stably AI)

Orca's team of five builds an open-source app for running coding agents, and runs its own work through it. A few bots and the CEO manage about 100 agents: one bot ranks user feedback before the morning stand-up, one checks merged code every hour, one takes bugs from the tracker, and one reviews interface changes [Source: raw/youtube-cNn7L4-tmKs.md]. Slides from the livestream put the CEO's own output at 50 to 60 pull requests a day on average [Source: raw/sunyuzheng-2134418570889351257.md; image 2134418570889351257_0.jpg]. No defect or revert rate is given. The company makes the product, and one of the hosts who presented the case is an investor [Source: raw/sunyuzheng-2134418570889351257.md]. Details are in [Persistent Bot Workspaces: Orca and What to Copy](persistent-bot-workspaces-orca.md).

### Grok Bot team (Lauren Tan)

By @DunNewtonLiu's recap of her talk, Tan's team shipped about 11,000 pull requests in a month, with about 227 contributors in October and about 0.5% of pull requests reverted. Tan says she shipped about 3,000 pull requests herself in the same month, and that about 70% of her tokens go to verification [Source: raw/DunNewtonLiu-2123662682910015582.md]. The team relies on strict architecture rules and lint more than on review, and reaching that level of trust took about six months [Source: raw/DunNewtonLiu-2123662682910015582.md]. A reply points out that "A bad PR can survive without a revert" [Source: raw/DunNewtonLiu-2123662682910015582.md]. The methods are covered in [Building an AI Code Review Bot and Reducing AI Slop](ai-code-review-bot-and-slop.md).

### Unreleased project (Lauren Tan)

On December 29 Tan described a newer project, managed in Grok Build, with four other people and with Tan still "quite in the loop". It is "very light on skills and unstructured text", with "a ton of mechanical enforcement" instead [Source: raw/poteto-2137749795133354178.md]. Three agent projects share the work: one for features, one for performance, and a coordinator. There are no pull requests. Everything goes through one merge queue, the only writer to main [Source: raw/poteto-2137749795133354178.md; image 2137749795133354178_0.jpg]. In the week of December 22 it landed 4,654 commits and reverted one [Source: raw/poteto-2137749795133354178.md; image 2137749795133354178_1.png]. The queue stopped 227 defects [Source: raw/poteto-2137749795133354178.md; image 2137749795133354178_2.jpg], and the work used 67,223 cloud agents [Source: raw/poteto-2137749795133354178.md; image 2137749795133354178_3.jpg]. The product is not released, so nobody outside can judge its quality yet. [Building an AI Code Review Bot](ai-code-review-bot-and-slop.md) covers the review rules, and [Factory Reference Architecture](factory-reference-architecture.md) covers the queue.

### Polaris

Polaris sells a shared workspace for coding agents and says it ships more than 4,000 pull requests a month [Source: raw/andyasprou-2137651080490029127.md]. Its agents share a bug board. One agent claims a bug "so two other sessions do not open duplicate PRs". It then records the symptom, the root cause, the commit that introduced the bug, and proof that the fix held in production for an hour [Source: raw/andyasprou-2137651080490029127.md; image 2137651080490029127_0.jpg]. These records became part of the input for automatic checks. [The Outer Loop](outer-loop-improving-the-factory.md) has the result.

## Products and toolkits

**Warp Factories.** A foreman routes work items from Slack, GitHub, Linear or Jira to workers through blueprint stages (default: research, triage, planning, implementation, security checks, review) with a plan-review gate. Definitions are code under an Open Factory Spec; metrics cover spend, autonomy and adoption, with scorers, benchmarks and self-improvement proposals. Warp advises one factory per set of repositories that ship together [Source: raw/docs-warp-dev-platform-software-factory.md]. Since 22 December teams can also publish and version their own shared parts, such as blueprints, workers and skills, for use in several factories, by Warp's own announcement [Source: raw/warpdotdev-2135441975000314037.md]. [The Outer Loop](outer-loop-improving-the-factory.md) explains how updates reach them.

In a December 31 article, Ben Holmes of Warp describes the format, which is open source under the MIT license. Holmes says that all of Warp's own coding agents run from such files, in separate factories for engineering, marketing, data science and developer experience [Source: raw/BHolmesDev-2138680056377401591.md]. [Factory Reference Architecture](factory-reference-architecture.md) lists the parts and the objections.

**Google Antigravity.** Google says researchers used Gemini models in Antigravity, its agent product, to run parallel agent swarms. It claims that agents sped up 9 of the 10 most-cited open-source simulation engines through 63 merged pull requests, by up to 54%. It also claims better accuracy scores on hard protein targets from an unmodified AlphaFold 3, and more than 800 enzymes designed and tested in the lab [Source: raw/antigravity-2133353958206845109.md]. All of this is a vendor describing its own product. The post does not say how many agents ran, for how long, or whether a manager agent led them, so it cannot be matched to this knowledge base's meaning of HPMA. One reply trusts the merged pull requests most, because outside maintainers had to accept them. Others ask what happened to the tenth engine and how many changes people had to edit first; no answer was recorded [Source: raw/antigravity-2133353958206845109.md].

> CONTRADICTION: Google's post says "up to 54% faster". A reply says Google's own blog states that runs take up to 54% less time [Source: raw/antigravity-2133353958206845109.md]. The blog post is not in this knowledge base.

**Compiler analysis.** The two are not the same. A run that takes 54% less time finishes in 46% of the original time, which is about 2.2 times as fast. A run that is 54% faster still takes about 65% of the original time.

**agentrail Software Factory.** Core loop: agents propose, offline gates verify, people approve the exact plan or commit SHA, isolated effectors apply, a ledger records outcome and cost. Its "Rule of Two" means no component handles untrusted input, holds write credentials and mutates external state at once; agent sandboxes hold zero tokens. It is pre-1.0 and says the full live loop "has not yet been verified end-to-end" [Source: raw/agentrail-co-software-factory.md].

**cos-kit.** A minimalist HPMA toolkit: a persistent chief of staff dispatching recursive subagents across Claude, Codex and Antigravity CLIs, least-privilege `zone.json`, an append-only SQLite event log as source of truth, a kanban and human inbox, and systemd units for an always-on sandboxed VM [Source: raw/elsehow-cos-kit.md]. Its author reported about a week of daily use [Source: raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md].

**lispm HPMA runtime.** A four-phase roadmap (turn provenance and reversible turns; shared blackboard, leased task graph and verified merge queue; budgets, loop and stall monitor, escalation; retrieval and skill distillation), all marked merged with green CI on the day the issue opened. The issue contains no usage reports, and the merge and CI status is the author's own statement [Source: raw/github-com-lispmachinelab-lispm-issue-221.md]. Design details: [HPMA Runtime Design](hpma-runtime-design.md).

**Research artifacts.** canvas-software-factory's issue #470 plans to compare controls from OpenAI, Anthropic, Thoughtworks, StrongDM and others without giving up deterministic execution or WIP=1, and to measure "goodput and supervisory effort rather than PR count" [Source: raw/github-com-svg153-canvas-software-factory-issue-470.md]. ClickHouse Loom's issue #3498 coded all 18,598 comments in 139 Hacker News threads; the top needs were specs kept with code (122 people), handoff between sessions (120), learning from repeated mistakes (100), one view of every active agent (97) and tracing commits back to runs and decisions (95). It scopes out sandboxing, CI and cost [Source: raw/github-com-clickhouse-loom-issue-3498.md].

**Secondhand examples.** A Firecrawl (vendor) survey cites Stripe's pre-warmed devboxes and roughly 500 internal tools, Spotify's judge vetoing about 25% of sessions, and Faire requiring two human reviews on agent PRs [Source: raw/firecrawl-dev-blog-ai-software-factory.md].

## Patterns across the cases

- **Humans become the bottleneck.** Yegge, Kumar and the 1,070-run coordinator all report human review or decisions as a bottleneck; Snowflake names review, verification and CI. Yegge was also short of tokens [Source: raw/youtube-SRhXgeNluIk.md] [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md] [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md] [Source: raw/youtube-dx9WXeDSg7I.md].
- **The reviewer must not be the author.** Orbi's second agent, the "Production VP," agentrail's offline verifier and StrongDM's hidden scenarios all separate checking from generating [Source: raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md] [Source: raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md] [Source: raw/agentrail-co-software-factory.md] [Source: raw/simonwillison-net-2026-feb-7-software-factory.md].
- **Cap work in progress.** Max 3 issues (piotr_minkowski), WIP of 3 (Kumar), WIP=1 (canvas), merge before new work (1,070 runs) [Source: raw/piotr_minkowski-2125346335046119426.md] [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md] [Source: raw/github-com-svg153-canvas-software-factory-issue-470.md] [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md].
- **Done is a claim.** Three independent builders arrived at the same rule: trust the commit, the user or the reporter, not the agent's report [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md] [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md] [Source: raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md].
- **Factories get rebuilt.** Yegge rewrites the factory about every two months because it fills with garbage; Iusztin dropped the first Squid because it was overbuilt and could not be controlled mid-run [Source: raw/youtube-SRhXgeNluIk.md] [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md].

> CONTRADICTION: StrongDM forbids human code review [Source: raw/simonwillison-net-2026-feb-7-software-factory.md], while Faire requires two human reviews on every agent PR [Source: raw/firecrawl-dev-blog-ai-software-factory.md]. Mastra sits between them, supervising high-risk items more than low-risk ones [Source: raw/news-ycombinator-com-item-50548660.md]. Anthropic is also in between, with about a third of changes merged without human review and a person always required for areas such as billing, user data and security [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md].

## Sources

- [raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md](../raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md): GRIMM in use, costs and lessons
- [raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md](../raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md): the fund's description of GRIMM (investor letter)
- [raw/youtube-SRhXgeNluIk.md](../raw/youtube-SRhXgeNluIk.md): Gas Town and Wheelhouse
- [raw/tej-as-blog-ai-software-factories-were-a-mistake.md](../raw/tej-as-blog-ai-software-factories-were-a-mistake.md): Daiku postmortem
- [raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md](../raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md): Squid; Factory.ai positioning
- [raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md](../raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md): Matan Grinberg podcast excerpt
- [raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md](../raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md): 1,070-run coordinator
- [raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md](../raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md): Chief of Staff approver
- [raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md](../raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md): Orbi test audit
- [raw/simonwillison-net-2026-feb-7-software-factory.md](../raw/simonwillison-net-2026-feb-7-software-factory.md): StrongDM
- [raw/youtube-dx9WXeDSg7I.md](../raw/youtube-dx9WXeDSg7I.md): Snowflake
- [raw/news-ycombinator-com-item-50548660.md](../raw/news-ycombinator-com-item-50548660.md): Mastra Factory launch and numbers
- [raw/mastra-ai-template-factory.md](../raw/mastra-ai-template-factory.md): Mastra Factory template
- [raw/youtube-EbZHAgYglbw.md](../raw/youtube-EbZHAgYglbw.md): Linear's triage automations
- [raw/kiro-dev-blog-software-factory-human-attention.md](../raw/kiro-dev-blog-software-factory-human-attention.md): Kiro's factory
- [raw/docs-warp-dev-platform-software-factory.md](../raw/docs-warp-dev-platform-software-factory.md): Warp Factories
- [raw/agentrail-co-software-factory.md](../raw/agentrail-co-software-factory.md): agentrail Software Factory
- [raw/elsehow-cos-kit.md](../raw/elsehow-cos-kit.md): cos-kit
- [raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md](../raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md): cos-kit Show HN usage note
- [raw/github-com-lispmachinelab-lispm-issue-221.md](../raw/github-com-lispmachinelab-lispm-issue-221.md): lispm HPMA runtime
- [raw/github-com-svg153-canvas-software-factory-issue-470.md](../raw/github-com-svg153-canvas-software-factory-issue-470.md): canvas-software-factory research plan
- [raw/github-com-clickhouse-loom-issue-3498.md](../raw/github-com-clickhouse-loom-issue-3498.md): needs survey of 139 HN threads
- [raw/news-ycombinator-com-item-50645541.md](../raw/news-ycombinator-com-item-50645541.md): reception of the GRIMM essay
- [raw/firecrawl-dev-blog-ai-software-factory.md](../raw/firecrawl-dev-blog-ai-software-factory.md): secondhand Stripe, Spotify and Faire examples (vendor blog)
- [raw/piotr_minkowski-2123697657936007565.md](../raw/piotr_minkowski-2123697657936007565.md): Kubernetes factory: webhook, Tekton, vLLM (X post)
- [raw/piotr_minkowski-2125346335046119426.md](../raw/piotr_minkowski-2125346335046119426.md): Kubernetes factory: planner, max 3 issues (X post)
- [raw/piotr_minkowski-2129880619702256030.md](../raw/piotr_minkowski-2129880619702256030.md): Kubernetes factory: OpenShell sandboxes, auto-retry (X post)
- [raw/TheCoderBtw-2125272904233525667.md](../raw/TheCoderBtw-2125272904233525667.md): World Canvas factory-floor UI (X post)
- [raw/jonathannen-com-principles-of-loop-engineering.md](../raw/jonathannen-com-principles-of-loop-engineering.md): nine principles for running loops, with automerge arithmetic and cold reads (builder's article)
- [raw/news-ycombinator-com-item-50903585.md](../raw/news-ycombinator-com-item-50903585.md): HN thread on loop engineering: critics, testing practice and a factory builder's account
- [raw/galfrevn-com-articles-agent-swarm.md](../raw/galfrevn-com-articles-agent-swarm.md): model ladder, cross-provider review, spending cap and report format (builder's article)
- [raw/hkarthik-2133617899084685604.md](../raw/hkarthik-2133617899084685604.md): builder who approves production PRs without reading them (X post)
- [raw/claude-dev-blog-our-prs-doubled-every-45-days.md](../raw/claude-dev-blog-our-prs-doubled-every-45-days.md): how Anthropic decides which PRs skip human review, with revert rates (vendor)
- [raw/anthropic-com-institute-scaling-agents.md](../raw/anthropic-com-institute-scaling-agents.md): Anthropic's internal data on agent teams (vendor, about itself)
- [raw/claude-dev-blog-rethinking-claude-code-best-practices.md](../raw/claude-dev-blog-rethinking-claude-code-best-practices.md): Claude Code team's December 2026 best-practices guide (vendor)
- [raw/UberEng-2133247173173408237.md](../raw/UberEng-2133247173173408237.md): Uber's benchmark of 19 models on its own merged PRs (company engineering post)
- [raw/jmwind-2133007274528379291.md](../raw/jmwind-2133007274528379291.md): Shopify chart of PR velocity and incidents per 10k PRs (X post)
- [raw/varunshenoy_-2133673232460845221.md](../raw/varunshenoy_-2133673232460845221.md): Long Lake's Nexus platform for producing agents (company post)
- [raw/antigravity-2133353958206845109.md](../raw/antigravity-2133353958206845109.md) — Google promoting agent swarms in Antigravity for science, with replies questioning the figures (vendor X post)
- [raw/youtube-cNn7L4-tmKs.md](../raw/youtube-cNn7L4-tmKs.md) — notes on the Orca CEO's livestream, from a written recap (vendor)
- [raw/sunyuzheng-2134418570889351257.md](../raw/sunyuzheng-2134418570889351257.md) — livestream host's summary and critical replies (discloses an investment)
- [raw/DunNewtonLiu-2123662682910015582.md](../raw/DunNewtonLiu-2123662682910015582.md) — written recap of Lauren Tan's November 2026 talk (not a transcript)
- [raw/claude-dev-blog-solving-code-review-at-anthropic.md](../raw/claude-dev-blog-solving-code-review-at-anthropic.md) — the Claude Code team's review layers and results (vendor)
- [raw/claude-dev-blog-how-the-claude-code-team-thinks-about-verification.md](../raw/claude-dev-blog-how-the-claude-code-team-thinks-about-verification.md) — how the Claude Code team verifies changes (vendor)
- [raw/anthropic-com-research-redesigning-source-control.md](../raw/anthropic-com-research-redesigning-source-control.md) — Anthropic's monorepo volume and its own source control system (vendor)
- [raw/claude-com-resources-articles-agentic-coding-is-straining-ci-heres-how-.md](../raw/claude-com-resources-articles-agentic-coding-is-straining-ci-heres-how-.md) — redesigning test selection after a 25-fold rise in CI jobs (vendor)
- [raw/noahevans-2135839857742139567.md](../raw/noahevans-2135839857742139567.md) — a personal app that sorts agent-filed issues and routes them to machines and models (X post and screenshot)
- [raw/warpdotdev-2135441975000314037.md](../raw/warpdotdev-2135441975000314037.md) — shared parts for Warp Factories, and a reply promoting Orbi (vendor announcement)
- [raw/JakeMRuth-2137226501023998063.md](../raw/JakeMRuth-2137226501023998063.md) — the personal factory of a PostHog engineer (X post with a diagram)
- [raw/JakeMRuth-2138697964323319870.md](../raw/JakeMRuth-2138697964323319870.md) — Ruth's two common mistakes and where to start (X post)
- [raw/kuanyu-2137904469585400292.md](../raw/kuanyu-2137904469585400292.md) — a failed and rebuilt invoice-matching project, and a 43-agent rebuild from notes (X article)
- [raw/poteto-2137749795133354178.md](../raw/poteto-2137749795133354178.md) — slides on a week of an unreleased project (X post with images)
- [raw/andyasprou-2137651080490029127.md](../raw/andyasprou-2137651080490029127.md) — a vendor's shared bug board and the checks made from it (X post with four pages)
- [raw/BHolmesDev-2138680056377401591.md](../raw/BHolmesDev-2138680056377401591.md) — Warp's published factory format (X article by a vendor employee)
- [raw/news-ycombinator-com-item-51080911.md](../raw/news-ycombinator-com-item-51080911.md) — commenters ask what such factories produce (HN thread; the article it discusses is not held)

## Related

- [Getting Started Playbook: Building Your First Software Factory](getting-started-playbook.md) — the build order these cases suggest
- [Factory Reference Architecture](factory-reference-architecture.md) — the components these cases share
- [HPMA: Highly Persistent Multi-Agent Models](hpma-highly-persistent-multi-agent-models.md) — the concept behind GRIMM, cos-kit and the chief-of-staff setups
- [HPMA Runtime Design](hpma-runtime-design.md) — cos-kit, lispm and GRIMM internals
- [Verification and Review](verification-and-review.md) — StrongDM scenarios, Orbi's audit, independent reviewers
- [Multi-Agent Coordination Failure Modes](multi-agent-coordination-failure-modes.md) — the 1,070-run failures in context
- [Entropy, Model Churn and the Bitter Lesson](entropy-model-churn-and-the-bitter-lesson.md) — why Yegge rebuilds every two months
- [Criticisms and Open Debates](criticisms-and-open-debates.md) — the critiques these cases provoked
- [Economics, Org Change and the Human Role](economics-org-change-and-the-human-role.md) — costs and org changes reported by these systems
- [What Is a Software Factory?](what-is-a-software-factory.md) — definitions these cases fit, including "agent factory" in its second sense
- [The Outer Loop: Improving the Factory](outer-loop-improving-the-factory.md) — the improvement loops that Anthropic, Pyn and ttul run
- [Building an AI Code Review Bot and Reducing AI Slop](ai-code-review-bot-and-slop.md) — the Grok Bot team's methods
- [Persistent Bot Workspaces: Orca and What to Copy](persistent-bot-workspaces-orca.md) — Orca's setup in detail
- [Human Attention and Approval Gates](human-attention-and-approval-gates.md) — how these teams spend review time and what they approve

## Open Questions

- Nearly every number here is self-reported. Which cases have any external check (Mastra's PR counts are verifiable on GitHub; GRIMM, Snowflake and StrongDM spend figures are not)?
- What do these factories actually produce? On Hacker News, embedding-shape says that most of the time people share the design of a factory "but never any outputs", and that the few results shown look "utterly broken" [Source: raw/news-ycombinator-com-item-51080911.md]. **Compiler analysis.** Many cases above report counts of changes and say little about the quality of the product.
- Yegge's figures come from auto-captions ("five billion a day of tokens," 22 accounts). Confirm against slides or a written source.
- The Matan Grinberg material is a ~1,000-word caption excerpt plus chapter titles; the "70% AI-written" claim needs the full transcript.
- piotr_minkowski's posts describe the design and link a demo and a showcase repo, but give no results. Does the public repo show the factory running? Asked about parallel tasks that touch the same files, the author said they resolve conflicts themselves for now or instruct the agent during PR review [Source: raw/piotr_minkowski-2125346335046119426.md]. Does the planner do anything to prevent such overlaps?
- The 1,070-run poster's 22k-star claim was challenged in comments; is the project attribution correct?
- lispm's four phases all merged on the day the roadmap issue opened. Is this a working runtime or a retroactive write-up?
- agentrail says its full live loop is untested end to end; has anyone run it in production?
- How many of Noah Evans's 191 finished jobs ended in one of the 37 merged pull requests, and what happened to the rest? The post does not say, and a reply that asks has no recorded answer [Source: raw/noahevans-2135839857742139567.md].
- Google's Antigravity figures come from a post that links to a longer blog article, which is not in raw/. Which speedup is right, and how much did people change the 63 pull requests before they were merged?
