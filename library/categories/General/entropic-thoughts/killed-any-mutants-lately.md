+++
title = "Killed any mutants lately?"
description = " These days, nearly everyone has automated tests running in CI. It’s also popular to attempt to measure the effectiveness of the test suite, by seeing how well it covers the code under test. A low number for the measured test coverage means there is business logic that isn’t ex"
date = "2026-11-30T23:00:00Z"
url = "https://entropicthoughts.com/killed-any-mutants-recently"
author = "a@xkqr.org (kqr)"
text = ""
lastupdated = "2026-12-01T14:13:56.842793604Z"
seen = false
+++

 These days, nearly everyone has automated tests running in CI. It’s also popular to attempt to measure the effectiveness of the test suite, by seeing how well it covers the code under test. A low number for the measured *test coverage* means there is business logic that isn’t exercised by tests.

 When people measure test coverage, they nearly always measure *statement coverage* or the more exhaustive *branch coverage*. Would you be surprised if I told you both are wrong? There is only one type of test coverage that tells us about gaps in the test suite, and it’s called *mutation coverage*. It’s rarely used.

 To compute the mutation coverage for a test suite, we generate large numbers of copies of the code under test. In each copy, we deliberately inject a small bug in the program logic. Here are examples of bugs we can create:

* Change an operator for a related one, such as turning a `+` into a `-`, or a `<` into a `>`.
* Delete a method call.
* Change a plain `=` assignment to an incrementing `+=` assignment, or an incrementing `+=` into a multiplying `*=`.
* Replace a constant with another, e.g. turning `30` into `0`, or the string `"none"` with `"null"`.
* Modify parts of regexes (such as quantification operators, like swapping `*` and `+`, or by switching one character class for another one, like `\w` into `\d`.)
* Bypass a null check, or skip a check for the empty sequence.
* Replace a variable reference with another variable.
* Add code that modifies a value used in an expression. For example, if there’s a list reference, append an extra element to it, or reverse it.
* Return an error early in one of the branches of a function.

[(Continue reading the full article on the web.)](https://entropicthoughts.com/killed-any-mutants-recently)