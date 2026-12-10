+++
title = "[$] A native API for Linux configuration: varlink + systemd"
description = "At Open Source Summit Europe 2026, held in Prague, Czechia in October, Lennart Poettering gave a presentation on the varlink interprocess-communication mechanism and how systemd is using it t"
date = "2026-12-07T17:36:05Z"
url = "https://lwn.net/Articles/1107815/"
author = "jake"
text = ""
lastupdated = "2026-12-09T14:47:30.553207554Z"
seen = false
+++

At [Open Source Summit Europe](https://events.linuxfoundation.org/open-source-summit-europe/) 2026, held in Prague, Czechia in October, Lennart Poettering gave a presentation on the [varlink](https://varlink.org/) interprocess-communication mechanism and how systemd is using it to provide remote-access APIs for controlling Linux systems. Varlink is fairly minimal, unlike [D-Bus](https://en.wikipedia.org/wiki/D-Bus), which is effectively being replaced in systemd; existing D-Bus functionality is being maintained, but new features are likely to be varlink-only. Overall, he believes that more projects should be considering a move to varlink.