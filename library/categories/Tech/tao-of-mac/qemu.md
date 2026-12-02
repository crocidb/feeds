+++
title = "QEMU"
description = "QEMU is a full system emulator that evolved into a foray into the space of hardware virtualization on Intel machines.[Resources](/space"
date = "2006-09-11T22:23:47Z"
url = "https://taoofmac.com/space/emulation/qemu?utm_content=atom"
author = "Rui Carmo"
text = ""
lastupdated = "2026-12-01T09:04:13.948060898Z"
seen = false
+++

[QEMU](http://www.qemu.org?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) is a full system [emulator](/space/emulation) that evolved into a foray into the space of hardware virtualization on [Intel](/space/com/intel) machines.

[

Resources
----------

](/space/emulation/qemu#resources)

|                                                            Category                                                            |                                                                                                 Link                                                                                                 |                                                                       Date                                                                        |                                                                              Notes                                                                               |
|--------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                                                         Documentation                                                          |[The QCOW2 Image Format](https://web.archive.org/web/20090422145919id_/http://www.gnome.org:80/~markmc/qcow-image-format.html?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com)|                                                                                                                                                   |                                                          Archived copy of the original format article.                                                           |
|                                                           Front-ends                                                           |                                                  [UTM](https://getutm.app?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com)                                                   |                                                                                                                                                   |QEMU front-end for macOS and iOS. See the [UTM page](https://taoofmac.com/space/apps/utm?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com).|
|         [Q](https://taoofmac.com/space/apps/q?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com)         |                                                                                                                                                                                                      |Discontinued [macOS](https://taoofmac.com/space/com/apple/macos?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) front-end.|                                                                                                                                                                  |
|     [QemuX](https://taoofmac.com/space/apps/qemux?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com)     |                                                                                                                                                                                                      |Discontinued [macOS](https://taoofmac.com/space/com/apple/macos?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) front-end.|                                                                                                                                                                  |
|                                                           Platforms                                                            |                                     [rkqemu](https://github.com/petabyt/clanker-rkqemu?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com)                                      |                                                                       2026                                                                        |  QEMU platform implementation for Rockchip RK3588, targeting unmodified Armbian images; supports VirtIO GPU, while Mali and NPU emulation are not implemented.   |
|                                                             Tools                                                              |                [Rising Prism Single GPU Passthrough](https://gitlab.com/risingprismtv/single-gpu-passthrough?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com)                |                                                                       2021                                                                        |                                         Scripts for passing a Linux host’s single GPU through to a Windows guest on KVM.                                         |
|[Quickemu](https://github.com/quickemu-project/quickemu?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com)|                                                                                                 2021                                                                                                 |                                              QEMU wrapper that can do automatic guest installations.                                              |                                                                                                                                                                  |

[

Historical Notes
----------

](/space/emulation/qemu#historical-notes)

Installing Windows XP from an ISO image on modern versions with sane mouse pointer and networking support:

```
qemu-system-i386 -localtime -cdrom /vagrant/win.iso -m 384 -boot d windows.qcow -vnc :1 -usb -usbdevice tablet -net nic -net user

```

Before switching to [Citrix](/space/com/citrix) as my main work environment, I spent a good while running [QEMU 0.7.2 pre-compiled for kernel 2.6.13\_1.1526] (taken from [here](http://fedoranews.org/blog/?p=691&utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com))

My personal invocation of [QEMU](http://www.qemu.org?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) on a [Fedora](/space/os/linux/distributions/fedora) Core 4 box (2.4GHz, 1GB RAM) for a [Windows](/space/com/microsoft/windows) [XP](/space/com/microsoft/windows/xp) virtual machine (3.8GB disk in a qcow compressible image, containing a replica of my corporate environment) was this:

```
/usr/local/bin/qemu -hda xp.qcow -user-net -k pt -m 512 -redir tcp:3389::3389 -nographic -localtime

```

>
>
> I sometimes used `-snapshot` (along with [Outlook](/space/apps/outlook) in non-cached [Exchange](/space/com/microsoft/exchange) mode) for an instantly resettable session.
>
>

Since I don’t care much for [Windows](/space/com/microsoft/windows) eye candy and prefer having a roving desktop, I usually connected via [Remote Desktop](/space/protocols/rdp) like so:

```
rdesktop -0 -a 16 -k pt localhost:3389 -g 1280×1000 -D -P -K

```

The above set the [Remote Desktop](/space/protocols/rdp) window to take up the whole screen *minus* the 24 pixels taken up by the [Gnome](https://en.wikipedia.org/wiki/GNOME?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) bar, and allowed me to use Ctrl-Shift (Arrows) to instantly switch between virtual desktops.

*This page was updated on Nov 29<sup>th</sup> 2026.*