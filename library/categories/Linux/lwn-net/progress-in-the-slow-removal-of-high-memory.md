+++
title = "[$] Progress in the slow removal of high memory"
description = "The Linux kernel has evolved considerably over the years, a process that often requires moving beyond core architectural decisions that no longer make sense. Doing so can take a long time; the removal of the big kernel lock required a focused e"
date = "2026-12-10T15:17:05Z"
url = "https://lwn.net/Articles/1111617/"
author = "corbet"
text = ""
lastupdated = "2026-12-13T17:22:36.147103536Z"
seen = false
+++

The Linux kernel has evolved considerably over the years, a process that often requires moving beyond core architectural decisions that no longer make sense. Doing so can take a long time; the [removal of the big kernel lock](https://lwn.net/Articles/424657/) required a focused effort over many years. The high-memory abstraction is another aspect of the kernel's design that reflects an earlier era; on current systems, it adds considerable complexity without bringing any benefits. Removing high memory will be a multi-year task, but it would appear that the pace of this work is about to pick up somewhat.