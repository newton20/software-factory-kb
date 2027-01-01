---
title: "Agent Readiness: Preparing the Codebase"
type: wiki
tags: [agent-readiness, codebase, static-analysis, testing, agents-md, decision-log, architecture, maturity-model]
sources:
  - raw/youtube-LJawI1UspTw.md
  - raw/youtube-EbZHAgYglbw.md
  - raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md
  - raw/youtube-7_kbBlaCQ9k.md
  - raw/qodo-ai-blog-software-factory-checklist.md
  - raw/dev-to-hybridtechie-keeping-code-clean-at-ai-speed-3ikf.md
  - raw/dev-to-javz-a-practical-guide-to-engineering-with-ai-agents-442j.md
  - raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md
  - raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md
  - raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md
  - raw/addyosmani-com-blog-software-factories.md
  - raw/firecrawl-dev-blog-ai-software-factory.md
  - raw/reddit-com-r-ai-agents-comments-1ykrhmf-agent-written-code-keeps-doing-.md
  - raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md
  - raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md
  - raw/dev-to-ahmedhassan-eng-who-checks-the-ai-software-factory-293i.md
  - raw/kiro-dev-blog-software-factory-human-attention.md
  - raw/github-com-clickhouse-loom-issue-3498.md
  - raw/github-com-lispmachinelab-lispm-issue-221.md
  - raw/drawsolve-com-blog-building-with-ai.md
  - raw/youtube-tnokpn0xs8c.md
  - raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md
  - raw/poteto-2130046873268334977.md
  - raw/giorgiopiatti-2130941488796193062.md
  - raw/ericzakariasson-2132605256504955043.md
  - raw/marcinperlak-2133181061953712202.md
  - raw/claude-dev-blog-rethinking-claude-code-best-practices.md
  - raw/galfrevn-com-articles-agent-swarm.md
  - raw/addyosmani-2133821323004760171.md
  - raw/jonathannen-com-principles-of-loop-engineering.md
  - raw/news-ycombinator-com-item-50903585.md
  - raw/daniel_mac8-2133698894164791514.md
  - raw/pauliusztin_-2133497938533884308.md
  - raw/paradigm-xyz-writing-swarm-scaling-laws.md
  - raw/addyosmani-2134195032739754184.md
  - raw/news-ycombinator-com-item-50967147.md
  - raw/DunNewtonLiu-2123662682910015582.md
  - raw/github-com-cursor-plugins-pstack-review-skills.md
  - raw/claude-dev-blog-lessons-from-building-claude-code-how-we-use-skills.md
  - raw/claude-dev-blog-the-work-after-you-open-a-pr.md
  - raw/claude-com-resources-articles-agentic-coding-is-straining-ci-heres-how-.md
  - raw/bcherny-2135821781680509089.md
  - raw/claude-dev-blog-how-the-claude-code-team-thinks-about-verification.md
  - raw/0xRajat-2136416615789117623.md
  - raw/HiTw93-2136827637171732903.md
  - raw/0xkvro-2135740702583599275.md
  - raw/addyosmani-2137071457217786299.md
  - raw/bcherny-2136639215517786301.md
  - raw/hboon-2136446863888801935.md
  - raw/Stephan007-2136755093168955855.md
  - raw/trq212-2136923689232855137.md
  - raw/BHolmesDev-2138680056377401591.md
  - raw/jvcktebvy-2137942917784191117.md
  - raw/difflet-2138650257999429910.md
  - raw/KausthubhOS-2137257815341154416.md
  - raw/BHolmesDev-2138010573598032078.md
  - raw/nginitycloud-2137740950126403889.md
  - raw/mamad_dev-2138642103106445705.md
  - raw/hexudong08-2138072647628144883.md
  - raw/reercetin-2138417352601469018.md
source_count: 60
status: draft
last_compiled: 2027-01-01
---

# Agent Readiness: Preparing the Codebase

Before a factory can run unattended, the repository has to be something agents can safely extend. Several sources treat the codebase as both the agent's memory and its strongest control. Agents copy whatever patterns exist [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md] [Source: raw/reddit-com-r-ai-agents-comments-1ykrhmf-agent-written-code-keeps-doing-.md], obey enforced checks more reliably than prose rules [Source: raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md], and need trustworthy tests [Source: raw/youtube-LJawI1UspTw.md] and a runnable app [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md] to prove their work. "Agent readiness" therefore means navigable docs, tests that fail only for real reasons, rules turned into lint and architecture tests, one paved road per pattern, and a decision log that stops settled questions from being reopened [Source: raw/youtube-LJawI1UspTw.md] [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md] [Source: raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md]. At least one vendor, App Vitals, now scores it and runs daily jobs to keep it from decaying [Source: raw/youtube-LJawI1UspTw.md].

## Why readiness comes before the factory

Linear CEO Karri Saarinen says a software factory is largely "also just your codebase": the right tests and the right environment in place, which he thinks "a lot of companies are missing" because their codebase is not set up to support agent work [Source: raw/youtube-EbZHAgYglbw.md]. Lauren Tan's argument is that throughput comes from trust, not from opening more agents: without it, 100 cloud agents produce "a pile of garbage pull requests, regressions, and bugs", and automation on a repository that has not been locked down "amplifies garbage PRs" [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md]. In her livestream she puts it as quality before throughput: do not automate a loop that produces slop [Source: raw/youtube-7_kbBlaCQ9k.md]. The App Vitals hosts, who sell a factory product, say plainly "don't just turn it on"; their first problem was PRs that looked right while the build went red on flaky, agent-written tests [Source: raw/youtube-LJawI1UspTw.md].

Readiness work pays off measurably. Microsoft's dotnet/runtime team (as compiled by Firecrawl's vendor guide) moved agent success from 41.7% to a sustained 71% by adding a `.github/copilot-instructions.md` file and firewall configuration, "a bigger gain than any model upgrade in the same period" [Source: raw/firecrawl-dev-blog-ai-software-factory.md]. Birgitta Böckeler, reviewing OpenAI's harness write-up, notes that increasing trust "required constraining the solution space: specific architectural patterns, enforced boundaries, standardized structures", and that the team spent five months on the harness [Source: raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md].

## The codebase is the agent's memory

Tan treats the repository as memory: agents continue in the style of whatever they have read, so a small workaround "gets copied into a de facto standard within days or weeks." Her rule is "agents love shortcuts, so make the shortcut the correct path" [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md]. In the Dune framework her team built, the import graph makes it impossible for main-process code to land in the renderer, and comments are banned because agents were using them to paper over bugs; the practices behind it are to delete existing tech debt (agents will copy it), leave one paved road per pattern, and have someone act as "the gardener" who pinches off what creeps in [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md].

Practitioners see the same copying. A team's recorded stock counts drifted by about 300 units because agent-written read-modify-write code (read a row, change it, write it back) overwrote another update. Commenters told the team that "agents copy whatever patterns already exist in the codebase", so the fix is structural: expose narrow write functions so "the agent reaches for the function that already exists", and give agents "the exact replacement shape, not just a warning" because "Agents follow patterns better than prohibitions" [Source: raw/reddit-com-r-ai-agents-comments-1ykrhmf-agent-written-code-keeps-doing-.md].

Osmani lists the unglamorous architecture that becomes "a cheap and hard-to-fake safety net": good types and signatures, test seams, a layout where the next reader finds things, short call stacks, tight component boundaries, dependency injection [Source: raw/addyosmani-com-blog-software-factories.md]. A solo developer who kept a four-app monorepo maintainable past 1,430 merged PRs credits "boring" architecture with explicit contracts between apps, and daily immutable Parquet files that make agent debugging easier than mutable database state [Source: raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md]. A game developer makes the simulation deterministic (all gameplay randomness seeded) so "a failing test is a real failure and not 'flaky'", keeps one step function shared by game, tests and tools, and replaces hand-kept lists with one table a test checks [Source: raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md].

### Make the code need less context

A clear codebase also costs less to read. Rajat Gupta argues that the best way to improve a coding agent is "to make your codebase require less context", and lists 67 ways to do it [Source: raw/0xRajat-2136416615789117623.md]. The list is a practitioner's opinion. It gives no measurements, and several people asked which item saved the most without a recorded answer [Source: raw/0xRajat-2136416615789117623.md]. The advice that adds to the rest of this page [Source: raw/0xRajat-2136416615789117623.md]:

- **Measure first.** Track tokens, files opened and tool calls per merged pull request. In failed runs, look for the first wrong file that the agent opened.
- **Remove duplicates of the truth.** Finish half-done migrations, because an agent reads both patterns and may copy the old one. Delete feature flags that have shipped, wrappers that only pass a call through, and files that only re-export other files.
- **Make search work.** Give each thing a name that is unique in the repository, use one word per concept, and write error messages and routes as full strings. An agent cannot search for text that is built at run time.
- **Quiet the commands.** Show the agent only errors, the reason for them and the final result, and write the full log to a file. Keep the exit code, or a failed build can look as if it passed.
- **Prove the saving.** Rerun a small set of real tasks after each cleanup. A cheaper run that fails is not a saving.

Replies dispute two items. Gupta would block agents from reading lockfiles, the files that record exact dependency versions. Tom Swift answers that after a dependency update breaks a build, the lockfile diff is "one of the first things I'd want it to look at". Gupta also suggests a weekly agent that opens pull requests which only delete things, and another reply jokes that this is how someone "accidentally removes their billing webhook" [Source: raw/0xRajat-2136416615789117623.md].

Others report results from their own setups, without a method. Jan Heimann's team halved its CLAUDE.md by moving folder import rules into unit tests. Ivan Medvedev found two helper agents that "ran about 200 steps each and read 93 million tokens in four hours", because an agent rereads its whole context at every step [Source: raw/0xRajat-2136416615789117623.md].

**Compiler analysis.** That is about 400 steps in total, or roughly 230,000 tokens read per step. Shorter helper runs would save tokens even if the code stayed the same [Source: raw/0xRajat-2136416615789117623.md].

## Turn rules into checks

| Prose rule | Enforced version | Source |
|---|---|---|
| "Every route checks the caller" | The 551 architecture tests on the backend include a check that every route asks who is calling before it answers | [hybridtechie](../raw/dev-to-hybridtechie-keeping-code-clean-at-ai-speed-3ikf.md) |
| "Missing data is not zero" | Test fails when a dropped feed yields 0 instead of empty | [1,435-PR monorepo](../raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md) |
| "Don't import main-process code into the renderer" | Import-graph boundary in the framework | [Tan](../raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md) |
| "Keep files small" | Lint fails a file over 3,000 lines or a function over 300 | [game dev](../raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md) |
| "No read-modify-write races" | Suggested by commenters: a grep in CI plus a two-writer concurrency test per hot table | [read-then-write thread](../raw/reddit-com-r-ai-agents-comments-1ykrhmf-agent-written-code-keeps-doing-.md) |

The 1,435-PR developer's rule: "Every time a model slipped on an invariant twice, I deleted the reminder from prompts and wrote a test or schema check instead" [Source: raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md]. A commenter on that thread put the reason bluntly: a line in AGENTS.md "does not catch a delay that comes back as 0... the glossary never runs" [Source: raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md]. AccuMate: "A rule in a document is a hope. A rule in a test is a check"; when a new rule breaks existing code, current offenders go on a frozen exception list and a companion test fails on any entry that no longer breaks the rule, so the list "can only shrink" [Source: raw/dev-to-hybridtechie-keeping-code-clean-at-ai-speed-3ikf.md]. Tan's first reaction to tech debt is a lint rule, to "Stop the bleeding first" and let agents clean up later; in the livestream she adds that deterministic checks cost no tokens and cannot be forgotten the way a rule or skill can [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md] [Source: raw/youtube-7_kbBlaCQ9k.md].

Addy Osmani calls the habit "shift left": when you catch an agent's error, fix it, then move the check to the earliest point where the error could have been caught. In Osmani's example, an agent adds an endpoint and forgets the permission check. A test that fails for any endpoint without one catches the next case before review. A type or a lint rule is better still, because the agent sees the mistake as soon as it runs the type checker or linter. "A line in CLAUDE.md is a request. A failing build is a check." Osmani also asks the agent to show that the new check fails without the fix, because a check counts only once you have seen it fail. The file then keeps only what no check can cover, and a line goes once a check replaces it [Source: raw/addyosmani-2137071457217786299.md]. [Verification and Review](verification-and-review.md) lists ways that a check can look right and still be weak.

The replies set limits. All are opinions or the commenters' own experience [Source: raw/addyosmani-2137071457217786299.md]:

- **Wait for a repeat.** Sandi Slonjšak would add a check only for mistakes that had to be corrected twice. With a rule for every mistake, "you end up with 400 of them and nobody knows why half of them exist".
- **Keep the check fast.** Marcus Soller: "A 20-minute suite nobody runs locally is shift-left on paper."
- **Plan for old code.** Justin Münch points out that a new check can fail on code the agent never touched. A frozen exception list, as at AccuMate, is one answer.
- **Make the default safe.** Rajesh Mozumder suggests keeping each new endpoint locked until someone opens it, so that a forgotten check "can't leak anything".

The same idea can be run over a project's whole bug history, as Boris Cherny did with Claude Code [Source: raw/bcherny-2136639215517786301.md]. [The Outer Loop](outer-loop-improving-the-factory.md) has the reported results and their limits.

Qodo's checklist (vendor) asks which three review comments a team repeats every week and why they are not rules yet; a commenter warns that an agent can turn a test green through a dependency the architecture forbids, so boundaries belong in CI and the rest is "prompt hope." The catch: "An agent cannot respect a boundary nobody wrote down," and most boundaries live in a few senior engineers' heads [Source: raw/qodo-ai-blog-software-factory-checklist.md]. Ahmed Hassan adds a discipline for the rules that remain prose: each of his 47 rules carries a "Prevents" line naming the incident behind it, because "A rule without its story gets argued away" [Source: raw/dev-to-ahmedhassan-eng-who-checks-the-ai-software-factory-293i.md].

Lauren Tan's list of techniques, posted as a substitute for the word "factory", is the fullest version of this idea in the KB. Most of them "push agent judgment into determinism", which she says makes results more predictable and saves tokens "as your codebase governs itself", without locking you into a vendor's products [Source: raw/poteto-2130046873268334977.md]. Her seven layers:

1. **Codebase shape:** type systems that make illegal states unrepresentable, deep modules with clear boundaries, codemods that edit the syntax tree, and deleting dead code and legacy APIs "so agents can't copy the wrong pattern".
2. **Static analysis:** type checking, custom lint rules, architecture and import-boundary checks, dead-code detection.
3. **Testing:** integration and end-to-end tests ("less unit tests"), snapshot and golden tests, property-based, model-based and differential testing, and mutation testing to check that the tests would catch a bug.
4. **Formal methods:** TLA+, Lean or Coq, SMT solvers such as Z3, design by contract.
5. **Runtime:** assertions and invariants, deterministic simulation testing, record and replay, tracing, feature flags, canary releases.
6. **The feedback loop:** CI gates, hermetic builds, sandboxes, fast test loops and evals.
7. **Agent judgment:** rules, skills, prompts and code review "only for things no tool above can decide", and these "need to be eval-ed" [Source: raw/poteto-2130046873268334977.md].

In replies she added statecharts and state machines to the list, and said her team has started writing TLA+ and Lean specs for parts of its code: they are "still difficult to keep them in sync with the actual code" but have helped find and fix distributed-system bugs [Source: raw/poteto-2130046873268334977.md].

A small test points the same way. Giorgio Piatti reports that with a verbose testing doc, "6 of 6 trials skipped unit tests"; with "8 lint rules + 6 ci checks instead, all 3 models ... scored higher" (Gemini 4 Neon, Grok 4.7 and Opus 5.5): "a longer testing doc meant fewer tests". It is one post with no published method, so treat it as an anecdote [Source: raw/giorgiopiatti-2130941488796193062.md]. Xudong reports another small test, on rules of the form "before doing Y, read X". Written as plain instructions, "Sonnet followed it 0 times out of 5"; as a hook that blocks the edit until it is done, "4 out of 4" [Source: raw/HiTw93-2136827637171732903.md].

Two published prompts turn this ranking into an audit an agent can run. Eric Zakariasson's asks an agent to push guidance as high as it can go in an "Inverted Pyramid of Constraints": codebase architecture and APIs, then types, linters and CI, then agent rules and skills, then human review comments, because "mechanical constraints beat repeated review comments" [Source: raw/ericzakariasson-2132605256504955043.md]. Marcin Perlak tried a looser question first and found that the code already handled two of the agent's suggestions. The rewritten prompt demands evidence: "No cost, no recommendation", "Try to prove yourself wrong", at most five items, and an empty list counts as "a good result" [Source: raw/marcinperlak-2133181061953712202.md]. Neither post reports results from running the audit at scale.

Anthropic's guide draws the same line by consequence: "if Claude gets this wrong once, can you take it back?" If not, the rule "should be a deny rule, a hook or a CI check" [Source: raw/claude-dev-blog-rethinking-claude-code-best-practices.md]. The message matters as well as the block. Galfré's hook stops `--no-verify` and tells the agent what to run instead, because "Command blocked" alone "leaves the agent looking for another way around it" [Source: raw/galfrevn-com-articles-agent-swarm.md].

A written recap of Tan's November 2026 talk adds examples. In Cursor's app, timers used as quick fixes grew to 183, with comments defending them, and later agents copied the pattern. In the newer Grok Bot codebase, features live in one folder each, with strict import bans. `useEffect` is banned in product code. About 99% of comments are banned too. Lint messages tell the agent to fix the root cause [Source: raw/DunNewtonLiu-2123662682910015582.md].

pstack's `correct` skill makes the habit repeatable: "A class counts once it has happened twice." Each class of mistake then goes to the highest level that can stop it, and every new check must fail on a real past mistake before it is trusted. If the bad pattern is already common, the check fails only when a change adds more [Source: raw/github-com-cursor-plugins-pstack-review-skills.md]. [Building an AI Code Review Bot and Reducing AI Slop](ai-code-review-bot-and-slop.md) applies this to review findings.

Newer reports point the same way. None is a large study:

- rae1101x says that "rules in markdown broke 5 to 11 times in 258 checks, rules as code broke 0" [Source: raw/BHolmesDev-2138680056377401591.md].
- In Jvck's 72 runs, agents followed the rules 92.9% of the time from one flat file, 98.0% when each stage had its own file, and 100% with a fixed check between stages. Jvck calls this "a small signal" from a test that was too easy [Source: raw/jvcktebvy-2137942917784191117.md].
- After a large cleanup, difflet writes: "Mechanical rules only held when moved into code" [Source: raw/difflet-2138650257999429910.md].

A check can also be wrong. Replay a new one on past pull requests before it can block, as described in [The Outer Loop](outer-loop-improving-the-factory.md).

The t3code repository is a compact example of the whole approach. By kausthubh's account [Source: raw/KausthubhOS-2137257815341154416.md]:

- `CLAUDE.md` is one line that points to `AGENTS.md`, so every agent gets the same rules.
- There are 40 custom lint rules, many aimed at agent habits, and CI fails when the agent's prompts and tool lists grow.
- The source of a key library sits in the repository, so agents read the real library and never edit it.
- Tests use a free fake model that replays answers. A real model runs only when it is needed.
- Each new worktree starts with a read-only copy of real data, not an empty database.
- No document lists the features, because "agents can read the code".

## Tests and a runnable app

App Vitals calls test readiness the first big step: an agent researches the codebase, designs the ideal test layers from scratch (unit, integration, end-to-end, smoke), then reconciles with what exists and decides what to keep, drop and add. On an established repository the first plan can take "several hours of reviewing" (the hosts' example: a proposed move from Maven to Gradle is a change a person should turn down), after which the job runs nightly to hold a 90% coverage bar [Source: raw/youtube-LJawI1UspTw.md]. Coverage alone can mislead. At Orbi, an audit by three read-only Codex sessions flagged 34% of 5,087 tests as asserting implementation details (29% without one shared-helper pattern), which its author treats as a rough size. The author partly blames an AGENTS.md that stated a principle; it now lists forbidden test forms by name, which the agent "followed... far more literally than a principle" [Source: raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md]. See [Verification and Review](verification-and-review.md).

Agents also need to run the product. Paul Iusztin's QA agent needs "one command that starts the whole stack reproducibly", feedback loops at several cost levels (lint, unit, integration, end-to-end), and he finds that "When the loop keeps failing, the root cause is almost always missing plumbing, not the agents" [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md]. App Vitals added per-branch preview environments so a change can be checked before merge [Source: raw/youtube-LJawI1UspTw.md]. Claude Code comes with a skill that teaches its run and verify skills how to build and launch a project [Source: raw/addyosmani-2134195032739754184.md; image 2134195032739754184_0.jpg]. One commenter says most failures in agent-run end-to-end tests come from the agent guessing how to start the app: "wrong port, missing env, stale build" [Source: raw/addyosmani-2134195032739754184.md]. [Verification and Review](verification-and-review.md) covers what such a run should check.

Anthropic gives those steps the most weight. Its skills post says verification skills "have had the most measurable impact on Claude’s output quality internally" and that it can be worth an engineer's week to make them excellent. It gives no figures [Source: raw/claude-dev-blog-lessons-from-building-claude-code-how-we-use-skills.md]. The recipe is a skill called `verify`, stored as close to the code as you can [Source: raw/claude-dev-blog-how-the-claude-code-team-thinks-about-verification.md], that starts the app, waits until it is healthy, exercises the changed flow and reports what it saw [Source: raw/claude-dev-blog-the-work-after-you-open-a-pr.md]. Fix anything flaky in it first: "People ignore verification they don't trust" [Source: raw/claude-dev-blog-the-work-after-you-open-a-pr.md]. A commenter on Boris Cherny's thread adds a condition: the step must read the real object, "not the agent's summary of it", after a sub-agent reported a draft as updated while the file was unchanged [Source: raw/bcherny-2135821781680509089.md].

Osmani's version for agents: unwritten knowledge does not count, since "a rule that only exists in someone's head is basically non-existent", so each thing you would have checked by hand should become a test case [Source: raw/addyosmani-2133821323004760171.md]. Build time is part of readiness too. Pyn cut its CI from ten minutes to ninety seconds over a few weeks, about a third of it by having the agent list the checks it already ran in a git trailer; main still runs them all [Source: raw/jonathannen-com-principles-of-loop-engineering.md]. A Hacker News commenter at the other end waits an hour for end-to-end tests and finds that pull requests take "forever" to merge [Source: raw/news-ycombinator-com-item-50903585.md]. Anthropic runs only the tests that matter for each change, chosen by fixed rules from past results and package relevance. Its reason goes beyond cost: people can tell which failures do not apply to them, while agents need a specific set of valid tests [Source: raw/claude-com-resources-articles-agentic-coding-is-straining-ci-heres-how-.md].

Slow checks can put people off using agents at all. Ben Holmes of Warp, a vendor, says that cutting a test run from 102 seconds to 17.5 "made the difference for whether they'd use agents at all" for the design team [Source: raw/BHolmesDev-2138010573598032078.md]. [Verification and Review](verification-and-review.md) covers how the time was cut and what replies object to.

## Context files: short maps, glossaries and decision logs

The consensus is a short always-read file that points elsewhere. OpenAI's Codex team runs about a million lines with an AGENTS.md of roughly 100 lines that "serves primarily as a map" [Source: raw/firecrawl-dev-blog-ai-software-factory.md]. App Vitals keeps each doc under 200 lines, links from CLAUDE.md to deeper docs and then to code ("progressive discovery"), and follows "if you can find it in the code, don't write it in the docs" [Source: raw/youtube-LJawI1UspTw.md]. The 1,435-PR monorepo keeps AGENTS.md at about 5.7 KB (commands, hard boundaries, scope recovery) and adds a GLOSSARY.md because agents "love inventing synonyms" [Source: raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md]. The game developer's always-read file grew to about 40,000 tokens before he split decisions and lessons into an indexed folder; he also warns that "only you make rules", since an agent saving its own rules turns one choice into a sweeping preference [Source: raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md].

Decision logs with rejections recur. The game developer says that the decision log, rejections included, is "the one that saves me the most time": without it, every new session suggests rejected ideas again (the post's made-up example is an auto-play button) [Source: raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md]. A commenter on the monorepo thread, who builds and links to an open-source tool for this, keeps "one record per decision" (decided, rejected and why, what next) because an agent re-reading an old spec "never learns that X was tried and dropped" [Source: raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md]. Julien Avezou, whose article promotes the author's own guide with templates for these files, recommends AGENTS.md, a CONTEXT.md for product and domain, and Architectural Decision Records (ADRs), which Avezou calls "retrievable engineering judgment", plus a check: ask the agent which domain owns a behavior, what the entry points and tests are, which dependencies cross the boundary, and which files should stay untouched. If the agent struggles, find out why. Avezou suggests that documentation may be missing or names may be inconsistent [Source: raw/dev-to-javz-a-practical-guide-to-engineering-with-ai-agents-442j.md]. In 139 hand-picked Hacker News threads, a ClickHouse Loom issue counted 48 people under the theme "Decisions kept and not reopened" [Source: raw/github-com-clickhouse-loom-issue-3498.md]. The agent can help to fill the log. Thariq Shihipar of the Claude Code team has it list the taste and design decisions that the request did not cover, each with the other options it considered. Replies suggest saving both the approved and the rejected ones for the next session. Ian Ballard adds why this matters when changing models: the new one "has no idea why we ruled everything else out" [Source: raw/trq212-2136923689232855137.md]. See [Human Attention and Approval Gates](human-attention-and-approval-gates.md).

Where plans should live is not settled. A ClickHouse Loom issue read 139 Hacker News threads that its author picked by hand, and kept only the needs that fit Loom's own use cases. The largest theme is "Specs, plans and intent kept with the code", raised by 122 commenters across 51 threads. The count also covers spec drift and stale inputs, so it does not show that all 122 want plans stored in git [Source: raw/github-com-clickhouse-loom-issue-3498.md]. The 1,435-PR developer moved roadmaps and handoffs out of git into Notion over MCP (Model Context Protocol) because "agents burned context reading stale docs and contradicted older decisions" [Source: raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md]. The developer still keeps hard boundaries in AGENTS.md, and a commenter on that thread advises keeping boundaries and naming rules in the repository [Source: raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md].

Context files are shrinking. Anthropic's December guide says CLAUDE.md "should really only include the things that Claude cannot see from your code", and tells readers to drop folder descriptions, all-capitals IMPORTANT and MUST ("Claude applies those too widely") and fixes for old mistakes. For each rule that stays, say why. Its `/doctor prompt-audit` command checks the file against the current model and is worth rerunning "whenever you move to a new model" [Source: raw/claude-dev-blog-rethinking-claude-code-best-practices.md]. A third-party skill pack built on the guide applies the same cuts to other harnesses [Source: raw/daniel_mac8-2133698894164791514.md]. Tw93 would delete 20% to 30% of all rules and skills every few months [Source: raw/HiTw93-2136827637171732903.md]; [Entropy, Model Churn and the Bitter Lesson](entropy-model-churn-and-the-bitter-lesson.md) covers how to choose what goes. It also describes a cut that went wrong: Hwee-Boon Yar removed rules that were also written in a skill, and an agent stopped following one of them the next day [Source: raw/hboon-2136446863888801935.md].

Two cleanups from late December show what shrinking can gain and lose:

- **Reza Rezvani** worked on a test copy, moved old release notes out of its `CLAUDE.md` and cut the file from 916 lines to 264. Codex gave 36 right answers out of 36 across three versions of the file. With the short one, though, all three sessions searched the archive for a rule about releases, so Rezvani chose to put that one line back [Source: raw/nginitycloud-2137740950126403889.md]. Rezvani's question for each paragraph is "Would I reject a pull request today because of something written in that paragraph?" [Source: raw/nginitycloud-2137740950126403889.md].
- **difflet** went from 44 active skills to 13, and from 42.6 KB of fixed context to 20.9 KB. The first fault on the list was an old rule left beside its replacement: "Both lines loaded together and the model flipped a coin every turn" [Source: raw/difflet-2138650257999429910.md]. difflet reports better behavior but no test.

What does this text cost? mamad_dev measured what four agents send before any work, in an empty project. The total ran from 6,851 tokens for OpenCode to 12,434 for Claude Code. A 200-line rules file added about 5,800 in each. Ten skills added only 261 to 1,117, because the agents send a short list. One tool server with 25 tools added between 16 and 5,554, depending on the agent [Source: raw/mamad_dev-2138642103106445705.md].

A long skill list has a hidden cost. Xudong's Claude Code session listed 162 skills, and 119 of them showed a name and no description. Claude Code had dropped about 100 of the descriptions to fit its budget, "with no warning on screen". In an earlier test on a shorter list, Opus 5.5 chose the right skill for all 23 requests with descriptions, and for 18 or 19 with names only [Source: raw/hexudong08-2138072647628144883.md].

Teams that use more than one tool can end up with two rule files that disagree. kvro's fix is to keep the rules in AGENTS.md and leave a single line in CLAUDE.md that imports it. By kvro's account, Claude Code has read AGENTS.md by itself only since version 2.1.277, and only when there is no CLAUDE.md in the folder or above it [Source: raw/0xkvro-2135740702583599275.md]. In a reply that promotes a memory product, Christian Buckner says an audit of 76 top GitHub repositories found AGENTS.md in 71, and that "9 of 10 teams hand-maintaining both" files had let them drift apart. Buckner also warns that imports load everything on the first turn, which pushed 27.6% of the repositories past 200 lines [Source: raw/0xkvro-2135740702583599275.md].

What is left is intent that the code cannot show. Boris Cherny is experimenting with three files in each repository, `docs/PRODUCT.md`, `docs/DESIGN.md` and `docs/SECURITY.md`, and finds threat models "especially useful": without them, "Claude can assume the worst and be overly conservative" [Source: raw/bcherny-2135821781680509089.md]. Inside a skill, Anthropic calls the list of known traps ("gotchas") the "highest-signal content". The description should say when to use the skill, because the agent picks skills by reading descriptions [Source: raw/claude-dev-blog-lessons-from-building-claude-code-how-we-use-skills.md].

> CONTRADICTION: Vendors and practitioners here recommend skills and instruction files, but two earlier tests found no gain. In the part of Paul Iusztin's 90-trial benchmark that compared setups (one app built from a spec, three trials per combination), "Adding skills, MCP servers, and docs brought no measurable gain", with a few exceptions [Source: raw/pauliusztin_-2133497938533884308.md], and in Paradigm's controlled runs a skill of research heuristics "had no impact on the performance of the agent" [Source: raw/paradigm-xyz-writing-swarm-scaling-laws.md]. Iusztin adds that researchers at ETH Zurich and LogicStar.ai found the same for AGENTS.md-style files; that study is not in this KB. Both tests covered one narrow kind of task, and neither tested project-specific facts that the agent could not find in the code. Anthropic says verification skills helped it most [Source: raw/claude-dev-blog-lessons-from-building-claude-code-how-we-use-skills.md], but publishes no numbers. The claims may both be true, since those skills hold project-specific steps.

A third test is more negative, with exceptions. RELAI, which sells agent evaluation tools, tried six popular skills on 15 real bugs. As Recep Emre Erçetin reports it, 18 of the 24 pairings of skill and agent setup gave fewer fixes ready to merge than no skill. The same skill went up with one agent and down with another: with Ponytail, Codex rose from 20 to 24 of 45 attempts, and Claude Code with Opus fell from 20 to 17 [Source: raw/reercetin-2138417352601469018.md]. Erçetin says that these differences are not statistically established. Erçetin's explanation is that "A valuable skill contributes something the agent is actually missing", such as where a project keeps its refund logic and which tests protect it [Source: raw/reercetin-2138417352601469018.md].

**Compiler analysis.** Most of Iusztin's 90 trials did not test skills or docs. Four setups on two stacks with three trials each make 24. Ten feature and bug tasks on two stacks with three trials each make 60, all on the bare setup. That leaves 6, which would fit the software factory runs, but the article does not say so [Source: raw/pauliusztin_-2133497938533884308.md].

### Code graphs: an index the agent can query

A code graph is an index of a repository's symbols, call paths and dependencies. The agent queries it instead of opening file after file. In December 2026 Google published SpannerCG, which builds such a graph in its Spanner database and is presented as a way to cut token costs. This knowledge base holds only the Hacker News thread about it, not Google's post, so no savings figure is given here [Source: raw/news-ycombinator-com-item-50967147.md].

The thread was mostly skeptical [Source: raw/news-ycombinator-com-item-50967147.md]:

- **The idea is not new.** Commenters traced it to Sourcegraph's code search and to codegraph, a local tool built on SQLite. An employee of Sourcegraph, a vendor in this field, welcomed Google's use of SCIP, an open format for code indexes that began there.
- **It may not need a cloud database.** siliconc0w found a SQLite backend in the repository, had a model make a fork that uses it, and reports that "Even a big project only has a 15Mb index".
- **The benefit is disputed.** unitedfirmware tried several such tools, saw no better outcomes, and is going back to "the least amount of tooling possible". bythreads, citing benchmarks at a very large company, says token use falls only "if individual line numbers are linked to domain areas". Neither shares data.
- **The index can go stale.** Nezhinsky suggests a test: leave the graph at the last commit, add an uncommitted call to a function, then ask the agent to change that function everywhere.

> CONTRADICTION: The thread's title calls SpannerCG an open-source tool. smcleod says "It's not really open source - that's just a client to connect to their closed service", while siliconc0w points to the SQLite backend in the published code [Source: raw/news-ycombinator-com-item-50967147.md].

## Readiness checklists and scores

| Checklist | Items | Source type |
|---|---|---|
| App Vitals agent readiness levels | 1 "find its way" (docs); 2 builds and tests run locally; 3 "the floor" (agent opens PR, CI catches, agent fixes); 4 "fast and enforced" (merge blocked under 90% coverage or with a critical Common Vulnerabilities and Exposures (CVE) entry); 5 self-healing (agent fixes from production errors) | Vendor podcast [Source: raw/youtube-LJawI1UspTw.md] |
| Tan's checklist (as summarized on X) | Deterministic code shape, static analysis, strong test coverage, formal methods, runtime verification | Research dump [Source: raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md] |
| Qodo's factory questions | One class of change first; never-touch list enforced outside the model; context a senior reviewer would have; repeated review comments as rules; safe failure at 3am | Vendor blog [Source: raw/qodo-ai-blog-software-factory-checklist.md] |
| Böckeler's "what's your harness today?" | Pre-commit hook contents, custom linters, architectural constraints, structural tests such as ArchUnit | Thoughtworks memo [Source: raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md] |

App Vitals' score comes from seven daily jobs (docs, test readiness, an "entropy patrol" for cleanup, security, environment, error patrol and one the captions render as "duplication"); the jobs only create tasks, and a coding agent does the fixes through the normal pipeline. The hosts admit that days after adding the score "none of our repos are actually at level three yet" [Source: raw/youtube-LJawI1UspTw.md]. Formal methods are at an early stage. A blog summary of Tan's September talk calls them "still hard and still an open problem" and says she had not used them [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md]. By December her team had started writing TLA+ and Lean specs for parts of its code (see [Turn rules into checks](#turn-rules-into-checks)) [Source: raw/poteto-2130046873268334977.md]. The lispm HPMA runtime shows readiness rules written as project invariants: under 1,000 lines per file, under 80 per function body, zero compiler warnings and a layer-boundary check that must pass [Source: raw/github-com-lispmachinelab-lispm-issue-221.md].

## Keeping it ready

Readiness decays without upkeep. OpenAI's harness includes "garbage collection" agents that periodically look for documentation drift and constraint violations [Source: raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md]; before automating that, the team spent every Friday "cleaning up 'AI slop'" [Source: raw/firecrawl-dev-blog-ai-software-factory.md]. Osmani cites Dex Horthy's nightly job that fixes exactly one anti-pattern and opens one small PR [Source: raw/addyosmani-com-blog-software-factories.md]; Saarinen's example is an automation that removes stale feature flags and tells the owner [Source: raw/youtube-EbZHAgYglbw.md]. AccuMate turns every escaped bug into a check placed as early as possible [Source: raw/dev-to-hybridtechie-keeping-code-clean-at-ai-speed-3ikf.md].

Large legacy repositories are the hard case. Böckeler doubts retrofitting a harness onto non-standardized code is always worthwhile, comparing it to running a static analyzer for the first time "and then drowning in alerts" [Source: raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md]; Kiro says a factory on a large existing repository "starts cold" and needs a durable representation of the codebase beyond skills and memory [Source: raw/kiro-dev-blog-software-factory-human-attention.md]. DORA's 2026 modeling, as cited in Firecrawl's vendor guide, puts gains at 35% to 40% on simple tasks and often under 10% on legacy code [Source: raw/firecrawl-dev-blog-ai-software-factory.md].

> CONTRADICTION: Tan locks the repository down "to the point where it's almost impossible to write bad code" [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md], while Florian Buetow found that harness guardrails "became just a blocker in many cases" and that some frontier models "work much better" on a looser leash. Buetow does not reject constraints: hard guardrails are "not going to go away", they still help cheaper models, and quality probably deteriorates when rules are not enforced [Source: raw/youtube-tnokpn0xs8c.md]. James Stryker sides with Tan on coding agents: "without rigid constraints the agents will build similar functions in multiple places". The 89-step pipeline that new models made partly obsolete was part of Stryker's product, not a set of repository rules [Source: raw/drawsolve-com-blog-building-with-ai.md].

## Sources

- [raw/youtube-LJawI1UspTw.md](../raw/youtube-LJawI1UspTw.md) — App Vitals agent readiness: test readiness, docs rules, five levels, daily jobs (vendor, transcript)
- [raw/youtube-EbZHAgYglbw.md](../raw/youtube-EbZHAgYglbw.md) — Linear CEO: the factory is also the codebase; feature-flag cleanup (transcript)
- [raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md](../raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md) — codebase as memory, Dune, lint first, verification skill structure
- [raw/youtube-7_kbBlaCQ9k.md](../raw/youtube-7_kbBlaCQ9k.md) — Tan livestream: quality before throughput, determinism is token-efficient (transcript)
- [raw/qodo-ai-blog-software-factory-checklist.md](../raw/qodo-ai-blog-software-factory-checklist.md) — repeated comments as rules, boundaries in CI, "prompt hope" (vendor)
- [raw/dev-to-hybridtechie-keeping-code-clean-at-ai-speed-3ikf.md](../raw/dev-to-hybridtechie-keeping-code-clean-at-ai-speed-3ikf.md) — 551 architecture tests, frozen exception ratchet
- [raw/dev-to-javz-a-practical-guide-to-engineering-with-ai-agents-442j.md](../raw/dev-to-javz-a-practical-guide-to-engineering-with-ai-agents-442j.md) — AI-ready repository practices, ADRs, navigation check; promotes the author's own guide
- [raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md](../raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md) — 1,435-PR monorepo: tiny AGENTS.md, glossary, invariants as tests, decision records; the commenter on decision records links their own tool (forum)
- [raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md](../raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md) — game dev guide: rejected-ideas log, determinism, lint limits (forum)
- [raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md](../raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md) — constraining the solution space, garbage collection, legacy retrofit doubts
- [raw/addyosmani-com-blog-software-factories.md](../raw/addyosmani-com-blog-software-factories.md) — ordinary architecture as safety net, nightly anti-pattern job
- [raw/firecrawl-dev-blog-ai-software-factory.md](../raw/firecrawl-dev-blog-ai-software-factory.md) — dotnet/runtime 41.7% to 71%, 100-line AGENTS.md, DORA's legacy-code estimate (vendor guide)
- [raw/reddit-com-r-ai-agents-comments-1ykrhmf-agent-written-code-keeps-doing-.md](../raw/reddit-com-r-ai-agents-comments-1ykrhmf-agent-written-code-keeps-doing-.md) — agents copy existing patterns; make the unsafe shape hard to write (forum)
- [raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md](../raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md) — concrete AGENTS.md lists beat principles (forum)
- [raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md](../raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md) — one-command stack, layered feedback loops, missing plumbing
- [raw/dev-to-ahmedhassan-eng-who-checks-the-ai-software-factory-293i.md](../raw/dev-to-ahmedhassan-eng-who-checks-the-ai-software-factory-293i.md) — rules that name what they prevent
- [raw/kiro-dev-blog-software-factory-human-attention.md](../raw/kiro-dev-blog-software-factory-human-attention.md) — factories start cold on large repositories (vendor engineering blog)
- [raw/github-com-clickhouse-loom-issue-3498.md](../raw/github-com-clickhouse-loom-issue-3498.md) — HN demand for specs with code and decisions not reopened
- [raw/github-com-lispmachinelab-lispm-issue-221.md](../raw/github-com-lispmachinelab-lispm-issue-221.md) — size and boundary invariants in an HPMA runtime
- [raw/drawsolve-com-blog-building-with-ai.md](../raw/drawsolve-com-blog-building-with-ai.md) — rigid constraints for coding agents; the product's own pipeline partly made obsolete by new models
- [raw/youtube-tnokpn0xs8c.md](../raw/youtube-tnokpn0xs8c.md) — guardrails as blockers, and why hard ones stay (transcript)
- [raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md](../raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md) — research dump: X summary of Tan's readiness checklist
- [raw/poteto-2130046873268334977.md](../raw/poteto-2130046873268334977.md) — Lauren Tan's seven layers of checks (X post)
- [raw/giorgiopiatti-2130941488796193062.md](../raw/giorgiopiatti-2130941488796193062.md) — verbose testing doc vs lint rules and CI checks (X post)
- [raw/ericzakariasson-2132605256504955043.md](../raw/ericzakariasson-2132605256504955043.md) — repository audit prompt: the inverted pyramid of constraints (X post)
- [raw/marcinperlak-2133181061953712202.md](../raw/marcinperlak-2133181061953712202.md) — audit prompt that demands evidence of cost (X post)
- [raw/claude-dev-blog-rethinking-claude-code-best-practices.md](../raw/claude-dev-blog-rethinking-claude-code-best-practices.md) — Claude Code team's December 2026 best-practices guide (vendor)
- [raw/galfrevn-com-articles-agent-swarm.md](../raw/galfrevn-com-articles-agent-swarm.md) — model ladder, cross-provider review, spending cap and report format (builder's article)
- [raw/addyosmani-2133821323004760171.md](../raw/addyosmani-2133821323004760171.md) — testing for coding agents (X article)
- [raw/jonathannen-com-principles-of-loop-engineering.md](../raw/jonathannen-com-principles-of-loop-engineering.md) — nine principles for running loops, with automerge arithmetic and cold reads (builder's article)
- [raw/news-ycombinator-com-item-50903585.md](../raw/news-ycombinator-com-item-50903585.md) — HN thread on loop engineering: critics, testing practice and a factory builder's account
- [raw/daniel_mac8-2133698894164791514.md](../raw/daniel_mac8-2133698894164791514.md) — harness engineering as subtraction; promotes a skill pack (X post)
- [raw/pauliusztin_-2133497938533884308.md](../raw/pauliusztin_-2133497938533884308.md) — 90 trials around one app: setups compared on a from-scratch build, then features and bug fixes on the bare setup only (X article)
- [raw/paradigm-xyz-writing-swarm-scaling-laws.md](../raw/paradigm-xyz-writing-swarm-scaling-laws.md) — relay and swarm experiments, over $75,000 of runs (Paradigm)
- [raw/addyosmani-2134195032739754184.md](../raw/addyosmani-2134195032739754184.md) — a skill that teaches Claude Code how to build and launch the app; some replies promote products (X post)
- [raw/news-ycombinator-com-item-50967147.md](../raw/news-ycombinator-com-item-50967147.md) — HN thread on Google's SpannerCG code graph, a vendor release; includes a Sourcegraph employee
- [raw/DunNewtonLiu-2123662682910015582.md](../raw/DunNewtonLiu-2123662682910015582.md) — written recap of Lauren Tan's November 2026 talk (not a transcript)
- [raw/github-com-cursor-plugins-pstack-review-skills.md](../raw/github-com-cursor-plugins-pstack-review-skills.md) — pstack skills for review, evidence, corrections and landing (MIT)
- [raw/claude-dev-blog-lessons-from-building-claude-code-how-we-use-skills.md](../raw/claude-dev-blog-lessons-from-building-claude-code-how-we-use-skills.md) — lessons from hundreds of internal skills (vendor)
- [raw/claude-dev-blog-the-work-after-you-open-a-pr.md](../raw/claude-dev-blog-the-work-after-you-open-a-pr.md) — an example verify skill (vendor)
- [raw/claude-com-resources-articles-agentic-coding-is-straining-ci-heres-how-.md](../raw/claude-com-resources-articles-agentic-coding-is-straining-ci-heres-how-.md) — why Anthropic selects tests per change (vendor)
- [raw/bcherny-2135821781680509089.md](../raw/bcherny-2135821781680509089.md) — Boris Cherny's principle documents, and a reply on checking the real object
- [raw/claude-dev-blog-how-the-claude-code-team-thinks-about-verification.md](../raw/claude-dev-blog-how-the-claude-code-team-thinks-about-verification.md) — where to keep a verify skill (vendor)
- [raw/0xRajat-2136416615789117623.md](../raw/0xRajat-2136416615789117623.md) — 67 ways to make a codebase need less context, with objections in replies (X post, opinion)
- [raw/HiTw93-2136827637171732903.md](../raw/HiTw93-2136827637171732903.md) — pruning rules on a schedule, and a reply comparing an instruction with a hook; points users of the Waza tool to an update (X post)
- [raw/0xkvro-2135740702583599275.md](../raw/0xkvro-2135740702583599275.md) — one rule file for several tools, and a reply on files that drift; some replies promote products (X article)
- [raw/addyosmani-2137071457217786299.md](../raw/addyosmani-2137071457217786299.md) — moving each caught error into an earlier check, with limits in replies; some replies promote products (X post)
- [raw/bcherny-2136639215517786301.md](../raw/bcherny-2136639215517786301.md) — turning past bugs into CI checks at Claude Code (X post by a vendor employee)
- [raw/hboon-2136446863888801935.md](../raw/hboon-2136446863888801935.md) — a rule lost when AGENTS.md was trimmed; some replies promote products (X post)
- [raw/Stephan007-2136755093168955855.md](../raw/Stephan007-2136755093168955855.md) — a Lean model that no longer matched the code; promotes the author's own repository (X post)
- [raw/trq212-2136923689232855137.md](../raw/trq212-2136923689232855137.md) — an agent's own list of choices as material for a decision log (X post by a vendor employee)
- [raw/BHolmesDev-2138680056377401591.md](../raw/BHolmesDev-2138680056377401591.md) — a reply's count of broken rules in Markdown and in code (X article by a vendor employee, with replies)
- [raw/jvcktebvy-2137942917784191117.md](../raw/jvcktebvy-2137942917784191117.md) — rule-following from one file, scoped files and a check, in a test the author calls too easy (X article)
- [raw/difflet-2138650257999429910.md](../raw/difflet-2138650257999429910.md) — an instruction cleanup: 44 skills to 13, and what had gone wrong (X post with images)
- [raw/KausthubhOS-2137257815341154416.md](../raw/KausthubhOS-2137257815341154416.md) — nine things the t3code repository does for agents (X post)
- [raw/BHolmesDev-2138010573598032078.md](../raw/BHolmesDev-2138010573598032078.md) — faster tests decide whether a team uses agents (X article by a vendor employee)
- [raw/nginitycloud-2137740950126403889.md](../raw/nginitycloud-2137740950126403889.md) — 652 lines moved out of a CLAUDE.md in a test copy, and one put back (X article)
- [raw/mamad_dev-2138642103106445705.md](../raw/mamad_dev-2138642103106445705.md) — how many tokens four agents send before any work (X post)
- [raw/hexudong08-2138072647628144883.md](../raw/hexudong08-2138072647628144883.md) — 162 installed skills, 119 of them listed by name only (X post)
- [raw/reercetin-2138417352601469018.md](../raw/reercetin-2138417352601469018.md) — second-hand report of a vendor's test of six popular skills (X post)

## Related

- [Getting Started Playbook: Building Your First Software Factory](getting-started-playbook.md) — readiness as Step 1 of a build plan
- [Verification and Review](verification-and-review.md) — the checks a ready codebase makes cheap and hard to fake
- [The Outer Loop: Improving the Factory](outer-loop-improving-the-factory.md) — turning corrections into deterministic checks over time
- [Entropy, Model Churn and the Bitter Lesson](entropy-model-churn-and-the-bitter-lesson.md) — codebase rot, garbage collection and scaffolding that new models obsolete
- [Factory Reference Architecture](factory-reference-architecture.md) — where the codebase, tests and preview environments plug into the line
- [What Is a Software Factory?](what-is-a-software-factory.md) — "factories are just automations" and the codebase-as-factory view
- [Multi-Agent Coordination Failure Modes](multi-agent-coordination-failure-modes.md) — read-then-write races and shared state that readiness rules guard against
- [Building an AI Code Review Bot and Reducing AI Slop](ai-code-review-bot-and-slop.md) — turning repeated review findings into checks
- [Human Attention and Approval Gates](human-attention-and-approval-gates.md) — which of the agent's choices a person should see before they are logged

## Open Questions

- Few sources here measure readiness against outcomes: Microsoft's result, from an instructions file plus firewall configuration [Source: raw/firecrawl-dev-blog-ai-software-factory.md], Iusztin's setup trials [Source: raw/pauliusztin_-2133497938533884308.md] and Piatti's small test [Source: raw/giorgiopiatti-2130941488796193062.md]. None tests a full readiness checklist or score. App Vitals' levels are new and its own repositories had not reached level 3 [Source: raw/youtube-LJawI1UspTw.md].
- How much lock-down is right? Tan's narrow paved roads vs Buetow's looser leash may depend on model generation and on whether the constraint is in code or in the harness.
- Tan's team has started writing TLA+ and Lean specs for parts of its code. Tan says they are hard to keep in sync with the code but have helped find and fix distributed-system bugs [Source: raw/poteto-2130046873268334977.md]. A demo by Stephan Janssen shows the risk. The Java code passed its tests but still overbooked tickets. The Lean proof also passed, because it covered a model that had not changed, not the Java code. OpenJML, a tool that checks the Java code itself, caught the bug [Source: raw/Stephan007-2136755093168955855.md]. When is the upkeep worth it? See [verification-and-review.md](verification-and-review.md).
- Is retrofitting worth it on large legacy codebases, or do factories mainly pay off on code built for them (Böckeler's "two future worlds")?
- Where should specs and decision records live (git, issues, Notion over MCP) so agents actually read them without drowning in stale context?
- Do code graphs beat plain files? The poster of the SpannerCG thread asked for the same agent on the same tasks with each, and nobody offered a result [Source: raw/news-ycombinator-com-item-50967147.md].
