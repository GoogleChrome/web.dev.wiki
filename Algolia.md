Algolia provides search services for our team.

## Indexing

We have [an 11ty collection](https://github.com/GoogleChrome/web.dev/blob/main/src/site/_collections/pages.js) that is called "pages" which eventually gets rendered to a helper JSON file at "pages.json" ([built here](https://github.com/GoogleChrome/web.dev/blob/main/src/site/content/pages.njk)).

After 11ty runs, we index based on that file as part of [deploy](https://github.com/GoogleChrome/web.dev/wiki/Deploying-the-site).
The [script](https://github.com/GoogleChrome/web.dev/blob/main/algolia.js) which does that uses the generated file by:

- defining a new indexed date
- adding that date to all entries
- index all new pages
- remove any items that were indexed prior to that date.

Algolia is intentionally very unstructured.
It just indexes JSON objects keyed by an `objectID` field, which in our case, is the MD5 hash of the page's URL.
Every other field is indexed somewhat generically—Algolia doesn't care whether it's a number, full-text, a Date, etc.

## Search

The search side is implemented as a Web Component [here](https://github.com/GoogleChrome/web.dev/tree/main/src/lib/components/Search).
Its public keys are accessible inside that component.