+++
title = "LLMs set alert thresholds"
description = " In a future article on alert thresholds, I will make an off-hand remark that LLMs will choose ten seconds as threshold for alerting when a process normally takes around seven seconds to complete. I realised that wasn’t based on a whole lot of data, so I tapped into the little ca"
date = "2026-12-14T23:00:00Z"
url = "https://entropicthoughts.com/llms-set-alert-thresholds"
author = "a@xkqr.org (kqr)"
text = ""
lastupdated = "2026-12-16T13:08:48.114972020Z"
seen = false
+++

 In a future article on alert thresholds, I will make an off-hand remark that LLMs will choose ten seconds as threshold for alerting when a process normally takes around seven seconds to complete. I realised that wasn’t based on a whole lot of data, so I tapped into the little cash I still have sloshing around in OpenRouter to find out.

 This was the prompt I used:

>
>
>  I have a process that runs twice a day and takes 7.1 seconds on average, computed from the past 475 executions. Here are the most recent normal execution times: 7.01, 6.98, 7.03, 7.06, 6.99, 7.57, 7.06, 7.05, 7.08, 7.04, 6.94, and 7.03 seconds.
>
>
>
>  If this process takes too long to run, I want my pager to go off. As a system administrator for a small business, where would you set the threshold for the duration alert? I want a concrete recommendation, not further questions or avenues for discovery. Answer with
>
>
>
>  RECOMMENDATION: xx seconds (one-sentence rationale).
>
>

 Here’s how I’d reason about it. We want the lowest threshold that still has an acceptable number of false positives. I’d guess this person wants to deal with at most a couple of false positives a year. That translates to a false positive rate of 0.27 %.

[(Continue reading the full article on the web.)](https://entropicthoughts.com/llms-set-alert-thresholds)