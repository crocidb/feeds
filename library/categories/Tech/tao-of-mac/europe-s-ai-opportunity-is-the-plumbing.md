+++
title = "Europe's AI Opportunity Is the Plumbing"
description = "Around this time of year I start reminiscing about the past year and thinking about writing some sort of predictions, but the way things are going, I’m not sure that’s either interesting or productive.After all, last week I was running a 35B mixture-of-experts model [on a 12GB RT"
date = "2026-12-10T09:04:00Z"
url = "https://taoofmac.com/space/blog/2026/12/10/0904?utm_content=atom"
author = "Rui Carmo"
text = ""
lastupdated = "2026-12-10T14:40:59.315243948Z"
seen = false
+++

Around this time of year I start reminiscing about the past year and thinking about writing some sort of predictions, but the way things are going, I’m not sure that’s either interesting or productive.

After all, last week I was running a 35B mixture-of-experts model [on a 12GB RTX 3060](/space/notes/2026/12/06/1631#a-quick-note-on-qwen4-35b-a3b) at speeds that would have seemed ludicrous a year ago, and that is, more than any benchmark, what I think 2027 will be about: models are getting cheaper, smaller and much easier to swap out (OpenRouter’s [State of AI 2026](/space/links/2026/12/09/1159#state-of-ai-2026) report, which I linked to yesterday, has whole sections on the model race and token pricing), and the value is moving elsewhere–to whatever sits *between* the models and everything else.

That matters a lot for Europe, which has spent the past couple of years trying (and mostly failing) to win a frontier model race. Or, at least, that’s how many people would like to frame it. I’ve been [pretty unimpressed by the sovereignty sermons](/space/blog/2026/07/11/1500#my-ai-model-tier-list-for-mid-2026), but there is a real opportunity here, and I’m starting to think that as models become commodities and even end-user adoption starts crawling upwards, the playing field is going to be a bit wonky.

[

Percolating Upwards
----------

](/space/blog/2026/12/10/0904#percolating-upwards)

Just to get that part out of the way first: yes, [Dots](https://openai.com/index/introducing-dots/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) are a thing and [Muse](https://ai.meta.com/muse/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) is a tad creepy, but consumer-focused AI will be *everywhere*, and every single college student uses AI to a degree–the key thing, I think, is that the younger generation *already knows AI won’t fix things for them*, so they’re using it as a tool (or for fun) and are, at least in my limited sampling, completely aware of the privacy risks and how much big companies want to use it to sell you more stuff.

The interesting part, for me, is *business users*. And, more specifically, what lies beyond the “let’s build enterprise agents” horizon, which is getting far too crowded.

My main tenet here is that *if you are building agentic tools/frameworks/platforms for business, you’re not focusing on the right problem*.

Even if there is a lot of transformative benefit in things like [Copilot](https://www.microsoft.com/en-us/microsoft-365-copilot?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) and [Claude for Work](https://claude.com/solutions/enterprise?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) (and all the newfangled “AI workspaces for enterprise users” stuff, including the gaping void when it comes to a coherent strategy and UX for [Google Workspace](https://workspace.google.com/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com)), big vendors are going to eat your lunch, period. Personal assistants are already well on their way to commoditisation in the enterprise space, and *they may not be the right solution* for many businesses.

>
>
> As an aside, desktop applications for ChatGPT, Claude, etc. are also a security and compliance nightmare, so there’s no way I would consider them as credible business solutions or even part of the rest of the argument. They make for great shadow IT, though, and they are clearly designed as such, much more so than for independent professionals.
>
>

Or, at least, not the *whole* solution. There is a lot more involved in having businesses adopt AI than seeding them with exfiltration apps, helping them do nicer presentations or replacing their workflow engines, and I have [the scars](/space/site/disclaimer) to prove it (or, at least, to have an opinion).

[

The Control Plane
----------

](/space/blog/2026/12/10/0904#the-control-plane)

Let’s look at the provider angle next.

If models become interchangeable, the interesting bit is the layer that decides which one gets called, with what data, under which rules and at what cost. Something like what Kubernetes became for containers, except for AI traffic:

* Model routing, so swapping a provider (or a local model) is a configuration change rather than a rewrite
* Agent-to-agent communication and tool access, with the same discipline we (eventually) applied to microservices
* Observability and cost control, because nobody can currently tell you what their agents cost per task
* Policy enforcement, applied centrally rather than reimplemented in every app

If you’re in the model router space (and I’ve been looking at NVIDIA’s [Switchyard](https://github.com/NVIDIA-NeMo/Switchyard?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), as well as [Pair](https://github.com/NVIDIA/Personal-AI-Router?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), which is a cute, down-sized version of it), I’d say you’re roughly in the right frame of mind, because enterprises shouldn’t be calling models directly. They should be calling a layer they control and that can enforce all the things I outlined above.

And building that layer is a much better fit for European infrastructure companies than another foundation model. So… maybe it’s fine that [Mistral](https://mistral.ai/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) is an outlier and we’re mostly seeing smaller labs?

[

Sovereignty as a Product
----------

](/space/blog/2026/12/10/0904#sovereignty-as-a-product)

Drilling down from that, I’m seeing a fair amount of interest in local AI infrastructure–not piddling stuff running on your Mac or dinky gaming PC, but private neoclouds.

European customers increasingly need to *prove* where AI ran and what data it touched, and right now that is mostly done with spreadsheets and contractual hand-waving. The controls they need are mundane:

* EU-only or country-specific execution
* Data residency rules that are actually enforced
* Approved model lists
* Compliance logging that an auditor can read

Pretty much every single cloud provider (US or otherwise) can either do this *now* or *must* do this next year. Regulation is usually treated as a cost here, but whoever turns these into simple switches gets to be the enforcement layer–and that is a product on its own. Perhaps not a very glamorous product for the Silicon Valley crowd, since it doesn’t change the world or help online retail sell you junk–at least, not directly–but it follows exactly the same principles as when you run a business and outsource work to an external company.

Businesses want these guarantees, and they will pay for them.

[

Agents Need Passports
----------

](/space/blog/2026/12/10/0904#agents-need-passports)

Let’s make a little detour into the identity quagmire, which a lot of overly enthusiastic people confuse with creating “AI coworkers”. I, personally, think the term is stupid, but I can’t get away from the fact that we spent two decades securing users and applications, *mostly* got Zero Trust right, and are now realising that we need to track what AI is doing.

Agents are next, and they are going to be far more numerous and far less supervised. Every autonomous system needs a trusted identity, authentication and authorisation, rate limiting, something resembling an agent firewall and an audit trail of what it did and on whose behalf.

Again, none of this is exciting, and very little of it exists in a form I would trust with a production workload today. I am a bit biased since [I do work at Microsoft](/space/blog/2026/10/15/0000#11-years-at-microsoft) and [Entra ID](https://learn.microsoft.com/en-us/entra/agent-id/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) and [Foundry](https://azure.microsoft.com/en-us/products/ai-foundry?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) solve most of these issues now, but I realise that might not be an option for many on-premises solutions, and, more importantly, it is something that *you need to sort out in a multi-provider* way.

In short, very few companies have anything beyond toy identity and audit frameworks in place, and smaller clouds/neoclouds/providers have effectively zero (or their own, not really battle-tested identity providers). If they think they do, they just haven’t dealt with many enterprise customers yet.

[

Factories, Not Data Centres
----------

](/space/blog/2026/12/10/0904#factories-not-data-centres)

Then there’s the local angle: much of Europe’s industrial base doesn’t live in a hyperscaler region. It lives in factories, hospitals, stores and branch offices, and a lot of enterprise AI is going to end up running there, close to the data and the people using it.

More to the point, in many industries *you cannot even think* about using non-EU services, or (like health, pharma, legal and other regulated industries) you have to have the solution as close to you as possible–which is why in the Nordics (which have always had an independent flair) you have people working very intensely on vertically integrated solutions for these scenarios.

Making edge deployment as simple as deploying a website would be a much bigger deal for a Siemens plant or a regional hospital than yet another chatbot, and yet people keep missing that, and what I see of local solutions isn’t up to snuff yet.

[

The EU Is a Puzzle
----------

](/space/blog/2026/12/10/0904#the-eu-is-a-puzzle)

How do you build out this stuff, then? I don’t have a lot to go on yet other than that Europe already has a few pieces of the “sovereign enterprise” puzzle, albeit a bit scattered: [SAP](https://www.sap.com/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) and [Siemens](https://www.siemens.com/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) have the data and the processes, [Mistral](https://mistral.ai/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) has models, and [OVHcloud](https://www.ovhcloud.com/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), [Scaleway](https://www.scaleway.com/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) and [STACKIT](https://www.stackit.de/en/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) have sovereign compute.

They’re all, however, missing large chunks of what is needed to make this work. Besides a lack of focus, what I see missing is the connective tissue–routing, trust and governance–that lets enterprises use all of them (and anything else) without rebuilding everything every time a better model comes along.

And yes, politics doesn’t help, but if you think this through from a strategy and organisational perspective, the success metric for that kind of business isn’t how many models run on your infrastructure, but how much AI traffic, policy enforcement and agent communication flows through it.

Some US companies have mostly figured this out, but I don’t see a lot of them actually doing something about it in ways that a) make sense or b) have an actual strategy (or even a sustainable product) behind their announcements.

And given the way the tech industry works right now, I think it will take a while for the hype to die down. I had some hope [the recent stock crashes](https://www.theguardian.com/business/2026/nov/20/global-stock-markets-slump-anthropic-ipo-ai-sell-off?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) and general controversy around [NVIDIA](/space/links/2026/11/23/1724#jensen-huang-returns-as-nvidia-ceo) and [Anthropic](/space/links/2026/11/18/1200#anthropic-prices-initial-public-offering) would bring some sense to people, but I doubt it.

Whether anyone in Europe actually spots this gap and goes for it in 2027 in a way that lets us have some sort of tangible end-to-end plumbing is another matter entirely…