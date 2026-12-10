+++
title = "[$] Debian APT may obsolete some repository configurations in 2027"
description = "A critical security flaw (CVE-2026-109518) was recently discovered in Debian's Advanced Package Tool (APT) that could have allowed the installation of an attacker-controlle"
date = "2026-12-08T15:00:11Z"
url = "https://lwn.net/Articles/1108845/"
author = "jzb"
text = ""
lastupdated = "2026-12-09T14:47:30.549191500Z"
seen = false
+++

A [critical security flaw](https://security-tracker.debian.org/tracker/CVE-2026-109518) (CVE-2026-109518) was recently discovered in Debian's [Advanced Package Tool](https://salsa.debian.org/apt-team/apt#apt) (APT) that could have allowed the installation of an attacker-controlled package, resulting in remote-code execution. While that was [quickly patched](https://lwn.net/Articles/1105225/), the vulnerability has prompted APT maintainer, Julian Andres Klode, to start removing some of APT's support for "
> legacy repository formats

". He has [sent a notice](https://lwn.net/ml/all/av7_w0YhAlMjzbjL@jak-t14-g3/) to Debian's announcement list for developers stating that, beginning in 2027, support for some legacy formats may be removed from stable versions of Debian. As a result, Debian users—and owners of Debian package repositories—may need to make some changes to ensure that updates go smoothly.