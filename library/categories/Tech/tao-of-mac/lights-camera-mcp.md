+++
title = "Lights, Camera, MCP"
description = "Somewhat prompted by Simon Willison’s post on vector graphics and [this jewel about painting anime scenes](https://fofr.ai/painting-1990s"
date = "2026-12-06T20:48:00Z"
url = "https://taoofmac.com/space/blog/2026/12/06/2048?utm_content=atom"
author = "Rui Carmo"
text = ""
lastupdated = "2026-12-06T21:58:24.084095367Z"
seen = false
+++

Somewhat prompted by [Simon Willison’s post on vector graphics](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) and [this jewel about painting anime scenes](https://fofr.ai/painting-1990s-anime-in-python?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), I had [`piclaw`](https://github.com/rcarmo/piclaw?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) make short videos for six of my projects ([`kintsugi`](https://github.com/rcarmo/kintsugi?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), [`pve-microvm`](https://github.com/rcarmo/pve-microvm?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), [`rexweb`](https://github.com/rcarmo/rexweb?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), [`go-joker`](https://github.com/rcarmo/go-joker?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), [`memento`](https://github.com/rcarmo/memento?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) and [`ms-durable`](https://github.com/rcarmo/ms-durable?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com)) using a headless video editor and a lot of [Python](https://www.python.org/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com).

Oh, and [AI](/space/ai#artificial-intelligence). Sorry about that, but this started, quite innocently, with a quick test of [Drift](https://github.com/CutWire-Studios/Drift?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), a new open source video editor that ships with an [MCP server](https://github.com/CutWire-Studios/Drift/blob/main/docs/MCP.md?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), and quickly escalated into disco, emulating the [M-VAVE FM-1](/space/reviews/2026/10/11/2100#the-m-vave-fm-1), and a bit of soul searching.

But there’s no question that the results are reasonably effective for demoing some of the stuff I’ve been creating.

[

Drifting Into Chaos
----------

](/space/blog/2026/12/06/2048#drifting-into-chaos)

The reason I found [Drift](https://github.com/CutWire-Studios/Drift?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) interesting is that it exposes pretty much its entire timeline over [MCP](/space/ai/mcp#model-context-protocol), which is exactly what you want if the editor is going to be driven by an agent.

I had been poking at [Blender](/space/apps/blender)’s [Video Sequence Editor](https://docs.blender.org/manual/en/latest/video_editing/index.html?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), and [Blender](/space/apps/blender) certainly has more than enough [MCP](/space/ai/mcp#model-context-protocol) servers to be the final solution (as in, *for everything*), but [Drift](https://github.com/CutWire-Studios/Drift?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) ran surprisingly well on my ancient [Fedora MacBook Pro](/space/blog/2026/11/03/2037#reviving-a-touch-bar-macbook-with-fedora-silverblue), so I decided to give it a go:

<img src="/space/blog/2026/12/06/2048/drift-go-joker-timeline.jpg?v=c8ed51c3e612" width="2048" height="1353"> Drift’s timeline for the `go-joker` video, with the title card’s keyframes expanded.

Also, the features available via [MCP](/space/ai/mcp#model-context-protocol) were… pretty amazing. Tweening, fades and transitions, procedural 3D clips, live masks, vectors… For a 200 MB footprint (or so, discounting the KDE libraries), that’s pretty impressive, and *way* less involved than, say, [DaVinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com).

The catch was running it on a headless server–the first release I tried had no way to render without a display and the nightly AppImage turned out to be days behind, but the Arch package built by the same CI run was fine, so after some NVENC hackery and a GPU-enabled Docker setup to wrap it, the result is a single image that renders and encodes on the GPU with no X server anywhere.

[

Real Footage, Fake Data
----------

](/space/blog/2026/12/06/2048#real-footage-fake-data)

Then came picking how to do the project demos. The one rule I set early on was that nothing from my actual work or personal data could end up on camera, and that the footage had to be the real software doing real things–i.e., pre-scripted screen recordings.

So it was a good thing I’d been doing browser and desktop automation with [`piclaw`](https://github.com/rcarmo/piclaw?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) for months, since I already had plenty of testing scripts and skills. Actual recordings were driven with `xdotool` ([Playwright](https://playwright.dev/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) was used only to read element positions), because synthetic clicks look wrong in a way you notice immediately, and even if the mouse movements are a little stilted, well… Things will get better.

After yelling at the cloud for a while, I got the agent to build [Docker](https://www.docker.com/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) containers for a few of the projects, with built-in examples or generated demo data for each – a fictional lunar research station with 133 concepts for [`memento`](https://github.com/rcarmo/memento?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), an equally fictional lighthouse logbook for [`ms-durable`](https://github.com/rcarmo/ms-durable?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), etc. – and then recorded fresh local instances “live”. This was… interesting, and somewhat scary, to see:

<img src="/space/blog/2026/12/06/2048/memento-presentation-poster.jpg?v=2d63ec0f08aa" style="width: 100%" alt="Memento title card over a star field" width="1280" height="720"> The `memento` demo, recorded live against the data for a fictional lunar research station.

I think this is a pretty good example of how search, backlinks and its built-in CLI and [MCP](/space/ai/mcp#model-context-protocol) proposal review work, and I’m not sure if I could have done much better by hand–and certainly not in the same amount of time.

For the [`ms-durable`](https://github.com/rcarmo/ms-durable?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) video (which was one of the last) the turns are real model calls: the agent rehearsed the flow through the API first, then scripted the take to react to whatever showed up (approval cards, delegated answers) instead of sleeping for fixed intervals.

Amazingly, unprompted, the thing also decided to restart the real app server mid-take to show a turn being marked as interrupted and another one resuming from the queue by doing `docker restart`, and the outcome on screen is real:

<img src="/space/blog/2026/12/06/2048/ms-durable-presentation-poster.jpg?v=7c21d6487adc" style="width: 100%" alt="MS Durable title card on a rainy neon-noir street at night" width="1280" height="720"> The second, neon-noir cut of the `ms-durable` video. [

Things That Looked Fine In The Script
----------

](/space/blog/2026/12/06/2048#things-that-looked-fine-in-the-script)

Since I’m paranoid about review steps, every build got reviewed from stills of the exported file, which catches a lot – but not everything, and I still had to sweat the details, including edits to the scripts or skill files:

* Zooming into a recording by scaling the whole clip meant the rounded frame around it no longer matched the picture, and generating new masks was a bit much. The lazy fix was to never zoom at all, and instead instruct the agent to show details as separately cropped inserts with their own frame.
* [Drift](https://github.com/CutWire-Studios/Drift?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) silently ignores `rotation` when you pass it as a text style rather than a transform, so the “sticker” strips we landed on for text hints were tilted and their text wasn’t. I spotted that one – the review stills the model did hadn’t.
* In one terminal capture for [`rexweb`](https://github.com/rcarmo/rexweb?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), `btop` only drew its top border inside the [`rexweb`](https://github.com/rcarmo/rexweb?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) pane, because Chromium’s window size is in CSS pixels while the capture was in device pixels (half the UI was simply off-screen). That one took a while to figure out.
* [Drift](https://github.com/CutWire-Studios/Drift?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com)’s procedural shaders have their Y axis pointing down for some misbegotten reason, which I found out when the first noir street came back upside down.

None of these were hard to fix, but each one was a useful guardrail to add into `SKILL.md`.

[

Music, And A Small Disagreement
----------

](/space/blog/2026/12/06/2048#music-and-a-small-disagreement)

Much to my bewilderment, the first soundtracks were synthesised from scratch with `numpy` and `scipy` – drums, pads, basses and leads – with every scene cut sitting on a bar line. This is apparently a thing frontier models just know how to do now.

For the [`rexweb`](https://github.com/rcarmo/rexweb?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) cold open I wanted a fanfare that sounded unmistakably like a certain dinosaur film, and the agent declined to quote or parody the actual melody, held its ground and wrote an original one in the same style, which was a tad annoying. I suspect I will check if [Qwen](/space/notes/2026/12/06/1631#a-quick-note-on-qwen4-35b-a3b) can do it without quibbling now I have it mostly working.

I didn’t want to go to the trouble of tweaking tunes myself, but the bigger limitation was that hand-rolled synth voices only go so far.

Which is how I ended up asking it to use an [FM-1](/space/reviews/2026/10/11/2100#the-m-vave-fm-1). As it happens, [`fm1-emu`](https://github.com/joakimeriksson/fm1-emu?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) runs [FM-1](/space/reviews/2026/10/11/2100#the-m-vave-fm-1) images unchanged, headless, on Linux. That includes [SHRUB](https://shrub.audio/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), Steve Duda’s cut-down Serum for the [FM-1](/space/reviews/2026/10/11/2100#the-m-vave-fm-1), which also happens to handle [MIDI](/space/music/midi) program changes.

And yes, frontier models know how to generate [MIDI](/space/music/midi) with program changes, render each track per instrument (bass, drone, pad, choir, brass, bells and its own drum kit), and then line them up and mix them in Python, with the right [LUFS](https://en.wikipedia.org/wiki/LUFS?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com).

I know I’ve overused this sentence, but being able to do this by chatting with a machine was not on my bingo card for 2026.

[

The Trenchcoat
----------

](/space/blog/2026/12/06/2048#the-trenchcoat)

And yet, I had to do remarkably little prompting after the first video was done. The `ms-durable` video went through the most revisions, mostly because I had a very specific idea for it – it is, after all, the [Microsoft Copilot SDK](https://github.com/microsoft/copilot-sdk?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) in a durable trenchcoat, which is not an easy metaphor for anyone to grasp.

The first cut was surreal–it had a noir street, a figure in a hat and a coat that opened to reveal the SDK, scored with synthesised noir jazz. It was technically fine, but:

```
This is good, but can we skip the hat and give it a Blade Runner-esque spin? sequence is fine, lamppost and rain are fine, but I don't like the hat or the opening of the trenchcoat. Needs to be noir, yes, but a better soundtrack

```

That is probably the longest manual prompt I wrote, and it feels like a slippery slope to spending hard cash on video generation services and having [Claudia](/space/links/2026/10/26/0934#claudia) host the demos…

[

Writing It All Down
----------

](/space/blog/2026/12/06/2048#writing-it-all-down)

Regardless, after the first cut and a few videos I grouped everything into a `drift-video` skill – a `SKILL.md`, Python helpers for [Drift](https://github.com/CutWire-Studios/Drift?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) and the synthesiser, recording scripts, cribsheets, a project template and the build scripts for every video as references – which got filed in my local [`memento`](https://github.com/rcarmo/memento?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) as a versioned asset pack.

But of course these things aren’t human in the way they structure the projects, so after moving some of the [Drift](https://github.com/CutWire-Studios/Drift?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) projects onto my laptop for review and tweaking them, I’ve been adding a few fixes to the process. Things like:

* Avoid inserting assets with absolute pathnames (as is usual in video editors, it uses absolute path references for assets, which is a pain)
* Re-use tracks (some projects have 40 or so clips, each on its track, even when they’re composited in the same way).

A human would have set things up in “lanes” to minimise vertical scrolling in the timeline, and I’ve always been careful to use relative paths in all the video editors I’ve used… So yeah, experience matters.

[

Where Do We Go From Here?
----------

](/space/blog/2026/12/06/2048#where-do-we-go-from-here)

I have been dabbling on and off with the [Blender Video Sequence Editor](https://docs.blender.org/manual/en/latest/video_editing/index.html?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) for a while with an eye to automating it, so that is a likely *technical* next step, since I’m curious to see what [Blender](/space/apps/blender) actually exposes (my guess is that it will be much harder to do decent videos than with [Drift](https://github.com/CutWire-Studios/Drift?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) solely due to focus).

Creatively, well, that’s another matter. I know that some people are put off by the cutesy project icons in [my portfolio](https://rcarmo.github.io?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), even though many of them predate my use of [AI](/space/ai#artificial-intelligence) (remember, I paid my way through college partly doing print design work) and the vast majority of the new ones are created based on a series of relatively strict guidelines and the occasional touch-up.

In the end, I mess about with this kind of thing because, being a visual person, I *have fun doing it*, and these days a short video for demoing/explaining *anything* feels both like *more fun* and an essential thing to do in this age of near-nil attention spans.

So I am quite likely to spend a bit more time on video “generation”. And I put generation in quotes here because in the end all I want is to automate away the boring parts of the editing–not dream up content out of thin air.

Is it slop? Well, maybe. It is not, at least, meant to be [money-making social media ragebait](https://www.youtube.com/watch?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com&v=zCvPPaIN5Ew), so I believe I have at least a sliver of moral ground to stand on.