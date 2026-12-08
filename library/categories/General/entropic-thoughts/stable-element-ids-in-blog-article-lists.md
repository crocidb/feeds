+++
title = "Stable element ids in blog article lists"
description = " I fixed something mildly annoying with the generation of this site again. Since I promised to reveal what I changed any time I did, here it is. The focus of this change was a hacky function that takes a dictionary linking tags to articles and converts it to an Org mode syntax tr"
date = "2026-12-02T23:00:00Z"
url = "https://entropicthoughts.com/stable-element-ids-in-article-list"
author = "a@xkqr.org (kqr)"
text = ""
lastupdated = "2026-12-06T21:58:19.156299909Z"
seen = false
+++

 I fixed something mildly annoying with the generation of this site again. Since I promised to reveal what I changed any time I did, here it is.

 The focus of this change was a hacky function that takes a dictionary linking tags to articles and converts it to an Org mode syntax tree, with top-level headlines for the tags and headlines for each article under that. The easiest way to intuit the result is probably to go to the tag listing on this site.

 Here’s the function, in all its terrible unglory.

In[1]:

```
(defun tw-article-entry-headlines (entries)
  "Create org-element API headlines for alist ENTRIES."
  (append '(org-data nil)
          (mapcar
           (lambda (entry)
             ;; An entry is an association list of tag × articles.
             ;; For each such entry, make a headline for the tag ...
             (let ((tag-string (format "%s" (car entry))))
               (tw-org-element-headline
                1 tag-string
                `(("CUSTOM_ID" . ,(concat "tag-" (tw-slugify tag-string))))
                ;; ... and then a headline for each article under it.
                (mapcar (lambda (article)
                          (let ((slug (file-name-base (plist-get article :file))))
                            (tw-org-element-headline
                             2 (tw-post-list-format-entry article)
                             `(("HTML_CONTAINER_CLASS" . "article-entry")
                               ("CUSTOM_ID" . ,(concat "article-" slug))))))
                        (cdr entry)))))
           entries)))

```

[(Continue reading the full article on the web.)](https://entropicthoughts.com/stable-element-ids-in-article-list)