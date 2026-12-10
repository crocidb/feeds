+++
title = "Linux 7.5 Ready With The Guest Support For AMD's Enhanced SMT Protection"
description = 'Enhanced SMT Protection "ESMTP" is a new feature of newer (Zen 5+) AMD EPYC server processors with SEV-SNP to ensure sibling threads of a CPU core are either in an idle state in host more or executing a vCPU from the same VM. ESMTP also supports defining the relationship between '
date = "2026-12-07T11:23:23Z"
url = "https://www.phoronix.com/news/Linux-7.5-AMD-Guest-ESMT"
author = "Michael Larabel"
text = ""
lastupdated = "2026-12-09T14:47:30.404643070Z"
seen = false
+++

Enhanced SMT Protection "ESMTP" is a new feature of newer (Zen 5+) AMD EPYC server processors with SEV-SNP to ensure sibling threads of a CPU core are either in an idle state in host more or executing a vCPU from the same VM. ESMTP also supports defining the relationship between vCPUs for noting which vCPUs may run on the same CPU core. With the upcoming Linux 7.5 kernel, the guest support for ESMTP appears ready to ship...