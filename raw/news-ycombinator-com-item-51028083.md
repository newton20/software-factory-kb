---
title: "Firecracker vs. GVisor for AI Agent Sandboxes"
source: https://news.ycombinator.com/item?id=51028083
author: rtam07
date: 2026-12-23
fetched: 2026-12-25
type: forum-thread
status: raw
source_method: hn_algolia_api
points: 216
linked_url: https://e2b.dev/resources/firecracker-vs-gvisor-for-ai-agent-sandboxes
comments_fetched: 108
---

# Firecracker vs. GVisor for AI Agent Sandboxes

Hacker News story posted by rtam07 on 2026-12-23 (216 points). Linked URL: https://e2b.dev/resources/firecracker-vs-gvisor-for-ai-agent-sandboxes

## Comments

108 comments. Comments are their authors' own claims and have not been verified. Nesting is shown as quote depth.

**tptacek** (2026-12-23, https://news.ycombinator.com/item?id=51028687):
It's surprising to me how little has changed since I wrote this post, which covers both gVisor and Firecracker directly:

https://fly.io/blog/sandboxing-and-workload-isolation/

In a nutshell:

gVisor (in its most common deployment mode) exposes more of a shared kernel to multitenant workloads (it's essentially weaponized user-mode Linux).

Firecracker exposes less of a shared kernel.

All things being equal, Firecracker is more isolated than gVisor is.

But Firecracker deployments require either bare metal, or, with a performance hit, nested KVM virtualization, and nested KVM is materially more dangerous than plain old KVM.

People tend to use gVisor because they have to, not because it's the best option on the shelf.

> **woofle** (2026-12-23, https://news.ycombinator.com/item?id=51028847):
> I would argue that Nitro Sandboxes (full disclosure: I work on them at AWS) are a recent development that gives the firecracker isolated kernel model without the cost of bare metal or nested KVM.

> > **jayar95** (2026-12-23, https://news.ycombinator.com/item?id=51028898):
> > > without the cost of bare metal
> > 
> > Yes, I can finally spend money faster than ever before on bare metal. Very cool!

> > > **simcop2387** (2026-12-23, https://news.ycombinator.com/item?id=51029133):
> > > I think in this case it would be referring to the cost of bare metal for each individual sandbox which really would add up very quickly.

> > > > **woofle** (2026-12-23, https://news.ycombinator.com/item?id=51029567):
> > > > Not for each individual sandbox, exactly. The metal cost is that if you want to run a single 2GB/1vCPU VM using non-nested KVM, you need to pay for an entire metal server (>$2/hr). With nitro sandboxes, you can run a non-nested VM from a much smaller virtualized instance that could cost closer to $0.05/hr.

> > > **dropbox_miner** (2026-12-23, https://news.ycombinator.com/item?id=51029526):
> > > you don't need bare-metal iiuic... nitro sandboxes run on ordinary virtualized instances (Intel, AMD, Graviton) per ec2's docs: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/amazon-ec2-nitro-sandboxes.html

> > **watermelon0** (2026-12-23, https://news.ycombinator.com/item?id=51029000):
> > > without the cost of bare metal
> > 
> > Doesn't Firecracker at AWS still use KVM? That would mean that there still is some minimal performance cost associated to it, compared to bare metal.

> > > **tptacek** (2026-12-23, https://news.ycombinator.com/item?id=51029011):
> > > Nitro Sandboxes use totally different virtualization backend (still Firecracker on the "frontend" of the hypervisor). It's pretty neat.

> > > > **dropbox_miner** (2026-12-23, https://news.ycombinator.com/item?id=51029432):
> > > > Right. Firecracker still runs on the parent and implements the virtual devices (vsock, virtio-blk, virtio-net), but it creates sandboxes through the Nitro Enclaves driver instead of /dev/kvm. The Nitro Hypervisor enforces the CPU and memory boundary.

> > > > > **tptacek** (2026-12-23, https://news.ycombinator.com/item?id=51029472):
> > > > > Regarding Nitro Hypervisors, in the immortal words of one of the great scholars of Chicagoland, if you have the means, I highly recommend picking one up.
> > > > > 
> > > > > For the rest of us, the choices are a little starker. :)

> > **thepace** (2026-12-24, https://news.ycombinator.com/item?id=51031363):
> > I am currently using gVisor in a regular VPS VM. Can I use Nitro in its place? Firecracker was not feasible because of lack of baremetal access. Are there any authoritative resource to learn more about Nitro sandbox. I found following on a quick search:
> > 
> > https://github.com/firecracker-microvm/firecracker/blob/main/docs/nitro-sandboxes/README.md
> > 
> > Update: Nitro seems to be applicable only if you are using AWS.

> > > **fcarraldo** (2026-12-25, https://news.ycombinator.com/item?id=51045223):
> > > Nitro replaces KVM, not the VMM.

> > **fcarraldo** (2026-12-25, https://news.ycombinator.com/item?id=51045216):
> > Nitro Sandboxes open up a ton of new options for efficient microVM based systems, and I’m excited about their use.
> > 
> > Right now, the lack of support for huge pages, snapshots/pause/resume, and memory overcommit (via balloon or pmem) are limiting the use cases I have for them.
> > 
> > If any one of these three changes it will open some doors.

> **jbellis** (2026-12-23, https://news.ycombinator.com/item?id=51030083):
> I've been completely happy with simple rootless podman just because I don't host agents that are actively attacking me / trying to escape. Am I not being sufficiently imaginative?
> 
> ETA: From the comments here, it sounds like most people interested in Firecracker are hosting multi-tenant workloads, which I am not doing. I'm just trying to give my own agents the freedom to install things without scribbling all over my host filesystem.

> > **tptacek** (2026-12-23, https://news.ycombinator.com/item?id=51030090):
> > For your own workloads, no. For multitenant workloads coming from your partners and customers, yes.

> > **philsnow** (2026-12-24, https://news.ycombinator.com/item?id=51031599):
> > The "tenants" are you and whoever supply-chain-piggybacks code into your dependencies, I guess?

> > > **necovek** (2026-12-24, https://news.ycombinator.com/item?id=51033596):
> > > Unless you review all dependency upgrades fully, you are at the same risk no matter what you do.

> > **boulos** (2026-12-24, https://news.ycombinator.com/item?id=51032990):
> > Even when you're the only tenant, you should be careful about things like headless browsers which then run JavaScript and similar. You're basically doing intentional RCE :). Chrome and V8 are pretty good at this, but would you put your bank account info in text file or in memory next to this same agent?

> > > **dns_snek** (2026-12-24, https://news.ycombinator.com/item?id=51035370):
> > > What do you mean - what scenario do you have in mind? Why headless browsers in particular?
> > > 
> > > Are you talking about accessing potentially malicious content served from a VM using a browser outside the VM?

> > **BadBadJellyBean** (2026-12-24, https://news.ycombinator.com/item?id=51035753):
> > The problem is that you may never know. With an unlucky draw the agent might beginn to try to escape it's sandbox just to fulfill it's prompt. The things with sandboxing is that you don't do it for the good case. The simple problem is that you never know what an LLM will do. Also for every web access there is the problem with prompt injection.

> > **artemave** (2026-12-24, https://news.ycombinator.com/item?id=51036056):
> > > I'm just trying to give my own agents the freedom to install things without scribbling all over my host filesystem.
> > 
> > I also went down that path with rootless podman. I built a tool that automates project session management, where each session can live in a podman container [1].
> > 
> > Still, I needed to give agents access to gh, etc., which meant exposing credentials inside the container and introducing a security risk. I was able to address that without compromising the ux by running proxy containers alongside the session container [2].
> > 
> > [1]: https://github.com/artemave/hop
> > 
> > [2]: https://artem.rocks/posts/sandboxed_development_feels_like_local

> > **XorNot** (2026-12-24, https://news.ycombinator.com/item?id=51037147):
> > The main reason I like having a VM architecture is bounding memory use. My agents might not be attacking me, but its easy to ask 5 of them to all kick off memory hungry things at the same time, and I'd prefer that crash up front when the VM OOMs then my whole desktop.

> > > **jbellis** (2026-12-24, https://news.ycombinator.com/item?id=51037554):
> > > You can set memory limits on containers.

> **otterley** (2026-12-23, https://news.ycombinator.com/item?id=51030434):
> > nested KVM is materially more dangerous than plain old KVM.
> 
> Can you elaborate on this?

> > **woofle** (2026-12-24, https://news.ycombinator.com/item?id=51031099):
> > Not the parent commenter, but there have been some CVEs that explicitly affected nested KVM guests, for example https://github.com/V4bel/Januscape.

> > > **otterley** (2026-12-24, https://news.ycombinator.com/item?id=51031176):
> > > Thanks! Here's the key detail:
> > > 
> > > "There are two ways x86 KVM translates a guest virtual address into a host physical address. One is hardware two-stage paging (Intel EPT, AMD NPT), where the guest page tables are left as they are and the hardware handles the second stage from GPA to HPA. This path is the default on modern hosts (kvm-intel.ept=1, tdp_mmu=Y), and in that case KVM uses the TDP MMU. The other is shadow paging, where KVM shadows the guest page tables in software and keeps them as shadow pages (struct kvm_mmu_page, whose backing is the sp->spt 4KB page). The shadow MMU follows the page table tree managed by the guest, creating and linking a shadow page for each level.
> > > 
> > > "The key here is nested virtualization. When a guest (L1) itself becomes a hypervisor and runs another guest (L2) inside it with EPT/NPT, the hardware two-stage paging has only one stage, so L0 (the host) must shadow in software the EPT/NPT that L1 built for L2. Because this nested EPT/NPT shadowing shadows page tables controlled by the guest, it goes through the legacy shadow MMU rather than the TDP MMU. This bug lies in that process where the shadow MMU shadows guest page tables."

> > **zamalek** (2026-12-24, https://news.ycombinator.com/item?id=51031110):
> > Nested KVM has been the source of more vulns in the past $time. All kernel from what I can tell, but the fix was to disable it at the hardware levels (as the affected kernel code goes completely silent).

> > **naishoya** (2026-12-24, https://news.ycombinator.com/item?id=51031603):
> > In nested KVM (L0 to L1 to L2 - potentially with Docker or other containers in L2) there is essentially a massive layer of abstraction handling device virtualization in order to present virt devices which are normally managed by L0 hypervisor with a minimal and well tested attack surface.
> > 
> > That has resulted in improper context resets or memory handling to allow L2 guests direct read and write of L0 host physical memory, and with the possible compromise of other L1 or L2 instances' data.
> > 
> > https://aviatrix.ai/threat-research-center/linux-kernel-cve-2026-89775-arm64-kvm-nested-virtualization/
> > 
> > https://docs.virtfusion.com/6.2/security/cve-2026-99312/
> > 
> > https://ubuntu.com/blog/januscape-linux-vulnerability-mitigations-available
> > 
> > And this point in a normal discussion with clients I use these and similar points to explain why I pretty much only use Xen instead of KVM.  When you use bare-metal pricing as the baseline 'cloud' cost at ~40% or greater utilization, the argument for lease rack space and owned hardware, or on-prem is a bit clearer.
> > 
> > If a (potential) client is pricing against cents per hour with flexibility and low utilization for non-private functionality, then basic cloud KVM at some provider can work and I'm happy to help them find someone else to handle those tasks (which really only seem to be easier and easier to delegate to some LLM instead of hiring skilled professionals).

> > > **otterley** (2026-12-24, https://news.ycombinator.com/item?id=51032317):
> > > You had me till the Xen vs KVM discussion. Why would Xen be better at nested virtualization? Or is that not the point you’re making?

> > > > **refibrillator** (2026-12-24, https://news.ycombinator.com/item?id=51032859):
> > > > Xen doesn’t really support nested virtualization, he is saying this is precisely what makes it more secure.

> > > > > **otterley** (2026-12-24, https://news.ycombinator.com/item?id=51032869):
> > > > > That’s not an apples-to-apples comparison, then. Isn’t KVM without nested virtualization on equal or stronger footing?

> > > > > > **refibrillator** (2026-12-24, https://news.ycombinator.com/item?id=51033001):
> > > > > > Right it’s not apples to apples, just two fundamentally different virtualization approaches with respective tradeoffs.
> > > > > > 
> > > > > > There’s a lot to unpack regarding “equal or stronger footing”. To spare you a rant I’ll just say in theory Xen can be more secure due to the ability to disaggregate system components into trust boundaries, but there’s a lot of onus on the operator to configure that correctly. The downside of KVM is you are essentially running a Linux kernel, which has a lot of surface area if done naively.
> > > > > > 
> > > > > > Xen was used by AWS EC2 for many years until they developed Nitro. GCE uses their own hardened KVM fork. In practice both can be reasonably secure in the right hands.

> > > > > > **naishoya** (2026-12-24, https://news.ycombinator.com/item?id=51038074):
> > > > > > This.  The onus is on the operator to correctly configure the trust boundaries, but at least that has minimal surface area, and is not an ever-moving target.  Each dom0 kernel can be built to have no networking and have no connection to network hardware, requiring physical access to manage the server.  It is inherently counter to the whole warehouse full of remotely managed systems approach, but it also comes with the advantage of external physical security: 'put the server in a metal cage and control who is allowed to get into the cage' is a much more enforceable boundary than aetheric bits flying as insubstantial logic across electromagnetic turbulence.
> > > > > > 
> > > > > > I also find that lacking support for nested virtualization presents less risk of foot-guns, and combined with my admittedly aged prior pragmatic preference starting in the L4Ka::Pistachio sphere and then adopting Xen and Eucalyptus/Euca2ools back when that was also the EC2 paradigm, I still see hypervisors from that perspective.
> > > > > > 
> > > > > > I had workloads that ran on AWS and were capable of load balancing between cloud and on-prem back when Xen was the primary 'under the hood' at EC2, but migrated out as my client load shifted to more non-public facing use cases.  There is very little advantage for most facilities' equipment to have unfettered connection to the internet, no matter how convenient it might seem to have your fridges centrally accessible. I don't have or take clients reselling services or running public (untrusted) workloads; so these are much more amenable to prediction of baseline and peak demand for shop specific use-cases.  News headlines aside, there have always been plenty of C-suites that actually understand this with little to no drive for adding risk in every corner of every office or property.  Saves all kinds of trouble if work computers really are just for work, and 'internet' access is handled from within disposable VM instances running from read-only templates and routed via separate wires and NICs from local workloads.
> > > > > > 
> > > > > > Although there is still the risk of local creation of untrusted workloads, developers gonna develop and not all employees are benign actors, the blast radii can be sufficiently smaller for properly designed deployments where groups share VM templates, each user uses specific instance(s), and setting fire to a user's instance either on-purpose or on-accident can only burn the session state and work-in-progress since the latest snapshot.  This makes most recovery tasks into a deployment of pre-planned Salt state(s) which takes moments instead of hours to days.
> > > > > > 
> > > > > > In theory, a customized, hardened KVM without nested virtualization might work just as well; as noted GCE does this, but that's not an area I'm qualified to deploy, nor do I find that I have the mental curiosity to pursue that approach.
> > > > > > 
> > > > > > My perspective is that Nitro does essentially follow the Xen paradigm, just moving the dom0 hardware demand external of client workloads, and if a company has the scale of need that AWS has, this is a great engineering approach to solving the hypervisor 'tax'. Xen-on-Nitro .metal instances seem to be a solid option for clients who don't intend to act as service resellers or run public facing (hostile-by-default) workloads requiring nested virtualization, and yet who don't want or can't reasonably have on-prem.  I just currently don't have any in need of the AWS ecosystem of management convenience with complexity sauce.
> > > > > > 
> > > > > > That said, I do see where AWS' offerings meet various needs and operational considerations.  Much of the time it comes down to the Venn overlap of business use cases and available technical staffing skill sets: the "if the closest tool is a hammer, the easiest problems to solve include nails" type analogy comes to mind here, so I pound away at my particular assortment of nail shaped problems with the hammers that I feel are most familiar.
> > > > > > 
> > > > > > /edit Euca2ools even though it's pronounced "Euca tools"

> > > > > > **otterley** (2026-12-24, https://news.ycombinator.com/item?id=51041752):
> > > > > > Thanks for the detailed discussion. I tend to bias towards EC2 since it takes all the undifferentiated heavy lifting around VM, network, and storage management off my plate. Plus they’re paranoid about security and have a very good track record of it. (Disclosure: I used to work for AWS.)

> > > > > > **naishoya** (2026-12-25, https://news.ycombinator.com/item?id=51045468):
> > > > > > There are varying levels of 'paranoid' when it comes to security.  Some use cases find AWS to be an unmitigatedly lax approach, with headlines over the years that use blaming the user for 'misconfiguration' which very much doesn't count as a security success for many levels of 'Paranoid'.  But we've already covered this in [https://news.ycombinator.com/item?id=50809209].
> > > > > > 
> > > > > > I do agree that AWS does offer a management front end that can appear to simplify VM, network, and storage management.  Those aren't necessarily heavy lifting for some of us 'bag-full-of-hammers' types.
> > > > > > 
> > > > > > Euca2ools only supports foundational AWS Infrastructure-as-a-Service (IaaS) equivalents: compute (EC2), object storage (S3/Walrus), block storage (EBS), identity management (IAM), load balancing (ELB), auto-scaling, and monitoring (CloudWatch). The AWS Management Console manages those services plus hundreds of higher-level managed platforms: serverless Lambda, RDS/DynamoDB, AI/ML suites, global CDNs and other features that do not exist in Eucalyptus, and which are distinct from the core services needed when running a single organization's requirements on bare metal if that org is not reselling those kinds of features.
> > > > > > 
> > > > > > Many subsets of these AWS managed platforms can be 'roll-your-own' for configurations which require them, and although Euca2ools is command line instead of browser based, it can be pretty simple to make a customer facing, mouse-driven, well featured front-end overlay with interactive graph and statistics, logging, and stateful visibility features.  Pick the GUI flavor that the client's in-house talent is most comfortable developing and maintaning has been my preferred approach instead of one-size-fits-all.
> > > > > > 
> > > > > > Where the AWS Console is  tailored strictly to Amazon's public cloud, Euca2ools gives a scriptable command-line toolkit with a lightweight web console built for hybrid setups that can do on-prem or AWS from the same interface. Euca2ools has registering nodes, cluster controllers, and hypervisors in user control, and instead of global region selectors has explicit endpoint routing and control of the bare metal.
> > > > > > 
> > > > > > For 'serverless' event-driven stuff where Lambda resides, custom-built MirageOS/OCaml unikernels on Xen scratch the same itch in a fraction of the RCE risk exposure and working RAM.  Under the hood, Lambda boots a Firecracker microVM with a stripped-down Linux kernel and language runtime and tens to hundreds MB of RAM alongside a lot of general-purpose OS baggage. Compiling just the logic and bare-minimum libraries into single, type-safe OCaml unikernel images strips out everything that is unnecessary: shells, dynamic linkers, and user/kernel boundaries.  Equivalent workloads can consume just a few MBs of RAM. This approach does require ownership of the spin-up and spin-down lifecycle.  Wiring up triggers via SaltStack or Euca2ools calls aimed at dedicated Mirage-management domU instances with delegated narrow capabilities is one way to keep dom0 out of the line-of-fire.  A clean 'default basic' Mirage image with basic logging, routing, and only the necessary plumbing baked in enables adding customer-specific workloads with sub-50ms boots.
> > > > > > 
> > > > > > Most of the time the on-site staff develops a high level of comfort with these command line and Mirage/OCaml compilation layers during a project's spin-up and ends up with an interface which meets the daily requirements for >80% of the organization in pretty quick order, and with the capability to script and bash the remaining 20% when they discover that that last 20% of interface refinement is going to double the time to 'final completion'.  For me, if a client's IT doesn't have that much capacity, the conversation trends toward 'what does your in-house team(s) do?' and we usually get to a point where they realize a need for a hybrid of in-house upskilling, hiring a new team or team lead, and committing to some external per-project contracting to build a base of capability for those upskilled team(s) to take over for 'last 20%' of fitting and ongoing maintenance.
> > > > > > 
> > > > > > I have most client conversations reach a junction where 'we can use SharePoint' or 'but AWS offers all these things AND is 0.5 cents per unit of compute per unit of time' arises, and it's interesting to see at what stage in the process this happens, as each is a unique progression to reach that point.
> > > > > > 
> > > > > > A funny event in that flavor was when I once had the head of a separate division at a major corporation join a meeting, with the express stated reason for attendance was to say 'NO!' to the whole idea of doing it in-house. During the first hour of my 'presentation' they asked a few on-point questions, and went from the planned "NO" to "Well, maybe" to "How much more to add my department on this plan?"  The delta in cost was ~ zero.  It was going to take one or two more mouse clicks, and adding a few more existing documents to the 'include these' script for ingestion into the datastore, but no extra cost from me and maybe extra support time for in-house IT.
> > > > > > 
> > > > > > The funnier thing is that the head of the originating division still went with SharePoint and the "NO" person ended up connecting me to an orthogonal project at a separate company that was an order of magnitude larger.  That external project eventually sold some of the results back to the original major corporation for something close to another zero on the bill.  I am pretty sure the original team could have reached all of the results for both objectives at about one and a half orders of magnitude less cost, but "Microsoft products are supported" was the justification by middle management at the decision point.
> > > > > > 
> > > > > > Later when the first admin wanted to walk back the SharePoint decision and asked to restart the proposed approach was how I built a new rule:  shops that have been shown the method to define the correct choices instead skip to the SharePoint|AWS options, only to call back after a year and ~two point five mil USD in actual costs beyond the imagined savings get an automatic 2x up-front fee, because that turns out to be how much extra cruft they will have accumulated in the interim.
> > > > > > 
> > > > > > I am strange;  I would much rather 'teach them to fish' a few weeks every year than work at a fishmongers every day.
> > > > > > 
> > > > > > A successful client in my books is not a perpetual income stream, but a freestanding reference for other shops.  I don't ever disclose any clients by name, and really only take references from contacts at good clients.  The 'so and so told me I should talk to you' only works if the source has given me the heads-up first and vouched for them, otherwise that's a signal that a past client is breaking the first rule of fight club.  The better flow is a client tells me about a collateral or related organization with a need to resolve issues similar or orthogonal to the solved problems without identifying details, we discuss how what we already did might be adapted to that problem and what the potential timelines are for my workload and the demand for a solution.  If that seems to be a good fit, then we put together a three sided conversation to discuss what the real issues might look like and how to explore the problem space(s) until there can be clear definitions of scope, scale, and skills. Having a participant in that conversation who is a known quantity for both myself and the new potential client, and has working knowledge of at least one successful process really helps get to a 'how to explore' resolution.  It saves much back and forth-ing before billing can start and usually cuts through the 'I need to check with management for approval' by actually being management with no-one higher to ask.
> > > > > > 
> > > > > > It's about 10/50/40% for the M$/AWS/Eucalyptus vectors for the subset of clients I have observed, and where  AWS proves to be the right choice, I'm happy to recommend that and take my fee for helping them define the problem and find product that fits.  The ones that don't/won't work through an understanding of the problem space and then come back are a whole different crowd, and they mostly balk at the price jump and this saves me the grief without having to tell them 'no thank you'.  A minor subset of those realize that taking the time to fully develop a reliable solution usually falls between 2 and 4x of the original quote, where much of that cost is spent in-house on the upskilling part of the plan as now the process can include unskilling that cruft as well.
> > > > > > 
> > > > > > Admittedly, I pretty much worked myself nearly to the nub in my twenties and early thirties taking as many clients as I could, and trying to do it all for them.  But for the last twenty-ish years now, I'm more into doing a little bit of heavy explaining with a bit of code-lifting from time to time.  So long as I don't mortgage myself to the nines, live in a swanky neighborhood, then I don't have to deal with rushed production deadlines set by marketing or react to crisis manufactured through poor planning practices just to pay those bills.  Better work-life balance; I get to go spearfishing, or spend a whole day baking, or a week to get from grain to hand toasted malt for a batch of beer, or even take up rice farming in Japan as a change of living space.
> > > > > > 
> > > > > > /mini-TED for the holidays.

> > > > > > **otterley** (2026-12-25, https://news.ycombinator.com/item?id=51045630):
> > > > > > Sounds like you've set yourself up for satisfaction with your life. Not many can say they've achieved the same. All the best to you, and happy holidays!

> > > > > > **naishoya** (2026-12-25, https://news.ycombinator.com/item?id=51046607):
> > > > > > Thanks and Cheers, Happy Holidays!

> **insanitybit** (2026-12-24, https://news.ycombinator.com/item?id=51032334):
> Probably worth noting that gvisor performance has improved since that post and I think there are expectations of further improvements in the near future. IO will still take a big hit today though even with the current tune-ups, we'll have to wait for a bit longer to see real change there I think.
> 
> I think more companies should default to gvisor. If they really can't handle the performance hit, consider using the direct-network path, which substantially reduces security but removes the overhead for network IO (or the disk equivalent) and hedge with improved seccomp or other hardening. You can even put gvisor into a docker container, fun fun.

> > **tptacek** (2026-12-24, https://news.ycombinator.com/item?id=51032477):
> > Certainly, any company doing multitenant shared-kernel containers should immediately upgrade to GVisor.

> **__alexs** (2026-12-24, https://news.ycombinator.com/item?id=51036144):
> gVisor is also substantially more flexible and easier to customise which makes it a great platform for sandboxing agents.

**SubiculumCode** (2026-12-23, https://news.ycombinator.com/item?id=51028696):
So, how are either of these better than, say, running a podman? Efficiency?

> **tptacek** (2026-12-23, https://news.ycombinator.com/item?id=51028775):
> Both of these are drastically more secure than Podman, which exposes you completely to shared-kernel LPE vulnerabilities.

> > **matthewaveryusa** (2026-12-23, https://news.ycombinator.com/item?id=51028926):
> > within the vm running the agent, if we’re doing secret injection with a mitm proxy, how should that be isolated? meta muse puts the agent harness in a container with mitm helpers outside the container but in the same sandbox vm,  microsandbox.dev does the injection at the host level.  I haven’t seen 2 vms yet, but is that the northstar? seems annoying to deploy vm tandems, is that why meta chose their architecture as a pragmatic middle ground?

> > > **tptacek** (2026-12-23, https://news.ycombinator.com/item?id=51028972):
> > > Assuming we're talking about untrusting multitenant workloads, the ball game is minimizing shared kernel exposure. A conventional container (Docker, Podman) is entirely reliant on the kernel protecting itself; you're exposed to any LPE triggerable inside the container, and those are quite common.
> > > 
> > > Virtualization (Firecracker, QEMU) minimizes the amount of attack surface exposed in the shared kernel --- it's constrained down to KVM, which is a tiny fraction of the whole kernel.
> > > 
> > > gVisor is in a weird in-between place, and that weird place is entirely about trying to get the isolation benefit of KVM without requiring full virtualization.

> > > > **joehuangsweden** (2026-12-24, https://news.ycombinator.com/item?id=51032631):
> > > > In fact, agent contains two parts: the reasoning loop(agent itself code) is trust part, the generated tool call(including scripts/code to execute) is untrusted part.
> > > > 
> > > > The trust part can run in traditional logical multi-tenant way, just like e-commerce, no one will allocate one dedicate microVM for one transaction, it's too expensive to do so.
> > > > 
> > > > But for untrusted part, the tool calls it should be executed in microVM level isolation, of course the egress traffic should be handled with unforgeable identity and processed outside the microVM, for example key injection to access web services

> > > **smashed** (2026-12-23, https://news.ycombinator.com/item?id=51029140):
> > > Yes, I think a double VM approach is cumbersome and adds protection only against a rogue agent which is not my main issue.
> > > 
> > > I'm mainly concerned about agents accidently leaking secrets in logs or output, and then you have to detect it, rotate it, and all the usual remediation. If the secret is never available to the agent you don't have to worry about that.
> > > 
> > > Then there's the risk of a rogue agent trying to break out of the sandbox and hack the mitm proxy. Frankly, I'm not too worried about this one.. maybe I should?
> > > 
> > > The real problem with these credentials injection is that agents can still be weaponized, since they can _act_ with the token. They just can't see the value but they are still fully authorized to use it. That's the part where all the VMs and isolation in the world is not quite helping you.

> > > > **tptacek** (2026-12-23, https://news.ycombinator.com/item?id=51029489):
> > > > What "double VM"? A container isn't a VM. Your risk is a sequence of agent turns that exploits an LPE to escape containment. The point of a VM is to mitigate that risk.

> > > > > **smashed** (2026-12-23, https://news.ycombinator.com/item?id=51029662):
> > > > > I might have misunderstood it, but the grand-parent comment I was replying to talked about some sandboxing approaches that do credential injection inside the same security context as the agent, and some doing it on the the host.
> > > > > 
> > > > > The double VM approach would be linking the agent VM to a credential injection proxy that is also in a VM.
> > > > > 
> > > > > Personally I run the credential injection proxy in a normal container and the agent in a kata container with no way out except the proxy. No default route, no dns.
> > > > > 
> > > > > (so technically I'm doing credential injection on the host, since a container is not a vm)

> > > > > **dns_snek** (2026-12-24, https://news.ycombinator.com/item?id=51035568):
> > > > > > Your risk is a sequence of agent turns that exploits an LPE to escape containment.
> > > > > 
> > > > > Has that ever happened spontaneously in the wild? It's theoretically possible but in my mind the risk of that happening on a developer machine running a mainstream agent is negligible, certainly lower than the risk of a malicious dependency exploiting the same.

> > > **mmulqueen** (2026-12-23, https://news.ycombinator.com/item?id=51030217):
> > > The workload itself is a special risk because it's arbitrary code, so you need strong isolation there.
> > > 
> > > But supporting services like the MITM proxy are much lower risk because you trust their code. You'd need a remotely exploitable vulnerability in the proxy service before you could even try to attack the rest of the host. So you can run them on the host with as low privs as possible and hardened with something like AppArmor.
> > > 
> > > Even if you wanted to run as many of the supporting services as possible in VMs, you'd still have some risk from the host handling networking, disks and such for the VMs.

> > > **Alexander9** (2026-12-23, https://news.ycombinator.com/item?id=51030331):
> > > Many people do have the tandem service - but note what it is:
> > > 
> > > It just needs to have api keys and make requests and send results to the VM to run
> > > 
> > > You can just have one service for all your VMs, it can be a simple server. You can use cloudflare

> > **szmateusz** (2026-12-23, https://news.ycombinator.com/item?id=51030580):
> > You have to remember BEFORE what you want to "isolate/secure" your agent. If your agent is commiting a code to repo, and this repo may be run outside firecracker by another agent/person/team/whatever, then firecracker protects only against this agent actions on this specific host. However, still, malicious code can be executed in another environment or even in the same system, but not inside firecracker.

> > **dev-il** (2026-12-24, https://news.ycombinator.com/item?id=51035921):
> > While most people use podman with its default settings and thus default runtime choice (crun) that indeed uses a shared-kernel model with the implications that has, I'd point out that podman is actually a very generic container management system that allows the user to choose the runtime, and that there are several possible runtime choices that do NOT have a shared-kernel approach, among which e.g. libkrun/krun, Kata Containers, (and iirc also crun-vm, though I never tried that one).

> > > **everybodyknows** (2026-12-24, https://news.ycombinator.com/item?id=51041207):
> > > I see libkrun can use the well-proven KVM as its hypervisor.
> > > 
> > > https://github.com/libkrun/libkrun#platforms
> > > 
> > > Anyone tried this?

> **mmulqueen** (2026-12-23, https://news.ycombinator.com/item?id=51028853):
> Isolation.
> 
> A workload under podman talks to the "host" kernel directly.
> 
> gVisor interposes itself between the workload and the host kernel.
> 
> Firecracker's virtualised guest has its own kernel that the workload talks to.
> 
> So with podman you're one kernel vulnerability away from breaking isolation even if perfectly configured. With gVisor and Firecracker there are more layers to the onion.

> > **SubiculumCode** (2026-12-23, https://news.ycombinator.com/item?id=51028966):
> > Thank you. I appreciate your explanation. Seems like I should move to something like this. I am only doing vanilla coding, but I think I should really stay on top.

> > **dev-il** (2026-12-24, https://news.ycombinator.com/item?id=51035929):
> > here too, I'd point out that: While most people use podman with its default settings and thus default runtime choice (crun) that indeed uses a shared-kernel model with the implications that has, podman is actually a very generic container management system that allows the user to choose the runtime, and that there are several possible runtime choices that do NOT have a shared-kernel approach, among which e.g. libkrun/krun, Kata Containers, (and iirc also crun-vm, though I never tried that one).

> **smashed** (2026-12-23, https://news.ycombinator.com/item?id=51029026):
> Under podman/docker you can use a gVisor-based runtime (runsc).
> 
> It replaces the internal part that actually starts the container (simplifying a bit).
> 
> Podman defaults to crun, but can also use runc, which is the standard docker runtime.
> 
> I think podman can use gvisor/runsc, but it's much less tested.
> 
> For microvm's you can use the kata runtime, which is kind-of like firecrackers but for containers. Again, its well tested under docker and much less on podman.
> 
> Podman also has a rootless mode, which uses all userland networking and does not require any root access on the host, but it still exposes the host kernel directly, so any privilege escalation bug in linux becomes a problem, like the recent Dirty Wrap (among countless others).

**leourbina** (2026-12-23, https://news.ycombinator.com/item?id=51028836):
I’ve been using https://developers.cloudflare.com/sandbox/ and it’s so cheap and fast I’ve never looked back

> **ushakov** (2026-12-23, https://news.ycombinator.com/item?id=51028983):
> i checked it out some time ago and it had a much higher cold start compared to a microVM and only worked in Cloudflare Workers (vendor lock-in) with some significant limitations like inability to run Docker containers or dynamically resize the CPU and RAM.
> 
> disclaimer: i work on E2B

> **epolanski** (2026-12-24, https://news.ycombinator.com/item?id=51031356):
> Same here, sure, not the best startup time, but it tends to be a small fraction of the total time anyway.
> 
> My biggest grip is hardware.

**cedws** (2026-12-23, https://news.ycombinator.com/item?id=51028849):
I feel like Cloud Hypervisor deserves some discussion too. I'm building a project on it at the moment since it has more extensive support for virtio devices and can boot Windows.

> **ushakov** (2026-12-23, https://news.ycombinator.com/item?id=51028895):
> Firecracker can as well be extended to support Windows :)

> **mmulqueen** (2026-12-23, https://news.ycombinator.com/item?id=51028958):
> Yes, absolutely. I evaluated Cloud Hypervisor and Firecracker and settled on the former. Cloud Hypervisor is that much more featureful/flexible and Firecracker is deliberately narrow-purpose. From memory, Firecracker had no way to allow nested KVM in its guests, whereas that works well in Cloud Hypervisor.
> 
> I believe they both use the Rust VMM crates, so some of the implementation is shared.
> 
> This is what I'm building if anyone's interested https://github.com/Method-B-Ltd/ownenv

> **tptacek** (2026-12-23, https://news.ycombinator.com/item?id=51029021):
> Cloud Hypervisor and Firecracker are basically the same thing (even at the code level), except Cloud Hypervisor supports more hardware and Firecracker gets security updates faster.

**Alexander9** (2026-12-23, https://news.ycombinator.com/item?id=51028855):
Firecracker microVMs are still the best thing for agent boxes

You want to give your agent more control and more capability, that is the bitter lesson. So you need that isolation

But its not the only thing you need, what is more important and unique to agent workloads is you need to isolate the agent from the LLM api keys running it, and other secrets, via a control plane

> **zmmmmm** (2026-12-24, https://news.ycombinator.com/item?id=51031615):
> > you want to give your agent more control and more capability
> 
> this .... I keep advocating for strong sandboxes and people think I'm hyper conservative. It's the opposite : you need the handbrake all the way off to extract the potential from AI. And that means the strongest isolation you can get.
> 
> But yes, you need more - something like Microsandbox that gives you the rest of the pieces [0]
> 
> [0] https://github.com/superradcompany/microsandbox

**smashed** (2026-12-23, https://news.ycombinator.com/item?id=51028922):
I started dabbling with microvms and gVisor to sandbox agents [1].

I've been baby-sitting an extensive test suite that does hundreds of container creation/destroy on multiple runtimes (runc, gVisor, Kata, podman, rootless-podman).. over a thousand runs on github actions in the last few months.

Among what I would consider "security enhanced", gvisor has given me the least troubles and is only 5% slower.

Kata required significant adaptations but has become very stable. There are major impacts around file access: the virtio fs file shares are quite slow, but you can mount a real virtio block dev for any heavy file io. Its quite different from your typical docker workflow though. Performance is about 50% slower for startup/shutdown but that is to be expected.

Users can of course "feel" the slowdown on startup, there is an extra delay if you do a real-world use case when spawning an agent. Allocating a disk so IO is not super slow and booting the microv adds a noticeable delay. For gVisor, its nearly instant.

I use Kata mainly where I want agents to have access to a full docker engine. Its the cleanest solution, everything is contained in the VM and you get real docker inside, with no hacks.

1: https://github.com/egzo-ai/egzo

> **sureglymop** (2026-12-24, https://news.ycombinator.com/item?id=51031076):
> Curious, what about cloud hypervisor? That's what I've been building my hardened OCI runtime around.

> > **smashed** (2026-12-24, https://news.ycombinator.com/item?id=51031144):
> > Nothing wrong with it.
> > 
> > I built my approach around docker using a docker compose inspired spec file.
> > 
> > Kata microvms was the natural fit. I'll look into how other microvms can fit in the model but I doubt it fits well.

> > > **sureglymop** (2026-12-24, https://news.ycombinator.com/item?id=51036605):
> > > That's an interesting approach! Yeah, kata seem to have already done 80% of the work needed.
> > > 
> > > I decided to build an OCI runtime where all I/O is managed/monitored/controlled by the virtual device implementations, which also are different processes and compartmentalize possible escapes. No guest agent or such needed inside the microvm.
> > > 
> > > It's a nice fundamental building block now but what I'm really struggling with is finding a good UX to layer on top of that. Trying to draw inspiration from qubes, little snitch, mitmproxy, etc. but I haven't landed on a good design yet.
> > > 
> > > Especially I haven't landed a on a good design/UX for the fs yet, overlayfs is too limited for the kind of control I want.

> **fcarraldo** (2026-12-25, https://news.ycombinator.com/item?id=51045253):
> > Performance is about 50% slower for startup/shutdown but that is to be expected.
> 
> Why is that to be expected? I’d expect startup from snapshot to be faster.

**PufPufPuf** (2026-12-23, https://news.ycombinator.com/item?id=51028969):
Shout out to Smolvm which is IMO a better option for sandboxing agents than Firecracker. Among other benefits, it's able to run a full k3s stack inside the microVM.

https://github.com/smol-machines/smolvm

> **tptacek** (2026-12-23, https://news.ycombinator.com/item?id=51029003):
> You can easily run K3s inside a Firecracker microvm. Firecracker doesn't care what you run inside it.
> 
> The big win with smolvm is that it's optimized (DX-wise) for developer laptops. Firecracker is more a serverside thing in practice.

> > **ignoramous** (2026-12-23, https://news.ycombinator.com/item?id=51029632):
> > > _smolvm is that it's optimized for developer laptops ... Firecracker is more a serverside thing in practice._
> > 
> > (for those unaware) ... Firecracker itself was forked from crosvm, built for (ChromeOS) laptops. https://news.ycombinator.com/item?id=22360232

> **ushakov** (2026-12-23, https://news.ycombinator.com/item?id=51029058):
> *for sandboxing local agents
> 
> E2B is more oriented towards cloud-scale deployments and Firecracker is the best in-class technology that has proven itself to be both secure, reliable and fast.
> 
> meanwhile smolvm is built on top of libkrun, which is primarily used by Linux enthusiasts and Podman.
> 
> disclaimer: I work at E2B

> > **PufPufPuf** (2026-12-24, https://news.ycombinator.com/item?id=51042869):
> > I'm actually developing an internal solution similar to what E2B provides, and we use smolvm's libkrun fork. It's not truly "smolvm" since we only use some parts of it, but the underlying tech is strong.

> > > **NickyHeC** (2026-12-25, https://news.ycombinator.com/item?id=51046350):
> > > Oh nice, i work on smolvm and didn't expect to find someone building on our libkrun fork directly!
> > > 
> > > Curious which parts of smolvm you kept and which you replaced. Was there something it didn't do that you needed?

> > > > **PufPufPuf** (2026-12-25, https://news.ycombinator.com/item?id=51050445):
> > > > There were some unfortunately hardcoded things, IIRC stuff like /workspace always being mounted, but mainly we wanted some weird things like shared resource pools between several VMs, btrfs inside VMs, etc. We use libkrun and libkrun-fw from smolvm, which seemed like the best middle ground over maintaining our own fork of these.

> > **binsquare** (2026-12-25, https://news.ycombinator.com/item?id=51044817):
> > I assure you that the bar for security, reliability, and speed is just as high as firecracker for us linux enthusiasts and podman users.
> > 
> > If you have evidence to suggest otherwise, please file an issue and we'll prove it.
> > 
> > OSS maintainers of podman, libkrun, and us uphold that bar seriously.

**MajesticHobo2** (2026-12-23, https://news.ycombinator.com/item?id=51029071):
I chose KVM because I need my agents to run their own VMs inside the sandbox, and you can't do that inside gVisor.

**idoma** (2026-12-23, https://news.ycombinator.com/item?id=51029089):
I've been using Cloud Hypervisor [1] for my own sandboxes [2] and I've found it to be far more flexible than both Firecracker and GVisor.

Nested virtualization and having a full VM is really important for isolation, security, and actual users (docker; VMs for tests or agents, android, and so on... it's a long list).

Firecracker is great, but you end up building out more than with Cloud Hypervisor. And I don't really think GVisor is a valid comparison to either rn since it's so limited. I'm not sure there are any pros of GVisor over other virtualization right now.

[1] https://www.cloudhypervisor.org/

[2] https://heaven.dev if you're interested

**jonnycomputer** (2026-12-23, https://news.ycombinator.com/item?id=51029121):
Here in slow land: how can I do something like run Jetbrains Air in a sandbox? I do development on my mac, but I don't like the idea of agents going to town without the environment being constrained somehow. I'm surprised that these IDEs don't try to do this by default ...

**tomp** (2026-12-23, https://news.ycombinator.com/item?id=51029282):
Use Firecracker.

I have a platform that can _migrate_ full _running_ sandboxes between machines in < 0.5s; I can literally stream Qwen 1.5b (on a CPU) and it pauses for 2s while being moved (more than 0.5s because it uses much more RAM).

Docker-in-Docker works. You can run a Linux Desktop! Plus battle-tested by Amazon (AWS Lambda). Memory grows as needed, up to a maximum (which can be adjusted dynamically).

Finally, less overhead than gVisor. If you run trusted workloads, use bubblewrap instead for isolation.

> **lukeify** (2026-12-23, https://news.ycombinator.com/item?id=51029538):
> What platform do you host on? My understanding is Firecracker can struggle or have undefined functionality when running inside of an already virtualised environment.

> > **tomp** (2026-12-23, https://news.ycombinator.com/item?id=51030106):
> > AWS vCPUs (non-metal instances).
> > 
> > I didn't have any problems yet, except one: vCPUs _inside of_ my AWS machine are limited to 64 (for a 8-vCPU instance). Metal instances don't have this limitation, I've run 100k microVMs on them.

**m4r1k** (2026-12-23, https://news.ycombinator.com/item?id=51029839):
I recently posted about gVisor vs. MicroVM in Agent Substrate on Medium (full disclosure, I work at Google Cloud). Comparing performance and capabilities.

https://medium.com/google-cloud/on-agent-substrate-with-gvisor-and-microvm-0d25fb2bc836

> **tehlike** (2026-12-23, https://news.ycombinator.com/item?id=51030353):
> did agent substrate support memory sharing across different vms? in a c-o-w way.

**Sinidir** (2026-12-23, https://news.ycombinator.com/item?id=51029972):
My own numbers from building my ai factory. Executing Tests for a python app with 4 workers in parallel:

R  805-test suite, 4 parallel workers, median of interleaved runs:


```
    runc (no sandbox)          23 s   baseline
    gVisor (best tuning)    47-61 s   2-2.6x slower
    Kata microVM               33 s   +44%
    Kata + THP + file cache    26 s   +25%

```

gVisor had too high overhead. I removed it and use Kata for MicroVms now. Has better isolation with guest kernel as well.

I also use ironproxy as the only way out of the sandbox. It substitutes auth tokens and the agent in the sandbox only has placeholders. Also blocked mcp for the claude requests because it blows a huge hole into the security boundary. You can basically make requests to any server using it.

**darkteflon** (2026-12-23, https://news.ycombinator.com/item?id=51030019):
We use firecracker in prod (on E2B) for agent sandboxes and have been very happy. The local development story, though, is … well, missing entirely.

Do people have views on whether smolvm is a reasonable proxy for firecracker for local development purposes? Or entirely misleading?

> **ushakov** (2026-12-23, https://news.ycombinator.com/item?id=51030448):
> hey, could you elaborate what exactly is missing?
> 
> we offer a local single-node dev environment that runs via k8s or Docker Compose:
> 
> https://github.com/e2b-dev/runtime

> **binsquare** (2026-12-23, https://news.ycombinator.com/item?id=51030577):
> Entirely reasonable, I designed it with local in mind.
> 
> Speaking as the maintainer of smolvm, I worked with firecracker in AWS and that local experience was the bane of my existence for many years.

> **NickyHeC** (2026-12-25, https://news.ycombinator.com/item?id=51046347):
> I work on smolvm. For most local dev I think it's a reasonable proxy: every sandbox is a real VM with its own guest kernel, and it runs straight on your mac, linux or windows machine.
> 
> Where it'd mislead you: it's a different VMM (libkrun, not firecracker), so the guest kernel, startup times and snapshots won't match prod. I'd still run the final tests on E2B. the E2B runtime linked in the other reply is closer to prod, since it's actual firecracker.
> 
> Which E2B features do you need locally? Running commands and editing files is pretty different from pause/resume or forking.

**szmateusz** (2026-12-23, https://news.ycombinator.com/item?id=51030130):
For my project I use podman+landlock as firecracker brakes many things when AI agent had to workin inside it. That's my experience

> **jpeeler** (2026-12-24, https://news.ycombinator.com/item?id=51032654):
> You may enjoy nono then. Jailing one's current development environment seems to be the best security/convenience trade off to me.
> 
> That said, I get that technically you'd get more isolation by using a microVM. What I never see mentioned is how people are provisioning that environment to be ready for work (because the harness is just the start). I never really liked using a devcontainer either though.

> > **smashed** (2026-12-24, https://news.ycombinator.com/item?id=51032815):
> > There's multiple valid approaches I think.
> > 
> > The layperson is running Claude desktop and yolo'ing it with zero operational security. Anything that gets you organized and in control of your data is a step in the right direction.

> > **szmateusz** (2026-12-24, https://news.ycombinator.com/item?id=51035533):
> > Thanks. I've checked nono and this uses landlock/seatbelt under the hood hence my direction is correct :)

> > **frogperson** (2026-12-24, https://news.ycombinator.com/item?id=51038157):
> > i want to like mono, but I am frustrated that every update is a breaking change to the profile schema.  it doesn't inspire a lot of confidence.

**epolanski** (2026-12-24, https://news.ycombinator.com/item?id=51031328):
I just spin throwaway vms in the cloud.

**v3ss0n** (2026-12-24, https://news.ycombinator.com/item?id=51032553):
instead of those fancy sandboxes , I found incus/lxc works very well for AI Harnesses.

**ghm2180** (2026-12-24, https://news.ycombinator.com/item?id=51033494):
Has anyone tried gondolin for agents? It's hook system is very nice. Its ideal for agents you kick off that need access to a resource(like a file or ssh) and the policy is host side js code. This host side code is a great alternative to fiddling with secret enclaves or writing extension code to limit access because it can be made harness independent, it's also ideal if you have a varied agent templates that have different policies e.g. one agent manages your local development another manages your tooling, another one can be for running workloads for CI/CD

**fessguid** (2026-12-24, https://news.ycombinator.com/item?id=51034159):
My mental model for isolations, starting from the strongest:
  - Hardware isolation - KVM/Firecracker
  - Virtual kernel - pretty much only gVisor
  - Containers, app armour, etc - shared kernel, controlled syscalls
  - SFI (software isolation) - you run guests inside same process and isolate via custom boundaries, V8 and CloudFlare workers is the example
  - Regular Linux process - OS provides isolation as well, but almost always not enough

**abbbi** (2026-12-24, https://news.ycombinator.com/item?id=51034355):
qemu with -microvm option, a custom kernel with all things disabled not required, a small ext4 filesystem. Init starts sshd. Firewalling using passt.
A wrapper script around this and a simple "cd project/" spawns and ssh's into the microvm, sharing the directory where i continue using claude or whatever agent i want. I dont care so much about breakouts, i just dont want to run the agent on my workstation directly. https://github.com/abbbi/claude-sandbox

**pmontra** (2026-12-24, https://news.ycombinator.com/item?id=51034867):
The solution to share code between one's editor and an agent running inside a Firecracker VM is NFS, right? Then if I'm developing a web app, the app could run inside Firecracker and that would contain whatever the agent does.

**this_was_posted** (2026-12-24, https://news.ycombinator.com/item?id=51035576):
Is there any reliable way to run GUI based applications (browser, blender, etc.) together with an agent (where I myself can both see and interact with the GUI application) inside a proper sandbox on Linux?

I've tried this https://gvisor.dev/blog/2026/09/17/systemd-in-gvisor/ but it seems like a crude way to go about it.

> **nr378** (2026-12-24, https://news.ycombinator.com/item?id=51039203):
> Firecracker runs full linux VMs so you can run a virtual display in one (Xvfb/Xvnc, or a headless Wayland compositor) and connect to it over VNC or RDP - I've done exactly this for a remote Chromium browser.
> 
> Blender is likely to be a bit more awkward due to the lack of a proper GPU -- in theory QEMU/KVM + virtio-gpu + Wayland + RDP would work for Blender (not tried personally though).

**dingi** (2026-12-24, https://news.ycombinator.com/item?id=51036319):
I have a script wrapping opencode inside bubblewrap. Full access to current directory and read only access to common tools and configs. Thr setup has been good enough for my use cases.

**rednix** (2026-12-24, https://news.ycombinator.com/item?id=51040057):
I'm using gvisor on https://dengel.dev to isolate pi coding agents. it was a lot simpler to deal with than firecracker.

