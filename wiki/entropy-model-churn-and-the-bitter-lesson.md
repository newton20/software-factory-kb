---
title: "Entropy, Model Churn and the Bitter Lesson"
type: wiki
tags: [entropy, model-churn, bitter-lesson, scaffolding, comprehension-debt, memory, maintenance, software-factory]
sources:
  - raw/youtube-SRhXgeNluIk.md
  - raw/drawsolve-com-blog-building-with-ai.md
  - raw/news-ycombinator-com-item-50754860.md
  - raw/news-ycombinator-com-item-50859956.md
  - raw/news-ycombinator-com-item-50645541.md
  - raw/elsehow-cos-kit.md
  - raw/addyosmani-com-blog-software-factories.md
  - raw/newsletter-posthog-com-p-software-factories.md
  - raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md
  - raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md
  - raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md
  - raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md
  - raw/youtube-tnokpn0xs8c.md
  - raw/youtube-dx9WXeDSg7I.md
  - raw/youtube-hk0wDHSJ8nA.md
  - raw/law-stanford-edu-2026-02-08-built-by-agents-tested-by-agents-trusted-by-whom.md
  - raw/github-com-clickhouse-loom-issue-3498.md
  - raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md
  - raw/budivoogt-2131128360344473939.md
  - raw/anthropic-com-institute-scaling-agents.md
  - raw/jonathannen-com-principles-of-loop-engineering.md
  - raw/hexudong08-2133446344727462307.md
  - raw/daniel_mac8-2133698894164791514.md
  - raw/ClaudeDevs-2133677663692947473.md
  - raw/claude-dev-blog-rethinking-claude-code-best-practices.md
  - raw/hexudong08-2132838435173843139.md
  - raw/pauliusztin_-2133497938533884308.md
  - raw/paradigm-xyz-writing-swarm-scaling-laws.md
  - raw/bcherny-2133385146942529738.md
  - raw/varunshenoy_-2133673232460845221.md
  - raw/HowToPrompt__-2135020908515307987.md
  - raw/donnfelker-2134319178139984258.md
  - raw/omarsar0-2135028777868730520.md
  - raw/youtube-cNn7L4-tmKs.md
  - raw/poteto-2129382835240710394.md
  - raw/bcherny-2135821781680509089.md
  - raw/claude-dev-blog-solving-code-review-at-anthropic.md
  - raw/HiTw93-2136827637171732903.md
  - raw/JiachengSang-2135593889017057714.md
  - raw/0xkvro-2135740702583599275.md
  - raw/hboon-2136446863888801935.md
  - raw/news-ycombinator-com-item-51055600.md
  - raw/nginitycloud-2137740950126403889.md
  - raw/decocereus-2137203799962091774.md
  - raw/vela_gao-2137288928940236959.md
source_count: 45
status: draft
last_compiled: 2027-01-01
---

# Entropy, Model Churn and the Bitter Lesson

Factories decay from two directions. From below, what they produce piles up: codebases with duplicated logic [Source: raw/drawsolve-com-blog-building-with-ai.md] and oversized files [Source: raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md], append-only memory that nobody prunes [Source: raw/youtube-SRhXgeNluIk.md], and comprehension debt, "the widening gap between how much code exists and how much any human still understands" [Source: raw/addyosmani-com-blog-software-factories.md]. From above, new model releases can make parts of the factory's own scaffolding unnecessary, which is the "bitter lesson" (general methods that ride model improvement beat hand-built cleverness) applied to harnesses. Steve Yegge describes this in software factories [Source: raw/youtube-SRhXgeNluIk.md]. James Stryker reports a similar change inside a product, not a factory: new models made significant parts of the pipeline behind DrawSolve, an engineering calculator, obsolete [Source: raw/drawsolve-com-blog-building-with-ai.md].

Practitioners describe overlapping responses, though no source describes all of them:

- Keep scaffolding thin and disposable [Source: raw/elsehow-cos-kit.md].
- Keep project state outside any one harness or model, in plain files or a database [Source: raw/elsehow-cos-kit.md] or in a separate tool such as Notion [Source: raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md].
- Prune rules and skills regularly [Source: raw/HiTw93-2136827637171732903.md], and memory and code too [Source: raw/youtube-SRhXgeNluIk.md] [Source: raw/budivoogt-2131128360344473939.md].
- Retest your instructions on each new model [Source: raw/hexudong08-2133446344727462307.md].

Steve Yegge goes further and reports having to burn the factory down and rewrite it about every two months [Source: raw/youtube-SRhXgeNluIk.md].

**Compiler analysis.** What survives churn is what encodes intent and verification, not what compensates for a model's current weaknesses. Xudong draws a similar line between boundaries, which stay, and help for what a model cannot do yet, which shrinks [Source: raw/hexudong08-2133446344727462307.md].

## Garbage mountain

Steve Yegge, who launched the Gas Town orchestrator on January 1 and later built a bespoke factory (Wheelhouse) for his game, says every factory he has seen goes through a phase where "the models get really excited and they build something really cool for you and then it just turns into garbage mountain every single time". He had to "burn the whole thing to the ground a couple times". His explanation: each model generation "can build something that's just a little too big for it to handle", and the next generation has to burn it. His takeaway is that the factory now runs smoothly "despite me having to burn it down and rewrite it about every two months" [Source: raw/youtube-SRhXgeNluIk.md] (transcript).

Yegge locates much of the rot in memory. Agents treat every remark as "the word of law" and write it into an append-only record nobody cleans up, so the store "becomes a garbage dump"; agents show "an aversion to deleting stuff", so he brings in another model to "aggressively slash" it. The same dynamic produced what he calls over-fencing: after he yelled at the factory, agents wrote so many protective rules that one night there was "no legal work left" despite about 2,000 open beads (tasks) [Source: raw/youtube-SRhXgeNluIk.md].

Other builders report the same memory bloat at smaller scale:

- A game developer's status file "once grew to 155 KB and the agents started choking on it"; it now keeps the last ten items, and the rule is to "delete what's no longer true". Sessions kept for days cost more per reply and drift, so each job gets its own session [Source: raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md].
- In a 1,435-PR monorepo, keeping months of markdown specs in git meant "agents burned context reading stale docs and contradicted older decisions"; the root AGENTS.md is now about 5.7 KB and the rest is fetched on demand [Source: raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md].
- An HN commenter turned agent memory off because it "gets clogged up with useless junk real fast and then simply pollutes the context" [Source: raw/news-ycombinator-com-item-50859956.md].

cos-kit takes the opposite position on append-only storage and offers a different cure. Yegge deletes [Source: raw/youtube-SRhXgeNluIk.md], while cos-kit keeps everything. Its source of truth is a lossless append-only SQLite event log, but agents do not load it; they search it on demand, while small orientation files (AGENTS.md, goals.md) are "disposable caches". Its author's rule is "be stateless when you can", which avoids "compaction amnesia, markdown editing drift" [Source: raw/elsehow-cos-kit.md]. See [hpma-runtime-design.md](hpma-runtime-design.md).

**Compiler analysis.** What matters may be less whether the record is append-only than whether the history is loaded into an agent's context or kept behind a query. Neither source tested this.

## Code entropy and comprehension debt

Agents add rather than consolidate. James Stryker found that "without rigid constraints the agents will build similar functions in multiple places", and he had to stop agents daily "from piling on complexity to fix a bug" instead of finding the root cause [Source: raw/drawsolve-com-blog-building-with-ai.md]. The game developer's rules: "big files rot fast", so a file over 3,000 lines or a function over 300 fails lint, files near the limit are split before new features, and edits are exact search-and-replace because "rewrites quietly drop things" [Source: raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md]. Birgitta Böckeler's summary of OpenAI's harness-engineering report lists "garbage collection" agents that run periodically to find documentation inconsistencies and architecture violations, "fighting entropy and decay" [Source: raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md]. Addy Osmani cites Dex Horthy's nightly cron that fixes exactly one anti-pattern and opens one small PR (pull request) [Source: raw/addyosmani-com-blog-software-factories.md].

Osmani defines comprehension debt as "the widening gap between how much code exists and how much any human still understands". A dark factory "takes it on as fast as it can, with the tests green the whole way"; three to six months in, "you're already drowning in unread code", and the reckoning "will be quiet and late". Horthy reported painstaking manual debugging after about four months of a fully automated factory no human read [Source: raw/addyosmani-com-blog-software-factories.md]. Horthy's deeper claim, via PostHog, is that coding agents are rewarded in training for correctness with "no penalty for eroding codebase maintainability" [Source: raw/newsletter-posthog-com-p-software-factories.md], so better models alone will not fix this. Stanford CodeX warns that the knowledge needed to understand a failure will "have atrophied" [Source: raw/law-stanford-edu-2026-02-08-built-by-agents-tested-by-agents-trusted-by-whom.md], and a review of 139 HN threads found 86 people asking for ways to keep their understanding of agent-written code [Source: raw/github-com-clickhouse-loom-issue-3498.md]. See [verification-and-review.md](verification-and-review.md).

One measurement bears on how long agent code lasts. At Anthropic, in a sample from March to October, "about 75% of code changes by agents and 85% by people were still largely in place a month later" [Source: raw/anthropic-com-institute-scaling-agents.md]. The report adds that code which does not last is not necessarily bad, and gives an example of agents finding hundreds of thousands of unused lines to remove [Source: raw/anthropic-com-institute-scaling-agents.md]. Pyn makes removal a design rule: "If no loop can remove code, the loop is incomplete" [Source: raw/jonathannen-com-principles-of-loop-engineering.md].

## Model churn obsoletes scaffolding

Yegge's first two orchestrators "were an attempt to make the LLMs smarter" and were a "complete failure": "I was fighting the bitter lesson. Don't try to make LLM smarter they will get smarter" [Source: raw/youtube-SRhXgeNluIk.md]. Stryker spent five months on an 89-step stateless pipeline; when new frontier models shipped, "significant portions of my original scaffolding were obsolete by week two". He rebuilt it as 15 steps with about 100,000 fewer lines and now advises: "assume the models will eat your clever workarounds every six months" [Source: raw/drawsolve-com-blog-building-with-ai.md]. HN commenters agree. seanmcdirmid built redundancies to correct a model's coding errors, then the next version "just stopped making those coding errors". baconner keeps a benchmark per skill and re-prunes instructions against each new model, because "special sauce promting is not an advantage that lasts more than a couple of months". vasco: "The next model eats all your edge" [Source: raw/news-ycombinator-com-item-50754860.md].

The same argument is used against factories as products. In "Why doesn't Anthropic ship a software factory?", tptacek says "'factories' are harness work" while Anthropic bets on compounding model improvements; myk9001 says "any elaborate crutches we build around these models go out of date within months"; fy20 says role-based factories were needed when models were weak but "a good prompt often gets you 90% of the way there" now [Source: raw/news-ycombinator-com-item-50859956.md]. Earlier, IncreasePosts observed that capabilities layered onto agents get "subsumed by the agent itself", and nobody talks about prompt engineering any more; dada216 replied that context engineering is "alive and well", and past 25k lines of code coordination still matters [Source: raw/news-ycombinator-com-item-50645541.md].

Practitioners also feel churn in their own setups. Asked whether "the model is eating the harness", Florian Buetow agreed: he started as "a big fan of guardrails", found they "became just a blocker" for frontier models and loosened the leash, yet expects hard guardrails to stay for cheaper open-weight models and cost reduction. He also argues a factory helps against churn, since a skill set that works today is beaten "three months later", and a factory that logs everything can rerun old work under a new workflow for a direct comparison [Source: raw/youtube-tnokpn0xs8c.md]. Snowflake's Vivek Raghunathan deliberately builds "the shady thing" that works 30% of the time, expecting models to reach 100% within three to six months, and says a company's mission "cannot be to chase your tail on which model is out" [Source: raw/youtube-dx9WXeDSg7I.md]. A speaker in the JetBrains interview notes engineers default to one model for everything because "everything is just moving so fast" [Source: raw/youtube-hk0wDHSJ8nA.md].

> CONTRADICTION: The bitter-lesson camp (Yegge, Stryker, tptacek, myk9001) says scaffolding is temporary and models will absorb it. The architecture camp says some of it cannot be absorbed: latentsea argues "there are parts of the car that are inedible to the model" (CI/CD, control structures) [Source: raw/news-ycombinator-com-item-50859956.md], and Osmani says the maintainability safety net "has to live outside the model, because the model won't supply it" [Source: raw/addyosmani-com-blog-software-factories.md]. The sources roughly agree on a split: scaffolding that compensates for a model's weakness is disposable; scaffolding that records your intent, constraints and verification is not.

Instruction files rot the same way. Budi (@budivoogt) reports "Cut 150K lines of code today" and, crediting @poteto as the inspiration, writes that "there's little point in keeping unstructured text in a codebase". Budi had kept that text so older models could "track progress and plans across long-horizon sessions with many compactions", and "New models don't need this" [Source: raw/budivoogt-2131128360344473939.md]. Budi's audit prompt first checks that no unshipped work is missing from the issue tracker, and then deletes dead plans and archives ("git history is the archive"). It also deletes prose that restates code, converts anything enforceable into a type, lint or CI test before deleting the prose, and shrinks the root instruction file "into a thin router". Three kinds of text are candidates to keep: taste and design rules that no lint can check, non-obvious traps and the reasons behind decisions, and limits on operations outside the repository. The prompt then asks for a small test of what is left. It compares the full, pruned and minimal instructions on one or two real tasks, with three fresh runs per version, and deletes what fails a rule set before the runs. [The Outer Loop](outer-loop-improving-the-factory.md) describes the method. Budi reports no result from this test, and two replies that ask what it showed have no recorded answer. In replies Budi says Anthropic and OpenAI models "have a tendency not to want to delete code", so the prompt has to be explicit. The 150K figure is Budi's own. Asked about token spend and the model, Budi named Neon 4 high and said "Token spend I don't care", without giving a figure [Source: raw/budivoogt-2131128360344473939.md].

December 2026 sources turn the split above into a procedure. Xudong sorts harness rules into those that cover what a model cannot do yet, which should shrink, and those that set boundaries (what agents may touch, what counts as done, who can merge), which stay. On each new model the rules are switched off one at a time and the same tasks rerun: "If results don't get worse, the rule goes" [Source: raw/hexudong08-2133446344727462307.md]. Dan McAteer, promoting a free skill pack, puts it as "harness engineering is a discipline of subtraction" [Source: raw/daniel_mac8-2133698894164791514.md]. The pack builds on Anthropic's guide [Source: raw/ClaudeDevs-2133677663692947473.md], whose prompt audit does the same for instruction files whenever the model changes [Source: raw/claude-dev-blog-rethinking-claude-code-best-practices.md]. At Pyn, "a hook that was essential last quarter is noise this quarter" [Source: raw/jonathannen-com-principles-of-loop-engineering.md].

Tw93 puts a number on the habit: every few months, delete "20% to 30% of your agent rules and skills". Tw93 had just trimmed a third of their own, and the post also points users of the Waza tool to an update. The way to choose is to cut defaults and keep constraints. Defaults are advice that a capable model already follows, such as running the tests. Constraints are what it cannot guess: preferences, rejected approaches and the reasons, silent traps, and rules about deleting data, spending money or publishing. A person approves the list before anything is edited, a separate agent checks the deleted lines for lost constraints, and a size check keeps the always-loaded files from growing back [Source: raw/HiTw93-2136827637171732903.md].

The replies show what pruning looks like in practice. All are the commenters' own accounts [Source: raw/HiTw93-2136827637171732903.md]:

- **A cut can go too far.** Lahkiri deleted about half their rules, and "the agent got better on 3 of 4 tasks but started skipping tests on the 4th". Running tests is one of the defaults that Tw93 would delete.
- **Look at where a rule came from, not its age.** Alex deletes rules written because the model was weak, and keeps those written after something broke or cost money.
- **Some rules do not fade.** Bill Miao keeps rules that stop agents from answering each other in a loop, and would enforce rules about irreversible actions in code.
- **Test more than once.** Bio99 would rerun the old failure five times after deleting its rule, because most rules exist for a slip that shows up only now and then.
- **Promote what is still needed.** Zach Schmid's team had about 400 written lessons. The ones that agents kept needing became lint rules and tests, and most of the rest were deleted.
- **A cut can change what else loads.** In Jazzen Chen's test of Codex, which caps how much rule text it loads, removing one 78-byte line from the main file let a rule from a subfolder back in, five times out of five.

Hwee-Boon Yar shows how quietly a rule can be lost. After Astra 6.3 and Opus 5.6 came out, Yar cut a global AGENTS.md from 667 lines to 549. The next day an agent asked for approval in chat and left the request off the TODO list that Yar's orchestration tool reads. The rules for that list were in both a skill and the global file, "so they looked safe to remove". Yar had first asked the agent which rules could go or move, and what would make it open each file again, including after compaction (when the tool shortens older context), and had told it to run evals (repeatable tests of the agent). That check "didn't work". Yar does not say what the evals covered or whether they passed. Yar concludes that Codex and Claude Code need better support for loading these files, so that such cuts can be tested and tracked [Source: raw/hboon-2136446863888801935.md].

Yar does not say whether the skill failed to load or the agent skipped it. The replies suggest likely causes and fixes, from the commenters' own experience [Source: raw/hboon-2136446863888801935.md]:

- **A skill may not be loaded.** Nistor Sergiu says that a trigger works at the start of a session and disappears once compaction drops the cue for it. Another user found 26 skills dropped to fit the context budget, and noticed only after opening the local conversation database.
- **Accounts of the limits differ.** Ahmed Hendi says that after automatic compaction Claude Code brings skills back within a shared budget of 25,000 tokens, newest first, with 5,000 for each skill. Xiao Huaxi says that Claude Code drops them on the first compaction after a resumed session, or past a cap of 100K, and that Codex clears them. No documentation is quoted for either.
- **Keep every-turn rules in the always-loaded file.** Tobias Haas gives the reason: an always-on rule has no task that would trigger a skill.
- **Move what must not fail into code.** Tong and Stefano Straus would use a stop hook that looks for an approval request with no matching TODO entry. Shubham would make agents request approval through a tool that writes the entry itself.
- **Test before deleting.** Dino C gives each important rule a small eval that fails without it, then trims.
- **Test the result, not only the loading.** Blossom AI would score the TODO list itself, "not just whether the skill loaded": ask for approval in chat, trigger compaction, then check that the request is still on the list with the right label. It would run this with both the old and the shortened file.

**Compiler analysis.** A second copy of a rule is only a backup if it loads when it is needed and the agent then follows it. Before removing one copy, test that the agent still does what the rule asks with only the other copy in place, including after compaction. A test of loading alone would miss a rule that was loaded and then skipped. In Yar's case, asking the agent was not enough: the prompt asked what would make it open each file and told it to run evals, and the rule was lost anyway. Yar does not say what the evals covered, so the case does not show whether such a test would have caught the problem. Yar's cut was 118 of 667 lines, about 18% of the file [Source: raw/hboon-2136446863888801935.md].

Small tests support trimming. A plain request beat a four-step prompt routine in Xudong's blind comparison, on three tasks with one run each [Source: raw/hexudong08-2132838435173843139.md]. In Paul Iusztin's benchmark, which built one app from scratch, a bare Claude Code setup scored 95% against 90% for a full software factory. The article does not say how many of its 90 runs tested the factory [Source: raw/pauliusztin_-2133497938533884308.md]; [Agent Readiness](agent-readiness-preparing-the-codebase.md) works out a likely number. Paradigm reports the opposite for structure, on one optimization problem with its own harness: "Skills don't work, harnesses do". Prompts telling agents not to get stuck changed nothing, while a harness that replaced the agent did [Source: raw/paradigm-xyz-writing-swarm-scaling-laws.md]. A Salesforce AI Research benchmark paper finds that the same advice can be worth much more to a weaker model. Communication guidance taken from stronger models raised a weaker swarm's reward by about 27 percentage points, but had "limited and inconsistent benefits for stronger swarms" [Source: raw/omarsar0-2135028777868730520.md; image 2135028777868730520_0.jpg]. The rest of that paper is in [Multi-Agent Coordination Failure Modes](multi-agent-coordination-failure-modes.md).

**Compiler analysis.** Apart from the weaker swarm, written advice did little for scores in the tests above. Rules about how a swarm is organized may still save money: in the Salesforce paper's benchmarks, explicit ownership and stopping rules cut token use by at least 33% with performance preserved [Source: raw/omarsar0-2135028777868730520.md; image 2135028777868730520_0.jpg]. The post and the paper's first page do not say whether those rules were written instructions or enforced by the harness, so the saving cannot be credited to written advice. None of these tests measured whether advice goes stale from one model to the next.

Two cases from late December add to this. In a test copy, Reza Rezvani moved 652 lines out of a `CLAUDE.md` and then chose to put one back. Every test answer was right without it, but the logs showed the agent searching old release notes to find out whether it could ignore a failing test [Source: raw/nginitycloud-2137740950126403889.md]. decocereus removed 49 of 92 skills. Passes on 16 held-out runs then rose from 9 to 14, though other parts of the setup changed in the same cleanup [Source: raw/decocereus-2137203799962091774.md; image 2137203799962091774_0.jpg].

Not everything fades as models improve. Vela Gao sorted about 300 pull requests of agent fixes into 73 failure modes. In 46 of them, "the cause sat in data, state or code, so a smarter model wouldn't fix them". Another 10 got worse after a change of model or provider, and 8 appeared only on smaller models [Source: raw/vela_gao-2137288928940236959.md]. Gao still "removed a lot of harness that had become redundant", and keeps the parts that control what goes into the context and when a tool is called [Source: raw/vela_gao-2137288928940236959.md].

Tools can go the same way as rules. hkpatel, who writes of "our cloud agents", removed the read, write and edit tools from a coding agent and left it with bash, the command line. "On the same 10 tasks, bash only used 20 to 38% fewer input tokens than having read, write and edit too", on GPT-6 Astra, GPT-6.3 Astra, Opus 5.5 and Opus 5.6. By hkpatel's count, about three in four of Opus 5.6's edits through bash were Python scripts, although nobody had asked for that. hkpatel credits the models: "it only became possible because the models got so strong." The agent kept a tool for viewing images and a way to run code [Source: raw/news-ycombinator-com-item-51055600.md].

This is a small test reported by the person who ran it, who may be a vendor, and the article that describes it is not held here. The saving covers input tokens only. RomanKornev quotes the article's line "Every run passed" and asks why such tests measure tokens and "not output quality". Other commenters add limits [Source: raw/news-ycombinator-com-item-51055600.md]:

- **Local models.** erweb notes that only cloud models seem to have been tested. patrakov says that GLM-5.3-Flash already prefers bash and mostly ignores other tools.
- **What the model was trained on.** dpc_01234 advises giving a model the tool shapes of the main harness it is meant for, because the two seem to be trained together.
- **What an edit tool still does.** octoberfranklin says that a good one keeps an agent from overwriting changes that a person makes in the same file at the same time, and that its record is easier to read. slopinthebag says that edit tools catch mistakes that would otherwise take several more calls to fix.

Bash alone also moves the question of permissions from the tool to the machine; see [Factory Security and Governance](factory-security-and-governance.md).

A larger benchmark study asks the question about whole agents. Jiacheng Sang and co-authors at Duke, Stanford and IBM Research reproduced 17 purpose-built agents, each designed for one kind of task, and compared them with Codex, a general coding agent, on 20 benchmarks outside coding. Each comparison used the same backbone (main) model, test cases and grader [Source: raw/JiachengSang-2135593889017057714.md; image 2135593889017057714_0.jpg]. A specialist could still use another model beside it: EnSI-RAG, one of the winners, handed record labeling to a smaller one. Codex was significantly better on 5 benchmarks and the specialists on 3, with no statistically significant difference on the other 12. The specialists cost more on 14 of the 20, although two of their three wins were cheaper [Source: raw/JiachengSang-2135593889017057714.md]. This knowledge base holds only the author's thread, which says the paper was accepted at ICLR 2027 and does not name the models.

The specialists still had something to give. The authors compared model calls, tool calls and outputs on 4,647 paired cases. Across all 20 benchmarks, the specialists solved 275 cases that Codex missed. The thread does not say how many cases Codex solved that the specialists missed. The authors then tested two subsets of cases, giving Codex what the specialists had and comparing that with simply running Codex again [Source: raw/JiachengSang-2135593889017057714.md]:

| What was added to Codex | Cases recovered | Recovered by a plain rerun |
|---|---|---|
| Specialized tools or data | 61 of 106 | 33 of 106 |
| Workflow steps | 32 of 43 | 10 of 43 |

[Source: raw/JiachengSang-2135593889017057714.md]

Fixed steps could also hurt: a summary can drop key evidence, and a vote can overrule a correct answer. The authors advise starting with a general agent, finding where it falls short, and adding only the tools or critical steps that it lacks [Source: raw/JiachengSang-2135593889017057714.md].

**Compiler analysis.** Plain reruns recovered 43 of the 149 cases in the two subsets, about 29%. Part of what looks like a specialist's advantage is therefore variation from run to run. The added tools or steps recovered 93 of the 149, about 62%. That is 50 more cases than reruns alone, or about 34 percentage points. It is not a net gain: both subsets contain only cases that Codex had missed, and the thread does not say whether the additions broke cases that it already solved. These totals assume that no case is in both subsets, which the thread does not say [Source: raw/JiachengSang-2135593889017057714.md].

Tuning can even become a handicap. In a benchmark from a Google paper, a harness evolved for Claude Opus scored 68.41 when moved to Gemini, below the 73.89 of a basic harness that had never been optimized. A reply says this part of the paper used one run per setup [Source: raw/HowToPrompt__-2135020908515307987.md]. Giving the optimizer a log of past edits and their results helped it adapt; [The Outer Loop](outer-loop-improving-the-factory.md) has the full figures and their limits.

Donn Felker applies the argument to the factory itself. Felker says their own background-agent and agent-team systems "got wiped out the very next month by something from the frontier models", and predicts that models will get so good "that you won’t need a software factory". In replies Felker narrows this: "I’m not saying it’s useless", only that attention will move elsewhere, and factory products that work across vendors' models are "coming very soon" [Source: raw/donnfelker-2134319178139984258.md]. The other replies are covered in [Criticisms and Open Debates](criticisms-and-open-debates.md).

Some teams now plan around churn. Boris Cherny describes colleagues "deferring work to the future, when newer models will be able to do the work more easily", and calls it "Tech Credit" [Source: raw/bcherny-2133385146942529738.md]. One reply draws the line that this KB's other sources suggest: deferring brittle prompt hacks makes sense, but evals, guardrails and permissions built today gain value with each better model [Source: raw/bcherny-2133385146942529738.md].

Two more builders report the same decay. Orca's CEO says she cut from about 400 agents to about 100 between September and December, because on most tasks one run of a newer model now matches many rounds of a multi-model council. Four models still review together before merge. She plans to go back up to 400, and her team is training bots to manage more agents, a goal for January. Her company also spent one to two years on AI testing before the next model did it better [Source: raw/youtube-cNn7L4-tmKs.md]. Lauren Tan calls her own skill pack "a disappearing plugin", "a temporary patch until the models naturally do these things" [Source: raw/poteto-2129382835240710394.md].

Boris Cherny gives the bluntest version. In a reply to one user, Cherny writes: "Start by deleting your CLAUDE.md’s and other scaffolding", see how the latest model does, and add things back only where it repeats a mistake [Source: raw/bcherny-2135821781680509089.md]. Cherny also says "I don’t use separate agents anymore. Let Claude figure it out" [Source: raw/bcherny-2135821781680509089.md]. That does not mean a single agent. In the same thread, Cherny says of Projects, their main tool, that "Claude then orchestrates subagents to do the work" [Source: raw/bcherny-2135821781680509089.md], and Anthropic's review product runs several agents by itself [Source: raw/claude-dev-blog-solving-code-review-at-anthropic.md]. What Cherny dropped is setting up the agents by hand. What Cherny keeps is a way for the agent to test its work, a few files of product, design and security principles, and scheduled cleanup [Source: raw/bcherny-2135821781680509089.md]. The advice comes from the creator of the tool.

## Harness-independent project state

When models rotate quickly, state tied to one harness becomes a liability. A highly upvoted r/ClaudeAI reply on a model comparison: "Create your project, plan, documentation etc. in a way that's independent of the agent", then switch to whichever model leads; another commenter calls one model "the goat" likely "for the next 2 weeks" [Source: raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md]. cos-kit is "model- and harness-agnostic", switching agents between `claude`, `codex` and `agy` "on the fly" against one shared event log, and its author's stated philosophy is to "stay out of the models' way" [Source: raw/elsehow-cos-kit.md]. A commenter on the 1,070-run report kept an important rule "in my head for weeks, which worked fine until I switched tools and the new one knew none of it" [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md]. The game developer's version: "The next session only knows what was written down", backed by a decision log that includes rejected ideas [Source: raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md]. See [agent-readiness-preparing-the-codebase.md](agent-readiness-preparing-the-codebase.md).

Access can change as fast as quality. In an article on what they call Switchboard Engineering, kvro starts from Anthropic's release of Opus 5.6 on 21 December, which by kvro's account passes questions about pretraining language models to the older Opus 5.5. The lesson drawn is that a team does not control which model it may use next month or what a task will cost. kvro's answer is to rent the model and own four things in neutral formats: rules, skills, tool connections and the check that decides when work is done. One script generates each vendor's folders from that single source, and CI fails when a generated file no longer matches it [Source: raw/0xkvro-2135740702583599275.md].

Moving between tools can also break things without an error message. kvro's examples include a read-only subagent that loses its restriction, Codex cutting off rules at 32 KiB, and a CLAUDE.md file that hides AGENTS.md. The heading promises ten such breaks, but the article's summary graphic counts seven. The full table was a picture that is not saved here [Source: raw/0xkvro-2135740702583599275.md].

Replies set limits on portability. Ilia Pomirchi says "Half of any harness is workarounds for one model's quirks, so you're renting that too". Faheem Munshi agrees in part: "Portable workflows age well, over-tuned prompts usually don't". Brian Conn thinks that building a harness is not worthwhile for most people, who should stay open to switching providers instead [Source: raw/0xkvro-2135740702583599275.md].

## Practices that survive churn

| Practice | Why it survives | Source |
|---|---|---|
| Thin wrappers over native agent CLIs | Little to throw away when models improve | [Source: raw/elsehow-cos-kit.md] |
| Plain-file or SQLite state outside the harness | Portable across models and tools | [Source: raw/elsehow-cos-kit.md] |
| Bounded status files, decision logs with rejections | Prevents memory bloat and re-litigated decisions | [Source: raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md] |
| A benchmark for each major skill, comparing it on every new model with the same model on minimal instructions | Shows whether the skill still helps, and which instructions can go | [Source: raw/news-ycombinator-com-item-50754860.md] |
| Scheduled cleanup agents | Fights code and documentation entropy | [Source: raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md] |
| Types, test seams, clear boundaries | Safety net the model will not supply | [Source: raw/addyosmani-com-blog-software-factories.md] |
| Invest where results improve as models improve | Avoids building what the next model makes obsolete | [Source: raw/drawsolve-com-blog-building-with-ai.md] |
| Being ready to burn down and rebuild | Yegge had to about every two months, as each model generation built more than it could handle | [Source: raw/youtube-SRhXgeNluIk.md] |
| Switching off rules that cover a model's gaps, one at a time, and rerunning the same tasks on each new model | Xudong drops a rule if results do not get worse without it. A commenter warns that one clean rerun can hide a rule that still matters, and Xudong gives no number of runs. Boundaries stay: what agents may touch, what counts as done, who can merge | [Source: raw/hexudong08-2133446344727462307.md] |
| Versioned agent definitions, with the version pinned by the application and the model set in one line | A model change is an edit, not a rewrite | [Source: raw/varunshenoy_-2133673232460845221.md] |
| One neutral source for rules and skills, with vendor folders generated from it | Proposed so that changing tools does not mean rewriting the rules; no results reported | [Source: raw/0xkvro-2135740702583599275.md] |
| A size limit on always-loaded files | Proposed so that pruned rules do not quietly grow back; no results reported | [Source: raw/HiTw93-2136827637171732903.md] |

## Sources

- [raw/youtube-SRhXgeNluIk.md](../raw/youtube-SRhXgeNluIk.md): garbage mountain, burn-downs, memory as a garbage dump, over-fencing, fighting the bitter lesson (transcript).
- [raw/drawsolve-com-blog-building-with-ai.md](../raw/drawsolve-com-blog-building-with-ai.md): significant portions of an 89-step pipeline, built over five months, obsolete by the second week after launch and rebuilt as 15 steps; duplicated functions.
- [raw/news-ycombinator-com-item-50754860.md](../raw/news-ycombinator-com-item-50754860.md): obsolete workarounds, retesting skills per model.
- [raw/news-ycombinator-com-item-50859956.md](../raw/news-ycombinator-com-item-50859956.md): "factories are harness work", crutches out of date, inedible parts, memory clogging.
- [raw/news-ycombinator-com-item-50645541.md](../raw/news-ycombinator-com-item-50645541.md): capabilities subsumed by agents, and the rebuttal.
- [raw/elsehow-cos-kit.md](../raw/elsehow-cos-kit.md): stateless runs, append-only log with disposable caches, harness-agnostic design.
- [raw/addyosmani-com-blog-software-factories.md](../raw/addyosmani-com-blog-software-factories.md): comprehension debt, Horthy's four-month dark factory, nightly cleanup cron.
- [raw/newsletter-posthog-com-p-software-factories.md](../raw/newsletter-posthog-com-p-software-factories.md): training rewards correctness, not maintainability.
- [raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md](../raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md): garbage-collection agents.
- [raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md](../raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md): status-file bloat, file-size limits, decision logs.
- [raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md](../raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md): stale docs in git, small AGENTS.md.
- [raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md](../raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md): rules lost on switching tools.
- [raw/youtube-tnokpn0xs8c.md](../raw/youtube-tnokpn0xs8c.md): guardrails as blockers for frontier models (transcript).
- [raw/youtube-dx9WXeDSg7I.md](../raw/youtube-dx9WXeDSg7I.md): build the 30% version and let models catch up (transcript).
- [raw/youtube-hk0wDHSJ8nA.md](../raw/youtube-hk0wDHSJ8nA.md): engineers defaulting to one model amid churn (transcript).
- [raw/law-stanford-edu-2026-02-08-built-by-agents-tested-by-agents-trusted-by-whom.md](../raw/law-stanford-edu-2026-02-08-built-by-agents-tested-by-agents-trusted-by-whom.md): atrophy of the knowledge needed to debug failures.
- [raw/github-com-clickhouse-loom-issue-3498.md](../raw/github-com-clickhouse-loom-issue-3498.md): demand for keeping human understanding of agent code.
- [raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md](../raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md): r/ClaudeAI advice on agent-independent project state (no primary file).
- [raw/budivoogt-2131128360344473939.md](../raw/budivoogt-2131128360344473939.md): cutting 150K lines of agent text; audit prompt (X post)
- [raw/anthropic-com-institute-scaling-agents.md](../raw/anthropic-com-institute-scaling-agents.md): Anthropic's internal data on agent teams (vendor, about itself)
- [raw/jonathannen-com-principles-of-loop-engineering.md](../raw/jonathannen-com-principles-of-loop-engineering.md): nine principles for running loops, with automerge arithmetic and cold reads (builder's article)
- [raw/hexudong08-2133446344727462307.md](../raw/hexudong08-2133446344727462307.md): which harness rules to keep when models change (X post)
- [raw/daniel_mac8-2133698894164791514.md](../raw/daniel_mac8-2133698894164791514.md): harness engineering as subtraction; promotes a skill pack (X post)
- [raw/ClaudeDevs-2133677663692947473.md](../raw/ClaudeDevs-2133677663692947473.md): X post announcing the best-practices guide, with replies (vendor)
- [raw/claude-dev-blog-rethinking-claude-code-best-practices.md](../raw/claude-dev-blog-rethinking-claude-code-best-practices.md): Claude Code team's December 2026 best-practices guide (vendor)
- [raw/hexudong08-2132838435173843139.md](../raw/hexudong08-2132838435173843139.md): small blind test of a prompt pack against a plain request (X post)
- [raw/pauliusztin_-2133497938533884308.md](../raw/pauliusztin_-2133497938533884308.md): a 90-run benchmark on one app; by this wiki's count, only about 30 runs compared a bare setup with skills, docs and a factory, and the rest compared two stacks on the bare setup (X article)
- [raw/paradigm-xyz-writing-swarm-scaling-laws.md](../raw/paradigm-xyz-writing-swarm-scaling-laws.md): relay and swarm experiments, over $75,000 of runs (Paradigm)
- [raw/bcherny-2133385146942529738.md](../raw/bcherny-2133385146942529738.md): "Tech Credit": deferring work to future models (X post)
- [raw/varunshenoy_-2133673232460845221.md](../raw/varunshenoy_-2133673232460845221.md): Long Lake's Nexus platform for producing agents (company post)
- [raw/HowToPrompt__-2135020908515307987.md](../raw/HowToPrompt__-2135020908515307987.md) — a harness tuned for one model scoring below an untuned one on another (X post on a Google paper)
- [raw/donnfelker-2134319178139984258.md](../raw/donnfelker-2134319178139984258.md) — prediction that models will absorb software factories (X post)
- [raw/omarsar0-2135028777868730520.md](../raw/omarsar0-2135028777868730520.md) — communication guidance that helped a weaker swarm far more than stronger ones (X post and image of the paper's first page)
- [raw/youtube-cNn7L4-tmKs.md](../raw/youtube-cNn7L4-tmKs.md) — notes on the Orca CEO's livestream, from a written recap (vendor)
- [raw/poteto-2129382835240710394.md](../raw/poteto-2129382835240710394.md) — Lauren Tan on centralized factories and pstack
- [raw/bcherny-2135821781680509089.md](../raw/bcherny-2135821781680509089.md) — Boris Cherny on deleting scaffolding (vendor employee)
- [raw/claude-dev-blog-solving-code-review-at-anthropic.md](../raw/claude-dev-blog-solving-code-review-at-anthropic.md) — several agents inside Anthropic's review product (vendor)
- [raw/HiTw93-2136827637171732903.md](../raw/HiTw93-2136827637171732903.md) — pruning rules and skills on a schedule, with results in replies; points users of the Waza tool to an update, and some replies promote products (X post)
- [raw/JiachengSang-2135593889017057714.md](../raw/JiachengSang-2135593889017057714.md) — 17 purpose-built agents against Codex on 20 benchmarks outside coding (thread by one of the paper's authors)
- [raw/0xkvro-2135740702583599275.md](../raw/0xkvro-2135740702583599275.md) — keeping rules, skills and checks portable between vendors; some replies promote products (X article)
- [raw/hboon-2136446863888801935.md](../raw/hboon-2136446863888801935.md) — a rule that stopped working after AGENTS.md was trimmed, with replies on skills and compaction; some replies promote products (X post)
- [raw/news-ycombinator-com-item-51055600.md](../raw/news-ycombinator-com-item-51055600.md) — a coding agent with bash as its only editing tool, and its limits; the author of the linked article says they run their own cloud agents, so this may be a vendor's account (HN thread)
- [raw/nginitycloud-2137740950126403889.md](../raw/nginitycloud-2137740950126403889.md) — a 652-line cut in a test copy, with one rule put back (X article)
- [raw/decocereus-2137203799962091774.md](../raw/decocereus-2137203799962091774.md) — half the skills removed, with eval passes before and after (X post with a chart)
- [raw/vela_gao-2137288928940236959.md](../raw/vela_gao-2137288928940236959.md) — which of 73 failure modes a smarter model would fix (X article)

## Related

- [Getting Started Playbook: Building Your First Software Factory](getting-started-playbook.md) — planning for rot and rebuilds (Step 8)
- [Agent Readiness: Preparing the Codebase](agent-readiness-preparing-the-codebase.md) — decision logs, code-shape rules and AGENTS.md hygiene
- [HPMA Runtime Design](hpma-runtime-design.md) — event logs as source of truth with disposable orientation files
- [Verification and Review](verification-and-review.md) — comprehension debt and keeping humans able to review
- [The Outer Loop: Improving the Factory](outer-loop-improving-the-factory.md) — pruning skills and turning corrections into checks
- [Criticisms and Open Debates](criticisms-and-open-debates.md) — "factories are harness work" as a critique
- [harness-engineering-kb: thin-harness-fat-skills.md](https://github.com/newton20/harness-engineering-kb/blob/master/wiki/thin-harness-fat-skills.md): thin-harness design in the sister knowledge base.
- [Factory Reference Architecture](factory-reference-architecture.md) — which components to keep thin and disposable
- [Factory Security and Governance](factory-security-and-governance.md) — the boundary rules that stay when other scaffolding goes
- [Case Studies and Implementations](case-studies-and-implementations.md) — factories that were rebuilt or abandoned
- [Multi-Agent Coordination Failure Modes](multi-agent-coordination-failure-modes.md) — coordination advice that helps weaker models more than stronger ones
- [Building an AI Code Review Bot and Reducing AI Slop](ai-code-review-bot-and-slop.md) — skills expected to fade, checks expected to last
- [Persistent Bot Workspaces: Orca and What to Copy](persistent-bot-workspaces-orca.md) — why the council shrank

## Open Questions

- Is a two-month burn-down cycle (Yegge) typical, or a product of running 50 agents on one codebase? No other source reports a rebuild cadence.
- Does append-only memory help (cos-kit) or hurt (Yegge)? The distinction drawn here (queried versus loaded into context) is an inference from the two descriptions, not something either source tested.
- If training does not reward maintainability (Horthy), which entropy controls stay necessary as models improve, and which will models absorb?
- How should a team decide which parts of its harness to delete after a model release? Four approaches are described (baconner's per-skill benchmarks, Xudong's one-at-a-time removal, Anthropic's prompt audit, Tw93's split between defaults and constraints). None reports how often a deleted rule had to come back. The closest are three single cases. In a reply to Tw93, one task in four got worse after about half the rules were deleted [Source: raw/HiTw93-2136827637171732903.md]. Hwee-Boon Yar lost a rule the day after cutting 118 lines, although an audit by the agent had come first [Source: raw/hboon-2136446863888801935.md]. Reza Rezvani, in a test copy, chose to put back one of 652 lines. The test scores had not shown the problem, but the search log had [Source: raw/nginitycloud-2137740950126403889.md]. A Google paper suggests that a log of why each edit was made helps an automated optimizer choose, on benchmarks [Source: raw/HowToPrompt__-2135020908515307987.md; image 2135020908515307987_0.jpg].
