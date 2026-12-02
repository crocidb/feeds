+++
title = "Final 5.x stable kernels"
description = "Greg Kroah-Hartman has announced the release of the 5.15.227 and 5.10.276 kernels. These are the last releases for the 5.15.x and 5.10.x series, they are now at their end of life. Users are advised to move "
date = "2026-12-01T13:25:49Z"
url = "https://lwn.net/Articles/1110634/"
author = "jzb"
text = ""
lastupdated = "2026-12-01T14:13:57.201106550Z"
seen = false
+++

Greg Kroah-Hartman has announced the release of the [5.15.227](https://lwn.net/Articles/1110635/) and [5.10.276](https://lwn.net/Articles/1110636/) kernels. These are the last releases for the 5.15.x and 5.10.x series, they are now at their end of life. Users are advised to move to a newer kernel series.

 In fact, they are [strongly advised](https://git.kernel.org/pub/scm/docs/kernel/website.git/commit/?id=88ab2aae5c0a747cc7cc5277466a24a99368e3d1) to do so:

>  For some "proof" for why no one should be using these trees anymore, as of this moment in time, the last 5.15.y and 5.10.y kernel releases still have the following numbers of unfixed CVEs in their tree:
> >  Total Vulnerable CVEs in 5.10.276 : 2366  
> >  Total Vulnerable CVEs in 5.15.227 : 2264
>
>  that number will only just increase now over time.