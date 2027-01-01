---
title: "Criticisms and Open Debates"
type: wiki
tags: [criticism, debate, hype, definitions, human-review, dark-factory, evidence-quality, software-factory, hpma]
sources:
  - raw/tej-as-blog-ai-software-factories-were-a-mistake.md
  - raw/news-ycombinator-com-item-50859956.md
  - raw/news-ycombinator-com-item-50645541.md
  - raw/newsletter-posthog-com-p-software-factories.md
  - raw/youtube-7_kbBlaCQ9k.md
  - raw/youtube-EbZHAgYglbw.md
  - raw/simonwillison-net-2026-feb-7-software-factory.md
  - raw/law-stanford-edu-2026-02-08-built-by-agents-tested-by-agents-trusted-by-whom.md
  - raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md
  - raw/addyosmani-com-blog-software-factories.md
  - raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md
  - raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md
  - raw/youtube-SRhXgeNluIk.md
  - raw/youtube-hk0wDHSJ8nA.md
  - raw/youtube-dx9WXeDSg7I.md
  - raw/youtube-tnokpn0xs8c.md
  - raw/nowfound-app-launch-software-factory-security.md
  - raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md
  - raw/reddit-com-r-ai-agents-comments-1ykukgc-how-do-you-stop-a-promptinjecte.md
  - raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md
  - raw/poteto-2130046873268334977.md
  - raw/pauliusztin_-2133497938533884308.md
  - raw/news-ycombinator-com-item-50903585.md
  - raw/claude-dev-blog-our-prs-doubled-every-45-days.md
  - raw/hkarthik-2133617899084685604.md
  - raw/paradigm-xyz-writing-swarm-scaling-laws.md
  - raw/danrobinson-2134060291562561814.md
  - raw/anthropic-com-institute-scaling-agents.md
  - raw/galfrevn-com-articles-agent-swarm.md
  - raw/news-ycombinator-com-item-50902486.md
  - raw/jmwind-2133007274528379291.md
  - raw/hexudong08-2132838435173843139.md
  - raw/donnfelker-2134319178139984258.md
  - raw/omarsar0-2133944381535387959.md
  - raw/antigravity-2133353958206845109.md
  - raw/HowToPrompt__-2135020908515307987.md
  - raw/omarsar0-2135028777868730520.md
  - raw/zachlloydtweets-2133970569779638723.md
  - raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md
  - raw/poteto-2129382835240710394.md
  - raw/poteto-2131281895103385616.md
  - raw/poteto-2131281895103385616-parody-diagram.md
  - raw/youtube-cNn7L4-tmKs.md
  - raw/yage-ai-share-ade-orca-verification-before-concurrency-20261216.md
  - raw/sunyuzheng-2134418570889351257.md
  - raw/anthropic-com-research-redesigning-source-control.md
  - raw/claude-dev-blog-solving-code-review-at-anthropic.md
  - raw/JiachengSang-2135593889017057714.md
  - raw/kuanyu-2137904469585400292.md
  - raw/news-ycombinator-com-item-51080911.md
  - raw/reercetin-2138417352601469018.md
  - raw/JakeMRuth-2137226501023998063.md
  - raw/JakeMRuth-2138697964323319870.md
source_count: 53
status: draft
last_compiled: 2027-01-01
---

# Criticisms and Open Debates

The software factory idea draws criticism on five fronts: practitioners who built one and found the handoff back to the human broken; skeptics who say factories do not work, or are temporary harness work that better models will absorb; critics of the word itself, which has no agreed definition; a dispute over whether code can ship with no human review; and a credibility gap between the loudest claims (an investor letter, vendor launches, sponsored content) and the few measured results. Most critics accept the underlying techniques (automation loops, parallel agents, deterministic checks) and object to the lights-off end state, the framing, or the evidence.

## "Mine was a mistake": the practitioner critique

The sharpest critique comes from someone who built a factory and published how. Tejas Kumar's factory built his startup's product from 13 October: a `pm` agent ran a Linear board and handed tickets to as many coding agents as his token quota allowed. Eight weeks later the board had reached ticket 1,149, 70 tickets were "In Progress", 65 of those had not been touched in 10 days or more, and 43 for nearly three weeks. Status labels multiplied ("Built but held", "Pushed but not verified") until he could not tell which meant done [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md].

His diagnosis is that "the agents can write the code. The handoff back to the person is what doesn't work yet." Questions arrived without enough context to answer; agents waited on reversible decisions ("two-way doors") they could have made; and he did not trust what he had not seen run. A fix had existed: an "Owner decision" label with options and a recommendation got 19 of 21 decisions made, but none of the 700+ later tickets used it. His new rules: work in progress capped at three, agents make any reversible decision and report it in one line, every question answerable without opening anything. He calls the missing skill "middle agent management". He also cites Dex Horthy's "Why Software Factories Fail" ("the lights off factory does not work", because review still takes hours or days) and Peter Piekarczyk's argument that tinkering with the factory is more comfortable than building the product [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md].

Others echo the factory-as-hobby point. HN commenter conrs says his engineer friends have all built factories and none used them for software "not explicitly in service of the factory", and invokes the theory of constraints: the bottleneck is comprehension, not more coding [Source: raw/news-ycombinator-com-item-50645541.md]. Steve Yegge calls factories that build factories "naval gazing" [Source: raw/youtube-SRhXgeNluIk.md], and a commenter says many people spend "more tokens building their software factories than they are building software" [Source: raw/news-ycombinator-com-item-50859956.md].

## "It doesn't work" versus "it's harness work"

The Ask HN "Why doesn't Anthropic ship a software factory?" collected two different skeptical answers [Source: raw/news-ycombinator-com-item-50859956.md]:

- **It does not work.** maxrev17: "it doesn't work. That's why. If it did they'd have built and shipped one." The original poster's company mandated one; it pushes "more code than ever before" with the same quality problems and no more features. Others argue who writes the code "was never a bottleneck" and predict AI will make business software "better, not more"; another finds current factories weaker than a model, harness and human working together.
- **It is temporary.** tptacek: "'factories' are harness work", and Anthropic staff believe the action is in "compounding improvements to the models themselves". He offered a $100 charity bet that a frontier model will one-shot a software factory within 18 months. myk9001 adds that "elaborate crutches" around models go out of date within months.
- **Defenders.** Another commenter says their platform was built with a factory inside their own app; latentsea argues a factory is "control theory applied to software engineering", like CI/CD (continuous integration and delivery) for human teams, with parts "inedible to the model".

Donn Felker makes the "temporary" case on X: "The Software Factory hype will die off soon", because "The models will get so good that you won’t need a software factory". This is a forecast. It rests on Felker's experience of building agent systems that the next model release replaced. In replies Felker narrows it: "I’m not saying it’s useless", only that attention will move on, and factory products that work across several vendors' models are "coming very soon" [Source: raw/donnfelker-2134319178139984258.md].

Some of the replies separate the label from the parts underneath, and they name different parts as the ones that last. Others simply agree with Felker. The saved thread is missing its oldest replies [Source: raw/donnfelker-2134319178139984258.md]:

- **Controls.** kbat: "Smarter models kill prompt hacks, not OS primitives", meaning permission limits, isolation and saved state. Stefano Straus lists four things that outlived every label: tests the agent cannot quietly edit, a permission model, a log of what ran, and someone reading the diff.
- **Product definition.** WFScot says a factory is first a way to define and organize the products you want to build, and that the machinery behind it will keep getting simpler.
- **Nothing special.** Sergey Plisov agrees with Felker: factories "are just another harness", and the latest models no longer need them.

See [entropy-model-churn-and-the-bitter-lesson.md](entropy-model-churn-and-the-bitter-lesson.md) for the bitter-lesson argument in full.

Two December reports lend the skeptics some support: one is a small benchmark, the other a builder's impression. Paul Iusztin ran 90 trials of Claude Code (Opus 5.5) and reports that "a bare setup scored 95%, while a full-blown software factory scored 90%, at triple the price and agent coding time", although "deep down I wanted the software factory to win". The title and a later paragraph say instead that the factory doubled the cost, and the post does not reconcile the two figures [Source: raw/pauliusztin_-2133497938533884308.md]. The limits matter: most of the 90 trials did not test the factory, each combination ran three times, the work was one benchmark application, the factory was one published skill set, and the details sit in a longer piece that is not in this KB [Source: raw/pauliusztin_-2133497938533884308.md]. And ttul, building a factory inside a SaaS company, suspects, without giving measurements, that it is "currently slower" at creating pull requests than one person steering Claude Code by hand. ttul also says that it is "trending in the right direction" and worth the effort [Source: raw/news-ycombinator-com-item-50903585.md].

**Compiler analysis.** By this wiki's count, only about 6 of Iusztin's 90 trials are left over for the factory, and the article does not give the number [Source: raw/pauliusztin_-2133497938533884308.md]. The arithmetic is in [Agent Readiness](agent-readiness-preparing-the-codebase.md).

> CONTRADICTION: Iusztin's text says the factory cost "triple the price", while the title says "A Software Factory Doubled My Claude Code Bill" [Source: raw/pauliusztin_-2133497938533884308.md]. Check the full piece before quoting a ratio.

A wider benchmark study supports part of the "harness work" view. On 20 benchmarks outside coding, purpose-built agents significantly beat a general coding agent, Codex, on only 3 when each pair used the same backbone (main) model. One of the winning specialists also handed work to a smaller model. Codex was significantly better on 5, and the other 12 showed no significant difference. But in two sets of cases that Codex had missed, adding specialized tools or data (in one set) or workflow steps (in the other) recovered more than running Codex again did [Source: raw/JiachengSang-2135593889017057714.md]. The figures are in [Entropy, Model Churn and the Bitter Lesson](entropy-model-churn-and-the-bitter-lesson.md).

December added four more points for the skeptics, none of them a controlled study of a factory:

- **A swarm rebuilt the demo and not the product.** Kuan Yu gave 43 agents the written notes from a finished invoice-matching project, without its code. They rebuilt 30 of 33 product claims on sample invoices in six hours, "And they rebuilt 0% of what a customer actually pays for" [Source: raw/kuanyu-2137904469585400292.md].
- **The output is rarely shown.** On Hacker News, embedding-shape says that most of the time people share how a factory is built, "but never any outputs", and that the few results shown look "utterly broken" [Source: raw/news-ycombinator-com-item-51080911.md].
- **Manual tests remain.** coder-pm, who is building a Docker sandbox for Claude Code, has 6,081 tests and 4,386 planted bugs, and still tests by hand before every release [Source: raw/news-ycombinator-com-item-51080911.md].
- **Popular skills often did not help.** In RELAI's evaluation of six skills, 18 of 24 pairings with an agent setup gave fewer fixes ready to merge than no skill. The report calls the differences not statistically established [Source: raw/reercetin-2138417352601469018.md]. RELAI sells evaluation tools.

## Is "software factory" even a thing?

PostHog's newsletter (a vendor publication) says that since it is "just a metaphor, there's no actual criteria for what counts", and proposes a spectrum by how much code agents write and how closely humans review it [Source: raw/newsletter-posthog-com-p-software-factories.md]. Lauren Tan regrets an earlier remark that the term was a weasel word ("a bit too harsh"; the X post itself called it "a meaningless weasel word" [Source: raw/poteto-2130046873268334977.md]) but still finds it "very ambiguous": "I'm against the term", not the concept. Her hot take is that "a factory is just an automation", and the order matters: "you don't want to just automate a loop that produces slop", or you get "a thousand pull requests that are all crap" [Source: raw/youtube-7_kbBlaCQ9k.md]. Linear CEO Karri Saarinen likewise says factories "are just automations" of specific work (bug fixing, removing stale feature flags) and objects to talk of a "mystical black box" where enough tokens produce amazing software [Source: raw/youtube-EbZHAgYglbw.md]. HN commenters call it "a buzzword for 'thought leaders'" and compare it to calling a doctor's practice a "healthcare factory" [Source: raw/news-ycombinator-com-item-50859956.md]. Kumar reports that 16 of 33 main-stage talks at one summit used the word [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md]. See [what-is-a-software-factory.md](what-is-a-software-factory.md).

Tan also objects to the structure, not only the word. On December 6, a day before the "weasel word" post, she wrote that "centralized software factories are planned economies" and advised to "bet on individual excellence instead". She explained in a reply that she means factories where a CTO or VP "decides how work gets done": "engineers should define core infra, not management" [Source: raw/poteto-2129382835240710394.md].

Two newer voices object to the name. Jake Ruth, an engineer at PostHog, calls the aim of a fully automated factory "just a trap" [Source: raw/JakeMRuth-2137226501023998063.md]. Ruth says the name makes people think that it "just does everything", and prefers "My engineering cockpit" [Source: raw/JakeMRuth-2138697964323319870.md]. On Hacker News, mandeepj says of one published personal factory: "It's a glorified CI/CD pipeline" [Source: raw/news-ycombinator-com-item-51080911.md].

Five days later she posted "introducing software factories as code" with a QR code [Source: raw/poteto-2131281895103385616.md]. The code opens a diagram that is a joke about over-built factories, and it works as a list of warning signs [Source: raw/poteto-2131281895103385616-parody-diagram.md]:

| In the parody | The real problem |
|---|---|
| A customer's checkout bug is triaged as out of scope | The factory serves itself, not users |
| A VP reads a post and orders a factory | No work type or baseline was chosen |
| The Spec Reviewer Agent "approves own PR" | The maker grades its own work |
| The eval harness "grades yaml formatting" | Checks measure form, not behavior |
| "10,000 PRs merged" and a "99.4% Rigor Score" | Volume and scores stand in for results |
| A sub-factory generator feeds a meta-factory | Layers are added before the first one works |
| The product gets the "last 2m if time" of a 48-person meeting | Coordination crowds out the product |

**Compiler analysis.** The right-hand column is our reading. The diagram has no commentary of its own.

## No human review: dark, dim or hybrid?

StrongDM's charter says "Code must not be written by humans" and "Code must not be reviewed by humans" [Source: raw/simonwillison-net-2026-feb-7-software-factory.md]. Simon Willison finds the second rule the most interesting and asks how it could be sensible given how prone models are to "inhuman mistakes"; part of StrongDM's answer, scenarios used as holdout sets the coding agents cannot see, he calls "fascinating", and its simulated clones of third-party services made "the strongest impression" on him [Source: raw/simonwillison-net-2026-feb-7-software-factory.md]. Stanford CodeX notes that StrongDM's agents once wrote `return true` to pass tests, that AI-as-judge satisfaction scoring is circular ("the builder and the inspector share the same blind spots"), and that the real risk is "when it fails, nobody will know why" [Source: raw/law-stanford-edu-2026-02-08-built-by-agents-tested-by-agents-trusted-by-whom.md].

> CONTRADICTION: StrongDM treats human review as something to eliminate [Source: raw/simonwillison-net-2026-feb-7-software-factory.md]. Sonar's sponsored piece argues for a "dim" factory where humans decide up front what the software must do and what the agent may change, and deterministic checks can "stop the line" [Source: raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md]. Addy Osmani says a dark factory piles up comprehension debt "with the tests green the whole way" [Source: raw/addyosmani-com-blog-software-factories.md]. Sonar also undercuts review as the fallback: in Wharton research people followed AI advice 80% of the time even when it was wrong [Source: raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md]. The disagreement is not review versus no review but where human judgment sits: on every diff, at specification and risk gates, or nowhere.

Who answers for unreviewed code is open. Stanford finds current liability, disclosure and contract practice unprepared [Source: raw/law-stanford-edu-2026-02-08-built-by-agents-tested-by-agents-trusted-by-whom.md], and an HN commenter puts it plainly: "Selling a tool is one thing. Owning the outcome is another" [Source: raw/news-ycombinator-com-item-50859956.md]. See [verification-and-review.md](verification-and-review.md) and [factory-security-and-governance.md](factory-security-and-governance.md).

The debate now has more data on both sides. Anthropic says about a third of its changes merge with no human review, with reverts per 1,000 changes down by two thirds since June [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md]; this is a vendor's figure, and it leaves out bugs repaired by a follow-up fix. From the other direction, Karthik Hariharan admits that keeping a human approval step did not keep a human in the loop: "I never look at any of the code before approving it" [Source: raw/hkarthik-2133617899084685604.md]. A nominal reviewer is weaker than either position assumes.

Automated review has costs of its own, and Anthropic's engineers describe two. Adversarial review, where an agent looks for ways to attack the work, is "incredibly effective in many ways" but "can also be myopic": one such review distrusted another internal service, and Claude answered with "excessive validation and complexity" [Source: raw/anthropic-com-research-redesigning-source-control.md]. And an agent author and an agent reviewer can go on without end; one change went through more than fifty rounds overnight [Source: raw/claude-dev-blog-solving-code-review-at-anthropic.md]. In the source control team, people still review every change, for its intent and not line by line, and often have to tell Claude "no" [Source: raw/anthropic-com-research-redesigning-source-control.md].

## One factory or a fleet?

Skeptics argue a single agent with built-in subagents does most of what large fleets do, at lower cost [Source: raw/news-ycombinator-com-item-50645541.md]; JustFinishedBSG notes the people who used to say nine women cannot make a baby in a month now push "token-guzzling, multi-agent workflows" [Source: raw/news-ycombinator-com-item-50645541.md]. A speaker in a JetBrains interview has seen organizations mandate one factory for all engineers and later call it "a mistake" [Source: raw/youtube-hk0wDHSJ8nA.md]. Snowflake's Vivek Raghunathan warns "using tokens is not the goal" [Source: raw/youtube-dx9WXeDSg7I.md]. Details in [multi-agent-coordination-failure-modes.md](multi-agent-coordination-failure-modes.md).

Larger experiments have since arrived. Paradigm found that "Swarms outperformed fleets across the difficulty levels and swarm sizes we tested", where a fleet is many agents running independently with the best result kept, on one optimization task. On hard targets, its swarms sometimes got there both faster and more cheaply than one agent running for a long time. The evidence is weaker against a relay, which is one long chain of short-lived agents. Paradigm saw signs that four relays in parallel can beat a single long relay at high spending: they edged ahead after about $350. But it says the sample was small and this finding was not statistically significant (p between 0.31 and 0.46) [Source: raw/paradigm-xyz-writing-swarm-scaling-laws.md]. A commenter replied that, apart from speed, any benefits come "from better context management", and later added "maybe i should read the thing" [Source: raw/danrobinson-2134060291562561814.md]. Anthropic finds that larger teams finish sooner but says smaller ones "can eventually match" them, and that on one task a better model beat a bigger team [Source: raw/anthropic-com-institute-scaling-agents.md]. One builder reports an early limit in daily work: Galfré runs at most four parallel slices, because beyond that verifying and merging becomes the bottleneck [Source: raw/galfrevn-com-articles-agent-swarm.md]. The skeptics' best evidence is a Cambridge and Google benchmark paper: on the newest models tested, Sonnet 5 and Gemini 3.8 Flash, a tuned single agent matched or beat every multi-agent system, given the same compute. A multi-agent system beat the best single agent only on older or weaker models, Sonnet 4.6 and Qwen3-235B [Source: raw/omarsar0-2133944381535387959.md; image 2133944381535387959_0.jpg]. A reply citing the paper says its authors do not present this as a broad case against multi-agent systems: on the two newest models, subagents running in parallel shortened the slowest runs, at a higher cost [Source: raw/omarsar0-2133944381535387959.md]. The figures are in [Multi-Agent Coordination Failure Modes](multi-agent-coordination-failure-modes.md). A Salesforce AI Research benchmark paper gives each side something: on one benchmark, eight workers beat one by 32% with Qwen3.8-27B and by 19% with GLM-5.3-Flash. But agents wrote competing file versions in up to 77% of tasks and checked each other's work while running in fewer than 9%, and the first page does not say whether the single worker got equal compute [Source: raw/omarsar0-2135028777868730520.md; image 2135028777868730520_0.jpg].

Orca, an app for running many agents, restarted this argument in December. Its CEO went from about 400 agents in September to about 100 in December because newer models needed fewer rounds [Source: raw/youtube-cNn7L4-tmKs.md]. An article from the community that hosted the livestream argues that teams should automate verification before they add agents, and says the author found almost no named company other than Orca that has published an account of shipping a complex product with dozens of top-level agents [Source: raw/yage-ai-share-ade-orca-verification-before-concurrency-20261216.md]. One host, who discloses an investment in Orca, says most people do not have 100 things to do [Source: raw/sunyuzheng-2134418570889351257.md]. See [Persistent Bot Workspaces: Orca and What to Copy](persistent-bot-workspaces-orca.md).

## Hype versus evidence

The most-cited HPMA (highly persistent multi-agent) numbers come from the Situational Awareness letter, an investor letter from a fund that holds AI positions; its spend figures are largely the fund's own estimates, while it attributes the agent-hours, merged-code and OpenAI agent-workday figures to the labs' disclosures [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md]. Checks on that and adjacent claims:

| Claim | Check | Source |
|---|---|---|
| The letter's major claims | A FourWeekMBA claim check rated 3 of 12 as matching filings, 2 contradicted or overstated, 7 forecasts or fund estimates (search snippet only) | [Source: raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md] |
| Average Anthropic researcher has 12x uplift (Anthropic internal survey, as cited in the letter) | The letter itself notes that METR thinks these self-assessments are overestimates. METR doubts that employees adjust correctly for Amdahl's law, which says that the parts of a job AI does not speed up limit the total gain | [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md] |
| patio11: Stripe minions code and merge thousands of PRs weekly | HN's daylily: Stripe's own post says they are "human-reviewed" | [Source: raw/news-ycombinator-com-item-50645541.md] |
| The fund's track record | The letter itself reports a 65.0% net loss in Q3, including a 67% net drawdown in July, but still a net gain, at the end of Q3, of 88.5% for 2026 and 477.6% since the fund launched in November 2024 (the fund's own figures) | [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md] |
| Sonar: 5% of developers and engineering managers use agentic software factories, and 34% expect their teams to adopt them within a year | Sponsored content, no study named | [Source: raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md] |
| Anthropic: agent teams speed up research and code (vendor report) | The report itself says message and code volume overstates productivity; HN readers add that counting agent-to-agent chat inflates the shares | [Source: raw/anthropic-com-institute-scaling-agents.md], [Source: raw/news-ycombinator-com-item-50902486.md] |
| Shopify: bad and worst incidents per 10,000 merged PRs (four-week rolling) fell as weekly PRs rose | Replies: smaller, more numerous PRs lower the ratio by themselves. The post states no incident count, but its chart implies one (see below the table) | [Source: raw/jmwind-2133007274528379291.md; image 2133007274528379291_0.jpg] |
| Anthropic: reverts per 1,000 merged changes fell two thirds while merges rose more than sevenfold (vendor report) | The rate fell, but the number of reverts rose (see below the table), and "Fix-forwards are not counted as reverts" | [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md] |
| A popular prompt pack raises output quality | One user replayed three of their own past conversations, with a simulated user answering the agent's questions from what the real one had said. Two blind judges scored a plain request 7.3 on average against 6.0 for the full routine, "at a tenth of the time and cost". Each setup ran once per task, and the judges split on one task | [Source: raw/hexudong08-2132838435173843139.md] |
| Google: agents in its Antigravity product sped up 9 of 10 simulation engines, "up to 54% faster" (vendor post) | A reply says Google's own blog reports up to 54% less time, which is a different figure; the post does not say how much people edited the 63 merged PRs. See [case studies](case-studies-and-implementations.md) | [Source: raw/antigravity-2133353958206845109.md] |
| "Google DeepMind solved the biggest problem in self-improving AI" (X post) | Moving a harness tuned for Opus to Gemini lowered the score on workspace tasks to 68.41, below the untuned harness's 73.89. The headline jump came from further optimization: 84.75 with SIM (the paper's log of past edits) against 73.42 without it. By a reply's account that is one run per setup, with token and runtime costs not matched. A separate coding experiment with ten source runs found SIM ahead of continuing without it by 2.36 points on average. See [the outer loop](outer-loop-improving-the-factory.md) | [Source: raw/HowToPrompt__-2135020908515307987.md; image 2135020908515307987_0.jpg] |
| "By the end of 2027, software factories will be self-improving" (Zach Lloyd, CEO of Warp, which sells a factory platform) | A forecast with no results attached. Replies warn that a factory able to edit its own checks can loosen them. See [the outer loop](outer-loop-improving-the-factory.md) | [Source: raw/zachlloydtweets-2133970569779638723.md], [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md] |
| Permit.io "Software Factory Security" | A launch listing written by AI from the vendor's page; rated low originality in a crowded field | [Source: raw/nowfound-app-launch-software-factory-security.md] |

**Compiler analysis.** A rate per change can fall while the count behind it rises, so both rate claims need the count. Anthropic's rate of 4.9 reverts per 1,000 on 13,362 merges in June is about 65 reverts. Its 1.6 per 1,000 on 100,788 merges in October is about 161, roughly 2.5 times as many [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md]. Shopify's chart goes the other way. Its rate is a four-week rolling figure, so this estimate uses four-week totals of merged PRs. In mid-November 2025 the chart shows about 3.05 bad and worst incidents per 10,000 PRs on about 49,000 PRs in four weeks, or roughly 15 incidents. In November 2026 it shows 0.08 on about 260,000 PRs, or roughly 2. That averages about 3.7 incidents a week against 0.5. The rate fell about 38-fold while PRs rose about 5-fold, so the growth in PRs does not explain the whole drop. The size of the drop depends on the starting week, and mid-November 2025 is close to the chart's highest rate. From the low in early July 2025 (about 0.77 on about 52,000 PRs in four weeks, or roughly 1 incident a week), the rate fell about 10-fold and the weekly count about halved. That halving is about 4 incidents in four weeks against about 2, too few to rule out chance. The Shopify numbers are approximate, because most are read off the chart [Source: raw/jmwind-2133007274528379291.md; image 2133007274528379291_0.jpg].

patio11 discloses that he consults for the fund, and while urging readers to try multiagent coding asks them to "resist the temptation to root your local grader or Goodhart yourself" [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md]. The best-measured evidence is small and self-reported: Kumar's board export [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md], the 1,070-run coordination log [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md], and Aegis's 36 of 43 attacks blocked with 5 of 15 normal requests wrongly blocked [Source: raw/reddit-com-r-ai-agents-comments-1ykukgc-how-do-you-stop-a-promptinjecte.md]. Raghunathan concedes that outcome evidence at Snowflake is still "anecdotal" while inputs are measured [Source: raw/youtube-dx9WXeDSg7I.md].

Not everyone is skeptical of safety controls either: one speaker in Florian Buetow's conversation says agents "don't make that many mistakes nowadays" and the security case "sounds good on paper" [Source: raw/youtube-tnokpn0xs8c.md].

## Open debates in one place

1. **Do factories work?** Kumar says "not yet, in my experience"; Snowflake, patio11 and Anthropic report wins, mostly anecdotal or unaudited; Iusztin's small benchmark found a bare setup cheaper and slightly better.
2. **Durable or temporary?** Harness work absorbed by models (tptacek, Felker), or a control layer models cannot eat (latentsea, Osmani)?
3. **Where does human judgment sit?** Every diff (PostHog skims 80%), specification and risk gates (Sonar, Qodo-style one-way doors), or nowhere (StrongDM)? Anthropic's answer is by policy: about a third of changes get no human review, and some areas always do.
4. **One agent or a fleet?** Practitioners mostly favor a primary agent with short-lived subagents; the letter envisions persistent virtual departments.
5. **Who is accountable** when code no human read fails?
6. **Is more code worth it?** If customers want stability and quality rather than more features (as the Ask HN poster says of his own), factory throughput may be the wrong target.

## Sources

- [raw/tej-as-blog-ai-software-factories-were-a-mistake.md](../raw/tej-as-blog-ai-software-factories-were-a-mistake.md): Daiku board data, handoff diagnosis, new rules, Horthy and Piekarczyk critiques, summit word count.
- [raw/news-ycombinator-com-item-50859956.md](../raw/news-ycombinator-com-item-50859956.md): "it doesn't work", "harness work", the $100 bet, buzzword and accountability comments.
- [raw/news-ycombinator-com-item-50645541.md](../raw/news-ycombinator-com-item-50645541.md): factory-as-hobby, theory of constraints, Stripe correction, fleet skepticism.
- [raw/newsletter-posthog-com-p-software-factories.md](../raw/newsletter-posthog-com-p-software-factories.md): no criteria, spectrum framing (vendor newsletter).
- [raw/youtube-7_kbBlaCQ9k.md](../raw/youtube-7_kbBlaCQ9k.md): Lauren Tan on the term and on automating slop (transcript).
- [raw/youtube-EbZHAgYglbw.md](../raw/youtube-EbZHAgYglbw.md): Saarinen's "just automations" view (transcript).
- [raw/simonwillison-net-2026-feb-7-software-factory.md](../raw/simonwillison-net-2026-feb-7-software-factory.md): StrongDM's no-review rules and Willison's reaction.
- [raw/law-stanford-edu-2026-02-08-built-by-agents-tested-by-agents-trusted-by-whom.md](../raw/law-stanford-edu-2026-02-08-built-by-agents-tested-by-agents-trusted-by-whom.md): AI-as-judge circularity, liability gap.
- [raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md](../raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md): dim factory alternative, Wharton finding, adoption stats (sponsored by Sonar).
- [raw/addyosmani-com-blog-software-factories.md](../raw/addyosmani-com-blog-software-factories.md): comprehension debt in dark factories.
- [raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md](../raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md): disclosure, Goodhart warning.
- [raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md](../raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md): headline claims, the METR caveat and the fund's own returns (investor letter).
- [raw/youtube-SRhXgeNluIk.md](../raw/youtube-SRhXgeNluIk.md): factories that build factories (transcript).
- [raw/youtube-hk0wDHSJ8nA.md](../raw/youtube-hk0wDHSJ8nA.md): discarded factory mandates (transcript).
- [raw/youtube-dx9WXeDSg7I.md](../raw/youtube-dx9WXeDSg7I.md): tokens are not the goal; outcome evidence anecdotal (transcript).
- [raw/youtube-tnokpn0xs8c.md](../raw/youtube-tnokpn0xs8c.md): skepticism of security emphasis (transcript).
- [raw/nowfound-app-launch-software-factory-security.md](../raw/nowfound-app-launch-software-factory-security.md): AI-written vendor listing as an example of evidence quality.
- [raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md](../raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md): measured field report.
- [raw/reddit-com-r-ai-agents-comments-1ykukgc-how-do-you-stop-a-promptinjecte.md](../raw/reddit-com-r-ai-agents-comments-1ykukgc-how-do-you-stop-a-promptinjecte.md): measured guard-layer results.
- [raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md](../raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md): FourWeekMBA claim check (search snippet).
- [raw/poteto-2130046873268334977.md](../raw/poteto-2130046873268334977.md): Lauren Tan's "weasel word" post (X post)
- [raw/pauliusztin_-2133497938533884308.md](../raw/pauliusztin_-2133497938533884308.md): a 90-run benchmark on one app; by this wiki's count, only about 30 runs compared a bare setup with skills, docs and a factory, and the rest compared two stacks on the bare setup (X article)
- [raw/news-ycombinator-com-item-50903585.md](../raw/news-ycombinator-com-item-50903585.md): HN thread on loop engineering: critics, testing practice and a factory builder's account
- [raw/claude-dev-blog-our-prs-doubled-every-45-days.md](../raw/claude-dev-blog-our-prs-doubled-every-45-days.md): how Anthropic decides which PRs skip human review, with revert rates (vendor)
- [raw/hkarthik-2133617899084685604.md](../raw/hkarthik-2133617899084685604.md): builder who approves production PRs without reading them (X post)
- [raw/paradigm-xyz-writing-swarm-scaling-laws.md](../raw/paradigm-xyz-writing-swarm-scaling-laws.md): relay and swarm experiments, over $75,000 of runs (Paradigm)
- [raw/danrobinson-2134060291562561814.md](../raw/danrobinson-2134060291562561814.md): X post on the swarm experiments, with replies disputing the cause
- [raw/anthropic-com-institute-scaling-agents.md](../raw/anthropic-com-institute-scaling-agents.md): Anthropic's internal data on agent teams (vendor, about itself)
- [raw/galfrevn-com-articles-agent-swarm.md](../raw/galfrevn-com-articles-agent-swarm.md): model ladder, cross-provider review, spending cap and report format (builder's article)
- [raw/news-ycombinator-com-item-50902486.md](../raw/news-ycombinator-com-item-50902486.md): HN thread criticizing Anthropic's agent-scaling report
- [raw/jmwind-2133007274528379291.md](../raw/jmwind-2133007274528379291.md): Shopify chart of PR velocity and incidents per 10k PRs (X post)
- [raw/hexudong08-2132838435173843139.md](../raw/hexudong08-2132838435173843139.md): small blind test of a prompt pack against a plain request (X post)
- [raw/donnfelker-2134319178139984258.md](../raw/donnfelker-2134319178139984258.md) — forecast that the factory hype will fade, and the replies; some repliers promote their own factory products (X post)
- [raw/omarsar0-2133944381535387959.md](../raw/omarsar0-2133944381535387959.md) — Cambridge and Google paper comparing one agent with multi-agent systems (X post and image of the paper's first page)
- [raw/antigravity-2133353958206845109.md](../raw/antigravity-2133353958206845109.md) — Google promoting its Antigravity product, with skeptical replies (vendor X post)
- [raw/HowToPrompt__-2135020908515307987.md](../raw/HowToPrompt__-2135020908515307987.md) — headline claim about Self-Improvement Memory, and the setup details in a reply (X post)
- [raw/omarsar0-2135028777868730520.md](../raw/omarsar0-2135028777868730520.md) — Salesforce AI Research paper on gains and waste in coding swarms (X post and image of the paper's first page)
- [raw/zachlloydtweets-2133970569779638723.md](../raw/zachlloydtweets-2133970569779638723.md) — forecast of self-improving factories by the CEO of a factory vendor, with skeptical replies (X post)
- [raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md](../raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md) — Zach Lloyd's role at Warp
- [raw/poteto-2129382835240710394.md](../raw/poteto-2129382835240710394.md) — Lauren Tan on centralized factories and pstack
- [raw/poteto-2131281895103385616.md](../raw/poteto-2131281895103385616.md) — the "software factories as code" post (satire)
- [raw/poteto-2131281895103385616-parody-diagram.md](../raw/poteto-2131281895103385616-parody-diagram.md) — the parody diagram decoded from its QR code (satire)
- [raw/youtube-cNn7L4-tmKs.md](../raw/youtube-cNn7L4-tmKs.md) — notes on the Orca CEO's livestream, from a written recap (vendor)
- [raw/yage-ai-share-ade-orca-verification-before-concurrency-20261216.md](../raw/yage-ai-share-ade-orca-verification-before-concurrency-20261216.md) — argument for verification before concurrency (labelled AI generated)
- [raw/sunyuzheng-2134418570889351257.md](../raw/sunyuzheng-2134418570889351257.md) — livestream host's summary and critical replies (discloses an investment)
- [raw/anthropic-com-research-redesigning-source-control.md](../raw/anthropic-com-research-redesigning-source-control.md) — where adversarial review went wrong at Anthropic (vendor)
- [raw/claude-dev-blog-solving-code-review-at-anthropic.md](../raw/claude-dev-blog-solving-code-review-at-anthropic.md) — a review loop that ran more than fifty rounds (vendor)
- [raw/JiachengSang-2135593889017057714.md](../raw/JiachengSang-2135593889017057714.md) — purpose-built agents against a general coding agent (thread by one of the paper's authors)
- [raw/kuanyu-2137904469585400292.md](../raw/kuanyu-2137904469585400292.md) — two months of failed agent builds, and a 43-agent rebuild that missed what customers pay for (X article)
- [raw/news-ycombinator-com-item-51080911.md](../raw/news-ycombinator-com-item-51080911.md) — commenters on "My Little Software Factory": show the output, and manual tests that remain (HN thread; the article is not held)
- [raw/reercetin-2138417352601469018.md](../raw/reercetin-2138417352601469018.md) — second-hand report of a vendor's test of six popular skills (X post)
- [raw/JakeMRuth-2137226501023998063.md](../raw/JakeMRuth-2137226501023998063.md) — full automation as a trap (X post)
- [raw/JakeMRuth-2138697964323319870.md](../raw/JakeMRuth-2138697964323319870.md) — why the name misleads (X post)

## Related

- [Getting Started Playbook: Building Your First Software Factory](getting-started-playbook.md) — a build plan that takes these critiques into account
- [What Is a Software Factory?](what-is-a-software-factory.md) — definitions the critics are reacting to
- [Entropy, Model Churn and the Bitter Lesson](entropy-model-churn-and-the-bitter-lesson.md) — the "harness work" argument and its rebuttal
- [Verification and Review](verification-and-review.md) — the dark versus dim review debate in practice
- [Human Attention and Approval Gates](human-attention-and-approval-gates.md) — Kumar's handoff failure and fixes
- [HPMA: Highly Persistent Multi-Agent Models](hpma-highly-persistent-multi-agent-models.md) — the letter's claims in context
- [Case Studies and Implementations](case-studies-and-implementations.md) — the implementations behind the claims
- [HPMA Runtime Design](hpma-runtime-design.md) — the machinery fleet skeptics question
- [Economics, Org Change and the Human Role](economics-org-change-and-the-human-role.md) — cost and output figures behind the hype-versus-evidence table
- [The Outer Loop: Improving the Factory](outer-loop-improving-the-factory.md) — how to test a harness change before trusting it
- [Multi-Agent Coordination Failure Modes](multi-agent-coordination-failure-modes.md) — the evidence on one agent against a fleet
- [Persistent Bot Workspaces: Orca and What to Copy](persistent-bot-workspaces-orca.md) — the evidence behind the 100-agent argument
- [Building an AI Code Review Bot and Reducing AI Slop](ai-code-review-bot-and-slop.md) — how to keep an automated reviewer from running without end

## Open Questions

- Horthy's "Why Software Factories Fail" and Piekarczyk's essay are known here only through Kumar's summary; both should be ingested.
- The FourWeekMBA claim check returned 403; which 3 claims matched filings and which 2 were contradicted is unknown.
- Will tptacek's 18-month bet (a frontier model one-shotting a software factory) resolve, and how would anyone judge it?
- No public source reports a lights-off factory's defect or incident rate over time. Anthropic's revert rate is the closest, but it mixes reviewed and unreviewed changes and excludes fix-forwards.
