+++
title = "Say No To Infinite Software"
description = "Back in August I wrote about the Cambrian explosion of software you can now make for, well, “an audience of one”. I abhor the term, but infinitely personalised software seems to be a siren call for anyone with half a brain and the ability to steer ["
date = "2026-11-26T20:56:00Z"
url = "https://taoofmac.com/space/blog/2026/11/26/2056?utm_content=atom"
author = "Rui Carmo"
text = ""
lastupdated = "2026-12-01T09:04:13.957272260Z"
seen = false
+++

[Back in August](/space/blog/2026/08/20/1456) I wrote about the Cambrian explosion of software you can now make for, well, “an audience of one”. I abhor the term, but infinitely personalised software seems to be a siren call for anyone with half a brain and the ability to steer [AI](/space/ai) effectively, and I guess it’s here to stay.

Thing is, I’ve since added more than my fair share to the pile (I’ve always had more ideas than time), and the awkward bit is that some of it turned out to be useful enough that I now have to maintain it.

[Armin Ronacher’s talk](https://www.youtube.com/watch?t=287s&utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com&v=JNexz3Tbiu8), which I’ve finally watched, is a good complement to that piece (go watch it now). Even if, like me, you find the term “software factory” particularly stupid, his emphasis on *building a workshop* struck a chord.

The bit about how many projects he started versus how many he kept alive gets at something the flood of one-shot demos tends to skip: an agent can take a lot of the typing off my hands, but it doesn’t give me more evenings to spend on the results. And these days my evenings are by far my most precious time…

Which sent me back to a few rules I’ve been using for years:

* [Use boring technology](https://boringtechnology.club/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com). I want to know what a failure looks like before I have to debug it, and I like to have linters, compilers and static analysis catch what they can. [Go](/space/dev/golang) is probably the most boring non-C language I use, and I can get halfway decent code out of most models in it. [Rust](/space/dev/rust) makes it easier to rule out some classes of errors, but builds take longer and have a habit of filling up my sandboxes.
* Build things I can take apart. I never liked the ceremony around [hexagonal architecture](https://alistair.cockburn.us/hexagonal-architecture?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), but I do like being able to replace a component without rewriting the rest of the thing. It can all ship in one binary, but clean contracts mean I can transplant the battle-hardened bits to new projects and (largely) trust they will work. Most of my small libraries and toolkits are meant to be recombined, and Docker and WASM have been useful ways to run some of the same pieces in different places.
* Be careful how much design I hand over to somebody else’s stack. I’ll happily pay a PaaS provider to take something off my hands if it makes the thing more reliable or easier to maintain. But if changing one job means chasing state through a knot of AWS Lambda functions, a queue and an event rule, that’s *architecture debt* (and I still get to work out why the bloody thing isn’t idempotent–ask me how I know).
* Know what it does and *measure* it. I don’t read every line in some of my newer projects, but I do review the design and the test specs, and put in enough instrumentation (usually starting with counters) to see what the thing is doing once it’s running. When something goes wrong, a green test run is no substitute for knowing where to look and being able to pinpoint hotspots without retrofitting half the code.

And there’s always the option of reusing something that already does most of the job. Shocker, I know, especially in this day and age of vibecoding the fundamentals because they dared to look funny at you.

A small extension to a tool I already use is often more satisfying than an all-singing, all-dancing replacement, and (this is the key bit) I only have to look after the bit I added.

>
>
> Which is, incidentally, why I’m writing this in my custom [Obsidian](/space/apps/obsidian) web server. I have zero interest in maintaining a Markdown editor, but I do want to have my vault available from anywhere with just a browser.
>
>

[

AI Won’t Fix The Overhead
----------

](/space/blog/2026/11/26/2056#ai-won-t-fix-the-overhead)

[`piclaw`](https://github.com/rcarmo/piclaw?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) was a good reminder that anything I build can still be affected by everything underneath it. I got a lot out of building on `pi`’s extension model, but I also got to [spend evenings on compatibility work when upstream changed](/space/blog/2026/08/21/2218#earendil-s-moving-castle). I wanted to *use* the thing, and there I was writing more regression tests for it.

That’s made me *much* pickier about what I keep:

* Don’t build on sand. If something would be a good fit for a project but is still changing under my feet, I’d rather *wait until it settles*. It is far too easy for people to refactor their code these days with nary a thought for what it’ll break downstream, and I’d rather not spend my tokens (and, more importantly, my time) filling in the gap.
* Build things I can forget about. There are things in my homelab that have been running for around five years without me changing them. I love that. I also like the things I can improve a little at a time without spending half the evening getting the development environment to work again. Both have a better chance of sticking around than something I have to keep upgrading just to leave it where it was.
* Stop feature creep early. The easiest way I’ve found to make a project bigger (and more of a hassle) than it needs to be is to let it solve the next problem before I’ve used it enough to know what that problem is. [YAGNI](https://martinfowler.com/bliki/Yagni.html?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) is an old rule, but it’s very tempting to ignore when [AI](/space/ai) makes the extra feature look like another prompt.

Your stuff still has to work after the next change. I look at most new features much as I look at new dependencies–what else will I have to maintain, and how will I know it’s still working? Being able to ask [AI](/space/ai) to “fix” it later doesn’t make that work go away.

And yeah, it’s great to experiment. But there’s nothing wrong with a one-off script staying a one-off script and not being released into the wild.

[

Only Release What You Love
----------

](/space/blog/2026/11/26/2056#only-release-what-you-love)

I’ve started taking a step back as soon as an experiment does something I rely on. Besides my wanting to know how to get my data out and what I’ll have to touch if the service it talks to changes its API, *I want to know if I like it enough to maintain it*.

And I’ve started killing them, mercifully, before they become technical debt for me, or for someone else. And every time someone shows me a freshly minted project, I now have a tidy mental checklist to guard me against shiny thing syndrome.

It may seem cynical, but I would rather have my evenings back.