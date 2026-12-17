+++
title = "Valuable FreeBSD 15.2-RELEASE Updates"
description = "Official FreeBSD 15.2-RELEASE announcement have just dropped and its available – 15.2-RELEASE Release Notes here. In this article I gathered most valuable additions that FreeBSD 15.2 will introduce. Please also check these to have full overview of the case: FreeBSD 15.2-RELEASE H"
date = "2026-12-15T19:50:45Z"
url = "https://vermaden.wordpress.com/2026/12/15/valuable-freebsd-15-2-release-updates/"
author = "vermaden"
text = ""
lastupdated = "2026-12-16T13:08:47.928680228Z"
seen = false
+++

Official FreeBSD 15.2-RELEASE announcement have just dropped and its available – [15.2-RELEASE Release Notes](https://freebsd.org/releases/15.2R/relnotes/) here. In this article I gathered most valuable additions that FreeBSD 15.2 will introduce.

![](https://vermaden.wordpress.com/wp-content/uploads/2026/12/freebsd-logo.png)

Please also check these to have full overview of the case:

* [FreeBSD 15.2-RELEASE Hardware Notes](https://freebsd.org/releases/15.2R/hardware/)
* [FreeBSD 15.2-RELEASE Errata](https://freebsd.org/releases/15.2R/errata/)
* [Supported FreeBSD Platforms](https://freebsd.org/platforms/)

Now for the improvements …

Differences from 14.5-RELEASE
==========

These were gladly shared by [**des@FreeBSD.org**](https://lists.freebsd.org/archives/freebsd-stable/2026-November/004352.html) on *FreeBSD Mailing Lists*.

I will reorganize and sum them a little differently.

* Incremental builds by default because **CLEAN** now defaults to off.
* Now only **WITHOUT\_FOO** variables are supported.
* **LLVM\_BINUTILS** is on by default so we use LLVM versions of **ar(1)**/**nm(1)**/**ranlib(1)**/**strip(1)**/…
* **INIT\_ALL\_PATTERN**/**INIT\_ALL\_ZERO** merged into **INIT\_ALL** and can be set to **none** (default) or **pattern**/**zero**.
* PKGBASE graduated from *Experimental* or *Technology Preview* to production ready.
* FreeBSD no longer ships **ftpd(8)** and it was moved to FreeBSD Ports.
* Kerberos switched from outdated Heimdal to recent MIT implementation.
* Better hardware support for WiFi and GPUs.

Differences from 15.1-RELEASE
==========

* New *Base System* PKGBASE way is no longer treated as *Experimental* or *Technology Preview*.
* Its also now possible to cross build PKGBASE packages on Linux and macOS hosts.
* You can use my dedicated [**pkgbase(8)**](https://github.com/vermaden/pkgbase/) tool for easy updates/upgrades.
* OpenZFS upgraded to [2.4.4](https://github.com/openzfs/zfs/releases#release-zfs-2.4.4) version.
* Multiple improvements in AWS cloud regarding EC2 instances.
* New security knob can block unprivileged access to **kenv(1)** kernel environment.
* The [**mac\_do(4)**](https://man.freebsd.org/mac_do/4) allows configurable executable paths via **security.mac.do.exec\_paths** knob.
* Enable **-fstack-protector-strong** by default.
* The 82576/I350 VF NICs will change from **igb[0-9]** to **igbv[0-9]** – update **rc.conf(5)** configs.
* New [**aq(4)**](https://man.freebsd.org/aq/4) driver for Marvell/Aquantia AQtion added.
* New [**rge(4)**](https://man.freebsd.org/rge/4) driver ported from OpenBSD for Realtek RTL8125/RTL8126/RTL8127 NICs.
* The **net/realtek-rge-kmod** port has been imported into *Base System*.
* New [**ntsync(4)**](https://man.freebsd.org/ntsync/4) driver added for Windows NT sync for Wine/Proton.
* Numerous SR-IOV improvements for [**igb(4)**](https://man.freebsd.org/igb/4)/[**igbv(4)**](https://man.freebsd.org/igbv/4)/[**ixgbe(4)**](https://man.freebsd.org/ixgbe/4)/[**ixl(4)**](https://man.freebsd.org/ixl/4) NIC drivers.
* The [**ifconfig(8)**](https://man.freebsd.org/ifconfig/8) with **-v** now reports SR-IOV virtual function status.
* Multiple improvements to [**ufshci(4)**](https://man.freebsd.org/ufshci/4) along with **sysutils/ufs-utils** port.
* Multiple [**loader(8)**](https://man.freebsd.org/loader/8) improvements along with **be-list**/**be-switch** commands.
* Post quantum hybrid ML-DSA-44/Ed25519 SSH host keys are now automatically created.
* Multiple laptop/desktop improvements including WiFi and suspend/resume fixes.
* FreeBSD now uses LLVM **ld.lld(1)** linker instead of GNU **ld(1)** linker.
* FreeBSD *“The Power to Serve”* motto was added again to [**https://freebsd.org/**](https://freebsd.org/) website.

Sponsors
==========

This section covers companies that sponsored FreeBSD work.

Below is scripted extraction of these sponsors for the 15.2-RELEASE.

![](https://vermaden.wordpress.com/wp-content/uploads/2026/12/sponsored.15.2.png)

As usual *FreeBSD Foundation* is the king here.

EOF