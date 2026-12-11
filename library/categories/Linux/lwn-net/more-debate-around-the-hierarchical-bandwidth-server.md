+++
title = "[$] More debate around the hierarchical bandwidth server"
description = " The Linux kernel has supported realtime process scheduling since 1995, but it has not been easy to configure realtime processes correctly. The existing settings, while functional, make it possible to destabilize a system and add undue complexity to the scheduler code. The [ hier"
date = "2026-12-09T14:53:50Z"
url = "https://lwn.net/Articles/1110599/"
author = "daroc"
text = ""
lastupdated = "2026-12-10T14:40:57.809217254Z"
seen = false
+++

 The Linux kernel has supported realtime process scheduling since 1995, but it has not been easy to configure realtime processes correctly. The existing settings, while functional, make it possible to destabilize a system and add undue complexity to the scheduler code. The [ hierarchical constant bandwidth server](https://lwn.net/Articles/1024757/) is designed to address that problem. The patch series was posted by Yuri Andriaccio, although it contains work from Luca Abeni as well, and is now in its [ seventh revision](https://lwn.net/ml/all/20261109163616.195264-1-yurand2000@gmail.com/). It has prompted a lengthy discussion about what the user-visible interface for the bandwidth server should look like. There is a tradeoff to make between precise control and intuitive clarity; the scheduling developers seem to have decided on the former.