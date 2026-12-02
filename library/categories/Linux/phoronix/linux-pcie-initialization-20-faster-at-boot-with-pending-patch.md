+++
title = "Linux PCIe Initialization ~20% Faster At Boot With Pending Patch"
description = "Up to now the Linux kernel uses IO-based accesses for the first 256 bytes of configuration space with PCI Express, even when MMCONFIG is present that allows for mapping the PCIe device configuration space into memory so reads/writes can be done directly via memory accesses. The I"
date = "2026-12-01T11:13:01Z"
url = "https://www.phoronix.com/news/Linux-PCI-Init-Use-MMCONFIG"
author = "Michael Larabel"
text = ""
lastupdated = "2026-12-01T14:13:56.941403163Z"
seen = false
+++

Up to now the Linux kernel uses IO-based accesses for the first 256 bytes of configuration space with PCI Express, even when MMCONFIG is present that allows for mapping the PCIe device configuration space into memory so reads/writes can be done directly via memory accesses. The IO-based accesses are serialized while fortunately a patch is pending to use MMCONFIG to allow for faster PCIe initialization and in turn faster booting of the Linux kernel...