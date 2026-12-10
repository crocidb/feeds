+++
title = "Tao State of The Union"
description = "It’s been a while since I last wrote about this site’s engine, so I think a small update is in order.I’m still quite happy with the site as-is, even if the design (such as it is) may look a bit dated:* Other than mi"
date = "2026-12-08T18:20:00Z"
url = "https://taoofmac.com/space/blog/2026/12/08/1820?utm_content=atom"
author = "Rui Carmo"
text = ""
lastupdated = "2026-12-09T14:47:34.540104921Z"
seen = false
+++

It’s been a while since [I last wrote about this site’s engine](/space/blog/2026/08/02/1130#twenty-four-years-of-wiki-engines), so I think a small update is in order.

I’m still quite happy with the site as-is, even if the design (such as it is) may look a bit dated:

* Other than minor CSS tweaks, the current design and layout get out of the way and ensure it’s readable (that includes sticking to Georgia as the main font, although, as usual, font availability in Linux is a complete toss-up).
* Navigation works (at least for me), thanks to both backlinks and the [Archives](/space/meta/archive#archives).
* It has relatively few flights of fancy (other than the [3D sitemap](https://taoofmac.com/static/graph?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com)).
* Even though it is still fundamentally a wiki, blogging, notes and photos work seamlessly enough.

There is *one* thing that I am not happy with at all–public search–but I am working on it.

[

The Old Build Box
----------

](/space/blog/2026/12/08/1820#the-old-build-box)

As to my publishing workflow, it remains pretty straightforward. It’s not as seamless as when I used [Dropbox](/space/apps/dropbox) to edit files directly, but it’s perfectly usable, and [the move to static files](/space/blog/2021/06/19/2036#site-engine-update) some five years ago forced me to evolve the stack:

* Any changes got pushed to a `git` repository.
* The repository was automatically checked out on a build VM, where updated pages were parsed and rendered into plain HTML inside an `sqlite` database (this also updated all the internal links between pages).
* A second pass scanned an Azure storage account, compared existing files against the database and uploaded any new content wrapped in the appropriate template, with images appropriately resized.
* A finishing pass dealt with the RSS/Atom feed, sitemap and any relevant archive pages.
* A final pass called the Cloudflare API to purge any updated URLs from its cache.

Since I like having a belt-and-suspenders approach, the static pipeline was actually designed as an add-on to my wiki engine that I could disable if I ever wanted to go back to serving content directly.

But I learned a lot about Cloudflare static hosting, including the interesting tidbit that it respects the caching headers I write to Azure storage, which gives me a lot of control over what gets cached and how, so this combination turned out to be surprisingly flexible.

The drawbacks were that it was a bit slow ([Python](/space/dev/python) can be surprisingly efficient at this, but it’s not the best choice) and I was still keeping a VM up solely to build the site.

The big advantage, though, was that I no longer had to worry about any kind of HTTP hack or DDoS (which would be tough through Cloudflare, but not impossible), since the VM was effectively connected to nothing and there were no moving parts.

[

Going Monorepo
----------

](/space/blog/2026/12/08/1820#going-monorepo)

When I decided to improve upon this, the first change I did was to port the entire thing to [Go](/space/dev/golang#go-lang). I called it [`sashimi`](/space/projects/sashimi), and did it initially by hand, but I soon started using [Codex](https://openai.com/codex/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) and, thanks to the fact that I could use the production site as an oracle (and test suite), that very quickly converged onto a full-fidelity renderer with nearly identical byte-for-byte output (I also introduced a few long-outstanding fixes).

Once that was done, the real work was refactoring that into a staged renderer that would minimise the amount of bytes written to Azure regardless of how many (and what kind of) changes I did–many static site generators are either stupidly lazy (and wasteful) when regenerating content, or simply don’t have the same kind of dependency tracking I need.

[

### The Wiki Challenge ###

](/space/blog/2026/12/08/1820#the-wiki-challenge)

If you think about it, *this is still a wiki*, and that means that if I link between pages, *both pages need to be updated* to ensure backlinks work, and given my penchant for referring to stuff all over the place, a single post may entail updating 5-7 pages (including index pages, archives, etc.).

Not to mention media rendering, resizing, and all the niceties that come with the fact that HTML, regardless of everything we’ve done to it, still *links* to images.

And `$DIVINITY` forbid that I should want to change the site footer (and thus trigger re-rendering 10,000 pages). Fortunately, my combined [Go](/space/dev/golang#go-lang) and [SQLite](/space/db/sqlite) renderer barely blinks at that–but the uploader hates it.

To make things a bit more interesting, I also decided to move to a monorepo, which means that I now maintain both the site engine and the content in a single place–which also makes it easy to coordinate changing the rendering code, since some changes should trigger a complete/partial re-render depending on what is edited. Page layouts, for instance, are a mixed bag, since despite not being [Go](/space/dev/golang#go-lang) code they also can require full site rebuilds depending on the change type.

It’s complicated.

But, again, I wanted to have a solution that wasn’t the lazy “let’s batch render the entire site (or chunks) and upload it every time” stuff I see in most static site generators, and I also wanted to be able to run it on GitHub Actions as efficiently as possible–while still having the option to render locally.

[

The New Pipeline
----------

](/space/blog/2026/12/08/1820#the-new-pipeline)

Publishing still starts with a `git` push, but the rest now happens in GitHub Actions, and most of the work goes into figuring out what *not* to do–the repository is big enough that checking out the whole thing, re-indexing every page and uploading every photo because I fixed a typo would be wasteful.

Currently, it works like this:

![](/space/blog/2026/12/08/1820/sashimi-publish.svg?v=b5576bdeb4dc) The `sashimi` publishing pipeline, from `git` push to purged and verified pages.

The first job looks at what changed and sorts it into lanes. Page content and its media go to the page lane, CSS and other static assets go to a separate static lane (both can run in parallel). Changes to the [Go](/space/dev/golang#go-lang) code mean building a new [`sashimi`](/space/projects/sashimi) binary first.

Everything else uses the previous binary, which comes out of the Actions cache (or from a GitHub Release, if the cache has been evicted). For ordinary edits, the page lane does a sparse checkout of the pages it needs instead of the whole repository, which is then handed to the next stage.

[

### Cache All The Things ###

](/space/blog/2026/12/08/1820#cache-all-the-things)

Since I wanted to minimise Actions expenses, the [`sqlite`](/space/db/sqlite) index gets the same treatment. Rather than rebuilding it, the runner restores the last verified copy from a cache and re-indexes only the changed pages and their parents.

[`sashimi`](/space/projects/sashimi) also checks the dependencies *before* and *after* updating the index – if I remove a link, the new index is precisely the wrong place to find the page that used to point at it – and renders the union of both, along with the home page, feeds and archives that need refreshing.

Templates and renderer changes are the exception, since they affect every page’s HTML. Even then, page assets are only copied for the pages that actually changed; republishing every image is reserved for an explicit full rebuild, which I can also trigger manually if any of the logic fails (spoiler: it hasn’t in the last 4,000 commits or so).

[

### Manifestations ###

](/space/blog/2026/12/08/1820#manifestations)

Then comes the next trick I used to decouple stages: Rendering produces a manifest rather than a pile of files to blindly upload. [`Sashimi`](/space/projects/sashimi) compares each entry with Azure Storage, checking the SHA-256 as well as the content type and cache headers, and uploads only what is missing or different.

The upload report from that stage (not the `git` diff) is what decides which URLs Cloudflare needs to purge. The final publishing step is checking that the public site is serving the expected bytes, and only then does the index get saved for the next run, which means a failed or half-verified publish can’t become the starting point for the next one.

As you would expect, this took a while to get right, but has been working very well for the past few months. And since I now mostly publish single posts via the GitHub API or `gh` instead of doing a full `git` checkout/commit cycle (which, even if I did a sparse checkout, would still take a fair amount of time), it takes around 30 seconds from the moment I type “post” to seeing the finished output online.

And, again, this can run off a local machine (or a [Gitea](/space/apps/gitea) workflow too), so it’s pretty much future-proof. And, as a bonus, it’s all provider-independent to a large degree (I can swap out all the APIs in use in an hour or two).

[

The Melting Iceberg
----------

](/space/blog/2026/12/08/1820#the-melting-iceberg)

The thing is, not all of the site is [Markdown](/space/markup/markdown). Back in the beginning of the year, the vast majority of site content was written in [Textile](/space/markup/textile), with a small percentage of raw HTML files that were never fully converted from the site’s early PHPWiki years.

So I created my own version of [`go-textile`](https://github.com/rcarmo/go-textile?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) to render the old pages in the meantime, which has been rock solid, and got [`piclaw`](https://github.com/rcarmo/piclaw?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) to create a set of tools that I have been patiently using to convert site pages from raw HTML and Textile to Markdown in batches of 20-50.

[The visual diff approach](/space/notes/2026/04/12/1700#a-new-hope) that it decided to use as signal has since evolved into a full-blown comparison viewer that has side-by-side and slide reveal views (as well as other neat features) that I just pop up on a second monitor to check each batch with a few clicks:

<img src="/space/blog/2026/12/08/1820/conversion-reveal-viewer.jpg?v=78cdce544f9e" alt="Conversion review page for the 2006 Seasonal Headers post, with a reveal slider over the before and after renders, zero changed pixels and a repaired RSS link" width="2048" height="1078"> The conversion viewer’s reveal slider, comparing a converted page with its original render.

The conversion logic itself is an ungainly tangle of helper scripts and `SKILL.md` files, but it’s now at a point where I can just ask [`piclaw`](https://github.com/rcarmo/piclaw?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) to convert a batch of 50 files and it will use `gpt-6.2-sol` to pick out the quickest/simplest candidates, delegate conversion to `gpt-6-luna` or the new [MAI Code 2](https://microsoft.ai/models/mai-code-2/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) model (which will use tools and markup analysis), and then generate preview renders and visual diffs, audit the results, and rate them as minor formatting changes.

Stuff like smart quotes, `inline monospaced text`, etc. is rendered differently by [Textile](/space/markup/textile) or [Markdown](/space/markup/markdown), but actual misfires when links are not properly resolved, or breaking layout changes, make the model intervene, and it only surfaces the cases it can’t figure out by itself now.

And, of course, some things have to be translated, completely reformatted (a case in point are the various reference tables I have in resource pages), and sometimes even fished out of the Internet Archive because the original images were lost.

Since everything is still tracked in `git`, I’m very confident in the overall process by now. If I stumble upon something weird that slipped through the cracks later, I can fish out the “originals” and fix it again…

It’s all happening semi-automatically to a point where even though I know the most gnarly and complex pages are still to be converted, they’re now just a couple of thousand, and that makes me pretty happy.

[

You Can’t Use The Source, Luke
----------

](/space/blog/2026/12/08/1820#you-can-t-use-the-source-luke)

All of this also forced me to clean up a bunch of legacy assumptions about how the code was deployed, how secrets (and drafts) were managed, and to remove all the non-public sections of the site.

So unlike [`yaki`](https://github.com/rcarmo/Yaki?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) and [`sushy`](https://github.com/rcarmo/sushy?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), I probably don’t need to publish separate public repositories of the engine code.

However, the monorepo approach means that *everything* in the site (images, assets, templates, etc.) is there too, and despite there being nothing really private in there, we are now in a weird age where I don’t want to make it trivial for people to clone my content wholesale (it’s bad enough that I have had to set Cloudflare to bat away [AI](/space/ai#artificial-intelligence) crawlers, or complain to random hosters that people are cloning my content or layout).

So for the moment, [`sashimi`](/space/projects/sashimi) is very likely to stay private. I may well help other people set it up on GitHub for their own content (and figure out how to do a few clean cuts that way), if only because there is a latent million-dollar business opportunity in weaning people off WordPress, but I just don’t want to play that game right now (and it seems to be a crowded market already).