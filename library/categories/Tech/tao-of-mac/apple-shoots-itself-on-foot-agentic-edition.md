+++
title = "Apple Shoots Itself on Foot, Agentic Edition"
description = "No, this one is not about Siri. Well, not entirely, but we’ll get there.Late last night, somebody opened an issue on the [Open Minis GitHub repository](h"
date = "2026-11-28T11:08:00Z"
url = "https://taoofmac.com/space/blog/2026/11/28/1108?utm_content=atom"
author = "Rui Carmo"
text = ""
lastupdated = "2026-12-01T09:04:13.954384221Z"
seen = false
+++

No, this one is not about Siri. Well, not *entirely*, but we’ll get there.

Late last night, somebody opened [an issue](https://github.com/OpenMinis/OpenMinis/issues/624?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) on the [Open Minis GitHub repository](https://github.com/OpenMinis/OpenMinis?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) saying they could still see the app in their purchase history, but couldn’t find it in the App Store anymore, and that [TestFlight](https://developer.apple.com/testflight/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) was failing with “The requested app is not available or doesn’t exist.”

A few hours later, [the developer confirmed it](https://github.com/OpenMinis/OpenMinis/issues/624?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com#issuecomment-7234594708): Apple has pulled [Open Minis](https://openminis.app?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) from the App Store, because (in his words, since Apple hasn’t said anything publicly) it contained executable code. [TestFlight](https://developer.apple.com/testflight/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) went with it, so there are no updates either, and he is asking everyone who has it installed to back up their data as soon as possible while he works out whether it can survive as an IPA.

That is a pretty bleak message if you, like me, had started relying on the thing.

>
>
> **Update:** There is a fair bit of speculation that it was pulled because [it enabled on-device self-signing](https://x.com/Leo_zhang2018/status/2126264500856951290?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), which can’t be the whole story–partially because the ARM64-on-ARM64 emulator it provides, like [`ios-linuxkit`](https://github.com/rcarmo/ios-linuxkit?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), is isolated from the OS other than whitelisted APIs (so exploiting it is hard), but also because *the signing tools can theoretically be transpiled to anything*, including all the other WASM-based sandboxes for iOS devices. But if it was only being used to *script* things, well, Apple might as well apply the same rationale to target *all* the apps that currently provide any sort of local shell on the App Store (or even anything that just accesses the filesystem and can launch other apps). The rest of my post is still valid regardless of whether that was really the reason.
>
>

[

What We Just Lost
----------

](/space/blog/2026/11/28/1108#what-we-just-lost)

If you haven’t come across it, [Open Minis](https://openminis.app?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) is an AI agent for iPhone and iPad that drives Reminders, Calendar, Photos, HealthKit and the like through the same public frameworks any other app uses, and that also gets a real Linux shell to work with–an emulated ARM64 Alpine userland that lives entirely inside the app’s sandbox. You pick the model, and the agent gets to use the shell (and whatever CLI tools you install in it) as a sort of workbench, with Apple’s frameworks on the other side.

[Federico Viticci loved it](https://www.macstories.net/reviews/open-minis-is-the-ios-agent-i-wish-siri-ai-could-be/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), and [I linked to it](/space/links/2026/07/20/2213#open-minis-is-the-ios-agent-i-wish-siri-ai-could-be) in July as the iOS agent I wished Siri AI could be, because it was a brilliant inversion of the usual approach: instead of a chatbot with a handful of canned integrations, it was an agent with a computer, which is what every other serious agent harness on the planet has turned out to need.

It was also the nicest, best integrated agent I had found on Apple hardware, and that included the Mac. Since I *really* don’t like running agents locally, [Open Minis](https://openminis.app?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com)’ emulation *and* the additional sandboxing enforced when you run an iOS app on the Mac (which still allowed relevant platform-native features to work) were *perfect* for me.

It was, in short, what Apple should have actually built by now.

I was running the iPad app on my Macs, talking to a private Azure OpenAI endpoint I control and syncing its state across my devices via iCloud, and [a week ago](/space/notes/2026/11/21/1704#sorting-out-mail-app) I wrote about pointing it at [a little MCP server in Swift](https://github.com/rcarmo/swift-mailmcp?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) so it could finally help me file my e-mail–something I had pretty much sorted in 2008 with [Mail Act-On](/space/links/2008/10/21/0714#mailacton-2-0-1) and have been unable to do properly since Apple killed Mail plug-ins.

That local server can search [Mail.app](/space/apps/mail#mail-app) and move messages around, but can’t send or delete anything, nor get at my account credentials. I knew *exactly* what I was giving it access to, because I wrote it. Hold on to that thought.

But a major annoyance for me is that I had it installed and working on both my Macs seamlessly thanks to [Open Minis](https://openminis.app?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com)’ iCloud sync–the agent inside [Open Minis](https://openminis.app?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) was syncing what it had “learned” between both machines, and I was also relying on [Open Minis](https://openminis.app?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) more and more–not only was it plugged into [Memento](https://rcarmo.github.io/projects/memento/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) and had access to my entire personal knowledge base, I was also using it to do web searches and handle GitHub issues for all my projects *seamlessly* from my iPhone, iPad and Macs.

Yes, I have [`piclaw`](https://rcarmo.github.io/projects/piclaw/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) and the mobile web UI I built for it, and [Codex](https://openai.com/codex/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com)’s remote mode, but they are not the same thing.

Apple has just completely fucked up a key portion of managing my personal projects, and I am not happy to say the least.

[

What Happens Now
----------

](/space/blog/2026/11/28/1108#what-happens-now)

The immediate consequences are fairly mundane, but worth spelling out, because this is what “pulled from the App Store” actually means for people who relied on an app:

* Nobody new can find or install it, and nobody who has it gets bug fixes, security fixes or any of the things a fast-moving agent app needs on a weekly basis.
* Anyone who wants to keep using it is being told to back up their data and wait for an IPA, which outside the EU means either paying Apple $99 a year to sign it yourself or [jumping through hoops with AltStore](/space/blog/2026/05/18/1320#virtualisation) and re-signing it every week. I’ve [complained about that toll before](/space/blog/2026/05/16/1130#announcing-ios-linuxkit-linux-on-ipad-the-hard-way), and I am still incredibly frustrated that in 2026 I need to pay to run my own code on my own hardware.
* Inside the EU, the alternative marketplaces are not much of a refuge either, because notarisation is how Apple [kept UTM SE out of them](https://mjtsai.com/blog/2024/06/14/utm-blocked-outside-app-store-via-notarization/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) in 2024–under the same rule 2.5.2 that is presumably behind this.

The longer-term consequences are worse. Every developer thinking about building a local, on-device agent for iPhone or iPad has just been told, by example, that giving the model a sandboxed shell is grounds for removal. And since nobody has said *which* bit was the problem, nobody knows how to make that work without rendering themselves hostage to Apple.

I have a somewhat personal stake in this, since I use pretty much the same approach as [Open Minis](https://openminis.app?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com). Back in May, when I [released `ios-linuxkit`](/space/blog/2026/05/16/1130#announcing-ios-linuxkit-linux-on-ipad-the-hard-way) (which runs ARM64 Linux binaries through an interpreter, without a JIT), I wrote:

>
>
> No runtime code generation means no App Store policy violations, which means it can actually ship.
>
>

I think I’d stop that sentence after “generation” now.

I also wrote that I had *zero* intention of bringing it to the App Store myself, and that I was keeping it open source “so that other people can build better, more polished tools”.

[Open Minis](https://openminis.app?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) didn’t use my code (it was built on the same iSH-derived machinery I had been hacking on), but it was *exactly* the kind of better, more polished tool I had in mind. It made it through App Review, got a glowing MacStories review, built up a user base, and has now been removed anyway.

If that is what happens to the polished version, I don’t really see the point of anyone else trying. I don’t even see the point of *thinking* about developing for Apple platforms at all now (and that is why I hacked together [Mushi](https://rcarmo.github.io/projects/mushi/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), but that’s another story altogether).

[

The Rules, Such As They Are
----------

](/space/blog/2026/11/28/1108#the-rules-such-as-they-are)

The relevant rule is [2.5.2](https://developer.apple.com/app-store/review/guidelines/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com#2.5.2), which says apps may not “download, install, or execute code which introduces or changes features or functionality of the app”. If I had to guess (and I *have* to, since nobody has said otherwise), Apple’s problem is that the shell in [Open Minis](https://openminis.app?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) could install Alpine packages–which is certainly what I do, and even Federico’s review mentions getting `ffmpeg` and `yt-dlp` that way.

If you’ve been keeping track of Apple’s idiocy in this realm, that is precisely what [nearly got iSH kicked out back in 2020](https://ish.app/blog/app-store-removal?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) before it won on appeal.

But [guideline 4.7](https://developer.apple.com/app-store/review/guidelines/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com#4.7) explicitly allows HTML5 and JavaScript mini apps, mini games, game streaming, retro game emulators that download games, and, yes, chatbots.

Before [Open Minis](https://openminis.app?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), I used (and cooperated with) [a-Shell](/space/apps/a-shell), which runs Python, Lua and C compiled to WASM in its sandbox. That got an App Store update *this week*, but I am starting to think that might have its days numbered as well.

And back in 2021, the iDOS developer was making the same argument in a note he attached to [every single submission](https://litchie.com/2021/07/idos2-will-be-gone?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com): “No security risk since the user code is running inside emulator within the app sandbox.” He was right then, and as far as I can tell the same is true of [Open Minis](https://openminis.app?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) now–it never left its sandbox, and didn’t change “features or functionality” in any way a Python REPL doesn’t.

None of this is new, of course, and I’ve been [cataloguing it](/space/blog/2024/07/25/0900#nice-things-that-apple-doesn-t-let-us-have-on-an-ipad) for years:

* The iPad lost its hypervisor in iOS 16.4 and [never got anything back](/space/blog/2026/05/18/1320#virtualisation).
* UTM SE was rejected because a PC is apparently not a console, then approved a month later anyway.
* When the iDOS developer asked why *his* PC emulator was still being rejected after UTM got in, App Review [pointed him to its “Report an app” form](https://litchie.com/2024/04/new-hope?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com).

I absolutely *love* the *schadenfreude* implied in someone at Apple genuinely believing that a developer asking how to comply might be satisfied with instructions for getting somebody *else* kicked out.

Those were emulators and terminals, though, which most people can live without. [Open Minis](https://openminis.app?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) was an agent, and agents are what the whole industry, Apple included, is betting the next few years on.

Or should I rephrase that as “Apple *excluded*” now?

[

Meanwhile, Back in Cupertino
----------

](/space/blog/2026/11/28/1108#meanwhile-back-in-cupertino)

Which brings us, as promised, to Siri.

Earlier this month, the [Siri AI Developer Preview](https://www.macstories.net/stories/siri-ais-evolution-is-both-surprising-and-obvious/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) in the iOS 27.3 betas let any app that exposes App Intents plug into Siri AI, and adopted the same Markdown Agent Skills format everyone else has been using for the past year (including [Open Minis](https://openminis.app?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), which in Federico’s review was happily pulling official skills for the CLI tools it installed).

Federico also noticed that Apple’s own file management skills explain its App Intents tools to the model by comparing them to the equivalent bash commands–so Siri gets to *think* in shell, as long as it never gets an actual shell.

See the trend here?

That same week, John Ternus (who is ultimately accountable for this, regardless of how opaque App Review is and how many levels of middle management Tim Cook put between himself and developers over the years) said this about agents during Apple’s earnings call:

>
>
> As far as agentic capabilities, we think these are promising tools for users. We just want to make sure that users are aware of what they’re giving access to.
>
>

Well, *I was* aware of what I was giving access to. That was rather the point of writing the tools myself, and of choosing to use an app that ran everything inside its own sandbox.

Siri AI may well get good, and I’ll be delighted if it does (and, to be honest, very surprised).

But in Apple’s model somebody else always decides what the agent can do–Apple, via its own App Intents, or a third-party developer, via theirs, or via the [tools an app hands to Apple’s on-device model](https://developer.apple.com/documentation/foundationmodels/expanding-generation-with-tool-calling?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com)–and, as Federico points out, users can’t even save their own Siri skills yet. [Open Minis](https://openminis.app?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) was the only thing on my iPad (and Macs) that let *me* decide, and it was killed a few weeks after Siri started learning the same tricks.

Curious coincidence, although, as the saying goes, I will not ascribe to malice what is clearly a decades-long string of incompetence when dealing with third-party developers.

That is what makes this so frustrating. Apple’s own automation story is in [a sorry state](/space/blog/2026/05/18/1320#automation)–[Shortcuts](/space/apps/shortcuts) actions break between OS versions, [AppleScript](/space/dev/applescript) is presumed dead, and when I [looked at Mail’s Shortcuts actions](/space/blog/2025/03/14/1830#there-is-no-moat-but-apple-has-no-automation-foundation-anymore) last year, neither of them could even find a message. Third-party developers have been filling those gaps for years, and Apple keeps removing the fillings without putting anything back.

[

Somebody Else’s Computer
----------

](/space/blog/2026/11/28/1108#somebody-else-s-computer)

What really grates is the incentive this creates. Or kills.

If I were writing an iPad agent today, the safest thing to do would be to put the shell on a rented Linux box somewhere and send text back to the iPad, because chatbots are [explicitly allowed](https://developer.apple.com/app-store/review/guidelines/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com#4.7). Apparently my choice of where to run `grep` gets a good deal simpler once my files are on somebody else’s computer.

This, from the company that built [Private Cloud Compute](https://security.apple.com/blog/private-cloud-compute/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) so that the AI work that *couldn’t* happen on-device would still be private. Fascinating.

Again, good thing I started out doing [`piclaw`](https://rcarmo.github.io/projects/piclaw/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) as something I could use from my iPhone (I now have [Kintsugi](https://rcarmo.github.io/projects/kintsugi/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) as well, and the very [Obsidian](/space/apps/obsidian) remote web UI that I am typing this in, all based on `pi-durable`).

Federico has been coming at this from the other side. His newly open-sourced [MacRemote](https://www.macstories.net/stories/macremote-connect-any-agent-to-your-macs-tools-now-free-and-open-source/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) is a notarised Mac app (distributed via GitHub, not the Mac App Store) that exposes the tools and MCP servers on your Mac to any agent you like, via a Cloudflare tunnel.

He says he strongly believes “in the idea of owning your compute”, and so do I–but in practice, the way to keep your tools on your own hardware and still use them from an iPad agent is to punch a hole out to the internet and have the agent come back in through it.

This is, in two words, fundamentally stupid–we are only doing it because Apple doesn’t let us do it properly on-device.

Back to the current situation, I don’t know what this does to solutions like the agentic app Federico Viticci has been [building](https://www.macstories.net/club/macstories-weekly-issue-538/my-t3-code-setup-to-build-an-ios-app-with-a-fleet-of-macs-agents-and-different-providers/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) (he has already shown it running long tasks on his Mac via MacRemote), but I’m very curious to find out.

I suspect it depends entirely on where the shell lives, which is a ridiculous thing for app review to hinge on–although, after UTM and iDOS, I wouldn’t bet on App Review knowing either, and I honestly wish Federico luck, since, cynically, there are two extremes in the spectrum of possibilities:

* App Review nukes his app on a technicality.
* He gets it published because he is an *extremely visible* developer.

And yes, there are plenty of precedents for either.

[

Fire Them
----------

](/space/blog/2026/11/28/1108#fire-them)

I’ve written before that Apple has the engineers, the money and total control of the platform, and that most of what I complain about here is [chosen neglect](/space/blog/2026/06/05/1113#my-wwdc-26-wish-list) rather than technical inability.

What happened to [Open Minis](https://openminis.app?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) isn’t neglect, though. Somebody looked at an app that ran inside its sandbox, used public frameworks, anyone’s choice of AI models and providers and tools they can add to it to accomplish something useful that Apple’s own software still can’t do, and that person decided *it had to go*.

I’d quite like to be Sherlocked for once, but this isn’t that. *It’s completely arbitrary removal of things that Apple itself should have already done, due to completely stupid rules.* Either Apple understands what system emulation is and educates its App Review teams, or it just borders on evil at this point.

I have had something very much like [Open Minis](https://openminis.app?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) on the back burner myself (running inside [`ios-linuxkit`](https://github.com/rcarmo/ios-linuxkit?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), of course), which I put aside when I started using it. And now I have no incentive to work on it, nor to do anything else related to agents for Apple platforms.

If Apple shipped an agent that let me bring my own tools, I’d happily retire the Swift code and the iPad app with it. Instead, [Open Minis](https://openminis.app?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) users are now backing up their data and waiting for an IPA, the developer is apologising to his users for something he didn’t do, and the iPad is once again a very expensive device for reading about what other platforms can do.

At this point I think whoever writes the App Store rules should just be fired.

Thank you, Apple. [Again](/space/blog/2024/07/25/0900#nice-things-that-apple-doesn-t-let-us-have-on-an-ipad).