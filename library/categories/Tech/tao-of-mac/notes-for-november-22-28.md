+++
title = "Notes for November 22–28"
description = "Well, this was a week I’d rather not have gone through.Work has been grinding me down, my health hasn’t been 100%, my sleep patterns are all over the place, and the universe hasn’t exactly been [on my s"
date = "2026-11-28T23:48:00Z"
url = "https://taoofmac.com/space/notes/2026/11/28/2348?utm_content=atom"
author = "Rui Carmo"
text = ""
lastupdated = "2026-12-01T09:04:13.949457812Z"
seen = false
+++

Well, this was a week [I’d rather not have gone through](/space/site/disclaimer).

Work has been grinding me down, my health hasn’t been 100%, my sleep patterns are all over the place, and [the universe](/space/blog/2026/11/23/1952#the-darkest-timeline) hasn’t exactly been [on my side](/space/blog/2026/11/28/1108#apple-shoots-itself-on-foot-agentic-edition), so I’ve mostly used my spare time to catch up on books, re-prioritise a few of my projects and generally take my mind off things by trying out new stuff.

[

Rough Hacks
----------

](/space/notes/2026/11/28/2348#rough-hacks)

* I stumbled upon the [draft MCP file transfer spec](https://github.com/modelcontextprotocol/experimental-ext-file-uploads/blob/main/specification/draft/file-uploads.md?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) while revamping [MailMCP](https://github.com/rcarmo/swift-mailmcp?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) and added experimental support for it to [`memento`](https://github.com/rcarmo/memento?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com).
* [Rust Anything](https://github.com/erkamyaman/rust-anything?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) did a passable job of [porting `rexweb` to Rust](https://github.com/rcarmo/rexweb/tree/rust?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com)–the [Go](/space/dev/golang#go-lang) codebase was small enough for me to keep track of what the agents were doing.
* [`go-264`](https://github.com/rcarmo/go-264?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) can now decode multichannel AAC-LC in MP4 files and through the audio API, with resampling and passthrough for up to eight channels.
* [Gortex](https://gortex.dev/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) (which is a pretty neat way to give agents a “live” code graph without having to integrate with a zillion LSPs independently) has been quite handy across [`go-ai`](https://github.com/rcarmo/go-ai?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) (which is now much closer to full parity with upstream), [`piclaw`](https://github.com/rcarmo/piclaw?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) and [`kintsugi`](https://github.com/rcarmo/kintsugi?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com). Relatively lightweight models like `MAI Code 2` take to it surprisingly easily.

<img src="/space/notes/2026/11/28/2348/gortex-dashboard.jpg?v=5fcdfdc96e21" alt="Gortex Control Room dashboard showing a single indexed repository with live watching enabled, node and edge counts, and a breakdown of code graph node kinds" width="1280" height="720"> Gortex’s Control Room, with a live code graph for a single repository. [

Homelab Cleanups
----------

](/space/notes/2026/11/28/2348#homelab-cleanups)

What patience I had left went into chasing down a few issues brought on by my [Synology](/space/com/synology)’s chronic lack of CPU (and, apparently, a few bugs in its Docker daemon). [Graphite](https://graphiteapp.org/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) keeps dying on me, and I still haven’t replaced it (something I really need to sort out, just not this week).

Right now I just need a break–preferably with a change of scenery, and somewhere well away from my desk…