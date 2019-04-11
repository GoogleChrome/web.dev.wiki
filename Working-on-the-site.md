## Linting

We use [sass-lint](https://github.com/sasstools/sass-lint) for our SCSS linting. Be sure to look at the README in the `styles` directory which explains our SCSS style.

Important note: If you want to push and are tired of the linter yelling at you, you can do `git push --no-verify` to bypass it.

## Storing images

- Images that need to be referenced by CSS should live in the `src/images` directory. You'll need to refer to them using `../images` to make DevSite happy.

```
background-image: url('../images/foo/bar.svg');
```

- Images that are used with `<img>` tags on the site's landing pages should go in the `src/site/content/en` directory. Even when we translate the site we'll redirect image requests to this directory.
- Images that belong to posts should live in the `src/site/content/en/posts/<post-name>` directory.

## Creating templates

### Includes vs. macros vs. shortcodes

[includes](https://mozilla.github.io/nunjucks/templating.html#include)
have access to the global data objects created by eleventy's `_data` folder and
have access to the scope of their including template.

[macros](https://mozilla.github.io/nunjucks/templating.html#macro) define their
own scope and must have all data passed in as arguments.

_note: apparently you can pass the global object to a macro using `with context`_.

Whenever possible, **use macros instead of includes**. Explicitly passing data
to a function is preferred over relying on global state. This avoids situations
where the global object is accidentally renamed without updating the dependent
templates.

[shortcodes](https://www.11ty.io/docs/shortcodes/) are similar to macros except they're JavaScript functions that return a template literal string. We should consider moving off of macros and over to shortcodes because they may be easier to debug.