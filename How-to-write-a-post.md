## Overview

Written docs, whether they live in the blog or as part of a learning path, are
all "posts".

In web.dev v1, all new posts should start off in the blog. Even if the posts
will eventually be added to a learning path, like "/fast".

**Tip**: Even if you're planning to write a large number of posts that go into
a learning path we recommend you ship your first blog post before writing all
of the docs so you can get used to our writing style and format.

## Create a new post

There is a template post you can use as a starter in `src/site/_drafts`.
Copy this `_template-post` directory over to `src/site/content/en/blog` and rename it.
The name you give the directory will also become the URL for your post.

- Be sure to include your author info in the [contributors.json](https://github.com/GoogleChrome/web.dev/blob/master/src/site/_data/contributors.json)
- Be sure to include your author image in the [images directory](https://github.com/GoogleChrome/web.dev/tree/master/src/site/content/en/images/authors).

Use the `npm run dev` command to preview the post. There are a number of
components that the template post shows off. Use these as much as possible
to stylize your post and give it some visual punch. **Avoid walls of text** :)

## Authoring guidelines

### Components

Before starting, take a look at [the component sandbox](https://web-dev-staging.appspot.com/sandbox) to get a sense for which components can  be used in a post.

### Hero images

A post should have a high quality hero image, sized at 1600px x 800px.

Take a look at [Stock photos that don't suck](https://medium.com/@dustin/stock-photos-that-dont-suck-62ae4bcbe01b)
for a list of sites which offer public domain or creative commons images.

Hero images look best when the point of interest is in the center of the image.
However, if you need to adjust the image so it is top or bottom aligned you
may use the `hero_position` YAML front matter property. See the template post for details.

### Tags

- Think about the topic tags associated with your post. You can add these to
  your YAML front matter:

```
---
title: Avoid invisible text during font loading
author: katiehempenius
description: |
  Fonts are often large files...
tags:
- performance
- fonts
---
```

### Images

- Images should be `800px` if you want them to be 100% width. You do not need to
  worry about optimizing them. Before they go to production they will be
  optimized and have `srcsets` generated for their different sizes.
- Take a look at the various image classes in the example post, there a handful
  of helper classes for floating and displaying screenshots.
- **Tip**: You can take a nice screenshot on macOS by pressing `CMD+SHIFT+4` and
  then holding `SPACE` to screenshot an entire window. Undock the DevTools for
  fancy shots like this:
![A screenshot of the DevTools window with a nice transparent background.](https://user-images.githubusercontent.com/1066253/55676905-bd8b4000-5892-11e9-848f-07817ed6285b.png)
- It's ok to just use markdown syntax to embed an image, but if you'd like to
  give it a caption you can use the `figure` element:
```html
<figure>
  <img src="/apps-script/images/alert.png"
       alt="An alert window saying all of the user's data will be deleted." class="screenshot">
  <figcaption><b>Figure 1</b>: Our new dialog in action.</figcaption>
</figure>
```
- Make sure your images have alt text! Alt text is different from `figcaption`
  text. Alt text describes the content of an image to non-sighted users.

### Video

- Take a look at [the Web Fundamentals guide to video](https://developers.google.com/web/resources/including-videos). We follow a similar process. Ping a member of the web.dev team to get access to the GCS bucket.
- Settings:
  - ffmpeg -i input.mp4 -c:v libx264 -preset veryslow output.mp4
  - ffmpeg -i input.mp4 -c:v libvpx -crf 10 -b:v 1M -c:a libvorbis output.webm
Also check out our guide on [converting gifs to video](https://web.dev/replace-gifs-with-videos/).

### Code

- Use triple backticks for code blocks, and single backticks for inline code examples.
- Include the language name after the triple backticks to generate syntax highlighting.
- Key commands should follow this format: "Open the DevTools by pressing `CMD + OPTION + i` / `CTRL + SHIFT + i`."
- Code can be highlighted, or show additions/deletions by using slashes after
  the language name. See the template post for examples.

### Asides

- Use the eleventy `{% Aside %}` shortcode for generating in-page notes. You can use markdown inside of Asides.
- Pass a type to the `Aside` to change its appearance. Note the type is a quoted string. Default type is 'note'.
```
{% Aside 'caution' %}
Uh oh. **Be careful** with this. It could be dangerous!
{% endAside %}
```
- Supported types:
	- 'note'
	- 'caution'
	- 'warning'
	- 'success'
	- 'objective'
	- 'gotchas'
	- 'key-term'
	- 'codelab'
- Be sure to include a closing `{% endAside %}`

### Tables

Use tables sparingly, if at all. On mobile we just crop the right side of the table off and let the user do a horizontal scroll. In the future we may add more responsive table classes, but for now the recommendation is to keep tables as simple as possible.

Be sure to wrap all tables in a `<div class="w-table-wrapper">` element. See the template post for examples.

## Working with drafts

_This section is mostly meant for content reviewers._

Unfortunately eleventy (our static site generator) does not support drafts, [yet](https://github.com/11ty/eleventy/issues/188#issuecomment-425907783).

To work around this you can author your post as if it's about to be published, preview it, and then add:

```
permalink: false
```

To the post's YAML front matter when you submit your pull request. Adding `permalink: false` means the post will not generate a file when we build the entire site. Reviewers can toggle this flag on when they need to preview locally, though they'll have to remember to turn it off again before landing the post.
