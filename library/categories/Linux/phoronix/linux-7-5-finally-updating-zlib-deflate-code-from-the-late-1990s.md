+++
title = "Linux 7.5 Finally Updating Zlib DEFLATE Code From The Late 1990s"
description = '''The Linux kernel's in-tree ZlibDEFLATE code is used by various file-systems like Btrfs and F2FS for offering compression, the Crypto API, crash/panic diagnostics compression, and other areas. Yet that lib/zlib\_deflate code within the kernel to now has been based on Zlib version '''
date = "2026-12-06T12:37:16Z"
url = "https://www.phoronix.com/news/Linux-7.5-Zlib-Update"
author = "Michael Larabel"
text = ""
lastupdated = "2026-12-06T21:58:19.505465243Z"
seen = false
+++

The Linux kernel's in-tree ZlibDEFLATE code is used by various file-systems like Btrfs and F2FS for offering compression, the Crypto API, crash/panic diagnostics compression, and other areas. Yet that lib/zlib\_deflate code within the kernel to now has been based on Zlib version 1.1.3. Zlib 1.1.3 debuted back in July of 1998. Finally for Linux 7.5 that in-kernel Zlib code is being updated against the latest upstream Zlib code...