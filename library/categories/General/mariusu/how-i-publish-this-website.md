+++
title = "How I Publish This Website"
description = "... and how you can publish your own!"
date = "2026-12-02T07:05:17Z"
url = "https://xn--gckvb8fzb.com/how-i-publish-this-website/"
author = "marius@xn--gckvb8fzb.com (Marius)"
text = ""
lastupdated = "2026-12-06T21:58:19.877343543Z"
seen = false
+++

**Pro tip:** If you have no interest in all the details, feel free to skip ahead to the [Summary](#summary) for a digestible *tl;dr*.

Every now and then I receive an e-mail asking how this website is built, how it is hosted, where to find the “theme”, and, most frequently, why the photos look the way they do, and since the answer to all these questions tends to be longer than a quick reply allows, I figured I’d write it down once so that I can point people here instead of typing out the same things over and over again. The setup behind this journal is fairly simple, in the sense that there are no containers, or managed database, or serverless functions, and there’s no third-party CMS involved. This website is basically just a pile of Markdown that gets turned into HTML by a static site generator, and that gets delivered to you via a CDN and a single virtual machine. Between me writing the Markdown and you reading the rendered HTML there is a CI pipeline that ties all of this together.

**Note:** What that pile of Markdown turns into, and how it reaches you, did change rather thoroughly in the autumn of this year, however, and since the setup I ran for years explains most of the decisions behind the one I run today, this post covers both of them, the old (and much more simple) setup first and the current one after it.

How it used to work
----------

The version described below ran, with small changes along the way, for years, and it’s probably the one that everyone who’s starting out fresh would consider. It’s simple to set up, it’s easy to maintain and it doesn’t cost a ton of money to run.

### Layout ###

This website was (and continues to be) a static site, generated with [Hugo](https://gohugo.io) (~~its *extended* flavor~~ **Update:** Thanks to [nathanael](https://dalliard.ch) for pointing out that Hugo no longer needs this distinction [as of recently](https://github.com/gohugoio/hugo/releases/tag/v0.170.0)), both locally and in CI. Everything lives in a single Git repository and the structure follows Hugo’s conventions, so `content/` holds the writing, `layouts/` holds the theme, `assets/` holds the files that get processed during the build, `config/` holds the configuration and `static/` holds the files that are served statically.

The content is organized as [page bundles](https://gohugo.io/content-management/page-bundles/), which means that every post is at `content/posts/<slug>/index.md`, with the post’s images sitting right next to the text inside an `images/` subdirectory rather than scattered across a global asset folder. This keeps a post self-contained, so I can move it, archive it or delete it without having to hunt down stray files. The *front matter* at the top of each `index.md` contains the metadata, namely the `title`, the `slug`, the `date` and `lastmod`, the taxonomy and the `draft` flag that decides whether the post is published.

Alongside the dated posts there are a number of *living* pages, such as [`/computer/`](/computer/), [`/desk/`](/desk/), [`/camera/`](/camera/) and [`/luggage/`](/luggage/), which, unlike the journal entries, are never really finished, since they describe my current setup and inventory at any given moment and I keep them up to date as things change, which also means they double as a set of anchors that the rest of the site can link to.

### Theme ###

The theme is entirely my own. The HTML lives in `layouts/`, split into a `baseof.html` that wraps everything, a small set of `partials/` for the recurring pieces (the head, the footer, the post entry, the social meta tags) and a directory of `shortcodes/` that gives me building blocks like `{{< img >}}` and `{{< gallery >}}` to drop into the Markdown without writing raw HTML by hand.

The styling is plain, handwritten CSS. It lives under `assets/css/`, with a main `screen.css` that pulls in a directory of small, single-purpose component files (`vars.css`, `navigation.css`, `lists.css`, `tables.css` and so on), initially via `postcss-easy-import`, after which the whole lot was bundled together by Hugo’s asset pipeline and run through [PostCSS](https://postcss.org), that is `postcss-custom-properties`, `postcss-color-function`, `autoprefixer` and finally `cssnano` to minify it, and *fingerprinted*, so that the browser cached it indefinitely and re-fetched it only when something changed.

For a long time this meant that building a website with no JavaScript on it required Node and a `package.json` full of plugins, which is somewhat ironic. I never really invested an effort to change this and hence put up with it for years, at least until the npm ecosystem became the giant dumpster fire that it is today.

There are two color schemes, a dark one and a light one, both defined as custom properties on `:root` inside `prefers-color-scheme` media queries, which means the site respects whatever your operating system/browser wants in terms of theming. The only typeface on my site is [Berkeley Mono](https://berkeleygraphics.com/typefaces/berkeley-mono/), for which I own the (paid) license.

The amount of JavaScript on this site was (and still is), by design, almost none. There is a single script at `assets/js/kill.js`, and its job is to power the [tab gimmick](https://disable-javascript.org) that some visitors enjoy and an apparently endless supply of web developers find personally offensive. Beyond that the site needs no JavaScript at all to render, to navigate or to be read. Anything that *looks* interactive is plain HTML and CSS.

**Note:** I’ve mentioned it in the [FAQ](/faq/) already, but because the specific people that keep asking for a verbatim copy of this theme don’t tend to actually read things, I will mention it once more:

No matter how many more e-mails you keep sending me, this is and remains a custom designed and built theme that I made myself, long before LLMs were a thing, and there’s nowhere you can simply download it. Your only option is to prompt that LLM of yours, which I’m sure you’re using to write your blog posts, to rip it off of this website and glue it onto yours, so that you have a low-effort aesthetic to go alongside the rest of your equally low-effort content.

PS: No, [donating a few bucks](/support/) won’t entitle you to get it either, jeez.

### Git ###

The whole thing was and still is a single Git repository, and that repository is the source of truth for everything, meaning the writing, the theme, the configuration, the deployment workflow and every photo. Writing a post therefore amounts to creating a new page bundle (for which I built a `make new` target that called `hugo new` with the right *archetype* so I didn’t have to remember the exact command), pointing my editor at the resulting `index.md` and typing away, while previewing the result locally with `make local`, which is just `hugo server` with a set of flags and drafts enabled.

A detail that surprised people was that this repository is private, even though the website it produces is about as public as anything can be. There are two reasons for that, the first being that, at any given time, I am sitting on more than a dozen posts marked `draft: true`, which are half-finished thoughts, reviews I haven’t completed yet and quarterly updates whose publish dates I deliberately stagger weeks or months into the future. Obviously it would be a pity to spoil future posts by having the drafts available in a public Git repository.

The second reason was git-crypt, since a small handful of files once were transparently encrypted inside the repository, which is perfectly safe but still not something I’d want to hand to the world, especially with current [projections](https://words.filippo.io/crqc-timeline/) with regard to CRQCs.

The repository is also pretty large (on the order of gigabytes) due to the photos. This journal is, often enough, a photo journal, and every one of those images is checked straight into Git with its full history. I was never entirely happy about this, since Git was never designed to be an image store, but any alternative to that would have required me to pay for it every month, in perpetuity, whether it’s LFS on GitHub or a dedicated object storage somewhere.

### Photos ###

The photos usually get compressed twice, at two different stages, and the result of all that compression is the slightly *off*, slightly retro look that prompts so many of the e-mails in the first place.

The first round happens before a single image touches the repository. Straight out of the camera each photo weighs somewhere around ten to forty megabytes, and multiplying that by the number of pictures in a typical post, let alone across the entire site, quickly becomes unwieldy. Before I commit anything I therefore run every original through [`imager`](https://crates.io/crates/imager), a command-line image optimizer. Despite not having received a single update in over six years, it is still the most capable tool of its kind that I have found, and it does a remarkable job of shrinking a photo without obviously wrecking it.

**Note:** If you happen to know a similar, single statically linked binary alternative to `imager` that is still being actively maintained, I’d be happy to know!

The second round happens at build time, inside Hugo, and this is where the distinctive look comes from. Rather than serve the source images directly, the `{{< img >}}` and `{{< gallery >}}` shortcodes push every picture through Hugo’s image processing, where each one is resized down to sensible dimensions, then *dithered* using Floyd-Steinberg error diffusion against a fixed 256-color palette, and finally re-encoded as a heavily compressed WebP at a quality setting that most photographers would probably object to.

The dithering is probably the part you actually notice most, since collapsing a full-color photograph onto 256 colors, the way an old terminal or a nineties GIF would have, produces the grainy, stippled texture that makes people assume something has gone wrong when it is actually deliberate. The result is that the final images are tiny, and the pages load quickly even over a poor connection. The whole site uses as little data as possible without looking *too bad*. Also, the moment you click one of the dithered images your browser opens the undithered, `imager`-compressed version in full size, if you ever find yourself wanting to look at a better-quality version.

### Publishing ###

The mechanics of publishing a piece are fairly simple. Once I am happy with the writing and the images, I flip the `draft: true` to `draft: false`, update the publish and lastmod dates, give the whole thing one last preview with `make local` and commit the whole thing. All my commits go into the develop branch, which I then merge into the master, which finally triggers the CI that deploys the site.

For a long time, the merge into `master` triggered a single GitHub Actions workflow. GitHub did hand out a generous quota of free CI minutes, and I made a deliberate decision to burn through as much of Microsoft’s free compute as I could.

Building this site originally wasn’t cheap. A cold build, with Hugo grinding through thousands of photos, resizing, dithering and re-encoding every one of them, took around forty minutes on GitHub’s runners. One way around it was `actions/cache`. Hugo writes all of its processed image output into `resources/_gen`, and I cached that directory between runs, so that the expensive image work only had to happen once for any given photo, after which subsequent deploys reused the cached, already-dithered, already-compressed images and finished in a fraction of the time. The forty-minute build only resurfaced when the cache went cold, which, however, with a publishing schedule of once every seven to ten days, would be the case every time. This has something to do with GitHub’s cache expiry and the fact that touching the develop branch won’t reset the timeout on the cache stored for the master branch.

Anyhow, the workflow itself was quite short. It checked out the repository, set up the pinned Hugo and Node packages, restored both the npm cache and the Hugo `resources/_gen` cache, ran `hugo -e production --minify` to produce the finished site into `public/`, saved the cache back and then tarred the whole thing up and shipped it. The site was actually built twice, once for the public web and once for the Tor onion service, with each variant tarred, copied over SSH to the server, unpacked in place and announced with a small push notification via [MSG.TAXI](https://msg.taxi) so that I knew that the new post was live.

### OpenBSD ###

The thing that served this website to you back then was a single [OpenBSD](https://www.openbsd.org) machine, a small virtual private server (or VPS) running at [Vultr](https://www.vultr.com/?ref=8833453) with one virtual CPU and a gigabyte of memory, which also ran the Tor daemon and [i2pd](https://i2pd.website) to publish the “onion build” on the Tor and I2P networks.

I didn’t run any autoscaling group or load balancing. There was only one box running OpenBSD’s own [`httpd(8)`](https://man.openbsd.org/httpd.8), handing out static files from a directory. CI copied the freshly built `public/` tarball into `/var/www/htdocs/`, unpacked it, and from that moment `httpd` was serving the new version. That setup was totally sufficient for many years and it’s probably something you might want to look into if you’re starting out and want to keep control over every aspect of your website’s hosting.

At some point, however, traffic outgrew that single OpenBSD instance and readers *far away* from the instance’s geographic location started to experience relatively long loading times, especially on pages like the [travel](/travel/) page. Hence I decided to fence off the instance with a CDN, namely [Bunny](https://bunny.net?ref=mcdwaycxf4), which ran in front of the clearnet origin to absorb most of the traffic, including spikes from a link aggregator. The workflow hence grew another step at the end that was a purge of the CDN cache via the Bunny command-line tool, so that nobody was served a stale copy after a deploy.

How it works today
----------

By then that arrangement had a number of small problems. The build pulled in Node for nothing but the stylesheet, the tarball going to the server had grown to 1.72 GB (because every full-resolution photo was part of it), and every deploy had a window of a few seconds in which the directory was half unpacked and the site returned 404s. Also, the I2P site was, as mentioned, not really a site of its own but rather just a copy of the Tor build.

Additionally, the OpenBSD VPS was the last machine I still rented at Vultr, while most of my other infrastructure already ran on actual hardware in a datacenter, which happened as part of a push to leave *the cloud* once and for all, but that’s a different story for another day. The setup, however, was perfectly functional, but it was worse than it needed to be, so I started to rebuild it eventually.

### Layout (unchanged) ###

The layout came through the rebuild almost untouched, since page bundles, living pages and Hugo’s directory conventions were never an issue. One change is `config/`, which used to hold a single configuration, and now holds one per network on top of a shared `_default`, namely `production` for the *clearnet* site, `onion` for the Tor service and `i2p` for the I2P one, each with its own `baseURL`. Pages link to each other relatively, so the same HTML is correct under three completely different addresses. However, the feeds and the sitemap, which have to carry absolute URLs, actually differ between the three builds.

**Note:** The site also differs in content between these three networks. The reason for that is described in [this post](/adding-modest-friction/).

### Theme (Goodbye Node!) ###

The theme is still my own handwritten HTML and CSS, and the CSS is still a main `screen.css` pulling in single-purpose component files, but the toolchain underneath it is gone. Hugo’s `css.Build` bundles and minifies the stylesheet with [esbuild](https://esbuild.github.io), which Hugo already ships with, so the `@import`s resolve and the custom properties stay custom properties. The result is fingerprinted exactly as before, and PostCSS, Node, npm and the `package.json` that pinned half a dozen plugins are no longer part of the repository or the build at all. Good riddance!

The stylesheet also got a clean-out while I was at it, since a decade of small changes had left behind rules for elements this site no longer has, along with a few things I should have fixed a long time ago. For example, now the blinking caret in the header only animates for visitors who haven’t requested reduced motion. The little details, you know.

The JavaScript is still a single optional file, but it is no longer partly inline. The initialization snippet and the user-agent check that used to sit in `baseof.html` moved into `kill.js` itself, which is now one closure that adds nothing to the global namespace and registers its own click handler, so the HTML that arrives in your browser contains no `<script>` block of its own whatsoever. This also makes it easier for you to block specifically the `kill.js` file if you simply don’t want to turn off JavaScript by default, which, however, [you really should](https://disable-javascript.org).

### Git (Goodbye GitHub!) ###

Nothing changed here, as the site is still maintained in Git as the single source of truth, the repository is still private, and still holds every photo this site has. What did change, however, is the Git hosting.

The site’s Git repository is now hosted fully on [tty.fail](https://tty.fail/mrus), which is my own Git host that runs its own CI. The main reason for this is described below and is due to Microsoft’s free usage that changed over time.

### Photos (cached) ###

The two rounds of compression are unchanged, [`imager`](https://crates.io/crates/imager) before the commit and Hugo’s resize, dither and low-quality WebP at build time, so the photos still look the way they look and readers’ e-mails about them still arrive.

What changed, however, is what happens to the full-resolution versions. They used to travel together with the site as a single archive, which is why a finished build weighed 1.72 GB. However, they now go to a storage of their own behind a separate `cdn.` hostname, uploaded by the same workflow and linked from the dithered copy, so clicking a photo on the clearnet site still gets you the original while the site itself is down to roughly 253 MB in total size.

Sadly, on Tor and I2P that link isn’t there, since following it would take you off the network to a clearnet URL (served by the CDN). That’s something that most readers probably wouldn’t appreciate, so I figured that it’s best to not have links to full-size photography on the *darknet* sites. After all, if you’re using Tor specifically you probably don’t have bandwidth to burn anyway.

**Note:** One thing I learned the hard way in the process is that WebP apparently only stores at most 16,383 pixels per side, which a tall screenshot scaled to a fixed width can exceed, at which point the encoder gives up and the build fails.

### Publishing (multi-build) ###

Flipping the `draft` flag and merging into `master` is still the publishing flow. However, these days the site is built on my own runner on [tty.fail](https://tty.fail/mrus) instead of on GitHub, as briefly mentioned before. The main reason for that is that at some point I had exceeded the free build minutes and was unable to publish anything anymore (unless I’d pay money to Microsoft, which… errr… nope).

The workflow, however, is still pretty much the same `deploy.yml`. It now builds the site three times, once per network, and nothing is deployed unless all three builds succeed. Because a cold build still takes around forty minutes, the processed images are now cached on my own server and restored from there whenever no cache entry matches.

The clearnet site is now uploaded rather than shipped as an archive, because it is using the CDN’s object storage rather than a dedicated OpenBSD machine. [`rclone`](https://rclone.org) compares checksums against the CDN’s storage and transfers only what actually changed, in three passes, namely everything that isn’t a page first, then the pages, and then, after the cache purge, the deletions. This sounds fussy and overly complicated until you consider that any other order publishes a page referencing a file that isn’t there yet, or it deletes a file that a cached page still points at.

Tor and I2P go out over `rsync` into a `releases/<commit>` directory alongside the previous ones, hard-linking every unchanged file to the release before it, after which a symlink is swapped in a single atomic rename and the three most recent releases are kept. This way there is no 404 window and a rollback is one symlink away. Also, the I2P release borrows its unchanged files from the onion release of the same commit, so all it actually transfers is the handful of files that differ between the two, namely the HTML, the feeds and the QR codes.

### Storage zone ###

As I just mentioned, the clearnet files are no longer on a dedicated instance but instead in [Bunny](https://bunny.net?ref=mcdwaycxf4)’s storage with a *pull zone* in front of them, which means that path has no “origin server”. Bunny, unfortunately, doesn’t offer a way to serve onion or I2P sites, so those two still need a machine of their own.

Today, both are served by a virtual machine on a dedicated server in a datacenter, and like most of the other systems on that server, it runs [Alpine Linux](https://alpinelinux.org) instead of OpenBSD. It serves the sites with [nginx](https://nginx.org) instead of OpenBSD’s `httpd`.

Before I set up any of this, I asked the datacenter provider whether they’re okay with Tor and I2P on their hardware and they confirmed in writing that running both is permitted, as long as they’re used for hosting *hidden services* only and not as a relay or *exit node* for other people’s traffic. Hence the Tor daemon and i2pd don’t relay any traffic for other users of their networks.

As a matter of fact, the virtual machine has no public IP address at all. Neither the Tor daemon nor i2pd needs one to publish a site, because both only open outgoing connections to their networks, which I tested from a computer without a public address before moving anything. The machine reaches the internet (through the server it runs on) and nothing on the internet can open a connection to it.

The server’s firewall, which the virtual machine can’t change, blocks every connection from the machine into my private network and to the other systems on the server, except a single one that sends general metrics to my monitoring. No IPs or other unique identifiers are collected, btw, and I did not sign Bunny’s GDPR data processing agreement, which leaves me with only the first three numbers of any given IP address (e.g. `172.217.16.*`) accessing the clearnet site.

A second firewall inside the machine allows only the Tor daemon and i2pd to connect to the internet, apart from DNS, time synchronization and package updates, which leaves nginx without any outgoing connections at all. It listens on the machine’s *loopback interface* only and writes no access log, since every request it receives comes from the machine itself. My monitoring sends a notification to my phone when the machine stops reporting or when the Tor daemon, i2pd or nginx stops running, but that’s pretty much everything in terms of metrics that I’m collecting.

I reach the machine myself through a [WireGuard](https://www.wireguard.com) gateway into my private network, which exposes no port besides WireGuard’s, not even SSH. The runner that builds and deploys this site, however, is another virtual machine on the same private network, which lets the deploy workflow connect to SSH on the machine directly, without a tunnel.

The server’s firewall allows SSH from the runner to this machine, and the SSH daemon lets only the deployment account log in from the runner’s address. The workflow’s key, too, works only from that address and only for that account, which, like nginx, can’t open any connections of its own.

Unfortunately, the missing public address appears to make the I2P site less reliable, because the I2P router (which nobody can connect to) depends on other routers to introduce it. In a measurement about four hours after the move, only 4 out of 8 requests to the I2P site succeeded, while all 8 requests to the onion service did. Before the move, 12 out of 12 I2P requests to the old machine, which had a public address, succeeded through the same client. Forwarding a port on the server’s public address to i2pd would make the router reachable. It would, however, also publish that address in the I2P *network database*, and I decided against that. If the I2P site doesn’t load for you, try again, since a second attempt usually works.

The clearnet side also has a little trade-off of its own. With the old arrangement, taking the CDN away left me with a machine that served the entire site by itself, which made it less dependent on *the cloud* (aka other people’s computers and services), something that I explicitly moved away from. Now, if my CDN provider decides to drop my account for arbitrary reasons, the whole clearnet site will be offline until I manually spin it up somewhere else. Because I have the Tor and I2P sites running on a dedicated machine already, however, it won’t take too much time to extend the setup to also include the clearnet site, making it fairly easy to bring the whole website back online even if Bunny should ever decide to shut down my account.

Starting your own, the easy way
----------

However, all of the above is far more machinery than anyone actually *needs* in order to put a website online, and I would not want the length of this post to leave the impression that you must own an OpenBSD box, write your own theme or care about compression or dithering before you can publish anything. You don’t need any of that, and getting a [Hugo](https://gohugo.io) site live can take less than an afternoon with almost none of what I’ve described in the preceding sections. You can lean entirely on a ready-made, publicly available theme and use any hosted solution to deploy a static Hugo site into the cloud, although I’d recommend checking upfront whether the service in question actually runs their own servers/CDN or whether they are dependent on other services like [Cloudflare](/thoughts-on-cloudflare/).

The quickest way to get up and running looks something like this:

Install Hugo, run `hugo new site myblog` to scaffold a project, drop one of the hundreds of [community themes](https://themes.gohugo.io) into it (most ship with a one-line snippet to add to your config and a folder of example content you can copy and edit), write your first post as plain Markdown with `hugo new posts/hello.md`, preview it locally with `hugo server` and push the whole folder to a Git repository. From there the deployment can go anywhere, to any service of your liking and budget. Once you’ve pointed the service at your repository and made sure that it recognizes it as a Hugo site, it can run the build for you on every push and serve the result, ideally over a global CDN with automatic HTTPS and a custom domain if you want one. This way you commit your Markdown and a minute or so later the new version is live without you having to deal with any servers or deployment scripts.

There are plenty of services that offer hosting for Hugo websites in this manner, and some of them are even free of charge (up to a certain traffic volume at least). I won’t name specific services here, but a web search for something along the lines of *free Hugo static site hosting* should get you a few decent results.

**Note:** As mentioned before, some of these services (e.g. Render) might depend on third parties for content delivery (in their case Cloudflare). If you’re not particularly keen on having these third parties sitting between your website and your readers, make sure to check the service’s documentation upfront to find out whether they use any such services.

The important part is to find something that lets you start quickly, with minimal effort. It’s always possible to optimize the setup further down the road.

Why bother to begin with?
----------

The reason all of this is worth at least some trouble is that, with a page of your own online, you get to share what you’re up to and what you care about with like-minded people, and, more importantly, you get to do it **without** *sOcIaL* media, on your own terms, in a space that neither Meta, nor X, nor any other big tech corporation can easily take away from you.

A low-effort way to start is a [*Now* page](https://nownownow.com/about), a single page conventionally at `/now` that says what you’re focused on *right now*, the sort of thing you’d normally post as a *tweet* or *status update*, or that you’d tell a friend you hadn’t seen in a year. The idea was popularized by [Derek Sivers](https://sive.rs/now), who went so far as to build a [directory](https://nownownow.com) of them, which has since become a fixture of personal websites. [I, too, have one](/now/).

From there the whole idea scales up into a real alternative to just handing your life to big tech. Those grainy, dithered photos I keep mentioning could just as easily be your own, posted on a page *you* control, rather than uploaded to Instagram, VSCO or Flickr, where you surrender most rights over them to the company running the platform. Similarly, a new release of software you’ve built and shipped, or a thought worth sharing, can go on your own site instead of into a [billionaire’s](https://x.com) algorithmic timeline. The closed silos of social media are designed, first and foremost, to keep you inside them, whereas a personal site belongs to you and lets you retain control over (almost) everything you post.

Just like others would follow your feed on big tech’s platforms, they can, too, follow your [RSS feed](https://en.wikipedia.org/wiki/RSS), but without having an algorithm in between deciding whether your latest post is emotionally engaging enough for it to be shown to your followers. RSS, short for Really Simple Syndication, is an old open standard, where your site publishes a machine-readable feed (Hugo generates one for you automatically, with no work required) and anyone who wants to follow you subscribes to that feed in a *reader* of their choosing, which then checks for new posts every now and then and collects them in one place, with no account, no algorithm, and no advertising.

If you’d like to try it, there’s no shortage of good readers. On the open-source side I’d point you at [NetNewsWire](https://netnewswire.com) (a native client for macOS and iOS), [Capy Reader](https://capyreader.com) and [Feeder](https://github.com/spacecowboy/Feeder) on Android, and, if you’re happy to self-host a feed-reader service yourself, [FreshRSS](https://freshrss.org) or [Miniflux](https://miniflux.app). If you’d rather pay for proprietary options, there is [ReadKit](https://readkit.app), [Feedbin](https://feedbin.com), [Inoreader](https://www.inoreader.com), and [NewsBlur](https://newsblur.com).

Summary
----------

In short, this website is a [Hugo](https://gohugo.io) static site with a handwritten, JavaScript-free theme, kept in a single private Git repository. The images are compressed twice, once with [`imager`](https://crates.io/crates/imager) before they’re committed, so that the large originals don’t bloat the repository even further than they already do, and once again at build time, where Hugo resizes, Floyd-Steinberg-dithers against a 256-color palette and re-encodes them as low-quality WebP. Hence the pages are lightweight, and the photos look the way they do.

Publishing a post requires nothing other than flipping a `draft` flag and merging into `master`, at which point a Git workflow builds the site three times, once for the web, once for Tor and once for I2P, uploads the first to a CDN’s storage and releases the other two over `rsync` onto a single virtual machine without a public address that serves them.

[Join the small web](/the-small-web-101/) today and make your own static website!

**Note:** One thing that’s still open on my end is to finally migrate to Git LFS, which, now that I’m running the site on my own Git host and CI, isn’t a big deal anymore and won’t come with additional costs. However, I just haven’t found the time to do it yet.