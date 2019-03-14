- [Overview](#overview)
- [Authoring guidelines](#authoring-guidelines)
  * [Writing style](#writing-style)
  * [Tags](#tags)
  * [Images](#images)
  * [Code](#code)
  * [Asides](#asides)

## Overview

A guide is any written post or tutorial ([example](https://web.dev/fast/use-imagemin-to-compress-images)).

All guides live in the `/content` directory and are organized by "learning paths".
Every subfolder of a learning path should contain a single `index.md`.
That markdown file is where your guide lives, and the sub-directory gives it its URL. For example:

```
/content/fast/avoid-invisible-text/index.md
# Produces the URL: https://web.dev/fast/avoid-invisible-text
```

## Authoring guidelines

### Writing style

- Use sentence case throughout, i.e. "Measure web performance", instead of "Measure Web Performance".

### Tags

- Think about the topic tags associated with your guide. You can add these to your YAML front matter:

```
---
title: Avoid invisible text during font loading
author: katiehempenius
description: |
  Fonts are often large files...
tags:
- Performance
- Fonts
---
```

### Images
- Images should be >735px if you want them to be 100% width. You do not need to worry about optimizing them. Before they go to production they will be optimized and have `srcsets` generated for their different sizes.
- Make sure your images have alt text!
- Many images just use markdown but you can also use the Web Fundamentals approach of figure/figcaption:
```html
<figure>
  <img src="/apps-script/images/alert.png"
       alt="Alert dialog" class="screenshot">
  <figcaption><b>Figure 1</b>: Alert dialog</figcaption>
</figure>
```

### Code
- Use triple backticks for code blocks, and single backticks for inline code examples.
- Key commands should follow this format: "Open the DevTools by pressing `CMD + OPTION + i` / `CTRL + SHIFT + i`."
- If you want to use bold or strikethroughs within your code blocks use `<pre class="prettyprint">` and escape HTML:

```html
<pre class="prettyprint">
<s>&lt;div&gt;I am old busted&lt;/div&gt;</s>
<strong>&lt;div&gt;I am new hotness&lt;/div&gt;</strong>
</pre>
```
- Use `<pre class="devsite-terminal devsite-click-to-copy">` to wrap terminal commands. This will insert a `$`.

### Asides
- Put notes in `<div class="aside note">`. We also support `.caution`, `.warning`, `.success`.

## Working with Glitch

See the guide on [[Working with Glitch]].