+++
title = "Rolling the Boulder Up: Making Eleventy Build 2.6× Faster"
description = "A third instalment in my ongoing war against build minutes: replacing a whole-document Font Awesome transform with a targeted one, memoizing everything that repeated itself, teaching Pagefind the language of the site, skipping unchanged image copies, solving the blobless git myst"
date = "2026-12-06T03:00:00Z"
url = "https://brennan.day/rolling-the-boulder-up-making-eleventy-build-2-6-faster/"
author = "mail@brennanbrown.ca (Brennan Kenneth Brown)"
text = ""
lastupdated = "2026-12-06T21:58:19.039251347Z"
seen = false
+++

It's been a while since my last technical post, and once again we're here trying to optimize and decrease build times of my ever-increasingly bloated little blog.

Back in May, I wrote a post about [making my Eleventy build five times faster](https://brennan.day/i-made-my-eleventy-build-5-faster-with-five-changes/) by fixing an offensive git log implementation. In July, I wrote about [cutting my Netlify build time in half](https://brennan.day/300-minutes-a-month-cutting-my-eleventy-netlify-build-time-in-half/) by caching API responses, removing a dead Discord webhook, and moving post-deploy work out of the build window.

These fixes made significant improvements, as I rolled the boulder of optimization up the hill of self-created code debt. But since then, I kept writing and coding. [Brennan.day](https://brennan.day) continues to grow, with more images, tags, archive pages, templates, and clever features I felt were really, *really* needed.

As a result, we're back at the bottom of the hill and starting again. My local production build now at twenty seconds and Netlify builds at around two and a half minutes. You must choose to imagine me happy.

Let's begin.

Measure the Build Flags [](#measure-the-build-flags)
----------

It is a mistake to treat "the build" as a monolithic, singular blob. Somehow, over time, my `npm run build` command had become:

```json
"build": "eleventy --incremental && npx pagefind --site _site && node scripts/generate-json-feed.js && node scripts/generate-science-feed.js && node scripts/generate-honeypot.js"
```

It builds Eleventy, then Pagefind search indexing, and then a few additional scripts I've hacked on. I realize it all adds up:

|       Stage        |      Current Times      |
|--------------------|-------------------------|
|Full `npm run build`|         20.67s          |
|      Eleventy      |14.83s cold / 12.32s warm|
|      Pagefind      |          2.80s          |
|Passthrough copying |   823 files, \~580ms    |

Let's see what we can do to improve those times!

Font Awesome Parsing Every HTML Document [](#font-awesome-parsing-every-html-document)
----------

To start, I use the official [@11ty/font-awesome](https://github.com/11ty/font-awesome) plugin. It works great. I write:

```html
<i class="fa-solid fa-terminal"></i>
```

And the plugin turns it into an SVG reference while collecting the symbol into a per-page bundle. The problem is that the plugin's transform uses [posthtml](https://github.com/posthtml/posthtml) to parse and transform *every HTML document*. Not just documents with icons and not just the icon tags. Every page in full! And this is after Eleventy had already rendered it.

There are over seven hundred HTML files that make up this site, and so there is a lot of code being parsed for no reason. I kept the plugin, but disabled the transform:

```javascript
eleventyConfig.addPlugin(pluginFontAwesome, { transform: false });
eleventyConfig.addPlugin(require("./config/fontawesome-fast.js"));
```

I then wrote a more narrow custom transform in `config/fontawesome-fast.js`. This uses the plugin's code for icon metadata and SVG generation, but now it only looks for `<i>` elements with Font Awesome classes:

```javascript
eleventyConfig.addTransform("fontawesomeFast", function(content, outputPath) {
  if (!outputPath || !outputPath.endsWith(".html") || typeof content !== "string" || !content.includes("<i")) {
    return content;
  }

  // Replace <i class="fa-solid fa-terminal"></i> with:
  // <svg ...><use href="#fas-terminal" xlink:href="#fas-terminal"></use></svg>
  // and register the symbol with Eleventy's bundle manager.
});
```

Beyond this, the script also parses attributes, merges default accessibility attributes, caches icon metadata, caches generated SVG fragments, skips icons inside comments, scripts, and styles, etc.

While this works well for my small site, I would not blindly copy this idea if your site accepts arbitrary HTML from strangers.

`slugify` Needed a Fast Path, Not Just a Cache [](#slugify-needed-a-fast-path-not-just-a-cache)
----------

In my first performance post, I memoized<sup class="footnote-ref"><a href="#fn1" id="fnref1">[1]</a></sup> `slugify`, but it didn't really help anything, since most calls were unique strings.

This time, I looked at how the slugify library itself was doing expensive transliteration work. Nearly all strings were already regular ASCII, so it was pretty silly to have a Unicode transliteration pipeline for each build. The new filter has a cache *and* a fast path:

```javascript
eleventyConfig.addFilter("slugify", (str, opts) => {
  str = "" + str;
  const key = str + "\0" + (opts ? JSON.stringify(opts) : "");
  if (_slugifyCache.has(key)) return _slugifyCache.get(key);

  let result;
  if (!opts && /^[\x00-\x7F]*$/.test(str)) {
    result = str
      .replace(/&/g, " and ")
      .replace(/[\^`]/g, "")
      .toLowerCase()
      .replace(/([a-zA-Z\d]+)'([ts])(\s|$)/g, "$1$2$3")
      .replace(/[^a-z\d]+/g, "-")
      .replace(/\\/g, "")
      .replace(/-{2,}/g, "-")
      .replace(/^-|-$/g, "");
  } else {
    result = _origSlugify(str, opts);
  }

  _slugifyCache.set(key, result);
  return result;
});
```

This preserves the behaviour URLs depend on (eg. possessive-apostrophes) while Unicode strings fall back to the original implementation.

Lots of Small Memoization [](#lots-of-small-memoization)
----------

I admit, it was difficult to find any major, specific reasons for slow down, or opportunities to speed things up. Instead, I started looking at the dozens of small repeated calculations. A lot of performance work is like this, and it is a lot more annoying, since it means you actually have to know what you're doing.

I memoized date-formatting filters by their input timestamp or ISO string. I cached `readingTime` by content. I changed `totalWords` and `filterByTag` to use `WeakMap`s<sup class="footnote-ref"><a href="#fn2" id="fnref2">[2]</a></sup> keyed by the collection arrays themselves. As a result, repeated lookups for the same collection no longer repeat the same scan:

```javascript
const totalWordsCache = new WeakMap();
const filterByTagCache = new WeakMap();
```

The charts data file was also foolishly calculating per-post word counts separately for daily, weekly, monthly, yearly, tag, and reading-time statistics. Now, it calculates each post's template word count once, stores it in a `Map` and reuses it, hurray!

```javascript
const postWordCounts = new Map();

posts.forEach(post => {
  const words = post.templateContent
    .replace(/<[^>]*>/g, "")
    .split(/\s+/)
    .filter(Boolean).length;

  postWordCounts.set(post, words);
});
```

Thumbnail Metadata Needed Correctness Before Speed [](#thumbnail-metadata-needed-correctness-before-speed)
----------

I already had a disk cache for thumbnail metadata from my July post, avoiding recomputing the `eleventy-img` metadata across builds, but there was a problem with this: the cache key was based on the source path and width, instead of the contents or modification time of the source image. In other words, this meant that if I replaced an image, the cache would retain the metadata for the old version still.

Now, the cache entry stores both the file's modification time and size:

```javascript
const sourceStats = fs.statSync(fullPath);
const sourceStamp = `${sourceStats.mtimeMs}:${sourceStats.size}`;

if (cachedData.sourceStamp === sourceStamp) {
  metadata = cachedData.metadata;
}
```

In addition, I also added an in-memory cache. This allows repeated references to the same image within a build to not use the disk cache repeatedly. After populating the new cache, the thumbnail shortcode cost dropped from hundreds of milliseconds to \~50ms.

Stop Copying Unchanged Images [](#stop-copying-unchanged-images)
----------

Having a full-sized featured image for each of my posts has resulted in my `src/assets/images` directory becoming relatively huge at this point. It would make a lot of sense to start using a CDN, but I am lazy and nothing is broken or anything, so it is still fine for the time being.

But Eleventy was copying hundreds of image files on every build, even if they hadn't actually changed. That's fine for local builds, but it's needless work when generating my site on Netlify. I added a passthrough-copy filter which compares the source and destination file sizes and modification times:

```javascript
function unchangedCopyFilter(inputDir, outputDir) {
  const inputRoot = path.resolve(inputDir);
  const outputRoot = path.resolve(outputDir);
  return (relativePath) => {
    try {
      const sourcePath = path.join(inputRoot, relativePath);
      const outputPath = path.join(outputRoot, relativePath);
      const sourceStats = fs.lstatSync(sourcePath);
      if (sourceStats.isDirectory()) return true;
      const outputStats = fs.lstatSync(outputPath);
      return !(
        sourceStats.size === outputStats.size &&
        Math.abs(sourceStats.mtimeMs - outputStats.mtimeMs) < 2
      );
    } catch {
      return true;
    }
  };
}
```

Then:

```javascript
eleventyConfig.addPassthroughCopy("src/assets/images", {
  filter: unchangedCopyFilter("src/assets/images", "_site/assets/images"),
});
```

This change resulted in over 800 images being processed down to just 40.

Set Pagefind to English [](#set-pagefind-to-english)
----------

Here's an actual useful tip: if it isn't explicitly set, Pagefind search spends time detecting the language of indexed pages. Nearly all of my website is in English, except [my French posts](https://brennan.day/collections/french/), and so I added the flag:

```bash
npx pagefind --site _site --force-language en
```

As a result, Pagefind's processing time is cut in half! From 2.6–2.8 seconds down to 1.0–1.5 seconds.

Fixing Malformed HTML [](#fixing-malformed-html)
----------

While doing all this tinkering, I discovered my `dropCapFirstWord` filter would produce malformed HTML when the first word of a post was inside inline formatting, like `<strong>`.

The old output was being fixed by the later HTML parsing. Once I improved the transform pipeline, the malformed structure became visible to fix.

Making Improvements for Netlify Builds [](#making-improvements-for-netlify-builds)
----------

Local timing is only half the story. Netlify builds were far slower, averaging around **2 minutes, 30 seconds**. A recent production build looked like this:

```txt
build.command completed in 1m 34.2s
Eleventy wrote files in 88.7s
Pagefind finished in 3.3s
post-processing completed in 22.8s
```

My computer *is* faster than whatever processing power is being allocated from Netlify's servers to my site, but there were fixable issues nonetheless.

For example, Netlify already restores dependency caches like `node_modules`. In fact, the dependency cache archive was nearly **1GB**. But `.cache/`, `.eleventy-cache/`, and `_site/` are gitignored, which meant every Netlify build started without:

* Eleventy Fetch API responses
* the git timestamp cache
* thumbnail metadata
* generated thumbnail files

Builds only minutes apart were printing lines like:

```txt
Fetching status.lol data...
Successfully fetched 108 statuses
Fetched 63 guestbook entries from Netlify
```

Even though those responses were configured to cache for 24 hours, they were caching only for one build container, which made them useless.

Writing a Tiny Netlify Cache Plugin [](#writing-a-tiny-netlify-cache-plugin)
----------

Netlify build plugins have access to cache utilities, so I added `netlify/plugins/build-cache/index.js`:

```javascript
const CACHE_PATHS = [
  ".cache",
  ".eleventy-cache",
  "_site/assets/images/thumbnails",
];

module.exports = {
  async onPreBuild({ utils }) {
    await utils.cache.restore(CACHE_PATHS);
  },

  async onPostBuild({ utils }) {
    await utils.cache.save(CACHE_PATHS);
  },
};
```

And registered it in `netlify.toml`:

```toml
[[plugins]]
  package = "./netlify/plugins/build-cache"
```

There is a tradeoff, as `_site/assets/images/thumbnails` is **109MB**. Saving it will avoid a lot of repeated `sharp` image work, but it also makes the cache archive larger.

Updating Node [](#updating-node)
----------

Since I hadn't updated this in a year, Netlify was pinned to Node `20.9.0`. Node 20 is end-of-life now, and Node 24 is the active LTS line. I updated the build environment to:

```toml
NODE_VERSION = "24"
```

This should make things faster, as Netlify can use more of its defaults.

Solving the Blob Mystery From July [](#solving-the-blob-mystery-from-july)
----------

In the July post, I ended with a mystery. The Netlify logs contained:

```txt
git@gitlab.com: Permission denied (publickey).
fatal: Could not read from remote repository.
fatal: could not fetch ... from promisor remote
```

At the time I suspected Netlify's blobless clone. That suspicion turned out to be right, with one missing detail. My timestamp cache runs `git log --name-only` across the repository history. By default, Git may perform rename detection while generating those file lists. Rename detection can require comparing file contents.

In a blobless clone, some of those blobs are not local, so Git attempts to fetch them lazily from the promisor remote. On Netlify, that remote is an SSH GitLab URL which the build container cannot authenticate to. That's why there was this weird SSH failure in the middle of a build that otherwise had nothing to do with SSH. The fix:

```javascript
const readGitLog = (range = "") => execSync(
  `git log --no-renames --format="%x01%at%x01%s" --name-only ${range}`,
  { encoding: "utf8", maxBuffer: 20 * 1024 * 1024 }
);
```

`--no-renames` fixes this. I also made the timestamp cache incremental. Instead of deleting the cache when `HEAD` changes, it now checks whether the cached commit is an ancestor of the current commit, and only parses the new range:

```javascript
execSync(`git merge-base --is-ancestor ${cachedHead} ${currentHead}`);
parseGitLog(readGitLog(`${cachedHead}..${currentHead}`));
```

The Results? [](#the-results)
----------

After all of that:

|       Stage        |         Before          |     After      |
|--------------------|-------------------------|----------------|
|Full `npm run build`|         20.67s          |     \~8.0s     |
|      Eleventy      |14.83s cold / 12.32s warm|   \~4.0–4.3s   |
|      Pagefind      |          2.80s          |   \~1.0–1.3s   |
|Passthrough copying |   823 files, \~580ms    |39 files, \~18ms|

On Netlify, the first deployment with the new cache plugin was still cold. The second deployment, after the cache actually existed, was much improved:

|     Netlify Stage     |First Deploy (Cold Cache)|Second Deploy (Warm Cache)|
|-----------------------|-------------------------|--------------------------|
|    `npm run build`    |        1m 15.6s         |          13.4s           |
|       Eleventy        |         70.63s          |          8.28s           |
|       Pagefind        |          3.26s          |          3.39s           |
|      Deploy site      |          9.7s           |           5.0s           |
|Full Netlify Build step|        1m 37.3s         |          32.3s           |
|   Total deploy time   |         2m 31s          |          1m 8s           |

Eleventy went from more than a minute down to eight seconds. The build command is five times faster, and the full Netlify Build step is three times faster. Pagefind did not care about any of this and took three seconds either way.

Not bad for a personal website whose primary production workload is me writing too many words and pressing save.

Final Thoughts [](#final-thoughts)
----------

Be sure that caching is doing its job! Ensure any shortcuts or assumptions being made are validated (or invalidated).

There are still things I need to figure out. The half gigabyte of images, for example. And also how the dependency cache archive is nearly **1GB**, with thousands of packages in `node_modules`. That makes cache restore and save inherently expensive.

The benchmarks will become slower again as I write more posts and add more functionality. New filters, new data sources, new complexity. I'm sure I'll be back here in another few months with part four. I must choose to imagine I am happy 😃

---

1. Memoization is a caching technique where a function stores the result of an expensive computation the first time it runs, then returns the stored result when called again with the same input. It only helps when the same inputs repeat often; if every input is unique, you mostly only gain the overhead of maintaining a cache. [↩︎](#fnref1)

2. A `WeakMap` is like a `Map`, except its keys must be objects and JavaScript does not count those keys as strong references. If nothing else is using the collection array, the cache entry can be garbage-collected instead of hanging around forever. This is useful because I want caching by collection object and avoid a slowly growing pile of arrays. [↩︎](#fnref2)

---

>
>
> **About Brennan Kenneth Brown**
>
>
>
> Queer Métis writer, cultural critic, and web developer based in Mohkínstsis (Calgary), Treaty 7 territory. Author of nine books and counting, the founder of Berry House Studio, and of Write Club at Mount Royal University. He's also the creator of the transformative works archive fanfiction.lol, and the IndieWeb commons folk.zone. His work has been cited in Le Monde, The Register, and other publications.
>
>
>
> **Enjoy this content?** Support my work and help me create more:
>
>
>
> [Patreon](https://patreon.com/brennankbrown) | [Ko-fi](https://ko-fi.com/brennan) | [GitHub Sponsors](https://github.com/sponsors/brennanbrown)
>
>