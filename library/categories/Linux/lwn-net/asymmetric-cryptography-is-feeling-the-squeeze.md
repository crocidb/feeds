+++
title = "[$] Asymmetric cryptography is feeling the squeeze"
description = ' Asymmetric cryptography depends on having problems that are easy to solve if some private information is known, and hard to solve otherwise. What exactly "easy" and "hard" mean in this context may need some rethinking, however, following recent mathematical discoveries. Integer '
date = "2026-12-01T14:03:14Z"
url = "https://lwn.net/Articles/1110270/"
author = "daroc"
text = ""
lastupdated = "2026-12-01T14:13:57.198336432Z"
seen = false
+++

 Asymmetric cryptography depends on having problems that are easy to solve if some private information is known, and hard to solve otherwise. What exactly "easy" and "hard" mean in this context may need some rethinking, however, following recent mathematical discoveries. Integer factorization (which [ RSA](https://en.wikipedia.org/wiki/RSA_cryptosystem) encryption relies on) [ has been discovered to be easier](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-28-000015&version=1) than previously thought. Researchers from [ Zhejiang University](https://www.zju.edu.cn/english/) may have also figured out how to [solve the discrete-logarithm problem](https://eprint.iacr.org/2026/3020.pdf) (which [ elliptic-curve cryptography](https://en.wikipedia.org/wiki/Elliptic-curve_cryptography) relies on) in sub-exponential time on a classical computer. Finally, a [ separate advance](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf) may [ expose theoretical flaws](https://cirg.org/statements/1/) in the most common [post-quantum lattice-based encryption](https://lwn.net/Articles/973231/). None of these discoveries pose practical risks to existing cryptosystems, but they do show that simply increasing key sizes will not be enough to keep cryptography safe in the long term.