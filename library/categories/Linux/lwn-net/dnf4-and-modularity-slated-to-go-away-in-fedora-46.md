+++
title = "[$] DNF4 and modularity slated to go away in Fedora 46"
description = "The Fedora Project switched to DNF5, a C++ rewrite of the DNF package manager, with the Fedora 41 release in October 2024. However"
date = "2026-11-30T16:25:11Z"
url = "https://lwn.net/Articles/1108358/"
author = "jzb"
text = ""
lastupdated = "2026-12-01T09:04:11.007083495Z"
seen = false
+++

The Fedora Project [switched to DNF5](https://lwn.net/Articles/969640/), a C++ rewrite of the [DNF package manager](https://docs.fedoraproject.org/en-US/quick-docs/dnf/), with the [Fedora 41](https://fedoramagazine.org/announcing-fedora-linux-41/) release in October 2024. However, remnants of the legacy DNF4 stack remain in the distribution as well as throughout the tooling used to build and release Fedora Linux. This will require more planning and porting work before the DNF4 components are removed for good. After a few weeks of deliberation and discussion, the [Fedora Engineering Steering Committee (FESCo)](https://docs.fedoraproject.org/en-US/fesco/) has [given the green light](https://forge.fedoraproject.org/fesco/tickets/issues/3702#issuecomment-1378786) to move forward with a [change proposal](https://fedoraproject.org/wiki/Changes/RemoveModularityAndDNF4Support) to finally remove the legacy DNF4 software stack as well as the support for the [modularity initiative](https://fedoraproject.org/wiki/FAQ/Glossary#Fedora_Modularity) that allowed multiple components with different lifecycles.