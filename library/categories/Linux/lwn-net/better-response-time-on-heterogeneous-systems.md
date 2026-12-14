+++
title = "[$] Better response time on heterogeneous systems"
description = "The Linux CPU scheduler is the result of the work of developers over decades, always trying to ensure that the right processes receive the CPU time they need without delay. The rotating staircase deadline scheduler attempt by Con Kolivas, the ["
date = "2026-12-11T15:04:35Z"
url = "https://lwn.net/Articles/1112689/"
author = "corbet"
text = ""
lastupdated = "2026-12-13T17:22:36.142028004Z"
seen = false
+++

The Linux CPU scheduler is the result of the work of developers over decades, always trying to ensure that the right processes receive the CPU time they need without delay. The [rotating staircase deadline scheduler](https://lwn.net/Articles/224865/) attempt by Con Kolivas, the [completely fair scheduler](https://lwn.net/Articles/230574/), the [EEVDF scheduler](https://lwn.net/Articles/925371/), and the [extensible scheduler class](https://lwn.net/Articles/922405/) all have focus on picking the correct task to run. But *how* a task runs is also important for responsiveness, especially on today's complex CPUs. [This series from Qais Yousef](https://lwn.net/ml/all/20261126051429.14091-1-qyousef@layalina.io) is aimed at ensuring that latency-sensitive tasks not only run quickly, but that they run on the correct CPU, operating at the right frequency as well.