+++
title = "Notes On #2: Hacker News on AI vs. Lisp, KDE Documentary, and a Linkedin Poem"
description = "Finally finished the second edition of this series of posts that nothing else than just notes that aren’t fit enough for whole posts! It’s a good way for me to finish texts that otherwise would be forever in my notes. This time, it’s a quick test I did to figure out if AI content"
date = "2026-12-01T00:00:00Z"
url = "https://crocidb.com/post/notes-on/2-hacker-news-on-ai-vs-lisp-kde-documentary-linkedin-poem/"
author = "Bruno Croci"
text = ""
lastupdated = "2026-12-01T14:13:57.154087247Z"
seen = true
+++

Finally finished the second edition of this series of posts that nothing else than just notes that aren’t fit enough for whole posts! It’s a good way for me to finish texts that otherwise would be forever in my notes. This time, it’s a quick test I did to figure out if AI content on Hacker News have completely wiped out the Lisp content; some comments on the KDE documentary made by CultRepo; and a small poem about LinkedIn.

---

Hacker News: AI vs Lisp
==========

I’ve been a somewhat avid reader of HackerNews since around 2010. Lately, however, I’ve been trying to read less because I feel like most content is either about AI or written by AI (oftentimes both). I tend to disagree with the average opinion about it over there, so I’m keeping my access limited to a few times a week only. Also, I’ve been collecting just too many articles and blog post on my browser that I feel like I’ll never be able to give enough attention to.

One of the things I like the most is that there are many non-programming-adjacent posts that make me genuinely learn about stuff that I’ve never thought about. On the programming content, though, I particularly loved all the attention to Lisp posts. I fell in love with Lisp when I was still back in University, and it’s been a recurrent interest of mine. I even created, a few years ago, a series of post called [Lisp Adventures](https://crocidb.com/lisp-adventures), where I did lots of experiments with (mostly) Racket. Still need to get back to that.

But recently I felt like there was less and less Lisp content on the front-page, the same way I feel like AI is taking over as the most popular subject. So I decided to test that hypothesis. I vibe-coded a quick test: I’d get one snapshot a day of the 30 most popular posts (the front page), then I’d run a classification model to find out if that’s an AI or Lisp related post. I’d not take this very seriously, as it was a very low effort test from my side, but it was interesting to see the results.

The Method
----------

I’m sharing all the files generated for this small research for reproducibility and method verification, but honestly, it’s not supposed to be taken very seriously.

1. Get **one sample per day** of the top 30 Hacker News stories using the **Algolia Hacker News Search API** from **2022** to **2026**.
2. Classifying articles using `gemini-decision-1` model (basically Gemini’s Jev), considering **0.8** probability, using the following questions:
   1. *“Based ONLY on explicit evidence in the title and URL, is this article directly about AI, machine learning, LLMs, AI agents, generative AI, or vibe-coding? Answer no if the title/URL is vague, ambiguous, metaphorical, or only about general software, hardware, or historical languages without explicitly mentioning AI.”*
   2. *“Based ONLY on explicit evidence in the title and URL, is this article directly about Lisp or a Lisp-family programming language (e.g., Common Lisp, Scheme, Racket, Clojure, Emacs Lisp, Elisp, SICP, S-expressions, Lisp macros or Lisp machines)? Answer no if the title/URL is vague, ambiguous, or does not clearly indicate Lisp.”*

3. Generate graphs for:
   1. Yearly AI vs. Lisp amount of articles
   2. Monthly AI vs. Lisp amount of articles
   3. Peak 3 days for AI and Lisp quantity on front-page
   4. Top articles marked as both Lisp and AI

More AI, less Lisp?
----------

Turns out the Lisp content didn’t really change that much throughout the years. In fact, it’s amount of articles per year is roughly the same from **2022** to **2025**, with a slightly decrease this year, which can be attributed to the fact that the year is not yet over.

![Lisp articles are roughly the same, AI however, went from 321 in 2022 to 1763 in 2026](images/NotesOn2-1795620602554.webp)

Lisp articles are roughly the same, AI however, went from 321 in 2022 to 1763 in 2026

AI articles on the front-page clearly increased, going from **321** in **2022** to **1763** this year. I picked 2022 for the simple fact that it was the year that **ChatGPT** was released, and LLMs and AI became a popular topic. Before that, it’s very likely that AI and Lisp were in the same category, as Lisp was the language of choice for AI research since the 60’s.

![Growth gets pretty clear when looking it per month](images/NotesOn2-1795620578281.webp)

Growth gets pretty clear when looking it per month

In this monthly view, we can see the first big increase comes in December 2022, when ChatGPT was out. Then in March 2023, when [GPT-5 was released](https://en.wikipedia.org/wiki/GPT-4). From there on, it stabilized for a while, when it grows back again in 2025, probably when agentic coding started hitting off.

I also selected the top 3 days (from 2022 to 2026) with the most amount of AI and Lisp articles on the start page:

![On the 26th of January 2026, 12 out of the 30 top articles were about AI](images/NotesOn2-1796045086182.webp)

On the 26th of January 2026, 12 out of the 30 top articles were about AI

I was surprised to see a top Lisp day in 2026, because my feeling was that it was not even happening anymore. Although two articles is not really that much. Also, most of the articles are about Clojure, one of the very few Lisp languages that I have very little interest, although is probably the most used commercially.

On the AI side, it’s expected that the top days are in 2025 and 2026. Seeing 12 out of 30 articles on my start page aligns very well with my feeling that Hacker News is becoming AI News.

Conclusion
----------

Again, this is not to be taken seriously. I only took one sample per day, and the start page changes considerably throughout the 24-hour span. Also, I can’t guarantee that the jev-like model works reliably to figure out if a title is about AI or Lisp. I did feel like there was way more Lisp articles, from experience, than the method revealed. So I don’t know.

---

KDE: The Documentary
==========

Last month, the folks at [CultRepo](https://www.cultrepo.com/) released a documentary about KDE, the desktop environment. Although I haven’t used KDE for many years at this point (except for the occasional SteamDeck fiddling), it’s very close to my heart because it was part of one of my first experiences using a computer.

I still remember to this day the experience of going to my school’s library before my classes, turn on the computer and wait for good 10 or 15 minutes to get that booted, just to be greeted with something like this:

![Screenshot taken from Wikipedia](images/NotesOn2-1796048687810.webp)

Screenshot taken from [Wikipedia](https://en.wikipedia.org/wiki/K_Desktop_Environment_2#/media/File:KDE_2.2.2.png)

Back then my school used [Conectiva Linux 7.0](https://distrowatch.com/?newsid=00021), a Brazilian distro based on Red Hat, that later got merged with **Mandrake**, to become **Mandriva**. It ran KDE 2!

The documentary tells the story of its development and adoption. It dedicates a good portion on the controversy of picking Qt as a UI framework and the implications to both KDE and the company who made Qt. Totally recommended watch:

[![Embedded YouTube video](https://img.youtube.com/vi/1Vyzla9mx4g/0.jpg)](https://www.youtube.com/watch?v=1Vyzla9mx4g)

---

A Poem about LinkedIn
==========

I hate LinkedIn
----------

```
I hate that "reactivate premium" popup
I hate that I've given it money once
I hate how it spams my phone with "missed notifications"
I hate how it artificially creates these notifications
   they're all posts from people I don't care
I hate those "21 people looked into your profile"
   It's always the same people
   who visited my profile
   throughout the whole year
I hate the profile page
I hate promoted jobs
   i feel like they're just ads
I hate how it hides the job descriptions
   one click away from the most important part
   of the job listing
I hate the way people talk in there
   it's always the same corporate make-believe
   that's now just written by LLMs
I hate what it became
   as it was once a useful tool

```

---

If you like reading what I write here, consider subscribing to the RSS feeds!