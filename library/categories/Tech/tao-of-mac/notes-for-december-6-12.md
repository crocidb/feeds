+++
title = "Notes for December 6–12"
description = "Tuesday was the second bank holiday in a row, and unlike the first one, I managed to waste it almost entirely on stuff that does not bring me joy–the kind of fiddly, necessary-ish work that eats a perfectly good day off.The upside "
date = "2026-12-12T11:41:00Z"
url = "https://taoofmac.com/space/notes/2026/12/12/1141?utm_content=atom"
author = "Rui Carmo"
text = ""
lastupdated = "2026-12-13T17:22:39.875703421Z"
seen = false
+++

Tuesday was the second bank holiday in a row, and unlike [the first one](/space/notes/2026/12/01/2123#a-day-of-freedom), I managed to waste it almost entirely on stuff that does not bring me joy–the kind of fiddly, necessary-ish work that eats a perfectly good day off.

The upside was that I ended up fixing Linux power management on the [Touch Bar MacBook](/space/blog/2026/11/03/2037#reviving-a-touch-bar-macbook-with-fedora-silverblue). Bluetooth mice refused to work under [Fedora](/space/os/linux/distributions/fedora), and it took me a few hours of annoyance to figure out that Wi-Fi/Bluetooth coexistence was getting in the way.

I also spent more time than I’d like tuning its power profiles to make it a little cooler to the touch and more comfortable for couch surfing and long writing sessions. All of it is in [the repo](https://github.com/rcarmo/fedora-silverblue-macbook?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), for whoever else is trying this.

[

Sane Linux CAD
----------

](/space/notes/2026/12/12/1141#sane-linux-cad)

The reason I actually spent so much time fiddling with Bluetooth was that I decided to give [SolidCraft](https://solidcraft.io?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) a spin on that particular laptop, and for some things a mouse is just much handier than a touchpad.

And I have to say that I am very much impressed–I’ve ranted for years about how much of a UX garbage fire [FreeCAD](/space/apps/freecad) still is (and yes, I try it every year to check how it’s “improved”), and after three or so years of [Shapr3D](/space/apps/shapr3d) on my Mac and iPad, I’ve just become used to polished UX and sane sketching, dimensioning, and constraint handling.

[SolidCraft](https://solidcraft.io?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) isn’t perfect, but it has absolutely nailed those three things to a point where I can just go and *get stuff done* without fighting the interface:

<img src="/space/notes/2026/12/12/1141/solidcraft.jpg?v=ffd006baa404" alt="Screenshot of the SolidCraft parametric CAD application" width="2048" height="1238"> SolidCraft’s sketching, dimensioning and constraints, in action.

Very much recommended, even if I’m not really sold on having yet another file format and STEP import seems buggy.

[

The Qwen Rabbit Hole
----------

](/space/notes/2026/12/12/1141#the-qwen-rabbit-hole)

Speaking of spending my time better, I spent far too much time tinkering with Qwen4 after writing up [my quick notes on it](/space/notes/2026/12/06/1631#a-quick-note-on-qwen4-35b-a3b). On the 3060, moving to a Dflash2 drafter (and lifting the clock and power limits I had set for stability, just for testing) pushed decode to around 130 tok/s on average and past 150 on good runs, with prefill hitting 1,860.

This is *amazingly good* for low-stakes code and straight ports, and were it not for the card’s stability issues (it’s dropped out a couple of times since) and the fact that I have been increasingly annoyed with fan noise (with the closet fully shut, things overheat, so there’s no good solution here), I would be very happy.

As it is, I am still somewhat frustrated I can’t spend a non-scandalous amount of money on an upgrade.

On the MS-R1 side, proper ARMv9 instructions and a little more tweaking got the live service up to 43 tok/s prefill and 13 tok/s decode. This is too slow for interactive use (at least as far as I’m concerned), but for routine maintenance and home automation stuff it’s pretty usable.

[

The Maintenance Grind
----------

](/space/notes/2026/12/12/1141#the-maintenance-grind)

In between, with [Astra 6.3 coming out yesterday](https://openai.com/index/introducing-gpt-6-3-astra/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), the resulting [`pi`](https://pi.dev?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) bumps and a bit more use, I ended up doing a round of fixes: [`piclaw`](https://github.com/rcarmo/piclaw?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) got a couple of patch releases to sort out regressions (especially rate-limit retries and Azure Foundry fixes), [`rexweb`](https://github.com/rcarmo/rexweb?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) blows up slightly less, and [`kintsugi`](https://github.com/rcarmo/kintsugi?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) can now drive Google Antigravity agents. If you’re brave enough.

[

Writing and Well-Being
----------

](/space/notes/2026/12/12/1141#writing-and-well-being)

I also got some writing done. Or, at least, *finished* some writing. Actual quality time for reading, writing, exercising and generally feeling *better* about things has been sparse and taken up by various family stuff, and the usual idiocy of last-minute work stuff hasn’t helped.

At least I got out of the house a couple of times this week, although not always for the best reasons…