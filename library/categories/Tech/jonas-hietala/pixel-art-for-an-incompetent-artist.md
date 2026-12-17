+++
title = "Pixel art for an incompetent artist"
description = " Prototypes of a Martian tycoon game. To the left is what I had, to the right after a big pixel art conversion.I started programming because I, naturally, wanted to make games. While I made a few experimental prototypes I never f"
date = "2026-12-14T13:53:05Z"
url = "http://jonashietala.se/blog/2026/12/14/pixel_art_for_an_incompetent_artist/index.html"
author = "Jonas Hietala"
text = ""
lastupdated = "2026-12-16T13:08:52.108359368Z"
seen = false
+++

![](/widgets/mars/slider.html) Prototypes of a Martian tycoon game. To the left is what I had, to the right after a big pixel art conversion.

I started programming because I, naturally, wanted to [make games](/blog/tags/games/). While I made a few experimental prototypes I never fully explored my big [RTS](/blog/2010/01/18/my_dream_game_the_rts/) or [Tycoon dreams](/blog/2011/01/05/my_dream_game_the_tycoon/), or even my smaller ones to be honest.

A big reason for that is my really poor artistic skills; it was really hard to make a game that looked decent.

>
>
> Oh god… I suck at making art. Let’s just leave it at that.
>
>
>
> [Postmortem: Sat-E](/blog/2011/12/28/postmortem_sat-e/), 2011
>
>

I tried to learn how to make pixel art but it was *really* hard and I gave up pretty quickly. Mad respect for all the skilled artists out there.

<img loading="lazy" decoding="async" width="400" height="400" alt="" src="/images/games/koncept_4x.png"> Concept art [from 2011](/blog/2011/04/28/making_a_game_again/).

I’ve long since come to terms with the fact that unless I won the lottery and could hire an entire team, I’d never be able to fulfill my old game developer dreams.

While I haven’t won the lottery and I still can’t draw worth a damn, I may no longer need to.

>
>
> In this world there are only two tragedies. One is not getting what one wants, and the other is getting it.
>
>
>
> Oscar Wilde, *Lady Windermere’s Fan*
>
>

[What changed?](#What-changed)
----------

I, like many, have developed an aversion towards AI-generated imagery and if I feel like an article uses AI I often lose motivation and abandon it. At first glance it may seem good but I tend to get a weird feeling for some reason.

It’s hard to avoid filling this kind of post with AI-generated imagery but the text is written by hand.

So I was skeptical when I stumbled upon the post [How to Make Real Pixel Art Games with AI](https://mopan.ai/blog/how-to-make-real-pixel-art-games-with-ai) via [Hacker News](https://news.ycombinator.com/item?id=50849320). Admittedly, I haven’t been following the progress of image creation that closely, but the things I’ve seen and tried myself have been a mixed bag. An image might be 90% great but then there’s weird artifacts that make the overall impression quite poor (the [“after” image](#before-after) doesn’t look that great if you look closely).

Still, it would be pretty cool if it were possible to generate something good enough, so I was willing to give it a chance.

I sent this to Claude Opus 5.5 just to see what might happen:

>
>
> I want you to audit this post [https://mopan.ai/blog/how-to-make-real-pixel-art-games-with-ai](https://mopan.ai/blog/how-to-make-real-pixel-art-games-with-ai)
>
>
>
> I want to have the whole game in pixel art. Everything should be generated, and I want much more variation. It should feel like the simcity of old, but in a modern variant and more dynamic.
>
>
>
> Let’s [grill](https://www.aihero.dev/my-grill-me-skill-has-gone-viral) on how we can encode and accomplish this. I want tons of screenshots and images.
>
>

And honestly, after a bit of back and forth, it looks pretty cool. If I could make something even remotely close to this myself then I would be ecstatic:

<img loading="lazy" decoding="async" width="820" height="520" alt="" src="/images/mars/town-day.png"> An image Claude made for me.

[Buildings as geometry](#Buildings-as-geometry)
----------

The key insight is from [Emberwick](https://xikhar.github.io/emberwick-demo/) (linked by the post), which apparently is entirely drawn by code. So each building is described by its geometry and then some processing magic turns it into pixel art.

To give you an idea of what it might look like, here’s a small snippet of code that produces a multi-story building:

```
function terraces(home)
    local x, y, z = 24, 24, 0

    for step = 1, home.steps do
        z = block(-24, -24, x, y, z, 2, home.wall)
        greenhouse({ -23, y - 4, z }, { x - 2, y - 4, z }, 2.5)
        greenhouse({ x - 4, -23, z }, { x - 4, y - 6, z }, 2.5)

        x = x - home.setback
        y = y - home.setback
    end
    tank(-18, -18, z, 3, 7, "water")
end

```

![](/widgets/mars/terraces.html) Variations are easy to generate when structured this way in code.

I like this approach as it introduces determinism and it allows me to create buildings (or more realistically make tweaks), something near impossible if the LLM had generated pixel art directly.

You might say I’m cheating when I’m calling functions such as `greenhouse()` but those are just helper functions that wrap low-level functions like `box()` that are defined in Rust:

<details class="details"><summary>Code</summary>

```
function windows(x0, y0, x1, y1, z, floors)
    for floor = 0, floors - 1 do
        local low = z + floor * 6 + 2
        for x = x0 + 2, x1 - 3, 4 do
            box({ x, y0, low }, { x + 2, y1, low + 3 }, "window")
        end
        for y = y0 + 2, y1 - 3, 4 do
            box({ x0, y, low }, { x1, y + 2, low + 3 }, "window")
        end
    end
end

function block(x0, y0, x1, y1, z, floors, wall, roof)
    local top = z + floors * 6
    box({ x0, y0, z }, { x1, y1, top }, wall)
    box({ x0, y0, top }, { x1, y1, top + 2 }, "trim")
    box({ x0 + 1, y0 + 1, top + 1 }, { x1 - 1, y1 - 1, top + 2 }, roof or "stone")
    windows(x0, y0, x1, y1, z, floors)
    return top + 1
end

function dish(x, y, z)
    tube({ x, y, z }, { x, y, z + 4 }, 0.6, 0.6, "steel")
    ball({ x, y, z + 5 }, 2.4, "trim")
end

function tank(x, y, z, r, h, color)
    tube({ x, y, z }, { x, y, z + h }, r, r, color)
    tube({ x, y, z + h / 2 }, { x, y, z + h / 2 + 1 }, r + 0.6, r + 0.6, "trim")
end

function greenhouse(a, b, r)
    local long = max(b[1] - a[1], b[2] - a[2])
    local dx, dy = (b[1] - a[1]) / long, (b[2] - a[2]) / long

    tube(a, b, r, r, "leaf")
    for i = 0, long - 1, 4 do
        local x, y = a[1] + dx * i, a[2] + dy * i
        tube({ x, y, a[3] }, { x + dx, y + dy, a[3] }, r + 0.5, r + 0.5, "trim")
    end
    tube({ a[1], a[2], a[3] + r }, { b[1], b[2], b[3] + r }, 0.8, 0.8, "glass")
end

```

</details>

Here are two other examples that Claude gave me:

<img class="wide-bleed" loading="lazy" decoding="async" width="1600" height="420" alt="" src="/images/mars/geometry/courtyard.png"> <details class="details"><summary>Code</summary>

```
function courtyard(home)
    local floors = 2 + home.level
    local wall = home.pick { "brick", "sand", "rose" }

    block(-23, -23, 23, -11, 0, floors, wall)
    block(-23, -11, -11, 23, 0, floors, wall)
    block(11, -11, 23, 23, 0, floors - 1, wall)
    block(-11, 13, 11, 23, 0, 1, wall, "wheat")

    box({ -11, -11, 0 }, { 11, 13, 1 }, "stone")
    greenhouse({ -5, -9, 1 }, { -5, 11, 1 }, 5)
    greenhouse({ 6, -9, 1 }, { 6, 11, 1 }, home.random(3, 5))

    dish(-17, 5, floors * 6 + 1)
    tank(17, 4, floors * 6 - 5, 3, 6, "water")
end

```

</details> <img class="wide-bleed" loading="lazy" decoding="async" width="1600" height="402" alt="" src="/images/mars/geometry/shop.png"> <details class="details"><summary>Code</summary>

```
function shop(home)
    local color = home.pick { "goods", "parts", "food" }
    local top = block(-18, -16, 18, 12, 6, 2, "wheat")
    box({ -18, -16, 0 }, { 18, 12, 7 }, "coal")
    box({ -16, 11, 1 }, { 12, 12, 6 }, "lamp")

    for x = -18, 16, 4 do
        slab({ { x, 12 }, { x + 2, 12 }, { x + 2, 18 }, { x, 18 } }, 6, 9, color,
            { { x, 12 }, { x + 2, 12 }, { x + 2, 13 }, { x, 13 } })
        slab({ { x + 2, 12 }, { x + 4, 12 }, { x + 4, 18 }, { x + 2, 18 } }, 6, 9, "trim",
            { { x + 2, 12 }, { x + 4, 12 }, { x + 4, 13 }, { x + 2, 13 } })
    end
    tank(12, -9, top, 3, 5, "water")
    dish(4, -11, top)
    box({ -10, -12, top }, { -2, -5, top + 3 }, "steel")

    box({ -12, 8, top }, { -11, 9, top + 5 }, "steel")
    box({ 11, 8, top }, { 12, 9, top + 5 }, "steel")
    box({ -14, 8, top + 4 }, { 14, 10, top + 11 }, color)
    for x = -12, 10, 5 do
        box({ x, 10, top + 6 }, { x + 3, 11, top + 9 }, "neon")
    end
end

```

</details>

[From geometry to pixel art](#From-geometry-to-pixel-art)
----------

<img class="wide-bleed" loading="lazy" decoding="async" width="1000" height="840" alt="" src="/images/mars/how/courtyard_cut.png"> The nine stages of turning raw geometry to pixel art.

I was curious about how Claude made this and it appears the process uses nine steps:

1. **Geometry**

   <img width="336" height="252" loading="lazy" decoding="async" alt="" src="/images/mars/how/shop_1_shapes.png">
2. **Voxelization**

   <img width="336" height="252" loading="lazy" decoding="async" alt="" src="/images/mars/how/shop_2_blocks.png">
3. **Identify pixels**

   <img width="336" height="252" loading="lazy" decoding="async" alt="" src="/images/mars/how/shop_3_material.png">
4. **Identify the surface direction**

   <img width="336" height="252" loading="lazy" decoding="async" alt="" src="/images/mars/how/shop_4_direction.png">
5. **Light**

   <img width="336" height="252" loading="lazy" decoding="async" alt="" src="/images/mars/how/shop_5_light.png">
6. **Shadow**

   <img width="336" height="252" loading="lazy" decoding="async" alt="" src="/images/mars/how/shop_6_shadow.png">
7. **Edges**

   <img width="336" height="252" loading="lazy" decoding="async" alt="" src="/images/mars/how/shop_7_edges.png">
8. **Round to six steps**

   <img width="336" height="252" loading="lazy" decoding="async" alt="" src="/images/mars/how/shop_8_six_steps.png">
9. **Add color**

   <img width="336" height="252" loading="lazy" decoding="async" alt="" src="/images/mars/how/shop_9_colour.png">

Maybe this is a standard technique and you can probably find good explanations for it online. I don’t think it’s that helpful to regurgitate Claude’s explanation to you when I struggle to understand it myself. Laid out like this I can sort of see the process, but I would never have been able to come up with it myself.

Zooming in shows the big steps a little clearer:

<img class="ultra-bleed" loading="lazy" decoding="async" width="1042" height="224" alt="" src="/images/mars/how/shop_zoom.png"> Geometry, voxels, pixels, and the end state with lighting and edges.

To see the difference from start to finish, here’s a slider showing the buildings we [generated before](#Buildings-as-geometry) and their pixelated versions:

![](/widgets/mars/split.html) From simple geometry to pixel art.

It’s easy to add more detail to the buildings. I’ve tried to keep them as simple examples.

[Making it come alive](#Making-it-come-alive)
----------

<img class="ultra-bleed" loading="lazy" decoding="async" width="1290" height="400" alt="" src="/images/mars/effects/remembers_height_direction.png"> Heightmap and surface direction of each pixel.

Generating pixel art from geometry is cool but I couldn’t help but wonder, if we generate it dynamically, couldn’t the scenes themselves be more dynamic?

Here’s some smoke for example:

 (function () { if (window.\_\_videoPlayer) return; window.\_\_videoPlayer = 1; function sync(v) { var p = v.closest(".video-player"); if (!p) return; p.classList.toggle("is-paused", v.paused); var b = p.querySelector(".hit"); if (b) b.setAttribute("aria-pressed", String(!v.paused)); } document.addEventListener("click", function (e) { var b = e.target.closest && e.target.closest(".video-player .hit"); if (!b) return; var v = b.parentElement.querySelector("video"); if (v) { if (v.paused) { v.play(); } else { v.pause(); } } }); document.addEventListener("play", function (e) { if (e.target.tagName === "VIDEO") sync(e.target); }, true); document.addEventListener("pause", function (e) { if (e.target.tagName === "VIDEO") sync(e.target); }, true); function initAll() { var l = document.querySelectorAll(".video-player video"); for (var i = 0; i \< l.length; i++) sync(l[i]); } if (document.readyState === "loading") { document.addEventListener("DOMContentLoaded", initAll); } else { initAll(); } })(); Smoke from a workshop.

Or a drone with a lamp that circles around a building:

 (function () { if (window.\_\_videoPlayer) return; window.\_\_videoPlayer = 1; function sync(v) { var p = v.closest(".video-player"); if (!p) return; p.classList.toggle("is-paused", v.paused); var b = p.querySelector(".hit"); if (b) b.setAttribute("aria-pressed", String(!v.paused)); } document.addEventListener("click", function (e) { var b = e.target.closest && e.target.closest(".video-player .hit"); if (!b) return; var v = b.parentElement.querySelector("video"); if (v) { if (v.paused) { v.play(); } else { v.pause(); } } }); document.addEventListener("play", function (e) { if (e.target.tagName === "VIDEO") sync(e.target); }, true); document.addEventListener("pause", function (e) { if (e.target.tagName === "VIDEO") sync(e.target); }, true); function initAll() { var l = document.querySelectorAll(".video-player video"); for (var i = 0; i \< l.length; i++) sync(l[i]); } if (document.readyState === "loading") { document.addEventListener("DOMContentLoaded", initAll); } else { initAll(); } })(); A light source moving around the city.

The setting here is supposed to be on Mars, so why not try to simulate a dust storm?

 (function () { if (window.\_\_videoPlayer) return; window.\_\_videoPlayer = 1; function sync(v) { var p = v.closest(".video-player"); if (!p) return; p.classList.toggle("is-paused", v.paused); var b = p.querySelector(".hit"); if (b) b.setAttribute("aria-pressed", String(!v.paused)); } document.addEventListener("click", function (e) { var b = e.target.closest && e.target.closest(".video-player .hit"); if (!b) return; var v = b.parentElement.querySelector("video"); if (v) { if (v.paused) { v.play(); } else { v.pause(); } } }); document.addEventListener("play", function (e) { if (e.target.tagName === "VIDEO") sync(e.target); }, true); document.addEventListener("pause", function (e) { if (e.target.tagName === "VIDEO") sync(e.target); }, true); function initAll() { var l = document.querySelectorAll(".video-player video"); for (var i = 0; i \< l.length; i++) sync(l[i]); } if (document.readyState === "loading") { document.addEventListener("DOMContentLoaded", initAll); } else { initAll(); } })(); A Martian storm, leaving behind dust as it passes.

I asked Claude to look for prior art on how to simulate the leftover sand in a realistic manner. After about 5 minutes it had [located a model of how wind lays sand around buildings on a beach](https://www.sciencedirect.com/science/article/pii/S1875963722000702) and implemented it in the prototype.

<img class="wide-bleed" loading="lazy" decoding="async" width="960" height="600" alt="" src="/images/mars/effects/storm_sand.png"> The storm leaves behind sand in a hopefully realistic manner.

With some imagination there are plenty of ways to make the scene come alive.

![](/widgets/mars/growing-town.html)

[The future is now](#The-future-is-now)
----------

Many people (and many gamers in particular) hate how AI is flooding the internet with low-effort slop, and I get it.

I’d rather play a game with hand-crafted pixel art that a talented artist has spent years fine-tuning to get it *just* right, than a game from a clueless person like myself who prompted Claude for (checks notes) a weekend and was so proud of himself he had to write a damn blog post about it.

But on the other hand I’ve just realized that the biggest roadblock to me being able to create *my own* games that I’ve dreamt about for years might have just evaporated. No, the pixel art I’ve shown here is far from perfect but it’s **good enough** for me and suddenly my gamedev dreams might be plausible. And that makes me very excited.

[Some other interesting pictures](#Some-other-interesting-pictures)
----------

[<img class="span-cols" loading="lazy" decoding="async" width="1040" height="700" alt="" src="/images/mars/landmarks.png">](/images/mars/landmarks.png) [<img class="span-rows keep-end" loading="lazy" decoding="async" width="640" height="636" alt="" src="/images/mars/odd-buildings.png">](/images/mars/odd-buildings.png) [<img loading="lazy" decoding="async" width="760" height="460" alt="" src="/images/mars/straight-streets.png">](/images/mars/straight-streets.png) [<img class="span-cols" loading="lazy" decoding="async" width="960" height="640" alt="" src="/images/mars/giants-night.png">](/images/mars/giants-night.png) [<img width="560" loading="lazy" decoding="async" alt="" src="/images/mars/aurora.png">](/images/mars/aurora.png) [<img width="480" loading="lazy" decoding="async" alt="" src="/images/mars/lantern-street.png">](/images/mars/lantern-street.png)