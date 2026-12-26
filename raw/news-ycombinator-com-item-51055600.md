---
title: "Bash is the only tool a coding agent needs"
source: https://news.ycombinator.com/item?id=51055600
author: hkpatel
date: 2026-12-26
fetched: 2026-12-26
type: forum-thread
status: raw
source_method: hn_algolia_api
points: 110
linked_url: https://ytimesy.com/blog/bash-only
comments_fetched: 111
---

# Bash is the only tool a coding agent needs

Hacker News story posted by hkpatel on 2026-12-26 (110 points). Linked URL: https://ytimesy.com/blog/bash-only

## Comments

111 comments. Comments are their authors' own claims and have not been verified. Nesting is shown as quote depth.

**taosx** (2026-12-26, https://news.ycombinator.com/item?id=51055937):
What about apply_patch, last I tested on gpt 5.x I remember apply_patch was doing much better than edit,read,write

> **hkpatel** (2026-12-26, https://news.ycombinator.com/item?id=51056024):
> I tested it on GPT 6.1 Sol in October against read, edit and write and it came about even. I think for 5.x it may have performed better but empirically as the models get better they require less hand-holding.

**ksemianov** (2026-12-26, https://news.ycombinator.com/item?id=51055995):
How much of “Bash” was actually Python? Did that share go up as the edits got trickier?

> **nextaccountic** (2026-12-26, https://news.ycombinator.com/item?id=51056016):
> That's the point, right? If you have a shell you actually have all tools you may ever need

> > **hkpatel** (2026-12-26, https://news.ycombinator.com/item?id=51056111):
> > Exactly. It had an edit tool the whole time and still used bash.

> > **ksemianov** (2026-12-26, https://news.ycombinator.com/item?id=51056147):
> > It works both ways. Python can shell out to Bash too

> > > **nextaccountic** (2026-12-26, https://news.ycombinator.com/item?id=51057052):
> > > My guess is that bash is nothing special and Python (or JS etc) is just as good. Some harnesses don't even offer a shell, just a python or js interpreter, and it works just fine

> **andai** (2026-12-26, https://news.ycombinator.com/item?id=51056263):
> A bunch of bash tool usage I've noticed just ends up being one-off Python scripts, so I just added a Python shell.
> 
> The agent suggested adding a prelude with useful primitives (for llm, web search, fetching a page as markdown, send notification etc.).
> 
> You can do basically all of that with bash (including the agent itself!), it seems to be a matter of efficiency or ergonomics.

> > **MrDrMcCoy** (2026-12-26, https://news.ycombinator.com/item?id=51057008):
> > Tell us more about how one might add Python shell support, it's advantages, and risks.

> > > **andai** (2026-12-26, https://news.ycombinator.com/item?id=51060393):
> > > I have no idea how to add that, I just told it to add it and it did.
> > > 
> > > Once you have the 50-line bash shell it can extend itself, it can add a GUI, tools, etc. They know how to do everything. I made mine look like Windows XP, lol. https://files.catbox.moe/yd9ib5.jpg
> > > 
> > > As for risks, just give it a machine, and if it blows it up, reset it.
> > > 
> > > I used to say "give it a $3 VPS and if it blows it up, you're down $3" but actually that's wrong, you're down $0 because you can reset it instantly for free.

> **gabriela_c** (2026-12-26, https://news.ycombinator.com/item?id=51056816):
> I think it's an important combination of them being very comfortable using existing tools available via terminal that we all know, plus ability to run code.

**Gigachad** (2026-12-26, https://news.ycombinator.com/item?id=51056011):
I think part of the reason for all the tools is because it’s far easier to manage permissions vs bash.

> **hkpatel** (2026-12-26, https://news.ycombinator.com/item?id=51056137):
> But most agents have bash too, so you have to solve permissions for bash either way.

> > **542458** (2026-12-26, https://news.ycombinator.com/item?id=51056180):
> > Not necessarily. ie my agents run all their commands in a sandboxed FS with no network, but I still want to give them git access - but only certain operations, so I can't just give it "regular" git access via bash... so I end up building a git tool that lives outside the sandbox.

> > **dfee** (2026-12-26, https://news.ycombinator.com/item?id=51056189):
> > you can choose which tools you expose in your harness to your model. bash certainly doesn't have to be exposed.

> > > **dotancohen** (2026-12-26, https://news.ycombinator.com/item?id=51056304):
> > > Bash is pretty much the universal interface on these machines. Banning Bash for a whitelist of tools is like banning free speech for a whitelist of approved words. There's no way to get the flexibility, expressiveness, and power of a full Bash using whitelisted tools.
> > > 
> > > I understand that really is the goal, considering the security implications, but a properly secured Bash is a very worthy goal. And even if one bans Bash, are you going to ban Python as well? Python seems to be, for good reason, the best scripting language for the current crop of LLMs. And it has all the security implications of Bash.

> > > > **socalgal2** (2026-12-26, https://news.ycombinator.com/item?id=51056415):
> > > > One missed quote could be the difference between deleting a folder and deleting your whole hard drive in bash. LLMs make syntax errors. I feel like I'd prefer a better language where this is less likely

> > > > > **jimbokun** (2026-12-26, https://news.ycombinator.com/item?id=51056955):
> > > > > Why would you run an agent under a user that has permissions to delete your whole hard drive?

> > > > > > **ticklyjunk** (2026-12-26, https://news.ycombinator.com/item?id=51060385):
> > > > > > Thanks for that!

> > > **fasterik** (2026-12-26, https://news.ycombinator.com/item?id=51056434):
> > > That would prevent a bunch of useful features like piping the output of commands into other commands or files. Not to mention all the other tools that can shell out by design: find, xargs, sed, awk, perl, python, etc. Much better to put the agent in a locked down container or VM.

> **r_lin89** (2026-12-26, https://news.ycombinator.com/item?id=51056142):
> The test catches stray edits after a run finishes. Blocking them beforehand over a shell means sandboxing the process or guessing what a command string will touch.

> **andai** (2026-12-26, https://news.ycombinator.com/item?id=51056152):
> >permissions
> 
> Alternatively, "give it root on a $3 VPS":
> 
> https://news.ycombinator.com/item?id=44864185

> > **gf000** (2026-12-26, https://news.ycombinator.com/item?id=51058943):
> > That doesn't prevent uploading your private data to God knows where, or causing trouble with remote access (e.g. removing a git repo).
> > 
> > So not a complete solution.

> > > **andai** (2026-12-26, https://news.ycombinator.com/item?id=51060454):
> > > What is a complete solution?

> **thesneakykoala** (2026-12-26, https://news.ycombinator.com/item?id=51056360):
> Yeah I'm a noob, but isn't the issue with bash that whatever you're typing in gets run directly as a command? So there's ways it could go wrong without a chance to recover. The point of an agent is that they wouldn't take action so they already have access to bash but this was the purpose of the other tools.

> > **owebmaster** (2026-12-26, https://news.ycombinator.com/item?id=51058372):
> > There's nothing inherent to the bash alternatives that makes them easier to reverse than bash

> **jimbokun** (2026-12-26, https://news.ycombinator.com/item?id=51056942):
> Why?
> 
> Did everyone forget about Unix permissions?
> 
> An agent should ALWAYS have a dedicated user starting with no permissions, then only whitelist the files or directories it’s allowed to read and modify as needed.
> 
> This problem was solved decades ago when the norm was multi-user systems.  Why does it seem like with LLMs everyone forgot this and act like the only way to control permissions is to run in a container or a VM?
> 
> And btw the container is still just using Unix permissions to control access to files, anyway.

> > **onemoresoop** (2026-12-26, https://news.ycombinator.com/item?id=51057190):
> > Who's make those millions of decisions? We're apparently past the move fast break things, we're in 'I want it now, don't care how' timeframe.

> > **dofm** (2026-12-26, https://news.ycombinator.com/item?id=51057227):
> > Unless you’re suggesting one unix user per concurrently active project/worktree, which is its own management challenge, it doesn’t solve all the possible risks. Not to mention that not all agents are running in a unix environment and potentially not all users will have the permissions to create new users. OS-level lightweight sandboxing generally works within the scope of a single user.

> > > **ericpruitt** (2026-12-26, https://news.ycombinator.com/item?id=51057280):
> > > If you don't want to do full-blown containers or separate users, you can use namespaces for isolation i.e. bubblewrap (https://github.com/containers/bubblewrap).

> > > > **dofm** (2026-12-26, https://news.ycombinator.com/item?id=51057696):
> > > > Yeah -- the equivalent is seatbelt on the Mac. But what I mean is... this is not just ordinary "unix permissions".

> > **andai** (2026-12-26, https://news.ycombinator.com/item?id=51060467):
> > Yeah, exactly. I realized all I need from container is the file permissions, and Unix indeed solved that 50+ years ago. So I just gave it a user on my laptop.
> > 
> > But I constantly have permission issues, where it can read something it shouldn't, or can't read something it should. Probably fixable, but I am dumb. So, soon I just will give it root on a second laptop. (Like giving root on $3 VPS, but more fun and less annoying.)
> > 
> > That way there's just nothing on that machine it shouldn't have. And it can just do everything it needs without using me as meat proxy.

> **meredithbloom** (2026-12-26, https://news.ycombinator.com/item?id=51057388):
> Not a problem when sandboxing is externally-managed and you run the harness in YOLO mode anyway.

> > **ffsm8** (2026-12-26, https://news.ycombinator.com/item?id=51059889):
> > That just means you cannot give it the tools which would allow the full carnage - which itself limits it in certain scenarios unnecessarily.
> > 
> > Eg. You want it to be able to update rows in prod after confirming, but allow full read always.
> > 
> > You could argue that that's aa stupid approach to that problem and the correct approach is to introduce a tool which lets the agent propose changes to be greenlit through a ui which actually helps you identify if that change is desired... But you may not be able to do that in some contexts for organizational reasons

> **gumby** (2026-12-26, https://news.ycombinator.com/item?id=51057892):
> That’s true for any interactive interpreter.

> > **dgellow** (2026-12-26, https://news.ycombinator.com/item?id=51058955):
> > Bash is extremely complicated and a security nightmare in itself. The number of edge cases and weird syntax tricks you have to handle safely is really, really large

> **throw10920** (2026-12-26, https://news.ycombinator.com/item?id=51057943):
> I think that this is a kind of silly idea.
> 
> Any non-trivial _stuff_ that you want to do in an agent will require either a _lot_ of agent tools, or bash.
> 
> I think we're pretty sure that handing a ton of tools to the agent is not optimal, so you're stuck with bash.
> 
> ...which means that you have to implement safeguards around bash anyway.
> 
> The security properties of a harness with bash and a few tools are the same as just bash.
> 
> That's my idea at least.

**neutrinobro** (2026-12-26, https://news.ycombinator.com/item?id=51056049):
Same idea as freehand: https://github.com/microsoft/FreeHand

> **hkpatel** (2026-12-26, https://news.ycombinator.com/item?id=51056086):
> I didn't know Microsoft was building their own harness. Good to know, thanks!

> > **ande-mnoc** (2026-12-26, https://news.ycombinator.com/item?id=51056829):
> > I love how everybody forgets about Copilot CLI.

> **xyst** (2026-12-26, https://news.ycombinator.com/item?id=51056255):
> Cursed name for project though

> > **hkpatel** (2026-12-26, https://news.ycombinator.com/item?id=51056273):
> > XD

> > **georgemcbay** (2026-12-26, https://news.ycombinator.com/item?id=51056312):
> > A̶l̶d̶u̶s̶ ̶M̶a̶c̶r̶o̶m̶e̶d̶i̶a̶ ̶A̶d̶o̶b̶e̶ Microsoft Freehand

> > **zachgray** (2026-12-26, https://news.ycombinator.com/item?id=51056449):
> > totally agree here

> **zachgray** (2026-12-26, https://news.ycombinator.com/item?id=51056435):
> I posted my take on this harness recently also. Bash is great but other code modes also perform bash.
> 
> https://news.ycombinator.com/item?id=51017780

> > **AnonC** (2026-12-26, https://news.ycombinator.com/item?id=51062174):
> > Freehands looks interesting. I hope some of those ideas are taken up by Microsoft and the developers of Freehand.

> **agentdev001** (2026-12-26, https://news.ycombinator.com/item?id=51056562):
> No. Freehand is Bash, plus RSI sugar. The idea here would be closer to mini swe agent.

> > **RomanKornev** (2026-12-26, https://news.ycombinator.com/item?id=51056692):
> > What do you mean by RSI sugar?

> > > **agentdev001** (2026-12-26, https://news.ycombinator.com/item?id=51056932):
> > > The model has access to rewrite the content which is passed as its own context.

> > > > **maxbond** (2026-12-26, https://news.ycombinator.com/item?id=51058130):
> > > > That's context engineering. RSI typically refers to the model being improved over generations of training (with the model itself automating much of the process). What's being improved here is the agent, the model remains static.

> > > > > **jaen** (2026-12-26, https://news.ycombinator.com/item?id=51059292):
> > > > > They probably meant RLM.

> > > > > > **maxbond** (2026-12-26, https://news.ycombinator.com/item?id=51059741):
> > > > > > Rereading it, I think you're probably right. It's an unfortunate collision because the comment works nearly as well either way.

**oldhu** (2026-12-26, https://news.ycombinator.com/item?id=51056052):
With bash only, you cannot insert image/audio to the conversation.

> **hkpatel** (2026-12-26, https://news.ycombinator.com/item?id=51056066):
> We do keep a view image tool for exactly that. The post is about the main coding tools: read, write and edit. Those are the ones bash replaced.

**slopinthebag** (2026-12-26, https://news.ycombinator.com/item?id=51056070):
a few tools (edit/read/write/glob/grep/bash) really help imo

Also a good multiedit tool. Or else agents write python scripts to make edits.

ime “bash” is mostly just a way to run python.

> **hkpatel** (2026-12-26, https://news.ycombinator.com/item?id=51056103):
> I thought so too, but in my history Opus 5.6 had read, write and edit the whole time and still wrote Python scripts. I think it's time we remove them and just give the model bash.

> > **g-b-r** (2026-12-26, https://news.ycombinator.com/item?id=51056452):
> > Was it told to prefer using read, write and edit when possible?

> > **slopinthebag** (2026-12-26, https://news.ycombinator.com/item?id=51057574):
> > depends on the model, astra is addicted to python but neon seems to do just fine using the built in tools. i dont think it hurts to have them, they allow for more readable output and they also catch errors in the edits that otherwise require several more tool calls to fix.

**0xbadcafebee** (2026-12-26, https://news.ycombinator.com/item?id=51056114):
"Need" being the operative word and does a lot of heavy lifting. To be productive in a coding agent you need a lot of different stuff, and saving tokens isn't the desired outcome, it's good work done safely.

I explicitly block codemode, bash, etc from edits due to all the failed calls and crossed boundaries. DeepSeek calls _bash -c_ to save tokens, which I also block, because it's too hard to easily sandbox, prompt for or guide. I have different modes which have different sandbox and permission settings depending on what I want done. Network filter on random bash commands isn't as least privilege as network filter on individual commands.

**qntty** (2026-12-26, https://news.ycombinator.com/item?id=51056179):
What about a `todo` tool?

> **hkpatel** (2026-12-26, https://news.ycombinator.com/item?id=51056215):
> The post is about the main coding tools: read, write and edit. Those are the ones bash replaced.

> **rainonmoon** (2026-12-26, https://news.ycombinator.com/item?id=51056310):
> Have you found this to be helpful? I used to mess with variations of this but I've found in the past ~six months, models are good enough at adhering to the instructions in context that it hasn't been necessary, but that might just be specific to how I've been using them.

> **gerardnico** (2026-12-26, https://news.ycombinator.com/item?id=51059366):
> As of today, my todo tool is just a prompt that tells the llm to store them in a markdown file and it works like a charm.

**Starlevel004** (2026-12-26, https://news.ycombinator.com/item?id=51056252):
Harness UI tools are still useful; "ask question", "todo", etc.

And you get the benefit of both bash and regular edit/mcp tools with code mode, Claude will issue like twenty tool calls in one go with the code mode enabled.

> **gerardnico** (2026-12-26, https://news.ycombinator.com/item?id=51059393):
> What are the benefits of these 2 tools (ask questions, todo) versus instructions in a prompt.

**gavinray** (2026-12-26, https://news.ycombinator.com/item?id=51056253):
"A tool that can do anything is the only tool a coding agent needs."

> **hkpatel** (2026-12-26, https://news.ycombinator.com/item?id=51056376):
> Yeah, but it only became possible because the models got so strong. Earlier models needed a lot more handholding, and that's why we had all those tools.

> > **tomrod** (2026-12-26, https://news.ycombinator.com/item?id=51056537):
> > Tools also control the permission boundary a bit better.

**pitched** (2026-12-26, https://news.ycombinator.com/item?id=51056277):
Bash isn’t one tool. It’s the entire history of all tools ever made!

The article is talking specifically about removing read/write/edit tools from harnesses though. For that, I’ve seen them work a bit better on Windows compared to Bash. Probably because doing dev on Windows is ridiculous so a smaller part of training data.

**andai** (2026-12-26, https://news.ycombinator.com/item?id=51056278):
Nice. Yeah :)

Obligatory shilling:

_Show HN: General purpose AI agent (coding, bash, web search) in 69 lines of bash_

https://news.ycombinator.com/item?id=50918700

Though I did give it a Python shell tool today. (Since it kept running one-off Python scripts in bash...)

**gonzalohm** (2026-12-26, https://news.ycombinator.com/item?id=51056292):
You can do everything in bash for sure. But it's probably not token efficient.

Someone should research that. I think some tools are more token efficient than others.

> **hkpatel** (2026-12-26, https://news.ycombinator.com/item?id=51056367):
> That's what I tested. On the same 10 tasks, bash only used 20 to 38% fewer input tokens than having read, write and edit too, on GPT-6 Astra, GPT-6.3 Astra, Opus 5.5 and Opus 5.6. The numbers are in the post.

> **educasean** (2026-12-26, https://news.ycombinator.com/item?id=51056759):
> Check out Microsoft Freehand. The newest models are actually more cost efficient with just bash when compared against more elaborate harnesses.
> 
> We’re fast approaching a gloomy reality in which human produced tools are becoming more of a handicap than an aid.

> **jimbokun** (2026-12-26, https://news.ycombinator.com/item?id=51056990):
> This article found it was the most token efficient approach.

> **gerardnico** (2026-12-26, https://news.ycombinator.com/item?id=51059358):
> I’m not sure for output (ie edit) but for input, it generally tail or head the bash command leading in fewer token. For instance, it always tails the test command to grab only the errors / summary.

**Stevvo** (2026-12-26, https://news.ycombinator.com/item?id=51056320):
Yet Claude still messes up line endings on Windows every session.

**__MatrixMan__** (2026-12-26, https://news.ycombinator.com/item?id=51056439):
I think bash is too much freedom for an agent, unless its in a VM or something.  Adding or subtracting tools is how I control what it's allowed to do, so I prefer those tools be very narrow in scope.

> **hkpatel** (2026-12-26, https://news.ycombinator.com/item?id=51056450):
> Agreed, I wouldn't give an agent unrestricted bash on a machine I care about. Our cloud chats each run in a VM, so that's where the limit is.

> **globular-toast** (2026-12-26, https://news.ycombinator.com/item?id=51059140):
> It's easier if you just assume agents are buggy and essentially allow arbitrary code execution anyway. Always run in a sandbox.

> **smodo** (2026-12-26, https://news.ycombinator.com/item?id=51060433):
> Yes, exactly. The first tool is an iron clad VM and then just whatever the agent is trained on (bash, python, typescript).

**zachgray** (2026-12-26, https://news.ycombinator.com/item?id=51056444):
Self plug: also really excited in the potential of giving the model exactly one tool and getting the harness out of the way, similar to freehand but with other code modes also.

Easily outperforms all the first party harnesses. This effect is even more pronounced with the last round of model releases

https://news.ycombinator.com/item?id=51017780

**Juvination** (2026-12-26, https://news.ycombinator.com/item?id=51056460):
One of the things I’ve found with tool usage is yes bash is very powerful obviously and lets the agent effectively do whatever you give it access to.

In my own research and harness building I’ve found that creating tools allows the agent to follow a more personalized workflow.

Here are two examples.

This one is a bit less tool usage and more of a wrapper or extension around an agent calling bash. Make the agent give a short description of the bash command being ran. This lets you easily understand what the agent is doing when it does a multiline bash call.

The other example is a purpose-built plan mode. Give the model read only access. Allow it to create a list/plan and let you review it (or have a subagent review it).

> **RomanKornev** (2026-12-26, https://news.ycombinator.com/item?id=51056778):
> Plan mode is something other than a markdown file these days? Wait, people still use plan mode?

> > **Juvination** (2026-12-26, https://news.ycombinator.com/item?id=51056838):
> > I still use it since a first pass of what the agent should do is good. Plus you can always clear the context between runs. This helps remove bloat like searching and other calls from the context that might pollute it.
> > 
> > Obviously wouldn’t use it for simple fixes.

> > > **RomanKornev** (2026-12-26, https://news.ycombinator.com/item?id=51056931):
> > > None of which requires a purpose built plan mode. Don't want it built unless everything is agreed? Just talk. Want it to ask lots of clarifying questions (the usefulness of which is still debated) - just talk or use a skill.
> > > 
> > > Plan mode was always just a prompt.

> > > > **Juvination** (2026-12-26, https://news.ycombinator.com/item?id=51057827):
> > > > Yep so that's why I said that tools are more personalized for your workflow.
> > > > 
> > > > Plan mode is just a prompt with restricted access, however building it into your harness to show you more information is how I like to work. Plus I've found it keeps models on track, to avoid an "early" completion when it can go back and audit what it was supposed to do.

**renegade-otter** (2026-12-26, https://news.ycombinator.com/item?id=51056467):
I've written in quite a few languages, but Bash syntax is by far the most hated one. It's not like I avoid it, I even read the whole O'rly book.

I can't stand bash and writing it.

The problem is - I can't and don't want to read that shit either.

> **hkpatel** (2026-12-26, https://news.ycombinator.com/item?id=51056491):
> Agents love it.

> > **gf000** (2026-12-26, https://news.ycombinator.com/item?id=51058968):
> > They were trained on it for a lack of better alternative (that seen any usage).

> **gerardnico** (2026-12-26, https://news.ycombinator.com/item?id=51059333):
> It’s a wrapper language around the command syntax (ie a list of word called the executable and the arguments).
> 
> There is no variable type for this reason.
> 
> I don’t think you can create another better language based on this constraint.
> 
> Bash is unbeatable when you need a quick programmatic script around an executable and that’s exactly what llm does. Quick command pipelined.
> 
> Because of that, I suppose they reward the model if they use bash or the model has quickly learned that it was the best path.

**manuelsq** (2026-12-26, https://news.ycombinator.com/item?id=51056478):
I assume it doesn't work for local or older models, or does it?

> **patrakov** (2026-12-26, https://news.ycombinator.com/item?id=51058079):
> GLM-5.3-Flash in llama.cpp uses bash on its own and mostly ignores other tools.

**florianlambda44** (2026-12-26, https://news.ycombinator.com/item?id=51056513):
It's also the best way to give them free acess and uncontrol power

**florianlambda44** (2026-12-26, https://news.ycombinator.com/item?id=51056528):
It's also the best way to give them free acess and too much uncontrol power

**b1gHeadian** (2026-12-26, https://news.ycombinator.com/item?id=51056543):
Yes this.

Harnesses have been going the usual software bloat route as dev teams that refuse to read the room seek to build a moat around a tool the model can generate itself.

Have built tools from bottom up around each local model I run and its interaction with hosted models. I don't want to import a bunch of generic opinions about what a harness needs. Reductive generalization leads solving every leetcode sized hypothetical problem  because of muscle memory driving effort to code. But I don't mow the lawn if it's too short. Software isn't as obvious and the habit is wreck the lawn over working it

**vardhanw** (2026-12-26, https://news.ycombinator.com/item?id=51056581):
This was pi.dev's premise since much earlier

**gabriela_c** (2026-12-26, https://news.ycombinator.com/item?id=51056795):
Been noticing this building my own harness

**RomanKornev** (2026-12-26, https://news.ycombinator.com/item?id=51056813):
> Every run passed

Why do these benchmarks always measure token efficiency and not output quality?

See how far you get with a more ambitious prompt and it's clear as day. If there was no need in other tools labs would have deleted those tools already.

**ozlikethewizard** (2026-12-26, https://news.ycombinator.com/item?id=51056831):
Feels like vibe coders acting like this is profound when it is evident that all you need to complete any task is shell access? Wouldn't be suprised if you could drill down further than bash. Every tool we've built on top has been to make our lives as humans easier? Obviously a computer program doesn't need higher level systems to interact with another computer program effectively?

**ianseyler** (2026-12-26, https://news.ycombinator.com/item?id=51056859):
This is exactly one of the use cases at microVM Cloud - a very small Linux VM running only Bash:

https://docs.microvm.cloud/quickstart/bash

**dpc_01234** (2026-12-26, https://news.ycombinator.com/item?id=51056917):
I think it was Pi, which popularized minimal `read`, `write`, `edit`, `bash` combo, and I think this combo made some sense initially, especially for weak local models, but frontier models like Codex were soon after (AFAIR since Codex 5.x) trained and much better at `shell_command` + `apply_patch` combo and alikes.

Especially `edit` tool is kinda tricky for agents, and e.g. Codex seemed turbo-trained to use `apply_patch` perfectly, while made mistakes using `edit` in many versions I tried. On the other hand `apply_patch` was usually unusable for weaker local LLMs that lacked that training.

If you're making your own harness or using some less popular one, you should match the tool shapes of the most mainstream harness the model is meant to be used with. Seems like they are trained together, etc. so it's most optimal to give them exactly what they expect.

Frontier models for like +6 months really, really rip with running shell commands, but I'd say "shell" for them really means Python.

Now, since recently there's also a complication of a codemode, which blures the line between "shell" and "tool" even further and allows agents to skip making more turns just passing stuff around the tools. Using javascript sandbox seems most popular, but in my experience Python sandbox works better. There's also possibility of not doing sandbox in codemode and e.g. just give agent native Python as its codemode tool. Very powerful, very efficient but lack of sandboxing can be problem. I have also tested scheme codemode, Lua codemode, but agents seem best with Python due to their training.

The problem with "only bash" is lack of sandboxing. E.g. in my harness I have custom-made tools that handle sandboxing (network, fs, etc.) and have custom made implementations handling authentication (secrets), etc., async notifications with deadlines, can be tailored or shown only for specific agent role, and also - with incremental discovery - context-bloat-free, especially in codemode. Not to mention that a good codemode tool handling can optimize certain agent patterns not some -30%, but 10x.

Experiments like "only bash tool" are a bit basic at this point, IMO. Even qwen4-35b can use codemode at this point, though in my experience, though without e2e benefit in my experience.

> **hkpatel** (2026-12-26, https://news.ycombinator.com/item?id=51056991):
> Agree on Python. In my history, about 3 in 4 of Opus 5.6's bash edits were Python scripts and nobody told it to do that. We use code mode too, what I removed is read, write and edit. For sandboxing, our cloud agents each get their own machine, so the limits are on the machine and not on each tool.

> > **dpc_01234** (2026-12-26, https://news.ycombinator.com/item?id=51057066):
> > Does the agent ever deal with any authenticated tools? If they are running on a same machine, it could, in theory at least, just access them from the machine it has ability to execute stuff on.
> > 
> > Nice part about tool-level sandboxing is e.g. that harness can handle secrets/auth/external-comms, as a trusted code, while the "shell" of the agents is sandboxed with the appropriate sandboxing solution.
> > 
> > If that's not an issue, then I would recommend just making native Python agent's codemode and let it intermix file-system and shell operations and tool calls in the codemode.

> **octoberfranklin** (2026-12-26, https://news.ycombinator.com/item?id=51057437):
> _The problem with "only bash" is lack of sandboxing_
> 
> What?  Bash and sandboxing are orthogonal.  Use containers to sandbox.  Security and permissions are the OS's job, let it do its job.

**HeavyStorm** (2026-12-26, https://news.ycombinator.com/item?id=51057353):
Argh AI speak is awful to read

**octoberfranklin** (2026-12-26, https://news.ycombinator.com/item?id=51057408):
Agree, and MCP is for losers.

But: the edit tool has two upsides:

1. If you and the agent are editing the same file at the same time (collaboratively) a good edit tool requires that the agent include context in its diff -- so it can't clobber your edits unintentionally.

2. The transcript is easier to read.  This may not matter in a lot of cases (subagents, swarms).

But yeah, the only two tools you really need are `bash` and `subagent`.

**try-working** (2026-12-26, https://news.ycombinator.com/item?id=51057501):
no it's not. agents should use code mode.

**jareklupinski** (2026-12-26, https://news.ycombinator.com/item?id=51057526):
plinking along on an OS which, after login, drops you into an interactive chat session that translates what you want to do into nixos-like configs, bash commands, and scripts that are presented to the prompter before running

things like "set up an nginx webserver with this domain and this kind of web app", "start a weekly update cycle with handoff to this server, here are the keys", "add a minecraft server for me and a few friends"

**erweb** (2026-12-26, https://news.ycombinator.com/item?id=51059252):
It looks like this test only checked cloud models. I'm curious whether bash-only holds up the same way on local open-weight models too.

**bmshlomo** (2026-12-26, https://news.ycombinator.com/item?id=51061473):
hi all :)
A sandbox may not be enough. Anthropic describes a case where the sandbox worked as designed, and data still leaked through an approved address. https://anthropic.com/engineering/how-we-contain-claude

Human approval wears out. In the same article, users approved about 93% of the requests.
Filtering commands is hard. A researcher found eight ways around the command filter in Claude Code. They are fixed now. https://flatt.tech/research/posts/pwning-claude-code-in-8-different-ways

**andreapn** (2026-12-26, https://news.ycombinator.com/item?id=51062255):
Bash should be used most of the time, but imo a completed coding agent need more tools than just only bash. For ex: browser tool to implement/check frontend

