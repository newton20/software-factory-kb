---
title: "My Little Software Factory"
source: https://news.ycombinator.com/item?id=51080911
author: jacobobryant
date: 2026-12-28
fetched: 2026-12-29
type: forum-thread
status: compiled
compiled_to: [wiki/case-studies-and-implementations.md, wiki/criticisms-and-open-debates.md]
compiled_date: 2027-01-01
source_method: hn_algolia_api
points: 148
linked_url: https://obryant.dev/p/little-software-factory/
comments_fetched: 75
---

# My Little Software Factory

Hacker News story posted by jacobobryant on 2026-12-28 (148 points). Linked URL: https://obryant.dev/p/little-software-factory/

## Comments

75 comments. Comments are their authors' own claims and have not been verified. Nesting is shown as quote depth.

**doctorpangloss** (2026-12-28, https://news.ycombinator.com/item?id=51081747):
everyone reinventing Lovable haha

> **jacobobryant** (2026-12-28, https://news.ycombinator.com/item?id=51081805):
> heheh I probably should try it at some point

> **leowoo91** (2026-12-28, https://news.ycombinator.com/item?id=51086661):
> everyone is trying to go beyond generated htmls*

**tecoholic** (2026-12-28, https://news.ycombinator.com/item?id=51081862):
Sidenote - I recently replaced Nomad on my single node home server with K3s as well. Once you get used to ArgoCD and gitops, it’s difficult to not reach for it to run containerised services.

> **skullone** (2026-12-28, https://news.ycombinator.com/item?id=51082361):
> Rke2 is doing great for me. Namespaces, netpols, volumes, ci/cd, wireguard into the envs, dynamic DNS, bao for secrets, it's lit

> **raybb** (2026-12-28, https://news.ycombinator.com/item?id=51082931):
> Can you share more about your setup? Do you have scale to zero? Are any of your services public?

> > **frostbyte64** (2026-12-28, https://news.ycombinator.com/item?id=51083541):
> > Not OP but I can point you to a mature setup: https://git.shivering-isles.com/shivering-isles/infrastructure-gitops/
> > 
> > I took a lot of inspiration from the same setup and modified my own. It's very well done.

> **asdf88990** (2026-12-28, https://news.ycombinator.com/item?id=51083133):
> Single node k8s is like a train engine on attached to a mud car on a rocky beach. No question please.

> > **librasteve** (2026-12-28, https://news.ycombinator.com/item?id=51083903):
> > why no question?

> > > **gerardnico** (2026-12-28, https://news.ycombinator.com/item?id=51085618):
> > > Because it doesn’t know what is he talking about

> > > **asdf88990** (2026-12-28, https://news.ycombinator.com/item?id=51086308):
> > > It is a joke. But reason is somewhat simple k8s is designed around large clusters with ephemeral or at least highly volatile nodes, that is why you have such a complex abstraction for storage for example.
> > > 
> > > Docker, Podman, and alternatives are much better for single node cluster. Podman Quadlet gives almost everything k8s give you in a much simpler deployment.

> > > > **cannonpalms** (2026-12-28, https://news.ycombinator.com/item?id=51088329):
> > > > Notably, solutions like Podman Quadlet lack the clean control plane API with full RBAC that k*s offer.

> > > > > **asdf88990** (2026-12-29, https://news.ycombinator.com/item?id=51103708):
> > > > > What is the use case for RBAC in single node cluster? And in the API exactly?

**carimura** (2026-12-28, https://news.ycombinator.com/item?id=51081901):
[bike shed warning] for personal apps, i find ci/cd, PR's, containers, and even reading any code just all unnecessary at this point. am i alone?

> **jacobobryant** (2026-12-28, https://news.ycombinator.com/item?id=51081975):
> unnecessary for sure, but still fun. Mostly I do still like having separate environments for dev and prod and a "lgtm, ship it" button I can push.

> > **FengAbe** (2026-12-28, https://news.ycombinator.com/item?id=51085116):
> > The best part in the article is that you keep the agent in a separate dev environment with a different Forgejo account.
> > 
> > It's not that different between a personal and a business app, as long as you expect it to work smoothly and accumulate data, and you can't count on the agent to know where the boundary is. After all, engineering is all about control.

> **suddenlybananas** (2026-12-28, https://news.ycombinator.com/item?id=51082131):
> I actually find being alive unnecessary. I don't take decisions or think or breathe, I just let claude take the wheel. He's even fucking my wife for me lately.

> > **r_lee** (2026-12-28, https://news.ycombinator.com/item?id=51082479):
> > can you share your setup? thanks

> > > **dofm** (2026-12-28, https://news.ycombinator.com/item?id=51082639):
> > > Sounds like he already is

> > **estetlinus** (2026-12-28, https://news.ycombinator.com/item?id=51085142):
> > Sounds more like he’s fucking hubbie.

> > **carimura** (2026-12-28, https://news.ycombinator.com/item?id=51090818):
> > i get your dramatic point, but all I'm saying is I'm redirecting all the infrastructure energy towards creative energy ... the WHAT and WHY of building rather than the HOW.

> **questionableans** (2026-12-28, https://news.ycombinator.com/item?id=51082156):
> Personally, I find coding agents unnecessary for personal apps. Writing it all myself is fun and interesting, and there is no time pressure.

> **unsnap_biceps** (2026-12-28, https://news.ycombinator.com/item?id=51082209):
> I feel like CI/CD/PR/Containers are important. It's how I steer my locally hosted agents. I cut them a gitea issue, they build it, submit a PR, if they pass CI checks, I'll accept it and CD will deliver it to my k8s cluster.
> 
> Containers isolate the services. I run kata containers on k8s, so it's a stronger isolation than pure namespace containers, but it means that a bad service won't impact the others. Given I rarely do more than glance at the PR, it's an important backup in case it's destructive in some way.

> **ankitagr2312** (2026-12-28, https://news.ycombinator.com/item?id=51082902):
> Not alone, and for one app in one repository I agree.
> It stopped working for me when there are more repositories. Somehow The agents only sees the one it is in or what it contextually fit, so it fixes every caller it can find, the tests pass, and a caller somewhere else breaks later.
> The one check I kept: before changing anything shared, I look at what uses it outside that repository and have mapped it out.

> > **mmaksym** (2026-12-28, https://news.ycombinator.com/item?id=51085819):
> > I have a multi repo support in my tool. And so far it works well. But sill have to test it on bigger projects.
> > 
> > The main idea, epic split in smaller pieces, each subtask has own flow, with tests and reviewers. But after merge, epic does the same flow, so testing and reviewing all together. Like in real life in a dev team.

> **erikus** (2026-12-28, https://news.ycombinator.com/item?id=51082962):
> Not sure why you got down voted but for many of my projects I agree with you. My agent always runs the tests and I push directly after reviewing the work report / recorded demo. I still use containers and Tailscale nodes for services, though.

> **bob1029** (2026-12-28, https://news.ycombinator.com/item?id=51083548):
> No. My process goes something like:
> 
> 1. Build an exact web experience with chatgpt Sites integration tool.
> 
> 2. "Please convert this to a .NET10 razor pages app"
> 
> 3. Download resulting zip and commit contents to a new GH repo
> 
> 4. Point my custom coding harness at the new workspace and refine backend integration, persistence, etc.
> 
> 5. Ship self contained .NET app to some VM or host locally.

> **sethammons** (2026-12-28, https://news.ycombinator.com/item?id=51085578):
> Anything i want to continue to work gets a test. AI will not stop regressions unless it notices them. Tests and CI means it is repeatable and gating means you don't ship broken things.
> 
> With rapid development, fast running tests are a super power. It used to take more time to set up. Slow is smooth and smooth is fast.

> **theshrike79** (2026-12-28, https://news.ycombinator.com/item?id=51092854):
> My personal projects go dormant for AGES. I forget the stack, where it runs, how I get it to wherever I'm running it etc.
> 
> With a proper CI/CD stack and release flow, I just push to git and it magically appears in "prod".

> > **LaffertyDev** (2026-12-29, https://news.ycombinator.com/item?id=51097238):
> > Its such an unbelievably good feeling when you successfully push to prod on a personal project for the first time in 3 years and _it works_

**Essential1361** (2026-12-28, https://news.ycombinator.com/item?id=51082113):
I run almost this exact same setup but with just Forgejo on a M1 laptop - just having that setup alone is like a superpower.

**noodletheworld** (2026-12-28, https://news.ycombinator.com/item?id=51082219):
How is controlling an agent with t3 a software factory?

That is not something you need until the scope of your activities requires > 3 active concurrent threads of work or something like that.

Idk. People just seem to be using the term to look cool rn.

This is just “my local dev setup”.

It doesn’t describe any meaningful components for concurrent unattended activity.

Vibe coding tools for non-technical people != software factory.

> **don_neufeld** (2026-12-28, https://news.ycombinator.com/item?id=51083308):
> Agreed, what is presented so far is in no way a software factory.

> **librasteve** (2026-12-28, https://news.ycombinator.com/item?id=51083966):
> yes, my thoughts exactly. I don’t really get why you would want all this CI/CD local for smallish (<1 million loc) apps … I just use GH and I’m even too lazy to bother to use GH commands now and just ask Claude to do the honours.

**burnto** (2026-12-28, https://news.ycombinator.com/item?id=51082476):
Weirdly I have very little urge to churn out web apps, and thus have found little reason to build a factory.

> **number6** (2026-12-28, https://news.ycombinator.com/item?id=51082537):
> I build something the last two month and it does not cut it conceptually. It works for stuff like refactoring but if you need frontend workflows I need something to interact with. I have a session upfront where I have a prototype and then if I like design and user flow I tell it to build it. Then to test it with personas and these report back and give screenshots.
> 
> In the factory setup this is automated but it's missing the interaction and leads to a lot of islands that are not really connected

**skydhash** (2026-12-28, https://news.ycombinator.com/item?id=51082528):
> _However I'm coming to the opinion that for most things it's better to just publish about the high-level concepts and design decisions etc (like this post) rather than bother with publishing the code._

It would be neat if there was an actual explanation on WHY a system is actually needed. Like what is the actual problems being solved. A good description of the problem can be even more interesting than a description of one solution.

Example (those may not be the real problems)

We need to repeat the same commands for building a program

-> Shell script

Some files do not have to be rebuilt every time

-> Make

Systems are too much different and we need to vary the configuration

-> Autotools

Actually there isn't a need to support that many systems, and m4 macros are too weird

-> Cmake

Still too weird

-> Meson

> **bandrami** (2026-12-28, https://news.ycombinator.com/item?id=51082561):
> This is just the old sysadmin in my talking but I really don't think "there isn't enough software in the world" was the actual problem ~3 years ago

> **vmt-man** (2026-12-28, https://news.ycombinator.com/item?id=51084342):
> You forgot about security (auth, isolation) and common memory (beyond markdown files, it's not scalable)

> **estetlinus** (2026-12-28, https://news.ycombinator.com/item?id=51085122):
> +1. Wth are you guys actually building? Is the software factory producing anything, or is the factory itself the product?

**sisve** (2026-12-28, https://news.ycombinator.com/item?id=51083127):
This is my setup as well :)

- Forgejo

- ArgoCD

- Tailscale / Headscale

- K3s with Hubble

- Dependency-Track

- Apps in Go, plain HTML or Astro for frontend, REST APIs with Swagger

- Authentik

- RustFS

- Sweego

- Connected a phone to receive SMS for MFA

- Grafana stack (Loki, Prometheus, Tempo)

Works great. Do not look at PRs.

> **frostbyte64** (2026-12-28, https://news.ycombinator.com/item?id=51083498):
> SMS for MFA is a poor choice. Maybe go with TOTP or passkeys?

> > **sisve** (2026-12-28, https://news.ycombinator.com/item?id=51084992):
> > Yeah, should prop added context on that. Not my application, only mfa option they had. Just automated a lot against it.

**gw0** (2026-12-28, https://news.ycombinator.com/item?id=51083347):
Why Incus as agentic dev environment next to K3s? Why not just spin up per-project dev containers in K3s? Anyone using K3s as OpenShell backend?

**aussieguy1234** (2026-12-28, https://news.ycombinator.com/item?id=51084017):
I've built my own software factory using NixOS containers and a multi stage workflow that follows traditional SDLC instead of modern Agile.

I've set things up with SimpleX messenger for notifications so I can focus on other things while stuff is being built and not have to constantly monitor the agents.

The good thing about SimpleX is no phone number or email is required to register, which is perfect for AI Agents.

I made a simple skill so they can use the SimpleX CLI client to contact me.

**coffeebeqn** (2026-12-28, https://news.ycombinator.com/item?id=51085101):
How do you manage context in long running large projects? Is it one main agent that tries to compact and delegate

> **mmaksym** (2026-12-28, https://news.ycombinator.com/item?id=51085769):
> 2 ways:
> 
> - one super agent which do everything
> 
> - deterministic server, who keep all context and delegate small piece of work to agents
> 
> I have chosen second, but also have a planner agent who control what was done, what missed, or what was already done in another task, so no need to do it again

> > **timcobb** (2026-12-28, https://news.ycombinator.com/item?id=51086438):
> > > - deterministic server
> > 
> > Interesting! So is this with a harness?

> **timcobb** (2026-12-28, https://news.ycombinator.com/item?id=51086420):
> I've been using main agents per area of work that coordinate tasks. You can use one of these coordinators for maybe 10-15 concurrent agents depending on the model?
> 
> I found that having agents record things like token use and task time helps figure out optimal things for your workload, because, in my case, agents recorded their time and token spends and determined that working 120k tokens after initial edit yielded the best net token spend for my recent workflows.
> 
> So it's like: coordinator -> agent, task onboard +120k output -> writes summary and hands off to the next agent, until the task is done.
> 
> Reviews, in my experience, are a different beast.
> 
> In any case, having the agents keep meticulous records, which is easy with agents, is what you can leverage to tune your setup.

> **Mudit_77** (2026-12-28, https://news.ycombinator.com/item?id=51087202):
> I am currently using claude projects. Its very easy to have multiple chats around the project in the same place. Claude automatically handles compaction and multiple threads.
> 
> But sometimes I have to use codex, antigravity and claude code. In those scenarios I am currently using obsidian as common brain and tracker where if any of the agent makes any progress will have to commit to obsidian so that all agents working on the same project know. They all three can communicate with each other directly through this obsidian mcp and a local tool i have created.

> **matalbodev** (2026-12-29, https://news.ycombinator.com/item?id=51100685):
> I've been using companions per project, keeping a small notebook. Splitting subject by thread, each thread keeping context of its own tasks.
> For context compaction I let the harness auto-compaction making it.
> I think making a tool that works for you is the best way to handle multi agent, I made one for me if you want you can have a look and take inspiration https://github.com/getomac/omac

**hmcamp** (2026-12-28, https://news.ycombinator.com/item?id=51085532):
Interesting

**embedding-shape** (2026-12-28, https://news.ycombinator.com/item?id=51085830):
Whenever people share these things, can you _please_ also share the actual output, some example of what this "software factory" produces, concretely?

I get the want to share how things are setup, but what am I supposed to be able to take away from it, when I cannot see if it actually works out in practice?

The few times people share their vibe-coded applications made by these software factories, they end up sharing stuff that just seems utterly broken and with zero thought behind it. Most of the times though, people share the design/architecture of the software factory, but never any outputs, which I think makes you draw the conclusion that it doesn't actually work in practice.

> **coder-pm** (2026-12-28, https://news.ycombinator.com/item?id=51089180):
> I’m working on a Docker sandbox for Claude Code, it’s a bash script with multiple OS support, over 50k lines of code. 59 releases since March, 3 in December, 6081 tests,  4386 planted bugs with mutations. I still have to do a manual tests before every release, led by the agent but still that’s why only way, I cannot automate it. One of the recent releases was the egress support, it took me 2 months to build it, I struggled with the amount of manual tests, the complexity and security part of this feature was blocking me all the time, Claude was triggering the guardrails, was making a lot of mistakes and that caused me stopping for some time. Finally Fable 5.2 made it but it took a while… I still cannot get around reducing the amount of manual tests for bash and terminals.

**__alexs** (2026-12-28, https://news.ycombinator.com/item?id=51086431):
I am building something pretty similar myself, it looks like this:

Things I'm pretty happy with:

1. GitHub, for all the public-facing parts of my projects.

2. Artifact Server, the open source Claude Artifacts replacement from Plannotator.

3. PocketID, to provide authentication to my factories' interfaces.

4. Anthropic, OpenAI and OpenCode for inference.

5. Beads, for agent task lists, project management and memories.

Things I'm building myself and slowly open sourcing:

1. Wicket, my model gateway, gVisor sandboxing and agent orchestration framework for running agents in secure cloud and local environments.

2. Microforge, my code forge for agents. Helps them do code review, run CI workflows and get everything merged safely.

3. Footprint, my evidence-based linter and static analysis tool to try and nudge agents to build code according to practices that work for models, rather than humans.

Things I am still looking for:

1. An agent UI I actually like. Zed, Orca, T3, Paseo? I need something to spend time actually talking to agents in.

2. A UI for beads that's actually good. Sorry b9s, you're the best, but not quite _it_.

I started trying to use off the shelf parts for more of it, but a lot of stuff (e.g. Forgejo) was not really built with agents in mind, which makes giving them the level of freedom and automation I wanted quite hard while still having reasonable guardrails on them.

> **smashed** (2026-12-28, https://news.ycombinator.com/item?id=51088751):
> I'm building in the same area, mostly tailored to self-hosters.
> 
> I'm not entirely convinced yet we need to reinvent issue tracking and forge. As long as there is a good API available I find agents are perfectly capable of using the traditional tools.
> 
> In fact for the sandbox I used good old docker also. You did not list any sandbox tool?
> 
> For UI, I settled on AHP as the protocol between the harness and the Web UI. Its what Microsoft is pushing to integrate harnesses within VS code so it should have some pull. The protocol solves the main custom UI problem, especially nice since I can have Claude, Opencode and Pi speak the same language so the same UI can be reused.
> 
> Links in profile and feel free to reach out.

> > **__alexs** (2026-12-28, https://news.ycombinator.com/item?id=51089237):
> > I'm using Docker with gVisor to sandbox the agents and do secret replacement and egress control.
> > 
> > I think GitHub is pretty feasible as a forge still and I try to integrate with it quite closely but I wanted to have a good self hosting option and found Gitea and Forgejo pretty lacking for CI, merge queues and some other ideas I'm working on.
> > 
> > AHP looks interesting thanks for mentioning it!

> > > **smashed** (2026-12-28, https://news.ycombinator.com/item?id=51089360):
> > > > Docker with gVisor to sandbox the agents and do secret replacement and egress control
> > > 
> > > same. I was also able to add microvm support using Kata runtime. So for lightweight agents I can use gVisor and when I need a full VM I can use kata. Useful for a clean docker-in-docker solution for example.
> > > 
> > > Kind of sad that we all seems to be building the same things now though.

> > > > **__alexs** (2026-12-28, https://news.ycombinator.com/item?id=51090168):
> > > > I think we should take it as validation that the implementation is going in the right direction :)
> > > > 
> > > > I'll probably be posting all the code on GitHub soon, I'll shoot you a message when I do.

> > **ubermuda** (2026-12-29, https://news.ycombinator.com/item?id=51096881):
> > > I'm not entirely convinced yet we need to reinvent issue tracking and forge. As long as there is a good API available I find agents are perfectly capable of using the traditional tools.
> > 
> > 100% agreed on that, the kanban app I use has a CLI that allows an agent to watch events from the board and react to them through an MCP or the API. Before that I was building and using some much more complicated systems (work queues that would wake agents etc), and honestly I would not go back. The simplicity is the feature here.

> > > **__alexs** (2026-12-29, https://news.ycombinator.com/item?id=51101875):
> > > I had 2 problems with just relying on them doing stuff like using CLI to wait for code review or CI.
> > > 
> > > First smaller models would just go off track and forget to do it sometimes and end up not waking up again.
> > > 
> > > Second every agent reserves memory that other stuff could be using. 
> > > Sleeping is a waste of resources.
> > > 
> > > If I wasn't self hosting half of this or had more token spend I might not care so much about this part of the problem :)

> > > > **ubermuda** (2026-12-29, https://news.ycombinator.com/item?id=51104134):
> > > > Yeah I feel you with the waste of resources. I have an orchestrator that micro-manages agents, analyzes and optimizes token spend and resource allocation. I don't really use it anymore because it's complex to develop, maintain, and use.
> > > > 
> > > > Instead I decided to explore other ways to reduce the footprint of my stack: I've started rebuilding some of my tooling in zig (from php or go) and I am seeing huge gains in memory, cpu usage, and latency. The orchestrator is now just whatever harness I decide to throw into the mix (currently claude code) + skills + glue between services.
> > > > 
> > > > Obviously, I'm losing the deterministic aspects of an actual orchestrator, and I could rebuild the orchestrator in zig and get the best of both world, but that wouldn't solve the "complexity I have to maintain" problem.

> **aleqs** (2026-12-28, https://news.ycombinator.com/item?id=51092953):
> It's pretty hilarious that GitHub is the first thing you list as something you're happy with, and then end with 'forgejo was not really built with agents in mind... automation is quite hard..'. Which is just, objectively, completely obvious bullshit and makes no sense at all.

> > **__alexs** (2026-12-28, https://news.ycombinator.com/item?id=51095738):
> > You seem very upset about this. Sorry if I offended you somehow.

> > > **aleqs** (2026-12-29, https://news.ycombinator.com/item?id=51096660):
> > > Just calling out the very obvious contradiction, which you don't deny or explain in any way... I see from your comment history that you had some negative interactions with the forgejo project, I have no comment on that, but attempting to claim GitHub, which is now notoriously unreliable and broken, where people get banned by AI for using AI, a platform owned by Microsoft, one of the most open-source hostile companies ever - to claim that it is somehow better automateable than a completely open source, self-hosteable project, which has unlimited (especially with AI) extensibility and a programmability - that's just objectively obviously untrue.

> > > > **__alexs** (2026-12-29, https://news.ycombinator.com/item?id=51101061):
> > > > I didn't claim that and actually built my own escape hatch for it.

> **whattheheckheck** (2026-12-29, https://news.ycombinator.com/item?id=51098017):
> Is this not just a compiler for English at this point? What is the ultimate input to a software factory other than a programming language?

**jordz** (2026-12-28, https://news.ycombinator.com/item?id=51087190):
This last year has been unprecedented in how much my tooling has moved around. Tailscale was always my catalyst for being on the move and always feeling securely connected to my home development and agentic environment.

I’ve  moved from mosh + tmux which I used for the first half of the year quite extensively (loved that setup), to now using T3 across all machines and phone over Tailscale. This has been another order of magnitude of difference to both my personal and work life. Claude, Codex AGY all able to work cross-functionally should I need it.

I connected to my local DGX and RTX clusters for local models to test out Pi and have a local LLM gateway in front of everything too.

I love T3 and I love Tailscale.

> **tshaddox** (2026-12-28, https://news.ycombinator.com/item?id=51087836):
> T3 is really great for doing everything from my iPhone. I’ve also got Rex running on my home servers just to have a second way in from my iPhone, which was convenient during yesterday’s T3 Connect outage ;)

**stavros** (2026-12-28, https://news.ycombinator.com/item?id=51087437):
I just use Github with a small mini PC running https://symphony.stavros.io/. It's been fantastic in that I can make stuff from my phone with proper image support (for mockups), a ticket-based workflow that abstracts the work from the process, and even a 3D viewer for when I want to look at some CAD designs.

**diminish** (2026-12-28, https://news.ycombinator.com/item?id=51088126):
why do i hate software `factory` term? software was never built in a factory.

> **__oh_es** (2026-12-28, https://news.ycombinator.com/item?id=51088701):
> I would agree with you in the literal sense but there are a lot of parallels and prior art. Kanban, sdlc, and lean all have roots in manufacturing and have been successfully been used in software engineering.
> 
> The goal or phoenix project may be an interesting read

**unixhero** (2026-12-28, https://news.ycombinator.com/item?id=51089234):
I push  docker images to to a self hosted docker registry and then have claude build Cloudron app definitions which is stored on a github repo .

I can then add it to my cloudron instance and enjoy all the batteries included like letsencrypt, backups, new version habdling, domain name handling and so on.

**brainzap** (2026-12-28, https://news.ycombinator.com/item?id=51090431):
I have a similar setup but proxmox with VMs, each AI gets its own VM, this allows them to go ham with root access. I reset them from time to time.

**mandeepj** (2026-12-29, https://news.ycombinator.com/item?id=51097885):
That’s as further away from a “software factory” as it could be. It’s a glorified CI/CD pipeline.

