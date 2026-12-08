+++
title = "[$] A step toward scatterlist removal"
description = "In order to obtain reasonable performance, devices on a system must be able to perform I/O directly to and from system memory, without involving the CPU. Controlling these DMA transfers requires a fair amount of infrastructure within the kernel. One of the oldest pieces of this i"
date = "2026-12-04T14:51:46Z"
url = "https://lwn.net/Articles/1111121/"
author = "corbet"
text = ""
lastupdated = "2026-12-06T21:58:19.971283140Z"
seen = false
+++

In order to obtain reasonable performance, devices on a system must be able to perform I/O directly to and from system memory, without involving the CPU. Controlling these DMA transfers requires a fair amount of infrastructure within the kernel. One of the oldest pieces of this infrastructure is the "scatterlist", which describes an I/O transfer in the address spaces seen by both the CPU and the device in question. Scatterlists have been showing their age for some time, and various parts of the kernel have been moving away from them. [This patch series](https://lwn.net/ml/all/20261201-dmabuf_shared_buf_v1_xe_rc5-v1-0-b672717c7fc9@nvidia.com) from Alistair Popple is an attempt to move the [dma-buf subsystem](https://docs.kernel.org/driver-api/dma-buf.html) away from scatterlists, but it is meant to have wider applicability.