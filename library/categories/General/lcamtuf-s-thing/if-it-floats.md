+++
title = "If it floats..."
description = "Much has been written about the elegance and ingenuity of IEEE 754. Rest assured, we won’t be doing that today."
date = "2026-11-29T23:28:54Z"
url = "https://blog.coredump.cx/p/if-it-floats"
author = "lcamtuf"
text = ""
lastupdated = "2026-12-01T09:04:09.468251698Z"
seen = false
+++

I like floats. On modern CPUs, invalid floating-point calculations normally don’t trigger hardware exceptions. Instead, if the result can’t be represented by the data type, the operation will return a special value of *±* *Infinity* or *NaN*.

Because *NaN* represents multiple arithmetically-incompatible solutions to underlying equations, this special value is never equal to itself:

>
>
>
>
> ```javascript
> > 0 * 1e350 == 0 * 1e350
> false
> ```
>
>
>
>

In contrast, because *Infinity* represents multiple arithmetically-incompatible solutions to underlying equations, this special value is always equal to itself:

>
>
>
>
> ```javascript
> > 1e350 == 1e350000
> true
> ```
>
>
>
>

Because it’s not a number, *NaN* taints the result of any arithmetic operation in which it shows up as an operand:

>
>
>
>
> ```javascript
> > NaN * 0
> NaN
> ```
>
>
>
>

The above is always true, except when it isn’t:

>
>
>
>
> ```javascript
> > NaN ** 1e-350
> 1
> ```
>
>
>
>

In C, Boolean expressions are numbers. Because *NaN* is not a number, it is always true:

>
>
>
>
> ```c
> if (0/.0) puts("It's C.");
> ```
>
>
>
>

JavaScript inherits the syntax of Boolean expressions from C. Because of this, in JavaScript, *NaN* is always false ([demo](https://godbolt.org/z/M5qoxqWTK)):

>
>
>
>
> ```c
> if (0/.0) puts("It's C."); else [[alert("It's JavaScript.")]]+1;
> ```
>
>
>
>

Since *NaN* is never equal to anything else, it follows that *\~NaN* is equal *\~Infinity*:

>
>
>
>
> ```plaintext
> > ~NaN == ~Infinity
> true
> ```
>
>
>
>

In other floating-point news, JavaScript numbers are floats, so some terminating loops don’t terminate:

>
>
>
>
> ```javascript
> var start = 1e16;
> for (var i = start; i < start + 2; i++) console.log('halp');
> ```
>
>
>
>

But enough with floats! In JavaScript, arrays are objects under the hood and can be used as sparse hash tables. On an unrelated note, in JavaScript, numbers are floats:

>
>
>
>
> ```javascript
> > var foo = [];
> > foo[1e16] = 'hello world'
> > foo[1e16 + 1]
> 'hello world'
> ```
>
>
>
>

Of course, *NaN* is a valid index and, in this instance, is always equal to itself:

>
>
>
>
> ```javascript
> > var foo = [];
> > foo[NaN] = 'goodbye world'
> > foo[NaN - 42]
> 'goodbye world'
> ```
>
>
>
>

In C, because *NaN* is not a number, it can be positive or negative. This is a common way to detect knock-off CPUs (demo [#1](https://godbolt.org/z/jssMasKTo), [#2](https://godbolt.org/z/9zGGa9xdq)):

>
>
>
>
> ```c
> #include <stdio.h>
> #include <math.h>
>
> int main() {
>   volatile float x = 0;
>   if (signbit(x / .0)) puts("Genuine Intel."); else puts("Eep, ARM.");
> }
> ```
>
>
>
>

Thank you and come back again for more episodes of computing.

---

*For more programming tips, you might also enjoy my article on page 42 of [Paged Out #009](https://pagedout.institute/download/PagedOut_009.pdf).*

[Subscribe now](https://blog.coredump.cx/subscribe?)