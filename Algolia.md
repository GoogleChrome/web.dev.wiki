Algolia provides search services for our team.

## Indexing

We take the 11ty collection , `collections.all`, which gets parsed by some filters to a helper JSON file at "pages.json" ([built here](https://github.com/GoogleChrome/web.dev/blob/main/src/site/content/pages.njk)).

After 11ty runs, we index based on that file as part of [deploy](https://github.com/GoogleChrome/web.dev/wiki/Deploying-the-site).
The [script](https://github.com/GoogleChrome/web.dev/blob/main/algolia.js) which does that uses the generated file by:

- Set [searchable attributes](https://www.algolia.com/doc/guides/managing-results/must-do/searchable-attributes/how-to/configuring-searchable-attributes-the-right-way/) for Algolia.
> That way we don't end up searching things like the URL or image of a page (all image URLs have `web-dev` in them, so searching "web" can pull up any post).
- Set a [custom ranking](https://www.algolia.com/doc/guides/managing-results/must-do/custom-ranking/how-to/configure-custom-ranking/) field for Algolia.
> This let's us prioritize certain pages, such as learning paths, and de-prioritize others, such as `/tags`, `/authors`, etc...
- Define a new indexed date.
> Used to determine which content has not been updated and therefore doesn't exist anymore.
- Add new indexed date to all entries.
- Index all new pages.
- Remove any items that were indexed prior to that date.

Algolia is intentionally very unstructured.
It just indexes JSON objects keyed by an `objectID` field, which in our case, is the MD5 hash of the page's URL.
Every other field is indexed somewhat generically—Algolia doesn't care whether it's a number, full-text, a Date, etc.

## Search

The search side is implemented as a Web Component [here](https://github.com/GoogleChrome/web.dev/tree/main/src/lib/components/Search).
Its public keys are accessible inside that component.