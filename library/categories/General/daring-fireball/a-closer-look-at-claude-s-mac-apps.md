+++
title = "A Closer Look at Claude’s Mac ‘Apps’"
description = "Federico Viticci, writing at MacStories:Now, the way Anthropic made this happen can be debated, but I think the system is based on some clever engineering and savvy lock-in strategy. First, for these apps to work, you need the main Claude app to be installed and logged in wit"
date = "2026-11-30T22:29:19Z"
url = "https://www.macstories.net/stories/a-closer-look-at-claudes-mac-apps/"
author = "John Gruber"
text = ""
lastupdated = "2026-12-01T09:04:08.462818516Z"
seen = false
+++

Federico Viticci, writing at MacStories:

>
>
> Now, the way Anthropic made this happen can be debated, but I think the system is based on some clever engineering and savvy lock-in strategy. First, for these apps to work, you need the main Claude app to be installed and logged in with your account. These apps require the main Claude process to be running because every action they perform is actually handled by the Claude app behind the scenes, including permissions such as Full Disk Access. [...]
>
>
>
> Crucially, these are *not* native apps created with Swift or SwiftUI: they’re HTML apps, wrapped inside an Electron shim, which is entirely managed by Claude’s Chromium process for Electron. It’s somewhat reminiscent of Raycast’s [Glaze](https://www.glaze.app/) product, which uses Vite/React web apps, rendered inside Apple’s [WKWebView](https://developer.apple.com/documentation/webkit/wkwebview), wrapped in a custom Swift shell. (Glaze also added the ability to [integrate native Swift modules](https://www.glaze.app/changelog/0-13-0-0) into their apps; I expect Anthropic to add this too.) [...]
>
>
>
> Liquid Glass is faked with CSS (incredible), everything is designed in HTML (not a surprise, given how much Claude *loves* [pretty HTML artifacts](https://simonwillison.net/2026/May/8/unreasonable-effectiveness-of-html/)), and all code routes through Electron via the main Claude app.
>
>

I don’t mind the fact that they’re shims that depend on the full Claude app being installed and running. What I don’t like is faking the look of native apps. If they want these apps to look native, they should generate small native Mac apps. If they want to generate small web apps, they should look like web apps, like Claude itself. Be honest.

Anyway, the whole thing is a splendid write-up from Viticci. I was very curious about this feature when it dropped last week, and this one article pretty much answered all of my questions about it.

[ ★ ](https://daringfireball.net/linked/2026/11/30/a-closer-look-at-claudes-mac-apps)