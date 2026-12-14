+++
title = "SoundSource 6.3 and the New MacOS 27.3 App Permission Warnings"
description = "Paul Kafasis, at the Rogue Amoeba blog:Apple isn’t wrong to suggest users should be cautious when granting powerful permissions. But as the company has increasingly locked MacOS down, it has failed to provide alternate methods for legitimate applications to offer functionalit"
date = "2026-12-12T19:18:41Z"
url = "https://weblog.rogueamoeba.com/2026/12/09/soundsource-6-3-and-new-macos-permissions/"
author = "John Gruber"
text = ""
lastupdated = "2026-12-13T17:22:35.211112411Z"
seen = false
+++

Paul Kafasis, at the Rogue Amoeba blog:

>
>
> Apple isn’t wrong to suggest users should be cautious when granting powerful permissions. But as the company has increasingly locked MacOS down, it has failed to provide alternate methods for legitimate applications to offer functionality users want. [...]
>
>
>
> Our users will benefit from updates we’ve made in SoundSource 6.3, particularly when it comes to Super Volume Keys. But there’s a downside: we had to drop everything to accommodate Apple’s sudden revisions. Churn like this has a real, if invisible, cost. Time that could have gone toward new features was instead spent reimplementing existing ones and helping users through a clumsy process just to get things working.
>
>
>
> Some degree of churn is inherent in software development, but this recent spate was terribly inefficient. A permissions overhaul of this scale seems far better suited to a major release like MacOS 28, rather than to a point release squeezed in at the end of the year. That would have provided developers with more than just a few short weeks to adapt our apps. It also would have given Apple more time to polish things.
>
>

Rogue Amoeba came up with several clever changes and adaptations to make this easier for their users when MacOS 27.3 ships next week. But it was obviously a *lot* of work for Rogue Amoeba to accomplish in a very short amount of time — effectively just one month from 27.3 beta 2 until 27.3 ships next week. I can see Apple’s argument that this is too important to wait for MacOS 28 (which won’t ship until next September), but I can’t see how it’s so urgent that it needed to ship in 27.3, after just one month of testing.

As I suggested earlier in the week when I [explained the confusing menu bar Live Activity indicator](https://daringfireball.net/2026/12/macos_27-3_live_activity_protection_override) for these apps that make use of these permissions, this all feels more appropriate for, say, 27.4 — which, based on Apple’s OS update cadence in recent years, will [probably](https://www.macrumors.com/2026/03/24/macos-tahoe-26-4-now-available/) [ship](https://www.macrumors.com/2025/03/31/apple-releases-macos-sequoia-15-4/) at the end of March. That would have made a big difference for third-party Mac developers who need to adapt their utilities — and documentation — to these changes, and would have given Apple more time to fine-tune the UI in MacOS 27 itself. (Some of the language in the UI needs a thorough copy-editing pass for clarity.)

[ ★ ](https://daringfireball.net/linked/2026/12/12/soundsource-6-3-macos-27-permission-warnings)