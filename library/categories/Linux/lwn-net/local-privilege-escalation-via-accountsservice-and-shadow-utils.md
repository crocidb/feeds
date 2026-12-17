+++
title = "Local privilege escalation via AccountsService and shadow-utils"
description = "Alejandro Colomar has announced a local-privilege escalation (LPE) vulnerability in shadow-utils when used with the [AccountsService](https://wiki.freedesktop.or"
date = "2026-12-15T14:56:23Z"
url = "https://lwn.net/Articles/1114185/"
author = "jzb"
text = ""
lastupdated = "2026-12-16T13:08:49.192015370Z"
seen = false
+++

Alejandro Colomar has [announced](https://lists.sr.ht/~hallyn/shadow/<ayEjuFdYT7j0_IQ_@devuan>) a local-privilege escalation (LPE) vulnerability in [shadow-utils](https://github.com/shadow-maint/shadow#shadow-utils) when used with the [AccountsService](https://wiki.freedesktop.org/Software/AccountsService/) D-Bus service.

>
>
> I've released publicly shadow-utils versions: 4.20.5, 4.19.5, 4.18.1, 4.17.5, 4.16.1, 4.15.4, 4.14.9, and 4.13.1. Upgrade immediately if you're using AccountsService (quite likely, these days), and consider upgrading soon if you're not.
>
>
>
> The bug that enables this LPE is decades old, so you can assume your version of shadow-utils is vulnerable.
>
>