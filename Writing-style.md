- [Content style](#content-style)
- [Style and usage](#style-and-usage)
- [Accessibility and inclusion](#accessibility-and-inclusion)
- [Spelling and capitalisation](#spelling-and-capitalisation)

## Content Style

**Guides and code labs should be concise.**

We generally aim to keep each of these to ~1000 words or less. This short format often means that we can't discuss every aspect or feature of a technique - and that's perfectly okay. Instead, web.dev chooses to focus on the essential concepts required for a user to get started with a technique and apply it to their site. Afterwards, if a reader is interested in diving deeper, they can move on to resources outside of web.dev.

**Guides and code labs should use well-known and well-established tooling.**

Choosing tooling can be one of the most overwhelming and time consuming aspects of web development. We want users to feel confident and well-supported with the tooling they choose, so web.dev deliberately focuses on providing instructions for the most well-known and well-established tooling and libraries. The tooling mentioned on web.dev should not be considered an exhaustive listing of all available options.

## Style and usage

- Wrap lines at 80 characters. This makes diffing on GitHub easier.
- Use sentence case for titles and headings. For example: "Check resource loading with the DevTools Network panel."
- Use imperative mood for titles and headings: "Configure caching behavior" not "Configuring caching behavior" or "Caching behavior configuration"
- KB for kilobytes (not kb or Kb — b stands for bits).
- Always add a space before units: 100 KB, 50 ms (this is now an SI standard).
- Spell out numbers from one to nine. Use digits for 10 and above.
- Use em dashes for punctuation, with no surrounding space—like this—and en dashes for ranges such as 10–100 KB. 
  - em dash
    - Mac: shift-option-dash
    - Chrome OS: ctrl-shift-u+2014+space
  - en dash
    - Mac: option-dash
    - Chrome OS: ctrl-shift-u+2013+space
- In general add a period (full stop) at the end of each item in a list, if the item is a sentence or paragraph, but not for a list of single words. Whatever you do, be consistent.
- Use double quotes.

## Accessibility and inclusion

- Where possible, follow the CSS Tricks guidance on [Words to Avoid in Educational Writing](https://css-tricks.com/words-avoid-educational-writing/).
- Many of our readers are non-native English speakers, so certain cultural phrases and idioms may not be familiar to them or may not localize well. Whenever possible, try to write in clear, direct language.
- Code examples should not omit accessibility concerns. Make sure images have `alt` text. Make sure form elements have labels. If you need to omit something, add a note explaining that the developer needs to be sure to include accessibility features and link to [our supporting accessibility docs](https://web.dev/accessible). E.g.

```
In a real web site this image tag should have an `alt` attribute for accessibility.
We've omitted it to keep the examples in this article as simple as possible.
You can learn more about labeling images in [our guide to Labels and text alternatives](/labels-and-text-alternatives/).
```

- Take a look at [the 18F inclusive language style guide](https://content-guide.18f.gov/inclusive-language/) for a good primer on using inclusive language.

## Spelling and capitalisation

- DevTools, Chrome DevTools (not 'the Chrome DevTools')
- e-commerce
- FFmpeg
- Hypertext Markup Language
- internet
- JavaScript
- JPEG image, foo.jpg
- npm
- web
- webpack
- Wi-Fi
