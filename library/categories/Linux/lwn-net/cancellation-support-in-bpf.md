+++
title = "[$] Cancellation support in BPF"
description = ' BPF programs can exit abnormally for many reasons: a loop that runs too long, a recursive function that uses too much stack, or an explicit call to bpf\_throw(). Until now, those eventualities have all been implemented in different ways. Now, '
date = "2026-12-15T14:50:44Z"
url = "https://lwn.net/Articles/1112695/"
author = "daroc"
text = ""
lastupdated = "2026-12-16T13:08:49.193406249Z"
seen = false
+++

 BPF programs can exit abnormally for many reasons: a loop that runs too long, a recursive function that uses too much stack, or an explicit call to [bpf\_throw()](https://lwn.net/Articles/938435/). Until now, those eventualities have all been implemented in different ways. Now, Kumar Kartikeya Dwivedi has shared [ a patch set](https://lwn.net/ml/all/cover.1796099737.git.memxor@gmail.com/) that implements a uniform way for BPF programs to be canceled mid-execution. This mechanism includes a way for the kernel to automatically release resources held by BPF programs, opening the possibility of such programs being canceled in more circumstances than is currently possible, but also introduces a security restriction on how such programs can be loaded.