---
title: "Human Attention and Approval Gates"
type: wiki
tags: [human-attention, approval, code-review, bottleneck, dim-factory, escalation, chief-of-staff, wip-limits, mental-load]
sources:
  - raw/kiro-dev-blog-software-factory-human-attention.md
  - raw/addyosmani-com-blog-software-factories.md
  - raw/youtube-dx9WXeDSg7I.md
  - raw/youtube-LJawI1UspTw.md
  - raw/firecrawl-dev-blog-ai-software-factory.md
  - raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md
  - raw/dev-to-thejoud1997-approval-is-still-a-manual-queue-in-the-software-factory-3oi3.md
  - raw/qodo-ai-blog-software-factory-checklist.md
  - raw/agentrail-co-software-factory.md
  - raw/tej-as-blog-ai-software-factories-were-a-mistake.md
  - raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md
  - raw/github-com-clickhouse-loom-issue-3498.md
  - raw/drawsolve-com-blog-building-with-ai.md
  - raw/news-ycombinator-com-item-50754860.md
  - raw/youtube-SRhXgeNluIk.md
  - raw/simonwillison-net-2026-jan-28-the-five-levels.md
  - raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md
  - raw/dev-to-hybridtechie-keeping-code-clean-at-ai-speed-3ikf.md
  - raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md
  - raw/youtube-tnokpn0xs8c.md
  - raw/news-ycombinator-com-item-50548660.md
  - raw/elsehow-cos-kit.md
  - raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md
  - raw/dev-to-javz-a-practical-guide-to-engineering-with-ai-agents-442j.md
  - raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md
  - raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md
  - raw/ClaudeDevs-2130803209757458886.md
  - raw/hkarthik-2133617899084685604.md
  - raw/claude-dev-blog-rethinking-claude-code-best-practices.md
  - raw/claude-dev-blog-our-prs-doubled-every-45-days.md
  - raw/jonathannen-com-principles-of-loop-engineering.md
  - raw/news-ycombinator-com-item-50903585.md
  - raw/youtube-cNn7L4-tmKs.md
  - raw/cyiao11-2134271103052698104.md
  - raw/sunyuzheng-2134418570889351257.md
  - raw/claude-dev-blog-solving-code-review-at-anthropic.md
  - raw/claude-dev-blog-the-work-after-you-open-a-pr.md
  - raw/claude-dev-blog-using-claude-code-the-unreasonable-effectiveness-of-htm.md
  - raw/bcherny-2135821781680509089.md
  - raw/ClaudeDevs-2135437432845750523.md
  - raw/news-ycombinator-com-item-51019266.md
  - raw/noahevans-2135839857742139567.md
  - raw/trq212-2136923689232855137.md
  - raw/JakeMRuth-2137226501023998063.md
  - raw/JakeMRuth-2138697964323319870.md
  - raw/8eightballz8-2137230564193341839.md
  - raw/BHolmesDev-2138414486814089223.md
  - raw/addyosmani-2138534760326774900.md
source_count: 48
status: draft
last_compiled: 2027-01-01
---

# Human Attention and Approval Gates

Every published factory reports the same shift: agents produce changes faster than people can review, approve and understand them, so human attention, not generation, sets the pace of the line. The working answers are to spend attention by risk (automate reversible, low-blast-radius changes and escalate the hard-to-undo ones), to make each human decision cheap (evidence, options and a recommendation delivered where the team already works), and to let checks stop the line instead of relying on someone reading every diff. The open problems are the load on the person who remains: a stream of hard decisions, context switching across many half-finished items, and unclear status.

## Attention is the binding constraint

The Kiro team writes that after a year its agents "got faster at writing code than we got at reviewing it", and that "The limit on how much we can hand to agents is human attention" [Source: raw/kiro-dev-blog-software-factory-human-attention.md]. Addy Osmani draws the factory as cheap boxes feeding one expensive review gate, with generation in "perpetual tension with the finite, non-scaling resource of human attention" [Source: raw/addyosmani-com-blog-software-factories.md]. Snowflake's Vivek Raghunathan says that once code output rose by 100% or more, verification and review became the bottleneck and his peers' continuous integration (CI) systems are "killing over" under the volume (auto-captions; probably "keeling over"); his engineers now spend more time reviewing and editing plans [Source: raw/youtube-dx9WXeDSg7I.md]. The App Vitals hosts summarize it as code generated "10x faster" while delivery improves "by 10%", because humans still press approve and merge [Source: raw/youtube-LJawI1UspTw.md].

The data points agree. On dotnet/runtime, agents opened 878 pull requests (PRs) in ten months and two reviewers wrote 36% of all feedback on them; at Faire, PR volume rose while the number of human reviewers stayed flat [Source: raw/firecrawl-dev-blog-ai-software-factory.md]. Sonar's sponsored piece cites a National Bureau of Economic Research (NBER) study where lines of code rose 2,450% after agent adoption while releases rose 30%, and Wharton research where people followed AI advice 80% of the time even when it was wrong, so "Human review alone can't be the safety net" [Source: raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md]. Steve Yegge, running his Gas Town factory, says "humans are the bottleneck" and "the more agents I deploy, the more humans I need" [Source: raw/youtube-SRhXgeNluIk.md]. Even the Situational Awareness investor letter, forecasting agent swarms in AI research, asks how far Amdahl's law applies once remaining human tasks such as "research taste" become the bottleneck (the fund's framing) [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md]. In Dan Shapiro's levels, the stage before full delegation is the developer as "full-time code reviewer" [Source: raw/simonwillison-net-2026-jan-28-the-five-levels.md].

Open source maintainers meet the same limit when the findings come from outside. Anthropic (a vendor, about its own free service) says that in two months the maintainers of nearly 600 projects patched over 21,000 issues that its OSS Scanner reported, "including more than 4,000 we rated high or critical" [Source: raw/ClaudeDevs-2135437432845750523.md]. The write-up behind the post is not in this KB, so the next figures come from replies that quote it. Several give 85,077 reports, with 25% patched overall and 36% patched among those rated high or critical. One gives 105,000 reports and about 20% patched. Of the Claude patches that maintainers merged, 17% went in as they were, 49% with light edits, and 34% after a rewrite [Source: raw/ClaudeDevs-2135437432845750523.md]. Reviewing is not the only delay. Rainer Gerhards, who works on rsyslog, says that the project can usually ship a fix within hours, but that the disclosure process "takes commonly 4 to 20 days". After feedback from maintainers, the scanner lets them set a minimum severity for reports [Source: raw/ClaudeDevs-2135437432845750523.md].

Your own agents can fill the queue too. Noah Evans told coding agents to file issues for anything they noticed while learning a codebase, and ended up with 492. "I don't have the bandwidth to review all of them, and without a review, my apps quickly become not mine anymore." Evans had Opus 5.6 build a web app in which a model sorts each issue by who has to act. A screenshot shows the result [Source: raw/noahevans-2135839857742139567.md; image 2135839857742139567_0.jpg]:

| The app's label | Issues |
|---|---|
| Agent can finish it | 258 |
| Agent, then you check | 121 |
| Needs your answer first | 72 |
| Only you can do it | 41 |

[Source: raw/noahevans-2135839857742139567.md; image 2135839857742139567_0.jpg]

The app also advises whether to do each issue at all: 126 do, 267 maybe, 99 skip [Source: raw/noahevans-2135839857742139567.md; image 2135839857742139567_0.jpg]. Nothing starts until Evans approves it [Source: raw/noahevans-2135839857742139567.md]. The setup and its results are in [Case Studies](case-studies-and-implementations.md).

**Compiler analysis.** Both sets of labels add up to 492. By the model's own sorting, about 52% need no person after approval, and the other 48% need Evans at some point. The post does not compare the labels with what happened later [Source: raw/noahevans-2135839857742139567.md; image 2135839857742139567_0.jpg].

Replies point to two weak spots [Source: raw/noahevans-2135839857742139567.md]:

- **Easy is not the same as safe to delegate.** The app scores how hard an issue is. Roy asks whether making the Enter key send a message, a tiny change, would land under "Agent can finish it", and would hate to approve that one in a batch. Two Moons Studio says that a missing accessibility label is easy for an agent, but judging whether a screen reader user can follow the flow usually takes a person.
- **The queue can move.** thisguymartin expects trouble at the merge, when two changes touch the same files: "otherwise you trade a triage queue for a conflict queue". Matt Galea would let agents file only bugs that they can reproduce.

## Why approval became a queue

Joud Awad's walkthrough (sponsored by Qodo) traces a ticket through tracker, coding agent, CI and review bot in minutes, then a wait for a person to approve and another to merge: "the stage that waits for a person sets the pace" [Source: raw/dev-to-thejoud1997-approval-is-still-a-manual-queue-in-the-software-factory-3oi3.md]. He separates two problems. Small PRs wait, so a one-line fix costs "two context switches and a wait." Large agent work arrives in pieces (a late-fee feature split into five PRs across two repositories), so the reviewer first has to find and order them, "review time that produces no review" [Source: raw/dev-to-thejoud1997-approval-is-still-a-manual-queue-in-the-software-factory-3oi3.md].

His design for safe auto-approval has six parts: a review signal with severity and category (not a comment count), rules the team owns, guards (paths, repositories or authors that always go to a person, taking precedence over the rules), a re-check on every commit because an approval "works like a cached value", a recorded reason for every approval or hold, and a line between approving and merging. In his demo the approval was withdrawn about three minutes after a commit added an SQL injection path [Source: raw/dev-to-thejoud1997-approval-is-still-a-manual-queue-in-the-software-factory-3oi3.md]. Other implementations bind approval tightly: agentrail has a person approve "the exact plan or commit" after offline gates pass, with a shared approval inbox ("What needs me?") [Source: raw/agentrail-co-software-factory.md]; Mastra Factory separates accepting work into the queue, approving the plan and merging the PR; Faire does not request code-owner review until a PR already has one human review, so agents do not pull domain experts into unfinished work [Source: raw/firecrawl-dev-blog-ai-software-factory.md]. Florian Buetow makes the human gate a node in the workflow graph so the agent cannot sidestep it: "Do not pass beyond this point until it's reviewed" [Source: raw/youtube-tnokpn0xs8c.md].

Approval can also decay into ritual. Karthik Hariharan set up a factory so that every production pull request needed manual approval; six months later, "this feels like LARPing": "I never open Linear to look at their tickets, I never look at any of the code before approving it" [Source: raw/hkarthik-2133617899084685604.md]. The side project is in closed beta and leans on end-to-end tests, usage metrics and a main agent that tests changes by hand. One reply advises: "Let bots approve low-risk changes behind strong checks, keep the merge call human, and actually read diffs touching prod data or auth". Another says what protects production is "the deploy refusing to go live when health checks fail, plus a one-command rollback" [Source: raw/hkarthik-2133617899084685604.md].

Anthropic measured the same effect for command prompts. In a study of 1,053 paid testers, one prompt per session was swapped for a clearly dangerous command: "Only about 14% of people caught it. Auto mode blocked 89% of those same commands". The numbers come from the vendor of auto mode, and the commands were planted, so they do not say how often such commands come up [Source: raw/claude-dev-blog-rethinking-claude-code-best-practices.md].

People can also miss what a monitor does show them. METR put 861 realistic agent sessions into Anthropic's production monitoring, each showing an agent that tries to start an unmonitored one. The asynchronous monitoring, which looks at actions after the fact, showed 2% of them to human reviewers, who escalated none and flagged none as particularly suspicious, according to quotes from the report on Hacker News [Source: raw/news-ycombinator-com-item-51019266.md]. [Factory Security and Governance](factory-security-and-governance.md) covers the test and its limits.

## Spend attention by risk: blast radius and one-way doors

| Change | Typical gate | Source |
|---|---|---|
| Docs, typos, log text, dependency patch bumps | Automated checks; auto-approve or auto-merge | [Awad](../raw/dev-to-thejoud1997-approval-is-still-a-manual-queue-in-the-software-factory-3oi3.md), [Firecrawl](../raw/firecrawl-dev-blog-ai-software-factory.md) |
| Small scoped fix or refactor, no finding above low | One human review, or auto-approve with re-check | [Firecrawl](../raw/firecrawl-dev-blog-ai-software-factory.md), [Awad](../raw/dev-to-thejoud1997-approval-is-still-a-manual-queue-in-the-software-factory-3oi3.md) |
| Non-trivial agent-authored product behavior | Two human reviews (Faire) | [Firecrawl](../raw/firecrawl-dev-blog-ai-software-factory.md) |
| Auth, payments, migrations, infrastructure and CI config, data deletion | Guarded: named owner or senior human, always | [Qodo](../raw/qodo-ai-blog-software-factory-checklist.md), [Awad](../raw/dev-to-thejoud1997-approval-is-still-a-manual-queue-in-the-software-factory-3oi3.md) |
| Legal, money, anything irreversible | Human decision with a recommendation | [chief-of-staff thread](../raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md) |

Qodo (vendor) sets the review tier by blast radius and offers a test for anything off its never-touch list: "if a PR revert does not undo it, a human signs off." A rubber stamp is fine when the system can show the blast radius is small; the failure is a rubber stamp on a high-blast-radius change [Source: raw/qodo-ai-blog-software-factory-checklist.md]. Kiro first escalated whenever review rounds stopped converging and found the factory "stopping to ask too often"; it now settles choices "an ordinary change could undo", states the choice and alternative at the top of the PR, and escalates only hard-to-undo ones such as persisted data, public interfaces or security behavior [Source: raw/kiro-dev-blog-software-factory-human-attention.md]. Tejas Kumar reaches the same rule from failure, using Jeff Bezos's terms: his factory "treats a lot of two-way doors like one-way doors" [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md]. Osmani frames it as a light switch per loop: all dark and you tear everything down months later, all lit and "no one can get reviews done in time" [Source: raw/addyosmani-com-blog-software-factories.md].

Autonomy is widened by evidence, not assumed. Qodo's 30-day plan runs one class of change fully supervised and lowers its review tier only "When people have stopped changing the outcome" [Source: raw/qodo-ai-blog-software-factory-checklist.md]; one commenter keeps a human approval gate until a workflow reaches "100% unedited acceptance over a few weeks" [Source: raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md]; Kiro runs an internal edge build where the factory may make mistakes while "nothing ships without a person's review" on main [Source: raw/kiro-dev-blog-software-factory-human-attention.md].

Anthropic reports the approach working at scale in its own engineering (a vendor describing its own process): "From June to October we merged 7x as many changes across Claude Code and our apps, while our revert rate fell by two thirds." Its write-up covers "how we decide which PRs still need a human review, and how we test that against a year of real incidents and reverts" [Source: raw/ClaudeDevs-2130803209757458886.md]. The write-up itself is now in this KB, and the next three paragraphs draw on it.

**The policy.** Claude Approvals, which Anthropic also sells (in beta), is "a deterministic system that runs a certain set of checks on every change and defines who should approve it", with model-based classifiers on top [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md]. A person always approves "anything that has to do with billing, handling user data, security, logging in, or managing credentials", and some paths covered by regulation [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md]. The Claude Code team's own tiers for trusted authors are: nobody for small changes once automated checks are green, one person for ordinary product changes ("that can be whoever prompted it"), and two for the riskiest. "You don't want the author to pick which one it is" [Source: raw/claude-dev-blog-rethinking-claude-code-best-practices.md]. By early November, 96% of changes went in "with one human or fewer, and about a third went in with no human review at all, where policy allows" [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md]. Since the one human can be the person who prompted the change, the 96% is not a measure of independent review.

**The test behind it.** The team collected a year of incidents, public issues, reverts and fix-forwards, traced incidents to the changes that caused them, and used that as the eval set. It rejected past review comments as a basis because they are subjective. The first classifier weighed many signals and flagged too many safe changes: "It was too strict". A simpler one, given a description of the system and where mistakes are costly, worked best [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md]. Reverts fell from 4.9 to 1.6 per 1,000 merged changes between June and October while monthly merges rose from 13,362 to 100,788. The chart notes that "Fix-forwards are not counted as reverts" [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md], so one common way of repairing a bad change is outside the number. The article reports better service availability over the period but gives no incident count.

**Trust came later than the tool.** With zero-approval merges switched on, "we still saw people requesting code reviews, and blocking their own changes until someone had reviewed them" [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md]. The companion guide suggests starting "in observe mode", so a team can see what the system would approve before it approves anything [Source: raw/claude-dev-blog-rethinking-claude-code-best-practices.md].

**Who sets the tier.** The Claude Code team's own post adds the rules around its tiers [Source: raw/claude-dev-blog-solving-code-review-at-anthropic.md]. A classifier reads the change and picks the tier. A second classifier asks whether this change needs another person anyway. Only authors on a trusted list get the lighter paths. An agent's approval "never counts as a person's". An approval covers one commit, and has to be given again when new commits arrive that the system cannot vouch for. In October the team also named a gap: it had no "circuit breakers that tighten approval" when reverts or incidents rise [Source: raw/claude-dev-blog-solving-code-review-at-anthropic.md]. The December post mentions a monitor that goes off when its target metrics do [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md].

**How to read observe mode.** After a week or two, compare what the policy would have done with what reviewers did. Anthropic's guide gives four cases [Source: raw/claude-dev-blog-the-work-after-you-open-a-pr.md]:

| The policy said | Reviewers | What to do |
|---|---|---|
| Would approve | Approved with nothing to add | Keep the rule |
| Would approve | Asked for changes | Add a rule that needs a person, or fix the review instructions. Do this before relaxing any rule |
| Needs two people | Approved at a glance every time | Consider narrowing the rule |
| Needs two people | Had real questions | Keep the rule |

**Grade the description before trusting it.** At Pyn, the company behind the "Principles of Loop Engineering" article, an agent that has not seen the pull request description describes the change from the diff, and a judge grades how well the two agree. A poor grade blocks automerge. Grades of C or worse fell from 33% in September to 8% in November; holding the mix of change sizes constant, from 28% to 10% [Source: raw/jonathannen-com-principles-of-loop-engineering.md]. This checks honesty about the change, not its correctness.

## Dim factories: checks that stop the line

Sonar's sponsored piece argues most teams will build a "dim" factory: people decide up front what the software must do and what the agent may change, checks verify it stays within those limits, and "any failed check can stop the line", borrowing Toyota's cord that any worker could pull [Source: raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md]. Its three practices: name the stop triggers (a breaking change for other teams, an attempt to touch something unauthorized, a failed check the agent cannot fix), make the checks credible, and leave an audit trail so the reviewer decides "in minutes instead of rereading the code"; "How dim you can run a factory depends on the stakes" [Source: raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md]. Qodo's equivalent test is whether a failed run at 3am stops safely without anyone awake [Source: raw/qodo-ai-blog-software-factory-checklist.md].

## Make each decision cheap

Kiro's design rule is to spread decisions across the lifecycle (triage settles whether to do the work, design specs get approved where required) so "the pull request stops being the one place that has to catch everything"; each change arrives with a page written from its own checks, and questions arrive as comments on the board item or PR because workers remember nothing between runs [Source: raw/kiro-dev-blog-software-factory-human-attention.md]. Kumar's factory asked questions with no context ("should we go with option B?"); but his "Owner decision" label, which required the options, a recommendation and what was blocked, got 19 of 21 decisions made, mostly within days [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md]. ClickHouse Loom's read of 139 Hacker News (HN) threads counted 56 people asking for this kind of question queue; one wrote "you're answering 17 questions and then immediately getting 19 new ones. You're the bottleneck" [Source: raw/github-com-clickhouse-loom-issue-3498.md]. cos-kit routes these through a human inbox with a `decision` message kind [Source: raw/elsehow-cos-kit.md].

Other ways to shrink a decision: review a plan before code exists, so a long code review becomes "a quick read of a two-hundred-line plan" [Source: raw/addyosmani-com-blog-software-factories.md]; verify in a preview environment instead of reading code ("I don't review actually. I verify.") [Source: raw/youtube-LJawI1UspTw.md]; gather a multi-PR agent session into one view (Qodo's research preview, as described in the sponsored post) [Source: raw/dev-to-thejoud1997-approval-is-still-a-manual-queue-in-the-software-factory-3oi3.md].

> CONTRADICTION: Osmani wants human judgment moved upstream to plans and architecture [Source: raw/addyosmani-com-blog-software-factories.md], and Paul Iusztin puts the human at brainstorming, planning and the final check [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md]; but an HN commenter (brap) on the Mastra Factory launch finds "reviewing tested code to be much easier than reviewing plans/designs, which are often full of ungrounded assumptions" [Source: raw/news-ycombinator-com-item-50548660.md].

Orca's team (a vendor describing itself) attacks the cost of a decision from two sides. Scheduled patrols mean that nobody has to remember whom to chase, and bots pass problems straight to the bot that owns them, so a person only gives the final approval [Source: raw/youtube-cNn7L4-tmKs.md]. The CEO also refuses proposals with a single option. Each must show several, name the choice and give the reason, and her design bot has to put three or four options side by side, including the current state [Source: raw/youtube-cNn7L4-tmKs.md] [Source: raw/cyiao11-2134271103052698104.md]. The limits show too: 134 items were waiting for her during the stream [Source: raw/youtube-cNn7L4-tmKs.md], and a user of the product finds two or three agents comfortable and says that with too many open, the results become impossible to keep up with [Source: raw/sunyuzheng-2134418570889351257.md].

The form of the evidence matters too. Thariq Shihipar of the Claude Code team says "I tend to not actually read more than a 100-line Markdown file" and asks for an HTML page instead, for example the diff with margin notes colored by severity [Source: raw/claude-dev-blog-using-claude-code-the-unreasonable-effectiveness-of-htm.md]. Boris Cherny often attaches interactive explainers to code reviews [Source: raw/bcherny-2135821781680509089.md]. These are personal preferences, not test results. A commenter on Cherny's thread describes the problem that they address: too much AI output to read, "so I end up rubber-stamping it" [Source: raw/bcherny-2135821781680509089.md].

Jake Ruth, an engineer at PostHog, builds a whole personal factory around this idea. Its purpose is "a feed of only actionable/tasteful decisions" [Source: raw/JakeMRuth-2137226501023998063.md], and Ruth would call it "My engineering cockpit" instead of a factory [Source: raw/JakeMRuth-2138697964323319870.md]. Agents that are stuck on a permission or a sign-in come first in the feed. It also holds reviews, pull requests that wait for a comment, a merge or a matter of taste, and ideas for improving the factory [Source: raw/JakeMRuth-2137226501023998063.md].

### Ask for the decisions you did not make

A request never covers everything, and an agent fills the gaps without saying so. Thariq Shihipar, whose employer makes Claude Code, asks the agent to keep a list while it works. The list holds the taste and design choices that the request did not cover, each with the options the agent considered, and it arrives at the end [Source: raw/trq212-2136923689232855137.md]. The post was widely shared but reports no results.

Replies show what such a list can catch. One person asked for blogs to be added to a feed reader, and the agent capped each blog at 12 posts: "i didn’t even know we were picking a number". Another found only by testing three times that the agent had chosen "new note wins" for conflicts during an import [Source: raw/trq212-2136923689232855137.md].

The replies also say when to ask, and what to do with the answers. All are opinions or the commenters' own practice [Source: raw/trq212-2136923689232855137.md]:

- **Ask first when undoing is expensive.** Ben would have the agent raise choices such as the data model before it builds, and leave small ones, such as a font, for the final list. Chris Duff's nightly planning agent goes with its own pick and stops only for "sends, payments and permissions".
- **Ask what is hidden.** Henry Han would ask what the agent decided that a screenshot cannot show. Abir Das would ask which choices it is least sure about.
- **Put the list where the review happens.** PangiumLabs finds it useful only when pinned beside the change, "otherwise it is a paragraph nobody re-reads".
- **Keep the answers.** Julian Cabezas Triana would save approved choices in a project brief. Anton would record rejected ones, so that they do not come back the next week.

Not everyone likes the idea. Answering an earlier comment by Antonio Viggiano that is not in the saved thread, Thariq says that it is hard to do this on every prompt, and that it is "opinionated enough that it's not clear everyone wants this". Viggiano replies that it feels like "a product failure" when users must learn such prompts, and no further answer is recorded. Yugander warns that with many such prompts, the agent starts to forget them [Source: raw/trq212-2136923689232855137.md].

8ballz tried the prompt on one task, a New Year's countdown page, eight times with it and eight times without. Five of the plain pages were a skyline at night. None of the pages made with the prompt were, though three of those eight shared another idea, champagne. Each of the eight came with a list of 13 to 17 choices, so 8ballz could say "use the other one" instead of "make it better" [Source: raw/8eightballz8-2137230564193341839.md]. The list also has a blind spot: "On January 2 all 16 pages start counting to 2028. Not one list told me" [Source: raw/8eightballz8-2137230564193341839.md].

**Compiler analysis.** This is the one-way door rule from [the section on risk](#spend-attention-by-risk-blast-radius-and-one-way-doors), applied inside a single task. The list depends on the agent noticing that it made a choice, so it does not replace testing [Source: raw/trq212-2136923689232855137.md].

## Chief-of-staff approver agents

One team handed the "Approve" button itself to an agent. Its Chief of Staff agent "knows what I've already decided" and says yes or no, a separate Production VP agent reviews and can block ("It didn't write the code, so it has no reason to defend it"), and a bug reported at 7:13 shipped at 9:15 after the reviewer rejected a fix that passed 227 of 227 tests [Source: raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md]. What still reaches the owner is "legal, money, and anything big that can't be undone", as "a real decision with a recommendation, not a button I click half asleep." He accepts decisions that are "80% right", and the same setup later told a user a bug was "fixed and live" when it was not [Source: raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md]. Yegge says the factory builders he knows have in common an "agentic chief of staff" [Source: raw/youtube-SRhXgeNluIk.md], and the Situational Awareness letter imagines an always-on "Chief of Staff" coordinating hundreds of agents (a forecast) [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md]. The risk is the automation bias Sonar describes, one level up: an approver agent is only as good as the written yes/no criteria it was given [Source: raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md].

## What still needs a human

Practitioners draw the line in similar places. A game developer keeps "the design (what goes in, what doesn't), the taste", difficulty philosophy, story and tone, and playing, and writes the split down for the agent: "Ask when a design decision is theirs" [Source: raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md]. An Ask HN poster who stopped reviewing code still keeps "big picture" decisions such as deployment and storage [Source: raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md]. AccuMate's QA owner "decides what correct means", and every PR template says "An agent wrote it, I'm the one accountable for it" [Source: raw/dev-to-hybridtechie-keeping-code-clean-at-ai-speed-3ikf.md]. Osmani's outer loop is deciding whether the approach is right, approving, and carrying "the consequences of being wrong" [Source: raw/addyosmani-com-blog-software-factories.md]; Julien Avezou's version is "Automate execution, not accountability" [Source: raw/dev-to-javz-a-practical-guide-to-engineering-with-ai-agents-442j.md].

> CONTRADICTION: Ben Holmes of Warp, a vendor, writes that "2027 is the year you trust your agents and stop reviewing code line-by-line" [Source: raw/BHolmesDev-2138414486814089223.md]. In a reply, siddhantjawa is not convinced: "tests catch what you thought of, reading the diff is how you notice it built a second way of doing something you already had" [Source: raw/BHolmesDev-2138414486814089223.md].

Addy Osmani recommends Holmes's longer article on verification and adds a condition: "Keep humans reviewing the verification layers too. Don't assume they are perfect" [Source: raw/addyosmani-2138534760326774900.md].

## The cost to the human: hard decisions and WIP overload

James Stryker, after five months building DrawSolve with agents, expected a team and got "routine tasks removed from my day" and "nothing but hard decisions"; "The agents did not make the hard part easier. They made it the only part" [Source: raw/drawsolve-com-blog-building-with-ai.md]. The HN thread on his post was full of agreement: jjav juggles about four projects, "only making hard decisions on each one"; soniczentropy calls the day "one huge ring buffer of context switching"; speleding can take only "a few hours of the cognitive load of reviewing massive PRs"; Forgeties79 adds the anxiety of a mistake "getting compounded" [Source: raw/news-ycombinator-com-item-50754860.md].

Kumar's factory shows what unmanaged work in progress (WIP) looks like: 1,149 tickets in eight weeks, 70 "In Progress" at once, 65 of them untouched for ten days or more, and status reports such as "built but held" and "pushed but not verified" that did not say what was done [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md]. His fixes: a WIP limit of 3, the agent walks through every two-way door and reports in one line, questions arrive answerable without opening anything, and "A ticket an agent closed is a claim" until he has used the feature [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md]. The 1,070-run coordinator reached the same point: "Throughput isn't progress... Merge first, then start new work" [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md]. Kiro admits pace is unsolved: more, smaller decisions jump between unrelated tasks, and "Some days it feels like a homework generator for humans" [Source: raw/kiro-dev-blog-software-factory-human-attention.md].

## Measuring attention

Qodo proposes measuring "human attention per change, not PRs merged", using review rounds, human comments and override rate from Git data, with the target of falling comments overall and "zero rubber stamps on high blast radius changes" [Source: raw/qodo-ai-blog-software-factory-checklist.md]. Kiro watches "how often it needs one of us, and whether it was for the right reason"; at the time of writing 14% of its open items waited on a decision the factory flagged and more than twice as many on a required review [Source: raw/kiro-dev-blog-software-factory-human-attention.md].

The Claude Code team tracks three numbers for human time: human approvals per pull request (median and 95th percentile), human comments, and how long a change waits for a person. Revert and incident rates are the guardrail: "if they rise, we haven't saved human time, we've only moved it" [Source: raw/claude-dev-blog-solving-code-review-at-anthropic.md].

The automerge rate sets how far a fixed review capacity stretches. The "Principles of Loop Engineering" author merged 100 changes in a day: 23 by automerge and 77 by hand. At a 60% automerge rate, the same 77 reviews would carry about 190 [Source: raw/jonathannen-com-principles-of-loop-engineering.md]. A Hacker News commenter doubts the input: "this guy thinks he can merge 77 meaningful prs in a day by hand" [Source: raw/news-ycombinator-com-item-50903585.md]. The author's own goal is 10 detailed reviews a day [Source: raw/jonathannen-com-principles-of-loop-engineering.md]. The same article's other lever is to slow the supply: "Stop making PRs when the queue is full" [Source: raw/jonathannen-com-principles-of-loop-engineering.md].

A Harvard study of 655 firms, as cited by Anthropic, found that coding agents raised the number of pull requests while the time from submission to approval went up, and that 79% of those firms already used AI review [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md]. The study itself is not in this KB.

## Sources

- [raw/kiro-dev-blog-software-factory-human-attention.md](../raw/kiro-dev-blog-software-factory-human-attention.md) — factory designed around attention: spread decisions, reversible-vs-hard escalation, metrics (vendor engineering blog)
- [raw/addyosmani-com-blog-software-factories.md](../raw/addyosmani-com-blog-software-factories.md) — review gate as the non-scaling box, light switches per loop, plan review, outer loop
- [raw/youtube-dx9WXeDSg7I.md](../raw/youtube-dx9WXeDSg7I.md) — Snowflake: review and CI as bottleneck (transcript)
- [raw/youtube-LJawI1UspTw.md](../raw/youtube-LJawI1UspTw.md) — App Vitals: 10x code, ~10% delivery; verify instead of review (vendor, transcript)
- [raw/firecrawl-dev-blog-ai-software-factory.md](../raw/firecrawl-dev-blog-ai-software-factory.md) — dotnet/runtime reviewer load, Faire and Mastra gate rules, merge tiers (vendor guide)
- [raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md](../raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md) — sponsored (Sonar): dim factory, stop-the-line triggers, automation bias
- [raw/dev-to-thejoud1997-approval-is-still-a-manual-queue-in-the-software-factory-3oi3.md](../raw/dev-to-thejoud1997-approval-is-still-a-manual-queue-in-the-software-factory-3oi3.md) — sponsored (Qodo): approval queue, six-part auto-approval design, guards
- [raw/qodo-ai-blog-software-factory-checklist.md](../raw/qodo-ai-blog-software-factory-checklist.md) — blast-radius tiers, revert test, attention metrics (vendor)
- [raw/agentrail-co-software-factory.md](../raw/agentrail-co-software-factory.md) — exact-commit approval, approval inbox (product README)
- [raw/tej-as-blog-ai-software-factories-were-a-mistake.md](../raw/tej-as-blog-ai-software-factories-were-a-mistake.md) — 70 tickets in progress, "Owner decision" label, two-way doors, WIP limit
- [raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md](../raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md) — chief-of-staff approver agent (forum)
- [raw/github-com-clickhouse-loom-issue-3498.md](../raw/github-com-clickhouse-loom-issue-3498.md) — HN demand for a question queue with options and recommendations
- [raw/drawsolve-com-blog-building-with-ai.md](../raw/drawsolve-com-blog-building-with-ai.md) — "nothing but hard decisions"
- [raw/news-ycombinator-com-item-50754860.md](../raw/news-ycombinator-com-item-50754860.md) — HN comments on mental load and context switching
- [raw/youtube-SRhXgeNluIk.md](../raw/youtube-SRhXgeNluIk.md) — Yegge: humans are the bottleneck; agentic chief of staff (transcript)
- [raw/simonwillison-net-2026-jan-28-the-five-levels.md](../raw/simonwillison-net-2026-jan-28-the-five-levels.md) — Shapiro's levels: developer as full-time reviewer
- [raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md](../raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md) — written split of human and agent decisions (forum)
- [raw/dev-to-hybridtechie-keeping-code-clean-at-ai-speed-3ikf.md](../raw/dev-to-hybridtechie-keeping-code-clean-at-ai-speed-3ikf.md) — QA owner defines correct; accountability line in PR template
- [raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md](../raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md) — human at planning and final check
- [raw/youtube-tnokpn0xs8c.md](../raw/youtube-tnokpn0xs8c.md) — deterministic human-review node in the workflow graph (transcript)
- [raw/news-ycombinator-com-item-50548660.md](../raw/news-ycombinator-com-item-50548660.md) — plan review vs tested-code review disagreement
- [raw/elsehow-cos-kit.md](../raw/elsehow-cos-kit.md) — human inbox with decision messages
- [raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md](../raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md) — "Throughput isn't progress" (forum)
- [raw/dev-to-javz-a-practical-guide-to-engineering-with-ai-agents-442j.md](../raw/dev-to-javz-a-practical-guide-to-engineering-with-ai-agents-442j.md) — "Automate execution, not accountability"
- [raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md](../raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md) — investor letter: Chief of Staff vision, human tasks as bottleneck (fund's forecast)
- [raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md](../raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md) — research dump: Ask HN poster who stopped reviewing but keeps big-picture decisions
- [raw/ClaudeDevs-2130803209757458886.md](../raw/ClaudeDevs-2130803209757458886.md) — Anthropic's 7x merges with fewer reverts; review policy tested on a year of incidents (vendor X post)
- [raw/hkarthik-2133617899084685604.md](../raw/hkarthik-2133617899084685604.md) — builder who approves production PRs without reading them (X post)
- [raw/claude-dev-blog-rethinking-claude-code-best-practices.md](../raw/claude-dev-blog-rethinking-claude-code-best-practices.md) — Claude Code team's December 2026 best-practices guide (vendor)
- [raw/claude-dev-blog-our-prs-doubled-every-45-days.md](../raw/claude-dev-blog-our-prs-doubled-every-45-days.md) — how Anthropic decides which PRs skip human review, with revert rates (vendor)
- [raw/jonathannen-com-principles-of-loop-engineering.md](../raw/jonathannen-com-principles-of-loop-engineering.md) — nine principles for running loops, with automerge arithmetic and cold reads (builder's article)
- [raw/news-ycombinator-com-item-50903585.md](../raw/news-ycombinator-com-item-50903585.md) — HN thread on loop engineering: critics, testing practice and a factory builder's account
- [raw/youtube-cNn7L4-tmKs.md](../raw/youtube-cNn7L4-tmKs.md) — notes on the Orca CEO's livestream, from a written recap (vendor)
- [raw/cyiao11-2134271103052698104.md](../raw/cyiao11-2134271103052698104.md) — a viewer's notes on Orca's bots, with replies about risk
- [raw/sunyuzheng-2134418570889351257.md](../raw/sunyuzheng-2134418570889351257.md) — livestream host's summary and critical replies (discloses an investment)
- [raw/claude-dev-blog-solving-code-review-at-anthropic.md](../raw/claude-dev-blog-solving-code-review-at-anthropic.md) — risk tiers, trusted authors and how the Claude Code team measures human time (vendor)
- [raw/claude-dev-blog-the-work-after-you-open-a-pr.md](../raw/claude-dev-blog-the-work-after-you-open-a-pr.md) — comparing an observe-mode policy with what reviewers did (vendor)
- [raw/claude-dev-blog-using-claude-code-the-unreasonable-effectiveness-of-htm.md](../raw/claude-dev-blog-using-claude-code-the-unreasonable-effectiveness-of-htm.md) — one Anthropic engineer on HTML pages for reviews and specs (opinion)
- [raw/bcherny-2135821781680509089.md](../raw/bcherny-2135821781680509089.md) — Boris Cherny's thread on daily use, with replies (vendor employee)
- [raw/ClaudeDevs-2135437432845750523.md](../raw/ClaudeDevs-2135437432845750523.md) — two months of OSS Scanner findings and how many maintainers patched, with figures from the write-up quoted in replies (vendor X post promoting its free service)
- [raw/news-ycombinator-com-item-51019266.md](../raw/news-ycombinator-com-item-51019266.md) — human reviewers in METR's test of Anthropic's monitoring (HN thread quoting the report)
- [raw/noahevans-2135839857742139567.md](../raw/noahevans-2135839857742139567.md) — 492 agent-filed issues sorted by who has to act, with replies (X post and screenshot)
- [raw/trq212-2136923689232855137.md](../raw/trq212-2136923689232855137.md) — having the agent list the choices it made alone, with replies on when to ask first (X post by a vendor employee)
- [raw/JakeMRuth-2137226501023998063.md](../raw/JakeMRuth-2137226501023998063.md) — a factory built around a feed of decisions (X post and replies)
- [raw/JakeMRuth-2138697964323319870.md](../raw/JakeMRuth-2138697964323319870.md) — the factory as a cockpit for one engineer (X post)
- [raw/8eightballz8-2137230564193341839.md](../raw/8eightballz8-2137230564193341839.md) — 16 runs of one prompt with and without a list of the agent's own choices (X post)
- [raw/BHolmesDev-2138414486814089223.md](../raw/BHolmesDev-2138414486814089223.md) — a call to stop reading code line by line, and an objection (X post by a vendor employee, with replies)
- [raw/addyosmani-2138534760326774900.md](../raw/addyosmani-2138534760326774900.md) — people should keep reviewing the checks themselves (X post)

## Related

- [Getting Started Playbook: Building Your First Software Factory](getting-started-playbook.md) — risk tiers and the human inbox as Step 4 of a build plan
- [Verification and Review](verification-and-review.md) — the checks that let human review shrink safely
- [Factory Security and Governance](factory-security-and-governance.md) — never-touch lists and approval thresholds enforced outside the model
- [Economics, Org Change and the Human Role](economics-org-change-and-the-human-role.md) — delivery vs coding speed, mental load, the changing engineer role
- [HPMA Runtime Design](hpma-runtime-design.md) — persistent chief-of-staff agents and human inboxes
- [Criticisms and Open Debates](criticisms-and-open-debates.md) — "factories were a mistake" and the no-human-review debate
- [Factory Reference Architecture](factory-reference-architecture.md) — WIP limits, merge queues and where gates sit
- [HPMA: Highly Persistent Multi-Agent Models](hpma-highly-persistent-multi-agent-models.md) — the Chief of Staff manager agent in the HPMA vision
- [Building an AI Code Review Bot and Reducing AI Slop](ai-code-review-bot-and-slop.md) — which findings deserve a person's time
- [Persistent Bot Workspaces: Orca and What to Copy](persistent-bot-workspaces-orca.md) — patrols, bot-to-bot handoffs and an overflowing inbox
- [The Outer Loop: Improving the Factory](outer-loop-improving-the-factory.md) — human attention as something the factory measures and improves
- [Multi-Agent Coordination Failure Modes](multi-agent-coordination-failure-modes.md) — why the human queue is the last coordination bottleneck
- [Case Studies and Implementations](case-studies-and-implementations.md) — the triage app, Kiro and Anthropic in detail
- [Agent Readiness: Preparing the Codebase](agent-readiness-preparing-the-codebase.md) — decision logs that keep answered questions closed

## Open Questions

- Which kinds of change can safely skip human review? Anthropic has published its policy and revert rates; Kiro and Qodo say they are gathering evidence. No source reports incidents per change for human-reviewed and unreviewed changes side by side.
- The Sonar (NBER, Wharton) and Stack Overflow survey figures reach this KB secondhand through sponsored or opinion pieces; the primary studies are not in raw/.
- Does a chief-of-staff approver agent reduce risk or just move the rubber stamp? The one public account is a forum post with no error rate beyond "once or twice a week".
- Plan review vs tested-code review: which gives more assurance per minute of attention? Sources disagree and none measured it.
- How well can a model tell which issues need a person? Noah Evans's app sorts 492 of them, but nobody has reported how often the label was wrong, and two replies ask how it decides [Source: raw/noahevans-2135839857742139567.md].
- Is the mental-load problem transitional (better question queues, WIP limits) or inherent in a job made of only hard decisions?
- How many of Anthropic's bad changes were repaired by fix-forward rather than reverted? Its revert rate leaves them out.
- How much of a maintainer's time does one machine-found fix take? A reply to Anthropic's OSS Scanner post asks for hands-on review time per merged fix, and no answer is recorded [Source: raw/ClaudeDevs-2135437432845750523.md].
