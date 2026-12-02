+++
title = "GPT Sol 6.2 feels Nerfed"
description = "As a kind of follow-up to my model tier list and my recent pricing notes, I have some recent anecdotal experience that’s worth noting down.Somehow, and despite sl"
date = "2026-11-29T11:33:00Z"
url = "https://taoofmac.com/space/notes/2026/11/29/1133?utm_content=atom"
author = "Rui Carmo"
text = ""
lastupdated = "2026-12-01T09:04:13.945147260Z"
seen = false
+++

As a kind of follow-up to my [model tier list](/space/blog/2026/07/11/1500#my-ai-model-tier-list-for-mid-2026) and my [recent pricing notes](/space/blog/2026/10/26/2150#the-price-of-a-token), I have some recent anecdotal experience that’s worth noting down.

Somehow, and despite slight improvements in tool use and speed, `gpt-6.2-sol` is *much worse* at goal seeking and instruction following, and most of my current interactions with it go roughly like this:

* Me: Do A, then B
* Sol: `Here’s part of A`
* Me: Finish A
* Sol: `Here’s another frustratingly unfinished increment of A`
* Me: WTF?
* Sol: `I misinterpreted the goal, here’s part of A and a sliver of B`

…and so on. It has been extremely frustrating, to the point where I’ve already reverted to 6.1 on two projects.

In contrast, [`mai-code-2`](https://microsoft.ai/models/mai-code-2/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) (which has serendipitously been [released over Ignite](https://microsoft.ai/news/introducing-mai-code-2-and-mai-code-2-flash/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com)) has been terrific, and I happened to have [early access to it](/space/site/disclaimer), so this is not just a quick impression.

It’s not as sharp as 6.1 or 6.2 at auditing or troubleshooting, but it is very thorough at testing and general implementation, and I’ve shifted most of the actual (post-spec) code writing to MAI whenever I can use Copilot (with Codex and my personal projects, I have to fall back to other models).

I still don’t fully trust any of these without all the checks and balances I typically add to my projects, but I can certainly pin down when I got frustrated with 6.2 (only a week after it was released, really), and how well the MAI reviews and makeovers have been going so far–even in my relatively small sample.