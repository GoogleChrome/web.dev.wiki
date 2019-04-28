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