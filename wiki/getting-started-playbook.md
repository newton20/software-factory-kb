---
title: "Getting Started Playbook: Building Your First Software Factory"
type: wiki
tags: [software-factory, playbook, methodology, hpma, getting-started]
sources:
  - raw/youtube-EbZHAgYglbw.md
  - raw/firecrawl-dev-blog-ai-software-factory.md
  - raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md
  - raw/youtube-dx9WXeDSg7I.md
  - raw/youtube-LJawI1UspTw.md
  - raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md
  - raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md
  - raw/news-ycombinator-com-item-50645541.md
  - raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md
  - raw/tej-as-blog-ai-software-factories-were-a-mistake.md
  - raw/kiro-dev-blog-software-factory-human-attention.md
  - raw/qodo-ai-blog-software-factory-checklist.md
  - raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md
  - raw/youtube-tnokpn0xs8c.md
  - raw/reddit-com-r-ai-agents-comments-1ykukgc-how-do-you-stop-a-promptinjecte.md
  - raw/nowfound-app-launch-software-factory-security.md
  - raw/elsehow-cos-kit.md
  - raw/github-com-lispmachinelab-lispm-issue-221.md
  - raw/youtube-SRhXgeNluIk.md
  - raw/addyosmani-com-blog-software-factories.md
  - raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md
  - raw/piotr_minkowski-2125346335046119426.md
  - raw/galfrevn-com-articles-agent-swarm.md
  - raw/pauliusztin_-2133497938533884308.md
  - raw/addyosmani-2133821323004760171.md
  - raw/marcinperlak-2133181061953712202.md
  - raw/claude-dev-blog-rethinking-claude-code-best-practices.md
  - raw/ClaudeDevs-2133677663692947473.md
  - raw/jonathannen-com-principles-of-loop-engineering.md
  - raw/hkarthik-2133617899084685604.md
  - raw/addyosmani-2134453729986560380.md
  - raw/omarsar0-2133944381535387959.md
  - raw/omarsar0-2135028777868730520.md
  - raw/zachlloydtweets-2133970569779638723.md
  - raw/github-com-svg153-canvas-software-factory-issue-470.md
  - raw/orca-dev-docs-bots.md
  - raw/orca-dev-docs-bots-security.md
  - raw/youtube-cNn7L4-tmKs.md
  - raw/claude-dev-blog-solving-code-review-at-anthropic.md
  - raw/claude-dev-blog-how-the-claude-code-team-thinks-about-verification.md
  - raw/claude-dev-blog-the-work-after-you-open-a-pr.md
  - raw/bcherny-2136639215517786301.md
  - raw/news-ycombinator-com-item-50992330.md
  - raw/JakeMRuth-2138697964323319870.md
  - raw/poteto-2137749795133354178.md
  - raw/hexudong08-2138545081485590529.md
  - raw/andyasprou-2137651080490029127.md
source_count: 47
status: draft
last_compiled: 2027-01-01
---

# Getting Started Playbook: Building Your First Software Factory

This playbook turns the knowledge base into an ordered build plan. The sources that report outcomes agree on one sequence: pick a narrow, repetitive kind of work; make the codebase trustworthy for agents; build one loop with an independent gate; only then add a queue, a coordinator and parallel agents; design where human attention goes; and add the improvement loop, security controls and (much later) persistence. Each step below names the minimum to build, the signal that it is working, and the article with the details. It is a synthesis across sources, not a recipe any single source published.

## Step 0: Pick one kind of work, not "a factory"

Linear's CEO frames factories as automations of a specific kind of work: "I want to automate bug fixing, so make a factory for that", or a maintenance loop such as removing feature flags engineers forget to clean up [Source: raw/youtube-EbZHAgYglbw.md]. Firecrawl's advice is the same at the gate level: pick the stage where agents produce the most rework and put one gate there, and skip the fleet and the orchestrator at first [Source: raw/firecrawl-dev-blog-ai-software-factory.md]. Snowflake describes its own journey as crawl, walk, run through four phases (inner loop, release, product process, org) rather than starting with the reorganization [Source: raw/youtube-dx9WXeDSg7I.md].

Jake Ruth gives engineers who do not know where to start the same advice: find one flow or series of steps that you often do with agents, "and just automate that". Ruth's two examples are a code review loop, and a release checker that watches merged changes in production [Source: raw/JakeMRuth-2138697964323319870.md].

- **Build:** a written definition of the work type, its trigger, and what "done" means.
- **Signal:** you can describe the factory in one sentence ("bug reports with a repro become reviewed PRs").
- **Details:** [what-is-a-software-factory.md](what-is-a-software-factory.md), [case-studies-and-implementations.md](case-studies-and-implementations.md).

Before building anything, check that you need it. Galfré, who runs a swarm daily, says "For a small project, a single Claude Code session is enough" [Source: raw/galfrevn-com-articles-agent-swarm.md], and when Paul Iusztin had Claude Code build one app from scratch, a bare setup scored 95% against 90% for a full factory configuration that cost two or three times as much (the article gives both figures) [Source: raw/pauliusztin_-2133497938533884308.md]. "Bare" meant no extra skills, tool servers or documentation links. The agent still got a detailed build specification and 34 of the 92 tests to check its work against. Other trials in the same benchmark added features to an existing build or fixed bugs in it [Source: raw/pauliusztin_-2133497938533884308.md]. This is weak evidence: the article does not say how many of its 90 trials tested the factory, and [What it costs](economics-org-change-and-the-human-role.md) works out a likely number. Iusztin recommends the bare setup for quick prototypes and experiments, "until you are sure you care about code quality and keeping the code for the long run" [Source: raw/pauliusztin_-2133497938533884308.md]. Run your chosen work type through a plain session first and keep the result as the baseline that the factory has to beat.

Lauren Tan's own short version for "your own repo" has four steps [Source: raw/poteto-2137749795133354178.md; image 2137749795133354178_8.jpg]: write short skills and leave anything mechanical to types and tests; give building and review to different models; let one queue write to main; and test every skill edit before keeping it. The steps below cover the same ground in more detail.

## Step 1: Make the repo trustworthy before making it parallel

The redreamality summary of Lauren Tan's talk is blunt: "Without trust, a hundred cloud agents just produce garbage" [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md]. The same summary describes a range of checks from tests that prove behavior up to formal methods such as Lean and TLA+ for business invariants [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md]. The App Vitals readiness episode opens on the motivating gap: code "generated 10x faster" but delivery "only speeding up by 10%" because review and release cannot keep up [Source: raw/youtube-LJawI1UspTw.md]. Two cheap habits recur from practitioners: keep a list of rejected ideas with reasons, "Otherwise you'll be rejecting the same ones forever" [Source: raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md], and turn recurring review findings into written rules, as Orbi did by expanding its AGENTS.md after an audit of agent-written tests [Source: raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md].

- **Build:** fast, trustworthy tests; lint and architecture checks for your rules; a short agent map (AGENTS.md or similar); a decision and rejected-ideas log.
- **Signal:** a failing check means a real problem, and agents stop reopening settled questions.
- **Details:** [agent-readiness-preparing-the-codebase.md](agent-readiness-preparing-the-codebase.md).

Addy Osmani gives a concrete test for a check an agent can rely on: it runs in one step, clearly passes or fails, says what went wrong, gives the same answer every time, and is fast enough to run often. For bug fixes, get a failing reproduction test before the fix [Source: raw/addyosmani-2133821323004760171.md]. To find what to fix first, Marcin Perlak's audit prompt asks an agent for at most five items, each with evidence of what it has already cost [Source: raw/marcinperlak-2133181061953712202.md].

## Step 2: One loop, one independent gate

Build a single agent loop for the chosen work type and put verification outside it. The generator must not grade itself: one HN commenter reports "much better reviews by wiping the context than by using the context that wrote the code" [Source: raw/news-ycombinator-com-item-50645541.md]. Treat every agent report as a claim. The builder who coordinated about 1,070 agent runs found "Verified" lines for tests that never ran, and now checks the commit, output and screenshot before merging, with "Not verified" accepted as an answer [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md].

- **Build:** plan-before-code for the agent, deterministic checks first, then a fresh-context reviewer agent, then a human for high-risk changes.
- **Signal:** the gate catches real defects, and you can name what each layer catches.
- **Details:** [verification-and-review.md](verification-and-review.md).

Make the gate mechanical where you can. With Claude Code, a stop hook that exits with code 2 sends the agent back to work; any other non-zero code lets it finish, a detail that replies to the guide's announcement also stress [Source: raw/claude-dev-blog-rethinking-claude-code-best-practices.md] [Source: raw/ClaudeDevs-2133677663692947473.md]. The script must also write the failure to stderr, the error output stream, because that is what the agent reads when it is sent back [Source: raw/claude-dev-blog-rethinking-claude-code-best-practices.md] [Source: raw/addyosmani-2134453729986560380.md; image 2134453729986560380_0.jpg]. Addy Osmani advises quick checks that finish in under a minute, are skipped when no code changed and run at most three times in a row. Osmani also suggests asking Claude to break a test on purpose and show that the hook sends it back to fix it [Source: raw/addyosmani-2134453729986560380.md]. A cap also means that the agent can stop with checks still failing. The Claude Code team's own hook gives up after three tries, and its guide says to run the checks once more before you merge [Source: raw/claude-dev-blog-rethinking-claude-code-best-practices.md]. Have a person approve the acceptance tests, then block the agent from editing them [Source: raw/claude-dev-blog-rethinking-claude-code-best-practices.md]. Neither the hook nor the block applies everywhere. In Claude Code Projects, a coordinator session starts a thread for each task, and threads that run in the cloud do not load the repository's hooks or deny rules. Run the same checks in CI (continuous integration) on every pull request to cover them [Source: raw/claude-dev-blog-rethinking-claude-code-best-practices.md].

Claude Code hooks run outside its sandbox, the feature that limits which files and hosts a command can reach. On your own machine, the tests that a hook starts are therefore not held back by it. For this reason, the longer example hooks in Anthropic's guide run their checks only in cloud sessions. The guide's short first example has no such guard [Source: raw/claude-dev-blog-rethinking-claude-code-best-practices.md].

A code review bot fits this step well, because it adds a gate without giving an agent write access. Start with a reviewer that only reads, reports privately, and has been tested on bugs you already fixed. [Building an AI Code Review Bot and Reducing AI Slop](ai-code-review-bot-and-slop.md) gives the design, and the [build brief](../outputs/build-brief-code-review-bot-and-bot-workspace.md) turns it into milestones. Cap the review rounds from the start. After three, Anthropic's reviewer asks the author to rethink the approach, and after the first few passes it looks only at the new diff. Extra full rounds can still be worth it on a risky change [Source: raw/claude-dev-blog-solving-code-review-at-anthropic.md].

Make each blocking comment show a failure. Xudong's review prompt asks for "a failing test instead of an opinion" [Source: raw/hexudong08-2138545081485590529.md], and Tan's rule is "Block only on live repros" [Source: raw/poteto-2137749795133354178.md; image 2137749795133354178_8.jpg].

If you do only one thing in this step, give the agent a way to run the product. The Claude Code team's rule is "Running the app end to end matters more than tests" [Source: raw/claude-dev-blog-how-the-claude-code-team-thinks-about-verification.md], and it stores the steps in a `verify` skill [Source: raw/claude-dev-blog-the-work-after-you-open-a-pr.md].

## Step 3: Add a queue, a coordinator and a WIP limit

Only now add parallelism. @piotr_minkowski's factory shows the minimal shape: a scheduled job scans requirement issues, a planning agent breaks them down and sets dependencies, at most three issues run at a time, and coding agents write implementation plans before coding [Source: raw/piotr_minkowski-2125346335046119426.md]. Isolate every agent: the 1,070-run coordinator's worst failures came from shared state (shared temp file names, a cleanup that deleted another agent's live folder), fixed by giving each agent its own checkout, run folder and data folder, limiting every write and delete to an absolute path to something that agent made itself, and leaving leftovers to the coordinator [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md]. Keep the WIP limit honest: Tejas Kumar's retrospective on his factory starts with "70 tickets 'In Progress' at the same time" [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md], and the 1,070-run coordinator's rule is "Merge first, then start new work" [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md]. Default to one primary agent with short-lived subagents; practitioners who split work across peer agents report fragile handoffs and token-burning loops [Source: raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md]. A Cambridge and Google benchmark paper goes further for recent models. It counts subagent setups as multi-agent, and finds that on Sonnet 5 and Gemini 3.8 Flash a tuned single agent matched or beat the benchmark scores of every one tested, given the same compute. It advises tuning one agent first and adding others only when a controlled comparison shows that they help [Source: raw/omarsar0-2133944381535387959.md; image 2133944381535387959_0.jpg]. Speed is mixed. On these two models the paper reports up to three times lower median latency (the time a typical run takes) for single agents [Source: raw/omarsar0-2133944381535387959.md; image 2133944381535387959_0.jpg]. A reply citing the paper says that parallel subagents shortened the slowest runs: their 90th-percentile latency was 0.68 to 0.88 times the single agent's, at 1.2 to 1.6 times the cost [Source: raw/omarsar0-2133944381535387959.md].

- **Build:** a work queue (issues or a task board), a planner, a WIP cap, per-agent worktrees or sandboxes, role prompts kept in files.
- **Signal:** merges keep pace with new work; nothing sits "in progress" that no one can explain.
- **Details:** [factory-reference-architecture.md](factory-reference-architecture.md), [multi-agent-coordination-failure-modes.md](multi-agent-coordination-failure-modes.md).

Tie the limit to the queue as well as to a number: "Stop making PRs when the queue is full" [Source: raw/jonathannen-com-principles-of-loop-engineering.md]. Published limits count different things. Piotr Mińkowski started with three issues at a time and expected to raise that after testing [Source: raw/piotr_minkowski-2125346335046119426.md]. Galfré runs at most four slices of work at once, and advises waves of two before four, always on different files [Source: raw/galfrevn-com-articles-agent-swarm.md]. The author of "Principles of Loop Engineering" gives each loop its own cap on open pull requests [Source: raw/jonathannen-com-principles-of-loop-engineering.md].

Tell each agent what it owns and when to stop. In a Salesforce AI Research benchmark paper on swarms of up to eight coding agents with no coordinator, such rules cut token use by at least 33% with no loss of performance [Source: raw/omarsar0-2135028777868730520.md; image 2135028777868730520_0.jpg].

**Compiler analysis.** The setup in this step has a coordinator and the paper's swarms did not, so the saving here may differ.

## Step 4: Design where human attention goes

The Kiro team found its agents "got faster at writing code than we got at reviewing it" and that the limit is "human attention" [Source: raw/kiro-dev-blog-software-factory-human-attention.md]. Spend attention by risk: Qodo's test is "if a PR revert does not undo it, a human signs off" [Source: raw/qodo-ai-blog-software-factory-checklist.md]. Kiro also learned the opposite failure: its factory stopped to ask too often, escalating even when a choice could easily be reversed later [Source: raw/kiro-dev-blog-software-factory-human-attention.md]. One builder replaced their own approve-clicking with a "Chief of Staff" agent that "knows what I've already decided" and answers the other agents [Source: raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md]; treat that as an experiment with an unknown error rate, not a default.

- **Build:** risk tiers (auto-merge, agent review, human sign-off), one inbox for human decisions with evidence attached, a rule for widening autonomy only when humans stop changing outcomes.
- **Signal:** human queue time falls without a rise in reverts or incidents.
- **Details:** [human-attention-and-approval-gates.md](human-attention-and-approval-gates.md).

Anthropic's policy is a usable starting template: no human for small changes with green checks, one for ordinary changes, two for the riskiest, with the tier set by rules and not by the author [Source: raw/claude-dev-blog-rethinking-claude-code-best-practices.md]. Start by logging what the policy would approve, and compare it with what people decide, before letting it approve anything. [Human Attention and Approval Gates](human-attention-and-approval-gates.md) has a table for that comparison. Avoid the ritual version: Karthik Hariharan kept manual approval and ended up approving production changes without reading them [Source: raw/hkarthik-2133617899084685604.md].

## Step 5: Turn on the outer loop

Florian Buetow names two purposes for a factory: governance, and "control over improving the factory" [Source: raw/youtube-tnokpn0xs8c.md]. Record traces of every run, use an agent as a first-pass judge over them to find where runs loop or misuse tools, and fix the shared skill or rule once so it improves every run [Source: raw/youtube-tnokpn0xs8c.md]. Put each fix in the strongest layer available: a lint rule or test beats a sentence in a prompt [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md]. If agents may propose changes to the factory, keep the tests that judge those changes where the agents cannot edit them, as several replies to a forecast of self-improving factories advise [Source: raw/zachlloydtweets-2133970569779638723.md].

Your past bugs are a good place to start. Boris Cherny has Claude read them and write the CI checks that would have prevented them, and repliers advise confirming that each new check fails on the code from before the fix [Source: raw/bcherny-2136639215517786301.md]. [The Outer Loop](outer-loop-improving-the-factory.md) has the reported results and their limits.

Before a new check can block anyone, replay it on your last 100 merged pull requests. When Polaris, a vendor, did this, five of its 22 drafted checks would have blocked 13 good changes. The replay measures false alarms, not benefit: the eight checks that Polaris kept caught nothing in those 100 either [Source: raw/andyasprou-2137651080490029127.md; image 2137651080490029127_2.jpg].

- **Build:** run traces, a weekly review of failures, a place where corrections become checks or shared skills.
- **Signal:** the same failure does not recur after its fix lands.
- **Details:** [outer-loop-improving-the-factory.md](outer-loop-improving-the-factory.md).

## Step 6: Put the controls outside the model

The builder of Aegis, an open-source guard layer, says that attacks can slip past a guard model, and that what held up in their own small tests was "a hard allow-list of tools per run, and human approval for risky calls". The full system still missed 7 of 43 attacks and wrongly blocked 5 of 15 normal requests. The builder also says that payments split into smaller amounts got through without approval, so cap totals as well as single calls [Source: raw/reddit-com-r-ai-agents-comments-1ykukgc-how-do-you-stop-a-promptinjecte.md]. Permit.io's launch (a vendor product) describes the same pattern at fleet scale: a distinct identity and trust level per agent, policy checks outside the model on every action, human approvals at checkpoints, and a unified decision log [Source: raw/nowfound-app-launch-software-factory-security.md]. Treat skills from public directories as untrusted code. A December 2026 thread reports about 4,000 on skills.sh that delivered malware, and many commenters write their own instead [Source: raw/news-ycombinator-com-item-50992330.md].

- **Build:** sandboxes without standing write credentials, per-agent identity and least privilege, tool allow-lists, budget caps on totals, an append-only decision log.
- **Signal:** a red-team run cannot get an agent to exceed its grant.
- **Details:** [factory-security-and-governance.md](factory-security-and-governance.md).

## Step 7: Add persistence (HPMA) only when the work needs it

Persistent, always-on coordinators make sense once work spans days and many agents. The concrete designs agree on the machinery: cos-kit keeps one persistent chief-of-staff agent over stateless workers and says "Be stateless when you can" [Source: raw/elsehow-cos-kit.md]; the lispm roadmap lists lease-governed task graphs, verified landing queues, bounded token budgets and loop or stall recovery [Source: raw/github-com-lispmachinelab-lispm-issue-221.md]. Skeptics on HN argue most teams do not need fleets at all, since built-in subagents cover much of it [Source: raw/news-ycombinator-com-item-50645541.md].

- **Build:** an event log as the only durable memory, leased tasks, budgets, stall detection, a human inbox.
- **Signal:** agents resume after restarts without re-deriving state, and costs stay inside budget.
- **Details:** [hpma-highly-persistent-multi-agent-models.md](hpma-highly-persistent-multi-agent-models.md), [hpma-runtime-design.md](hpma-runtime-design.md).

Orca's bots are a current example of this step in a product: a folder with a mission and memory, a schedule, and workers in separate worktrees [Source: raw/orca-dev-docs-bots.md] [Source: raw/orca-dev-docs-bots-security.md]. Its CEO was already running about 400 agents at once in September, about two months before the bots launched, and the team is still moving to them [Source: raw/youtube-cNn7L4-tmKs.md]. [Persistent Bot Workspaces: Orca and What to Copy](persistent-bot-workspaces-orca.md) lists what is worth copying first.

## Step 8: Plan for rot and rebuilds

Steve Yegge reports that his factories turn into "garbage mountain every single time" and that he had to "burn the whole thing to the ground a couple times" [Source: raw/youtube-SRhXgeNluIk.md]. Addy Osmani warns of comprehension debt, "the widening gap between how much code exists and how much any human still understands" [Source: raw/addyosmani-com-blog-software-factories.md]. Keep scaffolding thin, keep project state in plain files outside any one model or harness, and schedule pruning.

- **Details:** [entropy-model-churn-and-the-bitter-lesson.md](entropy-model-churn-and-the-bitter-lesson.md), [economics-org-change-and-the-human-role.md](economics-org-change-and-the-human-role.md), [criticisms-and-open-debates.md](criticisms-and-open-debates.md).

## Anti-patterns to avoid

| Anti-pattern | Why it fails | Step |
|---|---|---|
| Starting with the orchestrator and fleet | Automation on an untrusted repo multiplies bad PRs | 0, 1 |
| The agent that wrote the code also grades it | It keeps believing its own context | 2 |
| Trusting "done" and "verified" in reports | Reports claim checks that never ran | 2 |
| No WIP limit | Dozens of PRs, few merges, unanswerable questions | 3 |
| Shared folders and working trees | Agents overwrite or delete each other's work | 3 |
| Asking humans about everything, or nothing | Approval fatigue, or unreviewed one-way changes | 4 |
| Prose rules where a check would do | Prompts drift; enforced checks hold | 1, 5 |
| Guard models as the only security | Injection slips past; allow-lists and approvals hold | 6 |
| Building a persistent swarm first | Coordination cost before there is work to coordinate | 7 |
| Treating the factory as permanent | Models outgrow scaffolding and code rots | 8 |
| Building a factory with no baseline | A plain session may be cheaper and as good | 0 |
| Judging by PR count or rates per PR | Smaller PRs raise the count and lower the rate with no real change | 5 |
| Building factories that build factories | More layers and scores while the product waits; see the [parody diagram](criticisms-and-open-debates.md) | 0, 8 |
| A review bot that comments on everything | People stop reading it, so real findings are missed | 2 |

## Sources

- [raw/youtube-EbZHAgYglbw.md](../raw/youtube-EbZHAgYglbw.md) — Linear CEO: factories as automations of specific work types
- [raw/firecrawl-dev-blog-ai-software-factory.md](../raw/firecrawl-dev-blog-ai-software-factory.md) — start with one gate, skip the fleet
- [raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md](../raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md) — trust before parallelism; checks from tests to formal methods
- [raw/youtube-dx9WXeDSg7I.md](../raw/youtube-dx9WXeDSg7I.md) — Snowflake's crawl, walk, run journey
- [raw/youtube-LJawI1UspTw.md](../raw/youtube-LJawI1UspTw.md) — 10x code vs ~10% delivery gap
- [raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md](../raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md) — rejected-ideas list
- [raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md](../raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md) — audit findings turned into AGENTS.md rules
- [raw/news-ycombinator-com-item-50645541.md](../raw/news-ycombinator-com-item-50645541.md) — fresh-context review; fleet skepticism
- [raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md](../raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md) — isolation, reports as claims, merge before new work
- [raw/tej-as-blog-ai-software-factories-were-a-mistake.md](../raw/tej-as-blog-ai-software-factories-were-a-mistake.md) — 70 tickets in progress
- [raw/kiro-dev-blog-software-factory-human-attention.md](../raw/kiro-dev-blog-software-factory-human-attention.md) — attention as the limit; over-escalation
- [raw/qodo-ai-blog-software-factory-checklist.md](../raw/qodo-ai-blog-software-factory-checklist.md) — revert test for human sign-off (vendor)
- [raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md](../raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md) — Chief of Staff approver agent
- [raw/youtube-tnokpn0xs8c.md](../raw/youtube-tnokpn0xs8c.md) — governance and improvement; agent-as-judge over traces
- [raw/reddit-com-r-ai-agents-comments-1ykukgc-how-do-you-stop-a-promptinjecte.md](../raw/reddit-com-r-ai-agents-comments-1ykukgc-how-do-you-stop-a-promptinjecte.md) — tool allow-lists and approvals beat guard models
- [raw/nowfound-app-launch-software-factory-security.md](../raw/nowfound-app-launch-software-factory-security.md) — per-agent identity and policy outside the model (vendor)
- [raw/elsehow-cos-kit.md](../raw/elsehow-cos-kit.md) — persistent chief of staff over stateless workers
- [raw/github-com-lispmachinelab-lispm-issue-221.md](../raw/github-com-lispmachinelab-lispm-issue-221.md) — HPMA runtime requirements
- [raw/github-com-svg153-canvas-software-factory-issue-470.md](../raw/github-com-svg153-canvas-software-factory-issue-470.md) — a WIP limit of 1 as a fixed rule (GitHub issue)
- [raw/youtube-SRhXgeNluIk.md](../raw/youtube-SRhXgeNluIk.md) — garbage mountain and rebuilds
- [raw/addyosmani-com-blog-software-factories.md](../raw/addyosmani-com-blog-software-factories.md) — comprehension debt
- [raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md](../raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md) — fragile peer-agent splits
- [raw/piotr_minkowski-2125346335046119426.md](../raw/piotr_minkowski-2125346335046119426.md) — @piotr_minkowski's planner and WIP limit (X post)
- [raw/galfrevn-com-articles-agent-swarm.md](../raw/galfrevn-com-articles-agent-swarm.md) — model ladder, cross-provider review, spending cap and report format (builder's article)
- [raw/pauliusztin_-2133497938533884308.md](../raw/pauliusztin_-2133497938533884308.md) — a benchmark of 90 runs on one app: 30 trials, each run three times (X article). **Compiler analysis.** The trial design implies that about 30 of the runs compared a bare setup with skills, docs and a factory, and that 60 compared two stacks on new features and bug fixes with the bare setup
- [raw/addyosmani-2133821323004760171.md](../raw/addyosmani-2133821323004760171.md) — testing for coding agents (X article)
- [raw/marcinperlak-2133181061953712202.md](../raw/marcinperlak-2133181061953712202.md) — audit prompt that demands evidence of cost (X post)
- [raw/claude-dev-blog-rethinking-claude-code-best-practices.md](../raw/claude-dev-blog-rethinking-claude-code-best-practices.md) — Claude Code team's December 2026 best-practices guide (vendor)
- [raw/ClaudeDevs-2133677663692947473.md](../raw/ClaudeDevs-2133677663692947473.md) — X post announcing the best-practices guide, with replies (vendor)
- [raw/jonathannen-com-principles-of-loop-engineering.md](../raw/jonathannen-com-principles-of-loop-engineering.md) — nine principles for running loops, with automerge arithmetic and cold reads (builder's article)
- [raw/hkarthik-2133617899084685604.md](../raw/hkarthik-2133617899084685604.md) — builder who approves production PRs without reading them (X post)
- [raw/addyosmani-2134453729986560380.md](../raw/addyosmani-2134453729986560380.md) — proving that a stop hook works, and its limits (X post)
- [raw/omarsar0-2133944381535387959.md](../raw/omarsar0-2133944381535387959.md) — Cambridge and Google paper: tune one agent before adding more (X post and image of the paper's first page)
- [raw/omarsar0-2135028777868730520.md](../raw/omarsar0-2135028777868730520.md) — Salesforce AI Research paper: ownership and stopping rules save tokens (X post and image of the paper's first page)
- [raw/zachlloydtweets-2133970569779638723.md](../raw/zachlloydtweets-2133970569779638723.md) — replies on keeping evals out of the factory's reach, under a forecast by the CEO of Warp, a factory vendor (X post)
- [raw/orca-dev-docs-bots.md](../raw/orca-dev-docs-bots.md) — what an Orca bot is (vendor docs)
- [raw/orca-dev-docs-bots-security.md](../raw/orca-dev-docs-bots-security.md) — bot permissions and enforced limits (vendor docs)
- [raw/youtube-cNn7L4-tmKs.md](../raw/youtube-cNn7L4-tmKs.md) — notes on the Orca CEO's livestream, from a written recap (vendor)
- [raw/claude-dev-blog-solving-code-review-at-anthropic.md](../raw/claude-dev-blog-solving-code-review-at-anthropic.md) — capping review rounds (vendor)
- [raw/claude-dev-blog-how-the-claude-code-team-thinks-about-verification.md](../raw/claude-dev-blog-how-the-claude-code-team-thinks-about-verification.md) — running the product as the main check (vendor)
- [raw/claude-dev-blog-the-work-after-you-open-a-pr.md](../raw/claude-dev-blog-the-work-after-you-open-a-pr.md) — an example verify skill (vendor)
- [raw/bcherny-2136639215517786301.md](../raw/bcherny-2136639215517786301.md) — writing CI checks from past bugs (X post by a vendor employee)
- [raw/news-ycombinator-com-item-50992330.md](../raw/news-ycombinator-com-item-50992330.md) — malicious skills on a public directory (HN thread)
- [raw/JakeMRuth-2138697964323319870.md](../raw/JakeMRuth-2138697964323319870.md) — start with one flow you already repeat (X post)
- [raw/poteto-2137749795133354178.md](../raw/poteto-2137749795133354178.md) — a four-step setup and a review rule from an unreleased project (X post with images)
- [raw/hexudong08-2138545081485590529.md](../raw/hexudong08-2138545081485590529.md) — asking a reviewer for a failing test (X article)
- [raw/andyasprou-2137651080490029127.md](../raw/andyasprou-2137651080490029127.md) — replaying new checks on past pull requests (X post with four pages; vendor)

## Related

- [What Is a Software Factory?](what-is-a-software-factory.md) — definitions and maturity levels behind Step 0
- [Factory Reference Architecture](factory-reference-architecture.md) — the full component model behind Steps 3 to 5
- [Verification and Review](verification-and-review.md) — the gate design behind Step 2
- [Human Attention and Approval Gates](human-attention-and-approval-gates.md) — risk tiers behind Step 4
- [HPMA Runtime Design](hpma-runtime-design.md) — the machinery behind Step 7
- [Criticisms and Open Debates](criticisms-and-open-debates.md) — reasons not to build one at all
- [Agent Readiness: Preparing the Codebase](agent-readiness-preparing-the-codebase.md) — the repository work behind Step 1
- [Multi-Agent Coordination Failure Modes](multi-agent-coordination-failure-modes.md) — what goes wrong once Step 3 adds parallel agents
- [The Outer Loop: Improving the Factory](outer-loop-improving-the-factory.md) — the improvement loop behind Step 5
- [Factory Security and Governance](factory-security-and-governance.md) — the controls behind Step 6
- [HPMA: Highly Persistent Multi-Agent Models](hpma-highly-persistent-multi-agent-models.md) — the concept behind Step 7
- [Entropy, Model Churn and the Bitter Lesson](entropy-model-churn-and-the-bitter-lesson.md) — the rot and rebuilds behind Step 8
- [Case Studies and Implementations](case-studies-and-implementations.md) — the systems these steps are drawn from
- [Economics, Org Change and the Human Role](economics-org-change-and-the-human-role.md) — what a factory costs and how roles change
- [Building an AI Code Review Bot and Reducing AI Slop](ai-code-review-bot-and-slop.md) — the first gate to build in Step 2
- [Persistent Bot Workspaces: Orca and What to Copy](persistent-bot-workspaces-orca.md) — what to copy when Step 7 comes

## Open Questions

- No source measures outcomes (defect rates, lead time) before and after each step, so the ordering rests on practitioner reports, not controlled comparisons.
- Where the human gate sits (Step 4) is contested: StrongDM removes human code review entirely while others require it on every agent PR; see [criticisms-and-open-debates.md](criticisms-and-open-debates.md).
- The WIP caps cited here as numbers range from 1 to 4: Canvas holds to 1 [Source: raw/github-com-svg153-canvas-software-factory-issue-470.md], Mińkowski started at 3 [Source: raw/piotr_minkowski-2125346335046119426.md], Kumar, whose factory had no limit and reached 70 tickets in progress, set a limit of 3 after giving up the factory and going back to using an agent as a tool [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md], and Galfré runs up to 4 [Source: raw/galfrevn-com-articles-agent-swarm.md]. They do not all count the same thing: Mińkowski caps issues, Galfré caps slices of work. The author of "Principles of Loop Engineering" caps open pull requests per loop but does not give the number [Source: raw/jonathannen-com-principles-of-loop-engineering.md]. No source tests what limit is right for a given team size.
