+++
title = "It is easy to make regular expressions blow up in Node.js"
description = """<img width="150" height="150" src="https://lemire.me/blog/wp-content/uploads/2026/12/noderegex-cover-150x150.jpg" class="webfeedsFeaturedVisual wp-post-image" alt="" style="display: block; margin-bottom: 5px; clear:both;max-width: 100%;" decoding="async"/^(a+)+$/.test('a'.repeat"""
date = "2026-12-16T03:45:11Z"
url = "https://lemire.me/blog/2026/12/16/each-extra-a-doubles-the-time-of-this-regular-expression/"
author = "Daniel Lemire"
text = ""
lastupdated = "2026-12-16T13:08:51.582368267Z"
seen = false
+++

<img width="150" height="150" src="https://lemire.me/blog/wp-content/uploads/2026/12/noderegex-cover-150x150.jpg" class="webfeedsFeaturedVisual wp-post-image" alt="" style="display: block; margin-bottom: 5px; clear:both;max-width: 100%;" decoding="async">

```
/^(a+)+$/.test('a'.repeat(30) + 'b');

```

 I timed it on an Apple M4 Max in Node.js 25.9.0 (V8 14.1.146). It takes 4.7 seconds.

Let me vary the length. Call the number of `a`‘s `k`.

```
/^(a+)+$/.test('a'.repeat(k) + 'b');

```

I get…

| k |milliseconds|
|---|------------|
|20 |    4.48    |
|21 |    9.35    |
|22 |    18.3    |
|23 |    36.0    |
|24 |    71.6    |
|25 |    145     |
|26 |    289     |
|27 |    580     |
|28 |   1,172    |
|29 |   2,346    |
|30 |   4,715    |

![From 25 a's to 30, milliseconds to reject the string. Each bar is twice the bar above it.](https://lemire.me/blog/wp-content/uploads/2026/12/noderegex-times.webp)

[My source code is available](https://github.com/lemire/Code-used-on-Daniel-Lemire-s-blog/tree/master/2026/12/noderegex).