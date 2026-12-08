+++
title = "Notes for November 29–December 5"
description = "Tuesday’s bank holiday was pretty great, in the sense that it let me both relax and take my mind off things by doing useful personal stuff (some of it shipping things), as well as fiddling with a new e-ink tablet (more on that soon"
date = "2026-12-06T17:19:00Z"
url = "https://taoofmac.com/space/notes/2026/12/06/1719?utm_content=atom"
author = "Rui Carmo"
text = ""
lastupdated = "2026-12-06T21:58:24.088982838Z"
seen = false
+++

Tuesday’s bank holiday was pretty great, in the sense that it let me both relax and take my mind off things by doing useful personal stuff (some of it [shipping things](/space/notes/2026/12/01/2123#a-day-of-freedom)), as well as fiddling with a new e-ink tablet (more on that soon) that has been a great help in winding down and reading–although I’ve also been using it to mess with [`mushi`](https://github.com/rcarmo/mushi?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com).

On the work front, there have been a few conversations about what comes next, but nothing I can talk about yet.

The rest of the week was, well, rather more of the usual.

[

Post-Release Cleanup
----------

](/space/notes/2026/12/06/1719#post-release-cleanup)

As promised, [`piclaw`](https://github.com/rcarmo/piclaw?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) had a couple of patch releases to sort out regressions as I started moving my own instances across–it’s now faster and leaner, and I’ve decided to improve the way it renders structured information inside the timeline using [A2UI](https://a2ui.org/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) (originally a Google project), which seems decent and effective at the stuff I need (quick dashboards, interactive charts, etc.).

In parallel, but much in the same vein, I decided to fix similar regressions in [`kintsugi`](https://github.com/rcarmo/kintsugi?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) (this time around resource limits) and burn some tokens on [`go-ai`](https://github.com/rcarmo/go-ai?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) again, since it was getting long in the tooth. I’ve mostly settled on [`kintsugi`](https://github.com/rcarmo/kintsugi?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) (which is now running on the [Sigma](/space/reviews/2026/09/13/1700#the-lattepanda-sigma) as well) for stuff that is less exploratory and requires more sandboxing, but still haven’t quite figured out how to give it [`pve-microvm`](https://github.com/rcarmo/pve-microvm?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com)-grade isolation.

[

Wiki Gardening
----------

](/space/notes/2026/12/06/1719#wiki-gardening)

A lot of my evenings went into the site, though. I’ve been converting the remaining legacy wiki pages to Markdown in batches of fifty (with agents doing the conversion and me triaging the outliers), and around 670 pages went across this week–which still leaves about 1,100 to go.

Besides the conversions, I’ve been moving resource links out of page bodies and into proper tables (with dates taken from the `git` history where possible). A lot of it can be automated, but there are really old pages like [Linux](/space/os/linux), [Video](/space/video), and [EXIF](/space/photography/exif) that were a bit of an annoyance.

And since every wiki has a bunch of links going nowhere, I’ve also started filling in some of those gaps: things like [Oberon](/space/dev/oberon) and [Smalltalk](/space/dev/smalltalk) (that get referred to every few years and are still of tangential interest to me) finally got pages of their own…

[

Homelab Whack-a-Mole
----------

](/space/notes/2026/12/06/1719#homelab-whack-a-mole)

I’ve also taken a couple of hours since the bank holiday to fix a few things:

* [`memento`](https://github.com/rcarmo/memento?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) went down when Docker mysteriously restarted on my [Synology](/space/com/synology) (again), so I’m [looking](https://github.com/rcarmo/guerite/issues/9?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) to have [`guerite`](https://github.com/rcarmo/guerite?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) alert on missing containers and, optionally, recover them.
* [Calibre](/space/apps/calibre) fell over twice while my agents were moving books between libraries, so the [MCP plugin](https://github.com/rcarmo/python-umcp-calibre?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) now routes copies through Calibre’s native library broker and avoids repeating writes when retried.
* [`pve-microvm`](https://github.com/rcarmo/pve-microvm?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) got a round of security hardening after an audit, and now refuses to clobber existing VM IDs.

All of these could probably be solved with both better hardware and better telemetry, which is something I’m queueing up for the holidays.

[

Rough Hacks
----------

](/space/notes/2026/12/06/1719#rough-hacks)

I may have needed to vent a little this week, so… I did stuff:

* My [Touch Bar MacBook](/space/blog/2026/11/03/2037#reviving-a-touch-bar-macbook-with-fedora-silverblue) is now on [Fedora](/space/os/linux/distributions/fedora) 45, with the [Touch Bar, fan and audio fixes](https://github.com/rcarmo/fedora-silverblue-macbook?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) ported to the newer kernel and a Power Saver profile that works properly (including Thunderbolt link power management).
* [`rexweb`](https://github.com/rcarmo/rexweb?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) got snappier workspaces, restorable panes and tab renaming, plus a Firefox link fix that also went into my [`ghostty-web`](https://github.com/rcarmo/ghostty-web?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) fork.
* [`mushi`](https://github.com/rcarmo/mushi?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), my buggy Android agent, got a nicer composer and signed builds.
* I ported [`soup-strainer`](https://github.com/rcarmo/soup-strainer?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), a Readability-style content extractor I wrote back in 2013, to Python 3.
* [`go-joker`](https://github.com/rcarmo/go-joker?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) got another performance pass on function calls and range reductions.

Quite a few of these are now managed using [`gortex`](https://gortex.dev/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), of which I have a [fork](https://github.com/rcarmo/gortex?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) I’ve been tweaking to improve, of all things, [Rust](/space/dev/rust) support–in a bit of anger to begin with. I do recommend you look at it if you’re doing ports or need to navigate large unknown codebases.

I also wrote up [some quick notes on running Qwen4-35B-A3B](/space/notes/2026/12/06/1631#a-quick-note-on-qwen4-35b-a3b) on my RTX 3060 and the MS-R1.

Finally, I am planning to carve out more time to write next week, so next week, with any luck, I’ll have a few more posts up, including some pending hardware reviews…