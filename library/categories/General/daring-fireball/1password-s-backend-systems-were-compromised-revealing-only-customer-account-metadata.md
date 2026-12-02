+++
title = "1Password’s Backend Systems Were Compromised, Revealing Only Customer Account Metadata"
description = "1Password:An attacker gained access to some of our backend systems and copied a limited amount of customer account information from a subset of our customers, including the names and email addresses that customers use to sign into 1Password.*Your vault data, the"
date = "2026-11-25T22:52:37Z"
url = "https://1password.com/blog/update-on-nov-2026-security-incident"
author = "John Gruber"
text = ""
lastupdated = "2026-12-01T09:04:08.472357867Z"
seen = false
+++

1Password:

>
>
> * An attacker gained access to some of our backend systems and copied a limited amount of customer account information from a subset of our customers, including the names and email addresses that customers use to sign into 1Password.
>   
>   
> * *Your vault data, the items in them, and the keys that protect them are safe and were not affected.* 1Password does not have access to your password or secret keys.
>   
>   
> * We implemented containment measures, restored clean versions of the affected service, and have triggered a rotation of internal credentials.
>   
>   
> * You do not need to update anything in your 1Password account.
>   
>   
> * We recommend being cautious of phishing attempts in the form of unexpected emails about 1Password, such as invitations or account recovery requests that you did not initiate.
>   
>   
> * 1Password apps and services are working normally.
>   
>   
>
>

It seems like they dealt with this perfectly. By design, the sensitive data customers store with 1Password *can’t* be accessed without the secret keys that only customers possess. This is why end-to-end encryption is essential.

**See Also:** [Todoist was hacked yesterday](https://www.todoist.com/help/todoist/get-started/security-incident-in-november-2026-cG0EIACNU), and for a small segment of their users, [sensitive data *was* compromised](https://www.reddit.com/r/todoist/comments/1y4nm78/security_incident_in_november_2026/).

[ ★ ](https://daringfireball.net/linked/2026/11/25/1password-hacked)