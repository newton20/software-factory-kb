---
title: "Economics, Org Change and the Human Role"
type: wiki
tags: [economics, token-costs, productivity, org-design, engineer-role, mental-load, adoption, software-factory, hpma]
sources:
  - raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md
  - raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md
  - raw/simonwillison-net-2026-feb-7-software-factory.md
  - raw/youtube-dx9WXeDSg7I.md
  - raw/youtube-SRhXgeNluIk.md
  - raw/youtube-LJawI1UspTw.md
  - raw/youtube-hk0wDHSJ8nA.md
  - raw/youtube-tnokpn0xs8c.md
  - raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md
  - raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md
  - raw/drawsolve-com-blog-building-with-ai.md
  - raw/news-ycombinator-com-item-50754860.md
  - raw/news-ycombinator-com-item-50645541.md
  - raw/news-ycombinator-com-item-50859956.md
  - raw/newsletter-posthog-com-p-software-factories.md
  - raw/tej-as-blog-ai-software-factories-were-a-mistake.md
  - raw/addyosmani-com-blog-software-factories.md
  - raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md
  - raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md
  - raw/news-ycombinator-com-item-50903585.md
  - raw/pauliusztin_-2133497938533884308.md
  - raw/UberEng-2133247173173408237.md
  - raw/galfrevn-com-articles-agent-swarm.md
  - raw/claude-dev-blog-our-prs-doubled-every-45-days.md
  - raw/anthropic-com-institute-scaling-agents.md
  - raw/jmwind-2133007274528379291.md
  - raw/poteto-2133398629218210138.md
  - raw/build-2132587857533690062.md
  - raw/bcherny-2133385146942529738.md
  - raw/omarsar0-2133944381535387959.md
  - raw/youtube-cNn7L4-tmKs.md
  - raw/borischerny-com-ai-2026-12-21-software-singularity-html.md
  - raw/bcherny-2135160262756123032.md
  - raw/claude-com-resources-articles-agentic-coding-is-straining-ci-heres-how-.md
  - raw/anthropic-com-research-redesigning-source-control.md
  - raw/0xkvro-2135740702583599275.md
  - raw/ArtificialAnlys-2136162065693966674.md
  - raw/noahevans-2135839857742139567.md
  - raw/news-ycombinator-com-item-51030851.md
  - raw/hexudong08-2138545081485590529.md
  - raw/kuanyu-2137904469585400292.md
source_count: 41
status: draft
last_compiled: 2027-01-01
---

# Economics, Org Change and the Human Role

Factory economics in the sources look like this: inference spend per engineer is high and climbing (from hundreds of dollars per task to seven figures a month for the heaviest users), code volume rises by large multiples, but delivered value rises far less because review, CI (continuous integration) and human decisions become the bottleneck. Organizations that report success describe a staged journey (faster inner loop, then release, then product process, then org design), smaller and flatter teams, and engineers who supervise factories instead of writing code. The human cost shows up as decision fatigue: the agents remove the routine work and leave "nothing but hard decisions" [Source: raw/drawsolve-com-blog-building-with-ai.md]. Most headline numbers come from an investor letter, vendors, sponsored content or interviews, so treat them as claims.

## What it costs

| Data point | Context | Source type | Source |
|---|---|---|---|
| $823 for 42 PRs, 8,600 changed lines, 161 files, in about a day; 80% off deploy latency | patio11 on a system he first saw that day | Personal essay; author consults for the fund | [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md] |
| $1,700,000 of inference "This October" | GRIMM's lead engineer at Situational Awareness | Same essay | [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md] |
| "At least $1,000 on tokens today per human engineer" | StrongDM's stated daily benchmark. Simon Willison says that if the patterns really add $20,000 a month per engineer, they are "far less interesting" to him | Blog post | [Source: raw/simonwillison-net-2026-feb-7-software-factory.md] |
| One engineer with $10,000 of tokens solving performance and compiler problems | Snowflake's Vivek Raghunathan | Interview transcript | [Source: raw/youtube-dx9WXeDSg7I.md] |
| About $5,000/month inference plus $5,000 cloud, 22 subscription accounts; API equivalent roughly $1.5M/year | Steve Yegge's Gas Town/Wheelhouse factory; his agents asked for 55 accounts | Talk transcript (numbers may be mis-captioned) | [Source: raw/youtube-SRhXgeNluIk.md] |
| Token spend by lab employees roughly doubling every month; an estimated ~$1-5M/month per Anthropic employee including autonomous sessions, valued at list prices, not at what the lab pays | Situational Awareness Letter 5 | Investor letter; fund's own estimates | [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md] |
| Agents logging 6 hours per human work hour at Anthropic (19 per researcher hour) by late August; OpenAI research at 8 agent-workdays per human workday | Same letter. It says Anthropic published its figures, which count interactive sessions only, and it puts OpenAI's figure on a 40-hour workweek basis | Investor letter | [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md] |
| Over $100,000 a month if billed at API prices | ttul's own figure for their factory at an infrastructure SaaS company. ttul says model providers "began to complain" about how it used tokens, and that subsidized developer plans are not meant for factory use | HN comment | [Source: raw/news-ycombinator-com-item-50903585.md] |
| About $560 of subscription usage for 90 benchmark runs on one application, most of which did not test a factory (see below the table). In a build from scratch, a factory setup cost two or three times as much as a bare one (the article gives both figures) and scored lower, 90% against 95% | Paul Iusztin's test of Claude Code setups | Builder's article | [Source: raw/pauliusztin_-2133497938533884308.md] |
| More than a 5x spread in cost per task among seven models tied for first | Uber's benchmark on its own Go code. Uber says enterprise rates vary, and that its costs for some vendors are lower bounds, worked out as list price times tokens used | Company engineering post | [Source: raw/UberEng-2133247173173408237.md] |
| Over $5,000 in tokens in two months, for six rebuilds that still matched no invoice sets on a real scan | Kuan Yu's first versions of an invoice-matching app for a client | Builder's article | [Source: raw/kuanyu-2137904469585400292.md] |

**Compiler analysis.** Iusztin's article does not say how many of the 90 runs used the factory. It describes 24 runs that compared setups with and without skills, MCP servers (tool connections) and docs: 4 setups, 2 software stacks, 3 runs each. It describes 60 more that added features or fixed bugs with the bare setup only: 10 tasks, 2 stacks, 3 runs each. That leaves about 6 runs for the factory. A gap of 5 points on so few runs is weak evidence [Source: raw/pauliusztin_-2133497938533884308.md].

Yegge's summary: "every problem is a fuel problem". Smarter agents, more agents and even treating agents better all cost tokens, and flat-rate $200 plans are the labs' loss leader ("Costco hot dog") [Source: raw/youtube-SRhXgeNluIk.md]. On HN, georgemcbay read the $1.7M figure as the price of entry to "the future of coding", while mortsnort replied that it is GRIMM's inference across thousands of agents, not the cost of building such a tool [Source: raw/news-ycombinator-com-item-50645541.md]. The letter argues the spend pays for itself at the fund ("the ROI is clearly there") and reports a team member who ramped token spend 10x over a few months [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md]. A FourWeekMBA claim check of the letter, known only from a search snippet, rated 3 of 12 major claims as matching filings [Source: raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md].

Cost control is mostly about routing and planning. Paul Iusztin found that with a weak plan "Sonnet on high reasoning out-cost Opus on the same task", because "total cost is tokens × price, not model tier" [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md]. JetBrains CEO Kirill Skrygan expects "token pressure" for years because factories and 24/7 meta-agents grow consumption faster than hardware efficiency; he argues labs whose main revenue is cloud compute care about customers' token efficiency only because open models and cost-conscious buyers force them to (otherwise it would be "turkeys vote for Thanksgiving") [Source: raw/youtube-hk0wDHSJ8nA.md]. Buetow expects hard guardrails to persist partly because they let cheaper open-weight models do the work [Source: raw/youtube-tnokpn0xs8c.md]. An X post claims a factory gives "full transparency of where the AI tokens are going" (research dump only) [Source: raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md].

Measured data now backs the routing advice. Uber scored 19 models on 1,075 tasks taken from its own merged pull requests and concluded that "List price doesn't tell you what a task costs": one model lists at twice the price of another and costs less per task because it reads about half as many tokens. On the Go repository, the only one where effort levels were compared (363 of the 1,075 tasks), Opus 5.5 at medium effort scored within the margin of error of its best setting "at a seventh of the cost". The judge is itself a Claude model, and results are as of 7 November 2026 [Source: raw/UberEng-2133247173173408237.md]. Galfré starts every task on the model that uses the least of their subscription quota and moves it up a ladder only after failure. A ledger values the usage at list prices and stops new runs at 25 dollars per repository, so the cap is not an actual bill [Source: raw/galfrevn-com-articles-agent-swarm.md]. Noah Evans's personal triage app routes by difficulty as well, and favors accounts that have usage left and a limit that resets soon. Evans gives no savings figure [Source: raw/noahevans-2135839857742139567.md]. The number of agents matters too. In a Cambridge and Google benchmark paper, a single tuned agent on the newest models tested, Sonnet 5 and Gemini 3.8 Flash, matched or beat the benchmark scores of every multi-agent system given the same compute, usually for less money and at best for a third of the cost. A multi-agent system outscored the best single agent only on older or weaker models, Sonnet 4.6 and Qwen3-235B [Source: raw/omarsar0-2133944381535387959.md; image 2133944381535387959_0.jpg]. See [multi-agent-coordination-failure-modes.md](multi-agent-coordination-failure-modes.md).

A small test shows what extra agents add. Splitting one job into three parallel parts saved Xudong about 34% of the time and cost about 46% more. A fresh review with fixes cost more than writing the code [Source: raw/hexudong08-2138545081485590529.md]. Waiting costs money too. Over six days, Xudong's Opus 5.6 subagents lost their prompt cache 755 times, which came to "roughly a fifth of what those subagents cost". Of these, 624 happened while waiting for a command. Xudong now keeps each wait under four and a half minutes, because the cache lasts five [Source: raw/hexudong08-2138545081485590529.md].

Which model is cheap depends on the task. kvro, citing version 5.1 of the Artificial Analysis index, compares two models with the same list price, $8 per million input tokens and $40 per million output tokens. With both models at maximum effort, Claude Fable 5.2 cost $32.63 per task and GPT-6.3 Astra $8.06, for index scores of 62 and 61. kvro puts the gap down to longer runs that read more, and lists 53.2 million input tokens for Fable against 8.74 million for Astra, about six times as many [Source: raw/0xkvro-2135740702583599275.md]. On DeepRSI v1.1, a benchmark of 13 private machine learning research tasks that run for up to 48 hours, the order flips, again at maximum effort: Astra cost $790 per task and Fable $213, although Astra also scored higher (1,794 against 1,690 Elo, a rating built from head-to-head comparisons). The top scorer, Claude Opus 5.6, cost $150. Replies that cite the methodology page say each task ran once per model, and one asks for error bars once there are repeat runs. If an agent tries to finish early, the test prompts it to keep going, up to a limit of 3,500 turns. These figures cover tokens only. They leave out the time on graphics processors (GPUs), although 10 of the 13 tasks run on NVIDIA H200 or B200 GPUs [Source: raw/ArtificialAnlys-2136162065693966674.md]. Artificial Analysis says that Astra, GPT-6.2 Sol and Kimi K3.1 Pro took about 2,000 to 2,500 turns within the time limit, against about 500 to 1,000 for the other models. A reply puts $562 of Astra's $790 down to rereading stored context, over 2,090 turns. It adds that turns alone do not explain the cost, because GPT-6.2 Sol ran more, 2,530, and cost $163 per task. The post itself does not break the cost down [Source: raw/ArtificialAnlys-2136162065693966674.md]. All of these are benchmark costs at the highest effort setting. [HPMA](hpma-highly-persistent-multi-agent-models.md) describes the test. One user reports the same kind of surprise outside a benchmark. higeorge13 tried Gemini 4 Neon in a company assistant and compared it with Opus 5.5. Its accuracy was "generally great and sometimes even better", but it cost almost three times as much per turn. The reasons given are more tools and context than needed, and a difference in caching (storing text that was already read): Neon caches automatically, while the team's Opus setup on Amazon Bedrock keeps a one-hour cache [Source: raw/news-ycombinator-com-item-51030851.md].

**Compiler analysis.** Fable cost about 4 times as much as Astra on the index, and Astra about 3.7 times as much as Fable on DeepRSI. The two figures do not measure quite the same thing. DeepRSI keeps an agent working after it tries to finish, so its cost partly reflects how much a model spends in the time allowed. kvro's costs also cannot be worked out from the token counts beside them. At the list price, 53.2 million input tokens alone would cost about $426, and 8.74 million about $70. Cheaper rates for stored text or a different way of counting might explain this, but the article does not say. A price comparison from one kind of work may not carry over to another, so measure cost per finished task on your own [Source: raw/0xkvro-2135740702583599275.md] [Source: raw/ArtificialAnlys-2136162065693966674.md]. Ordinary use may also cost less than these figures. In Uber's test, going from medium to maximum effort made Opus 5.5 cost 6.8 times as much [Source: raw/UberEng-2133247173173408237.md].

Running many agents all day costs real money even for a tiny team. Orca's CEO says that her usage would come to at least tens of thousands of dollars a month at API prices; she runs it on subscriptions and did not say how many [Source: raw/youtube-cNn7L4-tmKs.md].

## More code, not proportionally more delivery

- App Vitals: code gets "10x faster" but "delivery is only speeding up by 10% because you can't review and get things out into production fast enough" [Source: raw/youtube-LJawI1UspTw.md].
- Sonar's sponsored piece cites an NBER (National Bureau of Economic Research) study: after agent adoption, lines of code rose 2,450% while releases rose 30% [Source: raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md].
- Raghunathan: code is "up 100% or more", after which verification and review become bottlenecks, "CI systems are killing over and die", and cost per PR on CI "has to drop significantly". He separates "measured numbers" on inputs from "anecdotal" outcome evidence and warns "using tokens is not the goal" [Source: raw/youtube-dx9WXeDSg7I.md].
- Yegge's factory produced 50 to 100 features a day; his players asked him to slow down and publish a roadmap [Source: raw/youtube-SRhXgeNluIk.md].
- An engineer at a company that mandated a factory: "pushing more code than ever before but the same stability and quality issues exist and we are not shipping more features" [Source: raw/news-ycombinator-com-item-50859956.md].
- The letter claims code shipped per lab researcher reached ">45x". Its footnote cites Anthropic's S-1 for merging ">45x as much code as they used to", but does not say that the S-1 counts it per researcher [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md]. PostHog says agents write about 70% of its PRs while humans still skim at least 80% of those [Source: raw/newsletter-posthog-com-p-software-factories.md].

Addy Osmani's framing explains the gap: generation is nearly free, and "there is only one expensive box", the review gate [Source: raw/addyosmani-com-blog-software-factories.md]. See [human-attention-and-approval-gates.md](human-attention-and-approval-gates.md).

- Anthropic merged 3,099 changes in the week of 1 June and 38,876 in the week of 9 November across its apps and Claude Code [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md]. Its sister report warns that such volume "almost certainly overstates how much more productive agents are" [Source: raw/anthropic-com-institute-scaling-agents.md].
- Shopify's Jean-Michel Lemieux posted a chart of rising pull requests against falling incidents per 10,000 of them [Source: raw/jmwind-2133007274528379291.md]. Lauren Tan defends such counts as "a useful informational proxy metric" for starting conversations, not a goal [Source: raw/poteto-2133398629218210138.md]. See [criticisms-and-open-debates.md](criticisms-and-open-debates.md) for the objection to the ratio.
- The cost moves downstream. Anthropic says its engineers ship "8x as much code per quarter as they did from 2021-2025", and its CI jobs rose 25-fold in six months [Source: raw/claude-com-resources-articles-agentic-coding-is-straining-ci-heres-how-.md]. It had to rebuild both its CI test selection service [Source: raw/claude-com-resources-articles-agentic-coding-is-straining-ci-heres-how-.md] and its source control system [Source: raw/anthropic-com-research-redesigning-source-control.md]. It also says its token spending for internal use is beyond what other businesses would want [Source: raw/anthropic-com-research-redesigning-source-control.md], so its results say little about what the same process costs elsewhere.

## Adoption

Sonar's sponsored piece says "only 5% of developers and engineering managers use agentic software factories today" and 34% expect their teams to adopt them within a year; no study is named [Source: raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md]. JetBrains CEO Kirill Skrygan says "every third tent" at Web Summit was about software factories. Skrygan also says that somewhere between every second and every CTO or tech lead has "already vibe coded their own"; this is a loose impression, not a count. In Skrygan's view the hard parts are identity, user management, billing, cost and memory, not boxes and arrows. This is also a vendor's pitch: in the same answer Skrygan offers JetBrains' own platform for user management, cost efficiency and memory [Source: raw/youtube-hk0wDHSJ8nA.md]. A speaker in the same interview (captions do not mark who) has seen organizations mandate one factory for all engineers, then call it "a mistake and throw that in the trash" [Source: raw/youtube-hk0wDHSJ8nA.md]. On HN, the original poster of "Why doesn't Anthropic ship a software factory?" says their company "laid off half of their engineers and rebranded the others as product engineers", and all must use an internal factory [Source: raw/news-ycombinator-com-item-50859956.md].

Uber says "More than 70% of pull requests" there are now attributed to coding agents [Source: raw/UberEng-2133247173173408237.md]. Grok Build, a vendor, claims agents write most code "for top teams, yet most engineers still review changes one by one" [Source: raw/build-2132587857533690062.md]; it names no source.

## Snowflake's four-step journey

Raghunathan (SVP Engineering, 2,500 engineers) describes four steps, in order [Source: raw/youtube-dx9WXeDSg7I.md]:

1. **Inner loop**: make code go faster from workspace to main ("make the horses run faster").
2. **Outer loop**: release velocity once code is in main.
3. **Product**: restructure how product is shipped ("planes that can fly", not faster horses).
4. **Org**: reorganize the business; "very tempting to start at the last one", but each step needs crawl, walk, run.

Mechanics he describes: let chaos reign, then rein it in; find the "AI superheroes" and turn their patterns into a paved path, because "99% of people don't want to discover new patterns every day"; quarterly focus weeks that raised the floor from agent setup, to custom harnesses, to building factories. His best engineers now build factories where they supervise rather than write code, and teams of five to ten add persistent "AI teammates" whose memory is committed to git. Asked whether all 2,500 engineers will work this way, he answers "next three months? Probably not. Next six months? Probably yes", and reports some data engineering teams have written no code by hand in six months [Source: raw/youtube-dx9WXeDSg7I.md].

On structure he predicts "flatter organizations, smaller teams, a lot more teams", talking through headless APIs, and an "age of broad generalization where polymaths" thrive; the CEO told the head of sales to write code and the head of engineering to sell. Specialization still matters, because experts know "what questions to ask" [Source: raw/youtube-dx9WXeDSg7I.md].

## Factory's view: everything gets rewritten

Matan Grinberg (Factory) says "over the next 6 to 12 months, every piece of software will probably need to be rewritten" or partly rewritten, framed by a post-quantum cryptography alarm, and argues the real change is "the cycle time for all of our software". A chapter title in the same podcast says 70% of code in parts of Factory is AI-written; the transcript is truncated, so the reasoning behind both claims is not in raw/ [Source: raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md].

## The changing engineer role

- **Manager of agents.** patio11: you cannot "grok multiagent development until you fire yourself from writing code or operating terminals" [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md]. The letter forecasts the human role moving from individual contributor to "a manager of a department" (fund's forecast) [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md].
- **Owner of the outer loop.** Osmani: the engineer decides, verifies, approves and must "carry the consequences of being wrong" [Source: raw/addyosmani-com-blog-software-factories.md].
- **Taste and knowing what to build.** Raghunathan: "when we live in a world of abundance taste is the premium" [Source: raw/youtube-dx9WXeDSg7I.md]. patio11 is "increasingly unsure" taste is a moat [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md].
- **More humans, not fewer.** Yegge: "the more agents I deploy, the more humans I need" [Source: raw/youtube-SRhXgeNluIk.md]. James Stryker compares agents to 1990s CAD (computer-aided design), after which industry "needed more" engineers; "better will beat cheaper" [Source: raw/drawsolve-com-blog-building-with-ai.md]. Tejas Kumar disagrees from experience: "I only have the 1 human" [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md].

- **Deferring work to the next model.** Boris Cherny of Claude Code sees colleagues punting features a month or two until a better model can build them, and calls it "Tech Credit", "kind of the opposite of tech debt". Cherny's own "less generous interpretation is that we (engineers) are becoming lazier" [Source: raw/bcherny-2133385146942529738.md].

- **From coding to stating what to build.** In a December 2026 essay, Boris Cherny of Anthropic (a vendor) writes that Claude now writes nearly 100% of the code merged there, and that "most of the work it takes to build software is no longer the coding; rather, it is articulating what should be built" [Source: raw/borischerny-com-ai-2026-12-21-software-singularity-html.md]. The figures are the company's own. One reply to the announcement asks for a different chart: "the percentage of that code anyone on the team still understands" [Source: raw/bcherny-2135160262756123032.md].

## Mental load

Stryker built a 300,000-line product alone in five months: "The agents did not make the hard part easier. They made it the only part," and it was "exhausting" [Source: raw/drawsolve-com-blog-building-with-ai.md]. The HN thread on his post is full of agreement: "an absolute onslaught of tough calls and trade-offs" (fathermarz); "my brain is fried by 2pm" (Jasonsf737); a day that is "one huge ring buffer of context switching" (soniczentropy); switching across about four projects making only hard decisions (jjav); decision fatigue like moving into management (x3haloed) [Source: raw/news-ycombinator-com-item-50754860.md]. patio11, quoted in the letter, says GRIMM "barely feels like software engineering but I end the day intellectually spent" [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md]. An Ask HN on impostor syndrome describes an engineer who no longer knows "how the code base truly works" [Source: raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md], and Kumar says his factory removed "the dopamine" of watching a feature work [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md].

## Sources

- [raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md](../raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md): $823 / 42 PRs, $1.7M, the manager framing, taste.
- [raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md](../raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md): lab spend and agent-hour estimates, ROI claim, role forecast (investor letter).
- [raw/simonwillison-net-2026-feb-7-software-factory.md](../raw/simonwillison-net-2026-feb-7-software-factory.md): StrongDM's $1,000/day benchmark and Willison's objection.
- [raw/youtube-dx9WXeDSg7I.md](../raw/youtube-dx9WXeDSg7I.md): Snowflake's four steps, bottlenecks, flatter orgs, polymaths (transcript).
- [raw/youtube-SRhXgeNluIk.md](../raw/youtube-SRhXgeNluIk.md): Yegge's fuel costs, feature overload, more humans (transcript).
- [raw/youtube-LJawI1UspTw.md](../raw/youtube-LJawI1UspTw.md): 10x code, 10% delivery (transcript).
- [raw/youtube-hk0wDHSJ8nA.md](../raw/youtube-hk0wDHSJ8nA.md): token pressure, vibe-coded factories, discarded mandates (transcript).
- [raw/youtube-tnokpn0xs8c.md](../raw/youtube-tnokpn0xs8c.md): guardrails as cost reduction for cheaper models (transcript).
- [raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md](../raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md): 5% / 34% adoption, NBER figures (sponsored by Sonar).
- [raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md](../raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md): tokens × price, plan quality and cost.
- [raw/drawsolve-com-blog-building-with-ai.md](../raw/drawsolve-com-blog-building-with-ai.md): "nothing but hard decisions", CAD analogy.
- [raw/news-ycombinator-com-item-50754860.md](../raw/news-ycombinator-com-item-50754860.md): mental-load comments.
- [raw/news-ycombinator-com-item-50645541.md](../raw/news-ycombinator-com-item-50645541.md): reactions to the $1.7M figure.
- [raw/news-ycombinator-com-item-50859956.md](../raw/news-ycombinator-com-item-50859956.md): layoffs, mandated factory, more code without more features.
- [raw/newsletter-posthog-com-p-software-factories.md](../raw/newsletter-posthog-com-p-software-factories.md): PostHog's 70% agent-written PRs (vendor newsletter).
- [raw/tej-as-blog-ai-software-factories-were-a-mistake.md](../raw/tej-as-blog-ai-software-factories-were-a-mistake.md): one human as the bottleneck, lost motivation.
- [raw/addyosmani-com-blog-software-factories.md](../raw/addyosmani-com-blog-software-factories.md): the review gate as the one expensive box, outer-loop ownership.
- [raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md](../raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md): Grinberg podcast excerpt, token-transparency post, impostor-syndrome Ask HN.
- [raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md](../raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md): FourWeekMBA claim-check snippet.
- [raw/news-ycombinator-com-item-50903585.md](../raw/news-ycombinator-com-item-50903585.md): HN thread on loop engineering: critics, testing practice and a factory builder's account
- [raw/pauliusztin_-2133497938533884308.md](../raw/pauliusztin_-2133497938533884308.md): a 90-run benchmark on one app; by this wiki's count, only about 30 runs compared a bare setup with skills, docs and a factory, and the rest compared two stacks on the bare setup (X article)
- [raw/UberEng-2133247173173408237.md](../raw/UberEng-2133247173173408237.md): Uber's benchmark of 19 models on its own merged PRs (company engineering post)
- [raw/galfrevn-com-articles-agent-swarm.md](../raw/galfrevn-com-articles-agent-swarm.md): model ladder, cross-provider review, spending cap and report format (builder's article)
- [raw/claude-dev-blog-our-prs-doubled-every-45-days.md](../raw/claude-dev-blog-our-prs-doubled-every-45-days.md): how Anthropic decides which PRs skip human review, with revert rates (vendor)
- [raw/anthropic-com-institute-scaling-agents.md](../raw/anthropic-com-institute-scaling-agents.md): Anthropic's internal data on agent teams (vendor, about itself)
- [raw/jmwind-2133007274528379291.md](../raw/jmwind-2133007274528379291.md): Shopify chart of PR velocity and incidents per 10k PRs (X post)
- [raw/poteto-2133398629218210138.md](../raw/poteto-2133398629218210138.md): Lauren Tan on PR counts as a proxy metric (X post)
- [raw/build-2132587857533690062.md](../raw/build-2132587857533690062.md): Grok Build's post on redesigning the SDLC (vendor)
- [raw/bcherny-2133385146942529738.md](../raw/bcherny-2133385146942529738.md): "Tech Credit": deferring work to future models (X post)
- [raw/omarsar0-2133944381535387959.md](../raw/omarsar0-2133944381535387959.md) — cost of single-agent against multi-agent systems on benchmarks (X post and image of the paper's first page)
- [raw/youtube-cNn7L4-tmKs.md](../raw/youtube-cNn7L4-tmKs.md) — notes on the Orca CEO's livestream, from a written recap (vendor)
- [raw/borischerny-com-ai-2026-12-21-software-singularity-html.md](../raw/borischerny-com-ai-2026-12-21-software-singularity-html.md) — Boris Cherny's essay on AI-written software (vendor employee)
- [raw/bcherny-2135160262756123032.md](../raw/bcherny-2135160262756123032.md) — the X post announcing the essay, with replies
- [raw/claude-com-resources-articles-agentic-coding-is-straining-ci-heres-how-.md](../raw/claude-com-resources-articles-agentic-coding-is-straining-ci-heres-how-.md) — code and CI growth at Anthropic (vendor)
- [raw/anthropic-com-research-redesigning-source-control.md](../raw/anthropic-com-research-redesigning-source-control.md) — rebuilding source control, and the company's own caveat about its spending (vendor)
- [raw/0xkvro-2135740702583599275.md](../raw/0xkvro-2135740702583599275.md) — cost per task of two models with the same list price, cited from Artificial Analysis (X article)
- [raw/ArtificialAnlys-2136162065693966674.md](../raw/ArtificialAnlys-2136162065693966674.md) — token cost per task on the DeepRSI benchmark (benchmarking company's X post)
- [raw/news-ycombinator-com-item-51030851.md](../raw/news-ycombinator-com-item-51030851.md) — one user's cost per turn for two models in a company assistant (HN thread)
- [raw/noahevans-2135839857742139567.md](../raw/noahevans-2135839857742139567.md) — routing jobs by difficulty and by which account's limit resets soonest (X post)
- [raw/hexudong08-2138545081485590529.md](../raw/hexudong08-2138545081485590529.md) — the price of fresh review, of splitting work and of waiting (X article)
- [raw/kuanyu-2137904469585400292.md](../raw/kuanyu-2137904469585400292.md) — tokens spent on six failed rebuilds (X article)

## Related

- [Getting Started Playbook: Building Your First Software Factory](getting-started-playbook.md) — a staged build plan that mirrors the crawl, walk, run journeys
- [Human Attention and Approval Gates](human-attention-and-approval-gates.md) — why review becomes the binding constraint
- [Case Studies and Implementations](case-studies-and-implementations.md) — GRIMM, Gas Town, Snowflake, StrongDM and Factory in detail
- [HPMA: Highly Persistent Multi-Agent Models](hpma-highly-persistent-multi-agent-models.md) — the letter's usage claims with caveats
- [The Outer Loop: Improving the Factory](outer-loop-improving-the-factory.md) — token transparency and cost metrics as factory-improvement signals
- [Criticisms and Open Debates](criticisms-and-open-debates.md) — hype versus measured results
- [Persistent Bot Workspaces: Orca and What to Copy](persistent-bot-workspaces-orca.md) — what a five-person team with 100 agents looks like

## Open Questions

- Only one source here measures the same work with and without a setup it calls a factory: Iusztin's trials, where the factory cost two or three times as much (the article gives both figures) and scored lower. They cover one benchmark application and few factory runs (see [What it costs](#what-it-costs)) [Source: raw/pauliusztin_-2133497938533884308.md]. Other comparisons are informal or cover narrower multi-agent setups. JetBrains CEO Kirill Skrygan reports cleaner code on JetBrains' own production monorepo when one coding agent writes and others review than with Claude Code alone. This is a vendor's impression without figures, and one of the reviewers is JetBrains' own agent, Junie [Source: raw/youtube-hk0wDHSJ8nA.md]. HN commenter abhayvc ran 8 tasks both ways and found that handing work to a cheaper model saved Claude tokens only on larger tasks, by 38% on the largest. The comment puts the break-even point at about 125,000 fresh (uncached) tokens; an earlier comment by abhayvc says the work must be more than 150,000. Neither gives the cheaper model's own token use or the total cost [Source: raw/news-ycombinator-com-item-50903585.md]. No source here measures the effect of a factory on delivered features in a running product. Raghunathan says outcomes take time to show and that the evidence on them is anecdotal [Source: raw/youtube-dx9WXeDSg7I.md].
- The 5% / 34% adoption figures are uncited in sponsored content; the NBER study behind 2,450% / 30% should be located and ingested.
- Yegge's dollar and token figures come from auto-captions and may be wrong.
- Grinberg's "everything must be rewritten" argument is truncated in the dump; a full transcript is needed.
- Does decision fatigue ease as agents get better at making reversible decisions themselves (Kumar's two-way doors), or is it structural?
