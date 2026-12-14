+++
title = "A critical Home Assistant bug"
description = "Home Assistant 2026.12.2 has been released with a fix for a bug in the orjson module tha"
date = "2026-12-11T14:45:49Z"
url = "https://lwn.net/Articles/1113166/"
author = "corbet"
text = ""
lastupdated = "2026-12-13T17:22:36.143267603Z"
seen = false
+++

[Home Assistant 2026.12.2](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) has been released with a fix for [a bug in the orjson module](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/) that could allow a remote attacker to bypass authentication and access a system. Remote access through Nabu Casa has been disabled for all unpatched systems, but can be re-enabled temporarily if needed.

 Note that an update does *not* appear to be available for sites that were installed with the [deprecated](https://lwn.net/Articles/1022252/) "core" or "supervised" methods.